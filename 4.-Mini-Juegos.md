<div align="center">
<h2>Login</h2>
</div>

### Descripción:
Pantalla para que el usuario haga login o se registre en el juego. Recoge los datos introducidos, los envía a una api donde se manejan y validan los datos enviados.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/33afeb89-9085-473c-ab8c-1fc476df9f6c" alt="Login" width="700"/>
</div>

### Componentes:

- **Input Username**: Campo para introducir el nombre de usuario.
- **Input Password**: Campo para introducir la contraseña.
- **Botón Login**: Botón para hacer el login

***

<div align="center">
<h2>Main Menu</h2>
</div>

### Descripción:
Pantalla principal para la selección de minijuegos.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/5d40ac0c-ed2a-4ce0-bf00-dc5da35b7a98" alt="Main Menu" width="700"/>
</div>

### Componentes:

- **Botones**: Se presentan tres botones: uno para abrir el panel de juegos, otro para acceder al menú de opciones y otro para salir del juego.

- **Panel de Juego**: Panel que muestra un conjunto de cuatro juegos con un botón en la parte superior derecha para pasar a una segunda página que contiene otros dos juegos. Esta segunda página también tiene un botón en la parte superior izquierda para volver a la primera página.

- **Menú de Opciones**: Menú genérico de opciones presente en los distintos minijuegos. Consta de los siguientes elementos:
  - **Panel de Opciones**: Marco que engloba las distintas configuraciones del juego.
  - **Botón de Salir**: Botón en la parte superior izquierda para cerrar el menú de opciones.
  - **Opciones**:
    1. **Volumen**: Barra deslizante para ajustar el volumen del juego. Al mínimo, aparece una imagen de silencio.
    2. **Pantalla Completa**: Casilla de verificación para alternar el modo de pantalla completa.
    3. **Gráficos**: Menú desplegable con opciones de calidad gráfica: `Low`, `Medium`, `High`, `Ultra`.

***

<div align="center">
<h2>Profile</h2>
</div>

### Descripción:
Pantalla para visualizar tu perfil de jugador, buscar otros jugadores y cambiar de cuenta.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/473c2fe2-b375-49e0-9f03-8a4d10e00c5d" alt="Main Menu" width="700"/>
</div>

- **Panel de usuario**: Panel donde aparecen datos de del usuario como su foto de perfil, el nombre y su nivel.
- **Barra de búsqueda**: Barra para buscar usuarios.
- **Botón para cambiar de cuenta**: Botón que te lleva a la pantalla de login para cambiar de cuenta.
- **Botón para salir**: Botón para ir al menú principal.

***

<div align="center">
<h2>Pong Glow</h2>
</div>

### Descripción:
Pong Glow es una versión moderna del clásico juego de ping-pong, con un estilo visual de neón. La pelota rebota entre las raquetas de dos jugadores hasta que uno falla, permitiendo que el otro gane un punto. El primer jugador en alcanzar 3 puntos gana la partida.

### Escenas:

- **Pong Main Menu**: Pantalla principal con dos botones: uno para iniciar el juego y otro para regresar a la selección de minijuegos.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/e0f2f474-fbcc-4da1-a9f3-014a7786f46f" alt="Main Menu" width="400"/>
</div>

- **Pong Game**: Pantalla de juego con el tablero, las raquetas y la pelota. Incluye un contador de puntos para cada jugador.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/9d47b9c4-8d48-4d2b-960a-0fd90449ae2f" alt="Game" width="400"/>
</div>

- **Pong Game Over**: Pantalla de fin del juego con dos botones: uno para reiniciar la partida y otro para volver al menú principal.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/4104a798-ff57-4ea2-bcd6-a8ccb1389c1d" alt="Game Over" width="400"/>
</div>

***

<div align="center">
<h2>Flappy Bird</h2>
</div>

### Descripción:
Flappy Bird es un juego donde el jugador controla a un pájaro que debe volar entre tuberías sin chocar con ellas. La partida termina cuando el pájaro colisiona con una tubería. Al morir, el juego se reinicia.

### Escenas:
- **Flappy Bird Game**: Pantalla de juego con los siguientes elementos:

     <div align="center">
       <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/c25b66d1-8a39-48f4-814a-e23c5ae522de" alt="Game" width="400"/>
     </div>

    - **Menú Principal**: Menú con un botón para iniciar el juego.

    - **Panel Game Over**: Panel de muerte, con un botón para iniciar el juego otra vez.

    - **Botones**: Botones en la esquina superior izquierda para salir a la selección de minijuegos y para abrir los ajustes.

***

<div align="center">
<h2>SnowBall War</h2>
</div>

### Descripción:
SnowBall War es un juego para dos jugadores donde cada uno aparece en una esquina de la pantalla y debe lanzar bolas de nieve para derrotar al otro. Cada jugador tiene un número limitado de vidas representadas por bastones de caramelo. Incluye dos mapas diferentes para jugar con amigos o familiares.

### Escenas:
- **SnowBall War Main Menu**: Menú principal del juego con los siguientes elementos:
   - **Botones de Niveles**: Dos botones para elegir entre el nivel 1 y el nivel 2. El objetivo es el mismo, pero el mapa cambia.
   - **Botón para Salir**: Botón para regresar a la selección de minijuegos.
   - **Botón para Abrir el Menú de Ajustes**

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/e33de89e-1d7a-468b-a255-feec71724f73" alt="Main Menu" width="400"/>
</div>

