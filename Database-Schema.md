
![-db](https://user-images.githubusercontent.com/89172742/165637102-36268a0d-4da4-4c2a-9d95-23b02e093a3a.png)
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
| creditcard  | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `Games`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | text      | not null              |
| genre       | string    | not null              |
| releasedate | date      | not null              |
| ismature    | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| isrecommended | boolean   | not null              |
| content       | text      | not null              |
| gameid        | int       | not null              |
| userId        | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `fauxCommentId` references `fauxcomments` table

## `Cart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| gameId        | integer   | not null, indexed, foreign key |

* `userId` references `users` table
* `fauxTweetId` references `fauxtweets` table
* `fauxCommentId` references `fauxcomments` table

## `Library`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| gameId        | integer   | not null, indexed, foreign key |

## `Linktag`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| tagId        | integer   | not null, indexed, foreign key |
| gameId        | integer   | not null, indexed, foreign key |

## `Tags`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null, indexed, foreign key |