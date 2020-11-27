# Delete Feed

피드의 특정 사진을 삭제합니다.

## Request

| 메소드 | 경로                                          |
| ------ | --------------------------------------------- |
| DELETE | users/{user}/feeds/{date}/photos/{photoIndex} |

### Header

```json
content-type: application/json
```

### Parameter

- `user` : 유저 id
- `date` : 피드 날짜 및 시각 (형식 준수 필요, ex. `2020-10-30T17:11:48`)
- `photoIndex` : 삭제할 사진의 인덱스 번호 (0부터 시작)

## Success Response

### Status code

200 OK

### Body

```json
{
  "user": "유저 id",
  "date": "날짜 및 시각",
  "location": "장소" (optional),
  "S3Object": {
    "Bucket": "파일이 저장된 버킷 이름",
    "Key": "파일 경로명"
  },
  "title": "피드 제목" (optional),
  "comment": "내용" (optional),
  "tags": [
      "태그",
      ...
  ],
  "photos": [
    {
      "unixTime": "사진 파일에 기록된 생성 시간(unix)",
      "date": "날짜 및 시각",
        "comment": "내용" (optional),
  	"location": "장소" (optional),
      "tags": [
   	"태그",
        ...
      ],
      "S3Object": {
        "Bucket": "파일이 저장된 버킷 이름",
        "Key": "파일 경로명"
      }
    },
    ...
  ]
}
```



## Example

요청: DELETE - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/107302456767622872057/feeds/2020-11-09T09:08:40/photos/1`

결과: 200,

```json
{
    "photos": [
        {
            "date": "2020-11-09T09:08:40",
            "comment": "이게 바로 데세랄의 맛",
            "S3Object": {
                "Bucket": "dada-107302456767622872057",
                "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
            },
            "unixTime": 1604912920,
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
    ],
    "S3Object": {
        "Bucket": "dada-107302456767622872057",
        "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
    },
    "user": "107302456767622872057",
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
    ],
    "title": "엄청난데세랄!"
}
```

(1번 인덱스의 사진이 삭제됨)