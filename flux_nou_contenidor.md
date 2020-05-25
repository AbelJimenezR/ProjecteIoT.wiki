# Flux nou contenidor
[Codi](https://github.com/AbelJimenezR/ProjecteIoT/blob/master/NodeRed/flux_nou_contenidor.json)

El node "nouContenidor" està escoltant a l'espera de que l'aplicació enviï alguna dada. L'aplicació empaqueta les dades en format json i després les converteix en un array de bytes per a la seva transmissió. En rebre-les, node-red les converteix en un objecte json i les envia a la base de dades.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidor.png" height="200">
</p>
*En aquesta fase del projecte tant el broker mqtt com la base de dades influxdb estan allotjats a un equip personal i funcionen de manera local.
<br></br>
<br></br>


<details><summary>Node Mqtt</summary>

***

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidorMqtt.png" height="250">

*Pel funcionament en producció de l'aplicació només caldrà substituir el servidor local pel servidor final on 
es trobi allotjat el servei node-red.

***
</details>

<details><summary>Node json</summary>

***

Realitza la conversió de manera automàtica.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidorJson.png" height="250">

***

</details>

<details><summary>Node influxdb</summary>

***

<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrNouContenidorInflux.png" height="250">

 <p size="200">*Pel funcionament en producció de l'aplicació només caldrà substituir el servidor local pel servidor final on es trobi allotjat el servei influxdb.</p>

***

</details>

<details><summary>Exemple de dades</summary>

***

Exemple de dades enviades per l'aplicació per crear un nou contenidor.
<p align="center" >
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/exempleNouContenidor.png" height="100">

***

</details>

