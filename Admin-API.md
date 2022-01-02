# Admin API

## 관리자 조회
파라미터로 전달하는 사용자의 관리자 여부를 조회 합니다.

### End-Point
`GET /admin`

### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| id       |  string  | 확인하려는 계정의 사용자 ID        |Required |


### Example Request
```
{
    "id": "08902c23-396d-46b5-8f7b-c2d9dfc2e829"
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 요청처리 결과코드        |
| message  |    string    |   요청처리 결과에 대한 메세지        |
| data   | string  |            |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "관리자 정보 조회에 성공하였습니다.",
  "data": ""
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "관리자 정보 조회에 실패하였습니다.",
  "data": ""
}
```

***

## 관리자 등록
파라미터로 전달하는 사용자를 관리자로 등록합니다.

### End-Point
`POST /admin`

### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| id       |  string  | 확인하려는 계정의 사용자 ID        |Required |


### Example Request
```
{
  "id": "dken-12381-asdfn",
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 요청처리 결과코드        |
| message  |    string    |   요청처리 결과에 대한 메세지        |
| data   | string  |            |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "관리자 생성에 성공하였습니다.",
  "data": ""
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "관리자 생성에 실패하였습니다.",
  "data": ""
}
```

***

## 관리자 등록 취소
파라미터로 전달하는 사용자 정보의 회원계정을 생성합니다.

### End-Point
`GET /admin`

### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| id       |  string  | 확인하려는 계정의 사용자 ID        |Required |


### Example Request
```
{
  "id": "dken-12381-asdfn",
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 요청처리 결과코드        |
| message  |    string    |   요청처리 결과에 대한 메세지        |
| data   | string  |            |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "관리자 정보 조회에 성공하였습니다.",
  "data": ""
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "관리자 정보 조회에 실패하였습니다.",
  "data": ""
}
```

