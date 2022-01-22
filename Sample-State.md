[Sample State](https://github.com/efremporter/facecrook/wiki/sample-state)

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "efrem@Please_Hire_Me.com",
        name: "Efrem Porter"
      },
      12: {
        id: 12,
        email: "isaiah@tde.com",
        name: "Isaiah Rashad"
      },
      23: {
        id: 23,
        email: "elon@tesla.com",
        name: "Elon Musk"
      }
    },
    posts: {
      1: {
        id: 1,
        body: "Great website! Come work for me!",
        authorId: 23,
      },
      2: {
        id: 2,
        body: "Stream 'The Sun's Tirade.' Great album",
        authorId: 12,
      },
      3: {
        id: 3,
        body: "How did I not write the first post on my own website?",
        authorId: 1,
      }
    },
    friends: {
      1: {
        id: 1,
        userId: 23,
        friendId: 12
      }
    },
    likes: {
      1: {
        id: 1, 
        userId: 23,
        postId: 2
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 23,
        postId: 2,
        body: 'I agree, Mr. Rashad. Great album.'
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    commentForm: ["You can't post a blank comment"]
  },
  session: { currentUserId: 12 }
}
```