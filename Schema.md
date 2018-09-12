# Spoodify Database Schema

## `users`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`img_url` | string | 
`session_token` | string | not null, indexed, unique
`password_digest` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

## `artists`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`name` | string | not null, indexed, unique
`description` | text | 
`img_url` | string | 
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `name`, `unique: true`
* Blank description will display “This artist does not have images or a bio yet.”

## `albums`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`title` | string | not null
`artist_id` | integer | not null, indexed, foreign-key
`release_date` | string | 
`img_url` | string | 
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `artist_id` references `artists`
* index on `artist_id`

## `tracks`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`title` | string | not null
`album_id` | integer | not null, indexed, foreign-key
`url` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `album_id` references `albums`
* index on `album_id`

## `playlists`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`title` | string | not null
`user_id` | integer | not null, indexed, foreign-key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* index on `user_id`

## `playlist-tracks`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`track_id` | integer | not null, indexed, foreign-key
`playlist_id` | integer | not null, indexed, foreign-key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `track_id` references `tracks`
* index on `track_id`
* `playlist_id` references `playlists`
* index on `playlist_id`

## `saves`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`user_id` | integer | not null, indexed, foreign-key
`saveable_id` | integer | not null, indexed, foreign-key
`saveable_type` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* polymorphic association for `tracks` and `albums`
* `user_id` references `users`
* index on `[:user_id, :saveable_id]`, `unique: true`

## `follows`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`user_id` | integer | not null, indexed, foreign-key
`followable_id` | integer | not null, indexed, foreign-key
`followable_type` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* polymorphic association for `artists` and `playlists`
* `user_id` references `users`
* index on `[:user_id, :followable_id]`, `unique: true`

## `friends`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary-key
`friender_id` | integer | not null, indexed, foreign-key
`friendee_id` | integer | not null, indexed, foreign-key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* AB and BA relational table
* `friender_id` and `friendee_id` references `users`
* index on `[:follower_id, :followee_id]`, `unique: true`