# User Stories

## Users

### Sign Up

* As an unregistered and unauth user, I want to be able to sign up via a sign-up form
  * At the '/sign-up' page I'd like to:
    * Be prompted to enter an email, my first and last name, a username and a password on a clear form
    * After signing up, I would like to be logged in and redirected to the home page
  * If at '/sign-up' incorrect/invalid data is entered on the form:
    * The site should inform of failed validations and reset the form with my valid entries so errors may be corrected 

### Log In

* As a registered/auth user, I want to be able to log in to the site via a login form
  * At the '/login' page I'd like to:
    * Be able to enter my email or username and password on a clear form
    * After successfully logging in, site redirects to user main page
  * If at '/login' incorrect/invalid data is entered on the form:
    * The site should inform of failed validations and reset the form with my valid entries so errors may be corrected

### Demo user

* As an example, I want to find an easy and clear way to visit the site as a guest without '/sign-up' or '/login'
  * At the main splash page of the site I'd like to:
    * Have a 'Demo User' button available to click with default access to the site as a normal user
    * This 'Demo User' should have pre-populated data as well as access to common site features to check out various CRUD aspects 

## Servers

### Created Servers/ Joined Servers

* As a user I can create a new server as the owner
* As a user, I can see all my created servers and all the servers that I have joined
* Only the user that is the owner of the server can edit the name, server picture, and can configure if server is private or public
* Only the user of the server I can delete the server and all of its associated contents

## Live Chat

### Message System (Modal)

* As a user, I want to be able to join live chat channels enabled within the site
  * At each server's page, have the option to load live chat window to send messages realtime to other server users
  * As a user, I should be able to edit or delete previously sent live chat messages
  * As a feature, the Live Chat should be modal-based or otherwise to enable hiding/showing feature




## Direct Messages

### Private Server / Splash Page and Messaging:

* As a logged in user, I want to have a splash page of my private server links
  * At login, user is redirected to personal direct message splash page with display of messages between users
  * User should be able to 'add' (send) and edit / delete messages to users 
  * User should be receive and respond to messages from other users
  * Users messages should display in similar 'thread' style fashion as channel messages 


## Channels

### Visibility / Auth
* As a user, I want to have certain channels available to view based on login status as well as 'role' status in server
  * Certain channels and channel dropdowns will be visible only to certain users of the server and require auth
* As a server's owner user I want to have auth ability to create and edit / delete channels
  * Owner should be able to create dropdown/headers for organization as well as create and edit/delete channels 

### Messages and Display

* As a logged in user, I want to be able to add a message as well as edit/delete messages posted within a given channel
* Messages should be displayed in the center format with timestamps and usernames available as messages content


