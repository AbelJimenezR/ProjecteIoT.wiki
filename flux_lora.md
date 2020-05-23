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

### Dades rebudes

Exemple de dades rebudes des d'un dispositiu.

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxLoraDadesRebudes.png" width="400"/>
</p>

*** 

### Exemple de resposta

<p align="center">
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesNodered/nrFluxHistoricExemple.png" height="300"/>
</p>

***

## Flux Lora 2

