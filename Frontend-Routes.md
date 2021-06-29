# Frontend Routes
Components will be organized as follows:
* Root
    * App
        * Navbar
            * Categories, Location
        * Main Component 
            * Events Index
        * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* / - home page
    * EventIndex
* /signup - signup page
    * SignUpForm
* /signin - signin page
    * SignInForm
* /categories - page displaying various event categories
    * EventsSortedByCategory
* /users/:userId - page displaying currently logged in user's profile along with their registered events, bookmarked events, and hosted events
    * UserProfilePage
    * RegisteredEvents
    * BookmarkedEvents
    * HostedEvents
* /events/create
    * EventForm
* /events/:eventId
    * EventShowPage
* /events/:eventId/edit
    * EventForm