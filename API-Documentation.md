# API-Routes
***
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
***
## Votes
***
* A registered user can upvote or downvote Cocktail-As, as well as update their upvote/downvote, with visual confirmation, without causing a refresh or redirect.
   * `PATCH /CocktailAs/:id/upvote`
   * `PATCH /CocktailAs/:id/downvote`
