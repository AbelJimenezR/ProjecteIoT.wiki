# LoPy

* [Introducció](#introducció)
* [Actualització firmware](#actualització-firmware)
* [Programa principal](#programa-principal)
  * [Lora ABP](#abp)
  * [Lora OTAA](#otaa)
  * [Transmissió de dades](#transmissió-de-dades)
* [Codi LoPy](https://github.com/AbelJimenezR/ProjecteIoT/tree/master/LoPy)


***

### Introducció

LoPy és un mòdul de comunicació programable dissenyat per la companyia Pycom. És capaç d'establir comunicacions via wifi, bluetooth i Lora. El llenguatge de programació emprat és Micropython. Es pot consultar la seva API [aquí](http://docs.micropython.org/en/latest/).
<br></br>
<br></br>

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesWInici/lopy.jpg" width="300"/>
</p>

Per poder programar el mòdul LoPy necessitarem una placa on connectar-lo. Pycom comercialitza aquest tipus de plaques, però també se'n poden fer servir d'altres tipus.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/placaMuntada2.png" width="500"/>
</p>



Diagrames:
- [Pinout LoPy](https://docs.pycom.io/gitbook/assets/lopy-pinout.pdf).
- [Placa d'expansió](https://github.com/jordibinefa/IoT_ttnCat/blob/master/iot_01.pdf)
- [USB UART](https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/usbUart.png)

Software per treballar amb aquest dispositiu:
- [Pycom firmware tool](https://docs.pycom.io/gettingstarted/installation/firmwaretool/): Utilitat per actualitzar els dispositius pycom.
- [Visual Studio Code](https://code.visualstudio.com/) i Pymark: Pymark és un plugin creat per Pycom per facilitar la programació dels seus dispositius. Està disponible per Atom i per Visual Studio Code.

 ***

### Actualització firmware
El primer pas abans de programar el mòdul és actualitzar el firmware a l'última versió. Amb l'actualització del firmware també s'actualitza la versió de Micropython, fet que permet l'accés a totes les biblioteques. Val a dir però, que amb la darrera versió del firmware, la 1.20.2.rc7, ha estat impossible la posada en funcionament del dispositiu amb el programari necessari. Finalment s'ha optat per fer servir la versió 1.20.0.rc13.

Per poder actualitzar el dispositiu cal descarregar l'eina [Pycom firmware tool](https://docs.pycom.io/gettingstarted/installation/firmwaretool/). Existeixen versions per Windows, Mac i Linux. Les dues primeres funcionen sense problema, però la versió per a Linux no és operativa en mode interfície gràfica, al menys sobre un debian 10. És per això que l'actualització del firmware s'ha realitzat per terminal. Els firmwares es poden descarregar des d'aquesta [pàgina](https://software.pycom.io/downloads/pybytes/LoPy.html)

Si treballem amb Linux, per poder comunicar-nos amb el dispositiu pel port usb, hem d'afegir l'usuari al grup dialout.

_sudo usermod -a -G dialout $USER_
 
Un cop descarregat el firmware desitjat i connectat el dispositiu a l'ordinador executem _pycom-fwtool-cli list_ per obtenir-ne el port.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/updateFirm1.png" height="30" />
</p>

Ara ja el tenim ubicat però encara falta una altre pas per poder actualitzar el dispositiu. L'hem d'iniciar en mode bootloader. Per fer això hem de connectar els pins GND i G23(P2). Algunes plaques disposen d'un botó per a realitzar aquesta operació, en el nostre cas però, haurem de canviar de posició un jumper.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/bootModes.png" width="600"/>
</p>


Ara sí, connectem el dispositiu a l'ordinador, premem el botó reset(no hi ha pèrdua, només en té un) i procedim a l'actualització. Aquest procés serveix tant per fer upgrade com per fer downgrade. Cal tenir en compte que el firmware ha de ser un arxiu tar.

_pycom-fwtool-cli -v -p /port del dispositiu/ flash -t /ruta on es troba el firmware_/
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/updateFirm2.png" width="500"/>
</p>

***

### Programa principal
El programa que permet comunicar el LoPy amb Lora enviant la temperatura i la localització té la següent estructura.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/lopyPrincipal.png" width="300"/>
</p>

L'arxiu boot.py és el primer que llegeix el dispositiu en iniciar-se. Està buit perquè no el necessitem.

A l'arxiu main.py, el segon arxiu que llegeix el dispositiu en iniciar-se conté el codi principal per l'execució del programa.

EL primer que fa és iniciar els dispositius auxiliars. El sensor bme280, la pantalla oled ssd1306 i el gps GY-NEO6MV2. El funcionament d'aquests tres elements depèn de les biblioteques bm280.py, ssd1306.py i micropyGPS.py respectivament i que, per tant, s'han d'importar.

El sensor i la pantalla oled es comuniquen pel bus I2C mentre que el gps ho fa per UART per tant hem de fer la importació d'aquestes dues classes. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/auxiliars.png" width="500"/>
</p>

A continuació es prepara la connexió amb Lora. Aquesta connexió es pot realitzar de dues maneres diferents, OTAA i ABP. El codi per a cada tipus de connexió varia lleugerament. 

***

### ABP

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/loraABP.png" width="500"/>
</p>
En aquest codi cal destacar les línies destinades als canals. Degut a problemes de cobertura Lora, la majoria de proves s'han realitzat mitjançant un segon LoPy com a nano-gateway. El nano-gateway només permet comunicacions per un únic canal, per això els canals afegits tenen tots la mateixa freqüencia. Amb una comunicació amb un gateway normal no caldrien les línies de codi de la 40 a la 47.

Els paràmetres necessaris per a poder realitzar la connexió ABP són dev_addr, nwk_swkey i app_swkey, tots tres ens són donats per TTN en fer el registre del dispositiu i estan definits a l'arxiu config.py. Aquest arxiu també conté els valors TX, RX i baudrate per a la inicialització del gps i els valors per a la connexió OTAA.

**NOTA:** En crear la instància de Lora podríem definir més paràmetres, entre ells l'spread factor, per determinar la velocitat de la transmissió. El problema és que si creem la instància en mode "LoRaWAN" aquest paràmetre serà ignorat pel constructor i el deixarà en 7.

_config.py_
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/configPy.png" width="500"/>
</p>

***

### OTAA

La principal diferència entre OTAA i ABP és que en la primera es fa una petició de connexió al gateway i si és acceptada, aquest respon assignant una adreça pel dispositiu, mentre que en la connexió ABP la adreça és fixa i s'ha d'especificar en la petició de connexió. Aquesta diferència es tradueix al codi de la següent manera.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/loraOtaa.png" width="500"/>
</p>

***

### Transmissió de dades

La resta de codi és un bucle infinit que llegeix les dades del sensor i del gps i les prepara per la transmissió, impressió en pantalla i visualització a la pantalla oled. L'enviament de les dades només es realitzarà si el gps està rebent una localització vàlida. 

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/mainWhile.png" width="500"/>
</p>

L'arxiu tools.py conté una funció que rep els valors del gps i el bme280 i retorna un array de bytes adeqüat per a la transmissió via Lora.

_tools.py_
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesLopy/toolsPy.png" width="500"/>
</p>

***

