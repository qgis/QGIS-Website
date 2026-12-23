---
HasBanner: false
archived: true
date: 2013-01-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/canada_brunswick1.jpg
title: Creazione della mappa del sentiero Fundy Trail con QGIS
type: case-study

---
{{<content-start >}}
# Creazione della mappa del sentiero Fundy Trail con QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 gennaio 2013</span>
</p>

![](../images/canada_brunswick1.jpg)

Il Fundy Footpath è un sentiero escursionistico nella natura selvaggia lungo la costa di Fundy, nel New Brunswick, in Canada. È membro fondatore della [Riserva della biosfera UNESCO di Fundy](http://fundy-biosphere.ca/en/about-us/the-reserve) ed è affiliato al [NB Trails Council Inc.](http://www.sentiernbtrail.com/) e al Trans Canada Trail. Il sentiero attraversa la foresta acadiana costiera, dove si trovano le maree più alte del mondo, foreste secolari e diversi tipi di flora e fauna rari e unici.

Il sentiero è stato creato, mantenuto e sponsorizzato da un gruppo di volontari conosciuti come Fundy Hiking Trail Association Inc. (FHTA) (1975). Come organizzazione non-profit, il FHTA raccoglie fondi per le proprie attività attraverso la vendita di guide turistiche che comprendono una mappa del percorso. Nel 2011 mi sono offerto come volontariato del FHTA per aggiornare la mappa ufficiale del sentiero. Come volontario, fare una mappa per un'organizzazione non-profit, QGIS è ottimo come strumento per la modifica dei dati e per impostare il layout finale della mappa. Grazie agli sforzi miei e dei membri della FHTA. la nuova mappa ufficiale del Fundy Foothpath viene inclusa nella guida.

<figure>
<img src="../images/canada_brunswick2.jpg" class="align-right" alt="canada_brunswick2.jpg" />
<figcaption>Plugin Strumenti GPS di QGIS per la raccolta dei dati</figcaption>
</figure>

## Il Progetto
Il processo di creazione della nuova mappa Fundy Footpath con QGIS può essere suddiviso in tre parti distinte:
- Raccolta dati,
- Modifica ed impostazione dei dati,
- Produzione di mappe.

I dati sono stati raccolti sia con ricevitori GPS portatili sia da varie sorgenti dati gratuite. I dati del sentiero (per esempio l'asse del sentiero, la posizione dei campeggi e gli attraversamenti soggetti a marea) sono stati raccolti con un Garmin GPSMap 60CSX. Questi dati sono stati poi trasferiti dal GPS e convertiti in formato shapefile in QGIS con il plugin GPS. I dati gratuiti in formato vettoriale sono stati poi ottenuti dal sito web [Natural Resources Canada (NRCan) CanVec](http://geogratis.cgdi.gc.ca/geogratis/en/product/search.do?id=5460AA9D-54CD-8349-C95E-1A4D03172FDF) e da [Service New Brunswick (SNB) online](http://www.snb.ca/gdam-igec/e/2900e_1.asp).

<figure>
<img src="../images/canada_brunswick3.jpg" class="align-right" alt="canada_brunswick3.jpg" />
<figcaption>Creazione della mappa del sentiero in QGIS</figcaption>
</figure>

Per preparare i dati per l'utilizzo nella mappa finale, sono stati usati i seguenti strumenti per svolgere compiti specifici:
- I dati raccolti con il GPS sono stati puliti utilizzando la barra degli strumenti di modifica.
- I dati vettoriali ottenuti da NRCan e BNS sono stati messi insieme, interrogati, e tagliati per la mappa finale utilizzando gli strumenti vettoriali.
- Un file separato da virgole (CSV) ottenuto dalla BNS è stato importato in QGIS come un layer di punti utilizzando l'apposito plugin. Il plugin di interpolazione è stato utilizzato per creare un raster di elevazione; per creare un raster di elevazione è stato usato il plugin strumenti raster GDAL strumenti.

<figure>
<img src="../images/canada_brunswick4.jpg" class="align-right" alt="canada_brunswick4.jpg" />
<figcaption>Mappa del sentiero nel Compositore di stampe</figcaption>
</figure>

Once the data required to create the map was assembled and in a usable format the creation of the final map was started. To create the hiking map data was symbolized and labeled with the symbolization properties dialog and labeled with QGIS's very functional label engine. Once labels and symbolization were in place the map composer tool was run to create the layout. It was very easy to add useful map elements such as a custom north arrow and elevation profile in the print composer. Two layouts were created since it was to be a double-sided map. Once both layouts were created they were exported as PDF files and sent to the printers.
## Conclusione
The hiking map was printed on heavy-duty waterproof paper, folded and inserted in the back of the new edition of the Fundy Footpath Hiker's Guide Book. QGIS was the best and most functional choice for the creation of this map. Being free software the price was right for a volunteer creating a map for a non-profit organization. But the real advantage of QGIS was that it had all of the functionality and tools required to create a highly useful and detailed hiking map from start to finish. I would highly recommend QGIS to both experienced and beginning GIS users alike.

<figure>
<img src="../images/canada_brunswick5.jpg" class="align-right" alt="canada_brunswick5.jpg" />
<figcaption>The final Fundy Footpath map with accompanying guidebook</figcaption>
</figure>

## Collegamenti
- <http://fundy-biosphere.ca/en/about-us/the-reserve>
- <http://www.sentiernbtrail.com>
- <http://www.snb.ca/gdam-igec/e/2900e_1.asp>

## Autore
<figure>
<img src="../images/canada_brunswickaut.jpg" class="align-left" height="200" alt="canada_brunswickaut.jpg" />
<figcaption>Jarrett Totton</figcaption>
</figure>

Questo articolo è stato scritto da Jarrett Totton nel mese di gennaio del 2013. Jarrett è un tecnologo GIS che vive in Alberta, Canada.

{{<content-end >}}
