# TTGO
Ttgo és un altre dispositiu amb connexió Lora i a diferència de LoPy es programa amb l'[IDE d'Arduino](https://www.arduino.cc/en/Main/Software).

Aquest dispositiu s'ha fet servir per fer proves obtenint els mateixos resultats que amb el LoPy però sense incloure el mòdul gps. Com a diferència destacable, remarcar que amb ttgo podem modificar l'spread factor de la transmissió, mentre que amb el LoPy no ho podem fer ja que, al crear la instància de Lora en mode LoraWan, el constructor ignora aquest valor i el deixa permanentment en 7. 

* [Pinout](#pinout)
* [Arxius](#arxius)
  * [Programa principal](#programa-principal)
  * [credentials.h](#credentials)
  * [pinMapping.h](#pinmapping)
* [Codis per a ttgo](https://github.com/AbelJimenezR/ProjecteIoT/tree/master/ttgo)

### Pinout
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttgo/ttgopinout.jpg" />
</p>

***

### Programa principal
Sobre el codi principal cortesia de [Jordi Binefa](https://github.com/jordibinefa), s'han hagut de fer algunes modificacions. Per poder connectar el dispositiu ttgo amb un nano-gateway s'han hagut de canviar les següents línies, ja que e nano-gateway és mono-canal.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttgo/ttgoMain.jpg" />
</p>

Per canviar l'spread factor s'ha de modificar la línia 505. 

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttgo/ttgoSF.jpg" />
</p>

***

### credentials
Hem de modificar les següents línies canviant-les per les nostres dades de connexió a TTN.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttgo/ttgoCredentials.jpg" />
</p>


***
