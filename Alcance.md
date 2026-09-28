# Alcance del proyecto
## Descripción general
FutBot es una plataforma web multijugador de fútbol en la que los usuarios programan mediante código Python el comportamiento de sus jugadores en lugar de controlarlos directamente. Cada usuario administra un club, crea jugadores, define comportamientos y arma una alineación para participar en partidos de liga o amistosos. Los partidos pueden ser observados en tiempo real por otros usuarios.

**Usuarios objetivo**: FutBot está dirigido a usuarios interesados en videojuegos de fútbol mediante programación en Python, por lo que requiere conocimientos básicos del lenguaje.

## Gestión de cuentas
Los usuarios pueden registrarse, iniciar sesion, cerrar sesion y modificar su contraseña. 

## Gestión de clubes
Cada usuario posee un club del que es administrador, puede crear su club y gestionar los jugadores, alineaciones y comportamientos de su club.
Los usuarios pueden consultar otros clubes, incluyendo sus jugadores, estadísticas, historial de partidos y ligas. Un usuario puede participar en múltiples ligas y utilizar los mismos jugadores en diferentes ligas.

## Gestión de jugadores
El usuario puede crear jugadores pertenecientes a su club. Cada jugador posee atributos que determinan sus capacidades dentro del juego.

**Comportamientos**: Los jugadores se controlan mediante comportamientos compuestos por un nombre y código Python. Los usuarios pueden crearlos, consultarlos, modificarlos y eliminarlos mientras no participen en un partido en curso. 

**Primitivas** : El sistema proporciona primitivas, funciones utilizadas para programar el comportamiento de los jugadores.

## Ligas
Las ligas permiten que varios clubes compitan mediante partidos programados.
Los usuarios pueden crear y administrar ligas, definir sus características, establecer su modalidad de acceso e incorporar clubes participantes. Las ligas permiten organizar partidos y consultar su fixture, clasificación, participantes y estado.

## Amigos e Inbox
Los usuarios pueden buscar otros usuarios, enviar y gestionar solicitudes de amistad y consultar invitaciones a partidos amistosos mediante un inbox.

## Partidos
Los usuarios pueden participar en partidos de liga y amistosos, configurar su alineación y modificar el comportamiento de sus jugadores durante el partido.
Durante los partidos se muestran en tiempo real el desarrollo del juego, la posición de los jugadores y la pelota, el resultado y el tiempo transcurrido.

## Partidos amistosos
Un usuario puede proponer un amistoso a cualquiera de sus amigos. La invitación aparece en el inbox y puede aceptarse o rechazarse. 

## Historial de partidos
El usuario puede consultar su historial de partidos de liga y amistosos, incluyendo rival, liga cuando corresponda y resultado. También puede consultar el historial de otros clubes y los próximos partidos de las ligas en las que participa.

## Observación de partidos
Cualquier usuario logueado puede observar en tiempo real un partido en curso.

## Ranking global
El sistema cuenta con un ranking que ordena los clubes según los puntos acumulados en sus partidos. Cualquier usuario logueado puede consultarlo. 