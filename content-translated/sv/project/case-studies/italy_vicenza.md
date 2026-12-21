---
HasBanner: false
archived: true
date: 2012-05-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/italy_vicenza1.png
title: Användning av QGIS för stadsplanering i kommunen Montecchio Maggiore, Vicenza,
  Italien
type: case-study

---
{{<content-start >}}
# Användning av QGIS för stadsplanering i kommunen Montecchio Maggiore, Vicenza, Italien
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 maj 2012</span>
</p>

Montecchio Maggiore är en mindre stad väster om Vicenza med omkring 24 000 invånare. Liksom många andra italienska kommuner ansvarar den för stadsplaneringen, däribland de så kallade återhämtningsplanerna (Piani di Recupero, PDR). Detta planeringsverktyg gäller stadens historiska centrum och kräver en särskild undersökning av byggnadernas skick, avsedda användning och historiska särdrag genom inventering och dokumentation som underlag för plan- och fasadritningar. För detta användes QGIS tillsammans med databasen PostgreSQL/PostGIS, PHP-kod, LibreOffice och QCAD (LibreCAD).
## Uppgiften
<figure>
<img src="../images/italy_vicenza1.png" class="align-right" alt="italy_vicenza1.png" />
<figcaption>Schema över arbetsflödet</figcaption>
</figure>


Ett schema förtydligar arbetsflödet:

Uppgifter om varje byggnad samlades in vid en inventering och skrevs in på pappersblanketter. På kontoret matades uppgifterna in i PostgreSQL/PostGIS via ett PHP-formulär i en vanlig webbläsare, Firefox eller Iceweasel. Därefter ritades varje byggnads form i QGIS och länkades till inventeringstabellen via ett id-nyckelfält (en PostgreSQL/PostGIS-vy).

Samtidigt ritades byggnadernas fasader i QCAD (LibreCAD).

PDR måste följa strikta regler som kräver särskilda ritningar:
- Nuvarande skick
- Planerat skick
- Nuvarande användning
- Planerad användning
- Typ av tillåten åtgärd

För varje ritning skapades temakartor med attribut och uppgifter från inventeringen för att visa nuvarande skick samt med uppgifter som ändrats under utredningen och projekteringen.

En bild länkades till varje byggnad med funktionen ”Åtgärder” för att underlätta utformning och analys i GIS-projektet. SQL-verktygen, till exempel pgquery, PostGIS Manager och DB Manager, gjorde det möjligt att göra avancerade frågor och genast visa resultaten i kartvyn. Bland annat kunde byggnadsvolymer beräknas efter avsedd användning och standardytor som andel av hela planområdet. Detta var värdefullt för planeringsarbetet och skulle vara svårt utan ett kraftfullt GIS som QGIS.

<figure>
<img src="../images/italy_vicenza2.png" class="align-right" alt="italy_vicenza2.png" />
<figcaption>QGIS-projekt med visning av byggnadsdata</figcaption>
</figure>


Till sist skapades en sammanfattande rapport för varje byggnad i LibreOffice. Rapporten innehåller en sammanfattning med foto, ett kartutsnitt som visar byggnadens läge i området och uppgifter om dess nuvarande skick.

<figure>
<img src="../images/italy_vicenza3.png" class="align-right" alt="italy_vicenza3.png" />
<figcaption>QGIS utskriftskompositör för den slutliga grafiska layouten</figcaption>
</figure>


## Slutsats
QGIS styrka är det mycket användarvänliga gränssnittet och de många verktygen. Stödet för olika dataformat, som shape-filer, SpatiaLite och PostgreSQL/PostGIS, underlättar och förbättrar interoperabiliteten mellan olika miljöer. Friheten med de fria programmen QGIS, PHP, LibreOffice och QCAD öppnar också nya möjligheter.

Vi arbetade på flera plattformar, Windows 7 med 64 bitar, Windows XP med 32 bitar, Debian-server och Debian-klient, utan att stöta på några oöverstigliga problem.
## Skapare
<figure>
<img src="../images/italy_vicenzaaut.png" class="align-left" height="200" alt="italy_vicenzaaut.png" />
<figcaption>Flavio Rigolon</figcaption>
</figure>

Artikeln skrevs i maj 2012 av Flavio Rigolon. Han bor i Vicenza och är chef för kommunens geografiska informationssystem i Montecchio Maggiore. Han har flyttat nästan alla GIS-data från proprietära till fria plattformar som QGIS, PostgreSQL/PostGIS och SpatiaLite. Han har varit medlem i GFOSS.it (Associazione Italiana per l’Informazione Geografica Libera) sedan 2007 och satt i dess styrelse 2010–2012.

{{<content-end >}}
