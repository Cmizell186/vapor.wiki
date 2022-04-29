
![-db](https://user-images.githubusercontent.com/89172742/165867956-81e6843d-6624-48d5-80aa-9cc726e70bcc.png)

[DB Schema link](https://dbdiagram.io/d/6267322c95e7f23c616f4457)

# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstname   | string    | not null                  |
| lastname    | string    | not null                  |
| username    | string    | not null, unique          |
| email       | string    | not null, indexed, unique |
| age         | integer   | not null                  |
| password    | string    | not null                  |
| profile_pic  | text      | not null                  |

## `Games`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| price       | decimal   | not null              |
| description | text      | not null              |
| genre       | string    | not null              |
| video       | text      | not null              |
| img         | text      | not null              |
| release_date | date      | not null              |
| is_mature    | boolean   | not null              |

* `user_id` references `users` table

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| is_recommended | boolean   | not null              |
| content       | text      | not null              |
| game_id       | int       | not null              |
| user_id       | integer   | not null, foreign key |

* `user_id` references `users` table

## `Library`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| user_id       | integer   | not null, indexed, primary key, foreign key |
| game_id       | integer   | not null, indexed, primary key, foreign key |

## `Linktag`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| tag_id        | integer   | not null, indexed, foreign key |
| game_id       | integer   | not null, indexed, foreign key |

## `Tags`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null, indexed, foreign key |