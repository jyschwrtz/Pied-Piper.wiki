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
    * `RecentlyPlayed`
      * `RecentlyPlayedItems`
      

## Controls Bar
* Controls Bar
  * Components:
    * `CurrentSong` 