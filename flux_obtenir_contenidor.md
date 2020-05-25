# Flux obtenir contenidor
[Codi](https://github.com/AbelJimenezR/ProjecteIoT/blob/master/NodeRed/flux_obtenir_contenidor.json)

Aquest flux rep al tema "demanaContenidorInici" l'identificador d'un contenidor i el fa servir com a paràmetre en la consulta a la base de dades. Així aconseguim les dades per mostrar el contenidor al mapa en iniciar l'aplicació. 
El mapa s'anirà actualitzant amb les dades del dispositiu corresponent a mida que vagin arribant. Aquesta actualització però, està controlada per un altre flux.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrDemanaContenidorInici.png" width="600"/>
</p>


<details><summary>Funció prepara consulta</summary>

***

La funció "Prepara consulta" agafa l'identificador del contenidor publicat per l'aplicació i crea una consulta vàlida per a influxdb amb l'identificador com a condició de cerca. El resultat l'emmagatzema a "msg.query".

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrPreparaConsulta.png" width="600"/>
</p>

***

</details>

<details><summary>Node Consulta</summary>

***

El node "consulta" realitza la petició a la base de dades amb la sentència preparada a la funció "Prepara Consulta"

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrConsulta.png" width="400"/>
</p>

*** 

</details>

<details><summary>Exemple de resposta</summary>

***

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrExempleContenidorInici.png" height="200"/>
</p>

***

</details>

