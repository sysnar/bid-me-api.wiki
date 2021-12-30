# Auth API

## 회원가입
파라미터로 전달하는 사용자 정보의 회원계정을 생성합니다.

### End-Point
`GET /auth/signup`

### Request Form Data
| Parameter   |      Type      |  Description | Requirement  |
|-------------|:--------------:|:-------------:|:-------------:|
| name       |  string  | 생성되는 계정의 사용자 ID        |Required |
| email     |    string    |   생성되는 계정의 이메일 - 해당 주소로 인증메일 발송        |Required|
| password    | string  |    생성되는 계정의 비밀번호        |Required|

### Example Request
```
{
  "name": "ksy1234",
  "email": "ksy@google.com",
  "password": "themagickeyword"
}
```

### Response Form Data
| Parameter   |      Type      |  Description |
|-------------|:--------------:|:-------------:|
| statusCode |  string  | 생성되는 계정의 사용자 ID        |
| message  |    string    |   생성되는 계정의 이메일 - 해당 주소로 인증메일 발송        |
| data   | string  |    생성되는 계정의 비밀번호        |

### Example Response
성공시 - `200 OK` 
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

    




# 회원(User) API

```
{
asdf: 123
}
```
# 입찰공고(Bid)

# 북마크