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

Ändringslogg för nästa utgåva av QGIS, 2.6.0. Vi har lagt till många nya funktioner och gjort justeringar och förbättringar för att göra det populära fria GIS-programmet för skrivbordet ännu mer mångsidigt och användbart.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

Vi vill tacka utvecklare, dokumentationsskribenter, testare och alla andra som frivilligt lägger ned tid och arbete eller finansierar sådana insatser.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Slutligen vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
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

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Allmänt
### Funktion: Projektfilnamn i egenskaperna
Du kan nu se hela sökvägen till projektfilen för QGIS i dialogrutan för projektegenskaper.

![](images/entries/8662dc4a69298f603dd9038d1199ab16fd25f786.webp)
### Funktion: Ta bort sista mätpunkten med Delete eller Backspace
När du mäter areor och avstånd kan du nu ta bort oönskade hörn från mätlinjen med Delete eller Backspace.

![](images/entries/ed471908937cb068e2f004e7b3311f2bdf307042.webp)
### Funktion: Markera relaterat objekt på kartduken från relationsreferenswidgeten
### Funktion: Redigeringswidgetar
Vi har gjort flera förbättringar av redigeringswidgetarna:
- ny datum-/tid-widget som kan ange null-datum
- filtertextrad
- Korrekt hantering av NULL-värden i redigeringswidgetar
- Fotowidgeten bevarar NULL-värdet
- Webbwidgeten bevarar NULL-värdet
- Attributtabellen kan skilja mellan 0 och NULL
- Stöd för suffix i intervallwidgeten

![](images/entries/78fd27b2cf736f37bdf97694a5018f29c609c6cb.webp)
### Funktion: Använd vid behov bara en delmängd av fälten från det kopplade lagret
Du kan nu använda en delmängd av de relaterade fälten när du skapar en vektorkoppling.

![](images/entries/14023cf2ee768960d9c4a43da6e2a1624d10b3c3.webp)
### Funktion: Uttrycksfält (virtuella fält)
Ibland behövs ett beräknat attribut som alltid är aktuellt och återspeglar objektets nuvarande egenskaper. Nu kan du lägga till virtuella fält i tabellen som bygger på ett uttryck.

![](images/entries/5fe53ad54b8d0cf8b7a22b90e733a421bb929506.webp)
### Funktion: Åtgärder kan nu ha en ikon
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
Den andra fasen av omarbetningen av teckenförklaringen och innehållsförteckningen är klar. Den omfattar:
- Rensning av API:t (för utvecklare)
- Synlighetsgrupper för kartlager i lagerträdet. Den nya knappen i verktygsfältet gör det snabbt att växla mellan grupper av synliga lager.
- Hantera lagergrupper från verktygsfältet för teckenförklaringen
- Det nya filtret i teckenförklaringens verktygsfält tar bort poster för klasser som inte finns inom den aktuella kartvyn. Teckenförklaringen innehåller då inga poster för objekt som inte syns på kartan. Funktionen finns i kartans huvudsakliga teckenförklaring, i kartutläggaren och för WMS-lager.
- Teckenförklaringar för regelbaserade renderare kan nu visas som ett pseudoträd

![](images/entries/363048a7d08ac76d35463abbef514c65031922e7.webp)
## Dataleverantörer
### Funktion: Förbättrad DXF-export
- Trädvy och attributval för lagertilldelning i dialogrutan
- stöd för polygonfyllningar/HATCH
- återge text som MTEXT i stället för TEXT (inklusive typsnitt, lutning och vikt)
- stöd för RGB-färger när en exakt färgmatchning saknas
- Använd AutoCAD 2000 DXF (R15) i stället för R12
- Ta bort testmetoder för R18

![](images/entries/4f615505e3fd6ec0b619278e42ecc5a3e79ac827.webp)
## Kartlayout
### Funktion: Styr döljning av layoutobjekt vid utskrift och export
Vi har lagt till en kryssruta och en knapp för datadefiniering som styr om ett element ska uteslutas från export och utskrift i kartutläggaren. Om rutan inte är markerad visas elementet bara när du utformar layouten.

