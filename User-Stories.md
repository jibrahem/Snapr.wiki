# Users
## Sign Up
 Unregistered/unauthorized users should be presented a sign-up button on the right-side of the nav-bar of every page
* When on /signup:
  * User should be able to enter a username, email, first name, last name,  password, password confirmation, and age into a form.
  * Upon sign up submission, the user should be logged in and redirected to homepage
* When invalid data is entered into sign up form:
  * The user will be informed what validations failed to pass and prompt the user with what changes must be made in order to properly submit.

## Log In
Registered users should be able to log into the website via the a button presented in the nav-bar of every page.
* When on the /login page:
  * User should be able to enter their credentials(email or username) and password in a form to log in
  * Upon successful log in submission, the website should log the user in and redirect them to the last page they were on
* When invalid data is entered into the log-in form
  * The user will be informed what validations failed to pass and prompt the user with what changes must be made in order to properly submit.

## Demo User
* Unregistered & Unauthorized users should be presented an option to experience the site as a guest without needing to sign up or log in.
  * The /signup and /login pages present a Demo button to log in and access all site functionality without needing to create or log in to a user.

# Photos (full CRUD)

## Create Photos
  * As a logged in user, I want to be able to post a photo to my photo stream.
    * When I’m on the /photos/upload page:
      *  I can upload a file that contains the proper image extension.
 
## View Photos
  * As a logged in user, I want to be able to view all of my uploaded photos in my photo stream.
    * When I’m on the /photos/:userId page:
      * I can view all of the photos that I have posted.

## Update Photos
  * As a logged in user, I want to be able to update the information associated with a single photo that I post.
    * When I’m on the /photos/:userId page:
      * I can click the edit icon to update the photo’s description and/or title. 

## Delete Photos
  * As a logged in user, I want to be able to remove any photo that I have posted to my photo stream.
    * When I’m on the /photos/:userId page: 
      * I can click the delete icon to remove the photo that I don’t want to show on my photo steam. 

# Comments 

## Create Comments
  * As a logged in user, I want to be able to post new comments on a single image.
    * When I'm on the /images/:imageId page:
      * I can write and submit new comments.
    
## View Comments
  * As a logged in or logged out user, I want to be able to view a single image and its associated comments.
    * When I'm on the /images/:imageId page: 
      * I can view the image as well as the associated comments.

## Updating Comment
  * As a logged in user, I want to be able to edit my comments by clicking an Edit button.
    * When I'm on the /images/:imageId page: 
      * I can click "Edit" to make permanent changes to the comments I have posted.

## Deleting Comment
  * As a logged in user, I want to be able to delete my comment by clicking a Delete button associated with the image.
    * When I'm on the /images/:imageId page: 
      * I can click the "Delete" button to permanently delete a comment I have posted.

# Albums
## Creating an album
* As a logged in user, I should be able to select photos I’ve made to create an album
  * I should see a button to create a new album when I’m at the album tab of my user page.
    * I should be presented with a form with a title and description fields for my album
## Viewing albums
* An albums' most recentupdates from users should be visible from the home page feed(?)
* Albums should be visible under the album tab of each users profile
## Updating/Deleting an album  
* After creating a new album I should be shown my existing photos and be able to select which ones I would like to add to the album
  * When viewing existing albums that I created I should see an option to edit them
    * Selecting delete should remove my album but not its photos
    * Selecting edit details should present me with a prepopulated form to edit the album title, description and option to select an album cover photo from images contained in the album
    * Selecting edit photos should present me with  existing photos with previously selected photos prepopulated
