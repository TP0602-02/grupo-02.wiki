## Flujo básico de un juego.  

El programa comienza con una pantalla que muestra todos los juegos disponibles. Al clickear sobre algún botón que tienen el nombre de cada juego, el PuzzleGenerator (según el nombre del juego clickeado) le pasa al Parser el nombre del archivo de configuración del juego en cuestión. Luego el parser lee el archivo de configuración, y crea el puzzle inicial. Este puzzle inicial posee el tablero (Board), las reglas de este juego, la forma de agregar valores al tablero y la forma de verificar si gano el juego. A su vez el PuzzleGenerator le pasa algunos datos levantados del archivo de configuración al PuzzleView. En la pantalla el usuario visualiza el tablero para jugar con las pistas y regiones contenidas en el archivo de configuración inicial.

Para poder ingresar un valor en una celda, el usuario debe hacer _click izquierdo_ en una celda. Si la celda es editable entonces una ventana se abrirá notificándole al jugador los posibles valores que puede ingresar. El jugador tiene la posibilidad de clickear los botones con los valores o bien ingresarlos por teclado y presionando “Enter” o click en el botón “_OK_”.

 Este valor es recibido por el puzzle controller, que se encarga de validar la jugada (se fija si pasa todas las rules que posee el juego en cuestión). En caso de ser válido el ingreso, es el Aggregator quien se encarga de comunicarse con los cell controllers para agregar el/los valor/valores en la celda y de esta manera impactar los cambios en la vista que observa el usuario. Por último el WinVerificator verifica que la jugada ingresada sea la que termine el juego, en caso de ser así abre un popup notificando que ganó el juego.

Cuando el usuario hace click izquierdo sobre una celda además de tener la posibilidad de ingresar un valor, tiene la chance de borrar contenido en la celda. Si la celda tiene un solo valor y se clickea el boton de “borrar contenido” entonces el contenido es borrado automáticamente. En cambio si la celda tuviese mas de un valor, se habilitará una nueva sección en la ventana en donde se le mostrarán todos los valores que contiene la celda y el usuario deberá clickear en el valor que desea eliminar y luego pulsar el boton “Borrar!”.

En la pantalla además el jugador cuenta con un botón de “_INSTRUCCIONES_” para entender qué operaciones son válidas en el juego. Asi como tambien un boton de “_VOLVER AL MENU_” para jugar a otro juego.

Si el jugador se arrepiente de alguna jugada realizada tan solo deberá clickear en el botón “_DESHACER JUGADA_”. Esta acción puede realizarla cuantas veces desee.

Si el usuario clickea sobre una celda con el click derecho, podrá visualizar qué contenidos tiene esa celda. Los contenidos que aparezcan con un fondo de color rojo serán contenidos que no pueden ser editados ni borrados, caso contrario aparecerán con un fondo gris.
