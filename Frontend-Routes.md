# User-facing routes
## `/login`
### Log in page
This page displays a log in form

* `GET /users/login`
* `POST /users/login`

## `/signup`
This page displays a signup form.

### Sign up page
* `GET /users/signup`
* `POST /users/signup`

## `/`
This page displays a splash page with navigation options in the header

### Home page
* `GET /`

## `/app`
This page displays "You Made The List" app
* `GET /app`

## `/app/tasks`
This page shows all of the incomplete tasks the user has created. The user can also create a new task.
* `GET /app/tasks`
* `POST /app/tasks`

## `/app/tasks/completed`
This page shows all of the tasks the user has completed
* `GET /app/tasks/completed`

## `/app/tasks/:taskid`
This page shows the information for a specified incomplete task, and the user can update the task information
* `GET /app/tasks/:taskid`
* `PUT /app/tasks/:taskid`
* `DELETE /app/tasks/:taskid`

## `/app/tasks/completed/:taskid`
This page shows the information for a specified completed task, and the user can update the task information
* `GET /app/tasks/completed/:taskid`
* `PUT /app/tasks/completed/:taskid`
* `DELETE /app/tasks/:taskid`

## `/app/lists`
This page displays all of the lists and allows a user to create a new list
* `GET /app/lists`
* `POST /app/lists`

## `/app/lists/:listid`
This page displays all of the tasks in a specified list
* `GET /app/lists/:listId`
* `PUT /app/lists/:listId`

## `/app/users/:userId`
This page displays a user's information and allows them to update their info.
* `GET /app/users/:userId`
* `PUT /app/users/:userId`
* `DELETE /app/users/:userId`