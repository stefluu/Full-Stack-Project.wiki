# Organization
- `Root`


   - `App`

      - `Components`
***
# Components:
- `/`

  * `Splash Page` if logged out

  * `ImagesIndex` if logged in

- `/signup`

  * `SessionForm`

- `/login`

  * `SessionForm`
  * Also displays "Continue as ____" if current user recognized from cookies

- `/:username`

  * `Profile Component`
     - displays no pictures and "follow" button if account is private & you are not following user
     - displays photos of a user if public profile or you are following the user


- `/:username/edit`

  * `EditForm`

- `/locations/:locationId`

  * `LocationsIndex`