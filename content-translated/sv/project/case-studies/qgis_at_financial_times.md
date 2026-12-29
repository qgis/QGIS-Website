---
HasBanner: false
archived: false
date: 2016-04-01
draft: false
featured: true
section: projekt
sidebar: true
thumbnail: images/ft_europe_migration_balkan-route.png
title: Användning av QGIS i Financial Times grafikteam
type: case-study

---
{{<content-start >}}
# Användning av QGIS i Financial Times grafikteam
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 april 2016</span>
</p>

## Intervju med Steven Bernard (redaktör för interaktiv design)
Steven är redaktör för interaktiv design på Financial Times. Du hittar honom på [Twitter](https://twitter.com/sdbernard). Han publicerar också användbara [instruktionsvideor på YouTube](https://t.co/6aTE6G8h0T) om vissa kartografiska uppgifter i QGIS.

**QGIS**: Steven, vad heter teamet du arbetar i på FT? Kan du berätta lite om vad ert team gör?

**Steve**: Vårt team är mitt i en omställning. Vi har en ny redaktör för datavisualisering, Alan Smith OBE, tidigare vid ONS, som förändrar arbetssättet och skapar ett gemensamt grafikteam. Traditionellt hade vi ett team för webbgrafik och ett för tryckt grafik. Tryckteamet ansvarade för tidningens grafik och för att göra webbversioner av den. Mitt team ansvarade för innehåll enbart för webben och arbetade nära de interaktiva producenterna och utvecklarna med att utforma interaktiv grafik.

Det nya teamet ger mycket större möjligheter att dela kompetens mellan de olika medierna.

Alan har infört ett gemensamt digitalt arbetsflöde för teamet, bland annat genom att använda D3.js för att bredda möjligheterna att skapa grafik och minska tiden det tar.

![](../images/ft_europe_migration_balkan-route.png)

*Exempel: Migrationsströmmar. Rutten genom västra Balkan.*

**QGIS**: Hur många kollegor har du i teamet?

**Steven**: Med alla formgivare, utvecklare, producenter och statistiker är vi 24 personer i teamet.

**QGIS**: Vilken är din roll i teamet?

**Steven**: Vi är en tvärvetenskaplig avdelning, så jag har egentligen ingen särskild roll. Jag tar bland annat fram responsiv design för interaktiv grafik och utvecklar gränssnittet för de enklare interaktiva inslagen (till exempel [Inside Isis Inc: Ett oljefats resa](http://ig.ft.com/sites/2015/isis-oil/)). Jag gör också dagligen vanliga nyhetsdiagram och kartor. Under de senaste två åren har jag koncentrerat mig på att utveckla kartografin på FT. QGIS har varit avgörande för hur vi producerar kartor och har tillsammans med andra verktyg som Blender hjälpt mig att bli mer kreativ i kartarbetet.

![](../images/ft_nigeria-migration_animation.gif)

*Exempel: Animation av Doras resa från Nigeria till Sicilien, en av tusentals sådana resor som kvinnor utsatta för människohandel gör varje år.*

**QGIS**: Kan du berätta lite om dig själv? Vad har du för utbildning? Vad gjorde du innan du började i teamet för datavisualisering på FT?

![](../images/ft_gotthard-tunnel.png)

*Exempel: Järnvägs- och vägtunneln genom Sankt Gotthard i de schweiziska Alperna.*

**Steven**: Jag har en traditionell utbildning till vetenskaplig illustratör. Vad är det, undrar du kanske? Det handlar om att göra illustrationer för medicinska tidskrifter, naturhistoriska publikationer och allt där man försöker förmedla information visuellt när ett fotografi inte räcker till. Det kan vara diagram över människans blodomlopp eller illustrationer av hur man behandlar ett benbrott. Tyvärr fanns det inte så stor efterfrågan på sådant arbete när jag lämnade universitetet, och jag hamnade mer eller mindre av en slump på FT. Jag har alltid varit bra på matematik, vilket jag tror är viktigt när man arbetar med datavisualiseringar. Det har också hjälpt mig mycket med programmeringen.

**QGIS**: Hur upptäckte du QGIS?

**Steven**: Jag stötte på QGIS 2013 när vi arbetade med ett [projekt som kartlade etnicitet i Mellanöstern](http://ig.ft.com/features/2013-07-19_middleeast_religion_map/dist/index.html).

Vi använde det för att georeferera kartor som en professor vid Columbia University hade skapat. Till en början tyckte jag att verktyget för att rita och lägga till objekt var riktigt svårt att använda, antagligen för att det skilde sig från allt jag hade använt i Adobe Illustrator under de föregående 17 åren! Jag tyckte också att det var frustrerande att behöva spara två gånger, först när jag hade redigerat shapefilen och sedan för att spara projektet. Det berodde dock bara på att jag var ovan vid programmet. Till slut gjorde det precis vad vi behövde, nämligen skapade shapefiler som vi kunde lägga till på en baskarta från Mapbox.

**QGIS**: Vilken roll har QGIS i ditt vanliga arbete?

**Steven**: QGIS är nu en integrerad del av vårt kartarbete. Jag använder inga andra GIS-verktyg för att skapa våra kartor. Några i teamet använder dock även Map Publisher eftersom de känner sig mer hemma i Adobe Illustrator. Jag skulle säga att 80 procent av våra kartor numera produceras i QGIS.

![](../images/ft_blm-federal-land-map.png)

*Exempel: Offentligt ägd mark i USA.*

**QGIS**: Vilka andra verktyg använder du utöver QGIS och hur kombinerar du dem?

**Steven**: Om det bara är en enkel lägeskarta görs 95 procent av arbetet i QGIS och den sista finputsningen i Adobe Illustrator.

Om jag gör en reliefkarta är processen mycket mer komplicerad. Jag hämtar höjdmodellfiler (DEM) från NASA Earth Explorer och öppnar dem i QGIS för att beskära dem till rätt storlek. Sedan tar jag in den beskurna höjdmodellen i Blender för att skapa en 3D-rendering. Om jag använder ett satellitbildslager ovanpå terrängskuggningen laddar jag också ned en Blue Marble-bild från NASA och tar in den i Blender. Den exporterade renderingen från Blender förs sedan tillbaka till QGIS för att användas som bakgrundslager. Vid behov kan jag justera den i Photoshop först.

För responsiva kartor som i [artikeln om IS och oljan](http://ig.ft.com/sites/2015/isis-oil/) använde jag alla verktygen ovan, men i det sista steget använder jag ett skript med öppen källkod för Adobe Illustrator som utvecklats av Archie Tse på New York Times. Det gör att jag kan skapa responsiva versioner av kartorna som fungerar på alla enheter.

Ett annat användbart verktyg är Google My Maps, där reportrar världen över kan markera platser på en karta. Sedan kan vi ladda ned markeringarna som en KMZ-fil och importera dem direkt till QGIS.

Det sista verktyget jag använder är Adobe After Effects. På senare tid har jag börjat animera kartorna för att ta med användaren på en resa, som i den senaste serien Land Rush.
- [Land Rush Etiopien](https://ig.ft.com/sites/land-rush-investment/ethiopia/)
- [Land Rush Myanmar](https://ig.ft.com/sites/land-rush-investment/myanmar/)
- [Land Rush Indonesien](https://ig.ft.com/sites/land-rush-investment/indonesia/)

**QGIS**: Använder du andra spatiala verktyg eller GIS-program utöver QGIS, och i så fall vilka?

**Steven**: För mig är det QGIS som gäller, men som jag nämnde använder några av mina kollegor också Map Publisher.

![](../images/ft_isis-air-strikes_febupdate.png)

*Exempel: Anfall mot Syrien i februari 2016.*

**QGIS**: Kan du beskriva styrkorna och svagheterna med QGIS för de uppgifter du behöver utföra?

**Steven**: När jag först använde QGIS såg jag det som ett specialverktyg, lämpat enbart för vissa uppgifter. Jag såg det verkligen inte som ett produktionsverktyg. I slutet av 2014 gick två av mina kollegor en QGIS-kurs som hölls av Alasdair Rae vid universitetet i Sheffield. Båda var mycket entusiastiska över hur bra QGIS var, så jag bestämde mig för att utvärdera det som ett verktyg för att producera alla våra kartor.

Inom ungefär två veckor var jag övertygad om att det skulle fungera. Det främsta säljargumentet var möjligheten att skapa stilguider för allt, även för hur kartor på gatunivå skulle se ut vid olika zoomnivåer.

Jag har ett system med uppsättningar av Google-kalkylark med kolumner för namn, latitud, longitud, markörikon, teckenvikt, teckenstorlek och om markören ska visas eller inte.

Markörikonen väljs i en rullgardinslista som är kopplad till en VLOOKUP-tabell som fyller i alla uppgifter för markören.

Allt jag behöver göra är alltså att ladda ned CSV-filen, importera den till QGIS och tillämpa en stil, så är kartan till 95 procent klar.

Om jag ska vara helt ärlig kan jag inte komma på några svagheter. Det finns ett par saker jag skulle vilja se eller kunna göra, men jag ser det bara som funktioner som saknas.

![](../images/ft_chinaMigration.png)

*Exempel: Städernas dragningskraft och migration inom Kina.*

**QGIS**: Vilka principer eller funktioner tycker du bäst om i QGIS?

**Steven**: Det finns många funktioner som jag skulle kalla räddare i nöden! Framför allt har QuickOSM och Georeferencer sparat mig så mycket tid. Det är helt avgörande när tidsfristerna är knappa, vilket de brukar vara 90 procent av tiden när man arbetar på en nyhetsredaktion.

![](../images/ft_china_henanGuangdong.png)

*Exempel: Städernas dragningskraft och migration inom Kina. Detaljvyer.*

**QGIS**: Vilka funktioner i QGIS saknar du mest? Har du en lista över funktioner som skulle vara till stor hjälp om de infördes?

**Steven**: Ett par saker jag skulle vilja se i framtida versioner är
...

Stöd för Bézierkurvor. Det skulle vara särskilt användbart tillsammans med Georeferencer. Jag vet att det finns en insticksmodul för splines, men det ger inte samma fullständiga kontroll som en Bézierkurva.

Möjligheten att spara som bild i större format. För närvarande är det enda sättet för mig att skapa ett georefererat utsnitt av en DEM-fil som jag kan ta in i Blender. Storleken är dock begränsad till skärmens storlek. Om jag hade en höjdmodell på 8 000 pixlar inläst i QGIS skulle jag vilja kunna exportera utsnittet i ett större format än min skärm, till exempel för användning i HD-video.

**QGIS**: Om du saknar vissa funktioner i QGIS som skulle hjälpa dig, skulle du överväga att själv förbättra QGIS genom att skriva kod i QGIS-kärnan eller i insticksmoduler i Python? Skulle du överväga att anlita en QGIS-utvecklare för att införa den saknade funktionen? Eller skulle du söka andra verktyg för att fylla behovet?

**Steven**: Jag har definitivt inte de kunskaper som krävs för att skriva koden själv. Jag kan JavaScript ganska bra men skulle ha svårt med Python. Jag skulle gärna anlita en utvecklare för att få funktionerna införda, men tyvärr bestämmer jag inte över några budgetar, så jag använder andra verktyg för att lösa det.

![](../images/ft_us_broadband_internet_subscription.png)

*Exempel: Andelen hushåll med bredbandsabonnemang i USA.*

**QGIS**: Låt oss prata om användarupplevelsen. QGIS-teamet är medvetet om att flera delar av gränssnittet, såsom dialogrutor och paneler, skulle kunna förbättras avsevärt. Var i gränssnittet ser du störst potential för en omarbetning?

**Steven**: Jag tycker att de viktigaste verktygen fungerar bra som de är. När man väl känner till dem är de ganska självklara. En sak som jag däremot tycker är lite frustrerande är att försöka hitta en insticksmodul när det har installerats. De skapar antingen en egen meny (MMQGIS), hamnar under någon av menyerna (Georeferencer) eller skapar en egen ikon (threejs). Det vore praktiskt med ett fönster som visar alla installerade insticksmoduler. Det är heller inget avgörande problem, men det skulle vara enklare än att leta på flera olika ställen.

**QGIS**: Tack för att du tog dig tid och för ditt arbete med att främja och dokumentera arbetsflöden i QGIS!

![](../images/ft_potrait_steve_bernard.jpg)

*Porträtt av Steve Bernard, redaktör för interaktiv design på Financial Times.*

**Steven**: Det var så lite! Jag talar mig nästan varm för QGIS! Därav de [31 videohandledningarna](https://t.co/6aTE6G8h0T). Jag berättar alltid gärna om programmet.

Intervjufrågor av A. Neumann och T. Sutton. April 2016.

{{<content-end >}}
