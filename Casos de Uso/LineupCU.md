# **Lineup**

## Caso de uso #1: Ver Lineup
**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El usuario debe tener un club.

**Escenario exitoso principal:**
1.  El usuario solicita ver el lineup de su club.
2.  El sistema presenta el lineup asociado a ese club.

**Escenario excepcional:**

1. a. El usuario nunca pre-estableció un lineup.
   -   El sistema informa de dicho evento al usuario y le efectua un lineup default.
   -   El sistema le permite crear un nuevo lineup al usuario o continuar con el preestablecido por defecto.


## Caso de uso #2: Crear lineup

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar en la etapa de creación.

**Escenario exitoso principal:**
1.  El usuario solicita crear su lineup.
2.  El sistema presenta las diferentes opciones de posicionamiento de lineup's disponibles. El sistema por defecto, deja activa la primera (posicionamiento 2-1).
3.  El usuario selecciona una o deja la seleccionada por el sistema.
4.  El usuario solicita [listar jugadores](#).
5.  El usuario [define titulares](#) y [define suplentes](#).
6.  El sistema persiste los el lineup y su posicionamiento.

**Escenario excepcional:**

3. a. El usuario no seleccionó un lineup.
   -   El sistema informa de dicho evento al usuario y establece un lineup aleatoriamente con sus jugadores.


## Caso de uso #3: Modificar posicionamientos de Lineup
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado y debe tener un club.

**Escenario exitoso principal:**
1. El usuario solicita [ver su lineup](#).
2. El sistema proporciona las diferentes posiciones que el usuario puede definir.
3. El usuario define que posición quiere utilizar.
4. El sistema actualiza el alineamiento asociado a ese club.

**Escenario excepcional:**

- No a priori


## Caso de uso #4: Definir titulares

**Actor primario:** Usuario.

**Precondición**: El usuario debe tener jugadores creados.

**Escenario exitoso principal:**
1. El usuario solicita definir sus titulares.
2. El sistema le [lista los jugadores de su club](#).
3. El usuario selecciona sus tres titulares.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

3. a. El jugador seleccionado cumple otro rol (suplente).
   - El sistema informa sobre el error y le permite al usuario quitarlo de suplente.


## Caso de uso #5: Definir suplentes

**Actor primario:** Usuario.

**Precondición**: El usuario debe tener jugadores creados.

**Escenario exitoso principal:**
1. El usuario solicita definir sus suplentes.
2. El sistema le [lista los jugadores de su club](#).
3. El usuario selecciona sus tres suplentes.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

3. a. El jugador seleccionado cumple otro rol (titular).
   -  El sistema informa sobre el error y le permite al usuario quitarlo de titular.

## Caso de uso #6: Definir Lineup previo a Liga / Amistoso

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario se encuentra en el proceso de creación/unión a una liga, o de creación/aceptación de un amistoso.

**Escenario exitoso principal:**
1. El usuario solicita definir/cambiar su lineup.
2. El sistema le muestra su lineup (jugadores y suplentes) y su posicionamiento configurado en su club.
3. El usuario realiza cambios sobre su lineup ([definir titulares](#caso-de-uso-4-definir-titulares) y [definir suplentes](#caso-de-uso-5-definir-suplentes)) y su posicionamiento ([modificar posicionamiento de lineup](#caso-de-uso-3-modificar-posicionamientos-de-lineup)) o deja su configuración de club por defecto.
4. El sistema registra ese lineup y posicionamiento para la liga / amistoso.

**Escenario excepcional:**

- No a priori
