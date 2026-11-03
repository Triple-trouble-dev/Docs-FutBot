# Contrato de API - FutBot

Este documento especifica el contrato de la API. Se divide en tres partes principales:
1. **API REST (HTTP):** Gestión de usuarios, clubes, jugadores, comportamientos, alineaciones, ligas, amigos, partidos, etc.
2. **API de WebSockets:** Para la comunicación en tiempo real durante los partidos (visualización, cambios y cambio de comportamientos).
2. **API de Primitivas:** Primitivas basicas para el funcionamiento del juego en tiempo real. (Archivo Separado)

## API REST (HTTP)

**Notas Generales:**
- **Autenticación:** Bearer token (`Authorization: Bearer <token>`) en todos los endpoints excepto `POST /auth/register` y `POST /auth/login`.
- **Formato:** JSON en request y response (`Content-Type: application/json`).
- **Errores:** Devuelven el formato `{ "error": "CODIGO_ERROR", "message": "Descripción legible" }`. En este archivo, el error aparece antes del message, este ultimo va ser mostrado entre parentesis.
- **Ownership:** Un usuario solo puede modificar/eliminar entidades de su propio club. Se verifica vía el token, validando el ID de la entidad en la ruta.

---

### Autenticación y Usuarios

#### `POST /auth/register`
*   **Descripción:** Crea la cuenta del usuario.
*   **Input:** `{"username" : "str", "email": "str", "password": "str"}`
*   **Output:** `201` (Creado, retorna token) | `400` (Bad Request) | `409` (Email en uso) | `422` (Datos inválidos)

#### `POST /auth/login`
*   **Descripción:** Inicia sesión devolviendo un token.
*   **Input:** `{"email": "str", "password": "str"}`
*   **Output:** `200` (OK, retorna token) | `400` (Bad Request) | `401` (Credenciales inválidas) | `404` (Email de usuario no encontrado) | `422` (Datos inválidos)

#### `POST /auth/logout`
*   **Descripción:** Cierra la sesión activa del usuario.
*   **Input:** Ninguno.
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado)

#### `PATCH /auth/password`
*   **Descripción:** Cambia la contraseña del usuario.
*   **Input:** `{"current_password": "str", "new_password": "str"}`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (Contraseña actual incorrecta) | `422` (Datos inválidos / nueva igual a actual)

#### `GET /users/me`
*   **Descripción:** Obtiene los datos del usuario logueado, incluyendo la información necesaria para determinar su estado de onboarding.
*   **Input:** Ninguno.
*   **Output:** `200` (OK: `{"id": "str", "username": "str", "email": "str", "club_id": "str (opt)", "onboarding_status": "account|club|players|lineup|completed"}`) | `400` (Bad Request) | `401` (No autorizado)

---

### Clubes

#### `POST /clubs`
*   **Descripción:** Crea el club asociado al usuario.
*   **Input:** `{"name": "str", "avatar_url": "str", "primary_color": "str", "secondary_color": "str"}`
*   **Output:** `{"id": "string", "name": "string", "avatar_url": "string", "primary_color": "string", "secondary_color": "string"}` `201` (Creado) | `400` (Bad Request) | `401` (No autorizado) | `409` (Usuario ya tiene club o nombre en uso) | `422` (Datos inválidos)

#### `GET /clubs`
*   **Descripción:** Lista/Busca clubes (excluyendo el club propio del usuario).
*   **Input:** Query params: `?q=str&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "owner_id": "str", "name": "str", "avatar_url": "str", "primary_color": "str", "secondary_color": "str"}, ...]`) | `400` (Bad Request) | `401` (No autorizado)

#### `GET /clubs/{id}`
*   **Descripción:** Información detallada de un club.
*   **Input:** URL Param: `id` (ID del Club)
*   **Output:** `200` (OK: `{"id": "str", "name": "str", "avatar_url": "str", "primary_color": "str", "secondary_color": "str", ...}`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado)

#### `PATCH /clubs/{id}`
*   **Descripción:** Modifica datos del club de forma parcial.
*   **Input:** `{"name": "str (opt)", "avatar_url": "str (opt)", "primary_color": "str (opt)", "secondary_color": "str (opt)"}`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el dueño del club) | `404` (No encontrado) | `409` (Nombre en uso) | `422` (Datos inválidos)

