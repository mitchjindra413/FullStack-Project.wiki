## `users`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
| `id`         | integer   | not null, primary key |
| `first_name` | string    | not null |
| `last_name`  | string    | not null |
| `email`      | string    | not null, indexed, unique |
|`password_digest`| string | not null |
|`session_token`| string   | not null, indexed, unique |
|`bio`         | text      |          |

* indexed on email, unique: true
* has many reviews
* has many reservations
* has many "trips" -> listings through reservations 

## `listings`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
|`id`          | integer   | not null, primary key |

* has many reviews
* has many reservations

## `reviews`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
|`id`          | integer   | not null, primary key |
|`user_id`     | integer   | not null |
|`listing_id`  | integer   | not null |
|'review_desc' | text      | not null |


* belongs to user
* belongs to listing
