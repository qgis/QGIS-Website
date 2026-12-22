---
HasBanner: false
archived: true
date: 2012-06-30
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/africa_tiger1.jpg
title: 'Sistema Informativo e di Osservazione dell''Acqua: Abilitare l''Uso di Dati
  di Osservazione della Terra per la Gestione Integrata della Risorsa Idrica in Africa'
type: case-study

---
{{<content-start >}}
# Sistema Informativo e di Osservazione dell'Acqua: Abilitare l'Uso di Dati di Osservazione della Terra per la Gestione Integrata della Risorsa Idrica in Africa
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 giugno 2012</span>
</p>

Il Water Observation and Information System (WOIS) è uno strumento software open source per monitorare, valutare e inventariare le risorse idriche in modo economicamente vantaggioso con dati di osservazione della Terra (EO). Il WOIS è stato sviluppato nell'ambito del progetto TIGER-NET, una componente importante dell'iniziativa TIGER dell'Agenzia Spaziale Europea (ESA), il cui obiettivo principale è sostenere la capacità africana di osservazione della Terra per il monitoraggio delle risorse idriche. TIGER-NET mira a sostenere la valutazione e il monitoraggio satellitare delle risorse idriche, dal bacino idrografico ai bacini transfrontalieri, fornendo alle autorità africane un pacchetto software gratuito e potente, con il relativo sviluppo delle competenze.
## Descrizione del sistema
Il WOIS può essere visto come un sistema multifunzionale composto da un database spaziale, da funzioni per estrarre ed elaborare dati EO e da strumenti e modelli integrativi per il supporto alle decisioni, per esempio la modellazione idrologica e gli strumenti di visualizzazione e analisi incorporati nel GIS. Il WOIS è progettato attorno a QGIS, che funge da interfaccia grafica utente (GUI) di front-end. QGIS è stato scelto come piattaforma centrale di integrazione per la sua GUI chiara e accessibile, la forte comunità di sviluppo, la facilità di implementare funzionalità aggiuntive con i plugin Python e l'elevata interoperabilità con i principali formati di dati GIS grazie alla libreria Geospatial Data Abstraction Library (GDAL/OGR).

Inoltre, gli Strumenti di Processing integrati, in precedenza noti come SEXTANTE, permettono di incorporare facilmente in QGIS algoritmi di geoprocessing di varie applicazioni. Sono un archivio comune per un'ampia gamma di algoritmi, alcuni nativi di QGIS e altri importati da applicazioni esterne, come GRASS GIS o Orfeo Toolbox. Durante lo sviluppo del WOIS, agli Strumenti di Processing è stato aggiunto il supporto per gli algoritmi dei software BEAM, NEST e Sentinel-1 Toolbox dell'ESA e per la configurazione e l'esecuzione di modelli idrologici basati su SWAT. Gli strumenti permettono anche di incorporare facilmente script R e Python personalizzati. Gli input e gli output degli algoritmi di Processing si possono valutare con le funzionalità di QGIS per l'I/O dei dati, la visualizzazione o la creazione di mappe.

Un vantaggio chiave di Processing è la capacità di utilizzare senza problemi funzionalità di diversi fornitori di algoritmi per l'elaborazione e l'analisi dei dati. Questo può essere usato per creare modelli di elaborazione automatica e, attraverso un plugin QGIS sviluppato durante il progetto TIGER-NET, per combinare in sequenza gli algoritmi dei diversi fornitori in catene di elaborazione basate su procedure guidate. Questa funzionalità è stata utilizzata per creare una libreria di flussi di lavoro standardizzati (con istruzioni) per l'esecuzione di attività comuni ma complesse relative all'analisi dei dati EO nella gestione delle risorse idriche.

<figure>
<img src="../images/africa_tiger1.jpg" class="align-center" style="width:100.0%" alt="africa_tiger1.jpg" />
<figcaption>L'interfaccia grafica utente del WOIS, con la libreria di flussi di lavoro incorporata (al centro) e il flusso di elaborazione guidato da wizard (a destra)</figcaption>
</figure>

