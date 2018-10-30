![](![abc](https://user-images.githubusercontent.com/44570226/47697073-d8ef8080-dc4c-11e8-861a-6e07bf1d2411.png))
**0. category**
* 속담 : 가는 날이 장날이다, 금강산도 식후경, 뛰는 놈 위에 나는 놈 있다, 꿩 대신 닭, 꿩 먹고 알 먹기, 낫 놓고 기역자도 모른다, 내 코가 석 자, 누워서 침 뱉기, 등잔 밑이 어둡다, 마른 하늘에 날벼락, 바늘 도둑이 소 도둑 된다, 보기 좋은 떡이 먹기도 좋다, 새발의 피, 식은 죽 먹기, 열 번 찍어 아니 넘어가는 나무 없다, 열 길 물 속은 알아도 한 길 사람 속은 모른다, 수박 겉 핥기, 세 살 버릇 여든까지 간다, 밑 빠진 독에 물 붓기, 배보다 배꼽이 더 크다 
* 음식 : 자장면, 떡볶이, 피자, 핫도그, 소떡소떡, 아이스크림, 감자튀김, 김밥, 햄버거, 조각케이크, 월남쌈, 
* 영화 : 반지의제왕 , 스타워즈 , 도둑들 , 해운대 , 신과함께 , 해리포터 , 괴물
* 과일 : 사과 , 포도 , 바나나 , 수박 , 메론 , 참외
* 사자성어 : 새옹지마 , 오매불망 , 죽마고우 , 대기만성 , 과유불급
* 동물 : 원숭이 , 강아지 , 고양이 , 코끼리 , 기린 , 호랑이 ,사자
* 사물: 마우스, 양말, 거울, 인형, 침대, 휴지
* 직업: 경찰관, 변호사, 택배기사, 선생님, 의사, 소방관

2. Contents (Server - Client)

   [server -> client]
 
     category(the type of words), words , send picture to other players, chatting , score
 
   [client -> server]

     nickname, team information, picture drawn by self, time

3. Key features
* play in different place : I had seen a similar game in an entertainment program. The game we designed need not play in the same place as the game we did in the entertainment program. All 6 users can play game in different places.
* entertaining : You could have more fun and entertaining because it is a game that communicates with other people, not a personal game that reaches a level or perform any mission.
* convenient : The users can play the game with his/her computer without needing any pen or paper. The server manages and provides everything that needed for the game.
* GUI : We are to be aware of the remaining time using GUI visualized.
* time bomb : The game is forcibly terminated after 100 seconds given to each team.
* chatting is flexible : Block chatting while the user is drawing not to sharing answers.

4. Required technology
* socket() : use socket for communication (sending pictures, chatting)
* thread() : separate players in two teams also in players.
* java swing 
		- text field : type the nickname of players
		- button : select the team
* graphics : draw picture
* save picture as an image : park chan bin's c: folder
* timer
	- timer
5. Role of member

* Kim jin kyum : final presentation, implementing the function of score.

* Jeong eun seo : final report, responsible for wiki page, implementing the function of timeout.

* park chan bin : proposal presentation, implementing the function of draw.

* Cho so young : responsible for manage GitHub , implementing function of socket.