#### `GET /clubs/{id}/stats`
*   **Descripción:** Obtiene estadísticas de un club.
*   **Input:** URL Param: `id` (ID del Club)
*   **Output:** `200` (OK: `{"matches_played": "int", "wins": "int", "draws": "int", "losses": "int", "goals_scored": "int", "goals_conceded": "int", "win_rate": "float"}`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado)

#### `GET /clubs/{id}/matches`
*   **Descripción:** Lista de partidos de un club (jugados o por jugar), del más reciente al más antiguo.
*   **Input:** URL Param: `id` (ID del Club), Query params: `?status(opt)=finished|scheduled|in_progress&page(opt)=int&pageSize(opt)=int`
*   **Output:** `200` (OK: `{"items": [{"match_id": "str", "league_id": "str | null", "league_name": "str | null", "type": "league|friendly", "status": "finished|scheduled|in_progress", "opponent_club": {"id": "str", "name": "str", "avatar_url": "str"}, "match_result": {"club_score": "int", "opponent_score": "int"} | null}, ...], "totalPages": "int"}`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado)

### Jugadores

#### `POST /clubs/{id}/players`
*   **Descripción:** Crea un jugador dentro del club. Cada atributo PACSS debe ser un entero entre 20 y 100, y su suma exacta debe ser 300.
*   **Input:** `{"name": "str", "number": "int", "power": "int", "agility": "int", "control": "int", "speed": "int", "strength": "int"}`
*   **Output:** `201` (Creado) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es dueño del club) | `404` (Club no encontrado) | `409` (Nombre/número en uso) | `422` (Atributos inválidos, fuera de rango 20-100 o suma != 300)

#### `GET /clubs/{id}/players`
*   **Descripción:** Lista/Busca jugadores de un club.
*   **Input:** URL Param: `id` (ID del Club), Query params: `?q=str&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "name": "str", "number": "int", "pacss": {"power": "int", "agility": "int", "control": "int", "speed": "int", "strength": "int"}, "behavior_id": "str (opt, solo dueño)"}, ...]`) | `400` (Bad Request) | `401` (No autorizado) | `404` (Club no encontrado)

#### `DELETE /players/{id}`
*   **Descripción:** Da de baja lógica al jugador volviéndolo inaccesible.
*   **Input:** URL Param: `id` (ID del Jugador)
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el dueño) | `404` (No encontrado o ya inaccesible) | `409` (Jugador en lineup o partido activo)

#### `PUT /players/{id}/behavior`
*   **Descripción:** Asigna un comportamiento a un jugador.
*   **Input:** `{"behavior_id": "str"}`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el dueño) | `404` (Jugador o comportamiento no encontrado)

---

### Comportamientos

#### `POST /behaviors`
*   **Descripción:** Crea un nuevo comportamiento (script python).
*   **Input:** `{"name": "str", "code": "str"}`
*   **Output:** `201` (Creado) | `400` (Bad Request) | `401` (No autorizado) | `409` (Nombre repetido o usuario en partido activo) | `422` (Datos inválidos)

#### `GET /behaviors`
*   **Descripción:** Lista comportamientos creados por el usuario.
*   **Input:** Query params: `?q=str&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "name": "str"}, ...]`) | `400` (Bad Request) | `401` (No autorizado)

#### `GET /behaviors/{id}`
*   **Descripción:** Obtiene detalles de un comportamiento (código fuente).
*   **Input:** URL Param: `id` (ID del Comportamiento)
*   **Output:** `200` (OK: `{"id": "str", "name": "str", "code": "str"}`) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el dueño) | `404` (No encontrado)

#### `PATCH /behaviors/{id}`
*   **Descripción:** Edita el código o nombre de un comportamiento (actualización parcial).
*   **Input:** `{"name": "str", "code": "str"}` *(Al menos uno de los dos campos es requerido, pero ambos son opcionales individualmente)*
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el dueño) | `404` (No encontrado) | `409` (Nombre repetido o usuario en partido activo) | `422` (Datos inválidos)

#### `DELETE /behaviors/{id}`
*   **Descripción:** Elimina un comportamiento.
*   **Input:** URL Param: `id` (ID del Comportamiento)
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el dueño) | `404` (No encontrado) | `409` (Nombre en uso, usuario en partido activo, comportamiento asignado a un jugador)

---

### Lineup

#### `GET /clubs/{id}/lineup`
*   **Descripción:** Obtiene la alineación actual del club.
*   **Input:** URL Param: `id` (ID del Club)
*   **Output:** `200` (OK: `{"formation": "str", "starters": [{"id": "str", "order": "int"}, ...], "substitutes": ["id1", "id2", "id3"]}`) | `401` (No autorizado) | `404` (Club no encontrado)

#### `PUT /clubs/{id}/lineup`
*   **Descripción:** Define/Sobrescribe la alineación predeterminada completa del club.
*   **Input:** `{"formation": "str", "starters": [{"id": "str", "order": "int"}, ...], "substitutes": ["id4", "id5", "id6"]}`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es dueño) | `404` (Club no encontrado) | `409` (Jugadores no pertenecen o reglas de lineup violadas) | `422` (Faltan datos/jugadores)

#### `PATCH /clubs/{id}/lineup/formation`
*   **Descripción:** Modifica el esquema táctico.
*   **Input:** `{"formation": "str"}`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es dueño) | `404` (Club no encontrado) | `422` (Formación inválida)

#### `PUT /clubs/{id}/lineup/starters`
*   **Descripción:** Modifica los 3 jugadores titulares y sus posiciones.
*   **Input:** `[{"id": "str", "order": "int"}, ...]`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es dueño) | `404` (Club no encontrado) | `409` (Reglas violadas) | `422` (Cantidad/Datos incorrectos)

#### `PUT /clubs/{id}/lineup/substitutes`
*   **Descripción:** Modifica los 3 jugadores suplentes.
*   **Input:** `["id1", "id2", "id3"]`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es dueño) | `404` (Club no encontrado) | `409` (Reglas violadas) | `422` (Cantidad/Datos incorrectos)

---

### Ligas

#### `POST /leagues`
*   **Descripción:** Crea una liga y une al creador (anfitrión). Si no se envía nada en decided_by_penalties se crea con False
*   **Input:** `{"name": "str", "max_teams": "int", "min_teams": "int", "match_duration": "int", "is_private": "bool", "password": "str (opt)", "lineup": {...}, "decided_by_penalties": "bool"}`
*   **Output:** `201` (Creado) | `400` (Bad Request) | `401` (No autorizado) | `409` (Nombre en uso) | `422` (Datos inválidos)
`{"id": str, "name": "str", "host_club_id": "str", "min_teams": "int", "max_teams": "int", "match_duration": "int", "is_private": "bool", "status": "str", "decided_by_penalties": "bool"}`

#### `GET /leagues`
*   **Descripción:** Busca/Lista ligas disponibles para unirse o activas.
*   **Input:** Query params: `?q=str&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "name": "str", "min_teams": "int", "max_teams": "int", "current_teams": "int", "match_duration": "int", "is_private": "bool", "status": "pending|in_progress|finished", "decided_by_penalties": "bool"}, ...]`) | `400` (Bad Request) | `401` (No autorizado)

#### `GET /leagues/{id}`
*   **Descripción:** Detalle de una liga (estado, inscriptos, etc).
*   **Input:** URL Param: `id` (ID de la Liga)
*   **Output:** `200` (OK: `{"id": "str", "name": "str", "match_duration": "int", "min_teams": "int", "max_teams": "int", "current_teams": "int", "is_private": "bool", "status": "pending|in_progress|finished", "host_club_id": "str", "teams": [{"club_id": "str", "name": "str", "avatar_url": "str"}], "decided_by_penalties": "bool"}`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado)

#### `GET /leagues/{id}/ranking`
*   **Descripción:** Devuelve la tabla de posiciones de la liga.
*   **Input:** URL Param: `id` (ID de la Liga)
*   **Output:** `200` (OK: `[{"position": "int", "club_id": "str", "club_name": "str", "points": "int", "matches_played": "int", "wins": "int", "draws": "int", "losses": "int", "goals_for": "int", "goals_against": "int"}, ...]`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado)

#### `GET /leagues/{id}/fixtures`
*   **Descripción:** Devuelve los partidos programados/jugados (fixture completo).
*   **Input:** URL Param: `id` (ID de la Liga)
*   **Output:** `200` (OK: `[{"round": "int", "matches": [{"match_id": "str", "home_club": {"id": "str", "name": "str"}, "away_club": {"id": "str", "name": "str"}, "status": "scheduled|in_progress|finished", "result": {"home_score": "int", "away_score": "int"}}]}, ...]`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado) | `409` (Fixture no generado, liga no empezó)

#### `GET /leagues/{id}/matches`
*   **Descripción:** Lista de partidos de una liga (resultados detallados/recientes).
*   **Input:** URL Param: `id` (ID de la Liga), Query params: `?page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "round": "int", "home_club": {"id": "str", "name": "str"}, "away_club": {"id": "str", "name": "str"}, "status": "scheduled|in_progress|finished", "result": {"home_score": "int", "away_score": "int"}}, ...]`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado)

#### `POST /leagues/{id}/join`
*   **Descripción:** Unirse a una liga. Los jugadores deben tener un comportamiento asignado para poder competir.
*   **Input:** `{"password": "str (opt)", "lineup": {...}}`
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado / Contraseña incorrecta) | `404` (No encontrado) | `409` (Liga llena o ya empezó) | `422` (Lineup inválida o jugadores sin comportamiento asignado)

#### `POST /leagues/{id}/start`
*   **Descripción:** El anfitrión inicia la liga. Genera el fixture.
*   **Input:** Ninguno
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el anfitrión) | `404` (No encontrado) | `409` (No hay mínimo de equipos o ya empezó)

#### `DELETE /leagues/{id}`
*   **Descripción:** Cancela una liga que no haya comenzado (solo el anfitrión, en estado `pending`).
*   **Input:** URL Param: `id` (ID de la Liga)
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el anfitrión) | `404` (No encontrado) | `409` (La liga ya comenzó o finalizó, no se puede cancelar)

#### `GET /users/me/leagues`
*   **Descripción:** Lista de ligas en las que participa el usuario logueado.
*   **Input:** Ninguno
*   **Output:** `200` (OK: `[{"id": "str", "name": "str", "current_teams": "int", "max_teams": "int", "status": "pending|in_progress|finished"}, ...]`) | `400` (Bad Request) | `401` (No autorizado)

#### `DELETE /leagues/{id}/quitLeague`
*   **Descripción:**  El usuario logueado abandona una liga en la que está inscripto.
*   **Input:** URL Param: id (ID de la Liga)
*   **Output:** `200` (OK) | `400` (Bad Request) | `401` (No autorizado)  | 403 (No participa en la liga o es el anfitrión) | 404 (No encontrada) | 409 (La liga ya comenzó)

---

### Amigos

#### `POST /friends/requests`
*   **Descripción:** Envía una solicitud de amistad a otro usuario.
*   **Input:** `{"user_id": "str"}`
*   **Output:** `201` (Creado) | `400` (Bad Request) | `401` (No autorizado) | `404` (Usuario no encontrado) | `409` (Solicitud ya enviada o ya son amigos)


#### `PATCH /friends/requests/{id}`
*   **Descripción:** Acepta o rechaza una solicitud de amistad entrante.
*   **Input:** `{"status": "accepted|rejected"}`
*   **Output:** `200` `{"sender_id":"str", "receiver_id":"str", "status=pending|accepted|rejected}` (OK) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el destinatario) | `404` (Solicitud no encontrada) | `422` (Estado inválido)

#### `GET /friends`
*   **Descripción:** Lista los amigos del usuario.
*   **Input:** Query params: `?q=str&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "username": "str", "club": {"id": "str", "name": "str", "avatar_url": "str"},}, ...]`) | `400` (Bad Request) | `401` (No autorizado)

---

### Amistosos

#### `POST /friendlies`
*   **Descripción:** Envía un desafío de amistoso a un amigo. Los jugadores deben tener un comportamiento asignado para jugar.
*   **Input:** `{"opponent_id": "str", "lineup": {...}}`
*   **Output:** `201` (Creado) | `400` (Bad Request) | `401` (No autorizado) | `404` (Usuario no encontrado) | `409` (Ya hay un amistoso pendiente) | `422` (Lineup inválida o jugadores sin comportamiento asignado)

