## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## users
* `GET /api/users/:id` - return information about user
* `POST /api/users` - sign up
* `PUT /api/users/:id` - edit user information
* `DELETE /api/users/:id` - destroy user (if current user id = id)

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## listings
* `GET /api/listings` - return relevant listings (filtered by data/params)
* `GET /api/listings/:id` - returns specific listing

## reservations
* `DELETE /api/reservations/:id` - cancel reservation
* `PUT /api/reservations/:id` - edit reservation
* `GET /api/listings/:listings_id/reservations` - return all reservations for listing
* `POST /api/listings/:listings_id/reservations` - create reservation
* `GET /api/user/:user_id/reservations` - return all reservations for user

## reviews
* `PATCH /api/reviews/:id` - edit reservation
* `DELETE /api/reviews/:id` - delete id (if current user id = review user_id)
* `POST /api/listings/:listings_id/reviews` - create review for listing
* `GET /api/listings/:listings_id/reviews` - get reviews for listing
* `GET /api/users/:users_id/reviews` - get reviews for user
