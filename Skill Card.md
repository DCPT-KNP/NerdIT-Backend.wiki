# Skill Card

## _스킬 카드 생성_

<br/>
커리어 모델에 따른 스킬 카드 리스트를 생성한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
POST /api/skill-card
Host: http://13.209.35.135:3000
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
| primaryTag | string | 해당 유저의 primary 역량 | X |
| seondaryTag | string | 해당 유저의 secondary 역량 (PI 모델 선택시에만) | O |
| otherTag | string[] | 해당 유저의 기타 역량 리스트 | O |

```
{
    primaryTag: primary 역량,
    secondaryTag: PI 모델 선택시에만,
    otherTag: [ "UXD", "UXR", "UXW" ]
}
```

### Response

* 스킬 카드 생성 성공
```
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "스킬 카드 생성 성공",
    "response": null
}
```

* token이 만료됐거나 이상이 있는 경우
```
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "토큰이 만료되었습니다.",
    "response": null,
    "error": {
        "code": 401,
        "message": "토큰이 만료되었습니다."
    }
}
```

---

## _스킬 카드 조회_

<br/>
커리어 모델에 따른 스킬 카드 리스트를 조회한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
GET /api/skill-card
Host: http://13.209.35.135:3000
```

* Header

| name | type | description | null |
| --- | --- | --- | --- |
| Authorization | string | access token을 담아서 요청 | X |

```
Authorization: Bearer {ACCESS_TOKEN}
```

### Response

* 스킬 카드 조회 성공

| name | type | description |
| --- | --- | --- |
| email | string | 사용자 이메일 |
| nickname | string | 사용자 닉네임 |
| id | integer | 사용자 인덱스 번호 |
| skillCards | object[] | 각 역량에 따른 스킬 카드 리스트 |
| status | enum | 해당 스킬 카드의 진행 여부<br/>(Not Started, In Progress, Done) |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "스킬 카드 조회 성공",
    "response": {
        "email": ,
        "nickname": ,
        "id": ,
        "skillCards": [
            {
                "uuid": 스킬 카드 uuid,
                "tag": 해당 스킬 카드의 태그,
                "title": 스킬 카드의 제목,
                "description": 스킬 카드 설명,
                "tip": 해당 스킬 카드에 대한 팁,
                "status": 스킬 카드 진행 여부
            },
            ...
        ]
    }
}
```

* token이 만료됐거나 이상이 있는 경우
```
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "토큰이 만료되었습니다.",
    "response": null,
    "error": {
        "code": 401,
        "message": "토큰이 만료되었습니다."
    }
}
```

---

## _스킬 카드 진행 여부 수정_

<br/>
특정 스킬 카드를 uuid로 조회하여 진행 여부를 바꾼다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
PATCH /api/skill-card
Host: http://13.209.35.135:3000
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
| --- | --- | --- | --- |
| uuid | string | 해당 스킬 카드의 uuid | X |
| status | enum | 해당 스킬 카드의 진행 여부<br/>(Not Started, In Progress, Done) | X |

```
{
    "uuid": ,
    "status":
}
```

### Response

* 스킬 카드 진행 상황 수정 완료

| name | type | description |
| --- | --- | --- |
| uuid | string | 해당 스킬 카드의 uuid |
| tag | string | 해당 스킬 카드의 역량 |
| title | string | 해당 스킬 카드의 제목 |
| description | string | 해당 스킬 카드의 설명 |
| tip | string | 해당 스킬 카드의 팁 |
| status | enum | 해당 스킬 카드의 진행 여부 (변경 완료된 상태)<br/>(Not Started, In Progress, Done) |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "스킬 카드 진행 상황 수정 완료",
    "response": {
        "uuid": ,
        "tag": ,
        "title": ,
        "description": ,
        "tip": ,
        "status": 
    }
}
```

* token이 만료됐거나 이상이 있는 경우
```
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "토큰이 만료되었습니다.",
    "response": null,
    "error": {
        "code": 401,
        "message": "토큰이 만료되었습니다."
    }
}
```

---

# Mission (작성 미완)

## _미션 추가 (작성 미완)_

<br/>
해당 스킬 카드에 대한 미션을 등록한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
PATCH /api/skill-card
Host: http://13.209.35.135:3000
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
| --- | --- | --- | --- |
| uuid | string | 해당 스킬 카드의 uuid | X |
| title | string | 해당 스킬 카드의 제목 | X |

```
{
    "uuid": ,
    "title":
}
```

### Response

* 스킬 카드 진행 상황 수정 완료

| name | type | description |
| --- | --- | --- |
| uuid | string | 해당 스킬 카드의 uuid |
| tag | string | 해당 스킬 카드의 역량 |
| title | string | 해당 스킬 카드의 제목 |
| description | string | 해당 스킬 카드의 설명 |
| tip | string | 해당 스킬 카드의 팁 |
| status | enum | 해당 스킬 카드의 진행 여부 (변경 완료된 상태)<br/>(Not Started, In Progress, Done) |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "스킬 카드 진행 상황 수정 완료",
    "response": {
        "uuid": ,
        "tag": ,
        "title": ,
        "description": ,
        "tip": ,
        "status": 
    }
}
```

* token이 만료됐거나 이상이 있는 경우
```
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8

{
    "success": false,
    "message": "토큰이 만료되었습니다.",
    "response": null,
    "error": {
        "code": 401,
        "message": "토큰이 만료되었습니다."
    }
}
```

---