# `users`

* `POST /signup` - sign up new user

***

# `session`

* `POST /signin` -sign in user
* `DELETE /` - logout user and redirect to `/` page

***
# `boba time event (Host)`

* `POST /bobatimes` - create new boba event
* `GET /bobatimes` - return all boba times
* `PATCH /bobatimes/:id` - update boba event data
* `DELETE /bobatimes/:id` - cancel boba event
***

# `join_event (Guest)`

* `POST /bobatimes/:id` - join a boba event
* `GET /bobatimes/:id` - return boba event data
* `PATCH /bobatimes/:id` - remove guest from a boba event / updating guest list
***
