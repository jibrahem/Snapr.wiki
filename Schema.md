![image](https://github.com/jibrahem/Snapr/assets/6230804/16db04af-ad17-4be6-bc0c-7940f269d63b)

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
  biography VARCHAR
  age INTEGER
  occupation VARCHAR
  hometown VARCHAR
  city VARCHAR
  country VARCHAR
  website VARCHAR
  facebook VARCHAR
  twitter VARCHAR
  instagram VARCHAR
  pinterest VARCHAR
  tumblr VARCHAR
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
  showcase BOOLEAN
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