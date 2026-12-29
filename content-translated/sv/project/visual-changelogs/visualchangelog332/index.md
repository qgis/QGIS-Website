---
HasBanner: false
draft: false
releaseDate: '2023-06-26'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.32
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.32{#changelog332 }
![bild1](images/projects/0316fbcb7ba30bcf1caee80daf0662a1a15d99b0.png)

Utgivningsdatum: 2023-06-26

QGIS 3.32 är en större utgåva av QGIS-projektet som innebär ett betydande framsteg för geospatial teknik inom öppen källkod. Utvecklargemenskapen har infört flera nya funktioner och förbättringar för att ta till vara geospatiala datas möjligheter.

Bland många användbarhetsförbättringar i befintliga funktioner erbjuder version 3.32 det efterlängtade inbyggda stödet för bearbetning av punktmoln i QGIS. Det gör QGIS Desktop till ett kraftfullt verktyg för bearbetning av LiDAR-data.

Denna milstolpe har till stor del blivit möjlig tack vare gemenskapens bidrag till den framgångsrika [insamlingen](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/) som finansierade utvecklingen, QGIS-gemenskapen och de [förbättringsförslag](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263) som användes för att förvalta bidragen. Därtill kommer utvecklingsföretagens samarbete och de enskilda utvecklarnas enastående insatser för att bygga dessa verktyg till allas nytta.

Utgåvan innehåller också många förbättringar för utvecklare, utökningar av bland annat profildiagram och bearbetningsramverk samt ett nytt ramverk för sensordata. Det knyter QGIS närmare utrustningen för datainsamling och underlättar utvecklingen av nästa generations intelligenta lösningar.

För en snabb överblick över alla nya funktioner kan du se videon med höjdpunkterna på YouTube: <https://www.youtube.com/watch?v=ZtE1Az-zpf0>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/ZtE1Az-zpf0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell förteckning över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Om du vill bli officiell stödmedlem i projektet finns mer information på vår [sida för stödmedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och finansiera felrättningar. Nedan finns en fullständig lista över våra nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: Förhandsvisning av karttips
En förhandsvisningsruta för karttips har lagts till i egenskapsdialogrutan för raster- och vektorlager för att underlätta utformningen av karttips.

![bild3](images/entries/9e24454517900953b1b667e670c553ac29f10d58.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Kopiera koordinater i mätverktyget
Mätdialogrutan har utökats med följande funktioner:
- Kolumnerna X och Y med X- och Y-koordinater
- Tabellens första rad innehåller endast koordinaterna (inget avstånd)
- Ett meddelande visas när kopieringen har lyckats
- Åtgärden `Kopiera alla` finns i tabellens snabbmeny
- Förhindrar fel när inställningar ändras under mätning

Ytterligare inställningar för knappen \"Kopiera alla\" gör det möjligt att ange bland annat avgränsare och om rubrikinformation ska inkluderas.

![bild4](images/entries/4eb0ded16e3b6be3c0696230eb63a7a88fab4197.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Inaktivera karttips för ett visst lager
En ny funktion i lageregenskaperna gör det möjligt att inaktivera karttips för ett visst lager.

I QGIS API har egenskapen `mapTipsEnabled` av typen Q_PROPERTY lagts till i klassen `QgsMapLayer` för att möjliggöra funktionen.

![bild5](images/entries/73c9d66fac45f948e63ead3f94be4ccddb3172b4.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Användargränssnitt
### Funktion: Visa värderelationens beskrivning när pekaren hålls över listrutan
Ett verktygstips med en beskrivning visas nu när pekaren hålls över värdet i relationsredigerarens listruta.

Verktygstipset visar beskrivningen av det aktuella objektet enligt inställningen för \"description column\" i konfigurationspanelen för värderelationer.

![bild6](images/entries/369ecca5320fe09a8f2657463df647c5526a496c.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Åtgärder för dockning av 2D-kartvyer
Åtgärden för att docka och frigöra 2D-kartvyer har lagts till för att motsvara beteendet för 3D-kartvyer.

![bild7](images/entries/d6aaec94112b3787b59d1d820b0335b9ab9b2385.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till knapp för att rensa senast använda CRS
Det går nu att ta bort information om \"senast använda\" KRS på flera sätt, bland annat:
- Tryck på Del när listan över senast använda CRS har fokus för att ta bort valt CRS
- En kolumn i tabellen över senaste CRS med en knapp för att ta bort varje enskilt CRS
- En snabbmenyåtgärd för att rensa det valda CRS
- En snabbmenyåtgärd för att rensa alla senaste CRS som begär bekräftelse

![bild8](images/entries/564478bebbaeda3394d77001b46cb051a795c73f.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Omvänd zoomning med mushjulet
En inställning finns nu för att vända zoomriktningen med mushjulet så att rullning framåt zoomar ut

Inställningen påverkar zoomning med mushjulet i flera sammanhang, bland annat:
- i kartytan (`QgsMapCanvas`)
- i kartöversikten (`QgsMapOverviewCanvas`)
- i layoutvyn (`QgsLayoutView`)
- i layoutens kartobjekt när verktyget \"move item content\" är aktivt (`QgsLayoutViewToolMoveItemContent`)
- i höjdprofilens kartyta (`QgsElevationProfileCanvas`)
- I modelleditorns grafikvy (`QgsModelGraphicsView`)

![bild9](images/entries/b242e0115f29586846d88d6d0cfb1d5f6f9760f0.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Rotation för spatiala bokmärken
Kartrotation kan nu sparas och tillämpas i spatiala bokmärken. En ny snabbmeny finns också i panelen för hantering av spatiala bokmärken.

![bild10](images/entries/ea7e07b0c6a753ab205dd31d20454a4006c17bba.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Annoteringar
### Funktion: Förbättrade anteckningsverktyg
Anteckningsverktygens beteende har förbättrats på flera sätt, bland annat genom att:
- Förhindra att en anteckning ändrar storlek när pekaren inte befinner sig över ramen
- Lägga till en snabbmeny för anteckningsobjekt när ett anteckningsverktyg är aktiverat
- Ta bort den odokumenterade `toggleTextItemVisibilities` (växlade synligheten för textannoteringar med Ctrl+T)
- Förbättra markering och storleksändring, inklusive hantering av överlappande annoteringar

![bild11](images/entries/fe30ec582f3b10338c05db078429751c06c890af.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Förhandsvisning av annoteringar i realtid
En kryssruta för \"live update\" i anteckningsredigerarna gör det möjligt att direkt granska det återgivna innehållet.

![bild12](images/entries/a969c1ce6990854c84031bc4b7085b799c03f32f.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## 3D-funktioner
### Funktion: Förbättrat mätverktyg i 3D
Mätverktyget i 3D-scener har följande förbättringar:
- Gör det möjligt att mäta på punkter i punktmoln
- Visar cirkelformade markörer i hörnen på 3D-mätlinjen
- När användaren flyttar musen följer mätlinjens sista hörn med, men mätresultatet uppdateras först vid klick
- Mätningarna finns kvar när kameran flyttas
- Det går att ångra med Backsteg och Del för att ta bort den senaste mätningen
- Esc rensar mätningarna, precis som i motsvarande 2D-verktyg
- 3D-mätlinjer återges ovanpå andra 3D-objekt så att de inte skyms

Logiken för objektmarkering har också omarbetats för bättre kontroll. Identifieringsverktyget i 3D har förbättrats för att undvika störningar vid kameranavigering och ett fel som gav felaktiga objekt-ID:n i vissa fall har rättats.

![bild13](images/entries/65d6c0b4ab0c187c6a4b1e9f2f6c6483708cfce4.webp)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Punktmoln
### Funktion: Inbyggd bearbetningsleverantör för punktmoln
En ny inbyggd bearbetningsleverantör för punktmolnsalgoritmer har tillkommit i enlighet med [QEP 263](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

Leverantören använder kommandoradsverktyget [pdal_wrench](https://github.com/PDAL/wrench) och stöder för närvarande följande algoritmer:
- Information: ger grundläggande metadata om punktmolnet, exempelvis antal punkter, utbredning och KRS
- Konvertera format: konverterar punktmolnet till ett annat format, exempelvis från LAS till LAZ
- Reprojicera: reprojicerar punktmolnet till ett annat KRS
- Åtgärda projektion: rättar eller tilldelar KRS för en punktmolnsfil
- Klipp: klipper punktmolnet med en eller flera polygoner
- Sammanfoga: sammanfogar flera punktmoln i en enda fil
- Skapa kakel: skapar kakel från indata
- Gallra: skapar en glesare version av punktmolnet
- Gräns: exporterar ett vektorlager med punktmolnets gränser
- Täthet: exporterar en rasterfil där varje cell innehåller antalet punkter inom cellens yta
- Exportera till raster: exporterar punktmolnsdata till ett 2D-raster
- Exportera till vektor: exporterar punktmolnsdata till ett vektorlager med 3D-punkter
- Exportera till raster (TIN): exporterar punktmolnsdata till ett 2D-raster med hjälp av triangulering av punkterna
- Filtrera: extraherar en delmängd av punktmolnet med PDAL-uttryck

Eftersom pdal_wrench kräver PDAL \>= 2.5.0 är den nya bearbetningsleverantören bara tillgänglig när versionskravet för PDAL är uppfyllt.

![bild14](images/entries/e6c8922d1f55cc29aeceb514da8253f9b5b36edf.webp)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Uttrycksbyggare för punktmoln i bearbetningsramverket
En ny uttrycksbyggare för punktmoln finns i gränssnittet för att skapa filter på ett användarvänligt sätt, i likhet med QGIS befintliga uttrycksbyggare.

I QGIS API har parametern `QgsProcessingParameterExpression` utökats med typerna `Qgis` och `PointCloud`. Om parametern har typen `PointCloud` används uttrycksbyggaren för punktmoln. För bakåtkompatibilitet använder en uttrycksparameter typen `Qgis` som standard.

Klassen `QgsPointCloudExpression` har också fått en ny metod för att konvertera QGIS uttryck för punktmoln till [PDAL-uttryck](https://pdal.io/en/latest/stages/expression.html).

Befintliga PDAL-algoritmer som använder uttrycksfilter har uppdaterats så att de använder uttrycksparametrar i stället för strängar.

![bild15](images/entries/f69a04fbddde3eee72333fab2c1af0c58582aaae.webp)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Lägg till filtrering efter rektangel och uttryck i PDAL-algoritmer
Ett alternativ för att filtrera punktmolnens indata efter rektangel (utbredning) och uttryck har lagts till i följande PDAL-algoritmer:
- gräns
- klipp
- täthet
- exportera till raster (vanlig och TIN-variant)
- exportera till vektor
- sammanfoga
- gallra

Det gör det möjligt att bearbeta endast en delmängd av punkterna i indatafilerna utan ett mellanliggande filtreringssteg eller tillfälliga filer.

För den som bara behöver filtrera finns också en separat algoritm, Filter, som kan filtrera efter utbredning, uttryck eller en kombination av båda.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ny parametertyp för punktmolnsattribut
Användbart för punktmolnsalgoritmer som arbetar med attribut, exempelvis när vissa attributvärden exporteras som raster eller punktmoln filtreras.

Detta gör också API-anropet `parameterAsFields` föråldrat. Använd i stället `parameterAsStrings` för både fält och punktmolnsattribut.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Visa virtuella punktmoln (VPC) i 3D-vyer
Virtuella punktmoln kan återges i 3D-vyer. För prestandans skull anges ett tröskelvärde för delindex. När det är lämpligt återger vyn punktmolnets delar och när tröskelvillkoren inte uppfylls återges i stället delindexets begränsningsområde.

![bild16](images/entries/ec9947c41a6b8caedcf2a72bf7b61ff4f2b8b04e.gif)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Virtuella punktmoln (VPC)
En ny dataleverantör finns för filer med virtuella punktmoln (VPC), skapade med verktyget [pdal_wrench](https://github.com/PDAL/wrench) och verktyget *Build virtual point cloud (VPC)* i den nya [inbyggda bearbetningsleverantören för punktmoln](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

QGIS hanterar VPC-filen som ett enda lager. Den kan innehålla många punktmolnsfiler vars index läses in först när kartan zoomats in tillräckligt. Så länge ett enskilt index ryms inom kartans bredd används en renderare för utbredningen. Den användardefinierade renderaren används först vid ytterligare inzoomning.

Ett virtuellt punktmoln är en JSON-behållarfil med filändelsen `.vpc` som hänvisar till andra filer eller URL:er med själva punktmolnsdata. Konceptet liknar virtuella raster (VRT) i GDAL. JSON-innehållet är en ItemCollection enligt STAC API. Mer information finns i [VPC-specifikationen](https://github.com/PDAL/wrench/blob/main/vpc-spec.md).

![bild17](images/entries/ec51218d00c661a9fd68dbda499f13ab56974c6a.gif)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Utskriftslayouter
### Funktion: Stöd för hyperlänkar vid export av HTML-etiketter
QGIS-etiketter med HTML-innehåll stöder nu fungerande inbäddade hyperlänkar vid export av layouter, exempelvis till PDF.

Funktionen finansierades av kantonen Schaffhausen

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Filtrera layoutens teckenförklaringar efter flera länkade kartobjekt
Layoutens teckenförklaringar kan nu filtreras efter flera länkade kartor. Det är användbart när en layout har flera kartor med olika skalor och utbredningar och en gemensam teckenförklaring ska visa alla symboler som syns på någon av kartorna.

Arbetssättet är oförändrat genom att teckenförklaringar fortfarande länkas till ett enda huvudsakligt kartobjekt. Kartan används för att avgöra vid vilken skala och med vilka andra kartberoende egenskaper symbolerna ska återges. Alternativet \"Only show items inside linked maps\" filtrerar fortfarande teckenförklaringen automatiskt efter innehållet i de huvudsakliga länkade kartorna. En ny alternativknapp, \"...\", bredvid kryssrutan låter dock användaren välja fler kartor i layouten som ska beaktas när synliga objekt fastställs:

![bild18](images/entries/3246252a68bf9e6ecbd8d54d20b477305ec8f79a.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Uttryck
### Funktion: Lägg till funktionerna ltrim och rtrim
Gör det möjligt att ta bort blanksteg eller andra tecken enbart i början eller slutet av strängar

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Digitalisering
### Funktion: Lista över fältvärden i dialogrutan för objektsammanslagning
När objekt slås samman kan användaren nu välja bland de värden som finns i de markerade objekten.

![bild19](images/entries/01bce8523b3c79ad48ae040c8a5d446c4aa338ae.webp)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Fler alternativ för vanliga vinklar vid avancerad digitalisering
Alternativen för vanliga vinklar vid avancerad digitalisering har utökats med följande funktioner:
- Nya vanliga vinklar på 0,1°, 0,5° och 1,0°
- Ett nytt alternativ visar den aktuella vanliga vinkeln i den sammanhangsberoende flytande widgeten
- Nya snabbtangenter, N och Skift+N, växlar mellan alternativen för vanliga vinklar

![bild20](images/entries/7e402e89c5fb13d41c7e1e99d9fa13b51499c571.webp)

Funktionen finansierades av ChartWorld International

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Inställningar för den flytande panelen och bäringsinformation vid avancerad digitalisering
En ny inställning för avancerad digitalisering låter användaren växla visningen av den flytande snabbmenyn som följer pekaren vid digitalisering. Det finns också alternativ för att visa ytterligare information i panelen, till exempel bäring och azimut.

![bild21](images/entries/1378170e362cd2b7f8ac14cbd5556b87ee593918.gif)

Funktionen finansierades av ChartWorld International

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Attributtabell
### Funktion: Kortare inläsningstid för attributtabeller med dolda fält
Förkorta inläsningstiden för attributtabeller med dolda virtuella fält och, i mer begränsad omfattning, dolda icke-virtuella fält.

Funktionen finansierades av QTIBIA Engineering och QCooperative.

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Datahantering
### Funktion: Kopiera ett cellområde från SQL-resultatfönstret
Ett markerat cellområde kan kopieras till urklipp. Resultaten kopieras både som oformaterad text och HTML och kan enkelt klistras in som tabeller i exempelvis kalkylprogram

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ändrat beteende i dialogrutan Nytt fält och stöd för alias
När nya fält skapas visas alternativet \"Comment\" nu bara för datakällor som stöder redigering av kommentarer. Då riskerar QGIS inte att tyst kasta bort informationen.

Dialogrutan för nya fält stöder nu också fältalias. Stödet för fältkommentarer och alias har utökats för de OGR-format som stöds.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till värde i DistanceUnit för tum
Tum ingår nu bland giltiga kartenheter i QGIS.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Välj delningsprincip för poster i formulärdialogrutan
I formulärdialogrutan för lageregenskaper finns nu alternativet \"field split policy\". Det visar vilken princip som används när ett fält delas och låter användaren ändra den vid behov.

Följande principer finns:
- duplicera värden
- ta bort värden
- använd standardvärdet
- använd förhållandet mellan geometrierna

![bild22](images/entries/f53e5c49ba0c25415b7a5bd163cb94a1ab72ebcd.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Formulär och komponenter
### Funktion: Styr horisontell och vertikal sträckning av attributformulärets komponenter
Funktionen ger två nya storleksalternativ för redigeringsformulärets komponenter. Med horisontell och vertikal sträckningsfaktor kan användaren styra hur mycket komponenterna växer i förhållande till varandra när ett attributformulär ändrar storlek.

En högre horisontell sträckningsfaktor gör att en komponent får mer av det tillgängliga utrymmet, till exempel när längre värden förväntas. Den vertikala sträckningsinställningen, som finns för vissa widgettyper, styr hur widgetarna växer på höjden när formulärdialogrutan ändrar storlek.

Tillsammans ger alternativen användaren bättre kontroll över attributformulärens exakta layout och storlek.

Som standard är sträckningsvärdena satta till \"Default\", vilket motsvarar beteendet i tidigare QGIS-versioner.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ny typ av attributformulärbehållare, \"Row\"
Behållaren placerar alltid underordnade komponenter på en horisontell rad. Antalet kolumner avgörs automatiskt av antalet komponenter.

Det är användbart för kompakta formulär där komponenter med korta förväntade värden inte behöver tilldelas onödigt stor bredd.

Om man till exempel skapar tre rader med 3, 2 respektive 1 komponenter blir layouten:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [...............................]
    
Utan radbehållare får alla horisontella rader samma antal kolumner, till exempel:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [...] Attr 5: [...] Attr 6: [...]
    
(vilket ger för lite bredd för attribut 4–6), eller

    Attr 1: [..........] Attr 2: [..........]
    Attr 2: [..........] Attr 3: [..........]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [..........]
    
(vilket lämnar oanvänt utrymme bredvid attribut 6 och tar ytterligare en rad på höjden)

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Bearbetning
### Funktion: Algoritm för hämtning av vektorkakel
En ny bearbetningsalgoritm kan hämta vektorkakel från en fjärrserver. Funktionen omfattar stöd för vektorkakel i kartlagerparametern och en ny målparameter för vektorkakel i bearbetningsalgoritmer. Utdatafiler i MBTiles-format kan också läggas till automatiskt på kartytan efter bearbetningen.

Funktionen finansierades av [Mergin Maps](https://merginmaps.com/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Konfigurera ordningen för en modells utdata
En ny åtgärd, \"Reorder Output Layers\", i modelldesignerns meny låter modellskapare ange i vilken ordning modellens utdata ska läsas in i ett projekt. Då kan lagren ordnas logiskt på kartan när modellen körs, till exempel ett vektorlager ovanför ett rasterlager eller ett punktlager ovanför ett polygonlager.

Modellskaparen kan också ange ett valfritt \"Group name\" för utdata för att automatiskt gruppera dem i lagerträdet, antingen i en ny grupp eller i en befintlig grupp.

![bild23](images/entries/a898507ce882d4e757064429471307a3cdd0e0e9.webp)

Funktionen finansierades av [QGIS User Group Germany](https://qgis.de/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Algoritm för att skapa COPC-filer från punktmoln
En ny algoritm ger PDAL-leverantören alternativet \"Create COPC\" för att skapa molnoptimerade punktmoln. Algoritmen skapar en COPC-fil för varje punktmolnsfil i indata. Det är användbart för att indexera filer före användning i QGIS eller när ett VPC byggs.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Lägg till verktyg för att invertera markeringen i fältomstruktureraren
En ny knapp i gränssnittet för fälthantering i bearbetningsverktyget för omstrukturering av fält låter användaren invertera markeringen. Det underlättar bland annat borttagning av många fält samtidigt.

Funktionen lades till under [QGIS Contributor Meeting 2023, s-hertogenbosch](https://github.com/qgis/QGIS/wiki/25th-Contributor-Meeting-in-'s-Hertogenbosch)

![bild24](images/entries/ab43192e1204465860a221e323f478d9a1e8d2f6.gif)

Funktionen finansierades av [camptocamp](https://camptocamp.com)

Funktionen utvecklades av [Ismail Sunni](https://github.com/ismailsunni)
### Funktion: Stöd för fältkommentarer och alias i bearbetningsalgoritmer
Detta ger stöd för fältkommentarer och alias i bearbetningsalgoritmerna \"add field to attributes table\" och \"refactor fields\". Fältkommentarer och alias kopieras också från källager till mållager när de finns.

Om utdatalagren inte stöder kommentarer eller alias visas tydliga varningar om begränsningen i bearbetningsloggen.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Algoritmen Bygg virtuellt punktmoln (VPC)
Den nya algoritmen låter användaren bygga filer med [virtuella punktmoln (VPC)](https://github.com/PDAL/wrench/blob/main/vpc-spec.md) som hänvisar till flera befintliga punktmolnsdataset. Då kan många punktmolnsfiler visualiseras och bearbetas som ett enda lager i QGIS.

Bearbetningsalgoritmen \"Build VPC\" har ytterligare alternativ för att bygga virtuella punktmoln:
- beräkna statistik från indata
- beräkna exakta gränser från indata
- bygga ett översiktspunktmoln

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Trådhantering i algoritminställningarna
En ny miljöinställning gör det enkelt att ange hur många trådar en algoritm ska använda när den stöder flera kärnor, till exempel TauDEM eller PDAL.

Funktionen har tillämpats på algoritmerna PDAL och TileXYZ.

![bild25](images/entries/d5a70cd3ed4a01b2e51381907b92b05256e13cc2.webp)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ändra den tillfälliga mappen via algoritmens inställningspanel
Enskilda bearbetningsalgoritmer kan nu ha en miljöinställning för en egen tillfällig mapp som åsidosätter den konfigurerade sökvägen. Det är användbart när ett verktyg behöver mycket tillfälligt diskutrymme och en särskild plats eller arbetsdisk krävs, eller när en viss disk eller sökväg ger bättre prestanda för en viss åtgärd.

![bild26](images/entries/e36dd209990541e93fdf7a3170596fe0f81ec920.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Låt bearbetningsdialogrutan åsidosätta standardinställningarna för bearbetningskontexten
En ny åtgärd, \"Algorithm Settings\", finns under knappen Avancerat i bearbetningsalgoritmernas gränssnitt. Den visar en panel där användaren kan styra allmänna bearbetningsinställningar för en **enskild körning** av algoritmen. Där kan användaren tillfälligt åsidosätta globala inställningar utan att ändra sina vanliga standardinställningar.

Innehåller inställningar för:
- hantering av ogiltiga geometrier (till skillnad från den befintliga inställningen per parameter gäller denna hanteringsmetod för ALLA algoritmens indata)
- avstånds- och areaenheter för avstånds- och areamätningar

![bild27](images/entries/2039528616fa5e39d98dd01dc43899db654d3a45.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ytterligare parametrar för gdal2xyz-algoritmen
Bearbetningsalgoritmen gdal2xyz från GDAL-leverantören har nu parametrarna `skipnodata`, `src` och `dstnodata`.

Funktionen utvecklades av [Luke Pinner](https://github.com/lpinner)
### Funktion: Lägg till alternativet \"Keep disjoint results separate\" i buffertalgoritmen
Om alternativet är markerat skrivs åtskilda delar i buffertresultatet ut som separata endelade objekt. Inställningen ger en funktion som liknar den i algoritmen ”dissolve”.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tillåt filteruttryck för vektorkällor
Ändringen lägger till alternativet \"feature filter\" tillsammans med de befintliga alternativen för objektgräns och hantering av ogiltiga geometrier för alla vektorindata till bearbetningslager.

Användaren kan ange ett uttryck som väljer en del av lagret dynamiskt när verktyget körs, så att separata steg för att ställa in lagerfilter eller skapa dellager inte behövs.

![bild28](images/entries/032c4a9555a7debad18a2fd8fb4b84a09e94eb3b.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för bilder i \*.HEIC-format i bearbetningsalgoritmen \"Import Photos\"
Algoritmen Import Photos kan nu importera `*.heic`-bilder med GDAL:s stöd för HEIF-bilder.

Funktionen utvecklades av [Chris Shucksmith](https://github.com/shuckc)
## Program- och projektalternativ
### Funktion: Uppdateringar av inställningsredigeraren
Gränssnittet för inställningsredigerare har gjorts om. Gränssnittet för avancerade inställningar har följande ändringar:
- Det går att välja mellan den gamla och nya inställningspanelen, och valet sparas
- En \"hidden\"-inställning gör det möjligt att hoppa över varningen innan inställningsträdet visas
- Inställningarna har särskilda redigerare (snurruta, kryssruta, färgknapp med mera)
- Ändringar av inställningar genomförs nu först när användaren trycker på Tillämpa
- Aktuella inställningar visas kursivt, medan inställningar som ska ändras visas i rött

Dessutom har API:et för inställningar ändrats väsentligt, bland annat genom:
- Klassen QgsSettingsEntryByValue har tagits bort och endast referensbaserad åtkomst används
- Den gamla QgsSettingsTreeWidget har bytt namn till QgsSettingsTreeWidgetOld (i appen)

Nya API-klasser omfattar:
- QgsSettingsTreeWidget och QgsSettingsTreeModel: trädkomponent och modell för att visa och redigera inställningarna
- QgsSettingsEditorWidgetWrapper (abstrakt): en basklass för att skapa och hantera en komponent för inställningsredigering
- QgsSettingsEditorWidgetWrapperTemplate (abstrakt): basklass för basklassen till inställningar som deklarerats i C++-API:et med typade metoder
- Klasser för inställningsredigerare: QgsSettingsStringEditorWidgetWrapper med flera.
- QgsSettingsEditorWidgetRegistry: ett register över omslagsklasserna för inställningsredigerare

![bild29](images/entries/36a2db1e6a9448a1bdd4699bbeaa79057e912535.webp)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Välj användarprofil
I tidigare QGIS-versioner sparades den aktuella profilen i konfigurationsfilen profiles.ini när QGIS Desktop stängdes. Standardprofilen blev därför den som användes i den senast stängda QGIS-instansen.

Den nya funktionen för profilval låter användaren bestämma hur standardprofilen ska väljas med något av följande tre alternativ:
- Senaste profilen: Det äldre läget följer tidigare versioners beteende. Den senast stängda profilen används när en ny QGIS-instans öppnas.
- Standardprofil: Ange manuellt en av de befintliga profilerna som standard. Den används alltid om ingen kommandoradsflagga eller profil vald i QGIS-gränssnittet anger något annat
- Låt användaren välja vid start

När \"Let user choose\" är valt och det finns minst två profiler visas en dialogruta före startbilden. Där kan användaren välja profil eller skapa en ny som läses in automatiskt.

Oavsett vald princip används den enda profilen om det bara finns en. Om ingen profil finns skapas och används standardprofilen.

Det finns också ikoner för användarprofiler så att användaren visuellt kan skilja sina aktiva profiler åt.

![bild30](images/entries/ac274c8186837f23d80df6142030a416efcdcb1e.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Profildiagram
### Funktion: Välj avståndsenhet för höjdprofiler
Användare kan nu välja en avståndsenhet som åsidosätter standarden, kartenheterna i kartans CRS, för både interaktiva höjdprofiler och höjdprofiler i layouter. För interaktiva profiler görs valet via inställningsknappen i verktygsfältet.

För profiler i layouter finns ett ytterligare alternativ som styr var avståndsenhetens suffix visas:
- dölj suffixen
- visa för alla värden
- visa för det första värdet
- visa för det sista värdet
- visa för både det första och det sista värdet.

Det går för närvarande inte att erbjuda enhetsval för den vertikala axeln, eftersom den är dimensionslös. Det kräver stöd för vertikala KRS i QGIS enligt [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267).

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Exportera höjdprofiler
Ett nytt alternativ i höjdprofilens verktygsfält innehåller olika möjligheter att exportera höjdprofiler.

Profildiagram kan nu exporteras som:
- 3D-objekt: exporterar profillinjen som 3D-tvärsnitt med z-värden från höjdskivorna
- 2D-profil: exporterar profilen som ett diagram över avstånd och höjd, som det som visas i höjdprofilpanelen
- Avstånds-/höjdtabell: exporterar provtagna avstånds- och höjdvärden som en tabell

Resultaten kan sparas som DXF- eller CSV-filer eller i något av de vanliga skrivbara vektorformaten, exempelvis Shapefile och GeoPackage.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till lager i höjdprofiler
1. En särskild knapp, \"Add Layers\", har lagts till i höjdprofilpanelen. Den ger en enkel väg att lägga till lager i diagrammet genom att visa en filtrerad lista över lager som kan läggas till men ännu saknas. Där ingår alla rasterlager i projektet som inte markerats som höjddata. När användaren väljer lager markeras de automatiskt som höjddata och läggs genast till i diagrammet.
2. Lager kan nu läggas till i höjdprofiler med dra och släpp från lagerträdet. På grund av begränsningar i det underliggande biblioteket måste användaren hålla ned Ctrl under dragningen för att tvinga fram kopiering.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till läget \"Fill Above\" för återgivning av höjdprofiler
Det nya läget för fyllning ovanför profilen har också alternativ för att begränsa höjdintervallen för fyllning ovanför och nedanför ett lager.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lås horisontell och vertikal skala till samma värde
När alternativet är aktiverat hålls den horisontella och vertikala skalan alltid lika. En lutning på 45 grader visas då som 45 grader i profilen.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Sensorer
### Funktion: Grundläggande ramverk för sensorer
Ett grundläggande sensorramverk ger ett register över sensortyper, en sensorhanterare och tre enkla sensortyper baserade på QIODevice:
- TCP-socket
- UDP-socket
- Seriell port

En sensorhanterare är knuten till varje projekt och låter användaren registrera sensorer i projektfilerna. Sensorer betraktas som mer projektspecifika datakällor än andra indata, exempelvis en positioneringsenhet. Projektbaserade sensorer blir därmed enklare att flytta och dela mellan användare.

Den nya funktionen `sensor_data()` finns i projektets uttryckskontext och returnerar de senast insamlade sensorvärdena för ett visst sensornamn. En valfri giltighetstid i millisekunder gör att uttrycket kan förkasta värden som är äldre än den angivna tiden.

![bild31](images/entries/79f13eef3f01b425e4523a9dd9b0922a97712d4f.gif)

Funktionen finansierades av [Sevenson Environmental Services](https://sevenson.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Register och konfigurationskomponenter för sensorernas gränssnitt
Konfigurationswidgetar finns för sensortyperna TCP, UDP och seriell port. Med dem kan användaren konfigurera, lägga till och ta bort sensorer i sensorpanelen i dialogrutan för projektegenskaper.

Implementeringen innehåller ett register för sensorernas gränssnitt som gör det enkelt att skapa ytterligare sensorer i Python och distribuera dem som insticksmoduler.

![bild32](images/entries/59e82c99ec67a2bd1778543c7fa649a02e5fcf70.webp)

Funktionen finansierades av [Sevenson Environmental Services](https://sevenson.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Panel med sensorinställningar i dialogrutan för projektegenskaper
En sensorwidget visar registrerade sensorer i projektet och har åtgärder för att ansluta till och koppla från dem. Tabellen nås via en ny sensorpanel i dialogrutan för projektegenskaper.

![bild33](images/entries/e797ad206e4fbb63387d98411d8e08c6a6fe0f47.webp)

Funktionen finansierades av [Sevenson Environmental Services](https://sevenson.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Bläddraren
### Funktion: Ange fältkommentarer i webbläsaren
När leverantören stöder det kan användaren via en ny åtgärd i webbläsarens snabbmeny ange eller ändra fältets kommentar i datakällan.

Stöds för närvarande av OGR-format med stöd för fältkommentarer, exempelvis GPKG, ESRI File Geodatabase, NetCDF och GeoParquet, samt av PostgreSQL-datakällor.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ange fältalias i webbläsaren
När leverantören stöder det kan användaren via en ny åtgärd i webbläsarens snabbmeny ange eller ändra fältets alias i datakällan.

Stöds för närvarande av OGR-format med stöd för fältkommentarer, exempelvis GPKG, ESRI File Geodatabase, NetCDF och GeoParquet.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Dataleverantörer
### Funktion: Läs in lager parallellt när ett projekt öppnas
QGIS läser nu in lager som stöds parallellt när ett projekt öppnas. Det kan förkorta inläsningstiden avsevärt, till exempel för projekt med många fjärrlager.

För att ett lager ska kunna läsas in i en parallell arbetstråd måste lagrets dataleverantör stödja parallell inläsning. Det gör för närvarande GDAL och PostgreSQL.

En ny avancerad inställning gör det möjligt att avaktivera beteendet vid behov.

![bild34](images/entries/809438ef5d3fd9f3574891be96131f9d113562d9.webp)

Funktionen finansierades av [KoBold Metals](https://www.koboldmetals.com/)

Funktionen utvecklades av [Vincent Cloarec](https://github.com/vcloarec)
### Funktion: Serverbaserad filtrering med del 1 eller del 3
Dataleverantören för WFS/OGC API for Features (OAPIF) har utökats med förbättrade filtreringskriterier enligt öppna standarder.

De nya funktionerna omfattar:
- Stöd för filtrering efter objektegenskaper (OGC API Features del 1 – /rec/core/fc-filters). Detta använder slutpunkten /api för att hämta listan över sökbara objekt.
- Stöd för filtrering enligt OGC API Features del 3 – CQL2-text
- Skicka valt KRS till frågebyggarens gränssnitt
- Implementera en uttrycksöversättning för getFeature()

För kompatibilitet med CQL2-text måste serverns `/conformance` ange minst följande uppgifter:
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/filter>
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/features-filter>
- <http://www.opengis.net/spec/cql2/1.0/conf/cql2-text>
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-cql2>

Slutpunkten `/collections/{collid}/queryables` anropas för att hämta de sökbara egenskaperna.

Ytterligare överensstämmelseklasser för avancerad filtrering omfattar följande:
- <http://www.opengis.net/spec/cql2/1.0/conf/advanced-comparison-operators>: för IN, BETWEEN, LIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/case-insensitive-comparison>: för ILIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-spatial-operators>: för `intersects(geomcolumn, geomFromWkt('POINT(x y)'))` och `bbox_intersects(geomcolumn, geomFromWkt('WKT LITERAL'))`

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Möjliggör inläsning av vektorkakelkällor från filer i datakällhanteraren
Fliken Vektorkakel har nu alternativ för att välja \"Service\" (det befintliga anslutningsbaserade sättet att lägga till vektorkakel från nätkällor) eller \"File\" (ett nytt alternativ för att lägga till en datakälla direkt från VTPK- eller MBTiles-filer).

![bild35](images/entries/d882e2a88732692f8701f27c17fa60c6f376a29e.gif)

Funktionen finansierades av Landesamt für Vermessung und Geoinformation, Feldkirch, Österrike

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ytterligare användarstyrda egenskaper för vektorkakel
Datakällor med vektorkakel stöder nu användarstyrd lageropacitet och blandningslägen.

Dialogrutan för vektorkakellagrets egenskaper har också fått standardflikarna \"Source\" och \"Rendering\". Fliken Rendering innehåller lagrets skalberoende synlighet, precis som för andra lagertyper. Källfliken innehåller lagernamnet, åsidosättning av KRS och leverantörsspecifika källinställningar.

Det finns också källwidgetar för VTPK- och MBTiles-leverantörerna för vektorkakel, så att sökvägen till källfilen vtpk/mbtiles kan styras.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Rätta hanteringen av trasiga VTPK/MBTiles-vektorkakellager och visa VTPK-filer i webbläsaren
Vektorkakellager tillhandahåller nu de API-delar som krävs för att hantera och upptäcka trasiga lager, vilket ger ett beteende som överensstämmer med andra lagertyper. Genom att implementera moderna API:er för leverantörsmetadata för VTPK-leverantören visas VTPK-filer också i webbläsarpanelen.

Funktionen finansierades av Landesamt für Vermessung und Geoinformation, Feldkirch, Österrike

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funktion: PDF-formatval för WMS GetPrint
Parametern `FORMAT_OPTIONS` i QGIS Server kan nu också användas för att skicka formatalternativ för PDF till WMS GetPrint. Det ger bättre kontroll över GetPrint-begäranden som skapar GeoPDF, exempelvis inställningar för georeferering och geometriförenkling.

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Konfigurerbar cachestorlek för kapabiliteter
Cachestorleken för QGIS Servers GetCapabilities-begäranden kan nu anges med `QGIS_SERVER_CAPABILITIES_CACHE_SIZE`, ett heltal som anger antalet begäranden som ska cachas. När alla platser är upptagna och ett cachat dokument tas bort loggas meddelandet \"Removed cached WMS capabilities document\".

Funktionen utvecklades av [Jürgen Fischer](https://github.com/jef-n)
### Funktion: Lägg till visningsnamn i GetFeatureInfo-svar
En ny parameter, `WITH_DISPLAY_NAME`, lägger vid behov till visningsnamnet i svaret från `GetFeatureInfo`, på samma sätt som den befintliga parametern `WITH_MAPTIP`.

Funktionen finansierades av [3liz.com](https://3liz.com)

Funktionen utvecklades av [Étienne Trimaille](https://github.com/Gustry)
### Funktion: OGC API Features – fullständig sidindelning för samlingens objektsida i HTML
För att göra objekten lättare att bläddra bland och ge mer information har HTML-mallen fått följande:
- fullständig sidindelning som alltid visar det totala antalet sidor
- sidstorlek som kan väljas i en listruta
- antal matchande objekt
- antal returnerade objekt
- reglage för sidstorlek och sidindelning även längst ned på sidan

![bild36](images/entries/2fc23a3a7f310ae6cc53ae4ff676c5a96eb8c34a.webp)

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
## Programmerbarhet
### Funktion: Förbättrad hjälp i Pythonkonsolen
Ett särskilt kommando, `?`, har lagts till i Pythonkonsolen. Det visar ett hjälpmeddelande, identifierar viktiga variabler och ger hjälpfunktioner som underlättar utveckling i QGIS Desktop.

Hjälpfunktionerna `_pyqgis` och `_api` tar en instans eller klass som parameter och visar motsvarande objektsida i QGIS eller Qt-dokumentationen.

![bild37](images/entries/5eae659a4df942e04095e38fa5256e7c1436ae39.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Kör skalets kommandon från Pythonkonsolen
QGIS Pythonkonsol efterliknar IPythons sätt att köra systemkommandon.
- Kör valfritt kommandoradskommando med syntaxen `!<cmd>`. Konsolen startar en underprocess och skickar dess utdata till Pythonkonsolens utdatafönster.
- Medan underprocessen körs växlar Pythonkonsolens inmatning till STDIN-läge och skickar inmatade tecken till underprocessen. Det går då att bekräfta frågor från programmet.
- Det ger enkel åtkomst till kommandon som pip för att installera och ta bort beroenden direkt i QGIS-projektets sammanhang
- När konsolen är i STDIN-läge avslutar Ctrl+C underprocessen.
- Tilldela resultatet från ett kommando till en variabel med syntaxen `var = !cmd`

![bild38](images/entries/6f4da5dd9d63b6c8e0914c4ad4e7e79ccdfea109.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Åtgärd för att formatera om kod i kodredigerare
En åtgärd, \"Formatera kod\", har lagts till i Pythonkonsolens redigerare för automatisk kodkontroll och formatering i likhet med moderna kodredigerare.

Ytterligare inställningar för åtgärden omfattar:
- Formatera vid sparande: om alternativet är aktiverat formateras koden precis innan skriptet sparas
- Sortera importer: sortera importsatser med isort
- Maximal radlängd: styr hur formateraren radbryter och hur redigerarens linjal visas

Med alternativet Formatterare går det att välja kodkontrollverktyget autopep8 eller black och ange följande ytterligare alternativ:
- Nivå (endast autopep8). Se [Autopep8 aggressiveness level](https://pypi.org/project/autopep8/#more-advanced-usage)
- Normalisera citattecken (endast black): ersätt om möjligt alla enkla citattecken med dubbla

Sortering görs med isort, som kan sortera importsatser i tre grupper:
- standardbibliotekets importer (re, os, sys, json, ...)
- tredjepartsmoduler (PyQt5, pandas, dateutil, ...)
- förstapartsmoduler (qgis, processing, ...)

Åtgärderna underlättar konsekvent utveckling enligt branschpraxis och förbättrar kodens kvalitet, enhetlighet och läsbarhet samt arbetseffektiviteten, särskilt tillsammans med versionshantering.

![bild39](images/entries/4d955fb378b92e625bbfbd84e720d680fecbd063.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Växla Pythonkonsolen till ett helt huvudfönster
Samma växlingsknapp som i 3D-kartytor och attributtabeller gör det enkelt att växla Pythonkonsolen mellan ett eget huvudfönster och en dockad widget.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Formatera om HTML-kod i kodredigerare
Redigerare som använder klassen `QgsCodeEditorHTML` kan formatera om HTML-kod för bättre läsbarhet i QGIS. För att tolka XML- och HTML-data måste biblioteken BeautifulSoup4 eller lxml vara installerade i Python-miljön.

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Viktiga rättelser
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| GeoJSON-ID:n stöds endast i begränsad omfattning (bara läsning av sträng-ID:n stöds) | [#53214](https://github.com/qgis/QGIS/issues/53214) | Endast analys – rättning utanför omfattningen | Orapporterat – \[Städning\] QgsOgrFeatureIterator(): ta bort (förhoppningsvis!) onödig kod för delmängdssträngar |
| Minnesläcka vid \"Order by\" | [#53198](https://github.com/qgis/QGIS/issues/53198) | [PR #53266](https://github.com/qgis/QGIS/pull/53266) | Ej tillämpligt |
| QGIS webbläsarpanel är mycket långsam när en katalog med flera GDB öppnas | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53267](https://github.com/qgis/QGIS/pull/53267) | Bygget fungerar inte med armv7 på openSUSE Tumbleweed |
| Lägg till .pgwx som möjlig filtyp för världsfil till georefererade PNG-filer | [#53125](https://github.com/qgis/QGIS/issues/53125) | [GDAL PR 7864](https://github.com/OSGeo/gdal/pull/7864) | Ej tillämpligt – rättning i GDAL |
| Kontrollvillkor misslyckades vid filtrering av ett GeoParquet-lager | [#53301](https://github.com/qgis/QGIS/issues/53301) | [GDAL PR 7882](https://github.com/OSGeo/gdal/pull/7882) | Ej tillämpligt – rättning i GDAL |
| Angivna URL-parametrar sparas inte för WFS/OGC API Features-anslutningar | [#49154](https://github.com/qgis/QGIS/issues/49154) | Försök att återskapa felet – för komplicerat | Fältdomänen skapades felaktigt |
| Fältdomänen skapades felaktigt | [#52318](https://github.com/qgis/QGIS/issues/52318) | [PR #53314](https://github.com/qgis/QGIS/pull/53314) | [PR #53349](https://github.com/qgis/QGIS/pull/53349) |
| GPKG-filer tar längre tid att öppna i nyare versioner | [#53525](https://github.com/qgis/QGIS/issues/53525) | [PR #53566](https://github.com/qgis/QGIS/pull/53566) | Återstår |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Sandro Santilli (strk)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| QGIS parallellförskjutna linje visar vinkelräta markeringar | [#53165](https://github.com/qgis/QGIS/issues/53165) | [PR #53234](https://github.com/qgis/QGIS/pull/53234) | [PR #53308](https://github.com/qgis/QGIS/pull/53308) |
| Oväntat beteende hos algoritmen för ensidig buffert | [#52795](https://github.com/qgis/QGIS/issues/52795) | [GEOS PR 912](https://github.com/libgeos/geos/pull/912) | Ej tillämpligt – rättning i GEOS |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Sandro Santilli (strk)](http://strk.kbt.io/)
### Funktion: Felrättningar av Alessandro Pasotti (itOpen / qcooperative)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Uttrycket för filtrering av teckenförklaringen har ofullständig kontext | [#53229](https://github.com/qgis/QGIS/issues/53229) | [PR #53296](https://github.com/qgis/QGIS/pull/53296) | I kö |
| LineString visas förskjuten i CRS 3857 med brytpunktsverktyget när \"Clip Features to Canvas Extent\" är aktiverat | [#45200](https://github.com/qgis/QGIS/issues/45200) | [PR #53384](https://github.com/qgis/QGIS/pull/53384) | I kö |
| QGIS Server WMTS returnerar fel WGS84BoundingBox för lagret | [#53213](https://github.com/qgis/QGIS/issues/53213) | Kan inte återskapa felet | Formuläret visar slumpmässigt inte värden utom när \"Editing Mode\" aktiveras |
| OGC API Features ignorerar rubriken \"X-Qgis-Service-Url\" | [#53367](https://github.com/qgis/QGIS/issues/53367) | Åtgärdas inte | Den fasta storleken på teckenförklaringen respekteras inte när en layout exporteras |
| Fäster vid slumpmässiga brytpunkter efter delning av objekt | [#53040](https://github.com/qgis/QGIS/issues/53040) | Kan inte återskapa felet | Kartografisk etikettplacering med \"Distance Offset: From Symbol Bounds\" visar förskjutning för MultiPoint-objekt |
| Lager som återges som grupp verkar kringgå alternativet \"Lock Layers\" i utskriftslayouten. | [#53379](https://github.com/qgis/QGIS/issues/53379) | [PR #53428](https://github.com/qgis/QGIS/pull/53428) | Köad men PR har ännu inte granskats |
| Kartlayout: Uttrycket för teckenförklaringsobjektet visas felaktigt | [#53244](https://github.com/qgis/QGIS/issues/53244) | [PR #53434](https://github.com/qgis/QGIS/pull/53434) | Inte värt besväret, inte kritiskt |
| Parametern opacities tillämpas inte på etiketter i GetMap-begäranden | [#48020](https://github.com/qgis/QGIS/issues/48020) | [PR #53438](https://github.com/qgis/QGIS/pull/53438) | Köad men PR har ännu inte granskats |
| Listan i \"Link to existing child features\" hjälper inte användaren att välja rätt underordnade objekt | [#53410](https://github.com/qgis/QGIS/issues/53410) | Åtgärdas inte | Objektfästning på linjer fungerar inte för bågelement |
| Attributformulärets komponenter inaktiveras inte när tillståndet \"Editable\" är datadefinierat och lagret inte är i redigeringsläge | [#53031](https://github.com/qgis/QGIS/issues/53031) | [PR #53506](https://github.com/qgis/QGIS/pull/53506) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Alex Bruy (LutraConsulting)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| \[Uttryck\]: Hjälp för operatorn \"//\" saknas | [#52094](https://github.com/qgis/QGIS/issues/52094) | [PR #53355](https://github.com/qgis/QGIS/pull/53355) | [PR #53396](https://github.com/qgis/QGIS/pull/53396) |
| Omsampling eller omskalning av en rasterbild finns varken som menykommando eller i bearbetningsverktygslådan | [#49208](https://github.com/qgis/QGIS/issues/49208) | [PR #53356](https://github.com/qgis/QGIS/pull/53356) | Fel när algoritmdialogrutor stängs: RuntimeError: wrapped C/C++ object of type QgsMapToolCapture has been deleted |
| Modellbyggarens export eller körning som Python hanterade inte radbrytningar i algoritmkommentarer | [#50715](https://github.com/qgis/QGIS/issues/50715) | [PR #53358](https://github.com/qgis/QGIS/pull/53358) | [PR #53397](https://github.com/qgis/QGIS/pull/53397) |
| Knappen Add för att lägga till XYZ-lager via datakällhanteraren förblir inaktiverad | [#52622](https://github.com/qgis/QGIS/issues/52622) | [PR #53359](https://github.com/qgis/QGIS/pull/53359) | [PR #53404](https://github.com/qgis/QGIS/pull/53404) |
| Utdata från algoritmen hoppar till övre vänstra hörnet när de flyttas | [#51757](https://github.com/qgis/QGIS/issues/51757) | [PR #53363](https://github.com/qgis/QGIS/pull/53363) | [PR #53402](https://github.com/qgis/QGIS/pull/53402) |
| Kolumnen Namn visar alltid alias i stället för fältnamn i algoritmen för omstrukturering av fält | [#53028](https://github.com/qgis/QGIS/issues/53028) | [PR #53365](https://github.com/qgis/QGIS/pull/53365) | [PR #53407](https://github.com/qgis/QGIS/pull/53407) |
| Sentinel 1-dataset fungerar inte korrekt | [#52694](https://github.com/qgis/QGIS/issues/52694) | Inget fel, fel dataformat har valts för stora och komplexa geometrier | Generera XYZ-rutor (MBTiles) – fel vid körning |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alex Bruy (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| QgsRasterIterator.readNextRasterPart() har en minnesläcka | [#53412](https://github.com/qgis/QGIS/issues/53412) | [PR #53444](https://github.com/qgis/QGIS/pull/53444) | [PR #53445](https://github.com/qgis/QGIS/pull/53445) |
| Alternativ för vissa värden i bearbetningen sparas inte när fönstret stängs | [#53204](https://github.com/qgis/QGIS/issues/53204) | [PR #53458](https://github.com/qgis/QGIS/pull/53458) | Nej |
| Det går inte att importera lager från en PostGIS-vy eller materialiserad vy utan primärnyckel | [#52943](https://github.com/qgis/QGIS/issues/52943) | Inget fel |  |
| Oönskade brytpunkter vid spårning | [#52935](https://github.com/qgis/QGIS/issues/52935) |  |  |
| Topologikontrollen markerar inte alla överlappningsfel på kartytan | [#52903](https://github.com/qgis/QGIS/issues/52903) | [PR #53470](https://github.com/qgis/QGIS/pull/53470) |  |
| Det går inte att ange intervallstorleken för fast intervall i graderad återgivning | [#52356](https://github.com/qgis/QGIS/issues/52356) | [PR #53479](https://github.com/qgis/QGIS/pull/53479) | [PR #53508](https://github.com/qgis/QGIS/pull/53508) |
| Vektorkakellager klipps inte till layoutens kartram när masken är aktiverad | [#52347](https://github.com/qgis/QGIS/issues/52347) | Fel i Qt |  |
| Funktionen Splitfeatures | [#52145](https://github.com/qgis/QGIS/issues/52145) | [PR #53526](https://github.com/qgis/QGIS/pull/53526) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ett rensat profildiagram ritas om när ett lager slås på eller av | [#48117](https://github.com/qgis/QGIS/issues/48117) | [PR #53468](https://github.com/qgis/QGIS/pull/53468) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Teckenförklaringen uppdateras inte dynamiskt när en atlas används | [#53442](https://github.com/qgis/QGIS/issues/53442) | Arbete pågår |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL-problem (GitHub, om rapporterade) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Många regressioner på högupplösta skärmar har rättats efter de förbättringar som infördes i 3.32 | Flera | [PR #53556](https://github.com/qgis/QGIS/pull/53556), [PR #53533](https://github.com/qgis/QGIS/pull/53533), [PR #53531](https://github.com/qgis/QGIS/pull/53531) | [PR #53517](https://github.com/qgis/QGIS/pull/53517) |
| Inför fullständigt stöd för de nya VSI-arkivformaten i GDAL 3.7 | [PR #53515](https://github.com/qgis/QGIS/pull/53515) | Ej tillämpligt |  |
| Spara uppdaterade PostgreSQL-inloggningsuppgifter i lagrets källa | [#37632](https://github.com/qgis/QGIS/issues/37632) | [PR #53465](https://github.com/qgis/QGIS/pull/53465) | Ej tillämpligt |
| Rensa anslutningar till iface-signaler när bearbetningsinsticksmodulen avlastas | [#53455](https://github.com/qgis/QGIS/issues/53455) | [PR #53461](https://github.com/qgis/QGIS/pull/53461) | För stor risk i förhållande till nyttan |
| Undvik att gränssnittet låser sig när fönstret Kör SQL stängs | Ej rapporterat | [PR #53448](https://github.com/qgis/QGIS/pull/53448) | För riskabelt |
| Rensa tomma Python-loggfiler från faulthandler på ett säkert sätt | [#50609](https://github.com/qgis/QGIS/issues/50609) | [PR #53417](https://github.com/qgis/QGIS/pull/53417) | För riskabelt |
| Rätta en krasch när QGIS stängs | Ej rapporterat | [PR #53414](https://github.com/qgis/QGIS/pull/53414) | [PR #53418](https://github.com/qgis/QGIS/pull/53418) |
| Rensa projektarkivets filer korrekt innan arkivet töms eller ersätts | [#53034](https://github.com/qgis/QGIS/issues/53034) | [PR #53400](https://github.com/qgis/QGIS/pull/53400) | För riskabelt |
| Öppna inte dataset när katalogerna i QGIS webbläsarpanel fylls för att avgöra om lager kan släppas där | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53398](https://github.com/qgis/QGIS/pull/53398) | Uppskjutet |
| Rätta en krasch när en post skrivs till bearbetningshistoriken | Ej rapporterat | [PR #53394](https://github.com/qgis/QGIS/pull/53394) | Ej tillämpligt |
| Rätta problemet som gör att valt CRS ignoreras | [#53309](https://github.com/qgis/QGIS/issues/53309) | [PR #53393](https://github.com/qgis/QGIS/pull/53393) | Rätta suddiga stilikoner i dialogrutan för projektegenskaper på högupplösta skärmar |
| Rätta att GRASS-leverantören hänvisar till föråldrad hjälpdokumentation | [#53105](https://github.com/qgis/QGIS/issues/53105) | [PR #53372](https://github.com/qgis/QGIS/pull/53372) | [PR #53375](https://github.com/qgis/QGIS/pull/53375) |
| Rätta rotation och justering av punkttextanteckningar | Ej rapporterat | [PR #53337](https://github.com/qgis/QGIS/pull/53337) | Ej tillämpligt |
| Utöka intervallet för z-index i snurrutan för anteckningar | Ej rapporterat | [PR #53319](https://github.com/qgis/QGIS/pull/53319) | [PR #53326](https://github.com/qgis/QGIS/pull/53326) |
| Rätta felaktig skalning av textens bakgrundsmarkörer i anteckningar | Ej rapporterat | [PR #53318](https://github.com/qgis/QGIS/pull/53318) | Rätta krasch vid ogiltiga GRASS-lagersökvägar |
| Markera OneDrives fjärrmappar som fjärrmappar eftersom sökvägarna är långsamma att öppna i Windows. | [#51710](https://github.com/qgis/QGIS/issues/51710) | [PR #53315](https://github.com/qgis/QGIS/pull/53315) | För riskabelt |
| Rätta krasch när nya GRASS-kartområden skapas genom att trycka på \"Set\" utan att välja en region | Ej rapporterat | [PR #53293](https://github.com/qgis/QGIS/pull/53293) | [PR #53311](https://github.com/qgis/QGIS/pull/53311) |
| Rätta testresultat för anpassade koordinattransformationer | [#52184](https://github.com/qgis/QGIS/issues/52184) | [PR #53292](https://github.com/qgis/QGIS/pull/53292) | [PR #53353](https://github.com/qgis/QGIS/pull/53353) |
| Skapa inte alfaband för ovridna raster med söder uppåt | [#50879](https://github.com/qgis/QGIS/issues/50879) | [PR #53290](https://github.com/qgis/QGIS/pull/53290) | [PR #53310](https://github.com/qgis/QGIS/pull/53310) |
| Gör QGIS webbläsarpanel betydligt snabbare när många filer visas | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53268](https://github.com/qgis/QGIS/pull/53268) | [PR #53299](https://github.com/qgis/QGIS/pull/53299) |
| För vidare återgivarens användningsläge från algoritmen för hämtning av vektorrutor | [#53183](https://github.com/qgis/QGIS/issues/53183) | [PR #53258](https://github.com/qgis/QGIS/pull/53258) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
