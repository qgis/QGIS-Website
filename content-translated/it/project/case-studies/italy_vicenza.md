---
HasBanner: false
archived: true
date: 2012-05-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/italy_vicenza1.png
title: Usare QGIS per la pianificazione urbanistica nel Comune di Montecchio Maggiore,
  Vicenza, Italia
type: case-study

---
{{<content-start >}}
# Usare QGIS per la pianificazione urbanistica nel Comune di Montecchio Maggiore, Vicenza, Italia
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 maggio 2012</span>
</p>

Montecchio Maggiore è una piccola città a ovest di Vicenza (circa 24.000 abitanti). Come molti altri comuni italiani, gestisce la pianificazione del territorio, in particolare la pianificazione urbanistica e quelli che chiamiamo PDR, Piani Di Recupero. Questo strumento urbanistico è dedicato all'area storica del centro della città e richiede uno studio specifico: stato di conservazione degli edifici, destinazione d'uso e notizie storiche particolari, attraverso rilievo e restituzione, per produrre elaborati planimetrici e prospetti. A questo scopo ha usato QGIS, oltre al database Postgresql/Postgis, codice PHP, la suite Libreoffice e QCAD (LibreCAD).
## L'obiettivo
<figure>
<img src="../images/italy_vicenza1.png" class="align-right" alt="italy_vicenza1.png" />
<figcaption>Schema del flusso di lavoro</figcaption>
</figure>

Un diagramma chiarirà il flusso di lavoro:

Ogni edificio è stato visionato attraverso un rilievo in campo  e schedato su un modulo cartaceo. Una volta in ufficio, i dati sono stati inseriti all'interno di un database database PostgreSQL/PostGIS attraverso un modulo PHP, utilizzando un comune browser web (Firefox o Iceweasel). In un secondo momento, la geometria di ogni edificio è stata disegnata utilizzando QGIS, ed è stata collegata alla tabella del rilievo attraverso il campo "id" (vista di PostgreSQL/PostGIS).

Nello stesso tempo, sono state restituite le facciate degli edifici utilizzando QCAD (LibreCAD).

I Piani di Recupero (PDR) dovevano seguire regole ben precise che richiedevano disegni specifici:
- Stato dell'arte
- Stato di progetto
- Destinazione d'uso (attuale)
- Destinazione d'uso (di progetto)
- Tipo di intervento consentito

Per ogni tematismo sono state prodotte mappe usandoi dati e attributi recuperati durante l'indagine (per lo stato attuale) e dati modificati durante la fase di studio e progettazione.

A ogni edificio è stata quindi collegata una foto, facilitando la progettazione e l'analisi nel progetto GIS (con la funzionalità "azione"). Gli strumenti SQL (pgquery, postgis manager, dbmanager e altri) hanno permesso di ottenere interrogazioni molto sofisticate, visualizzabili subito nella mappa, come: calcolo dei volumi suddivisi per destinazione d'uso degli edifici, calcolo delle aree a standard in percentuale sull'area totale del piano e altre interrogazioni minori. Tutti elementi utili per lo studio di progettazione e pianificazione, altrimenti non realizzabili senza uno strumento molto potente come il GIS (e QGIS in particolare).

<figure>
<img src="../images/italy_vicenza2.png" class="align-right" alt="italy_vicenza2.png" />
<figcaption>Progetto QGIS con visualizzazione dei dati degli edifici</figcaption>
</figure>

Infine, è stato prodotto un report di sintesi per ciascun edificio utilizzando la suite LibreOffice. Il report consiste in una scheda riepilogativa con fotografie, estratto di mappa con evidenziato l'edificio all'interno del suo contesto e i dati dello stato dell'arte dello stesso.

<figure>
<img src="../images/italy_vicenza3.png" class="align-right" alt="italy_vicenza3.png" />
<figcaption>Compositore di stampe di QGIS per il layout grafico finale</figcaption>
</figure>

## Conclusione
Il punto di forza di QGIS è l'interfaccia molto facile da usare, unita ai diversi strumenti che offre. La connessione con vari formati di dati (shapefile, db spatialite, db postgresql/postgis,\...) facilita e aumenta l'interoperabilità tra mondi diversi. E così la libertà offerta dal software libero (QGIS, PHP, Libreoffice, QCAD) stimola e apre nuovi orizzonti.

Ultimo, ma non per importanza: abbiamo lavorato su diverse piattaforme (Windows 7 64 bit, Windows xp 32 bit, Debian server e client) ma non abbiamo mai incontrato problemi insormontabili.
## Autore
<figure>
<img src="../images/italy_vicenzaaut.png" class="align-left" height="200" alt="italy_vicenzaaut.png" />
<figcaption>Flavio Rigolon</figcaption>
</figure>

Questo articolo è stato fornito nel maggio 2012 da Flavio Rigolon. Vive a Vicenza (Italia) e lavora nel comune di Montecchio Maggiore come responsabile del SIT. Ha migrato quasi tutti i dati GIS da piattaforme proprietarie a piattaforme libere (QGIS, Postgresql/Postgis, Spatialite). È socio di GFOSS.it (Associazione Italiana per l\'Informazione Geografica Libera) dal 2007 ed è stato membro del consiglio direttivo di GFOSS.it dal 2010 al 2012.

{{<content-end >}}
