```js

{
  entities: {
    pins: {
      1: {
        id: 1,
        description: "pina colada recipe",
      },
      2: {
        id: 2,
        description: "Mojito recipe",
       
      },
      3: {
        id: 3,
        description: "margarita recipe",
        
      }
    },
    users: {
      11: {
        id: 11,
        username: "karen karington",  
        email: 'karen@mynamesKaren.com'     
      },
      25: {
        id: 25,
        username: "taylor_swift",
        email: 'taylor@swift.com'
      }
    },
    boards: {

       9:{ id: 9,
        description: "cocktail recipes",
        userId: 25
       },
        13:{ id: 13,
        description: "at home DIY",
        userId: 11
       },
},
   board_pins: {
      2: {
         id: 2,
         boardId: 1, 
         pinId: 9
      },
      3: {
         id: 3,
         boardId: 4,
         pinId: 11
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