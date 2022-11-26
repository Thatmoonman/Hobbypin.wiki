```js
{
  entities: {
    user: {
      #: {
        id:
        username:
        pinsId: [] 
        boardsId: []
        followers: []
        following: []
        comments: []
      }
    }
    pins: {
      #: {
        id:
        title: ''
        description: ''
        IMGurl: ''
        userId: ''
        boardsId: []
        comments: []
        likes: []
      }
    }
    boards: {
      #: {
        id: ''
        title: ''
        userId: ''
        pinsId: []
    }
    follows: {
      #: {
        id: ''
        followerId: ''
        followingId: ''
    }
    likes: {
      #: {
        id: ''
        userId: ''
        pinId: ''
    }
    comments: {
      #: {
        id: ''
        text: ''
        userId: ''
        pinId: ''
    }
  }
}
```