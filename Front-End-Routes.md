# user-facing routes

## `/login`
 ## **Log in page**
 This page displays a log in form.
 * `GET /login`
 * `POST /login`

## Sign up / Login / User Authentication 
* users can sign up with a username and password 
* usernames will have to be unique (validations to ensure this)
* login using username and password through authentication service

## Authorization
* features that are only available once the user logs in:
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