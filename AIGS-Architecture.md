AIGS is a classic client/server system: distributed game clients communicate with a central server. The server is responsible for the game logic; clients are responsible for presenting games to individual players. If computer players are desired, computer players can be implemented either within the server or as clients. The server can be run on a network server, or (for development purposes) on the local computer. By default, AIGS communicates over port _**25123**_.

The AIGS framework in this repository provides the basic functionality required for implemented all components of a game. The developer makes use of this functionality by extending existing classes and adding game-specific functionality. Ultimately, to play a new game, the game will be compiled into a JAR file; this JAR-file can be installed on the server (in the _**gamelibs**_ directory) as a game-module, and also used as the game client.

# Game structure

## Prepared Libraries

The AIGS Framework can be used by including to libraries (JAR files):

* _**AIGS_Commons.jar**_ contains classes that are common to both client and server; in particular, classes necessary for client/server communication. These classes are in the following packages:

    * _**org.fhnw.aigs.commons**_ contains classes like Game or Player that are required both by the client and by the serfer.

    * _**org.fhnw.aigs.commons.communication**_ contains classes uses for client/server communication. Of course, it would be possible to implement the communication protocols from scratch, but the simplest method is just to include the same communication classes on both side.

* _**AIGS_BaseClient.jar**_ contains classes that provide basic functionality for a JavaFX-based game client. If working with Swing, there is an equivalent library _**AIGS_SwingBaseClient.jar**_. These libraries contain the following packages:

    * _**Assets.Basepatterns**_ contains backgrounds that can be used in GUI clients.

    * _**Assets.Fonts**_ provides a place to store fonds for use in GUI clients.

    * _**Assets.Stylesheets**_ (only for JavaFX) contains a sample stylesheet that can be used as a basis for stylesheets in JavaFX-based clients.

    * _**org.fhnw.aigs.client.GUI**_ contains classes that can be used as the basis for game clients. These classes reference the Assets packages.

    * _**org.fhnw.aigs.client.communication**_ contains classes for communicating with the server; these classes make use of the AIGS_Commons communication classes.

    * _**org.fhnw.aigs.client.gameHandling**_ contains classes that can be used as the basis for the client game implementation.

The usage of all of these classes can best be understood by completing the AIGS tutorial on this wiki.