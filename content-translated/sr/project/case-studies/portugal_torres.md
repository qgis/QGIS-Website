---
HasBanner: false
archived: true
date: 2010-11-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/portugal_torres1.jpg
title: Primena QGIS-a i GRASS-a u paleontološkim istraživanjima zapadnog Portugala
type: case-study

---
{{<content-start >}}
# Primena QGIS-a i GRASS-a u paleontološkim istraživanjima zapadnog Portugala
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. novembar 2010.</span>
</p>

Associação Leonel Trindade -- Sociedade de História Natural (ALT-SHN) je neprofitna ustanova sa sedištem u mestu Torres Vedras u Portugalu, specijalizovana za paleontologiju. Ustanova upravlja velikom zbirkom fosila, uglavnom iz gornje jure. Jedno od ključnih pitanja upravljanja paleontološkim nasleđem je procena prostornog konteksta nalazišta sa kojih fosili potiču — stotine nalazišta sa hiljadama različitih primeraka.
## Projekat
![](../images/portugal_torres1.jpg)

Još 2008. došli smo na ideju da istražimo GIS tehnologije radi podrške istraživanju i sticanja celovitijeg uvida u nasleđe kojim se bavimo. Ta ideja pokrenula je projekat SIGAP (GIS primenjen u paleontologiji) \[2\]. Projekat, koji su podržale javne i privatne organizacije — prvenstveno opština, Digiterra.hu i Vojnogeografski institut (IGeoE) — imao je tri cilja:
- Terensko snimanje diferencijalnim GPS-om radi prikupljanja koordinata nalazišta;
- Izrada modela rizika za prepoznavanje opasnosti po paleontološko nasleđe i njihovo sprečavanje redovnim terenskim obilascima;
- Izrada geografske baze podataka za upravljanje svim informacijama i početak popisa zbirke.

## Softver koji smo koristili
QGIS je bio osnova celog projekta. Podaci su direktno unošeni u QGIS, a zatim uređivani i obrađivani radi dobijanja željenih rezultata. GRASS interfejs u QGIS-u omogućio nam je složene prostorne analize rastera kako bismo dobili model rizika potreban za planiranje terenskog rada i budućih istraživanja. Takođe nam je omogućio uvoz PostGIS slojeva i njihov prikaz u QGIS-u.

<figure>
<img src="../images/portugal_torres2.jpg" class="align-right" alt="portugal_torres2.jpg" />
<figcaption>Uređivanje i prikaz vektorskih tačkastih podataka</figcaption>
</figure>

Izbor QGIS-a podstakla je i podrška za više platformi. Ustanova ima tri odvojena objekta, a u svakom se koriste različiti sistemi — imamo Mac računare, računare sa Windows-om i računare sa Linux-om. Zato je izuzetno važno da imamo slobodu instaliranja softvera na bilo koji računar, kako ne bismo bili vezani za određeni uređaj.

<figure>
<img src="../images/portugal_torres3.jpg" class="align-right" alt="portugal_torres3.jpg" />
<figcaption>Karta rizika po paleontološko nasleđe</figcaption>
</figure>

## Zaključak
Ukupno iskustvo sa QGIS-om možemo oceniti samo kao veoma dobro i vredno preporuke. Po našem mišljenju, glavna prednost QGIS-a je to što nije samo GIS softver, već skup alatki za produktivan rad sa prostornim podacima. Omogućio nam je korišćenje drugih moćnih alatki u jedinstvenom radnom okruženju. Iz QGIS-a možete raditi sa GRASS-om, PostGIS-om, GPS podacima, veb servisima i desetinama korisnih dodataka koje su razvili korisnici širom sveta. Pristupačan interfejs takođe je velika prednost, naročito ako, kao mi, obučavate početnike. Jednostavnost interfejsa učinila je izradu karata svakodnevnim zadatkom i približila ljudima prostorni pristup \[3\].
## Референце
- \[1\] www.alt-shn.org (samo na portugalskom)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autor
<figure>
<img src="../images/portugal_torresaut.png" class="align-left" height="200" alt="portugal_torresaut.png" />
<figcaption>André Mano</figcaption>
</figure>

Ovaj članak je u novembru 2010. priložio André Mano. On rukovodi Geografskim odeljenjem ustanove Associação Leonel Trindade -- Sociedade de História Natural. Njegovo interesovanje usmereno je na primenu geotehnologija u paleontologiji, arheologiji i kulturnom nasleđu.

{{<content-end >}}
