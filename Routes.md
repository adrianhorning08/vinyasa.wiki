## Frontend Routes
* `/login`
* `/signup`
* `/project/id`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

### `projects`
* `GET /api/projects/id` - show project
* `POST /api/projects` - create new project
* `DELETE /api/projects/id` - delete project
* `GET /api/projects/id/tasks/id` - get all tasks in the project

### `tasks`
* `POST /api/tasks` - create new task
* `DELETE /api/tasks/id` - delete task 
