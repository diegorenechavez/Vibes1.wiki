
# HTML
`GET / StaticPagesController#root`
# API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed boards and for the User Search feature
* `POST /api/users - sign up`
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `boards`
* `GET /api/boards` - returns relevant boards (filtered by data/params)
* `GET /api/boards/:id` - returns a board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board
### `pins`
* `GET` /api/pins/:board_id/ - show a pin
* `DELETE` /api/pins/:board_id/- delete a pin
### `pin_boards`
* `POST` /api/boards/:board_id/pins 
* `DELETE` /api/pins/:id


 Pages 6
Find a Page…
