# Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`email `        | string    | not null, indexed, unique
`password_digest`| string   | not null
`session_token` | string    | not null, indexed, unique
`band_name`     | string    | default null
`description`   | text      | default null
`created_at`    | datatime  | not null
`updated_at`    | datatime  | not null

  * index on `email, unique: true`
  * index on `session_token, unique: true`


  ## `Albums`
  column name     | data type | details
  ----------------|-----------|-----------------------
  `id `           | integer   | not null, primary key
  `artist_id`     | integer   | not null, foreign key, indexed
  `title`         | string    | not null
  `description`   | text      | default null
  `created_at`    | datatime  | not null
  `updated_at`    | datatime  | not null
  
  * index on `title`
  * index on `artist_id`
  * `artist_id` references `user`



  ## `Songs`
  column name     | data type | details
  ----------------|-----------|-----------------------
  `id `           | integer   | not null, primary key
  `title`         | string    | not null
  `album_id`      | integer   | not null, foreign key, indexed
  `track_number`  | integer   | not null
  `created_at`    | datatime  | not null
  `updated_at`    | datatime  | not null

  * index on `title`
  * index on `album_id`
  * `album_id` references `album`


  ## `Follows`
  column name     | data type | details
  ----------------|-----------|-----------------------
  `id `           | integer   | not null, primary key
  `user_id`       | integer   | not null, foreign key, indexed
  `artist_id`     | integer   | not null, foreign key, indexed
  `track_number`  | integer   | not null
  `created_at`    | datatime  | not null
  `updated_at`    | datatime  | not null

  * index on `user_id`
  * index on `artist_id`
  * `user_id` references `user`
  * `artist_id` references `artist`