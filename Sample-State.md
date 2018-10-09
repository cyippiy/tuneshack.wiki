# Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        band_name: "Backstreet Boys",
        description: "90s boyband",
        albums: [11, 25]
      }   
    },
    albums: {
      11: {
        id: 11,
        artist_id: "3",
        title: "Group Therapy",
        description: "Who doesn't want to be loved",
        songs: [45, 10, 3]
      }
    },
    song:{
      23: {
        id: 23,
        album_id: 42,
        title: "Friday",
        track_number: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    album_form: ["Album title cannot be blank"],
  },
  session: {
    current_user_id: 25
  }
}

```