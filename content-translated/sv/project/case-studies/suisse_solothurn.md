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
  <span>01 maj 2009</span>
</p>

![](../images/suisse_solothurn1.png)

Kantonen Solothurn tillhandahåller tjänster och infrastruktur för 250 000 invånare. År 2001 beslutade kantonparlamentet att gå över från Windows till Linux. Målen var att bli oberoende av en enskild leverantör, främja fritt företagande och minska licenskostnaderna. Därför började kantonens SO!GIS-avdelning tillgodose GIS-behoven hos fler än 3 500 anställda med hjälp av en FOSSGIS-strategi.

Det första steget var att införa UMN MapServer och skapa en SO!MAP-klient som erbjuder alla 3 500 anställda en lättanvänd webb-GIS-klient. Det andra steget var att flytta alla geodata från shapefiler till databasmotorn PostGIS. Införandet gick mycket bra, men ett lättanvänt GIS för skrivbordet saknades.

Efter att ha utvärderat olika GIS-program för skrivbordet beslutade vi 2006 att använda QGIS tillsammans med GRASS och ersätta ESRI ArcInfo och ArcView3.

Beslutet grundades på följande:
- Eftersom vi använder GIS-program i en Linux-terminalservermiljö var Java inget alternativ.
- OSGeo:s projektorganisation
- Gränssnittet översatt till tyska
- Dokumentation på tyska
- En aktiv utvecklare (Marco Hugentobler) nära Solothurn i Schweiz.
- Vi kunde anlita Marco Hugentobler för att införa funktioner som saknades, till exempel digitalisering och kartlayout.
- Utveckling av program och insticksmoduler med Python
- En växande användargemenskap
- En mycket aktiv utvecklargemenskap
- Oberoende av ett enskilt operativsystem

## Var använder vi QGIS?
Till skillnad från de interaktiva kartor som UMN MapServer tillhandahåller måste GIS-programmet för skrivbordet erbjuda en flexibel vy över Solothurns geodata. QGIS används dagligen av fler än 50 användare. Många av dem är dock inte GIS-experter. De vill visualisera eller samla in geodata, eller båda delarna, med ett intuitivt gränssnitt.

En av de viktigaste frågorna för ett GIS på skrivbordet är ”Hur får jag den information jag behöver från geodatalagret i PostGIS?”. Eftersom slutanvändarna inte känner till datamodellerna och de underliggande strukturerna i vår rumsliga databas var det inget alternativ att ge dem direktåtkomst till PostGIS-databasen. Vi har en metadatabas med beskrivningar av alla produktionsdata, kallad ”SO!DATA”.

SO!DATA innehåller en lättläst förteckning över datamodellerna. Användare utan GIS-expertkunskaper kan använda databasen för att hitta den information de behöver.

<figure>
<img src="../images/suisse_solothurn2.png" class="align-right" alt="suisse_solothurn2.png" />
<figcaption>Insticksmodulen ”SO!GIS Layer”, utvecklad i kantonen Solothurn</figcaption>
</figure>

För att slutanvändarna inte ska behöva hantera PostGIS-anslutningar och dialogrutor för tabellval direkt har en insticksmodul utvecklats i Python. Det heter ”SO!GIS Layer” (se figur 1). Insticksmodulen ansluter till SO!GIS datalager i PostGIS, hämtar information om alla publicerade geodatalager från SO!DATA och erbjuder ett gränssnitt där användaren kan hitta de lager som behövs. Med denna infrastruktur kan användarna själva förbereda geobearbetning, redigering och kartlayout.

<figure>
<img src="../images/suisse_solothurn3.png" class="align-right" alt="suisse_solothurn3.png" />
<figcaption>Insticksmodulen ”SO!GIS Suche”, utvecklad i kantonen Solothurn</figcaption>
</figure>

Ett annat nödvändigt insticksmoduler för QGIS som vi skapade heter ”SO!GIS Suche”. Det gör det möjligt att söka efter exempelvis orter, adresser eller fastigheter (se figur 2). Därmed kan användaren mycket enkelt navigera till ett intressant område.

Just nu utvecklas många andra insticksmoduler. De ska stödja databearbetning, analys eller kartläggning i olika projekt. De insticksmoduler som utvecklas omfattar bland annat naturreservat, markskydd, kontroll av fastighetsdata, krishantering och övergivna platser.
## Slutsats
I dag kan vi säga att det var rätt beslut för oss att använda QGIS. QGIS erbjuder de flesta funktioner våra användare efterfrågar. Kantonen Solothurn anlitar kommersiella supportleverantörer för att utveckla funktioner som saknas i QGIS. Med PyQGIS och PyQt finns utmärkta möjligheter att enkelt utveckla egna program baserade på QGIS. En stor fördel är att antalet installationer är obegränsat. Alla som behöver QGIS kan använda det utan begränsningar. För att främja utvecklingen av QGIS har kantonen Solothurn investerat omkring 30 000 dollar per år i QGIS sedan 2007. Det är mycket effektivare och mer målinriktat än att betala vår tidigare programvaruleverantör för support utan insyn. Utöver att använda FOSSGIS tillhandahåller kantonen Solothurn också offentliga geodata kostnadsfritt via webbportalen SO!ONLINE.
## Skapare
<figure>
<img src="../images/suisse_solothurnaut.jpg" class="align-left" height="200" alt="suisse_solothurnaut.jpg" />
<figcaption>Horst Düster</figcaption>
</figure>


Artikeln skickades in i maj 2009 av dr Horst Düster. Han är GIS-samordnare vid geoinformationsavdelningen i kantonen Solothurn, Schweiz.

{{<content-end >}}
