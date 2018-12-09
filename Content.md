## Server to Client
<img src="https://user-images.githubusercontent.com/44569994/49694390-9ebeba80-fbcc-11e8-9be2-f02daf7d3a55.png" width="60%">

   [server -> client]
  
     category(the type of words), words , send picture to other players, chatting , score ,
     all members names , result from given answer  name list 
 
   [client -> server]

     nickname, team information, picture drawn by self , answer

<br>

## Relay sketch Server-Client Protocol
`The all server messages format are <UPPERCASE>` 

> ###### < SUBMITNAME > < SUBMITTEAM >: select name or team.<br>
> ###### < NAMEACCEPTED >: specify name is unique.<br>
> ###### < GAMEFRAME >: show game panel.<br>
> ###### < ALLIN > <SEQUENCE>  < GIVECATEGORY > < GIVEWORD > < TEAMVIEW >: setting game. <br>
> ###### <SEND> < START >: show drawing panel.<br>
> ###### < RECEIVE > < CANVAS >: sending picture<br>
> ###### < SCORE > < Aanswer >< Banswer > < ANSWERCORRECT > < ANSWERWRONG >: update score<br>
> ###### < AANSWERSHEET > < BAANSWERSHEET >: send answer panel.<br>
> ###### < OUT >: finish game.

***

##### 1.Server continue to count the number of users that gets in , also when someone gets out Server also checks it . 

##### 2. Server continue to give members name to users when new users gets in Server sends < TEAMVIEW > to users with member.size and member's each name so that users ui can update the joining member.

##### 3. So when the members are all in (6 peoples in) then Server gives clients < ALLIN > message to begin the game. give_category("A" or "B") to show users what the category is.

##### 4. Client gets < ALLIN > which means user UI count 3 , 2 , 1 and starts. and the sequence of them shows above the chatting zone.

##### 5. only to first user give word which is randomly chosen in the set of given category. It also chosen randomly. and give < SEND > and < START > , < SEND > is for give drawingpanel to user which is in turn and < START > is for waiting until the send button in drawingpanel is pressed. button is for saving the picture which is drawn and give server message "< send >".

##### 6. If Server get message < send > first check which team memeber send it , we seperate the socket and several things by team A and B. So it is neceesary.

##### 7. We specify the users by its sequences so we could send the last user to enter the answer. So if the sending user is 1 and 2 then send user to < CANVAS > which is for get the picture user to Server. we gets the byte until is same with sending bytes by user.

##### 8. After < CANVAS > we need to give the saved picture to next user. we give a message < RECEIVE > to users so that they can get ready for communicate with Server for its picture. Build new socket for download the picture. It also continue to download until the server's sending bytes and user's getting bytes is same. 

##### 9. In this case if the next user is last user in our case third person, we dont need to download or give a drawing panel because that user is for guess what the picture was. so we consider this that last user can only get the answerpanel < AANSWERSHEET > or < BANSWERSHEET > which makes pop up to third user.

##### 10. user gives back the answer with message < Aanswer >+answer or < Banswer >+answer and wait for the result from the server. Server gets the message and check it is correct. Server specify team by the second char is A or B and print < ANSWERCORRECT > with score up or < ANSWERWRONG > and what was the answer. 

##### 11. Then update the scorepanel after message < SCORE>. After third user type the answer, the given word is changed and the drawing panel goes to first sequence user , repeat this sequence until given timer is over. 
<br><br>
## Key feature
<br><img id="key feature" src="https://user-images.githubusercontent.com/44569994/49694267-96658000-fbca-11e8-91ee-e96b14107cc1.png" width=60%><br><br><br>


***

* **play in different place** : I had seen a similar game in an entertainment program. The game we designed need not play in the same place as the game we did in the entertainment program. All 6 users can play game in different places.

* **entertaining** : You could have more fun and entertaining because it is a game that communicates with other people, not a personal game that reaches a level or perform any mission.

* **convenient** : The users can play the game with his/her computer without needing any pen or paper. The server manages and provides everything that needed for the game.

* **GUI** : We are to be aware of the remaining time using GUI visualized.

* **time bomb** : The game is forcibly terminated after 100 seconds given to each team.

* **chatting is flexible** : Block chatting while the user is drawing not to sharing answers.

* **drawing panel** : User choice thickness,color of pencil.
