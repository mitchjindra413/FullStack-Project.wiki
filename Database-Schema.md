## `users`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
| `id`         | integer   | not null, primary key |
| `first_name` | string    | not null |
| `last_name`  | string    | not null |
| `email`      | string    | not null, indexed, unique |
|`password_digest`| string | not null |
|`session_token`| string   | not null, indexed, unique |
* indexed on email, unique: true
