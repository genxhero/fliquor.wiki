# Frontend Routes

## All Pages Load the Following
* Navigation Bar (Main)
* Main Content (Routes Below
* Footer
   * Footer Navigation Bar

* Home `/`
 * Welcome Screen, what the user sees if not logged in
 * `/login`, '/signup'

* Photos Index `/explore`
  * this is what the user sees if logged in already

* User Profile `/people/:user_id`
* Albums `/photos/:user_id/albums`

* Tag Index `/photos/tags`
* Photos by Tag `photos/tags/:tag_id`
* Photo Show Page `photos/:user_id/:photo_id`
* Upload New Photo `/photos/upload/`
* Photos by Query `/search`
* New Album `/photos/organize`