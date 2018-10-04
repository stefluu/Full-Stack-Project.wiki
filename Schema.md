## `Users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `         | string    | not null, indexed, unique
`following_id  `  | integer   | indexed, foreign key
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique


- `username`   | indexed, unique: true
- `email`   | indexed, unique: true
- `following_id`   | indexed
- a user can belong to a following, but does not need to

- `session_token`   | indexed, unique: true

- user has many images


## `Profile`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`display_name `  | string    |
`bio `           | text      |
`user_id  `      | integer   | not null

- profile pic img url not needed -> use AWS
- profile belongs to a user


## `Images`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`caption`        | string    |
`user_id  `      | integer   | not null, indexed, foreign key
`timestamp  `    | datetime  | not null

- `user_id`   | indexed
- user has many images
- img url not needed -> use AWS


## `Likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`post_id  `      | integer   | not null, indexed, foreign key
`user_id  `      | integer   | not null, indexed, foreign key

- `user_id`   | indexed
- `post_id`   | indexed
- a like belongs to an image
- a like belongs to a user


## `Comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`body  `         | text       | not null
`post_id  `      | integer   | not null, indexed, foreign key
`user_id  `      | integer   | not null, indexed, foreign key

- `post_id`   | indexed
- `user_id`   | indexed
- a comment belongs to a post
- a comment belongs to a user


## `Following - who user is following`
column name     | data type | details
----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`followee_id  `  | integer   | not null, indexed, foreign key
`follower_id  `  | integer   | not null, indexed, foreign key

- `follower_id`   | indexed
- `followee_id`   | indexed
- a following belongs to a user
- both foreign keys are user ids
- a following connects followers with followees
