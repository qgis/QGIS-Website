---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_pinhel1.jpg
title: QGIS och kartläggning av skogsbrandsrisk i Portugal
type: case-study

---
{{<content-start >}}
# QGIS och kartläggning av skogsbrandsrisk i Portugal
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 januari 2015</span>
</p>

Portugal har drabbats av stora skogsbränder som orsakat omfattande miljömässiga, ekonomiska och sociala förluster. För att hantera risken beslöt den portugisiska regeringen genom den nationella skogsmyndigheten (AFN) att inrätta tekniska kontor hos lokala myndigheter. De ska bland annat utarbeta kommunala planer för skogsbrandskydd och operativ insats.

Som stöd för arbetet tog AFN fram tekniska handböcker med en metod för att beräkna och kartlägga skogsbrandfara och skogsbrandsrisk. Det fanns även handledningar för metoden med proprietär programvara. Inköps- och licenskostnaderna var dock för höga för de flesta mindre lokala myndigheter. Därför beslöt man att ta fram och tillhandahålla en handbok för kartläggning av fara och risk med enbart fri programvara och öppen källkod \[<http://goo.gl/TSv2E>\].

De föreslagna programmen var QGIS, GRASS GIS, gvSIG och biblioteken GDAL/OGR. Guiden beskriver den geobearbetning som krävs för planerna enligt AFN:s metod. En stor del av arbetet gjordes i QGIS, rumslig rasteranalys i GRASS och nätverksanalys i gvSIG med tillägget Network Analysis. GDAL/OGR användes för transformationer mellan koordinatreferenssystem.

Efter omfattande metodtester och tre års praktisk användning vid utarbetandet av den operativa planen för Pinhel kan vi konstatera att alternativen med många fördelar kan ersätta den proprietära programvara som brukar användas. Valideringen visar att den relativt enkla modellen har god prognosförmåga och att genomförandet med öppen källkod snarast förbättrar resultaten.
> ![](../images/portugal_pinhel1.jpg)

<figure>
<img src="../images/portugal_pinhel2.jpg" class="align-right" alt="portugal_pinhel2.jpg" />
<figcaption>Kartor över skogsbrandfara och skogsbrandsrisk i Pinhel, framtagna med programvara med öppen källkod.</figcaption>
</figure>


I en andra fas försökte vi påskynda processen med modeller som skapar ett arbetsflöde för många uppgifter nästan utan mänsklig medverkan. I huvudsak automatiserades hela förfarandet i den praktiska guiden från den första fasen. Därmed kan flera timmars intensivt arbete för den tekniker som årligen tar fram skogsbrandskyddsplaner reduceras till några minuter. Teknikern behöver bara välja indata och ange var resultaten ska sparas.

<figure>
<img src="../images/portugal_pinhel3.png" class="align-right" alt="portugal_pinhel3.png" />
<figcaption>Gränssnitt för modellen i SEXTANTE som beräknar sannolikheten för skogsbrandfara.</figcaption>
</figure>


I den andra fasen använde vi Pythonversionen av SEXTANTE. Den fungerar integrerat i QGIS och samlar många fristående program och verktyg, bland annat GRASS GIS, SAGA GIS, OTB, R, GDAL/OGR, Pymorph, LASTools och Python-skript, i ett gemensamt gränssnitt. QGIS-användarna får därmed en omfattande verktygslåda för geobearbetning. SEXTANTE har också ett verktyg för att skapa modeller som kombinerar moduler från programmen. Vi skapade därför en modell som automatiserar framställningen av kartor över skogsbrandfara och skogsbrandsrisk med verktyg från GRASS, SAGA, fTools och MMQGIS.

<figure>
<img src="../images/portugal_pinhel4.png" class="align-right" alt="portugal_pinhel4.png" />
<figcaption>Del av modellen för automatiserad framställning av kartor över skogsbrandfara och skogsbrandsrisk.</figcaption>
</figure>


Resultaten hittills är mycket lovande. Kartor över fara och risk kan redan skapas automatiskt \[2\]. Python-versionen av SEXTANTE är ännu ny och under intensiv utveckling, så vissa problem behöver rättas innan modellerna kan färdigställas. Med den fart projektet har lär det ske snart. I framtiden vill vi också automatiskt tillämpa symboler på resultaten och skapa de slutliga layouterna i QGIS utskriftskompositör, färdiga för export eller utskrift. När den andra fasen är klar och tillräckligt många tester har validerat resultaten avser vi att göra modellen fritt tillgänglig.
## Slutsatser
De undersökta alternativen visade sig hålla mycket hög kvalitet och gjorde det möjligt att utföra alla operationer i skogsmyndighetens tekniska guider, ofta effektivare än med proprietära program. De är inte svårare att använda, men kräver mer teknisk kunskap om modellerna och algoritmerna. Det ger samtidigt större frihet att undersöka och finjustera dem för varje situation. Framställning av kartor över skogsbrandsfara och risk med enbart öppen källkod är nu väl etablerad efter flera års tester och användning i Pinhel.

Eftersom program med öppen källkod bygger på standarder och stöder de flesta öppna dataformat kan de samverka fullt ut. Användaren kan välja det program som passar bäst vid varje tillfälle. Vi föreslår en viss uppsättning program, men den kan ersättas med andra bland de många fria geoprogrammen med öppen källkod. QGIS framstår dock alltmer som den mest kompletta, stabila och lättanvända FOSS4G-lösningen. Projektet utvecklas snabbt, fel rättas fort och nya insticksmoduler med särskilda funktioner för många områden tillkommer nästan dagligen.
## Författare
<figure>
<img src="../images/portugal_pinhelaut.png" class="align-left" height="200" alt="portugal_pinhelaut.png" />
<figcaption>Pedro Venâncio</figcaption>
</figure>

Pedro Venâncio har kandidatexamen i geologi, vidareutbildning i fri programvara och masterexamen i geografiska informationssystem. Han har forskat vid det geofysiska centrumet vid University of Coimbra och vid det nationella laboratoriet för anläggningsteknik. Nu ansvarar han för kartografi och geografiska informationssystem i kommunen Pinhel.

{{<content-end >}}
