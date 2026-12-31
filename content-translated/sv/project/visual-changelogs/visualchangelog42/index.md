---
HasBanner: false
draft: false
releaseDate: '2026-07-03'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 4.2
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 4.2{#changelog42 }
<img src="images/projects/b7fa0af07e61fe7036f463d15cbba685c11baae2.png" class="img-responsive img-rounded center-block" />

Utgivningsdatum: 2026-07-03

[QGIS](https://qgis.org) (<https://qgis.org>) är världens mest populära geografiska informationssystem (GIS) med öppen källkod för skrivbordet. Det används världen över för att visa, redigera, analysera och dela rumsliga data. Det kan skapa kartografiska produkter av professionell kvalitet och stöder hundratals format för rumsliga data. QGIS ingår i OSGeo, Open Source Geospatial Foundation, som gör geospatiala plattformar mer tillgängliga (<https://osgeo.org>).

Vi är glada att kunna presentera QGIS 4.2, som bygger vidare på den stabila grund som huvudversionen 4.0 lade genom att flytta QGIS kärna till det moderna Qt 6-ramverket. Utgåvan innehåller också många prestandaförbättringar och nya funktioner, bland annat flera förbättringar av 3D-funktionerna och Processing-verktygen.

För en snabb rundtur bland de nya funktionerna i utgåvan kan du se [videon med höjdpunkter på YouTube](https://www.youtube.com/watch?v=5X1JKx7CXZY).

[![](https://img.youtube.com/vi/5X1JKx7CXZY/0.jpg)](https://www.youtube.com/watch?v=5X1JKx7CXZY)

QGIS är ett gemensamt arbete. Ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete, eller finansierar andras arbete, för att göra dessa utgåvor möjliga. Vi i QGIS-gemenskapen hoppas att du får glädje av den här utgåvan!

Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre är du välkommen att besöka [QGIS.ORG](https://qgis.org/) och hjälpa till!

QGIS får stöd av givare och sponsormedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell sponsormedlem kan du läsa mer på [sidan för sponsormedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsringen hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle där människor har verktyg för att fatta rumsliga beslut blir bättre för alla.
## Bakåtinkompatibla ändringar
### Funktion: Flytta QGIS 4:s inställningslagring med automatisk migrering från QGIS 3
För att förhindra att konfigurationsfiler skadas när användarinställningar ändras i både QGIS 3 och QGIS 4 på samma system lagras QGIS 4:s inställningar nu helt separat i en egen katalog.<br />**Observera att detta påverkar automatiserade installationsskript, profilhantering och företagsinstallationer.**<br />Vid första starten kopierar QGIS 4 användarprofildata från den befintliga sökvägen för QGIS 3 till en ny sökväg för QGIS 4. Automatiserade distributioner och skript för profilhantering måste uppdateras till den nya platsen. Det löser de rapporterade problemen [\#61636](https://github.com/qgis/QGIS/issues/61636) och [\#60088](https://github.com/qgis/QGIS/issues/60088).<br />Observera:
- Migreringen sker ENDAST EN GÅNG
- Migreringen bevarar alla befintliga inställningar i den INLÄSTA ANVÄNDARPROFILEN utan förluster
- Senare profiländringar synkroniseras inte mellan QGIS 3 och QGIS 4

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Användargränssnitt
### Funktion: Lägg till alternativ för att läsa in och spara stilar på lagermenyn
Alternativen **Läs in stil...** och **Spara stil...** läggs till direkt på lagermenyn under **Stilar**. Användaren kan snabbt läsa in eller spara en lagerstil utan att öppna ett annat gränssnitt eller en annan meny.

<img src="images/entries/3649f31a4a1358779fd933bddce5e20161257fd9.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Redigera etiketter i teckenförklaringen direkt från lagerpanelen
Etiketterna för element i teckenförklaringen, exempelvis för kategoriserade, graderade och regelbaserade återgivare, kan nu få nya namn direkt i panelen **Lager**. Tryck på **F2** på ett element för att redigera dess etikett.

<img src="images/entries/35e66a67e68cb36039b4407ed01f1efe75c5445d.gif" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Symbolik
### Funktion: Lägg till kategoriserad återgivare för 3D-symboler
Kategoriserad och regelbaserad återgivning är nu tillgänglig för QGIS 3D-symbolik.<br />Båda fungerar på liknande sätt som de befintliga vektoråtergivarna för 2D-stilar, så att användaren får välbekanta kontroller för 3D-scener. Flera API-förbättringar stöder också dessa funktioner.

<img src="images/entries/c5fb95c208d6bc03a05ac923f019475a50310cb6.png" class="img-responsive img-rounded" />

Funktionen finansierades av Stadt Frankfurt am Main

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Lägg till fysikbaserat material med stöd för texturer
En ny 3D-materialtyp gör fysikbaserat material med fullt stöd för texturkartor tillgängligt.<br />Texturer kan anges för:
- basfärg
- metalliskhet
- grovhet
- omgivningsocklusion

<img src="images/entries/ee3d3005794174302de3f65232c8cace82357987.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till start- och slutavstånd för trimning i symbollager för streck och markörlinjer
Detta utökar funktioner som redan finns för enkla linjer till symbollager för tvärstreck och markörlinjer.

<img src="images/entries/bb0088d635bc91e52e14fec777c191861410d687" class="img-responsive img-rounded" />

Funktionen finansierades av Stadt Frankfurt am Main och Oslandia

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Lägg till datadefinierad styrning av metalliskhet, grovhet, basfärg och emissionsfärg
Datadefinierad styrning av metalliskhet, grovhet, basfärg och emissionsfärg har lagts till. Det minskar en av de få återstående funktionsskillnaderna mellan äldre Phong-material och fysikbaserat material.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Datadefinierad styrning av texturskala, rotation och förskjutning för Phong och metalliskhet/grovhet
Datadefinierad styrning av texturskala, rotation och förskjutning har lagts till för 3D-polygoner som använder texturerade material av typen metalliskhet/grovhet eller Phong.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till valfri enfärgad emission i materialet metalliskhet/grovhet
Materialet metalliskhet/grovhet har fått en ny inställning för enfärgad emission och en stegruta för emissionsstyrkan. Inställningen är avstängd som standard och gör det möjligt att skapa material som inte påverkas av scenbelysningen.<br />Bilden jämför mörk scenbelysning utan emission med gul emission vid 100 % respektive 1 000 % för att visa effekten.

<img src="images/entries/260c863c37dddb6f738615df50851b8eb06185bf.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till stöd för opacitet i materialet metalliskhet/grovhet
Fysikbaserade material för återgivning stöder nu opacitet, vilket gör att de närmar sig funktionerna i de äldre Phong-materialen.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till 3D-materialinställningar i stilbiblioteket
QGIS stöder nu hantering av 3D-materialinställningar i stilbiblioteket och stilhanteraren.<br />Användaren kan skapa förinställningar för 3D-material och hantera dem tillsammans med andra stilobjekt, exempelvis med taggar och favoriter.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Välj uppåt- och framåtaxel för 3D-punktmodellsymboler
I stället för att alltid anta att modellfilen använder Z som uppåtaxel och Y som framåtaxel går det nu att ange axlarna manuellt.<br />Det förenklar användningen av olika OBJ-filer från webben som 3D-punktsymboler i QGIS. Tidigare behövde symbolen roteras manuellt, vilket hindrade återanvändning av rotations- och skalvärden och datadefinierade uttryck från andra 3D-punktsymboler.

<img src="images/entries/70b6d2509f1fb98c8a582a95c7abe3d58c22066a.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till extra element i mallbaserade symbollager för linjer
Det finns nu verktyg för att skapa, flytta, rotera och ta bort markörer och streck i symbollager för markör- och strecklinjer.<br />De nya markörerna använder samma stil och markerings- eller synlighetstillstånd som originalen.<br />Detta genomför [QEP \#406](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/356).

<img src="images/entries/ab98e9fb9b4fd3111e4329ec44cf60c777761fd6" class="img-responsive img-rounded" />

Funktionen finansierades av Stadt Frankfurt am Main och Oslandia

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## 3D-funktioner
### Funktion: Generera omgivningsbelysning från en skybox
Nya effekter för omgivningsbelysning har lagts till för fysikbaserade material när en kubbaserad skybox används. Belysningen beräknas dynamiskt från skyboxens texturer.<br />Effekterna använder en sfärisk harmonisk approximation av irradiansen för att slippa förberäknade irradianstexturer och förenkla användningen.<br />Detta aktiveras bara när en skybox används, inte för den fasta gradienten, och kan stängas av.

<img src="images/entries/80ed241c2adbea51749cc1d0d5d892ef17f7f6d6.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för instanser av 3D-modeller
Stöd för instanser har lagts till för 3D-symboler.<br />Detta inför biblioteket tinyobjloader: https://github.com/tinyobjloader/tinyobjloader<br />qgsobj3dutils, som liknar qgsgltf3dutils, har skapats för att läsa OBJ-data till geometri och läsa in och skapa texturerade material när sådana finns.<br />Andra ändringar:
- PhongTexturedMaterial stöder nu instanser genom setInstancingEnabled(), liksom Phong och Gooch.
- HighlightMaterial har omstrukturerats så att tekniken inte längre anges i konstruktoranropet. Klassen implementerar också setInstacingEnabled() med flaggor. Det åtgärdar även ett fel där 3D-modeller inte markerades i 3D-vyn när de valdes i 2D.

”Och om du länge blickar ner i en avgrund blickar avgrunden också in i dig”.

<img src="images/entries/71e571c0902c1d2a576fe09198e69dc0cb7d479f.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
### Funktion: Styr färggraderingen i 3D-kartan
Nya inställningar finns för tonmappning, exponeringsjustering och gamma i 3D-scener.<br />Avsnittet ”Färggradering” på fliken ”Effekter” för 3D-kartan ger kontroll över alternativen. Användaren kan ge scenen mer dramatiska färger och högre kontrast eller använda ljusspridningseffekter som får mycket starkt utstrålat ljus att se överexponerat ut i en nattscen.

<img src="images/entries/460ceb890c6261ddc51ce3659dde777121d649e5.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Valfria effekter för ljusspridning
En ny fysikbaserad ljusspridningseffekt ger ljusa delar av 3D-kartan ett realistiskt sken. Det får dem att se ut som om de avger ljus, i stället för att bara ha ljusa färger, och kan ge 3D-scener ett mer dramatiskt uttryck.

<img src="images/entries/0c981146a38a83d08ffff1f8c49193662e5cf725.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till flersamplad kantutjämning (MSAA)
En ny global 3D-inställning styr om flersamplad kantutjämning används i 3D-kartor.

<img src="images/entries/ca69a2e049f207e2a0a57f5c5d57b3420207605c.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
### Funktion: Lägg till gradientbakgrund i 3D-scener
QGIS stöder nu konfigurerbara gradienter som bakgrundseffekt i 3D-kartvyer. Det ger en egen skyboxeffekt utan texturer.

<img src="images/entries/139a726cacbde4fdffaee78e66c974efbef509c3.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
### Funktion: Stöd för instanser i 3D Tiles
Stöd för instansierade nät har lagts till i 3D Tiles. Det gör att upprepade 3D-objekt som träd och gatlyktor kan visas effektivt på olika positioner och med olika rotation och skala. Implementationen hanterar de strukturella skillnaderna mellan 3D Tiles 1.0 och 1.1 för en enhetlig återgivning.
- Stöds i både 2D- och 3D-kartvyer.
- 3D-vyer använder effektiv instansåtergivning på grafikprocessorn.
- Stöder 3D Tiles 1.0 med formatet i3dm.
- Stöder 3D Tiles 1.1 via GPU-instansiering i glTF.
- Korrigerar automatiskt plattornas rotation för projicerade koordinatsystem.
- Kvantiserade positioner och oktaedriskt kodade rotationer stöds ännu inte.
- Objekt-ID:n läses inte in i denna implementation.

<img src="images/entries/adb08002b421eee278c571fd52325e7e93251b69.png" class="img-responsive img-rounded" />

Funktionen finansierades av Natural Resources Canada

Funktionen utvecklades av [Martin Dobias](https://github.com/wonder-sk)
### Funktion: Stöd för implicit plattindelning i 3D Tiles
Stöd har lagts till för implicita plattor enligt standarden 3D Tiles 1.1. Funktionen effektiviserar inläsning och tolkning av stora 3D-datamängder genom strukturerad uppdelning.<br />Logiken körs via den nya kärnklassen `QgsCesiumImplicitTiling`. För närvarande stöds kvartsträd. Stöd för oktträd kan tillkomma i en framtida uppdatering.

<img src="images/entries/3031b5c8facbd4e11ddd450b7314d92f9684c083.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Martin Dobias](https://github.com/wonder-sk)
### Funktion: Lägg till en dialogruta för att styra 3D-kameran i kartkoordinater
En ny dialogruta låter användaren styra kamerans blickpunkt i XYZ-koordinater i 3D-kartans koordinatreferenssystem samt ange lutning, riktning och avstånd från mittpunkten.<br />Knappen `Live update` fungerar som i lagerstilspanelen. När den är aktiverad visas användarens ändringar automatiskt i 3D-kartan.<br />Det påverkar inte uppdateringen av värden från 3D-kartan. När kameran flyttas uppdateras värdena i realtid oavsett om kryssrutan `Live update` är markerad.

<img src="images/entries/1f896ef8c6f67e8a925e31712a4c543525d8987c.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
### Funktion: Stöd för sammansatta 3D-plattor (”cmpt”)
QGIS stöder nu [Composite Tiles](https://github.com/CesiumGS/3d-tiles/blob/main/specification/TileFormats/Composite/README.adoc#tileformats-composite-composite) enligt 3D Tiles 1.0. De kombinerar flera plattor, exempelvis b3dm eller i3dm, i en enda fil. Stödet finns för både 2D- och 3D-återgivning.

<img src="images/entries/7196a54d0d5835b1cefa9efd8b4143c67130d5ab.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Martin Dobias](https://github.com/wonder-sk)
### Funktion: Förbättra inställningen ”Invertera vertikal axel” i 3D-kartvyn
Inställningen för invertering av Y-axeln i 3D-vyer har byggts om till en QFlag-baserad konfiguration med en separat bit för varje navigeringsscenario: dragning i gångläge, låst muspekare i gångläge och terrängläge.
- Inställningarna kan ändras globalt i en kombinationsruta med kryssrutor.
- C++-gränssnittet för inställningar av inverterad Y-axel har uppdaterats.
- Python-gränssnittet förblir kompatibelt genom strukturell typning (duck typing).

<img src="images/entries/9ae04d9318d5c9662a84821de7c113ed1f48eb66.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [David Koňařík](https://github.com/dvdkon)
### Funktion: Exportera 3D till STL
QGIS stöder nu export av en 3D-scen i formatet [STL](https://en.wikipedia.org/wiki/STL_(file_format)) utöver den befintliga OBJ-exporten. STL-formatet är mycket enklare än OBJ och hanterar inte texturer.

<img src="images/entries/e0e80d41fe495959ba786ad4261a947b766ac321.png" class="img-responsive img-rounded" />

Funktionen finansierades av Stadt Frankfurt am Main

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## Punktmoln
### Funktion: Lägg till en valfri parameter för översiktslängd i algoritmen Skapa VPC
En ny valfri parameter, `--overview-length`, har lagts till i algoritmen Skapa VPC

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Lässtöd för VPC-filer med flera översikter
Översiktsresurser tolkas nu utifrån sin roll ”overview” i stället för sitt ID.<br />VPC-filer kan innehålla flera översikter per resurs med godtyckliga ID:n. Alla resurser med rollen ”overview” betraktas nu som översikter och läses in och återges vid utzoomning.<br />`QgsPointCloudLayer` och `QgsVirtualPointCloudProvider` har nu metoden `overviews()`, som returnerar en lista över alla översikter i stället för en enda.

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Stöd för virtuella punktmoln i ZIP-formatet .vpz
Filer för virtuella punktmoln (VPC) kan bli mycket stora, och det ASCII-baserade JSON-formatet håller inte nere storleken.<br />Med det nya stödet för att läsa fjärrlagrade `.vpc`-filer i QGIS blir mindre filer särskilt viktiga. Nu stöds formatet `.vpz`, som skapas genom att zippa en `.vpc`-fil, på samma sätt som QGIS-projektfilerna `.qgz` innehåller en zippad `.qgs`-fil.

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Höjdskuggning per lager
QGIS stöder nu höjdskuggning per punktmolnslager. Det ger mer detaljerad visuell kontroll och undviker blandnings- och återgivningsfel som kan uppstå när global höjdskuggning tillämpas på hela kartscenen.
- Styrs via det utökade gränssnittet för 2D-symbolik.
- Undviker helt de återgivningsfel som global höjdskuggning kan orsaka.
- Förhindrar oönskad sammanblandning av skilda kartelement.

<img src="images/entries/41a69a819d5d1446c2bcf2ddfcc4319bdb3b9f39.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
### Funktion: Stöd för aritmetiska operatorer på färgobjekt i uttryck
QGIS stöder nu ändring av färgobjekt i punktmolnsdata direkt i uttryck med grundläggande aritmetiska operationer. Dynamisk färghantering förenklas genom att färgen automatiskt delas upp i sina grundkomponenter och operationen tillämpas på varje kanal. Därmed behövs inga komplicerade formler för att extrahera komponenterna.
- Aritmetiska operationer tillämpas direkt på de underliggande RGBA-kanalerna.
- Multiplikation fungerar med färgen på valfri sida.
- Övriga operationer kräver att färgen står till vänster.
- Funktionen gör komplicerade formler för extrahering av färgkomponenter överflödiga.
- Dynamisk skuggning utifrån attribut blir mycket enklare.

Till exempel:

`@point_color * scale_linear( @NumberOfReturns, 0, 8, 0.5, 1 )`

<img src="images/entries/d215e96ce1bf086ec558dbf3587894a22cc75af1.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
### Funktion: Ändra återgivarens färg med uttryck
Punktmolnsåtergivaren har fått ett nytt modifieringsalternativ för att justera färger med uttryck.<br />Alla punktmolnsattribut och återgivarens basfärg kan användas i uttrycket. Användaren kan kombinera basfärgen med ett annat attribut för punkten, exempelvis intensitet, för att förbättra klassificering och stil.<br />Till exempel:<br />`@point_color * (@intensity / 65535)`

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
## Utskriftslayouter
### Funktion: Låt layoutdiagram hämta data och stil från källagrets vektoråtergivare
Layoutens diagramelement har fått nya inställningar:
- Ett alternativ för att ”generera kategorier från lagrets symbolik” gör att diagramseriens X-axel följer kategorierna i källagrets återgivare
- Ett alternativ för att ”tillämpa lagrets symbolfärger” ger diagrammen färgerna från symbolerna i vektorlagrets återgivare

Användaren kan låta en tom serie *räkna* antalet matchande objekt eller ange ett eget Y-uttryck, från ett enkelt fält till ett fullständigt uttryck, för att beräkna en anpassad summa, exempelvis linjernas längd eller ett summerbart attributvärde

<img src="images/entries/ba82a958973bddc5c128c2b24c7cd249a81d737c.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Nytt alternativ för att klippa ett bildelement efter ett formelement
QGIS kan nu klippa ett bildelement i en layout efter ett element av typen form.<br />Det gör det möjligt att rama in former och maskera element med bilder, antingen dynamiskt styrda av ett atlasobjekts attribut eller från en statisk bildkälla.<br />Klippningen aktiveras och konfigureras i ett nytt avsnitt i bildelementets egenskapspanel.

<img src="images/entries/08cbd88117433df3beb02050b1e690886b7ee27b.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Förbättrad lagerhantering för geospatial PDF
Nya alternativ låter export till geospatial PDF följa QGIS lagerträd med grupper, ordning, namn, synlighet och gruppering av lager. Därmed kan lagerstrukturen med nästlade grupper bevaras vid exporten. Funktionen stöds i utskriftslayouter men inte vid vanlig kartrendering.
- Funktionen kräver en karta utan låsta lager.
- Både synliga och osynliga projektlager exporteras.
- PDF-filer återger den anpassade ordningen och behåller den vanliga trädstrukturen.
- Objektattribut exporteras antingen för alla lager eller för inget.
- Grupplager stöds som enskilda kartlager.
- Matchande PDF-grupper hanterar synligheten för layoutelement direkt.
- PDF-grupper utan motsvarighet visas längst ned i trädet.
- Ömsesidigt uteslutande grupper stöds för närvarande inte.

<img src="images/entries/c4c92f09dc1381fac13768b1b52a192c9ed64eb8.png" class="img-responsive img-rounded" />

Funktionen finansierades av staden Bern

Funktionen utvecklades av [Germap](https://github.com/gacarrillor)
### Funktion: Ändra hur stödlinjernas positioner redigeras i layouten
Tidigare sorterades stödlinjerna i layoutens panel **Stödlinjer** om varje gång ett positionsvärde ändrades, vilket försvårade redigeringen. Nu sorteras listan först när redigeringen är klar. Stödlinjerna på layoutduken flyttas fortfarande direkt när värdet ändras.

<img src="images/entries/094356e9888560e7c8219f78961d49b95c317543.gif" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Uttryck
### Funktion: Lägg till uttrycksfunktionen scale_cubic_bezier för Bézierinterpolering vid konvertering av Mapbox-stilar
Den nya metoden för interpolering med kubiska Bézierkurvor kompletterar scale_linear och scale_exponential. Den används vid konvertering av Mapbox-stilar som använder interpoleringstypen ”cubic-bezier”.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till uttrycksfunktionen concat_ws
Sammanfogar alla argument utom det första med en avgränsare. Den första parametern används som avgränsare.<br />NULL-argument ignoreras.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Datahantering
### Funktion: Lägg till ”Fältkalkylator” på menyn i attributtabellens kolumnrubriker
Snabbmenyn för kolumnrubriker i ett vektorlagers attributtabell har fått alternativet ”Fältkalkylator”.<br />Fönstret öppnas med ”Uppdatera befintligt fält” automatiskt markerat och motsvarande fält valt i kombinationsrutan.<br />Åtgärden är bara aktiverad för redigerbara fält.

<img src="images/entries/8ade61ae18cd9ec8014958f35d175ed4e5d0ed4f.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Patrice Pineault](https://github.com/TurboGraphxBeige)
### Funktion: Lägg till kolumnen Domän på fliken Fält i vektorlagrets egenskaper
Kolumnen **Domän** har lagts till på fliken **Fält** i vektorlagrets **Lageregenskaper**. Den visar namnet på fältdomänen som hör till varje fält. Kolumnen döljs om dataleverantören inte stöder fältdomäner.

<img src="images/entries/1c3f00498dcdc50cfe69639e956828fbc74f0195.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Bearbetning
### Funktion: Visa antalet objekt i underordnade steg dynamiskt när modellen körs
När modellen körs i modellredigerarens dialogruta visar QGIS nu ett uppdaterat antal objekt som passerar genom modellens länkar. För detta har ett nytt flexibelt märke som fästs vid pilarna införts.<br />Observera:
- Märkena vid pilarna visar nu också andra utdata än objektantal, exempelvis värdet av numeriska utdata som är kopplade till en annan algoritm. (Strängar kortas av för att undvika ett överlastat gränssnitt.)
- Märkena ärver nu färgen från mittpunkten på sina respektive pillinjer.
- Av prestandaskäl uppdateras objektantalet bara för varje hundratal objekt.
- Eftersom inte alla algoritmer rapporterar objektantalet löpande, exempelvis algoritmer i tredjepartsinsticksmoduler innan utvecklarna använder det uppgraderade API:t, uppdaterar QGIS alltid antalen med de exakta slutvärdena när hela modellen har körts klart. För dessa modeller uppdateras antalet på pilen på en gång i slutet, inte medan det underordnade steget körs.

<img src="images/entries/e78e514a83f210185705a81bc6e1a8311bc025c0.png" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till en parameter för areatröskel
Processing-verktyget för kontroll av hål har nu en storlekströskel för att filtrera resultaten. Om hålets area överstiger tröskelvärdet räknas hålet inte som ett fel.

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
### Funktion: Stöd för SFCGAL-parametern extendToEdges i mittaxelalgoritmen
Med SFCGAL 2.3 har algoritmen Approximate Medial Axis fått en ny parameter, `extendToEdges`. När den är aktiverad förlängs mittaxelns ändpunkter till indatapolygonens gräns. Bilden visar skillnaden när alternativet är false (rött) respektive true (grönt).

<img src="images/entries/d1cf8c4c5dd1ef1d172745817db02a6e2628191e.png" class="img-responsive img-rounded" />

Funktionen finansierades av Stadt Frankfurt am Main

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Lägg till bearbetningsalgoritmer på egna menyer eller i verktygsfält
Användaren kan nu lägga till en Processing-algoritm som åtgärd på en egen meny eller i ett verktygsfält. När åtgärden aktiveras öppnas en dialogruta för att ange parametrar och köra algoritmen.

<img src="images/entries/5ae9ce29dd7d2e8a7b094e3f7c129171af8a6d8f" class="img-responsive img-rounded" />

Funktionen finansierades av Stadt Frankfurt am Main och Oslandia

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Algoritmer för slumpmässiga delmängder porterade till C++
Processing-algoritmerna Random extract within subsets och Random selection within subsets har porterats från Python till C++, vilket förbättrar prestandan.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
## Program- och projektalternativ
### Funktion: Topocentrisk projektion
QGIS stöder nu topocentriska CRS. En ny komponent låter användaren ange projektionens origo och aktiveras när ett topocentriskt CRS uttryckligen väljs på CRS-menyn.

<img src="images/entries/405bc086bd84189e5113544155ac4ef7d85ed836.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
## Sensorer
### Funktion: Stöd för SensorThings 2.0 med tilläggen Sensing, Sampling och Relations
QGIS stöder nu lager som använder specifikationerna för SensorThings 2.0, inklusive de nya tilläggen Sensing, Sampling och Relations.<br />Alternativen visas för tjänster med stöd för SensorThings 2.0. Tjänstens version och tillägg identifieras dynamiskt när en anslutning görs via webbläsaren eller datakällhanteraren.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Profilplottar
### Funktion: Visa höjdprofilkurvan i 3D
På menyn för profildiagrammets inställningar finns nu alternativet ”Visa profil i 3D-vyer” som visar höjdprofilkurvan i 3D.<br />Kurvan hämtas från höjdprofilen och Z-värdena sätts utifrån beräknade minimi- och maximivärden för data inom kurvan.<br />Polygon- och linjegummiband följer pekaren och visar vilken position i höjdprofilen användaren befinner sig över.

<img src="images/entries/51b9332232c56ecf122b5d6205744c01a2371e42.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Dominik Cindric](https://github.com/ViperMiniQ)
## Bläddrare
### Funktion: Omarbeta visningen av Esri REST-tjänster i webbläsaren
Visningen av ESRI REST-tjänsternas innehåll i webbläsaren har förenklats på följande sätt:
- Dubbletter för samma tjänst som visas både som MapServer (raster) och FeatureServer (vektor) döljs nu. Bara FeatureServer-posten visas, och möjligheten att läsa in den som raster finns i snabbmenyn vid högerklick. Det liknar hur ArcGIS Pro visar tjänsterna, men där kan de ENDAST läsas in som vektorer. Det går inte att läsa in som raster när tjänsten erbjuder frågefunktionen.
- Det virtuella lagret ”Alla lager” visas inte längre för MapServer-poster. Funktionen finns nu i snabbmenyn för karttjänstposten. Därmed slipper webbläsaren visa sällan använda poster som inte motsvarar tjänstens faktiska innehåll.

Funktionen finansierades av République et canton de Genève

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till Uppdatera för molnposten i webbläsaren
Snabbmenyn för posten **Moln** i webbläsaren har fått alternativet **Uppdatera** för att uppdatera posten och alla dess underposter.

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Dataleverantörer
### Funktion: Snabbare FeatureServer-leverantör vid kartvisning
QGIS hämtar nu data betydligt effektivare via FeatureServer-leverantören och behöver färre begäranden för att hämta ett urval objekt inom en viss kartutbredning.<br />Det totala antalet begäranden för att hämta ALLA objekt från tjänsten ändras dock inte. Att öppna attributtabellen ger exempelvis samma totala antal begäranden.

<img src="images/entries/e3ea1f5568a403cb6c293d963c0b04351df8ea21.png" class="img-responsive img-rounded" />

Funktionen finansierades av République et canton de Genève

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Aktivera parallell inläsning för AFS- och AMS-leverantörer samt andra rättningar
QGIS läser nu in leverantörerna för ArcGIS FeatureServer och MapServer parallellt. Projekt med flera sådana lager läses därför in betydligt snabbare.

Funktionen finansierades av République et canton de Genève

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för STAC-resurser från andra molnoptimerade datatyper och objektlager
QGIS stöder nu STAC-resurser från fler molnbaserade objektlagringstjänster, däribland Azure och Google.<br />Stödet omfattar också andra molnoptimerade datatyper än GeoTIFF, exempelvis JPEG2000, TileDB och punktmoln, förutsatt att de publiceras med en lämplig MIME-typ märkt `cloud-optimized` eller en kompatibel deklaration av resurstyp.

Funktionen utvecklades av [Norman Barker](https://github.com/normanb)
## QGIS Server
### Funktion: Stöd för WMS-parametrar för HIGHLIGHT_LABELFRAME
Nya parametrar för WMS-tjänster gör det möjligt att konfigurera ramens stilegenskaper för etiketter, bland annat:
- `HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINECOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINEWIDTH`
- `HIGHLIGHT_LABELFRAMESIZE`

Till exempel:

`&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF`<br />`&MAP0:HIGHLIGHT_LABELFRAMESIZE=5`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2`

<img src="images/entries/e2ce00c7b18b3fbb012ee8e08e0def43db4959c5.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Sandro Mani](https://github.com/manisandro)
### Funktion: Exportera FlatGeobuf via OAPIF samt övriga rättningar
Exportformatet FlatGeobuf har lagts till i QGIS Servers OAPIF-tjänst enligt [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md)

Funktionen finansierades av [QGIS användargrupp i Tyskland (QGIS Anwendergruppe Deutschland e.V.)](https://www.qgis.de/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Programmerbarhet
### Funktion: Stöd för konkavt hölje av polygoner
QGIS stöder nu GEOS-algoritmen Concave Hull of Polygons, som är tillgänglig i PyQGIS.
1. Tillåter polygon- och linjeobjekt som indata till algoritmen Concave Hull by Feature. Tidigare behövde användaren först extrahera polygonens hörn för att beräkna det konkava höljet från punkterna, men då beaktas inte polygonens inre.
2. Lägger till en särskild algoritm för att fylla luckor mellan polygoner:

Till skillnad från standardalgoritmen Concave Hull är ett konkavt hölje av polygoner en polygon som innehåller alla indatapolygoner och som kan vara icke-konvex. Det beräknade höljet fyller luckorna mellan polygonerna utan att skära genom deras inre. Det följer indatapolygonernas yttergränser exakt, så att du kan fylla luckorna utan att förvränga deras ursprungliga former. Det är särskilt användbart för att generalisera grupper av byggnadskonturer, skapa "kvarterspolygoner" runt kvarter eller ta bort luckor och sammanfoga åtskilda polygonuppsättningar.<br />Se https://lin-ear-th-inking.blogspot.com/2022/05/concave-hulls-of-polygons.html?m=1 för mer information

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| .ASC saknas i rasterextraheringen | [\#66319](https://github.com/qgis/QGIS/issues/66319) | [PR \#66368](https://github.com/qgis/QGIS/pull/66368) | Ej tillämpligt |
| \[OAPIF\] Zoomning utlöser nedladdning av redan inlästa data | [\#66358](https://github.com/qgis/QGIS/issues/66358) | Inget fel |  |
| I QGIS visas GDB-formatet även som .gdbtable och .gdbtablex, utöver .gdb | [\#66279](https://github.com/qgis/QGIS/issues/66279) | Inget fel / inte önskvärt |  |
| Gör konfigurationsalternativet AZURE_STORAGE_SAS_TOKEN tillgängligt i webbläsarens anslutning för molnlagring | [\#66274](https://github.com/qgis/QGIS/issues/66274) | [PR \#14731](https://github.com/OSGeo/gdal/pull/14731) | Ej tillämpligt |
| Filtrering av WFS gör att lagret inte visas alls | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) |
| \[OAPIF\]\[server\] Sidindelning fungerar inte med FlatGeobuf-formatet från QGIS Server | [\#66365](https://github.com/qgis/QGIS/issues/66365) | [PR \#66399](https://github.com/qgis/QGIS/pull/66399) | Ej tillämpligt |
| GML till GML – konverteringen lyckades, men indata och utdata är olika i QGIS | [\#66413](https://github.com/qgis/QGIS/issues/66413) | Inget fel |  |
| Ingen tidsgräns för vsicurl-lager när ett projekt läses in | [\#66496](https://github.com/qgis/QGIS/issues/66496) | [PR \#66510](https://github.com/qgis/QGIS/pull/66510) | [PR \#66539](https://github.com/qgis/QGIS/pull/66539) |
| Rasterattributtabell: konvertera tomma DateTime-strängar från GDAL till NULL | [\#66544](https://github.com/qgis/QGIS/issues/66544) | [PR \#66547](https://github.com/qgis/QGIS/pull/66547) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/en/home/)
### Funktion: Felrättningar av Denis Rouzaud (OPENGIS.ch)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| QgsSettings + QGIS4.ini + XYZ Tile-leverantören = krasch | [\#66424](https://github.com/qgis/QGIS/issues/66424) | [PR \#66450](https://github.com/qgis/QGIS/pull/66450) | Ej tillämpligt |
| Kan inte läsa in ett VT-lager enbart från stilen i dialogrutan (fungerar i webbläsaren) | Inte rapporterat | [PR \#66500](https://github.com/qgis/QGIS/pull/66500) | Att göra |
| ”fix” Varje post i widgeten för relationsreferenser visas med kursiv stil | Inte rapporterat | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Denis Rouzaud (OPENGIS.ch)](http://opengis.ch/)
### Funktion: Felrättningar av Alessandro Pasotti (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| \[OAPIF\] QGIS Servers OGC API identifieras som WFS 1.1 | [\#66362](https://github.com/qgis/QGIS/issues/66362) | [PR \#66369](https://github.com/qgis/QGIS/pull/66369) | Ej tillämpligt |
| \[OAPIF\] Ändring av objektsformatet har ingen effekt | [\#66359](https://github.com/qgis/QGIS/issues/66359) | [PR \#66386](https://github.com/qgis/QGIS/pull/66386) | Ej tillämpligt |
| represent_value fungerar inte | [\#66339](https://github.com/qgis/QGIS/issues/66339) | [PR \#66392](https://github.com/qgis/QGIS/pull/66392) | [PR \#66436](https://github.com/qgis/QGIS/pull/66436) |
| Ta bort &key=pk från testerna för minneslager | [\#66350](https://github.com/qgis/QGIS/issues/66350) | [PR \#66397](https://github.com/qgis/QGIS/pull/66397) | Ej tillämpligt |
| \[server\] Rätta inläsningen av nätverkscacheinställningar från miljön | [\#59613](https://github.com/qgis/QGIS/issues/59613) | [PR \#66425](https://github.com/qgis/QGIS/pull/66425) | Ej tillämpligt |
| \[postgres\] Rätta tillägg av objekt med json/b och bytea i transaktionsgruppen | [\#65323](https://github.com/qgis/QGIS/issues/65323) | [PR \#66478](https://github.com/qgis/QGIS/pull/66478) | Ej tillämpligt |
| Det går inte att läsa in stilen från datakälledatabasen för lager utan geometri. | [\#66341](https://github.com/qgis/QGIS/issues/66341) | [PR \#66486](https://github.com/qgis/QGIS/pull/66486) | Ej tillämpligt |
| \[expressions\] Rätta noderna för IN-operatorn() | [\#66313](https://github.com/qgis/QGIS/issues/66313) | [PR \#66485](https://github.com/qgis/QGIS/pull/66485) | [PR \#66499](https://github.com/qgis/QGIS/pull/66499) |
| Ingen tidsgräns för vsicurl-lager när ett projekt läses in | [\#66496](https://github.com/qgis/QGIS/issues/66496) | Kan inte återskapa felet |  |
| Fältkalkylatorn tillät multiplikation av en sträng med ett flyttal och programmet kraschade | [\#66507](https://github.com/qgis/QGIS/issues/66507) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | Ej tillämpligt |
| Beräkning av heltalsfältet "id"=@row_number fick QGIS att krascha vid sparande | [\#66268](https://github.com/qgis/QGIS/issues/66268) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | Ej tillämpligt |
| Krasch vid försök att läsa in vektorkakel från OpenHistoricalMap | [\#66466](https://github.com/qgis/QGIS/issues/66466) | [PR \#66533](https://github.com/qgis/QGIS/pull/66533) | Ej tillämpligt |
| Ett datadefinierat åsidosättningsuttryck för ett fält utvärderas först när något fält i formuläret redigeras | [\#66504](https://github.com/qgis/QGIS/issues/66504) | Kan inte återskapa felet |  |
| Export till PostgreSQL (tillgänglig anslutning) tar bort källtabellen | [\#66228](https://github.com/qgis/QGIS/issues/66228) | [PR \#66536](https://github.com/qgis/QGIS/pull/66536) | [PR \#66570](https://github.com/qgis/QGIS/pull/66570) |
| Spatialites datatyper identifieras inte korrekt när frågelager skapas med SQL | [\#66329](https://github.com/qgis/QGIS/issues/66329) | [PR \#66538](https://github.com/qgis/QGIS/pull/66538) | Ej tillämpligt |
| Det går inte att redigera lageregenskaper för ett ogiltigt lager (trasig källa) | [\#66324](https://github.com/qgis/QGIS/issues/66324) | [PR \#66607](https://github.com/qgis/QGIS/pull/66607) | Rekommenderas inte |
| QGIS har problem med att återge GeometryCollection för GML, medan andra visare, som webbplatsen mygeodata, återger den korrekt | [\#66225](https://github.com/qgis/QGIS/issues/66225) | Dubblett |  |
| 3.44.7-Solothurn kraschar vid skapande av en ny shapefil | [\#66220](https://github.com/qgis/QGIS/issues/66220) | [PR \#66609](https://github.com/qgis/QGIS/pull/66609) | [PR \#66648](https://github.com/qgis/QGIS/pull/66648) |
| Lägg till funktionen escape() i inja för att HTML-koda värden | [GHSA-cr49-pm9v-m788](https://github.com/qgis/QGIS/security/advisories/GHSA-cr49-pm9v-m788) | [PR \#66616](https://github.com/qgis/QGIS/pull/66616) | [PR \#66670](https://github.com/qgis/QGIS/pull/66670) |
| Regression med decimaltal och negativa tal i färggradienten i panelen för lagerstilar | [\#65566](https://github.com/qgis/QGIS/issues/65566) | [PR \#66619](https://github.com/qgis/QGIS/pull/66619) | [PR \#66671](https://github.com/qgis/QGIS/pull/66671) |
| QGIS Server: GetProjectSettings returnerar felmeddelandet "Layer(s) not valid" med två WMS-lager | [\#65872](https://github.com/qgis/QGIS/issues/65872) | Kan inte återskapa felet |  |
| Rasterhistogrammet fungerar inte för raster med skalfaktor | [\#65920](https://github.com/qgis/QGIS/issues/65920) | [PR \#66640](https://github.com/qgis/QGIS/pull/66640) | Att göra |
| Det flytande fönstret för avancerad digitalisering är för smalt för att visa hela värdet | [\#65171](https://github.com/qgis/QGIS/issues/65171) | [PR \#66663](https://github.com/qgis/QGIS/pull/66663) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Det anpassade verktygsfältets position försvinner | [\#65862](https://github.com/qgis/QGIS/issues/65862) | [PR \#66483](https://github.com/qgis/QGIS/pull/66483) | Ej tillämpligt |
| Export till PDF från layouten ändrar färgerna | [\#42935](https://github.com/qgis/QGIS/issues/42935) | Inget fel (enligt min mening var det ett Adobe-problem) |  |
| Layouten sträcker sig ända utanför kartfönstrets kant | [\#49638](https://github.com/qgis/QGIS/issues/49638) | Rättat |  |
| Rätta det instabila testet test_gui_fileuploader | Ej rapporterat | [PR \#66543](https://github.com/qgis/QGIS/pull/66543) |  |
| Dolda åtgärder från ett användardefinierat verktygsfält visas fortfarande. | Ej rapporterat | [PR \#66620](https://github.com/qgis/QGIS/pull/66620) |  |
| QGIS bör aldrig fråga PostGIS/WMS/WFS eller andra anslutningar efter data om användaren inte uttryckligen begär det | [\#58303](https://github.com/qgis/QGIS/issues/58303) | [PR \#66621](https://github.com/qgis/QGIS/pull/66621) | Att göra |
| Lösenordet tas inte bort när det står sist i URI:n | Ej rapporterat | [PR \#66625](https://github.com/qgis/QGIS/pull/66625) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Germán Carrillo (OPENGIS.ch)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Låt QGIS komma åt kurvor från OGC API-leverantören | Ej rapporterat | [PR \#66452](https://github.com/qgis/QGIS/pull/66452) | Ej tillämpligt |
| Höjdprofil – ändrad lagersymbologi får QGIS att krascha / Fel ritordning för höjdprofilens objekt efter att färgen på ett profilobjekt ändrats / Höjdprofilen följer inte längre lagerordningen när lageregenskaper ändras | [\#64952](https://github.com/qgis/QGIS/issues/64952), [\#62677](https://github.com/qgis/QGIS/issues/62677), [\#64806](https://github.com/qgis/QGIS/issues/64806) | [PR \#66360](https://github.com/qgis/QGIS/pull/66360) | Ej tillämpligt |
| QGIS kraschar när en anpassad profilkälla registreras med ”Synkronisera lager med projektet” aktiverat | [\#65056](https://github.com/qgis/QGIS/issues/65056) | [PR \#66455](https://github.com/qgis/QGIS/pull/66455) | Ej tillämpligt |
| QGIS låser sig när rasterkalkylatorn öppnas (Meu Qgis está travando ao tentar abrir a calculadora raster) | [\#66327](https://github.com/qgis/QGIS/issues/66327) | Kan inte återskapa felet |  |
| Säkerställ konsekvens i MultiCurves: tillåt inte NurbsCurves | Ej rapporterat | [PR \#66676](https://github.com/qgis/QGIS/pull/66676) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Funktion: Felrättningar av David Signer (OPENGIS.ch)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Rätta displayString för fält med primitiva JSON-värden | Ej rapporterat | [PR \#66575](https://github.com/qgis/QGIS/pull/66575) | Ej tillämpligt |
| Rätta felaktigt beteende vid identifiering av widgetar för JSON-fält | [\#62377](https://github.com/qgis/QGIS/issues/62377) | [PR \#66494](https://github.com/qgis/QGIS/pull/66494) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [David Signer (OPENGIS.ch)](https://opengis.ch/)
### Funktion: Felrättningar av Stefanos Natsis (Lutra Consulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Windows QGIS 4 installerar insticksmodulen med en ACL som saknar SYSTEM och Administratörer | [\#66515](https://github.com/qgis/QGIS/issues/66515) | [PR \#66576](https://github.com/qgis/QGIS/pull/66576) | Ej tillämpligt |
| Krasch vid klick på ett otillgängligt lager i lagerpanelen | [\#65913](https://github.com/qgis/QGIS/issues/65913) | [PR \#66578](https://github.com/qgis/QGIS/pull/66578) | Att göra |
| QGIS Server OGC API: parametrarna för gränser och förskjutning ignoreras när en insticksmodul ändrar parametrar | [\#65858](https://github.com/qgis/QGIS/issues/65858) | Rättat | [PR \#66480](https://github.com/qgis/QGIS/pull/66480) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Loïc Bartoletti (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Få QGIS att fungera igen med GDAL \>= 3.13 | [incheckning ffdb8e3](https://github.com/qgis/QGIS/commit/ffdb8e3b27035478c533f37087505e749cc15b9b) | [PR \#66615](https://github.com/qgis/QGIS/pull/66615) | Ej tillämpligt |
| concat() returnerar NULL när alla argument är NULL: den bör returnera en tom sträng | [\#65808](https://github.com/qgis/QGIS/issues/65808) | [PR \#66618](https://github.com/qgis/QGIS/pull/66618) | Att göra |
| När alla delar tas bort från en geometri skapas en tom geometri i stället för NULL | [\#65453](https://github.com/qgis/QGIS/issues/65453) | Pågående arbete | Återstår / rekommenderas inte? |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Alexander Bruy (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Den senast borttagna serien syns fortfarande i diagrammet | [\#63466](https://github.com/qgis/QGIS/issues/63466) | Kan inte återskapa felet |  |
| Inaktivera ”Använd endast objekt som skär atlasobjekt” för diagram i layouten om ingen atlas är aktiverad | [\#65612](https://github.com/qgis/QGIS/issues/65612) | [PR \#66283](https://github.com/qgis/QGIS/pull/66283) | Ej tillämpligt |
| DB Manager | [\#59470](https://github.com/qgis/QGIS/issues/59470) | Kan inte återskapa felet |  |
| Algoritmen ”Generera höjdprofilbild” föreslår inga bildformat för utdatafilen | [\#64915](https://github.com/qgis/QGIS/issues/64915) | [PR \#66286](https://github.com/qgis/QGIS/pull/66286) | [PR \#66445](https://github.com/qgis/QGIS/pull/66445) |
| Ubuntu 23.04: Det går inte att läsa in biblioteket /usr/lib/qgis/plugins/libplugin_grass8.so | [\#55159](https://github.com/qgis/QGIS/issues/55159) | Inget fel/återkoppling |  |
| Resultatet från layer_property (layer, 'type') beror på gränssnittets språk | [\#65009](https://github.com/qgis/QGIS/issues/65009) | [PR \#66300](https://github.com/qgis/QGIS/pull/66300) | [PR \#66446](https://github.com/qgis/QGIS/pull/66446) |
| Det flytande fönstret för avancerad digitalisering bör inte tillåta redigering av alla fält | [\#65173](https://github.com/qgis/QGIS/issues/65173) | [PR \#66303](https://github.com/qgis/QGIS/pull/66303) | [PR \#66447](https://github.com/qgis/QGIS/pull/66447) |
| Antalet från Sammanfoga attribut efter position (sammanfattning) blir NULL | [\#40108](https://github.com/qgis/QGIS/issues/40108) | [PR \#66322](https://github.com/qgis/QGIS/pull/66322) | [PR \#66448](https://github.com/qgis/QGIS/pull/66448) |
| Portering till Qt 6: använd size_t som returtyp för qHash() | [\#44351](https://github.com/qgis/QGIS/issues/44351) | [PR \#66477](https://github.com/qgis/QGIS/pull/66477) | Ej tillämpligt |
| Filväljaren för bildkällan öppnas inte i programmets symbolbiblioteksmapp (Windows) | [\#37308](https://github.com/qgis/QGIS/issues/37308) | [PR \#66342](https://github.com/qgis/QGIS/pull/66342) | [PR \#66449](https://github.com/qgis/QGIS/pull/66449) |
| TestQgsProcessingAlgsPt2::exportMeshOnGrid() | [\#48605](https://github.com/qgis/QGIS/issues/48605) | Kan inte återskapa felet |  |
| TestQgsProcessingAlgs::convertGpsData() misslyckas | [\#45588](https://github.com/qgis/QGIS/issues/45588) | Kan inte återskapa felet / inget fel |  |
| Parametern OPTIONS för gdal:merge visas inte med execAlgorithmDialog | [\#66396](https://github.com/qgis/QGIS/issues/66396) | Inget fel |  |
| projects/anonymize_saved_projects verkar inte finnas i det nya inställningsträdet | [\#65844](https://github.com/qgis/QGIS/issues/65844) | Inget fel |  |
| Fel i filnamnet för .shp | [\#62655](https://github.com/qgis/QGIS/issues/62655) | Inget fel |  |
| Bygg virtuellt punktmoln (VPC): dialogrutan lägger till filändelsen .las för utdata | [\#61934](https://github.com/qgis/QGIS/issues/61934) | Kan inte återskapa felet |  |
| QGIS hävdar att det kan öppna alla .jpg-filer (på Lubuntu) | [\#60911](https://github.com/qgis/QGIS/issues/60911) | [PR \#66472](https://github.com/qgis/QGIS/pull/66472) |  |
| QGIS vill öppna alla .json-filer, även sådana som saknar koppling till geodata | [\#61215](https://github.com/qgis/QGIS/issues/61215) | Kan inte återskapa felet |  |
| Avståndsmatrisen ger fel fält när matristypen N × T används | [\#29165](https://github.com/qgis/QGIS/issues/29165) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Avståndsmatrisen returnerar fel post eller resultat när linjär avståndsmatris används med k=1 | [\#45493](https://github.com/qgis/QGIS/issues/45493) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| QLR-filer är inte kopplade till QGIS | [\#56844](https://github.com/qgis/QGIS/issues/56844) | Kan inte återskapa felet |  |
| TestQgsDatumTransformDialog misslyckas | [\#48883](https://github.com/qgis/QGIS/issues/48883) | Kan inte återskapa felet |  |
| TestProcessingGui::testDatabaseSchemaWrapper() fångade ett ohanterat undantag | [\#48885](https://github.com/qgis/QGIS/issues/48885) | Kan inte återskapa felet |  |
| Pilobjektet i layouten har en startmarkör som pekar åt fel håll | [\#59078](https://github.com/qgis/QGIS/issues/59078) | [PR \#66558](https://github.com/qgis/QGIS/pull/66558) |  |
| Det användardefinierade referenssystemet försvinner | [\#57806](https://github.com/qgis/QGIS/issues/57806) | [PR \#66572](https://github.com/qgis/QGIS/pull/66572) |  |
| Rasterverktyg – Generera XYZ-kakel (katalog) skapar alltid 0 kakel | [\#60069](https://github.com/qgis/QGIS/issues/60069) | Inget fel |  |
| Fel vid räkning av kakel på varje nivå i Generera XYZ-kakel (katalog) | [\#62157](https://github.com/qgis/QGIS/issues/62157) | [PR \#66606](https://github.com/qgis/QGIS/pull/66606) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Rätta ett dödläge vid rendering av anteckningslager | Ej rapporterat | [PR \#66712](https://github.com/qgis/QGIS/pull/66712) | [PR \#66742](https://github.com/qgis/QGIS/pull/66742) |
| Rätta krascher i QgsFeatureListComboBox när ett lager har lästs ur | Ej rapporterat | [PR \#66697](https://github.com/qgis/QGIS/pull/66697) | [PR \#66708](https://github.com/qgis/QGIS/pull/66708) |
| Varje post i widgeten för relationsreferenser visas med kursiv stil | Ej rapporterat | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) | Inte lämpligt |
| Rätta den felaktiga widgeten för reliefärger i bearbetningen | Ej rapporterat | [PR \#66602](https://github.com/qgis/QGIS/pull/66602) | Inte lämpligt |
| Rätta QgsImageCaches bildkonvertering med informationsförlust | Ej rapporterat | [PR \#66585](https://github.com/qgis/QGIS/pull/66585) | Inte lämpligt |
| Rätta en krasch när 3D-skyboxen får texturer som inte är kvadratiska | [\#66560](https://github.com/qgis/QGIS/issues/66560) | [PR \#66580](https://github.com/qgis/QGIS/pull/66580) | Ej tillämpligt |
| Rätta intermittenta fel i GRASS-rastertesterna | Ej rapporterat | [PR \#66546](https://github.com/qgis/QGIS/pull/66546) | Ej tillämpligt |
| Rätta storleksproblem för symbologin på skärmar med hög pixeltäthet | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66531](https://github.com/qgis/QGIS/pull/66531) | Inte lämpligt |
| Rätta storleksproblem för symbologin på skärmar med hög pixeltäthet | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66530](https://github.com/qgis/QGIS/pull/66530) | Inte lämpligt |
| Rätta färghjulets widget på enheter med olika pixelförhållanden | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66529](https://github.com/qgis/QGIS/pull/66529) | Inte lämpligt |
| Använd rätt förlustfria metod för att lagra färger för metalliskhet och strävhet | Ej rapporterat | [PR \#66521](https://github.com/qgis/QGIS/pull/66521) | Ej tillämpligt |
| Se till att färgväljaren öppnas på plats för 3D-inställningar i stilpanelen | Ej rapporterat | [PR \#66520](https://github.com/qgis/QGIS/pull/66520) | Inte lämpligt |
| Rätta feljusterade talrutor i färgdialogrutan | Ej rapporterat | [PR \#66498](https://github.com/qgis/QGIS/pull/66498) | Inte lämpligt |
| Använd obelyst material i stället för Phong-material när det passar bättre | Ej rapporterat | [PR \#66490](https://github.com/qgis/QGIS/pull/66490) | Inte lämpligt |
| Höj gränsen för antalet rutnätsmarkeringar som ritas ut | [\#45113](https://github.com/qgis/QGIS/issues/45113) | [PR \#66403](https://github.com/qgis/QGIS/pull/66403) | Inte lämpligt |
| Rätta felaktig HTML i metadata för Postgres-lager | Rapporterat på e-postlistan | [PR \#66402](https://github.com/qgis/QGIS/pull/66402) | Ej tillämpligt – endast Qt 6 |
| Rätta långsam objekträkning för filtrerade SQL Server-lager | [\#64894](https://github.com/qgis/QGIS/issues/64894) | [PR \#66401](https://github.com/qgis/QGIS/pull/66401) | Inte lämpligt |
| Åtgärda delvis de långa tiderna för att skapa uttrycksbyggarens widget | Ej rapporterat | [PR \#66385](https://github.com/qgis/QGIS/pull/66385) | Inte lämpligt |
| Använd rätt standardtypsnitt för legendtext på symbolen | Relaterat till [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66384](https://github.com/qgis/QGIS/pull/66384) | Inte lämpligt |
| Visa inga varningar om saknat typsnitt för MS Shell Dlg | [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66383](https://github.com/qgis/QGIS/pull/66383) | Inte lämpligt |
| Lägg till en explicit boolesk operator för QgsLayerTreeNode | [\#65755](https://github.com/qgis/QGIS/issues/65755) | [PR \#66381](https://github.com/qgis/QGIS/pull/66381) | Endast QGIS 4 |
| WMS: Se till att det härledda referenssystemet lagras i leverantörens och lagrets källor | Ej rapporterat | [PR \#66379](https://github.com/qgis/QGIS/pull/66379) | Inte lämpligt |
| Rätta maximal radbrytning för text i legendens titel, grupper och undergrupper | [\#66281](https://github.com/qgis/QGIS/issues/66281) | [PR \#66338](https://github.com/qgis/QGIS/pull/66338) |  |
| Rätta att modellen zoomas ut helt när modelldesignern öppnas | Ej rapporterat | [PR \#66335](https://github.com/qgis/QGIS/pull/66335) | Endast QGIS 4 |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
