---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/portugal_pinhel1.jpg
title: QGIS e la mappatura del rischio di incendio boschivo in Portogallo
type: case-study

---
{{<content-start >}}
# QGIS e la mappatura del rischio di incendio boschivo in Portogallo
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 gennaio 2015</span>
</p>

Il Portogallo è stato colpito da grandi incendi che causano perdite enormi, non solo ambientali, ma anche economiche e sociali. Per far fronte a questo rischio, il governo portoghese, attraverso l'Autorità National Forest (AFN), ha deciso, qualche anno fa, per creare uffici tecnici assegnati ai governi locali che, tra le altre competenze, devono preparare piani comunali per la protezione dagli incendi boschivi e la risposta operativa .

Per sostenere l'elaborazione di questi documenti, l'AFN ha fornito guide tecniche con una metodologia per calcolare e mappare la pericolosità e il rischio di incendio boschivo. Sono stati offerti anche tutorial per seguire questa metodologia con software proprietario. Tuttavia, i costi di acquisto e di licenza di quel software sono insostenibili per la maggior parte delle amministrazioni locali più piccole. Si è quindi deciso di creare e rendere disponibile una guida con una metodologia per produrre la cartografia della pericolosità e del rischio usando solo software libero e open source \[<http://goo.gl/TSv2E>\].

È stato proposto di utilizzare la seguente serie di software: QGIS, GRASS GIS, gvSIG e librerie GDAL/OGR. Tale guida descrive tutte le operazioni di geoprocessing necessarie per l'elaborazione dei piani, secondo la metodologia AFN. Una gran parte dei compiti sono stati sviluppati con QGIS, e l'analisi spaziale nel modello raster è stato sviluppato con GRASS. gvSIG è stato utilizzato per l'analisi di rete, con la sua estensione Network Analysis, e le librerie GDAL/OGR sono state utilizzate per trasformazioni tra sistemi di coordinate di riferimento.

Con una suite completa di test della metodologia e tre anni di loro reale applicazione nella preparazione del Piano Operativo per il comune di Pinhel, si può dire che le alternative proposte permettono di sostituire, con molti vantaggi, software proprietario che di solito è utilizzato per svolgere questo compito. La validità dei risultati dimostra che, nonostante la relativa semplicità del modello concettuale, la sua capacità predittiva è abbastanza buona, e che l'implementazione del modello Open Source Software non interferisce negativamente con i risultati.
> ![](../images/portugal_pinhel1.jpg)

<figure>
<img src="../images/portugal_pinhel2.jpg" class="align-right" alt="portugal_pinhel2.jpg" />
<figcaption>Mappe della pericolosità e del rischio di incendio boschivo di Pinhel, realizzate con software Open Source.</figcaption>
</figure>

In una seconda fase, si è cercato di accelerare questo processo, utilizzando modelli per stabilire un flusso di lavoro che eseguono una vasta serie di attività, quasi senza intervento umano. Questa seconda fase consisteva essenzialmente nella automazione di tutta la procedura descritta nella Guida pratica risultante dalla prima fase. Tale automazione potrebbe comportare una riduzione di alcune ore di lavoro da parte del tecnico che intende produrre annualmente i piani di difesa forestale, a pochi minuti, in cui l'intervento umano si riduce alla selezione dei dati di ingresso e l'indicazione il luogo in cui intendiamo avere i dati in uscita.

<figure>
<img src="../images/portugal_pinhel3.png" class="align-right" alt="portugal_pinhel3.png" />
<figcaption>Interfaccia del modello di Sextante per calcolare la probabilità della pericolosità di incendio boschivo.</figcaption>
</figure>

Per portare avanti questa seconda fase abbiamo usato la versione Python del software Sextante, che funziona integrata in QGIS e aggiunge un'ampia serie di applicazioni indipendenti (GRASS GIS, SAGA GIS, OTB, R, GDAL/OGR, Pymorph, LASTools, script Python, ecc.) in un'unica interfaccia, offrendo agli utenti di QGIS un'enorme raccolta di strumenti di geoprocessing. Oltre a integrare queste applicazioni in QGIS, Sextante ha uno strumento per creare modelli, che sfrutta i moduli offerti da ciascuno dei software che riunisce. Abbiamo quindi creato un modello per automatizzare il processo di produzione delle mappe della pericolosità e del rischio di incendio boschivo, usando gli strumenti di GRASS, SAGA, fTools e MMQGIS.

<figure>
<img src="../images/portugal_pinhel4.png" class="align-right" alt="portugal_pinhel4.png" />
<figcaption>Parte del modello sviluppato per automatizzare la produzione della cartografia della pericolosità e del rischio di incendio boschivo.</figcaption>
</figure>

I risultati ottenuti finora sono molto promettenti: la creazione delle mappe della pericolosità e del rischio si può già ottenere in modo automatico \[2\]. Poiché la versione Python di Sextante è ancora molto recente e in piena costruzione, ci sono alcuni problemi da correggere per poter completare i modelli, cosa che accadrà certamente molto presto, visto lo slancio del progetto Sextante. In futuro intendiamo applicare ai risultati anche la simbologia, sempre in modo automatico, e fornire i layout finali nel Compositore di stampe di QGIS, pronti per l'esportazione e/o la stampa. Una volta completata la seconda fase ed eseguita una serie di test sufficiente a convalidare i risultati ottenuti, è nostra intenzione rendere disponibile il modello in modo libero e aperto.
## Conclusioni
Le alternative prese in esame si sono rivelate di enorme qualità, permettendo tutte le operazioni consigliate nelle guide tecniche dell'Autorità National Forest, in molti modi, più efficientemente rispetto al software proprietario. In termini di facilità di utilizzo, è stato osservato che questo tipo di software non è, in alcun modo, più complesso del software proprietario, che richiede una conoscenza solo più tecnica dei modelli e degli algoritmi implementati che, tuttavia, consentono un grado di libertà più alto, rendendo possibile esplorare e mettere a punto i modelli ad ogni situazione particolare. Il processo di produzione della mappa forestale degli Incendi e della cartografia dei rischi utilizzando, esclusivamente, Open Source Software è completato, dopo diversi anni di sperimentazione e di applicazione nel comune di Pinhel.

Il fatto che il software Open Source è basato su standard e supporta la maggior parte dei formati di dati aperti, permette la completa interoperabilità tra software, che consente all'utente di optare per lo strumento più adatto in ogni momento. Nonostante la nostra proposta che riguarda un insieme specifico di software, nulla impedisce di essere sostituito da una qualsiasi delle alternative esistenti nella vasta gamma di proposte per Software Open Source e Libero. Tuttavia, QGIS si presenta sempre più come la soluzione più completa, stabile e facile da usare, e il cui progetto è più dinamico, con una rapida correzione di bug e con l'implementazione quasi quotidiana di nuovi plugin che aggiunge funzionalità specifiche per le più diverse aree di attività.
## Autore
<figure>
<img src="../images/portugal_pinhelaut.png" class="align-left" height="200" alt="portugal_pinhelaut.png" />
<figcaption>Pedro Venâncio</figcaption>
</figure>

Pedro Venâncio Laureato in Geologia, Specializzazione in Software Libero e M.Sc. in Sistemi Informativi Territoriali. È stato ricercatore presso il Centro di Geofisica dell'Università di Coimbra, presso il Laboratorio Nazionale di Ingegneria Civile ed è attualmente responsabile del servizio di Cartografia e Sistemi Informativi Territoriali presso il Comune di Pinhel.

{{<content-end >}}
