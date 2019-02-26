### HTML 

* `GET /` StaticPagesController#root 

### API Endpoints 

### `users`

* `POST /api/users` - user sign up 

### `session`

* `POST /api/session` - login 

### `posts`

* `GET api/posts` - returns filtered posts
* `GET api/posts/:id` - returns specific post 
* `POST api/posts` - persists new post to back-end database
* `PATCH api/posts/:id` - updates a post and persists new data to back-end database 
* `DELETE api/posts/:id` - removes a post from the back-end database

### `comments`

* `POST api/posts` - persists new comment to back-end database
* `PATCH api/posts/:id` - updates a comment and persists new data to back-end database 
* `DELETE api/posts/:id` - removes a comment from the back-end database


