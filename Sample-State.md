```js
{
  entities: {
    user: {
      11: {
        id: 11,
        name: "Tiffani Pak"
        email: "tiffanipak@gmail.com",
        host?: false,
        password_digest: "qwertyuiopasdfghjklzxcvbnm"
        session_token: "1234567890"
      },
    }
    event: {
      1: {
        id: 1,
        host_id: 11,
        shop_id: 4,
        seats: [2, 15],
        date: 10/31/2018,
        time: 7:00PM
      },
    }
    shop: {
      4: {
        id: 4,
        boba_shop_name: "Boba Guys",
        city: "San Francisco",
        state: "California"

      },
    }
  },

  ui: {
    loading: true/false
    join event: onclick
    dashboard: current user's scheduled events
  },

  errors: {
    login: ["Incorrect username/password combination"],
    event seats: ["This event is FULL.Sorry!"]

  },
  session: { currentUserId: 11 }
}
```