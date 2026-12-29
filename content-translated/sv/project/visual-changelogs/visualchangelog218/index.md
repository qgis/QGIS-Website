---
HasBanner: false
draft: false
releaseDate: '2016-10-21'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.18
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.18{#changelog218 }
![bild1](images/projects/ac3b0a08203e87505a823b0d8a0895d44489f916.png)

Utgivningsdatum: 2016-10-21

Detta är den sista utgåvan i 2.x-serien. Den aktuella långtidsutgåvan (LTR) är fortfarande version 2.14.x. Den här utgåvan innehåller stegvisa förbättringar jämfört med föregående utgåva. Merparten av arbetet är nu inriktat på utvecklingen av QGIS 3.0, vår nästa generations utgåva som planeras till slutet av första kvartalet 2017.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete eller finansierar andra som gör det. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

QGIS får stöd av givare och sponsorer. En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell projektsponsor kan du besöka vår [sponsringssida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsringen hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning. Nedan finns en fullständig lista över aktuella sponsorer. Ett varmt tack till alla våra sponsorer!

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Sponsorer för QGIS version 2.18.0
Varje år får vi också stöd från organisationer som uppskattar vårt arbete och vill underlätta projektets fortsatta utveckling. Nedan listar vi dessa sponsorer och tackar dem för deras stöd!

{{<fund type="changelog" relativeImgPath=true >}}
## Allmänt
### Funktion: Automatiska länkar i identifieringsresultat
Alla `http`- och `mailto`-länkar i attributvärden omvandlas nu automatiskt till klickbara länkar i panelen med identifieringsresultat.

![bild58](images/entries/eab95eb0acb92a68edeee71a13ea23d77b88d307.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Sandro Mani (Sourcepole)](https://sourcepole.ch/)
### Funktion: Använd mushjulet över färgdialogens reglage
I QGIS 2.18 kan du nu använda mushjulet över valfritt reglage i dialogrutan för färgval för att öka eller minska värdet i små steg. Det är ett smidigt kortkommando för mindre justeringar av färgkomponenterna.

![bild59](images/entries/ab472e2c8270ba64bee64bbbf8c9f5104edc79de.gif)

Funktionen finansierades av [Nyall Dawson (North Road)](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Lägg till egna färgscheman i färgknappens rullgardinsmeny
I QGIS 2.18 kan användare välja om ett eget färgschema ska visas i färgknapparnas rullgardinsmenyer. Inställningen finns på fliken Listor i dialogrutan för färgval. Lägg till ett nytt färgschema och markera sedan det nya alternativet \"Visa i knappar\" i schemats meny. Det är ett smidigt sätt att göra vanliga färgpaletter direkt tillgängliga via färgmenyn.

![bild60](images/entries/9453954d199c4950d7aecf153b6d5e53f820ff19.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Symbolik
### Funktion: Färgväljaren finns nu i panelen för lagerstilar
När du klickar på en färgknapp i panelen för lagerstil i QGIS 2.18 öppnas färgväljaren i själva panelen. Det gör att du kan ändra färger interaktivt och direkt förhandsvisa resultatet.

![bild42](images/entries/3af7533f5148810d0c26a221d7acdccaf1d7a835.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Etikettering
### Funktion: Stöd för ersättningslistor för etiketter
Gör det möjligt att ange en lista med textersättningar för etiketterna, till exempel för att förkorta gatuslag.

Du kan exportera och importera listor med ersättningar för att lättare återanvända och dela dem.

![bild43](images/entries/a73aec5fad4c5e39800e462bbac6dd2597f98cba.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrad algoritm för placering av linjeetiketter
Läget för parallell etikettering av linjelager har förbättrats avsevärt med en ny algoritm som undviker att placera etiketter över taggiga delar av objektens geometrier.

![bild44](images/entries/5b77d12263e0dabfb0649f27d92188613796f409.png.400x300_q85_crop.webp)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Etikettera polygoner med böjda etiketter längs omkretsen
Det här lägger till ett nytt sätt att etiketterera polygoner med böjda etiketter längs polygonens omkrets.

![bild45](images/entries/c7a28cf09a0f1646210faaae85a56c2209ee15e9.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Rendering
### Funktion: Förhandsvisning av rasterrutor (WMTS- och XYZ-lager)
I tidigare versioner av QGIS behövde användarna vänta tills alla kartplattor för ett lager hade hämtats innan kartan kunde visas. Nu visas plattorna i kartvyn så snart de hämtas, vilket förkortar väntetiden innan något visas. Tidigare hämtade plattor med lägre eller högre upplösning kan dessutom användas för förhandsvisning i områden där plattorna med rätt upplösning ännu inte har hämtats.

![bild46](images/entries/007bf6d09a1f67e0c0c4ee71d48081185c0c5c84.gif)

Funktionen finansierades av [Land Information New Zealand](http://www.linz.govt.nz/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
### Funktion: Avbrytbar rendering av raster (WMS-, WMTS-, WCS- och XYZ-lager)
Den här förbättringen gör det enklare att arbeta med rasterlager från fjärrservrar. Tidigare behövde man vänta tills hämtningen var klar innan man kunde zooma eller flytta kartan igen, eftersom gränssnittet var låst under tiden. Nu kan renderingen av rasterlager avbrytas när som helst.

Funktionen finansierades av [Land Information New Zealand](http://www.linz.govt.nz/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## Datahantering
### Funktion: Lägg till en flagga för att bara kopiera markerade objekt
Insticksmodulen för offlineredigering följer med QGIS och låter dig hämta en fjärrdatamängd för offlinearbete, till exempel från en databas, redigera den i fält och sedan synkronisera den när du är tillbaka på kontoret. Nu går det även att arbeta offline med bara en delmängd av stora lager.

![bild47](images/entries/ec977674f356d5376d19be49534818a4cc830c64.png.400x300_q85_crop.webp)

Funktionen finansierades av DB Fahrwegdienste GmbH

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
## Formulär och komponenter
### Funktion: Styr etiketter för enskilda redigeringswidgetar
Det går att styra etiketterna för enskilda redigeringskomponenter i ett formulär. I redigeraren för dra och släpp kan du dubbelklicka på ett objekt för att ange om dess etikett ska visas.

Du kan dessutom ställa in om knapparna för att länka och avlänka ska visas i komponenten för relationsreferenser. Det är användbart att dölja dem i 1:n-relationer där ett underordnat objekt inte kan finnas utan sitt överordnade objekt.

![bild48](images/entries/6d827c6b286f137ec9de1d97a15c745764494d0a.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, GIS-Fachstelle](http://geo.zg.ch/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funktion: Villkorsstyrd visning av flikar och grupprutor
Ett nytt konfigurationsalternativ gör att flikar och grupprutor i dra-och-släpp-formulär kan visas eller döljas beroende på villkor.

Dubbelklicka i redigerarens träd i fältkonfigurationen för att göra inställningen.

Du kan ange ett uttryck som styr synligheten. Uttrycket utvärderas på nytt varje gång värden i formuläret ändras och fliken eller grupprutan visas eller döljs därefter.

![bild49](images/entries/8adda1d639ba9b46b15f8a70b38c6cfd407d2515.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funktion: Standardvärden för fält på klientsidan
För ett fält i ett vektorlager kan du ange ett uttryck som beräknar fältets standardvärde. Uttrycken kan använda de egenskaper hos objektet som finns när uttrycket anropas, till exempel digitaliserade geometrier. Du kan också använda uttrycksvariabler i standardvärdesuttrycken, vilket gör det enkelt att till exempel infoga användarens namn, aktuellt datum och klockslag eller projektets sökväg.

![bild50](images/entries/49a9d8a5c38f04d96cf37ad190a97dd4dc4b5025.png.400x300_q85_crop.webp)

Funktionen finansierades av DB Fahrwegdienste GmbH

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Kartlayout
### Funktion: Pilar som visar geografisk nord
QGIS 2.18 har stöd för att rikta norrpilar i kartutläggaren mot geografisk nord. Tidigare riktades alla pilar mot kartnorr, vilket är olämpligt för polarområden och projektioner där norr inte ligger uppåt, som vissa sydafrikanska projektionssystem. Nu kan du välja kartnorr eller geografisk nord. Du kan också ange en valfri avvikelsevinkel för meridiankonvergens så att pilarna pekar mot magnetisk nord!

![bild51](images/entries/b36b83066c2361e4a9647ee830b55b01a04ce4c5.png.400x300_q85_crop.webp)

Funktionen finansierades av [Norska polarinstitutets projekt Quantarctica](http://quantarctica.npolar.no)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Bearbetning
### Funktion: Algoritm för punkt på yta
Den nya algoritmen liknar algoritmen för centroider, men en centroid kan hamna utanför sitt objekt. Algoritmen \"Punkt på yta\" garanterar att punkten hamnar inuti motsvarande polygonobjekt eller på motsvarande linjeobjekt för linjelager.

![bild52](images/entries/133a854441e2ade7bec91a48e9a1f1d4b1d012ac.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Upplösningsalgoritmen stöder flera fält
Algoritmen Lös upp kan nu lösa upp objekt utifrån värden i flera fält. I tidigare QGIS-versioner kunde den bara gruppera objekt efter värdet i ett enda fält.

![bild53](images/entries/a75b372f431c98592bdaccbc0bf4e90654969fa2.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Optimerad klippningsalgoritm
Bearbetningsalgoritmen för klippning har optimerats för vanliga användningsfall, vilket ger avsevärt snabbare klippning. Till exempel:

**Klippning av ett väglager med en miljon linjer mot 2 polygoner**

| **Tidigare versioner:** 5 min 30 sek | **QGIS 2.18:** 10 sek

**Klippning av ett adresslager med 5 miljoner punkter mot 2 polygoner**

| **Tidigare versioner:** 50 minuter | **QGIS 2.18:** 30 sekunder

![bild54](images/entries/f975cb641b319e952264dc1e706deafdfd2b7496.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Algoritm för begränsningsrutor
Den nya algoritmen beräknar begränsningsrutan (höljet) för varje objekt i indatalagret.

![bild55](images/entries/398557f0cfe897a227fea70ceef700f9ab048e2d.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Algoritm för att sammanfoga sammanhängande linjer
Algoritmen sammanfogar alla sammanhängande delar av MultiLineString-geometrier till enskilda LineString-geometrier. Om några delar av indatans MultiLineString-geometrier inte hänger samman blir resultatet en MultiLineString som innehåller både de linjer som kunde sammanfogas och de delar som inte hänger samman.

![bild56](images/entries/7ebf10a71a1c3f28d48a2c19f7ad1f08ca75bf80.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Algoritm för geometrigränser
Den nya algoritmen returnerar slutningen av indatageometrierna i kombinatorisk mening, det vill säga geometrins topologiska gräns. En polygons gräns består till exempel av linjerna för varje ring i polygonen, medan en linjes gräns består av dess start- och slutpunkter. Algoritmen fungerar bara för polygon- och linjelager.

![bild57](images/entries/907b7b5c36af36547f10f33f65e9655a5cbe5a67.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Dataleverantörer
### Funktion: Inbyggt stöd för XYZ-rutlager
Rasterplattor i XYZ-format stöds nu direkt av WMS-datakällorna. Det gör att användare kan visa baskartor från andra källor utan tredjepartsinsticksmoduler som QuickMapServices eller OpenLayers.

För att lägga till anslutningar till XYZ-lager öppnar du panelen Bläddrare, letar upp posten \"Kartplatteserver (XYZ)\" och högerklickar på den för att välja \"Ny anslutning\". Du får ange en URL där `{x}`, `{y}` och `{z}` ersätts med kartplattornas faktiska nummer utifrån den aktuella kartvyn. För att lägga till OpenStreetMaps baskarta kan du till exempel använda denna URL: `http://c.tile.openstreetmap.org/{z}/{x}/{y}.png`

Datakällan stöder också kodning av XYZ-kartplattornas nummer till de \"quadkeys\" som Bing använder. Använd helt enkelt `{q}` i stället för `{x}`, `{y}` och `{z}` i URL:en.

![bild61](images/entries/f69a3601e9201e38f9a561d40807512035da2298.gif)

Funktionen finansierades av [Lutra Consulting](http://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## QGIS Server
### Funktion: Segmentera geometri i objektsvar på servern
Det behövs för geometrier som innehåller kurvor (CircularArc, CompoundCurve, CurvePolygon), eftersom webbklienten, till exempel QGIS Web Client, inte kan visa dessa geometrityper.

Funktionen kan aktiveras på fliken ”OWS-server” i dialogrutan ”Projektegenskaper”.

![bild62](images/entries/f4b9cf3ba10669b933eb3f3a5c401f675ad76533.png.400x300_q85_crop.webp)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Marco Hugentobler (Sourcepole)](http://www.sourcepole.ch/)
## Insticksmoduler
### Funktion: DB Manager: uppdatera SQL-lager
Med den här funktionen kan användaren uppdatera lagrets datakälla om den bygger på en SQL-fråga.

Funktionen finansierades av [Ifremer](http://wwz.ifremer.fr)

Funktionen utvecklades av [3Liz](http://3liz.com)
## Programmerbarhet
### Funktion: Gör GEOS linjära referensfunktion tillgänglig i QgsGeometry
En ny funktion, `QgsGeometry::lineLocatePoint()`, har lagts till för att hämta avståndet längs en linje till den punkt på linjen som ligger närmast en angiven punkt.

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Funktion: Nya PyQGIS-klasser i 2.18
### Nya kärnklasser
- [QgsAnnotation](https://qgis.org/api/classQgsAnnotation.html) – ett gränssnitt för annotationsobjekt som ritas ovanpå en karta
- [QgsFeedback](https://qgis.org/api/classQgsFeedback.html) – en basklass för återkopplingsobjekt som används för att avbryta arbete i en arbetstråd
- [QgsOptionalExpression](https://qgis.org/api/classQgsOptionalExpression.html) – ett uttryck med en extra aktiveringsflagga

### Nya gränssnittsklasser, återanvändbara widgetar
- [QgsExpressionLineEdit](https://qgis.org/api/classQgsExpressionLineEdit.html) – innehåller ett textfält för uttryck och en knapp för att öppna dialogrutan där uttryck skapas. Komponenten är avsedd för sammanhang där lagerfält saknas och utrymmet är begränsat.
- [QgsTabWidget](https://qgis.org/api/classQgsTabWidget.html) – liknar QTabWidget men har ytterligare metoder för att tillfälligt dölja och visa flikar

## Funktion: Nya uttrycksfunktioner
QGIS 2.18 lägger till flera nya uttrycksfunktioner, bland annat för interpolering av vinkel och avstånd.
- `line_merge`: sammanfogar en multilinjegometri till sammanhängande linjesträngar
- `boundary`: returnerar geometrins topologiska rand, för polygoner en multilinjegometri som representerar polygonens ringar
- `angle_at_vertex`: returnerar medelvinkeln (bisektrisens vinkel) för en geometri vid ett angivet hörnindex
- `distance_to_vertex`: returnerar avståndet längs geometrin till ett angivet hörnindex
- `line_interpolate_angle`: beräknar vinkeln längs geometrin vid angivet avstånd
- `line_interpolate_point`: returnerar en punkt på linjen vid angivet avstånd
- `line_locate_point`: returnerar avståndet längs linjen till den punkt på linjen som ligger närmast den angivna punkten

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)

{{<content-end >}}
