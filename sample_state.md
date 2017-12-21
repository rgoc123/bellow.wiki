{
  entities: {
    users: {
      1: {
        id: 1,
        username: "hey_now",
        img_url: "img_url"
      },
      2: {
        id: 2,
        username: "hey_you",
        img_url: "img_url2"
      }
    comments: {
      1: {
        id: 1,
        body: 'first comment',
        author_id: 1
      }
      37: {
        id: 37,
        body: 'how does this work?',
        author_id: 2
      }
    }
    businesses: {
      1: {
        id: 1,
        name: "bao house",
        address: "123 main st",
        hours: "4am - 8pm",
        rating: 4,
        tags: "Thai, Asian Fusion, Meatatarian",
        phone: "(212) 802-9999"
        cost: 2,
        current_user_favorite: true,
        current_user_reviewed: true,
        owner_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: {
    id: 3,
    username: "hey_now",
    img_url: "img_url"
  }
}