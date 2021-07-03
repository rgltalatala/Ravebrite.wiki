# Frontend Routes
Components will be organized as follows:
* Root
    * App
        * Navbar
            * Categories
                * Festivals
                * Shows and Concerts
                * By Genre
            * Location
        * Main Component 
            * Events Index
                * EventsIndexItem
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
* /users/:userId - page displaying logged in user's profile along with their registered, bookmarked, and hosted events
    * UserProfilePage
    * RegisteredEvents
    * BookmarkedEvents
    * HostedEvents
* /events/create - page to create event
    * EventForm
* /events/:eventId - Page displaying event and its details
    * EventShowPage
* /events/:eventId/edit - redirects user to Event Form with prefilled event data
    * EventForm