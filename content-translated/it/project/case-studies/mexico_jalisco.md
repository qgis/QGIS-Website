---
HasBanner: false
archived: true
date: 2010-07-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/mexico_jalisco1.jpg
title: Lavorare con QGIS in un'infrastruttura di dati spaziali di Jalisco in Messico
type: case-study

---
{{<content-start >}}
# Lavorare con QGIS in un'infrastruttura di dati spaziali di Jalisco in Messico
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 luglio 2010</span>
</p>

L'Instituto de Información territoriale del Estado de Jalisco è un'organizzazione governativa  fondata nel 1998 per condividere informazioni geografiche tra le agenzie governative di Jalisco in Messico.

<figure>
<img src="../images/mexico_jalisco1.jpg" class="align-right" alt="mexico_jalisco1.jpg" />
<figcaption>Esplorare i dati con il visualizzatore online</figcaption>
</figure>

Negli anni, l'istituto ha raccolto un sacco di informazioni in diversi formati come SHP, DWG, DXF, GeoTIFF e ECW, tra gli altri. Quello che volevamo era di avere tutte queste informazioni disponibili, organizzate e in un formato comune con lo scopo di essere in grado di fornirli e visualizzarli su Internet.

<figure>
<img src="../images/mexico_jalisco2.jpg" class="align-right" alt="mexico_jalisco2.jpg" />
<figcaption>Connessione all'infrastruttura di dati spaziali con WMS</figcaption>
</figure>

Così è stato sviluppato il Sistema de Información Territorial Estatal en Línea, con l'obiettivo principale di costruire un'infrastruttura di dati spaziali che permetta ai nostri enti governativi di condividere questo tipo di informazioni, da includere nei propri progetti su temi come salute, sicurezza o mobilità.
## La scelta di QGIS
Ho deciso di usare Mapserver e PostgreSQL con l'estensione PostGIS per poter distribuire le nostre immagini satellitari, ortofoto, modelli digitali di elevazione e informazioni vettoriali con i Web Map Services, pensando che qualsiasi applicazione avrebbe usato i nostri servizi. Ma il problema era che molte delle applicazioni commerciali e gratuite non funzionano con gli standard OGC, soprattutto con WFS. Dopo aver esplorato molti sistemi informativi geografici, mi sono reso conto che QGIS era l'unico in grado di connettersi correttamente a WMS, WCS e WFS.
## Per cosa utilizziamo QGIS
Internamente usiamo QGIS per controllare i dati raster e vettoriali degli enti prima di pubblicarli e, dopo la loro integrazione, lo usiamo di nuovo per testare i servizi Web che abbiamo creato. Abbiamo anche svolto molte analisi spaziali con QGIS, prendendo i dati direttamente dal nostro database spaziale PostgreSQL ed esportando poi i risultati come shapefile.

<figure>
<img src="../images/mexico_jalisco3.jpg" class="align-right" alt="mexico_jalisco3.jpg" />
<figcaption>Connessione all'infrastruttura di dati spaziali con WFS</figcaption>
</figure>

Incoraggiamo i nostri utenti a scaricare QGIS e a collegarsi direttamente al nostro Sistema de Información Territorial Estatal en Línea, soprattutto perché supporta pienamente gli standard OGC e ha molte funzionalità interessanti, come gli strumenti di geoprocessing, che permettono loro di svolgere le analisi che li interessano, e tutto questo in modo completamente gratuito.
## Conclusione
Questo progetto, inteso come la componente tecnologica di un'infrastruttura di dati spaziali, è stato considerato un caso di studio di PostGIS, e devo dire che lavorare con l'open source in tutto il ciclo del nostro sistema è stato soddisfacente e affidabile, la scelta migliore che abbiamo trovato per condividere le nostre informazioni geografiche.
## Autore
<figure>
<img src="../images/mexico_jaliscoaut.jpg" class="align-left" height="200" alt="mexico_jaliscoaut.jpg" />
<figcaption>Carlos Ruiz</figcaption>
</figure>

Questo articolo è stato fornito nel luglio 2010 da IC Carlos Ruiz. Lavora come coordinatore di progetto presso l'Instituto de Información Territorial del Estado de Jalisco, in Messico.

{{<content-end >}}
