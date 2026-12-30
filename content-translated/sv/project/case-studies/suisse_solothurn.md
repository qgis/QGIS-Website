---
HasBanner: false
archived: true
date: 2009-05-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/suisse_solothurn1.png
title: QGIS i kantonen Solothurns offentliga FOSSGIS-miljö i Schweiz
type: case-study

---
{{<content-start >}}
# QGIS i kantonen Solothurns offentliga FOSSGIS-miljö i Schweiz
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 maj 2009</span>
</p>

![](../images/suisse_solothurn1.png)

Kantonen Solothurn tillhandahåller tjänster och infrastruktur för 250 000 invånare. År 2001 beslöt kantonsparlamentet att gå från Windows till Linux för att bli oberoende av en viss leverantör, främja fri företagsamhet och minska licenskostnaderna. Därför började SO!GIS-avdelningen i kantonen tillgodose GIS-behoven hos fler än 3 500 anställda med en strategi för fria GIS med öppen källkod.

Först införde vi UMN MapServer och skapade en SO!MAP-klient som ger alla 3 500 anställda en lättanvänd WebGIS-klient. Därefter migrerade vi alla geografiska data från shapefiler till den rumsliga databasmotorn PostGIS. Införandet lyckades väl, men ett lättanvänt GIS för skrivbordet saknades.

Efter att ha utvärderat olika GIS-program för skrivbordet beslutade vi 2006 att använda QGIS tillsammans med GRASS och ersätta Esri ArcInfo och ArcView3.

Följande aspekter avgjorde valet:
- Eftersom vi använder GIS-program i en Linux-terminalservermiljö var Java inget alternativ.
- OSGeo:s projektorganisation
- Grafiskt gränssnitt översatt till tyska
- Dokumentation på tyska
- En aktiv utvecklare (Marco Hugentobler) i närheten av Solothurn i Schweiz.
- Vi kunde anlita Marco Hugentobler för att införa funktioner som saknades, exempelvis digitalisering och kartkomposition.
- Utveckling av program och insticksmoduler med Python
- Växande användargemenskap
- Mycket aktiv utvecklargemenskap
- Oberoende av ett visst operativsystem

## Var använder vi QGIS?
Till skillnad från de interaktiva kartor som UMN MapServer tillhandahåller måste skrivbords-GIS ge en flexibel vy av Solothurns geografiska data. Fler än 50 användare arbetar dagligen i QGIS. Många är dock inga GIS-experter. De vill visualisera eller samla in geografiska data med ett intuitivt gränssnitt.

En av de viktigaste frågorna för ett GIS på skrivbordet är ”Hur får jag den information jag behöver från geodatalagret i PostGIS?”. Eftersom slutanvändarna inte känner till datamodellerna och de underliggande strukturerna i vår rumsliga databas var det inget alternativ att ge dem direktåtkomst till PostGIS-databasen. Vi har en metadatabas med beskrivningar av alla produktionsdata, kallad ”SO!DATA”.

SO!DATA innehåller en läsbar förteckning över datamodellerna där även användare utan GIS-expertkunskaper kan hitta den information de behöver.

<figure>
<img src="../images/suisse_solothurn2.png" class="align-right" alt="suisse_solothurn2.png" />
<figcaption>Insticksmodulen ”SO!GIS Layer”, utvecklad i kantonen Solothurn</figcaption>
</figure>

För att slutanvändarna inte ska behöva hantera PostGIS-anslutningar och dialogrutor för tabellval direkt har en insticksmodul utvecklats i Python. Det heter ”SO!GIS Layer” (se figur 1). Insticksmodulen ansluter till SO!GIS datalager i PostGIS, hämtar information om alla publicerade geodatalager från SO!DATA och erbjuder ett gränssnitt där användaren kan hitta de lager som behövs. Med denna infrastruktur kan användarna själva förbereda geobearbetning, redigering och kartlayout.

<figure>
<img src="../images/suisse_solothurn3.png" class="align-right" alt="suisse_solothurn3.png" />
<figcaption>Insticksmodulen ”SO!GIS Suche”, utvecklad i kantonen Solothurn</figcaption>
</figure>

En annan nödvändig insticksmodul för QGIS som vi skapade heter ”SO!GIS Suche”. Det gör det möjligt att söka efter exempelvis orter, adresser eller fastigheter (se figur 2). Därmed kan användaren mycket enkelt navigera till ett intressant område.

Just nu utvecklas många andra insticksmoduler. De ska stödja databearbetning, analys eller kartläggning i olika projekt. De insticksmoduler som utvecklas omfattar bland annat naturreservat, markskydd, kontroll av fastighetsdata, krishantering och övergivna platser.
## Slutsats
I dag kan vi säga att det var rätt beslut för oss att använda QGIS. QGIS erbjuder de flesta funktioner våra användare efterfrågar. Kantonen Solothurn anlitar kommersiella supportleverantörer för att utveckla funktioner som saknas i QGIS. Med PyQGIS och PyQt finns utmärkta möjligheter att enkelt utveckla egna program baserade på QGIS. En stor fördel är att antalet installationer är obegränsat. Alla som behöver QGIS kan använda det utan begränsningar. För att främja utvecklingen av QGIS har kantonen Solothurn investerat omkring 30 000 dollar per år i QGIS sedan 2007. Det är mycket effektivare och mer målinriktat än att betala vår tidigare programvaruleverantör för support utan insyn. Utöver att använda FOSSGIS tillhandahåller kantonen Solothurn också offentliga geodata kostnadsfritt via webbportalen SO!ONLINE.
## Författare
<figure>
<img src="../images/suisse_solothurnaut.jpg" class="align-left" height="200" alt="suisse_solothurnaut.jpg" />
<figcaption>Horst Düster</figcaption>
</figure>


Artikeln skrevs i maj 2009 av dr Horst Düster. Han är GIS-samordnare vid geoinformationsdepartementet i kantonen Solothurn i Schweiz.

{{<content-end >}}
