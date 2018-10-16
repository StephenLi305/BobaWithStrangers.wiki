```js
{
  entities: {
    user: {
      1: {
        id: 1,
        name: "Tiffani Pak"
        email: "tpak@gmail.com",
        bio:"",
        image_url:""
      },
      2: {
        id: 2,
        name: "David Webz",
        email: "dWebz@gmail.com",
        bio:"",
        image_url:""
      },

      3: {
        id: 3,
        name: "Stephen Li",
        email: "SLi@gmail.com",
        bio:"",
        image_url:""
      },
    }
    event: {
      3: {
        id: 3,
        host_id: 1,
        shop_id: 5,
        date: "10/31/2018",
        time: "7:00PM",
        max_cap:"5"
      },
    }

    guests_table_id: {
      4: {
        id: 4,
        guest_id: 2,
        event_id: 3,
      },

      5: {
        id: 5,
        guest_id: 3,
        event_id: 3,
      },
    }

    shop: {
      5: {
        id: 5,
        boba_shop_name: "Bobaba Guys",
        address: "825 Battery Street, San Francisco, 94123"
        city: "San Francisco"
      },
    }
  },

  ui: {
    join event: onclick
    dashboard: current users scheduled events
  },

  errors: {
    login: ["Incorrect username/password combination"],
    event seats: ["This event is FULL.Sorry!"]

  },
  session: { currentUserId: 1 }
}
```
