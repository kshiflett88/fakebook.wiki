## users

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id` | Integer | not_null |
| `username`| String | not_null, indexed, unique |
| `email`| String | not_null, indexed, unique |
| `password digest` | String | not_null|
| `session token`| String | indexed, not_null |
| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

## friendships  

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |

| `friend_one_id` | Integer | not_null, indexed, foreign_key |
| `friend_two_id` | Integer | not_null, indexed, foreign_key |

| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

* `friend_one_id` and `friend_two_id` will help us keep track of connection between two users. 

## friend_requests 

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |

| `requester_id` | Integer | not_null, indexed, foreign_key |
| `requestee_id` | Integer | not_null, indexed, foreign_key |

| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

* Use these to keep track of pending friend requests

## post 

| **Column Name** | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id` | Integer | not_null |
| `author_id` | Integer | not_null, indexed, foreign_key |
| `wall_id` | Integer | not_null, indexed, foreign_key |
| `body`| String | not_null |
| `created_at` | Datetime | not_null|
| `updated_at`| Datetime |not_null |

* `wall_id` will be connected to a user's id.

