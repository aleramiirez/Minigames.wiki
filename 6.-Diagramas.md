<div align="center">
 <h2>Tecnología</h2>
</div>

> Los diagramas estan realizados con una herramienta llamada `PlantUML`. En esta herramientas eliges un tipo de diagrama introduces el codigo en lenguaje PlantUML y te autogenera el diagrama

<div align="center">
 <h2>Diagrama de Casos de Uso</h2>
</div>

El siguiente diagrama de casos de uso describe la interacción entre un usuario y el sistema de una pantalla de minijuegos. Este diagrama proporciona una visión general de las funcionalidades principales disponibles para el usuario y cómo estas funcionalidades están relacionadas entre sí.

### Descripcion de los Elementos del Diagrama

#### 1. Actor:
- **Usuario (U)**: Representa al jugador que interactúa con la pantalla de minijuegos.

#### 2. Casos de Uso:
- **Seleccionar Mini Juego (Select)**: El usuario puede seleccionar un minijuego de una lista disponible.
- **Jugar Mini Juego (Play)**: Una vez seleccionado, el

#### 3. Relaciones:
- **Usuario → Seleccionar Mini Juego**: El usuario selecciona un minijuego.
- **Usuario → Configurar Opciones**: El usuario configura las opciones del juego.
- **Usuario → Salir del Juego**: El usuario puede salir del juego en cualquier momento.
- **Seleccionar Mini Juego → Jugar Mini Juego**: Después de seleccionar un minijuego, el usuario puede iniciarlo.
- **Seleccionar Mini Juego → Configurar Opciones**: El usuario puede ajustar las opciones del juego antes de iniciarlo.
- **Jugar Mini Juego → Salir del Juego**: El usuario puede abandonar el juego y regresar a la pantalla principal o cerrar la aplicación.
- **Configurar Opciones → Salir del Juego**: El usuario aplica la configuración y puede optar por salir del juego o regresar a la pantalla principal.

### Funcionalidad General
Este diagrama ilustra cómo un usuario puede interactuar con la pantalla de minijuegos, detallando las acciones principales que puede realizar, como seleccionar y jugar minijuegos, configurar opciones y salir del juego. Además, muestra las relaciones entre estas acciones, proporcionando una visión clara del flujo de uso del sistema.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/e31b1e9c-8ecd-48cb-a61d-dfeef2847cea" alt="Proyecto" height="300" width="1000"/>
</div>

### Codigo:
``` PlantUML
@startuml
left to right direction
actor Usuario as U
rectangle "Pantalla de Minijuegos" {
  usecase "Seleccionar Mini Juego" as Select
  usecase "Jugar Mini Juego" as Play
  usecase "Configurar Opciones" as Configure
  usecase "Salir del Juego" as Exit

  U --> Select : Selecciona Mini Juego
  U --> Configure : Configura Opciones
  U --> Exit : Sale del Juego

  Select --> Play : Inicia Juego Seleccionado
  Select --> Configure : Ajusta Opciones
  Play --> Exit : Abandona Juego
  Configure --> Exit : Aplica Configuración y Salir
}
@enduml
```

***

<div align="center">
 <h2>Diagrama de Clases</h2>
</div>

### Descipción de los Elementos del Diagrama

