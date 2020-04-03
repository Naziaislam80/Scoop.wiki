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
* has_many :direct_messages,
* has_many :channels,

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
* belongs_to :User
* belongs_to :Channel
* has_many :direct_messages

## Direct Messages
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| message_id  | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* belongs_to :Message,
* belongs_to :User

## Channels
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| user_id     | integer   | not null, indexed |
| title       | string    | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* belongs_to :User,
* has_many :messages
 

## Channel-Subscribers 
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| user_id     | integer   | not null, indexed |
| channel_id  | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* belongs_to :User,
* belongs_to :Channel