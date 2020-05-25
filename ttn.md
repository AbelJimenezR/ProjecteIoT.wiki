# The Things Network

* [Introducció](#introducció)
* [Nova aplicació](#nova-aplicació)
* [Nou dispositiu](#nou-dispositiu)
* [Nou gateway](#nou-gateway)

***

### Introducció

The Things Network és una xarxa de dades d'Internet de les coses que utilitza la tecnologia de xarxa LoraWan per proporcionar connectivitat sense fils de baixa potència i llarg abast. A grans trets, els components que en formen part són els següents:
* **Nodes:** Són els dispositius que recullen dades i les envien amb una senyal de ràdio. En aquest projecte els nodes són els dispositius LoPy.
* **Gateways:** Són les antenes que reben i envien dades als nodes. Aquestes antenes estan connectades a internet i es comuniquen amb els servidors de The Things Network.
* **Backend:** Enruta missatges des dels Nodes a l'Aplicació correcta, d’anada i tornada.
* **Aplicació:** Es connecta als servidors de The Things Network per rebre’n missatges i enviar-los als diferents nodes.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/esquema.png" />
</p>

***
### Nova aplicació

Per poder connectar-se a la xarxa LoraWan el primer que s'ha de fer és crear un compte d'usuari a [thethingsnetwork.org](https://www.thethingsnetwork.org/). Un cop el tenim creat podem accedir a la consola per crear aplicacions i gateways.
Començarem creant una aplicació. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/crearApp.png" />
</p>
Només caldrà que omplim els dos primers camps. La id serà el nom que identifiqui el projecte.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/crearApp2.png" />
</p>
Ja tenim la nostra aplicació creada.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/crearApp3.png" />
</p>

***

### Nou dispositiu 

Ara toca registrar un nou dispositiu. Per fer-ho ens dirigim a la secció "Devices"
<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/crearApp4.png" />
</p>
L'únic camp que hem d'omplir és el d'identificador del dispositiu. Aquest nom ha de ser el mateix que fem servir a l'aplicació per identificar els contenidors.
<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/crearApp5.png" />
</p>

Amb el dispositiu creat podem accedir a la seva configuració per modificar el mètode de connexió. Podem triar entre ABP i OTAA. A la vista general del dispositiu trobarem tots els paràmetres necessaris per connectar els dispositius físics amb el backend.
<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/ttn/crearApp6.png" />
</p>

***

### Nou gateway

***
