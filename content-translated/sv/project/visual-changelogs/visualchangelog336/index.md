---
HasBanner: false
draft: false
releaseDate: '2024-02-23'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.36
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.36{#changelog336 }
![](images/projects/fc93f461b927dd4960936f3391cf00321f9552cc.png)

Utgivningsdatum: 2024-02-23

QGIS-projektet fortsätter att utveckla geospatial teknik med öppen källkod, vilket utgåvan QGIS 3.36 visar. Nya funktioner och förbättringar hjälper användare att fatta ännu bättre rumsliga beslut. Dessutom införs en ny inbyggd dataleverantör för datakällor med OGC SensorThings API.

Om utgåvans namn: Kommunfullmäktige i Windsor och Maidenhead var bland de första lokala myndigheterna i Storbritannien som gick över till QGIS, redan med version 1.8 år 2010/11. Där startade Simon Miles och Matt Travis den brittiska QGIS-användargruppen, som också höll sitt allra första möte där. Windsor och Maidenhead bidrog ekonomiskt till många QGIS-insticksmoduler och var bronssponsor.

Bland de nya funktionerna finns ett filmläge i tidskontrollen som underlättar skapandet av animerade kartor. Utgåvan ger också nya funktioner för karttips i Desktop och Server samt förbättringar av 3D-funktionerna, så att användarna kan arbeta med avancerade datatyper som nät, punktmoln och 3D-kakel.

För en snabb överblick över alla nya funktioner kan du se [videon med höjdpunkterna på YouTube](https://www.youtube.com/watch?v=WS9W1fo9Aso).

[![](https://img.youtube.com/vi/WS9W1fo9Aso/0.jpg)](https://www.youtube.com/watch?v=WS9W1fo9Aso)

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell stödmedlem i projektet finns mer information på vår [sida för stödmedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över våra nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.
## Bakåtinkompatibla ändringar
### Funktion: OTB-leverantören för bearbetning har tagits bort
**På grund av bristande löpande underhåll har vi beslutat att ta bort Orfeo ToolBox (OTB) som bearbetningsleverantör från QGIS. Användare, insticksmoduler och skript som kräver funktionen behöver anpassas.**

Vi uppmuntrar intresserade medlemmar i QGIS-gemenskapen att skapa en externt underhållen insticksmodul som återställer OTB-stödet.
## Tid
### Funktion: Filmläge för tidskontrollen
Tidskontrollen har fått ett nytt filmläge för att skapa animerade filmer av kartor. Till skillnad från de andra lägena filtrerar filmläget inga data efter tid.

I filmläget kan användaren ange filmens totala antal bildrutor. Animationen går sedan fram bildruta för bildruta och uppdaterar kartinställningarnas aktuella bildruta och uttrycksvariabeln @frame\_number vid varje steg. Användaren kan använda animerade symboler eller ändra symboliseringen med variabeln för att skapa dynamiska, animerade kartor.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Användargränssnitt
### Funktion: Anpassade lageregenskaper bland kartlagrets egenskaper
Anpassade egenskaper för kartlager visas nu på informationsfliken i lageregenskaperna, så att användaren enkelt kan se ytterligare metadata och egenskaper som är knutna till lagren.

![](images/entries/393384efc22e1add7f41288a80b6e4bbd681b68d.webp)

Funktionen utvecklades av [Jorge Alexandre Delesderrier da Silva](https://github.com/jadsilva)
### Funktion: Enklare sparande av projekt och bilder
I 3.36 har QGIS blivit lite smartare på att spara projekt och bilder. Projekttypen (.qgz, .qgs) eller bildformatet (.png, .jpg, .tif med flera) avgörs nu som standard av filändelsen som användaren skriver i sparadialogrutan. Det går snabbare att byta format eftersom formatet inte behöver anges i förväg i listrutan!

![bild](images/entries/6585d31ab7870351c8b58c9bec57e36df50f3018.webp)

Funktionen utvecklades av [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
## Symbolik
### Funktion: Styr bildhöjden för rasterfyllningens symbollager
En ny inställning för symboltypen rasterfyllning låter användaren styra fyllningsmönstrets bredd och höjd oberoende av varandra. Tidigare var inställningarna kopplade. Nu går det att sträcka rasterfyllningar horisontellt eller vertikalt, vilket ger större frihet när egna symboler skapas.

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Ny symbollagertyp, \"Fylld linje\"
En ny linjesymboltyp för fyllda linjer har lagts till. Precis som den äldre typen Filled marker för markörsymboler kan den återge linjer med **valfri** fyllningssymbol i QGIS. Linjer kan därmed fyllas med toningar, linjeskraffering, rasterfyllningar och mycket mer!

![](images/entries/5117e44fbe7ec55216b8fd1242c2721a78032dc0.gif)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Mesh
### Funktion: Etiketter för nätlager
I 3.36 har stöd för etiketter lagts till för nätlager. Etiketter kan placeras på nätets hörn eller ytor och använda alla avancerade formaterings- och utseendeinställningar för vektoretiketter. Inställningarna finns i dialogrutan för lageregenskaper och i panelen för lagerstilar. Etiketter kan också aktiveras och inaktiveras via lagerpanelens snabbmeny.

![](images/entries/42674b6a42180aa567bf76ec53db917e191f4595.webp)

Funktionen finansierades av Göteborgs Stad

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## 3D-funktioner
### Funktion: Datadefinierad färg för enkel 3D-linjeåtergivning
Det går nu att ange en dynamisk, datadefinierad färg för 3D-linjer som återges med alternativet \"Render as simple 3D lines\". Det är särskilt användbart för att visa linjeobjekt i 3D, till exempel underjordiska ledningar i olika färger efter klassificering.

![](images/entries/609eca4c0ebaa0b4dbf12d0dc4f4fae3fab5dc29.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrat Phong-material och belysning
Phong-skuggaren är standardmaterialet för vektorobjekt i QGIS 3D-vyer. I 3.36 har hanteringen av omgivningsljus och glans förbättrats. Samma skuggning används nu oavsett geometrityp (punkter, linjer eller polygoner) och om datadefinierade symbolfärger används. Materialet blir mer förutsägbart och enklare att konfigurera i 3D-vyer.

För att förenkla inställningen av tilltalande material har nya reglage lagts till för styrkan hos omgivande, diffus och speglande belysning.

![](images/entries/267232fa32fc1510a5c27c0364451699c1f415a1.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Fysikbaserat material med metalliskhet och råhet
För ännu bättre 3D-kartor finns ett nytt material för fysikbaserad återgivning (PBR). Användaren anger ytans grundfärg samt hur metallisk och rå den ska se ut. Materialet är enkelt att konfigurera och väntas bli standard i en framtida QGIS-version.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Ange 3D-scenens utbredning på 2D-kartor
En genvägsåtgärd i 3D-kartans verktygsfält låter användaren snabbt rita en utbredningsgräns för scenen på en 2D-karta.

![](images/entries/41d95a9ad7be81ca3c8dd95a47674b356d625f1b.gif)

Funktionen finansierades av Natural Resources Canada

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Punktmoln
### Funktion: Åsidosätt storleken för punktmolnsklasser
I QGIS 3.36 kan standardstorleken för punkter i diskreta kategorier åsidosättas i både 2D- och 3D-vyer.

En ny kolumn, \"Size\", har lagts till i kategoriernas kontroll. Den visas tom när kategorin ärver standardstorleken, men användaren kan ange en storlek numeriskt. Värdet 0 återställer lagrets standardstorlek för kategorin.

Via snabbmenyn går det också att ange punktstorleken för flera markerade kategorier samtidigt.

![](images/entries/1be03fcdc04fd2f382222b9de4c41a8528090b0d.webp)

Funktionen finansierades av Natural Resources Canada

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Återge punktmoln som en yta i 2D-kartor
Ett nytt alternativ för punktmolnens 2D-stilar, \"Render as a Surface (Triangulate)\", har lagts till.

När alternativet är aktiverat utför QGIS en Delaunay-triangulering i den aktuella kartvyn och återger lagret som fyllda trianglar i stället för enskilda punkter. Varje punkts färg bevaras och interpoleras inom varje triangel.

Den nya funktionen stöder också global kartskuggning. Då bevaras punkternas höjd och en rasteriserad version av trianglarna med interpolerade höjder kan användas i höjdkartan.

När \"Render as a surface\" är aktiverat ignoreras ritarordningen och alla indatapunkter deltar i trianguleringen.

Det finns också ett alternativ för att filtrera bort stora trianglar utifrån den längsta triangelkanten. Det gör dataluckor synliga. 2D-renderingen filtrerar endast efter trianglarnas horisontella längd.

Se [pullbegäran](https://github.com/qgis/QGIS/pull/55332) på GitHub för exempel på den nya funktionen i olika lägen och sammanhang.

![](images/entries/cc7d5061c43b895106162fc314cbd6712ee8256c.webp)

Funktionen finansierades av National Resources Canada

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Snabbare rendering av punktmoln genom cachning av avkodade datablock
QGIS kan nu rendera punktmoln snabbare genom att lagra redan avkodade noder i en cache.

Optimeringen undviker att samma noder dekomprimeras flera gånger vid panorering eller zoomning, särskilt för komprimerade datakällor som LAZ-filer.

(En cache med fast storlek på 200 MB delas av alla punktmolnslager och kartytor, inklusive 2D, 3D och profildiagram.)

Funktionen finansierades av Natural Resources Canada

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Bevara metadata vid COPC-konvertering
Verktyget Untwine, som konverterar punktmoln till COPC-format i QGIS, har uppdaterats till version 1.3. Uppdateringen innehåller rättningar och mindre förbättringar. Vid konvertering till COPC bevaras nu följande metadata från LAS/LAZ-filer:
- Global kodning
- Skapandetid (år och dag)
- XYZ-förskjutning

Funktionen finansierades av Natural Resources Canada

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Bättre hantering av klassificeringsflaggor
LAS/LAZ-filer kan innehålla fyra flaggor för varje punkt: synthetic, key-point, withheld och overlap. I äldre QGIS-versioner visades de tillsammans som ett enda värde i `ClassificationFlags`. Det har varit opraktiskt när användaren behöver en enskild flagga för filtrering eller visualisering.

I version 3.36 har detta gjorts om så att flaggorna finns som separata attribut för både visualisering, exempelvis med klassificeringsrenderaren, och filtrering i uttryck. Det äldre attributet `ClassificationFlags` har därför tagits bort.

Funktionen finansierades av National Resources Canada

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Uttryck
### Funktion: Alias för minimum och maximum i aggregeringar
Nya argumentalias för uttryckens aggregeringsfunktioner gör att \"minimum\" och \"maximum\" kan användas i stället för \"min\" och \"max\".

![](images/entries/7f06f7f34b8a3fb756e8a982bb734d0439eadbdd.webp)

Funktionen utvecklades av [Harrissou Sant-anna](https://github.com/DelazJ)
### Funktion: Variabeln @counter för array\_foreach
Uttrycksfunktionen `array_foreach` har fått en ny variabel, \"@counter\". Den gör det bland annat möjligt att kombinera värden från flera arrayfält.

Exempel:

`array_foreach( "field_1", @element || ' ' || "field_2"[@counter] )`

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
### Funktion: Förbättrad infogning av uttryck
För att göra QGIS 3.36 mer lättanvänt har beteendet för \"Insert/Edit Expression\" ändrats. Nu gäller följande:
- Om text är markerad inom ett uttryck, det vill säga mellan \[% och %\], markerar uttrycksredigeraren hela uttrycket
- Om ingen text är markerad och pekaren är i ett uttryck markeras hela uttrycket
- Annars öppnas uttrycksredigeraren med den befintliga markeringen.

En ny knapp, \"Insert/Edit Expression\", har också lagts till på fliken Karttips i vektorlagrets egenskaper.

Det nya beteendet för uttrycksredigering gäller även etiketter i utskriftslayouter, titlar, upphovsrättsdekorationer och annoteringsobjekt.

![](images/entries/47a92c468b14da4ef7fc15ad131e52bb3ee4e477.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Datahantering
### Funktion: Växla markering i fönstret för att ordna kolumner
En knapp för att växla markering har lagts till i dialogrutan Ordna kolumner. Den underlättar hanteringen av dataset med många fält.

Den nya knappen för att växla markering, liksom knapparna Avmarkera och Markera alla, visas bara när ett lager har fler än 5 fält.

![](images/entries/d42005a9561cdc035cfa20f034b7a33fc9829522.gif)

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)
## Bearbetning
### Funktion: Flaggan `--skip-loading-plugins` för qgis_process
Kommandoradsverktyget `qgis_process` har fått det nya argumentet `--skip-loading-plugins`. Det kan ge snabbare körning för kommandon som `qgis_process plugins`, som nu kan lista installerade insticksmoduler **utan** att läsa in dem.

Funktionen finansierades av [Research Institute for Nature and Forest (INBO)](http://www.inbo.be/en)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Klicka för att öppna utdatasökvägar i bearbetningsloggar
I bearbetningsloggen i 3.36 går det nu att klicka på utdatasökvägar, exempelvis för filer, mappar eller HTML-utdata. Då öppnas den aktuella mappen direkt och den skapade filen markeras!

![](images/entries/52699edf93f7fb8710fe715ccc5482ac2f299c9c.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmer för vektortäckningar
QGIS 3.36 innehåller flera nya verktyg för vektortäckningslager. Vektortäckningar är polygonlager där objekten förväntas gränsa till varandra utan överlappningar eller luckor, till exempel administrativa gränslager. De nya bearbetningsalgoritmerna omfattar följande verktyg:
- **Validate coverage**: Algoritmen analyserar en täckning och hittar platser där kanterna inte sammanfaller exakt.
- **Simplify coverage**: Algoritmen förenklar täckningens kanter enligt Visvalingam–Whyatt och bevarar en giltig täckning. Inga kanter korsar eller vidrör då varandra efter förenklingen
- **Dissolve coverage**: Algoritmen förenar polygoner från ett täckningslager på ett sätt som är starkt optimerat jämfört med de vanliga verktygen för sammansmältning.

De nya verktygen bygger på funktioner i geometribiblioteket GEOS. Vi tackar dem som underhåller GEOS för att de gjort arbetet möjligt!

![](images/entries/c9fa268bf003676d082860bdc8f8bfe53bee66d8.webp)

<div class="col-lg-8 col-md-offset-1">

</div>

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrad algoritm för export av lager till DXF
Flera nya parametrar har lagts till i algoritmen \"Export Layers to DXF\" för att motsvara funktionen utanför bearbetningsramverket:
- En utbredningsparameter för att filtrera vilka objekt som exporteras
- En karttemaparameter för att åsidosätta lagrens symbolisering vid export

Flera brister i algoritmen har också rättats, bland annat att lager där inga objekt exporterades hoppades över.

![](images/entries/c151ba5e35152faf79d23401181bf21da3f46bca.webp)

Funktionen finansierades av [QGIS Swiss User Group (QGIS-CH)](https://www.qgis.ch/)

Funktionen utvecklades av [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
### Funktion: Snabbare start för GRASS-leverantören
Den interna implementationen av GRASS-leverantören för bearbetning har gjorts om, vilket förkortar insticksmodulens starttid, särskilt i Windows. Det gynnar framför allt användare av `qgis_process`, som får märkbart snabbare körningar.

Funktionen finansierades av [Research Institute for Nature and Forest (INBO)](http://www.inbo.be/en)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Snabbare start för qgis_process
I 3.36 har starten av kommandot `qgis_process` blivit betydligt snabbare. Optimeringarna i QGIS omfattar bland annat att ramverken för autentisering och stilbibliotek läses in först när de behövs. Logiken för att flytta användarinställningar mellan QGIS-versioner har också gjorts om för att undvika onödigt arbete.

Tillsammans har förbättringarna minskat starttiden för `qgis_process` från flera sekunder till mindre än en sekund!

Funktionen finansierades av [Research Institute for Nature and Forest (INBO)](http://www.inbo.be/en)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Program- och projektalternativ
### Funktion: Alternativet \"localhost\" för OAuth2-omdirigeringar
Vissa OAuth2-leverantörer, till exempel Microsoft SharePoint, kräver särskilda omdirigeringsvärdar av säkerhetsskäl. De kanske inte godtar standardadressen \"http://127.0.0.1\", utan tillåter endast \"https://127.0.0.1\" eller \"http://localhost\".

För att stödja dessa leverantörer utan att behöva konfigurera HTTPS finns nu ett alternativ för att använda \"localhost\" som omdirigeringsvärd för OAuth2-autentisering.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Välj överföringshastighet för sensorer med seriell port
I 3.36 går det att anpassa anslutningshastigheten för sensorer med seriell port. Tidigare var den fast på 9 600 baud, vilket begränsade stödet för sensorer som kräver 4 800 baud, exempelvis vissa NMEA-sensorer. Med justerbar baudhastighet stöds fler sensortyper.

![](images/entries/5c594b33da01255f2c3b2b126ee2221ff484fc6f.webp)

Funktionen utvecklades av [Jorge Tornero](https://github.com/jtornero)
## Bläddrare
### Funktion: Öppna lager i datakällhanteraren från QGIS webbläsarpanel
QGIS-webbläsarens snabbmeny har fått alternativet \"Open with Datasource Manager...\". Det finns för lager som använder OGR-leverantören, inklusive GPKG-källor, GDAL-leverantören för rasterlager och SpatiaLite-lager. När alternativet aktiveras öppnas en dialogruta på fliken Datakälla i lageregenskaperna. Relevanta fält är redan ifyllda så att lagret kan öppnas direkt i QGIS. Det ger fler möjligheter att ange filöppningsalternativ direkt från webbläsaren.

Funktionen omfattar metoden `ConfigureFromUri` för Python- och C++-API:erna. Metoden låter komponenter för källval öppna och konfigurera datakällhanteraren direkt från en datakälle-URI. Det möjliggör mer avancerad datainläsning, exempelvis i insticksmoduler och verktyget för att ändra datakälla.

![](images/entries/b4ae363066776c62fe90d2dd926089f7a764d37f.gif)

Funktionen finansierades av NOAA

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Dataleverantörer
### Funktion: Dataleverantör för SensorThings
I version 3.36 har en ny inbyggd dataleverantör för datakällor med OGC SensorThings API införts.

[SensorThings API](https://docs.ogc.org/is/15-078r6/15-078r6.html) är en OGC-specifikation för sensorer inom sakernas internet och kompletterar befintliga kommunikationsprotokoll inom IoT.

Funktionen har utvecklats enligt [QEP 257](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/257) och ger nya paneler i QGIS webbläsare, datakällhanteraren och källfliken i lageregenskaperna där användaren kan konfigurera anslutningar till SensorThings-källor.

Inläsningen av SensorThings-datakällor har optimerats för att göra det enkelt att läsa in data i QGIS-projekt. Fler funktioner och förbättringar för åtkomst till SensorThings-källor planeras i QGIS 3.38!

![](images/entries/3802b455a5bdad53b1c7b8e9a7877b3c5988106f.webp)

Funktionen finansierades av [BRGM](https://www.brgm.fr/en), franska PEPR OneWater – Eau Bien Commun ([https://www.onewater.fr/en](https://www.onewater.fr/en), ANR-22-PEXO-0009 inom Future Program France 2030) och [Water4All Partnership](https://www.water4all-partnership.eu/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för WFS-dokument med komplexa objektscheman
WFS-leverantören har utökats med stöd för komplexa objektscheman. Egenskaper hos komplexa WFS-typer exponeras som JSON-innehåll som konverterats från de ursprungliga XML-representationerna.

Mer information finns i [QGIS förbättringsförslag](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/277).

![](images/entries/587b31f23c77cdbd1589932f716759d3c2d3c015.webp)

Funktionen finansierades av [QGIS user group Germany](https://qgis.de/)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
## QGIS Server
### Funktion: WMS GetMap i PDF-format
QGIS Server stöder nu svar i PDF-format på GetMap-begäranden.

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Flik för QGIS Server-egenskaper för vektorrutlager
Dialogrutan för vektorrutlagrens egenskaper har nu ett avsnitt för att redigera QGIS Server-inställningar för lagret, exempelvis kortnamn, sammanfattning och andra metadata.

![](images/entries/4dd2ce2af31695f8e917b037c7dfcaaa798dd575.webp)

Funktionen utvecklades av [Sandro Mani](https://github.com/manisandro)
### Funktion: JSON-regel för GetLegendGraphics
En ny parameter, `SHOWRULEDETAILS`, för WMS-tjänster lägger till ett **rule**-element i teckenförklaringsposten. Regeln beskriver filteruttrycket för respektive lager vid en `GetLegendGraphic`-begäran med JSON-format.

Exempelvis ger begäran:

`text GET /?SERVICE=WMS&VERSION=1.30&REQUEST=GetLegendGraphic&LAYERS=layer1&FORMAT=application/json&SHOWRULEDETAILS=1`

Begäran returnerar följande JSON-svar, som innehåller fältet `rule` när det är relevant:

`json `

Funktionen finansierades av Kristianstad

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Lägg till karttips för rasterlager i GetFeatureInfo
Stöd för karttips har lagts till i GetFeatureInfo-svar för rasterlager när parametern `WITH_MAPTIP=TRUE` används. Det motsvarar det befintliga beteendet för vektorlager.

I detta sammanhang innehåller variabeln `layer_cursor_point` positionen för GetFeatureInfo, så att karttips som fungerar i QGIS Desktop också fungerar med QGIS Servers GetFeatureInfo.

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
### Funktion: WMS-parameter för att begära enbart karttips i HTML-svar med objektinformation
Den befintliga WMS-leverantörsparametern `WITH_MAPTIP` har fått det nya värdet `HTML_FI_ONLY_MAPTIP`.

När värdet anges innehåller HTML-svaret med objektinformation bara karttipset. Det ger full kontroll över HTML-svaret, exempelvis via den inbyggda karttipsredigeraren med förhandsvisning.

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
### Funktion: Alternativ för att utelämna attributet \"name\" för grupper i WMS GetCapabilities
En ny projektinställning, **Skip name attribute for groups**, har lagts till. Den är avstängd som standard. När den aktiveras utelämnas gruppnamn från GetCapabilities-svaret på en WMS-begäran. Det undviker dubbla namn när ett lager och en grupp har samma namn, samtidigt som gruppelementet bevaras och QGIS Servers funktioner bättre följer OGC:s WMS-specifikation.

Till exempel:

`text <Layer queryable="1"> <Name>layer_name</Name> <--- this will be skipped when option is enabled <Title>Human readable name</Title>`

Funktionen utvecklades av [Tomas Straupis](https://github.com/tomass)
## Insticksmoduler
### Funktion: Använd aktivt lager vid import av vektordata med DB Manager
När vektordata importeras med den inbyggda insticksmodulen DB Manager väljs nu det aktiva lagret automatiskt i listrutan \"Input\" när det är möjligt. Listan innehåller alla vektordata i lagerträdet. Det underlättar särskilt arbetet med stora och komplexa projekt!

![](images/entries/1c69e30e80b5ef71d5dec8a3c6b4854f191f22cc.webp)

Funktionen utvecklades av [Patrice Pineault](https://github.com/TurboGraphxBeige)
## Programmerbarhet
### Funktion: Gör 3D-vyer tillgängliga i PyQGIS
Det går nu att skapa, lista och stänga 3D-vyer från Python, precis som för motsvarande 2D-vyer.

Flera programklasser har omarbetats för att stödja följande `iface`-metoder:
- `createNewMapCanvas3D`: skapar en namngiven 3D-vy
- `closeMapCanvas3D`: stänger en 3D-vy efter namn
- `mapCanvases3D`: listar befintliga 3D-vyer i projektet

Exempel:

\`\`\`
> > > iface.createNewMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] iface.closeMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] \`\`\`
> > 
> 

Funktionen finansierades av Natural Resources Canada

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Optimerade metoder för att konvertera GeoJSON-geometrier till QgsGeometry
Nya, starkt optimerade metoder kan skapa geometrier (QgsGeometry) direkt från råa JSON-objekt. Då behövs ingen konvertering via ett annat biblioteks geometristrukturer. Metoderna är tillgängliga genom det nya API-anropet `QgsJsonUtils.geometryFromGeoJson`.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Insticksmoduler kan nu använda Qt WebEngine-klasser
I äldre QGIS-versioner hindrade en inkompatibilitet mellan moderna Qt WebEngine-klasser och QGIS 3D-ramverk insticksmoduler från att använda WebEngine-widgetar. De äldre Qt WebKit-widgetarna var mycket begränsade, långsamma och saknade stöd för många grundläggande moderna JavaScript-funktioner.

I 3.36 har initieringen av QGIS 3D gjorts om för att undanröja inkompatibiliteten. Skript och insticksmoduler kan nu använda Qt WebEngine-klasser utan problem!

Funktionen finansierades av <https://qgis.org>

Funktionen utvecklades av QGIS.org
### Funktion: Stöd för vertikala och sammansatta koordinatreferenssystem i KRS-widgetar
Som en del av QGIS pågående bidragsprojekt för hantering av vertikala KRS (se [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267)) kan alla koordinatreferenssystemväljare i QGIS nu begränsas till vertikala eller sammansatta KRS. Insticksmoduler och skript kan därmed erbjuda användaren vertikala KRS för användning i QgsCoordinateTransform-objekt vid vertikala transformationer.

Se QgsCoordinateReferenceSystemProxyModel.Filter för tillgängliga filteralternativ för KRS i dessa widgetar.

Funktionen finansierades av [QGIS.org](https://qgis.org)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Python-stöd i Qt6-byggen
Qt 5.15 är fortfarande den rekommenderade versionen för att kompilera QGIS, men arbetet med fullständigt stöd för Qt 6-byggen har kommit långt. Det behövs för moderna skrivbordskrav, exempelvis full kompatibilitet med Wayland-baserade Linux-miljöer och optimerade byggen för Apple silicon.

QGIS 3.36 stöder Python och PyQGIS-biblioteket i byggen med Qt 6. Det är ett viktigt steg mot fullständigt stöd för Qt 6!

Funktionen finansierades av [QGIS.org](https://qgis.org)
### Funktion: Lägg till meshMenu i QGIS-gränssnittet
`meshMenu` har lagts till i `iface` så att skript och insticksmoduler enkelt kan utöka menyn för nätlager.

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/)
### Funktion: Metoden onProjectReady för serverns filterinsticksmoduler
Den nya metoden `onProjectReady` anropas när `QgsProject`-instansen är redo för en serverbegäran och innan kärntjänsternas huvudlogik körs.

Metoden `onRequestReady` anropas när `QgsRequestHandler` är redo och har fyllts med parametrar, men innan `QgsProject`-instansen är redo.

Med `onProjectReady` går det att utföra åtgärder på projektnivå, exempelvis lägga till variabler eller kontrollera vektorlagerkategorier.

Funktionen finansierades av 3Liz

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
### Funktion: Lägg till metoder för approximativa jämförelser
QGIS geometriklasser har fått metoderna `fuzzyEquals` och `fuzzyDistanceEquals`. De jämför geometriska objekt med tolerans för små avvikelser och förbättrar precisionen i likhets- och avståndsberäkningar. De är särskilt användbara när exakta träffar är omöjliga eller onödiga.

\`\`\`python epsilon = 0.001 geom1 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.001, 0.001)) geom2 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.002, 0.002))

self.assertNotEqual(geom1, geom2) \# epsilon = 1e-8 here

self.assertTrue(geom1.fuzzyEqual(geom2, epsilon)) self.assertFalse(geom1.fuzzyDistanceEqual(geom2, epsilon)) \`\`\`

Funktionen finansierades av [QGIS.ORG (genom GRANT)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/)
### Funktion: Metoder för uppmätta linjer
I QGIS 3.36 har metoden `measuredLine` införts i `Qgs(Multi)LineString`. Metoden bygger på PostGIS-koden bakom ST\_AddMeasure.

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/)
## Viktiga rättningar
### Funktion: Felrättningar av Alessandro Pasotti (itOpen / qcooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server WMS ger fel rutgräns | [#55747](https://github.com/qgis/QGIS/issues/55747) | Fungerar för mig (inväntar återkoppling) |  |
| SLD: Programmet låser sig när SLD sparas med linjemönster vars orientering är större än 90 | [#55920](https://github.com/qgis/QGIS/issues/55920) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| SLD-sparandet ignorerar inställningen för export av polygonfyllningar som PNG-rutor | [#55921](https://github.com/qgis/QGIS/issues/55921) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| Kontrollen för nedbrytning fungerar inte när det överordnade fältets kompletteringsalternativ är aktiverat | [#55922](https://github.com/qgis/QGIS/issues/55922) | [PR #55940](https://github.com/qgis/QGIS/pull/55940) | [PR #55951](https://github.com/qgis/QGIS/pull/55951) |
| Krasch när fältkalkylatorn öppnas | [#55898](https://github.com/qgis/QGIS/issues/55898) | Återkoppling |  |
| Regression för skyddad WMS i 3.28/3.34? Tjänsten läses inte in men fungerar i äldre QGIS-versioner och andra WMS-klienter. | [#55984](https://github.com/qgis/QGIS/issues/55984) | Fungerar för mig |  |
| [QGIS Server][WMS] getLegend – rasterlagrens värden visas inte i teckenförklaringen | [#55651](https://github.com/qgis/QGIS/issues/55651) | [PR #56026](https://github.com/qgis/QGIS/pull/56026) | [PR #56257](https://github.com/qgis/QGIS/pull/56257) |
| Layoutens attributtabellsram med \"allow url to be read as HTML format\" ger inte förväntade hyperlänkar när PDF skapas via en \"GetPrint\"-begäran till QGIS Server | [#52370](https://github.com/qgis/QGIS/issues/52370) | Inget fel |  |
| WMS-leverantören: Fel vid beräkning av utbredning när ett WMTS-lager från QGIS Server läggs till | [#47349](https://github.com/qgis/QGIS/issues/47349) | Fungerar för mig |  |
| Rasterkalkylatorn i rastermenyn: Lagernamn som skapas i farten ger problem | [#55890](https://github.com/qgis/QGIS/issues/55890) | [PR #56067](https://github.com/qgis/QGIS/pull/56067) | Att göra |
| När en PostGIS-tabell eller ett schema expanderas i QGIS webbläsarpanel granskas alla tabeller i schemat långsamt | [#56069](https://github.com/qgis/QGIS/issues/56069) | [PR #56090](https://github.com/qgis/QGIS/pull/56090) | [PR #56385](https://github.com/qgis/QGIS/pull/56385) |
| Regression för skyddad WMS i 3.28/3.34? Tjänsten läses inte in men fungerar i äldre QGIS-versioner | [#55984](https://github.com/qgis/QGIS/issues/55984) | Omvandlades till en funktionsbegäran efter felsökning |  |
| QGIS kraschar vid digitalisering med snappning | [#53956](https://github.com/qgis/QGIS/issues/53956) | [PR #56131](https://github.com/qgis/QGIS/pull/56131) | [PR #56204](https://github.com/qgis/QGIS/pull/56204) |
| Storleksenheterna för ellipssymboler försvinner när dialogrutan stängs | [#56236](https://github.com/qgis/QGIS/issues/56236) | [PR #56237](https://github.com/qgis/QGIS/pull/56237) | [PR #56248](https://github.com/qgis/QGIS/pull/56248) |
| QgsFields betraktas som lika trots olika QgsEditorWidgetSetup | [#55873](https://github.com/qgis/QGIS/issues/55873) | [PR #56264](https://github.com/qgis/QGIS/pull/56264) | [PR #56272](https://github.com/qgis/QGIS/pull/56272) |
| Uttryck med radbrytning och citattecken i flerradskommentar ger syntaxfel | [#55518](https://github.com/qgis/QGIS/issues/55518) | [PR #56315](https://github.com/qgis/QGIS/pull/56315) | [PR #56339](https://github.com/qgis/QGIS/pull/56339) |
| Radbrytning och text försvinner i HTML-etikett | [#55532](https://github.com/qgis/QGIS/issues/55532) | [PR #56334](https://github.com/qgis/QGIS/pull/56334) | Nej (riskabelt) |
| PostgreSQL-raster: Glesa rastervärden visas inte korrekt | [#55784](https://github.com/qgis/QGIS/issues/55784) | [PR #56363](https://github.com/qgis/QGIS/pull/56363) | Misslyckades med ett orelaterat fel |
| VACUUM via QGIS webbläsarpanel visar felmeddelanden utan identifierare | [#56377](https://github.com/qgis/QGIS/issues/56377) | [PR #56380](https://github.com/qgis/QGIS/pull/56380) | Att göra |
| SHP: Rätta ett orapporterat problem med det rumsliga indexet | inte rapporterat | [PR #56366](https://github.com/qgis/QGIS/pull/56366) | [PR #56399](https://github.com/qgis/QGIS/pull/56399) |
| WFS-underlagret saknas när FeatureType läggs till från QGIS webbläsarpanel | [#56403](https://github.com/qgis/QGIS/issues/56403) | [PR #56404](https://github.com/qgis/QGIS/pull/56404) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Sortera WFS-lager stigande som standard (inte fallande) | [#55693](https://github.com/qgis/QGIS/issues/55693) | [PR #55947](https://github.com/qgis/QGIS/pull/55947) | [PR #55953](https://github.com/qgis/QGIS/pull/55953) |
| Kontrollen Värderelation med filteruttryck får QGIS att krascha i redigeringsläge | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55948](https://github.com/qgis/QGIS/pull/55948) | [PR #55952](https://github.com/qgis/QGIS/pull/55952) |
| Låsning eller krasch vid försök att dra och släppa flera lager i GPKG | [#29510](https://github.com/qgis/QGIS/issues/29510) | [PR #55950](https://github.com/qgis/QGIS/pull/55950) | Att göra |
| Krasch vid inläsning av KML | [#55963](https://github.com/qgis/QGIS/issues/55963) | [GDAL PR 9131](https://github.com/OSGeo/gdal/pull/9131) | [GDAL PR 9204](https://github.com/OSGeo/gdal/pull/9204) |
| Kontrollen Värderelation med filteruttryck får QGIS att krascha i redigeringsläge | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55980](https://github.com/qgis/QGIS/pull/55980) | [PR #55986](https://github.com/qgis/QGIS/pull/55986) |
| QGIS kraschar när flyttverktyget är aktivt och ett annat lager än ett vektorlager är markerat | [#55492](https://github.com/qgis/QGIS/issues/55492) | [PR #55981](https://github.com/qgis/QGIS/pull/55981) | [PR #55985](https://github.com/qgis/QGIS/pull/55985) |
| Avslutande snedstreck tas bort från filtersträngar utan meddelande | [#55975](https://github.com/qgis/QGIS/issues/55975) | [PR #55988](https://github.com/qgis/QGIS/pull/55988) | [PR #55993](https://github.com/qgis/QGIS/pull/55993) |
| Punkter i vektorlager importeras eller visas inte från MySQL-datakällan | [#55463](https://github.com/qgis/QGIS/issues/55463) | [GDAL PR 9152](https://github.com/OSGeo/gdal/pull/9152) | [GDAL PR 9180](https://github.com/OSGeo/gdal/pull/9180) |
| OAPIF: QGIS låser sig när ett lager med många brytpunkter läggs till | [#56059](https://github.com/qgis/QGIS/issues/56059) | [PR #56066](https://github.com/qgis/QGIS/pull/56066) | [PR #56095](https://github.com/qgis/QGIS/pull/56095) |
| [PostgreSQL-leverantör] Lägg till saknad skyddande av specialtecken i namnrymden i SQL-begäranden | inte rapporterat | [PR #56173](https://github.com/qgis/QGIS/pull/56173) | [PR #56186](https://github.com/qgis/QGIS/pull/56186) |
| Export av objekt till GPKG bevarar inte fältdomäner, vilket Konvertera format gör | [#56184](https://github.com/qgis/QGIS/issues/56184) | [PR #56209](https://github.com/qgis/QGIS/pull/56209) | Inte lämpligt |
| QGIS kraschar efter anslutning till en GeoPackage | [#56203](https://github.com/qgis/QGIS/issues/56203) | [PR #56210](https://github.com/qgis/QGIS/pull/56210) | [PR #56214](https://github.com/qgis/QGIS/pull/56214) |
| Fånga möjliga QgsCsException på flera ställen och förbättra dokumentationen för qgscoordinatetransform.h | inte rapporterat | [PR #56212](https://github.com/qgis/QGIS/pull/56212) | [PR #56244](https://github.com/qgis/QGIS/pull/56244) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Oracle-databasanslutningen listar tabellen flera gånger | [#55961](https://github.com/qgis/QGIS/issues/55961) | Att göra |  |
| Skillnad i booleska värden mellan uttrycksredigeraren och lageregenskaperna | [#55923](https://github.com/qgis/QGIS/issues/55923) | [PR #56369](https://github.com/qgis/QGIS/pull/56369) | Nej |
| TypeVectorAnyGeometry i en parameter med flera indata filtrerar inte bort icke-rumsliga lager | [#55636](https://github.com/qgis/QGIS/issues/55636) | [PR #56453](https://github.com/qgis/QGIS/pull/56453) | [PR #56459](https://github.com/qgis/QGIS/pull/56459) |
| Ta bort uttrycksutvärdering i layoutens teckenförklaringskomponent | [#53442](https://github.com/qgis/QGIS/issues/53442) | [PR #56372](https://github.com/qgis/QGIS/pull/56372) | Nej |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Rasterbandens beskrivningar visas två gånger | [#55156](https://github.com/qgis/QGIS/issues/55156) | [PR #55971](https://github.com/qgis/QGIS/pull/55971) |  |
| Bad_alloc vid användning av Kontur: Enkel linje med anpassning av streckmönstret till linjelängden | [#45432](https://github.com/qgis/QGIS/issues/45432) | [PR #55969](https://github.com/qgis/QGIS/pull/55969) | [PR #55991](https://github.com/qgis/QGIS/pull/55991) |
| DBManager använder en föråldrad konstruktor för QgsCoordinateReferenceSystem | [#54916](https://github.com/qgis/QGIS/issues/54916) | [PR #55968](https://github.com/qgis/QGIS/pull/55968) |  |
| Enhetlig användning av lösenordsfält i autentiseringsredigerarna | Inte rapporterat | [PR #55970](https://github.com/qgis/QGIS/pull/55970) |  |
| [Datadefinierad hjälpreda] Symbolförhandsvisningen uppdateras inte när kryssrutan \"Apply transform curve\" är avmarkerad | [#24961](https://github.com/qgis/QGIS/issues/24961) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Dialogrutorna för datadefinierad hjälpreda använder fel versalisering i rubrikerna | [#26925](https://github.com/qgis/QGIS/issues/26925) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Identifieringsverktyget visar inte ellipsoidenheterna när \"Map units\" är valt | [#26995](https://github.com/qgis/QGIS/issues/26995) | [PR #56003](https://github.com/qgis/QGIS/pull/56003) |  |
| (API) Användning av None i QgsMeshRendererScalarSettings ger Pythonproblem | [#51033](https://github.com/qgis/QGIS/issues/51033) | [PR #55999](https://github.com/qgis/QGIS/pull/55999) |  |
| Krasch eller låsning vid Voronoi-analys med stora mängder indata | [#37263](https://github.com/qgis/QGIS/issues/37263) | Fungerar för mig (rättat i QEP #217) |  |
| Fliken för rasterattributtabeller i panelen för lagerstilar bör inte alltid fyllas med knappar | [#55501](https://github.com/qgis/QGIS/issues/55501) | Fungerar för mig |  |
| Listan över fördefinierade skalor i 2D-kartvyn uppdateras inte | [#51327](https://github.com/qgis/QGIS/issues/51327) | Fungerar för mig |  |
| Datadefinierad hjälpreda: Kontrollen blir ogiltig när dialogrutan stängs utan att ett uttryck anges | [#24665](https://github.com/qgis/QGIS/issues/24665) | Fungerar för mig |  |
| Gör punktlagrens beteende enhetligt för algoritmer som extraherar eller filtrerar brytpunkter | [#33502](https://github.com/qgis/QGIS/issues/33502) | [PR #55996](https://github.com/qgis/QGIS/pull/55996) |  |
| Bildexporten kapas vid 32 768 pixlar | [#41045](https://github.com/qgis/QGIS/issues/41045) | [PR #56054](https://github.com/qgis/QGIS/pull/56054) |  |
| Hjälpredan för datadefinierade färger visar felaktigt ”custom ramp” i stället för färgrampens rätta namn | [#48889](https://github.com/qgis/QGIS/issues/48889) | [PR #56057](https://github.com/qgis/QGIS/pull/56057) |  |
| Projektets fördefinierade skalor åsidosätter inte globala skalor i etiketter och kontroller för 2D-kartvyer | [#51326](https://github.com/qgis/QGIS/issues/51326) | [PR #55998](https://github.com/qgis/QGIS/pull/55998) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av Alexander Bruy
### Funktion: Felrättningar av Loïc Bartoletti (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Välj efter plats – en punkt som fästs längs en linjesträng markeras bara med predikatet ”Disjoint” | [#53826](https://github.com/qgis/QGIS/issues/53826) | Inget fel (problem med tolerans och fästning) |  |
| [Topologikontroll] Tillåt kontroll av lösa ändpunkter på ett andra lager | [#52881](https://github.com/qgis/QGIS/issues/52881) | Inget fel. Markerat som funktionsbegäran |  |
| DWG-importverktyget: Standardstil för polylinjelager – tjock symbol används när fältet \"width\" är NULL | [#55512](https://github.com/qgis/QGIS/issues/55512) | [PR #56187](https://github.com/qgis/QGIS/pull/56187) | [PR #56228](https://github.com/qgis/QGIS/pull/56228) |
| Slumpmässiga punkter i polygoner – krasch | [#55445](https://github.com/qgis/QGIS/issues/55445) | Kan inte återskapa felet |  |
| Felaktig validering av sluten QgsLineString | [#54022](https://github.com/qgis/QGIS/issues/54022) | [PR #56130](https://github.com/qgis/QGIS/pull/56130) | [PR #56229](https://github.com/qgis/QGIS/pull/56229) |
| TIN: Aktivera fromWkb/fromWkt | inte rapporterat | [PR #56071](https://github.com/qgis/QGIS/pull/56071) | Nej |
| [OGC] Polygon: Rätta ringarnas ordning | inte rapporterat | [PR #55306](https://github.com/qgis/QGIS/pull/55306) | Nej |
| Det går inte att lägga till lager med M-geometrier (mått) från PostGIS | [#55223](https://github.com/qgis/QGIS/issues/55223) | [PR #56199](https://github.com/qgis/QGIS/pull/56199) | [PR #56211](https://github.com/qgis/QGIS/pull/56211) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| [3D] Inaktivera höjdbindning när höjdanknytningen är absolut | inte rapporterat | [PR #56154](https://github.com/qgis/QGIS/pull/56154) | [PR #56198](https://github.com/qgis/QGIS/pull/56198) |
| Felaktig typkonvertering av en textbaserad primärnyckel vid import med DB Manager | [#55856](https://github.com/qgis/QGIS/issues/55856) | [PR #56243](https://github.com/qgis/QGIS/pull/56243) | [PR #56259](https://github.com/qgis/QGIS/pull/56259) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Stefanos Natsis (LutraConsulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| [Bearbetning] Algoritmen ”Points to path” beräknar felaktiga attributvärden | [#55860](https://github.com/qgis/QGIS/issues/55860) | [PR #55917](https://github.com/qgis/QGIS/pull/55917) | [PR #55932](https://github.com/qgis/QGIS/pull/55932) |
| Rätta att gränssnittet låser sig när rasteråtergivaren ändras | inte rapporterat | [PR #56000](https://github.com/qgis/QGIS/pull/56000) | [PR #56077](https://github.com/qgis/QGIS/pull/56077) |
| Problem med storleksändring av fönstret för punktmolnsegenskaper | [#43276](https://github.com/qgis/QGIS/issues/43276) | [PR #55976](https://github.com/qgis/QGIS/pull/55976) | [PR #56253](https://github.com/qgis/QGIS/pull/56253) |
| Dialogfönstren är för höga för vissa skärmar och går därför inte att använda | [#32021](https://github.com/qgis/QGIS/issues/32021) | [PR #55978](https://github.com/qgis/QGIS/pull/55978) |  |
| Punktmolnsåtergivaren behandlar Unsigned8-data som Signed8 | [#55236](https://github.com/qgis/QGIS/issues/55236) | [PR #56159](https://github.com/qgis/QGIS/pull/56159) | [PR #56252](https://github.com/qgis/QGIS/pull/56252) |
| Om ett lager dupliceras genom att hålla ned Ctrl vid dragning går det inte att byta namn på kopian separat | [#28674](https://github.com/qgis/QGIS/issues/28674) | [PR #56188](https://github.com/qgis/QGIS/pull/56188) | [PR #56193](https://github.com/qgis/QGIS/pull/56193) |
| Förhindra att dialogrutan för lageregenskaper öppnas vid dubbelklick på synlighetskryssrutan i lagerpanelen | [#38179](https://github.com/qgis/QGIS/issues/38179) | [PR #56190](https://github.com/qgis/QGIS/pull/56190) | [PR #56231](https://github.com/qgis/QGIS/pull/56231) |
| QGIS kraschar efter vinkel- eller bäringsmätning | [#54773](https://github.com/qgis/QGIS/issues/54773) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Krasch när resultatdialogrutan för ”Measure Bearing” eller ”Measure Angle” stängs | [#46151](https://github.com/qgis/QGIS/issues/46151) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Dialogrutan för vinkelmätning kan visas utanför skärmen | [#56192](https://github.com/qgis/QGIS/issues/56192) | [PR #56205](https://github.com/qgis/QGIS/pull/56205) | [PR #56217](https://github.com/qgis/QGIS/pull/56217) |
| Inläsningen av en fjärrlagrad COPC-fil fastnar vid statistikberäkning och i 3D-vyn | [#55210](https://github.com/qgis/QGIS/issues/55210) | [PR #56265](https://github.com/qgis/QGIS/pull/56265) | [PR #56278](https://github.com/qgis/QGIS/pull/56278) |
| Krasch efter högerklick vid ritning av formanteckningar | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56157](https://github.com/qgis/QGIS/pull/56157) |  |
| Tillåt att geometridelar tas bort från endelade objekt | inte rapporterat | [PR #56279](https://github.com/qgis/QGIS/pull/56279) |  |
| Dialogrutan Inställningar → Alternativ öppnas inte längre på de särskilda sidorna för bearbetning och GPS | [#56381](https://github.com/qgis/QGIS/issues/56381) | [PR #56384](https://github.com/qgis/QGIS/pull/56384) | Endast master |
| 3D-kartvyn följer inte ändringar i punktmolnets klassificeringssymbolisering när klasser markeras eller avmarkeras | [#56109](https://github.com/qgis/QGIS/issues/56109) | [PR #56391](https://github.com/qgis/QGIS/pull/56391) | [PR #56398](https://github.com/qgis/QGIS/pull/56398) |
| Problem med georefereringsverktyget i QGIS 3.28.12 Firenze | [#55167](https://github.com/qgis/QGIS/issues/55167) | Inget fel |  |
| Det går inte att öppna en LAS-fil med mycket liten X/Y/Z-skala | [#49317](https://github.com/qgis/QGIS/issues/49317) | Rättat i ett beroende |  |
| Inget felmeddelande visas när indexering med Untwine kraschar | [#48307](https://github.com/qgis/QGIS/issues/48307) | [Untwine PR #159](https://github.com/hobuinc/untwine/pull/159) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (LutraConsulting)](https://lutraconsulting.co.uk/)
### Funktion: Felrättningar av Mathieu Pellerin
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Texten i meddelandefältet om en ny version syns dåligt med temat Night mapping | [#56091](https://github.com/qgis/QGIS/issues/56091) | [PR #56455](https://github.com/qgis/QGIS/pull/56455) | [PR #56469](https://github.com/qgis/QGIS/pull/56469) |
| Rubrikernas text i databashanteraren syns dåligt med temat Night Mapping | [#56105](https://github.com/qgis/QGIS/issues/56105) | [PR #56448](https://github.com/qgis/QGIS/pull/56448) | [PR #56474](https://github.com/qgis/QGIS/pull/56474) |
| Krasch efter högerklick vid ritning av formanteckningar | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56447](https://github.com/qgis/QGIS/pull/56447) | [PR #56470](https://github.com/qgis/QGIS/pull/56470) |
| Listrutan för tolkning vid val av WMS-källa anger fel index när tolkningssträngen är tom | [#56418](https://github.com/qgis/QGIS/pull/56418#issuecomment-1954156134) | [PR #56441](https://github.com/qgis/QGIS/pull/56441) | [PR #56473](https://github.com/qgis/QGIS/pull/56473) |
| QGIS: Fäst geometrier till lager – inte alla punkter fästs | [#56424](https://github.com/qgis/QGIS/issues/56424) | [PR #56426](https://github.com/qgis/QGIS/pull/56426) | [PR #56449](https://github.com/qgis/QGIS/pull/56449) |
| Det går inte att ta bort brytpunkter när attributtabellen är dockad | [#56262](https://github.com/qgis/QGIS/issues/56262) | [PR #56423](https://github.com/qgis/QGIS/pull/56423) | [PR #56439](https://github.com/qgis/QGIS/pull/56439) |
| Lägg till verktygstips som saknas för stilkategorin \"Custom Properties\" | [#56362](https://github.com/qgis/QGIS/issues/56362) | [PR #56421](https://github.com/qgis/QGIS/pull/56421) | [PR #56440](https://github.com/qgis/QGIS/pull/56440) |
| Se till att hög DPI-skalningsfaktor beaktas när kartytan sparas som bild eller PDF | inte rapporterat | [PR #56400](https://github.com/qgis/QGIS/pull/56400) |  |
| MBTiles-lager är giltiga trots att datasetet saknas | inte rapporterat | [PR #56296](https://github.com/qgis/QGIS/pull/56296) | [PR #56298](https://github.com/qgis/QGIS/pull/56298) |
| Kontrollresultatet för begränsningar skiljer sig ibland mellan formulärvyn och attributtabellvyn | [#55390](https://github.com/qgis/QGIS/issues/55390) | [PR #56287](https://github.com/qgis/QGIS/pull/56287) | [PR #56318](https://github.com/qgis/QGIS/pull/56318) |
| Begränsningar fungerar inte korrekt i intervallkontrollen när ett fält visas två gånger i ett formulär | [#55607](https://github.com/qgis/QGIS/issues/55607) | [PR #56163](https://github.com/qgis/QGIS/pull/56163) | [PR #56254](https://github.com/qgis/QGIS/pull/56254) |
| Åsidosättning av stil i DXF-karttema följs inte | inte rapporterat | [PR #56162](https://github.com/qgis/QGIS/pull/56162) | [PR #56164](https://github.com/qgis/QGIS/pull/56164) |
| Rutservrar visas alltid oskarpt | [#55644](https://github.com/qgis/QGIS/issues/55644) | [PR #56047](https://github.com/qgis/QGIS/pull/56047) | [PR #56088](https://github.com/qgis/QGIS/pull/56088) |
| Oskarpa layouter i v3.32.2, inte efter v3.28.2 | [#54579](https://github.com/qgis/QGIS/issues/54579) | [PR #56085](https://github.com/qgis/QGIS/pull/56085) | [PR #56101](https://github.com/qgis/QGIS/pull/56101) |
| QGIS-logotypen är pixlig i dialogrutan för användarprofilval på skärmar med hög DPI | inte rapporterat | [PR #56053](https://github.com/qgis/QGIS/pull/56053) | [PR #56065](https://github.com/qgis/QGIS/pull/56065) |
| Översiktspanelen återges pixligt på skärmar med hög DPI | inte rapporterat | [PR #56050](https://github.com/qgis/QGIS/pull/56050) | [PR #56087](https://github.com/qgis/QGIS/pull/56087) |
| Problem med välkomstskärmen på skärmar med hög DPI | inte rapporterat | [PR #56048](https://github.com/qgis/QGIS/pull/56048) | [PR #56084](https://github.com/qgis/QGIS/pull/56084) |
| Sammanfoga vektorlager lägger även till DBF-filer när Lägg till katalog används | [#56010](https://github.com/qgis/QGIS/issues/56010) | [PR #56020](https://github.com/qgis/QGIS/pull/56020) | [PR #56056](https://github.com/qgis/QGIS/pull/56056) |
| Kompositionsrelationer: Endast den första relationen beaktas | [#55892](https://github.com/qgis/QGIS/issues/55892) | [PR #55944](https://github.com/qgis/QGIS/pull/55944) | [PR #56038](https://github.com/qgis/QGIS/pull/56038) |
| qgis_process ger fel med 'native:dissolve' när SEPARATE_DISJOINT=true och OUTPUT är en uttryckligen angiven fil | [#55587](https://github.com/qgis/QGIS/issues/55587) | [PR #55966](https://github.com/qgis/QGIS/pull/55966) | [PR #55982](https://github.com/qgis/QGIS/pull/55982) |
| Knappen ”Delete Selected” fungerar inte korrekt i ett lager utan geometri | [#55618](https://github.com/qgis/QGIS/issues/55618) | [PR #55965](https://github.com/qgis/QGIS/pull/55965) | [PR #56006](https://github.com/qgis/QGIS/pull/56006) |
| Formulär baserade på UI-filer med listrutor fungerar inte längre i QGIS 3.34 | [#55621](https://github.com/qgis/QGIS/issues/55621) | [PR #55964](https://github.com/qgis/QGIS/pull/55964) | [PR #55987](https://github.com/qgis/QGIS/pull/55987) |
| Det går inte att ändra lagring eller grupp för spatiala bokmärken med dra och släpp | [#55819](https://github.com/qgis/QGIS/issues/55819) | [PR #55957](https://github.com/qgis/QGIS/pull/55957) |  |
| Utskriftslayout: Pekaren hoppar när cellstorleken i en fast tabell ändras | [#50257](https://github.com/qgis/QGIS/issues/50257) | [PR #55941](https://github.com/qgis/QGIS/pull/55941) | [PR #55992](https://github.com/qgis/QGIS/pull/55992) |
| Dialogrutan för lageregenskaper måste stängas innan ett nyskapat fält visas i attributformuläret | [#26350](https://github.com/qgis/QGIS/issues/26350) | [PR #55938](https://github.com/qgis/QGIS/pull/55938) | För riskabelt |
| Stil för delvis markerade kryssrutor saknas i andra teman än standardtemat | inte rapporterat | [PR #56290](https://github.com/qgis/QGIS/pull/56290) | [PR #56306](https://github.com/qgis/QGIS/pull/56306) |
| Det går inte att läsa MBTiles från sökvägar med flerbytetecken | [#56023](https://github.com/qgis/QGIS/issues/56023) | [PR #56462](https://github.com/qgis/QGIS/pull/56462) |  |
| [Datakällhanteraren] Det går inte längre att lägga till en lokal rasterkatalog med XYZ-rutor som lager | [#56371](https://github.com/qgis/QGIS/issues/56371) | [PR #56418](https://github.com/qgis/QGIS/pull/56418) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av Mathieu Pellerin
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Rätta trasiga koordinattransformationer i Qt 6-byggen | inte rapporterat | [PR #55914](https://github.com/qgis/QGIS/pull/55914) | [PR #55935](https://github.com/qgis/QGIS/pull/55935) |
| Rätta krasch i QgsRasterPipe när roller tas bort | inte rapporterat | [PR #55955](https://github.com/qgis/QGIS/pull/55955) | [PR #56008](https://github.com/qgis/QGIS/pull/56008) |
| Rätta knapparna för datadefinierad åsidosättning i textformatwidgeten när inget lager är kopplat | inte rapporterat | [PR #55989](https://github.com/qgis/QGIS/pull/55989) | Ej tillämpligt |
| Undvik användning av Pygments i metasökning | inte rapporterat | [PR #56160](https://github.com/qgis/QGIS/pull/56160) | Ej tillämpligt |
| Filter som tillämpas på ett duplicerat AFS-lager tillämpas felaktigt även på originallagret | inte rapporterat | [PR #56195](https://github.com/qgis/QGIS/pull/56195) | [PR #56221](https://github.com/qgis/QGIS/pull/56221) |
| [Bearbetning] Försök inte tolka avståndswidgetens värde som KRS | inte rapporterat | [PR #56292](https://github.com/qgis/QGIS/pull/56292) | [PR #56297](https://github.com/qgis/QGIS/pull/56297) |
| [3dtiles] Hoppa över helt genomskinliga primitiver | [#55579](https://github.com/qgis/QGIS/issues/55579) | [PR #56303](https://github.com/qgis/QGIS/pull/56303) | [PR #56323](https://github.com/qgis/QGIS/pull/56323) |
| Rätta beräkningen av strängstatistik när null-värden förekommer | inte rapporterat | [PR #56305](https://github.com/qgis/QGIS/pull/56305) | [PR #56322](https://github.com/qgis/QGIS/pull/56322) |
| Använd inte den felaktiga metoden QgsCoordinateReferenceSystem::createFromSrsId för virtuella punktmoln | inte rapporterat | [PR #56325](https://github.com/qgis/QGIS/pull/56325) | [PR #56333](https://github.com/qgis/QGIS/pull/56333) |
| Gör intervalltypen för datum- och tidsstatistik enhetlig mellan Qt-versioner | inte rapporterat | [PR #56355](https://github.com/qgis/QGIS/pull/56355) | [PR #56437](https://github.com/qgis/QGIS/pull/56437) |
| Rätta krasch i QgsStringUtils::truncateMiddleOfString i Qt 6 | inte rapporterat | [PR #56356](https://github.com/qgis/QGIS/pull/56356) | Ej tillämpligt |
| Rätta hanteringen av typsnittsfamilj från HTML i Qt 6-byggen | inte rapporterat | [PR #56358](https://github.com/qgis/QGIS/pull/56358) | [PR #56436](https://github.com/qgis/QGIS/pull/56436) |
| Uttryckskontext saknas i uttrycksbyggaren för batchbearbetning | [#56132](https://github.com/qgis/QGIS/issues/56132) | [PR #56411](https://github.com/qgis/QGIS/pull/56411) | [PR #56435](https://github.com/qgis/QGIS/pull/56435) |
| Rätta kraschen som uppstår när dialogrutan för vektoregenskaper tillämpas | inte rapporterat | [PR #56412](https://github.com/qgis/QGIS/pull/56412) | Ej tillämpligt |
| Beräkna inte alltid lagrens utbredningar när lager sparas | inte rapporterat | [PR #56433](https://github.com/qgis/QGIS/pull/56433) | [PR #56444](https://github.com/qgis/QGIS/pull/56444) |
| Beräkna inte hela lagrets utbredning i onödan när lager klonas | inte rapporterat | [PR #56434](https://github.com/qgis/QGIS/pull/56434) | Ej tillämpligt |
| Rätta att insticksmoduler som körs inte startas om efter uppgradering | [#56277](https://github.com/qgis/QGIS/issues/56277) | [PR #56443](https://github.com/qgis/QGIS/pull/56443) | [PR #56475](https://github.com/qgis/QGIS/pull/56475) |
| Återskapa primärnycklar för utdata från Dela linjer efter längd | [#56486](https://github.com/qgis/QGIS/issues/56486) | [PR #56490](https://github.com/qgis/QGIS/pull/56490) | [PR #56494](https://github.com/qgis/QGIS/pull/56494) |
| Rätta sparande av ” och \ till ArcGIS REST-källor | [#55946](https://github.com/qgis/QGIS/issues/55946) | [PR #56492](https://github.com/qgis/QGIS/pull/56492) |  |
| Hundratals rättningar för PyQGIS-kompatibilitet med Qt 6 | Ej tillämpligt |  |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Felrättningar av Martin Dobias (LutraConsulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| 3D-kakeldata utan texturer skuggas inte korrekt | [#55752](https://github.com/qgis/QGIS/issues/55752) | [PR #56185](https://github.com/qgis/QGIS/pull/56185) | Ej tillämpligt |
| Krasch när en 3D-vy skapas | [#53941](https://github.com/qgis/QGIS/issues/53941) | [PR #56320](https://github.com/qgis/QGIS/pull/56320) | [PR #56330](https://github.com/qgis/QGIS/pull/56330) |
| Rätta dödläge vid hantering av fjärrlagrade COPC-filer i 3D-vyer | inte rapporterat | [PR #56388](https://github.com/qgis/QGIS/pull/56388) | [PR #56419](https://github.com/qgis/QGIS/pull/56419) |
| Rätta kraschen i punktmolnsrenderaren när förhandsvisningens rithanterare städas | inte rapporterat | [PR #56409](https://github.com/qgis/QGIS/pull/56409) | Ej tillämpligt |
| Rätta dödläge med lokala COPC-filer vid 2D-rendering | inte rapporterat | [PR #56432](https://github.com/qgis/QGIS/pull/56432) | [PR #56458](https://github.com/qgis/QGIS/pull/56458) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av Martin Dobias (LutraConsulting)

{{<content-end >}}
