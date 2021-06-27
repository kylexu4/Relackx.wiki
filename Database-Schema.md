## Schema List

##Schema Diagram, arrows indicate belong to references
### Diamonds indicate join tables, rectangles indicate regular tables
![Schema](https://cdn.discordapp.com/attachments/845320856175116288/858098304718077962/schema.png)

### Users
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``email``|string|required, indexed, unique|
|``first_name``|string|required|
|``last_name``|string|required|
|``password_digest``|string|required|
|``session_token``|string|required, indexed, unique|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|

***

### Messages
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``content``|text|required|
|``author_id``|integer|required, foreign key, indexed|
|``workspace_id``|integer|required, foreign key, indexed|
|``channel_id``|integer|required, foreign key, indexed|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|

***

### Channels
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``name``|string|required|
|``workspace_id``|integer|required, foreign key, indexed|
|``channel_id``|integer|required, foreign key, indexed|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|

***

### User_channels
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``user_id``|integer|required, foreign key, indexed|
|``channel_id``|integer|required, foreign key, indexed|
|``channel_id``|integer|required, foreign key, indexed|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|


***

### Workspace
| Column Name | Date Type | Detail | 
|-|-|-|
|id|integer|required, primary key|
|owner_id|integer|required, foreign key, indexed|
|channel_id|integer|required, foreign key, indexed|
|created_at|datetime|required|
|updated_at|datetime|required|

***

### workspace_users_join_table
| Column Name | Date Type | Detail | 
|-|-|-|
|id|integer|required, primary key|
|user_id|integer|required, foreign key, indexed|
|workspace_id|integer|required, foreign key, indexed|