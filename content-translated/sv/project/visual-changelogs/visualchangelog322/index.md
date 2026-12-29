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

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle som ger människor verktyg för geografiska beslut blir bättre för hela mänskligheten.

{{<table-of-contents >}}
## Annoteringar
### Funktion: Egenskaper och effekter för anteckningslager
Ytterligare egenskaper för anteckningslager omfattar nu följande:
- Ett fönster med anteckningslagrets egenskaper, med grundläggande information om lagret och alternativ för skalintervall, opacitet, blandningsläge och ritningseffekter
- Ett alternativ för att visa huvudanteckningslagrets egenskaper via verktygsfältet för anteckningar. Huvudlagret är det dolda lager som alltid finns ovanför alla andra kartlager, så dess egenskapsfönster kan inte öppnas via lagerträdet
- Alternativ för att interaktivt ändra ett anteckningslagers opacitet, blandningsläge och ritaeffekt i lagerstilpanelen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Redigera noder i ett anteckningsobjekt
Verktyget Ändra annotering kan nu redigera noder i ett anteckningsobjekt genom att klicka på en befintlig nod och flytta den. Följande vanliga QGIS-interaktioner används:
- Vänsterklicka för att börja flytta
- Vänsterklicka en andra gång för att tillämpa ändringarna
- Högerklicka för att avbryta
- Markera en nod och tryck på Delete för att ta bort den
- Dubbelklicka på ett segment för att lägga till en nod

![bild2](images/entries/4510afc65b63bab4ab46e0408a6c4c4207aff40f.gif)

Funktionen finansierades av den schweiziska QGIS-användargruppen.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Flytta markerad anteckning med piltangenterna
Ett markerat anteckningsobjekt kan flyttas med piltangenterna.

Kortkommandona följer samma mönster som för layoutobjekt:
- `shift + cursor`: Stort steg
- `alt + cursor`: Flytta 1 px

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Verktyg för att skapa linje- och polygonanteckningar
Funktioner för att skapa nya linje- och polygonanteckningar har lagts till i anteckningsverktygen.

De stöder samma interaktioner som när vektorobjekt ritas, till exempel fästning, spårning, CAD-panelen, Backsteg för att ta bort brytpunkter samt lägen för kurvor och strömmande digitalisering.

Funktionen finansierades av QGIS Swiss User Group

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Nytt verktyg för punkttext
Ett ramverk har skapats för kartverktyg som skapar nya anteckningsobjekt, inklusive punkttextanteckningar.

![bild3](images/entries/4822b0a64c8a57a049ae15acb8c77a27709172d5.gif)

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Verktygsfältet Anteckningar
Ett nytt verktygsfält för anteckningar har lagts till med följande åtgärder:
- Skapa ett nytt tomt anteckningslager i det aktuella projektet.
- Verktyget ”Ändra anteckningar” ger ett gränssnitt för att redigera befintliga anteckningar.

Följande åtgärder stöds:
- Klicka på en befintlig anteckning för att markera den och visa dess egenskaper i lagerstilspanelen, inklusive symbol, referensskala och Z-index.
- Vänsterklicka på en markerad anteckning för att flytta den. Högerklicka eller tryck på Esc för att avbryta, eller vänsterklicka igen för att bekräfta.
- Tryck på Delete när en anteckning är markerad för att ta bort den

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
Öppnar en filhanterare och markerar filen direkt

Rättar också åtgärden ”Filegenskaper” så att den visas oavsett filtyp och inte visas felaktigt i vissa fall.

