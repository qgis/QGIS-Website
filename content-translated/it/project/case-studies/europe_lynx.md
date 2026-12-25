---
HasBanner: false
archived: true
date: 2015-02-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/europe_lynx1.png
title: Analisi dell'habitat della lince nei Carpazi meridionali
type: case-study

---
{{<content-start >}}
# Analisi dell'habitat della lince nei Carpazi meridionali
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 febbraio 2015</span>
</p>

Un caso di studio per promuovere la comprensione di base della modellazione dell'habitat della fauna selvatica per gli studenti sulla base di dati open source.
## Introduzione
Alle prese per la prima volta con la modellazione basata sul GIS, un gruppo di lavoro di studenti di scienze forestali della University for Sustainable Development Eberswalde (HNEE) ha svolto una ricerca bibliografica sull'idoneità dell'habitat e sul comportamento della lince eurasiatica (*Lynx lynx*). Nel modulo 'Applied GIS in Natural Resource Management', con la guida del Prof. Mund, gli studenti hanno scoperto presto la complessità dell'argomento, soprattutto per quanto riguarda l'adattabilità delle specie ad ambienti che cambiano. Poiché in inglese sono pubblicate poche ricerche sull'habitat della lince sul versante rumeno, abbiamo continuato il progetto basandoci solo su insiemi di dati liberamente disponibili e software open source, con l'obiettivo di acquisire conoscenze concettuali sulla modellazione dell'habitat, rafforzare le competenze sugli strumenti QGIS più usati e creare, nel processo, un **modello esperto di base**.
## Metodologia
Tutti i dati raccolti sono stati elaborati con QGIS 2.6 e 2.8, proiettati in ETRS89 / ETRS-LAEA e memorizzati secondo la direttiva INSPIRE per soddisfare gli standard UE. È stato definito e applicato a tutti i dati di input un **indice discreto dei pesi** globale.

<figure>
<img src="../images/europe_lynx1.png" alt="europe_lynx1.png" />
<figcaption>Figura 1: flusso di lavoro - modello esperto dell'habitat della lince</figcaption>
</figure>

**Descrizione del flusso di lavoro**
- Area di interesse \[Passo I -- II\]: in base alle aree dei parchi nazionali selezionate e aggiungendo un buffer di 10 chilometri, è stato creato un perimetro di delimitazione minimo \[α\], ritagliato con il contorno del fiume Danubio (derivato da Corine Land Cover 2006). Altri strumenti di ritaglio \[β\] sono stati applicati a tutti i dati aggiuntivi come passo iniziale di preparazione (Figura 2)
- Modello di idoneità della copertura del suolo \[Passo IX\]: \[γ\] gli input III e IV sono stati trasformati in shapefile usando la funzione integrata #Polygonize. I dati Corine Landcover (2006) sono stati riclassificati con il Calcolatore Campi per raggruppare le classi di uso del suolo e assegnare i rispettivi valori dell'indice. Un'elaborazione simile è stata applicata ai dati Hansen Forestcover (2000), estraendo solo le aree con una copertura uguale o superiore al 75 %. Il sottomodello IX è stato prodotto usando le funzioni #Merge Shapes, per combinare III con IV, e #Rasterize

*Nota: le classi di copertura del suolo sono state raggruppate per possibile presenza di lince e attività umana. Sebbene tecnicamente di origine più antica, le informazioni relative ai valori di copertura forestale sono state integrate per indicare il miglioramento degli habitat e come esempio generale di aggregazione di set di dati spaziali*.
- Modello di idoneità dell'habitat \[Passo X\]: \[δ\] un indice di idoneità dell'elevazione è stato derivato da AsterDEM 2.0 \[VI\] e, insieme a un indice di densità di popolazione \[V\], è stato integrato nel modello finale di idoneità dell'habitat (Figura 3) usando #Raster calculator

```
    Cover Suitability Model * Population Density Index * Elevation Suitability Index
```
*Nota: definire la foresta (copertura \>= 75 %) come la più idonea e usare i dati di elevazione per ridurre i valori dell'indice al di sopra del limite presunto degli alberi è concettualmente legato all'habitat del cervo come preda principale*
- Modello di accessibilità potenziale dei cacciatori \[Passo XI\]: applicando lo strumento #Terrain analysis \[ε\], un layer della pendenza è stato estratto dai dati del DEM e combinato \[η\] con un layer della distanza dalle strade, prodotto elaborando i dati stradali OSM rasterizzati con la funzione #Proximity e assegnando i valori dell'indice con #Reclassify grid values

