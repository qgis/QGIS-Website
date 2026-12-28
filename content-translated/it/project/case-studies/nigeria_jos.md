---
HasBanner: false
archived: true
date: 2011-12-31
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/nigeria_jos1.jpg
title: Riserva forestale Amurum e mappatura dell'avifauna con QGIS in Nigeria
type: case-study

---
{{<content-start >}}
# Riserva forestale Amurum e mappatura dell'avifauna con QGIS in Nigeria
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 dicembre 2011</span>
</p>

La riserva forestale Amurum si trova vicino alla città di Jos, Stato di Plateau, in Nigeria.  È stata istituita in concomitanza con l'avvio della AP Leventis Ornitologico Research Institute (APLORI) ai fini della conservazione, l'istruzione e la ricerca della natura. APLORI è ospitato dal Dipartimento di Zoologia presso l'Università di Jos. Ogni anno un gruppo di circa otto studenti altamente motivati, ​provenienti da tutta la Nigeria, fanno una formazione sulla biologia della conservazione, sulla statistica (con R), e dal 2011 anche su GIS. Nel corso di due settimane in dicembre 2011 abbiamo studiato i concetti GIS di base e applicata con QGIS per gli studi sulla conservazione. In questo articolo descriviamo il modo in cui abbiamo usato QGIS per mappare gli habitat e i suoi determinanti della riserva Amurum e come le mappe di base dell'habitat sono state utilizzate per ottenere strati al fine di determinare in modo efficiente la distribuzione spaziale della avifauna tra cui la biodiversità.

<figure>
<img src="../images/nigeria_jos1.jpg" class="align-right" alt="nigeria_jos1.jpg" />
<figcaption>Gruppo di formazione</figcaption>
</figure>

## Mappatura dell'elevazione, sfumatura del terreno, pendenza e habitat
1) Mappatura dell'elevazione e verifica a terra: abbiamo scaricato i dati di elevazione (gratuiti) della Shuttle Radar Topographic Mission (SRTM) della NASA per l'area in cui si trova Amurum. (Le informazioni sull'insieme globale dei dati di elevazione si trovano qui: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>).
2) I GdalTools sono stati usati per fondere set di dati originali e per ritagliare una piccola area che contiene la riserva in modo che i dati raster siano ritagliati in quella zona. Per mezzo di GPS abbiamo raccolto elevazioni, in varie zone della riserva.
3) Nel complesso, le elevazioni del set di dati SRTM corrispondevano bene alle elevazioni raccolte con gps. I Modelli di terreno in GdalTools sono stati usati per calcolare le colline e piste per la zona. Queste variabili sono importanti da un punto di vista ecologico, perché sono fortemente associati con il tipo di habitat.

<figure>
<img src="../images/nigeria_jos2.jpg" class="align-right" alt="nigeria_jos2.jpg" />
<figcaption>Schermata di QGIS</figcaption>
</figure>

4) Dal momento che abbiamo intenzione di sviluppare una bella mappa, abbiamo interpolato l'originale (ritagliato) elevazione della mappa per ottenere una risoluzione più elevata mappa. Abbiamo usato lo strumento altera in GdalTools. Mediante lo strumento di contorno abbiamo ottenuto linee di contorno lisce.
5) Le coordinate del confine della riserva sono state ottenuti camminando lungo i confini della riserva con un GPS. I punti d'interesse e le tracce memorizzate in GPS sono state importate utilizzando gli strumenti GPS, per costruire un shapefile di tipo poligono. I sentieri all'interno della riserva sono stati mappati in modo simile.
6) Siamo stati in grado di costruire rapidamente e con precisione una mappa dell'habitat di Amurum utilizzando un'immagine satellitare di Google che abbiamo ottenuto con il plugin Openlayers. La riserva ha tre tipi di habitat distinti: Savannah, Gallery forest e Rocky outcrop. Sulla base dell'immagine satellite abbiamo usato l'editor per disegnare i poligoni che delimitano i tre habitat. Le impostazioni delle opzioni di snap hanno permesso di costruire correttamente poligoni non sovrapposti.

## Mappatura della distribuzione degli uccelli e diversità
Le mappe degli habitat sono state usate per generare posizioni casuali. L'area dei vari tipi di habitat sono stati usati per generare un numero di posizioni proporzionale alla superficie di ciascun tipo di habitat (stratificazione).

<figure>
<img src="../images/nigeria_jos3.jpg" class="align-right" alt="nigeria_jos3.jpg" />
<figcaption>Gruppo di formazione</figcaption>
</figure>

A questo scopo sono stati usati i punti casuali di fTools. Tutte le posizioni sono state visitate in due mattine da quattro gruppi di studenti (2 per gruppo), per un totale di 38 posizioni casuali distribuite in tutta la riserva. I dati delle osservazioni sono stati inseriti in un foglio di calcolo e analizzati con R. Inoltre, con R è stato calcolato l'indice di diversità di Shannon-Wiener. Dopo aver fuso il file delle posizioni con i dati delle osservazioni risultanti, il tutto è stato esportato come file csv e caricato in QGIS con lo strumento "Aggiungi layer testo delimitato". Sulla base dei layer citati sopra è stata costruita una mappa che presenta alcuni dei principali elementi del paesaggio e la diversità degli uccelli della riserva di Amurum.
## Conclusione
Nel complesso, il corso è stato un grande successo. A noi, un gruppo di studenti senza esperienza precedente con il GIS, è piaciuto molto lavorare con QGIS. In sole due settimane siamo riusciti a sviluppare una mappa estremamente utile della riserva. Tra l'altro, sono state determinate le estensioni dei vari habitat, il che permette la stratificazione e quindi stime migliori dell'abbondanza di vari tipi di organismi. In sostanza, ora siamo in grado di fare una ricerca ecologica migliore usando QGIS come piattaforma open source.

<figure>
<img src="../images/nigeria_jos4.png" class="align-right" alt="nigeria_jos4.png" />
<figcaption>Mappa QGIS: diversità della riserva forestale di Amurum</figcaption>
</figure>

## Autori
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill

{{<content-end >}}
