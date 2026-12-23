---
HasBanner: false
archived: true
date: 2011-01-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/australia_queens1.jpg
title: QGIS e GRASS per la mappatura del pericolo di incendi boschivi
type: case-study

---
{{<content-start >}}
# QGIS e GRASS per la mappatura del pericolo di incendi boschivi
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 gennaio 2011</span>
</p>

## Introduzione
Il Southern Downs Regional Council (SDRC) è un piccolo-medio governo locale nel sud-est del Queensland, in Australia. La regione del Consiglio, principalmente la parte meridionale, soffre di grandi incendi boschivi, Gli incendi boschivi sono una preoccupazione reale e presente per i residenti e i proprietari terrieri nella regione dei Southern Downs e hanno provocato la perdita di vite umane e proprietà.

Questo progetto permetterà al Consiglio e alla popolazione della regione di essere più consapevoli del rischio e di consentire un migliore processo decisionale in futuro.

![](../images/australia_queens1.jpg)
## Il Progetto
Poiché gli incendi boschivi non sono un problema solo per l'SDRC ma per tutto il Queensland, il governo statale richiede che ogni amministrazione locale individui il pericolo di incendi boschivi nel proprio territorio secondo la State Planning Policy 1/03 Mitigating the Adverse Impacts of Flood, Bushfire and Landslide \[1\]. Di solito questo lavoro si affida a consulenti, ma qui lo ha svolto direttamente il consiglio con una combinazione di QGIS e GRASS.

La parte GIS del progetto è stato suddivisa in 6 fasi principali
- Valutazione e mappatura della pendenza
- Valutazione e mappatura dell'esposizione
- Valutazione e mappatura della vegetazione
- Combinazione di punteggi per identificare la gravità del pericolo incendio boschivo
- Verifica sul campo e valutazione qualitativa
- Mappe finali

## L'uso di QGIS e GRASS
![](../images/australia_queens2.jpg)

QGIS, con il plugin GRASS, è stato scelto perché offriva gli strumenti necessari per completare il lavoro, e l'interazione tra QGIS e GRASS ha reso facile elaborare le mappe raster e presentarle agli utenti in modo significativo. L'SDRC usa MapInfo come sistema GIS principale, tuttavia i componenti aggiuntivi di MapInfo non erano potenti quanto GRASS GIS per l'elaborazione raster.

Il plug-in QGIS GRASS è stato utilizzato per importare i contour a 5 metri dell'intera regione in GRASS, che sono stati poi convertiti in una mappa raster di countour utilizzando r.surf.contour. Una mappa di pendenza ed esposizione sono state quindi generate utilizzando r.slope.aspect partendo dalla mappa raster del contour. Le categorie sono state assegnate ai diversi intervalli di pendenza ed esposizione a cui è stata assegnata una classe di pericolosità. Anche alle aree di vegetazione sono stati assegnati punteggi di rischio diversi. Tutte le mappe raster risultanti sono state quindi combinate utilizzando mapcalc e hanno ottenuto un punteggio finale di rischio. I punteggi di rischio sono stati quindi divisi in tre categorie principali: alto; medio; e basso.

La parte finale del processo è stata la verifica sul campo tramite il servizio dei vigili del fuoco rurali. Dopo il processo di revisione, QGIS è stato utilizzato per stampare le mappe finali per la presentazione.

Poiché tutti i comandi di GRASS possono essere eseguiti dalla riga di comando, sono stati registrati tutti i comandi necessari per generare le mappe di pericolo di incendi boschivi, a scopo di documentazione e se le mappe dovessero essere rigenerate in futuro.
## Conclusione
Nel complesso QGIS, insieme al plug-in GRASS, ha fornito un'ottima esperienza e un ottimo risultato finale per il Comune che ha eseguito la propria mappatura del rischio di incendi boschivi. Il plugin GRASS fornisce un'interfaccia molto facile da usare per GRASS tramite QGIS. Poiché QGIS è in grado di aprire il formato raster GRASS in modo nativo, l'integrazione è molto semplice e le mappe possono essere create con facilità.

Nel 2010 il progetto ha ricevuto un premio di incoraggiamento ai Queensland state planning awards del Planning Institute of Australia \[2\]
## Riferimenti
- \[1\] <http://www.emergency.qld.gov.au/publications/spp/>
- \[2\] <http://digital.crowtherblayne.com.au/default.aspx?xml=crowther_pia.xml>

## Autore
<figure>
<img src="../images/australia_queensaut.jpg" class="align-left" height="200" alt="australia_queensaut.jpg" />
<figcaption>Nathan Woodrow</figcaption>
</figure>

Questo articolo è stato scritto nel mese di gennaio del 2011 da Nathan Woodrow. Nathan è un operatore GIS presso il Consiglio regionale del Southern Downs e sta studiando Spatial Science presso la University of Souther Queensland

{{<content-end >}}
