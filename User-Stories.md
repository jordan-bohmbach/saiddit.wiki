## Users
  ### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
    - I can log out of my account and be redirected to a page displaying my Dashboard.
      - So that I can easily log out to keep my information secure.

## Sub gett-its
### Create Sub gett-its
* As a logged in user, I want to be able to create a new sub gett-it about a topic that i'm interested in
  * When i'm on the `/home` page
    * I see a list of sub gett-its that other users have created
      * So that I can easily create my own for a topic if it doesn't already exist

### View (Read) your sub gett-it
* As a logged in user, I want to be able to easily see my sub gett-it and posts that relate to them
  * When i'm on the `/home` page
    * I see a list of sub gett-its that i am subscribed to or that I own
      * So that I can easily browse through posts of topics that I am interested in

### Update details about the gett-it if you own in it
* As a logged in user, I want to be able to easily update meta data about the sub gett-its that I have created
  * When i'm on the `/home` page
    * I see a list of my sub gett-its
      * So that I can easily see if there is a description or rule that should change and load a form to change it

### Delete a sub gett-it and all associated posts
* As a logged in user, I want to be able to delete my sub gett-it if i'm no longer interested in the topic
  * When i'm on the `/home` page
    * I see a list of my sub gett-its
      * So that I can easily delete a sub gett-it that I don't use/want anymore

## Posts
* As a logged in user I can create a post on a sub gett-it that i'm interested in
  * When i'm on the `/g/:topic` page
    * I can fill out a new post form
      * So that I can easily add a post to that topic

* As either a logged in or unregistered user I can view Posts that have been made in sub gett-its
  * When i'm on the `/g/:topic` page
    * I see posts that relate to the sub gett-it that i'm looking at
      * So that I can read about topics that i'm interested in

* As a logged in user I can update a post that I have made
  * When i'm on the `/g/:topic` page
    * I can see posts that I have made with an edit button next to them
      * So that I can easily adjust my post if I have changed my opinion

* As a logged in user I can delete a post that I have made
  * When i'm on the `/g/:topic` page
    * I can see posts that I have made with an delete button next to them
      * So that I can easily get rid of my post if I don't want it to be there anymore


## Comments
* As a logged in user I can create a comment on a post that i'm interested in
  * When i'm on the `/g/:topic/posts/:postId` page
    * I can fill out a new comment form
      * So that I can easily comment on a post

* As either a logged in or unregistered user I can view comments that have been made on all posts
  * When i'm on the `/g/:topic/posts/:postId` page
    * I see comments that relate to a post that i'm interested in 
      * So that I can see what other users have to say about a topic

* As a logged in user I can update a comment that I have made
  * When i'm on the `/g/:topic/posts/:postId` page
    * I can see comments that I have made with an edit button next to them
      * So that I can easily adjust my comments if I have changed my opinion

* As a logged in user I can delete a comment that I have made
  * When i'm on the `/g/:topic/posts/:postId` page
    * I can see comments that I have made with an delete button next to them
      * So that I can easily get rid of my comment if I don't want it to be there anymore

## Votes
* As a logged in user I can vote on posts and comments that I have opinions about
  * When i'm on the `/g/:topic/posts/:postId` page
    * I can upvote or downvote a post or a comment on that post
      * So that I can easily express my opinions about any information on the website

* As either a logged in or unregistered user I can view a count of upvotes or downvotes on any content
  * When i'm on the `/g/:topic/posts/:postId` page
    * I see a running total of the amount of upvotes that content has received
      * So that I can see the general popularity of content

* As a logged in user I can update an upvote or downvote that I've made
  * When i'm on the `/g/:topic/posts/:postId` page
    * I can see my vote and change it up or down
      * So that I can express myself if my opinion has changed

* As a logged in user I can delete a an upvote or downvote that I've made
  * When i'm on the `/g/:topic/posts/:postId` page
    * I can see my vote and can remove it
      * So that I can be neutral about content with neither an upvote nor a downvote

## Post Search
* As either a logged in or unregistered user I can search for posts by keyword
  * When i'm on the `/home` page
    * I can search through all the posts on the site and all the topics
      * So that I can find posts and sub gett-its that are interesting to me

***Replace default README File***
**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 



***Replace default favicon File***
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 



***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.



***Create About Links on the Home Page***
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 



***Sign Up Functionality***
**User Story**
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 



***Login Functionality***
**User Story**
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 


***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



***Demo Login Functionality Complete***
**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



***Auth Styling Complete***
**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 


***Create sub-gett-its for particular topics***
**User Story**
As a User, I want to be able to create sub-gett-its for particular topics that i am interested in.
**Acceptance Criteria**
- [ ] Signed in user can has a link appear to create a new gett-it
- [ ] When clicking the button/link, the user has is prompted to fill out a form with the topic, a brief description, and forum rules.
- [ ] The user is redirected to the blank sub-gett-it if they successfully complete the creation form.
- [ ] The user is able to edit meta-data about sub-gett-its that they are the owner for such as the name, description, or rules.
- [ ] The user who owns the sub-gett-it is able to come back and delete it later if they are no longer interested.


***Create posts on a sub-gett-it***
**User Story**
As a User, I want to be able to make posts on sub-gett-its for topics that I am interested in
**Acceptance Criteria**
- [ ] Signed in user can has a link appear to create a new gett-it
- [ ] When clicking the button/link, the user has is prompted to fill out a form with the topic, a brief description, and forum rules.
- [ ] The user is redirected to the blank sub-gett-it if they successfully complete the creation form.
- [ ] The user is able to edit meta-data about sub-gett-its that they are the owner for such as the name, description, or rules.
- [ ] The user who owns the sub-gett-it is able to come back and delete it later if they are no longer interested.
