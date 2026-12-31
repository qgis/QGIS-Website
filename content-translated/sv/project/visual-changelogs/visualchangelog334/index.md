---
HasBanner: false
draft: false
releaseDate: '2023-10-29'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.34
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.34{#changelog334 }
![bild0](images/entries/334splash.webp)

Utgivningsdatum: 2023-10-29

Här är QGIS 3.34, en större utgåva av QGIS-projektet som ger den öppna programvaran för geospatial dataanalys och visualisering betydligt utökade möjligheter.

Utgåvan innehåller förbättringar av befintliga API:er, uttryck och verktyg, ändringar i utskriftslayouter och förbättrade återgivningsalternativ för både 2D och 3D.

För en snabb överblick över alla nya funktioner kan du se videon med höjdpunkterna på YouTube: <https://www.youtube.com/watch?v=LHFVo0edaXE>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/LHFVo0edaXE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell förteckning över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Om du vill bli officiell stödmedlem i projektet finns mer information på vår [sida för stödmedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och finansiera felrättningar. Nedan finns en fullständig lista över våra nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.
## Cesium 3D Tiles
Tack vare ett ekosystembidrag från [Cesium](https://www.cesium.com/) stöder QGIS nu inläsning av 3D-innehåll i formatet Cesium 3D Tiles! Kakel kan läsas in från lokala källor eller fjärrkällor, däribland plattformen Cesium ion och de fotorealistiska kaklen från Google Earth. De visas i både 2D- och 3D-kartvyer. I 2D kan användaren välja originaltexturer eller trådmodell för kaklens geometrier. Det går också att styra önskad detaljnivå i både 3D och 2D.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/lvl8zVZ8glY" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Funktionen utvecklades av [Martin Dobias](https://github.com/wonder-sk) och [Nyall Dawson](https://github.com/nyalldawson)
## Kartverktyg
### Funktion: Valfritt krav på punkt som decimaltecken i mätverktyget
Mätverktyget har fått en ny kryssruta, `Always use decimal point`. Alternativet ser till att mätvärden och koordinater kopieras till urklipp med punkt som decimaltecken även om den aktuella lokala inställningen använder komma.

Det gör det möjligt att kopiera kommaseparerade data (CSV) även när användarens lokal använder komma som decimaltecken.

![bild1](images/entries/ec6084247b2b698045a783e2b007b0e0dde90ddd.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Markera identifierade rasterpixlar med identifieringsverktyget
QGIS visar nu geometrin för det identifierade resultatet på kartytan för rasterpixlar. Det motsvarar identifieringsverktygets befintliga beteende för vektor-, vektorkakel- och punktmolnsobjekt.

Det är användbart vid identifiering i raster med områden av liknande färg där en pixels exakta utbredning är svår att avgöra visuellt.

![bild2](images/entries/dc219caa150c9bbcb15aece90744f63e54ec25a1.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Visa rasterrad och kolumn för den klickade punkten i identifieringsresultaten
När identifieringsverktyget används på rasterlager innehåller de härledda resultaten nu rad- och kolumnnumret för den identifierade pixeln.

![bild3](images/entries/0889d275dfefea4c7c7d13ebc5dc6fd237573076.webp)

Funktionen utvecklades av [Hannes & Nyall Dawson](https://github.com/kannes)
## Symbolik
### Funktion: Inställningar för att åsidosätta markeringsfärg och markeringssymbol för vektorlager
Nya återgivningsinställningar för lager låter användaren styra vilken färg och symbol som används i stället för systemets eller projektets standardvärden när markerade objekt framhävs.

Inställningen anges per lager och kan förbättra synligheten för markerade objekt genom en uttryckligen angiven symbologi.

Det är användbart i flera situationer, till exempel när:
- Lagret använder en symbolfärg eller stil som sammanfaller med markeringssymbologin, så att markeringen inte syns
- Ett linjelager använder en tunn symbol och färgsättning av markerade linjer inte gör dem tillräckligt synliga
- Lager med komplex symbologi, till exempel raster- eller gradientfyllningar, linjer eller formburst med färgramp, får ingen standardfärg för markering. I dessa fall kan användaren nu ange en enklare symbol för markerade objekt i lagret.

![bild4](images/entries/c648e5905c6c69e7a1e7c1dc91e3a15de1c8d523.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Etikettering
### Funktion: Växla etiketter för vektorkakellager
Användaren kan nu växla etiketter för vektorkakellager via panelen för lagerstilar och lagrets snabbmeny i lagerpanelens innehållsförteckning, precis som för vektorlager.

Funktionen möjliggörs av nya metoder i API:et för `QgsVectorTileLayer` som motsvarar befintliga funktioner i `QgsVectorLayer`.

![bild5](images/entries/9e04c9c98886edf1d34eeb9750dc8f5c94946b51.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Rendering
### Funktion: \"Fasta\" kartdekorationer
Dynamiska kartdekorationer återges nu på ett genomskinligt överlägg, vilket förhindrar att dekorationsobjekt som rubriker och skalstockar renderas om under navigering. `QgsMapDecoration` innehåller nu också `hasFixedMapPosition` för att fästa en dekoration vid en geografisk position.

![bild6](images/entries/00e6bc11fa3025317740f955962ef50cc1b95336.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Lägg till profilerare för kartrendering
Verktygen för felsökning och utvecklingsprofilering har utökats med en ny profil för \"map render\" vid sidan av profilerna Startup och Project Load.

Verktyget hjälper användaren att hitta flaskhalsar i kartrenderingen och avgöra exakt vilka lager som gör att kartan ritas om långsamt.

![bild7](images/entries/50fd809522d42944942ca7a059807f59fdcec5d2.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Två lägen för \"Refresh Layer at Interval\"
När \"Refresh Layer at Interval\" användes för vektorlager i tidigare QGIS-versioner ritades lagret bara om, exempelvis för animationer, utan att data hämtades på nytt från datakällan.

En ny widget gör det möjligt att välja uppdateringsalternativ för lagret efter behov:
- ”Reload Data”: Lagret uppdateras helt. Alla cachade data kastas och hämtas på nytt från leverantören. Kartan kan då uppdateras långsammare.
- ”Redraw Layer Only”: Läget är användbart för animationer eller när lagerstilen ska uppdateras regelbundet. Uppdateringen av kartytan skjuts upp för att undvika flera uppdateringar om fler än ett lager har automatisk uppdatering.

![bild8](images/entries/e0b0d4561cf7963d9a16bef9f77ea8214fe15f7b.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## 3D-funktioner
### Funktion: Tillåt konfiguration av GPU-minnesgränsen
Användaren kan nu konfigurera GPU-minnesgränsen för varje lager. Tidigare var den fastställd till 500 MB per objekt eller lager.

En varning visas också när gränsen nås, vilket underlättar felsökning av stora scener.

Funktionen är användbar för den som arbetar med stora 3D-scener som förbrukar allt tillgängligt GPU-minne.

![bild9](images/entries/161c61a6ec3ca078e4483279c54f25319bed2c20.webp)

Funktionen utvecklades av [Martin Dobias](https://github.com/wonder-sk)
### Funktion: Lägg till stöd för boundingbox3d
Relevanta geometriklasser har fått fler API-metoder för `boundingBox3D` och `calculateBoundingBox3D`. Metoderna för `boundingBoxIntersects` har också utökats så att de kan kontrollera skärningar mellan tredimensionella begränsningslådor.

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## Utskriftslayouter
### Funktion: Markera flera layoutobjekt
Nya funktioner gör det möjligt att hantera markeringen av flera objekt samtidigt från objektlistan i utskriftslayouter.

Det förbättrar också den befintliga flermarkeringen via den visuella vyn genom att hålla objektmarkeringen synkroniserad med objektlistan.

![bild10](images/entries/85d915ba102341669b4ccccab308a987b0927d68.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Sidnummer visas i sidans egenskaper
När en layout har flera sidor visas det aktuella sidnumret i rubrikdelen av objektegenskaperna i formatet `page_number`/`pagecount`.

![bild11](images/entries/367986f087f878b47fe1296fcd8143ef677b3430.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Öppna exporterade layouter automatiskt
En ny kryssruta, \"Open file after exporting\", finns bland exportalternativen för PDF, SVG och bildutdata. När den är markerad försöker QGIS öppna utdatafilen automatiskt när exporten är klar.

Filen öppnas med det systemprogram som är standard för filtypen via `QDesktopServices::openUrl`. Funktionen använder API:et för användarinställningar för att komma ihåg valet för den aktiva användarprofilen.

![bild12](images/entries/502d122401e26d6dca10146dbdb9ccd1b01e8bd3.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Uttryck
### Funktion: Lägg till uttrycksfunktionen bearing
En ny funktion, `bearing`, beräknar bäringsvinkeln i radianer mellan två punkter.

Bäringen bestäms i det angivna CRS:et och mäts medurs på den angivna ellipsoiden.

![bild13](images/entries/a1d3176b8434f43bb248926df46c406f4b5f2625.webp)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funktion: Lägg till \"layer_crs_ellipsoid\"
QGIS-uttryck innehåller nu lagervariabeln `layer_crs_ellipsoid` och egenskapen `crs_ellipsoid`, som är tillgänglig via funktionen `layer_property`. Värdet som returneras är ellipsoidens akronym för lagrets KRS.

![bild14](images/entries/25fa0e9a64d6d1ea6b22e0e9b29ced356bbc96c8.webp)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Digitalisering
### Funktion: Förbättra typhanteringen för \"avoid overlap\"
När objekt digitaliseras med alternativet \"avoid overlap\" har QGIS fått bättre automatisk anpassning av objekttypen och tydligare meddelanden om de automatiska åtgärderna.

Ett exempel är digitalisering av en flerdelad polygon i ett mållager för endelade polygoner, där den inte kan sparas. QGIS behåller nu automatiskt bara den största geometridelen och frågar om användaren vill återställa de övriga objekten som endelade polygoner.

Det förhindrar digitalisering av smala restpolygoner och minskar problemen med olämpliga objekttyper.

![bild15](images/entries/e86392da95484a83eb7edbfd554526865d4195ff.gif)

Funktionen utvecklades av [Matthias Kuhn](https://github.com/m-kuhn)
## Datahantering
### Funktion: Förbättrad hantering av befintliga filer när vektorobjekt sparas
När algoritmen för att spara vektorobjekt till fil används informerar QGIS om standardbeteendet för befintliga filer (filen skrivs över) och låter användaren välja andra beteenden, till exempel att skriva över lagret eller lägga till nya objekt i ett befintligt lager.

Det gör det betydligt enklare att hantera data i filbaserade format som GeoPackage och minimerar samtidigt risken för dataförlust eller oönskade bieffekter.

![bild16](images/entries/2eaef470fbd823689e50cfd9fde3a747b888bc83.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Bevara relationer för kopierade objekt
En ny funktion ser till att kopierade objekt inom samma lager fortsätter att följa projektets relationskopplingar.

När objekt kopieras inom samma vektorlager via kartan, attributtabellen eller verktyget för att kopiera eller flytta objekt följer QGIS nu relationerna i det öppna projektet och duplicerar objekten med relationerna bevarade.

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Analysverktyg
### Funktion: Stöd för rasterbandsbeskrivningar
QGIS visar nu bandbeskrivningar utöver bandnummer på fliken Symbologi för rasterlager.

![bild17](images/entries/5a45eb1db489ef62f677a745efcca6c07935c4e8.webp)

Funktionen finansierades av Summer is getting warmer and warmer.

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Bearbetning
### Funktion: Kantutjämning för bearbetningsinsticksmodulen för rasterrutor
En ny parameter, \"Enable antialiasing\", har lagts till i bearbetningsverktyget \"Generate XYZ Tiles\".

Alternativet är aktiverat som standard, precis som tidigare, men gör det möjligt att stänga av kantutjämning för kartinnehållet.

![bild18](images/entries/9c9b07222673e23caf2dcc73ff1db8a8f9257106.webp)

Funktionen utvecklades av [ASAI Hitoshi](https://github.com/hito-asa)
### Funktion: Fält för row_index och col_index i Skapa rutnät
Fälten `row_index` och `col_index` har lagts till i utdata från bearbetningsalgoritmen \"Create Grid\". Fälten läggs till för alla utdata av typerna punkt, rektangel och hexagon.

Fältvärdena är heltal som börjar på 0 och ökar från vänster till höger (kolumnindex) respektive uppifrån och ned (radindex).

![bild19](images/entries/54157595e9bf9c58b4b906ea28b3c335a737696b.webp)

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)
### Funktion: Ny algoritm för att beräkna uttryck i modeller
Den nya algoritmen \"Calculate expression\" beräknar resultatet av ett QGIS-uttryck och gör det tillgängligt i andra delar av modellen.

Det gör att samma uttryck inte behöver beräknas flera gånger i en modell när resultatet ska återanvändas. Det går också att exempelvis skapa en statisk tidsstämpel som används i hela modellen.

![bild20](images/entries/90b9d8da0ec1f13c638525cedd360a5c65d89c1a.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till en algoritm som konverterar innehåll från en GLTF-/GLB-fil till vanliga vektorlagerobjekt
QGIS kan nu konvertera 3D-kakelinnehåll i GLTF- och GLB-format till redigerbara vektorobjektsformat.

![bild21](images/entries/6c95d6382b9e6abe72607df57dfefb8a4d9e8442.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Portera SAGA-verktyget \"DTM Filter (slope-based)\" till en inbyggd QGIS-algoritm
SAGA-verktyget [DTM Filter](https://saga-gis.sourceforge.io/saga_tool_doc/8.1.0/grid_filter_7.html) har porterats till en inbyggd QGIS-algoritm.

![bild22](images/entries/740fdd036b19e5e0d2c13493d66e785fca89b46a.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Program- och projektalternativ
### Funktion: Rensa listan över senast öppnade projekt
Åtgärden \"Clear Recently Opened\" finns nu längst ned i menyn `Project → Open Recent` och tar bort alla projekt som inte är fästa i menyn.

En ny snabbmeny gör det också möjligt att ta bort enskilda projekt från listan över senaste projekt samt att fästa och lossa poster.

Tillståndet synkroniseras mellan menyn för senaste projekt och QGIS välkomstsida.

![bild23](images/entries/4ff4dd8614e4857810fc1b636d8700b143ec98b6.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: OAuth2-auktoriseringskod med PKCE
Stöd för Proof Key for Code Exchange (PKCE, [RFC 7636](http://tools.ietf.org/html/rfc7636)) har lagts till för OAuth2-flöden med [auktoriseringskod](https://oauth.net/2/grant-types/authorization-code/). Det förbättrar motståndskraften mot CSRF och kodinjektionsattacker.

Funktionen finansierades av Comune di Roma

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Ange standardvärden för bearbetning i QGIS konfigurationsfil
QGIS stöder nu konfiguration av standardvärden för grafiska verktyg i QGIS bearbetningsramverk via parametrar i inställningsfilen QGIS.ini.

Det gör det möjligt att ange användarspecifika eller organisationsgemensamma standardvärden för vissa algoritmer. För att exempelvis ange standardvärdet för parametern GRID_SIZE (precision) i skärningsalgoritmen kan följande konfiguration läggas till i `QGIS/QGIS3.ini` i rotkatalogen för den aktiva användarprofilen:

    [Processing]
    DefaultGuiParam\native%3Aintersection\GRID_SIZE=0.01
    
När en användare med denna konfiguration öppnar den aktuella verktygslådan för att köra en algoritm anges standardvärdet automatiskt.

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
## Profilplottar
### Funktion: Lägg till en inställning för bakgrundsfärg i höjdprofildiagram
Med alternativet, som finns på den nya fliken Inställningar → Alternativ → Höjd, kan användaren ange en särskild bakgrundsfärg för höjdprofiler.

Det kan göra diagrammet mer lättläst för vissa datamängder, till exempel punktmoln med RGB-färger där standardbakgrundsfärgen ligger för nära punktfärgerna för att de ska synas tydligt.

Inställningen måste aktiveras av användaren. Som standard visas höjdprofilerna fortfarande med systemets vanliga bakgrundsfärg.

![bild24](images/entries/e3bae5cc601894eca9775d5603cc3af6bd03c747.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Dataleverantörer
### Funktion: Identifiera relationer för Oracle-leverantören
QGIS stöder nu automatisk identifiering av relationer för Oracles dataleverantör.

![bild25](images/entries/951d7ccce5b34532595a21373d721f581938c65b.webp)

Funktionen finansierades av Métropole de Lille

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
## Insticksmoduler
### Funktion: Ta bort det interaktiva skalet från GRASS C++-insticksmodulen
Av underhållsskäl har det interaktiva skalet för GRASS C++-insticksmodulen och den inbäddade QTermWidget tagits bort i kommande utgåvor.

GRASS-insticksmodulen för bearbetning väntas få prioriterat utvecklings- och underhållsstöd framöver. Ett interaktivt GRASS-skal är ingen avgörande funktion i QGIS och kan i stället hanteras externt av användaren.

Mer information om ändringarna finns i motsvarande [pullbegäran](https://github.com/qgis/QGIS/pull/53597).

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Programmerbarhet
### Funktion: Exportera körningsprofilerarens modellinnehåll som text
En ny funktion kan exportera innehållet i den aktuella körningsprofilerarens (`QgsRuntimeProfiler`) modell som en flerradig textsträng.

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Viktiga rättningar
### Funktion: Felrättningar av Alessandro Pasotti (itOpen / qcooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| QGIS kan inte ansluta till MySQL om användarens lösenord innehåller kommatecken. | [#54493](https://github.com/qgis/QGIS/issues/54493) | [PR #54573](https://github.com/qgis/QGIS/pull/54573) | Nej |
| QGIS WFS-server letar efter .qgz-filen på fel plats om \"map\" ingår i sökvägen | [#54533](https://github.com/qgis/QGIS/issues/54533) | [PR #54639](https://github.com/qgis/QGIS/pull/54639) | [PR #54855](https://github.com/qgis/QGIS/pull/54855) |
| Rasterlagrets genomskinlighet/opacitet sparas inte i stilen | [#54496](https://github.com/qgis/QGIS/issues/54496) | [PR #54644](https://github.com/qgis/QGIS/pull/54644) | [PR #54854](https://github.com/qgis/QGIS/pull/54854) |
| WMS GetPrint med ATLAS_PK ger felaktig lagersynlighet i versioner från 3.22 | [#54475](https://github.com/qgis/QGIS/issues/54475) | [PR #54651](https://github.com/qgis/QGIS/pull/54651) | [PR #54663](https://github.com/qgis/QGIS/pull/54663) |
| Fel när redigeringar av PostGIS-geometri sparas om tabellen även innehåller geography | [#54572](https://github.com/qgis/QGIS/issues/54572) | [PR #54664](https://github.com/qgis/QGIS/pull/54664) | [PR #54714](https://github.com/qgis/QGIS/pull/54714) |
| Det går inte att subtrahera eller addera vinklar sedan gradtecknet lades till | [#54501](https://github.com/qgis/QGIS/issues/54501) | [PR #54687](https://github.com/qgis/QGIS/pull/54687) | Ej tillämpligt |
| WCS behåller otillgängliga lager | [#54702](https://github.com/qgis/QGIS/issues/54702) | [PR #54707](https://github.com/qgis/QGIS/pull/54707) | Ej tillämpligt |
| Taxonlegend från karta med atlas | [#54654](https://github.com/qgis/QGIS/issues/54654) | [PR #54692](https://github.com/qgis/QGIS/pull/54692) | Ej tillämpligt |
| Stegrutan för kolumnavstånd i teckenförklaringar tillåter inte värden över 99,99 enheter | [#54682](https://github.com/qgis/QGIS/issues/54682) | [PR #54709](https://github.com/qgis/QGIS/pull/54709) | Ej tillämpligt |
| Geometrifel i SpatiaLite-databas | [#54662](https://github.com/qgis/QGIS/issues/54662) | [PR #54734](https://github.com/qgis/QGIS/pull/54734) | Ej tillämpligt |
| Delning av MultiLineString ger märkliga resultat | [#54155](https://github.com/qgis/QGIS/issues/54155) | [PR #54744](https://github.com/qgis/QGIS/pull/54744) | [PR #54851](https://github.com/qgis/QGIS/pull/54851) |
| Öppna ett projekt, öppna lageregenskaperna, stäng dem och stäng projektet – QGIS tror att något har ändrats | [#54741](https://github.com/qgis/QGIS/issues/54741) | [PR #54757](https://github.com/qgis/QGIS/pull/54757) | Ej tillämpligt |
| Breddfältet för attributtabeller i utskriftslayouter använder bara lokalen vid redigering | [#54204](https://github.com/qgis/QGIS/issues/54204) | [PR #54769](https://github.com/qgis/QGIS/pull/54769) | [PR #54781](https://github.com/qgis/QGIS/pull/54781) |
| Datakällhanteraren – Bläddrare: Knapparna Stäng och Hjälp saknas | [#54171](https://github.com/qgis/QGIS/issues/54171) | [PR #54770](https://github.com/qgis/QGIS/pull/54770) | Ej tillämpligt |
| Port 0 i OAuth2-återanrops-URI | [#54562](https://github.com/qgis/QGIS/issues/54562) | Kan inte återskapa felet | Ej tillämpligt |
| QGIS kraschar när flera objekt med ett värderelationsfält redigeras samtidigt | [#54164](https://github.com/qgis/QGIS/issues/54164) | [PR #54889](https://github.com/qgis/QGIS/pull/54889) | Att göra |
| Krasch vid hantering av duplicerade teckenförklaringar i layouten | [#52268](https://github.com/qgis/QGIS/issues/52268) | [PR #54947](https://github.com/qgis/QGIS/pull/54947) |  |
| QGIS kan inte begära fler än ett WMS-lager | [#55042](https://github.com/qgis/QGIS/issues/55042) | [PR #55064](https://github.com/qgis/QGIS/pull/55064) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgsgeos.cpp: Rätta en -Wunused-variable-varning | inte rapporterat | [PR #54612](https://github.com/qgis/QGIS/pull/54612) | Ej tillämpligt |
| qgsvirtualpointcloudprovider.cpp: Lägg till saknad variabelinitiering | inte rapporterat | [PR #54613](https://github.com/qgis/QGIS/pull/54613) | Ej tillämpligt |
| OAPIF följer inte vyns utbredning | [QGIS e-postlista för användare](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053400.html) | [PR #54617](https://github.com/qgis/QGIS/pull/54617) | [PR #54792](https://github.com/qgis/QGIS/pull/54792) |
| Kräver QGIS enheten \"m\" för projektionskoordinatvariablerna i en netCDF/CF-fil? | [QGIS e-postlista för användare](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053413.html) | [GDAL PR 8407](https://github.com/OSGeo/gdal/pull/8407) | Ej tillämpligt |
| Syntaxfel: == används i stället för = vid jämförelse i WHERE-satsen | [#54608](https://github.com/qgis/QGIS/issues/54608) | Redan rättat | Det går inte att skriva ytterligare lager till en befintlig FGDB |
| Lägg till minimal CRS-information i SQLite-exporter | [#54560](https://github.com/qgis/QGIS/issues/54560) | [PR #54630](https://github.com/qgis/QGIS/pull/54630) | [PR #54715](https://github.com/qgis/QGIS/pull/54715) |
| Komplexa attribut i OGC API Feature-Items har tomt innehåll | [#54275](https://github.com/qgis/QGIS/issues/54275) | [PR #54631](https://github.com/qgis/QGIS/pull/54631) | [PR #54679](https://github.com/qgis/QGIS/pull/54679) |
| GPX-leverantör: Element saknas vid import av GPX-fil | [#54119](https://github.com/qgis/QGIS/issues/54119) | [PR #54632](https://github.com/qgis/QGIS/pull/54632) | Ej tillämpligt |
| Det går långsamt att spara ändringar i större vektorlager | [#53043](https://github.com/qgis/QGIS/issues/53043) | [PR #54633](https://github.com/qgis/QGIS/pull/54633) | Ej tillämpligt |
| QgsVectorLayerSaveAsDialog: Avmarkera \"Add saved filed to map\" när PGDump-drivrutinen väljs (se #54548) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | Inte värt besväret |
| Rumslig filtrering av flerdelade polygoner i en shapefile-datamängd fungerar inte | [GDAL issue 8481](https://github.com/OSGeo/gdal/issues/8481) | Inget fel |  |
| QGIS kan inte hitta eller identifiera ett polygonobjekt genom att klicka på en nyskapad (multi)polygondel | [#54537](https://github.com/qgis/QGIS/issues/54537) | [PR #54761](https://github.com/qgis/QGIS/pull/54761) | [PR #54782](https://github.com/qgis/QGIS/pull/54782) |
| QGIS kan inte hitta eller identifiera ett polygonobjekt genom att klicka på en nyskapad (multi)polygondel | [#54537](https://github.com/qgis/QGIS/issues/54537) | [GDAL PR 8483](https://github.com/OSGeo/gdal/pull/8483) | [GDAL PR 8503](https://github.com/OSGeo/gdal/pull/8503) |
| Export till kalkylblad skapar en XLSX-fil med fel när tomma tabeller eller lager exporteras | [#42945](https://github.com/qgis/QGIS/issues/42945) | [GDAL PR 8484](https://github.com/OSGeo/gdal/pull/8484) | [GDAL PR 8515](https://github.com/OSGeo/gdal/pull/8515) |
| Felaktig begränsningsruta vid export när ett objekt korsar 180-gradersmeridianen | [#42827](https://github.com/qgis/QGIS/issues/42827) | [GDAL PR 8485](https://github.com/OSGeo/gdal/pull/8485) | Inte värt besväret |
| QgsVectorDataProvider.changeAttributeValues() returnerar True även när anropet misslyckas | [#54816](https://github.com/qgis/QGIS/issues/54816) | [PR #54905](https://github.com/qgis/QGIS/pull/54905) | [PR #54909](https://github.com/qgis/QGIS/pull/54909) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Paul Blottiere (Hytech-imaging)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Rätta ett segmenteringsfel vid koordinattransformation | inte rapporterat | [PR #54609](https://github.com/qgis/QGIS/pull/54609) | Ej tillämpligt |
| Felaktig återgivning för HIGHLIGHT_LABEL_ROTATION över 89° | [#54598](https://github.com/qgis/QGIS/issues/54598) | [PR #54667](https://github.com/qgis/QGIS/pull/54667) | Ej tillämpligt |
| Databasanslutningssträngen syns i meddelandefältet och QGIS loggar | [#54437](https://github.com/qgis/QGIS/issues/54437) | [PR #54650](https://github.com/qgis/QGIS/pull/54650) | Ej tillämpligt |
| PostGIS-anslutningens \"Session ROLE\" sparas inte | [#54638](https://github.com/qgis/QGIS/issues/54638) | [PR #54681](https://github.com/qgis/QGIS/pull/54681) | Ej tillämpligt |
| Exempelfiler installeras av serverbygget och hamnar dessutom på fel plats | [#54423](https://github.com/qgis/QGIS/issues/54423) | [PR #54708](https://github.com/qgis/QGIS/pull/54708) | Ej tillämpligt |
| Verktyget Punkt till linje får QGIS att krascha | [#54686](https://github.com/qgis/QGIS/issues/54686) | [PR #54710](https://github.com/qgis/QGIS/pull/54710) | [PR #54784](https://github.com/qgis/QGIS/pull/54784) |
| QGS/QGZ-projekt sparar inte nätlagrets symbolisering korrekt | [#54384](https://github.com/qgis/QGIS/issues/54384) | [PR #54711](https://github.com/qgis/QGIS/pull/54711) | Ej tillämpligt |
| Oändlig loop om profilen ritas utanför lagrets utbredning | [#54349](https://github.com/qgis/QGIS/issues/54349) | [PR #54745](https://github.com/qgis/QGIS/pull/54745) | Ej tillämpligt |
| Server: Det går inte att aktivera WFS3 API:s uppdateringsslutpunkt (PUT/PATCH) för lager utan geometri | [#46119](https://github.com/qgis/QGIS/issues/46119) | [PR #54789](https://github.com/qgis/QGIS/pull/54789) | Ej tillämpligt |
| Lägg till ett skydd kring -of i GDAL-kommandot för batchbearbetning | [#54122](https://github.com/qgis/QGIS/issues/54122) | [PR #54800](https://github.com/qgis/QGIS/pull/54800) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Paul Blottiere (Hytech-imaging)](https://hytech-imaging.fr/)
### Funktion: Felrättningar av Sandro Santilli (strk)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Skriv ut QgsRectangles nollrektangel som EMPTY i WKT | inte rapporterat | [PR #54831](https://github.com/qgis/QGIS/pull/54831) | Ej tillämpligt |
| Rätta beräkningen av bildförhållandet i QgsLayoutItemMap::zoomToExtent | inte rapporterat | [PR #54827](https://github.com/qgis/QGIS/pull/54827) | Ej tillämpligt |
| Ta inte med en BoundingBox-tagg i GetFeatureInfo-svar när den är null | inte rapporterat | [PR #54858](https://github.com/qgis/QGIS/pull/54858) | Ej tillämpligt |
| Kör alltid stavnings- och skalkontroll om möjligt och skriv en varning om det inte går | inte rapporterat | [PR #54847](https://github.com/qgis/QGIS/pull/54847) | Ej tillämpligt |
| Justera hanteringen av nullrektanglar | inte rapporterat | [PR #54872](https://github.com/qgis/QGIS/pull/54872) | Ej tillämpligt |
| Kör stavningskontroll endast på ändrade filer i prepare_commit.sh | inte rapporterat | [PR #54893](https://github.com/qgis/QGIS/pull/54893) | Ej tillämpligt |
| Rätta prepare_commit.sh | inte rapporterat | [PR #54918](https://github.com/qgis/QGIS/pull/54918) | Ej tillämpligt |
| Rätta beräkningen av utbredning i QgsSpatiaLiteProvider | inte rapporterat | [PR #54917](https://github.com/qgis/QGIS/pull/54917) | Ej tillämpligt |
| Tvinga inte fram utförliga byggmeddelanden i MinGW-byggen | [#54932](https://github.com/qgis/QGIS/issues/54932) | [PR #54924](https://github.com/qgis/QGIS/pull/54924) | Ej tillämpligt |
| Gör QgsBookmark strängutdata tydligare när den är EMPTY | inte rapporterat | [PR #54923](https://github.com/qgis/QGIS/pull/54923) | Ej tillämpligt |
| Rätta beräkningen av utbredning i QgsAFSProvider | inte rapporterat | [PR #54944](https://github.com/qgis/QGIS/pull/54944) | Ej tillämpligt |
| Lägg till målet `tags` i make | inte rapporterat | [PR #54948](https://github.com/qgis/QGIS/pull/54948) | Ej tillämpligt |
| Hantera nullrektanglar i QgsExtentWidget::outputExtent | inte rapporterat | [PR #54953](https://github.com/qgis/QGIS/pull/54953) | Ej tillämpligt |
| Hantera null i metoderna grow() och include() i QgsRectangle | inte rapporterat | [PR #54955](https://github.com/qgis/QGIS/pull/54955) | Ej tillämpligt |
| Lägg till QgsRectangle::setNull() och förklara setMinimal() föråldrad | inte rapporterat | [PR #54934](https://github.com/qgis/QGIS/pull/54934) | Ej tillämpligt |
| Hantera nullrektanglar i QgsRectangle::buffered | inte rapporterat | [PR #54967](https://github.com/qgis/QGIS/pull/54967) | Ej tillämpligt |
| Rätta beräkningen av utbredning i QgsVirtualLayerProvider | inte rapporterat | [PR #54976](https://github.com/qgis/QGIS/pull/54976) | Ej tillämpligt |
| Lägg till den tillfälliga statiska metoden QgsRectangle::createNull() | inte rapporterat | [PR #55008](https://github.com/qgis/QGIS/pull/55008) | Ej tillämpligt |
| Rätta testRegisterFeatureUnprojectible – använd en giltig utbredning i testet | inte rapporterat | [PR #55011](https://github.com/qgis/QGIS/pull/55011) | Ej tillämpligt |
| Låt QgsGeometry::boundingBox returnera en nullrektangel för nullgeometri | inte rapporterat | [PR #55012](https://github.com/qgis/QGIS/pull/55012) | Ej tillämpligt |
| Låt QgsGeometry::fromRect(NULL RECT) returnera nullgeometri | inte rapporterat | [PR #54954](https://github.com/qgis/QGIS/pull/54954) | Ej tillämpligt |
| Betrakta inte längre Rectangle(0,0,0,0) som null när Rectangle(1,1,1,1) inte är null | [#45563](https://github.com/qgis/QGIS/issues/45563) | [PR #54646](https://github.com/qgis/QGIS/pull/54646) | Ej tillämpligt |
| Kör Doxygens layoutkontroll i prepare-commit-skriptet när det är möjligt | inte rapporterat | [PR #54936](https://github.com/qgis/QGIS/pull/54936) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Sandro Santilli (strk)](http://strk.kbt.io/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxissettings: Läs in visningsområdets bildförhållande korrekt från ett sparat projekt | inte rapporterat | [PR #54870](https://github.com/qgis/QGIS/pull/54870) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Visa inte hjälp för algoritmer som inte kan köras i qgis_process | [#54914](https://github.com/qgis/QGIS/issues/54914) | [PR #54920](https://github.com/qgis/QGIS/pull/54920) | Väntar |
| Rätta krascher i layoutredigeraren | [#52079](https://github.com/qgis/QGIS/issues/52079) | [PR #54907](https://github.com/qgis/QGIS/pull/54907) | För ingripande |
| Rätta logiken för att anpassa layoutetiketters storlek till texten | inte rapporterat | [PR #54896](https://github.com/qgis/QGIS/pull/54896) | Väntar |
| Rätta att växling av grupplagers synlighet återställer underordnade lagers maskblandningslägen | [#53088](https://github.com/qgis/QGIS/issues/53088) | [PR #54897](https://github.com/qgis/QGIS/pull/54897) | Ej tillämpligt |
| Säkerställ att identifieringsmarkeringen fungerar för mycket genomskinliga symboler | [#54830](https://github.com/qgis/QGIS/issues/54830) | [PR #54864](https://github.com/qgis/QGIS/pull/54864) | [PR #54883](https://github.com/qgis/QGIS/pull/54883) |
| Rätta att kartor i layouten tvingar fram rasterisering av hela layouten när kartobjektet har genomskinlighet | inte rapporterat | [PR #54882](https://github.com/qgis/QGIS/pull/54882) | För ingripande |
| Rätta en krasch i dialogrutan för objektsammanslagning när ett fält har en unikhetsbegränsning | [#54856](https://github.com/qgis/QGIS/issues/54856) | [PR #54862](https://github.com/qgis/QGIS/pull/54862) | [PR #54878](https://github.com/qgis/QGIS/pull/54878) |
| Rätta den första zoomnivån när layoutredigerarens fönster öppnas | [#44421](https://github.com/qgis/QGIS/issues/44421) | [PR #54849](https://github.com/qgis/QGIS/pull/54849) | [PR #54880](https://github.com/qgis/QGIS/pull/54880) |
| Rätta att export av 3D-kartor låser sig | [#50067](https://github.com/qgis/QGIS/issues/50067) | [PR #54845](https://github.com/qgis/QGIS/pull/54845) | För riskabelt |
| Rätta att layoutetiketter inte reagerar genast på ändringar när de är halvgenomskinliga | inte rapporterat | [PR #54839](https://github.com/qgis/QGIS/pull/54839) | [PR #54863](https://github.com/qgis/QGIS/pull/54863) |
| Rätta en krasch när lageregenskaperna för ett rasterlager med bruten datakälla öppnas | [#49176](https://github.com/qgis/QGIS/issues/49176) | [PR #54812](https://github.com/qgis/QGIS/pull/54812) | [PR #54838](https://github.com/qgis/QGIS/pull/54838) |
| Rätta ett undantag vid körning av SQL | [#54833](https://github.com/qgis/QGIS/issues/54833) | [PR #54837](https://github.com/qgis/QGIS/pull/54837) | [PR #54842](https://github.com/qgis/QGIS/pull/54842) |
| Rensa alla dialogrutor för lageregenskaper i QGIS webbläsarpanel före avslut | [#39094](https://github.com/qgis/QGIS/issues/39094) | [PR #54808](https://github.com/qgis/QGIS/pull/54808) | [PR #54822](https://github.com/qgis/QGIS/pull/54822) |
| Undvik att attribut förloras vid fältberäkning | [#47385](https://github.com/qgis/QGIS/issues/47385) | [PR #54815](https://github.com/qgis/QGIS/pull/54815) | [PR #54879](https://github.com/qgis/QGIS/pull/54879) |
| Rätta en krasch när lager växlas mellan redigerbara och icke-redigerbara | [#54802](https://github.com/qgis/QGIS/issues/54802) | [PR #54813](https://github.com/qgis/QGIS/pull/54813) | Ej tillämpligt |
| Rätta att QgsField::ConfigurationFlag::None orsakar syntaxfel när PyQGIS startas | inte rapporterat | [PR #54809](https://github.com/qgis/QGIS/pull/54809) | Ej tillämpligt |
| Hantera sql='' eller sql="" som tomma SQL-strängar i stället för literalerna '' / "" | [#53736](https://github.com/qgis/QGIS/issues/53736) | [PR #54806](https://github.com/qgis/QGIS/pull/54806) | [PR #54826](https://github.com/qgis/QGIS/pull/54826) |
| Rätta en krasch när vissa symbolsidor är öppna i stilpanelen och QGIS stängs eller ett nytt projekt öppnas | inte rapporterat | [PR #54749](https://github.com/qgis/QGIS/pull/54749) | För ingripande |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Maskering med SVG-symbol fungerar inte | [#54926](https://github.com/qgis/QGIS/issues/54926) | [PR #54927](https://github.com/qgis/QGIS/pull/54927) |  |
| Fel i graderad symbologi i franska QGIS 3.28.10 | [#54549](https://github.com/qgis/QGIS/issues/54549) | [PR #54943](https://github.com/qgis/QGIS/pull/54943) | [PR #54963](https://github.com/qgis/QGIS/pull/54963) |
| QGIS kraschar när en förflyttning av element i kartlayouten ångras | [#52740](https://github.com/qgis/QGIS/issues/52740) | [PR #54959](https://github.com/qgis/QGIS/pull/54959) | [PR #54969](https://github.com/qgis/QGIS/pull/54969) |
| QGIS kraschar vid export av layout till PDF med slumpmässig punktfyllningssymbologi | [#54065](https://github.com/qgis/QGIS/issues/54065) | Problem i poly2tri <https://github.com/jhasse/poly2tri/issues/55> |  |
| Etikettuttryck med fler än 32 767 tecken blir ogiltiga när man återgår från uttrycksdialogrutan till lageregenskaperna | [#54141](https://github.com/qgis/QGIS/issues/54141) | [PR #55051](https://github.com/qgis/QGIS/pull/55051) | [PR #55052](https://github.com/qgis/QGIS/pull/55052) |
| QGIS kraschar när funktionen notify/listen aktiveras | [#54260](https://github.com/qgis/QGIS/issues/54260) | [PR #55062](https://github.com/qgis/QGIS/pull/55062) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/)

{{<content-end >}}
