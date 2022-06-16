Se incluyen las librerias de FreeRTOS y la queue
```py
#include <Arduino_FreeRTOS.h>
#include "queue.h"
```

Se crean las macros para la configuracion y el manejo de los pines, definimos como es que van a estar reaccionando los pines en las diferentes acciones.
```py
//macros para la configuración y manejo de pines
#define MakeInputPin(REG, PIN)       (REG &= (~(1 << PIN)))
#define MakeOutputPin(REG, PIN)      (REG |= (1 << PIN))
#define EnablePullUp(REG, PIN)       (REG |= (1 << PIN))
#define ReadInputPin(REG, PIN)       (REG & (1 << PIN))
#define WriteOutputPinLow(REG, PIN)  (REG &= ~(1 << PIN))
#define WriteOutputPinHigh(REG, PIN) (REG |= (1 << PIN))
#define ToggleOutputPin(REG, PIN)    (REG ^= (1 << PIN))
```

seguido de esto tenemos que declarar las especificaciones de la comunicacion serial, estas son importantes ya que si no coinciden con la configuracion la comunicacion no es efectiva.
```py
//declaraciones de la tasa de comunicación serial
#define F_CPU 16000000UL
#define USART_BAUDRATE 19200
#define UBRR_VALUE (((F_CPU / (USART_BAUDRATE * 16UL))) - 1)
```

creamos un retardo en milisegundos, el buffer para al comunicacion con el UART y un Handle para la funcionalidad de queue
```py
const unsigned int period = 25;

unsigned char mybuffer[25];

QueueHandle_t glob;
```
creamos el setup en donde iniciamos creando 2 tareas una para leer el boton y otra para clasificar los datos, se hacen las configuraciones del puerto serial y habilitamos TX Y RX. creamos un variable global de la 
