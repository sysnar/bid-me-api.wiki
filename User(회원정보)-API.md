
# User(회원정보) API

## 회원정보 조회
파라미터로 전달하는 회원ID와 일치하는 회원의 정보를 조회합니다.

### End-Point
`GET /user`

### Request Header
| Header   |  Description | Requirement  |
|-------------|:-------------:|:-------------:|
| Authorization       |  사용자 인증 수단, 액세스 토큰 값 <br> Authorization: Bearer {ACCESS_TOKEN}        |Required |


### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| id     |    string    |   조회하려는 사용자 ID, uuid로 고정        |Required|
| password    | string  |    생성되는 계정의 비밀번호        |Required|

### Example Request
```
{
  "id": "{USER_ID}",
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 생성되는 계정의 사용자 ID        |
| message  |    string    |   생성되는 계정의 이메일 - 해당 주소로 인증메일 발송        |
| data   | string  |    생성되는 계정의 비밀번호        |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "회원가입에 성공하였습니다.",
  "data": ""
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "회원가입에 실패하였습니다.",
  "data": ""
}
```

*** 

## 회원정보 수정
파라미터로 전달하는 사용자 정보로 회원정보를 수정합니다.

### End-Point
`PUT /user`

### Request Header
| Header   |  Description | Requirement  |
|-------------|:-------------:|:-------------:|
| Authorization       |  사용자 인증 수단, 액세스 토큰 값 <br> Authorization: Bearer {ACCESS_TOKEN}        |Required |


### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| id     |    string    |   조회하려는 사용자 ID, uuid로 고정        |Required|
| name    | string  |    수정하고자 하는 계정명        |Required|
| email    | string  |    수정하고자 하는 계정 이메일 주소        |Required|
| password    | string  |    수정하고자 하는 계정 비밀번호        |Required|

### Example Request
```
{
  "id": "{USER_ID}",
  "name": "ksyksy",
  "email": "sysnar@google.com",
  "password": "thesecretpw"
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 생성되는 계정의 사용자 ID        |
| message  |    string    |   생성되는 계정의 이메일 - 해당 주소로 인증메일 발송        |
| data   | string  |    생성되는 계정의 비밀번호        |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "회원정보 수정에 성공하였습니다.",
  "data": ""
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "회원정보 수정에 실패하였습니다.",
  "data": ""
}
```

*** 

## 회원탈퇴
파라미터로 전달하는 사용자 ID와 일치하는 회원계정을 삭제합니다.

### End-Point
`DELETE /user`

### Request Header
| Header   |  Description | Requirement  |
|-------------|:-------------:|:-------------:|
| Authorization       |  사용자 인증 수단, 액세스 토큰 값 <br> Authorization: Bearer {ACCESS_TOKEN}        |Required |


### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| id     |    string    |   조회하려는 사용자 ID, uuid로 고정        |Required|


### Example Request
```
{
  "id": "{USER_ID}",
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 회원정보 삭제처리 결과코드        |
| message  |    string    |   회원정보 삭제결과 메세지        |
| data   | string  |            |

### Example Response
성공시 - `HTTP/1.1 200 OK` 
```
{
  "statusCode": "OK",
  "message": "회원정보 삭제에 성공하였습니다.",
  "data": ""
}
```
실패시 - `500 Error`
```
{
  "statusCode": "SERVER_ERROR",
  "message": "회원정보 삭제에 실패하였습니다.",
  "data": ""
}
```