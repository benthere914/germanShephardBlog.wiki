# API Routes

## Users
### Create
* POST /api/users/ - Create one user
### READ 
* GET /api/users/ - Get all users
* GET /api/users/[userId] - Get one user
### UPDATE
* PUT /api/users/[userId] - update one user
* PATCH /api/users/ - update all users
### DELETE
* DELETE /api/users/[userId] - update one user

## Posts
### Create
* POST /api/posts/ - Create one post
### READ
* GET /api/posts/ - Get all posts
* GET /api/posts/[id] - Get one post
* GET /api/users/[id]/posts - Get all posts by one user
### UPDATE
* PUT /api/posts/[postId] - Update one post
* PATCH /api/posts/ - Update all posts
* PATCH /api/users/[id]/posts/ - Update all posts by one user
### DELETE
* DELETE /api/posts/[postId] - Delete one post
* DELETE /api/posts/ - Delete all posts
* DELETE /api/users/[id]/posts - Delete all posts by one user

## Post Likes
### CREATE
* POST /api/posts/[id]/likes - Creates one like on a post
### READ
* GET /api/posts/[id]/likes - Get all likes on a post
### UPDATE 
* N/A
### DELETE 
* DELETE /api/posts/[id]/likes/[id] - Deletes one like on a post
* DELETE /api/posts/[id]/likes/ - Deletes all likes on a post

