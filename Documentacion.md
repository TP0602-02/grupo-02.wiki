# Técnicas de diseño Iteración 2

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Logo-fiuba_big.png/600px-Logo-fiuba_big.png)

### Explicación del diseño

### Diseño del modelo

### Diseño del código 




## Explicación del Diseño. 
Cambios realizados para la segunda iteración.

### Board: 

 El Board cuenta ahora con Regions. Una Region es un conjunto de Cells que se levanta del archivo de configuración (existe un RegionCreator encargado de armarla de acuerdo con lo especificado por el Parser). Contiene un CellContent para los casos en los que las regiones deban sumar, multiplicar o contener cierto valor para ayudar con la operativa de las reglas.

 Para generalizar el value contenido en el CellContent, se decidió utilizar una variable de tipo String en vez del tipo genérico T. De esta forma, cuando en las reglas se manejen valores numéricos, será más sencillo pedir que se devuelva un valor de tipo Integer.

 CellContent implementa las interfaces de Summable, Editable, ShowableInBoard y Deleteable. La primera indica si el CellContent es sumable, es decir, si puede ser sumado a la hora de realizar las operaciones matemáticas en las reglas. El segundo indica si el CellContent puede ser o no editado por el usuario, es decir si puede agregar un valor por teclado. ShowableInBoard indica si el contenido puede ser visualizado en la interfaz gráfica por el usuario, mientras que Deleteable indica si el contenido puede ser borrado por el usuario.

 Se añadió un nuevo tipo de CellContent llamado RelativeClueContent para representar contenidos que además de contener un value, contienen también una ClueContent.

 ValueContent, ClueContent y RelativeClueContent son clases que heredan de CellContentWithValue. Se decidió utilizar herencia en este caso ya que todas estas clases tienen métodos comunes para manejar los values que contienen.

### Rules: 

 Se tiene una RulesFactory, encargada de crear cada una de las GenericRules que son indicadas en los archivos de configuración.

 Se realizó una mayor abstracción de las reglas para esta iteración. Anteriormente se tenía una regla por región (fila, columna, cuadrado), por ejemplo, en el caso de la regla que no permite números repetidos. Se separaron las Regions, como se especificó anteriormente, y se generalizaron las reglas de forma tal de tener reglas que reciben una Region y un valor a añadir, y solamente se encarga del chequeo correspondiente.
 Para justificar el uso de herencias, se tienen las siguientes clases :
* Generic Rule: se decidió utilizar herencia porque todas las reglas comparten definen un método de validación en donde reciben los mismos parámetros en todas.
   * GenericCloseCircuitRule: se decidio utilizar la herencia porque hay distintos tipos de circuitos cerrados para los juegos ( en los casos de Slitherlink, Gokigen Naname y Country Road).
   * ConectionRule: se decidió utilizar la herencia para poder separar la validacion entre conexiones en regiones o conexiones en celdas 
      * RegionConectionRule: se decidió utilizar la herencia para poder saber la cantidad de conexiones y si estas son validas
   * NumberRule: se decidió utilizar la herencia porque hay varios juegos que necesitan validar alguna operación numérica en distintos tipos de regiones y usando una lógica diferente
      * OperationRule: se decicio utilizar herencia para poder crear distintos tipos de lógica en las operaciones. En este caso hay reglas de suma y otras de multiplicación
   * GenericTotalRegionRule:  se utiliza herencia para las regiones y los bordes

### WinVerificator y CircuitVerificator:

 Se tiene una WinVerificatorFactory, la cual se encarga de generar los WinVerificators que se especifican en los archivos de configuración. Existen dos tipos de verificadores, uno que chequea que el tablero se encuentre completo, otro para chequear que el circuito se encuentra cerrado. Esto es de utilidad a la hora de generar un ganador para el juego. La clase padre define un abstracto llamado wonTheGame(), que deberá ser implementado por todas las clases hijas. Cada una de estas clases tiene su propia manera de realizar la verificación, pero en definitiva el método a llamar a la hora de querer realizar la verificación es el mismo.

  Por otro lado, el CircuitVerificator es una clase abstracta que define métodos para verificar si los valores ingresados forman un circuito cerrado. Se tienen distintos tipos de verificadores: circuitos con bordes, sin bordes y diagonales para abarcar los casos más generales. Se decidió utilizar la herencia ya que todas estas clases tienen los mismos atributos y muchos métodos en común.

  Para facilitar la iteración y el proceso de encontrar circuitos, se realizó una clase llamada BoardIteratorConnections que es quien conoce cómo moverse a través de las conexiones ingresadas. 

