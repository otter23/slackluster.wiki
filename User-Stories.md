# User Stories

# Authentication & Setup

### Replace default README File

-   As a Project Manager, I want to see a completed Readme file...
    -   so that I can understand more about your project.
-   Acceptance Criteria:
    -   [ ] Readme located at the root of your project has been updated with info from the wiki.

### Replace default favicon File

-   As a Project Manager, I want to see an updated favicon...
    -   so that I can easily identify your application in a list of tabs.
-   Acceptance Criteria:
    -   [ ] Favicon has been updated from the default icon provided by the project starter.

### Added: Navigation Bar 

-   As a User, I want to see a navigation bar at the top of the page
    -   so that I can easily navigate around the website.

-   Acceptance Criteria:
    -   [ ] In the middle of the nav bar, there should be a search bar. On the right :
        -   [ ] As an unregistered and unauthorized user: a Log In button, a signup button and a demo button.
        -   [ ] As a registered and authorized user: a profile button is displayed containing my username and a Log Out button, also an about link.

### Deploy for the first time

-   As a Developer, I want to deploy my starter app to Heroku...
    -   so that I can make sure I can deploy changes consistently.
-   Acceptance Criteria:
    -   [ ] The cloned starter app has been deployed to Heroku.

### Create Link for About Page on the Home Page

-   As a Developer, I want to display links to my GitHub and LinkedIn profiles...
    -   so that prospective hiring managers can learn more about me after looking at my project.
-   Acceptance Criteria:
    -   [ ] ON the splash page, there's a link to an about page containing all creators LinkedIn and GitHub profiles on the homepage of the application.

### Sign Up Functionality

-   As a User, I want to be able to create an account...
    - So that I can create channels and create/send messages to other users

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a sign up form.
        -   [ ] The form contains clear labeled fields: username, email, password, and confirm password
        -   [ ] The form has a "Sign Up" button"
        -   [ ] There is also a "Cancel" button that redirects the user to the homepage when clicked
    -   [ ] After filling out the form and clicking a Submit button an account is created.
    -   [ ] The user is redirected to the main app after a successful account creation and a default channel is displayed.
    -   [ ]  If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
        -   [ ] Added:  If I try to register with an email address or username that is already in use, it notifies me that the email address or username is already in use, and re-renders the form excluding password and confirmed password.


### Login Functionality

