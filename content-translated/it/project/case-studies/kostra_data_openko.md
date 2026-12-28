---
HasBanner: false
archived: false
date: 2026-03-23
draft: false
featured: true
section: progetto
sidebar: true
thumbnail: images/thumbnail_openko.webp
title: Dati KOSTRA gratuiti su openko.de
type: case-study

---
{{<content-start >}}
# Dati KOSTRA gratuiti su openko.de
Questo articolo presenta il progetto [openko.de](https://www.openko.de/), che offre i **dati KOSTRA in modo strutturato, facile da usare e gratuito**. I contenuti della piattaforma sono stati realizzati in gran parte con QGIS.
## Informazioni su KOSTRA
KOSTRA (noto anche come KOSTRA-DWD) è un catalogo delle precipitazioni intense pubblicato dal Servizio Meteorologico Tedesco (in tedesco "Deutscher Wetterdienst", DWD). L'acronimo sta per *Regionalizzazione e valutazione coordinata delle precipitazioni intense* (in tedesco "Koordinierte Starkniederschlagsregionalisierung und -auswertung").

Il catalogo contiene dati raster sulle altezze e sulle intensità di precipitazione in funzione della durata della pioggia e del tempo di ritorno. L'insieme dei dati copre l'intero territorio della Germania.

Per decenni i dati KOSTRA sono stati disponibili presso il DWD solo a pagamento. In seguito a una modifica della legge sul DWD nel 2017, questi insiemi di dati sono diventati liberamente accessibili.

Anche se i dati sono disponibili sia con sia senza riferimento spaziale, la loro struttura non è particolarmente facile da usare e richiede utenti esperti. Le tabelle PDF ben strutturate che riassumono i valori di precipitazione sono ancora disponibili solo a pagamento, attualmente 70 € (netti) per cella della griglia.
## Che cos'è openko.de?
Dal 2022 il sito web openko.de offre oltre **21.000 tabelle e mappe PDF alternative** da scaricare gratuitamente. Oltre ai dati tabellari, ogni PDF include una mappa che mostra la posizione della cella della griglia corrispondente.

![Estratto di esempio di una tabella PDF KOSTRA con mappa](../images/screenshot_pdf_example_table_and_map.webp)

Si arriva alla cella della griglia KOSTRA desiderata attraverso una mappa web ([Mappa interattiva KOSTRA-DWD-2020](https://www.openko.de/kostra-dwd-2020-tabellen-kostenlos-herunterladen/)) con ricerca dell'indirizzo integrata (fai clic su "Interaktive Karte KOSTRA-DWD-2020" per aprire la mappa).

![Selezione delle celle della griglia tramite mappa web](../images/screenshot_qgis2web_raster_selection.webp)

Il progetto è stato accolto molto bene. Tra i suoi utenti ci sono soprattutto studi di ingegneria, imprese di costruzioni ed enti pubblici che hanno bisogno dei dati KOSTRA per la progettazione e la verifica di infrastrutture idrauliche. Anche le università usano openko.de per offrire agli studenti un accesso facile ai dati KOSTRA.

Il successo del progetto si può esprimere anche in numeri: dal lancio nel luglio 2022 a marzo 2026 sono state **scaricate più di 200.000 tabelle**. A 70 € per tabella (il prezzo del DWD), questo corrisponde a un **valore totale di oltre 14.000.000 di euro**!
## Come è stato creato openko.de e il ruolo di QGIS
Le tabelle sono state create con il **layout di stampa di QGIS** e dimostrano come le funzionalità standard di QGIS possano trasformare i dati grezzi in risultati ben strutturati e gradevoli alla vista.

Per facilitare l'elaborazione in QGIS, le tabelle delle precipitazioni sono state prima fuse in un unico file CSV con uno script Python. Il risultato è un insieme di dati di oltre 45 MB, che **contiene 351.759 righe e oltre 10,2 milioni di valori**.

Ogni riga contiene l'ID di una cella della griglia, che permette di assegnare i dati alla cella giusta. Nel layout, i valori di precipitazione e le informazioni sull'incertezza sono combinati in tabelle.

Questo approccio funzionava bene per l'insieme di dati KOSTRA-DWD-2010, più piccolo, ma con KOSTRA-DWD-2020 sono emersi problemi di prestazioni. La generazione dell'**atlante** richiedeva tempi di elaborazione eccessivi, perché i dati dovevano essere ricaricati per ogni cella della griglia. Secondo una stima approssimativa, creare circa 16.000 tabelle avrebbe richiesto circa 11 giorni.

La soluzione è stata semplice: l'insieme dei dati è stato diviso in quattro parti e le tabelle sono state generate contemporaneamente con quattro istanze di QGIS in parallelo. Il tempo totale di elaborazione si è così ridotto a circa un giorno.

Sono stati sviluppati altri script Python per:
- Generare le pagine di scaricamento in formato HTML, con metadati come comuni, stati federali e codici postali
- Caricare le immagini di anteprima e i file PDF tramite l'API di WordPress

La mappa web è stata creata con il [plugin qgis2web](https://plugins.qgis.org/plugins/qgis2web/). Contiene solo due layer: una mappa base topografica e la griglia raster.

I collegamenti per lo scaricamento sono generati in modo sistematico in base agli ID delle celle della griglia, così ogni elemento include un collegamento diretto alla propria pagina di scaricamento. Facendo clic su una cella della griglia si apre un popup con il collegamento corretto alla pagina di scaricamento.
## Sorgenti dati
Sono state usate le seguenti sorgenti dati aperte:
- Dati KOSTRA del DWD:<br />https://opendata.dwd.de/climate_environment/CDC/grids_germany/return_periods/precipitation/KOSTRA/
- Mappa base topografica TopPlusOpen dell'Agenzia federale per la cartografia e la geodesia (in tedesco "Bundesamt für Kartographie und Geodäsie"):<br />https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/Datenquellen_TopPlusOpen.html

## Prospettive
Di recente è stata sviluppata un'API REST ([API REST](https://www.openko.de/rest-api-kostra-dwd-2020/)) per dare accesso ai dati KOSTRA. Attualmente è disponibile in versione beta e funziona in modo affidabile.

Il rilascio ufficiale è previsto per luglio 2026, in coincidenza con il quarto anniversario di openko.de. Questo rilascio farà parte di una riprogettazione completa del sito web, che **introdurrà anche altri formati di dati** accanto agli attuali risultati in PDF.
## Autore
![Alexander Altnöder](../images/alexander_altnoeder.webp)

Alexander Altnöder è un geologo tecnico che vive nella regione della Ruhr, in Germania. Lavora molto con il GIS e la programmazione, sia per professione sia nel tempo libero.

{{<content-end >}}
