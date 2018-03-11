### Content of the section:
* [Workflow of Menus](#workflow-of-menus):
  * [Sequence 1](#sequence-1)
  * [Sequence 2](#sequence-2)
  * [Sequence 3](#sequence-3)
* [HUD Analysis](#hud-analysis)

***

## Workflow of Menus

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/UI%20Workflow.jpg)




### Sequence 1
The **INTRO** is characterized by showcasing the logos of Neo Geo, SNK and Visco Games

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/1.jpg) ![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/2.jpg)

After the introduction the player is taken to a **2 Player Gameplay**, after a certain amount of time, they are taken to the **Title**, and after another while we can see the **Player Ranking** list, all of this happens while the game invites the player to introduce a coin (except for the **Player Ranking** stage). After that, "**Player Ranking**" loops back to **2 Player Gameplay**, and these 3 stages will continue to appear as long as no coins are introduced.

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/3.jpg) ![returns](https://github.com/ofaura/Andro_Dunos/blob/master/images/4.jpg) ![to life](https://github.com/ofaura/Andro_Dunos/blob/master/images/5.jpg)




### Sequence 2 
If at any point during the loop a coin is introduced the game takes us to another "Title" screen (**Title: Start**), which differs from the previous since it doesn't invite player to introduce a coin, but instead it invites them to press the button to proceed to the next stage. If the button is pressed, the player proceeds to the next stage, if the player does nothing, the game will automatically proceed for them in 30 seconds. In the **Instructions** stage, the player is showed how to play the came, what buttons to press. This stage will end when the game is done explaining how to play or when the player presses a button to skip the instructions, after this a cutscene appears whuich can also be skiped.

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/6.jpg) ![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/7.jpg)






### Sequence 3

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/senpai.jpg)

At the beginning of this sequence we are introduced to **What Stage the Player will start** (if we come after the cutscene we are at stage 1). After that, the **Actual Stage** begins, if we manage to beat a level the gameplay pauses and the game shows the player's score and then takes them to **What Stage the Player will start** and then continues to the **Actual Stage** (it basically loops, with the exception of the final boss which has no stage). If we manage to beat the entire game we are taken to the credits, and after these the game starts anew, indicating **What Stage the Player will start** and then proceed with the **Actual Stage**. If at any point during a the **Actual Stage** we die 3 times, the game asks the player if they want to continue (**Continue?**). If they want to do so, then they must press the button and the game automatically resumes where they had previously left off and consumes a coin(if they don't have any coins left, they must introduce one before continuing). If the player doesn't want to continue or they don't have any coins left to introduce, then they must wait 9 seconds (which can be sped up) in order to end the game. After the countdown has ended (and a game over screen appears), the player is invited to introduce their name in the ranking (**Write Name in Ranking**). Once this has ended if the player has no coins left in-game then they are taken back Sequence 1, if they do have coins left then they are taken to Sequence 2

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/8.jpg) ![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/9.jpg)

***


## HUD Analysis
You can check out the sprites of the HUD if you click [here](https://github.com/ofaura/Andro_Dunos/tree/master/Andro_Dunos_Sprites/UI%20%26%20level%20elements).

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/both%20copy.jpg)

    Blue: In this area we have all of each player's information in order to play the game
          properly.

    Red: Indicates the High Score achieved by other players. However if no player has achieved 
         more than 100,000 points then the high score's default is 100,000.

    Green: Indicates the amount of credits left: These are used once you die three times or
           you want a second player. More coins can always be added at any point.

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/omae%20wa.jpg)

    Green: The Type-N (1<=N<=4) indicates what type of arsenal the player is going to use.
           Whenever Type-N appears it means that the player has chosen to change their
           arsenal.

    Blue: A coin can be inserted so another player can join the game, this area indicates
          that.

    Red: It displays each player's current score, it increases when you kill enemies and
         get a special power-up.

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/Super%20%26%202P%20copy.jpg)

    Green: Each tiny spaceship indicates how many more tries you have left.
           Each time you die it will "consume" a tiny spaceship. You can die up to 3 times
    
    Blue: It indicates the ultimate attack charge, in the top we can see a bar that charges,
          indicating when the attack can be used. There is also a visual representation of
          the charge in the spaceship. There are 4 different ultimate attacks.
    
    Red: Showcases that the player 2 to can play, provided that the button is pressed.

![couldn't load image](https://github.com/ofaura/Andro_Dunos/blob/master/images/all%20weapons%20T4%20copy.jpg)

    Green: This indicates the 4 different weapons in each arsenal. Reading from left to write,
           the 1st weapon indicates the primary weapon, the 2nd indicates the secondary weapon,
           the 3rd is the homing missile(constant in all arsenal Types(Type-N)), and the 4th is
           the "defense"(also constant in all arsenals, but each one uses the it differently).

    Red: Specifies which statistics belong to what player (1P or 2P).

Go [back to top](#content-of-the-section).