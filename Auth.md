# Kakao

## _카카오 로그인_

<br/>
호출 시 해당 플랫폼의 로그인 사이트로 리다이렉트  
정보 제공 동의가 완료되면 /api/auth/kakao/callback으로 리다이렉트된다.
<br/>
<br/>

### Request
```
GET /api/auth/kakao
Host: localhost:3000
```

### Response

```
HTTP/1.1 302 Found

URI: /oauth/authorize?response_type=code&redirect_uri={REDIRECT_URI}&client_id={REST_API_KEY}
Host: kauth.kakao.com

위의 링크로 redirect
```

---

## _카카오 로그인 callback_

<br/>
로그인에 성공하면 httpOnly 쿠키에 refresh token을 담는다.
<br/>
<br/>

### Request
```
GET /api/auth/kakao/callback
Host: localhost:3000
```

### Response

| name | type | description |
|---|---|---|
| accessToken | string | kakao에서 발급한 access token |
| nickname | string | 로그인한 사용자의 닉네임 |
| email | string | 로그인한 사용자의 이메일 |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    success: true,
    message: "카카오 로그인 성공",
    response: {
        accessToken: {ACCESS_TOKEN},
        nickname: ex,
        email: ex@example.com
    }
}
```

---

## _Token 만료_

<br/>
access token, refresh token을 모두 만료시킨다.<br/>
더 이상 대상 사용자의 정보로 카카오 API를 호출할 수 없도록 한다.<br/>
호출 성공시 아래와 같은 로그아웃 창이 뜬다.

[img]
<br/>
<br/>

### Request
```
GET /api/auth/kakao/logout
Host: localhost:3000
```

### Response

```
HTTP/1.1 302 Found

URI: /oauth/logout?client_id={REST_API_KEY}&logout_redirect_uri={LOGOUT_REDIRECT_URI}
Host: kauth.kakao.com

위의 링크로 redirect
```

---

# Naver

## _네이버 로그인_

<br/>
호출 시 해당 플랫폼의 로그인 사이트로 리다이렉트<br/>
정보 제공 동의가 완료되면 /api/auth/naver/callback으로 리다이렉트된다.<br/>
<br/>

### Request
```
GET /api/auth/naver
Host: localhost:3000
```

### Response
```
HTTP/1.1 302 Found

URI: /oauth2.0/authorize?session=false&property=user&response_type=code&redirect_uri={REDIRECT_URI}&client_id={CLIENT_ID}
Host: nid.naver.com

위의 링크로 redirect
```