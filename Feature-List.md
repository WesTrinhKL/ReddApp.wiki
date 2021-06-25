# Features MVP

## Hosting on Heroku
* Our application will be able to be deployed and will be serviceable through Heroku.

## Sign up / Login / User Authentication 
* Our application's users will be able to sign up with a username and password.
* Usernames will be unique, meaning no one else can have the same username (validations are set in place to ensure this).
* Users will login using their username and password through an authentication service.

## Authorization
* Features that are only available once the user logs in:
  * Editing their profile.
  * Make, update and delete posts.
  * Like a post.
  * Comment on post
  * View feed.
  * Follow a user.
* DEMO user
  * This feature to allow a new user to test the website functionality without having to sign up.
  * The demo user will have limited authorization to certain features.

## Posts 
* Logged in users
  * Can create, edit and delete posts.
* Users that are not logged in
  * Can view posts and view users profile pages.
* All users can
  * View other users post(s).
  * View global posts.

## Comments 
* Logged in users
  * Can create, read, and delete comments.
* All users can
  * View a post's comment.
 
## Likes 
* For liking a post, logged in users can do the following
  * Create a like on a post.
  * Unlike a post (delete).
* All users can view likes on a post.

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

