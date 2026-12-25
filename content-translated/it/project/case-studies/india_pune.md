---
HasBanner: false
archived: true
date: 2014-05-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/india_pune1.png
title: Uso della console python per preparare mappe offline da WMS (scaricatore di
  mattonelle)
type: case-study

---
{{<content-start >}}
# Uso della console python per preparare mappe offline da WMS (scaricatore di mattonelle)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 maggio 2014</span>
</p>

Questo studio spiega come preparare le mappe offline da sorgenti WMS/WFS o qualsiasi mappa caricata in QGIS, scaricando le tile con l'aiuto di uno script in python. Lo script genera anche un mosaico di tutte le piastrelle.

L'accesso vettoriale e raster tramite Web Map Service (WMS) è un servizio molto comune ed efficace. Essa ha diversi vantaggi, come la sicurezza, stili di mappa flessibili centralizzati. Un esempio sono le mappe Google maps, Yahoo, Bing, MODIS, Landsat, le carte pubblicate dalla NASA, NRSC (India). Lo svantaggio/limitazione di WMS è che funziona via internet o intranet. Potrebbe non essere possibile ottenere una connessione internet, specialmente sul campo durante i sondaggi. Anche il WMS è lento rispetto a qualsiasi formato di immagine non in linea come GeoTiff, jpg, img ecc.
## Uso di QGIS
QGIS offre uno strumento per connettersi e accedere a qualsiasi servizio WMS. La connessione WMS si basa su un semplice URL e, una volta stabilita la connessione, la mappa può essere visualizzata nella vista mappa di QGIS. Se si salva la mappa dell’estensione visibile dalla vista mappa di QGIS in formato jpg (File \> Salva come immagine), viene creato un file world contenente le coordinate geografiche di quella specifica regione. Ad esempio, sample.jpg è la mappa e sample.jpgw contiene le coordinate. Ciò significa che l’immagine scaricata è georeferenziata. È possibile scaricare manualmente i tasselli in formato raster e utilizzarle in seguito offline. Il download manuale è consigliabile se l’area è molto piccola o se sono sufficienti immagini a bassa risoluzione.

<figure>
<img src="../images/india_pune1.png" class="align-left" alt="india_pune1.png" />
<figcaption>QGIS con tasselli WMS</figcaption>
</figure>

## Console python
È stato scritto un breve script nella "Console Python", con l'aiuto del PyQGIS Developer Cookbook disponibile sul sito web ufficiale di QGIS. Lo script è composto essenzialmente da 4 componenti, come segue,
1. X,Y coordinate (superiore sinistro inferiore e destro) della prima piastrella
2. Dimensione della piastrella da scaircare (es 0.001 X 0.001 gradi)
3. Numero di piastrelle da scaricare (calcolata in base all'estensione della mappa e alla dimensione della piastrella)
4. Cartella di destinazione dove memorizzare le piastrelle

Lo script funziona con due semplici cicli for: il primo definisce l'estensione della mappa nella vista mappa di QGIS e scorre righe/colonne. Una volta impostata l'estensione, la mappa viene caricata in QGIS. Prima di salvare la mappa come jpg nella cartella definita dall'utente è stato introdotto un ritardo di 3 secondi (dipende dalla connessione internet). Una volta eseguito lo script, tutti i tasselli creati nella cartella possono essere caricati direttamente in QGIS, oppure si prepara un unico mosaico da Raster \> Miscellanea \> Fondi o Crea Raster Virtuale (Catalogo). Entrambi gli strumenti generano un mosaico, ma la differenza di base è che Fondi crea un'immagine indipendente dai tasselli, mentre il raster virtuale genera un collegamento a tutti i singoli tasselli (i tasselli sono richiesti).

<figure>
<img src="../images/india_pune2.png" class="align-left" alt="india_pune2.png" />
<figcaption>Script Python e cartella in cui sono memorizzati i tasselli</figcaption>
</figure>

Il metodo ha limitazioni: i cambiamenti nella mappa lato server non si rifletteranno nelle mappe offline.  In questo caso l'utente dovrà ripetere la procedura e generare nuovi offline mappa. La seconda limitazione è che la mappa offline creata sarà in formato immagine e non può essere utilizzata per la creazione di mappe tematiche o per la classificazione delle immagini. Con alcuni sforzi supplementari, alcune mappe possono essere convertiti in immagini vettoriali con qualche perdita di dati.
## Obiettivo
Il mosaico è una pura immagine anche se è scaricato dalla mappa tematica (7-8 colore).  Con uno strumento avanzato, come riclassificazione, analisi strato/banda, questo raster può essere convertito in vettore poligono. Il WMS ha diverse richieste come getcapabilities, getmap getfeatureinfo, ecc. Utilizzando il getgeatureinfo possono essere recuperati gli attributi per ogni poligono. Lo script può essere convertito in plugin, in modo tale che chiunque senza conoscenze di scripting possa essere in grado di utilizzare lo script.
## Conclusione
Queste esperienze dimostrano che QGIS può essere utilizzata a qualsiasi livello avanzato. Con competenze di programmazione si può scrivere un piccolo script o un plug-in per migliorare la qualità del lavoro e risparmiare tempo. In QGIS, l'accesso a un repository di plug-in sviluppati a livello mondiale, è il lato migliore di QGIS. Il PyQGIS Developer Cookbook è una grande risorsa per scrivere uno script e elaborazione dati raster è molto più facile ora con l'aiuto di strumenti GDAL.
## Autori
Questo articolo è stato scritto nel maggio 2014 da Prashant Kadgi, a Pune (India) e lavora attualmente come consulente in servizi di consulenza GIS. Dal 2009 lavora con GIS & RS in NRM, forestali, e-governance, progetti di sviluppo software, in diverse regioni dell'India e del mondo.
- Contatto: <kadgiprashant@gmail.com>
- Sito web www.gisappco.com (in costruzione)

{{<content-end >}}
