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
curl -X DELETE http://localhost/boards/1/tasks/5a9465fccc5ed004f4067972
```
- Response
```json
{
    "boards": {
        "1": {
            "tasks": [
                {
                    "_id": "5a9465fccc5ed004f4067972",
                    "updated_at": "2018-02-26T19:54:36.136Z",
                    "created_at": "2018-02-26T19:54:36.136Z",
                    "title": "Create Back-end Endpoint for Subtasks",
                    "description": "Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response",
                    "__v": 0,
                    "subtasks": [],
                    "points": 13
                }
            ]
        }
    }
}
```

