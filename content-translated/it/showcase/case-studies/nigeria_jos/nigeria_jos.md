---
draft: 'true'

---
# Riserva forestale Amurum e mappatura dell'avifauna con QGIS in Nigeria
La riserva forestale Amurum si trova vicino alla città di Jos, Stato di Plateau, in Nigeria.  È stata istituita in concomitanza con l'avvio della AP Leventis Ornitologico Research Institute (APLORI) ai fini della conservazione, l'istruzione e la ricerca della natura. APLORI è ospitato dal Dipartimento di Zoologia presso l'Università di Jos. Ogni anno un gruppo di circa otto studenti altamente motivati, ​provenienti da tutta la Nigeria, fanno una formazione sulla biologia della conservazione, sulla statistica (con R), e dal 2011 anche su GIS. Nel corso di due settimane in dicembre 2011 abbiamo studiato i concetti GIS di base e applicata con QGIS per gli studi sulla conservazione. In questo articolo descriviamo il modo in cui abbiamo usato QGIS per mappare gli habitat e i suoi determinanti della riserva Amurum e come le mappe di base dell'habitat sono state utilizzate per ottenere strati al fine di determinare in modo efficiente la distribuzione spaziale della avifauna tra cui la biodiversità.

![Training Group](./images/nigeria_jos1.jpg){.align-right}
## Mappatura dell'elevazione, sfumatura del terreno, pendenza e habitat
1) Mappatura dell'elevazione e verifica a terra: abbiamo scaricato i dati di elevazione (gratuiti) della Shuttle Radar Topographic Mission (SRTM) della NASA per l'area in cui si trova Amurum. (Le informazioni sull'insieme globale dei dati di elevazione si trovano qui: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>).
2) I GdalTools sono stati usati per fondere set di dati originali e per ritagliare una piccola area che contiene la riserva in modo che i dati raster siano ritagliati in quella zona. Per mezzo di GPS abbiamo raccolto elevazioni, in varie zone della riserva.
3) Nel complesso, le elevazioni del set di dati SRTM corrispondevano bene alle elevazioni raccolte con gps. I Modelli di terreno in GdalTools sono stati usati per calcolare le colline e piste per la zona. Queste variabili sono importanti da un punto di vista ecologico, perché sono fortemente associati con il tipo di habitat.

![QGIS screenshot](./images/nigeria_jos2.jpg){.align-right}
4) Dal momento che abbiamo intenzione di sviluppare una bella mappa, abbiamo interpolato l'originale (ritagliato) elevazione della mappa per ottenere una risoluzione più elevata mappa. Abbiamo usato lo strumento altera in GdalTools. Mediante lo strumento di contorno abbiamo ottenuto linee di contorno lisce.
5) Le coordinate del confine della riserva sono state ottenuti camminando lungo i confini della riserva con un GPS. I punti d'interesse e le tracce memorizzate in GPS sono state importate utilizzando gli strumenti GPS, per costruire un shapefile di tipo poligono. I sentieri all'interno della riserva sono stati mappati in modo simile.
6) Siamo stati in grado di costruire rapidamente e con precisione una mappa dell'habitat di Amurum utilizzando un'immagine satellitare di Google che abbiamo ottenuto con il plugin Openlayers. La riserva ha tre tipi di habitat distinti: Savannah, Gallery forest e Rocky outcrop. Sulla base dell'immagine satellite abbiamo usato l'editor per disegnare i poligoni che delimitano i tre habitat. Le impostazioni delle opzioni di snap hanno permesso di costruire correttamente poligoni non sovrapposti.

## Mappatura della distribuzione degli uccelli e diversità
Le mappe degli habitat sono state usate per generare posizioni casuali. L'area dei vari tipi di habitat sono stati usati per generare un numero di posizioni proporzionale alla superficie di ciascun tipo di habitat (stratificazione).

![Training Group](./images/nigeria_jos3.jpg){.align-right}

A questo scopo sono stati usati i punti casuali di fTools. Tutte le posizioni sono state visitate in due mattine da quattro gruppi di studenti (2 per gruppo), per un totale di 38 posizioni casuali distribuite in tutta la riserva. I dati delle osservazioni sono stati inseriti in un foglio di calcolo e analizzati con R. Inoltre, con R è stato calcolato l'indice di diversità di Shannon-Wiener. Dopo aver fuso il file delle posizioni con i dati delle osservazioni risultanti, il tutto è stato esportato come file csv e caricato in QGIS con lo strumento "Aggiungi layer testo delimitato". Sulla base dei layer citati sopra è stata costruita una mappa che presenta alcuni dei principali elementi del paesaggio e la diversità degli uccelli della riserva di Amurum.
## Conclusione
Overall, the course was a great success. We - a group of students with no previous GIS experience \-\-- enjoyed working with QGIS a lot. Within just two weeks time we were able to develop an extremely useful map of the reserve. Amongst others, the extents of the various habitats were determined which allows for stratification and thus for better estimates of abundances of various kinds of organisms. Basically we are now able to do better ecological research using QGIS as an open source platform.

![QGIS map: Diversity of Amurum Forest Reserve](./images/nigeria_jos4.png){.align-right}
## Autori
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill
