# Postgres Database Schema

### `users`
 
|   **Column Name**   | **Data Type** |         **Details**        |
|---------------------|---------------|----------------------------|
| `id`                | integer       | not null, primary key      |
| `username`          | string        | not null, indexed, unique  |
| `email`             | string        | not null, indexed, unique  |
| `password_digest`   | string        | not null                   |
| `session_token`     | string        | not null, indexed, unique  |
| `created_at`        | datetime      | not null                   |
| `updated_at`        | datetime      | not null                   |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true


***

### `lists`
 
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

### `meditations`
 
|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `meditation_name`   | string        | not null, indexed, unique        |
| `category`          | string        | not null, indexed                |
| `duration`          | time          | not null                         |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |

* index on `category`
* index on `meditation_name` unique

***

### `list_meditations`

|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `list_id`           | integer.      | not null, foreign_key            |
| `meditation_id`.    | integer       | not null, foreign_key            |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |

* `list_id` references `lists`
* `meditation_id` references `meditations`
* index on `list_id`
* index on `meditation_id`


***

### `favorites`
|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `user_id`           | integer       | not null, indexed, foreign key   |
| `meditation_id`     | integer       | not null, indexed, foreign key   |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |

* `meditation_id` references `meditations`
* `user_id` references `users`
* index on `user_id`, unique: true
* index on `meditation_id`, unique: true

***

### `friendships`

|   **Column Name**   | **Data Type** |         **Details**              |
|---------------------|---------------|----------------------------------|
| `id`                | integer       | not null, primary key            |
| `userA_id`          | integer       | not null, indexed, foreign key   |
| `userB_id`          | integer       | not null, indexed, foreign key   |
| `created_at`        | datetime      | not null                         |
| `updated_at`        | datetime      | not null                         |

* `userA_id` references `users`
* `userB_id` references `users`
* index on `userA_id`
* index on `userB_id`