

## `Boba with Strangers Schema`

## `User`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`            | string    | not null,
`email`           | string    | not null, indexed, unique
`host?`           | boolean   | default false
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

* host will be the one creating event

## `Event`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer | not null, primary key
`host_ id`        | integer | not null, indexed
`shop_id`         | integer | not null, indexed
`seats`           | array   | default []
`date`            | date    |
`time`            | time    |

* host_id refers to User id
* shop_id refers to Shop id
* seats will hold users
  * each event can have different amount of seats

## `Shop`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`boba_shop_name`  | string    | not null
`city`            | string    | not null
`state`           | string    | not null

---



<!--
* ratings can be a feature
features Am I a robot?


City
id
name
state
event_ids (history of events?)

User
name
email
password_digest
session_token
phone_number
id
host?
bonus: history of events
bonus: suggestion for future events

Dashboard of Events!

Event
location (city id)
boba_shop (id)
host (user_id)
seats (array of users)
date
time -->