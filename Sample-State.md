```js
{ 
    entities: {
        user: {
            1: {
            id: 1,
            username: "LilNaz1",
            email: "naz@gmail.com",
            messageIds: [1,2,3],
            channelIds: [1,2,3]
            };
        messages: {
            4: {
                id: 4,
                body: "This is a text",
                userId: 1,
                channelId: 1
            },
            10: {
                id: 5,
                body: "This is maybe not a text?",
                userId: 2,
                channelId: 2
            },
        },
        channels: {
            1: {
                id: 1,
                title: "general",
                userIds: [1,2,3],
                messageIds = [1, 2, 3, 4, 5, 6]
            },
            2: {
                id: 2,
                title: "party",
                userIds: [1,2,4,5]
                messageIds = [10, 11, 12, 13, 14]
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
```