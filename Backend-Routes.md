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

* GET /api/users/:user_id/registrations shows all registered events for current user  
* POST /api/events/:event_id/registrations add registration  
* DELETE /api/registration/:id delete registration  

## Bookmarks

* GET /api/users/:id/bookmarks - show current user's bookmarked events  
* POST /api/events/:event_id/bookmarks - bookmark an event  
* DELETE /api/bookmarks/:id - remove a bookmarked event  