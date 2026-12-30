---
HasBanner: false
archived: true
date: 2014-07-01
draft: false
featured: false
section: progetto
sidebar: true
thumbnail: images/portugal_coimbra1.png
title: L'uso di strumenti open source per la caratterizzazione di un paesaggio. Il
  plugin LecosS
type: case-study

---
{{<content-start >}}
# L'uso di strumenti open source per la caratterizzazione di un paesaggio. Il plugin LecosS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 luglio 2014</span>
</p>

Questo caso di studio nasce dal lavoro finale del corso di specializzazione in Sistemi Informativi Geografici tenuto da GeoPoint. Abbiamo proposto di studiare un paesaggio con il plugin Landscape Ecology (LecoS) in QGIS 2.01 Dufour. Lo studio è stato condotto in una regione del Portogallo centrale, il comune di Coimbra, che ha una superficie totale di 31940 ha e coordinate geografiche 40°12\'11.84\" Nord, 8°24\'37.15\" Ovest. In seguito alla nuova riorganizzazione amministrativa, il comune è diviso in 18 parrocchie civili (freguesias), in gran parte aree urbane (Figura 1).

<figure>
<img src="../images/portugal_coimbra1.png" class="align-left" alt="portugal_coimbra1.png" />
<figcaption>Posizione geografica del comune di Coimbra.</figcaption>
</figure>

La caratterizzazione del paesaggio è condotto utilizzando gli indici quantitativi di metrica del paesaggio. Tali indici sono quindi utilizzati per descrivere le caratteristiche strutturali del paesaggio, per documentare il cambiamento e la loro relazione con l'insorgenza di diverse specie o gruppo di specie (Turner et al, 2001 ;.  Olsen et al, 2007 ;.  Fidalgo et al. , 2009).  Il numero di parametri è estremamente ampia e può essere calcolato a livello del paesaggio, classe e macchia (Turner et al, 2001 ;.  Fidalgo et al, 2009. ).  Le metriche possono essere calcolate dal Corine Land Cover, uso del suolo (COS 90 e COS2006) o mappe di copertura del suolo prodotta da noi. Secondo Martin Jung (2012), Landscape Ecology Stistics (Lecos) è un modulo di Qgis utilizzato per calcolare le metriche del paesaggio nei livelli raster. Il risultato può essere disponibile in formato CSV.
## Metodi
Le metriche del paesaggio sono state calcolate con il Corine Land Cover (CLC) degli anni 1990 e 2006. A questo scopo è stato necessario trasformare le coperture in formato raster, con celle di 50x50 metri. Abbiamo usato lo strumento r.to.raster del modulo GRASS GIS, presente negli Strumenti di Processing, e il primo livello di classificazione del CLC. Dopo aver trasformato le coperture, abbiamo calcolato le metriche con il plugin Landscape Ecology (LecoS) usando il modellatore grafico (Figura 2).

<figure>
<img src="../images/portugal_coimbra3.png" class="align-left" alt="portugal_coimbra3.png" />
<figcaption>Metriche del paesaggio calcolate per anni diversi (1990 e 2006).</figcaption>
</figure>

Si calcola l'area di copertura del suolo, proporzione del paesaggio, densità, numero di macchie, quella più grande, quella più piccola, distanza e la dimensione effettiva delle macchie (Tabella 1).  Le misure di diversità del paesaggio sono state calcolate con lo Shannon index, l'uniformità e lo Simpson index.
## Risultati
Dall'analisi delle metriche del paesaggio calcolate è emerso un aumento del grado di disturbo antropico e quindi una maggiore frammentazione degli usi tra il 1990 e il 2006. Il numero di patch di "Territori boscati e ambienti semi-naturali" e di "Superfici agricole" è diminuito tra il 1990 e il 2006 (Tabella 1). Questa metrica può darci qualche indicazione sui processi ecologici che rafforzano o indeboliscono le relazioni tra popolazioni e habitat (Viana e Aranha, 2008). È interessante anche la distanza media tra le patch, una misura che permette di capire il grado di frammentazione del paesaggio e il calo dei "Territori boscati e ambienti semi-naturali" dal 1990 al 2006 a favore delle "Superfici artificiali" (Tabella 1).

<figure>
<img src="../images/portugal_coimbra2.png" class="align-left" alt="portugal_coimbra2.png" />
<figcaption>Modello per calcolare le metriche del paesaggio nel 1990.</figcaption>
</figure>

Dal 1990 al 2006 la diversità è aumentata, ma si sa che questo risultato è legato direttamente ai passaggi tra classi di copertura del suolo, in particolare alla perdita di "Superfici agricole" e di "Territori boscati e ambienti semi-naturali". Lo stesso è successo con l'uniformità.
## Conclusione
E 'stato possibile determinare le metriche di paesaggio utilizzando il plugin LecoS, notando che l'area di studio presenta problemi di frammentazione a causa l'elevato grado di disturbo antropico. Qgis ha dimostrato di essere molto intuitivo e molto pratico nel calcolo delle metriche di paesaggio in assenza di alcun vincolo. È davvero robusto e semplice rispetto alla soluzione software proprietario. In futuro abbiamo intenzione di applicare questo metodo alle aree che hanno problemi con le specie invasive per studiare il loro comportamento nel paesaggio.
## Riferimenti
- Fidalgo, B., R. Salas, et al. (2009). \"Estimation of plant diversity in a forested mosaic landscape: the role of landscape, habitat and patch features.\" Revista Latinoamericana de Recursos Naturales 5 (2): 65-73.
- Viana, Hélder; Aranha, José (2008) - Estudo da alteração da cobertura do solo no Parque Nacional da Peneda Gerês (1995 e 2007). Análise temporal dos padrões espaciais e avaliação quantitativa da estrutura da paisagem. X Encontro de Utilizadores de Sistemas de Informação Geográfica, 14 a 16 de Maio de 2008 -- Oeiras.
- Martin Jung (2012) LecoS - A QGIS plugin to conduct landscape ecology statistics, <http://plugins.qgis.org/plugins/LecoS>.
- Olsen, L., V. Dale, et al. (2007). \"Landscape patterns as indicators of ecological change at Fort Benning, Georgia, USA.\" Landscape and urban planning 79: 137-149.
- Turner, M. G., R. Gardner, et al. (2001). Landscape ecology in theory and practice: pattern and process. New York.

## Autori
<figure>
<img src="../images/portugal_coimbra4.png" class="align-left" alt="portugal_coimbra4.png" />
<figcaption>André Duarte</figcaption>
</figure>

Questo articolo è stato scritto nel luglio 2014 da André Duarte. Ha una laurea in ingegneria in risorse forestali e Maestro delle Risorse Forestali della Escola Superior Agraria de Coimbra. Laurea in Sistemi Informativi Territoriali da GeoPoint. Attualmente collabora con il Grupo Portucel Soporcel.

{{<content-end >}}
