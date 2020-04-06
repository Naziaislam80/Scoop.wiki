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

## channels
* GET - /api/channels/messages - returns messages in a channel
* POST - /api/channels/messages - creates messages in a channel
* POST - /api/channels/new - creates new channel
* GET - /api/channels/index - shows all channels the user is a part of
* DELETE - /api/channels/:id - deletes channels