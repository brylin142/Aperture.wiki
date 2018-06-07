## Functional Component Hierarchy

* Root
  * App
    * Nav bar
    * Main page
    * Footer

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

Show Photo
* Photo show container
* Comments
* Tags

![Photo Show](https://s15.postimg.cc/qo35oppej/photo_show.jpg)

Album View
* Album Index

![Albums index](https://s15.postimg.cc/exp870jnv/albums_index.jpg)