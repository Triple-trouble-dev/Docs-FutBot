# Contrato de API - FutBot

Este documento especifica el contrato de la API. Se divide en tres partes principales:
1. **API REST (HTTP):** Gestión de usuarios, clubes, jugadores, comportamientos, primitivas, ligas y partidos.
2. **API de WebSockets:** Para la comunicación en tiempo real durante los partidos (visualización, cambios y cambio de comportamientos).
3. **API de Scripting (Primitivas Python):** Acciones y sensado disponibles para los bots.

## API REST (HTTP)
**Nota:** Las rutas protegidas (básicamente todo excepto iniciar sesión y registrarse) requieren inicio de sesión (Cookie/Token de sesión).

---

### Autenticación y Usuarios

#### `POST /users/signup`
*   **Descripción:** Crea la cuenta del usuario.
*   **Input:** `{"email": "str", "password": "str"}`
*   **Output:**
    *   `200`: Creó el usuario correctamente.
    *   `400`: El email ya está registrado.
    *   `401`: Datos inválidos o contraseña muy débil.

#### `POST /users/signin`
*   **Descripción:** Inicia sesión en un usuario.
*   **Input:** `{"email": "str", "password": "str"}`
*   **Output:**
    *   `200`: Inició sesión correctamente.
    *   `401`: Datos inválidos.
    *   `403`: Contraseña incorrecta.
    *   `404`: Usuario (email) no encontrado.

#### `POST /users/logout`
*   **Descripción:** Cierra la sesión del usuario.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: Sesión cerrada correctamente.
    *   `401`: No autorizado (no había sesión activa).

#### `PUT /users/password`
*   **Descripción:** Cambia la contraseña del usuario (requiere inicio de sesión).
*   **Input:** `{"current_password": "str", "new_password": "str"}`
*   **Output:**
    *   `200`: Cambió la contraseña correctamente.
    *   `400`: La contraseña nueva es igual a la anterior o no cumple requisitos.
    *   `401`: Datos inválidos.
    *   `403`: La contraseña actual (`current_password`) es incorrecta.

---

### Clubes

#### `POST /clubs`
*   **Descripción:** Crea el club asociado al usuario. (Suele incluir la información básica).
*   **Input:** `{"name": "str", "avatar_url": "str"}`
*   **Output:**
    *   `200`: Club creado correctamente.
    *   `400`: El usuario ya tiene un club o el nombre del club está en uso.
    *   `401`: No autorizado.

#### `GET /clubs`
*   **Descripción:** Lista/Busca clubes por nombre.
*   **Input:** Query param opcional: `?search=str`
*   **Output:**
    *   `200`: `[{"id": "str", "name": "str", "avatar_url": "str"}, ...]`
    *   `401`: No autorizado.

#### `GET /clubs/{id}`
*   **Descripción:** Información detallada de un club ajeno.
*   **Input:** Ninguno (el ID va en la URL)
*   **Output:**
    *   `200`: `{"name": "str", "avatar_url": "str", "stats": {...}, "recent_matches": [...]}`
    *   `401`: No autorizado.
    *   `404`: Club no encontrado.

#### `GET /users/self/club`
*   **Descripción:** Devuelve información detallada de mi propio club.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `{"name": "str", "avatar_url": "str", "stats": {...}, "players": [...], "upcoming_matches": [...]}`
    *   `401`: No autorizado.

#### `PUT /users/self/club`
*   **Descripción:** Modifica datos del club (nombre, logotipo).
*   **Input:** `{"name": "str", "avatar_url": "str"}`
*   **Output:**
    *   `200`: Club modificado correctamente.
    *   `400`: Nombre en uso o datos inválidos.
    *   `401`: No autorizado.

#### `PUT /users/self/club/lineup`
*   **Descripción:** Define la alineación predeterminada del club.
*   **Input:** `{"titulares": [{"player_id": "str", "position": "str"}...], "suplentes": ["id1", "id2", "id3"]}`
*   **Output:**
    *   `200`: Lineup actualizado correctamente.
    *   `400`: Faltan jugadores, el jugador no pertenece al club, o roles duplicados.
    *   `401`: No autorizado.

---

### Jugadores 

#### `POST /players`
*   **Descripción:** Crea un jugador. La suma PACSS debe ser 300.
*   **Input:** `{"name": "str", "number": "int", "power": "int", "agility": "int", "control": "int", "speed": "int", "strength": "int"}`
*   **Output:**
    *   `200`: Jugador creado.
    *   `400`: La suma de atributos no es 300, atributos fuera de rango (20-100), o nombre/número ya existe en el club.
    *   `401`: No autorizado.

