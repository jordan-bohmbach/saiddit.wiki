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

## Subsaiddits
### Create Subsaiddits
* As a logged in user, I want to be able to create a new subsaiddit about a topic that i'm interested in
  * When i'm on the `/home` page
    * I see a list of subsaiddits that other users have created
      * So that I can easily create my own for a topic if it doesn't already exist

### View (Read) your sub subsaiddit
* As a logged in user, I want to be able to easily see my subsaiddit and posts that relate to them
  * When i'm on the `/home` page
    * I see a list of sub subsaiddits that i am subscribed to or that I own
      * So that I can easily browse through posts of topics that I am interested in

### Update details about the subsaiddit if you own in it
* As a logged in user, I want to be able to easily update meta data about the subsaiddits that I have created
  * When i'm on the `/home` page
    * I see a list of my subsaiddits
      * So that I can easily see if there is a description or rule that should change and load a form to change it

### Delete a subsaiddit and all associated posts
* As a logged in user, I want to be able to delete my subsaiddit if i'm no longer interested in the topic
  * When i'm on the `/home` page
    * I see a list of my sub subsaiddits
      * So that I can easily delete a subsaiddit that I don't use/want anymore

## Posts
* As a logged in user I can create a post on a subsaiddit that i'm interested in
  * When i'm on the `/g/:topic` page
    * I can fill out a new post form
      * So that I can easily add a post to that topic

* As either a logged in or unregistered user I can view Posts that have been made in subsaiddits
  * When i'm on the `/g/:topic` page
    * I see posts that relate to the subsaiddit that i'm looking at
      * So that I can read about topics that i'm interested in

* As a logged in user I can update a post that I have made
  * When i'm on the `/g/:topic` page
    * I can see posts that I have made with an edit button next to them
      * So that I can easily adjust my post if I have changed my opinion

* As a logged in user I can delete a post that I have made
  * When i'm on the `/s/:topic` page
    * I can see posts that I have made with an delete button next to them
      * So that I can easily get rid of my post if I don't want it to be there anymore


## Comments
* As a logged in user I can create a comment on a post that i'm interested in
  * When i'm on the `/s/:topic/posts/:postId` page
    * I can fill out a new comment form
      * So that I can easily comment on a post

* As either a logged in or unregistered user I can view comments that have been made on all posts
  * When i'm on the `/s/:topic/posts/:postId` page
    * I see comments that relate to a post that i'm interested in 
      * So that I can see what other users have to say about a topic

* As a logged in user I can update a comment that I have made
  * When i'm on the `/s/:topic/posts/:postId` page
    * I can see comments that I have made with an edit button next to them
      * So that I can easily adjust my comments if I have changed my opinion

* As a logged in user I can delete a comment that I have made
  * When i'm on the `/s/:topic/posts/:postId` page
    * I can see comments that I have made with an delete button next to them
      * So that I can easily get rid of my comment if I don't want it to be there anymore

## Votes
* As a logged in user I can vote on posts and comments that I have opinions about
  * When i'm on the `/s/:topic/posts/:postId` page
    * I can upvote or downvote a post or a comment on that post
      * So that I can easily express my opinions about any information on the website

* As either a logged in or unregistered user I can view a count of upvotes or downvotes on any content
  * When i'm on the `/s/:topic/posts/:postId` page
    * I see a running total of the amount of upvotes that content has received
      * So that I can see the general popularity of content

* As a logged in user I can update an upvote or downvote that I've made
  * When i'm on the `/s/:topic/posts/:postId` page
    * I can see my vote and change it up or down
      * So that I can express myself if my opinion has changed

* As a logged in user I can delete a an upvote or downvote that I've made
  * When i'm on the `/s/:topic/posts/:postId` page
    * I can see my vote and can remove it
      * So that I can be neutral about content with neither an upvote nor a downvote

## Post Search
* As either a logged in or unregistered user I can search for posts by keyword
  * When i'm on the `/home` page
    * I can search through all the posts on the site and all the topics
      * So that I can find posts and subsaiddits that are interesting to me
