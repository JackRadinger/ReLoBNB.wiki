# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Spots

* Upon rendering the /home page

  * `GET /spots` - Gets information on ALL spots
  * `GET /spots/:id` - Gets all information for a specific spot
  * `POST /spots/newImage/:id` - Posts a new images to the spot with the associated id
  * `POST /spots/new` - Posts a new spot

## Reviews

* A logged in user may add a Review to a Spot while on the Book page with visible confirmation without causing a refresh/redirect.

  * `POST /spots/:id/post/review` -Posts a new review to a spot
  * `Delete /spots/review/:id` -Deletes a review associated with the id
