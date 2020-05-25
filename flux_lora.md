# Flux Lora
[Codi](https://github.com/AbelJimenezR/ProjecteIoT/blob/master/NodeRed/flux_lora.json)

Aquest flux és l'encarregat de gestionar les dades que els diferents dispositius envien a través de Lora. Cada cop que arriba un nou missatge aquest es processa i, d'una banda es publica la resposta per actualitzar l'aplicació en temps real, i de l'altra es guarden les dades a influxdb.
Els missatges no són idèntics ja que el que s'envia a la base de dades no inclou la data i hora. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora.png" />
</p>

Per fer-ho més entenedor hem dividit el flux en dues parts.
* [Flux Lora 1](#flux-lora-1)
* [Flux Lora 2](#flux-lora-2)
* [Funció join](#funció-join)


***

## Flux Lora 1
S'encarrega de rebre el missatge tramés per un dispositiu a través de Lora i manipular les dades per obtenir els valors desitjats i en el format apropiat.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora1.png" />
</p>

<details><summary>Node mqtt</summary>

***

Aquí és on s'ha de configurar la connexió amb Lora. El broker ha de ser el que apareix a l'exemple següent.
Pel que fa al topic, en primer lloc hem d'especificar l'identificador de l'aplicació creda a TTN, seguida de la paraula "devices" i a continuació l'identificador del dispositiu creat a TTN. Per rebre els missatges de qualsevol dispositiu fem servir el símbol "#".

<p float="left" align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora1Mqtt1.png" height="250"/>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora1Mqtt2.png" height="250"/>
</p>

L'usuari ha de ser l'identificador del projecte creat a TTN i el password el facilitat per TTN a l'apartat "ACCES KEYS".

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora1Mqtt3.png" width="400"/>
</p>

***

</details>



<details><summary>Dades rebudes</summary>

***

Exemple de dades rebudes des d'un dispositiu.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraDadesRebudes.png" height="300"/>
</p>
Totes aquestes dades són les que es reben en cada transmissió Lora. D'entre totes elles cal destacar el "payload_raw". Aquí és on es troba el missatge enviat pel dispositiu, en el nostre cas, temperatura, latitud i longitud. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraPayloadRaw.png" />
</p>
TTN envia el "payload_raw" codificat en base 64, ja que alguns sistemes podrien llegir de manera incorrecte el missatge en cadena de bytes interpretant salts de línia on no corresponen.  

***

</details>

<details><summary>Repartidor</summary>

***

La funció repartidor agafa l'objecte missatge rebut del dispositiu en format json i en separa els elements, retornant per a cada un d'ells una parella clau-valor, on clau serà el "topic" i valor el "payload".

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraRepartidor.png" width="400"/>
</p>

Sortida de la funció "Repartidor"
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSortidaRepartidor.png" width="400"/>
</p>

***

</details>


<details><summary>Node switch</summary>

***

Distribueix els valors obtinguts de la funció "Repartidor" en funció del topic especificat.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSwitch.png" width="400"/>
</p>

***

</details>

<details><summary>Conversió payload_raw</summary>

***

TTN ens ha retornat el missatge que conté les dades enviades pel dispositiu Lopy codificades en base 64. Cal doncs descodificar-les.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraConversi%C3%B3.png" width="400"/>
</p>
Node-red disposa d'un node per realitzar aquesta operació. [Node-red base64](https://flows.nodered.org/node/node-red-node-base64)
Un cop decodificat, ja tornem a tenir el missatge tal qual el va enviar el dispositiu LoPy.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraPRDecodificat.png" height="300"/>
</p>
Ara cal transformar aquestes dades per obtenir un missatge una mica més entenedor per al conjunt d'éssers humans. Ho farem amb la següent funció.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraBytesToString.png" width="700"/>
</p>
I aquesta és la sortida de la funció.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSortidaHextoString.png" />
</p>

Amb el node "split" l'únic que fem es agafar els tres valors retornats per la funció anterior i separar-los per poder unir-los després de manera individual, amb altres valors, al missatge final que s'enviarà a l'aplicació i la base de dades.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSplit1.png" width="400"/>
</p>

***

</details>

<details><summary>Obtenir data i hora</summary>

***

A les metadades que rebem del missatge de Lora s'hi troben l'hora i la data exacta en que s'ha realitzat la transmissió. Farem servir aquestes dades doncs, per determinar la data i l'hora de la darrera localització d'aquest contenidor.
 <p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraMetadades.png" width="400"/>
</p>
La funció "Repartidor Metadades" agafa l'objecte metadata rebut del switch en format json i en separa els elements, retornant per a cada un d'ells una parella clau-valor, on clau serà el "topic" i valor el "payload". 

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nfFluxLoraRepartidorMetadades.png" width="400"/>
</p>

Amb el switch ens quedarem només amb l'objecte "gateway" que és on es troben les dades que ens interessen.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSwitchMetadades.png" width="400"/>
</p>
La funció "Topic Time" ens retornarà la data i l'hora de la transmissió en format UTC.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraFuncioTopicTime.png" width="400"/>
</p>
Posteriorment, aquest valor s'unirà al missatge final.

***

</details>


<details><summary>Topic ID</summary>

***

Agafem l'dentificador del contenidor, el passem a majúscules(TTN no permet que els identificadors comencin per majúscules) i el retornem per unir al missatge final.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraTopicId.png" width="400"/>
</p>

***

</details>

<details><summary>Missatge final</summary>

***

Agafem els topics i els valors obtinguts anteriorment per crear un únic missatge.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraMissatgeFinal1.png" height="300"/>
</p>
I aquesta és la sortida
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraMissatgeFinal1Sortida.png" />
</p>
</details>

***

## Flux Lora 2
Amb aquest node recuperem l'identificador de transport i el producte del contenidor sol·licitat. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora2.png" />
</p>

<details><summary>Prepara Consulta</summary>

***

La funció "Prepara consulta" demana a la base de dades el producte i l'identificador de transport de l'últim registre del contenidor que ha enviat les dades a través de Lora.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraPreparaConsulta2.png" />
</p>

***

</details>

<details><summary>Missatge final</summary>

***

La consulta ens retorna un array que, a més, inclou el timestamp de la inserció a la base de dades. Per defecte totes les consultes a influxdb inclouen aquest camp. Amb el primer split ens quedem amb l'objecte que hi ha a la primera (i única) posició de l'array. Amb el segon, separem els valors de l'identificador de transport i el producte, que enviem al switch, per unir-los per separat al missatge final.
Aquest és el resultat.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraMissatgeFinal2Sortida.png" />
</p>

***

</details>

***

## Funció join
Aquesta funció uneix els missatges rebuts en un de sol en parelles clau-valor i no retornarà res fins que no rebi totes les parts que se li especifiquin.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraJoin.png" />
</p>

