[Database link](https://dbdiagram.io/d/61d4db583205b45b73d71cfb)

## Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| firstName     | string        | not null                  |
| lastName      | string        |                           |
| username      | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |

## Lists
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| name          | string        | not null                  |
| userId        | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `userId` references `users` table

## Tasks
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| name          | string        | not null                  |
| notes         | string        |                           |
| dueDate       | timestamp     |                           |
| completed     | Boolean       | not null, default false   |
| listId        | integer       | not null, FK              |
| userId        | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `userId` references `users` table
* `listId` references `lists` table
