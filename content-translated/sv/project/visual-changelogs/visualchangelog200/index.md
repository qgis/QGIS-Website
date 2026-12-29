---
HasBanner: false
draft: false
releaseDate: '2013-09-09'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.0
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.0{#changelog20 }
Utgivningsdatum: 2013-09-09

{{<table-of-contents >}}
## Analysverktyg
### Funktion: Kommandofält för bearbetning
För snabb åtkomst till verktygen för geobearbetning startar du Processing Commander (Ctrl + Alt + M) och börjar skriva namnet på verktyget du söker. Commander visar tillgängliga alternativ och startar det du väljer. Du slipper leta efter verktyg i menyerna och får dem direkt till hands.

![bild1](images/processing_commander_2.png)
### Funktion: Förbättringar av insticksmodulen för värmekartor
Insticksmodulen för värmekartor har fått många förbättringar och optimeringar som gör att värmekartorna skapas mycket snabbare. Dessutom kan du nu välja vilken kärnfunktion som används för att skapa värmekartan.

![bild2](images/Selection_027.png)
### Funktion: Stöd för bearbetning
Projektet SEXTANTE har porterats till QGIS och införlivats som en kärnfunktion. SEXTANTE har bytt namn till ”Processing” och har fått en ny meny i QGIS med tillgång till en omfattande verktygslåda för rumslig analys. Verktygslådan har ett mycket omfattande funktionsutbud med ett programmeringsgränssnitt i Python som gör det enkelt att lägga till verktyg och anslutningar till analysfunktioner i populära verktyg med öppen källkod som GRASS, OTB och SAGA.

![bild3](images/Selection_028.png)
### Funktion: Grafisk modellerare för bearbetning
En av de stora fördelarna med det nya bearbetningsramverket är att verktygen kan kombineras grafiskt. Med **den grafiska modelleraren för bearbetning** kan du bygga upp komplexa analyser av en serie små moduler med var sin uppgift. Du kan spara modellerna och använda dem som byggstenar i ännu mer komplexa modeller. Mycket kraft har byggts in direkt och det är enkelt att använda!

![bild4](images/Processing_modeler_029.png)
## Program- och projektalternativ
### Funktion: Ange standardprojekt vid start och projektmallar
I QGIS 2.0 kan du ange vad QGIS ska göra vid start. `New Project` (tidigare beteende, startar med ett tomt projekt), `Most recent` (läser in det senast använda projektet) och `Specific` (läser alltid in ett visst projekt). Med katalogen för projektmallar anger du var mallprojekten ska lagras. Alla projekt du sparar där blir tillgängliga som mallar när du väljer `Project --> New from template` i menyn.

![bild5](images/Screen_Shot_2013-09-12_at_11.23.02_PM.png)
### Funktion: Systemets miljövariabler
Du kan nu visa systemets aktuella miljövariabler och konfigurera många av dem i programmets dialogruta för alternativ. Det är användbart på plattformar som Mac, där ett grafiskt program inte nödvändigtvis ärver användarens skalmiljö. Det går också att visa och ställa in miljövariabler för externa verktyg som styrs av bearbetningsverktygslådan, till exempel SAGA och GRASS, samt aktivera felsökningsutdata för vissa delar av källkoden.

![bild6](images/changelog-2.0_sys-env-options.png)
### Funktion: Användardefinierade zoomskalor
Du kan nu konfigurera en lista med skalor för programmet och vid behov åsidosätta den per projekt. Listan visas i kombinationsrutan `Scale` i huvudfönstrets statusfält, så att du snabbt kan välja kända skalor för att effektivt visa och arbeta med aktuella datakällor. Definierade skalor kan exporteras till en XML-fil som kan importeras till andra projekt eller andra QGIS-installationer.

![bild7](images/changelog-2.0_predefined-scales.png)
## Bläddraren
### Funktion: Förbättringar av webbläsarpanelen i programmet
- Kataloger kan filtreras med jokertecken eller reguljära uttryck
- Ny funktion: `Projektets hemkatalog` (överordnad katalog till det aktuella projektet)
- Visa `Egenskaper` för den markerade katalogen i en dialogruta
- Välj vilka kataloger som ska genomsökas med `Snabbsökning`
- Välj att `lägga till en katalog` direkt i `Favoriter` via filbläddraren
- Ny katalog `/Volumes` på Mac (dold katalog för åtkomst till externa enheter)
- Ny grupp `OWS` (samling av tillgängliga kartserveranslutningar)
- Öppna en andra webbläsarpanel (`Visa -> Paneler -> Webbläsare (2)`) för att dra och släppa mellan webbläsarpanelerna
- Ikonerna sorteras nu efter typ av objektgrupp (filsystem, databaser, kartservrar)
- Lagrets `Egenskaper` har nu en tydligare visuell layout

![bild8](images/changelog-2.0_browser.png)
## Dataleverantörer
### Funktion: Ombyggd dataleverantör för raster
Systemet för rasterdataleverantörer har gjorts om helt. En av de bästa nya funktionerna är att du med 'Layer -\> Save As\...' kan spara ett rasterlager som ett nytt lager. Du kan då beskära och omsampla lagret samt projicera om det till ett nytt koordinatreferenssystem. Du kan också spara ett rasterlager som en renderad bild. Om du till exempel har ett enbandsraster med en färgpalett kan du spara det renderade lagret som ett georefererat RGB-lager.

![bild9](images/Selection_017.png)
### Funktion: Stöd för Oracle Spatial
QGIS 2.0 har nu stöd för Oracle Spatial.

![bild10](images/oracle.png)
### Funktion: Datakälla för Web Coverage Service
QGIS har nu inbyggt stöd för lager från Web Coverage Service. Du lägger till WCS på ungefär samma sätt som ett WMS- eller WFS-lager.
### Funktion: Raster använder som standard kumulativ klippning vid 2 procent
Många rasterbilder har ett stort antal avvikande värden som får bilderna att se urblekta ut. QGIS 2.0 ger mycket finare kontroll över hur raster renderas, bland annat genom att som standard använda kumulativ beskärning vid 2 och 98 procent när bildens färgrymd bestäms. Bilden visar QGIS 1.8 (vänster) och QGIS 2.0 (höger) när samma bild renderas med standardinställningarna.

![bild11](images/Selection_023.png)
### Funktion: Identifieringsformat för WMS
Du kan nu välja format för identifieringsverktygets resultat för WMS-lager om servern stöder flera kända format. De format som stöds är HTML, objekt (GML) och oformaterad text. Om du väljer objektformatet GML får resultatet samma form som för vektorlager. Geometrin kan markeras och objektet, inklusive attribut och geometri, kan kopieras till urklipp och klistras in i ett annat lager.

![bild12](images/wms-identify.png)
### Funktion: Stöd för WMTS
WMS-klienten i QGIS stöder nu WMTS (Web Mapping Tile Service), inklusive val av deldatamängder som tidsutsnitt. När du lägger till ett WMS-lager från en kompatibel server får du välja vilket tidsutsnitt som ska visas.

![bild13](images/Selection_035.png)
## Allmänt
### Funktion: Quantum GIS heter nu enbart ”QGIS”
Ordet ”Quantum” i ”Quantum GIS” hade aldrig någon särskild betydelse, och det skapade viss förvirring att kalla projektet både `Quantum GIS` och `QGIS`. Vi förenklar projektet och slutar som ett led i arbetet officiellt använda ordet `Quantum`. Hädanefter heter vi enbart `QGIS` (med enbart versaler). Vi kommer att uppdatera all vår kod och vårt informationsmaterial så att detta framgår.

![bild14](images/qgis.png)
## Etikettering
### Funktion: Nytt etikettsystem
Systemet för etikettering har gjorts om helt. Det innehåller nu många nya funktioner, som skuggor, vägnummermärken, betydligt fler datastyrda alternativ och olika prestandaförbättringar. Vi håller gradvis på att avveckla systemet för ”gamla etiketter”. Funktionen finns kvar i denna version men väntas försvinna i en kommande version.

![bild15](images/Layer_labeling_settings_003_1.png)
### Funktion: Uttrycksbaserade etikettegenskaper
Etiketternas egenskaper kan nu använda alla möjligheter i vanliga etikett- och regeluttryck. Nästan varje egenskap kan anges med ett uttryck eller ett fältvärde, vilket ger dig större kontroll över etiketternas utseende. Uttryck kan hänvisa till ett fält (till exempel ange teckenstorleken utifrån värdet i fältet ”font”) eller innehålla mer komplex logik.

Exempel på egenskaper som kan kopplas till uttryck:
- Teckensnitt
- Storlek
- Stil
- Buffertstorlek

![bild16](images/2013-09-05_09_44_59-qgis-dev-bin.png)
### Funktion: Den äldre etikettmotorn utfasad
Den äldre etikettmotorn i QGIS 1.8 och tidigare är nu utfasad och bör inte användas, men har inte tagits bort. Det gör att användare kan flytta befintliga projekt från den gamla till den nya etiketteringsmotorn.

Följande riktlinjer gäller när den äldre etikettmotorn används i QGIS 2.0:
- Fliken för den utfasade etikettmotorn tas bort från vektorlagrets egenskapsdialogruta för nya projekt och för äldre öppnade projekt som inte använder den motorn.
- Den utfasade fliken förblir aktiv för äldre öppnade projekt om något lager använder motorn. Den försvinner inte heller om projektet sparas utan lager som har den äldre etiketteringsmotorn aktiverad.

Fliken för den utfasade etikettmotorn kan aktiveras och inaktiveras för det aktuella projektet med kommandon i Python-konsolen, till exempel:

    >>> QgsProject.instance().writeEntry('DeprecatedLabels', '/Enabled', True | False)
    # or
    >>> QgsProject.instance().removeEntry('DeprecatedLabels', '/')
    
**OBS** Det är *mycket sannolikt* att den utfasade etikettmotorn tas bort helt före nästa stabila version av QGIS. Flytta äldre projekt till den nya motorn.

![bild17](images/changelog-2.0_labels-deprecated.png)
## Lagerpanelen
### Funktion: Visuell återkoppling och alternativ i teckenförklaringen
- Totalt antal objekt i lagret och antal per symbol
- Vektorlager i redigeringsläge har nu en röd penna som visar att det finns ändringar som ännu inte sparats
- Det aktiva lagret är nu understruket så att det syns vid markering av flera lager eller när inget lager är markerat
- Om du klickar på ett tomt område utanför listposterna avmarkeras valet
- `Högerklick` behandlas nu som `vänsterklick` innan snabbmenyn visas, så att det räcker med ett klick i stället för två
- Grupper och lager kan visas med fetstil
- Förhandsgranskningsikoner som skapas för rasterlager kan nu stängas av i projekt där renderingen kan vara långsam

![bild18](images/changelog-2.0_visual-options.png)
### Funktion: Duplicera befintligt kartlager
Duplicera markerade vektor- och rasterlager i lagerpanelen. Det motsvarar att importera samma datakälla igen som ett separat lager och sedan kopiera och klistra in stil- och symbologiegenskaper.

![bild19](images/changelog-2.0_dup-layer_1.png)
### Funktion: Redigeringskommandon för flera lager
Du kan nu markera flera lager i lagerpanelen och, om något av dem är ett vektorlager i redigeringsläge, välja att spara, återställa eller avbryta aktuella osparade ändringar. Du kan också välja att tillämpa åtgärderna på alla lager, oavsett markering.

![bild20](images/changelog-2.0_current-edits.png)
## Kartlayout
### Funktion: HTML-objekt i kartan
Du kan nu placera HTML-element på kartan.

![bild21](images/Composer_1_006.png)
### Funktion: Stöd för flera sidor
Ett utskriftslayoutfönster kan nu innehålla flera sidor.

![bild22](images/2013-09-08_22_31_33-Composer_1.png)
### Funktion: Uttryck i layoutetiketter
Etikettobjektet i layouten var ganska begränsat i version 1.8 och tillät bara en enda variabel, \$CURRENT_DATE. I version 2.0 har stöd för fullständiga uttryck lagts till, vilket ger större möjligheter att styra de färdiga etiketterna.

En etikett med ett uttryck som:

    This was printed on: [% format_date( $now, 'dd.MM.yyyy')%]
    
utvärderas vid utskrift och visning för att skapa:

    This was printed on: 06.09.2013
    
När en atlas skapas kan uttrycken även använda attributvärdena för de objekt som är aktiva, vilket möjliggör exempelvis:

    Asset ID [% "ID" %] and the Tree Type is [% "TreeType" %]
    
![bild23](images/2013-09-06_09_53_30-Composer_1.png)
### Funktion: Automatiska snäpplinjer
Att kunna justera kartobjekten snyggt är avgörande för fina tryckta kartor. Automatiska stödlinjer har lagts till så att du enkelt kan justera objekten i layouten genom att dra ett objekt nära ett annat.

![bild24](images/2013-09-05_10_05_01-Composer_1.png)
### Funktion: Manuella snäpplinjer
Ibland behöver du placera objekt på ett visst avstånd från varandra i layouten. Med de nya manuella stödlinjerna kan du lägga till hjälplinjer för att justera objekten efter en gemensam linje. Dra bara från den övre eller vänstra linjalen för att lägga till en hjälplinje.

![bild25](images/2013-09-05_10_09_41-Composer_1.png)
### Funktion: Skapa kartserier
Har du behövt skapa en kartserie? Det har du säkert. Layoutverktyget kan nu skapa kartserier med den inbyggda atlasfunktionen. Täckningslagren kan bestå av punkter, linjer eller polygoner, och det aktuella objektets attributdata finns tillgängliga i etiketter för dynamisk ersättning av värden.

![bild26](images/Picture1.png)
### Funktion: Automatiskt översiktsstöd i kartramar
Behöver du visa det aktuella området i huvudkartans ram i ett mindre översiktsfönster? Det går nu. Kartramen kan visa utbredningen för andra ramar och uppdateras när de flyttas. Tillsammans med atlasfunktionen, som nu ingår i layoutverktyget, ger det smidiga möjligheter att skapa kartor. Översiktsramen använder samma stilinställningar som en vanlig polygon i kartan, så du har fria händer att utforma den.

![bild27](images/Picture1_1.png)
### Funktion: Blandning av lager
Lagerblandning gör det möjligt att kombinera lager på nya sätt. I äldre versioner kunde du bara göra lagret genomskinligt. Nu kan du välja mellan mer avancerade alternativ som ”multiply” och ”darken only” och många fler.

Blandning kan användas både i den vanliga kartvyn och i utskriftslayouten. En kort handledning om hur du använder blandning i utskriftslayouten för att få ut mesta möjliga av bakgrundsbilder finns i [”Vintage map design using QGIS”](http://anitagraser.com/2013/07/29/vintage-map-design-using-qgis/).

![bild28](images/printcomposer_blending_1.png)
### Funktion: Stöd för HTML-etiketter
Stöd för HTML har lagts till i layoutens etikettobjekt och ger dig ännu större kontroll över de färdiga kartorna. HTML-etiketter stöder fullständiga CSS-stilmallar, HTML och även JavaScript om du vill använda det.

![bild29](images/html.png)
### Funktion: Teckenförklaring med flera kolumner
Layoutens teckenförklaring stöder nu flera kolumner. Ett enskilt lager med många klasser kan vid behov delas upp i flera kolumner. Lager med en enda symbol läggs nu som standard till på en enda rad. Tre olika stilar kan tilldelas lager- och grupptitlar: Grupp, Undergrupp eller Dold. Titelstilarna gör det möjligt att gruppera objekten visuellt på valfritt sätt. Ett lager med en enda symbol kan till exempel visas på en rad eller med lagertitel som i version 1.8. Symboler från flera efterföljande lager kan samlas i en grupp genom att titlarna döljs. Antal objekt kan läggas till i etiketterna.

![bild30](images/multicolumn-legend.png)
### Funktion: Förbättrad hantering av utskriftslayouter
Följande förbättringar har gjorts i hanteringen av utskriftslayouter:
- Du kan nu ange layoutens namn när den skapas och vid behov utgå från namnen på andra layouter
- Utskriftslayouter kan nu dupliceras
- `Ny från mall` och `Specifik` (i layouthanteraren) skapar en layout från en mall var som helst i filsystemet
- Det överordnade projektet kan nu sparas direkt från layoutens arbetsyta
- Alla åtgärder för layouthantering är nu tillgängliga direkt från layoutens arbetsyta

![bild31](images/changelog-2.0_composer-mngmnt.png)
## Insticksmoduler
### Funktion: Ombyggd hantering av insticksmoduler
I QGIS 1.x var hanteringen av insticksmoduler något förvirrande med två gränssnitt, ett för redan installerade insticksmoduler och ett för att hämta Python-insticksmoduler från ett externt förråd. I QGIS 2.0 inför vi **en ny, gemensam hanterare för insticksmoduler** där du kan hämta, aktivera, inaktivera och allmänt hantera dina insticksmoduler på ett ställe. Dessutom har gränssnittet fått fina sidoflikar och lättigenkännliga ikoner!

![bild32](images/Plugin_Manager_024.png)
## Programmerbarhet
### Funktion: Ny Python-konsol
Den nya Python-konsolen ger dig ännu fler möjligheter. Den har nu automatisk komplettering, syntaxmarkering och justerbara teckensnittsinställningar. Kodredigeraren vid sidan gör det lättare att skriva in större kodblock och låter dig öppna och köra valfri Python-fil i QGIS-sessionen.

![bild33](images/pyconsole.png)
### Funktion: Fler uttrycksfunktioner
Uttrycksmotorn används allt mer i QGIS, bland annat för uttrycksbaserade etiketter och symboler. Därför har många fler funktioner lagts till i uttrycksbyggaren, där alla är tillgängliga. Alla funktioner har utförlig hjälp och användningsanvisningar.

![bild34](images/2013-09-06_09_10_49-Expression_based_label.png)
### Funktion: Egna uttrycksfunktioner
Om uttrycksmotorn saknar funktionen du behöver kan du lägga till nya funktioner med en insticksmodul och ett enkelt Python-API.

![bild35](images/2013-09-06_09_14_58-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Funktion: Nytt och tydligare Python-API
Python-API:et har gjorts om för att programmeringen ska bli enklare och mer idiomatisk i Python. API:et i QGIS 2.0 använder SIP V2, vilket tar bort behovet av den krångliga logiken med toString() och toInt() när man arbetar med värden. Typerna konverteras nu till Pythons egna typer, vilket gör gränssnittet smidigare. Attribut nås nu direkt på objektet genom enkel uppslagning med en nyckel. Indexuppslagning och attributkartor behövs inte längre.

    >>> feature['mycolumn'] = 10
    >>> feature['mycolumn']
    10
    
Sättet att läsa objekt från ett lager har också förbättrats, vilket möjliggör flertrådning i framtida versioner.

    for feature in layer.getFeatures():
           print feature['mycolumn']
    
![bild36](images/2013-09-06_09_28_08-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Funktion: Kodkompatibilitet med version 1.x
Eftersom detta är en huvudversion är API:et inte helt kompatibelt med tidigare 1.x-versioner. I de flesta fall bör det vara ganska enkelt att anpassa koden. Börja gärna med [den här guiden](https://github.com/qgis/QGIS/wiki/Python_plugin_API_changes_from_18_to_20). Använd utvecklarnas e-postlista om du behöver mer hjälp.

![bild37](images/Selection_021.png)
### Funktion: Python-makron för projekt
En Python-modul som sparats i en projektfil av typen .qgs kan läsas in och köra särskilda funktioner vid följande projekthändelser:
- `openProject()`
- `saveProject()`
- `closeProject()`

Du kan ange i programinställningarna om makron ska köras.

![bild38](images/changelog-2.0_project-macros_w-setttings.png)
## Symbolik
### Funktion: Datadefinierade egenskaper
Med de nya datadefinierade egenskaperna kan du styra symboltyp, storlek, färg, rotation och många andra egenskaper via objektens attribut.

![bild39](images/datadefinedproperties2.png)
### Funktion: Förbättrad hantering av symbollager
Den nya översikten över symbollager har en tydlig trädstruktur som ger snabb och enkel åtkomst till alla symbollager.

![bild40](images/symbollayertree.png)
### Funktion: Stöd för transparens i färgdefinitioner
På de flesta ställen där du väljer färger kan du nu ange alfakanalen i QGIS, som avgör hur genomskinlig färgen ska vara. Det gör att du kan skapa snygga kartor och enkelt dölja data som du inte vill att användarna ska se.

![bild41](images/Layer_Properties_-_nat_026_1.png)
### Funktion: Färgkontroll för rasterlager
I QGIS 2.0 kan du styra rasterlagrens utseende i detalj. Du har full kontroll över ljusstyrka, kontrast och mättnad. Det finns till och med alternativ för att visa raster i gråskala eller färglägga dem med en viss färg.

![bild42](images/Layer_Properties_-_blue_marble_032.png)
### Funktion: Kopiera symbologi mellan lager
Det är nu mycket enkelt att kopiera symbolik från ett lager till ett annat. Om du arbetar med flera liknande lager kan du högerklicka på ett lager, välja `Copy Style` i snabbmenyn och sedan högerklicka på ett annat lager och välja `Paste-Style`.

![bild43](images/Selection_034.png)
### Funktion: Spara stilar i databasen
Om du lagrar vektordata i en databas kan du nu spara lagrens stildefinitioner direkt i databasen. Det gör det enkelt att dela lager med stilar i en organisation eller i en miljö med flera användare.

![bild44](images/Selection_037.png)
### Funktion: Stöd för färggradienter
Färgramper finns nu på många ställen i QGIS inställningar för symbolik, och QGIS levereras med ett stort, utbyggbart utbud av färgramper. Du kan också utforma egna, och många [cpt-city](http://soliton.vm.bytemark.co.uk/pub/cpt-city/)-teman ingår nu från början i QGIS. Färgramper har även fullt stöd för genomskinlighet!

![bild45](images/Selection_038.png)
### Funktion: Ange egna standardstilar för alla lagertyper
Nu kan du i QGIS styra hur nya lager ritas när de saknar en befintlig `.qml`-stil. Du kan också ange standardvärdet för genomskinlighet för nya lager och om symbolerna ska tilldelas slumpmässiga färger.

![bild46](images/Screen_Shot_2013-09-12_at_11.18.52_PM.png)
## Användargränssnitt
### Funktion: Nytt ikontema
Vi har uppdaterat ikontemat till temat ”GIS”, vilket ger QGIS gränssnitt ett enhetligare och mer professionellt utseende.

![bild47](images/Selection_001_1.png)
### Funktion: Sidoflikar och utfällbara grupper
Vi har standardiserat flikarnas layout och infört hopfällbara grupprutor i många dialogrutor för att göra det lättare att navigera bland alternativen och utnyttja skärmytan bättre.

![bild48](images/Selection_005.png)
### Funktion: Diskreta aviseringar
Ofta vill vi informera dig om något utan att avbryta ditt arbete eller vara i vägen. Med det nya aviseringssystemet kan QGIS visa viktig information i ett gult meddelandefält överst på kartduken. Du behöver inte hantera meddelandet direkt om du är upptagen med något annat. Programmerare kan också skapa sådana aviseringar, till exempel från en insticksmodul, med vårt Python-API.

![bild49](images/Selection_030.png)
### Funktion: Eget teckensnitt för programmet och Qt-stilmall
Du kan nu ange systemteckensnittet som används i programmets gränssnitt. En insticksmodul i C++ eller Python som är underordnad QGIS grafiska program eller har kopierat eller tillämpat programmets grafiska stilmall kan ärva dess stil. Det är användbart för att rätta gränssnittsproblem på olika plattformar och när du använder egna Qt-komponenter för QGIS, som `QgsCollapsibleGroupBox`.

Den genererade stilmallen för QGIS grafiska program på den aktuella plattformen kan nås efter start med följande kommando i PyQGIS:

    qgis.utils.iface.mainWindow().styleSheet()
    
![bild50](images/changelog-2.0_app-font.png)
### Funktion: Färgväljare som uppdateras direkt
Alla färgväljarknappar i gränssnittet har uppdaterats så att de visuellt visar om den aktuella färgen har en genomskinlighetskomponent, en så kallad alfakanal. Färgväljaren som öppnas med de nya färgknapparna är nu alltid operativsystemets standardväljare. Om du markerar `Use live-updating color chooser dialogs` under `Options -> General -> Application` visas varje ändring i färgväljaren omedelbart på färgknappen och, där det är tillämpligt, på det objekt som redigeras.

![bild51](images/changelog-2.0_live-color-dlgs.png)
### Funktion: SVG-annoteringar
I QGIS 2.0 kan du lägga till SVG-annoteringar på kartan, antingen förankrade på en viss plats eller relativt placerade över kartduken.

![bild52](images/Screen_Shot_2013-09-14_at_9.39.11_AM.png)
### Funktion: Skapa formulär genom att dra och släppa
QGIS 2.0 har ett nytt system för att skapa formulär för datainmatning. Med formulärredigeraren kan du dra och släppa fält och skapa tydliga formulär med flikar som samlar relaterade fält. Nu är det mycket enklare att styra hur användarna matar in data.

![bild53](images/Screen_Shot_2013-09-14_at_2.17.27_PM.png)
### Funktion: Verktyg för standardåtgärd
Om du använder åtgärder för vektorlager, små uppgifter som kan köras när du klickar på ett objekt, kommer du att uppskatta det nya åtgärdsverktyget i verktygsfältet. Med det kan du välja en aktiv åtgärd och sedan klicka på objekten för att köra den.

![bild54](images/Screen_Shot_2013-09-14_at_2.27.03_PM.png)

{{<content-end >}}
