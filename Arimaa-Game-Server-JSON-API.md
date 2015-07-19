# Arimaa Game Server JSON API

The below is a draft of the API to be implemented by the back-end JSON server for the site. Comments and discussion are welcome! 

All requests and responses are in JSON.

All paths are relative to the subpath under which the server is running, for example:  
http://playarimaa.org/api/

## Common Data Types
These are various common types of data used in the communication to and from the server:
* `<Username> = <String>` - Login name of a user
* `<GameID> = <String>` - Alphanumeric hash used as an identifier for a game
* `<Auth> = <String>` - Authorization token returned from logging in
* `<GameAuth> = <String>` - Authorization token returned from joining a game
* `<Timestamp> = <Float>` - Seconds since the epoch (1970-01-01 00:00 UTC). Includes fractional seconds. The precision is unspecified by this API. 

Common response types from the server for various queries:
* `<Message> = {"message":<String>}` - Ex: "Ok", "Move 3g accepted",...
* `<Error> = {"error":<String>}` - Ex: "Missing field 'field'", "Illegal move", ...

## Account-related Queries
* To register an account:  
    `POST /accounts/register {"username":<Username>,"email":<String>,"password":<String>,"isBot":<Bool>}`  
    If successful: `{"username":<Username>,"auth":<Auth>}`  
    If not successful: `<Error>`

* To request a password reset via email:  
    `POST /accounts/forgotpassword {"username":<Username>,"email":<String>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`

* To log in:  
    `POST /accounts/login {"username":<Username>,"password":<String>}`  
    If successful: `{"username":<Username>,"auth":<Auth>}`  
    If not successful: `<Error>`

* To log out:  
    `POST /accounts/logout {"auth":<Auth>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`


## Gameroom Queries

### Data Types
* Short publicly viewable information returned when querying about a user:

        <ShortUserInfo> = {
          "username":<Username>,
          "isBot"<Bool>
        }

* The manner in which a game ended (others may be added in the future):  

        <EndingReason> = 
          "g" - If game ended by goal
          "e" - If game ended by elimination
          "m" - If game ended by immobilization
          "t" - If game ended by one player running out of time
          "r" - If game ended by resignation
          "f" - If game ended by forfeit
          "i" - If game ended by submission of an illegal move (applies to bots only)
          "s" - If game ended by total game time limit
      

* Specifies alternative types of games that could be played:

        <GameType> =
          "standard" - Standard Arimaa game
          "handicap" - Players can set up with a partial set of pieces or have differing time controls
          "directsetup" - Game begins with a specific predetermined position

* For games that have ended, information about the ending:  

        <GameResult> = {
          "winner":<String>, #"g" or "s", or "n" if there was no winner
          "reason":<EndingReason>,
          "endTime":<Timestamp>
        }

* Board positions:  

        #FEN-style string, ex:"rrrrrrrr/chdemdhc/8/8/4E/1H4H/C1DM1D1C/RRRRRRRR"
        <BoardPosition> = <String> 

* Information about the time control for a player in a game:  

        <TimeControl> = {
          #All values are in seconds
          "initialTime":<Int>,  #The initial amount of time a player begins with on the clock
          "increment":<Int>,    #Time added to a player's clock after the completion of each move
          "delay":<Int>,        #Length of time into a move before a player's clock actually begins decrementing
          "maxReserve":<Int>,   #OPTIONAL - if present, the maximum amount of time that can be stored
          "maxMoveTime":<Int>,  #OPTIONAL - if present, the maximum allowed time for a player to make one move
          "maxGameTime":<Int>   #OPTIONAL - if present, the maximum allowed time for the game
        }

* Surface-level information returned when querying about a game or games:  

        <GameMetadata> = {
          "id":<GameID>,
          "numPly":<Int>, #Total number of half-moves made in the game (ex: {1g, 1s, 2g, 2s, 3g} = 5 ply)
          "startTime":<Timestamp>, #Time that the game (and the game clock) was started 
          "gUser":<ShortUserInfo>, #OPTIONAL - not present for unstarted games where nobody has joined as gold
          "sUser":<ShortUserInfo>, #OPTIONAL - not present for unstarted games where nobody has joined as silver
          "users":[<ShortUserInfo>,...] #Contains (max 2) users that have joined the game.
          "gTC":<TimeControl>, #Time control for Gold
          "sTC":<TimeControl>, #Time control for Silver
          "rated":<Bool>, #Whether the game is used for rating calculations
          "gameType":<GameType>,
          "active":<Bool>, #Whether the game is open or is being played right now
          "started":<Bool>, #Whether the game has started
          "tags":[<String>,<String>,...], #Tags indicating games that belong to various events, etc.
          "result":<GameResult> #OPTIONAL - present if the game is finished
        }

* Detailed information returned when querying about a game being played:  

        <GameState> = {
          "history":[<String>,<String>,...], #Move history in the order [1g,1s,2g,2s...] ex: ["Ra1","Ra7","Ra1n Ra2n Ra3n Ra4n"]
          "moveTimes":[<Timestamp>,<Timestamp>,...], #Time that each move was received and played
          "toMove":<String>,  #Next player to move, either "g" or "s"
          "position":<BoardPosition>,
          "meta":<GameMetadata>,
          "lastMoveTime":<Timestamp>, #Time that the previous move was recieved and made
          "timeSpent":<Float>, #Seconds since the start of this move
          "gTimeThisMove":<Float>, #Seconds on gold's clock at the start of this move
          "sTimeThisMove":<Float>, #Seconds on silver's's clock at the start of this move
          "gPresent":<Bool>, #Whether gold is present and connected to the game, always false if the game is finished
          "sPresent":<Bool>, #Whether silver is present and connected to the game, always false if the game is finished
          "now":<Timestamp>  #Server timestamp as of the reporting of this gamestate
        }

### Queries for Retrieving Games
* To get the metadata about a single game:  
    `GET /game/<GameID>/metadata`  
    (will also accept old arimaa.com numeric game ids in place of `<GameID>`)

    If successful: `<GameMetadata>`  
    If not successful: `<Error>`  

* To get the metadata about a set of games:  
    `GET /games/search?key=value&key=value&...`  

    Legal keys and values:

        player1=<UserName>  #Involves the given user
        player2=<UserName>  #Involves the given user
        gplayer=<UserName>  #Gold player is the given user
        splayer=<UserName>  #Silver player is the given user
        rated=<Bool>        #Require games to be rated or unrated
        experimental=<Bool> #Require games to be experimental or not
        active=<Bool>       #Require games to be active or not
        limit=<Int>         #Limit the number of returned games to this many (default 100, max 1000)
        mintime=<Int>       #game occurs on or after this timestamp
        maxtime=<Int>       #game occurs on or before this timestamp
        mindate=<String>    #ex: 2015-01-01, game occurs on or after this date in the given timezone
        maxdate=<String>    #ex: 2015-01-01, game occurs on or before this date in the given timezone
        zone=<String>       #Timezone for mindate and maxdate, default UTC

    If successful: `[<GameMetadata>,<GameMetadata>,...]`  
    If not successful: `<Error>`

* To get the full state of a game:  
    `GET /game/<GameID>/state`  
    `GET /game/<GameID>/state?minPly=<INT>`  
    `GET /game/<GameID>/state?minPly=<INT>&timeout=<INT>`  
    (will also accept old arimaa.com numeric game ids in place of `<GameID>`)

    If successful: `<GameState>`  
    If not successful: `<Error>`

    If `minPly` is specified, the current game is active, and `numPly < minPly`, then blocks until:
    * Either "timeout" seconds have passed (default 15)
    * The game ends (timeout, resignation, etc.)
    * A move is played causing `numPly >= minPly`

### Queries for Creating, Joining, and Playing Games
* To create games:

        #Standard game
        POST /games/actions/create { 
          "auth":<Auth>,
          "tc":<TimeControl>,
          "rated":<Bool>,
          "gameType":"standard"
        }

        #Handicap game
        POST /games/actions/create { 
          "auth":<Auth>,
          "gTC":<TimeControl>,
          "sTC":<TimeControl>,
          "gameType":"handicap"
        }

        #Game starting at a specific position
        POST /games/actions/create { 
          "auth":<Auth>,
          "gTC":<TimeControl>,
          "sTC":<TimeControl>,
          "position":<BoardPosition>,
          "toMove":<String>,  #Next player to move, either "g" or "s"
          "gameType":"directsetup"
        }

    If successful: `<GameMetadata>`  
    If not successful: `<Error>`

* To join a game:  
    `POST /games/<GameID>/actions/join {"auth":<Auth>}`  
    If successful: `{"gameauth":<GameAuth>}`  
    If not successful: `<Error>`

* To leave a game:  
    `POST /games/<GameID>/actions/leave {"gameauth":<GameAuth>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`

* To send a heartbeat:  
    `POST /games/<GameID>/actions/heartbeat {"gameauth":<GameAuth>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`

    NOTE: When the user is present and playing in a game, clients should send a heartbeat 
    more frequently than every 15 seconds to indicate the presence of the user
    (this is used for the "gPresent" and "sPresent" fields in an active game and possibly for other heuristics)

* To resign a game:  
    `POST /games/<GameID>/actions/resign {"gameauth":<GameAuth>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`

* To make a move:

        POST /games/<GameID>/actions/move {
          "gameauth":<GameAuth>,
          "move":<String>, #ex: "Ra1n Ra2n Ra3e Rb3e Rc3x"
          "plyNum:<Int>   #1g = 0, 1s = 1, 2g = 2, 2s = 3, ...
        }

    If successful: `<Message>`  
    If not successful: `<Error>`

## To Do
* How do we prevent spamming of registration of new accounts?
* Should we add a country field to user information for registration? What format should countries or country codes be in?
* Add queries for finding and viewing stats about users

