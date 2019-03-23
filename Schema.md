# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `image_url`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `events`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, indexed              |
| `description`        | text      | not null                       |
| `address`            | string    | not null                       |
| `image_url`          | string    | not null                       |
| `start_date`         | datetime  | not null                       |
| `end_date`           | datetime  | not null                       |
| `location_id`        | integer   | not null, indexed, foreign key |
| `category_id`        | integer   | not null, indexed, foreign key |
| `organizer_id`       | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
   
+ `organizer_id` references `users`
+ `category_id` references `categories`
+ `location_id` references `locations`
+ index on `organizer_id`
+ index on `title`
+ index on `location_id`
+ index on `category_id`
  
## `locations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `city`            | string    | not null                       |
| `state`           | string    | not null                       |
| `country`         | string    | not null                       |
| `zip_code`        | integer   | not null                       |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `categories`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name, unique: true`

## `tickets`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `price`              | float     | not null                       |
| `type`               | string    | not null                       |
| `event_id`           | integer   | not null, indexed, foreign key |
| `registrant_id`      | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

`type` example: free, paid, donation
+ `event_id` references `events`
+ `registrant_id` references `users`
+ index on `event_id`
+ index on `registrant_id`

## Joins Table

## `user_events`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `registrant_id`      | integer   | not null, indexed, foreign key |
| `event_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `event_id` references `events`
+ `registrant_id` references `users`
+ index on `event_id`
+ index on `registrant_id`

## `bookmarks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `event_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `event_id` references `events`
+ `user_id` references `users`
+ index on `event_id`
+ index on `user_id`

## `category_events`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `category_id`        | integer   | not null, foreign key |
| `event_id`           | integer   | not null, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `event_id` references `events`
+ `category_id` references `categories`
+ index on `[category_id, event_id], unique: true`

## `follows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `follower_id`        | integer   | not null, foreign key          |
| `following_id`            | integer   | not null, foreign key          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `following_id` references `users`
+ `follower_id` references `users`
+ index on `[user_id, follower_id], unique: true`