![](images/entries/f334447d13ee49a6c4c5cb4322e3f12824643416.webp)
### Funktion: Styr sidutskrift för tomma layoutramar
För tabell- och HTML-ramar styr en kryssruta nu om sidan ska exporteras när ramen är tom.

![](images/entries/1500ba6abdf5b314c760ebfc63e460731dcc5110.webp)
### Funktion: Panel med objektträd
Panelen med elementträdet i kartutläggaren låter dig markera element, dölja och visa dem samt låsa och låsa upp dem. Dubbelklicka för att redigera elementets id. Du kan också dra och släppa elementen för att ändra ordningen.

![](images/entries/52b70bdf87d21a13c00798458bab6347dddd7910.webp)
### Funktion: Mer kontroll över pilar och linjer i utskriftslayouten
- Linjer kan formges i dialogrutan för linjesymboler
- Fyllnings- och konturfärger för pilspetsar kan anges av användaren
- Konturbredden för pilspetsar kan anges av användaren

![](images/entries/49757b3cc09839edb8af38f1cb1317458f279110.webp)
### Funktion: Datadefinierad styrning av layoutobjekt
Många egenskaper hos layoutobjekt kan nu styras med databindning. Dessa omfattar:
- Genomskinlighet och blandningsläge.
- Elementets rotation.
- Kartskala, utbredning och rotation.
- Marginal för atlasobjekt.
- Objektstorlek och position.
- Sidstorlek, orientering och antal sidor.

![](images/entries/9f321489cd9c90eb4d66e577680fc5467756e58e.webp)
### Funktion: Ange layoutbilder med externa webbadresser
Bildobjekt i kartlayouten stöder nu externa webbadresser som bildkälla. Källan kan också anges med ett datadefinierat värde.

![](images/entries/05cd7008c231df3b3af874753b840669a605cb0f.webp)
### Funktion: Förbättrade tabeller i utskriftslayouten
- Du kan nu ange textfärger för tabellrubriker och tabellinnehåll.
- Tabeller kan nu delas över flera ramar så att innehållet fördelas över kolumner eller olika sidor.
- Nytt alternativ för att visa rubriker i första ramen, alla ramar eller inga ramar.
- Ange kolumnbredder manuellt.
- Nya alternativ för tabellkälla, däribland aktuellt atlasobjekt och underordnade objekt i en relation.
- För tomma tabeller kan du dölja hela tabellen, visa tomma celler eller visa ett angivet meddelande i tabellkroppen.
- En kryssruta har lagts till för att filtrera tabellobjekten till dem som skär det aktuella atlasobjektet.
- En kryssruta har lagts till för att ta bort dubblerade rader ur tabellen.

Observera att tabeller i befintliga projekt inte automatiskt uppdateras till det nya tabellformatet med stöd för dessa funktioner. Du måste lägga till tabellerna på nytt i layouten för att de nya inställningarna ska visas.

![](images/entries/9ccb75b2110daf0c95a3fba31ac18144c1345f0e.webp)
### Funktion: Förbättringar i kartutläggaren
Kartlayouten, som används för att förbereda utskrivbara kartor, har fått flera förbättringar i QGIS 2.6.
- Du kan nu ändra den sekundära fyllningsfärgen för skalstockar
- Om du håller ned Skift när du ritar linjer eller pilar begränsas ritningen till horisontella, vertikala eller 45 graders vinklar
- Om du håller ned Skift när du ritar andra nya objekt begränsas de till kvadrater. Med Alt nedtryckt ritas objektet från mitten
- Högerklick låser och låser inte längre upp element. Det sköts nu i den nya elementpanelen. Låsta element kan inte längre markeras i kartutläggarens arbetsyta, vilket gör det möjligt att arbeta med elementen under dem.
- Med Alt nedtryckt flyttar piltangenterna objekten en pixel i taget
- Det gamla alternativet för att läsa in från mall ersätts av åtgärden Lägg till objekt från mall, som bevarar befintliga objekt

![](images/entries/a7267ed637121bc9be70c5fa0afd2a63f9790bc7.webp)
### Funktion: Förbättrad snäppning av objekt
Tröskelvärdena för snäppning anges nu i pixlar, vilket ger finare kontroll när du flyttar och ändrar storlek på element i en inzoomad layout. Element i en grupp används inte längre för automatiska snäpplinjer.

