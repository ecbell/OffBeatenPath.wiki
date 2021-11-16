# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* GET /api/users/:id - returns user profile page
* POST /api/users - sign up

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `reviews`
* GET /api/reviews/:id - returns review
* POST /api/reviews - creates a review
* PATCH /api/reviews/:id - edit a review
* DELETE /api/reviews/:id - remove a review


### `trails`
* GET /api/trails/:id - returns trails - this will also be a "GET" request for reviews associated to that trail.
* GET /api/trails/search

### `parks`
* GET /api/parks/:id - returns relevant park - this will also be a "GET" request for trails associated to that park.


### Search 
* GET api/search/:query - to search across tables
