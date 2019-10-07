## HTML
  * `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
  * `GET /api/users/` - returns a list of the Users in the currently active Server
  * `GET /api/users/:userId` - returns detailed information on a User
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `servers`
  * `GET /api/servers` - returns a list of Servers that the current User belongs to
  * `GET /api/servers/:serverId` - returns detailed information on a Server
  * `POST /api/servers` - create a Server
  * `PATCH /api/servers/:serverId` - edit Server information (*)
  * `DELETE /api/servers/:serverId` - delete a Server (*)

### `channels`
  * `GET /api/servers/:serverId/channels` - returns a list of channels in the currently active Server
  * `GET /api/channels/:channelId` - returns detailed information on a Channel
  * `POST /api/servers/:serverId/channels` - creates a channel in the currently active Server (*)
  * `PATCH /api/channels/:channelId` - edit Channel information (*)
  * `DELETE /api/channels/:channelId` - delete a Channel (*)

### `messages`
  * `GET /api/channels/:channelId/messages` - returns a list of Messages in the currently active Channel
  * `POST /api/channels/:channelId/messages` - create a Message
  * `PATCH /api/messages/:messageId` - edit a message (**)
  * `DELETE /api/messages/:messageId` - delete a message (*) or (**)

### `roles`
  * `GET /api/servers/:serverId/roles` - returns a list of Roles in the currently active Server
  * `POST /api/servers/:serverId/roles` - create a Role (*)
  * `DELETE /api/roles/:roleId` - delete a Role (*)

___
Notes:

 (*) only if the current User has Admin Permissions in the Server

 (**) only if the current User is the Author of the Message