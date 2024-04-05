# Introduction
Write something here about the game itself


## Message protocol
This diagram shows when the different messages are sent between the client and the game server.

[<img src="http://www.plantuml.com/plantuml/png/dP3DQeGm58NtUOgBNVS5N1Ij3L9eL3JjfXH9oMK8n4Jo8ymy_MH6S3OE3BCz-JxEoIry42x4IPC1tO8ENj-WqWfDoA4k6Hq7NlRyiwbttbEYX5OdbF1kXPD-X-cqEAPajbu5PGr84SHzpCJf7zrU5UNVtLYrhFkYF8sYpSV8sXywa9MuiAkL0xCBUa8EpiOPUfnH18WcA0tPzKT9wxFdfpxGZKQIpVnzSIZ_RlwsWHI9IvS_0m00">](http://www.plantuml.com/plantuml/png/dP3DQeGm58NtUOgBNVS5N1Ij3L9eL3JjfXH9oMK8n4Jo8ymy_MH6S3OE3BCz-JxEoIry42x4IPC1tO8ENj-WqWfDoA4k6Hq7NlRyiwbttbEYX5OdbF1kXPD-X-cqEAPajbu5PGr84SHzpCJf7zrU5UNVtLYrhFkYF8sYpSV8sXywa9MuiAkL0xCBUa8EpiOPUfnH18WcA0tPzKT9wxFdfpxGZKQIpVnzSIZ_RlwsWHI9IvS_0m00)

## Message descriptions
All messages from the server contain a 4 byte long prelude. Please see the "Client - Server Handshake" for more information.
The client should not add a 4 byte prelude.

### GAME_STARTING
A simple string
```
"GAME_STARTING"
```

### Serialized Boards
This one requires a bit of explaining. Hopefully I can get it fully explained later...
