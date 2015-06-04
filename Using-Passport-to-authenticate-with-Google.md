
# Set up a Project at Google.
Go to [Google Developer Console](https://console.developers.google.com/project) and "Create Project". Follow the steps.  
In the project, head to the "Credentials" tab; under OAuth, "Create new Key". This will create a Client ID, Client Key and a redirect URI. 

# Ensure you have the correct dependencies.

In case a library has not been loaded in yet `npm install passport passport-google-oauth cookie-parser express-session`.

# Configure the Google Passport Strategy

Passport wants to know what sort of authentication strategy to use. This wil look like: 
    ```passport.use(new GoogleStrategy
	({
	clientID        : GOOGLE_CLIENT_ID,
	clientSecret    : GOOGLE_CLIENT_SECRET,
	callbackURL     : GOOGLE_CALLBACK_ID
	},
	function(token, refreshToken, profile, done) 
	{
         //Authentication code here
         // If user is allowed: 
         return done(null, user)
         // otherwise:
         return done(null, false)
         // In case of error
         return done(err, false
        } ```


