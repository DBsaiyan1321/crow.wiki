I have to think of clever names for my tables that fit the theme of the application. I also have to figure out a general theme and color scheme.

## `users`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`              | integer     | not null, primary key |
| `first_name`      | string      |      |
| `last_name`      | string      |      |
| `username`        | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed, unique |
| `password_digest` | string      | not null |
| `session_token`   | string      | not null, indexed, unique |
| `create_at`       | datetime    | not null |
| `updated_at`      | datetime    | not null |

* `first_name` and `last_name` are just there if the user wants to put it.
* Might add more to this and posts down the line.

## `posts`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`              | integer    | not null, primary key |
| `title`           | string     | not null, indexed |
| `description`     | text       |          |
| `feeling`         | integer    |          |
| `start_page`      | integer    | not null |
| `end_page`        | integer    | not null |
| `date / time`     | datetime   | not null |
| `user_id`         | integer    | not null, indexed, foreign key |
| `book_id (maybe)` | integer    | not null, indexed, foreign key |
| `create_at`       | datetime   | not null |
| `updated_at`      | datetime   | not null |

* `user_id` references `users`
* I don't know if I need date / time since I have create_at and updated_at. I want the post to show the date it was made. Like how IG says 1H Ago or the date it was made.
* I think start_page and end_page is necessary, because this is supposed to be a reading tracker app. 
* I might be able to change `description` to `summary`.
* `feeling` row will be like my Runkeeper how it asks how the run felt. The frontend will have a specific icon associated with the integer. 
* Maybe I will have image uploading in the future for this. 
* Maybe I will have a `private` column if the user doesn't want to share the post with others. Again, that is down the line when feed, friends, and profile features are implemented. 

## `friends`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `friend_id`   | integer   | not null, indexed, foreign key |
| `create_at`   | datetime  | not null |
| `updated_at`  | datetime  | not null |

* `user_id` references `users`
* `friend_id` references `users`

## `reviews`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`          | integer  | not null, primary key |
| `body`        | string   | not null |
| `user_id`     | integer  | not null, indexed, foreign key |
| `post_id`     | integer  | not null, indexed, foreign key |
| `create_at`   | datetime | not null |
| `updated_at`  | datetime | not null |

* `user_id` references `users`
* `post_id` references `posts`

## `topics/categories/...`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string      |   not null, unique |
| `create_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

## `followers/watchers/...`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      |    not null, indexed, foreign key |
| `follower_id`      | integer      |    not null, indexed, foreign key |
| `create_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

* `user_id` references `users`
* `follower_id` references `users`