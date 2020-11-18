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
Response
```
{
    id : 1,
    message : 'ok'
}
```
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
Response
```
{
    id : 1,
    message : 'ok'
}
```
## Label Delete API
URL
```
DELETE /api/label/:labelId
```
Response
```
    {
        message:' ok'
    }
```