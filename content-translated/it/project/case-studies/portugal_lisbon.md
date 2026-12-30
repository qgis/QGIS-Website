---
HasBanner: false
archived: true
date: 2012-01-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/portugal_lisbon1.jpg
title: Utilizzo di QGIS per mappare aree di interesse per la biodiversità e l'ecosistema
  (HABEaS)
type: case-study

---
{{<content-start >}}
# Utilizzo di QGIS per mappare aree di interesse per la biodiversità e l'ecosistema (HABEaS)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 gennaio 2012</span>
</p>

HABEaS (Hotspot Areas for Biodiversity and Ecosystem Services) è un sistema informativo geografico online (WebGIS) creato dal [Centre for Applied Ecology](http://www.isa.utl.pt/ceabn/content/2/123/homepage) ([Instituto Superior de Agronomia](http://www.isa.utl.pt/home/), Technical University of Lisbon), dal Worldwide Fund for Nature (WWF) e da Faunalia.

L'obiettivo principale di questa piattaforma è quello di fornire l'accesso gratuito a una vasta gamma di dati sulla biodiversità e dei servizi ecosistemici per il bacino del Mediterraneo, che era dispersa in vari di enti pubblici e privati​​. Attualmente HABeas WebGIS copre il sud del Portogallo, ma entro la fine del 2012/primi 2013 sarà ampliato a nord del Portogallo e anche per il Cantone di Tuzla in Bosnia Erzegovina. Nel lungo periodo vogliamo estendere questo strumento per coprire l'intero bacino del Mediterraneo.

![](../images/portugal_lisbon1.jpg)

Poiché l'obiettivo principale di questo strumento è promuovere un accesso libero e facile alle informazioni sulla biodiversità e sui servizi ecosistemici, abbiamo deciso di usare solo software libero e open source, che qualsiasi persona o ente può usare indipendentemente dal luogo in cui si trova o dai limiti economici. Il sito web che ospita il WebGIS HABEaS si trova su un server con Debian Linux ed è stato sviluppato con il CMS Drupal. PostgreSQL/PostGIS è stato usato per memorizzare i dati e QGIS per elaborare e analizzare i dati GIS ottenuti da diversi enti. Abbiamo usato sia gli strumenti nativi di QGIS sia quelli di GRASS GIS e SAGA GIS, tramite il plugin GRASS e gli strumenti di SEXTANTE.

![](../images/portugal_lisbon2.jpg)

Le informazioni geografiche contenute in habeas sono state utilizzate anche dal WWF per fornire il supporto per l'identificazione per le foreste ad alto valore di conservazione (HCVF), nel sud del Portogallo, passaggio obbligatorio per i proprietari terrieri che vogliono ricevere la Certificazione Forest Stewardship Council (FSC).

![](../images/portugal_lisbon3.jpg)

Per determinare i valori di conservazione per ogni proprietà, abbiamo usato SEXTANTE Modeller per creare uno script che interseca tutti habeas livelli con i confini della proprietà. Utilizzando lo stesso strumento siamo stati in grado di creare uno script che calcola automaticamente la quantità di carbonio che è attualmente memorizzato in ciascuna struttura.

![](../images/portugal_lisbon4.jpg)
## Conclusioni
QGIS è facile da usare e ha molte funzionalità di geoprocessing potenti. L'integrazione di GRASS GIS e SAGA GIS strumenti attraverso i SEXTANTE Toolbox ci ha permesso di effettuare una serie di analisi spaziali complesse utilizzando SEXTANTE Modeler. È stato anche molto semplice produrre mappe di alta qualità con il nuovo Compositore di stampa e esportarli in formato SVG per un ulteriore editing con Inkscape che è un potente editor di grafica vettoriale open source.

In generale, la nostra esperienza con QGIS è stata molto positiva: il software funziona senza problemi e la comunità è molto attiva e disponibile. I bachi segnalati dagli utenti vengono di solito risolti poco dopo la segnalazione e gli sviluppatori di QGIS sono sempre pronti ad ascoltare le esigenze e i suggerimenti degli "utenti finali".
## Autore
<figure>
<img src="../images/portugal_lisbonaut.jpg" class="align-left" height="200" alt="portugal_lisbonaut.jpg" />
<figcaption>Filipe Dias</figcaption>
</figure>

Filipe Dias è uno studente di dottorato presso il Centro di Ecologia Applicata (Instituto Superior de Agronomia, Università tecnica di Lisbona) e consulente del Programma Mediterraneo del World Wide Fund for Nature (WWF).

{{<content-end >}}
