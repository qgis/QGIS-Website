---
HasBanner: false
draft: false
releaseDate: '2020-02-21'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.12
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.12{#changelog312 }
![bild1](images/projects/dbf38cfe3b603e7e0b840336d39b399a1a46e52d.png)

Utgivningsdatum: 2020-02-21

Den här utgåvan bjuder på många nya funktioner och felrättningar! QGIS 3.12 ger nästan alla delar av programmet nya möjligheter, från etikettmasker och en inbyggd PG Raster-leverantör till omfattande nya funktioner för meshlager. QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom donationer, sponsring eller bidrag till kod, dokumentation och webbplats.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ned tid och arbete eller finansierar andras arbete. Vi i QGIS-gemenskapen hoppas att du får glädje av den här utgåvan! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka qgis.org och hjälpa till!

QGIS stöds av givare och sponsorer. En aktuell lista över dem som har bidragit ekonomiskt till projektet, med stora och små belopp, finns i vår givarlista. Om du vill bli officiell projektsponsor kan du läsa mer på vår sponsringssida. Sponsring av QGIS hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och åtgärda fel. En fullständig lista över nuvarande sponsorer finns nedan. Ett stort tack till alla våra sponsorer!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra alla att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för geografiskt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: QgsMapLayerAction – lägg till ett alternativ för åtgärder på markeringen i teckenförklaringens snabbmeny
Ett nytt alternativ, Åtgärder på markeringen, har lagts till i lagerträdets snabbmeny. Det visas bara när lagret har en markering och åtgärder kan köras på lagret.

![imageQ1](https://user-images.githubusercontent.com/127259/74035907-7f334580-49bb-11ea-8d2d-b99eaa10aa89.png)

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Visa avståndet från GPS-positionen till muspekaren
När en GPS-enhet är ansluten visar ett meddelande i statusfältet löpande avståndet och riktningen mellan muspekaren på kartytan och GPS-positionen.

Visningen följer projektets inställningar för avstånd och riktning.

![Förhandsvisning 2020-01-14 16-06](https://user-images.githubusercontent.com/1829991/72318360-cd6c6600-36e7-11ea-9f2d-9a47d8772623.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till inställning för vinkelriktningens format i projekt
På fliken Inställningar > Alternativ > Kartverktyg finns en ny inställning för standardformatet för vinkelriktningar i nya projekt. När du skapar ett projekt ärver det inställningen.

Dialogrutan för projektegenskaper har också en ny inställning för projektets riktningsformat.

Avsikten är att vinkelbäringar alltid ska formateras enligt det aktuella projektets inställningar för bäringsformat när de visas i QGIS.

Flera nya API-funktioner ger också ett stabilt och lättfunnet sätt att ange och hämta inställningar som riktningsformat.

![Förhandsvisning 2020-01-09 11-08](https://user-images.githubusercontent.com/1829991/72029046-5fcbce80-32d0-11ea-8571-0ae8fa8e3bb0.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Användargränssnitt
### Funktion: Avmarkera tabeller när PostgreSQL-data läggs till
När du klickar på Lägg till i dialogrutan för PostgreSQL-data bör QGIS avmarkera de tidigare valda tabellerna.

Funktionen finansierades av [Kartoza](http://kartoza.com/)

Funktionen utvecklades av [Samweli Mwakisambwe](http://samweli.github.io/)
### Funktion: Visa totalt panoreringsavstånd och riktning i statusfältet
Vi har lagt till totalt avstånd och bäring i statusfältet när du panorerar kartvyn. Du kan då se exakt hur långt och åt vilket håll kartan har flyttats.

![bild5](images/entries/48c75d20d3805af3dad8c7faae3c3786a8f6fed0.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Nytt alternativ för projektfilens standardformat (qgs/qgz)
Det här lägger till ett nytt globalt alternativ för att ange önskat projektfilformat.

![imageQ2](https://user-images.githubusercontent.com/127259/72597971-2bc75d80-390f-11ea-84af-7f2c25d5568a.png)

Funktionen finansierades av GEM foundation

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Rätta dialogrutan för ogiltiga attribut vid kopiering till ett annat lager
Du kan kopiera objekt från ett lager till ett annat. Om mållagret har samma fält hämtas attributen för dem från ursprungsobjektet. Annars används standardvärdet om det finns, och i annat fall blir det nya attributet NULL.

Om mållagrets fält har villkor måste de nu uppfyllas eller uttryckligen åsidosättas. Ogiltiga värden kopieras inte längre direkt.

Därför kontrolleras attributen nu mot begränsningarna. En dialogruta visas för alla ogiltiga objekt.

![copydialog2](https://user-images.githubusercontent.com/28384354/72243171-7e410b00-35eb-11ea-8903-11bd56cd9da6.gif)

När du bara klistrar in ett objekt visas färre alternativ:

![copypastesingle](https://user-images.githubusercontent.com/28384354/72243125-5ce01f00-35eb-11ea-897e-0bccdcf083d7.png)

Funktionen utvecklades av [signedav](https://api.github.com/users/signedav)
### Funktion: Dra ett kartlager från lagerträdet till kontrollen för projektionsval
… för att anpassa projektionen till lagret. En liten genväg som sparar tid!

![Förhandsvisning 2019-12-20 11-27](https://user-images.githubusercontent.com/1829991/71222288-b7070080-231b-11ea-89f4-af856dece4c3.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Rasterkalkylatorn i bearbetning – lägg till knappar och validering
Lägg till knappar för ABS/MIN/MAX och validera uttrycket.

![bild10](https://user-images.githubusercontent.com/142164/68952420-1bd0b780-07c0-11ea-88d1-2ad0a8b5591e.gif)

Den här funktionen utvecklades av Alessandro Pasotti
## Symbolik
### Funktion: Vektorspårningsanimation och strömlinjer för meshlager
Vektorrenderaren för mesh kan nu visa strömlinjer och partiklar utöver det befintliga pilläget.

![bild11](images/entries/5b772e74d433e766b50023cd107aad9cb1d68de6.webp)

Funktionen finansierades av [TUFLOW](http://www.tuflow.com)

Funktionen utvecklades av [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Selektiv maskning
En ny avancerad renderingsfunktion har lagts till för selektiv maskning. Du kan definiera maskområden runt etiketter eller punktmarkörer. Maskerna döljer bara de symbollager i underliggande lager som du väljer.

![bild12](https://user-images.githubusercontent.com/1618556/62111873-d68c8680-b2b1-11e9-8cd4-19077f99a8ff.gif)

Funktionen finansierades av [QGIS.CH och andra genom en insamlingskampanj](https://oslandia.com/en/offre-qgis/selective-masking/)

Funktionen utvecklades av [Hugo Mercier (Oslandia)](https://www.oslandia.com)
### Funktion: Använd statiskt värde om rotation i decimalgrader inte kan utvärderas
Teckenförklaringen fungerar nu också med datadefinierad rotation. QGIS kunde redan tillämpa datadefinierad rotation på symboler och enskilda symbollager, men då fungerade teckenförklaringen dåligt. Nu kan du styra rotationen av symboler och symboldelar som definierats i symbollager i teckenförklaringen genom att ändra standardvärdena intill de datadefinierade egenskaperna.

Tidigare användes alltid 0 om ett uttryck inte kunde utvärderas. Det gjorde det svårt att skapa en korrekt teckenförklaring i vissa fall.

Om du exempelvis hade två symbolskikt med följande uttryck för rotationen

    "orientation"
    
och

    90 + "orientation"
    
skulle de vara två vinkelräta symbolskikt som roteras av ett riktningsfält, exempelvis för att visa en rät vinkel.

I teckenförklaringen och symbolförhandsvisningen skulle båda skikten då visas med rotationen 0, eftersom inget objekt med ett riktningsfält är kopplat till dem.

Nu används i stället de statiska, konfigurerade värdena. Det gör teckenförklaringen enkel att konfigurera i sådana fall.

**Före**

![Förhandsvisning 2019-12-08 09-18](https://user-images.githubusercontent.com/588407/70386652-acec1600-199b-11ea-8457-f9dd54c84272.gif)

**Efter**

![Förhandsvisning 2019-12-08 09-16](https://user-images.githubusercontent.com/588407/70386651-acec1600-199b-11ea-8ce2-27798aec38a7.gif)

Funktionen utvecklades av [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funktion: Lägg till densitetsbaserat antal punkter för slumpmässig markörfyllning
Funktionen lägger till en densitetsbaserad metod för att ange antalet punkter i den nya slumpmässiga markörfyllningen.

![bild15](https://user-images.githubusercontent.com/1728657/67672096-c2881c00-f9a9-11e9-8394-d73505d05309.gif)

Den här funktionen utvecklades av Mathieu Pellerin
### Funktion: Symbolskiktstyp för slumpmässig markörfyllning
Den nya typen av fyllningssymbollager, ”Slumpmässig markörfyllning”, låter dig rendera polygonobjekt med en markörsymbol på slumpmässiga platser innanför polygonens gräns.

Alternativen omfattar:
- antal markörsymboler som ska renderas för polygonen
- om markörer nära polygonens kanter ska beskäras vid gränsen eller inte
- ett valfritt slumptalsfrö som ger konsekvent placering av markörerna när kartan uppdateras och även fungerar med QGIS Server och plattbaserad rendering

![bild16](https://user-images.githubusercontent.com/1829991/66734145-51267480-eea5-11e9-9e0a-3bfeee15f976.png)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ange färg för rasterbildpunkter utan data
Rasterpixlar utan data kan färgas med en angiven, ogenomskinlig färg. Funktionen motsvarar alternativet ”Display background value” i ArcMap.

![bild17](https://user-images.githubusercontent.com/1728657/64846100-f4c9fe00-d635-11e9-8acb-367ad2dd2915.png)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
## Etikettering
### Funktion: Tillåt borttagning av anpassad etikettposition
Du kan nu ta bort en anpassad etikettposition genom att trycka på Delete när du flyttar etiketten.

![bild18](images/entries/e8064c56705b7a74befa85e8a34e7b7311626f0a.gif)

Funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch)
## Diagram
### Funktion: Stöd för målaffekter i diagramrenderaren
Den nya funktionen gör att diagram kan använda ritningseffekter, bland annat skuggor och yttre glöd …

![bild19](images/entries/37d0a22707eca463e5aba7c0a349b2d8029fb823.gif)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny diagramtyp ”Staplar på varandra”
Du kan nu stapla staplar med olika färger för varje attribut på varandra, lodrätt eller vågrätt. Funktionen motsvarar diagramrenderaren ”Stacked” i ArcGIS.

![bild20](images/entries/933c25cf0cd8997e177eee809b4fa26462b6d8c2.webp)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Avstånd mellan staplar i vektorlagrens stapeldiagram
Låter användaren styra avståndet mellan staplarna i diagrammet.

![bild21](images/entries/7906ea6467d1d5ea19550ce1711fcc277df709a0.webp)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Styr vinklarna i cirkeldiagram
Du kan nu välja om sektorerna ska renderas medurs eller moturs.

![bild22](images/entries/c2484d36648c335d16d1e3a45ac1a132ca2baafe.webp)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
## Rendering
### Funktion: Knappar för uppspelning och stopp av meshlager
Det går att växla mellan meshlagrets datamängders tidssteg med knapparna för uppspelning och stopp. Uppspelningsinställningarna kan ändras i dialogrutan för tidsinställningar.

![bild23](images/entries/4799685965addef6ca2c788d82eea77e67e2f1f3.webp)

Funktionen finansierades av [Lutra Consulting](http://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting](http://www.lutraconsulting.co.uk)
### Funktion: Omsampling av data från ytor till hörn i realtid (meshlager)
För dataset som definieras på ytor kan du välja att interpolera data till hörnen med medelvärdet för grannarna. Utan interpolering har varje bildpunkt på en yta samma värde och färg. Med data på hörnen interpoleras varje bildpunkt från hörnens värden, vilket ger jämnare bilder.

Växla mellan interpoleringsmetoderna i stilpanelen för meshkonturer.

![bild24](images/entries/c9c38ee8c59693b2971ab6269db22681a61002a1.webp)

Funktionen finansierades av [Österrikes ministerium för jordbruk, skogsbruk, miljö och vattenförvaltning](https://www.bmlfuw.gv.at)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Stöd för referenstid i mesh
För flera datatyper, exempelvis GRIB och NetCDF, fylls referenstiden i QGIS tidsinställningar automatiskt från rådata. Vi har också rättat fel vid tolkning av tid, så att du i QGIS 3.12 kan formatera och visa tiden korrekt i diagram och animationer.
- Om datasetgrupperna har en giltig referenstid används den för att visa absolut tid.
- Om ingen referenstid anges visas relativ tid. Du kan ange en referenstid för att visa absolut tid.
- Utan angiven referenstid används dagens datum och klockslaget 00:00:00 som standard.

En knapp låter dig läsa in datasetgruppernas referenstid på nytt vid behov.

Du kan också välja dataleverantörens tidsenhet i en listruta om den skiljer sig från timmar.

![imageQ3](https://user-images.githubusercontent.com/7416892/70955568-bb939680-2047-11ea-9857-8aba122e43dd.png)

Funktionen finansierades av [TUFLOW](http://www.tuflow.com)

Funktionen utvecklades av [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## 3D-funktioner
### Funktion: Terrängrenderare för meshlager i 3D
Du kan rendera meshlagret som terräng i 3D-vyn.

Du kan aktivera eller inaktivera utjämnade trianglar och trådmodell. Det går också att välja trådmodellens linjebredd och färg, ändra vertikal skala och välja renderingsstil med en enhetlig färg eller färgtoning.

Det finns två sätt att rendera meshlagret i 3D-vyn:
- välj meshet som terräng i konfigurationskontrollen
- aktivera 3D-vyn i lageregenskaperna

Du kan välja följande inställningar:
- aktivera eller inaktivera utjämnade trianglar
- aktivera eller inaktivera trådmodell
- välj trådmodellens linjebredd och färg
- ändra den vertikala skalan
- välj renderingsstil med en enhetlig färg eller färgtoning
- ställ in färgtoningen som för rasterlager

För närvarande kan meshet renderas som ett TIN, men rendering av dataset stöds inte. Infrastrukturen har dock anpassats för fortsatt arbete.

![mesh3dsettings](https://user-images.githubusercontent.com/7416892/72482783-41d10300-37d5-11ea-9a21-8f906abcb14a.gif)

![bild27](images/entries/f19c25acbd1eb462cdc0365d3af3f706c1b4d2fe.gif)

Funktionen finansierades av [TUFLOW](http://www.tuflow.com)

Funktionen utvecklades av [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Läs in data från 3D-vektorlager i bakgrunden och i plattor
Det här ger stöd för att läsa in vektorlager i 3D-kartvyer i bakgrunden. Tidigare frös gränssnittet helt under inläsning och tesselering, vilket kunde ta många sekunder beroende på indatas komplexitet.

Den grundläggande renderaren för vektorlager och den regelbaserade renderaren har ändrats för att använda QgsChunkedEntity, som redan används för terrängrendering. Utöver att gränssnittet inte längre låses finns två förbättringar:
- Inläsningen använder flera trådar i stället för en enda kärna.
- Data läses in plattvis, så att plattor med 3D-data visas medan andra fortfarande läses in.

Ett nytt alternativ på vektorlagrens 3D-flik styr hur djupt kvartsträdet blir. En zoomnivå innebär en enda platta för hela lagret. Tre nivåer ger 16 plattor på lövnivån. Varje ytterligare nivå fyrdubblar antalet, så gränssnittet begränsas till åtta nivåer, vilket ger omkring 16 000 plattor.

Så fylls vektorlagrets kvartsträd med plattor. Alla inre noder är tomma, så 3D-kartscenen försöker genast ersätta dem med deras underordnade noder tills den når löven. För närvarande innehåller bara lövnoderna data. Det kan ändras med mer avancerade strategier, där inre noder till exempel innehåller en liten andel av de underordnade nodernas objekt. Då kan något visas även när man zoomar ut mycket utan att alla data behöver läsas in.

För felsökning finns också ett nytt alternativ, ”Visa begränsningsrutor”. Det visar varje plattas begränsningsruta och är särskilt användbart om plattor inte visas när de borde.

Funktionen finansierades genom QGIS.orgs bidragsprogram.

Funktionen utvecklades av [Martin Dobias](https://api.github.com/users/wonder-sk)
## Utskriftslayouter
### Funktion: Dra och släpp bilder på kartlayouter
Du kan nu exempelvis dra en SVG-fil från filhanteraren till layouten för att skapa ett nytt bildobjekt med SVG-bilden.

![bild28](images/entries/21b9f2fba7bf1576f794410fd238ef7553154d53.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny typ av layoutobjekt för manuellt skapade fasta tabeller
Den nya elementtypen låter dig skapa helt egna tabeller med manuellt innehåll, som i ett kalkylblad. Du kan styra cellernas innehåll samt förgrunds- och bakgrundsfärger. Förinställda rad- och kolumnhöjder kommer snart. En ny dialogruta för tabelldesign gör att du kan anpassa tabellerna.

![bild29](images/entries/95cfa9a8c44fb0141474d80e4b3a5e7f98352e70.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Styr skalstockens talformat
Du kan nu styra talformatet som layoutens skalstock använder.

Du kan hantera alla formateringsegenskaper för talen i skalstockar, till exempel tusentalsavgränsare, decimaler och vetenskaplig notation. Det är användbart när du gör kartor för en målgrupp med en annan språk- och regioninställning än QGIS använder, eller när du vill frångå standardformatet, exempelvis visa tusentalsavgränsare när de annars döljs.

![bild30](images/entries/99c97baaee3e5930bca0cb63db1391b6fd49b34f.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Stilsätt layoutens attributtabeller med matchande villkorsstyrda förgrunds- och bakgrundsfärger
När det nya alternativet \"Använd lagrets villkorsstyrda färger\" aktiveras i attributtabellens layoutinställningar tillämpas lagrets villkorsstyrda stilregler i layoutens attributtabell (än så länge endast för- och bakgrundsfärger!).

![bild31](images/entries/baded0d05539439d58e6df5a8f24157293cf8022.gif)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till sökfält i layoutverktyget
Gör det möjligt att filtrera projektets layouter efter namn, vilket är praktiskt när de är många!

![bild32](images/entries/fb510c6c079d55dab2dd22f02c7c5355b317ac47.webp)

Funktionen utvecklades av Nyall Dawson
## Uttryck
### Funktion: Sökning med taggar för funktioner
Taggar på statiska uttrycksfunktioner gör dem lättare att hitta. Funktioner som array_to_string visas när användaren skriver \"split\" eller \"convert\" eller, som tidigare, en del av funktionsnamnet.

![bild33](images/entries/689a669fe84721d7574aba7e595e019a9936f0b9.gif)

Den här funktionen finansierades av [SwissTierras-Colombia](https://www.proadmintierra.info)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Funktion: Lista värden i refererade lager
När ett fält använder RelationReference, ValueRelation eller ValueMap kan du visa både värdena i det aktuella lagret och de möjliga värdena i det refererade lagret eller de konfigurerade alternativen.

![bild34](images/entries/394c762c41e71764d9be397b718252eddb2dbd3e.gif)

Den här funktionen finansierades av [SwissTierras-Colombia](https://www.proadmintierra.info)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Funktion: Nya uttryck
- `is_empty(geom)`, kontrollera om en geometri är tom (saknar koordinater)
- `is_empty_or_null(geom)`, kontrollera om en geometri är tom eller NULL (saknar geometri)
- `hash`, funktioner för kryptografiska hashvärden med [QCryptographicHash](https://doc.qt.io/qt-5/qcryptographichash.html). Användningsområdet är detsamma som för PgCrypto, men på klientsidan för alla format som stöds.

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funktion: Ny algoritm ”Byt namn på tabellfält”
Tar emot ett indatalager, ett befintligt fält och ett nytt namn och skapar ett nytt lager där fältet har fått det nya namnet.

Det här resultatet går också att uppnå med algoritmen Omstrukturera fält, men den lämpar sig inte särskilt väl för modeller. Den bygger på en konstant, fast tabellstruktur och kan inte anpassa sig till indatatabeller med olika fältstrukturer.

Den enkla algoritmen Byt namn på fält passar däremot bra i modeller eftersom den bara arbetar med ett fält och lämnar övriga oförändrade.

![bild35](images/entries/c01edc8ee51dff2b4df8f825e0dcaf27940e4aba.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Sparade uttryck
- Spara användaruttryck
- Rensa redigerarens ikon eller åtgärd

![expression-storage-opt](https://user-images.githubusercontent.com/142164/70983414-faae0000-20b8-11ea-9f25-14b338d4c680.gif)

Se även QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/135>

Den här funktionen finansierades av [Salvatore Fiandaca](https://pigrecoinfinito.com/2019/12/14/field-calc-di-qgis-save-expressions-crowdfunding/)

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Lista refererade lagervärden i uttrycksbyggaren
När ett fält använder RelationReference, ValueRelation eller ValueMap kan du visa både värdena i det aktuella lagret och de möjliga värdena i det refererade lagret eller de konfigurerade alternativen.

*age* är en ValueMap, *species* en ValueRelation och *island_id* en RelationReference

![uniquevalues](https://user-images.githubusercontent.com/28384354/70978774-ab63d180-20b0-11ea-901b-d51d44fa8fa4.gif)

I exemplet finns följande personer:
- *George (på Kuba, i tjugoårsåldern, människa) Paul (i Vietnam, i trettioårsåldern, människa) Ringo (i Venezuela, i fyrtioårsåldern, katt) John (också i Vietnam, i fyrtioårsåldern, bord)*
- Och posterna i landlagret är *Sovjetunionen, Kuba, Vietnam, Burma, Venezuela, Nordkorea*

Funktionen utvecklades av [signedav](https://api.github.com/users/signedav)
### Funktion: Lägg till uttrycksfunktioner för konvertering till och från WKB
- `geom_from_wkb( geom_to_wkb( make_point(4,5) ) ) → ett punktgeometriobjekt` Returnerar en geometri som skapats från en Well-Known Binary-representation (WKB).
- `geom_to_wkb( $geometry ) → binär blob som innehåller ett geometriobjekt` Returnerar geometrins Well-Known Binary-representation (WKB) som en binär blob.

Lägger till geom_from_wkb och geom_to_wkb, som motsvarar de befintliga funktionerna geom_from_wkt/geom_to_wkt för geometrier i WKB-format.

Sedan QGIS 3.6 har vi haft bra stöd för binära data i uttryck och fältvärden. Med de här funktionerna kan användare arbeta med binära fält som innehåller geometrier i WKB-format, till exempel med en geometrigenerator som visar de kodade geometrierna.

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Uttrycket is_valid
`is_valid(geom_from_wkt('LINESTRING(0 0, 1 1, 2 2, 0 0)')) → true` Returnerar true om en geometri är giltig, alltså välformad i 2D enligt OGC:s regler

Lägg till funktionen is_valid bland uttrycken. Den återanvänder GEOS is valid och returnerar true om geometrin är giltig, alltså välformad i 2D enligt OGC:s regler.

Funktionen utvecklades av Pete King
### Funktion: Lägg till uttrycksfunktionen datetime_from_epoch (millisekunder sedan epoken)
`datetime_from_epoch(1483225200000) → 2017-01-01T00:00:00` Returnerar ett datum och klockslag utifrån antalet millisekunder som har gått sedan 1970-01-01T00:00:00.000 i koordinerad universell tid (Qt.UTC), omräknat till Qt.LocalTime.

Funktionen utvecklades av Richard Duivenvoorde
### Funktion: Uttrycksfunktionen rotate()
`rotate($geometry, 45, make_point(4, 5)) → geometri roterad 45 grader medurs runt punkten (4, 5)` Returnerar en roterad version av en geometri. Beräkningarna görs i geometrins referenssystem.

Funktionen utvecklades av Raymond Nijssen och Nyall Dawson
### Funktion: Tillåt startvärden för slumptalsfunktioner
- `rand(10, 80, 1) → 30` Returnerar ett slumpmässigt heltal inom intervallet som anges av minimi- och maximivärdet, inklusive gränserna. Om ett startvärde anges blir resultatet alltid detsamma för det startvärdet.
- `randf(10, 80, 1) → 19.37136508087729` Returnerar ett slumpmässigt flyttal inom intervallet som anges av minimi- och maximivärdet, inklusive gränserna. Om ett startvärde anges blir resultatet alltid detsamma för det startvärdet.

Den här funktionen lägger till en valfri startvärdesparameter till rand() och randf(). Det är användbart när resultatet ska vara reproducerbart, till exempel för att tilldela objekt slumpmässiga men fasta färger. Uttrycket color_hsb(rand(0,360,\$id),50,50) ger till exempel alltid samma färg för samma objekt. Vi förbättrar också rand(), som inte fungerade för höga värden (över 32 000), genom att använda Qt:s QRandomGenerator i stället för qrand, som verkar ha föråldrats i Qt 5.11.

Funktionen utvecklades av olivierdalang
### Funktion: Språkstöd för format_date() och to\_{date,datetime,time}()
- `format_date('2012-05-15','d MMMM yyyy','fr') → '15 mai 2012'`
- `format_date('2012-05-15','d MMMM yyyy','it') → '15 maggio 2012'`
- `format_date('2012-05-15','d MMMM yyyy','en') → '15 May 2012'` Formaterar ett datumvärde eller en sträng som en sträng i ett anpassat format. Använder Qt:s datum- och tidsformat. Se QDateTime::toString.

Som standard använder uttrycken programmets språk- och regioninställning. Den valfria språkparametern gör det möjligt att hantera datum som inte motsvarar standardinställningen, till exempel när QGIS på ett engelskspråkigt system ska omvandla en sträng i franskt datumformat till ett datumobjekt.

Den här funktionen utvecklades av Mathieu Pellerin
## Digitalisering
### Funktion: Redigera ogiltiga attribut vid kopiering till ett annat lager
När du kopierar objekt till ett annat lager kan mållagrets villkor, exempelvis krav på värde, vara omöjliga att uppfylla med standardvärden. Då visas en dialogruta där du kan rätta ogiltiga attribut eller uttryckligen bortse från villkoren.

![bild38](images/entries/5bd43dd39955e37ace130038b968550c6fa260c5.gif)

Den här funktionen finansierades av [Amt für Wald und Wild Zug](https://www.zg.ch/behoerden/direktion-des-innern/wald-und-wild)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Funktion: Parallell uppbyggnad av fästcachen
I tidigare versioner av QGIS byggdes cachen för snappningsindexet sekventiellt, och du behövde vänta tills alla lager hade indexerats innan du kunde börja redigera. Tack vare QGIS.orgs bidragsprogram bygger QGIS nu cachen parallellt för varje lager, vilket påskyndar hela processen. Du behöver inte heller vänta på att cachen ska bli klar innan du börjar redigera. Snappningsinformationen visas så snart den är tillgänglig.

![bild39](images/entries/d77958db7175267448d9b94950532dee8b90145c.webp)

Funktionen finansierades av [QGIS.org](https://qgis.org)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Datahantering
### Funktion: Förbättrad DXF-export
Vi har gjort om DXF-exporten för att göra den robustare och ge den nya funktioner.
- Geometrierna exporteras med sina stilar och block används
- Z-koordinaterna för 3D-geometrier bevaras
- Etiketter exporteras med sina förankringspunkter och med hänsyn till vågrät och lodrät justering eller kvadrantinställningar.

Hela DXF-exporten har också förberetts för körning i en tråd. Nu återstår bara ett steg för att kunna köra den i bakgrunden, avbryta en pågående export eller göra den tillgänglig som en bearbetningsalgoritm.

Den här funktionen finansierades av [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-1262910-DE.html)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Formulär och widgetar
### Funktion: Skapa geometriska objekt från relationsredigeraren
Du kan nu skapa ett nytt objekt och digitalisera dess geometri direkt i relationsredigeraren. Det är därmed enklare att lägga till ett geografiskt objekt som är relaterat till det aktuella objektet.

![bild40](images/entries/fe03aefab87464e54b70569e6d05ad09a1b8fae5.gif)

Den här funktionen finansierades av [QWAT user group](http://qwat.org/about/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Förbättrad dialogruta för objektval
I relationsredigerarens komponent kan du länka det aktuella objektet till befintliga objekt. I dialogrutan för objektval väljer du vilka objekt som ska länkas. Tack vare QWAT-användargruppen används nu samma objekturval som i kartvyn, så det är lätt att hitta och välja det objekt du vill länka. Vi har också lagt till möjligheten att filtrera de visade objekten, till exempel efter markerade objekt, objekt som syns på kartan eller objekt som matchar ett uttryck. För detta används samma komponenter som redan finns i attributformuläret.

![bild41](images/entries/a65364e6a48857a8720643c41a3cb17461d9e16a.gif)

Den här funktionen finansierades av [QWAT user group](http://qwat.org/about/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Förbättrat användargränssnitt i formulärdesignern för dra och släpp
Formulärdesignern för dra och släpp har fått flera förbättringar i användargränssnittet
- De två listorna, tillgängliga fält och layoutträdet, är nu synkroniserade. När du väljer en post i den ena markeras motsvarande post i den andra.
- Konfigurationsdialogerna som tidigare öppnades med dubbelklick finns nu i panelen till höger

![bild42](images/entries/5f47cb6311a9bffef94128a703719d709deb995a.gif)

Funktionen finansierades av QGIS.orgs arbete med felrättningar

Den här funktionen utvecklades av [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
## Lagerlegend
### Funktion: Stöd för att visa WMTS-teckenförklaringar i lagerträdet
Vi har lagt till stöd för att visa WMTS-teckenförklaringar direkt i lagerträdet, precis som för WMS.

Exempel:

![imageQ4](https://user-images.githubusercontent.com/1298852/72462785-33351c80-37d2-11ea-98f2-ce0d5221e1f5.png)

Exempel på användningsfall: <https://wmts10.geo.admin.ch/EPSG/2056/1.0.0/WMTSCapabilities.xml>

Den här funktionen utvecklades av [Sandro Mani](https://api.github.com/users/manisandro)
## Analysverktyg
### Funktion: Exportera utjämnade konturlinjer från meshlager
En ny algoritm har lagts till i QGIS analysbiblioteks API för direkt export av konturlinjer och polygoner. Metoden bygger inte på GDAL:s algoritmer utan använder direkt meshlagrets metoder för triangulär interpolation. Den är snabb och ger jämna former som motsvarar bilderna som renderas i QGIS. Du kan prova den nya bearbetningsalgoritmen i Crayfish-verktygslådan.

![bild44](images/entries/044ad55bfb4287026b4e002c46c8687093488d22.webp)

Funktionen finansierades av [Österrikes ministerium för jordbruk, skogsbruk, miljö och vattenförvaltning](https://www.bmlfuw.gv.at)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Stöd för dataset definierade på ytor i QGIS meshkalkylator
Meshkalkylatorn stöder både data på ytor och data på hörn. Du kan också spara resultatet under ett annat namn eller i ett annat format, vilket exempelvis gör det möjligt att arbeta med FLO-2D- eller HEC-RAS-data.

![bild45](images/entries/044d52fe937887854583ecfdc551e73eafb94a41.webp)

Funktionen finansierades av [Österrikes ministerium för jordbruk, skogsbruk, miljö och vattenförvaltning](https://www.bmlfuw.gv.at)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## Bearbetning
### Funktion: Lägg till nya lager i en befintlig GeoPackage-fil
Bearbetningsalgoritmen *Paketera lager* kan nu lägga till nya lager i befintliga GeoPackage-filer. Inaktivera parametern OVERWRITE och ange en befintlig fil.

![bild46](images/entries/35d87f4826aad132de4a0b99ac7c775f6aa9b029.webp)

Den här funktionen finansierades av [BikePlan](https://www.bikeplan.ch/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Fuzzylogik – Gör raster suddigt (linjärt medlemskap)
Algoritmen Fuzzify raster (linjärt medlemskap) är en inbyggd implementation av en suddlogisk algoritm. Den omvandlar ett indataraster till ett suddigt raster och tilldelar värden mellan 0 och 1 enligt en linjär medlemskapsfunktion. Värdet 0 innebär inget medlemskap i den definierade suddiga mängden och värdet 1 innebär fullständigt medlemskap. Däremellan följer rastervärdenas medlemskapsgrad den linjära medlemskapsfunktionen.

![bild47](images/entries/bfb37d710293c252dae11b67b25bdc1431f13815.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Fuzzylogik – Gör raster suddigt (potensmedlemskap)
Algoritmen Fuzzify raster (potensbaserat medlemskap) är en inbyggd implementation av en suddlogisk algoritm. Den omvandlar ett indataraster till ett suddigt raster och tilldelar värden mellan 0 och 1 enligt en potensbaserad medlemskapsfunktion. Värdet 0 innebär inget medlemskap i den definierade suddiga mängden och värdet 1 innebär fullständigt medlemskap. Däremellan följer rastervärdenas medlemskapsgrad den potensbaserade medlemskapsfunktionen.

![bild48](images/entries/7a81ecd4414ee39b37e575863687615c88e9a856.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Fuzzylogik – Gör raster suddigt (litet medlemskap)
Algoritmen Fuzzify raster (litet medlemskap) är en inbyggd implementation av en suddlogisk algoritm. Den omvandlar ett indataraster till ett suddigt raster och tilldelar värden mellan 0 och 1 enligt medlemskapsfunktionen ”small”. Värdet 0 innebär inget medlemskap i den definierade suddiga mängden och värdet 1 innebär fullständigt medlemskap. Däremellan följer rastervärdenas medlemskapsgrad funktionen. Funktionen konstrueras med två användardefinierade indatarastervärden som anger punkten för halvt medlemskap (mittpunkten ger 0,5) och en fördefinierad funktionsspridning som styr hur funktionen stiger.

![bild49](images/entries/2bef948a7b02bd26208ca98e9ddb243d46d104a6.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Fuzzylogik – Gör raster suddigt (stort medlemskap)
Algoritmen Fuzzify raster (stort medlemskap) är en inbyggd implementation av en suddlogisk algoritm. Den omvandlar ett indataraster till ett suddigt raster och tilldelar värden mellan 0 och 1 enligt medlemskapsfunktionen ”large”. Värdet 0 innebär inget medlemskap i den definierade suddiga mängden och värdet 1 innebär fullständigt medlemskap. Däremellan följer rastervärdenas medlemskapsgrad funktionen. Funktionen konstrueras med två användardefinierade indatarastervärden som anger punkten för halvt medlemskap (mittpunkten ger 0,5) och en fördefinierad funktionsspridning som styr hur funktionen stiger.

![bild50](images/entries/10963d11812664a76d4fc3fac72777c34a08c767.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Fuzzylogik – Gör raster suddigt (gaussiskt medlemskap)
Algoritmen Fuzzify raster (gaussiskt medlemskap) är en inbyggd implementation av en suddlogisk algoritm. Den omvandlar ett indataraster till ett suddigt raster och tilldelar värden mellan 0 och 1 enligt den gaussiska medlemskapsfunktionen. Värdet 0 innebär inget medlemskap i den definierade suddiga mängden och värdet 1 innebär fullständigt medlemskap. Däremellan följer rastervärdenas medlemskapsgrad den gaussiska funktionen. Funktionen konstrueras med två användardefinierade indatavärden som anger funktionens mittpunkt (som ger 1) och en fördefinierad funktionsspridning som styr funktionens utbredning.

![bild51](images/entries/58068dc6518a0df20a39df69ea4175f7b196b049.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Fuzzylogik – Gör raster suddigt (närhetsmedlemskap)
Algoritmen Fuzzify raster (närhetsmedlemskap) är en inbyggd implementation av en suddlogisk algoritm. Den omvandlar ett indataraster till ett suddigt raster och tilldelar värden mellan 0 och 1 enligt medlemskapsfunktionen ”near”. Värdet 0 innebär inget medlemskap i den definierade suddiga mängden och värdet 1 innebär fullständigt medlemskap. Däremellan följer rastervärdenas medlemskapsgrad närhetsfunktionen. Funktionen konstrueras med två användardefinierade indatavärden som anger närhetsfunktionens mittpunkt (som ger 1) och en fördefinierad funktionsspridning som styr dess utbredning.

![bild52](images/entries/a4873da4c5e782a14caaa02f279ef92ba5bf5a38.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Portera algoritmen för förtätning efter antal till C++
Vi flyttade algoritmen Densify by count till C++ för att öka hastigheten jämfört med den tidigare Python-implementationen. Den nya algoritmen gör också parametern för antal dynamisk, så att den kan styras med uttryck eller fältvärden.

![bild53](images/entries/680eb97f65d08de5541f4b1f5ac4425f45988cc2.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Portera algoritmen för slumpmässiga punkter i utbredning till C++
Vi flyttade algoritmen Random points in extent till C++. Det ökar hastigheten jämfört med den tidigare Python-implementationen. Den nya algoritmen har också en avancerad parameter för det högsta antalet försök att placera slumpmässiga punkter med ett visst minsta avstånd mellan alla punkter.

![bild54](images/entries/c452431d9a2cd9f9f76869cf98e09e18bf2a81a4.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Algoritm för linjetäthet
En inbyggd algoritm beräknar nu linjernas täthet som raster utifrån en sökradie och linjernas vikter inom radien. Algoritmen porterades för att ge QGIS fler av funktionerna i ArcGIS Spatial Analyst.

![bild55](images/entries/b28bbe3d5129ccc5dd61585dc1a9e31383a59c6f.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Funktion: Ny algoritm ”Reparera shapefil”
Vi har lagt till en algoritm som använder GDAL för att reparera shapefiler vars .SHX-fil saknas eller är skadad.

![bild56](images/entries/c3a6a174187284126ea0af289614505ab8c0c593.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Lägg till algoritmen ”Identifiera ändringar i datamängd”
Algoritmen jämför två vektorlager och avgör vilka objekt som är oförändrade, tillagda eller borttagna. Den är avsedd för jämförelser av två versioner av samma dataset.

När objekt jämförs jämförs geometrin hos originalen med geometrin hos de reviderade objekten. Beroende på inställningen Geometry Comparison Behavior görs antingen en exakt jämförelse, där geometrierna måste ha samma antal noder i samma ordning, eller en rent topologisk jämförelse, där geometrier betraktas som lika om alla deras ingående kanter överlappar. Linjer med samma nodlägen men motsatt riktning betraktas exempelvis som lika vid topologisk jämförelse. Då jämförs inga eventuella z- eller m-värden.

Som standard jämförs alla attribut. Om du ändrar parametern för vilka attribut som ska matchas jämförs bara de valda attributen. Då kan du exempelvis ignorera en tidsstämpel eller ett ID-fält som förväntas ändras mellan versionerna.

Om objekt i original- eller revisionslagret saknar geometri måste du se till att välja en unik uppsättning attribut för jämförelsen av dessa objekt. Annars visas varningar och resultaten kan bli missvisande.

Algoritmen skapar tre lager. Det första innehåller alla objekt som betraktas som oförändrade mellan revisionerna, det andra de objekt som tagits bort från originallagret och saknas i det reviderade lagret och det tredje de objekt som lagts till i det reviderade lagret och saknas i originallagret.

![bild57](images/entries/e38dcea12e1198341eb9f0bd45a33ebf7eda390b.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Nytt läge för ”Sammanfoga attribut efter position” som bara hämtar attribut från det matchande objekt som har störst överlappande yta
Det gör det enkelt att sammanfoga polygoner med polygoner när du förväntar dig en enda matchning och vill undvika objekt som bara vidrör varandra eller vars polygoner bara överlappar en liten remsa.

![bild58](images/entries/27b8e5e11deca93ffade31b86edc712ce918d179.webp)

Den här funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Inbyggd algoritm för affin transformering av vektorer
Jämfört med GRASS/SAGA-versionerna har den följande fördelar:
- Fullständigt stöd för Z- och M-värden samt böjda geometrier utan att kurvor går förlorade
- Fungerar med alla inbyggda datatyper utan formatkonvertering
- Stöder dynamiska, datadefinierade parametrar per objekt för förskjutning, skalning och rotation
- Tillåter transformering och skalning av både Z- och M-värden när de finns
- Stöder redigering på plats

![bild59](images/entries/1bfee3c2e208ecca6c235d96f83966ec808a0b1c.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till algoritmen gdal_viewshed
Gör det nya verktyget gdal_viewshed tillgängligt i verktygslådan för bearbetning. Observera att detta kräver GDAL \>= 3.1.

Den här funktionen utvecklades av Alexander Bruy
## Bläddrare
### Funktion: Anpassa vilka objekt som visas i webbläsaren
Lägg till anpassning av objekten som visas i webbläsarpanelen i dialogrutan Anpassa gränssnittet. Du kan dölja vissa rotobjekt i panelen, till exempel Favoriter, PostGIS-leverantören, MSSQL, Oracle och Volymer.

![bild60](images/entries/5e8e9037420b83cd44d4e1994d4119e4ae92c8aa.webp)

Den här funktionen finansierades av [Limerick City and County Council](https://www.limerick.ie/council)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Visa HTML-filer i webbläsarpanelen
Filer med ändelsen .htm eller .html kan nu visas och öppnas från webbläsarpanelen. De används ofta för att dokumentera datafiler eller kartprojekt.

![bild61](images/entries/0db8930d20ca6f2fbf5b29593afdcf59e1af8d1e.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Visa åtgärden ”Öppna dokument …” i webbläsaren
När du högerklickar på vissa filer i webbläsaren kan du öppna dem med standardprogrammet för filtypen.

PDF-filer öppnas exempelvis i den externa standardläsaren för PDF.

Fungerar med PDF, ODS, XLS(X), CSV, TXT, PNG, JPEG, TIFF och SVG. Andra typer kräver troligen mer arbete eftersom de inte visas i webbläsaren ännu.

![bild62](images/entries/447f201d2342a64912bbef1e1d0aa3ebb8963ae4.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Anpassa objekten som visas i webbläsaren
Du kan nu anpassa vilka objekt som visas i webbläsaren. I dialogrutan Anpassa gränssnittet kan du dölja vissa rotobjekt i webbläsarpanelen, till exempel Favoriter eller PostGIS-leverantören.

![Skärmbild 2020-01-09 at 09 17 05](https://user-images.githubusercontent.com/804608/72050388-466f5600-32c1-11ea-94f5-092cc8471243.png)

Funktionen finansierades av Limerick City and County Council

Den här funktionen utvecklades av [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Funktion: Lägg till åtgärden Uppdatera för OGC-tjänster
Du kan nu uppdatera OGC-tjänster i webbläsaren. Skärmbilden nedan visar ett exempel för WMS/WMTS-anslutningar:

![OGCrefreshonaction](https://user-images.githubusercontent.com/2663775/71974919-cfd04b00-3223-11ea-834d-ff016c70a8c6.gif)

Den här funktionen utvecklades av [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
## Dataleverantörer
### Funktion: Ändrad ikon för WMTS-lagersamlingar
Ikonen för WMTS-lagersamlingar föreställde tidigare ett databasschema i stället för något som var kopplat till WMTS. Nu används en allmän WMS-ikon.

Funktionen finansierades av [Kartoza](http://kartoza.com/)

Funktionen utvecklades av [Samweli Mwakisambwe](http://samweli.github.io/)
### Funktion: Egenskapen Metadata-URL har lagts till på metadatafliken för WMS-, WMTS- och WCS-tjänster
Funktionen finansierades av [Kartoza](http://kartoza.com/)

Funktionen utvecklades av [Samweli Mwakisambwe](http://samweli.github.io/)
### Funktion: Hämta och visa dimensionsmetadata för WMS-lager
![bild65](images/entries/d058ac6b89a8d06169b06580843967ad26e1ef54.webp)

Funktionen finansierades av [Kartoza](http://kartoza.com/)

Funktionen utvecklades av [Samweli Mwakisambwe](http://samweli.github.io/)
### Funktion: Lägg till åtgärden Uppdatera för OGC-tjänster
![bild66](images/entries/7ce331ee78be7f8b0693c653ecc58916d70a1a92.gif)

Funktionen finansierades av [Kartoza](http://kartoza.com/)

Funktionen utvecklades av [Samweli Mwakisambwe](http://samweli.github.io/)
### Funktion: Staplade 3D-meshlager
MDAL och QGIS stöder nu tredimensionella staplade meshytor, särskilt i formatet TUFLOW-FV. I den här utgåvan väljer du en lämplig medelvärdesmetod i QGIS och kan sedan bläddra i data som i andra tvådimensionella dataset.

![bild67](images/entries/dc3d85153d9bcecdf7ebbc6433c7cb40319e00dd.webp)

Funktionen finansierades av [TUFLOW](http://www.tuflow.com)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Rätta flera problem med shapefilers teckenkodning
Det här rättar den hantering av shapefilers teckenkodning som har orsakat problem i QGIS i flera år.

Se diskussionen på
- [#21264](https://github.com/qgis/QGIS/issues/21264)
- <http://osgeo-org.1560.x6.nabble.com/Shapefile-with-file-cpg-codepage-td5275106.html>
- <http://osgeo-org.1560.x6.nabble.com/QGIS-ignore-the-cpg-files-when-loading-shapefiles-td5348021.html>

(och andra!)

Problemet var att vi hade två olika kodvägar för avkodning av attribut, antingen på GDAL:s sida eller på QGIS sida. Tyvärr är de två oförenliga, och på grund av GDAL:s API kan vi inte förena metoderna. (Mer teknisk information finns i incheckningsloggen!)

Nu gör vi därför följande:
- vi avkodar alltid på QGIS-sidan. Det gör att användaren kan åsidosätta den teckenkodning som anges i shapefilen, eftersom den ofta är felaktig!
- Vi använder en portning av GDAL:s logik för att identifiera shapefilers kodning (den exponeras inte i GDAL:s API, så den fick implementeras på nytt här). Som standard läses shapefiler enligt den inbäddade kodningsinformationen från CPG-filer eller DBF-filens LDID-information
- Vi tar helt bort det förvirrande och felaktiga alternativet ”Ignorera shapefilens kodningsdeklaration”, som inte längre behövs – användare kan alltid ändra shapefilslagrens teckenkodning manuellt vid behov
- Visa alltid den identifierade inbäddade teckenkodningen i lageregenskaperna i stället för att alltid visa ”UTF-8” när den inbäddade informationen används

Det här bör ge en bra avvägning. Shapefiler läses som standard med rätt kodning, samtidigt som användare vid behov kan åsidosätta den för varje lager.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Stöd för redigering av kurvtyper från Oracle
I tidigare QGIS-versioner gick det inte att redigera vissa geometrityper från en Oracle-databas. Nu stöds redigering av följande typer:
- CircularString(Z)
- CompoundCurve(Z)
- MultiCurve(Z)
- CurvePolygon(Z)
- MultiSurface(Z)

Funktionen finansierades av Lille Métropole

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Stöd för MBTiles-raster i WMS-leverantören
WMS-leverantören har fått stöd för plattsatta rasterkartor i MBTiles. Därmed används samma kodvägar som för WMTS- och XYZ-plattor. Fördelarna är bland annat
- korrekt skalning av plattor på bildskärmar med hög dpi
- bättre bild när du inte zoomat till plattornas ursprungliga upplösning. WMS-leverantören använder jämn skalning medan GDAL som standard använder närmaste granne.
- kartrutor visas under renderingen (med GDAL är kartan tom tills allt har lästs in)
- det går att använda dockningspanelen med skalreglaget för plattor
- snabbare, främst eftersom färre plattor läses in på skärmar med hög dpi

Funktionen utvecklades av [Martin Dobias](https://api.github.com/users/wonder-sk)
### Funktion: Inbyggd dataleverantör för PostGIS-raster
En dataleverantör för PostGIS-raster har implementerats i QGIS kärna. Plattorna cachas i arbetsminnet.

Funktionen finansierades av Christmas Holidays Inc.

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Visa dimensionsmetadata i WMS-lagrens metadata
![wms-ttimelayermetadataqgis](https://user-images.githubusercontent.com/2663775/71542497-37f77500-2978-11ea-854b-d9a9ca2d6c77.png)

Den här funktionen utvecklades av [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
### Funktion: Fler metoder för medelvärdesbildning av 3D-mesh
QGIS innehåller nu flera metoder för att beräkna medelvärden i meshlager (se [relaterad QEP](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/158) och [TUFLOW-dokumentationen](https://fvwiki.tuflow.com/index.php?title=Depth_Averaging_Results) för en beskrivning av metoderna).
- SingleLevelAverageMethod (överst)
- SingleLevelAverageMethod (nederst)
- MultiLevelsFromTopAveragingMethod
- MultiLevelsFromBottomAveragingMethod
- SigmaAveragingMethod
- DepthAveragingMethod
- HeightAveragingMethod
- ElevationAveragingMethod

![Skärmbild 2019-12-19 at 13 59 47](https://user-images.githubusercontent.com/804608/71175509-068bf480-2268-11ea-9d60-adad896912e2.png)

Den här funktionen utvecklades av [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Funktion: Leverantör för OGC API – Features
Den nya leverantören är en klientbaserad implementation av den nyligen antagna specifikationen [OGC API – Features – Part 1: Core](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html), tidigare kallad WFS3. Den är integrerad i WFS-leverantörens grafiska gränssnitt och använder dess grundläggande mekanismer för att hämta objekt i bakgrunden i sidindelade omgångar och lagra redan hämtade objekt i en lokal cache. Det ger smidigare interaktiv användning av datamängderna.

![bild70](images/entries/d74a13f520336e0c2e44469ee4e527188e2466de.webp)

Den här funktionen finansierades av [Planet](https://planet.com)

Den här funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com)
## QGIS Server
### Funktion: QGIS utvecklingsserverprogram
**QGIS utvecklingsserver för HTTP**

Det här är ett litet fristående kommandoradsprogram som tillhandahåller en minimal HTTP-utvecklingsserver för QGIS Server.

Det kan vara användbart när du utvecklar och testar QGIS Server-projekt, moduler och insticksprogram utan en fullständig webbserver med FCGI.

![qgismapserver](https://user-images.githubusercontent.com/142164/73081781-84c36280-3ec8-11ea-9285-ab4c41e3082c.gif)
``` bash
Usage: qgis\_mapserver [options] [address:port]
QGIS Development Server

Options:
-h, --help Displays this help.
-v, --version Displays version information.
-l Sets log level (default: 0)
0: INFO
1: WARNING
2: CRITICAL
-p Path to a QGIS project file (*.qgs or* .qgz),
if specified it will override the query string MAP argument
and the QGIS\_PROJECT\_FILE environment variable

Arguments:
addressAndPort Listen to address and port (default: "localhost:8000")
address and port can also be specified with the environment
variables QGIS\_SERVER\_ADDRESS and QGIS\_SERVER\_PORT
```
Exempel på utdata:

`bash QGIS Development Server listening on http://localhost:8000 CTRL+C to exit 127.0.0.1 [lun gen 20 15:16:41 2020] 5140 103ms "GET /wfs3/?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 3298 2ms "GET /wfs3/static/jsonFormatter.min.js HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1678 3ms "GET /wfs3/static/jsonFormatter.min.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1310 5ms "GET /wfs3/static/style.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:43 2020] 4285 13ms "GET /wfs3/collections?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200`

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Lägg till serverparametrarna NO_MTEXT och FORCE_2D för DXF-export
QGIS Server stöder nu de nya parametrarna `NO_MTEXT` och `FORCE_2D` för att styra text- och linjesymboliken i genererade DXF-filer. Parametrarna har lagts till i GetDxf-anropet.

Funktionen utvecklades av [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funktion: Lägg till JSON-stöd för WMS GetLegendGraphic
Den här funktionen ger stöd för GetLegendGraphic-svar kodade som JSON. Den bygger på tidigare arbete av \@pblottiere, som lade till QgsLegendRenderer::exportLegendToJson för just detta ändamål.

En GetLegendGraphic-begäran med FORMAT=image/png ger exempelvis bilden

![bild72](https://user-images.githubusercontent.com/76594/64876231-fbb13a80-d64e-11e9-83e5-120fb1bc0ea8.png)

ger följande med FORMAT=application/json

Ikonbilden är kodad i base64 och kan visas direkt på en webbsida.

Funktionen utvecklades av Éric Lemoine
## Programmerbarhet
### Funktion: Gör metoder för formdigitalisering tillgängliga i QgisInterface
Åtgärderna som startar ritverktygen var inte tillgängliga i API:et. För att anropa ett av verktygen behövde du återskapa klasser. Ett anrop som `qgis.utils.iface.actionCircleCenterPoint().trigger()` gör det därför enklare att styra verktyget från kod.

Funktionen finansierades av QWAT/QGEP-gruppen

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Viktiga rättningar
### Funktion: Felrättningar av Stephen Knox
| Felrubrik | URL till ärende (om rapporterat) | URL till PR eller commit |----|----|----| | Tillåt redigering av JSON-fält i Postgres från textredigerarens komponent | [#29361](https://github.com/qgis/QGIS/issues/29361) | [#30758](https://github.com/qgis/QGIS/pull/30758)

Funktionen utvecklades av Stephen Knox
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Gruppen ”Senaste” visas inte när dialogrutan ”Markera med uttryck” öppnas | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) |
| QGIS Server hittar inte shapefilen och försöker öppna en absolut sökväg i stället för en relativ sökväg | [#33200](https://github.com/qgis/QGIS/issues/33200) | [PR #33925](https://github.com/qgis/QGIS/pull/33925) | Riskabelt |
| Orapporterat: Felaktig länk på serverns WFS3-sida för objekt, med för många snedstreck | inte rapporterat | [PR #33926](https://github.com/qgis/QGIS/pull/33926) | Riskabelt |
| QGIS skannar rastertabeller när det ansluter till PostGIS | [#33885](https://github.com/qgis/QGIS/issues/33885) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| Formateringsproblem på informationsfliken i lageregenskaperna | [#33862](https://github.com/qgis/QGIS/issues/33862) | [PR #33955](https://github.com/qgis/QGIS/pull/33955) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Det går inte att ange minimi- och maximivärden som decimaltal i rastersymbologin i QGIS för Linux | [#33859](https://github.com/qgis/QGIS/issues/33859) | Fungerar för mig i den aktuella huvudgrenen |  |
| QgsVectorLayer readStyle läser inte in skalbaserad synlighet | [#33840](https://github.com/qgis/QGIS/issues/33840) | [PR #33987](https://github.com/qgis/QGIS/pull/33987) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Kategoriserad symbolisering fungerar inte för bigint-kolumner i QGIS | [#33585](https://github.com/qgis/QGIS/issues/33585) | [PR #33992](https://github.com/qgis/QGIS/pull/33992) | [PR #34290](https://github.com/qgis/QGIS/pull/34290) |
| QGIS kan inte tillämpa stilfiler på raster | [#29427](https://github.com/qgis/QGIS/issues/29427) | Ingen ändring krävs, men undersökningen fortsätter |  |
| Kopiering och inklistring av objekt fungerar inte korrekt för MultiLineStringZ | [#33977](https://github.com/qgis/QGIS/issues/33977) | Fungerar för mig i den aktuella huvudgrenen |  |
| Formulärredigeringen visar och sparar råa standardvärden från GeoPackage, SpatiaLite eller SQLite | [#33383](https://github.com/qgis/QGIS/issues/33383) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| Det går inte att avmarkera lager i ordningspanelen | [#33854](https://github.com/qgis/QGIS/issues/33854) | [PR #34015](https://github.com/qgis/QGIS/pull/34015) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| PostgreSQL:s identitetskolumn identifieras inte korrekt | [#29560](https://github.com/qgis/QGIS/issues/29560) | [PR #34017](https://github.com/qgis/QGIS/pull/34017) | [PR #34291](https://github.com/qgis/QGIS/pull/34291) |
| SpatiaLite-leverantören känner inte igen primärnycklar med automatisk uppräkning när tabelldefinitionen använder gravtecken | [#34085](https://github.com/qgis/QGIS/issues/34085) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| QGIS kraschar när jag klickar på knappen ”Hantera kartteman” | [#33295](https://github.com/qgis/QGIS/issues/33295) | [PR #34090](https://github.com/qgis/QGIS/pull/34090) | [PR #34098](https://github.com/qgis/QGIS/pull/34098) |
| QGIS Server – WMS-anropet GetPrint misslyckas med ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | Fungerar för mig i den aktuella huvudgrenen |  |
| QGIS 3.10.2 ersätter 0 med NULL | [#34118](https://github.com/qgis/QGIS/issues/34118) | [PR #34152](https://github.com/qgis/QGIS/pull/34152) | [PR #34292](https://github.com/qgis/QGIS/pull/34292) |
| Inkonsekvent användning och visning av NULL-värden | [#28643](https://github.com/qgis/QGIS/issues/28643) | [PR #34157](https://github.com/qgis/QGIS/pull/34157) | [PR #34293](https://github.com/qgis/QGIS/pull/34293) |
| DB Manager i 3.11 Master kan inte ansluta till en databas med PostGIS aktiverat | [#34132](https://github.com/qgis/QGIS/issues/34132) | [PR #34171](https://github.com/qgis/QGIS/pull/34171) | Ej tillämpligt |
| QGIS följer inte OGC:s riktlinjer för KVP-parametrar | [#34148](https://github.com/qgis/QGIS/issues/34148) | [PR #34175](https://github.com/qgis/QGIS/pull/34175) | [PR #34294](https://github.com/qgis/QGIS/pull/34294) |
| QGIS 3.10 hittar inte primärnyckeln för PostgreSQL-vyer | [#34167](https://github.com/qgis/QGIS/issues/34167) | [PR #34179](https://github.com/qgis/QGIS/pull/34179) | [PR #34295](https://github.com/qgis/QGIS/pull/34295) |
| När ett tillfälligt lager dupliceras ignoreras tillagda fält | [#34134](https://github.com/qgis/QGIS/issues/34134) | [PR #34199](https://github.com/qgis/QGIS/pull/34199) | [PR #34203](https://github.com/qgis/QGIS/pull/34203) |
| QGIS Masters projekt-XML är ogiltig | [#34218](https://github.com/qgis/QGIS/issues/34218) | [PR #34219](https://github.com/qgis/QGIS/pull/34219) | [PR #34297](https://github.com/qgis/QGIS/pull/34297) |
| Villkorsstyrd formatering av hela rader tillämpas på fel rader | [#34122](https://github.com/qgis/QGIS/issues/34122) | [PR #34305](https://github.com/qgis/QGIS/pull/34305) | [PR #34315](https://github.com/qgis/QGIS/pull/34315) |
| Ett fel i filteruttrycket ger resultatet true | [#34259](https://github.com/qgis/QGIS/issues/34259) | [PR #34309](https://github.com/qgis/QGIS/pull/34309) | [PR #34512](https://github.com/qgis/QGIS/pull/34512) |
| Fält förskjuts när ett lager med ett FID-attribut importeras till GeoPackage | [#32927](https://github.com/qgis/QGIS/issues/32927) | [PR #32934](https://github.com/qgis/QGIS/pull/32934) | Ej tillämpligt |
| ”Dela objekt” för PostGIS-lager går långsamt sedan version 3.6 | [#34326](https://github.com/qgis/QGIS/issues/34326) | Stängt: Felet kan inte återskapas med något av de flera angivna dataseten |  |
| Det går inte att lägga till eller spara mer än en post eller ett objekt i ett SpatiaLite-lager eller en tabell | [#34379](https://github.com/qgis/QGIS/issues/34379) | [PR #34423](https://github.com/qgis/QGIS/pull/34423) | [PR #34513](https://github.com/qgis/QGIS/pull/34513) |
| QGIS kraschar när ”Standardvärde” ändras i lageregenskaperna för ett tillfälligt punktlager efter redigering av ett objekt | [#34404](https://github.com/qgis/QGIS/issues/34404) | [PR #34428](https://github.com/qgis/QGIS/pull/34428) | [PR #34514](https://github.com/qgis/QGIS/pull/34514) |
| Rasterkalkylatorn omvandlar en rad pixlar till pixlar utan data | [#34435](https://github.com/qgis/QGIS/issues/34435) | [PR #34460](https://github.com/qgis/QGIS/pull/34460) | [PR #34511](https://github.com/qgis/QGIS/pull/34511) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Funktion: Felrättningar av Sandro Santilli
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Filer i kodförrådet ändras av `make check` | [#25830](https://github.com/qgis/QGIS/issues/25830) |  |  |
| Körningar av testsviten lämnar hundratals kataloger i ~/.local/share | [#34185](https://github.com/qgis/QGIS/issues/34185) | [Incheckning 96a7fb8](https://github.com/qgis/QGIS/commit/96a7fb8f5acf3a278919f88c7c5abc4d20b8b6c2) | Ej tillämpligt |
| Sluta använda den föråldrade konstruktorn QgsCoordinateReferenceSystem | [PR #34186](https://github.com/qgis/QGIS/pull/34186) | [Incheckning b4fa419](https://github.com/qgis/QGIS/commit/b4fa419f7654ea7d1bce666b99f0534c415d8634) | Ej tillämpligt |
| Sök efter pointcloud enbart i dess installerade tilläggsschema | [#33509](https://github.com/qgis/QGIS/issues/33509) | [Incheckning 1f44b29](https://github.com/qgis/QGIS/commit/1f44b29933bff3b8806bba75b761dd47b6c349c8) | Ej tillämpligt |
| QGIS 3.10 kan inte läsa in en PostGIS-tabell på macOS Catalina | [#32558](https://github.com/qgis/QGIS/issues/32558) | [Incheckning d15ce6b](https://github.com/qgis/QGIS/commit/d15ce6b4c30f9faed8b818c575d6b729192fa064) | [Incheckning a06b164](https://github.com/qgis/QGIS/commit/a06b164b5465ee7a0f8509e737d7c71ea7c166db) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av Sandro Santilli
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Krasch vid tillämpning av ett felaktigt filter på ett OAFeat-lager | [#33878](https://github.com/qgis/QGIS/issues/33878) | [PR #33927](https://github.com/qgis/QGIS/pull/33927) | [PR #33958](https://github.com/qgis/QGIS/pull/33958) |
| Oracle-leverantören: Rätta kompilatorvarningar | - | [PR #33930](https://github.com/qgis/QGIS/pull/33930) | - |
| Det går inte att importera en 3D-vektor till en SpatiaLite-datakälla, men det fungerar för GPKG | [#33883](https://github.com/qgis/QGIS/issues/33883) | [PR #33938](https://github.com/qgis/QGIS/pull/33938) | [PR #33945](https://github.com/qgis/QGIS/pull/33945) |
| [Oracle] Åtgärda MultiSurface med rak polygon | - | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | Inte genomförbart |
| Geometrier i Oracle-tabellen underkänns av kontrollen sdo_geom.validate_geometry_with_context(..) | [#29085](https://github.com/qgis/QGIS/issues/29085) | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | Inte genomförbart |
| QGIS WFS / OGC API – Features visar inte attribut av listtyp på rätt sätt | [#33758](https://github.com/qgis/QGIS/issues/33758) | [PR #33983](https://github.com/qgis/QGIS/pull/33983) | Ej tillämpligt |
| Teckenförklaringen orsakar en krasch | [#32913](https://github.com/qgis/QGIS/issues/32913) | [PR #34004](https://github.com/qgis/QGIS/pull/34004) | [PR #34063](https://github.com/qgis/QGIS/pull/34063) |
| Enhetsinställningen för ritningseffekter sparas inte | [#34089](https://github.com/qgis/QGIS/issues/34089) | [PR #34135](https://github.com/qgis/QGIS/pull/34135) | [PR #34151](https://github.com/qgis/QGIS/pull/34151) |
| Felaktig georeferering av OZI .map-filen | [#34299](https://github.com/qgis/QGIS/issues/34299) | [GDAL-incheckning](https://github.com/OSGeo/gdal/commit/7bedf61bbb8d8c331642b44f30c083abb43f4085) | - |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ta bort överflödig text på knapparna i layoutens verktygsfält | [#30161](https://github.com/qgis/QGIS/issues/30161) | [PR #33912](https://github.com/qgis/QGIS/pull/33912) |  |
| Det går inte att klistra in ett lager i ett tomt projekt | [#26710](https://github.com/qgis/QGIS/issues/26710) | [PR #33961](https://github.com/qgis/QGIS/pull/33961) | [PR #33965](https://github.com/qgis/QGIS/pull/33965) |
| Databashanteraren: Dialogrutan Skapa lager bör stängas eller tömmas när det nya lagret har skapats | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #33910](https://github.com/qgis/QGIS/pull/33910) |  |
| Två olika standardkortkommandon för panelen för lagerstilar (F7 och Ctrl+3) | [#26696](https://github.com/qgis/QGIS/issues/26696) | [PR #33984](https://github.com/qgis/QGIS/pull/33984) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av Alexander Bruy
### Funktion: Felrättningar av Paul Blottiere
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Rättar kompileringen på Arch Linux | Ej rapporterat | [PR #34110](https://github.com/qgis/QGIS/pull/34110) | [PR #34146](https://github.com/qgis/QGIS/pull/34146) |

| Flytta etiketter fungerar inte med GPKG i QGIS 3.4 | [#30408](https://github.com/qgis/QGIS/issues/30408) | Stängt (fungerar i huvudgrenen och 3.10) | - |

| Hjälplagring kan inte användas i ett lager som inte är redigerbart | [#30376](https://github.com/qgis/QGIS/issues/30376) | Återkoppling (fungerar i huvudgrenen och 3.10) | - |

| Fälten för datadefinierade alternativ för etikettbuffert är inte angivna och bufferten renderas inte i kartvyn | [#28544](https://github.com/qgis/QGIS/issues/28544) | [PR #34153](https://github.com/qgis/QGIS/pull/34153) | riskfyllt |

| QGIS läser inte in inbäddade lager när projekt öppnas | [#34060](https://github.com/qgis/QGIS/issues/34060) | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Inbäddade lager dupliceras efter öppning | Ej rapporterat | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Höj loggnivån för serverundantag | [Diskuterat på qgis-developers-listan](https://lists.osgeo.org/pipermail/qgis-developer/2020-February/060108.html) | [PR #34256](https://github.com/qgis/QGIS/pull/34256) | [PR #34539](https://github.com/qgis/QGIS/pull/34539) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Paul Blottiere](https://hytech-imaging.fr/)
### Funktion: Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Krasch med relationer | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34255](https://github.com/qgis/QGIS/pull/34255) | - |
| Krasch med relationer, version 2 | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34403](https://github.com/qgis/QGIS/pull/34403) | Klart |
| Rätta rendering av kartlageråtgärder i attributtabellen | Ej rapporterat | [PR #34266](https://github.com/qgis/QGIS/pull/34266) | Klart |
| Förbättringar av dra och släpp (synkronisera markeringar) | [#28570](https://github.com/qgis/QGIS/issues/28570) | [PR #34411](https://github.com/qgis/QGIS/pull/34411) | Återstår det något? |
| Förbättringar av dra och släpp (konfiguration av behållare) | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34433](https://github.com/qgis/QGIS/pull/34433) |  |
| Förbättringar av dra och släpp (visa utan dubbelklick) | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34479](https://github.com/qgis/QGIS/pull/34479) |  |
| Inaktivera automatisk panorering och skalning vid bläddring i attributtabellen när bara synliga objekt visas | [#34486](https://github.com/qgis/QGIS/issues/34486) | [PR #34493](https://github.com/qgis/QGIS/pull/34493) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Fästning och nodpunktsverktyget fungerar inte för vissa lager om fästning var aktiverad vid inläsning | [#33449](https://github.com/qgis/QGIS/issues/33449) | [PR #33757](https://github.com/qgis/QGIS/pull/33757) | Ej tillämpligt |
| Det går inte att fästa i ett nytt projekt med ett nytt lager | [#32969](https://github.com/qgis/QGIS/issues/32969) | Dubblett | - |
| Nodpunktsverktygets cache uppdateras inte efter ändringar i linjeobjekt | [#33947](https://github.com/qgis/QGIS/issues/33947) | Åtgärdas inte | - |
| ”Fyll ring” utlöser inte rätt beräkning av arean i uttrycket ”Standardvärde” | [#32377](https://github.com/qgis/QGIS/issues/32377) | Stängt (rättat i 3.10 och Master) | - |
| ”Visa objektformulär” öppnar fel objekt eller post | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | Att göra |
| setFilterExpression och QGIS Filter ger olika resultat | [#33454](https://github.com/qgis/QGIS/issues/33454) | Stängt (inte ett QGIS-problem) | - |
| Krasch vid användning av Oracle-vyer där primärnyckeln är definierad som number utan precision | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | Att göra |
| WCS-klienten slutade fungera för en viss tjänst vid övergången från 2.18 till 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | Att göra |
| Krasch i testet för relationsreferenser | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Julien Cabieces](https://www.oslandia.com/)
### Funktion: Felrättningar av Bertrand Rix
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Fästning och nodpunktsverktyget fungerar inte för vissa lager om fästning var aktiverad vid inläsning | [#33449](https://github.com/qgis/QGIS/issues/33449) | [PR #33757](https://github.com/qgis/QGIS/pull/33757) | Ej tillämpligt |
| Det går inte att fästa i ett nytt projekt med ett nytt lager | [#32969](https://github.com/qgis/QGIS/issues/32969) | Dubblett | - |
| Nodpunktsverktygets cache uppdateras inte efter ändringar i linjeobjekt | [#33947](https://github.com/qgis/QGIS/issues/33947) | Åtgärdas inte | - |
| ”Fyll ring” utlöser inte rätt beräkning av arean i uttrycket ”Standardvärde” | [#32377](https://github.com/qgis/QGIS/issues/32377) | Stängt (rättat i 3.10 och Master) | - |
| ”Visa objektformulär” öppnar fel objekt eller post | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | Att göra |
| setFilterExpression och QGIS Filter ger olika resultat | [#33454](https://github.com/qgis/QGIS/issues/33454) | Stängt (inte ett QGIS-problem) | - |
| Krasch vid användning av Oracle-vyer där primärnyckeln är definierad som number utan precision | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | Att göra |
| WCS-klienten slutade fungera för en viss tjänst vid övergången från 2.18 till 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | Att göra |
| Krasch i testet för relationsreferenser | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Bertrand Rix](https://www.oslandia.com/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Avsluta linjen med en vertex vid redigering | [#32359](https://github.com/qgis/QGIS/issues/32359) | [PR #34217](https://github.com/qgis/QGIS/pull/34217) | [PR #34285](https://github.com/qgis/QGIS/pull/34285) |
| Rätta länkningen till GRASS på FreeBSD | Rapporterat på FreeBSD:s e-postlista | [PR #34088](https://github.com/qgis/QGIS/pull/34088) | [PR #34238](https://github.com/qgis/QGIS/pull/34238) |
| [Regelbundna former] Tillåt att ett klick ångras vid digitalisering av nya objekt | [#25597](https://github.com/qgis/QGIS/issues/25597) | [PR #34080](https://github.com/qgis/QGIS/pull/34080) | [PR #34302](https://github.com/qgis/QGIS/pull/34302) |
| Ta bort tillagd brytpunkt med Lägg till cirkelsträng | [#29688](https://github.com/qgis/QGIS/issues/29688) | [PR #34058](https://github.com/qgis/QGIS/pull/34058) | [PR #34301](https://github.com/qgis/QGIS/pull/34301) |
| Gummibandsvisningen fungerar inte korrekt vid digitalisering med ”Former” i ett roterat kartfönster | [#33287](https://github.com/qgis/QGIS/issues/33287) | Dubblett |  |
| Digitalisering: LineStringZ ärver inte Z-koordinater från punkter om linjen börjar med fästning mot en punkt utan Z-koordinat | [#33201](https://github.com/qgis/QGIS/issues/33201) | [PR #33642](https://github.com/qgis/QGIS/pull/33642) | [PR #33951](https://github.com/qgis/QGIS/pull/33951) |
| Delning av objekt får QGIS 3.4.6 att krascha | [#33408](https://github.com/qgis/QGIS/issues/33408) | Redan rättat |  |
| Åtgärdar algoritmen för minsta orienterade begränsningsruta | [#33532](https://github.com/qgis/QGIS/issues/33532) | [PR #34334](https://github.com/qgis/QGIS/pull/34334) | [PR #34338](https://github.com/qgis/QGIS/pull/34338) |
| Fel i vinkeln som orientedMinimumBoundingBox() returnerar | [#31371](https://github.com/qgis/QGIS/issues/31371) | Stängt på grund av utebliven återkoppling |  |
| Åtgärdar bygget med txt2tags \>= 3.5 | Rapporterat direkt av FreeBSD:s QGIS-underhållare | [PR #34377](https://github.com/qgis/QGIS/pull/34377) | [PR #34389](https://github.com/qgis/QGIS/pull/34389) |
| Rätta identifieringsmenyn när ett uttryck används som visningsnamn | inte rapporterat | [PR #34361](https://github.com/qgis/QGIS/pull/34361) | [PR #34402](https://github.com/qgis/QGIS/pull/34402) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Loïc Bartoletti](https://www.oslandia.com/)
### Funktion: Felrättningar av Sebastien Peillet
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Förlängning av linjer fungerar inte i CompoundCurvedZ-lager | [#32080](https://github.com/qgis/QGIS/issues/32080) | [PR #34055](https://github.com/qgis/QGIS/pull/34055) |  |
| Fel i utformningen av valet av objektattribut | [#29542](https://github.com/qgis/QGIS/issues/29542) | [PR #34359](https://github.com/qgis/QGIS/pull/34359) |  |
| Det går inte att lägga till ett nytt objekt vid koppling av två PostGIS-tabeller | [#33148](https://github.com/qgis/QGIS/issues/33148) | [PR #34216](https://github.com/qgis/QGIS/pull/34216) |  |
| Kopiering och inklistring mellan lager misslyckas när mållagret har NOT NULL-villkor och transaktionsgrupper är aktiverade | [#29603](https://github.com/qgis/QGIS/issues/29603) | Redan rättat genom [PR #33688](https://github.com/qgis/QGIS/pull/33688) |  |
| QGIS låser sig när nya shapefiler skapas | [#32069](https://github.com/qgis/QGIS/issues/32069) | Redan rättat |  |
| Oracle: Tabellerna listas för både Polygon och MultiPolygon, men båda visar alla geometrier | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) |  |
| Fel: Åtgärda ogiltigt lagerresultat när Oracle-versionen är äldre än 12 | inte rapporterat | [PR #34546](https://github.com/qgis/QGIS/pull/34546) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Sebastien Peillet](https://www.oslandia.com/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Rätta utvärderingen av IN/NOT IN för mycket långa strängar som liknar tal | [#34314](https://github.com/qgis/QGIS/issues/34314) | [Incheckning 167e0de](https://github.com/qgis/QGIS/commit/167e0de65b0106a3c19181a2c415c2b0ba0da117) | [Incheckning aca059a](https://github.com/qgis/QGIS/commit/aca059a82021cb05b58664d3b0f2db751b8f37df) |
| [Bearbetning] Verktyget Definiera lagerprojektion bör skriva .prj-filer i ESRI WKT1-format | [#34007](https://github.com/qgis/QGIS/issues/34007) | [Incheckning f41dd11e](https://github.com/qgis/QGIS/commit/f41dd11e9214b4d6ca5dcc31c6612a65d134ce83) | Inskickat |
| Visa ”okänt CRS” i statusfältet i stället för tom text när projektets CRS är okänt | [#33458](https://github.com/qgis/QGIS/issues/33458) | [Incheckning c6319b2](https://github.com/qgis/QGIS/commit/c6319b263992c9d52646096d851cab6c674125ff) | Inskickat |
| Tvinga inte användare att välja i dialogrutan för datumtransformation | [#34234](https://github.com/qgis/QGIS/issues/34234) | [Incheckning 644a552](https://github.com/qgis/QGIS/commit/644a5525ec08a77b4c703a7066c94802bbfa1036) | Inskickat |
| Rätta en krasch vid byte av rasterdatakälla | [#34231](https://github.com/qgis/QGIS/issues/34231) | [Incheckning caf334e6](https://github.com/qgis/QGIS/commit/caf334e65b11f9ee1590f74fe395e97d92bbe699) | [Incheckning b4142c3](https://github.com/qgis/QGIS/commit/b4142c3832b9f14de97df08caf20a06dee12c02f) |
| Hantera enhetstypen ”m” i anpassade WKT-strängar i byggen med PROJ 6 | [#34196](https://github.com/qgis/QGIS/issues/34196) | [Incheckning bb20cee](https://github.com/qgis/QGIS/commit/bb20cee00a931da46b830f0d1e9565d9863f9ba3) | [Incheckning 97c50f9](https://github.com/qgis/QGIS/commit/97c50f929fbbdd9b3eaef8f8bdf423f9daa3a163) |
| Visa fullständig WKT för egna referenssystem i lageregenskaperna | [#33862](https://github.com/qgis/QGIS/issues/33862) | [Incheckning 19d58bda](https://github.com/qgis/QGIS/commit/19d58bda08c202b29020a3e9c485fac80350fc79) | [Incheckning 2908227](https://github.com/qgis/QGIS/commit/2908227f91ccfde245a0a608b50b7758b3eba8dd) |
| [Bearbetning] Åtgärdar att modellbyggaren ritar linjer till fel utdata vid anslutning av gröna utdatarutor | Ej rapporterat | [Incheckning 5ae9807](https://github.com/qgis/QGIS/commit/5ae9807303e909a504288d97a2efc4cc04a62670) | [Incheckning 528a45d](https://github.com/qgis/QGIS/commit/528a45d7453b7cbeb44450d5c81de80c8dd66611) |
| [Bearbetning] Åtgärdar hur Punkter längs geometri hanterar flerdelade geometrier | [#34022](https://github.com/qgis/QGIS/issues/34022) | [Incheckning 3fb18a2](https://github.com/qgis/QGIS/commit/3fb18a2260cbc432e892a4dacbae0092a775ec9d) | [Incheckning ac3b446](https://github.com/qgis/QGIS/commit/ac3b446aead90d5ea5cab101807859e5ce6f1b44) |
| [Bearbetning] Åtgärdar att QStringList-värden inte godtas för parametrar med flera fält | Ej rapporterat | [Incheckning abcb8d2](https://github.com/qgis/QGIS/commit/abcb8d20c66b3c235802b10e68d6abc34736e2c5) | [Incheckning d421313](https://github.com/qgis/QGIS/commit/d421313f05fd0e5a6974568eccd36c4213f41f8f) |
| [Bearbetning] Åtgärdar att vissa fältnamn avvisas i modellbyggaren för parametrar med ett enda fält | Ej rapporterat | [Incheckning 9bcd980](https://github.com/qgis/QGIS/commit/9bcd98094c015265e7e94c55f248248e56c24e51) | Ej tillämpligt – endast 3.12 |
| Rätta en krasch i serverns objektinformation | Ej rapporterat | [Incheckning b3f37fde](https://github.com/qgis/QGIS/commit/b3f37fde9bc4785aebca29e6553d6c1de715f523) | Inskickat |
| Rätta spill när maximalt double-värde tilldelas float och minimivärdet blir ogiltigt | Ej rapporterat | [Incheckning 2b15e255](https://github.com/qgis/QGIS/commit/2b15e255eaf63f1d45b8e963fca7f9f9e4bf8d40) | Ej tillämpligt – endast 3.12 |
| Åtgärdar en krasch i QgsGeometryDuplicateCheck när frigjort heapminne används | Ej rapporterat | [Incheckning 195576e](https://github.com/qgis/QGIS/commit/195576e57f0aff064e962ce16b37533ab4924dce) | [Incheckning dc647bc](https://github.com/qgis/QGIS/commit/dc647bc56fb37207a75d55638926e7a2db75a8be) |
| Rätta en krasch när QgsPointLocator förstörs medan indexering pågår i bakgrunden | Ej rapporterat | [Incheckning 08adb23](https://github.com/qgis/QGIS/commit/08adb23a7ec284a2f84ecf7ac469fbe9004ab57e) | Ej tillämpligt – endast 3.12 |
| Rätta krascher vid inläsning av vissa omsamplade rasterfiler | [#33711](https://github.com/qgis/QGIS/issues/33711) | [Incheckning b2c5a45](https://github.com/qgis/QGIS/commit/b2c5a456fa4e9613ac33b8aaaed774ad3b7293a1) | [Incheckning 388277e](https://github.com/qgis/QGIS/commit/388277e642d99b93bd7f25197d6418b5dfb888bd) |
| Rätta användning av frigjort minne i 3D-punktsymboler | Ej rapporterat | [Incheckning df7979c](https://github.com/qgis/QGIS/commit/df7979cf94c43352cd10db97c16075b8816ec6c4) | [Incheckning 7204de2](https://github.com/qgis/QGIS/commit/7204de27f3305146fbd6f8e32355c365030afc31) |
| Rätta minnesläckor i geometrigeneratorns symbolskikt | Ej rapporterat | [Incheckning 1610fb8](https://github.com/qgis/QGIS/commit/1610fb8766a13351bb303ee3bfd6301dbdc6648b) | [Incheckning 3944db4](https://github.com/qgis/QGIS/commit/3944db47dda6b08ea4b22f61c5e72d97597362b1) |
| Rätta en krasch vid rendering med PROJ 6 | [#33902](https://github.com/qgis/QGIS/issues/33902) | [Incheckning 8a71091](https://github.com/qgis/QGIS/commit/8a7109163a9362af2a5e0187cf2b57fc0219fe59) | [Incheckning f41076d](https://github.com/qgis/QGIS/commit/f41076d45f5f259c50e3ead2cac4d664be11bbfb) |
| Försök inte etikettera tomma geometrier | [#33931](https://github.com/qgis/QGIS/issues/33931) | [Incheckning 1144974](https://github.com/qgis/QGIS/commit/11449743788f3fd346c01c46cff01bcf3f84edf0) | Ej tillämpligt – endast 3.12 |
| Rätta krascher vid export av omprojicerade rasterlager | [#33801](https://github.com/qgis/QGIS/issues/33801) | [Incheckning bbd055c](https://github.com/qgis/QGIS/commit/bbd055ca13a3d6ee150251222d73e3b9e76d94c5) | [Incheckning 2fff8e1](https://github.com/qgis/QGIS/commit/2fff8e1205daffafa257b9312cc2c005b5e3017e) |
| Rätta problem med shapefilers teckenkodning | [#21264](https://github.com/qgis/QGIS/issues/21264) | Inskickat | Sköts upp till 3.10.4 |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
