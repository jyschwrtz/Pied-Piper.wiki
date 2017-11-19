# React Component Hierarchy

## Functional Component Hierarchy
* Root
  * App
    * Side Bar
    * Main Content
    * Controls Bar (footer)

## Side Bar
* `SideBarContainer` + `SideBar`
  * State: `session`
  * Components:
    * `Search`
    * `SideBarNavContainer` + `SideBarNav`
      * State: `session`
    * `RecentlyPlayedContainer` + `RecentlyPlayed`
      * State: `session` + `entities.songs`
      * `RecentlyPlayedItems`
      
## Controls Bar
* Controls Bar
  * Components:
    * `CurrentSong` 