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

## User Profile
* Registered users should be able to customize their public user profile
  * Clicking the user profile icon on their user profile page should allow the user to upload a photo to set as their profile picture
  * Clicking the user cover photo button on their user profile page should allow the user to upload a photo to set as their cover photo
  * Selected the edit button on the biography or details section should open input forms to allow the user to update their profile details
  * Selecting the edit button on the user showcase should open up a modal where the user can select what images will be displayed as their showcase from their uploaded images 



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

# Favorites

## Selecting favorites

* As a logged in user, I should be able to select photos to add them to my favorites
  * when viewing images on a single image page I should see an star icon that I can click on to toggle whether an image is in my favorites, the icon should be filled in when it is in my favorites and should just be the outline when it is not in my favorites.

## Viewing favorites 

* As a logged in user, I should aggregately view my favorites from the favorites tab under my user profile.
* I should also be able to remove toggle the favorite status from this page as well

## Deleting favorites

* As a logged in user, I should be able to click on the presented filled in star icon on any image that I have favorited to remove it from my favorites list.