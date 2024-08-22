
# User Stories

## Users
### Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the lob-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to a page displaying recent 

## Profile Page
### /profile/:username
(if signed in user)
* Shows profile picture, username, and two sections: recently updated collection previews and recently saved locations.

### /profile/:username/saved
* Shows all saved places with deleting, sorting and filtering capabilities.
  * I can sort by recency, location, or scope (Local, Global, Sky)
  * I can filter by date or favorited locations

### /profile/:username/history
* Shows all places visited with deleting, sorting and filtering capabilities.
  * I can sort and filter by recency, location, or scope (Local, Global, Sky)
  * I can filter by date or favorited locations

### /profile/:username/settings
* Shows all available application settings

## Collections
### /collections
* Shows all collections
  * I can sort by recency and search for a title

### /collections/:collectionId
* Shows details for a collection
  * I can create, edit or delete collections
  * I can sort and filter by recency, continent, country or scope (Local, Global, Sky)

## Recommendations
As a logged-in user, I want to receive recommendations based on my saved locations, favorites and preferences. 

In Local and Global modes:
* I can receive suggestions for places to visit based on my history and favorite locations.

In Sky mode:
* I can receive recommendations for ideal stargazing times and locations.

