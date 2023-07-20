## `members` 

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ index on `email, unique: true`
+ `has many reviews`
+ `has many favorited_trails`
+ `has many completed trails`

## `trails`

| Column Name    | Data Type | Details                   |
|----------------|-----------|---------------------------|
| `trail_id`     | integer   | not null, primary key     |
| `location`     | string    | not null, indexed, unique |
| `length`       | integer   | not null, indexed         |
| `route_type`   | string    | not null, indexed         |
|`elevation_gain`| integer   | not null, indexed         |
| `description`  | string    | not null                  |
| `difficulty`   | string    | not null, indexed         |
| `completed`    | boolean   |                           |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |
+ index on `length, unique: true`
+ index on `route_type, unique: true`
+ index on `elevation_gain, unique: true`
+ index on `difficulty, unique: true`
+ `has many favorites`
+ `has many users_favorited`
+ `has many reviews`
+ `has many review_authors`

## `favorites`

| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| `favorites` | boolean   | not null          |
| `trail_id`  | integer   | not null, indexed |
| `member_id` | integer   | not null, indexed |
| `created_at`| datetime  | not null          |
| `updated_at`| datetime  | not null          |
+ index on `trail_id, unique: true`
+ index on `member_id, unique: true`
+ index on `member_id, scope: trail_id`
+ `belongs to member`
+ `belongs to trail`

## `reviews`

| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| `body`      | string    | not null          |
| `trail_id`  | integer   | not null, indexed |
| `author_id` | integer   | not null, indexed |
| `created_at`| datetime  | not null          |
| `updated_at`| datetime  | not null          |
+ index on `trail_id, unique: true`
+ index on `author_id, unique: true`
+ index on `author_id, scope: trail_id`
+ `belongs to author`
+ `belongs to trail`
