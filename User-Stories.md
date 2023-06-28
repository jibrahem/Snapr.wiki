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


### Comments/Reviews (full CRUD)
* Create Comments/Reviews
  * As a logged in user, I want to be able to post new comments on a sigle image.
    * When I'm on the /images/:imageId page:
      * I can write and submit new comments.
    
* View Comments/Reviews
  * As a logged in or logged out user, I want to be able to view a single image and its associated comments.
    * When I'm on the /images/:imageId page: 
      * I can view the image as well as the associated comments.

* Updating Comment/Review
  * As a logged in user, I want to be able to edit my comments by clicking an Edit button.
    * When I'm on the /images/:imageId page: 
      * I can click "Edit" to make permanent changes to comments I have posted.

  * Deleting Comment/Review
    * As a logged in user, I want to be able to delete my comment by clicking a Delete button associated with the image.
      * When I'm on the the /plants/:plantId
        * I can click "Delete" to permanently delete a comment I have posted.
