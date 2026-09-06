# API de Scripting (Primitivas Python para Bots)

La lógica de los jugadores se controla mediante comportamientos programados por el usuario en Python. Estas funciones constituyen la **API de Scripting** provista directamente dentro del entorno de ejecución de los bots. 

El servidor ejecuta la lógica en base a **Ticks**. Un tick representa una unidad de tiempo en la simulación. 

Durante cada tick, el motor evalúa **un único comportamiento** (script) por jugador. Sin embargo, dentro de ese mismo tick, el comportamiento puede estar compuesto por la invocación de **múltiples primitivas** (tanto de lectura como de acción). Dado que las primitivas se procesan de forma instantánea, el script puede encadenar varias acciones secuencialmente antes de que finalice el tick actual.

## Primitivas de Acción

> **Nota sobre concurrencia:** Dado que las primitivas son instantáneas dentro del tick, puedes encadenar lógicamente múltiples acciones (por ejemplo, calcular una coordenada, invocar `move()` hacia ella, y si se cumple la condición, invocar `shoot()` inmediatamente después). El motor procesará la lista de primitivas invocadas en el orden en que el script las ejecutó durante ese tick.

* **`move(dx: float, dy: float) -> None`**
  Mueve al jugador en la dirección dada mediante un vector de desplazamiento `(dx, dy)`. La velocidad final a la que se mueve el jugador dependerá internamente de su atributo físico `Speed`.
  
* **`shoot(dx: float, dy: float) -> None`**
  *(Precondición: `has_ball()`)* 
  Patea la pelota en la dirección dada por el vector `(dx, dy)`. La fuerza y velocidad de la pelota dependerá del atributo `Power` del jugador.

## Primitivas de Lectura (Getters)

* **`position(p: PlayerId) -> [float, float]`**
  Devuelve la posición actual `[x, y]` del jugador con el ID `p` dentro de la cancha.

* **`get_players_ids() -> List[PlayerId]`**
  Obtiene los IDs de todos los jugadores que se encuentran actualmente en la cancha (tanto propios como rivales).

* **`on_team(p: PlayerId) -> bool`**
  Devuelve `True` si el jugador `p` pertenece a nuestro club (es nuestro compañero), o `False` si pertenece al club rival.

* **`get_ball_position() -> [float, float]`**
  Devuelve la posición exacta `[x, y]` en la que se encuentra la pelota en el tick actual.

* **`has_ball(p: PlayerId) -> bool`**
  Devuelve `True` si el jugador `p` tiene la posesión de la pelota en su poder.

* **`get_goal_position(own_goal: bool) -> [float, float]`**
  Devuelve la posición central `[x, y]` del arco. 
  * Si `own_goal` es `True`, devuelve la posición del arco propio (que debemos defender).
  * Si `own_goal` es `False`, devuelve la posición del arco rival (en el que debemos anotar).

* **`get_match_time() -> float`**
  Devuelve el tiempo actual del partido (ej. en minutos o segundos de simulación) para toma de decisiones temporales.
