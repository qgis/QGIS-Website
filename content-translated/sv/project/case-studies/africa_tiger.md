---
HasBanner: false
archived: true
date: 2012-06-30
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/africa_tiger1.jpg
title: 'System för observation av och information om vatten: användning av jordobservationsdata
  för integrerad förvaltning av vattenresurser i Afrika'
type: case-study

---
{{<content-start >}}
# System för observation av och information om vatten: användning av jordobservationsdata för integrerad förvaltning av vattenresurser i Afrika
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 juni 2012</span>
</p>

Water Observation and Information System (WOIS) är ett program med öppen källkod för kostnadseffektiv övervakning, bedömning och inventering av vattenresurser med hjälp av jordobservationsdata (EO). WOIS utvecklades inom TIGER-NET, en viktig del av Europeiska rymdorganisationens (ESA) TIGER-initiativ. Dess främsta mål är att stärka Afrikas kapacitet att använda jordobservationer för övervakning av vattenresurser. TIGER-NET stöder satellitbaserad bedömning och övervakning av vattenresurser från avrinningsområden till gränsöverskridande avrinningsdistrikt genom att ge afrikanska myndigheter ett kostnadsfritt och kraftfullt programpaket och stöd för kapacitetsuppbyggnad.
## Systembeskrivning
WOIS kan ses som ett mångsidigt system med en rumslig databas, funktioner för att extrahera och bearbeta jordobservationsdata samt integrerade verktyg och modeller för beslutsstöd, till exempel hydrologisk modellering och visualisering och analys i GIS. WOIS bygger på QGIS, som fungerar som grafiskt användargränssnitt. QGIS valdes som central plattform tack vare sitt tydliga och tillgängliga gränssnitt, sin aktiva utvecklargemenskap, möjligheten att enkelt lägga till funktioner med Python-insticksmoduler och sin goda interoperabilitet med viktiga GIS-dataformat genom biblioteket Geospatial Data Abstraction Library (GDAL/OGR).

Den integrerade bearbetningsverktygslådan, tidigare känd som SEXTANTE, gör det dessutom enkelt att införliva geobearbetningsalgoritmer från olika program i QGIS. Den samlar ett stort antal algoritmer, både sådana som ingår i QGIS och sådana som hämtas från externa program som GRASS GIS och Orfeo Toolbox. Under utvecklingen av WOIS lades stöd till för algoritmer från ESA:s program BEAM, NEST och Sentinel-1 Toolbox samt för att ställa in och köra SWAT-baserade hydrologiska modeller. Verktygslådan gör det också enkelt att lägga till egna R- och Python-skript. Indata och utdata från algoritmerna kan utvärderas med QGIS funktioner för in- och utmatning av data, rendering och kartskapande.

En viktig fördel med bearbetningsverktygslådan är att den gör det möjligt att använda funktioner från olika algoritmleverantörer tillsammans för databearbetning och analys. Det går att skapa automatiska bearbetningsmodeller och, med en QGIS-insticksmodul som utvecklades inom TIGER-NET, kombinera algoritmer från olika leverantörer i stegvisa bearbetningskedjor. Funktionen användes för att skapa ett bibliotek med standardiserade arbetsflöden och instruktioner för vanliga men komplexa uppgifter inom analys av jordobservationsdata för vattenresurshantering.

<figure> <img src="../images/africa_tiger1.jpg" class="align-center" style="width:100.0%" alt="africa_tiger1.jpg" /> <figcaption>WOIS grafiska användargränssnitt med det inbyggda arbetsflödesbiblioteket (mitten) och den guidebaserade bearbetningen.</figcaption> </figure> 
Den praktiska användningen av WOIS för integrerad vattenresurshantering i Afrika har visats i en rad användarspecifika demonstrationsfall inom bland annat sjöars vattenkvalitet, översvämningsövervakning, markförstöring och marktäcke, kartläggning av vattenförekomster samt hydrologisk modellering. Demonstrationerna sker i flera steg. Först utvecklas anpassade arbetsflöden från början till slut för de produkter och tillämpningar som efterfrågas. Därefter används arbetsflödena för att ta fram produkter för de områden och tidsperioder som användarna efterfrågar. Slutligen utvärderas arbetsflödenas stabilitet, prestanda och användarvänlighet samt resultaten i nära samarbete med användarna.

