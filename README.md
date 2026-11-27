*This project has been created as part of the 42 curriculum by iconejo- and manualva.*

# FT_IRC 42

## Description

Este proyecto implementa un servidor IRC en C++98. Los clientes se conectan por TCP, se registran con una contraseña, un nickname y un nombre de usuario, y pueden comunicarse entre sí mediante canales o mensajes privados.

### ¿Qué es el protocolo RFC 1459?

El RFC 1459 describe el protocolo IRC (Internet Relay Chat), un protocolo de texto para la comunicación en tiempo real. Define cómo se conectan clientes y servidores y cómo se representan los comandos, las respuestas y los canales. Este proyecto implementa un subconjunto de sus comandos para gestionar usuarios, canales y mensajes.

### Estructura del proyecto

```text
ft_irc/
├── src/
│   ├── commands/
│   │   ├── ChannelCommands.cpp       # TOPIC y MODE
│   │   ├── MemberCommands.cpp        # JOIN, PART, QUIT, INVITE y KICK
│   │   ├── MessageCommands.cpp       # PRIVMSG
│   │   └── RegistrationCommands.cpp  # PASS, NICK y USER
│   ├── Channel.cpp                   # Gestión interna de los canales
│   ├── Client.cpp                    # Cliente conectado
│   ├── CommandHandler.cpp            # Distribución y gestión de comandos
│   ├── Message.cpp                   # Parser de mensajes IRC
│   └── Server.cpp                    # Servidor y conexiones de red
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

## Comandos implementados

| Comando | Descripción |
| --- | --- |
| `PASS <contraseña>` | Envía la contraseña requerida por el servidor. |
| `NICK <nickname>` | Establece o cambia el nickname (máximo 9 caracteres). |
| `USER <usuario> 0 * :<nombre real>` | Proporciona el nombre de usuario y el nombre real. |
| `JOIN <#canal>` | Entra en un canal o lo crea si no existe. Se pueden indicar varios canales separados por comas. |
| `PART <#canal> [ :<motivo> ]` | Sale de un canal. |
| `PRIVMSG <usuario o #canal> :<mensaje>` | Envía un mensaje privado a un usuario o a los miembros del canal. |
| `INVITE <usuario> <#canal>` | Invita a un usuario a un canal. En canales `+i`, solo un operador puede invitar. |
| `QUIT [ :<motivo> ]` | Desconecta al usuario. |
| `MODE <#canal> [modos] [parámetros]` | Consulta o cambia los modos del canal. |
| `TOPIC <#canal> [ :<tema> ]` | Consulta o establece el tema del canal. |
| `KICK <#canal> <usuario> [ :<motivo> ]` | Expulsa a un usuario del canal (requiere ser operador). |

Los modos de canal disponibles son `+i` (solo por invitación), `+t` (solo operadores pueden cambiar el tema), `+k <contraseña>` (clave para entrar), `+l <límite>` (límite de usuarios) y `+o <usuario>` (otorga estado de operador). Se pueden quitar con `-`, por ejemplo `MODE #general -i`.

## Instrucciones

### Compilar y ejecutar

Desde el directorio del proyecto, compila el servidor:

```bash
make
```

Esto genera el ejecutable `ircserv`. Para eliminar los archivos objeto usa `make clean`; para eliminar también el ejecutable usa `make fclean`.

Inicia el servidor indicando un puerto (entre 1 y 65535) y una contraseña no vacía:

```bash
./ircserv <puerto> <contraseña>
```

Por ejemplo:

```bash
./ircserv 6667 clave-secreta
```

### Conectarse con un cliente

Con el servidor en marcha, abre otra terminal y conéctate al mismo equipo y puerto:

```bash
nc 127.0.0.1 6667
```

Registra el cliente escribiendo estos comandos, uno por línea y sustituyendo los valores de ejemplo:

```text
PASS clave-secreta
NICK ana
USER ana 0 * :Ana Ejemplo
```

Cuando se hayan recibido los tres datos correctamente, el servidor responderá con el mensaje de bienvenida numérico `001`.

### Ejemplos de uso

```text
JOIN #general
TOPIC #general :Conversación del equipo
PRIVMSG #general :Hola a todos
PRIVMSG ana :Hola, Ana
```

El usuario que crea un canal se convierte en operador. Por ejemplo, puede establecer una clave y un límite de usuarios así:

```text
MODE #general +k clave-del-canal
MODE #general +l 10
```

Para unirse a ese canal, los demás clientes deben indicar la clave:

```text
JOIN #general clave-del-canal
```

## Recursos

- [RFC 1459](https://www.rfc-editor.org/info/rfc1459/)
- Cliente IRC gráfico: [HexChat](https://hexchat.github.io/)

### Comprobación con Valgrind

El Makefile compila con símbolos de depuración (`-g3`). Para comprobar pérdidas de memoria y descriptores abiertos, ejecuta:

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes --track-fds=yes ./ircserv 6667 clave-secreta
```

- `--leak-check=full` muestra el detalle de los bloques de memoria perdidos.
- `--show-leak-kinds=all` incluye todas las categorías de memoria.
- `--track-origins=yes` ayuda a localizar el origen de valores no inicializados.
- `--track-fds=yes` informa de los descriptores que permanecen abiertos al finalizar.
