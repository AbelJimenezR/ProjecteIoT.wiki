# PROJECTE IoT

## APLICACIÓ CONTRACK

**L'aplicació CONTRACK permet fer un seguiment geolocalitzat de contenidors de transports i saber en temps real on es troba un determinat contenidor i a quina temperatura està el producte que transporta.**
**Contrack està programat amb el framework QT i realitza les comunicacions via MQTT i Lora i emmagatzema les dades a influxDB.**

La aplicación CONTRACK permite el seguimiento geolocalizado de contenedores de transporte y saber en tiempo real donde se encuentra un determinado contenedor y a que temperatura está el producto que transporta.
Contrack está programado con el framework QT y realiza las comunicaciones via MQTT y Lora y almacena los datos en influxdb.

_The CONTRACK application allows geolocalized tracking of transport containers and know in real time where a certain container is and at what temperature the product it transports is. Contrack is programmed with the QT framework and performs communications via MQTT and Lora and stores the data in influxdb._

<br></br>
<br></br>
<br></br>

<p float="left" align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoQt.png" width="200" height="200" />
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoLora.png"  />
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoInfluxdb.png" height="200" width="340" />
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoMQTT.png" height="200" width="200" />

</p>
<br></br>
<br></br>
<br></br>

**Els dispositius emprats són uns LoPy de la marca Pycom que disposen de comunicacions via bluetooth, wifi i Lora.**

Los dispositivos utilizados son unos LoPy de la marca Pycom que disponen de conexiones bluetooth, wifi y Lora.

_The devices used are Pycom brand LoPy that have bluetooth, wifi and Lora connections._

<br></br>
<br></br>
<br></br>

<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoPycom.png" width="400" />
</p>
<br></br>
<br></br>

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/lopy.jpg" height="200" />
</p>


<br></br>
<br></br>
<br></br>

**Els Lopy estan muntats sobre una placa on, a més, hi ha un sensor bme280, una pantalla OLED ssd1306 i un mòdul GPS GY-NEO6MV2. Els dos primers es comuniquen pel bus I2C, mentre que el GPS ho fa per UART.**

Los LoPy están montados sobre una placa donde, además, hay un sensor bme280, una pantalla OLED ssd1306 y un módulo GPS GY-NEO6MV2. Lod dos primeros se comunican por el puerto bus I2C, mientras que el segundo lo hace por UART.

_The LoPy are mounted on a board where, in addition, there is a bme280 sensor, an OLED ssd1306 screen and a GY-NEO6MV2 GPS module. The first two communicate through the I2C bus port, while the second does it through UART._


<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/components.png" />
</p>
<br></br>
<br></br>

<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/placaMuntada.png" height="300" />
</p>
<br></br>
<br></br>

**Les dades dels dispositius s'envien al backend de "The Things Network".**

Los datos del dispositivo se envian al backend de "The Things Network".

_The data from the device is sent to the backend of "The Things Network"._


<br></br>
<br></br>
<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoTTN.jpeg" height="300" />
</p>

<br></br>
<br></br>
 
**La gestió de les comunicacions es fa mitjançant node-red. És qui gestiona les peticions a la base de dades en funció del temes rebuts per mqtt.**

La gestión de las comunicaciones se realiza mediante node-red. Se encarga de de tramitar las peticiones a la base de datos de los temas publicados por mqtt.

_Communications management is done through node-network. It is responsible for processing requests to the database of topics published by mqtt._

<br></br>
<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/logoNodered.png" height="200" />
</p>

<br></br>
<br></br>

**Diagrama bàsic de funcionament**

Diagrama básico de funcionamiento

_Basic operating diagram_


<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/diagramaInici.png" />
</p>


