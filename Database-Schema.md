[Database](https://dbdiagram.io/d/61d4db583205b45b73d71cfb)

## Users
| Column name    | Data Type     | Details                   |
| -------------- | ------------- | ------------------------- |
| id             | integer       | not null, PK              |
| first_name     | string        | not null                  |
| last_name      | string        |                           |
| username       | string        | not null, unique          |
| email          | string        | not null, indexed, unique |
| hashed_password| string.binary | not null                  |
| created_at     | timestamp     | not null                  |
| updated_at     | timestamp     | not null                  |

## Lists
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| name          | string        | not null                  |
| user_id       | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user_id` references `users` table

## Tasks
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| name          | string        | not null                  |
| notes         | string        |                           |
| due_date      | timestamp     |                           |
| completed     | Boolean       | not null, default false   |
| completed_date| timestamp     |                           |
| list_id       | integer       | not null, FK              |
| user_id       | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user_id` references `users` table
* `list_id` references `lists` table
