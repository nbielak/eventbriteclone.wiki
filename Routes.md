# BackEnd

## `HTML`

`Get / StaticPagesController#Root`

## API Endpoints

### `users`
  * `GET /api/user/id` - returns user information
*   `POST /api/users` - sign up
*   `PATCH /api/users/:id/edit` - edit user information
*   `DELETE /api/users/:id` - delete account

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `events`
*   `GET /api/events` - returns list of all events
*   `GET /api/events/:id` - shows event
*   `POST /api/events` - creates event
*   `PATCH /api/events/:id` - edit an event
*   `DELETE /api/events/:id` - delete an event

### `tickets`
*   `GET /api/users/:userId/tickets` - list of all users tickets
*   `GET /api/users/:userId/tickets/:id` - show one of users tickets
*   `DELETE /api/users/:userId/tickets/:id` - delete users tickets

### `categories`
*   `GET /api/categories` - list of categories
*   `GET /api/categories/:id` - show category

### `event_saves`
*   `GET /api/users/:userId/saves` - show list of users bookmarks
*   `DELETE /api/users/:userId/saves` - unbookmark event


# FrontEnd

* `Root`
  * `App`
    *    `Navbar`
    *    content
    *    `footer`



* `/`
  * `Splash`
* `/login`
  * `sessionForm`
* `/signup`
 *  `sessionForm`

* `/feed`
  * `event_index`
    * `event_index_item`

* `/users/:userId1
   * `UserShowPage`

* `/users/:userId/tickets`
  * `TicketsIndex`
     * `TicketIndexItem`
* `/users/:userId/tickets/:ticketId`
  * `TicketShow`

* `/users/:userId/saves`
  * `SavesIndex`
  
* `/user/:userId/edit`
  * `EditUserForm`


* `/event/new`
  * `eventform`
    * `EventCreateContainer`

* `/event/:eventId`
 *  `eventShow`

* `event/:eventId/edit`
  * `eventForm`
    * `EventEditContainer`