Our components are organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.
* /
  * index
* /login
  * SessionForm
* /signup
  * UserForm
* /videos
  * VideoIndex
* /videos/comments
  * NewCommentFrom
  * CommentIndexItem
* /videos/comments/:comment_id/edit
  * EditCommentForm
* /users/:user_id
  * ProfilePage
* /videos/new
  * VideoUpload
* /videos/:video_id
  * VideoShow
  * LikeVideo