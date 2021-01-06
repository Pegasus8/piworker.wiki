These are all the REST APIs provided by PiWorker and therefore used on the [WebUI](https://github.com/Pegasus8/piworker/tree/master/webui/frontend) of it. The requests/responses are always on JSON format (if the request/response require/has a body, of course).

> To authenticate every request you need to have a token, which is provided by the [login API](#login). That token  must be included in the `Authorization` header (PiWorker uses a bearer authentication) in the way `    Authorization: Bearer <token>`.

> Note: requests that do not have a body in the response indicate the result of the execution on the [status code](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml).

# Login
- URI: `/api/login`
- Method: `POST`
- Request body: 
```json
{"username": "<username>", "password": "<password>"}
```
- Response body:
```javascript
{
   "token": "",    // JWT token.
   "expiresAt": 0, // Time of expiration (UNIX format).
   "admin": false
}
```

# Tasks
## New
- URI: `/api/tasks/new`
- Method: `POST`
- Request body:
```javascript
{
   "name": "",  // The name of the task.
   "state": "", // State of the task ("active" or "inactive").
   "trigger": {
      "ID": "", // ID of the selected trigger.
      "args": [
         {
            "ID": "", // ID of the argument.
            "content": "" // Content of the argument.
          }
      ]
   },
   "actions": [
      {
         "ID": "", // ID of the action.
         "args": [
            {
               "ID": "", // ID of the argument.
               "content": "" // Content of the argument.
             }
         ],
         "chained": false, // If the argument is chained with the result of the previous action (only valid if there are more than one action and if the action's order is not 0).
         "argumentToReplaceByCR": "", // The ID of the argument which will receive the result of the previous action (must be of the same type).
         "order": 0, // Order of the action. They're executed on ascending order.
      }
   ]
}
```
- Response body: _None._

## Update
**Using this API will [literally](https://github.com/Pegasus8/piworker/blob/97df8ab8e4d15287f448a47ecd2418a4510e3eb6/core/data/update.go#L10-L56) overwrite the task. Be careful.** 
- URI: `/api/tasks/update?id=<task_id>`
- Method: `PUT`
- Request body:
```javascript
{
   "name": "",  // The name of the task.
   "state": "", // State of the task ("active" or "inactive").
   "trigger": {
      "ID": "", // ID of the selected trigger.
      "args": [
         {
            "ID": "", // ID of the argument.
            "content": "" // Content of the argument.
          }
      ]
   },
   "actions": [
      {
         "ID": "", // ID of the action.
         "args": [
            {
               "ID": "", // ID of the argument.
               "content": "" // Content of the argument.
             }
         ],
         "chained": false, // If the argument is chained with the result of the previous action (only valid if there are more than one action and if the action's order is not 0).
         "argumentToReplaceByCR": "", // The ID of the argument which will receive the result of the previous action (must be of the same type).
         "order": 0, // Order of the action. They're executed on ascending order.
      }
   ]
}
```
- Response body: _None._

## Delete
- URI: `/api/tasks/delete?id=<task_id>`
- Method: `DELETE`
- Request body: _Not required._
- Response body: _None._

## Get all
The usage of the parameter `fromWebUI=true` causes that the structure of each task will be mixed with the info of each trigger/action/argument (see [here](https://github.com/Pegasus8/piworker/blob/97df8ab8e4d15287f448a47ecd2418a4510e3eb6/webui/backend/server.go#L517)), which can be useful to make the things more easy when parsing the data on the WebUI, but remind that is a process a little bit heavy in terms of resources.
- URI: `/api/tasks/get-all?fromWebUI=<true/false>`
- Method: `GET`
- Request body: _Not required._
- Response body: _Depends of the usage of the parameter `fromWebUI`. If `fromWebUI=true` an array with the [tasks + info](https://github.com/Pegasus8/piworker/blob/97df8ab8e4d15287f448a47ecd2418a4510e3eb6/webui/backend/server.go#L525-L560) will be returned, otherwise it will be an array with just the [tasks](https://github.com/Pegasus8/piworker/blob/97df8ab8e4d15287f448a47ecd2418a4510e3eb6/core/data/model.go#L6-L37)._

# Information about elements

## Triggers
- URI: `/api/webui/triggers-structs`
- Method: `GET`
- Request body: _Not required._
- Response body: _[Array of triggers](https://github.com/Pegasus8/piworker/blob/97df8ab8e4d15287f448a47ecd2418a4510e3eb6/core/elements/triggers/models/triggers.go#L12) (JSON). Each trigger has [this](https://github.com/Pegasus8/piworker/blob/master/core/elements/triggers/shared/model.go) structure._

## Actions
- URI: `/api/webui/actions-structs`
- Method: `GET`
- Request body: _Not required._
- Response body: _[Array of actions](https://github.com/Pegasus8/piworker/blob/97df8ab8e4d15287f448a47ecd2418a4510e3eb6/core/elements/actions/models/actions.go#L15) (JSON). Each trigger has [this](https://github.com/Pegasus8/piworker/blob/master/core/elements/actions/shared/model.go) structure._

# Statistics
- URI: `/api/info/statistics?date=<yyyy-mm-dd>&hour=<hh:mm>`
- Method: `GET`
- Request body: _Not required._
- Response body:
```javascript
{
   "tasksStats": [
      {
         "activeTasks": 1,
         "inactiveTasks": 0,
         "onExecutionTasks": 0,
         "failedTasks": 0,
         "averageExecutionTime": 0,
         "backupLoopState": false,
         "timestamp": "2020-05-21T23:20:16.063619157-03:00"
      }
   ],
   "rpiStats": [
      {
         "hostStats": {
            "bootTime": 1590020543,
            "uptime": 93472,
            "temperatures": [
               {
                  "sensorKey": "cpu-thermal",
                  "sensorTemperature": 35.537
               }
            ]
         },
         "cpuLoad": 13.231552162781094,
         "storage": {
            "total": 30242344960,
            "free": 5116207104,
            "used": 23848120320,
            "usedPercent": 82.33617846841256
         },
         "ram": {
            "total": 2033659904,
            "available": 1297076224,
            "used": 593850368
         },
         "timestamp": "2020-05-21T23:20:16.025242213-03:00"
      }
   ]
}
```
### Some points to understand how to use this API:
1. The parameter `hour` is optional. If you don't use it, the statistics of the day (one stat per hour) will be returned (if they exist). Otherwise, will be the statistics of the selected hour (one stat per minute).
2. The format of the parameter `date` must be `yyyy-mm-dd`. For example: `2020-05-22`.
3. The format of the parameter `hour` must be `hh:mm`, for example: `10:00`. Also, following the example, you can use `10:25` too, which will return the statistics between `10:25` and `11:25`.