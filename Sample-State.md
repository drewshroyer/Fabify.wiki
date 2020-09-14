```
{
  entities: {
    songs: {
      1: {
        id: 1,
        name: "Midnight Sky",
        album_id: 11,
        artist_id: 12,
      },
      2: {
        id: 2,
        name: "Heart To Break",
        album_id: 12,
        artist_id: 46,
      },
      3: {
        id: 3,
        name: "My My My!",
        album_id: 10,
        artist_id: 10,
      },
    },
    albums: {
      1: {
        id: 1,
        name: "Midnight Sky",
        artist_id: 12,
      },
      2: {
        id: 2,
        name: "Sweet Spot",
        artist_id: 46,
      },
      3: {
        id: 3,
        name: "Bloom",
        artist_id: 10,
      },
    },
    playlists: {
      1: {
        id: 1,
        name: "Drew's Summer Jams",
        artist_id: 12,
      },
      2: {
        id: 2,
        name: "fall vibes",
        author_id: 11,
      },
    },
    artists: {
      12: {
        id: 12,
        name: "Miley Cyrus",
      },
      10: {
        id: 10,
        name: "Troye Sivan",
      },
    },
    users: {
      11: {
        id: 11,
        username: "drewshroyer",
        email: @drewshroyer@gmail.com,
        gender: M,  
        birthdate: 10/10/1999,     
      },
      25: {
        id: 12,
        username: "dbs364",
        email: dbs364@nyu.edu,
        gender: M,  
        birthdate: 09/14/1994,    
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 46 }
}
```