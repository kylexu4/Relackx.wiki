## Schema List

##Schema Diagram, arrows indicate belong to references
### Diamonds indicate join tables, rectangles indicate regular tables
![Schema](https://cdn.discordapp.com/attachments/845320856175116288/858098304718077962/schema.png)

### users
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``email``|string|required, indexed, unique|
|``first_name``|string|required|
|``last_name``|string|required|
|``fav_color``|string|required, for FUN!|
|``password_digest``|string|required|
|``session_token``|string|required, indexed, unique|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|

***

### messages
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``content``|text|required|
|``author_id``|integer|required, foreign key, indexed|
|``channel_id``|integer|required, foreign key, indexed|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|
* author_id will reference the users table
* channel_id will reference the channels table

***

### channels
| Column Name | Date Type | Detail | 
|-|-|-|
|``id``|integer|required, primary key|
|``name``|string|required, unique with respect to workspace|
|``dm_flag``|boolean|required|
|``owner_id|integer|required, foreign key|
|``workspace_id``|integer|required, foreign key, indexed|
|``description``|text|optional|
|``created_at``|datetime|required|
|``updated_at``|datetime|required|
* owner_id references users table
* workspace_id references workspace table
***

### workspaces (bonus)
| Column Name | Date Type | Detail | 
|-|-|-|
|id|integer|required, primary key|
|name|string|required|
|owner_id|integer|required, foreign key, indexed|
|created_at|datetime|required|
|updated_at|datetime|required|
* owner_id references user table
***

### workspace_users_join_table (bonus)
| Column Name | Date Type | Detail | 
|-|-|-|
|id|integer|required, primary key|
|user_id|integer|required, foreign key, indexed|
|channel_id|integer|required, foreign key, indexed|
|workspace_id|integer|required, foreign key, indexed|
|identifier|reference|polymorphic|
* channel_id references channels
* workspace_id references workspaces