# Career Model

## _커리어 모델 생성_

<br/>
커리어 모델을 생성한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
POST /career-model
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
HTTP/1.1 201 Created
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

---

## _커리어 모델 조회_

<br/>
커리어 모델을 조회한다.<br/>
기타 역량을 포함한 모든 커리어 모델을 참조하여 리턴한다.  

요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
GET /career-model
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

* 모델 조회 성공

| name | type | description |
|---|---|---|
| email | string | 사용자 이메일 |
| nickname | string | 사용자 닉네임 |
| id | integer | 사용자 인덱스 번호 |
| careerModel | object | 커리어 모델 (primary, secondary) |
| otherCategories | object[] | 기타 역량 |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "커리어 모델 조회 성공",
    "response": {
        "email": ,
        "nickname": ,
        "id": ,
        "careerModel": {
            "type": 커리어 모델 타입,
            "title": 로드맵 제목,
            "primaryTag": primary 역량,
            "secondaryTag": secondary 역량 (없으면 null),
            "id": 커리어 모델 인덱스 번호
        },
        "otherCategories": [
            {
                "tag": 기타 역량,
                "id": 기타 역량 인덱스 번호
            },
            ...
        ]
    }
}
```

---

## _로드맵 제목 수정_

<br/>
로드맵 제목을 수정한다.<br/>
요청시 헤더에 access token을 넣어 요청한다.<br/>
<br/>

### Request
```
PATCH /career-model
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
| id | integer | 수정할 로드맵의 고유 인덱스 번호 | X |
| title | string | 수정할 로드맵의 제목 | X |

```
{
    "id": 3,
    "title": "수정된 제목"
}
```

### Response

* 모델 조회 성공

| name | type | description |
|---|---|---|
| email | string | 사용자 이메일 |
| nickname | string | 사용자 닉네임 |
| id | integer | 사용자 인덱스 번호 |
| careerModel | object | 커리어 모델 (primary, secondary) |
| otherCategories | object[] | 기타 역량 |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "커리어 모델 조회 성공",
    "response": {
        "email": ,
        "nickname": ,
        "id": ,
        "careerModel": {
            "type": 커리어 모델 타입,
            "title": 로드맵 제목,
            "primaryTag": primary 역량,
            "secondaryTag": secondary 역량 (없으면 null),
            "id": 커리어 모델 인덱스 번호
        },
        "otherCategories": [
            {
                "tag": 기타 역량,
                "id": 기타 역량 인덱스 번호
            },
            ...
        ]
    }
}
```

---

# Skill List

## _스킬 데이터 (스킬 선택 페이지에서 사용)_
  
<br/>

![skill_page](./img/choose_skill_page.png)

스킬을 선택하는 페이지에서 사용한다.<br/>
따로 요청할 내용은 없다.<br/>
<br/>

### Request

```
GET /career-model/skill
Host: http://3.39.56.223:3000
```

### Response

* 스킬 리스트 조회 성공

| name | type | description |
|---|---|---|
| name | string | 스킬 이름 |
| full_name | string | 스킬 풀네임 |
| desc | string | 스킬 설명 |

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "success": true,
    "message": "스킬 조회 성공",
    "response": [
        {
            "name": "UXD",
            "full_name": "UX Design",
            "desc": "UX Design은 사용자가 제품, 서비스 등을 이용하면서 느끼는 모든 경험을 사용자 관점에서 설계합니다."
        },
        ...
    ]
}
```