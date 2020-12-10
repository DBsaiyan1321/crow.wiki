I have to do some research on how to make the best normalized state possible. There are some things I can improve on, so I am going to read the docs and some articles. 

```
{ 
    entities: {
        users: { 
            13: { 
                id: 13, 
                username: "red_latias",
                createdpostIds: [1, 3],
                friendIds: [21]
            }, 
            21: { 
                id: 21,
                username: "blue_latios",
                createdpostIds: [2],
                friendIds: [13]
            }
        }, 
        posts: { 
            1: {
                id: 1,
                title: "Pokemon Trainer Red",
                summary: "What a cool guy!",
                feeling: 3,
                start_page: 1, 
                end_page: 17,
                userId: 13,
            },
            2: {
                id: 2,
                title: "Elite 4 Champion Gary"
                summary: "Gary is the rival and became the champion of the Elite 4.",
                feeling: 4,
                start_page: 31, 
                end_page: 54,
                userId: 21,
            },
            3: {
                id: 3,
                title: "I'm a plane!"
                summary: "Latias looks like a plane and flies.",
                feeling: 5,
                start_page: 104, 
                end_page: 111,
                userId: 13,
            }
        }, 
        likes: { 
            10: {
                userId: 13,
                imaginationId: 1,
            },
            11: {
                userId: 21,
                imaginationId: 1,
            },
            12: {
                userId: 21,
                imaginationId: 3,
            },
        }, 
        comments: { 
            10: {
                id: 10, 
                body: "Beautiful!", 
                userId: 13,
                imaginationId: 1
            },
            11: {
                id: 11, 
                body: "I love it :D",
                userId: 21,
                imaginationId: 1
            },
            12: {
                id: 12, 
                body: "Lookin' good :)",
                userId: 21,
                imaginationId: 3
            },
        }, 
        topics: {
            6: {
                id: 6, 
                name: "Digital Art", 
                imaginationIds: [3]
            },
            7: { 
                id: 7, 
                name: "Anime and Manga", 
                imaginationIds: [1,2] 
            } 
        }, 
        followers: { 
            3: {
                userId: 21, 
                followerId: 13
            },
            4: {
                userId: 13, 
                followerId: 21
            }
        }
    },
    ui: { 
        loading: true/false
    }, 
    errors: { 
        login: ["Incorrect username/password combination"],
        imaginationForm: ["Imagination title cannot be blank"],
    }, 
    session: { 
        currentUserId: 13 
    }
}
```