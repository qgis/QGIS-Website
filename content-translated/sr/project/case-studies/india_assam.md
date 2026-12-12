---
HasBanner: false
archived: true
date: 2013-03-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/india_assam1.png
title: QGIS za praćenje tigrova (fotoklopke u rezervatu tigrova Nameri, Asam, okrug
  Sonitpur, Indija)
type: case-study

---
{{<content-start >}}
# QGIS za praćenje tigrova (fotoklopke u rezervatu tigrova Nameri, Asam, okrug Sonitpur, Indija)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. mart 2013.</span>
</p>

Rezervat tigrova Nameri (NTR) jedan je od tri rezervata tigrova u Asamu i nalazi se na severu okruga Sonitpur, u podnožju istočnih Himalaja. Prostire se na 344 km² i odlikuje se bogatom raznovrsnošću biljaka i životinja. Središnji deo rezervata, Nacionalni park Nameri, omeđen je rekom Džija-Boreli na zapadu i Bor-Dikorai na istoku. Severno od Namerija nalazi se rezervat tigrova Pake u Arunačal Pradešu.

![](../images/india_assam1.png)

Glavne vrste važne za zaštitu u ovom pejzažu jesu bengalski tigar, azijski slon, gaur, leopard, oblačasti leopard, azijski divlji pas, sambar, muntjak, svinjski jelen, divlja svinja i brojne druge vrste. Raznovrsnost ptica takođe je impresivna: do sada je prepoznato više od 370 vrsta. Rezervatom upravlja Odeljenje za šume vlade Asama.
## Primena QGIS-a za planiranje istraživanja fotoklopkama
Od 2011. Nacionalna uprava Indije za zaštitu tigrova (NTCA) zahteva da svi rezervati u zemlji prate tigrove fotoklopkama. Prema novom protokolu, na 100 km² rezervata postavlja se 25 parova kamera, a period uzorkovanja traje 40–60 dana. Ovaj protokol u velikoj meri zavisi od GIS-a.

<figure>
<img src="../images/india_assam2.png" class="align-right" alt="india_assam2.png" />
<figcaption>Fotografija mužjaka tigra snimljena jednom od fotoklopki</figcaption>
</figure>

Tokom 2012–13. primenili smo novi protokol praćenja tigrova u NTR-u pomoću QGIS-a. Najpre smo digitalizovali granicu rezervata i sačuvali je kao poligon. Poligon je izvezen na GPS radi navigacije tokom terenskih istraživanja. Sproveli smo opsežno istraživanje tragova prisustva tigrova, poput otisaka šapa, ogrebotina i izmeta. Zabeležene su GPS koordinate tragova i pogodnih mesta za fotoklopke. Nakon istraživanja podaci su preneti u QGIS GPS alatima radi dalje obrade i konačnog određivanja mesta za kamere. Pripremljena je shapefile datoteka sa tragovima tigrova i mogućim lokacijama fotoklopki.

<figure>
<img src="../images/india_assam3.png" alt="india_assam3.png" />
<figcaption>Raspored lokacija fotoklopki po blokovima i njihovo dodeljivanje različitim šumskim kampovima pomoću Voronojevih poligona &amp; udaljenosti do središta.</figcaption>
</figure>

Zatim smo dodatkom mmqgis napravili mrežu ćelija površine 4 km². Preko nje smo postavili shapefile sa rezultatima istraživanja tragova radi prikaza rasporeda fotoklopki u NTR-u. Matrica udaljenosti u alatima za vektorsku analizu bila je veoma korisna za određivanje razmaka između kamera. Lokacije udaljene manje od 1,8 km jedna od druge uklonjene su radi poštovanja protokola. Pošto nije bilo dovoljno kamera za istovremeno praćenje celog rezervata, podelili smo ga u dva bloka od po 100 km². Njihove granice digitalizovane su i sačuvane kao zasebne shapefile datoteke. Dodatkom RGB composition napravili smo kompozit lažnih boja i preklopili ga rezultatima istraživanja tragova radi procene tipova staništa koje tigar koristi. Tokom istraživanja terensko osoblje mora intenzivno nadzirati fotoklopke. Za nesmetano praćenje koristili smo Voronojeve poligone iz geometrijskih alata i udaljenost do središta iz dodatka mmqgis radi planiranja logistike. Geografske koordinate fotoklopki potrebne su za procenu gustine tigrova i modeliranje zauzetosti staništa drugih vrsta. Lako smo ih dobili iz shapefile datoteka opcijom „Izvezi/dodaj kolone geometrije” u vektorskim geometrijskim alatima.

<figure>
<img src="../images/india_assam4.png" class="align-right" alt="india_assam4.png" />
<figcaption>Ćelije istraživačke mreže sa prisustvom tigrova</figcaption>
</figure>

## Zaključak
Prvi put u istoriji ovog malog rezervata na severoistoku Indije omogućeno je praćenje tigrova fotoklopkama, prvenstveno zahvaljujući QGIS-u. Rezultati ukazuju na prisustvo 8–15 tigrova u ovom području. Pored njih, fotografski je dokumentovano nekoliko teško uočljivih vrsta. QGIS koristimo i za planiranje upravljanja staništima, izmenu rasporeda patroliranja i izradu karata za posetioce. Pristupačan interfejs, brojne mogućnosti, detaljna dokumentacija, onlajn podrška i filozofija slobodnog i otvorenog koda neki su od razloga što smo ga izabrali umesto vlasničkog softvera. Verujemo da QGIS ima veliki potencijal za osnaživanje pojedinaca i ustanova koje štite ugrožene divlje životinje u zemljama u razvoju, nudeći GIS tehnologiju uz male ili nikakve troškove.
## Autor
<figure>
<img src="../images/india_assamaut.png" class="align-left" height="200" alt="india_assamaut.png" />
<figcaption>Rajendra Garawad</figcaption>
</figure>

Članak je u martu 2013. pripremio Rajendra G. Garawad, terenski direktor rezervata tigrova Nameri u Asamu, u Indiji. Ima magistarske diplome iz šumarskih nauka i zaštite i upravljanja zemljištem.

{{<content-end >}}
