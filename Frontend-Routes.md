# Frontend Routes

My components are organized as follows:

* `Root`
  * `App`
    * `SideBar` (Navigation)
    * Main Content Component
    * `Footer` (Music Player)

The following routes, defined in `App`, will render components to the right of the `SideBar` and above the `Footer`:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

### `Search`
* `/search/.../:searchTerm`
  * `SearchComponent`
  * `SearchResultsComponent`
    * `SearchNavComponent`
* `/search/results/:searchTerm`
  * (All Other Components)
* `/search/artists/:searchTerm`
  * `ArtistIndex`
    * `ArtistIndexItem`
* `/search/albums/:searchTerm`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/search/tracks/:searchTerm`
  * `TrackIndex`
    * `TrackIndexItem`
* `/search/playlists/:searchTerm`
  * `PlaylistIndex`
    * `PlaylistIndexItem`

### `Browse`
* `/browse`
  * `BrowseNavComponent`
  * (Browse Components)

### `users`
* `/users/:userId`
  * `UserProfileComponent`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/user/:userId/playlists/:playlistId`
  * `PlaylistShow`
  * `TrackIndex`
    * `TrackIndexItem`

### `albums`
* `/albums/:albumId`
  * `AlbumShow`
  * `TrackIndex`
    * `TrackIndexItem`

### `artists`
* `/artists/:artistId`
  * `ArtistProfileComponent`
  * `AlbumIndex`
    * `AlbumIndexItem`
  * `TrackIndex`
    * `TrackIndexItem`
* `/artists/:artistId/about`
  * `ArtistInfoComponent`

### `Collection`
* `/collection/...`
  * `CollectionNavComponent`
* `/collection/playlists`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/collection/playlists/new`
  * `PlaylistForm`
* `/collection/tracks`
  * `TrackIndex`
    * `TrackIndexItem`
* `/collection/albums`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/collection/artists`
  * `ArtistIndex`
    * `ArtistIndexItem`