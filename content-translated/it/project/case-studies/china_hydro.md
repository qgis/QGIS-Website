---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/china_hydro1.jpg
title: Produrre un risultato simile ad arcHYDRO con QGIS
type: case-study

---
{{<content-start >}}
# Produrre un risultato simile ad arcHYDRO con QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 gennaio 2015</span>
</p>

Lavoro per una società di pianificazione urbana in Cina. Spesso è difficile progettare un'adeguata protezione ambientale, perché le fonti di dati più comuni possono essere un segreto di Stato o addirittura non esistere. Di frequente ci viene chiesto di realizzare progetti senza dati di rilievo adeguati. Inoltre, di solito non c'è abbastanza tempo per uno studio appropriato. La mia formazione è in pianificazione urbana, con una specializzazione secondaria in scienze ambientali.

![](../images/china_hydro1.jpg)

Il compito era pianificare un parco naturale protetto sul lato cinese del fiume Ili, che fornisce l'80% dell'acqua al lago Balkhash. Applicazioni GIS FOSS + archivi di dati GIS FOSS + formazione GIS FOSS sono stati tutti fondamentali per ricostruire e modellare i processi idrologici ed ecologici necessari per un'autentica pianificazione della conservazione. Senza una formazione scientifica e senza alcuna preparazione o esperienza precedente, non avrei potuto farlo senza tutti e tre. La mia azienda non ha pagato, e non avrebbe pagato, l'acquisto di software GIS per eseguire arcHYDRO, lo standard del settore.

![](../images/china_hydro2.jpg)
## Storia
Dopo vari tentativi sono riuscito a produrre con QGIS un risultato simile ad arcHYDRO. Sono partito da un DEM USGS Hydrosheds, convertito in una spline regolarizzata con tensione (RST) usando le funzioni di GRASS all'interno di QGIS e la formazione di Helena Mitsova. La superficie RST è stata analizzata per trovare i bacini idrografici e i percorsi di flusso, e le topologie vettoriali risultanti sono state ripulite in QGIS per generare la rete idrologica e anche per costruire le tabelle degli attributi.

![](../images/china_hydro3.jpg)

Questa rete è stata classificata con l'estensione r.stream di GRASS per costruire l'ordinamento dei corsi d'acqua secondo Horton e Hack. Poi è stata generata una superficie grid della distanza dallo sbocco, analizzata con le statistiche zonali per trovare il punto più lontano. Successivamente è stato usato r.drain in GRASS per tracciare una linea del tempo di corrivazione. Infine, v.net in GRASS è stato usato per costruire una rete di punti di chiusura, percorsi di flusso, percorsi TOC e HMDP per ogni bacino idrografico. In questo flusso di lavoro, lo strumento di QGIS per gli attributi per posizione è stato prezioso.

![](../images/china_hydro4.jpg)

Una volta completata la rete idrologica di base, ho usato il database dei suoli UN FAO con unioni di tabelle per classificare i suoli. Poi, usando le funzioni di interrogazione di QGIS, i suoli FAO sono stati convertiti in suoli USDA. Un grid USGS ETM7+ scaricato in precedenza è stato classificato con i.cluser e r.maxlik in GRASS in un grid NLCD. Usando tabelle di riclassificazione ho convertito la copertura del suolo in un grid dei valori n di Manning per il deflusso superficiale. Infine ho scritto una tabella di ricerca in r.mapcalc e ho fuso i grid dei suoli e della copertura del suolo nei numeri di curva NRCS TR-55, seguendo la metodologia arcHYDRO.

![](../images/china_hydro5.jpg)

Per creare i grid delle precipitazioni ho eseguito analisi statistiche sulle tabelle GHCN, per trovare le altezze di pioggia degli eventi di progetto con tempi di ritorno di 1, 2, 5, 10, 50 e 100 anni. Poi ho scaricato un grid campione gratuito di PRISM per la Cina e, ipotizzando una relazione lineare, ho convertito i valori medi delle celle in valori massimi, per costruire i grid dell'intensità massima delle precipitazioni.
## Conclusione
Ho iniziato a usare QGIS per disperazione, perché non avevo arcMAP, ma ora non voglio più tornare indietro. Investire tempo nel FOSS vale la pena, perché puoi portarlo con te in qualsiasi lavoro. La combinazione GRASS QGIS PostGIS ti offre tutte le funzionalità dei costosi sistemi GIS. Le risorse di apprendimento disponibili online sono state preziose quanto il software stesso. Sono riuscito a imparare QGIS abbastanza in fretta da realizzare un ottimo progetto in un contesto lavorativo reale dai ritmi serrati.
## Autore
<figure>
<img src="../images/china_hydro6.jpg" class="align-left" height="220" alt="china_hydro6.jpg" />
<figcaption>Robert Ward</figcaption>
</figure>

Robert Ward è un progettista urbano e analista GIS presso Parsons Brinkerhoff e lavora al punto d'incontro tra alta tecnologia e arte. Ha insegnato alla Tongji University e alla Autodesk University. Si interessa di modellazione idrologica e idraulica basata sul GIS, modellazione dell'ecologia del paesaggio, valutazione degli ecosistemi, modellazione dei trasporti e visualizzazione della progettazione basata sul GIS.

{{<content-end >}}