### Diagramas:
#### Clases

* Puzzle
![](https://s16.postimg.org/j2mrow6h1/TP_tecnicas_Puzzle_y_board.jpg)

* Rules
![](https://s16.postimg.org/iolfpamdh/TP_Tecnicas_de_dise_o_Rules.jpg)

* Cell
![](https://s16.postimg.org/wyzleis3p/TP_Tecnicas_Cell.jpg)

* View y Controller
![](https://s16.postimg.org/7u8l13sn9/TP_Tecnicas_Controller_y_View.jpg)

#### Secuencia

* Jugada Ganadora
![](https://s16.postimg.org/t17qbdfwl/Diagramas_de_secuencia_movimiento_ganador.jpg)

* Puzzle generator
![](https://s16.postimg.org/r5ky07r2d/Diagrama_de_secuencia_puzzlegenerator.jpg)

## Descripción del modelo

Package Board:

-   **Board**: Encargado de manejar las Cells y Regions del tablero.

-   **Region**: Almacena las Cells del Board que la componen.

-   **RegionCreator**: Crea las regiones correspondientes indicadas por
    el Puzzle, según lo especificado a través de los archivos de
    configuración del juego.

<!-- -->

-   **Cell**: Clase abstracta que contiene un listado de los CellContent
    que almacena.

    -   **CellSingleValue**: Almacena un único CellContent.

    -   **CellMultipleValue**: Almacena más de un CellContent.

<!-- -->

-   **CellFactory**: Clase Singleton que genera CellSingleValue o
    CellMultipleValue según sea el caso.

<!-- -->

-   **CellContent**: Clase abstracta que representa el contenido que
    contiene una Cell.

-   **CellContentWithValue**: Clase abstracta que representa los
    CellContent que tienen un valor asignado.

    -   **ValueContent**: Distingue los contenidos que el
        usuario ingresa.

    -   **ClueContent**: Distingue los contenidos que el juego crea
        según lo especificado por los archivos de configuración.

    -   **BlackContent**: Distingue los contenidos que no pueden ser
        modificados ni contienen un valor como clue.

    -   **RelativeClueContent**: xxx

<!-- -->

-   **RegionJson** : Contenedor que se utiliza cuando se levantan las
    regiones del JSON, no tiene comportamiento

-   **ShowCellValuesView** :

-   **CellView** : Es la vista que se prensenta para cada clue

-   **CellController** : Es el que le ordena a la cell como comportarse
    y a la cellView como mostrarse

Package Puzzle:

-   **Puzzle**: Con él se crean el Board y las Regions con las pistas
    iniciales pasadas por el Parser, y se guardan las GenericRules
    del juego.

<!-- -->

-   **PuzzleGenerator**: Inicializa el juego, creando el Puzzle,
    PuzzleView y el PuzzleController.

-   **PuzzleController**: Realiza el chequeo de las inserciones de
    valores a las celdas, extrayendo el valor de lo que reciba en la
    vista del juego.

    Package Agreggators:   

-   **AgreggatorFactory:** Singleton, se encarga de crear los agreggators

-   **AbstractAgreggator:** Clase abstracta que define las cosas mínimas que debe presentar un agreggator

    -   **Agreggator:**

    -   **AgreggatorWithConnections:**

    -   **AgreggatorWithDiagonales:**

Package WinVerificators:

-   **WinVerificatorFactory**: Clase Singleton que genera los
    verificadores que indican si el juego fue ganado, a partir de lo
    indicado en los archivos de configuración.

<!-- -->

-   **WinVerificator**: Clase abstracta que define si el juego ha
    sido ganado.

    -   **FullBoardWinVerificator**: Indica si el tablero se encuentra o
        no lleno.

    -   **CloseCircuitVerificator**: Indica si el circuito formado por
        el usuario se encuentra o no cerrado.

Package CircuitVerificator:

-   **CircuitVerificator**: Clase abstracta que define si el circuito se
    encuentra cerrado.

    -   **CircuitVerificatorWithBorders**:

    -   **CircuitVerificatorWithoutBorders**:

    -   **CircuitVerificatorWithDiagonals**:

    -   **BoardIteratorConnections**: Se encarga de buscar la próxima
        Cell en el circuito, dependiendo de la dirección que se
        le indique.

Package Rules:   

-   **RulesFactory:** Clase Singleton que se encarga de crear las
    GenericRules a través de una factory.

-   **GenericRule**: Clase abstracta que define método de validación,
    usado para chequear con el board, la celda y el valor a insertar si
    se cumple la regla o no.

    -   **NoRepeatNumberInCell** : Se encarga de que al agregar un valor
        a una cell, no se repitan los contents

    -   **NumberRule**: Define el comportamiento de las reglas que
        validan operaciones numéricas.

        -   **NoRepeatValueRule :** Se encarga de que las celdas en una
            region no repitan valores

        -   **NumberOfBordersInRegionRule:** valida la cantidad de clues
            que pasan por los bordes PREGUNTAR BIEN

        -   **OperationRule**: Define el comportamiento de las reglas
            que validan regiones en las cuales se deben hacer
            operaciones(sumas, restas, multiplicaciones,etc)  

            -   **SumRule** : Hereda de OperationRule, lo único que hace
                es sumar los valores de la region.

            -   **MultiplicationRule** : Multiplica los valores en una
                region

        <!-- -->

        -   **NumberOfDiagonalsRule:** valida la cantidad de clues que
            pasan por una diagonal PREGUNTAR BIEN

    <!-- -->

    -   **ConnectionRule**: Define el comportamiento de las reglas que
        validan la cantidad de clues conectadas entre sí.

        -   **RegionConnectionRule:** Verifica si las clues pertenecen a
            una misma región o a varias.

            -   **NumberOfConectionsInRegionRule:** Verifica la cantidad
                de clues conectadas entre sí con la cantidad actual que
                hay en una región.

            -   **RegionHasValidConectionsRule:** Verifica que la
                cantidad de clues conectadas entre sí no pasen una
                cierto límite.

        -   **CellHasValidConectionsRule** verifica que si se entra a
            una región por una celda, se salga una sola vez de ahí ( no
            se pueden conectar las celdas dos veces)

        -   **ConectionInsideBoardRule:**    

-   **GenericCloseCircuitRule:** Clase abstracta que se encarga de
    verificar si se forma un circuito en una región.

    -   **CloseCircuitConnectionRule:** Chequea si se forman circuitos
        que pasan por varias regiones.

    -   **CloseCircuitBorderRule:** Chequea si se forma un circuito en
        los contenidos que representan bordes de las celdas.

    -   **CloseCircuitDiagonalRule:** Chequea si se forman circuitos en
        las diagonales que ocupan varias celdas.

<!-- -->

-   **GenericTotalRegionRule**: Valida la cantidad total de clues por
    región para verificar que no se haya excedido.

    -   **RegionTotalBorderRule**: Verifica la cantidad de bordes que
        tiene una celda y si se puede agregar o no un borde.

    -   **RegionTotalConnectionRule**:

-   **ValidNumberRule**: Valida el valor de una celda con un contenido
    numérico

-   

Package userinteface/view:

-   **StartView**: Muestra los juegos disponibles para jugar.

-   **PuzzleView**: Muestra el tablero y permite ingresar las jugadas.

-   **WinGameView**: Si se termina el juego, se muestra esta pantalla,
    la cual simplemente dice que se ganó.

Package entity:

-   **SpecialCharactersParser**: Permite transformar caracteres
    especiales de distintos juegos a formatos compatibles con lo demás.

-   **FileWriter**: Permite grabar en un archivo las jugadas y los
    resultados de estas.

-   **Coordinate** : Indica posiciones x e y para una Cell.

-   **BaseController**: Es la clase abstracta de la cual descienden
    CellController y PuzzleController, provee el comportamiento básico
    para las clases controlador, pasandole 2 argumentos, la vista y la
    clase modelo

Sin Package:

-   **Play**: Simple clase contenedora que tiene los datos de una
    jugada, no tiene funcionalidad extra más que almacenar los datos con
    el valor y la posición que se quiere verificar.

-   **Parser**: Se encarga de levantar los juegos desde los archivos de
    configuración, así como también archivos con jugadas.




 
