## Manual d'usuari

* [Pantalla d'inici](#pantalla-inici)
* [Pantalla principal](#pantalla-principal)
* [Pantalla nou contenidor](#pantalla-nou-contenidor)
* [Pantalla ubicació contenidor](#pantalla-ubicació-contenidor)
* [Pantalla ruta](#pantalla-ruta)


***

### Pantalla inici

Introduir les dades proporcionades pel subministrador del servei

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/pantallaInici.png" width="400" height="300"/>
</p>

***

### Pantalla principal

Un cop acreditats accedim a la pantalla principal de l'aplicació. Aquí trobarem una llista de tots els contenidors registrats que, en principi, estarà buida.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/pantallaPrincipal.png" width="400" height="300"/>
</p>

***

### Pantalla nou contenidor

Per afegir un nou contenidor cliquem el botó "Nou Contenidor".
Cal introduir una matrícula pel nou contenidor, així com el producte que contindrà durant el seu primer transport.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/afegirContenidor.png" width="400" height="300"/>
</p>

Un cop afegit tornem a la pantalla principal i ja tindrem disponible el contenidor creat.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/pantallaPrincipalContenidor.png" width="400" height="300"/>
</p>

***

### Pantalla ubicació contenidor

Si cliquem sobre el contenidor accedirem a les dades del mateix i la seva ubicació.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/mapaContenidorNoLocalitzat.png" width="400" height="300"/>
</p>

Podem veure l'avís de "Contenidor no localitzat". Això és degut a que el contenidor que acabem de crear encara no ha rebut cap dada sobre la seva localització.
Per a que un contenidor pugui ser localitzat i mostrar-se a l'aplicació s'hauran de complir dos requisits:
* **Matrícula**. La matrícula ha de respondre al patró "CT***", ja que aquesta és, al mateix temps, l'identificador del dispositiu instal·lat al contenidor real. En cas de voler modificar el patró s'haurà de posar en contacte amb el proveïdor del servei.
* **Dispositiu**: Que el dispositiu estigui instal·lat al contenidor real i estigui emetent dades correctament.
   
Un cop es rebin les dades podrem fer el seguiment del contenidor. En el cas de l'exemple, podem veure que el contenidor "CT001" es troba al Port de Barcelona.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/mapaContenidorLocalitzat.png" width="600" height="300"/>
</p>


Un cop tenim el contenidor localitzat tenim dues opcions. 
* **Nou transport.** Suposem que el nostre contenidor descarrega la benzina al Port de Barcelona i ja ha acabat el primer transport. Ara doncs, el carreguem amb gasoil i comencem un nou transport. L'identificador del transport s'actualitzarà automàticament.

<p float="left" align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/nouTransport.png" width="200" height="300" />

<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/mapaTransport2.png" width="400" height="300"/>
</p>

* **Veure ruta.** Amb aquesta opció podrem veure tot el recorregut que ha fet el contenidor durant un determinat transport. 

***

### Pantalla ruta

El contenidor "CT001" en el seu segon transport ha dut el gasoil fins a Tarragona. Aquesta és la ruta que ha seguit.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/mapaRutaTransport2.png" width="700" height="400"/>
</p>
*Les dades utilitzades per aquest exemple són orientatives.

<br></br>

Fent clic sobre qualsevol dels marcadors de la ruta obtindrem la informació del contenidor en aquell moment.

<p align="center">
<img src= "https://github.com/AbelJimenezR/ProjecteIoT/blob/master/recursos/imatgesManual/marcadorTransport2.png" width="700" height="400"/>
</p>

El programa carregarà automàticament la ruta de l'últim transport. Podem veure les rutes de transports anteriors indicant el seu identificador a la casella "Cerca transport". 

 
