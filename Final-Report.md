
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

 1. In principle, you cannot go out during a game, but if someone goes out during a game, the game is stopped.
 2. Last person has only 1 chance for matching the answer.
 3. The sequence is random and it is delivered to players when they entered the game.
 4. The time given for each team is 100 seconds. Each team members share this time in their team.
 5. First person draws a picture by looking the given word and send it to the next person. Next person starts to draw in new paper by guessing what the given word was.
 6. After 100 seconds, the game will end regardless of the order of players.
 7. The same nickname cannot be used.
 <br><br>
 #### Process

***
##### 1. Each users connect IP and enter name select team.
        
`If IP is not connected then user cannot select a team  `
<br><br><img id= "login game panel" src="https://user-images.githubusercontent.com/44569994/49574741-6a58bd80-f984-11e8-928f-5a5f1a0cb6cd.png" width="60%"><br>
      ` If IP is connected then user can enter a name`
<br><br><img id= "ip check" src="https://user-images.githubusercontent.com/44569994/49604238-bfbabc00-f9d0-11e8-93fe-9dfa48cfea00.png"  width="60%"><br>
   `If name is unique then user can select a team`
<br><br><img id="name check" src="https://user-images.githubusercontent.com/44569994/49605972-63a66680-f9d5-11e8-9e40-dbe73448c975.png" width="60%"><br>
`If name is duplicated then the name is not accepted, user selects team until user enters new unique name`
<br><br><img id="name duplicate" src="https://user-images.githubusercontent.com/44569994/49605993-728d1900-f9d5-11e8-873b-fe0d9e61581a.png" width="60%"><br>
##### 2. If one team has more than three members, other users are automatically assigned the other team.
<img id="team" src="https://user-images.githubusercontent.com/44570226/49585321-5ff8ec80-f9a1-11e8-94e0-a90cdbfda1b2.png" width="60%" ><br><br>

##### 3. The game starts after 3 seconds when six player all enter the game and assign team.
`User waits until another users enter the game that satisfies number of game players.`
<img id="game_panel_0" src="https://user-images.githubusercontent.com/44570334/49721894-b4081780-fca6-11e8-841a-c95039bb6b1d.png" width="60%"> <br><br>
##### 4. The sequence is randomly selected and the category is shown to all 3 members.
<img id="game_panel_3" src= "https://user-images.githubusercontent.com/44570334/49722584-72786c00-fca8-11e8-8137-223b3a8760de.png" width="60%" ><br><br>
` But the word is only given to the first user of each team.`
<img id="game_panel_1" src= "https://user-images.githubusercontent.com/44569994/49629477-0938f480-fa2d-11e8-98da-dff11ba5ff12.png" width="60%" ><br><br>
##### 5. The first user draws a picture, and hands over the picture to the next user in the order.
` All users receive same drawing panel`
<br><img id="drawing panel" src= "https://user-images.githubusercontent.com/44569994/49649544-d3b3fb80-fa6c-11e8-8ce6-fbd1383d3201.png" width="60%" ><br><br>
##### 6. The second member draws a picutre by guessing what the drawn picture was and hands over to the last person.
<img id="second user" src= "https://user-images.githubusercontent.com/44569994/49659113-d6bbe580-fa86-11e8-9aa8-e6e5915f06c9.png" width="60%" ><br><br>

##### 7. The last member looks at passed drawing and deduces answer. And if the last person match the answer, get one point.
   ` The chance of answering is only one.`
<br><img id="Last user" src= "https://user-images.githubusercontent.com/44569994/49659112-d6bbe580-fa86-11e8-8937-8094836da7ea.png" width="60%" ><br><br>

##### 8. After the limited 100 seconds, the team with the highest points wins. If point of two team is same, then two teams are draw.
##### 9. And if all players want to restart the game in same member, The game is RESTART.
     
`If one player don't want to restart, then game is over.`
<br><img id="win" src= "https://user-images.githubusercontent.com/44569994/49649549-d44c9200-fa6c-11e8-9b24-ca2df6e10f0b.png" width="30%" ><br><br>
<br><br>
### Example of category
<br><img id="category" src="https://user-images.githubusercontent.com/44569994/49715053-929d3080-fc92-11e8-82bd-afb617666cbe.png" width="60%">

<br><br>
## Information of members
<img id="info" src= "https://user-images.githubusercontent.com/44569994/49694240-06bfd180-fbca-11e8-84a4-1c2992c39f0d.png" width="80%" ><br><br>

<br><br>
## Role of members
![image](https://user-images.githubusercontent.com/44570427/49693730-6c0dc580-fbbe-11e8-8d21-56e4b58466de.png)

