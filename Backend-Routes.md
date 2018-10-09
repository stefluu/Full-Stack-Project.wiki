# Backend Routes
## HTML
  - GET / `StaticPagesController#root`
## Users
  - POST / `api/` - create new user that goes to home page which is index page (user.new, user.create)

  - GET `/api/:username` - returns a specific user profile (user.show)

  - POST `/api/:username/edit` - returns a specific user profile (user.edit, user.update)

## Session

  - POST `/api/session` - login (session.new, session.create)

  - DELETE `/api/session` - logout (session.destroy)

## Images

  - GET `/api/images/:image_id` - shows specific image
  - GET `/api/images/` -shows index page with images filtered by whether the image belongs to a user the current user follows

## Likes

  - POST `/api/images/:image_id/likes` - like an image

  - DELETE `/api/images/:image_id/likes` - unlike an image

## Comments
  - POST `/api/images/:image_id/comments` - comment on an image

  - DELETE `/api/images/:image_id/comments` - delete comment on an image

## Following
  - POST `/api/users/:user_id/following` - follow a user (following.new, following.create)

  - DELETE `/api/users/:user_id/following` - unfollow a user (following.destroy)

