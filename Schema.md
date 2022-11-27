## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many events as: organized_events`
+ `has_many events as: attending_events`

## `Events`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | bigint    | not null, primary key          |
| `title`          | string    | not null, indexed              |
| `body`           | string    | not null                       | 
| `address`        | string    | not null, indexed              |
| `lat_location`   | float     | not null                       | 
| `lng_location`   | float     | not null                       |
| `start_datetime` | datetime  | not null                       |
| `end_datetime`   | datetime  | not null                       |
| `organizer_id`   | bigint    | not null, foreign key, indexed |
| `category_id`    | bigint    | not null, foreign key, indexed |
| `ticket_id`      | bigint    | not null, foreign key          |   
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

+ `organizer_id` references `users`  
+ `chirp_id` references `chirps`
+ index on `[:organizer_id, :id], unique: true`
+ `belongs_to organizer`
+ `belongs_to ticket`

## `Tickets`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `event_id`    | bigint    | not null, foreign key, indexed |
| `attendee_id` | bigint    | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `Likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `event_id`   | bigint    | not null, foreign key, indexed |
| `user_id`    | bigint    | not null, foreign key          |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `Categories`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `category`   | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
