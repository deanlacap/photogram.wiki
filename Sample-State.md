```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "betapark",
        email: "joseph@appacademy.io",
        profile_image_url: "www.josepheatssubway.com/photos/5"
      },
      2: {
        id: 2,
        username: "photospammer",
        email: "gregory.russell@email.com",
      },
      3: {
        id: 3,
        username: "BetsyPhotography",
        email: "betsy@betsyphotography.com",
        profile_image_url: "www.betsyphotography.com/photos/1"
      },
      4: {
        id: 4,
        username: "_dyong",
        email: "darren@appacademy.io",
        profile_image_url: "www.darrensocool.com/photos/3"
      },
      5: {
        id: 5,
        username: "pokemontrainer",
        email: "yoni@appacademy.io"
      }
    },
    images: {
      1: {
        id: 1,
        user_id: 3,
      },
      2: {
        id: 2,
        user_id: 1
      },
      3: {
        id: 3,
        user_id: 3
      },
      4: {
        id: 4,
        user_id: 2
      },
      5: {
        id: 5,
        user_id: 4
      }
    },
    image_likes: {
      1: {
        id: 1,
        user_id: 2,
        image_id: 5
      },
      2: {
        id: 2,
        user_id: 3,
        image_id: 2
      }
    },
    captions: {
      1: {
        id: 1,
        user_id: 3,
        image_id: 1,
        body: "Christmas Day Skiing!!"
      },
      2: {
        id: 2,
        user_id: 2,
        image_id: 2,
        body: "I could lay at the beach all day!"
      },
      3: {
        id: 3,
        user_id: 1,
        image_id: 3,
        body: "I woke up like this...."
      },
      4: {
        id: 4,
        user_id: 1,
        image_id: 4,
        body: "Dinner date!"
      }
    },
    Comments: {
      1: {
        id: 1,
        user_id: 5,
        image_id: 3,
        body: "Really?"
      },
      2: {
        id: 2,
        user_id: 3,
        image_id: 1,
        body: "It looks like you guys had so much fun!"
      },
      3: {
        id: 3,
        user_id: 1,
        image_id: 4,
        body: "Food looks good!"
      },
    },
      comment_likes: {
      1: {
        id: 1,
        user_id: 2,
        image_id: 3,
        comment_id: 1
      },
      2: {
        id: 2,
        user_id: 3,
        image_id: 4,
        comment_id: 3
      }
    }
  },
    errors: {
    login: ["Incorrect username/password combination"],
    comment: ["Comment cannot be blank."]
  },
  session: {
    current_user_id: 3
  }
};
```