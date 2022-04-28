
![-db](https://user-images.githubusercontent.com/89172742/165853103-ec0307c9-2891-4f96-9036-96b0669e426a.png)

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
| profilepic  | text      | not null                  |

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
| releasedate | date      | not null              |
| ismature    | boolean   | not null              |

* `userId` references `users` table

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| isrecommended | boolean   | not null              |
| content       | text      | not null              |
| game_id       | int       | not null              |
| user_id       | integer   | not null, foreign key |

* `user_id` references `users` table

## `Cart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| gameId        | integer   | not null, indexed, foreign key |

* `userId` references `users` table

## `Library`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| game_id       | integer   | not null, indexed, foreign key |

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