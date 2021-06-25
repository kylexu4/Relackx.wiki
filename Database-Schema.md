## Schema List

##Schema Diagram, arrows indicate belong to references
### Diamonds indicate join tables, rectangles indicate regular tables
![Schema](https://cdn.discordapp.com/attachments/845320856175116288/857801811728793610/schema.png)

| Column Name | Date Type | Detail | 
|-|-|-|
|id|integer|required, primary key|
|email|string|required, indexed, unique|
|first_name|string|required|
|last_name|string|required|
|password_digest|string|required|
|session_token|string|required, indexed, unique|
|created_at|datetime|required|
|updated_at|datetime|required|

| Column Name | Date Type | Detail | 
|-|-|-|
|||