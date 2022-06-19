Instalamos las librerías para la comunicación serial y la comunicación con la pantalla oled, declaramos las funciones para las comunicaciones

```self.ser=serial.Serial(port='/dev/ttyACM0', baudrate=19200, timeout=1)
   self.oled = i2c(port=1, address=0x3C)```

Declaramos las canciones y los datos (artista, archivo wav y nombre de la canción) en una matriz para poder acceder por medio de las funciones dentro del código
Realizamos la interfaz gráfica usando la librería de PyQt5 y la generamos en python declarando los botones y sus funciones, cambio de canción, play, pausa, aleatorio usando QWidgets y las asociamos a las funciones qeu ejecutan la acción que les corresponde.

```playBtn = QtWidgets.QPushButton(widgets)
   playBtn.setGeometry(QtCore.QRect(450, 465, 125, 125))
   playBtn.setStyleSheet("image: url(../botones/play.png)")
   playBtn.clicked.connect(self.play)```

Pusimos funciones para que se generaran las acciones sin importar si se usaba el mouse para presionar los botones o si se enviaban por medio de el teclado matricial.
Los datos para la lectura del teclado matricial se ponen como b'' ya que el teclado los envía con ese formato y se utitilizan así para poder leerlos y que se ejecuten las funciones a las que corresponden.

