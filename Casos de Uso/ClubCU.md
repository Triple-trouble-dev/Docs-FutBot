# **Clubes**

## Caso de uso #1: Crear club

**Actor primario:** Usuario.

**Precondición**: El usuario está creando su cuenta.

**Escenario exitoso principal:**
1. El usuario ingresa nombre y avatar de su club.
2. El sistema solicita crear al menos 6 jugadores.
3. El usuario crea al menos 6 jugadores (Ver CU: [crear jugador](#), lo repite hasta llegar a 6).
4. El sistema solicita generar un lineup predeterminado.
5. El usuario [crea su lineup](#).
6. El sistema procesa los datos ingresados y redirige a página principal.

**Escenario excepcional:**

3. a. El usuario intenta continuar con menos de 6 jugadores creados
      - El sistema informa que debe crear más para continuar.

## Caso de uso #2: Listar/Buscar clubes

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver los clubes, opcionalmente indicando un texto de búsqueda por nombre de club.
2. El sistema busca clubes cuyo nombre coincida, total o parcialmente, con el texto ingresado, o todos, si no se ingresó texto.
3. El sistema muestra los clubes que coinciden con la búsqueda (excluye el propio club del usuario).

**Escenario excepcional:**

3. a. No existen clubes (excepto el de uno mismo).
      - El sistema le comunica al usuario con un mensaje.
  


## Caso de uso #3: Modificar datos del club

**Actor primario:** Usuario.

**Precondición**: Debe existir el club, el usuario debe ser el dueño y haber iniciado sesión.

**Escenario exitoso principal:**
1. El usuario solicita modificar los datos de su club (nombre y/o logotipo).
2. El sistema muestra los valores actuales de su club (nombre y logotipo).
3. El usuario ingresa los nuevos valores de su club (nombre y/o logotipo).
4. El sistema actualiza la nueva información asociada al club.

**Escenario excepcional:**
- No a priori

## Caso de uso #4: Consultar información del club propio

**Actor primario:** Usuario.

**Precondición:** El usuario debe haber iniciado sesión. El usuario debe ser "dueño" del club. 

**Escenario exitoso principal:**

1. El usuario solicita obtener la información de su club.
2. El sistema presenta nombre, logotipo, jugadores titulares y suplentes, PACSS de los jugadores, partidos ganados, perdidos y empatados, el historial de sus partidos, sus próximos partidos y ligas en las que participa. 

**Escenario excepcional:**

- No a priori

## Caso de uso #5: Consultar información de club ajeno. 

**Actor primario:** Usuario.

**Precondición:** El usuario debe haber iniciado sesión. El usuario ya seleccionó el club a consultar (Ver CU: [Buscar/Listar clubes](#caso-de-uso-2-listarbuscar-clubes)).

**Escenario exitoso principal:**

1. El usuario solicita obtener la información del club.
2. El sistema presenta nombre, logotipo, jugadores titulares y suplentes, partidos ganados, perdidos y empatados, y el historial de sus últimos 10 partidos.

**Escenario excepcional:**

- No a priori

