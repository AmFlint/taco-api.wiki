### Create a task

### URL
http://localhost/boards/{boardId}/tasks

### Http Method
POST

### Headers

None.

### Http Status Codes
- 400: Bad Request

### Query Parameters

- `title`: string | required - The title of the task
- `description`: string | optional - The description of the task
- `points`: integer | default 0 - the number of story points assigned to the task

### Request 
- Request with Valid Informations
```bash
curl -H "Content-Type: application/json" -X POST -d '{"title":"As a User, I can add a task to the Product Backlog", "points": "6", "description":"When going to the main interface (board details), I want to be have access to a form in order to submit a Task containing a title, a description of the task and the amount of story points."}' http://localhost/boards/1/tasks 
```
- Response
```json
{
    "boards": {
        "1": {
            "tasks": [
                {
                    "__v": 0,
                    "updated_at": "2018-02-27T09:01:41.108Z",
                    "created_at": "2018-02-27T09:01:41.107Z",
                    "title": "As a User, I can add a task to the Product Backlog",
                    "description": "When going to the main interface (board details), I want to be have access to a form in order to submit a Task containing a title, a description of the task and the amount of story points.",
                    "_id": "5a951e7564a83d00c651a286",
                    "subtasks": [],
                    "status": "pending",
                    "points": 9
                }
            ]
        }
    }
}
```

