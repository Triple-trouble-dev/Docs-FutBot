# Alcance del proyecto

## Descripción general
**FutBot** es una plataforma web multijugador de fútbol en la que los usuarios no controlan directamente a sus jugadores mediante teclado, sino que programan sus comportamientos mediante código python.
Cada usuario administra un club, crea jugadores, define sus comportamientos y arma una alineación para participar en partidos. Los partidos se disputan entre dos usuarios, ya sea dentro de una liga o como partidos amistosos, y pueden ser observados en tiempo real por otros usuarios.

**Usuarios objetivo**: FutBot está dirigido a usuarios interesados en jugar videojuegos de partidos de fútbol mediante la programación del comportamiento de sus jugadores en lenguaje python; se requiere, por lo tanto, un conocimiento básico en este lenguaje.

## Gestión de cuentas

Los usuarios pueden registrarse en la plataforma utilizando un email, una contraseña y un nombre de usuario. El sistema valida los datos ingresados y verifica que el email no se encuentre asociado a otra cuenta.  
Los usuarios registrados pueden iniciar y cerrar sesión, y modificar su contraseña. 

## Gestión de usuarios y clubes
Cada usuario posee y administra un único club, que debe crear al momento de registrarse en la plataforma.

Un club contiene:
- Nombre.
- Logo o avatar.
- Dos colores identificatorios.
- Conjunto de jugadores disponibles creados por el usuario.
- Alineación (lineup) para los partidos: tres jugadores titulares y tres suplentes, seleccionados desde el conjunto de jugadores disponibles.
- Comportamientos para los jugadores, programados por el usuario.
- Posicionamiento inicial de los jugadores en el campo.
El nombre, logo, avatar y colores del club son modificables por el usuario.  
Ademas los usuarios pueden consultar información de otros clubes, incluyendo su nombre, logo o avatar, jugadores, estadísticas de partidos, historial de partidos y ligas en las que participa o participó.

Un usuario puede participar en multiples ligas y puede utilizar los mismos jugadores en diferentes ligas (es decir la participacion en ligas no bloquea ni reserva jugadores)

## Gestión de jugadores
El usuario puede crear jugadores para utilizarlos en sus partidos y ligas. Cada jugador pertenece a un club y posee un nombre, un número (identifica al jugador dentro de su club y no puede repetirse entre jugadores) y cinco atributos denominados **PACSS**:
- **Power**: representa la fuerza con la que el jugador patea.
- **Agility**: representa cada cuánto puede volver a patear.
- **Control**: representa la distancia desde la cual puede alcanzar o tocar la pelota.
- **Speed**: representa qué tan rápido corre y acelera.
- **Strength**: representa cuánto se impone en los choques.

El nombre y los valores de las PACSS se definen por única vez al momento de crear el jugador y no pueden modificarse posteriormente. Cada atributo es un número entero entre 20 y 100, y los cinco atributos deben sumar exactamente 300.

## Comportamientos
Los jugadores se controlan mediante comportamientos compuestos por un nombre y código Python que define su lógica de comportamiento. Los comportamientos deben ser programados por el usuario antes del inicio del partido.  
Los usuarios pueden crear, consultar, modificar y eliminar sus comportamientos mientras no se encuentre participando en un partido en curso. Cada comportamiento posee un nombre único dentro del club y código Python. El código debe ser sintácticamente válido.

Durante el partido
- El usuario puede asignar diferentes comportamientos a sus jugadores en cualquier momento.
- El comportamiento asignado se aplicará a partir del siguiente tick del partido (unidad de tiempo que se usa en el juego)

### Primitivas
El sistema proporciona un conjunto de funciones denominadas primitivas que los usuarios deben utilizar para programar el comportamiento de sus jugadores. 

## Ligas
Las ligas permiten que varios clubes compitan entre si mediante partidos programados. 

### Creacion de una liga
Los usuarios pueden crear ligas indicando:
- Nombre de la liga.
- Duración de los partidos de la liga.
- Cantidad mínima y maxima de equipos.
- Si la liga es pública o privada (y una contraseña, en caso de ser privada).
Si el usuario no especifica alguno de estos valores, el sistema utilizará el valor predeterminado correspondiente.

Al crear una liga, el usuario creador ingresa automáticamente a ella. 

