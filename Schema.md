# Schema Information

## `users`
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | integer   | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `email`           | string    | not null                  |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `img_url`         | string    |                           |
* index on `username, unique: true`
* index on `session_token, unique: true`

## `photos`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `user_id`     | integer   | not null, foreign key, indexed |
| `img_url`     | string    | not null                       |
* `user_id` references `users`
* index on `user_id`
* `album_id` references `albums`
* index on `album_id`
* index on `[:title, :user_id], unique: true`

## `albums`
> | column name | data type | details                        |
> |-------------|-----------|--------------------------------|
> | `id`          | integer   | not null, primary key          |
> | `title`       | string    | not null                       |
> | `user_id`     | integer   | not null, foreign key, indexed |
* `user_id` references `users`
* index on `user_id`
* index on `[:title, :user_id], unique: true`

## `album_photos`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `photo_id`    | integer   | not null, foreign key, indexed |
| `album_id`    | integer   | not null, foreign key, indexed |
* `photo_id` references `photos`
* index on `photo_id`
* `album_id` references `albums`
* index on `album_id`

## `comments`
> | column name | data type | details                        |
> |-------------|-----------|--------------------------------|
> | `id`          | integer   | not null, primary key          |
> | `body`        | text      | not null                       |
> | `user_id`     | integer   | not null, foreign key, indexed |
> | `photo_id`    | integer   | not null, foreign key, indexed |
* `user_id` references `users`
* index on `user_id`
* `photo_id` references `users`
* index on `photo_id`

## `tags`
> | column name | data type | details                        |
> |-------------|-----------|--------------------------------|
> | `id`          | integer   | not null, primary key          |
> | `label`       | string    | not null                       |
> | `photo_id`    | integer   | not null, foreign key, indexed |
* `photo_id` references `users`
* index on `photo_id`
* index on `[:id, :photo_id], unique: true`