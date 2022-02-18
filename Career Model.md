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
| otherTag | string[] | 기타 역량 선택 (T, PI 모델 선택시) (1~3개) | O |

```
{
    type: shape model,
    primaryTag: primary 역량,
    secondaryTag: PI 모델 선택시에만,
    otherTag: [ "UXD", "UXR", "UXW" ]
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

* token이나 잘못된 데이터를 요청한 경우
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