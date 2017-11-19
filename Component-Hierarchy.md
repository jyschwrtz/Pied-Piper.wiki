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
* featured
  * Route: /#/browse/featured
  * State:

