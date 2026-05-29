


---

## 1. Descripción General de la Aplicación y Alcance

LobbyLink es una plataforma backend (API REST) diseñada para conectar a jugadores de videojuegos mediante la creación, búsqueda y gestión de "salas de espera" (lobbies) virtuales. El sistema soluciona el problema de la fragmentación en la búsqueda de compañeros de equipo, ofreciendo un espacio centralizado donde los usuarios pueden organizar partidas de forma estructurada y segura.

**Alcance del Sistema:**
La aplicación abarca la gestión integral del ciclo de vida de un lobby y la identidad de los jugadores. Las funcionalidades principales que delimitan este producto de software incluyen:

* **Gestión de Identidad y Seguridad:** Sistema de registro y autenticación mediante tokens para proteger el acceso a la plataforma.
* **Administración de Lobbies:** Capacidad de crear, visualizar, filtrar, cancelar y finalizar salas de juego, especificando el título, el videojuego, la fecha y los cupos máximos.
* **Coordinación de Equipos:** Mecanismo que permite a los usuarios inscribirse en salas activas y acceder a canales de comunicación privados (ej. enlaces de Discord), los cuales se mantienen ocultos para usuarios no participantes.

El alcance actual se centra estrictamente en el flujo central de emparejamiento manual (Matchmaking) y la arquitectura de datos, garantizando alta cohesión y bajo acoplamiento. Funcionalidades periféricas como cruce algorítmico de horarios o sistemas de reputación quedan fuera del alcance de esta versión principal para asegurar la estabilidad del núcleo del negocio.

---

## 2. Requerimientos Funcionales (RF)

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
---

## 3. Requerimientos No Funcionales y Restricciones Tecnológicas



