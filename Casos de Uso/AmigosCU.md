# **Clubes**

## Caso de uso #1: Enviar invitación de amigo.

**Actor primario:** Usuario (emisor)

**Precondición**: El usuario emisor debe estar logueado. El usuario destinatario debe existir, y no debe aparecer en el sistema ya como amigo del usuario emisor.

**Escenario exitoso principal:**
1. El usuario solicitante [busca]() al usuario destinatario y le envía una solicitud de amistad.
2. El sistema registra la solicitud como pendiente y notifica al usuario destinatario.

**Escenario excepcional:**

- No a priori


## Caso de uso #2: Aceptar invitación de amigo.

**Actor primario:** Usuario (receptor)

**Precondición**: El usuario receptor debe estar logueado. Debe existir una solicitud de amistad pendiente dirigida a este usuario.

**Escenario exitoso principal:**
1. El usuario visualiza las solicitudes de amistad pendientes.
2. El usuario acepta la solictud del usuario emisor.
3. El sistema registra la relación de amistad entre ambos usuarios, notifica al solicitante, y registra la solicitud de amistad entre estos dos usuarios como "Aceptada".

**Escenario excepcional:**

 2a) El usuario receptor rechaza la solicitud.
  - El sistema descarta la solicitud (la registra como "Rechazada") y notifica al solicitante.

## Caso de uso #3: Listar/Buscar amigos

**Actor primario:** Usuario

**Precondición**: El usuario debe estar logueado.

**Escenario exitoso principal:**
1. El usuario solicita ver sus amigos, opcionalmente indicando un texto de búsqueda por nombre de usuario.
2. El sistema busca entre los amigos del usuario aquellos cuyo nombre coincida, total o parcialmente, con el texto ingresado, o todos, si no se ingresó texto.
3. El sistema muestra la lista resultante.

**Escenarios excepcionales:**

2a) Ningún amigo coincide con la búsqueda, o el usuario no tiene amigos.
  - El sistema muestra un mensaje indicando que no hay resultados.

## Caso de uso #4: Crear amistoso

**Actor primario:** Usuario (solicitante/emisor)

**Precondición**: El usuario solicitante debe estar logueado. El usuario destinatario debe ser amigo del solicitante.

**Escenario exitoso principal:**
1. El usuario solicitante selecciona a un amigo para proponerle un partido amistoso.
2. El sistema registra la propuesta como pendiente y notifica al amigo destinatario.

**Escenarios excepcionales:**

- No a priori

## Caso de uso #5: Aceptar amistoso

**Actor primario:** Usuario (receptor/destinatario)

**Precondición**: El usuario debe estar logueado. Debe existir al menos una propuesta de amistoso pendiente dirigida al usuario.

**Escenario exitoso principal:**
1. El usuario visualiza las propuestas de amistoso pendientes.
2. El usuario acepta una propuesta del usuario solicitante.
3. El sistema crea el partido amistoso, notifica al solicitante y comienza el partido.

**Escenarios excepcionales:**

2a) El usuario rechaza la propuesta.
  - El sistema descarta la propuesta y notifica al solicitante.
