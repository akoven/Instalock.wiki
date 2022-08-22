
### Sign up and login
* POST '/sign-up' sign up for user
* POST '/login' login for user

### Posts
* GET '/api/posts' get all posts and images from all users 
* POST '/api/posts' logged in user can create a post
* PUT/PATCH '/api/posts/:postId' editing a post
* DELETE '/api/posts/:postId' delete a post

### Followers and Followings
* GET '/api/followers/:userId' get all followers for a logged in user
* GET '/api/following/:userId' get all users that a user is following
* DELETE '/api/following/:userId' unfollow a user

### User Profile
* GET '/api/profile': get all data for logged in user
* GET '/api/:userId' : get the data for a specific user

### Likes
* POST '/api/likes/:postId' post likes for posts
* POST '/api/likes/:commentId' post likes for comments
* DELETE '/api/likes/:postId' delete or "unlike" a post
* DELETE '/api/likes/:commentId' delete or "unlike" a comment

### Comments
* GET '/api/comment/:postId' display a comment or comments for a post if available
* POST '/api/comment/:postId' post a comment on a post
* PUT/PATCH '/api/comment/:postId' edit a comment on a post
* DELETE '/api/comment/:postId' delete a comment on a post

