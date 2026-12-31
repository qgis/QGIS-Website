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

The final tool I use is Adobe After Effects as I have recently got into animating my maps to take the user on a journey. As used in the Land Rush series recently:
- [Land Rush Ethiopia](https://ig.ft.com/sites/land-rush-investment/ethiopia/)
- [Land Rush Myanmar](https://ig.ft.com/sites/land-rush-investment/myanmar/)
- [Land Rush Indonesia](https://ig.ft.com/sites/land-rush-investment/indonesia/)

**QGIS**: Do you use other spatial tools or GIS besides QGIS, and if yes, which ones?

**Steven**: QGIS all the way for me, but as mentioned above some of my colleagues use Map Publisher as well.

![](../images/ft_isis-air-strikes_febupdate.png)

*Example: Strikes on Syria in February 2016.*

**QGIS**: Can you describe the strengths and weaknesses of QGIS regarding the tasks you have to do?

**Steven**: When I first used QGIS I saw it as a specialist tool, fit for only dealing with specific tasks. I really didn't see it a production tool. In late 2014 two of my colleagues went on a QGIS course held by Alasdair Rae at Sheffield University. They both enthused about how good QGIS was, so I took it upon myself to evaluate it as a tool that could be used to produce all our maps.

Within about two weeks I was convinced that it would be viable. The main selling point was the ability to set up style guides for everything including zoom level styling for street-level maps.

I have a system set up where we have sets of Google sheets with columns for name, lat, long, marker-icon, fontweight, fontsize and whether you want the marker visible or not.

The marker icon is a dropdown connected to a vLookUp table which fills in all the details for that marker.

So all I have to do is download the csv, import it into QGIS, apply a style and I have a map that is 95% ready to go.

To be perfectly honest I can't think of any weaknesses, there are a couple of things that I would like to see or be able to do but, I don't see that as a weakness, just a missing feature.

![](../images/ft_chinaMigration.png)

*Example: Urban Attraction and Migration within China.*

**QGIS**: What are the concepts or features you like the most in QGIS?

**Steven**: There are numerous features that I would class as life savers! But primarily Quick OSM and Georeferencer have saved me so much time, this is absolutely essential when deadlines are tight. Which, when working for a news organisation, is usually 90% of the time.

![](../images/ft_china_henanGuangdong.png)

*Example: Urban Attraction and Migration within China. Detail views.*

**QGIS**: What features or functionality in QGIS do you miss the most? Do you have a list of missing features that would help you a lot if implemented?

**Steven**: A couple of things I would like to see in future versions are\...

Bezier curve support, this would be particularly useful in conjunction with Georeferencer. I know there is a spline plugin but it doesn't give you the full control a bezier curve would.

Being able to save as image at larger file sizes. Currently this is the only way I can create a georeferenced crop of a DEM file to take into Blender. But it is limited to the size of your screen. If I had an 8,000 pixel DEM file loaded into QGIS I would like to be able to export the crop at a larger size than my screen for use in HD video for example.

**QGIS**: If you miss certain features in QGIS that would help you - would you consider improving QGIS yourself (with coding in QGIS core or Python plugins), or would you consider to hire a QGIS developer to implement the missing feature for you? Or would you instead look for other tools to fill in that gap?

**Steven**: I certainly don't have the necessary skills to do the coding myself, I'm fairly proficient in Javascript but would struggle with Python. I would love to hire a developer to get features implemented but unfortunately I'm not in control of any budgets, so I use other tools to get around this.

![](../images/ft_us_broadband_internet_subscription.png)

*Example: Percentage of households with a broadband internet subscription in the US.*

**QGIS**: Let\'s talk about user experience - the QGIS team is aware that there are various places in the UI (dialogs, panels, etc) that could be improved a lot. Can you tell us a little bit where in the UI you see the biggest potential for a UI overhaul?

**Steven**: I think the main tools are fine as they are, once you are familiar with them they're pretty obvious. However, one thing I do find a little frustrating is trying to hunt down a plugin once it's been installed. They either create their own menu (MMQGIS), live under one of the menus (Georeferencer) or create their own icon (threejs). It would be handy to have a plugin window that has all installed plugins in it. Again this isn't a deal breaker but would make it easier than hunting in several different locations.

**QGIS**: Thank you for your time and the work you do for promoting and documenting workflows in QGIS!

![](../images/ft_potrait_steve_bernard.jpg)

*Portrait of Steve Bernard. Interactive Design Editor at Financial Times.*

**Steven**: A pleasure, I'm almost evangelical about QGIS! Hence the [31 video tutorials](https://t.co/6aTE6G8h0T) and always happy to spread the word.

Interview questions by A. Neumann and T. Sutton. April 2016.

{{<content-end >}}
