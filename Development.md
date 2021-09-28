
Libraries used -
Material Design UI
Firebase (Auth, Storage, FireStore)
Glide
Google Maps v2
Google AutoComplete
Google Places
CircleImageView
Navigation
PrettyTime
Features -
Authentication (Login, Register, Reset password).
Registration includes User's First name, Last name, Gender, Email, City, Password, Profile pic.
Bottom Navigation Tab to easily navigate to Users list, Chatroom, Profile, and Sign out.
Better UI with Material Design.
You can create and name a chatroom with ease.
Get chats from other users inside a chatroom in real time.
Get updated list of current users viewing a particular chatroom in real time.
You can like any chat not posted by you.
You can delete any chat posted by you.
Number of likes on a chat is updated in real time.
You can view list of all the users on the app and their profile information.
You can edit any of your profile information including email with ease.
Images are displayed asynchronously by the Glide library.
Request and Offer rides to users in chatroom.
View your rides history.
Send your current location in the chat.

Database design -
Using Firebase
5 Collections - (Profiles, Chatrooms, Ride req, Ride offer, Trips)

Profiles contains all of the User information including the Photo Reference of User's profile pic which links it to the unique Firebase storage file.

Data fields - firstname (string), lastname (string), email (string), city (string), gender (string), photoref (string/null)

Chatroom contains all of the Chatroom information including the Chats as a sub-collection.
Data fields - name (string), created_at (server timestamp), created_by (string), viewers (array), chat (collection)

Chat collection contains all the chat information inside selected chatroom.
Data fields - content (string), created_at (server timestamp), likedBy (array)