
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

 1. In principle, you cannot go out during a game, but if someone go out during a game, stop the game.`
2. Last person has only one chance for matching the answer.`
 3. the sequence is random and it delivered to players when they entered the game.`
 4. The time given for each team is 100 seconds. each team members share this time in their their team.`
 5. First person draw the picture and send it to next person, next person starts to draw in new paper what he guess what the given word was.`
 6. After 100 seconds, the game will end regardless of the order of players.`
 7. The same nickname cannot be used`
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
 <img id="game_panel_1" src= "https://user-images.githubusercontent.com/44569994/49629477-0938f480-fa2d-11e8-98da-dff11ba5ff12.png" width="60%" ><br><br>
`But the word only to first user of each team in random order.`
<br><br><img id="game_panel" src="https://user-images.githubusercontent.com/44569994/49629313-4a7cd480-fa2c-11e8-8a71-d6f2263171b9.png" width="60%" ><br><br>

##### 5. The first user draws a picture, and hand over the picture to the next user in the order.
##### 6. The second member draws what guess he was and hands over to the last person.
##### 7. The last member looks at passed drawing and deduce answer. get one point if the last person match the answer.
    * The chance of answering is only one.
##### 8. After the limited 100 seconds, the team with the highest points wins. if point of two team is same, then two teams are draw.
##### 9. And if all player want to  restart game this member, The game is Restart.
     * if one player don't want to restart, then game is over.







<br><br>
## Member info


<br><br>
## Server to Client
#### Server-Client protocol
   [server -> client]
  
     category(the type of words), words , send picture to other players, chatting , score ,
     all members names , result from given answer
 
   [client -> server]

     nickname, team information, picture drawn by self , answer



1) Server continue to count the number of users that gets in , also when someone gets out Server also checks it . 

2) Server continue to give members name to users when new users gets in Server sends '<TEAMVIEW>' to users with member.size and member's each name so that users ui can update the joining member.

3) So when the members are all in (6 peoples in) then Server gives clients "<ALLIN>" message to begin the game. give_category("A" or "B") to show users what the category is.

4) Client gets "<ALLIN>" which means user UI count 3 , 2 , 1 and starts. and the sequence of them shows above the chatting zone.

5) only to first user give word which is randomly chosen in the set of given category. It also chosen randomly. and give "<SEND>" and "<START>" , "<SEND>" is for give drawingpanel to user which is in turn and ""<START>"" is for waiting until the send button in drawingpanel is pressed. button is for saving the picture which is drawn and give server message "<send>".

6) If Server get message "<send>" first check which team memeber send it , we seperate the socket and several things by team A and B. So it is neceesary.

7) We specify the users by its sequences so we could send the last user to enter the answer. So if the sending user is 1 and 2 then send user to "<CANVAS>" which is for get the picture user to Server. we gets the byte until is same with sending bytes by user.

8) After "<CANVAS>" we need to give the saved picture to next user. we give a message "<RECEIVE>" to users so that they can get ready for communicate with Server for its picture. Build new socket for download the picture. It also continue to download until the server's sending bytes and user's getting bytes is same. 

9) In this case if the next user is last user in our case third person, we dont need to download or give a drawing panel because that user is for guess what the picture was. so we consider this that last user can only get the answerpanel "<AANSWERSHEET>" or "<BANSWERSHEET>" which makes pop up to third user.

10) user gives back the answer with message "<Aanswer>+answer" or "<Banswer>+answer" and wait for the result from the server. Server gets the message and check it is correct. Server specify team by the second char is A or B and print "<ANSWERCORRECT>" with score up or "<ANSWERWRONG>" and what was the answer. 

11) Then update the scorepanel after sending messages above. After third user type the answer, the given word is changed and the drawing panel goes to first sequence user , repeat this sequence until given timer is over. 



## Technology

