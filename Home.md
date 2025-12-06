# Skeleton King wiki

This project is an open source implementation of a Heroes of Newerth (HoN) masterserver. Since the game was officially shut down, this aims to be a hand written, fully functional masterserver that is compatible with the official HoN client.

## Project structure

### Libraries

- ZORGATH: A shared library containing the Master Server logic.
- TRANSMUTANSTEIN: Unit test library for `ZORGATH`. All code changes should have accompanying unit tests.

- KINESIS: The chat server library. It is basically just a TCP server. (NOTE: The "chat server" handles much more than just chat channels, including matchmaking.)

- PUZZLEBOX: The library containing the code-first database entity objects. This is shared between `ZORGATH` and `KINESIS`.

### Binaries

- SKELETON-KING: A thin HTTP server wrapper around `ZORGATH` and `KINESIS` to actually run the masterserver. This is what you can connect HoN clients to.

## HoN masterserver overview

The HoN masterserver was originally written in PHP and is essential a RESTful API. The client sends requests to a PHP endpoint. The server then responds with a response containing the answer to results of their request.

HoN uses [PHP serialization](https://en.wikipedia.org/wiki/PHP_serialization_format) on all of its responses.

Let's look at a simple example. There is a function named `nick2id` on an endpoint called `client_requester.php`.

1. The client sends a request to this endpoint. In HoN this is sent over HTTP from the client (either from their core logic or from one of the Lua files)

```
http://masterserver.naeu.heroesofnewerth.com/client_requester.php?f=nick2id&nickname[0]=happyasthma
```

2. The server then performs some work to convert the nickname(s) provided to their corresponding IDs. In this instance `happyasthma` mapped to `782203`.

3. The server then serializes this response using PHP serialization. The result looks something like:

```
a:3:{s:11:"happyasthma";s:6:"782203";s:16:"vested_threshold";i:5;i:0;b:1;}
```

If you [deserialize](https://www.unserialize.com/) it into a json object that's a bit easier to read, you can see how the data is structured:

```
Array
(
    [happyasthma] => 782203
    [vested_threshold] => 5
    [0] => 1
)
```

4. The HoN client deserializes this data, and does something with it (updates its UI, verifies your login, whatever).

The piece of the puzzle that we often need to implement is Step 2 "The server then performs some work...". We used packet captures to gather much of the information regarding the requests and responses for pretty much every possible interaction in the game. So then we can just implement our own server logic to respond to these incoming requests.

## HoN endpoints

A list of all of the endpoints that we have captures for can be found in this [sheet](https://docs.google.com/spreadsheets/d/1C5FX90cPmAgrIbz1RiBl9DZyqB8puzoBxzMdbyAYpC4/edit?usp=sharing)

I started documenting a handful of these on my reverse engineering wiki: https://hon-revival.github.io/. It can be a good place to look for some examples, however most of these ones are already implemented. If someone needs a specific capture, please reach out to `mrhappyasthma`.

### Game Client and Game Servers

HoN had many PHP files that acted as endpoints to handle requests and responses. But the two main ones are `client_requester.php` and `server_requester.php`.

- `client_requester.php`: Handles the majority of the requests from the HoN client. (login, fetching data from the store, match statistics, etc)
- `server_requester.php`: Handles the majority of the request from HoN's game servers. (registering the server, updating its state whether it's idle or not, etc)

HoN also has a few other miscellaneous endpoints that are used as well. For instance `/master/casino/` was used for Plinko.

To point a HoN client to the masterserver, you can use the `-masterserver` command line flag on the HoN executable or KONGOR launcher.

### Web Server

HoN also ran a webserver which was also in PHP. It has some endpoints on it such as `clientPassRetrieve.php` (for password retrieval) and Report-A-Player (e.g. `/rap/report2.php`).

When connecting a HoN client manually, you can use the `-webserver` command line flag to point to your web server. However this implementation of the masterserver also provides the functionality of the web server endpoints. When running with the KONGOR launcher, the webserver is patched to point to the masterserver. 

### Message Server

HoN also ran a separate message server, although the requests/responses here are more opaque as we do not have quite as many captures. This was used to send system messages using endponts such as `/message/list/<account_id>`, `/message/get/<account_id>/<message_id>`, etc.

When connecting a HoN client manually, you can use the `-messageserver` command line flag to point to your message server. However this implementation of the masterserver also provides the functionality of the message server endpoints. When running with the KONGOR launcher, the message server is patched to point to the masterserver. 
