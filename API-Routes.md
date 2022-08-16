
### Sign up and login
* POST '/sign-up': sign up for user
* POST '/login': login for user

### Posts
* GET '/api/posts': get all posts and images from all users 
* POST '/api/posts': logged in user can create a post
* PUT/PATCH '/api/posts/:<postId>': editing a post
* DELETE '/api/delete-post': delete a post

### Followers and Followings
* GET '/api/followers/:<userId>': get all followers for a logged in user
* GET '/api/following/:<userId>': get all users that a user is following
* DELETE '/api/following/delete': unfollow a user

### User Profile
* GET '/api/profile': get all data for logged in user

