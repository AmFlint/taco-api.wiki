### Delete a Task

### URL
http://localhost/boards/{boardId}/tasks/{taskId}

### Http Method
DELETE

### Headers

None.

### Http Status Codes
- 404: Task not found

### Request 
- Request 
```bash
curl -X DELETE http://localhost/boards/1/tasks/5a94426c47845e001c5e47d4
```
- Response
```json
{
    "_id": "5a94426c47845e001c5e47d4",
    "updated_at": "2018-02-26T17:22:52.841Z",
    "created_at": "2018-02-26T17:22:52.841Z",
    "title": "As a User, I can add a task to the Product Backlog",
    "description": "When going to the main interface (board details), I want to be have access to a form in order to submit a Task containing a title, a description of the task and the amount of story points.",
    "__v": 0,
    "points": 6
}
```