- **SnowBall War Level 1 | SnowBall War Level 2**: Pantalla de juego con los siguientes componentes:
   - **Vidas**: Las vidas de cada jugador están representadas por bastones de caramelo en las esquinas superiores.
   - **Menú de Fin de Juego**: Panel que se activa cuando uno de los jugadores gana. Tiene dos botones: uno para reiniciar el nivel y otro para regresar al menú principal.

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/f4f89352-9587-4b11-919d-814447d9e8c9" alt="Level 1" width="400"/>
</div>

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/4004a201-079b-4a6b-adb7-e4edd3344d9a" alt="Level 2" width="400"/>
</div>

***

<div align="center">
<h2>Jimmy vs Covid</h2>
</div>

### Descripción:
En Jimmy vs Covid, el jugador controla a un superviviente montado en una jeringuilla espacial, cuyo objetivo es escapar del planeta evitando los virus.

### Escenas:
- **Jimmy vs Covid Main Menu**: Menú principal con los siguientes elementos:
    - **Botón para Jugar**: Botón que redirige a la escena de juego.
    - **Botón para Salir del Juego**: Botón para regresar a la selección de minijuegos.
    - **Botón para Abrir el Menú de Opciones**

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/a4d66080-6d71-45fc-9ed2-f9035de67929" alt="Main Menu" width="400"/>
</div>

- **Jimmy vs Covid Game**: Pantalla de juego con los siguientes componentes:
    - **Contador**: Contador que representa los puntos acumulados, aumentando uno cada segundo.
    - **Menú de Muerte**: Panel que se activa al morir, con dos botones: uno para reiniciar el juego y otro para regresar al menú principal.

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/abb57716-a1e8-4e00-b5ce-a5ebab6f049c" alt="Level 2" width="400"/>
</div>

***

<div align="center">
<h2>Space Invaders</h2>
</div>

### Descripción:
Space Invaders es un juego donde el jugador controla una nave espacial y debe eliminar a todos los invasores que se dirigen a la Tierra. Al final, el jugador debe derrotar a la nave del líder invasor. El juego se reinicia cuando el jugador muere o gana la partida.

### Escenas:
- **Space Invaders Game**: Pantalla de juego con los siguientes elementos:

    <div align="center">
       <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/0aca213e-5333-4101-a8e4-228296bb1868" alt="Level 2" width="400"/>
    </div>

   - **Menú Principal**: Panel con un botón para iniciar el juego.
   - **Botones**: En la parte superior derecha, hay dos botones: uno para salir del juego y otro para abrir el menú de opciones. En la parte derecha, hay un botón para pausar el juego.
   - **Panel de Pausa**: Panel que se activa al pausar el juego, con un botón para continuar.

***

<div align="center">
<h2>Foxy Bros</h2>
</div>

### Descripción:
Foxy Bros es un juego al estilo de Mario Bros, con distintos objetivos según el nivel: llegar al final del mapa, recolectar todas las cerezas, eliminar a todos los enemigos o llegar al final del mapa contra el reloj.

### Escenas:

> Todas las escenas tienen una representación de las vidas del personaje en la esquina superior izquierda. Según el modo de juego, en la esquina superior derecha se muestra el objetivo: cantidad de cerezas restantes, enemigos por derrotar o tiempo disponible para llegar al final. También incluyen un menú de muerte o de fin del juego, con dos botones: uno para reiniciar el nivel y otro para regresar al menú principal.

- **Foxy Bros Main Menu**: Menú principal con los siguientes componentes:

     <div align="center">
        <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/aa2826de-795f-4523-99da-bf299840c256" alt="Main Menu" width="400"/>
     </div>

   - **Botones de Niveles**: Cuatro botones que redirigen a cada uno de los distintos niveles.
   - **Botón de Salir y de Ajustes**: En las esquinas superiores hay dos botones: uno para salir a la selección de minijuegos y otro para abrir el menú de opciones.

- **Level 1 Foxy Bros**: Escena de juego cuyo objetivo es llegar al final del mapa sin perder todas las vidas.

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/4e6f80bf-e5ea-4b3b-9492-cfc9114ce329" alt="Level 1" width="400"/>
</div>

- **Coins Level 1 Foxy Bros**: Escena de juego cuyo objetivo es recolectar todas las cerezas sin perder las vidas disponibles.

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/2637bdbe-285b-4d4d-a8f9-93498fa85875" alt="Level 2" width="400"/>
</div>

- **Enemies Level 1 Foxy Bros**: Escena de juego cuyo objetivo es eliminar a todos los enemigos del mapa sin perder todas las vidas.

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/c4ef06da-8594-4952-b5f9-f54cdbcddcb8" alt="Level 3" width="400"/>
</div>

- **Times Level 1 Foxy Bros**: Escena de juego cuyo objetivo es llegar al final del mapa dentro del límite de tiempo.

<div align="center">
   <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/11d89d10-1462-434c-bad4-68319c192b46" alt="Level 4" width="400"/>
</div>
