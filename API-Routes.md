`/api/auth/`
* GET - authenticates user

* DELETE - logs out user

`/api/auth/login`
* GET - logs in user

`/api/auth/logout`
* GET - logs out user

`/api/auth/signup`
* POST - creates user

`/api/auth/unauthorized`
* GET - returns unauthorized JSON when authentication fails

`/api/users`
* POST - signs up a new user

`/api/users/:id`
* PUT - updates a user's information
* DELETE - deletes a user's account

`/api/users/:id/tasks`
* GET - retrieves tasks that a user has created
* POST - creates a new task for a user

`/api/users/:id/lists`
* GET  - retrieves lists that a user has created
* POST - creates a new list for a user

`/api/users/:id/lists/:listId`
* GET - retrieves information for a specific list that the user has created
* PUT - updates a list that a user has created
* DELETE - deletes a list that a user has created

`/api/users/:id/lists/:listId/tasks`
* GET - retrieves tasks that are in a list that a user has created

`/api/tasks/:id`
* GET - retrieves a task's information
* PUT - updates a task
* DELETE - deletes a task