## Backend Routes

### Users
* GET /api/users/:user_id gets all information for a user
* GET /api/direct_messages/:direct_message_id/users gets all users inside a DM
* POST /api/users create a new user in the database. (Sign Up)
* PATCH /api/users/:user_id edit a user in the database

### Session
* POST /api/session log user in
* DELETE /api/session logout

### Channels
* GET /api/channels returns a list of all channels
* GET /api/channels/:channel_id returns all the information for a channel
* POST /api/channels creates a new channel in the database, owner is the current user
* PATCH /api/channels/:id allows a user to edit the channel if they are the admin

### Messages
* POST /api/channels/:channel_id/messages create a new message within a given channel
* PATCH /api/messages/:id edit a message if message's creator is current user
* DELETE /api/messages/:id

### Workspaces
* GET /api/workspace/:workspace_id get all info for a workspace
* POST /api/workspaces create new workspace
* PATCH /api/workspace/:workspace_id edit workspace
* DELETE /api/workspace/:workspace_id delete a workspace if the owner initiated the delete

### Subscriptions
* GET /api/subscriptions/:subscription_id get all info for a subscription
* POST /api/subscriptions create a new subscription
* DELETE /api/subscriptions/:subscription_id delete a new subscription

Direct messages are treated just like messages, they just go within a direct message channel.