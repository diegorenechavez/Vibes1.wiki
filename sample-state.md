```js

{
  entities: {
    pins: {
      1: {
        id: 1,
        description: "pina colada recipe",
        board_id: 9,
      },
      2: {
        id: 2,
        body: "Mojito recipe",
        board_id: 13,
      },
      3: {
        id: 3,
        body: "margarita recipe",
        user_id: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "karen karington",  
        email: karen@mynamesKaren.com     
      },
      25: {
        id: 25,
        username: "taylor_swift",
        email: taylor@swift.com
      }
    },
    boards: {

       9:{ id: 9,
        description: "cocktail recipes"},
        user_id: 25
       },
        13:{ id: 13,
        description: "at home DIY"},
        user_id: 11
       },
}
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}