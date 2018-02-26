### View a Task
### URL
http://localhost/boards/{boardId}/tasks/{taskId}

### Http Method
GET

### Headers

None.

### Http Status Codes
- 404: Task not found

### Request 
- Request
```bash
curl -X GET http://localhost/boards/1/tasks/5a9441f747845e001c5e47d3
```
- Response
```json
{
    "_id": "5a9441f747845e001c5e47d3",
    "updated_at": "2018-02-26T17:20:55.112Z",
    "created_at": "2018-02-26T17:20:55.112Z",
    "title": "test title",
    "description": "test description",
    "__v": 0,
    "points": 19
}
```

