```js
{
  entities: {

    users: {
      1: {
        id: 1,
        firstName: 'Antonio',
        lastName: 'Thorne',
        email: "athorne@example.com",
      },

      2: {
        id: 2,
        firstName: 'Elizabeth',
        lastName: 'Suarez'
        email: "esuarez@example.com",
      },

      3: {
        id: 3,
        firstName: 'Kayode',
        lastName: 'Simmons'
        email: "ksimmons@example.com",
      },
    },

    events: {
      1: {
        id: 1,
        title: "Salsa Mania Social"
        address: {
          street: "211 W 32nd Street",
          latLocation: -32.54,
          lngLocation: 45.32
          },
        dates: {
          startDatetime: Sat, 02 Dec 2022 20:00:00.000000000 UTC +00:00,
          endDatetime:   Sun, 03 Dec 2022 02:00:00.000000000 UTC +00:00,
          },
        imgUrl: './social.png'
        organizerId: 3,
        ticketId: 1,
      },

      2: {
        id: 2,
        title: "Brooklyn Bike Tour"
        address: {
          street: "73 W James Street",
          latLocation: -31.54,
          lngLocation: 45.32
          },
        dates: {
          startDatetime: Sun, 08 Dec 2022 08:00:00.000000000 UTC +00:00,
          endDatetime:   Sun, 08 Dec 2022 11:00:00.000000000 UTC +00:00,
          },
        imgUrl: './bikes.png'
        organizerId: 2,
        ticketId: 2,
      },
    },

    tickets: {
      1: {
        id: 1,
        eventId: 1,
        attendeeId: [1,2,3],
        capacity: 150,
        price: 22.09,
      },

      2: {
        id: 2,
        eventId: 2,
        attendeeId: [2,3],
        capacity: 20,
        price: 44.07,
      },
    },

    likes: {
      1: {
          id: 1,
          eventId: 1,
          userId: [1,2],
      },

      2: {
          id: 2,
          eventId: 2,
          userId: [1,3],
      },
    },

    categories: {
      1: {
          id: 1,
          category: 'Dance',
          eventId: [1],
      },

      2: {
          id: 2,
          category: 'Outdoors',
          eventId: [2],
      },
    },

  },
  ui: {
    loading: true/false,
    shoppingCartModal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Must include image", "Invalid dates", "Invalid location"],
  },
  session: { currentUserId: 1 }
}
```