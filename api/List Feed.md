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
    		"S3Object": {
    				"Bucket": "파일이 저장된 버킷 이름",
			    	"Key": "파일 경로명"
			  },
        "date": "날짜 및 시각",
        "location": "장소" (optional),
        "tags": [
            "태그1",
            "태그2"
        ],
        "title": "피드 제목" (optional),
        "comment": "내용" (optional),
    },
    ...
]
```

## Example

요청: GET - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/107302456767622872057/feeds/of/2020-11-09`

결과: 200,

```json
[
    {
        "S3Object": {
            "Bucket": "dada-107302456767622872057",
            "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
        },
        "date": "2020-11-09T09:08:40",
        "tags": [
            "Alcohol",
            "Beverage",
            "Burger",
            "Coffee Cup",
            "Cup",
            "Drink",
            "Food",
            "Meal",
            "Pottery"
        ]
    }
]
```

