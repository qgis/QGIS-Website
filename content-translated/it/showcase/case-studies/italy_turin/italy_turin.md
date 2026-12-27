---
draft: 'true'

---
# The Research Institute for Geo-hydrological Protection of Turin \-\-- Aerial photo archive management
L'Istituto di Ricerca per la Protezione Idrogeologica di Torino (IRPI), membro del Consiglio Nazionale delle Ricerche italiano (CNR), ha iniziato la sua attività nel 1970. Le competenze raccolte sin dalla sua fondazione riguardano diversi settori di indagine, ad esempio, lo studio delle caratteristiche geologiche e idrogeologiche del sistema alpino-Po (Nord Italia) o il monitoraggio, la previsione e la prevenzione delle catastrofi naturali. Questi compiti vengono svolti mediante l'impiego di un approccio multidisciplinare comprendenti le scienze della Terra, ingegneria e geomatica.

Per svolgere ricerche e studi approfonditi, oltre al rilievo sul campo, alla modellazione e all'analisi dei documenti storici, si usano fotogrammi aerei. Il loro uso varia, da "semplici" analisi visive a elaborazioni complesse come la stereorestituzione o la segmentazione di immagini.

The institute, for the explained purposes, keeps in its archive about 170000, recent and historical, photograms \-\-- the oldest one dating back to 1920s (Figure 1) \-\-- covering, in different years, the Po basin or part of it. Some photograms cover other basins in northern Italy. In addition the archives keeps flight plans of the described photograms (Figure 1).

![Fotogramma del 1929 (a sinistra) e piano di volo del 1954 (a destra).](./images/italy_turin1.jpg){.align-left}
## Gestione dell'archivio
Per far fronte a una tale quantità di dati è stato adottato un approccio GIS. Per prima cosa ogni piano di volo, che mostra le impronte dei fotogrammi, è stato scansionato, georeferenziato e digitalizzato in formato shapefile. Poi i fotogrammi sono stati scansionati a 600 DpI e i file sono stati denominati secondo un codice che include il foglio di mappa, l'anno di acquisizione, il numero della strisciata, il numero di serie del fotogramma e il codice di proprietà (dell'IRPI o esterna).

A ogni impronta del piano di volo digitalizzato sono stati assegnati, tra gli attributi, i codici precedenti, per collegare lo shapefile ai fotogrammi scansionati con il plugin eVis (Horning et al, 2009) e per offrire un'interfaccia facile da usare per la ricerca e la consultazione (Figura 2). I dati relativi al codice del fotogramma sono stati memorizzati nei campi della tabella degli attributi; poi, con il Calcolatore Campi, è stato creato un campo "Link" che contiene i percorsi dei file dei fotogrammi.

![Visualizzazione delle foto (plugin eVis)](./images/italy_turin2.jpg){.align-left}

Inoltre, vista la quantità di dati consultabili, è stata sviluppata un'interfaccia di ricerca geografica. Grazie alle funzionalità del modellatore grafico (nel plugin Processing, in precedenza SEXTANTE), lo strumento sviluppato, con diverse maschere di selezione e caselle di inserimento, permette all'utente di scegliere tra tre layer (confini amministrativi, fogli di mappa e fiumi), trovare un elemento interrogando la sua tabella e usarlo per interrogare spazialmente un piano di volo digitalizzato, con lo scopo di selezionare le impronte dei fotogrammi che intersecano l'elemento selezionato (Figura 3). Con questa procedura è quindi possibile individuare i fotogrammi selezionati e visualizzarli semplicemente con lo strumento descritto in precedenza, oppure estrarre, in base ai nomi dei file e al percorso, i file dei fotogrammi per ulteriori elaborazioni.

![Graphic modeler scheme used in the selection tool (in background: purple polygons-map sheets; labeled orange polygons-photogram footprints; brown polygons-municipalities administrative borders)](./images/italy_turin3.jpg){.align-left}

La collezione dei fotogrammi è di grande interesse sia nella ricerca (ad es Godone et al, 2014) e negli ambienti professionali (Figura 4). Grazie alle procedure e strumenti descritti, la collezione è completamente accessibile e dal 2009 i fotogrammi sono stati impiegati in numerosi progetti interni ed esterni all'Istituto. Le caratteristiche di QGIS e dei plugin consentito lo sviluppo di strumenti e procedure per ottimizzare l'archivio dei fotogrammi sia nella sua gestione e nella sua esplorazione.

![Pie chart showing different area of interest employing photograms in year 2013](./images/italy_turin4.jpg){.align-left}
## Riferimenti
- Godone D., Garbarino M., Sibona E., Garnero G., Godone F. (2014) "Progressive fragmentation of a traditional Mediterranean landscape by hazelnut plantations: The impact of CAP over time in the Langhe region (NW Italy)", Land use policy, ISSN: 0264-8377
- Horning N., Koy K., Ersts P. (2009) "eVis (v1.1.0) User\'s Guide. American Museum of Natural History, Center for Biodiversity and Conservation" Disponibile su <http://biodiversityinformatics.amnh.org/>

## Collegamenti
- Sito web dell'archivio di foto aeree: <http://www.irpi.to.cnr.it/index_en.php?page=aerofototeca_en>

## Autori
![Danilo Godone](./images/italy_turinaut1.jpg){.align-left height="120px"}

Danilo Godone is a Postdoc grant holder, at Turin University, studying geomatic contribution in landslide, glacier and, more generally, natural disasters monitoring. He is a member of NATRISK \-\-- Research Centre on Natural Risks in Mountain and Hilly Environments, in the same University. He acts as a freelance consultant in the same topics, too.

![Franco Godone](./images/italy_turinaut2.jpg){.align-left width="120px"}

Franco Godone è un tecnico specializzato presso l'Istituto di Ricerca per la Protezione Idrogeologica di Torino (IRPI-CNR) dal 1972. Si occupa di rilievi topografici e degli aerofotogrammi e analisi dei dati nelle regioni alpine.
