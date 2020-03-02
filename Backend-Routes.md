# HTML

* GET / StaticPagesController#root

# API Endpoints

## `users`

* `GET /api/users/:userId` - return user data and uploaded songs
* `POST /api/users` - sign up

## `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `songs`

* `GET /api/songs` - songs index (/stream)
* `POST /api/songs` - upload song
* `GET /api/songs/:songId` - read song
* `PATCH /api/songs/:songId` - update song
* `DELETE /api/songs` - delete song