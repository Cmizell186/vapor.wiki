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

### Viewing Game Listings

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
