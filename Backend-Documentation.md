# Following a User (POST -> follow.php)
Provide the usernames of the user that is following someone(followerUser) and of the user that is being followed(followedUser). The follower will now have its followedPostedPicture column updated whenever that user posts new content.\
*SQL implementation:*\
Each user has a isFollowedBy column, it contains the ids of the users that must be notified when this user posts new content.

# Notification System (GET -> getNotification.php)
Provide the id of a user to get its notifications. It returns a string enumerating what followed users have posted new contents. Upon successful consultation of the followedPostedPicture column, it is reset to none. \
*SQL implementation:*\
Whenever a user X posts new content, all ids in the isFollowedBy column of X will have their followedPostedPicture column updated to contain X. 