#### `PATCH /friendlies/{id}`
*   **Descripción:** Acepta o rechaza el amistoso. Si se acepta, los jugadores deben tener un comportamiento asignado.
*   **Input:** `{"status": "accepted|rejected", "lineup": "{...} (requerido si accepted)"}`
*   **Output:** `200` (OK: `{"match_id": "str (opt, solo si accepted)"}`) | `400` (Bad Request) | `401` (No autorizado) | `403` (No es el oponente) | `404` (Amistoso no encontrado) | `409` (Amistoso ya resuelto) | `422` (Lineup inválida o jugadores sin comportamiento asignado)

#### `GET /friendlies`
*   **Descripción:** Historial de amistosos del usuario. Permite filtrar por dirección (enviados o recibidos), por estado, y paginar los resultados.
*   **Input:** Query params: `?direction (opt)=sent|received&status(opt)=finished|pending&page(opt)=int&pageSize(opt)=int`
*   **Output:** `200` (OK: `{"items": [{"id": "str", "opponent_club": {"id": "str", "name": "str", "avatar_url": "str"}, "status": "pending|accepted|rejected|finished", "user_is_sender": "bool", "result": {"user_score": "int", "opponent_score": "int"} | null, match_id: str | null}, ...], "totalPages": "int"}`) | `401` (No autorizado) | `422` (Parámetros de query inválidos)

---

### Partidos

#### `POST /matches/create`
*   **Descripción:** Crea un partido en la base de datos (generando su ID) e inicializa el orquestador en memoria RAM, dejándolo listo para recibir conexiones WebSocket.
*   **Input:** 
    ```json
    {
      "league_id": "str | null",
      "type": "friendly | league",
      "round": "int | null",
      "duration": "int",
      "home_club_id": "str",
      "away_club_id": "str",
      "home_lineup_id": "str | null",
      "away_lineup_id": "str | null",
      "players": {
        "bot_id": {
          "team": "home | away",
          "position": ["float", "float"],
          "cooldown": 0,
          "pacss": {"speed": "int", "control": "int", "power": "int", "agility": "int", "strength": "int"}
        }
      },
      "scripts": {
        "bot_id": "str (Código Python)"
      }
    }
    ```
*   **Output:** `201` (Creado: `{"id": "str", "message": "Match created and ready for connections"}`) | `400` (Bad Request) | `422` (Datos inválidos / Faltan campos)

#### `POST /matches/{id}/start`
*   **Descripción:** Dispara el inicio del loop de simulación asíncrona del motor de físicas en segundo plano. Actualiza el estado a `in_progress`. Al finalizar la simulación, guarda el resultado en la base de datos (estado `finished`) y limpia la memoria RAM.
*   **Input:** URL Param: `id` (ID del Partido)
*   **Output:** `200` (OK: `{"status": "Match started"}`) | `404` (Match not loaded in memory)

