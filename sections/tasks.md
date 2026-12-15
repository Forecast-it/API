# Tasks

(Formerly known as cards. See old docs here: [Cards](cards.md#cards))

## Get all tasks
- `GET /v4/tasks` - Returns all tasks in your account in a paginated response.
- `GET /v4/tasks/updated_after/YYYYMMDDTHHmmss` - Returns all tasks in your account that have been updated after the specified time in a paginated response. Example value: `20180216T210047`.

- `GET /v3/tasks` - Returns all tasks in your account (This may be a large dataset).
- `GET /v3/tasks/updated_after/YYYYMMDDTHHmmss` - Returns all tasks in your account that have been updated after the specified time. Example value: `20180216T210047`.

- `GET /v2/tasks` - Returns all tasks in your account (This may be a large dataset). ***DEPRECATED***
- `GET /v2/tasks?updated_after=YYYYMMDDTHHmmss` - Returns all tasks in your account that have been updated after the specified time. Example value: `20180216T210047`. ***DEPRECATED***

| Response fields  | Description/format                         |
| ---------------- |--------------------------------------------|
| id               | Integer                                    |
| company_card_id  | ***only v2*** Integer                      |
| company_task_id  | Integer                                    |
| title            | String                                     |
| description      | String                                     |
| project_id       | Integer, ID of project                     |
| parent_task_id   | Integer, ID of parent task                 |
| role             | Integer, ID of role                        |
| low_estimate     | ***only v2*** Decimal                      |
| high_estimate    | ***only v2*** Decimal                      |
| forecast         | ***only v2*** Decimal                      |
| estimate         | ***only v3 & v4*** Decimal                 |
| remaining        | Decimal                                    |
| approved         | Boolean                                    |
| start_date       | Date                                       |
| end_date         | Date                                       |
| duration         | ***only v3 & v4*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1. Null when the task has no duration. |
| bug              | Boolean                                    |
| high_priority    | Boolean                                    |
| un_billable      | Boolean                                    |
| blocked          | Boolean                                    |
| sprint           | Integer, ID of sprint                      |
| workflow_column  | Integer, ID of workflow column             |
| milestone        | Integer, ID of milestone                   |
| assigned_persons | List<Integer>, List ID of assigned persons |
| labels           | List<Integer>, List ID of labels           |
| owner_id         | Integer, ID of person                      |
| created_by       | Integer, ID of person                      |
| updated_by       | Integer, ID of person                      |
| created_at       | Date                                       |
| updated_at       | Date                                       |

### Sample JSON response

```javascript
[
   {
      "id":1,
      "company_card_id": 1,
      "company_task_id": 1,
      "title":"Design login screen",
      "description":"",
      "project_id":1,
      "parent_task_id":10,
      "role":1,
      "low_estimate":10.0,
      "high_estimate":20.0,
      "forecast":26.0,
      "remaining":26.0,
      "approved":true,
      "start_date":"2017-01-02",
      "end_date":"2017-01-06",
      "duration":5,
      "bug":false,
      "high_priority":false,
      "un_billable":false,
      "blocked":false,
      "sprint":1,
      "workflow_column":2,
      "milestone":1,
      "assigned_persons":[1,2,3],
      "labels":[1,2,3],
      "owner_id":1,
      "created_by":1,
      "updated_by":1,
      "created_at":"2017-01-14T18:46:56Z",
      "updated_at":"2017-01-14T18:47:58Z"
   }, ...
]
```

## Get tasks in project

- `GET /v3/projects/{projectId}/tasks` - Returns all tasks of the project.
- `GET /v3/projects/{projectId}/tasks/updated_after/YYYYMMDDTHHmmss` - Returns all tasks of the project that have been updated after the specified time. Example value: `20180216T210047`.

- `GET /v2/projects/{projectId}/tasks` - Returns all tasks of the project. ***DEPRECATED***
- `GET /v2/projects/{projectId}/tasks?updated_after=YYYYMMDDTHHmmss` - Returns all tasks of the project that have been updated after the specified time. Example value: `20180216T210047`. ***DEPRECATED***

| Response fields  | Description/format                                |
| ---------------- | ------------------------------------------------- |
| id               | Integer                                           |
| company_card_id  | ***only v2*** Integer                             |
| company_task_id  | Integer                                           |
| title            | String                                            |
| description      | String                                            |
| project_id       | Integer, ID of project                            |
| parent_task_id   | Integer, ID of parent task                        |
| role             | Integer, ID of role                               |
| low_estimate     | ***only v2*** Decimal                             |
| high_estimate    | ***only v2*** Decimal                             |
| forecast         | ***only v2*** Decimal                             |
| estimate         | ***only v3*** Decimal                             |
| remaining        | Decimal                                           |
| approved         | Boolean                                           |
| start_date       | Date                                              |
| end_date         | Date                                              |
| duration         | ***only v3*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1. Null when the task has no duration. |
| bug              | Boolean                                           |
| high_priority    | Boolean                                           |
| un_billable      | Boolean                                           |
| blocked          | Boolean                                           |
| sprint           | Integer, ID of sprint                             |
| workflow_column  | Integer, ID of workflow column                    |
| milestone        | Integer, ID of milestone                          |
| assigned_persons | List<Integer>, List ID of assigned persons        |
| labels           | List<Integer>, List ID of labels                  |
| owner_id         | Integer, ID of person                             |
| created_by       | Integer, ID of person                             |
| updated_by       | Integer, ID of person                             |
| created_at       | Date                                              |
| updated_at       | Date                                              |

### Sample JSON response

```javascript
[
   {
      "id":1,
      "company_card_id": 1,
      "company_task_id": 1,
      "title":"Design login screen",
      "description":"",
      "project_id":1,
      "parent_task_id":10,
      "role":1,
      "low_estimate":10.0,
      "high_estimate":20.0,
      "forecast":26.0,
      "remaining":26.0,
      "approved":true,
      "start_date":"2017-01-02",
      "end_date":"2017-01-06",
      "duration":5,
      "bug":false,
      "high_priority":false,
      "un_billable":false,
      "blocked":false,
      "sprint":1,
      "workflow_column":2,
      "milestone":1,
      "assigned_persons":[1,2,3],
      "labels":[1,2,3],
      "owner_id":1,
      "created_by":1,
      "updated_by":1,
      "created_at":"2017-01-14T18:46:56Z",
      "updated_at":"2017-01-14T18:47:58Z"
   }, ...
]
```

## Get task

- `GET /v3/tasks/{taskId}` - Returns a specific task.

- `GET /v2/tasks/{taskId}` - Returns a specific task. ***DEPRECATED***

| Response fields  | Description/format                                |
| ---------------- | ------------------------------------------------- |
| id               | Integer                                           |
| company_card_id  | ***only v2*** Integer                             |
| company_task_id  | Integer                                           |
| title            | String                                            |
| description      | String                                            |
| project_id       | Integer, ID of project                            |
| parent_task_id   | Integer, ID of parent task                        |
| role             | Integer, ID of role                               |
| low_estimate     | ***only v2*** Decimal                             |
| high_estimate    | ***only v2*** Decimal                             |
| forecast         | ***only v2*** Decimal                             |
| estimate         | ***only v3*** Decimal                             |
| remaining        | Decimal                                           |
| approved         | Boolean                                           |
| start_date       | Date                                              |
| end_date         | Date                                              |
| duration         | ***only v3*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1. Null when the task has no duration. |
| bug              | Boolean                                           |
| high_priority    | Boolean                                           |
| un_billable      | Boolean                                           |
| blocked          | Boolean                                           |
| sprint           | Integer, ID of sprint                             |
| workflow_column  | Integer, ID of workflow column                    |
| milestone        | Integer, ID of milestone                          |
| assigned_persons | List<Integer>, List ID of assigned persons        |
| labels           | List<Integer>, List ID of labels                  |
| owner_id         | Integer, ID of person                             |
| created_by       | Integer, ID of person                             |
| updated_by       | Integer, ID of person                             |
| created_at       | Date                                              |
| updated_at       | Date                                              |

### Sample JSON response

```javascript
{
   "id":1,
   "company_card_id": 1,
   "company_task_id": 1,
   "title":"Design login screen",
   "description":"",
   "role":1,
   "project_id":1, 
   "parent_task_id":10, 
   "low_estimate":10.0,
   "high_estimate":20.0,
   "forecast":26.0,
   "remaining":26.0,
   "approved":true,
   "start_date":"2017-01-02",
   "end_date":"2017-01-06",
   "duration":5,
   "bug":false,
   "high_priority":false,
   "un_billable":false,
   "blocked":false,
   "sprint":1,
   "workflow_column":2,
   "milestone":1,
   "assigned_persons":[1,2,3],
   "labels":[1,2,3],
   "owner_id":1,
   "created_by":1,
   "updated_by":1,
   "created_at":"2017-01-14T18:46:56Z",
   "updated_at":"2017-01-14T18:47:58Z"
}
```

## Get task by company task id

- `GET /v3/tasks/company_task_id/{companyTaskId}` - Returns a specific task.

- `GET /v2/tasks/company_task_id/{companyTaskId}` - Returns a specific task. ***DEPRECATED***

| Response fields  | Description/format                                |
| ---------------- | ------------------------------------------------- |
| id               | Integer                                           |
| company_card_id  | ***only v2*** Integer                             |
| company_task_id  | Integer                                           |
| title            | String                                            |
| description      | String                                            |
| project_id       | Integer, ID of project                            |
| parent_task_id   | Integer, ID of parent task                        |
| role             | Integer, ID of role                               |
| low_estimate     | ***only v2*** Decimal                             |
| high_estimate    | ***only v2*** Decimal                             |
| forecast         | ***only v2*** Decimal                             |
| estimate         | ***only v3*** Decimal                             |
| remaining        | Decimal                                           |
| approved         | Boolean                                           |
| start_date       | Date                                              |
| end_date         | Date                                              |
| duration         | ***only v3*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1. Null when the task has no duration. |
| bug              | Boolean                                           |
| high_priority    | Boolean                                           |
| un_billable      | Boolean                                           |
| blocked          | Boolean                                           |
| sprint           | Integer, ID of sprint                             |
| workflow_column  | Integer, ID of workflow column                    |
| milestone        | Integer, ID of milestone                          |
| assigned_persons | List<Integer>, List ID of assigned persons        |
| labels           | List<Integer>, List ID of labels                  |
| owner_id         | Integer, ID of person                             |
| created_by       | Integer, ID of person                             |
| updated_by       | Integer, ID of person                             |
| created_at       | Date                                              |
| updated_at       | Date                                              |

### Sample JSON response

```javascript
{
   "id":1,
   "company_card_id": 1,
   "company_task_id": 1,
   "title":"Design login screen",
   "description":"",
   "role":1,
   "project_id":1,
   "parent_task_id":10, 
   "low_estimate":10.0,
   "high_estimate":20.0,
   "forecast":26.0,
   "remaining":26.0,
   "approved":true,
   "start_date":"2017-01-02",
   "end_date":"2017-01-06",
   "duration":5,
   "bug":false,
   "high_priority":false,
   "un_billable":false,
   "blocked":false,
   "sprint":1,
   "workflow_column":2,
   "milestone":1,
   "assigned_persons":[1,2,3],
   "labels":[1,2,3],
   "owner_id":1,
   "created_by":1,
   "updated_by":1,
   "created_at":"2017-01-14T18:46:56Z",
   "updated_at":"2017-01-14T18:47:58Z"
}
```

## Get children tasks

- `GET /v3/tasks/{taskId}/children` - Returns an array of children tasks, that belongs to the specific task.

- `GET /v2/tasks/{taskId}/children` - Returns an array of children tasks, that belongs to the specific task. ***DEPRECATED***

| Response fields  | Description/format                                |
| ---------------- | ------------------------------------------------- |
| id               | Integer                                           |
| company_card_id  | ***only v2*** Integer                             |
| company_task_id  | Integer                                           |
| title            | String                                            |
| description      | String                                            |
| project_id       | Integer, ID of project                            |
| parent_task_id   | Integer, ID of parent task                        |
| role             | Integer, ID of role                               |
| low_estimate     | ***only v2*** Decimal                             |
| high_estimate    | ***only v2*** Decimal                             |
| forecast         | ***only v2*** Decimal                             |
| estimate         | ***only v3*** Decimal                             |
| remaining        | Decimal                                           |
| approved         | Boolean                                           |
| start_date       | Date                                              |
| end_date         | Date                                              |
| duration         | ***only v3*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1. Null when the task has no duration. |
| bug              | Boolean                                           |
| high_priority    | Boolean                                           |
| un_billable      | Boolean                                           |
| blocked          | Boolean                                           |
| sprint           | Integer, ID of sprint                             |
| workflow_column  | Integer, ID of workflow column                    |
| milestone        | Integer, ID of milestone                          |
| assigned_persons | List<Integer>, List ID of assigned persons        |
| labels           | List<Integer>, List ID of labels                  |
| owner_id         | Integer, ID of person                             |
| created_by       | Integer, ID of person                             |
| updated_by       | Integer, ID of person                             |
| created_at       | Date                                              |
| updated_at       | Date                                              |

### Sample JSON response

```javascript
[
   {
      "id":1,
      "company_card_id": 1,
      "company_task_id": 1,
      "title":"Design login screen",
      "description":"",
      "project_id":1,
      "parent_task_id":10,
      "role":1,
      "low_estimate":10.0,
      "high_estimate":20.0,
      "forecast":26.0,
      "remaining":26.0,
      "approved":true,
      "start_date":"2017-01-02",
      "end_date":"2017-01-06",
      "duration":5,
      "bug":false,
      "high_priority":false,
      "un_billable":false,
      "blocked":false,
      "sprint":1,
      "workflow_column":2,
      "milestone":1,
      "assigned_persons":[1,2,3],
      "labels":[1,2,3],
      "owner_id":1,
      "created_by":1,
      "updated_by":1,
      "created_at":"2017-01-14T18:46:56Z",
      "updated_at":"2017-01-14T18:47:58Z"
   }, ...
]
```


## Get comments for a task

- `GET /v2/tasks/{taskId}/comments` - Returns a task's comments.

| Response fields | Description/format                        |
| --------------- | ----------------------------------------- |
| id              | Integer                                   |
| card_id         | Integer, deprecated use 'task_id' instead |
| task_id         | Integer                                   |
| comment         | String                                    |
| created_at      | Date                                      |
| person_id       | Integer, ID of person                     |

### Sample JSON response

```javascript
[
   {
      "id":1,
      "card_id":5,
      "task_id":5,
      "comment":"<div>This is a comment.</div>",
      "created_at":"2019-01-14T18:46:56Z",
      "person_id":1
   }, ...
]
```
## Create comment on a task

- `POST /v2/tasks/{taskId}/comments` - Creates a new comment on a task and returns the created comment.

| Request fields   | Description/format      |
| ---------------- |-------------------------|
| comment          | String (Required)       |
| person_id        | Integer, ID of a person (Required)  |

### Sample JSON request

POST https://api.forecast.it/api/v2/tasks/2/comments

```javascript
{
   "comment":"Some comment",
   "person_id":1
}
```


## Create task

- `POST /v3/tasks` - Creates a new task. Returns the same object as getting a single task.
  See [Duration and dates](#duration-and-dates) for how `duration` works with the dates.

- `POST /v2/tasks` - Creates a new task. Returns the same object as getting a single task. ***DEPRECATED***

| Request fields   | Description/format                         |
| ---------------- |--------------------------------------------|
| title            | String                                     |
| description      | String                                     |
| role             | Integer, ID of role                        |
| project_id       | (Required) Integer, ID of project          |
| parent_task_id   | Integer, ID of parent task                 |
| low_estimate     | ***only v2*** Decimal                      |
| high_estimate    | ***only v2*** Decimal                      |
| estimate         | ***only v3*** Decimal (Defaults to 0)      |
| approved         | Boolean (Defaults to true)                 |
| start_date       | Date (YYYY-MM-DD)                          |
| end_date         | Date (YYYY-MM-DD)                          |
| duration         | ***only v3*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1 (1 to 365). Send null to clear it. |
| bug              | Boolean (Defaults to false)                |
| high_priority    | Boolean (Defaults to false)                |
| un_billable      | Boolean (Defaults to false)                |
| blocked          | Boolean (Defaults to false)                |
| sprint           | Integer, ID of sprint                      |
| workflow_column  | Integer, ID of workflow column             |
| milestone        | Integer, ID of milestone                   |
| assigned_persons | List<Integer>, List ID of assigned persons |
| labels           | List<Integer>, List ID of labels           |
| owner_id         | Integer, ID of person                      |

### Sample JSON request

POST https://api.forecast.it/api/v3/tasks

```javascript
{
   "title":"Implement login page",
   "role":2,
   "project_id":1,
   "parent_task_id":10, 
   "estimate":20,
   "approved":true,
   "start_date":"2017-01-02",
   "duration":5,
   "sprint":2,
   "owner_id":1
}
```

## Update task

- `PUT /v3/tasks/{taskId}` - Updates an task. Returns the same object as getting a single task.
  See [Duration and dates](#duration-and-dates) for how `duration` works with the dates.

- `PUT /v2/tasks/{taskId}` - Updates an task. Returns the same object as getting a single task. ***DEPRECATED***

| Request fields   | Description/format                                                                        |
| ---------------- | ----------------------------------------------------------------------------------------- |
| title            | String                                                                                    |
| description      | String                                                                                    |
| role             | Integer, ID of role                                                                       |
| project_id       | Integer, ID of project                                                                    |
| parent_task_id   | Integer, ID of parent task                                                                |
| low_estimate     | ***only v2*** Decimal                                                                     |
| high_estimate    | ***only v2*** Decimal                                                                     |
| estimate         | ***only v3*** Decimal                                                                     |
| remaining        | Decimal (available only if the task's project has remaining_auto_calculated set to false) |
| approved         | Boolean (Defaults to true)                                                                |
| start_date       | Date                                                                                      |
| end_date         | Date                                                                                      |
| duration         | ***only v3*** Integer. Whole working days the task spans, counting the first working day on or after the start as day 1 (1 to 365). Send null to clear it. |
| bug              | Boolean                                                                                   |
| high_priority    | Boolean                                                                                   |
| un_billable      | Boolean                                                                                   |
| blocked          | Boolean                                                                                   |
| sprint           | Integer, ID of sprint                                                                     |
| workflow_column  | Integer, ID of workflow column                                                            |
| milestone        | Integer, ID of milestone                                                                  |
| assigned_persons | List<Integer>, List ID of assigned persons                                                |
| labels           | List<Integer>, List ID of labels                                                          |
| owner_id         | Integer, ID of person                                                                     |

### Sample JSON request

PUT https://api.forecast.it/api/v2/tasks/1

```javascript
{
   "title":"Implement and test login page"
}
```

## Duration and dates

A task's `duration` is the number of working days it spans, counted from its start date. The first working day on or after the start date is day 1, so a task that starts on a Monday with a duration of 5 ends on the Friday of that week (for an account with a Monday to Friday working week). Duration can be read on v3 and v4 tasks, and sent when creating or updating a v3 task. It is not available on v2 tasks or on cards.

You can send `start_date`, `end_date` and `duration` in the same request. They are handled as follows:

- **A value you send back unchanged is not a change.** You can `GET` a task, change one field and `PUT` it back with all of its fields, and only the field you changed counts as an edit.
- **An inherited end date sent back is not a change.** A task with no end date of its own is returned with the end date of its parent task, sprint, phase or project. If you send that date back unchanged together with `duration`, it is not treated as an end date you set: the duration sets the task's end date.
- **A changed duration moves the end date.** If the task has a start date and you change the duration without changing `end_date`, the end date moves to the working day that is that many working days from the start.
- **A changed duration and a changed end date must agree.** If the task has a start date and you change both, the number of working days from the start to the end must equal the duration. Otherwise the request is refused with `TASK_DURATION_CONFLICT`. It is also refused with that error, in that case, when the start and end dates are 3650 calendar days or more apart.
- **Changing the start date.** If you change `start_date` and send `duration` (changed or not) without changing `end_date`, the duration is kept and the end date moves with the start. For example, a Monday to Friday task with a duration of 5 that is moved to start on Wednesday ends on the next Tuesday. If you change `start_date` without sending `duration`, the end date is kept and the duration is recalculated from the start and end dates.
- **Adding a start date to a task that has an end date.** If the task had no start date, the end date is kept and the duration is recalculated from the new start and the end date, even when you send the task's current `duration` with it. For example, a task ending on Friday with a duration of 3 that is given a Monday start gets a duration of 5. To move the end date instead, send a different `duration`.
- **Changing only the end date.** If you change `end_date` without changing the duration, the duration is recalculated from the start and end dates.
- **A task with no start date.** A changed duration is stored and no dates move.
- **A null `start_date` or `end_date` is ignored.** The API does not clear a task's dates: a date sent as null keeps its stored value, and the rules above apply as if the field had not been sent. For example, `{"end_date": null, "duration": 5}` sent to a task that has a start date and a different duration does not clear the end date: it moves it to the 5th working day from the start.
- **Clearing the duration.** Send `"duration": null` to clear it. If the task has both a start date and an end date, the duration is then recalculated from the two dates. Otherwise it is left empty.
- **Range.** A changed duration must be a whole number from 1 to 365, otherwise the request is refused with `TASK_INVALID_DURATION`. A task that spans a longer range can have a duration above 365 when you read it. You can send that value back unchanged, but you cannot change a duration to a value above 365.

### Sample JSON request

PUT https://api.forecast.it/api/v3/tasks/1

The task starts on 2017-01-02 (a Monday). The end date moves to Friday 2017-01-06, the 5th working day from the start.

```javascript
{
   "duration":5
}
```

### Errors

Errors are returned with status 400 and the error code as the message, for example `{"status": 400, "message": "TASK_INVALID_DURATION"}`.

| Error code                | When                                                                                                                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TASK_INVALID_DURATION     | A changed duration is below 1 or above 365.                                                                                                                                            |
| TASK_DURATION_CONFLICT    | The duration and the end date are both changed, the task has a start date, and they do not agree. Or, in that case, when the start and end dates are 3650 calendar days or more apart. |
| TASK_DURATION_NOT_ENABLED | A duration number is sent, but duration is not available for this account.                                                                                                             |

## Delete task

- `DELETE /v2/tasks/{taskId}` - Deletes a task.

### Sample JSON request

DELETE https://api.forecast.it/api/v2/tasks/1

## Get deleted tasks

- `GET /v2/tasks/deleted` - Returns all tasks that have been deleted.
- `GET /v2/tasks/deleted?updated_after=YYYYMMDDTHHmmss` - Returns all tasks that have been deleted. after the specified time. Example value: `20180216T210047`.
- `GET /v2/tasks/deleted?includeAllFields=true` - Includes a greater list of fields on the deleted task.

#### Note that the 2 query parameters can be combined.

| Response fields | Description/format                            |
| --------------- | --------------------------------------------- |
| id              | Integer, ID of the task that has been deleted |
| deleted_by      | Integer, ID of person                         |
| deleted_at      | Date                                          |

#### If includeAllFields query parameter is set the below fields will also be returned:

| Response fields      | Description/format                                         |
| -------------------- | ---------------------------------------------------------- |
| company_task_id      | String, Your ID of the task that has been deleted - fx T46 |
| title                | String, Title of task                                      |
| description          | String, Description of task                                |
| low_estimate         | Decimal, Low estimate - if project is using hours          |
| high_estimate        | Decimal, High estimate - if project is using hours         |
| forecast             | Decimal, Forecast - if project is using hours              |
| low_estimate_points  | Decimal, Low estimate - if project is using points         |
| high_estimate_points | Decimal, High estimate - if project is using points        |
| forecast_points      | Decimal, Forecast - if project is using points             |
| start_date           | Date, Start date of task                                   |
| end_date             | Date, End date of task                                     |
| blocked              | Boolean, If task is blocked                                |
| bug                  | Boolean, If task is marked as a bug                        |
| billable             | Boolean, If task is billable                               |
| high_priority        | Boolean, If task is marked as high priority                |

### Sample JSON response

```javascript
[
   {
      "id":1,
      "deleted_by":1,
      "deleted_at":"2017-01-14T18:46:56Z",
   }, ...
]
```

### Sample JSON response - if includeAllFields query parameter is set:

```javascript
[
   {
        "id": 1,
        "deleted_by":1,
        "deleted_at":"2017-01-14T18:46:56Z",
        "company_task_id": "T1",
        "title": "Login Page",
        "description": "Design and build new login page",
        "low_estimate": 7,
        "high_estimate": 12,
        "forecast": 10.5,
        "low_estimate_points": null,
        "high_estimate_points": null,
        "forecast_points": null,
        "start_date": "2019-02-01",
        "end_date": "2019-02-05",
        "blocked": false,
        "bug": false,
        "billable": true,
        "high_priority": false
    }, ...
]
```
## Upload file to a task

- `POST /v2/tasks/{taskId}/file` - Uploads a file to the specified task. The request body must use `multipart/form-data`.

| Request fields   | Description/format      |
| ---------------- |-------------------------|
| file          | File (Required)       |

### Sample JSON request

POST https://api.forecast.it/api/v2/tasks/{taskId}/file

```javascript
{
   "file": "Your file",
}
```