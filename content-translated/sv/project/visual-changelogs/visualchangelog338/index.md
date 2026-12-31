---
HasBanner: false
draft: false
releaseDate: '2024-06-21'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.38
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.38{#changelog338 }
![](images/projects/77e273e90ec2f1953a8c0b5b0097a235c85f2425.png)

Utgivningsdatum: 2024-06-21

QGIS-projektet presenterar QGIS 3.38 Grenoble, en omfattande uppdatering med nya möjligheter att utforska rumsliga data. Utgåvan ger bättre datafiltrering och tät integrering av filterkriterier mellan olika projektdelar, vilket ger användarna större kontroll över datautforskningen.

Höjdhanteringen har förbättrats med en ny höjdkontroll och möjlighet att uttryckligen ange ett vertikalt KRS för projektet. Tidigare versioner tog av tekniska skäl bort information om vertikala KRS, enligt [QGIS förbättringsförslag 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267). Nu återinförs denna viktiga del av hanteringen av rumsliga data i QGIS.

QGIS 3.38 innehåller dessutom många förbättringar av användbarheten, stöd för CMYK-färger, förbättrad sökning och nya funktioner för bland annat DXF, nät och SensorThings.

För en snabb överblick över alla nya funktioner kan du se [videon med höjdpunkterna på YouTube](https://www.youtube.com/watch?v=oktjj7xBZ54).

[![](https://img.youtube.com/vi/oktjj7xBZ54/0.jpg)](https://www.youtube.com/watch?v=oktjj7xBZ54)

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell stödmedlem i projektet finns mer information på vår [sida för stödmedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över våra nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.
## Tid
### Funktion: Nytt tidsläge med pixelvärde som datum och tid
Ett nytt tidsläge för rasterlager tolkar varje pixel som ett datum- och tidsvärde.

När ett rasterlager återges i detta tidsläge döljs pixlar som ligger utanför tidsintervallet för renderingskontexten.

Exempel på användning av tidsläget är:
- visning av förändrad markanvändning, exempelvis avskogning
- visning av översvämningar över tid
- visning av förflyttningskostnad, exempelvis med GRASS `r.walk`

![](images/entries/e9349bf2255cb4e027d1f91460eb4fea9710c4c1.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Kartverktyg
### Funktion: Lägg till höjdkontroll för filtrering av höjddata i 2D-kartor
En ny höjdkontroll låter användaren filtrera höjddata i 2D-kartor. Den fungerar som tidskontrollen men avgränsar data efter z-intervall i enlighet med [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201).

Funktionen nås via den nya undermenyn Datafiltrering i menyn Visa, tillsammans med nya menyalternativ för tidskontrollen.

Kontrollen visas som ett intervallreglage till vänster om kartan. Med en konfigurationsåtgärd anges projektets höjdintervall, som bestämmer vilket intervall widgeten erbjuder.

![](images/entries/09e8196d117fbd9dc521e59ed5e206ced16e14ab.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till stöd för z-intervall i kartytor och kartinställningar
Kartytor stöder nu höjdfiltrering

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Ange fast bredd för höjdskivor i höjdkontrollen
Ett nytt alternativ i höjdkontrollens konfigurationsmeny gör det möjligt att ange en fast bredd för höjdskivor.

Det är användbart när ett visst höjdintervall önskas eller när intervallets bredd alltid ska vara noll.

![](images/entries/89ac87d5ec596dbd04f45be17dac9532d4a120b4.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Användargränssnitt
### Funktion: Sök med reguljära uttryck
Ett valfritt läge för reguljära uttryck finns nu bland de avancerade sökalternativen, på samma sätt som i kodredigerarens uppdaterade sökfunktion.

![](images/entries/2ab6a0a0e6837a51cf7e50a7104359fc063ced7e.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Öppna uttrycksbyggaren med mittenklick på ikonen för datadefinierad åsidosättning
## Beskrivning
Ett mittenklick på ikonen för datadefinierad åsidosättning öppnar dialogrutan Uttrycksbyggaren direkt. Det är en genväg till att högerklicka och sedan vänsterklicka på menyalternativet Redigera.

![](images/entries/f44815b85558f76d7a6e6791370f683def53d51d.gif)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Symbolik
### Funktion: Ny enfärgsrenderare för raster
Rasterlager har fått en ny enfärgsstil som gör det enkelt att återge ett raster med en enda färg.

![](images/entries/73049b50b1c9d2e2c0c22fbfdd00db58d4ffc5c0.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Stöd för vindfjädrar i vektordataset för nät
Vindfjädrar är ett vanligt sätt att visa vindstyrka och riktning på kartor. Den nya symboltypen gör det enkelt att använda denna visualisering för nätens vektordataset.

Vindfjädrar anger vindhastigheten i knop (nautiska mil per timme). Användaren måste därför välja rätt dataenhet för korrekt visning eller använda en egen multiplikator för att konvertera värdet till knop.

![](images/entries/1f5b158227f114192f411835adfb8dd40d0a8900.webp)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Etikettering
### Funktion: Inställning för maximalt avstånd för punktetiketter
En ny valfri inställning för placeringslägena ”Around point” och ”Cartographic” anger etikettens största avstånd från objektet. Tillsammans med den befintliga avståndsinställningen definierar den ett intervall för hur långt från respektive punktobjekt etiketterna får placeras.

Det ger större flexibilitet i placeringen och gör det möjligt att placera fler etiketter på kartor med mycket innehåll.

I läget ”around point” prioriteras alltid etikettplaceringar närmare punkten framför dem längre bort.

I läget ”cartographic” prioriteras också närmare etiketter som standard. En ny kombinationsruta låter användaren välja att prioritera positionsordningen. Då föredras exempelvis den övre vänstra positionen oavsett avstånd från punkten. Andra positioner används först när inga etiketter kan placeras inom det maximala etikettavståndet.

![](images/entries/cf8223309d9bf77cf5634a7166706e3b9841bda9.webp)

Funktionen finansierades av Rubicon Concierge Real Estate Services

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till placering över punkten i kartografiskt etikettläge
I det kartografiska placeringsläget finns nu alternativet ”O”, som betyder ”over point”.

När objektets datadefinierade placeringsprioriteringar innehåller det nya alternativet O kan etiketten placeras direkt över motsvarande punkt.

![](images/entries/25c00222d0e6f17efda6784e8ce9a577275618a8.webp)

Funktionen finansierades av Rubicon Concierge Real Estate Services

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Rendering
### Funktion: Datadefinierad styrning av värmekartans radie och maxvärde
Det gör det möjligt att ange radie och maxvärde utifrån exempelvis aktuell kartskala, aktuellt utskriftsatlasobjekt eller aktuellt tidsintervall.

Ändringen omfattar också det grundstöd som behövs för datadefinierade egenskaper på objektrenderarnivå. Det kan användas för att utöka andra klasser av vektorrenderare, till exempel punktkluster och punktförskjutning.

Funktionen finansierades av Rubicon Concierge Real Estate Services

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Utskriftslayouter
### Funktion: Stöd för tabulatortecken i QgsTextFormat och QgsTextRenderer
En [regression](https://github.com/qgis/QGIS/issues/56981) gjorde att QGIS tog bort tabulatortecken och begränsade användningen av dem, till exempel för att justera tecken i teckenförklaringar.

![](images/entries/b8934ab8ad907adbc628a9e168fcbd9c88af83ee.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Kopiera layoutens rutnät
En knapp för att kopiera det markerade rutnätet har lagts till i utskriftslayouten.

Det förenklar skapandet av rutnät som bara skiljer sig lite från ett befintligt rutnät och gör det möjligt att använda ett befintligt rutnät som mall.

![](images/entries/bad634a873669247fe13d334d080b0b1cb6e1363.webp)

Funktionen finansierades av [NaturalGIS](https://naturalgis.pt/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Filter för z-intervall i layoutkartor
En ny inställning för layoutens kartobjekt låter användaren ange ett särskilt höjd-/z-intervall för filtrering av 2D-layoutkartor, på samma sätt som för tidsfilter.

När intervallet anges filtreras kartlager som stöder 2D-filtrering efter z så att bara innehåll inom intervallet visas.

Z-intervallet kan också vara datadefinierat, så att olika intervall används för atlas- eller rapportobjekt utifrån deras egenskaper.

![](images/entries/c7f2cc35cfaf4a101ee2be654688142fb83ac055.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Knappar för att expandera och fälla ihop trädet med teckenförklaringar i layouten
Nya knappar gör det enkelt att expandera eller fälla ihop träden med teckenförklaringar i utskriftslayouter.

![](images/entries/e3ada0021b7137123133b645093168bd483530a7.webp)

Funktionen utvecklades av [Harrissou Sant-anna](https://github.com/DelazJ)
## Uttryck
### Funktion: Variabeln @map\_z\_range för kartans z-intervall
Nya variabler för de aktuella värdena `@map_z_range_lower` och `@map_z_range_upper` har lagts till i QGIS-uttryck. De motsvarar kartytans z-intervall.

![](images/entries/ab7a53d114337665cded7fd178658144222d1962.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Datahantering
### Funktion: Dupliceringsprincip för fält när objekt dupliceras
När ett objekt och dess underordnade objekt dupliceras finns en ny dupliceringsprincip för QgsField-objekt.

Beteendet kan konfigureras i gränssnittet för principer i lagrets objektformulär. Den angivna principen tillämpas när objekt dupliceras med allmänna kartverktyg, exempelvis vid digitalisering med ”move and copy” eller vid kopiering och inklistring från kartytan eller attributtabellen.

Det finns för närvarande tre principer:
- **Duplicate Value** (standardläge): Skapar en kopia av attributvärdet från källobjektet.
- **Default Value**: Till skillnad från standardläget återställer inställningen nya objekt till objektformulärets standardvärde enligt formulärdesignern, vanligen ett QGIS-uttryck.
- **Remove Value**: Tar bort fältvärdet (NULL).

![](images/entries/76e7f27309a07b9bb7e61a074efa81c1340bfbed.webp)

Funktionen utvecklades av [signedav](https://github.com/signedav)
### Funktion: Tidsläget \"Fixed Time Range Per Band\" för raster
Läget kan användas när varje band i rasterlagret har ett fast tidsintervall, exempelvis i NetCDF-filer.

Användaren kan manuellt fylla i en tabell med start- och slutdatum för varje rasterband eller skapa tabellen med QGIS-uttryck som returnerar datum- och tidsvärden

![](images/entries/7075b0b60ec0f0d4e5901e4d94452fa187b9a787.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Fast höjdintervall för rasterlager
Ett nytt alternativ anger hur höjd kopplas till rasterlager. Ett fast höjdintervall kan anges för lager med en enda fast höjd eller ett intervall av höjdvärden.

Användaren kan ange lagrets nedre och övre höjdgräns och om respektive gräns ska ingå i intervallet.

När alternativet är aktiverat visas lagret i 2D-kartor med höjdfiltrering bara om lagrets intervall ingår i kartans z-intervall.

![](images/entries/64a2386154517472b58a41f2551b0d8d30951770.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Fast höjdintervall för nätlager
Ett nytt läge med fast höjdintervall finns för nätlager, motsvarande läget för rasterlager. Det låter användaren ange en enda fast höjd eller ett intervall av höjdvärden för lagret.

Användaren kan ange lagrets nedre och övre höjdgräns och om respektive gräns ska ingå i intervallet.

När alternativet är aktiverat visas lagret i 2D-kartor med höjdfiltrering bara om lagrets intervall ingår i kartans z-intervall.

![](images/entries/88a53a76a505418c2ed776f70fb56cd5bd85031b.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Höjdläget \"fixed range per band\" för raster
I det nya läget kan varje rasterband ha ett fast höjdintervall.

Det är avsett för datakällor med höjddata i banden, exempelvis ett NetCDF-raster med temperaturdata från olika havsdjup.

Vid rendering väljs det ÖVERSTA matchande bandet för lagrets data. Renderarens konfiguration förblir oförändrad oavsett vilket band som matchar. Användaren måste därför konfigurera återgivningen med ett representativt intervall som täcker data från alla band.

Lagerkonfigurationen visas som en redigerbar tabell med rasterbandens nedre och övre värden. Användaren kan fylla i värdena manuellt eller låta ett QGIS-uttryck fylla i alla bandvärden automatiskt.

Med uttryck går det att hämta användbar information ur filmetadata som annars kan vara svår att bearbeta, till exempel själva bandnamnen, som ”Band 001: depth=-5500 (meters)”.

![](images/entries/9622032fd646ac79cc63e48ed30eca1841c9993b.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läget \"dynamic elevation range per band\" för raster
I det nya dynamiska läget beräknas rasterbandens höjdintervall med två QGIS-uttryck för intervallets nedre och övre gränser.

Användaren kan ange ett QGIS-uttryck för vardera gränsen med variabler som @band, @band\_name och @band\_description, tillsammans med vanliga uttrycksvärden, globala variabler och projektvariabler.

Till exempel:

    @band * 100
    
Det kan användas när varje band motsvarar ett vertikalt skikt på 100 m.

Uttrycket utvärderas vid behov för att bestämma varje bands faktiska höjdintervall.

I läget ”Fixed Elevation Range Per Band” anges höjden manuellt för varje band och värdena behandlas som konstanter. Det passar bäst för raster med oregelbundna steg mellan bandens höjder. Det dynamiska läget passar bättre för data med regelbundna höjdsteg mellan banden.

![](images/entries/d40450a1bcc9d3d2d3c5565681228b1d52256b69.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Fast höjdintervall per datagrupp för nätlager
Nätlager kan nu få ett fast höjdintervall per datagrupp. Det motsvarar rasterlagrens nya läge med fast intervall per band, men intervallet anges för varje datagrupp.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Exportera alla linjer med minsta bredd i DXF
Ett valfritt DXF-exportalternativ låter användaren skriva alla linjer med minsta bredd 0 (hårlinje).

Linjer med bredden noll i DXF-filer förblir vanligen tunna i CAD-program oavsett zoomnivå. Funktionen kan därför förbättra kompatibiliteten när exporterade DXF-filer redigeras i andra program, särskilt vid hög datatäthet.

![](images/entries/1c7a18b41d42049e6c6ab7538d74d69406b837bb.webp)

Funktionen finansierades av [Stadtwerke München](http://www.swm.de/)

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Åsidosätt lagernamn vid DXF-export
Det går nu att åsidosätta utdatanamnet för enskilda lager som exporteras. Nya inställningar finns i DXF-dialogrutorna för projekt- och lagerexport samt i bearbetningsalgoritmen Exportera lager till DXF.

![](images/entries/83f65d9f8afbd45ecc0fa6b2804a7981f6192e7e.webp)

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://qgis.ch/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Skapa DXF-block för punktsymboler med datadefinierade egenskaper
Användningen av referenser i DXF har förbättrats, särskilt för komplexa datadefinierade egenskaper. Det ger betydligt mindre DXF-filer för komplexa lager med återkommande punktsymboler.

Attributen hashkodas för att optimera prestandan och ta hänsyn till alla möjliga attributkombinationer. Om många kombinationer är unika används varje block nästan bara en gång, vilket ger en stor utdatafil. Dialogrutan \"Export Project to DXF\" har därför nya alternativ för att begränsa antalet block per symbollager. Värdet -1 betyder ingen begränsning. Med exempelvis gränsen 5 skapas bara de fem block som har flest referenser. Övriga symboler skrivs direkt i filen.

![](images/entries/5de078fe33adb052f1177d7359432e69c84d81fa.webp)

Funktionen finansierades av [Stadtwerke München](http://www.swm.de)

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Lägg till alternativet att bara använda markerade objekt vid DXF-export
Ett nytt alternativ i DXF-exportdialogrutorna låter användaren exportera enbart de objekt som ingår i den aktuella markeringen.

Som standard är inställningen falsk.

![](images/entries/28e6ac14aac9b118efadc23167f795da2bc0c19c.webp)

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://www.qgis.ch/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Importera och exportera inställningar för dialogrutan DXF-export
Användare kan spara och återställa gränssnittsinställningarna för DXF-exportdialogrutan. Det går att exportera valfritt antal konfigurationer för återanvändning eller delning med kollegor.

Inställningarna exporteras till en XML-fil som kan läsas in i gränssnittet för DXF-export och då skriva över befintliga konfigurationsvärden.

![](images/entries/7f343b6a090823e6a090f4a33423cdd52fb655a8.webp)

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://qgis.ch/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Formulär och widgetar
### Funktion: CMYK-stöd för färgwidgeten
Färgwidgeten har fått stöd för CMYK-färger enligt [CMYK-förslaget](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283).

![](images/entries/b5572a60bcc06b580b55f42d2b87f6825daa5774.webp)

Funktionen finansierades av Métropôle de Bordeaux

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Lägg till överordnat objekts kontext när ett underordnat objekt läggs till eller redigeras
Kontexten current\_parent\_* finns nu när underordnade objekt läggs till eller redigeras i attributformulärets relationsredigerare.

Det är särskilt användbart när ett registrerat objekt eller värde beror på ett överordnat objekt som registreras samtidigt. Innan det överordnade objektet har registrerats går det annars inte att hämta dess attribut och geometri.

Funktionen finansierades av [Hansestadt Herford](https://www.herford.de/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Lägg till matchning av delsträng i värderelationswidgetens komplettering
Tidigare matchade kompletteringen bara från början av strängen. Med en ny kryssruta kan användaren matcha värden var som helst i strängen.

Det tidigare beteendet är fortfarande standard, så användaren måste aktivera inställningen.

![](images/entries/3834e0b22600cce776ac149910fd9246bda6bd9c.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Gruppering i värderelationer
Widgeten för värderelationer har fått stöd för att gruppera om poster efter värde. Användaren kan också visa gruppvärdet som grupprubrik i kombinationsrutor och tabeller.

![](images/entries/3ef4fa48ee89cc91babb736dd477a1db6b66bcbc.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Lagerlegend
### Funktion: Visa färgramp i teckenförklaringen för vektorlager med värmekarta
QGIS visar nu färgrampen som en gradientstapel i stället för att utelämna teckenförklaringen för dessa lager.

Användaren kan styra texten för minimi- och maximietiketterna, färgfältets riktning och typsnittsinställningarna.

Uppdateringen ändrar också det interna API:et för vektorrenderare så att de kan skapa andra typer av noder i teckenförklaringen än `QgsSymbolLegendNodes`. Det ger möjlighet att utöka befintliga renderare framöver.

![](images/entries/06b024c9294de21d36cc6efb702c342106a6242d.webp)

Funktionen finansierades av Rubicon Concierge Real Estate Services

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Filter för "Show Broken Layers Only" i lagerträdet
När alternativet är markerat visas bara lager med trasiga datakällor i trädet.

Det gör det enkelt att hitta lager med trasiga datakällor som annars kan vara svåra att upptäcka i stora, komplexa projekt!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Bearbetning
### Funktion: Visa fler detaljer i historikdialogrutan
Bearbetningshistoriken visas nu som ett träd. När användaren klickar på en rotpost visas hela algoritmloggen och motsvarande Python- eller qgis_process-kommandon visas som underordnade poster.

Det ger mer användbar information när användaren bläddrar i historiken, samtidigt som all tidigare information finns kvar.

![](images/entries/34df4b46463545d3d9fc20168d386ffc04d9341d.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till alternativet \"Run Selected Steps\" i modelldesignern
En ny åtgärd låter användaren köra enbart de markerade stegen i en modell.

Utgångsläget hämtas från tidigare körningar i designern, så att resultaten från tidigare steg finns tillgängliga för de markerade stegen.

Det gör det möjligt att rätta delar av en stor modell utan att behöva köra hela modellen vid varje test. Det är särskilt<br />användbart när tidigare steg tar lång tid!

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till alternativet \"View Output Layers\" för modellens underalgoritmer
När en modell redigeras i designern finns ett nytt alternativ i snabbmenyn, \"View Output Layers\", för varje underordnat steg i modellen<br />som har körts. Alternativet lägger till stegets utdatalager som nya lager i det aktuella QGIS-projektet.

Åtgärden finns för alla underalgoritmer, även om deras utdata inte används som modellutdata. Den finns alltid efter en modellkörning, också om modellen misslyckas, exempelvis på grund av ett felaktigt konfigurerat senare steg.

Åtgärden underlättar felsökning. Om modellen misslyckas eller ger oväntade resultat kan användaren följa stegen och visa utdata från misstänkta steg utan att lägga till tillfälliga utdata och köra om modellen för testning.

En ny åtgärd, \"View Log\", visar också loggen för varje underalgoritm när algoritmdialogrutan har stängts.

![](images/entries/f4357f5df60617753cb9fc215f4cce96f34139b2.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Avståndströskel för ändpunkter i nätverksanalys
Nätverksanalysverktygen har fått en valfri parameter för ändpunkternas avståndströskel.

Ändpunkter fästs som standard ALLTID vid närmaste punkt i nätverkslagret, oavsett avståndet till nätverket. Det kan orsaka fel när punkter fästs vid en kant på godtyckligt avstånd.

Tröskelns beteende beror på algoritmen:
- Verktyget ”Service area (from layer)” har fått ett valfritt nytt utdata för objekt som inte kan ruttberäknas. Det innehåller objekt som ligger för långt från nätverket. Övriga objekt inom toleransavståndet hamnar i verktygets vanliga utdata.
- För ”Service area (from point)” uppstår ett fel om punkten ligger för långt från nätverket
- För ”Shortest path (point to point)” uppstår ett fel om antingen start- eller målpunkten ligger för långt från nätverket.
- För verktygen ”Shortest path (layer to point)” och ”Shortest path (point to layer)” gäller följande:
- Ett fel uppstår om **punkten** ligger för långt från nätverket.
- Ett nytt valfritt utdata för objekt som inte kan ruttberäknas har lagts till. Det innehåller objekt som ligger för långt från nätverket. Övriga objekt inom toleransavståndet hamnar i verktygets vanliga utdata.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för separata datum- och tidsredigerare
QGIS bearbetning stödde tidigare generering och bearbetning av datum- och tidsvärden som en gemensam datatyp. I denna utgåva kan datum och tid också definieras som separata datatyper.

Den här funktionen finansierades av Ifremer

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## Program- och projektalternativ
### Funktion: Alternativ för vertikalt KRS i projekt
I enlighet med [QEP \#267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267) har ett nytt alternativ för vertikalt KRS lagts till i projekten.

Om projektets KRS är sammansatt används dess vertikala komponent som projektets vertikala KRS. Annars används värdet som användaren uttryckligen anger.

Användaren kan ange vertikalt KRS på fliken Höjd i projektegenskaperna.

Om ett sammansatt KRS är aktivt för projektet härleds det vertikala KRS:et från detta. Om projektets KRS är tvådimensionellt eller horisontellt kan användaren själv ange ett vertikalt KRS.

Funktionen påverkar inte rendering eller objekthantering och är för närvarande enbart en metadataegenskap.

API:et för projektobjekt har också utökats med stöd för funktionen och innehåller nu metoderna:
- crs(): Den befintliga projektmetoden för angivet KRS
- verticalCrs(): En ny projektmetod för att hämta det vertikala referenssystemet
- [crs3D()](https://github.com/qgis/QGIS/pull/57107): En metod som uttryckligen hämtar ett sammansatt referenssystem, en kombination av crs och verticalCrs

![](images/entries/83cc370834aa045a61e3021da640753f406f4a23.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till höjdintervall i projektegenskaperna
Inställningen låter användaren ange projektets övre och nedre höjdgränser enligt [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201). Gränssnittet för höjdfiltrering motsvarar det som redan finns för projektets tidsintervall.

Intervallet kan anges på fliken Höjd i projektegenskaperna, som tidigare hette Terräng. Funktionen utökar också API:et för klassen QgsProjectElevationProperties.

![](images/entries/c9f0765306562047cdba7a675587d484d5a7ce51.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Sensorer
### Funktion: Stöd för objektexpansion
SensorThings-entiteter kan nu utökas med attribut från relaterade underordnade objekt. Då visas den relationella SensorThings-modellen som en traditionell platt tabell som passar för GIS.

När platsentiteter väljs kan användaren exempelvis expandera till ”Things &gt; Datastreams &gt; Observations”. Det ger flera överlagrade punktobjekt, ett per observation, med attribut från platsen, företeelsen, dataströmmen och observationen.

Funktionen bör kombineras med utbredning, objektgräns eller eget filter, eftersom begärandena annars kan bli mycket krävande för bakomliggande tjänst!

Ett alternativ begränsar antalet underordnade objekt som returneras vid expansion. Som standard returneras ett begränsat antal för att minska belastningen på tjänsterna. Användaren måste uttryckligen välja att hämta stora mängder objekt.

![](images/entries/457f84d686c8c91d0fc894920ab462511226c0d2.webp)

Funktionen finansierades av [BRGM](https://www.brgm.fr/en) och [Water4All Partnership](https://www.water4all-partnership.eu)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för SensorThings Multidatastreams
Stöd har lagts till för entitetstypen Multidatastream enligt tillägget ”MultiDatastream extension” i SensorThings version 1.1.

Specifikationen anger att MultiDatastreams har en valfri polygongeometri, men många servrar visar andra geometrityper eller returnerar fel när geometrierna läses. QGIS erbjuder därför nu även inläsning av MultiDatastreams som geometrilösa lager. Standardalternativet är fortfarande polygonlager. Det gör att fler slags anslutningar kan hanteras.

Funktionen finansierades av [BRGM](https://www.brgm.fr/en) och [Water4All Partnership](https://www.water4all-partnership.eu)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Avgränsare för dataramar i sensorer med seriell port
Ett nytt alternativ för avgränsning av dataramar har lagts till i konfigurationen för sensorer med seriell port.

Om flera dataramar finns i det senaste datablocket från den seriella porten returneras alla ramar. Användaren kan sedan dela upp sensorns senast returnerade datavärde i enskilda ramar med ett uttryck, exempelvis string\_to\_array.

![](images/entries/6cc5c72f2a9ff329f8a507e63e28d3771b26c0d3.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Lägg till en valfri gräns för antal objekt
Det går att ange ett högsta antal objekt att begära från tjänsten så att den inte överbelastas av alltför många begäranden

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för delmängdssträngar för SensorThings
Det gör det möjligt att ange egna filter för lagret med SensorThings filtersyntax.

Ett särskilt gränssnitt för lagerfilter i SensorThings gör det lättare att skapa giltiga filter med SensorThings filterspråk.

Funktionen finansierades av [BRGM](https://www.brgm.fr/en) och [Water4All Partnership](https://www.water4all-partnership.eu)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Profilplottar
### Funktion: Lägg till tolerans för linjer och polygoner
Höjdprofilverktyget har förbättrats med stöd för tolerans för linjer och polygoner i 2D och 3D. Det visas här med borrhål från [insticksmodulen OpenLog](https://plugins.qgis.org/plugins/openlog/).

Utan toleransstöd visas hela linjen eller polygonen i höjdprofildiagrammet så snart den skär profilkurvan. Med användardefinierad tolerans återges bara de skärande delar av objektet som ligger inom det angivna området.

![](images/entries/25b1f63397246b4195891a08956b38239e78df07.gif)

Funktionen finansierades av CEA/DAM François Renard

Funktionen utvecklades av [Benoit D.-M. – Oslandia](https://github.com/benoitdm-oslandia)
## Dataleverantörer
### Funktion: Filtrera SensorThings-lager efter utbredning
Användaren kan ange en utbredningsgräns för lagret så att endast objekt inom utbredningen läses in.

Utbredningen kan anges i datakällhanteraren innan lagret läggs till eller ändras på källfliken i lageregenskaperna.

Funktionen finansierades av [BRGM](https://www.brgm.fr/en) och [Water4All Partnership](https://www.water4all-partnership.eu)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för webbproxy-prefix i ArcGIS-URL:er
Dialogrutorna för ArcGIS-inställningar har fått ett prefixfält där användaren kan ange URL-prefixet för en webbproxy som används för åtkomst till ArcGIS-tjänster. Prefixet läggs först i alla begäranden.

![](images/entries/671e0f4b015b4a575c6bb1255317f0af56a6c056.webp)

Funktionen utvecklades av [Vytax](https://github.com/Vytax)
### Funktion: Snabb uppskattning av utbredning vid SAP HANA-anslutningar
Med den nya anslutningsinställningen ”use estimated metadata” kan lagrade metadata om utbredning användas. Det ger förberäknad utbredning och betydligt snabbare anslutning för stora tabeller.

Dyra aggregeringsfunktioner undviks när utbredningen beräknas på nytt, men utbredningsinformationen för HANA-tabeller finns först efter en deltasammanslagning. Som standard används den vanliga metoden med aggregeringsfunktioner om informationen saknas eller ännu inte har beräknats.

![](images/entries/cf6ffc5f71ca8d57e9f3f717bf3e960c5afb51e4.webp)

Funktionen utvecklades av [Johannes Quast](https://github.com/jatsqi)
## QGIS Server
### Funktion: Standardgräns för GetFeatureInfo-resultat
En ny inställning låter användaren ange ett standardvärde för FEATURE\_COUNT för varje WMS-anslutning. Det fördefinierade värdet är 10.

Standardvärdet fungerar också när WMS-lager läggs till från webbläsaren och kan åsidosättas per lager när det läggs till från datakällhanteraren.

Arbetssättet vid tillägg från datakällhanteraren är oförändrat. Värdet 10 gäller om det inte uttryckligen ändras i anslutningsinställningarna.

![](images/entries/aa3907488d32cf1e90bb04115dfacffb5cdfee21.webp)

Funktionen finansierades av [QGIS användargrupp i Tyskland (QGIS Anwendergruppe Deutschland e.V.)](https://qgis.de/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Lägg till KRS-information i WMS GetFeatureInfo-utdata när KRS skiljer sig från WGS84
GeoJSON kräver uttryckligen OGC:CRS84. Om en GetFeatureInfo-begäran till QGIS Server WMS uttryckligen anger ett annat KRS än WGS84 innehåller utdata nu KRS-definitionen. Det är förenligt med det äldre [GeoJSON-formatet](http://wiki.geojson.org/GeoJSON_draft_version_6#Specification), som stödde flera koordinatreferenssystem.

Funktionen finansierades av Eurométropole de Strasbourg

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Programmerbarhet
### Funktion: Ersätt och ersätt alla i QgsCodeEditorWidget
Den nya ersättningsfunktionen kan ersätta matchande text. När sökning med reguljära uttryck är aktiverad kan fångade grupper användas i ersättningssträngen via gruppens nummer, exempelvis `\1`.

Dessutom har skriptredigeraren för bearbetning anpassats för att använda klassen `QgsCodeEditorWidget` och dess funktioner.

![](images/entries/286b7da77b39735f963327f8c0c373a4530023fc.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Registrera egna höjdprofilkällor
En ny klass, `QgsProfileSourceRegistry`, låter utvecklare av både kärnan och insticksmoduler registrera andra profilkällor än kartlager, exempelvis källor baserade på profiltjänster på webben.

Dessa egna källor kan skapa höjdprofiler som visas i den huvudsakliga dockningspanelen för höjdprofiler och som layoutobjekt.

Insticksmoduler bör skapa en underklass till `QgsAbstractPluginSource` och skicka den till registret via `registerProfileSource()`. Registrerade källor bör på motsvarande sätt avregistreras med `unregisterProfileSource()`, troligen i metoden `unload()`.

Precis som andra QGIS-register nås registret för profilkällor från objektet `QgsApplication`: `QgsApplication.profileSourceRegistry()`.

![Exempel på egen profilkälla](images/entries/custom_profile_source.webp)

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://www.qgis.ch/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| QGIS kan inte läsa in objektklasser från en .gdb med 64-bitars ObjectID | [#57471](https://github.com/qgis/QGIS/issues/57471) | Troligen inget fel längre med GDAL 3.9 |  |
| QGIS kraschar vid export av data från en WFS-tjänst till en DXF-fil | [#57139](https://github.com/qgis/QGIS/issues/57139) | Kan inte återskapa felet |  |
| Problem med WFS-anslutningar efter uppdatering från LTR 3.28.2 till LTR 3.34.4 | [#56931](https://github.com/qgis/QGIS/issues/56931) | Inget QGIS-fel |  |
| [GML] asGml3() skapar ogiltig GML för CurvePolygon | [#57355](https://github.com/qgis/QGIS/issues/57355) | [PR #57476](https://github.com/qgis/QGIS/pull/57476) | [PR #57485](https://github.com/qgis/QGIS/pull/57485) |
| GDAL-leverantören för bearbetning: Varningen ”FutureWarning: Neither ogr.UseExceptions() nor ogr.DontUseExceptions() has been explicitly called” | [#57344](https://github.com/qgis/QGIS/issues/57344) | [PR #57477](https://github.com/qgis/QGIS/pull/57477) | Inte lämpligt |
| QGIS kan inte skapa standardenliga GeoPackage-filer med UTC-tidsstämplar med ”Z” | [#57262](https://github.com/qgis/QGIS/issues/57262) | [PR #57483](https://github.com/qgis/QGIS/pull/57483) | [PR #57548](https://github.com/qgis/QGIS/pull/57548) |
| QGIS kan inte läsa in objektklasser från en .gdb med 64-bitars ObjectID | [#57471](https://github.com/qgis/QGIS/issues/57471) | [GDAL PR 9980](https://github.com/OSGeo/gdal/pull/9980) | Ej tillämpligt |
| [OAPIF] Serverdefinierade fält hämtas inte när ett nytt objekt skapas | [#57486](https://github.com/qgis/QGIS/issues/57486) | [PR #57547](https://github.com/qgis/QGIS/pull/57547) | [PR #57549](https://github.com/qgis/QGIS/pull/57549) |
| QGIS 3.28.15: Polygonobjekt från ArcGIS GDB blir tabeller efter redigering i QGIS | [#57536](https://github.com/qgis/QGIS/issues/57536) | [GDAL PR 10008](https://github.com/OSGeo/gdal/pull/10008) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Alessandro Pasotti (itOpen / qcooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problem med QGIS Server GetFeatureInfo för WMTS-lager | [#57441](https://github.com/qgis/QGIS/issues/57441) | [PR #57491](https://github.com/qgis/QGIS/pull/57491) | i kö |
| Det går inte att ansluta till SQL Server i QGIS 3.34.3 | [#56136](https://github.com/qgis/QGIS/issues/56136) | Kan inte återskapa felet |  |
| Ballongannoteringar behåller inte textformateringen | [#57423](https://github.com/qgis/QGIS/issues/57423) | Kan inte återskapa felet |  |
| Generera XYZ-kakel återger inte etiketter från ArcGIS Vector Tile Service-lager | [#57443](https://github.com/qgis/QGIS/issues/57443) | [PR #57517](https://github.com/qgis/QGIS/pull/57517) | i kö |
| Ett blanksteg efter värdnamnet i SQL Server ger inkonsekventa fel | [#57358](https://github.com/qgis/QGIS/issues/57358) | [PR #57518](https://github.com/qgis/QGIS/pull/57518) | i kö |
| GDAL/OGR-algoritmer för bearbetning kan utan varning ge felaktiga resultat om indata är ett vektorlager i minnet med en "fid"-kolumn | [#57343](https://github.com/qgis/QGIS/issues/57343) | [PR #57522](https://github.com/qgis/QGIS/pull/57522) | i kö |
| Sortering av attributtabellens rader fungerar inte | [#57338](https://github.com/qgis/QGIS/issues/57338) | [PR #57624](https://github.com/qgis/QGIS/pull/57624) | i kö |
| Det går inte att redigera element i utskriftslayouten efter att ett element låsts | [#57331](https://github.com/qgis/QGIS/issues/57331) | [PR #57543](https://github.com/qgis/QGIS/pull/57543) | i kö |
| QGIS 3.34 LTR läser inte in REST-tjänster med hänvisningsinformation | [#57288](https://github.com/qgis/QGIS/issues/57288) | Kan inte återskapa felet (på master) |  |
| En ny PostGIS/PostgreSQL-anslutning sparar INTE användarnamn och lösenord när det begärs | [#57284](https://github.com/qgis/QGIS/issues/57284) | [PR #57544](https://github.com/qgis/QGIS/pull/57544) |  |
| QGIS låser sig när typsnittsstorleken för etiketter sätts till mindre än 0,3 med meter som enhet | [#57336](https://github.com/qgis/QGIS/issues/57336) | [PR #57560](https://github.com/qgis/QGIS/pull/57560) |  |
| Server: OAPIF/WFS3-tjänstens samlings-ID stämmer inte | [#57556](https://github.com/qgis/QGIS/issues/57556) | [PR #57561](https://github.com/qgis/QGIS/pull/57561) | i kö |
| [Layouthanteraren] Uttrycksfunktionen wordwrap fungerar inte om teckenförklaringsobjektet är dolt | [#57589](https://github.com/qgis/QGIS/issues/57589) | Kan inte återskapa felet (på master) – stängt av rapportören |  |
| [UX][Layouter] Rätta mutext för teckenförklaringsobjektets stil | inte rapporterat | [PR #57605](https://github.com/qgis/QGIS/pull/57605) | Ej tillämpligt |
| Uttryckets utdata visas inte förrän attributtabellen öppnas (PostGIS-lager) | [#57578](https://github.com/qgis/QGIS/issues/57578) | Kan inte återskapa felet (på master och 3.36) |  |
| QGIS Server placerar kartobjekten fel i utdata när det finns fler än en karta | [#57631](https://github.com/qgis/QGIS/issues/57631) | Inget fel |  |
| Det markerade objektet är fortfarande markerat som ”dirty” efter att det sparats i attributtabellens formulärvy | [#57644](https://github.com/qgis/QGIS/issues/57644) | [PR #57674](https://github.com/qgis/QGIS/pull/57674) |  |
| JSON-sträng läses inte från GPKG | [#57673](https://github.com/qgis/QGIS/issues/57673) | [PR #57707](https://github.com/qgis/QGIS/pull/57707) | Ej tillämpligt |
| Värdekartor ignorerar fältlängden | [#57634](https://github.com/qgis/QGIS/issues/57634) | [PR #57690](https://github.com/qgis/QGIS/pull/57690) |  |
| Identifieringsresultaten för rastervärden använder fel decimaltecken | [#57765](https://github.com/qgis/QGIS/issues/57765) | [PR #57769](https://github.com/qgis/QGIS/pull/57769) | i kö |
| Problem med listrutan för värderelationer – valet återgår till standardvärdet när ett undertypsalternativ väljs | [#57808](https://github.com/qgis/QGIS/issues/57808) | Kan inte återskapa felet (inväntar återkoppling) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av David Signer (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdswidgeten visas felaktigt | [#33464](https://github.com/qgis/QGIS/issues/33464), [#57398](https://github.com/qgis/QGIS/issues/57398), [#56966](https://github.com/qgis/QGIS/issues/56966) | [PR #57475](https://github.com/qgis/QGIS/pull/57475) | Inte lämpligt |
| De anpassade egenskaperna variableNames och variableValues rensas när lagret har fler än en anpassad variabel | [#57334](https://github.com/qgis/QGIS/issues/57334) | [PR #57490](https://github.com/qgis/QGIS/pull/57490) | Inte lämpligt |
| Standardvärden som beror på andra fält tillämpas inte korrekt när fältet saknas i ett formulär skapat med dra och släpp-redigeraren | [#57411](https://github.com/qgis/QGIS/issues/57411) | [PR #57527](https://github.com/qgis/QGIS/pull/57527) | Inte lämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [David Signer (OPENGIS)](https://www.opengis.ch/)
### Funktion: Felrättningar av Sandro Santilli (strk)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Förbättrad dokumentation i källkodsträdet | inte rapporterat | [PR #57594](https://github.com/qgis/QGIS/pull/57594) |  |
| QGIS databashanterare: Konvertering till gemener fungerar inte | [#52898](https://github.com/qgis/QGIS/issues/52898) | [PR #57645](https://github.com/qgis/QGIS/pull/57645) |  |
| Typen ”money” i PostgreSQL tolkas som en sträng | [#25529](https://github.com/qgis/QGIS/issues/25529) | [PR #57513](https://github.com/qgis/QGIS/pull/57513) |  |
| Rätta körning av containerbaserade tester med Podman | [#57724](https://github.com/qgis/QGIS/issues/57724) | [PR #57688](https://github.com/qgis/QGIS/pull/57688) |  |
| QGIS 3.34 kan inte identifiera PostgreSQL-relationer som bygger på sammansatta nycklar | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Rätta identifieringen av sammansatta PostgreSQL-nycklar | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Utbredningen för data från en GEOGRAPHY-kolumn i PostGIS kan inte ändras | [#30294](https://github.com/qgis/QGIS/issues/30294) | [PR #57514](https://github.com/qgis/QGIS/pull/57514) |  |
| Testet test_core_project misslyckas om TMPDIR är satt till något annat än /tmp | [#57610](https://github.com/qgis/QGIS/issues/57610) | [PR #57606](https://github.com/qgis/QGIS/pull/57606) |  |
| Tester skapar kataloger under ~/.local/share | [#50587](https://github.com/qgis/QGIS/issues/50587) |  |  |
| Katalogen /tmp fylls med tillfälliga QGIS-filer efter körning av ctest | [#48884](https://github.com/qgis/QGIS/issues/48884) |  |  |
| test_provider_postgresprovider: Testet TestPyQgsPostgresProvider.testExtent testar inte utbredning | [#57818](https://github.com/qgis/QGIS/issues/57818) | [PR #57829](https://github.com/qgis/QGIS/pull/57829) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Sandro Santilli (strk)](https://strk.kbt.io/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Undvik krasch i sammanfattningen när fellistan är tom | inte rapporterat | [PR #57658](https://github.com/qgis/QGIS/pull/57658) | [PR #57661](https://github.com/qgis/QGIS/pull/57661) |
| Maskeringssymbolen för det aktuella lagret visas inte i stilpanelen | [#57248](https://github.com/qgis/QGIS/issues/57248) | [PR #57679](https://github.com/qgis/QGIS/pull/57679) | [PR #57783](https://github.com/qgis/QGIS/pull/57783) |
| Maskering med markörlinje fungerar inte vid layoututskrift eller PDF-export | [#57564](https://github.com/qgis/QGIS/issues/57564) | [PR #57694](https://github.com/qgis/QGIS/pull/57694) |  |
| QGIS kraschar vid digitalisering av linjer | [#57617](https://github.com/qgis/QGIS/issues/57617) | Kan inte återskapa felet |  |
| Krasch när topologikontrollen körs för att validera korrigerande redigeringar. | [#53425](https://github.com/qgis/QGIS/issues/53425) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Topologikontrollen kraschar | [#57627](https://github.com/qgis/QGIS/issues/57627) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Kompilering med Qt 6 i Debian sid misslyckas när SIP-bindningarna för Python byggs | [#57760](https://github.com/qgis/QGIS/issues/57760) | Fel uppströms, inväntar svar från PyQt/sips e-postlista |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Verktyget för att kopiera och klistra in objekt sätter heltals- och decimaltalsfält i målobjektet till 0 när källfälten är NULL | [#57710](https://github.com/qgis/QGIS/issues/57710) | [PR #57851](https://github.com/qgis/QGIS/pull/57851) | [PR #57855](https://github.com/qgis/QGIS/pull/57855) |
| Export av PostgreSQL-lager med flera geometrikolumner misslyckas | [#57757](https://github.com/qgis/QGIS/issues/57757) | Inget fel |  |
| Georefereringsverktyget: Standardnamnet vid export innehåller en fransk accent (_modifié) | [#55389](https://github.com/qgis/QGIS/issues/55389) | [Transifex](https://app.transifex.com/qgis/QGIS/translate/#fr/$/412589941?q=text%3A_modified) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| qgsabstractmaterialsettings: Hantera markering i addParametersToEffect | inte rapporterat | [PR #57803](https://github.com/qgis/QGIS/pull/57803) | Har inte bakåtporterats |
| qgs3daxis: Rätta valet av kubsida | inte rapporterat | [PR #57848](https://github.com/qgis/QGIS/pull/57848) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Rätta fel som rör vektorexporter med selektiv maskering | [#50734](https://github.com/qgis/QGIS/issues/50734) | [PR #57843](https://github.com/qgis/QGIS/pull/57843) | För ingripande |
| Rätta fel som rör vektorexporter med selektiv maskering | [#54788](https://github.com/qgis/QGIS/issues/54788) | [PR #57703](https://github.com/qgis/QGIS/pull/57703) | För ingripande |
| Rätta fel som rör vektorexporter med selektiv maskering | [PR #57623](https://github.com/qgis/QGIS/pull/57623) | För ingripande |  |
| Rätta fel som rör vektorexporter med selektiv maskering | [PR #57498](https://github.com/qgis/QGIS/pull/57498) | För ingripande |  |
| Escape ska rensa aktuella identifieringsresultat | [#47984](https://github.com/qgis/QGIS/issues/47984) | [PR #57774](https://github.com/qgis/QGIS/pull/57774) | Ej tillämpligt |
| Rätta felet att vissa GRASS-vektorer visas som dataset | inte rapporterat | [PR #57780](https://github.com/qgis/QGIS/pull/57780) | [PR #57786](https://github.com/qgis/QGIS/pull/57786) |
| Försök inte läsa in utbredningssträngar som lager | [#57758](https://github.com/qgis/QGIS/issues/57758) | [PR #57772](https://github.com/qgis/QGIS/pull/57772) | [PR #57787](https://github.com/qgis/QGIS/pull/57787) |
| Begränsa klassificeringen med fast intervall till högst 999 klasser | [PR #50290](https://github.com/qgis/QGIS/pull/50290) | [PR #57722](https://github.com/qgis/QGIS/pull/57722) | Inte lämpligt |
| Försök inte ansluta widgeten till vektorkakellager som är null | inte rapporterat | [PR #57721](https://github.com/qgis/QGIS/pull/57721) | Ej tillämpligt |
| Visa inte den ogiltiga varningen ”Style not found in database” när vektorkakellager läggs till | inte rapporterat | [PR #57714](https://github.com/qgis/QGIS/pull/57714) | Inte lämpligt |
| Ersätt bearbetningens standardinställning för filändelse med en strängbaserad inställning | [#57676](https://github.com/qgis/QGIS/issues/57676) | [PR #57702](https://github.com/qgis/QGIS/pull/57702) | Inte lämpligt |
| Rätta felaktiga försök att läsa in modellutdata i projekt | [#57698](https://github.com/qgis/QGIS/issues/57698) | [PR #57701](https://github.com/qgis/QGIS/pull/57701) | [PR #57715](https://github.com/qgis/QGIS/pull/57715) |
| Rätta felet att dialogrutan för att lägga till objekt inte återställer sin position när den visas modalt | inte rapporterat | [PR #57686](https://github.com/qgis/QGIS/pull/57686) | [PR #57700](https://github.com/qgis/QGIS/pull/57700) |
| Rätta åtgärden ”open in external editor” i Python-skriptredigeraren | inte rapporterat | [PR #57682](https://github.com/qgis/QGIS/pull/57682) | Inte lämpligt |
| Rätta trasigt stöd för förhämtning för rasterlager | inte rapporterat | [PR #57663](https://github.com/qgis/QGIS/pull/57663) | [PR #57667](https://github.com/qgis/QGIS/pull/57667) |
| Lägg till fälttypsinformation som saknas, exempelvis i verktygstipsen för de vågräta rubrikerna i attributtabellen | inte rapporterat | [PR #57621](https://github.com/qgis/QGIS/pull/57621) | Inte lämpligt |
| Försök inte rita på en indexerad bild | inte rapporterat | [PR #57601](https://github.com/qgis/QGIS/pull/57601) |  |
| Begränsa värden för set_color_part så att Qt-varningar undviks när värden utanför intervallet anges | inte rapporterat | [PR #57600](https://github.com/qgis/QGIS/pull/57600) |  |
| Lägg till några tester för textrendering med RTL-markörer | [PR #57586](https://github.com/qgis/QGIS/pull/57586) |  |  |
| Rätta rotationsbaserad orientering när HTML-etiketter är aktiverade | inte rapporterat | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | För ingripande |
| Rätta att datadefinierad typsnittsstorlek ignoreras när HTML-etiketter används | inte rapporterat | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | För ingripande |
| Sätt inte @value till radhöjden när justering av flera rader utvärderas | inte rapporterat | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | För ingripande |
| Försök inte läsa in KRS-strängar som kartlager | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57508](https://github.com/qgis/QGIS/pull/57508) | [PR #57541](https://github.com/qgis/QGIS/pull/57541) |
| Försök inte läsa in KRS-strängar som kartlager | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57576](https://github.com/qgis/QGIS/pull/57576) | [PR #57579](https://github.com/qgis/QGIS/pull/57579) |
| Rätta linjeförlängningsverktyget när lagrets KRS skiljer sig från kartans | [#49267](https://github.com/qgis/QGIS/issues/49267) | [PR #57575](https://github.com/qgis/QGIS/pull/57575) |  |
| Rätta felaktiga buffertar som ritas för HTML-etikettobjekt | inte rapporterat | [PR #57551](https://github.com/qgis/QGIS/pull/57551) | [PR #57571](https://github.com/qgis/QGIS/pull/57571) |
| Rätta att etikettmaskernas storlekar återställs till 0 | inte rapporterat | [PR #57555](https://github.com/qgis/QGIS/pull/57555) | [PR #57569](https://github.com/qgis/QGIS/pull/57569) |
| Rätta tabbstopp i teckenförklaringens text | [#56981](https://github.com/qgis/QGIS/issues/56981) | [PR #57554](https://github.com/qgis/QGIS/pull/57554) | Ej tillämpligt |
| Rätta att färger för nya diagramkategorier inte väljs slumpmässigt | [#56862](https://github.com/qgis/QGIS/issues/56862) | [PR #57532](https://github.com/qgis/QGIS/pull/57532) | [PR #57539](https://github.com/qgis/QGIS/pull/57539) |
| Gör listrutornas ikoner för pensel- och linjestilar synliga i mörka teman | inte rapporterat | [PR #57506](https://github.com/qgis/QGIS/pull/57506) | [PR #57510](https://github.com/qgis/QGIS/pull/57510) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
