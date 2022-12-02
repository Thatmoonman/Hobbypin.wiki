```js
{
  entities: {
    user: {
      1: {
        id: 1,
        username: "John Doe",
        pinIds: [1, 2],
        boardIds: [1],
        followers: [2],
        following: [],
        comments: [1, 3, 4],
      },
      2: {
        id: 2,
        username: "Jane Doe",
        pinIds: [3] ,
        boardIds: [2],
        followers: [],
        following: [1],
        comments: [2, 5],
      }
    },
    pins: {
      1: {
        id: 1,
        title: 'Some bird',
        description: 'A picture of a bird',
        IMGurl: '/',
        uploaderId: 1,
        comments: [1, 2, 3],
        likes: [2],
      },
      2: {
        id: 2,
        title: 'My cat',
        description: 'A picture of a cat',
        IMGurl: '/',
        uploaderId: 2,
        comments: [4, 5],
        likes: [1],
      },
      3: {
        id: 3,
        title: 'Statue of liberty',
        description: 'A picture of the statue of liberty',
        IMGurl: '/',
        uploaderId: 1,
        boardId: [1, 2],
        comments: [],
        likes: [],
      }
    },
    boards: {
      1: {
        id: 1,
        title: 'John's Board',
        userId: 1,
        pinIds: [1, 3],
      },
      2: {
        id: 2,
        title: 'Jane's Board',
        userId: 2,
        pinIds: [2],
      }

    },
    pinned_boards: {
      1: {
        id: 1,
        pinId: 1,
        boardId: 1

      },
      2: {
        id: 2
        pinId: 2
        boardId: 2
      },
      3: {
        id: 3
        pinId: 3
        boardId: 1
      },
      4: {
        id: 4
        pinId: 3
        boardId: 2
      }
    },
    follows: {
      1: {
        id: 1,
        followerId: 2,
        followingId: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        text: "Check out this great bird picture!",
        commenterId: 1,
        pinId: 1,
      }, 
      2: {
        id: 2,
        text: "It's Awesome!",
        commenterId: 2,
        pinId: 1,
      },
      3: {
        id: 3,
        text: "I know, right!",
        commenterId: 1,
        pinId: 1,
      },
      4: {
        id: 4,
        text: "Awwww cute kitty!",
        commenterId: 1,
        pinId: 2,
      },
      5: {
        id: 1,
        text: "Thanks :)!",
        commenterId: 2,
        pinId: 2,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    pinErrors: ["Pin title cannot be blank"],
    boardErrors: ["Board title cannot be blank"],
    commentErrors: ["Comment cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```