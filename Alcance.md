# Alcance del proyecto

## Descripción general
FutBot es una plataforma web multijugador de fútbol en la que los usuarios no controlan directamente a sus jugadores mediante teclado, sino que programan sus comportamientos mediante código python.
Los usuarios tienen la posibilidad de administrar clubes, crear jugadores, definir sus comportamientos y armar una alineación para participar en partidos que suman puntos para un ranking global. Los partidos se juegan entre dos usuarios (ya sean dentro de una liga o amistosos) y pueden ser observados en tiempo real por otros usuarios.

**Usuarios objetivo**: FutBot está dirigido a usuarios interesados en jugar videojuegos de partidos de fútbol mediante la programación del comportamiento de sus jugadores en lenguaje python; se requiere, por lo tanto, un conocimiento básico en este lenguaje.

## Gestión de usuarios y clubes
Cada usuario posee y administra un único club que debe crear al momento de crear el usuario  

Un club contiene: 
- Conjunto de jugadores disponibles creados por el usuario
- Lineamiento para los partidos (tres jugadores titulares y tres suplentes seleccionados desde el conjunto de jugadores disponibles para poder jugar los partidos)
- Comportamientos para los jugadores programados por el usuario
- Alineacion inicial de los jugadores

## Gestión de jugadores
El usuario puede crear jugadores para utilizarlos en sus partidos y ligas. Cada jugador pertenece a club y posee un nombre y cinco atributos denominados **PACSS**:
- **Power**: representa la fuerza con la que el jugador patea.
- **Agility**: representa cada cuánto puede volver a patear.
- **Control**: representa la distancia desde la cual puede alcanzar o tocar la pelota.
- **Speed**: representa qué tan rápido corre y acelera.
- **Strength**: representa cuánto se impone en los choques.  

El nombre y el valor de las PACSS se define por única vez al momento de crear el usuario y no puede modificarse después
Cada atributo es un número entero que debe tener un valor entre 20 y 100. pero los cinco atributos deben sumar exactamente 300.

### Comportamientos
Los jugadores se controlan mediante comportamientos (compuestos por un nombre y codigo en python que lo define) que programa el usuario antes de empezar el partido (no pueden crearse ni modificarse durante el partido).  
Durante el partido el usuario puede ir asignando diferentes comportamientos a sus jugadores con el objetivo de que se muevan como desee.

## Ligas
Los usuarios pueden crear ligas indicando:
- Nombre de la liga
- Duración de los partidos de la liga
- Cantidad mínima de equipos de la liga
- Cantidad máxima de equipos de la liga
- Si la liga es pública o privada (y una contraseña, en caso de ser privada)

Al crear una liga, el usuario creador ingresa automáticamente a ella.
Los demás usuarios pueden consultar las ligas disponibles y unirse a ellas, siempre que cumplan las condiciones necesarias.
Cuando una liga alcanza la cantidad mínima de equipos, el creador puede iniciar la liga o continuar esperando la incorporación de más equipos.
Una vez iniciada una liga, no pueden incorporarse nuevos participantes.
Una vez que un usuario se une a una liga no puede abandonar la liga.

### Observacion visible de cada liga
- su fixture;
- su tabla de posiciones;
- los partidos disputados;

## Partidos amistosos
El sistema permite disputar partidos amistosos que no pertenecen a ninguna liga.

## Partidos
Para disputar un partido, cada usuario cuenta con:
- Tres jugadores titulares
- Tres jugadores suplentes
- Al menos un comportamiento disponible 

### Distribucion de tiempo de partido
La duracion de los partidos es configurable por el creador de la liga (en caso de partidos de liga) o por los jugadores (en caso de partidos amistosos) y se divide en cuatro partes con duraciones iguales.
Los eventos que indican el inicio y el fin de cada parte son los siguientes en este mismo orden: 
- Inicio del partido
- Primer cooling break
- Medio tiempo
- Segundo cooling break
- Fin del partido

### Cambios
Los cambios de jugadores pueden solicitarse en cualquier momento pero se haran efectivos en el siguiente evento de cambio (cooling break o medio tiempo), y hay un maximo de un cambio por evento de cambio.

### Información visible durante los partidos
Al iniciar el partido el usuario visualiza la cancha con sus jugadores, los del rival y la pelota.
Durante un partido, el usuario puede conocer información sobre el estado actual del juego, incluyendo:
- la posición de sus jugadores;
- la posición de los jugadores rivales;
- la posición de la pelota;
- la posición de los arcos;  

Ademas puede conocer informacion sobre sus jugadores y los rivales:
- Las *PACSS* y el nombre de sus jugadores;
- Las *PACSS* de los jugadores rivales;
- Los comportamientos de sus propios jugadores.

## Observación de partidos
Los partidos pueden ser observados mientras ocurren.
Un usuario puede observar:
- El partido en el que está participando;
- Partidos de otras personas pertenecientes a una liga en la que participa.
<Definir si también puede observar partidos de otras ligas.>

## Ranking global
El sistema cuenta con un ranking global que ordena a los usuarios según <los puntos acumulados / los resultados obtenidos / otro criterio definido> a través de las ligas en las que participan.
<Definir exactamente cómo se calcula el ranking.>
<Definir cuándo se actualiza.>
<Definir qué información muestra cada posición del ranking.>


