# **Comportamientos**

## Caso de uso #1: Crear comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener un club. El usuario no debe estar en un partido en curso.

**Escenario exitoso principal:**
1. El usuario ingresa nombre y código en Python.
2. El sistema verifica que no exista ya un comportamiento del usuario con ese nombre. 
3. El sistema verifica que el código Python sea válido. 
4. El sistema registra el nuevo comportamiento asociado al club del usuario.

**Escenario excepcional:**

2. a. Ya existe un comportamiento con ese nombre. 
      - El sistema informa de esto al usuario para que ingrese un nombre distinto.
3. a. El código Python no es válido.
      - El sistema informa de esto al usuario para que corriga el error indicado.

## Caso de uso #2: Buscar/Listar comportamientos de club propio.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener un club creado.

**Escenario exitoso principal:**

1. El usuario solicita ver los comportamientos de su club, opcionalmente indicando un texto de búsqueda por nombre de comportamiento.
2. El sistema busca los comportamientos del club que coincidan con el texto ingresado o todos, si no se ingresó texto.
3. El sistema muestra la lista de comportamientos resultante, con su nombre.

**Escenario excepcional:**

2. a. Ningún comportamiento coincide con el texto ingresado.
     - El sistema muestra un mensaje indicando que no se encontraron comportamientos que coincidan con su búsqueda.



## Caso de uso #3: Eliminar comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener al menos un comportamiento creado. El club no debe estar en un partido en curso. El usuario ya seleccionó el comportamiento a eliminar ([Buscar / Listar Comportamientos](#caso-de-uso-2-buscarlistar-comportamientos-de-club-propio)).

**Escenario exitoso principal:**
1. El usuario confirma que desea eliminar el comportamiento seleccionado.
2. El sistema verifica que el comportamiento no esté asignado a ningún jugador.
3. El sistema elimina el comportamiento. 

**Escenario excepcional:**

2. a. El comportamiento está asignado a uno o más jugadores.
      - El sistema informa al usuario que no puede eliminarse un comportamiento mientras esté asignado a uno o más jugadores. 


## Caso de uso #4: Modificar nombre de comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener al menos un comportamiento creado. El club no debe estar en un partido en curso. El usuario ya seleccionó el comportamiento a modificar ([Buscar / Listar Comportamientos](#caso-de-uso-2-buscarlistar-comportamientos-de-club-propio)).

**Escenario exitoso principal:**
1. El usuario solicita editar el nombre del comportamiento.
2. El sistema muestra el nombre actual del comportamiento.
3. El usuario ingresa el nuevo nombre para el comportamiento.
4. El sistema verifica que el nombre no exista otro comportamiento con el mismo nombre.
5. El sistema registra el nuevo nombre asociado al comportamiento. 

**Escenario excepcional:**

4. a. Ya existe un comportamiento con ese nombre. 
      - El sistema informa de esto al usuario para que ingrese un nombre distinto.

## Caso de uso #5: Ver detalle de comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener al menos un comportamiento creado. El usuario ya seleccionó el comportamiento a visualizar ([Buscar / Listar Comportamientos](#caso-de-uso-2-buscarlistar-comportamientos-de-club-propio)).

**Escenario exitoso principal:**
1. El usuario solicita ver el detalle del comportamiento seleccionado.
2. El sistema muestra el nombre y el código Python del comportamiento.

**Escenario excepcional:**

- No a priori

## Caso de uso #6: Modificar código de comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El club no debe estar en un partido en curso. El usuario ya visualizó el detalle del comportamiento a modificar ([Ver detalle de comportamient](#caso-de-uso-5-ver-detalle-de-comportamiento)).

**Escenario exitoso principal:**
1. El usuario solicita editar el código del comportamiento.
2. El sistema muestra el código actual del comportamiento en un editor.
3. El usuario modifica el código y confirma los cambios.
4. El sistema verifica que el código de Python sea sintácticamente válido.
5. El sistema registra el nuevo código asociado al comportamiento. 

**Escenario excepcional:**

4. a. El código Python no es válido.
      - El sistema informa de esto al usuario para que corriga el error indicado.




