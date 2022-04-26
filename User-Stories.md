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
    * I would like the website to log me in upon successful completion of the lob-up form.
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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Game Listings

### Create Game Listing

* As a logged in user, I want to be able to create a game listing.
  * When I'm on the `/new-game` page:
    * I can create and submit a new game.
      * So that I can make my game available to potential customers and other users.

### View/Read Game Listings

* As a logged in user, I want to be able to view a selection Game Listings.
  * When I'm on the `/` page:
    * I can view a sampling of featured games.
      * So that I can browse and view specific games in detail before I buy.

* As a logged in user, I want to be able to view a specific game listing and its associated Reviews
  * When I'm on the `/games/:id` page:
    * I can view the content of the game, as well as the associated Reviews
      * So that I can browse and research reviews on the game, and add my own thoughts if I have purchased the game

### Updating Game Listing

* As a logged in user, I want to be able to edit my Game Listing by clicking an Edit button associated with the Game Listing anywhere that the listing appears.
  * When I'm on the `/games`, `/games/:id`, or `/users/:id/games` pages:
    * I can click "Edit" to make permanent changes to Game Listing I have posted.
      * So that I can fix any errors or add features to my Game Listing.

### Deleting Game Listing

* As a logged in user, I want to be able to delete my Game Listing by clicking a Delete button associated with the Game Listing anywhere that the listing appears.
  * When I'm on the `/games`, `/games/:id`, or `/users/:id/games` pages:
    * I can click "Delete" to permanently delete a Game Listing I have submitted.
      * So that when I need to remove a game completely from the Vapor platform, I can.

***

## Reviews

### Read
* As a user or demo user, I can navigate to a Game Listing where I can view a sampling of associated user Reviews.
  * so that I can see the most recent Reviews for the game

Acceptance Criteria:

* There should be a nav link to login/signup page
* The list of Reviews should be easy to read and tell apart from one another

### Create
* As a logged in user, I can create a new Review for a game I have purchased
  * so that I can share my thoughts and experiences with a specific game
* As a guest user, I can only view Reviews

Acceptance Criteria:

* The form should clearly indicate what information is necessary
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly, I should be redirected to the Game Listing page

### Update
* As a logged in user, I can edit my Reviews
  * so that I can fix errors or update my thoughts on my experience with the specific game

Acceptance Criteria:

* There should be a edit on each Review (that the logged in user owns) to display an edit form for the post
* When submitted, an edited post should change without refreshing the page
* Form should be pre-filled with current post content
* If the form is submitted with invalid data, the form should re-render with error messages
  * Post must have at least one character
* If the form is submitted correctly, I should be redirected to Game Listing page

### Delete
* As a logged in user, I can delete my own Reviews
  * so that I can remove my own content if I prefer

Acceptance Criteria: 
* Reviews by the logged in user should display a delete button
* Confirm that user wants to delete
* Deleted posts should be removed from list without causing a refresh


***
## Add to Cart

### Add

* As a logged in user, I want to be able to add a specific game(s) to my shopping cart
  * When I'm on the `/games/:id` page:
    * I can click an "add to cart" button to add the game to my cart
      * So that I can see the game in my cart and decide whether or not to checkout

### Read/View Cart Contents

* As a logged in user, I want to be able to view the number and titles of the games in my cart.
  * When I'm on the `/cart` page:
    * I can view a list of all the games I have added to my cart.
      * So that I can have the choice to remove specific games in my cart or to checkout and purchase the game(s).

### Remove from Cart

* As a logged in user, I want to be able to click on a 'Remove' button to delete a game from my shopping cart
  * When I'm on the `/cart page:
    * I can click "Remove" to permanently delete a game from my cart
      * So that when I decide against buying a game and remove it, I can.

### Checkout from Cart
* As a logged in user, I want to be able to click on a 'Checkout' button to navigate to the checkout page and commit to purchasing the games in my shopping cart
  * When I'm on the `/checkout page:
    * I can submit required payment information in order to purchase the game and add it to my games library

Acceptance Criteria:

* The form should clearly indicate what information is necessary
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly, I should be redirected to a confirmation page and then my games library page



***

## Game Library

### Read/View Library
* As a user or demo user, I can navigate to my Game Library where I can view the number and the list of all the games that I have purchased

Acceptance Criteria:

* There should be a nav link to my Game Library page

### Delete
* As a logged in user, I can delete/remove the games I have purchased from my Game Library
  * so that I can remove my own content if I prefer

Acceptance Criteria: 
* Games owned by the logged in user should display a delete button
* Confirm that user wants to delete
* Deleted games should be removed from list without causing a refresh
