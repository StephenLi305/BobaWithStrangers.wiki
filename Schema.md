

## `Boba with Strangers Schema`

## `User`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`            | string    | not null,
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

* `Host has_one Event`
* `Guest has_many GuestJoinTable`
* `Guest has_many Events through GuestJoinTable`


* index on `email, unique: true`
* index on `session_token, unique: true`


## `Event`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer | not null, primary key
`host_ id`        | integer | not null, foreign key
`shop_id`         | integer | not null, foreign key
`guests_table_id`  | integer | not null, foreign key
`date`            | date    | not null
`time`            | time    | not null

* `Event has_one GuestsJoinTable`
* `Event has_many Guests through GuestJoinTable`

* `host_id belongs to Host`
* `shop_id belongs to Shop`
* `guests_table_id belongs to GuestJoinTable`


## `GuestJoinTable`
column name     | data type | details
----------------|-----------|-----------------------
`id`             | integer | not null, primary key
`guest_id`       | integer | not null, foreign key
`event_id`       | integer | not null, foreign key

* `GuestJoinTable has_one Event`

* `guests_id belongs to User`
* `event_id belongs to Event`


## `Shop`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`boba_shop_name`  | string    | not null
`city`            | string    | not null

* `Shop has_many Events`

***
Bonus
* features Am I a robot?