- **MainMenu**: Representa el menú principal del juego de minijuegos. Esta clase tiene relaciones con todas las clases de menú de juegos individuales y también con las clases de juego real de cada minijuego. Esto indica que el menú principal puede acceder a todas las opciones de juego.
- **MenuPongGlow**: Es el menú específico para el juego `Pong Glow`. Tiene una relación de composición con las clases `GamePongGlow` y `GameOverPongGlow`, lo que significa que el menú `Pong Glow` contiene instancias de estas clases de juego y pantalla de fin de juego.
- **GamePongGlow**: Es la pantalla de juego real de `Pong Glow`. No tiene relaciones directas con otras clases en este diagrama, pero se muestra que pertenece al menú `Pong Glow` a través de la composición.
- **GameOverPongGlow**: Es la pantalla que aparece cuando el juego `Pong Glow` termina. Al igual que `GamePongGlow`, está compuesto por el menú `Pong Glow`.
- **GameFlappyBird**: Similar a `GamePongGlow`, pero para el juego `Flappy Bird`. No tiene relaciones directas con otras clases en este diagrama.
- **MenuSnowBallWar**: Menú específico para el juego `SnowBall War`. Tiene relaciones de composición con las clases `GameSnowBallWarLevel1` y - `GameSnowBallWarLevel2`, lo que indica que este menú contiene instancias de los diferentes niveles de juego.
- **GameSnowBallWarLevel1 y GameSnowBallWarLevel2**: Representan diferentes niveles del juego `SnowBall War`. Pertenecen al menú `SnowBall War` y no tienen relaciones directas con otras clases en este diagrama.
- **MenuJimmyVsCovid y GameJimmyVsCovid**: Menú y pantalla de juego para el juego `Jimmy vs Covid`. No tienen relaciones directas con otras clases en este diagrama.
- GameSpaceInvaders: Pantalla de juego para el juego `Space Invaders`. No tiene relaciones directas con otras clases en este diagrama.
- **MenuFoxyBros**: Menú principal para el juego `Foxy Bros`. Tiene relaciones de composición con las clases de los diferentes niveles de juego (`Level1FoxyBros`, `CoinsLevel1FoxyBros`, `EnemiesLevel1FoxyBros` y `TimeLevel1FoxyBros`), lo que indica que este menú contiene instancias de estos niveles.
- **Level1FoxyBros, CoinsLevel1FoxyBros, EnemiesLevel1FoxyBros y TimeLevel1FoxyBros**: Representan diferentes niveles del juego `Foxy Bros`. Pertenecen al menú `Foxy Bros` y no tienen relaciones directas con otras clases en este diagrama.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/32286276-e82a-4138-8ab5-aad466097527" alt="Proyecto" height="400" width="1300"/>
</div>

### Codigo:
``` PlantUML
@startuml
class MainMenu {
    - Game Panel
    - Game Buttons
    - Exit Button
    - Setting Button
    + Setting Panel
}

class MenuPongGlow {
    - Panel Menu
    - Play Button
    - Exit Button
    - Setting Button
    + Menu de Opciones
}

class GamePongGlow {
    - Tablero Pong
}

class GameOverPongGlow {
    - Game Over Panel
    - Restart Button
    - Menu Button
}

MenuPongGlow--* GamePongGlow
MenuPongGlow--* GameOverPongGlow

class GameFlappyBird{
    - Panel Menu
    - Play Button
    - Exit Button
    - Setting Button
    + Menu de Opciones
}

class MenuSnowBallWar{
    - Level 1 Button
    - Level 2 Button
    - Exit Button
    - Setting Button
    + Menu de Opciones
}

class GameSnowBallWarLevel1{
    - Game Over Panel
    - Restart Button
    - Menu Button
}

class GameSnowBallWarLevel2{
    - Game Over Panel
    - Restart Button
    - Menu Button
}

MenuSnowBallWar--* GameSnowBallWarLevel1
MenuSnowBallWar--* GameSnowBallWarLevel2

class MenuJimmyVsCovid{
    - Menu Panel
    - Play Button
    - Setting Button
    - Exit Button
    + Menu de Opciones
}

class GameJimmyVsCovid{
    - Game Over Panel
    - Restart Button
    - Menu Button
}

MenuJimmyVsCovid --* GameJimmyVsCovid

class GameSpaceInvaders{
    - Menu Panel
    - Pause Panel
    - Play Button
    - Exit Button
    - Setting Button
    + Menu de Opciones
}

class MenuFoxyBros{
    - Menu Panel
    - Level 1 Button
    - Level 2 Button
    - Level 3 Button
    - Level 4 Button
    - Exit Button
    - Setting Button
    + Menu de Opciones
}

class Level1FoxyBros{
    - Game Over | Finished Level Panel
    - Restart Button
    - Menu Button
}

class CoinsLevel1FoxyBros{
    - Game Over | Finished Level Panel
    - Restart Button
    - Menu Button
}

class EnemiesLevel1FoxyBros{
    - Game Over | Finished Level Panel
    - Restart Button
    - Menu Button
}

class TimeLevel1FoxyBros{
    - Game Over | Finished Level Panel
    - Restart Button
    - Menu Button
}

MenuFoxyBros --* Level1FoxyBros
MenuFoxyBros --* CoinsLevel1FoxyBros
MenuFoxyBros --* EnemiesLevel1FoxyBros
MenuFoxyBros --* TimeLevel1FoxyBros

MainMenu --* MenuPongGlow
MainMenu --* GameFlappyBird
MainMenu --* MenuSnowBallWar
MainMenu --* MenuJimmyVsCovid
MainMenu --* GameSpaceInvaders
MainMenu --* MenuFoxyBros

@enduml
```
***

<div align="center">
 <h2>Diagrama Entidad-Relación</h2>
</div>

### Descripción de los Ementos del Diagrama

- **Usuario**: Representa a los usuarios del sistema. Tiene un atributo llamado `Nombre`, lo que indica que cada usuario tiene un nombre asociado.
- **Pantalla de Minijuegos**: Es una entidad que representa la pantalla principal de los minijuegos. Tiene cuatro atributos: `Seleccionar Mini Juego`, `Jugar Mini Juego`, `Configurar Opciones` y `Salir del Juego`. Estos atributos indican las acciones que un usuario puede realizar en la pantalla de minijuegos.
- **Mini Juego**: Es una entidad que representa un juego dentro del sistema de minijuegos. Tiene cuatro atributos: `Jugar Mini Juego`, `Reiniciar Mini Juego`, `Configurar Opciones` y `Salir del Juego`. Estos atributos indican las acciones que un usuario puede realizar dentro de un juego específico.
- **Opciones**: Representa las opciones de configuración disponibles en el sistema de minijuegos. Tiene tres atributos: `Volumen`, `Pantalla Completa` y `Gráficos`. Estos atributos representan las configuraciones que un usuario puede ajustar.

Las relaciones entre las entidades son las siguientes:

- **Usuario utiliza Pantalla de Minijuegos**: Indica que un usuario interactúa con la pantalla de minijuegos.
- **Pantalla de Minijuegos contiene Mini Juego**: Indica que la pantalla de minijuegos puede contener múltiples minijuegos.
- **Pantalla de Minijuegos configura Opciones**: Indica que desde la pantalla de minijuegos se pueden configurar las opciones del sistema.
- **Mini Juego configura Opciones**: Indica que desde un minijuego específico también se pueden configurar las opciones del sistema.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/13b75552-90ee-40d4-8d30-32c66730efe2" alt="Proyecto" height="300" width="1000"/>
</div>

### Código:

``` PlantUML
@startuml
left to right direction

entity "Usuario" as usuario {
    * Nombre
}

entity "Pantalla de Minijuegos" as pantalla_minijuegos {
    * Seleccionar Mini Juego
    * Jugar Mini Juego
    * Configurar Opciones
    * Salir del Juego
}

entity "Mini Juego" as minijuego {
    * Jugar Mini Juego
    * Reiniciar Mini Juego
    * Configurar Opciones
    * Salir del Juego
}

entity "Opciones" as opciones {
    * Volumen
    * Pantalla Completa
    * Gráficos
}

usuario -- pantalla_minijuegos : Utiliza
pantalla_minijuegos -- minijuego : Contiene
pantalla_minijuegos -- opciones : Configura
minijuego -- opciones : Configura
@enduml
```

***

<div align="center">
 <h2>Diagrama de Componentes</h2>
</div>

### Descripción de los Elementos del Diagrama

- **Paquete `Usuario`**: Contiene la interfaz de usuario del sistema.
   - **Interfaz de Usuario**: Representa la interfaz gráfica con la que interactúa el usuario.
