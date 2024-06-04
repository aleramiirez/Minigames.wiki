<div align="center">
 <h2>Main Menu</h2>
</div>

## Script LoginApi

> Este script en Unity gestiona la autenticación de usuarios a través de una API y maneja la interfaz de usuario para mostrar el progreso y los errores.

### Funcionalidad del Script

1. Captura el nombre de usuario y la contraseña ingresados por el usuario.
2. Envía una solicitud POST a la API con los datos de inicio de sesión en formato JSON.
3. Muestra un panel de carga mientras se procesa la solicitud de inicio de sesión.
4. Espera la respuesta de la API para determinar si la autenticación fue exitosa o no.
5. Si la autenticación es exitosa:
   - Guarda los datos del usuario (nombre de usuario y nivel) en `PlayerPrefs`.
   - Carga la escena del "Main Menu".
6. Si la autenticación falla:
   - Muestra un panel de excepciones con un mensaje de error y una barra de progreso.
   - La barra de progreso en el panel de excepciones se va agotando durante un período de 5 segundos.
   - Al final de los 5 segundos, el panel de excepciones se oculta automáticamente.
7. Intenta parsear el mensaje de error desde la respuesta JSON proporcionada por la API.
8. Si ocurre un error desconocido, muestra un mensaje de error genérico.

## Script RegisterApi

> Este script en Unity gestiona el registro de usuarios a través de una API y maneja la interfaz de usuario para mostrar el progreso y los errores.

### Funcionalidad del Script

1. Captura el nombre de usuario y la contraseña ingresados por el usuario.
2. Envía una solicitud POST a la API con los datos de registro en formato JSON.
3. Muestra un panel de carga mientras se procesa la solicitud de registro.
4. Espera la respuesta de la API para determinar si el registro fue exitoso o no.
5. Si el registro es exitoso:
   - Guarda los datos del usuario (nombre de usuario y nivel) en `PlayerPrefs`.
   - Carga la escena del "Main Menu".
6. Si el registro falla:
   - Muestra un panel de excepciones con un mensaje de error y una barra de progreso.
   - La barra de progreso en el panel de excepciones se va agotando durante un período de 5 segundos.
   - Al final de los 5 segundos, el panel de excepciones se oculta automáticamente.
7. Intenta parsear el mensaje de error desde la respuesta JSON proporcionada por la API.
8. Si ocurre un error desconocido, muestra un mensaje de error genérico.

## Script SearchUserApi

> Este script en Unity permite buscar información de un usuario a través de una API y gestiona la interfaz de usuario para mostrar el resultado o cualquier error ocurrido.

### Funcionalidad del Script

1. Captura el nombre de usuario ingresado por el usuario en el campo de entrada.
2. Construye la URL de la API utilizando el nombre de usuario ingresado.
3. Envía una solicitud GET a la API para obtener la información del usuario.
4. Espera la respuesta de la API para determinar si la solicitud fue exitosa o no.
5. Si la solicitud es exitosa:
   - Parsea la respuesta JSON para obtener los datos del usuario (nombre de usuario y nivel).
   - Actualiza la interfaz de usuario con los datos obtenidos.
   - Muestra el panel de búsqueda con la información del usuario.
6. Si la solicitud falla:
   - Muestra un panel de excepciones con un mensaje de error y una barra de progreso.
   - La barra de progreso en el panel de excepciones se va agotando durante un período de 5 segundos.
   - Al final de los 5 segundos, el panel de excepciones se oculta automáticamente.
7. Intenta parsear el mensaje de error desde la respuesta JSON proporcionada por la API.
8. Si ocurre un error desconocido, muestra un mensaje de error genérico.

## Script LevelUpApi

> Este script en Unity permite subir de nivel a un usuario a través de una API y actualiza la información del nivel en `PlayerPrefs`.

### Funcionalidad del Script

1. Obtiene el nombre de usuario guardado en `PlayerPrefs`.
2. Verifica si el nombre de usuario está disponible:
   - Si no hay nombre de usuario, muestra un error en la consola.
3. Construye la URL de la API utilizando el nombre de usuario.
4. Envía una solicitud PUT vacía a la API para subir de nivel al usuario.
5. Espera la respuesta de la API para determinar si la solicitud fue exitosa o no.
6. Si la solicitud falla debido a un error de conexión o de protocolo:
   - Muestra un mensaje de error en la consola.
7. Si la solicitud es exitosa:
   - Muestra un mensaje de éxito en la consola.
   - Intenta convertir la respuesta de la API (que se espera sea un nuevo nivel en forma de cadena) a un entero.
   - Si la conversión es exitosa:
     - Actualiza el nivel del usuario en `PlayerPrefs` con el nuevo nivel.
     - Guarda los cambios en `PlayerPrefs`.
     - Muestra el nuevo nivel en la consola.
   - Si la conversión falla, muestra un error en la consola.