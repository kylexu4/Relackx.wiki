## Frontend Routes and Components

### Landing
* root, "/"
* sign up and login components will be modals on this page
* Also has UI that displays the current features of the application (do this last)

### App namespace hold all routes for the slack application itself (only accessible to logged in users)
* "/app" Hold all basic components of the app
  * Needs to hold sidebar component
  * Holds header component
  * Holds right panel component
  * Holds main presentational component

* "/app/user/:user_id
  * Will hold the "workspace" unless the bonus portion of workspaces is completed
  * This will hold all information listed below inside a workspace


* "/app/:workspaceId"
  * Access to a workspace
  * This will hold a sidebar, header, and right bar

* "/app/:workspaceId/channels/:channelId
  * Access to channel chat (Channel Component)
  * This component will be rendered on the main area of the page

