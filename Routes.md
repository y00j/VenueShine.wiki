# Routes

## HTML ROUTES
GET / StaticPagesController#root 

## API Endpoints

### Users
`GET /api/users`
* return all the users

`GET /api/users/:id`
* returns specific user by id

`POST /api/users`
* sign up new user

### Session
`POST /api/session`
* logs in user

`DELETE /api/session` 
* logs out `current_user`

### Events
`GET /api/events` 
* returns list of events filtered by selector

`GET /api/events/:id`
* returns event by id

`POST /api/events 
* creates a new event 

`PATCH /api/events/:id
* edits an event

`DELETE /api/events/:id
* remove event by id

### Tickets
`GET /api/tickets`
* returns tickets filtered by selector

`POST /api/tickets`
* creates a new ticket

`PATCH /api/tickets/:id`
* edit a ticket by id

`DELETE /api/tickets/:id`
* removes a ticket by id

### Ticket Order
`GET /api/orders`
* returns orders filtered by selector

`POST /api/orders` 
* create a ticket order

`PATCH /api/orders/:id`
* edit a ticket order 

`DELETE /api/orders/:d`
* cancels a ticket order

### Categories
`GET /api/categories/:name`
* returns list of categories

## Frontend Routes
* `/` - landing page with event index, categories index, and search bar
* `/login` 
* `/signup`
* `/dashboard` - shows the `current_user`'s dashboard tabs for their bookmarked events, registered events, and past events
* `/events/new` - form to create new event
* `/events/:eventId` - displays event by :eventId
* `/events/:eventId/edit` - form to edit an event created by `current_user`
* `/search/=querystring` - shows search results