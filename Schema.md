# Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`band_name`   | string    | not null,
`descriptioin`   | text    |
`created_at`   | datatime    | not null
`updated_at`   | datatime    | not null

  * index on `username, unique: true`
  * index on `session_token, unique: true`


  ## `Albums`
  column name     | data type | details
  ----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`artist_id` | integer | foreign key
`title` | string| not null
`description` |text|
`created_at`   | datatime    | not null
`updated_at`   | datatime    | not null
  * index on `title`
  * index on `artist_id`
  * `artist_id` references `user`



  ## `Songs`
  column name     | data type | details
  ----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title` | string | not null
`album_id`| integer |not null, foreign key
`track_number`| integer| not null
`created_at`   | datatime    | not null
`updated_at`   | datatime    | not null

  * index on `title`
  * `album_id` references `album`


  ## `Follows`
  column name     | data type | details
  ----------------|-----------|-----------------------
  `id `             | integer   | not null, primary key
`user_id`| integer| not null,foreign key
  `artist_id` |integer| not null, foreign key
  `track_number`| integer| not null
  `created_at`   | datatime    | not null
  `updated_at`   | datatime    | not null

  * `user_id` references `user`
  * `artist_id` references `artist`