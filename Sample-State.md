# Sample State

```javascript
{
  entities: {
    artists: {
      18: {
        id: 18,
        name: "Slacker",
        description: "",
        imageUrl: "https://f4.bcbits.com/img/0010600522_10.jpg"
      },
      45: {
        id: 45,
        name: "Anderson .Paak",
        description: "Anderson Paak is an American rapper, singer, songwriter, drummer and record producer from Oxnard, California.",
        imageUrl: "https://www.rollingstone.com/wp-content/uploads/2018/08/1319_FOB_Mix_Anderson_Paak_A.jpg?crop=900:600&width=440"
      },
      301: {
        id: 301,
        name: "Louis Cole",
        description: "Louis Cole is a music maker from Los Angeles, California. People describe his sound as searing.",
        imageUrl: "https://f4.bcbits.com/img/a2455484207_10.jpg"
      },
    },
    albums: {
      123: {
        id: 123,
        title: "Malibu",
        artistId: 45,
        year: 2016,
        imageUrl: "https://images-na.ssl-images-amazon.com/images/I/61zSJwRD20L._SY355_.jpg",
        songIds: [55,852,286,...]
      },
      118: {
        id: 118,
        title: "OP-1",
        artistId: 18,
        year: 2017,
        imageUrl: "https://f4.bcbits.com/img/a0409356304_10.jpg",
        songIds: [425,215,105,...]
      },
    },
    tracks: {
      286: {
        id: 286,
        title: "Come Down",
        albumId: 123,
        url: "https://www.youtube.com/watch?v=-OqrcUvrbRY"
      },
      215: {
        id: 215,
        title: "Daydream",
        albumId: 118,
        url: "https://www.youtube.com/watch?v=KrLiXHIeZ2c&t=11s"
      },
      922: {
        id: 922,
        title: "Vanyll",
        albumId: 373,
        url: "https://www.youtube.com/watch?v=Iiqh43ptlX0"
      }
    },
    playlists: {
      521: {
        id: 521,
        title: "Code Jams 2017",
        userId: 44,
        songIds: [925,64,417,...]
      },
      7: {
        id: 7,
        title: "Weekend Bangerz",
        userId: 11,
        songIds: [25,641,851,...]
      },
    },
    users: {
      44: {
        id: 44,
        username: "Discount Autumn",
        savedTrackIds: [1,32,909,...],
        savedAlbumIds: [17,642,596,...],
        followedArtistIds: [18,301,247,...],
        followedPlaylistIds: [71,521,33,...],
        friendIds: [88,92,59,...],
        imgUrl: "https://newengland.com/wp-content/uploads/old-fashioned-baked-beans-recipe.jpg"
      },
      88: {
        id: 88,
        username: "PizzaMan555",
        savedTrackIds: [162,332,959,...],
        savedAlbumIds: [458,86,68,...],
        followedArtistIds: [158,86,793,...],
        followedPlaylistIds: [731,53,965,...],
        friendIds: [44,12,59,...],
        imgUrl: "http://www.lequzhai.com/data/out/54/644970.jpg"
      }
    }
  },
  ui: {
    loading: true/false,
    player: {
      currentTrack: {
        title: "Hollywood (feat. Snoop Dogg & Jamie Principle)",
        artist: "Gorillaz",
        album: "The Now Now",
        artwork_url: "https://pbs.twimg.com/profile_images/1002222015263232001/9H7qB_I-_400x400.jpg",
        source: "https://(...link here...).mp3"
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { 
    currentUserId: 420 
  }
}
```