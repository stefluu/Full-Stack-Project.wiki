```JS
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ieatdonuts",
        email: "donuts4eva@gmail.com",
        following_id: 1
      },
      2: {
        id: 2,
        username: "HostRebellion",
        email: "dolores.abernathy@gmail.com",
        following_id: 1
      },
      3: {
        id: 3,
        username: "iEatMcD",
        email: "dolla_menu_yo@gmail.com",
        following_id: 3
      },
      4: {
        id: 4,
        username: "catchAll.thePokemans",
        email: "gotta.CatchEmAll@gmail.com",
        following_id: 2
      },
      5: {
        id: 5,
        username: "imAMorty",
        email: "oh_geez_rick@gmail.com",
        following_id: 2
      },
    },
    profile: {
      1: {
        id: 1,
        display_name: "Homer Simpson",
        bio: "Doh!",
        user_id: 1
      },
      2: {
        id: 2,
        display_name: "Dolores.",
        bio: "Have you ever seen a world so full of splendor? It looks like the stars have been scattered across the ground.",
        user_id: 2
      },
      3: {
        id: 3,
        display_name: "Ronald, the McDonald",
        bio: "Yo quiero Taco Bell....oh wait....",
        user_id: 3
      },
      4: {
        id: 4,
        display_name: "Ash Ketchum",
        bio: "I wanna be the very best, like no one ever was",
        user_id: 4
      },
      5: {
        id: 5,
        display_name: "Morty",
        bio: "Wubba Lubba Dub Dub! It's time to get schwifty in here!",
        user_id: 5
      },
    },
    images: {
      1: {
        id: 1,
        caption: "Have you ever questioned the nature of your reality?",
        user_id: 2,
        timestamp: Sun Nov 26 2016 03:24:45 GMT-0800 (Pacific Standard Time)
      },
      2: {
        id: 2,
        caption: "Try to be healthy and eat our salads.",
        user_id: 3,
        timestamp: Fri Dec 25 2016 09:30:24 GMT-0800 (Pacific Standard Time)
      },
      3: {
        id: 3,
        caption: "Total level.",
        user_id: 5,
        timestamp: Tues Jan 1 2017 00:16:50 GMT-0800 (Pacific Standard Time)
      },
      4: {
        id: 4,
        caption: "I'm Pickle Rick!",
        user_id: 5,
        timestamp: Thu May 04 2017 00:23:54 GMT-0700 (Pacific Daylight Time)
      5: {
        id: 5,
        caption: " What is the opposite of Wubba Lubba Dub Dub?",
        user_id: 5,
        timestamp: Fri Jun 04 2018 00:59:54 GMT-0700 (Pacific Daylight Time)
      },
    },
    comments: {
      1: {
        id: 1,
        body: "Nice.",
        post_id: 2,
        user_id: 1
      },
      2: {
        id: 2,
        body: "Taco Bell is better anyways!",
        post_id: 3,
        user_id: 4
      },
      3: {
        id: 3,
        body: "This game was not meant for you.",
        post_id: 5,
        user_id: 2
      },
    },
    following: {
      1: {
        id: 1,
        followee_id: 4,
        follower_id: 5
      },
      2: {
        id: 2,
        followee_id: 2,
        follower_id: 3
      },
      3: {
        id: 3,
        followee_id: 1,
        follower_id: 2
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