
Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| firstName     | string        | not null                  |
| lastName      | string        |                           |
| username      | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Lists
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| name          | string        | not null                  |
| userId        | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `userId` references `users` table

Tasks
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| name          | string        | not null                  |
| notes         | string        | not null                  |
| dueDate       | datetime      |                           |
| completed     | Boolean       |                           |
| listId        | integer       | not null, FK              |
| userId        | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `userId` references `users` table
* `listId` references `lists` table
