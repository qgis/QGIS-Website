---
draft: 'true'

---
# QGIS e GRASS per la paleontologia nel Portogallo occidentale
L'Associação Leonel Trindade -- Sociedade de História Natural (ALT-SHN) è un'istituzione senza scopo di lucro con sede a Torres Vedras, in Portogallo, specializzata in paleontologia. L'istituzione gestisce una grande collezione di fossili, soprattutto del Giurassico superiore. Uno degli aspetti chiave della gestione paleontologica è valutare il contesto spaziale dei siti da cui provengono i fossili: centinaia di siti che rappresentano migliaia di esemplari diversi.
## Il Progetto
![](./images/portugal_torres1.jpg){.align-right}

Nel 2008 ci è venuta l'idea di esplorare le tecnologie GIS per sostenere la ricerca e avere una visione più completa del patrimonio di cui ci occupavamo. Da questa idea è nato il progetto SIGAP (GIS applicato alla paleontologia) \[2\]. Il progetto, sostenuto da enti pubblici e privati, soprattutto il Comune, Digiterra.hu e l'Istituto Geografico dell'Esercito (IGeoE), aveva tre obiettivi:
- Ricerca sul campo con GPS per raccogliere le coordinate dei siti;
- Costruzione di un modello di rischio per identificare i rischi verso il patrimonio paleontologico e come evitarli attraverso regolari indagini sul campo;
- Costruire una banca dati geografica per gestire tutte le informazioni e fare l'inventario di raccolta.

## Software utilizzato
QGIS è il software principale di tutto il progetto. I dati sono stati scaricati direttamente da QGIS, e poi modificati al fine di ottenere i risultati desiderati. L'interfaccia GRASS fornita da QGIS ci ha permesso di condurre analisi spaziali complesse su raster al fine di ottenere il modello di rischio di cui avevamo bisogno per pianificare il nostro lavoro sul campo. Inoltre, ci ha permesso di importare layer PostGIS e per visualizzarli su QGIS.

![Vector point data editing and visualization](./images/portugal_torres2.jpg){.align-right}

The choice for QGIS was also encouraged by the multi platform support. The institution has three distinct facilities, and each of those facilities has different systems \---- we have Mac, Windows PC and Linux PC, therefore it\'s of extreme importance that we have the freedom to install the software on any machine we want so we don\'t get stuck to a particular computer.

![Paleontological Risk Map](./images/portugal_torres3.jpg){.align-right}
## Conclusione
The overall experience with QGIS can only be rated has being very good and recommendable. From our point of view, the main advantage of QGIS is that it\'s not just a GIS software --\-- it\'s a productivity suite for spatial data. It allowed us to take advantage of other powerful tools within a single work environment. From QGIS you can work with GRASS, with PostGIS, with GPS data, with webservices and with tens of useful plug-ins developed by users worldwide. The user friendly interface is also a big advantage, especially if you have to train first time users has we\'ve done. The easyness of the interface makes production of maps an everyday task and brought people closer to spatial approaches \[3\].
## Riferimenti
- \[1\] www.alt-shn.org (solo in portoghese)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autore
![André Mano](./images/portugal_torresaut.png){.align-left height="200px"}

Questo articolo è stato fornito nel novembre 2010 da André Mano. È responsabile del dipartimento geografico dell'Associação Leonel Trindade -- Sociedade de História Natural. I suoi interessi riguardano le applicazioni della geotecnologia nei campi della paleontologia, dell'archeologia e del patrimonio culturale.
