# Casos de Uso - FutBot

## **Ligas**

### Caso de uso #1: Crear liga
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
7.  El sistema persiste toda la información de la liga.

**Escenario excepcional:**

4. No se ingresó toda la información requerida.
   * El sistema define los campos faltantes con valores estándar.
---

### Caso de uso #2: Buscar/Listar ligas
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

### Caso de uso #3: Mostrar ranking de equipos en una liga
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario [lista las ligas](#caso-de-uso-2-buscarlistar-ligas).
2. El sistema presenta las ligas disponibles.
3. El usuario selecciona las ligas de la cual quiere obtener información.
4. El sistema expone nombre de la liga y equipos ordenados de mayor a menor puntaje.
   1. Si la liga ha finalizado, el sistema también los expone.

**Escenario excepcional:**
no hay a priori

---

### Caso de uso #4: Comenzar liga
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

### Caso de uso #5: Ver fixture de una liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario [busca la liga](#caso-de-uso-2-buscarlistar-ligas) sobre la cuál ver el fixture.
2. El sistema presenta las ligas disponibles.
3. El usuario selecciona la liga liga.
4. El sistema despliega la información sobre el fixture de la liga seleccionada.

**Escenario excepcional:**
3. El usuario selecciona una liga finalizada.
   * El sistema informa sobre el estado de la liga y permite seleccionar otra.
  

---

### Caso de uso #6: Unirse a una liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado y tener un club.

**Escenario exitoso principal:**
1. El usuario [lista las ligas](#caso-de-uso-2-buscarlistar-ligas).
2. El sistema presenta las ligas disponibles.
3. El usuario selecciona la liga.
4. El sistema despliega la información sobre la liga (duración, nombre y cupo).
   1. En caso de ser privada, el sistema solicita la contraseña.
   2. El usuario ingresa la contraseña.
5. El sistema confirma el ingreso y persiste la información.

**Escenario excepcional:**

3. La liga no tiene cupo.
   * El sistema informa y permite seleccionar otra liga.

4. 1.La contraseña ingresada es incorrecta.
   * El sistema informa sobre lo ocurrido y permite un reintento.
   * El sistema da la opción de ver las ligas públicas.

---

### Caso de uso #6: Eliminar una liga
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado y ser dueño de la liga.

**Escenario exitoso principal:**
1. El usuario [busca su liga](#caso-de-uso-2-buscarlistar-ligas).
2. El sistema expone la liga y su información.
3. El usuario decide eliminar la liga.
4. El sistema borra toda la información asociada a esa liga.

**Escenario excepcional:**

No hay a priori
