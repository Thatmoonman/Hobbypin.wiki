# Backend Routes

***

## HTML
***
* ```GET /``` - ```StaticPagesController#root```

## API Endpoints
***
### ```users```
* ```GET /api/users/:id``` - render user information displaying boards and pins
* ```POST /api/users``` - sign-up user
* ```PATCH /api/users/:id``` - edit current user

### ```sessions```
* ```POST /api/session``` - log-in
* ```DELETE /api/session``` - log-out

### ```pins```
* ```GET /api/pins/:id``` - render relevant pin with information including likes and comments
* ```POST /api/pins``` - create pin
* ```PATCH /api/pins/:id``` - edit relevant pin
* ```DELETE /api/pins/:id``` - delete relevant pin

### ```boards```
* ```GET /api/boards/:id``` - return relevant board displaying associated pins
* ```POST /api/boards``` - create board
* ```PATCH /api/boards/:id``` - edit relevant board
* ```DELETE /api/boards/:id``` - delete relevant board

### ```comments```
* ```POST /api/comments``` - create comment on a pin
* ```DELETE /api/comments/:id``` - delete relevant comment

### ```likes```
* ```POST /api/likes``` - like a pin
* ```DELETE /api/likes/:id``` - unlike relevant pin

### ```follows```
* ```POST /api/follows``` - follow a user
* ```DELETE /api/follows/:id``` - unfollow relevant user

Note: comments, likes, and follows do not have ```GET``` requests as they will render through the following views:
  * comments & likes: ```api/pins/show.json.jbuilder```
  * follows ```api/users/show.json.jbuilder```

