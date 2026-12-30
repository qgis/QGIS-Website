---
HasBanner: false
draft: false
releaseDate: '2023-03-04'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.30
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.30{#changelog330 }
![bild1](images/projects/af9e5405a8329d7de8959238a3d499da780c1598.png)

Utgivningsdatum: 2023-03-04

Version 3.30 av QGIS innehåller en lång rad ändringar och optimeringar från QGIS utvecklargemenskap och har fått namnet ’s-Hertogenbosch.

Startbilden visar ett utsnitt av ”Gemeentekaart”, kommunkartan över ’s-Hertogenbosch från 1867. Den ingår i en serie om 1 200 kartor över alla dåvarande kommuner i Nederländerna, publicerade i ett atlasband för var och en av de 11 regionerna. Alla kartor ritades i samma storlek, men för stora kommuner användes dubbelt format och kartorna skalades för att passa sidan. Serien fick internationella utmärkelser för sin noggrannhet och fullständighet. Kartan ritades av Jacob Kuyper (1821–1908), sin tids mest kände geograf och kartograf i Nederländerna. Text och kartbild till startskärmen tillhandahölls av [atlasandmap.com](https://atlasandmap.com)

Den inbyggda GeoNode-integreringen har också flyttats till en extern insticksmodul som utnyttjar de kraftfulla utökningarna av QGIS API för insticksmoduler i de senaste utgåvorna.

Användarna kan också se fram emot nya funktioner och förbättrad användarupplevelse, inklusive stöd för rasterattributtabeller, intelligent och konfigurerbar sortering vid inläsning av lager, förbättrade GPS-verktyg, mer dynamiska formulärwidgetar, inbyggd förhandsgranskning av mediebilagor, bättre integrering med molntjänster, utökade metadatastandarder i QGIS och en mängd andra nyheter.

För en snabb överblick över alla nya funktioner kan du se videon med höjdpunkterna på YouTube: <https://www.youtube.com/watch?v=q7O819lFKc4>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/q7O819lFKc4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell förteckning över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Om du vill bli officiell stödmedlem i projektet finns mer information på vår [sida för stödmedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och finansiera felrättningar. Nedan finns en fullständig lista över våra nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Bakåtinkompatibla ändringar
### Funktion: Sluta stödja bakåtkompatibilitet för projektsymbologi med QGIS 3.16 och äldre
Tidigare versioner av QGIS skrev stora mängder kompatibilitetsobjekt till projektfilernas XML-struktur för att bevara bakåtkompatibiliteten för symbologi och göra det möjligt att öppna projektfiler i QGIS 3.16 och äldre. Denna kompatibilitet har tagits bort i kommande utgåvor.

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
## Kartverktyg
### Funktion: Karttips för raster
I tidigare utgåvor fanns karttips bara för vektorlager. Ändringar i API:et har gjort det möjligt att implementera karttips för andra lagertyper.

Rasterlager stöder nu karttips och nya hjälpfunktioner för uttryck har lagts till för att utöka funktionerna för karttips:
- `map_to_html_table`: konverterar en avbildning (en datastruktur med nyckel–värde-par) till en HTML-tabell
- `map_to_html_dl`: konverterar en avbildning till en HTML-definitionslista
- `raster_attributes`: skapar en avbildning med fältnamnen som nycklar och värdena från den post i rasterattributtabellen som motsvarar det angivna rastervärdet
- En ny uttryckskontext, \"Map Layer Position\", som definierar variabeln `@layer_cursor_point` med lagerkoordinaterna (i lagrets KRS) vid muspekarens position

![bild3](images/entries/7cc33f0191d7461c103eef9eb792495d4b298dd6.webp)

Funktionen finansierades av NOAA OCS Hydrography

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Identifiera när muspekaren flyttas utan att klicka
Ett nytt alternativ gör att identifieringsverktyget kan aktiveras när muspekaren flyttas, utan att användaren behöver klicka på kartytan.

Alternativet fungerar nästan exakt som det vanliga identifieringsalternativet, men användaren behöver inte klicka eller använda en snabbtangent för att aktivera identifieringen. Verktyget fungerar därmed ungefär som karttips, samtidigt som användaren får tillgång till identifieringsverktygets fördelar, såsom stöd för flera lagertyper och härledd information.

Som standard utlöses identifieringen av en timer på 300 millisekunder. Fördröjningen är till för att undvika prestandaproblem när muspekaren flyttas.

![bild4](images/entries/36bfbae2b85c46b304ea84c05ce819fd69a66d38.gif)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Användargränssnitt
### Funktion: Villkorsbaserade funktioner för attributtabeller
Ny villkorsstyrd stil baserad på begränsningar och filter för objekt som inte uppfyller begränsningar är nu tillgängliga i attributtabellen.

Funktionen ger alternativ för att visa eller dölja objekt som inte uppfyller bindande eller mjuka begränsningar. Den introducerar också en ny typ av villkorsstyrd stil som fungerar tillsammans med de befintliga typerna för rader och fält för att markera objekt som inte uppfyller lagrets begränsningar.

![bild5](images/entries/4ad89600c1e78bca863927f30581319b86afe6f1.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Ytterligare fält i GPS-informationspanelen och verktygsfältet
GPS-informationspanelen visar nu spårets aktuella totallängd och avståndet från spårets början. Uppgifterna kan också visas i GPS-verktygsfältets informationstext genom ett alternativ som är avstängt som standard.

GPS-informationspanelen visar nu även ellipsoidisk höjd bland GPS-uppgifterna.

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ny användarupplevelse och omarbetad kod för GPS-informationspanelen
GPS-informationspanelen har gjorts om grundligt för att förenkla GPS-hanteringen i QGIS.

Tidigare fanns **alla** GPS-funktioner på programnivå i en enda panel, \"Information\". Där fanns inställningar för GPS-anslutningar, digitalisering från GPS och själva GPS-informationen. Gränssnittet blev rörigt och svåranvänt

GPS-funktionerna har nu delats upp i separata delar:
1. GPS-inställningar på programnivå som sällan ändras finns på fliken GPS i menyn Alternativ under QGIS inställningar.
2. Ett nytt flytande \"GPS-verktygsfält\" har lagts till med de vanligaste GPS-relaterade åtgärderna.
3. Den sista åtgärden i GPS-verktygsfältet öppnar en popup för GPS-inställningar. Där finns inställningar som kan behöva ändras under en session och därför ska vara lättåtkomliga.
4. GPS-informationskontrollen har gjorts om för att bara visa GPS-**information**. Endast flikarna \"information\" och \"signal\" finns kvar. Widgeten har fortfarande en genväg för att ansluta eller koppla från och en inställningsknapp som visar samma meny som GPS-verktygsfältet.

Klassen för GPS-informationskontrollen ansvarar nu endast för att visa GPS-informationen i panelen. Nya särskilda klasser hanterar digitalisering från GPS, det nya GPS-verktygsfältet och GPS-inställningarna.

![bild6](images/entries/206ae34a728a37cae967f60887b5a7f2bbd94c0f.webp)

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Symbolik
### Funktion: Förbättrade alternativ för SLD-export
Ett nytt tillägg till API:et för export av Styled Layer Descriptor (SLD) har utvecklats. Det finns parallellt med befintliga exportalternativ men ger mer detaljerad kontroll över SLD-exporten.

Utvecklingen omfattar export av komplexa polygonlagerstilar som externa grafiska symboler som lagras tillsammans med exporterad SLD.

![bild7](images/entries/cce332a4adc8cc7a24ead53acd8924431f1085f2.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Rendering
### Funktion: Global terrängskuggning i kartan
Användaren kan nu tillämpa en global terrängskuggning i kartan utifrån höjden i *alla* aktiva lager som stöder höjd, inklusive:
- Rasterlager (om \"Represent elevation Surface\" är markerat i lageregenskaperna)
- Meshlager
- Punktmolnslager.

Höjdvärdena för varje position i alla berörda lager kombineras. Den höjd som används väljs enligt en av två metoder som användaren kan ange:
- Den högsta höjden används
- Höjden i det översta lagret i lagerträdet används

De skuggningsmetoder som för närvarande finns är Eye Dome Lighting och reliefskuggning.

Inställningar för höjdskuggning finns i följande delar av gränssnittet:
- I projektegenskaperna, på samma flik som projektets höjdinställningar
- I panelen för lagerstilar finns en ny flik för globala inställningar för terrängskuggning

![bild8](images/entries/e75c69fb42f1916ceaf4b30f589154dc47881c6f.webp)

Funktionen finansierades av [QGIS Community Crowdfunding Efforts](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Funktionen utvecklades av [Vincent Cloarec](https://github.com/vcloarec)
### Funktion: Stöd för upphöjd och nedsänkt text i textåtergivaren
Textobjekt i QGIS stöder nu upphöjd och nedsänkt text.

Det gör följande möjligt:
- Komponenterna `<sup>superscript</sup>` och `<sub>subscript</sub>` i text, där texten höjs eller sänks och automatiskt får två tredjedelar av den överordnade teckenstorleken. Användare kan också ange en fast teckenstorlek för upphöjd eller nedsänkt text genom att inkludera motsvarande CSS-regler i HTML-koden, till exempel `<sup style="font-size:33pt">super</sup>`
- CSS-formateringsreglerna `vertical-align: super` eller `vertical-align: sub` i andra HTML-element

![bild9](images/entries/24e510e32b919b373d09e5fe8536cfc0dfd0d66e.webp)

Funktionen finansierades av OSGEO UK

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## 3D-funktioner
### Funktion: Begränsa 2D-utbredningen för en 3D-scen
Den renderade utbredningen för en 3D-scen kan nu begränsas till objekt som skär en 2D-utbredning som användaren anger.

Hur de renderade objekten begränsas beror på typen av källdatalager:
- Platt terräng, DEM och onlineterräng *beskärs* vid den angivna utbredningen
- Punktmolnslager *läser endast in punkter inom* den angivna utbredningen
- Vektorlager *läser endast in objekt som skär* den angivna utbredningen

Filtrering av objekt efter utbredning i meshlager är fortfarande under utveckling.

![bild10](images/entries/a8135c9cfcaa91fdc540512f36cf276a2cdb4f02.webp)

Funktionen finansierades av [QGIS Community Crowdfunding Efforts](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Förbättrad kamerastyrning
Flera ändringar förbättrar användarupplevelsen:
- Höjdintervallet beaktas när \"Zoom full\" används, så att användaren inte längre bör hamna ”bakom” scenen
- Flytta kameran vertikalt med Ctrl + Skift + vänster musknapp
- Tillåt zoomning med mushjulet samtidigt som musen flyttas
- Fortsätt zooma med höger musknapp när pekaren lämnar visningsområdet

Funktionen finansierades av [QGIS Community Crowdfunding Efforts](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Utskriftslayouter
### Funktion: Hanterare för kortkommandon i utskriftslayouter
Kortkommandohanteraren, som nås från inställningsmenyn i QGIS huvudgränssnitt, låter användaren konfigurera och åsidosätta befintliga kortkommandon och ange egna sätt att köra QGIS-åtgärder.

En liknande dialogruta för konfiguration av kortkommandon har nu lagts till i utskriftslayoutens gränssnitt för att förbättra produktiviteten.

![bild11](images/entries/ce065abd5dfe0a678e461a12e0efef92c5acaae3.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Använd textåtergivaren i layouternas teckenförklaringar
Ändringen gör textåtergivarens samtliga funktioner tillgängliga för rubriker, underrubriker och objekttext i teckenförklaringar.

Det går att konfigurera buffertar, skuggor, teckenavstånd och andra tillgängliga alternativ, inklusive blandad HTML-formatering som stöds i textformaten.

Funktionen finansierades av NIBIO

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Uttryck
### Funktion: Lägg till funktionen feature_id()
Den nya uttrycksfunktionen `feature_id($feature)` hämtar objekt-ID:t för ett objekt.

Funktionen tar ett argument som måste vara ett objekt. Den kan därför användas med resultatet från andra funktioner som returnerar objekt, till exempel \"get_feature\", \"overlay\_\*\".

![bild12](images/entries/6536913b10d68dded9a54bc58ba003b821b100f6.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Nya funktioner is_feature_valid() och is_attribute_valid()
De nya uttrycksfunktionerna `is_feature_valid()` och `is_attribute_valid()` validerar ett objekt eller attribut utifrån begränsningarna för fälten i ett visst vektorlager. Användare kan därmed använda verktyget för markering med uttryck för att hitta objekt som inte uppfyller begränsningarna. Den regelbaserade renderaren kan också visa objektens giltighet visuellt genom symboliseringen.

![bild13](images/entries/f6a73012edcc84033d40e91bc6216365fd4f5ae6.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Lägg till uttrycksfunktionerna x_at, y_at, z_at, m_at
De befintliga funktionerna \$x_at och \$y_at betraktas som föråldrade. De nya funktionerna tar en objektgeometri som argument i stället för att arbeta med det aktuella objektets geometri.

Ändringarna omfattar nya motsvarande funktioner för andra geometrimått. De nya funktionerna omfattar:
- x_at(geometry, i)
- y_at(geometry, i)
- z_at(geometry, i)
- m_at(geometry, i)

Funktionen finansierades av [Métropole Européenne de Lille](https://www.lillemetropole.fr/)

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
## Datahantering
### Funktion: Redigering av datum- och tidsfält – separata format för visning och fältvärden
Hanteringen av datum- och tidsfält har förbättrats genom att lokala formateringsregler anges uttryckligen för *visningen* av fälten, samtidigt som redigering, inmatning och lagring av fältvärden följer internationella standarder för tidsformat.

Funktionen finansierades av [3liz](https://3liz.com)

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
### Funktion: Lägg till ett alternativ för att logga GPS-punkter och spår direkt till en GeoPackage- eller SpatiaLite-databas
När åtgärden \"Log to Geopackage/Spatialite\" aktiveras i GPS-verktygsfältets inställningar uppmanas användaren att välja en befintlig GPKG- eller SpatiaLite-fil eller ange ett nytt filnamn. Tabellerna \"gps_points\" och \"gps_tracks\" skapas i filen med en fördefinierad struktur.

Alla inkommande GPS-meddelanden loggas till lagret gps_points tillsammans med GPS-uppgifter om hastighet, bäring, höjd och noggrannhet.

När GPS-anslutningen bryts eller QGIS stängs läggs hela det inspelade GPS-spåret till i tabellen gps_tracks, tillsammans med beräknade uppgifter som spårlängd samt start- och sluttid

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till ett uttryckligt alternativ för \"Offset from UTC\" för GPS-tidsstämplar
Med alternativet kan användaren manuellt ange önskad avvikelse från UTC för lagring av GPS-tidsstämplar. Det ger flexibilitet för den som behöver ta hänsyn till sommartid eller andra komplicerade tidszonsförhållanden.

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för rasterattributtabeller (RAT)
QGIS har nu omfattande stöd för rasterattributtabeller (RAT).

Uppdateringarna ger ett nytt RAT-gränssnitt i QGIS API. Det stöder RAT som hanteras av rasterdataleverantörer (GDAL) samt generiska värdeattributtabeller (VAT), om de lagras i en separat kompletterande DBF-fil.

En stor del av funktionaliteten från [Python-insticksmodulen RAT](https://github.com/noaa-ocs-hydrography/qgis-raster-attribute-table-plugin) har överförts till QGIS för att ge inbyggt stöd för RAT. Nya åtgärder i gränssnittet ger följande avancerade funktioner:
- **Automatisk rasterstil**: Om en RAT finns när ett raster läggs till i projektet och innehåller stilinformation tillämpar QGIS som standard motsvarande stilar på rasterlagret. Automatisk inläsning fungerar både för inbäddade RAT och för separata VAT.DBF-filer med samma basnamn som rastret.
- **Omklassificering med RAT**: Ett raster kan omklassificeras genom att välja en annan kolumn
- **Identifiering med RAT**: Värden från RAT-raden som motsvarar det aktuella pixelvärdet visas i kartverktyget för identifiering
- **RAT-egenskaper**: En ny flik, \"Attribute Table\", finns i rasterlagrets egenskapsfönster
- **Redigering av RAT**: Grundläggande redigering av RAT stöds
- **Skapa RAT från aktuell klassificering**: RAT kan skapas från befintliga stilar med palett eller enfärgsbands pseudofärger

Ett bildgalleri som visar funktionerna finns [på GitHub](https://github.com/qgis/QGIS/pull/50687)

![bild14](images/entries/4406611cee132d2bfae92d9ba01681464f333928.gif)

Funktionen finansierades av NOAA OCS Hydrography

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Metadata och metasökning
### Funktion: Lägg till viktiga datum i lager- och projektmetadata
Följande fält har lagts till i QGIS standard för lager- och projektmetadata:
- Skapandedatum
- Publiceringsdatum
- Revideringsdatum
- Ersättningsdatum

I tidigare utgåvor saknade lagermetadata datumfält, medan projektmetadata bara innehöll fältet för skapandedatum

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Formulär och widgetar
### Funktion: Stöd för audiovisuella mediebilagor till attribut
Den nya funktionen ger widgeten för externa resurser stöd för att spela upp ljud- och videofiler i bilagevisaren.

Ändringen ger fler inställningar för externa resurser, med två nya alternativ i listrutan för inbyggd visartyp. För video används den höjd som användaren anger. Med automatisk höjd fyller videowidgeten det tillgängliga utrymmet.

Funktionen omfattar utvecklingen av objektet `QgsMediaWidget` i QGIS API för utökat multimediastöd.

![bild15](images/entries/75fcba5750d9ce4bb1b7ad41089dd39fd11ae827.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Datadefinierad redigerbarhet för formulärwidgetar
Statusen för kryssrutan \"Editable\" kan nu styras med ett uttryck. Uttrycket stöder formulärkontexten och kan använda `current_value( "<field_name>" )` för att ändra redigerbarheten när andra fält i formuläret ändras.

![bild16](images/entries/ce2bc7938c4c5f28d3f0d872e9045c856ef79ef1.gif)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Avståndswidget för attributformulär med dra och släpp
En ny avståndswidget med ett alternativ för att rita en horisontell linje ger användaren större kontroll över hur formulär visas för slutanvändare. Den gör det lättare att skapa tematiska avdelningar och förbättra justeringen.

Widgeten visas som ett tomt utrymme i formuläret och skapar en manuell avskiljning mellan andra formulärobjekt.

När alternativet \"Draw line\" är aktiverat fylls utrymmet med en linje, ungefär som en horisontell linje eller taggen `<hr>` i HTML.

![bild17](images/entries/72c262227fb339abd30833edc712ead25d943044.webp)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Dynamiska textwidgetar med stöd för current_value
Textwidgetar stöder nu dynamisk konfiguration utifrån fältvärden i det aktuella formuläret genom funktionen `current_value()`, som kan utvärderas i ett `QLabel`-objekt.

Uttrycket `current_value( "<field_name>" )` utvärderas och uppdaterar formuläret när formulärfältets värde ändras.

![bild18](images/entries/6de3cc5d5a6d002fd014717e57f251ec9b0147d9.gif)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Dynamiska HTML-komponenter med stöd för current_value
HTML-komponenter stöder nu dynamisk konfiguration utifrån fältvärden i det aktuella formuläret genom funktionen `current_value`.

Uttrycket `current_value( "<field_name>" )` utvärderas och uppdaterar formuläret när formulärfältets värde ändras.

![bild19](images/entries/f04157ac77cf00862595f8b75707c8126e121ce4.gif)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Flerval med filtrering i kontrollen för värderelationer
Kontrollen för värderelationer ignorerade tidigare alternativet \"Use completer\" när \"Allow multiple selections\" var aktiverat. Nu fungerar alternativen tillsammans och en sökruta överst i tabellen gör det möjligt att filtrera värdena. När \"Use completer\" är avstängt visas ingen sökruta, precis som tidigare.

![bild20](images/entries/3ec355e558ca705d17be8f21c79c613d1022630a.gif)

Funktionen finansierades av [QGIS Norway](http://www.qgis.no/)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Lagerlegend
### Funktion: Förbättrad ordning för nya lager
QGIS har nu nya alternativ för att konfigurera hur lager infogas i lagerträdet och för automatisk sortering av lager som läggs till genom dra och släpp.

Tidigare läste QGIS alltid in nya lager ovanför det aktuella aktiva lagret.

Nya alternativ ger större kontroll över hur nya lager läggs till i projekt:
- (Alltid) Överst i lagerträdet
- Optimal plats i det aktuella aktiva lagrets grupp

Den optimala positionen försöker ordna lagren efter typ på ett ändamålsenligt sätt, till exempel punkter ovanför ytor. Det ger nya användare en betydligt bättre upplevelse.

Lager som läggs till genom dra och släpp placeras dessutom i lagerträdet där pekaren släpps, så att lagret renderas på ett förutsägbart och intuitivt sätt.

![bild21](images/entries/a2f44bdf5df6e8b33dc71c975cbb9c01cfa4845c.webp)

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://www.qgis.ch/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Bearbetning
### Funktion: Ytterligare alternativ för export av XYZ-rutor med Leaflet-HTML
Tre nya valfria avancerade parametrar finns för algoritmen som skapar XYZ-kakel:
- Titel för HTML-utdata till Leaflet
- Källangivelse för HTML-utdata till Leaflet
- Inkludera OpenStreetMap-baskarta i HTML-utdata till Leaflet

![bild22](images/entries/a96f4972c9664c8887220b0a218103c053050e71.webp)

Funktionen utvecklades av [Björn Hinkeldey](https://github.com/pathmapper)
### Funktion: Stöd för datadefinierade parametervärden i qgis_process
Många bearbetningsalgoritmer stödde datadefinierade parametervärden, men dessa kunde inte anges med qgis_process eller när algoritminställningar representerades som JSON och qgis_process-kommandon. Det begränsade användningen av QGIS vid bearbetning från kommandoraden.

En ny syntax gör det nu möjligt att ange datadefinierade parametervärden när qgis_process körs. När algoritminställningar kopieras från QGIS hanteras också datadefinierade värden korrekt.

Kommandoradsargument anges med prefixet `expression:` i en omsluten sträng, medan JSON-definitionen använder ett uttrycksobjekt med typdefinitionen `data_defined`. Specialtecken i uttrycket måste skrivas med de escape-sekvenser som gäller i sammanhanget.

För uttrycket `@variable*"field_name"*to_int('2')/100` ser kommandoradssyntaxen i följande exempel ut så här:

    --PARAMETER='expression:@variable*"field_name"*to_int('\''2'\'')/100'
    
JSON-representationen skulle däremot vara:

    "inputs": {
      "PARAMETER": {
        "expression": "@variable*\"field_name\"*to_int('2')/100",
        "type": "data_defined"
      },
      "OUTPUT": "TEMPORARY_OUTPUT"
    }
    
Funktionen finansierades av Research Institute for Nature and Forest, den flamländska regeringen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ny funktion \"load_layer\"
En ny uttrycksfunktion, `load_layer`, kan läsa in ett kartlager med hjälp av en källsträng och ett leverantörsnamn. Tills vidare är den endast tillgänglig för bearbetningsuttryck.

Syftet är att låta uttrycksfunktioner som direkt refererar till kartlager, till exempel aggregatfunktionerna, använda en fast angiven lagersökväg.

Det gör att funktionerna kan användas utanför ett projekt, exempelvis via qgis_process. Då går det att använda komplexa aggregeringsfunktioner i algoritmen för omstrukturering av fält utan att skapa ett tillfälligt projekt för databearbetningen.

Funktionen finansierades av Research Institute for Nature and Forest, den flamländska regeringen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till ett gränssnitt för att ange utbredning i GDAL-rasterkalkylatorn
GDAL:s rasterkalkylator har nu ett gränssnitt för att ange utbredningen. Användaren behöver därför inte längre ange kriteriet `--extent` bland de avancerade alternativen.

Funktionen utvecklades av [Nicolas Godet](https://github.com/nicogodet)
## Program- och projektalternativ
### Funktion: Lägg till ett alternativ för att lagra en vald GPS-komponent i geometrins M-värden
Den nya inställningen på GPS-panelen låter användare välja att skapa geometrier med M-värden från de inbyggda GPS-loggningsverktygen. Det gäller både objekt som digitaliseras från GPS-loggar och den nya funktionen \"Log to GeoPackage/SpatiaLite\".

Alternativen omfattar lagring av tidsstämplar (i millisekunder sedan epoken), markhastighet, höjder, bäringar och noggrannhetskomponenter som M-värden.

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Låt användaren välja mållager för GPS-spår och spara valet i projektet
I tidigare utgåvor följde mållagret för nyskapade GPS-digitaliserade objekt alltid det aktuella lagervalet. Det gjorde det svårt att utforma projekt för GPS-digitalisering, eftersom infångade GPS-objekt hamnade oförutsägbart i olika lager när användaren började arbeta med projektet.

Användaren väljer nu uttryckligen mållager för GPS-objekt. Därefter går det att arbeta med andra projektlager utan att GPS-objekten hamnar fel när åtgärderna för att skapa dem används. Mållagret lagras i det aktuella projektet och återställs automatiskt när ett tidigare projekt öppnas. Det gör det också enklare för personal eller skript att förbereda GPS-digitaliseringsprojekt åt andra användare och säkerställa att de fungerar korrekt framöver.

Ytterligare förbättringar omfattar:
- Mållagret för GPS görs nu automatiskt redigerbart när ett objekt skapas, och användaren får ett meddelande om det. Samma metod används i de interaktiva etiketteringsverktygen. Den undviker att objekt inte sparas utan att användaren får veta varför.
- Åtgärderna i GPS-verktygsfältet anpassas nu bättre efter projektets, GPS-enhetens och det aktuella GPS-spårets tillstånd, så att de bara är aktiverade när de är meningsfulla
- Förbättrat gränssnitt och tydligare verktygstips

![bild23](images/entries/9563911d7eeb4412cd32f237969579aa1ed6aa90.gif)

Funktionen finansierades av NIWA

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Profilplottar
### Funktion: Nytt kartyteobjekt för höjdprofiler i QGIS Quick
En ny höjdprofilkomponent finns för [QGIS Quick](https://api.qgis.org/api/qgsquick.html), vilket gör att höjdprofilverktygen kan användas i andra plattformsoberoende och mobila QGIS-appar.

![bild24](images/entries/f870a9112a3577742c6f8c6a98b142b23145d525.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Höjdprofilplottar i utskriftslayouter
Det går nu att lägga till höjdprofildiagram i utskriftslayouter. Den nya knappen \"Lägg till höjdprofil\" i verktygsfältet skapar först ett tomt diagram. Det kan fyllas med den aktiva höjdprofilen från QGIS huvudfönster genom att klicka på \"Copy From Profile\" i höjdprofilobjektets egenskaper.

Höjdprofilen har många konfigurationsalternativ. Det går att ange:
- Vilka lager som ska ingå
- Profilkurvans tolerans
- Diagramintervall (minsta och största avstånd och höjd)
- Diagramområdets kanter och färger
- Egenskaper för avstånds- och höjdaxlarna, till exempel etikettintervall, stödlinjernas utseende och typsnitt

![bild25](images/entries/ca6f01c1c76d7cff23ff8d27492734c74b8c3973.webp)

Funktionen finansierades av [QGIS Community Crowdfunding Efforts](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Bläddrare
### Funktion: Skapa och redigera datamängdsrelationer i bläddraren
Funktionen gör det möjligt att skapa nya inbäddade relationsdefinitioner i databasfiler för ESRI FileGeodatabases, GeoPackage och SQLite.

Det går också att ta bort och ändra befintliga relationer, men funktionaliteten kan bero på begränsningarna i det aktuella databasformatet.

![bild26](images/entries/2e902df01faff7f71bdfe3854c5b1a38e013e8d8.gif)

Funktionen finansierades av Provincie Zuid-Holland

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Dataleverantörer
### Funktion: Den inbyggda GeoNode-leverantören tas bort
Den inbyggda GeoNode-leverantören har tagits bort från QGIS och finns nu som en [insticksmodul](https://geonode.org/QGISGeoNodePlugin/).

Ändringen blev möjlig när API:erna för insticksmoduler utökades med nödvändiga funktioner, bland annat datakällhanteraren. Den genomfördes i enlighet med [QEP 262](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/262).

Funktionen utvecklades av [Giovanni Allegri](https://github.com/giohappy)
### Funktion: Lägg till ett XYZ-kakellager direkt i datakällhanteraren utan att först skapa en anslutning
Användaren kan nu lägga till ett XYZ-kakellager direkt i datakällhanteraren utan att först skapa en ny anslutning.

Det gör det enkelt att lägga till tillfälliga XYZ-lager i kartan utan att fylla listan över sparade anslutningar med dem.

![bild27](images/entries/1e5a07f058db3b16265d94f6e535ac7c79664bcd.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: SQL-loggning för OGR-leverantören
Eftersom GDAL nu stöder återanrop för frågeloggning för SQLite-baserade lager kan QGIS använda funktionen för frågeloggning i felsökningsverktygen.

Funktionen finns för OGR-baserade SQLite-datakällor (SpatiaLite/GPKG).

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Stöd för molnlagring via S3
S3-kompatibel molnlagring, till exempel AWS S3 och MinIO, stöds nu för åtkomst till och lagring av externa filer. Funktionen är tillgänglig i gränssnittet för extern lagring av bilagor i molnet.

En ny autentiseringsmetod i QGIS, \"AWS S3\", stöder anslutning till tjänster som använder S3-protokollet.

Funktionen finansierades av Métropole Grand Lyon

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
### Funktion: WMTS-lager tar hänsyn till upplösningen och skalar upp automatiskt
WMTS-lager kan nu ta hänsyn till skärmens upplösning, uttryckt i punkter per tum (DPI), och skala upp kakelupplösningen på skärmar med hög DPI.

En ny kombinationsruta i dialogrutan för nya WMS- och WMTS-servrar låter användaren konfigurera förhållandet mellan pixlar i WMTS-kaklen. Då kan QGIS automatiskt skala hämtade kakel upp eller ned utifrån renderingsupplösningen i DPI.

Observera att mjuk pixmappningstransform rekommenderas när automatisk uppskalning är aktiverad

![bild28](images/entries/a921de87af46b4774b94bd632e704527f840ea55.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Ta bort den underhållslösa SAGA-leverantören från QGIS-installationerna
Leverantören underhålls inte och fungerar inte med nyare SAGA-versioner. Användare uppmanas i stället att använda tredjepartsinsticksmodulen \"Processing Saga NextGen\".

Efter många års diskussion är det dags att ta bort den inbyggda leverantören!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrat stöd för lager med okänd geometrityp i WFS-leverantören
QGIS WFS-leverantör kontrollerar nu om svaret på GetCapabilities-begäran innehåller de utökade filterfunktionerna `IsPoint`, `IsCurve` och `IsSurface` när WFS 2.0 används.

När ett sådant lager läggs till i projektet visas dialogrutan \"Select Items to Add\".

Det gör att användaren kan välja ett eller flera lager av typerna `NoGeometry`, `MultiPoint`, `MultiCurve`, `MultiSurface` och `GeometryCollection`.

![bild32](images/entries/2068734219e240ca90b22435ca1381f3c8e4b9ef.webp)

Funktionen finansierades av [QGIS-DE user group](https://qgis.de)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
## QGIS Server
### Funktion: Miljövariabeln QGIS_APPLICATION_FULL_NAME
Ändringen definierar metoden `QgsApplication::applicationFullName()` för användning med PostgreSQL:s `application_name` och QGIS Servers loggning.

För QGIS Server kan `QGIS_SERVER_APPLICATION_NAME` anges i stället. Den har företräde framför inställningen `QGIS_APPLICATION_FULL_NAME`.

Värdet kan också anges med variabeln `/qgis/application_full_name` i QGIS Servers konfigurationsfil.

Som standard definieras värdet av `QgsApplication::applicationName()+' '+QgsApplication::platform()`.

Funktionen finansierades av [3liz](https://3liz.com)

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
### Funktion: Stöd för GeoJSON i WFS DescribeFeatureType
JSON har lagts till som utdataformat för DescribeFeatureType-begäranden till QGIS Servers WFS-tjänst. Även om detta inte uttryckligen krävs av WFS-specifikationerna gör funktionen det möjligt att ge svar som motsvarar andra WFS-leverantörers, till exempel GeoServers.

Funktionen finansierades av [Kristianstads kommun](https://www.kristianstad.se/)

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
## Insticksmoduler
### Funktion: Aktivera, inaktivera och filtrera regler i topologikontrollen
Insticksmodulen för topologikontroll har förbättrats med funktioner för bättre regelhantering och filtrering av stora mängder fel. Andra förbättringar anpassar användarupplevelsen till senare QGIS-utgåvor och gör arbetet effektivare genom att bland annat låta användaren ta bort flera poster samtidigt och inaktivera regler.

Dialogrutan för topologikontrollens regler har nu kryssrutor för varje regel. De gör att regler kan aktiveras och inaktiveras vid giltighetskontroller *utan att tas bort*. Det är användbart när användaren bara vill kontrollera ett urval av regler.

Under verktygsfältet i panelen för topologikontroll finns också en ny kombinationsruta för snabb filtrering av fel, så att användaren kan fokusera på en viss feltyp. Som standard visas fortfarande alla feltyper.

![bild29](images/entries/52e54d9f31a12f024d3c452ecbc77fb3278c18e4.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Programmerbarhet
### Funktion: Förbättringar av QgsExifTools
Nya funktioner har lagts till i klassen QgsExifTools, bland annat:
- Funktionerna `readTag()` och `readTags()` stöder nu XMP-metadatataggar
- Den nya funktionen `tagImage()` kan lägga till enskilda metadatataggar i en angiven bild och användas tillsammans med den befintliga funktionen `geoTagImage()`

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Förbättrad automatisk komplettering av parenteser i kodredigerare
Tidigare QGIS-versioner hade inställningen `autoCloseBracket` för Pythonkonsolen. Beteendet hade flera begränsningar och var bland annat begränsat till Pythonkonsolen och skriptredigeraren.

De uppdaterade inställningarna för automatisk komplettering utökar funktionen till andra kodredigerare, till exempel uttrycksredigeraren, projektmakroredigeraren och skriptredigeraren. Beteendet för `autoCloseBracket` liknar nu det i moderna utvecklingsmiljöer. En ny inställning, `autoSurround`, omger markerad text med följande tecken:
- klammerparenteser: `{}`
- hakparenteser: `[]`
- runda parenteser: `()`
- dubbla citattecken: `"`
- enkla citattecken: `'`
- grav accent: ```
- asterisk: `*`

Med undantag för grav accent och asterisk finns funktionen autoCloseBracket när nya data omges utan att text är markerad.

Automatisk komplettering är aktiverad som standard i nya utgåvor, men användaren kan nu finjustera den i inställningsgränssnittet.

![bild30](images/entries/2ed531d2789b12d258d1503c8fb74e396f06e63d.webp)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Lägg till åtgärden \"toggle comment\" i den inbyggda Pythonkonsolen
Åtgärderna för att kommentera och avkommentera i den inbyggda Pythonredigeraren har ersatts med en åtgärd för att växla kommentar. Den finns nu också i bearbetningens skriptredigerare.

Det ger redigeraren ett arbetssätt som liknar andra utvecklingsmiljöers, exempelvis VS Code, där man kan kommentera och avkommentera kod.

Standardsnabbtangenten för åtgärden är `Ctrl+:`

Åtgärden för att växla kommentarer finns också i **projektmakro- och uttrycksredigerarna**, men där är den bara tillgänglig med snabbtangenten `Ctrl+:` och saknar knapp i gränssnittet.

![bild31](images/entries/fb255d60095471377459f1c6907df83e6f54bea4.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Uppgift: Ta hänsyn till GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51586](https://github.com/qgis/QGIS/pull/51586) | [PR #51602](https://github.com/qgis/QGIS/pull/51602) |
| Uppgift: Ta hänsyn till GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51587](https://github.com/qgis/QGIS/pull/51587) | Ej tillämpligt |
| MultiLineString från OpenFileGDB försvinner vid zoomning | [#32534](https://github.com/qgis/QGIS/issues/32534) | [GDAL PR 7137](https://github.com/OSGeo/gdal/pull/7137) |  |
| DATETIME: Fel tidszon för UTC i attributtabellen | [#48393](https://github.com/qgis/QGIS/issues/48393) | [PR #51625](https://github.com/qgis/QGIS/pull/51625) | [PR #51645](https://github.com/qgis/QGIS/pull/51645) |
| distutils är föråldrat men används fortfarande | [#51532](https://github.com/qgis/QGIS/issues/51532) | [PR #51630](https://github.com/qgis/QGIS/pull/51630) | [PR #51644](https://github.com/qgis/QGIS/pull/51644) |
| Import av data till en filbaserad geodatabas skapad i QGIS | [#51435](https://github.com/qgis/QGIS/issues/51435) | <https://github.com/nyalldawson/QGIS/pull/36> | Ej tillämpligt |
| Import av data till en filbaserad geodatabas skapad i QGIS | [#51435](https://github.com/qgis/QGIS/issues/51435) | [GDAL PR 7147](https://github.com/OSGeo/gdal/pull/7147) | [GDAL PR 7176](https://github.com/OSGeo/gdal/pull/7176) |
| OGC API Features: URL till samling med punkt | [#51663](https://github.com/qgis/QGIS/issues/51663) | [PR #51671](https://github.com/qgis/QGIS/pull/51671) | [PR #51987](https://github.com/qgis/QGIS/pull/51987) |
| CityGML-import fungerar inte med LoD2-filer | [#51647](https://github.com/qgis/QGIS/issues/51647) | [GDAL PR 7168](https://github.com/OSGeo/gdal/pull/7168) | Ej tillämpligt |
| Trasiga lager när en ny tabell skapas i en GPKG-fil som skapats av ett tredjepartsprogram | [#51721](https://github.com/qgis/QGIS/issues/51721) | [GDAL PR 7174](https://github.com/OSGeo/gdal/pull/7174) | Ej tillämpligt |
| Efter \"Save Layer Edits\" tar \"Add Polygon Feature\" bort tillagda polygoner när objekten saknar attribut | [#51247](https://github.com/qgis/QGIS/issues/51247) | [GDAL PR 7184](https://github.com/OSGeo/gdal/pull/7184) | [GDAL PR 7188](https://github.com/OSGeo/gdal/pull/7188) |
| GIS transformerar koordinater felaktigt | [#51792](https://github.com/qgis/QGIS/issues/51792) | [PROJ PR 3621](https://github.com/OSGeo/PROJ/pull/3621) | Ej tillämpligt |
| Vissa QGIS-versioner kan inte tolka kolumner med blandade datatyper i GeoJSON | [#51911](https://github.com/qgis/QGIS/issues/51911) | Inget: endast undersökning och preliminärt försök till rättning |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault](https://www.spatialys.com/)
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Lägg till rad fungerar inte med PostgreSQL-identitetskolumner med många tecken | [#51563](https://github.com/qgis/QGIS/issues/51563) | [PR #51641](https://github.com/qgis/QGIS/pull/51641) | [PR #52059](https://github.com/qgis/QGIS/pull/52059) |
| Om vissa lager inte kan identifieras returnerar QGIS Server WMS \"GetFeatureInfo\" LayerNotQueryable | [#51613](https://github.com/qgis/QGIS/issues/51613) | [PR #51646](https://github.com/qgis/QGIS/pull/51646) (endast tester, felet kan inte återskapas) | Ej tillämpligt |
| Undersökning och diagnos av fel eller nytt beteende för standardvärden för fält i QGIS 3.28.X | [#51543](https://github.com/qgis/QGIS/issues/51543) | Bad den ursprungliga utvecklaren av ”funktionen” om återkoppling |  |
| \[OGR-leverantör\] Det går mycket långsamt att spara ändringar i stora CSV-filer när hela filen måste uppdateras, till exempel när ett nytt fält läggs till | [#51668](https://github.com/qgis/QGIS/issues/51668) | [PR #51686](https://github.com/qgis/QGIS/pull/51686) | [PR #51700](https://github.com/qgis/QGIS/pull/51700) |
| Vektordata – graderad symbologi – teckenförklaringens format – använd endast övre gränsen | [#51691](https://github.com/qgis/QGIS/issues/51691) | [PR #51692](https://github.com/qgis/QGIS/pull/51692) | [PR #51696](https://github.com/qgis/QGIS/pull/51696) |
| Märkligt beteende i QgsDoubleSpinbox för graderad symbologi med fast intervall | [#51687](https://github.com/qgis/QGIS/issues/51687) | [PR #51714](https://github.com/qgis/QGIS/pull/51714) | Nej |
| Projektets fördefinierade skalor kapas vid tusentalsavgränsaren efter omstart av projektet eller när egenskaperna öppnas igen | [#51735](https://github.com/qgis/QGIS/issues/51735) | [PR #51749](https://github.com/qgis/QGIS/pull/51749) | [PR #51766](https://github.com/qgis/QGIS/pull/51766) |
| WMS getLegendGraphic anropar gruppen och inte lagret när flera stillager läggs till från QGIS webbläsarpanel | [#51759](https://github.com/qgis/QGIS/issues/51759) | [PR #51765](https://github.com/qgis/QGIS/pull/51765) | Nej |
| overlay_intersects fungerar inte med WFS-lager | [#51492](https://github.com/qgis/QGIS/issues/51492) | [PR #51773](https://github.com/qgis/QGIS/pull/51773) | [PR #51793](https://github.com/qgis/QGIS/pull/51793) |
| Redigering av flera objekt i attributtabellen fungerar inte korrekt i versioner från 3.22 | [#48077](https://github.com/qgis/QGIS/issues/48077) | [PR #51801](https://github.com/qgis/QGIS/pull/51801) | Riskabelt? |
| Begränsningen för nyckel/värde-uttrycket uppdateras inte | [#51791](https://github.com/qgis/QGIS/issues/51791) | [PR #51804](https://github.com/qgis/QGIS/pull/51804) | [PR #51811](https://github.com/qgis/QGIS/pull/51811) |
| Flyttalsfält som skapas i ArcGIS konverteras till Real 12, 11 – precisionen är för hög | [#51849](https://github.com/qgis/QGIS/issues/51849) | Kommer inte att åtgärdas |  |
| CSV-datakällan konverteras inte korrekt från 3.16 till 3.22 – projekten går inte längre att använda | [#48587](https://github.com/qgis/QGIS/issues/48587) | [PR #51881](https://github.com/qgis/QGIS/pull/51881) | [PR #51950](https://github.com/qgis/QGIS/pull/51950) |
| Geometriändringar försvinner när redigeringar sparas med lagerfilter aktiverat (GPKG-lager) | [#51934](https://github.com/qgis/QGIS/issues/51934) | Fungerar för mig |  |
| Om kontrollens standardvärde anges som NULL fungerar det inte, eftersom databasfältets standardvärde åsidosätter det | [#51818](https://github.com/qgis/QGIS/issues/51818) | Kommer inte att åtgärdas (troligen, diskuteras fortfarande) |  |
| Det går inte att använda symbolisering med unika rastervärden för heltalsraster med enbart värdet 1 | [#51822](https://github.com/qgis/QGIS/issues/51822) | [PR #51975](https://github.com/qgis/QGIS/pull/51975) | [PR #51979](https://github.com/qgis/QGIS/pull/51979) |
| PyQGIS kraschar när QgsPolygon skapas | [#51978](https://github.com/qgis/QGIS/issues/51978) | [PR #52004](https://github.com/qgis/QGIS/pull/52004) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Area Simplify tappar Z- och M-värden | [#50742](https://github.com/qgis/QGIS/issues/50742) | [PR #51695](https://github.com/qgis/QGIS/pull/51695) | [PR #51742](https://github.com/qgis/QGIS/pull/51742) |
| NULL-värdet visas som en HTML-länk med texten NULL i filkontrollen | [#50892](https://github.com/qgis/QGIS/issues/50892) | [PR #51770](https://github.com/qgis/QGIS/pull/51770) | [PR #51775](https://github.com/qgis/QGIS/pull/51775) |
| Brytpunktsredigerarens tabell visar fel kolumner i QGIS 3.28 | [#51433](https://github.com/qgis/QGIS/issues/51433) | [PR #51774](https://github.com/qgis/QGIS/pull/51774) | [PR #51986](https://github.com/qgis/QGIS/pull/51986) |
| När objekt kopieras till ett PostgreSQL-lager kopieras inte attributvärdet med samma namn | [#51121](https://github.com/qgis/QGIS/issues/51121) | Kommer inte att åtgärdas |  |
| Krasch vid byte från geometrigenerator till punktförskjutning som stil | [#51070](https://github.com/qgis/QGIS/issues/51070) | [PR #51784](https://github.com/qgis/QGIS/pull/51784) | Att göra |
| Rätta att inställningen för tillit varken sparas eller läses in | Inte rapporterat | [PR #51854](https://github.com/qgis/QGIS/pull/51854) | Att göra |
| Norrpilsdekoration: Filväljaren för anpassad SVG fungerar inte korrekt | [#51850](https://github.com/qgis/QGIS/issues/51850) | [PR #51882](https://github.com/qgis/QGIS/pull/51882) | [PR #51949](https://github.com/qgis/QGIS/pull/51949) |
| Filterdialogrutan för vektorlager i redigeringsläge kan fortfarande öppnas via filterikonen i lagermenyn | [#51816](https://github.com/qgis/QGIS/issues/51816) | [PR #51884](https://github.com/qgis/QGIS/pull/51884) | [PR #51990](https://github.com/qgis/QGIS/pull/51990) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces](https://oslandia.com/)
### Funktion: Felrättningar av Sandro Santilli
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| CI misslyckas när src/test/qgistest.h ändras | [#51917](https://github.com/qgis/QGIS/issues/51917) |  |  |
| TestQgsTileDownloadManager::testIdleThread är instabilt | [#48927](https://github.com/qgis/QGIS/issues/48927) | [PR #51916](https://github.com/qgis/QGIS/pull/51916) |  |
| Krasch vid avslut med statisk `QgsCoordinateReferenceSystem` | [#51893](https://github.com/qgis/QGIS/issues/51893) | [PR #51891](https://github.com/qgis/QGIS/pull/51891) | [PR #51954](https://github.com/qgis/QGIS/pull/51954) |
| Tillåt att tester som är beroende av PostgreSQL hoppas över vid körning | [Diskussion i PR #51891](https://github.com/qgis/QGIS/pull/51891#discussion_r1109132667) | [PR #51910](https://github.com/qgis/QGIS/pull/51910) | Ej tillämpligt |
| Kasta inte attribut för geometrier som saknar SRID | [#49380](https://github.com/qgis/QGIS/issues/49380#issuecomment-1282913470) | [PR #51885](https://github.com/qgis/QGIS/pull/51885) | [PR #51997](https://github.com/qgis/QGIS/pull/51997) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Sandro Santilli (strk)](https://strk.kbt.io/)
### Funktion: Felrättningar av Jean Felder
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| WMS GetCapabilities kraschar för dimensionsdata utan värden | Inte rapporterat | [PR #51930](https://github.com/qgis/QGIS/pull/51930) | [PR #51933](https://github.com/qgis/QGIS/pull/51933) |
| \[3D\] Rätta omkastningen av Y och Z i point3dsymbolwidget | Inte rapporterat | [PR #51855](https://github.com/qgis/QGIS/pull/51855) | [PR #51938](https://github.com/qgis/QGIS/pull/51938) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder](https://oslandia.com/)
### Funktion: Felrättningar av Jacky Volpes
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ikonen \"Save style\" saknas i panelen för lagerstilar | [#51515](https://github.com/qgis/QGIS/issues/51515) | [PR #52037](https://github.com/qgis/QGIS/pull/52037) | Riskabelt? |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes](https://oslandia.com/)
### Funktion: Felrättningar av Stefanos Natsis
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| När punktmoln dras från QGIS webbläsarpanel läggs lagret till två gånger | Inte rapporterat | [PR #51685](https://github.com/qgis/QGIS/pull/51685) |  |
| Programmet kraschar när fler än 16 vektorlager öppnas samtidigt | Inte rapporterat | [PR #51782](https://github.com/qgis/QGIS/pull/51782) |  |
| Krasch vid försök att dela en linje med en punkt | [#51501](https://github.com/qgis/QGIS/issues/51501) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| QGIS 3.26 kraschar när \"split with line\" utförs. | [#50948](https://github.com/qgis/QGIS/issues/50948) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Det går inte att dela en linjegeometri vid en hörnpunkt om geometrin har Z-dimension | [#49403](https://github.com/qgis/QGIS/issues/49403) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Den nuvarande funktionen för att klistra in stilar i flera lager fungerar inte med menykommandot \"Layer / Paste Style\". | [#25214](https://github.com/qgis/QGIS/issues/25214) | [PR #51799](https://github.com/qgis/QGIS/pull/51799) |  |
| Kopiera attribut/kopiera objektattribut returnerar inget värde om värdet är en URI | [#26899](https://github.com/qgis/QGIS/issues/26899) | [PR #51803](https://github.com/qgis/QGIS/pull/51803) |  |
| Verktyget Dela försöker dela även när inga punkter har digitaliserats | Inte rapporterat | [PR #51831](https://github.com/qgis/QGIS/pull/51831) | [PR #51955](https://github.com/qgis/QGIS/pull/51955) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| Rätta användning av interpolerade linjesymbollager för polygonkonturer | Ej rapporterat | [PR #52030](https://github.com/qgis/QGIS/pull/52030) | [PR #52032](https://github.com/qgis/QGIS/pull/52032) |
| \[Bearbetning\] Utlös inte ohanterade undantag vid försök att skapa GDAL-kommandon för ogiltiga lager | [#51958](https://github.com/qgis/QGIS/issues/51958) | [PR #51994](https://github.com/qgis/QGIS/pull/51994) | [PR #52001](https://github.com/qgis/QGIS/pull/52001) |
| Använd inte vetenskaplig notation när gdal_translate-kommandot skapas från georefereraren | [#51813](https://github.com/qgis/QGIS/issues/51813) | [PR #51993](https://github.com/qgis/QGIS/pull/51993) | [PR #52071](https://github.com/qgis/QGIS/pull/52071) |
| Tillämpa ändringar av precision och suffix för färgrampens etiketter omedelbart när automatisk tillämpning är markerad | Ej rapporterat | [PR #51989](https://github.com/qgis/QGIS/pull/51989) | Inte lämpligt |
| \[Bearbetning\] Rätta undantag när utdatafiler anges i batchbearbetning efter att rader tagits bort | [#51664](https://github.com/qgis/QGIS/issues/51664) | [PR #51988](https://github.com/qgis/QGIS/pull/51988) | [PR #51998](https://github.com/qgis/QGIS/pull/51998) |
| \[Bearbetning\] Hantera algoritmer utan angiven leverantör på ett kontrollerat sätt | [#51971](https://github.com/qgis/QGIS/issues/51971) | [PR #51985](https://github.com/qgis/QGIS/pull/51985) | [PR #51999](https://github.com/qgis/QGIS/pull/51999) |
| Geometrier som renderas ska inte beskäras på grund av NaN-värden för z | [#51796](https://github.com/qgis/QGIS/issues/51796) | [PR #51984](https://github.com/qgis/QGIS/pull/51984) | [PR #51996](https://github.com/qgis/QGIS/pull/51996) |
| Försök inte hämta hela COG-filen lokalt för att avgöra vilka öppningsalternativ som finns | Ej rapporterat | [PR #51982](https://github.com/qgis/QGIS/pull/51982) | Inte lämpligt |
| Rätta att den första färgen försvinner i gränssnittet för linjeövergångssymbollager | [#51942](https://github.com/qgis/QGIS/issues/51942) | [PR #51952](https://github.com/qgis/QGIS/pull/51952) | [PR #51968](https://github.com/qgis/QGIS/pull/51968) |
| Rätta ineffektiv iteration över vektorer när inga regelbaserade regler matchar den aktuella kartskalan | Ej rapporterat | [PR #51904](https://github.com/qgis/QGIS/pull/51904) | Inte lämpligt |
| Rätta logiken som utlöser en fullständig modellåterställning i attributtabellen efter attributändringar | Ej rapporterat | [PR #51890](https://github.com/qgis/QGIS/pull/51890) | [PR #51892](https://github.com/qgis/QGIS/pull/51892) |
| Rätta placeringen av omkretsetiketter när HTML-formatering är aktiverad | [#51829](https://github.com/qgis/QGIS/issues/51829) | [PR #51840](https://github.com/qgis/QGIS/pull/51840) | [PR #51868](https://github.com/qgis/QGIS/pull/51868) |
| Rätta dataförlust i sekundära geometrikolumner när de visas i attributformuläret | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51863](https://github.com/qgis/QGIS/pull/51863) | Inte lämpligt |
| Rätta dataförlust när lager med sekundära geometrikolumner används i bearbetningsverktyg | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51846](https://github.com/qgis/QGIS/pull/51846) | Inte lämpligt |
| Hantera konvertering av geometrivärden för geometrifält korrekt | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51845](https://github.com/qgis/QGIS/pull/51845) | [PR #51859](https://github.com/qgis/QGIS/pull/51859) |
| Visa en ikon för geometrifält | Ej rapporterat | [PR #51844](https://github.com/qgis/QGIS/pull/51844) | Inte lämpligt |
| Rätta att geometrifält felaktigt visas som typen \"range\" i fältlistan | Ej rapporterat | [PR #51842](https://github.com/qgis/QGIS/pull/51842) | [PR #51860](https://github.com/qgis/QGIS/pull/51860) |
| Se till att QgsMapCanvas har rätt CRS för de funktioner som är anslutna till extentsChanged när kartytans CRS ändras | [#51833](https://github.com/qgis/QGIS/issues/51833) | [PR #51841](https://github.com/qgis/QGIS/pull/51841) | [PR #51873](https://github.com/qgis/QGIS/pull/51873) |
| Rätta beteendet hos array_remove_all när NULL-värden tas bort från en array | [#51820](https://github.com/qgis/QGIS/issues/51820) | [PR #51838](https://github.com/qgis/QGIS/pull/51838) | [PR #51869](https://github.com/qgis/QGIS/pull/51869) |
| Använd en bättre metod för att uppdatera virtuella lagerfrågor utan att förlora alla lagrets egenskaper | [#51118](https://github.com/qgis/QGIS/issues/51118) | [PR #51780](https://github.com/qgis/QGIS/pull/51780) | [PR #51872](https://github.com/qgis/QGIS/pull/51872) |
| \[Layouter\] Använd tydligare talformat för dynamiska kartskaleetiketter | [#51764](https://github.com/qgis/QGIS/issues/51764) | [PR #51768](https://github.com/qgis/QGIS/pull/51768) | Inte möjligt |
| Tillåt åter att format_number utelämnar gruppavgränsare | Ej rapporterat | [PR #51761](https://github.com/qgis/QGIS/pull/51761) | [PR #51763](https://github.com/qgis/QGIS/pull/51763) |
| Kom ihåg om grupprutan för vektorlagerrenderaren är hopfälld | Ej rapporterat | [PR #51719](https://github.com/qgis/QGIS/pull/51719) | Inte lämpligt |
| När återgivning av lager som en grupp avmarkeras, se till att underordnade lager saknar blandningslägen för klippning | [#51358](https://github.com/qgis/QGIS/issues/51358) | [PR #51707](https://github.com/qgis/QGIS/pull/51707) | För ingripande |
| Rätta felaktig georeferering av bilder | [#51699](https://github.com/qgis/QGIS/issues/51699) | [PR #51705](https://github.com/qgis/QGIS/pull/51705) | [PR #51736](https://github.com/qgis/QGIS/pull/51736) |
| Rätta en krasch när verktygstips för ogiltiga lager visas | Ej rapporterat | [PR #51703](https://github.com/qgis/QGIS/pull/51703) | [PR #51708](https://github.com/qgis/QGIS/pull/51708) |
| Rätta att karttips inte visas för vektorlager där alternativet för HTML-karttips inte används | Ej rapporterat | [PR #51702](https://github.com/qgis/QGIS/pull/51702) | Opåverkat |
| Rätta skapandet av GeoPDF med exporterade teman som innehåller snedstreck | [#51480](https://github.com/qgis/QGIS/issues/51480) | [PR #51633](https://github.com/qgis/QGIS/pull/51633) | [PR #51677](https://github.com/qgis/QGIS/pull/51677) |
| Undvik att upprepa träfftestet för symboler för ändringar i teckenförklaringen som inte påverkar vilka symboler som visas på kartan | [#51455](https://github.com/qgis/QGIS/issues/51455) | [PR #51681](https://github.com/qgis/QGIS/pull/51681) | [PR #51738](https://github.com/qgis/QGIS/pull/51738) |
| Optimera beräkningarna för filtrering av teckenförklaringen efter karta eller uttryck | [#51233](https://github.com/qgis/QGIS/issues/51233) | [PR #51675](https://github.com/qgis/QGIS/pull/51675) | För riskabelt |
| \[Georefererare\] Rätta att varningen om saknat utdatafilnamn inte visas i alla situationer | Ej rapporterat | [PR #51673](https://github.com/qgis/QGIS/pull/51673) | [PR #51739](https://github.com/qgis/QGIS/pull/51739) |
| Se till att användning av variablerna \@geometry/@feature utlöser hämtning av geometri vid uttrycksberäkning | [#50791](https://github.com/qgis/QGIS/issues/50791) | [PR #51655](https://github.com/qgis/QGIS/pull/51655) | [PR #51678](https://github.com/qgis/QGIS/pull/51678) |
| Rätta genereringen av rasterhöjdprofiler för exakt horisontella eller vertikala linjer | [#51196](https://github.com/qgis/QGIS/issues/51196) | [PR #51637](https://github.com/qgis/QGIS/pull/51637) | [PR #52072](https://github.com/qgis/QGIS/pull/52072) |
| Procentkoda textvärden när fält skapas eller uppdateras i ArcGIS-objekttjänster | [#51509](https://github.com/qgis/QGIS/issues/51509) | [PR #51636](https://github.com/qgis/QGIS/pull/51636) | [PR #51654](https://github.com/qgis/QGIS/pull/51654) |
| Rätta att kolumner förskjuts ett steg vid dra och släpp till GDB | [#51435](https://github.com/qgis/QGIS/issues/51435) | [PR #51634](https://github.com/qgis/QGIS/pull/51634) | [PR #51969](https://github.com/qgis/QGIS/pull/51969) |
| Visa alternativet för oregelbundna tidssteg vid export av kartanimationer | [#51546](https://github.com/qgis/QGIS/issues/51546) | [PR #51632](https://github.com/qgis/QGIS/pull/51632) | [PR #51638](https://github.com/qgis/QGIS/pull/51638) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)
### Funktion: Felrättningar av David Signer
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.28 (GitHub) |
| --- | --- | --- | --- |
| WMS-symbolen i teckenförklaringen saknas för ”Meters at Scale”-symbolisering och projicerat CRS | [#50366](https://github.com/qgis/QGIS/issues/50366) | [PR #52015](https://github.com/qgis/QGIS/pull/52015) |  |
| Attributtabellens formulärvy tappar indexet när ett beroende lager ändras | [#43902](https://github.com/qgis/QGIS/issues/43902) | [PR #52046](https://github.com/qgis/QGIS/pull/52046) |  |
| Attributtabellens formulärvy tappar sitt index när urvalet ”yellow” ändras | inte rapporterat | [PR #52045](https://github.com/qgis/QGIS/pull/52045) |  |
| Objekt i relationsredigeraren går inte längre att markera | inte rapporterat | [PR #51914](https://github.com/qgis/QGIS/pull/51914) | Opåverkat |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [David Signer](https://opengis.ch/)

{{<content-end >}}
