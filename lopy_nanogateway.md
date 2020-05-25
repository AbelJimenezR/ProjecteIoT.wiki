# LoPy nano-gateway

* [Codi nano_gateway](https://github.com/AbelJimenezR/ProjecteIoT/tree/master/LoPy_nanogateway)

La manera per transmetre dades amb Lora si no tenim cobertura, i no disposem d'un gateway que ens donaria aquesta cobertura, és crear el nostre propi nano-gateway. Un nano-gateway consisteix en un dispositiu amb connectivitat Lora que connectat a una xarxa wifi farà de punt de recepció i transmissió de dades. El dispositiu que hem fet servir per programar el nostre nano-gateway és un LoPy.

L'estructura del programa és la següent.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/nanoGateway/estructura.png" />
</p>

Els codis són els que estan publicats a la pàgina de Pycom que ens proporciona tot el necessari per a la configuració d'un nano-gateway. Així doncs, només haurem de fer alguns petits canvis perquè tot funcioni correctament. L'arxiu config.py és l'únic que haurem de modificar.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/nanoGateway/configPy.png" />
</p>

Per poder registrar un gateway a TTN l'hem d'identificar de manera unívoca. La solució proposada per Pycom és la següent.
La línia 4 del codi llegeix la MAC del router i la línia 6 agafa aquesta mac i construeix un identificador pel nano_gateway amb els tres primer bytes de la mac, seguit per dos bytes introduïts pel programador, i els tres últims bytes de la MAC. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/nanoGateway/euiGateway.png" />
</p>

Introduïm les credencials d'accés al router on connectarem el nano_gateway a les línies 14 i 15.

La línia 18 determina la freqüencia de la transmissió que, per Europa, és 868.1.

La línia 19 ens permet modificar l'spread factor. Aquest és un paràmetre que només accepta valors entre 7 i 12 i,juntament amb el "data rate"(línia20), determina la velocitat de la transmissió. Amb un sf de 7 la transmissió serà molt ràpida però, per contra, el seu abast serà curt. Amb un sf de 12, la transmissió serà més lenta i el seu abast força més gran. Això implica que un transmissió més lenta estarà més temps a l'aire i per tant estarem ocupant la xarxa més estona. Un missatge tramés amb un sf de 7 pot estar a l'aire al voltant d'uns 30-50 mili-segons. Un missatge amb un sf de 12 pot arribar als 2.5 segons.Cal recordar que al ser una xarxa d'us públic el temps de connexió està limitat i hem d'anar amb compte amb com el gestionem. 

