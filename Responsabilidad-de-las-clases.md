# Responsabilidades de las clases

Package Board:

-  Board: Contiene las Cells y se encarga de crear las Regions del tablero.

Package Region:

-  Region: Almacena las Cells del Board que la componen y contiene una pista.
-  RegionJson : Contenedor que se utiliza cuando se levantan las regiones del JSON, no tiene comportamiento.

Package Cell:

-  Cell: Clase abstracta que contiene un listado de los CellContent que almacena.
  -  CellSingleValue: Almacena un único CellContent a la vez.
  -  CellMultipleValue: Almacena más de un CellContent a la vez.

-  CellFactory: Clase Singleton que genera CellSingleValue o CellMultipleValue según sea el caso.

-  CellContentJsonFactory: Factory de los CellContentJson
-  CellContentJson : Clase usada por el parser para guardar los datos que va leyendo, no tiene comportamiento
-  CellContent: Clase abstracta que representa el contenido que contiene una Cell.
  -  CellContentWithValue: Clase abstracta que representa los CellContent que tienen un valor asignado.
    -  ValueContent: Distingue los contenidos que el usuario ingresa.
    -  ClueContent: Distingue los contenidos que el juego crea según lo especificado por los archivos de configuración.
    -  BlackContent: Distingue los contenidos que no pueden ser modificados ni contienen un valor como clue.
    -  RelativeClueContent: CellContent que tiene pistas compartidas por una región en particular

-  ShowCellValuesView : Se encarga de mostrar con una interfaz grafica, los valores que contiene una celda.
-  CellView : Es la vista que representa a una Cell.
-  CellController : Maneja las acciones que ocurren en la vista y actualiza el modelo (Cell). Controlador de arquitectura MVC para la celda.

Package Puzzle:

-  Puzzle: Contiene al Board, con las pistas iniciales parseadas por el Parser, y se guardan las Rules del juego.

-  PuzzleGenerator: Inicializa el juego, creando el Puzzle, PuzzleView y el PuzzleController.
-  PuzzleView: Muestra el tablero y permite ingresar las jugadas. Contiene a todas las CellView del juego. Contiene opciones como deshacer jugada, poder visualizar las instrucciones o volver al menú inicial para que el jugador elija otro juego.
-  PuzzleController: Realiza el chequeo de las inserciones de valores a las celdas, creando la jugada y consultandole a las Rules si la jugada es valida. Contiene ademas a todos los CellControllers del juego.

 Package Agreggators:

-  AgreggatorFactory: Singleton, se encarga de crear los agreggators
-  AbstractAgreggator: Clase abstracta que encapsula la lógica de agregación de valores en cada juego. Además define los métodos que van a tener que implementar las subclases (los distintos tipos de aggregators).
  -  Agreggator: Se encarga de agregar el valor que le pasan en la celda correspondiente. Además también se encarga de borrar ese valor.
  -  AgreggatorWithConnections: Se encarga de agregar los valores para los juegos de conexiones donde hay que agregar más de un valor en cada movimiento. También se encarga de borrar los valores.

Package WinVerificators:

-  WinVerificatorFactory: Clase Singleton que genera los verificadores que indican si el juego fue ganado, a partir de lo indicado en los archivos de configuración.

-  WinVerificator: Clase abstracta que define si el juego ha sido ganado.
  -  FullBoardWinVerificator: Indica si el tablero se encuentra o no lleno.
  -  CloseCircuitVerificator: Indica si el circuito formado por el usuario se encuentra o no cerrado.

Package CircuitVerificator:

-  CircuitVerificator: Clase abstracta que define si el circuito se encuentra cerrado.
  -  CircuitVerificatorWithBorders: Verifica si hay o no un circuito cerrado para juegos con bordes en las celdas (Slitherlink).
  -  CircuitVerificatorWithoutBorders: Verifica si hay o no un circuito cerrado para juegos como el Country Road donde las celdas se conectan entre sí.
  -  CircuitVerificatorWithDiagonals: Verifica si se forma algún circuito con las diagonales.
-  BoardIteratorConnections: Se encarga de buscar la próxima Cell en el circuito, dependiendo de la dirección que se le indique(no regulares).
-  BoardIterator: Se encarga de moverse entres las cells en las direcciones básicas(abajo, arriba, derecha, izquierda)
-  CircuitVerificatorFactory: Factory encargada de crear los CircuitVerificators

Package Rules:

