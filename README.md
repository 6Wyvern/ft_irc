*This project has been created as part of the 42 curriculum by iconejo- and manualva.*

# FT_IRC 42

## Description

This project implements an IRC server in C++98. Clients connect via TCP, register with a password, a nickname, and a username, and can communicate with each other through channels or private messages.

### What is the RFC 1459 protocol?

RFC 1459 describes the IRC (Internet Relay Chat) protocol, a text-based protocol for real-time communication. It defines how clients and servers connect and how commands, responses, and channels are represented. This project implements a subset of its commands to manage users, channels, and messages.

### Estructura del proyecto

```text
ft_irc/
├── src/
│   ├── commands/
│   │   ├── ChannelCommands.cpp       # TOPIC and MODE
│   │   ├── MemberCommands.cpp        # JOIN, PART, QUIT, INVITE and KICK
│   │   ├── MessageCommands.cpp       # PRIVMSG
│   │   └── RegistrationCommands.cpp  # PASS, NICK and USER
│   ├── Channel.cpp                   # Internal Channel Management
│   ├── Client.cpp                    # Client Connected
│   ├── CommandHandler.cpp            # Command Distribution and Management
│   ├── Message.cpp                   # IRC Message Parser
│   └── Server.cpp                    # Server and Network Connections
├── include/
│   ├── Channel.hpp
│   ├── Client.hpp
│   ├── CommandHandler.hpp
│   ├── Message.hpp
│   └── Server.hpp
├── main.cpp
├── Makefile
└── README.md
```

## Implemented Commands

| Command | Description |
| --- | --- |
| `PASS <password>` | Sends the password required by the server. |
| `NICK <nickname>` | Sets or changes the nickname (maximum 9 characters). |
| `USER <username> 0 * :<real name>` | Provides the username and real name. |
| `JOIN <#channel>` | Joins a channel or creates it if it does not exist. Multiple channels can be specified, separated by commas. |
| `PART <#channel> [ :<reason> ]` | Leaves a channel. |
| `PRIVMSG <user or #channel> :<message>` | Sends a private message to a user or to channel members. |
| `INVITE <user> <#channel>` | Invites a user to a channel. In `+i` channels, only an operator can invite users. |
| `QUIT [ :<reason> ]` | Logs the user out. |
| `MODE <#channel> [modes] [parameters]` | Queries or changes the channel modes. |
| `TOPIC <#channel> [ :<topic> ]` | Queries or sets the channel topic. |
| `KICK <#channel> <user> [ :<reason> ]` | Kicks a user from the channel (requires operator privileges). |

The available channel modes are `+i` (invite-only), `+t` (only operators can change the topic), `+k <password>` (password required to enter), `+l <limit>` (user limit), and `+o <user>` (grants operator status). These can be removed with `-`, for example, `MODE #general -i`.

## Instructions

### Compile and Run

From the project directory, compile the server:

```bash
make
```

This generates the `ircserv` executable. To remove the object files, use `make clean`; to also remove the executable, use `make fclean`.

Start the server by specifying a port (between 1 and 65535) and a non-empty password:

```bash
./ircserv <port> <password>
```

For example:

```bash
./ircserv 6667 secret-key
```

### Connecting with a Client

With the server running, open another terminal and connect to the same host and port:

```bash
nc 127.0.0.1 6667
```

Register the client by typing these commands, one per line, and replacing the example values:

```text
PASS secret-key
NICK ana
USER ana 0 * :Ana Example
```

Once all three pieces of information have been received correctly, the server will respond with the numeric welcome message `001`.

### Examples of Use

```text
JOIN #general
TOPIC #general :Team conversation
PRIVMSG #general :Hello everyone
PRIVMSG ana :Hello, Ana
```

The user who creates a channel becomes the operator. For example, they can set a passphrase and a user limit as follows:

```text
MODE #general +k channel-passphrase
MODE #general +l 10
```

To join that channel, other clients must enter the passphrase:

```text
JOIN #general channel-passphrase
```

## Resources

- [RFC 1459](https://www.rfc-editor.org/info/rfc1459/)
- Graphical IRC client: [HexChat](https://hexchat.github.io/)

### Checking with Valgrind

The Makefile compiles with debug symbols (`-g3`). To check for memory leaks and open file descriptors, run:

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes --track-fds=yes ./ircserv 6667 secret-key
```

- `--leak-check=full` displays details about leaked memory blocks.
- `--show-leak-kinds=all` includes all memory leak categories.
- `--track-origins=yes` helps locate the source of uninitialized values.
- `--track-fds=yes` reports file descriptors that remain open at program termination.
