# Rest API Specification
`GET /api/proposals/{id}`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `created_date`  | When the proposal was opened | `datetime` |
| `display_id` | Globally unique tracking ID | `string` |

---

`GET /api/users/{id}`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `email`  | Email address | `string` |
| `organization_role` | Job title | `string` |
| `avatar` | URL to user profile picture | `string` |


