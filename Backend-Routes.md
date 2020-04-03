# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints

## users
* GET /api/users - returns the user's information
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## messages
* GET /api/messages - returns messages
* POST /api/messages - creates messages
* PATCH /api/messages/:id - updates messages

## direct messages
* GET /api/direct_messages - returns messages
* POST /api/direct_messages - creates messages
* PATCH /api/direct_messages/:id - updates messages

## channels
* GET - /api/channels - returns channels
* POST - /api/channels - creates channels
* DELETE - /api/channels/:id - deletes channels