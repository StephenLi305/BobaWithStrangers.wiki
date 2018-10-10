# `users`

* `POST /signup` - sign up new user
* `GET /profile` - return user data (events join/ waitlist)

***

# `session`

* `POST /signin` -sign in user
* `DELETE /` - logout user and redirect to `/` page

***
# `create_event`

* `POST /bobatimes` - create new boba event
* `PATCH /bobatimes/:id` - update boba event data
* `DELETE /bobatimes/:id` - cancel boba event
***

# `join_event`

* `POST /bobatimes/:id` - join a boba event
* `GET /bobatimes/:id` - return boba event data
* `DELETE /bobatimes/:id` -cancel a boba event
***
