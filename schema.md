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
* has_many :work_spaces,
* has_many :channels,

## Messages
| column name      | data type | details           |
|------------------|-----------|-------------------|
| id               | integer   | not null          |
| user_id          | integer   | not null, indexed |
| channel_id       | integer   | not null, indexed |
| body             | string    | not null          |
| created_at       | datetime  | not null          |
| updated_at       | datetime  | not null          |
* belongs_to :User
* belongs_to :Channel


## Work Spaces 
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| user_id     | integer   | not null, indexed |
| name        | string    | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* belongs_to :User
* has_many :Channels

## Channels
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null          |
| title       | string    | not null          |
| work_space_id  | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* belongs_to :work_space
 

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