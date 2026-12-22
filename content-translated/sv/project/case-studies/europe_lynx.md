---
HasBanner: false
archived: true
date: 2015-02-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/europe_lynx1.png
title: Analys av lodjurens livsmiljö i södra Karpaterna
type: case-study

---
{{<content-start >}}
# Analys av lodjurens livsmiljö i södra Karpaterna
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 februari 2015</span>
</p>

En fallstudie som främjar studenters grundläggande förståelse av modellering av vilda djurs livsmiljöer med hjälp av öppna data.
## Introduktion
En grupp skogsvetarstudenter vid University for Sustainable Development Eberswalde (HNEE) fick för första gången i uppgift att modellera med GIS och gick igenom litteratur om den europeiska lodjursartens (*Lynx lynx*) livsmiljöer och beteende. I kursmodulen ”Applied GIS in Natural Resource Management” upptäckte studenterna under ledning av professor Mund snabbt ämnets komplexitet, särskilt arternas förmåga att anpassa sig till förändringar i miljön. Eftersom få studier om lodjurets livsmiljö på den rumänska sidan fanns publicerade på engelska fortsatte vi projektet med enbart fritt tillgängliga dataset och program med öppen källkod. Målet var att bygga upp begreppsliga kunskaper om modellering av livsmiljöer, stärka färdigheterna i vanligt använda QGIS-verktyg och skapa en **grundläggande expertmodell**.
## Metodik
Alla insamlade data bearbetades i QGIS 2.6 och 2.8, projicerades till ETRS89 / ETRS-LAEA och lagrades enligt INSPIRE-direktivet för att uppfylla EU:s standarder. Ett övergripande **diskret viktindex** definierades och tillämpades på alla indata.

<figure>
<img src="../images/europe_lynx1.png" alt="europe_lynx1.png" />
<figcaption>Figur 1: Arbetsflöde – expertmodell för lodjurets livsmiljö</figcaption>
</figure>


**Beskrivning av arbetsflödet**
- Intresseområde \[steg I–II\]: Utifrån utvalda nationalparksområden och en buffert på 10 kilometer skapades en minsta omslutande rektangel \[α\] som klipptes mot konturen av floden Donau enligt Corine Land Cover 2006. Ytterligare klippverktyg \[β\] tillämpades på alla övriga data som ett inledande förberedelsesteg (figur 2).
- Modell för marktäckets lämplighet \[steg IX\]: \[γ\] Indata III och IV omvandlades till shape-filer med den inbyggda funktionen #Polygonize. Data från Corine Land Cover (2006) omklassificerades med fältkalkylatorn för att gruppera markanvändningsklasser och tilldela dem respektive indexvärde. Motsvarande bearbetning gjordes för Hansens skogsdata (2000), där endast områden med minst 75 % täckning extraherades. Delmodell IX skapades med funktionerna #Merge Shapes för att kombinera III och IV samt #Rasterize.

*Obs! Marktäckeklasserna grupperades efter möjlig förekomst av lodjur och mänsklig aktivitet. Trots att skogsuppgifterna är äldre togs de med för att visa förbättring av livsmiljön och som ett allmänt exempel på hur rumsliga dataset kan sammanfogas.*
- Modell för livsmiljöns lämplighet \[steg X\]: \[δ\] Ett höjdrelaterat lämplighetsindex togs fram från AsterDEM 2.0 \[VI\] och integrerades tillsammans med ett befolkningstäthetsindex \[V\] i den slutliga modellen med #Raster calculator (figur 3).

```
    Cover Suitability Model * Population Density Index * Elevation Suitability Index
```
*Obs! Att betrakta skog med minst 75 % täckning som mest lämplig och använda höjddata för att sänka indexvärdena ovanför den antagna trädgränsen bygger på livsmiljön för hjortdjur, lodjurets främsta byten.*
- Modell för jägares möjliga tillgänglighet \[steg XI\]: Med #Terrain analysis \[ε\] togs ett lutningslager fram från höjdmodellen och kombinerades \[η\] med ett lager för avstånd till vägar. Det senare skapades genom att bearbeta rastrerade vägdata från OSM med #Proximity och tilldela indexvärden med #Reclassify grid values.

