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

## direct messages
* GET /api/direct_messages/messages - returns messages
* POST /api/direct_messages/messages - creates messages
* PATCH /api/direct_messages/:id/messages - updates messages

## channels
* GET - /api/channels - returns channels
* POST - /api/channels - creates channels
* DELETE - /api/channels/:id - deletes channels