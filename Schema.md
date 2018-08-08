# EventBrite Schema

## `Users`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`             |integer   | not null, unique, primary
|`username`       |string    | not null, unique, idx
|`email`          |string    | not null, unique, idx
|`first_name`     |string    | not null
|`last_name`      |string    | not null
|`password digest`|string    | not null
|`session token`  |string    | not null, unique, idx
|`created at`     |datetime  | not null
|`updated at`     |datetime  | not null

* `index` on `username, unique: true`
* `index` on `email, unique: true`
* `index` on `session_token, unique: true`

## `Events`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`            |integer   | not null, unique, primary
|`title`         |string    | not null, idx
|`description    |string    | not null
|`location`      |string    | not null
|`start_date`    |datetime  | not null
|`end_date`      |datetime  | not null
|`start_time`    |datetime  | not null
|`end_time`      |datetime  | not null
|`user_id`       |integer   | not null, idx, foreign key
|`created at`    |datetime  | not null
|`updated at`    |datetime  | not null

* `user_id` references `users`
* `index` on `user_id`

## `Tickets`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`            |integer   | not null, unique, primary
|`event_id`      |integer   | not null, idx, foreign key
|`price`         |integer   | not null
|`quantity`      |integer   | not null
|`created at`    |datetime  | not null
|`updated at`    |datetime  | not null

* `index` on `event_id
* `event_id` references `events`


## `users_tickets`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`            |integer   | not null, unique, primary
|`ticket_id`     |integer   | not null, idx, foreign key
|`user_id`       |integer   | not null, idx, foreign key
|`created at`    |datetime  | not null
|`updated at`    |datetime  | not null

* `index` on `user_id`
* `user_id` references `users`
* `index` on `ticket_id`
* `ticket_id` references `tickets`

## `Categories`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`            |integer   | not null, unique, primary
|`name`          |string    | not null, idx
|`description`   |string    | not null, idx, foreign key
|`created at`    |datetime  | not null
|`updated at`    |datetime  | not null

* `index` on `name, unique: true`

## `Event_Categories`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`            |integer   | not null, unique, primary
|`event_id`      |integer   | not null, idx, unique, foreign key
|`category_id`   |integer   | not null, idx, unique, foreign key
|`created at`    |datetime  | not null
|`updated at`    |datetime  | not null

* `event_id` references `Events`
* `category_id` references `Categories`
* `index` on `event_id`
* `index` on `category_id`
* `index` on `[event_id, category_id], unique: true`

## `Event_Saves`
|Col Name    |Data Type |Details
|----------------|:--------:|:-------------------------:|
|`id`            |integer   | not null, unique, primary
|`event_id`      |integer   | not null, idx, unique, foreign key
|`user_id`       |integer   | not null, idx, unique, foreign key
|`created at`    |datetime  | not null
|`updated at`    |datetime  | not null

* `event_id` references `events`
* `user_id` references `users`
* `index` on `event_id`
* `index` on `user_id`
* `index` on `[event_id, user_id], unique: true`

