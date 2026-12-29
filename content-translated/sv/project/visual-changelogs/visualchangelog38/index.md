---
HasBanner: false
draft: false
releaseDate: '2019-06-21'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.8
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.8{#changelog38 }
![bild1](images/projects/403e44c7e958cff5d07a1eaf12af76ade88c564d.png)

Utgivningsdatum: 2019-06-21

QGIS 3.8 innehåller en omfattande lista med ändringar och många förbättringar av befintliga funktioner. Här försöker vi beskriva de viktigaste. Som alltid vill vi påminna om att QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom donationer, sponsring eller bidrag till koden, dokumentationen, webbplatsen och så vidare.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som bidrar med sin tid och sitt arbete eller finansierar andras insatser. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka qgis.org och hjälpa till!

QGIS får stöd av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista]({{< ref "/funding/donate/donors.md" >}}). Om du vill bli officiell stödmedlem kan du läsa mer på [sidan för stödmedlemmar]({{< ref "/funding/membership.md" >}}). Stödet till QGIS hjälper oss att finansiera våra utvecklarmöten som hålls var sjätte månad, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande stödmedlemmar. Ett stort tack till alla våra supportrar!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: Använd alltid kartesiska mätningar för avstånd och areor
I 3.8 lade vi till ett alternativ i mätverktyget som tvingar fram kartesiska mätningar av avstånd eller areor. Tidigare använde verktygen alltid ellipsoidiska eller geodetiska beräkningar, men ibland är det olämpligt och användaren behöver rent kartesiska beräkningar.

![bild2](images/entries/e912304d18194a43111a2f054b7f1dba931985d4.webp)

