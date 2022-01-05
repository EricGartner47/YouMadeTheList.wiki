# Users
## Sign Up
* As an unregistered User, I want to be able to sign up for the website via a sign up form
  * When I'm on the `/signup` page
    * I would like to be able to enter my email, username, and password onto sign up form
    * I would like the site to log me in after signing up 
      * So that I can access the site's functionality
  * When I enter invalid data
    * I would the site to inform me of invalid info I entered
      * So that I can try again w/o needing to refill forms I entered valid data into (except my password)
## Log In
* As a registered User and unauthorized User, I want to be able to log in via login form
  * When I'm on the `/login` page
    * I would like to enter my username and password on a form 
    * After successful completion of the login form, I would like to be redirected to the user interface
      * So I can view and create tasks
  * When I enter invalid data
    * I would the site to inform me I entered invalid data
      * So that I can try again
## Demo User
* As an unregistered User, I would like an easy to find button to allow me to visit the site as a guest w/o signing up
  * When I'm on the `/signup` or `/login` page
    * I can click on demo user button to log me in and allow me access as a normal user
      * So that I can test the site's features w/o signing up
## Log Out
* As a logged in User, I want to log out via an easy to find log out button on the navigation bar
  * While on any page
    * I can log out of my account and I would like to be redirected to the `/home` page
      * So that I can easily log out to keep my info secure 
***
# Tasks
## Create Tasks
* As a logged in User, I want to be able to post a task 
  * When I'm on the `/lists/:id` page 
    * I can write and submit a new task
      * So that I can read and record the task
## View Tasks
* As a logged in User, I want to be able to view tasks
  * When I'm on the `/lists/:id` page
    * I can view the tasks of the current list I am on
      * So that I can read and interact with the task
## Update Tasks
* As a logged in User, I want to be able to update a task I posted
  * When I am on the `/lists/:id/tasks/:id/edit`
    * I can view the content of the task
      * So that I can read and update the task
## Delete Tasks
* As a logged in User, I want to be able to delete a task I posted
  * When I am on the `/lists/:id` or `/lists/:id/tasks/:id/edit`
    * I can view the content of the task
      * So that I can read and I can delete the task
***
# Lists
## Create Lists
* As a logged in User, I want to be able to post a list
  * When I'm on the `/dashboard/` page 
    * I can write and submit a new list
      * So that I can read and record the list
## View Lists
* As a logged in User, I want to be able to view lists
  * When I'm on the `/lists/:id` page
    * I can view the list I am currently on
      * So that I can read and interact with the task
## Update Tasks
* As a logged in User, I want to be able to update a task I posted
  * When I am on the `/lists/:id/tasks/:id/edit`
    * I can view the content of the task
      * So that I can read and update the task
## Delete Tasks
* As a logged in User, I want to be able to delete a task I posted
  * When I am on the `/lists/:id` or `/lists/:id/tasks/:id/edit`
    * I can view the content of the task
      * So that I can read and I can delete the task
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