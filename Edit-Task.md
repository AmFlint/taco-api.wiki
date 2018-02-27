### Edit a task

### URL
http://localhost/boards/{boardId}/tasks/{taskId}

### Http Method
PUT

### Headers

None.

### Http Status Codes
- 400: Bad Request
- 404: Task not found

### Query Parameters

- `title`: string | required - The title of the task
- `description`: string | optional - The description of the task
- `points`: integer | default 0 - the number of story points assigned to the task
- `status`: string | enum ('pending', 'in progress', 'done') - the status of the task

### Request 
- Request with Valid Informations
```bash
curl -H "Content-Type: application/json" -X PUT -d '{"title":"As a User I can create subtask", "points": 9, "description":"Create form subtask", "status": "done"}' http://localhost/boards/1/tasks/5a951e7564a83d00c651a286
```
- Response
```json
{
    "boards": {
        "1": {
            "tasks": [
                {
                    "_id": "5a951e7564a83d00c651a286",
                    "updated_at": "2018-02-27T09:05:40.516Z",
                    "created_at": "2018-02-27T09:01:41.107Z",
                    "title": "As a User I can create subtask",
                    "description": "Create form subtask",
                    "__v": 0,
                    "subtasks": [],
                    "status": "done",
                    "points": 9
                }
            ]
        }
    }
}
```

