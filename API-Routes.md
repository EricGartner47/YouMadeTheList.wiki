`/api/auth/`
* GET - authenticates user

`/api/auth/login`
* GET - logs in user

`/api/auth/logout`
* GET - logs out user

`/api/auth/signup`
* POST - creates user

`/api/auth/unauthorized`
* GET - returns unauthorized JSON when authentication fails

`/api/users/`
* GET - returns all users

`/api/users/:id`
* GET - return user with id

`/api/users/:id/tasks`
* GET - retrieves tasks that a user has created
* POST - creates a new task for a user

`/api/users/:id/lists`
* GET  - retrieves lists that a user has created
* POST - creates a new list for a user

`/api/users/:id/tasks/:list_id`
* GET - retrieves tasks in lists

`/api/tasks/:id`
* GET - retrieves a task's information
* PUT - updates a task
* DELETE - deletes a task

`/api/lists/:id`
* PUT - update list
* DELETE - delete list