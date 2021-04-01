## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
###  `users`
* `POST /api/users` - sign up
###  session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
###  `projects`
* `GET /api/projects` - returns all projects
* `GET /api/projects/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project
###  `likes`
* `POST /api/likes` - like a project
* `DELETE /api/likes/:id` - unlike a project