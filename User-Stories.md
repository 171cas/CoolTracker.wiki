# User Stories
As a client I want to be able to sign up to the application or log in as Demo User to try it first. The sign up section will render errors if the client is not entering valid values for the fields. If the values entered by the client pass the validations provided by the app, a new user will be created with the info provided and the client will be redirect to the home page as a logged in User.

As a logged in User (or Demo User) I want to be able to read any created workout or direct message I might have. I can create workouts with exercises and modify later on if I forgot to add something or I did a mistake. I can delete workouts and exercises I've created. I can follow other users, direct message them, like and comment their workouts. I want to be able to unfollow others users, delete direct message I've sent, remove a like I did or delete a comment I created.

If I forgot to log out of the application, I want my session to end after a certain period of time.

MVPS: 

**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
https://github.com/171cas/CoolTracker#readme

**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  

***Replace default favicon File***
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 



***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.



***Create About Links on the Home Page***
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 



***Sign Up Functionality***
**User Story**
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 



***Login Functionality***
**User Story**
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 


***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



***Demo Login Functionality Complete***
**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



***Auth Styling Complete***
**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 


***Workout Functionality Complete***
**User Story**
As a Logged In User, I can create, read, edit or delete a workout where I will be able to add exercises.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for create a Workout
- [ ] A Workout can be successfully created
- [ ] Workouts will be rendered in the creator user profile
- [ ] A link/button appears in the navigation for edit a Workout
- [ ] A Workout can be successfully edited
- [ ] A link/button appears in the navigation for delete a Workout
- [ ] A Workout can be successfully delete

***Exercise Functionality Complete***
**User Story**
As a Logged In User, I can create, read, edit or delete an Exercise.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for create a Exercise
- [ ] A Exercise can be successfully created
- [ ] Exercise will be rendered in the creator user workout page.
- [ ] A link/button appears in the navigation for edit a Exercise
- [ ] An Exercise can be successfully edited
- [ ] A link/button appears in the navigation for delete a Exercise
- [ ] An Exercise can be successfully delete

