

# Description

Fliquor is a social  app where users may upload photos to present to other users.  Photos can be sorted by tag, by album, or all of them at once.  Additionally, any user can leave a comment on a photo to voice their opinion on the composition, the subject, or what ever happens to be on their mind at the time.

<link here>

# Technologies Used

The app is built using Ruby on Rails as a backend API with React on the frontend.  Additionally, images are stored on Amazon's s3 service.

Of the challenges I faced along the way the one that sticks out the most is the styling.   Positioning and wayward padding can some times get in the way if one isn't careful. I overcame this by trial and error, learning how the various elements interacted with each other on the screen through total immersion. For future projects I will use my new knowledge of positioning to great effect:
*   Everything should be wrapped in a div
*   Make container items positioned relative, and your overlays positioned absolute.  
*   Use React's event handlers rather than rely solely on css
*   Do not re-use class names, and keep my stylesheet organized

The communication between the front and back ends could also be rather tricky; whenever I changed a piece of code in one component I often had to change more code elsewhere in order to fix the resulting bugs.  What I found is that one should use the term "payload" in one's, and always make sure to never leave a debugger uncommented.  




# Feature 1: User Auth

When a user first enters the website, they are greeted by a sprawling splash screen with a big, inviting sign up button.

![Splash Screen](https://s3-us-west-1.amazonaws.com/fliquor-pro/readme/splash.png)

When one clicks on the link the website reactively displays a signup component by way of an Authroute.  For the signup and login component I chose to go with a clear glass motif to go with the theme of looking through a lens.  

![alt text](https://s3-us-west-1.amazonaws.com/fliquor-pro/readme/Screen+Shot+2018-10-19+at+8.32.51+AM.png "Signup Component")


Upon a successful signup or login, one is redirected to the home page where all of the photos are displayed in a cascade of glorious color.

![Home Page](https://s3-us-west-1.amazonaws.com/fliquor-pro/readme/Index.png)

If any of the fields turn up invalid, the api sends errors back to the front end where they are displayed in a functional component that only shows up if the state has received at least one error.  It implements this by calling the class's renderErrors method, which returns 

![Errors Popup](https://s3-us-west-1.amazonaws.com/fliquor-pro/readme/errors.png)

```javascript
renderErrors() {
  if (this.props.errors.session.length > 0) {
    return (
        <div className="err-container">
        <div className="errors-popup" >
              <h1 className="failure">ERROR</h1>
              <ul className="errors">
               {this.props.errors.session.map((error, key) => {
                 return <li className="error">{error}</li>
               })}
```



 While one can click on the Fliquor  logo in order to navigate to the photos index page (/home), there are certain limitations.  When logged out one may not make comments, nor may they upload photos.  Any given photo may only be updated or deleted by its uploader, likewise only the author of any given comment may delete said comment.  

![Comments Section](https://s3-us-west-1.amazonaws.com/fliquor-pro/readme/commentary-disabled.png)

When one clicks the logout button, the edit and delete links vanish from the photo show page.  When one is logged in and tries to access the root, one is redirected to the /home route and is unable to view the splash page.

Here are the main AuthRoutes routes from the app.jsx file:
```javascript
...
  <div className="app-main">

    <AuthRoute exact path="/" component={OfflineHeaderContainer} />
    <AuthRoute exact path="/signup" component={OfflineHeaderContainer} />
    <AuthRoute exact path="/login" component={OfflineHeaderContainer} />
    <AuthRoute path="/" component={Splash} />
    <Route exact path="/home" component={Index}/>
...
```

As you can see from the figure below, each component consists of a fixed-position header (with auth buttons) and a main content panel.

```javascript
const Create = () => (
  <div>
    <UploadHeaderContainer />
    <PhotoUploadContainer />
  </div>
);

const Edit = () => (
  <div>
    <UploadHeaderContainer />
    <PhotoEditContainer />
  </div>
);
```



# Feature 2: Album CRUD

```javascript
```

```ruby
```