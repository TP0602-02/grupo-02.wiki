## Diagrama de clases del Board
![Board](http://i.imgur.com/BWPLYM3.png)
## Diagrama de clases de las GenericRules
![GenericRules](http://i.imgur.com/M4JB0MW.png)
## Diagrama de clases del Puzzle, PuzzleController, PuzzleView
![Puzzle](http://i.imgur.com/sd6Q5wv.png)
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
