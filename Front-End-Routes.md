Frontend Routes
Our components are organized as follows:

* Root
  * App
  * NavBar
  * (main component goes here)
The routes, defined in App, will render components below NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm

* /browse
  * SetIndex
  * SetItem

* /sets/:setID
  * CardIndex

* /users/:userId
  * ProfileComponent
  * SetIndex

* /set/new
  * SetForm
* /set/:setId/edit
  * SetForm