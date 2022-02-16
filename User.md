# Etc

## _직군 등록_

<br/>
해당 유저의 직군을 등록한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
POST /api/user/job-gorup
Host: localhost:3000
```

* Header

| name | type | description | null |
| --- | --- | --- | --- |
| Authorization | string | access token을 담아서 요청 | X |

```
Authorization: Bearer {ACCESS_TOKEN}
```

* Body

| name | type | description | null |
|---|---|---|---|
| names | string[] | 해당 직군 배열 | X |

```
{
    names: ["직군1", "직군2", "직군3", ...]
}
```

### Response

* 직군 생성 성공
```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "직군 생성 성공",
    "response": null
}
```

* 토큰 관련한 에러 발생 시
```
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "유효하지 않은 토큰입니다.",
    "response": null,
    "error": "BadRequestException"
}
```

* 그 외 에러가 발생한 경우
```
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "직군 생성 실패",
    "response": null,
    "error": {ERROR}
}
```

---

## _연차 등록_

<br/>
해당 유저의 연차를 등록한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
POST /api/user/career-year
Host: localhost:3000
```

* Header

| name | type | description | null |
| --- | --- | --- | --- |
| Authorization | string | access token을 담아서 요청 | X |

```
Authorization: Bearer {ACCESS_TOKEN}
```

* Body

| name | type | description | null |
|---|---|---|---|
| year | string | 연차 | X |

```
{
    year: "1년차 미만"
}
```

### Response

* 연차 등록 성공
```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "연차 등록 성공",
    "response": null
}
```

* 토큰 관련한 에러 발생 시
```
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "유효하지 않은 토큰입니다.",
    "response": null,
    "error": "BadRequestException"
}
```

* 그 외 에러가 발생한 경우
```
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "연차 등록 실패",
    "response": null,
    "error": {ERROR}
}
```