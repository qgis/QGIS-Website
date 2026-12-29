---
HasBanner: false
draft: false
releaseDate: '2022-10-21'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.28
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.28{#changelog328 }
![bild1](images/projects/19a3cf4af4fcad7ecec62560b72067b903097054.png)

Utgivningsdatum: 2022-10-21

QGIS 3.28 Firenze innehåller nya funktioner, ändringar av gränssnittet, bättre användbarhet och förbättrad integration med olika proprietära tjänster och databackändar. Utgåvan ska också föra in efterlängtade funktioner från tidigare utgåvor i långtidsstödet, enligt [QGIS färdplan](https://www.qgis.org/en/site/getinvolved/development/roadmap.html).

Startbilden visar en sällsynt karta över Firenze, eller Florens, från 1847 av Giuseppe Molini. Den vackert graverade kartan ritades ursprungligen 1731 av Florensarkitekten Ferdinando Ruggieri. Kartan är orienterad mot söder och täcker Florens gamla muromgärdade centrum på båda sidor om floden Arno. I det övre högra hörnet finns Florens liljesymbol. Kartan trycktes 1847 men utfördes i 1600-talsstil genom koppargravyr på tjockt, formgjutet papper. År 1847 stod Firenze inför en politisk omvandling. Ett år efter att den sällsynta kartan framställts gav storhertigen av Toscana, som svar på politiska demonstrationer i hela Florens, Toscana dess första författning.

En snabb översikt över alla nya funktioner finns i videon på YouTube <https://youtu.be/IEkOhQezQMk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/IEkOhQezQMk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Vi vill också rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete (eller finansierar andras insatser) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://qgis.org) och hjälpa till!

QGIS stöds av givare och stödmedlemmar. En aktuell lista över givare som bidragit ekonomiskt med stora och små belopp finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Om du vill bli officiell stödmedlem kan du läsa mer på sidan om stödmedlemskap. Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarträffar, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till alla våra sponsorer!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Inkompatibla ändringar
### Funktion: Bakåtkompatibilitet för projektsymbolisering med QGIS 3.16 och äldre tas bort
Tidigare QGIS-utgåvor skrev stora mängder kompatibilitetsobjekt i projektfilernas XML-struktur för att bevara symboliseringens bakåtkompatibilitet och låta QGIS 3.16 och äldre öppna filerna. Den kompatibiliteten har tagits bort i kommande utgåvor, vilket ger betydande optimeringar av projektfilernas struktur.
## Tid
### Funktion: Stöd för WMTS-lager med TIME-dimension i tidshanteraren
Förbättringen gör WMTS-lagrens tidsdimensioner tillgängliga i tidsramverket, så att lagren kan animeras och styras via tidsstyrenheten.

När en tidsdimension identifieras i ett WMTS-lager visas den inte längre på samma sätt som andra dimensioner. Bläddrarpanelen visar inte värdena och datakällhanteraren frågar inte längre efter ett tidsvärde när lagret läggs till. Lagren markeras i stället med en ny ikon för ”Rasterlager med tidsstöd” och läggs till utan att användaren anger något tidsvärde.

Precis som för WMS(T)-lager används tidsläget ”Automatiskt” som standard när ett WMTS-lager med tidsdimension läggs till. Lagret följer då tidsstyrenhetens aktuella intervall. I lagrets tidsegenskaper kan användaren välja ett statiskt tidsvärde genom att avmarkera ”Dynamisk tidsstyrning” och välja ett tillgängligt intervall under ”Fördefinierat datum”.

Det ger en enhetlig användarupplevelse för WMTS-lager med tidsstöd och WMS(T)-lager.

![bild3](images/entries/8f0a6c8e4850886732633ab76d5873dffd7746c4.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Kartverktyg
### Funktion: Tillåt markering av objekt i vektorrutlager
Stöd för att välja objekt från vektorrutlager har lagts till. Användare kan nu använda vanliga kartbaserade markeringsverktyg för att interaktivt välja objekt från dessa källor.

När ett vektorplattelager har en markering kan användaren:
- Kopiera objekten och klistra in dem i andra lager eller i ett tillfälligt lager
- Använda andra verktyg som arbetar med markeringar utan att redigera, till exempel ”Zooma till markerade objekt” och ”Panorera till markerade objekt”

Markeringar kan göras med alla interaktiva kartverktyg, till exempel efter rektangel, frihand, polygon eller radie. Alla kortkommandon för att lägga till, ta bort och skära med vektormarkeringar gäller också.

Objekt väljs på arbetsytans zoomnivå för plattorna. Markeringen finns kvar även om kartskalan ändras till en annan zoomnivå. Du kan alltså zooma in och välja ett litet eller detaljerat objekt och sedan zooma ut och fortfarande se det markerat på kartan.

Funktionen finansierades av Toitū Te Whenua Land Information New Zealand

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Användargränssnitt
### Funktion: Datakällhanteraren i ett eget fönster
Dialogrutan för datakällhanteraren är nu alltid icke-modal och alternativen för att ställa in detta har tagits bort. Dialogrutan fungerar nu som andra hanterarfönster i QGIS, till exempel stilhanteraren och layouthanteraren.

Datakällhanteraren behandlas som ett eget fönster som kommer till förgrunden när du trycker på knappen Datakällhanteraren.

![bild4](images/entries/9bbc312e9b1362ae660a9719c910ab209d3e8a55.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till åtgärden Visa i attributtabell i symbolernas snabbmeny
En ny åtgärd, ”Visa i attributtabell”, har lagts till i snabbmenyn för symbolklasser i teckenförklaringen. Den öppnar attributtabellen med ett filter för de objekt som hör till en viss symbolgrupp. Det förbättrar prestandan avsevärt för vissa datamängder, till exempel stora vektorlager från en extern källa.

![bild5](images/entries/8b43481bcab479b040b0a5ac5400ddc89c77dd0a.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Lägg till inställning för att dölja NULL-värden i identifieringsresultat
Verktyget ”Identifiera objekt” kan nu dölja NULL-värden i resultaten

![bild6](images/entries/f0c7217db5f0104999a3d87c2229010dcc62cb50.gif)

Funktionen finansierades av [Camptocamp](https://www.camptocamp.com/)

Funktionen utvecklades av [Ismail Sunni](https://github.com/ismailsunni)
## Symbolik
### Funktion: Styr GPS-positionsmarkören
En ny sida med allmänna GPS-alternativ har införts med inställningar för markörsymbolen för aktuell GPS-position och för om symbolen ska roteras efter GPS-riktningen.

![bild7](images/entries/411b2d3b0f1b180857eda6d4e0c73144f1aeee57.gif)

Funktionen finansierades av Tiwi Resources, Bush Heritage och Australian Wildlife Conservancy

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Nya former för ellipsmarkörer
Symbolstilarna för ellipsmarkörtypen omfattar nu ytterligare former:
- Femhörning
- Sexhörning
- Åttahörning
- Tredjedelscirkel
- Fjärdedelscirkel
- Stjärna

![bild8](images/entries/3e749b405f10a24f95665cd0ad3e1ea0f199811b.webp)

Funktionen finansierades av North Road

Funktionen utvecklades av [ZayneTomlins](https://github.com/ZayneTomlins)
## Etikettering
### Funktion: Lägg till stöd för fetstil, kursiv, teckenstorlek och teckensnitt i HTML-etiketter
Ytterligare HTML-taggar för formatering stöds nu vid etikettering och överallt där textåtergivaren används.

Följande taggar stöds:
- Teckensnitt
- Teckenstorlek
- Fetstil
- Kursiv

![bild9](images/entries/b49f780e98b4276b76cf3022b34da26dd4ed9d1f.webp)

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till alternativ för absoluta enheter för radhöjd
Tidigare angavs radhöjden alltid som multiplar av textens radavstånd. Nu går det att använda absoluta enheter, vilket är användbart när olika textstorlekar förekommer i samma dokument.

![bild10](images/entries/b413c593933bc197886a97919ae015880e119aa7.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Mesh
### Funktion: Lägg till alternativ för att läsa om nätrets tidsegenskaper
Alternativet ”Hämta alltid referenstid från datakällan” har lagts till för nätlager. När det är markerat läses referenstiden om från datakällan och tidsegenskaperna uppdateras automatiskt från filen när lagret läses in igen eller projektet öppnas på nytt.

I tidigare utgåvor uppdaterades inte lagrets tidsegenskaper när en nätlagerfils referenstid och tidsutbredning ändrades och lagret lästes in igen. Användaren behövde då manuellt välja ”Läs om från leverantören” på fliken Tid i lageregenskaperna.

![bild11](images/entries/8bf480abed6701e5535110f8069ba1f63ecf2de4.gif)

Funktionen utvecklades av [Vincent Cloarec](https://github.com/vcloarec)
## 3D-funktioner
### Funktion: 3D-effekt för omgivningsskuggning
En ny effekt för omgivningsskuggning finns för data i 3D-vyer och förbättrar uppfattningen av djup. Det är en efterbehandlingseffekt som även kan kombineras med eye dome lighting (EDL). Förenklat används objekt som kameran inte ser för att skugga närliggande element, vilket förbättrar kontrasten och gör objekten tydligare och lättare att skilja åt.

I konfigurationsmenyn för 3D-vyer finns ett nytt alternativ för att styra om omgivningsskuggning används. I dialogrutans avancerade avsnitt finns parametrar för finjustering:
- Radie: Avståndsgränsen för beräkning av omgivningsskuggning
- Intensitet: Effektens styrka, där högre värden gör bilden mörkare
- Tröskel för omgivningsskuggning: Antal närliggande punkter som måste vara skuggade för att effekten ska visas. Värden under 50 % gör resultatet mörkare men kan ge ett större skuggningsområde.

![bild12](images/entries/996b020346252bc10d87279d9e0cac766802c1d4.webp)

Funktionen utvecklades av [Martin Dobias och Belgacem Nedjima](https://github.com/wonder-sk)
## Punktmoln
### Funktion: Exportera punktmolnslager
Punktmolnslager kan nu exporteras till vektor- eller punktmolnsformat med valfri filtrering.

Format som stöds:
- Tillfälligt lager (minneslager)
- GeoPackage
- Shapefile
- DXF
- LAZ (kräver ett bygge med WITH_PDAL)
- Okomprimerade LAS-filer

Exporten stöder filtrering efter:
- Utbredning
- Z-intervall
- Begränsning av antalet exporterade punkter
- Rumslig filtrering med polygonlager

Det går också att ange referenssystem för utdata och omprojicera data.

![bild13](images/entries/9b7102f1bbd9286c16285a43158904395e56c4bc.webp)

Funktionen finansierades av delstaten Vorarlberg och den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Eye dome lighting för punktmoln på kartans 2D-arbetsyta
Effekten eye dome lighting finns nu för punktmoln i 2D-återgivare

![bild14](images/entries/99c16bf2efe3bdcf020a41ad088e29ec7437573e.webp)

Funktionen utvecklades av [Nedjima Belgacem](https://github.com/NEDJIMAbelgacem)
## Utskriftslayouter
### Funktion: Lägg till parametrarna FORCE_RASTER och IMAGE_COMPRESSION i PDF-algoritmerna
Parametrarna `FORCE_RASTER` och `IMAGE_COMPRESSION` har lagts till i de olika algoritmerna för ”Exportera utskriftslayout som PDF”, inklusive stöd för kartböcker och export till flera filer.

`FORCE_RASTER` kan inte användas tillsammans med `FORCE_VECTOR` och har företräde framför den.

![bild15](images/entries/06cc045f6a69f9caaacde8f8b3ead9e89f02af22.webp)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Uttryck
### Funktion: Nya variabler för uttryck om aktuellt objekt
Den nya variabelformen kan nu användas för att hänvisa till det aktuella objektet och dess attribut i uttryck.

Nya variabler:
- `@feature`: ersätter $currentfeature och innehåller det aktuella objektet
- `@id`: ersätter $id och innehåller det aktuella objektets ID
- `@geometry`: ersätter $geometry och innehåller det aktuella objektets geometri

Detta är ett steg mot att så småningom fasa ut funktionerna med det äldre `$`-formatet och ge uttryck en mer enhetlig form i stället för en oförutsägbar blandning av `@` och `$`.

Äldre funktioner och variabelreferenser fortsätter att fungera, sannolikt utan tidsgräns för kompatibilitet med äldre projekt. De kommer också tills vidare att visas i gränssnittet för att undvika förvirring.

![bild16](images/entries/b9666dee9322ba767162310e6958503e639d1148.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till funktionen shared_paths
Den nya funktionen `shared_paths` returnerar en samling med de sträckor som två indatageometrier har gemensamt. Sträckor i samma riktning finns i samlingens första element och sträckor i motsatt riktning i det andra. Själva sträckorna anges i den första geometrins riktning.

![bild17](images/entries/f02946a8f1e45527366c30e6d0ea5a4947c7f86a.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: make_valid och geom_to_array
Ytterligare funktioner har lagts till för:
- `make_valid`: reparerar felaktiga indatageometrier och returnerar de rättade geometrierna
- `geometries_to_array`: konverterar en geometrisamling till en array för enklare hantering och iteration

![bild18](images/entries/bc2bbd8d26e2ebb4fd7dc02f0ce7ec6460f3a3bc.webp)

Funktionen utvecklades av [Alex](https://github.com/roya0045)
### Funktion: Konkavt hölje
Den nya funktionen `concave_hull` finns nu i QGIS-uttryck (GEOS 3.11 eller senare)

![bild19](images/entries/e434b7356dc93f9c43fa3142c7f8f914a4aa5615.webp)

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Begär bekräftelse när uttrycksändringar förkastas
En ny bekräftelsedialog hindrar användare från att av misstag förkasta ändringar som ännu inte tillämpats i uttrycksredigerare. Den används i uttrycksbyggaren för strängar, uttrycksdialogrutan (epsilonikonen, till exempel för geometrigeneratorer eller förberäknade värden i modelldesignern) och det uttrycksbaserade filtret (Attributtabell \--> Avancerat filteruttryck).

![bild36](images/entries/cebe844ae2c28045a8b6e2e89cb2b40cdbbd38c6.webp)

Funktionen finansierades av [WhereGroup GmbH](https://wheregroup.com/)

Funktionen utvecklades av [Johannes Kröger](https://github.com/kannes)
## Datahantering
### Funktion: Begär bekräftelse när objekt tas bort
En ny bekräftelsedialog visas som standard när användaren utför en åtgärd som skulle ta bort poster, till exempel med Del eller en åtgärd i verktygsfältet. Det minskar risken för oavsiktlig borttagning. Antalet objekt visas nu även i meddelandet och fortfarande i namnlisten, så att det blir tydligare hur många som tas bort.

Tidigare visades liknande frågor bara när vissa objekt låg utanför kartans arbetsyta eller när borttagningen även tog bort underordnade relationsobjekt. Frågan är nu aktiverad som standard och kan stängas av med kryssrutan ”Visa inte detta meddelande igen”.

![bild20](images/entries/677952561ec24d417a74cf46842a6c52aec49587.webp)

Funktionen finansierades av [Schweiz QGIS-användargrupp](https://www.qgis.ch/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Metadata och metasökning
### Funktion: Sökning och lagring via dataleverantörer för lagermetadata
Delar av initiativet [QEP #250 ”Database metadata storage”](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/250) har implementerats, inklusive ett nytt API för lagermetadata och grafiska komponenter.

Följande dataleverantörer och format stöds för lagring och hantering av lagermetadata i QGIS:
- GPKG (stödet fanns redan och har införlivats i det nya API:et)
- PostgreSQL
- PostgreSQL-raster

En ny flik för sökning i lagermetadata finns också i datakällhanteraren, och interaktiv sökning i lagermetadata är tillgänglig via QGIS sökfält.

![bild21](images/entries/17fc26636b3c1fe423ec8f715e69365495519add.webp)

Funktionen finansierades av ARPA Piemonte

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Bearbetning
### Funktion: Stöd för fast precision i vissa bearbetningsverktyg
Vissa bearbetningsverktyg har fått en avancerad parameter för [fast precision](https://blog.cleverelephant.ca/2020/12/waiting-postgis-31-3.html#fixed-precision-overlay) i GEOS 3.9.0 eller senare. Parametern finns bland de avancerade parametrarna som ”Rutnätsstorlek” och stöds för närvarande i följande verktyg:
- Överlappning
- Skärning
- Differens
- Symmetrisk differens
- Union

![bild22](images/entries/b2ef315dc1013852d3316023c62af5ff06626e93.webp)

Funktionen finansierades av Orange Telecom FR

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Förbättrade algoritmer för \"Gör giltig\"
QGIS kan nu använda de nyare, förbättrade metoderna i GEOS 3.10 och senare för att validera och reparera objektgeometrier.

![bild23](images/entries/4b320e5bad078f1a0eb23fe958d86e330b08c10e.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Standardalternativ för att visa antalet objekt i bearbetningens vektorutdata
En ny inställning, `Show feature count for output vector layers`, finns tillgänglig. Den är avstängd som standard av prestandaskäl och aktiverar automatiskt alternativet \"show feature count\" för utdata som läses in från QGIS bearbetningsverktyg. Användarna får då en första uppfattning om vad de kan förvänta sig av en bearbetningsalgoritm.

![bild24](images/entries/e804b2accbcf155f4db2ea4024bd89ed5883097f.webp)

Funktionen utvecklades av [Germap](https://github.com/gacarrillor)
### Funktion: Lägg till alternativ för export av relationer i algoritmen för lagerpaketering
Bearbetningsverktyget \"Package Layers\" kan nu följa projektets relationer och exportera relaterade tabeller både uppåt och nedåt i hierarkin, med hänsyn till valda objekt.

![bild25](images/entries/26076b13de92a8ac2a1fea1511e03776c1aeae13.webp)

Funktionen finansierades av ARPA Piemonte

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Lägg till parametern \"Offset\" i \"Drape\"-algoritmerna
Lägger till parametern \"Offset\" i algoritmerna \"Drape (set Z value from raster)\" och \"Set M value from raster\". Förskjutningsvärdet adderas algebraiskt till bandvärdena efter att \"Scale factor\" har tillämpats.

![bild26](images/entries/78e9cb5b82c872604fc3616c2c7b3772e7d26bef.webp)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Program- och projektalternativ
### Funktion: Ändrade inställningar för visning av projektkoordinater och bäring
Alternativen för visning av koordinater och bäring i projektinställningarna har uppdaterats enligt följande:
- Kartans enheter (samma beteende som i tidigare versioner)
- Kartans geografiska koordinater (ändrat beteende)
- Anpassade projektionsenheter (ny typ)

Det äldre alternativet Geografiska (latitud/longitud) visade värden i kartans koordinatreferenssystem (KRS) *om* det var geografiskt. Annars transformerades koordinaterna till ett fast angivet KRS, WGS84.

Det uppdaterade alternativet Kartans geografiska koordinater (grader) ersätter den äldre metoden. Det visar värden i kartans KRS *om* detta är geografiskt. Annars används det interna API:et `QgsCoordinateReferenceSystem::toGeographicCrs()` för att transformera koordinaterna till kartans tillhörande geografiska KRS. Det är användbart i flera sammanhang, till exempel vid analys av andra himlakroppar än jorden.

Den nya typen Anpassade projektionens enheter använder WGS84 som standard och låter användaren välja valfritt koordinatreferenssystem (KRS) för visning av koordinater.

![bild27](images/entries/7af6704f72373fec3c1e9c212366fd3d8cfa0218.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Stöd för \"användardefinierade\" teckensnitt och automatisk hämtning av fritt licensierade teckensnitt
En ny panel, \"Fonts\", har lagts till i inställningsdialogrutan och stöder följande funktioner:
- Användare kan fylla i en lista över automatiska typsnittsersättningar som tillämpas när projekt eller stilar läses in. Det underlättar användning av projekt och stilar i olika operativsystem, till exempel genom att ersätta \"Arial\" med \"Helvetica\".
- Användare kan nu lägga TTF- eller OTF-typsnitt i undermappen \"fonts\" i sin användarprofil. Typsnitten läses automatiskt in när QGIS startar. Det gör det möjligt att använda typsnitt utan att installera dem på operativsystemnivå, vilket ofta är spärrat i företagsmiljöer. Inställningspanelen Fonts visar alla installerade användartypsnitt och låter användaren hantera och ta bort dem
- Ett API finns för andra verktyg, exempelvis insticksmoduler och andra klienter, så att de kan ange ytterligare mappar med användartypsnitt som ska genomsökas när QGIS startar
- Automatisk hämtning av saknade typsnitt stöds nu under vissa förutsättningar. Om en användare öppnar ett projekt eller en stil, eller försöker läsa in ett vektorkakellager som hänvisar till typsnitt som saknas, kontrolleras en fast lista över fritt licensierade typsnitt som kan hämtas via URL. Om typsnittet finns där kan det automatiskt hämtas till användarens typsnittskatalog och användaren informeras om licensen. I panelen Fonts kan detta beteende stängas av.

![bild28](images/entries/77e17395ccb70e466ad4c5a80675ad0ff8ec070e.gif)

Funktionen finansierades av Toitū Te Whenua Land Information New Zealand

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Bläddraren
### Funktion: Upptäck relationer för OGR-lager och visa dem i QGIS webbläsarpanel
Funktionen Projektegenskaper → Relationer → Upptäck relationer stöder nu OGR-lager med relationer, till exempel GeoPackage (via tillägget för relaterade tabeller) och ESRI File Geodatabases.

I QGIS webbläsarpanel går det nu att visa detaljerad relationsinformation för dessa datakällor.

![bild29](images/entries/11c3f493eff806b4eccbf9af27c96894ea3223a3.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ändrat användargränssnitt för att skapa GeoPackage och ESRI File Geodatabase
Åtgärden \"New ESRI File Geodatabase\" har lagts till i snabbmenyn för kataloger i QGIS webbläsare. För GDB-filer finns också en ny åtgärd, \"vacuum\". Kräver GDAL 3.6 eller senare

När ett nytt GeoPackage skapas från samma meny skapas nu genast en tom GPKG-fil. Tidigare öppnades som standard en dialogruta för att skapa en tabell, vilket krävde att användaren skapade en tabell eller angav tillfälliga data.

<https://user-images.githubusercontent.com/1829991/178902332-0e112e73-0140-45b9-84bf-fc7875cb7b98.gif>

![bild30](images/entries/7a0e8f73e24aa061244e30d6bf1b8154e5eebce4.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tillåt dra och släpp av vektorlager till OGR-databasdataset som inte är GPKG
QGIS tillåter nu att vektorlager dras och släpps mellan OGR-databasdataset som inte lagras i GPKG-format. Ett lager kan till exempel dras till en GDB för att importera datasetet till geodatabasen

![bild31](images/entries/c1c17d31db79a4beaab864daf13257e6e7ed0ba0.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Hantera fältdomäner för OGR-källor som inte är GPKG
QGIS webbläsare stöder nu fler funktioner för OGR-databaser som inte använder GPKG-format, däribland att skapa och lista fältdomäner samt att skapa tabeller. Det innebär att användare kan hantera fältdomäner och skapa nya tabeller i en befintlig ESRI File Geodatabase direkt i QGIS webbläsargränssnitt.

![bild32](images/entries/cc1f815593c28352dffaad020061004db91f8ded.webp)

Funktionen finansierades av Provincie Gelderland

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Dataleverantörer
### Funktion: Ange sessionsroll för PostgreSQL-anslutningar
Inställningen `session_role` kan nu anges för PostgreSQL-anslutningar för att ställa in användaridentifieraren för den aktiva SQL-sessionen. Behörighetskontroller för SQL-kommandon utförs då med den angivna rollen.

Det är särskilt användbart när ägarskapet för nya objekt (tabeller, vyer, funktioner med mera) automatiskt ska tilldelas gruppen `session_role` och ägarskapet och tillhörande rättigheter ska delas med alla medlemmar i gruppen.

Den angivna `session_role` måste vara en roll som den aktuella sessionsanvändaren är medlem i. Om användaren är superanvändare kan valfri roll väljas.

Funktionen finansierades av [3liz](https://3liz.com/)

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
### Funktion: Lägg automatiskt till relaterade tabeller när lager från GDAL-dataset med inbäddad relationsinformation läggs till
För GDAL-format med inbäddad relationsinformation kan QGIS nu upptäcka relationer när en tabell läggs till och genast lägga till alla relaterade tabeller i det aktuella projektet, om de inte redan finns där. När dessa lager läggs till konfigurerar QGIS också automatiskt motsvarande relationer.

Detta fungerar för alla format som stöder GDAL:s relations-API, däribland:
- GeoPackage (via tillägget för relaterade tabeller)
- ESRI FileGDB/OpenFileGDB
- ESRI Personal Geodatabase
- SQLite/SpatiaLite.

Funktionen finansierades av Uppsala universitet

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för delmängdssträngar (filter) för ArcGIS REST-lager
Detta kan **avsevärt** förbättra prestandan för stora lager!

Funktionen finansierades av [Naturstyrelsen and Miljøstyrelsen, Danish Ministry of Environment](https://eng.naturstyrelsen.dk/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Abstrakt databasleverantör för namnbyte av fält
Gränssnittet `QgsAbstractDatabaseProviderConnection` har utökats med stöd för namnbyte av fält och implementerats för OGR-anslutningar. Befintliga fält i databasanslutningar som stöds kan nu byta namn via QGIS webbläsargränssnitt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: WFS utför binära rumsliga operationer i uttryck på servern
QGIS kunde tidigare utföra uttrycksfilter med binära rumsliga operationer på servern när geometrin angavs som WKT eller i GML-format. Ändringen omvandlar geometrin från en statisk variabel i uttrycket till ett OGC-filter. WFS-URL:en skapas sedan genom att kombinera en begränsningsruta, lagerfiltret och filtreringsuttrycket.

En objektförfrågan beräknar uttrycket i förväg för att avgöra om det kan köras på servern. Det lagras sedan i `QgsBackgroundCachedSharedData`, där en ny hämtning utlöses.

Om en filterförfrågan inte är en ren binär rumslig operation utvärderas den inte på servern.

Funktionen finansierades av kantonen Schaffhausen

Funktionen utvecklades av [signedav](https://github.com/signedav)
### Funktion: Redigera ArcGIS REST-lager
QGIS stöder nu redigering av lager på ArcGIS Feature Server, exempelvis lager som finns på ArcGIS Online. Om användaren har rätt behörighet att redigera ett lager blir QGIS inbyggda verktyg tillgängliga för redigering av lagret. Följande åtgärder stöds:
- Ta bort objekt
- Lägg till nya objekt
- Krökta geometrier (stöds endast av ArcGIS Enterprise Server, eftersom [ArcGIS Online för närvarande saknar stöd för kurvor](https://support.esri.com/en/technical-article/000014684))
- Ändra befintliga objekt
- Ändra attribut (skapa fält, ta bort fält, skapa attributindex)

Funktionen finansierades av [Naturstyrelsen and Miljøstyrelsen, Danish Ministry of Environment](https://eng.naturstyrelsen.dk/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läs automatiskt in rasterunderlager från vektorkakelstilar
När en ny vektorkakelskälla läses in i ett projekt läses även eventuella rasterunderlager i den tillhörande Mapbox GL-stilen in i projektet med konverterade stilar.

Åtgärdar <https://github.com/qgis/QGIS/issues/46593>

![Peek 2022-06-20 12-31](https://user-images.githubusercontent.com/1829991/174514930-77887a1d-4679-49a2-9ff0-7c360bc0fc01.gif)

Funktionen finansierades av Toitū Te Whenua Land Information New Zealand

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till WMS-lager individuellt
I tidigare versioner lästes de valda lagren från WMS-servrar in i QGIS som ett enda projektlager. Den nya funktionen har en valfri kryssruta för att läsa in vart och ett av de valda WMS-lagren som ett separat projektlager.

![bild34](images/entries/2685710315d58fc03e1557e3381a41fdd8eb5a02.gif)

Funktionen finansierades av [Camptocamp](https://www.camptocamp.com/)

Funktionen utvecklades av [Ismail Sunni](https://github.com/ismailsunni)
### Funktion: Spara projekt via Oracles databasleverantör
QGIS stöder nu att projekt sparas i Oracle-databaser.

![bild35](images/entries/6a575714dfc905211f3518a4f5f3803c32e8afa9.webp)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## QGIS Server
### Funktion: Inställningsvariabeln QGIS_SERVER_ALLOWED_EXTRA_SQL_TOKENS
Den nya funktionen gör det möjligt att ange ytterligare token som får användas i en WMS FILTER-definition. Listan över godkända token är för närvarande ganska kort. Med inställningen kan systemadministratörer enkelt utöka den.

Funktionen finansierades av Zweckverband Grevesmühlen

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Öppna lager skrivskyddat med QGIS Server
Den nya miljövariabeln `QGIS_SERVER_FORCE_READONLY_LAYERS` tvingar QGIS Server att öppna lager skrivskyddat.

Detta omfattar flera underliggande API-ändringar för att stödja skrivskyddad konfiguration vid skapande av dataleverantörer samt för projektstruktur och lageregenskaper.

Funktionen finansierades av [Ifremer](https://wwz.ifremer.fr/)

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
## Insticksmoduler
### Funktion: Ändrat beteende för automatisk uppdatering av insticksmoduler
Ändringen flyttar den gamla inställningsnyckeln `app/plugin_installer/checkOnStart` till `plugins/automatically-check-for-updates` och aktiverar automatiska kontroller som standard.

Syftet är att alla befintliga QGIS-användare ska få det nya standardbeteendet, där uppdateringar av insticksmoduler kontrolleras vid start, högst en gång var tredje dag.

Genom att informera alla användare när insticksmoduler bör uppdateras blir det lättare att snabbt få tillgång till felrättningar i dem och använda QGIS.

**Företagsanvändare som har anpassat inställningen i sina installationer behöver anpassa sina skript till den nya inställningsnyckeln.**

Dessutom har alternativet för att styra antalet dagar mellan kontrollerna vid start tagits bort. Intervallet är nu fastställt till 3 dagar.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Programmerbarhet
### Funktion: Lägg till tidshantering för kartor i QGIS Quick
En ny implementation gör att Canvas och Map Settings i [QGIS Quick](https://api.qgis.org/api/qgsquick.html) kan hantera tidsfunktioner.

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Ny kommandoradsparameter för py-args
När QGIS körs från kommandoraden med parametern `--code` gör det nya verktyget `--py-args` det möjligt att skicka argument till Pythontolken.

Argument mellan `--py-args` och `--` skickas till Pythontolken och ignoreras av QGIS. När följande kommando används gäller alltså följande:

    qgis --code /home/user/example.py --py-args --specialScriptArguments "arg1" 'arg2' -- layer1 layer2
    
Skriptet `example.py` får `--specialScriptArguments`, `arg1` och `arg2` som systemargument via Pythontolken, medan QGIS hanterar `layer1` och `layer2` som vanligt och läser in dem som kartlager

Funktionen finansierades av Landesamt für Vermessung und Geoinformation Vorarlberg

Funktionen utvecklades av [Damiano Lombardi](https://github.com/domi4484)
## Viktiga rättelser
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| GetPrint-begäran för en atlasmall följer inte projektets skalor | [#49900](https://github.com/qgis/QGIS/issues/49900) | [PR #50199](https://github.com/qgis/QGIS/pull/50199) | [PR #50214](https://github.com/qgis/QGIS/pull/50214) |
| Heltalsposter i attributtabellen visas inte på grund av fönsterstorleken | [#50181](https://github.com/qgis/QGIS/issues/50181) | [PR #50201](https://github.com/qgis/QGIS/pull/50201) | Rekommenderas inte |
| Fältnamn och displayName blandas ihop i begäran och svar för WFS3-samlingar | [#49399](https://github.com/qgis/QGIS/issues/49399) | [PR #50203](https://github.com/qgis/QGIS/pull/50203) | Rekommenderas inte |
| QGIS Server WMS GetFeatureInfo utvärderar inte uttrycket represent_value i karttipset | [#30719](https://github.com/qgis/QGIS/issues/30719) | [PR #50216](https://github.com/qgis/QGIS/pull/50216) | [PR #50223](https://github.com/qgis/QGIS/pull/50223) |
| \"evaluate default value on providers side\" blockerar infogning i en tabell i schemat med automatisk ökning | [#50168](https://github.com/qgis/QGIS/issues/50168) | [PR #50230](https://github.com/qgis/QGIS/pull/50230) | [PR #50333](https://github.com/qgis/QGIS/pull/50333) |
| QGIS svarar inte när sidstorleken anges i fälten för anpassad bredd eller höjd | [#50104](https://github.com/qgis/QGIS/issues/50104) | Kan inte återskapa felet |  |
| \"Add Directory...\" lägger först till filer från den tidigare valda katalogen och därefter från rätt katalog. | [#50055](https://github.com/qgis/QGIS/issues/50055) | [PR #50232](https://github.com/qgis/QGIS/pull/50232) | [PR #50241](https://github.com/qgis/QGIS/pull/50241) |
| Panelen för lagerstil och lagerpanelen visar olika synlighetsinställningar för lagerstilen | [#49998](https://github.com/qgis/QGIS/issues/49998) | Kan inte återskapa felet |  |
| Krasch när dialogrutan Alternativ öppnas efter byte av språkinställning | [#50239](https://github.com/qgis/QGIS/issues/50239)9 | [PR #50263](https://github.com/qgis/QGIS/pull/50263) | Behövs inte |
| Inte rapporterat API-fel för MSSQL-anslutningar | Ej rapporterat | [PR #50194](https://github.com/qgis/QGIS/pull/50194) | [PR #50454](https://github.com/qgis/QGIS/pull/50454) |
| Verktygen Identifiera och Markera fungerar inte med geometribaserade frågelager | [#50242](https://github.com/qgis/QGIS/issues/50242) | Kan inte återskapa felet |  |
| Problem när SLD-filen läses in på nytt i QGIS | [#50152](https://github.com/qgis/QGIS/issues/50152) | [PR #50266](https://github.com/qgis/QGIS/pull/50266) | I kö |
| Rapporterades inte: algoritmen splitwithlines körs i en oändlig loop | Ej rapporterat | [PR #50279](https://github.com/qgis/QGIS/pull/50279) | Rekommenderas inte |
| Bearbetningsalgoritmen ”Dela med linjer” delar inte polygonen | [#50227](https://github.com/qgis/QGIS/issues/50227) | Inget fel |  |
| Uttryck delar inte upp strängar i flera rader | [#49666](https://github.com/qgis/QGIS/issues/49666) | [PR #50295](https://github.com/qgis/QGIS/pull/50295) | [PR #50455](https://github.com/qgis/QGIS/pull/50455) |
| Problem med export av komplex SLD | [#42348](https://github.com/qgis/QGIS/issues/42348) | [PR #50342](https://github.com/qgis/QGIS/pull/50342) | [PR #50354](https://github.com/qgis/QGIS/pull/50354) |
| Felaktig tolkning av färgopacitet i SLD | [#44657](https://github.com/qgis/QGIS/issues/44657) | Inget fel |  |
| Fel etikettstorlek vid export och import av SLD | [#35561](https://github.com/qgis/QGIS/issues/35561) | [PR #50347](https://github.com/qgis/QGIS/pull/50347) | Behövs inte |
| Vid export av SLD saknas fill-opacity | [#33376](https://github.com/qgis/QGIS/issues/33376) | [PR #50349](https://github.com/qgis/QGIS/pull/50349) | [PR #50436](https://github.com/qgis/QGIS/pull/50436) |
| SpatiaLite – tillagt objekt försvinner, attributdialogrutan visar inte obligatoriska fält | [#50523](https://github.com/qgis/QGIS/issues/50523) | [PR #50573](https://github.com/qgis/QGIS/pull/50573) | I kö |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ett objekt utan geometri saknas vid GML-import | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Olämpligt |
| WFS/QgsOapifProvider tar inte hänsyn till pageSize från dialogrutan | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Behövs inte |
| \[WFS\] Lagret läggs felaktigt till som en geometrisamling med blandade typer | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: namnrymdsprefix saknas för geometri- och attributelement i FILTER för WFS GetFeature-begäran | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Bearbetning\] Rätta skrivfel i namnet på utjämningsparametern i gdal_grid-algoritmerna | Ej rapporterat | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| WFS-klienten visar fel CRS | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| QGIS fungerar inte korrekt med WFS 2.0.0 i kombination med srsName i OGC:s HTTP-URI-format (till exempel <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [PR #50281](https://github.com/qgis/QGIS/pull/50281) | [PR #50386](https://github.com/qgis/QGIS/pull/50386) |
| QGIS ignorerar fält som ärvs från överordnad objekttyp i WFS 2.0-tjänster | [#42660](https://github.com/qgis/QGIS/issues/42660) | [PR #50300](https://github.com/qgis/QGIS/pull/50300) | Olämpligt |
| Inläsning och visning av CADRG/NITF-data går långsammare än tidigare | [#49439](https://github.com/qgis/QGIS/issues/49439) | [PR #50302](https://github.com/qgis/QGIS/pull/50302) | [PR #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: mindre korrigering för att undvika varningar med nyare GDAL-versioner | Ej rapporterat | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Behövs inte |
| QGIS 3.24.1 (Windows) förstör mitt VRT-rastermosaiklager | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328)Buggrubrik |
| \-- | \-- | \-- | \-- |
| Ett objekt utan geometri saknas vid GML-import | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Olämpligt |
| WFS/QgsOapifProvider tar inte hänsyn till pageSize från dialogrutan | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Behövs inte |
| \[WFS\] Lagret läggs felaktigt till som en geometrisamling med blandade typer | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: namnrymdsprefix saknas för geometri- och attributelement i FILTER för WFS GetFeature-begäran | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Bearbetning\] Rätta skrivfel i namnet på utjämningsparametern i gdal_grid-algoritmerna | Ej rapporterat | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| WFS-klienten visar fel CRS | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| QGIS fungerar inte korrekt med WFS 2.0.0 i kombination med srsName i OGC:s HTTP-URI-format (till exempel <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [PR #50281](https://github.com/qgis/QGIS/pull/50281) | [PR #50386](https://github.com/qgis/QGIS/pull/50386) |
| QGIS ignorerar fält som ärvs från överordnad objekttyp i WFS 2.0-tjänster | [#42660](https://github.com/qgis/QGIS/issues/42660) | [PR #50300](https://github.com/qgis/QGIS/pull/50300) | Olämpligt |
| Inläsning och visning av CADRG/NITF-data går långsammare än tidigare | [#49439](https://github.com/qgis/QGIS/issues/49439) | [PR #50302](https://github.com/qgis/QGIS/pull/50302) | [PR #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: mindre korrigering för att undvika varningar med nyare GDAL-versioner | Ej rapporterat | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Behövs inte |
| QGIS 3.24.1 (Windows) förstör mitt VRT-rastermosaiklager | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault](https://www.spatialys.com/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS hämtar inte sekvensen från PostGIS i version 3.26 | [#49463](https://github.com/qgis/QGIS/issues/49463) | [PR #50247](https://github.com/qgis/QGIS/pull/50247) | Ingen ändring behövs |
| SVG återges inte för SVG-markörsymbolen | [#50208](https://github.com/qgis/QGIS/issues/50208) | Kan inte åtgärdas, problemet ligger i Qt |  |
| Om alternativet \"estimated metadata\" är markerat fungerar inte objekträkningen för tabeller/PostGIS | [#46790](https://github.com/qgis/QGIS/issues/46790) | [PR #50256](https://github.com/qgis/QGIS/pull/50256) | [PR #50425](https://github.com/qgis/QGIS/pull/50425) |
| Variabel rasterbildskälla fungerar inte i layouten | [#47981](https://github.com/qgis/QGIS/issues/47981) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Bildrutan i utskriftslayouten återgår till SVG | [#38031](https://github.com/qgis/QGIS/issues/38031) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Bilden i layouten kan inte ändras från SVG till rasterbild | [#37804](https://github.com/qgis/QGIS/issues/37804) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| QgsOptionsPageWidget – helpKey och helpSearchPath fungerar inte | [#49421](https://github.com/qgis/QGIS/issues/49421) | [PR #50282](https://github.com/qgis/QGIS/pull/50282) | [PR #50330](https://github.com/qgis/QGIS/pull/50330) |
| Programmet låser sig när attributtabellen för WFS öppnas från en HTTPS-server med SSL-undantag | [#42615](https://github.com/qgis/QGIS/issues/42615) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | Ingen korrigering behövs |
| Nyhetsflödet läses inte in vid användning av MSI-installationsprogrammet | [#49097](https://github.com/qgis/QGIS/issues/49097) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | Ingen korrigering behövs |
| .ci/run_tests.sh: test_core_networkaccessmanager (tidsgräns överskriden) | [#50234](https://github.com/qgis/QGIS/issues/50234) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) |  |
| SVG-symboler gör programmet märkbart långsamt i nyare QGIS-versioner (testat i 3.22.7, 3.22.8 och 3.22.10). Det händer inte i version 3.4. | [#49818](https://github.com/qgis/QGIS/issues/49818) | Återkoppling, osäkert om det är ett fel |  |
| Tom rullgardinsmeny för alternativ på fliken Frågelogg | [#50403](https://github.com/qgis/QGIS/issues/50403) | [PR #50527](https://github.com/qgis/QGIS/pull/50527) | Ingen korrigering behövs |
| Bygget misslyckas med WITH_POSTGRESQL=OFF | [#50075](https://github.com/qgis/QGIS/issues/50075) | Återkoppling |  |
| Bygget misslyckas med WITH_GSL=OFF | [#50076](https://github.com/qgis/QGIS/issues/50076) | [PR #50555](https://github.com/qgis/QGIS/pull/50555) |  |
| QGIS master exporterar utanför layoutens gränser | [#48624](https://github.com/qgis/QGIS/issues/48624) | Kan inte åtgärdas, problemet ligger i Qt |  |
| Layoutinnehåll flödar utanför kartfönstrets kant | [#49638](https://github.com/qgis/QGIS/issues/49638) | Kan inte åtgärdas, problemet ligger i Qt |  |
| Programmet låser sig med ett virtuellt fält när \$area används som parameter i sum | [#49589](https://github.com/qgis/QGIS/issues/49589) | [PR #50533](https://github.com/qgis/QGIS/pull/50533) | [PR #50565](https://github.com/qgis/QGIS/pull/50565) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces](https://oslandia.com/)
### Funktion: Felrättningar av Paul Blottiere
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server WFS 1.1.0 GetFeature-svar – egenskaper med xsi:nil=\"true\" | [#45243](https://github.com/qgis/QGIS/issues/45243) | [PR #50495](https://github.com/qgis/QGIS/pull/50495) |  |
| Det går inte att flytta etiketter | [#47542](https://github.com/qgis/QGIS/issues/47542) | Kan inte återskapa felet |  |
| Hjälplagring och borttagna lager | [#44667](https://github.com/qgis/QGIS/issues/44667) | [PR #50479](https://github.com/qgis/QGIS/pull/50479) | Rekommenderas inte |
| Parametern OPACITIES hanteras inte för vektorrutlager i GetMap/GetPrint | [#50364](https://github.com/qgis/QGIS/issues/50364) | [PR #50374](https://github.com/qgis/QGIS/pull/50374) | [PR #50539](https://github.com/qgis/QGIS/pull/50539) |
| Korrigerar loggmeddelanden när ett jobbfel inte gäller något specifikt lager | Ej rapporterat | [PR #50372](https://github.com/qgis/QGIS/pull/50372) | Behövs inte |
| Etiketter: Den datadefinierade åsidosättningen av \"Show Label\" kräver alltid alternativet för hjälplagring | [#47993](https://github.com/qgis/QGIS/issues/47993) | [PR #50496](https://github.com/qgis/QGIS/pull/50496) | [PR #50538](https://github.com/qgis/QGIS/pull/50538) |
| Fälten för rotation eller förskjutning i hjälplagringen visas som standard för symboler, men inte för etiketter | [#28548](https://github.com/qgis/QGIS/issues/28548) | [PR #50498](https://github.com/qgis/QGIS/pull/50498) |  |
| Förbättra urvalet av rasteröversikter i PostGIS | Ej rapporterat | [PR #50554](https://github.com/qgis/QGIS/pull/50554) | [PR #50575](https://github.com/qgis/QGIS/pull/50575) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Paul Blottiere](https://hytech-imaging.fr/)
### Funktion: Felrättningar av Sandro Santilli
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Krasch när insticksmodulen offline-editing-core-plugin konverterar ett projektlager med en tom polygon till offlineläge | [#50466](https://github.com/qgis/QGIS/issues/50466) | [PR #50577](https://github.com/qgis/QGIS/pull/50577) |  |
| Rensa den tillfälliga konfigurationssökvägen för Pythontester när det begärs | [#48884](https://github.com/qgis/QGIS/issues/48884) | [PR #50608](https://github.com/qgis/QGIS/pull/50608) |  |
| Ta med typnamnet i meddelandet om valideringar av qfield som inte stöds | Ej rapporterat | [PR #50589](https://github.com/qgis/QGIS/pull/50589) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Sandro Santilli (strk)](https://strk.kbt.io/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Rätta en regression i beräkningen av kolumnbrytningar i teckenförklaringar | [#42672](https://github.com/qgis/QGIS/issues/42672) | [PR #50597](https://github.com/qgis/QGIS/pull/50597) | Olämpligt \-- för riskabelt |
| Rätta spårning som misslyckas när lagrets CRS skiljer sig från kartans CRS | [#49247](https://github.com/qgis/QGIS/issues/49247) | [PR #50612](https://github.com/qgis/QGIS/pull/50612) | Behövs inte |
| Visa endast tillgängliga CRS i WMS-kontrollen för lagerval | [#45918](https://github.com/qgis/QGIS/issues/45918) | [PR #50572](https://github.com/qgis/QGIS/pull/50572) | Behövs inte |
| Vissa överlagringsalgoritmer skapar flerpunktsgeometrier, men utdatalagret innehåller enstaka punkter, vilket orsakar infogningsfel | [#49456](https://github.com/qgis/QGIS/issues/49456) | [PR #50567](https://github.com/qgis/QGIS/pull/50567) | [PR #50641](https://github.com/qgis/QGIS/pull/50641) |
| Åtgärda saknad information i kraschrapporter på Windows | [#50472](https://github.com/qgis/QGIS/issues/50472) | [PR #50595](https://github.com/qgis/QGIS/pull/50595) | Behövs inte |
| Rätta regressionen där attributtabellernas dialogrutor inte öppnas som fristående fönster med egna poster i aktivitetsfältet | [#49286](https://github.com/qgis/QGIS/issues/49286) | [PR #50594](https://github.com/qgis/QGIS/pull/50594) | Behövs inte |
| \[Georefererare\] Rätta att alternativ ignoreras när \"create world file only\" är aktivt | [#49331](https://github.com/qgis/QGIS/issues/49331) | [PR #50566](https://github.com/qgis/QGIS/pull/50566) | Behövs inte |
| Se till att identifieringsverktyget använder rätt etiketter för x/y-värden när projektets koordinataxlar är ordnade som y/x | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Behövs inte |
| Se till att koordinatvisningen i statusfältet uppdateras genast när motsvarande inställningar ändras och att verktygstipset stämmer med värdena i widgeten | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Behövs inte |
| Rätta återgivningen av linjesträngar med NaN-värden för z | [#50510](https://github.com/qgis/QGIS/issues/50510) | [PR #50549](https://github.com/qgis/QGIS/pull/50549) | Behövs inte |
| Rätta felaktig logik vid rensning av Pythonkonsolens historik | Ej rapporterat | [PR #50504](https://github.com/qgis/QGIS/pull/50504) | [PR #50515](https://github.com/qgis/QGIS/pull/50515) |
| Rätta att QgsFileWidget inte återaktiverar kontrollens fönster efter val av fil eller katalog via bläddringsknappen på Mac | Ej rapporterat | [PR #50501](https://github.com/qgis/QGIS/pull/50501) | [PR #50502](https://github.com/qgis/QGIS/pull/50502) |
| Rätta att kodvikning inte visas för andra kodredigerarklasser än Python-klasser | Ej rapporterat | [PR #50492](https://github.com/qgis/QGIS/pull/50492) |  |
| Åtgärda en minnesläcka vid användning av GEOS geometribibliotek | Ej rapporterat | [PR #50379](https://github.com/qgis/QGIS/pull/50379) |  |
| Rätta att rasterkonturrenderaren ignorerar opacitetsinställningen | [#41663](https://github.com/qgis/QGIS/issues/41663) | [PR #50382](https://github.com/qgis/QGIS/pull/50382) | Olämpligt \-- för riskabelt |
| Rätta att förkortning av listan över senaste projekt tar bort för många poster och visar en varning | Ej rapporterat | [PR #50394](https://github.com/qgis/QGIS/pull/50394) | [PR #50397](https://github.com/qgis/QGIS/pull/50397) |
| Rätta påskägget ”dizzy” | [#50345](https://github.com/qgis/QGIS/issues/50345) | [PR #50380](https://github.com/qgis/QGIS/pull/50380) | Behövs inte |
| Rätta att punktmönsterfyllning ibland ignorerar symbolens opacitetsinställning | [#48031](https://github.com/qgis/QGIS/issues/48031) | [PR #50384](https://github.com/qgis/QGIS/pull/50384) | Olämpligt \-- för riskabelt |
| Rätta att en trasig sökväg i SVG ger Qt-varningar vid rendering | Ej rapporterat | [PR #50383](https://github.com/qgis/QGIS/pull/50383) |  |
| Se till att rätt uttryckskontext används när symbolförhandsvisningar skapas | [#49106](https://github.com/qgis/QGIS/issues/49106) | [PR #50393](https://github.com/qgis/QGIS/pull/50393) | Olämpligt \-- för riskabelt |
| \[SpatiaLite\] Rätta skadade standardvärden för attribut när fält läses in med gaiaVectorLayer | Rapporterades privat | [PR #50360](https://github.com/qgis/QGIS/pull/50360) | [PR #50361](https://github.com/qgis/QGIS/pull/50361) |
| Rätta hanteringen av vektorrutor när zoomnivå 0 saknas | [#47934](https://github.com/qgis/QGIS/issues/47934) | [PR #50337](https://github.com/qgis/QGIS/pull/50337) | Behövs inte |
| Rätta dra och släpp av filer till georefererarens fönster | [#49175](https://github.com/qgis/QGIS/issues/49175) | [PR #50338](https://github.com/qgis/QGIS/pull/50338) | Behövs inte |
| Behandla aldrig värden av grundläggande parametertyper som kartlager i metoderna QgsProcessingParameterDefinition::valueAs\* | [#48598](https://github.com/qgis/QGIS/issues/48598) | [PR #50327](https://github.com/qgis/QGIS/pull/50327) | Behövs inte |
| Undvik en onödig beräkning av de synliga lagrens utbredning i översiktskartan | Ej rapporterat | [PR #50329](https://github.com/qgis/QGIS/pull/50329) | [PR #50336](https://github.com/qgis/QGIS/pull/50336) |
| Visa den vanliga fliken Rendering i egenskaperna för punktmolnslager och lägg till den saknade kontrollen för skalintervall i egenskaperna för nätlager | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Olämpligt |
| Visa den vanliga fliken Rendering i egenskaperna för punktmolnslager och lägg till den saknade kontrollen för skalintervall i egenskaperna för nätlager | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Olämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Rätta att verktyget \"Add Ring\" inte tar hänsyn till alla överlappande objekt | [#23113](https://github.com/qgis/QGIS/issues/23113) | [#50447](https://github.com/qgis/QGIS/pull/50447) | Olämpligt – lägg till nya metoder |
| Rätta typkonverteringen av wkbType från OGR:s 25D-typ | [#50218](https://github.com/qgis/QGIS/issues/50218) | [#50233](https://github.com/qgis/QGIS/pull/50233) | [#50251](https://github.com/qgis/QGIS/pull/50251) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/)

{{<content-end >}}
