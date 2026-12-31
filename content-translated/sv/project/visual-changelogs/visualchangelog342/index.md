---
HasBanner: false
draft: false
releaseDate: '2025-02-21'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.42
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.42{#changelog342 }
![](images/projects/b5beabaeef257557086b43ccdceffed3c78d8676.png)

Releasedatum: 2025-02-21

QGIS-projektet presenterar stolt QGIS 3.42, ett betydande steg framåt i utvecklingen av fria och öppna geografiska informationssystem. Versionen bygger vidare på tidigare utgåvor och introducerar nya funktioner och förbättringar som förenklar arbetsflöden och ger användarna bättre stöd för rumslig analys.

Flera förbättringar har gjorts för funktioner som sträcker sig utanför den traditionella kartramen, bland annat för 3D-kartvyer, diagram och profiler. En ny komponent ger en överblick över virtuella punktmoln och underlättar navigeringen i komplexa datamängder. Kartografin har fått större styrmöjligheter genom CSS-baserade etikettegenskaper och utökningar av Python-API:et. Även avancerade datatyper som nät och punktmoln har förbättrats.

En ny uppsättning metadataverktyg har lagts till i bearbetningsverktygslådan tillsammans med flera andra nyheter och förbättringar. Det går också att etikettera pixlar i rasterdata. Layoutverktygen har förbättrats, och QGIS Python-konsol har fått interaktiv hjälp med direkt åtkomst till projektets dokumentation för att underlätta utveckling.

För en snabb överblick över alla nya funktioner kan du se [översiktsvideon på YouTube](https://www.youtube.com/watch?v=v6Ejov4u7xk).

[![](https://img.youtube.com/vi/v6Ejov4u7xk/0.jpg)](https://www.youtube.com/watch?v=v6Ejov4u7xk)

QGIS är ett gemensamt arbete och vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla som frivilligt lägger ned tid och arbete (eller finansierar andra som gör det) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [QGIS.ORG](https://qgis.org) och hjälp till!

QGIS stöds av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns på vår [givarlista](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Vill du bli officiell stödmedlem i projektet finns mer information på sidan om [stödmedlemskap](https://qgis.org/en/site/about/sustaining_members.html). Sponsring av QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och åtgärda fel. En fullständig lista över nuvarande sponsorer finns nedan. Ett stort tack till er alla!

{{<fund type="active" level="flagship" >}}

[Klicka här för att se alla våra stödmedlemmar]({{< ref "/funding/membership/members.md" >}})

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande ger människor möjlighet att skapa ett bättre samhälle för hela mänskligheten.
## Symbolik
### Funktion: Konfigurerbar buffert för symbolers utbredning
I tidigare QGIS-versioner beaktades under vissa förhållanden bara objekt som låg inom kartvyns utbredning vid återgivningen.

Det kunde ge problem med viss symbolik, särskilt vid komplexa geometrigeneratorer. Ett objekt kunde då saknas trots att dess återgivna symbol skulle ha synts i kartvyn, eftersom källobjektet låg utanför.

Om exempelvis ett punktobjekt används för att skapa en buffertpolygon med `buffer(@geometry, 7)` återgavs bufferten inte om punkten låg utanför kartvyn.

En ny inställning för symboler gör det möjligt att lägga en buffert runt kartvyns utbredning. Då kan även dessa objekt inkluderas inom de gränser användaren anger, så att prestanda kan vägas mot behoven vid komplex datavisualisering.

![](images/entries/bf954ba6632135c099f5e5d7f8db594e19dc01a2.png)

Funktionen finansierades av Lantmäteriverket i Finland.

Funktionen utvecklades av [Juho Ervasti](https://github.com/JuhoErvasti)
## Etikettering
### Funktion: Rasteretikettering
QGIS kan nu etikettera rasterpixlar med värden från ett rasterband. Etiketterna registreras i etikettmotorn och omfattas därför av dess konflikthantering och överlappningskontroll. Alternativen omfattar:
- Val av band som värdena hämtas från
- Användning av QgsNumericFormat för att anpassa etiketternas talformat
- Textåtergivaren används och stöder därför buffertar, skuggor med mera
- Etikettprioritet
- Skalberoende synlighet
- Valfri synlighet beroende på pixelstorlek, till exempel visning bara när pixlarna är större än 4 mm
- Styrning av Z-index och läge för att undvika överlappning
- Alternativ för att visa omsamplade värden från angränsande pixlar

![](images/entries/0ac302054a6a0e64bc140f4e7ebd403f0894a634.png)

Funktionen finansierades av kantonen Neuchâtel

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Anpassade tabulatoravstånd för etiketter
Det går att ange en lista med egna tabulatoravstånd för etiketter. Då kan olika avstånd mellan tabulatorstoppen användas.

![](images/entries/fb24a7593018d5732f9e3b64a68912e38d431dd3.png)

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för CSS-egenskapen background i etiketter och textåtergivaren
QGIS stöder nu CSS-egenskaperna background-color och background-image i HTML-etiketter.
- Bakgrunder stöds för blockelement (till exempel `<div>`) och infogade element (till exempel `<span>`).
- För bilder ska CSS anges som background-image: url(xx). Lokala filsökvägar, HTTP-länkar och base64-inbäddat innehåll stöds
- Bakgrunder stöds inte för böjd text
- HTML-bakgrunder återges alltid ovanför eventuella bakgrundsformer för etiketten och nedanför skuggor och buffertar

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för CSS-marginaler för blockelement i HTML-etiketter
QGIS har fått stöd för CSS-egenskaper för marginaler på blockelement i textåtergivaren. Följande gäller:
- Detta är bara tillgängligt för blockelement, till exempel DIV, P och H1–H6.
- På grund av begränsningar i Qt stöds marginaler INTE för span eller annat innehåll som inte är blockelement
- Marginaler kan bara anges i punkter
- Marginaler kan anges med exempelvis ”margin-left: 5pt; margin-right: 10pt” eller ”margin: 5pt 0pt 10pt 0pt”
- Negativa marginaler stöds ENDAST för den nedre marginalen på grund av begränsningar i Qt

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för CSS line-height i HTML-etiketter
QGIS har fått stöd för CSS-egenskapen line-height i HTML-formaterade etiketter.

line-height stöds i punkter eller procent, till exempel ”line-height: 40pt” eller ”line-height: 40%”

Funktionen finansierades av City of Freiburg im Breisgau

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Mesh
### Funktion: Inställningar för nätets återgivningsutbredning
Återgivningsinställningarna för nät innehåller nu ett alternativ för att ange färgrampsåtergivarens minimi- och maximigränser utifrån den aktuella kartvyns utbredning. Gränserna kan låsas till en viss kartvy eller ändras utifrån den aktiva kartvyn, med samma beteende som för rasterlager.

![](images/entries/36f92b26c173dbaddf798eb572e795a1759b2b5e)

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Delaunay-förfining vid nätredigering
Vid nätredigering finns nu ett nytt alternativ för Delaunay-förfining. När en nod läggs till i en nätcell kan angränsande triangulära celler förfinas automatiskt. Algoritmen kontrollerar om kanterna i de angränsande cellerna uppfyller Delaunay-villkoret och vänder annars automatiskt kanterna för att förbättra nätets kvalitet.

![](images/entries/80bfb4d962708d894f5ae8735a8cf19d5de14dad.gif)

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Hantering av datamängdsgrupper för nätlager
Nätlager har nu flexiblare hantering av datamängdsgrupper. Användaren kan lägga till grupper med samma namn i ett nätlager, så länge de inte har samma URI. För att undvika förväxling får dubblettnamnen automatiskt ett tillagt nummer, till exempel ”Original Name_1”.

Användaren kan nu också ta bort datamängdsgrupper från ett nätlager. Bara tillagda grupper som inte hör till den ursprungliga nätfilen kan tas bort. Det förhindrar att ursprungliga data raderas av misstag.

![](images/entries/dc92e7714bf34361837b67c23cd3faf1ea5bb797)

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Urvalsåtgärder för nät
Två nya åtgärder har lagts till för att välja noder i nätlager:
- välj isolerade noder som inte ingår i någon cell
- välj alla noder i nätlagret

Det ger användaren större kontroll över urvalskriterierna för enskilda noder.

![](images/entries/537402aa2d62c6db821d0f6eea457785adfbfc86)

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: Lägen för höjdtilldelning till nya nätnoder
Verktyget ”Digitalisera nätobjekt” har fått en meny där användaren kan välja hur Z-värden tilldelas nya noder. De nya alternativen omfattar:
- Föredra nät, sedan Z-widgeten (interpolerar Z-värdet från nätet om noden ligger i en nätcell, annars används värdet från Z-widgeten)
- Föredra nät, sedan terräng (interpolerar Z-värdet från nätet om noden ligger i en nätcell, annars används terrängvärdet)
- Projektterräng (använder alltid projektterrängens Z-värde)
- Z-widgeten (hämtar alltid Z-värden från widgeten)

Panelen ”Transformera nätnoder” har också fått en knapp som tilldelar markerade noder Z-värden som härletts från projektets terränginställningar.

![](images/entries/134e4b88cb478ff8c1d72fc1eb35cf873e416ab4.png)

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## 3D-funktioner
### Funktion: Felsökningspanel för 3D-vyer
En ny felsökningspanel för 3D-kartvyer samlar alla relevanta felsökningsinställningar på ett ställe.

![](images/entries/b676f80f03eeac81a44dd5d95c21a1dd1d968d42)

Funktionen utvecklades av [Matej Bagar](https://github.com/Withalion)
## Punktmoln
### Funktion: Översikter över virtuella punktmoln i 2D
Standardbeteendet för VPC-återgivning har ändrats. En översikt återges om den finns, och annars återges utbredningarna när man zoomar ut. I stilpanelen kan användaren styra beteendet och växla mellan att återge bara utbredningarna, bara översikten eller en kombination av båda.

![](images/entries/76df45b4beff919f1428f39e13370c5bd48facb1.png)

Funktionen finansierades av Klimadatastyrelsen

Funktionen utvecklades av [Matej Bagar](https://github.com/Withalion)
## Utskriftslayouter
### Funktion: Dubbelklick på ett handtag för en layoutetikett anpassar storleken efter texten
När du dubbelklickar på ett handtag anpassas etikettens storlek exakt efter texten genom att den förstoras eller förminskas. Etikettens motsatta sida ligger kvar. Om du till exempel dubbelklickar på handtaget längst ned till höger flyttas etikettens nedre högra hörn.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Åtgärd vid dubbelklick på layoutobjekt
QGIS API har utökats med en händelse för dubbelklick på objekt i utskriftslayouten. Det gör det möjligt att införa mer avancerade funktioner i framtiden, till exempel redigering av ett objekt genom dubbelklick.

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Förbättrat skapande av layoutobjekt med noder
När former digitaliseras med layoutverktygen har beteendet ändrats för att bättre motsvara de vanliga digitaliseringsverktygen. Användaren kan nu ta bort noder som placerats fel i formen.

![](images/entries/65a754c47bc5d678e9716fc168d3802a96b04a2e.gif)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Tillämpa layoutens sidstorlek på alla sidor
Panelen Sidegenskaper för layouter med flera sidor har fått en ny knapp, ”Tillämpa på alla sidor”, så att användaren enklare kan ändra egenskaper för komplexa layouter.

![](images/entries/17edee9a6187866ed824fe92134f088e32327056)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funktion: Ny kvalitetsparameter för JPG-export från layouten
Bildexportalternativen för JPEG/JPG i utskriftslayouter har fått en ny kvalitetsparameter som ger användaren större kontroll över exporten.

![](images/entries/ddc1fa979771c938ec22dabcadefda2cd79aa96b)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Digitalisering
### Funktion: Markera skärningsplanet för Trimma/förläng
Stilen och beteendet för Trimma/förläng har ändrats för att bättre motsvara verktygen för avancerad digitalisering. Det gör att användaren tydligare ser geometrins gränser.

![](images/entries/afff864bb555fcfba93b700cf4f63c7e2eb65390)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Datahantering
### Funktion: Aktivera fästning i georefereraren
Panelen för avancerad digitalisering och alternativen för fästning har lagts till i georefererarens gränssnitt. Det ger användaren större kontroll över referenspunkterna när datamängder anpassas till varandra.

![](images/entries/5d2403406b6bf2644f6ba0d60a77364dc80b4c7b.png)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
### Funktion: Förbättrat STAC-stöd i hanteraren för datakällor
QGIS STAC-klient bygger vidare på funktionerna som infördes i QGIS 3.40 inom [QEP#300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300) och stöder nu bland annat:
- Sökning i STAC-kataloger i hanteraren för datakällor
- Avancerad filtrering av sökresultat
- Visa eller dölj utbredningarna för sökresultatens objekt i kartvyn
- Markera det valda objektets utbredning

![](images/entries/86d59b6e6bbcafcd505cc6301d26f55b295566db)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Formulär och widgetar
### Funktion: Fler sorteringsalternativ i komponenten för värderelationer
Komponenten för värderelationer har nu fler sorteringsalternativ, bland annat:
- omvänd ordning
- sortera efter ett visst fält

![](images/entries/ea40b733da3f998b83590ce985986cf8438fe2d7)

Funktionen finansierades av Consorzio della Bonifica Renana

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Kopiera och klistra in komponentinställningar vid formulärdesign
En snabbmeny har lagts till i panelen `Tillgängliga widgetar` i dialogrutan för vektorlagrets egenskaper. Den gör det möjligt att kopiera och klistra in widgetinställningar mellan fält i samma lager, mellan fält i olika lager i QGIS-projektet eller mellan fält i lager i olika QGIS-instanser.

![Snabbmeny för kopiering och inklistring](images/entries/copy_paste_widget_configuration)

Funktionen finansierades av Ville de Pully (Schweiz)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Bearbetning
### Funktion: Metadataverktyg i Processing
Nya inbyggda algoritmer har lagts till i bearbetningsverktygslådan för bättre hantering av lagermetadata.
- Kopiera lagermetadata från ett indatalager till ett mållager
- Tillämpa lagermetadata från en QMD-fil
- Exportera lagermetadata till en QMD-fil
- Lägg till en ny historikpost i befintliga lagermetadata
- Uppdatera lagermetadata genom att kopiera de metadatafält som inte är tomma från indatalagret till mållagret. Tomma indatafält lämnar motsvarande fält i mållagret oförändrade
- Ange enkla metadatafält (identifierare, överordnad identifierare, titel, typ, kodning, språk, referenssystem, sammanfattning och avgifter)

![](images/entries/a61da0150028588dafa6e2fb98c0f71d628bdd29.png)

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Uttrycksbaserat innehåll vid hovring i spridningsdiagram
Med nya alternativ för bearbetningsalgoritmen Spridningsdiagram för vektorlager kan användaren vid behov ange text som visas vid hovring med hjälp av QGIS-uttryck.

![](images/entries/43b93ee8f5a7632654207f5d31345ea9a66ec538)

Funktionen utvecklades av [Florian Neukirchen](https://github.com/florianneukirchen)
### Funktion: Alternativ för att inkludera attributen ”layer” och ”path” i verktyget Sammanfoga vektorlager
Verktyget Sammanfoga vektorlager i Processing har fått en ny kryssruta. Den låter användaren välja om attributen layer och path från de enskilda indatalagren ska ingå i det sammanfogade lagret. Alternativet är aktiverat som standard för att bevara bakåtkompatibiliteten.

Funktionen utvecklades av [Nass](https://github.com/lanckmann)
### Funktion: Flytta geometrikontrollen till bearbetningsverktygen
I linje med målen för [QEP#236](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/236), som syftar till att samordna och förena alla metoder för geometri- och topologikontroll, har geometrikontrollen nu integrerats i QGIS bearbetningsverktygslåda.

Algoritmerna har lagts till i kategorierna ”Kontrollera geometrier” respektive ”Fixa geometrier”. Alla har ett enhetligt gränssnitt med ett indatalager och två utdatalager.

Kontrollalgoritmerna ger följande utdata:
- ett lager av samma typ som indatalagret med enbart felaktiga geometrier
- ett punktlager med felens positioner och information om dem (objekt-ID, del, nodnummer med mera)

Korrigeringsalgoritmerna ger följande utdata:
- ett korrigerat lager av samma typ som indatalagret, med objekt som rättats enligt vald metod
- ett punktlager med felens positioner och en rapport om korrigeringen (om den lyckades och ett meddelande om det bearbetade objektet)

![](images/entries/f1b235d2feb5b4fe396603fc0f0bbc039f9321fd.png)

Funktionen finansierades av QGIS (Grant OpenSource 2023) och Oslandia

Funktionen utvecklades av [Jacky Volpes](https://github.com/Djedouas)
### Funktion: Lägg till titlar, axelrubriker och logaritmiska axlar i diagram
Diagramalgoritmerna i avsnittet ”Diagram” i bearbetningsverktygen har fått nya funktioner.

Algoritmerna för spridnings-, stapel- och låddiagram har nu valfria parametrar för diagramtitlar och axelrubriker. Om axelrubrikerna är tomma används fältnamnen som standard.

Om du anger ett enda blanksteg visas ingen axelrubrik, vilket återställer det tidigare beteendet.

Spridningsdiagram stöder nu också logaritmisk skala på endera axeln.

![](images/entries/5c84aa9c7e5fc0f4dcf6ba72b6f721a10380777a)

Funktionen utvecklades av [Florian Neukirchen](https://github.com/florianneukirchen)
### Funktion: Algoritm för rasterzoners minimi- och maximivärden
En ny algoritm extraherar punktobjekt som motsvarar de minsta och största pixelvärdena inom polygonzoner.

För varje enskild zon i ett polygonlager innehåller utdata ett punktobjekt för rastervärdets minimum och ett för dess maximum.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Algoritm för att extrahera minimi- och maximipixlar från raster
En ny algoritm extraherar extremvärdena, minimum och maximum, från ett angivet band i indatarasterlagret.

Utdata är ett vektorlager med punktobjekt för de valda extremvärdena, placerade i mitten av respektive pixel.

Om flera pixlar i rastret har samma minimi- eller maximivärde tas bara en av dem med i utdata.

Algoritmen använder en rasteriterator för att vara effektiv även för mycket stora raster och behöver inte läsa in hela rastret i minnet

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ny algoritm för att skapa bilder av höjdprofiler
En ny bearbetningsalgoritm kan skapa bilder av höjdprofiler. Den kan användas i modeller för att effektivt generera höjdprofiler för flera kurvor.

![](images/entries/e1ed046394798d715f1f08a00bc0233668b860b9)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Ny nätalgoritm för att omvandla ytor till polygoner
En ny bearbetningsalgoritm för nätdataset exporterar en yta i nätet som en MultiPolygon.

![](images/entries/9c057e645861d7ac5f6e83128845095e60c9cf35)

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Profilplottar
### Funktion: Egen tolerans för vektorlager
Användaren kan ange en egen tolerans genom egenskapen `custom tolerance` i lagrets höjdegenskaper. När den anges åsidosätter den den globala toleransparametern i panelen Höjdprofil.

![](images/entries/235450d3d9a4e73de42c567c3fc7120b31b5185f)

Funktionen utvecklades av [Jean Felder](https://github.com/ptitjano)
## Dataleverantörer
### Funktion: Kör SQL från lagrets snabbmeny
Användaren kan nu köra SQL direkt mot lager som stöds via projektets lagerförteckning.

![](images/entries/17dd1deefc986be713c4c6b007ed345dbde449d2)

Funktionen utvecklades av [Jürgen Fischer](https://github.com/jef-n)
### Funktion: Postgres-rasterprovider – spara rasterstil i databasen
Den här ändringen gör det möjligt att spara rasterstilar i en PostGIS-databas.

Funktionen finansierades av Ocean Winds.

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
### Funktion: PostgreSQL/PostGIS-dataleverantör – dölj rasteröversikter
Ett alternativ för PostGIS-anslutningar gör det möjligt att dölja tabeller med rasteröversikter i webbläsaren. Listan över dessa tabeller hämtas från PostGIS-vyn raster_overviews.

![](images/entries/401532722-4fab3810-07d9-453e-beb0-9efe1e397bfd)

Funktionen finansierades av Ocean Winds.

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Insticksmoduler
### Flerradiga tabellkommentarer i databashanteraren
Tabellkommentarer i databashanteraren kan nu innehålla flera rader (QLineEdit ersätts med QTextEdit). Ett mindre fel där kommentaren inte uppdaterades korrekt när fönstret ”Tabellegenskaper” öppnades en andra gång har också rättats.

![](images/entries/395182951-bffa7117-bc19-41a6-952a-adc0ed6187ae)

![](images/entries/395182959-9b082901-56a7-4465-ba46-d1c6c10b896a)

Funktionen finansierades av Ocean Winds.

Funktionen utvecklades av [Jan Caha](https://github.com/JanCaha)
## Programmerbarhet
### Funktion: Gör klassen QgsGeos tillgänglig i PyQGIS
GEOS-specifika funktioner som inte exponeras via basklassen QgsGeometryEngine är nu direkt tillgängliga via den nya klassen QgsGeos.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Gör Z- och M-värden tillgängliga via QgsGeometry.as\_numpy()
I tidigare QGIS-versioner returnerade metoden `QgsGeometry.as_numpy()` endast koordinater med XY-värden.

I den här versionen har `as_numpy` ändrats så att koordinater för geometrier med Z- och/eller M-värden returneras som xyz, xym respektive xyzm.

Funktionen utvecklades av [Till Frankenbach](https://github.com/merydian)
### Funktion: Interaktiv hjälp i Python-konsolen
När du trycker på F1 i Python-konsolen öppnar QGIS automatiskt den API-sida som motsvarar:
- markerad text, om sådan finns, eller
- ordet vid muspekaren (om det är aktiverat i inställningarna, se nedan), eller
- ordet vid textmarkören

Dokumentationen öppnas i det nya dokumentationsavsnittet i panelen Felsöknings- och utvecklingsverktyg. Där får utvecklare enkel tillgång till API-dokumentationen för aktuella kodobjekt direkt i programmet.

Ytterligare QGIS-inställningar har också lagts till så att utvecklare enklare kan anpassa beteendet till sina arbetsflöden.

![](images/entries/e5590d57719aa11a7cdefd0014fa56ea830c535c.png)

Funktionen utvecklades av [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault (Spatialys)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Tillåt ytterligare fält i inloggningsuppgifter för molnlagringsanslutningar (eller kanske mer allmänt för GDAL) | [#60174](https://github.com/qgis/QGIS/issues/60174) | [GDAL PR 11699](https://github.com/OSGeo/gdal/pull/11699) | Ej tillämpligt |
| Lägg till metoden geometryColumnName() för WFS- och OAPIF-leverantörer | [#60055](https://github.com/qgis/QGIS/issues/60055) | [PR #60191](https://github.com/qgis/QGIS/pull/60191) | Ej tillämpligt |
| OAPIF: CQL-filteruttrycket för lagret används inte i begäran | [#60092](https://github.com/qgis/QGIS/issues/60092) | Inget fel |  |
| Lägg till stöd för export till och konvertering till .gpkg.zip-filer | [#59959](https://github.com/qgis/QGIS/issues/59959) | [PR #60202](https://github.com/qgis/QGIS/pull/60202) | Ej tillämpligt |
| WMS-T med tidsvärdet YYYY | [#60264](https://github.com/qgis/QGIS/issues/60264) | [PR #60290](https://github.com/qgis/QGIS/pull/60290) | [PR #60307](https://github.com/qgis/QGIS/pull/60307) |
| GDAL-verktyget Beskär raster med lagermask misslyckas för GeoPackage-lager med diakritiska tecken i namnet | [#59573](https://github.com/qgis/QGIS/issues/59573) | Ytlig undersökning |  |
| webconnections-XML är ogiltig eftersom ett namnrymdsprefix saknas | [#60242](https://github.com/qgis/QGIS/issues/60242) | [PR #60293](https://github.com/qgis/QGIS/pull/60293) | [PR #60353](https://github.com/qgis/QGIS/pull/60353) |
| Datakällan stöds inte när GDAL AWS S3-rasterlager läggs till med inloggningsuppgifter | [#60288](https://github.com/qgis/QGIS/issues/60288) | [GDAL Commit 4d2e65347ee0207328b14753ee2ea5628ced7d17](https://github.com/OSGeo/gdal/commit/4d2e65347ee0207328b14753ee2ea5628ced7d17) | Ej tillämpligt |
| Skapa shapefillager: tillåt booleska fält | [#60324](https://github.com/qgis/QGIS/issues/60324) | [PR #60327](https://github.com/qgis/QGIS/pull/60327) | [PR #60332](https://github.com/qgis/QGIS/pull/60332) |
| [cleanup] Minska antalet hårdkodade strängar för lagertyper genom att använda QgsMapLayerFactory::typeToString() | Ingen | [PR #60360](https://github.com/qgis/QGIS/pull/60360) | Ej tillämpligt |
| Lägg till rasterlager: ta inte med inloggningsuppgifter i lagernamnet | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60380](https://github.com/qgis/QGIS/pull/60380) | [PR #60387](https://github.com/qgis/QGIS/pull/60387) |
| QgsMapLayer::publicSource(): dölj eller ta bort GDAL:s inloggningsuppgifter | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60384](https://github.com/qgis/QGIS/pull/60384) | [PR #60400](https://github.com/qgis/QGIS/pull/60400) |
| QgsLayoutExporter: undvik att skriva ut GDAL-felmeddelandet ”ERROR 6: The PNG driver does not support update access to existing datasets.” | [PR #60208](https://github.com/qgis/QGIS/pull/60208) | [GDAL PR 11708](https://github.com/OSGeo/gdal/pull/11708) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funktion: Felrättningar av Alessandro Pasotti (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| En semikolon efter en anpassad SQL-fråga gör att QGIS skapar ett felaktigt lager | [#56993](https://github.com/qgis/QGIS/issues/56993) | [PR #60209](https://github.com/qgis/QGIS/pull/60209) | [PR #60230](https://github.com/qgis/QGIS/pull/60230) |
| QGIS Server följer inte datumtransformationen | [#60216](https://github.com/qgis/QGIS/issues/60216) | [PR #60239](https://github.com/qgis/QGIS/pull/60239) | [PR #60302](https://github.com/qgis/QGIS/pull/60302) |
| [OGR] Rätta transaktionsbaserad redigering för GPKG/SQLite | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | Nej |
| QGIS Server: Standardtoleransen för GetFeatureInfo kan vara för liten för linje- och punktobjekt | [#59818](https://github.com/qgis/QGIS/issues/59818) | [PR #60243](https://github.com/qgis/QGIS/pull/60243) | [PR #60259](https://github.com/qgis/QGIS/pull/60259) |
| Åtgärden Uppdatera saknas för WFS-lager utan geometri | [#60185](https://github.com/qgis/QGIS/issues/60185) | [PR #60266](https://github.com/qgis/QGIS/pull/60266) | [PR #60271](https://github.com/qgis/QGIS/pull/60271) |
| QGIS Server OGC: Inställningen ”Använd attributformulärets inställningar i GetFeatureInfo-svaret” ignoreras i GML-utdata | [#59355](https://github.com/qgis/QGIS/issues/59355) | [PR #60281](https://github.com/qgis/QGIS/pull/60281) | Nej |
| Det första fältet i attributtabellen töms vid markering när komponenttypen Datum/tid används | [#60223](https://github.com/qgis/QGIS/issues/60223) | Kan inte återskapa felet | Nej |
| Hanteraren för datakällor upprättar alla PostgreSQL-anslutningar vid start | [#60018](https://github.com/qgis/QGIS/issues/60018) | [PR #60319](https://github.com/qgis/QGIS/pull/60319) | [PR #60326](https://github.com/qgis/QGIS/pull/60326) |
| Virtuella lager med JOIN på PostGIS-lager fungerar inte längre | [#60104](https://github.com/qgis/QGIS/issues/60104) | Kan inte återskapa felet | Nej |
| Aktivering av OpenCL-acceleration ger oförutsägbart beteende vid rasteroperationer | [#60077](https://github.com/qgis/QGIS/issues/60077) | [PR #60339](https://github.com/qgis/QGIS/pull/60339) | [PR #60347](https://github.com/qgis/QGIS/pull/60347) |
| QGIS Server OGC: Visningsnamnet saknas i GetFeatureInfo-svaret i JSON/GML | [#59353](https://github.com/qgis/QGIS/issues/59353) | [PR #60343](https://github.com/qgis/QGIS/pull/60343) | Nej |
| Källgeometrin MultiPolygon läses in som Polygon i MapInfo TAB-format | [#60396](https://github.com/qgis/QGIS/issues/60396) | [PR #60410](https://github.com/qgis/QGIS/pull/60410) | Nej |
| Geometrikontrollen godtar ogiltiga polygoner | [#60464](https://github.com/qgis/QGIS/issues/60464) | Kan inte återskapa felet | Nej |
| Etiketter med decimalvärden använder inte lokala inställningar när decimaler används i ett textuttryck | [#60440](https://github.com/qgis/QGIS/issues/60440) | Osäkert om detta är ett fel, öppet för diskussion [PR #60479](https://github.com/qgis/QGIS/pull/60479) | Nej |
| Nya anslutningar till OGC-tjänster låser sig i profiler med PostGIS-anslutningar | [#60335](https://github.com/qgis/QGIS/issues/60335) | [PR #60495](https://github.com/qgis/QGIS/pull/60495) | Att göra |
| [Regression] OGC Features API-begäranden skickar inte Authorization-huvudet i v3.40.3 | [#60473](https://github.com/qgis/QGIS/issues/60473) | [PR #60511](https://github.com/qgis/QGIS/pull/60511) | Att göra |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Julien Cabieces (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Qt6: Migreringsskriptet tvingar fram Qt-moduler som inte omfattas av qgis.PyQt | [#59351](https://github.com/qgis/QGIS/issues/59351) | [PR #60280](https://github.com/qgis/QGIS/pull/60280) | [PR #60298](https://github.com/qgis/QGIS/pull/60298) |
| Det går inte att skapa zip-filer eller exportera till PDF/bild | [#59911](https://github.com/qgis/QGIS/issues/59911) | Inget fel | Ej tillämpligt |
| QgisVectorLayerEditUtils addTopologicalPoints orsakar överlappningar | [#58350](https://github.com/qgis/QGIS/issues/58350) | Inget fel | Ej tillämpligt |
| QGIS bör aldrig fråga PostGIS/WMS/WFS eller andra anslutningar efter data om användaren inte uttryckligen begär det | [#58303](https://github.com/qgis/QGIS/issues/58303) | Kan inte återskapa felet | Ej tillämpligt |
| Maskering av etiketter fungerar inte med regelbaserad etikettering | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60325](https://github.com/qgis/QGIS/pull/60325) | [PR #60458](https://github.com/qgis/QGIS/pull/60458) |
| [Clang] Ta bort vissa varningar om utfasade funktioner | Ej rapporterat | [PR #60428](https://github.com/qgis/QGIS/pull/60428) | Ej tillämpligt |
| Etikettmask i GeoPackage | [#59245](https://github.com/qgis/QGIS/issues/59245) | Kan inte återskapa felet | Ej tillämpligt |
| QMS-insticksmodulen kraschar i master | [#60286](https://github.com/qgis/QGIS/issues/60286) | [PR #60363](https://github.com/qgis/QGIS/pull/60363) | Ej tillämpligt |
| En utfasad SIP-annotering får QGIS att krascha | Orapporterat SIP-problem | [SIP PR #67](https://github.com/Python-SIP/sip/pull/67) | Ej tillämpligt |
| Maskering av etiketter fungerar inte med regelbaserad etikettering | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60490](https://github.com/qgis/QGIS/pull/60490) | [PR #60509](https://github.com/qgis/QGIS/pull/60509) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Jacky Volpes (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Regelbaserad symbolik sorterar efter alla fält i teckenförklaringen när bara alternativet för länkade kartor är markerat | [#60383](https://github.com/qgis/QGIS/issues/60383) | [PR #60536](https://github.com/qgis/QGIS/pull/60536) |  |
| Rätta felaktiga överlappningsresultat för QgsRange-objekt och underklasser (heltalsintervall, datumintervall med mera) | inte rapporterat | [PR #60139](https://github.com/qgis/QGIS/pull/60139) | [PR #60532](https://github.com/qgis/QGIS/pull/60532) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Nyall Dawson (North Road)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Rätta minnesläckor i koden som läser in lagerdefinitioner | inte rapporterat | [PR #60650](https://github.com/qgis/QGIS/pull/60650) | Väntar |
| Rätta att datadefinierade åsidosättningar ignoreras i teckenförklaringens textformat | [#60628](https://github.com/qgis/QGIS/issues/60628) | [PR #60632](https://github.com/qgis/QGIS/pull/60632) | Väntar |
| Rätta normaliseringskonstanten i den kvartiska kärnfunktionen | [#60616](https://github.com/qgis/QGIS/issues/60616) | [PR #60631](https://github.com/qgis/QGIS/pull/60631) | [PR #60633](https://github.com/qgis/QGIS/pull/60633) |
| Rätta felaktig kompilering av ”field IN (...) or field NOT IN (...)” | inte rapporterat | [PR #60630](https://github.com/qgis/QGIS/pull/60630) | Ej tillämpligt |
| Flera rättningar av minnesläckor | inte rapporterat | [PR #60629](https://github.com/qgis/QGIS/pull/60629) | [PR #60651](https://github.com/qgis/QGIS/pull/60651) |
| [stac] Anpassa fler delar av API:et till unique_ptr | inte rapporterat | [PR #60627](https://github.com/qgis/QGIS/pull/60627) | Ej tillämpligt |
| Rätta långsam återgivning av rasterbildsmarkören | [#51273](https://github.com/qgis/QGIS/issues/51273) | [PR #60604](https://github.com/qgis/QGIS/pull/60604) | För riskabelt |
| Rätta låsning när lager i ett projekt med många lager har sammanfogningar till samma lager | [#55026](https://github.com/qgis/QGIS/issues/55026) | [PR #60577](https://github.com/qgis/QGIS/pull/60577) | Väntar |
| Rätta att programmet blir långsamt när många frågor visas i panelen för nätverks- och databasloggar | inte rapporterat | [PR #60576](https://github.com/qgis/QGIS/pull/60576) | [PR #60583](https://github.com/qgis/QGIS/pull/60583) |
| Rätta återgivningsordningen för symbollager i undersymboler för fylld markör, fylld linje och pil | inte rapporterat | [PR #60575](https://github.com/qgis/QGIS/pull/60575) | [PR #60613](https://github.com/qgis/QGIS/pull/60613) |
| Markörformen rombstjärna är inte sluten | inte rapporterat | [PR #60574](https://github.com/qgis/QGIS/pull/60574) | [PR #60579](https://github.com/qgis/QGIS/pull/60579) |
| Rätta bildfel vid återgivning av fylld linjesymbol | [#59689](https://github.com/qgis/QGIS/issues/59689) | [PR #60554](https://github.com/qgis/QGIS/pull/60554) | [PR #60578](https://github.com/qgis/QGIS/pull/60578) |
| Rätta kryssrutekomponenten för sökning i booleska fält | [#60152](https://github.com/qgis/QGIS/issues/60152) | [PR #60552](https://github.com/qgis/QGIS/pull/60552) | [PR #60558](https://github.com/qgis/QGIS/pull/60558) |
| [processing] Använd värdet i matrisredigerarens panel om den är öppen | [#60442](https://github.com/qgis/QGIS/issues/60442) | [PR #60551](https://github.com/qgis/QGIS/pull/60551) | [PR #60556](https://github.com/qgis/QGIS/pull/60556) |
| [processing] Rätta undantag när algoritmen saknar utdatalager | inte rapporterat | [PR #60550](https://github.com/qgis/QGIS/pull/60550) | [PR #60560](https://github.com/qgis/QGIS/pull/60560) |
| Rätta koordinatvisningen i statusfältet när projektet saknar referenssystem | [#56954](https://github.com/qgis/QGIS/issues/56954) | [PR #60549](https://github.com/qgis/QGIS/pull/60549) | [PR #60561](https://github.com/qgis/QGIS/pull/60561) |
| Rättningar för lager med sammansatt referenssystem | [#55173](https://github.com/qgis/QGIS/issues/55173) | [PR #60548](https://github.com/qgis/QGIS/pull/60548) | [PR #60557](https://github.com/qgis/QGIS/pull/60557) |
| [oracle] Rätta tillägg av objekt med null-attribut | inte rapporterat | [PR #60540](https://github.com/qgis/QGIS/pull/60540) | [PR #60566](https://github.com/qgis/QGIS/pull/60566) |
| [ams] Rätta krasch när lager-ID:n inte är sekventiella | [#60483](https://github.com/qgis/QGIS/issues/60483) | [PR #60520](https://github.com/qgis/QGIS/pull/60520) | [PR #60538](https://github.com/qgis/QGIS/pull/60538) |
| Rätta inklistring av osparade ändringar som tillfälliga arbetslager | [#38913](https://github.com/qgis/QGIS/issues/38913) | [PR #60474](https://github.com/qgis/QGIS/pull/60474) | För riskabelt |
| Mer beskrivande felmeddelanden vid uttryckstolkning när en funktion saknas | inte rapporterat | [PR #60472](https://github.com/qgis/QGIS/pull/60472) | [PR #60475](https://github.com/qgis/QGIS/pull/60475) |
| Rätta att ritareffekter ibland ger taggig återgivning | inte rapporterat | [PR #60453](https://github.com/qgis/QGIS/pull/60453) | [PR #60468](https://github.com/qgis/QGIS/pull/60468) |
| Ytterligare rättningar av användningen av inbäddade data för SVG-innehåll | [#60427](https://github.com/qgis/QGIS/issues/60427) | [PR #60448](https://github.com/qgis/QGIS/pull/60448) | [PR #60452](https://github.com/qgis/QGIS/pull/60452) |
| Rätta möjliga krascher när målgruppen för infogning i lagerträdet tas bort | inte rapporterat | [PR #60446](https://github.com/qgis/QGIS/pull/60446) | [PR #60449](https://github.com/qgis/QGIS/pull/60449) |
| Använd aktuell storlek när en rektangulär textanteckning byter till läget fast storlek | [#59189](https://github.com/qgis/QGIS/issues/59189) | [PR #60424](https://github.com/qgis/QGIS/pull/60424) | [PR #60451](https://github.com/qgis/QGIS/pull/60451) |
| Rätta kraschen i textåtergivaren när ett enda ord radbryts i en liten rektangel | [#60256](https://github.com/qgis/QGIS/issues/60256) | [PR #60423](https://github.com/qgis/QGIS/pull/60423) | [PR #60450](https://github.com/qgis/QGIS/pull/60450) |
| [sensorthings] Tillåt MultiDatastreams som mål för expansion | [#59531](https://github.com/qgis/QGIS/issues/59531) | [PR #60420](https://github.com/qgis/QGIS/pull/60420) | [PR #60426](https://github.com/qgis/QGIS/pull/60426) |
| [sensorthings] Rätta att dataleverantören inte fungerar med OAuth2-konfigurationsmetoden | [#60407](https://github.com/qgis/QGIS/issues/60407) | [PR #60419](https://github.com/qgis/QGIS/pull/60419) | [PR #60425](https://github.com/qgis/QGIS/pull/60425) |
| [sensorthings] Tillåt bara att expansion tas bort i slutet av tabellen | [#59532](https://github.com/qgis/QGIS/issues/59532) | [PR #60403](https://github.com/qgis/QGIS/pull/60403) | [PR #60405](https://github.com/qgis/QGIS/pull/60405) |
| [sensorthings] Ta bort alternativet för grundläggande autentisering | [#59721](https://github.com/qgis/QGIS/issues/59721) | [PR #60376](https://github.com/qgis/QGIS/pull/60376) | [PR #60421](https://github.com/qgis/QGIS/pull/60421) |
| [sensorthings] Tillhandahåll geometri för Datastream-entiteter | [#59525](https://github.com/qgis/QGIS/issues/59525) | [PR #60375](https://github.com/qgis/QGIS/pull/60375) | För riskabelt |
| [sensorthings] Dölj proxyfält för intervallfält i filterbyggaren | [#59528](https://github.com/qgis/QGIS/issues/59528) | [PR #60374](https://github.com/qgis/QGIS/pull/60374) | [PR #60457](https://github.com/qgis/QGIS/pull/60457) |
| [sensorthings] Erbjud geometrityper som inte är polygoner för multidatastreams | [#59719](https://github.com/qgis/QGIS/issues/59719) | [PR #60373](https://github.com/qgis/QGIS/pull/60373) | För riskabelt |
| [sensorthings] Tillåt inte expansion tillbaka till den ursprungliga objekttypen | [#59722](https://github.com/qgis/QGIS/issues/59722) | [PR #60372](https://github.com/qgis/QGIS/pull/60372) | [PR #60398](https://github.com/qgis/QGIS/pull/60398) |
| Uppdatera kartvyns lager när ett lager blir rumsligt | [#59723](https://github.com/qgis/QGIS/issues/59723) | [PR #60371](https://github.com/qgis/QGIS/pull/60371) | För riskabelt |
| Säkerställ att etikettplaceringarna är deterministiska | inte rapporterat | [PR #60369](https://github.com/qgis/QGIS/pull/60369) | [PR #60388](https://github.com/qgis/QGIS/pull/60388) |
| Ta bort en överflödig inställning av lagerkontext för vektorer | [#60112](https://github.com/qgis/QGIS/issues/60112) | [PR #60367](https://github.com/qgis/QGIS/pull/60367) | För riskabelt |
| Använd en teckensnittsknapp i anteckningswidgetar i stället för hela widgeten för textformat | inte rapporterat | [PR #60354](https://github.com/qgis/QGIS/pull/60354) | [PR #60368](https://github.com/qgis/QGIS/pull/60368) |
| Rätta felet att fel HTML för anteckningar visas när användaren växlar mellan dem | inte rapporterat | [PR #60333](https://github.com/qgis/QGIS/pull/60333) | [PR #60365](https://github.com/qgis/QGIS/pull/60365) |
| Låt PROJ transformera begränsningsrutan | [#59821](https://github.com/qgis/QGIS/issues/59821) | [PR #60331](https://github.com/qgis/QGIS/pull/60331) | [PR #60439](https://github.com/qgis/QGIS/pull/60439) |
| Rätta logiken för förloppsuppdateringar i PDAL-indexeringsuppgiften | inte rapporterat | [PR #60312](https://github.com/qgis/QGIS/pull/60312) | [PR #60315](https://github.com/qgis/QGIS/pull/60315) |
| Rätta hanteringen av flera tabulatorer i följd vid HTML-textåtergivning | [#60098](https://github.com/qgis/QGIS/issues/60098) | [PR #60299](https://github.com/qgis/QGIS/pull/60299) | [PR #60422](https://github.com/qgis/QGIS/pull/60422) |
| Blockera uttryckligen initQgis och exitQgis inifrån programmet | [#60025](https://github.com/qgis/QGIS/issues/60025) | [PR #60297](https://github.com/qgis/QGIS/pull/60297) | För riskabelt |
| Rätta en möjlig men osannolik krasch i algoritmen för konkava höljen | [#59778](https://github.com/qgis/QGIS/issues/59778) | [PR #60296](https://github.com/qgis/QGIS/pull/60296) |  |
| Fånga transformationsfel i QgsWFSProvider::getCapabilities | [#60622](https://github.com/qgis/QGIS/issues/60622) | [PR #60653](https://github.com/qgis/QGIS/pull/60653) | Väntar |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com/)
### Funktion: Felrättningar av Alexander Bruy (QCooperative)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Zonhistogrammet ger oanvändbara resultat om indatarastret har många decimaler | [#30822](https://github.com/qgis/QGIS/issues/30822) | [PR#60212](https://github.com/qgis/QGIS/pull/60212) | [PR#60234](https://github.com/qgis/QGIS/pull/60234) |
| PyQGIS/Processing: QgsProcessingParameterMapLayer tar inte hänsyn till QgsProcessing.TypeVector | [#56344](https://github.com/qgis/QGIS/issues/56344) | [PR#60213](https://github.com/qgis/QGIS/pull/60213) | [PR#60305](https://github.com/qgis/QGIS/pull/60305) |
| ”Lagernamn” är egentligen lagertitel | [#28857](https://github.com/qgis/QGIS/issues/28857) | [PR#60215](https://github.com/qgis/QGIS/pull/60215) | Nej |
| WMS-lager som läggs till via datapanelen ignorerar bildformatsinställningarna och använder PNG som standard | [#57666](https://github.com/qgis/QGIS/issues/57666) | [PR#60221](https://github.com/qgis/QGIS/pull/60221) | [PR#60309](https://github.com/qgis/QGIS/pull/60309) |
| Det verkar finnas ett problem med hur algoritmen för att sammanfoga punktmoln fungerar i modellbyggaren | [#57550](https://github.com/qgis/QGIS/issues/57550) | [PR#60236](https://github.com/qgis/QGIS/pull/60236) | [PR#60304](https://github.com/qgis/QGIS/pull/60304) |
| TypeError: unsupported operand type(s) for +: 'Modifier' and 'Key' | [#60063](https://github.com/qgis/QGIS/issues/60063) | [PR#60289](https://github.com/qgis/QGIS/pull/60289) | [PR#60294](https://github.com/qgis/QGIS/pull/60294) |
| Algoritmerna ”TIN-interpolering” och ”IDW-interpolering” skapar alltid ett ASCII-grid-raster (AAIGrid) oavsett utdatafilens filändelse | [#56653](https://github.com/qgis/QGIS/issues/56653) | [PR#60320](https://github.com/qgis/QGIS/pull/60320) | [PR#60351](https://github.com/qgis/QGIS/pull/60351) |
| När en scenanslutning redigeras skapas i stället en ny scenanslutning | [#57570](https://github.com/qgis/QGIS/issues/57570) | [PR#60321](https://github.com/qgis/QGIS/pull/60321) | [PR#60329](https://github.com/qgis/QGIS/pull/60329) |
| Problem med SQL-körning i SpatiaLite | [#53904](https://github.com/qgis/QGIS/issues/53904) | [PR#60337](https://github.com/qgis/QGIS/pull/60337) | [PR#60348](https://github.com/qgis/QGIS/pull/60348) |
| Markerat underobjekt i en sammanfogning räknas inte för redigering | [#29709](https://github.com/qgis/QGIS/issues/29709) | [PR#60338](https://github.com/qgis/QGIS/pull/60338) | [PR#60356](https://github.com/qgis/QGIS/pull/60356) |
| Bearbetningsverktyget Exportera lagerinformation föreslår lagret Anteckningar som indata trots att det inte stöds | [#49010](https://github.com/qgis/QGIS/issues/49010) | [PR#60341](https://github.com/qgis/QGIS/pull/60341) | [PR#60460](https://github.com/qgis/QGIS/pull/60460) |
| Lägg till alternativ för att skriva BIGTIFF i georefereraren | [#47362](https://github.com/qgis/QGIS/issues/47362) | [PR#60344](https://github.com/qgis/QGIS/pull/60344) | Nej |
| Omsamplingsinställningar för raster tillämpas inte när en stil importeras | [#56771](https://github.com/qgis/QGIS/issues/56771) | [PR#60358](https://github.com/qgis/QGIS/pull/60358) | [PR#60377](https://github.com/qgis/QGIS/pull/60377) |
| När man byter tillbaka från ihålig skalstock till boxstil återställs inte fyllningspenseln | [#37413](https://github.com/qgis/QGIS/issues/37413) | [PR#60430](https://github.com/qgis/QGIS/pull/60430) | [PR#60471](https://github.com/qgis/QGIS/pull/60471) |
| Fel vid skrivning till vektorfil: sökvägen till motsvarande vektorfil visas inte | [#49567](https://github.com/qgis/QGIS/issues/49567) | [PR#60433](https://github.com/qgis/QGIS/pull/60433) | [PR#60444](https://github.com/qgis/QGIS/pull/60444) |
| WFS-begäran GetFeature använder inte projektets referenssystem trots att WFS erbjuder det | [#44325](https://github.com/qgis/QGIS/issues/44325) | [PR#60476](https://github.com/qgis/QGIS/pull/60476) | [PR#60505](https://github.com/qgis/QGIS/pull/60505) |
| Rätta saknad import och felaktigt anrop till getThemeIcon() | inte rapporterat | [PR#60480](https://github.com/qgis/QGIS/pull/60480) | [PR#60484](https://github.com/qgis/QGIS/pull/60484) |
| Variabeln ”CRS” fungerar inte i Processings uttrycksberäknare när ett utdatanamn anges i batchläge | [#58313](https://github.com/qgis/QGIS/issues/58313) | [PR#60485](https://github.com/qgis/QGIS/pull/60485) | Nej |
| [WMS] Det går inte att välja ”Ignorera rapporterade lagerutbredningar” | [#60496](https://github.com/qgis/QGIS/issues/60496) | [PR#60513](https://github.com/qgis/QGIS/pull/60513) | [PR#60529](https://github.com/qgis/QGIS/pull/60529) |
| Alias exporteras inte av algoritmen Exportera till kalkylblad med widgeten för värderelationer | [#59403](https://github.com/qgis/QGIS/issues/59403) | [PR#60542](https://github.com/qgis/QGIS/pull/60542) | [PR#60544](https://github.com/qgis/QGIS/pull/60544) |
| Bildstorleken för Skapa konstant raster skiljer sig från den för Rasterisera | [#43547](https://github.com/qgis/QGIS/issues/43547) | [PR#60587](https://github.com/qgis/QGIS/pull/60587) | [PR#60608](https://github.com/qgis/QGIS/pull/60608) |
| [browser] ”Redigera” flera anslutningar samtidigt? | [#31928](https://github.com/qgis/QGIS/issues/31928) | [PR#60639](https://github.com/qgis/QGIS/pull/60639) | [PR#60648](https://github.com/qgis/QGIS/pull/60648) |
| Ta bort ALLA hänvisningar till insticksmodulen | [#56808](https://github.com/qgis/QGIS/issues/56808) | Inget fel |  |
| Det går inte att ange utdatalager för native:savefeatures | [#56517](https://github.com/qgis/QGIS/issues/56517) | Kan inte återskapa felet |  |
| Rasterberäknaren i Processing fungerar inte i den grafiska modellbyggaren | [#37831](https://github.com/qgis/QGIS/issues/37831) | Kan inte återskapa felet, rättat i den inbyggda algoritmen |  |
| [processing] Rasterberäknaren i en inbäddad modell kan inte referera till modellens indata | [#42825](https://github.com/qgis/QGIS/issues/42825) | Kan inte återskapa felet, rättat i den inbyggda algoritmen |  |
| Rasterberäknaren i den grafiska modellbyggaren vänder på lagerdefinitionerna varje gång programmet öppnas | [#33338](https://github.com/qgis/QGIS/issues/33338) | Kan inte återskapa felet, rättat i den inbyggda algoritmen |  |
| Modellbyggaren och rasterberäknaren kan inte beräkna resultatet | [#32753](https://github.com/qgis/QGIS/issues/32753) | Kan inte återskapa felet, rättat i den inbyggda algoritmen |  |
| Skuggad relief skapas inte när Spara fil som används | [#57247](https://github.com/qgis/QGIS/issues/57247) | Inget fel |  |
| Anpassning: Verktyg som valts med widgetväljaren förblir markerade även om dialogrutan avbryts | [#23199](https://github.com/qgis/QGIS/issues/23199) | [PR#60643](https://github.com/qgis/QGIS/pull/60643) | [PR#60678](https://github.com/qgis/QGIS/pull/60678) |
| Inaktivera standardåtgärder för icke-rumsliga tabeller | [#57916](https://github.com/qgis/QGIS/issues/57916) | [PR#60657](https://github.com/qgis/QGIS/pull/60657) | [PR#60670](https://github.com/qgis/QGIS/pull/60670) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funktion: Felrättningar av Mathieu Pellerin (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| En regression i efterbearbetningen av algoritmer gör att alla utdata utom en saknas i projektet | Ej rapporterat | [PR #60624](https://github.com/qgis/QGIS/pull/60624) | [PR #60626](https://github.com/qgis/QGIS/pull/60626) |
| Uttryckets värde för `$id` kan ge heltalsöverskridning vid felaktig typkonvertering | Ej rapporterat | [PR #60521](https://github.com/qgis/QGIS/pull/60521) | - |
| Dialogrutan för symbolval skickar inte sitt sammanhang vidare till sin widget | [#58985](https://github.com/qgis/QGIS/issues/58985) | [PR #60482](https://github.com/qgis/QGIS/pull/60482) | [PR #60667](https://github.com/qgis/QGIS/pull/60667) |
| Variabeln `cluster_size` saknas i dialogrutan för uttrycksbyggaren för klustersymbolen | [#58985](https://github.com/qgis/QGIS/issues/58985) | [#58985](https://github.com/qgis/QGIS/issues/58985) | [Incheckning 068e27c](https://github.com/qgis/QGIS/commit/068e27c0d30babc6582e2db511cd848ec6f0095c) |
| Enheterna för anteckningar med fast storlek anges fel i gränssnittet | [#59188](https://github.com/qgis/QGIS/issues/59188) | [PR #60392](https://github.com/qgis/QGIS/pull/60392) | [PR #60397](https://github.com/qgis/QGIS/pull/60397) |
| MBTiles läser inte in zoomnivåer över 14 | [#59309](https://github.com/qgis/QGIS/issues/59309) | [PR #60391](https://github.com/qgis/QGIS/pull/60391) | [PR #60395](https://github.com/qgis/QGIS/pull/60395) |
| Den dockade georefereraren öppnas inte igen efter att den stängts | [#60382](https://github.com/qgis/QGIS/issues/60382) | [PR #60390](https://github.com/qgis/QGIS/pull/60390) | [PR #60401](https://github.com/qgis/QGIS/pull/60401) |
| Det går inte att ändra ordningen på underdiagram i dialogrutan för staplade diagram | [#59505](https://github.com/qgis/QGIS/issues/59505) | [PR #60278](https://github.com/qgis/QGIS/pull/60278) | [PR #60519](https://github.com/qgis/QGIS/pull/60519) |
| Det går inte att spara efter ett fel vid geometrivalidering | [#59688](https://github.com/qgis/QGIS/issues/59688) | [PR #60263](https://github.com/qgis/QGIS/pull/60263) | [PR #60303](https://github.com/qgis/QGIS/pull/60303) |
| Ikonen i Python-redigeraren syns knappt i det grå temat | [#59772](https://github.com/qgis/QGIS/issues/59772) | [PR #60261](https://github.com/qgis/QGIS/pull/60261) | [PR #60352](https://github.com/qgis/QGIS/pull/60352) |
| Fönstret Hjälp → Om visar en inaktuell lista över aktiva Python-insticksmoduler efter att insticksmoduler aktiverats, inaktiverats, installerats eller avinstallerats | [#59779](https://github.com/qgis/QGIS/issues/59779) | [PR #60257](https://github.com/qgis/QGIS/pull/60257) | [PR #60270](https://github.com/qgis/QGIS/pull/60270) |
| QGIS hantering av omdirigeringar av nätverksbegäranden fungerar inte under Qt6 | [#60235](https://github.com/qgis/QGIS/issues/60235) | [PR #60238](https://github.com/qgis/QGIS/pull/60238) | [PR #60269](https://github.com/qgis/QGIS/pull/60269) |
| Data går förlorade för nya rader om en kolumn läggs till efter raden i attributtabellen | [#59783](https://github.com/qgis/QGIS/issues/59783) | [PR #60226](https://github.com/qgis/QGIS/pull/60226) | [PR #60310](https://github.com/qgis/QGIS/pull/60310) |
| Texten i anteckningar utan HTML-formatering raderas varje gång en inställning ändras | [#59804](https://github.com/qgis/QGIS/issues/59804) | [PR #60222](https://github.com/qgis/QGIS/pull/60222) | [PR #60334](https://github.com/qgis/QGIS/pull/60334) |
| `outputCrs` är ett okänt nyckelordsargument i QgsRasterCalculator | [#59890](https://github.com/qgis/QGIS/issues/59890) | [PR #60218](https://github.com/qgis/QGIS/pull/60218) | - |
| Ogiltigt referenssystem efter skrivning i QgsRasterCalculator | [#59898](https://github.com/qgis/QGIS/issues/59898) | [PR #60214](https://github.com/qgis/QGIS/pull/60214) | [PR #60253](https://github.com/qgis/QGIS/pull/60253) |
| Det datadefinierade uttrycket för etiketternas ”tabulatoravstånd” verkar inte fungera | [#60004](https://github.com/qgis/QGIS/issues/60004) | [PR #60211](https://github.com/qgis/QGIS/pull/60211) | Behövs inte |
| QGIS kraschar på grund av felaktig utbredning eller ogiltigt referenssystem i algoritmerna för att skapa XYZ | [#60069](https://github.com/qgis/QGIS/issues/60069) | [PR #60199](https://github.com/qgis/QGIS/pull/60199) | [PR #60220](https://github.com/qgis/QGIS/pull/60220) |
| Kryssrutan ”Endast markerade objekt” aktiveras eller inaktiveras felaktigt beroende på om lagret har markerade objekt | [#60108](https://github.com/qgis/QGIS/issues/60108) | [PR #60197](https://github.com/qgis/QGIS/pull/60197) | [PR #60306](https://github.com/qgis/QGIS/pull/60306) |
| Modellbyggaren – objektiterering fungerar inte | [#60131](https://github.com/qgis/QGIS/issues/60131) | [PR #60194](https://github.com/qgis/QGIS/pull/60194) | [PR #60300](https://github.com/qgis/QGIS/pull/60300) |
| Ändringar i formuläret tillämpas inte som standard | [#60181](https://github.com/qgis/QGIS/issues/60181) | [PR #60192](https://github.com/qgis/QGIS/pull/60192) | [PR #60591](https://github.com/qgis/QGIS/pull/60591) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Funktion: Felrättningar av Stefanos Natsis (LutraConsulting)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Punktmoln – vid konvertering från LAZ till COPC.LAZ försvinner informationen om referenssystemet i COPC.LAZ-filen | [#59662](https://github.com/qgis/QGIS/issues/59662) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Referenssystemet försvinner i .copc.laz som skapas från .laz med dra och släpp | [#57983](https://github.com/qgis/QGIS/issues/57983) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Untwine misslyckas om sökvägen innehåller svenska tecken | [#57913](https://github.com/qgis/QGIS/issues/57913) | [hobuinc/untwine PR #191](https://github.com/hobuinc/untwine/pull/191) | - |
| När ett nät lästs in i den aktuella master-versionen går panelen för lagerstilar inte att använda | [#60083](https://github.com/qgis/QGIS/issues/60083) | Redan rättat | - |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Loïc Bartoletti (Oslandia)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Lägg till ett CMAKE-alternativ för att helt inaktivera Python | security@ | [PR #60463](https://github.com/qgis/QGIS/pull/60463) | - |
| Tillåt fästning mot punkter med annat referenssystem | [#59792](https://github.com/qgis/QGIS/issues/59792) | [PR #60456](https://github.com/qgis/QGIS/pull/60456) | [PR #60478](https://github.com/qgis/QGIS/pull/60478) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Funktion: Felrättningar av Germán Carrillo (OPENGIS)
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.40 (GitHub) |
| --- | --- | --- | --- |
| Dra och släpp av symbolklasser fungerar felaktigt <br> Det går inte att flytta poster i teckenförklaringen vid klassificering <br> Dra och släpp vid klassificering av punktmoln är förvirrande | [#50823](https://github.com/qgis/QGIS/issues/50823) <br> [#55267](https://github.com/qgis/QGIS/issues/55267) <br> [#60559](https://github.com/qgis/QGIS/issues/60559) | [PR #60546](https://github.com/qgis/QGIS/pull/60546) | [PR #60750](https://github.com/qgis/QGIS/pull/60750) |
| Det går fortfarande inte att ändra ordningen på underdiagram i dialogrutan för staplade diagram | [#60596](https://github.com/qgis/QGIS/issues/60596) | [PR #60600](https://github.com/qgis/QGIS/pull/60600) | [PR #61126](https://github.com/qgis/QGIS/pull/61126) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Funktionen utvecklades av [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
