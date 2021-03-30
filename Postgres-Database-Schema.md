## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | string    | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `projects`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | string    | not null, primary key          |
| `title`          | string    | not null, indexed, unique      |
| `description`    | string    |                                |
| `end_date`       | datetime  | not null                       |
| `funding_goal`   | integer   | not null                       |
| `creator_id`     | integer   | not null, indexed, foreign key |
| `category_id`    | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `title`, unique: true
* index on `creator_id`
* index on `category_id`
* `creator_id` references `users`
* `category_id` references `category`