# Technical details
This chapter describes the client server handshake when connecting to the server

## Server message prelude

The server always sends its messages with a 4 byte prelude, which describe the length of the message. This number does not include the 4 byte prelude itself.

TCP sends all data as bytes. When read, it gets all bytes in the order that they were sent.

```python
# Example
game_server_message -> "WELCOME"

Would translate to -> [0, 0, 0, 7, 87, 69, 76, 67, 79, 77, 69]

# The first four bytes are sent as if they were a continous unsigned 32 bit number
```

## Initial handshake

This diagram describes the initial handshake process between the server and the client. After this handshake is complete, control is handed over to the game.

[<img src="http://www.plantuml.com/plantuml/png/SoWkIImgAStDuGfEBIfBBLBGjLE0iAmKWa5I2ZcPnIMfUPbvwLpEEPcfUIN8AaAS0nIIy_FoKfDBiCW6fQQ3z1OfGAGGDa05h1ISy_FICejoOGeSKlDIW4u10000">](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuGfEBIfBBLBGjLE0iAmKWa5I2ZcPnIMfUPbvwLpEEPcfUIN8AaAS0nIIy_FoKfDBiCW6fQQ3z1OfGAGGDa05h1ISy_FICejoOGeSKlDIW4u10000)

# Message descriptions

All messages must follow these specific formats.

### TCP Connect

This is a regular TCP connection.

In python, this could be implemented like this.

```python
socket.create_connection((server_ip, server_port), time_out_seconds)
```

### Register Client

This message has to contain the following information:

- Start with “REGISTER”
- User id
    - A number between 100 and 2^30
- User name
    - The name of the user. Accepts digits, dashes (-) and characters
- Big endian
    - What format the client wants their binary data in
    Can be “1” or “0”

```python
user_id = 200
name = "Robo-Snake"
big_endian = "1"

# The string will look like this
"REGISTER:user_id={user_id},name={name},big_endian={big_endian}"
```

### Confirm client

The server will respond with one of two different messages:

- “OK”
    - Everything went alright, client is now registered
- “NOK”
    - Something went wrong, client is not registered

There are a few reasons for the server to send “NOK” at this stage. If any of the required parts are missing or malformed, the server will reject the registration.

# Example of initial handshake

```python
# Client side

server_ip = "1.1.1.1"
server_port = 9080
time_out_seconds = 10

user_id = 200
user_name = "RoboSnake"
big_endian = "1"

# Open TCP connection
con = socket.create_connection((server_ip, server_port), time_out_seconds)

# Send first register call
con.send(f'REGISTER:user_id={user_id},name={name},big_endian={big_endian}')

# Get response from server
message = con.get()

if message == "OK":
	# Registration successful
	return True

else:
	# Registration failed
	return False
```