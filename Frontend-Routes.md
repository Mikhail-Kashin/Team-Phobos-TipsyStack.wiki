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
## `/CocktailQs`
***
This page shows a selection of the most recent Cocktail-Qs.
   * `GET /CocktailQs`
   * `GET /CocktailQs/new`
   * `POST /CocktailQs/new`
***
## `/CocktailQ/:id`
***
This page shows a specific Cocktail-Q and its associated Cocktail-As. It will also display a navigation bar with login and search features. On this page a registered user can create, update, delete and vote on Cocktail-As. A registered user can update and delete their own Cocktail-Qs. 
  * `GET /CocktailQs/:id`
  * `GET /CocktailQs/:id/edit`
  * `POST /CocktailQs/:id/edit`
  * `POST /CocktailQs/:id/delete`
  * `GET /CocktailQs/:id/CocktailAs`
  * `POST /CocktailQs/:id/CocktailAs`
  * `GET /CocktailQs/:id/CocktailAs/:id`
  * `POST /CocktailQs/:id/CocktailAs/:id`
  * `POST /CocktailQs/:id/CocktailAs/:id/delete`
***


