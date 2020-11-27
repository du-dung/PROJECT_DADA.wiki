# List Feed

특정 날짜의 피드 목록을 조회합니다.

## Request

| 메소드 | 경로                         |
| ------ | ---------------------------- |
| GET    | users/{user}/feeds/of/{date} |

### Header

```json
content-type: application/json
```

### Parameter

- `user` : 유저 id
- `date` : 피드 날짜 (형식 준수 필요, ex. `2020-10-30`)

## Success Response

### Status code

200 OK

### Body

```json
[
    {
        "repPhoto": "대표 사진의 url",
        "date": "날짜 및 시각",
        "location": "장소",
        "tags": [
            "태그1",
            "태그2"
        ],
        "title": "게시글 제목"
    },
    ...
]
```

## Example

요청: GET - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/334353225/feeds/of/2020-10-30`

결과: 200,

```json
[
    {
        "repPhoto": "사진",
        "date": "2020-10-30T17:11:48",
        "location": "우리집",
        "tags": [
            "태그1",
            "태그2"
        ],
        "title": "집이지롱"
    }
]
```

