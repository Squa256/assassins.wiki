# Putting the “Ass” in Assassination… Twice

### Overview
Assassination will manage games of the live-action version of “Assassination” (also known as Gotcha, Assassins, KAOS, Juggernaut, Battle Royal, Paranoia, Killer, Elimination, or Circle of Death). The web app will manage multiple games with each user having an individual login and personalized homepage displaying their next target.

### Gameplay
Assassination involves a group of players who all receive a target (another game player) at the start of the game. Within each round, a player must either kill or be killed to avoid stagnation and automatic elimination from gameplay. If a player is killed, they are immediately eliminated from the game after confirming the assassin’s report of their death. When a player kills their target, they must report the kill and take over their victim’s target upon kill confirmation. In the instance of stagnation, a player is eliminated and their assassin takes over their target.

### Kill/Stagnation Case (1 player killed)
![](http://i.imgur.com/3X9pkA1.png)

### Kill/Stagnation Case (2 players stagnate)
![](http://i.imgur.com/CmcDYem.png)
         

### New User Sign-Up
A new user can register using their email or Facebook and will specify a password when creating a new account. Users must enter brief profile information to help their targets locate them and will thus be required to upload a profile photo (for email users) and enter their major. From there, they can search for a game by title or enter a specific game URL. A user must send a request to the game admin who will then approve or deny the new player. A user may join multiple games and their targets will displayed on their homepage. As well, a user may remove themselves from a game at any time and their request will be treated as a kill.

**Admin:**
game creators are automatic admins and can add additional admins if desired. These users have the ability to confirm/deny protested kills, end a game, and remove users. 

**User Profile Information:**   
Username   
Password   
Email   
Profile photo    
Major   
Games playing in   
Kills per game
Total kill count   
Total game win count   

**Player Information (what the game knows about a user):**    
Alive or dead status   
If dead, confirmed or unconfirmed death   
Kill count   
Target    
Admin or non-admin   
Confirmed or pending 

###New Game Creation
A user may create a new game at any time. When generating a new game, the user must enter a Title and an optional Description. As well, they must specify the number of days each round will be, the game start date (same as the last day new users may join the game), the player number cap if desired and the usernames of any users they would like to initially invite to the game. Each game will have a unique URL and title that can be used to invite new players prior to the game start date

**New Game information:**   
Name  
Description  
Registered Players  
Player cap  
Start date   
End date  
Days per round   
Additional admins
Player approval preference (can strictly admins confirm users or all players)

**Current Game Information:**   
List of registered Users   
Target assignments    
Start date   
End date   
Days per round   
List of Alive Users   
List of Dead Users   

###Let the Game Begin
Initial assignments will be randomized and every player will receive their target for the round and have an initial kill count of 0. As well, they will be told of the round start date and reminded of the game rules. Users will be notified of their target via email and may visit the site at any time to see their target’s name and profile, their kill count and the round’s end date.

###Reporting a Kill
When a user completes a kill, they must login into the site and report their assassination. Once a kill is reported, their target is assumed dead unless the kill is protested within 24 hours. If a kill is protested, the admin must login and either confirm or deny the kill and the victim will either continue play or be removed accordingly. Following confirmation, the user will be assigned the target of their old prey.

###Stagnation
When a round ends, the system will check for any users who neither killed their target nor were killed. These users will be eliminated from gameplay and the assassin who was targeting them will take over their target. In the case of stagnation chaining (aka their new target also stagnated) the target assignment will continue down the chain until a valid target is found. If no such valid target exists, redistribute all targets until each User has a valid target.

###Let the Games… End.
When the final target is killed, the last player standing declares victory and the game ends. The game manager then has the ability to restart the game with the same original players.

###Views
**Login/Welcome**  
Brief introduction to the game  
Option to login if someone is an existing user  
Option to create a new user  

**Create New User**  
Fields for the "User Profile Information" options seen [here](https://github.com/Squa256/assassins/wiki/Spec#new-user-sign-up)  

**User Profile**  
Displays the "User Profile Information" seen [here](https://github.com/Squa256/assassins/wiki/Spec#new-user-sign-up)  

**User Homepage**  
Displays the user's games and current targets.  
Option to create a new game  

**Game**  
Number of registered users  
Start date  
End date  
List of dead (obituaries?)