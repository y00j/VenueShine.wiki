# Routes

## HTML ROUTES
GET / StaticPagesController#root 

## API ENDPOINTS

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
* returns list of tickets filtered by selector

`GET /api/tickets/:id`
* returns ticket by id
