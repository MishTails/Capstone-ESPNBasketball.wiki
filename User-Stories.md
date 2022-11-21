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
    * I can log out of my account and be redirected to a page displaying the dashboard.
      * So that I can easily log out to keep my information secure.


### League
* As a user, on the dashboard, I want to be able to create a league that holds various teams
  * I want to have full control over a variety of settings in the league to customize to play with friends.


### Team
* As a user, I want to be able to create and customize my own team with its logos.
  * I want to be able to show others in the league information to contact me when transactions are needed.


### Team Rosters
* As a user, I want to be able to have a team that I can add and drop players from 
  * I want to be able to field a roster that is reflective of an NBA roster.
  * I want to cleanly be able to change players between various positions when their game dates are upcoming.


### Player Search
* As a user, I want to be able to look up various players so that I can add them to my team.
  * I want to be able to see all of the player's stats so that I can make an informed decision on if I want to add them to my team

### Mock Draft (Future Feature maybe?)
* As a user, I want to be able to prepare for future drafts by drafting a roster against AIs picking players.
  * (Dev note: I will start out simple with just autopick esq functionalities, but then make the AI do different things based on different needs)
