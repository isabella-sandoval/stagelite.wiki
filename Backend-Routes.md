# HTML
`GET / StaticPagesController#root`

# API Endpoints(Backend)
## session
* POST `/api/session` - new session, login
* DELETE `/api/session` - end session, logout

## user
* GET `/api/users/:id` - gets current user profile
* POST `/api/user` - sign up user

## events
* POST `/api/events` -creates event
* GET `/api/events/:id` - specific event
* PATCH `/api/events/:id` - edits event
* DELETE `/api/events/:id` - deletes event

## tickets
* `POST /api/tickets` - creates new ticket
* `PATCH /api/tickets/:id` -edits ticket
* `DELETE /api/tickets/:id` - deletes ticket

## genres
* GET `/api/genres` - shows all genres
* GET `/api/genres/:id` - shows specific genre events
