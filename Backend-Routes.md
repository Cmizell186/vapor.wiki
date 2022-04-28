# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews

* A logged in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

  * `GET /api/reviews/:id`
  * `DELETE /api/reviews/:id`
  * `POST /api/reviews`
  * `PUT /api/reviews/:id`

## Games

* A logged in user can create, edit, delete a game.
  
  * `POST /api/games/`
  * `PUT /api/games/:id/`
  * `DELETE /api/games/:id/`

## Cart

* A logged in user can edit or delete to their cart.
  
  * `POST /api/carts/`
  * `PUT /api/carts/:id/`
  * `DELETE /api/carts/:id/`

## library

* A logged in user will have a library with their bought games. We can get, add, or delete from library. (we need to find the entries that match the user id when finding their owned games)
  
  * `POST /api/library/`
  * `GET /api/libary/:userid`
  * `DELETE /api/library/:userid/`

## tags

* In order to find games based on tags/genre we want to be able to get from tags.
  
  * `POST /api/tags/` --- maybe
  * `GET /api/tags/id`


