# Frontend Routes
* `/` - homepage, index
* `/login`
* `/signup`
* `/profile/:userId` - show a user profile
* `/profile/projects` - show the current user's projects
* `/projects` - project index
* `/projects/new` - create a project
* `/projects/:projectId` - show a project
* `/projects/:projectId/edit` - edit a project
* `/projects/:projectId/rewards` - show a project's rewards / backing page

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
## Rewards
* `POST /api/projects/:id/rewards` - create a project reward
* `PATCH /api/projects/:id/rewards/:id` - edit a project reward
* `DELETE /api/projects/:id/rewards/:id` - delete a project reward
* `GET /api/projects/:id/rewards` - index of a project's rewards
* `GET /api/projects/:id/rewards/:id` - show a project reward
