# Flux nou contenidor
* [Flux nou contenidor](#flux-nou-contenidor)
* [Node mqtt](#node-mqtt)
* [Node json](#node-json)
* [Node influxdb](#node-influxdb)
* [Exemple de dades](#exemple-de-dades)


***

### Flux nou contenidor
El node "nouContenidor" està escoltant a l'espera de que l'aplicació enviï alguna dada. L'aplicació empaqueta les dades en format json i després les converteix en un array de bytes per a la seva transmissió. En rebre-les, node-red les converteix en un objecte json i les envia a la base de dades.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidor.png" height="200">
</p>
*En aquesta fase del projecte tant el broker mqtt com la base de dades influxdb estan allotjats a un equip personal i funcionen de manera local.
<br></br>
<br></br>

***

### Node Mqtt
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidorMqtt.png" height="250">

*Pel funcionament en producció de l'aplicació només caldrà substituir el servidor local pel servidor final on 
es trobi allotjat el servei node-red.
***

### Node json

Realitza la conversió de manera automàtica.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidorJson.png" height="250">

### Node influxdb
<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidorInflux.png" height="250">

 <p size="200">*Pel funcionament en producció de l'aplicació només caldrà substituir el servidor local pel servidor final on es trobi allotjat el servei influxdb.</p>


***
### Exemple de dades
Exemple de dades enviades per l'aplicació per crear un nou contenidor.
<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/exempleNouContenidor.png" height="100">

