<h1>Users</h1>
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_toke    | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


<h1>Songs</h1>
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |