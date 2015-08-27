# Arimaa Game Server JSON API

Below is a description of the server queries implemented so far for the back-end of the site, as well as those to be implemented. 
NOTE: At the moment, because the server is still in development, the format and behavior of any query or response is still subject to change.

API is as of 
https://github.com/lightvector/arimaa-server/commit/3cafd931fae62cd2eb4ca3019ae98e892bdc3db6

All requests and responses are in JSON.

All paths are relative to the subpath under which the server is running, for example:  
http://playarimaa.org/api/

## Common Data Types
These are various common types of data used in the communication to and from the server:
* `<Username> = <String>` - Login name of a user
* `<GameID> = <String>` - Alphanumeric hash used as an identifier for a game
* `<SiteAuth> = <String>` - Authorization token returned from logging in to the site
* `<ChatAuth> = <String>` - Authorization token returned from joining a chat channel
* `<GameAuth> = <String>` - Authorization token returned from joining a game
* `<Timestamp> = <Double>` - Seconds since the epoch (1970-01-01 00:00 UTC). Includes fractional seconds. The precision is unspecified by this API.
* `<ChatChannel> = <String>` - A string representing a path that can be posted to via chat. Currently, the only legal values for `<ChatChannel>` are `"main"` and  `"game/"<GameID>`.

Common response types from the server for various queries:
* `<Message> = {"message":<String>}` - Ex: "Ok", "Move 3g accepted",...
* `<Error> = {"error":<String>}` - Ex: "Missing field 'field'", "Illegal move", ...

## Common Query Behavior
All queries return `<Error>` if not successful.

## Account-related Queries
#### `/accounts/register`
To register an account:  
    `POST /accounts/register {"username":<Username>,"email":<String>,"password":<String>,"isBot":<Bool>}`  
    If successful: `{"username":<Username>,"siteAuth":<SiteAuth>}`  

#### `/accounts/forgotpassword` (TODO - unimplemented)
To request a password reset via email:  
`POST /accounts/forgotpassword {"username":<Username>,"email":<String>}`  
If successful: `<Message>`  

#### `/accounts/login`
To log in:  
`POST /accounts/login {"username":<Username>,"password":<String>}`  
If successful: `{"username":<Username>,"siteAuth":<SiteAuth>}`  

NOTE: Usernames are *not* case specific for logging in. However, the case used for registration will be remembered and used for display to other users, regardless of the login case. The username returned upon success from this query will have the registration case, rather than the login case.

#### `/accounts/logout`
To log out:  
`POST /accounts/logout {"siteAuth":<SiteAuth>}`  
If successful: `<Message>`  

## Gameroom Queries

