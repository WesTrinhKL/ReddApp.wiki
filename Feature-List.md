# Features MVP

## Hosting on Heroku
* application should be able to be deployed and serviceable through Heroku

## Sign up / Login / User Authentication 
* users can sign up with a username and password 
* usernames will have to be unique (validations to ensure this)
* login using username and password through authentication service

## Authorization
* ### features that are only available once the user logs in:
  * edit profile
  * make/update/delete post
  * like a post
  * comment on post
  * view feed
  * follow a user
* DEMO user
  * feature to allow user to test website functionality without having to sign up
  * limited authorization to certain features

## Posts 
* logged in users can create post
* logged in and not logged in users can view post
* logged in users can edit post
* logged in users can delete post

* all users can...
  * view other users post(s)
  * view global posts

## Comments 
* for posts comments, logged in users can...
  * create comment
  * read comment
  * delete comment
* all users can...
  * view a post comments
 
## Likes 
* for liking a post, logged in users can...)
  * create like on post
  * unlike a post (delete)
* all users can...
  * view likes on a post

## Follow a user
* logged in users can follow a user
* add relationship to user maybe through joins table (many to many)

## User feed (home page)
* when logged in, user will be able to see:
  * posts for people you follow (follow tab)
  * all posts (main global feed tab)

## README
* Brief explanation of what the app is and does.
* How to start development environment
* Technologies used
* Link to live site
* Link to Wiki docs
* Discussion of two features that show off the team's technical abilities
* Discussion of both challenges faced and the way the team solved them
* Code snippets to highlight the best code

## Bonus
* display/edit profile
  * logged users have the ability to make small changes(add social links, about me, etc.)
* change visibility of post
  * logged in users can who are allowed to see their posts (followers, public, private)
* create a poll (in a post)
  * logged in users can create a post with a poll feature to have others to vote

