## Users
_Unregistered users can signup for an account_
* `POST /signup`

_Registered users can login_
* `POST /login`

_Logged in users can logout_
* `POST /logout`

_Users can update their bios, profile pictures, first names, last names, and emails_
* `GET /api/users/:userId`
* `PUT /api/users/:userId`


## Posts
_Users can create, view, edit, and delete posts_

* `GET /api/posts`
* `GET /api/posts/:postId`
* `POST /api/posts`
* `PUT /api/posts/:postId`
* `DELETE /api/posts/:postId`

## Comments
_Users can create, view, edit, and delete comments_

* `GET /api/posts/:postId/comments`
* `POST /api/posts/:postId/comments`
* `PUT /api/posts/:postId/comments/:commentId`
* `DELETE /api/posts/:postId/comments/:commentId`

## Likes
_Users can like and unlike posts_
* `POST /api/posts/:postId/like` 

## Follows
_Users can follow and unfollow other users_
* `POST /api/follow` 

## Direct Messages (bonus)
_Users can send messages to other users or groups of users_

### Threads (bonus)
* `GET /api/threads`
* `GET /api/threads/:threadId`
* `POST /api/threads` 

### Messages (bonus)
* `GET /api/threads/:threadId/messages`
* `POST /api/threads/:threadId/messages`

## Hashtags (bonus)
_Users can add hashtags to their posts_
* `GET /api/posts/:postId/hashtags`
* `POST /api/posts/:postId/hashtags`
* `PUT /api/posts/:postId/hashtags/:hashtagId`
* `DELETE /api/posts/:postId/hashtags/:hashtagId`


## Search (bonus)
_Users can search other users, their tags, and posts_
* `GET /api/search/:searchQuery`
