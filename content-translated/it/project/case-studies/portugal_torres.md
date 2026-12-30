---
HasBanner: false
archived: true
date: 2010-11-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/portugal_torres1.jpg
title: QGIS e GRASS per la paleontologia nel Portogallo occidentale
type: case-study

---
{{<content-start >}}
# QGIS e GRASS per la paleontologia nel Portogallo occidentale
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 novembre 2010</span>
</p>

L'Associação Leonel Trindade -- Sociedade de História Natural (ALT-SHN) è un'istituzione senza scopo di lucro con sede a Torres Vedras, in Portogallo, specializzata in paleontologia. L'istituzione gestisce una grande collezione di fossili, soprattutto del Giurassico superiore. Uno degli aspetti chiave della gestione paleontologica è valutare il contesto spaziale dei siti da cui provengono i fossili: centinaia di siti che rappresentano migliaia di esemplari diversi.
## Il Progetto
![](../images/portugal_torres1.jpg)

Nel 2008 ci è venuta l'idea di esplorare le tecnologie GIS per sostenere la ricerca e avere una visione più completa del patrimonio di cui ci occupavamo. Da questa idea è nato il progetto SIGAP (GIS applicato alla paleontologia) \[2\]. Il progetto, sostenuto da enti pubblici e privati, soprattutto il Comune, Digiterra.hu e l'Istituto Geografico dell'Esercito (IGeoE), aveva tre obiettivi:
- Ricerca sul campo con GPS per raccogliere le coordinate dei siti;
- Costruzione di un modello di rischio per identificare i rischi verso il patrimonio paleontologico e come evitarli attraverso regolari indagini sul campo;
- Costruire una banca dati geografica per gestire tutte le informazioni e fare l'inventario di raccolta.

## Software utilizzato
QGIS è il software principale di tutto il progetto. I dati sono stati scaricati direttamente da QGIS, e poi modificati al fine di ottenere i risultati desiderati. L'interfaccia GRASS fornita da QGIS ci ha permesso di condurre analisi spaziali complesse su raster al fine di ottenere il modello di rischio di cui avevamo bisogno per pianificare il nostro lavoro sul campo. Inoltre, ci ha permesso di importare layer PostGIS e per visualizzarli su QGIS.

<figure>
<img src="../images/portugal_torres2.jpg" class="align-right" alt="portugal_torres2.jpg" />
<figcaption>Modifica e visualizzazione di dati vettoriali puntuali</figcaption>
</figure>

La scelta di QGIS è stata incoraggiata anche dal supporto multipiattaforma. L'istituzione ha tre sedi distinte e ognuna ha sistemi diversi: abbiamo Mac, PC Windows e PC Linux. Per noi è quindi estremamente importante avere la libertà di installare il software su qualsiasi macchina, per non essere legati a un computer in particolare.

<figure>
<img src="../images/portugal_torres3.jpg" class="align-right" alt="portugal_torres3.jpg" />
<figcaption>Mappa del rischio paleontologico</figcaption>
</figure>

## Conclusione
L'esperienza complessiva con QGIS può essere valutata solo come molto buona e consigliabile. Dal nostro punto di vista, il vantaggio principale di QGIS è che non è solo un software GIS: è una suite di produttività per i dati spaziali. Ci ha permesso di sfruttare altri strumenti potenti in un unico ambiente di lavoro. Da QGIS si può lavorare con GRASS, con PostGIS, con dati GPS, con servizi web e con decine di plugin utili sviluppati da utenti di tutto il mondo. Anche l'interfaccia facile da usare è un grande vantaggio, soprattutto se si devono formare utenti alle prime armi, come abbiamo fatto noi. La semplicità dell'interfaccia rende la produzione di mappe un'attività quotidiana e ha avvicinato le persone agli approcci spaziali \[3\].
## Riferimenti
- \[1\] www.alt-shn.org (solo in portoghese)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autore
<figure>
<img src="../images/portugal_torresaut.png" class="align-left" height="200" alt="portugal_torresaut.png" />
<figcaption>André Mano</figcaption>
</figure>

Questo articolo è stato fornito nel novembre 2010 da André Mano. È responsabile del dipartimento geografico dell'Associação Leonel Trindade -- Sociedade de História Natural. I suoi interessi riguardano le applicazioni della geotecnologia nei campi della paleontologia, dell'archeologia e del patrimonio culturale.

{{<content-end >}}
