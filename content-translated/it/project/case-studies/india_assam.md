---
HasBanner: false
archived: true
date: 2013-03-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/india_assam1.png
title: Monitorare le tigri con QGIS (utilizzando trappole fotografiche nel Nameri
  Tiger Reserve, Assam, India Sonitpur District)
type: case-study

---
{{<content-start >}}
# Monitorare le tigri con QGIS (utilizzando trappole fotografiche nel Nameri Tiger Reserve, Assam, India Sonitpur District)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 marzo 2013</span>
</p>

La Nameri Tiger Reserve (NTR) è una delle 3 riserve delle tigri dell'Assam e si trova nella parte settentrionale del distretto di Sonitpur, in Assam, ai piedi dell'Himalaya orientale. Estesa su un'area di 344 km quadrati, la NTR vanta una ricca diversità di flora e fauna. L'area centrale della riserva, che costituisce il "Nameri National Park", è delimitata dal fiume Jia-Bhoreli a ovest e dal fiume Bor-Dikorai a est. A nord di Nameri si trova la Pakke Tiger Reserve dell'Arunachal Pradesh.

![](../images/india_assam1.png)

In questo paesaggio, le principali specie di importanza per la conservazione sono la tigre reale del Bengala, l'elefante asiatico, i bisonti indiani, il leopardo comune, il leopardo nebuloso, il cane selvatico, il cervo Sambar, cervi, caprioli, cinghiali e numerose altre specie. La diversità degli uccelli di NTR è anche abbastanza impressionante e sono state identificate più di 370 specie di uccelli finora. La riserva è gestita dal Dipartimento forestale Assam, governo di Assam.
## L'applicazione di QGIS per la progettazione delle trappole fotografiche 
Dall'anno 2011, la Tiger Conservation Authority nazionale (NTCA) dell'India ha reso obbligatorio per le tutte le riserve tigre del paese il monitoraggio delle tigri utilizzando trappole fotografiche. Nell'ambito di questo nuovo protocollo, 25 coppie di telecamere verranno installate per 100 kmq di riserva tigre e il periodo di campionamento è di 40-60 giorni. Questo nuovo protocollo di monitoraggio della tigre si basa molto sul GIS.

<figure>
<img src="../images/india_assam2.png" class="align-right" alt="india_assam2.png" />
<figcaption>Foto di una tigre maschio ripresa da una delle fototrappole</figcaption>
</figure>

Durante il 2012-13, abbiamo implementato il nuovo protocollo di monitoraggio tigre in NTR utilizzando QGIS. Per iniziare, abbiamo digitalizzato il confine NTR in QGIS e salvato come poligono. Questo poligono di confine è stato esportato in GPS per scopi di navigazione durante le indagini sul campo. Abbiamo condotto una vasta indagine nel NTR per ottenere testimonianze di presenza delle tigri come impronte, graffi e escrementi. Sono state registrate le coordinate GPS dei segni delle tigri così come i luoghi adatti per mettere le trappole fotografiche. Al termine del sondaggio, i dati sono stati trasferiti su QGIS usando strumenti GPS per l'ulteriore elaborazione e l'allocazione della località per le trappole fotografiche. È stato preparato un shapefile che contiene i segni tigre e le probabili destinazioni per le trappole fotografiche.

<figure>
<img src="../images/india_assam3.png" alt="india_assam3.png" />
<figcaption>Distribuzione per blocchi delle posizioni delle fototrappole e assegnazione delle fototrappole ai diversi campi forestali usando i poligoni di Voronoi &amp; distanza dall'hub.</figcaption>
</figure>

Successivamente abbiamo preparato un layer con un reticolo di 4 km quadrati usando il plugin mmqgis. Lo shapefile con i risultati del rilievo dei segni di presenza è stato sovrapposto al reticolo di 4 km quadrati per visualizzare la distribuzione delle fototrappole nella NTR. L'opzione Matrice di distanze, negli strumenti di analisi vettoriale, è stata molto utile per determinare la distanza tra le fototrappole. Le posizioni con una distanza reciproca inferiore a 1,8 km sono state rimosse per rispettare il protocollo di monitoraggio. Non avendo abbastanza fototrappole per monitorare l'intera area della riserva in una sola volta, abbiamo deciso di dividere l'area della riserva in 2 blocchi di 100 km quadrati ciascuno. I confini di questi blocchi sono stati digitalizzati e salvati come shapefile separati per entrambi i blocchi. Con il plugin RGB composition è stata creata una composizione in falsi colori della riserva, a cui è stato sovrapposto lo shapefile del rilievo dei segni di presenza, per valutare i tipi di habitat usati dalla tigre. Durante il periodo di studio, le fototrappole devono essere monitorate intensivamente dal personale sul campo. Per garantire il buon funzionamento del processo di monitoraggio, abbiamo usato la funzione poligoni di Voronoi degli strumenti di geometria e la distanza dall'hub del plugin mmqgis per pianificare le esigenze logistiche. Le coordinate geografiche delle fototrappole sono richieste per stimare la densità delle tigri e per modellare l'occupazione di altre specie. Queste coordinate sono state generate facilmente dagli shapefile delle fototrappole usando la funzione "Export/ add geometry columns" degli strumenti di geometria vettoriale.

<figure>
<img src="../images/india_assam4.png" class="align-right" alt="india_assam4.png" />
<figcaption>Reticoli di rilievo con presenza di tigri</figcaption>
</figure>

## Conclusione
Per la prima volta nella storia di questa piccola riserva delle tigri dell'India nordorientale è stato possibile monitorare le tigri con le fototrappole, soprattutto grazie a QGIS. I risultati di questo monitoraggio indicano la presenza di 8-15 tigri in questo paesaggio. Oltre alle tigri, sono state documentate fotograficamente anche diverse specie elusive. Oltre che per il monitoraggio delle tigri, usiamo QGIS anche per attività come pianificare i lavori di gestione dell'habitat, rivedere i programmi di pattugliamento e progettare mappe per i visitatori. L'interfaccia facile da usare, le ricche funzionalità, la documentazione approfondita, il supporto online e la filosofia libera/open source sono alcune delle qualità di QGIS che ce lo hanno fatto scegliere rispetto ad altri software proprietari. Crediamo che QGIS abbia un grande potenziale per dare più capacità alle persone e alle istituzioni impegnate nella conservazione della fauna selvatica a rischio nei paesi in via di sviluppo, offrendo la tecnologia GIS a costo minimo o nullo.
## Autore
<figure>
<img src="../images/india_assamaut.png" class="align-left" height="200" alt="india_assamaut.png" />
<figcaption>Rajendra Garawad</figcaption>
</figure>

Questo articolo è stato scritto da Rajendra G. Garawad nel mese di marzo del 2013. Egli è il direttore del campo di Nameri Tiger Reserve, Assam, India. Ha conseguito un Master in Scienze Forestali e conservazione e gestione del territorio.

{{<content-end >}}
