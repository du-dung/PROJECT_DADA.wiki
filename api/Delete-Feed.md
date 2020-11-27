# Delete Feed

특정 피드를 삭제합니다.

## Request

| 메소드 | 경로                      |
| ------ | ------------------------- |
| DELETE | users/{user}/feeds/{date} |

### Header

```json
content-type: application/json
```

### Parameter

- `user` : 유저 id
- `date` : 피드 날짜 및 시각 (형식 준수 필요, ex. `2020-10-30T17:11:48`)

## Success Response

### Status code

204 No Content

## Example

요청: DELETE - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/334353225/feeds/2020-10-30T17:11:48`

결과: 204

