## Auth
* `GET /api/`
* `POST /api/login`
* `GET /api/logout`
* `POST /api/signup`
## Gett-its
* `GET api/subsaiddits` - Return a list of all sub gett-its
* `POST api/subsaiddits` - Create a new sub gett-it
* `PUT api/subsaiddits/:id` - Update a sub gett-it
* `DELETE api/subsaiddits/:id` - Delete a sub gett-it
## Posts
* `GET api/posts` - Return a list of all posts
* `POST api/posts` - Create a new post
* `PUT api/posts/:id` - Update a post including with an upvote or downvote
* `DELETE api/posts/:id` - Delete a post
## Comments
* `GET api/comments` - Return a list of all comments
* `POST api/comments` - Create a new comment
* `PUT api/comments/:id` - Update a comment including with an upvote or downvote
* `DELETE api/comments/:id` - Delete a comment
## Votes
* `GET api/votes` - Return a list of all votes
* `POST api/votes` - Create a new vote
* `PUT api/votes/:voteId` - Change your vote
* `Delete api/votes:voteId` - Delete your vote