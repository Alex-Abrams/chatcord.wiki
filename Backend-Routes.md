## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
*`POST /api/user` - Sign up 

### session
*`POST /api/session` - log in

*`DELETE /api/session` - log out

### servers

*`GET /api/servers` - returns all servers including server_memberships

*`POST /api/servers` - create new server

*`GET /api/server/:id` - returns server information

*`DELETE /api/server/:id` - deletes server (if admin_id matches user_id)

### server members

*`GET /api/servers/:server_id/server_members` - returns all members of server (filtered by server_id)

*`POST` /api/server_members` - creates new server member

### channels

*`GET /api/channels/:id` - returns single channel information 

*`GET /api/servers/:server_id/channels - returns all channels belonging to a server

*`POST /api/servers/:server_id/channels - creates new channel and links it to appropriate server

### comments

*`GET /api/comments/:id` - returns single comment 

*`POST /api/comments` - creates new comment

*`GET /api/channels/:channel_id/comments` - returns all comments (filtered by channel)

### foffine

*`GET /api/fofflines` - returns (randomized) offline names

