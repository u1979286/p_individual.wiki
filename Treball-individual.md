Benvingut a la Wiki del joc, on trobaràs informació detallada sobre la descripció, el disseny del joc i les parts més rellevants de la seva implementació. A continuació, es presenta una visió general del contingut de cada secció.

## **I. Introducció**
Aquest joc està inspirat en els jocs de taula de 'memory' on el jugador ha d'utilitzar la memòria i la lògica per arribar el més lluny possible en el joc. L'objectiu d'aquest joc és oferir una experiència entretinguda i desafiadora als jugadors.


## **II. Descriure el disseny del joc**
**Jugar:**

Mode 1: Aquest mode de joc permet als jugadors triar un nombre de cartes i una dificultat per jugar el nivell. El repte és memoritzar la ubicació de les cartes i trobar les parelles corresponents.

Mode 2: Aquest mode de joc ofereix un repte continu. Després de superar un nivell, la dificultat augmenta i es carrega un altre nivell amb més desafiaments. A mesura que es progressa, les cartes es tornen més nombroses, els temps per resoldre el joc disminueixen i les penalitzacions augmenten.

**Puntuació:**

Un rànquing dels deu millors jugadors del mode 2 amb la puntuació més alta.

**Opcions:**

Lloc on es pot canviar la dificultat d'entrada del mode 2.

**Carregar:**

Serveix per carregar una partida començada que anteriorment s'ha guardat.

**Sortir:**

Per sortir de la pàgina. 


**## III. Descriure les parts més rellevants de la implementació**
En aquesta secció, s'expliquen les parts més rellevants de la implementació del joc. Aquesta secció es divideix en subseccions per a cada part clau:

Part de disseny: He replicat el joc desenvolupat a teoria i he afegit els modes de joc especificats. Això implica treballar amb algoritmes de generació de cartes, establir les dificultats i configurar el sistema de puntuació.

Part artística: Utilitzant CSS, he creat un estil coherent per a tot el joc. S'han aplicat estils visuals a les cartes, els botons i altres elements per a una millor experiència estètica.


**## IV. Conclusions i problemes trobats**

Els principals problemes que he trobat mentre dissenyava els modes ha estat en el moment de girar les cartes al principi. Inicialment quan es giraven es veia la imatge com si no carregués però després de provar diverses coses ja ho he solucionat.

També per fer que quan es premés una carta errònia es girés i es mostrés una estona depenent de la dificultat m'ha donat bastants problemes perquè se'm petava el videojoc amb la majoria de canvis. Però a base de prova i error ja està solucionat i funciona correctament. Per part de totes les altres implementacions no he tingut gaire dificultat.

Ha estat tot un aprenentatge dissenyar un videojoc a la web utilitzant VUE.js i phaser.io, ja que no tenia coneixement d'aquestes eines i la corba d'aprenentatge inicial és exponencial.