![bild4](images/entries/f80090adb3c2f85fa81b5689741afd936f8d5439.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Symbolik
### Funktion: Anpassade enheter för symbollager med geometrigenerator
Geometrigeneratorer har nu ett alternativ för att välja vilka enheter de returnerade geometrierna ska använda. Tidigare stöddes bara enheterna i lagrets referenssystem. Det är särskilt användbart när symbolen inte är kopplad till ett lager, till exempel i layoutobjekt.

Uppdateringen erbjuder följande enheter:
- Kartenheter (standard, som tidigare)
- Millimeter
- Pixlar
- Tum
- Punkter

När millimeter, pixlar, tum eller punkter väljs blir variabeln \@map_geometry tillgänglig i uttrycket med objektets geometri i de angivna enheterna relativt kartramen. Variabeln \$geometry är fortfarande tillgänglig i lagrets referenssystems kartenheter.

![bild5](images/entries/d1c6b0c69cf9dd8247d1dc0e370d0182b550f48a.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Referensskala för vektorlager
Ett alternativ för att konfigurera referensskalor för objektsymbolik i vektorlager har lagts till.

Det anger vid vilken kartskala symboliseringens och etiketternas storlek ska motsvara de angivna pappersenheterna, till exempel millimeter eller punkter. Storlekarna skalas sedan automatiskt efter förhållandet mellan referensskalan och den aktuella kartvyns skala.

Om ett linjelager till exempel har en 2 mm bred linje med referensskalan 1:2 000 återges objektet med 4 mm breda linjer vid kartskalan 1:1 000 och 1 mm vid 1:4 000.

Funktionen finansierades av North Road med tack till SLYR

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Alternativ för invertering av färger vid rasterrendering
Det går nu att invertera färgerna i ett raster vid återgivning med det nya alternativet Invertera färger. Det kan vara användbart i många situationer. En ljus rasterbaskarta kan till exempel snabbt göras till en mörk baskarta utan att en ny rasterdatamängd behöver skapas.

![bild6](images/entries/0fc6bce9e9240b7e354b84d7477439798fd64a59.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Etikettering
### Funktion: Ange enhet för datadefinierad etikettrotation
Ange vinkelenhet för datadefinierad etikettrotation

![bild](images/entries/126294292-06c91bd5-83d2-4d6f-88a2-38fa2d303c86.webp)

![Peek 2021-08-29 14-38](images/entries/131250678-52360214-31a9-4cf9-ad84-b10a4f78c431.gif)

Funktionen utvecklades av [Damiano Lombardi](https://github.com/domi4484)
## Mesh
### Funktion: Skapa nytt meshlager
QGIS stöder nu skapande av nya meshlager.

Följande format stöds när mesh skapas:
- Nytt tomt meshlager
- Ny meshstruktur baserad på befintlig mesh i projektet
- Ny meshstruktur baserad på befintlig mesh från en fil

![bild9](images/entries/8ba4033bf4f8eea7e3776db420b34d6c51358859.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Redigera meshstrukturen
QGIS stöder nu redigering av meshstrukturen med kontroller av att strukturen är konsekvent och möjlighet att ångra och göra om redigeringar.

Klassen `QgsMeshEditor` har införts i QGIS Python-API för redigeringsåtgärder. Klassen QgsTopologicalMesh är inte tillgänglig i Python-API:et men används för att säkerställa att redigerade nätelement förblir topologiskt korrekta och för att ändra data.

![bild10](images/entries/71bed70b1ced3fef5e3b8190cc613f3cb60f0fac.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Redigeringslivscykel för meshstrukturen
Funktionen har införts inom ramen för [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), som beskriver införandet av verktyg för nätredigering, ändrar användargränssnittet och gör nya funktioner tillgängliga i API:et.

Redigering av nätramar stöder nu alla åtgärder för redigeringssessionens livscykel, inklusive att starta, spara, återställa och avbryta, precis som för vektorlager.

![bild11](images/entries/9463f4559796ff4808fcd05d1ffbec3aa6d6bae4.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Kartverktyg för att redigera mesh
Funktionen har införts inom ramen för [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), som beskriver införandet av verktyg för nätredigering.

Kartverktyget för meshredigering stöder nu följande åtgärder:
- Lägg till hörn och ytor
- Markera hörn och ytor
- Ta bort hörn och ytor
- Ändra hörnens Z-värden
- Flytta hörn
- Arbeta med kanter
- Dela ytor

![bild12](images/entries/ce164b754aff6438bb6db52a4d5c2eb3e103af62.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Förbättrad avancerad nätredigering
Funktionen har införts inom ramen för [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), som beskriver införandet av verktyg för nätredigering, ändrar användargränssnittet och gör nya funktioner tillgängliga i API:et.

QGIS gränssnitt har funktioner för Delaunay-triangulering och ytindelning, som nås via kartans snabbmeny när brytpunkter eller ytor i ett nätlager är markerade. Alternativen kan senare flyttas till knappar i nätverktygsfältet när fler funktioner införts.

![mapToolrefine](images/entries/125721486-055c4cc3-5309-4455-bc5c-e00d6f349bc4.gif)

QGIS API har också utökats för avancerad nätredigering med den nya abstrakta gränssnittsklassen QgsMeshAdvancedEditing. Klasser som härleds från den kan implementeras för avancerad redigering, till exempel för att skapa ytor som ska läggas till nätet eller utföra särskilda åtgärder på många ytor eller brytpunkter. En instans av QgsMeshAdvancedEditing skickas till en instans av QgsMeshEditor, och redigeringen tillämpas som andra redigeringsåtgärder.

Två avancerade redigeringsfunktioner ingår:
- Delaunay-triangulering
- Förfining av ytor

![bild14](images/entries/a914bfb8a85bf2ab2232e8bfad6c3af3cdd751cb.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Markera redigerbara nätdelar med polygon
Vid nätredigering kan användare nu välja nätelement inom ett digitaliserat område. Vänsterklicka för varje brytpunkt i polygonen och högerklicka för att slutföra och bekräfta den så att överlappande nätelement (ytor och brytpunkter) väljs. Backsteg tar bort den senaste brytpunkten och Esc återgår till normalt digitaliseringsläge.

Funktionen stöder två lägen med följande urvalskriterier:
- Element som vidrörs eller delvis omfattas markeras som standard (grön markering).
- Element som omfattas helt markeras (blå markering).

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
### Funktion: Transformera ett enskilt hörn
Ett nytt redigeringsläge för verktyget för nättransformering låter användaren importera koordinaterna för ett markerat hörn.

Knappen längst upp till höger i fönstret Transformera nätets brytpunkter växlar läget. När en enda brytpunkt väljs fylls fälten automatiskt i så att användaren kan justera dess koordinater.

![bild18](images/entries/2148b3024a51a218bafafbbe26f74c30692222f6.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Indexera om eller numrera om meshlager
Användare kan nu indexera om brytpunkter och ytor i ett nätlager under redigering. Omnumreringen optimerar nätet med Cuthill–McKee-algoritmen.

![bild19](images/entries/5da7e6705568488c08fbf7faaf311b2eca46c9da.gif)

Funktionen finansierades av [Hydrotec](https://www.hydrotec.de/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Anpassa nät efter polylinjer
Vid redigering kan objekt nu transformeras så att de följer en yta som definieras av befintliga polylinjer, eller brytlinjer. Ytorna tvingas följa brytlinjerna genom att kanterna på berörda ytor måste ligga på dem. Användaren kan välja brytlinjernas geometrier och sedan använda den särskilda knappen för att transformera skärande nätelement.

Följande alternativ finns för transformeringen:
- Lägg till nya hörn när linjerna skär interna kanter
- Interpolera Z-värdet för nya hörn från nätet eller linjerna
- Ange tolerans för att flytta befintliga hörn på plats och undvika nya hörn längs linjen inom angivet avstånd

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
### Funktion: Tillåt fysisk DPI för kartduken
En ny inställning gör det möjligt att använda skärmens fysiska DPI i stället för logisk DPI. Då återges symboler lika på enheter med hög och låg upplösning samt i mobilprogram som QField.

Inställningen är avstängd som standard för att symbolerna inte ska skalas annorlunda än i tidigare QGIS-versioner.

Funktionen utvecklades av [Matthias Kuhn](https://github.com/m-kuhn)
### Funktion: Datadefinierad opacitet för rasterlager
Ett nytt reglage gör det möjligt att datadefiniera ett rasters opacitet. Då kan rasterlagret visas på olika sätt i olika sammanhang, till exempel på olika sidor i en kartbok, beroende på ett annat lagers synlighet eller med hjälp av tidsvariabler.

Dessutom har tidsläget ”Rita bara om lagret” lagts till för rasterlager. Det gör att rastret ritas om för varje ny animeringsbild, precis som för vektorlager. Det kan till exempel vara användbart för att tona in eller ut ett rasterlager i en animering med tidsbaserade uttryck för återgivarens opacitet.

![bild23](images/entries/881acd52afafba75698f1d7668794b80b594baef.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Utskriftslayouter
### Funktion: Stöd för fördefinierade skalor i punktstyrda atlaser
Kartobjekt i layouter stöder nu läget med fördefinierade skalor när de styrs av punktbaserade kartböcker. Det ger rätt beteende när kartbokens objekt är flerpunktsgeometrier med olika stora omslutande rektanglar.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Indrag för grupper och undergrupper i teckenförklaringen
Två nya poster har lagts till i avsnittet ”Avstånd” i teckenförklaringens egenskaper:
- Indrag för gruppobjekt
- Indrag för undergruppsobjekt

Poster i grupper eller undergrupper flyttas åt höger med angivet avstånd. Symbolrutorna till vänster om posterna får också indrag.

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
### Funktion: Affin transformation i uttryck
Funktionen affine_transform har lagts till i QGIS-uttryck.

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
### Funktion: Rakt avstånd i 2D i uttryck
Funktionen straight_distance2d finns nu i QGIS-uttryck för att hämta det direkta euklidiska avståndet mellan den första och sista brytpunkten i ett objekt med kurvgeometri.

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
### Funktion: Lägg till uttryck för slingrighet
Funktionen sinuosity har lagts till i QGIS-uttryck.

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Nya funktioner för exif() och exif_geotag()
Två nya funktioner har lagts till i QGIS uttrycksmotor för att läsa exif-taggar från bildfiler:
- exif(path, tag) : returnerar värdet för en angiven taggsträng för bildfilens sökväg. Om den andra, valfria parametern utelämnas returneras ett kartobjekt med *alla* exif-taggar och deras värden.
- exif_geotag(path) : returnerar en punktgeometri från geotaggarna i bildfilen på den angivna sökvägen.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Digitalisering
### Funktion: Optimering av algoritmen för geometrifästning
Geometrifästningen har blivit mycket snabbare efter ytterligare optimering. Små värden för fästningsavstånd som fick QGIS att låsa sig är nu ett minne blott.

Funktionen finansierades av [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Konvertera till kurva med brytpunktsverktyget
Brytpunktsverktyget stöder nu konvertering till och från böjda brytpunkter med tangenterna ”C” och ”O”.

Dessutom har metoder för `convertVertex()` införts för objekten `QgsGeometry` och `QgsCompoundCurve` i QGIS API.

![bild25](images/entries/fcc006352c7b09e37d6d8511ecb7fe2ae6a8be50.gif)

Funktionen finansierades av [Schweiz QGIS-användargrupp](https://qgis.ch/)

Funktionen utvecklades av [Olivier Dalang](https://github.com/olivierdalang)
### Funktion: Lägg till stöd för Z och M i avancerad digitalisering
QGIS verktyg för avancerad digitalisering stöder nu inmatning av användardefinierade Z- och M-värden. Det ger betydligt bättre kontroll över nya digitaliserade objekt, till exempel komponenter i 3D-nätverk.

![bild26](images/entries/287d041be909700393995e3018fba76f41e09a67.gif)

Funktionen finansierades av Métropole Européenne de Lille \@Jean-Roc

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
## Datahantering
### Funktion: Stöd för dra och släpp i filwidgeten för extern lagring
Användare kan nu dra och släppa i widgeten för externa resurser när extern lagring har definierats och konfigurerats korrekt.

![bild27](images/entries/038bb187a174a4c491f3f2db6ef03cec5b75e43d.gif)

Funktionen finansierades av [Lille Metropole](https://www.lillemetropole.fr/)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Storlek och senaste ändringsdatum för filbaserade datamängder i dialogrutan för lageregenskaper
Informationspanelen i lageregenskaperna visar nu storlek och senaste ändringsdatum för filbaserade datamängder. Då behöver uppgifterna inte hämtas från filhanteraren. De visas också i informationsavsnittet i bläddrarpanelen. För datamängder som består av flera filer omfattar storleken alla hjälp- och sidofiler som ingår.

![bild28](images/entries/10c72ab958bb1e7a59f8f81afb81d33780ed0834.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Byt namn på filer i QGIS webbläsare
En namnbytesåtgärd har lagts till i undermenyn Hantera för filer i QGIS-bläddraren. Om filen motsvarar en rumslig datamängd med flera hjälp- eller sidofiler byter även dessa namn.

Dessutom varnas användarna om filen är ett lager i det aktuella projektet och får frågan om alla lagersökvägar ska uppdateras automatiskt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Flytta GPS-verktygens funktion för att lägga till GPX-lager till Datakällhanteraren
Funktionen för att lägga till GPX-lager har flyttats från GPS-insticksmodulen till den nya sidan ”Lägg till GPS-data” i Datakällhanteraren.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läs in projekt från GPKG med dra och släpp
Tidigare visades bara objektlager för inläsning i QGIS vid dra och släpp av GPKG-filer.

QGIS visar nu också projekt som är inbäddade i en GPKG-fil när filen dras till kartduken.

![bild29](images/entries/3672e8bb8d50bf1593252343da8fd8ff78a46535.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för extern lagring
QGIS innehåller nu ett API för extern lagring enligt förslaget i [QEP 196](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/196).

Implementeringen omfattar följande funktioner:
- API för extern lagring
- Register med alla bakändar för extern lagring
- SimpleCopy för extern lagring, som lagrar den valda externa resursen på en angiven plats på disken
- Stöd för WebDAV

Dessutom har en komponent lagts till för att konfigurera och visa bakändar och komponenter för extern lagring. Komponenten för lagringsläge (Fil eller Katalog) visas för närvarande inte när extern lagring har valts. Inställningar för relativa sökvägar är dolda eftersom de inte är relevanta för externa lagringsdata.

![bild30](images/entries/c16663cabec529b113bb73919141bf50bf142c9e.gif)

Funktionen finansierades av [Lille Metropole](https://www.lillemetropole.fr/)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Formulär och komponenter
### Funktion: Formuläråtgärder i designern för dra och släpp
Lageråtgärder är nu tillgängliga i formulär som använder designern för dra och släpp.

![bild31](images/entries/d8af279071ac38fdc63fbd3980077155db39bd0f.gif)

Funktionen finansierades av [Kanton Solothurn, Amt für Geoinformation](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Lagerpanelen
### Funktion: Använd platshållarikon i teckenförklaringen för rasterlager
En ny funktion gör det möjligt att välja en platshållarbild för ett raster- eller vektorlagers post i teckenförklaringen. Det är särskilt användbart för rasterlager med QGIS Server, eftersom GetLegendGraphic då kan returnera ett anpassat resultat i stället för långa listor med palettvärden.

![bild32](images/entries/f06524b9f422ee1ced55d9d79b816cabc5ea212d.webp)

Funktionen finansierades av [Canton of Glarus](https://www.gl.ch/verwaltung/bau-und-umwelt/hochbau/raumentwicklung-und-geoinformation/geoportal-kanton-glarus.html/808)

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
## Analysverktyg
### Funktion: Lägg till if() i rasterkalkylatorn
En länge efterfrågad funktion är stöd för enkla if()-satser i rasterkalkylatorn. Nu finns det stödet i QGIS.

Villkorssatser har länge stötts i rasterkalkylatorn, men uttryckens syntax och struktur var ofta omständliga och komplexa.

Rasterkalkylatorn stöder nu enkla villkorssatser med den vanliga syntaxen `if ( condition , option1 , option2 )`. Om villkoret är sant används det första alternativet, annars det andra.

![bild33](images/entries/c5d6968380879133ddb31ab2d0f755d6d2048402.gif)

Funktionen utvecklades av [Francesco Bursi](https://github.com/Franc-Brs)
### Funktion: Stöd för virtuella raster i rasterkalkylatorn
Stöd för dataleverantören för virtuella raster har lagts till i QGIS rasterkalkylator. Användare kan nu utföra rasterberäkningar utan att ange en utdatafil eller skriva resultatet till disken.

Alternativet aktiveras genom att markera kryssrutan ”Skapa raster vid behov i stället för att skriva lagret till disken” i rasterkalkylatorn och stöds även av PyQGIS-API:et.

De skapade rasterlagren kan användas i fortsatta analyser och ges användardefinierade namn. Om inget namn anges får rastret ett namn enligt formeln som skapade det.

![bild34](images/entries/844b2b463a26d035fe25d43d7221a24a570ac615.gif)

Funktionen utvecklades av [Francesco Bursi](https://github.com/Franc-Brs)
## Bearbetning
### Funktion: Parametertyp för anteckningslager i Bearbetning
En parametertyp för anteckningslager har lagts till i QGIS bearbetningsramverk, inklusive en ny algoritm för att konvertera objekt från huvudanteckningslagret till sekundära anteckningslager. Det gör att objekt som skapats i huvudlagret kan flyttas så att deras placering i lagerordningen kan ändras.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till POST-alternativ i bearbetningsalgoritmen FileDownloader
Lägg till ett val mellan GET- och POST-begäranden när en fil hämtas med FileDownloader.

Om POST-parametern anges kan data läggas till i begäran.

Det är användbart när du exempelvis vill skicka längre begäranden till Overpass API för att hämta OSM-data.

![bild35](images/entries/89bee20177cb03e453300ae291ae879649e963ab.webp)

Den här funktionen finansierades av [3Liz](https://www.3liz.com)

Funktionen utvecklades av [Étienne Trimaille](https://github.com/Gustry)
### Funktion: Lägg till algoritmerna ”Markera inom avstånd” och ”Extrahera inom avstånd”
Nya algoritmer gör det möjligt att välja eller extrahera objekt från ett lager som ligger inom ett visst avstånd från objekt i ett annat referenslager.

Avståndskontrollen är kraftigt optimerad med spatiala index för att begränsa antalet hämtade objekt. För lager från PostGIS-leverantören utförs kontrollen automatiskt på databasservern.

Dessutom kan avståndsparametern vara datadefinierad.

Funktionen finansierades av QTIBIA Engineering

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Punktmolnsparameter för Bearbetning
En ny punktmolnsparameter har lagts till i QGIS bearbetningsramverk. Den gör det möjligt att filtrera punktmolnslager i parametrarna för kartlager och flera lager. Det öppnar för inbyggda punktmolnsalgoritmer och förbättrar stödet för externa leverantörer.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ta bort insticksmodulen för GPS-import
De återstående GPS-verktygen har porterats till tre nya bearbetningsalgoritmer:
- Konvertera GPS-data
- Ladda upp GPS-data till enhet
- Hämta GPS-data från enhet

Därmed blev insticksmodulen för GPS-import överflödig och har tagits bort helt från QGIS.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Bearbetningsalgoritm för att konvertera GPX-objekttyp
Verktyget Konvertera GPX-objekttyp har porterats från GPS-verktygen till en ny bearbetningsalgoritm som använder GPSBabel för att konvertera GPX-objekt mellan typer, till exempel alla vägpunkter till ett ruttobjekt.

Det är tänkt att direkt ersätta arbetsflöden som tidigare använde funktionen i GPS-verktygens insticksmodul och ger samtidigt alla förbättringar som följer av att ingå i QGIS bearbetningsramverk.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till inkrementellt fält med moduloalternativ
Algoritmen låter användaren lägga till en kolumn med heltal som ökas från START till gränsvärdet. Med gruppering kan räknaren återgå till START efter varje grupp.

Alternativet ”Moduloräknare” återställer räknaren till startvärdet när modulovärdet nås. Värdet 0 inaktiverar alternativet.

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Varaktighetsparameter
En ny varaktighetsparameter har lagts till i bearbetningsramverket för att underlätta skapandet av tidsrelaterade algoritmer.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Klustringsalgoritmen ST-DBSCAN för rum och tid
QGIS 3.22 innehåller en ny rumstidsbaserad ST-DBSCAN-algoritm som grupperar punktobjekt utifrån en 2D-implementation av algoritmen för rumstidsbaserad densitetsklustring med brus (ST-DBSCAN).

Mer information finns i följande artiklar:
- Ester, M., H. P. Kriegel, J. Sander och X. Xu, ”A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise”. I: Proceedings of the 2nd International Conference on Knowledge Discovery and Data Mining, Portland, OR, AAAI Press, s. 226–231, 1996
- Birant, Derya och Alp Kut. ”ST-DBSCAN: An algorithm for clustering spatial–temporal data.” Data & Knowledge Engineering 60.1 (2007): 208–221.
- Peca, I., Fuchs, G., Vrotsou, K., Andrienko, N. V. och Andrienko, G. L. (2012). Scalable Cluster Analysis of Spatial Events. I EuroVA@ EuroVis.

![bild36](images/entries/10136b7563df169c40e2c20a96fe75b6ed93e16f.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Flytta externa bearbetningsleverantörer till fristående insticksmoduler
I enlighet med diskussionen i [QEP 226](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/226) har leverantörerna SAGA, GRASS och OTB skilts ut till fristående insticksmoduler.

Det bör förhindra problem när bearbetningsmodulen laddas om någon leverantör inte fungerar. Det blir också enklare att göra dem till tredjepartsmoduler i framtiden.

SAGA- och GRASS-modulerna är aktiverade som standard, så användarupplevelsen är oförändrad. OTB kan vid behov aktiveras i insticksmodulhanteraren. Alla tre leverantörerna aktiveras eller inaktiveras nu där, precis som andra insticksmoduler.

Detta är huvudsakligen en intern ändring. Den enda synliga ändringen för användarna är att insticksmodulhanteraren används för att aktivera eller inaktivera SAGA, GRASS och OTB.

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
## Program- och projektalternativ
### Funktion: Exportera alla kortkommandon till XML eller PDF
Tidigare exporterade QGIS endast användardefinierade kortkommandon till XML. Om inga egna kortkommandon fanns skapades en tom fil.

Ett nytt alternativ gör det möjligt att exportera alla tillgängliga kortkommandon till XML-filen eller skapa en PDF med en lista över alla definierade QGIS-kortkommandon.

![bild37](images/entries/1822a5ace82d1e8030ed3d563c07f6b9b6fc3901.webp)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Flytta GPS-verktygens GPSbabel-widget för enhetskonfiguration till globala inställningar
GPSbabel-inställningarna har flyttats från en sida i den utfasade GPS Tools-insticksmodulen till en ny sida i den huvudsakliga inställningsdialogrutan.

![bild38](images/entries/d61c12a455d85b290431d5ff461de15db0afb446.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ange standardstruktur för sökvägar i nya projekt
QGIS Desktop har länge låtit användare välja absoluta eller relativa sökvägar i projektegenskaperna. Standardinställningen har dock alltid varit relativa sökvägar.

En ny inställning i programalternativen låter användare välja absoluta eller relativa sökvägar som standard för nya projekt. Precis som standardformatet qgz eller qgs är detta en global egenskap för varje användarprofil.

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Konfigurera maximal cachestorlek i QGIS-inställningarna
I filen `qgis_global_settings.ini` kan den maximala storleken på bildcachen anges i byte.

Cachen används för symbolik och layoutbilder. Om högupplösta bilder används i utskriftslayouter bör värdet höjas i motsvarande grad.

Standardvärdet är 100 MB.

Funktionen finansierades av [3Liz](https://www.3liz.com/)

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
## Bläddraren
### Funktion: Förbättrad raderingsåtgärd för filer i webbläsaren
Raderingsåtgärden i QGIS webbläsare har förbättrats på flera sätt, bland annat:
- Åtgärden är mer konsekvent och gäller alla typer av filobjekt
- Flera filer kan nu raderas genom att markera flera filobjekt i webbläsaren. En bekräftelsefråga visas.
- Innan filer tas bort kontrolleras om det aktuella projektet använder någon av dem. I så fall får användaren välja att avbryta, ta bort filerna och lagren eller ta bort filerna men behålla lagren.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Resultatwidget för anslutnings-API:et
Som ett led i arbetet med att flytta tabellhantering från databashanteraren till QGIS-bläddraren, enligt [QEP 205](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/205), finns nu en ny SQL-dialogruta i bläddrarpanelen. Där går det att köra frågor och SQL-satser för följande element:
- Databasanslutningar
- Schemaobjekt
- Tabellobjekt

Implementeringen stöder också följande avancerade funktioner:
- En flertrådad implementering för hämtning av både API-token och rader utan att blockera gränssnittet
- API som helt kan avbrytas
- Stöd för stegvis inläsning av objekt i resultatvyn (fetchMore-API:et)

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
### Funktion: Aktivera flera MetadataUrl
QGIS Server har tidigare bara kunnat ange en metadata-URL men låter nu flera metadataändpunkter anges i tjänstedefinitionen.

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
### Funktion: Gör vektorplattornas kodare tillgänglig för skript
Ytterligare en metod, `writeSingleTile`, i `QgsVectorTileWriter` har gjorts tillgänglig för att koda en enskild vektorplatta till en minnesbuffert. Det kan vara användbart i PyQGIS- och QGIS Server-arbetsflöden som stöder vektorplattor.

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
### Funktion: Koda och skriva vektorplattor i andra referenssystem än EPSG:3857
QGIS API har utökats med stöd för att koda och skriva vektorplattor i andra referenssystem än EPSG:3857.

Enligt specifikationen för Mapbox Vector Tile representerar en vektorplatta data baserade på en kvadratisk utbredning i en projektion. En vektorplatta bör innehålla information om sina gränser och sin projektion. Filformatet förutsätter att avkodaren känner till vektorplattans gränser och projektion innan den avkodas.

Funktionen finansierades av Ifremer

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
### Funktion: DistanceWithin-filter för QgsFeatureRequest
Ett alternativ har lagts till i QgsFeatureRequest för att begära objekt inom ett visst avstånd från en referensgeometri

Detta möjliggörs av den nya uppräkningstypen Qgis::SpatialFilterType, som anger om en förfrågan saknar spatialt filter, använder ett begränsningsrutefilter (via setFilterRect) eller det nya DistanceWithin-filtret.

Följande förfrågan hämtar till exempel alla objekt inom 50 kartenheter från den angivna linjesträngen:
``` python
QgsFeatureRequest().setDistanceWithin(QgsGeometry.fromWkt('LineString(0 0, 10 0, 12 1)'), 50)
```
Avståndsfilter behandlas som begränsningsrutor och är därför oberoende av alla attribut- och id-filter, såsom objekt-id:n eller uttryck.

Dataleverantörens objektiteratorer kan delegera avståndssökningen till bakomliggande system. PostgreSQL-leverantören kan till exempel använda en ST_DWithin-fråga för att utnyttja indexet optimalt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: API för förinställda värden i kombinationsrutor
Ett API har lagts till som låter en strängparameter visas som en kombinationsruta med förinställda val i de grafiska verktygen för Bearbetning.

I vissa fall vill man begränsa de värden som visas när användaren ska ange en strängparameter som bör motsvara en lista med fördefinierade ”giltiga” värden. Värdena varierar dock mellan installationer.

En parameter för ”skrivarnamn” kan till exempel låta användaren välja ett namn från listan över installerade skrivare. Eftersom namnen varierar mellan installationer passar en uppräkningstyp inte för detta.

Detta stöds nu genom att ange alternativet ”value_hints” i gränssnittskomponentens metadata, enligt följande exempel.

Det hjälper användare att välja giltiga strängvärden när en bearbetningsalgoritm körs i gränssnittet. Strängvärden som accepteras via PyQGIS eller andra sätt att köra algoritmen utan gränssnitt begränsas inte. Algoritmerna bör kunna hantera andra värden på ett lämpligt sätt.
``` python
param = QgsProcessingParameterString( 'PRINTER_NAME', 'Printer name')
# show only printers which are available on the current system as options
# for the string input.
param.setMetadata( {'widget_wrapper': { 'value_hints': ['Inkjet printer', 'Laser printer'] } })
```
Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Klassen QgsExifTools stöder hämtning av taggvärden
Klassen QgsExifTools kan nu hämta enskilda EXIF-taggar från bilder med funktionen readTag.

Till exempel: `QgsExifTools.readTag('/my/photo/0997.JPG'), 'Exif.Image.DateTime')`

Kända EXIF-taggar som representerar tidsvärden konverteras automatiskt till Q{Date,Time,DateTime}-objekt. Det förenklar arbetet med taggarna och gör att de fungerar väl med andra delar av QGIS API.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Viktiga rättelser
### Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Problem vid tolkning av WFS/GML, men QGIS läser in GML som fil utan problem? | [#45017](https://github.com/qgis/QGIS/issues/45017) | Inget fel |  |  |
| POST-begäran för att ändra tidsstämpeln följer inte angivet format | [#44990](https://github.com/qgis/QGIS/issues/44990) | Åtgärdas inte / inget fel |  |  |
| Varningsmeddelandet ”Cannot create temporary SpatiaLite cache” när många WFS-lager läggs till | [#44971](https://github.com/qgis/QGIS/issues/44971) | Dubblett |  |  |
| QGIS skapar ett ogiltigt filter för WFS GetFeature-begäran | [#43957](https://github.com/qgis/QGIS/issues/43957) | [PR #45043](https://github.com/qgis/QGIS/pull/45043) | [PR #45053](https://github.com/qgis/QGIS/pull/45053) |  |
| Ett WFS-lager renderas inte när begärt CRS skiljer sig från projektets CRS och alternativet ”Begär bara objekt som överlappar vyutbredningen” är valt | [#44054](https://github.com/qgis/QGIS/issues/44054) | [PR #45044](https://github.com/qgis/QGIS/pull/45044) | [PR #45047](https://github.com/qgis/QGIS/pull/45047) |  |
| Ett WFS-lager med filter för ett fält som saknas blir trasigt | [#43950](https://github.com/qgis/QGIS/issues/43950) | [PR #45045](https://github.com/qgis/QGIS/pull/45045) | [PR #45052](https://github.com/qgis/QGIS/pull/45052) |  |
| Ett nytt shapefillager skriver över befintliga filer utan varning | [#44299](https://github.com/qgis/QGIS/issues/44299) | [PR #45207](https://github.com/qgis/QGIS/pull/45207) | [PR #45240](https://github.com/qgis/QGIS/pull/45240) |  |
| QGIS på Linux kraschar när många GeoPackage-filer öppnas samtidigt | [#43620](https://github.com/qgis/QGIS/issues/43620) | [PR #45211](https://github.com/qgis/QGIS/pull/45211) | Nej |  |
| Krasch i QgsPointCloudLayerRenderer när stängning sker medan återgivning pågår | [#44144](https://github.com/qgis/QGIS/issues/44144) | [PR #45227](https://github.com/qgis/QGIS/pull/45227) | [PR #45241](https://github.com/qgis/QGIS/pull/45241) |  |
| Geobearbetningsverktyg får libgeos att utlösa SIGBUS | [#45226](https://github.com/qgis/QGIS/issues/45226) | [geos PR 481](https://github.com/libgeos/geos/pull/481) | Ej tillämpligt |  |
| QGIS kraschar efter inläsning av ett WMS-lager via skript och in- och utzoomning | [#44095](https://github.com/qgis/QGIS/issues/44095) | [PR #45254](https://github.com/qgis/QGIS/pull/45254) | Nej | Främst ett användningsproblem |
| Oväntat stort heltal i GeoPackage | [#45178](https://github.com/qgis/QGIS/issues/45178) | Inget fel |  |  |
| Attribut – knappen Uppdatera alla skapar skadade fält i en GeoJSON-fil | [#45139](https://github.com/qgis/QGIS/issues/45139) | [GDAL PR 4552](https://github.com/OSGeo/gdal/pull/4552) | Ej tillämpligt |  |
| WFS-anslutningshanteraren använder inte adresserna i GetCapabilities-dokumentet konsekvent | [#45242](https://github.com/qgis/QGIS/issues/45242) | [PR #45267](https://github.com/qgis/QGIS/pull/45267) | [PR #45273](https://github.com/qgis/QGIS/pull/45273) |  |
| QGIS kraschar om nätverksanslutningen bryts medan ett rasterlager läses in | [#45293](https://github.com/qgis/QGIS/issues/45293) | [GDAL PR 4560](https://github.com/OSGeo/gdal/pull/4560) | Ej tillämpligt |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Even Rouault](https://www.spatialys.com/)
### Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Datakällhanteraren – ArcGIS REST Server – dialogrutan stängs när ett lager läggs till | [#45050](https://github.com/qgis/QGIS/issues/45050) | [PR #45059](https://github.com/qgis/QGIS/pull/45059) | Ej tillämpligt |  |
| Alternativet ”Visa nodata-värde som” saknas i rasterlagrets egenskaper | [#44949](https://github.com/qgis/QGIS/issues/44949) | [PR #45063](https://github.com/qgis/QGIS/pull/45063) | Inte kritiskt |  |
| Rasterlagret återges inte efter byte av datakälla i kombination med ett visst layoutobjekt | [#44929](https://github.com/qgis/QGIS/issues/44929) | [PR #45074](https://github.com/qgis/QGIS/pull/45074) | [PR #45083](https://github.com/qgis/QGIS/pull/45083) |  |
| Uppdatera markerade objekt-id:n innan featuresDeleted skickas | [#44921](https://github.com/qgis/QGIS/issues/44921) | [PR #45078](https://github.com/qgis/QGIS/pull/45078) | Inte kritiskt |  |
| sample() och identify() i QgsRasterDataProvider ger inte alltid samma värde | [#44902](https://github.com/qgis/QGIS/issues/44902) | [PR #45086](https://github.com/qgis/QGIS/pull/45086) | [PR #45145](https://github.com/qgis/QGIS/pull/45145) |  |
| Kopiering av objekt med flerradiga strängar till ett annat projekt fungerar inte korrekt | [#44989](https://github.com/qgis/QGIS/issues/44989) | [PR #45129](https://github.com/qgis/QGIS/pull/45129) | Inte kritiskt |  |
| Projektion av etikettkoordinater för MultiPoint-geometri får QGIS att krascha | [#45148](https://github.com/qgis/QGIS/issues/45148) | [PR #45150](https://github.com/qgis/QGIS/pull/45150) | Nej |  |
| Vissa inställningar saknas vid kopiering och inklistring av stilkategorin ”Formulär” | [#45146](https://github.com/qgis/QGIS/issues/45146) | Åtgärdas kanske inte, kontrollerar med m-kuhn och 3nids |  |  |
| En ny punkt i ett tillfälligt multipunktlager får QGIS att krascha | [#45152](https://github.com/qgis/QGIS/issues/45152) | [PR #45157](https://github.com/qgis/QGIS/pull/45157) |  |  |
| Attribut – knappen Uppdatera alla skapar skadade fält i en GeoJSON-fil | [#45139](https://github.com/qgis/QGIS/issues/45139) | [PR #45174](https://github.com/qgis/QGIS/pull/45174) | Nej |  |
| WMS-överordnat lager som lagts till via QGIS webbläsarpanel använder inte standardstilen | [#45192](https://github.com/qgis/QGIS/issues/45192) | [PR #45209](https://github.com/qgis/QGIS/pull/45209) | Nej |  |
| Färgkontrollen ”Visa nodata som” uppdateras inte automatiskt i panelen för lagerstilsättning | [#45132](https://github.com/qgis/QGIS/issues/45132) | [PR #45264](https://github.com/qgis/QGIS/pull/45264) | Ej tillämpligt |  |
| PostGIS-fel vid ändring av attribut (fältvärde och geometri): den förberedda satsen ”updatefeature” finns redan | [#45100](https://github.com/qgis/QGIS/issues/45100) | [PR #45266](https://github.com/qgis/QGIS/pull/45266) | I kö |  |
| Fält saknas vid åsidosättning av teckensnittsstil för attributtabellen i layouthanteraren | [#45098](https://github.com/qgis/QGIS/issues/45098) | [PR #45269](https://github.com/qgis/QGIS/pull/45269) | I kö |  |
| Ett WFS-lager från QGIS Server återges inte på grund av problem med koordinaternas axelordning | [#45216](https://github.com/qgis/QGIS/issues/45216) | [PR #45270](https://github.com/qgis/QGIS/pull/45270) | Inte kritiskt |  |
| Raster återges inte med identitetstransformation som skapats med rasterio | [#45324](https://github.com/qgis/QGIS/issues/45324) | Kontrollerat, troligen inget fel |  |  |
| SQL-frågan från DB Manager körs två gånger | [#45318](https://github.com/qgis/QGIS/issues/45318) | [PR #45351](https://github.com/qgis/QGIS/pull/45351) | I kö |  |
| Det går inte att använda lager vars namn börjar med en siffra i ett virtuellt lager | [#45347](https://github.com/qgis/QGIS/issues/45347) | [PR #45354](https://github.com/qgis/QGIS/pull/45354) | I kö |  |
| Visa antal objekt räknar NULL i kategorin noll | [#45280](https://github.com/qgis/QGIS/issues/45280) | [PR #45361](https://github.com/qgis/QGIS/pull/45361) | I kö |  |
| Kopiering av en tabell med dra och släpp i QGIS webbläsarpanel (2) kopierar inte tabellstrukturen korrekt | [#45286](https://github.com/qgis/QGIS/issues/45286) | [PR #45375](https://github.com/qgis/QGIS/pull/45375) | Nej |  |
| Felaktigt histogramdiagram för rasterdatatypen byte | [#45379](https://github.com/qgis/QGIS/issues/45379) | [PR #45400](https://github.com/qgis/QGIS/pull/45400) | I kö |  |
| Inkonsistent mönsterhantering för QgsServerOgcApiHandler | [#45439](https://github.com/qgis/QGIS/issues/45439) | [PR #45450](https://github.com/qgis/QGIS/pull/45450) | I kö |  |
| QGIS Server – WMS-anropet GetPrint misslyckas med ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | [PR #45521](https://github.com/qgis/QGIS/pull/45521) | I kö |  |
| Nyckeln projectsInDatabase sparas inte i XML för PostGIS-anslutningar | [#45508](https://github.com/qgis/QGIS/issues/45508) | [PR #45523](https://github.com/qgis/QGIS/pull/45523) | I kö |  |
| När värden ändras i attributtabellens formulärläge aktiveras inte knappen Spara | [#45527](https://github.com/qgis/QGIS/issues/45527) | [PR #45532](https://github.com/qgis/QGIS/pull/45532) | I kö |  |
| Det fungerar inte att skapa en SpatiaLite-trigger med DB Manager | [#45420](https://github.com/qgis/QGIS/issues/45420) | [PR #45553](https://github.com/qgis/QGIS/pull/45553) | Nej |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| QGIS 3.20 på Mac kraschar när vissa Qt-signaler skickas | [#44182](https://github.com/qgis/QGIS/issues/44182) | [QGIS-Mac-Packager Commit bf925f311](https://github.com/qgis/QGIS-Mac-Packager/commit/bf925f3118a5d51080dfed46dddcb7cba3bbbc00) | Ej tillämpligt |  |
| Det går inte att visa LAS-filer skrivna i WGS84 (EPSG:4326) | [#44755](https://github.com/qgis/QGIS/issues/44755) | Dubblett av [#41765](https://github.com/qgis/QGIS/issues/41765) |  |  |
| macOS: Symbolen \__cg_jpeg_resync_to_restart hittas inte vid omprojektion av rasterlager med GDAL warp på macOS | [#40164](https://github.com/qgis/QGIS/issues/40164) | Nej | Nej | Inte längre ett problem i nattbygget (qgis-deps-0.9) |
| Datakällhanteraren identifierar PostGIS-rastrets utbredning felaktigt på macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | [PR #45322](https://github.com/qgis/QGIS/pull/45322) | I kö |  |
| Ikoner syns inte i lageranteckningarna | [#44425](https://github.com/qgis/QGIS/issues/44425) | [PR #45332](https://github.com/qgis/QGIS/pull/45332) | Ej tillämpligt |  |
| Det går inte att öppna ASCII-filer för FLO-2D i nätlagret | Ej rapporterat | [PR #45349](https://github.com/qgis/QGIS/pull/45349) | Ej tillämpligt |  |
| Kodningsproblem med GRASS-verktyg i Bearbetning på macOS | [#41870](https://github.com/qgis/QGIS/issues/41870) | [PR #45399](https://github.com/qgis/QGIS/pull/45399) | Inte kritiskt – en tillfällig lösning finns |  |
| Import av Matplotlibs Qt-bakände fungerar inte på macOS | [#45398](https://github.com/qgis/QGIS/issues/45398) | Utredning |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Felrättningar av Sandro Santilli
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Gör QgsGeos::prepareGeometry och QgsGeos::cacheGeos idempotenta | Ej rapporterat | [PR #45147](https://github.com/qgis/QGIS/pull/45147) |  |  |
| Lägg till metoden distanceWithin i den virtuella klassen QgsGeometryEngine | Ej rapporterat | [PR #45057](https://github.com/qgis/QGIS/pull/45057) |  |  |
| Tillåt anrop av testdata_pg.sh från valfri katalog | Ej rapporterat | [PR #45378](https://github.com/qgis/QGIS/pull/45378) |  |  |
| Gör TestPyQgsPostgresProvider.testGeneratedColumns idempotent | Ej rapporterat | [PR #45415](https://github.com/qgis/QGIS/pull/45415) |  |  |
| Förbättra dokumentationen och skriptet för konfiguration av PostgreSQL-testdatabasen | Ej rapporterat | [PR #45413](https://github.com/qgis/QGIS/pull/45413) |  |  |
| Lägg till GEOS DistanceWithin-API:et | [GEOS Ticket #1124](https://trac.osgeo.org/geos/ticket/1124) | [GEOS commit #ba10ba4508a](https://trac.osgeo.org/geos/changeset/ba10ba4508af887a1a78bbc632ab45d89ce3242c/git) | [GEOS-ärende #472](https://github.com/libgeos/geos/issues/472) |  |
| Gör testet för Postgres-leverantören idempotent | [#45417](https://github.com/qgis/QGIS/issues/45417) | [PR #45418](https://github.com/qgis/QGIS/pull/45418) |  |  |
| Använd GEOSDistanceWithin när det är tillgängligt | Ej rapporterat | [PR #45340](https://github.com/qgis/QGIS/pull/45340) |  |  |
| Minska antalet GEOS-konverteringar och geometriförberedelser | Ej rapporterat | [PR #45195](https://github.com/qgis/QGIS/pull/45195) |  |  |
| Fler heuristiska kriterier för att avgöra om iteration ska ske över målkällan | Ej rapporterat | [PR #45339](https://github.com/qgis/QGIS/pull/45339) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Sandro Santilli](https://strk.kbt.io/)
### Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Fler const-deklarationer i geometrikoden | Ej rapporterat / prestanda | [PR #45217](https://github.com/qgis/QGIS/pull/45217) |  |  |
| QgsFeature::setId: Förbättra dokumentationen med en varning | [#44898](https://github.com/qgis/QGIS/issues/44898) | [PR #45189](https://github.com/qgis/QGIS/pull/45189) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Geometrikontroll: Förstora FeatureID | [#44250](https://github.com/qgis/QGIS/issues/44250) | [PR #45191](https://github.com/qgis/QGIS/pull/45191) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Verktyget för brytpunkter: Åtgärdar flyttning av hörn i Z-lager när CRS skiljer sig åt (med Vincent Cloarec) | Ej rapporterat | [PR #45020](https://github.com/qgis/QGIS/pull/45020) | Inte bakåtporterat. Inför nya metoder. |  |
| Åtgärdar URI för Z/M-dimensioner via DB Manager. | [#34894](https://github.com/qgis/QGIS/issues/34894) | [PR #45223](https://github.com/qgis/QGIS/pull/45223) | [PR #45304](https://github.com/qgis/QGIS/pull/45304) |  |
| [Rättning] Initiera stöd för kurvor i GeometryValidator | Ej rapporterat | [PR #45272](https://github.com/qgis/QGIS/pull/45272) |  |  |
| Kompileringen misslyckas: ”None” är inte medlem i ”QgsField::ConfigurationFlags” | [#44681](https://github.com/qgis/QGIS/issues/44681) | Åtgärdas inte / inget fel |  |  |
| Union misslyckas med ett punktlager och ett polygonlager | [#44801](https://github.com/qgis/QGIS/issues/44801) | Skillnad mellan GEOS 3.8 och 3.9 |  |  |
| Ringordningen i en MultiPolygon-WKT-sträng kan lämna överlappande delar när hål tas bort (native:deleteholes) | [#44424](https://github.com/qgis/QGIS/issues/44424) | Åtgärdas inte just nu. GEOS kan användas för att lösa problemet, men då försvinner Z/M och bågar segmenteras. |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Loïc Bartoletti](https://www.oslandia.com/)
### Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Regression: Algoritmen för att dela flerdelade objekt till enkeldelsobjekt ger ett Python-fel | [#45331](https://github.com/qgis/QGIS/issues/45331) | [PR #45348](https://github.com/qgis/QGIS/pull/45348) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Denis Rouzaud](https://www.opengis.ch/)
### Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Stilar i databasen fungerar inte för PostgreSQL-leverantören och lager utan geometri | [#44749](https://github.com/qgis/QGIS/issues/44749) | [PR #45075](https://github.com/qgis/QGIS/pull/45075) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Ikonen ”Lageranteckningar” visas inte vid kopiering och inklistring av en stil | [#44692](https://github.com/qgis/QGIS/issues/44692) | [PR #45302](https://github.com/qgis/QGIS/pull/45302) | Inget behov |  |
| Tvetydiga JSON-fel | [#42832](https://github.com/qgis/QGIS/issues/42832) | Kunde inte återskapa felet |  |  |
| Attributtabell: Objekt saknas vid kopiering och inklistring från ett tillfälligt lager | [#42798](https://github.com/qgis/QGIS/issues/42798) | Kan inte återskapa (stängt) |  |  |
| Formulärvyn visar fel bifogade bilder när man bläddrar mellan objekt | [#42705](https://github.com/qgis/QGIS/issues/42705) | Redan åtgärdat |  |  |
| Verktyget Bygg virtuellt raster skapar ett extra lager när lager väljs och ordnas om | [#44270](https://github.com/qgis/QGIS/issues/44270) | [PR #45092](https://github.com/qgis/QGIS/pull/45092) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Bilagekontrollens alternativ återställs när fältkontrollens egenskaper öppnas igen | [#45089](https://github.com/qgis/QGIS/issues/45089) | Dubblett |  |  |
| Rensade objektattribut behandlas inte som rensade och hindrar lagret från att sparas | [#39146](https://github.com/qgis/QGIS/issues/39146) | [PR #45176](https://github.com/qgis/QGIS/pull/45176) | [PR #45292](https://github.com/qgis/QGIS/pull/45292) |  |
| [Postgres] Standardvärde visas i stället för NULL | [#45198](https://github.com/qgis/QGIS/issues/45198) | [PR #45199](https://github.com/qgis/QGIS/pull/45199) | [PR #45291](https://github.com/qgis/QGIS/pull/45291) |  |
| Kopiering och inklistring av ett objekt sätter ett NULL-fält till dess ”standardvärde” i en GeoPackage | [#44544](https://github.com/qgis/QGIS/issues/44544) | Fråga: Utvärderar vi standardvärdet för NULL-fält när objekt kopieras och klistras in? |  |  |
| QGIS uttrycksbyggare kan inte tolka PostgreSQL-textarrayer korrekt | [#45290](https://github.com/qgis/QGIS/issues/45290) | [PR #45321](https://github.com/qgis/QGIS/pull/45321) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Julien Cabieces](https://www.oslandia.com/)
### Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) | Anmärkning |
| --- | --- | --- | --- | --- |
| Återställ inte nätlagrets stil när lagrets datakälla ändras | [#45391](https://github.com/qgis/QGIS/issues/45391) | [PR #45392](https://github.com/qgis/QGIS/pull/45392) | Ej tillämpligt |  |
| Åtgärdar krasch vid återgivning av klippta objekt och klippta formresultat | [#45190](https://github.com/qgis/QGIS/issues/45190) | [Incheckning 6a4cdb36](https://github.com/qgis/QGIS/commit/6a4cdb36c91085c5bb1544fb02da1f83467a29d7) | [PR #45422](https://github.com/qgis/QGIS/pull/45422) |  |
| Åtgärdar krasch när kartans etikettverktyg används med projekt som innehåller vektorrutlager | [#44486](https://github.com/qgis/QGIS/issues/44486) | [PR #45311](https://github.com/qgis/QGIS/pull/45311) | [PR #45390](https://github.com/qgis/QGIS/pull/45390) |  |
| Symbolstorlekar i meter vid skala får inte vara negativa | [#45298](https://github.com/qgis/QGIS/issues/45298) | [Incheckning 360351a](https://github.com/qgis/QGIS/commit/360351a02704c370545fb8f92c0bdafbdfa35b2e) | Olämpligt för bakåtportering |  |
| Åtgärdar överskrivning av standardstilen för GeoPackage-lager | [#42811](https://github.com/qgis/QGIS/issues/42811) | [Incheckning eef6939b96](https://github.com/qgis/QGIS/commit/eef6939b96407b3d050988be4a0eeb692ffc5b68) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Åtgärdar låsning vid återgivning av linjer med streckmönster där alla värden är 0 | [#41994](https://github.com/qgis/QGIS/issues/41994) | [Incheckning f4e2e900](https://github.com/qgis/QGIS/commit/f4e2e900eed16633ef0198f7b9a9152f395e173a) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Uppdatera verktygsfältens standardplaceringar | Ej rapporterat | [Incheckning 77be95feac](https://github.com/qgis/QGIS/commit/77be95feac7391e58f6bd487f30e09ed8ed63651) | Ej tillämpligt |  |
| Skriv inte över befintliga datadefinierade uttryck när ett interaktivt kartverktyg används för att flytta, rotera eller redigera etiketter | [PR #45279](https://github.com/qgis/QGIS/pull/45279) | [Incheckning b30c17f0](https://github.com/qgis/QGIS/commit/b30c17f07d00850597d8bb1b2cfb1f454498b391) | Ej tillämpligt |  |
| Åtgärdar krasch vid avslut med CAD-panelen öppen | Ej rapporterat | [Incheckning 1fb21f69f](https://github.com/qgis/QGIS/commit/1fb21f69fede05cabb8f1d27a8ad24564ae16f3d) | Ej tillämpligt |  |
| Åtgärdar att regelbaserad symbologi inte fungerar för kolumner med ”-” i namnet | [#44379](https://github.com/qgis/QGIS/issues/44379) | [Incheckning 51fa9840](https://github.com/qgis/QGIS/commit/51fa9840248135a7fe7ee181b7d645f3c591c9cc) | [Incheckning 797367dde](https://github.com/qgis/QGIS/commit/797367dde65d6ab06f39f5c4636c2127c67aa9d1) |  |
| Undvik låsningar när symbolikoner ritas med olämpliga storlekar i kartenheter | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45233](https://github.com/qgis/QGIS/pull/45233) | Olämpligt för bakåtportering |  |
| Åtgärdar felaktig visning av z/m-värden i CAD-panelen när ett lager utan z/m har valts | Ej rapporterat | [Incheckning 55a76d1d](https://github.com/qgis/QGIS/commit/55a76d1d867c32f52ae4bd38ed671d44aa3ae92e) | Ej tillämpligt |  |
| Gör avbrytning av kartritning med komplexa effekter snabbare | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45212](https://github.com/qgis/QGIS/pull/45212) | Olämpligt för bakåtportering |  |
| Tillåt CAD-panelen för geografiska CRS, men bara för begränsningar i x/y/z/m | Ej rapporterat | [PR #45185](https://github.com/qgis/QGIS/pull/45185) | Olämpligt för bakåtportering |  |
| Åtgärdar krasch när symbologiegenskaper öppnas för ett lager med en inbäddad renderare som inte är kompatibel med inbäddade renderare | [#45159](https://github.com/qgis/QGIS/issues/45159) | [PR #45193](https://github.com/qgis/QGIS/pull/45193) | Ej tillämpligt |  |
| Åtgärdar koordinater i QgsMapToolCapture för ett icke-vektorlager vars CRS skiljer sig från kartdukens CRS | Ej rapporterat | [PR #45183](https://github.com/qgis/QGIS/pull/45183) | Ej tillämpligt |  |
| Åtgärdar återgivning av geometrigeneratorer utanför vektorlager | [#39159](https://github.com/qgis/QGIS/issues/39159) | [PR #45165](https://github.com/qgis/QGIS/pull/45165) | Olämpligt för bakåtportering |  |
| Åtgärdar att färganpassning försvinner vid konfigurering av återgivare med geometrigeneratorer | [#38377](https://github.com/qgis/QGIS/issues/38377) | [PR #45166](https://github.com/qgis/QGIS/pull/45166) | Olämpligt för bakåtportering |  |
| Åtgärdar återgivning av interpolerade linjesymbollager utanför vektorlager | [#45028](https://github.com/qgis/QGIS/issues/45028) | [PR #45164](https://github.com/qgis/QGIS/pull/45164) | Ej tillämpligt |  |
| Åtgärdar dokumentationen för QgsGeometry.fromPolygonXY | [#45099](https://github.com/qgis/QGIS/issues/45099) | [Incheckning 3d599fe4](https://github.com/qgis/QGIS/commit/3d599fe4b5574e7c916133171e097163cae51e32) | Ej tillämpligt |  |
| Åtgärdar digitalisering med CAD-panelen när lagrets CRS skiljer sig från kartdukens CRS | Ej rapporterat | [PR #45108](https://github.com/qgis/QGIS/pull/45108) | Ej tillämpligt |  |
| Åtgärdar förskjutning av bakgrunden vid ritning av roterad text | [#44907](https://github.com/qgis/QGIS/issues/44907) | [PR #45425](https://github.com/qgis/QGIS/pull/45425) | väntar |  |
| Maskera komplexa källsträngar korrekt i bearbetningshistorikens logg | [#45403](https://github.com/qgis/QGIS/issues/45403) | [PR #45426](https://github.com/qgis/QGIS/pull/45426) | väntar |  |
| Åtgärdar hantering av ADF-filer i QGIS webbläsarpanel | Ej rapporterat | [PR #45393](https://github.com/qgis/QGIS/pull/45393) | Olämpligt för bakåtportering |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Felen rättades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
