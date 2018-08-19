Welcome to the tres-en-raya wiki!

Cuestiones sobre la implementación:
* En cada partida se puede poner un máximo de nueve fichas sobre el tablero.
* Siempre empieza un determinado tipo de ficha; de esta forma, es más sencillo controlar el próximo turno. En consecuencia, siempre empieza el primer jugador.
* Si el número de fichas puestas es 0 o par, siempre le tocará poner al primer jugador; en caso contrario, pondrá ficha el segundo jugador.

Ideas:
* Mirar la última ficha puesta en BBDD para controlar/saber, sin necesidad de lógica compleja, qué ficha pone el jugador (si en el momento de poner toca un O o una X).

Consideraciones a futuro:
* Persistencia de jugadores: que dos mismos jugadores puedan seguir jugando partidas.
* Histórico de partidas jugadas por un mismo jugador (depende del punto anterior).

Referencias (no ha sido necesario consultar ninguna de ellas por ahora):

* http://www.aprendeaprogramar.com/mod/forum/discuss.php?d=1306.
* https://github.com/taikahessu/tic-tac-toe-php.
* https://github.com/paulorbdev/Tic-tac-toe-php-
