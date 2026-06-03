


---


## Descripción General de la Aplicación y Alcance

LobbyLink es una plataforma diseñada para conectar a jugadores de videojuegos mediante la creación, búsqueda y gestión de "salas de espera" (lobbies) virtuales. El sistema soluciona el problema de la fragmentación en la búsqueda de compañeros de equipo, ofreciendo un espacio centralizado donde los usuarios pueden organizar partidas de forma estructurada y segura.

**Alcance del Sistema:**

La aplicación abarca la gestión integral del ciclo de vida de un lobby y la identidad de los jugadores. Además, el sistema incluye la gestión de un catálogo de videojuegos, la administración de participaciones individuales de usuarios en lobbies, el manejo de invitaciones privadas entre jugadores y la posibilidad de formar equipos dentro de cada lobby para una mejor organización de las partidas.

Las funcionalidades principales que delimitan este producto de software incluyen:

- **Gestión de Identidad y Seguridad:** Sistema de registro y autenticación mediante tokens para proteger el acceso a la plataforma.
- **Administración de Lobbies:** Capacidad de crear, visualizar, filtrar, cancelar y finalizar salas de juego.
- **Coordinación de Equipos:** Mecanismo que permite a los usuarios inscribirse en salas activas y acceder a canales de comunicación privados (ej. enlaces de Discord), los cuales se mantienen ocultos para usuarios no participantes.


---

##  Requerimientos Funcionales 

