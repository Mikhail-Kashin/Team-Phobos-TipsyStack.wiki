# API-Routes
***
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
***
## Cocktail-As
***
* A registered user may delete one of their own Cocktail-As, removing it from the list of visible Cocktial-As without causing a refresh or redirect.
 *  `DELETE /api/Cocktail-A/:id`
***
## Votes
***
* A registered user can upvote or downvote Cocktail-As, as well as delete their upvote/downvote, with visual confirmation, without causing a refresh or redirect.
    ** `POST /api/Cocktail-A/:id/votes`
    ** `DELETE /api/Cocktail-A/:id/votes`