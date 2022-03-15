# CoolTracker
<iframe width="560" height="315" src='https://dbdiagram.io/embed/622fdedfdf21d94038614fba'> </iframe>

This is the link to 
![Screen Shot 2022-03-14 at 7 35 04 PM](https://user-images.githubusercontent.com/70457320/158283282-4b558eda-971e-4e46-86b7-5c163b49b3dd.png)
the Database Schema: https://dbdiagram.io/d/622fdedfdf21d94038614fba.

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
  country_code int
}

Table Workouts {
  id int [pk, increment] // auto-increment
  user_id int
  date date [not null]
  notes text
  completion_time time
  calories_burned int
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
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one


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

