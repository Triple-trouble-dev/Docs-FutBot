# **Casos de Uso - FutBot**

# **Amigos**

## Caso de uso #1: Enviar solicitud de amistad.

**Precondición**: El usuario emisor debe estar logueado. El usuario destinatario debe existir, y no debe aparecer en el sistema ya como amigo del usuario emisor.

**Escenario exitoso principal:**
1. El usuario solicitante [busca](#caso-de-uso-4-listarbuscar-amigos) al usuario destinatario y le envía una solicitud de amistad.
2. El sistema registra la solicitud como pendiente y notifica al usuario destinatario.

**Escenario excepcional:**

- No a priori


## Caso de uso #2: Aceptar solicitud de amistad.

**Actor primario:** Usuario (receptor).

**Precondición**: El usuario receptor debe estar logueado. Debe existir una solicitud de amistad pendiente dirigida a este usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox](#caso-de-uso-19-ver-inbox-de-usuario)).

**Escenario exitoso principal:**
1. El usuario acepta la solictud del usuario emisor.
2. El sistema registra la relación de amistad entre ambos usuarios.
3. El sistema notifica al solicitante, y registra la solicitud como "Aceptada".

**Escenario excepcional:**

- No a priori.

## Caso de uso #3: Rechazar solicitud de amistad.

**Actor primario:** Usuario (receptor).

**Precondición**: El usuario receptor debe estar logueado. Debe existir una solicitud de amistad pendiente dirigida a este usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox](#caso-de-uso-19-ver-inbox-de-usuario)).

**Escenario exitoso principal:**
1. El usuario rechaza la solictud del usuario emisor.
2. El sistema descarta la solicitud, la registra como "Rechazada" y notifica al solicitante.

**Escenario excepcional:**

- No a priori.


## Caso de uso #4: Listar/Buscar amigos

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver sus amigos, opcionalmente indicando un texto de búsqueda por nombre de usuario.
2. El sistema busca entre los amigos del usuario aquellos cuyo nombre coincida, total o parcialmente, con el texto ingresado, o todos, si no se ingresó texto.
3. El sistema muestra la lista resultante.

**Escenarios excepcionales:**

2. a. Ningún amigo coincide con la búsqueda, o el usuario no tiene amigos.
     - El sistema muestra un mensaje indicando que no hay resultados.

## Caso de uso #5: Crear amistoso

**Actor primario:** Usuario (solicitante/emisor).

**Precondición**: El usuario solicitante debe estar logueado. El usuario destinatario debe ser amigo del solicitante.

**Escenario exitoso principal:**
1. El usuario solicitante [lista o busca sus amigos](#caso-de-uso-4-listarbuscar-amigos) y selecciona a un amigo para proponerle un partido amistoso.
2. El usuario solicitante [define su lineup y posicionamiento previo al amistoso.](#caso-de-uso-39-definir-lineup-previo-a-liga--amistoso)
3. El sistema registra la propuesta como pendiente y notifica al amigo destinatario.

**Escenarios excepcionales:**

- No a priori

## Caso de uso #6: Aceptar amistoso

**Actor primario:** Usuario (receptor/destinatario).

**Precondición**: El usuario debe estar logueado. Debe existir al menos una propuesta de amistoso pendiente dirigida al usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox](#caso-de-uso-19-ver-inbox-de-usuario)).

**Escenario exitoso principal:**
1. El usuario acepta la invitación del usuario solicitante.
2. El usuario [define su lineup y posicionamiento previo al amistoso.](#caso-de-uso-39-definir-lineup-previo-a-liga--amistoso).
3. El sistema registra la invitación como "Aceptada", crea el partido amistoso, notifica al solicitante y comienza el partido.

**Escenarios excepcionales:**

- No a priori


## Caso de uso #7: Rechazar amistoso

**Actor primario:** Usuario (receptor/destinatario).

**Precondición**: El usuario debe estar logueado. Debe existir al menos una propuesta de amistoso pendiente dirigida al usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox](#)).

**Escenario exitoso principal:**
1. El usuario rechaza la invitación del usuario solicitante.
2. El sistema descarta la invitación, la registra como "Rechazada" y notifica al solicitante.


**Escenarios excepcionales:**

- No a priori

 <!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Clubes**

## Caso de uso #8: Crear club

**Actor primario:** Usuario.

**Precondición**: El usuario está creando su cuenta.

**Escenario exitoso principal:**
1. El usuario ingresa nombre y avatar de su club.
2. El sistema solicita crear al menos 6 jugadores.
3. El usuario crea al menos 6 jugadores (Ver CU: [crear jugador](#caso-de-uso-20-crear-jugador), lo repite hasta llegar a 6).
4. El sistema solicita generar un lineup predeterminado.
5. El usuario [crea su lineup](#caso-de-uso-35-crear-lineup).
6. El sistema solicita al usuario dos colores para su club.
7. El usuario ingresa los colores de su preferencia.
8. El sistema procesa los datos ingresados y redirige a página principal.

**Escenario excepcional:**

3. a. El usuario intenta continuar con menos de 6 jugadores creados
      - El sistema informa que debe crear más para continuar.

## Caso de uso #9: Listar/Buscar clubes

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver los clubes, opcionalmente indicando un texto de búsqueda por nombre de club.
2. El sistema busca clubes cuyo nombre coincida, total o parcialmente, con el texto ingresado, o todos, si no se ingresó texto.
3. El sistema muestra los clubes que coinciden con la búsqueda (excluye el propio club del usuario).

**Escenario excepcional:**

3. a. No existen clubes (excepto el de uno mismo).
      - El sistema le comunica al usuario con un mensaje.

## Caso de uso #10: Modificar datos del club

**Actor primario:** Usuario.

**Precondición**: Debe existir el club, el usuario debe ser el dueño y haber iniciado sesión.

**Escenario exitoso principal:**
1. El usuario solicita modificar los datos de su club (nombre y/o logotipo y/o colores).
2. El sistema muestra los valores actuales de su club (nombre, logotipo y colores).
3. El usuario ingresa los nuevos valores de su club (nombre y/o logotipo y/o colores).
4. El sistema actualiza la nueva información asociada al club.

**Escenario excepcional:**
- No a priori

## Caso de uso #11: Consultar información del club propio

**Actor primario:** Usuario.

**Precondición:** El usuario debe haber iniciado sesión. El usuario debe ser "dueño" del club. 

**Escenario exitoso principal:**

1. El usuario solicita obtener la información de su club.
2. El sistema presenta nombre, logotipo, jugadores titulares y suplentes, PACSS de los jugadores, partidos ganados, perdidos y empatados, el historial de sus partidos, sus próximos partidos y ligas en las que participa. 

**Escenario excepcional:**

- No a priori

## Caso de uso #12: Consultar información de club ajeno. 

**Actor primario:** Usuario.

**Precondición:** El usuario debe haber iniciado sesión. El usuario ya seleccionó el club a consultar (Ver CU: [Buscar/Listar clubes](#caso-de-uso-9-listarbuscar-clubes)).

**Escenario exitoso principal:**

1. El usuario solicita obtener la información del club.
2. El sistema presenta nombre, logotipo, jugadores titulares y suplentes, partidos ganados, perdidos y empatados, y el historial de sus últimos 10 partidos.

**Escenario excepcional:**

- No a priori

<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Comportamientos**

## Caso de uso #13: Crear comportamiento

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

## Caso de uso #14: Buscar/Listar comportamientos de club propio.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener un club creado.

**Escenario exitoso principal:**

1. El usuario solicita ver los comportamientos de su club, opcionalmente indicando un texto de búsqueda por nombre de comportamiento.
2. El sistema busca los comportamientos del club que coincidan con el texto ingresado o todos, si no se ingresó texto.
3. El sistema muestra la lista de comportamientos resultante, con su nombre.

**Escenario excepcional:**

2. a. Ningún comportamiento coincide con el texto ingresado.
     - El sistema muestra un mensaje indicando que no se encontraron comportamientos que coincidan con su búsqueda.



## Caso de uso #15: Eliminar comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener al menos un comportamiento creado. El club no debe estar en un partido en curso. El usuario ya seleccionó el comportamiento a eliminar ([Buscar / Listar Comportamientos](#caso-de-uso-14-buscarlistar-comportamientos-de-club-propio)).

**Escenario exitoso principal:**
1. El usuario confirma que desea eliminar el comportamiento seleccionado.
2. El sistema verifica que el comportamiento no esté asignado a ningún jugador.
3. El sistema elimina el comportamiento. 

**Escenario excepcional:**

2. a. El comportamiento está asignado a uno o más jugadores.
      - El sistema informa al usuario que no puede eliminarse un comportamiento mientras esté asignado a uno o más jugadores. 


## Caso de uso #16: Modificar nombre de comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener al menos un comportamiento creado. El club no debe estar en un partido en curso. El usuario ya seleccionó el comportamiento a modificar ([Buscar / Listar Comportamientos](#caso-de-uso-14-buscarlistar-comportamientos-de-club-propio)).

**Escenario exitoso principal:**
1. El usuario solicita editar el nombre del comportamiento.
2. El sistema muestra el nombre actual del comportamiento.
3. El usuario ingresa el nuevo nombre para el comportamiento.
4. El sistema verifica que el nombre no exista otro comportamiento con el mismo nombre.
5. El sistema registra el nuevo nombre asociado al comportamiento. 

**Escenario excepcional:**

4. a. Ya existe un comportamiento con ese nombre. 
      - El sistema informa de esto al usuario para que ingrese un nombre distinto.

## Caso de uso #17: Ver detalle de comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario debe tener al menos un comportamiento creado. El usuario ya seleccionó el comportamiento a visualizar ([Buscar / Listar Comportamientos](#caso-de-uso-14-buscarlistar-comportamientos-de-club-propio)).

**Escenario exitoso principal:**
1. El usuario solicita ver el detalle del comportamiento seleccionado.
2. El sistema muestra el nombre y el código Python del comportamiento.

**Escenario excepcional:**

- No a priori

## Caso de uso #18: Modificar código de comportamiento

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El club no debe estar en un partido en curso. El usuario ya visualizó el detalle del comportamiento a modificar ([Ver detalle de comportamiento](#caso-de-uso-17-ver-detalle-de-comportamiento)).

**Escenario exitoso principal:**
1. El usuario solicita editar el código del comportamiento.
2. El sistema muestra el código actual del comportamiento en un editor.
3. El usuario modifica el código y confirma los cambios.
4. El sistema verifica que el código de Python sea sintácticamente válido.
5. El sistema registra el nuevo código asociado al comportamiento. 

**Escenario excepcional:**

4. a. El código Python no es válido.
      - El sistema informa de esto al usuario para que corriga el error indicado.

<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Inbox**

## Caso de uso #19: Ver inbox de usuario.
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado. 

**Escenario exitoso principal:**
1. El usuario solicita ver su inbox de solicitud e invitaciones.
2. El sistema muestra la lista de solicitudes de amistad y invitaciones a jugar amistosos que recibió de otros usuarios y a su vez las que envió a otros usuarios, mostrando en cada item: emisor o destinatario (dependiendo del rol del usuario en cada una), mensaje, estado: aceptada/rechazada/pendiente y opciones de aceptar/rechazar en las solicitudes recibidas  .

**Escenario excepcional:**

2. a) No existen solicitud de amistad o invitaciones a jugar amistosos recibidas ni enviadas
    - El sistema informa de esto al usuario mediante un mensaje.

<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Jugador**

## Caso de uso #20: Crear Jugador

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



## Caso de uso #21: Eliminar Jugador

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El jugador no debe formar parte del lineup del club. El jugador no debe formar parte de un partido ni del lineup de una liga. El usuario ya debe haber visualizado el detalle del jugador que quiere eliminar (Ver CU: [Ver detalle jugador](#caso-de-uso-23-ver-detalle-del-jugador)).

**Escenario exitoso principal:**

1. El usuario solicita eliminar el jugador seleccionado.
2. El sistema pide una confirmación de la eliminación, comunicando que la operación es irreversible.
3. El usuario confirma que quiere eliminarlo.
4. El sistema verifica la existencia y  borra los datos de ese jugador.

**Escenario excepcional:**

3. a. El usuario se retracta y no confirma la eliminación.
    - El sistema no elimina al jugador.
4. a. No existe el jugador.
    - El sistema comunica al usuario, indicando con un mensaje que no existe el jugador a eliminar. 


## Caso de uso #22: Asignar comportamiento a Jugador

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado y debe tener comportamientos creados. El usuario ya debe haber visualizado el detalle del jugador que quiere eliminar (Ver CU: [Ver detalle jugador](#caso-de-uso-23-ver-detalle-del-jugador)).

**Escenario exitoso principal:**

1. El usuario solicita asignarle un comportamiento al jugador seleccionado.
2. El sistema le muestra los comportamientos creados por el usuario.
3. El usuario elige uno para asignarle al jugador.
4. El sistema almacena la asignación del comportamiento a ese jugador.


**Escenario excepcional:**

- No a priori


## Caso de uso #23: Ver detalle del Jugador

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado y debe tener jugadores creados. El jugador debe pertenecer al club del usuario. El usuario ya busco y seleccionó el jugador a consultar su detalle (Ver CU: [Buscar/Listar Jugadores](#caso-de-uso-24-buscarlistar-jugadores-de-club-propio)).


**Escenario exitoso principal:**
1. El usuario selecciona el jugador del que viere información.
2. El sistema muestra el nombre, número, atributos PACSS y comportamiento asignado del jugador.

**Escenario excepcional:**
- No a priori

## Caso de uso #24: Buscar/Listar jugadores de club propio.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**

1. El usuario solicita ver los jugadores de su club, opcionalmente indicando un texto de búsqueda por nombre de jugador.
2. El sistema busca los jugadores del club que coincidan con el texto ingresado o todos, si no se ingresó texto.
3. El sistema muestra la lista de jugadores resultante, con su nombre y número.

**Escenario excepcional:**

2. a. Ningún jugador coincide con el texto ingresado.
      - El sistema muestra un mensaje indicando que no se encontraron jugadores que coincidan con su búsqueda.


<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Ligas**

## Caso de uso #25: Crear liga
**Actor primario:** Usuario.

**Precondición:** El usuario debe tener un club.

**Escenario exitoso principal:**
1.  El usuario solicita crear su liga.
2.  El sistema solicita al usuario completar el nombre de la liga, la máxima cantidad de equipos, la minínima cantidad de equipos y la duración del partido.
3.  El usuario ingresa la información requerida.
4.  El sistema verifica los datos ingresados.
5.  El sistema consulta sobre la privacidad de la liga.
6.  El usuario selecciona el nivel de privacidad.
    1.  En caso de ser privada, el sistema solicita una password.
    2.  El usuario ingresa una password.
7.  El usuario [Define su lineup y posicionamiento para jugar liga](#caso-de-uso-39-definir-lineup-previo-a-liga--amistoso)
8.  El sistema persiste toda la información de la liga y agrega al club del usuario a la liga.

**Escenario excepcional:**

4. a.No se ingresó toda la información requerida.
   - El sistema define los campos faltantes con valores estándar.

   b. La cantidad máxima de equipos en menor a la cantidad mínima de equipos.
   - El sistema informa de esto al usuario para que cambie alguno de los dos valores. 


## Caso de uso #26: Buscar/Listar ligas
**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver las ligas disponibles, opcionalmente indicando un texto de búsqueda.
2. El sistema busca las ligas del que coincidan con el texto ingresado.
   1. Si el usuario no ingresó texto, el sistema busca todas las ligas disponibles.
3. El sistema muestra la lista de ligas resultante.

**Escenario excepcional:**

2. a. No existe ninguna liga.
   -  El sistema informa de dicho evento al usuario.


## Caso de uso #27: Ver detalle de liga
**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El usuario ya seleccionó la liga a consultar (Ver CU: [Buscar/Listar Ligar](#caso-de-uso-26-buscarlistar-ligas)).

**Escenario exitoso principal:**
1. El usuario solicita ver el detalle de la liga seleccionada.
2. El sistema muestra la información de la liga (nombre, duración de partidos, cantidad mínima y máxima de equipos, cupos actual, equipos inscriptos, si es pública o privada, estado (si finalizó, no empezó aún o se está jugando)) y la opción de unirse.

**Escenario excepcional:**

- No a priori


## Caso de uso #28: Mostrar ranking de equipos en una liga
**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El usuario ya visualizó el 
detalle de la liga cuyo ranking desea ver (ver CU: [Ver detalle de liga](#caso-de-uso-27-ver-detalle-de-liga)).

**Escenario exitoso principal:**
1. El usuario solicita ver la tabla de posiciones de la liga.
2. El sistema muestra los equipos de la liga ordenados de mayor a menor puntaje.

**Escenario excepcional:**
- No hay a priori


## Caso de uso #29: Comenzar liga
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado. El usuario ya visualizó el 
detalle de la liga que quiere comenzar (ver CU: [Ver detalle de liga](#caso-de-uso-27-ver-detalle-de-liga)) y debe ser anfitrión de la misma.

**Escenario exitoso principal:**
1. El usuario solicita iniciar su liga.
2. El sistema verifica que estén dadas las condiciones para comenzar la liga (están inscriptos la mínima cantidad de equipos definido en la liga).
3. El sistema registra el cambiod e estado de la liga a "En Curso", notifica a los participantes, y comienza los partidos.

**Escenario excepcional:**

2. a. No hay suficientes equipos inscriptos para comenzar la liga. 
   - El sistema indica al usuario que no hay suficientes equipos incriptos para comenzar la liga.


## Caso de uso #30: Ver fixture de una liga
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado. El usuario ya 
visualizó el detalle de la liga cuyo fixture quiere ver (ver CU: [Ver detalle de liga](#caso-de-uso-27-ver-detalle-de-liga)).

**Escenario exitoso principal:**
1. El usuario solicita ver el fixture de la liga.
2. El sistema despliega la información sobre el fixture de la liga seleccionada.

**Escenario excepcional:**

2. a. La liga aún no ha comenzado, aún no se generó el fixture.
   - El sistema informa que el fixture aún no está disponible.
  


## Caso de uso #31: Unirse a una liga
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado y tener un club. El usuario ya 
visualizó el detalle de la liga a la que desea unirse (ver CU: [Ver detalle de liga](#caso-de-uso-27-ver-detalle-de-liga)).

**Escenario exitoso principal:**
1. El usuario solicita unirse a la liga.
2. El sistema verifica que la liga tenga cupo disponible.
3. El sistema verifica si la liga es privada.
   3a. Si es privada, el sistema solicita la contraseña.
   3b. El usuario ingresa la contraseña.
4. El usuario [Define su lineup y posicionamiento con el que jugará la liga](#caso-de-uso-39-definir-lineup-previo-a-liga--amistoso)
5. El sistema verifica el ingreso y registra la participación del equipo en la liga.

**Escenario excepcional:**

2. a. La liga no tiene cupo.
   - El sistema informa y no permite continuar con la unión.

3. a. La contraseña ingresada es incorrecta.
   - El sistema informa sobre lo ocurrido y permite un reintento.


## Caso de uso #32: Eliminar una liga
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado, debe ser dueño de la liga y esta debe haber finalizado. El usuario ya visualizó el detalle de la liga que quiere eliminar (ver CU: [Ver detalle de liga](#caso-de-uso-27-ver-detalle-de-liga))

**Escenario exitoso principal:**
1. El usuario solicita eliminar la liga.
2. El sistema pide una confirmación de la eliminación, comunicando que la operación es irreversible.
3. El usuario confirma que quiere eliminarlo.
4. El sistema verifica la existencia y  borra los datos de esa liga.

**Escenario excepcional:**

3. a. El usuario se retracta y no confirma la eliminación.
    - El sistema no elimina la liga.
4. a. No existe la liga.
    - El sistema comunica al usuario, indicando con un mensaje que no existe la liga a eliminar. 


## Caso de uso #33: Ver ligas a la que pertenece el usuario.
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solita ver las ligas en las cuales está inscripto.
2. El sistema expone las ligas y su información (nombre de la liga, cupos y estado de la liga: en curso, finalizado o pendiente).

**Escenario excepcional:**

2. a. El usuario aún no se inscribió en ninguna liga
      - El sistema le informa a través de un mensaje. 


<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Lineup**

## Caso de uso #34: Ver Lineup
**Actor primario:** Usuario.

**Precondición:** El usuario debe estar logueado. El usuario debe tener un club.

**Escenario exitoso principal:**
1.  El usuario solicita ver el lineup de su club.
2.  El sistema presenta el lineup asociado a ese club.

**Escenario excepcional:**

1. a. El usuario nunca pre-estableció un lineup.
   -   El sistema informa de dicho evento al usuario y le efectua un lineup default.
   -   El sistema le permite crear un nuevo lineup al usuario o continuar con el preestablecido por defecto.


## Caso de uso #35: Crear lineup

**Actor primario:** Usuario.

**Precondición:** El usuario debe estar en la etapa de creación.

**Escenario exitoso principal:**
1.  El usuario solicita crear su lineup.
2.  El sistema presenta las diferentes opciones de posicionamiento de lineup's disponibles. El sistema por defecto, deja activa la primera (posicionamiento 2-1).
3.  El usuario selecciona una o deja la seleccionada por el sistema.
4.  El usuario solicita [listar jugadores](#caso-de-uso-24-buscarlistar-jugadores-de-club-propio).
5.  El usuario [define titulares](#caso-de-uso-37-definir-titulares) y [define suplentes](#caso-de-uso-38-definir-suplentes).
6.  El sistema persiste los el lineup y su posicionamiento.

**Escenario excepcional:**

3. a. El usuario no seleccionó un lineup.
   -   El sistema informa de dicho evento al usuario y establece un lineup aleatoriamente con sus jugadores.


## Caso de uso #36: Modificar posicionamientos de Lineup
**Actor primario:** Usuario.

**Precondición:**  El usuario debe estar logueado y debe tener un club.

**Escenario exitoso principal:**
1. El usuario solicita [ver su lineup](#caso-de-uso-34-ver-lineup).
2. El sistema proporciona las diferentes posiciones que el usuario puede definir.
3. El usuario define que posición quiere utilizar.
4. El sistema actualiza el alineamiento asociado a ese club.

**Escenario excepcional:**

- No a priori


## Caso de uso #37: Definir titulares

**Actor primario:** Usuario.

**Precondición**: El usuario debe tener jugadores creados.

**Escenario exitoso principal:**
1. El usuario solicita definir sus titulares.
2. El sistema le [lista los jugadores de su club](#caso-de-uso-24-buscarlistar-jugadores-de-club-propio).
3. El usuario selecciona sus tres titulares.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

3. a. El jugador seleccionado cumple otro rol (suplente).
   - El sistema informa sobre el error y le permite al usuario quitarlo de suplente.


## Caso de uso #38: Definir suplentes

**Actor primario:** Usuario.

**Precondición**: El usuario debe tener jugadores creados.

**Escenario exitoso principal:**
1. El usuario solicita definir sus suplentes.
2. El sistema le [lista los jugadores de su club](#caso-de-uso-24-buscarlistar-jugadores-de-club-propio).
3. El usuario selecciona sus tres suplentes.
4. El sistema persiste los cambios efectuados en el club.

**Escenario excepcional:**

3. a. El jugador seleccionado cumple otro rol (titular).
   -  El sistema informa sobre el error y le permite al usuario quitarlo de titular.

## Caso de uso #39: Definir Lineup previo a Liga / Amistoso

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario se encuentra en el proceso de creación/unión a una liga, o de creación/aceptación de un amistoso.

**Escenario exitoso principal:**
1. El usuario solicita definir/cambiar su lineup.
2. El sistema le muestra su lineup (jugadores y suplentes) y su posicionamiento configurado en su club.
3. El usuario realiza cambios sobre su lineup ([definir titulares](#caso-de-uso-37-definir-titulares) y [definir suplentes](#caso-de-uso-38-definir-suplentes)) y su posicionamiento ([modificar posicionamiento de lineup](#caso-de-uso-36-modificar-posicionamientos-de-lineup)) o deja su configuración de club por defecto.
4. El sistema registra ese lineup y posicionamiento para la liga / amistoso.

**Escenario excepcional:**

- No a priori


<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Partidos**

## Caso de uso #40: Visualizar como espectador un partido ajeno

**Actor primario:** Usuario (espectador).

**Precondición**: El usuario debe estar logueado. 

**Escenario exitoso principal:**
1. El usuario selecciona un partido que quiere visualizar.
2. El sistema muestra el estado del partido (en tiempo real): cancha, posición de los jugadores de ambos equipos, posición de la pelota, atributos (PACSS) de los jugadores de ambos equipos, resultado parcial (goles de cada equipo), tiempo transcurrido del partido y nombre de los clubes que están disputando el partido.

**Escenarios excepcionales:**
- No a priori.



## Caso de uso #41: Observar partido propio

**Actor primario:** Usuario (jugador).

**Precondición**: El usuario debe estar logueado. Debe existir un partido en curso en el que el usuario participe.

**Escenario exitoso principal:**
1. El usuario solicita observar su partido en curso.
2. El sistema muestra el estado del partido (en tiempo real): cancha, posición de los jugadores de ambos equipos, posición de la pelota, atributos (PACSS) de los jugadores de ambos equipos, resultado parcial (goles de cada equipo), tiempo transcurrido del partido y nombre de los clubes que están disputando el partido.

**Escenarios excepcionales:**
- No a priori.

## Caso de uso #42: Cambiar jugador en partido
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


## Caso de uso #43: Cambiar comportamiento en partido

**Actor primario:** Usuario (jugador).

**Precondición**: El usuario debe estar logueado. Debe existir un partido en curso en el que el usuario participe. El usuario debe tener al menos un comportamiento creado previamente.

**Escenario exitoso principal:**
1. El usuario selecciona uno de sus jugadores en el partido.
2. El usuario selecciona uno de sus comportamientos ya creados para asignárselo.
3. El sistema asigna el comportamiento seleccionado al jugador.

**Escenarios excepcionales:**
- No a priori.


## Caso de uso #44: Salir/Ocultar visualización de partido

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar visualizando un partido (propio o ajeno).

**Escenario exitoso principal:**
1. El usuario solicita dejar de visualizar el partido.
2. El sistema deja de mostrar el estado del partido al usuario. El partido continúa desarrollándose normalmente, independientemente de que el usuario lo esté viendo o no.

**Escenarios excepcionales:**
- No a priori.



## Caso de uso #45: Ver próximos partidos.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar inscripto en al menos una liga y debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver sus partidos pendientes.
2. El sistema muestra los partidos a jugar junto con su información (club rival, liga a la que pertenece el partido).

**Escenarios excepcionales:**

2. a. No hay partidos programados.
    - El sistema informa esto al usuario a través de un mensaje.

## Caso de uso #46: Ver historial de partidos propio.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver su historial de partidos.
2. El sistema muestra los partidos jugados junto con su información (club rival, liga a la que pertenece el partido/amistoso y resultados).

**Escenarios excepcionales:**

2. a. No hay partidos jugados.
    - El sistema informa esto al usuario a través de un mensaje.


## Caso de uso #47: Ver historial de partidos ajeno.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario ya seleccionó el club a consultar (Ver CU: [Buscar/Listar clubes](#caso-de-uso-9-listarbuscar-clubes)).

**Escenario exitoso principal:**
1. El usuario solicita ver el historial del club seleccionado.
2. El sistema muestra los partidos jugados junto con su información (club rival, liga a la que pertenece el partido y resultados).

**Escenarios excepcionales:**

2. a. No hay partidos jugados.
    - El sistema informa esto al usuario a través de un mensaje.

## Caso de uso #48: Ver historial de partidos amistosos.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver su historial de partidos amistosos.
2. El sistema muestra los partidos jugados junto con su información (club rival y resultados).

**Escenarios excepcionales:**

2. a. No hay partidos jugados.
    - El sistema informa esto al usuario a través de un mensaje.

<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Primivitas**

## Caso de uso #49: Buscar/Listar primitivas.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. 

**Escenario exitoso principal:**

1. El usuario solicita ver las primitivas de comportamiento, opcionalmente indicando un texto de búsqueda.
2. El sistema busca las primitivas que coincidan con el texto ingresado o todas, si no se ingresó texto.
3. El sistema muestra la lista de primitivas resultante, con su nombre y una breve descripción de su funcionamiento.

**Escenario excepcional:**

2. a. Ninguna primitiva coincide con el texto ingresado.
     - El sistema muestra un mensaje indicando que no se encontraron primitivas que coincidan con su búsqueda.

## Caso de uso #50: Ver detalle primitiva.

**Actor primario:** Usuario.

**Precondición**: El usuario debe estar logueado. El usuario ya seleccionó la primitiva a consultar ([Buscar/Listar primitivas](#caso-de-uso-49-buscarlistar-primitivas)).

**Escenario exitoso principal:**

1. El usuario solicita ver el detalle de la primitiva seleccionada.
2. El sistema muestra el nombre de la primitiva, los parámetros que necesita y el valor de retorno y un ejemplo de uso de la primitiva.

**Escenario excepcional:**

- No a priori

<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Ranking Global**

## Caso de uso #51: Ver Ranking Global
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado. 

**Escenario exitoso principal:**
1. El usuario solicita ver el ranking global.
2. El sistema muestra el ranking global de los clubes, mostrando de cada uno: el nombre, su logo, cantidad de puntos obtenida con todos sus partido y su posición el ranking. Además el sistema resalta el club del usuario.

**Escenario excepcional:**

- No a priori

<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---

# **Usuario**

## Caso de uso #52: Registro de usuario
**Actor primario:** Usuario

**Escenario exitoso principal:**
1.  El usuario ingresa su email, una contraseña y username.
2.  El sistema verifica los datos y registra el usuario.
3.  El usuario continúa con la [creación de su club](#caso-de-uso-8-crear-club).

**Escenario excepcional:**

2. a. Ya existe una cuenta con ese email.
   -   El sistema informa de dicho evento al usuario.

   b. El formato del email no es válido.
   -   El sistema informa de dicho evento al usuario.

   c. La contraseña no cumple los criterios de seguridad.
   -   El sistema informa de dicho evento al usuario.



## Caso de uso #53: Inicio de sesión
**Actor primario:** Usuario

**Precondición:** El usuario no debe tener una sesión iniciada.

**Escenario exitoso principal:**
1.  El usuario ingresa su email y contrasña.
2.  El sistema verifica los datos y redirige a la página principal.

**Escenario excepcional:**

2. a. No existe el par (email, contraseña).
   -   El sistema informa de dicho evento al usuario, para que reintente.



## Caso de uso #54: Cambiar Contraseña
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita cambiar su contraseña.
2. El sistema le pide que ingrese su contraseña actual.
3. El usuario ingresa su contraseña actual.
4. El sistema verifica la correctitud de la contraseña asociada a la cuenta.
5. El sistema solicita al usuario que ingrese la nueva contraseña.
6. El usuario ingresa la contraseña. 
7. El sistema verifica que la nueva contraseña cumpla con los requisitos de seguridad.
8. El sistema registra la nueva contraseña asociada al usuario.

**Escenario excepcional:**

4. a. La contraseña no coincide con la asociada al usuario.
   - El sistema informa al usuario y permite un reintento.
5. a. La nueva contraseña ingresada no cumple con los requisitos de seguridad.
   - El sistema informa de esto al usuario con un mensaje, indicándole que reintente la acción.


## Caso de uso #55: Cerrar Sesión
**Actor primario:** Usuario

**Precondición:** El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita cerrar su sesión.
2. El sistema limpia sus datos de sessión y redirige a Iniciar Sesión.

**Escenario excepcional:**

- No a prior


<!-- ------------------------------------------------------------------------------------------------- -->
</br>

---


