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
      * State: `session` & `entities.users`
    * `RecentlyPlayedContainer` + `RecentlyPlayed`
      * State: `session` & `entities.songs`
      * `RecentlyPlayedItems`
      
## Controls Bar
* Controls Bar
  * Components:
    * `CurrentSong`
      * State: `entities.songs`, `entities.artists` 
    * `SongProgress`
      * State: `entities.songs`
    * `PlayerControls`
    * `VolumeControls`

**Note**: All other components are rendered inside the Main Page.
## Browse
* `BrowseDisplay`
  * Route: `/#/browse/featured`
  * State: `entities.playlists`
  * Components: `PlaylistItem`
  * More routes and displays if time

## Search
* `SearchIndexContainer` + `SearchIndex`
  * Route: `/#/search` (implement `/#/search/recent` if time)
  * State: 
    * `entities.songs`
    * `entities.artists`
    * `entities.users`
    * `entities.playlists` 
    * `entities.albums`
  * Components: 
    * `SearchBar
    * `NavBar`
    * `SearchIndexContainer` + `SearchIndex`
      * State: 
        * `entities.songs`
        * `entities.artists`
        * `entities.users`
        * `entities.playlists` 
        * `entities.albums`
      * `SearchIndexItem

