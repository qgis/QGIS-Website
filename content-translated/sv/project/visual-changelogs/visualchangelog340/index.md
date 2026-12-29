---
HasBanner: false
draft: false
releaseDate: '2024-10-25'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.40
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.40{#changelog340 }
![](images/projects/83f1bc659777bc49e8e237625dfaa08f054e929c.png)

Releasedatum: 2024-10-25

QGIS-projektet gläds åt att presentera QGIS 3.40, som utvecklar plattformens funktioner för både yrkesverksamma och entusiaster inom geodata och understryker vårt åtagande att ge användarna nya verktyg för rumslig analys.

Den här versionen innebär stora framsteg inom färghantering, som beskrivs i [QEP283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283). Stöd för CMYK-färger och möjligheten att ange färgprofiler enligt International Color Consortium (ICC) har införts för komponenter, uttryck och kartografiska arbetsflöden för att säkerställa korrekt färgåtergivning i olika medier.

Dessutom har QGIS nu inbyggd integrering med [STAC](https://stacspec.org/en/)-datakällor, vilket ger enklare åtkomst till fjärranslutna datakällor via QGIS webbläsare. Nya funktioner gör det möjligt att lagra egna PyQGIS-uttryck och metoder direkt i projektfiler, vilket ger användarna större flexibilitet i datahanteringen. Detta skapar också nya möjligheter till automatisering och kan öka produktiviteten och underlätta samarbetet i team.

Versionen innehåller också en mängd andra nya funktioner, bland annat förbättringar av etikettering, 3D-vyer, nätverk och attributtabeller.

Vill du snabbt se alla nya funktioner kan du se [översiktsvideon på YouTube](https://www.youtube.com/watch?v=2Pk-etS1HNo).

[![](https://img.youtube.com/vi/2Pk-etS1HNo/0.jpg)](https://www.youtube.com/watch?v=2Pk-etS1HNo)

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS stöds av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns på vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell stödmedlem i projektet finns mer information på sidan om [stödmedlemskap](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och åtgärda fel. En fullständig lista över nuvarande sponsorer finns nedan. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.
## Kartverktyg
### Funktion: Beakta lagrets och projektets höjdsystem i identifieringsresultaten
Om både vektorlagret och projektet har höjdsystem och dessa skiljer sig åt visas även det transformerade Z-värdet för de identifierade objekten i projektets höjdsystem.

![](images/entries/2249cc72d87c0b0542213451037df8bbefbad6ba.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Visa relationer som hänvisar till objektet i identifieringsverktyget
I tidigare QGIS-versioner visades endast refererade relationer (relaterade objekt som det aktuella objektet pekar på) när användaren undersökte ett objekt med identifieringsverktyget. Nu visas även relationer till objekt som pekar på det aktuella objektet. De stöds på valfritt nästlingsdjup.

Dessutom har hanteringen av relaterade objekt i identifieringsverktyget förbättrats på flera sätt, bland annat genom:
- att dubbla relationsreferenser förhindras
- att relationer läses in först när en nod fälls ut (så att inläsningen av relaterade referenser inte växer explosionsartat)
- ett reglage för att aktivera eller inaktivera relationsreferenser
- ett alternativ i snabbmenyn för ”Identifiera objekt” som läser in ett nästlat relaterat objekt som rot i identifieringsverktyget

![](images/entries/c9580e44b7f4f2ec945843c468b661ded749b8a5.webp)

Funktionen utvecklades av [Even Rouault](https://github.com/rouault)
## Användargränssnitt
### Funktion: Valfri automatisk storleksanpassning av alla kolumner när attributtabellen öppnas
Ett nytt alternativ på fliken Datakällor i dialogrutan Alternativ (som öppnas via menyn Inställningar) gör att QGIS alltid anpassar attributtabellens kolumner efter innehållet när tabellen öppnas.

![](images/entries/eb2cc3cadf1ebb453de585e564fb0a56ff1c6ccf.gif)

Funktionen utvecklades av [Ben Wirf](https://github.com/benwirf)
### Funktion: Dupliceringsknapp i åtgärdsdialogrutan
En dupliceringsknapp har lagts till i dialogrutan för åtgärder i lageregenskaperna.

![](images/entries/6f0479c9233e8193625e98494da97029a6d0d30b.webp)

Funktionen utvecklades av [Speedrace4](https://github.com/Speedrace4)
## Symbolik
### Funktion: Stilkategorier för rasterlager
QGIS stöder nu kategorier för kopiering av egenskaper och stilar mellan rasterlager, så att man inte längre måste använda `AllStyleCategories` som tidigare. Följande kategorier för rasterdata ingår:
- `LayerConfiguration`
- `Temporal`
- `Elevation`
- `MapTips`
- `Notes`
- `CustomProperties`
- `Symbology`
- `Rendering`

Dessutom stöds dessa stilar vid import och export av QML-/SLD-filer för lagerdefinitioner och stilar. Det gör hanteringen av rasterlager mer lik hanteringen av vektorlager.

![](images/entries/0a6aeadd40690988d3560966b673045e568f86a7.webp)

Funktionen finansierades av [kantonen Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Funktion: Lägg till symbollagertypen ”Linjär referens”
Den här nya symbollagertypen gör det möjligt att placera textetiketter med jämna mellanrum längs en linje eller vid befintliga noder. Positionerna kan beräknas med kartesiska avstånd eller interpoleras från Z- och M-värden.

Funktionerna omfattar:
- Etiketter kan placeras med fasta kartesiska 2D-avstånd, med jämna intervall som beräknas genom linjär interpolering av geometrins Z- eller M-värden eller vid befintliga noder
- Etiketter kan visa antingen det sammanlagda avståndet hittills eller det linjärt interpolerade Z-/M-värdet
- Textåtergivaren ritar etiketterna, så alla dess funktioner är tillgängliga för dem, inklusive buffertar och skuggor.
- QGIS klasser för talformat formaterar tal som strängar, så användaren kan anpassa exempelvis antalet decimaler
- Den valfria inställningen ”Hoppa över multiplar av” gör att etiketter vars värden är multiplar av det angivna värdet hoppas över. Det går då att skapa sammansatta referensetiketter, exempelvis med två linjära referenssymbollager där det ena märker ut var 100:e meter med liten stil men hoppar över multiplar av 1 000, och det andra märker ut var 1 000:e meter med stor, fet stil.
- Etiketternas vinkel beräknas som ett medelvärde längs linjesträngen, så att små skarpa ojämnheter inte ger missprydande etikettvinklar
- Markörer kan vid behov placeras vid referenspunkterna i linjesträngen med en fullständig QGIS-markörsymbol. Det gör det exempelvis möjligt att visa en kryssmarkering vid den etiketterade punkten för att efterlikna en linjal
- Datadefinierad styrning av placeringsintervall, överhoppade multiplar, markörernas synlighet och längden för beräkning av medelvinkeln

Anmärkningar:
- Vid avståndsbaserad placering av etiketter beräknas avstånden enbart i två dimensioner med kartesiska beräkningar utifrån lagrets ursprungliga referenssystem. I framtiden skulle detta kunna utökas med alternativ för kartesiska avstånd i 3D eller ellipsoidiska avstånd.

![](images/entries/ac3d8027aaa1dce55a600831bbe0a51d890f9206.webp)

Funktionen finansierades av [Swiss QGIS User Group](https://www.qgis.ch/de/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Implementera interpolering av färgramper för CMYK
Funktionen finansierades av Bordeaux Métropôle

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Förhandsvisning av CMYK-färger
Förhandsvisningen av CMYK-färger visar färgvärdet som en lista med flyttal

![](images/entries/bf96aab2e61c942bc43fbdab4f00d3f90ad5818d.webp)

Funktionen finansierades av Métropôle de Bordeaux

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Välj färgkomponent som flyttal
QGIS färgkomponent stöder nu val av färgkomponent som ett flyttal med två decimaler

![](images/entries/ac91b68a5cbaf6376aa12091077f7b5133d2049b.webp)

Funktionen finansierades av Bordeaux Métropôle

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Tillåt markörsymboler vid pratbubblans slutpunkt
En markörsymbol kan återges under pratbubblans slutpunkt. Funktionen gör det möjligt att ge pratbubblorna samma utseende som objekten i det äldre anteckningsramverket.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Buffertar för markörsymboler
QGIS har nu ”buffertar” för markörsymboler. Precis som etikettbuffertar ger markörbuffertar en ljuskranseffekt runt symbolerna som gör dem tydligare mot olika bakgrunder.

Buffertar definieras på symbolnivå och beräknas och ritas utifrån formen hos markörens ALLA symbollager. Det gör dem mycket enkla att konfigurera, eftersom samma resultat för hand skulle kräva många duplicerade symbollager och inställningar!

Ändringen är avsedd att täppa till en av de mycket få återstående större luckorna i QGIS symbologi jämfört med ArcMap, som i årtionden har haft stöd för enfärgade ”ljuskransar” runt markörer.

![](images/entries/391b7def075a5dcdc026d0e625bb3f6483bc580a.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för tolerans för pixelvärden i QgsRasterTransparency
Gör att pixlar vars färgkomponenter ligger strax utanför angivna RGB-värden också kan behandlas som genomskinliga

Användbart för fotografier eller komprimerade raster där ett intervall av färgvärden måste göras genomskinligt.

![](images/entries/73a7b62e6c22c27056a35c9d827f8ac3955f7b57.webp)

Funktionen finansierades av [Middle Third Geological](https://www.linkedin.com/in/deryk-forster-44a415104/?original_referer=https%3A%2F%2Fwww%2Egoogle%2Ecom%2F&originalSubdomain=au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Annoteringar
### Funktion: Uppgradera automatiskt SVG- och textanteckningar till anteckningslagerobjekt när projektet läses in
Vi har förbättrat arbetsflödet för projekt med äldre anteckningsobjekt. I tidigare QGIS-versioner hade äldre anteckningsobjekt (text, HTML, SVG och formulär) inte flyttats över till det nya ramverket, vilket påverkade arbetsflödena. I 3.40 har vi prioriterat text och SVG, uppdaterat ramverket och lagt till de funktioner som saknades. När äldre projekt läses in konverteras gamla SVG- och textanteckningar nu automatiskt och utan meddelande till de nya objekttyperna bild och rektangulär text.
- Flera fel har rättats under arbetet och följande funktioner har lagts till:
- Hänvisningar för anteckningar, inklusive text vid punkt, rektangulär text och bildanteckningar.
- Markörsymbol som kan ritas som en del av hänvisningsstilen ”ballong”.
- Tillhörande ”synlighetslager” för anteckningar.
- En redigeringskomponent för formaterad text som gör det möjligt att interaktivt skapa HTML-innehåll för text vid punkt och rektangulär text.
- Städning av användargränssnittet.

Funktionen finansierades av [QGIS Grant Programme 2024](https://github.com/qgis/PSC/issues/60)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för hänvisningar till punkttext, rektangulär text och bildobjekt
Det går att skapa hänvisningslinjer (eller ballonghänvisningar) som förbinder texten med en plats på kartan. För att skapa en hänvisning väljer användaren textobjektet och drar sedan mittnoden med ett x till önskad slutpunkt.

Hänvisningarnas stilar kan ändras i panelen för lagerstilar.

![](images/entries/87e3c18cbb4eb5bdb2ee4a2a690ffbb1f6ae2bde.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Lägg till alternativet länkat lager för anteckningslager
I enlighet med [QEP#269](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/269) har inställningen ”Länkat lager” lagts till på sidan för återgivning av anteckningslager. Användaren kan vid behov ange ett länkat synlighetslager för anteckningslagret. Om ett sådant lager anges ritas anteckningarna bara när det länkade lagret är synligt på kartan.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Lägg till objekttypen bildanteckning
SVG- eller rasterbilder kan återges som objekt i ett anteckningslager. Det finns alternativ för att
- låsa bildens proportioner
- rita med en bakgrundssymbol
- rita med en ramsymbol
- använda länkade eller inbäddade bilder
- återge med skalberoende eller fasta storlekar

![](images/entries/14d168314617843058d4cfe38b8c15abb96114b4.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)] (https://north-road.com)
## Etikettering
### Funktion: Stöd för vågrät justering i HTML-etiketter
För flerradiga etiketter går det att använda något av följande:
- HTML-attribut
- CSS ”text-align: xxx”
- Vissa HTML-texttaggar

Justering åt vänster, åt höger, centrerad och marginaljusterad stöds

Vågrät justering kan användas överallt där HTML-text återges, UTOM för böjda etiketter, som är begränsade till en rad

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Formatering av HTML-rubriker i HTML-etiketter
HTML-etiketter stöder nu rubriktaggar (h1/h2/.../h6) och tillhörande formatering.

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för CSS-egenskapen word-spacing i HTML-etiketter
QGIS stöder nu word-spacing i HTML-etiketter och på andra ställen där HTML-textformatering används. CSS-regler som ”word-spacing: 12” kan användas för att öka ordavståndet i ett avsnitt av HTML-texten. Ordavståndet anges alltid i punkter.

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Regler för etikettmotorn
I enlighet med [QEP#299](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/299) har ett nytt API-ramverk införts för att ange avancerade regler för projektets etikettmotor. Fyra inledande regeltyper har implementerats:
- QgsLabelingEngineRuleMinimumDistanceLabelToFeature: hindrar etiketter från att placeras för *nära* objekt i ett annat lager
- QgsLabelingEngineRuleMaximumDistanceLabelToFeature: hindrar etiketter från att placeras för *långt* från objekt i ett annat lager
- QgsLabelingEngineRuleMinimumDistanceLabelToLabel: hindrar etiketter från att placeras för nära etiketter i ett annat lager
- QgsLabelingEngineRuleAvoidLabelOverlapWithFeature: hindrar etiketter från att överlappa objekt i ett annat lager

Observera att de tre första reglerna kräver en version byggd med GEOS &gt;= 3.10 och inte är tillgängliga med äldre GEOS-versioner.

Ett register för tillgängliga regelklasser har också införts, liksom serialisering av regler och konfiguration i QGIS-projekt.

![](images/entries/f65ac82ccaa14f9017904db8badb25afc6e87bc5.webp)

Funktionen finansierades av Rubicon Concierge Real Estate

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för img-taggar i HTML-etiketter
Det går att använda img-taggar i HTML-etiketter. Följande regler gäller:
- Bildens sökväg anges med attributet src="xxx". Lokala sökvägar, HTTP och base64-kodade sökvägar tillåts
- Alla bildformat som QGIS kan läsa kan användas
- Bildstorlekar kan anges med attributen width="\#\#" och height="\#\#". Om bredd eller höjd inte anges beräknas den automatiskt från originalbildens storlek
- Om bredd eller höjd anges tolkas värdena som punkter
- CSS-inställningarna width/height följs INTE (detta är en begränsning i Qt)
- Bilder stöds inte i böjda textetiketter
- Bilder placeras endast i textraden. Flytande bilder stöds inte

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Diagram
### Funktion: Staplade diagram
Staplade diagram gör det möjligt att ordna flera ”underdiagram” intill varandra, vågrätt eller lodrätt, för ett enda objekt. På så sätt går det att skapa komplexa diagramobjekt som befolkningspyramider.

Implementeringen innehåller flera nya inställningar för staplade diagram och underdiagram. Den modala dialogrutan för diagraminställningar har flyttats till stilpanelen.

![](images/entries/798c8f7ffe9acd928e7df5820212b39f22ef42fd.webp)

Funktionen finansierades av [Landesamt für Vermessung und Geoinformation (LVG) Vorarlberg i samarbete med QGIS user group Switzerland.](https://vorarlberg.at/-/landesamt-fuer-vermessung-und-geoinformation-l-1)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Mesh
### Funktion: Gränssnitt för att lägga till Quantized Mesh-lager
Nya gränssnittselement gör det möjligt att läsa in Quantized Mesh-datakällor och lager i QGIS datapanel och i hanteraren för datakällor.

![](images/entries/9873b9077c396a54266bed908c8b68a46e5ecd5c.webp)

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [David Koňařík](https://github.com/dvdkon)
## Rendering
### Funktion: Stöd för flera källor för vektorplattor
QGIS har fått utökat stöd för att läsa in vektorplattor med flera källor eller webbadresser i en enda stildefinition.

![](images/entries/c52b6dfb4751aed9c39b719d8d4c44c3eaec3a32.webp)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
## 3D-funktioner
### Funktion: Beakta vektorlagrets vertikala referenssystem i 3D-kartvyer
Det vertikala referenssystem som angetts för lagret beaktas i 3D-kartvyer om projektet har både ett icke-geografiskt 2D-referenssystem och ett vertikalt referenssystem.

Observera att detta bara påverkar nya 3D-kartvyer. Det finns för närvarande ingen inställning för att ändra referenssystemet för befintliga 3D-kartvyer.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Klippavstånd för 3D-scen
Ett nytt alternativ för att ställa in `gl_clipistance` i 3D-vyer filtrerar bort objektnoder utanför den angivna utbredningen och beskär därmed vyn längs flera plan.

Inställningen styrs med metoderna `enableClipping()` och `disableClipping()` på `Qgs3DMapScene`-objekt.

![](images/entries/4ec6126f373e56755809edbabc74b0cd5a5ee160.webp)

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## Utskriftslayouter
### Funktion: Stöd för att sammanfoga celler i manuella tabeller
Angränsande celler i manuella tabeller i layouten kan sammanfogas.

Markera flera celler i en rektangel i tabellredigeraren och välj sedan ”Sammanfoga markerade celler” på menyn Tabell. Sammanfogade celler kan delas igen med ”Dela markerade celler”.

![](images/entries/12309cc445c6d00d56ef0f724be0828bb3e094d0.webp)

Funktionen finansierades av FLYGHT7

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Skapa giltiga PDF/X-4-filer
I enlighet med [QEP#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283) skapar QGIS en giltig PDF/X-4-fil om färgrymden har angetts

Funktionen finansierades av Bordeaux Métropôle

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Ange gruppnamn för objekt i geospatiala PDF-filer
Med den nya inställningen ”Gruppnamn” i avsnittet ”Återgivning” för layoutobjekt kan användaren ange en grupp för export till geospatial PDF. Om ett namn anges skapas en motsvarande grupp i lagerträdet i den exporterade PDF-filen. Objektet visas bara när gruppen är markerad.

Det gör att innehåll kan visas selektivt som en grupp i läsare av geospatiala PDF-filer. Exempelvis kan extra layoutinnehåll som beskrivande etiketter och teckenförklaringar visas bara när gruppens lager är synliga. Det ger större flexibilitet vid export till geospatial PDF.

![](images/entries/a0f64c99c2a62dee9681d01dec7a39d991377a85.webp)

Funktionen finansierades av Rubicon Concierge Real Estate Services

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till Sidegenskaper på layoutens huvudmeny
Ett menyalternativ för att öppna Sidegenskaper har lagts till på huvudmenyn i gränssnittet för utskriftslayout.

![](images/entries/44407afcb40294680e8aad845bb2cf0060cfe034.webp)

Funktionen utvecklades av [Vedran Stojnović](https://github.com/phidrho)
### Funktion: Lägg till val av skalmetod för layoutens skalstockar
Ett nytt alternativ gör det möjligt att välja en metod för att beräkna kartskalan i utskriftslayouter. Skalan kan beräknas:
- längs kartans ramkant nedtill
- längs mitten av kartramen
- längs kartans ramkant upptill
- som medelvärdet av alla tre mätningarna

Som standard använder nya skalstockar medelvärdesmetoden i stället för den tidigare metoden ”längs nederkanten”. Det hanterar bättre fall där skalan upptill eller nedtill på kartan inte kan beräknas, exempelvis när kartans över- eller underkant ligger utanför det område där kartans referenssystem är giltigt.

![](images/entries/ff809eacb3e8701d38d43292ae3d5694cb16076d.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Uttryck
### Funktion: Lägg till talformatet ”Eget uttryck”
Med det här talformatet kan användaren skapa ett eget QGIS-uttryck för att formatera tal. Uttrycket kan hämta värdet som ska formateras via variabeln @value och sedan använda valfri vanlig QGIS-uttrycksfunktion för att formatera det.

Det kan användas överallt där QgsNumericFormat stöds, exempelvis i layoutens skalstockar, höjdprofiler, layouttabeller och färgrampsförklaringar

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lägg till uttrycken line\_interpolate\_point\_by\_m och line\_locate\_m
Två nya funktioner i uttrycksmotorn hanterar M-värden längs linjesträngar:
- `line_interpolate_point_by_m`: returnerar en punktgeometri som interpolerats längs en linje med M-dimension och har motsvarande M-värde.
- `line_locate_m`: returnerar avståndet från linjens början till platsen där ett motsvarande M-värde hittades.

Funktionerna är användbara för tidsdata, exempelvis en linjesträng som representerar ett GPS-spår där M-värdet anger epoktid. Tillsammans med tidskontrollen kan de användas för att skapa animeringar som tidigare var svåra att åstadkomma.

![](images/entries/43d4feab4f7d4fb0fe167c7120b19a7cae13fc47.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Utökat stöd för färgvärden
I enlighet med [QEP#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283) gör nya uttrycksfunktioner det möjligt att hämta färger som innehåller:
- color\_rgbf
- color\_cmykf
- color\_hsvf
- color\_hslf

Till skillnad från befintliga uttrycksfunktioner för färghämtning (till exempel color\_rgb) returnerar dessa funktioner färgvärden med andra interna datatyper. Det förbättrar prestandan och färgtroheten genom att undvika onödiga färgkonverteringar i vissa sammanhang, som när PDF-filer skrivs med ursprungliga CMYK-färger från uttrycksvärden.

Funktionen finansierades av Bordeaux Métropôle

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
### Funktion: Låt användaren spara uttrycksfunktioner i QGIS-projektfilen
I uttrycksbyggaren finns nu ett nytt element, `[Project Functions]`, som gör det möjligt att bädda in egna funktioner i projektfilen.

Det minskar behovet av att manuellt dela Python-kodavsnitt och kopiera dem till användarprofilens katalog eller importera dem till uttrycksbyggaren.

Projektfunktionerna avregistreras när ett projekt stängs och användarfunktionerna läses in igen för att undvika att aktiverade projektfunktioner skriver över dem.

Av säkerhetsskäl kan inläsningen av dessa funktioner när projektet öppnas styras i användarinställningarna, enligt samma princip som för projektmakron.

![](images/entries/fb459ca9362a65771713ed9b571b12a265e0b45d.webp)

Funktionen finansierades av [QGIS användargrupp i Schweiz](https://qgis.ch)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Visa information om vilken uttrycksdialekt som kan användas i filterdialogrutan
Frågebyggaren där filteruttryck för vektorlager anges visar nu vilken uttrycksdialekt som stöds.

![](images/entries/1bd0096fbd0fac4d612b2ca98bc7ef86cedac36e.webp)

Funktionen finansierades av WhereGroup GmbH.

Funktionen utvecklades av [Hannes](https://github.com/kannes)
### Funktion: Lägg till funktionerna project\_color\_object och ramp\_color\_object
I enlighet med [QEP#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283) ger nya uttrycksfunktioner stöd för att ange projekt- och rampfärger med CMYK-värden i uttryck

Funktionen finansierades av Bordeaux Métropole

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Digitalisering
### Funktion: Lägg till ett digitaliseringsverktyg för cirklars skärningspunkt
Ett nytt verktyg för avancerad digitalisering gör det möjligt att välja och digitalisera en punkt där två cirklar skär varandra

För att stödja funktionen har QGIS API utökats med en ny abstrakt klass för liknande COGO-utveckling i framtiden. Python-bindningar har också lagts till för utveckling av avancerade digitaliseringsverktyg och insticksmoduler.

![](images/entries/990ee4bd78f0d0732ca02562ce953bed4c9443a8.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Visuella konstruktionshjälplinjer för avancerad digitalisering
Visuella konstruktionshjälplinjer har lagts till i dockningspanelen för avancerad digitalisering och bygger vidare på det befintliga konstruktionsläget för CAD.

När du spelar in konstruktionshjälplinjer ritar QGIS alla utförda konstruktionssteg som streckade linjer. De förblir synliga så länge avancerad digitalisering är aktiverad. Det går att fästa mot hjälplinjerna och därmed börja nya konstruktionssteg mitt i en tidigare följd av steg.

Konstruktionshjälplinjerna lagras i ett vektorlager som är tillgängligt via panelen för avancerad digitalisering. Det gör att hjälplinjerna kan anpassas ytterligare genom andra processer i programmet, till exempel Python-insticksmoduler.

![](images/entries/d77759a3bc23a050b3e8e9cc5a5d3bb5cc91dff3.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Datahantering
### Funktion: Ange VSI-inloggningsuppgifter när OGR-/GDAL-lager läses in
När OGR-vektorlager eller GDAL-rasterlager läggs till via hanteraren för datakällor kan användaren nu ange VSI-inloggningsuppgifter. Uppgifterna kan anges separat för varje lager som hämtas från molntjänster, så att man slipper använda samma uppgifter under hela QGIS-sessionen via en miljövariabel eller liknande.

Kräver GDAL 3.5 eller senare

![](images/entries/e824e2a5aef50de87656d6beced8ea0ae0f60e41.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Formulär och komponenter
### Funktion: Ändra fältordningen när ett nytt vektorlager skapas
När ett nytt vektorlager skapas, även ett tillfälligt lager eller ett shp-, gpkg- eller SpatiaLite-lager, går det nu att ändra ordningen på fältdefinitionerna.

![](images/entries/3623fff590c84705c9e75fa22c3e0cc9c537c9e0.webp)

Funktionen finansierades av QGIS User Group Denmark

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Åsidosätt parameterns standardwidget via metadata
Det gick tidigare att lägga till nya widgetomslag för bearbetningsparametrar, men inte att åsidosätta de standardomslag som definierats för varje parametertyp.

En ny metadatainställning för parametern, ”widget\_type”, gör det möjligt för utvecklare att åsidosätta standardomslaget för en parameter och få större kontroll över programmets dialogrutor.

`param.setMetadata( } )`

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
## Bearbetning
### Funktion: Algoritmen Öppna fil eller webbadress
En enkel inbyggd algoritm har lagts till för att öppna lokala filer i systemets motsvarande program eller webbadresser i en webbläsare.

Användbar tillsammans med algoritmen Hämta fil för att öppna den hämtade filen eller visa resultat efter att modeller har startat externa system.

![](images/entries/2ab9a02e47e9d3dc7a0c4e1dc5f65d195244869b.webp)

Funktionen finansierades av [kantonen Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Funktion: Lägg till parametertyper för area och volym
Lägger till särskilda parametertyper för area- och volymvärden.

De är utformade med den befintliga parametertypen för avstånd som förebild.

![](images/entries/8324f615ac89f6d617619f34f6cc37ee2ae55a2a.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Uppdaterade algoritmer för vektorinformation
GDAL:s Processing-algoritm för vektorinformation har ändrats för att stödja fler kommandoradsparametrar. En ny algoritm, **Vektorinformation (JSON)**, använder alternativet [`-json`](https://gdal.org/programs/ogrinfo.html#cmdoption-ogrinfo-json) i ogrinfo för att skapa en JSON-fil med information om lagret eller datamängden.

![](images/entries/b890a9ff0af7e1ef313c620c48150f871f1177f0.webp)

Funktionen utvecklades av [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funktion: Lägg till bearbetningsverktyg bland favoriterna
Bearbetningsalgoritmer har fått funktionen ”Favoriter”, så att användaren kan fästa valda algoritmer i ett särskilt avsnitt högst upp i verktygslådan för enkel åtkomst.

![](images/entries/2108d8a4104ef9d50f44a72171274469bde1e429.webp)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Stöd för skapandealternativ i vissa inbyggda rasteralgoritmer för bearbetning
Fler alternativ för att skapa raster har lagts till i inbyggda bearbetningsalgoritmer för bättre kontroll över utdataformatet, exempelvis komprimeringsnivå och skapande av världsfil. Följande algoritmer berörs:
- Cellstatistik
- Konstant raster
- Exportera nät
- Fyll i nodata
- Fuzzifiera raster
- Linjetäthet
- Slumpmässigt raster
- DTM-filter (lutningsbaserat)
- Lika med frekvens
- Boolesk raster-OCH/ELLER
- Rasterstackposition
- Omklassificera
- Skala om
- Avrunda

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Stöd för dra och släpp för parametrar med flera lager
Det går att dra och släppa lager från QGIS datapanel eller filhanteraren till valfri panel för parametrar med flera lager. Det är praktiskt när många lager ska läggas till och det är enklare att välja dem utanför bearbetningsdialogrutan.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Program- och projektalternativ
### Funktion: Smart hantering av cachestorlek
QGIS hanterar nu sin nätverksdiskcache bättre genom att använda den smarta hantering av cachestorlek som moderna webbläsare använder.

Det gör att cachen kan ändra storlek dynamiskt utifrån ledigt lagringsutrymme på cachedisken. De flesta användare får därmed som standard en större cache och bättre nätverksprestanda. Belastningen på externa leverantörer och tjänster för XYZ-plattor begränsas också.

I den uppdaterade dialogrutan Alternativ kan användaren stänga av den smarta storleksanpassningen och välja en fast cachestorlek.

![](images/entries/80e1931b0152bfe035105520396a775b6f9bfbaf.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Lägg till val av vertikalt referenssystem i vektorlagrets egenskaper
Vektorlager kan nu ha separata inställningar för det vertikala referenssystemet.

När ett vertikalt referenssystem definieras för ett lager fungerar programmet på samma sätt som för projektinställningarna:
- Om lagret har ett 3D-referenssystem är väljaren inaktiverad och en förklarande text visas
- Om lagret har ett 2D-referenssystem kan användaren välja ett lämpligt vertikalt referenssystem

En förklarande text beskriver var i programmet inställningarna för det vertikala referenssystemet beaktas. Den varnar också för att insticksmoduler och andra verktyg kanske inte beaktar lagrets inställningar.

![](images/entries/54fd7f19dfda59d13b32525efe28d75af4f72adc.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Komponent för projektets färgläge
Komponenter för att hantera färglägen och färgprofiler på projektnivå har lagts till i projektegenskaperna.

När en ICC-profil läses in ser QGIS till att färgmodellen och färgrymden stämmer överens.

**Komponenten för ICC-profiler visas bara om QGIS har byggts med Qt 6.8.0 eller senare**

![](images/entries/c763da512666981c58d3fe8b5dbfa5982ff53d4b.webp)

Funktionen finansierades av Bordeaux Métropole

Funktionen utvecklades av [Julien Cabieces](https://github.com/troopa81)
## Profildiagram
### Funktion: Ändra höjdprofilens namn
På undermenyn Alternativ i panelen Höjdprofil finns nu alternativet ”Ändra profilnamn”, som gör det möjligt att ändra namnet på profilfönstret.

![](images/entries/81d350164ce88101c33692b9665063970ce72791.webp)

Funktionen utvecklades av [Simon](https://github.com/Simon-Lopez)
### Funktion: Låt vektorlagrens höjdprofiler beakta lagrets och kartans höjdsystem
Om kartan eller lagret har ett konfigurerat vertikalt referenssystem (3D-referenssystem) beaktas det i profildiagrammen.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Bläddraren
### Funktion: Läs in MVT-lager enbart från stilens webbadress
Om ett vektorplattelager skapas med en webbadress till en stil men utan datakälla hämtas stilen och datakällorna tas ut ur den.

Här är en demonstration med ett lager som har två källor: https://vectortiles.geo.admin.ch/styles/ch.swisstopo.lightbasemap.vt/style.json

https://github.com/user-attachments/assets/948db86c-e79f-40cd-9060-6bc84a31fc2a

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Lägg till duplicering för anslutningar i datapanelen
QGIS har nu åtgärden ”Duplicera anslutning” i snabbmenyn för anslutningar i webbläsaren. Det gör det enkelt att kopiera en anslutning till samma datakälla när bara några uppgifter skiljer sig åt, exempelvis en annan PostGIS-databas på samma server.

![](images/entries/44b28c871c4d86b6f2c52b326fea88b7e8c1c24e.webp)

Funktionen finansierades av [NaturalGIS](https://www.naturalgis.pt/)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Ändra snabbmenyåtgärderna ”Skapa databas” för GeoPackage
I tidigare QGIS-versioner skapade den här åtgärden en tom SpatiaLite-databas och lade till en ny anslutning i webbläsaren. När samma åtgärd användes för GeoPackage-filer skapades däremot en databas med ett lager.

Nya åtgärder för ”Skapa databas” och ”Skapa databas och lager” har lagts till för att göra alternativen för att skapa databaser tydligare och mer enhetliga.

![](images/entries/0473ab08a8dd2cae040855020d570535088c4268.webp)

Funktionen finansierades av [NaturalGIS](https://www.naturalgis.pt)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Lägg till anslutningar till molnlagringstjänster i datapanelen
QGIS har nu inbyggt stöd för att lagra och bläddra bland anslutningar till molnlagring i QGIS datapanel. Vektor- och rasterdatakällor som stöds av GDAL kan läsas in direkt från molnleverantörer. Alla GDAL VSI-hanterare för molntjänster stöds, bland annat S3, Azure och Google Drive.

Anslutningar kan också skapas, ändras, tas bort och exporteras till eller importeras från XML-filer.

![](images/entries/e6758adb24f9db8651516fc25ae8eac0670988bd.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: STAC-integrering
Den första delen av implementeringen av [QEP300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300) är klar. Användaren kan nu hantera STAC-kataloger och element direkt i QGIS via datapanelen.

En ny STAC-post i datapanelen gör det möjligt att ansluta till statiska kataloger och STAC API-ändpunkter.

STAC-objekt som innehåller molnoptimerade resurser (till exempel COG, COPC och EPT) kan läggas till som kartlager genom att dra och släppa dem.

I STAC-postens snabbmeny finns dialogrutan Hämta resurser, som gör det möjligt att spara objekt lokalt.

Alla egenskaper för kataloger, samlingar och objekt kan undersökas i dialogrutan Detaljer om STAC-objekt.

![](images/entries/c6899bc85d87fc36edba1bb71c4613e4b68a6cbe.gif)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Dataleverantörer
### Funktion: Stöd för polyedriska ytor och TIN
QGIS stöder nu de enkla objektgeometrierna `POLYHEDRALSURFACE` och `TIN` genom nya geometrityper för `QgsPolyhedralSurface` och `QgsTriangulatedSurface`:
- `QgsPolyhedralSurface` ärver från `QgsSurface`
- `QgsTriangulatedSurface` ärver från `QgsPolyhedralSurface` som ett specialfall som bara innehåller trianglar.

Funktionen gör tidigare nödlösningar överflödiga. TIN är nu en samling trianglar, och polyedriska ytor eller TIN behöver inte konverteras till multipolygoner när dessa datatyper importeras från PostGIS.

Funktionen finansierades av CEA/DAM, CP4SC och Oslandia

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## QGIS Server
### Funktion: Ange WFS-titel för lager
För att åtgärda [#55317](https://github.com/qgis/QGIS/issues/55317) har lagren fått den ytterligare servermetadataegenskapen WFS-titel. Den gör det möjligt att skilja mellan olika lagersamlingar som tillhandahålls via WFS i QGIS Server.

Funktionen utvecklades av [Jürgen Fischer](https://github.com/jef-n)
## Programmerbarhet
### Funktion: Undantag från QgsDistanceArea-metoder
Ett QgsCsException utlöses nu om fel uppstår i QgsDistanceArea-metoder, för att förhindra missvisande analysresultat och hantera hur fel fortplantas i programmet.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Konvertera QgsRasterLayer till NumPy-array
Som en del av [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227) har metoden `as_numpy` lagts till för `QgsRasterLayer`-objekt i PyQGIS. Den gör det enkelt att konvertera ett rasterlager till en NumPy-array för bättre integrering och analys av rasterdata med NumPy. Observera att NumPy är ett valfritt beroende som inte levereras med QGIS.

Funktionen utvecklades av [Till Frankenbach](https://github.com/merydian)
### Funktion: Konvertera QgsGeometry till Shapely och NumPy
Som en del av [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227) har objekten `QgsGeometry` i PyQGIS fått metoderna `as_numpy` och `as_shapely`. De gör det enkelt att konvertera en geometri till en eller flera NumPy-arrayer eller Shapely-objekt för bättre integrering. Observera att biblioteken är valfria beroenden som inte levereras med QGIS.

Funktionen utvecklades av [Till Frankenbach](https://github.com/merydian)
## Viktiga rättelser
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Export av GeoPackage till File Geodatabase ger fältet fid typen real, vilket gör att efterföljande vektorkonverteringar misslyckas | [#58690](https://github.com/qgis/QGIS/issues/58690) | [PR #58705](https://github.com/qgis/QGIS/pull/58705) | Ej tillämpligt |
| I QGIS 3.38.2 tas även alla fält i de återstående attributen bort när ett attribut tas bort från en GDB-fil | [#58669](https://github.com/qgis/QGIS/issues/58669) | [PR #58733](https://github.com/qgis/QGIS/pull/58733) | [PR #58769](https://github.com/qgis/QGIS/pull/58769) |
| test_provider_ogr.py: ändra inte testets källdata, så att 'git status' förblir rent | Ej rapporterat | [PR #58734](https://github.com/qgis/QGIS/pull/58734) | Ej tillämpligt |
| GeoJSON: ändringar sparas inte | [#58261](https://github.com/qgis/QGIS/issues/58261) | [GDAL PR 10794](https://github.com/OSGeo/gdal/pull/10794) | Ej tillämpligt |
| GeoJSON: ändringar sparas inte | [#58261](https://github.com/qgis/QGIS/issues/58261) | [PR #58740](https://github.com/qgis/QGIS/pull/58740) | Ej tillämpligt |
| I QGIS 3.34.4 ger det felet ”Lagret är inte tillgängligt!” när ett tillfälligt vektorlager sparas som GeoJSON med radavgränsning | [#58760](https://github.com/qgis/QGIS/issues/58760) | [PR #58768](https://github.com/qgis/QGIS/pull/58768) | [PR #58771](https://github.com/qgis/QGIS/pull/58771) |
| En Parquet-fil som exporterats från QGIS får programmet att krascha när filen läses in i ett projekt | [#58086](https://github.com/qgis/QGIS/issues/58086) | [GDAL PR 10815](https://github.com/OSGeo/gdal/pull/10815) | Ej tillämpligt |
| I QGIS 3.34.4 och 3.38.3 går det inte att ta bort polygonobjekt från ett vektorlager som sparats som KML | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10840](https://github.com/OSGeo/gdal/pull/10840) | Ej tillämpligt |
| Användaranteckningar för lager är bara tillgängliga för QgsVectorLayer när ett projekt läses in med flaggan QgsProject.FlagDontResolveLayers | [#58818](https://github.com/qgis/QGIS/issues/58818) | [PR #58835](https://github.com/qgis/QGIS/pull/58835) | Ej tillämpligt |
| QgsJsonExporter: lagerfält med ValueMap | [#58861](https://github.com/qgis/QGIS/issues/58861) | [PR #58864](https://github.com/qgis/QGIS/pull/58864) | Ej tillämpligt |
| Export av raster till geospatial PDF fungerar INTE | [#58891](https://github.com/qgis/QGIS/issues/58891) | [PR #58895](https://github.com/qgis/QGIS/pull/58895) | [PR #58903](https://github.com/qgis/QGIS/pull/58903) |
| QGIS känner inte igen referenssystemet ”EPSG:3301 - Estonian Coordinate System of 1997” i MapInfo-formaten MID/MIF och TAB | [#58283](https://github.com/qgis/QGIS/issues/58283) | [GDAL PR 10920](https://github.com/OSGeo/gdal/pull/10920) | Ej tillämpligt |
| Använd inte ordet som inte får användas | Inte rapporterat (annat än via fientliga kanaler) | [PR #59017](https://github.com/qgis/QGIS/pull/59017) | Ej tillämpligt |
| I QGIS 3.34.4 och 3.38.3 går det inte att ta bort polygonobjekt från ett vektorlager som sparats som KML | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10991](https://github.com/OSGeo/gdal/pull/10991) | Ej tillämpligt |
| [BUGFIX] [PostgreSQL] Hantera typen 'name' korrekt | Ej rapporterat | [PR #59147](https://github.com/qgis/QGIS/pull/59147) | Återstår |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Alessandro Pasotti (itOpen / qcooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| QGIS Servers filter fungerar inte som väntat för skärningsfilter | [#58220](https://github.com/qgis/QGIS/issues/58220) | Kan inte återskapa felet |  |
| [Layout] Atlaslagrets attribut saknas i gruppen ”Fält och värden” i uttrycksbyggaren för fasta tabellobjekt | [#58774](https://github.com/qgis/QGIS/issues/58774) | [PR #58778](https://github.com/qgis/QGIS/pull/58778) | Nej |
| Det går inte att avbryta eller ångra rensningen av standardvärdesuttrycket | [#58767](https://github.com/qgis/QGIS/issues/58767) | [PR #58787](https://github.com/qgis/QGIS/pull/58787) | Nej |
| PostgreSQL-autentiseringen återgår till grundläggande autentisering om ett lager öppnas med ”Kör SQL” från QGIS datapanel | [#58784](https://github.com/qgis/QGIS/issues/58784) | Kan inte återskapa felet |  |
| QGIS Server: fast bredd på 200 px för teckenförklaringar till kaskadkopplade WMS-lager | [#57422](https://github.com/qgis/QGIS/issues/57422) | [PR #58790](https://github.com/qgis/QGIS/pull/58790) | Nej |
| Slumpmässiga punkter i polygoner fungerar oväntat | [#58737](https://github.com/qgis/QGIS/issues/58737) | [PR #58815](https://github.com/qgis/QGIS/pull/58815) | Nej |
| När ett beräknat eller virtuellt fält refererar till likadant namngivna fält i andra lager returneras fel värde | [#49469](https://github.com/qgis/QGIS/issues/49469) | [PR #58819](https://github.com/qgis/QGIS/pull/58819) | Återstår |
| QGIS kan inte söka efter PostGIS utanför schemat public | [#58577](https://github.com/qgis/QGIS/issues/58577) | Inget fel (stängt av rapportören) |  |
| Avancerad digitalisering använder meter i stället för fot när fot är inställt som standardenhet | [#58620](https://github.com/qgis/QGIS/issues/58620) | [PR #58844](https://github.com/qgis/QGIS/pull/58844) | I kö |
| Funktionen ”lower” fungerar inte med diakritiska tecken i lagerfiltret | [#58893](https://github.com/qgis/QGIS/issues/58893) | Kan inte återskapa felet |  |
| Om man tar bort uttrycket i Standardvärde och klickar på ett annat fält i formulärhanteraren kraschar programmet | [#58887](https://github.com/qgis/QGIS/issues/58887) | [PR #58911](https://github.com/qgis/QGIS/pull/58911) | Ej tillämpligt |
| Om ”Alla övriga värden” tas bort fungerar inte längre den kategoriserade symboliken | [#58875](https://github.com/qgis/QGIS/issues/58875) | [PR #58916](https://github.com/qgis/QGIS/pull/58916) | I kö |
| SLD, Server – Service=WMS&Request=GetStyles: LabelPlacement/Displacement fungerar inte | [#58862](https://github.com/qgis/QGIS/issues/58862) | [PR #58945](https://github.com/qgis/QGIS/pull/58945) | I kö |
| När en tabell skapas i MSSQL sätts längden på varchar- och nvarchar-kolumner till 1 oavsett vad som anges i gränssnittet | [#58809](https://github.com/qgis/QGIS/issues/58809) | [PR #58955](https://github.com/qgis/QGIS/pull/58955) | I kö |
| Ett oönskat unikhetsvillkor läggs till vid export till GeoPackage om standardstilen anger ett villkor om att null inte tillåts | [#58431](https://github.com/qgis/QGIS/issues/58431) | [PR #58986](https://github.com/qgis/QGIS/pull/58986) | Riskabelt? |
| Georefereraren använder inte de lokala formateringsinställningarna i GCP-tabellen | [#58765](https://github.com/qgis/QGIS/issues/58765) | [PR #59025](https://github.com/qgis/QGIS/pull/59025) | I kö |
| Grundläggande redigering med ”Automatiska transaktionsgrupper” ger ett kritiskt fel | [#58845](https://github.com/qgis/QGIS/issues/58845) | [PR #59076](https://github.com/qgis/QGIS/pull/59076) | I kö |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Upprepade krascher vid användning av verktyget Omforma objekt | [#57225](https://github.com/qgis/QGIS/issues/57225) | [PR #58779](https://github.com/qgis/QGIS/pull/58779) | [PR #58792](https://github.com/qgis/QGIS/pull/58792) |
| pyqt5_to_pyqt6.py misslyckas vid oändlig rekursion | [#58659](https://github.com/qgis/QGIS/issues/58659) | [PR #58785](https://github.com/qgis/QGIS/pull/58785) | Nej |
| En teckenförklaring som är förankrad nedtill till vänster eller höger i kartatlasen placeras fel i PDF-filen | [#37566](https://github.com/qgis/QGIS/issues/37566) (Regression) | [PR #58798](https://github.com/qgis/QGIS/pull/58798) | [PR #58920](https://github.com/qgis/QGIS/pull/58920) |
| Upprepade anrop till waitForFinished för en uppgift kan orsaka ett dödläge | Ej rapporterat | [PR #58799](https://github.com/qgis/QGIS/pull/58799) | Nej |
| Kompilering med Qt 6 i Debian sid misslyckas när SIP-bindningarna för Python byggs | [#57760](https://github.com/qgis/QGIS/issues/57760) | Fungerar nu med uppdaterad Debian |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Rätta återgivningen av riktningssymboler för linjer i etiketter och städa upp koden för etikettåtergivning | [#59107](https://github.com/qgis/QGIS/issues/59107) | [PR #59114](https://github.com/qgis/QGIS/pull/59114) | Ej tillämpligt |
| [gps] Tillåt avsändar-ID:n som inte börjar med 'G' | Rapporterat privat | [PR #59124](https://github.com/qgis/QGIS/pull/59124) | Ej tillämpligt |
| Rätta osäker användning av QgsProject::instance från vektorlagerklasser | Ej rapporterat | [PR #59118](https://github.com/qgis/QGIS/pull/59118) | För riskabelt |
| Uteslut endast exakta matchningar när tester utesluts | Ej rapporterat | [PR #59116](https://github.com/qgis/QGIS/pull/59116) | Ej tillämpligt |
| Visa en varning om layoutens skalstocksinställningar är ogiltiga | Ej rapporterat | [PR #59088](https://github.com/qgis/QGIS/pull/59088) | Ej tillämpligt |
| Många rättningar av cppcheck-varningar så att CI fungerar igen | Markera alla booleska operatorer som explicita och gör tillhörande rättningar | [PR #59086](https://github.com/qgis/QGIS/pull/59086) | Ej tillämpligt |
| Rätta slumpmässiga krascher | [#36125](https://github.com/qgis/QGIS/issues/36125) | [PR #59080](https://github.com/qgis/QGIS/pull/59080) | [PR #59087](https://github.com/qgis/QGIS/pull/59087) |
| Optimera återgivningen av rutnätsdekorationer | Rapporterat privat | [PR #59044](https://github.com/qgis/QGIS/pull/59044) | Ej tillämpligt |
| Optimera textåtergivningen i ett vanligt fall | Rapporterat privat | [PR #59037](https://github.com/qgis/QGIS/pull/59037) | Ej tillämpligt |
| Åsidosätt inte markören i kartverktyget för att fästa etiketter | [#59016](https://github.com/qgis/QGIS/issues/59016) | [PR #59033](https://github.com/qgis/QGIS/pull/59033) | [PR #59035](https://github.com/qgis/QGIS/pull/59035) |
| Rätta låsning vid sökning i uttryck med reguljära uttryck | [#59002](https://github.com/qgis/QGIS/issues/59002) | [PR #59019](https://github.com/qgis/QGIS/pull/59019) | Ej tillämpligt |
| Rätta felaktiga resultat från aggregeringsfunktionen | [#58221](https://github.com/qgis/QGIS/issues/58221) | [PR #59000](https://github.com/qgis/QGIS/pull/59000) | [PR #59085](https://github.com/qgis/QGIS/pull/59085) |
| Rätta långsam prestanda vid filtrering av layouttabeller med atlasens geometrifilter för punkter | [#58274](https://github.com/qgis/QGIS/issues/58274) | [PR #58999](https://github.com/qgis/QGIS/pull/58999) | [PR #59030](https://github.com/qgis/QGIS/pull/59030) |
| Visa begripliga varningar när QGIS byggts utan WebKit och layouter med HTML-objekt öppnas | [#58975](https://github.com/qgis/QGIS/issues/58975) | [PR #58997](https://github.com/qgis/QGIS/pull/58997) | Ej tillämpligt |
| Rätta åtgärderna för att redigera, kopiera och klistra in symboler för lager med inverterad polygonåtergivare | [#55426](https://github.com/qgis/QGIS/issues/55426) | [PR #58967](https://github.com/qgis/QGIS/pull/58967) | [PR #59034](https://github.com/qgis/QGIS/pull/59034) |
| Ett annat blandningsläge än standardläget bör tvinga fram rasteråtergivning av lagret | [#55629](https://github.com/qgis/QGIS/issues/55629) | [PR #58966](https://github.com/qgis/QGIS/pull/58966) | [PR #59036](https://github.com/qgis/QGIS/pull/59036) |
| Återge huvudanteckningslagret endast i huvudkartvyn eller dockade kartvyer | [#58766](https://github.com/qgis/QGIS/issues/58766) | [PR #58964](https://github.com/qgis/QGIS/pull/58964) | Ej tillämpligt |
| Skapa en ny primärnyckel när ett lager görs permanent om lageregenskapen är inställd | [#58942](https://github.com/qgis/QGIS/issues/58942) | [PR #58954](https://github.com/qgis/QGIS/pull/58954) | Ej tillämpligt |
| QgsMapLayer::setDataSource kräver inte lagernamn eller dataleverantör | Ej rapporterat | [PR #58953](https://github.com/qgis/QGIS/pull/58953) | Ej tillämpligt |
| Rätta inkompatibilitet mellan radbrytning och HTML-textformatering | Ej rapporterat | [PR #58952](https://github.com/qgis/QGIS/pull/58952) | Ej tillämpligt |
| Rätta användning av anpassade objektvärden från QGIS-uttryck i virtuella lager | [#58644](https://github.com/qgis/QGIS/issues/58644) | [PR #58939](https://github.com/qgis/QGIS/pull/58939) | Ej tillämpligt |
| [processing] Rätta översättningen av texter för förfluten tid | [#58635](https://github.com/qgis/QGIS/issues/58635) | [PR #58928](https://github.com/qgis/QGIS/pull/58928) | Ej tillämpligt |
| Rätta dödläge vid export av atlas med teckenförklaring via PyQGIS | [#58496](https://github.com/qgis/QGIS/issues/58496) | [PR #58927](https://github.com/qgis/QGIS/pull/58927) | [PR #58969](https://github.com/qgis/QGIS/pull/58969) |
| Rätta beskuren återgivning när en geometrigeneratorsymbol används i layoutobjekt | [#58909](https://github.com/qgis/QGIS/issues/58909) | [PR #58926](https://github.com/qgis/QGIS/pull/58926) | Ej tillämpligt |
| Visa en varning i algoritmhjälpen vid kända problem eller säkerhetsrisker | Rapporterat privat | [PR #58925](https://github.com/qgis/QGIS/pull/58925) | Ej tillämpligt |
| [processing] Ändra formatet för att spara parametrar för batchbearbetning | Rapporterat privat | [PR #58923](https://github.com/qgis/QGIS/pull/58923) | Ej tillämpligt |
| Rätta felet att kartvyns variabler saknas i vissa uttrycksredigerare | Ej rapporterat | [PR #58907](https://github.com/qgis/QGIS/pull/58907) | [PR #58934](https://github.com/qgis/QGIS/pull/58934) |
| Återställ inte skadade storleks- eller positionsvärden när layoutobjekt återställs | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58906](https://github.com/qgis/QGIS/pull/58906) | [PR #59103](https://github.com/qgis/QGIS/pull/59103) |
| Lägg till val av beräkningsmetod för kartskalan i layoutens skalstockar | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58904](https://github.com/qgis/QGIS/pull/58904) | Ej tillämpligt |
| Undvik att layoutens skalstock får extremt stor bredd i ovanliga fall | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58794](https://github.com/qgis/QGIS/pull/58794) | Ej tillämpligt |
| Metoder i QgsDistanceArea bör utlösa QgsCsException när fel uppstår | Ej rapporterat | [PR #58795](https://github.com/qgis/QGIS/pull/58795) | Ej tillämpligt |
| Tillämpa inte steglängdslogiken för återställning till noll i numeriska inmatningsrutor utan särskild värdetext | Ej rapporterat | [PR #58836](https://github.com/qgis/QGIS/pull/58836) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Felrättningar av Loïc Bartoletti (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problem med koordinatprecision för skärningspunkter mellan två cirklar | [#59039](https://github.com/qgis/QGIS/issues/59039) | [PR #59155](https://github.com/qgis/QGIS/pull/59155) | Ej tillämpligt |
| Verktyget Dela i avancerad digitalisering nollställer M-värden i en PolyLineZ-shapefil | [#49971](https://github.com/qgis/QGIS/issues/49971) | Åtgärdas inte (GEOS-problem med M) |  |
| QGIS-verktyg delar krökta polygoner | [#57021](https://github.com/qgis/QGIS/issues/57021) | Åtgärdas inte (GEOS-problem med stöd för kurvor) |  |
| Felaktig riktning eller ordning för polygoners noder i minneslager | [#58333](https://github.com/qgis/QGIS/issues/58333) | [PR #59156](https://github.com/qgis/QGIS/pull/59156) | För riskabelt? |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Stefanos Natsis (LutraConsulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ändrad lagerordning uppdaterar inte 3D-vyn | [#51291](https://github.com/qgis/QGIS/issues/51291) | [PR #59026](https://github.com/qgis/QGIS/pull/59026) | [PR #59187](https://github.com/qgis/QGIS/pull/59187) |
| Oönskade brytpunkter vid spårning | [#52935](https://github.com/qgis/QGIS/issues/52935) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | Ej tillämpligt |
| Extra noder skapas i alla lager vid spårning | [#59041](https://github.com/qgis/QGIS/issues/59041) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | Ej tillämpligt |
| QGIS tappar extra bytefält från LAZ (char och unsigned char) | [#56945](https://github.com/qgis/QGIS/issues/56945) | [PR #59160](https://github.com/qgis/QGIS/pull/59160) | Ej tillämpligt |
| 3D-vy – helt plana MultiPolygonZ-geometrier visar inte färg korrekt | [#52832](https://github.com/qgis/QGIS/issues/52832) | väntar |  |
| Verktyget Bygg virtuellt punktmoln (VPC) misslyckas när fler än 250 filer eller en mapp med många filer läggs till | [#58894](https://github.com/qgis/QGIS/issues/58894) | [PR #59200](https://github.com/qgis/QGIS/pull/59200) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Rätta användning av QgsReferencedGeometry i uttryck | Ej rapporterat | [PR #59180](https://github.com/qgis/QGIS/pull/59180) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Mathieu Pellerin (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Avkortning av långa WKT-strängar för geometriparametrar vid användning av geometrikomponenten | Ej rapporterat | [PR #59209](https://github.com/qgis/QGIS/pull/59209) | Ej tillämpligt |
| Installationen av teckensnittet Open Sans misslyckades | [#58988](https://github.com/qgis/QGIS/issues/58988) | [PR #59142](https://github.com/qgis/QGIS/pull/59142) | [PR #59152](https://github.com/qgis/QGIS/pull/59152) |
| Utskriftslayout: Med en roterad karta låser aktivering av Styrs av atlas (atlasScalingMode = Auto som standard) layouthanteraren och skadar projektfilen | [#58245](https://github.com/qgis/QGIS/issues/58245) | [PR #58749](https://github.com/qgis/QGIS/pull/58749) | Ej tillämpligt |
| Ytterligare NoData-värde sparas fel i rasterlagrets egenskaper | [#58293](https://github.com/qgis/QGIS/issues/58293) | [PR #58748](https://github.com/qgis/QGIS/pull/58748) | [PR #58751](https://github.com/qgis/QGIS/pull/58751) |
| Kopiera inte en geometrikolumn från lager utan geometri | [#58725](https://github.com/qgis/QGIS/issues/58725) | [PR #58746](https://github.com/qgis/QGIS/pull/58746) | [PR #58752](https://github.com/qgis/QGIS/pull/58752) |
| Attributtabell: krasch och konstigt beteende när ett fält saknar namn | [#58738](https://github.com/qgis/QGIS/issues/58738) | [PR #58745](https://github.com/qgis/QGIS/pull/58745) | [PR #58757](https://github.com/qgis/QGIS/pull/58757) |
| Felaktig formatering av rullningslister i dialogrutan för insticksmodulhantering | Ej rapporterat | [PR #58713](https://github.com/qgis/QGIS/pull/58713) | [PR #58721](https://github.com/qgis/QGIS/pull/58721) |
| Inställningarna för ”Uppdatera lager med intervall” sparas inte i QML | [#58656](https://github.com/qgis/QGIS/issues/58656) | [PR #58686](https://github.com/qgis/QGIS/pull/58686) | [PR #58714](https://github.com/qgis/QGIS/pull/58714) |
| Knappen ”Lägg till post” svarar inte vid redigering av lager utan geometri | [#55092](https://github.com/qgis/QGIS/issues/55092) | [PR #58680](https://github.com/qgis/QGIS/pull/58680) | [PR #58710](https://github.com/qgis/QGIS/pull/58710) |
| -- | [PR \#58747](https://github.com/qgis/QGIS/pull/58747) | -- | -- |
| Algoritmer med en parameter för utdatakatalog kan inte köras om katalogen anges som ”Spara i tillfällig mapp” | [#58345](https://github.com/qgis/QGIS/issues/58345) | [PR #58619](https://github.com/qgis/QGIS/pull/58619) | [PR #58626](https://github.com/qgis/QGIS/pull/58626) |
| Texten i meddelanderutan ”Installationen av teckensnittet misslyckades” är svårläst i temat Night Mapping | [#57290](https://github.com/qgis/QGIS/issues/57290) | [PR #58618](https://github.com/qgis/QGIS/pull/58618) | [PR #58628](https://github.com/qgis/QGIS/pull/58628) |
| Insticksmodulhanteraren ser dålig ut med mörka teman | Ej rapporterat | [PR #58606](https://github.com/qgis/QGIS/pull/58606) |  |
| Dekorationerna är för små när bilder från tidskontrollen exporteras på Mac | [#58469](https://github.com/qgis/QGIS/issues/58469) | [PR #58605](https://github.com/qgis/QGIS/pull/58605) | [PR #58613](https://github.com/qgis/QGIS/pull/58613) |
| Ett lager med datadefinierad symbolik visas inte när QGIS öppnas | [#58508](https://github.com/qgis/QGIS/issues/58508) | [PR #58603](https://github.com/qgis/QGIS/pull/58603) | [PR #58615](https://github.com/qgis/QGIS/pull/58615) |
| QGIS (3.38.1) kraschar när lageretiketter visas. QGIS avslutades av signal 11. | [#58570](https://github.com/qgis/QGIS/issues/58570) | [PR #58602](https://github.com/qgis/QGIS/pull/58602) | Ej tillämpligt |
| Rätta återgivningen av förhandsvisningen av XYZ-lager med känd platt-DPI i layoutens kartobjekt | Ej rapporterat | [PR #58543](https://github.com/qgis/QGIS/pull/58543) | [PR #58566](https://github.com/qgis/QGIS/pull/58566) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Mathieu Pellerin (OPENGIS)](https://www.opengis.ch/)
### Funktion: Felrättningar av Jean Felder (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Gummibandslinjer och diagramdata finns kvar när profilverktyget rensas | [#50766](https://github.com/qgis/QGIS/issues/50766) | [PR #59181](https://github.com/qgis/QGIS/pull/59181) | Ej tillämpligt |
| Rätta problemet med att lodräta linjer inte syns i höjdprofilverktyget | Ej rapporterat | [PR #58959](https://github.com/qgis/QGIS/pull/58959) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jean Felder (Oslandia)](https://oslandia.com/)
### Funktion: Felrättningar av Germán Carrillo (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för återportering till 3.34 (GitHub) |
| --- | --- | --- | --- |
| Inkonsistent skalberoende synlighet vid skalintervallens gränser (symbolik, etikettering, diagram) | [#58150](https://github.com/qgis/QGIS/issues/58150) <br> [#42443](https://github.com/qgis/QGIS/issues/42443) | [PR #58968](https://github.com/qgis/QGIS/pull/58968) <br> [PR #59022](https://github.com/qgis/QGIS/pull/59022) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
