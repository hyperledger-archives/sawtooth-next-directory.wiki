# Users

## Signup

### REST API

| Path         | Method  |
| ------------ |:-------:|
| /api/users   | POST    |

### Request Data Fields

| Field         | Type          | Validation  |
| ------------- |:-------------:| -----------:|
| username      | string        |             |
| password      | string        |             |
| name          | string        |             |
| email         | string        |             |
| manager       | string        |             |
| metadata      | string        |             |

### Response Data Fields

| Field         | Type          |
| ------------- |:-------------:|
| authorization | string        |
| user          | object        |

### User Object

| Field         | Type          |
| ------------- |:-------------:|
| id            | hexidecimal (33-byte) |
| username      | string        |
| name          | string        |
| ownerOf       | array         |
| managerOf     | array        |
| memberOf      | array        |
| proposals     | array        |