-   As a [pre-register] User, I want to login with my previously created account ..
    -   So that I can seamlessly access the site's functionality.

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log In (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a login form [on a new page].
        -   [ ] Added: The form contains clearly labeled fields: email, usernames, password
        -   [ ] Added: The form has a "Log In" button
        -   [ ] Added: The form has a "Cancel" button that sends the user to the splash page without logging in.
        -   [ ] Added: The form has a "Don't have an account? Sign Up" link.
    -   [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
    -   [ ] The user is redirected to the main app after logging in.
    -   [ ] The user can visually identify they’ve been logged in by having their user photo displayed in the navigation bar.
        -   [ ] Added: The signup and log-in buttons will no longer be visible and a logout button appears
    -   [ ] Added: If the form was submitted with invalid data, the form should re-render with error messages and pre-populated email.
    

### LogIn/Signup Error handling Complete

-   As a Developer, I want to validate the LogIn/Signup forms being submitted...
    -   so my users have a good experience when using my application.
-   Acceptance Criteria:
    -   [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
    -   [ ] (Log In) A message is displayed that the login failed for the provided email address and password.
    -   [ ] (Sign Up) If the username/email already exists, the signup form fails.
    -   [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

### Logout Functionality Complete

-   As a Logged in User, I can log out of my account...
    -   so I can ensure it isn’t used without my permission.
    -   so I can keep my information secure after i am finished using the website 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log Out (only when logged in)
        -   [ ] The navbar is correctly displayed on all page views of the website 
    -   [ ] When clicking this button/link the session ends and the user is logged out.
        -   [ ] An alert should pop up, notifying me that the website is logging me out and it was a success.
        -   [ ] After logging out, the user should be redirected to the splash page.
        -   [ ] After being redirected, the navbar should now show a Log In/Sign Up button, and no profile button.
    -   [ ] After logging out, when traveling to other pages in the app the user does not appear to be logged in.
    -   [ ] The logged out user can log in with a separate account without issue.

### Demo Login Functionality Complete

-   As a Project Manager [or New User], I can use a Demo Account...
    -   so that I can use the application without having to use the signup form [or logging in].

-   Acceptance Criteria:
    -   [ ] A link/button appears in the nav bar titled “Demo Login” (only when logged out).
    -   [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
    -   [ ] The user is redirected as if they successfully completed the Log In form.
    -   [ ] When logged in as a Demo user, the signup and login buttons should be replaced with the profile button in the navBar
    -   [ ] As a demo user, I should have access to the same functionality and views as any other user logged into the site
        -   [ ] Added: Specifically, I should have access to seeded demo messages and channels that i can update/delete

### Auth Styling Complete

-   As a User, I would like to see at least basic styling on the signup and login forms...
    -   so that the application doesn’t appear too similarly to the default application provided.
    -   NOTE: Specific style choices are up to you. But use common sense given your time, ability and wireframes.
-   Acceptance Criteria:
    -   [ ] Sign up and Login forms have been styled appropriately.

# Main App

## Read Channels

-   As a logged in User I can navigate to a channel and view the messages it contains... 
    - so I can see what other users have posted and review my own messages

-   Acceptance Criteria:
    -   When I click on a channel in the list on the left of the page:
        -   [ ] The channel's message contents are displayed to the right 
        -   [ ] At the bottom of the list of messages there is a place i can submit a message to post


## Create Channels

-   As a logged in User I can add a channel...
    - so I can organize a group of user's around a particular topic

-   Acceptance Criteria:
    -   [ ] Under the channel list header, there is a "+ Add channel" button
    -   [ ] When clicked a form/modal pops up asking for required Channel creation information (name, topic, and description)
      - [ ] Upon submission, if invalid data is submitted, errors should be displayed for the user.
      - [ ] Upon submission, if valid data is submitted, the form should be hidden 
        - [ ] The new channel is displayed in the channel list and the channel's empty contents is displayed in the main container
        - [ ] This update happens instantly for all user views without reloading the page.
      - [ ] Channels do not allow unauthorized Users to edit them, only the creator/owner 

## Update Channels

-   As a logged in User I update the details of a Channel i own...
    - so I can customize the channel details to fit my and other user's needs

-   Acceptance Criteria:
   - When I hover over a channel I created:
    - [ ] A edit icon button appears 
      - [ ] When clicked, a pre-populated form/modal appears displaying the channel's details.
      - [ ] The form has a "Cancel" and "Submit" button
        - [ ] When "Cancel" is clicked, the modal is closed and channel's details are unchanged
        - [ ] When I click "Save" the form is submitted 
      - [ ] Upon submission, if invalid data is submitted, errors should be displayed for the user.
      - [ ] Upon submission, if valid data is submitted, the form should be hidden 
        - [ ] The channel details are updated instantly for all user views without reloading the page.
      - [ ] Channels do not allow unauthorized Users to edit them, only the creator/owner 


## Delete Channels

-   As a logged in User I can delete my own channel...
    - so I can customize the workspace to fit the organization's needs, e.g. remove a channel that is no longer relevant

-   Acceptance Criteria:
    -   [ ] Next to a channel name a delete button appears to the right when I hover over the channel I own
      - [ ] Channels created by different user do not show a delete button
    - [ ] After clicking delete, a form/modal with "Cancel" and "Delete" buttons appears.
    - [ ] After clicking the "Cancel" button, the form/modal closes, and nothing changes.
    - [ ] After clicking the "Delete" button, the form/modal closes, and the channel is deleted.
      - [ ] If the channel's contents were being displayed, then the display switches to the default channel
      - [ ] The default channel can not be deleted
    - [ ] Channels do not allow unauthorized Users to delete it




# 3) Messages

## Create Messages

- As a logged in User I can send a new message in a channel of my choice...

  - so that I can communicate with other user's on the app

- Acceptance Criteria:
  - [ ] In the channel, there should be an input at the bottom that says 'Jot something down'
  - [ ] When I type a message and click the send button or hit enter .
    - [ ] If the input is submitted with invalid data, a notification will show me the error messages
    - [ ] If the input is submitted with valid data, the message appears above in the main channel display

## Read Messages

- As a logged in User in the main app I can view all my messages in a specific channel...

  - So I can review what I wrote and respond to other users 

- Acceptance Criteria:
  - On the main page:
    - [ ] There is a container to the right of the channel list that displays all the messages in a channel
    - [ ] Below that is a the submit message form


## Update Messages

- As a logged in User, I can edit a message I created...

  - so that I can make changes to my message as desired

- Acceptance Criteria:
  - When I hover over a message I created:
    - [ ] A edit icon button appears 
      - [ ] When clicked, the message is replaced with a pre-populated form with the message contents.
      - [ ] The form has a "Cancel" and "Save" button
        - [ ] When "Cancel" is clicked, the message appears in the channel container unchanged
        - [ ] When I click "Save" the form is submitted 
      - [ ] Upon submission, if invalid data is submitted, errors should be displayed for the user.
      - [ ] Upon submission, if valid data is submitted, the form should be hidden, and the updated message appears in the channel container 
        - [ ] The message is updated instantly for all user views without reloading the page.
      - [ ] Messages do not allow unauthorized Users to edit them 

## Delete Messages

- As a logged in User, I can delete my own Message...

  - so that I can remove my own content if I decide it is no longer relevant

- Acceptance Criteria:
  - When I hover over a message I created:
    - [ ] A delete icon button appears 
      - [ ] Messages created by other Users do not show a delete button
    - [ ] After clicking delete, a form/modal displaying the message contents with "Cancel" and "Delete" buttons.
    - [ ] After clicking the "Cancel" button, the form closes, and the message is still in place.
    - [ ] After clicking the "Delete" button, the form closes, and the Message is deleted from the display
        - [ ] The channel display is updated instantly for all user views without reloading the page.
  - [ ] Messages created by different Artists do not allow unauthorized Users to delete it