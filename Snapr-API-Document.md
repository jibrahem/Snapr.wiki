<!--!!START SILENT -->
# Snapr Clone
<!--!!END -->
<!--!!ADD -->
<!-- # `Snapr` -->
<!--!!END_ADD -->

# Database Schema Design
<!--!!START SILENT -->
<!-- Database Table Models>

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
## Sessions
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
Users
```
GET /api/systems/
```
Returns the information for all systems
POST /api/systems/

Creates a new system
GET /api/systems/:id

Returns the information for one system
DELETE /api/systems/:id

Deletes a system
Characters
GET /api/characters/

Returns the information for all characters
POST /api/characters/

Creates a new character
GET /api/characters/:id

Returns the information for one character
PUT /api/characters/:id

Edits the information for one character
DELETE /api/characters/:id

Deletes a character
POST /api/characters/:id/comments/

Creates a new comment for a specific character
Comments
PUT /api/comments/:id

Edits a comment
DELETE /api/comments/:id

Deletes a comment
Images
POST /api/images/

Creates a new image
DELETE /api/images/:id

Deletes an image
Footer
© 2023 GitHub, Inc.