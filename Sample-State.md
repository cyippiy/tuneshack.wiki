# Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        bandName: "Backstreet Boys",
        description: "90s boyband",
        albums: [11, 25]
      }   
    },
    albums: {
      11: {
        id: 11,
        artistId: "3",
        title: "Group Therapy",
        description: "Who doesn't want to be loved",
        songs: [45, 10, 3]
      }
    },
    song:{
      23: {
        id: 23,
        albumId: 42,
        title: "Friday",
        trackNumber: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    albumForm: ["Album title cannot be blank"],
  },
  session: {
    currentUserId: 25
  }
}

```