# Contrato de API - FutBot

Este documento especifica el contrato de la API. Se divide en tres partes principales:
1. **API REST (HTTP):** Gestión de usuarios, clubes, jugadores, comportamientos, primitivas, ligas y partidos.
2. **API de WebSockets:** Para la comunicación en tiempo real durante los partidos (visualización, cambios y cambio de comportamientos).
3. **API de Scripting (Primitivas Python):** Acciones y sensado disponibles para los bots.

## API REST (HTTP)

### Autenticación y Usuarios
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| **POST** | `/users/signup` | Crea la cuenta del usuario. (Paso 1 del onboarding). Body: `{"email", "password"}`. |
| **POST** | `/users/signin` | Inicia sesión. Body: `{"email", "password"}`. |
| **POST** | `/users/logout` | Cierra sesión. |
| **PUT** | `/users/password` | Cambia la contraseña. Body: `{"current_password", "new_password"}`. |

### Clubes
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| **POST** | `/clubs` | Crea el club asociado al usuario (nombre, avatar). |
| **GET** | `/clubs` | Lista/Busca clubes por nombre. |
| **GET** | `/clubs/{id}` | Información detallada de un club (stats, últimos 10 partidos). |
| **GET** | `/users/self/club` | Devuelve información detallada de mi propio club. |
| **PUT** | `/users/self/club` | Modifica datos del club (nombre, logotipo). |
| **PUT** | `/users/self/club/lineup` | Define la alineación predeterminada (3 titulares con posicionamiento, 3 suplentes). |

### Jugadores (Personajes)
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| **POST** | `/players` | Crea un jugador. Body: `{"name", "number", "power", "agility", "control", "speed", "strength"}`. La suma PACSS debe ser 300. |
| **GET** | `/players` | Lista los jugadores del club propio (con filtro de búsqueda). |
| **GET** | `/players/{id}` | Obtiene estadísticas y el comportamiento actual asignado del jugador. |
| **DELETE**| `/players/{id}` | Elimina un jugador (si no está en lineup ni en liga en curso). |

## API de WebSockets (Durante el Partido)

## API de Scripting (Primitivas Python para Bots)
La lógica de los jugadores se controla mediante comportamientos programados por el usuario. El servidor ejecuta la lógica en base a **Ticks**. En cada tick, el bot devuelve o encola la próxima acción/primitiva.
