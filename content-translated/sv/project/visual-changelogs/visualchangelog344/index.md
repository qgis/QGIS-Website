---
HasBanner: false
draft: false
releaseDate: '2025-06-20'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.44
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.44{#changelog344 }
<img src="images/projects/3807b5d1851cc87bda040f637e1f4024bc11c58a.png" class="img-responsive img-rounded center-block" />

Releasedatum: 2025-06-20

QGIS-projektet presenterar QGIS 3.44, en milstolpe som avslutar QGIS 3-serien. Versionen ingår i ett växande ekosystem av fria och öppna geodataverktyg, bibliotek och gemenskapsstöd för användare världen över. QGIS 3.44 bygger vidare på tidigare utgåvor och ger alla användare en stabil och välfungerande miljö när projektet övergår till det moderna ramverket Qt6 med den kommande [QGIS 4.0](https://blog.qgis.org/2025/04/17/qgis-is-moving-to-qt6-and-launching-qgis-4-0/) i oktober 2025.

Som den sista funktionsutgåvan i QGIS 3.x-serien ger versionen en tillförlitlig miljö för befintliga arbetsflöden. Utvecklare av insticksmoduler kan vänta sig en smidig övergång, eftersom QGIS 4.0 behåller utfasade API:er för att minimera arbetet med kompatibilitet och låta ekosystemet utvecklas tillsammans med kärnprogrammet.

Även om fokus ligger på stabilitet och förfining innehåller versionen flera förbättringar som förenklar arbetsflöden och ger användarna bättre stöd för geodataarbete. Bland annat förbättras databashantering, anslutningar, flexibiliteten hos dataleverantörer och projektinställningar. Även Processing-verktygslådan och QGIS-uttryck har förbättrats, medan kartografin fått nyheter för etiketter och layouter.

För en snabb överblick över alla nya funktioner kan du se [översiktsvideon på YouTube](https://www.youtube.com/watch?v=5a02yaDKAiE).

[![](https://img.youtube.com/vi/5a02yaDKAiE/0.jpg)](https://www.youtube.com/watch?v=5a02yaDKAiE)

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS stöds av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns på vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell stödmedlem i projektet finns mer information på sidan om [stödmedlemskap](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och åtgärda fel. En fullständig lista över nuvarande sponsorer finns nedan. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.
## Tid
### Funktion: Låt gruppnoder för WMS-T exponera tidsdimensionen
Ett nytt alternativ för WMS-T-lager gör det möjligt att exponera tidsdimensionen för gruppnoden i lagerträdet.

En kryssruta i WMS-gruppens egenskaper styr beräkningen av tidsdimensionen. När alternativet är aktiverat beräknas tidsdimensionen rekursivt utifrån underlagrens tidsdimensioner.

En grupp med avstängd beräkning av tidsdimensionen för inte vidare underlagrens tidsdimension till sin överordnade grupp.

Ett datumintervall för tidsdimensionen har också lagts till i enlighet med standarderna OGC WMS och ISO 8601.

<img src="images/entries/4916ef1bc94c95cbcb5b66d83e4c4093fe411693" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ifremer

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Fast datum och tid i rasterlagrens tidsläge
I ett rasterlagers tidsegenskaper kan användaren välja ett fast datum och klockslag. Då kan tidsintervallets början och slut härledas från ett enda angivet värde.

<img src="images/entries/d61699232fef2797a38e3fcbe18c65d889896308" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ifremer

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Användargränssnitt
### Funktion: Öppna en viss flik i panelen Meddelandelogg
QGIS kan nu öppna meddelanden på en viss flik i panelen Meddelandelogg.

Det går till exempel att öppna en viss flik direkt för en viss dataleverantör eller insticksmodul.

Metoden `openMessageLog` har utökats så att den accepterar fliknamnet som parameter. Om namnet inte hittas visas panelen i sitt befintliga skick.

Även metoden `iface.openMessageLog( tab_name )` har utökats på motsvarande sätt.

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Symbolik
### Funktion: Alternativ för att ta bort oanvända kategorier i komponenten för kategoriserad symbolik
Widgeten för kategoriserade symboler har fått ett alternativ för att ta bort flera oanvända kategorier samtidigt.

Alternativet identifierar och tar automatiskt bort kategorier som inte motsvarar något värde i attributfältet eller uttrycket som används för att kategorisera lagret.

Det är särskilt användbart när man arbetar med ett avgränsat urval av data som ärvt många kategoriserade stilar.

<img src="images/entries/85eb6c595a8e44e2fd6deb1586215bc523861dfd.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Ben Wirf](https://github.com/benwirf)
## Etikettering
### Funktion: Inställningar för marginaler kring etiketter och för att förhindra dubbletter
Två nya inställningar har införts för vektorlagers etiketter:
- Marginal kring etiketter: Ange en marginal kring lagrets etiketter. Andra etiketter får då inte placeras närmare lagrets etiketter än det angivna avståndet.
- Förhindra dubbla etiketter: Tar bort etiketter inom ett minsta avstånd i ALLA lager med skiftlägeskänslig matchning.

Det kan förbättra etikettvisningen i komplexa geografiska situationer, exempelvis vägnät där parallella körbanor, servicevägar och andra objekt kan ge många identiska etiketter nära varandra.

<img src="images/entries/efc5a69fe9fa346ba7b2d6b9c3ec2b6d57b731d0.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## 3D-funktioner
### Funktion: Tvärsnittsverktyg
Ett nytt verktyg skapar tvärsnitt i en 3D-scen. I 2D-kartvyn väljer användaren ett område genom att klicka på tre punkter: startpunkt, slutpunkt och tvärsnittets bredd. Då döljs allt utanför området i 3D-vyn. Kameran flyttas också så att området visas från sidan.

Jämfört med att konfigurera 3D-vyns utbredning går tvärsnittsverktyget snabbare att använda eftersom hela scenen inte behöver läsas om när tvärsnittet aktiveras eller avaktiveras. Det tillåter också roterade rektangulära områden.

<img src="images/entries/8034dbe7d55e297f052ef4d310beab10a56ddbb5.png" class="img-responsive img-rounded" />

Funktionen finansierades av Septima och Klimadatastyrelsen

Funktionen utvecklades av [Matej Bagar](https://github.com/Withalion)
### Funktion: Globvy
Utöver den traditionella 3D-vyn baserad på ett projicerat referenssystem finns nu ett nytt läge för 3D-scener, globvyn.

Alla typer av kartlager kan användas som 2D-textur på globen. Även 3D-återgivare för lager med kaklade scener och punktmoln stöds.

Globvyn använder projektets ellipsoid för att skapa globens nät. Det går även att använda andra himlakroppar, som Mars eller månen, om projektets referenssystem ställs in för det.

Mer information:
- [QEP #301 – Stora scener och glob i QGIS 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301)
- [Blogginlägg från Cesium](https://cesium.com/blog/2025/06/20/3d-globe-view-now-available-in-qgis/)

<img src="images/entries/b0ebe685540c3191ad07235d63e45176e9694551.png" class="img-responsive img-rounded" />

Funktionen finansierades av Cesium Ecosystem Grant

Funktionen utvecklades av Lutra Consulting och North Road
### Funktion: Stöd för stora 3D-scener
I tidigare QGIS-versioner fungerade 3D-kartvyer inte korrekt med scener större än 50–100 kilometer på grund av numeriska precisionsproblem. Kameran rörde sig oregelbundet och kunde bli oanvändbar, eller så skakade objekten vid inzoomning. Detta har nu rättats för både lokala scener och globscener, enligt [QEP 301](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301).

Funktionen finansierades av Cesium Ecosystem Grant

Funktionen utvecklades av Lutra Consulting och North Road
## Punktmoln
### Funktion: Uppdatera pdal_wrench till v1.2
Det ger följande:
- Förbättrat stöd för virtuella punktmoln (VPC) i bearbetningsalgoritmer
- Möjlighet att direkt skapa punktmoln i formatet Cloud Optimized Point Cloud (COPC) från flera format

Mer information om andra förbättringar finns i [ändringsloggen för pdal_wrench](https://github.com/PDAL/wrench/releases/tag/v1.2).

Funktionen finansierades av Landesamt für Vermessung und Geoinformation Vorarlberg

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Tillåt COPC-utdata för PDAL-algoritmer
Med den uppdaterade versionen av pdal_wrench kan PDAL-algoritmer skapa punktmoln i formatet Cloud Optimized Point Cloud.

Funktionen finansierades av Landesamt für Vermessung und Geoinformation Vorarlberg

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Använd automatiskt COPC-indexfiler i bearbetningsverktyg
Om en COPC-fil har ett tillgängligt index använder QGIS det nu som standard vid bearbetning. Det gör vissa operationer snabbare, till exempel beskärning.

Funktionen finansierades av Landesamt für Vermessung und Geoinformation Vorarlberg

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Redigera punktmoln
Det går nu att redigera punktmolnslager i 3D-kartvyerna. Användaren väljer vilket attribut som ska ändras, anger målvärdet och markerar sedan interaktivt de punkter som ska ändras.

Det finns flera kartverktyg för att välja punkter som ska redigeras:
- Välj med polygon
- Välj med pensel
- Välj ovanför eller under en linje

Användaren kan filtrera de redigerade punkterna med QGIS-uttryck så att attributvärdet bara ändras för vissa punkter.

<div class="col-lg-8 col-md-offset-1">

<div class="iframe">

<div id="player">

</div>

<div class="player-unavailable">

# Ett fel har inträffat.{#changelog344 }
<div class="submessage">

<a href="https://www.youtube.com/watch?v=TRxW-g0HYjU" target="_blank">Se videon på www.youtube.com</a> eller aktivera JavaScript om det är inaktiverat i webbläsaren.

</div>

</div>

</div>

</div>

Funktionen finansierades av Septima och Klimadatastyrelsen

Funktionen utvecklades av Lutra Consulting
## Utskriftslayouter
### Funktion: Lägg till inställningen för automatisk radbrytning efter ett visst mått i layoutens teckenförklaringar
Inställningen för automatisk radbrytning bryter teckenförklaringens text efter en fast radlängd som anges i millimeter.

Det kan förhindra att automatiskt skapade teckenförklaringar blir för breda.

<img src="images/entries/ec81517776eea3e38142ca38436789fbdb9e7f9a.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av North Road. Tack till SLYR!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Uttryck
### Funktion: Lägg till funktionen repeat och en variant av reverse för strängar
De nya uttrycken omfattar:
- En ny funktion, `repeat`, som upprepar en sträng ett angivet antal gånger
- En strängvariant av `reverse` som vänder på strängar

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Uttryck för att skapa referenssystem från strängar och hämta authid från referenssystem
Nya uttrycksfunktioner ger stöd för hantering av koordinatreferenssystem:
- **crs_from_text**: Skapar ett koordinatreferenssystem från en strängdefinition. Den kan anges som en referenssystemkod i formatet `auth:id`, en WKT-definition eller en PROJ-sträng för referenssystemet.
- **crs_to_authid**: Returnerar identifierarsträngen för ett koordinatreferenssystem i formatet `authority:id`, till exempel `EPSG:4326`.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
## Digitalisering
### Funktion: Lägg till sammanfogningsregler
Precis som de befintliga reglerna för delning och duplicering stöder QGIS nu regler för sammanfogning. De kan ange startvärdena i dialogrutan Sammanfoga objekt.

Reglerna kan anges per fält under ”Regler” i fältets konfiguration på formuläret Attribut i dialogrutan lageregenskaper.

Följande metoder finns:
- Summa: (Endast numeriska fält) Summerar värdena
- Geometriviktat: (Endast numeriska fält) Använder ett geometriviktat medelvärde
- Standardvärde: Använder standardvärdet som angetts i QGIS
- Töm fält: Tömmer fältet och använder dataleverantörens standardvärde om det finns. Om inget värde anges används värdet från det första objektet, vilket är nuvarande standardbeteende
- Största geometri: Använder värdet från objektet med störst geometri, mätt som längd för linjer, area för polygoner och antal delar för multipunkter
- Minsta värde: (Endast numeriska fält) Det lägsta värdet
- Högsta värde: (Endast numeriska fält) Det högsta värdet
- Sätt till NULL: Sätter objektets fältvärde till NULL

<img src="images/entries/544229ddb1a9eb37b3deacd955241731f8aa4c59.png" class="img-responsive img-rounded" />

Funktionen finansierades av Lantmäteriverket i Finland.

Funktionen utvecklades av [Juho Ervasti](https://github.com/JuhoErvasti)
## Datahantering
### Funktion: Använd HEIGHT_AVERAGE från RPC när det finns
QGIS kan nu positionera satellitbilder mer exakt, särskilt bilder från DIMAP- och Pleiades NEO-produkter.

Det gör att dessa satellitbilder visas på rätt geografisk plats med större precision även utan ytterligare höjddata.

<img src="images/entries/6dac68ebcbe251181b8b878ca25e96bee1bf2b33" class="img-responsive img-rounded" />

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Anpassa fält vid import av databastabeller
Dialogrutan för import av databastabeller har fått ett avsnitt för fältmappning. Där kan användaren styra vilka fält som skapas i tabellen.

Användaren kan byta namn på fälten, ange exakta måltyper och justera källuttrycket för varje utdatafält.

Det går också att utesluta fält från importen eller skapa nya fält som inte finns i källtabellen.

<img src="images/entries/100dca954811ba2396b0fa2fa7edbbaec32dadb0" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Valfritt filter efter utbredning eller uttryck vid import av tabeller till databaser
När en tabell importeras till en databas via webbläsaren kan användaren nu filtrera de kopierade posterna efter utbredning eller uttryck.

<img src="images/entries/ac84f4eff2203d0b08b4577eeafa37cff09a6db1" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för lagrade frågor i fönstret Kör SQL
Dialogrutan ”Kör SQL” stöder nu lagrade frågor. Därmed finns funktionaliteten från databashanteraren även i de nya webbläsarverktygen.

Användaren kan infoga lagrade frågor i den aktuella frågan, spara nya och ta bort frågor via en ny åtgärd i verktygsfältet.

Frågor kan lagras i det aktuella projektet eller i den lokala användarprofilen.

<img src="images/entries/b4d094f69e11aee5f1e2de7ad1ea40d3118b32fb.png" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Spara och läs in SQL-frågor i dialogrutorna Kör SQL och Uppdatera SQL
Dialogrutorna Kör SQL och Uppdatera SQL stöder nu att spara och läsa in SQL-frågor i textfiler med ändelsen .sql. Funktionen från databashanteraren har därmed lagts till i databasverktygen i datapanelen.

Gränssnittet följer andra delar av QGIS, som Processing-skriptredigeraren, med åtgärder för att spara och läsa in i verktygsfältet samt nya åtgärder för att kopiera, klistra in, ångra och göra om.

<img src="images/entries/6f5e0b09c033f427fb7f9162d1b2be5a763d674c" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till extra OAuth2-token i begärandehuvuden
De avancerade OAuth2-inställningarna kan nu lägga till extra token från OAuth2-tokenändpunkten som HTTP(S)-huvuden i begäranden. Det ger flexiblare hantering av OAuth-konfigurationer, exempelvis när vissa leverantörer bifogar OpenID-token i sina tokensvar.

Ändringen ingår i hanteringen av inloggningsuppgifter och är tillgänglig för alla OAuth2-tjänster.

<img src="images/entries/2a9dadb3cfbf35b2efea8c7cd9dd4fe49ffbc292" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Ändra skiftläge i fältnamn vid import av vektorlager
Dialogrutan Importera vektor för migrering av vektorlager till datakällor kan nu automatiskt ändra alla fältnamn till gemener eller versaler.

<img src="images/entries/dc2c1e575d451c7bd98fb6c3b0a7cebe2800fe04" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Importera endast valda objekt till databastabellen
När lagerobjekt importeras till en databastabell kan användaren nu begränsa importen till de valda objekten i dialogrutan. Alternativet är bara tillgängligt om det finns ett aktuellt urval i lagret som importeras.

<img src="images/entries/4a0b7ca2843d5acb9b2c3b3b2a237d6f7e55a308" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Formulär och widgetar
### Funktion: Växla mellan fältnamn och fältalias i formulär
I enlighet med [QEP 401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md) har egenskaperna för vektorlagret övergått till modellbaserade trädvyer.

Detta har möjliggjort nya funktioner, bland annat att växla mellan fältnamn och fältalias i både panelen Tillgängliga widgetar och panelen Formulärlayout.

Ytterligare förbättringar omfattar:
- Fält utan tillhörighet markeras i formulärlayouten, på samma sätt som brutna relationer.
- Förbättringar av brutna relationer: relationsnamnen behålls när relationen fortfarande finns i relationshanteraren,

<img src="images/entries/5501d969ec51c06d6ecf49c691c484bec4d08b33.gif" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://qgis.ch/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Lägg till en sökruta i formulärredigeraren för attribut
I enlighet med [QEP#401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md) har formulärredigeraren för dra och släpp nu en sökruta för att filtrera objekt efter namn eller alias. Det underlättar arbetet med tabeller och datamängder som innehåller många attributfält.

Filtret fungerar i både panelen Tillgängliga widgetar och panelen Formulärlayout.

<img src="images/entries/3fefddf7d32b70bf849e390847eca7904ca85ea0.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://qgis.ch)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Analysverktyg
### Funktion: Lägg till indataparametrar i modellredigerarens verktygslåda
Panelerna Indata och Algoritmer har slagits samman till en enda panel, ”Verktygslåda”, i den grafiska modellredigeraren. Det förenklar användningen eftersom användaren kan använda sökfiltren i stället för att hantera separata flikar för modellverktygen.

<img src="images/entries/2372c98c1724436a5d872bab22bd356ab6bae5d8.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av [Hauts-de-France](https://www.hautsdefrance.fr/)

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)
## Bearbetning
### Funktion: Flytta SAGA ”Fill Sinks Wang & Liu” till ett inbyggt verktyg
Detta mycket efterfrågade verktyg verkade instabilt och felbenäget när det kördes via SAGA-insticksmodulen för Processing.

Ett nytt inbyggt verktyg har tagits fram för att ge en optimerad, stabil och effektiv lösning direkt vid installation.

Observera att eftersom denna implementation är en kopia av SAGA-implementationen kommer fel i källan även att finnas i det nya inbyggda verktyget.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till ett gränssnitt för skapandealternativ i rasterkalkylatorn
Alternativ för att skapa raster visas nu i rasterkalkylatorns gränssnitt både i den inbyggda dialogrutan och i dialogrutan för bearbetningsalgoritmer.

<img src="images/entries/f95b1f5cf9163bbb300ce45564d4e1a7a0877271.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Tillfälliga utdata vid batchbearbetning
Tillfälliga utdatalager stöds nu i verktyget för batchbearbetning, vilket gör det effektivare att skapa mellanliggande datakällor eller utföra experiment.

<img src="images/entries/6c4eab5ac90474f0d924f460586ff36b9c8df288.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Lägg till grundläggande stöd för dra och släpp i modellredigeraren
QGIS grafiska modellredigerare stöder nu fristående anslutningspunkter kopplade till modellnoder som kan anslutas interaktivt med dra och släpp.

Det gör att användaren snabbt och enkelt kan ansluta en utdata från en nod till en angiven indata på en annan utan att konfigurera varje nods indata separat.

<img src="images/entries/00050aa06ae1565769944d24e26b9d938da2df6c.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)
### Funktion: Processing-algoritm för rasterrang
Den nya algoritmen ”Raster rank” tar en samling raster som indata och skapar ett raster vars cellvärden motsvarar den angivna rangordningen bland cellvärdena från indatarastren.

Om listan med indatavärden för en viss cell exempelvis är \[10,20,30,40\] och rangordningen är 2 blir utdatavärdet 20.

Algoritmen tillåter också ett negativt rangindex. Med samma lista över indatavärden, \[10,20,30,40\], och rangvärdet -2 blir utdatavärdet 30.

Slutligen erbjuder algoritmen olika sätt att hantera värden för saknade data (nodata). Som standard utesluts dessa värden från listan, och en utdatacell får bara värdet nodata om rangen är större än listans längd. Användaren kan också välja ett alternativ där ett eller flera nodata-värden för en cell i indatalagren ger värdet nodata för den cellen i utdata.

<img src="images/entries/8fe5df608b4c445246e6e0f4379304e062e20b88" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Program- och projektalternativ
### Funktion: Lägg till en projektinställning för skalberäkning, inklusive den nya metoden ”skala vid ekvatorn”
En ny projektinställning för skalberäkningsmetoden har lagts till med följande alternativ:
- överst på kartan
- nederst på kartan
- i mitten av kartan
- horisontellt medelvärde
- skala vid ekvatorn

Ändringar av skalmetoden påverkar flera delar av systemet, däribland följande:
- Nya skalstockar i layouter använder som standard projektets skalberäkningsmetod
- Skalberäkningarna justeras, vilket påverkar bland annat:
  - kartvisningen i statusfältets komponent
  - `@map_scale` och liknande skalrelaterade API-metoder
  - skalbaserad synlighet för lager och symboler
- Processing-algoritmer som återger kartor följer projektets skalberäkningsmetod
- Skalmetoden påverkar kartrenderingen i QGIS Server

Observera att symbolstorlekar som anges i kartenheter INTE påverkas av inställningen.

Den nya metoden ”skala vid ekvatorn” beräknar alltid skalan vid ekvatorn, oavsett kartans faktiska utbredning. Den kan ge en enhetlig, fast skala för kartor i geografiska referenssystem oavsett vilka latituder som visas. Metoden kan bara användas när skalan beräknas med ett gradbaserat referenssystem.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till filtrering på flera landskoder i Nominatim-sökaren
En ny valfri inställning för Nominatim-sökaren gör det möjligt att begränsa resultaten till ett eller flera länder genom att ange en kommaseparerad lista med [tvåställiga landskoder](https://wiki.openstreetmap.org/wiki/Nominatim/Country_Codes).

<img src="images/entries/ad98e211c26bc952c65e8c84b0323c866cc293f0" class="img-responsive img-rounded" />

Den här funktionen finansierades av [level2](https://level2.si/)

Den här funktionen utvecklades av [Uroš Preložnik](https://github.com/uprel)
## Profilplottar
### Funktion: Lägg till stöd för delavsnittsindikatorer
Profildiagram stöder nu visning av delavsnittsindikatorer som återges som lodräta linjer i profilverktyget. Detta bygger på resultaten från [QEP#260](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/260) och stöder anpassad indikatorsymbolik samt indikatorer i både höjdprofilvyn och utskriftslayoutens element.

<img src="images/entries/4eb01abb7bde11412b39323f0dc89ac13958e050.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av BRGM

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## Bläddrare
### Funktion: Flytta historiken för SQL-frågor till webbläsaren
Panelen med historik för databasfrågor visas nu i dialogrutan Kör SQL i datapanelen, i enlighet med [QEP#332](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-332-sql-query-history.md).

Detta lägger till en ny åtgärd på översta nivån för att öppna fönstret med frågehistorik.

<img src="images/entries/0790aa10b23a8a21663586201234bb438b88bb21.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av QGIS bidragsprogram 2025

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrad hantering av projekt lagrade i PostgreSQL
QGIS har nu alternativ i webbläsaren för att hantera QGIS-projekt som lagras i en PostGIS-databas. De nya funktionerna omfattar möjligheten att:
- Byta namn på projekt
- Ta bort projekt
- Duplicera projekt
- Flytta projekt till schema

<img src="images/entries/2ab1e23aae557053f6271e23db145fc791f425ee" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Visa en dialogruta vid import av tabeller via webbläsaren så att användaren kan styra importen
En ny dialogruta ger användaren fler importinställningar när lager dras till datakällor i QGIS datapanel. Den motsvarar funktionerna för dataimport i insticksmodulen DB Manager.

Observera att detta bara fungerar när ett enda lager är valt. Om flera lager väljs genomförs importen fortfarande direkt.

Ett nytt alternativ i snabbmenyn, ”Importera vektortabell..”, gör det också möjligt att importera direkt från lagren i det aktuella projektet till ett målschema.

Alternativen i dialogrutan omfattar:
- Byt namn på måltabellen
- Ersätt målet
- Ange primärnyckel
- Ange geometrikolumn
- Ange målreferenssystem
- Ange kommentar för utdatatabellen

Arbetet innebar att flera interna arkitekturelement i QGIS datapanel och dess dataleverantörer omstrukturerades. Det bygger delvis på [@JanCaha](https://github.com/JanCaha)s arbete med att överföra importfunktionen för Postgres från DB Manager till QGIS datapanel.

Observera att funktionen för närvarande inte stöder Oracle-databaser på grund av äldre funktionalitet som Oracles dataleverantör använder.

<img src="images/entries/eedf110211aebb2acf61d89108d15ada41b616c8" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Flytta en tabell till ett annat schema för PostgreSQL-leverantören
PostgreSQL-tabeller kan nu flyttas till ett annat schema direkt i QGIS datapanel.

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Gör det möjligt att byta namn på fält för PostgreSQL
QGIS stöder nu namnbyte av fält i PostgreSQL-tabeller direkt i gränssnittet för QGIS webbläsare.

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Dataleverantörer
### Funktion: Lägg till en WFS-parameter för featureMode
URI:n och gränssnittet för WFS-leverantören stöder nu parametern ”featureMode” med följande alternativ:
- default (Använd serverns standardinställning)
- SimpleFeatures (Aktivera förenkling av returnerade objekt)
- ComplexFeatures (Inaktivera förenkling av returnerade objekt)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Lägg till en anslutningsinställning för att begränsa PostgreSQL-schemat
Funktionen gör det möjligt att begränsa en Postgres-anslutning till ett enda schema, ungefär som motsvarande inställning för Oracle-leverantören.

När inställningen används visas endast tabeller från det matchande schemat i datapanelen och i valet av datakälla för anslutningen.

Det kan minska databasarbetet som krävs för att fylla i tabellistan för en anslutning till en stor databas.

<img src="images/entries/14da725b2b420a05075ba1b09c83786bf5c839f3" class="img-responsive img-rounded" />

Den här funktionen finansierades av Regiodata

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till ett alternativ för POST-begäranden vid WFS-anslutningar
Som standard används GET-begäranden vid anslutning till en WFS-server. Nu kan användaren växla enskilda WFS-anslutningar till HTTP-metoden POST, vilket ger större flexibilitet i konfigurationen av webbtjänster.

<img src="images/entries/4a70618846a5eac6a459a0262887e3474bb1c091" class="img-responsive img-rounded" />

Den här funktionen finansierades av Dorset Council

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tillåt SQL-frågor som lagerkällor från SQL Server
QGIS kan nu läsa in SQL Server-frågor som kartlager från datapanelen och uppdatera SQL för befintliga frågelager.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funktion: Gör serverns projektcache konfigurerbar
En ny miljövariabel, `QGIS_SERVER_PROJECT_CACHE_SIZE`, har lagts till. Den gör det möjligt att konfigurera QCache-kostnaden, som tidigare var hårdkodad.

Funktionen utvecklades av [Sandro Mani](https://github.com/manisandro)
### Funktion: Lägg till serveregenskaper för grupper i lagerträdet
Användaren kan nu redigera ytterligare serveregenskaper för en grupp i lagerträdet som returneras i svaret på GetCapabilities. Utöver kortnamn, titel och sammanfattning ingår nu följande egenskaper:
- Nyckelord
- Data-URL (med format)
- Titel och URL för angivelse av källa
- Metadata-URL:er
- Teckenförklaringens URL och format (som standard skapas en automatiskt)

<img src="images/entries/41632eca99d103daf60c2d90b21ce9a543dfc53f.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ifremer

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Programmerbarhet
### Funktion: Lägg till en metod för att konvertera shapely-geometri till QGIS-geometri
I enlighet med [QEP#227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227) har en ny metod, `QgsGeometry.from_shapely()`, lagts till för att skapa ett QgsGeometry-objekt från ett shapely-objekt. Det förbättrar integrationen med geometribiblioteket shapely, som förblir ett valfritt beroende.

Funktionen utvecklades av [Till Frankenbach](https://github.com/merydian)
### Funktion: Gör QGIS GPS-verktyg tillgängliga för Python-API:t och insticksmoduler
GPS-verktygsklassen är nu tillgänglig i PyQGIS-API:t via den nya klassen `QgsAppGpsTools`, som nås via `QgisInterface::gpsTools()`. Därmed får insticksmoduler större kontroll över QGIS GPS-spårning.

Från och med QGIS 3.44 kan insticksmoduler skapa ett objekt i ett vektorlager från det aktuella GPS-spåret med metoden `iface.gpsTools().createFeatureFromGpsTrack()`.

Det ger också tillgång till fler funktioner, till exempel att ange GPS-spårets linjesymbol genom motsvarande inställning i `QgsOptions` och uppdatera eventuell aktuell GPS-spårgeometri därefter, exempelvis `iface.gpsTools().setGpsTrackLineSymbol( line_symbol )`

Den här funktionen finansierades av [the Danish Nature Agency, Naturstyrelsen](https://naturstyrelsen.dk/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Import av CSV till GeoPackage (x/y-data) bortser från fler än 5 miljoner rader | [\#60966](https://github.com/qgis/QGIS/issues/60966) | Kan inte återskapas |  |
| OGC API: Begäran om att skapa ett objekt misslyckas när Location-huvudet är skrivet med små bokstäver | [\#61729](https://github.com/qgis/QGIS/issues/61729) | [PR \#61814](https://github.com/qgis/QGIS/pull/61814) | [PR \#61835](https://github.com/qgis/QGIS/pull/61835) |
| \[Bakåtportering 3.40\] Hämta saknade ändringar | [E-postlista](https://lists.osgeo.org/pipermail/qgis-developer/2025-May/067555.html) |  | [PR \#61843](https://github.com/qgis/QGIS/pull/61843) |
| Processing: Det går inte att importera en tabell utan geometri till PostgreSQL med OGR-kommandot i Processing | [\#61655](https://github.com/qgis/QGIS/issues/61655) | [PR \#61868](https://github.com/qgis/QGIS/pull/61868) | [PR \#62023](https://github.com/qgis/QGIS/pull/62023) |
| Det går inte att spara ett NULL-värde i ett Integer64-fält i GeoPackage-filer | [\#61787](https://github.com/qgis/QGIS/issues/61787) | Kan inte återskapas |  |
| Fel vid hantering av GML i svaret på en GetFeature-begäran i WFS-tjänsten | [\#60879](https://github.com/qgis/QGIS/issues/60879) | [PR \#61872](https://github.com/qgis/QGIS/pull/61872) | [PR \#61895](https://github.com/qgis/QGIS/pull/61895) |
| \[Tester\] Åtgärda och avblockera PyQgsLayerDefinition i Qt 6 |  | [PR \#61874](https://github.com/qgis/QGIS/pull/61874) | Ej tillämpligt |
| \[Tester\] Åtgärda test_core_ogcutils i Qt 6 |  | [PR \#61876](https://github.com/qgis/QGIS/pull/61876) | Ej tillämpligt |
| \[Tester\] Åtgärda PyQgsDelimitedTextProvider i Qt 6 |  | [PR \#61877](https://github.com/qgis/QGIS/pull/61877) | Ej tillämpligt |
| \[Tester\] Åtgärda PyQgsSymbolLayerReadSld i Qt 6 |  | [PR \#61878](https://github.com/qgis/QGIS/pull/61878) | Ej tillämpligt |
| Ovanliga inkluderingssökvägar med CMake-nyckelord | [\#61887](https://github.com/qgis/QGIS/issues/61887) | [PR \#61894](https://github.com/qgis/QGIS/pull/61894) | Ej tillämpligt |
| QGIS Server anger inte längre EX_GeographicBoundingBox i GetProjectSettings för projekt med omvänd axelordning | [\#61999](https://github.com/qgis/QGIS/issues/61999) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Spilhaus visas inte i sin helhet i QGIS 3.42.1 | [\#61318](https://github.com/qgis/QGIS/issues/61318) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Qt 6-tester: åtgärda PyQgsServerAccessControlWFSTransactional |  | [PR \#62034](https://github.com/qgis/QGIS/pull/62034) | Ej tillämpligt |
| OAPIF: CQL-filteruttrycket för lagret används inte i begäran | [\#60092](https://github.com/qgis/QGIS/issues/60092) | [PR \#62156](https://github.com/qgis/QGIS/pull/62156) | [PR \#62186](https://github.com/qgis/QGIS/pull/62186) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Alessandro Pasotti (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server – etikettbakgrunden blir genomskinlig i takt med lagrets genomskinlighet | [\#61801](https://github.com/qgis/QGIS/issues/61801) | Åtgärdas inte (inget fel) |  |
| Inkonsekvent innehåll i OpenAPI-specifikationen för OGC API | [\#61848](https://github.com/qgis/QGIS/issues/61848) | [PR \#61903](https://github.com/qgis/QGIS/pull/61903) | [PR \#61922](https://github.com/qgis/QGIS/pull/61922) |
| QGIS Server listar inte ett lager i WMS GetCapabilities om en datumtransformation används | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Återkoppling |  |
| QGIS Server 3.40.4 – ogiltig cachestrategi | [\#60947](https://github.com/qgis/QGIS/issues/60947) | [PR \#61907](https://github.com/qgis/QGIS/pull/61907) | Ej tillämpligt |
| Server LTR: OAPIF/WFS3 describe collections fungerar inte för ett tomt PostgreSQL-lager med SRID för en UTM-zon | [\#60686](https://github.com/qgis/QGIS/issues/60686) | Kan inte återskapas |  |
| Felaktig återgivning för HIGHLIGHT_LABEL_ROTATION över 89° | [\#54598](https://github.com/qgis/QGIS/issues/54598) | Gammalt ärende: bad den som rapporterat det om återkoppling och satte status till väntar på återkoppling |  |
| Standardvärdet för CGIDIR i Unix är fel (bin bör vara libexec/cgi-bin eller åtminstone inte bin) | [\#54424](https://github.com/qgis/QGIS/issues/54424) | Gammalt ärende: bad om återkoppling |  |
| Prestandaproblem vid redigering av stora PostGIS-lager. | [\#61879](https://github.com/qgis/QGIS/issues/61879) | Otillräcklig information: satte status till väntar på återkoppling och rekommenderade att anlita en konsult |  |
| Den nya dialogrutan för HTTP-anslutningar (WMS med flera) är för hög | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61912](https://github.com/qgis/QGIS/pull/61912) | Inte kritiskt |
| Problem med värdet \<NULL\> i värdekartan | [\#61865](https://github.com/qgis/QGIS/issues/61865) | [PR \#61915](https://github.com/qgis/QGIS/pull/61915) | [PR \#61939](https://github.com/qgis/QGIS/pull/61939) |
| Uttrycksvillkoret kräver skiftlägeskänsliga fältnamn när formuläret är öppet | [\#61740](https://github.com/qgis/QGIS/issues/61740) | [PR \#61928](https://github.com/qgis/QGIS/pull/61928) | [PR \#61949](https://github.com/qgis/QGIS/pull/61949) |
| Attributfält med JSON-arrayer stöds inte | [\#61728](https://github.com/qgis/QGIS/issues/61728) | [PR \#61938](https://github.com/qgis/QGIS/pull/61938) | Riskabelt |
| WMS: Tolken antar felaktigt att PositionType bara innehåller ett blanksteg (det kan finnas flera) | [\#61399](https://github.com/qgis/QGIS/issues/61399) | [PR \#61963](https://github.com/qgis/QGIS/pull/61963) | [PR \#61986](https://github.com/qgis/QGIS/pull/61986) |
| Graderad klassificering erbjuder datum- och datumtidsfält men stöder dem inte | [\#61767](https://github.com/qgis/QGIS/issues/61767) | [PR \#61964](https://github.com/qgis/QGIS/pull/61964) | [PR \#61987](https://github.com/qgis/QGIS/pull/61987) |
| Avancerad digitalisering: Det flytande fönstret fungerar inte korrekt | [\#61587](https://github.com/qgis/QGIS/issues/61587) | [PR \#61979](https://github.com/qgis/QGIS/pull/61979) | [PR \#62114](https://github.com/qgis/QGIS/pull/62114) |
| QGIS Server lägger citattecken runt HTML-karttips | [\#61380](https://github.com/qgis/QGIS/issues/61380) | Åtgärdas inte (inget fel) |  |
| Alternativet för dolt täckningslager förblir aktivt när atlasgenerering inaktiveras i layouten | [\#61946](https://github.com/qgis/QGIS/issues/61946) | [PR \#61993](https://github.com/qgis/QGIS/pull/61993) | [PR \#62066](https://github.com/qgis/QGIS/pull/62066) |
| Den enhet som användaren valt för avstånd eller area återställs oavsiktligt i Processing-verktygen | [\#61470](https://github.com/qgis/QGIS/issues/61470) | [PR \#61997](https://github.com/qgis/QGIS/pull/61997) | [PR \#62021](https://github.com/qgis/QGIS/pull/62021) |
| PG: Det går inte att lägga till eller uppdatera ett objekt när ett numeriskt fält med numeriskt standardvärde sätts till standardvärdet | [\#61529](https://github.com/qgis/QGIS/issues/61529) | [PR \#62010](https://github.com/qgis/QGIS/pull/62010) | Riskabelt |
| I algoritmen Refactor Fields läses fältet för ”Source Expression” in från fel lager när alternativet ”selected features only” är markerat | [\#62019](https://github.com/qgis/QGIS/issues/62019) | [PR \#62124](https://github.com/qgis/QGIS/pull/62124) | [PR \#62235](https://github.com/qgis/QGIS/pull/62235) |
| Fel tidszon från standardvärdet när ett underordnat objekt läggs till | [\#62121](https://github.com/qgis/QGIS/issues/62121) | Åtgärdas inte (inget fel) |  |
| Ellipsoidisk mätning fungerar inte när projektet använder ett anpassat referenssystem | [\#61299](https://github.com/qgis/QGIS/issues/61299) | [PR \#62212](https://github.com/qgis/QGIS/pull/62212) | [PR \#62252](https://github.com/qgis/QGIS/pull/62252) |
| \[Processing\] ”Select by Expression” fungerar inte med vissa uttryck | [\#62231](https://github.com/qgis/QGIS/issues/62231) | [PR \#62233](https://github.com/qgis/QGIS/pull/62233) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: Värdet för språkinställningen sparas bara om det inte är tomt | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Utbredningen uppdateras inte efter digitalisering av objekt i ett minneslager | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problem med geometrifunktionerna combine och mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Krasch vid aktivering av atlas | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: Värdet för språkinställningen sparas bara om det inte är tomt | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Utbredningen uppdateras inte efter digitalisering av objekt i ett minneslager | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problem med geometrifunktionerna combine och mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Krasch vid aktivering av atlas | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Alexander Bruy (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Bättre stöd för SQL-lager och virtuella lager som indata vid bearbetning | [\#39138](https://github.com/qgis/QGIS/issues/39138) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| Ett virtuellt lager ger fel i GDAL:s bearbetningsalgoritmer | [\#59364](https://github.com/qgis/QGIS/issues/59364) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| Aktivera GdalAlgorithmsVectorTest i Qt 6 |  | [PR \#61882](https://github.com/qgis/QGIS/pull/61882) | Ej tillämpligt |
| Åtgärda testet PyQgsFloatingWidget i Qt 6 |  | [PR \#61885](https://github.com/qgis/QGIS/pull/61885) | Ej tillämpligt |
| Åtgärda testet PyQgsNetworkAccessManager i Qt 6 |  | [PR \#61886](https://github.com/qgis/QGIS/pull/61886) | Ej tillämpligt |
| Aktivera QGIS-algoritmtester (del 2) i Qt 6 |  | [PR \#61888](https://github.com/qgis/QGIS/pull/61888) | Ej tillämpligt |
| Samordning av terminologin för GeoPackage | [\#60990](https://github.com/qgis/QGIS/issues/60990) | [PR \#61893](https://github.com/qgis/QGIS/pull/61893) | Ej tillämpligt |
| Obalanserade anrop till QSettings.beginReadArray och endArray | [\#61373](https://github.com/qgis/QGIS/issues/61373) | [PR \#61904](https://github.com/qgis/QGIS/pull/61904) | [PR \#61923](https://github.com/qgis/QGIS/pull/61923) |
| Stil för nätlager, precisionen verkar vara för låg? | [\#50950](https://github.com/qgis/QGIS/issues/50950) | [PR \#61905](https://github.com/qgis/QGIS/pull/61905) | [PR \#61926](https://github.com/qgis/QGIS/pull/61926) |
| Inkonsistenta dialogrutor för PostgreSQL-/PostGIS-anslutningar och lager | [\#59886](https://github.com/qgis/QGIS/issues/59886) | [PR \#61908](https://github.com/qgis/QGIS/pull/61908) | Ej tillämpligt |
| Translate geometry skapar inte en 3D-vektor från 2D om deltaZ är ett uttryck | [\#56495](https://github.com/qgis/QGIS/issues/56495) | [PR \#61906](https://github.com/qgis/QGIS/pull/61906) | [PR \#61933](https://github.com/qgis/QGIS/pull/61933) |
| Efter att det nyligen tillagda XYZ-lagret har tagits bort finns det fortfarande kvar | [\#53933](https://github.com/qgis/QGIS/issues/53933) | Kan inte återskapas |  |
| TypeError: EnumType.**call**()... | [\#58312](https://github.com/qgis/QGIS/issues/58312) | Kan inte återskapas |  |
| projects/anonymize\_\*\_projects påverkar inte projectMetadata.author | [\#42413](https://github.com/qgis/QGIS/issues/42413) | [PR \#61945](https://github.com/qgis/QGIS/pull/61945) | [PR \#61959](https://github.com/qgis/QGIS/pull/61959) |
| Inkonsistenser i leverantörernas anslutningsdialogrutor | [\#43951](https://github.com/qgis/QGIS/issues/43951) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | Ej tillämpligt |
| Källhanteraren och konfigurationsdialogrutan för WMS är för höga | [\#60477](https://github.com/qgis/QGIS/issues/60477) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | Ej tillämpligt |
| Den nya dialogrutan för HTTP-anslutningar (WMS med flera) är för hög | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | Ej tillämpligt |
| Duplicerat objectName i Oracle-dialogrutan | inte rapporterat | [PR \#61944](https://github.com/qgis/QGIS/pull/61944) | Ej tillämpligt |
| ”Spara som” fungerar inte... | [\#30130](https://github.com/qgis/QGIS/issues/30130) | [PR \#61960](https://github.com/qgis/QGIS/pull/61960) | Ej tillämpligt |
| Ändring av projektets referenssystem uppdaterar inte visningen av koordinaternas referenssystem | [\#61684](https://github.com/qgis/QGIS/issues/61684) | [PR \#61995](https://github.com/qgis/QGIS/pull/61995) | Ej tillämpligt |
| Widgeten för val av referenssystem uppdateras inte när projektets referenssystem ändras | [\#56454](https://github.com/qgis/QGIS/issues/56454) | [PR \#61989](https://github.com/qgis/QGIS/pull/61989) | [PR \#62022](https://github.com/qgis/QGIS/pull/62022) |
| Valet av standardstilar/projektstilar saknas... | [\#58653](https://github.com/qgis/QGIS/issues/58653) | [PR \#62012](https://github.com/qgis/QGIS/pull/62012) | Ej tillämpligt |
| Om man ändrar referenssystemet för ett nytt projekt behåller anteckningarna sitt tidigare referenssystem | [\#48046](https://github.com/qgis/QGIS/issues/48046) | Kan inte återskapas, redan åtgärdat |  |
| Egenskapen ”editable” är missvisande i JSON-vyn | [\#47755](https://github.com/qgis/QGIS/issues/47755) | [PR \#62064](https://github.com/qgis/QGIS/pull/62064) | Ej tillämpligt |
| Ikonen ”Aktuellt referenssystem” visar föregående referenssystem | [\#53768](https://github.com/qgis/QGIS/issues/53768) | [PR \#62209](https://github.com/qgis/QGIS/pull/62209) | [PR \#62236](https://github.com/qgis/QGIS/pull/62236) |
| Krasch vid klick på relationstabellens nod | [\#56481](https://github.com/qgis/QGIS/issues/56481) | Kan inte återskapas |  |
| Dokumentationsfilen grass7.txt är inte uppdaterad | [\#29140](https://github.com/qgis/QGIS/issues/29140) | [PR \#62210](https://github.com/qgis/QGIS/pull/62210) | Ej tillämpligt |
| AttributeError: 'NoneType' object has no attribute 'fields' | [\#62224](https://github.com/qgis/QGIS/issues/62224) | [PR \#62253](https://github.com/qgis/QGIS/pull/62253) | [PR \#62291](https://github.com/qgis/QGIS/pull/62291) |
| Det valda fältet rensas inte när lagret ändras i Processing | [\#39351](https://github.com/qgis/QGIS/issues/39351) | [PR \#62241](https://github.com/qgis/QGIS/pull/62241) | [PR \#62305](https://github.com/qgis/QGIS/pull/62305) |
| PyQGIS: QgsGraph | [\#56172](https://github.com/qgis/QGIS/issues/56172) | [PR \#62316](https://github.com/qgis/QGIS/pull/62316) | Ej tillämpligt |
| qgsidentifyresultsdialog.cpp: ”bästa tillvägagångssättet” kontra ”gammalt, bräckligt tillvägagångssätt” | [\#61499](https://github.com/qgis/QGIS/issues/61499) | Kan inte återskapas |  |
| Vid export till .dxf anges enheten till brittiska tum | [\#50579](https://github.com/qgis/QGIS/issues/50579) | Fungerar för mig, åtgärdat uppströms |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Stefanos Natsis (LutraConsulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Anslutningen till STAC-klienten misslyckas | [\#62232](https://github.com/qgis/QGIS/issues/62232) | [PR \#62258](https://github.com/qgis/QGIS/pull/62258) | Ej tillämpligt |
| \[webbläsare\] Olämpliga menyer i snabbmenyn för Postgres-anslutningar | [\#62183](https://github.com/qgis/QGIS/issues/62183) | [PR \#62270](https://github.com/qgis/QGIS/pull/62270#discussion_r2149355232) | Ej tillämpligt |
| QGIS i master-versionen kraschar vid användning av verktyget för omformning av objekt | [\#55859](https://github.com/qgis/QGIS/issues/55859) | [PR \#62295](https://github.com/qgis/QGIS/pull/62295) | [PR \#62326](https://github.com/qgis/QGIS/pull/62326) |
| Omforma objekt kan inte hantera exklaver som uppstår | [\#24884](https://github.com/qgis/QGIS/issues/24884) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Omformningsverktyget följer inte ”Undvik överlappningar” när ett objekt är valt. | [\#61720](https://github.com/qgis/QGIS/issues/61720) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Åtgärda omformning vid fästning mot ett segment | inte rapporterat | [PR \#62315](https://github.com/qgis/QGIS/pull/62315) |  |
| Ohanterat GEOS-undantag vid omformning | inte rapporterat | [PR \#62322](https://github.com/qgis/QGIS/pull/62322) |  |
| Omformning returnerar Success i stället för NothingHappened | inte rapporterat | [PR \#62323](https://github.com/qgis/QGIS/pull/62323) | [PR \#62336](https://github.com/qgis/QGIS/pull/62336) |
| Omformningsverktyget försöker köras med en enda digitaliserad punkt | inte rapporterat | [PR \#62324](https://github.com/qgis/QGIS/pull/62324) |  |
| Åtgärda kraschen när den första digitaliserade punkten ångras i formverktygen | inte rapporterat | [PR \#62335](https://github.com/qgis/QGIS/pull/62335) |  |
| Åtgärda krascher i formverktygen när för få punkter har digitaliserats | inte rapporterat | [PR \#62338](https://github.com/qgis/QGIS/pull/62338) |  |
| Krasch varje gång jag försöker ändra en polygon med ”Aktivera spårning” markerat. | [\#60856](https://github.com/qgis/QGIS/issues/60856) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Spårningsfunktionen i verktygen för fästning får QGIS att stängas när den startas | [\#60978](https://github.com/qgis/QGIS/issues/60978) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Krasch vid digitalisering av vektorer med spårningsverktyget | [\#62163](https://github.com/qgis/QGIS/issues/62163) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| QGIS 3.40.7 Bratislava kraschar varje gång jag försöker skapa polygoner med spårningsverktyget | [\#62342](https://github.com/qgis/QGIS/issues/62342) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Avancerade topologiinställningar fungerar felaktigt på oberoende lager | Inte ett fel |  |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Germán Carrillo (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Gamla relationer i formuläret går inte att ta bort efter att lagret exporterats till en ny fil och den gamla stilen tillämpats | [\#44683](https://github.com/qgis/QGIS/issues/44683) | Kan inte återskapa felet |  |
| \[Processing-verktygslådan\] Sökrutans resultat uppdateras inte när listan över leverantörer ändras | [\#26435](https://github.com/qgis/QGIS/issues/26435) | [PR \#62162](https://github.com/qgis/QGIS/pull/62162) | Nej |
| Tvetydiga JSON-fel | [\#42832](https://github.com/qgis/QGIS/issues/42832) | [PR \#62247](https://github.com/qgis/QGIS/pull/62247) | [PR \#62262](https://github.com/qgis/QGIS/pull/62262) |
| Tillåt inte punktlager som indata till Oriented Minimum Bounding Box | [\#62126](https://github.com/qgis/QGIS/issues/62126) | [PR \#62300](https://github.com/qgis/QGIS/pull/62300) | [PR \#62330](https://github.com/qgis/QGIS/pull/62330) |
| Se till att fel rapporteras till anroparen när SLD sparas i databasen, exempelvis till algoritmen för paketering av lager | inte rapporterat | [PR \#62332](https://github.com/qgis/QGIS/pull/62332) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Funktion: Felrättningar av Mathieu Pellerin (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS kan inte importera sprites från OpenStreetMaps vektorplattstilar | inte rapporterat | [PR \#62175](https://github.com/qgis/QGIS/pull/62175) |  |
| Menyraden följer inte den angivna teckenstorleken i Qt 6-bygget | [\#62007](https://github.com/qgis/QGIS/issues/62007) | [PR \#62086](https://github.com/qgis/QGIS/pull/62086) |  |
| I QGIS med Qt 6 är gränssnittet för profilval svårläst | [\#61557](https://github.com/qgis/QGIS/issues/61557) | [PR \#62083](https://github.com/qgis/QGIS/pull/62083) |  |
| Klipp ut efter utbredning skriver ut ett fel i konsolen | [\#61365](https://github.com/qgis/QGIS/issues/61365) | [PR \#62075](https://github.com/qgis/QGIS/pull/62075) | [PR \#62094](https://github.com/qgis/QGIS/pull/62094) |
| QGIS låser sig och använder mycket CPU när enheterna för vågrätt och lodrätt avstånd i ”Fyllning med punktmönster” sätts till ”meter vid skala” | [\#53550](https://github.com/qgis/QGIS/issues/53550) | [PR \#62074](https://github.com/qgis/QGIS/pull/62074) | [PR \#62106](https://github.com/qgis/QGIS/pull/62106) |
| Projektöversättning sker bara för .qgs, inte för .qgz | [\#61485](https://github.com/qgis/QGIS/issues/61485) | [PR \#62070](https://github.com/qgis/QGIS/pull/62070) | [PR \#62101](https://github.com/qgis/QGIS/pull/62101) |
| Fastnar i panoreringsläget när både mittenknappen och blanksteg används för panorering i modellen eller layouten | [\#61528](https://github.com/qgis/QGIS/issues/61528) | [PR \#62069](https://github.com/qgis/QGIS/pull/62069) | [PR \#62093](https://github.com/qgis/QGIS/pull/62093) |
| När ”Inkludera Z-dimension” avmarkeras inkluderas ändå Z om geometritypen är automatisk | [\#61554](https://github.com/qgis/QGIS/issues/61554) | [PR \#62068](https://github.com/qgis/QGIS/pull/62068) | [PR \#62092](https://github.com/qgis/QGIS/pull/62092) |
| Etiketternas teckenstil återgår till Normal i gränssnitt som inte är på engelska (vänster till höger, Qt 5) | [\#61660](https://github.com/qgis/QGIS/issues/61660) | [PR \#62067](https://github.com/qgis/QGIS/pull/62067) | [PR \#62080](https://github.com/qgis/QGIS/pull/62080) |
| Anpassade kortkommandon ersätter inte standardkommandona vid import från XML | [\#61717](https://github.com/qgis/QGIS/issues/61717) | [PR \#62063](https://github.com/qgis/QGIS/pull/62063) |  |
| QGIS kan inte hantera en källa som innehåller en relativ sökväg till roten på servern som tillhandahåller stilens JSON-fil | inte rapporterat | [PR \#62062](https://github.com/qgis/QGIS/pull/62062) | [PR \#62084](https://github.com/qgis/QGIS/pull/62084) |
| Det går inte att spara lager som gpkg.zip | [\#61773](https://github.com/qgis/QGIS/issues/61773) | [PR \#62049](https://github.com/qgis/QGIS/pull/62049) | [PR \#62185](https://github.com/qgis/QGIS/pull/62185) |
| Rutorna för indataattribut under Utseende visas inte som markerade | [\#61994](https://github.com/qgis/QGIS/issues/61994) | [PR \#62047](https://github.com/qgis/QGIS/pull/62047) | [PR \#62056](https://github.com/qgis/QGIS/pull/62056) |
| QGIS-sökaren: Beteendet har ändrats mellan 3.22 och 3.4x | [\#62013](https://github.com/qgis/QGIS/issues/62013) | [PR \#62043](https://github.com/qgis/QGIS/pull/62043) | [PR \#62058](https://github.com/qgis/QGIS/pull/62058) |
| Olika problem med avstånd och storlek i den nya anslutningsdialogrutan | inte rapporterat | [PR \#62041](https://github.com/qgis/QGIS/pull/62041) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Färgerna i PDF-utdata ser urblekta ut och återges inte korrekt | [\#61674](https://github.com/qgis/QGIS/issues/61674) | [PR \#62091](https://github.com/qgis/QGIS/pull/62091) | [PR \#62107](https://github.com/qgis/QGIS/pull/62107) |
| \[Oracle\] Åtgärda testet PyQgsProviderRegistry | Test i Qt 6 misslyckas | [PR \#62109](https://github.com/qgis/QGIS/pull/62109) | Nej |
| Modellredigeraren – Python-konverteraren skapar inte unika nycklar | [\#54150](https://github.com/qgis/QGIS/issues/54150) | [PR \#62261](https://github.com/qgis/QGIS/pull/62261) | [PR \#62329](https://github.com/qgis/QGIS/pull/62329) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Åtgärda hanteringen av tangenten för gångläge | Ej rapporterat | [PR \#62331](https://github.com/qgis/QGIS/pull/62331) | Ej tillämpligt |
| Höj QImageReaders allokeringsgräns för byggen med Qt 6 | Ej rapporterat | [PR \#62320](https://github.com/qgis/QGIS/pull/62320) | Ej tillämpligt |
| Försök inte skicka attribut utan värde till ArcGIS REST-bakändar | [\#61673](https://github.com/qgis/QGIS/issues/61673) | [PR \#62061](https://github.com/qgis/QGIS/pull/62061) | [PR \#62249](https://github.com/qgis/QGIS/pull/62249) |
| Åtgärda en allvarlig regression i hanteringen av booleska värden i uttryck | [\#61072](https://github.com/qgis/QGIS/issues/61072) | [PR \#62217](https://github.com/qgis/QGIS/pull/62217) | [PR \#62248](https://github.com/qgis/QGIS/pull/62248) |
| Återge inte effekter som kräver rasterisering när vektoråtergivning tvingas fram | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#62218](https://github.com/qgis/QGIS/pull/62218) | Ej tillämpligt |
| Åtgärda objekträkningen i den kategoriserade symbolåtergivaren för NULL-värden | [\#52690](https://github.com/qgis/QGIS/issues/52690) | [PR \#62174](https://github.com/qgis/QGIS/pull/62174) | [PR \#62203](https://github.com/qgis/QGIS/pull/62203) |
| Försök att extrahera endast polygoner från Voronoi-resultaten | [\#62158](https://github.com/qgis/QGIS/issues/62158) | [PR \#62173](https://github.com/qgis/QGIS/pull/62173) | [PR \#62194](https://github.com/qgis/QGIS/pull/62194) |
| \[Processing\] Åtgärda alternativet Visa antal objekt och utdatalagrens ordning | [\#61146](https://github.com/qgis/QGIS/issues/61146) | [PR \#62143](https://github.com/qgis/QGIS/pull/62143) | [PR \#62172](https://github.com/qgis/QGIS/pull/62172) |
| Slutför inte strängstatistiken efter varje tillagt värde | [\#62122](https://github.com/qgis/QGIS/issues/62122) | [PR \#62170](https://github.com/qgis/QGIS/pull/62170) | [PR \#62192](https://github.com/qgis/QGIS/pull/62192) |
| Åtgärda bygget med SIP \>= 6.11 | [\#61951](https://github.com/qgis/QGIS/issues/61951) | [PR \#62113](https://github.com/qgis/QGIS/pull/62113) | [PR \#62142](https://github.com/qgis/QGIS/pull/62142) |
| Använd skyddade virtuella metoder i stället för privata i kartverktygsklasser | Ej rapporterat | [PR \#62097](https://github.com/qgis/QGIS/pull/62097) | [PR \#62112](https://github.com/qgis/QGIS/pull/62112) |
| Undvik förvanskade, överlappande dockningspaneler när en dialogruta först växlas till en dockningspanel | Ej rapporterat | [PR \#62102](https://github.com/qgis/QGIS/pull/62102) | Ej tillämpligt |
| Åtgärda ryckig rullning med mushjulet i byggen med Qt 6 | Ej rapporterat | [PR \#62099](https://github.com/qgis/QGIS/pull/62099) | Ej tillämpligt |
| Åtgärda jämförelsefunktionerna | [\#62045](https://github.com/qgis/QGIS/issues/62045) | [PR \#62081](https://github.com/qgis/QGIS/pull/62081) | [PR \#62118](https://github.com/qgis/QGIS/pull/62118) |
| \[Processing\] Åtgärda körningen av nästlade modeller | [\#60883](https://github.com/qgis/QGIS/issues/60883) | [PR \#62079](https://github.com/qgis/QGIS/pull/62079) | [PR \#62100](https://github.com/qgis/QGIS/pull/62100) |
| Åtgärda kostnadsberäkningen för hastighetsstrategin vid NULL eller negativa värden | [\#61667](https://github.com/qgis/QGIS/issues/61667) | [PR \#62044](https://github.com/qgis/QGIS/pull/62044) | [PR \#62059](https://github.com/qgis/QGIS/pull/62059) |
| Åtgärda saknade variabler för rutnätsannoteringar i rutnätssymbolen | Ej rapporterat | [PR \#61943](https://github.com/qgis/QGIS/pull/61943) | [PR \#61957](https://github.com/qgis/QGIS/pull/61957) |
| Lägg till en ny uppräkningstyp för principen för rasteråtergivning | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#61942](https://github.com/qgis/QGIS/pull/61942) | Ej tillämpligt |
| Åtgärda att blandningslägen ignoreras när etikettmaskering är aktiverad | [\#43141](https://github.com/qgis/QGIS/issues/43141) | [PR \#61901](https://github.com/qgis/QGIS/pull/61901) | Ej tillämpligt |
| Testet för avgränsad text kan nu köras i Qt 6 | Ej rapporterat | [PR \#61900](https://github.com/qgis/QGIS/pull/61900) | Ej tillämpligt |
| Åtgärda att testerna för nätlagrets etikettering inte faktiskt körs | Ej rapporterat | [PR \#61899](https://github.com/qgis/QGIS/pull/61899) | [PR \#61909](https://github.com/qgis/QGIS/pull/61909) |
| \[ogr\] Hantera automatisk infogning av vsizip-prefix för vsicurl-arkiv | [\#61561](https://github.com/qgis/QGIS/issues/61561) | [PR \#61854](https://github.com/qgis/QGIS/pull/61854) | [PR \#61896](https://github.com/qgis/QGIS/pull/61896) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