- **Paquete `Pantalla de Minijuegos`**: Contiene los elementos relacionados con la pantalla principal de los minijuegos.
   - **Panel de Juegos**: Es el panel principal que muestra los juegos disponibles.
   - **Botón de Selección**: Permite al usuario seleccionar un juego.
   - **Botón de Opciones**: Abre el menú de opciones.
   - **Botón de Salida**: Permite al usuario salir del sistema de minijuegos.
- **Paquete `Mini Juego`**: Contiene los elementos relacionados con los minijuegos individuales.
   - **Escena de Juego**: Representa la escena de juego específica de cada minijuego.
   - **Escena de Fin de Juego**: Muestra la escena de fin de juego cuando se completa o se pierde un minijuego.
   - **Menú de Opciones**: Es el menú de opciones específico de cada minijuego.
- **Paquete `Opciones`**: Contiene los elementos relacionados con las opciones de configuración del sistema.
   - **Panel de Opciones**: Es el panel que muestra las diferentes opciones de configuración.
   - **Control de Volumen**: Permite ajustar el volumen del juego.
   - **Configuración de Pantalla**: Permite configurar la pantalla del juego.
   - **Configuración de Gráficos**: Permite ajustar la calidad gráfica del juego.

Las flechas indican las relaciones entre los diferentes elementos:

- Desde la `Interfaz de Usuario` se accede al `Panel de Juegos`, `Botón de Opciones` y `Botón de Salida`.
- El `Panel de Juegos` y el `Botón de Selección` están relacionados con los `Mini Juegos`.
- El `Botón de Opciones` y el `Menú de Opciones` están relacionados con las `Opciones`.
- Los `Mini Juegos` están relacionados con la `Escena de Juego` y la `Escena de Fin de Juego`.
- El `Panel de Opciones` está relacionado con el `Control de Volumen`, la `Configuración de Pantalla` y la `Configuración de Gráficos`.

<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/eecd5e1f-279d-4e77-b470-ae22dd82f28f" alt="Proyecto" height="500" width="1000"/>
</div>

### Código:

``` PlantUML
@startuml

package "Usuario" {
    [Interfaz de Usuario]
}

package "Pantalla de Minijuegos" {
    [Panel de Juegos]
    [Botón de Selección]
    [Botón de Opciones]
    [Botón de Salida]
}

package "Mini Juego" {
    [Escena de Juego]
    [Escena de Fin de Juego]
    [Menú de Opciones]
}

package "Opciones" {
    [Panel de Opciones]
    [Control de Volumen]
    [Configuración de Pantalla]
    [Configuración de Gráficos]
}

[Interfaz de Usuario] --> [Panel de Juegos]
[Interfaz de Usuario] --> [Botón de Opciones]
[Interfaz de Usuario] --> [Botón de Salida]

[Panel de Juegos] --> [Mini Juego]
[Botón de Selección] --> [Mini Juego]
[Botón de Opciones] --> [Opciones]
[Menú de Opciones] --> [Opciones]

[Mini Juego] --> [Escena de Juego]
[Mini Juego] --> [Escena de Fin de Juego]

[Panel de Opciones] --> [Control de Volumen]
[Panel de Opciones] --> [Configuración de Pantalla]
[Panel de Opciones] --> [Configuración de Gráficos]

@enduml
```

***

<div align="center">
 <h2>Diagrama de Casos de Prueba</h2>
</div>

### Descripción de los Elementos del Diagrama

Este diagrama de casos de prueba describe los diferentes escenarios de prueba que un tester debe ejecutar para verificar la funcionalidad de una "Pantalla de Minijuegos", los "Mini Juegos", y las "Opciones" en la plataforma de mini juegos.

#### Actores

- **Tester**: El actor que realiza las pruebas sobre la plataforma. Es responsable de ejecutar todos los casos de prueba definidos en el diagrama.

#### Casos de Uso y Relaciones

1. **Pantalla de Minijuegos**
   - **Test Seleccionar Mini Juego (T1)**: Prueba la funcionalidad de seleccionar un mini juego desde la pantalla principal.
   - **Test Jugar Mini Juego (T2)**: Verifica que se pueda iniciar un mini juego desde la pantalla principal.
   - **Test Configurar Opciones (T3)**: Asegura que las opciones de configuración puedan ser accedidas y modificadas desde la pantalla principal.
   - **Test Salir del Juego (T4)**: Prueba la funcionalidad de salir del juego desde la pantalla principal.

