# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

## Order Online

### Adding items to cart

* As a customer, I want to look up each item, what ingredients are in them, and what their prices are.
 * When I'm on the menu page, I can click on the cart icon to add the item to the cart.
  * When I want to go checkout or edit my order, I can click on the cart icon in the Nav bar.
   * While in the cart, I can edit the quantity of each item I want to buy; this will automatically update the total price.
    * When I'm done, I can click on checkout and complete my order.

## Reviews

### Leaving a review

* As a logged in user, I can leave a review about the restaurant.
 * After I have left a review, I can edit my review if I change my mind about something by clicking the Edit button.
  * If I decide I don't want my review to be viewed anymore, I can click the Delete button to get rid of it.

## Search

### Searching the menu

* As a customer, I can search and filter the menu by input via the search bar on the Menu page.
 * Search results will show the name of the filtered item and its price.
  * I can then add an item to the cart by clicking on a search result

## Reservation

### Reserving a table

* As a logged in user, I can reserve a table by clicking the Reservation button in the Nav bar.
 * I then can choose what date and time to book my reservation, along with how many people.