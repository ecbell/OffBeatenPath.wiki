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
| `trail_name` | string  | not null, indexed  |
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
*`route_type` is either ([see here](https://support.alltrails.com/hc/en-us/articles/360019246371-What-are-the-trail-route-types-)): Loop, Out-and-Back, Point-to-Point
* index on `trail_name` so users can search by trail name

## `Parks`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `park_name` | string  | not null, indexed |
| `city` | string  | not null |
| `state` | string  | not null |
| `acreage` | integer  | not null |
| `park_information` | text  | not null |
| `longitude` | float  | not null |
| `latitude` | float  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* index on `park_name` so users can search by park name


## `Trail Preferences`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer  | not null, indexed, foreign key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `completion` | boolean  | not null |
| `favorited` | boolean  | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `user_id` references `users`
* index on `user_id`
* `trail_id` references `trails`
* index on `trail_id`
* restrict uniqueness of [`user_id`, `trail_id`]

## `Trail Photos`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer  | not null, indexed, foreign key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `photo` | string  | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `user_id` references `users`
* index on `user_id`
* `trail_id` references `trails`
* index on `trail_id`
* users will be able to upload multiple photos of a trail.

