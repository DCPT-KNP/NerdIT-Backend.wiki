# 공통

서버가 발급한 모든 access token의 유효 기간은 3시간이다.

# Kakao

## _카카오 로그인_

<br/>
발급한 인가 코드를 파라미터에 담아 호출한다.<br/>
호출 성공 시 성공했다는 메시지와 함께 access token을 발급해준다.<br/>

<br/>


### Request

* Query

| name | type | description | null |
|---|---|---|---|
| code | string | 카카오에서 발급한 인가코드 | X |

```
GET /auth/kakao?code={인가 코드}
Host: http://3.39.56.223:3000
```

### Response
* 카카오 로그인 성공

| name | type | description |
|---|---|---|
| accessToken | string | 서버가 발급한 access token |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "카카오 로그인 성공",
    "response": {
        "accessToken": 
    }
}
```

---

# Naver

## _네이버 로그인_

<br/>
발급한 인증 코드를 파라미터에 담아 호출한다.<br/>
호출 성공 시 성공했다는 메시지와 함께 access token을 발급해준다.<br/>

<br/>

### Request

* Query

| name | type | description | null |
|---|---|---|---|
| code | string | 네이버에서 발급한 인가코드 | X |

```
GET /auth/naver?code={인증 코드}
Host: http://3.39.56.223:3000
```

### Response
* 네이버 로그인 성공

| name | type | description |
|---|---|---|
| accessToken | string | 서버가 발급한 access token |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "네이버 로그인 성공",
    "response": {
        "accessToken": 
    }
}
```

---

# Google

## _구글 로그인_

<br/>
호출 시 해당 플랫폼의 로그인 사이트로 리다이렉트<br/>
완료되면 /auth/google/callback으로 리다이렉트된다.<br/>

![google](./img/google.png)
<br/>

### Request
```
GET /auth/google
Host: http://3.39.56.223:3000
```

### Response
* Redirect 성공
```
HTTP/1.1 302 FOUND

URI: /o/oauth2/v2/auth/oauthchooseaccount?response_type=code&redirect_uri={REDIRECT_URI}&scope={SCOPE}&client_id={CLIENT_ID}&flowName=GeneralOAuthFlow
Host: accounts.google.com

위의 링크로 redirect
```

---

## _구글 로그인 callback_

<br/>
로그인이 성공했을때 나오는 redirect이다.<br/>
로그인에 성공하면 httpOnly 쿠키에 refresh token을 담는다.<br/>
<br/>

### Request
```
GET /auth/google/callback
Host: http://3.39.56.223:3000
```

### Response

| name | type | description |
|---|---|---|
| accessToken | string | 서버에서 발급한 access token |
| name | string | 로그인한 사용자의 이름 |
| email | string | 로그인한 사용자의 이메일 |

* 로그인 성공
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    success: true,
    message: "구글 로그인 성공",
    response: {
        accessToken: {ACCESS_TOKEN},
        name: ex,
        email: ex@example.com
    }
}
```