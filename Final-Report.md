
## Main Goal
To implement Relay Sketch game using the network socket programming
<br><br>
## Relay Sketch
#### What is Relay Sketch?
* It is a game in which team members draw and pass the drawing in the prescribed order.
<br>And the last person matches the answer after seeing the drawing.
<br>The games we designed follow the steps below.`
<br><br>
#### Game Rule

***

 1. In principle, you cannot go out during a game, but if someone go out during a game, stop the game.
 2. Last person has only one chance for matching the answer.
 3. the sequence is random and it delivered to players when they entered the game.
 4. The time given for each team is 100 seconds. each team members share this time in their their team.
 5. First person draw the picture and send it to next person, next person starts to draw in new paper what he guess what the given word was.
 6. After 100 seconds, the game will end regardless of the order of players.
 7. The same nickname cannot be used
 <br><br>
 #### Process

***
##### 1. Each users connect IP and enter name select team.
        
`If IP not connect then user can't enter name `
<br><br><img id= "login game panel" src="https://user-images.githubusercontent.com/44569994/49574741-6a58bd80-f984-11e8-928f-5a5f1a0cb6cd.png" width="60%"><br>
      ` If IP connect then user can enter name`
<br><br><img id= "ip check" src="https://user-images.githubusercontent.com/44569994/49604238-bfbabc00-f9d0-11e8-93fe-9dfa48cfea00.png"  width="60%"><br>
   `If name is unique then user can select team`
<br><br><img id="name check" src="https://user-images.githubusercontent.com/44569994/49605972-63a66680-f9d5-11e8-9e40-dbe73448c975.png" width="60%"><br>
`If name is duplicate then the name is not accepted, user select team until user enter new unique name`
<br><br><img id="name duplicate" src="https://user-images.githubusercontent.com/44569994/49605993-728d1900-f9d5-11e8-873b-fe0d9e61581a.png" width="60%"><br>
##### 2. If one team has more than three members, other users are automatically assigned the other team.
<img id="team" src="https://user-images.githubusercontent.com/44570226/49585321-5ff8ec80-f9a1-11e8-94e0-a90cdbfda1b2.png" width="60%" ><br><br>

##### 3. The game starts After Three second six player all enter game and assign team.
`User wait until another users enter game so satisfy number of game players.`
<img id="waiting" src="https://user-images.githubusercontent.com/44569994/49628989-8c0c8000-fa2a-11e8-98ce-6e7dc17dfaa7.png" width="60%" ><br><br>
##### 4. Randomly selected sequence  and category from 1 to 3 are shown to all members.
<img id="game_panel_3" src= "https://user-images.githubusercontent.com/44569994/49629316-4bae0180-fa2c-11e8-8f8c-3b957fe8ffae.png" width="60%" ><br><br>
` But the word only to first user of each team in random order.`
<img id="game_panel_1" src= "https://user-images.githubusercontent.com/44569994/49629477-0938f480-fa2d-11e8-98da-dff11ba5ff12.png" width="60%" ><br><br>
##### 5. The first user draws a picture, and hand over the picture to the next user in the order.

##### 6. The second member draws what guess he was and hands over to the last person.
##### 7. The last member looks at passed drawing and deduce answer. get one point if the last person match the answer.
   ` The chance of answering is only one.`
##### 8. After the limited 100 seconds, the team with the highest points wins. if point of two team is same, then two teams are draw.
##### 9. And if all player want to  restart game this member, The game is Restart.
     `if one player don't want to restart, then game is over.`


<br><br>
## Member info &Role



<br><br>

## Technology 
 ##### * Chatting(): Before entering a limited number of users, all users can chat through the chatting panel. Clients can chat with others when you are not drawing a picture even after the game starts. However, the clients who are drawing can’t chat with others. <br>

##### * Store and send pictures(): The game is started, the “wait” picture is displayed until the picture drawn by the person in front comes. The client draws a picture and stores it in client_paint.png. Client send the picture that he/she drawn to the server and the server stored in server_get.png. Pass the picture named server_get.png to the client and stores named as client_get.png. The client draws a picture while seeing client_get.png. the drawing is saved as an update in client_paint.png. <br>
* Paint(): Paint has six functions. There are thickness, eraser, pencil, all clean, color selection and send the picture. THICKNESS is in menu using JMenu and there are four thicknesses which is 2, 4, 6 and 10. ERASER is a function to erase a picture and PENCIL is a function to draw a picture. ALL CLEAN erases all pictures that you drawn using reset. Color is a function to select the desired color. It is made using JColorChooser.  When client press the save button, the drawing is saved in the client’s file. <br>
* Timer(): The time given to each team to play a game is 100 seconds. Team A and team B play the same game for 100 seconds. For 100 seconds, the first user of each team draws a picture seeing the given word, second user sees the pictures drawn by the front person and draws and the last user guess the word. <br> 
* GUI swing(): in the login window, buttons are visible when information is entered. the panels are made using images. If the chat window is beyond the visible portion of the screen, set all chats to be visible with JScrollPane and setLineWrap. In addition, we also implemented right GUI for each situation. <br>
* Restart(): when the game is over after 100 seconds, ask all clients whether to restart the game. The client responds by pressing the “YES” or “NO” button. If clients answer “No”, the game doen’t restart. All the clients response “YES”, the game would be restart. <br>
* Namelist update(): There are two hash map. One is for team A and the other is for team B. Whenever a user enter, insert the user’s name into a user team’s hash map. When the user out, the name of the user in the hash map is deleted. Thus, the name in the hash map immediately update the current user’s input and output. <br>
* Distinguish correct answer(): Provide a popup panel to the last person on each team to answer the word. When the client writes the answer to the pop-up, it sends to the server and confirms that it matches with the given word. If the client matches the answer, the panel pops up with “The answer is correct!”. If the client doesn’t match the answer, the panel pops up with the correct answer. <br>
* Score(): If the client says the answer and the answer is correct, give a one point. The server updates the scores for all users on each team using PrintWriter. <br>
* Result(): compares the scores obtained by each team, showing the “WIN” panel to the winning team, and the “LOSE” panel to the losing team. If two teams are drawn, show “DRAW” panel to all clients. <br>
