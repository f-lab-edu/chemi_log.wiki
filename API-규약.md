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

`VALIDATION_FAILED`와 `INTERNAL_ERROR`는 특정 예외 상태가 아니라 모든 엔드포인트에 걸리는 공통 코드라 PRD 근거가 없습니다.

| HTTP | code | 상황 | PRD 근거 |
| --- | --- | --- | --- |
| 400 | `VALIDATION_FAILED` | 요청 형식이나 값이 잘못됨 | 공통 |
| 400 | `NICKNAME_INVALID` | 닉네임이 1~12자 규칙에 어긋남 | 7장 참여자 |
| 404 | `ROOM_NOT_FOUND` | 존재하지 않는 공유 코드 | 12장 잘못된 링크 |
| 409 | `NICKNAME_DUPLICATED` | 같은 방에 이미 있는 닉네임 | 12장 닉네임 중복 |
| 409 | `ALREADY_SUBMITTED` | 이미 제출한 참여자가 다른 답변으로 재제출 | 9장 |
| 403 | `RESULT_NOT_ALLOWED` | 답변을 제출하지 않은 사용자의 결과 조회 | 7장 결과 접근 |
| 409 | `ROOM_NOT_OPEN` | `HOST_ANSWERING` 상태의 방에 참여 시도 | 5장 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 | 공통 |

## 멱등성

답변 제출은 **같은 요청이 반복돼도 한 번만 반영**됩니다(PRD 17장 안정성).
동일한 내용의 재제출은 오류가 아니라 **최초 제출과 같은 성공 응답**을 돌려줍니다.
다른 내용으로 재제출하면 `409 ALREADY_SUBMITTED`.

## 인증

회원가입이 없습니다. 참여자 식별은 **참여자 토큰 쿠키**로만 합니다(PRD 7장).

```text
Set-Cookie: participantToken=<추측 불가 난수>; HttpOnly; Secure; SameSite=Lax; Path=/
```

토큰이 없으면 기존 참여자로 인증하거나 제출할 수 없습니다.

## 엔드포인트

이슈가 진행되며 추가합니다.

| 메서드 | 경로 | 설명 | 이슈 |
| --- | --- | --- | --- |
| POST | `/api/rooms` | 케미방 생성 | #1 |
