## Users Table

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |

## Trails Table 

| Column Name    | Data Type | Details                   |
|----------------|-----------|---------------------------|
| trail_id       | integer   | not null, primary key     |
| location       | string    | not null, indexed, unique |
| length         | integer   | not null, indexed         |
| Route Type     | string    | not null, indexed         |
| Elevation Gain | integer   | not null, indexed         |
| Description    | string    | not null                  |
| Difficulty     | string    | not null, indexed         |

## Likes Table 

| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| likes       | boolean   | true or false     |
| trail_id    | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |

## Reviews Table

| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| body        | string    | not null          |
| trail_id    | integer   | not null, indexed |
| author_id   | integer   | not null, indexed |
| comment     | string    | not null          |
| liker_id    | integer   |                   |

## Comments Table

| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| body        | string    | not null          |
| trail_id    | integer   | not null, indexed |
| author_id   | integer   | not null, indexed |
| post_id     | integer   | not null, indexed |
| liker_id    | integer   |                   |