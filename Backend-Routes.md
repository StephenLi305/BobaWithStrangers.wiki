`users`
* `POST /signup` -sign up new user
* `GET /profile` -return user data (events join/ waitlist)

***

`session`

* `POST /signin` -sign in user
* `DELETE /` -logout user and redirect to `/` page

***

`event`
* `POST /bobatimes` - create new 'boba with stranger' event
* `GET /bobatimes/:id` -return 'boba with stranger' event data
* `PATCH /bobatimes/:id` -update 'boba with stranger' event data
* `DELETE /bobatimes/:id` -cancel 'boba with stranger' event