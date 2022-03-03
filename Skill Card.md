# Skill Card

## _스킬 카드 생성_

<br/>
커리어 모델에 따른 스킬 카드 리스트를 생성한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
POST /skill-card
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
GET /skill-card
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
PATCH /skill-card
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

# Mission

## _미션 추가_

<br/>
해당 스킬 카드에 대한 미션을 등록한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
POST /skill-card/mission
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
| --- | --- | --- | --- |
| uuid | string | 해당 스킬 카드의 uuid | X |
| title | string | 해당 스킬 카드에 추가할 미션의 제목 | X |

```
{
    "uuid": ,
    "title":
}
```

### Response

* 미션 생성 성공

```
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "미션 생성 성공",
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

## _미션 리스트 조회_

<br/>
해당 스킬 카드에 대한 등록된 미션들을 조회한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
GET /skill-card/mission/:uuid
Host: http://3.39.56.223:3000
```

* Header

| name | type | description | null |
| --- | --- | --- | --- |
| Authorization | string | access token을 담아서 요청 | X |

```
Authorization: Bearer {ACCESS_TOKEN}
```

* Param

| name | type | description | null |
| --- | --- | --- | --- |
| uuid | string | 조회할 스킬 카드의 uuid | X |

### Response

* 미션 리스트 조회 성공

| name | type | description |
| --- | --- | --- |
| uuid | string | 조회한 스킬 카드의 uuid |
| tag | string | 스킬 카드의 역량 이름 |
| title | string | 스킬 카드의 제목 |
| status | string | 스킬 카드의 진행 상황 |
| missions | object[] | 해당 스킬 카드에 대한 미션 리스트 |

missions에 대한 추가 설명
| name | type | description |
| --- | --- | --- |
| missionTitle | string | 미션 제목 |
| done | boolean | 완료 여부 |
| id | integer | 미션의 고유 인덱스 번호 |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "미션 리스트 조회 성공",
    "response": {
        "uuid": ,
        "tag": ,
        "title": ,
        "status": ,
        "missions": [
            {
                "missionTitle": ,
                "done": ,
                "id":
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

## _미션 정보 수정_

<br/>
해당 스킬 카드에 대한 등록된 미션하나를 수정한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
PATCH /skill-card/mission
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
| --- | --- | --- | --- |
| id | integer | 수정할 미션의 고유 인덱스 번호 | X |
| title | string | 바꿀 미션의 제목 | O |
| done | boolean | 바꿀 미션의 완료 여부 (true가 완료, false가 미완료) | O |

```
{
    "id": 1,
    "title": 바꿀 제목,
    "done": true
}
```

### Response

* 미션 수정 성공

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "미션 수정 성공",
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

## _미션 삭제_

<br/>
해당 스킬 카드에 대한 등록된 미션하나를 삭제한다.<br/>
요청시 헤더에 Access Token을 담는다.<br/>
<br/>

### Request
```
DELETE /skill-card/mission?id={ID}
Host: http://3.39.56.223:3000
```

* Header

| name | type | description | null |
| --- | --- | --- | --- |
| Authorization | string | access token을 담아서 요청 | X |

```
Authorization: Bearer {ACCESS_TOKEN}
```

* Query

| name | type | description | null |
| --- | --- | --- | --- |
| id | integer | 삭제할 미션의 고유 인덱스 번호 | X |

### Response

* 미션 삭제 성공

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "미션 삭제 성공",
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