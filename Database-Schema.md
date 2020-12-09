I have to think of clever names for my tables that fit the theme of the application. I also have to figure out a general theme and color scheme.

## `users`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`              | integer     | not null, primary key |
| `username`        | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed, unique |
| `password_digest` | string      | not null |
| `session_token`   | string      | not null, indexed, unique |
| `create_at`       | datetime    | not null |
| `updated_at`      | datetime    | not null |

## `posts`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`              | integer    | not null, primary key |
| `title`           | string     | not null, indexed |
| `description`     | text       |          |
| `user_id`         | integer    | not null, indexed, foreign key |
| `book_id (maybe)` | integer    | not null, indexed, foreign key |
| `create_at`       | datetime   | not null |
| `updated_at`      | datetime   | not null |

* `user_id` references `users`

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