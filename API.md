# Intro
We're make serverless backend, using serverless framework.
Also we use AWS Lambda, S3, DynamoDB, API Gateway, etc.

This page is describe about our rest api, for our app.

# APIs

BASE URL : https://fdonrkhu46.execute-api.us-east-1.amazonaws.com/dev

- [Create Feed](api/Create Feed) : 새로운 피드를 생성한다.
- [List Feed](api/List Feed) : 특정 날짜의 피드 목록을 조회한다.
- [Get Feed](api/Get Feed) : 특정 피드의 상세 정보를 조회한다.
- [Update Feed](api/Update Feed) : 특정 피드의 정보를 수정한다. (단, 사진 정보 제외)
- [Delete Feed](api/Delete Feed) : 특정 피드를 삭제한다.
- [Update Photo](api/Update Photo) : 특정 피드의 특정 사진 정보를 수정한다.
- [Delete Photo](api/Delete Photo) : 특정 피드의 특정 사진을 삭제한다.
