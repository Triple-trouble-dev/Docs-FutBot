# **Ligas**

## Caso de uso #1: Crear liga
**Actor primario:** Usuario

**Precondición:** El usuario debe tener un club.

**Escenario exitoso principal:**
1.  El usuario solicita crear su liga.
2.  El sistema redirige a la página adecueda.
3.  El sistema solicita al usuario completar el nombre de la liga, la máxima cantidad de equipos, la minínima cantidad de equipos y la duración maxima del partido.
4.  El usuario ingresa la información requerida. 
5.  El sistema consula sobre la privacidad de la liga.
6.  El usuario selecciona el nivel de privacidad.
    1.  En caso de ser privada, el sistema solicita una password.
    2.  El usuario ingresa una password.
7. El usuario [Define su lineup y posicionamiento para jugar liga](#)
8.  El sistema persiste toda la información de la liga y agrega al club del usuario a la liga.

**Escenario excepcional:**

4. No se ingresó toda la información requerida.
   * El sistema define los campos faltantes con valores estándar.
---

## Caso de uso #2: Buscar/Listar ligas
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver las ligas disponibles, opcionalmente indicando un texto de búsqueda.
2. El sistema busca las ligas del que coincidan con el texto ingresado.
   1. Si el usuario no ingresó texto, el sistema busca todas las ligas disponibles.
3. El sistema muestra la lista de ligas resultante.

**Escenario excepcional:**

2. a. No existe ninguna liga.
   -   el sistema informa de dicho evento al usuario.

---

## Caso de uso #3: Ver detalle de liga
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado. El usuario ya seleccionó la liga a consultar (Ver CU: [Buscar/Listar Ligar](#caso-de-uso-2-buscarlistar-ligas)).

**Escenario exitoso principal:**
1. El usuario solicita ver el detalle de la liga seleccionada.
2. El sistema muestra la información de la liga (nombre, duración de partidos, cantidad mínima y máxima de equipos, cupos actual, si es pública o privada, estado (si finalizó, no empezó aún o se está jugando)) y la opción de unirse.

**Escenario excepcional:**

- No a priori

---


## Caso de uso #4: Mostrar ranking de equipos en una liga
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado. El usuario ya visualizó el 
detalle de la liga cuyo ranking desea ver (ver CU: Ver detalle de liga).

**Escenario exitoso principal:**
1. El usuario solicita ver la tabla de posiciones de la liga.
2. El sistema muestra los equipos de la liga ordenados de mayor a menor puntaje.

**Escenario excepcional:**
- No hay a priori

---

## Caso de uso #5: Comenzar liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado y ser anfitrión de la liga.

**Escenario exitoso principal:**
1. El usuario [busca su liga](#caso-de-uso-2-buscarlistar-ligas).
2. El sistema presenta las ligas disponibles.
3. El usuario selecciona su liga.
4. El sistema despliega la información sobre la liga (duración, cantidad de equipos inscritos, ¿fixture?).
5. El usuario solicita iniciar su liga.
6. El sistema comienza los partidos.

**Escenario excepcional:**

5. El usuario decide no iniciar la liga.
   * El sistema redirige a la página principal.

---

## Caso de uso #6: Ver fixture de una liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado. El usuario ya 
visualizó el detalle de la liga cuyo fixture quiere ver (ver CU: [Ver detalle de liga](#caso-de-uso-3-ver-detalle-de-liga)).

**Escenario exitoso principal:**
1. El usuario solicita ver el fixture de la liga.
2. El sistema despliega la información sobre el fixture de la liga seleccionada.

**Escenario excepcional:**

2. a) La liga aún no ha comenzado, aún no se generó el fixture.
- El sistema informa que el fixture aún no está disponible.
  

---

## Caso de uso #7: Unirse a una liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado y tener un club. El usuario ya 
visualizó el detalle de la liga a la que desea unirse (ver CU: [Ver detalle de liga](#caso-de-uso-3-ver-detalle-de-liga)).

**Escenario exitoso principal:**
1. El usuario solicita unirse a la liga.
2. El sistema verifica que la liga tenga cupo disponible.
3. El sistema verifica si la liga es privada.
   3a. Si es privada, el sistema solicita la contraseña.
   3b. El usuario ingresa la contraseña.
4. El usuario [Define su lineup y posicionamiento con el que jugará la liga](#)
5. El sistema verifica el ingreso y registra la participación del equipo en la liga.

**Escenario excepcional:**

2. a) La liga no tiene cupo.
   * El sistema informa y no permite continuar con la unión.

5b. a) 1.La contraseña ingresada es incorrecta.
   * El sistema informa sobre lo ocurrido y permite un reintento.

---

## Caso de uso #8: Eliminar una liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado, debe ser dueño de la liga y esta debe haber finalizado.

**Escenario exitoso principal:**
1. El usuario [busca su liga](#caso-de-uso-2-buscarlistar-ligas).
2. El sistema expone la liga y su información.
3. El usuario decide eliminar la liga.
4. El sistema borra toda la información asociada a esa liga.

**Escenario excepcional:**

No hay a priori


## Caso de uso #9: Ver ligas a la que pertenece el usuario.
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solita ver las ligas en las cuales está inscripto.
2. El sistema expone las ligas y su información (nombre de la liga, cupos y estado de la liga: en curso, finalizado o pendiente).

**Escenario excepcional:**

2. El usuario aún no se inscribió en ninguna liga
      - El sistema le informa a través de un mensaje. 
