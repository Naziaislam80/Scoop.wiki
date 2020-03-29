# Database Schema

## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, indexed         |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique          |
| email           | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Messages
| column name      | data type | details           |
|------------------|-----------|-------------------|
| id               | integer   | not null          |
| user_id          | integer   | not null, indexed |
| body             | string    | not null          |
| messageable_type | string    | not null, indexed |
| message_id       | integer   | not null, indexed |
| created_at       | datetime  | not null          |
| updated_at       | datetime  | not null          |
* index on user_id
* index on message_id
* index on messageable_type

## Direct Messages
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| message_id  | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* index on user_id
* index on message_id

## Channels
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| user_id     | integer   | not null, indexed |
| title       | string    | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* index on user_id

## Channel-Subscribers 
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| user_id     | integer   | not null, indexed |
| channel_id  | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* index on user_id
* index on channel_id