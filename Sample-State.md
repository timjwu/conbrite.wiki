# Sample State

```js
{
  entities: {
    events: {
      1: {
        id: 1,
        title: "Comic Con",
        description: "NY gaming convention"
        locationId: [1],
        category_id: [3, 4],
        organizer_id: [11],
        date_created: 03/23/2019,
        tickets_sold: 200
      },
      2: {
        id: 2,
        title: "Pax East",
        description: "Another gaming convention"
        locationId: [2],
        category_id: [3, 4],
        organizer_id: [25],
        date_created: 03/22/2019,
        tickets_sold: 400
      },
    },
    users: {
      11: {
        id: 11,
        firstName: "Tim",
        lastName: "Wu",
        email: "tw@gmail.com",
        imageUrl: "Tim Profile Pic" 
      },
      25: {
        id: 25,
        firstName: "Yeasle",
        lastName: "Lee",
        email: "yl@gmail.com",
        imageUrl: "Yeasle Profile Pic"
      }
    },
    locations: {
      1: {
        id: 1,
        city: "Flushing",
        state: "New York",
        country: "US",
        zipCode: "11358" 
      },
      2: {
        id: 2,
        city: "Boston",
        state: "Massachusetts",
        country: "US",
        zipCode: "12101"
      }
    },
    categories: {
      3: {
        id: 3,
        name: "Games",
      },
      4: {
        id: 4,
        name: "Social",
      }
    },
    tickets: {
      1: {
        id: 1,
        price: 35.00,
        type: "Paid",
        eventId: [1],
        registrantId: [11, 25] 
      },
      2: {
        id: 2,
        price: 00.00,
        type: "Free",
        eventId: [2],
        registrantId: [11, 25] 
      }
    },
  },
  ui: {
    loading: true/false,
    modal
  },
  errors: {
    userForm: ["Field is empty", 
               "Invalid name", 
               "Invalid email"
              ],
    login: ["Incorrect username/password combination"],
    eventForm: ["Field is empty",
                "Choose image file",
                "Choose ticket type",
                "Invalid Amount"
               ],
    

  },
  session: { currentUserId: 25 }
}
```