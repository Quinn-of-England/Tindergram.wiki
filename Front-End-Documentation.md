# Activities
## Main Activity
### OnCreate()
Called by the android main looper which runs on the main thread
### OnCreateOptionsMenu()

### onOptionsItemSelected()

### followUser()
Makes a POST string request to follow.php. Passes current user and followed user as POST data. 
## Login Activity
### onCreate()
### onBackPressed()
Set the activity to LoginActivity, changing nothing
### loginUser()
Checks if user is logged in from SPM. If so, skip login and start HomeActivity.
If register button is clicked, start RegisterActivity  
Uses findViewById() to get username and password. 
## Register Activity()
## onCreate()
## registerUser()

## Image Activity
### onCreate() 
### pickImageFromGallery()
### CreateImageDataFromURI()
### onActivityResult()
### onRequestPermissionsResult()

## Settings Activity()
## onCreate()
## onCreateOptionsMenu()
## onOptionsItemSelected()

## Change Activities
### ChangeEmailActivity
### ChangePasswordActivity
### ChangeUsernameActivity

# Utility Classes 
## SharedPrefManager
## Request Handler
## Constants

