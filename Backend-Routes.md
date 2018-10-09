# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
*  `GET /api/users` - returns all users (artists)
*  `POST /api/users` - create new user
*  `GET /api/users/:id` - returns the user (artist) information, including description, album
*  `PATCH /api/users/:id` - edit user (artist) info
*  `GET /api/users/:id/albums` returns index of user's albums
*  `POST /api/users/:id/albums` - creates an new album
### `session`
*  `POST /api/session` - log in
*  `DELETE /api/session` - log out
### `albums`
*  `GET /api/albums/:id` returns index of album
*  `PATCH /api/albums/:id` - edits an album
*  `DELETE /api/albums/:id` - removes an album
 