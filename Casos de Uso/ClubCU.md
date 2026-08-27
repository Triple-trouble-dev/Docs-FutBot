# Casos de Uso - FutBot

# **Clubes**

## Caso de uso #1: Crear club

**Actor primario:** Usuario

**Precondición**: El usuario está creando su cuenta.

**Escenario exitoso principal:**
1. El usuario ingresa nombre y avatar de su club.
2. El sistema solicita crear al menos 6 jugadores.
3. El usuario [crea los jugadores](#).
4. El sistema solicita generar un lineup predeterminado.
5. El usuario [crea su lineup](#).
6. El sistema procesa los datos ingresados y redirige a página principal.

**Escenario excepcional:**
* No hay (a prori)

## Caso de uso #2: Listar/Buscar clubes

**Actor primario:** Usuario

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver los clubes, opcionalmete a través de un texto de búsqueda. 
2. El sistema muestra los clubes que coinciden con la búsqueda.

**Escenario excepcional:**

2. a. No existe clubes (excepto el de uno mismo)
   * El sistema le comunica al usuario.
  
   b. No existen coincidencias con el texto ingresado o no se ha ingresado texto.
   * El sistema despliega una lista completa de todos los clubes existentes.


## Caso de uso #3: Modificar datos del club

**Actor primario:** Usuario

**Precondición**: Debe existir el club, ser el dueño y haber iniciado sesión.

**Escenario exitoso principal:**
1. El usuario selecciona los datos a modificar (nombre o logotipo) y efectúa dicho cambio.
2. El sistema actualiza la nueva información asociada al club.

**Escenario excepcional:**

## Caso de uso #4: Consultar información del club 

**Actor primario:** Usuario

**Precondición:** El usuario debe haber iniciado sesión.

**Escenario exitoso principal:**

1. El usuario selecciona el club sobre el cuál quiere obtener mas información (puede ser el suyo o el de un rival/amigo).
2. El sistema presenta nombre, logotipo, jugadores titulares y suplentes, PACSS de los jugadores y estadísticas sobre partidos jugados. 

**Escenario excepcional:**

## Caso de uso #5: Definir titulares

**Actor primario:** Usuario

**Precondición**: Tener jugadores creados

**Escenario exitoso principal:**
1. El usuario despliega la [lista de sus jugadores](#).
2. El sistema le presenta los jugadores disponibles.
3. El usuario selecciona sus tres titulares.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

3. a. El jugador seleccionado cumple otro rol (suplente).
   * El sistema informa sobre el error y le permite al usuario quitarlo de suplente.
  
## Caso de uso #6: Definir suplentes

**Actor primario:** Usuario

**Precondición**: Tener jugadores creados

**Escenario exitoso principal:**
1. El usuario despliega la [lista de sus jugadores](#).
2. El sistema le presenta los jugadores disponibles.
3. El usuario selecciona sus tres suplentes.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

3. a. El jugador seleccionado cumple otro rol (titular).
   * El sistema informa sobre el error y le permite al usuario quitarlo de titular.