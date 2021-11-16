# Postgres Database Schema

## `users`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `first_name` | string  | not null  |
| `last_name` | string  | not null  |
| `email` | string  | not null, indexed, unique |
| `city` | string  |  |
| `state` | string  |  |
| `password_digest`  | string  | not null  |
| `session_token`  | string   | not null, indexed, unique  |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* index on `email`, unique: true
* index on `session_token`, unique: true

## `trails`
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

## `parks`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `park_name` | string  | not null, indexed |
| `city` | string  | not null |
| `state_region` | string  | not null |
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

## `reviews`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `author_id` | integer  | not null, indexed, foreign key  |
| `trail_id` | integer  | not null, indexed, foreign key  |
| `star_rating` | integer | not null |
| `activity_type` | string | not null |
| `activity_date` | date | not null |
| `body` | text  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* `author_id` references `users`
* index on `author_id`
* `trail_id` references `trails`
* index on `trail_id`
* `star_rating` is a rating of a trail from 1 to 5 stars
* `activity type` is a selection of backpacking, bike touring, bird watching, camping, cross-country skiing, fishing, hiking, horseback riding, mountain biking, rock climbing, scenic driving, skiing, via ferrata, walking

## `trail_review_tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `review_id` | integer  | not null, indexed, foreign key |
| `tag` | string  | |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `review_id` references `reviews`
* index on `review_id`
* [`review_id`, `tag`], unique: true
* `tags` are meant to be selected by user as part of review process. Selections are: Great!, Blowndown, Bridge out, Bugs, Closed, Fee, Flooded, Icy, Muddy, No shade, Off trail, Over grown, Private property, Rocky, Scramble Snow, Washed out

## Bonus: 

## `trail_photos`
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

## `user_trail_preferences`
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

## `search_tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `topic` | string  | not null, indexed |
| `tag` | string  | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `tag` is indexed for filtering searches
* `topic` is one of the following: attractions, suitability, activity type, trail conditions

* `tags` fall under one of the three topics and can be the following: 
* attractions: beach, cave, city walk, event, forest, historic site, hot springs, lake, pub walk, rails trails, river views waterfalls
* suitability: dog friendly, paved, kid friendly, partially paved, wheelchair friendly, stroller friendly
* activity type: backpacking, bike touring, bird watching, camping, cross-country skiing, fishing, hiking, horseback riding, mountain biking

## `trail_search_tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `trail_id` | integer  | not null, indexed, foreign key |
| `tag_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `trail_id` refers to `trails`
* `trail_id` is indexed
* `tag_id` refers to `tags`
* `tag_id` is indexed
* [`tag_id`, `trail_id`], unique: true