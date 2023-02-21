# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#index`

## API Endpoints

### `users`
+ `GET /api/users` - get the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - get the users' servers
+ `GET /api/servers/:id` - get server
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - updates a server
+ `DELETE /api/servers/:id` - remove a server

### `channels`
+ `GET /api/channels` - get the users' channels
+ `GET /api/channels/:id` - get channel
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:id` - updates a channel
+ `DELETE /api/channels/:id` - remove a channel

### `messages`
+ `GET /api/messages` - get the users' messages
+ `GET /api/messages/:id` - get message
+ `POST /api/messages` - creates a message
+ `PATCH /api/messages/:id` - updates a message
+ `DELETE /api/messages/:id` - remove a message