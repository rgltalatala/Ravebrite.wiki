# HTML
* GET / - StaticPagesController#root

# API Endpoints

## Users

* GET /api/users/:id - user profile page
* POST /api/users - sign up

## Session

* POST /api/session - sign in
* DELETE /api/session - sign out

## Events

* GET /api/events - returns index of all events
* GET /api/events/:id - returns a specific event  
* POST /api/events - creates a new event
* PATCH /api/events/:id - updates a specified event
* DELETE /api/events/:id - deletes a specified event

## Registrations

* GET /api/registration/:user_id shows all registered events for current user
* POST /api/registration/:event_id add registration 
* DELETE /api/registration/:event_id delete registration 

## Bookmarks

* GET /api/users/:id/bookmarks - show current user's bookmarked events
* POST /api/events/:event_id/bookmarks - bookmark an event
* DELETE /api/events/:event_id/bookmarks - remove a bookmarked event

## Categories

* GET /api/category - view page of event categories
* GET /api/category/:category - view events of specified category