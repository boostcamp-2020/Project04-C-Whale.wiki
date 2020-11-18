## Project
### Project CRUD
| Method | url                                      | description                       |
| ------ | ----------------------------------------- | ------------------------------- |
| GET    | api/project | project 전체 조회 |
| GET    | api/project/:projectId | project 개별 조회 |
| POST   | api/project | project 생성 | 
| PATCH | api/project/:projectId | project 제목 수정 |
| PUT | api/project/:projectId | project 수정 |
| DELETE | api/project/:projectId | project 삭제 |

### Section CUD
| Method | url                                      | description                       |
| ------ | ----------------------------------------- | ------------------------------- |
| POST   | api/project/:projectId/section | section 생성 | 
| PATCH | api/project/:projectId/section/:sectionId | section 제목 수정 |
| DELETE | api/project/:projectId/section/:sectionId | section 삭제 |



## Project GET API (프로젝트 전체 조회)
URL
```
GET /api/project
```

Response
```
[
    {
        id : 1,
        title: '프로젝트 이름',
        taskCount: 3    
    }
]
```

## Project GET API (프로젝트 개별 조회)


URL
```
GET /api/project/:projectId
```

Response
```
{
    id : 1,
    title: '프로젝트 이름',
    type: 'list || board',
    sections: 
    [
        {
            id: 1,
            tasks: 
            [
                {
                    id : 1,
                    title: '작업1',
                    labels: [{id: 1, title: 'FE'},],
                    priority: {id: 1, title: '우선순위1'},
                    alarm: { ... },
                    dueDate: '2020-11-18',
                    createdAt: '2020-11-18T07:12:41.000Z',
                    updatedAt: '2020-11-18T07:12:41.000Z'
                    childTasks: [{id: 2, title: ...},{}, ...],
                }
            ]
        }
    ]
    
}

```


## Project Post API

URL
```
POST /api/project
```
Request
```
{
    title : '프로젝트 이름',
    type: 'list || board',
    isFavorite : true || false
}
```

Response
```
{
    message: 'ok',
    id: 1,
}
```

## Project Patch API
URL
```
Patch /api/project/:projectID
```
Request
```
{
    title : '새로운 프로젝트 이름', 
}
```

Response
```
{
    message: 'ok'
}
```

## Project Put API
URL
```
PUT /api/project/projectId
```
Request
```
{
    title : '프로젝트 이름',
    type: 'list || board',
    isFavorite : true || false
}
```

Response
```
{
    message: 'ok'
}
```

## Project Delete API
URL
```
DELETE /api/project/:projectId
```
Response
```
{
    message: 'ok'
}
```

## Project - Section POST API
URL
```
POST /api/project/:projectId/section
```
Request
```
{
    title : '새로운 섹션 이름', 
}
```

Response
```
{
    message: 'ok'
}
```

## Project - Section PATCH API
URL
```
PATCH /api/project/:projectId/section/:sectionId
```
Request
```
{
    title : '새로운 섹션 이름', 
}
```

Response
```
{
    message: 'ok'
}
```

## Project - Section DELETE API
URL
```
DELETE /api/project/:projectId/section/:sectionId
```
Response
```
{
    message: 'ok'
}
```