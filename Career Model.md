# Career Model

## _커리어 모델 생성_

<br/>
커리어 모델을 생성한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
POST /api/career-model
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
| type | string | shape model 선택<br/>I, T, PI | X |
| primaryTag | string | primary 역량 선택<br/>UXD, UXR, UXW, UID, IXD, BXD, GRD | X |
| secondaryTag | string | secondary 역량 선택 (PI 모델 선택시에만) | O |

```
{
    type: shape model,
    primaryTag: primary 역량,
    secondaryTag: PI 모델 선택시에만
}
```

### Response

* 모델 생성 성공
```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "커리어 모델 생성 성공",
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

* 잘못된 데이터를 요청한 경우 (정해진 데이터가 아님)
```
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "secondary 역량이 포함되어 있지 않습니다",
    "response": null,
    "error": "BadRequestException"
}
```