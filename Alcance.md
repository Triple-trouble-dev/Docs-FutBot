# Alcance del proyecto

## Descripción general
FutBot es una plataforma web multijugador de fútbol en la que los usuarios no controlan directamente a sus jugadores mediante teclado, sino que programan sus comportamientos mediante código python.
Los usuarios tienen la posibilidad de administrar clubes, crear jugadores, definir sus comportamientos y armar una alineación para participar en partidos que suman puntos para un ranking global. Los partidos se juegan entre dos usuarios (ya sean dentro de una liga o amistosos) y pueden ser observados en tiempo real por otros usuarios.

**Usuarios objetivo**: FutBot está dirigido a usuarios interesados en jugar videojuegos de partidos de fútbol mediante la programación del comportamiento de sus jugadores en lenguaje python; se requiere, por lo tanto, un conocimiento básico en este lenguaje.

## Gestión de usuarios y clubes
Cada usuario posee y administra un único club, que debe crear al momento de registrarse en la plataforma.

Un club contiene:
- Conjunto de jugadores disponibles creados por el usuario.
- Alineación (*lineup*) para los partidos: tres jugadores titulares y tres suplentes, seleccionados desde el conjunto de jugadores disponibles.
- Comportamientos para los jugadores, programados por el usuario.
- Posicionamiento inicial de los jugadores en el campo.

## Gestión de jugadores
El usuario puede crear jugadores para utilizarlos en sus partidos y ligas. Cada jugador pertenece a un club y posee un nombre y cinco atributos denominados **PACSS**:
- **Power**: representa la fuerza con la que el jugador patea.
- **Agility**: representa cada cuánto puede volver a patear.
- **Control**: representa la distancia desde la cual puede alcanzar o tocar la pelota.
- **Speed**: representa qué tan rápido corre y acelera.
- **Strength**: representa cuánto se impone en los choques.

El nombre y los valores de las PACSS se definen por única vez al momento de crear el jugador y no pueden modificarse posteriormente. Cada atributo es un número entero entre 20 y 100, y los cinco atributos deben sumar exactamente 300.

## Comportamientos
Los jugadores se controlan mediante comportamientos, compuestos por un nombre y código Python que define su lógica de movimiento. Los comportamientos deben ser programados por el usuario antes del inicio del partido; no pueden crearse ni modificarse durante el mismo. Durante el partido, el usuario puede asignar diferentes comportamientos a sus jugadores en cualquier momento.

## Ligas
Los usuarios pueden crear ligas indicando:
- Nombre de la liga.
- Duración de los partidos de la liga.
- Cantidad mínima de equipos.
- Cantidad máxima de equipos.
- Si la liga es pública o privada (y una contraseña, en caso de ser privada).

Al crear una liga, el usuario creador ingresa automáticamente a ella. Al unirse o crear una liga, el usuario debe definir su *lineup* y posicionamiento con el que jugará.

Los demás usuarios pueden consultar las ligas disponibles y unirse a ellas, siempre que haya cupo disponible y, en caso de ser privada, dispongan de la contraseña.

Cuando una liga alcanza la cantidad mínima de equipos, el creador puede iniciarla o continuar esperando la incorporación de más equipos. Una vez iniciada, no pueden incorporarse nuevos participantes ni los existentes pueden abandonarla.

El creador de una liga puede eliminarla una vez que esta haya finalizado.

### Información visible de cada liga
Cualquier usuario logueado puede consultar de una liga:
- Su fixture.
- Su tabla de posiciones.
- Los partidos disputados.
- El detalle de la liga (nombre, duración de partidos, cantidad mínima y máxima de equipos, equipos inscriptos y estado: pendiente, en curso o finalizada).

## Amigos
Los usuarios pueden agregar a otros usuarios como amigos. Para ello, un usuario puede enviar una solicitud de amistad a otro usuario que aún no sea su amigo. El destinatario recibe la solicitud en su inbox y puede aceptarla o rechazarla. Al aceptarla, el sistema registra la relación de amistad entre ambos usuarios y notifica al solicitante. En caso de rechazo, la solicitud se descarta y se notifica al emisor.

Un usuario puede listar o buscar a sus amigos por nombre de usuario en cualquier momento.

## Inbox
Cada usuario dispone de un inbox donde puede visualizar todas las solicitudes de amistad e invitaciones a partidos amistosos, tanto las recibidas como las enviadas. Para cada ítem se muestra el emisor o destinatario (según el rol del usuario), el estado (pendiente / aceptada / rechazada) y, en el caso de solicitudes recibidas, las opciones de aceptar o rechazar.

## Partidos amistosos
El sistema permite disputar partidos amistosos entre amigos, fuera del contexto de una liga. Un usuario puede proponer un partido amistoso a cualquiera de sus amigos. El destinatario recibe la invitación en su inbox y puede aceptarla o rechazarla. Al aceptar, ambos usuarios definen su *lineup* y posicionamiento, y el partido comienza automáticamente.

## Partidos
Para disputar un partido, cada usuario debe contar con:
- Tres jugadores titulares.
- Tres jugadores suplentes.
- Al menos un comportamiento disponible.

### Distribución del tiempo de partido
La duración de los partidos es configurable por el creador de la liga (en partidos de liga) o por los participantes (en partidos amistosos), y se divide en cuatro partes de igual duración. Los eventos que marcan el inicio y fin de cada parte son, en orden:
1. Inicio del partido
2. Primer *cooling break*
3. Medio tiempo
4. Segundo *cooling break*
5. Fin del partido

### Cambios de jugadores
Los cambios de jugadores pueden solicitarse en cualquier momento del partido, pero se harán efectivos en el siguiente evento de pausa (*cooling break* o medio tiempo). El máximo de cambios por partido es de tres en total.

### Cambios de comportamiento
En cualquier momento del partido, el usuario puede asignar un comportamiento diferente a cualquiera de sus jugadores en campo, seleccionando entre los comportamientos previamente creados.

### Información visible durante los partidos
Al iniciar el partido, el usuario visualiza la cancha con sus jugadores, los del rival y la pelota. Durante el partido, el usuario puede conocer el estado actual del juego:
- Posición de sus jugadores y de los jugadores rivales.
- Posición de la pelota y de los arcos.
- Resultado parcial (goles de cada equipo).
- Tiempo transcurrido del partido.
- Nombre de los clubes.

Además, puede consultar información sobre los jugadores:
- Las *PACSS* y el nombre de sus propios jugadores.
- Las *PACSS* de los jugadores rivales.
- Los comportamientos asignados a sus propios jugadores.

### Historial de partidos
El usuario puede consultar su historial de partidos jugados (de liga y amistosos), visualizando el club rival, la liga a la que pertenece (si aplica) y el resultado. También es posible consultar el historial de partidos de otros clubes. El sistema también permite ver los próximos partidos programados dentro de las ligas en las que el usuario participa.

## Observación de partidos
Los partidos pueden ser observados en tiempo real. Un usuario puede observar:
- El partido en el que está participando.
- Partidos de otros clubes pertenecientes a una liga en la que el usuario participa.

Un usuario puede dejar de visualizar un partido en cualquier momento; el partido continuará desarrollándose con normalidad independientemente de si el usuario lo está observando.

## Ranking global
El sistema cuenta con un ranking global que ordena a los clubes según los puntos acumulados en todos sus partidos. Cualquier usuario logueado puede consultar el ranking en cualquier momento.

De cada posición del ranking se muestra:
- Posición en el ranking
- Nombre del club
- Logo del club
- Puntos acumulados en todos sus partidos

El club del usuario que consulta el ranking se resalta visualmente.


