```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 1,
        email: 'user1@email.com',
      },
      2: {
        id: 2,
        username: 2,
        email: 'user2@email.com',
      }
    },
    servers: {
      11: {
        id: 11,
        name: "example server",       
      },
      25: {
        id: 25,
        name: "fun server",       
      }
    },
    channels: {
        1: {
           id: 1,
           name: 'example', 
           server_id: 1,
        }
    },
    messages: {
        1: {
           id: 1,
           body: 'hello world', 
           author_id: 1,
           messagable_id: 1,
           messagle_type: 'channel'
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```