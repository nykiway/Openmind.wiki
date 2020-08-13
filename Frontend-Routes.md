## Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes defined in `App`, will render components between `NavBar` and `Footer`.

General:

* `/`
  * `Splash` (landing page)
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

Discover:

* `/discover`
  * `MeditationIndex`
    * `MeditationIndexItem`

Users:

* `/users/:userId`
  * `Profile` - Profile image, stats, link to lists
  * `ListIndex` - Users lists
    * `ListIndexItem`

Lists:

* `/lists/new`
  * `ListForm`
* `/lists/:listId`
  * `ListShow`
* `/lists/:listId/edit`
  * `ListForm`