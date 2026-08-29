# Alcance del proyecto

## Descripción general
FutBot es una plataforma web multijugador de fútbol en la que los usuarios no controlan directamente a sus jugadores mediante teclado, sino que programan sus comportamientos mediante código python.
Los usuarios tienen la posibilidad de administrar clubes, crear jugadores, definir sus comportamientos y armar una alineación para participar en partidos que suman puntos para un ranking global. Los partidos se juegan entre dos usuarios (ya sean dentro de una liga o amistosos) y pueden ser observados en tiempo real por otros usuarios.

## Usuarios objetivo
FutBot está dirigido a usuarios interesados en jugar videojuegos de partidos de fútbol mediante la programación del comportamiento de sus jugadores en lenguaje python, se requiere por lo tanto un conocimiento básico en este lenguaje.

## Gestión de usuarios y clubes
Cada usuario posee y administra un único club que debe crear al momento de crear el usuario
Un club contiene: 
- Conjunto de jugadores disponibles creados por el usuario
- Lineamiento para los partidos (tres jugadores titulares y tres suplentes seleccionados desde el conjunto de jugadores disponibles para poder jugar los partidos)
- Comportamientos para los jugadores programados por el usuario

## Gestión de jugadores
El usuario puede crear jugadores para utilizarlos en sus partidos y ligas. Cada jugador pertenece a club y posee un nombre y cinco atributos denominados **PACSS**:
- **Power**: representa la fuerza con la que el jugador patea.
- **Agility**: representa cada cuánto puede volver a patear.
- **Control**: representa la distancia desde la cual puede alcanzar o tocar la pelota.
- **Speed**: representa qué tan rápido corre y acelera.
- **Strength**: representa cuánto se impone en los choques.
El nombre y el valor de las PACSS se define por única vez al momento de crear el usuario y no puede modificarse después
Cada atributo es un número entero que debe tener un valor entre 20 y 100. pero los cinco atributos deben sumar exactamente 300.

## Comportamientos
Los jugadores se controlan mediante comportamientos (compuestos por un nombre y codigo que lo define) que programa el usuario antes de empezar el partido.
Durante el partido el usuario puede ir asignando comportamientos a sus jugadores con el objetivo de que se muevan como desee
Durante un partido no pueden crearse ni modificarse comportamientos.

## Partido, jugadores y an
Para disputar un partido, cada usuario cuenta con:
- Tres jugadores titulares;
- Tres jugadores suplentes.
Antes de comenzar el partido, el usuario debe definir  un comportamiento inicial <?>
Durante el partido, el usuario puede cambiar jugadores titulares por suplentes.
Los cambios pueden solicitarse unicamente en los tiempos <especificar> se hacen efectivos durante las pausas del partido existe un máximo de tres cambios por equipo y partido. <terminar>

## Reglas del juego
Los partidos se juegan bajo las siguientes reglas:
- No hay manos;
- No hay offside;
- No hay árbitro;
- No hay tarjetas;
- No hay faltas;
- La pelota rebota en los bordes de la cancha;
- Al producirse un gol, la pelota se reinicia en el centro de la cancha;
- Se registran los goles a favor y en contra de cada equipo.
<empate?>

## Duración del partido
<Definir duración de los partidos y cómo se configura.>
La duración de los partidos de una liga es definida al crear la liga.
El partido se divide en cuatro partes y contiene las siguientes pausas:
- primer cooling break;
- medio tiempo;
- segundo cooling break.
Durante estas pausas pueden hacerse efectivos los cambios solicitados.
<Definir la duración de cada pausa.>
<Definir cómo se determina la duración de los partidos amistosos.>
Información visible durante los partidos
Durante un partido, el usuario puede conocer información sobre el estado actual del juego, incluyendo:
la posición de sus jugadores;
la posición de los jugadores rivales;
la posición de la pelota;
la posición de los arcos;
los atributos de sus jugadores;
los atributos de los jugadores rivales;
los comportamientos de sus propios jugadores.
Los usuarios no pueden conocer los comportamientos utilizados por el rival.
<Información del espectador.>

## Ligas
Los usuarios pueden crear ligas indicando:
- Nombre;
- Duración de los partidos;
- Cantidad mínima de equipos;
- Cantidad máxima de equipos;
- Si la liga es pública o privada;
- Una contraseña, en caso de ser privada.
Al crear una liga, el usuario creador ingresa automáticamente a ella.
Inicialmente, la liga contiene un único equipo.
Los demás usuarios pueden consultar las ligas disponibles y unirse a ellas, siempre que cumplan las condiciones necesarias.
Cuando una liga alcanza la cantidad mínima de equipos, el creador puede:
iniciar la liga;
continuar esperando la incorporación de más equipos.
Una vez iniciada una liga, no pueden incorporarse nuevos participantes.
Cada liga debe mostrar:
su fixture;
su tabla de posiciones;
los partidos disputados <y/o futuros>;
<resultados y estadísticas, si corresponde>.
Los usuarios pueden observar partidos pertenecientes a una liga en la que participan, incluso cuando no son uno de los dos usuarios que están jugando.
<Definir cómo se genera el fixture.>
<Definir sistema de puntuación.>
<Definir qué ocurre cuando se alcanza la cantidad máxima de equipos.>
<Definir si un usuario puede abandonar una liga antes o después de que comience.>
<Definir qué ocurre si un usuario abandona una liga en curso.>

## Partidos amistosos
El sistema permite disputar partidos amistosos que no pertenecen a ninguna liga.
<Definir cómo se selecciona al rival.>
<Definir si existe matchmaking automático.>
<Definir si los amistosos afectan estadísticas o ranking.>
<Definir duración y reglas específicas de los amistosos, si difieren de los partidos de liga.>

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


## Notas
- Los comportamientos son generales, cada jugador eligue uno y puede tener maximo uno a la vez, los comportamientos NO estan asociados a los jugadores
- Se puede crear y eliminar comportamientos
- El ranking no se compute cada vez que es pesado
- Se puede eleguir alineaciones (se puede incorporar en el comportamiento)
- Donde estan los jugadores al empezar el partido, no pueden ser random

