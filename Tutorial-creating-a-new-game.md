_Before starting this tutorial, ensure that you have a working Java-8 installation and an IDE that support JavaFX. Then follow the directions for cloning the AIGS repository, as described in [Getting started](Getting-started), and ensure that AIGS is working on your system._

This tutorial shows how to create a simple game in AIGS, using JavaFX for the client. This is a two-player implementation of [Rock-Paper-Scissors](http://en.wikipedia.org/wiki/Rock-paper-scissors). The finished code is present in the AIGS repository. However, to best understand how to use AIGS, we suggest that you follow the steps described here, to actually create the code yourself, referring to the finished solution only as necessary.

In order to better show the client-server communication, a game will consist of three rounds. Each round is worth one point. After the three rounds are over, each player will have between 0 and 3 points; the player with the most points is declared as the winner.

## Layout

The GUI is relatively simple: the game requires clickable fields for rock, paper and scissors. It must display what the opponent chooses (of course, this is only shown after the user has made a selection). Finally, the client must display the points that the two players have earned.

![Rock-Paper-Scissors Layout](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/Layout.png)

There are many possible ways to create the GUI: VBox/HBox, GridPane, perhaps a BorderPane. The solution in this tutorial uses GridPanes, with a visual separator between the player's and the opponent's information.

After each move, the client should display a notification about the winner. After accepting this notification, the next round begins. This game logic is managed by the server; the client is only responsible for the display.

## Prepare new project

You can create a new workspace, or work within the existing AIGS workspace. This tutorial assumes that we are working in a completely new workspace. Within this workspace we create a new project "RockPaperScissors".

![Create a new project](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/CreateProject.png)

In order to work with the AIGS platform, this project requires access to the AIGS libraries `AIGS_Commons.jar` and `AIGS_BaseClient.jar`. These libraries are available in the AIGS repository, in subdirectory `Ready-to-go/AIGS Server/dist/lib`. For purposes of this tutorial, working in a completely separate workspace:

* Create the subdirectory `lib` in your project, and copy the two JAR-files into this subdirectory.

* If necessary, refresh the project view in your IDE, so that the files are visible.

* Under project properties, add the two libraries to your build path by clicking "Add JARS", as shown below:

![Reference the AIGS libraries](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/Libraries.png)

## Create the package structure

Create four packages within the project:

* `client` contains the client code

* `server` contains the game logic, and will have to be installed on the AIGS server

* `commons` contains classes common to both client and server; in particular, the communications classes

* `Assets` contains stylesheets, pictures, fonts or other resources used in the GUI. If you will have many assets, you can also create subpackages, for example, `Assets.Images` and `Assets.Stylesheets`.

![Package structure of an AIGS project](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/Packages.png)

## Create required classes

The basic structure of an AIGS game is given by the framework. Create the following classes:

* In package `RockPaperScissors.client` create `Class Main extends Application`
    * The JavaFX main class; contains the main method
    * The contents of this class are nearly identical for all games. If you wish, you can copy it form another AIGS game. We will only change a few lines of code.

* In package `RockPaperScissors.client` create `Class RockPaperScissorsClientGame extends ClientGame`
    * Import class `ClientGame` from package `org.fhnw.aigs.client`
    * This class will be responsible for handling messages from the server.

* In package `RockPaperScissors.server` create `Class GameLogic extends Game`
    * Import class `Game` from package `org.fhnw.aigs.commons`
    * This class will contain the game logic. One instance of this class will manage each running game on the server.

## Create the main method and test the client

Before starting with the detailed implemention, let us first check that everything is working properly. Enter the code below into the Main class, and run the application. You should see a small window saying "Hello, AIGS!".

    package client;

    import org.fhnw.aigs.commons.GameMode;

    import javafx.application.Application;
    import javafx.scene.Scene;
    import javafx.scene.control.Label;
    import javafx.stage.Stage;

    public class Main extends Application {
        // Constants
        public static final String GAMENAME = "RockPaperScissors";
        public static final GameMode GAMEMODE = GameMode.Multiplayer;
        public static final String VERSION = "v1.0";

        /**
        * The main() method is ignored in correctly deployed JavaFX application.
        * main() serves only as fallback in case of problems.
        */
       public static void main(String[] args) {
           launch(args);
       }
    
        /**
         * Start-Methode for JavaFX
         */
        @Override
        public void start(Stage primaryStage) throws Exception {
            Label lblHello = new Label("Hello, AIGS!");
            Scene scene = new Scene(lblHello, 200, 100);
            primaryStage.setScene(scene);
            primaryStage.setTitle("Hello, AIGS!");
            primaryStage.show();
        }
    }

## Using the features of `GameClient`

The abstract class `GameClient` includes all functionality necessary to connect to the AIGS server. Change the contents of the start method to the following:

    @Override
    public void start(Stage primaryStage) throws Exception {
        // Create an instance of a game
        RockPaperScissorsClientGame clientGame = new RockPaperScissorsClientGame(Main.GAMENAME, Main.VERSION, Main.GAMEMODE);

        // Create an instance of a game-window
        BaseGameWindow root = new BaseGameWindow(primaryStage, Main.GAMENAME);
        clientGame.setGameWindow(root);
        
        // Load a stylesheet (only if you have created one!)
        //root.getStylesheets().add("/Assets/Stylesheets/RockPaperScissors.css");
        
        // Create an instance of the game-board (currently just a placeholder
        Label lblGameBoard = new Label("The game board");

        // Initialize the game
        root.InitGame(lblGameBoard, clientGame);
    }


_Note: You may have to ensure that the correct constructors are implemented in `RockPaperScissorsClientGame` and `GameLogic`. Your IDE will implement these for you; the default implementation is fine._

When you start the game, you will now be presented with an options window.

![Client options window](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/InitialGameOptions.png)

When you click "save and close", the settings are saved in `ClientConfig.xml`. You will then see the start-screen of the game, familiar from the TicTacToe game.

## Creating the commons classes

In the commons package, we will create three message classes and two enumerations, as described below.

Note that AIGS uses XML for client-server communication. Any class whose objects are transmitted must contain annotations indicated how they are to be encoded in XML. You will see these annotations in the code below.

* `enum GameState` defines the possible results of a players move. There are four possibilities: None, Win, Lose, or Draw.

        import javax.xml.bind.annotation.XmlRootElement;
        
        @XmlRootElement(name = "GameState")
        public enum GameState { None, Win, Lose, Draw }

* enum RockPaperScissorsSymbol defines the possible player moves: scissors, rock, paper, or none.

        import javax.xml.bind.annotation.XmlRootElement;
        
        @XmlRootElement(name = "RockPaperScissorsSymbol")
        public enum RockPaperScissorsSymbol { None, Rock, Paper, Scissors }

* `Class RockPaperScissorsParticipantsMessage extends Message`
    * `Message` is in package `org.fhnw.aigs.commons.communication`
    * This message class is used by the server to transmit the names of all players to all clients.

            @XmlRootElement(name = "RockPaperScissorsParticipantsMessage")
            public class RockPaperScissorsParticipantsMessage extends Message {
                // RockPaperScissors has only two players
                private Player playerOne;
                private Player playerTwo;
            
                /**
                 * Return the first player
                 * @return Player-Object
                 */
                @XmlElement(name = "PlayerOne")		// Parameter name for XML must be specified for the getter
                public Player getPlayerOne() {
                    return playerOne;
                }
          
                /**
                 * Set the first player
                 * @param playerOne Player-Object
                 */
                public void setPlayerOne(Player playerOne) {
                    this.playerOne = playerOne;
                }
            
                /**
                 * Return the second player
                 * @return Player-Object
                 */
                @XmlElement(name = "PlayerTwo")		// Parameter name for XML must be specified for the getter
                public Player getPlayerTwo() {
                    return playerTwo;
                }
            
                /**
                 * Set the second player
                 * @param playerTwo Player-Object
                 */    
                public void setPlayerTwo(Player playerTwo) {
                    this.playerTwo = playerTwo;
                }
            
                /**
                 * Empty constructor (required)
                 */    
                public RockPaperScissorsParticipantsMessage() { }
            
                /**
                 * Constructor, including player info
                 * @param one first player
                 * @param two second player
                 */
                public RockPaperScissorsParticipantsMessage(Player one, Player two) {
                    super();
                    this.setPlayerOne(one);
                    this.setPlayerTwo(two);
                }    
            }

* `Class RockPaperScissorsSelectionMessage extends Message`
    * `Message` is in package `org.fhnw.aigs.commons.communication`
    * This message class is used by the client to inform the server of a user selection, i.e., the player's move.

            @XmlRootElement(name = "RockPaperScissorsSelectionMessage")
            public class RockPaperScissorsSelectionMessage extends Message {
                private RockPaperScissorsSymbol symbol;  // The selected move
                
                /**
                 * Returns the symbol
                 * @return RockPaperScissorsSymbol-Object
                 */
                @XmlElement(name = "Symbol")		// Parameter name for XML must be specified for the getter
                public RockPaperScissorsSymbol getSymbol() {
                    return symbol;
                }
                
                /**
                 * Set symbol
                 * @param symbol RockPaperScissorsSymbol-Object
                 */
                public void setSymbol(RockPaperScissorsSymbol symbol) {
                    this.symbol = symbol;
                }
                
                /**
                 * Empty constructor (required)
                 */
                public RockPaperScissorsSelectionMessage() { }
                
                /**
                 * Constructor with symbol info
                 * @param symbol Selected symbol
                 */
                public RockPaperScissorsSelectionMessage(RockPaperScissorsSymbol symbol) {
                    super();
                    this.setSymbol(symbol);
                }    
            }

* `Class RockPaperScissorsResultMessage extends Message`
    * `Message` is in package `org.fhnw.aigs.commons.communication`
    * This message class is used by the server to inform the client of the result of a move. A move ends when both players have played, i.e., both have send a `RockPaperScissorsSelectionMessage` to the server.
    * The message is client-specific: the player for one client is the opponent for the other client.
    * The contents of this class depend on the planned GUI and game logic. In reality, this class was developed step-wise along with the game logic and the client. The result is a rather long class, simply because it contains so many getters and setters. _Many of these have been omitted from the code below, but they must exist for all attributes._

            @XmlRootElement(name = "RockPaperScissorsResultMessage")
            public class RockPaperScissorsResultMessage extends Message {
                private RockPaperScissorsSymbol mySymbol;		// Symbol for our moves
                private RockPaperScissorsSymbol opponentSymbol;	// Opponent's symbol
                private int turn;								// Turn number (1, 2, ...)
                private int myPoints;							// Our points
                private int opponentPoints;						// Opponent's points
                private String opponentName;					// Opponent's name
                private boolean isLastTurn;						// Last turn = game over?
                private String turnMessage;						// Result message
                private GameState myState;						// Our status
                
                /**
                 * Returns our symbol
                 * @return Symbol-Object
                 */
                @XmlElement(name = "MySymbol")		// Parameter name for XML must be specified for the getter
                public RockPaperScissorsSymbol getMySymbol() {
                    return mySymbol;
                }
                
                /**
                 * Set our symbol
                 * @param mySymbol Symbol-Object
                 */
                public void setMySymbol(RockPaperScissorsSymbol mySymbol) {
                    this.mySymbol = mySymbol;
                }
                
                --- other getters and setters ---
                
                /**
                 * Empty constructor (required)
                 */
                RockPaperScissorsResultMessage() { }
                
                /**
                 * Constructor with all parameters
                 * @param myState  Our own status
                 * @param lastTurn true, if last turn 
                 * @param mySymbol Our symbol
                 * @param opponentSymbol Opponent's symbol
                 * @param opponentName Opponent's name
                 * @param myPoints Our points
                 * @param opponentPoints Opponent's points
                 * @param turn Turn number
                 * @param turnMessage Result message
                 */
                public RockPaperScissorsResultMessage(GameState myState, boolean lastTurn, RockPaperScissorsSymbol mySymbol, RockPaperScissorsSymbol opponentSymbol, String opponentName, int myPoints, int opponentPoints, int turn, String turnMessage) {
                    super();
                    this.setMyState(myState);
                    this.setIsLastTurn(lastTurn);
                    this.setMyPoints(myPoints);
                    this.setMySymbol(mySymbol);
                    this.setOpponentName(opponentName);
                    this.setOpponentSymbol(opponentSymbol);
                    this.setOpponentPoints(opponentPoints);
                    this.setTurn(turn);
                    this.setTurnMessage(turnMessage);
                }
            }

## Creating the client logic

### Assets

We require six images: pictures of rock, paper, and scissors; an image for winning; an image for losing; and a background. These are placed in `Assets.Images` (if the subpackage exists), or else in `Assets`. For purposes of this tutorial, you can just copy the files from the AIGS respository, from the Rock-Paper-Scissors solution.

We should also create a stylesheet, to improve the appearance of the game. This is places in `Assets.Stylesheets` (if the subpackage exists), or else in `Assets`. Again, for purposes of this tutorial, you can just copy the stylesheet from the AIGS respository, from the Rock-Paper-Scissors solution.

### `Class Main extends Application`

We have already created the main class. We only need very small changes to this class for the final solution. This class contains:

* Three constants expected by the framework, defining the name, version and mode of the game.

* The JavaFX `start` method, to create the GUI.

* The main method, which only calls `launch()`.

The only changes we need to make to the earlier version are to create an instance of the game board, and to uncomment the reference to our stylesheet. Here is the final `start` method:

    public void start(Stage primaryStage) throws Exception {
        // Create an instance of a game
        RockPaperScissorsClientGame clientGame = new RockPaperScissorsClientGame(Main.GAMENAME, Main.VERSION, Main.GAMEMODE);

        // Create an instance of a game-window
        BaseGameWindow root = new BaseGameWindow(primaryStage, Main.GAMENAME);
        clientGame.setGameWindow(root);
        
        // Load a stylesheet (only if you have created one!)
        root.getStylesheets().add("/Assets/RockPaperScissors.css");
        
        // Create an instance of the game-board (currently just a placeholder
        RockPaperScissorsBoard board = new RockPaperScissorsBoard(clientGame);
        clientGame.setClientBoard(board);

        // Initialize the game
        root.InitGame(board, clientGame);
    }


### `Class RockPaperScissorsBoard extends GridPane`

This class sets up the main GUI, following the layout planned earlier. GUI code is long but not terribly interesting, and can best be understood by seeing the final result:

![The finished GUI](https://github.com/brad-richards/AIGS/blob/gh-pages/images/tutorial/RockPaperScissors_GUI.png)

Here is an outline of the class:

            public class RockPaperScissorsBoard extends GridPane {
                private RockPaperScissorsClientGame clientGame;    // ClientGame object
                private GridPane fieldsPane;                       // GridPane for selection fields
                private GridPane opponentPane;                     // GridPane to display opponent's move
                private Label opponentLabel;                       // Label for opponent name and points
                private Label myLabel;                             // Label for our name and points
                private Separator separator;                       // Horizontal line as separator
                private RockPaperScissorsBoardPane opponentField;  // Pane to display opponent's move
                private RockPaperScissorsBoardPane rockField;      // Pane to select rock
                private RockPaperScissorsBoardPane paperField;     // Pane to select paper
                private RockPaperScissorsBoardPane scissorsField;  // Pane to select scissors
                
                /**
                 * Constructor to build main GUI
                 * @param clientGame The ClientGame object for this game
                 */
                public RockPaperScissorsBoard(RockPaperScissorsClientGame clientGame)
                {
                    this.clientGame = clientGame;
                    
                    --- create all GUI objects and place them in the layout ---
                            
                    // Event handlers for the three selection fields
                    
                    rockField.setOnMouseClicked(new EventHandler<MouseEvent>() {
                        @Override
                        public void handle(MouseEvent event) {
                            setSelectedPane(RockPaperScissorsSymbol.Rock);
                            RockPaperScissorsSelectionMessage msg = new RockPaperScissorsSelectionMessage(RockPaperScissorsSymbol.Rock);
                            clientGame.sendMessageToServer(msg);
                        }
                    });                
                    
                    paperField.setOnMouseClicked(new EventHandler<MouseEvent>() {
                        ...
                    });
                    
                    scissorsField.setOnMouseClicked(new EventHandler<MouseEvent>() {
                        ...
                    });
                }
                
                /**
                 * Reset the formatting for all selection fields, then mark the selected one.
                 * If nothing is selected, then this just resets the styles; for example, at
                 * the beginning of a new move.
                 * This makes use of classes defined in the CSS
                 * @param symbol Selected symbol
                 */
                private void setSelectedPane(RockPaperScissorsSymbol symbol)
                {
                    Platform.runLater(new Runnable() {
                    @Override
                    public void run() {
                    	// remove any applied styles
                        rockField.getStyleClass().remove("rockPaperScissorsField");
                        rockField.getStyleClass().remove("rockPaperScissorsFieldSelected");
                        paperField.getStyleClass().remove("rockPaperScissorsField");
                        paperField.getStyleClass().remove("rockPaperScissorsFieldSelected");
                        scissorsField.getStyleClass().remove("rockPaperScissorsField");
                        scissorsField.getStyleClass().remove("rockPaperScissorsFieldSelected");
                        
                        // set style as required
                        if (symbol == RockPaperScissorsSymbol.Paper) {
                            paperField.getStyleClass().add("rockPaperScissorsFieldSelected");
                        } else if (symbol == RockPaperScissorsSymbol.Rock) {
                            rockField.getStyleClass().add("rockPaperScissorsFieldSelected");
                        } else if (symbol == RockPaperScissorsSymbol.Scissors) {
                            scissorsField.getStyleClass().add("rockPaperScissorsFieldSelected");
                        }
                    }});
                }
                
               /**
                 * Update the GUI: symbols and descriptive texts
                 */
                public void updateGUI(RockPaperScissorsSymbol opponentSymbol, GameState myState, RockPaperScissorsSymbol mySymbol, String opponentName, int opponentPoints, int myPoints){ 
                    setSymbols(opponentSymbol, myState, mySymbol);
                    setNamesAndPoints(opponentName, opponentPoints, myPoints);
                }
                
                /**
                 * set the symbol images (ours and opponent's), including overlays to show results
                 */
                public void setSymbols(RockPaperScissorsSymbol opponentSymbol, GameState myState, RockPaperScissorsSymbol mySymbol) {
                    ...
                }
                
                /**
                 * Set the labels containing names and points.
                 */
                public void setNamesAndPoints(String opponentName, int opponentPoints, int myPoints) {
                    ...
                }
                
                /**
                 * Change text in the window header, to the right of the game name.
                 * We access the main window via the ClientGame object
                 */
                public void setHeader(String text) {
                    clientGame.getGameWindow().getHeader().setStatusLabelText(text);
                }
                
                /**
                 * Prepare the client for the next move
                 * @param message Message to display, from previous move
                 * @param lastTurn True if this was the last move of the game
                 */
               public void nextTurn(String message, boolean lastTurn) {
                   if (!lastTurn) {
                	   JOptionPane.showMessageDialog(null, message + "\nClick OK for the next move.", "Move finished", JOptionPane.INFORMATION_MESSAGE);
                   } else { // last move
                	   JOptionPane.showMessageDialog(null, message + "\nClick OK to see the winner.", "Move finished", JOptionPane.INFORMATION_MESSAGE);
                   }
                   // Reset the displayed selections, to prepare for the next move
                   setSymbols(RockPaperScissorsSymbol.None, GameState.None, RockPaperScissorsSymbol.None);
                   setSelectedPane(RockPaperScissorsSymbol.None);
                   setHeader("Waiting for opponent's move...");
               } 
            }

Finally, we have the utility class RockPaperScissorsBoardPane, which is used to display a single symbol (rock, paper or scissors), possibly with an overlay to show win or loss. The details can be found in the tutorial solution; here just an outline:

        public class RockPaperScissorsBoardPane extends Pane {
            private final ImageView symbolImageView;	// Symbol
            private final ImageView overlayImageView;	// Overlay
            
            public RockPaperScissorsBoardPane() {
                super();
                this.symbolImageView = new ImageView();
                this.overlayImageView = new ImageView();
                this.getStyleClass().add("rockPaperScisorsField");
                this.getChildren().add(symbolImageView);
                this.getChildren().add(overlayImageView);
            }
            
            /**
             * Set the symbol (rock, paper or scissors) and the overlay
             * (none, X or check) based on the game status
             */
            public void setSymbol(RockPaperScissorsSymbol symbol, GameState state) {
                ...
            }
        }

### `Class RockPaperScissorsClientGame extends ClientGame`

This class is responsible for the client-side processing of messages received from the server. The key method is `ProcessGameLogic`, which is invoked by the AIGS framework whenever the client receives a message from the server. The messages may be standard types defined by the AIGS framework (e.g., end-of-game), or else are messages defined by this game in the `commons` package.

        public class RockPaperScissorsClientGame extends ClientGame{
            private RockPaperScissorsBoard clientBoard;  // Reference to the GUI
        
            /**
             * Getter for clientBoard
             * @return RockPaperScissorsBoard-Objekt
             */
            public RockPaperScissorsBoard getClientBoard() {
                return clientBoard;
            }
        
            /**
             * Setter for clientBoard
             * @param clientBoard RockPaperScissorsBoard-Objekt
             */
            public void setClientBoard(RockPaperScissorsBoard clientBoard) {
                this.clientBoard = clientBoard;
            }
            
            /**
             * Constructor called to create a new game instance; everything is
             * handled by the constructor in the superclass
             * @param gameName Name of the game
             * @param mode GameMode (SinglePlayer, MultiPlayer)
             * @param version Program version
             */
            public RockPaperScissorsClientGame(String gameName, String version, GameMode mode) {
                super(gameName, version, mode);
            }
        
            /**
             * Process server messages
             * @param message Message from the server; this must be one of
             * the messages defined in the commons pachage
             */
            @Override
            public void processGameLogic(Message message) {
                if (message instanceof GameStartMessage) {
                    gameWindow.fadeOutOverlay();  // Fade in the game board
                } else if (message instanceof RockPaperScissorsParticipantsMessage) {
                     // Set opponent's name, and the header
                    RockPaperScissorsParticipantsMessage msg = (RockPaperScissorsParticipantsMessage)message;
                    if (msg.getPlayerOne().getName().equals(player.getName())) {
                        clientBoard.setNamesAndPoints(msg.getPlayerTwo().getName(), 0, 0); 
                    } else {
                       clientBoard.setNamesAndPoints(msg.getPlayerOne().getName(), 0, 0);
                    }
                    clientBoard.setHeader("Waiting for opponent's move...");
                } else if (message instanceof RockPaperScissorsResultMessage) {
                    // Update the GUI to reflect move result; prepare for next round
                    clientBoard.setHeader("Move is finished");
                    RockPaperScissorsResultMessage result = (RockPaperScissorsResultMessage) message;
                    clientBoard.updateGUI(result.getOpponentSymbol(), result.getMyState(), result.getMySymbol(), result.getOpponentName(), result.getOpponentPoints(), result.getMyPoints());
                    clientBoard.nextTurn(result.getTurnMessage(), result.isIsLastTurn());
                } else if (message instanceof GameEndsMessage) {  // Standard message from AIGS commons
                    // Disable GUI, display end-of-game dialog, end program
                    setNoInteractionAllowed(true);
                    GameEndsMessage gameEndMessage = (GameEndsMessage) message;
                    JOptionPane.showMessageDialog(null, gameEndMessage.getReason(), "Game ends", JOptionPane.INFORMATION_MESSAGE);
                    System.exit(0);
                }
            }
        
            /**
             * Called when the game is ready to start
             */
            @Override
            public void onGameReady() {
                startGame();
                clientBoard.setHeader("Waiting for opponent's move...");
            }    
        }

## Creating the server logic

The server-side logic is implemented in the class `GameLogic`, which is responsible for the overall game handling. For this game, `GameLogic` uses a second class, `RockPaperScissorsTurn`, to represent a player's move.

### Class RockPaperScissorsTurn

This class consists only of attributes relevant to a players turn, plus their getters and setters:

        public class RockPaperScissorsTurn {
            private Player player;                       // Player for this turn 
            private boolean hasTurnFinished;             // Whether the turn is finished
            private RockPaperScissorsSymbol turnSymbol;  // Symbol played (rock, paper, scissors)
            private int points;                          // Points earned
            private GameState turnState;                 // Status for this round (won, lost, etc.)
            private int opponentIndex;                   // Index of the opponent's turn object
        
            --- Constructor, getters and setters ---
        }

### `Class GameLogic extends Game`
    * `Game` is in package `org.fhnw.aigs.commons`
    * The `initialize` method initializes the game, selects the player who will move first, and starts the game
    * The `processGameLogic` method processes messages received from the clients
    * The `checkForWinningCondition` method checks after each received turn, to see if the round is over

Remaining methods in the class are specific to this game, and support the methods listed above. Here are the most important parts of the code:


        public class GameLogic extends Game {
            public static final String GAMENAME = "RockPaperScissors"; // Must match the value in client.Main
            public static final String VERSION = "v1.1";               // Server-logic version
            public static final int MINNUMBEROFPLAYERS = 2;            // Number of players required for a game
            public static final int NUMBEROFTURNS = 3;                 // Game is over after this many turns
        
            private ArrayList<RockPaperScissorsTurn> turnPlayers;      // List of all player-turns
            private int turnNumber;                                    // Current turn number
            private boolean lastTurn;                                  // Whether this is the last turn
        
            /**
             * Empty constructor (required); work handled by the superclass
             */
            public GameLogic() {
                super(GameLogic.GAMENAME, GameLogic.VERSION, GameLogic.MINNUMBEROFPLAYERS);
            }
        
            /**
             * Initialize the game
             */
            @Override
            public void initialize() {
                turnPlayers = new ArrayList<>();
                RockPaperScissorsTurn turn = null;
                // Create turn-object for each player
                for (int i = 0; i < players.size(); i++) {
                    turn = new RockPaperScissorsTurn(players.get(i));
                    turnPlayers.add(turn);
                }
                turnNumber = 1;
                lastTurn = false;
        
                // For this particular game, the order of players is irrelevant; all players must play before the results are reveals.
                // However, the AIGS-Framework requires that we specify a player to start.
                setCurrentPlayer(getRandomPlayer());
        
                // Start the game
                startGame();
        
                // Inform all players that the game has started
                RockPaperScissorsParticipantsMessage identification = new RockPaperScissorsParticipantsMessage(turnPlayers.get(0).getPlayer(), turnPlayers.get(1).getPlayer());
                sendMessageToAllPlayers(identification);
            }
        
            /**
             * Process messages from the clients.
             * @param msg Message from client; messages types are defined in the commons package
             * @param player Player who sent the message
             */
            @Override
            public void processGameLogic(Message msg, Player player) {
                if (msg instanceof RockPaperScissorsSelectionMessage) {
                    if (turnNumber == NUMBEROFTURNS)
                        lastTurn = true;
        
                    RockPaperScissorsSelectionMessage castMsg = (RockPaperScissorsSelectionMessage) msg;
                    // Locate the turn-object for this player, and set the symbol from the message
                    for (int i = 0; i < turnPlayers.size(); i++) {
                        if (turnPlayers.get(i).getPlayerID() == player.getId()) {
                            turnPlayers.get(i).setTurnSymbol(castMsg.getSymbol());
                            turnPlayers.get(i).setTurnFinished(true);
                            break;
                        }
                    }
                    // Checking for a winner is handled in checkForWinningCondition
                }
            }
        
            /**
             * This method is called after every player move, to see if the round is over
             */
            @Override
            public void checkForWinningCondition() {
                if (allPlayersFinished() == true) {
                    // If all players have made their moves, determine the round winner (-1 = draw)
                    int winnerIndex = calculateTurnWinner();
        
                    // Send player-specific message to all players
                    RockPaperScissorsResultMessage result = null;
                    String messageText = "";
                    RockPaperScissorsTurn me = null;
                    RockPaperScissorsTurn opponent = null;
                    for (int i = 0; i < turnPlayers.size(); i++) {
                        me = turnPlayers.get(i);
                        opponent = turnPlayers.get(me.getOpponentIndex());
                        if (winnerIndex == -1) { // if a draw
                            messageText = "Two times " + GameLogic.printSymbol(me.getTurnSymbol()) + ". Draw!";
                        } else if (i == winnerIndex) { // this player won
                            messageText = GameLogic.printSymbol(me.getTurnSymbol()) + " beats " + GameLogic.printSymbol(opponent.getTurnSymbol()) + ". " + me.getPlayerName() + " wins!";
                        } else { // opponent won
                            messageText = GameLogic.printSymbol(opponent.getTurnSymbol()) + " beats " + GameLogic.printSymbol(me.getTurnSymbol()) + ". " + opponent.getPlayerName() + " wins!";
                        }
                        result = new RockPaperScissorsResultMessage(me.getTurnState(), lastTurn, me.getTurnSymbol(), opponent.getTurnSymbol(), opponent.getPlayerName(), me.getPoints(), opponent.getPoints(), turnNumber, messageText);
                        sendMessageToPlayer(result, me.getPlayer()); // Send message to player
                    }
        
                    // Reset the turn objects for the next round
                    for (int i = 0; i < turnPlayers.size(); i++) {
                        turnPlayers.get(i).nextTurn();
                    }
                    turnNumber++;
        
                    if (lastTurn) {
                        RockPaperScissorsTurn winner = calculateGameWinner();
                        GameEndsMessage endMessage = null;
                        if (winner == null) { // If a draw over all rounds
                            endMessage = new GameEndsMessage("Draw!");
                        } else {
                            endMessage = new GameEndsMessage(winner.getPlayerName() + " won with " + Integer.toString(winner.getPoints()) + " rounds.");
                        }
                        sendMessageToAllPlayers(endMessage);
                    }
                }
            }
        
            --- remaining helper methods not shown ---
        }

## Compilation, packaging and distribution

Once a new game has been created, the server-side logic must be installed on the server. The simplest method is to export all project files (packages `commons` and `server`) into a Runnable JAR file. This JAR-file must then be placed on the server, in the gamelibs directory. The server must now be restarted; it will recognize the server components in the JAR file and accept the new game.

The JAR file can also be used to start clients to play the game.
