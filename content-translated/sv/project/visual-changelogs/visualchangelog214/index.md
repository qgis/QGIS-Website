---
HasBanner: false
draft: false
releaseDate: '2016-02-26'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.14
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.14{#changelog214 }
![bild1](images/projects/596e7e353771d2802f065352548e512b8d902d83.png)

Utgivningsdatum: 2016-02-26

Detta är ändringsloggen för nästa utgåva av QGIS, version 2.14 ”Essen”. Essen stod värd för våra utvecklarträffar i oktober 2012 och 2014.

**Långtidsversion**

Det här är en särskild utgåva eftersom den betecknas LTR (långtidsversion). LTR-utgåvor får bakåtporterade felrättningar under **ett år** och har permanent funktionsstopp. Endast felrättningar och mindre uppdateringar tillkommer. Vi diskuterar att förlänga stödtiden till två år, men av tekniska skäl gör vi det tidigast i QGIS 3.2.

Syftet med LTR-versionerna är att ge företag och organisationer en stabil plattform som ändras mer sällan, så att de inte behöver uppdatera användarnas kunskaper, utbildningsmaterial med mera oftare än en gång om året. LTR-versionens framgång beror till stor del på er användare. Vi behöver ert stöd för att finansiera felrättningar. Se också till att era supportavtal anger att fel som rättas på ert uppdrag ska rättas både i LTR-grenen och i den ordinarie utvecklingsgrenen.

Om en LTR-version är viktig för dig kan du överväga att stödja QGIS-projektet direkt eller uppmuntra din kommersiella leverantör att använda LTR som grund för företagets lösning. Då kan alla dra nytta av en stabil plattform som ständigt förbättras. För användare och organisationer som vill ligga i framkant fortsätter de ordinarie utgåvorna var fjärde månad som vanligt.

**Nya funktioner i QGIS 2.14 ”Essen”**

Om du uppgraderar från QGIS 2.8, vår förra LTR-version, hittar du många nya funktioner i denna utgåva. Läs gärna ändringsloggarna för mellanversionerna [2.10](../visualchangelog210/) och [2.12](../visualchangelog212/), som inte var långtidsversioner. QGIS 2.14 innehåller också alla funktioner som publicerades i dessa utgåvor. Observera att 2.14 först kommer till de vanliga paketförråden och inte genast ersätter 2.8 i LTR-förråden. Det sker när 2.16 släpps.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete eller finansierar andra som gör det. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

QGIS får stöd av givare och sponsorer. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell sponsor för projektet kan du läsa mer på [vår sponsorsida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Genom att sponsra QGIS hjälper du oss att finansiera våra utvecklarträffar var sjätte månad, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till alla våra sponsorer!

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten. Om du kan stödja QGIS kan du [![Donera här](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html)

{{<table-of-contents >}}
## Nuvarande sponsorer för QGIS
{{<fund type="changelog" >}}
## Allmänt
### Funktion: Ändrat beteende för funktionen strpos
Beteendet för strpos har ändrats så att utebliven träff nu ger värdet ”0” och ett värde som inte är noll anger en träff på den angivna teckenpositionen. I äldre QGIS-versioner betydde ”-1” att ingen träff hittades, och övriga returvärden angav teckenpositionen minus 1.

Projektfiler från tidigare QGIS-versioner behöver uppdateras för att återspegla ändringen.

![bild47](images/entries/74ddb567a30e840405ca83656e76dd6476d00226.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av Jürgen Fischer
### Funktion: Zooma till objekt med högerklick i attributtabellen
Du kan nu zooma till valfritt objekt direkt från attributtabellen utan att först markera det. Högerklicka och välj att zooma till objektet.

![bild48](images/entries/7a400f577a7d554f309297f8a1af05a61e448a27.png.400x300_q85_crop.webp)
### Funktion: Förbättrad hastighet och minnesanvändning
- **Att spara en uppsättning markerade objekt** från ett stort lager går nu mycket snabbare
- Det går snabbare att uppdatera enbart markerade objekt med **fältkalkylatorn**
- **Snabbare zoomning** till markerade objekt i stora lager
- Mycket snabbare uttrycksfunktion `get_feature` (särskilt när en indexerad kolumn i det refererade lagret används)
- Bearbetningsalgoritmerna `SelectByAttribute` och `ExtractByAttribute` är flera storleksordningar snabbare och kan dra nytta av databasindex som skapats för ett attribut
- Bearbetningsalgoritmen `PointsInPolygon` är många gånger snabbare
- **Filtrering av kategorierna i en kategoriserad renderare**, t.ex. när bara vissa kategorier visas, går mycket snabbare eftersom endast matchande objekt hämtas
- Betydligt minskad **minnesanvändning** när stora vektorlager öppnas

### Funktion: Fler uttrycksvariabler
Vid rendering är nya variabler tillgängliga:
- `@geometry_part_count`: Antal delar i den geometri som renderas (särskilt användbart för flerdelade objekt)
- `@geometry_part_num`: Index för den geometridel som renderas, räknat från 1

Med dessa kan du tillämpa olika stilar på olika delar av flerdelade objekt:
- `@map_extent_width`: Kartans aktuella bredd i kartenheter
- `@map_extent_height`: Kartans aktuella höjd i kartenheter
- `@map_extent_center`: Mittpunkten i den aktuella kartan, i kartenheter

Variabler för operativsystemets miljö har också lagts till:
- `@qgis_os_name`: t.ex. 'Linux', 'Windows' eller 'OSX'
- `@qgis_platform`: t.ex. 'Desktop' eller 'Server'
- `@user_account_name`: den aktuella användarens kontonamn i operativsystemet
- `@user_full_name`: den aktuella användarens namn från operativsystemets konto (om det är tillgängligt)

![bild49](images/entries/b2e29d9df21795416961b8b548f98078386eeecf.png.400x300_q85_crop.webp)

Funktionen finansierades av Andreas Neumann (variablerna för operativsystem och användare)

Funktionen utvecklades av Nyall Dawson och Matthias Kuhn
### Funktion: Bättre kontroll över hur kartelement placeras
I QGIS 2.14 går det att styra placeringen av norrpilar, skalstockar och upphovsrättsmeddelanden på den huvudsakliga kartduken mer exakt. Du kan nu ange positionen i olika enheter, bland annat millimeter, pixlar och procent.

![bild50](images/entries/e2390ce8f4bc93ebf00228e1545b192315d2cb57.png.400x300_q85_crop.webp)
### Funktion: Program för finansierad felrättning
Inför varje utgåva har vi ett program för betald felrättning där vi finansierar utvecklare som rättar så många fel som möjligt. Vi har beslutat att börja redovisa resultaten här.
- Sandro Santilli: [PostGIS-anslutningen låser sig om du trycker på ”Set filter” när data läses in](http://hub.qgis.org/issues/13141)
- Sandro Santilli: [db_manager kan inte läsa in raster från anslutningar utan angivet databasnamn](http://hub.qgis.org/issues/10600)
- Sandro Santilli: [Insticksmodulernas lager fungerar inte korrekt vid rotation](http://hub.qgis.org/issues/11900)
- Sandro Santilli: Krasch i QgsGeomColumnTypeThread när anslutningssökningen stoppas [#14140](http://hub.qgis.org/issues/14140) [#13806](http://hub.qgis.org/issues/13806)
- Sandro Santilli: [Krasch efter massändring av attributvärde i shapefil](http://hub.qgis.org/issues/11422)
- Sandro Santilli: [KMZ får QGIS att krascha (Mac)](http://hub.qgis.org/issues/13865)
- Sandro Santilli: [QGIS 2.8.1 kraschar när FileGDB öppnas (openGDB-drivrutinen)](http://hub.qgis.org/issues/12416)
- Sandro Santilli: [QGIS kraschar när ett hörn tas bort från en flerdelad geometri](http://hub.qgis.org/issues/14188)
- Sandro Santilli: [test -V -R qgis_analyzertest ger ett segmenteringsfel](http://hub.qgis.org/issues/14176)
- Sandro Santilli: [output/bin/qgis_diagramtest ger ett segmenteringsfel](http://hub.qgis.org/issues/14212)
- Sandro Santilli: Överflöde i primärnyckeln vid negativa värden får QGIS att krascha vid redigering [#13958](http://hub.qgis.org/issues/13958) [#14262](http://hub.qgis.org/issues/14262)
- Sandro Santilli: [Testet PyQgsPostgresProvider hänger sig om testdatabasen saknas](http://hub.qgis.org/issues/14269)
- Sandro Santilli: [TestVectorLayerJoinBuffer hänger sig om databasen inte är tillgänglig](http://hub.qgis.org/issues/14308)
- Nyall Dawson: [BLOCKERANDE fel: Krasch när lageregenskaper öppnas för ett vektorlager utan geometri](http://hub.qgis.org/issues/14116)
- Nyall Dawson: Trasig serverbaserad filtrering för OGR-, Oracle- och SpatiaLite-lager
- Nyall Dawson: [BLOCKERANDE: Fel vid digitalisering av polygoner i utvecklingsversionen](http://hub.qgis.org/issues/14117)
- Nyall Dawson: [BLOCKERANDE: Värmekarta med uttryck ger segmenteringsfel](http://hub.qgis.org/issues/14127)
- Nyall Dawson: [BLOCKERANDE: Om ett underlager avmarkeras i kategoriserad symbolik ritas inga objekt](http://hub.qgis.org/issues/14118)
- Nyall Dawson: [HÖG: En flerbandsbild, till exempel Landsat 5, 7 eller 8, kan inte visas i Windows 8](http://hub.qgis.org/issues/13155)
- Nyall Dawson: [BLOCKERANDE: CurvePolygons ritas inte](http://hub.qgis.org/issues/14028)
- Nyall Dawson: [BLOCKERANDE: Verktyget ”Merge Attributes” ändrar inte värden när de skrivs in](http://hub.qgis.org/issues/14146)
- Nyall Dawson: [HÖG: Filtrering av teckenförklaringen efter innehåll fungerar inte när renderaren innehåller dubbla symboler](http://hub.qgis.org/issues/14131)
- Nyall Dawson: Rätta problem vid konvertering till regelbaserad renderare som gör renderaren trasig
- Nyall Dawson: Rätta felet att den kategoriserade renderaren inte sparar ändringar av källsymbolen
- Nyall Dawson: [HÖG: Undvik krasch i rasterkalkylatorn med mycket stora rasterdata](http://hub.qgis.org/issues/13336)
- Nyall Dawson: [HÖG: Variabeln @value för en enkel symbols fyllningsfärg ändras felaktigt i datadefinierade uttryck](http://hub.qgis.org/issues/14148)
- Nyall Dawson: [HÖG: Det går inte att redigera layoutens teckenförklaring när den är filtrerad](http://hub.qgis.org/issues/11459)
- Nyall Dawson: [NORMAL: Inkonsekvent beteende när noder tas bort](http://hub.qgis.org/issues/14168)
- Nyall Dawson: Rätta hanteringen av tidsvärden i attribut
- Nyall Dawson: Rätta ordningen vid tabbnavigering i dialogrutor
- Nyall Dawson: [BLOCKERANDE: Krasch när flera filer läggs till från bläddrarpanelen](http://hub.qgis.org/issues/14223)
- Nyall Dawson: [HÖG: Verktyget för att slå samman markerade objekt skadar data när kolumner är inställda på ”hidden”](http://hub.qgis.org/issues/14235)
- Nyall Dawson: Hantera LongLong-fält korrekt i dialogrutan för sammanslagning av attribut
- Nyall Dawson: Rätta missvisande beräkningsinformation i mätverktygets dialogruta (felaktig för många kombinationer av referenskoordinatsystem och enheter)
- Nyall Dawson: [NORMAL: Maximivärdet för alternativet ”increase size of small diagrams” räcker inte](http://hub.qgis.org/issues/14282)
- Nyall Dawson: [BLOCKERANDE: Arean beräknas fel när OTF är aktiverat](http://hub.qgis.org/issues/13209)
- Nyall Dawson: [NORMAL: Inkonsekventa latitud- och longitudkoordinater i projekt med projicerat koordinatsystem](http://hub.qgis.org/issues/9730)
- Nyall Dawson: NORMAL: Låt fältkalkylatorn beräkna areor och längder i andra enheter än kartenheter [#12939](http://hub.qgis.org/issues/12939) [#2402](http://hub.qgis.org/issues/2402) [#4857](http://hub.qgis.org/issues/4857)
- Nyall Dawson: [NORMAL: Olika inbyggda verktyg beräknar polygonareor inkonsekvent](http://hub.qgis.org/issues/4252)
- Nyall Dawson: [NORMAL: I virtuella fält beräknar funktionen $area alltid värden med ”None/planimetric” som ellipsoid](http://hub.qgis.org/issues/12622)
- Martin Dobias: Rasterlager ritas som skräp
- Martin Dobias: HÖG: Problem med flertrådad rendering och OTF-omprojektion [#11441](http://hub.qgis.org/issues/11441) [#11746](http://hub.qgis.org/issues/11746)
- Martin Dobias: [BLOCKERANDE: Regression i dialogrutan ”Save As” för shapefiler](http://hub.qgis.org/issues/14158)
- Martin Dobias: Långsam inläsning av attributtabellen i felsökningsläge
- Martin Dobias: [BLOCKERANDE: Krasch när renderartypen ändras](http://hub.qgis.org/issues/14164)
- Martin Dobias: [HÖG: Problem med egen renderare i Python, del 1](http://hub.qgis.org/issues/14025)
- Martin Dobias: [HÖG: Problem med egen renderare i Python, del 2](http://hub.qgis.org/issues/13973)
- Martin Dobias: Rättningar av 2.5d-renderaren
- Martin Dobias: [HÖG: Långvarig låsning när fästning initieras](http://hub.qgis.org/issues/12578)
- Martin Dobias: [NORMAL: Inläsning av datadefinierade egenskaper från XML](http://hub.qgis.org/issues/14177)
- Martin Dobias: Rätta DB Manager för SpatiaLite äldre än 4.2
- Martin Dobias: [NORMAL: Krasch vid rendering i felsökningsläge](http://hub.qgis.org/issues/14369)
- Martin Dobias: BLOCKERANDE: Rätta markering och identifiering i SpatiaLite-vyer [#14232](http://hub.qgis.org/issues/14232) [#14233](http://hub.qgis.org/issues/14233)
- Martin Dobias: [BLOCKERANDE: Rätta dra och släpp för SpatiaLite-tabeller](http://hub.qgis.org/issues/14237)
- Jürgen Fischer: [Zoomning till lager fungerar felaktigt när lagret redigeras](http://hub.qgis.org/issues/3155)
- Jürgen Fischer: [Hjälpvisarens process körs i bakgrunden trots att varken hjälpvisaren eller QGIS är öppna](http://hub.qgis.org/issues/8305)
- Jürgen Fischer: [Sökvägen till Spatialindex inkluderingsfiler saknas i vissa komponenter](http://hub.qgis.org/issues/13197)
- Jürgen Fischer: [Kompileringen misslyckas när qgsversion.h ska skapas](http://hub.qgis.org/issues/13680)
- Jürgen Fischer: [Konfigurationen för redigeringswidgeten lagras två gånger](http://hub.qgis.org/issues/13960)
- Jürgen Fischer: [Extra blanksteg i operatorn ”IS NOT” gör att uttrycket ger fel markering](http://hub.qgis.org/issues/13938)
- Jürgen Fischer: [QGIS allokerar för mycket minne och kraschar när måttligt stora shapefiler redigeras med nodverktyget](http://hub.qgis.org/issues/13963)
- Jürgen Fischer: [Fransk omprojektion använder ntf_r93.gsb (IGNF:LAMBE med flera)](http://hub.qgis.org/issues/14101)
- Jürgen Fischer: [Digitalisering: ”Reuse last entered attribute values” bör inte skriva över primärnyckelkolumnen](http://hub.qgis.org/issues/14154)
- Jürgen Fischer: [Problem i beskrivningen av Case-uttrycket](http://hub.qgis.org/issues/14189)
- Jürgen Fischer: [Shapefilens vektorskrivare sparar datum- och tidsfält som datum, så att tidsinformationen går förlorad](http://hub.qgis.org/issues/14190)
- Jürgen Fischer: [Lägg till hjälp för vissa variabelfunktioner](http://hub.qgis.org/issues/14259)
- Jürgen Fischer: [Virtuella lager fungerar inte i Processing](http://hub.qgis.org/issues/14313)
- Jürgen Fischer: [Fel vid inläsning av lagerdefinitionsfil](http://hub.qgis.org/issues/14340)
- Jürgen Fischer: [QgsGeometry::fromWkb misslyckas om WKB har en annan byteordning](http://hub.qgis.org/issues/14204)
- Jürgen Fischer: [Bygget för Debian misslyckas](http://hub.qgis.org/issues/14248)
- Jürgen Fischer: [Testet PyQgsPostgresProvider hänger sig om testdatabasen saknas](http://hub.qgis.org/issues/14269)
- Jürgen Fischer: [WKB-åtkomst utanför tillåtet intervall](http://hub.qgis.org/issues/14315)
- Jürgen Fischer: [Vid import av netCDF i QGIS på Windows vänds y-axeln, vilket inte sker på Linux](http://hub.qgis.org/issues/14316) [OSGeo4W #483](https://trac.osgeo.org/osgeo4w/ticket/483)
- Jürgen Fischer: [OSGeo4W: Installation utan nätanslutning får installationsprogrammet att krascha](https://trac.osgeo.org/osgeo4w/ticket/105)
- Jürgen Fischer: [OSGeo4W: Beroenden följs inte i Windows Server 2003 x64](https://trac.osgeo.org/osgeo4w/ticket/117)
- Jürgen Fischer: [OSGeo4W: Beroenden kontrolleras inte vid installation från lokala paket](https://trac.osgeo.org/osgeo4w/ticket/151)
- Jürgen Fischer: [OSGeo4W: Installationsprogrammet börjar hämta och installera paket innan det visar listan att välja från](https://trac.osgeo.org/osgeo4w/ticket/262)
- Jürgen Fischer: [OSGeo4W: -a för Advanced väljer två alternativ vid installation via kommandoraden](https://trac.osgeo.org/osgeo4w/ticket/351)
- Jürgen Fischer: [OSGeo4W: Licensen hämtas oändligt vid tyst installation av szip](https://trac.osgeo.org/osgeo4w/ticket/486)
- Jürgen Fischer: Kapplåsning hos Oracle-leverantören
- Jürgen Fischer: Rätta inställningen för SAGA-sökvägen

### Funktion: Fältkalkylatorn kan uppdatera objektets geometri
Fältkalkylatorn kan nu uppdatera objektgeometrier med resultatet av ett geometriskt uttryck. Det är ett praktiskt sätt att exempelvis lägga en buffert runt en grupp markerade objekt. Tillsammans med alla nya geometrifunktioner i 2.14 ger det ett smidigt sätt att bearbeta geometrier.

![bild51](images/entries/ba37e2e778a2349c7099e09fcf648238090d8af4.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Nya uttrycksfunktioner i 2.14
Många nya uttrycksfunktioner har lagts till i version 2.14:
- `relate`: utför en geometrirelation enligt DE-9IM genom att antingen returnera DE-9IM-representationen av förhållandet mellan två geometrier eller testa om förhållandet matchar ett angivet mönster.
- Funktionen `make_point` tar nu valfria z- och m-värden, och den nya funktionen `make_point_m` skapar PointM-geometrier.
- Funktionerna `m` och `z` hämtar m- och z-värden från en punktgeometri
- De nya funktionerna `make_line` och `make_polygon` skapar linje- och polygongeometrier från en uppsättning punkter
- `reverse` vänder på linjesträngar
- Funktionen `eval` kan utvärdera en sträng som ett eget uttryck
- Funktionen `translate` förskjuter geometrier i x- och y-led
- Funktionerna `darker` och `lighter` gör en angiven färg mörkare eller ljusare med ett visst värde
- `radians` och `degrees`: konverterar vinklar mellan radianer och grader
- `point_on_surface`: returnerar en punkt på en geometris yta
- `exterior_ring`: returnerar den yttre ringen i en polygongeometri
- `is_closed`: returnerar sant om en linjesträng är sluten
- Nya funktioner för att hämta geometrier: `geometry_n` (returnerar en viss geometri ur en samling), `interior_ring_n` (returnerar en inre ring i en polygon)
- `num_geometries`: returnerar antalet geometrier i en samling
- `num_rings`: returnerar antalet ringar i en polygongeometri
- `num_interior_rings`: returnerar antalet inre ringar i en polygon
- `nodes_to_points` konverterar varje nod i en geometri till en multipunktgeometri
- `segments_to_lines` konverterar varje segment i en geometri till en multilinjegometri
- `closest_point`: returnerar den punkt i en geometri som ligger närmast en annan geometri
- `shortest_line`: returnerar den kortaste möjliga linjen mellan två geometrier

`nodes_to_points` och `segments_to_lines` är avsedda för symbolik med geometrigeneratorn, till exempel för att använda m- och z-värden för noder och linjer med datadefinierad symbolik.

Andra förbättringar:
- Geometrier och objekt kan nu användas i villkorsfunktioner. Det möjliggör till exempel uttryck som `case when $geometry then ... else ...` och `case when get_feature(...) then ... else ...`

![bild52](images/entries/98616590f44281e09aa24f6c30d7f668c8665c31.png.400x300_q85_crop.webp)
## Analysverktyg
### Funktion: Mer statistik i verktyget för sammanslagning av attribut
När du använder verktyget för att slå samman attributvärden eller objekt finns fler sammanfattande statistiska mått för att ange de resulterande attributvärdena. De omfattar Q1, Q3, kvartilavstånd, majoritets- och minoritetsvärden samt antal unika värden.

![bild27](images/entries/3820507f3bffdaab2bafe7285a8c51791f0b1fdb.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: z- och m-värden visas i identifieringsverktyget
Identifieringsverktyget kan nu visa alla z- och m-värden i identifierade objekt. För en linje eller polygon visas hörnets nummer och x/y/z/m för hörnet närmast den identifierade punkten. För samlingar visas också antalet delar och delnumret.

![bild28](images/entries/c9813d351340f46e28e6a0cb576a4b2ca72466a9.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Enhetlig hantering av avstånds- och areaenheter samt koordinatformat
I QGIS 2.14 har hanteringen av olika alternativ för avståndsenheter, areaenheter och koordinatvisning förenhetligats, förenklats och flyttats till Projektegenskaper. Ändringen ger flera fördelar:
- Koordinatformatet i Projektegenskaper används konsekvent när koordinater visas för användaren, inklusive i identifieringsverktygets resultat och statusfältet.
- Inställningen för avstånds- och areaenheter i projektegenskaperna gäller för alla avstånds- och areaberäkningar, även i mätverktyget, identifieringsresultaten och funktionerna `$area`, `$length` och `$perimeter`.
- Fler areaenheter har lagts till, bland annat kvadratyard, acre och hektar.
- Fler vinkelenheter har lagts till i vinkelmätningsverktyget, bland annat varv, bågminuter och bågsekunder.
- Det går nu att visa koordinater som latitud och longitud i statusfältet även när ett projicerat koordinatreferenssystem används.

![bild29](images/entries/b086f236720ecb5cac0aa8bb7383275799affff4.png.400x300_q85_crop.webp)

Funktionen finansierades av QGIS program för sponsrad felrättning

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
## Bläddrare
### Funktion: Förbättringar av filbläddraren
QGIS webbläsare är en panel för filsystem, OGC-webbtjänster och databasanslutningar. Du kan enkelt dra och släppa lager från dessa källor till kartytan eller DB Manager. Två användbara förbättringar har lagts till i den här utgåvan:
- **Dölj valda sökvägar i bläddrarpanelen** – det förenklar listan över källor så att du kan fokusera på relevanta kataloger.
- **Läs in projekt direkt från bläddraren** – dra och släpp ett helt projekt på kartduken i QGIS för att läsa in det.

![bild30](images/entries/8479ec7c4077c9602d6eacdb11d518bd55922074.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av Nathan Woodrow
## Dataleverantörer
### Funktion: Mellanlagra WMS-metadata från GetCapabilities
QGIS mellanlagrar nu WMS-anrop till `GetCapabilities` så att svarstiderna blir kortare nästa gång tjänsten används. Som standard är lagringstiden i cachen 24 timmar, men du kan ändra den på fliken `Network` i inställningsdialogrutan i QGIS.

![bild31](images/entries/743840449ddf09f45251e9710e9666cf4da86081.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av Jürgen Fischer
### Funktion: Utökat stöd för böjda geometrier
Leverantören för avgränsad text stöder nu böjda WKT-strängar, och minnesleverantören, till exempel för tillfälliga arbetslager, har fått fullt stöd för böjda geometrier. Om QGIS har byggts med GDAL 2.0 eller senare får QGIS dessutom fullt stöd för böjda geometrier i filtyper som stöds, till exempel GML.

![bild32](images/entries/79f4b8256ab3507b192277c4f14d3bb04423dc52.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Bättre hantering av fält för tid och datum/tid
QGIS 2.14 har förbättrad hantering av fälttyperna tid och datum/tid, bland annat:
- PostgreSQL-fält av typen timestamp hanteras korrekt
- Uttrycksmotorn har nu fullt stöd för tidsfält
- Uttrycksbyggaren visar nu förhandsvisningar av beräkningsresultat för datum, tid, datum/tid och intervall
- Tidsfält stöds fullt ut av vektorfilslager (beroende på filformat), PostgreSQL, MS SQL Server och tillfälliga arbetslager
- När lager sparas i vektorfiler bevaras tidsfälten om lagerformatet stöder dem (t.ex. MapInfo-filer med ändelsen .tab)

![bild33](images/entries/2511118cd31ca53892ef5764cf8e80d9491d131a.png.400x300_q85_crop.webp)

Funktionen utvecklades av Jürgen Fischer och Nyall Dawson
### Funktion: Stöd för Z/M i leverantören för avgränsad text
Leverantören för avgränsad text har fått stöd för WKT-strängar med Z- och M-koordinater. Du kan till exempel ange en punkt med z- och m-värden så här: `POINT ZM (1 1 5 60)`.

![bild34](images/entries/41d5c223ac43b4f8f392894109414e9d053c9136.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Transaktionsgrupper för PostgreSQL-redigering
Ett nytt alternativ har införts för att aktivera transaktionsbaserad redigering.

När alternativet är aktiverat
- Alla lager från samma databas läggs i en transaktionsgrupp
- sätts alla lager automatiskt i redigeringsläge när det första lagret i gruppen sätts i redigeringsläge
- skickas ändringarna omedelbart till databasen när ett lager redigeras, så att utlösare och begränsningar kan tillämpas direkt
- sparas ändringarna i alla lager när ändringarna i ett lager i transaktionsgruppen sparas (databastransaktion)
- rullas ändringarna i alla lager tillbaka när ändringarna i ett lager i transaktionsgruppen rullas tillbaka (databastransaktion)

Den här funktionen är för närvarande **experimentell**. Om du hittar problem kan du [rapportera dem](https://www.qgis.org/en/site/getinvolved/development/bugreporting.html).

Detta har för närvarande bara implementerats för PostgreSQL-databaser.

![bild35](images/entries/bb8a03f09c9675985409cf4360308509830d38d4.png.400x300_q85_crop.webp)

Funktionen finansierades av [SIGE](http://www.sige.ch/)

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch, med utgångspunkt i arbete av Sourcepole](https://opengis.ch)
### Funktion: PKI-autentisering för PostgreSQL-datakällan
Möjligheten att använda autentiseringshanteraren i QGIS, som infördes i 2.12, har utökats till att omfatta PostGIS-datakällan. Du kan därmed ansluta till PostgreSQL med grundläggande autentisering eller PKI-autentisering och lagra inloggningsuppgifterna i QGIS-konfigurationen. Den nya autentiseringen för PostgreSQL-leverantören kan också användas i DB Manager.

![bild36](images/entries/6e8f65042bd5981e585812ce2d957d0c6055ba3f.jpg.400x300_q85_crop.webp)

Funktionen finansierades av [Boundless Spatial](http://boundlessgeo.com)

Funktionen utvecklades av Luigi Pirelli
### Funktion: Virtuella lager
Dynamiska SQL-frågor kan nu användas på alla typer av vektorlager som QGIS kan läsa in, även om lagerformatet saknar stöd för SQL-frågor!

För detta finns nu en ny typ av vektorlager som kallas ”virtuellt lager”. Du kan skapa ett virtuellt lager genom att definiera en fråga från andra lager i projektet, med stöd för aggregeringar och kopplingar. Det resulterande lagret är en levande, dynamisk vy av frågeresultatet, så alla ändringar i källagren återspeglas automatiskt och omedelbart i det virtuella lagret!

Den SQL-dialekt som stöds är SQLite med Spatialite-funktioner. Uttrycksfunktionerna i QGIS kan också användas i frågorna. Alla slags vektorlager kan nås i frågan, även flera lager från olika dataleverantörer så att du kan göra kopplingar.

Stöd för virtuella lager har också lagts till i DB Manager och verktygslådan för bearbetning, där det nya verktyget Kör SQL finns.

![bild37](images/entries/58bc1a2fea31fe8d6ab70ff33c763c9ddac40ade.png.400x300_q85_crop.webp)

Funktionen finansierades av [MEDDE (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr)

Funktionen utvecklades av [Hugo Mercier / Oslandia](http://oslandia.com)
### Funktion: Fler filändelser i filväljare för GDAL- och OGR-leverantörerna
För vektor- och rasterfiler använder QGIS biblioteket GDAL/OGR. Det innebär att nästan alla filformat som GDAL eller OGR kan öppna också kan öppnas direkt i QGIS. Hittills har vissa filändelser saknats i GDAL:s och OGR:s filväljare, vilket fått användare att tro att QGIS inte kunde öppna eller hantera dessa format. För att minska problemet har några nya filändelser lagts till i filväljarnas filter för GDAL och OGR:

**För vektorfiler:**
- .thf för formatet EDIGEO, franskt fastighetsregisterformat
- .ods för LibreOffices kalkylbladsformat OpenDocument
- .xls för Microsoft Excel
- .xlsx för Microsoft Excels Open XML-format
- .xml för formatet NAS – ALKIS
- .map för formatet WAsP
- .pix för formatet PCIDSK
- .gtm and.gtz för formatet GPSTrackMaker
- .vfk för formatet VFK
- .osm och .pbf för OpenStreetMap-format
- .sua för formatet SUA
- .txt för formatet OpenAir
- .xml för formatet Planetary Data Systems TABLE format
- .htf för formatet Hydrographic Transfer Format
- .svg för formatet SVG format
- .gen för formatet ARCGEN
- .sxf för formatet Storage and eXchange Format
- .pdf för formatet Geospatial PDF vector format
- .sgy och .segy för SEG-Y-format
- .seg, .seg1, .sp1, .uko, .ukooa för formatet SEGUKOOA format
- .ovf för formatet VRT vector file format
- .kmz för formatet compressed KML (KMZ) format
- .db3, .s3db, .sqlite3, .db3, .s3db, .sqlite3 för formatet SQLite/Spatialite format
- .sl3 för formatet SQLite Spatial (FDO) format
- CouchDB Spatial (via URL)

**För rasterfiler:**
- .ovr för formatet vrt raster file format

![bild38](images/entries/7a628a66f2f63454bd65fbedda309ff5a7d25f1e.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Médéric Ribreux](https://medspx.fr)
### Funktion: Använd ST_RemoveRepeatedPoints för förenkling på serversidan med PostGIS 2.2 eller senare
När du använder en instans av PostGIS 2.2 använder QGIS nu funktionen ST_RemoveRepeatedPoints i stället för ST_SnapToGrid för förenkling på serversidan, enligt [Paul Ramseys beskrivning](http://blog.cartodb.com/smaller-faster/).

Metoden minskar antalet hörn i de geometrier som QGIS behöver hämta från servern. Det ökar renderingshastigheten och minskar bandbreddsbehovet mellan QGIS och PostgreSQL-servern.

![bild39](images/entries/bea701efeedd257314f507dfb2689fbf95403095.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Michaël Douchin @kimaidou](http://3liz.com)
## Datahantering
### Funktion: SPIT-insticksmodulen har tagits bort
Insticksmodulen ”SPIT” följer inte längre med QGIS. Den saknade underhåll och har ersatts av DB Manager och algoritmerna för databasimport i bearbetningsverktygen.

![bild40](images/entries/b496fc25b098575ece2a38ea5a601caf75bb51dc.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av Nathan Woodrow
### Funktion: DXF-export har ett alternativ för att använda titel i stället för namn som DXF-lagernamn i programmet och servern
![bild41](images/entries/e09652676e15a883821ca9b269c03ab0239aacb3.png.400x300_q85_crop.webp)

Funktionen finansierades av [Staden Uster](http://gis.uster.ch/)

Den här funktionen utvecklades av Jürgen Fischer
### Funktion: Geometritypen kan åsidosättas i dialogrutan Spara vektor som
Det gör det exempelvis möjligt att spara en tabell utan geometri MED en geometrityp, så att du sedan kan lägga till geometrier manuellt på raderna. Tidigare krävde detta skenkopplingar eller andra kringlösningar i QGIS.

Dessutom har alternativ lagts till för att tvinga utdatafilen att använda flerdelad geometrityp eller inkludera en Z-dimension.

![bild42](images/entries/886630cb835b72865c5442a73a79b46cc5a7b60f.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Vektorkopplingar sparas nu i QLR-filer med lagerdefinitioner
### Funktion: Komponenten External Resource
En ny formulärwidget finns nu. Den heter ”External resource” och ger mer fullständig hantering av attribut som lagrar filsökvägar. Här följer en sammanfattning av widgetens funktioner:
- Du kan ange ett **filter för filändelser** som begränsar lagringen till vissa filformat. Om ett filter är inställt visar filväljaren bara filnamn som matchar filtret. Det går fortfarande att välja valfri fil genom att använda tecknet ”*” i sökfältet. Filtersyntaxen är densamma som för [Qt-widgeten QFileDialog::getOpenFileName](https://doc.qt.io/qt-4.8/qfiledialog.html#getOpenFileName).
- Du kan ange en **standardsökväg**. Varje gång en användare aktiverar widgeten öppnas filväljaren på standardsökvägen, om den är inställd. Om ingen standardsökväg har angetts används den senaste sökvägen som valts i en widget av typen ”External resource”. Om widgeten aldrig har använts öppnas filväljaren i projektets katalog.
- Du kan ange **lagring av relativa sökvägar**. Då sparas bara den del av sökvägen som följer efter standardsökvägen, om den angetts, eller efter det aktuella projektets sökväg. Det är särskilt användbart när långa sökvägar ska sparas i attribut med begränsad längd, som textattribut i shapefiler med högst 254 tecken, eller för att skapa fristående projekt- och dataarkiv för distribution.
- För att göra komponenten enklare att använda kan **filsökvägar nu visas som hyperlänkar**. Ett klick öppnar den länkade filen direkt från QGIS. Du kan välja att visa hela sökvägen eller bara filnamnet. Filen öppnas med operativsystemets standardprogram för filformatet.
- Du kan också **använda en URL i stället för en filsökväg**. Widgeten tolkar den som en URL och du kan öppna den länkade webbsidan direkt i din standardwebbläsare.
- Du kan välja att **lagra katalogsökvägar i stället för filsökvägar**.
- Komponenten har en **integrerad dokumentvisare**. Du kan visa bilder eller webbsidor direkt i QGIS. Filväljaren i dokumentvisaren har alla alternativen ovan.

Mer information om konfigurationsalternativen finns i verktygstipsen i konfigurationsdialogrutan.

Huvudsyftet med den nya widgeten är att rätta och förbättra de två befintliga widgetarna ”File name” och ”Photo” och ersätta dem med en gemensam widget. Tills vidare kan du fortfarande använda de gamla widgetarna, men de kommer att fasas ut och tas bort i QGIS 3.0. Vi rekommenderar att du redan nu går över till den nya widgeten ”External Resource”.

**Funktionen utvecklades av**:
- [Denis Rouzaud](https://github.com/3nids)
- Matthias Kuhn på [OPENGIS.ch](https://opengis.ch)
- [Médéric Ribreux](https://medspx.fr)

![bild43](images/entries/d20edab2103d774f548a55552ca2dbe20ac39e67.png.400x300_q85_crop.webp)
### Funktion: Redigering av N:M-relationer
Detta gör det möjligt att hantera data i normaliserade relationsdatabaser med N:M-relationer (många till många). I formulärets relationsredigerare fungerar verktygen för att lägga till, ta bort, länka och avlänka även på kopplingstabellen om relationen visas som en N:M-relation.

Konfigurationen görs på fältfliken där du kan välja en andra relation för den första, om det finns en lämplig relation i kopplingstabellen.

**Begränsningar:**

QGIS är inte ett databashanteringssystem.

Det bygger på antaganden om det underliggande databassystemet. I synnerhet gäller följande:
- förutsätter det att den andra relationen har `ON DELETE CASCADE` eller en liknande åtgärd
- QGIS anger inte primärnyckeln när objekt läggs till. Användarna måste antingen instrueras att ange den manuellt eller, om värdet härleds av databasen, måste lagren vara i transaktionsläge

![bild44](images/entries/9f033883617b01432aae23c35be54070c1a9f5b3.png.400x300_q85_crop.webp)

Funktionen finansierades av République et canton de Neuchâtel, Ville de Pully, Ville de Vevey

Funktionen utvecklades av [Matthias Kuhn](http://opengis.ch)
## Digitalisering
### Funktion: Konfigurerbar färg för gummibandet
Du kan nu ange bredd och färg på gummibandet som används vid digitalisering.

![bild45](images/entries/40ef6c2f93c7697133ebede324fe9dafe40f42f0.png.400x300_q85_crop.webp)
### Funktion: Spårningsverktyg för digitalisering
Det nya spårningsverktyget är ett avancerat digitaliseringsverktyg som låter dig digitalisera objekt i ett lager genom att följa objekt i ett annat lager.

Spårningsverktyget:
- använder Dijkstras algoritm för kortaste väg för att hitta sträckor som kan följas
- kan följa sträckor över flera separata objekt
- kan användas med avancerade digitaliseringsverktyg, t.ex. för omformning
- kan aktiveras och inaktiveras genom att trycka på **T** medan du digitaliserar
- är snabbt och enkelt att använda

Läs mer om funktionen i [den här artikeln](http://www.lutraconsulting.co.uk/blog/2016/02/16/qgis-trace-digitising/) och i [den här handledningen](http://www.lutraconsulting.co.uk/products/autotrace/TraceDigitising).

Funktionen finansierades av: The Royal Borough of Windsor and Maidenhead, Neath Port Talbot County Borough Council, Ujaval Gandhi, Surrey Heath Borough Council, Matias Arnold, Northumberland National Park Authority, Buccleuch Estates Limited, Countryscape

![bild46](images/entries/357ff84cf7685a2686a019ebe42f0012b495f79a.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Lutra Consulting](http://www.lutraconsulting.co.uk)
## Etikettering
### Funktion: Placeringsläget ”Cartographic” för punktetiketter
I det här placeringsläget skapas förslag på punktetiketternas placering enligt ideala kartografiska placeringsregler. Placeringarna prioriteras exempelvis i följande ordning:
- uppe till höger
- uppe till vänster
- nere till höger
- nere till vänster
- mitt till höger
- mitt till vänster
- ovanför, något åt höger
- nedanför, något åt vänster

(enligt riktlinjerna från Krygier och Wood (2011) och andra ledande kartografiska verk)

Placeringsprioriteten kan också anges för ett enskilt objekt med en datadefinierad lista över prioriterade positioner. Du kan då begränsa vilka placeringar som används, exempelvis för att undvika att placera etiketter på land för kustobjekt.

![bild53](images/entries/23cdbb38f45b05ea930fbeec8ad461e2616ef2a9.png.400x300_q85_crop.webp)

Den här funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Etikettavstånd från symbolens gränser
När inställningen är aktiv mäts etikettavståndet från den renderade punktsymbolens gränser i stället för från själva punkten. Det är särskilt användbart när symbolstorleken varierar, t.ex. genom datadefinierad storlek eller olika symboler i en kategoriserad renderare.

Observera att inställningen bara är tillgänglig med det nya kartografiska placeringsläget för punktetiketter.

![bild54](images/entries/9469a985c317ec310e8506e27da5148cedbb93c0.png.400x300_q85_crop.webp)

Den här funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Styrning av etiketternas renderingsordning
En ny kontroll för att ange en etiketts ”z-index” har lagts till i dialogrutan för etikettegenskaper. Kontrollen, som också godtar datadefinierade åsidosättningar för enskilda objekt, avgör i vilken ordning etiketterna renderas. Etiketter från ett lager med högre z-index renderas ovanpå etiketter från ett lager med lägre z-index.

Dessutom har logiken ändrats så att följande gäller om två etiketter har samma z-index:
- om de kommer från samma lager ritas en mindre etikett alltid ovanpå en större
- om de kommer från olika lager ritas etiketterna i samma ordning som lagren, enligt ordningen i teckenförklaringen

Även diagrammens z-index kan anges, dock inte med datadefinierade värden, så att ordningen mellan etiketter och diagram kan styras.

Observera att detta *INTE* gör att etiketter kan ritas under objekt från andra lager. Det styr bara ordningen i vilken etiketterna ritas ovanpå kartan.

![bild55](images/entries/52f3e941b047714fbaf81adc7a226e4808a82d09.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Den faktiskt renderade symbolen räknas nu som hinder för punktetiketter
Tidigare behandlades bara själva punktobjektet som ett hinder för möjliga etikettplaceringar. Om symbolen var stor eller förskjuten fick etiketter överlappa symbolen utan att det räknades som ett hinder.

Nu beaktas den renderade symbolens faktiska storlek och förskjutning när QGIS upptäcker kollisioner mellan en etikett och ett punktobjekt. QGIS undviker därför att rita etiketter över punktsymboler i fler situationer.

![bild56](images/entries/7d4d3117427f938ec3a5a4a1ed013e8e4445db60.png.400x300_q85_crop.webp)

Funktionen finansierades av Uster

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
## Lagerlegend
### Funktion: Klistra in en stil på flera lager eller alla lager i en grupp i teckenförklaringen
Funktionen gör det möjligt att klistra in stilen från ett lager på alla lager i en grupp eller markerade lager.

![bild57](images/entries/63fd1bfff18a108796c400edf127367f30f93c4b.png.400x300_q85_crop.webp)

Funktionen utvecklades av Salvatore Larosa
### Funktion: Filtrera teckenförklaringen med uttryck
Du kan nu filtrera element i teckenförklaringen med ett uttryck. Funktionen har utformats med tanke på filtrering av regelbaserad eller kategoriserad symbologi.

Filtreringen finns både i huvudprogrammets teckenförklaring och i teckenförklaringsobjekten i QGIS kartkomponering.

![bild59](images/entries/8c957ae820bc98f0a23a7d660abd40264af6e31d.png.400x300_q85_crop.webp)

Funktionen finansierades av [Agence de l’Eau Adour-Garonne (vattenmyndigheten för Adour-Garonne)](http://www.eau-adour-garonne.fr)

Funktionen utvecklades av [Hugo Mercier / Oslandia](http://oslandia.com)
## Kartkomposition
### Funktion: Nya alternativ för att filtrera teckenförklaringen
Två nya alternativ för att filtrera element i teckenförklaringen har införts.

Det första, filtrering med uttryck, låter dig ange ett uttryck för att filtrera vilka objekt som ska visas i teckenförklaringen. Bara symboler med ett objekt som matchar uttrycket visas.

Det andra alternativet filtrerar kartkomponeringens teckenförklaring så att bara poster inom den aktuella atlaspolygonen visas.

![bild58](images/entries/cf32cc889370df205de51af684c4e683c3ec2dc4.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Hugo Mercier (Oslandia)](http://oslandia.com/)
### Funktion: Ytterligare sökvägar för kartkomponeringens mallar
Du kan nu ange egna sökvägar där QGIS ska söka efter layoutmallar. Du kan till exempel lägga mallar på en nätverksresurs och ge användarna tillgång till den katalogen utöver de lokala mallarna på deras datorer. Hantera sökvägarna under `Settings -> Options -> Composer`.

![bild60](images/entries/bd36891d76ee01ee79e516b0167f403a89fa49de.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av Nathan Woodrow
### Funktion: Markera flera kompositioner i hanteraren
Kartkomponeringshanteraren kan nu hantera flera kompositioner samtidigt. Du kan öppna eller ta bort flera kompositioner på en gång genom att hålla ned Ctrl och markera dem i listan.

![bild61](images/entries/2603b37c6a6ccec10f56f37951d9494cb44c8d0a.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Médéric Ribreux](https://medspx.fr)
## Insticksmoduler
### Funktion: Stöd för autentiseringssystemet i hanteraren för insticksmoduler
Hanteraren för insticksmoduler stöder nu det nya autentiseringssystemet. Användare kan tillämpa autentiseringskonfigurationer på anslutningar till arkiv för insticksmoduler. Systemadministratörer kan skapa autentiserad åtkomst till arkiv och/eller hämtning av paket med insticksmoduler.

![bild62](images/entries/7b66e68eb37b27b0ecabcab7d0656985e222e8c0.png.400x300_q85_crop.webp)

Funktionen finansierades av [Boundless Spatial](http://boundlessgeo.com)

Funktionen utvecklades av Larry Shaffer
## Bearbetning
### Funktion: Nya algoritmer i 2.14
#### QGIS-geoalgoritmer:
- Smooth: jämnar ut linje- eller polygonlager.
- Vänder linjernas riktning.

#### GDAL/OGR-geoalgoritmer:
- gdal2tiles: skapar en katalog med TMS-rutor, KML-filer och enkla webbvisare.
- gdal_retile: delar om en uppsättning rutor och bygger vid behov rutindelade pyramidnivåer.

### Funktion: Kvalitetssäkring med enhetstester
Ett nytt testramverk har införts för att garantera bearbetningsmodulens långsiktiga stabilitet.

Bearbetningens geoalgoritmer körs efter varje ändring i källkoden till QGIS och resultatet jämförs med en kontrolldatamängd för att säkerställa korrekt beteende. Det ger omedelbar återkoppling om möjliga regressioner.

Det går bra, och är önskvärt, att lägga till fler tester. Läs mer om [hur du kan bidra](https://www.opengis.ch/2016/02/04/increasing-the-stability-of-processing-algorithms/).

![bild63](images/entries/4121e58bd51cfe5c8b2c0cd14d1420eaeb1f4473.png.400x300_q85_crop.webp)

Funktionen finansierades av [QGIS-projektet](https://www.qgis.org)

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funktion: Förbättrad verktygslåda
Det förenklade gränssnittet har tagits bort och ett nytt, mer lättanvänt system för att hantera datakällor har införts. Algoritmsökningen söker nu även bland datakällor som inte är aktiva och föreslår att du aktiverar dem.

![bild64](images/entries/2a135d5384f592e77938c59c0563cc2d0f6c3ebf.jpg.400x300_q85_crop.webp)

Funktionen finansierades av [Boundless Spatial](http://boundlessgeo.com/)

Funktionen utvecklades av Víctor Olaya
### Funktion: Batchprocesser kan sparas och hämtas senare i gränssnittet för batchbearbetning
![bild65](images/entries/f8dec7fbc9e74dc3f4078f9710984d44b26c4fa3.jpg.400x300_q85_crop.webp)
### Funktion: Mer informativ dialogruta för algoritmer
En kort beskrivning visas nu tillsammans med algoritmens parametrar, så att det är lätt att förstå syftet med algoritmen.

Du kan också starta batchbearbetning från algoritmdialogrutan med knappen ”Kör som batchprocess…”.

![bild66](images/entries/c4039a87ddc906921e5e3ce47f8c7aadc7ab2263.jpg.400x300_q85_crop.webp)
### Funktion: GRASS 7-modulerna v.net
Bearbetningsverktyget i QGIS 2.14 innehåller nu GRASS-modulerna v.net, som bara finns för GRASS 7. Modulerna är en uppsättning algoritmer för linjevektorlager som representerar grafer (nätverk). [En graf](https://en.wikipedia.org/wiki/Graph_theory#Graph) är en mängd hörn, även kallade noder eller punkter, som förbinds av kanter, även kallade bågar eller linjer. Mängden kanter kallas ofta ett nätverk.

Med v.net-modulerna kan du enkelt beräkna den kortaste vägen mellan en uppsättning noder i nätverket eller skapa en [isokronkarta](https://en.wikipedia.org/wiki/Isochrone_map) från en uppsättning centrala punkter. Du kan också lösa [det komplexa handelsresandeproblemet](https://en.wikipedia.org/wiki/Travelling_salesman_problem) med hjälp av ett nätverk och en uppsättning besöksnoder.

v.net-algoritmer använder ofta ett linjevektorlager för nätverket och ett punktlager för noderna som ska användas i beräkningen. Använd ett linjevektorlager som verkligen utgör en graf. Kanterna måste vara förbundna i hörn utan korsningar mellan kanterna för att undvika problem. Du kan också använda valfritt attribut i nätverkslagret för kostnadsberäkningen. Attributets innehåll används för att beräkna färdkostnaden för kanten.

Här är en kort sammanfattning av algoritmerna som har lagts till i bearbetningen:
- v.net.alloc: Tilldelar delnät från närmaste centrum.
- v.net.allpairs: Beräknar den kortaste vägen mellan alla nodpar i nätverket.
- v.net.arcs: Skapar bågar från en fil med punkter.
- v.net.articulation: Beräknar [artikulationspunkterna](https://en.wikipedia.org/wiki/Biconnected_component) i nätverket.
- v.net.bridge: Beräknar [bryggor](https://en.wikipedia.org/wiki/Bridge_%28graph_theory%29) i nätverket.
- v.net.centrality: Beräknar grad, centralitet, mellanliggande centralitet, närhetscentralitet och egenvektorcentralitet för varje nod i nätverket.
- v.net.components: Beräknar starkt och svagt sammanhängande komponenter i nätverket.
- v.net.connect: Ansluter punkter (noder) till närmaste bågar i nätverket och lägger vid behov till kanter.
- v.net.connectivity: Beräknar hörnsammanhängningen mellan två uppsättningar noder i nätverket.
- v.net.distance: Beräknar den kortaste vägen genom nätverket mellan två uppsättningar noder.
- v.net.flow: Beräknar det maximala flödet mellan två uppsättningar noder i nätverket.
- v.net.iso: Beräknar nätverkets isokronkarta från en uppsättning noder.
- v.net.nodes: Extraherar noder från ett nätverks- eller graflager.
- v.net.nreports: Rapporterar information om noderna.
- v.net.path: Hittar den kortaste vägen i nätverket mellan två noder.
- v.net.report: Rapporterar information om nätverkets kanter.
- v.net.salesman: Beräknar [den handelsresandes rutt](https://en.wikipedia.org/wiki/Travelling_salesman_problem) från en uppsättning noder i nätverket.
- v.net.spanningtree: Beräknar ett [spännträd](https://en.wikipedia.org/wiki/Spanning_tree) för nätverket.
- v.net.steiner: Skapar [ett Steinerträd](https://en.wikipedia.org/wiki/Steiner_tree_problem) för nätverket och de angivna noderna.
- v.net.visibility: Konstruerar en siktgraf.

Använd fliken ”Help” för varje v.net-algoritm i bearbetningsverktyget för att läsa [den officiella dokumentationen för GRASS 7](https://grass.osgeo.org/grass70/manuals/topic_network.html) direkt.

![bild67](images/entries/655bbfccc4997a5a3e3d1f5c709da5277eef6000.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Médéric Ribreux](https://medspx.fr)
## Programmerbarhet
### Funktion: Omformning av redigerare för uttrycksfunktioner
Med automatisk lagring

![bild68](images/entries/b42e959476310932713777f75f5eced4826df20a.png.400x300_q85_crop.webp)
### Funktion: Lagra initieringskod i Python i projektet
Lägger till ett alternativ och en kodredigerare för att lagra Python-kod för att initiera formulär i projektet (och i databasen eftersom funktionen finns i stilavsnittet).

![bild69](images/entries/67bad1306d40aa9b32b64f4d025b77649ae2f775.png.400x300_q85_crop.webp)
### Funktion: Nya filtrerings- och sorteringsalternativ för QgsFeatureRequest
QgsFeatureRequest stöder nu en övre gräns för antalet objekt som returneras. I många fall skickas gränsen vidare till datakällan, vilket ger betydligt bättre prestanda när bara ett visst antal objekt behövs.

Dessutom kan du nu ange ordningen för de returnerade objekten i QgsFeatureRequest. Även här delegeras sorteringen ofta till datakällan så att den utförs på serversidan för bästa prestanda.

![bild70](images/entries/6e136c8a4bdf4361b9307f88175369b62d4648d6.png.400x300_q85_crop.webp)
### Funktion: Alternativ för egen Python-kod i objektformulär
Funktionen ger fler alternativ för Python-koden i egna objektformulär:
- läs in från fil med en filväljare
- läs in från miljön, dvs. en insticksmodul eller Python-initieringsfunktion
- ange koden direkt i ett inmatningsfält (nytt alternativ)

Konfigurationsalternativen, inklusive den egna Python-koden som anges i dialogrutan, lagras i projektet och i stilinställningarna för QML. De kan också exporteras till och återställas från en databas.

![bild71](images/entries/65e82ab529ee1287c631712127e1ac75f78d05c6.png.400x300_q85_crop.webp)

Funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.gov.it/)

Funktionen utvecklades av [Alessandro Pasotti (ItOpen)](http://www.itopen.it)
### Funktion: Nya PyQGIS-klasser i 2.14
### Nya kärnklasser
- [QgsAttributeEditorElement](https://qgis.org/api/classQgsAttributeEditorElement.html)
  - abstrakt basklass för alla element i ett dra-och-släpp-formulär
- [QgsAttributeEditorContainer](https://qgis.org/api/classQgsAttributeEditorContainer.html)
  
  behållare för attributredigerare, används för att gruppera dem visuellt i ett attributformulär
- [QgsAttributeEditorField](https://qgis.org/api/classQgsAttributeEditorField.html)
  - element som läser in en fältwidget i ett formulär
- [QgsAttributeEditorRelation](https://qgis.org/api/classQgsAttributeEditorRelation.html)
  - element som läser in en relationsredigeringswidget i ett formulär
- [QgsEditFormConfig](https://qgis.org/api/classQgsEditFormConfig.html)
  - lagrar och anger konfigurationsparametrar för formulär med attributredigerare
- [QgsFeatureFilterProvider](https://qgis.org/api/classQgsFeatureFilterProvider.html)
  
  ger ett gränssnitt för att ändra en QgsFeatureRequest direkt och lägga till filter i begäran
- [QgsTracer](https://qgis.org/api/classQgsTracer.html) – skapar grafer och söker efter kortaste vägar för vektorlager
- [QgsTransactionGroup](https://qgis.org/api/classQgsTransactionGroup.html)
  - gränssnitt för att gruppera lager i gemensamma redigeringstransaktioner
- [QgsUnitTypes](https://qgis.org/api/classQgsUnitTypes.html) – hjälpfunktioner för olika enhetstyper och omräkning mellan enheter, till exempel avstånds- och areaenheter
- [QgsVirtualLayerDefinition](https://qgis.org/api/classQgsVirtualLayerDefinition.html)
  - klass för att hantera definitioner av virtuella lager
- [QgsVirtualLayerDefinitionUtils](https://qgis.org/api/classQgsVirtualLayerDefinitionUtils.html)
  - hjälpfunktioner för arbete med QgsVirtualLayerDefinition-objekt
- [Qgs25DRenderer](https://qgis.org/api/classQgs25DRenderer.html) – symbolrenderare för 2,5D
- [QgsGeometryGeneratorSymbolLayerV2](https://qgis.org/api/classQgsGeometryGeneratorSymbolLayerV2.html)
  - symbollager för geometrigenerering
- [QgsFeatureRequest.OrderByClause](https://qgis.org/api/classQgsFeatureRequest_1_1OrderByClause.html)
  - klass för att ange sorteringsordning för fält i objektförfrågningar
- [QgsFeatureRequest.OrderBy](https://qgis.org/api/classQgsFeatureRequest_1_1OrderBy.html)
  - prioriterad lista med sorteringsvillkor

### Nya gränssnittsklasser
#### Återanvändbara komponenter:
- [QgsExternalResourceWidget](https://qgis.org/api/classQgsExternalResourceWidget.html)
  
  – widget som visar en filsökväg med en knapp för dialogrutan ”Öppna fil” och vid behov visar bilder eller HTML-filer
- [QgsFileWidget](https://qgis.org/api/classQgsFileWidget.html) – widget för att välja en fil eller katalog
- [QgsLegendFilterButton](https://qgis.org/api/classQgsLegendFilterButton.html)
  
  – verktygsknapp för att aktivera eller inaktivera filtrering av teckenförklaringen efter kartans innehåll
- [QgsMapCanvasTracer](https://qgis.org/api/classQgsMapCanvasTracer.html)
  
  – en utökning av QgsTracer med ytterligare funktioner för kartdukar
- [Qgs25DRendererWidget](https://qgis.org/api/classQgs25DRendererWidget.html)
  - widget för inställning av en 2,5D-renderare
- [QgsColorWidgetAction](https://qgis.org/api/classQgsColorWidgetAction.html)
  - widgetåtgärd för att bädda in en färgväljare i en meny

#### Återanvändbara dialogrutor:
- [QgsStyleV2GroupSelectionDialog](https://qgis.org/api/classQgsStyleV2GroupSelectionDialog.html)
  - dialogruta för att gruppera markeringar i en stil
- [QgsGroupWMSDataDialog](https://qgis.org/api/classQgsGroupWMSDataDialog.html)
  - dialogruta för att ange egenskaper för en WMS-grupp
- [QgsOrderByDialog](https://qgis.org/api/classQgsOrderByDialog.html)
  - dialogruta för att ange fältens sorteringsordning

## QGIS Server
### Funktion: Parametern STARTINDEX i WFS-anropet GetFeature
`STARTINDEX` är standard i WFS 2.0, men en utökning för WFS 1.0 som har implementerats i QGIS Server.

Med `STARTINDEX` kan du hoppa över vissa objekt i resultatet. Tillsammans med `MAXFEATURES` gör det att du kan bläddra sida för sida i resultaten från WFS GetFeature. Observera att `STARTINDEX=0` betyder att du börjar med det första objektet utan att hoppa över något.

Funktionen utvecklades av [3Liz](http://3liz.com)
### Funktion: showFeatureCount i GetLegendGraphic
Lägg till den icke-standardiserade parametern **showFeatureCount** för att visa antalet objekt i teckenförklaringen. Aktivera den genom att ange **showFeatureCount** till *TRUE* eller *1*.

Funktionen kräver en simulerad X-server.

![bild72](images/entries/95f13aa3a1f4cb4ca8cbf7ce30e6bb278e6b9cd8.png.400x300_q85_crop.webp)

Funktionen utvecklades av [3Liz](http://3liz.com)
### Funktion: Alternativ för att undvika renderingsartefakter längs rutornas kanter
![bild73](images/entries/1ded32aa2bb962fde1b9f00b891b2a04406be621.png.400x300_q85_crop.webp)
### Funktion: Konfigurationskontroll i projektegenskaperna
För att underlätta konfigurationen av projekt för QGIS Server har en ny konfigurationskontroll lagts till i projektegenskaperna.

Kontrollen söker efter fel som:
- dubbla namn eller kortnamn som används som OWS-namn
- ogiltiga OWS-namn
- saknade kodningar för vektorlager

![bild74](images/entries/c548fc562785f400d3000e7ae1f61705c333026c.png.400x300_q85_crop.webp)

Funktionen finansierades av [Ifremer](http://wwz.ifremer.fr/institut_eng/)

Funktionen utvecklades av [3Liz](http://3liz.com)
### Funktion: WMS INSPIRE Capabilities
I projektegenskaperna kan användaren:
- aktivera INSPIRE Capabilities
- välja tjänstens språk bland 24 officiella EU-språk och 5 regionala språk
- välja scenario för tjänstens metadata och ange dess parametrar

WMS 1.3.0 Capabilities återspeglar INSPIRE-konfigurationen.

![bild75](images/entries/4ee445bcb5e9eab3fb9bf2eda8f9b1b81bbe21c0.png.400x300_q85_crop.webp)

Funktionen utvecklades av [3Liz](http://3liz.com)
### Funktion: Lägg till kortnamn för lager, grupper och projekt
Flera element har både ett **Name** och en **Title**. Namnet är en textsträng som används för kommunikation mellan maskiner, medan titeln är avsedd för människor. En datamängd kan till exempel ha den beskrivande titeln *Maximum Atmospheric Temperature* och begäras med det förkortade namnet *ATMAX*.

Användare kan redan ange en titel för lager och projekt. Namnet för webbtjänster (OWS: WMS, WFS, WCS) bygger på namnet i lagerträdet. Det namnet fungerar mer som en etikett för människor än som ett namn för kommunikation mellan maskiner.

För att användare ska kunna ange namn som en textsträng för kommunikation mellan maskiner lägger funktionen till:
- inmatningsfält för kortnamn i lageregenskaperna
- en WMS-datadialog för lagerträdsgrupper (kortnamn, titel, sammanfattning)
- inmatningsfält för kortnamn i projektegenskaperna
- en validerare med reguljärt uttryck `^[A-Za-z][A-Za-z0-9._-]*` för kortnamnsfältet, tillgänglig via en statisk metod
- lägg till ett TreeName-element i `fullProjectSettings`

Om ett kortnamn har angetts för lager, grupper och projekt använder QGIS Server det som lagernamn.

![bild76](images/entries/e2345455bda9f0ed3da5e1c2750d6e2239ab8a86.png.400x300_q85_crop.webp)

Funktionen utvecklades av [3Liz](http://3liz.com)
## Symbolik
### Funktion: Storleksguide för varierande linjebredd
![bild77](images/entries/1d891425b0e1b9927ced6aab3e0353aed92608de.png.400x300_q85_crop.webp)
### Funktion: Stöd för genomskinlighet i SVG-färgparametrar
SVG-filer som inte medföljer måste lägga till:

`fill-opacity="param(fill-opacity)"`

och

`stroke-opacity="param(outline-opacity)"`

för att aktivera stöd för genomskinlighet.

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Enkel duplicering av symbollager
En ny knapp för att duplicera har lagts till i dialogrutan för symbolegenskaper så att symbollager enkelt kan dupliceras.

![bild78](images/entries/a6e2ad682852a2fb8b635395ec75f83ef584621d.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: 2,5D-renderare
Det här tillför ett konfigurationsgränssnitt och en renderare som gör det enkelt att sätta ihop allt som behövs för en 2,5D-effekt.

Du kan konfigurera delar av stilen och få en lättanvänd grundinställning.

Eftersom varje del av systemet bygger på QGIS interna motor för rendering och symbolik finns det många detaljer att finjustera. För att få tillgång till alla möjligheter kan du efter skapandet byta till en graderad eller kategoriserad renderare eller en renderare med en enda symbol. Då får du full tillgång till stilinställningarna och kan anpassa dem efter dina behov.

**Funktionen utvecklades av**:
- Matthias Kuhn på [OPENGIS.ch](https://opengis.ch)

**Funktionen finansierades av**:
- Regionala rådet i Picardie
- ADUGA
- Ville de Nyon
- Wetu GIT cc

![bild79](images/entries/8d66f8838011e7bc8fae540d56bf9ef6db20db68.jpg.400x300_q85_crop.webp)
### Funktion: Ange renderingsordning för objekt
När objekt behöver renderas i en viss ordning kan du ange ordningen med ett valfritt uttryck.

Du kan konfigurera detta i lagrets symbolikinställningar med ett enkelt fält eller ett komplext uttryck.

Du kan också styra stigande eller fallande ordning och om NULL-värden ska komma först eller sist.

Om möjligt skickas begäran till databasen. Det beror på uttryckets komplexitet och lagrets dataleverantör. Om begäran inte kan skickas till databasen sker sorteringen lokalt.

2,5D-renderaren använder detta för att rendera objekt utifrån deras avstånd från ”kameran”.

Detta är också tillgängligt för insticksmodulerna:

    layer.getFeatures( QgsFeatureRequest().setOrderBy( 'name' ) ) -- alphabetical by name
    
**Funktionen utvecklades av**: Matthias Kuhn på [OPENGIS.ch](https://opengis.ch) **Funktionen finansierades av**: Regionala rådet i Picardie, ADUGA, Ville de Nyon, Wetu GIT cc

![bild80](images/entries/e06cf21a35e070a28ce5b3b98c92f2fb1c1b881d.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funktion: Symboler med geometrigenerator
Symboler med geometrigenerator låter dig använda uttrycksmotorn för att ändra geometrin före rendering eller till och med skapa nya geometrier vid rendering utifrån objektattribut.

Du kan använda alla slags rumsliga operatorer, som buffer, translate, intersect eller extrude, med attributbaserade parametrar enbart för renderingen utan att ändra källdatamängden.
### Exempel
#### Förskjut en geometri
Används för taket i 2,5D-renderaren

    translate( $geometry, 10, 10 )
    
#### Fyllnadsstil för polygonens kant
Det här skapar en polygon som motsvarar originalpolygonens kontur (exempelbild)

    difference( buffer( $geometry , 250 ), buffer( $geometry, -250 ) )
    
Olika symbollager kan innehålla olika geometrigeneratorer, vilket gör att flera versioner av en geometri kan visas samtidigt. 2,5D-renderaren är ett exempel på detta.

![bild81](images/entries/b06b6bc93644c051c13de162b45d9486b7af769a.png.400x300_q85_crop.webp)

Funktionen finansierades av Regionala rådet i Picardie, ADUGA, Ville de Nyon och Wetu GIT cc

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
## Användargränssnitt
### Funktion: Attributtabellen kan uppdateras
Det finns nu ett alternativ för att läsa in attributen på nytt i attributtabellen.

![bild82](images/entries/4623399cb1f63e2c6fa80c72a6aea17b6c63bb3e.png.400x300_q85_crop.webp)
### Funktion: Ange färger för renderaren och klassymbolerna direkt i teckenförklaringens snabbmeny
Menyn visar ett färghjul som låter dig redigera en symbols färg interaktivt utan att öppna någon dialogruta!

![bild83](images/entries/3159457a414ea61f8f40659af5c9561882a44fe1.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Redigera symboler i teckenförklaringen direkt från lagerträdet
En ny post, ”Redigera symbol”, läggs till i snabbmenyn för en underordnad post i renderarens teckenförklaring, till exempel en kategori i en kategoriserad renderare. När du väljer den öppnas en symbolredigerare där du kan redigera klassens symbol direkt. Det går mycket snabbare än att öppna lageregenskaperna och gå till stilfliken. Du kan också dubbelklicka på en underordnad post för att genast öppna symbolredigeraren.

![bild84](images/entries/e7b2447e329507f0b27e855111ffa038b1ccc353.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)
### Funktion: Visa eller dölj alla poster i teckenförklaringen via snabbmenyn
Du kan visa eller dölja alla symbolposter för kategoriserade, graderade eller regelbaserade lager via snabbmenyn för en post. Tidigare behövde du ändra varje post för sig.

![bild85](images/entries/c526cf9c28c92dde193490a2707c1fe2e0a58ea6.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson](http://nyalldawson.net)

{{<content-end >}}
