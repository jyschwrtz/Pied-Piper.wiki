# React Component Hierarchy

## Functional Component Hierarchy
* Root
  * App
    * Side Bar
    * Main Page
    * Controls Bar (footer)

## Side Bar
* `SideBarContainer` + `SideBar`
  * State: `session`
  * Components:
    * `SideBarNavContainer` + `SideBarNav`
      * State: `session` & `users`
    * `RecentlyPlayedContainer` + `RecentlyPlayed`
      * State: `session` & `songs`
      * `RecentlyPlayedItems`
      
## Controls Bar
* Controls Bar
  * Components:
    * `CurrentSong`
      * State: `song`, `artists` 
    * `SongProgress`
      * State: `song`
    * `PlayerControls`
    * `VolumeControls`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` + `/#/signup`
  * State: `errors.login`

**Note**: All other components are rendered inside the Main Page.
## Browse
* `BrowseDisplay`
  * Route: `/#/browse/featured`
  * State: `playlists`
  * Components: `PlaylistItem`
  * More routes and displays if time

## Search
* `SearchIndexContainer` + `SearchIndex`
  * Route: `/#/search` (implement `/#/search/recent` if time)
  * State: 
    * `songs`
    * `artists`
    * `users`
    * `playlists` 
    * `albums`
  * Components: 
    * `SearchBar
    * `NavBar`
    * `SearchIndexContainer` + `SearchIndex`
      * State: 
        * `songs`
        * `artists`
        * `users`
        * `playlists` 
        * `albums`
      * `SearchIndexItem

## Your Music
* `Playlists`
  * Route: `/#/collection/playlists`
  * State: `playlists`

* `songs`
  * Route: `/#/collection/songs`
  * State: `songs`

* `Albums`
  * Route: `/#/collection/albums`
  * State: `albums`

* `Artists`
  * Route: `/#/collection/artists`
  * State: `artists`