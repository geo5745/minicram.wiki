Frontend Routes

Components are organized as follows:

* Root
  * App
  * NavBar
  * (main component goes here)
The routes, defined in App, will render components below NavBar.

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
  * CardDetailComponent

* /users/:userId
  * ProfileComponent
  * SetIndex

* /sets/new
  * SetForm

* /sets/:setId/edit
  * SetForm

* /cards/:cardId/new
  * NewCardForm

* /cards/:cardId/edit
  * CardEditForm

* /answer/:answerId/new
  * NewAnswerForm

* /answer/:answerId/edit
  * AnswerEditForm