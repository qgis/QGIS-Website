---
HasBanner: false
archived: true
date: 2016-10-30
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/poland_ffth/toolbox.png
title: Usare QGIS per la pianificazione di reti FTTH/GPON nell'ambito dell'implementazione
  dell'Agenda digitale europea
type: case-study

---
{{<content-start >}}
# Usare QGIS per la pianificazione di reti FTTH/GPON nell'ambito dell'implementazione dell'Agenda digitale europea
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 ottobre 2016</span>
</p>

## Definizione del problema
Negli ultimi anni molti paesi dell'UE hanno avviato programmi operativi per implementare l'Agenda digitale europea (EAC), sviluppata dalla Commissione europea nel 2010. Secondo le sue linee guida, entro il 2020 ogni cittadino dell'Unione europea dovrebbe avere accesso a una connessione Internet a 30 Mbps, e almeno la metà a una connessione non inferiore a 100 Mbps.

La Polonia è uno dei paesi in cui si sta implementando l'Agenda. Grazie ai fondi dell'Unione europea, molti operatori locali possono competere con i grandi fornitori di telecomunicazioni nei servizi a banda larga ad alta velocità. Purtroppo, richiedere i finanziamenti comporta molto lavoro per preparare la documentazione adeguata, che include, tra l'altro, lo sviluppo di mappe concettuali della rete FTTH (Fiber To The Home) pianificata.

