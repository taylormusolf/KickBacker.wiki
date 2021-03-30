## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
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
| `id`             | integer   | not null, primary key          |
| `title`          | string    | not null, indexed, unique      |
| `description`    | string    |                                |
| `start_date`     | datetime  | not null                       |
| `end_date`       | datetime  | not null                       |
| `funding_goal`   | float     | not null                       |
| `creator_id`     | integer   | not null, indexed, foreign key |
| `category_id`    | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
* index on `title`, unique: true
* index on `creator_id`
* index on `category_id`
* `creator_id` references `users`
* `category_id` references `categories`

## `categories`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `title`       | string    | not null, indexed, unique |
| `description` | string    |                           |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
* index on `title`, unique: true

## `backings`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `amount`     | float     | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `project_id` | integer   | not null, indexed, foreign key |
| `reward_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `user_id`
* index on `project_id`
* index on `reward_id`
* `user_id` references `users`
* `project_id` references `projects`
* `reward_id` references `rewards`

## `comments`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `user_id`           | integer   | not null, indexed, foreign key |
| `project_id`        | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | foreign key                    |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* index on `user_id`
* index on `project_id`
* `user_id` references `users`
* `project_id` references `projects`
* `parent_comment_id` references `comments`

## `rewards`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | not null                       |
| `project_id`  | integer   | not null, indexed, foreign key |
| `amount`      | float     | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `project_id`
* `project_id` references `projects`

## `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | string    | not null, primary key          |
| `project_id` | integer   | not null, indexed, foreign key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `[:project_id, :user_id]`
* `user_id` references `users`
* `project_id` references `projects`
