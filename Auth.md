# Kakao

## _카카오 로그인_

<br/>
호출 시 해당 플랫폼의 로그인 사이트로 리다이렉트  
정보 제공 동의가 완료되면 /api/auth/kakao/callback으로 리다이렉트된다.

<br/>

![kakao](./img/kakao.png)

<br/>
<br/>

### Request
```
GET /api/auth/kakao
Host: http://13.209.35.135:3000
```

### Response
* Redirect 성공
```
HTTP/1.1 302 Found

URI: /oauth/authorize?response_type=code&redirect_uri={REDIRECT_URI}&client_id={REST_API_KEY}
Host: kauth.kakao.com

위의 링크로 redirect
```

---

## _카카오 로그인 callback_

<br/>
/api/auth/kakao에서 로그인과 정보 제공 동의 과정이 완료되면 리다이렉트되는 URI이다.<br/>
로그인에 성공하면 httpOnly 쿠키에 refresh token을 담는다.<br/>
<br/>

### Request
```
GET /api/auth/kakao/callback
Host: http://13.209.35.135:3000
```

### Response

| name | type | description |
|---|---|---|
| accessToken | string | 서버에서 발급한 access token |
| nickname | string | 로그인한 사용자의 닉네임 |
| email | string | 로그인한 사용자의 이메일 |

* 로그인 성공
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

## ~~_카카오 로그아웃 (사용 중지)_~~

<br/>
access token, refresh token을 모두 만료시킨다.<br/>
더 이상 대상 사용자의 정보로 카카오 API를 호출할 수 없도록 한다.<br/>
호출 성공시 아래와 같은 로그아웃 창이 뜬다.

![kakaologout](./img/kakao_logout.png)
<br/>
<br/>

### Request
```
GET /api/auth/kakao/logout
Host: http://13.209.35.135:3000
```

### Response
* Redirect 성공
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

![naver](./img/naver.png)
<br/>

### Request
```
GET /api/auth/naver
Host: http://13.209.35.135:3000
```

### Response
* Redirect 성공
```
HTTP/1.1 302 Found

URI: /oauth2.0/authorize?session=false&property=user&response_type=code&redirect_uri={REDIRECT_URI}&client_id={CLIENT_ID}
Host: nid.naver.com

위의 링크로 redirect
```

---

## _네이버 로그인 callback_

<br/>
/api/auth/naver에서 로그인과 정보 제공 동의 과정이 완료되면 리다이렉트되는 URI이다.<br/>
로그인에 성공하면 httpOnly 쿠키에 refresh token을 담는다.<br/>
API 요청 실패시에는 에러 코드와 에러메시지가 전송된다.<br/><br/>

성공<br/>
/api/auth/naver/callback?code={code값}&state={state값}<br/><br/>

실패<br/>
/api/auth/naver/callback?state={state값}&error={에러코드값}&error_description={에러메시지}<br/>
<br/>

### Request
```
GET /api/auth/naver/callback
Host: http://13.209.35.135:3000
```

### Response

| name | type | description |
|---|---|---|
| accessToken | string | 서버에서 발급한 access token |
| id | string | 로그인한 사용자의 id |
| email | string | 로그인한 사용자의 이메일 |

* 로그인 성공
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    success: true,
    message: "네이버 로그인 성공",
    response: {
        accessToken: {ACCESS_TOKEN},
        id: ex,
        email: ex@example.com
    }
}
```

---

## ~~_네이버 로그아웃 (미완) (사용 중지)_~~

<br/>
네이버 로그아웃에 대한 별도의 api가 없으며 사용자가 직접 네이버 서비스에서 로그아웃 하도록 처리해야함.<br/>
이유는 이용자 보호를 위해 정책상 네이버 이외의 서비스에서 네이버 로그아웃을 수행하는 것을 허용하지 않고 있기 때문<br/>
<br/>

### Request

### Response

---

# Google

## _구글 로그인_

<br/>
호출 시 해당 플랫폼의 로그인 사이트로 리다이렉트<br/>
완료되면 /api/auth/google/callback으로 리다이렉트된다.<br/>

![google](./img/google.png)
<br/>

### Request
```
GET /api/auth/google
Host: http://13.209.35.135:3000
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
GET /api/auth/google/callback
Host: http://13.209.35.135:3000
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