| ID | Restricción / Arquitectura |
| :--- | :--- |
| **[RNF01](https://github.com/jefer02/LobbyLink_backend/issues/14#issue-4537227965)** | Backend |
| **[RNF02](https://github.com/jefer02/LobbyLink_backend/issues/15#issue-4537246007)** | Base de Datos |
| **[RNF03](https://github.com/jefer02/LobbyLink_backend/issues/16#issue-4537250362)** | Arquitectura Clean |
| **[RNF04](https://github.com/jefer02/LobbyLink_backend/issues/17#issue-4537253705)** | Seguridad y Cifrado |
| **[RNF05](https://github.com/jefer02/LobbyLink_backend/issues/18#issue-4537257664)** | Documentación API |
| **[RNF06](https://github.com/jefer02/LobbyLink_backend/issues/19#issue-4537262397)** | Validación de Datos |
| **[RNF07](https://github.com/jefer02/LobbyLink_backend/issues/20#issue-4537301471)** | Manejo Global de Excepciones |
| **[RNF08](https://github.com/jefer02/LobbyLink_backend/issues/21#issue-4537303778)** | Performance e Indexación |
---

## 4. Historias de Usuario Principales

| ID | Historia de Usuario |
| :--- | :--- |
| **HU01** | Como usuario nuevo, quiero registrarme con mi email y contraseña, para poder acceder a la plataforma. |
| **HU02** | Como jugador, quiero iniciar sesión y obtener mi token de acceso, para realizar operaciones seguras. |
| **HU03** | Como creador, quiero publicar un lobby indicando el juego, fecha y cupos, para reclutar compañeros de equipo. |
| **HU04** | Como jugador, quiero ver la lista de lobbies disponibles y buscar por videojuego, para encontrar una partida de mi interés. |
| **HU05** | Como jugador, quiero unirme a un lobby que tenga cupos disponibles, para asegurar mi participación en la partida. |
| **HU06** | Como participante inscrito, quiero poder ver el enlace oculto de Discord del lobby, para comunicarme por voz/texto con el resto del equipo. |
| **HU07** | Como participante inscrito, quiero abandonar un lobby al que me uní, para liberar mi cupo si ya no puedo jugar. |
| **HU08** | Como creador del lobby, quiero cancelar la sala que creé, para notificar que la sesión de juego ya no se llevará a cabo. |
| **HU09** | Como creador del lobby, quiero marcar la partida como completada, para dar por finalizado el ciclo exitoso del lobby. |

---

## 5. Casos de Uso Estructurales

### Caso de Uso 1: Crear Lobby
* **Actor:** Usuario Autenticado.
* **Precondiciones:** El usuario envía un token JWT válido en la cabecera HTTP de autorización.
* **Flujo Principal:**
  1. El usuario envía un POST a `/api/lobbies` con el payload de datos.
  2. El sistema valida la integridad de los campos enviados.
  3. El sistema extrae el ID del usuario desde el JWT.
  4. El sistema persiste el documento en MongoDB, asignando al usuario como `creatorId` y agregándolo a la lista de participantes. El estado se inicializa en `PUBLISHED`.
  5. Se retorna código `201 Created` con la estructura del lobby generado.
* **Excepciones:** Si el payload incumple reglas (ej. cupos menores a 2), se retorna error `400 Bad Request`.

### Caso de Uso 2: Unirse a un Lobby
* **Actor:** Usuario Autenticado.
* **Precondiciones:** El lobby solicitado existe en la base de datos y su estado es `PUBLISHED`.
* **Flujo Principal:**
  1. El usuario envía una petición POST a `/api/lobbies/{id}/join`.
  2. El sistema verifica que la longitud del arreglo de participantes sea menor que `maxPlayers`.
  3. El sistema valida que el usuario no se encuentre previamente en la lista de inscritos.
  4. Se ejecuta una operación atómica (equivalente a `$push`) para añadir el ID del usuario al arreglo.
  5. Si con esta operación los participantes igualan el límite de cupos, el sistema muta automáticamente el estado del lobby a `FULL`.
  6. Se retorna código `200 OK`.
* **Excepciones:** Si el lobby alcanzó su límite o no está en `PUBLISHED`, se responde con `400 Bad Request`. Si el usuario ya pertenece al lobby, se responde con `409 Conflict`.

### Caso de Uso 3: Abandonar un Lobby
* **Actor:** Usuario Autenticado (Participante).
* **Precondiciones:** El usuario está inscrito en el lobby y el estado no es `COMPLETED` ni `CANCELLED`.
* **Flujo Principal:**
  1. El usuario envía una petición DELETE a `/api/lobbies/{id}/leave`.
  2. El sistema ejecuta una operación atómica (equivalente a `$pull`) para remover al usuario del arreglo.
  3. Si el estado actual del lobby era `FULL`, el sistema actualiza el estado retrocediéndolo a `PUBLISHED`.
  4. Se retorna código `200 OK`.
* **Excepciones:** Si el usuario no pertenece al lobby o si es el creador del mismo, se responde con `400 Bad Request`.

### Caso de Uso 4: Listar y Ver Detalle de Lobby (Gestión de Privacidad)
* **Actor:** Usuario Autenticado.
* **Precondiciones:** El usuario posee un JWT válido.
* **Flujo Principal:**
  1. El usuario solicita ver un lobby específico mediante un GET a `/api/lobbies/{id}`.
  2. El sistema compara el ID del usuario extraído del JWT contra el `creatorId` y la lista de participantes del documento.
  3. Si el usuario es el creador o un participante, el sistema mapea la entidad a un `LobbyDetailDTO`, incluyendo el enlace privado de comunicación.
  4. Si el usuario NO pertenece a la sala, el sistema mapea la entidad a un `LobbySummaryDTO`, omitiendo por completo el enlace privado.
  5. Se retorna código `200 OK` con el DTO correspondiente.
* **Excepciones:** Si el ID del lobby no existe, se retorna `404 Not Found`.

### Caso de Uso 5: Cancelar o Finalizar Lobby
* **Actor:** Creador del Lobby.
* **Precondiciones:** El lobby está registrado y su estado actual es `PUBLISHED` o `FULL`.
* **Flujo Principal:**
  1. El usuario envía una petición PUT a `/api/lobbies/{id}/cancel` (o `/api/lobbies/{id}/complete`).
  2. El sistema valida que el ID del usuario extraído de las claims del JWT **coincida exactamente** con el atributo `creatorId` del documento.
  3. Se actualiza el estado a `CANCELLED` (o `COMPLETED`).
  4. Se retorna código `200 OK`.
* **Excepciones:** Si el `userId` extraído del JWT no coincide con el `creatorId`, el sistema aborta la operación retornando un error `403 Forbidden`.