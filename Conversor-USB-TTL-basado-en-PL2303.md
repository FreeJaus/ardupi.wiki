# Conversor USB-TTL basado en PL2303

El modelo con el que se han realizado las pruebas es el siguiente (no dispone de línea DTR y provee tanto 5.0v como 3.3v):
* https://d3s5r33r268y59.cloudfront.net/88221/products/thumbs/2014-04-30T14:18:52.571Z-PL2303_1.jpg.855x570_q85_pad_rcrop.jpg
* http://cdn.hobbyking.com/hobbyking/store/catalog/26918-1.jpg

En Windows, al conectar el conversor y buscar automáticamente el driver, se crea un puerto virtual COMX.
Si no encuentra el driver: http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41

El programa RealTerm nos permite realizar comunicaciones de diferentes tipos a través del puerto serie.
* http://realterm.sourceforge.net/
* http://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter

## Comprobación de funcionamiento

USB-TTL

3.3v -
5.0v -
 TXD -|
 RXD -|
 GND -

Conectamos un conversor al PC, con un cable unimos los pines TXD y RXD. Abrimos RealTerm, y tras seleccionar el puerto adecuado, enviamos caracteres en modo ASCII desde la pestaña "Send". Si el dispositivo funciona correctamente y hemos escogido el puerto adecuado, debería mostrarse en pantalla el texto enviado. Por defecto RealTerm no muestra el texto que se ha enviado, por lo que el hecho de mostrarse indica que la información:

- Se ha transmitido a través del puerto virtual COMX al USB.
- Se ha convertido a formato TTL y se ha enviado por TXD.
- Se ha recibido a través de RXD el contenido enviado en formato TTL.
- Se ha convertido a USB y se recibido a través del puerto virtual COMX.

## Comunicación serie entre dos PCs

USB-TTL   USB-TTL

3.3v -  - 3.3v
5.0v -  - 5.0v
 TXD -\-- TXD
 RXD -/-- RXD
 GND ---- GND

Conectamos un conversor en cada PC y unimos directamente los pines GND y de forma cruzada los pines TXD y RXD. Abrimos RealTerm en ambos equipos, y tras seleccionar el puerto adecuado en cada uno de ellos (no tiene por qué ser el mismo), enviamos caracteres del mismo modo que en la comprobación de funcionamiento. En este caso, el contenido enviado desde un equipo se mostrará en la terminal del otro.

## Programación de Arduino Pro Mini (con bootloader precargado)

El número y orden de los pines no coincide, por lo que debe prestarse atención al realizar las conexiones. En el apartado "reinicio automático" se analiza más en profundidad este hecho.

El Arduino Pro Mini dispone de un cabezal de seis pines en uno de sus laterales pensado para su programación. Siguiendo el ejemplo del caso anterior, conectamos directamente los pines GND del conversor y el cabezal mencionado. Asimismo, unimos de forma cruzada los pines RX y TX. Por último, conectamos VCC al pin 5.0v o 3.3v, dependiendo del modelo concreto de Arduino Pro Mini utilizado (en estas pruebas se ha utilizado el de 5v y 16MHz con microcontrolador ATMEGA 328P). Podemos utilizar un conector de tres pines para conectar VCC/TX/RX y un cable adicional para conectar GND (que esta en otra posición).

NOTA: no se han analizado las implicaciones de utilizar un modelo con frecuencia de reloj diferente (8MHz o 20MHz). En el caso de la alimentación, los niveles TTL son válidos en cualquiera de los casos.

ProMini USB-TTL

BLK --- GND (falta añadir explicación, ¿por qué?)
GND --- GND
VCC --- 5.0v
RXI --- TXD
TXO --- RXD
GRN -       (falta añadir explicación, ¿debería fijarse a GND o VCC? ¿qué efectos puede tener dejarlo al aire?)
 
El bootloader es un pequeño fragmento de software que se inicializa en primer lugar tras arrancar el dispositivo (o al reiniciarlo). En el caso de Arduino, el bootloader decide entre cargar un nuevo "sketch" a través de los puertos RX y TX (uart) o ejecutar directamente el "sketch" contenido en memoria (programado previamente). Por lo tanto, cada vez que se requiere cargar un nuevo sketch es necesario mantener activo el reset justo hasta que se inicie la transferencia, de forma que al arrancar el Arduino Pro Mini lo primero que vea el bootloader sea una petición de escritura. El proceso de escritura de un sketch acepta cierta latencia (espera un tiempo determinado para que el Arduino pueda responder), pero requiere atención. Si soltamos el botón de reset antes de tiempo, el Arduino cargará el programa previamente grabado, ignorando la petición de escritura. Si, por el contrario, mantenemos el reset pulsado demasiado tiempo, el proceso de programación entenderá que no hay ningún Arduino disponible y mostrará un error de comunicación.

### Reinicio automático

El pin GRN del cabezal de seis pines en el Arduino Pro Mini sirve para reiniciar automáticamente el dispositivo cuando se va a realizar la programación de un sketch. Para utilizarlo es necesario que el conversor USB-TTL utilizado provea una señal denominada DTR, sincronizada debidamente con la transferencia a realizar. En el caso del PL2303, esta señal se encuentra en el pin 2 del integrado, pero no se facilita en el cabezal de cinco pines. Si disponemos de un soldador, un condensador y cierta habilidad con componentes SMD, podemos soldar una de las patillas del condensador al pin 2 del integrado y conectar la otra al ping GRN del Arduino. De esta manera evitaremos tener que pulsar manualmente el botón de reset y prestar atención al momento adecuado en que soltarlo.

En el siguiente enlace se puede ver un ejemplo en el que se ha cortado la pista del pin 3.3v del conversor y se ha aprovechado ese pin para conectac el condensador: http://forum.arduino.cc/index.php?topic=137772.0