### Data Types
* Short publicly viewable information returned when querying about a user:

        <ShortUserInfo> = {
          "name":<Username>,
          "isBot":<Bool>  # TODO - UNIMPLEMENTED!!! (field not present currently)
          "rating":<Double>  # TODO - UNIMPLEMENTED!!! (field not present currently)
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
          "a" - If game was adjourned without a winner
          "x" - If game was interrupted in the middle of play (such as by a server crash)
      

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

        #Board written in FEN-order (a8-h8, a7-h7, ... a1-h1) 
        #but without compression of empty spaces and with dots for spaces
        #ex:"rrrrrrrr/chdemdhc/......../......../....E.../.H....H./C.DM.D.C/RRRRRRRR"
        <BoardPosition> = <String> 

* Information about the time control for a player in a game:  

        <TimeControl> = {
          #All values are in seconds
          "initialTime":<Int>,  #The initial amount of time a player begins with on the clock
          "increment":<Int>,    #OPTIONAL - Time added to a player's clock at the beginning of each move.
          "delay":<Int>,        #OPTIONAL - Length of time into a move before a player's clock actually begins decrementing.
          "maxReserve":<Int>,   #OPTIONAL - if present, cap player's clock to this amount at each end of turn.
          "maxMoveTime":<Int>,  #OPTIONAL - if present, the maximum allowed time for a player to make one move.

          #Option for soft-capping the maximum total length of a game.
          #If present, after this many full turns pass, go into overtime and thereafter decrease "increment" and "delay" 
          #exponentially, multiplying by (1-1/30) each turn (on average, halving approximately every 20 full turns).
          "overtimeAfter":<Int> #OPTIONAL
        }

    In the event that a time control is displayed to the user as a single string, the following is a recommended
    format for display:  
    `<initialTime>[+<increment>][~<delay>][(<maxReserve> maxresv)]/[(<maxMoveTime> max/mv)][(max <overtimeAfter>t)]`   
    where times are displayed using suffixes in {s,m,h,d} for seconds, minutes, hours, days, respectively.

    For example, a game with:  
   `initialTime=930, delay=15, maxMoveTime=60, overtimeAfter=80`  
    would be:  
    `15m30s~15s(1m max/mv)(max 80t)`  
    A postal game with:  
    `initialTime=1209600,increment=129600,maxReserve=1814400`  
     would be:  
    `14d+1d12h(21d maxresv)`

    Games whose possible reserve (initialTime capped at maxReserve) is at least 2 days or whose normal per-move 
    time (increment plus delay, capped by maxMoveTime) is at least 2 hours for at least one player will be 
    considered postal games for the purposes of game search and display and game handling and cleanup details.

* Information about an open game that players can join:  

        <OpenGameData> = {
          "creator":<ShortUserInfo>, #OPTIONAL - present if the game was user-created (versus automatically as part of an event)
          "joined":[<ShortUserInfo>,...] #Users joined and ready to start the game, including the creator.
          "creationTime":<TimeStamp> #Time that this game was first opened
        }

* Information about an active game being played right now:  

        <ActiveGameData> = {
          "moveStartTime":<Timestamp>, #Time that clock started running for the current move
          "timeSpent":<Double>, #Seconds since the start of the current move
          "gClockBeforeTurn":<Double>, #Seconds on gold's clock before the turn started (prior to adding increment)
          "sClockBeforeTurn":<Double>, #Seconds on silver's clock before the turn started (prior to adding increment)
          "gPresent":<Bool>, #Whether gold is present and connected to the game
          "sPresent":<Bool>  #Whether silver is present and connected to the game
        }

* Surface-level information returned when querying about a game or games:  

        <GameMetadata> = {
          "id":<GameID>,
          "numPly":<Int>, #Total number of half-moves made in the game (ex: {1g, 1s, 2g, 2s, 3g} = 5 ply)
          "startTime":<Timestamp>, #OPTIONAL - Time that the game (and the game clock) was started 
          "gUser":<ShortUserInfo>, #OPTIONAL - absent for open games where the gold player is not yet determined
          "sUser":<ShortUserInfo>, #OPTIONAL - absent for open games where the silver player is not yet determined
          "gTC":<TimeControl>, #Time control for Gold
          "sTC":<TimeControl>, #Time control for Silver
          "rated":<Bool>, #Whether the game is used for rating calculations
          "postal":<Bool>, #Whether the game is a postal game
          "gameType":<GameType>,
          "tags":[<String>,<String>,...], #Tags indicating games that belong to various events, etc.
          "openGameData":<OpenGameData>, #OPTIONAL - present only for open games
          "activeGameData":<ActiveGameData>, #OPTIONAL - present only for games being played right now
          "result":<GameResult>, #OPTIONAL - present if the game is finished
          "position":<BoardPosition>,
          "now":<Timestamp>  #Server timestamp as of the reporting of this metadata
        }

* Information about the time a move was played:  

        <MoveTime> = {
          "start":<Timestamp>, #Time that the clock (or delay) started running for this move
          "time":<Timestamp> #Time that this move was received and played
        }  
    Most of the time, `start` will be the same as `time` of the previous move, but in the event of a game
    resumption beginning on that move, it will be the time that the game was resumed.

* Detailed information returned when querying about a game:  

        <GameState> = {
          "history":[<String>,<String>,...], #Move history in the order [1g,1s,2g,2s...] ex: ["Ra1","Ra7","Ra1n Ra2n Ra3n Ra4n"]
          "moveTimes":[<MoveTime>,<MoveTime>,...], #Time that each move was received and played
          "toMove":<String>,  #Next player to move, either "g" or "s"
          "meta":<GameMetadata>,
          #Sequence number for polling queries, incremented on each update, starts at 0.
          "sequence":<Int> #OPTIONAL - present for open or active games. 
        }

### Queries for Retrieving Games
#### `/games/<GameID>/metadata`
To get the metadata about a single game:  
`GET /games/<GameID>/metadata`  
(will also accept old arimaa.com numeric game ids in place of `<GameID>` - TODO Unimplemented)

If successful: `<GameMetadata>`  

#### `/games/search`
To get the metadata about a set of games:  
`GET /games/search?key=value&key=value&...`  

Legal keys and values:

    open=<Bool>         #Require games to be open or not, default false
    active=<Bool>       #Require games to be active or not, default false
    rated=<Bool>        #Require games to be rated or not
    postal=<Bool>       #Require games to be postal or not 
    gameType=<String>   #Restrict to games with a certain gameType
    user1=<UserName>    #Involves the given user
    user2=<UserName>    #Involves the given user
    gUser=<UserName>    #Gold player is the given user
    sUser=<UserName>    #Silver player is the given user
    minTime=<Timestamp> #Game ends on or after this, or for open/active games, created/started on or after this
    maxTime=<Timestamp> #Game ends on or before this, or for open/active games, created/started on or before this
    minDate=<String>    #ex: 2015-01-01, game ends on or after this date in the given timezone, TODO - Not implemented
    maxDate=<String>    #ex: 2015-01-01, game ends on or before this date in the given timezone, TODO - Not implemented
    zone=<String>       #Timezone for mindate and maxdate, default UTC, TODO - Not implemented
    limit=<Int>         #Limit the number of returned games to this many (default 50, max 1000)

If successful: `[<GameMetadata>,<GameMetadata>,...]`  
Games returned are sorted in order of decreasing ending time, or if `open=true` or `active=true` was provided, in order of decreasing created/started time.

#### `/games/<GameID>/state`
To get the full state of a game:  
`GET /games/<GameID>/state`  
`GET /games/<GameID>/state?minSequence=<INT>`  
`GET /games/<GameID>/state?minSequence=<INT>&timeout=<INT>`  
(will also accept old arimaa.com numeric game ids in place of `<GameID>`)

If successful: `<GameState>`  

If `minSequence` is specified then blocks so long as:
* Fewer than "timeout" seconds have passed (default 15, max 120).
* The game remains open and/or active.
* The latest gamestate has a `sequence` number less than or equal to `minSequence`.

(returning immediately if any of these conditions are not true at the time of the query).

### Queries for Creating, Joining, and Playing Games
#### `/games/actions/create` 
To create games:

    #Standard game
    POST /games/actions/create { 
      "siteAuth":<SiteAuth>,
      "tc":<TimeControl>,
      "gUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "sUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "rated":<Bool>,
      "gameType":"standard"
    }

    #Handicap game 
    #Time controls are separate, and setup moves including fewer than the full set of 16 pieces are legal.
    POST /games/actions/create { 
      "siteAuth":<SiteAuth>,
      "gTC":<TimeControl>,
      "sTC":<TimeControl>,
      "gUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "sUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "gameType":"handicap"
    }

    #Game starting at a specific position (TODO - unimplemented)
    POST /games/actions/create { 
      "siteAuth":<SiteAuth>,
      "gTC":<TimeControl>,
      "sTC":<TimeControl>,
      "position":<BoardPosition>,
      "toMove":<String>,  #Next player to move, either "g" or "s"
      "gameType":"directsetup"
    }

If successful: `{"state":<GameState>,"gameAuth"<GameAuth>}`  

Generally, clients should follow a game creation immediately with a `GET /games/<GameID>/state?minSequence=<INT>` 
query in order to watch for other users joining. The creator of the game need not join the game, and the open game
will be cleaned up if the creator leaves.

Additionally, the creator of a game should begin providing heartbeats via the `heartbeat`
query below. Failing to send heartbeats and timing out will result in the open game being cleaned up.

#### `/games/<GameID>/actions/join` 
To join an open game:  
`POST /games/<GameID>/actions/join {"siteAuth":<SiteAuth>}`  
If successful: `{"gameAuth":<GameAuth>}`  

Generally, clients should follow a game joining immediately with a `GET /games/<GameID>/state`
and/or `GET /games/<GameID>/state?minSequence=<INT>` query in order to watch for the game starting, or
to watch for a decline of the join.

For a user-created game, the game will immediately start upon the other side sending a `accept` query,
and the joining user does not need to send a `accept` query (although sending it anyways is harmless).  
For a non-user-created game (the `creator` field is absent from `<OpenGameData>`), both joining users 
must send a `accept` query to start the game.

After joining, a client should begin providing heartbeats via the `heartbeat` query below. Failing to 
send heartbeats and timing out will result in leaving the game.

#### `/games/<GameID>/actions/leave` 
To leave a game:  
`POST /games/<GameID>/actions/leave {"gameAuth":<GameAuth>}`  
If successful: `<Message>`  

#### `/games/<GameID>/actions/accept` 
To accept and begin a game with another player that has joined:  
`POST /games/<GameID>/actions/accept {"gameAuth":<GameAuth>, "opponent":<Username>}`  
If successful: `<Message>`  

The "opponent" field should be the opponent that the current user is accepting to play.

For a user-created game, only the creator of the game needs to accept to start the game.  
For a non-user-created game, both joining users must send accept query to start the game.

#### `/games/<GameID>/actions/decline` 
To decline a join of a game from another player:  
`POST /games/<GameID>/actions/decline {"gameAuth":<GameAuth>, "opponent":<Username>}`  
If successful: `<Message>`  

The "opponent" field should be the opponent that the creator of the game is declining to play.

#### `/games/<GameID>/actions/heartbeat`
To send a heartbeat:  
`POST /games/<GameID>/actions/heartbeat {"gameAuth":<GameAuth>}`  
If successful: `<Message>`  

NOTE: When the user is present in an active or open game, clients should send a heartbeat 
more frequently than every 15 seconds to indicate the presence of the user. This is used for
the "gPresent" and "sPresent" fields in an active game, as well as for cleaning up open games or
join requests upon timeout.

#### `/games/<GameID>/actions/resign` 
To resign a game:  
`POST /games/<GameID>/actions/resign {"gameAuth":<GameAuth>}`  
If successful: `<Message>`  

#### `/games/<GameID>/actions/move`
To make a move:

    POST /games/<GameID>/actions/move {
      "gameAuth":<GameAuth>,
      "move":<String>, #ex: "Ra1n Ra2n Ra3e Rb3e Rc3x"
      "plyNum:<Int>   #1g = 0, 1s = 1, 2g = 2, 2s = 3, ...
    }

If successful: `<Message>`  


## Chat Queries

### Data Types
* A single line of chat:

        <ChatLine> = {
          "id":<Long>, #A per-channel identifier for this line of chat that increments per line
          "channel":<ChatChannel>,
          "username":<Username>,
          "text":<String>,
          "timestamp":<Timestamp>
        }

### Queries:
#### `/chat/<ChatChannel>/join`
* To join a chat channel:  
    `POST /chat/<ChatChannel>/join {"siteAuth":<SiteAuth>}`  
    If successful: `{"chatAuth":<ChatAuth>}`  

#### `/chat/<ChatChannel>/leave`
* To leave a chat channel:  
    `POST /chat/<ChatChannel>/leave {"chatAuth":<ChatAuth>}`  
    If successful: `<Message>`  

#### `/chat/<ChatChannel>/post`
* To post in a chat channel:  
    `POST /chat/<ChatChannel>/post {"chatAuth":<ChatAuth>,"text":<String>}`  
    If successful: `<Message>`  

#### `/chat/<ChatChannel>/`
* To get the chat from a channel:  
    `GET /chat/<ChatChannel>/`  
    `GET /chat/<ChatChannel>/?minId=<Long>,minTime=<Timestamp>,doWait=<Bool>`  
    If successful: `{"lines":[<ChatLine>,<ChatLine>,...]}`  

    Parameters `minId` and/or `minTime` can be used to filter returned chat lines to only those with at least
    the specified id or timestamp. 

    `minId` defaults to the id of the line 5000 lines before the end of the current chat. Additionally, no more
    than 5000 lines will be returned in a single call - if more than 5000 lines meet the specified filter
    conditions, the earliest 5000 lines are returned.

    If `doWait` is specified and no lines meet the desired filter conditions, then blocks until:
    * Approximately 15 seconds have passed.
    * A new line of chat does meet the desired filter conditions.
    * An internal server event happens that causes the query to return despite having no new lines.

## To Do
* How do we prevent spamming of registration of new accounts?
* Should we add a country field to user information for registration? What format should countries or country codes be in?
* Add queries for finding and viewing stats about users
* General query throttling in appropriate spots
* Asynchronous game creation for postal games.  (One player creates game, logs off, then another player accepts.)
* Think about and rework the tags field
# Arimaa Game Server JSON API

Below is a description of the server queries implemented so far for the back-end of the site, as well as those to be implemented. 
NOTE: At the moment, because the server is still in development, the format and behavior of any query or response is still subject to change.

API is as of 
https://github.com/lightvector/arimaa-server/commit/45280951445d37420365c48d52a9d6247e791e30

All requests and responses are in JSON.

All paths are relative to the subpath under which the server is running, for example:  
http://playarimaa.org/api/

## Common Data Types
These are various common types of data used in the communication to and from the server:
* `<Username> = <String>` - Login name of a user
* `<GameID> = <String>` - Alphanumeric hash used as an identifier for a game
* `<SiteAuth> = <String>` - Authorization token returned from logging in to the site
* `<ChatAuth> = <String>` - Authorization token returned from joining a chat channel
* `<GameAuth> = <String>` - Authorization token returned from joining a game
* `<Timestamp> = <Double>` - Seconds since the epoch (1970-01-01 00:00 UTC). Includes fractional seconds. The precision is unspecified by this API.
* `<ChatChannel> = <String>` - A string representing a path that can be posted to via chat. Currently, the only legal values for `<ChatChannel>` are `"main"` and  `"game/"<GameID>`.

Common response types from the server for various queries:
* `<Message> = {"message":<String>}` - Ex: "Ok", "Move 3g accepted",...
* `<Error> = {"error":<String>}` - Ex: "Missing field 'field'", "Illegal move", ...

## Common Query Behavior
All queries return `<Error>` if not successful.

## Account-related Queries
#### `/accounts/register`
To register an account:  
    `POST /accounts/register {"username":<Username>,"email":<String>,"password":<String>,"isBot":<Bool>}`  
    If successful: `{"username":<Username>,"siteAuth":<SiteAuth>}`  

#### `/accounts/forgotpassword` (TODO - unimplemented)
To request a password reset via email:  
`POST /accounts/forgotpassword {"username":<Username>,"email":<String>}`  
If successful: `<Message>`  

#### `/accounts/login`
To log in:  
`POST /accounts/login {"username":<Username>,"password":<String>}`  
If successful: `{"username":<Username>,"siteAuth":<SiteAuth>}`  

NOTE: Usernames are *not* case specific for logging in. However, the case used for registration will be remembered and used for display to other users, regardless of the login case. The username returned upon success from this query will have the registration case, rather than the login case.

#### `/accounts/logout`
To log out:  
`POST /accounts/logout {"siteAuth":<SiteAuth>}`  
If successful: `<Message>`  

## Gameroom Queries

### Data Types
* Short publicly viewable information returned when querying about a user:

        <ShortUserInfo> = {
          "name":<Username>,
          "isBot":<Bool>  # TODO - UNIMPLEMENTED!!! (field not present currently)
          "rating":<Double>  # TODO - UNIMPLEMENTED!!! (field not present currently)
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
          "a" - If game was adjourned without a winner
          "x" - If game was interrupted in the middle of play (such as by a server crash)
      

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

        #Board written in FEN-order (a8-h8, a7-h7, ... a1-h1) 
        #but without compression of empty spaces and with dots for spaces
        #ex:"rrrrrrrr/chdemdhc/......../......../....E.../.H....H./C.DM.D.C/RRRRRRRR"
        <BoardPosition> = <String> 

* Information about the time control for a player in a game:  

        <TimeControl> = {
          #All values are in seconds
          "initialTime":<Int>,  #The initial amount of time a player begins with on the clock
          "increment":<Int>,    #OPTIONAL - Time added to a player's clock at the beginning of each move.
          "delay":<Int>,        #OPTIONAL - Length of time into a move before a player's clock actually begins decrementing.
          "maxReserve":<Int>,   #OPTIONAL - if present, cap player's clock to this amount at each end of turn.
          "maxMoveTime":<Int>,  #OPTIONAL - if present, the maximum allowed time for a player to make one move.

          #Option for soft-capping the maximum total length of a game.
          #If present, after this many full turns pass, go into overtime and thereafter decrease "increment" and "delay" 
          #exponentially, multiplying by (1-1/30) each turn (on average, halving approximately every 20 full turns).
          "overtimeAfter":<Int> #OPTIONAL
        }

    In the event that a time control is displayed to the user as a single string, the following is a recommended
    format for display:  
    `<initialTime>[+<increment>][~<delay>][(<maxReserve> maxresv)]/[(<maxMoveTime> max/mv)][(max <overtimeAfter>t)]`   
    where times are displayed using suffixes in {s,m,h,d} for seconds, minutes, hours, days, respectively.

    For example, a game with:  
   `initialTime=930, delay=15, maxMoveTime=60, overtimeAfter=80`  
    would be:  
    `15m30s~15s(1m max/mv)(max 80t)`  
    A postal game with:  
    `initialTime=1209600,increment=129600,maxReserve=1814400`  
     would be:  
    `14d+1d12h(21d maxresv)`

    Games whose possible reserve (`initialTime` capped at `maxReserve`) is at least 2 days or whose normal per-move 
    time (`increment + delay`, capped by `maxMoveTime`) is at least 2 hours for at least one player will be 
    considered postal games for the purposes of game search and display and game handling and cleanup details.

* Information about an open game that players can join:  

        <OpenGameData> = {
          "creator":<ShortUserInfo>, #OPTIONAL - present if the game was user-created (versus automatically as part of an event)
          "joined":[<ShortUserInfo>,...] #Users joined and ready to start the game, including the creator.
          "creationTime":<TimeStamp> #Time that this game was first opened
        }

* Information about an active game being played right now:  

        <ActiveGameData> = {
          "moveStartTime":<Timestamp>, #Time that clock started running for the current move
          "timeSpent":<Double>, #Seconds since the start of the current move
          "gClockBeforeTurn":<Double>, #Seconds on gold's clock before the turn started (prior to adding increment)
          "sClockBeforeTurn":<Double>, #Seconds on silver's clock before the turn started (prior to adding increment)
          "gPresent":<Bool>, #Whether gold is present and connected to the game
          "sPresent":<Bool>  #Whether silver is present and connected to the game
        }

* Surface-level information returned when querying about a game or games:  

        <GameMetadata> = {
          "id":<GameID>,
          "numPly":<Int>, #Total number of half-moves made in the game (ex: {1g, 1s, 2g, 2s, 3g} = 5 ply)
          "startTime":<Timestamp>, #OPTIONAL - Time that the game (and the game clock) was started 
          "gUser":<ShortUserInfo>, #OPTIONAL - absent for open games where the gold player is not yet determined
          "sUser":<ShortUserInfo>, #OPTIONAL - absent for open games where the silver player is not yet determined
          "gTC":<TimeControl>, #Time control for Gold
          "sTC":<TimeControl>, #Time control for Silver
          "rated":<Bool>, #Whether the game is used for rating calculations
          "postal":<Bool>, #Whether the game is a postal game
          "gameType":<GameType>,
          "tags":[<String>,<String>,...], #Tags indicating games that belong to various events, etc.
          "openGameData":<OpenGameData>, #OPTIONAL - present only for open games
          "activeGameData":<ActiveGameData>, #OPTIONAL - present only for games being played right now
          "result":<GameResult>, #OPTIONAL - present if the game is finished
          "position":<BoardPosition>,
          "now":<Timestamp>  #Server timestamp as of the reporting of this metadata
        }

* Information about the time a move was played:  

        <MoveTime> = {
          "start":<Timestamp>, #Time that the clock (or delay) started running for this move
          "time":<Timestamp> #Time that this move was received and played
        }  
    Most of the time, `start` will be the same as `time` of the previous move, but in the event of a game
    resumption beginning on that move, it will be the time that the game was resumed.

* Detailed information returned when querying about a game:  

        <GameState> = {
          "history":[<String>,<String>,...], #Move history in the order [1g,1s,2g,2s...] ex: ["Ra1","Ra7","Ra1n Ra2n Ra3n Ra4n"]
          "moveTimes":[<MoveTime>,<MoveTime>,...], #Time that each move was received and played
          "toMove":<String>,  #Next player to move, either "g" or "s"
          "meta":<GameMetadata>,
          #Sequence number for polling queries, incremented on each update, starts at 0.
          "sequence":<Int> #OPTIONAL - present for open or active games. 
        }

### Queries for Retrieving Games
#### `/games/<GameID>/metadata`
To get the metadata about a single game:  
`GET /games/<GameID>/metadata`  
(will also accept old arimaa.com numeric game ids in place of `<GameID>` - TODO Unimplemented)

If successful: `<GameMetadata>`  

#### `/games/search`
To get the metadata about a set of games:  
`GET /games/search?key=value&key=value&...`  

Legal keys and values:

    open=<Bool>         #Require games to be open or not, default false
    active=<Bool>       #Require games to be active or not, default false
    rated=<Bool>        #Require games to be rated or not
    postal=<Bool>       #Require games to be postal or not 
    gameType=<String>   #Restrict to games with a certain gameType
    user1=<UserName>    #Involves the given user
    user2=<UserName>    #Involves the given user
    gUser=<UserName>    #Gold player is the given user
    sUser=<UserName>    #Silver player is the given user
    minTime=<Timestamp> #Game ends on or after this, or for open/active games, created/started on or after this
    maxTime=<Timestamp> #Game ends on or before this, or for open/active games, created/started on or before this
    minDate=<String>    #ex: 2015-01-01, game ends on or after this date in the given timezone, TODO - Not implemented
    maxDate=<String>    #ex: 2015-01-01, game ends on or before this date in the given timezone, TODO - Not implemented
    zone=<String>       #Timezone for mindate and maxdate, default UTC, TODO - Not implemented
    limit=<Int>         #Limit the number of returned games to this many (default 50, max 1000)

If successful: `[<GameMetadata>,<GameMetadata>,...]`  
Games returned are sorted in order of decreasing ending time, or if `open=true` or `active=true` was provided, in order of decreasing created/started time.

#### `/games/<GameID>/state`
To get the full state of a game:  
`GET /games/<GameID>/state`  
`GET /games/<GameID>/state?minSequence=<INT>`  
`GET /games/<GameID>/state?minSequence=<INT>&timeout=<INT>`  
(will also accept old arimaa.com numeric game ids in place of `<GameID>`)

If successful: `<GameState>`  

If `minSequence` is specified then blocks so long as:
* Fewer than "timeout" seconds have passed (default 15, max 120).
* The game remains open and/or active.
* The latest gamestate has a `sequence` number less than or equal to `minSequence`.

(returning immediately if any of these conditions are not true at the time of the query).

### Queries for Creating, Joining, and Playing Games
#### `/games/actions/create` 
To create games:

    #Standard game
    POST /games/actions/create { 
      "siteAuth":<SiteAuth>,
      "tc":<TimeControl>,
      "gUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "sUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "rated":<Bool>,
      "gameType":"standard"
    }

    #Handicap game 
    #Time controls are separate, and setup moves including fewer than the full set of 16 pieces are legal.
    POST /games/actions/create { 
      "siteAuth":<SiteAuth>,
      "gTC":<TimeControl>,
      "sTC":<TimeControl>,
      "gUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "sUser":<Username>, #OPTIONAL - specify a fixed user to play this side
      "gameType":"handicap"
    }

    #Game starting at a specific position (TODO - unimplemented)
    POST /games/actions/create { 
      "siteAuth":<SiteAuth>,
      "gTC":<TimeControl>,
      "sTC":<TimeControl>,
      "position":<BoardPosition>,
      "toMove":<String>,  #Next player to move, either "g" or "s"
      "gameType":"directsetup"
    }

If successful: `{"state":<GameState>,"gameAuth"<GameAuth>}`  

Generally, clients should follow a game creation immediately with a `GET /games/<GameID>/state?minSequence=<INT>` 
query in order to watch for other users joining. The creator of the game need not join the game, and the open game
will be cleaned up if the creator leaves.

Additionally, the creator of a game should begin providing heartbeats via the `heartbeat`
query below. Failing to send heartbeats and timing out will result in the open game being cleaned up.

#### `/games/<GameID>/actions/join` 
To join an open game:  
`POST /games/<GameID>/actions/join {"siteAuth":<SiteAuth>}`  
If successful: `{"gameAuth":<GameAuth>}`  

Generally, clients should follow a game joining immediately with a `GET /games/<GameID>/state`
and/or `GET /games/<GameID>/state?minSequence=<INT>` query in order to watch for the game starting, or
to watch for a decline of the join.

For a user-created game, the game will immediately start upon the other side sending a `accept` query,
and the joining user does not need to send a `accept` query (although sending it anyways is harmless).  
For a non-user-created game (the `creator` field is absent from `<OpenGameData>`), both joining users 
must send a `accept` query to start the game.

After joining, a client should begin providing heartbeats via the `heartbeat` query below. Failing to 
send heartbeats and timing out will result in leaving the game.

#### `/games/<GameID>/actions/leave` 
To leave a game:  
`POST /games/<GameID>/actions/leave {"gameAuth":<GameAuth>}`  
If successful: `<Message>`  

#### `/games/<GameID>/actions/accept` 
To accept and begin a game with another player that has joined:  
`POST /games/<GameID>/actions/accept {"gameAuth":<GameAuth>, "opponent":<Username>}`  
If successful: `<Message>`  

The "opponent" field should be the opponent that the current user is accepting to play.

For a user-created game, only the creator of the game needs to accept to start the game.  
For a non-user-created game, both joining users must send accept query to start the game.

#### `/games/<GameID>/actions/decline` 
To decline a join of a game from another player:  
`POST /games/<GameID>/actions/decline {"gameAuth":<GameAuth>, "opponent":<Username>}`  
If successful: `<Message>`  

The "opponent" field should be the opponent that the creator of the game is declining to play.

#### `/games/<GameID>/actions/heartbeat`
To send a heartbeat:  
`POST /games/<GameID>/actions/heartbeat {"gameAuth":<GameAuth>}`  
If successful: `<Message>`  

NOTE: When the user is present in an active or open game, clients should send a heartbeat 
more frequently than every 15 seconds to indicate the presence of the user. This is used for
the "gPresent" and "sPresent" fields in an active game, as well as for cleaning up open games or
join requests upon timeout.

#### `/games/<GameID>/actions/resign` 
To resign a game:  
`POST /games/<GameID>/actions/resign {"gameAuth":<GameAuth>}`  
If successful: `<Message>`  

#### `/games/<GameID>/actions/move`
To make a move:

    POST /games/<GameID>/actions/move {
      "gameAuth":<GameAuth>,
      "move":<String>, #ex: "Ra1n Ra2n Ra3e Rb3e Rc3x"
      "plyNum:<Int>   #1g = 0, 1s = 1, 2g = 2, 2s = 3, ...
    }

If successful: `<Message>`  


## Chat Queries

### Data Types
* A single line of chat:

        <ChatLine> = {
          "id":<Long>, #A per-channel identifier for this line of chat that increments per line
          "channel":<ChatChannel>,
          "username":<Username>,
          "text":<String>,
          "timestamp":<Timestamp>
        }

### Queries:
#### `/chat/<ChatChannel>/join`
* To join a chat channel:  
    `POST /chat/<ChatChannel>/join {"siteAuth":<SiteAuth>}`  
    If successful: `{"chatAuth":<ChatAuth>}`  

#### `/chat/<ChatChannel>/leave`
* To leave a chat channel:  
    `POST /chat/<ChatChannel>/leave {"chatAuth":<ChatAuth>}`  
    If successful: `<Message>`  

#### `/chat/<ChatChannel>/post`
* To post in a chat channel:  
    `POST /chat/<ChatChannel>/post {"chatAuth":<ChatAuth>,"text":<String>}`  
    If successful: `<Message>`  

#### `/chat/<ChatChannel>/`
* To get the chat from a channel:  
    `GET /chat/<ChatChannel>/`  
    `GET /chat/<ChatChannel>/?minId=<Long>,minTime=<Timestamp>,doWait=<Bool>`  
    If successful: `{"lines":[<ChatLine>,<ChatLine>,...]}`  

    Parameters `minId` and/or `minTime` can be used to filter returned chat lines to only those with at least
    the specified id or timestamp. 

    `minId` defaults to the id of the line 5000 lines before the end of the current chat. Additionally, no more
    than 5000 lines will be returned in a single call - if more than 5000 lines meet the specified filter
    conditions, the earliest 5000 lines are returned.

    If `doWait` is specified and no lines meet the desired filter conditions, then blocks until:
    * Approximately 15 seconds have passed.
    * A new line of chat does meet the desired filter conditions.
    * An internal server event happens that causes the query to return despite having no new lines.

## To Do
* How do we prevent spamming of registration of new accounts?
* Should we add a country field to user information for registration? What format should countries or country codes be in?
* Add queries for finding and viewing stats about users
* General query throttling in appropriate spots
* Asynchronous game creation for postal games.  (One player creates game, logs off, then another player accepts.)
* Think about and rework the tags field