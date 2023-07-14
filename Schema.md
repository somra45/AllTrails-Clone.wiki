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