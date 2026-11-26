*This project has been created as part of the 42 curriculum by iconejo- and manualva.*

# FT_IRC 42

### DESCRIPTION

#### ¿Qué es el protocolo RFC 1459?

#### Estructura del projecto:
```
ft_irc/
|
├── src/
|   ├── commands/
|   |   ├── ChannelCommands.cpp         #TOPIC y MODE.
|   |   ├── MemberCommands.cpp          #JOIN, PART, QUIT, INVITE y KICK.
|   |   ├── MessageCommands.cpp         #PRIVMSG.
|   |   └── RegistrationCommands.cpp    #PASS, NICK y USER.
|   ├── Channel.cpp         #Implementa la gestión interna de los canales
|   ├── Client.cpp          #Implementa la clase Client.
|   ├── CommandHandler.cpp  #Actúa como distribuidor de comandos
|   ├── Message.cpp         #Implementa el parser del protocolo IRC.
|   └── Server.cpp          #Es el núcleo de red del proyecto.
|
├── include/
|   ├── Channel.hpp         #Representa un canal IRC.
|   ├── Client.hpp          #Representa a un usuario conectado.
|   ├── CommandHandler.hpp  #Declara el sistema que procesa los comandos recibidos.
|   ├── Message.hpp         #Representa un comando IRC ya separado prefijo opcional, comando y parámetros.
|   └── Server.hpp          #Define el servidor IRC.
|
├── main.cpp    #Es el punto de entrada del programa.
├── Makefile    #Compilador
└── README.md
```

#### Lista de comandos
Estos son los comandos que están implementados en este proyecto:
| Command   | Description                                                     |
| --------- | --------------------------------------------------------------- |
| `NICK`    | Sets or changes the nickname of a user                          |
| `USER`    | Registers a new user with username and real name                |
| `JOIN`    | Joins one or more channels (creates channel if not exists)      |
| `PART`    | Leaves a channel                                                |
| `PRIVMSG` | Sends a private message to a user or channel                    |
| `INVITE`  | Invites a user to the channel and allows joining if invite-only |
| `PASS`    | Inputs password                                                 |
| `QUIT`    | Disconnects the user with an optional message                   |
| `MODE`    | Changes or queries channel/user modes                           |
| `TOPIC`   | Gets or sets the topic of a channel                             |
| `KICK`    | Removes a user from a channel (requires operator status)        |

### INSTRUCTIONS

### RESOURCES

- References:
    * [RFC  1459](https://www.rfc-editor.org/info/rfc1459/#section-8.2)
- Tools:
    * Valgrind. Usar el comando valgrind junto a unos flags para ver los fallos:
        Makefile:
        ```make
        CXXFLAGS = -Wall -Wextra -Werror -std=c++98 -g3 -Iinclude
        ```
        -g3: Para ver líneas exactas de código en los errores.

        Comando:
        ```bash
        valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes --track-fds=yes ./ircserv <puerto> <contraseña>
        ```
        --leak-check=full: Muestra el detalle de cada bloque de memoria perdido.

        --show-leak-kinds=all: Incluye still reachable (crucial en 42, ya que los evaluadores suelen revisar que todo esté en 0 bytes in 0 blocks).

        --track-origins=yes: Indica dónde se originaron valores no inicializados (muy útil para errores con poll() o struct sockaddr).

        --track-fds=yes: Vital en ft_irc. Lista todos los file descriptors (sockets) que quedaron abiertos al cerrar el servidor. Debe mostrar solo los estándares (0, 1, 2).
- Cliente IRC real, el HexChat.
