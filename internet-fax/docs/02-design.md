# 인터넷팩스 설계서 (초안)

[기획서](01-planning.md)의 임시 가정을 전제로 한다. 결정 사항이 바뀌면 함께 고친다.

## 1. 구성

```mermaid
flowchart LR
  U[사용자 브라우저] --> W[웹·API 서버]
  W --> DB[(PostgreSQL<br/>데이터·작업 큐)]
  W --> S[(파일 저장소)]
  DB --> K[작업 처리기]
  K --> S
  K --> P[중계사 연동부]
  P --> F[중계사 API] --> T[수신 팩스]
  F -- 결과·수신 웹훅 --> W
```

- 웹 서버는 요청을 접수만 하고, 변환·발송·결과 확인은 작업 처리기가 맡는다.
- 중계사 코드는 연동부 안에만 둔다.

## 2. 기술 스택 (제안)

| 영역 | 선택 | 이유 |
|---|---|---|
| 언어 | TypeScript | 화면과 서버를 한 언어로. 팝빌 Node 문서 존재 |
| 웹·API | Next.js | 화면과 API를 한 프로젝트로 관리 |
| DB | PostgreSQL | 금액 장부에 필요한 트랜잭션 |
| 작업 큐 | pg-boss(PostgreSQL 기반) | 별도 Redis 없이, DB 저장과 작업 등록을 한 트랜잭션으로 처리 |
| 파일 저장 | S3 호환 저장소(국내 리전) | 비공개 저장, 자동 만료 |
| 변환 | Ghostscript 등 | PDF·이미지를 팩스용으로 정리. 라이선스 확인 필요 |

예정 구조:

```
internet-fax/
├── docs/
├── web/        # 화면, API, 웹훅
├── worker/     # 변환, 발송, 결과 확인
└── shared/     # DB, 도메인 규칙, 중계사 연동부
```

## 3. 발송 흐름과 상태

상태는 **수신자 단위**로 관리한다. 동보 발송은 일부만 실패할 수 있기 때문이다.

```mermaid
stateDiagram-v2
  [*] --> queued: 접수, 예약금 확보
  queued --> submitting: 처리기가 가져감
  queued --> canceled: 사용자 취소
  submitting --> submitted: 중계사 접수
  submitting --> failed: 중계사 거절
  submitting --> unknown: 응답 끊김
  unknown --> submitted: 조회 결과 접수됨
  unknown --> queued: 조회 결과 미접수 확정
  submitted --> delivered: 전송 완료
  submitted --> failed: 통화중, 무응답, 결번 등
  delivered --> [*]
  failed --> [*]
  canceled --> [*]
```

규칙:

1. 중계사 호출 **전에** 고유 요청번호를 저장하고 함께 보낸다.
2. 응답이 끊기면 `unknown`으로 두고 요청번호로 조회한다. 확인 전에는 재전송하지 않는다.
3. 결과는 웹훅으로 받고, 누락에 대비해 주기적으로 조회한다. 같은 결과가 여러 번 와도 한 번만 반영한다.
4. 최종 상태는 되돌리지 않는다. 재전송은 새 발송으로 만들고 원본을 연결한다.

요청번호별 조회와 유일성 보장은 중계사 테스트 환경에서 가장 먼저 검증한다. 지원하지 않으면 `unknown` 건은 관리자가 확인한다.

## 4. 금액 처리

잔액을 직접 고치지 않고 장부에 기록만 추가한다.

| 시점 | 장부 기록 |
|---|---|
| 충전 | `charge` + |
| 접수 | `hold` − (페이지 수 × 수신자 수 × 단가) |
| 전송 완료 | `hold` 확정, 추가 차감 없음 |
| 실패·취소 | `release` + (해당 수신자 몫) |

- 금액은 원 단위 정수로 저장하고 발송 당시 단가를 함께 남긴다.
- 잔액 확인과 `hold`는 회원 행을 잠근 한 트랜잭션에서 처리한다.
- 수신자별 `hold`와 `release`는 유일 제약으로 한 번만 생기게 한다.
- 일부 페이지만 전송된 경우의 과금은 중계사 정책 확인 후 정한다.

