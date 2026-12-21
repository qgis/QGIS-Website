---
HasBanner: false
archived: true
date: 2014-05-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/india_pune1.png
title: Användandet av python konsol för att förbereda offline-kartor från WMS (tile-nerladdning)
type: case-study

---
{{<content-start >}}
# Användandet av python konsol för att förbereda offline-kartor från WMS (tile-nerladdning)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 maj 2014</span>
</p>

Denna studie förklarar hur man förbereder offline-kartor från WMS/WFS eller andra kartor laddade i QGIS kartvy genom att ladda hem delar med hjälp av ett script i Python console. Skriptet genererar även en mosaik av alla delar för framtida bruk.

Det är vanligt och effektivt att komma åt raster- och vektorkartor via Web Map Service (WMS). Fördelarna omfattar säkerhet samt centraliserade och flexibla kartstilar. Exempel är Google Maps, Yahoo, Bing, MODIS och Landsat samt kartor som publiceras av NASA och NRSC i Indien. Nackdelen är att WMS kräver internet eller intranät. En internetanslutning finns inte alltid, särskilt vid fältarbete. WMS är också långsammare än lokala bildformat som GeoTIFF, JPG och IMG.
## Användandet av QGIS
QGIS har verktyg för att ansluta till WMS-tjänster. Anslutningen bygger på en enkel webbadress och när den har upprättats visas kartan i QGIS kartvy. Om vi sparar den synliga kartutbredningen som JPG (Arkiv \> Spara som bild) skapas en världsfil med områdets geografiska koordinater. Exempelvis är sample.jpg kartan och sample.jpgw innehåller koordinaterna. Den hämtade bilden är alltså georefererad. Vi kan hämta rutorna manuellt och använda dem senare utan nätanslutning. Manuell hämtning fungerar om området är mycket litet eller om låg bildupplösning räcker.

<figure>
<img src="../images/india_pune1.png" class="align-left" alt="india_pune1.png" />
<figcaption>QGIS med WMS-rutor</figcaption>
</figure>


## Python-konsolen
Ett kort skript skrevs i Python-konsolen med hjälp av PyQGIS Developer Cookbook på QGIS officiella webbplats. Skriptet består i huvudsak av följande fyra delar:
1. X- och Y-koordinater (övre vänstra och nedre högra hörnet) för den första rutan
2. Storleken på rutan som ska hämtas (t.ex. 0,001 × 0,001 grader)
3. Antal rutor att hämta, beräknat utifrån hela kartans utbredning och rutstorleken
4. Utdatakatalog för de hämtade rutorna och filerna

Skriptet använder två enkla förloopar för att ange kartans utbredning i QGIS kartvy och gå igenom rader och kolumner. När utbredningen har angetts läses kartan in i QGIS. Före lagring som JPG i den valda katalogen väntar skriptet i tre sekunder, beroende på internetanslutningen. Rutorna i katalogen kan sedan läsas in direkt i QGIS eller sammanfogas till en mosaik via Raster \> Diverse \> Slå samman eller Skapa virtuellt raster (katalog). Båda verktygen skapar en mosaik. Det sammanfogade rastret är en fristående bild, medan det virtuella rastret länkar till de enskilda rutorna som därför måste finnas kvar.

<figure>
<img src="../images/india_pune2.png" class="align-left" alt="india_pune2.png" />
<figcaption>Python-skriptet och katalogen där rutorna lagras</figcaption>
</figure>


Metoden har en begränsning i och med att ändringar på servern inte återspeglas i den hämtade kartan. Då måste användaren upprepa processen och skapa en ny lokal karta. En annan begränsning är att den lokala kartan är en bild som inte kan användas direkt för tematisk kartläggning eller bildklassificering. Med extra arbete kan vissa markanvändningskartor omvandlas till vektorer med viss informationsförlust.
## Användningsområden
Den skapade mosaiken är en vanlig bild även om den hämtas från en tematisk karta med 7–8 färger. Med mer avancerade verktyg för omklassificering och sammanläggning av lager eller band kan rastret omvandlas till vektorpolygoner. WMS har flera begäranden, till exempel GetCapabilities, GetMap och GetFeatureInfo. Med GetFeatureInfo kan attributuppgifter för varje polygon hämtas. Skriptet kan göras om till en insticksmodul så att även personer utan skriptkunskaper kan använda det.
## Slutsats
Erfarenheterna visar att QGIS kan användas på en avancerad nivå. Med grundläggande programmeringskunskaper kan man skriva ett litet skript eller en insticksmodul som förbättrar arbetets kvalitet och sparar tid. Tillgången till ett arkiv med insticksmoduler som utvecklats världen över är en av QGIS stora fördelar. PyQGIS Developer Cookbook är till god hjälp när man skriver skript och GDAL-verktygen gör rasterbearbetningen mycket enklare.
## Författare
Artikeln skrevs i maj 2014 av Prashant Kadgi, som bor i Pune i Indien och arbetar som konsult vid GIS APP Consultancy Services. Sedan 2009 har han använt GIS och fjärranalys i projekt om naturresursförvaltning, skogsbruk, e-förvaltning och programutveckling i olika delar av Indien och världen.
- Kontakt: <kadgiprashant@gmail.com>
- Hemsida www.gisappco.com (under utveckling)

{{<content-end >}}
