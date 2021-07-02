```
entities: {
    events: {
        1: {
            id: 1,
            host_id: 1,
            title: "Electric Zoo 2021",
            description: "New York's biggest electronic dance music festival!",
            location: "20 Randall's Island Park, New York, NY 10035",
            category: "festival",
            start_date: 09/03/2021,
            end_date: 09/05/2021,
            start_time: 5:00 PM,
            end_time: 11:30 PM
        },
        2: {
            id: 2,
            host_id: 2,
            title: "Coachella 2022",
            description: "Multi-genre music festival located in Indio, California",
            location: "81-800 Avenue 51, Indio, CA 92201",
            category: "festival",
            start_date:  04/15/2022,
            end_date: 04/17/2022,
            start_time: 5:00 PM,
            end_time: 11:30 PM
            }
        },
    users: {
        1: {
            id: 1,
            email: "info@madeevent.com",
            fname: "Made",
            lname: "Event"
        }, 
        2: {
            id: 2,
            email: "phillipanschutz@goldenvoice.com",
            fname: "Phillip",
            lname: "Anschutz"
        }
    }
    registrations: {
        1: {
            id: 1,
            user_id: 2,
            event_id: 1,
        }, 
        2: {
            id: 2,
            user_id: 2,
            event_id: 2,
        }, 
        3: {
            id: 3,
            user_id: 2,
            event_id: 1,
        } 
    }
    bookmarks: {
        1: {
            id: 1,
            user_id: 1,
            event_id: 2,
        }, 
        2: {
            id: 2,
            user_id: 2,
            event_id: 2,
        }, 
        3: {
            id: 3,
            user_id: 2,
            event_id: 1,
        } 
    },
ui: {
    loading: true / false,
    modals: ["event sign up/sign in", "user sign up/sign in"]
    },
errors: {
    login: ["Invalid username/password combination],
    eventForm: ["Event title cannot be blank", "Event venue cannot be blank", "Event date cannot be blank"]
    },
session: {currentUserId: 1}
```