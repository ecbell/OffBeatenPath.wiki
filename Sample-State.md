```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Jane",
        lastName: "Doe",
        email: "trial_email@123.com",
        city: "Boulder",
        state: "Colorado",
      },
      2: {
        id: 2,
        firstName: "John",
        lastName: "Doe",
        email: "trial2_email@123.com",
        city: "San Francisco",
        state: "California",
      },
      3: {
        id: 3,
        firstName: "Bob",
        lastName: "Smith",
        email: "trial4_email@123.com",
        city: "Louisville",
        state: "Kentucky",
      }
    },
    reviews: {
      11: {
        id: 11,
        authorId: 1,
        trailId: 22,
        starRating: 5,
        activityType: "via ferrata",
        activityDate: "12/19/2019",
        title: "Awesome Hike!",
        body: "I loved the hike. Well-paved routes",          
      },
      25: {
        id: 25,
        authorId: 10,
        trailId: 52,
        starRating: 5,
        activityType: "skiing",
        activityDate: "11/19/2021",
        title: "Snowy Paradise for skiing",
        body: "This was a great mountain to ski down",
      }
    },
    trailConditions: {
        1: {
           id: 1, 
           trailId: 52,
           reviewId: 25,
           tags: "Great!" 
        },
        2: {
           id: 2, 
           trailId: 52,
           reviewId: 25,
           tags: "Scramble Snow" 
        },
        3: {
           id: 3, 
           trailId: 11,
           reviewId: 1,
           tags: "Rocky" 
        },
        4: {
           id: 4, 
           trailId: 11,
           reviewId: 1,
           tags: "Great!" 
        },
    },

   reviews: {
        11: {
           id: 11,
          authorId: 1,
          trailId: 22,
          starRating: 5,
          activityType: "via ferrata",
          activityDate: "12/19/2019",
          title: "Awesome Hike!",
          body: "I loved the hike. Well-paved routes",          
       },
        25: {
         id: 25,
         authorId: 10,
         trailId: 52,
         starRating: 5,
         activityType: "skiing",
         activityDate: "11/19/2021",
         title: "Snowy Paradise for skiing",
         body: "This was a great mountain to ski down",
       }
     },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}