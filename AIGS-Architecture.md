AIGS is a classic client/server system: distributed game clients communicate with a central server. The server is responsible for the game logic; clients are responsible for presenting games to individual players. If computer players are desired, computer players can be implemented either within the server or as clients. The server can be run on a network server, or (for development purposes) on the local computer. By default, AIGS communicates over port _**25123**_.

The AIGS framework in this repository provides the basic functionality required for implemented all components of a game. The developer makes use of this functionality by extending existing classes and adding game-specific functionality. Ultimately, to play a new game, the game will be compiled into a JAR file; this JAR-file can be installed on the server (in the _**gamelibs**_ directory) as a game-module, and also used as the game client.

# Game structure

## Prepared Libraries

The AIGS Framework can be used by including to libraries (JAR files):

* _**AIGS_Commons.jar**_ contains classes that are common to both client and server; in particular, classes necessary for client/server communication. These classes are in the following packages:

    * adsf

    * adsfasdf

* _**AIGS_BaseClient.jar**_ contains classes that provide basic functionality for a JavaFX-based game client. If working with Swing, there is an equivalent library _**AIGS_SwingBaseClient.jar**_. These libraries contain the packages _Assets.Basepatterns_, _Assets.Fonts_, _Assets.Stylesheets_ (only for JavaFX), _org.fhnw.aigs.client.GUI_, _org.fhnw.aigs.client.communication_, and_org.fhnw.aigs.client.gameHandling_.

The libraries and their packages are described in more detail below.

### Packages in AIGS_Commons