---
author: Edward Crowther
categories:
- Casi di Studio
date: '2015-04-01'
description: The Danish Demining Group (DDG), the specialised mine action unit of
  the Danish Refugee Council, has been working in Afghanistan since 1999, undertaking
  humanitarian mineclearance, unexploded ordnance (UXO) disposal and mine risk education.
draft: 'true'
heroImage: ''
tags:
- humanitarian
- afghanistan
- case-study
- showcase
thumbnail: afghanistan3.jpg
title: Il Danish Demining Group usa QGIS in Afghanistan
type: showcase/case-studies

---
{{<content-start classes="notification is-light" >}}

Il Danish Demining Group (DDG), l'unità specializzata in azioni contro le mine del Danish Refugee Council, lavora in Afghanistan dal 1999 e si occupa di sminamento umanitario, smaltimento di ordigni inesplosi (UXO) ed educazione al rischio delle mine. DDG Afghanistan svolge attività umanitarie contro le mine per salvare vite, rafforzare il senso di sicurezza attraverso l'educazione al rischio e contribuire a rimuovere gli ostacoli all'uso produttivo delle risorse, aiutando l'Afghanistan a realizzare il proprio potenziale di sviluppo. Dall'inizio delle operazioni in Afghanistan, il DDG ha rimosso oltre 24.000 mine e oltre 940.000 ordigni inesplosi. Attualmente il DDG lavora nelle province settentrionali di Balkh e Samangan e nelle province centrali di Kabul, Parwan e Panjshir.

In Afghanistan le attività di sminamento sono coordinate dal Mine Action Coordination Centre for Afghanistan (MACCA), che raccoglie e diffonde informazioni geospaziali sui pericoli noti (campi minati, campi di battaglia, interventi 'puntuali' su UXO) e le aggiorna man mano che la bonifica procede. Il MACCA pubblica regolarmente nuovi shapefile di questi 'poligoni di pericolo', che le organizzazioni di sminamento possono usare per valutare la situazione dello sminamento nelle proprie aree operative. Il DDG sta sperimentando l'uso di QGIS all'interno dell'organizzazione per sostituire i costosi software commerciali usati in passato.

![Digital elevation models allow DDG to get an idea of the location of a minefield](afghanistan1.png)

The use of geospatial data is most useful in the planning and survey phases. In Afghanistan, security problems and rugged terrain mean that physical re-survey of known sites is not always easy. Instead, the use of a mixture of data satellite or aerial photography underlays, digitized Soviet-era topographic maps, hazard shapefiles and digital elevation models allow DDG to get an idea of the location of a minefield in relation to the terrain and surrounding natural and physical features before sending in a survey team. QGIS plugins add useful capabilities, like the ability to visualise terrain in 3D. The attached screenshot above made using the plugin Qgis2threejs shows an area just south of the Darulaman Palace in Kabul, with active minefields (along the ridgelines on the left) shown in red over a Soviet topographic raster layer combined with SRTM data. Minefields already cleared show as light green.

![Active hazardous areas shown in red. Hazardous areas already cleared show as light green.](afghanistan2.jpg)

Kabul University's campus is still contaminated with suspected hazardous areas thought to comprise of air-dropped bombs or similar ordnance. While not posing any immediate threat to students or staff, these hazards will require eventual clearance to allow future construction within an educational institution vital to Afghanistan's future development. The hazards are also notable as among the last significant remaining hazardous areas in the Kabul metropolitan area. By using QGIS to combine the hazard polygons from earlier surveys with highly accurate aerial photography provided by the USGS, discrepancies can be noted e.g. where the polygons do not match the shape of the buildings, as evident in the northwest part of the campus which can direct survey teams to places to first conduct a more accurate re-survey.

QGIS si sincronizza bene anche con i dati raccolti da operazioni sul campo utilizzando un palmare GPS Garmin, permettendo così la realizzazione di mappe di bonifica con la posizione delle mine trovate e distrutte.

L'uso di QGIS, insieme a un rinnovato interesse per l'analisi dei dati, ha stimolato nuovi modi di esaminare i dati disponibili e di combinarli con altre sorgenti dati per indirizzare meglio le attività di sminamento. Sta anche migliorando le capacità cartografiche dell'organizzazione e la possibilità di comunicare ai donatori internazionali l'impatto del suo lavoro. In una parte del mondo in cui è difficile accedere a una formazione GIS 'formale', la natura collaborativa della comunità di utenti di QGIS è molto apprezzata, perché spesso i problemi tecnici si possono risolvere consultando i forum online. In breve, QGIS contribuisce all'impegno per liberare l'Afghanistan dalle mine e dagli ordigni inesplosi.
## Link
- Danish Demining Group <http://www.danishdemininggroup.dk/>

## Autore
![Edward Crowther](afghanistan3.jpg)

Edward Crowther è Deputy Country Director del Danish Demining Group Afghanistan. Prima di entrare nel DDG in Afghanistan, Edward ha lavorato con l'agenzia umanitaria di sminamento The HALO Trust in Angola e Sri Lanka. Ha conseguito un MSc in Development Studies presso la School of Oriental and African Studies dell'Università di Londra.

{{<content-end >}}
