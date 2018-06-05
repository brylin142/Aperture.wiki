## HTML

* `GET / StaticPagesController#root`

## Frontend Routes

* `/login`
* `/signup`
* `/photos` - homepage
* `/photos/new` - upload a photo / create an album
* `/photos/:id` - show photo
* `/albums` - album index
* `/albums/:id` - show album


## API Endpoints

### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns user info


### `photos`
* `GET /api/photos` - photos index
* `GET /api/photos/:id` - returns photo
* `POST /api/photos` - uploads a photo
* `PATCH /api/photos/:id` - edit a photo
* `DELETE /api/photos/:id` - delete a photo


### `albums`
* `GET /api/albums` - albums index
* `GET /api/albums/:id` - returns album
* `POST /api/albums` - uploads a album
* `PATCH /api/albums/:id` - edit an album
* `DELETE /api/albums/:id` - delete an album


### `comments`
* `POST /api/comments` - comment on a photo
* `DELETE /api/comments` - delete a comment


### `tags`
* `POST /api/tags` - tag a photo
* `DELETE /api/tags` - delete a tag
