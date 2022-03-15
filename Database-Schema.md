# CoolTracker

This is the link to the Database Schema: https://dbdiagram.io/d/622fdedfdf21d94038614fba.
(You will find the code bellow)


![Screen Shot 2022-03-15 at 10 46 51 AM](https://user-images.githubusercontent.com/70457320/158417027-06150f9d-b8d1-4375-ab47-2636d2f75667.png)


This is the code for the Database Schema in dbdiagram.io

// Creating tables

Table Users {
  id int [pk, increment] // auto-increment
  username varchar [not null, unique]
  first_name varchar [not null]
  last_name varchar [not null]
  email varchar [not null, unique]
  hashed_password varchar
  created_at timestamp
  updated_at timestamp
}

Table Workouts {
  id int [pk, increment] // auto-increment
  user_id int
  date date [not null]
  notes text
  completion_time time
  calories_burned int
  body_weight float
  created_at timestamp
  updated_at timestamp
 }

Table Exercises {
  id int [pk, increment] // auto-increment
  user_id int
  workout_id int
  name varchar [not null]
  distance int
  sets int
  reps int
  weight int
  notes text
  completion_time time
  calories_burned int
  created_at timestamp
  updated_at timestamp
 }
 
Table Likes {
  id int [pk, increment] // auto-increment
  user_id int
  workout_id int
  created_at timestamp
 }
 
Table Comments {
  id int [pk, increment] // auto-increment
  user_id int
  workout_id int
  content text [not null]
  created_at timestamp
 }
 
Table Followers {
  id int [pk, increment] // auto-increment
  follower int
  followed int
  created_at timestamp
 }

Table Chat {
  id int [pk, increment] // auto-increment
  user_a int
  user_b int
  created_at timestamp
 }
 
Table Message {
  id int [pk, increment] // auto-increment
  user_id int
  message text [not null]
  chat_id int
  created_at timestamp
  updated_at timestamp
 }

// Creating references

Ref: Workouts.user_id > Users.id

Ref: Exercises.user_id > Users.id
Ref: Exercises.workout_id > Workouts.id

Ref: Likes.user_id > Users.id
Ref: Likes.workout_id > Workouts.id

Ref: Comments.user_id > Users.id
Ref: Comments.workout_id > Workouts.id

Ref: Followers.follower > Users.id // many to many?
Ref: Followers.followed > Users.id

Ref: Chat.user_a > Users.id
Ref: Chat.user_b > Users.id

Ref: Message.user_id > Users.id
Ref: Message.chat_id > Chat.id
//----------------------------------------------//