#### `GET /users/me/matches`
*   **Descripción:** Lista de partidos del usuario (jugados, programados o en curso).
*   **Input:** Query params: `?status=finished|scheduled|in_progress&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"id": "str", "league_id": "str (opt)", "league_name": "

#### `POST /matches/{id}/start`
*   **Descripción:** Dispara el inicio del loop de simulación asíncrona del motor de físicas en segundo plano. Al finalizar, elimina el partido de la memoria.
*   **Input:** URL Param: `id` (ID del Partido).
*   **Output:** `200` (OK: `{"status": "Match started"}`) | `404` (Match not found).

#### `GET /matches/{id}`
*   **Descripción:** Obtiene un snapshot inicial o final del partido vía REST.
*   **Input:** URL Param: `id` (ID del Partido).
*   **Output:** `200` (OK: `{"id": "str", "league_id": "str (opt)", "type": "league|friendly", "status": "scheduled|in_progress|finished", "duration": "int", "match_time": "float", "home_club": {"id": "str", "name": "str", "avatar_url": "str", "score": "int"}, "away_club": {"id": "str", "name": "str", "avatar_url": "str", "score": "int"}}`) | `400` (Bad Request) | `401` (No autorizado) | `404` (No encontrado).

#### `GET /users/me/matches`
*   **Descripción:** Lista de partidos del usuario (jugados, programados o en curso).
*   **Input:** Query params: `?status=finished|scheduled|in_progress&page=int&pageSize=int`.
*   **Output:** `200` (OK: `[{"id": "str", "league_id": "str (opt)", "league_name": "str (opt)", "type": "league|friendly", "status": "finished|scheduled|in_progress", "opponent_club": {"id": "str", "name": "str", "avatar_url": "str"}, "result": {"user_score": "int", "opponent_score": "int"}, "match_time": "float (opt)"}, ...]`) | `400` (Bad Request) | `401` (No autorizado).
---

### Ranking Global

#### `GET /ranking/global`
*   **Descripción:** Obtiene el ranking global de clubes.
*   **Input:** Query params: `?q=str&page=int&pageSize=int`
*   **Output:** `200` (OK: `[{"position": "int", "club_id": "str", "name": "str", "avatar_url": "str", "points": "int", "is_user_club": "bool"}, ...]`) | `400` (Bad Request)

---

### Inbox

#### `GET /inbox`
*   **Descripción:** Lista de notificaciones del usuario (solicitudes de amistad e invitaciones a amistosos).
*   **Input:** Query params: `?status(opt)=pending|accepted|rejected&page(opt)=int&pageSize(opt)=int`
*   **Output:** `200` (OK: `{items: [{"id": "str", "type": "friend_request|friendly_invite", "sender": {"id": "str", "username": "str"}, "recipient": {"id": "str", "username": "str"}, "status": "pending|accepted|rejected|finished", "created_at": "str", match_id: str|null}, ...], total_pages:int`) | `400` (Bad Request) | `401` (No autorizado)

---

## API de WebSockets

Para evitar *polling*, el partido (visualización e interacción) se desarrolla sobre WebSockets.

**Endpoint de Conexión:** `wss://api.futbot.com/matches/{id}/ws/watch`
(Nota: Se validan cookies/tokens al realizar el handshake inicial).

### Estructura de Mensajes (Envelopes)
Toda la comunicación vía WebSocket se realiza intercambiando mensajes JSON. Para mantener el orden, se utiliza una estructura estándar:
* **Desde el Servidor**: Formato envelope con `"event"` (tipo de suceso) y `"data"` o parámetros al mismo nivel.
* **Desde el Cliente**: Formato plano enviando la clave `"action"` junto con los parámetros requeridos en la raíz del JSON.

### Flujo Servidor -> Cliente

El servidor envía mensajes en formato JSON con la estructura `{"event": "nombre_evento", ...}`:

- **`match_start`**: `{"event": "match_start", "data": {}}`
  Indica que el partido comenzó.
- **`tick_update`**: `{"event": "tick_update", "time": float, "score": {"home": int, "away": int}, "ball": [x, y], "players": {"bot_id": [x, y]}}`
  Actualización de simulación enviada varias veces por segundo.
- **`goal`**: `{"event": "goal", "scoring_team": "home|away", "new_score": {"home": int, "away": int}}`
  Evento emitido cuando se marca un gol.
- **`match_pause`**: `{"event": "match_pause", "reason": "PRIMER_COOLING_BREAK|ENTRETIEMPO|SEGUNDO_COOLING_BREAK"}`
  Evento emitido en pausas. Se aplican los cambios pendientes.
- **`match_resume`**: `{"event": "match_resume"}`
  Termina la pausa, se reanuda el juego.
- **`match_end`**: `{"event": "match_end"}`
  Finaliza el partido y se limpia el entorno de simulación.

### Flujo Cliente -> Servidor

El usuario interactúa enviando comandos durante el partido en vivo. Deben ser mensajes JSON:
- **`substitute_player`**: `{"action": "substitute_player", "team": "home|away", "out_id": "str", "in_id": "str", "in_data": {"pacss": {...}, "script": "str"}}`. Registra un cambio en la cola. *Restricciones:* Se efectúa en la siguiente pausa, máximo 1 por evento y máximo 3 por partido en total.
- **`change_behavior`**: `{"action": "change_behavior", "bot_id": "str", "new_script": "str"}`. Actualiza en memoria el script del jugador para que sea evaluado en el siguiente tick.

*(Cualquier espectador usa la misma conexión para recibir los eventos en tiempo real, pero los comandos de interacción serán rechazados en el controlador si no es participante)*.