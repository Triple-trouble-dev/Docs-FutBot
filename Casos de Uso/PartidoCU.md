# **Partidos**

## Caso de uso #1: Visualizar como espectador un partido ajeno

**Actor primario:** Usuario (espectador).

**Precondición**: El usuario debe estar logueado. 

**Escenario exitoso principal:**
1. El usuario selecciona un partido que quiere visualizar.
2. El sistema muestra el estado del partido (en tiempo real): cancha, posición de los jugadores de ambos equipos, posición de la pelota, atributos (PACSS) de los jugadores de ambos equipos, resultado parcial (goles de cada equipo), tiempo transcurrido del partido y nombre de los clubes que están disputando el partido.

**Escenarios excepcionales:**
- No a priori.



## Caso de uso #2: Observar partido propio

**Actor primario:** Usuario (jugador).

**Precondición**: El usuario debe estar logueado. Debe existir un partido en curso en el que el usuario participe.

**Escenario exitoso principal:**
1. El usuario solicita observar su partido en curso.
2. El sistema muestra el estado del partido (en tiempo real): cancha, posición de los jugadores de ambos equipos, posición de la pelota, atributos (PACSS) de los jugadores de ambos equipos, resultado parcial (goles de cada equipo), tiempo transcurrido del partido y nombre de los clubes que están disputando el partido.

**Escenarios excepcionales:**
- No a priori.

## Caso de uso #3: Cambiar jugador en partido
**Actor primario:** Usuario (jugador).

**Precondición**: El usuario debe estar logueado. Debe existir un partido en curso en el que el usuario participe.

**Escenario exitoso principal:**
1. El usuario solicita cambiar un jugador titular por un jugador suplente.
2. El sistema registra el cambio como pendiente.
3. Al llegar la siguiente pausa del partido, el sistema efectiviza el cambio.

**Escenarios excepcionales:**
1. a. El usuario ya alcanzó el máximo de tres cambios en el partido.
     - El sistema informa que no puede realizar más cambios.
    
    b.  Ya no existen pausas restantes para realizar cambios.
     - El sistema informa que no puede realizar más cambios.


## Caso de uso #4: Cambiar comportamiento en partido

**Actor primario:** Usuario (jugador).

**Precondición**: El usuario debe estar logueado. Debe existir un partido en curso en el que el usuario participe. El usuario debe tener al menos un comportamiento creado previamente.

**Escenario exitoso principal:**
1. El usuario selecciona uno de sus jugadores en el partido.
2. El usuario selecciona uno de sus comportamientos ya creados para asignárselo.
3. El sistema asigna el comportamiento seleccionado al jugador.

**Escenarios excepcionales:**
- No a priori.


## Caso de uso #5: Salir/Ocultar visualización de partido

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar visualizando un partido (propio o ajeno).

**Escenario exitoso principal:**
1. El usuario solicita dejar de visualizar el partido.
2. El sistema deja de mostrar el estado del partido al usuario. El partido continúa desarrollándose normalmente, independientemente de que el usuario lo esté viendo o no.

**Escenarios excepcionales:**
- No a priori.



## Caso de uso #6: Ver próximos partidos.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar inscripto en al menos una liga y debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver sus partidos pendientes.
2. El sistema muestra los partidos a jugar junto con su información (club rival, liga a la que pertenece el partido).

**Escenarios excepcionales:**

2. a. No hay partidos programados.
    - El sistema informa esto al usuario a través de un mensaje.

## Caso de uso #7: Ver historial de partidos propio.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver su historial de partidos.
2. El sistema muestra los partidos jugados junto con su información (club rival, liga a la que pertenece el partido/amistoso y resultados).

**Escenarios excepcionales:**

2. a. No hay partidos jugados.
    - El sistema informa esto al usuario a través de un mensaje.


## Caso de uso #8: Ver historial de partidos ajeno.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario ya seleccionó el club a consultar (Ver CU: [Buscar/Listar clubes](#)).

**Escenario exitoso principal:**
1. El usuario solicita ver el historial del club seleccionado.
2. El sistema muestra los partidos jugados junto con su información (club rival, liga a la que pertenece el partido y resultados).

**Escenarios excepcionales:**

2. a. No hay partidos jugados.
    - El sistema informa esto al usuario a través de un mensaje.

## Caso de uso #9: Ver historial de partidos amistosos.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver su historial de partidos amistosos.
2. El sistema muestra los partidos jugados junto con su información (club rival y resultados).

**Escenarios excepcionales:**

2. a. No hay partidos jugados.
    - El sistema informa esto al usuario a través de un mensaje.