## Frontend Routes and Components

### Landing
* root, "/"
* sign up and login components will be modals on this page

### App namespace hold all routes for the slack application itself (only accessible to logged in users)
* "/app" Hold all basic components of the app
  * Needs to hold sidebar component
  * Holds header component
  * Holds right panel component
  * Holds main presentational component

* "/app/:workspaceId"
  * Access to a workspace
  * "/app/:workspaceId/channels/:channelId" (Access particular channel)

* "/app/:workspaceId/channels/:channelId
  * Access to channel chat
  * Channel component renders


