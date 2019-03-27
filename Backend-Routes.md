# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of registered events, bookmarked events,  
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit user information 
+ `DELETE /api/users/:id` - delete user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `events`
+ `GET /api/events` - returns events 
+ `GET /api/events/:id` - returns event information
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edit event
+ `DELETE /api/events/:id` - remove event


### `tickets`
+ `POST /api/events/:id/tickets/` - add ticket to event
+ `DELETE /api/events/:id/tickets/:id` - delete ticket from event
+ `PATCH /api/events/:id/tickets/:id` - edit the ticket 

### `locations`
+ `POST /api/locations` - add location
+ `PATCH /api/locations/:id` - edit location
+ `DELETE /api/locations/:id` - remove location

### `bookmarks`
+ `POST /api/bookmarks` - User bookmarks event
+ `DELETE /api/bookmarks/:id` - remove bookmark

### `category_events`
+ `POST /api/category_events` - add category to event
+ `DELETE /api/category_events/:id` - remove category from event