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

QGIS 3.32 är en stor utgåva av QGIS-projektet som innebär ett betydande framsteg för geospatial teknik inom öppen källkod. Utvecklargemenskapen har infört flera nya funktioner och förbättringar för att utnyttja potentialen i geospatiala data.

Bland många användbarhetsförbättringar har version 3.32 det efterlängtade inbyggda stödet för bearbetning av punktmoln i QGIS. Det gör QGIS Desktop till ett kraftfullt verktyg för bearbetning av LiDAR-data.

Denna milstolpe har till stor del blivit möjlig tack vare gemenskapens bidrag till den framgångsrika [insamlingen](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/) som finansierade utvecklingen, QGIS-gemenskapen och de [förbättringsförslag](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263) som användes för att förvalta bidragen. Därtill kommer utvecklingsföretagens samarbete och de enskilda utvecklarnas enastående insatser för att bygga dessa verktyg till allas nytta.

Utgåvan innehåller också många förbättringar för utvecklare, utökningar av nya funktioner som profilplottar och bearbetningsramverket samt ett nytt ramverk för sensordata som integrerar QGIS närmare med datainsamlingsutrustning och underlättar skapandet av nästa generations intelligenta lösningar.

För en snabb överblick över alla nya funktioner kan du se videon med höjdpunkterna på YouTube: <https://www.youtube.com/watch?v=ZtE1Az-zpf0>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/ZtE1Az-zpf0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell förteckning över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Om du vill bli officiell stödmedlem i projektet finns mer information på vår [sida för stödmedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och finansiera felrättningar. Nedan finns en fullständig lista över våra nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: Förhandsgranska karttips
Ett fönster för förhandsgranskning av karttips har lagts till i dialogrutorna för raster- och vektorlagers egenskaper för att underlätta utformningen av karttips.

