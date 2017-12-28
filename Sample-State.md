```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "guest1",
        email: "guest1@mail.com",
        user_img_url: "user1.jpg"
      },
      2: {
        id: 2,
        username: "guest2",
        email: "guest2@mail.com",
        user_img_url: "user2.jpg"
      },
      3: {
        id: 3,
        username: "guest3",
        email: "guest3@mail.com",
        user_img_url: "user3.jpg"
      }
    },
    projects: {
      1: {
        id: 1,
        author_id: 1,
        category_id: 1,
        project_title: "Dance in Space",
        project_img_url: "space.jpg",
        project_description: "Dancing with zero gravity",
        funding_goal: 100000,
        deadline: 1/1/2018,
        backers: 2000,
        money_raised: 20000,
        reward_ids: [1]
      },
      2: {
        id: 2,
        author_id: 2,
        category_id: 2,
        project_title: "Cheesecake Delivery Business",
        project_img_url: "cheesecake.jpg",
        project_description: "No one's ever done this before",
        funding_goal: 45000,
        deadline: 1/1/2018,
        backers: 1,
        money_raised: 200,
        reward_ids: [2]
      }
    },
    rewards: {
      1: {
        id: 1,
        project_id: 1,
        reward_title: "Dance supporter",
        reward_description: "Free classes for a month",
        pledge_amount: 100,
        max_num_available: 900
      },
      2: {
        id: 2,
        project_id: 2,
        reward_title: "Food lover",
        reward_description: "Free cheesecake for a year",
        pledge_amount: 2000,
        max_num_available: 20
      }
    },
    categories: {
      1: {
        id: 1,
        category_name: 'Arts',
        project_ids: [1]
      },
      2: {
        id: 2,
        category_name: 'Food',
        project_ids: [2]
      },
    }
  },
  ui: {
    loading: true/false
  },
  session: {
    currentUser: {
      id: 1,
      username: "guest1",
      email: "guest1@mail.com",
      user_img_url: "user1.jpg"
    }
  },
  errors: {
    session: [],
    project: ["Please fill out all project details"]
  }
}


```