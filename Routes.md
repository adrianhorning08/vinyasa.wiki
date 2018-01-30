## Frontend Routes
* `/login`
* `/signup`
* `/project/id`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up
* `GET /api/users/id` - users show page

### `projects`
* `GET /api/projects/id` - show project
* `POST /api/projects` - create new project
* `PATCH /api/projects/id` - update project
* `DELETE /api/projects/id` - delete project
* `GET /api/projects/id` - get all tasks in the project

### `tasks`
* `GET /api/tasks` - list of all tasks
* `PATCH /api/tasks/id` - update task
* `POST /api/tasks` - create new task
* `DELETE /api/tasks/id` - delete task 

### `teams`
* `GET /api/teams` - index of all teams
* `POST /api/teams` - create new team
* `PATCH /api/teams/id` - update team
* `DELETE /api/teams/id` - delete team