L'uso operativo e pratico del WOIS per sostenere la gestione integrata delle risorse idriche in Africa è stato dimostrato attraverso una serie di casi dimostrativi che coprono una vasta gamma di temi. Questi includono: la qualità dell'acqua dei laghi; il monitoraggio delle inondazioni; il degrado del territorio e la caratterizzazione dei suoli; la mappatura di corpi idrici e la modellizzazione idrologica. I casi dimostrativi hanno diverse fasi. Innanzitutto vengono sviluppati flussi di lavoro personalizzati e completi per i prodotti e le applicazioni richiesti. Tali flussi di lavoro vengono successivamente utilizzati per la derivazione del prodotto su aree significative e periodi di tempo richiesti dagli utenti. Nella fase finale, i flussi di lavoro (vale a dire la loro stabilità / prestazioni e facilità d'uso) così come i risultati del prodotto sono in fase di valutazione in stretto dialogo con gli utenti.

<figure>
<img src="../images/africa_tiger2.jpg" class="align-center" style="width:100.0%" alt="africa_tiger2.jpg" />
<figcaption>Monitoraggio delle inondazioni con Sentinel-1 nella pianura alluvionale di Caprivi, Namibia.</figcaption>
</figure>

## Conclusione
Lo sviluppo di WOIS rappresenta un esempio di successo di un modello di sviluppo collaborativo e basato sull'utente, in cui le funzionalità sono state progettate, sviluppate e valutate attraverso casi proposti dall'utente al fine di dimostrare l'impatto reale del sistema sul miglioramento della gestione dell'acqua e sui piani di gestione integrati delle risorse idriche. Il WOIS è già implementato nelle principali autorità dei bacini idrografici africani, in diversi ministeri e agenzie africani, nonché in organizzazioni di ricerca e umanitarie. Continuerà quindi a svilupparsi in risposta a continue richieste degli utenti per nuove funzionalità e miglioramenti funzionali e grazie a miglioramenti generali di software, algoritmi e metodi.

Un'attenzione particolare sarà rivolta a garantire il supporto e l'implementazione della capacità di elaborazione per il nuovo sistema satellitare Sentinel integrando gli strumenti ESA Sentinel in WOIS e sviluppando flussi di lavoro dedicati. La prossima versione di WOIS (prevista nella seconda metà di aprile 2015) includerà già Sentinel-1 e una serie di flussi di lavoro che utilizzano questo nuovo set di dati radar per il monitoraggio delle inondazioni, la mappatura del corpo idrico, ecc. Questo trasformerà WOIS in un sistema di monitoraggio pienamente operativo. Attraverso la fornitura di questo sistema con licenza libera, potente ed estensibile, e attraverso il continuo sviluppo delle capacità e degli sforzi di formazione, il progetto si sforza di costruire le basi per un'ulteriore estensione, vale a dire il lancio in altri paesi e regioni in Africa e oltre.
## Riferimenti
- Bauer-Gottwein, P., Jensen, I. H., Guzinski, R., Bredtoft, G. K. T., Hansen, S., & Michailovsky, C. I. (2015). Operational river discharge forecasting in poorly gauged basins: the Kavango River basin case study. Hydrology and Earth System Sciences, 19(3), 1469-1485.
- Guzinski, R.; Kass, S.; Huber, S.; Bauer-Gottwein, P.; Jensen, I.H.; Naeimi, V.; Doubkova, M.; Walli, A.; Tottrup, C. Enabling the Use of Earth Observation Data for Integrated Water Resource Management in Africa with the Water Observation and Information System. Remote Sens. 2014, 6, 7819-7839.
- Walli, A., Tottrup, C., Naeimi, V., Bauer-Gottwein, P., Bila, M., Mufeti, P., Tumbulto, J.W., Rajah, C., Moloele, L.S. & Koetz, B. "TIGER-NET---Enabling an earth observation capacity for integrated water resource management in Africa," presentato all'ESA Living Planet Symp., Edinburgh, U.K., Sep. 11--13, 2013.

## Collegamenti
- Maggiori informazioni sul software WOIS e sul progetto TIGER-NET sono disponibili sul sito web del progetto: www.tiger-net.org
- Maggiori informazioni sull'iniziativa TIGER dell'ESA sono disponibili sul sito web dell'iniziativa: <http://www.tiger.esa.int/> Il WOIS si può scaricare (previa registrazione) dal sito web di TIGER (<http://www.tiger.esa.int/page_eoservices_wois.php>), mentre il codice sorgente dei plugin, degli script, dei modelli e dei flussi di lavoro sviluppati è disponibile nella pagina GitHub del progetto (<https://github.com/TIGER-NET>)
- Maggiori informazioni sui nuovi satelliti Sentinel sono disponibili sul sito web dell'ESA: <http://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Overview4>

### Autore
Questo articolo è stato scritto da Radoslaw Guzinski (sviluppo del software WOIS) con i contributi dei team tecnici di TIGER-NET presso DHI-GRAS (www.dhi-gras.com), GeoVille (www.geoville.com), le università tecniche di Vienna (<http://rs.geo.tuwien.ac.at/>) e Copenaghen (<http://www.env.dtu.dk/>) e l'Agenzia Spaziale Europea ( www.esa.int).

{{<content-end >}}
