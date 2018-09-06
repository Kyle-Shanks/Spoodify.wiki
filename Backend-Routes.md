# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - Returns the user information of playlists, saves, follows, and friends
* `POST /api/users` - Sign up

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `artists`
* `GET /api/artists` - Get all artists (filtered for user)
* `GET /api/artists/:artist_id` - Get specified artist information

### `albums`
* `GET /api/albums` - Get all albums (filtered for user or artist)
* `GET /api/albums/:album_id` - Get specified album information

### `tracks`
* `GET /api/tracks` - Get all tracks (filtered for user, artist, album, or playlist)
* `GET /api/tracks/:track_id` - Get specified track information

### `playlists`
* `GET /api/playlists` - Get all playlists (filtered for user)
* `GET /api/playlists/:playlist_id` - Get specified playlist information
* `POST /api/playlists/:playlist_id` - Create new playlist
* `PATCH /api/playlists/:playlist_id` - Update playlist information
* `DELETE /api/playlists/:playlist_id` - Delete a playlist

### `playlist-tracks`
* `POST /api/playlist-tracks` - Add track to playlist
* `DELETE /api/playlist-tracks/:playlist_track_id` - Remove track from playlist

### `saves`
* `POST /api/saves` - Create a save for a track/album
* `DELETE /api/saves/:save_id` - Remove a save for a track/album

### `follows`
* `POST /api/follows` - Create a follow for an artist/playlist
* `DELETE /api/follows/:follow_id` - Remove a follow for an artist/playlist

### `friends`
* `POST /api/friends` - Create a new friend connection between two users
* `DELETE /api/friends/:friend_id` - Delete a friend connection