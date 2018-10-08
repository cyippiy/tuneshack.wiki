# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
*  `GET /api/users` - returns all users (artists)
*  `POST /api/users` - sign up
*  `GET /api/users/:id` - returns the user (artist) information, including description, album
*  `PATCH /api/users/:id` - edit user (artist) info
### `session`
*  `POST /api/session` - log in
*  `DELETE /api/session` - log out
### `albums`
*  `GET /api/albums` returns relevant albums
*  `GET /api/albums/:id` returns album
*  `POST /api/album` - creates an album
*  `PATCH /api/album/:id` - edits an album
 