```JS
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ieatdonuts",
        email: "donuts4eva@gmail.com",
        displayName: "Homer Simpson",
        bio: "Doh!",
        privacy: false
      },
      2: {
        id: 2,
        username: "HostRebellion",
        email: "dolores.abernathy@gmail.com",
        displayName: "Dolores.",
        bio: "Have you ever seen a world so full of splendor? It looks like the stars have been scattered across the ground.",
        privacy: false
      },
      3: {
        id: 3,
        username: "iEatMcD",
        email: "dolla_menu_yo@gmail.com",
        displayName: "Ronald, the McDonald",
        bio: "Yo quiero Taco Bell....oh wait....",
        privacy: true
      },
      4: {
        id: 4,
        username: "catchAll.thePokemans",
        email: "gotta.CatchEmAll@gmail.com",
        displayName: "Ash Ketchum",
        bio: "I wanna be the very best, like no one ever was",
        privacy: false
      },
      5: {
        id: 5,
        username: "imAMorty",
        email: "oh_geez_rick@gmail.com",
        displayName: display_name: "Morty",
        bio: "Wubba Lubba Dub Dub! It's time to get schwifty in here!",
        privacy: true
      },
    },
    images: {
      1: {
        id: 1,
        locationId: 1,
        caption: "Have you ever questioned the nature of your reality?",
        userId: 2,
        timestamp: Sun Nov 26 2016 03:24:45 GMT-0800 (Pacific Standard Time)
      },
      2: {
        id: 2,
        locationId: null,
        caption: "Try to be healthy and eat our salads.",
        userId: 3,
        timestamp: Fri Dec 25 2016 09:30:24 GMT-0800 (Pacific Standard Time)
      },
      3: {
        id: 3,
        locationId: 2,
        caption: "Total level.",
        userId: 5,
        timestamp: Tues Jan 1 2017 00:16:50 GMT-0800 (Pacific Standard Time)
      },
      4: {
        id: 4,
        locationId: 2,
        caption: "I'm Pickle Rick!",
        userId: 5,
        timestamp: Thu May 04 2017 00:23:54 GMT-0700 (Pacific Daylight Time)
      5: {
        id: 5,
        locationId: 2,
        caption: " What is the opposite of Wubba Lubba Dub Dub?",
        userId: 5,
        timestamp: Fri Jun 04 2018 00:59:54 GMT-0700 (Pacific Daylight Time)
      },
    },
    locations: {
      1: {
        id: 1,
        name: "Westworld"
      },
      2: {
        id: 2,
        name: "Earth"
      },
    },
    comments: {
      1: {
        id: 1,
        name:
      },
      2: {
        id: 2,
        body: "Taco Bell is better anyways!",
        imgId: 3,
        userId: 4
      },
      3: {
        id: 3,
        body: "This game was not meant for you.",
        imgId: 5,
        userId: 2
      },
    },
  },

  ui: {
    loading: true/false,
    sorting: true,
    modal: false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentsForm: ["Comment body cannot be blank"],
    sessionForm: ["Username cannot be blank"],
    sessionForm: ["Email cannot be blank"],
    sessionForm: ["Password cannot be blank"],
    sessionForm: ["Password must be at minimum 6 characters"]
  },
  session: { currentUserId: 7 }
}


```