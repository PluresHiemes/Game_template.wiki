# Step 1

Create a new file. Call it MainMenu.js

# Step 2

Add this Line of code to your **index.html**. Add it were all other <script>...</script> tags are that 

    <script type="text/javascript" src="js/MainMenu.js"></script> 

# Step 3

Add a line like this to  Main.js

    'YourGameName'.game.state.add('MainMenu', 'YourGameName'.MainMenu);

For example, if your game name is TopDownGame the line of good will look like:

    TopDownGame.game.state.add('MainMenu', TopDownGame.MainMenu);

# Step 4: making the main menu

As is your code stands inside 

Refer to my state creation page in the page called "how to phaser". Your MainMenu State should only have a **create** and an **update** method. all the images you will use should be loaded in your Preload.js file.



