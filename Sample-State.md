```JavaScript
{
    entities: {

        users: {
            1: {
                id: 1,
                username: "TheKodester",
                email: "kodikodes@kodemail.com",
                authoredCommentIds: [1, 2],
                
            },
            
            2: {
                id: 1,
                username: "JavaLava",
                email: "hotlava@moltanmail.com",
                authoredCommentIds: [3],
            }
        },

        comments: {

            1: {
                id: 1,
                body: "We're Koding now!"
                author_id: 1,
            },

            2: {
                id: 2,
                body: "To Kode or not to Kode?"
                author_id: 1,
            },

            3: {
                id: 3,
                body: "ITS HOT!"
                author_id: 2,
            }
        },

        session: {
            currentUserId: 1
        },
        ui: {
            modalOpen: true
        },
        errors: {
            login: ["Incorrect username/password combination"],
            comments: ["Comment cannot be blank"]
        }
        
    }
}