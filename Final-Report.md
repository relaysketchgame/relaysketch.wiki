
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
        
`If IP not connect then user cannot select the team  `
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
` All user receive same drawing panel`
<br><img id="drawing panel" src= "https://user-images.githubusercontent.com/44569994/49649544-d3b3fb80-fa6c-11e8-8ce6-fbd1383d3201.png" width="60%" ><br><br>
##### 6. The second member draws what guess he was and hands over to the last person.
<img id="second user" src= "https://user-images.githubusercontent.com/44569994/49659113-d6bbe580-fa86-11e8-9aa8-e6e5915f06c9.png" width="60%" ><br><br>

##### 7. The last member looks at passed drawing and deduce answer. get one point if the last person match the answer.
   ` The chance of answering is only one.`
<br><img id="Last user" src= "https://user-images.githubusercontent.com/44569994/49659112-d6bbe580-fa86-11e8-8937-8094836da7ea.png" width="60%" ><br><br>

##### 8. After the limited 100 seconds, the team with the highest points wins. if point of two team is same, then two teams are draw.
##### 9. And if all player want to  restart game this member, The game is Restart.
     
`if one player don't want to restart, then game is over.`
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

