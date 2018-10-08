# Backend Routes
## HTML
  - GET / StaticPagesController#root
## Users
  - POST / api/ - create new user that goes to home page which is index page

  - GET / api/users/:username - returns a specific user profile

## Session

  - POST /api/session - login

  - POST /api/session - logout

## Images

  - GET /api/images/:image_id - shows specific image
  - GET /api/images/ -shows index page with images filtered by whether the image belongs to a user the current user follows

## Likes

  - POST /api/images/:image_id/likes - like an image

  - DELETE /api/images/:image_id/likes - unlike an image

## Comments
  - POST /api/images/:image_id/comments - comment on an image

  - DELETE /api/images/:image_id/comments - delete comment on an image

## Following
  - POST /api/users/:user_id/following - follow a user

  - DELETE /api/users/:user_id/following - unfollow a user

