# Backend Routes
## HTML
+ `GET /` - StaticPagesController#root

## API Endpoints

### `session`
+ `GET /api/session` - sign in
+ `DELETE /api/session` - sign out

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:userId` - User Profile and links to info

### `events`
+ `GET /api/events` - list of events
+ `GET /api/events/:eventId` - specific event info
+ `POST /api/events` - create event
+ `PATCH /api/events/:eventId` - update event
+ `DELETE /api/events/:eventId` - delete event

### `tickets`
+ `GET /api/tickets/` - list of tickets for user
+ `POST /api/tickets/:ticketId` - register ticket for user
+ `DELETE /api/ticket/:ticketId` - return ticket for user

### `likes`
+ `GET /api/likes` - list of user likes
+ `POST /api/likes` - add liked event for user
+ `DELETE /api/likes` - remove liked event for user



