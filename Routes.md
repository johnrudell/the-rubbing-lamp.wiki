# Frontend Routes
* `/login`
* `/signup`
* `/root` - homepage, index
* `/projects/new` - create a project
* `/projects/:projectId` - project show
* `/projects/:projectId/edit` - edit a project

# Backend Routes
## Users
* `POST /api/users` - sign up
## Session
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
## Projects
* `POST /api/projects` - create a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project
* `GET /api/projects` - index
* `GET /api/projects/:id` - show a project
