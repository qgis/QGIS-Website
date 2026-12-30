---
HasBanner: false
draft: false
releaseDate: '2014-10-31'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.6
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.6{#changelog26 }
Utgivningsdatum: 2014-10-31

Ändringslogg för nästa utgåva av QGIS 2.6.0. Vi har lagt till många funktioner, justeringar och förbättringar som ger det populära fria GIS-programmet för datorer ännu fler möjligheter.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ned tid och arbete, eller finansierar andras arbete.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Till sist vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
- **Guldsponsor: Asia Air Survey, Japan** <http://www.asiaairsurvey.com/>
- Silversponsor: [Sourcepole AG, Schweiz](http://www.sourcepole.com/)
- Silversponsor: [Förbundslandet Vorarlberg, Österrike](http://www.vorarlberg.at/)
- Bronssponsor: [Lutra Consulting, Storbritannien](http://www.lutraconsulting.co.uk/)
- Bronssponsor: [www.molitec.it, Italien](http://www.molitec.it/)
- Bronssponsor: [www.argusoft.de, Tyskland](http://www.argusoft.de)
- Bronssponsor: [www.openrunner.com, Frankrike](http://www.openrunner.com)
- Bronssponsor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Tyskland](http://www.eschenlaub.de/)

En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell projektsponsor kan du läsa mer på vår [sponsringssida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsringen hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning.

Om du tycker om att använda QGIS får du gärna stödja projektet med ett [ekonomiskt bidrag](https://qgis.org/en/site/getinvolved/donations.html) eller genom att bidra med [tid och kunskap](https://qgis.org/en/site/getinvolved/index.html)! Vi vill också uppmuntra dig att stödja en utvecklares [särskilda insamling](http://blog.vitu.ch/10102014-1046/crowdfunding-initiative-automated-testing) för en fungerande testsvit för QGIS. Det skulle förbättra kvalitetssäkringen och hjälpa oss att leverera så bra utgåvor som möjligt.

QGIS är fri programvara och du är inte skyldig att betala något för att använda den. Vi vill uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle blir bättre när människor får verktyg för att fatta geografiskt grundade beslut.

{{<table-of-contents >}}
## Allmänt
### Funktion: Projektfilens namn i egenskaperna
Du kan nu se hela sökvägen till QGIS-projektfilen i dialogrutan för projektegenskaper.

![](images/entries/8662dc4a69298f603dd9038d1199ab16fd25f786.webp)
### Funktion: Ta bort sista punkten vid mätning med Delete eller Backspace
När du mäter areor och avstånd kan du nu ta bort oönskade hörn från mätlinjen med Delete eller Backspace.

![](images/entries/ed471908937cb068e2f004e7b3311f2bdf307042.webp)
### Funktion: Markera relaterat objekt på kartytan från relationsreferenskomponenten
### Redigeringskomponenter
Vi har förbättrat redigeringskomponenterna på flera sätt:
- ny redigeringskomponent för datum/tid som kan ange null-datum
- filtrerat textfält
- korrekt hantering av NULL-värden i redigeringskomponenter
- Fotokomponenten bevarar NULL-värden
- Webbkomponenten bevarar NULL-värden
- Attributtabellen kan skilja mellan 0 och NULL
- Lägg till stöd för suffix i intervallkomponenten

![](images/entries/78fd27b2cf736f37bdf97694a5018f29c609c6cb.webp)
### Funktion: Använd vid behov bara en delmängd av fälten från det kopplade lagret
Du kan nu använda en delmängd av de relaterade fälten när du skapar en vektorkoppling.

![](images/entries/14023cf2ee768960d9c4a43da6e2a1624d10b3c3.webp)
### Funktion: Uttrycksfält (virtuella fält)
Ibland behövs ett beräknat attribut som alltid är aktuellt och återspeglar objektets nuvarande egenskaper. Nu kan du lägga till virtuella fält i tabellen som bygger på ett uttryck.

![](images/entries/5fe53ad54b8d0cf8b7a22b90e733a421bb929506.webp)
### Funktion: Åtgärder kan nu ha en tillhörande ikon
När du skapar en egen åtgärd för ett vektorlager kan du nu också ange en ikon för åtgärden.

![](images/entries/e7bd5b306e3a72cc111a81f86a053b42679aa2f8.webp)
### Funktion: Ytterligare uttryckstyper och alternativ
- Tillåt `+` för sammanfogning av strängar.
- Nytt nyckelord: `attribute( feature, attribute_name )` – hämtar det angivna attributet från ett objekt.
- Nytt nyckelord: `$currentfeature` – returnerar det aktuella objektet.
- Nytt nyckelord: `$atlasfeature` – returnerar atlasobjektet.
- Nytt nyckelord: `getFeature` – hämtar ett matchande objekt från ett lager.

![](images/entries/e2e079bec87be65ccc97055251fc2544be91aaab.webp)
### Funktion: Klasser i graderade och kategoriserade renderare kan aktiveras eller inaktiveras
Du kan nu inaktivera vissa klasser i graderade och kategoriserade renderare utan att ta bort dem.

![](images/entries/84d11c6d978775d92f6a1902092795735d1f32b3.webp)
### Funktion: Förbättrad teckenförklaring
Den andra fasen av omarbetningen av teckenförklaringen och lagerlistan är klar. Den omfattar:
- Rensning av gränssnittet för utvecklare
- Synlighetsgrupper för kartlager i lagerträdet. Den nya knappen i verktygsfältet växlar snabbt mellan grupper av lager som ska visas.
- Möjlighet att hantera lagergrupper från verktygsfältet för teckenförklaringen
- Det nya legendfiltret i legendens verktygsfält tar bort legendposter för klasser som inte finns i den aktuella kartutbredningen. Det är en stor förbättring eftersom kartans teckenförklaring då inte innehåller poster för objekt som inte syns på kartan. Funktionen finns i huvudkartans legend och i kartutläggaren samt för WMS-lager.
- Teckenförklaringar för regelbaserade renderare kan nu visas som ett pseudoträd

![](images/entries/363048a7d08ac76d35463abbef514c65031922e7.webp)
## Dataleverantörer
### Funktion: Förbättrad DXF-export
- trädvy och attributval för lagertilldelning i dialogrutan
- stöd för fyllda polygoner/HATCH
- återge text som MTEXT i stället för TEXT, inklusive teckensnitt, lutning och vikt
- stöd för RGB-färger när en exakt färgmatchning saknas
- använd AutoCAD 2000 DXF (R15) i stället för R12
- ta bort testmetoder för R18

![](images/entries/4f615505e3fd6ec0b619278e42ecc5a3e79ac827.webp)
## Kartkomposition
### Funktion: Styr vilka objekt i utskriftskomponeringen som döljs vid utskrift och export
Vi har lagt till en kryssruta och en datadefinierad knapp för att styra om ett objekt ska undantas från export och utskrift. Om rutan är avmarkerad visas objektet inte i resultatet.

![](images/entries/f334447d13ee49a6c4c5cb4322e3f12824643416.webp)
### Funktion: Styr sidutskrift för tomma ramar i kartkomponeringen
För tabell- och HTML-ramar styr en kryssruta nu om sidan ska exporteras när ramen är tom.

![](images/entries/1500ba6abdf5b314c760ebfc63e460731dcc5110.webp)
### Funktion: Objektträdspanel
Objektträdspanelen i kartkomponeringen låter dig markera objekt, dölja och visa dem, växla låsstatus samt dubbelklicka för att redigera objektets id.

![](images/entries/52b70bdf87d21a13c00798458bab6347dddd7910.webp)
### Funktion: Bättre kontroll över utseendet på pil- och linjeobjekt
- Linjer kan formges i dialogrutan för linjesymboler
- Pilhuvudenas fyllnads- och konturfärger kan anges av användaren
- Pilhuvudenas konturbredd kan anges av användaren

![](images/entries/49757b3cc09839edb8af38f1cb1317458f279110.webp)
### Funktion: Datadefinierad styrning av objekt i kartkomponeringen
Många egenskaper för objekten kan nu styras genom databindning. De omfattar:
- Genomskinlighet och blandningsläge.
- Objektrotation.
- Kartskala, utbredning och rotation.
- Marginal för atlasobjektet.
- Objektstorlek och position.
- Sidstorlek, orientering och antal sidor.

![](images/entries/9f321489cd9c90eb4d66e577680fc5467756e58e.webp)
### Funktion: Bilder i kartkomponeringen kan anges som externa URL:er
Bildobjekt i kartlayouten stöder nu externa webbadresser som bildkälla. Källan kan också anges med ett datadefinierat värde.

![](images/entries/05cd7008c231df3b3af874753b840669a605cb0f.webp)
### Funktion: Förbättrade tabeller i kartkomponeringen
- Du kan nu ange textfärger för tabellrubriker och tabellinnehåll.
- Tabeller kan nu delas över flera ramar så att innehållet fördelas över kolumner eller olika sidor.
- Alternativ för att visa rubriker i första ramen, alla ramar eller inga ramar
- Tillåt manuell styrning av kolumnbredder.
- Nya alternativ för tabellkälla, inklusive aktuellt atlasobjekt och underordnade objekt från en relation.
- För tomma tabeller kan du dölja hela tabellen, visa tomma celler eller visa ett angivet meddelande i tabellen.
- Kryssruta för att filtrera tabellobjekt till dem som skär det aktuella atlasobjektet
- Kryssruta för att ta bort dubblettrader från tabellen

Tabeller i befintliga projekt uppdateras inte automatiskt till det nya formatet med stöd för funktionerna. Du måste lägga till tabellerna på nytt i kartkomponeringen.

![](images/entries/9ccb75b2110daf0c95a3fba31ac18144c1345f0e.webp)
### Funktion: Förbättringar av kartkomponeringen
Kartkomponeringen, som används för tryckbara kartkompositioner, har förbättrats på flera sätt i QGIS 2.6.
- Du kan nu ändra den sekundära fyllnadsfärgen för skalstockar
- Om du håller ned skift när du ritar linjer eller pilar begränsas ritningen till vågrätt, lodrätt eller 45 graders vinkel
- Skift begränsar nya övriga objekt till kvadrater när du ritar dem. Med Alt ritas objektet från mitten
- Högerklick låser och låser inte längre upp objekt. Det hanteras nu i den nya objektpanelen. Låsta objekt kan inte längre markeras på kartkomponeringens rityta.
- Om du håller ned Alt medan du trycker på piltangenterna flyttas objekten en pixel
- Det gamla alternativet för att läsa in från mall ersätts av åtgärden Lägg till objekt från mall, som bevarar befintliga objekt

![](images/entries/a7267ed637121bc9be70c5fa0afd2a63f9790bc7.webp)
### Funktion: Förbättrad fästning av objekt
Trösklarna för fästning anges nu i pixlar, vilket ger finare rörelser och storleksändringar när du zoomar in på kompositionen. Objekt inom en grupp fäster inte längre mot varandra.

![](images/entries/8e43479380c28942345f3d9500dd956bd13f43e8.webp)
### Funktion: Flera översikter för ett kartobjekt
Ibland behövs flera översiktsramar för en kartvy, till exempel för att visa var kartan ligger lokalt, regionalt och globalt. Från QGIS 2.6 kan du göra detta genom att ge valfritt antal kartor rollen \"översikt\" i layouten.

![](images/entries/88b55cc5f5e7cfb62486fe3b4867b7133ae66953.webp)
### Funktion: Förbättrade HTML-objekt
Flera användbara alternativ har lagts till för HTML-objekt i kartkomponeringen:
- Alternativ för att ange HTML-källkoden manuellt
- QGIS-uttryck i HTML-källkoden kan utvärderas innan HTML-innehållet renderas
- Datadefinierad webbadress för HTML-källkoden
- Gör det möjligt att skapa en egen stilmall som åsidosätter HTML-stilar

![](images/entries/7ed388f0c775b738648b2bd6eb6be0a75fa5816a.webp)
### Funktion: Förbättringar av kartnät i layouten
- Du kan nu ha flera rutnät med olika egenskaper.
- Du kan blanda omprojicerade rutnät med latitud- och longitudrutnät.
- Du kan använda QGIS vanliga linjesymbologi för rutnätet.
- Det finns en ny rutnätsstil som bara visar ramen och annotationerna. När du väljer den ritas endast ramen och annotationerna, utan rutnätslinjer eller andra markeringar över kartan.
- Det finns nu alternativ för att styra på vilken sida av ett kartobjekt ramen ritas.
- Det finns nya stilar för ramens skalstreck, med inre skalstreck, yttre skalstreck eller båda.
- Rutnätsannotationerna har förbättrats, bland annat med många nya format.
- Rutnätsannotationerna använder nu de typografiskt korrekta tecknen för prim och dubbelprim.

![](images/entries/eeb61d7da3d3f95283b1bb47545cbdff9cc334ae.webp)
## Bearbetning
### Funktion: Samling av modeller och skript på nätet
Modeller och skript kan hämtas från samlingen på nätet och installeras direkt från bearbetningsgränssnittet. Samlingen kommer att utökas med nya skript och modeller från användarna.

![](images/entries/23e357ca0e559a33a7872206b306c0b1fbdb4b7d.webp)
### Funktion: Ny implementation av modellbyggaren
Modellbyggaren har skrivits om och har nu fler funktioner, bland annat obegränsat djup för nästlade modeller. Modeller lagras nu som JSON-filer. Bakåtkompatibiliteten bevaras, så alla modeller kan fortfarande användas.

![](images/entries/72bb8beaf97133424d1e68da67ae6fe79ea6faf6.webp)
## Programmerbarhet
### Funktion: API-ändringar för QGIS-komponenter
För att göra namngivningen av QGIS-komponenter enhetlig har några mindre API-ändringar gjorts. Nästan alla redigeringskomponenter har bytt namn genom att \"Wrapper\" lagts till sist i namnet. Det gäller särskilt följande:
- QgsCheckboxWidget -\> QgsCheckboxWidgetWrapper
- QgsClassificationWidget -\> QgsClassificationWidgetWrapper
- QgsColorWidget -\> QgsColorWidgetWrapper
- QgsEnumerationWidget -\> QgsEnumerationWidgetWrapper
- QgsFilenameWidget -\> QgsFilenameWidgetWrapper
- QgsHiddenWidget -\> QgsHiddenWidgetWrapper
- QgsPhotoWidget -\> QgsPhotoWidgetWrapper
- QgsRangeWidget -\> QgsRangeWidgetWrapper
- QgsTexteditWidget -\> QgsTexteditWrapper
- QgsUniquevalueWidget -\> QgsUniquevalueWidgetWrapper
- QgsUuidWidget -\> QgsUuidWidgetWrapper
- QgsValuemapWidget -\> QgsValuemapWidgetWrapper
- QgsValuerelationWidget -\> QgsValuerelationWidgetWrapper
- QgsWebviewWidget -\> QgsWebviewWidgetWrapper

## QGIS Server
### Funktion: Förbättrad sökning med GetFeatureInfo-begäran
<https://github.com/qgis/QGIS/commit/8888c5f0c0e0ffdf23453a20addf6abaf125845d>
### Funktion: Lägg till en precisionsinställning för geometriegenskaper i GetFeatureInfo
## Symbolik
### Funktion: Bättre algoritm för slumpmässigt färgval
Vi har förbättrat algoritmen för slumpmässiga färger i den klassificerade renderaren så att färgerna skiljer sig tydligare från varandra.

![](images/entries/ec29c9d6eb23d01b4dbbae32a6e20fe0b1f48198.webp)
### Funktion: Förbättringar av gränssnittet för symbolik
- När det är möjligt behålls symbolskiktets egenskaper när du byter typ av symbolskikt.
- En redigeringsknapp har lagts till för formbaserade toningar och övertoningar.
- Automatisk uppdatering av etiketten och gränserna för angränsande intervall.
- Klasser från kategoriserade och graderade renderare omvandlas automatiskt när du byter till en regelbaserad renderare.
- Enheter och antal decimaler har lagts till för etiketterna i den graderade renderaren.
- Förbättrad respons vid ändringar av färgtoning, omvänd färgtoning och andra alternativ i gränssnittet.
- Behåll symbolen när du byter mellan enkel, graderad, kategoriserad och andra renderare.
- Förbättrad etikettering av beräkningsläget StdDev.

![](images/entries/08305d5131c28c45b400662267ff0d174ef9c8ce.webp)
## Användargränssnitt
### Funktion: Kodredigerare med syntaxmarkering
För redigerare av Python-skript, uttrycksbyggaren, filterfönstret samt layoutens HTML- och CSS-redigerare

![](images/entries/54b470a064d65d6d65aa66a8feece43ba8cbf6c4.webp)
### Funktion: Färgpaletter
Du kan nu definiera egna färgpaletter för användning i QGIS.
- Global färgpalett för användaren (i dialogrutan med alternativ).
- Färgpalett per projekt (i dialogrutan för projektegenskaper).
- Färger visas i färgknapparnas menyer och i den nya färgväljaren.
- Du kan importera färger från och exportera dem till en GPL-palettfil.

![](images/entries/a156f408d7a87fc930095c8fd68e9fba0fc0a817.webp)
### Funktion: Ny färgväljare
Det finns en ny anpassad färgväljare i QGIS. Funktionerna omfattar följande:
: - Reglage för färgton, mättnad, ljushet samt färgkomponenterna rött, grönt och blått.
  - Alfareglage.
  - Alternativ för att kopiera och klistra in HTML-färgkoder i olika format.
  - Färgförhandsvisning före och efter ändring, med alfakanal.
  - Interaktivt tvådimensionellt färgreglage.
  - Färgtonsring och färgtriangel.
  - Redigerbara färgpaletter med möjlighet att skapa nya paletter och importera och exportera färger till en GPL-palettfil.
  - Färgmätare i realtid med möjlighet att mäta över en angiven radie (beroende på operativsystemets stöd).
  - Stöder färgöverföring till andra program genom att dra och släppa (beroende på operativsystemets stöd).
  - Alternativ för att stänga av dialogrutan och i stället använda operativsystemets färgväljare.

![](images/entries/7189c0fe2d1ff3fdc63c531a02f74b5d32b70bfd.webp)
### Funktion: Verktyget för att välja ett enskilt objekt har slagits ihop med rektangelverktyget
Verktyget för att markera ett enskilt objekt har slagits samman med rektangelverktyget. För att markera ett enda objekt aktiverar du rektangelverktyget och klickar på objektet i stället för att dra en rektangel.

![](images/entries/f8a68fcdfcaa59e6162185acb5c92edb9145c881.webp)
### Funktion: Beteendet för att lägga till lager på kartytan
I många av QGIS dialogrutor för att skapa lager är kryssrutan \"Lägg till lager i kartvyn\" nu markerad som standard. Det nya lagret läggs då automatiskt till på kartan.

![](images/entries/f36f5912d2422a439d67b1a743fe81588e709dfb.webp)
### Funktion: Ikonstorlekarna 48 och 64
Om du använder QGIS på en pekskärmsenhet, eller bara tycker om stora ikoner, kan du nu ställa in ikonstorleken till upp till 64 × 64 bildpunkter.

![](images/entries/3be3f51da2f54a8395f054f757f9fae1948a6103.webp)
### Funktion: Nya färgknappar
En av de mest användbara nyheterna i QGIS 2.6 för kartografiskt arbete är den förbättrade färgknappen, som används genomgående i QGIS. Den har nu rullgardinsmenyer, färgrutor, standardfärger med mera. Klicka på rullgardinsmenyn till höger om färgknappen för snabblalternativen. Klicka på knappen till vänster för att öppna den vanliga dialogrutan för färgval.

![](images/entries/54c211513bc86d00a5bce01a17476481937e0fbe.webp)
### Funktion: Snabbmeny för identifieringsverktyget
När du använder identifieringsverktyget kan du nu högerklicka på kartytan för att använda verktyget i snabbmenyläge. I menyn som visas kan du ange vilka objekttyper du vill identifiera, eller alla om du vill.

![](images/entries/c395c2ce4964826458a721a8a3f89cb7dc2853b5.webp)

{{<content-end >}}
