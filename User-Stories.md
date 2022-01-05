# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
  * When I'm on the `/signup` page
    * I would like to be able to enter my email, username, first name, last name, and password on a sign-up form
    * I would like the site to log me in upon successful completion of the sign-up form 
      * So that I can access the site's functionality
  * When I enter invalid data on the sign-up form
    * I would like the site to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
      * So that I can try again without needing to refill forms I entered valid data into
## Log In
* As a registered and unauthorized user, I want to be able to log in via a log-in form
  * When I'm on the `/login` page
    * I would like to enter my username and password on a form 
    * After successful completion of the login form, I would like to be redirected to the user interface
      * So that I can access the site's functionality
  * When I enter invalid data
    * I would the site to inform me that I entered invalid data
      * So that I can try again
## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find button that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/signup` or `/login` page
    * I can click on a Demo User button to log in and allow me access as a normal user
      * So that I can test the site's features without needing to stop and enter credentials
## Log Out
* As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar
  * While on any page of the site:
    * I can log out of my account and I would like to be redirected to the home page
      * So that I can easily log out to keep my information secure 

***
# Tasks
## Create Tasks
* As a logged-in user, I want to be able to create a new task 
  * When I'm on the `/lists/:id` page 
    * I can write and submit a new task
      * So that I can read and record the task
## View Tasks
* As a logged-in user, I want to be able to view tasks
  * When I'm on the `/lists/:id` page
    * I can view the tasks of the current list I am on
      * So that I can read and interact with the task
## Update Tasks
* As a logged-in user, I want to be able to update a task I created
  * When I am on the `/lists/:id/tasks/:id/edit` page
    * I can view the content of the task
      * So that I can read and update the task
## Delete Tasks
* As a logged-in user, I want to be able to delete a task I created
  * When I am on the `/lists/:id` or `/lists/:id/tasks/:id/edit` page
    * I can view the content of the task
      * So that I can read and delete the task

***
# Lists
## Create Lists
* As a logged-in user, I want to be able to create a new list
  * From the navigation bar
    * I can click a button to create a new list
      * So that I can add a list to my lists
## View Lists
* As a logged-in user, I want to be able to view my lists
  * From the navigation bar
    * I can see all of the lists I've created
      * So that I can select a list and see its tasks
## Update Lists
* As a logged-in user, I want to be able to update a list I created
  * From the navigation bar
    * I can select the option to rename a list
      * So that I can update its name and save it
## Delete Lists
* As a logged-in user, I want to be able to delete a list I posted
  * From the navigation bar
    * I can select the option to delete a list
      * So that I can remove it from my lists

***
# List Summary
## View List Summary
* As a logged-in user, I want to be able to see a summary of a list's information
  * When I am on the `/lists/:id/` page
    * I can see the list's number of incomplete tasks, number of completed tasks, and number of urgent tasks
      * So that I can see a high-level summary of tasks in the list

***
# Search
## Task Search
* As a logged-in user, I want to be able to search for tasks
  * From the navigation bar
    * I can enter a search term I am interested in
      * So that I can see all of the tasks that contain that term in their name

***
## The Problem
Max needs to focus. Max knows, that multitasking is a myth. To do deep work, Max must declutter his mind. 
 * “I have an appointment with my manager at 10.”
 * “It’s leg day at the gym this afternoon”
 * “I need to pick up milk for the kids after work.”
***
## The Solution
Max knows what he needs to do, but what if he didn't need to remind himself, over and over again, in his own head? information, out of his mind, on “paper,” in one place?
This is why Max schedules his tasks with Made the List. It’s smarter than paper (more sustainable too). It’s cheaper than an assistant.
***
## Tasks
Max schedules some new tasks today.
 * Attempt 300[lb] single-set squat at the gym at 3pm.
 * Meet with manager one-on-one at 10am
***
## Lists and List Summary
Max categorizes his tasks, with lists. He puts his strength training in his Personal list, and his manager meeting in his Work list.
When Max opens the Personal list, he can also see, he’s gotta pick up milk at the store tonight.
Max just remembered. There is a big meeting, with a big client, coming just around the corner. But when is it? There are so many meetings each day. 
***
## Search
Max searches, using keywords, "meeting big fish corp”, and the task appears. It’s this coming Thursday!
Whew, now that that’s settled, Max can set his timer, turn off his devices, and work on his presentation. When his manager asks about it, at their 10am one-on-one, Max will be ready.