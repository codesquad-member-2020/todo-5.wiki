# 토큰기반 인증 방법 - JWT

## 기존 서버 기반 인증 방식의 문제

### 세션

- 사용자 정보를 서버의 메모리에 저장하기 때문에 사용자가 증가하면 서버의 자원들이 부족하게 된다. 이를 해결하기 위해서 서버의 확장이 불가피하다.

### 확장성

- 세션은 또한 확장의 문제를 가지고 있는데, 서버를 확장할 경우 사용자는 한대의 서버로만 요청을 보내는 것이 아니라 서로 다른 서버로 요청을 보내게 되는 경우가 생긴다. 이 때 서버 측에서는 세션 동기화 작업을 지속적으로 해야 한다.



## 토큰 기반 인증

### Stateless 서버

- 사용자의 요청이 이전 요청과 어떠한 관계와 종속이 되지 않는 서버

### Oauth 토큰

- Oauth 인증 과정에서 발급되는 토큰의 경우 특별한 정보를 가지고 있지 않은 Random 값을 가지므로 서버에서 토큰과 관련된 정보를 찾아야 한다.

### Claim 토큰

- 토큰에 인증 정보가 담겨 있으므로 관련된 정보를 서버에서 다시 검색해야 하는 부담이 없다.

```json
{
  "id": 1,
  "name": "museop",
  "age": 10,
  "job": "student"
}
```

- 토큰을 기반으로 인증하므로 stateless 라 할 수 있으며 사용자의 정보를 따로 저장하거나 유지 할 필요가 없다.



## JWT

- JSON 형태의 토큰으로 Http Header 또는 URL 파라미터로 전달이 가능하다.
- 모든 필요한 정보를 JSON 형태로 저장하고 있기 때문에 서버에서는 클라이언트의 정보를 저장 및 관리 할 필요가 없다.
- Sign 정보가 담겨 있기 때문에 클라이언트가 바뀌었는지 검증이 가능하다.

### 구조

```
			hhhhh  . 		bbbbb  .   cccccc
     (Header)   (Payload)   (Signature)
```



### Header

```json
{
  "typ": "JWT",
  "alg": "HS256"
}
```

- typ : 토큰의 타입
- alg : 해시 알고리즘 타입



### payload

- 토큰에 포함 될 정보가 담기는 곳 하나의 key, value 쌍을 claim이라 한다.

```json
[Example]
{
	"name": codesquad,
  "password": codesqaud,
  "group": todo5
}
```



*Registered Claim*

- 앱의 서비스에 필요한 정보가 아닌 토큰의 정보를 표현하기 위한 claim
- iss : 토큰 발급자
- sub : 토큰 제목
- aud : 토큰 대상자
- exp : 토큰 만료시간
- iat : 토큰 발급 시간
- jti : JWT 고유 식별자

*Public Claim*

- 충돌이 방지된 이름을 가지고 있어야 하는데, 충돌을 방지하기 위해 클레임 이름을 URI 형식으로 짓는다.

*Private Claim*

- 서비스에 필요한 정보들이 포함되는 claim



### signature

- 토큰의 내용이 위변조 되지 않았음을 증명하는 정보
- 헤더의 인코딩 값과 정보의 인코딩 값을 합친 후 주어진 비밀키로 해쉬를 하여 생성한다.

```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```



*HMAC 서명 방법*

- JWT 토큰의 header와 claim을 인코딩한 것을 다시 비밀키를 이용하여 해싱하는 방식
- 비밀키가 없으면 새로운 HMAC을 만들 수 없으며 복호화가 불가능

### JWT 만료시간

- 한번 발급된 토큰은 값을 수정하거나 폐기가 불가능하다.
- 그러므로 토큰을 잘못 발행하더라도 Signature만 맞다면 사용 가능한 토큰으로 인식한다.
- 따라서 Expire time을 명시 하여 토큰을 재발행 하도록 한다.



## 인증 방법 결정

### HTTP 요청시의 인증 정보의 위치

- GET을 포함한 모든 HTTP 요청에서 사용이 가능해야 한다.
- 클라이언트가 쉽게 저장하고 HTTP 요청 시에 쉽게 데이터를 실어줄 수 있어야 한다.

*Options*

- request body
- query parameter
- Cookie 헤더
- Authorization 헤더

### Authorization 헤더

- 인증 데이터는 메타데이터 성격 (따라서 request body X)
- GET, HEAD, DELETE, TRACE 는 request body를 사용할 수 없다.

## 인증 값

```
Authorization 헤더는 
						<type> <credentials>
의 형태를 따른다.
```

```
[Example]

GET /resource HTTP/1.1 Host: server.example.com Authorization: Bearer mF_9.B5f-4.1JqM
```

```
[Example2]
HTTP/1.1
 
GET /secure-resource
 
Host: https://yourapplication.com
 
Authorization: Bearer eyJraWQiOiIzMUUzRDZaM0xaMVdFSEJGWVRQRksxRzY4IiwiYWxnIjoiSFMyNTYifQ.eyJqdGkiOiI2a3NjVFMyUjZuYlU3c1RhZ0h0aWFXIiwiaWF0IjoxNDQ1ODU0Njk0LCJpc3MiOiJodHRwczovL2FwaS5zdG9ybXBhdGguY29tL3YxL2FwcGxpY2F0aW9ucy8zUUlNbEpLS04yd2hHQ1l6WFh3MXQ4Iiwic3ViIjoiaHR0cHM6Ly9hcGkuc3Rvcm1wYXRoLmNvbS92MS9hY2NvdW50cy8xeG15U0dLMXB5VVc1c25qOENvcmU1IiwiZXhwIjoxNDQ1ODU4Mjk0LCJydGkiOiI2a3NjVE9pTUNESVZWM05qVTIyUnlTIn0.VJyMOicMOdcOCtytsx4hoPHy3Hl3AfGNfi2ydy8AmG4
```

- /secure-resource : 접근 path

- https://yourapplication.com : 접근 서버