#### `GET /players`
*   **Descripción:** Lista los jugadores del club propio.
*   **Input:** Query param opcional: `?search=str`
*   **Output:**
    *   `200`: `[{"id": "str", "name": "str", "number": "int"}, ...]`
    *   `401`: No autorizado.

#### `GET /players/{id}`
*   **Descripción:** Obtiene estadísticas completas de un jugador propio.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `{"name": "str", "number": "int", "pacss": {...}, "behavior_id": "str"}`
    *   `401`: No autorizado.
    *   `404`: Jugador no encontrado o no pertenece al usuario.

#### `DELETE /players/{id}`
*   **Descripción:** Elimina un jugador.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: Jugador eliminado correctamente.
    *   `400`: El jugador está en un lineup o en un partido en curso.
    *   `401`: No autorizado.
    *   `404`: Jugador no encontrado.


### Comportamientos

#### `POST /behaviors`
*   **Descripción:** Crea un nuevo comportamiento (script python).
*   **Input:** `{"name": "str", "code": "str"}`
*   **Output:**
    *   `200`: Comportamiento creado.
    *   `400`: Datos inválidos o nombre repetido.
    *   `401`: No autorizado.

#### `GET /behaviors`
*   **Descripción:** Lista todos los comportamientos creados por el usuario.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `[{"id": "str", "name": "str"}, ...]`
    *   `401`: No autorizado.

#### `PUT /behaviors/{id}`
*   **Descripción:** Edita el código python o el nombre de un comportamiento.
*   **Input:** `{"name": "str", "code": "str"}`
*   **Output:**
    *   `200`: Comportamiento modificado.
    *   `400`: Datos inválidos.
    *   `401`: No autorizado.
    *   `404`: Comportamiento no encontrado.

#### `PUT /players/{player_id}/behavior`
*   **Descripción:** Asigna un comportamiento por defecto a un jugador en el club.
*   **Input:** `{"behavior_id": "str"}`
*   **Output:**
    *   `200`: Comportamiento asignado al jugador.
    *   `401`: No autorizado.
    *   `404`: Jugador o comportamiento no encontrado.

---


### 1.5. Primitivas
Para obtener las primitivas en la documentacion

#### `GET /primitives`
*   **Descripción:** Lista las primitivas disponibles en el sistema.
*   **Input:** Query param opcional: `?search=str`
*   **Output:**
    *   `200`: `[{"id": "str", "name": "str", "description": "str"}, ...]`
    *   `401`: No autorizado.

#### `GET /primitives/{id}`
*   **Descripción:** Detalle de la primitiva, parámetros, retorno y un ejemplo de uso.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `{"name": "str", "description": "str", "params": [...], "returns": "str", "example": "str"}`
    *   `401`: No autorizado.
    *   `404`: Primitiva no encontrada.

---

### Ligas

#### `POST /leagues`
*   **Descripción:** Crea una liga.
*   **Input:** `{"name": "str", "max_teams": "int", "min_teams": "int", "match_duration": "int/float", "is_private": "bool", "password": "str (opcional)", "lineup": {...}}`
*   **Output:**
    *   `200`: Liga creada correctamente y club unido.
    *   `400`: Nombre en uso, o `max_teams` es menor a `min_teams`, o faltan datos.
    *   `401`: No autorizado.

#### `GET /leagues`
*   **Descripción:** Busca/Lista ligas disponibles para unirse.
*   **Input:** Query param opcional: `?search=str`
*   **Output:**
    *   `200`: `[{"id": "str", "name": "str", "status": "str"}, ...]`
    *   `401`: No autorizado.

#### `GET /leagues/{id}`
*   **Descripción:** Detalle de la liga.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: Información de la liga (cupos, inscriptos, estado, etc.).
    *   `401`: No autorizado.
    *   `404`: Liga no encontrada.

#### `POST /leagues/{id}/join`
*   **Descripción:** Unirse a la liga.
*   **Input:** `{"password": "str (opt)", "lineup": {...}}`
*   **Output:**
    *   `200`: Unido a la liga correctamente.
    *   `400`: La liga está llena o ya empezó.
    *   `401`: No autorizado / Contraseña incorrecta (si es privada).
    *   `404`: Liga no encontrada.

#### `POST /leagues/{id}/start`
*   **Descripción:** El anfitrión inicia la liga.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: Liga iniciada y partidos programados.
    *   `400`: No se cumple el mínimo de equipos inscritos o la liga ya comenzó.
    *   `401`: No autorizado (no sos el anfitrión).
    *   `404`: Liga no encontrada.

