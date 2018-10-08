# Frontend Routes

Frontend component layout:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`
The following routes, defined in App, will render components between NavBar and Footer.
* `/`
  * `splash`
* `/login`
  * `sessionform`
* `/signup`
  * `sessionform`
* `/feed`
  * `ArtistIndex`
    * `Album`
* `/search`
  * `ArtistIndex`
    * `AlbumIndex`
* `/artist/:artistId`
   * `ArtistShow`
     * `AlbumIndex`
* `album/new`
  * `AlbumForm`
* `album/edit`
  * `AlbumForm`
* `album/upload`
  * `SongForm`