# Data Schema

***

## Users
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| password_digest | string        | not null,                 |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* indexed on ```username, unique:true```
* indexed on ```session_token, unique:true```

* ```has_many pins```
* ```has_many liked_pins through pins```
* ```has_many commented_pins through pins```
* ```has_many boards```
* ```has_many likes```
* ```has_many comments```
* ```has_many followers```
* ```has_many follows```

***

# Pins
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | string        | not null, primary key          |
| title           | string        | not null                       |
| description     | string        |                                |
| uploader_id     | integer       | not null, foreign key, indexed |
| board_id        | integer       | not null, foreign key, indexed |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* indexed on ```uploader_id, unique:true```

* ```belongs_to uploader```
* ```belongs_to board```

* ```has_many likes```
* ```has_many comments```

***

# Boards
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | string        | not null, primary key          |
| title           | string        | not null                       |
| user_id         | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* indexed on ```user_id, unique:true```

* ```belongs_to user```
* ```has_many pins```

***

# Followers
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | string        | not null, primary key          |
| follower_id     | integer       | not null, indexed, foreign key |
| following_id    | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* indexed on ```follower_id```
* indexed on ```following_id```

* ```belongs_to follower```
* ```belongs_to following```

***

# Likes
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | string        | not null, primary key          |
| liker_id        | integer       | not null, indexed, foreign key |
| pin_id          | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* indexed on ```liker_id```
* indexed on ```pin_id```

* ```belongs_to liker```
* ```belongs_to pin```

***

# Comments
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | string        | not null, primary key          |
| text            | string        | not null                       |
| commenter_id    | integer       | not null, indexed, foreign key |
| pin_id          | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* indexed on ```commenter_id```
* indexed on ```pin_id```

* ```belongs_to commenter```
* ```belongs_to pin```