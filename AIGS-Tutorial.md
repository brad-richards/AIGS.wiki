_Before starting this tutorial, ensure that you have a working Java-8 installation and an IDE that support JavaFX. Then follow the directions for cloning the AIGS repository and ensure that AIGS is working on your system._

This tutorial shows how to create a simple game in AIGS, using JavaFX for the client. This is a two-player implementation of [Rock-Paper-Scissors](http://en.wikipedia.org/wiki/Rock-paper-scissors). The finished code is present in the AIGS repository. However, to best understand how to use AIGS, we suggest that you follow the steps described here, to actually create the code yourself.

In order to better show the client-server communication, a game will consist of three rounds. Each round is worth one point. After the three rounds are over, each player will have between 0 and 3 points; the player with the most points is declared as the winner.

## Layout

The GUI is relatively simple: the game requires clickable fields for rock, paper and scissors. It must display what the opponent chooses (of course, this is only shown after the user has made a selection). Finally, the client must display the points that the two players have earned.

![Rock-Paper-Scissors Layout](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/Layout.png)

There are many possible ways to create the GUI: VBox/HBox, GridPane, perhaps a BorderPane. The solution in this tutorial uses GridPanes, with a visual separatior between the player's and the opponent's information.

After each move, the client should display a notification about the winner. After accepting this notification, the next round begins. This game logic is managed by the server; the client is only responsible for the display.

## Prepare new project

asdfasdfasdfasdf