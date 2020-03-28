# Following a User (POST[followerUser,followedUser] -> follow.php)
Provide the usernames of the user that is following someone(followerUser) and of the user that is being followed(followedUser). The follower will now have its followedPostedPicture column updated whenever that user posts new content.\
*SQL implementation:*\
Each user has a isFollowedBy column, it contains the ids of the users that must be notified when this user posts new content.

# Notification System (GET[userId] -> getNotification.php)
Provide the id of a user to get its notifications. It returns a string enumerating what followed users have posted new contents. Upon successful consultation of the followedPostedPicture column, it is reset to none. \
*SQL implementation:*\
Whenever a user X posts new content, all ids in the isFollowedBy column of X will have their followedPostedPicture column updated to contain X. 

# Getting a single image (mostly for testing) (GET[id] -> get-image.php)
Provide the id of an image to get it. It returns a image/jpeg header along with the blob so that the data can be interpreted as an image. \
*SQL implementation:*\
The image corresponding to the id sent is fetched.

# Getting multiple images (GET[id, imageIdsAlreadySeen] -> getBatchImages.php)
*IMPORTANT: The imageIdsAlreadySeen param should either be an empty string or a string formatted like so: id1,id2,id3, (must end with a comma)* \
Provide the id of a user to get up to five pictures coming posted by followed users. It returns a json object containing, in its first five indices, an image object that has all the useful data related to the image and the image itself encoded in base64. Providing the ids of the pictures that were already seen will cause it to omit the pictures that correspond to those ids in the response. TODO: Choose pictures from other users once all the pictures from the followed users have been seen. \
*SQL implementation:*\
A list of users that have the given userId in their isFollowedBy column is selected. The pictures posted by this list of users are selected.

# Like an image (POST[userId, imageId] -> like.php)
Provide the id of a user and the image that is being liked. A user can only like the same picture once. The updated like counter of the picture is returned.\
*SQL implementation:*\
The hasLiked column of the user is checked to see if they've liked the picture before. The likes counter of the picture is incremented.