<figure> <img src="../images/africa_tiger2.jpg" class="align-right" style="width:100.0%" alt="africa_tiger2.jpg" /> <figcaption>Övervakning av översvämningar på Caprivis översvämningsslätt i Namibia med Sentinel-1.</figcaption> </figure> 
## Slutsats
Utvecklingen av WOIS är ett framgångsrikt exempel på användardriven, gemensam utveckling. Funktionerna har utformats, utvecklats och utvärderats genom fall som användarna har valt för att visa systemets faktiska betydelse för vattenförvaltning och integrerade vattenresursplaner. WOIS används redan av viktiga avrinningsområdesmyndigheter i Afrika, flera afrikanska ministerier och myndigheter samt forsknings- och hjälporganisationer. Systemet kommer därför att fortsätta utvecklas utifrån användarnas behov av nya och förbättrade funktioner samt allmänna förbättringar av programvara, algoritmer och metoder.

Särskild vikt kommer att läggas vid att säkerställa stöd och bearbetningskapacitet för det nya satellitsystemet Sentinel genom att integrera ESA:s verktygslådor för Sentinel i WOIS och utveckla särskilda produktionsflöden. Nästa version av WOIS, som väntas under andra halvan av april 2015, kommer att innehålla Sentinel-1 Toolbox och flera arbetsflöden som använder dessa nya radardata för bland annat översvämningsövervakning och kartläggning av vattenförekomster. Det gör WOIS till ett fullt fungerande övervakningssystem. Genom att tillhandahålla detta licensfria, kraftfulla och utbyggbara system och fortsätta med kapacitetsuppbyggnad och utbildning vill projektet lägga grunden för att införa det i fler länder och regioner i och utanför Afrika.
## Referenser
- Bauer-Gottwein, P., Jensen, I. H., Guzinski, R., Bredtoft, G. K. T., Hansen, S., & Michailovsky, C. I. (2015). Operational river discharge forecasting in poorly gauged basins: the Kavango River basin case study. Hydrology and Earth System Sciences, 19(3), 1469-1485.
- Guzinski, R.; Kass, S.; Huber, S.; Bauer-Gottwein, P.; Jensen, I.H.; Naeimi, V.; Doubkova, M.; Walli, A.; Tottrup, C. Enabling the Use of Earth Observation Data for Integrated Water Resource Management in Africa with the Water Observation and Information System. Remote Sens. 2014, 6, 7819-7839.
- Walli, A., Tottrup, C., Naeimi, V., Bauer-Gottwein, P., Bila, M., Mufeti, P., Tumbulto, J.W., Rajah, C., Moloele, L.S. & Koetz, B. "TIGER-NET---Enabling an earth observation capacity for integrated water resource management in Africa," presented at the ESA Living Planet Symp., Edinburgh, U.K., Sep. 11--13, 2013.

## Länkar
- Mer information om WOIS-programvaran och TIGER-NET-projektet finns på projektets webbplats www.tiger-net.org
- Mer information om ESA:s TIGER-initiativ finns på initiativets webbplats: <http://www.tiger.esa.int/> WOIS kan hämtas efter registrering från TIGER:s webbplats (<http://www.tiger.esa.int/page_eoservices_wois.php>). Källkoden till de utvecklade insticksmodulerna, skripten, modellerna och arbetsflödena finns på projektets GitHub-sida (<https://github.com/TIGER-NET>).
- Mer information om de nya Sentinel-satelliterna finns på ESA:s webbplats: <http://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Overview4>

### Skapare
Artikeln skrevs av Radoslaw Guzinski (programutvecklare för WOIS) med bidrag från TIGER-NET:s tekniska team vid DHI-GRAS (www.dhi-gras.com), GeoVille (www.geoville.com), de tekniska universiteten i Wien (<http://rs.geo.tuwien.ac.at/>) och Köpenhamn (<http://www.env.dtu.dk/>) samt Europeiska rymdorganisationen (www.esa.int).

{{<content-end >}}
