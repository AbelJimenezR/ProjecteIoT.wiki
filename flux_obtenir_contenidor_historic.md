# Flux obtenir contenidor històric

Amb aquest flux recuperem un array de contenidors en funció de les variables publicades per l'aplicació al tema "demanaContenidorHistòric". Les variables corresponen a l'identificador del contenidor i l'identificador del transport. D'aquesta manera l'aplicació podrà traçar la ruta del contenidor al mapa.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxHistoric.png" width="700"/>
</p>

* [Funció prepara consulta](#funció-prepara-consulta)
* [Node consulta](#node-consulta)
* [Exemple de resposta](#exemple-de-resposta)


 ***

### Funció prepara consulta

La funció "Prepara consulta" agafa l'identificador del contenidor i l'identificador del transport publicat per l'aplicació i crea una consulta vàlida per a influxdb amb els dos valors com a condició de cerca. El resultat l'emmagatzema a "msg.query".

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrHistoricPreparaConsulta.png" width="600"/>
</p>

***

### Node Consulta

El node "consulta" realitza la petició a la base de dades amb la sentència preparada a la funció "Prepara Consulta"

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrConsulta.png" width="400"/>
</p>

*** 

### Exemple de resposta

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxHistoricExemple.png" height="300"/>
</p>
