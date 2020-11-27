# Update Photo

사진 정보를 수정합니다.

## Request

| 메소드 | 경로                                          |
| ------ | --------------------------------------------- |
| PUT    | users/{user}/feeds/{date}/photos/{photoIndex} |

### Header

```json
content-type: application/json
```

### Parameter

- `user` : 유저 id
- `date` : 피드 날짜 및 시각 (형식 준수 필요, ex. `2020-10-30T17:11:48`)
- `photoIndex` : 수정할 사진의 인덱스 번호 (0부터 시작)

### Body

```json
{
    "comment": "내용" (optional),
    "tags": [
        "태그",
        ...
    ]
}
```

## Success Response

변경된 결과 데이터(피드 상세)를 Body에 담아 리턴합니다.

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

- 요청: PUT - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/334353225/feeds/2020-10-30T17:11:48/photos/0`

```json
{
  "tags": [
    "Coffee Cup",
    "Cup",
    "Pottery",
    "Drink",
    "Beverage",
    "Burger",
    "Food",
    "Alcohol",
    "Meal"
  ],
  "comment": "이게 바로 데세랄의 맛"
}
```

- 결과: 200,
```json
{
  "photos": [
    {
      "S3Object": {
        "Bucket": "dada-107302456767622872057",
        "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
      },
      "comment": "이게 바로 데세랄의 맛",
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
      "unixTime": 1604912920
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