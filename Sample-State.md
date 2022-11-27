```js
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: 'Antonio',
        last_name: 'Thorne',
        email: "athorne@example.com"
        title: "bluebirds like blueberries",
        body: "bluebirds like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        first_name: 'Elizabeth',
        last_name: 'Suarez'
        email: "esuarez@example.com"
        body: "bluebirds also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        first_name: 'Kayode',
        last_name: 'Simmons'
        email: "ksimmons@example.com"
        body: "bluebirds also like blue potatoes",
        authorId: 25,
      },
    },
    events: {
      1: {
        id: 1,
        title: "Salsa Mania Social"
        address: "211 W 32nd Street",
        lat_location: -32.54,
        lng_location: 45.32,
        start_datetime: Sat, 02 Dec 2022 20:00:00.000000000 UTC +00:00,
        end_datetime:   Sun, 03 Dec 2022 02:00:00.000000000 UTC +00:00,
        img_url: 
        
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