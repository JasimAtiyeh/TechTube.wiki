## HTML
* GET /StaticPagesController#root

## API Endpoints

### users
* GET /api/users - returns user info
* POST /spi/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### videos
* GET /api/videos - returns group of videos
* GET /api/videos/:id - returns single video
* POST /api/videos - uploads video
* PATCH /api/videos/:id - edit video
* DELETE /api/videos/:id - delete video

### comments
* GET /api/comments - returns group of comments
* GET /api/comments/:id - returns single comment
* POST /api/comments - creates comment
* PATCH /api/comments/:id - edit comments
* DELETE /api/comments/:id - delete comments

### likes
* POST /api/:comment_id/likes - like a video
* DELETE /api/:comment_id/likes - unlike a video