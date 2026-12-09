db models 
1. Users
Stores user account and profile information.
Field	Data type	Description
_id (id)	String (PK)	Unique user ID
username	String	Username
email	String	Email address
fullName	String	Full name
avatar	String	Profile picture
coverImage	String	Cover image
password	String	Hashed password
refreshToken	String	Refresh token
createdAt	Date	Creation date
updatedAt	Date	Last update

2. Videos
Stores uploaded video information.
Field	Data type	Description
id	String (PK)	Unique video ID
videoFile	String	Video file URL
thumbnail	String	Thumbnail URL
title	String	Video title
description	String	Video description
duration	Number	Video duration
views	Number	Total views
isPublished	Boolean	Published status
createdAt	Date	Creation date
updatedAt	Date	Last update
owner	ObjectId (FK)	References Users

3. Comments
Stores comments posted on videos.
Field	Data type	Description
id	String (PK)	Unique comment ID
video	ObjectId (FK)	References Videos
content	String	Comment text
createdAt	Date	Creation date
updatedAt	Date	Last update
owner	ObjectId (FK)	References Users

4. Likes
Stores likes on videos, comments, and tweets.
Field	Data type	Description
id	String (PK)	Unique like ID
video	ObjectId (FK)	References Videos
comment	ObjectId (FK)	References Comments
owner	ObjectId (FK)	References Users
createdAt	Date	Creation date
updatedAt	Date	Last update
tweet	ObjectId (FK)	References Tweets

5. Playlists
Stores user-created video playlists.
Field	Data type	Description
id	String (PK)	Unique playlist ID
videos	ObjectId[] (FK)	References Videos
name	String	Playlist name
description	String	Playlist description
createdAt	Date	Creation date
updatedAt	Date	Last update
owner	ObjectId (FK)	References Users

6. Subscriptions
Stores relationships between subscribers and channels.
Field	Data type	Description
id	String (PK)	Unique subscription ID
createdAt	Date	Creation date
updatedAt	Date	Last update
subscriber	ObjectId (FK)	References Users
channel	ObjectId (FK)	References Users

Example:

If User A subscribes to User B:
- subscriber = User A's ID
- channel = User B's ID


7. Tweets
Stores text-based posts created by users.
Field	Data type	Description
id	String (PK)	Unique tweet ID
owner	ObjectId (FK)	References Users
content	String	Tweet content
createdAt	Date	Creation date
updatedAt	Date	Last update


Collection Purpose
User ===>  User accounts
Videos ===> Uploaded videos
Comments ===>	Video comments
Likes ===>  Likes on videos, comments and tweets
Playlists ===> 	Video playlists
Subscriptions ===>	Channel subscriptions
Tweets ===>	Text posts