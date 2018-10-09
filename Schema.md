

## `Boba with Strangers Schema`

## `User`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`            | string    | not null,
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

* `Host has one Event`
* `Guest has many Events`


* index on `email, unique: true`
* index on `session_token, unique: true`


## `Event`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer | not null, primary key
`host_ id`        | integer | not null,
`shop_id`         | integer | not null,
`guest_id`        | integer | not null
`date`            | date    | not null
`time`            | time    | not null

* `Event has many Guests`


* `host_id belongs to User`
* `shop_id belongs to Shop`


## `GuestJoinTable`
column name     | data type | details
----------------|-----------|-----------------------
`id`             | integer | not null, primary key
`guest_id`       | integer | not null,
`event_id`       | integer | not null,

* `guests_id belongs to User`
* `event_id belongs to Event`


## `Shop`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`boba_shop_name`  | string    | not null
`city`            | string    | not null

* `Shop has many Events`

***
Bonus
* features Am I a robot?
