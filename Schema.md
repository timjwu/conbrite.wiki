# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null,                 |
| `email`           | string    | not null, indexed, unique |
| `phone_number`    | string    | not null                  | 
| `company_id`      | integer   |                           | 
| `job_title`       | string    |                           |       
| `website`         | string    |                           |
| `address`         | string    | not null                  |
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
| `title`               | string    | not null, indexed              |
| `address`              | string   | not null          |
| `location_id`        | integer  | not null ,indexed, foreign key                 |
| `category_id`        | integer   | not null, indexed, foreign key |
| `organizer_id`       | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `organizer_id` references `users`
+ 'category_id' references 'categories'
+ 'location_id' references 'locations'
+ index on `organizer_id`
+ index on `title`
+ index on `location_id`
+ index on `category_id`
  
## `location`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `city`              | string   |          |
| `state`              | string   |      |
| `country`              | string   |          |
| `zip_code`        | integer   | not null         |
| `user_id`         | integer   | not null, indexed, foreign key |
| `chirp_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `chirp_id` references `chirps`
+ index on `[:chirp_id, :user_id], unique: true`
+ index on `:user_id, unique: true`

// We don't need a separate index for `chirp_id` because the first index adds it for us.