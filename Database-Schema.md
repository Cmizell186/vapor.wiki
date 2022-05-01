
![-db](https://user-images.githubusercontent.com/89172742/166166234-406e3f93-5f0d-4fb4-8f2d-c2028420ad04.png)

[DB Schema link](https://dbdiagram.io/d/6267322c95e7f23c616f4457)

# **Database Schema**

## `Users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, indexed, unique |
| password        | string    | not null                  |
| profile_picture | text      | not null                  |

## `Games`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| title        | string    | not null              |
| price        | decimal   | not null              |
| description  | text      | not null              |
| release_date | date      | not null              |
| is_mature    | boolean   | not null              |
| video        | text      | not null              |
| img          | text      | not null              |
| developer    | string    | not null              |

## `Reviews`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| is_recommended | boolean   | not null              |
| content        | text      | not null              |
| game_id        | int       | not null, foreign key |
| user_id        | integer   | not null, foreign key |

* `game_id` references `Games` table
* `user_id` references `Users` table


## `Library`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| is_owned      | boolean   |                                             |
| user_id       | integer   | not null, indexed, primary key, foreign key |
| game_id       | integer   | not null, indexed, primary key, foreign key |

* `game_id` references `Games` table
* `user_id` references `Users` table

## `Images`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| id            | integer   |                                             |
| image         | string    | not null                                    |
| user_id       | integer   | not null, indexed, primary key, foreign key |
| game_id       | integer   | not null, indexed, primary key, foreign key |

* `game_id` references `Games` table
* `user_id` references `Users` table

## `Tag`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| genre_id      | integer   | not null, indexed, foreign key |
| game_id       | integer   | not null, indexed, foreign key |

* `genre_id` references `Genre` table
* `game_id` references `Games` table


## `Genre`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null, indexed, foreign key |