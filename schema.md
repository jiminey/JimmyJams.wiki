# `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique:true`
* index on `session_token, unique:true`
* user has_many `uploaded_songs` 
* user has_one `playlist`
* user has_many `user_comments`


# `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `uploader_id`     | integer   | not null, indexed, foreign key |
| `artist`      | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* songs belongs_to a user through foreign_key: `uploader_id`
* songs has_many `playlist_songs`
* songs has_many `song_comments`

# playlists

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `creator_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* playlist belongs_to a user through foreign key: `creator_id`
* playlist has_many playlist_songs 

# playlist's songs

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `song_id`     | integer   | not null, indexed, foreign key |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* playlist_songs belongs_to a song through foreign key: `song_id`
* playlist_songs belongs_to a playlist through foreign key: `playlist_id`

# comments
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `song_comment_id`     | integer   | not null, indexed, foreign key |
| `user_comment_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* comments belongs_to a user through foreign key: `user_comment_id`
* comments belongs_to a song through foreign key: `song_comment_id`

