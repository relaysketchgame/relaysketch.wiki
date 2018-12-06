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
1. Each users connect IP and enter name select team.
       <br>* If IP not connect then user can't enter name
![gamepanel](https://user-images.githubusercontent.com/44569994/49574741-6a58bd80-f984-11e8-928f-5a5f1a0cb6cd.png)
![ipmatch](![gamepanel](https://user-images.githubusercontent.com/44569994/49575373-e0115900-f985-11e8-80dc-95c6887a25b8.png))
1. If one team has more than three members, other users are automatically assigned the other team.
1. The game starts After Three second six player all enter game and assign team.
 1. Randomly selected categories from 1 to 6 are shown to all members.
 1. Show word within categories only to first user of each team in random order.
    * The order, content of word is same as A and B.
 1. The first user draws a picture, and hand over the picture to the next user in the order.
 1. The second member draws what guess he was and hands over to the last person.
 1. The last member looks at passed drawing and deduce answer. get one point if the last person match the answer.
    * The chance of answering is only one.
1. After the limited 100 seconds, the team with the highest points wins. if point of two team is same, then two teams are draw!
 1. And if all player want to  restart game this member, The game is Restart.
     * if one player don't want to restart, then game is over.







<br><br>
## Member info


<br><br>
## Server to Client
#### Server-Client protocol