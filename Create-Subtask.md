### Create a Subtask

### URL
http://localhost/boards/:boardId/tasks/:taskId/subtasks

### Http Method
POST

### Headers

None.

### Http Status Codes
- 400: Bad Request
- 404: Parent Task Not found

### Query Parameters

- `title`: string | required - The title of the subtask (min: 5 | max: 100 characters).
- `description`: string | optional - The description of the subtasks (max: 500 characters).

### Request 
- Request with Valid Informations
```bash
curl -H "Content-Type: application/json" -X POST -d '{"title":"Create Back-end Endpoint for Subtasks", "description":"Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response"}' http://localhost/boards/1/tasks/5a945b5d84ecb203b03b5652/subtasks
```
- Response
```json
{
    "boards": {
        "1": {
            "tasks": {
                "5a945b5d84ecb203b03b5652": {
                    "subtasks": [
                        {
                            "__v": 0,
                            "updated_at": "2018-02-26T19:50:41.879Z",
                            "created_at": "2018-02-26T19:50:41.879Z",
                            "title": "Create Back-end Endpoint for Subtasks",
                            "description": "Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response",
                            "taskId": "5a946354d5ffd204b2248bfd",
                            "_id": "5a946511bfe8c204e85b26dc",
                            "status": "in progress"
                        }
                    ]
                }
            }
        }
    }
}
```

