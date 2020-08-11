# Postgres Database Schema

### `Users`
 
|   **Column Name**   | **Data Type** |         **Details**        |
|---------------------|---------------|----------------------------|
| `id`                | integer       | not null, primary key      |
| `username`          | string        | not null, indexed, unique  |
| `email`             | string        | not null, indexed, unique  |
| `password_digest`   | string        | not null                   |
| `session_token`     | string        | not null, indexed, unique  |
| `created_at`        | datetime      | not null                   |
| `updated_at`        | datetime      | not null                   |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


***

### `Lists`
 
|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `user_id`           | integer       | not null, indexed, foreign key   |
| `title`             | string        | not null, indexed                |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |

* `user_id` references `users`
* index on `user_id`
* index on `title`

***

### `Meditations`
 
|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `list_id`           | integer       | not null, indexed, foreign key   |
| `category`          | string        | not null, indexed                |
| `duration`          | time          | not null                         |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |

* `list_id` references `lists`
* index on `category`

***

### `Likes`
|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `list_id`           | integer       | not null, indexed, foreign key   |
| `category`          | string        | not null, indexed                |
| `duration`          | time          | not null                         |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |
