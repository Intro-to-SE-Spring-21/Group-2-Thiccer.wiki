# User Story #1: Post a Tweet

### Story Points: 5

### Priority: HIGH

### Risk: MODERATE

## Story:
As user, I want to post a tweet so that my followers can see it.
## Sub Story:
I would like to be able to type text into a text box and share it on the website.
I would like that to be viewable on the website. 

## Task Breakdown:
* Create a webpage where a user can create a post.
* Store post on a database.


***
 
 

# User Story #2: Like a tweet
### Story Points: 5
### Priority: HIGH
### Risk: MODERATE

## Story:
As user, I would like to like my followers' tweets and for my followers to like my tweets.
## Sub Story:
I would like to be able to like a posts.
I would like to be able to have my posts liked.
I would like to be able to view my liked posts.
I would like to be able to see who liked my posts.

## Task Breakdown:
* Add a button on post containers to allow users to like.
* Likening will add that users uid to the liked column on the database for the post.
* Display Number of likes.

***

# User Story #3: Follow a User
### Story Points: 3
### Priority: HIGH
### Risk: MODERATE

## Story:
As user, I would like to follow other users and for other users to follow me.
## Sub Story:
I would like to be able to follow / unfollow a user. 
I would like for my followers to be able to easily access my posts.
I would like to easily view peoples posts who I follow. 

## Task Breakdown:
* Add a button to a users post to follow that user.
* Following that user will add your UID to their Followers in the database.
* Following a user will add their UID to your followed in the database.

***

# User Story #4: Login 
### Story Points: 8
### Priority: HIGH
### Risk: HIGH

## Story:
As user, I would like to login to my account with a custom username and custom secure password.
## Sub Story:
I would like to be able to log in and have all my actions saved.
I would like to be able to log out. 

## Task Breakdown:
* Create a page for users to create an account. ( User name + password + password conformation) 
* Create a login page
* When a user creates an account add user in the database with a generated UID.
***

# User Story #5: Search
### Story Points: 5
### Priority: MODERATE
### Risk: MODERATE

## Story:
As a user, I would like to be able to search for posts and other users.
## Sub Story:
I would like to have a easy to access search box that shows suggestions. 

## Task Breakdown:
* add a search bar
* allow users to type something in and preform sql query based on input.

***

# User Story #6: Recommended Posts
### Story Points: 3
### Priority: LOW
### Risk: MODERATE

## Story:
As user, I would like posts to be on my homepage from people that follow.
## Sub Story:
I would like to be able to see posts that would interest me on my home page. 
I would like to be able to hide posts of a user from showing up automatically.

## Task Breakdown:
* Create an algorithm that will show users recent post to those they follow.
* Show posts of people they also follow
* Have a button to hide posts from a user.