```js

{
  entities: {
    events: {
      1: {
        id: 1,
        title: "The Greatest Event",
        address: "The Greatest Address",
        imageUrl: "https://news.nationalgeographic.com/content/dam/news/2015/03/hubble/hubble-01-pillars-of-creation-visible-light-1080v.jpg",
        description: "This is ACTUALLY the greatest description ever",
        ticketsAvailable: "1000",
        startDate: "2012-12-12 12:12:12",
        endDate: "3013-13-13 01:01:01",
        organizerId: "88"
      }
      2: {
        id: 2,
        title: "The 2nd Greatest Event",
        address: "The 2nd Greatest Address",
        imageUrl: "http://i.stack.imgur.com/8an4M.png",
        description: "probably the 2nd greatest event?",
        ticketsAvailable: "1000",
        startDate: "2018-01-01 00:00:00",
        endDate: "2018-01-01 01:00:00",
        organizerId: "88"
      }
    }

    tickets: {
      1: {
        id: 1,
        name: "general admission",
        price: 10.00,
        notes: null,
        eventId: 1
      }
      2: {
        id: 2,
        name: "VIP pass",
        price: 100.00,
        notes: null,
        eventId: 2
      }
    }
    categories: {
      4: {
        id: 4,
        name: "Music",
      }
      2: {
        id: 2,
        name: "ScienceTech",
      }
    }
    
    
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"]
  },
  session: {
    currentUser: {
      id: 777,
      username: "best_organizer77",
      email: "best_organizer77@email.com"
      bookmarks: [3, 5, 77],
      ticketPurchases: [23, 25]
    }
  }
}
```