# Bid(입찰공고) API

## 랜덤 입찰공고 조회
사용자에게 랜덤한 입찰공고 리스트를 제공합니다.

### End-Point
`GET /bid/random`

### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| 요구 파라미터 X    |   |        ||


### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 요청처리 결과코드        |
| message  |    string    |   요청처리 결과 메세지        |
| data   | string  |    랜덤한 6개의 입찰공고 데이터        |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "무작위 추천 입찰공고 정보입니다.",
  "data": {
    "id": "de85fcf1-a9ec-4f72-98da-fe2bf0f75122",
    "bidNtceNm": "2021학년도 부산삼육초등학교 통학버스 운행 용역업체 선정 재공고",
    "bidNtceDtlUrl": "https://www.g2b.go.kr:8081/ep/invitation/publish/bidInfoDtl.do?bidno=20210216596&bidseq=00&releaseYn=Y&taskClCd=5"
  },
  ....
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "입찰공고 정보 검색에 실패하였습니다.",
  "data": ""
}
```
***

## 키워드 기반 입찰공고 조회
사용자가 요청한 키워드와 유사한 입찰공고 리스트를 페이징을 포함하여 제공합니다.

### End-Point
`GET /bid/:keyword`

### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| name    | string  | 입찰공고 검색을 위한 키워드 입니다.       |Required|


### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 요청처리 결과코드        |
| message  |    string    |   요청처리 결과 메세지        |
| data   | string  |    6개의 입찰공고 데이터 및 페이징 정보        |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "{keyword}에 대한 입찰공고 정보입니다..",
  "data": {
    "id": "de85fcf1-a9ec-4f72-98da-fe2bf0f75122",
    "bidNtceNm": "2021학년도 부산삼육초등학교 통학버스 운행 용역업체 선정 재공고",
    "bidNtceDtlUrl": "https://www.g2b.go.kr:8081/ep/invitation/publish/bidInfoDtl.do?bidno=20210216596&bidseq=00&releaseYn=Y&taskClCd=5",
    ...
  },
  ....
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "입찰공고 정보 검색에 실패하였습니다.",
  "data": ""
}
```
***
