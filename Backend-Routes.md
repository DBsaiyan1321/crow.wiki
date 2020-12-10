## HTML
* `GET /` `StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `reviews`
* `POST /api/posts/:post_id/reviews` - like a post
* `DELETE /api/posts/:post_id/reviews` - unlike a post
* `PATCH /api/posts/:post_id/reviews` - edit a post

### `likes`
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes` - unlike a post

### `topics`
* `GET /api/topics` - returns topics
* `GET /api/topics/:id` - returns topic