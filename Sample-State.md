```JS
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ieatdonuts",
        email: "donuts4eva@gmail.com",
        displayName: "Homer Simpson",
        bio: "Doh!"
      },
      2: {
        id: 2,
        username: "HostRebellion",
        email: "dolores.abernathy@gmail.com",
        displayName: "Dolores.",
        bio: "Have you ever seen a world so full of splendor? It looks like the stars have been scattered across the ground."
      },
      3: {
        id: 3,
        username: "iEatMcD",
        email: "dolla_menu_yo@gmail.com",
        displayName: "Ronald, the McDonald",
        bio: "Yo quiero Taco Bell....oh wait...."
      },
      4: {
        id: 4,
        username: "catchAll.thePokemans",
        email: "gotta.CatchEmAll@gmail.com",
        displayName: "Ash Ketchum",
        bio: "I wanna be the very best, like no one ever was"
      },
      5: {
        id: 5,
        username: "imAMorty",
        email: "oh_geez_rick@gmail.com",
        displayName: display_name: "Morty",
        bio: "Wubba Lubba Dub Dub! It's time to get schwifty in here!"
      },
    },
    images: {
      1: {
        id: 1,
        caption: "Have you ever questioned the nature of your reality?",
        userId: 2,
        timestamp: Sun Nov 26 2016 03:24:45 GMT-0800 (Pacific Standard Time)
      },
      2: {
        id: 2,
        caption: "Try to be healthy and eat our salads.",
        userId: 3,
        timestamp: Fri Dec 25 2016 09:30:24 GMT-0800 (Pacific Standard Time)
      },
      3: {
        id: 3,
        caption: "Total level.",
        userId: 5,
        timestamp: Tues Jan 1 2017 00:16:50 GMT-0800 (Pacific Standard Time)
      },
      4: {
        id: 4,
        caption: "I'm Pickle Rick!",
        userId: 5,
        timestamp: Thu May 04 2017 00:23:54 GMT-0700 (Pacific Daylight Time)
      5: {
        id: 5,
        caption: " What is the opposite of Wubba Lubba Dub Dub?",
        userId: 5,
        timestamp: Fri Jun 04 2018 00:59:54 GMT-0700 (Pacific Daylight Time)
      },
    },
    comments: {
      1: {
        id: 1,
        body: "Nice.",
        postId: 2,
        userId: 1
      },
      2: {
        id: 2,
        body: "Taco Bell is better anyways!",
        postId: 3,
        userId: 4
      },
      3: {
        id: 3,
        body: "This game was not meant for you.",
        postId: 5,
        userId: 2
      },
    },
    following: {
      1: {
        id: 1,
        userId: 4,
        follwerId: 5
      },
      2: {
        id: 2,
        userId: 2,
        follwerId: 3
      },
      3: {
        id: 3,
        userId: 1,
        follwerId: 2
      },
    },
  },

  ui: {
    loading: true/false,
    sorting: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentsForm: ["Comment body cannot be blank"]
  },
  session: { currentUserId: 7 }
}
```