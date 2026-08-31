# **Jugador**

## Caso de uso #1: Crear Jugador

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El usuario debe tener un club creado.

**Escenario exitoso principal:**

1. El usuario ingresa nombre, PACSS y número de jugador.
2. El sistema verifica que no exista ya un jugador con el mismo número.
3. El sistema verifica que cada atributo PACSS este entre 20 y 100, que entre los 5 sumen 300.
4. El genera el jugador asociado a ese club.

**Escenario excepcional:**

2. a. Ya existe un jugador de ese usuario que tiene el mismo número o nombre.
      - El sistema comunica esto al usuario, para que elija otro.
3. a. Alguno de los atributos PACSS está fuera del rango 20 - 100.
      - El sistema informa al usuario cuál/es atributo/s están fuera de rango. 
   
   b. La suma de los 5 atributos no es exactamente 300.
      - El sistema informa al usuario la suma actual y cuánto le falta o le sobra 
     para llegar a 300.



## Caso de uso #2: Eliminar Jugador

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El jugador no debe formar parte del lineup del club. El jugador no debe formar parte de un partido ni del lineup de una liga.

**Escenario exitoso principal:**

1. El usuario elige que jugador quiere eliminar.
2. El sistema pide una confirmación de la eliminación, comunicando que la operación es irreversible.
3. El usuario confirma que quiere eliminarlo.
4. El sistema verifica la existencia y  borra los datos de ese jugador.


**Escenario excepcional:**

3. a. El usuario se retracta y no confirma la eliminación.
    - El sistema no elimina al jugador.
4. a. No existe el jugador.
    - El sistema comunica al usuario, indicando con un mensaje que no existe el jugador a eliminar. 


## Caso de uso #3: Asignar comportamiento a Jugador

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado y debe tener comportamientos creados.

**Escenario exitoso principal:**

1. El usuario elige el jugador al que quiere asignarle un comportamiento.
2. El sistema le muestra los comportamientos creados por el usuario.
3. El usuario elige uno para asignarle al jugador.
4. El sistema almacena la asignación del comportamiento a ese jugador.


**Escenario excepcional:**

- No a priori


## Caso de uso #4: Ver detalle del Jugador

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado y debe tener jugadores creados. El jugador debe pertenecer al club del usuario.

**Escenario exitoso principal:**
1. El usuario selecciona el jugador del que viere información.
2. El sistema muestra el nombre, número, atributos PACSS y comportamiento asignado del jugador.

**Escenario excepcional:**
- No a priori

## Caso de uso #5: Buscar/Listar jugadores de club propio.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**

1. El usuario solicita ver los jugadores de su club, opcionalmente indicando un texto de búsqueda por nombre de jugador.
2. El sistema busca los jugadores del club que coincidan con el texto ingresado o todos, si no se ingresó texto.
3. El sistema muestra la lista de jugadores resultante, con su nombre y número.

**Escenario excepcional:**

2. a. Ningún jugador coincide con el texto ingresado.
      - El sistema muestra un mensaje indicando que no se encontraron jugadores que coincidan con su búsqueda.

