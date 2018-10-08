# Frontend Routes

## All Pages Load the Following
* Navigation Bar (Main)
* Main Content 
* Footer
   * Footer Navigation Bar


## Main Content Routes
* Home `/`
  * Welcome Screen, what the user sees if not logged in
  * `/login`, '/signup'

* Photos Index `/explore`
  * this is what the user sees if logged in already

* User Profile `/people/:user_id`
* Albums `/photos/:user_id/albums`

* Tag Index `/tags`
* Photos by Tag `photos/tags/:tag_id`
* Photos by Query `/search`
* Photo Show Page `photos/:user_id/:photo_id`

* Upload New Photo `/photos/upload/`
* New Album `/albums/create`