# Backend Routes
## HTML
+ `GET /` - StaticPagesController#root

## API Endpoints

### `session`
+ `GET /api/session` - sign in
+ `DELETE /api/session` - sign out

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:user_id` - User Profile and links to info

### `events`
+ `GET /api/events` - list of events
+ `GET /api/events/:event_id` - specific event info
+ `POST /api/events` - create event
+ `PATCH /api/events/:event_id` - update event
+ `DELETE /api/events/:event_id` - delete event

### `tickets`
+ `GET /api/tickets/` - list of tickets for user
+ `POST /api/tickets/:ticket_id` - register ticket for user
+ `DELETE /api/ticket/:ticket_id` - return ticket for user





