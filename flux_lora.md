# Flux Lora

Aquest flux és l'encarregat de gestionar les dades que els diferents dispositius envien a través de Lora. 
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora.png" />
</p>

Per fer-ho més entenedor hem dividit el flux en dues parts.
* [Flux Lora 1](#flux-lora-1)
* [Flux Lora 2](#flux-lora-2)

***

## Flux Lora 1
S'encarrega de rebre el missatge tramés per un dispositiu a través de Lora i manipular les dades per obtenir els valors desitjats i en el format apropiat.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLora1.png" 0"/>
</p>

* [Node mqtt](#node-mqtt)
* [Dades rebudes](#dades-rebudes)
* [Repartidor](#repartidor)
* [Node switch](#node-switch)
* [Conversió payload_raw](#conversió-payload_raw)




***

### Node mqtt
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

### Dades rebudes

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
### Repartidor
La funció repartidor agafa l'objecte missatge rebut del dispositiu en format json i en separa els elements, retornant per a cada un d'ells una parella clau-valor, on clau serà el "topic" i valor el "payload".

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraRepartidor.png" width="400"/>
</p>

Sortida de la funció "Repartidor"
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSortidaRepartidor.png" width="400"/>
</p>

***

### Node switch
Distribueix els valors obtinguts de la funció "Repartidor" en funció del topic especificat.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSwitch.png" width="400"/>
</p>

***
### Conversió payload_raw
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
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSortidaHextoString.png" width="400"/>
</p>

Amb el node "split" l'únic que fem es agafar els tres valors retornats per la funció anterior i separar-los per poder unir-los després de manera individual, amb altres valors, al missatge final que s'enviarà a l'aplicació i la base de dades.
<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraSplit1
.png" width="400"/>
</p>


***

## Flux Lora 2

