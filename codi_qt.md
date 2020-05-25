# Codi QT
[Codi QT](https://github.com/AbelJimenezR/ProjecteIoT/tree/master/Qt)

CONTRACK està programada amb el framework QT i fa servir qml per definir les interfícies d'usuari. 

Estructura:
<br></br>
<br></br>
<br></br>

<p align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/estructura.png" width="200" >
</kbd>

</p>

***

La classe contenidor és l'encarregada de crear la connexió mqtt. Aquí s'estableixen els paràmetres per la connexió amb el broker i els diferents temes de publicació i subscripció. Tant l'adreça del broker com el port estan definits de manera estàtica i no poden ser modificats per l'usuari. L'usuari tampoc pot modificar els temes de subscripció i publicació.

En iniciar l'aplicació es demana a l'usuari un nom d'usuari i una contrasenya. Aquestes dades estan definides pel programador i podran ser modificades per l'usuari en futures versions. L'usuari i contrasenya facilitat serveix per realitzar la connexió amb el broker, que no accepta connexions anònimes. 

La funció _setCredentials_ s'encarrega d'establir les dades introduïdes per l'usuari per realitzar la connexió.

<p align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/setCredentials.png" >
</kbd>
</p>

***

Un cop establerta la connexió, l'usuari publica al tema "demanaInici" que fa una crida a la base de dades per demanar el llistat de contenidors. En aquest punt també es fa la subscripció al tema "repContenidors" que rebrà la resposta de la consulta. 
<p float="left" align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/demanaInici.png" width="300" height="200">
</kbd>
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/subscribe.png" width="300" height="200">
<kbd>
</p>

La funció _subscribe_ per subscriuries als temes corresponents, rep com a paràmetre d'entrada una cadena de text amb el tema sol.licitat.


Amb aquesta crida només es recuperen els identificadors dels contenidors i serveix per omplir la llista de contenidors disponibles en iniciar l'aplicació. En rebre resposta del broker recorrem el missatge amb un bucle for, afegim les dades a la llista que que el qml farà servir com a model i s'emet un senyal per notificar els canvis.

<p align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/repContenidors.png">
</kbd>
</p>

***

Amb la llista ja creada, quan cliquem sobre un dels seus elements es publica al tema "demanaContenidorInici" l'identificador del contenidor. Aquest identificador es fa servir com a paràmetre de consulta a la base de dades. També quedem subscrits als temes "repContenidorInici" i "repContenidor". El primer depèn directament de la resposta de la base de dades que retornarà l'últim registre trobat per aquell contenidor, és a dir, el més recent, mentre que el segon actualitzarà l'estat del contenidor quan es rebin noves dades des del dispositiu. Les noves dades també quedaran registrades a influxdb.


<p float="left" align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/repContenidorInici.png" width="350" height="200">
</kbd>
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/repContenidor.png" width="300" height="200">
</kbd>
</p>

En rebre les dades, aquestes queden assignades a l'objecte contenidor corresponent i el mapa es mostrarà d'acord a les dades rebudes. 

<p float="left" align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/mapMarker1.png" width="200" height="200">
</kbd>
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/mapMarker.png" width="400" height="200">
</kbd>
</p>

La propietat "marker" de MapQuickItem és l'encarregada de col·locar la imatge del marcador al lloc corresponent del mapa. 

***

Per traçar la ruta d'un contenidor publiquem al tema "demanaContenidorHistoric" l'dentificador del contenidor i el l'identificador del transport. Aquest dos paràmetres es fan servir per la corresponent consulta a la base de dades. Tanmateix, quedem subscrits al tema "repContenidorHistoric" que rebrà la resposta de la base de dades i omplirà una llista que es farà servir com a model per omplir el "path" de _MapPolyline_. _MapPolyline_ és una classe de qml que permet dibuixar una línia entre diferents coordenades.

<p float="left" align="center">
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/map.png" width="300" height="250">
</kbd>
<kbd>
<img src="https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesCodiQt/polyline.png" width="350" height="250">
</kbd>
</p>











