# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users

* A user can sign in to use the website's features

  * `POST /api/login`

* A user can sign up to be able to use the website's features

  * `POST /api/signup`

## Order Online

* A customer can add items, edit, and delete in cart and checkout
 * `POST /api/order`
 * `PUT /api/order`
 * `DEL /api/order`

## Review

* A customer can leave, edit, and delete a review
 * `POST /api/review`
 * `PUT /api/review`
 * `DEL /api/review`


## Search

* A customer can search the menu and add items to cart
 * `PUT /api/order`

## Reservation

* A customer can reserve a table with a date & time and select table capacity
 * `POST /api/reservation`
