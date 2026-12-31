---
HasBanner: false
archived: false
date: '2025-06-08'
draft: false
featured: true
section: progetto
sidebar: true
thumbnail: images/portugal_trees_inventory3.webp
title: Usare QGIS e Mergin Maps per creare inventari degli alberi urbani in Portogallo
type: case-study

---
{{<content-start >}}
# Usare QGIS e Mergin Maps per creare inventari degli alberi urbani in Portogallo
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>8 giugno 2025</span>
</p>

NaturalGIS \[<https://www.naturalgis.pt>\] è un'azienda portoghese specializzata in Sistemi Informativi Geografici (GIS), con particolare attenzione alle tecnologie QGIS e PostGIS. La sua attività principale comprende il supporto tecnico, la formazione e lo sviluppo di soluzioni GIS personalizzate, tra cui piattaforme WebGIS e plugin di QGIS.

Mergin Maps \[<https://merginmaps.com>\] è una piattaforma di dati geospaziali che permette la raccolta e la sincronizzazione dei dati sul campo con QGIS. La sua attività principale è fornire strumenti per la cartografia mobile offline e per flussi di lavoro GIS collaborativi. Il servizio è molto usato nel monitoraggio ambientale, nelle telecomunicazioni, in agricoltura e nella gestione delle infrastrutture.

Nel 2021 il governo portoghese ha approvato una legge sulla gestione degli alberi nelle aree urbane, che richiede ai comuni di pubblicare un inventario di tutti gli alberi presenti sul suolo pubblico urbano. NaturalGIS usa QGIS e Mergin Maps per svolgere i rilievi e creare gli inventari degli alberi urbani in diversi comuni portoghesi (Mação, Palmela, Lourinhã e Soure). La combinazione di QGIS e Mergin Maps permette di creare una struttura dati personalizzata, conforme ai requisiti della normativa, e offre un'interfaccia mobile semplificata con cui anche gli utenti non tecnici possono raccogliere dati di rilievo accurati.

<figure>
  <img src="../images/portugal_trees_inventory1.webp" class="align-right" alt="Simple user interface makes Mergin Maps easy to use for non-technical users" />
  <figcaption>L'interfaccia utente semplice rende Mergin Maps facile da usare per gli utenti non tecnici</figcaption>
</figure>

## Progettare con QGIS un rilievo degli alberi conforme alla normativa
La normativa stabilisce che per ogni albero che si trova su un terreno di proprietà comunale devono essere raccolte le seguenti informazioni:
- Specie o altra classe speciale
- Dimensioni (altezza totale, diametro, ecc.)
- Età approssimativa
- Stato di salute
- Geolocalizzazione
- Motivi dello stato di protezione (se presente)

Per confermare la corretta identificazione degli alberi, si scattano anche fotografie del tronco, dei rami, delle foglie e di eventuali frutti o pigne. Si raccolgono inoltre altri dettagli, come il tipo di suolo in cui l'albero è piantato, il sistema di irrigazione, le dimensioni della chioma, eventuali segni di malattia o sofferenza, difetti e altre informazioni.

Il progetto è stato creato con QGIS e i dati sono stati ospitati sul server dell'azienda, con un'installazione di Mergin Maps Community Edition (CE), una versione di Mergin Maps pubblicata con la licenza GNU AGPL-3.

Nella configurazione del progetto sono stati usati la visibilità condizionale e i widget per gli allegati fotografici. Dato il gran numero di foto da raccogliere, è stata usata una funzionalità di Mergin Maps che limita lo scaricamento delle foto su ogni dispositivo. Per risparmiare altro spazio sui dispositivi, ogni giorno veniva eseguito uno script con gli strumenti CLI (interfaccia a linea di comando) di Mergin Maps, per rimuovere le foto dal progetto e memorizzarle su un server web. Un collegamento alla foto veniva poi memorizzato in un campo dedicato del layer del rilievo, così da poter vedere l'anteprima della foto nell'app.

<figure>
  <img src="../images/portugal_trees_inventory2.webp" class="align-right" alt="Mobile forms were set up in QGIS project and transferred to Mergin Maps" />
  <figcaption>I moduli per dispositivi mobili sono stati configurati nel progetto QGIS e trasferiti in Mergin Maps</figcaption>
</figure>

## Raccolta dati ottimizzata per l'uso su dispositivi mobili
I dati sono stati raccolti in ogni comune da squadre di 2-4 rilevatori. In genere riuscivano a raccogliere i dati di circa 150 alberi al giorno, in media. L'interfaccia di Mergin Maps, ottimizzata per i dispositivi mobili, ha permesso agli utenti non tecnici di imparare rapidamente i metodi di raccolta dei dati.

Una volta raccolto l'inventario iniziale, la squadra svolgeva un passaggio di consegne per insegnare al personale del comune a gestire il progetto in QGIS e ad aggiornare i dati nell'app quando necessario. L'uso di QGIS e Mergin Maps in questo progetto ha garantito una raccolta dell'inventario degli alberi accurata e nei tempi previsti.

<figure>
  <img src="../images/portugal_trees_inventory3.webp" class="align-right" alt="The QGIS project used for the inventory" />
  <figcaption>Il progetto QGIS usato per l'inventario</figcaption>
</figure>

## Autore
Giovanni Manghi, laureato in Biologia, è comproprietario e CTO di NaturalGIS, con sede a Évora, in Portogallo.

{{<content-end >}}
