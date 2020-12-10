Finish this after you make the wireframes in Figma. It will be much easier. 

## Frontend Routes 

Our components are organized as follows: 
* `Root` 
  * `App` 
    * (main component goes here)

The following routes are defined in `App`, and will render the main component.
* `/`
  * `NavBar`
  * `Home` 
    * `PostIndex`
      * `PostIndexItem`
* `/login`
  * `SessionForm`
* `/join`
  * `SessionForm`
* `/users/:userId`
  * `NavBar`
  * `Profile`
  * `PostIndex`
      * `PostIndexItem`
  * `Footer`
* `/clubs`
  * `NavBar`
  * `ClubIndex`
      * `ClubIndexItem`
  * `Footer`
* `/clubs/:clubId`
  * `NavBar`
  * `PostIndex`
      * `PostIndexItem`
* `/new`
  * `NavBar`
  * `PostForm`
* `/edit`
  * `NavBar`
  * `PostForm`
* `/Posts/:PostId`
  * `NavBar`
  * `PostShow`

