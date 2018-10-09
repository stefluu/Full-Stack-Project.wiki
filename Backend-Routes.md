# Backend Routes
## HTML
  - GET / `StaticPagesController#root`
## Users
  - POST `/api/` 
     - create new user that goes to home page, which is also the images index page, (users#new, users#create)

  - GET `/api/:username` 
      - returns a specific user profile (users#show)

  - POST `/api/:username/edit` 
      - returns a specific user profile (users#edit, users#update)

## Session

  - POST `/api/session` 
      - login (sessions#new, sessions#create)

  - DELETE `/api/session` 
      - logout (sessions#destroy)

## Images

  - GET `/api/:image_id` 
      - shows specific image (images#show)

  - GET `/api/` 
      -shows index page with images filtered by whether the image belongs to a user the current user follows (images#index)

## Likes

  - POST `/api/:image_id/likes` 
      - like an image (likes#create)

  - DELETE `/api/:image_id/likes` 
      - unlike an image (likes#destroy)

## Comments
  - POST `/api/:image_id/comments` 
      - comment on an image (comments#create)

  - DELETE `/api/:image_id/comments` 
      - delete comment on an image (comments#destroy)

## Following
  - POST `/api/:user_id/following` 
      - follow a user (followings#create)

  - DELETE `/api/:user_id/following` 
      - unfollow a user (following#destroy)

