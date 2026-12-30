---
HasBanner: false
archived: true
date: 2013-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/canada_brunswick1.jpg
title: Skapa kartan över Fundy Footpath med QGIS
type: case-study

---
{{<content-start >}}
# Skapa kartan över Fundy Footpath med QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 januari 2013</span>
</p>

![](../images/canada_brunswick1.jpg)

Fundy Footpath är en vandringsled i vildmarken längs Fundykusten i New Brunswick i Kanada. Den är en av de ursprungliga medlemmarna i [UNESCO:s biosfärområde Fundy](http://fundy-biosphere.ca/en/about-us/the-reserve) och är knuten till [NB Trails Council Inc.](http://www.sentiernbtrail.com/) och Trans Canada Trail. Leden går genom den akadiska kustskogen med världens högsta tidvatten, gammelskogar och flera sällsynta och unika växt- och djurarter.

Leden anlades, underhålls och främjas av en grupp volontärer i Fundy Hiking Trail Association Inc. (FHTA), som bildades 1975. Som ideell organisation samlar FHTA in pengar till verksamheten genom att sälja guideböcker med en ledkarta. År 2011 erbjöd jag mig att på frivillig basis uppdatera den officiella kartan. För en volontär som gjorde en karta åt en ideell organisation passade QGIS bra för både dataredigering och den slutliga kartlayouten. Tillsammans med medlemmar i FHTA skapade jag den nya officiella kartan över Fundy Footpath som medföljer guideboken, från början till slut i QGIS.

<figure> <img src="../images/canada_brunswick2.jpg" class="align-right" alt="canada_brunswick2.jpg" /> <figcaption>QGIS-insticksmodul för GPS-verktyg vid datainsamling</figcaption> </figure> 
## Projektet
Arbetet med att skapa den nya kartan över Fundy Footpath i QGIS kan delas in i tre delar:
- Datainsamling.
- Redigering och förberedelse av data.
- Kartproduktion.

Data samlades in både med handhållna GPS-enheter och från olika fria datakällor. Leddata, till exempel ledens mittlinje, lägerplatser och tidvattenpassager, samlades in med en Garmin GPSMap 60CSX. Med GPS-insticksmodulen överfördes uppgifterna till QGIS i shapeformat. Fria vektordata hämtades sedan från webbplatserna för [Natural Resources Canada (NRCan) CanVec](http://geogratis.cgdi.gc.ca/geogratis/en/product/search.do?id=5460AA9D-54CD-8349-C95E-1A4D03172FDF) och [Service New Brunswick (SNB)](http://www.snb.ca/gdam-igec/e/2900e_1.asp).

<figure> <img src="../images/canada_brunswick3.jpg" class="align-right" alt="canada_brunswick3.jpg" /> <figcaption>Arbete med vandringskartan i QGIS</figcaption> </figure> 
För att förbereda data för den slutliga kartan användes följande verktyg i QGIS för särskilda uppgifter:
- Data som samlats in med GPS rensades med redigeringsverktygsfältet.
- Vektordata från NRCan och SNB sammanfogades, bearbetades med frågor och klipptes till det slutliga kartområdet med vektorverktygen.
- En kommaseparerad fil från SNB importerades till QGIS som ett punktlager med insticksmodulen Lägg till avgränsat textlager. Insticksmodulen Interpolering användes för att skapa ett höjdraster, som sedan användes för att skapa ett raster med terrängskuggning och ett höjdkurvlager med GDAL:s rasterverktyg.

<figure> <img src="../images/canada_brunswick4.jpg" class="align-right" alt="canada_brunswick4.jpg" /> <figcaption>Vandringskartan i utskriftslayouten</figcaption> </figure> 
När alla data för kartan hade samlats in och fått användbart format började arbetet med den slutliga kartan. För vandringskartan gavs data symboler i dialogrutan för symboliseringsegenskaper och etiketter med QGIS funktioner för etiketter. När etiketter och symboler var på plats skapades layouten med kartkompositören. Det var mycket enkelt att lägga till användbara kartelement, till exempel en egen norrpil och en höjdprofil, i utskriftskompositören. Två layouter skapades eftersom kartan skulle vara dubbelsidig. Båda exporterades sedan som PDF-filer och skickades till tryckeriet.
## Slutsats
Vandringskartan trycktes på kraftigt vattentätt papper, veks och lades i slutet av den nya utgåvan av Fundy Footpath Hiker’s Guide Book. QGIS var det bästa och mest funktionella valet för att skapa kartan. Eftersom programmet är gratis passade priset en volontär som gjorde en karta åt en ideell organisation. Den verkliga fördelen var att QGIS hade alla funktioner och verktyg som behövdes för att skapa en användbar och detaljerad vandringskarta från början till slut. Jag rekommenderar QGIS till både erfarna och nya GIS-användare.

<figure> <img src="../images/canada_brunswick5.jpg" class="align-right" alt="canada_brunswick5.jpg" /> <figcaption>Den färdiga kartan över Fundy Footpath med tillhörande guidebok</figcaption> </figure> 
## Länkar
- <http://fundy-biosphere.ca/en/about-us/the-reserve>
- <http://www.sentiernbtrail.com>
- <http://www.snb.ca/gdam-igec/e/2900e_1.asp>

## Författare
<figure>
<img src="../images/canada_brunswickaut.jpg" class="align-left" height="200" alt="canada_brunswickaut.jpg" />
<figcaption>Jarrett Totton</figcaption>
</figure>

Artikeln skrevs av Jarrett Totton i januari 2013. Han är GIS-tekniker och bor i Alberta i Kanada.

{{<content-end >}}
