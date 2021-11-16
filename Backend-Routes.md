# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* GET /api/users/:id - returns user profile page
* POST /api/users - sign up
* PATCH /api/users/:id - edit user information
* GET /api/users/:id/reviews - show user reviews on the profile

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

### `parks`
* GET /api/parks/:id - returns relevant park - this will also be a "GET" request for trails associated to that park.


### Search 
* GET api/search/:query - to search across trails and parks tables
