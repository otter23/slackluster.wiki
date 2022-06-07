# User Stories

# 1) Required: Authentication & Setup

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

# 2) MAin App

## Read Channels

-   As a logged in User I can navigate to a channel and view the messages it contains... 
    - so I can see what other users have posted and review my own messages

-   Acceptance Criteria:
    -   When I click on a channel in the list on the left of the page:
        -   [ ] The channel's message contents are displayed to the right 
        -   [ ] At the bottom of the list of messages there is a place i can submit a message to post


## Create/Update Channels

-   As a logged in User I can add a channel and update it's name, topic, and description...
    - so I can customize the channel to fit my and other user's needs

-   Acceptance Criteria:
    -   [ ] Under the channel list header, thee is a "+ Add channel" button
    -   [ ] When clicked a form/modal pops up asking for required Channel creation information (Artist name, location, image)
    -   [ ] As a logged in User, I can click an 'edit channel' button
    -   [ ] The 'edit channel' button will display a form/modal where I can update channel details (name, location, image, bio)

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




# 3) Albums

## Create Albums

- As a logged in Artist I can create a new album...

  - so that I can host my new music on the website for Fans to explore

- Acceptance Criteria:
  - [ ] On my artist page, there should be a button at the top before all the Albums that says 'Create a New Album'
  - [ ] When I click this button, a form pops up for creating a new album.
  - [ ] In the form:
    - [ ] There should be a Title, Description and imageUrl field
    - [ ] There should be a "Cancel" button to close out the Create New Album form
    - [ ] The Artist should be able to click outside of the form to close the form, without submitting any inputted data, this should reset the form
    - [ ] The form should clearly indicate what information is necessary.
    - [ ] If the form is submitted with invalid data, the form should be rendered again with any error messages displayed and fields pre-populated with any data that was submitted.
    - [ ] If the form is submitted with valid data, the form disappears, and the Artist is redirected to the newly created Album page without refreshing


## Read Albums

- As a User (logged in or logged out) on an album page I can view and play all of the songs for a specific album...

  - Fan: so I can make informed decision whether I want to purchase the album or support the artist
  - Artist: so I can see how my album page will look and sound to other users

- Acceptance Criteria:
  - On an Album page, which is situated in the Artist's page main inner container:
    - [ ] There is an album title and the artist's name, to the right is the album artwork
    - [ ] Below that is a music track player
    - [ ] Under that, there is a list of tracks on the album
    - [ ] Each track has a play button that will update the song player
    - [ ] The tracks are listed in album order decided by the artist


## Update Albums

- As a logged in Artist, I can edit an Album I created...

  - so that I can make changes to my Albums as desired

- Acceptance Criteria:
  - On an album page I created, which is situated in my artist's page main inner container:
    - [ ] There should be a button to edit that album's title and description
      - [ ] When clicked, the edit button should reveal a pop-up form pre-populated with album info with a "Cancel" and "Submit" button
      - [ ] The user should be able to click outside of the form to close the form, without submitting any inputted data.
      - [ ] Upon submission, if invalid data is submitted, errors should be displayed for user.
      - [ ] Upon submission, if valid data is submitted, form should close and album should be updated with new data without reloading the page.
  - [ ] Albums created by different Artists do not allow unauthorized Users to edit albums or add songs

## Delete Albums

- As a logged in Artist, I can delete my own Album...

  - so that I can remove my own content if I decide I'd like to

- Acceptance Criteria:
  - On an album page I created, which is situated in my artist's page main inner container:
    - [ ] Each album should have a delete button at the bottom of the album, if they created the album.
      - [ ] Albums created by different Artists do not show a delete button
    - [ ] After clicking delete, a pop-up form with "Cancel" and "Delete" buttons.
    - [ ] After clicking the "Cancel" button, the form closes, and the album is still in place.
    - [ ] After clicking the "Delete" button, the form closes, and the album is deleted, the Artist is redirected to their artist page
  - [ ] Albums created by different Artists do not allow unauthorized Users to delete it




# 3) Song Player

## Play Song

-   As a User, I want to be able to select a song and have it play in the provided song player...

    -   so that I can listen to a song on a album
    
-   As a user, if I select another song while a song is currently playing in the song player, I want the old song to stop, and the new song to begin playing...

    -   so that I can easily switch between songs I want to listen to

-   Acceptance Criteria:
    -   [ ] The song player should be at the top of the album page.
    -   [ ] The song player should display the name of the song as well as basic information about the song.
    -   [ ] If no song is playing, the player should still be visible, just empty.

# 4) Songs

## Create Songs

- As an Artist I can upload a song and add it to an existing album...
  - so I can add content for my fans to enjoy on my artist page

- Acceptance Criteria:

  - [ ] On a artist page, there should be a button for adding song that has label "Add song"
  - [ ] When I click on "Add song" button, a form pops for adding a new song
  - [ ] In the form:
    - [ ] There are the following fields: name, link, track number, drag drop list
    - [ ] There should be input for name
    - [ ] There should be input field for link for song
    - [ ] There should be "Cancel" button to close out the Add song form
    - [ ] There should be 'Submit' button to submit form to Add song on artist page

## Read Songs
- As a User I can play a song on an album page...
  - Artist: so I can see how my music will sound to fans as well as checkout other artists music
  - Fan: so I can checkout an artist's music and decide whether I want to purchase it

- Acceptance Criteria:

  - [ ] On a artist page, there should be a music player which will have many buttons
  - [ ] When I click on play button that particular song will be play
  - [ ] When I click on pause button that song will stop
  - [ ] When I click on next button that will play next song


## Update Songs
- As an artist I can update the details of a song I own...
  - so I can validate my song details

- Acceptance Criteria:

  - [ ] On a artist page, there should be a button for updating song that has label "Update song"
  - [ ] When I click on "edit song" button, a form pops for updating a song
  - [ ] In the form:
    - [ ] There should be input for name for updating
    - [ ] There should be input field for link for updating song link
    - [ ] There should be "Cancel" button to close out the edit song form, clicking outside the form also closes the form
    - [ ] There should be 'Submit' button to submit form to Update song on artist page

## Delete Songs
- As a artist I can Delete my song...
  - so I can control what content is available on a album page

- Acceptance Criteria:
  - [ ] On a artist page, there should be a button for deleting song that has label "Delete song"
  - [ ] When I click on "Delete song" button, a form pops for deleting that song
  - [ ] In the form:
    - [ ] There should be warning about "permanently deleting song"
    - [ ] There should be "Cancel" button to close out the Delete song form
    - [ ] There should be 'Delete' button to Delete song from Album