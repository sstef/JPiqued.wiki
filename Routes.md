# Routes
  
## HTML
  
+    `GET /` `StaticPagesController#root`
  
## API Endpoints
  
### `users`
+    `GET /api/users` - returns all the user information for populating User Search
+    `GET /api/users/:id` - returns a users show page
+    `PATCH /api/users/:id/edit` - allows a user to edit their information
+    `POST /api/users` - sign up
  
### `session`
+    `POST /api/session` - log in
+    `DELETE /api/session` - log out
  
### `pins`
+    `GET /api/pins` - returns all pins
+    `GET /api/pins/:id` - returns a specific pin
+    `POST /api/pins` - creates a pin
+    `PATCH /api/pins/:id/edit` - edit a pin
+    `DELETE /api/pins/:id` - remove a pin
  
### `boards`
+    `GET /api/:userId/boards`  - returns all boards for a user
+    `GET /api/:userId/:boardId` - returns a board
+    `POST /api/:userId/boards/new` - creates a board
+    `PATCH /api/:userId/:boardId` - edit a board
+    `DELETE /api/:userId/:boardId` - delete a board
  
### `comments`
+    `GET /api/pins/:pinId/comments` - return comments for pin
+    `POST /api/pins/:pinId/comments/new` - create a comment
+    `DELETE /api/comments/:commentId` - delete a comment
  
### `follows`
+    `PATCH /api/users/:id/follow` - follow a user
+    `PATCH /api/users/:id/unfollow` - unfollow a user
  
## Frontend
  
+    `/login` - login
+    `/signup` - signup
+    `/`  - root / feed / homepage route
+    `/feed`  - pin feed, homepage
+    `/users/:userId`  - user profile
+    `/pins/new`  - create a pin
+    `/pins/:pinId`  - pin show
+    `/pins/:pinId/edit`  - update
+    `/users/boards/:boardId`  - board show