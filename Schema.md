# Database Schema
  
## `users`
  
| column name   | data type  | details                   |
| ------------- |:----------:| -------------------------:|
| `id`	        | integer    | not null, primary key     |
|`username`	| string     | not null, indexed         |
|`email`	        | string     | not null, indexed, unique |
|`img_url`	| string     | not null                  |
|`password_digest`| string     | not null                  |
|`session_token`  | string     | not null, indexed, unique |
| `follows`       | integer    | default: [], array: true  |
| `created_at`	| datetime   | not null                  |
| `updated_at`	| datetime   | not null                  |

  
## `pins`
  
| column name   | data type  | details                   |
| ------------- |:----------:| -------------------------:|
| `id`	        | integer    | not null, primary key     |
|`image_url`	| string     | not null                  |
|`description`    | text       | not null                  |
|`link_url`	| string     |                           |
|`creator_id`     | integer    | not null                  |
| `keywords`      | integer    | default: [], array: true  |
| `created_at`	| datetime   | not null                  |
| `updated_at`	| datetime   | not null                  |
+    `creator_id` references `users`
  
## `boards`
  
| column name   | data type  | details                   |
| ------------- |:----------:| -------------------------:|
| `id`	        | integer    | not null, primary key     |
|`name`     	| string     | not null                  |
|`description`    | string     | not null                  |
|`creator_id`	| integer    | not null                  |
| `pin_ids`       | integer    | default: [], array: true  |
| `created_at`	| datetime   | not null                  |
| `updated_at`	| datetime   | not null                  |
+    `pin_ids` references `pins`
+    `creator_id` references `users`
  
## `comments`
  
| column name   | data type  | details                   |
| ------------- |:----------:| -------------------------:|
| `id`	        | integer    | not null, primary key     |
|`author_id`	| integer    | not null                  |
|`body` 	        | text       | not null                  |
|`pin_id` 	| integer    | not null                  |
| `created_at`	| datetime   | not null                  |
| `updated_at`	| datetime   | not null                  |
+    `pin_id` references `pins`
+    `author_id` references `users`