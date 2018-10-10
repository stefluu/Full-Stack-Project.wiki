## `Users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `         | string    | not null, indexed, unique
`display_name `   | string    |
`bio `            | text      |
`privacy `        | boolean   | not null, default: false
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique


- `username`   | indexed, unique: true
- `email`   | indexed, unique: true

- `session_token`   | indexed, unique: true

- profile pic img url not needed -> use AWS

- bio/display_name to be rendered onto user profile pg

- by default, when an account is made, profile privacy is defaulted to false, meaning the profile is public

## `Images`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`caption`        | string    |
`location_id`    | integer   |
`user_id  `      | integer   | not null, indexed, foreign key
`time_submitted` | datetime  | not null

- `user_id`   | indexed
- `location_id`   | indexed
- user has many images
- img url not needed -> use AWS

## `Locations`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`name  `        | integer   | not null


## `Likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`img_id  `      | integer   | not null, indexed, foreign key
`user_id  `      | integer   | not null, indexed, foreign key

- `user_id`   | indexed
- `img_id`   | indexed
- a like belongs to an image
- a like belongs to a user

- **JOIN TABLE** : a like connects img and user



## `Comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`body  `         | text       | not null
`img_id  `      | integer   | not null, indexed, foreign key
`user_id  `      | integer   | not null, indexed, foreign key

- `img_id`   | indexed
- `user_id`   | indexed
- a comment belongs to an image
- a comment belongs to a user
- **JOIN TABLE** : a comment connects img and user



## `Followings`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`user_id  `      | integer   | not null, indexed, foreign key
`follower_id  `  | integer   | not null, indexed, foreign key

- `follower_id`   | indexed 
    * this is a user that is following the user @ user_id
- `user_id`   | indexed 
    * this is the user that has a following comprised of followers, each follower @ follower_id
- a following belongs to a user
- both foreign keys are types of user ids

- **JOIN TABLE** : a following connects followers with the user they follow
