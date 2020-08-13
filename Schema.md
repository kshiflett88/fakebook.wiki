## Users

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id` | Integer | not_null |
| `username`| String | not_null, indexed, unique |
| `email`| String | not_null, indexed, unique |
| `password digest` | String | not_null|
| `session token`| String | indexed, not_null |
| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

## Comments 

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id` | Integer | not_null |
| `author_id` | Integer | not_null, indexed, foreign_key |
| `wall_id` | Integer | not_null, indexed, foreign_key |
| `body`| String | not_null |
| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

* `author_id` will be connected to a user

## Wall 

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id` | Integer | not_null |
| `user_id` | Integer | not_null, indexed, foreign_key |
| `comment_id` | Integer | not_null, indexed, foreign_key |
| `body`| String | not_null |
| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

* `user_id` will be connected to user to show whose wall.
* `comment_id` will be connected to comments giving access to author
