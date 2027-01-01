---
HasBanner: false
draft: false
releaseDate: '2026-11-20'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 4.4
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 4.4{#changelog44 }
<img src="images/projects/7a3290539a5412956dd2a6f0a0775190abf5fabe.png" class="img-responsive img-rounded center-block" />

Utgivningsdatum: 2026-11-20

[QGIS](https://qgis.org) (<https://qgis.org>) är världens mest populära geografiska informationssystem (GIS) med öppen källkod för skrivbordet. Det används världen över för att visa, redigera, analysera och dela rumsliga data. Det kan skapa kartografiska produkter av professionell kvalitet och stöder hundratals format för rumsliga data. QGIS ingår i OSGeo, Open Source Geospatial Foundation, som gör geospatiala plattformar mer tillgängliga (<https://osgeo.org>).

Vi är glada att kunna presentera den nya huvudversionen QGIS 4.4, som bygger vidare på den stabila grunden i version 4.0, där kärnan i QGIS överfördes till det moderna ramverket Qt 6. Denna utgåva är en kandidat till en långtidsversion (LTR). Den slutliga långtidsversionen kommer efter fyra omgångar felrättningar som stabiliserar utgåvan och gör den redo för ytterligare ett år med stabilt stöd från QGIS-gemenskapen.

För en snabb genomgång av alla nya funktioner i denna utgåva kan du se [videon med höjdpunkter på YouTube](https://www.youtube.com/watch?v=_bGc5CPNpNs).

<div class="tile video mb-3">
  <div class="youtube" data-video-id="_bGc5CPNpNs" style="background-image: url(&quot;https://img.youtube.com/vi/_bGc5CPNpNs/maxresdefault.jpg&quot;);">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/_bGc5CPNpNs?autoplay=1" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen="true"></iframe>
  </div>
</div>

QGIS är ett gemensamt arbete. Ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete, eller finansierar andras arbete, för att göra dessa utgåvor möjliga. Vi i QGIS-gemenskapen hoppas att du får glädje av den här utgåvan!

Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre är du välkommen att besöka [QGIS.ORG](https://qgis.org/) och hjälpa till!

QGIS får stöd av givare och sponsormedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell sponsormedlem kan du läsa mer på [sidan för sponsormedlemmar](https://qgis.org/en/site/about/sustaining_members.html). Sponsringen hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle där människor har verktyg för att fatta rumsliga beslut blir bättre för alla.

{{<changelog-filter >}}

{{<changelog-category-start id="category-documentation" >}}
## Dokumentation
{{<rich-box-start layoutClass="rounded" id="documentation-1" githubLink="https://github.com/qgis/QGIS/pull/67791" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till en hjälpknapp i attributtabellen
Attributtabellen har nu en knapp för sammanhangsberoende hjälp!<br /><img src="https://github.com/user-attachments/assets/bb85b8c7-c68c-45b1-b88e-a4dd5d198c50" width="649" height="51" alt="Image" />

Den här funktionen finansierades av [Nelen & Schuurmans](https://www.nelen-schuurmans.nl)

Den här funktionen utvecklades av [Ben](https://github.com/benvanbasten-ns)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-user-interface" >}}
## Användargränssnitt
{{<rich-box-start layoutClass="rounded" id="user-interface-1" githubLink="https://github.com/qgis/QGIS/pull/67745" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Skilj visningen av välkomstsidan vid start från hanteringen av projekt vid start
Visningen av välkomstsidan när programmet startas är nu oberoende av startåtgärderna för mallar och återinläsning av det senaste projektet.<br /><img src="https://github.com/user-attachments/assets/d54b052c-ac49-4616-88fd-6e695489628e" width="1048" height="1012" alt="image" /><br />Alternativ för detta finns i inställningsdialogrutan.<br /><img src="https://github.com/user-attachments/assets/7cf56256-688c-4777-b18b-cc069328a4bb" width="1876" height="1470" alt="image" />

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-symbology" >}}
## Symbolik
{{<rich-box-start layoutClass="rounded" id="symbology-1" githubLink="https://github.com/qgis/QGIS/pull/67477" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Alternativet ”Opak fyllning” i färgmenyn
Före ändringen var alternativet ”transparent fyllning” alltid aktiverat, även om fyllningsfärgen redan var transparent. Med denna ändring ersätts alternativet med ”opak fyllning” om färgen är helt transparent. Det gör det enklare och mer intuitivt att snabbt slå på och av fyllningen.<br /><img src="https://github.com/user-attachments/assets/67a25f27-b1f2-4333-bf90-b56b1dcea659" width="437" height="305" alt="image" /><br /><img src="https://github.com/user-attachments/assets/83fbea68-bbe1-42b4-8894-d036e9a33a09" width="437" height="305" alt="image" />

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="symbology-2" githubLink="https://github.com/qgis/QGIS/pull/67099" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till kryssrutor för att snabbt aktivera eller inaktivera ett symbollager
Lägger till en kryssruta bredvid symbollagret så att det snabbt kan aktiveras eller inaktiveras utan att du behöver rulla ned för att inaktivera det.

<img src="images/entries/838842d893a18c4bbdd5a5720e613c013a3800e1.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av [Schweiziska QGIS-användargruppen](https://www.qgis.ch/fr/)

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-annotations" >}}
## Annotationer
{{<rich-box-start layoutClass="rounded" id="annotations-1" githubLink="https://github.com/qgis/QGIS/pull/67101" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Rotation av anteckningar (del 3) – kartverktyg som tar hänsyn till rotation
Kartverktygen för anteckningar tar nu hänsyn till objektens rotation. Därmed slutförs arbetet som delades upp <br />från \\#66610 (efter \\#67035 och \\#67036).<br />`QgsMapToolSelectAnnotation` ritar markeringsramen och dess handtag<br />roterade tillsammans med objektet, och `QgsMapToolModifyAnnotation` placerar<br />hörnhandtagen på de roterade hörnen och stöder storleksändring av ett roterat objekt genom att<br />dra i ett av dem. Det motsatta hörnet förblir fixerat på skärmen och<br />de nya axelriktade objektgränserna återskapas från den oroterade diagonalen.<br />För att ändra storleken på detta sätt läggs en ny redigeringsåtgärd, `QgsAnnotationItemEditOperationSetItemBounds`, till.<br />Den befintliga åtgärden `MoveNode` kan nämligen bara ange ett<br />hörn av de oroterade gränserna, vilket inte motsvarar en roterad storleksändring.<br /><br />Tester har lagts till för att flytta ett objekt på en roterad kartduk, rotera ett objekt och<br />ändra storlek på ett roterat objekt.

<img src="images/entries/f32b672f11cfcedd9397c1ebf0e4a8068055277f.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="annotations-2" githubLink="https://github.com/qgis/QGIS/pull/66713" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Stöd för textjustering för anteckningsobjekt av typen text längs linje
Gör det möjligt att placera texten i slutet eller mitten av linjen för anteckningsobjekt av typen ”text längs linje”.

Den här funktionen finansierades av North Road. Tack till SLYR!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-labelling" >}}
## Etikettering
{{<rich-box-start layoutClass="rounded" id="labelling-1" githubLink="https://github.com/qgis/QGIS/pull/67437" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Rendera etiketter för markerade objekt så att de syns tydligt
När etiketter för markerade objekt renderas får de en buffert i lagrets markeringsfärg. Då syns det genast att etiketten tillhör ett markerat objekt.<br />Det är särskilt användbart när ett lager är inställt på att bara visa etiketter med symbolrenderaren null.

<img src="images/entries/bb5336507508e5e07f88a246c1f33682a7b02a34.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av LINZ

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="labelling-2" githubLink="https://github.com/qgis/QGIS/pull/66815" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Stöd för rotation av horisontella linjeetiketter
Gör det möjligt att ange rotationsvinkeln för etiketter när linjeplaceringsläget ”horisontellt” används.

Den här funktionen finansierades av North Road. Tack till SLYR!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-rendering" >}}
## Rendering
{{<rich-box-start layoutClass="rounded" id="rendering-1" githubLink="https://github.com/qgis/QGIS/pull/67112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Förbättringar av höjdkontrollen
Detta gör att widgeten för höjdfiltret kan användas utan att projektegenskaperna öppnas:<br />höjdintervallet kan anges direkt i widgeten, det hämtas från lagren när<br />projektet inte anger något och värdena som visas är avrundade.<br /><img src="https://github.com/user-attachments/assets/f0bddbe5-8574-45b1-a803-b0df8d989e1f" width="926" height="665" alt="image" /><br />**Inställningsmeny**<br /><img src="https://github.com/user-attachments/assets/8a75ee0a-6a30-4060-87c7-b14f78a10727" width="695" height="112" alt="image" /><br />Inställningsmenyn för höjdkontrollen är nu en enda panel, precis som för<br />tidskontrollen:
- **Gränser**: Precis som för tidskontrollen finns en knapp för att ange gränserna utifrån alla projektlager eller det aktuella lagret.
- **Intervall**: Värdet visas nu även när det inte är låst, och en låsknapp används nu (eller så trycker du på Retur)
- **Vänd riktning**.

Alternativet *Inaktivera höjdfilter* finns kvar.<br />**Avrundade värden**
- Gränser som beräknas från lagren avrundas: `1234.5 - 3456.7` blir `1200 - 3500`.
- Skjutreglaget snäpper till avrundade värden när du drar det, så ett reglage från 0 till 1000 flyttas i steg om 10.
- Skjutreglaget snäpper också till höjder som är viktiga för kartans lager när någon av dem ligger närmare än det avrundade värdet, så att ett handtag fortfarande kan placeras exakt på en lageryta.

**Startvärden**<br />När projektet saknar ett eget höjdintervall utgår kontrollen från intervallet<br />som beräknats från kartdukens lager i stället för standardintervallet 0 - 100.<br />Höjdintervallet för ett rasterlager beräknas nu från bandstatistiken för dess<br />höjdyta, så att rasterlager bidrar med ett faktiskt intervall.<br />**Rättningar**
- Vissa värden i skjutreglaget blir underliga när gränserna anges efter att ett intervall har låsts.
- Kartdukens lager utan höjdegenskaper ignoreras, vilket tar bort varningar i meddelandefältet

**API**
- `QgsMathUtils::roundingInterval()` returnerar ett avrundat intervall som delar ett värdespann i ett angivet antal delar
- `QgsMathUtils::roundedRange()` utökar ett intervall till avrundade värden.
- `QgsElevationUtils::calculateZRangeForLayers()` beräknar höjdintervallet för en lista med lager
- `QgsElevationControllerWidget::setMapCanvas()` tilldelar widgeten dess kartduk. Kartduken tillhandahåller lagret för alternativet ”Aktuellt lager”, och dess lager ger de ursprungliga gränserna.
- `QgsElevationControllerSettingsAction` är nu SIP_SKIP (men låg inom @cond PRIVATE)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="rendering-2" githubLink="https://github.com/qgis/QGIS/pull/67486" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Renderare för vektorfält i rasterlager
När koden för rendering av nätets vektorer nu är frikopplad från nätlagren kan vi introducera `QgsRasterVectorFieldRenderer`, en rasterrenderare som kan rita pilar, strömlinjer, spår och vindskägg precis som motsvarigheten för nätlager!<br />Det finns två huvudsakliga lägen för att skapa vektorer från rasterdata:<br />**1. Använd två separata band för vektorernas X- och Y-komponenter**<br /><img src="https://github.com/user-attachments/assets/88cc24cf-3791-4515-9fa0-ea343c9b1a05" height="200" alt="image" /><br />**2. Använd ett enda band med väderstreck kodade som heltal**<br />(se https://github.com/qgis/QGIS/issues/67108#issuecomment-5340069908)<br />Värden som inte följer kodningsschemat ignoreras.<br /><img src="https://github.com/user-attachments/assets/5706df59-1070-49d2-9483-b7db53935a95" height="200" alt="image" /><br />När ett läge och de nödvändiga banden har valts är resten av gränssnittet gemensamt för raster- och nätrenderaren.<br />**Exempel:**<br />**Pilar**<br /><img src="https://github.com/user-attachments/assets/26f9a85d-d7b4-4f1d-9a65-b4fedd230636" height="200" alt="image" /><br />**Vindskägg**<br /><img src="https://github.com/user-attachments/assets/881b7a94-cd8d-40fc-b8b5-f3f26ae0d99e" height="200" alt="image" /><br />**Spår**<br /><img src="https://github.com/user-attachments/assets/13145387-2d88-4961-9b66-cc962843cb98" height="200" alt="image" />

Den här funktionen finansierades av [Hans van der Kwast och en gräsrotsfinansieringskampanj](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-3d-features" >}}
## 3D-funktioner
{{<rich-box-start layoutClass="rounded" id="3d-features-1" githubLink="https://github.com/qgis/QGIS/pull/66583" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till en materialtyp med en enda obelyst färg
Materialet samverkar inte med ljuskällorna i scenen, vilket ger en platt rendering i en enda färg

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-2" githubLink="https://github.com/qgis/QGIS/pull/67135" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till stöd för bildanteckningar i 3D-kartor
Vi har utökat det befintliga stödet för att visa markör- och textanteckningar som 3D-tavlor. Nu går det även att visa bildanteckningar som 3D-tavlor.<br />De kan visas antingen som tavlor med fast storlek oberoende av vyn, precis som markörer och text, eller med perspektivriktig storlek, som andra 3D-objekt som du kan zooma in och ut på.<br />Storleken på 3D-tavlorna anges manuellt, så att den passar 3D-kartan och inte behöver följa storleken i 2D strikt

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-3" githubLink="https://github.com/qgis/QGIS/pull/66981" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Widgetar för 3D-symbologi: Förenkla huvudpanelen och inför en avancerad panel
Detta genomför idéerna i [PR 66112](https://github.com/qgis/QGIS/pull/66112):<br />De gamla widgetarna för 3D-symbologi visade för mycket information och för många parametrar. Vi har minskat antalet visade alternativ och flyttat dem till fliken Avancerat. Detta görs genom tre huvudsakliga ändringar:
- Parametrarna för 3D-symbologi har nu en knapp och en meny för att öppna de avancerade inställningarna
- Materialparametrar: vi visar som standard färre parametrar i ett nytt ”kompakt” läge och visar alla parametrar först på fliken Avancerat. Detta gäller linjer, punkter och polygoner.

**Punktwidget**<br /><img src="https://github.com/user-attachments/assets/14f32b39-8b3a-4c89-b127-503d35e9af92" height="200" alt="points" /><br />**Linjewidget**<br /><img src="https://github.com/user-attachments/assets/56703ca4-e776-4af2-bab5-ad6a9d19e5c3" height="200" alt="line" /><br />**Polygonwidget**<br /><img src="https://github.com/user-attachments/assets/8bc76d99-074c-4d08-a843-a18bff5ab2ff" height="200" alt="polygon" /><br />**Avancerad materialpanel**<br /><img src="https://github.com/user-attachments/assets/5725c506-d63e-4398-86ab-164bf3244905" height="200" alt="polygon-advanced" /><br />**Materials**<br />**Gooch**<br /><img src="https://github.com/user-attachments/assets/9a9581f6-343f-487f-9800-75dce65fae4f" height="200" alt="gooch" /><br />**Metal**<br /><img src="https://github.com/user-attachments/assets/dde662b5-2bae-4c02-b9fa-7cd0e0ca38be" height="200" alt="metal" /><br />**Metal texture**<br /><img src="https://github.com/user-attachments/assets/b93bd4ce-b593-419c-9f0d-d60deb67bd9d" height="200" alt="metal texture" /><br />**Phong**<br /><img src="https://github.com/user-attachments/assets/3af9cb27-a06f-493e-9a73-03ff988581ee" height="200" alt="phong" /><br />**Phong texture**<br /><img src="https://github.com/user-attachments/assets/3823281b-a926-4cf8-8246-e7c303db1ef2" height="200" alt="phong textured" /><br />**Single color**<br /><img src="https://github.com/user-attachments/assets/4bee6f0f-b67d-42c2-a2ef-3cd79e0c8761" height="200" alt="single color" />

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-4" githubLink="https://github.com/qgis/QGIS/pull/66112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till stöd för att skapa 3D-symbologi från 2D-symbologi
Detta lägger till alternativet ”Från 2D-symbologi” i kombinationsrutan för 3D-symbologi. Det gör det möjligt att skapa 3D-symbologi från den befintliga 2D-symbologin. Om det redan finns 3D-symbologi ersätts den med den nya. Det är användbart för att snabbt kopiera 2D-regler och kategorier eller använda liknande färger i 2D- och 3D-vyerna.<br />Om den aktuella 2D-stilen saknar en motsvarighet i 3D inaktiveras alternativet.<br />Om 2D-symbologin exempelvis är ”Kategoriserad” skapas kategoriserad 3D-symbologi genom att varje kategori kopieras och motsvarande 3D-symboler skapas.

Eftersom egenskaperna hos 2D- och 3D-symboler inte motsvarar varandra exakt kan bara enkla egenskaper kopieras:<br />\| 2D-egenskap \| 3D-motsvarighet \|<br />\|-------------------\|-------------------------------------------------------------\|<br />\| Fyllningsfärg \| QgsMaterialSettings::setColorsFromBase(fillColor) \|<br />\| Opacitet \| Opacitet \|<br />\| Punktstorlek \| Sfärradie \|<br />\| Kvadratstorlek \| Kubstorlek \|<br />\| Triangelstorlek \| Konlängd / topRadius / BottomRadius \|<br />\| Regelbaserade stilar \| Varje 2D-regel blir en 3D-regel med motsvarande egenskaper \|<br />\| Kategoriserade stilar \| Varje 2D-kategori blir en 3D-kategori med motsvarande egenskaper \|<br />**Kategoriserad**<br /><img src="https://github.com/user-attachments/assets/b9e92da6-e61b-4ac3-ae42-1eac897b27f5" height="200" alt="image" /><br />**Regelbaserad**<br /><img src="https://github.com/user-attachments/assets/ec827505-db52-401d-8b17-ba71d78413b5" height="200" alt="image" /><br />**Enkel symbol**<br /><img src="https://github.com/user-attachments/assets/8ee6fe47-3ed1-4932-a316-c19b744fe3a4" height="200" alt="image" />

Funktionen finansierades av Stadt Frankfurt am Main

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-print-layouts" >}}
## Utskriftslayouter
{{<rich-box-start layoutClass="rounded" id="print-layouts-1" githubLink="https://github.com/qgis/QGIS/pull/67392" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Gör placeringen av enhetsbeteckningen på layoutens skalstock valbar
Användaren kan nu välja exakt var enheterna ska placeras i stället för att de alltid placeras efter den sista avståndsetiketten.

Alternativen är följande:
- Vertikalt centrerad på skalstocken, före dess början
- Vertikalt centrerad på skalstocken, efter dess slut
- Text centrerad över skalstockens vänstra kant, ovanför skalstocken
- Horisontellt centrerad på skalstocken, ovanför den
- Text centrerad över skalstockens högra kant, ovanför skalstocken
- Text centrerad över skalstockens vänstra kant, nedanför skalstocken
- Horisontellt centrerad på skalstocken, nedanför den
- Text centrerad över skalstockens högra kant, nedanför skalstocken
- Placeras före den första avståndsetiketten
- Placeras efter den sista avståndsetiketten
- Placeras ovanpå skalstocken, efter den första indelningen
- Placeras före varje avståndsetikett (som en del av etikettens text)
- Placeras efter varje avståndsetikett (som en del av etikettens text)

Flera alternativ kan väljas, vilket ger stor frihet att placera enhetsetiketterna.

<img src="images/entries/6550fd668b4b0e152e475a754923f9e3f14d3a95.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av QGIS schweiziska användargrupp

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-expressions" >}}
## Uttryck
{{<rich-box-start layoutClass="rounded" id="expressions-1" githubLink="https://github.com/qgis/QGIS/pull/66772" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till versionsargument för uttrycksfunktionen uuid
Som standard skapas UUID:er av version 4. Med det nya argumentet ”version” går det att ange en annan UUID-version. Värdena 4 (nuvarande standard) och 7 stöds.

<img src="images/entries/9b70f25047c670d893e11706c039858845adcfce.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="expressions-2" githubLink="https://github.com/qgis/QGIS/pull/66714" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till valfria avlänkningsvinklar för uttrycksfunktionen extend
När vinklar anges avlänkas förlängningarna i början eller slutet med den angivna vinkeln i grader medurs.

<img src="images/entries/d23f87740e4c95b474779dac087339923c98e7fe.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av North Road. Tack till SLYR!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-digitising" >}}
## Digitalisering
{{<rich-box-start layoutClass="rounded" id="digitising-1" githubLink="https://github.com/qgis/QGIS/pull/67028" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Visa en dynamisk förhandsvisning av etiketter när vektorobjekt redigeras
För etiketterade vektorlager läggs en omedelbar dynamisk förhandsvisning av etikettens placering till när geometrier redigeras.<br />Gäller verktygen för att flytta, förskjuta, rotera, skala och förenkla (hörnverktyget kommer senare).<br />Några kommentarer:
- Ingen undvikning av hinder eller överlappning görs i förhandsvisningen för att den ska förbli snabb. Om en annan etikett är i vägen blir placeringen därför annorlunda när ändringen tillämpas.
- Förhandsvisningen använder exakt samma placeringslogik som etikettningsmotorn, så allt visas som det ska – placeringslägen, avstånd, upprepningar, skuggor med mera.
- Du ser fortfarande den nuvarande etikettplaceringen i bakgrunden, ungefär som du fortfarande ser objektets nuvarande geometri

<img src="images/entries/e556e99c1e7d3b4a28950c2c46cc11e46036a75f.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-data-management" >}}
## Datahantering
{{<rich-box-start layoutClass="rounded" id="data-management-1" githubLink="https://github.com/qgis/QGIS/pull/66462" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Stöd för GeoJSON-profiler (RFC 7946, JSON-FG och kärnstöd för JSON-FG-PLUS)
Delvis implementering av https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md<br />GeoJSON-exporten har nu stöd för fyra olika profiler:
- Äldre läge: QGIS standardbeteende sedan denna ändring (stöder alltså andra referenssystem än CRS84)
- RFC7946: GeoJSON enligt RFC 7946
- JSON-FG: OGC Features and Geometries JSON Part 1: core http://www.opengis.net/def/profile/OGC/0/jsonfg
- JSON-FG-PLUS: OGC Features and Geometries JSON Part 1: core http://www.opengis.net/def/profile/OGC/0/jsonfg-plus

Standardbeteendet för befintlig JSON-export är oförändrat, men nya profiler gör det möjligt att exportera geometrier med `M` (mätvärden) och `ZM`.<br />Arbetet är resultatet av gemensam finansiering från:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-2" githubLink="https://github.com/qgis/QGIS/pull/66545" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Ta bort databashanteraren
Enligt [QEP 426](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-426-demote_dbmanager.md) har databashanteraren ersatts med ett meddelande i meddelandefältet som uppmanar användaren att installera ersättaren, en insticksmodul i communityutgåvan. Insticksmodulen har flyttats till https://github.com/qgis/db_manager_plugin/tree/main och skickats till insticksmodularkivet på [plugins.qgis.org](https://plugins.qgis.org/plugins/db_manager_community).

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-3" githubLink="https://github.com/qgis/QGIS/pull/68110" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Tillåt att stilen sparas i databasen när ett lager importeras
När ett lager importeras till en databas (PostgreSQL, Oracle eller MS SQL Server) gör ett nytt alternativ det möjligt att spara lagrets aktuella stil i databasen tillsammans med det importerade lagret. API:et har också utökats med en funktion för att spara ett lagers stil som ett annat lagers stil i databasen.

<img src="images/entries/9f44122bbbb369acbb0578216c2fddd5cb6c2263.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-4" githubLink="https://github.com/qgis/QGIS/pull/66246" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Markera fält med fältdomän i webbläsaren
I panelen **Webbläsare** är ikonen för ett fält med en tillhörande fältdomän nu understruken. Det gör det lätt att se vilka fält som styrs av en domän.

<img src="images/entries/4eab3a68aa0d45a741845a2f117ccfe4f95b725d.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-5" githubLink="https://github.com/qgis/QGIS/pull/67601" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Ta bort översiktstabeller när ett PostGIS-raster tas bort
När en rastertabell tas bort från en PostgreSQL-databas tas nu även alla dess tillhörande översiktstabeller bort. Om översikterna inte kan tas bort återställs hela åtgärden så att rastret inte blir kvar utan sina översikter eller tvärtom.

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-forms-and-widgets" >}}
## Formulär och widgetar
{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-1" githubLink="https://github.com/qgis/QGIS/pull/67963" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Implementera redigering i QML-verktyget för attributformulär
Tidigare kunde QML-redigeringswidgeten visa uttrycksstyrda värden. Den kunde dock inte ändra objektet som redigerades.<br />I denna nya version har scenen i QML-redigeringswidgeten tillgång till grundläggande funktioner i attributformuläret och reagerar också på ändringar, till exempel ett uppdaterat currentFormFeature och attributformulärets redigeringsläge.

<img src="images/entries/809c3ba2ac98fc44d543cf40a5ab0ed119fdea68.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av [QGIS användargrupp i Schweiz](https://www.qgis.ch/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-2" githubLink="https://github.com/qgis/QGIS/pull/66839" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Använd widgeten Uppräkning för domänstyrda fält
Fält som styrs av en domän med kodade värden konfigureras nu automatiskt att använda widgeten **Uppräkning** i stället för **Värdekarta**. Då hålls kombinationsrutans värden synkroniserade med vad dataleverantören tillåter att man lagrar. Tidigare kunde användare ändra konfigurationen för Värdekarta utan varning, vilket kunde få incheckningar att misslyckas. Dessutom kan NULL nu väljas i kombinationsrutan om fältet tillåter det.

Den här funktionen finansierades av Ocean Winds

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-processing" >}}
## Bearbetning
{{<rich-box-start layoutClass="rounded" id="processing-1" githubLink="https://github.com/qgis/QGIS/pull/67464" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Valfri ”Maximal zoomutbredning” för XYZ-algoritmer
Gör det möjligt att ange delområden som ska ha fler detaljer (högre zoomnivå), så att fler rutor kan skapas i områden av större intresse.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-2" githubLink="https://github.com/qgis/QGIS/pull/67439" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Ny algoritm för att skapa XYZ-rasterrutor i GeoPackage
Som de befintliga algoritmerna för XYZ i MBTiles eller kataloger, men med stöd för att skriva rutorna till en rasterrutuppsättning i GeoPackage.<br />Dessutom tillkommer stöd för rutuppsättningar som avviker från standarden (alltså inte Web Mercator) för algoritmerna för GPKG och kataloger. Det gör det möjligt att skapa rutor med anpassade rutmatriser.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-3" githubLink="https://github.com/qgis/QGIS/pull/67408" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Tillåt WebP som bildformat i algoritmerna för att generera XYZ-rutor
Gör det möjligt att skapa rutor i WebP-format.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-4" githubLink="https://github.com/qgis/QGIS/pull/67407" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Alternativ för att hoppa över tomma rutor i XYZ-algoritmerna
Rättar https://github.com/qgis/QGIS/issues/35174

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-5" githubLink="https://github.com/qgis/QGIS/pull/67389" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portera SAGAs ”Channel Network and Drainage Basins” till inbyggda verktyg
Två nya inbyggda algoritmer har lagts till som direkta portningar av SAGAs verktyg ”Channel Network and Drainage Basins”:
- Kanalsystem och avrinningsområden från höjdmodell: ett allt-i-ett-verktyg som bara kräver en digital höjdmodell (DEM) som indata
- ”Kanalsystem och avrinningsområden från flera indata”: en effektivare version av verktyget för fall där flödesriktning och Strahlerordning redan har beräknats.

Utdata är avrinningsområden, kanaler och knutpunkter i vektorformat.

Den här funktionen finansierades av [Hans van der Kwast och en gräsrotsfinansieringskampanj](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-6" githubLink="https://github.com/qgis/QGIS/pull/67388" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portera SAGAs verktyg för D8-flödesriktning, konnektivitet och Strahlerordning till inbyggda bearbetningsalgoritmer
- Lägger till en inbyggd algoritm för ”flödesriktning”, direkt porterad från flödesriktningsberäkningen i SAGAs verktyg ”Channel Network and Drainage Basins”. Den har brutits ut till ett fristående verktyg i Bearbetning för att underlätta användning i QGIS-modeller och arbetsflöden.
- Lägg till en inbyggd algoritm för ”flödeskonnektivitet”, direkt porterad från delen för flödeskonnektivitet i SAGAs verktyg ”Channel Network and Drainage Basins”.
- Lägg till två algoritmer för att beräkna vattendragsordning enligt Strahler från höjdmodeller. De bygger på Strahlerberäkningen i SAGAs verktyg ”Channel Network and Drainage Basins”.
- ”Strahlerordning från höjdmodell”: den enda indata som krävs är en höjdmodell, och algoritmen skapar ett rutnät för flödesriktningen internt
- ”Strahlerordning från höjdmodell och flödesriktning”: kräver både höjdmodellen och ett förberäknat flödesriktningsraster. Denna version är effektivare när ett sådant raster redan har beräknats.

Alla har brutits ut till fristående verktyg i Bearbetning för att underlätta användning i QGIS-modeller och arbetsflöden.

Den här funktionen finansierades av [Hans van der Kwast och en gräsrotsfinansieringskampanj](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-7" githubLink="https://github.com/qgis/QGIS/pull/67352" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portera SAGAs Upslope Area-verktyg till en inbyggd bearbetningsalgoritm
Lägger till en inbyggd portning av SAGAs verktyg för tillrinningsarea. Det finns i två versioner som anpassats för QGIS:
- ”Tillrinningsarea (från punkt)”: tar en punkt som indata och beräknar tillrinningsarean för den.
- ”Tillrinningsarea (från lager)”: tar ett punktlager som indata och beräknar den sammanlagda tillrinningsarean för alla målpunkter i lagret.

Dessa är nästan 1:1-portningar av SAGAs verktyg, anpassade för bästa möjliga prestanda i QGIS API. Undantaget är metoden ”Multiple Maximum Downslope Gradient Based Flow Direction”. SAGAs implementation har ett fel som gör att alla utdatarutor får värdet 1 eller 100. Det är rättat här, så att metoden nu följer matematiken i originalartikeln av Qin med flera (2011). (Felet upptäcktes när Gemini ombads jämföra portningens kvalitet med SAGAs ursprungliga kod och när jämförelsen gjordes med artikelns ursprungliga PDF-versioner. Jag har kontrollerat detta för hand mot originalartikeln och rättningen är korrekt och ger mer korrekta resultat. Det är noggrant kommenterat i QGIS-portningens källkod.) Jag har också rapporterat felet till SAGA så att de kan rätta det (se https://sourceforge.net/p/saga-gis/bugs/337/)

Den här funktionen finansierades av [Hans van der Kwast och en gräsrotsfinansieringskampanj](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-8" githubLink="https://github.com/qgis/QGIS/pull/67285" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### SAGAs verktyg för interpolation med tunnplattssplines i QGIS
Det här är en direkt portning av SAGAs TPS-interpoleringsverktyg, uppdelad i två bearbetningsalgoritmer för att bättre motsvara QGIS algoritmbeteende.<br />Algoritmen ”Interpolation med tunnplattssplines (global)” motsvarar SAGAs standardinställningar. <br />En enda global tunnplattsspline genom alla indatapunkter används samtidigt för interpoleringen. Detta passar bara dataset med färre punkter.<br /><br />Algoritmen ”Interpolation med tunnplattssplines (lokal)” motsvarar SAGAs lokala läge med ett maximalt sökavstånd. En TPS skapas för varje rastercell utifrån de närmaste punkterna inom sökavståndet. Denna version är optimerad för mycket stora punktdataset.

Den här funktionen finansierades av [Hans van der Kwast och en gräsrotsfinansieringskampanj](https://www.qwast-gis.com/l/crowdfunding-native-qgis-tools-for-hydrology/)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-9" githubLink="https://github.com/qgis/QGIS/pull/67117" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Modelldesignerns automatiska komplettering
Vi har utökat dra och släpp med automatisk komplettering. När du drar visas en sammanhangsberoende verktygslåda som bara listar kompatibla algoritmer och parametrar.<br />Det går snabbare och enklare att skapa modeller, och risken för fel minskar.<br />Funktionen är starkt inspirerad av motsvarande funktion i Blenders nodredigerare och fungerar även omvänt för att automatiskt välja indataparametrar.<br />**Så fungerar det**<br />Börja dra från en anslutning och släpp sedan var som helst på kartduken i stället för att ansluta till en annan anslutning.<br />Du får en verktygslåda med bara de algoritmer eller parametrar som är kompatibla med anslutningen du drog från.<br />När algoritmen läggs till på kartduken ansluts den till den första lämpliga anslutningen.<br />När en koppling tas bort visas ingen ruta.

<img src="images/entries/50b46aecff18c5c50c048a3dd465af2b65e96aa0.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av [den schweiziska QGIS-användargruppen](https://www.qgis.ch/fr/)

Funktionen utvecklades av [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-10" githubLink="https://github.com/qgis/QGIS/pull/66851" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Lägg till alternativ för profilval i qgis_process
Du kan nu köra qgis_process med en viss användarprofil med samma alternativ som i QGIS Desktop. `--profile name` läser in en befintlig namngiven profil, och `--profiles-path path` (eller `-S`) anger katalogen som innehåller din katalog `profiles`. En schemalagd körning eller serverkörning kan då använda de bearbetningsinsticksmoduler, skript och inställningar som du konfigurerat i QGIS Desktop utan att ändra standardprofilen.<br />`qgis_process` använde alltid standardprofilen och standardsökvägen till profilerna, så ett bearbetningsskript, en insticksmodul eller en inställning i en annan profil kunde inte nås.
- `--profile` läser in en befintlig namngiven profil från profilkatalogen.
- `--profiles-path` / `-S` anger katalogen som innehåller katalogen `profiles` och har företräde framför `QGIS_CUSTOM_CONFIG_PATH`.
- Med enbart `--profiles-path` används standardprofilen som anges i rotkatalogens `profiles.ini`.
- Utan profilalternativ läses standardprofilen in genom samma enda anrop till `init()`.
- En namngiven `--profile` som inte finns avvisas (fel, avslutningskod 1) och måste först skapas och konfigureras i QGIS Desktop. Standardprofilen skapas vid behov, så en körning utan `--profile` kräver ingen förberedelse.

Profilen fastställs före `QgsApplication::init()` och inläsningen av insticksmoduler, eftersom den valda profilen avgör varifrån inställningar och insticksmoduler läses. Genenvägen för `--help`/`--version` och huvudtolken hanterar alternativ på samma sätt. En informationsfråga fungerar alltså även efter ett profilalternativ med giltigt värde, medan ett saknat, tomt eller alternativliknande värde alltid ger fel (avslutningskod 1). Om profilkatalogen inte kan skapas, exempelvis om profilsökvägen inte är skrivbar eller är en vanlig fil, anges orsaken och körningen fortsätter inte med en ofullständig profil. <br />Detta återanvänder Desktops kommandoradsnamn och sökvägsreglerna i `QgsUserProfileManager`. Resten av Desktops startförfarande återskapas inte. Den globala inställningen `core/profilesPath`, profilmigreringen från QGIS 3 till 4 och det interaktiva profilvalet är oförändrade och gäller bara Desktop.<br />Nya körbara tester (`test_qgsprocessexecutable_pt3.py`) täcker hjälptext, upptäckt av profilspecifika skript, isolering av insticksmodulers aktiveringsläge per profil, isolering av profilsökvägar och företräde framför `QGIS_CUSTOM_CONFIG_PATH`, konfigurerad standardprofil, kortformen `-S`, felaktiga och saknade värden, argumentgränsen `--`, ordningen för `--version`/`--help`, avvisning av okänd namngiven profil utan att skapa en katalog, skapande av standardprofilen vid behov, JSON-utdata och sökvägar med blanksteg. De kördes lokalt på Linux. Paketeringsflödena för Windows och macOS byggs med `ENABLE_TESTS=OFF` och kör därför inte testerna. <br />Detta lägger till synliga kommandoradsflaggor och kräver en motsvarande dokumentationsuppdatering.<br />Rättar [\#44783](https://github.com/qgis/QGIS/issues/44783)

<img src="images/entries/cec932b434ad8dfc9bcf1d29c98950cdbcb9a65b.png" class="img-responsive img-rounded" />

Den här funktionen utvecklades av [秀吉](https://github.com/thc1006)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-11" githubLink="https://github.com/qgis/QGIS/pull/66514" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Gör GEOS-funktionen Coverage Cleaner tillgänglig och lägg till en bearbetningsalgoritm för den
Gör GEOS funktion för att rensa täckningar tillgänglig i QgsGeometry och lägger till bearbetningsalgoritmen ”Rensa täckning”. Den arbetar med en ofullständig täckning (polygondataset) och tar bort överlappande områden och sluter små luckor mellan polygonerna för att skapa en topologiskt korrekt täckning.<br />Kräver en QGIS-version byggd med GEOS 3.14.0 eller senare.<br />Rättar https://github.com/qgis/QGIS/issues/66513.

<img src="images/entries/c368d862da4b53996c70ab2744dc52da1879290a.png" class="img-responsive img-rounded" />

Funktionen utvecklades av [Juho Ervasti](https://github.com/JuhoErvasti)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-application-and-project-options" >}}
## Program- och projektalternativ
{{<rich-box-start layoutClass="rounded" id="application-and-project-options-1" githubLink="https://github.com/qgis/QGIS/pull/67476" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Hantera flera kataloger för projektmallar
Du kan nu ange flera kataloger för projektmallar. Ett team kan exempelvis ha en egen uppsättning projektmallar och dessutom mallar från en annan central katalog i organisationen.<br />Undermenyn för att skapa ett projekt från en mall är bara tillgänglig om det finns minst en projektmall i någon mallkatalog.<br />En knapp har lagts till i verktygsfältet för att motsvara menyn.<br />En ny ikon för projektmallar föreslås: <img src="https://github.com/user-attachments/assets/4e371268-1d34-494e-b0b5-c2a340ca76f5" width="33" height="33" alt="image" /><br />Välkomstskärmen har anpassats för att visa katalogerna som avsnitt.

<img src="images/entries/4d462d93f23e7d7db0035cba30ad628ecbf72db2.png" class="img-responsive img-rounded" />

Den här funktionen finansierades av [Agence de l'eau Seine Normandie](https://www.eau-seine-normandie.fr/)

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-profile-plots" >}}
## Profilplottar
{{<rich-box-start layoutClass="rounded" id="profile-plots-1" githubLink="https://github.com/qgis/QGIS/pull/67484" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Läget ”Fast skala” för höjdprofilens intervall i layouten
Det tidigare läget där användaren uttryckligen angav minsta och största avstånd och höjd heter nu ”Manuella intervall”. Med det nya alternativet ”Fast skala” går det att ange separata skalor för avstånds- och höjdaxeln.<br />Alternativet ”Minsta höjd” finns kvar i läget ”Fast skala”, så att höjdaxeln kan börja vid ett lämpligt minimivärde och den fasta skalan bestämma den högsta höjden.<br /><img src="https://github.com/user-attachments/assets/c7bfc858-9080-4d0c-9d6b-ff86f086fbba" width="367" height="174" alt="image" />

Den här funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-qgis-server" >}}
## QGIS Server
{{<rich-box-start layoutClass="rounded" id="qgis-server-1" githubLink="https://github.com/qgis/QGIS/pull/66762" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Gör JSON-FG och tid tillgängliga i QGIS Servers OAPIF
Gör JSON-FG och JSON-FG-PLUS (och RFC7946) tillgängliga som profiler för OGC API för objekt.<br />Gör även dimensionen ”tid” tillgänglig enligt specifikationerna:<br />https://docs.ogc.org/is/21-045r1/21-045r1.html#time<br />https://docs.ogc.org/is/23-058r2/23-058r2.html#\_primary_temporal_information<br />Arbetet är resultatet av gemensam finansiering från:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-2" githubLink="https://github.com/qgis/QGIS/pull/66495" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### QEP 414 – Övriga förbättringar inklusive objektschema
Som stöd för implementationerna av JSON-FG och FlatGeobuf i QGIS Servers OAPIF enligt [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md) omfattar de nya ändringarna i OGC API:
- schema (inklusive `x-ogc-role`, `format` och `type` för de viktigaste widgetarna)
- referenser (från `RelationReference` och `ValueRelation`)
- profiler (för referenser)
- fullständigt stöd för referenssystem i begäranden och svar (inklusive `storageCrs` och `storageCrsCoordinateEpoch` om de är tillgängliga)
- stöd för ytterligare geometrikolumner (Postgres), exponerade som WKT (transformerade till begärt referenssystem)
- kodlista för uppräkningar och `ValueMap`
- nya konformitetsklasser

Den här funktionen finansierades av [Geogirafe användargrupp / OPENGIS.ch](http://opengis.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-3" githubLink="https://github.com/qgis/QGIS/pull/67343" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Stöd för värdet ”default” för tidsdimensionen i WMS GetCapabilities
`default` är en parameter i taggen Dimension i GetCapabilities. Den anger standardvärdet som används om en GetMap-begäran inte anger något värde. Precis som för vektorlager kan du välja minsta eller största värdet, ange ett referensvärde eller välja ”alla värden”, vilket motsvarar nuläget då inget standardvärde skrivs ut.<br /><img src="https://github.com/user-attachments/assets/d91e42a0-a036-4a5d-b28c-f206f7814780" width="626" height="918" alt="default" /><br />**Implementationsdetalj**<br />Vi återanvänder WmsDimensionInfo för grupper eftersom andra dimensionsinställningar för grupper kan bli aktuella senare och för att följa samma mönster som för vektorlager. För närvarande kan grupper bara ha dimensionen ”TIME”.

Den här funktionen finansierades av Ressources Naturelles Canada

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-programmability" >}}
## Programmerbarhet
{{<rich-box-start layoutClass="rounded" id="programmability-1" githubLink="https://github.com/qgis/QGIS/pull/67314" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portera SAGAs algoritm ”Raster grid cell index” till det nya API:t QgsSortedRasterBlockIndex
Skapar ett platt index över ett QgsRasterBlock, sorterat efter cellvärden.<br />Baserat på SAGAs indexerade CSG_Grid, som används flitigt i SAGAs verktyg för terränganalys.<br />Innehåller nu en portning av SAGAs verktyg ”Grid Cell Index” som den inbyggda algoritmen ”Raster grid cell index”. Algoritmen rangordnar giltiga rasterceller som inte är NoData efter deras värde och skapar ett nytt rutnät där varje cell innehåller sitt sorterade index med början på 0 (rang).

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="programmability-2" githubLink="https://github.com/qgis/QGIS/pull/66910" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Ta bort föråldrade underklasser till Processing WidgetWrapper
Implementerar steg 2 i https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md.<br />Insticksmoduler som fortfarande använde dessa föråldrade underklasser behöver anpassas till bearbetningsgränssnittet i C++ enligt QEP:en.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-notable-fixes" >}}
## Viktiga rättningar
### Felrättningar av Alessandro Pasotti (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Ikonen för ett tillfälligt lager kan saknas i lagerträdet på Windows | [\#67531](https://github.com/qgis/QGIS/issues/67531) | [PR \#67532](https://github.com/qgis/QGIS/pull/67532) | [PR \#67556](https://github.com/qgis/QGIS/pull/67556) |
| Ett fel uppstår när man försöker välja ”Ange kommentar ...” för en Postgres-vy i webbläsaren | [\#67358](https://github.com/qgis/QGIS/issues/67358) | [PR \#67528](https://github.com/qgis/QGIS/pull/67528) | Nej |
| Transaktionsgrupper: efter ”Spara lagerändringar” går det inte längre att lämna redigeringsläget genom återställning (”no such savepoint”) | [\#67523](https://github.com/qgis/QGIS/issues/67523) | Uppströmsärende i GDAL [\#15294](https://github.com/OSGeo/gdal/issues/15294) | Ej tillämpligt |
| \[sqlite\]\[gpkg\] Sparpunkter tas inte bort efter COMMIT | [\#15294](https://github.com/OSGeo/gdal/issues/15294) |  | Ej tillämpligt |
| \[REGRESSION\] Inläsning av PostgreSQL-databaser i webbläsaren är betydligt långsammare i QGIS 4.2 än i 3.44 | [\#67454](https://github.com/qgis/QGIS/issues/67454) | [PR \#67585](https://github.com/qgis/QGIS/pull/67585) | Ej tillämpligt |
| Postgres-dialogrutorna ”Ange kommentar” för tabeller och projekt bör radbryta texten i stället för att rulla horisontellt | [\#67357](https://github.com/qgis/QGIS/issues/67357) | [PR \#67594](https://github.com/qgis/QGIS/pull/67594) | Inte värt besväret |
| PostgreSQL: Alla länkade stilar läses inte in med lagret | [\#67181](https://github.com/qgis/QGIS/issues/67181) | [PR \#67619](https://github.com/qgis/QGIS/pull/67619) | Ej tillämpligt |
| Radbrytningstecknet för etiketter beaktas efter ändring av skiftläge | [\#67501](https://github.com/qgis/QGIS/issues/67501) | [PR \#67767](https://github.com/qgis/QGIS/pull/67767/) | Pågår |
| Ett objekt som databasen avvisar betraktas som sparat och går förlorat när redigeringsläget växlas | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) | Att göra |
| GDAL-leverantören: raster i ett GeoPackage med både raster och vektorer får vektorlagrens referenssystem (eller inget) med GDAL \>= 3.12 | [\#67777](https://github.com/qgis/QGIS/issues/67777) | [PR \#67783](https://github.com/qgis/QGIS/pull/67783) | Ej tillämpligt |
| En WMS GetMap-begäran till QGIS Server låser sig vid visning av ett inverterat polygonlager med formtoningsfyllning inklusive oskärpans styrka | [\#67142](https://github.com/qgis/QGIS/issues/67142) | Kan inte återskapa felet, stängt |  |
| Ett objekt som databasen avvisar betraktas som sparat och går förlorat när redigeringsläget växlas | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) |  |
| QGIS kraschar när ett nytt objekt läggs till via attributtabellen i ett tomt lager | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67816](https://github.com/qgis/QGIS/pull/67816) Ersatt av Nyalls lösning |  |
| WMS GetCapabilities misslyckas med ”Decompression failed” för stora kapabilitetsdokument (Qt 6, decompressedSafetyCheckThreshold) | [\#66979](https://github.com/qgis/QGIS/issues/66979) | [PR \#67831](https://github.com/qgis/QGIS/pull/67831) | Ej tillämpligt |
| WMS GetCapabilities misslyckas med gzip-kodade svar (QGIS 4.0 / Qt6) | [\#65418](https://github.com/qgis/QGIS/issues/65418) | [PR \#67854](https://github.com/qgis/QGIS/pull/67854) | Ej tillämpligt |
| Färgtabellen ignoreras om det finns en tillhörande XML-fil med en attributtabell för TIFF-bilderna | [\#62579](https://github.com/qgis/QGIS/issues/62579) | [PR \#67875](https://github.com/qgis/QGIS/pull/67875) | Ej tillämpligt |
| WFS GetFeature misslyckas med ”Decompression failed” för stora gzip-svar (Qt 6, decompressedSafetyCheckThreshold), och kontrollen kan inte inaktiveras för WFS-anslutningar | [\#67970](https://github.com/qgis/QGIS/issues/67970) | [PR \#68010](https://github.com/qgis/QGIS/pull/68010) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Anpassningen i QGIS 4 fungerar inte | [\#67530](https://github.com/qgis/QGIS/issues/67530) | [PR \#67544](https://github.com/qgis/QGIS/pull/67544) | Ej tillämpligt |
| Rasterkalkylatorn i 3.44 LTR ger felaktiga resultat | [\#67457](https://github.com/qgis/QGIS/issues/67457) | [PR \#67545](https://github.com/qgis/QGIS/pull/67545) | [PR \#67562](https://github.com/qgis/QGIS/pull/67562) |
| Statusfältet försvinner så fort gränssnittsanpassningen aktiveras | [\#67590](https://github.com/qgis/QGIS/issues/67590) | [PR \#67660](https://github.com/qgis/QGIS/pull/67660) | Ej tillämpligt |
| Rubriker saknas för anpassningsobjektet | Ej rapporterat | [PR \#67662](https://github.com/qgis/QGIS/pull/67662) | Ej tillämpligt |
| Användarens bokmärken migreras inte till QGIS 4 | [\#67583](https://github.com/qgis/QGIS/issues/67583) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | Ej tillämpligt |
| Migrering från QGIS 3 -\> QGIS 4: vid första starten visas gränssnittet på systemets språk i stället för det valda språket | [\#65237](https://github.com/qgis/QGIS/issues/65237) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | Ej tillämpligt |
| Migrering från QGIS 3 -\> QGIS 4: sökvägarna i QGIS3.ini hanteras fel när de överförs till QGIS4.ini | [\#65238](https://github.com/qgis/QGIS/issues/65238) | [PR \#67776](https://github.com/qgis/QGIS/pull/67776) | Ej tillämpligt |
| Migrering från QGIS 3 -\> QGIS 4: om QGIS startas med --profiles-path och --profile kopieras inte QGIS3.ini till QGIS4.ini, utan en ny QGIS4.ini skapas | [\#65239](https://github.com/qgis/QGIS/issues/65239) | Kommer inte att rättas |  |
| Rätta dra och släpp i anpassningsdialogrutan | [\#67968](https://github.com/qgis/QGIS/issues/67968) | [PR \#67709](https://github.com/qgis/QGIS/pull/67709) | Ej tillämpligt |
| pluginManagerInterface().pluginMetadata() returnerar ett tomt värde eller ett fel om insticksmodulhanteraren aldrig har öppnats | [\#67291](https://github.com/qgis/QGIS/issues/67291) | [PR \#67785](https://github.com/qgis/QGIS/pull/67785) | [PR \#67985](https://github.com/qgis/QGIS/pull/67985) |
| När en layoutvariabel läggs till markeras inte projektet som ändrat | [\#67261](https://github.com/qgis/QGIS/issues/67261) | [PR \#67789](https://github.com/qgis/QGIS/pull/67789) | [PR \#68004](https://github.com/qgis/QGIS/pull/68004) |
| När ett datadefinierat åsidosättande i en layout ändras markeras inte projektet som ändrat | [\#67262](https://github.com/qgis/QGIS/issues/67262) | [PR \#67804](https://github.com/qgis/QGIS/pull/67804) | [PR \#67984](https://github.com/qgis/QGIS/pull/67984) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Filtrering av objekt från ett WFS-lager ger ett fel i QGIS 4.2 | [\#67715](https://github.com/qgis/QGIS/issues/67715) | [PR \#67813](https://github.com/qgis/QGIS/pull/67813) | Ej tillämpligt |
| Problem med TIN-interpolation och bryt- eller strukturlinjer | [\#66429](https://github.com/qgis/QGIS/issues/66429) | [PR \#67815](https://github.com/qgis/QGIS/pull/67815) | Ej tillämpligt |
| Fel i teckensnittsmarkören i höjdprofilfönstret | [\#65865](https://github.com/qgis/QGIS/issues/65865) | [PR \#67818](https://github.com/qgis/QGIS/pull/67818) | Ej tillämpligt |
| DXF-exportören skriver MTEXT kodat i UTF-8 men anger ANSI_949 när CP949 väljs | [\#67573](https://github.com/qgis/QGIS/issues/67573) | [PR \#67827](https://github.com/qgis/QGIS/pull/67827) | Ej tillämpligt |
| Felaktig NaN-kontroll i QgsBox3D::isNull | Ej rapporterat | [PR \#67852](https://github.com/qgis/QGIS/pull/67852) | [PR \#67876](https://github.com/qgis/QGIS/pull/67876) |
| Höjdprofilen känner inte igen regelbaserade symboler | [\#56035](https://github.com/qgis/QGIS/issues/56035) | [PR \#67855](https://github.com/qgis/QGIS/pull/67855) | Att göra |
| Höjdprofil med rasterbaserad höjdmodell verkar förskjuten | [\#58236](https://github.com/qgis/QGIS/issues/58236) | [PR \#67859](https://github.com/qgis/QGIS/pull/67859) | [PR \#67883](https://github.com/qgis/QGIS/pull/67883) |
| Höjdprofil: utseendeinställningen Kontinuerlig yta fungerar inte längre med vektordata | [\#64302](https://github.com/qgis/QGIS/issues/64302) | [PR \#67864](https://github.com/qgis/QGIS/pull/67864) | Ej tillämpligt |
| Alternativet Kontinuerlig yta fungerar inte längre i QGIS 3.38.1 | [\#58393](https://github.com/qgis/QGIS/issues/58393) | Kan inte återskapa felet, stängt |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Felrättningar av Loïc Bartoletti (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Rätta bygget med LazPerf och Spatialindex | Inte rapporterat på GitHub, korrigeringar från FreeBSD | [PR \#67780](https://github.com/qgis/QGIS/pull/67780) | Ej tillämpligt |
| Rätta fasning och avrundning | [\#67344](https://github.com/qgis/QGIS/issues/67344) | [PR \#67882](https://github.com/qgis/QGIS/pull/67882) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Felrättningar av Germán Carrillo (OPENGIS.ch)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Anpassa test_core_expression till GEOS 3.15 | Ej rapporterat | [PR \#67592](https://github.com/qgis/QGIS/pull/67592) | Ej tillämpligt |
| GEOS 3.15: delning av samlingar delar upp samlingen i enskilda delar | [\#67478](https://github.com/qgis/QGIS/issues/67478) | [PR \#67650](https://github.com/qgis/QGIS/pull/67650) | Ej tillämpligt |
| \[geos\] Rätta 'ZM' i konverteringar mellan QGIS och GEOS | Ej rapporterat | [PR \#67747](https://github.com/qgis/QGIS/pull/67747) | Ej tillämpligt |
| M-värden försvinner när objekt delas | [\#40796](https://github.com/qgis/QGIS/issues/40796) | [PR \#67798](https://github.com/qgis/QGIS/pull/67798) | Ej tillämpligt |
| Bygget av master misslyckas med utvecklingsversionen av GEOS | [\#67886](https://github.com/qgis/QGIS/issues/67886) | [PR \#67926](https://github.com/qgis/QGIS/pull/67926) | Ej tillämpligt |
| Cirkeldiagram fungerar inte i version 3.34.9-Prizren | [\#62904](https://github.com/qgis/QGIS/issues/62904) | Inget fel | Ej tillämpligt |
| Lägg till stöd för Z/M-geometrier i WFS-klienten | [\#57692](https://github.com/qgis/QGIS/issues/57692) | Redan rättat | Ej tillämpligt |
| Olika standardvärden för M beroende på funktion | [\#27792](https://github.com/qgis/QGIS/issues/27792) | Redan rättat | Ej tillämpligt |
| Höjdprofil / QGIS 4: QgsPluginLayer visas inte om andra lager är synliga | [\#66965](https://github.com/qgis/QGIS/issues/66965) | [PR \#67967](https://github.com/qgis/QGIS/pull/67967) | Ej tillämpligt |
| Räkna antalet objekt som passerar genom modellen | [\#15085](https://github.com/qgis/QGIS/issues/15085) | Redan rättat | Ej tillämpligt |
| Krasch när en CurvePolygon delas i QGIS master | [\#68203](https://github.com/qgis/QGIS/issues/68203) | [PR \#68220](https://github.com/qgis/QGIS/pull/68220) | Ej tillämpligt |
| Sammanslagning av CurvedPolygon omvandlar äkta bågar till segment i QGIS | [\#60961](https://github.com/qgis/QGIS/issues/60961) | Redan rättat | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Felrättningar av Alexander Bruy (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Export till GeoParquet skriver utan varning 0 objekt. Dialogrutan Spara som begränsar standardvärdet för COMPRESSION_LEVEL (-1) till 0, vilket är ogiltigt för standardkodeken SNAPPY (GDAL 3.12) | [\#66822](https://github.com/qgis/QGIS/issues/66822) | Redan rättat |  |
| Fel och längsta körtid för qgis:tilesxyzdirectory i QGIS 3.34.15-Prizren ”Prizren” (386f2583a69) | [\#60526](https://github.com/qgis/QGIS/issues/60526) | Redan rättat |  |
| Fel i rasterhistogrammet | [\#38298](https://github.com/qgis/QGIS/issues/38298) | Kan inte återskapa felet, stängt |  |
| \[Processing\] ”Avstånd till närmaste nav” (native:distancetonearesthub) misslyckas om inte båda utdata anges, trots att båda är valfria | [\#67548](https://github.com/qgis/QGIS/issues/67548) | [PR \#67549](https://github.com/qgis/QGIS/pull/67549) | [PR \#67551](https://github.com/qgis/QGIS/pull/67551) |
| Algoritmen för konkavt hölje ger felaktiga utdata | [\#54561](https://github.com/qgis/QGIS/issues/54561) | Redan rättat |  |
| Tidszonen ignoreras när stilar sparade i GeoPackage listas | Ej rapporterat | [PR \#67554](https://github.com/qgis/QGIS/pull/67554) | [PR \#67579](https://github.com/qgis/QGIS/pull/67579) |
| Dubbla stilar returneras när stilar i GeoPackage listas | Ej rapporterat | [PR \#67577](https://github.com/qgis/QGIS/pull/67577) | [PR \#67604](https://github.com/qgis/QGIS/pull/67604) |
| Hjälpsidan återges fel i inställningen för GDAL:s skapandealternativ | [\#47433](https://github.com/qgis/QGIS/issues/47433) | [PR \#67588](https://github.com/qgis/QGIS/pull/67588) | Ej tillämpligt |
| Skuggan i rasterhistogrammets diagramområde kan vara förvirrande | [\#41113](https://github.com/qgis/QGIS/issues/41113) | [PR \#67614](https://github.com/qgis/QGIS/pull/67614) | Ej tillämpligt |
| SensorThings-leverantören läser HTTP-huvudinställningar från fel avsnitt | Ej rapporterat | [PR \#67639](https://github.com/qgis/QGIS/pull/67639) | [PR \#67679](https://github.com/qgis/QGIS/pull/67679) |
| QGIS hittar inte längre stilar som lagrats i ett GeoPackage | [\#58467](https://github.com/qgis/QGIS/issues/58467) | [PR \#67607](https://github.com/qgis/QGIS/pull/67607) | [PR \#67846](https://github.com/qgis/QGIS/pull/67846) |
| Det går inte att tolka XML för vektorkakel som skapats i QGIS 3 | [\#65477](https://github.com/qgis/QGIS/issues/65477) | [PR \#67647](https://github.com/qgis/QGIS/pull/67647) | [PR \#67680](https://github.com/qgis/QGIS/pull/67680) |
| Uppdatering av min/max-metoden för ett enbandsraster uppdaterar inte de faktiska min/max-värdena | [\#26593](https://github.com/qgis/QGIS/issues/26593) | [PR \#67666](https://github.com/qgis/QGIS/pull/67666) | Ej tillämpligt |
| Loggutdata från qgis.testing.start_app() har varit tysta sedan QGIS 4.0: QgsMessageLog.messageReceived(message, tag, level) skickas aldrig ut | [\#67668](https://github.com/qgis/QGIS/issues/67668) | [PR \#67670](https://github.com/qgis/QGIS/pull/67670) | Ej tillämpligt |
| Verktygsknappar med popupfönster saknas i överflödesmenyer | [\#58641](https://github.com/qgis/QGIS/issues/58641) | [PR \#67690](https://github.com/qgis/QGIS/pull/67690) | Ej tillämpligt |
| WCS GetCoverage – problem med GRIDORIGIN och GRIDOFFSETS för referenssystem med latitud/longitud (EPSG:4326 och EPSG:4617) | [\#59445](https://github.com/qgis/QGIS/issues/59445) | [PR \#67760](https://github.com/qgis/QGIS/pull/67760) | [PR \#67781](https://github.com/qgis/QGIS/pull/67781) |
| Ta bort QTEST_DISABLE_KEYPAD_NAVIGATION från testerna (rätta ett trasigt bygge med Qt 6.12) | Ej rapporterat | [PR \#67763](https://github.com/qgis/QGIS/pull/67763) | Ej tillämpligt |
| Zonal statistik fungerar bara med shapefiler | [\#46602](https://github.com/qgis/QGIS/issues/46602) | [PR \#67765](https://github.com/qgis/QGIS/pull/67765) | [PR \#67850](https://github.com/qgis/QGIS/pull/67850) |
| Varning om utfasning i GPX-leverantören | Ej rapporterat | [PR \#67782](https://github.com/qgis/QGIS/pull/67782) | Ej tillämpligt |
| WCS-lager med en frågesträng förlorar frågesträngsparametern när metoden GetCoverage anropas | [\#52842](https://github.com/qgis/QGIS/issues/52842) | [PR \#67811](https://github.com/qgis/QGIS/pull/67811) | [PR \#67851](https://github.com/qgis/QGIS/pull/67851) |
| XYZ-kakel från lokala filer fungerar inte längre i version 4.x | [\#66518](https://github.com/qgis/QGIS/issues/66518) | [PR \#67879](https://github.com/qgis/QGIS/pull/67879) | Ej tillämpligt |
| Det går inte att stänga av symmetrisk klassificering för graderade symboler | [\#65853](https://github.com/qgis/QGIS/issues/65853) | [PR \#67902](https://github.com/qgis/QGIS/pull/67902) | [PR \#67947](https://github.com/qgis/QGIS/pull/67947) |
| QGIS använder inte TRANSPARENT=FALSE som anges i WMS-tjänstens kapabiliteter | [\#42951](https://github.com/qgis/QGIS/issues/42951) | Kan inte återskapa felet, stängt |  |
| Layoutdiagram: endast den första färgskalan används för alla serier i ett cirkeldiagram | [\#67159](https://github.com/qgis/QGIS/issues/67159) | [PR \#67954](https://github.com/qgis/QGIS/pull/67954) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Felrättningar av Celia Buira (OPENGIS.ch)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Förhindra att flera fönster i modelldesignern skriver över modelländringar | Ej rapporterat | [PR \#68000](https://github.com/qgis/QGIS/pull/68000) |  |
| Funktionen Visa utdatalager i modelldesignern fungerar inte om ett rumsligt index används för vektorlagret | [\#67743](https://github.com/qgis/QGIS/issues/67743) | [PR \#68076](https://github.com/qgis/QGIS/pull/68076) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Celia Buira (OPENGIS.ch)](http://opengis.ch/)
### Felrättningar av Stefanos Natsis (Lutra Consulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Förhindra skrivning utanför gränserna i array_insert | Ej rapporterat | [PR \#67888](https://github.com/qgis/QGIS/pull/67888) | Ej tillämpligt |
| Rätta identifieringen och markeringen av punktmolnspunkter i 3D-vyer med olika referenssystem | Ej rapporterat | [PR \#67990](https://github.com/qgis/QGIS/pull/67990) | Nej |
| Se till att sidan för stilhanteraren inte visas först för punktmolnslager | Ej rapporterat | [PR \#67991](https://github.com/qgis/QGIS/pull/67991) | Ej tillämpligt |
| Rätta VPC-etiketter när lagrets och kartans referenssystem inte stämmer överens | Ej rapporterat | [PR \#68009](https://github.com/qgis/QGIS/pull/68009) | Nej |
| Rätta redigering av punktmoln när lagrets och kartans referenssystem inte stämmer överens | Ej rapporterat | [PR \#68015](https://github.com/qgis/QGIS/pull/68015) | Nej |
| Rätta tillståndet för global kartskuggning när ett nytt projekt startas | Ej rapporterat | [PR \#68021](https://github.com/qgis/QGIS/pull/68021) | [PR \#68047](https://github.com/qgis/QGIS/pull/68047) |
| Det går inte att avbryta flyttning av anteckningsobjekt | [\#66701](https://github.com/qgis/QGIS/issues/66701) | [PR \#68028](https://github.com/qgis/QGIS/pull/68028) | Ej tillämpligt |
| Aktivera tangentbordsnavigering på välkomstskärmen | [\#64891](https://github.com/qgis/QGIS/issues/64891) | [PR \#68070](https://github.com/qgis/QGIS/pull/68070) | Ej tillämpligt |
| Dölj välkomstskärmen när användaren klickar på Nytt projekt | Ej rapporterat | [PR \#68071](https://github.com/qgis/QGIS/pull/68071) | Ej tillämpligt |
| QGIS kraschar när ett lager med en anpassad QgsRasterDataProvider läggs till | [\#59284](https://github.com/qgis/QGIS/issues/59284) | [PR \#68101](https://github.com/qgis/QGIS/pull/68101) | Nej |
| Höjdprofilens lagerträd: lagret visas två gånger vid dra och släpp | [\#64957](https://github.com/qgis/QGIS/issues/64957) | [PR \#68104](https://github.com/qgis/QGIS/pull/68104) | Nej |
| Rätta läsning utanför gränserna i Levenshtein-implementationen | Ej rapporterat | [PR \#68130](https://github.com/qgis/QGIS/pull/68130) | [PR \#68199](https://github.com/qgis/QGIS/pull/68199) |
| Välkomstsidan: det går inte att öppna ett tomt projekt när QGIS som standard startas med det senaste projektet | [\#68121](https://github.com/qgis/QGIS/issues/68121) | [PR \#68139](https://github.com/qgis/QGIS/pull/68139) | Ej tillämpligt |
| En assertion utlöses när borttagningen av ett attribut som används för sortering avbryts | [\#68157](https://github.com/qgis/QGIS/issues/68157) | [PR \#68158](https://github.com/qgis/QGIS/pull/68158) | Nej |
| Standardstilar är inte tillgängliga | [\#68160](https://github.com/qgis/QGIS/issues/68160) | [PR \#68164](https://github.com/qgis/QGIS/pull/68164) | Ej tillämpligt |
| Förvälj http/https/ftp när data läggs till via protokoll | Ej rapporterat | [PR \#68167](https://github.com/qgis/QGIS/pull/68167) | Nej |
| .slpk I3S-nät fungerar inte med QGIS 4 | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68185](https://github.com/qgis/QGIS/pull/68185) | Nej |
| Rätta rendering av I3S-lager där i3s-scale_x/y är definierat | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68187](https://github.com/qgis/QGIS/pull/68187) | Nej |
| Rätta Qt-varningen för undermenyns överordnade meny | Ej rapporterat | [PR \#68188](https://github.com/qgis/QGIS/pull/68188) | Nej |
| Filtret för CSV-/avgränsad textfil returnerar inga objekt när kolumnnamnet innehåller ett blanksteg | [\#68189](https://github.com/qgis/QGIS/issues/68189) | [PR \#68194](https://github.com/qgis/QGIS/pull/68194) | Nej |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Felrättningar av Jan Caha (Lutra Consulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Hantera QgsInterval i uttryck för PG-drivrutinen | [\#62577](https://github.com/qgis/QGIS/issues/62577) | [PR \#68066](https://github.com/qgis/QGIS/pull/68066) |  |
| Uppskatta inte utbredningen för TopoGeometry | [\#60593](https://github.com/qgis/QGIS/issues/60593) | [PR \#68057](https://github.com/qgis/QGIS/pull/68057) |  |
| Rätta potentiellt långa inläsningstider för scheman med QGIS-projekt i webbläsaren | [\#66990](https://github.com/qgis/QGIS/issues/66990) | [PR \#68052](https://github.com/qgis/QGIS/pull/68052) |  |
| Problem i 3D-widgeten för redigering av punktmoln | Ej rapporterat | [PR \#68020](https://github.com/qgis/QGIS/pull/68020) |  |
| Algoritmen ”Bygg virtuellt punktmoln (VPC)” bör bara stödja VPC och VPZ | Ej rapporterat | [PR \#68005](https://github.com/qgis/QGIS/pull/68005) |  |
| Antal objekt för renderaren med ELSE-regel | [\#27893](https://github.com/qgis/QGIS/issues/27893) | [PR \#67989](https://github.com/qgis/QGIS/pull/67989) |  |
| Lägg till -cwhere för gdalwarp vid klippning av raster med ett vektorlager med objektfilter | [\#67383](https://github.com/qgis/QGIS/issues/67383) | [PR \#67928](https://github.com/qgis/QGIS/pull/67928) |  |
| gdal_connection_details_from_layer() för vsiPrefix-källor i GDAL/OGR | [\#61144](https://github.com/qgis/QGIS/issues/61144) | [PR \#67823](https://github.com/qgis/QGIS/pull/67823) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Den här funktionen utvecklades av [Jan Caha (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Incheckning bakåtporterad till 3.44 (GitHub) |
| --- | --- | --- | --- |
| Rätta en krasch vid etikettering | [\#68210](https://github.com/qgis/QGIS/issues/68210) | [PR \#68234](https://github.com/qgis/QGIS/pull/68234) | [PR \#68247](https://github.com/qgis/QGIS/pull/68247) |
| Rättar en krasch när ett fält läggs till i en tom tabell via attributtabellen |  | [PR \#68146](https://github.com/qgis/QGIS/pull/68146) |  |
| Ta bort logiken för osäkra Postgres-lagernamn |  | [PR \#68145](https://github.com/qgis/QGIS/pull/68145) |  |
| Rättar en krasch när objekt klistras in i en ny tom modell | [\#68100](https://github.com/qgis/QGIS/issues/68100) | [PR \#68143](https://github.com/qgis/QGIS/pull/68143) |  |
| Rätta en krasch om projektet stängs medan dialogrutan för nya objekt är öppen |  | [PR \#68112](https://github.com/qgis/QGIS/pull/68112) |  |
| Rätta överlappande widgetar i dialogrutan för 3D-konfiguration |  | [PR \#68111](https://github.com/qgis/QGIS/pull/68111) |  |
| \[afs\] Hantera skillnader i skiftläge mellan objektnamn på tjänstenivå och JSON | [\#67979](https://github.com/qgis/QGIS/issues/67979) | [PR \#67983](https://github.com/qgis/QGIS/pull/67983) |  |
| Rätta tester som misslyckas – uppdatera inte projektet när fästwidgetens startläge hämtas från projektet |  | [PR \#67956](https://github.com/qgis/QGIS/pull/67956) |  |
| Förhindra rekursion vid redigering av kolumner |  | [PR \#67949](https://github.com/qgis/QGIS/pull/67949) |  |
| Rätta låsning vid rendering av etiketter med mycket stora vinkelvärden | [\#67885](https://github.com/qgis/QGIS/issues/67885) | [PR \#67913](https://github.com/qgis/QGIS/pull/67913) | [PR \#67948](https://github.com/qgis/QGIS/pull/67948) |
| Använd ett effektivare sätt att läsa in äldre projekt med teckensnittsmarkörer – fix- \#67914 | [\#67901](https://github.com/qgis/QGIS/issues/67901) | [PR \#67914](https://github.com/qgis/QGIS/pull/67914) |  |
| Rätta det saknade objektantalet i modellen när modellkörningen är klar | [\#67874](https://github.com/qgis/QGIS/issues/67874) | [PR \#67896](https://github.com/qgis/QGIS/pull/67896) |  |
| Rätta minnesläckan för QCompleter-objekt – \#67894 |  | [PR \#67894](https://github.com/qgis/QGIS/pull/67894) |  |
| Gör LIKE-uttryck snabbare |  | [PR \#67871](https://github.com/qgis/QGIS/pull/67871) |  |
| Rätta minnesläcka i QgsAttributesFormLayoutModel |  | [PR \#67870](https://github.com/qgis/QGIS/pull/67870) |  |
| Gör funktionen unaccent snabbare och återinför den i sökningar |  | [PR \#67868](https://github.com/qgis/QGIS/pull/67868) |  |
| Rätta problem i attributtabellmodellen | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67856](https://github.com/qgis/QGIS/pull/67856) |  |
| Inför widgetar för val av tidszon och QDateTime med uttrycklig tidszon | [\#67496](https://github.com/qgis/QGIS/issues/67496) | [PR \#67820](https://github.com/qgis/QGIS/pull/67820) |  |
| Rätta problem med selektiv maskning och opacitet/blandningslägen | [\#49488](https://github.com/qgis/QGIS/issues/49488) | [PR \#67810](https://github.com/qgis/QGIS/pull/67810) |  |
| Rätta några mindre minnesläckor |  | [PR \#67808](https://github.com/qgis/QGIS/pull/67808) |  |
| Rätta minnesläcka vid tolkning av uttryck |  | [PR \#67806](https://github.com/qgis/QGIS/pull/67806) |  |
| Gör parallell rendering av uttryckstunga projekt mycket snabbare | [\#67718](https://github.com/qgis/QGIS/issues/67718) | [PR \#67771](https://github.com/qgis/QGIS/pull/67771) |  |
| Rätta minnesläckan för objekt utan förälder |  | [PR \#67770](https://github.com/qgis/QGIS/pull/67770) |  |
| Rätta minnesläcka i QgsVersionInfo på välkomstskärmen |  | [PR \#67677](https://github.com/qgis/QGIS/pull/67677) |  |
| Rätta minnesläckan i trådlokala QSettings |  | [PR \#67676](https://github.com/qgis/QGIS/pull/67676) |  |
| Använd standardfärgtoningen när ett raster ändras till pseudofärg för ett enda band |  | [PR \#67674](https://github.com/qgis/QGIS/pull/67674) |  |
| \[mssql\] Rätta hanteringen av srid |  | [PR \#67653](https://github.com/qgis/QGIS/pull/67653) | [PR \#67673](https://github.com/qgis/QGIS/pull/67673) |
| Rätta kraschen när layoutelement grupperas | [\#61702](https://github.com/qgis/QGIS/issues/61702) | [PR \#67661](https://github.com/qgis/QGIS/pull/67661) |  |
| Rätta krasch när snabbmenyn öppnas för lager i webbläsaren som inte kommer från en databas |  | [PR \#67658](https://github.com/qgis/QGIS/pull/67658) |  |
| Rätta ägarskapet för QObject-underobjekt till kartlager |  | [PR \#67656](https://github.com/qgis/QGIS/pull/67656) |  |
| \[mssql\] Rätta förlust av srid/wkbtype vid initiering | [PR \#67672](https://github.com/qgis/QGIS/pull/67672) | [PR \#67654](https://github.com/qgis/QGIS/pull/67654) |  |
| Rätta saknad information om referenssystem i verktygstips för lager med anpassat referenssystem |  | [PR \#67652](https://github.com/qgis/QGIS/pull/67652) |  |
| Rätta kraschen vid växling mellan rasterlager med och utan stöd för histogram |  | [PR \#67651](https://github.com/qgis/QGIS/pull/67651) |  |
| Rätta kraschen vid stilbyte genom stilhanteraren i lagerstilspanelen |  | [PR \#67599](https://github.com/qgis/QGIS/pull/67599) |  |
| Rätta felet att dockade attributtabeller öppnas sida vid sida i stället för i flikar | [\#65633](https://github.com/qgis/QGIS/issues/65633) | [PR \#67572](https://github.com/qgis/QGIS/pull/67572) | [PR \#67644](https://github.com/qgis/QGIS/pull/67644) |
| Se till att lager-ID:n aldrig blir för långa | [\#67164](https://github.com/qgis/QGIS/issues/67164) | [PR \#67570](https://github.com/qgis/QGIS/pull/67570) |  |
| Rätta undantagen när algoritmer som skapar HTML-filer körs i batchläge |  | [PR \#67560](https://github.com/qgis/QGIS/pull/67560) | [PR \#67567](https://github.com/qgis/QGIS/pull/67567) |
| Ta bort inställningen för skript före och efter körning som inte fungerar | [\#44651](https://github.com/qgis/QGIS/issues/44651) | [PR \#67559](https://github.com/qgis/QGIS/pull/67559) | [PR \#67569](https://github.com/qgis/QGIS/pull/67569) |
| Rätta exporten av animeringar i filmläge från tidskontrollen |  | [PR \#67494](https://github.com/qgis/QGIS/pull/67494) |  |
| Rätta användningen av QgsAbstractProcessingParameterWidgetWrapper via PyQGIS – \#67491 | [\#67401](https://github.com/qgis/QGIS/issues/67401) | [PR \#67491](https://github.com/qgis/QGIS/pull/67491) | [PR \#67511](https://github.com/qgis/QGIS/pull/67511) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)

{{<changelog-category-end >}}

{{<content-end >}}
