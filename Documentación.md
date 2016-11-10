# Técnicas de diseño - Documentación

## Explicación del Diseño 

### Board: 
[Diagrama de clases del Board](https://camo.githubusercontent.com/bae21a99af7b9565a80c0e495c73278d28087034/687474703a2f2f692e696d6775722e636f6d2f484a4f4f5063472e706e67)

Con respecto a las **celdas**, decidimos crear dos tipos de éstas para contemplar las distintas posibilidades que hay en los distintos juegos ya que hay juegos en donde las celdas pueden tener varios valores y juegos en los que solo se puede tener un solo valor a la vez. Como toda elección, esto trae ventajas y desventajas. En cuanto a las ventajas, al tener dos subclases de Cell (CellMultipleValue y CellSingleValue) queda más simple el código a la hora de agregar un nuevo valor en una celda. CellSingleValue, de tener un valor anterior, lo va a pisar con el nuevo, mientras que CellMultipleValue va a agregar el nuevo valor, sin pisar los anteriores. Como desventaja se puede decir que se le agrega un poco de complejidad al archivo JSON ya que tiene una sección donde se indica qué tipo de celda tiene el juego. A su vez el parser va a tener que saber crear los dos distintos tipos de celdas. Además, usamos el patrón Factory Method para la creación de éstas, lo pudimos usar gracias a la herencia ya que el método devuelve una Cell.

Con respecto a los distintos **contenidos **o valores que puede tener una celda, decidimos crear una clase por cada contenido para poder aprovechar el polimorfismo. Con esto evitamos que la clase cliente tenga que hacer un instanceOf y queda el código clausurado ante cambios. Cada contenido sabe cómo responder ante el método que se llame desde la clase cliente.

Con respecto a las **regiones**, decidimos que cada tablero tenga sus regiones para facilitar las reglas. Como toda regla actúa sobre una región, al definirlas en el archivo, se hace fácil obtener las regiones cuando la regla las necesita. Si bien tiene esta ventaja, también hay que  mencionar como desventaja que hay juegos que no tienen regiones y nosotros estamos obligados a definir las regiones en el archivo JSON. En ese caso decidimos definir una región que contiene todas las celdas del tablero (ya que son reglas que necesitan todas las celdas para validar).

### Rules:
[Diagrama de clases de las GenericRules](https://camo.githubusercontent.com/275f1490dbdd0c52042cc60d443451b84ea0a155/687474703a2f2f692e696d6775722e636f6d2f55317366594d4b2e706e67)

Los distintos juegos diseñados utilizan rules para validar los movimientos realizados. El objetivo de la rule es analizar si la jugada realizada es correcta o no. Al hacer el análisis de esta parte, notamos que muchos juegos compartían mismas reglas, o mismos procedimientos para algunas cosas diferenciándose así en pequeñas cosas. Por este motivo decidimos crear una jerarquía partiendo desde Generic rule, a reglas más específicas. 

**Generic rule** es una clase abstracta creada con el fin de poder utilizar polimorfismo. De esta manera vamos a tener una colección de distintos tipos de reglas que implementan el mismo método (el método validate) y podemos realizar una iteración por cada una de ellas sin tener que especificar de qué tipo concreto son. Otra ventaja de este esquema es desacoplar las reglas de los juegos. Es decir, una misma regla puede pertenecer a más de un juego, de esta manera no es necesario tener definidos módulos de rules por juego. 

Por otro lado, en el diagrama podemos observar que también hay clases abstractas que no son generic rules. Esto fue debido a que observamos que muchas reglas tenían comportamiento en común. De esta manera utilizamos el patrón template method para definir en una clase abstracta las cosas en común, y las clases hijas definen los métodos específicos de cada regla. La ventaja que nos da este patrón es encapsular el esqueleto de la regla en una clase abstracta, redefiniendo lo que cambia en los hijos, evitando la duplicación de código.
También podemos mencionar que se crearon reglas, que contienen otras reglas por dentro, de esta manera al tener reglas más atómicas obtenemos un diseño más desacoplado y más flexible.

Como desventaja podemos mencionar que al definir herencia estamos obligados a utilizar una estructura específica lo que puede ser dificultoso si se necesita crear una regla muy distinta a las que venimos utilizando. Este problema puede generar que la creación de nuevas reglas puede ser un poco menos flexible que lo deseado.
Por último, podemos mencionar que para la creación de reglas utilizamos el patrón Factory Method. De esta manera nos abstraemos del tipo de regla que queremos crear, pasándole por el archivo de configuración el nombre de la rule a crear, y la factory lo resuelve.

Con respecto a decisiones que van en contra de los principios de diseño, podemos mencionar que un par de reglas específicas (las que verifican circuitos cerrados) rompen el Single Responsability, ya que crean una falsa jugada para ver si cierra el circuito, además de verificar que está cerrado.
Por otro lado los circuit verificators que usan algunas rules, tienen métodos que utilizan cases. Para el alcance de este tp, esos cases no crecen ya que no se usan más movimientos que los contemplados, pero en caso de agregar más tipos de movimientos esto rompería el principio de Open-closed y deberíamos separar esa lógica en una clase aparte.

### PuzzleController, Puzzle, PuzzleView:
[Diagrama de clases del Puzzle](https://camo.githubusercontent.com/eddc59811dad2e8332d284bd7ce9ed48820c1c0b/687474703a2f2f692e696d6775722e636f6d2f397757644332782e706e67)

En el diagrama de Puzzle, PuzzleController, PuzzleView se ve la ventaja de utilizar el patrón **MVC **para controlar la lógica del juego. Cada vez que el usuario quiere agregar un contenido en el tablero, el PuzzleController es el encargado de atender las acciones que el jugador realiza sobre la vista (PuzzleView) y es quien mediante el chequeo de reglas modificará el modelo (Puzzle) y su repercusión en la vista. La principal  ventaja que nos da esto es la de desacoplar y dividir la lógica de negocio de la lógica de diseño, teniendo la posibilidad por ejemplo de mostrar de diferentes maneras la misma información del modelo.

Para implementar este patrón se utilizó la entidad BaseController, que contiene un modelo y una vista genéricas, cuyos tipos serán declarados en tiempo de compilación por el controlador que extienda de esta clase. Posee un método que es 
public void attachElements(T view, E model) 
En donde se setean la vista y el modelo y que a su vez se llama al método:
public abstract void elementsAttached(T view, E model);
Aplicando así el patrón Template Method, para que cada Controlador que extienda de esta clase, decida que se debe hacer una vez que le han seteados la vista y el modelo.

Debido a que la forma de agregar contenidos en el tablero no es la misma para todos los juegos, ya que hay juegos que  agregar un contenido en una celda trae como consecuencia el agregado de un contenido en otra (juegos de conecciones por ejemplo), se decidió que esta responsabilidad la tengan las clases que heredan de AbstractAggregator. Para lograr esto hay dos patrones que fueron utilizados.

Por un lado el patrón Factory Method, para la creación del agregador correspondiente según la información que se obtiene del archivo de configuración del juego a ser jugado. Esto trae como ventaja que elimina la necesidad de instanciar de forma explícita el agregador que se va a utilizar, lo que trae a su vez desacoplamiento de la clase que va a utilizar al agregador (en este caso el PuzzleController). Como desventaja podemos mencionar que quien crea el archivo de configuración deberá conocer el nombre correcto del agregador concreto que quiere crear para el juego en cuestión.

Por otro lado el patrón Strategy, para determinar cómo se debe realizar el agregado de lo que el usuario desea ingresar en el tablero. El PuzzleController solo tiene una referencia a un AbstractAgreggator, pero no sabe si este tiene una referencia a AggregatorWithConnections o a un Aggregator por ejemplo. Esto es decidido en tiempo de ejecución y es justamente la ventaja que nos otorga este patrón, ya que según el juego, se tomará una estrategia distinta para llevar a cabo el comportamiento que requiere el agregado de movimientos al tablero.
Esta combinación de los dos patrones mencionados anteriormente es utilizada también para manejar el comportamiento de cuándo el jugador ha ganado el juego, mediante los WinVerificators y de los Drawers para saber cómo debe graficarse lo que el jugador ingresa.

Se ha utilizado herencia para aprovechar el polimorfismo y para implementar los patrones Strategy y Template Method mencionado anteriormente. Por ejemplo el AbstractAgreggator obliga a redefinir a sus clases hijas el método runPlay(Play play) que será llamado por el PuzzleController pero sin saber si se refiere al runPlay de la clase Agreggator o AgreggatorWithConnections (ambas hijas de AbstractAgreggator). De está forma aprovechamos el polimorfismo y desacoplamos la lógica de que el PuzzleController no tenga necesidad de conocer con qué tipo de AbstractAgreggator esta tratando.

Por último podemos mencionar que la entidad PuzzleGenerator se encarga tanto de la creación del Puzzle como del PuzzleView, lo que trae complicaciones de acoplamiento y a su vez rompe el principio de diseño de “Single Responsability”. Creemos que podríamos mejorar esto si la responsabilidad de crear la Vista es delegada a otra clase y así desacoplar lógica de diseño con lógica de negocio. 

## Modelo de Arquitectura
A continuación se detalla la organización de los paquetes para el modelo de arquitectura adoptado, el cuál fue el **MVC**. 

**Paquetes**
* Cells
    - Cell
    - CellController
    - CellView
* Puzzle
    - Puzzle
    - PuzzleController
    - PuzzleView
		
Tanto CellController como PuzzleController heredan de BaseController. Esta clase abstracta contiene un T model y una V view que el controlador concreto debe definir en tiempo de compilación. De esta forma el controlador tiene “attacheados” su vista y modelo correspondientes. 
El PuzzleController además de ejecutar las jugadas e iniciar la lógica de la validación de las reglas, se encarga de la creación de los CellControllers. Para mantener desacopladas la vista del modelo, pero que estos estén permanentemente actualizados, combinamos el patrón MVC con un patrón (cuyo nombre desconociamos, y nos lo brindó el ayudante Agustín) llamado Delegate. Así el Controller “escucha” mediante la implementación de Listeners que contiene la vista (como por ejemplo que acción hacer al clickear sobre un botón, sobre una celda, o el ingreso de datos, etc). El controller procesa la información consultando con el modelo que tiene asociado y luego actualiza la vista.

![](http://i.imgur.com/xSf1tVQ.png)

## Clases que representan el dominio del problema

Tras analizar el enunciado y el problema a resolver, se pudieron distinguir las siguientes clases principales.
Por empezar, los juegos de la revista Nikoli se destacan por tener una característica en común: un tablero. De esta forma se decidió trabajar con la clase **Board**, la cual se encarga del manejo de sus celdas y regiones. Este board utiliza una Factory de celdas para armar su estructura, así como también se encarga de definir las regiones. Una **Cell** es aquella celda que contiene los **CellContent** (representa todo contenido que el tablero puede manejar), cuya cantidad a contener depende de su tipo. Hay celdas que pueden contener un único valor, como también celdas que pueden contener múltiples valores al mismo tiempo. Esta celda tiene una **Coordinate** que indica la posición del board a la que pertenece.
Como se mencionó anteriormente, el board se encarga de definir cada **Region**. Esta es un grupo de celdas, indicadas desde el archivo de configuración del juego. Dicha región puede llegar a contener una pista común para todas las celdas que la componen.

Siguiendo con el análisis del enunciado, una clase importante a describir es la de **GenericRule**. Esta se utiliza para chequear que las jugadas ingresadas sean válidas. Como en el problema se hizo hincapié en que cualquier regla podría ser utilizada en cualquier juego, se crearon distintos tipos de reglas. Estas son lo más genéricas posibles y son indicadas en los archivos de configuración, con lo cual se puede realizar cualquier combinación de reglas que se desee. 

Los movimientos necesarios para completar el tablero se denominan **Play**. Una play indica el valor que se desea ingresar en el board, junto con la coordenada que representa a la celda seleccionada. El modelo se encarga de chequear la validez de la jugada y de ingresarla en caso de ser un movimiento correcto.

El **Puzzle** es aquella clase que representa al juego en sí. Esta es la contenedora del tablero, las reglas y las celdas iniciales que son necesarias para definir el tablero inicial sobre el que se jugará.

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




 
