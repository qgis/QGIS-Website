---
HasBanner: false
archived: true
date: 2010-07-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/mexico_jalisco1.jpg
title: Arbeta med QGIS i Jalis­cos geografiska datainfrastruktur i Mexiko
type: case-study

---
{{<content-start >}}
# Arbeta med QGIS i Jalis­cos geografiska datainfrastruktur i Mexiko
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 juli 2010</span>
</p>

Instituto de Información Territorial del Estado de Jalisco är en myndighet som grundades 1998 för att dela geografisk information mellan myndigheterna i Jalisco i Mexiko.

<figure> <img src="../images/mexico_jalisco1.jpg" class="align-right" alt="mexico_jalisco1.jpg" /> <figcaption>Utforskning av data i kartvisaren på nätet</figcaption> </figure> 
Under årens lopp har institutet samlat stora mängder information i bland annat SHP-, DWG-, DXF-, GeoTIFF- och ECW-format. Vi ville göra all information tillgänglig och organiserad i ett gemensamt format för att kunna tillhandahålla och visa den via internet.

<figure> <img src="../images/mexico_jalisco2.jpg" class="align-right" alt="mexico_jalisco2.jpg" /> <figcaption>Anslutning till infrastrukturen för geodata via WMS</figcaption> </figure> 
Så utvecklades Sistema de Información Territorial Estatal en Línea med huvudmålet att bygga en infrastruktur för geodata som låter myndigheterna dela denna information och använda den i egna projekt, exempelvis om hälsa, säkerhet och rörlighet.
## Valet av QGIS
Jag valde MapServer och PostgreSQL med tillägget PostGIS för att kunna tillhandahålla satellitbilder, ortofoton, digitala höjdmodeller och vektordata via webbkarttjänster. Jag trodde att alla program skulle kunna använda tjänsterna, men många kommersiella och fria program följer inte OGC-standarderna, särskilt inte WFS. Efter att ha undersökt många geografiska informationssystem konstaterade jag att bara QGIS kunde ansluta till WMS, WCS och WFS utan problem.
## Vad vi använder QGIS till
Internt använder vi QGIS för att kontrollera myndigheternas raster- och vektordata före publicering och sedan för att testa de webbtjänster vi skapat. Vi har också gjort många rumsliga analyser i QGIS med data direkt från vår geografiska PostgreSQL-databas och exporterat resultaten som shape-filer.

<figure>
<img src="../images/mexico_jalisco3.jpg" class="align-right" alt="mexico_jalisco3.jpg" />
<figcaption>Anslutning till infrastrukturen för geodata via WFS</figcaption>
</figure>


Vi uppmuntrar användarna att hämta QGIS och ansluta direkt till vårt Sistema de Información Territorial Estatal en Línea. QGIS har fullt stöd för OGC-standarderna och många intressanta funktioner, till exempel geobearbetningsverktyg som låter användarna göra de analyser de behöver, helt kostnadsfritt.
## Slutsats
Projektet, som utgör den tekniska delen av en infrastruktur för geodata, har betraktats som en fallstudie för PostGIS. Arbetet med öppen källkod i alla delar av systemet har fungerat tillfredsställande och tillförlitligt. Det är den bästa lösning vi har hittat för att dela vår geografiska information.
## Författare
<figure>
<img src="../images/mexico_jaliscoaut.jpg" class="align-left" height="200" alt="mexico_jaliscoaut.jpg" />
<figcaption>Carlos Ruiz</figcaption>
</figure>

Artikeln skrevs i juli 2010 av IC Carlos Ruiz. Han arbetar som projektsamordnare vid Instituto de Información Territorial del Estado de Jalisco i Mexiko.

{{<content-end >}}
