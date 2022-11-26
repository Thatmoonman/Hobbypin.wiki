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
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* indexed on ```uploader_id, unique:true```

* ```belongs_to pins```

* ```has_many boards```
* ```has_many likes```
* ```has_many comments```