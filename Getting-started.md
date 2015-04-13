## Finding AIGS

The [AIGS project is on GitHub](https://github.com/brad-richards/AIGS) (search for FHNW AIGS).

* Right, you're reading this document on GitHub, so why say this? Because this document is also distributed separately.

![AIGS is on GitHub](https://github.com/brad-richards/AIGS/blob/gh-pages/images/gettingStarted/FindAIGS.png)

## Cloning the AIGS repository

* To clone with GIT: `git clone https://github.com/brad-richards/AIGS.git` The AIGS projects will be in the AIGS directory.

* To clone with SVN: `svn checkout https://github.com/brad-richards/AIGS` The AIGS projects will be in the AIGS/Trunk directory.

![Cloning AIGS](https://github.com/brad-richards/AIGS/blob/gh-pages/images/gettingStarted/CloneAIGS.png)

## Import the Eclipse (or Netbeans) projects

Create a new workspace in the AIGS directory (AIGS for Git, or AIGS/trunk for SVN).

Import existing projects. In Eclipse, for example, use the following steps:

* File : Import : General : "Existing projects into workspace"

* "Browse" should show the current, correct directory. Click "OK"

* You will see a list with lots of projects. If you are only going to be working on games (i.e., not on the AIGS platform itself), then check only projects in "Ready-to-go"

    * If you intend to complete the tutorial, be sure to _uncheck_ the Rock-Paper-Scissors project. Why? Because you will create and complete this project in the tutorial.

* Click "Finish" and the projects should appear in your workspace.

![Importing the AIGS projects](https://github.com/brad-richards/AIGS/blob/gh-pages/images/gettingStarted/ImportAIGS.png)

## Start the server and test with two clients

Start the server: In the project `AIGS Server`, open package `common` and run `Main.java`.

![Start the AIGS server](https://github.com/brad-richards/AIGS/blob/gh-pages/images/gettingStarted/StartAIGS.png)

You should now see the main AIGS window. At the top, it displays your current, public IP address. Assuming your firewall allows it, the server will accept connections both over the public IP address and over localhost (127.0.0.1). The default port number is 25123; this can be changed in the settings window (gear icon at the top-right). When you are ready, click "Start AIGS".

![The AIGS server window](https://github.com/brad-richards/AIGS/blob/gh-pages/images/gettingStarted/RunningAIGS.png)

Now go to the `TicTacToe` project, open the `client` package and run `TicTacToeMain.java`. Repeat this, so that you have two TicTacToe clients displayed on your screen.

* In one client, enter a name for the party (the game), and a name for the player, then click "Create New Game".

* In the other client, enter the same name for the party, a different name for the player, and click "Join Game".

Both clients should fade to dark-grey. In the first client, click in the field to place an 'X'. Then it's the second client's turn.

![The TicTacToe client](https://github.com/brad-richards/AIGS/blob/gh-pages/images/gettingStarted/TicTacToe.png)

If you can play a game of TicTacToe, then AIGS is working correctly. At this point, you may want to follow the AIGS tutorial, to create a simple game.