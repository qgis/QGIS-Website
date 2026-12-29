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

Portugal har drabbats av stora skogsbränder som orsakat omfattande miljömässiga, ekonomiska och sociala förluster. För att hantera risken beslöt den portugisiska regeringen för några år sedan, genom den nationella skogsmyndigheten (AFN), att inrätta tekniska kontor hos de lokala myndigheterna. Deras uppgifter omfattar att ta fram kommunala planer för skogsbrandskydd och operativa insatser.

Som stöd för arbetet tog AFN fram tekniska handböcker med en metod för att beräkna och kartlägga skogsbrandfara och skogsbrandsrisk. Det fanns även handledningar för metoden med proprietär programvara. Inköps- och licenskostnaderna var dock för höga för de flesta mindre lokala myndigheter. Därför beslöt man att ta fram och tillhandahålla en handbok för kartläggning av fara och risk med enbart fri programvara och öppen källkod \[<http://goo.gl/TSv2E>\].

Förslaget var att använda QGIS, GRASS GIS, gvSIG och biblioteken GDAL/OGR. Handboken beskriver alla geobearbetningsuppgifter som behövs för planerna för skogsbrandskydd och operativa insatser enligt AFN:s metod. En stor del utfördes i QGIS och rumslig rasteranalys i GRASS. gvSIG användes för nätverksanalys med tillägget Network Analysis och GDAL/OGR för omvandlingar mellan koordinatreferenssystem.

Efter omfattande tester av metoden och tre års praktisk användning vid utarbetandet av den operativa planen för kommunen Pinhel kan vi konstatera att alternativen med många fördelar kan ersätta den proprietära programvara som vanligen används för uppgiften. Valideringen visar att modellens prognosförmåga är god trots dess relativa enkelhet och att genomförandet med öppen källkod inte försämrar resultaten.
> ![](../images/portugal_pinhel1.jpg)

<figure>
<img src="../images/portugal_pinhel2.jpg" class="align-right" alt="portugal_pinhel2.jpg" />
<figcaption>Kartor över skogsbrandfara och skogsbrandsrisk i Pinhel, framtagna med programvara med öppen källkod.</figcaption>
</figure>


I en andra fas försökte vi påskynda processen genom att använda modeller för ett arbetsflöde som utför många uppgifter nästan utan mänsklig medverkan. Steget innebar i huvudsak att automatisera hela förfarandet i den praktiska handboken från första fasen. Därmed kan flera timmars intensivt arbete för en tekniker som årligen tar fram skogsskyddsplaner reduceras till några minuter. Teknikern behöver bara välja indata och ange var resultaten ska sparas.

<figure>
<img src="../images/portugal_pinhel3.png" class="align-right" alt="portugal_pinhel3.png" />
<figcaption>Gränssnitt för modellen i SEXTANTE som beräknar sannolikheten för skogsbrandfara.</figcaption>
</figure>


I den andra fasen använde vi Pythonversionen av SEXTANTE. Den fungerar integrerat i QGIS och samlar många fristående program och verktyg, bland annat GRASS GIS, SAGA GIS, OTB, R, GDAL/OGR, Pymorph, LASTools och Python-skript, i ett gemensamt gränssnitt. QGIS-användarna får därmed en omfattande verktygslåda för geobearbetning. SEXTANTE har också ett verktyg för att skapa modeller som kombinerar moduler från programmen. Vi skapade därför en modell som automatiserar framställningen av kartor över skogsbrandfara och skogsbrandsrisk med verktyg från GRASS, SAGA, fTools och MMQGIS.

<figure>
<img src="../images/portugal_pinhel4.png" class="align-right" alt="portugal_pinhel4.png" />
<figcaption>Del av modellen för automatiserad framställning av kartor över skogsbrandfara och skogsbrandsrisk.</figcaption>
</figure>


Resultaten hittills är mycket lovande. Kartor över fara och risk kan redan skapas automatiskt \[2\]. Python-versionen av SEXTANTE är ännu ny och under intensiv utveckling, så vissa problem behöver rättas innan modellerna kan färdigställas. Med den fart projektet har lär det ske snart. I framtiden vill vi också automatiskt tillämpa symboler på resultaten och skapa de slutliga layouterna i QGIS utskriftskompositör, färdiga för export eller utskrift.
## Slutsatser
De undersökta alternativen visade sig hålla mycket hög kvalitet. De gör det möjligt att utföra alla moment i skogsmyndighetens tekniska handböcker och på många sätt effektivare än med proprietära program. Programmen är inte svårare att använda, men de kräver mer teknisk kunskap om modellerna och algoritmerna. Det ger större frihet att undersöka och finjustera modellerna för varje situation. Kartorna över skogsbrandfara och skogsbrandsrisk kan tas fram helt med program med öppen källkod.

Program med öppen källkod bygger på standarder och stöder de flesta öppna dataformat. Det möjliggör interoperabilitet mellan programmen och låter användaren välja det som passar bäst vid varje tillfälle. Vi föreslår en viss uppsättning program men de kan ersättas med andra fria geoprogram med öppen källkod. QGIS framstår dock alltmer som en komplett, stabil och lättanvänd FOSS4G-lösning. Projektet utvecklas snabbt, fel rättas fort och nya insticksmoduler tillkommer nästan dagligen.
## Skapare
<figure>
<img src="../images/portugal_pinhelaut.png" class="align-left" height="200" alt="portugal_pinhelaut.png" />
<figcaption>Pedro Venâncio</figcaption>
</figure>

Pedro Venâncio har kandidatexamen i geologi, vidareutbildning i fri programvara och masterexamen i geografiska informationssystem. Han har forskat vid det geofysiska centrumet vid University of Coimbra och vid det nationella laboratoriet för anläggningsteknik. Nu ansvarar han för kartografi och geografiska informationssystem i kommunen Pinhel.

{{<content-end >}}
