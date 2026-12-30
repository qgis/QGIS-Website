---
draft: 'true'

---
# Turins forskningsinstitut för geohydrologiskt skydd – hantering av flygbildsarkiv
Turins forskningsinstitut för geohydrologiskt skydd (IRPI), som ingår i Italiens nationella forskningsråd (CNR), inledde sin verksamhet 1970. Sedan grundandet har institutet samlat kompetens inom flera områden, exempelvis studier av geologiska och hydrogeologiska egenskaper hos Pos flodsystem i norra Italien samt övervakning, prognoser och förebyggande av naturkatastrofer. Uppgifterna utförs tvärvetenskapligt med geovetenskap, teknik och geomatik.

För att genomföra grundliga undersökningar och studier används flygbilder tillsammans med fältmätningar, modellering och analys av historiska dokument. Användningen sträcker sig från enkla visuella analyser till komplex bearbetning som stereokartering och bildsegmentering.

Institutet har för dessa ändamål omkring 170 000 moderna och historiska flygbildsrutor i sitt arkiv. Den äldsta är från 1920-talet (figur 1). Rutorna täcker vid olika tidpunkter hela eller delar av Pos avrinningsområde. Vissa täcker andra avrinningsområden i norra Italien. Arkivet innehåller också flygplaner för bildrutorna (figur 1).

![Fotogram från 1929 (vänster) och flygfoto från 1954 (höger).](./images/italy_turin1.jpg){.align-left}
## Arkivhantering
För att hantera denna datamängd valde vi att använda GIS. Först skannades varje flygkarta med bildernas täckningsområden, georefererades och digitaliserades i shape-format. Därefter skannades flygbilderna med 600 dpi och filerna fick namn enligt en kod som innehöll kartblad, insamlingsår, stråknummer, bildens löpnummer och en ägarkod för IRPI eller en extern ägare.

Varje bildavtryck i den digitaliserade flygkartan fick dessa koder i sina attribut. Därmed kunde shape-filen länkas till de skannade flygbilderna med eVis-insticksmodulen (Horning m.fl. 2009), vilket gav ett lättanvänt gränssnitt för sökning och visning (figur 2). Bildkoderna lagrades i attributtabellens fält. Med fältkalkylatorn skapades sedan fältet ”Link” med sökvägarna till bildfilerna.

![Visning av flygbildsruta (eVis-insticksmodulen)](./images/italy_turin2.jpg){.align-left}

På grund av mängden sökbara data utvecklades också ett geografiskt sökgränssnitt. Med det grafiska modelleringsverktyget i Processing, tidigare SEXTANTE, skapades ett verktyg med urval och inmatningsrutor. Användaren kan välja mellan tre lager (administrativa gränser, kartblad och floder), söka fram ett objekt i dess tabell och använda det för en rumslig fråga mot en digitaliserad flygplan. Då väljs de bildavtryck som överlappar objektet (figur 3). De valda bilderna kan sedan visas med det tidigare verktyget eller hämtas ut med filnamn och sökvägar för vidare bearbetning.

![Modellbyggarens schema i urvalsverktyget (i bakgrunden: lila polygoner för kartblad, märkta orange polygoner för bildrutornas utbredning, bruna polygoner för kommungränser)](./images/italy_turin3.jpg){.align-left}

Samlingen av flygbilder är av stort intresse både för forskning (t.ex. Godone m.fl. 2014) och för yrkesverksamma (figur 4). Tack vare metoderna och verktygen ovan är samlingen nu fullt tillgänglig och sedan 2009 har bilderna använts i flera projekt inom och utanför institutet. QGIS funktioner och insticksmoduler gjorde det möjligt att utveckla verktyg och rutiner som förbättrar både hanteringen och användningen av flygbildsarkivet.

![Cirkeldiagram över olika intresseområden där flygbildsrutor användes 2013](./images/italy_turin4.jpg){.align-left}
## Referenser
- Godone D., Garbarino M., Sibona E., Garnero G., Godone F. (2014) "Progressive fragmentation of a traditional Mediterranean landscape by hazelnut plantations: The impact of CAP over time in the Langhe region (NW Italy)", Land use policy, ISSN: 0264-8377
- Horning N., Koy K., Ersts P. (2009) "eVis (v1.1.0) User\'s Guide. American Museum of Natural History, Center for Biodiversity and Conservation" Available from <http://biodiversityinformatics.amnh.org/>

## Länkar
- Flygbildsarkivets webbplats: <http://www.irpi.to.cnr.it/index_en.php?page=aerofototeca_en>

## Författare
![Danilo Godone](./images/italy_turinaut1.jpg){.align-left height="120px"}

Danilo Godone har ett postdoktoralt stipendium vid universitetet i Turin och studerar geomatikens bidrag till övervakning av jordskred, glaciärer och naturkatastrofer i allmänhet. Han tillhör NATRISK – Research Centre on Natural Risks in Mountain and Hilly Environments vid samma universitet. Han arbetar också som fristående konsult inom dessa områden.

![Franco Godone](./images/italy_turinaut2.jpg){.align-left width="120px"}

Franco Godone är sedan 1972 specialiserad tekniker vid forskningsinstitutet för geohydrologiskt skydd i Turin (IRPI-CNR). Han arbetar med topografiska och flygfotogrammetriska mätningar och dataanalys i alpregionerna.
