## Main Menu

### Descripción:
Pantalla de selección de mini juegos.

### Componentes:

- **Botones**: Se muestran tres botones distintos, uno para abrir el panel de juegos, otro para el menú de opciones y otro para salir del juego.
- **Panel de Juego**: Panel que muestra un marco con cuatro juegos y que en la parte superior izquierda tiene un botón para pasar de pagina con otros dos juegos. Esta segunda página tiene en el lado superior izquierdo un botón para volver a la página uno.
- **Menú de Opciones**: Este es un menú de opciones genérico, que se encuentra en los distintos mini juegos implementados. Este consta de los siguientes elementos:
  - **Panel de Opciones**: Marco que engloba las distintas opciones que tiene el juego.
  - **Botón de salir**: En la parte superior izquierda se encuentra un botón para cerrar el menú de opciones.
  - **Opciones**:
     1. **Volumen**: Barra que ajusta el volumen del juego. Cuando esta se pone al mínimo aparece una imagen de mute.
     2. **Pantalla Completa**: Casilla que al marcar indica si quiere maximizar la pantalla del juego.
     3. **Gráficos**: Menú desplegable que muestra las distintas opciones de gráficos para el juego. Las distintas opciones son `Low`, `Medium`, `High`, `Ultra`

***

## Pong Glow

### Descripción:
Pong es un juego clásico que simula un partido de ping-pong digital de neón. La pelota rebota entre las raquetas de dos jugadores hasta que uno de ellos falla, permitiendo que el otro gane un punto. El primer jugador en alcanzar 3 puntos gana la partida.

### Escenas:

- **Pong Main Menu**: Escena que consta de una pantalla de menú principal con dos botones, uno para empezar a jugar y otro para salir a la pantalla de elección de mini juegos.
- **Pong Game**: Escena en la que se encuentra el tablero con las raquetas y la pelota. En la pantalla también se puede ver un contador de puntos para jugador.
- **Pong Game Over**: Escena en la que muestra un menú de fin del juego con dos botones, uno para reiniar la partida y otro para salir al menu principal.

***

## Flappy Bird

### Descripción:
Flappy Bird es un juego donde el jugador controla a un pájaro que debe volar entre tuberías sin chocar con ellas. La partida termina cuando el pájaro choca con una tubería. Cuando este muere el juego se reiniciará.

### Escenas:
- **Flappy Bird Game**: Escena que consta de los siguientes elementos:
    - **Menú Principal**: Menú que tiene un botón para iniciar el juego.
    - **Botones**: Botones que se encuentran en la esquina superior izquierda para salir a la pantalla de selección de minijuegos y para abrir los ajustes.

***

## SnowBall War

### Descripción:
SnowBall War es un juego para dos jugadores donde cada uno aparece en una esquina de la pantalla y debe lanzar bolas de nieve para acabar con el otro. Cada jugador tiene un número limitado de vidas (bastones de caramelo). Este juego tiene dos mapas distintos para divertirte con tus amigos o familiares.

### Escenas:
 - **SnowBall War Main Menu**: Escena donde se muestra el menú principal del juego. Consta de los siguientes elemento:
   - **Botones de niveles**: Dos botones para elegir entre el nivel 1 o el nivel 2. El objetivo de los niveles es el mismo solo que el mapa cambia.
   - **Botón para salir**: Botón que te lleva a la pantalla de selección de mini juegos.
   - **Botón para abrir el menú de ajustes**
- **SnowBall War Level 1 | SnowBall War Level 2**: Pantalla de juego que consta de los siguientes componentes:
   - **Vidas**: En cada esquina superior se encuentran representadas las vidas del jugador con bastoncillos de caramelos.
   - **Menú de Fin de Juego**: Panel que se activa cuando uno de los dos jugadores gana. Tiene dos botones, uno para reiniciar el nivel y otro para salir al menú principal del juego.

***

## Jimmy vs Covid

### Descripción:
En Jimmy vs Covid, el jugador controla a un superviviente montado en una jeringuilla espacial. El objetivo es escapar del planeta evitando los virus que intentan infectarlo.

### Escenas:
 - **Jimmy vs Covid Main Menu**: Escena de menú principal que consta de los siguientes elementos:
    - **Botón para jugar**: Este botón te redirige a la escena de juego.
    - **Botón para salir del juego**: Este botón te envía a la pantalla de selección de mini juegos.
    - **Botón para abrir el menú de Opciones**
- **Jimmy vs Covid Game**: Escena de juego que consta de los siguientes componentes:
    - **Contador**: Este contador representa los puntos que llevas en la partida, va sumando de uno en uno cada segundo.
    -** Menú de muerte**: Panel que se activa al morir y consta de dos botones, uno para reiniciar el juego y otro para salir al menú principal del juego.

***

## Space Invaders

### Descripción:
Space Invaders es un juego donde el jugador controla una nave espacial y debe eliminar a todos los invasores que se dirigen a la Tierra. Al final, el jugador debe derrotar a la nave del líder invasor. Si el jugador muere o gana la partida el juego se reinicia.

### Escenas:
- **Space Invaders Game**: Esta escena consta de los siguientes elementos:
   - **Menu principal**: Panel que tiene un botón para iniciar el juego.
   - **Botones**: En la parte superio encuentras dos botones a la derecha, uno para salir del juego y otro para abrir el menú de opciones. En la parte derecha hay uno para pausar el juego.
   - **Panel de Pausa**: Panel que se activa al pausar el juego y que tiene un boton para continuar.

## Foxy Bros

### Descripción:
Foxy Bros es un juego al estilo de Mario Bros. El objetivo varía según el nivel: llegar al final del mapa, recolectar todas las cerezas, eliminar a todos los enemigos o llegar al final del mapa en un contrarreloj.

### Escenas:

> Todas las escenas tienen una representación de las vidas del personaje en la esquina superior izquierda, y según el modo de juego en la esquina superior derecha podrás encontrar el objetivo, ya sea la cantidad de cerezas que quedan por recoger, enemigos por matar o tiempo disponible para llegar al final. También tienen un menú tanto de muerte como de fin del juego si consigues el objetivo, con dos botones, uno para reiniciar el nivel y otro para salir al menú principal del juego.

- **Foxy Bros Main Menu**: Menú principal que consta de los siguientes componentes:
   - **Botones de niveles**: Cuatro botones que te enviarán a cada uno de los distintos niveles.
   - **Botón de salir y de ajustes**: En la esquina superior izquierda encontrarás dos botones, uno para salir  la pantalla de selección de mini juegos y otro para abrir el menú de opciones.
- **Level 1 Foxy Bros**: Escena de juego cuyo objetivo es llegar al final del mapa sin perder todas las vidas.
- **Coins Level 1 Foxy Bros**: Escena de juego cuyo objetivo consiste en recoger todas las cerezas sin perder las vidas disponibles.
- **Enemies Level 1 Foxy Bros**: Escena de juego cuyo objetivo es matar a todos los enemigos del mapa sin perder todas las vidas.
- **Times Level 1 Foxy Bros**: Escena de juego cuyo objetivo s llegar al final de mapa con un limite de tiempo.