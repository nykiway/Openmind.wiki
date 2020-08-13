# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` - signs up a new user

### `session`
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### `lists`
* `GET /api/lists` - returns all lists
* `POST /api/lists` - creates a new list
* `DELETE /api/lists/:id` - deletes a list
* `PATCH /api/lists/:id` - edits a list

### `meditations`
* `GET /api/meditations` - returns relevant meditations (filtered by `data`/`params`)
* `GET /api/meditations/:id` - returns a meditation

### `list_meditations`
* `POST /api/list_meditations` - adds meditation to list
* `DELETE /api/list_meditations` - removes meditation from list

### `favorites`
* `POST /api/meditations/:meditation_id/favorites` - favorites a meditation
* `DELETE /api/meditations/:meditation_id/favorites` - removes favorite from meditation

### `friendships`
* `GET /api/friendships` - returns all friendships
* `POST /api/friendships` - creates a new friendship between two users
* `DELETE /api/friendships` - removes a friendship between two users