2. **Mini Juego**
   - **Test Jugar Mini Juego (T5)**: Verifica que se pueda jugar un mini juego.
   - **Test Reiniciar Mini Juego (T6)**: Asegura que la opción para reiniciar el mini juego funcione correctamente.
   - **Test Configurar Opciones en Mini Juego (T7)**: Prueba que las opciones dentro del mini juego puedan ser configuradas.
   - **Test Salir del Mini Juego (T8)**: Verifica que se pueda salir del mini juego y regresar a la pantalla principal o a otra sección de la plataforma.

3. **Opciones**
   - **Test Volumen (T9)**: Verifica que el control de volumen funcione correctamente.
   - **Test Pantalla Completa (T10)**: Asegura que la opción de pantalla completa pueda ser activada y desactivada.
   - **Test Gráficos (T11)**: Prueba las configuraciones gráficas disponibles y su aplicación en el juego.

#### Relaciones

El actor **Tester** ejecuta cada uno de los casos de prueba. Las relaciones entre el **Tester** y los casos de uso indican qué pruebas son realizadas por el tester para asegurar que cada funcionalidad específica de la plataforma de mini juegos opere correctamente.

- **Tester --> T1**: El tester ejecuta la prueba de selección de mini juego.
- **Tester --> T2**: El tester ejecuta la prueba de iniciar un mini juego.
- **Tester --> T3**: El tester ejecuta la prueba de configuración de opciones desde la pantalla principal.
- **Tester --> T4**: El tester ejecuta la prueba de salir del juego desde la pantalla principal.
- **Tester --> T5**: El tester ejecuta la prueba de jugar un mini juego.
- **Tester --> T6**: El tester ejecuta la prueba de reiniciar un mini juego.
- **Tester --> T7**: El tester ejecuta la prueba de configuración de opciones dentro del mini juego.
- **Tester --> T8**: El tester ejecuta la prueba de salir del mini juego.
- **Tester --> T9**: El tester ejecuta la prueba del control de volumen.
- **Tester --> T10**: El tester ejecuta la prueba de la opción de pantalla completa.
- **Tester --> T11**: El tester ejecuta la prueba de las configuraciones gráficas.

Este diagrama de casos de prueba ayuda a asegurar que todas las funcionalidades clave de la plataforma de mini juegos sean evaluadas y verificadas para su correcto funcionamiento.


<div align="center">
  <img src="https://github.com/aleramiirez/MiniJuegos/assets/121113496/1fab341e-b830-40f9-8549-5f882a81727c" alt="Proyecto" height="200" width="2000"/>
</div>

### Código:

``` PlantUML
@startuml
actor Tester

rectangle "Pantalla de Minijuegos" {
  usecase "Test Seleccionar Mini Juego" as T1
  usecase "Test Jugar Mini Juego" as T2
  usecase "Test Configurar Opciones" as T3
  usecase "Test Salir del Juego" as T4
}

rectangle "Mini Juego" {
  usecase "Test Jugar Mini Juego" as T5
  usecase "Test Reiniciar Mini Juego" as T6
  usecase "Test Configurar Opciones en Mini Juego" as T7
  usecase "Test Salir del Mini Juego" as T8
}

rectangle "Opciones" {
  usecase "Test Volumen" as T9
  usecase "Test Pantalla Completa" as T10
  usecase "Test Gráficos" as T11
}

Tester --> T1 : Ejecuta
Tester --> T2 : Ejecuta
Tester --> T3 : Ejecuta
Tester --> T4 : Ejecuta
Tester --> T5 : Ejecuta
Tester --> T6 : Ejecuta
Tester --> T7 : Ejecuta
Tester --> T8 : Ejecuta
Tester --> T9 : Ejecuta
Tester --> T10 : Ejecuta
Tester --> T11 : Ejecuta

@enduml
