---
HasBanner: false
archived: false
date: 2016-04-01
draft: false
featured: true
section: progetto
sidebar: true
thumbnail: images/ft_europe_migration_balkan-route.png
title: Uso di QGIS nel team grafico del Financial Times
type: case-study

---
{{<content-start >}}
# Uso di QGIS nel team grafico del Financial Times
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 aprile 2016</span>
</p>

## Intervista a Steven Bernard (Interactive Design Editor)
Steven è Interactive Design Editor al Financial Times. Puoi trovarlo su [Twitter](https://twitter.com/sdbernard). Pubblica anche utili [video tutorial su Youtube](https://t.co/6aTE6G8h0T) dedicati ad alcune attività cartografiche in QGIS.

**QGIS**: Steven, come si chiama il team in cui lavori al FT? Puoi raccontarci qualcosa su quello che fa il tuo team al FT?

**Steve**: Il nostro team è in una fase di transizione: abbiamo un nuovo responsabile della visualizzazione dei dati, Alan Smith OBE (in precedenza all'ONS), che sta rinnovando le cose e creando un unico team grafico. Tradizionalmente avevamo un team per la grafica web e uno per la grafica su carta. Il team della carta era responsabile di tutta la grafica del giornale e della creazione delle versioni adatte al web. Il mio team era responsabile di tutti i contenuti solo web e lavorava a stretto contatto con i produttori e gli sviluppatori interattivi per progettare la grafica interattiva.

Il nuovo team permetterà uno scambio di competenze molto maggiore tra i diversi media.

Alan ha introdotto un unico flusso di lavoro digitale per il nostro team, che comprende l'uso di d3 per creare un vocabolario grafico più ampio e ridurre il tempo necessario per creare gli elementi visivi.

![](../images/ft_europe_migration_balkan-route.png)

*Esempio: flussi migratori. Rotta dei Balcani occidentali.*

**QGIS**: Quante persone lavorano nel tuo team?

**Steven**: Contando tutti i designer, gli sviluppatori, i produttori e gli statistici, siamo un team di 24 persone

**QGIS**: Qual è il tuo ruolo specifico nel team?

**Steven**: Siamo un reparto multidisciplinare, quindi non ho un vero e proprio ruolo specifico. Mi occupo di produrre design adattivi per la grafica interattiva e di sviluppare il front-end degli interattivi meno complessi (per esempio [Inside Isis Inc: The journey of a barrel of oil](http://ig.ft.com/sites/2015/isis-oil/)). Produco anche ogni giorno i normali grafici e le mappe legati alle notizie. Negli ultimi due anni mi sono concentrato sullo sviluppo della nostra offerta cartografica al FT. QGIS è stato determinante nel cambiare il modo in cui produciamo le mappe e, insieme ad altri strumenti come Blender, mi ha aiutato a essere più creativo nel modo di affrontarle.

![](../images/ft_nigeria-migration_animation.gif)

*Esempio: animazione del viaggio di Dora dalla Nigeria alla Sicilia, uno delle migliaia affrontati ogni anno dalle donne vittime di tratta.*

**QGIS**: Puoi raccontarci qualcosa di te? Qual è il tuo percorso di studi? Che cosa facevi prima di entrare nel team di visualizzazione dei dati del FT?

![](../images/ft_gotthard-tunnel.png)

*Esempio: tunnel ferroviario e stradale del Gottardo, nelle Alpi svizzere.*

**Steven**: Ho una formazione tradizionale da illustratore scientifico. Che cos'è, vi chiederete? Significa produrre illustrazioni per riviste mediche, pubblicazioni di storia naturale e tutto ciò in cui si cerca di trasmettere visivamente un'informazione che una fotografia non può dare. Pensate agli schemi che mostrano il sistema circolatorio umano o la procedura per sistemare un osso rotto. Purtroppo, quando ho finito l'università, non c'era molta richiesta per quel tipo di lavoro e sono finito al FT quasi per caso. Sono sempre stato bravo in matematica, che secondo me è importante quando si lavora con le visualizzazioni di dati, e mi ha certamente aiutato anche con la programmazione.

**QGIS**: Come hai scoperto QGIS?

**Steven**: Ho scoperto QGIS nel 2013, quando lavoravamo a un [progetto di mappatura delle etnie del Medio Oriente](http://ig.ft.com/features/2013-07-19_middleeast_religion_map/dist/index.html)

Lo abbiamo usato per georeferenziare mappe create da un professore della Columbia University. All'inizio ho trovato molto difficile usare lo strumento per disegnare e aggiungere elementi, probabilmente perché era diverso da tutto quello che avevo usato in Adobe Illustrator nei 17 anni precedenti! Trovavo anche frustrante dover salvare due volte: una volta finita la modifica dello shapefile e poi di nuovo per salvare il progetto. Ma dipendeva solo dalla mia inesperienza con il programma, e alla fine ha fatto esattamente quello che ci serviva: produrre shapefile da aggiungere a una mappa base di Mapbox.

**QGIS**: Qual è il ruolo di QGIS nei tuoi flussi di lavoro abituali?

**Steven**: QGIS è ormai parte integrante del nostro flusso di lavoro cartografico. Non uso nessun altro strumento GIS per creare le nostre mappe, anche se alcuni membri del team usano pure Map Publisher, perché si trovano meglio restando in Adobe Illustrator. Direi che oggi l'80% delle nostre mappe è prodotto in QGIS.

![](../images/ft_blm-federal-land-map.png)

*Esempio: terreni pubblici negli Stati Uniti.*

**QGIS**: Quali altri strumenti usi oltre a QGIS e come li combini?

**Steven**: Se si tratta di una semplice mappa di localizzazione, il 95% del lavoro si fa in QGIS e la rifinitura finale in Adobe Illustrator.

Se sto preparando una mappa del rilievo, il processo è molto più complesso. Recupero i file DEM da Nasa Earth Explorer e li porto in QGIS per ritagliarli alla dimensione giusta. Poi porto il DEM ritagliato in Blender per creare un rendering 3D. Se uso un'immagine satellitare sovrapposta all'ombreggiatura, scarico un'immagine BlueMarble dalla Nasa e porto in Blender anche quella. Il rendering esportato da Blender torna poi in QGIS, dove lo uso come layer di sfondo. Se necessario, prima lo ritocco in Photoshop.

Per le mappe adattive come quelle della [storia sul petrolio dell'Isis](http://ig.ft.com/sites/2015/isis-oil/) ho usato tutti gli strumenti citati, ma il passo finale è uno script open source per Adobe Illustrator sviluppato da Archie Tse del New York Times. Mi permette di creare versioni adattive delle mie mappe che funzionano su tutti i dispositivi.

Un altro strumento utile è Google My Maps, che permette ai giornalisti di tutto il mondo di segnare posizioni su una mappa: poi possiamo scaricarle come file kmz e importarle direttamente in QGIS.

L'ultimo strumento che uso è Adobe After Effects: di recente ho iniziato ad animare le mie mappe per accompagnare l'utente in un viaggio, come nella recente serie Land Rush:
- [Land Rush Ethiopia](https://ig.ft.com/sites/land-rush-investment/ethiopia/)
- [Land Rush Myanmar](https://ig.ft.com/sites/land-rush-investment/myanmar/)
- [Land Rush Indonesia](https://ig.ft.com/sites/land-rush-investment/indonesia/)

**QGIS**: Usi altri strumenti spaziali o GIS oltre a QGIS? Se sì, quali?

**Steven**: Per me solo QGIS, ma come ho detto alcuni miei colleghi usano anche Map Publisher.

![](../images/ft_isis-air-strikes_febupdate.png)

*Esempio: attacchi in Siria a febbraio 2016.*

**QGIS**: Puoi descrivere i punti di forza e di debolezza di QGIS rispetto alle attività che devi svolgere?

**Steven**: Quando ho usato QGIS per la prima volta l'ho visto come uno strumento specialistico, adatto solo ad attività specifiche. Non lo vedevo proprio come uno strumento di produzione. Alla fine del 2014 due miei colleghi hanno seguito un corso su QGIS tenuto da Alasdair Rae alla Sheffield University. Entrambi erano entusiasti di QGIS, quindi ho deciso di valutarlo come strumento per produrre tutte le nostre mappe.

Nel giro di circa due settimane mi ero convinto che fosse una soluzione praticabile. Il punto decisivo è stata la possibilità di impostare guide di stile per tutto, compresi gli stili in base al livello di zoom per le mappe a livello stradale.

Ho impostato un sistema con una serie di fogli Google con colonne per nome, lat, long, icona del simbolo, spessore e dimensione del carattere e per indicare se il simbolo deve essere visibile o no.

L'icona del simbolo è un menu a tendina collegato a una tabella vLookUp, che compila tutti i dettagli di quel simbolo.

Quindi devo solo scaricare il csv, importarlo in QGIS, applicare uno stile e ho una mappa pronta al 95%.

A essere sincero non mi viene in mente nessun punto debole. Ci sono un paio di cose che mi piacerebbe vedere o poter fare, ma non le considero punti deboli, solo funzionalità mancanti.

![](../images/ft_chinaMigration.png)

*Esempio: attrazione urbana e migrazione in Cina.*

**QGIS**: Quali sono i concetti o le funzionalità di QGIS che ti piacciono di più?

**Steven**: Ci sono numerose funzionalità che definirei dei salvavita! Ma soprattutto Quick OSM e il Georeferenziatore mi hanno fatto risparmiare moltissimo tempo, cosa assolutamente essenziale quando le scadenze sono strette. E quando si lavora per una testata giornalistica succede di solito il 90% delle volte.

![](../images/ft_china_henanGuangdong.png)

*Esempio: attrazione urbana e migrazione in Cina. Viste di dettaglio.*

**QGIS**: Quali caratteristiche o funzionalità ti mancano di più in QGIS? Hai un elenco di funzionalità mancanti che ti aiuterebbero molto se venissero implementate?

**Steven**: Un paio di cose che vorrei vedere nelle versioni future sono\...

Il supporto per le curve di Bezier, che sarebbe particolarmente utile insieme al Georeferenziatore. So che esiste un plugin per le spline, ma non offre il pieno controllo che darebbe una curva di Bezier.

La possibilità di salvare come immagine con dimensioni maggiori. Attualmente è l'unico modo che ho per creare un ritaglio georeferenziato di un file DEM da portare in Blender, ma è limitato alle dimensioni dello schermo. Se avessi un file DEM da 8.000 pixel caricato in QGIS, vorrei poter esportare il ritaglio con dimensioni maggiori di quelle del mio schermo, per esempio per usarlo in un video HD.

**QGIS**: Se ti mancano alcune funzionalità in QGIS che ti sarebbero utili, prenderesti in considerazione l'idea di migliorare QGIS di persona (programmando nel core di QGIS o plugin in Python) o di assumere uno sviluppatore QGIS che implementi per te la funzionalità mancante? Oppure cercheresti altri strumenti per colmare quella lacuna?

**Steven**: Di certo non ho le competenze necessarie per programmare di persona: me la cavo abbastanza bene con Javascript, ma farei fatica con Python. Mi piacerebbe molto assumere uno sviluppatore per far implementare le funzionalità, ma purtroppo non gestisco nessun budget, quindi uso altri strumenti per aggirare il problema.

![](../images/ft_us_broadband_internet_subscription.png)

*Esempio: percentuale di famiglie con un abbonamento a Internet a banda larga negli Stati Uniti.*

**QGIS**: Parliamo dell'esperienza utente: il team di QGIS sa che diversi punti dell'interfaccia (finestre di dialogo, pannelli, ecc.) si potrebbero migliorare molto. Puoi dirci in quali parti dell'interfaccia vedi il maggior potenziale per una revisione?

**Steven**: Credo che gli strumenti principali vadano bene così come sono: una volta che li conosci sono piuttosto intuitivi. Una cosa che trovo un po' frustrante, però, è andare a cercare un plugin dopo averlo installato. I plugin possono creare un proprio menu (MMQGIS), trovarsi sotto uno dei menu (Georeferenziatore) o creare una propria icona (threejs). Sarebbe comodo avere una finestra dei plugin con tutti quelli installati. Anche in questo caso non è un problema insormontabile, ma sarebbe più facile che cercare in tanti posti diversi.

**QGIS**: Grazie per il tuo tempo e per il lavoro che fai per promuovere e documentare i flussi di lavoro in QGIS!

![](../images/ft_potrait_steve_bernard.jpg)

*Portrait of Steve Bernard. Interactive Design Editor at Financial Times.*

**Steven**: A pleasure, I'm almost evangelical about QGIS! Hence the [31 video tutorials](https://t.co/6aTE6G8h0T) and always happy to spread the word.

Interview questions by A. Neumann and T. Sutton. April 2016.

{{<content-end >}}
