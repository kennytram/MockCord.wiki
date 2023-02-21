# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many server_ownerships`
+ `has_many servers`

## `servers`
| column name       | data type | details                       |
|:------------------|:---------:|:-----------------------------:|
| `id`              | bigint    | not null, primary key         |
| `name`            | string    | not null, indexed             |
| `owner_id`        | bigint    | not null, indexed, foreign key|         
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `owner_id` references `users`
+ `belongs_to owner`
+ `has_many members`
+ `has_many channels`

## `members`
| column name       | data type | details                       |
|:------------------|:---------:|:-----------------------------:|
| `id`              | bigint    | not null, primary key         |
| `user_id`         | bigint    | not null, indexed, foreign key|
| `server_id`       | bigint    | not null, indexed, foreign key|         
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `user_id` references `users`
+ `server_id` references `servers`
+ index on `server_id, unique: true`
+ index on `user_id, unique: true`
+ `belongs_to user`
+ `belongs_to server`

## `channels`
| column name       | data type | details                       |
|:------------------|:---------:|:-----------------------------:|
| `id`              | bigint    | not null, primary key         |
| `name`            | string    | not null, indexed             |
| `server_id`       | bigint    | not null, indexed, foreign key|        
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `server_id` references `servers`
+ index on `server_id, unique: true`
+ `belongs_to server`

## `messages`
| column name       | data type | details                       |
|:------------------|:---------:|:-----------------------------:|
| `id`              | bigint    | not null, primary key         |
| `text`            | text      | not null, indexed             |
| `user_id`         | bigint    | not null, indexed, foreign key|
| `messagable_id`   | bigint    | not null, indexed, foreign key|       
| `messagable_type` | string    | not null                      | 
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `user_id` references `users`
+ `messagable_id` is a polymorphic association
+ `belongs_to user`
+ `belongs_to messagable`