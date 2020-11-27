# Update Feed

사진 정보를 제외한 피드 정보를 수정합니다.

## Request

| 메소드 | 경로                      |
| ------ | ------------------------- |
| PUT    | users/{user}/feeds/{date} |

### Header

```json
content-type: application/json
```

### Parameter

- `user` : 유저 id
- `date` : 피드 날짜 및 시각 (형식 준수 필요, ex. `2020-10-30T17:11:48`)

### Body

```json
{
  "location": "장소" (optional),
  "S3Object": {
    "Bucket": "파일이 저장된 버킷 이름",
    "Key": "파일 경로명"
  },
  "title": "피드 제목" (optional),
  "contents": "내용" (optional),
  "tags": [
  	"태그",
    ...
  ]
}
```

## Success Response

변경된 결과 데이터를 Body에 담아 리턴합니다.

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
  "contents": "내용" (optional),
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
  ],
}
```

## Example

- 요청: PUT - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/107302456767622872057/feeds/2020-11-09T09:08:40`

```json
{
  "title": "엄청난데세랄!",
  "S3Object": {
    "Bucket": "dada-107302456767622872057",
    "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
  },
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
```
  
- 결과: 200,

```json
{
  "photos": [
    {
      "date": "2020-11-09T09:08:40",
      "S3Object": {
        "Bucket": "dada-107302456767622872057",
        "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
      },
      "unixTime": 1604912920,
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