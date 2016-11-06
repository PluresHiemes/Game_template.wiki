# How Phaser works

If you look at the game template I have provided, you should see files something like this:

![file tree](https://github.com/PluresHiemes/Game_template/blob/master/Screen%20Shot%202016-11-03%20at%2012.39.52%20PM.png) 

TiledGame is the name of the file folder you are working in and everything under it lives inside the folder. 
The main thing we need to worry about are inside the **js folder:**  Phaser.min.js,main.js, Boot.js, Preload.js, and Game.js ( you should also have a  MainMenu.js) 

These files contain all the code that makes up you game. The key concept is that Phaser uses something called a **State Manager** which allows you to break up your game into manageable chunks called states.
## States


Think of states in your game as being like chapters in a book. Each one having a specific designated task. Some common examples of states include:
• A preloader
• A main menu
• A level selection screen
• An intro sequence or story screen • A game level
• The game over sequence
• A high score screen
• An in-game weapon or items shop • A Boss Fight

The list goes on (Interphase 5).

Looking at our file tree again, Notice we have 4 states: Main.js, Boot.js, Preload.js, MainMenu.js, Game.js.

Each one of these functions has serves a specific purpose in the making of our game.

For example 
Main.js creates the game, add your states to the State Manager and in ,line 9, moves the game to the next state: Boot

![main.js example](https://github.com/PluresHiemes/Game_template/blob/master/Screen%20Shot%202016-11-03%20at%202.26.54%20PM.png)

Thats look like this 

``
        TopDownGame.Game = function () {};
        TopDownGame.Game.prototype = {
            create: function () {
                //code
            }
 
            , update: function () {
                //code

            }
        };``

This is an example of a state. The first line create a function called Game and the following provides the methods inside the function.