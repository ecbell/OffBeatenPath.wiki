# Postgres Database Schema

## `Users`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `first_name` | string  | not null  |
| `first_last` | string  | not null  |
| `email` | string  | not null, indexed, unique |
| `city` | string  |  |
| `state` | string  |  |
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
| `activity_date` | date | not null |
| `title` | string  | not null |
| `body` | text  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* `activity type` is a selection of backpacking, bike touring, bird watching, camping, cross-country skiing, fishing, hiking, horseback riding, mountain biking, rock climbing, scenic driving, skiing, via ferrata, walking

* `author_id` references `users`
* index on `author_id`
* `trail_id` references `trails`
* index on `trail_id`
* `star_rating` is a rating of a trail from 1 to 5 stars

## `Trail Conditions Tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `review_id` | integer  | not null, indexed, foreign key |
| `tags` | string  | |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `trail_id` references `trails`
* index on `trail_id`
* `review_id` references `reviews`
* index on `review_id`
* [`trail_id`, `review_id`, `tags`], unique: true
* `tags` are meant to be selected by user as part of review process. Selections are: Great!, Blowndown, Bridge out, Bugs, Closed, Fee, Flooded, Icy, Muddy, No shade, Off trail, Over grown, Private property, Rocky, Scramble Snow, Washed out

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
| `description` | text  | not null |
| `tips` | text  | |
| `longitude` | float  | not null |
| `latitude` | float  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* `park_id` references `parks`
* index on `park_id`
* index on `trail_name` so users can search by trail name
* `elevation_gain` is measured in feet
* `length` is measured in miles
* `difficulty` is either "easy", "medium", "hard"

* `route_type` is either ([see here](https://support.alltrails.com/hc/en-us/articles/360019246371-What-are-the-trail-route-types-)): Loop, Out-and-Back, Point-to-Point

## `Parks`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `park_name` | string  | not null, indexed |
| `city` | string  | not null |
| `state/region` | string  | not null |
| `country` | string  | not null |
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


## `User Trail Preferences`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer  | not null, indexed, foreign key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `completion` | boolean  | not null |
| `favorited` | boolean   | not null |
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
| `caption` | string  |  |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `user_id` references `users`
* index on `user_id`
* `trail_id` references `trails`
* index on `trail_id`
* users will be able to upload multiple photos of a trail.
* this is not coupled with a review


## Bonus: Add more tags on trails such as the following: 

## `Trail Filter Tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `tag` | integer  | not null, indexed |
| `topic` | integer  | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `trail_id` refers to `trails`
* `trail_id` is indexed
* `tag` is indexed in order to filter searches
* [`tag`, `trail_id`, 'topic'], unique: true
* `topic` is one of the following: attractions, suitability, activity type
* `tags` fall under one of the three topics and can be the following: 
* attractions: beach, cave, city walk, event, forest, historic site, hot springs, lake, pub walk, rails trails, river views waterfalls
* suitability: dog friendly, paved, kid friendly, partially paved, wheelchair friendly, stroller friendly
* activity type: backpacking, bike touring, bird watching, camping, cross-country skiing, fishing, hiking, horseback riding, mountain biking