#### `DELETE /leagues/{id}`
*   **Descripción:** Elimina una liga (sólo anfitrión, si ya finalizó).
*   **Input:** Ninguno
*   **Output:**
    *   `200`: Liga eliminada.
    *   `400`: La liga no ha finalizado aún.
    *   `401`: No autorizado (no sos el anfitrión).
    *   `404`: Liga no encontrada.

#### `GET /leagues/{id}/standings`
*   **Descripción:** Devuelve la tabla de posiciones de la liga.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `[{"club_name": "str", "points": "int", ...}, ...]`
    *   `401`: No autorizado.
    *   `404`: Liga no encontrada.

#### `GET /leagues/{id}/fixtures`
*   **Descripción:** Devuelve los partidos programados/jugados.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `[{"match_id": "str", "home": "str", "away": "str", "status": "str"}, ...]`
    *   `400`: El fixture aún no está disponible (liga no empezó).
    *   `401`: No autorizado.
    *   `404`: Liga no encontrada.

#### `GET /users/self/leagues`
*   **Descripción:** Lista de ligas en las que participa el usuario logueado.
*   **Input:** Ninguno
*   **Output:**
    *   `200`: `[{"league_id": "str", "name": "str", "status": "str"}, ...]`
    *   `401`: No autorizado.

## API de WebSockets
Para evitar *polling*, el partido (visualización e interacción) se desarrolla sobre WebSockets.

**Endpoint de Conexión:** `wss://api.nombrepagina.edu/matches/{match_id}`

Se manda con el formato JSON de esta manera:

### 2.1 Flujo Servidor -> Cliente

- **`match_start`**: Indica que el partido comenzó.
- **`tick_update`**: Actualización enviada varias veces por segundo. Incluye:
  - Tiempo transcurrido del partido.
  - Marcador parcial (goles).
  - Posiciones de la pelota y arcos.
  - Lista de jugadores en cancha (posiciones, PACSS, club).
- **`match_pause`**: Evento emitido al llegar a un "Primer cooling break", "Medio tiempo" o "Segundo cooling break". Se aplican los cambios pendientes.
- **`match_resume`**: Termina la pausa, vuelve a rodar la pelota.
- **`match_end`**: Finaliza el partido, se envían resultados finales.


### 2.2 Flujo Cliente -> Servidor
El usuario interactúa enviando comandos durante el partido en vivo:
- **`substitute_player`**: `{"out_player_id": "str", "in_player_id": "str"}`. Registra el cambio. *Restricción:* Se efectúa en la siguiente pausa (cooling break/half time) y máximo 1 por evento.
- **`change_behavior`**: `{"player_id": "str", "behavior_id": "str"}`. Asigna dinámicamente un comportamiento distinto a uno de los jugadores en la cancha. Efectivo de inmediato (o en el siguiente tick).

*(La visualización de cualquier partido, propio o ajeno, usa la misma conexión para recibir `tick_update`, pero si es ajeno los mensajes C2S de sustitución serán ignorados).*

---

## API de Scripting (Primitivas Python para Bots)

La lógica de los jugadores se controla mediante comportamientos programados por el usuario. El servidor ejecuta la lógica en base a **Ticks**. En cada tick, el bot devuelve o encola la próxima acción/primitiva.

### Primitivas
* **`move(dx: float, dy: float) -> None`**
  Mueve al jugador en la dirección dada. La velocidad final dependerá del atributo `Speed`.
* **`shoot(dx: float, dy: float) -> None`**
  *(PRE: `has_ball() == True`)* Patea la pelota en la dirección dada. La fuerza depende de `Power`.
* **`leave_ball() -> None`**
  *(PRE: `has_ball() == True`)* Suelta la pelota.
* **`idle() -> None`**
  Acción por defecto si no hace nada. Equivale al tick de espera (*cooling*).

### Lectura de Entorno
* **`position(p: PlayerId) -> [float, float]`**
  Devuelve la posición actual `[x, y]` del jugador `p`.
* **`get_players_ids() -> List[PlayerId]`**
  Obtiene los IDs de todos los jugadores en cancha.
* **`on_team(p: PlayerId) -> bool`**
  Devuelve `True` si el jugador `p` pertenece a nuestro club.
* **`get_ball_position() -> [float, float]`**
  Devuelve la posición `[x, y]` de la pelota.
* **`has_ball(p: PlayerId) -> bool`**
  Devuelve `True` si el jugador `p` la tiene en su poder.
