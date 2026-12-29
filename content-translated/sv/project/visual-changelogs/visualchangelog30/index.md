---
HasBanner: false
draft: false
releaseDate: '2018-02-23'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.0
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.0{#changelog30 }
![bild1](images/projects/8c7c6c5ded71fa7284d9e31144e2c0cdb02059ee.png)

Utgivningsdatum: 2018-02-23

Den bästa QGIS-utgåvan någonsin! QGIS 3.0 innebär en omfattande omarbetning och upprensning av vårt kära GIS med öppen källkod. QGIS 3.0 innehåller en lång rad ändringar, och här försöker vi beskriva de viktigaste. Vi vill också påminna om att QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom [donationer](http://www.qgis.org/en/site/getinvolved/donations.html?highlight=donate), [sponsring](http://www.qgis.org/en/site/getinvolved/governance/sponsorship/sponsorship.html) eller bidrag till kod, dokumentation, webbplats och annat.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete eller finansierar andra som gör det. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

QGIS får stöd av givare och sponsorer. En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell projektsponsor kan du besöka vår [sponsringssida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsringen hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning. Nedan finns en fullständig lista över aktuella sponsorer. Ett varmt tack till alla våra sponsorer!

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Sponsorer för QGIS version 3.0
{{<fund type="changelog" relativeImgPath=true >}}
### Funktion: Ta bort insticksmodulen dxf2shp
Funktionen finns i OGR och det behövs därför inte längre någon särskild QGIS-insticksmodul för uppgiften.
### Funktion: Ta bort den Oracle-rasterinsticksmodulen som saknar underhåll
### Funktion: Ta bort datakällan TauDEM från bearbetningens kärna
TauDEM är en mycket specialiserad uppsättning verktyg som kräver installation av ytterligare verktyg. Vi har därför gjort den till en separat datakälla för att minska kodbasen i kärnan och underhållsarbetet.
### Funktion: Mer hjälp och konfigurerbar plats för hjälpfilerna för QGIS
Fler hjälpknappar har lagts till för algoritmer och dialogrutor och pekar nu på QGIS dokumentation på nätet.

I inställningarna kan du ange att sammanhangsberoende hjälp ska hämtas från nätet, organisationens nätverk eller den lokala datorn. Du kan också kombinera olika hjälpkällor.

![bild112](images/entries/7c17e43c0c6738c9588f3bef149ca7f3d8a13948.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Flytta Photo-, WebView- och FileName-widgetarna till Attachment
![bild113](images/entries/d2e949a9804de76d196af6e58996165d01350fec.jpeg.400x300_q85_crop.webp)
### Funktion: Ta bort leverantörerna otb och lidartools från bearbetningen
Den nya lösningen är att utveckla insticksmoduler för leverantörerna så att de kan följa den externa programvarans livscykel.
## Användargränssnitt
### Funktion: Aktivera flikar i fristående dockningspaneler
I byggen med Qt \> 5.6 går det att släppa flera fristående dockningspaneler i samma fönster, där de visas som flikar. <https://woboq.com/blog/qdockwidget-changes-in-56.html>

![bild66](images/entries/02137f3073c3f8a32bc505bd4916a8df751db79f.gif)
### Funktion: Stöd för finare zoomsteg med mushjulet
Vissa möss och pekdon, särskilt på Mac, har högre upplösning. De skickar mushjulshändelser ofta men med mindre förändringsvärden. Det gick tidigare inte att zooma snabbt med sådana enheter. Det har rättats i 3.0.

Funktionen utvecklades av Matthias Kuhn
### Funktion: Lägg till sökfält i dialogrutan Konfigurera kortkommandon
Sökning efter åtgärdsnamn och kortkommando stöds

![bild67](images/entries/5f9439417546fff26fe410b5a860a7680b07c53e.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Lokaliseringsfält
Lokaliseringsfältet är ett snabbt, alltid tillgängligt och utbyggbart sökverktyg i QGIS nedre vänstra hörn.

Det kan för närvarande söka efter algoritmer, åtgärder och lagernamn samt markera ett objekt i det aktiva lagret genom att du skriver ett attributvärde.

Det är enkelt att utöka verktyget. Vem som helst kan skapa ett QgsLocatorFilter för sin nationella geokodningstjänst eller för annan sökning på nätet eller i databaser.

![bild68](images/entries/c5eba5f5e5a6745d1a81df88eb55f01a68fcc1ad.gif)

Funktionen utvecklades av Nyall Dawson
### Funktion: Mer direktredigering utan blockerande dialogrutor
- skalning i kartenheter
- redigerare för ColorBrewer och redigerare för begränsade slumpmässiga färggradienter
- redigera färger direkt i en färglista i stilpanelen
- redigera färger och symboler direkt i utskriftslayouten

visas nu direkt i stilpanelen
### Funktion: Visa användarnas färgscheman i menyer
Användare kan nu ange om ett eget färgschema ska visas i färgknapparnas rullgardinsmenyer.

Inställningen finns på fliken Listor i dialogrutan för färgval. Lägg till ett färgschema och markera sedan det nya alternativet "Visa i knappar" i schemats meny.

Det är praktiskt om du har återkommande färgpaletter som du vill ha direkt tillgängliga via färgmenyn.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Färginställning för kartdukens norrpil
Det går nu att ställa in färgen för alla norrpilar på kartduken.

![bild69](images/entries/6a3fa6fb065a02defaa42440f301847e8fbbeb75.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Förbättrad funktion för att spara kartvyn som bild
Funktionen för att spara kartvyn som bild har utökats så att du kan justera skala, upplösning och utbredning direkt. Utbredningen kan begränsas till ett visst förhållande mellan höjd och bredd. Det finns också en funktion för att spara som PDF, så att du snabbt kan exportera kartvyn till en upplösningsoberoende PDF-fil.

![bild70](images/entries/a2adf1e9930f23fa739e68a6e2c55e1b553867b9.png.400x300_q85_crop.webp)

Funktionen finansierades delvis av Andreas Neumann

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Växla synlighet för öppna paneler i huvudfönstret
Tillgängligt via menyn Visa > Växla panelernas synlighet eller kortkommandot **Ctrl+Tab**

![bild71](images/entries/68249b50c2813f4b204cb0305587b2850e7cd61e.gif)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Enhetligare användargränssnitt
Arbetet med att göra gränssnittets kontroller enhetligare, som sponsrades av bidragsprogrammet för QGIS, är klart och har sammanfogats med master. Följande uppgifter ingick i arbetet:
- Alla API:er för **genomskinlighet, opacitet och alfa** har standardiserats till **setOpacity()** och **opacity()**. Metoderna tar ett flyttalsvärde mellan 0 (genomskinlig) och 1 (ogenomskinlig), i enlighet med Qt:s API.
- En **ny komponent, QgsOpacityWidget**, har skapats och används nu överallt i gränssnittet där opacitet anges. Det ger kontrollerna ett enhetligt beteende och utseende.
- **Rotation** har standardiserats i API:et och gränssnittet så att den alltid sker medurs. Alla rotationskomponenter har uppdaterats för att godta värden från -360 till 360.
- Projekt från 2.x med etiketter som använder rotation och datadefinierad rotation **uppgraderas** automatiskt när de öppnas i 3.0
- Skal-API:erna har gjorts enhetliga i hela QGIS. **Den förvirrande blandningen av skalnämnare och faktiska skalor har tagits bort** och alla skalor hanteras nu som skalnämnare. Alla anrop för skalintervall har samma definition av minimi- och maximiskala, vilket också dokumenteras uttryckligen i API:et.
- Alla skalreglage använder nu standardskalwidgetarna för ett enhetligt gränssnitt
- Etiketter använder nu samma definition av minimi- och maximiskala som resten av gränssnittet. Befintliga projekt uppgraderas automatiskt när de öppnas i 3.0.
- De flesta kvarvarande felen kring skalor har rättats, däribland fel som bröt mot de regelbaserade skalgränserna

Tack till styrkommittén för QGIS och projektets givare som finansierade arbetet och gjorde det möjligt!

Funktionen finansierades av QGIS-sponsorer och givare

Funktionen utvecklades av [Nyall Dawson](https://north-road.com)
### Funktion: Öppna lager i en enda grupp
Om du öppnar flera underlager kan du nu öppna dem tillsammans i samma grupp i teckenförklaringen.

![bild72](images/entries/a64155774fee81370dfb5a786cf7386bffb7a089.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kartoza](http://www.kartoza.com)

Funktionen utvecklades av [Etienne Trimaille](https://github.com/Gustry)
## 3D-funktioner
### Funktion: 3D-kartvy och terränggenerering
QGIS har fått en helt ny inbyggd 3D-kartvy! Den visar en 2D-karta, renderad från projektets lager, ovanpå terrängen. Som standard är terrängen ett plant plan, men rasterlager med digitala höjdmodeller kan användas som höjdkälla.

Välj Visa > Ny 3D-kartvy för att lägga till en 3D-vy av projektet. Då skapas en ny dockningspanel med en 3D-kartvy. Du navigerar som i 2D-kartvyer med musen, mushjulet och piltangenterna. Det finns också särskilda kamerakontroller för att rotera och luta kameran i 3D:
- genom att dra med mittenknappen nedtryckt
- genom att hålla ned Skift och dra med vänster musknapp
- genom att hålla ned Skift och använda piltangenterna

![bild121](images/entries/86e6303419d84812266eada5327e74dbc6d507a4.jpg.400x300_q85_crop.webp)

Funktionen finansierades av [QGIS.ORG](https://qgis.org/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: 3D-renderare för kartlager
I standardkonfigurationen renderas kartlagren till 2D-kartbilder ovanpå terrängen. För vissa kartlager kan du dock använda 3D-renderare för att bättre utnyttja 3D-vyn. Med dem visas data som verkliga 3D-objekt. För närvarande stöds detta för vektorlager med alla geometrityper, alltså punkter, linjer och polygoner. Det möjliggör till exempel följande visualiseringar:
- polygoner med byggnaders markytor kan extruderas, eventuellt med datadefinierad höjd, för att ge ett tredimensionellt utseende
- Punkter som anger trädens lägen kan renderas med 3D-symboler för träd, antingen enkla geometriska former eller befintliga 3D-modeller som läses in från ett filformat som stöds

För att konfigurera 3D-renderare använder du stilpanelen eller dialogrutan med vektorlagrets egenskaper. Där finns en ny flik för 3D-renderare.

![bild122](images/entries/311f1b52d068ccca9ef74f9ea1dcba259c7ed674.png.400x300_q85_crop.webp)

Funktionen finansierades av [QGIS.ORG](https://qgis.org/)

Funktionen utvecklades av [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Uttryck
### Funktion: Nya uttrycksvariabler
Lägger till variablerna `@project_crs` och `@project_crs_definition` för att hämta projektets aktuella koordinatreferenssystem
### Funktion: Ny global uttrycksvariabel \@qgis_locale
Returnerar den språk- och regioninställning som QGIS använder. Som standard används systemets aktuella inställning. Om användaren har aktiverat en åsidosättning i QGIS-inställningarna returneras den i stället.

![bild63](images/entries/23e0bd2bc2cd560dad2d2a873e7d9ab98c532fb0.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Nya uttrycksvariabler för kartinställningar
    - map_crs, map_crs_definition: retrieves crs details for map
    - map_units: retrieves units for map (eg 'meters','degrees')
    
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Nya uttrycksfunktioner
**Atlasuttryck**
- **atlas_layerid** och **atlas_layername**: Returnerar id och namn för det aktuella lagret i atlasen.

**Aggregatuttryck**
- **array_agg(expression, group_by, filter)**: Returnerar en array med aggregerade värden från ett fält eller uttryck.

**Arrayuttryck**

Ny grupp med uttrycksfunktioner för att skapa och bearbeta arrayer, även kallade listor. Värdenas ordning i en array spelar roll, medan ordningen på nyckel–värde-par i datastrukturen ’map’ saknar betydelse eftersom värdena identifieras med sina nycklar.
- **array(value1, value2, ...)** : Returnerar en array med alla angivna värden.
- **array_append(array, value)**: Returnerar en array där det angivna värdet lagts till sist.
- **array_cat(array1, array2, ...)**: Returnerar en array med alla angivna arrayer sammanfogade.
- **array_contains(array, value)**: Returnerar sant om en array innehåller det angivna värdet.
- **array_distinct(array)**: Returnerar en array med de unika värdena i den angivna arrayen.
- **array_find(array, value)**: Returnerar index för värdet i arrayen, där det första indexet är 0. Returnerar -1 om värdet saknas.
- **array_first(array)**: Returnerar det första värdet i en array.
- **array_get(array, index)**: Returnerar värdet vid angivet index i en array, där det första indexet är 0.
- **array_insert(array, pos, value)**: Returnerar en array med det angivna värdet infogat på angiven position.
- **array_intersect(array1, array2)**: Returnerar sant om något element i array1 finns i array2.
- **array_last(array)**: Returnerar det sista värdet i en array.
- **array_length(array)**: Returnerar antalet element i en array.
- **array_prepend(array, value)**: Returnerar en array där det angivna värdet lagts till först.
- **array_remove_all(array, value)**: Returnerar en array där alla förekomster av det angivna värdet tagits bort.
- **array_remove_at(array, pos)**: Returnerar en array där elementet vid angivet index tagits bort.
- **array_reverse(array)**: Returnerar arrayen med värdena i omvänd ordning.
- **array_slice(array, start_pos, end_pos)**: Returnerar den del av arrayen som anges av argumenten start_pos och end_pos.
- **array_to_string(array, delimiter, empty_value)**: Sammanfogar arrayens element till en sträng med en avgränsare och en valfri sträng för tomma värden.
- **regexp_matches(string, regex, empty_value)**: Returnerar en array med alla strängar som fångas av grupperna i det angivna reguljära uttrycket, i samma ordning som grupperna förekommer.
- **string_to_array(string, delimiter, empty_value)**: Delar upp en sträng i en array med angiven avgränsare och valfri sträng för tomma värden.

Färguttryck
- **create_ramp(map, discrete)**: Returnerar en färgtoning från en avbildning med färgsträngar och steg.

Datum- och tidsuttryck
- **epoch(date)**: Returnerar antalet millisekunder mellan Unix-epoken och det angivna datumet.

Allmänna uttryck
- **env(name)**: Hämtar en miljövariabel och returnerar dess innehåll som en sträng. Om variabeln saknas returneras NULL.
- **raster_statistic(layer, band, property)**: Returnerar statistik från ett rasterlager. Egenskaper: min/max/avg/range/stdev/sum
- **with_variable(name, value, node)**: Funktionen anger en variabel för den uttryckskod som ges som tredje argument. Det är användbart för komplicerade uttryck där samma beräknade värde behövs på flera ställen.

Geometriuttryck
- **extend(geometry, start_distance, end_distance)**: Förlänger linjesträngar med angivna avstånd i början och slutet.
- **hausdorff_distance(geometry a, geometry b, densify_fraction)**: Returnerar Hausdorff-avståndet mellan två geometrier. Ett mindre avstånd innebär att geometrierna är mer lika.
- **inclination(point_a, point_b)**: Returnerar lutningen från zenit (0) till nadir (180) för riktningen från point_a till point_b.
- **make_circle(center, radius, segment)**: Skapar en cirkelformad, segmenterad polygon.
- **make_ellipse(center, semi_major_axis, semi_minor_axis, azimuth, segment)**: Skapar en elliptisk, segmenterad polygon.
- **make_regular_polygon(center, radius, number_sides, circle)**: Skapar en regelbunden polygon.
- **make_triangle()**: Hjälptext saknas ännu
- **minimal_circle(geometry, segment)**: Returnerar den minsta cirkeln som omsluter en geometri.
- **offset_curve(geometry, distance, segments, join, miter_limit)**: Returnerar en geometri som skapas genom att förskjuta en linjesträng åt sidan. Avstånden anges i geometrins koordinatreferenssystem.
- **oriented_bbox(geom)**: Returnerar en geometri som motsvarar indatageometrins minsta orienterade begränsningsruta.
- **pole_of_inaccessibility(geometry, tolerance)**: Beräknar den ungefärliga otillgänglighetspolen för en yta, alltså den inre punkt som ligger längst från ytans gräns. Funktionen använder polylabel-algoritmen (Vladimir Agafonkin, 2016), en iterativ metod som garanterat hittar den verkliga polen inom angiven tolerans.
- **simplify(geometry, tolerance)**: Förenklar en geometri genom att ta bort noder utifrån ett avståndströskelvärde (Douglas–Peuckers algoritm). Stora avvikelser bevaras och antalet hörn minskas i nästan raka segment.
- **simplify_vw(geometry, tolerance)**: Förenklar en geometri genom att ta bort noder utifrån ett areatröskelvärde (Visvalingam–Whyatts algoritm). Algoritmen tar bort hörn som skapar små areor, till exempel smala utskott eller nästan raka segment.
- **smooth(geometry, iterations, offset, min_length, max_angle)**: Jämnar ut en geometri genom att lägga till noder som rundar av hörnen.
- **single_sided_buffer(geometry, distance, segments, join, miter_limit)**: Returnerar en geometri som skapas genom att buffra endast ena sidan av en linjesträng. Avstånden anges i geometrins koordinatreferenssystem.

**Egenskap för lager**
- **crs_description** returnerar lagrets beskrivning av koordinatreferenssystemet.

Uttryck för avbildningar

Den här gruppen innehåller uttrycksfunktioner för att skapa och bearbeta avbildningsstrukturer (även kallade ordboksobjekt, nyckel–värde-par eller associativa arrayer). Du kan tilldela värden till angivna nycklar. Ordningen på paren saknar betydelse.
- **map(key1, value1, key2, value2, , ...)**: Returnerar en avbildning med alla nycklar som skickats in tillsammans med sina värden.
- **map_akeys(map)**: Returnerar alla nycklar i en avbildning som en array.
- **map_avals(map)**: Returnerar alla värden i en avbildning som en array.
- **map_concat(map1, map2, ...)**: Returnerar en avbildning med alla poster från de angivna avbildningarna. Om två har samma nyckel används värdet från den andra.
- **map_delete(map, key)**: Returnerar en avbildning där den angivna nyckeln och dess värde tagits bort.
- **map_exist(map, key)**: Returnerar sant om den angivna nyckeln finns i avbildningen.
- **map_get(map, key)**: Returnerar värdet för den angivna nyckeln i en avbildning.
- **map_insert(map, key, value)**: Returnerar en avbildning med en tillagd nyckel och ett värde.

**Kartlager**

Ny grupp som listar alla kartlager i det aktuella projektet och returnerar interna lager-ID:n. Den används av många andra uttrycksfunktioner som hänvisar till kartlager.

**Matematiska uttryck**
- **inclination(point_a, point_b)**: Returnerar lutningsvinkeln från zenit (0) till nadir (180) för riktningen från point_a till point_b.

**Operatorer**
- **\~:** Utför en matchning med ett reguljärt uttryck på ett strängvärde.

**Post- och attribututtryck**

Tidigare hette gruppen bara ”Post”
- **get_feature_by_id(layer, feature_id)**: Returnerar objektet med angivet ID i ett lager.
- **is_selected(feature, layer)**: Returnerar om ett objekt är markerat. Utan parametrar kontrolleras det aktuella objektet.
- **num_selected(layer)**: Returnerar antalet markerade objekt i ett visst lager. Som standard används lagret där uttrycket utvärderas.
- **represent_value(value, fieldName)**: Returnerar det konfigurerade representationsvärdet för ett fältvärde. Det beror på vald widgettyp och är ofta användbart för widgetar av typen Värdekarta.
- **uuid()**: Skapar en universellt unik identifierare (UUID) för varje rad med Qt-metoden QUuid::createUuid. Varje UUID är 38 tecken långt.

**Relationer**

Ny grupp som listar alla tillgängliga tabellrelationer i ett projekt. Användbar för funktioner som relation_aggregate.

**Föråldrat**
- **\$scale**: Gammal variabel för att hämta aktuell kartskala. Ersatt av **maps_scale**

**Ändringar**
- Ändring i funktionen **substr()**
  - stöd för negativt startvärde (t.ex. returnerar substr('hello',-2) 'lo')
  - stöd för negativ längd (t.ex. returnerar substr('hello',3,-1) 'll')
  - Längdargumentet är nu valfritt och går som standard till strängens slut (t.ex. returnerar substr('hello world',7) 'world')
- **strpos()** använder nu en enkel sökning efter en sträng i en annan sträng
- **regexp_match()** returnerar nu positionen för en matchning av det reguljära uttrycket

Funktionen utvecklades av flera utvecklare
### Funktion: Gör variabeln @parent tillgänglig i aggregeringsfunktioner
Det går nu att komma åt attribut och geometri från det överordnade objektet i filtret för uttrycksfunktionen ”aggregate”. Därmed kan aggregat beräknas per objekt.

    E.g. max "measurement" for each point_station per polygon_research_area.
    
Eller ett standardvärde för ett attribut vid digitalisering av objekt:

`aggregate(layer:='countries', aggregate:='max', expression:=\"code\", filter:=intersects( $geometry, geometry(@parent) ) )`

![bild64](images/entries/7666e6f1fd7a95ec3e099c27c6bf9ef6b145c956.jpeg.400x300_q85_crop.webp)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://opengis.ch)
### Funktion: Uttrycksfunktionen item_variables i utskriftslayouter
Det här lägger till den nya uttrycksfunktionen item_variables när uttryck används i en layout.

Funktionen tar ett enda argument, id:t för ett element i layouten, och returnerar en avbildning från variabelnamn till värde för elementet. Du kan till exempel infoga text i en etikett genom att hämta egenskaper från ett annat element i layouten:

Infoga kartans skala i en etikett:

`map_get( item_variables( 'map'),'map_scale')`

Infoga x-koordinaten för kartans mittpunkt i en etikett:

`x(map_get( item_variables( 'map'),'map_extent_center'))`

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
## Dokumentation
### Funktion: Förbättrade bearbetningsalgoritmer
Bearbetningsalgoritmerna har setts över och dokumenterats. När du klickar på Hjälp öppnas QGIS webbplats med en utförligare beskrivning av algoritmen och bilder.

![bild65](images/entries/ca710bbcb3e67a83217d5894ccccfcb5103b1bf4.png.400x300_q85_crop.webp)

Funktionen finansierades genom bidragsprogrammet för QGIS

Funktionen utvecklades av [Matteo Ghetta (Faunalia), Alexander Bruy](http://www.faunalia.eu/)
## Symbolik
### Funktion: Datadefinierad synlighet för symbollager
Lägger till en datadefinierad åsidosättning som styr ett symbollagers synlighet. Du kan stänga av ritningen av vissa symbollager för matchande objekt.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Spara och återställa färggradienten för enfälts pseudofärgsrendering
Funktionen utvecklades av Alexander Bruy
### Funktion: Lägg till punkter och tum bland symbolenheterna
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny knappwidget för färggradienter
I QGIS 3.0 har hanteringen av färgtoningar förbättrats med en ny knapp för färgtoningar. Egna inställningar för färgtoningar sparas när projekt öppnas på nytt. Knappen kan invertera färgtoningar överallt i QGIS och ger snabb åtkomst till favorittoningar i snabbmenyn. Det är också enklare att använda katalogerna cpt-city och ColorBrewer

![bild73](images/entries/547ffa26f79435ff28198820bb0d95dc495b4f13.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Ombyggd och uppgraderad stilhantering
Stilhanteringen har uppgraderats grundligt med följande förbättringar:
- Ett nytt system för gruppering av favoriter har lagts till och används som standard i symbolwidgetens lista
- Vald tagg eller smartgrupp i symbollistan bevaras nu när du byter lager och mellan sessioner
- Symbollistan uppdaterar kombinationsrutan för taggar och smartgrupper när kategorier läggs till, byter namn eller tas bort
- Du kan nu tagga symboler och lägga dem till bland favoriterna direkt när du sparar dem i stildatabasen
- För att förenkla stilhanteringen har grupper tagits bort och helt ersatts av taggar
- Taggar har integrerats i gränssnittet för import och export

![bild74](images/entries/bb43cc8a048018b0f54463674ebf2d11bb0abc21.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Ange färg och transparens för flera poster i rasterrenderare
Du kan nu ändra färg och genomskinlighet för flera värden samtidigt i renderarna för enbandig pseudofärg och paletterade raster. Markera värdena i listan och högerklicka för att öppna snabbmenyn.

![bild75](images/entries/dc60a3f5fdc3a6568e8f3b9bf635066fcde9926d.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Visa ett alfareglage i färgknappens rullgardinsmeny
Gör det möjligt att snabbt justera färgens alfavärde

![bild76](images/entries/669437f416c6ef5c18dd87ecdfc52772e0b597c7.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Verktygsfältsåtgärder för rastersträckning i pseudofärgsrenderaren
Funktionen utvecklades av Mathieu Pellerin
### Funktion: Transparensstöd i den palettbaserade renderaren
I QGIS 3.0 kan du ändra opaciteten för enskilda värden i den palettbaserade renderaren.

![bild77](images/entries/603b73fbf8ad7db9cdb43689641eb70326c11bbf.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Automatisk rastersträckning när kartduken uppdateras
Se <https://lists.osgeo.org/pipermail/qgis-developer/2016-September/044393.html>, en uppföljning av automatisk klassificering av pseudofärgsraster när utbredningen ändras.

Funktionen utvecklades av Even Rouault
### Funktion: Styr marginalerna för annoteringsinnehåll
Gör det möjligt att ange vänster-, övre, höger- och nedre marginal för innehållet i en annotering.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Annoteringar kan formges med fyllningssymboler
Annoteringsramar renderas nu med QGIS symbolmotor, vilket innebär att alla befintliga fyllningsstilar kan användas för att formge ramarna.

Även ritanpassningseffekter och datadefinierade symbolparametrar.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Renderare för punktkluster
En ny symbolrenderare grupperar närliggande punkter till en enda markörsymbol. En valfri etikett visar antalet objekt som har samlats i symbolen.

Dessutom har renderaren för punktförskjutning fått följande förbättringar:
- Punkter tilldelas nu den grupp som ligger närmast, så att de tidigare inte hamnar i den första gruppen inom sökavståndet. I vissa fall hamnade objekt tidigare i ett mer avlägset kluster, vilket gav mindre förutsägbara klustermönster
- Enskilda punkter visas nu korrekt med sitt eget markeringstillstånd
- Även omfattande kodrensning och dokumentation.

För utvecklare: QgsPointDisplacementRenderer har delats upp så att en ny abstrakt basklass, QgsPointDistanceRenderer, hanterar identifiering av kluster och gruppering av punkter. Den nya klusterrenderaren återanvänder basklassen för att undvika duplicerad kod.

Läs mer om [insamlingsprogrammet](https://north-road.com/qgis-cluster-renderer-crowdfunding/).

![bild78](images/entries/a9a26b2c7154f918f8b218c2e01f3b38f599436a.png.400x300_q85_crop.webp)

Funktionen finansierades av Andreas Neumann, Qtibia Engineering (Tudor Barascu), Karl-Magnus Jönsson, Geonesia (Nicolas Ponzo) och många ytterligare anonyma bidragsgivare vars generösa stöd också uppskattas högt!

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/qgis-cluster-renderer-crowdfunding/)
### Funktion: NYA ALGORITMER FÖR KARTFÄRGLÄGGNING I QGIS 3.0
Se <http://nyalldawson.net/2017/02/new-map-coloring-algorithms-in-qgis-3-0/>

![bild79](images/entries/1a507363f0c35065d8c2751e167531b96600d700.png.400x300_q85_crop.webp)

Funktionen utvecklades av Nyall Dawson
### Funktion: Nytt färggradientsalternativ för \"förinställda\" färger
Det går att använda en färgtoning som består av en lista med valda färger. Tidigare gick det inte att klassificera en renderare med en lista över färger som du redan hade valt. Du kunde ändra färgerna manuellt efter klassificeringen, men det blir omständligt om du ofta använder samma färgschema. Funktionen liknar färgtoningsalternativen i ColorBrewer, men låter dig välja en egen förinställd färglista (Cynthia Brewer är ju inte den enda kartografiska färgexperten!)

![bild80](images/entries/ea1e2fe7215ea888b9de00329e230f6b665610a6.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Tillåt tillfällig inaktivering av symbollager
En ny kryssruta längst ned i varje symbollagers egenskaper styr om lagret är aktiverat. Inaktiverade lager ritas inte, men sparas och kan aktiveras senare. Det gör det enklare att justera symbolens utseende utan att helt ta bort ett symbollager.

![bild81](images/entries/555204a38e13852e4717179a9981cb522244613a.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Enkel stilhantering för diskreta raster
I QGIS 3.0 har den befintliga paletterade rasterrenderaren anpassats för att göra det enkelt att formge diskreta rasterlager, till exempel marktäckningsraster eller booleska raster. Välj den omdöpta renderaren \"Paletterad/Unika värden\" och klicka på \"Lägg till unika värden\" för att läsa in alla unika rastervärden från lagret. De tilldelas automatiskt en färg utifrån vald färgtoning.

Beräkningen av unika värden sker i en bakgrundstråd så att gränssnittet förblir responsivt för stora rasterlager och fjärrlager. Du kan också lägga till enskilda klasser manuellt och ändra tillhörande pixelvärde för befintliga klasser. Det går att ta bort flera klasser samtidigt och ändra färg, genomskinlighet och etiketter för flera klasser på en gång.

Färgpaletter kan läsas in från textfiler i formaten ESRI clr, GDAL och GRASS färgtabeller. Du kan spara paletter i en clr-textfil för delning.

![bild82](images/entries/536a7bce4d526e2d5fbeeb3189de6f60b2d79256.png.400x300_q85_crop.webp)

Funktionen finansierades av Stéphane Henriod, Satelligence (<http://satelligence.com/>), Bird’s Eye View (<https://www.birdseyeviewgis.com/>) och andra anonyma bidragsgivare

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Etikettering
### Funktion: Tillåt teckenstorlek för etiketter i mm eller pixlar
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Det anpassade etikettverktygsfältet är nu alltid aktiverat
Tack vare den nya lagringen av **hjälpdata** och den redigerbara kopplade tabellen är manuell anpassning av etiketter alltid aktiverad. Du behöver inte längre lägga till särskilda fält i datakällan för att ändra etikettposition, rotation eller andra etikettinställningar och aktivera verktygsfältet. **Du slipper kopiera skrivskyddade datakällor och kan etikettera mycket snabbare!** **Observera** att etiketterna **bara sparas tillsammans med projektfilen**, i en .qgd SQLite-databas eller inuti den zippade .qgz-projektfilen om du väljer det formatet. Glöm inte att dela .qgd-filen om du vill dela projektfilen.

För avancerade användare finns det gamla sättet att ha datadefinierade fält i datakällan kvar. Ange dem i lageregenskaperna som tidigare!

![bild83](images/entries/546a77b230bf9b0b28bf61bb231b78cbb6bd5b5f.png.400x300_q85_crop.webp)

Funktionen finansierades av [French ministry of Ecology and Sustainable Developpement](https://www.ecologique-solidaire.gouv.fr/)

Funktionen utvecklades av [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
## Diagram
### Funktion: Datadefinierbara egenskaper
Stöd för fler datadefinierade egenskaper för diagram:
- Avstånd
- Prioritet
- Z-index
- Är hinder
- Visa
- Visa alltid
- Diagrammets startvinkel

Funktionen finansierades av bidragsprogrammet för QGIS

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
## Rendering
### Funktion: Stöd för direktuppdaterade lager
QGIS 3.0 stöder nu realtidslager. De renderas om automatiskt med ett tidsintervall som du anger, utan flimmer. Realtidslager passar för att följa data som ändras kontinuerligt, till exempel en fordonsflotta eller en fågelflock som du har telemetridata för.

![bild84](images/entries/5a9cd3df6f804b903fee30a08f7018887c1d8710.gif)

Funktionen utvecklades av Kartoza och North Road
### Funktion: Uppdatera lager eller utlös lageråtgärder med PostgreSQL-signalen NOTIFY
Som komplement till realtidslagren kan QGIS nu utlösa åtgärder eller uppdatera lager först när databasen meddelar att något ska göras. Det kräver färre resurser än regelbundna uppdateringar. Du kan till och med programmera en chattapplikation i QGIS med detta :)

Se <https://vimeo.com/236604742>

<http://oslandia.com/en/2017/10/07/refresh-your-maps-from-postgresql/>

Funktionen finansierades genom [QGIS.orgs bidragsansökan](https://qgis.org)

Funktionen utvecklades av [OSLANDIA - Vincent Mora](https://github.com/vmora)
### Funktion: Cachelagra etiketteringsresultat för att undvika onödig omritning
Ändringen gör att etiketteringsresultatet kan sparas som en bild i cachen efter att kartan har renderats. Om bilden kan återanvändas vid nästa rendering slipper alla lager som deltar i etiketteringen ritas om och etikettplaceringen beräknas på nytt. **Kartvyn uppdateras alltså mycket snabbare när ett lager UTAN ETIKETTER ändras**. Om ett lager som ingår i etiketteringen ändras måste alla etiketterade lager fortfarande ritas om helt.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Rutnätsrenderare för punktförskjutning
Rutnätsrenderare för punktförskjutning

![bild85](images/entries/0247dfa555b6a80139f399b69071a2cc9bd278b3.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Muhammad Yarjuna Rohmat (Kartoza)](http://www.kartoza.com)
## Digitalisering
### Funktion: Markera ett intervall av hörn med nodverktyget
Med funktionen kan du välja ett **intervall av hörn** i ett objekt.

Aktivera funktionen med **Skift+R** och klicka sedan på start- och slutpunkten i ett objekt. Då markeras alla hörn mellan dem.

Du kan avbryta intervallmarkeringen när som helst genom att högerklicka eller trycka på Esc.

För slutna kurvor (polygoner) kan du välja den ”längre” vägen runt ringen genom att hålla ned **Ctrl** när du klickar på den sista punkten.

![bild86](images/entries/b44524fe2864249a334cb7d21fd1a0c1d885ff15.gif)

Funktionen finansierades av [det franska ministeriet med ansvar för ekologi](https://www.ecologique-solidaire.gouv.fr/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funktion: Lägg till alternativ för standardvärde för Z
Skapa GeoPackage-filer och shapefiler med möjlighet att ange Z-värden

![bild87](images/entries/80e8c78a1b38dfde5120144fac7354e800b9daff.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Lisovenko och Paul Blottiere
### Funktion: Flyttning av objekt stöder nu avancerad digitalisering
Flytta ett objekt genom att klicka på det och sedan på den nya platsen. Använd panelen för avancerad digitalisering och kortkommandot för att begränsa vinklar och avstånd eller ange exakta X- och Y-värden.

Funktionen utvecklades av Denis Rouzaud
### Funktion: Kartverktyget för att flytta objekt kan nu kopiera och flytta dem
Det här gör att du kan duplicera och flytta ett markerat objekt i en enda åtgärd.

![bild88](images/entries/eea327329365ad80c7fc3363ad0fb455fc9d4335.png.400x300_q85_crop.webp)

Funktionen utvecklades av Denis Rouzaud
### Funktion: Spårning med förskjutning
Du kan nu använda verktyget för spårande digitalisering med en förskjutning, som visas på bilden.

![bild89](images/entries/974604dc8908668c2d727e12975707560cffb493.gif)

Funktionen finansierades av [d.b.g. Datenbankgesellschaft mbH](http://www.datenbankgesellschaft.de/)

Funktionen utvecklades av [Martin Dobias](http://www.lutraconsulting.co.uk)
### Funktion: Ombyggt hörnverktyg
Nodverktyget, som nu heter hörnverktyget, har byggts om för att bli flexiblare. Några av de viktigaste ändringarna är:
1. Tidigare behövde du först välja ett objekt och sedan redigera dess hörn. Nu kan verktyget arbeta med flera objekt samtidigt. Du kan enkelt markera hörn från flera objekt och flytta eller ta bort dem på en gång. Om du vill begränsa urvalet till vissa objekt markerar du dem först med markeringsverktyget. Vertexverktyget arbetar då bara med dessa objekts hörn.
2. Verktyget kan nu arbeta med alla lager i redigeringsläge samtidigt. Det gör det mycket enklare att flytta objekt som hör ihop men finns i olika lager. Det aktuella lagret prioriteras fortfarande om det finns flera vertexar att välja mellan.
3. Objekt och deras hörn markeras när du för muspekaren över dem, vilket ger tydligare visuell återkoppling.
4. I QGIS 2.x flyttades hörn genom att klicka på ett hörn, dra det med vänster musknapp nedtryckt och släppa knappen på målplatsen. Nu klickar du först på ett hörn, flyttar det utan att hålla ned någon musknapp och klickar igen på målplatsen. Skälen till ändringen är följande:
5. det är lättare att placera noder exakt utan att hålla musknappen nedtryckt hela tiden
6. det går att undvika att flytta noder av misstag
7. det går att avbryta åtgärden
8. du kan panorera kartan genom att trycka på mellanslag medan noden flyttas

Läs mer på <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/69>

![bild90](images/entries/c2761555d13be6b8a1893da2bd3240dd6343c9a6.gif)

Funktionen finansierades av [QWAT](http://qwat.org/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Hörnverktyget: mittpunktsmarkörer för att lägga till hörn
Det förbättrade hörnverktyget visar nu extra markörer mitt på objektens linjesegment. När du klickar på en sådan markör läggs ett nytt hörn till. Det går fortfarande att lägga till hörn genom att dubbelklicka på segment.

![bild91](images/entries/b47f105d5ea3ecf5176a8296cc386c65bce21da7.gif)

Funktionen finansierades av [QWAT](http://qwat.org/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Hörnverktyget: fortsätt en linje
När du redigerar linjesträngar med hörnverktyget och för musen mot den första eller sista hörnet visas en extra markör strax intill ändpunkten. Klicka på markören för att lägga till ett hörn i geometrins ände.

![bild92](images/entries/b355e0701d6b395d25a965cc7d31b9f8acce49d7.gif)

Funktionen finansierades av [QWAT](http://qwat.org/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Hörnverktyget: stöd för panelen för avancerad digitalisering
Panelen för avancerad digitalisering fungerar nu även med hörnverktyget. Du kan ange koordinater för nya eller befintliga hörn i panelen, precis som med andra digitaliseringsverktyg.

![bild93](images/entries/297f18356a626066332b4c28e13ce4c94bb70166.gif)

Funktionen finansierades av [QWAT](http://qwat.org/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Datahantering
### Funktion: Panorera till aktuellt objekt i attributtabellen
![bild94](images/entries/2f488f086cb64fb0394d1848b4a41f28f80a2adf.gif)

Funktionen utvecklades av Marco Hugentobler
### Funktion: Karta över referenssystemets utbredning i projektegenskaperna
![bild95](images/entries/d56d5d68aff5b7f10999751041490769b79e619d.png.400x300_q85_crop.webp)
### Funktion: Stöd för hjälplagring
En ny flik i vektorlagerets egenskaper används för att hantera hjälplagring:

En ny åtgärd, *Lagra data i projektet*, finns i menyn för datadefinierade egenskaper och förenklar hanteringen av hjälpdata för en egenskap:

Hjälpdata lagras i en SQLite-databas som hanteras via OGR-datakällan för att hålla databasfilen så liten som möjligt. Databasfilen (med filändelsen *.qgd*) sparas antingen bredvid projektfilen eller bäddas in direkt i det nya formatet *.qgz*.

Se den ursprungliga [pull-begäran](https://github.com/qgis/QGIS/pull/5086) och den här artikeln [som förklarar mer](http://oslandia.com/en/2017/10/17/auxiliary-storage-support-in-qgis-3/)

![bild96](images/entries/f0fded6f5276d4b7e51b11834bad3d615e2b4f2d.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Paul Blottiere / Oslandia](http://oslandia.com/)
### Funktion: Ombyggd metadatahantering
Metadatasystemet i QGIS har gjorts om. I QGIS 3.0 inför vi ett eget formaliserat internt metadataschema som är skilt från QGIS projektfilformat. Nya API-funktioner gör det möjligt att läsa och skriva metadata för lager. Visningen av metadata har skilts från redigeringen och ett nytt verktyg för metadataredigering har lagts till. Metadata sparas för närvarande i projektfilen. De kan också sparas som en XML-fil bredvid filbaserade lager eller i en lokal SQLite-databas för fjärrlager, till exempel PostGIS.

Du kan läsa mer om övervägandena bakom utformningen i QGIS förslag till förbättring, [QEP-92](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/91)

Observera att detta är den första fasen i utvecklingen av en fullständig och standardenlig metadatainfrastruktur för QGIS. Vi söker ytterligare finansiering för att genomföra en mer komplett lösning. Se [det här dokumentet](https://docs.google.com/document/d/1twE8J345Sz1rk1z34672eqlEiL2mJT4bZbuF5oRTCoM/edit?usp=sharing) för information om planerade arbetspaket som behöver finansieras.

Specifikationen för QGIS metadataschema finns [här](https://github.com/qgis/QGIS/blob/master/resources/qgis-resource-metadata.xsd).

Den främsta finansiären var [World Bank/GFDRR](https://www.gfdrr.org), med ytterligare finansiering från [NINA](https://www.nina.no/english).

![bild97](images/entries/a26adc99ea62733e65222769095537e3be3fb29a.png.400x300_q85_crop.webp)

Funktionen finansierades av [WorldBank/GFDRR](http://gfdrr.org)

Funktionen utvecklades av [Kartoza och medarbetare](http://kartoza.com)
### Funktion: Gemensam dialogruta för datakällor
En gemensam dialogruta för att hantera datakällor och läsa in lager.

![bild98](images/entries/3d6a40ee709ca4f18d8532291f3cbc97997f1932.gif)

Funktionen finansierades av Boundless

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Verktyget OSM Downloader har tagits bort
Vi har tagit bort verktyget OSM Downloader som fanns i QGIS 2.x. Vi rekommenderar att du i stället använder insticksmodulen QuickOSM, som har anpassats till QGIS 3.0.
## Formulär och komponenter
### Funktion: Styr etiketter för enskilda redigeringswidgetar
I redigeraren för dra och släpp kan du dubbelklicka på ett objekt för att styra om dess etikett ska visas.

Funktionen utvecklades av Matthias Kuhn
### Funktion: Konfigurera knapparna för att länka och avlänka objekt i relationsredigeraren
Funktionen utvecklades av Matthias Kuhn
### Funktion: Villkorsstyrd visning av flikar och grupprutor
Ett nytt alternativ gör att flikar och grupprutor i formulär från dra och släpp-redigeraren kan visas eller döljas enligt ett villkor. Dubbelklicka i redigerarens träd i gränssnittet för fältkonfiguration för att ställa in detta. Ett uttryck kan styra synligheten. Det utvärderas på nytt varje gång värden i formuläret ändras och fliken eller grupprutan visas eller döljs därefter.

Funktionen utvecklades av Matthias Kuhn
### Funktion: Smartare val av standardwidgetar för redigering
Widgetarna kan nu ange hur väl de passar för en viss fälttyp. Det ger bättre standardval.

Insticksmoduler kan också läggas till för att välja komponenttyp utifrån extern information. En av dem använder en tabell i PostgreSQL där komponenttyp och konfiguration kan anges för varje fält.

Välj automatiskt RelationReference-widgetar för främmande nycklar.

Funktionen utvecklades av Patrick Valsecchi
### Funktion: Fältbegränsningar kan göras obligatoriska eller valfria
Villkor som inte är tvingande visar bara en varning och hindrar inte att objektet sparas. Tvingande villkor hindrar användaren från att spara objekt som inte uppfyller dem. Nu finns alltså mjuka varningar! Alla villkor som datakällan upptäcker är alltid tvingande.

![bild99](images/entries/da468dc209eb7e7da3696ee26850af6b9017312c.png.400x300_q85_crop.webp)

Funktionen finansierades av OpenGIS.ch

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Lägg till lagerbaserade åtgärder
Attributtabellen har en ny knapp för att utlösa åtgärder som gäller hela lagret i stället för enskilda objekt. De utförs normalt för alla objekt eller för urvalet.

Funktionen utvecklades av Matthias Kuhn
### Funktion: Visa fältvärden i automatisk komplettering vid formulärfiltrering
Autokompletteringen uppdateras i bakgrunden så att gränssnittet förblir responsivt även om den kopplade tabellen innehåller miljontals poster.

Den används nu som sökkomponent för textfält. Du ser den i bläddrarfönstret om du ställer in filtret på ett textfält eller om du väljer ett lager och trycker på F3 för att markera eller filtrera med formulär.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Kortkommandon för att zooma till och blinka till objekt i formulärmarkeringen
Gör det mycket snabbt att navigera till och identifiera objekt som matchar kriterierna i formuläret

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Lägg till mellan/inte mellan för numeriska fält vid formulärmarkering
![bild100](images/entries/4bfb34794edbff35e6336c165993278e9a515644.jpeg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
## Lagerpanelen
### Funktion: Åtgärden Dölj avmarkerade lager
Gör det möjligt att snabbt dölja alla avmarkerade lager. Det är användbart i stora projekt när du vill dölja alla utom ett par lager

![bild101](images/entries/a8419d6027de9351afa6f8a99700509b24cc7418.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ändrat beteende för lagers synlighet i grupper
- När du markerar eller avmarkerar en grupp ändras inte underobjektens kryssrutor. En nod är synlig om både den och alla dess överordnade noder är markerade.
- En grupp har inte längre något delvis markerat tillstånd
- **Ctrl+klick** på en omarkerad grupp markerar gruppen och alla dess underordnade noder.
- Ett klick på ett omarkerat lager markerar lagret och alla dess överordnade noder.
- **Ctrl+klick** på en markerad grupp avmarkerar gruppen och alla dess underordnade noder.
- **Ctrl+klick** på ett markerat lager avmarkerar lagret och alla dess överordnade noder.
- Åtgärderna finns på snabbmenyn i trädvyn.
- Lager som är osynliga för att de själva eller deras överordnade noder är avmarkerade visas nedtonade.

Funktionen utvecklades av Even Rouault
## Kartlayout
### Funktion: Styr ritningen av tabellens vågräta och lodräta rutnätslinjer
Du kan nu styra renderingen av vågräta och lodräta linjer oberoende av varandra i tabeller i kartutläggaren. Det ger fler möjligheter att formge tabellerna direkt i QGIS.

![bild102](images/entries/ac1b2079c9e6c19747322d246d666df7e3c4ac0d.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Dra en QPT-fil till QGIS för att skapa en layout från en mall
Funktionen finansierades av [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Anpassa radavståndet för etiketter i layoutens teckenförklaring
Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Välj koordinatreferenssystem för kartobjekt
Kartelementens koordinatreferenssystem kan nu skilja sig från kartvyns och projektets. Olika kartelement kan också ha olika system. En översiktskarta kan till exempel ha ett annat system än huvudkartan.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Skift begränsar linjevinklar vid ritning av polylinjer och polygoner
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Fler datadefinierbara reglage
**Ram- och bakgrundsfärger** för element. Datadefinierade **SVG-färger och konturbredd för bildelement i kartutläggaren**, särskilt användbart för norrpilar. Datadefinierade **titlar och kolumnantal för teckenförklaringar**. Datadefinierade **färger och linjebredd för skalstockar**.

Funktionen finansierades av bidragsprogrammet för QGIS

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ombyggd kartlayout
Det här är en omfattande omarbetning av hur layouter hanteras i QGIS-koden.

Viktiga ändringar är:
- Den nya klassen QgsLayoutManager lagrar och serialiserar eller deserialiserar layouter. En QgsLayoutManager är kopplad till QgsProject, vilket gör projektets layouter tillgängliga från kärnkoden. All layouthantering har flyttats från applikationen till kärnan. Därmed kan servern och andra program, som QField och roam, komma åt projektlayouter utan att behöva tolka känslig XML-kod.
- Fönster för kartutläggaren skapas nu vid behov och förstörs när de stängs. När projekt läses in behöver därför inte alla fönster och komponenter för varje layoutelement skapas på en gång. **Det var tidigare den främsta orsaken till att projekt med layouter lästes in så långsamt**. Även komponenterna för att konfigurera layoutelement skapas först när ett element markeras.
- En annan fördel är att **ett Qt-fel som hindrade fristående dockningspaneler i kartutläggarens fönster nu undviks**. Nu kan du frigöra panelerna för element, layout med mera, vilket underlättar arbete i helskärm med flera bildskärmar.
- **Omarbetat API för kartutläggaren via iface**. Eftersom utläggarfönster bara finns när de är öppna har alla iface-metoder för kartutläggaren gjorts om för att tydligt gälla öppna fönster. Ett enkelt gränssnitt för kartutläggaren har också lagts till så att insticksmoduler och skript kan arbeta med fönstren via ett stabilt API. Det är än så länge grundläggande men kan utökas med fler möjligheter för insticksmoduler att samverka med fönstren
- Omfattande rensning och borttagning av kod

Mer information finns på <https://north-road.com/qgis-layout-and-reporting-engine-campaign/>

![bild103](images/entries/fa298be4fea348f58b9bd2f4bea30f2e7f1c2ee5.png.400x300_q85_crop.webp)

Funktionen finansierades av den schweiziska QGIS-användargruppen och många fler!

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Analysverktyg
### Funktion: Räkna unika rastervärden i bearbetningsverktygen
<http://imhere-asia.com/blog/post/qgis-raster-layer-unique-values-count>

Funktionen utvecklades av <http://imhere-asia.com/>
## Bearbetning
### Funktion: Ny algoritm för att förskjuta linjer
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny algoritm för ensidiga buffertar
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Välj förenklingsmetod i förenklingsverktyget
Nu kan användaren välja metod när algoritmen för att förenkla geometrier körs. Alternativen är den befintliga avståndsbaserade algoritmen (Douglas–Peucker), den areabaserade algoritmen (Visvalingam) och snäppninging till rutnät.

I synnerhet Visvalingams metod ger ofta en mer kartografiskt tilltalande förenkling än de vanliga avståndsbaserade metoderna.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Stöd för geometrityper i modellers utdata
Indata till modellens underordnade algoritmer filtreras nu så att endast de som genererar lämpliga geometrityper visas för nästa algoritm.

Funktionen utvecklades av Alexander Bruy
### Funktion: Vinkeltröskel för utjämningsalgoritmen
Lägg till ett alternativ i QgsGeometry::smooth för att undvika att jämna ut segment som är kortare än ett visst tröskelvärde eller skarpa hörn med en vinkel över ett tröskelvärde.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Bättre stöd för Z- och M-dimensioner och böjda geometrier
Många fler algoritmer tar nu hänsyn till Z- och M-värden och bevarar informationen. Många algoritmer bevarar också böjda geometrier korrekt utan att tvinga dem att delas upp i raka segment.
### Funktion: Rasteranalysalgoritmer i bearbetningsverktygen
Följande algoritmer från insticksmodulen Raster Analysis har lagts till i bearbetningsverktygen:
- Exponering
- Lutning
- Kupering
- Terrängskuggning
- Relief

Algoritmerna kan nu användas i skript, modeller och batchbearbetning.

![bild104](images/entries/f5980f4840b9c822e5a228ec03da59168cd9c5e9.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Ny algoritm för att extrahera specifika noder
Algoritmen gör det möjligt att extrahera specifika noder från geometrier. Du kan till exempel extrahera den första eller sista noden i geometrin.

Algoritmen tar emot en kommaseparerad lista med nodindex, där 0 anger den första noden, 1 den andra och så vidare. Negativa index används för att extrahera noder från slutet av geometrin. Exempelvis anger -1 den sista noden och -2 den näst sista.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Gör zonstatistiken från insticksmodulen Zonal statistics tillgänglig i verktygslådan
Funktionen utvecklades av Alexander Bruy
### Funktion: Lägg till en algoritm för att köra SQL i SpatiaLite
Funktionen utvecklades av Mathieu Pellerin
### Funktion: Ny algoritm för att förlänga linjer
Gör det möjligt att förlänga linjesträngar ett angivet avstånd i början och slutet.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny algoritm för extrahering efter uttryck
Filtrerar ett indatalager med ett uttryck

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Lägg till en algoritm för import till SpatiaLite
Funktionen utvecklades av Mathieu Pellerin
### Funktion: Interpoleringsalgoritmer
Gör IDW- och TIN-interpolering från insticksmodulen Interpolation tillgängliga i verktygslådan

Därför har insticksmodulen Interpolation tagits bort

Funktionen utvecklades av Alexander Bruy
### Funktion: Ny algoritm för att beräkna geometri med uttryck
Algoritmen uppdaterar befintliga geometrier eller skapar nya för indatans objekt med hjälp av ett QGIS-uttryck. Det gör det möjligt att utföra komplexa geometriändringar med uttrycksmotorns alla möjligheter att bearbeta och skapa geometrier för utdataobjekten.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Algoritm för att snäppa geometrier till lager
Portera insticksmodulen Geometry Snapper till bearbetningsverktyget

Algoritmen för att snäppa geometrier kan snäppa till andra lagertyper och stöder punkt- och linjelager

Algoritmen för att snäppa till lager tar emot en lägesparameter. Ett nytt alternativ prioriterar den närmaste punkten på geometrin. Tidigare prioriterades noder även om en nod låg längre från indatageometrin än ett segment. Det nya alternativet snäpper till närmaste punkt oavsett om den ligger på en nod eller ett segment.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny indatatyp för uttryck
Den nya indatatypen är avsedd för uttryck. Uttrycksindata kan kopplas till ett överordnat lager så att uttrycksbyggaren visar rätt fält och lagervariabler.

Den är avsedd för algoritmer som uttryckligen kräver ett uttryck, till exempel Välj efter uttryck och Extrahera efter uttryck.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: SplitWithLines
Byt namn på algoritmen SplitLinesWithLines till SplitWithLines. Godta även polygoner som indata. Använd bara markerade linjer för delningen om bearbetningen är inställd på att använda urvalet. Skriv ett loggmeddelande vid försök att dela flerdelade geometrier. Uppdatera hjälpen.

Funktionen utvecklades av Bernhard Ströbl
### Funktion: Algoritm för otillgänglighetspol
En bearbetningsalgoritm beräknar en ytas otillgänglighetspol, alltså den inre punkt som ligger längst från ytans gräns. Funktionen använder polylabel-algoritmen (Vladimir Agafonkin, 2016), en iterativ metod som garanterat hittar den verkliga polen inom angiven tolerans. Snävare toleranser kräver fler iterationer och längre beräkningstid.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Extrahera efter attribut kan välja NULL- och icke-NULL-värden
Stöd för filtrering efter om ett attributvärde är NULL eller inte NULL

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Algoritm för att skapa attributindex
Gör det möjligt att skapa ett index för ett attribut i ett lager för snabbare attributbaserad filtrering

Stödet beror på lagrets underliggande datakälla

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny algoritm för att ta bort geometrier
Tar bort alla geometrier från ett indatalager och returnerar objekten med enbart attribut.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny allmän algoritm för grundläggande fältstatistik
Ersätter de befintliga algoritmerna för grundläggande statistik för numeriska fält och strängfält och lägger till stöd för datum-, tids- och datum/tid-fält.

En enda gemensam algoritm gör modellerna flexiblare när fälttypen inte är känd i förväg.

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Flytta värmekartsinsticksmodulen till bearbetningsalgoritmerna
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny algoritm för att ortogonalisera geometrier
Lägger till en algoritm som försöker göra vinklar i geometrier räta eller räta ut dem till raka linjer

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Algoritmer för nätverksanalys
lägg till algoritmer för kortaste väg och serviceområden i bearbetningsverktygen

Gör det också möjligt att beräkna kortaste vägen från en punkt till alla punkter i ett lager eller från alla punkter i ett lager till en slutpunkt. Det går även att skapa serviceområden för alla punkter i ett lager.

Insticksmodulen Roadgraph har därför tagits bort.

Funktionen utvecklades av Alexander Bruy
### Funktion: Exportera bearbetningsmodeller som PDF/SVG
Utöver export av bearbetningsmodeller som bitmappsbilder går det nu att exportera dem som upplösningsoberoende PDF- och SVG-filer. Det gör att modellerna kan exporteras med hög upplösning och infogas i artiklar och böcker för publicering.

![bild105](images/entries/0ad81df99f01b91d2421263ad35fdc4430c483e0.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Ny algoritm för att tömma tabeller
Tar oåterkalleligt bort alla objekt från en tabell. Använd med försiktighet!

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Alternativet Hantering av ogiltiga objekt har lagts till
Funktionen utvecklades av Victor Olaya
### Funktion: Algoritm för att rätta ogiltiga geometrier med den inbyggda implementationen av makeValid()
Funktionen utvecklades av Alexander Bruy
### Funktion: Lägg till sökning i dialogrutan Hämta skript och modeller
Funktionen utvecklades av Alexander Bruy
### Funktion: Allmän centroidalgoritm
Ombyggd centroidalgoritm som hanterar lager som inte innehåller polygoner

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Förbättrad algoritm för att extrahera noder
Algoritmen för att extrahera noder sparar nu nodindex, avstånd längs linjen och vinkeln vid noden

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Ny algoritm för att flytta punkter
Gör det möjligt att förskjuta geometrier i x- och y-led

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Förbättrat modelleringsfönster
Fönstret för bearbetningsmodeller har förbättrats på flera sätt i denna utgåva. Förbättringarna omfattar: zoomkontroller i verktygsfältet, möjlighet att flytta panelerna för indata och algoritmer samt möjlighet att frigöra panelerna ovanför bearbetningsfönstret

![bild106](images/entries/d7d74d9113516f51289380755f1862324c83feb5.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Ny rapportalgoritm för unika rastervärden
En ny algoritm har lagts till i bearbetningsverktygen som returnerar antal och area för varje unikt värde i ett angivet rasterlager.

![bild107](images/entries/096af77b050265c85d7ee203c2ab4d974b8be126.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Ta bort datakällan TauDEM från bearbetningens kärna
Vi har tagit bort datakällan TauDEM från bearbetningsverktygen.

![bild108](images/entries/c48a25965a147b866502d10771bea3e831a4d28e.jpeg.400x300_q85_crop.webp)
### Funktion: Hämta en fil från bearbetningsverktygen
Hämta en fil från bearbetningsverktygen. Fråga ett fjärr-API efter GeoJSON

Funktionen utvecklades av [Etienne Trimaille](https://github.com/Gustry)
### Funktion: Optimerad algoritm för punkter längs geometri
Hanterar även polygongeometrier och NULL-geometrier samt registrerar den ursprungliga linjens vinkel tillsammans med avståndet för varje punkt.

![bild109](images/entries/9b24dc337e4896a8be9b0e651e32b3dc9cb11593.png.400x300_q85_crop.webp)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Algoritm för sortering efter uttryck
Funktionen finansierades av [DFAT/DMI](http://dfat.gov.au/pages/default.aspx)

Funktionen utvecklades av [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Program- och projektalternativ
### Funktion: Nytt komprimerat projektformat .qgz
För länge sedan diskuterade vi på utvecklarnas e-postlista ett behållarformat som kunde lagra XML-filen och andra resurser. Det är nu möjligt och fortfarande valfritt. Funktionen för hjälpdatalagring använder formatet för att lagra den tillhörande .qgd-databasen i SQLite. Vi hoppas att kommande versioner kan bädda in fler resurser som SVG-filer, färgtoningar, datakällor och bilder…

![bild110](images/entries/b954811defffce51a7375ae24c640e0d1dcf88da.png.400x300_q85_crop.webp)

Funktionen finansierades av [French ministry of Ecology and Sustainable Developpement](https://www.ecologique-solidaire.gouv.fr/)

Funktionen utvecklades av [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Funktion: Stöd för användarprofiler
Alla användarinställningar, insticksmoduler med mera läses nu in från den plats för programdata som gäller för respektive plattform. Katalogen .qgis3/2 används inte längre. Inställningar och insticksmoduler i varje profil är nu åtskilda från de andra profilerna

Det här möjliggör olika körmiljöer beroende på användarens behov, till exempel test, produktion eller demonstration.

Profilmenyn låter dig växla mellan profiler eller skapa nya.

![bild111](images/entries/82d90b2a02b84584279b5e2b75774631a0cd4a44.jpeg.400x300_q85_crop.webp)

Funktionen utvecklades av [Nathan Woodrow](https://github.com/NathanW2)
## Bläddraren
### Funktion: Dra och släpp lager från lagerträdet till bläddrarpanelen
Gör det till exempel enkelt att lagra tillfälliga lager i PostGIS

Funktionen utvecklades av Martin Dobias
### Funktion: Det fristående programmet QGIS Browser har tagits bort
Vi har tagit bort det fristående programmet QGIS Browser som följde med QGIS 2.x. Få användare använde programmet och det medförde underhållsarbete som vi inte vill fortsätta med i kodbasen för 3.0.
## Dataleverantörer
### Funktion: Ny gemensam dialogruta för att lägga till lager
Du kan nu använda en enda dialogruta för att lägga till en mängd olika dataformat i QGIS.

![bild114](images/entries/d81a5fba0df198b53ef60293ade556125499e5e8.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: GeoPackage
- Bearbetningsverktygen använder GPKG som standard
- Spara som använder GPKG som standard
- Skapa nytt lager använder GPKG som standard
- Importera lager genom att dra dem från bläddraren

Funktionen utvecklades av Alessandro Pasotti
### Funktion: Stöd för alla rasterformat som GDAL kan skriva i dialogrutan Spara som för rasterlager
Funktionen utvecklades av Nyall Dawson
### Funktion: Stöd för Z- och M-geometrier i GeoPackage, SpatiaLite och datakällan för minneslager
Stöd för Z-dimensionen och M-värden har lagts till i QGIS datakällor för GeoPackage, SpatiaLite och minneslager. Alternativet att lägga till Z- och M-dimensioner har också lagts till i dialogrutorna för att skapa nya lager

![bild115](images/entries/63c518b689c749b106944c9d48826abba90887f0.jpg.400x300_q85_crop.webp)

Funktionen finansierades av [QWAT group, http://www.imhere-asia.com/](http://www.qwat.org)

Funktionen utvecklades av Mathieu Pellerin, Alexander Bury och Paul Blottiere
### Funktion: Hantering av unikhets- och icke-NULL-begränsningar
Unikhets- och icke-NULL-begränsningar i datakällan identifieras automatiskt för PostgreSQL, SpatiaLite och OGR.

Unikhets- och icke-NULL-begränsningar på klientsidan kan anges i QGIS.

Unikhetsbegränsningar tillämpas i attributformuläret

Funktionen finansierades av OpenGIS.ch

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Integrering av GeoNode
[GeoNode](http://geonode.org) är ett innehållshanteringssystem med öppen källkod för geografiska data som gör det enkelt att publicera sådana data på webben. I QGIS 3.0 kan du enkelt lägga till en GeoNode-instans i bläddrarträdet och lägga till valfria lager därifrån i projektet som WMS, WFS eller XYZ. QGIS hittar automatiskt tjänsternas WMS/WFS-slutpunkter. För WMS- och XYZ-kartplattor används stilen för det publicerade GeoNode-lagret.

Om GeoNode-instansen använder QGIS Server som bakomliggande server kan du kopiera stilar därifrån och klistra in dem på det lokala lagret. Då renderas WFS-lagret precis som på servern, vilket den animerade bilden visar.

Det finns också Python-bindningar så att du kan lägga till GeoServer-lager i QGIS från dina insticksmoduler. Om du vill köra en egen GeoNode med QGIS Server som bakomliggande server finns mer information om hur du gör med Docker och Rancher på [den här sidan](https://github.com/kartoza/kartoza-rancher-catalogue/blob/master/README.md).

![bild116](images/entries/8f23a63a25a4ad14c8a35ccf52029aa8f8c96379.gif)

Funktionen finansierades av [WorldBank/GFDRR](https://www.gfdrr.org)

Funktionen utvecklades av [Kartoza](http://kartoza.com)
### Funktion: Identifiera bokstavliga standardvärden för SpatiaLite-datakällan
Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Stöd för att skapa attributindex i SpatiaLite-datakällan
Gör det möjligt att skapa attributindex för SpatiaLite-lager

Funktionen finansierades av [North Road](https://north-road.com/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Lägg till stöd för arrayer
Stöds av PostgreSQL och SpatiaLite

Funktionen utvecklades av Patrick Valsecchi
### Funktion: Stöd för HStore i PostGIS-datakällan
### Funktion: Identifiera automatiskt relationer i PostgreSQL
Funktionen utvecklades av Patrick Valsecchi
### Funktion: Databeroenden mellan lager
Det går nu att ange databeroenden mellan lager. Ett databeroende uppstår när en dataändring i ett lager, utan direkt användarredigering, kan ändra data i andra lager. Det händer till exempel när en databasutlösare uppdaterar geometrin i ett lager efter att geometrin i ett annat har ändrats.

Funktionen utvecklades av Hugo Mercier
### Funktion: DXF-export: stöd för omprojektion
Funktionen utvecklades av Juergen E. Fischer
### Funktion: Läs in och spara stilar i databaser för GPKG och SpatiaLite
Funktionen utvecklades av Even Rouault
### Funktion: Bättre hantering av standardvärden
Förbättra hanteringen av standardvärden, inklusive standarduttryck från datakällan, bokstavliga värden och QGIS-uttryck, och hantera automatiskt villkor om unika värden i lager

Alla fält med unikhetsbegränsningar garanteras få ett värde som är unikt för fältet.

Det innebär också att attribut efter vissa redigeringsåtgärder, till exempel kopiering, inklistring och delning av objekt, nu får sina standardvärden när det är tillämpligt.

Funktionen finansierades av kantonen Zug och QGEP-projektet

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
## QGIS Server
### Funktion: Ombyggd QGIS Server
Som du kanske vet går QGIS över till en ny huvudversion! Det behövdes för övergången till Python 3 och Qt5, men också för att vi behövde göra inkompatibla ändringar på flera ställen i QGIS API. (<http://blog.qgis.org/2016/02/10/qgis-3-0-plans/>)

För ett år sedan påpekade en liten trollfigur från Schweiz att serverns kodbas behövde stor omsorg. API:et var nämligen låst av några äldre metoder i QGIS Server. Kort sagt tolkade QGIS Server projektfilen i qgs-format på sitt eget sätt och skapade beroenden till delar av QGIS som vi behövde ta bort.

Eftersom det inte var ett alternativ att lägga ut serverkoden externt behövde vi strukturera om den. De berörda samlades till en kodträff i Lyon i Frankrike för att dela sin vision, planera arbetet och genomföra följande:

Omstrukturering på högre nivå

Alla tjänster, bland annat WMS GetMap, WFS GetFeature, GetLegendGraphics, WCS och GetPrint, har skrivits om. Vissa, till exempel WMS, skrevs om helt. Tack till utvecklarna!

Nya funktioner
- Flertrådad rendering som i skrivbordsprogrammet
- Ett nytt alternativ för att lita på lagrens metadata och därmed läsa in projekt snabbare
- Stöd för WFS 1.1 <https://github.com/qgis/QGIS/pull/5297>
- Fullständiga Python-bindningar för serverns API
- Servertjänster som insticksmoduler, liksom leverantörer

Omfattande, komplicerat och otacksamt arbete
- Ta bort alla singleton-anrop
- Ta bort alla beroenden till den gamla tolken för QGIS-projektfiler
- Minimera beroendena till GUI-biblioteket. Eftersom typsnitt behövs för att rendera kartor gick det inte att ta bort beroendena helt.

Infrastrukturarbete
- Bygg en plattform för att kontrollera OGC-överensstämmelse och integrera den i en plattform för kontinuerlig integration. Rapporter om överensstämmelse publiceras nu på tests.qgis.org
- Lägg till enhetstester … och ännu fler enhetstester
- Belasta QGIS Server för att upptäcka säkerhetsbrister (SQL-injektioner och andra skadliga angrepp)
- Börja profilera och mäta prestanda. Det här arbetet behöver fortfarande ytterligare arbete och finansiering för att slutföras

En presentation hölls på FOSS4G-EU i juli

Funktionen finansierades av QGIS.ORG:s givare
### Funktion: Segmentera geometri i objektsvar på servern
Många webbklienter kan inte visa cirkelbågar i geometrier. För att de ändå ska kunna visa ett objekts geometri, till exempel för att markera objektet, har ett nytt projektspecifikt alternativ för QGIS Server införts. Under Projekt > Projektegenskaper > QGIS Server kan du aktivera segmentering av geometrin innan den skickas till klienten i ett GetFeatureInfo-svar.

![bild117](images/entries/c6e36e36b5dc6fb0f5534ef11cb773781db4bf8c.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug](https://geo.zg.ch/)

Funktionen utvecklades av [Marco Hugentobler](https://www.sourcepole.ch/)
## Insticksmoduler
### Funktion: Ta bort statusen Betrodd från insticksmodulshanteraren
<https://github.com/qgis/QGIS/pull/5272>
### Funktion: Offlineredigering: Lägg till ett alternativ för att bara kopiera markerade objekt
Det här utökar möjligheterna till frånkopplad redigering så att du kan arbeta med en delmängd av stora lager.

Funktionen finansierades av DB Fahrwegdienste GmbH

Funktionen utvecklades av Matthias Kuhn
### Funktion: GDALTools har flyttats till bearbetningsverktygen
Insticksmodulen GDALTools har tagits bort.

Alla funktioner som tidigare fanns i insticksmodulen GDALTools har flyttats till bearbetningsramverket i QGIS. Verktygen kan nu användas i skript och modeller och batchbearbetas. Algoritmerna har också uppdaterats med nya parametrar från de senaste GDAL-versionerna. Gränssnittet har förbättrats genom att fler avancerade parametrar, som skapandealternativ och inställningar för NODATA-värden, har gjorts tillgängliga.

![bild118](images/entries/ee1c51737225b6dac80a044f272319534fee2832.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Tillåt installation av insticksmoduler från lokala ZIP-paket
Det är nu enklare att installera insticksmoduler manuellt utan att själv packa upp dem i användarprofilens katalog.

![bild119](images/entries/b0311613cf73564f4dc104772abfab551c391dad.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av Alexander Bruy
### Funktion: Insticksmoduler kan ge egen hjälp i uttrycksfönstret
Insticksmoduler som tillhandahåller uttryck kan lägga till egen hjälp i form av HTML-strängar.

![bild120](images/entries/ef610ef1efd507e9bf0ee905d8f8d24a40c753e5.png.400x300_q85_crop.webp)

Funktionen finansierades av [DFAT/DMI](http://dfat.gov.au)

Funktionen utvecklades av [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Programmerbarhet
### Funktion: Uppdaterade geometriklasser
Geometriklasserna i QGIS har gjorts om grundligt. De gamla klasserna har bytt namn enligt tabellen nedan. De nya geometriklasserna bevarar Z- och M-attribut om de finns.

Referenser [https://github.com/qgis/qgis3.0\\\_api/issues/11](https://github.com/qgis/qgis3.0\_api/issues/11)

Det här ger återigen en enhetlig namngivning i geometri-API:t
### Namnändringar
| QGIS 2 | QGIS 3 |
| --- | --- |
| QgsPolygon | QgsPolygonXY |
| QgsMultiPoint | QgsMultiPointXY |
| QgsMultiPolyline | QgsMultiPolylineXY |
| QgsMultiPolygon | QgsMultiPolygonXY |
| QgsPolygonV2 | QgsPolygon |
| QgsMultiPointV2 | QgsMultiPoint |
| QgsMultiPolylineV2 | QgsMultiPolyline |
| QgsMultiPolygonV2 | QgsMultiPolygon |

Se även <https://github.com/qgis/QGIS/pull/5491>

Funktionen utvecklades av Matthias, Nyall och andra
### Funktion: Uppgiftshanterare
Inför ett ramverk för att skapa bakgrundsuppgifter som hanteras av en central hanterare

Nya klasser: QgsTask är ett gränssnitt för långvariga bakgrundsuppgifter. QgsTaskManager hanterar grupper av uppgifter och finns också som en medlem av QgsApplication för att följa uppgifter i hela programmet

Lägg till den enkla Python-metoden QgsTask.fromFunction för att skapa uppgifter från en funktion utan att behöva skapa en QgsTask-underklass

Stöd för beroende uppgifter

Om en uppgift som andra uppgifter beror på avbryts, avbryts även de andra uppgifterna.

Lägg till hantering av beroende lager i uppgiftshanteraren

Om en uppgift beror på lager som ska tas bort avbryts uppgiften automatiskt

QgsTasks kan ha underuppgifter

En QgsTask kan nu få underuppgifter av typen QgsTask genom anrop till QgsTask::addSubTask. Underuppgifterna kan ha egna uppgiftsberoenden.

Underuppgifterna visas inte för användaren, som bara ser den överordnade uppgiftens sammanlagda förlopp och status.

Det gör det möjligt att skapa uppgifter som består av många mindre deluppgifter. Uppgiftshanteraren startar och schemalägger dem fortfarande, så att de till exempel kan köras parallellt om deras beroenden tillåter det.

Underuppgifter kan själva ha underuppgifter.

Ändringen är avsedd att göra det möjligt att översätta bearbetningsalgoritmer och modellalgoritmer direkt till uppgiftshanterarens arkitektur.

Funktionen finansierades av bidragsprogrammet för QGIS

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: API för att dra och släppa egna bläddrarobjekt
Implementeringar av QgsDataItem kan tillhandahålla hasDragEnabled(), mimeUri() och en implementering av QgsCustomDropHandler för att hantera när egna objekt släpps.

Funktionen utvecklades av Martin Dobias

{{<content-end >}}
