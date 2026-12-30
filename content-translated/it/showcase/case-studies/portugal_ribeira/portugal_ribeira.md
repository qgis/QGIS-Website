---
draft: 'true'

---
# QGIS e GRASS per la modellazione di corridoi ecologici per i lupi nel Nord del Portogallo
Il lupo iberico è una sottospecie del lupo grigio che esiste solo nel nord del Portogallo e in Spagna, con piccoli gruppi isolati a sud del fiume Douro. Nel secolo scorso ha subito una forte regressione, ed è una specie "vulnerabile" in Spagna e "in pericolo" in Portogallo. Oggi in Portogallo ci sono solo circa 300 lupi, a causa della forte persecuzione e della distruzione e frammentazione dell'habitat.

![Study area in Portugal](./images/portugal_ribeira1.png){.align-right}

Ribeira de Pena è un comune nel distretto di Vila Real nel nord del Portogallo. E 'un comune rurale, caratterizzato da agricoltura, pascolo, foreste, montagne, valli e diversificata fauna e da bassa densità umana, che offre rifugio e cibo per lupi. Situato in una zona di transizione tra l'aspro e montuoso Trás-os-Montes e il verdeggiante Minho, Ribeira de Pena è uno dei comuni che possono offrire un corridoio ecologico tra le aree con una concentrazione maggiore del lupo a nord con la più bassa concentrazione nel sud.

Ho iniziato a usare il software GIS durante il mio corso di biologia, e più spesso durante la mia tesi di laurea. In quel momento ho usato principalmente il software proprietario. Dopo che ho finito la mia laurea, non ho più utilizzato il software proprietario.

Nel frattempo, sono entrato nel nuovo mondo di Linux. Dopo di che sono stato contattato per aiutare alcuni ricercatori di modellare corridoi ecologici per i lupi a Ribeira de Pena, utilizzando GIS, in quanto non hanno mai lavorato con questo tipo di software. Poiché stavo già usando Linux invece di Windows, il mio primo problema era che il software da utilizzare. Poi ho sentito parlare di QGIS e ho deciso di fare un tentativo, anche se sembrava molto riduttivo e incompleto, rispetto a ciò che già sapevo. Ho subito capito che mi sbagliavo, e sono davvero entusiasta per la capacità analitica di QGIS, specialmente con l'integrazione GRASS.

Per modellare i corridoi ecologici abbiamo usato QGIS insieme al plugin GRASS. Abbiamo usato diverse informazioni geografiche insieme ai dati di presenza della specie. Ecco alcune delle funzioni di QGIS e di GRASS usate in questo caso, solo per citarne qualcuna:
- plugin Interpolazione in QGIS: per creare un modello di elevazione digitale (DEM)
- r.watershed in GRASS: per creare i corsi d'acqua dal DEM
- r.grow.distance in GRASS: genera un layer raster della distanza dagli elementi del layer in ingresso
- r.reclass in GRASS: per riclassificare i layer della mappa
- r.slope.aspect.slope in GRASS: per calcolare la pendenza dal DEM
- r.mapcalculator in GRASS: per calcolare semplici operazioni di algebra delle mappe
- r.cost.coord in GRASS: crea una mappa raster che mostra il costo cumulativo dello spostamento tra diverse posizioni geografiche su una mappa raster in ingresso, in cui i valori di categoria delle celle rappresentano il costo
- r.drain in GRASS: Traces a flow through an elevation model on a raster map \---- the one used to create the corridors

Con questo lavoro abbiamo ottenuto una mappa dei potenziali corridoi ecologici per il lupo nel comune di Ribeira de Pena. Sono aree che i tecnici del comune devono considerare quando pianificano le misure di conservazione della specie. Questi corridoi sono di estrema importanza perché possono collegare i fragili branchi di lupi di Vila Real, a sud, con quelli del nord, che sono in continuità con quelli di Peneda-Gerês e della Spagna, molto più stabili. Hanno particolare importanza i corridoi che attraversano insediamenti umani, come piccoli villaggi, città e strade. Queste aree devono essere considerate critiche per la conservazione del lupo e richiedono misure per ridurre l'impatto umano su questa specie.

![Ecological corridors and critical conservation areas for wolves in northern Portugal.](./images/portugal_ribeira2.png){.align-right width="100.0%"}
## Conclusione
Sia QGIS sia il plugin GRASS sono molto intuitivi, con un'interfaccia facile da usare e tutte le funzioni essenziali per eseguire la maggior parte delle analisi. Per quello che ho potuto vedere, QGIS e GRASS funzionano bene quanto i programmi proprietari che conoscevo meglio dai tempi dell'università, con il grande vantaggio di essere software libero e open source, utilizzabile su ogni computer o portatile senza licenze, con aggiornamenti costanti e, soprattutto, con la possibilità di contribuire al suo miglioramento e/o di suggerire agli sviluppatori qualche funzione essenziale.

Passare a Linux e poi a QGIS e GRASS è stata una delle mie scelte migliori e, anche se può mancare ancora qualcosa, facilmente risolvibile in futuro con gli sviluppatori, non mi pento della decisione e consiglio a tutti di usarli.
## Autore
![Monica Almeida](./images/portugal_ribeiraaut.png){.align-left height="200px"}

Questo articolo è stato scritto nel mese di luglio del 2012 da Monica Almeida. È una biologa che lavora in un'organizzazione non governativa per la conservazione del lupo in Portogallo.
