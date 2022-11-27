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
      11: {
        id: 11,
        username: "blue_macaw",       
      },
      25: {
        id: 25,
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