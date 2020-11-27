# Create Feed

새로운 피드를 등록합니다.

## Request

| 메소드 | 경로               |
| ------ | ------------------ |
| POST   | users/{user}/feeds |

### Header

```json
content-type: application/json
```

### Parameter

- `user` : 유저 id

### Body

```json
{
  "date": "날짜 및 시각",
  "title" : "제목",
  "contents" : "내용",
  "photos": [ 
    {
      "Bucket": "파일이 저장된 버킷 이름",
      "Key": "파일 경로명"
    },
    ...
  ]
}
```

## Success Response

생성된 결과 데이터를 Body에 담아 리턴합니다.

### Status code

200 OK

### Body

```json
{
  "user": "유저 id",
  "date": "날짜 및 시각",
  "title" : "제목",
  "contents" : "내용",
  "location": "장소 (사진의 장소 중 가장 시각이 이른 것의 장소, 없을 수도 있음)",
  "S3Object": {
    "Bucket": "파일이 저장된 버킷 이름",
    "Key": "파일 경로명"
  },
  "tags": [
    "태그",
    ...
  ],
  "photos": [
    {
      "unixTime": 사진 파일에 기록된 생성 시간(unix),
      "date": "날짜 및 시각",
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

- 요청: POST - `https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev/users/107302456767622872057/feeds`

```json
{
  "date" : "2020-11-09T09:08:40",
  "title" : "제목입니다",
  "contents" : "내용입니다",
  "photos" : [
    {
      "Bucket": "dada-107302456767622872057",
      "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
    }
  ]
}
```
  
- 결과: 200,

```json
{
  "user": "107302456767622872057",
  "date": "2020-11-09T09:08:40",
  "title" : "제목입니다",
  "contents" : "내용입니다",
  "S3Object": {
    "Bucket": "dada-107302456767622872057",
    "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
  },
  "photos": [
    {
      "S3Object": {
        "Bucket": "dada-107302456767622872057",
        "Key": "2020-11-09/00:00:00.000/20201109_090840.jpg"
      }
      "unixTime": 1604912920,
      "date": "2020-11-09T09:08:40",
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
```

