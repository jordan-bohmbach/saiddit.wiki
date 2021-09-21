## /
### This page displays the most popular posts page if the user is not logged in. Otherwise it displays a curated post feed
  * GET /

## /login
### This page displays the login form
  * GET /login

## /sign-up
### This page displays the sign up form
  * GET /sign-up

## /users/:userId
### This page displays information about the signed in user
  * GET /users/:userId

## /s/:saidditName
### This page displays the most popular posts of a specific topic
  * GET /s/:saidditName

## /s/:saidditName/posts/:postId
### This page displays a specific post on a sub saiddit along with comments that are associate with it
  * GET /g/:saidditName/posts/:postId