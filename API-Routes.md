# API Routes 

## CoolTracker
This route renders the landing page of the app. If the user is logged in, instead it will render the workouts completed by the user and its followed.

* **GET /**

## Auth/Users
Users can sign up, log in, or log in as demo user.
* **GET /signup**
* **POST /signup**
* **GET /login**
* **POST /login**

## Workouts
Users can get a list of workouts or details about a single workout  
* **GET /workouts** >> get a list of all workouts recorded by the user
* **GET /workout/:id** >> get all the details about a single specific workout.
* **POST /workouts** >> create a new workout
* **PUT /workout/:id** >> update details about a single specific workout.
* **DELETE /workout/:id** >> delete a single workout and all its associated exercises.