Inoltre, attualmente non esistono strumenti informatici basati sul GIS che aiutino i potenziali beneficiari a preparare la documentazione. Il problema è reso ancora più complesso dal fatto che un software di questo tipo dovrebbe permettere di creare la documentazione secondo le linee guida specifiche del programma (per esempio l'obbligo di collegare gli istituti scolastici).

Poiché abbiamo una lunga esperienza nel settore delle telecomunicazioni, gli enti che richiedevano i fondi UE ci hanno chiesto di creare un software di supporto allo sviluppo della mappa concettuale della rete FTTH. I prodotti generati dal software sviluppato dovevano velocizzare in modo significativo la preparazione della domanda.
## Descrizione della soluzione
Vista la grande popolarità, l'ampia disponibilità, l'apertura del software e le sue enormi capacità funzionali, è stato naturale scegliere QGIS come piattaforma di base per la nostra soluzione.

Secondo le linee guida del FTTH Council Europe, è fondamentale preparare prima un piano che consideri sia l'aspetto tecnico (posizionamento di cavi, muffole di giunzione, splitter) sia quello economico (domanda), basato su dati reali dei punti di indirizzo. La struttura degli edifici e la densità dell'edificato determinano la tecnologia di progettazione della rete GPON (Gigabit Passive Optical Network). Per poter pianificare la topologia della rete in modo efficiente è richiesto, tra l'altro:
- l'accesso ai dati GIS,
- l'automazione dell'elaborazione dei dati GIS,
- l'applicazione di algoritmi di ottimizzazione della rete,
- l'applicazione delle regole di ingegneria delle reti GPON.

Tutti questi elementi sono stati collegati nella piattaforma QGIS. Di seguito descriviamo brevemente come abbiamo realizzato il progetto e quali elementi funzionali sono stati integrati per creare un'unica soluzione.

Per raggiungere il nostro obiettivo avevamo bisogno di alcuni componenti funzionali, oltre alla piattaforma GIS standard:
- GRASS - una raccolta di algoritmi vettoriali e di rete,
- Plugin di QGIS - OpenLayer, QuickOSM, Scipy Point Clustering, WorkContextTracer (il nostro plugin),
- Modellatore di QGIS -- strumento per la modellazione grafica dei flussi,
- SpatiaLite - un database locale per memorizzare i dati in ingresso e in uscita.

L'intera soluzione si basava sul concetto delle cosiddette procedure guidate, che realizzano passo dopo passo il processo di preparazione del progetto tecnico di massima della rete FTTx. Con il modellatore di \'geoprocessing\' abbiamo creato modelli che richiedono all'operatore solo i dati in ingresso necessari. La complessità degli algoritmi è stata racchiusa nei modelli sotto forma di flussi progettati, che usano gli algoritmi di QGIS esistenti e richiamano script dedicati.

![](../images/poland_ffth/toolbox.png)

Per evitare che i risultati delle analisi successive si mescolassero, abbiamo fornito un plugin chiamato WorkContextTracer, che raggruppa il nostro lavoro nei cosiddetti contesti di lavoro.

![](../images/poland_ffth/workorder.png)

Gli algoritmi di rete basati sulle funzioni dei grafi disponibili in GRASS sono stati arricchiti con script per le telecomunicazioni. Abbiamo introdotto il concetto di raggruppamento della domanda, che permette di usare sia il metodo K-means sia i metodi gerarchici per aggregare i punti di domanda.

Gli script di geoprocessing, usando il layer di instradamento dei cavi e l'algoritmo di Djikstra, sviluppano una proposta di percorso dei cavi con le posizioni dei nodi in fibra ottica.

Gli operatori avevano anche bisogno di un'associazione tra i nodi di rete creati e i punti di indirizzo, per stimare il costo di ogni ramo della rete. Per svolgere questa attività abbiamo creato script che eseguono l'operazione e memorizzano i risultati in un database SpatiaLite locale. I dati dovevano essere esportabili in un foglio di calcolo, quindi abbiamo usato una libreria software libera per soddisfare questo requisito.
## Come gli utenti hanno usato lo strumento per creare il piano della rete FTTH/GPON
L'utente iniziava il lavoro aprendo un nuovo contesto di lavoro e specificando un layer in ingresso con i punti di indirizzo da analizzare. Con l'interfaccia standard di QGIS, l'utente poteva definire un insieme di domande sui punti di indirizzo e infine fornire i parametri necessari per i passi successivi dell'algoritmo.

![](../images/poland_ffth/step1_inputlayer.png)

In mancanza di informazioni sull'infrastruttura civile esistente, come layer di instradamento è stata usata una rete stradale OpenStreet opportunamente filtrata. Gli algoritmi Scipy, alimentati con i parametri in ingresso, hanno raggruppato i punti di indirizzo in aggregati di domanda, contrassegnandoli con un colore distinto che ne indica l'assegnazione a un determinato gruppo.

![](../images/poland_ffth/step1.png)

Una volta raggruppati tutti i punti di indirizzo, l'utente avviava i passi della pianificazione di massima della rete, fornendo i layer preparati nei passi precedenti e un layer con il punto di partenza della rete GPON.

![](../images/poland_ffth/step1-2_result.png)

Al termine dell'algoritmo, in QGIS sono presenti oggetti geometrici che rappresentano i cavi pianificati e le posizioni delle muffole di giunzione. In base ai dati sulla domanda e alla topologia della rete, nel database vengono memorizzate informazioni aggiuntive come la lunghezza del cavo, il suo profilo e le aree servite dal nodo.

![](../images/poland_ffth/step4_results.png)

A questo punto l'utente aveva già tutte le informazioni per sviluppare il progetto tecnico di massima della rete FTTx. L'ultima parte era la generazione del foglio di calcolo con il rapporto dei dati, che mostra tutti i dati calcolati da diverse prospettive.

![](../images/poland_ffth/report_generated.png)

![](../images/poland_ffth/report_generated_and_tranformed.png)
## Conclusione
Grazie all'uso della piattaforma QGIS e alle sue capacità di estensione, siamo riusciti a sviluppare una soluzione gratuita e open source che permette agli operatori di telecomunicazioni di preparare i documenti necessari per presentare la domanda di cofinanziamento nel programma UE che implementa l'Agenda digitale europea.

Combinando algoritmi vettoriali flessibili con gli script di ingegneria delle telecomunicazioni, abbiamo reso possibile l'uso pratico di algoritmi matematici per risolvere problemi reali di pianificazione delle reti di telecomunicazione. L'utente lavora su un insieme di dati comprensibile (comune, edificio, strada), mentre la trasformazione di queste informazioni in un modello matematico resta nascosta all'utente.

L'utente ha ottenuto molti vantaggi utili:
- Sviluppo automatico del piano della rete GPON, basato su dati disponibili pubblicamente e sulle regole di ingegneria della tecnologia GPON.
- Possibilità di personalizzare lo strumento secondo le linee guida specifiche dei programmi UE in un determinato paese.
- Grande accuratezza dei risultati, che corrispondono alle dimensioni reali.
- Generazione dei dati necessari per richiedere i fondi UE: mappa concettuale della rete, rapporto su cavi e muffole di giunzione con l'assegnazione delle aree servite.
- Possibilità di determinare con precisione i costi di costruzione e di ammortamento di ogni parte della rete, con il calcolo del costo di collegamento di ogni punto di indirizzo.
- Possibilità di ordinare i punti di indirizzo per priorità, dai più redditizi a quelli non redditizi.
- Possibilità di valutare gli indicatori economici di base, come ROI e NPV.

## Collegamenti utili e bibliografia
- <http://europa.eu/rapid/press-release_MEMO-10-200_en.htm> - informazioni sull'Agenda digitale europea
- <http://www.ftthcouncil.eu/> - Sito web dell'FTTH Council Europe
- <https://www.scipy.org/> - Sito web del progetto SciPy
- <https://ksavinetworkinventory.com/en/download-geospatial-network-inventory-free/>
  - pagina web di scaricamento dello strumento.

## Autori
La soluzione è uno strumento open source completamente gratuito. Fa parte di un progetto più ampio, basato sulle piattaforme QGIS e FreeCAD, pensato per l'uso nel settore delle telecomunicazioni.

L'autore di questa soluzione basata su QGIS è Softelnet (<https://www.softelnet.com>), un'azienda che produce e integra software per il settore delle telecomunicazioni da oltre 15 anni.

{{<content-end >}}
