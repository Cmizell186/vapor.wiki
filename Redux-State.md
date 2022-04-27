# Redux State

```javascript
{
  users: {
     1: {
        id: 1,
        first_name: "Jared",
        last_name: "Kunhart",
        username: "Demo",
        email: "demo@aa.io",
        password: "1234password",
        profile_pic: "http://someurl"
     },
  },
  games: {
     1: {
        id: 1,
        title: "Elden Ring",
        description: "This game is a game about fighting bosses",
        genre: "RPG",
        release_date: "2-25-22",
        is_mature: True,
        img: "url",
        developer: "Developer name"
     },
     2: {
        id: 1,
        title: "Elden Ring",
        description: "This game is a game about fighting bosses",
        genre: "RPG",
        release_date: "2-25-22",
        is_mature: True,
        img: "url",
        developer: "Developer name"
     },
  },
  reviews: {
     1: {
        id: 1,
        is_recommended: True,
        content: "Some review",
        game_id: 1,
        user_id: 1
     },
     2: {
        id: 2,
        is_recommended: True,
        content: "Some review 2",
        game_id: 2,
        user_id: 2
     },
     3: {
        id: 3,
        is_recommended: False,
        content: "Some review 3",
        game_id: 1,
        user_id: 1
     },
     4: {
        id: 4,
        is_recommended: False,
        content: "Some review 2",
        game_id: 2,
        user_id: 2
     },
  },
  cart: {
    1: {
      id: 1,
      user_id: 1,
      game_id: 1
      },
    2: {
      id: 2,
      user_id: 2,
      game_id: 2
      }
    },
  library: {
    1: {
      id: 1,
      user_id: 1,
      game_id: 1
      },
    2: {
      id: 2,
      user_id: 2,
      game_id: 2
      }
  },
  link_tag: {
    1: {
      id: 1,
      tag_id: 3,
      game_id: 1
    },
    2: {
      id: 2,
      tag_id: 2,
      game_id: 2
    },
  },
  tag: {
    1: {
      id: 1, 
      title: "Action"
    },
    2: {
      id: 2, 
      title: "RPG"
    },
    3: {
      id: 3, 
      title: "Horror"
    },
  },
  session: {
     user: {
        id: 1,
        name: 'Demo'
     }
  },
  errors: [
        "Unauthorized",
        "Incorrect username/password combination",
        "Title cannot exceed 20 characters in length"
     ]
}
```