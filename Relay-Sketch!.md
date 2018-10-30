![abc](https://user-images.githubusercontent.com/44570226/47697159-2cfa6500-dc4d-11e8-994f-ebda4ea4048c.png)


**0. Main goal**
* To implement relay sketch game using the network socket programming



**2. Contents (Server - Client)**

   [server -> client]
 
     category(the type of words), words , send picture to other players, chatting , score
 
   [client -> server]

     nickname, team information, picture drawn by self, time


**3. Key features**
* play in different place : I had seen a similar game in an entertainment program. The game we designed need not play in the same place as the game we did in the entertainment program. All 6 users can play game in different places.

* entertaining : You could have more fun and entertaining because it is a game that communicates with other people, not a personal game that reaches a level or perform any mission.

* convenient : The users can play the game with his/her computer without needing any pen or paper. The server manages and provides everything that needed for the game.

* GUI : We are to be aware of the remaining time using GUI visualized.

* time bomb : The game is forcibly terminated after 100 seconds given to each team.

* chatting is flexible : Block chatting while the user is drawing not to sharing answers.


**4. Required technology**
* socket() : use socket for communication (sending pictures, chatting)

* thread() : separate players in two teams also in players.

* java swing 
		- text field : type the nickname of players
		- button : select the team
* graphics : draw picture

* save picture as an image : park chan bin's c: folder

* timer
	- timer


**5. Role of member**

* Kim jin kyum : final presentation, implementing the function of score.

* Jeong eun seo : final report, responsible for wiki page, implementing the function of timeout.

* park chan bin : proposal presentation, implementing the function of draw.

* Cho so young : responsible for manage GitHub , implementing function of socket.

**6. Time line**

![timeline](https://user-images.githubusercontent.com/44569994/47705694-a5235380-dc6a-11e8-8987-b003eebd387c.png)
