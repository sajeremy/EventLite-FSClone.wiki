## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `street_address`  | string    | not null                  |        
| `city`            | string    | not null                  |  
| `state`           | string    | not null                  |  
| `country`         | string    | not null                  |  
| `zipcode`         | int       | not null                  |  
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ zipcode  `length: { maximum: 5}`
+ `has_many events as: organized_events`
+ `has_many events as: attending_events`

## `events`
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
| `img_url`        | string    | not null                       |
| `organizer_id`   | bigint    | not null, foreign key, indexed |
| `category_id`    | bigint    | not null, foreign key, indexed |
| `ticket_id`      | bigint    | not null, foreign key          |   
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

+ `organizer_id` references `users`  
+ `category_id` references `categories`
+ ticket_id` references `tickets` 
+ index on `[:organizer_id, :ticket_id], unique: true`
+ `belongs_to organizer`
+ `belongs_to category`
+ `belongs_to ticket`

## `tickets`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `event_id`    | bigint    | not null, foreign key, indexed |
| `attendee_id` | bigint    | not null, foreign key, indexed |
| `capacity`    | integer   | not null                       |
| `price`       | float     | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `has_one organizer`
+ `has_many attendees`


## `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `event_id`   | bigint    | not null, foreign key, indexed |
| `user_id`    | bigint    | not null, foreign key          |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `has_one organizer`
+ `has_many attendees`
+ index on `[:event_id, :user_id], unique: true`


## `categories`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `category`   | string    | not null                       |
| `event_id`   | bigint    | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `has_many events`
+ index on `[:event_id, :category], unique: true`