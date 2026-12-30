---
HasBanner: false
archived: true
date: 2014-05-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/india_pune1.png
title: Använd Python-konsolen för att skapa offlinekartor från WMS (hämtning av kartrutor)
type: case-study

---
{{<content-start >}}
# Använd Python-konsolen för att skapa offlinekartor från WMS (hämtning av kartrutor)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 maj 2014</span>
</p>

Denna studie förklarar hur man förbereder offlinekartor från WMS/WFS eller andra kartor laddade i QGIS kartvy genom att ladda hem delar med hjälp av ett skript i Python-konsolen. Skriptet genererar även en mosaik av alla delar för framtida bruk.

Det är vanligt och effektivt att komma åt raster- och vektorkartor via Web Map Service (WMS). Fördelarna omfattar säkerhet samt centraliserade och flexibla kartstilar. Exempel är Google Maps, Yahoo, Bing, MODIS och Landsat samt kartor som publiceras av NASA och NRSC i Indien. Nackdelen är att WMS kräver internet eller intranät. En internetanslutning finns inte alltid, särskilt vid fältarbete. WMS är också långsammare än lokala bildformat som GeoTIFF, JPG och IMG.
## Användning av QGIS
QGIS har verktyg för att ansluta till WMS-tjänster. Anslutningen bygger på en enkel webbadress och när den har upprättats visas kartan i QGIS kartvy. Om vi sparar den synliga kartutbredningen som JPG (Arkiv \> Spara som bild) skapas en världsfil med områdets geografiska koordinater. Exempelvis är sample.jpg kartan och sample.jpgw innehåller koordinaterna. Den hämtade bilden är alltså georefererad. Vi kan hämta rutorna manuellt och använda dem senare utan nätanslutning. Manuell hämtning fungerar om området är mycket litet eller om låg bildupplösning räcker.

<figure>
<img src="../images/india_pune1.png" class="align-left" alt="india_pune1.png" />
<figcaption>QGIS med WMS-kartrutor</figcaption>
</figure>


## Python-konsolen
Ett kort skript skrevs i Python-konsolen med hjälp av PyQGIS Developer Cookbook på QGIS officiella webbplats. Skriptet består i huvudsak av följande fyra delar:
1. X- och Y-koordinater för den första rutans övre vänstra och nedre högra hörn
2. Storlek på rutan som ska hämtas (t.ex. 0,001 × 0,001 grader)
3. Antal rutor att hämta (beräknat utifrån kartans hela utbredning och rutstorleken)
4. Målkatalog för de hämtade rutorna och filerna

Skriptet använder två enkla förloopar för att ange kartans utbredning i QGIS kartvy och gå igenom rader och kolumner. När utbredningen har angetts läses kartan in i QGIS. Före lagring som JPG i den valda katalogen väntar skriptet i tre sekunder, beroende på internetanslutningen. Rutorna i katalogen kan sedan läsas in direkt i QGIS eller sammanfogas till en mosaik via Raster \> Diverse \> Slå samman eller Skapa virtuellt raster (katalog). Båda verktygen skapar en mosaik. Det sammanfogade rastret är en fristående bild, medan det virtuella rastret länkar till de enskilda rutorna som därför måste finnas kvar.

<figure>
<img src="../images/india_pune2.png" class="align-left" alt="india_pune2.png" />
<figcaption>Python-skriptet och katalogen där rutorna lagras</figcaption>
</figure>


En begränsning är att ändringar av kartan på servern inte återspeglas i offlinekartan. Då måste användaren upprepa processen och skapa en ny offlinekarta. En annan begränsning är att offlinekartan skapas som en bild och inte kan användas för tematisk kartläggning eller bildklassificering. Med lite extra arbete kan vissa markanvändningskartor konverteras till vektorer med viss dataförlust.
## Användningsområden
Den skapade mosaiken är en ren bild även om den hämtats från en tematisk karta med 7–8 färger. Med avancerade verktyg som omklassificering och sammanläggning av lager eller band kan rastret omvandlas till vektorpolygoner. WMS har flera förfrågningar, till exempel GetCapabilities, GetMap och GetFeatureInfo. Med GetFeatureInfo kan attributinformation för varje polygon hämtas. Skriptet kan göras om till en insticksmodul så att även personer utan skriptkunskaper kan använda det.
## Slutsats
Erfarenheterna visar att QGIS kan användas även på avancerad nivå. Med grundläggande programmeringskunskaper kan man skriva ett litet skript eller en insticksmodul för att förbättra arbetets kvalitet och spara tid. Tillgången till ett arkiv med insticksmoduler utvecklade världen över är en av QGIS främsta styrkor. PyQGIS utvecklarhandbok är en utmärkt resurs för att skriva skript och med GDAL-verktygen är rasterbearbetning numera mycket enklare.
## Författare
Artikeln skrevs i maj 2014 av Prashant Kadgi, som bor i Pune i Indien och arbetar som konsult vid GIS APP Consultancy Services. Sedan 2009 använder han GIS och fjärranalys i projekt om naturresursförvaltning, skogsbruk, e-förvaltning och programutveckling i olika delar av Indien och världen.
- Kontakt: <kadgiprashant@gmail.com>
- Hemsida www.gisappco.com (under uppbyggnad)

{{<content-end >}}
