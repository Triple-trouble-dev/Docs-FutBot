# Casos de Uso - FutBot
***

# **Jugador**

## Caso de uso #1: Crear Jugador

**Actor primario:** Usuario

**Precondición:**
El usuario debe estar logueado

**Escenario exitoso principal:**

1. El usuario ingresa nombre, PACSS y número de jugador.
2. El sistema verifica los datos y genera el jugador asociado a ese usuario.

**Escenario excepcional:**

2. a) Ya ∃ un jugador de ese usuario que tiene el mismo número o nombre.
El sistema comunica esto al usuario, para que elija otro.



## Caso de uso #2: Eliminar Jugador

**Actor primario:** Usuario

**Precondición:**
El usuario debe estar logueado.

**Escenario exitoso principal:**

1. El usuario elige que jugador quiere eliminar.
2. El sistema pide una confirmación de la eliminación, comunicando que la operación es irreversible.
3. El usuario confirma que quiere eliminarlo.
4. El sistema verifica la existencia y  borra los datos de ese jugador.


**Escenario excepcional:**

3. a) El usuario se retracta y no confirma la eliminación.
    - El sistema no elimina al jugador.
4. a) No existe el jugador.
    - El sistema comunica al usuario, indicando con un mensaje que no existe el jugador a eliminar. 


## Caso de uso #3: Asignar comportamiento a Jugador

**Actor primario:** Usuario

**Precondición:**
El usuario debe estar logueado y debe tener comportamientos creados.

**Escenario exitoso principal:**

1. El usuario elige el jugador al que quiere asignarle un comportamiento.
2. El sistema le muestra los comportamientos creados por el usuario.
3. El usuario elige uno o más de estos comportamientos
4. El sistema almacena la asignación del comportamiento a ese jugador.


**Escenario excepcional:**

4. a) El jugador ya tenía asignado uno o varios de los comportamientos.
El sistema informa esto al usuario, y carga solo los nuevos comportamientos.


## Caso de uso #4: Ver PACSS (atributos) del Jugador

**Actor primario:** Usuario

**Precondición**: El usuario debe estar logueado y debe tener jugadores creados.

**Escenario exitoso principal:**
1. El usuario selecciona el jugador del que viere ver los PACSS.
2. El sistema muestra los valores de cada atributo PACSS.

**Escenario excepcional:**
- No a priori

## Caso de uso #5: Ver jugadores de club propio.

**Actor primario:** Usuario

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver los jugadores de su club.
2. El sistema muestra los jugadores del usuario con su nombre y atributos PACSS (Power, Agility, Control, Speed, Strength).

**Escenario excepcional:**

2. a) El usuario no tiene jugadores creados.
    - El sistema muestra un mensaje indicando que el club del usuario no tiene jugadores.    

## Caso de uso #6: Buscar jugador de club propio.

**Actor primario:** Usuario

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario ingresa un texto de búsqueda (parcial o completo) correspondiente al nombre de un jugador.
2. El sistema busca entre los jugadores del club del usuario aquellos cuyo nombre coincida, total o parcialmente, con el texto ingresado.
3. El sistema muestra la lista de jugadores que coinciden con la búsqueda, con su nombre y atributos PACSS.

**Escenario excepcional:**

1a) El usuario no ingresa ningún texto.
  - El sistema muestra la lista completa de jugadores del club.
2a) Ningún jugador coincide con el texto ingresado.
  - El sistema muestra un mensaje indicando que no se encontraron jugadores coincidentes con su búsqueda.
