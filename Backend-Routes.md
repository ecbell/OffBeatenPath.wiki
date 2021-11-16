# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user profile page
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user information
* `GET /api/users/:id/reviews` - show index of user reviews on own profile

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `reviews`
* `GET /api/reviews/:id` - returns review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review


### `trails`
* `GET /api/trails` - returns index of trails
* `GET /api/trails/:id` - returns trail - this will also be a "GET" request for reviews associated to that trail
* `GET /api/reviews/trails/:id/reviews` - get index of all reviews for specific trail

### `parks`
* `GET /api/parks/:id` - returns relevant park - this will also be a "GET" request for trails associated to that park.


### Search 
* `GET api/search/:query` - to search across trails and parks tables
