# Del JSON al deck de los jugadores
Para este proyecto se necesitó transformar un conjunto de datos tipo array dentro de un archivo .JSON, a objetos que irán a ser las cartas de los decks de los jugadores. Para este propósito se decidió utilizar objetos tipo POJO, para poder hacer el uso de métodos de ciertas clases a través de otras clases.
Para empezar, se creo un objeto tipo TypeCarta, el cual va a dar forma a todos los atributos que tendrán las cada uno de las cartas, las cuales
vendrán en una array, los métodos de dicho objeto seran simples getters que retornaran un atributo de estas cartas, según sea cual se pida. En seguida habrá otra clase Cartas, el cual organizará los datos hacia los atributos de TypeCartas, haciendo que los objetos Cartas cuente con esos los atributos de TypaCartas, la misma contara con un metodo getTcarta(), quien retorna la variable tcarta, quien es tipo TypeCarta, su propósito es que se pueda acceder a los metodos de TypeCarta a traves de Cartas.
Posteriormente se crea el objeto Stack, quien será la estructura a partir de quien se creará los decks de los jugadores, para mas información sobre esta estructura, consulte en la sección de Estructuras de datos desarrolladas


# Uso de sockets para comunicación entre usuarios