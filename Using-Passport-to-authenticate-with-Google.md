
### Set up a Project at Google.
Go to [Google Developer Console](https://console.developers.google.com/project) and "Create Project". Follow the steps.  
In the project, head to the "Credentials" tab; under OAuth, "Create new Key". This will create a Client ID, Client Key and a redirect URI. These will have to be given to your Google Strategy.

### Ensure you have the correct dependencies.

In case a library has not been loaded in yet `npm install passport passport-google-oauth cookie-parser express-session`.

### Configure the Google Passport Strategy

See code in `index.js`. In the call to `passport.use(new Google Strategy...` there is a callback function with four arguments. `token` is the token that Google returns to the application; `profile` is where the information from Google about the user is bundled together. (Find documentation [here](http://passportjs.org/docs/profile)). In an application, this callback function is where our app takes all this information, compares it to its own database of users, and verifies whether or not this user is allowed entry.

###Set up routes

The Google strategy requires two routes :one to the Google login, and one to back from Google to our app. By convention, the first route is put in `/auth/google`; the return callback should be equivalent to the URI configured in the Google Developer Console (in this case `/loginCallback` - this is set in `config.js`). Having a Callback not registered in the Google Project will lead to an error.

Passport will also want a call to `passport.serializeUser` and `passport.deserializeUser`

###Authenticating on the page

Any app resource that requires an authentication should simply call `passport.authenticate('google', ...)`. A `successRedirect` and `failureRedirect` can be set. 
A resource can also simply call a function such as is currently implemented in `isLoggedIn` which will simply check whether the user is authenticated already or not, and grant access based on that.



 


