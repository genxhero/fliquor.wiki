# Database Schema

## Users
Column Name | Data Type | Details
------------|-----------|----------
`id`        | integer   | not null
`username`  | string    | not null, unique, indexed
`email`     | string    | not null, unique, indexed
`first_name`| string    | not null
`last_name` | string    | not null
`password_digest` | string| not null
`session_token` | string | not null, indexed
-----------------------------------

## Photos
Column Name   | Data Type | Details
--------------|-----------|---------
`id`          | integer   |not null
`user_id`     | integer   | not null
`title`       | string    |
`description` |  text    |
-----------------------------------

## Albums
Column Name   | Data Type | Details
--------------|-----------|---------
`id`          | integer   |not null
`title`       | string  | not null
`user_id`    | integer | not null
-----------------------------------

## Tags
Column Name | Data Type | Details
------------|-----------|---------
`id`        | integer   |not null
`title`     | string | not null
-----------------------------------

## Comments
Column Name | Data Type | Details
------------|-----------|---------
`id`        | integer   |not null
`user_id`   | integer   |not null
`photo_id`  | integer   |not null
`body`      | text      |not null
-----------------------------------

## AlbumJoins
Column Name | Data Type | Details
------------|-----------|---------
`id`        | integer   | not null
`album_id`  | integer   | not null
`photo_id`  | integer  | not null
-----------------------------------

## TagJoins
Column Name | Data Type | Details
------------|-----------|---------
`id`        | integer   | not null
`tag_id`    |integer | not null|
`photo_id`  | integer | not null
-----------------------------------

## Associations
### A User
* `Has Many Photos`
* `Has Many Albums`


### A Photo
* `Belongs to a User`
* `Has Many AlbumJoins`
* `Has Many TagJoins`
* `Has Many Tags through TagJoins`
* `Has Many Albums through Albumjoins`
* `Has Many Comments`

### An Album
* `Belongs to a User`
* `Has many AlbumJoins`
* `Has many Photos through AlbumJoins`

### A Tag
* `Has Many TagJoins`
* `Has Many photos through TagJoins`

### A Comment
* `Belongs to a Photo`

### A TagJoin
* `Belongs to a Tag`
* `Belongs to a Photo`

### An AlbumJoin
* `Belongs to an Album`
* `Belongs to a Photo`