## `users`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
| `id`         | bigint    | not null, primary key |
| `first_name` | string    | not null |
| `last_name`  | string    | not null |
| `birthdate`  | date      | not null |
| `email`      | string    | not null, indexed, unique |
|`password_digest`| string | not null |
|`session_token`| string   | not null, indexed, unique |
|`bio`         | text      |          | 

* indexed on email, unique: true
* birthdate custom val 18+ years
* has many :reviews
* has many :reservations
* has many :trips -> listings through reservations 

## `listings`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
|`id`          | bigint    | not null, primary key |
|`owner_id`    | bigint    | not null, foreign key |
|`street_address`| string  | not null, unique |
|`city`        | string    | not null |
|`zip_code`    | string    | not null |
|`state`       | string    | not null |
|`country`     | string    | not null |
|`unique_type` | string    | not null |
|`property_type`| string   | not null |
|`max_guests`  | integer   | not null |
|`night_price` | integer   | not null |
|`cleaning_fee`| integer   | not null |
|`description` | text      | not null |
|`num_bedrooms`| integer   | not null |
|`num_beds`    | integer   | not null |
|`num_baths`   | integer   | not null |

* owner_id -> user table: id
* has one :owner
* has many :reviews
* has many :reservations
* has many :guests -> users through reservations

## `reviews`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
|`id`          | bigint    | not null, primary key |
|`user_id`     | bigint    | not null, foreign key |
|`listing_id`  | bigint    | not null, foreign key |
|`description` | text      | not null |
|`cleanliness` | int       | not null |
|`accuracy`    | int       | not null |
|`location`    | int       | not null |
|`value`       | int       | not null |
|`communication`| int      | not null |
|`check_in`    | int       | not null |

* user_id -> user table: id
* listing_id -> listing table: id
* check_in, communication, value, location, accuracy, cleanliness between 0-5
* belongs to :user
* belongs to :listing

## `reservations`
| column name  | data type | details       |
| ------------ | --------- | ------------- |
|`id`          | bigint    | not null, primary key |
|`user_id`     | bigint    | not null, foreign key | 
|`listing_id`  | bigint    | not null, foreign key |
|`num_guests`  | int       | not null |
|`start_date`  | date      | not null |
|`end_date`    | date      | not null |

* index on [:id, :start_date] unique true
* index on [:id, :end_date] unique true
* belongs to :user
* belongs to :listing
