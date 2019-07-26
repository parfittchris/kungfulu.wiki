
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer


The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /feed
  * MoviesIndex
* MovieIndexItem
  * /movies/:movieId
* /users/:userId
  * ProfileComponent
  * LikedMovies
