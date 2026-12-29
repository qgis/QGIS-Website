---
HasBanner: false
draft: false
releaseDate: '2022-06-17'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.26
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.26{#changelog326 }
![bild1](images/projects/916ce336f8f5939eb158506ea38290af6f1ce0f0.png)

Utgivningsdatum: 2022-06-17

Den funktionsrika utgåvan QGIS 3.26 Buenos Aires innehåller många förbättringar av avancerade kärnfunktioner. Bland nyheterna finns flera förbättringar av 3D-funktionerna och verktygen för punktmoln samt ett nytt ramverk för profilritning som skapar tvärsnitt och höjdprofiler. Det nya ramverket använder QGIS inbyggda återgivning och innehåller de välbekanta funktionerna för stil, symbolisering och datadefinierade egenskaper!

En snabb översikt över alla nya funktioner finns i videon på YouTube <https://youtu.be/pZmrw_zR7sA>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/pZmrw_zR7sA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS-gemenskapen har också varit aktiv i olika gräsrotsfinansieringskampanjer och [evenemang med öppet hus](https://github.com/qgis/QGIS/wiki#qgis-open-day). Utvecklingen av [STAC-ekosystemet](https://medium.com/radiant-earth-insights/stac-updates-february-2022-e02a194861e) har lett till samarbete mellan myndigheter, bland annat genom [insticksmodulen STAC Browser för QGIS](https://stac-utils.github.io/qgis-stac-plugin/). Den gör det mycket enkelt att skapa [rastermosaiker](https://www.youtube.com/watch?v=se2Xd7CKhHg) av jordobservationsdata med öppen källkod och öppna data. En ny [analysöversikt på nätet](https://blog.qgis.org/2022/06/16/qgis-userbase-analytics/) samlar information från QGIS-flödet för att visa hur och var QGIS används. Det ger utvecklarna och QGIS-gemenskapen värdefulla insikter.

Vi vill också rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete (eller finansierar andras insatser) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://qgis.org) och hjälpa till!

QGIS stöds av givare och stödmedlemmar. En aktuell lista över givare som bidragit ekonomiskt med stora och små belopp finns i vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om stödmedlemskap. Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarträffar, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till alla våra sponsorer!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle som ger människor verktyg för geografiska beslut blir bättre för hela mänskligheten.

{{<table-of-contents >}}
## Inkompatibla ändringar
### Funktion: Stödet för DB2 har tagits bort
DB2-leverantören har varit markerad som utfasad och dold i QGIS gränssnitt under flera utgåvor. Eftersom inga underhållare har kunnat ta över underhållet av dataleverantören har den tagits bort och går inte längre att använda i QGIS.
## Kartverktyg
### Funktion: Markera alla objekt efter attributvärde från panelen Identifieringsresultat
Verktyget för identifieringsresultat har nu ett alternativ i snabbmenyn för ett attributfälts värde. Med det kan du snabbt välja alla objekt i lagret med matchande värden.

![bild3](images/entries/d2f2d4bf5b05b7e21aa6ff0957ad8be8ccda082f.gif)

Funktionen finansierades av [Camptocamp](https://www.camptocamp.com)

Funktionen utvecklades av [Ismail Sunni](https://github.com/ismailsunni)
## Användargränssnitt
### Funktion: Koordinatordning enligt CRS
QGIS använder nu rätt koordinatordning för projektets referenssystem när koordinater visas i statusraden och identifieringsresultaten. I projektegenskaperna finns en inställning för att vid behov välja en annan ordning (x/y eller y/x).

Det innebär att projekt med geografiska referenssystem som EPSG:4326 nu visar koordinater i ordningen latitud/longitud i stället för longitud/latitud, såvida inte det specifika systemet har en annan inbyggd ordning.

![bild4](images/entries/7dada94231069c7f647d9a4a239d57506ad14bfd.gif)

Funktionen finansierades av SevenCs GmbH

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Markera objekt från uttrycksbaserade symboler
Åtgärden ”Välj objekt” har lagts till i snabbmenyn för symbolklasser i teckenförklaringen. Den gör det snabbt att välja alla objekt i ett lager som matchar symbolklassen i kategoriserade, graderade och regelbaserade återgivare.

![bild5](images/entries/965a5e626ced053fd00fc33288c17330b7f920a0.gif)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Kopiera uttryckets förhandsvisningsvärde till urklipp
En ny knapp i uttrycksbyggaren gör det möjligt att kopiera värdet i fältet för uttryckets förhandsvisning till urklipp.

![bild6](images/entries/0ecfdc2b0f6dae82ab5650f4d1d97d37df33aee4.gif)

Funktionen finansierades av [Camptocamp](https://www.camptocamp.com/)

Funktionen utvecklades av [Ismail Sunni](https://github.com/ismailsunni)
### Funktion: Alternativ för att synkronisera statistikpanelen med lagervalet
Kryssrutan ”Håll synkroniserad med lagerförteckningen” har lagts till i statistikpanelen. Den synkroniserar automatiskt panelen med lagerlistan i teckenförklaringen så att statistiken visas för det aktiva lagret.

Det senast angivna uttrycket för statistikberäkning sparas separat för varje lager.

![bild7](images/entries/0075fa6cc3b8410072eeec8bb43ac4cef4c38e61.webp)

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
### Funktion: Använd mushjulet på färg- och symbolknappar
När du rullar med mushjulet över ett symbollager justeras nu automatiskt en av stilegenskaperna. Det gör vanliga symboliseringsregler enklare att ändra. Effekten beror på symboltypen och vilken gränssnittskomponent som används.
- För markörsymboler ökar eller minskar markörstorleken
- För linjesymboler ökar eller minskar linjebredden

När du använder mushjulet över en färgsymbol ökar eller minskar dessutom färgens opacitet.

![bild8](images/entries/ab668355973259b389bd2623c4b1ba01b5e8f237.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Tillgänglighet
### Funktion: Rulla tabeller vågrätt med Skift+mushjul
Attributtabeller kan nu rullas vågrätt med Skift+mushjul, i stället för den vanliga lodräta rullningen.

Det motsvarar beteendet i LibreOffice och gör det enkelt att rulla tabeller horisontellt även med en mus utan särskilt horisontellt rullhjul.

![bild9](images/entries/7bf2a8d0d0500149ed7b1cb5edb22b8cd6258c86.gif)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Symbolik
### Funktion: Ny symboltyp ”Animerad markör”
En ny markörsymboltyp låter punkter återges med en animerad markör från en animerad GIF-, WebP- eller MNG-fil. Det finns alternativ för markörfil, storlek, vinkel och bildfrekvens.

Animerade symboler hanteras på två sätt.
- Om kartan inte betraktas som en animering, exempelvis i ett vanligt QGIS-projekt, avgör enbart den aktuella tidsstämpeln vilken bildruta som återges.
- Om kartan själv betraktas som en animering avgör kartans bildruta och bildfrekvens vilken bildruta för markören som återges. Det gäller när tidsstyrenheten är i animeringsläge. Markörerna följer då animeringen och pausar eller går vidare till nästa bildruta med den. Läget gäller också vid export av en animering från tidsstyrenheten och när en insticksmodul uttryckligen anger bildfrekvens och aktuell bildruta.

![bild10](images/entries/e5330839c8c13220ccbbb2ea1c5fc556548a21be.gif)

Funktionen finansierades av [North Road Consulting](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Tillåt animering av alla symboler
Du kan nu ange att en symbol ska behandlas som animerad via det nya alternativet ”Animeringsinställningar” i symbolkomponentens meny Avancerat.

I inställningspanelen kan du aktivera animering och ange den bildfrekvens som symbolen ska ritas om med. När funktionen är aktiverad kan variabeln \@symbol_frame användas i valfri datadefinierad symbolegenskap för att animera den.

Om symbolens rotation exempelvis sätts till följande datadefinierade uttryck roterar symbolen över tid med en hastighet som bestäms av symbolens uppdateringsfrekvens.

    @symbol_frame % 360
    
![bild11](images/entries/c5c8938147137d9264d57a56c00548cc535cdaa2.gif)

Funktionen finansierades av [North Road Consulting](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Ny klassificeringsmetod för ”Fast intervall”
Användare kan skapa graderade klassgränser med en angiven intervallbredd i stället för att ange det totala antalet klasser.

![bild13](images/entries/5f4efe2866e8ba166c3948fb22946ec1ed3fa02b.gif)

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Panelen för egna streckmönster visar mönstrets totala längd
Panelen för egna streckmönster visar nu mönstrets totala längd. Det gör det enklare att anpassa längden till storlekar i andra delar av en symbol.

![bild14](images/entries/201cc3be8689d55102c675c4af0ffdf4204c2a2b.webp)

Funktionen finansierades av [North Road Consulting](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Välj stilkategorier när stilar lagras i databasen
QGIS stöder lagring av lagerstilar i källdatabasen eller den lokala stildatabasen. Stilarna kan sedan användas som standardstil för ett lager eller hämtas via stilhanteraren.

I tidigare QGIS-utgåvor lagrades alla tillgängliga stilkategorier i databasen. Nu kan användare välja vilka kategorier som ska lagras. Det ger samma flexibilitet för databaslagrade stilar som tidigare bara fanns för QML- och SLD-formaten.

![bild15](images/entries/0bd238b2326485fe91d8dd6f2aa8956e5534a5e3.webp)

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
## Etikettering
### Funktion: Styr linjeankarets typ med datadefinierade värden
Det går att ange datadefinierat om förankringstypen ”Ledtråd” eller ”Strikt” ska användas.

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Styr etikettens förankring i förhållande till textpositionen
Du kan nu ange vilken del av linjeetikettens text, början, mitten eller slutet, som ska motsvara förankringspositionen i etikettplaceringen. Det ger mer exakt placering, till exempel när slutet av en etikett ska linjera med en viss punkt på ett linjeobjekt.

I tidigare QGIS-utgåvor centrerades etiketter alltid över linjernas förankringsposition. För böjda etiketter användes i stället etikettens början för att bestämma förankringsriktningen.

Det nya alternativet ”Följ placering” låter textens förankring bero på inställningen för placering längs linjen. Det försöker automatiskt välja lämplig justering utifrån etikettens placering och fungerar så här:
- För etiketter nära linjens början (0–25 %) förankras textens **början**
- För etiketter nära linjens slut (75–100 %) förankras textens **slut**
- För positioner mellan 25 och 75 % förankras textens **mitt**

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com/slyr/)
### Funktion: Flytta böjda linjeetiketter interaktivt längs linjeobjekten
Placeringen av böjd etiketttext kan nu ändras med det interaktiva verktyget ”Flytta etiketter”.

![bild16](images/entries/31ad531d280be178c752850a8860a95f2b8c3bf2.gif)

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Rendering
### Funktion: Omsampling i WMS-leverantören
Efter möjligheten i QGIS 3.24 att konvertera WMS-rasterplattor till höjddata har QGIS också fått flera omsamplingsmetoder som minskar återgivningsartefakter i WMS-höjdmodeller, till exempel pixlighet vid terrängskuggning.

![bild17](images/entries/60b9ae3354e9c6e2086986aee3b0828dc738187f.gif)

Funktionen finansierades av [MapTiler](https://www.maptiler.com/)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funktion: Vektorisering av selektiv maskering
QGIS införde selektiv maskering i [version 3.12](https://changelog.qgis.org/en/qgis/version/3.12/#selective-masking), men den byggde på att kartresultaten rasteriserades. Det gjorde den olämplig för vissa kartografiska arbeten.

Den efterlängtade funktionen implementerar selektiv maskering genom att så långt det går vektorisera maskerade eller beskurna objekt. Det ger högkvalitativa vektorutdata för SVG- och PDF-kartor som använder QGIS maskeringsfunktioner.

Detta har implementerats enligt [QEP 186](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/186).

![bild18](images/entries/c717fac5bdd68a9f803738c77a5637fc070823e0.webp)

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## 3D-funktioner
### Funktion: Transparens för 3D-materialet Phong
Funktionen stöder återgivning av delvis transparenta 3D-objekt. Komponenten för Phong-material har ett opacitetsreglage som standard står på 100 % (helt opakt).

![bild19](images/entries/38a2c9b60971a3056d2749373b2153e59eb0b3e1.webp)

Funktionen finansierades av [Sveriges QGIS-användargrupp.](https://www.qgis.se/)

Funktionen utvecklades av [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Funktion: 3D-kartor ärver projektets terränginställningar
När en ny 3D-karta skapas i projektet använder den som standard projektets terränginställningar. Det blir enklare att skapa och ta bort 3D-kartor utan att behöva ställa in terrängen varje gång.

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Synkronisera navigering i 2D och 3D
Den nya inställningen ”Synkronisering av navigering” för 3D-kartramar kan automatiskt synkronisera utbredningen för den huvudsakliga kartarbetsytan i 2D och synfältet i 3D enligt olika navigeringsalternativ.
- Alternativ 1: När kameran flyttas i 3D-vyn anpassas huvudkartans (2D) utbredning till det visade området
- Alternativ 2: Varje positionsändring på kartans arbetsyta (2D) vrider 3D-kameran så att den visar ungefär samma utbredning uppifrån (nadirvy)
- Alternativ 3: Ett trapetsformat område som motsvarar synfältet i 3D-kartan ritas på kartduken i huvudkartan (2D)

Det finns också åtgärder för att snabbt aktivera och inaktivera alternativen.

![bild20](images/entries/9438a5861c6891d7123bdba4918fd4cd9da82343.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Funktion: 3D-axlar i 3D-kartvisaren
En Axelmarkering i 3D har lagts till i 3D-kartvisaren så att användarna lättare kan orientera vyn efter sina data.

Tillägget innehåller reglage och alternativ för följande:
- Visa axlarna X/Y/Z eller använd norr/öster/söder/väster utifrån ramens koordinatreferenssystem
- Visa en kub med märkta sidor i stället för vanliga axelpilar

![bild21](images/entries/bc7d732eed29aa4c9cd5a3888d2b80262960f41a.gif)

Funktionen utvecklades av [benoitdm-oslandia](https://github.com/benoitdm-oslandia)
## Punktmoln
### Funktion: Triangulering av punktmoln i 3D-vyer
QGIS kan nu återge punktmolnslager som en sammanhängande yta i 3D-vyn genom 2,5D-triangulering.

Triangulering konfigureras med en kryssruta bland 3D-stilarna. Det går också att utesluta trianglar som överskrider användardefinierade gränsvärden för bredd eller höjd.

Trianguleringen finns för alla återgivningsstilar för punktmoln i 3D, däribland enhetlig färg, färgramp, klassificering och RGB.

![bild22](images/entries/4b103066398ae065f4e3eb1e898356fceda8ef1d.webp)

Funktionen utvecklades av [Vincent Cloarec](https://github.com/vcloarec)
### Funktion: Stöd för Cloud Optimized Point Clouds (COPC)
QGIS stöder nu inläsning av Cloud Optimized Point Clouds från lokala och externa datakällor.

Mer information om COPC-formatet finns på <https://copc.io/>.

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk/)
### Funktion: Filtrering av punktmoln
Stöd för filtrering har lagts till för punktmolnslager, inklusive ett grafiskt frågeverktyg. Med filteruttryck kan punkter i punktmoln visas villkorligt på både 2D- och 3D-arbetsytor utifrån xyz- och/eller LAS-attribut.

![bild23](images/entries/a86ac2e8e5f5f1dbdc9630e2b71d4e62686362d9.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Funktion: Synkronisering av punktmolnsstilar
Den nya stilen ”Följ 2D-återgivaren” för punktmoln i 3D håller lagrets 3D-symbol synkroniserad med motsvarande 2D-symbol. Ändringar av 2D-symboliseringen tillämpas automatiskt i 3D.

![bild12](images/entries/9fde94a418b67018b72ad7d0e71c01cf9bc19afa.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Funktion: Förbättrad klassificerad renderare
Den klassificerade renderaren för punktmoln har förbättrats så att den kan:
- Visa endast klasser som finns i datamängden i stället för en hårdkodad lista, samt visa icke-standardiserade klasser
- Visa procentandelen punkter i varje klass
- Fungerar även för andra attribut, som returordning, antal returer och punktkälla, samt för några andra klasser

![bild55](images/entries/74d4c97f9c4d402e928893c88f331e9.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
## Utskriftslayouter
### Funktion: Tillämpa teckensnittsinställningar från lagrets villkorsstyrda stil på layoutens attributtabeller
Tidigare tillämpades bara inställningarna för text- och bakgrundsfärg från de villkorsstyrda stilreglerna på attributtabeller i layouter. Nu tillämpas även teckensnitt, fetstil, kursiv, genomstrykning och understrykning från reglerna.

![bild24](images/entries/a15e95f80ef5f86dd2de37e4e1642984db89f8a9.gif)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Datadefinierade åsidosättningar för skalstock
Skalstockens layoutobjekt stöder nu datadefinierade åsidosättningar. Det är användbart när en kartbok skapas med ett kartboksobjekt som innehåller skalan i ett fält. Kartan kan styras av värdet och nu kan även skalstockens egenskaper styras av det genom ändring #48084.

![bild56](images/entries/d3e680f3e4facc9078e4755045152d57f7dc680f.webp)

Funktionen utvecklades av [Ethan Snyder](https://github.com/esnyder-rve)
## Uttryck
### Funktion: Operatorerna BETWEEN och NOT BETWEEN
QGIS stöder nu de SQL-liknande operatorerna `BETWEEN` och `NOT BETWEEN` i uttrycksvillkor.

![bild25](images/entries/01fbc5c6454d48b126daa9597332ca8e94811608.gif)

Funktionen finansierades av Kanton Solothurn

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Statisk överordnad variabel i aggregatuttryck
I tidigare QGIS-utgåvor skickade aggregatuttryck inte det överordnade objektets parametrar som statiska variabler. Därför kunde dataleverantören, till exempel PostgreSQL, inte köra dem. Ändringen ger betydande prestandaförbättringar för flera aggregatuttryck. I följande aggregatuttryck:

`IF(aggregate(layer:='parks',aggregate:='count', expression:= 't_id', filter:=intersects( $geometry, geometry(@parent))) < 1, 'FALSE', 'TRUE')`

körs filtret `intersects( $geometry, geometry(@parent))` direkt av dataleverantören.

Funktionen finansierades av [Amt für Geoinformation Kanton Schaffhausen](https://agi.sh.ch)

Funktionen utvecklades av [David Signer](https://github.com/signedav)
## Digitalisering
### Funktion: Kryssruta för att inaktivera automatisk öppning av brytpunktspanelen
Brytpunktsverktygets panel har nu en kryssruta, ”Öppna tabellen automatiskt”, som är markerad som standard och behåller det tidigare beteendet.

Om användaren avmarkerar rutan inaktiveras automatisk öppning och stängning av brytpunktsredigeraren. Den fungerar då som en vanlig QGIS-panel.

Det är önskvärt i situationer som:
- Användaren redigerar i helskärm med panelerna dolda och vill inte att brytpunktsredigeraren ska öppnas hela tiden
- Användaren har en starkt anpassad uppsättning staplade, flikindelade eller omplacerade paneler och vill undvika att brytpunktsredigeraren visas och försvinner så att andra paneler flyttas

När automatisk öppning har inaktiverats kan panelen stängas utan att den genast visas igen när brytpunktsverktyget väljs. Panelen kan öppnas via Visa > Paneler, genom att högerklicka på ett verktygsfält eller via den nya åtgärden ”Visa brytpunktsredigeraren” i verktygsknappens rullgardinsmeny.

![bild26](images/entries/b8569c513e1dffa0fabb253e8074588d44cce5eb.gif)

Funktionen finansierades av SevenCs GmbH

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Integrera formverktyg i digitalisering av objekt
Formverktygen har utökats och integrerats med digitaliseringsverktygen så att kartverktygen kan använda former vid digitalisering.

Det omfattar digitaliseringsstöd för bland annat:
- Räta segment
- Cirkulära linjesträngar
- Strömmande digitalisering
- Former

Det går därmed att använda Lägg till del, Lägg till ring och andra digitaliseringsåtgärder tillsammans med formverktygen. Du kan till exempel skapa ringar i befintliga ytobjekt med verktygen för cirkulära linjesträngar eller rektanglar.

Det krävde en omfattande omarbetning och överföring av kod från `QgsMapToolDigitizeFeature` till `QgsMapToolCapture`.

![bild27](images/entries/c0a8faef50107305ea8a04e92f68f9d7518507ff.gif)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Nya begränsningar i panelen för avancerad digitalisering
Panelen för avancerad digitalisering innehåller nu två ytterligare mjuka begränsningar (fästguider) för att registrera positioner relativt befintliga objekt. De kan aktiveras separat och omfattar:
- **Linjeutvidgning**: QGIS ger en begränsning som följer linjens förlängning utifrån segmentets riktning vid det valda hörnet
- **Xy-brytpunkt**: QGIS ger en begränsning som går vinkelrätt mot en befintlig brytpunkt i vertikal eller horisontell riktning.

![bild28](images/entries/4a68cb3c6e9a4f55c5f95ca4b827405ce0aed526.gif)

Funktionen finansierades av Métropole Européenne de Lille \@Jean-Roc

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
## Datahantering
### Funktion: Lägg till sökrutan ”Filtrera regler” i renderaren för vektorrutor och i etiketteringswidgetarna
Användare kan nu filtrera de synliga reglerna med delar av deras etikett-, lager- eller filtersträngar. Det underlättar när man söker efter regler i komplexa stilar för vektorrutor.

![bild29](images/entries/1cb1d1557bac8d4552a3ef617a27e0fcf9c082ff.gif)

Funktionen finansierades av [North Road Consulting](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Användardefinierade fältnamn vid export
Vid export av lager kan användare nu åsidosätta fältnamnen i de resulterande lagren.

Fältgränssnittet i exportdialogrutan har följande ändringar:
- En ny kolumn, ”Exportnamn”, har införts i fälttabellen
- En kryssruta kan automatiskt skapa alias eller återställa de ursprungliga fältnamnen
- När användaren ändrar fältnamn visar kryssrutan tillståndet ”PartiallyChecked”

![bild30](images/entries/77669a9cc8355f9fae0e331a28de7ace46e730d6.gif)

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Damiano Lombardi](https://github.com/domi4484)
### Funktion: Georeferera vektorlager i georefereraren
QGIS stöder nu georeferering av vektorlager i georefereraren. Vektorlager utan rumslig referens kan georefereras interaktivt och lager med en referens kan refereras om, på samma sätt som rasterdata. Georefereringen körs som en uppgift så att QGIS bör förbli responsivt även för stora datamängder.

Baserat på [#41386](https://github.com/qgis/QGIS/pull/41386)

![bild31](images/entries/b6e89fcd31aec118497af05f94586d2bbf6f4491.gif)

Funktionen finansierades av den danska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Lägg till hantering av fältdomäner i webbläsaren
Ett nytt API för att hantera fältdomäner via databasanslutningar har lagts till. QGIS visar nu funktionen i webbläsarpanelen.

Funktionen är för närvarande bara tillgänglig för GeoPackage, men stöd för andra leverantörer skulle kunna införas senare.

Det går att skapa nya fältdomäner och ange fältdomänen för fält i GeoPackage-tabeller.

![bild32](images/entries/e5f0feb4e3c4d925c98336d8938170ac9bb9fc1c.gif)

Funktionen finansierades av Provincie Gelderland

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Buffrad transaktionsredigering
I det här redigeringsläget växlas alla redigerbara lager samtidigt och alla ändringar sparas i en lokal redigeringsbuffert. Ändringarna sparas i en enda transaktion för alla lager per leverantör.

Det nya läget ger ett kombinerat sätt att hantera de befintliga redigeringsmetoderna, lokala redigeringsbuffertar och transaktionsredigering, enligt [QEP 203](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/203)

![bild33](images/entries/c7c3eea32a0cf34a07a9325fd87fdefcf8afb280.webp)

Funktionen finansierades av Kanton Glarus

Funktionen utvecklades av [Damiano Lombardi](https://github.com/domi4484)
## Formulär och komponenter
### Funktion: Åtkomst till formulärreferens i Python-formuläråtgärder
Formulärinstansen, objektet `QgsAttributeForm`, är nu tillgänglig i Python-API:et för formuläråtgärder med dra och släpp.

QGIS-användare kan därmed hänvisa till det aktuella formuläret och skapa åtgärder som ändrar värden i formuläret, till exempel återställer standardvärden eller snabbt tillämpar andra användardefinierade inställningar.

Implementeringen följer [QEP 251](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/251)

![bild34](images/entries/8f71244038218dae15182ee507699de0050b405d.gif)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Anpassa teckensnitt och färg för etiketter i formulär med dra och släpp
Teckensnitt och färg för formuläretiketter och rubriker för grupper eller flikar kan nu anpassas i gränssnittet för designern med dra och släpp.

![bild35](images/entries/df03bff457eac65712cad54d0acee177526a3f13.webp)

Funktionen finansierades av ARPA Piemonte

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Fäll ihop formulärgrupp med uttryck
Grupprutor i formulär med dra och släpp har nu inställningar för ett uttryck som avgör om en formulärgrupp ska vara hopfälld.

![bild36](images/entries/d601af9dff97189a63c0c9d7125ad9d50de3ff66.webp)

Funktionen finansierades av ARPA Piemonte

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Analysverktyg
### Funktion: Alternativet ”Behåll åtskilda objekt åtskilda” i upplösningsalgoritmen
Upplösningsalgoritmen har fått alternativet ”Behåll åtskilda objekt åtskilda”. Objekt och delar som varken överlappar eller berör varandra exporteras då som åtskilda objekt i stället för delar av ett enda flerdelat objekt. Det förenklar upplösningar baserade på aggregering inom en enda klass.

![bild37](images/entries/350b223b3d7b647643338f57158c2b139df11f87.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Bearbetning
### Funktion: Modellverktyg för att visa meddelanden
Ett verktyg för att skriva meddelanden har lagts till i modellverktygen. Det låter användare skriva ytterligare information till modellernas loggar och ger mer detaljerad styrning av loggnivåer, så att verktygen för fel och varningar inte behöver missbrukas.

![bild38](images/entries/e2433bb4fe23b076129ea4accd516e3b7939d64f.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Kör batchbearbetningens steg som uppgifter
Enskilda steg från dialogrutan för batchbearbetning körs nu som separata uppgifter när det är möjligt. Stegen körs fortfarande i följd, vilket håller gränssnittet responsivt och gör att körningen snabbt kan avbrytas och förloppet rapporteras.

Funktionen finansierades av NRCan, kontrakt 3000739399

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Bakgrundsbearbetning av modellalgoritmer
Tidigare tvingades alla grafiska modeller i bearbetningsverktygen köras i huvudtråden och saknade stöd för bakgrundskörning. QGIS stöder nu körning av modellalgoritmer utanför huvudtråden så att de säkert kan köras som bakgrundsuppgifter.

Funktionen finansierades av NRCan, kontrakt 3000739399

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Ange exempel i hjälpen för grafiska modeller
Ett nytt avsnitt, ”Exempel”, har lagts till i redigeraren för grafisk modellhjälp. Där kan användare ange egna exempel som förklarar hur modellen används.

Hjälpen för modeller i qgis_process visar nu mer information, inklusive eventuella angivna exempel på användning.

![bild39](images/entries/64e788f716481fbb085a0ba70e8cc4f2333ad744.gif)

Funktionen finansierades av NRCan, kontrakt 3000739399

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Överlagringsverktyg med stöd för flera överlagringslager
Nya verktyg för skärning, union och differens stöder flera överlagringslager i stället för ett enda. I det aktuella arbetsflödet väljs lagrens ordning. Resultatet av varje operation mellan två lager används som indata till nästa operation med följande lager.

Det är en användbar förenkling i flera sammanhang, till exempel bearbetningsmodeller där iterationer eller loopar kan vara begränsade.

![bild40](images/entries/419403e295be2748e89100cb31117685b151e409.webp)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
## Program- och projektalternativ
### Funktion: Ramverk för projektets höjdegenskaper
Höjd- och terränginställningar anges nu på projektnivå via fliken Terräng i projektegenskaperna, enligt [QEP 246](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/246) och för att stödja de nya verktygen för höjdprofiler.

Ramverket har inställningar för:
- **Plan terräng** med inställning för terränghöjd
- **DEM (rasterlager)** med inställningar för källans rasterlager, vertikal skala och förskjutning
- **Nät** med inställningar för källans nätlager, vertikal skala och förskjutning

![bild41](images/entries/c58fa193b00b77b743b17b9ef50336f1b13d1b9f.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Lagra gränssnittsinställningar i projekt valfritt
En valfri projektinställning, ”Kom ihåg attributtabellfönster och paneler mellan sessioner”, har lagts till. Om den är markerad sparas öppna attributtabeller i projektet och återställs direkt när projektet läses in.

Det underlättar arbetsflöden där användaren har skapat ett projekt med särskilda attributtabellsinställningar som annars är besvärliga att återskapa.

![bild42](images/entries/a9b8aad7c60417bb1d7a811da40af7a1b763efbe.gif)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Lagra lagrens redigeringsstatus i projekt vid behov
En valfri inställning i projektegenskaperna, ”Kom ihåg lagrens redigeringsstatus mellan sessioner”, har lagts till. Om den är markerad sparas vilka lager som är redigerbara och görs omedelbart redigerbara när projektet återställs. Det förenklar lagringen av konfigurationer per projekt för användare med komplexa, redigeringsinriktade projekt.

![bild43](images/entries/04bf91d7cd37549d0949e2d3c67be6e7a809a3a5.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Stöd för projektets stildatabaser
Användare kan nu ange en lista med QGIS-stildatabaser för ett projekt. Projektet kan länka till flera stildatabaser och sedan visa alla symboler och objekt från dem i gränssnittet för lagerstilar.

Stilsökvägarna kan peka på .db-databaser eller .xml-exporter. När ett projekt läses in visar väljarna för symbol- och etikettstilar ALLA symboler från ALLA länkade stilar. Varje projekt har nu också en egen stildatabas som lagras tillsammans med projektet och kan innehålla projektspecifika symboler, textformat och annat.

**Funktionen kräver ett QGIS-bygge baserat på Qt 5.13 eller senare och är dold i äldre byggen, till exempel på Ubuntu 20.04**

![bild44](images/entries/6172a0a8196db373e0eac8edbcbf790ae9532ba8.webp)

Funktionen finansierades av den schweiziska QGIS-användargruppen.

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Visa som standard objektantal för nytillagda lager
När alternativet är aktiverat visas objektantalet för alla kartlager som läggs till eller skapas. Inställningen är fortsatt inaktiverad som standard.

![bild45](images/entries/3706248ef1ca50af9877d04df93d6f3455bce9ca.webp)

Funktionen finansierades av SevenCs GmbH

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Lägg till alternativet ”Hoppa över” för egna miljövariabler
I Inställningar \--> Alternativ \--> Miljö kan en viss användarprofil ändra systemets miljövariabler för ökad flexibilitet.

Funktionen hade alternativen ”Skriv över”, ”Om odefinierad”, ”Avaktivera”, ”Lägg till före” och ”Lägg till efter”. De kan användas för allt från att konfigurera autentiseringsuppgifter till att utöka PATH-variabler.

Det nya alternativet ”Hoppa över” gör det möjligt att ignorera värden från ett befintligt fält utan att förlora de sparade värdena eller behöva ta bort dem från inställningarna.

![bild46](images/entries/31251db3a673149dcd900737dd9aada0fafb93ff.gif)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funktion: Omarbetade standardsymboler, färgramper och textformat för projekt
Den här QGIS-versionen har omarbetat hanteringen av projektens standardsymboler för att förbättra gränssnittet och fungera korrekt i miljöer med flera användare. Ändringarna omfattar:
- Projektens standardsymboler och färgramper lagras nu som symboliserings-XML i stället för referenser, vilket förbättrar portabiliteten och integrationen med externa program och tjänster
- En ny inställning för standardtextformat på projektnivå låter användaren konfigurera projektets standardteckensnitt för nytillagda vektorlager
- Gränssnittet har uppdaterats för att använda QGIS knappar för symboler och färgramper

![bild47](images/entries/5fca0da47e4af53c46a12dcd5b68a1982afff16b.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Profildiagram
### Funktion: Verktyg för att rita höjdprofiler
QGIS innehåller nu ett inbyggt verktyg för att rita höjdprofiler.

Verktyget har följande funktioner:
- Stöd för vektor-, raster-, nät- och punktmolnslager utifrån respektive lagers höjdinställningar.
- Interaktiv ritning av profillinjer med ett kartverktyg som stöder snappning, spårning, strömmande digitalisering och kurvor
- Välj ett befintligt linjeobjekt som profillinje. När verktyget är aktivt kan du klicka på ett linjeobjekt på kartan för att skapa en profilkurva längs linjen. Om flera objekt finns vid punkten visas en snabbmeny där du kan välja objekt.
- Diagram kan exporteras till PDF som högkvalitativa vektorobjekt eller till olika bildformat
- Profiler återges med vanliga QGIS-linjesymboler och stöder avancerad utformning, inklusive geometrigeneratorer och ritaeffekter.
- Mät avstånd i diagrammen
- Identifiera objekt i diagrammet med ett klick eller genom att dra en rektangel. Resultaten visas i den vanliga panelen för identifieringsresultat och stöder vektor-, raster-, nät- och punktmolnslager.

Interaktiv navigering på diagrammets arbetsyta stöds med vanliga kortkommandon för panorering och zoomning i QGIS, till exempel:
- Mittenknappen på musen: Panorera
- Blanksteg: Panorera
- Ctrl + Blanksteg: Zooma
- Ctrl + mushjul: Finzooma

Kortkommandon kan flytta höjdprofilkurvan åt vänster och höger så att du kan föra den över kartans ram och hitta den bästa profillinjen. Stegavståndet motsvarar diagrammets toleransavstånd, så att varje steg visar en annan uppsättning punkt- och punktmolnsobjekt i diagrammet.

Kortkommandon för förflyttning:
- Ctrl+Alt+,: Flytta åt vänster
- Ctrl+Alt+.: Flytta åt höger

Mer information om funktionen och ramverket finns i presentationen [QGIS Elevation Profiles Deep Dive](https://www.youtube.com/watch?v=AknJjNPystU) på YouTube.

![bild48](images/entries/6c530f4bfd565313f515ae9f6a79662d1682bfc7.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Flexibel symbolisering av vektorlager i höjdprofiler
Vektorlager som läggs till i profildiagram använder som standard lagrets symbolisering. En kryssruta i lagrets höjdegenskaper kan inaktivera detta.

Vektorresultat i höjdprofildiagram visas därmed som standard med motsvarande 2D-återgivare, så att anpassade stilar som kategoriserade klasser syns i diagrammet.

Det finns också alternativ för hur vektorlagrens höjdprofil tolkas. Standardalternativet ”Enskilda objekt” samplar diskreta positioner där tvärsnittets profillinje skär vektorobjekten. Alternativet ”Kontinuerlig yta” interpolerar mellan samplingspositionerna för att visa en sammanhängande yta, exempelvis från höjdkurvor eller inmätta höjdpunkter.

Tolkningen ”Kontinuerlig yta” har ytterligare återgivningsmöjligheter, till exempel symbolstilen ”Fyll nedanför”. Det kan göra resultatet lättare att tolka och följa etablerade symbolkonventioner inom vissa områden.

![bild49](images/entries/50ff18ed7962a0fbc09ca17f3b0688db6ed33bd3.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Flexibel symbolisering vid profilritning av punktmoln
Punktmolnslager i profildiagram har följande symboliseringsmöjligheter:
- Visa punkter med en enda färg eller ärv klassificering och färger från 2D-symboliseringen, till exempel RGB-färger
- Respektera toleransinställningen för avståndet till profilkurvan
- Alternativ för att minska opaciteten för punkter längre från profilkurvan
- Automatisk förfining utifrån diagrammets synliga område och skala, med ett maximalt skärmfel som användaren kan styra
- Styr punkternas utseende (färg, storlek och form)

![bild50](images/entries/c8cf49088468d798190f56a32c0e6c6d1cefe72f.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: Extrudering av vektorobjekt i profildiagram
Höjdprofilverktyget stöder extrudering och höjdförskjutning av vektorobjekt för att inkludera 2D-vektorer i profildiagram. Egenskaperna kan datadefinieras och används också som standardinställningar för förskjutning och extrudering av nya 3D-polygonsymboler för lagret.

![bild51](images/entries/3bfe2bcf8051167fd7729ef3c5a2a4f5249f823b.webp)

Funktionen finansierades genom [gräsrotsfinansiering för förbättringar av raster och punktmoln](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Bläddraren
### Funktion: Byt namn på bokmärkesgrupper via snabbmenyn
Nya geografiska bokmärken som skapas från bläddraren hamnar nu som standard i kategorin ”Projektbokmärken”. Ett nytt alternativ i snabbmenyn byter namn på bokmärkesgrupper. Det går fortfarande att byta namn med F2.

![bild52](images/entries/79d5021866775b2eb429eb60c96f697ac0c6af49.gif)

Funktionen finansierades av [Camptocamp](https://www.camptocamp.com)

Funktionen utvecklades av [Ismail Sunni](https://github.com/ismailsunni)
## Dataleverantörer
### Funktion: Läs in Esris vektorrutpaket (.vtpk) direkt
Esris vektorrutpaket (VTPK-filer) kan nu öppnas direkt som vektorrutlager med dra och släpp, inklusive stöd för stilkonvertering.

Funktionen finansierades av [North Road Consulting med stöd från SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funktion: SQL-loggning i panelen Felsökning/utveckling
Panelen för felsökning och utveckling stöder nu loggning av SQL-frågor som QGIS skickar till bakomliggande dataleverantörer.

Det är ett effektivt sätt att felsöka algoritmer och dataleverantörer och fånga SQL-satserna för specifika åtgärder hos vissa leverantörer.

Funktionen är särskilt avsedd för felsökning och utveckling. Databassystemens egna loggningsfunktioner behövs fortfarande för loggning på databasservern.

Detta har implementerats enligt [QEP 242](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/242).

![bild53](images/entries/62594ee3295e3276fe9510f42e2ba54d05153ebd.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Funktion: Alternativ strategi för periodisk kontroll av projektändringar
QGIS Server har nu en alternativ lastModified()-strategi för att ogiltigförklara den interna projektcachen. Den hanterar projektändringar på atypiska filsystem som NFS och när projektfilen lagras i en databas som PostgreSQL.

En asynkron, periodisk kontroll av projektets senaste ändringstid kan nu användas för att upptäcka ändringar i projektkonfigurationen.

Miljövariabeln `QGIS_SERVER_PROJECT_CACHE_STRATEGY` kan ange serverns cachestrategi med följande värden:
- `periodic` för den alternativa strategin
- `filesystem` för övervakning av filsystemet
- `off` för att helt inaktivera den interna cachen.

`QGIS_SERVER_PROJECT_CACHE_CHECK_INTERVAL` styr intervallet för den periodiska kontrollen.

Strategin `QFileSystemWatcher` är fortfarande standard.

Funktionen finansierades av [3Liz](https://3liz.com)

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
### Funktion: Fler parametrar för serverns etiketter för markeringar
Nya parametrar ger bättre kontroll över placeringen av etiketter för markeringar på WMS-servern, bland annat:
- `HIGHLIGHT_LABELDISTANCE`: Avstånd mellan objektet och etiketten i mm
- `HIGHLIGHT_LABELROTATION`: Etikettens rotation i grader
- `HIGHLIGHT_LABELVALI`: Vertikal justering för att placera etiketten direkt på en punkt
- `HIGHLIGHT_LABELHALI`: Horisontell justering för att placera etiketten direkt på en punkt

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Stöd för tidsegenskaper i WMS-servern
Tidigare QGIS Server-utgåvor stödde bara tids- och höjddimensionerna för vektorlager och saknade integration med QGIS uppdaterade API för tidsegenskaper.

QGIS Server stöder nu tidsdimensionen i svaret på `GetCapabilities` för WMS-tjänster och accepterar frågesträngsparametern `TIME` för filtrering av tidsdata.

Tidsvärden tolkas enligt specifikationen för OGC API – Features (OAPIF) och använder följande struktur:

\| intervall\| syntax \| \|\-\--\|\-\--\| \| slutet intervall \| datum-tid \"/\" datum-tid \| \| intervall med öppen början \| \[\"..\"\] \"/\" datum-tid \| \| intervall med öppet slut \| datum-tid \"/\" \[\"..\"\] \| \| intervall \| slutet intervall / intervall med öppen början / intervall med öppet slut \| \| datumtid \| datum-tid / intervall \|

Filtreringen gäller bara enskilda värden. Listor med tidpunkter eller intervall stöds för närvarande inte.

För att undvika konflikter med befintliga TIME-inställningar i äldre projekt aktiveras inte tidsegenskaperna för ett vektorlager där dimensionen `TIME` uttryckligen har definierats. I stället används den angivna `TIME`-dimensionen.

Funktionen finansierades av Gis3W

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Programmerbarhet
### Funktion: Lägg till en QgsScaleCalculator-funktion som beräknar kartdukens bredd från utbredning, skala och DPI
Metoden `calculateCanvasWidth( extent, scale )` har lagts till i klassen `QgsScaleCalculator` för att beräkna arbetsytans bredd i pixlar utifrån en utbredning, en skala och DPI.

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Åtgärd för att rensa aktuell symbol i symbolknappen
En åtgärd för att sätta till null eller rensa aktuell symbol har lagts till för att ta bort symbolen som är kopplad till symbolknappen.

![bild54](images/entries/e7c6ed595485dd51c3bccb87f2a31f9691ad4aae.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Viktiga rättelser
### Felrättningar av Even Rouault
| Felrubrik | URL till ärenden (om rapporterat, GitHub) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| WFS-leverantören känner inte igen andra CRS-strängar än OGC-URN:er | [#46485](https://github.com/qgis/QGIS/issues/46485) | [PR #48550](https://github.com/qgis/QGIS/pull/48550) | Ej tillämpligt |
| Åtkomstfel i QgsMapCanvas::showEvent / QGIS kraschar | [#48438](https://github.com/qgis/QGIS/issues/48438) | [PR #48551](https://github.com/qgis/QGIS/pull/48551) | [PR #48558](https://github.com/qgis/QGIS/pull/48558) |
| [GDAL-leverantör] Grundläggande stöd för GDT_Int64/GDT_UInt64 i GDAL 3.5.0 | (inte rapporterat) | [PR #48553](https://github.com/qgis/QGIS/pull/48553) |  |
| Åtkomst till QgsRubberBand-metoder får QGIS att krascha | [#48471](https://github.com/qgis/QGIS/issues/48471) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| annotationManager kraschar vid åtkomst till kartdukens objekt i QGIS | [#48436](https://github.com/qgis/QGIS/issues/48436) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| Det går inte att importera en Excel-fil med den nya QGIS-versionen | [#47838](https://github.com/qgis/QGIS/issues/47838) | Ej tillämpligt – fel i FreeXL. En rättelse har skickats till projektet. | Ej tillämpligt |
| Lagren som QGIS lägger till är felaktiga om datakällan är en samling | [#47610](https://github.com/qgis/QGIS/issues/47610) | [PR #48556](https://github.com/qgis/QGIS/pull/48556) | [PR #48572](https://github.com/qgis/QGIS/pull/48572) |
| SQLite: inget spatialt index skapas trots att QGIS missvisande rapporterar att det lyckades | [#44513](https://github.com/qgis/QGIS/issues/44513) | [PR #48557](https://github.com/qgis/QGIS/pull/48557) | [PR #48565](https://github.com/qgis/QGIS/pull/48565) |
| Det tar alldeles för lång tid att spara ett stort redigerat punktlager | [#46355](https://github.com/qgis/QGIS/issues/46355) | [GDAL PR 5730](https://github.com/OSGeo/gdal/pull/5730) | [GDAL PR 5753](https://github.com/OSGeo/gdal/pull/5753) |
| En obefintlig men registrerad attributtabell i GPKG läggs till som en tom tabell | [#30670](https://github.com/qgis/QGIS/issues/30670) | [GDAL PR 5752](https://github.com/OSGeo/gdal/pull/5752) | Olämpligt |
| Accenter visas felaktigt när metadata sparas i GeoPackage | [#47435](https://github.com/qgis/QGIS/issues/47435) | [PR #48625](https://github.com/qgis/QGIS/pull/48625) | [PR #48631](https://github.com/qgis/QGIS/pull/48631) |
| Rasterrutor klipps efter begränsningsrutan gpkg_contents för en GeoPackage-fil | [#45530](https://github.com/qgis/QGIS/issues/45530) | Inget fel |  |
| Panorering låser sig efter användning av mittenknappen och ”Kopiera koordinat” | [#48645](https://github.com/qgis/QGIS/issues/48645) | [PR #48666](https://github.com/qgis/QGIS/pull/48666) | [PR #48684](https://github.com/qgis/QGIS/pull/48684) |
| Ett nytt GeoPackage-lager kan inte läsas in. QGIS tror att det är ogiltigt trots att det är giltigt. | [#48671](https://github.com/qgis/QGIS/issues/48671) | [PR #48692](https://github.com/qgis/QGIS/pull/48692) | [PR #48774](https://github.com/qgis/QGIS/pull/48774) |
| \[regression\] Nytt filter för duplicerat WFS-lager tillämpas även på källagret | [#48465](https://github.com/qgis/QGIS/issues/48465) | [PR #48998](https://github.com/qgis/QGIS/pull/48998) | Ej tillämpligt |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Even Rouault](https://www.spatialys.com/)
### Felrättningar av Alessandro Pasotti
| Felrubrik | URL till ärenden (om rapporterat, GitHub) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| \@project_keywords testas inte längre i regelbaserade filter | [#48480](https://github.com/qgis/QGIS/issues/48480) | Inget fel |  |
| Stilar försvinner efter duplicering av lager och ändring av filter i frågebyggaren i version 3.22.6 | [#48467](https://github.com/qgis/QGIS/issues/48467) | Fungerar för mig i 3.24.2 och master |  |
| Knappen OK aktiveras aldrig i dialogrutan för att lägga till en MSSQL-anslutning | [#48462](https://github.com/qgis/QGIS/issues/48462) | Fungerar för mig i master |  |
| Markeringen av det identifierade objektet visas fel för en geometrigeneratormarkör från ett annat referenssystem | [#48439](https://github.com/qgis/QGIS/issues/48439) | [PR #48579](https://github.com/qgis/QGIS/pull/48579) | Återstår |
| Det går inte att klistra in kopierade objekt som ett tillfälligt lager | [#48401](https://github.com/qgis/QGIS/issues/48401) | [PR #48611](https://github.com/qgis/QGIS/pull/48611) | Återstår |
| QGIS kraschar när ett formulär med relationsinnehåll öppnas | [#48443](https://github.com/qgis/QGIS/issues/48443) | [PR #48616](https://github.com/qgis/QGIS/pull/48616) | Återstår |
| Relationsreferenswidgeten: Filteruttrycket fungerar inte med variabler | [#48190](https://github.com/qgis/QGIS/issues/48190) | [PR #48619](https://github.com/qgis/QGIS/pull/48619) | Återstår |
| Slumpmässig ordning på attributen i en Oracle-objektfråga | [#35309](https://github.com/qgis/QGIS/issues/35309) | [PR #48668](https://github.com/qgis/QGIS/pull/48668) | Nej |
| CSV-datakällan konverteras inte korrekt från 3.16 till 3.22 och projekten går inte längre att använda | [#48587](https://github.com/qgis/QGIS/issues/48587) | Fungerar för mig i 3.24 och master |  |
| Dokumentationens doctest misslyckas | [QGIS utvecklarlista](https://lists.osgeo.org/pipermail/qgis-developer/2022-May/064720.html) | [Pullbegäran för QGIS-dokumentationen 7581](https://github.com/qgis/QGIS-Documentation/pull/7581) | Nej |
| Alternativet ”Lägg till i grupp” i fönstret för underlager lägger alltid till lagret överst i lagerträdet | [#48694](https://github.com/qgis/QGIS/issues/48694) | [PR #48696](https://github.com/qgis/QGIS/pull/48696) | Nej |
| Namn och id för kartobjekt i GetProjectSettings följer omvänd ordning mot den som används när kartobjekten läggs till i en layout | [#46143](https://github.com/qgis/QGIS/issues/46143) | [PR #48728](https://github.com/qgis/QGIS/pull/48728) | Nej |
| Avbrutna infogningar i PostGIS-tabeller utan geometri sparas ändå | [#48171](https://github.com/qgis/QGIS/issues/48171) | [PR #48741](https://github.com/qgis/QGIS/pull/48741) | Nej |
| Inkonsekvent avrundning av koordinater i rasterlagrets egenskaper | [#48767](https://github.com/qgis/QGIS/issues/48767) | [PR #48790](https://github.com/qgis/QGIS/pull/48790) | Återstår |
| När man drar och släpper en PostGIS-tabell i QGIS webbläsarpanel ändras geometrikolumnens namn | [#48748](https://github.com/qgis/QGIS/issues/48748) | [PR #48796](https://github.com/qgis/QGIS/pull/48796) | Nej |
| Lagerfiltret fungerar inte för flerradiga strängvärden med radbrytningar | [#47530](https://github.com/qgis/QGIS/issues/47530) | [PR #48818](https://github.com/qgis/QGIS/pull/48818) | Inget behov |
| QGIS kraschar vid sökning i uttrycksbyggaren | [#48189](https://github.com/qgis/QGIS/issues/48189) | [PR #48856](https://github.com/qgis/QGIS/pull/48856) | [PR #48864](https://github.com/qgis/QGIS/pull/48864) |
| GetPrint på servern tillämpar prefixet LAYERS (map0:LAYERS) på alla kartor när flera kartor följer kartteman | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | Återstår |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Felrättningar av Alex Bruy
| Felrubrik | URL till ärenden (om rapporterat, GitHub) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| QgsProcessingParameterMultipleLayers lägger till ett extra listelement när indata ordnas om | [#45634](https://github.com/qgis/QGIS/issues/45634) | Fungerar för mig i 3.24 och master |  |
| GDAL Vektor till raster (gdal_rasterize) misslyckas med att skapa ESRI ASCII-utdata | [#39140](https://github.com/qgis/QGIS/issues/39140) | Inget fel |  |
| Bearbetning: Drape / qgis:setzfromraster hanterar NODATA inkonsekvent | [#43650](https://github.com/qgis/QGIS/issues/43650) | Fungerar för mig i master |  |
| Algoritmens utdatanod placeras halvvägs utanför modellens arbetsyta | [#48132](https://github.com/qgis/QGIS/issues/48132) | [PR #48600](https://github.com/qgis/QGIS/pull/48600) | [PR #48661](https://github.com/qgis/QGIS/pull/48661) |
| Inkonsistenta CRS-namn och id:n i Kopiera koordinat på kartduken | [#37226](https://github.com/qgis/QGIS/issues/37226) | [PR #48599](https://github.com/qgis/QGIS/pull/48599) |  |
| QGIS batchläge skapar mellanrum mellan rader när formuläret fylls i | [#43869](https://github.com/qgis/QGIS/issues/43869) | [PR #48601](https://github.com/qgis/QGIS/pull/48601) | [PR #48636](https://github.com/qgis/QGIS/pull/48636) |
| Dialogrutan för bearbetningsinställningar töms efter en sökning i inställningsdialogrutan | [#34543](https://github.com/qgis/QGIS/issues/34543) | [PR #48602](https://github.com/qgis/QGIS/pull/48602) | [PR #48633](https://github.com/qgis/QGIS/pull/48633) |
| QgsProcessingAlgorithm med flaggan FlagHideFromModeler visas ändå i modellbyggaren | [#48586](https://github.com/qgis/QGIS/issues/48586) | [PR #48603](https://github.com/qgis/QGIS/pull/48603) | [PR #48632](https://github.com/qgis/QGIS/pull/48632) |
| Utdata från massgeokodning med Nominatim saknar CRS när de sparas direkt till fil | [#48385](https://github.com/qgis/QGIS/issues/48385) | [PR #48618](https://github.com/qgis/QGIS/pull/48618) | [PR #48708](https://github.com/qgis/QGIS/pull/48708) |
| Iteration över objekt i en bearbetningsalgoritm skapar inte rätt målmapp | [#48383](https://github.com/qgis/QGIS/issues/48383) | [PR #48646](https://github.com/qgis/QGIS/pull/48646) | [PR #48657](https://github.com/qgis/QGIS/pull/48657) |
| QGIS kraschar när flera lager dras i kontrollen för lagervalet för en bearbetningsalgoritm | [#47728](https://github.com/qgis/QGIS/issues/47728) | [PR #48649](https://github.com/qgis/QGIS/pull/48649) | [PR #48656](https://github.com/qgis/QGIS/pull/48656) |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Alex Bruy](https://www.qcooperative.net/)
### Felrättningar av Sandro Santilli
| Felrubrik | URL till ärenden (om rapporterat, GitHub) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Lägg till ett enkelt Bash-skript för att köra tester som i CI | [QGIS QEP nr 244](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/244) | [PR #48617](https://github.com/qgis/QGIS/pull/48617) | Olämpligt |
| test_provider_eptprovider avbryts ibland | [#48778](https://github.com/qgis/QGIS/issues/48778) | [PR #48793](https://github.com/qgis/QGIS/pull/48793) | Behövs inte |
| Problem med klassen QgsVectorLayerUndoCommand (QGIS kraschar) | [#23243](https://github.com/qgis/QGIS/issues/23243) | [PR #48700](https://github.com/qgis/QGIS/pull/48700) | [PR #48934](https://github.com/qgis/QGIS/pull/48934) |
| Kontrollera att källfiler inte skrivs över | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #48654](https://github.com/qgis/QGIS/pull/48654) | Olämpligt |
| TestQgsGdalProvider misslyckas när NetCDF-stöd saknas | [#48906](https://github.com/qgis/QGIS/issues/48906) | [PR #48907](https://github.com/qgis/QGIS/pull/48907) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| test_core_gdalprovider ändrar källfilen tests/testdata/zip/landsat_b1.zip | [#48846](https://github.com/qgis/QGIS/issues/48846) | [PR #48917](https://github.com/qgis/QGIS/pull/48917) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| Ta bort utlösaren gpkg_metadata_reference_column_name_update som skapats av GDAL < 2.4.0 | Ej tillämpligt | [PR #48953](https://github.com/qgis/QGIS/pull/48953) | [PR #48957](https://github.com/qgis/QGIS/pull/48957) |
| Rätta att bearbetning i analystestet ändrar källfiler | [#48937](https://github.com/qgis/QGIS/issues/48937) | [PR #48959](https://github.com/qgis/QGIS/pull/48959) | [PR #48961](https://github.com/qgis/QGIS/pull/48961) |
| ctest: Ingen modul med namnet ”qgis.server” | [#48958](https://github.com/qgis/QGIS/issues/48958) | [PR #48993](https://github.com/qgis/QGIS/pull/48993) | [PR #48999](https://github.com/qgis/QGIS/pull/48999) |
| PyQgsLocalServer-testet misslyckas: AttributeError: modulen ”platform” saknar attributet ”dist” | [#48962](https://github.com/qgis/QGIS/issues/48962) | [PR #48976](https://github.com/qgis/QGIS/pull/48976) | [PR #49028](https://github.com/qgis/QGIS/pull/49028) |
| Rätta gamla GDAL-utlösare i GeoPackage-filer | Ej tillämpligt | [PR #49037](https://github.com/qgis/QGIS/pull/49037) | [PR #49039](https://github.com/qgis/QGIS/pull/49039) |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Sandro Santilli (strk)](https://strk.kbt.io/)
### Felrättningar av Nyall Dawson
| Felrubrik | URL till ärenden (om rapporterat, GitHub) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| layer_property(..., 'path') bör fungera för alla lagertyper | [#49011](https://github.com/qgis/QGIS/issues/49011) | [PR #49042](https://github.com/qgis/QGIS/pull/49042) | [PR #49046](https://github.com/qgis/QGIS/pull/49046) |
| Förbättra gränssnittet för att skapa virtuella lager | Ej rapporterat | [PR #49015](https://github.com/qgis/QGIS/pull/49015) | Olämpligt |
| [DB Manager] Läs inte in förhandsvisningslager i projektet | [#47159](https://github.com/qgis/QGIS/issues/47159) | [PR #49016](https://github.com/qgis/QGIS/pull/49016) | [PR #49019](https://github.com/qgis/QGIS/pull/49019) |
| Lås inte programmet när ett fel uppstår vid skapande av ett virtuellt lager | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Incheckning 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | För påträngande |
| Erbjud bara vektorlagerleverantörer för virtuella lager | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Incheckning 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | För påträngande |
| Rätta val och avval av alla i dialogrutan för offlineredigering när vissa lager finns i avmarkerade grupper | [#48971](https://github.com/qgis/QGIS/issues/48971) | [PR #48985](https://github.com/qgis/QGIS/pull/48985) | [PR #49002](https://github.com/qgis/QGIS/pull/49002) |
| Rätta att objekt i attributtabellen markeras när muspekaren förs över dem med mörka teman | [#48914](https://github.com/qgis/QGIS/issues/48914) | [PR #48986](https://github.com/qgis/QGIS/pull/48986) | [PR #49001](https://github.com/qgis/QGIS/pull/49001) |
| Rätta att atlasens uttryckssammanhang saknas vid återgivning av objektens översiktsramar | [#48963](https://github.com/qgis/QGIS/issues/48963) | [PR #48967](https://github.com/qgis/QGIS/pull/48967) | [PR #48984](https://github.com/qgis/QGIS/pull/48984) |
| Rätta regressionen som gör att villkorsstyrda stilar för attributtabeller i layouter inte tillämpas | [#48965](https://github.com/qgis/QGIS/issues/48965) | [PR #48968](https://github.com/qgis/QGIS/pull/48968) | [PR #48973](https://github.com/qgis/QGIS/pull/48973) |
| Granska och slutför öppen PR [PR #48314](https://github.com/qgis/QGIS/pull/48314) |  |  |  |
| Rätta geometribaserade uttrycksattribut för diagram | [#47800](https://github.com/qgis/QGIS/issues/47800) | [PR #48893](https://github.com/qgis/QGIS/pull/48893) | [PR #48911](https://github.com/qgis/QGIS/pull/48911) |
| Rätta precisionsförlust när en utbredning anges manuellt i kontrollerna för utbredning i Bearbetning | [#48887](https://github.com/qgis/QGIS/issues/48887) | [PR #48895](https://github.com/qgis/QGIS/pull/48895) | [PR #48910](https://github.com/qgis/QGIS/pull/48910) |
| Rätta vissa för små ikoner på skärmar med hög bildpunktstäthet | Ej rapporterat | [PR #48875](https://github.com/qgis/QGIS/pull/48875) | Olämpligt |
| Gör atlasens täckningslager tillgängligt i uttrycksbyggaren för anpassat rutnätsformat | [#48833](https://github.com/qgis/QGIS/issues/48833) | [PR #48839](https://github.com/qgis/QGIS/pull/48839) | [PR #48894](https://github.com/qgis/QGIS/pull/48894) |
| Rätta regressionen där användardefinierad standardstil inte tillämpas på MapInfo TAB-filer | [#48667](https://github.com/qgis/QGIS/issues/48667) | [PR #48840](https://github.com/qgis/QGIS/pull/48840) | [PR #48892](https://github.com/qgis/QGIS/pull/48892) |
| Rätta val av värden från QgsFeatureListComboBox | [#48459](https://github.com/qgis/QGIS/issues/48459) | [PR #48841](https://github.com/qgis/QGIS/pull/48841) | [PR #48881](https://github.com/qgis/QGIS/pull/48881) |
| Rätta rensning av värden i spinnrutorna för förskjutning längs linjen | Ej rapporterat | [PR #48872](https://github.com/qgis/QGIS/pull/48872) | [PR #48878](https://github.com/qgis/QGIS/pull/48878) |
| Rätta den tvetydiga inställningen ”Visa alla etiketter” och regressioner som uppstår när den misstolkas vid etikettering | [#41043](https://github.com/qgis/QGIS/issues/41043) | [PR #48771](https://github.com/qgis/QGIS/pull/48771) | För påträngande |
| Huvudanteckningslagret bör följa projektets referenssystem så länge det saknar objekt | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | För påträngande |
| Rätta vissa missvisande varningar om transformationer för referenssystem utanför jorden | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | För påträngande |
| Visa aldrig dialogrutan för val av transformation för det första lagret som läggs till i ett projekt | Ej rapporterat | [PR #48811](https://github.com/qgis/QGIS/pull/48811) | [PR #48814](https://github.com/qgis/QGIS/pull/48814) |
| Se till att uttryck på lagernivå fungerar korrekt för diagram | [#47800](https://github.com/qgis/QGIS/issues/47800)0 | [PR #48803](https://github.com/qgis/QGIS/pull/48803) | [PR #48813](https://github.com/qgis/QGIS/pull/48813) |
| Rätta hantering av WMTS-källor med dimensioner i QGIS webbläsarpanel | [#36264](https://github.com/qgis/QGIS/issues/36264) | [PR #48800](https://github.com/qgis/QGIS/pull/48800) | [PR #48812](https://github.com/qgis/QGIS/pull/48812) |
| Se till att alla enheter ändras när utdataenheten för en symbol ställs in | [#45961](https://github.com/qgis/QGIS/issues/45961) | [PR #48786](https://github.com/qgis/QGIS/pull/48786) |  |
| Rätta att nätlagrets stil försvinner när en bruten sökväg till lagret repareras | Ej rapporterat | [PR #48765](https://github.com/qgis/QGIS/pull/48765) | [PR #48768](https://github.com/qgis/QGIS/pull/48768) |
| Visa markeringar för förankrade etiketter även för förankrade böjda etiketter | [#48753](https://github.com/qgis/QGIS/issues/48753) | [PR #48764](https://github.com/qgis/QGIS/pull/48764) | Ej tillämpligt |
| Dölj inte delar av nätåtergivarens komponent om lagret är ogiltigt | Ej rapporterat | [PR #48757](https://github.com/qgis/QGIS/pull/48757) |  |
| Lägg till en komponent för lageropacitet i nätåtergivarens egenskaper | Ej rapporterat | [PR #48756](https://github.com/qgis/QGIS/pull/48756) |  |
| Granska och slutför öppen PR [PR #44941](https://github.com/qgis/QGIS/pull/44941) |  |  |  |
| Rätta en krasch när QgsProject::instance() nås utan en QgsApplication | Ej rapporterat | [PR #48721](https://github.com/qgis/QGIS/pull/48721) | Ej tillämpligt |
| Bättre metod för att filtrera listor efter taggar som fungerar med olika stilar | [#48659](https://github.com/qgis/QGIS/issues/48659) | [PR #48689](https://github.com/qgis/QGIS/pull/48689) | Ej tillämpligt |
| Rätta långsam layoutvy när kartbok och filter för teckenförklaringen är aktiverade | [#47033](https://github.com/qgis/QGIS/issues/47033) | [PR #48686](https://github.com/qgis/QGIS/pull/48686) | [PR #48704](https://github.com/qgis/QGIS/pull/48704) |
| Rätta en krasch efter körning av en modell från historikdialogrutan | [#40258](https://github.com/qgis/QGIS/issues/40258) | [PR #48687](https://github.com/qgis/QGIS/pull/48687) | [PR #48709](https://github.com/qgis/QGIS/pull/48709) |
| Rätta en krasch när QGIS avslutas | Löser troligen flera öppna ärenden men behöver bekräftas av slutanvändare | [Incheckning 5b052730b5](https://github.com/qgis/QGIS/commit/5b052730b5c10f12570dd5e68fca1962f113b3f3) | För påträngande |
| Lägg till stöd för kartfälttyper i minnesleverantören för att undvika dataförlust i modeller och bearbetning | Ej rapporterat | [PR #48638](https://github.com/qgis/QGIS/pull/48638) | För påträngande |
| Rätta en krasch vid konvertering av en böjd geometri till kurvor | [#48045](https://github.com/qgis/QGIS/issues/48045) | [#48045](https://github.com/qgis/QGIS/issues/48045) | [PR #49024](https://github.com/qgis/QGIS/pull/49024) |
| Rätta många minnesläckor | Ej rapporterat | [PR #48590](https://github.com/qgis/QGIS/pull/48590) | Ej tillämpligt |
| Rätta rullning med Ctrl på symbolknappar | Ej rapporterat | [PR #48581](https://github.com/qgis/QGIS/pull/48581) | Ej tillämpligt |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
