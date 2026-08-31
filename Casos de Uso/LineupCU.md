# **Lineup**

## Caso de uso #1: Ver Lineup
**Actor primario:** Usuario

**Precondición:** El usuario debe tener un club

**Escenario exitoso principal:**
1.  El usuario solicita ver el lineup de su club.
2.  El sistema presenta el lineup asociado a ese club.

**Escenario excepcional:**

1. a. El usuario nunca pre-estableció un lineup.
   -   El sistema informa de dicho evento al usuario y le efectua un lineup default.
   -   El sistema le prmite crear un nuevo lineup al usuario o continuar con el preestablecido por defecto.

---

## Caso de uso #2: Crear lineup

**Actor primario:** Usuario

**Precondición:** El usuario debe estar en la etapa de creación.

**Escenario exitoso principal:**
1.  El usuario solicita ver los tipos de alineaciones disponibles.
2.  El sistema presenta las diferentes opciones disponibles.
3.  El usuario solicita [listar jugadores](#).
4.  El usuario [define titulares](#) y [define suplentes](#).
5.  El usuario selecciona la alineación de su preferencia o puede decidir omitir este paso.
6.  El sistema persiste los datos.

**Escenario excepcional:**

3. a. El usuario no seleccionó un lineup.
   -   El sistema informa de dicho evento al usuario y establece un lineup aleatoriamente.

---

## Caso de uso #3: Modificar posicionamientos de Lineup
**Actor primario:** Usuario

**Escenario exitoso principal:**
1. El usuario solicita [ver su lineup](#).
2. El sistema proporciona las diferentes posciones que el usuario puede definir.
3. El usuario define las posiciones.
4. El sistema actualiza el alineamiento asociado a ese club.

**Escenario excepcional:**

2. a. Los datos son incorrectos.
   - El sistema informa al usuario y permite un reintento (hasta 3, luego lanza timer).

---

## Caso de uso #4: Definir titulares

**Actor primario:** Usuario

**Precondición**: Tener jugadores creados

**Escenario exitoso principal:**
1. El usuario despliega la [lista de sus jugadores](#).
2. El sistema le presenta los jugadores disponibles.
3. El usuario selecciona sus tres titulares.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

1. a. El jugador seleccionado cumple otro rol (suplente).
   * El sistema informa sobre el error y le permite al usuario quitarlo de suplente.

---

## Caso de uso #5: Definir suplentes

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

## Caso de uso #6: Definir Lineup previo a Liga / Amistoso

**Actor primario:** Usuario

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita definir/cambiar su lineup.
2. El sistema le muestra su lineup (jugadores y suplentes) y su posicionamiento configurado en su club.
3. El usuario realiza cambios sobre su lineup y su posicionamiento o deja su configuración de club.
4. El sistema registra ese lineup y posicionamiento para la liga / amistoso.

**Escenario excepcional:**

- No a priori