## 5. 데이터 모델 (1단계)

| 테이블 | 주요 항목 |
|---|---|
| `users` | 이메일, 비밀번호 해시, 역할, 상태, 일일 발송 한도 |
| `businesses` | 회원, 사업자번호, 상호, 확인 상태 |
| `sender_numbers` | 회원, 번호, 증빙 파일, 상태(대기·승인·거절) |
| `documents` | 회원, 원본·변환본 위치, 페이지 수, 해시, 만료일 |
| `fax_jobs` | 회원, 발신번호, 문서, 단가, 중복방지 키, 원본 발송 |
| `fax_recipients` | 발송, 수신번호, 상태, 요청번호, 중계사 접수번호, 실패 코드, 완료 시각 |
| `ledger_entries` | 회원, 종류, 금액, 관련 수신자, 시각 |
| `webhook_events` | 중계사, 이벤트 키(유일), 원문, 처리 시각 |
| `audit_logs` | 행위자, 행위, 대상, 사유, 시각 |

2단계에서 `inbound_numbers`, `inbound_faxes`, `payments`, `contacts`를 추가한다.

## 6. API (1단계)

| 메서드·경로 | 용도 |
|---|---|
| `POST /api/documents` | 파일 업로드 |
| `GET /api/documents/:id` | 변환 상태, 페이지 수, 미리보기 |
| `DELETE /api/documents/:id` | 문서 삭제 |
| `POST /api/faxes` | 발송 접수(`Idempotency-Key` 필수) |
| `GET /api/faxes`, `GET /api/faxes/:id` | 내역, 수신자별 결과 |
| `POST /api/faxes/:id/cancel` | 대기 중인 건 취소 |
| `POST /api/faxes/:id/resend` | 실패 수신자에게 재전송 |
| `GET·POST /api/sender-numbers` | 발신번호 조회·등록 신청 |
| `GET /api/balance` | 잔액과 이용 내역 |
| `POST /api/webhooks/:provider` | 중계사 결과 수신 |

중계사 연동부:

```ts
interface FaxProvider {
  send(input: SendInput): Promise<{ receiptId: string }>;
  findByRequestId(requestId: string): Promise<ProviderStatus | null>;
  verifyAndParseWebhook(req: RawRequest): Promise<FaxEvent[]>;
}
```

개발과 자동 테스트에는 성공, 통화중, 결번, 응답 끊김을 흉내 내는 가짜 연동부를 쓴다.

## 7. 화면 (1단계)

1. 로그인·가입
2. **팩스 보내기**: 파일 → 수신번호 → 미리보기와 금액 확인 → 전송
3. 발송 내역과 상세(수신자별 결과, 재전송)
4. 발신번호 관리
5. 잔액·이용 내역
6. 관리자: 회원, 번호 승인, 발송 조회, 충전금 조정

## 8. 보안

- 전송 구간 TLS, 저장 파일 암호화, 비공개 저장소와 짧은 만료의 내려받기 주소
- 모든 조회에 소유자 조건을 적용하고, 다른 회원 문서 접근 차단을 자동 테스트로 확인
- 업로드 파일은 확장자가 아닌 내용으로 형식을 검사하고 용량·페이지를 제한하며, 변환은 네트워크가 없는 격리 환경에서 실행
- 웹훅은 중계사가 제공하는 인증 방식으로 검증. 없으면 비밀 주소와 상태 재조회로 보완
- 로그에 문서 내용과 전체 수신번호를 남기지 않음
- API 키는 환경 변수나 비밀 저장소에 보관하고 저장소에 커밋하지 않음
- 관리자 2단계 인증, 문서 열람 기록

## 9. 1단계 완료 기준

- 실제 팩스 기기에서 여러 장짜리 문서를 읽을 수 있게 받는다.
- 응답 끊김 상황에서도 팩스가 두 번 나가지 않는다.
- 같은 웹훅이 여러 번 와도 상태와 금액이 한 번만 바뀐다.
- 실패한 수신자 몫만 정확히 환급된다.
- 승인되지 않은 발신번호로는 보낼 수 없다.