```
                          Slopelayer
    Road distance * ( 1 + ----------- )
                             100
```
- Modello del valore di conservazione \[Passo XII\]: è il risultato della funzione #Raster calculator: (Figura 4)

```
    (Habitat Suitability Model * Hunter Accessibility Model)
    --------------------------------------------------------
                           2
```
*Nota: il modello di accessibilità per i cacciatori indica la diminuzione della probabilità che i cacciatori accedano all'area a maggiore distanza dalle strade e pendenza crescente*.

<figure>
<img src="../images/europe_lynx2.png" alt="europe_lynx2.png" />
<figcaption>Figura 2, 3 e 4</figcaption>
</figure>

## Conclusione
Guardando al risultato finale (Figura 3), una prima analisi del potenziale habitat è sembrata avere successo, ma, cosa ancora più importante, la stessa modellazione di base si è rivelata meno difficile di quanto inizialmente previsto. La nostra scelta di aggiungere un sottomodello per l'accessibilità per i cacciatori ci ha permesso di implementare un'altra dimensione in termini di valutazione del rischio dell'habitat, che può essere semplicemente annidata nello scenario già esistente e utilizzata per determinare le necessità di protezione sotto aspetti, ad esempio, dello sviluppo delle infrastrutture. Tuttavia, alcune informazioni cruciali sugli habitat, come la struttura forestale (la nostra massima idoneità dell'habitat) non possono essere ricavate dai dati disponibili e, in combinazione con il complesso comportamento delle specie, il risultato deve quindi essere inteso come base e incompleto. Ulteriori fattori non implementati in questa fase sono la mortalità stradale, la rugosità del terreno e la presenza di prede dettagliata.

Oltre al suo carattere open source e disponibile gratuitamente, il software QGIS è stato oggetto di importanti sviluppi negli ultimi anni. Abbiamo fatto un'esperienza molto positiva con l'integrazione del tool box, permettendo l'utilizzo di vari strumenti GRASS e SAGA, anche per utenti inesperti. Non si sono verificati problemi di compatibilità nonostante i frequenti cambiamenti tra le diverse versioni, e la generale assenza di restrizioni amministrative può essere un potente vantaggio quando si lavora intuitivamente con i set di dati. Siamo ansiosi di vedere ulteriori miglioramenti, soprattutto per quanto riguarda il model builder integrato.
## Riferimenti
- Kaczensky, P., Chapron, G.,von Avrx, M., Huber, D., Andrén, H. & Linnell, J. (December 2012): Status, management and distribution of large carnivores in Europe. Document European Commission.
- Schadt, S., Revilla, E., Wiegand, T., Knauer, F., Kaczensky, P., Breitenmoser, U., Bufka, L., Cerveny, J., Koubek, P., Huber, T., Stanisa, C. & Trepl, L. (2002): Assessing the suitability of central European landscapes for the reintroduction of Eurasian lynx. Article Journal of Applied Ecology.
- Salvatori, V. (2004): Conservation areas for large carnivores in the Carpathian Mountains. PhD Thesis.
- Podgórski, T., Schmidt, K., Kowalczyk, R. & Gulczyñska, A. (2008): Microhabitat selection by Eurasian lynx and its implications for species conservation. Acta Theriologica 53: 97--110.
- Boutros, D. (March 2002): Characterization and assessment of suitability of Eurasian lynx (Lynx lynx) den sites. KORA Report No. 12e, Diploma thesis.

### Autori
Angela Dichte, Luca Ehrminger, Silvana Garcia Travesi Reyes, Tobias Hoppe e David Winger sono studenti del quarto semestre del programma di studio International Forest Ecosystem Management B.Sc., Anne Gnilke e Henri Hiltunen è uno studente di scambio della Mikkeli University of Applied Sciences, Finlandia. Il Prof. Mund è docente di GIS e telerilevamento presso la HNE Eberswalde dal 2010 e ha fornito guida e supporto tecnico al progetto.

Contatta Luca.Ehrminger(at)hnee.de, David.Winger(at)hnee.de, o il Prof.Dr.Jan-Peter Mund: Jan-Peter.Mund(at)hnee.de per ulteriori informazioni.

{{<content-end >}}
