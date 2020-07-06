## Users
* POST /users - creates a new user
* POST /users/login - creates token to authenticate and login user
* POST /users/logout - destroys a token to logout user
* POST /user/guest - guest user login route

## Photos
* GET /photos/:id - returns photo by id
* GET /photos/search - returns photo that matches search terms
* POST /photos - user uploads a photo
* DELETE /photos/:id - deletes a photo

## Albums
* GET /albums - return all albums of a user
* GET /albums/:id - return a single album
* POST /albums - creates an album
* DELETE /album/:id - deletes an album

## Comments
* GET /photos/:id/comments - return all comments of a photo
* POST /photos/:id/comments - creates a comment for a single photo
* PUT /photos/:id/comments/:id  - updates an specific comment
* DELETE /photos/:id/comments/:id - deletes a comment for a single photo

## Tags
* GET /photos/:id/tags/:id - return tags by name
* POST /photos/:id/tags - creates a tag
* DELETE /photos/:id/tags/:id - deletes a tag