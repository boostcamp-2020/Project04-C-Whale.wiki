## User
| Method | url                                      | description                       |
| ------ | ---------------------------------------- | --------------------------------- |
| GET    | api/user/oauth/naver | naver 아이디로 로그인 |
| GET    | api/user/me          | 사용 중인 user의 정보 확인 |

## User GET API (naver 아이디로 로그인)

URL
```
GET /api/user/oauth/
```

redirect URL의 query값으로 token이 넘어온다.

Response Description
```
| Name   |    Type |     Description  |
| :-------------  |:--------------|:--------------|
| **token** |   **QUERY_STRING** | jwt token string |
```

## User GET API (사용중인 user의 정보 확인)

URL
```
GET /api/user/me
```

Response
```
{
    id: 1,
    name: "tony",
    email: "aaa@aaa",
}
```

Response Description
```
| Name   |    Type |     Description  |
| :-------------  |:--------------|:--------------|
| **name** |   **STRING** | 사용자 이름 또는 닉네임 |
| **email** |   **STRING** | 사용자 이메일 주소 |
```