**Login Screen**

On running the UNO app, first, there will be a login screen. Here users can log in to the game or they can create a new account. User can also reset their password by clicking on Forgot password.

**Game Screen**

After successful login, the user will see the game room screen. Here they can edit their profile. They can also see other UNO buddies by clicking on the side menu icon. If they want to sign out, click on Logout(from the side menu). On clicking the "start game" button, the user will wait for the players to join the game. Other players will get the game request, they can either decline or accept. On accepting the request both players will enter the Game Room Screen.

**Game Room Screen**

Now the game will start. At the start each player will get 7 cards, there will a deck and top card. The Player's name will be highlighted in red color if it is their turn. There is also a skip button and exit button.
Skip button: If the player does not want to play, they can skip their turn.
Exit button: If the player wants to quit the game.

Cards are displayed in the horizontal list. Players can scroll to see more cards.

**Libraries used** 

1. Material Design UI
2. Firebase (Auth, Storage, FireStore)
3. Glide
4. CircleImageView
5. Navigation

**Features **

1. Authentication (Login, Register, Reset password).
2. Registration includes User's First name, Last name, Gender, Email, City, Password, Profile pic(Avatar).
3. The sidebar is there to easily navigate to UNO buddies and Sign out.
3. Better UI with Material Design.
4. You can view a list of all the players on the app and their profile information.
5. You can edit any of your profile information including email with ease.
6. Images are displayed asynchronously by the Glide library.
7. Using Firestore to manage the game data and signaling between the different players.
8. Each user is only able to see their cards, and the top card on the discard pile. The user is also able to draw 1 card during their turn.
9. The game is played by the two users and ends when a user finishes their cards.
10. The app is clearly indicating who's turn is it by highlighting their name in red.



**Database design** 

Using Firebase
2 Collections - (Profiles, Game)

_Profiles_ contain all of the User information including the Photo Reference of the User's profile pic which links it to the unique Firebase storage file.
Data fields - first name, last name, email, city, gender, photo ref 

The _game_ contains all the information about the game.
Data fields - created At, status (of the game- created, started, finished), players information(id, name, avatar pic), players deck, table deck, used cards, top card, winner

