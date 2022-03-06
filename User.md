# User

## _유저 정보_

<br/>
해당 유저의 정보를 조회한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
POST /user
Host: http://3.39.56.223:3000
```

* Header

| name | type | description | null |
| --- | --- | --- | --- |
| Authorization | string | access token을 담아서 요청 | X |

```
Authorization: Bearer {ACCESS_TOKEN}
```

### Response

* 유저 정보 조회 성공

| name | type | description |
| --- | --- | --- |
| email | string | 사용자 이메일 |
| nickname | string | 사용자 닉네임 |
| careerYear | string | 사용자 연차 |
| id | integer | 사용자 인덱스 번호 |
| jobGroups | object[] | 사용자 직군 리스트 |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "유저와 직군 정보 조회 성공",
    "response": {
        "email": ,
        "nickname": ,
        "careerYear": ,
        "id": ,
        "jobGroups": [
            {
                "name": 직군명,
                "id": 직군 인덱스 번호
            },
            ...
        ]
    }
}
```

* 토큰 관련한 에러 발생 시
```
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "유효하지 않은 토큰입니다.",
    "response": null,
    "error": "BadRequestException"
}
```

---

# Etc

## _직군 등록_

<br/>
해당 유저의 직군을 등록한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
POST /user/job-gorup
Host: http://3.39.56.223:3000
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
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "직군 생성 성공",
    "response": null
}
```

* 토큰 관련한 에러 발생 시
```
HTTP/1.1 401 Unauthorized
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
POST /user/career-year
Host: http://3.39.56.223:3000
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
HTTP/1.1 401 Unauthorized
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