Funktionen finansierades av [Oslandia](https://oslandia.com)

Funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://oslandia.com)
## Användargränssnitt
### Funktion: Knappen Spara som mall
QGIS har länge haft stöd för projektmallar, men i 3.8 förbättrades stödet så att det blev enklare att skapa nya mallar. Nu kan du skapa en mall från det aktuella projektet genom att välja ”Spara till -> Mallar” på menyn ”Projekt”.

![bild3](images/entries/8a99e041656f5d3d1fa504636aa36b0046efe532.webp)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funktion: Förbättrat beteende för ”Zooma till ursprunglig upplösning”
Åtgärden ”Zooma till ursprunglig upplösning” fungerar nu korrekt även med plattindelade lager, exempelvis WMTS, XYZ och ArcGIS MapServer, genom att zooma till närmaste ursprungliga plattupplösning. Återgivningen har också justerats så att den blir pixelperfekt vid en ursprunglig plattupplösning. Resultatet blir: mycket skarpa kartor från plattindelade lager!

![bild4](images/entries/61f13b52d685dcd67c7c9cc8dbb6daa269ed096a.webp)
### Funktion: Dra och släpp lager till komponenter för kartlager
För att förenkla arbetet med stora QGIS-projekt går det nu att dra lager direkt från lagerträdet till alla komponenter där ett kartlager ska väljas, exempelvis i Processing-algoritmer. I komplexa projekt är det mycket enklare att hitta ett lager i lagerträdet och dra det än att välja det i kartlagerkomponentens platta kombinationsruta!

För bearbetningsalgoritmer går det dessutom att dra lager direkt från datapanelen till fälten för indatalager.

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Symbolik
### Funktion: Flerteckensträngar för teckenmarkörer
QGIS har länge kunnat återge punkter med teckenmarkörer från typsnitt. I 3.8 har stödet utökats så att även strängar med flera tecken kan återges! Gränssnittet för teckenmarkörer har också justerats och flera störande gränssnittsproblem från tidigare versioner har åtgärdats.

![bild5](images/entries/a0f55caed98366ae6eaa0e413d425259aa613b9b.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Avståndsfaktor för etiketter vid punktförskjutning
En av de nya symbolfunktionerna i 3.8 är en inställning för etikettavståndsfaktorn för markörer med punktförskjutning. Den gör det möjligt att placera etiketterna på ett avstånd som baseras på markörens faktiska diagonalmått i stället för ett fast avstånd.

![bild6](images/entries/7be374a464bde6d79745c1fedfc6075886f09b31.webp)

Funktionen utvecklades av henrik
### Funktion: Symboltypen tvärstreckslinje
QGIS är utvecklat för kartografi och vi vet att ni gillar att göra fina kartor! Därför har vi lagt till ett nytt linjesymbolalternativ för tvärstreckslinjer. Symboltypen motsvarar ArcGIS symbollager av typen Hash Line och ritar ett upprepat linjesegment längs objektet med en undersymbol för varje segment.

Alla alternativ för befintliga markörlinjer finns också för strecklinjer, exempelvis första och sista vertex, mittpunkter, regelbundna intervall och datadefinierade intervall. Streckens längd och vinkel kan också åsidosättas med datadefinierade värden som utvärderas för varje segment. Därmed kan längden och vinkeln variera längs ett enda objekt.

![bild7](images/entries/d540197d4a5088df43cac495dc1a88b931131cfe.webp)

Funktionen finansierades av en anonym givare

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Genomsnittliga linjevinklar för markör- och strecklinjesymbolik
I tidigare QGIS-versioner bestämdes symbolvinklarna när en markörlinje återgavs med intervall eller mittpunktsplacering av linjens exakta riktning vid symbolen. Det leder ofta till oönskade effekter där små ojämnheter eller hörn precis vid symbolen får markören att vinklas helt annorlunda än ögat förväntar sig.

I QGIS 3.8 beräknas markörvinkeln i stället som ett medelvärde av linjens riktning över ett angivet avstånd på vardera sidan om symbolen. Om avståndet exempelvis är 4 mm används punkter 2 mm från symbolplaceringen på vardera sidan för att beräkna vinkeln. Det jämnar ut eller tar bort små lokala avvikelser från linjens övergripande riktning och ger markör- och strecklinjer en jämnare orientering.

Som för andra symbolinställningar kan avståndet för vinkelutjämning anges i mm, pixlar, kartenheter och så vidare och styras med datadefinierade värden. För slutna ringar beaktas även utjämningen över start- och slutpunkten.

Alternativet är tillgängligt för både markörlinjesymboler och de nya strecklinjesymbolerna.

![bild8](images/entries/4101a09e0fa63aada9acce23092bb29e16db1114.webp)

Funktionen finansierades av en anonym givare

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förskjutningsinställningar för symbollager med punktmönsterfyllning
Som komplement till de nya symbolalternativen i 3.8 har symboltypen punktmönsterfyllning en ny inställning för att förskjuta markörerna i mönstret med ett förinställt eller datadefinierat värde. Det ger många stilalternativ som tidigare inte var möjliga och förbättrar kompatibiliteten med konverterade symbol- och lagerstilar från ArcGIS.

![bild9](images/entries/0cda10ddf2bac42e77b7cfc9ada813e4a26353a5.gif)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Oskärperadien för liveeffekter fungerar nu med hög pixeltäthet
QGIS 3.8 innehåller en efterlängtad rättning av oskärperadien, även kallad styrkan, för lagereffekter. Tidigare tog inställningarna inte hänsyn till kartans DPI, vilket gav felaktiga effekter vid export av kartdukar och layouter i hög upplösning. Detta har rättats i 3.8. Kartor som exporteras i hög upplösning motsvarar nu visningen på kartduken och resultatet är helt oberoende av upplösningen.

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
## Etikettering
### Funktion: Geometrigeneratorer för etikettering
En stor nyhet: Under utvecklarmötet i A Coruña passade Matthias Kuhn på att implementera stöd för geometrigeneratorer i etiketteringsmotorn, en ofta efterfrågad funktion.

Precis som för geometrigeneratorer för symboler kan etikettbanor och positioner nu beräknas med dynamiskt utvärderade geometriska uttryck. QGIS uttrycksmotor har omfattande stöd för geometribearbetning som kan användas för alla slags förbearbetningar av objektgeometrier innan de etiketteras. Vill du placera etiketter runt start- eller slutpunkten på linjer? Eller dynamiskt jämna ut och förenkla banan för etikettering av vattendrag utifrån aktuell kartskala? Det går också att buffra polygoner inåt med en procentandel av deras area och sedan placera etiketter längs den förminskade ytan. Allt detta är möjligt med geometrigeneratorer för etiketter!

![bild10](images/entries/abc08ecfe2a879424b3f8e96c26b0391e342090e.webp)

Funktionen finansierades av [QGIS user group switzerland](https://www.qgis.ch)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Kartverktygen för etiketter använder nu två klick
Precis som övriga digitaliserings- och kartverktyg i QGIS använder verktygen ”Flytta etikett” och ”Rotera etikett” nu standardbeteendet med ett vänsterklick för att starta redigeringen och ett för att avsluta den. Det ger ett enhetligt beteende!
## 3D-funktioner
### Funktion: Breda linjer och markering av polygonkanter
Liksom i de senaste QGIS-utgåvorna har vi i version 3.8 förbättrat möjligheterna till 3D-återgivning avsevärt. De nya funktionerna omfattar:
- Konfigurerbar linjebredd i skärmenheter för ”enkla” 3D-linjer, som tidigare alltid var en pixel breda
- Valfri markering av kanter på 3D-polygoner

![bild11](images/entries/6e77320c7766d11f25893f9c2de2e7de57eab488.webp)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Exportera 3D-animationer
En annan nyhet i QGIS 3.8 är möjligheten att exportera 3D-animationer! De exporteras som en serie PNG-, JPG- eller andra bilder som enkelt kan sammanfogas till AVI eller andra vanliga videoformat med externa verktyg.

![bild12](images/entries/f0d7bb5632bfaa9c9feafb12e7b258c312ba66a6.webp)

Funktionen finansierades av [Northumberland National Park Authority](https://www.northumberlandnationalpark.org.uk/)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Terräng från webbkällor
Med den nya funktionen i 3.8 kan du hämta terräng till dina 3D-scener direkt från webbkällor, exempelvis plattor på AWS. Du behöver inte längre leta upp och förbereda raster med höjdmodeller. Aktivera bara alternativet för att visa fina 3D-scener direkt!

Funktionen finansierades genom [gräsrotsfinansiering: More QGIS 3D](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Konfigurera kamerans synvinkel
I QGIS 3.8 går det att konfigurera synfältet för kameran som används för att återge 3D-scener.

![bild13](images/entries/13a7660953586fea69df8afea7f75dd5d457fce8.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
## Utskriftslayouter
### Funktion: Fördela avståndet mellan element jämnt
För att förenkla arbetet med utskriftslayouter i QGIS har vi lagt till verktyg som automatiskt placerar om elementen så att avstånden mellan dem blir lika stora vågrätt eller lodrätt. Det kompletterar de befintliga justeringsalternativen och ger utskriftslayoutens redigerare fler av de möjligheter som finns i särskilda layoutprogram!

Funktionen utvecklades av Matteo Nastasi
### Funktion: Skapa norrpil
Användarnas återkoppling visade att det tidigare sättet att skapa norrpilar i utskriftslayouter var för svårt. Därför har redigeraren fått en ny knapp för att skapa en norrpil direkt. Knappen lägger till ett bildelement, väljer en bild av en norrpil och länkar den till en karta. Resultatet blir detsamma, och ett uttryckligt element för norrpilar gör funktionen lättare att förstå för nya användare!

Även erfarna användare har nog nytta av det förbättrade arbetsflödet, där bildens rotation automatiskt länkas till en lämplig standardkarta. Om en karta är vald används den. Annars används det översta kartelementet under den nya norrpilen. Finns inget sådant används layoutens ”referenskarta” eller den största kartan.

![bild14](images/entries/7a0dd68c9a38f6e4b4f0177ae53978710df89ad5.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Uttryck
### Funktion: Stöd för sortering med order_by i uttrycksfunktioner för aggregering och sammanfogning
Vissa uttryck för aggregering och sammanfogning kräver resultat i en viss ordning. Nu går det att styra i vilken ordning objekten läggs till i aggregatet när uttrycket utvärderas.

Exempelvis ger `concatenate("Station",concatenator:=',', order_by:="Station")` en kommaseparerad lista med stationsnamnen i alfabetisk ordning i stället för i lagrets objektordning.

![bild15](images/entries/024918bb03f4620a2b5d32926322d0644c782bb8.webp)

Funktionen finansierades av [SMEC/SJ](https://www.smec.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förenklad variant av funktionen ”attribute”
Den befintliga funktionen ”attribute” har fått en andra variant. I tidigare QGIS-utgåvor behövde både målobjektet och attributnamnet anges. Den nya varianten använder automatiskt det aktuella objektet och kräver bara ett attributnamn.

T.ex.

Tidigare beteende:

`attribute($currentfeature, 'name' )` -\> returnerar värdet i attributet 'name' för det aktuella objektet

Förbättrat beteende:

`attribute( 'name' )` -\> returnerar värdet i attributet 'name' för det aktuella objektet

Det är helt enkelt en snabbare kortform!

![bild16](images/entries/13f09f754dea12a13b9d9aeb8606e86582e87e3f.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Hämta noder från slutet av geometrier
Funktionerna point_n(), angle_at_vertex() och distance_to_vertex() stöder nu negativa index. Det gör att noder kan hämtas räknat bakåt från geometrins slut.

![bild17](images/entries/6eac3dcc7d9053f16733306878fb0cebf993737a.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Nya uttrycksfunktioner
Som vanligt innehåller en ny QGIS-utgåva en mängd nya funktioner för QGIS uttrycksmotor. De ger större flexibilitet och fler möjligheter överallt där uttryck används i QGIS. Den här gången har vi lagt till funktioner som gör det mycket enkelt att arbeta med filnamn och sökvägar.

Nya uttrycksfunktioner utvecklade av Nyall Dawson från North Road:
- **base_file_name:** Returnerar filens basnamn utan katalog eller filändelse.
- **file_exists:** Returnerar true om en fil finns
- **file_name:** Returnerar filnamnet från en fullständig sökväg
- **file_path:** Returnerar katalogen eller sökvägen från en fullständig filsökväg
- **file_size:** Returnerar en fils storlek
- **file_suffix:** Returnerar en fils filändelse
- **is_directory:** Returnerar true om en sökväg avser en katalog
- **is_file:** Returnerar true om en sökväg avser en fil

Nya uttrycksfunktioner utvecklade av Mathieu Pellerin från iMHere Asia:
- **array_all:** Returnerar true om en array innehåller alla värden i en angiven array.
- **concatenate_unique:** Returnerar alla unika strängar från ett fält eller uttryck sammanfogade med en avgränsare.

![bild18](images/entries/e83795c8c525c092fa9b68172ecdf9f713e5f15a.webp)
### Funktion: Ny aggregeringsmetod, concatenate_unique
Vi har lagt till den nya funktionen `concatenate_unique()` i uttrycksmotorn och i Processing-algoritmen ”aggregate”. Den sammanfogar endast unika värden från en lista eller uppsättning objekt.

![bild19](images/entries/77c53d02f719feaf03e7e3d9cea8468645aa81e3.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
## Digitalisering
### Funktion: Flytande komponent för avancerad inmatning bredvid pekaren
För att förenkla användningen av verktygen för avancerad digitalisering går det nu att visa aktuella värden för avstånd, vinkel, x och y i ett flytande fönster bredvid muspekaren.

![bild20](images/entries/c0703ea4a49115bfb398d174aa727c7e0fc67240.gif)

Funktionen finansierades av [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Funktionen utvecklades av [Olivier Dalang och OPENGIS.ch](https://www.opengis.ch)
### Funktion: Lägg till flera vertex i följd vid ändpunkten
I QGIS 3.0 blev det möjligt att förlänga ett befintligt linjeobjekt genom att klicka på en ”+”-indikator i linjens början eller slut med nodverktyget. I version 3.8 har funktionen utökats så att flera noder kan läggas till med knappen ”+”.

![bild21](images/entries/a58caabea738a7e34529b9aeb2bb1d4cd307cf50.gif)

Funktionen finansierades av [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Funktionen utvecklades av [Olivier Dalang och OPENGIS.ch](https://www.opengis.ch)
### Funktion: Förbättringar i vertexredigeraren
I den här utgåvan har vi förbättrat nodredigeraren så att *markerade noder på kartvyn* nu kopplas korrekt till *noder för manuell koordinatredigering i tabellen*.

![bild22](images/entries/e518f5fc5b2decdbaba6272249cdfb3b6c2ad2fe.gif)

Funktionen finansierades av [QGIS User Group Switzerland](https://qgis.ch)

Funktionen utvecklades av [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Formulär och komponenter
### Funktion: Bläddra i objektlistan
| Med pilarna kan du bläddra i attributtabellens objektlista i formulärvyn | Objektet som redigeras kan markeras och kartduken automatiskt panoreras eller zoomas
### Funktion: HTML-formulärkomponent
Med generöst stöd från A.R.P.A Piemonte, en av Italiens regionala miljömyndigheter, har vi utvecklat en ny formulärwidget med HTML-innehåll och åtkomst till objektvärden och uttryck.

![bild23](images/entries/3932162893e8bb8d20d284d7a99ead2de9dac601.gif)

Funktionen finansierades av [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Anpassad bakgrundsfärg för formulärkomponenter
Med generös sponsring från A.R.P.A Piemonte, en av Italiens regionala miljömyndigheter, kan vi äntligen erbjuda en paus från de tråkiga grå bakgrunderna.

![bild24](images/entries/8627ae1acd4ed30ae116e3b79679ecb5cad3241a.gif)

Funktionen finansierades av [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Bläddra bland objekt i attributtabellens formulärvy
Det går nu att bläddra bland attributen för objekten i ett lager. Det förenklar arbetsflöden för *tillgångshantering* avsevärt! Du kan:
1. Definiera ett filter
2. Bläddra bland alla matchande objekt
3. Granska och justera

Du kan också panorera och zooma till objektets geometri eller markera det aktuella objektet medan du bläddrar.

(Detta ersätter den tidigare insticksmodulen ItemBrowser med motsvarande inbyggda funktion.)

![bild25](images/entries/f034aaf2a173be885b5f8fca36e3b577795ad1de.webp)

Funktionen finansierades av [regioDATA](https://www.regiodata-gmbh.de/)

Funktionen utvecklades av [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Bearbetning
### Funktion: Lägg till alternativet ”Spara lagerstilar i GeoPackage” i algoritmen Package Layers
QGIS gillar GeoPackage, så det är knappast förvånande att varje ny QGIS-version förbättrar hanteringen av GeoPackage! I 3.8 har Processing-algoritmen ”Package Layers” fått stöd för att bädda in de aktuella lagerstilarna direkt i de paketerade lagren!

![bild26](images/entries/ebabefc4ccc4b71dcffda0508834b709fddec635.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Överlappningsanalys
Den nya Processing-algoritmen beräknar arean och den procentuella andel av indataobjekten som överlappas av objekt från ett urval överlagringslager. Nya attribut läggs till i utdatalagret med den totala överlappningsarean och den procentandel av indataobjektet som överlappas av respektive valt överlagringslager.

Detta är en vanlig GIS-uppgift med många fallgropar för ovana användare. Det manuella dataarbete som ofta krävs för att beräkna dessa värden kan leda till misstag och felaktiga resultat. För att förenkla den rumsliga analysen har vi lagt till Överlappningsanalys som ett inbyggt verktyg som låter användaren utföra uppgiften i ett enda steg och minskar risken för mänskliga fel.

![bild27](images/entries/d265fa2b9bab9184d25244f0cd8aececb5136e66.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Tillåt avrundning av värden i Extract Layer Extent
Vi har lagt till en parameter i Processing-algoritmen ”Extract Layer Extent” för att avrunda begränsningsrutans koordinater till ett visst intervall. Vid avrundningen kan rutan bara bli större så att den alltid täcker indatamängden. Minsta x- och y-koordinater avrundas alltså nedåt och de största uppåt.

![bild28](images/entries/6b783ea6f8bb83c8f45844681ed7221126be4782.webp)

Funktionen utvecklades av Raymond Nijssen
### Funktion: Nya alternativ för automatisk ifyllnad vid batchbearbetning
I QGIS 3.8 flyttade vi funktionen för att fylla värden nedåt från dubbelklick på en kolumnrubrik till en ny knapp, ”Fyll i automatiskt”, i dialogrutan för batchbearbetning i Processing. Därmed blir funktionen lättare att upptäcka! Dessutom finns många nya möjligheter att automatiskt fylla i batchtabellen, bland annat följande:
- Fil- eller lagerparametrar kan nu fyllas i genom att söka efter filer med ett matchande filnamnsmönster i en katalog, även rekursivt! Behöver du konvertera hundratals shapefiler från flera mappar? Nu går det enkelt!
- Ett alternativ lägger till värden som beräknas med ett QGIS-uttryck. Det gör det möjligt att ange komplexa värdeintervall i dialogrutan, exempelvis 100–1000 med steg om 50
- Med alternativet ”Beräkna med uttryck” kan befintliga celler i batchtabellen uppdateras med resultatet av ett QGIS-uttryck. Uttrycken kan använda andra parametervärden i indataraderna, så att det blir enkelt att skapa önskat filnamn för utdata utifrån de andra kolumnerna i raden.

![bild29](images/entries/e20e687223b884d70737f09130f0e9792974eed6.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Generera rasterplattor i XYZ-format
Vi har lagt till en ny algoritm för att generera rasterplattor i XYZ-format från det aktuella QGIS-projektet. Plattorna kan sparas som enskilda bilder i en katalogstruktur eller som en enda fil i formatet ”MBTiles”.

![bild30](images/entries/b9af6c101c6c22836c4dec3b78a6ce3d6b7e1bcd.webp)

Funktionen finansierades av Hansestadt Herford, SWK mbH, Datenbankgesellschaft mbH

Funktionen utvecklades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funktion: Återinförd OTB-leverantör
I QGIS 3.8 återkommer OTB-leverantören för bearbetning, som togs bort i uppdateringen till QGIS 3.0. Leverantören har uppdaterats för att använda de nya möjligheterna i bearbetningsverktygen i QGIS 3 och finns åter tillgänglig direkt för bildanalys!

(*Observera att OTB är ett tredjepartsberoende som användaren måste installera manuellt. Anvisningar för installation av OTB finns \`here \<https://gitlab.orfeo-toolbox.org/orfeotoolbox/qgis-otb-plugin#open-processing-settings\>\`\_\_*)

![bild31](images/entries/77dfad7d869283213cfc54a96e5ced2ad69d259a.webp)

Funktionen utvecklades av Rashad Kanavath
### Funktion: Uttrycksvariabler för en modell
Vi har lagt till en ny dockningspanel, ”Modellvariabler”, i modellredigeraren där du kan skapa och ange egna uttrycksvariabler för dina Processing-modeller. Variablerna är tillgängliga överallt där uttryck utvärderas i modellen, exempelvis som värden för indataparametrar till underordnade algoritmer eller i datadefinierade dynamiska parametrar, bland annat.

Det främsta användningsområdet är modeller som använder ett konstant värde i flera steg, exempelvis följande: \@target_resolution för önskad rasterupplösning eller \@max_simplification för förenkling av indataobjekt från olika källor. Tidigare behövde du hitta och ändra värdena på flera ställen. Med variabler i modellen behöver du bara ändra dem på ett ställe!

Modellvariabler lagras i den enskilda Processing-modellen och är inte tillgängliga utanför modellredigerarens dialogruta.

![bild32](images/entries/dfd820ccdc499878a5d7c818f03cd2d586311945.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrat gränssnitt för modellredigeraren
Vi har gjort många förbättringar av användbarheten i Processing-modellredigeraren, bland annat
- Hjälpsamma verktygstips när pekaren hålls över modellkomponenter
- Markering av algoritmer och indata som är anslutna till modellkomponenter när pekaren förs över olika delar av modellen, vilket gör flödet och anslutningarna i komplexa modeller lättare att se
- Indataparametrarnas typer visas nu i titeln på dialogrutan för parameterdefinitioner
- Datatypen för numeriska parametrar kan nu anges så att modellen bara tillåter heltal

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Markera algoritmer med kända problem
Som standard döljer vi nu tredjepartsalgoritmer med kända problem i bearbetningsverktygslådan. Det hjälper dig att undvika frustration och missvisande resultat. Med en ny inställning i bearbetningsalternativen kan algoritmerna visas, men då markeras de med en varningsikon i verktygslådan. Använd dem på egen risk!

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Rasteralgoritmer för booleska ELLER-/OCH-operationer
I version 3.8 har vi lagt till algoritmer som beräknar booleskt ELLER eller OCH för en uppsättning indataraster. För OCH sätts en pixel i utdatarastret till 1 om den har ett värde skilt från noll i alla indataraster, annars till 0. För ELLER räcker det att värdet är skilt från noll i NÅGOT indataraster för att resultatet ska bli 1, annars 0.

Med parametern för referenslager kan du ange ett befintligt rasterlager som referens när utdatarastret skapas. Utdatarastret får samma utbredning, referenssystem och pixelmått som detta lager.

Som standard ger en pixel utan data i NÅGOT indatalager en pixel utan data i utdatarastret. Om du markerar alternativet ”Behandla värden utan data som falska” behandlas dessa indatavärden som 0.

De nya algoritmerna förenklar boolesk logik för raster jämfört med rasterkalkylatorn. De kan också dynamiskt hantera valfritt antal indataraster och är därför mycket flexiblare i Processing-modeller.

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Nya typer av indataparametrar för utskriftslayouter och layoutelement
De nya parametertyperna för utskriftslayouter och deras element öppnar många möjligheter för bearbetningsalgoritmer i QGIS 3.8. De gör det möjligt att skapa algoritmer och grafiska modeller som vid körning ber användaren välja en utskriftslayout eller ett element i layouten, eller båda.

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny parametertyp för kartskalor
Vi har lagt till en parametertyp särskilt för kartskalor, QgsProcessingParameterScale. Skalvärden utvärderas med self.parameterAsDouble, som returnerar kartskalans nämnare enligt standarden i övriga delar av QGIS API.

Skalparametrar visas med den vanliga QgsScaleWidget, som innehåller en kombinationsruta med fördefinierade skalor och en knapp för att matcha den aktuella kartskalan. Den nya typen gör det möjligt att skapa Processing-algoritmer och modeller där en skala väljs vid körning.

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrad hantering av parametern ”punkt”
Vi har förbättrat arbetsflödet för algoritmer med en punktparameter som indata. När du väljer punktens koordinat från kartan kan du nu använda QGIS verktyg för fästning för att placera punkten exakt på ett objekts gräns.

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny algoritm för att överföra en utskriftskartas utbredning till ett lager
Med de nya möjligheterna att använda utskriftslayouter i Processing har vi lagt till en algoritm som skapar ett polygonlager med utbredningen för ett kartelement i en utskriftslayout. Utdatalagret innehåller också attribut för kartans storlek i layoutenheter, skala och rotation.

Om du någon gång har velat skapa en avancerad översiktsindikator och layoutens inbyggda verktyg inte har räckt till är den nya algoritmen något för dig!

![bild33](images/entries/a10b7ebe75528742860a666be9de2d1365de3b73.webp)

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Lägg till X-/Y-fält i lager
Den nya algoritmen gör det enkelt att lägga till X- och Y-fält eller latitud- och longitudfält i ett punktlager. Du kan även beräkna värdena i ett annat koordinatreferenssystem än lagrets, exempelvis skapa latitud- och longitudfält för ett lager med ett projicerat referenssystem.

![bild34](images/entries/5633452beec85bb6486092463af4553c02aa6165.webp)

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Algoritmen ”Join attributes by nearest”
Nu kan du koppla ihop objekt med deras K närmaste grannar från bearbetningsverktygslådan!

QGIS 3.8 har fått en ny algoritm som tar ett vektorlager som indata och skapar ett nytt vektorlager med ytterligare attribut i attributtabellen. Attributen och deras värden hämtas från ett andra vektorlager genom att de närmaste objekten i respektive lager kopplas ihop.

Som standard kopplas bara det närmaste objektet, men det går att välja de n närmaste grannarna i stället. Om ett största avstånd anges matchas bara objekt som ligger närmare än detta avstånd.

![bild35](images/entries/f78e2f7a712f8a5cc1d5e9e20b4bb378598c1180.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: GRASS-algoritmen r.geomorphon
GRASS-utvecklarna har arbetat hårt med en ny modul för terränganalys, ”r.geomorphon”. I 3.8 finns den tillgänglig genom ett nytt Processing-verktyg som beräknar geomorfoner (terrängformer) och tillhörande geometri med maskininlärning.

![bild36](images/entries/a0026a05eea40004dfd250cf1a2ff492fdeb1b58.webp)
### Funktion: GDAL-algoritm för panskarpning
Ett annat tredjepartsverktyg som lagts till i Processing-verktygslådan i QGIS 3.8 är GDAL:s verktyg för panskarpning. Nu är det enkelt att använda det i dina Processing-skript och modeller.

![bild37](images/entries/35c02288524968f8ea021f9a64fcd64b9ec328f9.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Ny parameter för fältprefix i överlagringsalgoritmer
Vi har lagt till ett prefix för överlagringslagrets fält i följande algoritmer:
- algoritmen Intersection
- algoritmen Line intersection
- algoritmen Symmetrical difference
- algoritmen Union

Det kan vara mycket användbart för att undvika godtyckliga namnbyten när fältnamn krockar vid sammanslagning av lager.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
## Bläddraren
### Funktion: Direkt åtkomst till blad i XLSX-/ODS-filer
QGIS 3.8 har förbättrat datapanelen ytterligare. Den visar nu alla blad i kalkylbladsfiler, exempelvis från Microsoft Excel och LibreOffice Calc, i panelens filträd.

![bild38](images/entries/f311137d05c73b9ba673d6b68669b7117589dacd.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Allmänt
### Funktion: QGIS-projekt inuti GeoPackage-filer
Har vi nämnt att QGIS gillar GeoPackage? I QGIS 3.8 går det nu att lagra QGIS-projekt direkt i GeoPackage-filer! Du kan skapa en fristående GeoPackage-fil som innehåller både ett QGIS-projekt och alla data som projektet använder. Det får vi se om Shape-filerna kan matcha

![bild39](images/entries/8750f1c2e3c3919926fd2cb97488da071f7efc85.webp)

Funktionen finansierades av [QCooperative](https://www.qcooperative.net)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Mycket förbättrad hantering av koordinattransformationer
Tack vare det ihärdiga arbetet i PROJ- och GDAL-grupperna har QGIS nu stora förbättringar av geodetiska funktioner och transformationer. Bland nyheterna finns:
- PROJ:s CRS-databas används nu för QGIS listor för val av CRS och ersätter den egna databas som användes tidigare. Ansvaret för CRS-definitioner och uppdateringar ligger därmed helt hos PROJ-biblioteket. QGIS definitioner kommer därför att ligga närmare de officiella, och nya definitioner läggs till mycket snabbare. Hanteringen av projektioner överensstämmer också med andra geospatiala verktyg med öppen källkod som har övergått till den senaste PROJ-versionen, exempelvis GDAL 3.0.
- Vi förlitar oss nu helt på PROJ:s logik för att välja den bästa koordinatoperationen mellan två CRS. Det ger korrekt stöd för komplexa operationer som kräver ett mellanliggande datum, exempelvis vid transformation till och från GDA2020.
- Tidigare använde QGIS en egen tabell för att avgöra när rutnätsfiler för datumtransformation kunde användas. Nu avgör PROJ detta. Det förändrar gränssnittet för manuellt val mellan flera transformationer, och en förenklad lista visar nu vilka transformationsvägar som är tillgängliga och vilka som inte är det.
- Vi använder också PROJ:s databas för att fylla i listorna över tillgängliga ellipsoider för avstånds- och areaberäkningar. Det har rensat upp bland alternativen och lagt till många nya ellipsoiddefinitioner.
- Gränssnittet för att meddela användaren om problem med koordinattransformationer har förbättrats avsevärt. Nu varnas användaren exempelvis när en noggrannare transformation är möjlig men inte kan användas på systemet eftersom .GSB-rutnätsfiler saknas. Där det är möjligt visas direkta nedladdningslänkar till de önskade eller nödvändiga filerna. Syftet är att informera om möjliga förbättringar i stället för att tyst välja ett mindre exakt alternativ.
- Användaren kan nu också placera rutnätsfiler för transformationer i en katalog som heter ”proj” under QGIS användarprofil. Därmed kan filerna installeras och göras tillgängliga i QGIS utan administratörsbehörighet.
- Vi har också slutfört ett arbete som påbörjades inför 3.0 och som säkerställer att projektets inställningar för transformationsvägar följs ÖVERALLT där en koordinattransformation utförs. Det innebär också att vi är redo för nästa steg med tidsberoende 4D-transformationer när de börjar införas från 2020 och framåt.

Mycket av detta är möjligt tack vare förbättringar i biblioteken PROJ och GDAL genom GDAL:s gemensamma utvecklingsinsats. För QGIS del var finansieringen från australiska ICSM helt avgörande.

Funktionen finansierades av [ICSM](https://www.icsm.gov.au/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Dataleverantörer
### Funktion: PostgreSQL-leverantören får stöd för genererade identitetskolumner
Funktionen utvecklades av jef-n
### Funktion: Stöd för stränglistor i kompatibla lager
QGIS 3.8 har nu fullt stöd för lager på disk med stränglistfält. Därmed kan du använda QGIS flexibla hantering av listfält med dessa format.

Funktionen utvecklades av Mathieu Pellerin
### Funktion: Mycket förbättrad hantering av ArcGIS MapServer
Vi har byggt om ArcGIS MapServer-leverantören och gjort stora förbättringar jämfört med tidigare versioner:
- Plattindelade lager läses nu in stegvis med omedelbar återkoppling
- Leverantören har optimerats avsevärt, vilket ger mycket snabbare omritning av kartor
- MapServer-lager följer nu inställningarna för autentisering och HTTP-hänvisare korrekt.
- ”Nästlade” tjänster visas korrekt i QGIS datapanel
- ImageServer-tjänster kan läggas till via leverantören

Resultatet: MapServer-lager fungerar nu smidigt i QGIS!

Funktionen utvecklades av Nyall Dawson (North Road) och Mathieu Pellerin (iMHere Asia)
### Funktion: SQL Server: Hantera version 2-geometrier, inklusive böjda och Z-/M-geometrier
Glädjande nyheter för SQL Server-användare: QGIS har nu fullt stöd för böjda geometrityper och andra geometrifält av version 2!

I tidigare QGIS-versioner hanterade SQL Server-leverantören bara geometrier av version 1 och kunde endast visa raka objekttyper. I 3.8 har vi lagt till fullt stöd för version 2. Ändringen ger också fullt stöd för geometrityper med Z eller M. Dessutom har flera kända problem med geografifälttyper åtgärdats.

Funktionen utvecklades av [Tamas Szekeres](https://github.com/szekerest)
### Funktion: WMS: Ange ett filter för flera lager
Ibland behöver du ange samma filter för varje valt lager i en WMS-begäran, exempelvis när användarspecifika data hämtas. I tidigare QGIS-versioner behövde filtret anges så här:

`&FILTER=layer1:"column1" = 'value1';layer2:"column1" = 'value1';layer3:"column1" = 'value1'`

I QGIS 3.8 har detta förenklats och följande filterformat stöds nu:

`&FILTER=layer1,layer2,layer3:"column1" = 'value1'`

Funktionen finansierades av VEOLIA

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Stöd för kurvor vid DXF-export
Det går nu att exportera lager med böjda geometrier till DXF utan att dela objekten i raka segment. Kurvorna bevaras!

![bild41](images/entries/d0543abc36459754e4e3630e3703f0f1169ba7b3.webp)

Funktionen finansierades av [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Funktionen utvecklades av Jürgen Fischer i samarbete med Matthias Kuhn
## QGIS Server
### Funktion: Konfigurera storleken för GetLegendGraphics
I den här utgåvan har vi förbättrat hur QGIS Servers teckenförklaring hanterar storleken på symboler som skalas i kartenheter. När det är möjligt avgör servern storleken utifrån kartduken och upplösningen. Om informationen saknas i GetLegend-begäran går det nu att ange en *standardskala* i projektet. Symbolerna i teckenförklaringen ritas då i den storlek de får vid återgivning i denna skala.

Funktionen utvecklades av [David Signer, OPENGIS.ch](https://www.opengis.ch)
## Insticksmoduler
### Funktion: Stöd för beroenden mellan insticksmoduler
I QGIS 3.8 har en efterlängtad funktion för utvecklare av QGIS-insticksmoduler införts: Det går nu att ange beroenden för en insticksmodul.

För att lägga till ett beroende använder du det nya metadatafältet ”plugin_dependencies”. Formatet är en kommaseparerad lista med namn på insticksmoduler enligt PIP-formatet, med valfri version. Exempel:

`plugin_dependencies=GeoCoding,IPyConsole==1.9`

Exemplet ovan kräver:
- Valfri version av GeoCoding
- Version 1.9 av IPyConsole

När en insticksmodul installeras läses metadata in och en dialogruta visar beroendena. Användaren kan sedan välja vad som ska göras med dem:
- Installera
- Uppgradera eller nedgradera
- Gör ingenting

![bild40](images/entries/28da67ad96ccda7a8a64b261db17bf33be4b3f69.gif)

Funktionen finansierades av [GISCE TI](https://gisce.net/)

Funktionen utvecklades av [Alessandro Pasotti](http://www.itopen.it/)
## Programmerbarhet
### Funktion: Stöd för SQL-syntaxen REGEXP i SpatiaLite-leverantören och Python-anslutningar
REGEXP kan nu användas med SpatiaLite-leverantören, vilket är användbart när du anger filter! Vi har också lagt till stöd för syntaxen i Python-anslutningar via Qgis.utils API ”spatialite_connection”. Därmed kan du använda REGEXP i SQL-frågor från DB Manager.

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Sökning efter närmaste granne i QgsSpatialIndex
Vi har lagt till ett API för noggrann sökning efter närmaste grannar mellan QgsGeometry-objekt via QgsSpatialIndex. I tidigare QGIS-versioner gick det bara att söka efter närmaste geometri till en punkt. Nu kan QgsSpatialIndex användas säkert och noggrant för att hitta de närmaste grannarna mellan alla typer av geometrier.

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Viktiga rättelser
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Rasterkalkylatorn ger felaktiga resultat | [#21405](https://issues.qgis.org/issues/21405) | Åtgärdat i master |  |
| QGIS Server ignorerar anpassad återgivningsordning när en överordnad grupp läses in | [#21917](https://issues.qgis.org/issues/21917) | [PR #9878](https://github.com/qgis/QGIS/pull/9878) | Klart |
| WMS-klient: GetFeatureInfo i JSON-format visar inte numeriska attributvärden | [#21735](https://issues.qgis.org/issues/21735) | [PR #9879](https://github.com/qgis/QGIS/pull/9879) | Klart |
| Krasch när ett nytt fält läggs till i ShapeLayer | [#22100](https://issues.qgis.org/issues/22100) |  |  |
| Prioritet i etiketteringen är inte nedtonad när datadefinierade inställningar är aktiverade | [#22077](https://issues.qgis.org/issues/22077) | Ogiltigt |  |
| \$length returnerar felaktigt värde | [#22105](https://issues.qgis.org/issues/22105) | Fungerar för mig (och för alla andra) |  |
| Komponenten för relationsreferenser visar fel objekt vid ”identifiering på kartan” | [#22071](https://issues.qgis.org/issues/22071) |  |  |
| Kartkompositör: Problem med HTML-attributet ”href” i PDF-utdata | [#22075](https://issues.qgis.org/issues/22075) | Åtgärdas inte |  |
| Problem vid export av rasterlager till GeoPackage | [#20848](https://issues.qgis.org/issues/20848) | [PR #10036](https://github.com/qgis/QGIS/pull/10036) | Klart |
| Skapa vektor: Ny Shape-fil POLYGON | [#22107](https://issues.qgis.org/issues/22107) | Ogiltig |  |
| ”Exportera till PostgreSQL” ger Python-fel om schemanamnet innehåller en stor bokstav | [#22035](https://issues.qgis.org/issues/22035) | [PR #10063](https://github.com/qgis/QGIS/pull/10063) |  |
| Komponenten för relationsreferenser visar fel objekt vid ”identifiering på kartan” | [#22071](https://issues.qgis.org/issues/22071) | [PR #10047](https://github.com/qgis/QGIS/pull/10047) | Klart |
| DB Manager importerar felaktiga data | [#22033](https://issues.qgis.org/issues/22033) | [PR #10077](https://github.com/qgis/QGIS/pull/10077) | Klart |
| QGIS kraschar när ett lager med ett bilagefält filtreras | [#21775](https://issues.qgis.org/issues/21775) | Åtgärdat av Nyall |  |
| Rasterkalkylatorn: abs() fungerar inte | [#29824](https://github.com/qgis/QGIS/issues/29824) | [PR #29965](https://github.com/qgis/QGIS/pull/29965) | Klart |
| Giltig fil-URL fungerar inte som länk i identifieringsfönstret | [#29879](https://github.com/qgis/QGIS/issues/29879) | [PR #29967](https://github.com/qgis/QGIS/pull/29967) | Klart |
| QgsProject.instance().clear() kraschar QGIS när LayoutDesigner-fönstret är öppet | [#29821](https://github.com/qgis/QGIS/issues/29821) | [PR #29968](https://github.com/qgis/QGIS/pull/29968) | Klart |
| QGIS Server WFS DescribeFeatureType anger virtuella fält med dubbel precision som heltal | [#29767](https://github.com/qgis/QGIS/issues/29767) | [PR #29970](https://github.com/qgis/QGIS/pull/29970) | Klart |
| QGIS kraschar vid export av en mall | [#29798](https://github.com/qgis/QGIS/issues/29798) | [PR #29981](https://github.com/qgis/QGIS/pull/29981) | Klart |
| Export av atlas som bild misslyckas när uttrycket för filnamnet innehåller en punkt | [#29980](https://github.com/qgis/QGIS/issues/29980) | [PR #29983](https://github.com/qgis/QGIS/pull/29983) | Klart |
| Knapparna för att justera markörstorleken på fliken Digitalisering i de allmänna inställningarna fungerar inte | [#29987](https://github.com/qgis/QGIS/issues/29987) | [PR #29991](https://github.com/qgis/QGIS/pull/29991) |  |
| Kartkompositören får QGIS att krascha när olika slags element kopieras i sidlayouten | [#29747](https://github.com/qgis/QGIS/issues/29747) | [PR #30017](https://github.com/qgis/QGIS/pull/30017) | Återstår |
| QGIS kraschar med PostgreSQL-vyer | [#29673](https://github.com/qgis/QGIS/issues/29673) | Kan inte återskapas och det går inte att be om återkoppling |  |
| Webbläsare: Kataloggenvägen ”Projektets hem” visas inte när ett nytt projekt sparas | [#29919](https://github.com/qgis/QGIS/issues/29919) | [PR #30025](https://github.com/qgis/QGIS/pull/30025) | Återstår |
| Krasch vid anrop till QgsRasterHistogram.histogramVector | [#29700](https://github.com/qgis/QGIS/issues/29700) | [PR #30033](https://github.com/qgis/QGIS/pull/30033) | Klart |
| Erbjud inte ”Importera inställningar från QGIS 2?” om sådana inställningar saknas | [#30082](https://github.com/qgis/QGIS/issues/30082) | [PR #30092](https://github.com/qgis/QGIS/pull/30092) | Klart |
| I GPKG hindrar frågeverktyget automatisk generering för inklistrade objekt med samma fid som ett dolt objekt | [#30062](https://github.com/qgis/QGIS/issues/30062) | [PR #30096](https://github.com/qgis/QGIS/pull/30096) | Återstår |
| När GeoPackage dras från filsystemet till kartan saknas vektorlagren och rasterlagrens namn försvinner | [#30050](https://github.com/qgis/QGIS/issues/30050) | [PR #30098](https://github.com/qgis/QGIS/pull/30098) | Klart |
| QGIS kraschar vid identifiering i ett lager med duplicerade fält | [#29937](https://github.com/qgis/QGIS/issues/29937) | [PR #30100](https://github.com/qgis/QGIS/pull/30100) | Återstår |
| Etikettegenskaper sparas inte i projektfilerna (buffert och bakgrund) | [#29882](https://github.com/qgis/QGIS/issues/29882) | Fungerar för mig i release-3_4 och master |  |
| Ett fel uppstår när ändringar i ett lager med ett JSON-fält sparas | [#30131](https://github.com/qgis/QGIS/issues/30131) | [PR #30137](https://github.com/qgis/QGIS/pull/30137) | Riskabelt? |
| Inställningarna för komponenten Värderelation försvinner vid import av en lagerdefinitionsfil | [#30115](https://github.com/qgis/QGIS/issues/30115) | [PR #30151](https://github.com/qgis/QGIS/pull/30151) | Riskabelt? |
| Det går inte att lägga till nya objekt i QGIS för en PostGIS-tabell som använder en sekvens för gid. Datatyp serial: ”heltalsöverflöd” | [#30041](https://github.com/qgis/QGIS/issues/30041) | [PR #30184](https://github.com/qgis/QGIS/pull/30184) | Klart |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| v.net.distance – kolumn för nodkostnad | [#22013](https://issues.qgis.org/issues/22013) | [PR #10060](https://github.com/qgis/QGIS/pull/10060) | Klart |
| Konvertering från shapefil till raster fungerar inte | [#21922](https://issues.qgis.org/issues/21922) |  |  |
| GRASS r.in.lidar.info: Det går bara att välja *.txt, inte avsedda .las | [#21910](https://issues.qgis.org/issues/21910) | [PR #10061](https://github.com/qgis/QGIS/pull/10061) | Klart |
| SAGA OpenCV-bildanalys | [#21746](https://issues.qgis.org/issues/21746) |  |  |
| SAGA-verktyget ”saga split rgb bands” finns inte i någon SAGA-verktygsgrupp | [#21849](https://issues.qgis.org/issues/21849) | [PR #10062](https://github.com/qgis/QGIS/pull/10062) | Klart |
| r.sun kan inte köras eftersom det anropar två oförenliga alternativ | [#21637](https://issues.qgis.org/issues/21637) | [PR #10074](https://github.com/qgis/QGIS/pull/10074) | Klart |
| i.segment (GRASS 7.4.2) skapar bara ett raster med kvalitetsvärden och inget segmenterat raster | [#20646](https://issues.qgis.org/issues/20646) | Fungerar bra i master och 3.4 |  |
| Majority filter (SAGA) ger felaktiga resultat om indata är .tif | [#22118](https://issues.qgis.org/issues/22118) | Ogiltig |  |
| Gränssnittet för batchbearbetning i Processing: Det går inte att gå tillbaka | [#16893](https://issues.qgis.org/issues/16893) | [PR #10080](https://github.com/qgis/QGIS/pull/10080) | Klart |
| Fel vid namnbyte av PostGIS-kolumn i DB Manager | [#21425](https://issues.qgis.org/issues/21425) | [PR #10082](https://github.com/qgis/QGIS/pull/10082) | Behövs inte |
| Radbrytning fungerar inte i karttips | [#21388](https://issues.qgis.org/issues/21388) | [PR #10081](https://github.com/qgis/QGIS/pull/10081) | Klart |
| Stilar som lagras i QML-filer med samma namn som lagret läses inte längre in automatiskt | [#21691](https://issues.qgis.org/issues/21691) | [PR #14660](https://github.com/qgis/QGIS/pull/14660) | Klart |
| QGIS 3.4.6 kraschade när jag försökte klassificera ett lager | [#21693](https://issues.qgis.org/issues/21693) | [PR #29951](https://github.com/qgis/QGIS/pull/29951) | Klart |
| Fast tabell fungerar inte under Användardefinierat filter (SAGA) | [#29999](https://github.com/qgis/QGIS/issues/29999) | [PR #30001](https://github.com/qgis/QGIS/pull/30001) | Klart |
| DB Manager Versioning: Vyn _current saknar primärnyckel | [#25888](https://github.com/qgis/QGIS/issues/25888) | [PR #30045](https://github.com/qgis/QGIS/pull/30045) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Alexander Bruy](https://bruy.me/)
### Funktion: Felrättningar av Victor Olaya
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Processing: ”iterate” fungerar inte längre | [#21524](https://issues.qgis.org/issues/21524) | [PR #10078](https://github.com/qgis/QGIS/pull/10078) |  |
| Fel parametertyp i SAGA Gaussian Filter | [#21797](https://issues.qgis.org/issues/21797) | [Ändring](https://github.com/qgis/QGIS/commit/83e6dd3efe302de4749d68be23217d8dd4e667d2) |  |
| Avståndsmatrisen bevarar inte datatyp och precision för indatapunktlagret i linjärt läge (N\*k x 3) | [#21501](https://issues.qgis.org/issues/21501) |  |  |
| Bearbetning: ”Bygg virtuell vektor” misslyckas nu i vissa fall | [#21519](https://issues.qgis.org/issues/21519) | [PR #10083](https://github.com/qgis/QGIS/pull/10083) |  |
| SAGA-rasterkalkylatorn läser in fler rutnät än de valda när en sdat-fil anges i XGRIDS | [#22131](https://issues.qgis.org/issues/22131) | [PR #10085](https://github.com/qgis/QGIS/pull/10085) |  |
| Det genererade linjelagret från Exportera valda objekt kan inte väljas i den grafiska modellredigeraren | [#21705](https://issues.qgis.org/issues/21705) | [PR #10093](https://github.com/qgis/QGIS/pull/10093) |  |
| Fel vid batchbearbetning i r.mapcalc.simple | [#29822](https://github.com/qgis/QGIS/issues/29822) |  |  |
| Hjälpen för algoritmer visas inte i modellredigeraren | [#21536](https://issues.qgis.org/issues/21536) |  |  |
| Felrättningar för batchgränssnittet utan koppling till någon felrapport. Det är regressioner från de senaste ändringarna som jag upptäckte när jag arbetade med ett annat problem | [PR #29948](https://github.com/qgis/QGIS/pull/29948) |  |  |
|  | [PR #29950](https://github.com/qgis/QGIS/pull/29950) |  |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av Victor Olaya
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| ENVI-drivrutinen ignorerar metadata för ”geo point” (GCP) vid inläsning | [#1528](https://github.com/OSGeo/gdal/issues/1528) | [Ändring](https://github.com/rouault/gdal/commit/f2f29cd3a7708a4a9553f127b2d19b3cd72f9180) |  |
| WFS GetFeature misslyckas med parametern TypeNames | [#21768](https://issues.qgis.org/issues/21768) | [PR #29946](https://github.com/qgis/QGIS/pull/29946) | Klart |
| GPX-filen kan inte läsas in automatiskt efter att den skapats i QGIS 3.4.7 och QGIS 3.6.2 | [#22005](https://issues.qgis.org/issues/22005) | [PR #29947](https://github.com/qgis/QGIS/pull/29947) | Klart |
| Det går inte att skapa en tillfällig SpatiaLite-cache | [#29819](https://github.com/qgis/QGIS/issues/29819) | [PR #29949](https://github.com/qgis/QGIS/pull/29949) | Klart |
| En sluten cirkel i en böjd polygon i PostGIS visas inte | [#29895](https://github.com/qgis/QGIS/issues/29895) | [PR #30010](https://github.com/qgis/QGIS/pull/30010) | Klart |
| Åtgärda GeoJSON-utdata för MultiPolygon/MultiSurface | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | Behövs inte |
| Multipatch-objekt visas inte längre | [#29376](https://github.com/qgis/QGIS/issues/29376) | [PR #30024](https://github.com/qgis/QGIS/pull/30024) | Klart |
| Flera problem och dödlägen med WFS | [#29258](https://github.com/qgis/QGIS/issues/29258) | [PR #30026](https://github.com/qgis/QGIS/pull/30026) | Klart |
| WFS-leverantören: Undvik kvarhängande dialogruta för nedladdningsförlopp | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | Klart |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](https://www.spatialys.com/)
### Funktion: Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Problem i inbäddade lager | [#29678](https://github.com/qgis/QGIS/issues/29678) | [PR #9993](https://github.com/qgis/QGIS/pull/9993) och [PR #10004](https://github.com/qgis/QGIS/pull/10004) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Den här funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch/)
### Funktion: Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Redigering av ett GeoPackage-objekt med blanksteg i fältnamnen kan krascha QGIS | [#29630](https://github.com/qgis/QGIS/issues/29630) | [PR #29997](https://github.com/qgis/QGIS/pull/29997) | Återstår |
| Krasch vid uppdatering av PostgreSQL-lager | [#29814](https://github.com/qgis/QGIS/issues/29814) | Dubblett | Ej tillämpligt |
| XMDF-filtypen saknas i Madeira 3.4.5 | [#29381](https://github.com/qgis/QGIS/issues/29381) | Ogiltig | Ej tillämpligt |
| Nätkalkylatorn: Krasch när knappen ”All Selected Dataset Times” klickas | [#30003](https://github.com/qgis/QGIS/issues/30003) | [PR #30005](https://github.com/qgis/QGIS/pull/30005) | Ej tillämpligt |
| Krasch vid redigering av fält | [#29200](https://github.com/qgis/QGIS/issues/29200) | Kan inte återskapas | Ej tillämpligt |
| Appen kraschar när vertexredigeraren stängs | [#30028](https://github.com/qgis/QGIS/issues/30028) | [PR #30030](https://github.com/qgis/QGIS/pull/30030) | Återstår |
| Krasch i frikopplad 3D-vy \[macOS\] | [#29169](https://github.com/qgis/QGIS/issues/29169) | Kan inte återskapas |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Ingen snappning vid val av rotationspunkt | [#29706](https://github.com/qgis/QGIS/issues/29706) | Dubblett/inget fel |  |
| Krasch vid arbete med etiketter i hjälplagringen och datadefinierade inställningar | [#30078](https://github.com/qgis/QGIS/issues/30078) | Kan inte återskapas |  |
| Förbättra avancerad digitalisering efter vinkel | [#30133](https://github.com/qgis/QGIS/issues/30133) | Inget fel |  |
| Åtgärda omformning för snappad punkt med Z | [PR #30108](https://github.com/qgis/QGIS/pull/30108) |  |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/en/)

{{<content-end >}}
