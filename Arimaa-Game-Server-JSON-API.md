# Arimaa Game Server JSON API

Below is a description of the server queries implemented so far for the back-end of the site.

All requests and responses are in JSON.

All paths are relative to the subpath under which the server is running, for example:  
http://playarimaa.org/api/

## Common Data Types
These are various common types of data used in the communication to and from the server:
* `<Username> = <String>` - Login name of a user
* `<Timestamp> = <Float>` - Seconds since the epoch (1970-01-01 00:00 UTC). Includes fractional seconds. The precision is unspecified by this API. 

Common response types from the server for various queries:
* `<Message> = {"message":<String>}` - Ex: "Ok", "Move 3g accepted",...
* `<Error> = {"error":<String>}` - Ex: "Missing field 'field'", "Illegal move", ...

## Chat Queries
Chat Data Types:
* `<ChatAuth> = <String>` - Authorization token returned from joining a chat
* `<ChatChannel> = <String>` - A string representing a path that can be posted to via chat.

    Currently, the only legal values for `<ChatChannel>` are `"main"` and  `"game/"<GAMEID>`.

* Chat Line

        <ChatLine> = {
          "id":<Long>, #A per-channel identifier for this line of chat that increments per line
          "channel":<ChatChannel>,
          "username":<Username>,
          "text":<String>,
          "timestamp":<Timestamp>
        }

Queries:

* To join a chat channel:  
    `POST /chat/<ChatChannel>/join {"username":<Username>}`  
    If successful: `{"username":<Username>,"auth":<ChatAuth>}`  
    If not successful: `<Error>`

* To leave a chat channel:  
    `POST /chat/<ChatChannel>/leave {"username":<Username>,"auth":<ChatAuth>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`

* To post in a chat channel:  
    `POST /chat/<ChatChannel>/post {"username":<Username>,"auth":<ChatAuth>,"text":<String>}`  
    If successful: `<Message>`  
    If not successful: `<Error>`

* To get the chat from a channel:  
    `GET /chat/<ChatChannel>/`  
    `GET /chat/<ChatChannel>/?minId=<Long>,minTime=<Timestamp>,doWait=<Bool>`  
    If successful: `{"lines":[<ChatLine>,<ChatLine>,...]}`  
    If not successful: `<Error>`

    Parameters `minId` and/or `minTime` can be used to filter returned chat lines to only those with at least
    the specified id or timestamp. 

    `minId` defaults to the id of the line 5000 lines before the end of the current chat. Additionally, no more
    than 5000 lines will be returned in a single call - if more than 5000 lines meet the specified filter
    conditions, the earliest 5000 lines are returned.

    If `doWait` is specified and no lines meet the desired filter conditions, then blocks until:
    * Approximately 15 seconds have passed.
    * A new line of chat does meet the desired filter conditions.
    * An internal server event happens that causes the query to return despite having no new lines.
