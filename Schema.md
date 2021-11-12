# Postgres Database Schema

## `Users`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `first_name` | string  | not null  |
| `first_last` | string  | not null  |
| `email` | string  | not null, indexed, unique |
| `password_digest`  | string  | not null  |
| `session_token`  | string   | not null, indexed, unique  |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* index on `email`, unique: true
* index on `session_token`, unique: true


## `Reviews`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `author_id` | integer  | not null, indexed, foreign key  |
| `trail_id` | integer  | not null, indexed, foreign key  |
| `title` | string  | not null |
| `star_rating` | integer | not null |
| `body` | text  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* `author_id` references `users`
* index on `author_id`
* `trail_id` references `trails`
* index on `trail_id`
* `star_rating` is a rating of a trail from 1 to 5 stars


## `Trails`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `trail_name` | string  | not null  |
| `park_id` | integer  | not null, indexed, foreign key  |
| `difficulty` | string  | not null |
| `length` | integer  | not null  |
| `elevation_gain` | integer  | not null |
| `route_type` | string  | not null  |
| `elevation_gain` | integer  | not null |
| `description` | text  | not null |
| `longitude` | float  | not null |
| `latitude` | float  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* `park_id` references `parks`
* index on `park_id`


## `Parks`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `park_name` | string  | not null |
| `city` | string  | not null |
| `state` | string  | not null |
| `acreage` | integer  | not null |
| `park_information` | text  | not null |
| `longitude` | float  | not null |
| `latitude` | float  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |


## `Activities`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `park_name` | string  | not null  |
| `state` | string  | not null  |
| `acreage` | integer  | not null |
| `park_information` | text  | not null |
| `trail_id` | integer  | not null, indexed, foreign key |
| `longitude` | float  | not null |
| `latitude` | float  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |


