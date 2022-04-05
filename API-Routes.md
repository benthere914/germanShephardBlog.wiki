# Users
## Create
* POST /api/users/ - Create one user
## READ 
* GET /api/users/ - Get all users
* GET /api/users/[userId] - Get one user
## UPDATE
* PUT /api/users/[userId] - update one user
* PATCH /api/users/ - update all users
## DELETE
* DELETE /api/users/[userId] - update one user

# Posts
## Create
* POST /api/posts/ - Create one post
## READ
* GET /api/posts/ - Get all posts
* GET /api/posts/[id] - Get one post
* GET /api/users/[id]/posts - Get all posts by one user
## UPDATE
* PUT /api/posts/[postId] - Update one post
* PATCH /api/posts/ - Update all posts
* PATCH /api/users/[id]/posts/ - Update all posts by one user
## DELETE
* DELETE /api/posts/[postId] - Delete one post
* DELETE /api/users/[id]/posts - Delete all posts by one user

# Post Likes
## CREATE
* POST /api/posts/[id]/likes - Creates one like on a post
## READ
* GET /api/posts/[id]/likes - Get all likes on a post
## UPDATE 
* N/A
## DELETE 
* DELETE /api/posts/[id]/likes/[id] - Deletes one like on a post
* DELETE /api/posts/[id]/likes/ - Deletes all likes on a post
* DELETE /api/users/[id]/posts/likes/ - Deletes all likes by a user

# Comments
## CREATE
* POST /api/posts/[id]/comments/ - Creates one comment on a post
## READ
* GET /api/posts/comments/ - Gets all comments on a post
## UPDATE
* PUT /api/comments/[id] - Updates one comment on a post
* PATCH /api/comments/ - Updates all comments
* PATCH /api/posts/[id]/comments - Updates all comments on a post
* PATCH /api/users/[id]/comments - Updates all comments by a user
## DELETE
* DELETE /api/comments/[id] - Deletes one comment
* DELETE /api/posts/[id]/comments - Deletes all comments on a post
* DELTETE /api/users/[id]/comments - Deletes all comments by a user

# Comment Likes 
## CREATE
* POST /api/comments/[id]/likes - Creates one like on a comment
## READ 
* GET /api/posts/comments/likes - Gets all likes on all comments on a page
## UPDATE 
* N/A
## DELETE
* DELETE /api/comments/[id]/likes - Deletes all likes on a comment
* DELETE /api/users/[id]/comments/likes - Deletes all likes on all the likes on a user
* DELETE /api/comments/likes/[id] - Deletes one like on a comment


