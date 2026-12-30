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
- Approximate age
- Health status
- Geolocation
- Reasons for protective status (if any)

In order to confirm proper identification of the trees, photographs are also taken of the trunk, stems, leaves and any fruit/cones. Additional details such as the type of soil where the tree is planted, irrigation system, canopy size, signs of disease/distress or defects and other information are also collected.

The project was designed using QGIS and the data was hosted on their own server with a deployment of Mergin Maps Community Edition (CE), a version of Mergin Maps published under the GNU AGPL-3 license.

The project setup used some conditional visibility and photo attachment widgets. Due to the large number of photos needed to collect for the project, a feature in Mergin Maps that restricts photo downloads for each device was used. To further save device storage, each day a script was run using the Mergin Maps CLI (Command Line Interface) tools to remove the photos from the project and store them on a web server. Then a link to the photo was stored in a dedicated field in the survey layer which allowed the photo to be previewed in the app.

<figure>
  <img src="../images/portugal_trees_inventory2.webp" class="align-right" alt="Mobile forms were set up in QGIS project and transferred to Mergin Maps" />
  <figcaption>Mobile forms were set up in QGIS project and transferred to Mergin Maps</figcaption>
</figure>

## Data collection optimised for mobile use
The data was collected by teams of 2-4 surveyors in each municipality. Typically they could collect data at a pace of about 150 trees per day on average. The mobile-optimised interface for Mergin Maps made it easy for non-technical users to learn the data collection methods quickly.

Once the initial inventory was collected by the team, they would carry out a handover process to train the local municipality team on how to manage the project in QGIS and update the data in the app as needed. The use of QGIS and Mergin Maps for this project ensured that the tree inventory could be collected accurately and in a timely manner.

<figure>
  <img src="../images/portugal_trees_inventory3.webp" class="align-right" alt="The QGIS project used for the inventory" />
  <figcaption>The QGIS project used for the inventory</figcaption>
</figure>

## Autore
Giovanni Manghi B.Sc. in Biology, is co-owner and CTO at NaturalGIS located in Évora, Portugal.

{{<content-end >}}
