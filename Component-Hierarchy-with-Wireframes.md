## Functional Component Hierarchy

* `Root`
  * `App`
    * `Nav bar`
    * `Main page`
    * `Footer`

## Session
* `Session FormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

![Log In](https://s15.postimg.cc/9asv9ywp7/sign_in.jpg)

* `PhotoIndexContainer` + `PhotoIndex`
  * Route: `/#/dashboard`
  * State: `photos`, `users`
  * Components:
    * `PhotoIndexItem`
    * State: `photos[:id]`, `users[:id]`

![Photos Index](https://s15.postimg.cc/bfd8aug9n/photos_index.jpg)

* `PhotoContainer` + `Photo`
  * Route: `/#/photo/:photo_id`
  * State: `photos`, `comments`, `tags`
  * Components:
    * `Photo`, `Comments`, `Tags`
    * State: `photos[:id]`, `users[:id]`, `comments[:id]`, `tags[:id]`

![Photo Show](https://s15.postimg.cc/qo35oppej/photo_show.jpg)

Album View
* Album Index

* `AlbumContainer` + `Album`
  * Route: `/#/album/:album_id`
  * State: `albums`, `photos`
  * Components:
    * `Albums`, `Photos`
    * State: `albums[:id]`, `photos[:id]`

![Albums index](https://s15.postimg.cc/exp870jnv/albums_index.jpg)