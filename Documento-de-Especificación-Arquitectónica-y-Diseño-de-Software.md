1. Descripción General de la Aplicación y Alcance

LobbyLink es una plataforma backend (API REST) diseñada para conectar a jugadores de videojuegos mediante la creación, búsqueda y gestión de "salas de espera" (lobbies) virtuales. El sistema soluciona el problema de la fragmentación en la búsqueda de compañeros de equipo, ofreciendo un espacio centralizado donde los usuarios pueden organizar partidas de forma estructurada y segura.

Alcance del Sistema:
La aplicación abarca la gestión integral del ciclo de vida de un lobby y la identidad de los jugadores. Las funcionalidades principales que delimitan este producto de software incluyen:

    Gestión de Identidad y Seguridad: Sistema de registro y autenticación mediante tokens para proteger el acceso a la plataforma.

    Administración de Lobbies: Capacidad de crear, visualizar, filtrar, cancelar y finalizar salas de juego, especificando el título, el videojuego, la fecha y los cupos máximos.

    Coordinación de Equipos: Mecanismo que permite a los usuarios inscribirse en salas activas y acceder a canales de comunicación privados (ej. enlaces de Discord), los cuales se mantienen ocultos para usuarios no participantes.

El alcance actual se centra estrictamente en el flujo central de emparejamiento manual (Matchmaking) y la arquitectura de datos, garantizando alta cohesión y bajo acoplamiento. Funcionalidades periféricas como cruce algorítmico de horarios o sistemas de reputación quedan fuera del alcance de esta versión principal para asegurar la estabilidad del núcleo del negocio.
