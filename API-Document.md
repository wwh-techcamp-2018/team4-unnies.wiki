# Example(배민찬에서 썼던 양식 일단 가져옴)
## User

### 회원가입

사용자(관리자는 회원가입 API가 존재하지 않는다)

#### Request

```
POST /users
```

Parameter | Type | Required | Default | Description
--------- | ---- | -------- | ------- | -----------
email | String | true | | 회원가입에 사용할 이메일 주소. `문자/숫자 조합@도메인` 형식을 따라야 한다
name | String | true | | 최소 2자 이상 16자 이하의 숫자와 특수문자를 제외한 문자열
password | String | true | | 영문/숫자/특수문자 조합으로 8자 이상 16자 이하의 문자열
password-check | String | true | | 비밀번호 확인을 위한 값으로 password와 같아야 한다
phone | String | true | | 000-0000-0000 형식의 문자열

#### Response

```
HTTP/1.1 201 Created
Location: https://www.example.com/users/1
```

### 로그인

#### Request

사용자/관리자 공통

```
POST /users/login
```

Parameter | Type | Required | Default | Description
--------- | ---- | -------- | ------- | -----------
email | String | true | | 회원가입에 사용할 이메일 주소. `문자/숫자 조합@도메인` 형식을 따라야 한다
password | String | true | | 영문/숫자/특수문자 조합으로 8자 이상 16자 이하의 문자열

#### Response

Name | Type | Description
---- | ---- | -----------
data | object | User의 이름을 반환합니다. 나중에 다른 정보가 추가될 수 있습니다.
error | [error object](#error) | 요청 실패시 에러 코드와 메시지를 반환합니다.

### 로그아웃

#### Request

사용자/관리자 공통

```
GET /users/logout
```

#### Response

```
HTTP/1.1 200 OK
```

### Example - curl

#### Request

```
curl -X "GET" "https://www.example.com/products" \
     -H "Content-Type: application/json"
```

#### Response

```
HTTP/1.1 200 OK

{
  "result": [
    {
      "id": "sMcLuK5eV8",
      "name": "kimchi",
      ... more columns
    },
    ... more items
  ],
  "message": "OK"
}
```

#### error

Code | Message
---- | ----
E1(예) | 아이디가 중복됩니다

_swagger로 대체 가능한지 논의 필요_