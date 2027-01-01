---
HasBanner: false
draft: false
releaseDate: '2021-10-22'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.22
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.22{#changelog322 }
![bild1](images/projects/badbeb89221e014ed31e7ea07919c9e734df39b2.png)

Utgivningsdatum: 2021-10-22

QGIS 3.22 Białowieża firar 100-årsjubileet för [Białowieżas nationalpark](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_National_Park) i Polen, som grundades 1921. [Białowieżaskogen](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_Forest) är en av världens sista urskogar och ligger på gränsen mellan Polen och Belarus. Den är en av få naturliga gammelskogar i Europas tempererade lågland och har varit skyddad i över 600 år. Skogens enastående värde har uppmärksammats genom dess status som [UNESCO:s naturvärldsarv](https://whc.unesco.org/en/list/33).

Białowieżaskogen har fått sitt namn efter byn Białowieża, som ligger mitt i skogen. Det är en av områdets äldsta bosättningar och numera ett centrum för forskning och turism. I dag finns tre forskningsinstitutioner i byn, [Białowieżas geobotaniska station vid Warszawas universitet](https://bsg.bialowieza.pl/en/), [Däggdjursforskningsinstitutet vid Polska vetenskapsakademin](https://ibs.bialowieza.pl/en/) och [Skogsforskningsinstitutets avdelning för naturskogar](https://www.ibles.pl/en/web/guest/home). Dessutom reser många forskare från Polen och andra länder till Białowieża för att bedriva studier. I området finns därför också andra QGIS-användare och projekt som bidrar till ekosystemen för öppna data och programvara med öppen källkod, som projektet [Open Forest Data](https://openforestdata.pl/).

Du kan läsa mer om projektet och denna QGIS-utgåva på projektwebbplatsen <https://qgisbialowieza.pl>.

Den här funktionsrika utgåvan innehåller en mängd förbättringar av användarupplevelsen och fler reglage för olika avancerade funktioner. Utöver nya nätfunktioner och förbättrad drift innehåller QGIS Desktop nu annoteringsverktyg och stöd för annoteringslager, bland mycket annat. En översikt över alla nya funktioner finns i videon på <https://youtu.be/U-RHBt6WZi8>.

Vi vill också rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete (eller finansierar andras insatser) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://www.qgis.org/) och hjälpa till!

QGIS stöds av givare och stödmedlemmar. En aktuell lista över givare som bidragit ekonomiskt med stora och små belopp finns i vår [givarlista]({{< ref "/funding/donate/donors.md" >}}). Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om [stödmedlemskap]({{< ref "/funding/membership.md" >}}). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarträffar, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till alla våra sponsorer!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra alla att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för geografiskt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Annotationer
### Funktion: Egenskaper och effekter för karttextlager
Ytterligare egenskaper för karttextlager omfattar nu följande:
- Ett fönster med anteckningslagrets egenskaper, med grundläggande information om lagret och alternativ för skalintervall, opacitet, blandningsläge och ritningseffekter
- Ett alternativ för att visa huvudanteckningslagrets egenskaper via verktygsfältet för anteckningar. Huvudlagret är det dolda lager som alltid finns ovanför alla andra kartlager, så dess egenskapsfönster kan inte öppnas via lagerträdet
- Alternativ för att interaktivt ändra ett anteckningslagers opacitet, blandningsläge och ritaeffekt i lagerstilpanelen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Redigera noder i ett anteckningsobjekt
Verktyget Ändra annotering kan nu redigera noder i ett anteckningsobjekt genom att klicka på en befintlig nod och flytta den. Följande vanliga QGIS-interaktioner används:
- Vänsterklicka för att börja flytta
- Vänsterklicka igen för att tillämpa ändringarna
- Högerklicka för att avbryta
- Markera en nod och tryck på Delete för att ta bort den
- Dubbelklicka på ett segment för att lägga till en nod

![bild2](images/entries/4510afc65b63bab4ab46e0408a6c4c4207aff40f.gif)

Funktionen finansierades av den schweiziska QGIS-användargruppen.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Flytta markerad karttext med piltangenterna
Ett markerat karttextobjekt kan flyttas med piltangenterna.

Funktionen gör det möjligt att använda kortkommandon enligt samma interaktionsmönster som för layoutobjekt:
- `shift + cursor`: Flytta ett stort steg
- `alt + cursor`: Flytta 1 px

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Verktyg för att skapa karttextobjekt av typen linje och polygon
Karttextverktygen har fått funktioner för att skapa nya linje- och polygonobjekt.

De stöder samma åtgärder som vid ritning av vektorobjekt, till exempel fästning, spårning, CAD-panelen, Backsteg för att ta bort noder samt kurv- och strömningslägen för digitalisering.

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Nytt verktyg för punkttext
Ett ramverk har skapats för kartverktyg som skapar nya karttextobjekt, inklusive punkttext.

![bild3](images/entries/4822b0a64c8a57a049ae15acb8c77a27709172d5.gif)

Funktionen finansierades av QGIS schweiziska användargrupp

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Verktygsfält för karttexter
Ett nytt verktygsfält för karttexter har lagts till med följande åtgärder:
- Skapa ett nytt tomt karttextlager i det aktuella projektet.
- Verktyget ”Ändra anteckningar” ger ett gränssnitt för att redigera befintliga anteckningar.

Följande åtgärder stöds:
- Klicka på en befintlig karttext för att markera den och visa dess egenskaper i stilpanelen för lager, inklusive symbol, referensskala och z-index.
- Vänsterklicka på en markerad karttext för att börja flytta den. Högerklicka eller tryck på Esc för att avbryta, eller vänsterklicka igen för att bekräfta.
- Tryck på Delete när en karttext är markerad för att ta bort den.

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Kartverktyg
### Funktion: Lägg till kartverktyget ”Mät bäring”
Verktyget fungerar som det befintliga kartverktyget ”Mät vinkel”, men du behöver bara klicka på två punkter på kartan för att visa bäringen mellan dem.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Användargränssnitt
### Funktion: Växla redigering för flera markerade lager
Åtgärden *Växla redigering* stöder nu alla markerade lager, så att redigeringssessioner enkelt kan startas och stoppas samtidigt för flera lager. Alla markerade lager växlas till motsatsen av det aktuella lagrets tillstånd, även om deras redigeringsstatus skiljer sig åt. Detta gäller menyalternativet *Lager \> Växla redigering*, knappen *Växla redigering* i digitaliseringsverktygsfältet och posten *Växla redigering* i lagrens snabbmeny.

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Identifiera lagergrupper och alla markerade lager
Identifieringsverktygets läge ”Aktuellt lager” har utökats så att lagergrupper kan väljas och objekt från alla markerade lager identifieras. I en lagergrupp identifieras endast objekt från synliga lager.

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Lägg till åtgärden ”Visa i filer” för alla filobjekt i QGIS webbläsarpanel
Öppnar ett filhanterarfönster och markerar filen direkt

Rättar också åtgärden ”Filegenskaper” så att den visas oavsett filtyp och inte visas felaktigt i vissa fall.

![bild4](images/entries/f80090adb3c2f85fa81b5689741afd936f8d5439.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Symbolik
### Funktion: Anpassade enheter för geometrigeneratorns symbollager
Geometrigeneratorer har nu ett alternativ för att välja vilka enheter de returnerade geometrierna ska använda. Tidigare stöddes bara enheterna i lagrets referenssystem. Det är särskilt användbart när symbolen inte är knuten till ett lager, exempelvis i layoutobjekt.

Följande enheter kan väljas:
- Kartenheter (tidigare standardläge)
- Millimeter
- Pixlar
- Tum
- Punkter

När millimeter, pixlar, tum eller punkter väljs blir variabeln \@map_geometry tillgänglig i uttrycket med objektets geometri i de angivna enheterna relativt kartramen. Variabeln \$geometry är fortfarande tillgänglig i lagrets referenssystems kartenheter.

![bild5](images/entries/d1c6b0c69cf9dd8247d1dc0e370d0182b550f48a.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Referensskala för vektorlagers symbologi
Ett alternativ har införts för att konfigurera referensskalor för objektsymbologi i vektorlager.

Det anger den kartskala där symbologins och etiketternas storlekar kan anges i pappersenheter som millimeter eller punkter. Storlekarna skalas sedan automatiskt efter förhållandet mellan referensskalan och den aktuella kartvyns skala.

Om ett linjelager exempelvis har linjebredden 2 mm vid referensskalan 1:2000 återges linjerna med bredden 4 mm vid skalan 1:1000 och 1 mm vid skalan 1:4000.

Den här funktionen finansierades av North Road. Tack till SLYR!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Filteralternativ för att invertera rasterfärger
Färgerna i ett raster kan nu inverteras med det nya alternativet Invertera färger. En ljus rasterbakgrundskarta kan exempelvis snabbt göras mörk utan att ett nytt rasterdataset behöver skapas.

![bild6](images/entries/0fc6bce9e9240b7e354b84d7477439798fd64a59.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Etikettering
### Funktion: Ange enhet för datadefinierad etikettrotation
Ange vinkelenheten för datadefinierad etikettrotation

![bild](images/entries/126294292-06c91bd5-83d2-4d6f-88a2-38fa2d303c86.webp)

![Förhandsvisning 2021-08-29 14-38](images/entries/131250678-52360214-31a9-4cf9-ad84-b10a4f78c431.gif)

Funktionen utvecklades av [Damiano Lombardi](https://github.com/domi4484)
## Mesh
### Funktion: Skapa nytt nätlager
QGIS stöder nu skapande av nya nätlager.

Följande format stöds när nät skapas:
- Nytt tomt nätlager
- Ny nätram baserad på ett befintligt nät i projektet
- Ny nätram baserad på ett befintligt nät från en fil

![bild9](images/entries/8ba4033bf4f8eea7e3776db420b34d6c51358859.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Redigering av nätram
QGIS stöder nu redigering av nätramar med kontroller av nätets konsistens och möjlighet att ångra och göra om redigeringar.

Klassen `QgsMeshEditor` har införts i QGIS Python-API för redigeringsåtgärder. Klassen QgsTopologicalMesh är inte tillgänglig i Python-API:et men används för att säkerställa att redigerade nätelement förblir topologiskt korrekta och för att ändra data.

![bild10](images/entries/71bed70b1ced3fef5e3b8190cc613f3cb60f0fac.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Redigeringsförlopp för nätramar
Funktionen har införts inom ramen för [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), som beskriver införandet av verktyg för nätredigering, ändrar användargränssnittet och gör nya funktioner tillgängliga i API:et.

Redigering av nätramar stöder nu hela redigeringsförloppet, inklusive att starta, verkställa, återställa och avbryta, precis som för vektorlager.

![bild11](images/entries/9463f4559796ff4808fcd05d1ffbec3aa6d6bae4.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Kartverktyg för att redigera nät
Funktionen har införts inom ramen för [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), som beskriver införandet av verktyg för nätredigering.

Kartverktyget för nätredigering stöder nu följande åtgärder:
- Lägg till noder/ytor
- Markera noder/ytor
- Ta bort noder/ytor
- Ändra nodernas Z-värden
- Flytta noder
- Arbeta med kanter
- Dela ytor

![bild12](images/entries/ce164b754aff6438bb6db52a4d5c2eb3e103af62.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Förbättrad avancerad nätredigering
Funktionen har införts inom ramen för [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), som beskriver införandet av verktyg för nätredigering, ändrar användargränssnittet och gör nya funktioner tillgängliga i API:et.

QGIS gränssnitt har funktioner för Delaunay-triangulering och ytindelning som nås via kartans snabbmeny när noder eller ytor i ett nätlager är markerade. Alternativen kan flyttas till knappar i nätverktygsfältet när fler funktioner införts.

![mapToolrefine](images/entries/125721486-055c4cc3-5309-4455-bc5c-e00d6f349bc4.gif)

QGIS API har också utökats med avancerad nätredigering genom den nya abstrakta gränssnittsklassen QgsMeshAdvancedEditing. Härledda klasser kan implementera exempelvis generering av nya ytor eller särskilda åtgärder på många ytor eller noder. En QgsMeshAdvancedEditing-instans skickas till QgsMeshEditor, och ändringen tillämpas som andra redigeringsåtgärder.

Två avancerade redigeringsfunktioner har implementerats:
- Delaunay-triangulering
- Indelning av ytor

![bild14](images/entries/a914bfb8a85bf2ab2232e8bfad6c3af3cdd751cb.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Markera redigerbara nätdelar med polygon
Vid nätredigering kan användarna nu markera nätelement inom ett digitaliserat område. Vänsterklick lägger till polygonens noder och högerklick slutför polygonen och markerar skärande ytor och noder. Backsteg tar bort den senaste noden och Esc återgår till normalt digitaliseringsläge.

Funktionen stöder två beteendelägen med olika urvalsvillkor enligt följande:
- Berörande element (standard), även delvis ingående eller skärande, markeras (grön gummisnodd).
- Element som helt ingår markeras (blå gummisnodd).

![bild15](images/entries/6a687b260a4d3a41c432360336393ee2746997c8.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Markera nätdelar med befintliga geometrier
Två åtgärder har lagts till för att markera nätdelar utifrån geometrier i befintliga vektorlager.

När vektorlagrets geometrier har markerats kan verktygen välja nätdelar som vidrörs eller omfattas helt.

![bild16](images/entries/4a918fc1feabd7e3c68282b1b6d052c8504d6013.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Markera nätdelar med uttryck
Ett gränssnitt för att välja nätelement med uttryck vid nätredigering har skapats. Dessutom har den kontextberoende uttrycksfunktionen `$face_area` lagts till och returnerar en nätytas area.

![bild17](images/entries/141acf32014c3ce387ff61e39cabf3e04c6d3896.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Transformera en enskild nod
Ett nytt redigeringsläge för verktyget för nättransformering låter användaren importera koordinaterna för ett markerat hörn.

Knappen överst till höger i fönstret Transformera nätets noder växlar läget. När en enda nod markeras fylls fälten automatiskt i så att nodens koordinater kan justeras.

![bild18](images/entries/2148b3024a51a218bafafbbe26f74c30692222f6.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Numrera om nätlager
Användarna kan nu numrera om noder och ytor i ett nätlager under redigering. Omnumreringen optimerar nätet med Cuthill–McKee-algoritmen.

![bild19](images/entries/5da7e6705568488c08fbf7faaf311b2eca46c9da.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Anpassa nät efter polylinjer
Vid nätredigering kan objekt nu transformeras så att de följer en yta som definieras av befintliga polylinjer, eller brytlinjer. Ytornas berörda kanter tvingas följa linjerna. Användaren kan markera brytlinjegeometrier och använda den särskilda knappen för att transformera skärande nätelement.

Följande transformationsalternativ finns:
- Lägg till nya noder där linjerna skär interna kanter
- Interpolera Z-värdet för nya hörn från nätet eller linjerna
- Ställ in tolerans för att flytta befintliga noder på plats och undvika nya noder längs linjen inom angivet avstånd

![forceByBreakLine](images/entries/132239197-096d733b-b519-4aab-9384-79724fd84331.gif)

Termen ”brytlinjer” används vanligtvis för polylinjer som begränsar en yta eller ett TIN till angivna positioner. Dessa brytlinjer är ofta delar av själva nätet, och ytterligare åtgärder skulle fortsätta att begränsa ytan till linjerna. Den här funktionen transformerar ytan statiskt så att framtida åtgärder inte begränsas av linjerna som användes.

![bild21](images/entries/704c731583ce48d963fe9878177bc40639ae3078.webp)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Transformera nät med uttryck
Användare kan utföra geometriska transformationer av ett nät genom att ändra brytpunkternas koordinater med ett uttryck. Alla koordinater (X, Y, Z) för valda brytpunkter kan beräknas med uttryck så att nätet förblir giltigt.

Med ett giltigt uttryck beräknar alternativet ”Förhandsvisa transformation” de nya nätkoordinaterna och visar om transformationen är giltig och kan tillämpas.

Om förhandsvisningen är grön är nätet giltigt och transformationen kan tillämpas. Om den är röd är nätet ogiltigt och transformationen kan inte tillämpas.

När åtgärden har tillämpats kan användaren ångra eller göra om den.

![bild22](images/entries/04937a2d9bba1e27712351f52e6b6f4d5fc0be4d.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Rendering
### Funktion: Använd fysisk DPI för kartduken
En ny inställning gör det möjligt att använda skärmens fysiska DPI i stället för logisk DPI. Då återges symboler med samma storlek på anslutna enheter med hög eller låg pixeltäthet och i mobilappar som QField.

Inställningen är inaktiverad som standard så att symboler inte skalas annorlunda än i tidigare QGIS-versioner.

Funktionen utvecklades av [Matthias Kuhn](https://github.com/m-kuhn)
### Funktion: Datadefinierad opacitet för rasterlager
En ny kontroll gör det möjligt att datadefiniera ett rasters opacitet. Rasterlagret kan därmed visas olika beroende på exempelvis atlaskarta, andra lagers synlighet eller tidsvariabler.

Dessutom har tidsläget ”Rita bara om lagret” lagts till för rasterlager. Det gör att rastret ritas om för varje ny animeringsbild, precis som för vektorlager. Det kan till exempel vara användbart för att tona in eller ut ett rasterlager i en animering med tidsbaserade uttryck för återgivarens opacitet.

![bild23](images/entries/881acd52afafba75698f1d7668794b80b594baef.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Utskriftslayouter
### Funktion: Stöd för fördefinierade skalor i punktbaserade atlaser
Layoutens kartobjekt stöder nu fördefinierad skala när de styrs av punktbaserade atlaser. Det ger rätt beteende när atlasobjekten är multipunktgeometrier med olika stora begränsningsrutor.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Indrag för grupper och undergrupper i teckenförklaringen
Två nya poster har lagts till i avsnittet ”Avstånd” i teckenförklaringens egenskaper:
- Indrag för gruppobjekt
- Indrag för undergruppsobjekt

Poster som tillhör grupper eller undergrupper flyttas åt höger med angivet avstånd. Symbolrutor till vänster om posterna får samma indrag.

![bild24](images/entries/3792e9ae5124b81f1b4289cab220fdbb237851a8.webp)

Funktionen utvecklades av [Jürnjakob Dugge](https://github.com/jdugge)
## Uttryck
### Funktion: Nätuttryck för vertex_as_point och vertex_z
Uttryck för nätlager har lagts till med följande funktioner för det aktuella hörnet:
- `$vertex_as_point`: returnerar det aktuella hörnet som en punktgeometri
- `$vertex_z`: returnerar det aktuella hörnets Z-värde.

De här två funktionerna är kontextberoende och behöver läggas till i en `QgsExpressionContext` med `QgsExpressionContextUtils::meshExpressionScope()` för att skapa en särskild `QgsExpressionScope`.

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Uttryck för \$z
Z-värdet för det aktuella objektet i en uttryckskontext kan nu hämtas med `$z`

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Affin transformation som uttryck
Funktionen affine_transform har lagts till i QGIS-uttryck.

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
### Funktion: Uttryck för straight_distance2d
Funktionen straight_distance2d finns nu i QGIS-uttryck för att hämta det direkta euklidiska avståndet mellan den första och sista brytpunkten i ett objekt med kurvgeometri.

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
### Funktion: Lägg till uttrycket sinuosity
Funktionen sinuosity har lagts till i QGIS-uttryck.

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Nya funktioner för exif() och exif_geotag()
Två funktioner för att läsa EXIF-taggar ur bildfiler har lagts till i QGIS uttrycksmotor:
- exif(path, tag) : returnerar värdet för en angiven taggsträng för bildfilens sökväg. Om den andra, valfria parametern utelämnas returneras ett kartobjekt med *alla* exif-taggar och deras värden.
- exif_geotag(path) : returnerar en punktgeometri från geotaggarna i bildfilen på den angivna sökvägen.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Digitalisering
### Funktion: Optimering av algoritmen för geometrifästning
Geometrisnappningen har blivit mycket snabbare efter ytterligare optimering. Små snappningsavstånd låser inte längre QGIS på obestämd tid.

Funktionen finansierades av [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Konvertera till kurva med nodverktyget
Brytpunktsverktyget stöder nu konvertering till och från böjda brytpunkter med tangenterna ”C” och ”O”.

Dessutom har metoder för `convertVertex()` införts för objekten `QgsGeometry` och `QgsCompoundCurve` i QGIS API.

![bild25](images/entries/fcc006352c7b09e37d6d8511ecb7fe2ae6a8be50.gif)

Funktionen finansierades av [den schweiziska QGIS-användargruppen](https://qgis.ch/)

Funktionen utvecklades av [Olivier Dalang](https://github.com/olivierdalang)
### Funktion: Lägg till stöd för Z/M i avancerad digitalisering
Verktygen för avancerad digitalisering i QGIS stöder nu inmatning av egna Z- och M-värden. Det ger bättre kontroll över nydigitaliserade objekt, exempelvis delar av 3D-nät.

![bild26](images/entries/287d041be909700393995e3018fba76f41e09a67.gif)

Funktionen finansierades av Métropole Européenne de Lille \@Jean-Roc

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
## Datahantering
### Funktion: Dra och släpp för filwidgetar med extern lagring
Användarna kan nu dra och släppa på widgeten för externa resurser när extern lagring har definierats och konfigurerats korrekt.

![bild27](images/entries/038bb187a174a4c491f3f2db6ef03cec5b75e43d.gif)

Funktionen finansierades av [Lille Metropole](https://www.lillemetropole.fr/)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Filbaserade datasets storlek och senaste ändringsdatum i dialogrutan för lageregenskaper
Informationspanelen i lageregenskaperna visar nu storlek och senaste ändringsdatum för filbaserade datamängder. Då behöver uppgifterna inte hämtas från filhanteraren. De visas också i informationsavsnittet i bläddrarpanelen. För datamängder som består av flera filer omfattar storleken alla hjälp- och sidofiler som ingår.

![bild28](images/entries/10c72ab958bb1e7a59f8f81afb81d33780ed0834.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Byt namn på filer i QGIS datakällor
Åtgärden Byt namn har lagts till i filernas undermeny för hantering i QGIS datakällor. Om filen tillhör ett rumsligt dataset med flera hjälp- eller sidofiler byter även dessa namn.

Om filen motsvarar ett lager i det aktuella projektet varnas användaren också och får välja om alla lagersökvägar ska uppdateras automatiskt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Flytta GPS-verktygens funktion för att lägga till GPX-lager till Datakällhanteraren
Funktionen för att lägga till GPX-lager har flyttats från GPS-insticksmodulen till den nya sidan ”Lägg till GPS-data” i Datakällhanteraren.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läs in projekt från GPKG med dra och släpp
Tidigare visades bara objektlager för inläsning i QGIS vid dra och släpp av GPKG-filer.

När en GPKG-fil dras till kartduken i QGIS visas nu även projekt som är inbäddade i filen.

![bild29](images/entries/3672e8bb8d50bf1593252343da8fd8ff78a46535.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för extern lagring
QGIS innehåller nu ett API för extern lagring enligt förslaget i [QEP 196](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/196).

Implementeringen omfattar följande:
- API för extern lagring
- Register över alla bakändar för extern lagring
- SimpleCopy, som lagrar den valda externa resursen på en angiven plats på disken
- Stöd för WebDAV

En widget har också lagts till för att konfigurera och visa bakändar och komponenter för extern lagring. Widgeten för lagringsläge (fil eller katalog) visas för närvarande inte när extern lagring valts. Inställningar för relativa sökvägar är dolda eftersom de inte är relevanta för externa lagringsdata.

![bild30](images/entries/c16663cabec529b113bb73919141bf50bf142c9e.gif)

Funktionen finansierades av [Lille Metropole](https://www.lillemetropole.fr/)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Formulär och widgetar
### Funktion: Formuläråtgärder i dra och släpp-designern
Lageråtgärder är nu tillgängliga i formulär som använder dra och släpp-designern.

![bild31](images/entries/d8af279071ac38fdc63fbd3980077155db39bd0f.gif)

Funktionen finansierades av [Kanton Solothurn, Amt für Geoinformation](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Lagerlegend
### Funktion: Använd platshållarikon i teckenförklaringen för rasterlager
En ny funktion gör det möjligt att välja en platshållarbild för raster- eller vektorlagrets post i teckenförklaringen. Det är användbart med rasterlager i QGIS Server, där GetLegendGraphic annars kan ge långa listor med palettvärden. Resultatet kan då anpassas.

![bild32](images/entries/f06524b9f422ee1ced55d9d79b816cabc5ea212d.webp)

Funktionen finansierades av [Canton of Glarus](https://www.gl.ch/verwaltung/bau-und-umwelt/hochbau/raumentwicklung-und-geoinformation/geoportal-kanton-glarus.html/808)

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
## Analysverktyg
### Funktion: Lägg till if() i rasterkalkylatorn
QGIS har länge efterfrågats få stöd för enkla if-satser i rasterkalkylatorn.

Villkorssatser har funnits i rasterkalkylatorn ett tag, men uttryckens syntax och struktur var ofta omständliga och komplicerade.

Rasterkalkylatorn stöder nu enkla villkorssatser med den vanliga syntaxen `if ( condition , option1 , option2 )`. Om villkoret är sant används det första alternativet, annars det andra.

![bild33](images/entries/c5d6968380879133ddb31ab2d0f755d6d2048402.gif)

Funktionen utvecklades av [Francesco Bursi](https://github.com/Franc-Brs)
### Funktion: Stöd för virtuella raster i rasterkalkylatorn
QGIS rasterkalkylator stöder nu virtuella rasterdatakällor. Rasterberäkningar kan därmed utföras utan att en utdatafil anges eller det resulterande rastret skrivs till disken.

Alternativet aktiveras genom att markera kryssrutan ”Skapa raster vid behov i stället för att skriva lagret till disken” i rasterkalkylatorn och stöds även av PyQGIS-API:et.

De resulterande rasterlagren kan användas i vidare analyser och ges egna namn. Om inget namn anges får rastret ett namn utifrån formeln som skapade det.

![bild34](images/entries/844b2b463a26d035fe25d43d7221a24a570ac615.gif)

Funktionen utvecklades av [Francesco Bursi](https://github.com/Franc-Brs)
## Bearbetning
### Funktion: Parametertyp för karttextlager i bearbetning
En parametertyp för anteckningslager har lagts till i QGIS bearbetningsramverk, inklusive en ny algoritm för att konvertera objekt från huvudanteckningslagret till sekundära anteckningslager. Det gör att objekt som skapats i huvudlagret kan flyttas så att deras placering i lagerordningen kan ändras.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till POST-alternativ i bearbetningsalgoritmen FileDownloader
Välj mellan GET- och POST-begäranden när en fil hämtas med bearbetningsverktyget FileDownloader.

Om POST-parametern anges kan data läggas till i begäran.

Det är användbart exempelvis för att skicka längre POST-begäranden till Overpass API för att hämta OSM-data.

![bild35](images/entries/89bee20177cb03e453300ae291ae879649e963ab.webp)

Den här funktionen finansierades av [3Liz](https://www.3liz.com)

Funktionen utvecklades av [Étienne Trimaille](https://github.com/Gustry)
### Funktion: Lägg till algoritmerna ”Markera inom avstånd” och ”Extrahera inom avstånd”
Nya algoritmer gör det möjligt att markera eller extrahera objekt från ett lager som ligger inom ett visst avstånd från objekt i ett annat referenslager.

Avståndskontrollen är kraftigt optimerad med spatiala index som begränsar antalet hämtade objekt. För lager från PostGIS-datakällan utförs kontrollen automatiskt på databasservern.

Avståndsparametern kan dessutom datadefinieras.

Funktionen finansierades av QTIBIA Engineering

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Punktmolnsparameter för bearbetning
En ny punktmolnsparameter har lagts till i QGIS bearbetningsramverk. Den gör det möjligt att filtrera punktmolnslager i parametrarna för kartlager och flera lager. Det öppnar för inbyggda punktmolnsalgoritmer och förbättrar stödet för externa leverantörer.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ta bort insticksmodulen för GPS-import
De sista funktionerna i GPS-verktygen har porterats till tre nya bearbetningsalgoritmer:
- Konvertera GPS-data
- Ladda upp GPS-data till enhet
- Hämta GPS-data från enhet

Därmed blev insticksmodulen för GPS-import överflödig och har tagits bort helt från QGIS.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Bearbetningsalgoritm för att konvertera GPX-objekttyp
Verktyget Konvertera GPX-objekttyp har porterats från GPS-verktygen till en ny bearbetningsalgoritm. Den använder GPSBabel för att konvertera GPX-objekt mellan typer, exempelvis alla vägpunktobjekt till en rutt.

Algoritmen ersätter funktionen direkt i arbetsflöden som tidigare använde GPS-insticksmodulen och ger samtidigt fördelarna med QGIS bearbetningsramverk.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till ett inkrementellt fält med moduloalternativ
Algoritmen lägger till en heltalskolumn som ökas från START till gränsvärdet. Med gruppering kan värdet börja om från START efter varje grupp.

Alternativet ”Moduloräknare” återställer räknaren till startvärdet när modulovärdet nås. Värdet 0 inaktiverar alternativet.

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Varaktighetsparameter
En ny varaktighetsparameter har lagts till i bearbetningsramverket för att underlätta skapandet av tidsrelaterade algoritmer.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Rumstidsbaserad ST-DBSCAN-klustring
QGIS 3.22 innehåller en ny rumstidsbaserad ST-DBSCAN-algoritm som grupperar punktobjekt med en tvådimensionell implementering av ST-DBSCAN för täthetsbaserad klustring med brus.

Mer information finns i följande artiklar:
- Ester, M., H. P. Kriegel, J. Sander och X. Xu, ”A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise”. I: Proceedings of the 2nd International Conference on Knowledge Discovery and Data Mining, Portland, OR, AAAI Press, s. 226–231, 1996
- Birant, Derya och Alp Kut. ”ST-DBSCAN: An algorithm for clustering spatial–temporal data.” Data & Knowledge Engineering 60.1 (2007): 208–221.
- Peca, I., Fuchs, G., Vrotsou, K., Andrienko, N. V., & Andrienko, G. L. (2012). Scalable Cluster Analysis of Spatial Events. In EuroVA@ EuroVis.

![bild36](images/entries/10136b7563df169c40e2c20a96fe75b6ed93e16f.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Flytta externa bearbetningsleverantörer till fristående insticksmoduler
I enlighet med diskussionen i [QEP 226](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/226) har leverantörerna SAGA, GRASS och OTB skilts ut till fristående insticksmoduler.

Det bör förhindra problem vid inläsning av bearbetningsinsticksmodulen om någon av leverantörerna inte fungerar. Det underlättar också en framtida omvandling till externa insticksmoduler.

SAGA- och GRASS-insticksmodulerna är aktiverade som standard, så användarupplevelsen är oförändrad. OTB kan vid behov aktiveras i insticksmodulhanteraren. Alla tre aktiveras och inaktiveras nu där, precis som andra insticksmoduler.

Detta är främst en intern ändring. Den enda synliga skillnaden är att användaren aktiverar och inaktiverar SAGA, GRASS och OTB i insticksmodulhanteraren.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
## Program- och projektalternativ
### Funktion: Exportera alla kortkommandon till XML eller PDF
Tidigare exporterade QGIS bara användardefinierade kortkommandon till XML. Om inga egna kortkommandon fanns skapades en tom fil.

Ett nytt alternativ exporterar alla tillgängliga kortkommandon till XML eller skapar en PDF med en lista över alla definierade kortkommandon i QGIS.

![bild37](images/entries/1822a5ace82d1e8030ed3d563c07f6b9b6fc3901.webp)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Flytta GPSBabels enhetskonfiguration till globala inställningar
GPSBabel-inställningarna har flyttats från den utfasade GPS-insticksmodulen till en ny sida i den huvudsakliga inställningsdialogrutan.

![bild38](images/entries/d61c12a455d85b290431d5ff461de15db0afb446.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ange standardtyp för sökvägar i nya projekt
Tidigare kunde varje QGIS-projekts egenskaper ange absoluta eller relativa sökvägar, men standardinställningen var alltid relativa sökvägar.

En ny inställning i programalternativen låter användaren välja absoluta eller relativa sökvägar för nya projekt. Precis som standardformatet qgz eller qgs är detta en global egenskap för varje användarprofil.

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Ställ in maximal cachestorlek i QGIS-inställningarna
I filen `qgis_global_settings.ini` kan den maximala storleken på bildcachen anges i byte.

Cachen lagrar bilder för symbologi och layouter. Om högupplösta bilder används i utskriftslayouter bör värdet höjas.

Standardvärdet är 100 MB.

Funktionen finansierades av [3Liz](https://www.3liz.com/)

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
## Bläddrare
### Funktion: Förbättrad borttagning av filer i datakällor
Åtgärden för att ta bort filer i QGIS datakällor har förbättrats på flera sätt:
- Åtgärden är mer enhetlig och gäller alla typer av filobjekt
- Flera filer kan nu tas bort genom att markera dem i datakällor och bekräfta borttagningen
- Före borttagning kontrolleras om filerna används i det aktuella projektet. I så fall får användaren välja att avbryta, ta bort filerna och lagren eller ta bort filerna men behålla lagren.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Resultatwidget för anslutnings-API
Som ett led i arbetet med att flytta tabellhantering från DB Manager till QGIS-bläddraren, enligt [QEP 205](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/205), finns nu en ny SQL-dialogruta i bläddrarpanelen. Där går det att köra frågor och SQL-satser för följande element:
- Databasanslutningar
- Schemaposter
- Tabellposter

Implementeringen stöder också följande avancerade funktioner:
- En flertrådad implementering för både hämtning av API-token och rader ger ett gränssnitt som inte blockeras
- API som helt kan avbrytas
- Stöd för stegvis inläsning av objekt i resultatvyn (fetchMore-API)

![bild39](images/entries/a4d260146fe4267a34d9db97495df2b244f5d7ff.gif)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Dataleverantörer
### Funktion: Transaktioner i MSSQL-leverantören
Transaktionsstöd har lagts till i MSSQL-dataleverantören.

Inga ändringar har gjorts i gränssnittet. Transaktionsredigering aktiveras som för andra leverantörer genom att markera ”Skapa automatiskt transaktionsgrupper där det är möjligt” på fliken Datakällor i projektegenskaperna.

Som standard blockerar en pågående transaktion i MSSQL andra klienters åtkomst till samma data. Om en klient startar en transaktion och lägger till eller ändrar ett objekt i en tabell blockeras exempelvis andra klienters läsning från tabellen tills transaktionen är klar.

Det finns ett konfigurationsalternativ på databasnivå, `READ_COMMITTED_SNAPSHOT`, som är `OFF` som standard.

När den aktiveras fungerar databasen mer som andra relationsdatabassystem, till exempel PostgreSQL. Transaktioner blockerar då inte och databasen kan stödja flera versioner av data. Egenskapen konfigureras på databasnivå av administratören och kan inte ställas in automatiskt av QGIS vid anslutning. Den kan dock aktiveras med följande fråga:
``` sql
ALTER DATABASE my_db SET READ_COMMITTED_SNAPSHOT ON
```
När transaktioner önskas rekommenderas det i de flesta fall att aktivera alternativet för att undvika låsningar i QGIS eller andra klienter.

Funktionen finansierades av [ms.GIS](http://www.msgis.com)

Den här funktionen utvecklades av [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funktion: Visa systemtabeller och interna tabeller vid val av underlager
En kryssruta har lagts till i dialogrutan för val av underlager för att styra om systemtabeller och interna tabeller ska visas. Den är avmarkerad som standard men är användbar när en systemtabell behöver läsas in i QGIS för visning eller bearbetning.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läs och konvertera metadata automatiskt från ESRI Personal Geodatabases
Tidigare stöddes detta för File Geodatabases och .shp.xml-metadata. Nu stöds även ESRI Personal Geodatabases (.mdb-filer).

Kräver GDAL 3.4 eller senare

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Skapa en generisk dataleverantör för alla filbaserade datakällor
Leverantören använder API:et QgsProviderRegistry::querySublayers för att automatiskt skapa lämpliga dataposter i bläddraren för alla filbaserade källor, oavsett underliggande leverantör som mdal, gdal, ogr, pdal eller ept.

Det gör det möjligt att samla källor som kan hanteras av flera leverantörer i en enda behållarpost i bläddraren, som kan expanderas för att visa relaterade eller nästlade element. Exempelvis kan GeoPDF- och KML/KMZ-filer innehålla raster- och vektorlager, medan .nc-filer kan öppnas som nät eller raster beroende på dataleverantör.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funktion: Aktivera flera MetadataUrls
QGIS Server stödde tidigare bara en metadata-URL men kan nu ange flera metadataändpunkter i tjänstedefinitionen.

![bild40](images/entries/8e644bb4823b8da291e1e2b2dd1ca472d3d57246.webp)

Funktionen finansierades av [Ifremer](https://wwz.ifremer.fr/)

Funktionen utvecklades av [Étienne Trimaille](https://github.com/Gustry)
### Funktion: Lägg till versionsinformation i QGIS Servers kommandoradsverktyg
Kommandoradsverktyg brukar ha argument som `-v` och `--version`. Nu har `--version` och dess alias `-v` lagts till för att visa QGIS versionsinformation för följande verktyg:
- qgis_process
- qgis_mapserv.fcgi
- qgis_mapserver

Funktionen finansierades av [3Liz](https://www.3liz.com/)

Funktionen utvecklades av [Étienne Trimaille](https://github.com/Gustry)
## Programmerbarhet
### Funktion: Gör vektorplattskodaren skriptbar
Ytterligare en metod, `writeSingleTile`, i `QgsVectorTileWriter` har gjorts tillgänglig för att koda en enskild vektorplatta till en minnesbuffert. Det kan vara användbart i PyQGIS- och QGIS Server-arbetsflöden som stöder vektorplattor.

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
### Funktion: Koda och skriv vektorplattor i andra referenssystem än EPSG:3857
QGIS API stöder nu kodning och skrivning av vektorplattor i andra referenssystem än EPSG:3857.

Enligt specifikationen för Mapbox Vector Tile representerar en vektorplatta data med en kvadratisk utbredning i en projektion. Den bör innehålla information om utbredning och projektion. Filformatet förutsätter att avkodaren känner till dessa innan plattan avkodas.

Den här funktionen finansierades av Ifremer

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
### Funktion: DistanceWithin-filter för QgsFeatureRequest
QgsFeatureRequest har fått ett alternativ för att begära objekt inom ett visst avstånd från en referensgeometri.

Den nya uppräkningstypen Qgis::SpatialFilterType anger om en begäran saknar spatialt filter, använder ett BoundingBox-filter via setFilterRect eller det nya DistanceWithin-filtret.

Följande begäran hämtar exempelvis alla objekt inom 50 kartenheter från den angivna linjesträngen:
``` python
QgsFeatureRequest().setDistanceWithin(QgsGeometry.fromWkt('LineString(0 0, 10 0, 12 1)'), 50)
```
Avståndsfilter fungerar som begränsningsrutefilter och är oberoende av attribut- och id-filter, exempelvis objekt-id:n eller uttryck.

Dataleverantörens objektiteratorer kan delegera avståndssökningen till bakomliggande system. PostgreSQL-leverantören kan till exempel använda en ST_DWithin-fråga för att utnyttja indexet optimalt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: API för förvalda värden i kombinationsrutor
Ett API har lagts till som låter en strängparameter visas som en kombinationsruta med förinställda val i de grafiska verktygen för Bearbetning.

I vissa fall vill man begränsa de värden som visas när användaren ska ange en strängparameter som bör motsvara en lista med fördefinierade ”giltiga” värden. Värdena varierar dock mellan installationer.

En parameter för ”skrivarnamn” kan till exempel låta användaren välja ett namn från listan över installerade skrivare. Eftersom namnen varierar mellan installationer passar en uppräkningstyp inte för detta.

Detta stöds nu genom att ange alternativet ”value_hints” i gränssnittskomponentens metadata, enligt följande exempel.

Alternativet vägleder användaren till giltiga strängvärden i det grafiska gränssnittet för bearbetningsalgoritmer. Det begränsar inte värden från PyQGIS eller andra körsätt utan gränssnittet. Algoritmerna bör kunna hantera andra värden på ett lämpligt sätt.
``` python
param = QgsProcessingParameterString( 'PRINTER_NAME', 'Printer name')
# show only printers which are available on the current system as options
# for the string input.
param.setMetadata( {'widget_wrapper': { 'value_hints': ['Inkjet printer', 'Laser printer'] } })
```
Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Klassen QgsExifTools kan hämta taggvärden
Klassen QgsExifTools kan nu hämta enskilda EXIF-taggar från bilder med funktionen readTag.

Till exempel: `QgsExifTools.readTag('/my/photo/0997.JPG'), 'Exif.Image.DateTime')`

Kända EXIF-taggar som representerar tidsvärden konverteras automatiskt till Q{Date,Time,DateTime}-objekt. Det förenklar arbetet med taggarna och gör att de fungerar väl med andra delar av QGIS API.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Viktiga rättningar
### Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Tolkningsproblem med WFS/GML, men QGIS läser in GML som fil utan problem? | [#45017](https://github.com/qgis/QGIS/issues/45017) | Inget fel |  |  |
| POST-begäran för att ändra tidsstämpeln följer inte angivet format | [#44990](https://github.com/qgis/QGIS/issues/44990) | Åtgärdas inte/inte ett fel |  |  |
| Varningsmeddelandet ”Cannot create temporary SpatiaLite cache” när många WFS-lager läggs till | [#44971](https://github.com/qgis/QGIS/issues/44971) | Dubblett |  |  |
| QGIS skapar ett ogiltigt filter för WFS GetFeature-begäran | [#43957](https://github.com/qgis/QGIS/issues/43957) | [PR #45043](https://github.com/qgis/QGIS/pull/45043) | [PR #45053](https://github.com/qgis/QGIS/pull/45053) |  |
| Ett WFS-lager återges inte när begärt CRS skiljer sig från projektets CRS och alternativet ”Begär bara objekt som överlappar vyutbredningen” är valt | [#44054](https://github.com/qgis/QGIS/issues/44054) | [PR #45044](https://github.com/qgis/QGIS/pull/45044) | [PR #45047](https://github.com/qgis/QGIS/pull/45047) |  |
| Ett WFS-lager med filter för ett attribut som saknas blir ogiltigt när det läggs till | [#43950](https://github.com/qgis/QGIS/issues/43950) | [PR #45045](https://github.com/qgis/QGIS/pull/45045) | [PR #45052](https://github.com/qgis/QGIS/pull/45052) |  |
| Ett nytt Shapefile-lager skriver över befintliga filer utan varning | [#44299](https://github.com/qgis/QGIS/issues/44299) | [PR #45207](https://github.com/qgis/QGIS/pull/45207) | [PR #45240](https://github.com/qgis/QGIS/pull/45240) |  |
| QGIS i Linux kraschar när många GeoPackage-filer öppnas samtidigt | [#43620](https://github.com/qgis/QGIS/issues/43620) | [PR #45211](https://github.com/qgis/QGIS/pull/45211) | Nej |  |
| Krasch i QgsPointCloudLayerRenderer när stängning sker medan återgivning pågår | [#44144](https://github.com/qgis/QGIS/issues/44144) | [PR #45227](https://github.com/qgis/QGIS/pull/45227) | [PR #45241](https://github.com/qgis/QGIS/pull/45241) |  |
| Geobearbetningsverktyg får libgeos att utlösa SIGBUS | [#45226](https://github.com/qgis/QGIS/issues/45226) | [geos PR 481](https://github.com/libgeos/geos/pull/481) | Ej tillämpligt |  |
| QGIS kraschar efter inläsning av WMS-lager via skript och in- och utzoomning | [#44095](https://github.com/qgis/QGIS/issues/44095) | [PR #45254](https://github.com/qgis/QGIS/pull/45254) | Nej | Främst ett användningsproblem |
| Oväntat stort heltal i GeoPackage | [#45178](https://github.com/qgis/QGIS/issues/45178) | Inget fel |  |  |
| Attribut: knappen Uppdatera alla skapar skadade fält i en GeoJSON-fil | [#45139](https://github.com/qgis/QGIS/issues/45139) | [GDAL PR 4552](https://github.com/OSGeo/gdal/pull/4552) | Ej tillämpligt |  |
| WFS-anslutningshanteraren använder inte adresserna i GetCapabilities-dokumentet konsekvent | [#45242](https://github.com/qgis/QGIS/issues/45242) | [PR #45267](https://github.com/qgis/QGIS/pull/45267) | [PR #45273](https://github.com/qgis/QGIS/pull/45273) |  |
| QGIS kraschar om nätverksanslutningen bryts medan ett rasterlager är inläst | [#45293](https://github.com/qgis/QGIS/issues/45293) | [GDAL PR 4560](https://github.com/OSGeo/gdal/pull/4560) | Ej tillämpligt |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Even Rouault](https://www.spatialys.com/)
### Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Datakällhanteraren: dialogrutan för ArcGIS REST Server stängs när ett lager läggs till | [#45050](https://github.com/qgis/QGIS/issues/45050) | [PR #45059](https://github.com/qgis/QGIS/pull/45059) | Ej tillämpligt |  |
| Alternativet ”Visa nodata-värde som” saknas i rasterlagrets egenskaper | [#44949](https://github.com/qgis/QGIS/issues/44949) | [PR #45063](https://github.com/qgis/QGIS/pull/45063) | Inte kritiskt |  |
| Rasterlagret återges inte efter byte av datakälla i kombination med ett visst layoutobjekt | [#44929](https://github.com/qgis/QGIS/issues/44929) | [PR #45074](https://github.com/qgis/QGIS/pull/45074) | [PR #45083](https://github.com/qgis/QGIS/pull/45083) |  |
| Uppdatera markerade objekt-id:n innan featuresDeleted skickas | [#44921](https://github.com/qgis/QGIS/issues/44921) | [PR #45078](https://github.com/qgis/QGIS/pull/45078) | Inte kritiskt |  |
| sample() och identify() i QgsRasterDataProvider ger inte alltid samma värde | [#44902](https://github.com/qgis/QGIS/issues/44902) | [PR #45086](https://github.com/qgis/QGIS/pull/45086) | [PR #45145](https://github.com/qgis/QGIS/pull/45145) |  |
| Kopiering av objekt med flerradiga strängar till ett annat projekt fungerar inte korrekt | [#44989](https://github.com/qgis/QGIS/issues/44989) | [PR #45129](https://github.com/qgis/QGIS/pull/45129) | Inte kritiskt |  |
| Projicering av etikettkoordinater för multipunktgeometri får QGIS att krascha | [#45148](https://github.com/qgis/QGIS/issues/45148) | [PR #45150](https://github.com/qgis/QGIS/pull/45150) | Nej |  |
| Vissa inställningar saknas vid kopiering och inklistring av stilkategorin ”Formulär” | [#45146](https://github.com/qgis/QGIS/issues/45146) | Åtgärdas kanske inte, kontrollerar med m-kuhn och 3nids |  |  |
| QGIS kraschar när en ny punkt läggs till i ett minnesbaserat multipunktlager | [#45152](https://github.com/qgis/QGIS/issues/45152) | [PR #45157](https://github.com/qgis/QGIS/pull/45157) |  |  |
| Attribut: knappen Uppdatera alla skapar skadade fält i en GeoJSON-fil | [#45139](https://github.com/qgis/QGIS/issues/45139) | [PR #45174](https://github.com/qgis/QGIS/pull/45174) | Nej |  |
| WMS-överordnat lager som lagts till via QGIS webbläsarpanel använder inte standardstilen | [#45192](https://github.com/qgis/QGIS/issues/45192) | [PR #45209](https://github.com/qgis/QGIS/pull/45209) | Nej |  |
| Färgkontrollen ”Visa nodata som” uppdateras inte automatiskt i panelen för lagerstilsättning | [#45132](https://github.com/qgis/QGIS/issues/45132) | [PR #45264](https://github.com/qgis/QGIS/pull/45264) | Ej tillämpligt |  |
| PostGIS-fel vid ändring av attribut (fältvärde och geometri): den förberedda satsen ”updatefeature” finns redan | [#45100](https://github.com/qgis/QGIS/issues/45100) | [PR #45266](https://github.com/qgis/QGIS/pull/45266) | i kö |  |
| Fält saknas vid åsidosättning av teckensnittsstil för attributtabellen i layouthanteraren | [#45098](https://github.com/qgis/QGIS/issues/45098) | [PR #45269](https://github.com/qgis/QGIS/pull/45269) | i kö |  |
| Ett WFS-lager från QGIS Server återges inte på grund av problem med koordinaternas axelordning | [#45216](https://github.com/qgis/QGIS/issues/45216) | [PR #45270](https://github.com/qgis/QGIS/pull/45270) | Inte kritiskt |  |
| Raster återges inte med identitetstransformation som skapats med rasterio | [#45324](https://github.com/qgis/QGIS/issues/45324) | Kontrollerat, förmodligen inget fel |  |  |
| SQL-fråga från DB Manager körs två gånger | [#45318](https://github.com/qgis/QGIS/issues/45318) | [PR #45351](https://github.com/qgis/QGIS/pull/45351) | i kö |  |
| Det går inte att använda lager vars namn börjar med en siffra i ett virtuellt lager | [#45347](https://github.com/qgis/QGIS/issues/45347) | [PR #45354](https://github.com/qgis/QGIS/pull/45354) | i kö |  |
| Visa antal objekt räknar NULL i kategorin noll | [#45280](https://github.com/qgis/QGIS/issues/45280) | [PR #45361](https://github.com/qgis/QGIS/pull/45361) | i kö |  |
| Kopiering av en tabell med dra och släpp i QGIS webbläsarpanel (2) kopierar inte tabellstrukturen korrekt | [#45286](https://github.com/qgis/QGIS/issues/45286) | [PR #45375](https://github.com/qgis/QGIS/pull/45375) | Nej |  |
| Fel histogram för rasterdatatypen byte | [#45379](https://github.com/qgis/QGIS/issues/45379) | [PR #45400](https://github.com/qgis/QGIS/pull/45400) | i kö |  |
| Inkonsistent mönsterhantering i QgsServerOgcApiHandler | [#45439](https://github.com/qgis/QGIS/issues/45439) | [PR #45450](https://github.com/qgis/QGIS/pull/45450) | i kö |  |
| QGIS Server – WMS-anropet GetPrint misslyckas med ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | [PR #45521](https://github.com/qgis/QGIS/pull/45521) | i kö |  |
| Nyckeln projectsInDatabase lagras inte i XML för PostGIS-anslutningar | [#45508](https://github.com/qgis/QGIS/issues/45508) | [PR #45523](https://github.com/qgis/QGIS/pull/45523) | i kö |  |
| När värden ändras i attributtabellens formulärläge aktiveras inte knappen Spara | [#45527](https://github.com/qgis/QGIS/issues/45527) | [PR #45532](https://github.com/qgis/QGIS/pull/45532) | i kö |  |
| Skapande av SpatiaLite-utlösare i DB Manager fungerar inte | [#45420](https://github.com/qgis/QGIS/issues/45420) | [PR #45553](https://github.com/qgis/QGIS/pull/45553) | Nej |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| QGIS 3.20 på Mac kraschar när vissa Qt-signaler skickas | [#44182](https://github.com/qgis/QGIS/issues/44182) | [QGIS-Mac-Packager Incheckning bf925f311](https://github.com/qgis/QGIS-Mac-Packager/commit/bf925f3118a5d51080dfed46dddcb7cba3bbbc00) | Ej tillämpligt |  |
| Kan inte visa LAS-filer skrivna i WGS84-koordinater (EPSG:4326) | [#44755](https://github.com/qgis/QGIS/issues/44755) | Dubblett av [#41765](https://github.com/qgis/QGIS/issues/41765) |  |  |
| macOS: Symbolen \__cg_jpeg_resync_to_restart hittas inte vid omprojektion av rasterlager med GDAL warp på macOS | [#40164](https://github.com/qgis/QGIS/issues/40164) | Nej | Nej | Inte längre ett problem i nattbygget (qgis-deps-0.9) |
| Datakällhanteraren identifierar PostGIS-rastrets utbredning felaktigt i macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | [PR #45322](https://github.com/qgis/QGIS/pull/45322) | i kö |  |
| Ikonerna syns inte i lageranteckningarna | [#44425](https://github.com/qgis/QGIS/issues/44425) | [PR #45332](https://github.com/qgis/QGIS/pull/45332) | Ej tillämpligt |  |
| Det går inte att öppna ASCII-filer för FLO-2D i nätlagret | inte rapporterat | [PR #45349](https://github.com/qgis/QGIS/pull/45349) | Ej tillämpligt |  |
| Kodningsproblem vid användning av GRASS-bearbetningsverktyget i macOS | [#41870](https://github.com/qgis/QGIS/issues/41870) | [PR #45399](https://github.com/qgis/QGIS/pull/45399) | Inte kritiskt – en tillfällig lösning finns |  |
| Import av Matplotlibs Qt-bakände fungerar inte på Mac | [#45398](https://github.com/qgis/QGIS/issues/45398) | Utredning |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Felrättningar av Sandro Santilli
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Gör QgsGeos::prepareGeometry och QgsGeos::cacheGeos idempotenta | inte rapporterat | [PR #45147](https://github.com/qgis/QGIS/pull/45147) |  |  |
| Lägg till metoden distanceWithin i den virtuella klassen QgsGeometryEngine | inte rapporterat | [PR #45057](https://github.com/qgis/QGIS/pull/45057) |  |  |
| Tillåt anrop av testdata_pg.sh från valfri katalog | inte rapporterat | [PR #45378](https://github.com/qgis/QGIS/pull/45378) |  |  |
| Gör TestPyQgsPostgresProvider.testGeneratedColumns idempotent | inte rapporterat | [PR #45415](https://github.com/qgis/QGIS/pull/45415) |  |  |
| Förbättra dokumentationen och skriptet för PostgreSQL-testdatabasens konfiguration | inte rapporterat | [PR #45413](https://github.com/qgis/QGIS/pull/45413) |  |  |
| Lägg till GEOS DistanceWithin-API | [GEOS Ärende #1124](https://trac.osgeo.org/geos/ticket/1124) | [GEOS commit #ba10ba4508a](https://trac.osgeo.org/geos/changeset/ba10ba4508af887a1a78bbc632ab45d89ce3242c/git) | [GEOS-ärende #472](https://github.com/libgeos/geos/issues/472) |  |
| Gör PostGIS-datakällans test idempotent | [#45417](https://github.com/qgis/QGIS/issues/45417) | [PR #45418](https://github.com/qgis/QGIS/pull/45418) |  |  |
| Använd GEOSDistanceWithin när det är tillgängligt | inte rapporterat | [PR #45340](https://github.com/qgis/QGIS/pull/45340) |  |  |
| Minska antalet GEOS-konverteringar och geometriförberedelser | inte rapporterat | [PR #45195](https://github.com/qgis/QGIS/pull/45195) |  |  |
| Fler heuristiker för att avgöra om målkällan ska itereras | inte rapporterat | [PR #45339](https://github.com/qgis/QGIS/pull/45339) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Sandro Santilli](https://strk.kbt.io/)
### Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Mer const i geometri | Inte rapporterat/prestanda | [PR #45217](https://github.com/qgis/QGIS/pull/45217) |  |  |
| Förbättra dokumentationen för QgsFeature::setId med en varning | [#44898](https://github.com/qgis/QGIS/issues/44898) | [PR #45189](https://github.com/qgis/QGIS/pull/45189) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Geometrikontroll: förstora FeatureID | [#44250](https://github.com/qgis/QGIS/issues/44250) | [PR #45191](https://github.com/qgis/QGIS/pull/45191) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Verktyget för brytpunkter: Åtgärdar flyttning av hörn i Z-lager när CRS skiljer sig åt (med Vincent Cloarec) | Inte rapporterat | [PR #45020](https://github.com/qgis/QGIS/pull/45020) | Inte bakåtportat. Nya metoder införs. |  |
| Åtgärda URI för Z/M-dimensioner via DB Manager | [#34894](https://github.com/qgis/QGIS/issues/34894) | [PR #45223](https://github.com/qgis/QGIS/pull/45223) | [PR #45304](https://github.com/qgis/QGIS/pull/45304) |  |
| [Rättning] Initiera stöd för kurvor i GeometryValidator | Inte rapporterat | [PR #45272](https://github.com/qgis/QGIS/pull/45272) |  |  |
| Kompileringen misslyckas: ”None” är inte medlem i ”QgsField::ConfigurationFlags” | [#44681](https://github.com/qgis/QGIS/issues/44681) | Åtgärdas inte/inte ett fel |  |  |
| Union misslyckas med ett punktlager och ett polygonlager | [#44801](https://github.com/qgis/QGIS/issues/44801) | Skillnad mellan GEOS 3.8 och 3.9 |  |  |
| Ringordningen i en MultiPolygon-WKT-sträng kan ge överlappande delar när hål tas bort (native:deleteholes) | [#44424](https://github.com/qgis/QGIS/issues/44424) | Åtgärdas inte just nu. GEOS kan lösa problemet men då försvinner Z/M och bågen segmenteras. |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Loïc Bartoletti](https://www.oslandia.com/)
### Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Regression: Algoritmen för att dela flerdelade objekt till enkeldelsobjekt ger ett Python-fel | [#45331](https://github.com/qgis/QGIS/issues/45331) | [PR #45348](https://github.com/qgis/QGIS/pull/45348) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Denis Rouzaud](https://www.opengis.ch/)
### Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Stilar i databasen fungerar inte för PostgreSQL-datakällan och lager utan geometri | [#44749](https://github.com/qgis/QGIS/issues/44749) | [PR #45075](https://github.com/qgis/QGIS/pull/45075) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Ikonen ”Lageranteckningar” visas inte vid kopiering och inklistring av en stil | [#44692](https://github.com/qgis/QGIS/issues/44692) | [PR #45302](https://github.com/qgis/QGIS/pull/45302) | Behövs inte |  |
| Tvetydiga JSON-fel | [#42832](https://github.com/qgis/QGIS/issues/42832) | Kunde inte återskapa felet |  |  |
| Attributtabell: objekt saknas vid kopiering och inklistring från arbetslager | [#42798](https://github.com/qgis/QGIS/issues/42798) | Kan inte återskapa (stängt) |  |  |
| Formulärvyn visar fel bifogade bilder vid bläddring mellan objekt | [#42705](https://github.com/qgis/QGIS/issues/42705) | Redan rättat |  |  |
| Verktyget Bygg virtuellt raster skapar ett extra lager vid markering och omordning av lager | [#44270](https://github.com/qgis/QGIS/issues/44270) | [PR #45092](https://github.com/qgis/QGIS/pull/45092) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Bilagekontrollens alternativ återställs när fältkontrollens egenskaper öppnas igen | [#45089](https://github.com/qgis/QGIS/issues/45089) | Dubblett |  |  |
| Tömda objektattribut behandlas inte som tömda och hindrar lagret från att sparas | [#39146](https://github.com/qgis/QGIS/issues/39146) | [PR #45176](https://github.com/qgis/QGIS/pull/45176) | [PR #45292](https://github.com/qgis/QGIS/pull/45292) |  |
| [Postgres] Standardvärde visas i stället för NULL | [#45198](https://github.com/qgis/QGIS/issues/45198) | [PR #45199](https://github.com/qgis/QGIS/pull/45199) | [PR #45291](https://github.com/qgis/QGIS/pull/45291) |  |
| Kopiering och inklistring av ett objekt sätter ett NULL-fält till dess ”standardvärde” i en GeoPackage | [#44544](https://github.com/qgis/QGIS/issues/44544) | Fråga: Ska standardvärdet utvärderas för ett NULL-fält när ett objekt kopieras och klistras in? |  |  |
| QGIS uttrycksbyggare kan inte tolka PostgreSQL-textlistor korrekt | [#45290](https://github.com/qgis/QGIS/issues/45290) | [PR #45321](https://github.com/qgis/QGIS/pull/45321) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Julien Cabieces](https://www.oslandia.com/)
### Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Återställ inte nätlagrets stil när lagrets datakälla ändras | [#45391](https://github.com/qgis/QGIS/issues/45391) | [PR #45392](https://github.com/qgis/QGIS/pull/45392) | Ej tillämpligt |  |
| Åtgärdar krasch vid återgivning av klippta objekt och klippta formresultat | [#45190](https://github.com/qgis/QGIS/issues/45190) | [Incheckning 6a4cdb36](https://github.com/qgis/QGIS/commit/6a4cdb36c91085c5bb1544fb02da1f83467a29d7) | [PR #45422](https://github.com/qgis/QGIS/pull/45422) |  |
| Åtgärda krasch med kartans etikettverktyg i projekt med vektorplattelager | [#44486](https://github.com/qgis/QGIS/issues/44486) | [PR #45311](https://github.com/qgis/QGIS/pull/45311) | [PR #45390](https://github.com/qgis/QGIS/pull/45390) |  |
| Åtgärda att symbolstorlekar i meter vid skala inte får vara negativa | [#45298](https://github.com/qgis/QGIS/issues/45298) | [Incheckning 360351a](https://github.com/qgis/QGIS/commit/360351a02704c370545fb8f92c0bdafbdfa35b2e) | Inte lämpligt att bakåtportera |  |
| Åtgärda överskrivning av standardstilen för GeoPackage-lager | [#42811](https://github.com/qgis/QGIS/issues/42811) | [Incheckning eef6939b96](https://github.com/qgis/QGIS/commit/eef6939b96407b3d050988be4a0eeb692ffc5b68) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Åtgärdar låsning vid återgivning av linjer med streckmönster där alla värden är 0 | [#41994](https://github.com/qgis/QGIS/issues/41994) | [Incheckning f4e2e900](https://github.com/qgis/QGIS/commit/f4e2e900eed16633ef0198f7b9a9152f395e173a) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Uppdatera verktygsfältens standardplaceringar | inte rapporterat | [Incheckning 77be95feac](https://github.com/qgis/QGIS/commit/77be95feac7391e58f6bd487f30e09ed8ed63651) | Ej tillämpligt |  |
| Skriv inte över befintliga datadefinierade uttryck när ett interaktivt kartverktyg används för att flytta, rotera eller redigera etiketter | [PR #45279](https://github.com/qgis/QGIS/pull/45279) | [Incheckning b30c17f0](https://github.com/qgis/QGIS/commit/b30c17f07d00850597d8bb1b2cfb1f454498b391) | Ej tillämpligt |  |
| Åtgärda krasch vid avslut när CAD-panelen är öppen | inte rapporterat | [Incheckning 1fb21f69f](https://github.com/qgis/QGIS/commit/1fb21f69fede05cabb8f1d27a8ad24564ae16f3d) | Ej tillämpligt |  |
| Åtgärdar att regelbaserad symbologi inte fungerar för kolumner med ”-” i namnet | [#44379](https://github.com/qgis/QGIS/issues/44379) | [Incheckning 51fa9840](https://github.com/qgis/QGIS/commit/51fa9840248135a7fe7ee181b7d645f3c591c9cc) | [Incheckning 797367dde](https://github.com/qgis/QGIS/commit/797367dde65d6ab06f39f5c4636c2127c67aa9d1) |  |
| Undvik låsningar när symbolikoner ritas med olämpliga storlekar i kartenheter | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45233](https://github.com/qgis/QGIS/pull/45233) | Inte lämpligt att bakåtportera |  |
| Åtgärda felaktig visning av z/m-värden i CAD-panelen när ett lager utan z/m valts | inte rapporterat | [Incheckning 55a76d1d](https://github.com/qgis/QGIS/commit/55a76d1d867c32f52ae4bd38ed671d44aa3ae92e) | Ej tillämpligt |  |
| Gör avbrytning av kartritning med komplexa effekter snabbare | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45212](https://github.com/qgis/QGIS/pull/45212) | Inte lämpligt att bakåtportera |  |
| Tillåt CAD-panelen för geografiska referenssystem men låt endast begränsningar för x/y/z/m anges | inte rapporterat | [PR #45185](https://github.com/qgis/QGIS/pull/45185) | Inte lämpligt att bakåtportera |  |
| Åtgärda krasch när symbolegenskaper öppnas för ett lager med en inbäddad återgivare som inte är kompatibel med inbäddade återgivare | [#45159](https://github.com/qgis/QGIS/issues/45159) | [PR #45193](https://github.com/qgis/QGIS/pull/45193) | Ej tillämpligt |  |
| Åtgärda QgsMapToolCapture-koordinater när verktyget är kopplat till ett lager som inte är ett vektorlager och lagrets referenssystem skiljer sig från kartdukens | inte rapporterat | [PR #45183](https://github.com/qgis/QGIS/pull/45183) | Ej tillämpligt |  |
| Åtgärdar återgivning av geometrigeneratorer utanför vektorlager | [#39159](https://github.com/qgis/QGIS/issues/39159) | [PR #45165](https://github.com/qgis/QGIS/pull/45165) | Inte lämpligt att bakåtportera |  |
| Åtgärdar att färganpassning försvinner vid konfigurering av återgivare med geometrigeneratorer | [#38377](https://github.com/qgis/QGIS/issues/38377) | [PR #45166](https://github.com/qgis/QGIS/pull/45166) | Inte lämpligt att bakåtportera |  |
| Åtgärdar återgivning av interpolerade linjesymbollager utanför vektorlager | [#45028](https://github.com/qgis/QGIS/issues/45028) | [PR #45164](https://github.com/qgis/QGIS/pull/45164) | Ej tillämpligt |  |
| Åtgärda dokumentationen för QgsGeometry.fromPolygonXY | [#45099](https://github.com/qgis/QGIS/issues/45099) | [Incheckning 3d599fe4](https://github.com/qgis/QGIS/commit/3d599fe4b5574e7c916133171e097163cae51e32) | Ej tillämpligt |  |
| Åtgärda digitalisering med CAD-panelen när lagrets och kartdukens referenssystem skiljer sig | inte rapporterat | [PR #45108](https://github.com/qgis/QGIS/pull/45108) | Ej tillämpligt |  |
| Åtgärda bakgrundens förskjutning när roterad text ritas | [#44907](https://github.com/qgis/QGIS/issues/44907) | [PR #45425](https://github.com/qgis/QGIS/pull/45425) | Väntar |  |
| Maskera komplexa källsträngar korrekt i bearbetningshistorikens logg | [#45403](https://github.com/qgis/QGIS/issues/45403) | [PR #45426](https://github.com/qgis/QGIS/pull/45426) | Väntar |  |
| Åtgärdar hantering av ADF-filer i QGIS webbläsarpanel | inte rapporterat | [PR #45393](https://github.com/qgis/QGIS/pull/45393) | Inte lämpligt att bakåtportera |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
