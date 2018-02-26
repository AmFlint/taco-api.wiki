### List tasks

### URL
http://localhost/boards/{boardId}/tasks

### Http Method
GET

### Headers

None.

### Http Status Codes

None.

### Request 
- Request
```bash
curl -X GET http://localhost/boards/1/tasks 
```
- Response
```json
[
    {
        "_id": "5a9441f747845e001c5e47d3",
        "updated_at": "2018-02-26T17:20:55.112Z",
        "created_at": "2018-02-26T17:20:55.112Z",
        "title": "test title",
        "description": "test description",
        "__v": 0,
        "points": 19
    },
    {
        "_id": "5a94426c47845e001c5e47d4",
        "updated_at": "2018-02-26T17:22:52.841Z",
        "created_at": "2018-02-26T17:22:52.841Z",
        "title": "As a User, I can add a task to the Product Backlog",
        "description": "When going to the main interface (board details), I want to be have access to a form in order to submit a Task containing a title, a description of the task and the amount of story points.",
        "__v": 0,
        "points": 6
    }
]
```

