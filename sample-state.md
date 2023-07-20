```javascript...

entities {
    members: {
        1: {
            id: 1,
            name: 'foo',
            email: hi@hi.com,
            session_token: session_token,
        }
    },
    trails: {
        1: { 
            trail_id: 1,
            trail_name: 'Ragged Mountain',
            length: 4.5,
            elevation_gain: 1322,
            location: 'New Britain',
            route_type: 'loop',
            description: 'Great trail for a view',
            difficulty: 'medium' 
        }
        2: {
            trail_id: 2,
            trail_name: 'Sleeping Giant',
            length: 6.5,
            elevation_gain: 1751,
            location: 'Hamden',
            route_type: 'double-loop',
            description: 'Lots of side trails of varying difficulty',
            difficulty: 'easy-hard' 
        }
    },
    trail_favorites: {
        1: {
            member_id: 1, 
            trail_id: 2, 
            favorited: true
        }
        2: {
            member_id: 1, 
            trail_id: 1, 
            favorited: true
        }
    }
    Reviews: {
        1: {
            body: 'The views are really scenic'
            trail_id: 1,
            author_id: 2
        }
    },
    ui: {
         loading: true/false,
         modal: true/false
    },
    errors: {
            login: ["Incorrect username/password combination"],
            ReviewForm: ["Body cannot be blank"],
    },
    session: { currentUserId: 25 }
}