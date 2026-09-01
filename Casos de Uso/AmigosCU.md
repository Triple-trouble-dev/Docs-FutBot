# **Amigos**

## Caso de uso #1: Enviar solicitud de amistad.

**Actor primario:** Usuario (emisor).

**Precondición**: El usuario emisor debe estar logueado. El usuario destinatario debe existir, y no debe aparecer en el sistema ya como amigo del usuario emisor.

**Escenario exitoso principal:**
1. El usuario solicitante [busca](#caso-de-uso-3-listarbuscar-amigos) al usuario destinatario y le envía una solicitud de amistad.
2. El sistema registra la solicitud como pendiente y notifica al usuario destinatario.

**Escenario excepcional:**

- No a priori


## Caso de uso #2: Aceptar solicitud de amistad.

**Actor primario:** Usuario (receptor).

**Precondición**: El usuario receptor debe estar logueado. Debe existir una solicitud de amistad pendiente dirigida a este usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox]()).

**Escenario exitoso principal:**
1. El usuario acepta la solictud del usuario emisor.
2. El sistema registra la relación de amistad entre ambos usuarios.
3. El sistema notifica al solicitante, y registra la solicitud como "Aceptada".

**Escenario excepcional:**

- No a priori.

## Caso de uso #3: Rechazar solicitud de amistad.

**Actor primario:** Usuario (receptor).

**Precondición**: El usuario receptor debe estar logueado. Debe existir una solicitud de amistad pendiente dirigida a este usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox]()).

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
2. El usuario solicitante [Define su lineup y posicionamiento previo al amistoso.](#)
3. El sistema registra la propuesta como pendiente y notifica al amigo destinatario.

**Escenarios excepcionales:**

- No a priori

## Caso de uso #6: Aceptar amistoso

**Actor primario:** Usuario (receptor/destinatario).

**Precondición**: El usuario debe estar logueado. Debe existir al menos una propuesta de amistoso pendiente dirigida al usuario, ya visualizada por el receptor (Ver CU: [Ver Inbox](#)).

**Escenario exitoso principal:**
1. El usuario acepta la invitación del usuario solicitante.
2. El usuario [Define su lineup y posicionamiento previo al amistoso.](#) 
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



