```js
{
  entities: {

    users: {
      1: {
        id: 1,
        first_name: 'Antonio',
        last_name: 'Thorne',
        email: "athorne@example.com",
      },

      2: {
        id: 2,
        first_name: 'Elizabeth',
        last_name: 'Suarez'
        email: "esuarez@example.com",
      },

      3: {
        id: 3,
        first_name: 'Kayode',
        last_name: 'Simmons'
        email: "ksimmons@example.com",
      },
    },

    events: {
      1: {
        id: 1,
        title: "Salsa Mania Social"
        address: {
          street: "211 W 32nd Street",
          lat_location: -32.54,
          lng_location: 45.32
          },
        dates: {
          start_datetime: Sat, 02 Dec 2022 20:00:00.000000000 UTC +00:00,
          end_datetime:   Sun, 03 Dec 2022 02:00:00.000000000 UTC +00:00,
          },
        img_url: './social.png'
        organizer_id: 3,
        ticket_id: 1,    
      },
      2: {
        id: 1,
        title: "Brooklyn Bike Tour"
        address: {
          street: "73 W James Street",
          lat_location: -31.54,
          lng_location: 45.32
          },
        dates: {
          start_datetime: Sun, 08 Dec 2022 08:00:00.000000000 UTC +00:00,
          end_datetime:   Sun, 08 Dec 2022 11:00:00.000000000 UTC +00:00,
          },
        img_url: './bikes.png'
        organizer_id: 2,
        ticket_id: 2,    
      },

tickets: {
      1: {
        id: 1,
        title: "Salsa Mania Social"
        address: {
          street: "211 W 32nd Street",
          lat_location: -32.54,
          lng_location: 45.32
          },
        dates: {
          start_datetime: Sat, 02 Dec 2022 20:00:00.000000000 UTC +00:00,
          end_datetime:   Sun, 03 Dec 2022 02:00:00.000000000 UTC +00:00,
          },
        img_url: './social.png'
        organizer_id: 3,
        ticket_id: 1,    
      },



 
      2: {
        id: 2,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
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
```