![bild3](images/entries/9e24454517900953b1b667e670c553ac29f10d58.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Mätverktyget kan kopiera koordinater
Mätdialogrutan har utökats med följande funktioner:
- Kolumnerna X och Y med X- och Y-koordinater
- Den första raden i tabellen innehåller bara koordinaterna (inget avstånd)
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
### Funktion: Visa värderelationens beskrivning när pekaren hålls över kombinationsrutan
Ett verktygstips med en beskrivning visas nu när pekaren hålls över värdet i relationsredigerarens listruta.

Verktygstipset visar beskrivningen av det aktuella objektet enligt inställningen för \"description column\" i konfigurationspanelen för värderelationer.

![bild6](images/entries/369ecca5320fe09a8f2657463df647c5526a496c.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Dockningsåtgärder för 2D-kartvyer
Åtgärden för att docka och frigöra 2D-kartvyer har lagts till för att motsvara beteendet i 3D-kartvyer.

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
### Funktion: Vänd zoomriktningen för mushjulet
Det finns nu en inställning för att vända mushjulets zoomriktning (rullning framåt zoomar ut)

Inställningen påverkar zoomning med mushjulet i flera sammanhang, inklusive:
- i kartytan (`QgsMapCanvas`)
- i kartöversikten (`QgsMapOverviewCanvas`)
- i layoutvyn (`QgsLayoutView`)
- i layoutens kartobjekt när verktyget \"move item content\" är aktivt (`QgsLayoutViewToolMoveItemContent`)
- i höjdprofilens kartyta (`QgsElevationProfileCanvas`)
- I modelleditorns grafikvy (`QgsModelGraphicsView`)

![bild9](images/entries/b242e0115f29586846d88d6d0cfb1d5f6f9760f0.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Rotation för geografiska bokmärken
Kartrotation kan nu sparas och tillämpas i geografiska bokmärken. Funktionen omfattar en ny snabbmeny i panelen för hantering av geografiska bokmärken.

![bild10](images/entries/ea7e07b0c6a753ab205dd31d20454a4006c17bba.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Annotationer
### Funktion: Förbättrade anteckningsverktyg
Anteckningsverktygens beteende har förbättrats på flera sätt, bland annat genom att:
- Förhindra att en anteckning ändrar storlek när pekaren inte befinner sig över ramen
- Lägga till en snabbmeny för anteckningsobjekt när ett anteckningsverktyg är aktiverat
- Ta bort den odokumenterade `toggleTextItemVisibilities` (växlade synligheten för textannoteringar med Ctrl+T)
- Förbättra markering och storleksändring, inklusive hantering av överlappande annoteringar

![bild11](images/entries/fe30ec582f3b10338c05db078429751c06c890af.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Förhandsgranska annoteringar direkt
En kryssruta för \"live update\" i anteckningsredigerarna gör det möjligt att direkt granska det återgivna innehållet.

![bild12](images/entries/a969c1ce6990854c84031bc4b7085b799c03f32f.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## 3D-funktioner
### Funktion: Förbättrat mätverktyg i 3D
Mätverktyget i 3D-scener har förbättrats på följande sätt:
- Det går att mäta på punkter i punktmoln
- Visar cirkelformade markörer i hörnen på 3D-mätlinjen
- När användaren flyttar musen följer mätlinjens sista hörn med, men mätresultatet uppdateras först vid klick
- Mätningar tas inte längre bort när kameran flyttas
- Det går att ångra genom att trycka på Backsteg eller Delete för att ta bort den senaste mätningen
- Det går att rensa mätningar med Esc, precis som i motsvarande 2D-verktyg
- 3D-mätlinjer återges ovanpå andra 3D-objekt så att de inte skyms

Logiken för objektmarkering har också omarbetats för bättre kontroll. Identifieringsverktyget i 3D har förbättrats för att undvika störningar vid kameranavigering och ett fel som gav felaktiga objekt-ID:n i vissa fall har rättats.

![bild13](images/entries/65d6c0b4ab0c187c6a4b1e9f2f6c6483708cfce4.webp)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Punktmoln
### Funktion: Inbyggd bearbetningsleverantör för punktmoln
En ny inbyggd bearbetningsleverantör för punktmolnsalgoritmer har tillkommit i enlighet med [QEP 263](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

Leverantören använder kommandoradsverktyget [pdal_wrench](https://github.com/PDAL/wrench) och stöder för närvarande följande algoritmer:
- Information: Ger grundläggande metadata om punktmolnet, till exempel antal punkter, utbredning och CRS
- Konvertera format: Konverterar punktmolnet till ett annat format, till exempel LAS till LAZ
- Projicera om: Projicerar om punktmolnet till ett annat CRS
- Rätta projektion: Rättar eller tilldelar CRS för en punktmolnsfil
- Klipp: Klipper punktmolnet med en eller flera polygoner
- Sammanfoga: Sammanfogar flera punktmoln i en enda fil
- Kakla: Skapar kakel från indata
- Glesa ut: Skapar en glesare version av punktmolnet
- Gräns: Exporterar ett vektorlager med punktmolnets gränser
- Täthet: exporterar en rasterfil där varje cell innehåller antalet punkter inom cellens yta
- Exportera till raster: Exporterar punktmolnsdata till ett tvådimensionellt raster
- Exportera till vektor: Exporterar punktmolnsdata till ett vektorlager med 3D-punkter
- Exportera till raster (TIN): Exporterar punktmolnsdata till ett tvådimensionellt raster genom triangulering av punkterna
- Filtrera: Extraherar en delmängd av punktmolnet med PDAL-uttryck

Eftersom pdal_wrench kräver PDAL \>= 2.5.0 är den nya bearbetningsleverantören bara tillgänglig när versionskravet för PDAL är uppfyllt.

![bild14](images/entries/e6c8922d1f55cc29aeceb514da8253f9b5b36edf.webp)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Uttrycksbyggare för punktmoln i bearbetningsramverket
En ny widget för att bygga punktmolnsuttryck finns i det grafiska gränssnittet. Den gör det enkelt att skapa punktmolnsfilter på samma sätt som i QGIS befintliga uttrycksbyggare.

I QGIS API har parametern `QgsProcessingParameterExpression` utökats med typerna `Qgis` och `PointCloud`. Om parametern har typen `PointCloud` används uttrycksbyggaren för punktmoln. För bakåtkompatibilitet använder en uttrycksparameter typen `Qgis` som standard.

Klassen `QgsPointCloudExpression` har också fått en ny metod för att konvertera QGIS uttryck för punktmoln till [PDAL-uttryck](https://pdal.io/en/latest/stages/expression.html).

Befintliga PDAL-algoritmer som använder uttrycksfilter har uppdaterats för att använda uttrycksparametrar i stället för strängar.

![bild15](images/entries/f69a04fbddde3eee72333fab2c1af0c58582aaae.webp)

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Filtrering efter rektangel och uttryck i PDAL-algoritmer
Möjligheten att filtrera punktmoln från indata efter rektangel (utbredning) och uttryck har lagts till i följande PDAL-algoritmer:
- gräns
- klipp
- täthet
- exportera till raster (normal variant och TIN)
- exportera till vektor
- sammanfoga
- glesa ut

Det gör det möjligt att bearbeta enbart en delmängd av punkterna i indatafilerna utan att behöva ett mellanliggande filtreringssteg eller tillfälliga filer.

För den som bara behöver filtrera finns också en separat algoritm, Filtrera, som kan filtrera efter utbredning, uttryck eller en kombination av dem.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ny parametertyp för punktmolnsattribut
Användbar för punktmolnsalgoritmer som hanterar attribut, till exempel vid export av specifika attributvärden till raster eller vid filtrering av punktmoln.

Detta gör också API-anropet `parameterAsFields` föråldrat. Använd i stället `parameterAsStrings` för både fält och punktmolnsattribut.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Visa virtuella punktmoln (VPC) i 3D-vyer
Virtuella punktmoln kan renderas i 3D-vyer. För att styra prestandan anges ett tröskelvärde för delindex. Vyn renderar punktmolnets delar bara när det är lämpligt och visar annars begränsningsområdet för respektive delindex.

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
### Funktion: Stöd för hyperlänkar vid export av HTML-formaterade etiketter
QGIS-etiketter med HTML-innehåll stöder nu inbäddade fungerande hyperlänkar vid export av layouter till exempelvis PDF.

Funktionen finansierades av Kanton Schaffhausen

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Filtrera layoutens teckenförklaring efter flera länkade kartobjekt
I stället för att begränsa filtreringen av layoutens teckenförklaring till en enda länkad karta går det nu att filtrera efter flera kartor. Det är användbart när en layout har flera kartor med olika skalor och utbredningar och en gemensam teckenförklaring ska visa alla symboler som syns på kartorna.

Arbetssättet är oförändrat genom att teckenförklaringar fortfarande länkas till ett enda huvudsakligt kartobjekt. Kartan används för att avgöra vid vilken skala och med vilka andra kartberoende egenskaper symbolerna ska återges. Alternativet \"Only show items inside linked maps\" filtrerar fortfarande teckenförklaringen automatiskt efter innehållet i de huvudsakliga länkade kartorna. En ny alternativknapp, \"...\", bredvid kryssrutan låter dock användaren välja fler kartor i layouten som ska beaktas när synliga objekt fastställs:

![bild18](images/entries/3246252a68bf9e6ecbd8d54d20b477305ec8f79a.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Uttryck
### Funktion: Lägg till funktionerna ltrim/rtrim
Gör det möjligt att ta bort blanksteg eller andra tecken enbart i början eller slutet av strängar

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Digitalisering
### Funktion: Lista över fältvärden i dialogrutan för sammanslagning av objekt
När objekt slås samman kan användaren nu välja bland värdena i de markerade objekten i stället för att skriva in ett fältvärde manuellt.

![bild19](images/entries/01bce8523b3c79ad48ae040c8a5d446c4aa338ae.webp)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Fler alternativ för vanliga vinklar vid avancerad digitalisering
Alternativen för vanliga vinklar vid avancerad digitalisering har utökats med följande:
- Nya vanliga vinklar på 0,1°, 0,5° och 1,0°
- Ett nytt alternativ visar aktuell vanlig vinkel i den flytande kontextwidgeten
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
Förbättra attributtabellernas inläsningstid när de innehåller dolda virtuella fält och, i mer begränsad omfattning, dolda icke-virtuella fält.

Funktionen finansierades av QTIBIA Engineering och QCooperative.

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Datahantering
### Funktion: Kopiera ett cellintervall från fönstret med SQL-resultat
Det går att markera ett intervall av celler och kopiera dem till urklipp. Resultaten kopieras både som oformaterad text och HTML och kan därför enkelt klistras in som tabeller i kalkylprogram med mera.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ändrat beteende i dialogrutan Nytt fält och stöd för alias
När nya fält skapas visas alternativet ”Comment” nu bara för datakällor som stöder redigering av kommentarer. Då riskerar QGIS inte att tyst kasta bort informationen.

Detta ger också stöd för fältalias i dialogrutan för nya fält och utökar stödet för fältkommentarer och alias för OGR-format som stöds.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till tum som DistanceUnit-värde
Tum ingår nu bland giltiga kartenheter i QGIS.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Välj regel för fältdelning i formulärdialogrutan
I formulärdialogrutan för lageregenskaper finns nu alternativet \"field split policy\". Det visar vilken princip som används när ett fält delas och låter användaren ändra den vid behov.

Följande regler finns:
- duplicera värden
- ta bort värden
- använd standardvärde
- använd förhållandet mellan geometrierna

![bild22](images/entries/f53e5c49ba0c25415b7a5bd163cb94a1ab72ebcd.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Formulär och widgetar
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
Detta ger stöd för fältkommentarer och alias i bearbetningsalgoritmerna ”add field to attributes table” och ”refactor fields”. Fältkommentarer och alias kopieras också från källager till mållager när de finns.

Om utdatalagren inte stöder kommentarer eller alias visas tydliga varningar om begränsningen i bearbetningsloggen.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Algoritmen Bygg virtuellt punktmoln (VPC)
Den nya algoritmen låter användaren bygga filer med [virtuella punktmoln (VPC)](https://github.com/PDAL/wrench/blob/main/vpc-spec.md) som hänvisar till flera befintliga punktmolnsdatamängder. Då kan många punktmolnsfiler visualiseras och bearbetas som ett enda lager i QGIS.

Bearbetningsalgoritmen \"Build VPC\" har ytterligare alternativ för att bygga virtuella punktmoln:
- beräkna statistik från indata
- beräkna exakta gränser från indata
- bygga ett översiktspunktmoln

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Trådhantering i algoritminställningarna
En ny miljöinställning gör det enkelt att ange hur många trådar en algoritm ska använda när den kan arbeta med flera kärnor, till exempel TauDEM eller PDAL.

Funktionen har tillämpats på algoritmerna PDAL och TileXYZ.

![bild25](images/entries/d5a70cd3ed4a01b2e51381907b92b05256e13cc2.webp)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ändra den tillfälliga mappen via panelen för algoritminställningar
Enskilda bearbetningsalgoritmer kan nu ha en miljöinställning för att ange en egen tillfällig mapp som åsidosätter den konfigurerade sökvägen för tillfälliga filer. Det är användbart när ett visst verktyg kan behöva mycket diskutrymme och en särskild plats eller arbetsdisk krävs, eller när en viss disk eller sökväg ger bättre prestanda för en viss åtgärd.

![bild26](images/entries/e36dd209990541e93fdf7a3170596fe0f81ec920.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Låt bearbetningsdialogrutan åsidosätta standardinställningarna för bearbetningskontexten
En ny åtgärd, ”Algorithm Settings”, finns under knappen Avancerat i bearbetningsalgoritmernas gränssnitt. Den visar en panel där användaren kan styra allmänna bearbetningsinställningar för en **enskild körning** av algoritmen. Där kan användaren tillfälligt åsidosätta globala inställningar utan att ändra sina vanliga standardinställningar.

Innehåller inställningar för:
- hantering av ogiltiga geometrier (Till skillnad från det befintliga åsidosättandet per parameter gäller metoden här för ALLA indata till algoritmen)
- avstånds- och areaenheter för avstånds- och areamätningar

![bild27](images/entries/2039528616fa5e39d98dd01dc43899db654d3a45.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ytterligare parametrar för algoritmen gdal2xyz
Bearbetningsalgoritmen gdal2xyz från GDAL-leverantören har nu parametrarna `skipnodata`, `src` och `dstnodata`.

Funktionen utvecklades av [Luke Pinner](https://github.com/lpinner)
### Funktion: Lägg till alternativet \"Keep disjoint results separate\" i buffertalgoritmen
Om alternativet är markerat skrivs åtskilda delar i buffertresultatet ut som separata endelade objekt. Inställningen ger en funktion som liknar den i algoritmen ”dissolve”.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tillåt filteruttryck för vektorkällor
Ändringen lägger till alternativet \"feature filter\" tillsammans med de befintliga alternativen för objektgräns och hantering av ogiltiga geometrier för alla vektorindata till bearbetningslager.

Användaren kan ange ett uttryck för att dynamiskt välja en delmängd av lagret när verktyget körs, utan separata steg för att ställa in lagerfilter eller skapa delmängder av lagret.

![bild28](images/entries/032c4a9555a7debad18a2fd8fb4b84a09e94eb3b.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för bilder i \*.HEIC-format i bearbetningsalgoritmen \"Import Photos\"
Algoritmen Import Photos kan nu importera `*.heic`-bilder med GDAL:s stöd för HEIF-bilder.

Funktionen utvecklades av [Chris Shucksmith](https://github.com/shuckc)
## Program- och projektalternativ
### Funktion: Uppdaterad inställningsredigerare
Gränssnittet för inställningsredigerare har gjorts om grundligt. Gränssnittet för avancerade inställningar har följande ändringar för användaren:
- Det går att välja mellan den gamla och nya inställningspanelen, och valet sparas
- En ”hidden”-inställning gör det möjligt att hoppa över varningen innan inställningsträdet visas
- Inställningarna har särskilda redigerare, till exempel stegrutor, kryssrutor och färgknappar
- Ändringar av inställningar genomförs nu först när Använd trycks in
- Aktuella inställningar visas kursivt medan inställningar som ska ändras visas i rött

Dessutom har inställnings-API:et ändrats väsentligt, bland annat genom följande:
- Klassen QgsSettingsEntryByValue har tagits bort. Endast referensbaserad åtkomst används nu.
- Den gamla QgsSettingsTreeWidget har bytt namn till QgsSettingsTreeWidgetOld (i app)

Följande nya API-klasser har införts:
- QgsSettingsTreeWidget och QgsSettingsTreeModel: trädkomponent och modell för att visa och redigera inställningarna
- QgsSettingsEditorWidgetWrapper (abstrakt): en basklass för att skapa och hantera en komponent för inställningsredigering
- QgsSettingsEditorWidgetWrapperTemplate (abstrakt): basklass för basklassen till inställningar som deklarerats i C++-API:et med typade metoder
- Klasser för inställningsredigerare: QgsSettingsStringEditorWidgetWrapper med flera
- QgsSettingsEditorWidgetRegistry: ett register över omslagsklasserna för inställningsredigerare

![bild29](images/entries/36a2db1e6a9448a1bdd4699bbeaa79057e912535.webp)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Välj användarprofil
I tidigare QGIS-versioner sparades den aktuella profilen i konfigurationsfilen profiles.ini när QGIS Desktop stängdes. Standardprofilen var alltså den som användes i den senast stängda QGIS-instansen.

En ny policy för profilval låter användaren välja hur standardprofiler bestäms med följande tre alternativ:
- Senaste profil: Det äldre läget som följer tidigare versioners beteende. Den senast stängda profilen används när en ny QGIS-instans öppnas.
- Standardprofil: Ange manuellt en standardprofil bland de befintliga profilerna som alltid används som standard utan kommandoradsflagga eller val i QGIS-gränssnittet
- Låt användaren välja vid start

När \"Let user choose\" är valt och det finns minst två profiler visas en dialogruta före startbilden. Där kan användaren välja profil eller skapa en ny som läses in automatiskt.

Oavsett vald policy används den enda profilen om det bara finns en. Om ingen profil finns skapas och används standardprofilen.

Användarprofiler har också ikoner så att användaren visuellt kan skilja sina aktiva profiler åt.

![bild30](images/entries/ac274c8186837f23d80df6142030a416efcdcb1e.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Profilplottar
### Funktion: Välj avståndsenhet för höjdprofiler
Användare kan nu välja en avståndsenhet som åsidosätter standarden, kartenheterna i kartans CRS, för både interaktiva höjdprofiler och höjdprofiler i layouter. För interaktiva profiler görs valet via inställningsknappen i verktygsfältet.

För layoutprofiler finns ett ytterligare alternativ som styr var avståndsenhetens suffix placeras. Följande alternativ styr visningen av enhetssuffix:
- dölj suffixen
- visa för alla värden
- visa för det första värdet
- visa för det sista värdet
- visa för både det första och det sista värdet.

Det går för närvarande inte att erbjuda enhetsval för den vertikala axeln, eftersom den är dimensionslös. Det kräver stöd för vertikala KRS i QGIS enligt [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267).

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Exportera höjdprofiler
Ett nytt alternativ med flera möjligheter att exportera höjdprofiler har lagts till i höjdprofilens verktygsfält.

Profilplottar kan nu exporteras som:
- 3D-objekt: Exporterar profillinjen som 3D-tvärsnitt med z-värden från höjdskivorna
- 2D-profil: exporterar profilen som ett diagram över avstånd och höjd, som det som visas i höjdprofilpanelen
- Avstånds-/höjdtabell: Exporterar de samplade avstånds- och höjdvärdena som en tabell

Resultaten kan sparas som DXF- eller CSV-filer eller i något av de vanliga spatiala vektorformat som stöder skrivning, till exempel Shapefile och GeoPackage.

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
### Funktion: Lägg till ett alternativ för att låsa horisontell och vertikal skala till samma värde
När alternativet är aktiverat hålls den horisontella och vertikala skalan alltid lika. En lutning på 45 grader visas då alltid som 45 grader i profilen.

Funktionen finansierades genom [gräsrotsfinansiering av punktmolnsbearbetning och förbättringar av 3D-data](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Sensorer
### Funktion: Grundläggande ramverk för sensorer
Ett grundläggande sensorramverk tillhandahåller ett register över sensortyper, en sensorhanterare och tre enkla QIODevice-baserade sensortyper:
- TCP-socket
- UDP-socket
- Seriell port

En sensorhanterare är knuten till varje projektinstans och gör det möjligt att registrera sensorer i projektfilerna. Till skillnad från andra indata, till exempel en positioneringsenhet, betraktas sensorer som mer projektspecifika datakällor. Den stora fördelen med projektbaserade sensorer är att de blir lättare att flytta och dela mellan användare.

Den nya funktionen `sensor_data()` finns i projektets uttryckskontext och returnerar de senast insamlade sensorvärdena för ett visst sensornamn. En valfri giltighetstid i millisekunder gör att uttrycket kan förkasta värden som är äldre än den angivna tiden.

![bild31](images/entries/79f13eef3f01b425e4523a9dd9b0922a97712d4f.gif)

Funktionen finansierades av [Sevenson Environmental Services](https://sevenson.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Register och konfigurationskomponenter för sensorernas gränssnitt
Konfigurationskomponenter finns för sensortyperna TCP, UDP och seriell port. Med dem kan användaren konfigurera, lägga till och ta bort sensorer i sensorpanelen i dialogrutan för projektegenskaper.

Implementeringen innehåller ett register för sensorernas grafiska gränssnitt som gör det enkelt att skapa ytterligare Python-sensorer och distribuera dem som insticksmoduler.

![bild32](images/entries/59e82c99ec67a2bd1778543c7fa649a02e5fcf70.webp)

Funktionen finansierades av [Sevenson Environmental Services](https://sevenson.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Panel för sensoralternativ i dialogrutan för projektegenskaper
En sensorwidget visar registrerade sensorer i projektet i en tabell och har åtgärder för att ansluta och koppla från sensorer. Tabellen nås via en ny sensorpanel i dialogrutan för projektegenskaper.

![bild33](images/entries/e797ad206e4fbb63387d98411d8e08c6a6fe0f47.webp)

Funktionen finansierades av [Sevenson Environmental Services](https://sevenson.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Bläddrare
### Funktion: Ange fältkommentarer i bläddraren
När leverantören stöder det kan användaren via en ny åtgärd i webbläsarens snabbmeny ange eller ändra fältets kommentar i datakällan.

Det stöds för närvarande av OGR-format med stöd för fältkommentarer, till exempel GPKG, ESRI File Geodatabase, NetCDF och GeoParquet, samt av PostgreSQL-datakällor.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ange fältalias i bläddraren
När leverantören stöder det kan användaren via en ny åtgärd i webbläsarens snabbmeny ange eller ändra fältets alias i datakällan.

Det stöds för närvarande av OGR-format med stöd för fältkommentarer, till exempel GPKG, ESRI File Geodatabase, NetCDF och GeoParquet, samt av PostgreSQL-datakällor.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Dataleverantörer
### Funktion: Läs in lager parallellt när ett projekt öppnas
QGIS läser nu in lager som stöds parallellt när ett projekt öppnas. Det förkortar inläsningstiden betydligt i vissa fall, till exempel när projektet innehåller många fjärrlager.

För att ett lager ska kunna läsas in parallellt i en arbetstråd måste lagrets dataleverantör stödja parallell inläsning. Det gör för närvarande GDAL- och PostgreSQL-leverantörerna.

En ny avancerad inställning gör det möjligt att vid behov inaktivera detta beteende.

![bild34](images/entries/809438ef5d3fd9f3574891be96131f9d113562d9.webp)

Funktionen finansierades av [KoBold Metals](https://www.koboldmetals.com/)

Funktionen utvecklades av [Vincent Cloarec](https://github.com/vcloarec)
### Funktion: Implementera serverbaserad filtrering enligt del 1 eller del 3
Dataleverantören för WFS/OGC API for Features (OAPIF) har utökats med stöd för fler filterkriterier enligt öppna standarder.

Nya funktioner omfattar:
- Stöd för filtrering efter objektegenskaper (OGC API Features del 1 – /rec/core/fc-filters). Listan över sökbara objekt hämtas från slutpunkten /api.
- Stöd för filtrering enligt OGC API Features del 3 – CQL2-text
- Skicka valt CRS till frågebyggarens gränssnitt
- Implementera översättning av getFeature()-uttryck

För kompatibilitet med CQL2-text måste serverns `/conformance` ange minst följande uppgifter:
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/filter>
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/features-filter>
- <http://www.opengis.net/spec/cql2/1.0/conf/cql2-text>
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-cql2>

Slutpunkten `/collections/{collid}/queryables` anropas för att hämta de sökbara egenskaperna.

Ytterligare konformitetsklasser för avancerad filtrering omfattar följande:
- <http://www.opengis.net/spec/cql2/1.0/conf/advanced-comparison-operators>: för IN, BETWEEN, LIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/case-insensitive-comparison>: för ILIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-spatial-operators>: för `intersects(geomcolumn, geomFromWkt('POINT(x y)'))` och `bbox_intersects(geomcolumn, geomFromWkt('WKT LITERAL'))`

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Visa alternativet att läsa in vektorkakelkällor från filer i datakällhanteraren
Fliken Vektorkakel har nu alternativ för att välja \"Service\" (det befintliga anslutningsbaserade sättet att lägga till vektorkakel från nätkällor) eller \"File\" (ett nytt alternativ för att lägga till en datakälla direkt från VTPK- eller MBTiles-filer).

![bild35](images/entries/d882e2a88732692f8701f27c17fa60c6f376a29e.gif)

Funktionen finansierades av Landesamt für Vermessung und Geoinformation, Feldkirch, Österrike

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ytterligare användarstyrda egenskaper för vektorkakel
Datakällor med vektorkakel stöder nu användarstyrd lageropacitet och blandningslägen.

Dialogrutan för vektorkakellagrets egenskaper har också fått standardflikarna \"Source\" och \"Rendering\". Fliken Rendering innehåller lagrets skalberoende synlighet, precis som för andra lagertyper. Källfliken innehåller lagernamnet, åsidosättning av KRS och leverantörsspecifika källinställningar.

Det finns också källwidgetar för vektorkakelleverantörerna VTPK och MBTiles, så att sökvägen till källfilen kan styras.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Rätta stöd för brutna VTPK-/MBTiles-vektorkakellager och visa VTPK-filer i bläddraren
Vektorkakellager tillhandahåller nu alla nödvändiga API-delar för att hantera och hitta brutna lager, så att de fungerar som andra lagertyper. Genom att implementera moderna API:er för leverantörsmetadata för VTPK-leverantören visas dessutom VTPK-filer i bläddrarpanelen och blir lätta att hitta.

Funktionen finansierades av Landesamt für Vermessung und Geoinformation, Feldkirch, Österrike

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funktion: PDF-formatval för WMS GetPrint
Parametern `FORMAT_OPTIONS` i QGIS Server kan nu också användas för att skicka formatalternativ för PDF till WMS GetPrint. Det ger bättre kontroll över GetPrint-begäranden som skapar GeoPDF, exempelvis inställningar för georeferering och geometriförenkling.

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Konfigurerbar storlek på kapacitetscachen
Cachestorleken för QGIS Servers GetCapabilities-begäranden kan nu anges med `QGIS_SERVER_CAPABILITIES_CACHE_SIZE`, ett heltal som anger antalet begäranden som ska cachas. När alla platser är upptagna och ett cachat dokument tas bort loggas meddelandet \"Removed cached WMS capabilities document\".

Funktionen utvecklades av [Jürgen Fischer](https://github.com/jef-n)
### Funktion: Lägg till visningsnamn i GetFeatureInfo-svaret
En ny parameter, `WITH_DISPLAY_NAME`, lägger vid behov till visningsnamnet i svaret från `GetFeatureInfo`, på samma sätt som den befintliga parametern `WITH_MAPTIP`.

Funktionen finansierades av [3liz.com](https://3liz.com)

Funktionen utvecklades av [Étienne Trimaille](https://github.com/Gustry)
### Funktion: OGC API – Features: Lägg till fullständig sidnavigering på HTML-sidan för samlingsobjekt
För att göra det enklare att bläddra bland objekten och ge mer information har HTML-mallen fått följande:
- fullständig sidnavigering som alltid visar det totala antalet sidor
- valbar sidstorlek via en rullgardinslista
- antal matchande objekt
- antal returnerade objekt
- kontroller för sidstorlek och sidnavigering även längst ned på sidan

![bild36](images/entries/2fc23a3a7f310ae6cc53ae4ff676c5a96eb8c34a.webp)

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
## Programmerbarhet
### Funktion: Förbättrad hjälp i Pythonkonsolen
Ett särskilt kommando, `?`, har lagts till i Pythonkonsolen. Det visar ett hjälpmeddelande, identifierar viktiga variabler och ger hjälpfunktioner som underlättar utveckling i QGIS Desktop.

Hjälpfunktionerna `_pyqgis` och `_api` tar en instans eller klass som parameter och visar motsvarande objektsida i QGIS eller Qt-dokumentationen.

![bild37](images/entries/5eae659a4df942e04095e38fa5256e7c1436ae39.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Kör skalkommandon från Pythonkonsolen
QGIS Pythonkonsol efterliknar IPythons beteende för att köra systemkommandon.
- Kör valfritt kommandoradskommando med syntaxen `!<cmd>`. Konsolen startar en underprocess och skickar dess utdata till Pythonkonsolens utdatafönster.
- När underprocessen körs växlar Pythonkonsolens inmatning till STDIN-läge och skickar inmatade tecken till underprocessen. Det gör det möjligt att svara när underprocessen begär bekräftelse.
- Det ger enkel åtkomst till kommandon som pip för att installera och ta bort beroenden direkt i QGIS-projektets sammanhang
- När konsolen är i STDIN-läge avslutar Ctrl+C underprocessen.
- Tilldela resultatet från ett kommando till en variabel med syntaxen `var = !cmd`

![bild38](images/entries/6f4da5dd9d63b6c8e0914c4ad4e7e79ccdfea109.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Åtgärd för att formatera om kod i kodredigerare
En åtgärd, \"Formatera kod\", har lagts till i Pythonkonsolens redigerare för automatisk kodkontroll och formatering i likhet med moderna kodredigerare.

Ytterligare konfigurationsinställningar för åtgärden omfattar:
- Formatera vid sparande: Om alternativet är aktiverat formateras skriptet precis innan det sparas
- Sortera importer: Sortera importsatser med isort
- Maximal radlängd: Styr hur formateraren radbryter och var redigerarens linjal visas

I alternativen för formateraren går det att välja mellan kodkontrollverktygen autopep8 och black. Följande ytterligare alternativ finns:
- Nivå (endast autopep8). Se [Autopep8 aggressiveness level](https://pypi.org/project/autopep8/#more-advanced-usage)
- Normalisera citattecken (endast black): Ersätt om möjligt alla enkla citattecken med dubbla

Sorteringen görs med isort och ordnar importsatser i tre grupper:
- standardbibliotekets importer (re, os, sys, json, ...)
- tredjepartsmoduler (PyQt5, pandas, dateutil, ...)
- förstapartsmoduler (qgis, processing, ...)

Åtgärderna underlättar enhetlig utveckling enligt branschpraxis och förbättrar kodens kvalitet, konsekvens, läsbarhet och effektivitet, särskilt tillsammans med versionshantering.

![bild39](images/entries/4d955fb378b92e625bbfbd84e720d680fecbd063.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Växla Pythonkonsolen till ett helt huvudfönster
Samma växlingsknapp som i 3D-kartvyer och attributtabeller gör det enkelt att växla Pythonkonsolen mellan ett eget huvudfönster och en dockad widget.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Formatera om HTML-kod i kodredigerare
Redigerare som använder klassen `QgsCodeEditorHTML` kan formatera om HTML-kod för bättre läsbarhet i QGIS. För att tolka XML- och HTML-data måste biblioteken BeautifulSoup4 eller lxml vara installerade i Python-miljön.

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| GeoJSON-ID:n har begränsat stöd (endast inläsning av sträng-ID:n stöds) | [#53214](https://github.com/qgis/QGIS/issues/53214) | Endast analys – rättning utanför omfattningen | Orapporterat – \[Städning\] QgsOgrFeatureIterator(): ta bort (förhoppningsvis!) onödig kod för delmängdssträngar |
| Minnesläcka vid \"Order by\" | [#53198](https://github.com/qgis/QGIS/issues/53198) | [PR #53266](https://github.com/qgis/QGIS/pull/53266) | Ej tillämpligt |
| QGIS webbläsarpanel är mycket långsam när en katalog med flera GDB öppnas | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53267](https://github.com/qgis/QGIS/pull/53267) | Bygget fungerar inte med armv7 på openSUSE Tumbleweed |
| Lägg till .pgwx som möjlig typ av världsfil för georefererade PNG-bilder | [#53125](https://github.com/qgis/QGIS/issues/53125) | [GDAL PR 7864](https://github.com/OSGeo/gdal/pull/7864) | Ej tillämpligt – GDAL-rättning |
| Kontrollvillkoret misslyckas vid filtrering av ett GeoParquet-lager | [#53301](https://github.com/qgis/QGIS/issues/53301) | [GDAL PR 7882](https://github.com/OSGeo/gdal/pull/7882) | Ej tillämpligt – GDAL-rättning |
| Angivna URL-parametrar sparas inte för en WFS/OGC API – Features-anslutning | [#49154](https://github.com/qgis/QGIS/issues/49154) | Försökte återskapa felet – för komplicerat | Fältdomänen skapades felaktigt |
| Fältdomänen skapades felaktigt | [#52318](https://github.com/qgis/QGIS/issues/52318) | [PR #53314](https://github.com/qgis/QGIS/pull/53314) | [PR #53349](https://github.com/qgis/QGIS/pull/53349) |
| GPKG-filer tar längre tid att öppna i nyare versioner | [#53525](https://github.com/qgis/QGIS/issues/53525) | [PR #53566](https://github.com/qgis/QGIS/pull/53566) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Sandro Santilli (strk)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| QGIS parallellförskjutna linje visar problem med vinkelräta markeringar | [#53165](https://github.com/qgis/QGIS/issues/53165) | [PR #53234](https://github.com/qgis/QGIS/pull/53234) | [PR #53308](https://github.com/qgis/QGIS/pull/53308) |
| Märkligt beteende hos algoritmen för ensidig buffert | [#52795](https://github.com/qgis/QGIS/issues/52795) | [GEOS PR 912](https://github.com/libgeos/geos/pull/912) | Ej tillämpligt – GEOS-rättning |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Sandro Santilli (strk)](http://strk.kbt.io/)
### Funktion: Felrättningar av Alessandro Pasotti (itOpen / qcooperative)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Uttrycket för filtrering av teckenförklaringen har ofullständig kontext | [#53229](https://github.com/qgis/QGIS/issues/53229) | [PR #53296](https://github.com/qgis/QGIS/pull/53296) | i kö |
| LineString visas förskjuten i CRS 3857 med brytpunktsverktyget när \"Clip Features to Canvas Extent\" är aktiverat | [#45200](https://github.com/qgis/QGIS/issues/45200) | [PR #53384](https://github.com/qgis/QGIS/pull/53384) | i kö |
| QGIS Server WMTS returnerar fel WGS84BoundingBox för lagret | [#53213](https://github.com/qgis/QGIS/issues/53213) | Kan inte återskapa felet | Formuläret visar slumpmässigt inte värden utom när \"Editing Mode\" aktiveras |
| OGC API Features ignorerar rubriken \"X-Qgis-Service-Url\" | [#53367](https://github.com/qgis/QGIS/issues/53367) | Åtgärdas inte | Fast storlek för teckenförklaringen respekteras inte när en layout exporteras |
| Fästning mot slumpmässiga hörnpunkter efter delning av objekt | [#53040](https://github.com/qgis/QGIS/issues/53040) | Kan inte återskapa felet | Kartografisk etikettplacering med \"Distance Offset: From Symbol Bounds\" visar förskjutning för MultiPoint-objekt |
| Lager som återges som grupp verkar kringgå alternativet \"Lock Layers\" i utskriftslayouten. | [#53379](https://github.com/qgis/QGIS/issues/53379) | [PR #53428](https://github.com/qgis/QGIS/pull/53428) | I kö men PR:en har ännu inte granskats |
| Kartlayoutens kompositör – uttrycket för teckenförklaringsobjektet visas fel | [#53244](https://github.com/qgis/QGIS/issues/53244) | [PR #53434](https://github.com/qgis/QGIS/pull/53434) | Inte värt besväret, inte kritiskt |
| Parametern opacities tillämpas inte på etiketter i GetMap-begäranden | [#48020](https://github.com/qgis/QGIS/issues/48020) | [PR #53438](https://github.com/qgis/QGIS/pull/53438) | I kö men PR:en har ännu inte granskats |
| Listan i \"Link to existing child features\" hjälper inte användaren att välja rätt underordnade objekt | [#53410](https://github.com/qgis/QGIS/issues/53410) | Åtgärdas inte | Objektfästning på linjer fungerar inte för bågelement |
| Attributformulärets komponenter inaktiveras inte när tillståndet \"Editable\" är datadefinierat och lagret inte är i redigeringsläge | [#53031](https://github.com/qgis/QGIS/issues/53031) | [PR #53506](https://github.com/qgis/QGIS/pull/53506) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Alex Bruy (LutraConsulting)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| [Uttryck]: Hjälp för operatorn ”//” saknas | [#52094](https://github.com/qgis/QGIS/issues/52094) | [PR #53355](https://github.com/qgis/QGIS/pull/53355) | [PR #53396](https://github.com/qgis/QGIS/pull/53396) |
| Omsampling eller omskalning av en rasterbild finns inte i någon meny eller i bearbetningsverktygslådan | [#49208](https://github.com/qgis/QGIS/issues/49208) | [PR #53356](https://github.com/qgis/QGIS/pull/53356) | Fel när algoritmdialogrutor stängs: RuntimeError: det omslutna C/C++-objektet av typen QgsMapToolCapture har tagits bort |
| Modellbyggarens export eller körning som Python hanterade inte radbrytningar i algoritmkommentarer | [#50715](https://github.com/qgis/QGIS/issues/50715) | [PR #53358](https://github.com/qgis/QGIS/pull/53358) | [PR #53397](https://github.com/qgis/QGIS/pull/53397) |
| Knappen ”Add” för att lägga till XYZ-lager via datakällhanteraren förblir inaktiverad | [#52622](https://github.com/qgis/QGIS/issues/52622) | [PR #53359](https://github.com/qgis/QGIS/pull/53359) | [PR #53404](https://github.com/qgis/QGIS/pull/53404) |
| Algoritmens utdata hoppar till övre vänstra hörnet när de flyttas | [#51757](https://github.com/qgis/QGIS/issues/51757) | [PR #53363](https://github.com/qgis/QGIS/pull/53363) | [PR #53402](https://github.com/qgis/QGIS/pull/53402) |
| Kolumnen Namn visar alltid alias i stället för fältnamn i algoritmen Omarbeta fält | [#53028](https://github.com/qgis/QGIS/issues/53028) | [PR #53365](https://github.com/qgis/QGIS/pull/53365) | [PR #53407](https://github.com/qgis/QGIS/pull/53407) |
| Sentinel 1-datamängden fungerar inte korrekt | [#52694](https://github.com/qgis/QGIS/issues/52694) | Inget fel, fel dataformat valdes för mycket stora och komplexa geometrier | Generera XYZ-rutor (MBTiles) – fel vid körning |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alex Bruy (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| QgsRasterIterator.readNextRasterPart() har en minnesläcka | [#53412](https://github.com/qgis/QGIS/issues/53412) | [PR #53444](https://github.com/qgis/QGIS/pull/53444) | [PR #53445](https://github.com/qgis/QGIS/pull/53445) |
| Vissa värdeinställningar i Bearbetning sparas inte när fönstret stängs | [#53204](https://github.com/qgis/QGIS/issues/53204) | [PR #53458](https://github.com/qgis/QGIS/pull/53458) | Nej |
| Det går inte att importera lager från en PostGIS-vy eller materialiserad vy om den saknar primärnyckel | [#52943](https://github.com/qgis/QGIS/issues/52943) | Inget fel |  |
| Oönskade hörnpunkter vid spårning | [#52935](https://github.com/qgis/QGIS/issues/52935) |  |  |
| Topologikontrollen markerar inte alla överlappningsfel på kartyta | [#52903](https://github.com/qgis/QGIS/issues/52903) | [PR #53470](https://github.com/qgis/QGIS/pull/53470) |  |
| Det går inte att ange intervallstorlek för fast intervall i den graderade renderaren | [#52356](https://github.com/qgis/QGIS/issues/52356) | [PR #53479](https://github.com/qgis/QGIS/pull/53479) | [PR #53508](https://github.com/qgis/QGIS/pull/53508) |
| Vektorkakellager beskärs inte till layoutens kartram när masken är aktiverad | [#52347](https://github.com/qgis/QGIS/issues/52347) | Problem i Qt:s uppströmsprojekt |  |
| Funktionen Splitfeatures | [#52145](https://github.com/qgis/QGIS/issues/52145) | [PR #53526](https://github.com/qgis/QGIS/pull/53526) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| En raderad profilplott ritas om när ett lager slås på eller av | [#48117](https://github.com/qgis/QGIS/issues/48117) | [PR #53468](https://github.com/qgis/QGIS/pull/53468) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Teckenförklaringen uppdateras inte dynamiskt vid användning av en atlas | [#53442](https://github.com/qgis/QGIS/issues/53442) | Arbete pågår |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till ärende (GitHub, om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Många rättningar av regressioner på skärmar med hög DPI efter förbättringarna i 3.32 | Flera | [PR #53556](https://github.com/qgis/QGIS/pull/53556), [PR #53533](https://github.com/qgis/QGIS/pull/53533), [PR #53531](https://github.com/qgis/QGIS/pull/53531) | [PR #53517](https://github.com/qgis/QGIS/pull/53517) |
| Implementera korrekt stöd för nya VSI-arkivformat som infördes i GDAL 3.7 | [PR #53515](https://github.com/qgis/QGIS/pull/53515) | Ej tillämpligt |  |
| Lagra uppdaterade PostgreSQL-inloggningsuppgifter i lagrets källa | [#37632](https://github.com/qgis/QGIS/issues/37632) | [PR #53465](https://github.com/qgis/QGIS/pull/53465) | Ej tillämpligt |
| Rensa gränssnittets signalanslutningar när bearbetningsinsticksmodulen avlastas | [#53455](https://github.com/qgis/QGIS/issues/53455) | [PR #53461](https://github.com/qgis/QGIS/pull/53461) | För riskabelt / liten nytta |
| Undvik att gränssnittet låser sig när fönstret Kör SQL stängs | Ej rapporterat | [PR #53448](https://github.com/qgis/QGIS/pull/53448) | För riskabelt |
| Rensa tomma Python-faulthandler-loggfiler utan fel | [#50609](https://github.com/qgis/QGIS/issues/50609) | [PR #53417](https://github.com/qgis/QGIS/pull/53417) | För riskabelt |
| Rätta en krasch när QGIS stängs | Ej rapporterat | [PR #53414](https://github.com/qgis/QGIS/pull/53414) | [PR #53418](https://github.com/qgis/QGIS/pull/53418) |
| Rensa projektarkivets filer korrekt innan arkivet töms eller ersätts | [#53034](https://github.com/qgis/QGIS/issues/53034) | [PR #53400](https://github.com/qgis/QGIS/pull/53400) | För riskabelt |
| Öppna inte dataset när katalogerna i QGIS webbläsarpanel fylls för att avgöra om lager kan släppas där | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53398](https://github.com/qgis/QGIS/pull/53398) | Uppskjutet |
| Rätta en krasch när bearbetningshistoriken skrivs | Ej rapporterat | [PR #53394](https://github.com/qgis/QGIS/pull/53394) | Ej tillämpligt |
| Rätta problemet som gör att valt CRS ignoreras | [#53309](https://github.com/qgis/QGIS/issues/53309) | [PR #53393](https://github.com/qgis/QGIS/pull/53393) | Rätta suddiga stilikoner i dialogrutan för projektegenskaper på skärmar med hög DPI |
| Rätta att GRASS-leverantören hänvisar till föråldrad hjälp | [#53105](https://github.com/qgis/QGIS/issues/53105) | [PR #53372](https://github.com/qgis/QGIS/pull/53372) | [PR #53375](https://github.com/qgis/QGIS/pull/53375) |
| Rätta rotation och justering av punkttextanteckningar | Ej rapporterat | [PR #53337](https://github.com/qgis/QGIS/pull/53337) | Ej tillämpligt |
| Utöka intervallet för z-index i snurrutan för anteckningar | Ej rapporterat | [PR #53319](https://github.com/qgis/QGIS/pull/53319) | [PR #53326](https://github.com/qgis/QGIS/pull/53326) |
| Rätta felaktig skalning av textens bakgrundsmarkörer i anteckningar | Ej rapporterat | [PR #53318](https://github.com/qgis/QGIS/pull/53318) | Rätta en krasch vid ogiltiga sökvägar till GRASS-lager |
| Markera fjärrmappar i OneDrive som fjärrmappar för att undvika att det tar lång tid att öppna sökvägar i Windows | [#51710](https://github.com/qgis/QGIS/issues/51710) | [PR #53315](https://github.com/qgis/QGIS/pull/53315) | För riskabelt |
| Rätta krasch när nya GRASS-kartområden skapas genom att trycka på \"Set\" utan att välja en region | Ej rapporterat | [PR #53293](https://github.com/qgis/QGIS/pull/53293) | [PR #53311](https://github.com/qgis/QGIS/pull/53311) |
| Rätta testresultat för anpassad koordinattransformation | [#52184](https://github.com/qgis/QGIS/issues/52184) | [PR #53292](https://github.com/qgis/QGIS/pull/53292) | [PR #53353](https://github.com/qgis/QGIS/pull/53353) |
| Skapa inte alfaband för ovridna raster med söder uppåt | [#50879](https://github.com/qgis/QGIS/issues/50879) | [PR #53290](https://github.com/qgis/QGIS/pull/53290) | [PR #53310](https://github.com/qgis/QGIS/pull/53310) |
| Gör QGIS webbläsarpanel betydligt snabbare när många filer visas | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53268](https://github.com/qgis/QGIS/pull/53268) | [PR #53299](https://github.com/qgis/QGIS/pull/53299) |
| För vidare återgivarens användningsläge från algoritmen för hämtning av vektorrutor | [#53183](https://github.com/qgis/QGIS/issues/53183) | [PR #53258](https://github.com/qgis/QGIS/pull/53258) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