### Incorporacion a una liga
Los usuarios pueden consultar ligas disponibles y unirse a aquellas que:
- No hayan alcanzado la cantidad maxima de equipos
- Se encuentren abiertas para recibir participantes
- Sean publicas o el usuario posea la clave  
Para participar en una liga, el usuario debe contar con al menos seis jugadores: tres titulares y tres suplentes. Además, debe tener definido el lineup y el posicionamiento inicial de los titulares. Los tres titulares deben tener definido un comportamiento inicial.

### Inicio y finalizacion de una liga
Una liga comienza en estado **pendiente**. Cuando alcanza la cantidad minima de equipos, su creador puede iniciarla o continuar esperando la incorporacion de nuevos equipos.
Una vez iniciada la liga no pueden incorporarse nuevos participantes y los participantes que ya pertenecen no pueden abandonarla.
Cuando todos los partidos de la liga hayan finalizado esta pasa al estado **finalizada** y el creador puede eliminarla.

### Información visible de cada liga
Cualquier usuario logueado puede consultar de una liga:
- Su fixture.
- Su tabla de posiciones.
- Los partidos disputados.
- El detalle de la liga (nombre, duración de partidos, cantidad mínima y máxima de equipos, equipos inscriptos y estado: pendiente, en curso o finalizada).

## Amigos
Los usuarios pueden buscar a otros usuarios por su nombre de usuario, con la posibilidad de agregarlos como amigos. Para ello, un usuario puede enviar una solicitud de amistad a otro usuario que aún no sea su amigo. El destinatario recibe la solicitud en su inbox y puede aceptarla o rechazarla. Al aceptarla, el sistema registra la relación de amistad entre ambos usuarios y notifica al solicitante. En caso de rechazo, la solicitud se descarta y se notifica al emisor.

Un usuario puede listar o buscar a sus amigos por nombre de usuario en cualquier momento. Y puede cancelar amistades

## Inbox
Cada usuario dispone de un inbox donde puede visualizar todas las solicitudes de amistad e invitaciones a partidos amistosos, tanto las recibidas como las enviadas. Para cada ítem se muestra el emisor o destinatario (según el rol del usuario), el estado (pendiente / aceptada / rechazada) y, en el caso de solicitudes recibidas, las opciones de aceptar o rechazar.

## Partidos
Para disputar un partido, cada usuario debe contar con:
- Tres jugadores titulares.
- Tres jugadores suplentes.
- Un comportamiento inicial definido para cada jugador titular.

### Distribución del tiempo de partido
La duración de los partidos es configurable por el creador de la liga (en partidos de liga) o por los participantes (en partidos amistosos), y se divide en cuatro partes de igual duración. Los eventos que marcan el inicio y fin de cada parte son, en orden:
1. Inicio del partido
2. Primer *cooling break*
3. Medio tiempo
4. Segundo *cooling break*
5. Fin del partido

### Cambios de jugadores
Los cambios de jugadores pueden solicitarse en cualquier momento del partido, pero se harán efectivos en el siguiente evento de pausa (*cooling break* o medio tiempo). El máximo de cambios es uno por evento de pausa.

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

## Partidos amistosos
El sistema permite disputar partidos amistosos, fuera del contexto de una liga. Un usuario puede proponer un partido amistoso a cualquiera de sus amigos. El destinatario recibe la invitación en su inbox y puede aceptarla o rechazarla. Al aceptar, ambos usuarios definen su *lineup* y posicionamiento, y el partido comienza automáticamente.

### Historial de partidos
El usuario puede consultar su historial de partidos jugados (de liga y amistosos), visualizando el club rival, la liga a la que pertenece (si aplica) y el resultado. También es posible consultar el historial de partidos de otros clubes. El sistema también permite ver los próximos partidos programados dentro de las ligas en las que el usuario participa.

## Observación de partidos
Cualquier partido en curso puede ser observados en tiempo real por cualquier usuario logueado.

## Ranking global
El sistema cuenta con un ranking global que ordena a los clubes según los puntos acumulados en todos sus partidos. Cualquier usuario logueado puede consultar el ranking en cualquier momento.

De cada posición del ranking se muestra:
- Posición en el ranking
- Nombre del club
- Logo del club
- Puntos acumulados en todos sus partidos

El club del usuario que consulta el ranking se resalta visualmente.


