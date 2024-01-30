# **Database Schema**

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, unique          |
| hashed_password | string    | not null                  |

## `authors`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null, unique          |
| biography       | text      | not null                  |
| posted_by       | integer   | not null, foreign key     |

* `posted_by` references `users.id` on `users` table

## `poems`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| id             | integer   | not null, primary key   |
| title          | string    | not null                |
| author_id      | integer   | not null, foreign key   |
| body           | text      | not null                |
| posted_by      | integer   | not null, foreign key   |
| year_published | integer   | not null                |
| audio          | blob      |                         |

* `posted_by` references `users.id` on `users` table
* `author_id` references `authors.id` on `authors` table

## `authored_poems`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
|author_id       | integer   | not null, foreign key   |
|poem_id         | integer   | not null, foreign key   |

* `author_id` references `authors.id` on `authors` table
* `poem_id` references `poems.id` on `poems` table

## `bookmarks`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
|user_id         | integer   | not null, foreign key   |
|poem_id         | integer   | not null, foreign key   |

* `user_id` references `users.id` on `users` table
* `poem_id` references `poems.id` on `poems` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| body          | text      | not null              |
| user_id       | integer   | not null, foreign key |
| poem_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  |                       |

* `user_id` references `users.id` on `users` table
* `poem_id` references `poems.id` on `poems` table

## `annotations`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| line_number   | integer   | not null                       |
| note          | string    | not null                       |
| user_id       | integer   | not null, foreign key          |
| poem_id       | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  |                                |

* `user_id` references `users.id` on `users` table
* `poem_id` references `poems.id` on `poems` table

## `upvotes`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
|user_id         | integer   | not null, foreign key   |
|annotation_id   | integer   | not null, foreign key   |

* `user_id` references `users.id` on `users` table
* `annotation_id` references `annotations.id` on `annotations` table

## `downvotes`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
|user_id         | integer   | not null, foreign key   |
|annotation_id   | integer   | not null, foreign key   |

* `user_id` references `users.id` on `users` table
* `annotation_id` references `annotations.id` on `annotations` table