![](images/entries/8e43479380c28942345f3d9500dd956bd13f43e8.webp)
### Funktion: Flera översikter för ett kartobjekt
Ibland behövs flera översiktsramar för en kartvy, till exempel för att visa var kartan ligger lokalt, regionalt och globalt. Från QGIS 2.6 kan du göra detta genom att ge valfritt antal kartor rollen \"översikt\" i layouten.

![](images/entries/88b55cc5f5e7cfb62486fe3b4867b7133ae66953.webp)
### Funktion: Förbättrade HTML-objekt
HTML-objektet i utskriftslayouten har fått flera användbara alternativ:
- Alternativ för att ange HTML-källkoden manuellt
- QGIS-uttryck i HTML-källkoden kan utvärderas innan HTML-innehållet renderas
- Datadefinierad webbadress för HTML-källkoden
- Skapa en egen stilmall som åsidosätter HTML-stilar

![](images/entries/7ed388f0c775b738648b2bd6eb6be0a75fa5816a.webp)
### Funktion: Förbättrade rutnät i layoutkartor
- Du kan nu ha flera rutnät med olika egenskaper.
- Du kan blanda omprojicerade rutnät och latitud-/longitudrutnät.
- Du kan använda QGIS vanliga linjesymbologi för rutnätet.
- En ny rutnätsstil visar endast ram och koordinatetiketter. Med den stilen ritas inga rutnätslinjer eller andra markeringar över kartan.
- Det finns nu alternativ för att styra på vilken sida av kartobjektet ramen ritas.
- Ramar har nya markeringstyper med markeringar på insidan, utsidan eller båda sidor.
- Vi har förbättrat rutnätsannoteringarna och lagt till många nya format.
- Rutnätsannoteringar använder nu de typografiskt korrekta tecknen för prim och dubbelprim.

![](images/entries/eeb61d7da3d3f95283b1bb47545cbdff9cc334ae.webp)
## Bearbetning
### Funktion: Samling av modeller och skript på nätet
Modeller och skript kan hämtas från nätets samling och installeras direkt från bearbetningsgränssnittet. Samlingen kommer att utökas med nya skript och modeller från användare av bearbetningsverktyget.

![](images/entries/23e357ca0e559a33a7872206b306c0b1fbdb4b7d.webp)
### Funktion: Ny implementation av modellverktyget
Modellredigeraren har skrivits om och har fått fler funktioner, bland annat stöd för nästlade modeller utan djupbegränsning. Modeller lagras nu som JSON-filer. Bakåtkompatibiliteten har behållits så att alla modeller fortfarande kan användas. Du kan också dra och släppa objekt från indata och algoritmer till modellredigerarens diagram.

![](images/entries/72bb8beaf97133424d1e68da67ae6fe79ea6faf6.webp)
## Programmerbarhet
### Funktion: API-ändringar för QGIS-widgetar
För att normalisera namngivningen av QGIS-komponenter har några mindre API-ändringar gjorts. Nästan alla redigeringskomponenter har bytt namn genom att \"Wrapper\" lagts till sist i namnet. Det gäller särskilt följande:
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
### Funktion: Förbättrad sökning med GetFeatureInfo
<https://github.com/qgis/QGIS/commit/8888c5f0c0e0ffdf23453a20addf6abaf125845d>
### Funktion: Lägg till en precisionsinställning för geometrattribut i GetFeatureInfo
## Symbolik
### Funktion: Bättre algoritm för slumpmässigt färgval
Vi har förbättrat algoritmen för slumpmässiga färger i den klassificerade renderaren så att färgerna som skapas skiljer sig tydligare från varandra.

![](images/entries/ec29c9d6eb23d01b4dbbae32a6e20fe0b1f48198.webp)
### Funktion: Förbättrat gränssnitt för symbolik
- När du byter typ av symbollager behålls lagrets egenskaper där det är möjligt.
- En redigeringsknapp för formtoningar och färgtoningar har lagts till.
- Automatisk uppdatering av etiketter och gränser mellan angränsande intervall.
- Klasser från kategoriserade och graderade renderare omvandlas automatiskt när du byter till en regelbaserad renderare.
- Enheter och antal decimaler har lagts till för den graderade renderarens etiketter.
- Gränssnittet reagerar snabbare på ändringar av färgtoning, inverterad färgtoning och andra alternativ.
- Behåll symbolen när du växlar mellan enkel, graderad, kategoriserad och annan rendering.
- Förbättrad etikettering av beräkningsläget StdDev.

