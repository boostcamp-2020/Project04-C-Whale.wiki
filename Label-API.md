## Label

| Method | URL                                      | Description                       |
| ------ | ----------------------------------------- | ------------------------------- |
| GET    | api/label | label 전체 조회 |
| POST   | api/label | label 생성 | 
| PUT | api/label/:labelId | label 수정 |
| DELETE | api/label/:labelId | label 삭제 |

## Label Get API
URL
```
GET /api/label
```
Response
```
{
    labels:
    [
        {
            id: 1,
            title: '라벨 1',
            color: '#FFFFFF'
        }
    ]
}
```

Response Description
| Name   |    Type |     Description  |
| :-------------  |:--------------|:--------------|
| **labels** |   **Array** |  라벨 배열 |
| **title** |   **STRING** |  라벨 제목 |
| **color** |   **STRING** |  라벨 색상 |

## Label Post API
URL
```
POST /api/label
```
Request
```
{
    title : '라벨 1',
    color : '#FFFFFF',
}
```

Request Description
| Name          | Required        | Type       | Description                                                  |
| :------------ | :-------------- | :--------- | :----------------------------------------------------------- |
| title    | **REQUIRED**    | **STRING**   | 생성할 라벨의 제목 |
| color    | **REQUIRED**    | **STRING**   | 생성할 라벨의 색상 |

Response
```
{
    message : 'ok'
}
```

Response Description
| Name   |    Type |     Description  |
| :-------------  |:--------------|:--------------|
| **message** |   **STRING** |  생성에 성공했다는 의미의 'ok ' |

## Label Put API
URL
```
PUT /api/label/labelId
```
Request
```
{
    title : '라벨 1',
    color : '#FFFFFF',
}
```

Request Description
| Name          | Required        | Type       | Description                                                  |
| :------------ | :-------------- | :--------- | :----------------------------------------------------------- |
| title    | **REQUIRED**    | **STRING**   | 수정할 라벨의 제목 |
| color    | **REQUIRED**    | **STRING**   | 수정할 라벨의 색상 |

Response
```
{
    message : 'ok'
}
```

Response Description
| Name   |    Type |     Description  |
| :-------------  |:--------------|:--------------|
| **message** |   **STRING** | 수정에 성공했다는 의미의 'ok ' |


## Label Delete API
URL
```
DELETE /api/label/:labelId
```

Request Description
| Name          | Required        | Type       | Description                                                  |
| :------------ | :-------------- | :--------- | :----------------------------------------------------------- |
| labelId    | **REQUIRED**    | **QUERY_STRING** | 수정할 라벨의 UUID |

Response
```
    {
        message:' ok'
    }
```

Response Description
| Name   |    Type |     Description  |
| :-------------  |:--------------|:--------------|
| **message** |   **STRING** | 삭제에 성공했다는 의미의 'ok ' |