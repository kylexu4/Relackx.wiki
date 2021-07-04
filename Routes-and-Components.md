## Frontend Routes and Components

### Landing
* root, "/"
* sign up and login components will be modals on this page
* Also has UI that displays the current features of the application (do this last)

### App namespace hold all routes for the slack application itself (only accessible to logged in users)

* "/app/select
  * Allows users to select their workspace, only exists after the workspaces have been implemented
  * By default, demo users will bypass this and move directly to the application

* "/app/:workspaceId"
  * Access to a the application is through a workspace
  * Needs to hold sidebar component
  * Holds header component
  * Holds right panel component
  * Holds main presentational component

* "/app/:workspaceId/channels
  * Index for all channels for users to find available channels


* "/app/:workspaceId/channels/:channelId
  * Access to channel chat (Channel Component)
  * This component will be rendered on the main area of the page

Note: I think this is short but I don't know whats missing