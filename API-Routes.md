# API Routes 

## CoolTracker
This route renders the landing page of the app. If the user is logged in, instead it will render the workouts completed by the user and its followed.

* **GET /**

## Auth/Session Users
Users can sign up, log in or log in as demo user.
* **GET /signup** get the sign up form.
* **POST /users** create a new user.
* **GET /login** get the log in form.
* **GET /session** restore session user.
* **POST /session** log in the user if the credentials are correct.
* **DELETE /session** log out the session's current user.


## User
Users can get information about themselves and other users in their corresponding user page.
* **GET /user/:id** >> get a list of all workouts recorded by the user of the corresponding id.

## Workouts
Users can get a list of workouts or details about a single workout.  
* **GET /workouts** >> get a list of all workouts recorded in the database.
* **GET /workout/:id** >> get all the details about a specific workout.
* **POST /workouts** >> create a new workout.
* **PUT /workout/:id** >> update details about a specific workout.
* **DELETE /workout/:id** >> delete a single workout and all its associated exercises.

## Exercises
Users can get a list of exercises or details about a single exercise.  
* **GET /exercises** >> get a list of all exercises recorded by the user.
* **GET /exercise/:id** >> get all the details about a specific exercise.
* **POST /exercise** >> create a new exercise.
* **PUT /workout/:id** >> update details about a single specific workout.
* **DELETE /workout/:id** >> delete a single workout and all its associated exercises.

## Exercises
Users can get a list of exercises or details about a single exercise.  
* **GET /exercises** >> get a list of all exercises recorded by the user.
* **GET /exercise/:id** >> get all the details about a specific exercise.
* **POST /exercise** >> create a new exercise.
* **PUT /workout/:id** >> update details about a single specific workout.
* **DELETE /workout/:id** >> delete a single workout and all its associated exercises.

## Likes
Users can create or delete likes and have information about their likes and other users' likes.
* **GET /user/:id/likes** >> get a list of all likes done by the user of the corresponding id.
* **POST /workout/:id/like** >> create a new like to the workout of the corresponding id if a like doesn't exist. If a like already exists, it will delete it instead.

## Comments
Users can create or delete comments and read other users' comment about a specific workout.
* **GET /workout/:id/comments** >> get a list of all comments of the workout of the corresponding id.
* **POST /workout/:id/comment** >> create a new comment to the workout of the corresponding id.
* **GET /comment/:id** >> get information about the comment of the corresponding id.
* **DELETE /comment/:id** >> delete the comment of the corresponding id.

## Followers 
Users can follow and unfollow other users
* **GET /user/:id/followers** >> get a list of all the users that follows the user of the corresponding id.
* **GET /user/:id/followed** >> get a list of all the users that the user of the corresponding id follows.
* **POST /user/:id/follow** >> the log in user will follow to the user of the corresponding id if a follow doesn't exist. If a follow already exists, it will unfollow it instead.

## Direct Messages
Logged in users can message other users
* **GET /messages/:id** get a list of all the messages of the group of messages of the specific id.
* **POST /messages/:id/post** create a new message to the group of messages of the specific id.
* **GET /message/:id** >> get information about the message of the corresponding id.
* **DELETE /message/:id** >> delete the message of the corresponding id.