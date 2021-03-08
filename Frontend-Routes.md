# User-facing routes

## `/users`
***
### Log in page
This page displays a log in form.

   * `GET /users/login`
   * `POST /users/login`
***
## `/signup`
***
This page displays a signup form.
   * `GET users/signup`
   * `POST users/signup`
***
## `/Cocktail-Qs`
***
This page shows a selection of the most recent Cocktail-Qs.
   * `GET /Cocktail-Qs`
   * `POST /Cocktail-Qs`
***
## `/Cocktail-Q/:id`
***
This page shows a specific Cocktail-Q and its associated Cocktail-As. It will also display a navigation bar with login and search features. On this page a registered user can create, update, delete and vote on Cocktail-As. A registered user can update and delete their own Cocktail-Qs. 
  * `GET /Cocktail-Q/:id`
  * `DELETE /Cocktail-Q/:id`
  * `PUT /Cocktail-Q/:id`
  * `POST /Cocktail-Q/:id/Cocktail-A`
  * `DELETE /Cocktail-Q/:id/Cocktail-A/:id`
  * `PUT /Cocktail-Q/:id/Cocktail-A/:id`
  * `POST /Cocktail-Q/:id/Cocktail-A/:id/vote`
  * `DELETE Cocktail-Q/:id/Cocktail-A/:id/vote`
***


