# Rest API Specification
### `GET /api/proposals/:id`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `created_date`  | When the proposal was opened | `datetime` |
| `display_id` | Globally unique tracking ID | `string` |

---

### `GET /api/users/:id`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `email`  | Email address | `string` |
| `organization_role` | Job title | `string` |
| `avatar` | URL to user profile picture | `string` |

---

### `GET /api/users/:id/proposals/closed`

---

### `GET /api/users/:id/proposals/open`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `delegated`  | ? | `bool` |
| `delegators` | - | `array` |

---

### `GET /api/users/:id/roles`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `pack_id`  | - | `string` |

---

### `GET /api/packs`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `id`  | - | `string` |
| `name`  | - | `string` |
| `description`  | - | `string` |
| `roles`  | - | `array` |

---
### `POST /api/packs`
---
### `GET /api/roles`
#### Fields
| Property Name | Description | Type |
| ------------- | ----------- | ---- |
| `description`  | - | `string` |

