```javascript...

entities {
    users: {
        1: {
            id: 1,
            username: 'foo',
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
    trail_likes: {
        1: {
            user_id: 1, 
            trail_id: 2, 
            liked: true
        }
        2: {
            user_id: 1, 
            trail_id: 1, 
            liked: true
        }
    }
    Reviews: {
        1: {
            comments: {
                1: {
                    body: 'I agree, the view here is great',
                    trail_id: 1,
                    author_id: 2,
                    review_id: 1
                }
            },
            body: 'The views are really scenic'
            trail_id: 1,
            author_id: 2
        }
    }
}