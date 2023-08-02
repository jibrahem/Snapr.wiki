<!--!!START SILENT -->
# Database Schema and Backend Routes
<!--!!END -->
<!--!!ADD -->
<!-- # `Snapr` -->
<!--!!END_ADD -->

# Database Schema Design
<!--!!START SILENT -->
<!-- Database Table Models>
![image](https://github.com/jibrahem/Snapr/assets/6230804/16db04af-ad17-4be6-bc0c-7940f269d63b)
[Snapr-database-schema]: https://user-images.githubusercontent.com/6230804/249611686-a6cb870f-f7b9-42f0-aecc-5ce36c0986d3.png
[Snapr-db-diagram-info]: 
<!--!!END -->
<!--!!ADD -->
<!-- `<insert database schema design here>` -->
<!--!!END_ADD -->

# Backend Routes

## Users
```
GET /api/users/
```

* Returns the information for all users
```
GET /api/users/:id
```
Returns the information for one user

```
DELETE /api/users/deleteuser/:id
```
* Deletes current user

```
POST /api/users/:id/profile_photo
```
* Updates user profile photo

```
POST /api/users/:id/cover_photo
```
* Updates user cover photo

```
GET /api/users/:id/details
```
* returns user profile details

```
GET /api/users/showcase/:id
```
* returns user profile showcase

```
POST /api/users/update/showcase
```
* Updates user profile showcase

```
POST /api/users/:id/details/:formType
```
* Updates user profile details
## Session
```
GET /api/auth/
```
Returns the information for the logged in user
```
POST /api/auth/signup
```
Signs a new user up
```
POST /api/auth/login
```
Logs in a user
```
DELETE /api/auth/
```
Logs out a user

Images
```
GET /api/images
```
* Returns all images

```
GET /api/images/:id
```
* Returns details of specific image

```
GET /api/images
```
* Returns all images

```
GET /api/images/current
```
* Returns all current user's images

```
GET /api/images/user/:id
```
* Returns all images owned by specified user

```
POST /api/images/:id/update
```
* updates image with specified id

```
DELETE /api/images/delete/:id
```
* deletes specified image by id

```
GET /api/images/showcase/:id
```
* Returns all showcase images for specified user id

```
POST /api/:id/images/
```
* Post an image

### Comments

```
GET /api/comments/:id
```
* returns specified comment

```
POST /api/comments/:imageId/:userId
```
* posts comment to specified image

```
POST /api/comments/update/:id
```
* updates specified comment

```
DELETE /api/comments/:id/delete
```
* deletes specified comment

### Favorites

```
GET /api/images/user_favorite
```
* returns list of images favorited by the user

```
POST /api/images/user_favorite
```
* Add an image to user favorites list

```
DELETE /api/images/delete/:userId/user_favorite/:imageId
```
* removes an image from the user's favorites list

