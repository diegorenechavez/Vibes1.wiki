# **`users`**

|column name   	| data type  	|details/constraints |   	
|---	|---	|---	|
|`id`   	|  integer | not null, primary key    	|   	
| `username`  	| string  |not null, indexed, unique   	|   	
|  `email` 	| string   | not null, indexed, unique  	| 
|`password_digest`|string|  not null|   
|`session_token`| string| not null|
|`created_at` | datetime| not null|
|`updated_at`| datetime| not null|	
* index on `username, uniqueness: true `
* index on `email, uniqueness: true`
* index on `session_token, uniqueness true`


# **`boards`**
|column name   	| data type  	|details/constraints |   	
|---	|---	|---	|
|`id`   	|  integer | not null, primary key    	|   	
| `name`  	| string  |not null   	|   	
|  `user_id` 	| id  | not null 	| 
|`description`|string|  not null|   
|`created_at` | datetime| not null|
|`updated_at`| datetime| not null|	

* `user_id` references the `users` table. A user has many boards and a board belongs to a user.




# **`pins`**
|column name   	| data type  	|details/constraints |   	
|---	|---	|---	|
|`id`   	|  integer | not null, primary key    	|   	
| `description`  	| string  |not null   	|   	
|  `board_id` 	| id  | not null 	|   
|`created_at` | datetime| not null|
|`updated_at`| datetime| not null|	

* `board_id` references the `boards` table. A board has many pins and a pin belongs to a many boards.