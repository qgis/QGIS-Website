---
HasBanner: false
draft: false
releaseDate: '2016-07-08'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.16
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.16{#changelog216 }
![bild1](images/projects/b4bbe21d5002a4b73ba27f5abf4e4aaea61d161f.png)

Releasedatum: 2016-07-08

Detta är loggen för nästa utgåva av QGIS, version 2.16.0 ”Nødebo”. Department of Geoscience and Natural Resource Management och Forest and Landscape College i Nødebo stod som värdar för den första internationella QGIS-konferensen och utvecklarträffen i maj 2015.

**Det här är ingen långtidsversion**

Den här utgåvan är ingen långtidsversion (LTR). Om du vill ha en QGIS-version som inte ändras och får felrättningar i minst ett år kan du använda den aktuella LTR-utgåvan 2.14, som nu blir vår officiella LTR i och med utgivningen av QGIS 2.16.

**Nya funktioner i QGIS 2.16 ”Nødebo”**

Om du uppgraderar från QGIS 2.14 hittar du många nya funktioner i denna utgåva. Läs gärna ändringsloggarna för [tidigare utgåvor](https://www.qgis.org/en/site/forusers/visualchangelogs.html), eftersom QGIS 2.16 också innehåller alla funktioner som publicerades i dessa.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

[![Vi presenterar Nødebo](images/pronouncingnodebo.png)](http://www.youtube.com/watch?v=GKg2SHmBExs)

Så uttalas Nødebo ...

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete eller finansierar andra som gör det. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

QGIS får stöd av givare och sponsorer. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med såväl stora som små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell sponsor för projektet kan du läsa mer på [vår sponsorsida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Genom att sponsra QGIS hjälper du oss att finansiera våra utvecklarträffar var sjätte månad, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till alla våra sponsorer!

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten. Om du kan stödja QGIS kan du [![Donera här](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html).

{{<table-of-contents >}}
## Sponsorer för QGIS version 2.16.0
Varje år får vi också stöd från organisationer som uppskattar vårt arbete och vill underlätta projektets fortsatta utveckling. Nedan listar vi dessa sponsorer och tackar dem för deras stöd!

{{<fund type="changelog" >}}
## Allmänt
### Funktion: Kopiera objekt i GeoJSON-format
Den tidigare inställningen för att inkludera WKT när objekt kopieras har ersatts med alternativen ”Plain text, attributes only”, ”Plain text, WKT geometry” och det nya alternativet ”GeoJSON”. Om du väljer ”GeoJSON” lägger QGIS en GeoJSON-textrepresentation av objekten i urklipp när du kopierar dem. Då är det enkelt att klistra in dem i andra program eller i JavaScript-kod. Inställningarna finns under `Settings -> Options -> Data Sources -> Copy features as`.

![bild95](images/entries/826068a22b7e7d472720f2404e293fc81de32850.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Lagra geografiska bokmärken i projektfiler
När du skapar ett geografiskt bokmärke kan du nu välja att lagra det i det aktiva projektets fil. Rulla åt sidan i bokmärkespanelen för att hitta kryssrutan som aktiverar funktionen.

![bild96](images/entries/fe01b36ab39b8cc21e6ec875c4baadc890cf6519.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Stéphane Brunner](http://www.camptocamp.com/)
### Funktion: Stöd för GNSS-meddelanden av typen GNRMC
QGIS kan nu hantera GLONASS-satellitdata (rader av typen \$GN\*) för att ge en mer exakt position från externa GPS/GNSS-mottagare.

![bild97](images/entries/9d13c0c632da1e70199f035ce5a186c018da2cef.png.400x300_q85_crop.webp)

Funktionen utvecklades av Ondřej Fibich
### Funktion: Klistra in GeoJSON-objekt direkt i QGIS
Urklippshanteraren i QGIS kan nu tolka många fler textformat, inklusive direkt stöd för GeoJSON-objektsamlingar. Du kan kopiera GeoJSON-strängar och klistra in dem direkt i QGIS, där de automatiskt omvandlas till QGIS-objekt och geometrier.

![bild98](images/entries/b649df59dc031b26896e9bba2e20c8380081b741.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrade karttips
- Synligheten för karttips bevaras nu mellan sessioner
- Karttips kan nu visa HTML-innehåll, inklusive bilder, videor och webblänkar

![bild99](images/entries/96467c2c86ede6392190f021d266ee0e7ed6cbb5.png.400x300_q85_crop.webp)

Funktionen finansierades av [OPENGIS.ch GmbH](http://www.opengis.ch)

Funktionen utvecklades av [Marco Bernasocchi (OpenGIS.ch)](http://www.opengis.ch)
### Funktion: MIME-ikoner för QGIS-filtyper på skrivbordet
Det är nu lättare att känna igen och skilja på QGIS filtyper i operativsystemets filhanterare. Följande filtyper har nu MIME-ikoner på skrivbordet:
- \*.qgs – QGIS-projektfil
- \*.qml – fil med lagerinställningar
- \*.qlr – fil med lagerdefinitioner
- \*.qpt – layoutmall

![bild100](images/entries/9161a4c36a0149b32cd18119954ac32ce42788a6.PNG.400x300_q85_crop.webp)

Funktionen utvecklades av [Alexandre Neto](https://gisunchained.wordpress.com/)
## Användargränssnitt
### Funktion: Förstoring av kartduken
Ett förstoringsverktyg har lagts till i QGIS så att du kan förstora kartan vid en given skala. Du kan zooma in på kartan utan att ändra kartskalan, vilket gör det lättare att justera etiketters och symbolers placering exakt. Du kan också ange ett standardvärde för förstoringen i inställningarna, vilket är särskilt användbart för skärmar med hög upplösning!

![bild41](images/entries/4991ffccebf8da94cd01acc1139f52d389731549.gif)

Funktionen finansierades av [QWAT-projektet](https://github.com/qwat)

Funktionen utvecklades av [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funktion: Förbättrad kartzoomning
QGIS 2.16 förbättrar möjligheterna att zooma in och ut på kartduken.
- Håll ned `Ctrl` och använd mushjulet för att zooma i mindre steg. Kartduken fungerar nu som utskriftslayouten.
- Med `Ctrl++` eller `Ctrl+-` zoomar du direkt in eller ut på kartduken
- När vissa kartverktyg är aktiva kan du zooma som på en webbkarta genom att hålla ned `Shift` och dra en rektangel över området du vill zooma till. Det fungerar med kartverktyg som inte är markerings- eller redigeringsverktyg, eftersom de använder Skift för att lägga till i markeringen.

![bild42](images/entries/5817785cf3d18db78669c2eb2c2be0cf606c3783.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Omformad interaktiv gradientredigerare
Redigeraren för färgövergångar har fått interaktiva kontroller som gör dem enklare att ändra. Dialogrutan har nu också ett interaktivt diagram där du kan ändra övergångens färgstopp med HSV- eller RGB-värden. I den nya redigeraren kan du
- dra för att flytta färgstopp
- dubbelklicka för att lägga till ett nytt stopp
- tryck på Delete för att ta bort det markerade stoppet
- piltangenterna flyttar det markerade stoppet och om du håller ned Skift samtidigt flyttas det längre
- dra och släpp en färg på widgeten för att lägga till ett nytt stopp

![bild43](images/entries/dca557436392cf51e05a0c77fa915b5e94013d2c.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Välj standardvy för attributdialogrutan
I tidigare QGIS-versioner öppnades attributdialogrutan alltid i tabellvyn. Nu kan du välja att som standard öppna den i tabellvyn eller formulärvyn, eller låta den komma ihåg den senast använda vyn.

![bild44](images/entries/53f72a9cf1bf32d73eb5174c37e54c60002b9707.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrade popupfönster för kalendrar
Dagens datum markeras nu i kalendrarnas popupfönster, vilket gör det lättare att välja ett datum i förhållande till dagens datum.

![bild45](images/entries/83b0414698c309c7afacb9da1b01370cff94497d.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrade färgväljare
Färgknapparnas rullgardinsmenyer visar nu ett färghjul så att du snabbt kan justera färgerna.

![bild46](images/entries/1f485fa58f218aa481acf0c118907a1cd60fd682.gif)

Funktionen utvecklades av [Nathan Woodrow](http://nathanw.net)
### Funktion: Kopiera cellinnehåll från attributtabellen
Snabbmenyn som öppnas när du högerklickar på en cell i attributtabellen har nu en ny post, `Copy cell content`. När du väljer den kopieras cellens innehåll till urklipp, oavsett vilken typ av widget som används.

![bild47](images/entries/968170742ce1d075c6ab1c462e682ea4fd8c5225.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funktion: Förbättrat HiDPI-stöd
Användare med HiDPI-skärmar får ett förbättrat gränssnitt tack vare att fler ikoner nu använder SVG-bilder. Från och med QGIS 2.16 är alla verktygsfält kompatibla med HiDPI.

![bild48](images/entries/e60e55de87e8d2558134f9c9552ef41295642217.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Förbättrat beteende hos kartans markeringsverktyg
Beteendet hos kartans markeringsverktyg har förfinats på följande sätt:

När du klickar och drar för att markera:
- håll ned `Skift` = lägg till i markeringen
- håll ned `Ctrl` = ta bort från markeringen
- håll ned `Ctrl+Skift` = markera överlappningen med den aktuella markeringen
- håll ned `Alt` (kan också användas med `Skift`/`Ctrl`) = växla från läget ”skär” till ”innehåller helt”

När du markerar med ett enda klick:
- håll ned `Skift` eller `Ctrl` = växla objektets markering (lägg till det i eller ta bort det från markeringen)

Ändringen gör kartdukens beteende mer likt beteendet i andra designprogram och med utskriftslayouten.

![bild49](images/entries/4688ab87c97f9c773a62e3c1d5ceaa615cab8b0e.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Dokumentationsuppdateringar
### Funktion: Dokumentation för QGIS 2.14
Nu kan vi automatiskt skapa ett ärende i dokumentationsförrådet för varje ny funktion i QGIS, vilket gör att vi kan säkerställa att alla nya funktioner dokumenteras.

Dokumentationsteamet har arbetat hårt med tre QGIS-utgåvor, 2.10, 2.12 och 2.14. Dokumentationen är nu aktuell för den nuvarande långtidsversionen av QGIS. Omkring 180 nya funktioner har dokumenterats på fyra månader.

Om du tycker att någon funktion saknas i dokumentationen får du gärna skapa ett nytt ärende, skriva en kort beskrivning eller, ännu hellre, skicka in ett bidrag.

Dokumentationsteamet har också arbetat med att förbättra riktlinjerna för dokumentation för att göra det enklare för nya dokumentationsförfattare att bidra och för översättare att arbeta.

Dokumentationsteamet kommer nu att arbeta intensivt under de kommande månaderna med att dokumentera den aktuella stabila utgåvan av QGIS (2.16).

![bild51](images/entries/3d6aea22a76278945fcbaebcb6e959c6f4f8790e.png.400x300_q85_crop.webp)

Se milstolparna för 2.10, 2.12 och 2.14 för allt dokumentationsarbete som genomförts:
- <https://github.com/qgis/QGIS-Documentation/milestone/5>
- <https://github.com/qgis/QGIS-Documentation/milestone/4>
- <https://github.com/qgis/QGIS-Documentation/milestone/3>

### Funktion: Dokumentation av autentiseringssystemet i användarhandboken
Autentiseringsfunktionerna som infördes i tidigare QGIS-versioner (2.12 och 2.14) är nu fullständigt dokumenterade i användarhandboken. Det hjälper användarna att förstå och börja använda systemet.

![bild50](images/entries/2408c7661583ab3114123624225f8f8422c634a3.png.400x300_q85_crop.webp)

Funktionen finansierades av [Boundless](http://boundlessgeo.com/)

Funktionen utvecklades av Larry Shaffer
## Symbolik
### Funktion: Symbollager för pilar
Symbollagret ”pil” gör det möjligt att rita raka eller böjda pilar från ett linjelager.

I böjt läge används noderna i linjelagret som kontrollpunkter för cirkelbågar. Pilar kan fyllas med alla befintliga fyllningsstilar som QGIS stöder. Du kan också välja piltyp, med ett eller två pilhuvuden och hel eller halv form, samt pilens bredd, som kan variera, och pilhuvudenas storlek.

![bild52](images/entries/000cc7827fe96aa72aedb646e6497cc69a050396.png.400x300_q85_crop.webp)

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/) och Andreas Neumann

Funktionen utvecklades av [Hugo Mercier](http://oslandia.com/)
### Funktion: Ny typ av symbollager, ”Filled marker”
En ”filled marker” liknar det enkla markörsymbollagret, men använder en fyllningsundersymbol för att rendera markören. Därmed kan alla befintliga fyllnings- och konturstilar i QGIS användas för markörer, till exempel färgövergångar och konturbaserade toningar.

![bild53](images/entries/6107e2a6192e6d459fce2f0a1d9da99680dc53b0.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Nya symboler för tillgänglighet och nedsatt syn
Fler symboler för tillgänglighet och nedsatt syn finns nu i QGIS samling av SVG-symboler.

![bild54](images/entries/7f6fc338b6f85fb59cd6e5e79b27899724e1c33e.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Nya enkla markörsymboler
- halvcirklar, tredjedels- och fjärdedelscirklar
- halva trianglar som markörer
- fyllda kors och sexhörningar som markörer
- rombformad ellipsmarkör

![bild55](images/entries/e5f7ea942c155a0a8dff05c60aca0f299907ee02.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Renderaren ”No symbol”
Med den nya renderaren ”No symbol” i QGIS 2.16 ritas inga symboler för objekten, men etiketter, diagram och andra delar som inte är symboler visas fortfarande.

Du kan fortfarande markera objekt i lagret på kartduken, och markerade objekt renderas med en standardsymbol. Även objekt som redigeras visas.

Det här är en praktisk genväg för lager där du bara vill visa etiketter eller diagram. Du slipper rendera symboler med helt genomskinlig fyllning och kantlinje för att uppnå samma resultat.

![bild56](images/entries/4e02691b64446f5a36f4faf3cc4906726cf57aad.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Mer kontroll över rendering av centroidpunkter i fyllningssymboler
Ett alternativ har lagts till för att styra om markören ritas på alla delar eller en enda del av flerdelade objekt.

![bild57](images/entries/1a5e1daeefff5beb028c3230fffd86624974acea.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Konturinställning för markörsymboler av teckensnittstecken
Teckensnittsmarkörer kan nu ha en kontur. Genom att ange en konturfärg kan du göra symbolerna tydligare. Tecken från teckensnitt med emojistöd fungerar bra som markörer med en tjock kontur.

![bild58](images/entries/be266e3dace9cc7011bfea6bab34ee8e4ade414e.jpeg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Styr konturernas sammanfogning för enkla markörer, ellipsmarkörer och teckenmarkörer
Du kan nu ändra sammanfogningsstilen för konturer hos enkla markörer, ellipsmarkörer och markörer av teckensnittstecken för att finjustera symbologin.

![bild59](images/entries/c6b3a2f051a8c4e3f82c5cb6a995ae150acccb4b.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Nytt kartverktyg för att interaktivt ange punktmarkörers förskjutning
Verktyget låter dig ange en punkts förskjutning om den är kopplad till ett fält med datadefinierade åsidosättningar. Förskjutningsfältet ska vara ett textfält. Kartverktyget finns i verktygsfältet `Advanced digitizing` i ikongruppen med verktyget `Rotate Point Symbols`. Se animationen för ett exempel. När du senare justerar förskjutningen ska du dra från den ursprungliga punktens nodmarkör, inte från symbolens aktuella renderade position på kartan.

![bild60](images/entries/56a9953a6923d6b9b481b099a5a9dfec0146ba90.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Stilpanel
Stilpanelen är ett nytt och mycket effektivare sätt att hantera lagerstilar i QGIS. Den ger en direkt förhandsgranskning av stiländringar, fullt stöd för att ångra och göra om samt ett mer sammanhållet arbetsflöde när du utformar kartan. Läs mer om panelens funktioner i [stilpanelen del 1](https://nathanw.net/2016/06/25/improving-you-styling-with-the-qgis-style-dock-part-1/) och [stilpanelen del 2](https://nathanw.net/2016/06/29/qgis-style-dock-part-2-plugin-panels/).

![bild61](images/entries/92389e4750d63c3842286fa43fe5ef2214f7c6dd.gif)

Funktionen utvecklades av [Nathan Woodrow](https://nathanw.net/)
## Etikettering
### Funktion: Kartverktygen för etiketter fungerar nu med regelbaserad etikettering
I tidigare QGIS-versioner kunde du inte använda kartverktygen för etikettering för att placera och rotera etiketter interaktivt när regelbaserad etikettering användes. Det stöds nu.

![bild62](images/entries/fffc27648a04732d7d051734705ccef544b24fba.gif)

Funktionen utvecklades av Martin Dobias
## Diagram
### Funktion: Poster för diagramstorlek i teckenförklaringen
En ny flik, ”Teckenförklaring”, har lagts till i diagramegenskaperna. Där kan du aktivera eller inaktivera både den befintliga attributförklaringen och den nya storleksförklaringen. Storleksförklaringen har en konfigurerbar markörsymbol.

![bild63](images/entries/eb51ab12f096acf0422786510fc15324060fe9e1.png.400x300_q85_crop.webp)

Funktionen finansierades av [ADUGA](http://www.aduga.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Välj enhet för konturbredd
Du kan nu välja enhet för konturbredden. Ett diagram med storlek i kartenheter kan då växa och krympa med kartskalan samtidigt som konturens bredd i millimeter förblir fast.

![bild64](images/entries/932c792c43a94b8236ea803ae334c1a3d9f447ef.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Diagram fungerar som etiketter och kan hanteras från verktygsfältet
Tidigare fanns ett verktygsfält för etiketter där du kunde:
- ange etikettalternativ för det aktuella lagrets etiketter
- framhäva fastnålade etiketter. Framhävningen är grön i redigerbara lager och annars blå.
- nåla fast eller lossa etiketter
- flytta, visa och dölja etiketter

Med den nya funktionen finns ett verktyg i etikettverktygsfältet för att ange diagramegenskaper för det aktuella lagret. Dessutom kan alla verktygen ovan nu användas fullt ut även med diagram.

![bild65](images/entries/eb337b7d02cd7ecb923134de80a63aa62c3e8bb8.png.400x300_q85_crop.webp)

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Rendering
### Funktion: Nya alternativ för förenkling vid rendering
Du kan välja vilken algoritm som används när förenkling på klientsidan ritar geometrier snabbare. QGIS erbjuder nu tre algoritmer:
- Avstånd (standardalgoritm och det enda alternativet i tidigare QGIS-utgåvor)
- SnapToGrid
- Visvalingam

Ändringen flyttar också den lokala förenklingen i realtid från leverantörs- och iteratorklasserna till renderingskoden. Därmed undviks fall där förenklingen ändrar geometrin som hämtas från vektordataleverantörerna och kan påverka regelbaserad och annan uttrycksbaserad symbolik. När uttryck använder objektets geometri, till exempel för att beräkna area, är det viktigt att beräkningarna görs på originalgeometrin.

![bild66](images/entries/9460e7d5f10a8c89697cef1f80674ca30d1c3aef.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Alvaro Huarte](https://es.linkedin.com/in/alvarohuarte)
### Funktion: Kvantilbaserad klassificering för rasterlager
Alternativet finns i dialogrutan för klassificeringens `läge` för pseudofärgsrenderade raster med ett band.

![bild67](images/entries/844d12273c1d3d42e5f1b20367e92bc1144b77fe.png.400x300_q85_crop.webp)

Funktionen utvecklades av Piers Titus van der Torren
### Funktion: Terrängskuggning i realtid
QGIS 2.16 har en ny rasterrenderare som dynamiskt skapar en terrängskuggningsmodell från en digital höjdmodell.

![bild68](images/entries/62f9492d1949677e316625b415ec732e63fcd3ec.gif)

Funktionen utvecklades av Asger Skovbo Petersen och Nathan Woodrow
## Digitalisering
### Funktion: ”Upprepat” låsläge för begränsningar
När upprepade lås är aktiverade rensas de inte automatiskt när en ny punkt läggs till. Det är användbart när samma begränsning ska upprepas för flera punkter, till exempel för att lägga till hörn som alltid ligger 50 meter från varandra. Funktionen finns i `Advanced Digitizing Panel`.

![bild69](images/entries/f7dced55540bf500c4d9ca5a0efa9bef617c86e5.gif)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förläng linjesträngar med omformningsverktyget
Verktyget för omformning kan nu förlänga linjesträngar om du börjar omforma vid linjens start- eller slutpunkt.

![bild70](images/entries/52726f3b8cd8b62d63a32b9628dd8d3cef53172c.gif)

Funktionen utvecklades av Martin Dobias
### Funktion: Segmenteringstolerans
Du kan nu ange segmenteringstoleransen som största vinkel eller största avvikelse. Inställningen styr hur cirkelbågar renderas. Ju mindre den största vinkeln i grader eller avvikelsen i kartenheter är, desto fler raka linjesegment används vid renderingen. Alternativet finns under `Settings -> Options -> Rendering -> Curve Segmentation`.

![bild71](images/entries/c86e3cd9ebab19e1581568eb5804c69ba279787d.png.400x300_q85_crop.webp)

Funktionen utvecklades av Marco Hugentobler
## Datahantering
### Funktion: Nya konfigurationsalternativ för attributtabellen
- Attributtabellens kolumner kan ordnas om (högerklicka på fältnamnets rubrik och dra sedan kolumnerna i dialogrutan ”Ordna kolumner”)
- Lägg till en ny kolumn i attributtabellen med knappar som utlöser en åtgärd utifrån det valda objektet
- Kolumner kan döljas i attributtabellen genom att högerklicka på fältnamnets rubrik
- QGIS minns nu bredden på alla kolumner vars storlek ändrats

![bild72](images/entries/4ac86473163c0b1e322343de1e4013262c2492ce.gif)

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/) och [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Stéphane Brunner (Camptocamp)](http://www.camptocamp.com/) och [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funktion: Flera kolumner i attributformulär
När du använder dra-och-släpp-redigeraren kan du ange hur många kolumner fälten ska fördelas över.

Så aktiverar du flera kolumner på fliken ”Fält” i lageregenskaperna:
- Se till att formulärläget för dra-och-släpp-redigeraren används
- Dubbelklicka på grupperingsbehållare, till exempel flikar eller grupper
- en liten dialogruta visas där du kan välja antalet kolumner

Ordningen blir första kolumnen, andra kolumnen, den n:te kolumnen, nästa rad och så vidare.

![bild73](images/entries/f8297ba9ee600c3d41114db96f56b00bb278ba4e.gif)

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch/)
### Funktion: Styr vilka attribut som exporteras när ett vektorlager sparas
Kryssrutor har lagts till så att du kan välja vilka attribut som ska ingå i exporten. Du kan också skriva ”visade” värden i stället för råvärden. Det är användbart för lager med relationer när du vill inkludera ett läsbart värde i stället för en numerisk identifierare.

Beroende på dataformat aktiveras ”Visat värde” som standard, till exempel vid export till kalkylbladsformat (ODF, XLSX, CSV/text).

![bild74](images/entries/1c9b2b234c1ccb7a1b92af1f5856817f65dc70f1.png.400x300_q85_crop.webp)

Funktionen delfinansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av Jürgen Fischer och Even Rouault
### Funktion: Sidokolumnen i formulärvyn kan nu sorteras
I attributtabellens formulärläge finns en sidokolumn där du kan gå direkt till ett visst objekt. Tidigare gick den inte att sortera. Du behövde byta till tabelläget för att sortera och sedan tillbaka till formulärvyn. Nu kan du sortera objekten direkt efter attributförhandsvisningen i sidopanelen genom att välja sorteringsfunktionen på uttrycksknappens rullgardinsmeny ovanför sidokolumnen.

![bild75](images/entries/3d6b97523db9d4389e5dbac8f0befb10d9d8f020.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)
### Funktion: Genväg för att lägga till värden i relationsreferenswidgeten
Widgeten för relationsreferenser har förbättrats så att du snabbare kan lägga till relaterade värden. Om kryssrutan ”Allow adding new features” är aktiverad i widgetens egenskaper, som du når via fliken ”Fields” i lageregenskaperna, visas en grön plusknapp till höger om widgeten. När du trycker på knappen öppnas dialogrutan för den relaterade tabellen i läget ”new record”, där du kan lägga till en post.

![bild76](images/entries/5788b370bc8535629699d8b69656335974ca6feb.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)
### Funktion: Förbättrad DXF-export
Stöd har lagts till för regelbaserad etikettering, roterade symboler och utmatning av 3D-geometrier.

![bild77](images/entries/8a21b400f4e417df6e25f32c8b23191f1ff83628.png.400x300_q85_crop.webp)

Funktionen utvecklades av Jürgen Fischer
### Funktion: Widgetar på den översta nivån i dra-och-släpp-redigeraren
Du kan nu lägga widgetar direkt på formuläret i redigeraren med dra och släpp. Ett sådant formulär kan alltså finnas utan några flikar.

![bild78](images/entries/720df275d40a2d527f2492bde7db4dcdc94fc3da.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch)
### Funktion: Formulärbaserad markering och filtrering
I QGIS 2.16 fick attributtabellens dialogruta ett nytt läge för att söka efter och filtrera objekt. När du aktiverar det med en knapp i verktygsfältet eller genom att trycka på `CTRL+F` växlar dialogrutan till formulärvyn och alla widgetar ersätts med motsvarande sökwidgetar.

Bredvid varje widget finns en verktygsknapp med alternativ för hur fältet ska genomsökas eller filtreras, till exempel ”lika med”, ”inte lika med”, ”är null” och ”större än”. Alternativen anpassas till respektive fält och widgettyp.

Längst ned i formuläret finns nya knappar för att antingen markera matchande objekt eller filtrera objekten i tabellen. Du kan lägga till i eller ta bort från markeringen och välja inom den aktuella markeringen. För filter kan du lägga till objekt i ett befintligt filter eller begränsa det ytterligare.

Du kan också öppna det här läget med det nya alternativet ”Markera efter värde” eller genom att trycka på F3 när ett lager är markerat.

![bild79](images/entries/481596921dd3e432cb4414b42e17fce6e7d9e84c.gif)

Funktionen finansierades av SIGE, staden Uster och Morges

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Skapa GeoPackage-lager
[GeoPackage](http://www.geopackage.org) är en öppen standard för geodata som kan ersätta ESRI:s shapefilformat. Det löser många av shapefilformatets problem, bland annat begränsningarna i antalet fält och deras bredd. I QGIS 2.16 är det nu enkelt att skapa ett nytt GeoPackage eftersom funktionen finns i verktygsfältet `Layer` och i menyn `Layer -> Create Layer`.

![bild80](images/entries/34cfb4a4532464ab1983e561228a9a16d16dfd54.png.400x300_q85_crop.webp)

Funktionen utvecklades av Even Rouault
### Funktion: Begränsningar för widgetar
I tidigare QGIS-versioner gick det inte att kontrollera giltigheten hos värden som användaren angav för ett objekts attribut. Nu kan du ange en begränsning för varje widget i lagrets attributformulär. Begränsningar skapas med QGIS uttryck, till exempel `"min_population" > 50000`. Kryssrutan ”Not Null” anger att ett värde måste anges för fältet. Du kan också lägga till beskrivande text som hjälper användaren när en begränsning inte uppfylls.

Begränsningarna utvärderas direkt när användaren ändrar ett objekt. För varje fält med en begränsning finns ett verktygstips som visar uttrycket, resultatet av utvärderingen och en beskrivning av begränsningen. Ett meddelandefält överst i formuläret sammanfattar också vilka fält som inte uppfyller kraven.

![bild81](images/entries/ab562b71015b29b17a6b86e8e3c5f71838e25d50.png.400x300_q85_crop.webp)

Funktionen finansierades av [QWAT-projektet](https://github.com/qwat) och [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch) och [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funktion: Redigera attribut för flera objekt samtidigt
Nu kan du redigera attribut för flera objekt samtidigt. Funktionen aktiveras med en ny knapp för flerredigering i verktygsfältet när attributtabellen är i formulärläge. Du kan också redigera flera markerade objekt via `Edit -> Modify Attributes of Selected Features`.

I det här läget gäller ändringar av attributvärden för alla markerade objekt. Nya widgetar visas bredvid varje redigeringswidget och visar det aktuella flerredigeringsläget. Med dem kan du också återställa ändringar för enskilda fält.

Ändringarna görs som ett enda redigeringskommando, så kommandot Ångra återställer attributändringarna för alla markerade objekt samtidigt.

Läget för samtidig redigering är bara tillgängligt för automatiskt genererade formulär och formulär skapade med dra och släpp. Anpassade UI-formulär stöds inte.

![bild82](images/entries/d0d864bec8d2ec5bd1fa12e48ad7268a30455c82.gif)

Funktionen finansierades av [Kanton Basel-Stadt](http://www.geo.bs.ch/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Lagerpanelen
### Funktion: Nytt alternativ för att zooma till ett lagers synliga skalintervall
För lager med ett angivet synligt skalintervall ställer det här alternativet automatiskt in närmaste skala där lagret är synligt. Gränssnittet har också justerats så att lager som är dolda utanför sitt skalintervall visas nedtonade i lagerträdet.

![bild83](images/entries/e15880a6d0d095c8be69eec510f8563b569e5342.gif)

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
## Kartlayout
### Funktion: Nya verktyg för att rita polygoner och polylinjer
Två nya typer av nodbaserade formobjekt finns nu i kartlayouten. Med dem kan du rita polygoner eller polylinjer i layouten med bara några klick.

Nya verktyg har också lagts till för att redigera noder, det vill säga flytta eller ta bort dem, och för att lägga till noder i en befintlig form. Polygoner och polylinjer i layouten kan också formateras med alla symbolstilar som finns för linje- och polygonlager!

![bild84](images/entries/52e5ebd093c119ee882b1c354fefc97f5e823ffc.png.400x300_q85_crop.webp)

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funktion: Relativa länkar i layoutetiketter
Etiketter och HTML-rutor kan nu innehålla relativa webbadresser. Om en basadress saknas används projektfilen som basadress.

![bild85](images/entries/5efabc11a312d90df04591a62cbafbb85b0ffc4d.png.400x300_q85_crop.webp)

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
### Funktion: Bädda in atlasobjekt som GeoJSON i layoutens HTML-källkod
Ändringen gör det aktuella atlasobjektet och alla attribut för relaterade underordnade objekt tillgängliga för HTML-källan i ett layoutobjekt. Då kan objektet dynamiskt anpassa sin renderade HTML efter objektets egenskaper. Ett exempel är att dynamiskt fylla en HTML-tabell med alla attribut för de underordnade objekt som hör till atlasobjektet.

För att använda detta måste HTML-källan implementera JavaScript-funktionen `setFeature(feature)`. Funktionen anropas varje gång atlasobjektet ändras och får atlasobjektet och alla relaterade attribut som ett GeoJSON-objekt av typen Feature.

![bild86](images/entries/15b7c338bb2fa76444929f3c7ae6fd6614018032.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com/)
### Funktion: Stöd för SVG-filer med parametrar i layoutens SVG-bilder
Nu kan du ändra fyllnings- och konturfärger samt konturbredd i SVG-filer med parametrar, som de som medföljer QGIS. Läs mer om sådana SVG-filer i [den här artikeln](http://blog.sourcepole.ch/2011/06/30/svg-symbols-in-qgis-with-modifiable-colors/).

![bild87](images/entries/f9766e2ad952c9a3d4a7fe2ddbdfa20d63b2aff4.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Enklare användning av HTML i etiketter
I QGIS 2.16 anger grundstilmallen för layoutetiketter automatiskt teckensnitt och marginaler så att de stämmer med etikettens inställningar. Du kan välja teckensnitt, marginaler och färger interaktivt och slipper ange dem manuellt med CSS i etikettens HTML-kod.

![bild88](images/entries/d078efbe63f71e8bdf28d476f9da0396f4b7dc0a.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Georeferera utdata från utskriftslayouten
I QGIS 2.16 georefererar kartlayouten automatiskt utdata när formatet medger det, till exempel TIF och PDF.

Det befintliga alternativet för att skapa en världsfil har skilts från kartvalet för georeferering. Nu georefereras utdata alltid när det är möjligt, och en separat världsfil skapas bara om alternativet är markerat.

![bild89](images/entries/e05ee773025d69f028f01ffa15521578be7d3dc3.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Layoutkartor uppdateras automatiskt med stilförinställningar
När en layoutkarta följer en stilförinställning uppdateras den automatiskt varje gång stilen ändras.

Ett nytt alternativ har lagts till i layoutkartans egenskaper, ”Follow visibility preset”, med en kombinationsruta för att välja den aktiva mallen. Alternativet till funktionerna ”lock layers” och ”lock layer styles” skapar en länk till mallen i stället för att bara kopiera dess konfiguration.

När en mall uppdateras hämtar layoutkartan automatiskt den nya konfigurationen om den följer mallen. Med ”lock layers” och ”lock layer styles” sker ingen uppdatering.

![bild90](images/entries/6ef5520185d80b38adcbba6c54e4fbdb6c2584fc.gif)

Funktionen utvecklades av Martin Dobias
## Analysverktyg
### Funktion: Namngivna parametrar i uttryck
I QGIS 2.16 stöder uttrycksmotorn nu namngivna parametrar. I stället för att skriva det svårtolkade uttrycket `clamp(1,2,3)` kan du skriva `clamp( min:=1, value:=2, max:=3)`. Ändringen gör också att du kan byta ordning på argumenten, till exempel `clamp( value:=2, max:=3, min:=1)`.

Namngivna parametrar gör det tydligare vad argumenten till en uttrycksfunktion avser. Det är till hjälp när du senare behöver tolka uttrycket!

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Fler avståndsenheter
Du kan nu välja fler avståndsenheter, bland annat kilometer, yard och engelska mil. Med dessa enheter slipper du räkna om avstånd manuellt, till exempel från fot till engelska mil.

![bild91](images/entries/a550363f123d3bf08bd53fef79dc92559ae8965d.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ändringar i uttryck
- Stöd för beräkningar av typen `date + time` = datum/tid
- Stöd för beräkningarna `date - date`, `time - time` och `datetime - datetime`, som returnerar ett intervall.
- Ny funktion `char()` som returnerar tecknet som motsvarar ett Unicode-värde

### Funktion: Statistik för sträng- och datumfält
Panelen för statistisk sammanfattning kan nu beräkna aggregerad statistik för sträng- och datumfält.

![bild92](images/entries/819559c98282bcf044fae47ddcc00908be3adf69.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Visa kurvpunktens radie i identifieringsverktyget
Om du klickar på en böjd linje med identifieringsverktyget visar QGIS nu radien i verktyget.

![bild93](images/entries/70f085e8494b3f65fd801b79fe6e15fe4ec7f012.png.400x300_q85_crop.webp)

Funktionen utvecklades av Marco Hugentobler
### Funktion: Stöd för aggregering i uttryck
I QGIS 2.16 får uttrycksmotorn stöd för flera typer av aggregeringar, bland annat:
1. Aggregeringar inom det aktuella lagret, till exempel `sum("passengers")`. Stöder underuttryck (`sum("passengers"/2)`), gruppering (`sum("passengers", group_by:="line_segment")`) och valfria filter (`sum("passengers", filter:= "station_class" > 3 )`).
2. Relationsaggregeringar som beräknar ett aggregerat värde för alla matchande underordnade objekt i en relation, till exempel `relation_aggregate('my_relation', 'mean', "some_child_field" )`.
3. En sammanfattande aggregeringsfunktion för beräkningar på andra lager, till exempel `aggregate('rail_station_layer','sum',"passengers")`. Funktionen stöder ett valfritt filter, så att du kan beräkna exempelvis det totala antalet passagerare vid stationerna inom det aktuella atlasobjektet med `aggregate('rail_stations','sum',"passengers", intersects(@atlas_geometry, $geometry ) )`.

I samtliga fall cachelagras beräkningarna i uttryckskontexten, så att de bara behöver göras en gång för varje uppsättning uttrycksutvärderingar.

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Insticksmodulen fTools har ersatts av bearbetningsalgoritmer
fTools är en inbyggd insticksmodul som i många år har tillhandahållit verktygen i QGIS-menyn `Vector`. När QGIS ramverk för bearbetning infördes började fTools innebära dubbelarbete, och många verktyg har förbättrats i sina motsvarigheter i bearbetningsverktyget. Därför har fTools tagits bort från QGIS och motsvarande menyalternativ har lagts till i vektormenyn med hänvisningar till de bearbetningsverktyg som gör samma sak.

![bild94](images/entries/99f9e994013dd63cdbba44a765ae5b5a0595d533.png.400x300_q85_crop.webp)

Funktionen utvecklades av Alex Bruy
## Bearbetning
### Funktion: Ange punktlägen genom att klicka på kartduken
Bearbetningsparametrar som kräver ett punktläge kan nu anges genom att klicka på en plats på kartduken. Tidigare behövde du ange koordinaterna manuellt.

Funktionen utvecklades av Alex Bruy
### Funktion: Stöd för uttryck och variabler
Indata och utdata i algoritmernas dialogrutor stöder nu QGIS-uttryck och variabler.

Funktionen utvecklades av Victor Olaya
### Funktion: Förkonfigurerade algoritmer
Algoritmer med förkonfigurerade parametrar kan nu läggas till i bearbetningsverktygslådan som genvägar till en viss process.

Funktionen utvecklades av Victor Olaya
### Funktion: Skapa en insticksmodul med skriptbaserade algoritmer från verktygslådan
Tidigare behövde du utveckla algoritmerna manuellt och skapa en ny algoritmleverantör för att göra en QGIS-insticksmodul som lade till algoritmer i bearbetningsverktyget. Nu kan du skriva algoritmer som enkla bearbetningsskript och skapa en insticksmodul med dem direkt från bearbetningsverktygslådan. Det kan sedan distribueras som ett vanligt insticksmodul och utökar bearbetningsverktyget när det är aktivt.

Funktionen utvecklades av Victor Olaya
### Funktion: Använd autentiseringshanteraren i PostGIS-relaterade algoritmer
PostGIS-relaterade algoritmer använder nu autentiseringshanteraren i QGIS för att hämta inloggningsuppgifter till PostGIS-databasen.
- Om en autentiseringsmetod har angetts för PostGIS-anslutningen får användaren ange sitt huvudlösenord.
- Om ingen autentiseringsmetod har angetts för anslutningen hämtas inloggningsuppgifterna från cachen. Om de saknas där ombeds användaren ange dem, varefter de sparas i cachen för senare bruk.

Därmed behöver lösenord inte längre lagras i klartext i anslutningsinställningarna för att använda PostGIS-relaterade algoritmer.

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Funktion: Stöd för att skriva tabeller utan geometri
Algoritmen OutputVector stöder nu skrivning av tabeller utan geometri.

Hittills har detta bara införts i algoritmen Refactor Fields, men det kan enkelt utökas till andra attributrelaterade algoritmer.

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Funktion: Fler GRASS-algoritmer i bearbetningsverktygen
I denna utgåva omfattar bearbetningsverktygen i QGIS nu alla [vektor-](https://grass.osgeo.org/grass70/manuals/vector.html), [raster-](https://grass.osgeo.org/grass70/manuals/raster.html) och [bildalgoritmer](https://grass.osgeo.org/grass70/manuals/imagery.html) från GRASS 7. Du kan nu använda fler än 300 algoritmer direkt i QGIS gränssnitt. Hela GRASS 7 finns integrerat i QGIS och du kan kombinera GRASS-algoritmer med andra bearbetningsalgoritmer utan att använda en GRASS 7-databas.

För vissa algoritmer har även enhetstester lagts till, främst för raster och bilder. Det gör det enklare att upptäcka och hantera fel.

Observera att bearbetningsalgoritmerna för GRASS 7 för närvarande bara kan använda och skapa vektorlager i shapefilformat och raster i GeoTIFF-format. Vissa rasteralgoritmer i GRASS 7, närmare bestämt de som hanterar färgtabeller, har också en begränsning som gör att de kopierar rasterlager till tillfälliga kataloger. Beroende på källrastrens storlek kan det behövas en del diskutrymme.

Funktionen utvecklades av [Médéric Ribreux](https://medspx.fr)
## Dataleverantörer
### Funktion: OGR-datauppsättningar öppnas skrivskyddade som standard
Gör det möjligt att redigera shapefiler och Tab-filer samtidigt i QGIS och MapInfo.

Funktionen finansierades av [MEEM (Frankrikes ministerium för hållbar utveckling)](http://www.developpement-durable.gouv.fr/)

Funktionen utvecklades av Even Rouault
### Funktion: Bättre hantering av fält av typen DOMAIN i Postgres
QGIS visar nu rätt domäntyp som fälttyp och kan fastställa domäntypers längd och precision korrekt. Läs mer om DOMAIN-typer i PostgreSQL:s [dokumentation](https://www.postgresql.org/docs/9.1/static/sql-createdomain.html).

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Konfigurera skrivskydd för vektorlager i projektet
Med det här alternativet kan du förhindra att användare oavsiktligt redigerar lager. Gå till `Project properties -> Identify layers` för att ange vilka lager som ska visas skrivskyddade.

![bild101](images/entries/9fce381bdf92bd039a26282a93579d5d5ef22e92.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch/)
### Funktion: Stöd för DB2-databaser
Funktionen utvecklades av David Adler
### Funktion: Uppdatera materialiserade Postgres-vyer i DB Manager
### Funktion: OGR:s FID-attribut visas
QGIS visar nu OGR:s FID som första attribut när det är meningsfullt, till exempel för GPKG och andra databasbaserade drivrutiner.

Funktionen utvecklades av Even Rouault
### Funktion: ArcGIS REST-tjänster för kartor och objekt
QGIS kan nu ansluta till ArcGIS REST-tjänster.

Du kan ansluta till ArcGIS Feature-tjänster (motsvarigheten till WFS i Esris värld) och ArcGIS Map-tjänster (motsvarigheten till WMS). Datakällan gör det möjligt att läsa kartor och vektorlager från dessa tjänster.

Funktionen är särskilt användbar för dem som vill byta från en GIS-miljö från Esri utan att förlora det de redan byggt upp med privata eller offentliga karttjänster. Du kan också ansluta till offentliga tjänster från Esri.

Funktionen finansierades av [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Funktionen utvecklades av [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Funktion: Spara stilar i MS SQL- och Oracle-databaser
Funktionen utvecklades av Jürgen Fischer och Christian Frugard
### Funktion: Byt namn på fält i lager
I QGIS 2.16 kan du byta namn på fält i Postgres-, Oracle-, OGR- och minneslager genom att dubbelklicka på fältnamnet i fönstret för lageregenskaper.

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Grundläggande stöd för Oracle Workspace Manager
Stöd för Oracle Workspace Manager har lagts till vid användning av Oracle-datakällan.

Se <https://github.com/qgis/QGIS/commit/d161612bd216d36dc23ab2307636cf1bc0a36192>

Funktionen finansierades av [ENEL](https://www.enel.com)

Funktionen utvecklades av [Jürgen Fischer för Faunalia](http://faunalia.it)
### Funktion: Omfattande förbättringar av WFS-datakällan
I QGIS 2.16 har WFS-datakällan byggts om, bland annat med stöd för
- Automatisk identifiering av version
- Cachelagring av hämtade objekt på disk
- Hämtning i bakgrunden och stegvis rendering
- Stöd för WFS 1.1 och 2.0
- Sidindelning för WFS 2.0 GetFeature
- Lägg till tester för datakällan
- Stöd för sammanfogningar i WFS 2.0
- URI-parameter med SQL med satserna SELECT / FROM / JOIN / WHERE / ORDER BY
- Hantering av DateTime-fält
- Aktivera som standard \"Begär endast objekt som överlappar kartvyns utbredning\" och kom ihåg inställningen
- Stöd för ytterligare och blandade geometrityper (CurvePolygon, CompoundCurve)
- Större tolerans för WFS-servrar som inte följer standarden

![bild102](images/entries/d69f2cc2fcc59b26d830bb84c82d5e6c9d89beae.png.400x300_q85_crop.webp)

Funktionen finansierades av [Land Information New Zealand och kantonen Zug i Schweiz](http://www.linz.govt.nz/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Generering av standardvärden för PostgreSQL-lager \"precis i rätt tid\"
Uttrycket som används för att generera standardvärden för ett fält i PostgreSQL-databasen visas nu i objektformuläret.

    nextval('serial')
    
Ett nytt alternativ i \"Projektegenskaper\" (fliken \"Datakällor\") gör det möjligt att utvärdera uttrycket innan formuläret öppnas och visar direkt det nya värdet i objektformuläret.

    23
    
Den främsta fördelen är att du nu kan skapa och länka poster i relaterade tabeller innan du sparar data, eftersom primärnyckeln redan finns innan objektet sparas.

![bild103](images/entries/6d4b378f46ee1338b7aa80f15adf2ea8e510909e.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, Schweiz](http://geo.zg.ch/)

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch/)
## QGIS Server
### Funktion: Stöd för markeringar i GetMap och GetPrint
Funktionen finansierades av kantonen Solothurn

Funktionen utvecklades av [Marco Hugentobler, Sourcepole](https://www.sourcepole.com/)
### Funktion: Standardtransformation av geodetiskt datum för servern
Det återstår att gå igenom <https://github.com/qgis/QGIS/commit/70863ecaf0ccfcb538e3892af4b528304b21a0a2> för att få fram detaljerna

Funktionen utvecklades av [Marco Hugentobler (Sourcepole)](https://www.sourcepole.com/)
## Insticksmoduler
### Funktion: Uppdaterad globinsticksmodul
- Uppdatering till OsgEarth 2.8
- Omstrukturering av drivrutinen i QGIS för globrutor
- Omskriven synkroniseringslogik mellan 2D och 3D
- Övergång till en ny geometrikärna
- Stöd för flera bakgrundslager
- Menyer inbäddade i globfönstret
- Oberoende lagerval för globen
- Portering av Mathias Kuhns arbete med masteruppsatsen från QGIS 2.1/OsgEarth 2.4

![bild104](images/entries/f709cc02852b833f459f30431f38f868d69ebfad.jpg.400x300_q85_crop.webp)

Funktionen finansierades av [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Funktionen utvecklades av [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Funktion: Glob: extrudera objekt
Gör det möjligt att extrudera objekt till den tredje dimensionen.

Antingen med ett fast värde eller med ett attribut eller uttryck.

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch)
### Funktion: API: lägg till sidor i vektorlagerets egenskaper
Gör det möjligt att lägga till fler sidor i dialogrutan för vektorlagerets egenskaper.

Det gör att en insticksmoduls inställningar för ett lager kan placeras direkt där de hör hemma, vilket förbättrar användarupplevelsen.

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch)
### Funktion: Glob: vektorstöd
När lager visas på globen bevaras vektordata.

Funktionen finansierades genom ett masterarbete vid UZH

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch)
### Funktion: Glob: vertikal överhöjning för terrängmodeller
Ibland är det helt enkelt trevligt att överdriva storleken.

Funktionen utvecklades av [Matthias Kuhn](http://www.opengis.ch)
## Programmerbarhet
### Funktion: Inbäddade widgetar i lagerträdet
Det går att ange komponenter som ska bäddas in i lagerträdet för enskilda lager i dialogrutan för lageregenskaper (på den nya fliken Teckenförklaring). Syftet är att snabbt komma åt åtgärder som ofta används för ett lager.

Funktionen innehåller en komponent för genomskinlighet. I framtiden kan fler standardkomponenter tillkomma, till exempel för att ställa in filtrering, urval, stil eller annat. API:et låter insticksmoduler registrera egna komponenter, vilket är användbart för domänspecifika insticksmoduler som vill tilldela egna komponenter till lager de hanterar.

![bild105](images/entries/f6cd05f9d927a47543b0c3b1fba740d86a226076.png.400x300_q85_crop.webp)

Funktionen utvecklades av Martin Dobias
### Funktion: Insticksmoduler kan lägga till sidor i vektorlagerets egenskaper
Funktionen utvecklades av [Sandro Mani (Sourcepole)](https://www.sourcepole.com/)
### Funktion: Nya PyQGIS-klasser i 2.16
### Nya kärnklasser
- [QgsComposerNodesItem](https://qgis.org/api/classQgsComposerNodesItem.html) – en abstrakt basklass för layoutelement med generella metoder för nodbaserade former, till exempel polygoner och polylinjer
- [QgsComposerPolygon](https://qgis.org/api/classQgsComposerPolygon.html) – ett layoutelement för polygoner
- [QgsComposerPolyline](https://qgis.org/api/classQgsComposerPolyline.html) – ett layoutelement för polylinjer
- [QgsGroupUngroupItemsCommand](https://qgis.org/api/classQgsGroupUngroupItemsCommand.htmll) – en klass för att ångra gruppering och avgruppering av layoutelement
- [QgsConstWkbSimplifierPtr](https://qgis.org/api/classQgsConstWkbSimplifierPtr.html) – en WKB-läsare som förenklar geometrier löpande
- [QgsAction](https://qgis.org/api/classQgsAction.html) – en hjälpklass som kapslar in en åtgärd baserad på vektorattribut
- [QgsActionManager](https://qgis.org/api/classQgsActionManager.html) – lagrar och hanterar åtgärder som hör till ett lager
- [QgsAggregateCalculator](https://qgis.org/api/classQgsAggregateCalculator.html) – en hjälpklass som beräknar aggregerade värden för ett fält eller uttryck för objekten i ett vektorlager
- [QgsAttributeTableConfig](https://qgis.org/api/classQgsAttributeTableConfig.html) – en behållare för konfiguration av attributtabellen för ett vektorlager
- [QgsDateTimeStatisticalSummary](https://qgis.org/api/classQgsDateTimeStatisticalSummary.html) – beräknar sammanfattande statistik och aggregat för en lista med datum och tider
- [QgsInterval](https://qgis.org/api/classQgsInterval.html) – en representation av intervallet mellan två datum och tider
- [QgsJSONExporter](https://qgis.org/api/classQgsJSONExporter.html) – exporterar QgsFeature-objekt till GeoJSON
- [QgsJSONUtils](https://qgis.org/api/classQgsJSONUtils.html) – hjälpfunktioner för konvertering mellan JSON och GeoJSON
- [QgsRuntimeProfiler](https://qgis.org/api/classQgsRuntimeProfiler.html) – en enkel profilerare som mäter körtiden för olika kodvägar
- [QgsSQLStatement](https://qgis.org/api/classQgsSQLStatement.html) – en hjälpklass för att tolka SQL-satser
- [QgsStringStatisticalSummary](https://qgis.org/api/classQgsStringStatisticalSummary.html) – beräknar sammanfattande statistik och aggregat för en lista med strängar
- [QgsHillshadeRenderer](https://qgis.org/api/classQgsHillshadeRenderer.html) – en renderare som genererar skuggningsmodeller i realtid
- [QgsArrowSymbolLayer](https://qgis.org/api/classQgsArrowSymbolLayer.html) – ett linjesymbollager som visar linjer som pilar
- [QgsNullSymbolRenderer](https://qgis.org/api/classQgsNullSymbolRenderer.html) – en renderare som inte ritar symboler för objekt som standard, men tillåter etiketter och diagram för lagret
- [QgsSimpleMarkerSymbolLayerBase](https://qgis.org/api/classQgsSimpleMarkerSymbolLayerBase.html) – en abstrakt basklass för enkla markörsymbollager. Den skapar symbolernas former men låter underklasserna rita symbolerna.
- [QgsFilledMarkerSymbolLayer](https://qgis.org/api/classQgsFilledMarkerSymbolLayer.html) – ett fyllt markörsymbollager som består av en form som renderas med QgsFillSymbolV2

### Nya gränssnittsklasser
#### Återanvändbara widgetar:
- [QgsMultiEditToolButton](https://qgis.org/api/classQgsMultiEditToolButton.html) – en verktygsknapp som visas intill redigeringskomponenter i attributformulär och styr hur komponenten fungerar och samverkar med formuläret vid flerfältsredigering
- [QgsSearchWidgetToolButton](https://qgis.org/api/classQgsSearchWidgetToolButton.html) – en verktygsknapp som visas intill sökkomponenter i formulär och styr hur komponenten fungerar och hur filtrering och sökning utförs
- [QgsLayerTreeEmbeddedConfigWidget](https://qgis.org/api/classQgsLayerTreeEmbeddedConfigWidget.html) – en komponent för att konfigurera inbäddade komponenter i lagerträdet för ett visst kartlager
- [QgsLayerTreeEmbeddedWidgetProvider](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetProvider.html) – ett leverantörsgränssnitt som implementeras för att lägga till nya typer av inbäddade komponenter i lagerträdet
- [QgsLayerTreeEmbeddedWidgetRegistry](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetRegistry.html) – ett register över komponenter som kan bäddas in i lagerträdsvyn
- [QgsAttributeFormEditorWidget](https://qgis.org/api/classQgsAttributeFormEditorWidget.html) – en komponent som består av en redigeringskomponent och ytterligare komponenter som styr dess beteende i olika lägen
- [QgsComposerItemComboBox](https://qgis.org/api/classQgsComposerItemComboBox.html) – en kombinationsruta som visar element av en viss typ från en layout
- [QgsCompoundColorWidget](https://qgis.org/api/classQgsCompoundColorWidget.html) – en anpassad QGIS-komponent för färgval, med bland annat färghjul, färgrutor och färgplockare
- färghjul för nyansval, färgrutor och en färgprovtagare
- [QgsDockWidget](https://qgis.org/api/classQgsDockWidget.html) – en underklass till QDockWidget med mer detaljerad kontroll över hur komponenten stängs och öppnas
- [QgsFocusWatcher](https://qgis.org/api/classQgsFocusWatcher.html) – ett händelsefilter som bevakar fokusändringar hos ett överordnat objekt
- [QgsGradientStopEditor](https://qgis.org/api/classQgsGradientStopEditor.html) – en interaktiv redigerare för att förhandsvisa en övertoning och flytta färgstoppen längs den
- [QgsMapLayerConfigWidget](https://qgis.org/api/classQgsMapLayerConfigWidget.html) – en panelkomponent som kan visas i panelen för kartstil
- [QgsMapLayerConfigWidgetFactory](https://qgis.org/api/classQgsMapLayerConfigWidgetFactory.html) – en fabriksklass för att skapa för anpassade egenskapssidor för kartlager
- [QgsPanelWidget](https://qgis.org/api/classQgsPanelWidget.html) – basklass för alla komponenter som kan visas som en inbäddad panel
- [QgsPanelWidgetWrapper](https://qgis.org/api/classQgsPanelWidgetWrapper.html) – en panelomslutare för befintliga komponenter vars arvshierarki inte kan ändras, till exempel dialogrutor
- [QgsPanelWidgetStack](https://qgis.org/api/classQgsPanelWidgetStack.html) – en panelstack för att hantera paneler i gränssnittet
- [QgsShortcutsManager](https://qgis.org/api/classQgsShortcutsManager.html) – en klass som innehåller registrerade QAction- och QShortcut-objekt och låter användaren ändra deras kortkommandon
- [QgsTableWidgetItem](https://qgis.org/api/classQgsTableWidgetItem.html) – kan användas som ett vanligt QTableWidgetItem, men tillåter att en särskild roll anges för sortering
- [QgsHillshadeRendererWidget](https://qgis.org/api/classQgsHillshadeRendererWidget.html) – en komponent för att konfigurera terrängskuggningsrenderaren
- [QgsRasterTransparencyWidget](https://qgis.org/api/classQgsRasterTransparencyWidget.html) – en komponent för att styra ett rasterlagers genomskinlighet och relaterade alternativ
- [QgsArrowSymbolLayerWidget](https://qgis.org/api/classQgsArrowSymbolLayerWidget.html) – en komponent för att konfigurera pilsymbollager

#### Återanvändbara dialogrutor:
- [QgsOrganizeTableColumnsDialog](https://qgis.org/api/classQgsOrganizeTableColumnsDialog.html) – en dialogruta för att ordna kolumner i attributtabellen, inklusive att dölja och ordna om dem
- [QgsConfigureShortcutsDialog](https://qgis.org/api/classQgsConfigureShortcutsDialog.html) – en dialogruta för att konfigurera kortkommandon i ett QgsShortcutsManager-objekt
- [QgsNewGeoPackageLayerDialog](https://qgis.org/api/classQgsNewGeoPackageLayerDialog.html) – en dialogruta för att ange parametrar för ett nytt GeoPackage-lager
- [QgsSourceSelectDialog](https://qgis.org/api/classQgsSourceSelectDialog.html) – en generell komponentklass som listar lager som är tillgängliga från en fjärrtjänst

## Viktiga rättelser
### Funktion: QGIS program för betald felrättning
Vi genomförde ännu en omgång betald felrättning, tack vare våra sponsorer och givare! Här följer arbetssammanfattningar från de utvecklare som deltog:
### Nyall Dawson
Här är hela listan, sorterad efter prioritet:
- Rätta trasig projektiv transformering i georefereraren (#14551 – allvarligt)
- Rätta att urval av objekt efter radie misslyckas (#14748 – allvarligt)
- Rätta felaktig areaberäkning för polygoner (#14675 – allvarligt, men mycket osannolikt. Enhetstester lades till för detta gränsfall)
- Rätta layouten för dockningskomponenten (#15011 – allvarligt)
- Rätta krasch i pilsymbollager (ej rapporterad)
- Rätta krasch när en ogiltig koppling skapas (ej rapporterad)
- Rätta att parametriserade SVG-filer inte visas för pilobjekt i layouten (#14997 – hög)
- Klassificeringar av kopplade fält ska bara ta med värden som matchar lagrets objekt (#9051 – hög)
- Använd alltid strängjämförelse i uttryck för strängfält (#13204 – hög)
- Rätta att hemkatalogen läggs till som standardsökväg för SVG-filer och mallar (#14662, #14652, #14883 – hög)
- Rätta krasch vid användning av inverterade polygoner med värmekartsrenderaren (#14968 – hög)
- Spara rasterstilens värden med full precision (#14950 – normal)
- Åtgärder aktiveras inte när ett lager med standardstil läses in (#13910 – normal)
- Ta bort texten ”attributtabell” från dialogrutans titel (#14959 – normal)
- Rätta att komponentfångaren för anpassning inte kan inaktiveras (#9732 – normal)
- Rätta att pilsymbollagrets pilspetsbredd och pilspetshöjd har bytt plats (#15002 – normal)
- Rätta att kopplingar inte återskapas när ett projekt med ogiltiga lager läses in (#10500 – normal)
- Ogiltigförklara kopplingscachen när lagret ändras (#11140 – normal)
- Ge korrekt stöd för kopplingar med virtuella fält (#14820 – normal)
- Rätta att virtuella fält som är beroende av andra virtuella fält ibland inte beräknas (#14939 – normal)
- Rätta att regelbaserade etiketter inte visas när Python-uttrycksfunktioner används (#14985 – normal)
- Uppdatera automatiskt när symbolnivåer ändras i stilpanelen (#14861 – normal)
- Rätta att stilpanelens knapp inte följer panelens tillstånd (#14862 – normal)
- Rätta problem med rendering av SVG-filer med text (#14644, #14794 – normal)
- Se till att fälten som visas för datadefinierade knappar alltid är aktuella (#14809 – normal)
- Rätta att kortkommandot för att zooma in inte kan anges (#14958 – normal)
- Rätta att inverterade polygoner och förskjutningsrenderaren inte tillåter högerklick på poster i teckenförklaringen (#14966 – normal)
- Rätta att renderarna för inverterade polygoner och förskjutning inte visar färghjulet i teckenförklaringens meny (#14967 – normal)
- Lägg till saknade proxyobjekt för teckenförklaringens kryssbeteende i underrenderarna för inverterade polygoner och förskjutning (ej rapporterad)
- Rätta att kopplade attribut inte kan användas i filteruttryck (#13176 – låg)
- Visa WKB-typ i vektorlagrets metadata (ej rapporterad)
- Lägg till saknade funktionsbeskrivningar i lagrets metadata (ej rapporterad)
- Rätta överflödiga felsökningsmeddelanden vid användning av lager med 25D-geometri (ej rapporterad)
- Rätta att vissa komponenter i statusfältet inte kan döljas med anpassningsfunktionen (ej rapporterad)
- Låt stilkomponenten komma ihåg inställningen för direkt tillämpning (ej rapporterad)
- Visa inte meddelanden om villkor när formuläret är i sökläge (ej rapporterad)
- Visa rullningslister för attributformuläret bland identifieringsresultaten (ej rapporterad)
- Gör knappen Tillämpa i stilpanelen alltid aktiverad (ej rapporterad)
- Rätta saknade automatiska uppdateringar från stilpanelen (ej rapporterad)

Jag överförde också ett antal rättningar från Sourcepoles kodförgrening.
### Even Rouault
Här är ärendena som han hanterade under sin tilldelade tid för felrättning i QGIS 2.16.

**Allvarligt/hög:**
- <https://issues.qgis.org/issues/15006>: Krascher i fristående bläddraren
- <https://issues.qgis.org/issues/14876>: WFS-klienten fungerar inte i QGIS master
- <https://issues.qgis.org/issues/13762>: Fel vid åtkomst till extern WMS-server \--WMS-datakälla: Kan inte beräkna utbredningen
- <https://issues.qgis.org/issues/14927>: Problem med sortering i attributtabellen i qgis-rel-dev (regression från 2.14.X)
- <https://issues.qgis.org/issues/15064>: QGIS kraschar för OGR-lager med geometritypen wkbUnknown25D, wkbUnknownM/Z/ZM
- <https://issues.qgis.org/issues/14844>: Projektionen sned Mercator låser sig vid kartrendering
- <https://issues.qgis.org/issues/15047>: ASSERT-fel i QVector\[HTML_REMOVED\]::at: \"index utanför intervallet\" i qgis_attributetabletest (TestQgsAttributeTable)
- <https://issues.qgis.org/issues/15087>: Krasch när det sista segmentet i en sammansatt kurva tas bort

**Normal**
- <https://issues.qgis.org/issues/14965>: WFS-datakällan kopierar objekt vid in- och utzoomning
- <https://issues.qgis.org/issues/14928>: WMS-begäran utan BBOX
- <https://issues.qgis.org/issues/14999>: SpatiaLite-datakällan stöder inte alfanumeriska primärnycklar (tillbakaportering i 2.14)
- <http://hub.qgis.org/issues/15061>: Det går inte att lägga till ett WFS-lager
- <https://issues.qgis.org/issues/15065>: Identifieringen av geometrityp misslyckas under vissa förhållanden
- <https://issues.qgis.org/issues/15066>: OGR identifierar ibland underlager när det saknar relevans (Polygon/CurvePolygon)
- <https://issues.qgis.org/issues/15067>: DXF-export skapar en ogiltig fil
- <https://issues.qgis.org/issues/15081>: Det går inte att rensa geometrin för ett objekt i en shapefil
- Ej rapporterat \[Geometri\] Rätta olika problem med import av Wkb/Wkt

**Övrigt:**
- <https://issues.qgis.org/issues/14981>: Import av shapefil till GeoPackage-databas i DB Manager misslyckas (analys)
- <https://issues.qgis.org/issues/15011>: Bläddrarpanelen går inte att använda (bisektering och analys)
- <https://issues.qgis.org/issues/14909>: Regression: QGIS kraschar när en dockad attributtabell stängs (analys)
- <https://issues.qgis.org/issues/13353>: QGIS och GDAL 2.0.0 (stängt, inga fler åtgärder behövs)
- <https://issues.qgis.org/issues/15053>: WMS med EPSG:31255 är förskjutet (datum=hermannskogel) (analys, troligen en föråldrad PROJ.4-version)

### Sandro Santilli
- <http://hub.qgis.org/issues/14262>: Spill i primärnyckeln vid negativa värden gör att ändringar inte kan sparas
- <http://hub.qgis.org/issues/12228>: Dödläge vid parallell rendering
- <http://hub.qgis.org/issues/11371>: Kartutläggaren kraschar vid gruppering, flyttning, avgruppering och ångring
- <http://hub.qgis.org/issues/14976>: \"make check\" ändrar filer i kodförrådet
- <http://hub.qgis.org/issues/13635>: Olika hantering av ogiltiga geometrier i LTR och master
- <http://hub.qgis.org/issues/13952>: Nodverktyget i QGIS gör att ett annat objekt slumpmässigt snäpps

### Martin Dobias
- Digitalisering: \"Förenkla objekt\" bör inte öppna en dialogruta när inget objekt har klickats på
- Digitalisering: Det är inte självklart hur man avbryter verktygen \"Förenkla objekt\" och \"Rotera objekt\"
- En väg saknas när ett vektorlager läggs till!
- Automatisk spårning misslyckas för geometrier med cirkelbågar
- WMS fungerar inte i master a625eeb (2.15.0-80)
- Python-fel i förkonfigurerade bearbetningsalgoritmer
- GPS registrerar inte punktens geometri utan bara attributvärdena\...
- Stilpanelen: Panelen för genomskinlighet (global genomskinlighet, genomskinlig pixel osv.) fungerar inte för terrängskuggningsrenderaren
- Stilpanelen: Tillbakaknappen och navigeringsspåret saknas när en regel för regelbaserade etiketter redigeras
- Rätta ångra/gör om för regelbaserad rendering och etikettering i stilpanelen
- Rätta uppdateringarna av ångrakomponenten i stilpanelen
- Stilpanelen: Terrängskuggningsrenderarens globala genomskinlighet återställs när symbolinställningarna ändras
- Stilpanelen: Värdena för rasterlagrets renderingsalternativ återställs inte korrekt

### Matthias Kuhn
- Förbättra stabiliteten i QgsMapLayerRegistry
- Bearbetning: Differensalgoritmen ska inte ignorera ogiltiga geometrier som standard
- Rättade några kompatibilitetsproblem med Python 3
- Arbete med att återaktivera OS X-tester (sammanfogades efter utgåva 2.16)
- API-dokumentation
- startup.py körs två gånger
- Förbättringar av användarupplevelsen:
  - Attributtabell: Visa alltid löpande kolumnnummer i rubrikerna
  - Komponenten för referens till relationer: Aktivera bara formulärknappen när ett objekt har angetts
  - Visa objektets id i attributtabellens verktygstips
  - Inledande fokus för komponenter i dialogrutan för inloggningsuppgifter
  - Standardtid innan meddelanden i meddelandefältet försvinner
  - Tillstånd för knappen Lägg till i dialogrutan för val av PostGIS-källa
- Installera saknade rubrikfiler
- Krasch vid avslut
- Katalog för nätverkscache
- Objektformuläret döljs bakom huvudfönstret i Windows
- Offline-redigering: Följ relativa sökvägar
- Offline-redigering: Ändrade attribut hamnar i fel objekt
- Offline-redigering: Krascha inte med rasterlager
- Relationsformuläret växer obegränsat
- Rätta krasch när en stil läses in i lageregenskaperna
- Rätta krasch när en dockad attributtabell stängs
- Rätta den felkonfigurerade standardsökvägen för gpsbabel
- Visa rätt antal objekt för en regel som kräver geometri
- Rätta krasch vid användning av 2,5D-renderaren med ett inkompatibelt lager

{{<content-end >}}