![](images/entries/08305d5131c28c45b400662267ff0d174ef9c8ce.webp)
## Användargränssnitt
### Funktion: Kodredigerare med syntaxmarkering
För Python-skriptredigerare, uttrycksbyggaren, filterfönstret samt HTML- och CSS-redigerarna i layouten

![](images/entries/54b470a064d65d6d65aa66a8feece43ba8cbf6c4.webp)
### Funktion: Färgpaletter
Du kan nu definiera egna färgpaletter för QGIS.
- Global färgpalett för användaren (i dialogrutan med alternativ).
- Färgpalett per projekt (i dialogrutan för projektegenskaper).
- Färger visas i färgknapparnas menyer och i den nya färgväljaren.
- Du kan importera och exportera färger till en GPL-palettfil.

![](images/entries/a156f408d7a87fc930095c8fd68e9fba0fc0a817.webp)
### Funktion: Ny färgväljardialog
QGIS har en ny egen dialogruta för färgval. Den innehåller bland annat:
: - Reglage för nyans, mättnad, ljushet samt rött, grönt och blått.
  - Alfareglage.
  - Alternativ för att kopiera och klistra in HTML-färgkoder i olika format.
  - Förhandsvisning av färgen före och efter ändring, inklusive alfa.
  - Interaktiv widget för tvådimensionell färggradient.
  - Widget med nyanshjul och triangel.
  - Redigerbara färgpaletter med möjlighet att skapa nya och importera och exportera färger till GPL-palettfiler.
  - Direkt färgprovtagning med valfri radie, beroende på operativsystemets stöd.
  - Stöd för att dra och släppa färger till och från andra program, beroende på operativsystemets stöd.
  - Alternativ för att inaktivera dialogrutan och i stället använda den inbyggda färgväljaren.

![](images/entries/7189c0fe2d1ff3fdc63c531a02f74b5d32b70bfd.webp)
### Funktion: Verktyget för att markera ett enskilt objekt har slagits samman med rektangelverktyget
Verktyget för att markera ett enskilt objekt har slagits samman med rektangelverktyget. För att markera ett enda objekt aktiverar du rektangelverktyget och klickar på objektet i stället för att dra en rektangel.

![](images/entries/f8a68fcdfcaa59e6162185acb5c92edb9145c881.webp)
### Funktion: Ändrat beteende när lager läggs till i kartvyn
I många av QGIS dialogrutor för att skapa lager är kryssrutan \"Lägg till lager i kartvyn\" nu markerad som standard. Det nya lagret läggs då automatiskt till på kartan.

![](images/entries/f36f5912d2422a439d67b1a743fe81588e709dfb.webp)
### Funktion: Ikonstorlekarna 48 och 64
För dig som använder QGIS på en pekskärm eller föredrar stora ikoner går det nu att ange ikonstorlekar upp till 64 × 64 pixlar.

![](images/entries/3be3f51da2f54a8395f054f757f9fae1948a6103.webp)
### Funktion: Nya färgknappar
En av de mest användbara nyheterna i QGIS 2.6 för kartografiskt arbete är den förbättrade färgknappen, som används genomgående i QGIS. Den har nu rullgardinsmenyer, färgrutor, standardfärger med mera. Klicka på rullgardinsmenyn till höger om färgknappen för snabblalternativen. Klicka på knappen till vänster för att öppna den vanliga dialogrutan för färgval.

![](images/entries/54c211513bc86d00a5bce01a17476481937e0fbe.webp)
### Funktion: Snabbmeny för identifieringsverktyget
När du använder identifieringsverktyget kan du nu högerklicka i kartvyn för att använda det i kontextläge. I menyn som visas kan du välja vilka objekttyper du vill identifiera, även alla på en gång.

![](images/entries/c395c2ce4964826458a721a8a3f89cb7dc2853b5.webp)

{{<content-end >}}
