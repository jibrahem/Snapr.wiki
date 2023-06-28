![image](https://github.com/jibrahem/Phlikr/assets/6230804/a6cb870f-f7b9-42f0-aecc-5ce36c0986d3)

````
Table Users {
  id INTEGER PK 
  username VARCHAR unique
  bio VARCHAR
  firstName VARCHAR
  lastName VARCHAR
  password VARCHAR
  email VARCHAR
  profile_photo VARCHAR
  cover_photo VARCHAR
  age INTEGER
}

Table Images {
  id INTEGER PK
  user_id INTEGER [ref: > Users.id]
  title VARCHAR
  description VARCHAR
  img VARCHAR
  taken_on datetime
  uploaded_on timestamp
  view_count INTEGER
}

Table Albums {
  id INTEGER PK
  user_id INTEGER [ref: > Users.id]
  title VARCHAR
  description VARCHAR
  cover_photo VARCHAR
  updatedAt timestamp
}

Table Albums_Images {
  id INTEGER PK
  album_id INTEGER PK [ref: > Albums.id]
  image_id INTEGER [ref: > Images.id]
}

Table Comments {
  id INTEGER PK
  description VARCHAR 
  user_id INTEGER [ref: > Users.id]
  image_id INTEGER [ref: > Images.id]
  created_at timestamp
  updated_at timestamp
}

Table User_Favorites {
  id INTEGER PK
  user_id INTEGER PK [ref: > Users.id]
  image_id INTEGER [ref: > Images.id]
}
````