| ID | Requerimiento |
| :--- | :--- |
| **[RF01](https://github.com/jefer02/LobbyLink_backend/issues/3#issue-4537102096)** | Registro y Autenticación |
| **[RF02](https://github.com/jefer02/LobbyLink_backend/issues/4#issue-4537138174)** | Crear Lobby |
| **[RF03](https://github.com/jefer02/LobbyLink_backend/issues/5#issue-4537184628)** | Listar y Filtrar |
| **[RF04](https://github.com/jefer02/LobbyLink_backend/issues/7#issue-4537192516)** | Unirse a Lobby |
| **[RF05](https://github.com/jefer02/LobbyLink_backend/issues/7#issue-4537192516)** | Privacidad de Enlaces |
| **[RF06](https://github.com/jefer02/LobbyLink_backend/issues/9#issue-4537196717)** | Cancelar Lobby |
| **[RF07](https://github.com/jefer02/LobbyLink_backend/issues/10#issue-4537199411)** | Gestión de Estados |
| **[RF08](https://github.com/jefer02/LobbyLink_backend/issues/11#issue-4537201209)** | Notificaciones In-App |
| **[RF09](https://github.com/jefer02/LobbyLink_backend/issues/12#issue-4537202113)** | Actualizar Perfil |
| **[RF10](https://github.com/jefer02/LobbyLink_backend/issues/13#issue-4537203723)** | Abandonar Lobby |
| **[RF11](https://github.com/jefer02/LobbyLink_backend/issues/22#issue-4577099288)** | Gestión de Videojuegos |
| **[RF12](https://github.com/jefer02/LobbyLink_backend/issues/23#issue-4577102017)** | Participaciones |
| **[RF13](https://github.com/jefer02/LobbyLink_backend/issues/24#issue-4577104971)** | Invitaciones |
| **[RF14]((Equipos): Un lobby podrá contener equipos y los participantes podrán ser asignados a ellos)** | Equipos |
---


## Requerimientos No Funcionales y Restricciones Tecnológicas



| ID | Restricción / Arquitectura |
| :--- | :--- |
| **[RNF01](https://github.com/jefer02/LobbyLink_backend/issues/14#issue-4537227965)** | Backend |
| **[RNF02](https://github.com/jefer02/LobbyLink_backend/issues/15#issue-4537246007)** | Base de Datos |
| **[RNF03](https://github.com/jefer02/LobbyLink_backend/issues/16#issue-4537250362)** | documentación |
| **[RNF04](https://github.com/jefer02/LobbyLink_backend/issues/17#issue-4537253705)** | funciona en diferentes navegadores |
| **[RNF05](https://github.com/jefer02/LobbyLink_backend/issues/18#issue-4537257664)** | ver enlace  |
| **[RNF06](https://github.com/jefer02/LobbyLink_backend/issues/19#issue-4537262397)** |  fácil de usar |
| **[RNF07](https://github.com/jefer02/LobbyLink_backend/issues/20#issue-4537301471)** | Codigo organizado |

---

##  Historias de Usuario Principales


ID | Historia de Usuario | Prioridad
-- | -- | --
**[HU01] | Registro de nuevo usuario | Alta
**[HU01]  | Inicio de sesión y obtención de token JWT | Alta
**[HU01]  | Publicar un nuevo lobby | Alta
**[HU01] | Listar y filtrar lobbies disponibles | Alta
**[HU01] | Unirse a un lobby | Alta
**[HU01]  | Ver enlace privado del lobby | Alta
**[HU01]  | Abandonar un lobby | Media
**[HU01]  | Cancelar un lobby (creador) | Alta
**[HU01] | Marcar lobby como completado (creador) | Media
**[HU01]  | Actualizar perfil de usuario (gamertag) | Baja
**[HU01]  | Consultar notificaciones in-app | Baja
**[HU01]  | Gestionar catálogo de videojuegos | Media
**[HU01]  | Enviar invitación a lobby | Media
**[HU01]  | Gestionar participaciones y equipos | Media




##  Casos de Uso 



### Caso de Uso 1: Crear un Lobby

- **Actor:** Jugador Autenticado
- **Precondiciones:** El usuario ha iniciado sesión en la plataforma.
- **Flujo Principal:**
    1. El jugador selecciona la opción de crear un nuevo lobby.
    2. El sistema muestra un formulario con los campos requeridos (título, videojuego, fecha y hora, cupos máximos y enlace de comunicación privado).
    3. El jugador completa la información y confirma la publicación.
    4. El sistema registra el lobby con el jugador como creador y participante inicial.
    5. El lobby aparece en la lista de lobbies activos.
- **Flujos Alternativos / Excepciones:**
    - Si algún campo obligatorio está incompleto o inválido, el sistema muestra un mensaje de error y no permite la creación.
- **Postcondiciones:** El lobby queda publicado en estado **PUBLISHED** y el creador puede ver el enlace privado.

### Caso de Uso 2: Unirse a un Lobby

- **Actor:** Jugador Autenticado
- **Precondiciones:** Existe al menos un lobby en estado activo con cupos disponibles.
- **Flujo Principal:**
    1. El jugador visualiza la lista de lobbies disponibles.
    2. Selecciona un lobby y solicita unirse.
    3. El sistema verifica que haya cupos y que el lobby esté activo.
    4. El jugador es añadido como participante.
    5. El sistema actualiza el estado del lobby si se alcanzó la capacidad máxima.
- **Flujos Alternativos / Excepciones:**
    - Si no hay cupos o el lobby no está activo, el sistema muestra un mensaje claro de error.
    - Si el jugador ya está inscrito, el sistema informa que ya pertenece al lobby.
- **Postcondiciones:** El jugador forma parte del lobby y puede ver el enlace privado de comunicación.

### Caso de Uso 3: Abandonar un Lobby

- **Actor:** Participante de un Lobby
- **Precondiciones:** El jugador está inscrito en un lobby que no ha sido cancelado ni completado.
- **Flujo Principal:**
    1. El jugador selecciona la opción de abandonar el lobby.
    2. El sistema verifica que no sea el creador (el creador debe cancelar).
    3. El jugador es removido de la lista de participantes.
    4. El sistema actualiza el estado del lobby si era FULL (vuelve a PUBLISHED).
- **Flujos Alternativos / Excepciones:**
    - Si el jugador es el creador, el sistema le indica que debe cancelar el lobby en lugar de abandonarlo.
- **Postcondiciones:** Se libera el cupo y el lobby vuelve a estar disponible para otros jugadores.

### Caso de Uso 4: Ver Detalle de un Lobby (Gestión de Privacidad)

- **Actor:** Jugador Autenticado
- **Precondiciones:** El jugador ha iniciado sesión.
- **Flujo Principal:**
    1. El jugador selecciona un lobby de la lista.
    2. El sistema muestra la información resumida del lobby.
    3. Si el jugador es el creador o participante, el sistema muestra adicionalmente el enlace privado de comunicación.
- **Flujos Alternativos / Excepciones:**
    - Si el jugador no pertenece al lobby, solo ve la información pública (sin el enlace privado).
- **Postcondiciones:** El jugador obtiene la información adecuada según su rol en el lobby.

### Caso de Uso 5: Cancelar o Finalizar un Lobby

- **Actor:** Creador del Lobby
- **Precondiciones:** El lobby existe y está en estado PUBLISHED o FULL.
- **Flujo Principal:**
    1. El creador selecciona la opción de cancelar o marcar como completado.
    2. El sistema verifica que sea el creador.
    3. El estado del lobby cambia a CANCELLED o COMPLETED.
    4. Se envían notificaciones a los participantes.
- **Flujos Alternativos / Excepciones:**
    - Si otro usuario intenta la acción, el sistema deniega el acceso.
- **Postcondiciones:** El lobby deja de estar activo y los participantes son notificados.

### Caso de Uso 6: Gestionar Catálogo de Videojuegos

- **Actor:** Usuario Autenticado
- **Precondiciones:** El usuario tiene permisos para gestionar el catálogo.
- **Flujo Principal:**
    1. El usuario accede a la sección de videojuegos.
    2. Puede agregar un nuevo videojuego (nombre, género, plataforma).
    3. Puede consultar la lista completa de videojuegos disponibles.
- **Postcondiciones:** Los videojuegos están disponibles para asociarlos al crear lobbies.

### Caso de Uso 7: Enviar Invitación y Gestionar Participación

- **Actor:** Creador o Participante de un Lobby
- **Precondiciones:** El jugador está dentro de un lobby y hay otros usuarios en la plataforma.
- **Flujo Principal:**
    1. El jugador selecciona a otro usuario y envía una invitación.
    2. El usuario invitado recibe la invitación.
    3. Al aceptar, se crea la participación y se puede asignar a un equipo dentro del lobby.
- **Flujos Alternativos / Excepciones:**
    - Si el usuario invitado rechaza o ya está en el lobby, la invitación se actualiza o se cancela.
- **Postcondiciones:** El usuario invitado se une al lobby y puede ser asignado a un equipo.