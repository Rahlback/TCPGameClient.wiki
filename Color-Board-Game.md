# Introduction
Welcome to the Color Board Game (Name WIP).

In this game you will write a bot that is playing coloring game. Each participating bot will try to cover a board in its own color, competing against other bots that are trying to color the board in their own colors.

These three images are examples of how a game board might look like. The only tiles a bot cannot walk onto is a black tile. It is also not possible to walk onto the same tile as another player.

![3](https://github.com/Rahlback/TCPGameClient/assets/14808903/c43179fc-2082-465a-94e1-8a73e94e81ef) 
![5](https://github.com/Rahlback/TCPGameClient/assets/14808903/d27bee4e-e7ed-481f-9c8a-48f4405ebd9c) 
![0](https://github.com/Rahlback/TCPGameClient/assets/14808903/eabc3307-b9bf-4d79-88b6-b6acd1443f9e)

Please note that the upper left corner is position (0, 0), and the bottom right corner is position (x, y).

Every turn the bot will go in one of these directions: Up, Down, Left or Right.
Should the bot send an illegal move, the bot will be stuck for that turn.

Each bot will play multiple boards at the same time. Each board is abstracted away by the code. The bot only needs to implement an algorithm to calculate the next move for a specific board using the client API, or by reading the board data directly.

## Client API
```
Python: Use color_board_bot.py / calculate_next_move()

self.has_moved() -> True / False
self.get_valid_moves() -> Returns a list with each legal move (moves that will not enter a wall). 
                          Only returns the direction which the bot can move. X = -1, 0 or 1, and Y = -1, 0, or 1
                          [[x,y],[x,y],[x,y]]

self.translate_move_list_to_char(move) -> Returns a character that corresponds to a directional movement. 
                                          Example: [-1, 0] -> "L"

self.map -> Returns the board as a list. [ ['#', 1, 1, 0, 0, 3, 3], .... ] # = wall, 0 = white tile, any other number = bot painted tile 
self.player_number -> Returns your player number
self.positions -> Returns all player positions, including yours as a dictionary. {player_number: [x, y], ....}

```

## Message protocol
This diagram shows when the different messages are sent between the client and the game server.
Before "GAME_STARTING", the server will send a welcome message. 

Please note that there is a Heartbeat message sent to clients periodically which needs to be dealt with. The Heartbeat message is meant to keep the client connection alive. This Heartbeat message can be sent at any time from the server, and does not expect any response from the client.

[<img src="http://www.plantuml.com/plantuml/png/ZP51IyD048Nl-ok6UBL_80TfhR48fWr9z28IrkxOBcnsmioaeB_UfO6Aa8AtPVQRzzxmbgAMTUo3QP1FoB2uWtNm63M7pQeikgPTrUtJTZFpdoRU1l-D3kx9ifCPfWhsAqq64g-U8ZYhzZeMn_u3USwgQ5-gRhqhg-UYJQ6AxKDNxbwBnam4B18yhULGqWd5c0FJE42D0rg5CQeFa9rFIdjrzj-iL_KnEdCHURjXTE-_KXSVSuoa27RF99B38rCFUlIIN7pKs_H669YKzXI0yTo6mEU48MH_EiYWHn5xGBDCxgcq7m00">](http://www.plantuml.com/plantuml/png/ZP51IyD048Nl-ok6UBL_80TfhR48fWr9z28IrkxOBcnsmioaeB_UfO6Aa8AtPVQRzzxmbgAMTUo3QP1FoB2uWtNm63M7pQeikgPTrUtJTZFpdoRU1l-D3kx9ifCPfWhsAqq64g-U8ZYhzZeMn_u3USwgQ5-gRhqhg-UYJQ6AxKDNxbwBnam4B18yhULGqWd5c0FJE42D0rg5CQeFa9rFIdjrzj-iL_KnEdCHURjXTE-_KXSVSuoa27RF99B38rCFUlIIN7pKs_H669YKzXI0yTo6mEU48MH_EiYWHn5xGBDCxgcq7m00)

## Message descriptions
All messages from the server contain a 4 byte long prelude. Please see the "Client - Server Handshake" for more information.
The client should not add a 4 byte prelude when sending messages to the server.

If a message is a string, it will be formatted as ASCII characters. The server expects all strings to be sent to the server as ASCII strings as well.

### GAME_STARTING
This message is sent when the server has enough players to start playing a group. This message lets the client know that the server will start sending game board information. The server will soon send the three game setup messages: "Serialized Boards", "Player position data" and "Player number".
A fourth message, "SETUP_COMPLETE_SEND_MOVES", will be sent to indicate that the game is setup and the player should respond with their first move.

```
"GAME_STARTING"
```

### Serialized Boards
All boards will be sent in a single message and consists of a header and a payload.
The header is a 4 byte unsigned integer specifying the number of boards contained in the payload.

```
Header examples:
[0, 1, 2, 3]    -> 0x00010203
[15, 255, 0, 0] -> 0x0fff0000
```

The payload contains one or more blocks of data. Each block of data correspond to a single game board. Each block of data has a header of 4 bytes which describe the next upcoming singular board data block.

The game board represents a row in the game board as a series of 0's and 1's. This means that the width directly correlates to how many bits are needed for a single row in the game board.

If the width is 15 tiles, the number of bits required is also 15. The number of bytes sent from the server will then be 2 in order to cover all the required bits. In this example, the leftmost bit will not be used: `Width=15 -> 0b Z101 1011 0111 0011`. A wall is represented as a '1' and empty space is '0'.

Each board data block is sequential, meaning that the first board data block is referred to as board number 1 (or 0) and then counted upwards.
Board data block 0 -> board 0, Board data block 1 -> board 1, ..., Board data block N -> board N

All board data blocks in the payload follows the same pattern. When a board data block ends, the next one begins immediately.

```
Each board in the payload is sent using this structure

Board data block:
[
   2 bytes: Width of the board, bits required per row. 
   2 bytes: Height of the board, the number of rows in the board
   [
      required_number_of_bytes: First  row
      required_number_of_bytes: Second row
      required_number_of_bytes: Third  row
      required_number_of_bytes: Fourth row
      ...
      required_number_of_bytes: Last   row
   ]
]
```

### Player position data
The player position data consists of one block of data per board.
Each block of data contains 12 bytes, with 3 bytes allocated for each player.

When one block of data ends, the next one begins immediately.

Each set of 12 bytes correspond to the board of the same position

`Block 0 -> Board 0, Block 1 -> Board 1, Block 2 -> Board 2, ..., Block N -> Board N`

```
Player position data

Single block
[
   1 byte: player number
   1 byte: X position
   1 byte: Y position
   1 byte: player number
   1 byte: X position
   1 byte: Y position 
   1 byte: player number
   1 byte: X position
   1 byte: Y position 
   1 byte: player number
   1 byte: X position
   1 byte: Y position 
]
```

### Player number
The player numbers are only sent to the client with that specific number. 
Consists of a single byte.
```
Player number data block:

[
   1 byte: Player number
]
```

### SETUP_COMPLETE_SEND_MOVES
This message lets the client know that the setup is now complete, and that the client should send their first move.
```
"SETUP_COMPLETE_SEND_MOVES"
```

### Moves
This message is the only message sent from the client to the server after the initial handshake.

The message is an ASCII formatted string and has to contain a character for each board the client is included in.

A single move can be either of "D", "U", "L" or "R".

| Move | Directional translation |
| - | - |
| D = Down  | x=0,  y=1 |
| U = Up    | x=0,  y=-1 |
| L = Left  | x=-1, y=0 |
| R = Right | x=1,  y=0 |

### GAME_OVER
This message means that the game is now over, and a new game will start shortly. The connection between client and server will remain. The client is expected to wait until they get the "GAME_STARTING" message and the whole setup procedure is repeated (with new boards and opponents).

This message will also be sent to all remaining players of a game if a player disconnects. 

### Example of complete flow
This example contains all data sent between the client and server, including preludes from the server.
```
# Opening message
Server -> Client: "GAME_STARTING"

# Serialized boards       Prelude          N Boards      Width   Height   Row data
Server -> Client:        [0, 0, 0, 14,     0, 0, 0, 1,   0, 8,   0, 6,    66, 0, 0, 0, 0, 66]

# Player position data   Prelude          P1  X1  Y1    P2  X2 Y2     P3   X3  Y3    P4   X4  Y4
Server -> Client:        [0, 0, 0, 12,    1,  0,  0,    2,  0, 5,     3,   7,  0,    4,   7,  5]

# Player number          Prelude       Player number (Can be 1, 2, 3 or 4)
Server -> Client:        [0, 0, 0, 1,  2]

# SETUP_COMPLETE_SEND_MOVES
Server -> Client: "SETUP_COMPLETE_SEND_MOVES"

               If more than one board: 4 Board = "RLUD". Each single move can be one of ["L", "R", "U", "D"]
Client -> Server: "R"


### REPEAT THIS SECTION UNTIL MESSAGE "GAME_OVER" ###

# Player position data. Same as previous, but with updated X and Y values. (Here I only updated player 2)
Server -> Client:        [0, 0, 0, 12,    1,  0,  0,    2,  1, 5,     3,   7,  0,    4,   7,  5]

               If more than one board: 4 Board = "RLUD". Each single move can be one of ["L", "R", "U", "D"]
Client -> Server: "R"

### END REPEATED SECTION ###

# Game over message
Server -> Client: "GAME_OVER"

# The game is now over. The server will reset the board states and then start a new game by repeating the entire procedure again

```