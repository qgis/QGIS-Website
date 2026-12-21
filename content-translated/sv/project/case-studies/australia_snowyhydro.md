---
HasBanner: false
archived: true
date: 2014-08-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/australia_snowyhydro1.jpg
title: Automatisera snöklassificering med bearbetningsverktygslådan
type: case-study

---
{{<content-start >}}
# Automatisera snöklassificering med bearbetningsverktygslådan
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 augusti 2014</span>
</p>

Snowy Hydro Limited (SHL) producerar el för effekttoppar och har sin bas i Snowy Mountains i New South Wales i Australien. Företaget äger flera slags produktionsanläggningar runt om i landet men är mest känt som förvaltare av det välkända australiska infrastrukturprojektet Snowy Mountains Hydro Electric Scheme.

Vattenkraftsystemet i Snowy Mountains är möjligt tack vare säsongens snöfall i New South Wales alpina region. Vattnet från vårens snösmältning används för att producera el vid efterfrågetoppar på den nationella elmarknaden och leds också till de torrare inlandsområdena i sydöstra Australien för bevattning och jordbruk.

Genom att klassificera snötäcket under vintern kan SHL följa hur snötäckta områden förändras, arkivera utbredningen för framtida bruk och ge gruppen för hydrografiska tjänster statistik för prognoser över vattentillgång och lagring.

<figure> <img src="../images/australia_snowyhydro1.jpg" class="align-center" height="43400" alt="images/australia_snowyhydro1.jpg" /> <figcaption>Karta 1.1 över Snowy-systemets avrinningsområde</figcaption> </figure> 
## Bakgrund
Varje vinter, från 1 juni till 31 oktober, hämtar SHL så många molnfria bilder som möjligt från satelliten MODIS Terra (EOS AM). Bilderna matas sedan in i en algoritm som kallas Normalised Difference Snow Index (NDSI) och visar var det finns snö. Algoritmen är inte knuten till en viss sensor, men MODIS valdes för sin tillräckliga rumsliga upplösning och dagliga täckning av projektområdet (karta 1.1 över Snowys avrinningsområde).
## Syfte
Projektets syfte är att automatisera NDSI-arbetsflödet som en modell i QGIS bearbetningsverktygslåda. Resultatet ska vara en vektorpolygon som visar snötäckets utbredning i Snowys avrinningsområde, med attribut som anger den totala ytan i kvadratkilometer.
## Metod
Själva NDSI-algoritmen är ganska enkel (se formel 1.1, Normalised Difference Snow Index, nedan). Även de efterföljande stegen för att extrahera snötäcket i vektorformat lämpar sig väl för en modell i bearbetningsverktygslådan.

<figure>
<img src="../images/australia_snowyhydro8.png" alt="australia_snowyhydro8.png" />
<figcaption>Formel 1.1 – Normalised Difference Snow Index (NDSI)</figcaption>
</figure>


NDSI-algoritmen ger värden mellan −1 och 1, där värden över 0,4 vanligen anger snö. Ett exempel på resultatet visas nedan (karta 1.3, NDSI-resultat) tillsammans med en bild i naturliga färger från den 13 juli 2014 (karta 1.2, MODIS i naturliga färger). Bilderna visar att NDSI-resultatet väl skiljer snötäckta områden från andra typer av marktäcke och moln. Delar av stora vattenförekomster kan dock felklassificeras som snö eftersom vatten har liknande absorptionsegenskaper i det nära infraröda spektrumet. Därför behöver en vattenmask införas i något steg av modellen.

<figure>
<img src="../images/australia_snowyhydro2.jpg" class="align-left" width="300" alt="australia_snowyhydro2.jpg" />
<figcaption>Karta 1.2 – MODIS i naturliga färger</figcaption>
</figure>


<figure>
<img src="../images/australia_snowyhydro3.jpg" class="align-center" width="300" alt="australia_snowyhydro3.jpg" />
<figcaption>Karta 1.3 – NDSI-resultat</figcaption>
</figure>


<figure>
<img src="../images/australia_snowyhydro4.jpg" class="align-left" width="300" alt="australia_snowyhydro4.jpg" />
<figcaption>Karta 1.4 – Omkodning till ”Snö” och ”Inte snö”</figcaption>
</figure>


NDSI-resultatet skapas med en enkel bandberäkning i GRASS-modulen ”r.mapcalculator”. När NDSI-rastret var klart tillämpades tröskelvärdet 0,4, vilket gav ett booleskt raster med områdena ”Snö” och ”Inte snö”. För klassificeringen användes ytterligare en GRASS-modul, ”r.recode”, som gav resultatet i karta 1.4.

Det omkodade rastret omvandlades sedan till ett dataset med vektorpolygoner och de snötäckta områdena extraherades (karta 1.5, Extraherad snö). Områdena klipptes därefter till Snowys avrinningsområde (karta 1.6, Snö inom SWC), stora vattenförekomster maskerades bort (karta 1.7, Slutlig snötäckt yta) och slutligen beräknades arealstatistik för snötäcket.

<figure>
<img src="../images/australia_snowyhydro5.jpg" class="align-left" width="300" alt="australia_snowyhydro5.jpg" />
<figcaption>Map 1.5 - Extracted Snow</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro6.jpg" class="align-center" width="300" alt="australia_snowyhydro6.jpg" />
<figcaption>Map 1.6 - Snow inside the SWC</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro7.jpg" class="align-left" width="300" alt="australia_snowyhydro7.jpg" />
<figcaption>Map 1.7 - Final snow covered area</figcaption>
</figure>

Modellen ger en vektorpolygon som visar den snötäckta ytan inom Snowys avrinningsområde. Polygonens attribut omfattar snötäckets areal och hur stor andel av avrinningsområdet som är täckt. Hela modellen visas nedan i ”Bild 1.1 – Modell för Normalised Difference Snow Index (NDSI) i QGIS bearbetningsverktygslåda”.

<figure>
<img src="../images/australia_snowyhydro.png" class="align-center" width="600" alt="australia_snowyhydro.png" />
<figcaption>Bild 1.1 – Modell för Normalised Difference Snow Index (NDSI) i QGIS bearbetningsverktygslåda</figcaption>
</figure>


## Resultat/Slutsats
QGIS bearbetningsverktygslåda är ett kraftfullt sätt att automatisera arbetsflöden som denna snöklassificering. Modellen ovan automatiserar klassificeringen och levererar ett GIS-dataset som kan användas för visualisering och som indata till ytterligare statistiska tillämpningar. Den undanröjer subjektiva användarfel som förekom med SHL:s tidigare metoder och ger ett konsekvent, upprepningsbart klassificeringsverktyg. Några säsongsresultat visas här.
### Skapare
Andrew Jeffrey är GIS-analytiker vid Snowy Hydro Limited i Cooma i New South Wales, Australien. Han tog en kandidatexamen i naturvetenskap med inriktning mot rumsliga informationssystem vid Charles Sturt University i Wagga Wagga 2004. På Snowy Hydro Limited har han bidragit med geografiska analyser till bland annat ett försök med molnsådd och till den dagliga verksamheten.

{{<content-end >}}