```
                          Slopelayer
    Road distance * ( 1 + ----------- )
                             100
```
- Modellen för bevarandevärde \[steg XII\]: Resultatet av rasterkalkylatorns funktion (figur 4)

```
    (Habitat Suitability Model * Hunter Accessibility Model)
    --------------------------------------------------------
                           2
```
*Obs! Modellen för jägares tillgänglighet ska visa hur sannolikheten för att jägare når området minskar med ökat avstånd till vägar och brantare terräng.*

<figure>
<img src="../images/europe_lynx2.png" alt="europe_lynx2.png" />
<figcaption>Figur 2, 3 och 4</figcaption>
</figure>


## Slutsats
Slutresultatet (figur 3) gav en rimlig första analys av potentiella livsmiljöer. Viktigare var att grundläggande modellering visade sig vara enklare än vi först trodde. Genom att lägga till en delmodell för jägares tillgänglighet kunde vi föra in ytterligare en dimension i riskbedömningen av livsmiljön. Den kan infogas i det befintliga scenariot och användas för att bedöma skyddsbehov vid exempelvis infrastrukturutveckling. Vissa avgörande uppgifter, som skogens struktur där lämpligheten är högst, går dock inte att härleda ur tillgängliga data. Med artens komplexa beteende i åtanke måste resultatet ses som grundläggande och ofullständigt. Ytterligare faktorer som ännu inte ingår är dödlighet på vägar, terrängens ojämnhet och bytesdjurens detaljerade förekomst.

Utöver att QGIS är fritt och har öppen källkod har programmet utvecklats mycket de senaste åren. Vi har mycket goda erfarenheter av den integrerade verktygslådan, som gör det möjligt även för ovana användare att använda olika GRASS- och SAGA-verktyg. Vi stötte inte på några kompatibilitetsproblem trots täta versionsbyten, och avsaknaden av administrativa begränsningar är en stor fördel när man arbetar fritt med dataset. Vi ser fram emot fortsatta förbättringar, särskilt av den integrerade modellbyggaren.
## Referenser
- Kaczensky, P., Chapron, G.,von Avrx, M., Huber, D., Andrén, H. & Linnell, J. (December 2012): Status, management and distribution of large carnivores in Europe. Document European Commission.
- Schadt, S., Revilla, E., Wiegand, T., Knauer, F., Kaczensky, P., Breitenmoser, U., Bufka, L., Cerveny, J., Koubek, P., Huber, T., Stanisa, C. & Trepl, L. (2002): Assessing the suitability of central European landscapes for the reintroduction of Eurasian lynx. Article Journal of Applied Ecology.
- Salvatori, V. (2004): Conservation areas for large carnivores in the Carpathian Mountains. Doktorsavhandling.
- Podgórski, T., Schmidt, K., Kowalczyk, R. & Gulczyñska, A. (2008): Microhabitat selection by Eurasian lynx and its implications for species conservation. Acta Theriologica 53: 97--110.
- Boutros, D. (mars 2002): Characterization and assessment of suitability of Eurasian lynx (Lynx lynx) den sites. KORA Report nr 12e, examensarbete.

### Författare
Angela Dichte, Luca Ehrminger, Silvana Garcia Travesi Reyes, Tobias Hoppe och David Winger går fjärde terminen på kandidatprogrammet International Forest Ecosystem Management, medan Anne Gnilke studerar tyskt skogsbruk. Henri Hiltunen är utbytesstudent från Mikkeli University of Applied Sciences i Finland. Professor Mund har undervisat i GIS och fjärranalys vid HNE Eberswalde sedan 2010 och gav projektet vägledning och tekniskt stöd.

Kontakta Luca.Ehrminger(at)hnee.de, David.Winger(at)hnee.de eller professor Jan-Peter Mund på Jan-Peter.Mund(at)hnee.de för mer information.

{{<content-end >}}
