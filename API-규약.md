# API 규약

엔드포인트별 상세 스펙은 각 이슈에서 정의합니다. 이 문서는 **모든 API가 공통으로 지키는 약속**만 다룹니다.

## 기본

| 항목 | 값 |
| --- | --- |
| Base path | `/api` |
| 형식 | JSON (`application/json; charset=UTF-8`) |
| 시각 | ISO-8601, `Asia/Seoul` (예: `2026-08-25T21:30:00+09:00`) |

## 성공 응답

성공은 **데이터를 그대로** 반환합니다. 별도 래퍼로 감싸지 않습니다.

```json
{
  "shareCode": "3xK9vQ2mR7pL",
  "status": "HOST_ANSWERING"
}
```

본문이 필요 없으면 `204 No Content`를 씁니다.

## 에러 응답

에러는 **항상 같은 형태**로 반환합니다. 프론트는 `code`로 분기하고 `message`는 표시용으로만 씁니다.

```json
{
  "code": "NICKNAME_DUPLICATED",
  "message": "이미 사용 중인 닉네임입니다."
}
```

`message`로 분기하지 않습니다. 문구는 언제든 바뀌지만 `code`는 계약입니다.

## 에러 코드

PRD 12장의 예외 상태에 대응합니다. 새 코드가 필요하면 이 표에 추가합니다.

`VALIDATION_FAILED`, `NOT_FOUND`, `METHOD_NOT_ALLOWED`, `NOT_ACCEPTABLE`, `UNSUPPORTED_MEDIA_TYPE`, `INTERNAL_ERROR`는 특정 예외 상태가 아니라 모든 엔드포인트에 걸리는 공통 코드라 PRD 근거가 없습니다.

`NOT_FOUND`와 `ROOM_NOT_FOUND`는 HTTP 상태가 같지만 뜻이 다릅니다. 전자는 경로 자체가 없는 것이고 후자는 경로는 맞는데 그 공유 코드의 방이 없는 것입니다. 프론트는 `code`로 분기하므로 둘을 구분할 수 있습니다.

하나의 `code`에는 하나의 HTTP 상태만 붙입니다. 프론트가 `code`만 보고 화면을 정하기 때문에 같은 코드가 상황에 따라 다른 상태로 나가면 안 됩니다. 그래서 실제로 나갈 수 있는 4xx는 전부 표에 둡니다. 표에 없는 상태로 응답해야 할 상황이 생기면 그때 이 표에 코드를 먼저 추가합니다.

| HTTP | code | 상황 | PRD 근거 |
| --- | --- | --- | --- |
| 400 | `VALIDATION_FAILED` | 요청 형식이나 값이 잘못됨 | 공통 |
| 400 | `NICKNAME_INVALID` | 닉네임이 1~12자 규칙에 어긋남 | 7장 참여자 |
| 404 | `ROOM_NOT_FOUND` | 존재하지 않는 공유 코드 | 12장 잘못된 링크 |
| 409 | `NICKNAME_DUPLICATED` | 같은 방에 이미 있는 닉네임 | 12장 닉네임 중복 |
| 409 | `ALREADY_SUBMITTED` | 이미 제출한 참여자가 다른 답변으로 재제출 | 9장 |
| 403 | `RESULT_NOT_ALLOWED` | 답변을 제출하지 않은 사용자의 결과 조회 | 7장 결과 접근 |
| 401 | `PARTICIPANT_TOKEN_INVALID` | 자격이 필요한 요청에 쓸 수 있는 참여자 토큰이 없음 | 7장 참여자 자격 |
| 409 | `ROOM_NOT_OPEN` | `HOST_ANSWERING` 상태의 방에 참여 시도 | 5장 |
| 404 | `NOT_FOUND` | 매핑된 경로가 없음 | 공통 |
| 405 | `METHOD_NOT_ALLOWED` | 경로는 있지만 그 메서드를 지원하지 않음 | 공통 |
| 406 | `NOT_ACCEPTABLE` | 요청의 `Accept`가 `application/json`을 받지 않음 | 공통 |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | 요청의 `Content-Type`이 `application/json`이 아님 | 공통 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 | 공통 |

## 멱등성

답변 제출은 **같은 요청이 반복돼도 한 번만 반영**됩니다(PRD 17장 안정성).
동일한 내용의 재제출은 오류가 아니라 **최초 제출과 같은 성공 응답**을 돌려줍니다.
다른 내용으로 재제출하면 `409 ALREADY_SUBMITTED`.

## 인증

회원가입이 없습니다. 참여자 식별은 **참여자 토큰 쿠키**로만 합니다(PRD 7장).

```text
Set-Cookie: participantToken=<추측 불가 난수>; HttpOnly; Secure; SameSite=Lax; Path=/api/rooms/<공유 코드>; Max-Age=34560000
```

토큰이 없으면 기존 참여자로 인증하거나 제출할 수 없습니다.

**자격이 필요한 요청이 자격을 못 내면 `401 PARTICIPANT_TOKEN_INVALID`입니다.** 토큰이 아예 없는 것, 아는 참여자가 아닌 것, 다른 방의 참여자인 것을 모두 이 하나로 답합니다. 셋을 구분해 알려 주면 그 응답 자체가 어느 공유 코드에 방이 있는지 알려 주는 수단이 됩니다(AC-SEC-ROOM-ISOLATION).

**자격이 없어도 되는 요청은 이 코드를 쓰지 않습니다.** 방 요약처럼 미참여자도 보는 화면은 자격이 없으면 `200`과 함께 참여자 정보를 비워 돌려줍니다. 처음 들어온 사용자에게 오류를 보여 주지 않습니다(PRD 7장).

**`Path`는 방마다 다릅니다.** 자격은 방별로 보존해야 합니다(PRD 7장, AC-TOKEN-SCOPE). 쿠키는 이름과 `Path`가 함께 식별자라 `Path`가 다르면 같은 이름이어도 브라우저가 덮어쓰지 않고, 그 방의 경로로 가는 요청에만 그 방의 쿠키를 실어 방 A의 자격이 방 B의 요청에 섞이지 않습니다. 참여한 방 목록을 제공하지 않으므로(PRD 7장) 방 경로 밖에서 자격을 읽을 일이 없습니다. 자격이 필요한 엔드포인트는 전부 `/api/rooms/<공유 코드>` 아래에 둡니다.

**`Max-Age`는 400일(34,560,000초)입니다.** PRD는 브라우저 사이트 데이터를 지울 때까지 자격을 유지하라고 정했는데(AC-TOKEN-RESTART) 무기한 쿠키가 없습니다. Chrome 계열이 400일을 넘는 값을 400일로 잘라내므로 그것이 쓸 수 있는 최댓값입니다.

**`Path`는 브라우저가 쿠키를 고르는 규칙이지 서버의 권한 검사가 아닙니다.** 브라우저를 거치지 않는 요청은 아무 쿠키나 아무 경로에 실을 수 있습니다. 서버는 토큰으로 찾은 참여자가 경로의 방에 속하는지 요청마다 확인합니다(AC-SEC-ROOM-ISOLATION).

## 엔드포인트

이슈가 진행되며 추가합니다.

| 메서드 | 경로 | 설명 | 이슈 |
| --- | --- | --- | --- |
| POST | `/api/rooms` | 케미방 생성 | #1 |
| GET | `/api/rooms/{shareCode}/questions` | 그 방의 질문 12개를 표시 순서로 조회 | #6 |
| POST | `/api/rooms/{shareCode}/answers` | 답변 12개 제출 | #6 |
