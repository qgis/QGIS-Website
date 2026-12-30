---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/china_hydro1.jpg
title: Skapa resultat som liknar dem från ArcHydro med QGIS
type: case-study

---
{{<content-start >}}
# Skapa resultat som liknar dem från ArcHydro med QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 januari 2015</span>
</p>

Jag arbetar för ett stadsplaneringsföretag i Kina. Det är ofta svårt att utforma ett bra miljöskydd eftersom vanliga datakällor kan vara statshemliga eller saknas helt. Vi ombeds ofta göra planer utan tillräckligt kartunderlag. Dessutom finns det vanligen för lite tid för en ordentlig studie. Min bakgrund är stadsplanering med miljövetenskap som biämne.

![](../images/china_hydro1.jpg)

Uppgiften var att planera en skyddspark på den kinesiska sidan av floden Ili, som står för 80 % av vattnet till sjön Balkhash. Fri GIS-programvara, fria GIS-datalager och fri GIS-utbildning var alla avgörande för att återskapa och modellera de hydrologiska och ekologiska processer som krävdes för en välgrundad naturvårdsplanering. Utan vetenskaplig utbildning eller tidigare erfarenhet hade jag inte kunnat göra det utan alla tre. Mitt företag ville inte bekosta GIS-programvara för att köra branschstandarden arcHYDRO.

![](../images/china_hydro2.jpg)
## Berättelse
Efter en del försök och misstag kunde jag skapa resultat liknande dem från arcHYDRO i QGIS. Jag började med en digital höjdmodell från USGS Hydrosheds som omvandlades till en regulariserad spline med spänning med hjälp av GRASS-funktionerna i QGIS och utbildning av Helena Mitsova. Ytan analyserades för att hitta avrinningsområden och flödesvägar. De resulterande vektortopologierna rensades i QGIS för att skapa det hydrologiska nätverket och bygga upp attributtabellerna.

![](../images/china_hydro3.jpg)

Nätverket rangordnades med r.stream-tillägget i GRASS enligt Hortons och Hacks system för vattendragsordning. Sedan skapades ett raster över avståndet till utloppet och analyserades med zonstatistik för att hitta den längst bort belägna punkten. Därefter användes r.drain i GRASS för att spåra en linje för koncentrationstiden. Slutligen användes v.net i GRASS för att bygga ett nätverk av utloppspunkter, flödesvägar, TOC-vägar och HMDP för varje avrinningsområde. I detta arbetsflöde var QGIS-verktyget för attribut efter läge ovärderligt.

![](../images/china_hydro4.jpg)

När det grundläggande hydrologiska nätverket var klart använde jag FN:s och FAO:s jordartsdatabas och sammanfogningar av tabeller för att klassificera jordarterna. Med frågefunktionerna i QGIS omvandlades sedan FAO:s jordartsklasser till USDA:s. Ett tidigare nedladdat USGS-raster för ETM7+ klassificerades med i.cluster och r.maxlik i GRASS till ett NLCD-raster. Med omklassificeringstabeller omvandlade jag marktäcket till ett raster med Mannings n-värden för ytavrinning. Slutligen skrev jag en uppslagstabell i r.mapcalc och slog samman jordarts- och marktäckesrastren till kurvtal enligt NRCS TR-55 med metoden från arcHYDRO.

![](../images/china_hydro5.jpg)

För att skapa nederbördsrutnäten analyserade jag GHCN-tabeller statistiskt för att få fram nederbördsdjup för dimensionerande regn med återkomsttider på 1, 2, 5, 10, 50 och 100 år. Sedan hämtade jag ett fritt tillgängligt exempelrutnät från PRISM för Kina och omvandlade, med antagandet om ett linjärt samband, cellernas medelvärden till maximivärden för att skapa rutnät med maximal nederbördsintensitet.
## Slutsats
Jag började använda QGIS av desperation när jag saknade arcMAP, men nu vill jag aldrig gå tillbaka. Tiden jag lägger på fri programvara med öppen källkod är väl värd det, eftersom jag kan ta med mig kunskaperna till vilket jobb som helst. Kombinationen av GRASS, QGIS och PostGIS ger samma fulla funktionalitet som dyra GIS-system. Utbildningsmaterialet på nätet var lika värdefullt som själva programvaran. Jag lärde mig QGIS tillräckligt snabbt för att genomföra ett utmärkt projekt i en tidspressad branschmiljö.
## Författare
<figure>
<img src="../images/china_hydro6.jpg" class="align-left" height="220" alt="china_hydro6.jpg" />
<figcaption>Robert Ward</figcaption>
</figure>

Robert Ward är stadsdesigner och GIS-analytiker vid Parsons Brinkerhoff, i skärningspunkten mellan avancerad teknik och konst. Han har undervisat vid Tongji University och Autodesk University. Han är intresserad av GIS-baserad hydrologisk och hydraulisk modellering, landskapsekologisk modellering, värdering av ekosystem, transportmodellering och GIS-baserad designvisualisering.

{{<content-end >}}
