---
HasBanner: false
draft: false
releaseDate: '2026-03-06'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 4.0
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 4.0{#changelog40 }
<img src="images/projects/388120cc4ef54e6b606481e3c2b08ba3738b5c17.png" class="img-responsive img-rounded center-block" />

Utgivningsdatum: 2026-03-06

Väntan är över! QGIS 4.0 är här!

[QGIS](https://qgis.org) (<https://qgis.org>) är världens mest populära geografiska informationssystem (GIS) med öppen källkod för skrivbordet. Det används världen över för att visa, redigera, analysera och dela rumsliga data. Det kan skapa kartografiska produkter av professionell kvalitet och stöder hundratals format för rumsliga data. QGIS ingår i OSGeo, Open Source Geospatial Foundation, som gör geospatiala plattformar mer tillgängliga (<https://osgeo.org>).

Sedan vår blygsamma start för över 20 år sedan har projektet fortsatt att växa sig starkare, både genom sitt programutbud och genom den starka, mångsidiga och livaktiga gemenskap som stöder och har nytta av QGIS världen över.

Vi är mycket glada att kunna presentera QGIS 4.0, en ny huvudversion som fullbordar en sedan länge planerad teknisk migrering av QGIS kärna till Qt 6-ramverket.

För befintliga användare bör GIS-upplevelsen kännas välbekant från tidigare QGIS-utgåvor. Under ytan finns dock betydande förändringar som förbättrar underhållbarheten och användbarheten. De ger QGIS 4.0 tillgång till fler moderna bibliotek och medför välbehövliga förbättringar av kodbasens prestanda och säkerhet.

För att övergången ska fungera smidigt för hela vår livaktiga gemenskap har vi där det är möjligt behållit utfasade API:er och minskat arbetet för utvecklare som uppdaterar sina insticksmoduler. För vissa äldre API:er, som Processing-API:t från QGIS 2.x, kan fortsatt stöd och bakåtkompatibilitet under hela QGIS 4.x-seriens livstid inte garanteras. Utvecklare som underhåller befintliga insticksmoduler kan enkelt säkerställa kompatibilitet med den nya utgåvan med hjälp av [guiden för Qt 6-kompatibilitet](https://github.com/qgis/QGIS/wiki/Plugin-migration-to-be-compatible-with-Qt5-and-Qt6).

Medan förberedelserna för migreringen till QGIS 4.0 har pågått har utvecklargemenskapen lagt till över 100 nya funktioner i hela programmet. De gör QGIS kraftfullare, flexiblare och säkrare. Utöver utvecklingen av koden har den växande användargemenskapen fortsatt att dela resurser som projekt, stilar och skript. Det har lett till en spännande tillväxtperiod för den omarbetade [QGIS Hub](https://hub.qgis.org/) och tillhörande gemenskapswebbplatser.

Vill du veta mer om utgåvan kan du se [gemenskapens presentation av nyheten](https://youtu.be/SQJZm5Y0EKs)!

[![](https://img.youtube.com/vi/SQJZm5Y0EKs/0.jpg)](https://www.youtube.com/watch?v=SQJZm5Y0EKs)

För en snabb rundtur bland de nya funktionerna kan du se [höjdpunkterna på YouTube](https://youtu.be/wTK1exokBA8). En utförlig genomgång av nyheterna och förbättringarna finns i [den visuella ändringsloggen](https://qgis.org/project/visual-changelogs/visualchangelog40/) för utgåvan.

[![](https://img.youtube.com/vi/wTK1exokBA8/0.jpg)](https://www.youtube.com/watch?v=wTK1exokBA8)

QGIS är ett gemensamt arbete. Ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete, eller finansierar andras arbete, för att göra dessa utgåvor möjliga. Vi i QGIS-gemenskapen hoppas att du får glädje av den här utgåvan!

Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre är du välkommen att besöka [QGIS.ORG](https://qgis.org/) och hjälpa till!

QGIS får stöd av givare och sponsormedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell sponsormedlem kan du läsa mer på [sidan för sponsormedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsringen hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle där människor har verktyg för att fatta rumsliga beslut blir bättre för alla.
## Tid
### Funktion: Ny inställning för att ackumulera pixlar i läget Visa tidsvärden
Det nya alternativet för att ackumulera pixlar är tillgängligt när rasterlagrets tidsläge är inställt på att visa tidsvärden. Det motsvarar funktionen för vektorlager, där objekt kan ackumuleras över tid när objektets tidstillstånd anges i ett enda datum-/tidsfält.<br />Detta är särskilt användbart vid animerad tidsnavigering med blandade vektor- och rasterlager.

<img src="images/entries/bcb3022b31756fa9b9bb2a161bdc74633e53c515.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Kartverktyg
### Funktion: Kartverktyg för att redigera tomma segment
Ett nytt kartverktyg för att redigera tomma segment har lagts till enligt [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345)<br />Det gör det möjligt att definiera tomma segment per objekt utifrån en mallbaserad linjesymbolik och hindrar streck eller markörer från att ritas i dessa segment.<br />Segmenten lagras i en datadefinierad egenskap (ett datafält eller ett fält i hjälplagringen). Verktyget låter dig:
- Klicka nära linjen för att börja skapa ett segment och klicka igen för att avsluta redigeringen
- Välja ett segment och trycka på Delete för att ta bort det
- Dra början eller slutet av ett befintligt segment längs linjen för att förkorta eller förlänga det

<img src="images/entries/05d17bd62aaa441e7756a5bf5970d4ddc90760da" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt and Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Kopiera objekt i en upprepad följd längs en linje
Ett nytt kartverktyg låter användaren kopiera objekt i en upprepad följd längs en linje. Det är tillgängligt för polygoner, linjesträngar och punkter.

<img src="images/entries/60adf287a322741a4f92f851fcfc369b068ed097.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
## Användargränssnitt
### Funktion: Ny utformning av välkomstsidan
QGIS 4.0 har en ny välkomstsida med en utbyggbar utformning som förbättrar användarupplevelsen i enlighet med [QEP 347](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/351).

<img src="images/entries/26a97dc32083858218bfe1bfd34d00af243b6bef.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Gör det möjligt att leverera teman via insticksmoduler
Nya teman i QGIS kärna, som Night Mapping och Blend of Gray, medför höga underhållskostnader och begränsar upphovspersonernas kreativitet eftersom temana i regel måste vara neutrala, allmängiltiga och tillgängliga.<br />QGIS stöder nu teman via API:t för insticksmoduler. Gemenskapen kan därmed använda teman och egna programstilar utan att ändra QGIS kärna, vilket öppnar helt nya möjligheter att anpassa användarupplevelsen.

Funktionen finansierades av [fritid, inspirerad av :)](https://github.com/qgis/QGIS/pull/64495)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Skapa egna verktygsfält och menyer
I QGIS går det nu att skapa egna menyer och verktygsfält för att anpassa gränssnittet.<br />Detta genomför [QEP \#343](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-343-customized-toolbars-and-menus.md).

<img src="images/entries/553f1a2b5712a2f02d6a5a038197c1baefe6c012" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt and Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Zooma med dubbelklick i attributtabellen
Nu kan användaren dubbelklicka på en post i attributtabellen för att direkt välja objektet och zooma till det.

<img src="images/entries/50fa542fa614721b36cac2efce700c9800a33c59.gif" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nass](https://github.com/lanckmann)
## Symbolik
### Funktion: Kopiera och klistra in alla stilar från ett lager till ett annat
När ett lager har flera stilar innehåller lagerträdets snabbmeny nu åtgärden ”Kopiera alla stilar”. Den kopierar definitionerna för ALLA lagrets stilar till urklipp.<br />Via snabbmenyn för ett annat lager kan användaren sedan välja ”Klistra in alla stilar” för att kopiera samtliga stilar till mållagret. Det går därmed att slippa kopiera varje stil separat.

<img src="images/entries/76ce4e014c2eb3e29ac33b4b5708834c66961430.png" class="img-responsive img-rounded" />

Funktionen finansierades av City of Canning

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Fler grupperade stilkategorier vid kopiering och inklistring
Nya genvägar till grupperade kategorier har lagts till i undermenyn för att kopiera och klistra in stilar i lagerträdet. Därmed kan användaren snabbt kopiera en uppsättning grupperade kategorier mellan lager.

<img src="images/entries/86c35bb07f30070746cfeed9bd533c786bba0df4.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Annoteringar
### Funktion: Nytt verktyg för att välja anteckningar
Som en del av arbetet med [QEP \#344](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/344), som syftar till att kunna kopiera, flytta och rotera anteckningslager, ger det nya urvalsverktyget interaktiva åtgärder för anteckningselement, bland annat:
- Välj anteckningselement och håll ned Skift för att växla markeringen av ytterligare element
- Flytta valda element med musen och tangentbordet
- Ta bort valda element
- Ändra storlek på valda element med mushandtagen
- Rotera valda element med mushandtagen

<img src="images/entries/db55791d9e7c92428f8165d661bc264fd09ae61c.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
### Funktion: Visa textanteckningar i 3D-kartvyer
När ett anteckningslager återges som 3D-plansymboler återges även textanteckningarna på det sättet.<br />För textanteckningar i form av linjer eller rektanglar placeras plansymbolen i mitten av linjen eller rektangeln. Användaren kan styra textformatet för 3D-plansymbolen. Det ursprungliga textformatet för 2D-anteckningen ignoreras, <br />så att ett läsbart och lämpligt format kan utformas enbart för 3D-texten.

<img src="images/entries/ce930ee001993bd8bd7ecf0477aac6e5e9436da1.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Stöd för att återge markörer i anteckningslager som 3D-plansymboler
Ett nytt alternativ för att visa anteckningslager i 3D-kartor har lagts till. På fliken 3D i anteckningslagrets egenskaper kan användaren välja att återge lagret som 3D-plansymboler. När detta aktiveras visas alla MARKÖRER från lagret som svävande plansymboler ovanför 3D-kartan. Linjer och polygoner i lagret ignoreras.<br />Användaren kan styra hur plansymbolerna fästs vid terrängen och förskjuts samt om ”hänvisningslinjer” ska visas. Det är lodräta linjer som förenar plansymbolen med motsvarande plats på terrängytan.

<img src="images/entries/a74b316080040084674f70ed22492ad06da3c5be.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [North Road](https://north-road.com/)
## Etikettering
### Funktion: Alternativ för att ignorera blanktecken vid identifiering av etikettkollisioner
Det nya alternativet, som ENDAST finns för böjd etikettplacering, styr hur QGIS hanterar blanktecken, exempelvis mellanslag och tabbar, när programmet avgör om två etiketter kolliderar eller om en etikett kolliderar med ett hinderobjekt. Som standard behandlas mellanslag som texttecken, och en etikett får inte överlappa mellanslag i en annan etikett.<br />När ”Ignorera blanktecken i etiketter vid kollisionskontroll” är markerat ignoreras blanktecken vid kontroll av överlappande etiketter och hinder.<br />Det är användbart för långa linjeobjekt med stora ordavstånd när text eller andra objekt bör få plats i mellanrummen, exempelvis vid etikettering av floder eller vägar. Inställningen kan definieras med data och styras med uttryck, exempelvis så att den bara aktiveras för tillräckligt långa objekt.

<img src="images/entries/25ba4e122bd28db3d8cbf57717e1b4576dc790a5.png" class="img-responsive img-rounded" />

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Omarbeta etiketteringen av flerdelsgeometrier
Den befintliga kryssrutan ”Etikettera alla delar av flerdelsobjekt” har ersatts med en kombinationsruta med alternativ för hur delarna hanteras.<br />Tillgängliga alternativ är:
- **Etikettera endast största delen**: Motsvarar nuvarande standardbeteende när kryssrutan ”Etikettera alla delar” är avmarkerad.
- **Etikettera alla delar med samma text**: Motsvarar beteendet när användaren markerar ”Etikettera alla delar”.
- **Fördela etikettextens rader över delarna**: Det nya läget delar upp etikettexten över delarna i ett flerdelsobjekt. Texten delas vid radbrytningar och varje rad placeras separat över motsvarande del av indatageometrin. Delningen sker EFTER att inställningen ”Bryt vid tecken” har tillämpats, så ett eget radbrytningstecken som angetts där respekteras även för flerdelsgeometrier. Om geometrin har för få delar ignoreras överflödiga textrader.

<img src="images/entries/69d0f632877a1a7380e957dd0b4d7321906d7005.png" class="img-responsive img-rounded" />

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Placeringslägen för böjda etiketter
Nya placeringslägen för böjda etiketter ger mer detaljerad kontroll över textens placering enligt [QEP 404](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-404-curved-placement-modes.md).<br />Lägena visas och aktiveras när ett lager med linjegeometri använder böjd etikettplacering. De kan också åsidosättas med datadefinierade värden, så att olika lägen används för objekt i samma lager.<br />De nya lägena omfattar:
- **Standard**: Befintligt beteende utan ändring. Glyfer placeras med vanliga tecken- och ordavstånd längs den böjda linjegeometrin.
- **Placera tecken vid vertex**: Varje tecken i etikettexten placeras med sin vänstra baslinjepunkt vid motsvarande vertex i den böjda linjen. Det första tecknet placeras i linjens början, det andra vid andra vertex och så vidare. Om det finns färre vertex än tecken ignoreras de överflödiga tecknen. Om etikettens avståndsinställning inte är noll förskjuts tecknet lodrätt från vertex med detta avstånd. Tecknen roteras efter linjens vinkel vid respektive vertex.
- **Anpassa teckenavståndet till linjen**: Läget ökar eller minskar teckenavståndet för varje etikett så att hela texten ryms längs den böjda linjens faktiska längd.
- **Anpassa ordavståndet till linjen**: Läget ökar eller minskar ordavståndet för varje etikett så att hela texten ryms längs den böjda linjens faktiska längd.

<img src="images/entries/1c0ce144f536089eabaaf9066453d60a5ae2ca01.gif" class="img-responsive img-rounded" />

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
## Rendering
### Funktion: Förinställningar för selektiv maskering
Vid konfigurering av ett lagers maskering kan användaren nu välja bland förinställningar i en rullgardinsmeny under Maskkällor. Det förenklar hanteringen, särskilt i stora projekt där flera lager behöver samma uppsättning maskkällor, exempelvis när de maskeras av samma etiketterade lager.<br />Standardvärdet ”anpassad” motsvarar den tidigare separata inställningen per lager. Användaren kan skapa, byta namn på och ta bort uppsättningar för selektiv maskering. Ändringar av valda källor i en förinställning tillämpas automatiskt på ALLA lager som är kopplade till den.

<img src="images/entries/a73331ff4395c78b8152d289d1759a55aeafd04d.png" class="img-responsive img-rounded" />

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
## 3D-funktioner
### Funktion: Alternativ för att inaktivera terrängexport vid export av 3D-scener
Dialogrutan för export av 3D-scener har nu ett alternativ för att aktivera eller inaktivera terrängexport. Terrängalternativen är alltid aktiverade, även när terrängåtergivningen är avstängd. Alternativet `terrain resolution` är bara relevant för DTM eller terräng från webben och måste vara inaktiverat för andra terrängtyper.

<img src="images/entries/45d755c8e01bb45c2b728dd1dc59dc6afabe8856.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Markera identifierade objekt i 3D-vyer
QGIS stöder nu markering av vektorobjekt i 3D-vyer. Identifierade polygonobjekt markeras med ett halvtransparent överlägg och en tjock silhuettlinje, liknande markeringen på 2D-kartduken och med motsvarande färg och transparens. Markeringen återges alltid ovanpå andra objekt. När markerade objekt överlappar varandra ur det aktuella perspektivet ritas en gemensam silhuett längs den synliga yttergränsen.

<img src="images/entries/49c5a902146f5890162179a952c10a44757a8437.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Funktion: Använd fast tolerans (bredd) och förskjutning åt vänster eller höger för tvärsnitt
När ett tvärsnitt definieras väljer användaren normalt två ändpunkter och anger sedan tvärsnittets bredd (tolerans) med ett tredje klick. Den nya versionen låter användaren låsa toleransen så att bara två ändpunkter behöver väljas. Toleransen för det aktiva tvärsnittet kan också ändras i gränssnittet.<br />I 3D-kartvyer går det nu också att förskjuta det aktiva tvärsnittet åt vänster eller höger på samma sätt som i höjdprofilkomponenten, via menyknappar eller kortkommandon.

<img src="images/entries/d6998552d0292c6f65ef77d8ad881abdd252e88f.png" class="img-responsive img-rounded" />

Funktionen finansierades av [Danish Agency for Climate Data](https://www.klimadatastyrelsen.dk/)

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funktion: Dynamisk uppdelning av vektorlager i delar
I tidigare QGIS-versioner delades vektorlager i delar i 3D-vyer med fasta zoomnivåer. Nu anpassas kvartsträdets djup dynamiskt och varje zoomnivå läser bara in högst det antal objekt som anges i ”Maximalt antal objekt per del”. Det gör att större lager kan återges utan att alla objekt behöver läsas in vid utzoomning.

<img src="images/entries/7d0ed17befd3fb5d351c9d3ea603ae1ea4741fdd.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Funktion: Återge golv på extruderade polygoner
Polygonernas 3D-symboler kan nu även återge golv. Tidigare saknades de, vilket gjorde att underdelen försvann när volymdata återgavs som lådor.

<img src="images/entries/74053b5b39cc9e15d7175643786aa48edb459486.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funktion: Lägg till stöd för ett överlägg med 2D-kartan
I 3D-kartvyer kan användaren nu visa ett överlägg med 2D-kartan centrerat kring 3D-kamerans position och vid behov visa kamerans synvolym.

<img src="images/entries/0c322a45de5780379e95e0f0d7467482e1d6661a.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Esri Scene Layers
En ny dataleverantör för plattindelade scenlager har lagts till för ESRI I3S, även kallat ”scene layers” eller ”scene servers”. Data kan återges i både 2D- och 3D-kartvyer.<br />Så här läses I3S-data in:
- från ArcGIS REST-servrar via datakällhanteraren eller webbläsarpanelen. Tidigare visades inte scenlagren, vilket de nu gör
- öppna en lokal SLPK-fil genom att dra den från filbläddraren eller använda webbläsarpanelen eller datakällhanteraren (fliken Scen)<br />Observera:
- stöd för I3S \>= 1.7
- stöd för lagertyperna 3DObject och IntegratedMesh
- stöd för datamängder i både ”globalt” läge (EPSG:4326) och ”lokalt” läge (valfritt projicerat CRS)

<img src="images/entries/b7a22f419d8b99a1cdf1fcbeacf768021b3afe33.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://github.com/wonder-sk)
### Funktion: Få den ortografiska kameran att fungera
3D-vyer har länge haft ett alternativ för en ortografisk kamera i stället för en perspektivkamera, men alternativet har varit trasigt i många utgåvor. Stödet fungerar nu och kan vara mycket praktiskt vid användning av tvärsnitt.

<img src="images/entries/9caebdb681257fd8ef96886833d26f278da61ae8.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [David Konarik (Lutra Consulting)](https://github.com/dvdkon)
## Punktmoln
### Funktion: Förbättringar av algoritmen Skapa virtuellt punktmoln (VPC)
Algoritmen Skapa virtuellt punktmoln (VPC) varnar nu om LAS- eller LAZ-filer används som indata. Ett sådant VPC kan inte visas fullständigt i QGIS utan konvertering till COPC. Med alternativet **Konvertera indatafiler till COPC-format** konverterar algoritmen automatiskt alla indatafiler, exempelvis LAS/LAZ, till COPC så att VPC kan återges i 2D och 3D.

Funktionen finansierades av [Danish Agency for Climate Data](https://www.klimadatastyrelsen.dk/)

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funktion: Ny Processing-algoritm för att jämföra punktmoln (M3C2)
En ny algoritm för att jämföra två punktmolnslager finns nu tillgänglig.<br />M3C2 (Multiscale Model to Model Cloud Comparison) beräknar avstånd mellan två 3D-punktmoln längs lokalt uppskattade ytnormaler, i stället för i en fast projektionsriktning. Den arbetar i flera skalor för att robust uppskatta både ytans riktning och det tecknade avståndet. Den passar därför för att upptäcka förändringar på komplexa 3D-ytor som klippväggar eller flodbankar.<br />Obs! Algoritmen använder `filters.m3c2` från PDAL och fungerar bara om QGIS-installationen innehåller PDAL version \>2.10.

<img src="images/entries/d9a6459aac43a28b79857ac0c6a48870abbe1681.png" class="img-responsive img-rounded" />

Funktionen finansierades av [Danish Agency for Climate Data](https://www.klimadatastyrelsen.dk/)

Funktionen utvecklades av [Jan Caha (Lutra Consulting) + PDAL-implementation av Hobu Inc.](https://github.com/JanCaha)
### Funktion: Välj vid vilken zoomnivå VPC visar de faktiska punkterna
I stilegenskaperna för VPC i 2D och 3D finns nu en kombinationsruta som styr vid vilken zoomnivå QGIS växlar från att återge plattornas utbredning eller ett översiktspunktmoln till att återge punkter från filerna som VPC länkar till. Det ger användaren mer detaljerad kontroll över avvägningen mellan prestanda och detaljrikedom vid återgivning av punktmoln. Följande alternativ finns:
- Senare
- Normal
- Tidigare
- Mycket tidigare

<img src="images/entries/a0c145b876b64361435d38986cdf8cef786d7857.png" class="img-responsive img-rounded" />

Funktionen finansierades av [Danish Agency for Climate Data](https://www.klimadatastyrelsen.dk/)

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funktion: Stöd för virtuella punktmoln från fjärrkällor
QGIS kan nu läsa in virtuella punktmoln som finns på en fjärrserver. Det förenklar distributionen av stora punktmoln. Användaren behöver inte ladda ned .vpc-filen i förväg eftersom QGIS sköter det automatiskt.

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funktion: Redigera virtuella punktmoln
Det går nu att redigera punktmolnsdata i virtuella punktmoln (VPC). Det kräver att VPC-filen och de länkade datafilerna finns lokalt som COPC-filer.

Funktionen finansierades av [Danish Agency for Climate Data](https://www.klimadatastyrelsen.dk/)

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funktion: Ny Processing-algoritm: Höjd över mark
Algoritmen ”Höjd över mark” beräknar varje punkts lodräta avstånd från en uppskattad markyta. Det är viktigt för att normalisera höjddata över varierande terräng och användbart för exempelvis beräkning av byggnads- eller vegetationshöjd.<br />Algoritmen returnerar samma punktmoln med ett nytt attribut, ”HeightAboveGround”, som innehåller den beräknade höjden. Användaren kan även ersätta punkternas Z-värden med den beräknade höjden över mark, vilket kan vara användbart för 3D-visualisering eller fortsatt bearbetning.<br />Algoritmen finns i två varianter. Den grundläggande uppskattar markytan från ett antal närliggande markpunkter. Den andra triangulerar markpunkterna och uppskattar höjden utifrån dem.<br />Några punkter i indatapunktmolnet måste vara klassificerade som mark (classification=2).

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funktion: Ny Processing-algoritm: Klassificera markpunkter
Algoritmen klassificerar markpunkter med Simple Morphological Filter (SMRF).<br />SMRF använder successiva morfologiska operationer för att skilja markpunkter från andra punkter, som vegetation och byggnader, i lidar-punktmoln. Den utför upprepade öppningsoperationer med ökande fönsterstorlek i kombination med ett höjdtröskelvärde. Det gör den beräkningseffektiv och lämplig för att skapa digitala terrängmodeller av bar mark.

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funktion: Ny Processing-algoritm: Filtrera brus
Det finns två nya algoritmer för brusfiltrering av punktmoln, en statistisk och en radiebaserad.<br />Brusfiltreringsalgoritmer identifierar och tar bort avvikande punkter i ett punktmoln som orsakas av sensorfel, flervägsreflektioner eller atmosfäriska störningar. De analyserar varje punkts lokala omgivning och markerar punkter som avviker tydligt från den.

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funktion: Ny Processing-algoritm: Transformera punktmoln
Transformationsalgoritmen tillämpar förflyttning, rotation och skalning för att passa in ett punktmolnslager utan att ändra dess form.<br />Det används ofta för att korrigera systematiska förskjutningar mellan mätningar med hjälp av kända kontrollpunkter eller punktmotsvarigheter.

Funktionen finansierades av [QGIS 3D for Open Source Digital Twins (gräsrotsfinansieringskampanj)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
## Utskriftslayouter
### Funktion: Styr vågrät justering av rutnätsannoteringar i layoutkartor
En ny inställning låter användaren välja justering för rutnätsannoteringar i layoutkartor. Det är särskilt användbart för flerradiga annoteringar som kan se mindre bra ut när de alltid vänsterjusteras på kartans vänstra sida.

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Omarbeta hanteringen av ursprungliga lager och synkronisering i layoutens teckenförklaringar
QGIS har infört synkroniseringslägen för lager i utskriftslayouternas teckenförklaringar enligt [QEP 253](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/253).<br />Den befintliga kryssrutan ”Uppdatera automatiskt” har ersatts med en kombinationsruta för hur teckenförklaringen fylls i, med bland annat följande lägen:
- **Synkronisera med alla projektlager**: Motsvarar det nuvarande beteendet för kryssrutan ”Synkronisera automatiskt”. Alla nya lager i projektet visas då omedelbart i teckenförklaringen, och ändringar i lagren tillämpas direkt på den.
- **Synkronisera med synliga lager**: Läget utgår från lagren som är synliga i kartan som är länkad till teckenförklaringen, eller i huvudprojektets lagerträd om ingen karta är länkad. När de synliga lagren ändras anpassas teckenförklaringens lager därefter. Till skillnad från ”Visa endast element i den länkade kartan” tar läget inte hänsyn till kartans utbredning. Ett markerat och synligt lager visas även om alla dess objekt ligger utanför den synliga utbredningen. Precis som i läget för alla projektlager överförs ändringar av namn och andra teckenförklaringsinställningar i projektets lagerträd automatiskt till layoutens teckenförklaring.
- **Manuellt lagerval**: Användaren styr allt innehåll i teckenförklaringen och inga lager synkroniseras automatiskt. Det motsvarar nuvarande beteende när ”Uppdatera automatiskt” är avmarkerat.

Den tidigare åtgärden ”Uppdatera alla” för teckenförklaringar har ändrats till funktionen ”Återställ”, som återställer teckenförklaringens konfiguration enligt valt läge.<br />En ny global inställning på sidan Alternativ – Layout styr standardläget för nya teckenförklaringar. Som standard använder QGIS ”Synkronisera med synliga lager” för att ge bättre prestanda i stora projekt. Det tidigare standardbeteendet kan återställas genom att ändra inställningen.

<img src="images/entries/3b47cf11887bdd0717b6cef55fdcb5f7b7ac0c13.gif" class="img-responsive img-rounded" />

Funktionen finansierades av QGIS Danish User Group

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Datadefinierad styrning av synligheten för rutnätsannoteringar i layoutkartor och fler uttrycksvariabler för rutnät
Detta ger styrning av kartans rutnätstext för VARJE annotering, så att enskilda rutnätsannoteringar kan döljas eller visas. Uttrycksvariablerna `@grid_axis` och `@grid_number` kan användas i uttrycket. Nya uttrycksvariabler gör det också enkelt att exempelvis dölja den första och sista rutnätsannoteringen:
- @grid_count: Totalt antal synliga rutnätslinjer för den aktuella rutnätsaxeln.
- @grid_index: Index för rutnätslinjen som nu ritas, med början på 1 för den första linjen. Indexet gäller den aktuella rutnätsaxeln.

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Låt atlasgeometrier forma om kartelementens ramar
En ny funktion för ramklippning formar vid aktivering om layoutkartornas ramar så att de följer det aktuella atlasobjektets polygongeometri. Det möjliggör flexibel klippning och maskering av atlaselement, särskilt när kartdukens bakgrundsfärg är en viktig del av återgivningen, exempelvis för baskartor med vektorplattor.

<img src="images/entries/6cadd40d1ebfa64b6190c75334df0340c00a4d93.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
### Funktion: Nytt diagram för cirkeldiagram
Ett nytt cirkeldiagram har lagts till bland diagramtyperna i QGIS och dess layoutredigerare.

<img src="images/entries/ae30dae66281636965dbff50915b96b6ecbabacc.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
### Funktion: Diagram i utskriftslayouter
Ett nytt diagramelement gör det möjligt att återge diagram i utskrifts- och atlaslayouter. Diagrammen konfigureras med ett omfattande antal egenskaper i egenskapspanelen och dess underpaneler.<br />Diagramelementet skapar visualiseringar från dataserier med X- och Y-värden som hämtas från ett källager. Lagret anges under Datakälla i elementets egenskaper. Varje serie definieras med uttryck som utvärderar X- och Y-värdena. Det går också att filtrera källagret. Egenskaperna ställs in i en underpanel. Genomgången av källagret kan sorteras, vilket stapel- och linjediagrammen tar hänsyn till.

<img src="images/entries/65b7cdfcb7c7595f007a1911e51894e3cfab80dc.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
### Funktion: Lägg till ett atlantalternativ som begränsar återgivningen i täckningslagret till det aktuella objektet
Ett nytt atlantalternativ begränsar återgivningen i täckningslagret till det aktuella objektet. Därmed kan andra objekt uteslutas dynamiskt utan komplicerade uttryck som använder det aktiva atlasobjektet.

<img src="images/entries/7f1b58c91bf273f63b125dc5fe30327ae18068ed.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
### Funktion: Lägg till alternativet att ange utbredning efter lager i kartelementets verktygsfält
En ny menyåtgärd i verktygsfältet för layoutkartor gör det möjligt att snabbt anpassa ett kartelements utbredning till utbredningen för ett rumsligt lager i projektet.

<img src="images/entries/e4ba1fa83ed9a5601b434666eb8952eb270b970e" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
### Funktion: Nya rotationshandtag för layoutelement
Valda layoutelement har fått rotationshandtag som gör det enklare att justera rotationen och fintrimma layouten.

<img src="images/entries/eaed49778b763c98749a2d37a9e4654602911616.png" class="img-responsive img-rounded" />

Funktionen finansierades av City of Frankfurt – Stadtplanungsamt

Funktionen utvecklades av [Mathieu Pellerin](https://opengis.ch)
## Uttryck
### Funktion: Lägg till geometrifunktionen ”equals”
Den nya geometrifunktionen `equals(geometry1, geometry2)` testar om två geometrier är lika på samma sätt som `overlay_equals`.

<img src="images/entries/8bd21615869e1defb47183b43aa131ecb2dbab17.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funktion: Lägg till uttrycksfunktioner för magnetiska modeller
Nya uttryck för magnetiska modeller finns nu tillgängliga, bland annat::
- magnetic_declination: Returnerar magnetfältets deklination vid en punkt i grader öster om norr
- magnetic_inclination: Returnerar magnetfältets inklination vid en punkt i grader nedåt från horisontalplanet
- magnetic_declination_rate_of_change: Returnerar magnetfältets deklinationsändring vid en punkt i grader per år
- magnetic_inclination_rate_of_change: Returnerar magnetfältets inklinationsändring vid en punkt i grader per år

Detta är särskilt användbart för metadata i utskriftslayouter och

<img src="images/entries/54affd11032e735eee18b4ef94d8f654a8d7acf8.png" class="img-responsive img-rounded" />

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Lägg till funktionerna extract_degrees, extract_minutes och extract_seconds
Funktionerna gör det enkelt att anpassa visningen av en gradbaserad rutnätsannotering genom att extrahera de enskilda delarna av ett gradtal i decimalform för separat formatering, exempelvis för att visa graderna i fetstil
- extract_degrees: Extraherar heltalsdelen för grader ur ett gradtal i decimalform. Minuter och sekunder ignoreras. Gradvärdet trunkeras mot noll och avrundas inte.
- extract_minutes: Extraherar heltalsdelen för minuter ur ett gradtal i decimalform. Grader och sekunder ignoreras. Minutvärdet trunkeras mot noll, avrundas inte och är alltid positivt.
- Extraherar sekundernas decimalvärde ur ett gradtal i decimalform. Grader och minuter ignoreras. Sekundvärdet är alltid positivt.

<img src="images/entries/afca4fe52738eae1b242ae2720e0bbbb97f119fe.png" class="img-responsive img-rounded" />

Funktionen finansierades av [LINZ](https://www.linz.govt.nz/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Lägg till unaccent baserad på PostgreSQL unaccent
En ny metod, unaccent, tar bort accenter (diakritiska tecken) från ord, exempelvis `unaccent( "ï" )`.

<img src="images/entries/1d59428a063df21c5d83676b45e83771e56f5aca.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Tudor Barascu](https://github.com/tudorbarascu)
### Funktion: Lägg till uttrycket substr_count
Det nya uttrycket `substr_count` räknar hur många gånger en delsträng förekommer i en sträng.

<img src="images/entries/09cbb9e54d4b4326ced2b4bdcf8c93736960af0a.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Tudor Barascu](https://github.com/tudorbarascu)
### Funktion: Lägg till uttrycksfunktioner för tidszoner
Lägger till funktioner för att arbeta med tidszoner i uttryck:
- `timezone_from_id`: Skapar ett tidszonsobjekt från ett sträng-ID i IANA:s tidszonsdatabas.
- `timezone_id`: Returnerar ID-strängen för ett tidszonsobjekt med ID:n från IANA:s tidszonsdatabas.
- `get_timezone`: Returnerar tidszonsobjektet som hör till ett datum- och tidsvärde.
- `convert_timezone`: Konverterar ett datum- och tidsobjekt till en annan tidszon.
- `set_timezone`: Anger tidszonsobjektet för ett datum- och tidsvärde utan att ändra datum- eller tidskomponenterna. Funktionen kan användas för att ersätta tidszonen för ett datum- och tidsvärde.

<img src="images/entries/67fe7d4aa19caa1698e52c9d27e2dd954b809bb9.png" class="img-responsive img-rounded" />

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [North Road](https://north-road.com/)
## Digitalisering
### Funktion: Bézier-kartverktyg
Nya gränssnittskontroller för digitalisering av delar med NURBS-kurvor har lagts till genom kurvläget ”poly-bézier”/”fri form”. Det använder fästpunkter och handtag för att styra kurvans form på ungefär samma sätt som många grafiska designverktyg.<br />Användaren kan klicka och dra för att lägga till en punkt med handtag och återställa handtagen på en punkt med `Alt+klick`.

<img src="images/entries/584c6a12ea7a79081fa1fce9f86d9c7d80ecf31c.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt and Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Visa area och total längd eller omkrets i det dockade CAD-fönstret
Verktygen för avancerad digitalisering i CAD-panelen har fått nya visningsvärden för area och total längd eller omkrets. Användaren kan välja kartesiska eller ellipsoidiska beräkningar. CAD-verktygen använder kartesiska koordinater vid digitalisering, vilket kan ge skillnader i de visade ellipsoidiska värdena.

<img src="images/entries/03e5d6b7b5c5ad9449f6abcb73c3dc21706b5ec5.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS Danish User Group](https://qgis.dk/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Kartverktyg för att fasa och avrunda polygonhörn
Ett nytt digitaliseringsverktyg låter användaren fasa eller avrunda polygonhörn.

<img src="images/entries/58ace0c2995032999b366d0171a78857e687d3c4.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt and Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Benoit D.-M. – Oslandia](https://github.com/benoitdm-oslandia)
## Datahantering
### Funktion: Förbättrat COG-stöd vid rasterexport
Dialogrutorna för rasterexport och sparande har nu uttryckliga alternativ för export med optimering för Cloud Optimized GeoTIFF. Ytterligare COG-specifika funktioner för pyramider omfattar förbättringar av:
- rapportering av förlopp
- felhantering
- generering av pyramider

Observera att detta kräver GDAL \>= 3.13.0

<img src="images/entries/60cec0aa212eb189e7749c242ba1ca49423ca845.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS-DE – Anwendergruppe Deutschland e.V.](https://qgis.de/)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Kopiera råa attributvärden
QGIS visar nu attributens råvärden, alltså ursprungsvärdena, och gör dem möjliga att kopiera i både attributtabeller och fönstret med identifieringsresultat.<br />I tidigare versioner kopierades värden bara i sin visningsform, det vill säga efter utvärdering enligt lokala inställningar, uttryck eller visningsvärden, exempelvis främmande nyckelvärden.<br />Det nya alternativet ”Kopiera rått cellinnehåll” i snabbmenyn kopierar de exakta värdena från källdata till urklipp.

<img src="images/entries/cbc449f46c49440ac88d7f89a36e490d4d1deb20.png" class="img-responsive img-rounded" />

Funktionen finansierades av Ct. Solothurn

Funktionen utvecklades av [signedav](https://github.com/signedav)
### Funktion: Lagra kommentarer i QGIS-projekt som sparas i PostgreSQL
QGIS-projekt som lagras i PostgreSQL kan nu innehålla kommentarer med ytterligare information som visas i ett verktygstips i webbläsaren.

<img src="images/entries/fa9f5d8b4ba7be7475799d104df2c4e96cc26f71.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Tillåt namngivna lager som tillfälliga utdata
Användaren kan namnge ett tillfälligt utdatalager som skapas av en Processing-algoritm. En tillfällig ikon i form av ett minneschip före det angivna lagernamnet visar att lagret är tillfälligt.

<img src="images/entries/3fec097dc50545f03ab62e3cff5688b719d23916" class="img-responsive img-rounded" />

Funktionen finansierades av QGIS DK user group

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Möjlighet att ändra namnet i lagerpanelen när ett tillfälligt lager sparas
När ett tillfälligt lager sparas som ett permanent lager med ett nytt namn, alltså ett annat filnamn än namnet i lagerpanelen, visas ett meddelandefält. Där kan användaren välja att automatiskt ändra namnet i lagerpanelen till det nya lagernamnet.<br />Fältet visas bara när lagret sparas med ett nytt namn. Funktionen fungerar för närvarande för vissa filtyper, exempelvis GeoPackage men inte Shape-filer.

<img src="images/entries/f4d0c0c524eed26129c8c59c406018085e071220" class="img-responsive img-rounded" />

Funktionen finansierades av QGIS DK user group

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Föreslå ett filnamn vid export av lager eller grupp som lagerdefinitionsfil
När ett lager eller en lagergrupp sparades som en lagerdefinitionsfil (.qlr) var filnamnsfältet tidigare tomt som standard. QGIS föreslår nu lagrets eller gruppens namn som filnamn för att förenkla exporten.

Funktionen utvecklades av [pgipper](https://github.com/pgipper)
## Formulär och komponenter
### Funktion: Förhandsgranska attributformuläret i dialogrutan för vektorlagrets egenskaper
Det går nu att förhandsgranska ett attributformulär medan det konfigureras i dialogrutan för vektorlagrets egenskaper.

<img src="images/entries/c0bb362e1f57600a820c2d185f77993abbd48318.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Förbättrad återanvändning av senaste värde och ny knapp för att komma ihåg värden
QGIS attributformulär har fått förbättrad hantering av återanvändning av senast angivna värden. En nålikon i formuläret visar om ett fälts värde kommer att sparas i minnet och återanvändas. Med ikonen kan användaren styra om värdet ska fortsätta återanvändas. I formulärinställningarna går det också att ange regler för återanvändning under sessionen, välja standardbeteende för reglerna och inaktivera återanvändning för alla fält i ett lager.

<img src="images/entries/b06e53bc63de8ea4643beb74c69781076b613d07.png" class="img-responsive img-rounded" />

Funktionen finansierades av DB Fahrwegdienste GmbH

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Lagerpanelen
### Funktion: Styr om lager automatiskt tas med i utskriftslayoutens teckenförklaringar
På fliken Teckenförklaring i lageregenskaperna för vektor-, raster-, nät- och punktmolnslager finns nu inställningen ”Inkludera automatiskt i utskriftslayoutens teckenförklaringar”. Den är markerad som standard. Avmarkera den för att utesluta lagret från utskriftslayoutens teckenförklaringar.<br />Inställningen har också lagts till på teckenförklaringssidan för nät- och punktmolnslager tillsammans med den allmänna inställningen för inbäddade teckenförklaringskomponenter.

<img src="images/entries/798344535f33fdaf2047bfbd3070def6d28bb6fb.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS Danish User Group](https://qgis.dk/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Anpassade källor för höjdprofiler
QGIS har nu fler interaktiva möjligheter för höjdprofiler, bland annat att ändra lagrens synlighet och återgivningsordning på relaterade kartdukar och länka projektets lagerträd till profilernas diagramkällor.<br />Funktionen möjliggörs av den nya klassen `QgsLayerTreeCustomNode`, som gör det möjligt att representera programobjekt utöver lager och grupper i QGIS lagerträd.

<img src="images/entries/8218225f95e403fe8e543f34b0427561371265b6.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://qgis.ch/)

Funktionen utvecklades av [Germap](https://github.com/gacarrillor)
## Bearbetning
### Funktion: Inbyggda algoritmer för polygoners riktning
De nya algoritmerna **Tvinga polygoner medurs** (`native:forcecw`) och **Tvinga polygoner moturs** (`native:forceccw`) har lagts till bland Processing-algoritmerna.<br />Medursvarianten motsvarar den befintliga åtgärden ”Tvinga högerhandsregeln” och ger polygonernas ytterringar riktning medurs och innerringarna moturs.<br />Motursvarianten gör tvärtom och ger ytterringarna riktning moturs och innerringarna medurs.

<img src="images/entries/a0c4136c269a5cd474bdc29e15c26831baa8706f.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funktion: Konfigurera modellkomponenter i en panel i stället för i modala dialogrutor
En ny konfigurationspanel är dockad på höger sida av Processing-modellredigeraren. Där kan modellkomponenter redigeras med samma arbetssätt som i lagerstilspanelen. Det förbättrar användningen och gör att modala dialogrutor inte blockerar andra delar av QGIS när komponenter redigeras. Dialogrutorna kan fortfarande öppnas genom att dubbelklicka på ett element.

<img src="images/entries/c6368e5609a680adf719ca6cd1a95739278db0d2.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Canning](https://www.canning.wa.gov.au/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Lägg till valideringsalgoritmer för nätverksanalys
Två nya algoritmer för validering av nätverk har lagts till:
- Validera nätverk
- Extrahera nätverkets ändpunkter

**Validera nätverk**<br />Algoritmen analyserar ett vektorlager med ett nätverk för att hitta data- och topologifel som kan påverka nätverksverktyg, exempelvis kortaste väg. Valfria kontroller omfattar:
1. Kontroll av fältet ”Direction” så att alla riktningsvärden i indatalagret motsvarar de konfigurerade värdena för framåt, bakåt eller båda riktningarna. Fel rapporteras om fältvärdet inte är NULL och inte matchar något av de angivna värdena.
2. Kontroll av avståndet mellan noder. Den hittar noder i nätverksgrafen som ligger närmare andra noder än den angivna toleransen. Det tyder ofta på utebliven snappning eller korta segment i indatalagret. Om en nod bryter mot villkoret för flera andra noder rapporteras bara den närmaste avvikelsen.
3. Kontroll av avståndet mellan nod och segment: Den hittar noder som ligger närmare ett linjesegment, exempelvis en grafkant, än den angivna toleransen utan att vara anslutna till det. Om flera andra kanter berörs rapporteras bara den närmaste avvikelsen.

Algoritmen ger två utdatalager:
1. Ett lager med objekten från det ursprungliga nätverkslagret som inte klarade kontrollen av riktningen.
2. Ett lager med de problematiska nodernas lägen och ett fält, ”error”, som förklarar felet. Det är ett linjelager där varje utdataobjekt förbinder den problematiska noden med noden eller segmentet som bröt mot toleranskraven.

**Extrahera nätverkets ändpunkter**<br />Algoritmen extraherar ändpunkterna (noderna) från ett linjelager med ett nätverk. Ändpunkter kan identifieras enligt två definitioner:
1. Noder med enbart inkommande eller utgående kanter: Identifierar käll- och sänknoder utifrån flödesriktningen. Det är noder där flödet kan börja (bara utgående) eller sluta (bara inkommande).
2. Noder anslutna till en enda kant: Identifierar topologiska återvändsgränder eller lösa ändar oavsett riktning. Kontrollen avgör om noden är ansluten till endast en annan unik nod.

<img src="images/entries/a26779141bcb3e43adeea67400b4666419f3a17f.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Canning](https://www.canning.wa.gov.au/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Lägg till rasterutjämning som bevarar formelement
Algoritmen är porterad från motsvarande Whitebox-verktyg och bygger på den logik som beskrivs av Lindsay, John med flera (2019), LiDAR DEM Smoothing and the Preservation of Drainage Features.<br />Den minskar effektivt ytans ojämnhet i höjdmodeller utan att väsentligt ändra skarpa formelement som lutningsbrott, strandbankar och terrasskanter.<br />Det gör den bättre lämpad än vanliga lågpassfilter som medelvärde, median och Gaussfilter eller omsampling, som ofta suddar ut tydliga topografiska former.<br />Algoritmen arbetar i tre steg:
1. Beräkna tredimensionella ytnormalvektorer för varje rutnätscell.
2. Jämna ut normalvektorfältet med ett filter som ger större vikt åt grannar med liknande ytnormaler och därmed bevarar kanterna.
3. Uppdatera höjderna i höjdmodellen iterativt så att de motsvarar det utjämnade normalfältet.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Lägg till en inbyggd algoritm för Gaussisk rasteroskärpa
Gör det möjligt att tillämpa Gaussisk oskärpa på ett rasterlager

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Lägg till den inbyggda algoritmen total krökning från biblioteket för terränganalys
Algoritmen Total krökning läggs till i Processing. Filtret har funnits i biblioteket för terränganalys i flera år och är nu tillgängligt i gränssnittet via Processing tillsammans med övriga terränganalysfilter.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Visa NODATA och alternativ för att skapa raster som utdata i terränganalysverktygen
Visa alternativen för NODATA i utdata och för skapande av raster i de inbyggda verktygen för rasterbaserad terränganalys (lutning, aspekt, reliefskuggning och ojämnhetsindex).

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Lägg till GDAL Processing-algoritmen Dataset Identification
Den nya algoritmen Data Identification gör det möjligt att automatiskt extrahera metadata med GDAL.<br />Algoritmen kräver GDAL \>= 3.13.0 eftersom den använder de nya möjligheterna i [gdal dataset identify](https://gdal.org/en/stable/programs/gdal_dataset_identify.html).

<img src="images/entries/76dfc1189b899bedaa208692766fc765ccb76175.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS-DE – Anwendergruppe Deutschland e.V.](https://qgis.de/)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Ange rasterformat för utdata från Processing-algoritmer
Funktionen gör det möjligt att ange rasterformat för utdata med GDAL:s konfigurationsflaggor, främst för att framtvinga export till Cloud Optimized GeoTIFF.<br />I tidigare versioner avgjordes utdataformatet av filändelsen. Det fungerar inte för COG eftersom både GDAL:s GTiff- och COG-drivrutiner använder `.tif/.tiff`. Nu går det att ange `-of COG` uttryckligen för att säkerställa COG-export.

Funktionen finansierades av [QGIS-DE – Anwendergruppe Deutschland e.V.](https://qgis.de/)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Visa antalet objekt som passerar genom modellen i modellredigeraren
Den efterlängtade möjligheten att visa hur många objekt som passerar genom modellen har lagts till. Antalet visas på länkarna mellan algoritmerna och gäller bara vektorlager. Visningen kan stängas av med alternativet ”Visa antal objekt” på menyn Visa.<br />Obs! Modellen måste köras minst en gång innan antalet kan visas.

<img src="images/entries/468164c721e2407abaf86e0629d35377741dc2a6.png" class="img-responsive img-rounded" />

Funktionen finansierades av QGIS schweiziska användargrupp

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)
### Funktion: Stöd för max-triangle-edge-length i PDAL-algoritmen Exportera till raster (TIN)
PDAL-algoritmen Exportera till raster (TIN) stöder nu parametern max-triangle-edge-length, så att trianglar vars kantlängd överstiger det angivna tröskelvärdet kan ignoreras.<br />Funktionen kräver PDAL \>= 2.6.0 och wrench \>=1.2.2.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Uppdaterad modellredigerare
QGIS modellredigerare har fått en omfattande uppdatering av hur in- och utdatavärden mellan noder hanteras, vilket ger tydligare visuell återkoppling.<br />Enskilda parametrar för nodkonfiguration visas nu och kopplingarna från verktyg och variabler ansluts till de specifika in- och utdataparametrarna i noderna.<br />Parametervärden färgkodas efter datatyp, både för allmänna typer som heltal och strängar och för komplexa QGIS-typer som vektor- och rasterlager. Det gör det lättare att visuellt följa dataoperationer genom modellen.

<img src="images/entries/92bf8916e1ddc8d0e44b31f130d2029ac93b438f.png" class="img-responsive img-rounded" />

Funktionen finansierades av [Géo2France](https://www.geo2france.fr/portal/public/overview)

Funktionen utvecklades av [Jonathan Lurie](https://github.com/jonathanlurie)
### Funktion: Låt algoritmen Omprojicera lager transformera Z-koordinater
En valfri boolesk parameter har lagts till i algoritmen *Omprojicera lager* för att möjliggöra transformation av Z-koordinater.

<img src="images/entries/b93161af43e09fc6189680f8f8b323b86555d499.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Lägg till en algoritm för att skapa Cloud Optimized GeoTIFF från en katalog
Den nya algoritmen Skapa Cloud Optimized GeoTIFF kan skapa COG-filer från en uppsättning rasterfiler i en angiven mapp och använder GDAL för att konvertera filerna i grupp.

<img src="images/entries/7a822b6086fbf156b8f3528499f78a5d83eb7b29.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Lägg till SFCGAL-algoritmen Approximate Medial Axis i Processing
En ny Processing-algoritm för att approximera en mittaxel har lagts till med stöd av den nyligen integrerade SFCGAL-motorn.<br />Approximate Medial Axis skapar ett förenklat skelett av en form genom att approximera dess mittaxel. Resultatet är en samling tunna, stabila kurvor som följer formens centrala struktur och fångar dess huvudsakliga topologi utan att följa bruset. Algoritmen ignorerar Z-dimensionen och beräknar mittaxeln från geometrins 2D-projektion om den är tredimensionell.

<img src="images/entries/0804299923000a846f55b0b8fb0b50e19e3893d5.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Inställningar för skala och upplösning vid WMS-extraktion
QGIS låter nu algoritmer för rasterextraktion begära WMS-data i en angiven skala så att skalberoende återgivning av symboler och etiketter bevaras i utdatarastret.<br />De förbättrade algoritmerna är `Clip raster by extent` och `Clip raster by mask layer`.<br />När WMS-lager används som källa i dessa algoritmer visas en ny panel med avancerade alternativ:
- **Referensskala**: Skalan som används när WMS-rastret begärs och återges.
- **Tjänstens upplösning**: Upplösningen i dpi som servern använder för att återge WMS-rastret, som standard 96 dpi.<br />Ändringarna möjliggörs av klasserna `QgsProcessingRasterLayerDefinition` och `QgsWmsUtils`.

<img src="images/entries/532bbcaddf65f8d815ecdddd48ed71b067cdb855.png" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Germap](https://opengis.ch)
### Funktion: Lägg till ett utdatalager för dubbletter i algoritmen Ta bort duplicerade geometrier
Funktionen utökar Processing-algoritmen ”Ta bort duplicerade geometrier” så att de identifierade dubbletterna som tas bort kan extraheras och sparas i en separat fil för vidare analys.

<img src="images/entries/85ee1e8469a32c107d2bfc08ec468915399689a7.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funktion: Lägg till algoritmer för att filtrera delar efter längd eller area
De nya algoritmerna ”Ta bort delar efter längd” och ”Ta bort delar efter area” filtrerar bort geometridelar från ett vektorlager genom att jämföra deras längd eller area med en minsta storlek.<br />För flerdelsgeometrier bedöms varje del separat. Om ingen del når miniminivån utelämnas objektet från utdatalagret. För en endelsgeometri utelämnas objektet om dess storlek är mindre än den angivna. Attributen ändras inte.

<img src="images/entries/a3a539941a16aa0765fd05436e4e7228e3864553.png" class="img-responsive img-rounded" />

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Valfritt mål-CRS för algoritmen Package Layers
Om ett mål-CRS anges kan lagren transformeras till detta CRS.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Package Layers – exportera endast objekt som korsar en angiven utbredning
En valfri parameter för `Extent` har lagts till i algoritmen Package Layers. Den gör det möjligt att från alla valda lager exportera enbart objekt som korsar en angiven utbredning. Om inga objekt i ett visst lager korsar utbredningen skapas lagret ändå, tomt i utdatafilen i GeoPackage-format.

<img src="images/entries/33644c3a135003c6e8df79e9eda8878004b6ea28" class="img-responsive img-rounded" />

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Germap](https://github.com/gacarrillor)
### Funktion: Obegränsad storlek på modellduken i modellredigeraren
Tidigare versioner av QGIS modellredigerare hade en fast dukstorlek på 4 000 × 4 000 och nya modeller började i dukens övre vänstra hörn. Det kunde bli besvärligt när element hamnade utanför gränserna. Modellredigeraren hanterar nu rullningsområdet dynamiskt för att förenkla arbetet.

<img src="images/entries/6347778c8c50b9fa330e4985d19b980c2c8b676f.png" class="img-responsive img-rounded" />

Funktionen finansierades av regionen Hauts-de-France

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)
## Program- och projektalternativ
### Funktion: Automatisk förnyelse för OAuth2
QGIS har nu en mekanism för automatisk förnyelse av OAuth2-anslutningar.<br />Cachen rensas regelbundet och när ett lager tas bort från projektet för att stoppa automatisk förnyelse. Det förhindrar att oanvända token förnyas i onödan och utan slut.

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Förbättrat förtroende för inbäddad kod i projekt
QGIS har nu en mekanism för att ange förtroende på projektnivå och därmed tillåta eller neka körning av inbäddad Python-kod i projekt. Den följer [QEP om betrodda projekt och kataloger](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-336-trusted-projects-and-folders.md).<br />Enligt förslaget omfattas följande typer av inbäddad kod:
- makron;
- uttrycksfunktioner;
- åtgärder;
- initieringskod för attributformulär

Användaren kan därmed styra kodkörningen mer detaljerat för varje projekt. QGIS visar en dialogruta för projektförtroende med allmän information om vilka funktioner som kan tillåtas och möjlighet att förhandsgranska koden. <br />Globala inställningar kan användas för att tillåta eller neka körning av funktioner på projekt- och sökvägsnivå.

<img src="images/entries/8325ef4b8268626c5af3c9699370dbeb6faedcd4.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Höjdprofilhanterare
QGIS kopplar nu programmets hantering av höjdprofiler till en ny höjdprofilhanterare på projektnivå. Höjdprofiler som lagras i projektet kan öppnas igen när projektet öppnas, och ändringar av profilen sparas i projektet.<br />En ny dialogruta för höjdprofilhanteraren kan också visa, byta namn på och ta bort höjdprofiler i projektet.

Funktionen finansierades av [Erftverband](https://www.erftverband.eu/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Stöd för översättning av projekt- och lagermetadata
QGIS system för projektöversättning stöder nu översättning av vissa viktiga metadatafält för projekt och lager. Därmed kan projektöversättningen använda relevanta metadatavärden för layoutelement som etiketter och kartduksdekorationer.<br />*Detta finansieras genom ett pågående arbete med stöd för lokaliserade och översatta projekt i QField*

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Projektinställning för att aktivera enbart maptip i HTML-svar från GetFeatureInfo
En ny projektinställning för QGIS Server aktiverar läget där HTML-svar från GetFeatureInfo bara innehåller maptip.<br />[Det gör att QGIS Server kan använda WMS-leverantörsparametern](https://docs.qgis.org/3.40/en/docs/server_manual/services/wms.html#with-maptip) `WITH_MAPTIP=HTML_FI_ONLY_MAPTIP` och enbart använda maptip i HTML-svaret från GetFeatureInfo.

<img src="images/entries/5cefab81d09c5bf0e1b757238d74940a2c9d9c55" class="img-responsive img-rounded" />

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
## Profildiagram
### Funktion: Lägg till alternativ för att synkronisera höjdprofillager med projektlager
Det nya alternativet finns i höjdprofilens inställningsmeny som ”Synkronisera lager med projektet”. Det är avmarkerat som standard. När det är markerat motsvarar höjdprofilens lager alltid huvudkartdukens lagerstruktur i projektet, inklusive grupper och lagerordning.<br />Grupper kan inte skapas i höjdprofilen. Alla ändringar av huvudprojektets lagerträd återspeglas omedelbart i höjdprofilens lagerstruktur.

Funktionen finansierades av [Lutra](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [North Road](https://north-road.com/)
### Funktion: Återge punktmoln som en sammanhängande höjdlinje
QGIS profildiagram kan nu visa höjdprofilen för ett punktmolnslager som en sammanhängande höjdlinje i stället för enskilda punkter. Då kan punktmoln återges på liknande sätt som vektor- eller rasterlager. Användaren kan justera toleransen för att förbättra resultatet när för få punkter finns i vyn, utan att triangulera hela lagret

<img src="images/entries/ab52589956629cc34cb09bef22e63478a65a96bf.png" class="img-responsive img-rounded" />

Funktionen finansierades av [Danish Agency for Climate Data](https://www.klimadatastyrelsen.dk/)

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funktion: Visa förhållandet mellan avstånds- och höjdskala i profilens inställningsmeny
En ny komponent visar det aktuella förhållandet mellan avstånds- och höjdskalan i höjdprofildiagram och låter användaren ange ett visst förhållande. Om alternativet ”Lås” är aktiverat för diagrammet används detta förhållande i stället för standardförhållandet 1:1 vid zoomning och navigering.

<img src="images/entries/a4300b20ef89e4ad71f70a114af7438e4eff9cfb" class="img-responsive img-rounded" />

Funktionen finansierades av [Erftverband](https://www.erftverband.eu/)

Funktionen utvecklades av [North Road](https://north-road.com/)
## Bläddraren
### Funktion: Flytta flera databastabeller till ett annat schema
Flera tabeller kan nu flyttas till det angivna schemat samtidigt.

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Tabellkommentarer i webbläsarens databaser
QGIS webbläsare har nu ett alternativ för att direkt redigera ”Tabellkommentar” för databaser som stöder funktionen.

<img src="images/entries/84b05ee5021e434fc16c6bc60bb1695584de7ecb.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Lägg till skapande och borttagning av rumsliga index på menyn Hantera i webbläsaren
Nya alternativ i snabbmenyn gör det möjligt att **skapa** eller **ta bort** rumsliga index hos dataleverantörer som stöder det.

<img src="images/entries/797d36c2dd01a3e0120c3835d360861033d5b516.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Dataleverantörer
### Funktion: Lägg till stöd för GML som objektformat i OAPIF
Källkonfigurationen för OGC API for Features stöder nu GML som utdataformat. Användaren kan välja det i kombinationsrutan i dialogrutan ”Ändra WFS-anslutning” om servern erbjuder det som objektformat.<br />Flera fall stöds:
- Källor kan nås med eller utan ett tillgängligt XML-schema via en rel=describedby-länk. Precis som för WFS kan schemat granskas med QGIS enkla schematolk eller GDAL GMLAS beroende på valt ”Objektläge”
- Objekt kan hämtas med eller utan en länk för bulknedladdning som tillhandahålls via rel=enclosure.

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Låt OAPIF-användare välja ett annat hämtningsformat än GeoJSON
Objekttjänster från OGC API for Features-källor som följer parametern `outputFormat` i anslutnings-URI:er bör stödja fler utdataformat för hämtning av objekt, exempelvis FlatGeoBuf och GeoJSON. Användaren kan då välja andra format än GeoJSON från källor som stöder dem, för bättre prestanda, kompatibilitet eller utbyggbarhet.<br />I dialogrutan för tjänsteanslutningar kan användaren välja önskat utdataformat i en ny kombinationsruta. En ny global inställning för ”lastFeatureFormatEncoding” gör det också möjligt att använda det tidigare angivna värdet som standard för nya anslutningar.

<img src="images/entries/3f0add13c921416314030ca3f9ff12118dd288b2.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS-DE – Anwendergruppe Deutschland e.V.](https://qgis.de/)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
### Funktion: Tillåt uppdatering och borttagning av fältdomäner i GPKG
Nya menyalternativ gör det möjligt att uppdatera och ta bort fältdomäner i GPKG-datakällor. Kräver GDAL \>= 3.12

<img src="images/entries/3e5c8b252b192ecd9022ac7a0a638307c46bc52f.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Spara och importera QGIS-projekt till PostgreSQL via webbläsaren
QGIS stöder nu direkt sparande av det aktuella projektet i en PostgreSQL-databas och import av QGIS-projekt från en katalog till databasen.<br />Två nya menyalternativ har lagts till för PostgreSQL-anslutningar:
- Det ena sparar det öppna QGIS-projektet direkt i schemat.
- Det andra gör det möjligt att importera flera QGIS-projekt till schemat. Projektnamnen kontrolleras för namnkonflikter. Om namnet redan finns i schemat läggs ett automatiskt numrerat suffix till, exempelvis `_1`, `_2`.

<img src="images/entries/b139e1711b8d62c9064db1df0e8bce5b242cea96.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Lägg till information om lageregenskaper för PostgreSQL-leverantören
QGIS visar nu ytterligare information under **Lageregenskaper** för PostgreSQL-lager, bland annat:
- Användarens behörigheter för tabellen
- Uppskattat antal rader
- Information om rumsliga index

<img src="images/entries/37e33067b2665adbfd5202b1825df30a71b1ce37.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Lägg till autentiseringsmetod för Planetary Computer
En ny autentiseringsmetod finns för Microsoft Planetary Computers STAC-katalog. Planetary Computer kräver SAS-signeringstoken för åtkomst till de flesta resurser. Stöd för detta fanns i den äldre STAC-insticksmodulen men saknades i kärnans STAC-implementation.<br />Den nya metoden har två lägen:
- Det ena är för den öppna versionen av Planetary Computer och SAS-signerar resurserna
- Det andra är för Planetary Computer Pro GeoCatalogs, där resurserna SAS-signeras och OAuth2-autentisering också krävs.<br />Den nya autentiseringsmetoden kan användas med STAC-anslutningar eller direkt för enskilda GDAL- eller punktmolnslager med datakällor på Planetary Computer. När ett lager läggs till från en STAC-katalog eller direkt via datakällhanteraren läggs `authcfg` till i dess URI så att QGIS använder konfigurationen för nätverksbegäranden. Kodning och avkodning av authcfg har också lagts till för punktmolnslager.

<img src="images/entries/0ed79ce1c54933c720853f364cdd505ea4292261.png" class="img-responsive img-rounded" />

Funktionen finansierades av Microsoft

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Funktion: Versionshantering av QGIS-projekt i PostgreSQL
För QGIS-projekt som lagras direkt i PostgreSQL kan automatisk versionshantering aktiveras. Användaren kan då spara, läsa in, redigera och återställa äldre kopior av projektet. Processen hanteras huvudsakligen av en funktion och en utlösare i PostgreSQL-databasen. Flera nya menyalternativ och dialogrutor ger användaren detaljerad kontroll över versionshanteringen.

<img src="images/entries/e6362175a8d1662e590efecd2b1e48f62ec79c51.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Spara tillgängliga anslutningar och standardbildformat
Lagrar det föredragna formatet för en WMS-anslutning i inställningarna.

Kan identifiera de format som servern faktiskt erbjuder och lagra dem i inställningarna för senare användning.

<img src="images/entries/9736fdc6bcb34c3bbdf6d85cf3d9eaa567176313.png" class="img-responsive img-rounded" />

Funktionen finansierades av [QGIS-DE – Anwendergruppe Deutschland e.V.](https://qgis.de/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Funktion: Försök läsa in ogiltiga projektlager igen
I QGIS Server går det att ignorera ogiltiga lager. Lager som bedömts som ogiltiga kan dock bli tillgängliga senare, exempelvis om en nätverkstjänst som slutat fungera återhämtar sig. <br />QGIS Server har därför en ny inställning, `QGIS_SERVER_RETRY_BAD_LAYERS`. Om den är true kontrollerar servern vid varje begäran om de ogiltiga lagren åter är tillgängliga. Ett tillgängligt lager markeras som giltigt och används av servern.

Funktionen finansierades av Stadtwerke München (SWM)

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Implementera GetFeatureInfo för nätlager
QGIS Server svarar nu på GetFeatureInfo-begäranden för nätlager.

<img src="images/entries/fd8d94bd934381d9c5670b78bba29159ddcfcf93.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Jorge Gustavo Rocha](https://github.com/jgrocha)
### Funktion: Konfigurera URL-rotens sökväg för OAPIF
OAPIF-tjänstens rotsökväg kan nu konfigureras med en ny serverinställning<br />QGIS_SERVER_API_WFS3_ROOT_PATH

Ändra standardvärdet från ”/wfs3” till ”/ogcapi”.

Funktionen finansierades av [QGIS-DE – Anwendergruppe Deutschland e.V.](https://qgis.de/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Programmerbarhet
### Funktion: Lägg till stöd för area3D i QgsGeometry
Klassen QgsGeometry har utökats med `area3D`, geometrins tredimensionella yta.
- För Point och LineString är värdet alltid 0.
- För Polygon är värdet den tredimensionella arean av ytterringen minus den tredimensionella arean av innerringarna.
- För Polyhedral och TIN är det summan av de tredimensionella areorna för alla dess ytdelar.
- För GeometryCollection är det summan av de tredimensionella areorna för alla dess geometrier.

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Stöd för 3D-punkter i metoden pointsAreCollinear i QgsGeometryUtils
Tidigare fungerade `QgsGeometryUtilsBase::pointsAreCollinear` bara för 2D-punkter. Metoden stöder nu både 2D- och 3D-punkter och anropar motsvarande funktion i `QgsGeometryUtilsBase`. Den nya metoden `QgsGeometryUtilsBase::points3DAreCollinear` fungerar för 3D-punkter.

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
### Funktion: Implementera QgsVectorLayer.as_geopandas()
PyQGIS-API:t har nu en metod för att direkt konvertera QgsVectorLayer-objekt till GeoPandas-dataramar, inklusive attributen. Det kräver biblioteket GeoPandas i QGIS-miljön.

<img src="images/entries/cf6f4588f8da7d899a519e10117847b68fcbe292.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Till Frankenbach](https://github.com/merydian)
### Funktion: Gör 3D-kartverktyg tillgängliga i PyQGIS-API:t
Användaren kan nu skapa egna kartverktyg för att interagera med 3D-kartduken med basklassen `Qgs3DMapTool`.

Funktionen finansierades av [SIGNON Deutschland GmbH](https://signon-group.com/en)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Gör 3D-kartdukens tvärsnittsläge tillgängligt i PyQGIS-API:t
Funktionen *Tvärsnittsverktyg* i 3D är nu tillgänglig i PyQGIS-API:t. Med Python och kartkoordinaterna i en 3D-vy går det enkelt att skapa och tillämpa de fyra klippningsplanen i vyn.

Funktionen finansierades av [SIGNON Deutschland GmbH](https://signon-group.com/en)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Omstrukturera funktionerna för strålkastning och gör dem tillgängliga i PyQGIS-API:t
Den duplicerade klassen `Ray3D` har tagits bort till förmån för `QgsRay3D`, som har fått de metoder som saknades. Genom att göra `Qgs3DMapCanvas::castRay()` tillgänglig i PyQGIS-API:t kan Python-insticksmoduler kasta strålar i 3D-kartdukar och hantera träffarna.

Funktionen finansierades av [SIGNON Deutschland GmbH](https://signon-group.com/en)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: TemplatedLineSymbolLayer för stöd för tomma områden
QGIS API har utökats för att stödja åtgärder för tomma områden enligt [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345).

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Portera algoritmen Hub distance till C++
Processing-algoritmen Hub distance har porterats från Python till C++.<br />Den ersätter algoritmerna Distance to nearest hub (points) och Distance to nearest hub (line to hub) genom att erbjuda deras två utdata som valfria alternativ. De ursprungliga algoritmerna har markerats som föråldrade.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Stöd för biblioteket SFCGAL
Inbyggt stöd för SFCGAL, ett bibliotek för avancerade geometriska beräkningar, har lagts till i QGIS enligt [QEP \#340](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/340).<br />Funktionen lägger till två huvudsakliga klasser i QGIS API:
- QgsSfcgalEngine: Gör SFCGAL:s C-API tillgängligt för QGIS. Lägger också till minnes- och felhantering.
- QgsSfcgalGeometry: Behåller en referens till SFCGAL:s geometrirepresentation för att minska antalet geometrikonverteringar mellan QGIS och SFCGAL.<br />Utvecklat med stöd från:
- CEA/DAM
- CP4SC/France Relance/Europeiska unionen
- Stadt Frankfurt am Main
- Oslandia
- OPENGIS.ch

Funktionen finansierades av [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funktionen utvecklades av [Benoit D.-M. – Oslandia](https://github.com/benoitdm-oslandia)
## Viktiga rättelser
### Funktion: Felrättningar av Alessandro Pasotti (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server återger inte VRT i WMS-begäranden | [\#64733](https://github.com/qgis/QGIS/issues/64733) | Inget fel: Lokalt problem med miljöinställningen |  |
| QGIS Server ignorerar MAP-åsidosättning när QGIS_PROJECT_FILE är angiven | [\#64723](https://github.com/qgis/QGIS/issues/64723) | Åtgärdas inte (inget fel) |  |
| Server: Webbappen för landningssidan fungerar bara om den byggts med stöd för Python-insticksmoduler på servern | [\#64556](https://github.com/qgis/QGIS/issues/64556) | [PR \#64763](https://github.com/qgis/QGIS/pull/64763) | Nej |
| Rasterkalkylatorn misslyckas när OpenCL-acceleration är aktiverad | [\#64574](https://github.com/qgis/QGIS/issues/64574) | [PR \#64779](https://github.com/qgis/QGIS/pull/64779) | Nej |
| Singleband Gray Shader bör skapa 32-bitarsvärden i stället för enbart 16-bitarsvärden | [\#64560](https://github.com/qgis/QGIS/issues/64560) | Åtgärdas inte (inget fel) |  |
| Den virtuella rasterleverantören läcker minne som inte frigörs förrän QGIS stängs | [\#64559](https://github.com/qgis/QGIS/issues/64559) | [PR \#64785](https://github.com/qgis/QGIS/pull/64785) | Återstår |
| \[gdal\] Behandla maskband som vanliga alfakanaler | [\#64642](https://github.com/qgis/QGIS/issues/64642) | [PR \#64795](https://github.com/qgis/QGIS/pull/64795) |  |
| Rasterattributtabellen för S-102 visas felaktigt | [\#64797](https://github.com/qgis/QGIS/issues/64797) | [PR \#64811](https://github.com/qgis/QGIS/pull/64811) | Återstår |
| Datadefinierade egenskaper för pilsymbollager använder inte standardvärden vid NULL |  | [PR \#64680](https://github.com/qgis/QGIS/pull/64680), [PR \#64828](https://github.com/qgis/QGIS/pull/64828) |  |
| ”Återanvänd senast angivet värde” tillämpas inte vid användning av PyQGIS | [\#64655](https://github.com/qgis/QGIS/issues/64655) | Åtgärdas inte (inget fel) |  |
| SpatiaLite-leverantören returnerar fel schema för vyer och cachar kolumner från underliggande sammanfogade tabeller i stället för vyns definition | [\#64742](https://github.com/qgis/QGIS/issues/64742) | [PR \#64902](https://github.com/qgis/QGIS/pull/64902) | Återstår |
| Den uppdaterade kartduken ger inkonsekventa minimi- och maximivärden samt färgintervall för ett lokalt raster jämfört med samma raster i PostgreSQL | [\#64917](https://github.com/qgis/QGIS/issues/64917) | [PR \#64953](https://github.com/qgis/QGIS/pull/64953) | [PR \#64998](https://github.com/qgis/QGIS/pull/64998) |
| Banden rensas när skapandet av attributtabellen misslyckas, vilket orsakar återgivningsproblem och krascher | [\#65040](https://github.com/qgis/QGIS/issues/65040) | [PR \#65052](https://github.com/qgis/QGIS/pull/65052) |  |
| \[ogr\]\[gpkg\] Åtgärda fel radantal vid attributfiltrering | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#65097](https://github.com/qgis/QGIS/pull/65097) | Nej |
| \[ogr\] Lägg till OGR_L_GetAttributeFilter | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#14005](https://github.com/OSGeo/gdal/pull/14005) | Ej tillämpligt |
| Vid visning av GDAL-raster med skal- och förskjutningsvärden för band skapas mycket stora histogram i rastret | [\#59461](https://github.com/qgis/QGIS/issues/59461) | [PR \#63294](https://github.com/qgis/QGIS/pull/63294) |  |
| Återgivning av PostGIS-raster ignorerar inställningen för NoData-värde under Transparens | [\#63171](https://github.com/qgis/QGIS/issues/63171) | [PR \#63258](https://github.com/qgis/QGIS/pull/63258) | Ja |
| Lägg till fler QStringLiteral-poster i SQLite-verktygen | [\#50553](https://github.com/qgis/QGIS/issues/50553) | [PR \#63105](https://github.com/qgis/QGIS/pull/63105) |  |
| ”Fixed Interval” och ”Pretty Breaks” för graderad återgivning fungerar inte när alla fältvärden är lika | [\#63277](https://github.com/qgis/QGIS/issues/63277) | [PR \#63298](https://github.com/qgis/QGIS/pull/63298) |  |
| Verktyget Identifiera objekt ignorerar inställningen för NoData-värde under Transparens för PostGIS-raster | [\#63133](https://github.com/qgis/QGIS/issues/63133) | [PR \#63321](https://github.com/qgis/QGIS/pull/63321) |  |
| Visa en varning vid försök att ändra ett skrivskyddat lager med fältkalkylatorn | [\#63111](https://github.com/qgis/QGIS/issues/63111) | [PR \#63337](https://github.com/qgis/QGIS/pull/63337) |  |
| QGIS Server listar inte ett lager i WMS GetCapabilities om en datumtransformation används | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Kan återigen inte återskapas |  |
| QGIS Server: Undantaget ”Layer(s) not valid” vid flera projekt som använder samma WMS-lager | [\#62608](https://github.com/qgis/QGIS/issues/62608) | Kan inte återskapa felet |  |
| Justering av kumulativa minimi- och maximigränser för raster i stilpanelen | [\#63075](https://github.com/qgis/QGIS/issues/63075) | Kan inte återskapas (återkoppling) |  |
| Inställningen att uppdatera lagret med ett visst intervall har ingen effekt efter att projektet lästs in | [\#63007](https://github.com/qgis/QGIS/issues/63007) | [PR \#63389](https://github.com/qgis/QGIS/pull/63389) |  |
| Webbläsaren visar inte CurvePolygons i LTR eller senaste versionen |  | [PR \#63404](https://github.com/qgis/QGIS/pull/63404) |  |
| När en stilkategori kopieras och klistras in i flera lager samtidigt tas inställningarna för övriga stilkategorier bort | [\#63167](https://github.com/qgis/QGIS/issues/63167) | [PR \#63408](https://github.com/qgis/QGIS/pull/63408) |  |
| Komponenten Värderelation gör för många anrop till PostGIS-databasen | [\#63410](https://github.com/qgis/QGIS/issues/63410) | [PR \#63418](https://github.com/qgis/QGIS/pull/63418) |  |
| När ett vektorlager från en nätverksfil läggs till görs många serveranrop för samma data | [\#63407](https://github.com/qgis/QGIS/issues/63407) | Kan inte återskapas (återkoppling) |  |
| SLD-export ger fel med uttrycksbaserade etiketter | [\#63402](https://github.com/qgis/QGIS/issues/63402) | [PR \#63419](https://github.com/qgis/QGIS/pull/63419) |  |
| Selektiv inklistring av stil ändrar inte inställningen ”Infoga automatiskt i utskriftslayoutens teckenförklaring” för rasterlager | [\#63346](https://github.com/qgis/QGIS/issues/63346) | [PR \#63430](https://github.com/qgis/QGIS/pull/63430) |  |
| Värderelation med current_value() uppdateras inte när ändringar görs utanför attributformuläret | [\#63448](https://github.com/qgis/QGIS/issues/63448) | [PR \#63468](https://github.com/qgis/QGIS/pull/63468) |  |
| @current_feature kontra @feature | [\#63488](https://github.com/qgis/QGIS/issues/63488) | Inget kodfel (kanske dokumentationen) |  |
| QGIS Desktop följer inte lagerordningen i GetCapabilities för externa WMS-tjänster | [\#62918](https://github.com/qgis/QGIS/issues/62918) | [PR \#63492](https://github.com/qgis/QGIS/pull/63492) |  |
| ”Delmängdsfilter” från dialogrutan ”Kör SQL” tillämpas inte | [\#62542](https://github.com/qgis/QGIS/issues/62542) | [PR \#63605](https://github.com/qgis/QGIS/pull/63605) |  |
| SQL-redigeraren tillåter ångring efter rensning | [E-posttråd](https://lists.osgeo.org/pipermail/qgis-developer/2025-October/067839.html) | [PR \#63621](https://github.com/qgis/QGIS/pull/63621) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Skräpsamling i QGIS/GDAL orsakar segmenteringsfel | [\#58724](https://github.com/qgis/QGIS/issues/58724) | [PR \#64766](https://github.com/qgis/QGIS/pull/64766) | Nej |
| NetCDF med EPSG:3416 är feljusterat i senaste QGIS LTR | [\#64873](https://github.com/qgis/QGIS/issues/64873) | [PR \#13886](https://github.com/OSGeo/gdal/pull/13886) | Ej tillämpligt |
| Fel i QgsVectorFileWriter när namnet på FID-fältet anges | [\#63320](https://github.com/qgis/QGIS/issues/63320) | [PR \#64878](https://github.com/qgis/QGIS/pull/64878) | [PR \#64903](https://github.com/qgis/QGIS/pull/64903) |
| QgsVectorFileWriter: Åtgärda skrivning av NurbsCurve till OGR genom att konvertera till LineString | Ej rapporterat | [PR \#64906](https://github.com/qgis/QGIS/pull/64906) | Ej tillämpligt |
| Byggproblem på NixOS | [\#64937](https://github.com/qgis/QGIS/issues/64937) | Ogiltigt |  |
| Float16-raster återges felaktigt | [\#64923](https://github.com/qgis/QGIS/issues/64923) | [PR \#64990](https://github.com/qgis/QGIS/pull/64990) | [PR \#65024](https://github.com/qgis/QGIS/pull/65024) |
| Bygger master i pkgsrc, det mesta fungerar! | [E-posttråd](https://lists.osgeo.org/pipermail/qgis-developer/2026-February/068072.html) | Inget fel |  |
| Raster med GCP och översiktslager återges fel vid utzoomning | [\#65011](https://github.com/qgis/QGIS/issues/65011) | [PR \#13968](https://github.com/OSGeo/gdal/pull/13968) | Ej tillämpligt |
| Mycket försämrad prestanda med VRT i versioner \> 3.40.6 | [\#63293](https://github.com/qgis/QGIS/issues/63293) | [PR \#13116](https://github.com/OSGeo/gdal/pull/13116) | Ej tillämpligt (rättning i GDAL) |
| Problem vid inläsning av Shape-fil | [\#63787](https://github.com/qgis/QGIS/issues/63787) | [PR \#4599](https://github.com/OSGeo/PROJ/pull/4599) | Ej tillämpligt (rättning i PROJ) |
| Problem med USE_PRECOMPILED_HEADERS | [E-posttråd](https://lists.osgeo.org/pipermail/qgis-developer/2025-November/067871.html) | [PR \#63794](https://github.com/qgis/QGIS/pull/63794) | [PR \#63811](https://github.com/qgis/QGIS/pull/63811) |
| Krasch vid försök att öppna en Shape-fil | [\#63826](https://github.com/qgis/QGIS/issues/63826) | [PR \#13350](https://github.com/OSGeo/gdal/pull/13350) | Ej tillämpligt (rättning i GDAL) |
| Ersätt alla återstående anrop till connect(,SIGNAL,,SLOT) i src/ | Ej rapporterat | [PR \#63832](https://github.com/qgis/QGIS/pull/63832) | Ej tillämpligt |
| Krasch med ogiltig WMS-/WMTS-källa | [\#62372](https://github.com/qgis/QGIS/issues/62372) | [PR \#63833](https://github.com/qgis/QGIS/pull/63833) | [PR \#64016](https://github.com/qgis/QGIS/pull/64016) |
| JSON-kolumn från GeoPackage läses inte in korrekt | [\#62377](https://github.com/qgis/QGIS/issues/62377) | Går inte längre att återskapa, troligen åtgärdat |  |
| Åtgärda byggvarningar i Fedora | Ej rapporterat | [PR \#63910](https://github.com/qgis/QGIS/pull/63910) | Ej tillämpligt |
| Åtgärda varningarna missingOverride och functionConst från cppcheck | Ej rapporterat | [PR \#63913](https://github.com/qgis/QGIS/pull/63913) | Ej tillämpligt |
| \[CI\] Portera OGC-tester till ubuntu:25.10 Qt6 | Ej rapporterat | [PR \#64135](https://github.com/qgis/QGIS/pull/64135) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| pyqt5_to_pyqt6.py: Vissa kända inkompatibiliteter ger inte en felaktig avslutningskod | [\#62559](https://github.com/qgis/QGIS/issues/62559) | [PR \#63526](https://github.com/qgis/QGIS/pull/63526) | Nej |
| \[PyQt5_to_PyQt6\] Åtgärda alla importer från Qt-modulen | Ej rapporterat | [PR \#63565](https://github.com/qgis/QGIS/pull/63565) |  |
| QgsLayoutExporter.exportToPdf() returnerar olika typer av värden beroende på om en iterator anges | [\#62501](https://github.com/qgis/QGIS/issues/62501) | Åtgärdas inte? |  |
| Trasiga teman i geospatial PDF | [\#62014](https://github.com/qgis/QGIS/issues/62014) | [PR \#63580](https://github.com/qgis/QGIS/pull/63580) | Återstår |
| pyqt5_to_pyqt6.py skapar felaktig syntax för importer | [\#64185](https://github.com/qgis/QGIS/issues/64185) | [PR \#64926](https://github.com/qgis/QGIS/pull/64926) | [PR \#64941](https://github.com/qgis/QGIS/pull/64941) |
| pyqt5_to_pyqt6.py fångar inte upp ”from PyQt5 import QtWidgets” med mera | [\#63711](https://github.com/qgis/QGIS/issues/63711) | [PR \#64930](https://github.com/qgis/QGIS/pull/64930) | [PR \#64939](https://github.com/qgis/QGIS/pull/64939) |
| Funktionen ”Session Role” tillämpas inte på inlästa lager | [\#62930](https://github.com/qgis/QGIS/issues/62930) | Redan åtgärdat |  |
| Sessionsrollen fungerar inte när tabeller och scheman skapas | [\#63866](https://github.com/qgis/QGIS/issues/63866) | Kunde inte återskapa felet |  |
| Export av layout till GeoPDF: Fel lagerordning när en ”PDF Group” har angetts | [\#63475](https://github.com/qgis/QGIS/issues/63475) | [PR \#64983](https://github.com/qgis/QGIS/pull/64983) | Återstår |
| pyqt5_to_pyqt6.py: Vissa förslag hänvisar till fel klass | [\#64462](https://github.com/qgis/QGIS/issues/64462) | [PR \#64989](https://github.com/qgis/QGIS/pull/64989) | Återstår |
| \[GeoPdfExport\] Undvik att karttemat påverkar element utan karttema | Rapporterat direkt utan ärende | [PR \#65008](https://github.com/qgis/QGIS/pull/65008) | [PR \#65108](https://github.com/qgis/QGIS/pull/65108) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Denis Rouzaud (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Attributtabellen är inställd på dockningsbart och icke-modalt läge och kraschar flera gånger | [\#62416](https://github.com/qgis/QGIS/issues/62416) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) |
| \- | \- | [PR \#65055](https://github.com/qgis/QGIS/pull/65055) | ? |
| Med sammansatta främmande nycklar konfigureras alla komponenter som standard | [\#32048](https://github.com/qgis/QGIS/issues/32048) | [PR \#65059](https://github.com/qgis/QGIS/pull/65059) | Nej |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Denis Rouzaud (OPENGIS)](https://opengis.ch/)
### Funktion: Felrättningar av Germán Carrillo (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Projektfunktioner i redigeraren: Spara sparar egentligen inte ...? | [\#62752](https://github.com/qgis/QGIS/issues/62752) | [PR \#63425](https://github.com/qgis/QGIS/pull/63425) |  |
| Diagramegenskaper som rör variabler och uttryck sparas inte | [\#62936](https://github.com/qgis/QGIS/issues/62936) | [PR \#63479](https://github.com/qgis/QGIS/pull/63479) |  |
| Krasch i lagerstilspanelen när ett projekt stängs medan assistenten för datadefinierade egenskaper är öppen | Ej rapporterat | [PR \#63549](https://github.com/qgis/QGIS/pull/63549) |  |
| QGIS kraschar när en utskriftslayout öppnas | [\#64218](https://github.com/qgis/QGIS/issues/64218) | [PR \#64813](https://github.com/qgis/QGIS/pull/64813) | Ej tillämpligt |
| Åtgärda initiering av anpassade noder för anpassade höjdprofiler | [\#65058](https://github.com/qgis/QGIS/issues/65058) | [PR \#64762](https://github.com/qgis/QGIS/pull/64762) | Ej tillämpligt |
| Diagram: Histogram med enbart negativa värden ritas inte | [\#63980](https://github.com/qgis/QGIS/issues/63980) | [PR \#64992](https://github.com/qgis/QGIS/pull/64992) | [PR \#65211](https://github.com/qgis/QGIS/pull/65211) |
| Attributformuläret ser olika ut beroende på om det öppnas via gränssnittet eller PyQGIS | [\#65010](https://github.com/qgis/QGIS/issues/65010) | Inget fel |  |
| Lager som lagts till via en .qlr-fil kan inte läggas till i en öppen höjdprofilvy | [\#58533](https://github.com/qgis/QGIS/issues/58533) | Redan åtgärdat |  |
| Gruppens titel uppdateras inte i .qgs | [\#65085](https://github.com/qgis/QGIS/issues/65085) | Ogiltig felrapport, problemet gäller en insticksmodul |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Funktion: Felrättningar av Till Frankenbach (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Tabbning till början av ett datum-/tidsfält med anpassat format i attributformuläret fungerar inte | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |
| Insticksmodulshanteraren visar ändringsloggen för den aktuella versionen även för insticksmoduler som kan uppgraderas | [\#64792](https://github.com/qgis/QGIS/issues/64792) | Återstår att ange |  |
| QGIS begär inte standardstilen för ett WMS-lager när det ingår i en grupp eller behållare | [\#63754](https://github.com/qgis/QGIS/issues/63754) | [PR \#65081](https://github.com/qgis/QGIS/pull/65081) |  |
| Flera problem med ett tidsberoende WMS-lager (bara en bild visas med tidsstyrenheten) I | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64925](https://github.com/qgis/QGIS/pull/64925) |  |
| Flera problem med ett tidsberoende WMS-lager (bara en bild visas med tidsstyrenheten) II | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64863](https://github.com/qgis/QGIS/pull/64863) |  |
| \[mvt\] WMS-rasterkällor fungerar inte | [\#61040](https://github.com/qgis/QGIS/issues/61040) | [PR \#65087](https://github.com/qgis/QGIS/pull/65087) |  |
| Lägg till enhetstester för funktionen unzip i pyplugin-installationsprogrammet | Begärt i [PR \#65051](https://github.com/qgis/QGIS/pull/65051) | [PR \#65119](https://github.com/qgis/QGIS/pull/65119) |  |
| Åtgärda valet av temporal resourceURL för WMTS-T-lager | [\#54043](https://github.com/qgis/QGIS/issues/54043) | [PR \#65190](https://github.com/qgis/QGIS/pull/65190) |  |
| Välj det första avsnittet vid fokus i QgsDateTimeEdit | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Till Frankenbach (OPENGIS)](https://opengis.ch/)
### Funktion: Felrättningar av Stefanos Natsis (LutraConsulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Funktionen ”Identify” i en underklass till QgsMapToolIdentify kraschar | [\#61372](https://github.com/qgis/QGIS/issues/61372) |  |  |
| VPC: Punktmolnet visas inte eller visas mycket sent i Vue2D | [\#59793](https://github.com/qgis/QGIS/issues/59793) |  |  |
| SSL-fel i curl | [\#33](https://github.com/PDAL/wrench/issues/33) |  |  |
| VPC: Fel när virtuellt punktmoln skapas från HTTPS-/URI-källor | [\#59802](https://github.com/qgis/QGIS/issues/59802) | [PR \#66](https://github.com/PDAL/wrench/pull/66) |  |
| LAS-/LAZ-fil utan CRS kan inte läsas in | [\#50438](https://github.com/qgis/QGIS/issues/50438) |  |  |
| PDAL hindrar LAS/LAZ 1.4 från att öppnas om global_encoding är satt till 1 | [\#51862](https://github.com/qgis/QGIS/issues/51862) |  |  |
| Åtgärda kortkommandon i 3D-vyn | Ej rapporterat | [PR \#63523](https://github.com/qgis/QGIS/pull/63523) |  |
| Åtgärda zoomning med höger musknapp i 3D-vyer | Ej rapporterat | [PR \#63537](https://github.com/qgis/QGIS/pull/63537) |  |
| Åtgärda punktljus i 3D | Ej rapporterat | [PR \#63525](https://github.com/qgis/QGIS/pull/63525) |  |
| 3D-kartvyn uppdateras inte när lagerfilter ändras | [\#62925](https://github.com/qgis/QGIS/issues/62925) | [PR \#63477](https://github.com/qgis/QGIS/pull/63477) | [PR \#63511](https://github.com/qgis/QGIS/pull/63511) |
| Åtgärda 2D-återgivning av fjärrlagrade COPC-filer i virtuella punktmoln | [kommentar](https://github.com/qgis/QGIS/issues/59793#issuecomment-3351352812) | [PR \#63471](https://github.com/qgis/QGIS/pull/63471) |  |
| 3D Tiles i 3D-vyn: Laddar två plattor | [\#63340](https://github.com/qgis/QGIS/issues/63340) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| 3.44.1 låser sig efter export av 256 bilder från en 3D-animation | [\#62959](https://github.com/qgis/QGIS/issues/62959) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Uppdatera untwine till 1.5.1 |  | [PR \#63543](https://github.com/qgis/QGIS/pull/63543) |  |
| Uppdatera pdal_wrench från uppströmsprojektet till 1.2.2 |  | [PR \#63544](https://github.com/qgis/QGIS/pull/63544) |  |
| Uppdatera MDAL från uppströmsprojektet till 1.3.2 |  | [PR \#63546](https://github.com/qgis/QGIS/pull/63546) |  |
| \[3D\] Undvik att fästa vertex vid det faktiska NoData-värdet | Ej rapporterat | [PR \#64845](https://github.com/qgis/QGIS/pull/64845) |  |
| Data skadas vid användning av ”Dela objekt” på en LineStringZ i GeoJSON | [\#63581](https://github.com/qgis/QGIS/issues/63581) | [PR \#64986](https://github.com/qgis/QGIS/pull/64986) | Väntar |
| Ändring av stilen för ett VPC-lager återställer den tidigare stilen | [\#59419](https://github.com/qgis/QGIS/issues/59419) | [PR \#64988](https://github.com/qgis/QGIS/pull/64988) | [PR \#65020](https://github.com/qgis/QGIS/pull/65020) |
| Åtgärda sip_include.sh efter borttagningen av pyqt5 | Ej rapporterat | [PR \#64974](https://github.com/qgis/QGIS/pull/64974) | Ej tillämpligt |
| Låt utbredningskomponenten behålla hela precisionen för den valda utbredningen | Ej rapporterat | [PR \#64919](https://github.com/qgis/QGIS/pull/64919) |  |
| Åtgärda oändlig generering av terrängnivåer | Ej rapporterat | [PR \#64875](https://github.com/qgis/QGIS/pull/64875) |  |
| Kontrollera alltid pekare som initieras i en if-sats | Ej rapporterat | [PR \#64871](https://github.com/qgis/QGIS/pull/64871) |  |
| Fliken ”Stilhanterare” saknas för punktmoln i lagerstilspanelen | [\#64789](https://github.com/qgis/QGIS/issues/64789) | [PR \#64868](https://github.com/qgis/QGIS/pull/64868) |  |
| Städa upp inkluderingsdirektiv i punktmolns- och 3D-koden | Ej rapporterat | [PR \#64820](https://github.com/qgis/QGIS/pull/64820) |  |
| Ta bort kod för Qt-versioner \< 6.6 | Ej rapporterat | [PR \#64809](https://github.com/qgis/QGIS/pull/64809) |  |
| Insticksmodulens installationsprogram kan lämna modulen i ett trasigt tillstånd om uppgraderingen misslyckas | [\#64790](https://github.com/qgis/QGIS/issues/64790) | [PR \#64807](https://github.com/qgis/QGIS/pull/64807) | Återstår |
| Undvik importer av hela QtConcurrent-modulen | Ej rapporterat | [PR \#64775](https://github.com/qgis/QGIS/pull/64775) |  |
| Undvik krasch när ett lager som redigeras på plats tas bort | Ej rapporterat | [PR \#65107](https://github.com/qgis/QGIS/pull/65107) | Topo |
| 3D-kartvyn får QGIS att krascha när projektet använder UTM-projektion | [\#41171](https://github.com/qgis/QGIS/issues/41171) | Går inte längre att återskapa |  |
| Enkla linjer återges felaktigt i 3D | [\#51286](https://github.com/qgis/QGIS/issues/51286) | Går inte längre att återskapa |  |
| Vissa objekt återges inte i en 3D-kartvy med regelbaserad återgivare | [\#47581](https://github.com/qgis/QGIS/issues/47581) | Redan åtgärdat |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxis: Åtgärda synligheten för axeletiketter i Qt 6 | Ej rapporterat | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| qgs3daxis: Åtgärda val av kub i Qt 6 vid klick på en etikett | Ej rapporterat | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| \[3D\] Åtgärda export av terräng till OBJ | Ej rapporterat | [PR \#63173](https://github.com/qgis/QGIS/pull/63173) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Alexander Bruy (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Processing-algoritmerna för PDAL visas inte om QGIS byggts utan PDAL-stöd | [\#63106](https://github.com/qgis/QGIS/issues/63106) | [PR \#63181](https://github.com/qgis/QGIS/pull/63181) |  |
| Georefereraren: Fönstret ”Transformationsinställningar” är för högt och försvinner vid försök att ändra storlek | [\#63157](https://github.com/qgis/QGIS/issues/63157) | [PR \#63192](https://github.com/qgis/QGIS/pull/63192) |  |
| Vektorns fönster ”Lageregenskaper -> Teckenförklaring” är för högt och försvinner när storleken ändras | [\#63159](https://github.com/qgis/QGIS/issues/63159) | [PR \#63204](https://github.com/qgis/QGIS/pull/63204) | [PR \#63290](https://github.com/qgis/QGIS/pull/63290) |
| Svårtolkat meddelande för inkompatibla insticksmoduler i insticksmodulshanteraren | [\#62606](https://github.com/qgis/QGIS/issues/62606) | [PR \#63205](https://github.com/qgis/QGIS/pull/63205) |  |
| Algoritmen ExecuteSQL tillåter inte indatalager utan geometri | [\#63218](https://github.com/qgis/QGIS/issues/63218) | [PR \#63229](https://github.com/qgis/QGIS/pull/63229) | [PR \#63237](https://github.com/qgis/QGIS/pull/63237) |
| Verktyget Importera geotaggade foton läser inte EXIF-data från HEIC | [\#60853](https://github.com/qgis/QGIS/issues/60853) |  |  |
| Konvertering av ett objekts punktgeometri till QgsPointXY får QGIS 3.40 att krascha | [\#60963](https://github.com/qgis/QGIS/issues/60963) |  |  |
| QGIS återger en enbandsbild med färgpalett och giltighetsmask som flerbandig | [\#61283](https://github.com/qgis/QGIS/issues/61283) | [PR \#63254](https://github.com/qgis/QGIS/pull/63254) | [PR \#63363](https://github.com/qgis/QGIS/pull/63363) |
| Aviseringen ”Nej” visas när ”GRASS GIS Processing Provider” aktiveras utan att GRASS är installerat | [\#61672](https://github.com/qgis/QGIS/issues/61672) | [PR \#63303](https://github.com/qgis/QGIS/pull/63303) |  |
| Åtgärda hanteringen av plattindelade scenlager och vektorplattelager i Processing | Ej rapporterat | [PR \#63323](https://github.com/qgis/QGIS/pull/63323) | [PR \#63343](https://github.com/qgis/QGIS/pull/63343) |
| Parametern ”Utdatakatalog” i Processing verkar opålitlig om standardvärdet används | [\#61965](https://github.com/qgis/QGIS/issues/61965) | [PR \#63328](https://github.com/qgis/QGIS/pull/63328) | [PR \#63396](https://github.com/qgis/QGIS/pull/63396) |
| Lagernamnet saknas i snabbmenyn ”force by selected geometries” när vektorobjekt överlappar | [\#50049](https://github.com/qgis/QGIS/issues/50049) | [PR \#63342](https://github.com/qgis/QGIS/pull/63342) |  |
| Tillfälliga lager är osynliga på kartduken i QGIS 3.28 och senare | [\#52149](https://github.com/qgis/QGIS/issues/52149) |  |  |
| QGIS visar inte IAU-koder i gränssnittet trots att de finns i PROJ.db | [\#54514](https://github.com/qgis/QGIS/issues/54514) |  |  |
| Styr omfattningen av åtgärden ”Run sipify” bättre | [\#62313](https://github.com/qgis/QGIS/issues/62313) | [PR \#63403](https://github.com/qgis/QGIS/pull/63403) |  |
| Listan ”Senaste teckensnitt” är alltid tom | [\#52169](https://github.com/qgis/QGIS/issues/52169) | [PR \#63423](https://github.com/qgis/QGIS/pull/63423) | [PR \#63485](https://github.com/qgis/QGIS/pull/63485) |
| Ett element med ”Etikettinställningar” blir ett element med ”Textformat” när det kopieras och klistras in | [\#40217](https://github.com/qgis/QGIS/issues/40217) | [PR \#63440](https://github.com/qgis/QGIS/pull/63440) | [PR \#63490](https://github.com/qgis/QGIS/pull/63490) |
| Panelen Projektinställningar: Dialogknapparna går inte att nå vid stora teckenstorlekar | [\#58290](https://github.com/qgis/QGIS/issues/58290) |  |  |
| Rullgardinsmenyn ”Datakällans kodning” visas inte i lageregenskaperna för textavgränsade lager | [\#55443](https://github.com/qgis/QGIS/issues/55443) | [PR \#63478](https://github.com/qgis/QGIS/pull/63478) | [PR \#63552](https://github.com/qgis/QGIS/pull/63552) |
| Lägg till ett alternativ för att välja favoritverktyg på Processing-menyn | [\#56806](https://github.com/qgis/QGIS/issues/56806) |  |  |
| Ångra och gör om i stilpanelen uppdaterar inte kartduken vid ändringar av etiketteringen | [\#60250](https://github.com/qgis/QGIS/issues/60250) | [PR \#63493](https://github.com/qgis/QGIS/pull/63493) | [PR \#63506](https://github.com/qgis/QGIS/pull/63506) |
| Kontrollen av geometrivinklar kontrollerar inte om objekt-ID är unikt | [\#61398](https://github.com/qgis/QGIS/issues/61398) | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| Bygget av master (63a8d7b) misslyckas eftersom ”call of overloaded (... QByteArray ...) is ambiguous” | [\#63560](https://github.com/qgis/QGIS/issues/63560) | [PR \#63574](https://github.com/qgis/QGIS/pull/63574) | [PR \#63606](https://github.com/qgis/QGIS/pull/63606) |
| Utdata ”Gap errors” är inte egentligen valfria | [\#63614](https://github.com/qgis/QGIS/issues/63614) | [PR \#63616](https://github.com/qgis/QGIS/pull/63616) |  |
| Åtgärda krasch och fel koordinatordning i WCS-komponenten | Ej rapporterat | [PR \#63615](https://github.com/qgis/QGIS/pull/63615) | [PR \#63632](https://github.com/qgis/QGIS/pull/63632) |
| Åtgärda flera problem med algoritmerna för geometrikontroll | Ej rapporterat | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| WCS-begäran misslyckas på grund av felaktig BBox när ”Kartdukens utbredning” eller ”Rita på kartduken” används | [\#62528](https://github.com/qgis/QGIS/issues/62528) | [PR \#63542](https://github.com/qgis/QGIS/pull/63542) | Återstår |
| WCS rumsliga utbredning använder fel projektion | [\#50432](https://github.com/qgis/QGIS/issues/50432) |  |  |
| Strängaggregatfunktioner behandlar NULL och tomma strängar som likvärdiga | [\#35433](https://github.com/qgis/QGIS/issues/35433) | [PR \#63324](https://github.com/qgis/QGIS/pull/63324) | Återstår |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
## Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Åtgärda att inget händer vid zoomning till ett linjeobjekts mycket lilla utbredning | Ej rapporterat | [PR \#65215](https://github.com/qgis/QGIS/pull/65215) | [PR \#65274](https://github.com/qgis/QGIS/pull/65274) |
| Validera inte underordnade algoritmer i modeller omedelbart | Ej rapporterat | [PR \#65183](https://github.com/qgis/QGIS/pull/65183) | Ej tillämpligt |
| \[webbläsare\] Tillåt inte namnbyte av tabeller som är öppna i det aktuella projektet | Ej rapporterat | [PR \#65182](https://github.com/qgis/QGIS/pull/65182) | Ej tillämpligt |
| Förläng tidsgränsen för tester av körbara filer i Processing | Ej rapporterat | [PR \#65161](https://github.com/qgis/QGIS/pull/65161) | [PR \#65224](https://github.com/qgis/QGIS/pull/65224) |
| Gör kontrollen av trådsäkerhet icke-dödlig | Ej rapporterat | [PR \#65148](https://github.com/qgis/QGIS/pull/65148) | Ej tillämpligt |
| Åtgärda att nätverkshämtningar som startas vid återgivning av kartlager med rastermarkörsymboler aldrig slutförs | [\#65137](https://github.com/qgis/QGIS/issues/65137) | [PR \#65147](https://github.com/qgis/QGIS/pull/65147) | För riskabelt, möjlig bakåtportering efter 3.44.10? |
| \[server\] Åtgärda den helt felaktiga hanteringen av tjänstens URL-inställning | Ej rapporterat | [PR \#65117](https://github.com/qgis/QGIS/pull/65117) | [PR \#65226](https://github.com/qgis/QGIS/pull/65226) |
| Åtgärda felaktigt värdeintervall vid anrop till den föråldrade heltalsvarianten av setComponentValue | Ej rapporterat | [PR \#65115](https://github.com/qgis/QGIS/pull/65115) | [PR \#65135](https://github.com/qgis/QGIS/pull/65135) |
| \[wms\] Åtgärda regression i encode/decodeUri | Ej rapporterat | [PR \#65114](https://github.com/qgis/QGIS/pull/65114) | Ej tillämpligt |
| Åtgärda att flera Python-tester inte faktiskt kördes i CI | Ej rapporterat | [PR \#65113](https://github.com/qgis/QGIS/pull/65113) |  |
| Åtgärda kontrollvillkor som utlöses i byggen med Qt 6 | Ej rapporterat | [PR \#65079](https://github.com/qgis/QGIS/pull/65079) | Ej tillämpligt |
| \[gdal\] Åtgärda avkodning och kodning av rastersökvägar för openfilegdb | Ej rapporterat | [PR \#65078](https://github.com/qgis/QGIS/pull/65078) | [PR \#65096](https://github.com/qgis/QGIS/pull/65096) |
| Åtgärda att MDB-filer inte visas i webbläsaren på andra plattformar än Windows | Ej rapporterat | [PR \#65077](https://github.com/qgis/QGIS/pull/65077) | [PR \#65098](https://github.com/qgis/QGIS/pull/65098) |
| Åtgärda ett misslyckat test av dockningskomponenten i nyare Qt-versioner | Ej rapporterat | [PR \#65073](https://github.com/qgis/QGIS/pull/65073) | Ej tillämpligt |
| \[webbläsare\] Förhindra borttagning och namnbyte av fält när tabellen är öppen i projektet | Ej rapporterat | [PR \#64958](https://github.com/qgis/QGIS/pull/64958) | Olämpligt |
| Åtgärda strikt förankring av böjda etiketter vid placering på linjen | Ej rapporterat | [PR \#64736](https://github.com/qgis/QGIS/pull/64736) | [PR \#64801](https://github.com/qgis/QGIS/pull/64801) |
| Flytta till QGIS 4:s lagring av inställningar och lägg till migrering från QGIS 3 | [\#61636](https://github.com/qgis/QGIS/issues/61636) | [PR \#64752](https://github.com/qgis/QGIS/pull/64752) | Ej tillämpligt |
| Se till att QString och namnrymden Qt::StringLiterals finns där de behövs | Ej rapporterat | [PR \#64724](https://github.com/qgis/QGIS/pull/64724) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
