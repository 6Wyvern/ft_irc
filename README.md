*This project has been created as part of the 42 curriculum by iconejo- and manualva.*

# FT_IRC 42

### DESCRIPTION

#### ¿Qué es el protocolo rfc 1459?

#### Estructura del projecto
```
ft_irc/
|
├── src/
|   ├── commands/
|   |   ├── ChannelCommands.cpp
|   |   ├── MemberCommands.cpp
|   |   ├── MessageCommands.cpp
|   |   └── RegistrationCommands.cpp
|   ├── Channel.cpp
|   ├── Client.cpp
|   ├── CommandHandler.cpp
|   ├── Message.cpp
|   └── Server.cpp
|
├── include/
|   ├── Channel.hpp
|   ├── Client.hpp
|   ├── CommandHandler.hpp
|   ├── Message.hpp
|   └── Server.hpp
|
├── main.cpp
├── Makefile
└── README.md
```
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
