# HTML
* GET / StaticPagesController#root
# API Endpoints
## users
* POST /api/users - sign up
## session
* POST /api/session - log in
* DELETE /api/session - log out
## Movies
* GET /api/users - returns the movie information for index movie page
* GET /api/movies/:id - returns movie
## Liked Movies
* GET /api/users/:user_id/likes - Shows user liked movies
* POST /api/users/:movie_id/likes - like a movie
* DELETE /api/users/:movie_id/likes - unlikes a movie
