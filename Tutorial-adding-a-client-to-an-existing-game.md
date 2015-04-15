_Before starting this tutorial, ensure that you have a working Java-8 installation and an IDE that support JavaFX. Then follow the directions for cloning the AIGS repository, as described in [Getting started](Getting-started), and ensure that AIGS is working on your system._

_We then recommend that you work through the [AIGS Tutorial: Creating a new game](Tutorial-creating-a-new-game). This will help you understand how AIGS is structured, and how the client-server communications works._

The best way to create a new client for an existing AIGS game is to begin with an existing client. Create a new project, and copy all classes from the commons, client and Assets packages.

* Note: The communications infrastructure relies on the fully qualified class names of the message classes. This means that the package name for the message classes must remain the same. If the original client defines the message classes in `org.fhnw.aigs.RockPaperScissors.commons`, then your client's messages must also be in this package.

## Altering the user interface

The overall user interface is created by the class `BaseGameWindow` in the AIGS framework. You should not alter this class. However, the playing field of the specific game is part of the game client. Look in the main class of the game client, and find a call to the method `setClientBoard()`. This may look something like this:

    clientGame.setClientBoard(board);

The `board` object is the playing field of the game. Locate where this object was created, for example:

    RockPaperScissorsBoard board = new RockPaperScissorsBoard(clientGame);

This is the class that you want to modify, to change the appearance of the game.

## Creating a computer player

If you want to create a computer player, you will want to replace user interactions with artificial intelligence (AI). This is what AIGS is really all about!

To create a computer player, you will want to do two things:

* Remove the user-interaction from the GUI. The user interaction will generate messages to the server, informing it of the player's move. You will want your computer player to generate similar messages, but from somewhere else in your program. The user interaction will likely look something like this:

            @Override
            public void handle(MouseEvent event) {
                setSelectedPane(RockPaperScissorsSymbol.Paper);
                RockPaperScissorsSelectionMessage msg = new RockPaperScissorsSelectionMessage(RockPaperScissorsSymbol.Paper);
                clientGame.sendMessageToServer(msg);
            }

* Locate the class in the client that extends `ClientGame`. This is the class that receives and processes messages from the server. The most important method in this class is processGameLogic, which receives and reacts to server messages. In an interactive client, this method will display the results of server messages in the GUI. This is where you will tie in your computer player: look at the results from the server, decide on the move your AI wishes to make, and send the appropriate message to the server.

## Example: A computer player for RockPaperScissors

To create a computer player for RockPaperScissors, we will do the following:

* Copy the `commons`, `client` and `Assets` packages into a new project, retaining the existing package names.

* Remove the three event handlers for user selections from `RockPaperScissorsBoard`. Optionally, delete the method `setSelectedPane()`; this method adapts the styles of the selection fields when the user clicks on them, and is no longer needed.

* Currently, the client opens a dialog to display the results of each move. These dialogs would be difficult for the computer player to close, so we eliminate them. These are in method `RockPaperScissorsBoard.nextTurn()`.

* Create a new class: `AIplayer` in package `client`. Create an instance of this class in the constructor of the class `RockPaperScissorsClientGame`. The AIplayer will require a reference to the client-game, in order to send messages to the server. For other games, you may need to pass additional information to the computer player, for example, if you maintain data structures underlying the GUI.

        public class RockPaperScissorsClientGame extends ClientGame {
            private RockPaperScissorsBoard clientBoard;  // Reference to the GUI
            private AIplayer brain; // The AI player
        
            public RockPaperScissorsClientGame(String gameName, String version, GameMode mode)
            {
                super(gameName, version, mode);
                brain = new AIplayer(this);
            }

* In method `RockPaperScissorsClientGame.processGameLogic()`, when a `RockPaperScissorsParticipantsMessage` is received, call the `AIplayer` to make the next move. Note that this will be different for other games, as those games will have different messages and a different server-side game logic.

        @Override
        public void processGameLogic(Message message) {
            ...
            } else if (message instanceof RockPaperScissorsParticipantsMessage) {
                ...
                brain.makeMove();
            } ...
        }

* In method `RockPaperScissorsClientGame.processGameLogic()`, when a `RockPaperScissorsResultMessage` is received, call the `AIplayer` to make the next move. Note that this will be different for other games, as those games will have different messages and a different server-side game logic.

        @Override
        public void processGameLogic(Message message) {
            ...
            } else if (message instanceof RockPaperScissorsResultMessage) {
                ...
                brain.makeMove();
            } ...
        }

* Complete the logic in the AIplayer to calculate the moves, and to send the appropriate message to the server. In this case, we just select randomly - pretty brainless!

        import org.fhnw.aigs.RockPaperScissors.commons.RockPaperScissorsSelectionMessage;
        import org.fhnw.aigs.RockPaperScissors.commons.RockPaperScissorsSymbol;
        import org.fhnw.aigs.client.gameHandling.ClientGame;
        
        public class AIplayer {
            ClientGame clientGame;
        
            public AIplayer(ClientGame clientGame) {
                this.clientGame = clientGame;
            }
        
            public void makeMove() {
                int symbolNumber = (int) (Math.random() * 3.0) + 1;
                RockPaperScissorsSymbol selectedSymbol = RockPaperScissorsSymbol.values()[symbolNumber];
                
                RockPaperScissorsSelectionMessage msg = new RockPaperScissorsSelectionMessage(selectedSymbol);
                clientGame.sendMessageToServer(msg);
            }
        }

That's it! The challenge, of course, is to make your computer player intelligent.