-  RulesFactory: Clase Singleton que se encarga de crear las GenericRules a través de una factory.
-  GenericRule: Clase abstracta que define método de validación, usado para chequear con el board, la celda y el valor a insertar si se cumple la regla o no.
  -  SameClueConnectionRule : Verifica si las dos pistas conectadas tienen el mismo valor (Numberlink).
  -  NoRepeatValueInDistanceRule : Se encarga de que en el rango de las celdas adyacentes no se repita el valor ingresado
  -  ValidDuplicatedValueInMoveRule :Clase abstracta que define el método para validar las siguientes
    -  DuplicatedValueDownRule : Se fija que no se repita el valor abajo
    -  DuplicatedValueToLeftRule :Se fija que no se repita el valor a la izquierda
    -  DuplicatedValueToRightRule :Se fija que no se repita el valor a la derecha
    -  DuplicatedValueUpRule :Se fija que no se repita el valor arriba
  -  NoRepeatNumberInCell : Verifica si el valor que se va a ingresar ya está en la celda
  -  NumberRule: Define el comportamiento de las reglas que validan operaciones numéricas.
    -  NoRepeatValueRule : Verifica que las celdas de una región no repitan valores
    -  ValidRegionRangeRule : Ve que el número que se está ingresando sea menor a la altura de la región
    -  NumberOfBordersInRegionRule: Valida que la cantidad de bordes que tocan a una pista no se exceda del máximo
    -  OperationRule: Define el comportamiento de las reglas que validan regiones en las cuales se deben hacer operaciones(sumas, restas, multiplicaciones,etc)
      -  SumRule : Hereda de OperationRule, lo único que hace es sumar los valores de la región y compara contra el total de ésta
      -  MultiplicationRule : Multiplica los valores de una región y compara contra el total de ésta
    -  NumberOfDiagonalsRule: Verifica que la cantidad de diagonales que tocan a una pista no se exceda del máximo
  -  ConnectionRule: Define el comportamiento de las reglas que validan la cantidad de clues conectadas entre sí.
    - RegionConectionRule: Verifica si las clues pertenecen a una misma región o a varias.
      -  NumberOfConectionsInRegionRule: Verifica que la cantidad de conexiones sea menor o igual a la máxima de la región.
      -  RegionHasValidConectionsRule: Verifica que la cantidad de clues conectadas entre sí no pasen una cierto límite.
    -  AmountOfConnectionsRule: Verifica si se supera el máximo de valores permitidos en una celda que tiene una clue
    -  CellHasValidConectionsRule verifica que si se entra a una región por una celda, se salga una sola vez de ahí ( no se pueden conectar las celdas dos veces)
    -  ConectionInsideBoardRule:
-  GenericCloseCircuitRule: Clase abstracta que se encarga de verificar si se forma un circuito en una región.
  -  CloseCircuitConnectionRule: Chequea si se formaun circuito con los valores de la celda (Country Road).
  -  CloseCircuitBorderRule: Chequea si se forma un circuito con los bordes de las celdas (Slitherlink).
  -  CloseCircuitDiagonalRule: Chequea si hay algún circuito formado por las diagonales (Gokigen Naname).

-  GenericTotalRegionRule: Valida la cantidad total de clues por región para verificar que no se haya excedido.
  -  RegionTotalBorderRule: Verifica la cantidad de bordes que tiene una celda y si se puede agregar o no un borde.
  -  RegionTotalConnectionRule: Verifica que cada región tenga la cantidad correcta de celdas tocadas por el circuito (Country Road).
-  ValidNumberRule: Valida el valor de una celda con un contenido numérico, y este dentro del tablero.

Package userinteface/view:

-  StartView: Vista inicial del motor. Muestra los juegos disponibles para que el usuario seleccione el deseado.
-  WinGameView: Si se termina el juego, se muestra esta pantalla, la cual simplemente dice que se ganó.

Package entity:

-  SpecialCharactersParser: Permite transformar caracteres especiales que no sean numeros de distintos juegos a formatos numéricos..
-  FileWriter: Permite grabar en un archivo de salida las jugadas y los resultados de ejecutar un juego en modo de &quot;lectura de archivo de jugadas&quot;..
-  Coordinate : Indica posiciones x e y del tablero para una Cell.
-  BaseController: Es la clase abstracta de la cual descienden CellController y PuzzleController, provee el comportamiento básico para crear controladores, facilitando la creación del patrón MVC. Contiene a una vista y a un modelo de tipo genérico que debe ser definido en tiempo de compilación.
-  Constants :Clase abstracta que solo tiene los valores de las constantes para los diferentes juegos
-  Play: Clase contenedora que tiene los datos de una jugada como la celda, el valor que se quiere ingresar, si es una jugada valida o invalida y un mensaje de error indicando porque es inválida.
-  Parser : Clase que lee y parsea los archivos de los juegos y de las jugadas

Package Drawers

-  AbstractDrawer : Clase abstracta que provee métodos para los drawers concretos, encargados del dibujado de valores en las CellView.
  -  ClassicDrawer : Drawer encargado de manejar la insercion de imagenes en las CellView.
  -  ComplexDrawer:Drawer que permite dibujar los bordes de la CellView.
-  DrawerFactory: Factory que crea los Drawers.