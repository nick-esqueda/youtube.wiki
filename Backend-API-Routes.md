## Auth
_Unregistered users can create, log in, and log out of their channel_
* `POST /signup` = Create a new channel
* `POST /login` = Log in to their channel
* `POST /logout` = Log out of their channel

## Channels
_Users can view and update channel info_
* `GET /api/channels/:channelId` = Get a single channel and all of it's associated data (for the channel page)
<!--* `PUT /api/channels/:channelId` = Edit a channel's info-->

## Videos
_Users can create, watch, edit, and delete videos_
* `GET /api/videos/pages/:pageNum` = Get a paginated collection of videos (for the home page)
* `GET /api/videos/:videoId` = Get a single video and it's associated data (for the video page)
* `POST /api/videos` = Create a video
* `PATCH /api/videos/:videoId` = Edit a video's title, description, and/or thumbnail
* `DELETE /api/videos/:videoId` = Delete a video

## Comments
_Users can create, view, edit, and delete comments_
* `GET /api/users/:userId/comments` = Get all of a user's comments
* `POST /api/videos/:videoId/comments` = Create a comment on a video
* `PUT /api/videos/:videoId/comments/:commentId` = Edit a comment
* `DELETE /api/videos/:videoId/comments/:commentId` = Delete a comment

<!--## Video Likes/Dislikes
_Users can like and dislike videos (as well as remove likes/dislikes)_
* `POST /api/videos/:videoId/likes` = Like a video
* `POST /api/videos/:videoId/dislikes` = Dislike a video
* `DELETE /api/videos/:videoId/likes` = Remove a like from a video
* `DELETE /api/videos/:videoId/dislikes` = Remove a dislike from a video

## Comment Likes/Dislikes
_Users can like and dislike comments (as well as remove likes/dislikes)_
* `POST /api/comment_likes/:commentId/likes` = Like a comment
* `POST /api/comment_likes/:commentId/dislikes` = Dislike a comment
* `DELETE /api/comment_likes/:commentId/likes` = Remove a like from a comment
* `DELETE /api/comment_likes/:commentId/dislikes` = Remove a dislike from a comment

## Subscriptions
_Users can subscribe and unsubscribe from channels_
* `POST /api/subscriptions/:channelId` = Subscribe to a channel
* `DELETE /api/subscriptions/:channelId` = Unsubscribe from a channel

## Search (bonus)
_Users can search for channels and videos_
* `GET /api/search/:query` = Search for a video or channel using a "query" string

## Replies (bonus)
`TODO`
-->