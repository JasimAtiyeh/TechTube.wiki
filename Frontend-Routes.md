Our components are organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.
* /
  * VideoIndex
* /login
  * SessionForm
* /signup
  * UserForm
* /users/:user_id
  * ProfilePage
* /videos/new
  * VideoUpload
* /videos/:video_id
  * VideoShow
  * LikeVideo
  * NewCommentFrom
  * EditCommentForm
  * CommentIndexItem