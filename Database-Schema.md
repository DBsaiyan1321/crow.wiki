## `users`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, indexed, unique |
| `email`      | string      |   not null, indexed, unique |
| `profile_pic_url`      | string      |    |
| `password_digest`      | string      |   not null |
| `session_token`      | string      |   not null, indexed, unique |
| `create_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

## `imaginations (posts)`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `title`      | string      |   not null, indexed |
| `description`      | text      |   |
| `artist_id` | integer      |    not null, indexed, foreign key |
| `topic_id` | integer      |    not null, indexed, foreign key |
| `create_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

* `artist_id` references `users`
* `topic_id` references `topics`

## `likes/favorites/...`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `user_id`      | integer      |    not null, indexed, foreign key |
| `imagination_id` | integer      |    not null, indexed, foreign key |
| `create_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

* `user_id` references `users`
* `imagination_id` references `imaginations (posts)`

## `comments/...`

| Column Names       | Data Types           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `body`     | string | not null |
| `user_id`      | integer      |    not null, indexed, foreign key |
| `imagination_id` | integer      |    not null, indexed, foreign key |
| `create_at`      | datetime      |   not null |
| `updated_at`      | datetime      |   not null |

* `user_id` references `users`
* `imagination_id` references `imaginations (posts)`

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
