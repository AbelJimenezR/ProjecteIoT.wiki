# PROJECTE IoT

## APLICACIÓ CONTRACK

L'aplicació CONTRACK permet fer un seguiment geolocalitzat de contenidors de transports i saber en temps real on es troba un determinat contenidor i a quina temperatura està el producte que transporta.
Contrack està programat amb el framework QT i realitza les comunicacions via MQTT i Lora i emmagatzema les dades a influxDB.
<br></br>
<br></br>
<br></br>

<p float="left" align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoQt.png" width="200" height="200" />
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoLora.png"  />
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoInfluxdb.png" height="200" width="340" />
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoMQTT.png" height="200" width="200" />

</p>
<br></br>
<br></br>
<br></br>

Els dispositius emprats són uns LoPy de la marca Pycom que disposen de comunicacions via bluetooth, wifi i Lora.
<br></br>
<br></br>
<br></br>

<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoPycom.png" width="400" />
</p>
<br></br>
<br></br>

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/lopy.jpg" height="200" />
</p>


<br></br>
<br></br>
<br></br>

Els Lopy estan muntats sobre una placa on, a més, hi ha un sensor bme280, una pantalla OLED ssd1306(per fer proves) in mòdul GPS GY-NEO6MV2. Els dos primers es comuniquen pel bus I2C, mentre que el GPS ho fa per UART.

<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/components.png" />
</p>
<br></br>
<br></br>

<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/placaMuntada.png" height="300" />
</p>
<br></br>
<br></br>

Les dades dels dispositius s'envien al backend de "The Things Network".
<br></br>
<br></br>
<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoTTN.jpeg" height="300" />
</p>

<br></br>
<br></br>
 
La gestió de les comunicacions es fa mitjançant node-red. És qui gestiona les peticions a la base de dades en funció del temes rebuts per mqtt.

<br></br>
<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/logoNodered.png" height="200" />
</p>

<br></br>
<br></br>

**Diagrama bàsic de funcionament**
<p align="center"  >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/diagramaBasic.png" />
</p>


