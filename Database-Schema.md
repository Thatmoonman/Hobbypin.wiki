# Data Schema

***

## `users`
| **column name**      | **data type** | **details**               |
|----------------------|---------------|---------------------------|
| `id`                 | integer       | not null, primary key     |
| `username`           | string        | not null, indexed, unique |
| `email`              | string        | not null, indexed, unique |
| `age`                | string        |                           |
| `password_digest`    | string        | not null,                 |
| `session_token`      | string        | not null, indexed, unique |
| `first_name`         | string        |                           |
| `last_name`          | string        |                           |
| `about`              | string        |                           |
| `preferred_pronouns` | string        |                           |
| `website`            | string        |                           |
| `img_url`            | string        |                           |
| `created_at`         | datetime      | not null                  |
| `updated_at`         | datetime      | not null                  |

* indexed on `username, unique:true`
* indexed on `session_token, unique:true`

* `has_one_attached photo`
* `has_many pins`
* `has_many boards`

* `has_many commented_pins through pins`
* `has_many comments`
* `has_many followers`
* `has_many follows`

***

# `pins`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | string        | not null, primary key          |
| `title`           | string        | not null                       |
| `description`     | string        |                                |
| `uploader_id`     | integer       | not null, foreign key, indexed |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* indexed on `uploader_id, unique:true`

* `belongs_to uploader`

* `has_many comments`
* `has_many boards through pinned_boards`

***

# `boards`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | string        | not null, primary key          |
| `title`         | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* indexed on `user_id, unique:true`

* `belongs_to user`
* `has_many pins through pinned_boards`

***

# `pinned_boards`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | string        | not null, primary key          |
| `pin_id`        | integer       | not null, indexed, foreign key |
| `board_id`      | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* indexed_on `pin_id`
* indexed_on `board_id`

* `belongs_to pin`
* `belongs_to board`

***

# `follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | string        | not null, primary key          |
| `follower_id`   | integer       | not null, indexed, foreign key |
| `following_id`  | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* indexed on `follower_id`
* indexed on `following_id`

* `belongs_to follower`
* `belongs_to following`

***

# `comments`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | string        | not null, primary key          |
| `text`          | string        | not null                       |
| `commenter_id`  | integer       | not null, indexed, foreign key |
| `pin_id`        | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* indexed on `commenter_id`
* indexed on `pin_id`

* `belongs_to commenter`
* `belongs_to pin`