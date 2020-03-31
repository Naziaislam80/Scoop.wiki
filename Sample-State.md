
```js
{ 
    entities: {
        user: {
            1: {
            id: 1,
            username: "LilNaz1",
            email: "naz@gmail.com",
            message_ids: [1,2,3],
            channel_ids: [1,2,3]
            };
            messages: {
                4: {
                    id: 4,
                    body: "This is a text",
                    userId: 1,
                    channel_id: 1
                },
                5: {
                    id: 5,
                    body: "This is maybe not a text?",
                    userId: 2,
                    channel_id: 2
                },
            },
            channels: {
                1: {
                    id: 1,
                    title: "general",
                    userId: 1,
                },
                2: {
                    id: 2,
                    title: "party",
                    userId: 1,
                },
            },
            ui: {
                loading: true/false
            },
            errors: {
                login: ["Incorrect username/password combination"],
                message: ["Message body cannot be blank"],
                channel: ["Channel name cannot be blank"],
            },
            session: {
                currentUserId: 1
            }
        }
    }
}
```
