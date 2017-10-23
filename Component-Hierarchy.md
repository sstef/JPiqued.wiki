# React Component Heirarchy
  
## Functional Component Hierarchy
  
* `Root`
  * `App`
      * `NavBar`
          * `SearchBar`
      * `MainPage`
      * `Footer`
  
## NavBar
  
* `NavBar`
  * Components:
      * `SearchBar`
          * `UserSearchIndexContainer` + `UserSearchIndex`
          * Route: `/#/?=`
          * State: `ui`
      * `SessionButtonsContainer` + `SessionButtons`
          * State: `session`
  
## Pins
  
* `PinIndexContainer` + `PinIndex`
  * State: `pins`, `users`
  * Components:
      * `PinIndexItem`
          * State: `pins[:id]`, `users[:id]`, `ui`
          * `PinShowContainer` + `PinShow`
              * Route: `/#/pins/:pinId`
              * State: `pins[:id]`
      * `SessionButtonsContainer` + `SessionButtons`
          * State: `session`
      * `PinFormContainer` + `PinForm`
          * State: `errors.pinForm`
* `UserIndexContainer` + `BoardIndex`
  * Route: `/#/users/:userId`
  * State: `boards`, `users`
  * Components:
      * `BoardIndexItem`
          * State: `boards[:id]`, `users[:id]`, `ui`
      * `UserIndexItem`
      * `BoardFormContainer` + `BoardForm`
          * Route: `/#/boards/new`
          * State: `errors.boardForm`
* `BoardShowContainer` + `BoardShow`
  * Route: `/#/board/:boardId`
  * State: `boards[:id]`, `pins[:id]`
  * Components:
      * `BoardIndexItem`
          * `PinShowContainer` + `PinShow`
              * Route: `/#/pins/:pinId`
              * State: `pins[:id]`
  
## Session
  
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`