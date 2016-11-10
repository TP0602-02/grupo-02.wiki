## Configuración del juego (Archivo de configuración):

Se decidió contar con una entidad Parser que levanta la información de un archivo de configuración con formato JSON. Cada juego posee su archivo de configuración, sin embargo todos tienen las mismas secciones, lo que facilita la tarea del Parser, ya que sin importar qué juego es, procesa el archivo de igual forma para todos.

A continuación se explica cómo está compuesta cada sección del archivo de configuración de un juego:

* CellType: se especifica si las celdas del juego admiten un solo valor o más de uno.
* Width: ancho del tablero (cantidad de columnas).
* Height: altura del tablero (cantidad de filas).
* Clue Cells Editables: es un booleano para especificar si las celdas que contienen pistas iniciales pueden ser consideradas por el jugador para ingresar valores en la misma.
* Keys: valores posibles que puede ingresar el jugador en una celda.
* Aggregator: Nombre del agregador, encargado de insertar valores en las celdas.
* CircuitVerificator: Nombre del verificador de circuitos, encargado de verificar cuestiones relacionadas a la conformación de circuitos en juegos de conecciones por ejemplo.
* WinVerificator: Nombre del winVerificator, encargado de manejar la lógica para saber en qué momento el juego ha sido ganado.
* Rules: nombre de todas las reglas con las que cuenta cada juego.
* Cell_Contents: irán todas las pistas que tiene el juego. Cuenta con un id y un total. El id deberá setearse de forma incremental, y el total hace referencia al valor de la pista.
* Regions: irán todas las regiones que componen al juego. Para definirlas se utiliza un id que hace referencia al id definido anteriormente en la sección de Cell_Contents, si es que la región contiene alguna pista. Por otro lado para definir los límites de la región, se utilizan dos coordenadas compuestas por un “X” y un “Y”. La primera corresponde al vértice superior izquierdo, mientras que la segunda al inferior derecho. De esta manera podemos construir regiones rectangulares de una forma sencilla. Sin embargo contamos con otro campo más llamado exceptions, en donde irán todas las coordenadas que deben ser exceptuadas dentro de la región rectangular definida por los dos vértices explicados. Esto nos otorga flexibilidad no solo para construir regiones rectangulares, sino de cualquier forma. Por último un campo llamado “graficable” que es un boolean para indicar si la región debe ser graficada en el tablero para ayudar al jugador en su visualización.
* Initial_board_graphics_content: se compone de una coordenada y un id que corresponde al mismo id definido en la sección de Cell_content. En esta sección representamos las celdas que contienen una pista y que deben ser visualizadas en el tablero pero que no deben ser tenidas en cuenta a la hora de armar el Puzzle (modelo).
* Initial_board_content: se compone de una coordenada y un id que corresponde al mismo id definido en la sección de Cell_content. En esta sección representamos las celdas que contienen una pista , que deben ser visualizadas en el tablero y que deben ser tenidas en cuenta a la hora de armar el Puzzle (modelo).
* Special_clues: representa pistas que están ubicadas no solamente en una celda, sino en una esquina específica de la misma. Cuenta con las coordenadas, un id que representa el id de alguna pista de la sección de Cell_contents y por ultimo un campo “corner” que justamente hace referencia a la esquina en donde estará ubicada la special_clue. 


Cabe aclarar que no todos los juegos necesitan de todas las secciones. En el caso de que no necesiten la sección se debe dejar en blanco el valor de la misma o en algunos casos puede omitirse la sección. 
