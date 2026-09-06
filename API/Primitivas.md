# API de Scripting (Primitivas Python para Bots)

La lógica de los jugadores se controla mediante comportamientos programados por el usuario en Python. Estas funciones constituyen la **API de Scripting** provista directamente dentro del entorno de ejecución de los bots. No requieren endpoints REST, ya que no son recursos gestionados sino funciones nativas que interactúan directamente con el motor del simulador. 

El servidor ejecuta la lógica en base a **Ticks**. En cada tick, el bot procesa el entorno utilizando las funciones de lectura, y devuelve o encola la próxima acción/primitiva a ejecutar.

## Primitivas de Acción

* **`move(dx: float, dy: float) -> None`**
  Mueve al jugador en la dirección dada mediante un vector de desplazamiento `(dx, dy)`. La velocidad final a la que se mueve el jugador dependerá internamente de su atributo físico `Speed`.
  
* **`shoot(dx: float, dy: float) -> None`**
  *(Precondición: `has_ball() == True`)* 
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
