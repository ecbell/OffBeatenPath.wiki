# Postgres Database Schema

## `Users`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `first_name` | string  | not null  |
| `first_last` | string  | not null  |
| `email` | string  | not null, indexed, unique |
| `city` | string  |  |
| `state` | string  | |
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
| `star_rating` | integer | not null |
| `activity_type` | string | not null |
| `title` | string  | not null |
| `body` | text  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* `activity type` is a selection of backpacking, bike touring, bird watching, camping, cross-country skiing, fishing, hiking, horseback riding, mountain biking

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
| `park_type` | string  | not null |
| `acreage` | integer  | not null |
| `park_description` | text  | not null |
| `contact` | string |  |
| `park_hours` | text |  |
| `longitude` | float  | not null |
| `latitude` | float  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* index on `park_name` so users can search by park name
* `park type` is state or national park


## `Trail Preferences`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer  | not null, indexed, foreign key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `completion` | boolean  | not null |
| `favorited` | boolean  | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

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
| `description` | string  | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `user_id` references `users`
* index on `user_id`
* `trail_id` references `trails`
* index on `trail_id`
* users will be able to upload multiple photos of a trail.

## Bonus: (want to add functionality for users to add more tags)

## `Trail Tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `tags` | string  | |
| `description` | string  | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `trail_id` references `trails`
* index on `trail_id`
* `tags` are - attractions: beach, cave, city walk, event, forest, historic site, hot springs, lake, pub walk, rails trails, river views waterfalls - suitability: dog friendly, paved, kid friendly, partially paved, wheelchair friendly, stroller friendly - activity type: backpacking, bike touring, bird watching, camping, cross-country skiing, fishing, hiking, horseback riding, mountain biking
