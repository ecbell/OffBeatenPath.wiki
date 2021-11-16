# Backend Routes

## HTML
GET / StaticPagesController#root

## API Endpoints

### `users`
* GET /api/users - with login, returns user profile page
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
* GET /api/trails/:id - returns trails - 

### `parks`
* GET /api/parks/:id - returns relevant park (filtered by data/params) - this will also be a "GET" request for trails associated to that park.


### Search 
