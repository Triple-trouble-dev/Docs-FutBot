# Alcance del proyecto
## Descripción general
FutBot es una plataforma web multijugador de fútbol en la que los usuarios programan mediante código Python el comportamiento de sus jugadores en lugar de controlarlos directamente. Cada usuario administra un club, crea jugadores, define comportamientos y arma una alineación para participar en partidos de liga o amistosos. Los partidos pueden ser observados en tiempo real por otros usuarios.

**Usuarios objetivo**: FutBot está dirigido a usuarios interesados en videojuegos de fútbol mediante programación en Python, por lo que requiere conocimientos básicos del lenguaje.

## Gestión de cuentas
Los usuarios pueden registrarse mediante email, contraseña y nombre de usuario. El sistema valida los datos y verifica que el email no esté asociado a otra cuenta. Los usuarios pueden iniciar y cerrar sesión y modificar su contraseña.

## Gestión de clubes
Cada usuario posee un único club, que debe crear al registrarse. Este contiene nombre, logo o avatar, dos colores identificatorios, jugadores, alineación (tres titulares y tres suplentes), comportamientos y posicionamiento inicial. El nombre, logo, avatar y colores pueden modificarse.
Los usuarios pueden consultar otros clubes, incluyendo sus jugadores, estadísticas, historial de partidos y ligas. Un usuario puede participar en múltiples ligas y utilizar los mismos jugadores en diferentes ligas.

## Gestión de jugadores
El usuario puede crear jugadores pertenecientes a su club. Cada uno posee nombre, número único dentro del club y cinco atributos PACSS: Power, fuerza de pateo; Agility, frecuencia con la que puede volver a patear; Control, distancia desde la que puede alcanzar o tocar la pelota; Speed, velocidad y aceleración; y Strength, capacidad de imponerse en choques.
El nombre y los atributos se establecen al crear el jugador y no pueden modificarse. Cada atributo es un entero entre 20 y 100 y los cinco deben sumar exactamente 300.

## Comportamientos
Los jugadores se controlan mediante comportamientos compuestos por un nombre y código Python. Los usuarios pueden crearlos, consultarlos, modificarlos y eliminarlos mientras no participen en un partido en curso. Cada comportamiento posee un nombre único dentro del club y código sintácticamente válido.
Durante un partido pueden asignarse comportamientos a los jugadores en cualquier momento, aplicándose a partir del siguiente tick.

**Primitivas** : El sistema proporciona primitivas, funciones utilizadas para programar el comportamiento de los jugadores.

## Ligas
Las ligas permiten que varios clubes compitan mediante partidos programados.
**Creación e incorporación**: Los usuarios pueden crear ligas indicando nombre, duración de los partidos, cantidad mínima y máxima de equipos y modalidad pública o privada, con contraseña en este último caso. Los valores no especificados utilizan sus valores predeterminados y el creador ingresa automáticamente.
Los usuarios pueden consultar y unirse a ligas abiertas que no hayan alcanzado el máximo de equipos. Las públicas son accesibles directamente y las privadas requieren contraseña. Para participar se necesitan al menos seis jugadores, lineup, posicionamiento inicial y comportamiento inicial para cada titular.
**Inicio y finalización**: La liga comienza en estado pendiente. Al alcanzar el mínimo de equipos, su creador puede iniciarla o esperar más participantes. Una vez iniciada, no pueden incorporarse ni abandonar equipos. Al finalizar todos los partidos pasa a finalizada y puede ser eliminada por su creador.
Los usuarios logueados pueden consultar fixture, tabla, partidos y datos de la liga, incluyendo equipos inscriptos y estado (pendiente, en curso o finalizada).
A
## Amigos e Inbox
Los usuarios pueden buscar usuarios por nombre y enviar solicitudes de amistad, que pueden aceptarse o rechazarse desde el inbox. Al aceptar se registra la amistad y se notifica al solicitante; al rechazar se descarta y se notifica al emisor. Las amistades pueden listarse, buscarse y cancelarse.
El inbox también contiene invitaciones a partidos amistosos, mostrando emisor o destinatario, estado (pendiente, aceptada o rechazada) y las acciones disponibles.

## Partidos
Para disputar un partido se requieren tres titulares, tres suplentes y un comportamiento inicial para cada titular.
Distribución del tiempo y cambios
La duración es configurable en ligas y amistosos y se divide en cuatro partes iguales. Los eventos son inicio, primer cooling break, medio tiempo, segundo cooling break y fin.
Los cambios se solicitan en cualquier momento pero se aplican en la siguiente pausa, con un máximo de un cambio por pausa. Los comportamientos pueden reasignarse en cualquier momento a los jugadores en campo.

## Información visible
Durante el partido se visualizan cancha, jugadores y pelota, junto con posiciones, arcos, resultado, tiempo transcurrido y clubes. También pueden consultarse nombres y PACSS de los jugadores y sus comportamientos asignados.

## Partidos amistosos
Un usuario puede proponer un amistoso a cualquiera de sus amigos. La invitación aparece en el inbox y puede aceptarse o rechazarse. Al aceptarla, ambos usuarios definen su lineup y posicionamiento y el partido comienza automáticamente.

## Historial de partidos
El usuario puede consultar su historial de partidos de liga y amistosos, incluyendo rival, liga cuando corresponda y resultado. También puede consultar el historial de otros clubes y los próximos partidos de las ligas en las que participa.

## Observación de partidos
Cualquier usuario logueado puede observar en tiempo real un partido en curso.

## Ranking global
El sistema cuenta con un ranking que ordena los clubes según los puntos acumulados en sus partidos. Cualquier usuario logueado puede consultarlo. Se muestra posición, nombre, logo y puntos de cada club, resaltando el club del usuario.
