# Inbox

## Caso de uso #1: Ver inbox de usuario.
**Actor primario:** Usuario

**Precondición:**  El usuario debe estar logueado. 

**Escenario exitoso principal:**
1. El usuario solicita ver su inbox de solicitud e invitaciones.
2. El sistema muestra la lista de solicitudes de amistad y invitaciones a jugar amistosos que recibió de otros usuarios y a su vez las que envió a otros usuarios, mostrando en cada item: emisor o destinatario (dependiendo del rol del usuario en cada una), mensaje, estado: aceptada/rechazada/pendiente y opciones de aceptar/rechazar en las solicitudes recibidas  .

**Escenario excepcional:**

2. a) No existen solicitud de amistad o invitaciones a jugar amistosos recibidas ni enviadas
    - El sistema informa de esto al usuario mediante un mensaje.