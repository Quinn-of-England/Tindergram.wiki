# Activities
## Main Activity
#### onCreate()
Called by the android main looper which runs on the main thread. Checks if the user is actually logged in, if not starts `LoginActivity()`
#### onCreateOptionsMenu()
Creates the search bar in the top right, calls `followUser()` in `RequestHandler` when a user is to be followed
#### updateImage()
Makes a call to getImageContainer() in `SharedPrefManager`
#### imageBackgroundProcess()
Makes a call to `updateImageList()` in `RequestHandler`
#### notificationBackgroundProcess()
Makes a call to `updateNotifications()` in `RequestHandler`
#### onOptionsItemSelected()
If the camera icon is picked, starts `ImageActivity()` to select an image to post from gallery. If settings icon is picked, starts `SettingsActivity()`. If logout activity is pressed, starts `LoginActivity()`

## Login Activity
#### onCreate()
Checks if user is logged in using `isUserLoggedIn` from `SharedPrefsManager`. If so, skip login and start `HomeActivity`.
If the information is valid, call `loginUser` from `RequestHandler`. If register button is clicked, start `RegisterActivity`  

#### onBackPressed()
Start `LoginActivity`, in effect changing nothing


## Register Activity()
#### onCreate()
If user wants to go back to login page, they can press the back to login page by pressing the 'back to page' button and starting `LoginActivity()`. If the user has successfully registered, call 'RegisterUser()` from `RequestHandler`. Then start `HomeActivity`

## Image Activity
This activity extends `HomeActivity`, as we want to preserve the layout. We can't use a static xml since xml was added during runtime in `HomeActivity`
#### onCreate() 
use `CheckSelfPermission()` to check if we have permission for external storage (gallery). If permissions are already granted, we can skip this and call `PickImageFromGallery()`. Otherwise, a menu pops up and lets user select permission.
#### pickImageFromGallery()
Create an Intent which opens the gallery.
#### CreateImageDataFromURI()
Transform the image uri into the byte array
#### onActivityResult()
Check if the activity was a success, and call `CreateImageDataFromUri()`. Create a request to save the image to the server on upload-image.php
#### onRequestPermissionsResult()
called by the main thread when the user selects a permission from `CheckSelfPermission()`

## Settings Activity()
#### onCreate()
Check `isUserLoggedIn()' from `SharedPrefManager`. If false, then start `LoginActivity`. Create 3 listeners for changing username, email and password. On click of any, start `ChangeUsernameActivity`, `ChangeEmailActivity` or `ChangePasswordActivity'
#### onCreateOptionsMenu()
Use android `MenuInflater.inflater()` to add the log out menu. 
#### onOptionsItemSelected()
Create a listener to handle the log out option. On click, start `LoginActivity`
## Change Activities
Three buttons, change username, email and password. On click of each button, start the respective activity
### ChangeEmailActivity
#### onCreate()
Sets a boolean `canChange`. Uses `isEmailValid()` `isEmpty()`, and if they don't set 'canChange' to false, a call to `changeEmail()` in `RequestHandler` is made. A listener is applied on the cancel button which will call the android `finish()` function, to go back to the previous activity.
#### isEmailValid()
Makes call to android `android.util.Patterns.EMAIL_ADDRESS.matcher()` to verify the validity of the email.
### ChangePasswordActivity
#### onCreate()
Sets a flag canChange. Is the password is non-empty, greater than 6 characters, and it matches the password re-enter field, the flag is set is kept as true and a call to 'changePassword() in `RequestHandler` is made.

### ChangeUsernameActivity
#### onCreate()
Sets a flag canChange. If the username is non-empty, and greater than 4 characters, the flag is kept as true and a call to `changeUser()` in `RequestHandler` is made.

# Utility Classes 
## SharedPrefManager
Uses a singleton pattern, and it launched from the start of `HomeActivity` to ensure a global scope. Any call to obtain the singleton instance will require to pass in the current application context.
### Getters/Setters 
`getUserEmail()` `getUserID()` `getUsername()` `setUserEmail()` `setUserID()` `setUsername()`

## Request Handler
Uses a singleton pattern to establish a global way of adding network request to a request queue. Taken from https://developer.android.com/training/volley/requestqueue. Note that the request handlers tend to make calls to the `SharedPrefManager` which requires a current activity content, however since we are in the context of a request handler, we will pass the required context via a function argument.
#### UpdateNotifications()
#### SaveImageToServer(imageData)
#### updateImageList()
#### followUser()
#### changeEmail()
#### changePassword()
#### changeUser()
Makes a POST request to upload-image.php and stores the image into the sql database. Follows multiform data encoding scheme documented https://tools.ietf.org/html/rfc2388 . Sends the imageData as Base64 encoded string in the body.
## Constants
Defines a set of constants to be used through the entire program.
