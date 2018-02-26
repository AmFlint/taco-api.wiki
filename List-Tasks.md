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
{
    "boards": {
        "1": {
            "tasks": [
                {
                    "_id": "5a945b5d84ecb203b03b5652",
                    "updated_at": "2018-02-26T19:27:19.820Z",
                    "created_at": "2018-02-26T19:09:17.878Z",
                    "title": "Task title real real",
                    "__v": 5,
                    "subtasks": [
                        {
                            "subtaskId": "5a945b6784ecb203b03b5653",
                            "_id": "5a945b6784ecb203b03b5654"
                        },
                        {
                            "subtaskId": "5a945ce9b922bd03ecfd7f0a",
                            "_id": "5a945ce9b922bd03ecfd7f0b"
                        },
                        {
                            "subtaskId": "5a945d0b1c35b203f82f1b45",
                            "_id": "5a945d0b1c35b203f82f1b46"
                        },
                        {
                            "subtaskId": "5a945f7ed745880404d5f1d1",
                            "_id": "5a945f7ed745880404d5f1d2"
                        },
                        {
                            "subtaskId": "5a945f97c248cd040ebc03db",
                            "_id": "5a945f97c248cd040ebc03dc"
                        }
                    ],
                    "points": 9
                },
                {
                    "_id": "5a946354d5ffd204b2248bfd",
                    "updated_at": "2018-02-26T19:43:16.248Z",
                    "created_at": "2018-02-26T19:43:16.248Z",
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

