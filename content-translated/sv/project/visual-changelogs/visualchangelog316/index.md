---
HasBanner: false
draft: false
releaseDate: '2020-10-23'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.16
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.16{#changelog316 }
![bild1](images/projects/dbc0cef663f2f652e0961ac2ed168eb45ed2e182.png)

Utgivningsdatum: 2020-10-23

En fantastisk dag för QGIS-projektet! Den nya versionen med långtidsstöd ger både QGIS Desktop och QGIS Server ett brett utbud av funktioner. Här finns många nya möjligheter för 3D-kartläggning, generering av meshar från andra datatyper, fler rumsliga analysverktyg samt förbättringar av symboliken och användargränssnittet. Många verktyg har införlivats i det ständigt växande bearbetningsramverket, och QGIS webbläsare stöder nu avancerad databashantering som tidigare var förbehållen insticksmodulen DB Manager. Det här är några av förbättringarna i den nya versionen. För användare av den förra LTS-versionen finns ett mycket stort antal nyheter sedan 3.10. Nedan beskriver vi fler av höjdpunkterna.

**Tack**

Vi vill rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete eller finansierar andras insatser för att göra dessa versioner möjliga. Vi i QGIS-gemenskapen hoppas att du får glädje av versionen! Om du vill bidra med tid eller pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://www.qgis.org/) och hjälpa till!

QGIS får stöd av givare och stödmedlemmar. På vår [givarlista](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors) finns en aktuell förteckning över dem som har bidragit ekonomiskt till projektet med stora och små belopp. Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om [stödmedlemskap](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Stödet till QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra alla att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för geografiskt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Allmänt
### Lägg till ett påskägg för användargrupper
Skriv orden ”user groups” i fönstret för aktuella koordinater och se vad som händer.

![bild2](images/entries/079434bceb5004b0ee2c4ad5d62edd1290c28575.webp)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Tid
### Möjlighet att exportera bildrutor från tidsanimationer
Gör det möjligt att exportera bildrutor från tidsanimationer till en följd av bilder som senare kan sammanfogas i ett externt program. Användaren kan styra bildstorleken och kartans utbredning exakt.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Kartverktyg
### Gå till-sökare
Vi har lagt till ett nytt sökfilter för att gå till en plats.

Gå till-sökaren tar emot följande strängar:
- Ett par x- och y-koordinater (åtskilda av kommatecken eller blanksteg).
- En URL i OSM-, Leaflet- eller OpenLayers-format.
- En Google Maps-URL.

Logiken för XY-strängen är följande:
- Om kartdukens CRS inte är WGS84:
  - Om koordinaten ligger inom WGS84:s gränser, lägg till ett WGS84-resultat (detta ges högre vikt än resultatet för kartdukens referenssystem nedan).
  - Om koordinaten ligger inom kartdukens referenssystems gränser, lägg till ett resultat i det referenssystemet.
- Om kartdukens referenssystem är WGS84:
  - Om koordinaten ligger inom WGS84:s gränser, lägg till ett WGS84-resultat.

![bild3](images/entries/acb9e856ac744d0e40d8de33c025deb075385856.gif)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Användargränssnitt
### Lägg till en snabbmeny på kartduken
Kartvyn har nu en snabbmeny som öppnas med högerklick. Som standard skapas alternativet ”Kopiera koordinat”, som infördes i QGIS 3.14. Avsikten är att utöka funktionen så att fler möjligheter blir tillgängliga i ett rumsligt sammanhang.

![bild4](images/entries/f6e3ce9dca04583c9fa791204fe7e1a3c49c61d0.webp)

Den här funktionen utvecklades av [jakimowb](https://api.github.com/users/jakimowb)
## Symbolik
### Förbättrad stilsättning av vektorplattor
Flera förbättringar har gjorts för redigering av komplexa stilar för vektorplattor.
- Visa verktygstips i listor så att hela filterregler och namn kan ses utan att kolumnernas storlek ändras
- Visa kartdukens aktuella zoomnivå i widgetarna
- Låt användarna filtrera listan över stilar så att endast de som är synliga visas
- Ställ in rätt zoomnivå för kartduken vid redigering av symboler så att uttrycksförhandsvisningarna fungerar bra

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Låt användarna ange en URL för standardstilen för anslutningar till vektorplattor
När du konfigurerar en källa för vektorrutor finns ett nytt alternativ för att ange en URL till en Mapbox GL JSON-stilkonfiguration. Om en sådan har angetts tillämpas stilen när lager från anslutningen läggs till i QGIS.

Detta fungerar också med anslutningar till ArcGIS Vector Tile Service som använder standardstilkonfigurationen i serverkonfigurationen.

![bild5](images/entries/f93d5dca726eb94be82cc47479424b8fe42f5920.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Tillåt datadefinierad förskjutning för fyllningssymbollager
Alla fyllningssymbollager som stöder förskjutning av polygoner, inklusive enkla fyllningar, rasterbildsfyllningar, formutbredning och gradientfyllningar, tillåter nu datadefinierade förskjutningar.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Importera MapBox GL JSON-stilar för vektorplattelager
Användarna kan nu läsa in MapBox GL JSON-stilkonfigurationsfiler vid import av stilfiler för vektorplattelager.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Visa alternativet att förskjuta enkla linjers streckmönster med ett förinställt värde
Gör det möjligt att justera streckens och mellanrummens placering längs linjen så att de passar bättre vid hörnen. Det kan också användas för att anpassa intilliggande streckmönsters kanter till varandra.

Förskjutningen kan anges i olika enheter, inklusive kartans enheter, och kan även vara datadefinierad.

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till alternativ för att dynamiskt justera streckmönster i enkla linjesymbollager
Nya alternativ för finjustering av streckmönster ger större kontroll över linjesymbolernas återgivning. Alternativen omfattar följande.
- Anpassa streckmönster till linjelängden: Om alternativet är markerat justeras streckmönstrets längder något så att den återgivna linjen slutar med ett helt streck i stället för ett mellanrum eller ett delvis streck.
- Justera streckmönstret vid skarpa hörn: Om alternativet är markerat anpassas placeringen dynamiskt så att ett helt streck löper in i och ut ur varje skarpt hörn. Det ger en bättre återgivning av den underliggande geometrin, särskilt för slingriga linjer.

Följande bilder visar hur alternativet ”Anpassa streckmönstret till linjens längd” fungerar. De gula linjerna anger linjeobjektens verkliga start- och slutpositioner.

Före:

![bild6](images/entries/87635346-39f11c00-c782-11ea-88bc-369866d7f57a.webp)

Efter:

![bild7](images/entries/87635368-44131a80-c782-11ea-95d9-07fb7d00ffcf.webp)

![bild8](images/entries/e1a4d82c248cdd0f04f236443897178c12574885.gif)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Hantera 3D-symboler via stilhanteraren
Stöd har lagts till för att hantera 3D-symboler i QGIS stilhanterare, inklusive import och export av bibliotek med 3D-symboler. Därmed slutförs det senaste arbetet med att helt abstrahera 3D-symbolerna och deras widgethanterare.

Inga miniatyrbilder skapas ännu för 3D-symboler i biblioteket. En generell ikon används tills vidare för alla 3D-symboler. Det är komplicerat att skapa miniatyrbilder och arbetet har därför skjutits upp.

Den här funktionen hanterar problemet som togs upp i [31479](https://github.com/qgis/QGIS/issues/31479).

![bild9](images/entries/7e4ee802abba7dfd7ec61cdd8b3db333b7a30fae.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Etikettering
### Lägg till ett alternativ för att styra etiketternas placering längs linjeobjekt
Ett nytt avsnitt, ”Etikettankring”, i inställningarna för etikettplacering längs linjer låter dig ange om etiketterna ska placeras i mitten, i början eller i slutet av linjerna. Du kan också förskjuta dessa positioner utifrån en procentandel av objektets längd, antingen med ett fast värde eller ett datadefinierat värde.

![bild10](images/entries/f5cc643fc4eafe75053c134b245e91d2e72e33d0.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Styr förankringspunkten för linjeetiketter
Ett nytt alternativ gör det möjligt att välja om förankringspunkten för etiketter på linjeobjekt är en rekommendation eller ett strikt krav. Följande beteenden finns.
- Strikt: Etiketterna placeras endast exakt vid etikettförankringen och inga alternativa placeringar tillåts.
- Rekommendation: Etikettförankringen anger önskad placering, men andra placeringar nära förankringspunkten tillåts.

![bild11](images/entries/a6c67225ee3b55a021a395ffbf58bd05352ef6fb.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Diagram
### Återge axel för staplade stapeldiagram
Detta lägger till stöd för att återge axeln i staplade stapeldiagram om en axel har angetts. Implementeringen bygger på axelåtergivningen för histogramdiagram.

Negativa värden hanteras felaktigt i staplade stapeldiagram, oavsett om axeln visas eller inte.

Åtgärdar [ärende 34915](https://github.com/qgis/QGIS/issues/34915)

![bild12](images/entries/09739c5bed021a99baec41c98b87f5335a4bf8ec.webp)

Den här funktionen utvecklades av [Dan Minor](https://api.github.com/users/dminor)
## Mesh
### Datamängder för meshlager i minnet med möjlighet att spara
Funktionen gör det möjligt att skapa datasetgrupper i minnet för nätlager. Dessa grupper är tillfälliga och sparas inte när projektet stängs.

Ett nytt alternativ i nätkalkylatorn gör det möjligt att skapa datasetgrupper i minnet.

Funktionen gör det också möjligt att ta bort dessa datasetgrupper eller spara dem till en fil med den angivna drivrutinen.

![bild13](images/entries/85622744-4d9edc00-b635-11ea-91db-a02fa28e6bea.gif)

![bild14](images/entries/b27519025102be3b07fc8241f0ff8f8f2f9b31c6.webp)

Den här funktionen finansierades av [Artelia Group](https://www.arteliagroup.com/en)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Identifiering av flera objekt i meshlager
Identifieringsverktyget har anpassats för nätlager och visar nu för alla datasetgrupper det datasetvärde som motsvarar den aktuella tiden i tidsstyrenheten. De aktiva datasetgrupperna (skalära och eventuellt vektorbaserade) visas först, följda av övriga grupper. Även följande information visas.
- Källan där datasetet lagras
- Tidssteget för datasetet som visas (kan skilja sig från tidsstyrenhetens tid). Ingenting visas om datasetgruppen inte är tidsberoende
- Tyngdpunkten för motsvarande yta
- Koordinaten för den fästa noden (om någon har fästs)
- Mitten av den fästa kanten (om någon har fästs)

När tidsnavigering inte är aktiverad för kartduken innehåller identifieringsresultaten endast information om de aktiva datasetgrupper som har statiska dataset definierade i dialogrutan för nätets egenskaper.

![bild15](images/entries/c4974747f5bc0dcba02f30a97e68bb5edacc5f48.webp)

Den här funktionen finansierades av [Artelia Group](https://www.arteliagroup.com/en)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Virtuella datasetgrupper för nätlager
Meshlager har fått stöd för ”virtuella” datamängdsgrupper. De ersätter datamängdsgruppen ”memory” som användes i [37389](https://github.com/qgis/QGIS/pull/37389).

I meshkalkylatorn kan du välja att skapa virtuella datamängdsgrupper som läggs till i lagret. Värdena lagras inte i minnet. Varje datamängd beräknas i stället vid behov med formeln som angetts i kalkylatorn.

Dessa virtuella datasetgrupper sparas i projektet och kan tas bort eller sparas till en fil för beständig lagring.

Beständiga och virtuella datasetgrupper skiljs åt på fliken Källa i nätlagrets egenskaper genom olika bakgrundsfärger för varje post, enligt följande.

Beständig: gul

Virtuell: lila

![bild16](images/entries/86540129-a8a3bf00-bed0-11ea-94b8-bf29b5818cb8.gif)

![bild17](images/entries/803983acbaec38e8df0fb4fd12d28beef7399520.webp)

Den här funktionen finansierades av [Artelia Group](https://www.arteliagroup.com/en)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Lägg till exportmetod för QgsMesh
En metod har lagts till för att exportera en triangulering till en QgsMesh-instans, med möjlighet att skapa nätlager genom triangulering av befintliga punkter och linjer. Detta är ett första steg mot att kunna skapa en QgsMesh från andra kartlager.

Klasserna Triangulation och DualEdgeTriangulation har också bytt namn och omarbetats för att bättre överensstämma med QGIS-koden.
- Lägg till en metod för att exportera trianguleringen till en QgsMesh-instans.

Den här funktionen utvecklades av [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Skapa TIN-nät
TIN-meshlager kan skapas från vektorlagerdata, närmare bestämt hörn och/eller brytlinjer. Meshen konstrueras med en begränsad Delaunay-triangulering. Meshlagret kan skapas med Python-API:et eller via en algoritm i verktygslådan för bearbetning.

![bild18](images/entries/fc8a9633b87b29bba052dacd166c0735b4449c90.webp)

Den här funktionen utvecklades av [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Rendering
### Gammajusteringsfilter för rasterlager
Lägg till ett gammajusteringsfilter i rasterkedjan utöver befintliga filter för ljusstyrka, kontrast, nyans och mättnad. Användarna kan justera gammavärdet i lagrets egenskapsdialogruta, stilpanelen eller med nya knappar i rasterverktygsfältet. Standardvärdet är 1,0 och kan justeras mellan 0,1 och 10.

Åtgärdar [ärende 13512](https://github.com/qgis/QGIS/issues/34915)

Lägger också till ett renderingstest för ljus- och kontrastfiltret, som helt saknade tester, och rättar några utfasningsvarningar i Python-testet för `QgsRasterLayer`.

![bild19](images/entries/bf6076062db63bc4c789bc18d3b029c14b2ddc8e.gif)

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
## 3D-funktioner
### Tillåt att texturfiler för 3D-material bäddas in i stilar och projekt
Några mindre justeringar av API och kod har gjorts. Dessutom används QgsImageCache för 3D-texturfiler så att de kan bäddas in i projekt.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Rendering av skuggor
Skuggor kan nu återges i 3D-vyer.

![bild20](images/entries/ef724bf261c7740d3cc92238d71d5ecb32a190c3.webp)

Den här funktionen utvecklades av [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Exportera 3D-scener
3D-scener kan nu exporteras för användning i andra 3D-program, till exempel Blender. Exportfunktionen stöder bland annat förenkling av utdatamodellen genom angiven upplösning, valfri utjämning av modellen och export av 3D-vektorlager.

![bild21](images/entries/91c112ba42358124faec9c3427542524d6b593f9.webp)

Den här funktionen utvecklades av [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Stöd för riktad belysning i QGIS 3D
Lade till riktade ljuskällor i QGIS 3D
- Nu kan användaren lägga till riktade ljuskällor i 3D-vyerna.
- Jag lade till en flikwidget under avsnittet för ljuskällor i dialogrutan för 3D-konfiguration.
- Användaren kan ange ljusets riktning, färg och intensitet.
- Detta är en kopia av den befintliga implementeringen för punktljus med vissa ändringar.
- Senare kan det vara användbart att visualisera ljusriktningen genom att visa en mesh vid kamerans vyposition, till exempel en pil som visar hur solen belyser scenen.

![bild22](images/entries/4dcd7d7f4bcfb71d765656bfe734ec32ddcaca9c.webp)

Den här funktionen utvecklades av [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Texturstöd för vektorlager
Texturstöd har lagts till i QGIS 3D med följande nya funktioner:
- I symbolegenskaperna kan användare nu välja en bild som diffus textur på byggnadernas ytor.
- Användaren kan också ändra texturernas skala i symbolegenskaperna.

Vissa visuella problem kan uppstå med texturer. Problemen rör ytornas normaler och kan möjligen rättas genom att markera ”Lägg till baksidor” och justera inställningarna för invertering av normaler och bortsortering i symbolegenskaperna.

![bild23](images/entries/1c4fc6ffc1b7a28aeff9c625fb6238998dd30b67.webp)

Den här funktionen utvecklades av [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Aktivera inbäddade och fjärrlagrade 3D-modeller för 3D-punktsymboler
Användarna kan nu använda och bädda in fjärrlagrade 3D-modeller för 3D-punktsymboler.

![bild24](images/entries/d4deaabbeddcf5f4784f602f19dabfac22b2d100.webp)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Lägg till alternativ för att visa ljuskällornas ursprungspunkter
En funktion som låter användarna visa eller dölja en sfär vid ljuskällornas ursprungspunkter i en 3D-scen.

Det gör det enklare att placera om och placera ljuskällor i förhållande till scenens innehåll.

Åtgärdar [ärende 37726](https://github.com/qgis/QGIS/issues/37726).

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Förbättrad materialhantering
Ytterligare förbättringar av materialhanteringen har införts och en skuggningsmodell för Gooch har lagts till. Detta förbättrar API:et för QgsAbstractMaterialSettings genom att
- lägga till ikonstöd för registrerade materialtyper (för användning i materialväljarens kombinationsruta).
- QgsAbstractMaterialSettings får stöd för olika renderingstekniker. Materialklasser kan nu ange vilka tekniker de stöder, till exempel Triangles, Lines och InstancedPoints. Materialet erbjuds bara när det är kompatibelt med den teknik som krävs.
- Hanteringen av tekniker i Gooch-materialwidgeten har förbättrats så att inställningar utan effekt i det aktuella sammanhanget döljs, till exempel alla utom valet av omgivningsfärg för enkla 2D-linjesymboler.
- Ett nytt material, ”Gooch”, har lagts till. Det ger en 3D-rendering i CAD-stil där skuggningen inte är beroende av en lämplig ljusinställning i scenen och där 3D-detaljerna alltid syns oavsett vald belysning.

![bild25](images/entries/b6df518d57147bfdfd207d4499363c9d4653721b.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Utskriftslayouter
### Visa inställningar för textformat och justering för enskilda celler i manuella texttabeller
Ger kontroll över textformat (till exempel fetstil, kursiv stil, buffert och skugga) och textjustering (vågrät och lodrät) för innehållet i enskilda celler i en manuell texttabell.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Använd QgsTextRenderer för att återge attributtabellens text
Gör hela utbudet av textformateringsalternativ tillgängligt i layouternas attributtabeller, inklusive buffertar, skuggor och ordavstånd.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Använd QgsTextRenderer för att rita kartnätets text i layouter
Gör det möjligt för rutnätsannoteringar att använda buffertar, skuggor, bakgrundsformer med mera.

![bild26](images/entries/86863750-26550e00-c10f-11ea-8dd4-1b740017949e.gif)

![bild27](images/entries/349efbc988ccbf3499e18ec4453b637abf893c38.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Visa alternativet för att styra metoden för bildkomprimering i PDF när layouter exporteras till PDF
Alternativen är förstörande komprimering, som använder standardkomprimeringen JPEG, och oförstörande komprimering, som oftast ger större filer men lämpar sig betydligt bättre för professionell utskrift eller efterbearbetning i andra program, till exempel Illustrator.

Nackdelen är att alternativet bara är tillgängligt i byggen som baseras på Qt 5.13 eller senare.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till inställningar för automatisk klippning av atlaskartor
Funktionen gör det möjligt att aktivera kartklippning för kartobjekt i layouten så att kartorna klipps till gränsen för det aktuella atlasområdet.

Det finns alternativ för att
- aktivera eller inaktivera klippning per karta,
- ange klippningstyp:
  - ”Klipp endast vid rendering”: Klipper vid uppritningen så att de delar av vektorobjekten som ligger utanför atlasobjektet blir osynliga
  - ”Klipp objekt före rendering”: Klipper objekten före renderingen så att kanterna för objekt som delvis ligger utanför atlasobjektet fortfarande syns vid dess gräns
  - ”Rendera skärande objekt oförändrade”: Ritar alla objekt som skär det aktuella atlasobjektet utan att klippa deras geometri
- Styr om etiketter måste placeras inom atlasobjektet eller får placeras utanför det.
- begränsa klippningen till en delmängd av projektets lager.

![bild28](images/entries/86433831-191ad680-bd3f-11ea-9289-cc6d2b3e2e11.gif)

![bild29](images/entries/1f1343d09c75b0e1d131c25a79b905d7aaadbc35.webp)

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till ett API i QgsMapSettings för att ange klippområden vid kartrendering
Funktionen är för närvarande endast tillgänglig via API:et. Stödet har lagts till i bakgrunden för att ange klippområden som kan användas vid kartrendering.

Funktionen infördes främst för att automatiskt klippa kartelement till det aktuella atlasobjektets geometri i utskriftslayouter. API:et har utformats flexibelt för olika användningsfall där områden behöver klippas vid kartrendering.

För andra lager än vektorlager tillämpas klippningen via en klippbana i QPainter. För vektorlager erbjuder API:et flera alternativ för klippning:
1. Enbart som ett skärningstest: Alla vektorobjekt som skär banan ritas utan att deras geometri klipps.
2. Genom att ändra objektets geometri och klippa den till området: Symbolens linje- och konturinställningar renderas längs klippområdets gräns även om objektet delvis ligger utanför området.

eller
1. Med en klippbana i målaren: Objekten klipps till området först när de ritas. Objektgränser utanför klippområdet syns inte.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Maximal markörstorlek i layoutens teckenförklaring
Gör det möjligt att ange maximal markörstorlek (i mm) i layoutens teckenförklaringswidget.

I vissa fall, till exempel när punktlager använder en symbolstorlek baserad på kartans enheter, kan punktmarkörerna i layoutens teckenförklaring bli mycket stora. Funktionen lägger till en inställning som begränsar den maximala markörsymbolstorleken medan automatisk uppdatering av teckenförklaringen fortfarande är aktiv.

Den här funktionen utvecklades av [mhugent](https://api.github.com/users/mhugent)
### Tillåt uttrycksbaserat innehåll i celler i manuella texttabeller
Gör det möjligt för enskilda celler i en manuell texttabell att hämta innehåll från ett förinställt uttryck. Uttrycken har tillgång till hela layoutelementets uttryckssammanhang, så att cellerna kan beräkna och visa exempelvis metadatavärden eller aggregat.

Funktionen finansierades av City of Canning

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktionen utvecklades av `Vincent Cloarec <https://api.github.com/users/vcloarec>`__
En ny funktion gör det möjligt att beskära ett kartobjekt efter en form eller ett polygonobjekt i layouten, så att kartor i layouten kan vara icke-rektangulära.

![bild30](images/entries/88761088-c1428480-d1b1-11ea-90c0-a391d00b084d.gif)

![bild31](images/entries/7179282b09e8d196251f543a9c5f059f89c701e2.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Stöd för roterade skalstreck och annoteringar
Skalstreck och annotationer på en kartram i utskriftslayouten kan nu roteras så att de följer en roterad kartram, enligt [ärende 36904](https://github.com/qgis/QGIS/issues/36904). Det fungerar både för roterade kartor och omprojicerade rutnät.

Följande alternativ har lagts till:
- Skalstreck:
  - Rotera skalstreck (om alternativet avmarkeras ritas strecken som tidigare utan hänsyn till vinkeln)
  - Justering av roterade skalstreck (om strecken ska ha konstant längd eller riktas vinkelrätt)
  - Hoppa över skalstreck med liten vinkel (en vinkelgräns under vilken streck inte ritas, till exempel när rutnätslinjer nästan är parallella med kartramen)
- Annoteringar:
  - Parallellt med skalstrecket (intill/vågrätt/lodrätt stigande/lodrätt fallande)
  - Rita vid liten vinkel (om alternativet är markerat får även de utelämnade skalstrecken en annotering)

![bild32](images/entries/0da542215cefcd2e3ca120dd0381b47611734dce.gif)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Den här funktionen utvecklades av [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
### Lägg till ett uttryck för sidornas Y-förskjutning
Uttrycket `layout_pageoffsets` har lagts till för utskriftslayouter och returnerar en lista med Y-koordinater för överkanten av varje sida i layouten. Det gör att användare kan placera objekt dynamiskt på sidor även när sidstorlekarna ändras.

För att till exempel placera ett objekt 2,5 mm från överkanten av sida 2 (för ett kartobjekts datadefinierade Y-position): `@layout_pageoffsets[1] + 2.5`

Det här är en tillfällig lösning på [ärende 37567](https://github.com/qgis/QGIS/issues/37567).

Den här funktionen finansierades av [BikePlan](https://www.bikeplan.swiss/)

Den här funktionen utvecklades av [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Uttryck
### Lägg till funktionen to_decimal() för att konvertera DMS till DD
En ny funktion, `QgsCoordinateUtils::dmsToDecimal`, har lagts till och görs tillgänglig som `to_decimal` i uttryck. Den konverterar DMS-strängar med grader, minuter och sekunder till decimalgrader (DD).

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Lägg till funktionen ”main_angle” som returnerar en geometris uppskattade huvudvinkel
Returnerar vinkeln för den orienterade minsta begränsningsruta som täcker geometrin.

Användbart för datadefinierade åsidosättningar i symbolik för etikettuttryck, till exempel för att rotera etiketter efter en polygons övergripande vinkel eller på motsvarande sätt för linjemönsterfyllning. ![image33](images/entries/87367553-aae7d680-c5be-11ea-923a-e81200f2b90c.gif)

![bild34](images/entries/03463ac0a8303444d94806fb2ff66d6a73c56ccb.webp)

Den här funktionen finansierades av [Kanton Solothurn](https://geo.so.ch/)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Flytta refFunctions till kärnan
Olika överlagringsoperationer har lagts till i uttrycksmotorn. De täcker funktionerna i insticksmodulen refFunctions.

![bild35](images/entries/90797864-7bd92900-e311-11ea-945f-0c2ade14e801.gif)

Följande nya uttrycksfunktioner har implementerats:

    * overlay_intersects(layer[,expression][,filter][,limit][,cache])
    * overlay_contains(layer[,expression][,filter][,limit][,cache])
    * overlay_crosses(layer[,expression][,filter][,limit][,cache])
    * overlay_equals(layer[,expression][,filter][,limit][,cache])
    * overlay_touches(layer[,expression][,filter][,limit][,cache])
    * overlay_disjoint(layer[,expression][,filter][,limit][,cache])
    * overlay_within(layer[,expression][,filter][,limit][,cache])
    * overlay_nearest(layer[,expression][,filter][,limit][,max_distance][,cache])
    
I samtliga fall utvärderas den rumsliga operatorn mot det andra lagret. Om ett uttryck anges returneras en lista med resultat. Utan uttryck returneras ett booleskt värde som anger om minst ett objekt matchar. Objekten kan vid behov filtreras med ett uttryck och antalet kan begränsas.

Funktionen `overlay_nearest` har ett ytterligare filter, max_distance.

![bild36](images/entries/d4bb059729eecfc689e001f731d59fff25225615.webp)

Den här funktionen utvecklades av [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Digitalisering
### Lägg till ett alternativ för att beräkna bäring utifrån färdriktningen
För enheter som rapporterar felaktiga bäringsvärden kan detta alternativ användas för att i stället beräkna GPS-bäringen utifrån de två senast registrerade positionerna.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Digitalisera och dela böjda objekt
En ny funktion gör det möjligt att växla mellan linjära och cirkulära strängar när objekt i vektorlager digitaliseras eller delas.

Användaren kan använda kortkommandot **Ctrl+Shift+G** för att växla mellan linjär och cirkulär.

För delning av objekt har nya överlagrade metoder lagts till i API:et. Kurvor bevaras vid delning. Kurvan segmenteras före delningen och de delade objekten omvandlas tillbaka till kurvor efteråt.

En knapp för att växla mellan linjärt och cirkulärt läge har lagts till i verktygsfältet: ![image37](images/entries/88101713-6505b200-cb6c-11ea-9feb-68a4130d6f52.gif)

![bild38](images/entries/86938423-6a93de80-c10e-11ea-8511-489d8b4f006f.gif)

![bild39](images/entries/86938444-7089bf80-c10e-11ea-8fd0-0f419f71b52e.gif)

![bild40](images/entries/8145ccfa4e659f7d8315830cecfe2b2f391b9aa4.webp)

Den här funktionen utvecklades av [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Datahantering
### Algoritm för omskalning av raster i Bearbetning
Lägger till en algoritm som ändrar rastervärdenas intervall och bevarar formen på rastrets histogram. Det är användbart när raster från olika källor ska jämföras eller bearbetas tillsammans och pixelvärdena behöver ligga i samma intervall. Som standard bevaras indatarastrets NoData-värde, men det går att åsidosätta.

Den första bilden visar histogrammet för en höjdmodell (värdeintervall 85–243) ![image41](images/entries/86897604-53ee8700-c110-11ea-99ae-540d38f88154.webp) Nästa bild visar histogrammet för samma höjdmodell omskalad till intervallet 100–1 000 ![image42](images/entries/86897671-67015700-c110-11ea-8183-e0d6bd013dbb.webp)

Åtgärdar [ärende 26099](https://github.com/qgis/QGIS/issues/26099).

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
## Formulär och widgetar
### Flera widgetar för en enda relation
Flera relationswidgetar kan nu skapas för en enda relation, var och en med en egen konfiguration.

Funktionen ändrar beteendet för relationskomponenter som skapas i gränssnittet för dra och släpp och löser [ärende 37675](https://github.com/qgis/QGIS/issues/37675).

När ett projekt som konfigurerats i äldre QGIS-versioner läses in förs konfigurationen över till den nya widgetens inställningar. Automatiskt skapade formulär tillåter inte längre konfiguration av relationsredigerarens widgetar, men attributformuläret läser fortfarande in inställningar som gjorts i äldre QGIS-versioner.

![bild44](images/entries/d3a51f9b7ea6ffa3c8c8c457e3d6278d57bcf125.gif)

Funktionen utvecklades av [signedav](https://api.github.com/users/signedav)
### Visa relaterade objekt i identifieringsresultatens träd
Användarna kan nu se relaterade (underordnade) objekt i resultatfönstret när identifieringsverktyget används. Under varje identifierat överordnat objekt visas nya grupper med relaterade underordnade objekt, deras attribut och åtgärder. Användaren kan också öppna det underordnade objektets formulär direkt.

Den här funktionen åtgärdar [ärende 18634](https://github.com/qgis/QGIS/issues/18634).

![bild45](images/entries/863b80851b995421b6f2ea455faf6b1c41211cd5.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Filteruttryck i relationsreferenswidgeten
Ett alternativ har lagts till för att använda ett statiskt filteruttryck i relationsreferenswidgeten.

![bild46](images/entries/8048bb8df64e31bb733eea239c527f8be631ce6f.gif)

Den här funktionen utvecklades av [Ivan Ivanov](https://api.github.com/users/suricactus)
## Analysverktyg
### Lägg till profileringstider för projektinläsning i panelen för felsökningsverktyg
Ändringar i klassen QgsRuntimeProfiler ger följande funktioner: Trådsäker profilering som kan registrera tider i flera trådar samt stöd för olika profileringsgrupper

Det nya grupp-API:et visar hur lång tid projektinläsningens olika steg tar i felsökningspanelen, tillsammans med befintlig profilering av QGIS start. Det gör det möjligt att hitta orsaker till långsam projektinläsning.

Att göra: Prestandaproblem orsakas oftast av ett eller flera lager. Det vore därför bra att dela upp inläsningstiden för varje lager ytterligare. För ett WFS-lager skulle man till exempel kunna visa tiden för den första förfrågan om serverns kapaciteter eller andra förfrågningar. Lägg också till en grupp med profileringstider för kartrendering så att det framgår vilka lager som gör kartuppdateringen långsam.

I nuvarande form visas endast den sammanlagda inläsningstiden för varje lager.

![bild47](images/entries/85852208-7bca1a80-b7f3-11ea-8882-b3253622b1b6.webp)

![bild48](images/entries/943a79db68aee3458cb88cacd7a69b66fda3caea.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Bearbetning
### Lägg till hjälptext för parametrar
Hjälptexter kan nu anges för enskilda parametrar.

Texten visas i verktygstipset, i kommandoradsgränssnittet och i bearbetnings-API:et för Python.

![bild55](images/entries/2196bcb0123ced5e180ffb2b9469a65a38dcc41b.webp)

Den här funktionen utvecklades av [Étienne Trimaille](https://api.github.com/users/Gustry)
### Ny algoritm ”Rikta in punkter mot objekt”
Algoritmen beräknar den rotation som krävs för att rikta in punktobjekt efter närmaste objekt i ett annat referenslager. Ett nytt fält i utdatalagret fylls med vinkeln till närmaste referensobjekt i grader medurs.

Symboliken för utdatalagret kan också ställas in så att det beräknade rotationsfältet automatiskt används för att rotera markörsymboler.

En maximal distans för inriktningen kan anges för att undvika att isolerade punkter riktas in efter avlägsna objekt.

Ett exempel är att rikta in punktsymboler för byggnader efter den närmaste vägens riktning med hjälp av ett datadefinierat rotationsvärde som algoritmen genererar.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till en modellbyggaralgoritm för att skapa kataloger
Algoritmen gör det möjligt för modeller att skapa nya filkataloger. Det är användbart när resultat ska skrivas till sökvägar som skapas dynamiskt, till exempel en mapp med aktuellt datum.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till en modellbyggaralgoritm för att ange en projektuttrycksvariabel
En modell kan ange uttrycksvariabler på projektnivå under körningen. Tillsammans med de nya [algoritmerna för export av utskriftslayouter](https://github.com/qgis/QGIS/pull/36916) gör det att modeller dynamiskt kan ange variabler som används i en layout före export.

Funktionen portades från <https://gis.stackexchange.com/questions/359386>

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till bearbetningsalgoritmer för att exportera en utskriftslayout som PDF eller bild
Modeller kan exportera utskriftslayouter från det aktuella projektet. Du kan till exempel skapa en modell i projektet som exporterar en viss uppsättning layouter till angivna kataloger. Då kan du enkelt exportera projektet på nytt i en enda åtgärd i stället för att öppna och exportera varje layout manuellt.

Med de nya möjligheterna att använda uttrycksbaserade utdatafiler i modeller kan layouterna dessutom automatiskt exporteras till en mapp med aktuellt datum, som också kan ingå i filnamnen.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Lägg till en algoritm för att spara objekt till fil
Det finns nu en inbyggd bearbetningsalgoritm som sparar vektorobjekt till en filbaserad datamängd i en modell. Två avancerade funktioner låter användaren skicka alternativ för datamängden och lagret vidare till GDAL.

![bild56](images/entries/b238631365830b019300700cf59c3a8dd3d05a4f.webp)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Algoritm för att exportera layoutatlas som PDF
En ny bearbetningsalgoritm i QGIS gör det möjligt att exportera en kartatlas till PDF. Den motsvarar den nyligen införda algoritmen för att exportera atlaslayouter som bilder.

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Ny algoritm ”Platta ut relation”
Algoritmen plattar ut alla relationer för ett vektorlager och exporterar ett enda lager med ett huvudobjekt per relaterat objekt. Huvudobjektet innehåller alla attribut för de relaterade objekten.

Den är avsedd som ett snabbt sätt att denormalisera en relation i ett projekt, till exempel för export till CSV.

Den här funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritm för att exportera atlaslayout som bild
En ny inbyggd bearbetningsalgoritm har lagts till för att exportera layoutatlaser som bilder.

Det är användbart i modeller där fjärrlagrade datamängder bearbetas för att användas som atlasens täckningslager.

![bild57](images/entries/e4f315e60743577c9f45ad44643fd5ba9778c040.webp)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Ny algoritm för cellstatistik
Vi har lagt till rasteranalysalgoritmen **Cellstatistik**. Den beräknar statistik cell för cell över en stapel av rasterlager och tar hänsyn till NoData. Följande funktioner finns i den aktuella implementationen:

|
- Summa
- Medelvärde
- Median
- Standardavvikelse
- Varians
- Maximum
- Minimum
- Majoritet (vanligaste värdet)
- Minoritet (ovanligaste värdet)
- Variationsbredd (max − min)
- Variationsrikedom (antal unika värden)

![bild49](images/entries/fca13f48b118ed13ebe84191a226ca0e20c37bfa.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Ny algoritm för frekvens av lika värden
Vi har lagt till nya rasteralgoritmer som arbetar lokalt cell för cell i en rasterstapel. Algoritmen för lika med-frekvens beräknar för varje cell hur många gånger värdena i indatarastren är lika med värdet i ett värderaster.

![bild50](images/entries/e368e10cfa5e19992176930121e0cb846c3d1ca8.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Ny algoritm för frekvens av värden som är större än tröskelvärdet
Vi har lagt till rasteralgoritmer som arbetar lokalt cell för cell i en rasterstapel. Algoritmen för större än-frekvens beräknar för varje cell hur många gånger värdena i indatarastren är större än värdet i ett värderaster.

![bild51](images/entries/97228db861367c2875dab0533ab616bb2ac2432c.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Ny algoritm för frekvens av värden som är mindre än tröskelvärdet
Vi har lagt till rasteralgoritmer som arbetar lokalt cell för cell i en rasterstapel. Algoritmen för mindre än-frekvens beräknar för varje cell hur många gånger värdena i indatarastren är mindre än värdet i ett värderaster.

![bild52](images/entries/114853cd3d7c245b56edea0024704c853997275c.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Ny algoritm för lägsta position i rasterstapeln
Vi har lagt till verktyg för att analysera positioner för rastervärden i den nya QGIS-versionen: Algoritmen *Lägsta position i rasterstapeln* beräknar för varje cell positionen för rastret med lägst värde i en rasterstapel. Positionerna räknas från 1 till det totala antalet indataraster. Indatarastrens ordning är relevant för algoritmen.

![bild53](images/entries/f3383f5583c9096b1b8d1873679e1a495fac0485.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Ny algoritm för högsta position i rasterstapeln
Vi har lagt till verktyg för att analysera positioner för rastervärden i den nya QGIS-versionen: Algoritmen *Högsta position i rasterstapeln* beräknar för varje cell positionen för rastret med högst värde i en rasterstapel. Positionerna räknas från 1 till det totala antalet indataraster. Indatarastrens ordning är relevant för algoritmen.

![bild54](images/entries/a730b8c1566c99bdebff09c783ae320b0c138d76.webp)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
### Läs in bearbetningsresultat i en lagergrupp
Du kan nu ange ett gruppnamn så att utdatalager som läggs till i projektet med alternativet *Öppna utdatafil efter algoritmkörning* samlas i en grupp. Då går det att samla utdata från flera bearbetningsalgoritmer och enkelt hitta dem i lagerträdet, ta bort eller exportera dem eller växla deras synlighet. ![image58](images/entries/414c68839518d5b658d6e6f1565f6c27e1f4336f.gif)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Lägg till en algoritm för zonstatistik som skapar nya utdata
Tidigare uppdaterade algoritmen alltid den ursprungliga datakällan genom att lägga till fält vid beräkning av zonstatistik. En ny algoritm för zonstatistik skapar i stället nya utdata. Funktionen genomför [funktionsförslaget 29504](https://github.com/qgis/QGIS/issues/29504).

Funktionen utvecklades av [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Lägg till en geometriparameter för bearbetning
En ny `QgisProcessingParameterGeometry` har lagts till för att skicka geometrier som parameter till bearbetningsalgoritmer.

Det gör det möjligt att skicka enkla geometrier till algoritmer utan ett indatalager.

De omedelbara användningsfallen är:
- Algoritmer som behöver bearbeta geometrier atomärt.
- Delegering från överordnade algoritmer.
- Användning av QGIS-bearbetning utan grafiskt gränssnitt i fristående bearbetningsverktyg.

Funktioner:
- Parametern är kompatibel med strängparametrar eftersom värdet kan skickas som välkänd text (WKT).
- Widgeten har för närvarande ett enkelt textfält där värdet anges som WKT.

Den här funktionen utvecklades av [David Marteau](https://api.github.com/users/dmarteau)
### Lägg till ett gränssnitt för att avgöra om programmet kan avslutas säkert
Ett gränssnitt har lagts till som låter insticksmoduler och skript registrera egen logik för att förhindra att QGIS avslutas. Därmed kan de avgöra om det finns osparade ändringar som bör sparas eller förkastas innan QGIS avslutas. Funktionen har redan införts i konsolens skriptredigerare, som förhindrar dataförlust genom att fråga användaren vid osparade ändringar.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Program- och projektalternativ
### Lista tillgängliga GDAL-vektordrivrutiner
I fönstret med GDAL-inställningar i QGIS finns nu fliken *Vektordrivrutiner*. Den listar alla tillgängliga GDAL-vektordrivrutiner och låter dig aktivera eller inaktivera dem. När flera drivrutiner kan öppna en viss datatyp kan du välja vilken som ska användas. Både FileGDB och OpenFileGDB kan till exempel importera .gdb-filer, men FileGDB kan inte öppna filer i version 9.x. Då kan du inaktivera FileGDB så att data läses in med OpenFileGDB i stället.

Funktionen hanterar direkt begränsningarna som beskrivs i [ärende 18738](https://github.com/qgis/QGIS/issues/18738).

![bild59](images/entries/5cc48d8ea8bc276446f8eae4a1c838e0d1f91a40.webp)

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Identifiera GRASS installationsmapp i macOS
macOS hade tidigare en plattformsspecifik parameter, Grass7Utils.GRASS_FOLDER. Den orsakade krascher för många användare med flera QGIS-installationer eller felaktiga kataloginställningar. Parametern har tagits bort och ersatts med miljövariabeln GISBASE, som ofta används som installationskatalogens rot i GRASS-skript. Det motsvarar beteendet vid identifiering av GRASS i Windows. Om GISBASE saknas, vilket är standard, söks GRASS-kataloger i `QgsApplication.prefixPath()` när programmet är paketerat i ett paket. Om ingen hittas söker programmet efter en fristående GRASS-installation. Det nya beteendet följer metoden för bearbetningsverktygen GDAL och SAGA.

Det här löser [ärende 38595](https://github.com/qgis/QGIS/issues/38595).

![bild60](images/entries/e59bb83513293830df8ec4dcf825247b14dacc98.webp)

Den här funktionen utvecklades av [Lutra Consulting (Peter Petrik)](https://api.github.com/users/PeterPetrik)
## Bläddrare
### Visa fält i datakällor
Första delen av QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/171>

Visar fältkolumner i datakällor för leverantörer som implementerar anslutnings-API:et:
- PG
- GPKG
- SpatiaLite
- MSSQL

Följande åtgärder stöds för fält:
- lägg till nytt fält
- ta bort fält

![bild61](images/entries/87223743-a4b7e700-c37f-11ea-88a3-4b371bfadf89.gif)

![bild62](images/entries/d4e761ad977a712aa1fc1fbc65d61c886e6e79fb.webp)

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
## Dataleverantörer
### Anslutningar till ArcGIS Vector Tile Service
Ett alternativ för att skapa anslutningar till ArcGIS Vector Tile Services har lagts till så att användarna enkelt kan läsa in vektorplattelager från ArcGIS Servers vektorplattetjänster. Det ger också stöd för autentisering, konfiguration och en egen referer-sträng för anslutningarna.

Ändringen lägger till särskilda gränssnittsalternativ för att lägga till och konfigurera anslutningar till ESRI:s vektorplattetjänster. Tjänsterna använder det vanliga ramverket för vektorplattor för att hämta data men kan läggas till direkt via VectorTileService-API:ets slutpunkt på ArcGIS Server.

När en användare lägger till ett lager från en VectorTileService läses serverns standardstil och etikettering för lagret in automatiskt.

![bild63](images/entries/e31c882fa9552ed6bd247f0092305ae8c153948a.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Vidarebefordra tillit till lagermetadata
Flaggan för tillit på projektnivå används endast för att läsa vektorlagrets utbredning från XML, inte från dataleverantören.

Flaggan fanns inte på vektorlagrets eller dataleverantörens nivå. En ny läsflagga i QgsMapLayer förmedlar tilliten till lagermetadata från projektets läsflagga, och en ny leverantörsflagga anger att datakällans konfiguration kan litas på.

När datakällans konfiguration betros kan leverantören använda uppskattade metadata och säkerställa att primärnyckeln är unik och att identifierbar geometrityp och SRID motsvarar de begärda värdena.

Den här funktionen utvecklades av [rldhont](https://api.github.com/users/rldhont)
### Lägg till stöd för virtuella kolumner i Oracle
Stöd för virtuella (genererade) Oracle-kolumner har lagts till och definieras så här:

`sql CREATE TABLE QGIS.GENERATED_COLUMNS ( "pk" INTEGER PRIMARY KEY, "generated_field" GENERATED ALWAYS AS ('test:' || "pk") VIRTUAL);`

**Obs!** Det går inte att definiera en genererad kolumn för ett SDO_GEOMETRY-fält i Oracle.

När du skapar ett nytt objekt är det genererade fältet än så länge redigerbart, trots att det borde vara skrivskyddat. En ny API-metod behövs för att hämta skrivskyddade fält från leverantören, enligt diskussionen i [ärende 35995](https://github.com/qgis/QGIS/pull/35995#issuecomment-633055700).

Den här funktionen utvecklades av [Julien Cabieces](https://api.github.com/users/troopa81)
### Lägg till avancerade alternativ för dataimport
En ny funktion gör det möjligt att ange avancerade parametrar när lager importeras med OGR-datakällan. Det öppnar många nya möjligheter, särskilt när förväntade problem med datamängder behöver kringgås.

![bild64](images/entries/e1c7474d19828b39f5872b289a1e8ba994556a10-1.webp)

![bild65](images/entries/4a2d99c6ef6ec12e5f63a29ad00d9ebc3cd534e2.webp)

Den här funktionen utvecklades av [Even Rouault](https://api.github.com/users/rouault)
## QGIS Server
### Sortering i QGIS Servers WFS3-API
Lägger till sorteringsstöd i QGIS Servers WFS3-API

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Insticksmodul för QGIS Servers startsida
En insticksmodul för QGIS Servers startsida har skapats som en C++-portning av <https://github.com/elpaso/qgis-server-landing-page-plugin>

![bild66](images/entries/a2254bbef892835317a9f608afd8bd3722ee4b38.gif)

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Miljövariabel för att inaktivera GetPrint och förhindra inläsning av layouter
Den nya miljövariabeln `QGIS_SERVER_DISABLE_GETPRINT` i QGIS Server förhindrar att layouter läses in när projekt öppnas och inaktiverar WMS-anropet GetPrint. Det förbättrar projektens inläsningstid.

Den här funktionen finansierades av [Ifremer](https://wwz.ifremer.fr)

Den här funktionen utvecklades av [3Liz](https://www.3liz.com)
### Miljövariabel för att lita på lagermetadata i serverinställningarna
Förtroende för lagermetadata kan anges på projektnivå. En ny flagga för projektinläsning har lagts till som gör det möjligt att tvinga fram detta förtroende.

För QGIS Server kan alternativet för tillförlitliga lagermetadata åsidosättas med miljövariabeln `QGIS_SERVER_TRUST_LAYER_METADATA`.

Den här funktionen finansierades av [Ifremer](https://wwz.ifremer.fr)

Den här funktionen utvecklades av [3Liz](https://www.3liz.com)
## Viktiga rättningar
### Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Det är nästan omöjligt att rulla attributtabellen för ett lager som lagts till med ”Leverantör för avgränsad text” | [#38068](https://github.com/qgis/QGIS/issues/38068) | [PR #38735](https://github.com/qgis/QGIS/pull/38735) | [PR #38745](https://github.com/qgis/QGIS/pull/38745) |
| Stöd för API-nycklar via frågesträngen för API som implementerar OGC API – Features | [#38436](https://github.com/qgis/QGIS/issues/38436) | [PR #38738](https://github.com/qgis/QGIS/pull/38738) | Ej tillämpligt |
| Anpassat referenssystem växlar inte alltid korrekt parametrar från WKT- till Proj-sträng | [#38689](https://github.com/qgis/QGIS/issues/38689) | Kan inte återskapa felet |  |
| OGC API Features-klienten använder alltid limit=1000 | [#38666](https://github.com/qgis/QGIS/issues/38666) | Kan inte återskapa felet |  |
| Export till GeoPackage ändrar fälttyp från DATE till DATETIME | [#37857](https://github.com/qgis/QGIS/issues/37857) | Inte ett fel |  |
| Datumfält i CSV tolkas som tidstyp | [#38091](https://github.com/qgis/QGIS/issues/38091) | [PR #38741](https://github.com/qgis/QGIS/pull/38741) | Ej tillämpligt |
| Skillnad i koordinattransformation mellan QGIS och Proj | [#38190](https://github.com/qgis/QGIS/issues/38190) | Användningsproblem |  |
| gdal_rasterize fungerar inte när filnamnet innehåller ”&” | [#38674](https://github.com/qgis/QGIS/issues/38674) | [PR #38743](https://github.com/qgis/QGIS/pull/38743) | [PR #38747](https://github.com/qgis/QGIS/pull/38747) |
| Kärndump när identifieringsverktyget används på en vektorpolygon | [#36213](https://github.com/qgis/QGIS/issues/36213) | Redan åtgärdat |  |
| Fel i rasterhistogrammet i QGIS 3.10.8 (LTR) | [#38298](https://github.com/qgis/QGIS/issues/38298) | [PR #38769](https://github.com/qgis/QGIS/pull/38769) | Att göra |
| [Postgres] Det går inte att redigera attribut utan primärnyckel | [#37917](https://github.com/qgis/QGIS/issues/37917) | Enligt min mening inget fel |  |
| Byte av WMS-format för informationsutdata ger: CRITICAL QTableWidget: cannot insert an item that is already owned by another QTableWidget | [#37215](https://github.com/qgis/QGIS/issues/37215) | [PR #38770](https://github.com/qgis/QGIS/pull/38770) | [PR #38783](https://github.com/qgis/QGIS/pull/38783) |
| Spara som GeoPackage: TEXT-fält konverteras till TEXT(255) | [#25405](https://github.com/qgis/QGIS/issues/25405) | Redan åtgärdat |  |
| Verktyget ”Sammanfoga attribut efter närmaste” väljer som standard ”Ingen” när maxavståndet är 0 | [#38761](https://github.com/qgis/QGIS/issues/38761) | [PR #38773](https://github.com/qgis/QGIS/pull/38773) | Nej, inte lämpligt (se [PR #38778](https://github.com/qgis/QGIS/pull/38778)) |
| Redigeringar försvinner i lager i samma transaktionsgrupp | [#38697](https://github.com/qgis/QGIS/issues/38697) | [PR #38779](https://github.com/qgis/QGIS/pull/38779) + [PR #38780](https://github.com/qgis/QGIS/pull/38780) | [PR #38824](https://github.com/qgis/QGIS/pull/38824) |
| Förhandsvisningen i uttrycksbyggaren låser sig om objektets id är högre än högsta tillgängliga objekt-id | [#38646](https://github.com/qgis/QGIS/issues/38646) | [PR #38797](https://github.com/qgis/QGIS/pull/38797) | Ej tillämpligt |
| VectorFileWriter/OGR-datakälla: kringgå fel i GDAL 3.1.x vid skapande av XLSX och ODS | Inte rapporterat | [PR #38837](https://github.com/qgis/QGIS/pull/38837) | [PR #38853](https://github.com/qgis/QGIS/pull/38853) |
| Kontrollen för koordinatoperationer: Undvik att upprepa tillämpningsområde och kommentarer | Inte rapporterat | [PR #38847](https://github.com/qgis/QGIS/pull/38847) | Ej tillämpligt |
| Programmet fryser när attributtabellen för ett WFS-lager visas | [#37224](https://github.com/qgis/QGIS/issues/37224) | [PR #38952](https://github.com/qgis/QGIS/pull/38952) | [PR #38956](https://github.com/qgis/QGIS/pull/38956) |
| OGR-fel vid redigering av en KML-fil | [#39087](https://github.com/qgis/QGIS/issues/39087) | [GDAL-ändring 72e1a4d7c96e0381d2d335857697b5f8e1668450](https://github.com/OSGeo/gdal/commit/72e1a4d7c96e0381d2d335857697b5f8e1668450) | Bakåtporterat även till GDAL 3.1-grenen |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| När PostGIS-lager utan angiven geometri läses in läses alla objekt in i attributtabellen. | [PR #35367](https://github.com/qgis/QGIS/pull/35367) [#38565](https://github.com/qgis/QGIS/issues/38565) | Endast bakåtportering | [PR #38736](https://github.com/qgis/QGIS/pull/38736) |
| Server-API: det aktuella projektet kan inte längre anges | [#38755](https://github.com/qgis/QGIS/issues/38755) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) |
| PostGIS-lager som sparats i ett 3.10-projekt läses inte in korrekt i 3.14 | [#38567](https://github.com/qgis/QGIS/issues/38567) | [PR #38763](https://github.com/qgis/QGIS/pull/38763) | Ej tillämpligt |
| Server WFS-T 1.1.0: fel skiftläge för totalUpdated, totalInserted och totalDeleted | [#38558](https://github.com/qgis/QGIS/issues/38558) | [PR #38764](https://github.com/qgis/QGIS/pull/38764) | Att göra |
| Servern kraschar vid GetLegendGraphics när RULE saknas. | [#38766](https://github.com/qgis/QGIS/issues/38766) | [PR #38775](https://github.com/qgis/QGIS/pull/38775) | [PR #38794](https://github.com/qgis/QGIS/pull/38794) |
| Formulärvyn fastnar vid det senast visade värdet som inte är NULL för vissa attribut när man bläddrar i data | [#38552](https://github.com/qgis/QGIS/issues/38552) | [PR #38801](https://github.com/qgis/QGIS/pull/38801) | Att göra |
| Markörlinjens enkla markör ignorerar inställningen för att följa linjens riktning vid åsidosatt rotation | [#38716](https://github.com/qgis/QGIS/issues/38716) | [PR #38815](https://github.com/qgis/QGIS/pull/38815) |  |
| Det går inte att docka widgeten ”Snappningsalternativ” | [#38604](https://github.com/qgis/QGIS/issues/38604) | Fungerar för mig |  |
| Det går inte att läsa PG-datakällor som sparats i 3.10 med kombinationen tjänst/autentisering | [#38809](https://github.com/qgis/QGIS/issues/38809) | [PR #38833](https://github.com/qgis/QGIS/pull/38833) | Ej tillämpligt |
| Knappen ”Avbryt” i DB Manager stoppar inte frågan | [#38092](https://github.com/qgis/QGIS/issues/38092) | [PR #38870](https://github.com/qgis/QGIS/pull/38870) | Ej tillämpligt |
| Förbättring i GDAL relaterad till [#38092](https://github.com/qgis/QGIS/issues/38092) | [#38092](https://github.com/qgis/QGIS/issues/38092)2 | <https://github.com/OSGeo/gdal/pull/2953#event-3788638320> | Ej tillämpligt |
| Problem med förskjutning av värden när ett nytt fält skapas i DB Manager | [#38800](https://github.com/qgis/QGIS/issues/38800) | Fungerar för mig |  |
| Problem med VUV WMS | [#38924](https://github.com/qgis/QGIS/issues/38924) | Fungerar för mig |  |
| Datakällhanteraren: fönstret för WMS/WMTS kan inte storleksändras | [#38903](https://github.com/qgis/QGIS/issues/38903) | Fungerar för mig, väntar på återkoppling |  |
| Formulärflikens alternativ ”Visa som gruppruta” sparas eller tillämpas inte | [#38539](https://github.com/qgis/QGIS/issues/38539) | Fungerar för mig |  |
| Skalspärren ignoreras vid panorering av kartan | [#38953](https://github.com/qgis/QGIS/issues/38953) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | Ej tillämpligt |
| Zooma till lager åsidosätter låst skala | [#38417](https://github.com/qgis/QGIS/issues/38417) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | Ej tillämpligt |
| Upprepade kolumnnamn orsakar visningsproblem i DB Manager | [#38976](https://github.com/qgis/QGIS/issues/38976) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | Ej tillämpligt |
| ”show search_path” returnerar 0 rader | [#38975](https://github.com/qgis/QGIS/issues/38975) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | Ej tillämpligt |
| PG NOTIFY är inte tillgängligt | [#38986](https://github.com/qgis/QGIS/issues/38986) | Fungerar för mig |  |
| Åtgärda namnbyte av PG-schema i DB Manager | [#38998](https://github.com/qgis/QGIS/issues/38998) | [PR #39000](https://github.com/qgis/QGIS/pull/39000) | Ej tillämpligt |
| Flera problem med användarupplevelsen för PG-objekt i QGIS webbläsarpanel | [#39001](https://github.com/qgis/QGIS/issues/39001) | [PR #39006](https://github.com/qgis/QGIS/pull/39006) | Ej tillämpligt |
| Virtuellt vektorlager läses inte in korrekt i Windows | [#35016](https://github.com/qgis/QGIS/issues/35016) | Fungerar för mig i Windows/aktuell master |  |
| DB Manager: PostgreSQL-fältkommentarer visas inte korrekt | [#38394](https://github.com/qgis/QGIS/issues/38394) | [PR #39026](https://github.com/qgis/QGIS/pull/39026) |  |
| Endast första raden visas för PostGIS-rastertabellen i DB Managers förhandsvisning och när lagret läggs till på kartduken | [#39017](https://github.com/qgis/QGIS/issues/39017) | [PR #39039](https://github.com/qgis/QGIS/pull/39039) | Ej tillämpligt |
| Felaktig PostGIS-fråga vid identifiering av relationer | [#39036](https://github.com/qgis/QGIS/issues/39036) |  |  |
| Många ytterligare tabeller som redan finns i projektet läses in när projektet öppnas på grund av lagerberoenden | [#39025](https://github.com/qgis/QGIS/issues/39025) | [PR #39043](https://github.com/qgis/QGIS/pull/39043) | Ej tillämpligt |
| Delvis rättning av felaktig tilldelning av rastervärden till symboliken Palett/unika värden eller enbands pseudofärger | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39071](https://github.com/qgis/QGIS/pull/39071) | Ej tillämpligt |
| Tillåt inställning av precision för klassificering med enbands pseudofärg | Inte rapporterat | [PR #39079](https://github.com/qgis/QGIS/pull/39079) |  |
| Fullständig rättning av felaktig tilldelning av rastervärden till symboliken Palett/unika värden eller enbands pseudofärger | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39088](https://github.com/qgis/QGIS/pull/39088) | Riskabelt |
| Fel i id-sekvensen när ett objekt läggs till | [#39093](https://github.com/qgis/QGIS/issues/39093) | Fungerar för mig |  |
| Export av rapport till PDF får QGIS att krascha om ingen layout är i redigeringsläge | [#39086](https://github.com/qgis/QGIS/issues/39086) | [PR #39135](https://github.com/qgis/QGIS/pull/39135) | Att göra |
| PG-raster: flyttalsraster visar inte nodatavärden korrekt i master/3.14 | [#39142](https://github.com/qgis/QGIS/issues/39142) | [#39142](https://github.com/qgis/QGIS/issues/39142) |  |
| Undantag från Python-API-anropet QgsAbstractDatabaseProviderConnection::TableProperty konverteras inte till QgsProviderConnectionException | [#39151](https://github.com/qgis/QGIS/issues/39151) | [PR #39152](https://github.com/qgis/QGIS/pull/39152) | Ej tillämpligt |
| DB Manager kan inte visa PostGIS-kolumnen geography | [#37666](https://github.com/qgis/QGIS/issues/37666) | [PR #39154](https://github.com/qgis/QGIS/pull/39154) | Ej tillämpligt |
| QGIS fryser när ett fält sätts till NULL via fältkalkylatorn | [#39178](https://github.com/qgis/QGIS/issues/39178) | [PR #39257](https://github.com/qgis/QGIS/pull/39257) | Att göra |
| Lager X: Objektet har för många attribut (5 förväntades, 7 togs emot) när ”Automatiskt skapande av transaktionsgrupp” är aktiverat | [#39230](https://github.com/qgis/QGIS/issues/39230) | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | [PR #39278](https://github.com/qgis/QGIS/pull/39278) |
| Ej rapporterad krasch när dataleverantörens lastError anropas trots att inga fel finns | Inte rapporterat | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | Ej tillämpligt |
| Krasch vid digitalisering av ett objekt när transaktionsgruppen är aktiverad (efter att ha sparat) | [#39265](https://github.com/qgis/QGIS/issues/39265) | [PR #39283](https://github.com/qgis/QGIS/pull/39283) |  |
| Transaktionsgrupper: Andra lager än det aktuella blir oredigerbara efter att ändringarna sparats | [#39282](https://github.com/qgis/QGIS/issues/39282) | [PR #39286](https://github.com/qgis/QGIS/pull/39286) | Inte kritiskt |
| OGR decodeUri: var tolerant mot skiftläge i layerName | Inte rapporterat men påverkar QGIS-dokumentationen | [PR #39328](https://github.com/qgis/QGIS/pull/39328) | Ej tillämpligt |
| Felaktig hantering av filändelser i länkar när lagernamnet innehåller punkter | Inte rapporterat | [PR #39346](https://github.com/qgis/QGIS/pull/39346) | Ej tillämpligt |
| Lösenord URL-kodas före base64-kodning för HTTP Basic-autentisering | [#39243](https://github.com/qgis/QGIS/issues/39243) | [PR #39347](https://github.com/qgis/QGIS/pull/39347) | [PR #39382](https://github.com/qgis/QGIS/pull/39382) |
| QGIS kraschar i inställningsmenyn om språket inte är engelska | [#39430](https://github.com/qgis/QGIS/issues/39430) | [PR #39434](https://github.com/qgis/QGIS/pull/39434) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem med visning av nät och kartdukens rotation | [#35147](https://github.com/qgis/QGIS/issues/35147) | [PR #38795](https://github.com/qgis/QGIS/pull/38795)/files | Nej, inte kritiskt |
| Krasch vid försök att använda nät | [#31773](https://github.com/qgis/QGIS/issues/31773) | Kan inte återskapa felet |  |
| Hanteraren för rumsliga bokmärken fungerar fel och får programmet att krascha | [#35348](https://github.com/qgis/QGIS/issues/35348) | Kan inte återskapa felet |  |
| Segmenteringsfel 11 när QGIS avslutas i macOS | Inte rapporterat | [PR #38806](https://github.com/qgis/QGIS/pull/38806) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| Krasch när en ny MSSQL-anslutning skapas i macOS | [#35026](https://github.com/qgis/QGIS/issues/35026) | [PR #39084](https://github.com/qgis/QGIS/pull/39084) | annat paketeringssystem … |
| qgis_process installeras på fel plats på macOS | [#38447](https://github.com/qgis/QGIS/issues/38447) | [Mac Packager-ändring 97b0ec974e2309e447ebb69c4117580db27af6f0](https://github.com/qgis/QGIS-Mac-Packager/commit/97b0ec974e2309e447ebb69c4117580db27af6f0) | Ej tillämpligt |
| Kan inte köra GRASS-insticksmodulen i macOS | [#32511](https://github.com/qgis/QGIS/issues/32511) | [Mac Packager-ändring 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | annat paketeringssystem … |
| Bearbetning: GRASS r.drain misslyckas på macOS: ”No module named site”, ”Raster not found” | [#36126](https://github.com/qgis/QGIS/issues/36126) | [Mac Packager-ändring 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | annat paketeringssystem … |
| Alternativdialogrutan för Grass7-verktygslådan bör låta användaren ange sökvägen till GRASS-programfilen och åsidosätta Grass7Utils.command. | [#29454](https://github.com/qgis/QGIS/issues/29454) | Kan inte återskapa felet |  |
| Felaktig sökväg för GRASS-insticksmodulen i QGIS 3.14 | [#38595](https://github.com/qgis/QGIS/issues/38595) | [PR #38840](https://github.com/qgis/QGIS/pull/38840) | annat paketeringssystem … |
| Dialogrutan för utskrift eller sidinställningar saknas i macOS | [#30791](https://github.com/qgis/QGIS/issues/30791) | Kan inte återskapa felet |  |
| Startbilden ligger kvar medan dialogrutan ”Hantera ogiltiga lager” är öppen | [#34784](https://github.com/qgis/QGIS/issues/34784) | [PR #38842](https://github.com/qgis/QGIS/pull/38842) | Olämpligt |
| Fel i popupfönstret med QGIS licensvillkor | [#38588](https://github.com/qgis/QGIS/issues/38588) | Kan inte återskapa felet |  |
| Bilder kan inte längre läsas in i anpassade formulär | [#30833](https://github.com/qgis/QGIS/issues/30833) | Redan rättat genom [Mac Packager-ärende 3](https://github.com/qgis/QGIS-Mac-Packager/issues/3) | Olämpligt |
|  | [Mac Packager ärende #83](https://github.com/qgis/QGIS-Mac-Packager/issues/83) | [Mac Packager-ändring 36f86759649abc4cb8f6875f6ad934070c13d56e](https://github.com/qgis/QGIS-Mac-Packager/commit/36f86759649abc4cb8f6875f6ad934070c13d56e) | annat paketeringssystem … |
| Projektioner läses inte in i nattbygget för macOS | [#38919](https://github.com/qgis/QGIS/issues/38919) | [PR #38922](https://github.com/qgis/QGIS/pull/38922) | annat paketeringssystem … |
| Lager i .osm-format läses inte in | [Mac Packager-ärende #84](https://github.com/qgis/QGIS-Mac-Packager/issues/84) | Kan inte återskapa felet | Fungerar i 3.10 |
| Python-paketet metadata saknas | [Mac Packager-ärende #87](https://github.com/qgis/QGIS-Mac-Packager/issues/87) | [Mac Packager-ändring 7c94749579acaf059e9b6c5094c7a2cb74d17f7a](https://github.com/qgis/QGIS-Mac-Packager/commit/7c94749579acaf059e9b6c5094c7a2cb74d17f7a) | annat paketeringssystem … |
| GeoPDF-export misslyckas | [Mac Packager-ärende #75](https://github.com/qgis/QGIS-Mac-Packager/issues/75) | Fungerar nu med qgis-deps-0.5.5 | annat paketeringssystem … |
| GRASS-konsolen fungerar inte på Mac | [#38961](https://github.com/qgis/QGIS/issues/38961) | [Mac Packager-ändring bfc4ca0717de0e496d98f91e7a28e85216763ab1](https://github.com/qgis/QGIS-Mac-Packager/commit/bfc4ca0717de0e496d98f91e7a28e85216763ab1) | annat paketeringssystem … |
| Insticksmodulen Bearbetning får QGIS att krascha i nattbygget för macOS | [#38960](https://github.com/qgis/QGIS/issues/38960) | [PR #38973](https://github.com/qgis/QGIS/pull/38973) | annat paketeringssystem … |
| Programmet kraschar när ett filnamn klistras in | [#38939](https://github.com/qgis/QGIS/issues/38939) | Kan inte återskapa felet |  |
| Felaktig standardsökväg för Python i QGIS Server på macOS | [#29843](https://github.com/qgis/QGIS/issues/29843) | [Mac Packager-ändring 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | annat paketeringssystem … |
| qgis_map.fcgi hittar inte biblioteken på macOS | [#29399](https://github.com/qgis/QGIS/issues/29399) | [Mac Packager-ändring 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | annat paketeringssystem … |
| GRASS-datakällan kan inte hämta projektionen | [#31397](https://github.com/qgis/QGIS/issues/31397) | [Mac Packager-ändring bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95](https://github.com/qgis/QGIS-Mac-Packager/commit/bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95) | annat paketeringssystem … |
| QGIS kraschar vid start på Mac | [#38858](https://github.com/qgis/QGIS/issues/38858) | Skadad användarprofil | Ej tillämpligt |
| Datakällor kan inte öppna volymer i macOS | [#29702](https://github.com/qgis/QGIS/issues/29702) | [PR #39096](https://github.com/qgis/QGIS/pull/39096) | Nej, inte kritiskt |
| MetaSearch: Oväntat nyckelordsargument ”auth” | [#38074](https://github.com/qgis/QGIS/issues/38074) | Kan inte återskapa felet i master | annat paketeringssystem … |
| Inga QGIS-insticksmoduler hittades i /Applications/QGIS3.10.app/Contents/MacOS/../PlugIns/qgis | [#39044](https://github.com/qgis/QGIS/issues/39044) | Kan inte återskapa felet i master | annat paketeringssystem … |
| QGIS webbläsarpanel hittar inte alla anslutna enheter | [#24641](https://github.com/qgis/QGIS/issues/24641) | Dubblett av [#29702](https://github.com/qgis/QGIS/issues/29702) för macOS |  |
| Inställningarna för GRASS-datakällan hindrar aktivering av OTB | [#39112](https://github.com/qgis/QGIS/issues/39112) | Kan inte återskapa felet i master |  |
| Det går inte att öppna GeoJSON-vektor via HTTP på Windows och macOS | [#37107](https://github.com/qgis/QGIS/issues/37107) | ”[Mac Packager-incheckning d06bc3ac933c75071f36937aaf8189920dccc503](https://github.com/qgis/QGIS-Mac-Packager/commit/d06bc3ac933c75071f36937aaf8189920dccc503) | annat paketeringssystem … |
| QGIS 3.0.1 kraschar vid inzoomning medan en nod flyttas | [#26509](https://github.com/qgis/QGIS/issues/26509) | Kan inte återskapa felet |  |
| Krasch vid byte av användarprofil (för tidigt?) | [#26993](https://github.com/qgis/QGIS/issues/26993) | Kan inte återskapa felet |  |
| Avbröts vid felsökning av Python-insticksmodul med pdb | [#27201](https://github.com/qgis/QGIS/issues/27201) | Går inte att återskapa/ogiltigt |  |
| Anpassning: Widgetväljaren kan inte välja en ikon i verktygsfältet när den ingår i en ikongrupp | [#22967](https://github.com/qgis/QGIS/issues/22967) | [PR #39209](https://github.com/qgis/QGIS/pull/39209) | Inte kritiskt |
| QGIS på macOS kan spara filer i qgz-format men öppnar dem inte | [#39204](https://github.com/qgis/QGIS/issues/39204) | Kan inte återskapa felet |  |
| Muspekaren byter ständigt typ | [#32947](https://github.com/qgis/QGIS/issues/32947) | Förmodligen önskad funktion, inget fel |  |
| Fel i aggregeringsfunktionen i macOS-versionen | [#32932](https://github.com/qgis/QGIS/issues/32932) | Kan inte återskapa felet i master | annat paketeringssystem … |
| Rensning av filter i Snappningsverktygsfältet → Redigera avancerad konfiguration orsakar en krasch | [#29750](https://github.com/qgis/QGIS/issues/29750) | Kan inte återskapa felet i master |  |
| Fönstret för fästinställningar är svårläst i mörkt kartläge | [#29751](https://github.com/qgis/QGIS/issues/29751) | Redan åtgärdat |  |
| Sammanslagning av raster misslyckas i macOS | [#39213](https://github.com/qgis/QGIS/issues/39213) | Kan inte återskapa felet i master | annat paketeringssystem … |
| Det går inte att hämta information om WFS-objekt i nattbygget för macOS | [#39223](https://github.com/qgis/QGIS/issues/39223) | [Mac Packager-ändring 54872e06a43ef61bf6dae8242e121bd5cec8be11](https://github.com/qgis/QGIS-Mac-Packager/commit/54872e06a43ef61bf6dae8242e121bd5cec8be11) | annat paketeringssystem … |
| QGIS 3.4.10 kraschar – Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | Redan åtgärdat | Redan åtgärdat |
| Export av GRASS-vektor (Spara som …) får QGIS att krascha | [#37508](https://github.com/qgis/QGIS/issues/37508) | [PR #39284](https://github.com/qgis/QGIS/pull/39284) | Att göra |
| Krasch vid inläsning av ett 3D-projekt med höjdmodell och symboler som använder höjdvärde ovanför terrängen | [#35483](https://github.com/qgis/QGIS/issues/35483) | [PR #39287](https://github.com/qgis/QGIS/pull/39287) | Att göra |
| Skapa en 3D-vy från raster | [#37163](https://github.com/qgis/QGIS/issues/37163) | Dubblett av [#35483](https://github.com/qgis/QGIS/issues/35483) | Ej tillämpligt |
| Krasch när kameran flyttas i 3D | ”[#37881](https://github.com/qgis/QGIS/issues/37881) | Kan inte återskapa felet i master |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Felrättningar av Paul Blottiere
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem med radbrytningar vid redigering av uttrycket för ”Titeldekoration” | [#37803](https://github.com/qgis/QGIS/issues/37803) | [PR #38817](https://github.com/qgis/QGIS/pull/38817) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| QGIS Server GetPrint: EXTERNAL_WMS-lager ovanpå QGIS-lager | [#35873](https://github.com/qgis/QGIS/issues/35873) | [PR #38548](https://github.com/qgis/QGIS/pull/38548) | Ej tillämpligt |
| Åtgärdar certifiering av OGC API Features | Inte rapporterat | [PR #37622](https://github.com/qgis/QGIS/pull/37622) | Ej tillämpligt |
| Föråldrad hjälp för gruppalternativen datadefinierad placering av etiketter | [#36680](https://github.com/qgis/QGIS/issues/36680) | [PR #37344](https://github.com/qgis/QGIS/pull/37344) |  |
| Serverns GetFeatureInfo returnerar 0 där det borde returnera NULL | [#37781](https://github.com/qgis/QGIS/issues/37781) | [PR #38807](https://github.com/qgis/QGIS/pull/38807) |  |
| Funktionen z returnerar NaN för en 2D-punktgeometri | [#37772](https://github.com/qgis/QGIS/issues/37772) | [PR #38831](https://github.com/qgis/QGIS/pull/38831) |  |
| Funktionen m returnerar NaN för en 2D-punktgeometri | Inte rapporterat | [PR #38831](https://github.com/qgis/QGIS/pull/38831)/commits/829ee25d431b2b3d1ea08fa8a930bb519ab2dd2f |  |
| processing.algorithmHelp från terminalen (utanför QGIS Desktop) | [#37524](https://github.com/qgis/QGIS/issues/37524) | Kan inte återskapa felet |  |
| Alternativet ”Cacha det sammanfogade lagret i minnet” växlar inte när sammanfogningens egenskaper redigeras | [#37326](https://github.com/qgis/QGIS/issues/37326) | [PR #38838](https://github.com/qgis/QGIS/pull/38838) |  |
| Karttips ska inte visas för osynliga objekt | [#37066](https://github.com/qgis/QGIS/issues/37066) | [PR #38861](https://github.com/qgis/QGIS/pull/38861) |  |
| Sammanfoga objekt: manuellt värde tillämpas inte | [#37659](https://github.com/qgis/QGIS/issues/37659) | [PR #39083](https://github.com/qgis/QGIS/pull/39083) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Paul Blottiere](https://hytech-imaging.fr/)
### Felrättningar av Matthias Kuhn
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Noder i teckenförklaringen överlappar varandra efter infogning | [#38881](https://github.com/qgis/QGIS/issues/38881) | [PR #38882](https://github.com/qgis/QGIS/pull/38882) | Inte kritiskt |
| Dålig prestanda för komplexa teckenförklaringar | [#38890](https://github.com/qgis/QGIS/issues/38890) | [PR #38891](https://github.com/qgis/QGIS/pull/38891) | Inte kritiskt |
| AMS-lager kan inte läggas till när projektets referenssystem saknas | [#38892](https://github.com/qgis/QGIS/issues/38892) | [PR #38893](https://github.com/qgis/QGIS/pull/38893) | Ingen avsikt |
| Prestandaproblem i teckenförklaringen | [#38978](https://github.com/qgis/QGIS/issues/38978) | [PR #39066](https://github.com/qgis/QGIS/pull/39066) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Matthias Kuhn](https://www.opengis.ch/)
### Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| QGIS kraschar när QgsProcessingAlgRunnerTask startas inifrån en funktion | [#38583](https://github.com/qgis/QGIS/issues/38583) | Kommer inte att rättas |  |
| Geometrigeneratorns symbol återges inte om själva objektet inte finns på kartduken | [#38579](https://github.com/qgis/QGIS/issues/38579) | Återkoppling |  |
| Relationswidget i inmatningsformulärets flikar: NULL fylls med data i formuläret | [#38549](https://github.com/qgis/QGIS/issues/38549) | Bakåtporteras inte (för riskabelt) | (Stängt) [#38549](https://github.com/qgis/QGIS/issues/38549) |
| Varning: Formulärberoende lager saknas. Lagret 'layerX' kräver att 'layerY' läses in | [PR #38802](https://github.com/qgis/QGIS/pull/38802) | [PR #38802](https://github.com/qgis/QGIS/pull/38802) | Ej tillämpligt |
| När ett lager bäddas in följer visningsuttrycket för en relationsreferens inte med | [#38422](https://github.com/qgis/QGIS/issues/38422) | Stängd (Funktionsbegäran) |  |
| Kortkommandot Ctrl+C kopierar bara den första cellen, inte hela raden | [#37503](https://github.com/qgis/QGIS/issues/37503) | [PR #38810](https://github.com/qgis/QGIS/pull/38810) |  |
| Om kortkommandot anges för kopiering av objekt slutar Ctrl+C att fungera | [#37401](https://github.com/qgis/QGIS/issues/37401) | Dubblett #37503 |  |
| Ordna kolumner fungerar inte om tabellen är tom | [#38653](https://github.com/qgis/QGIS/issues/38653) | Uppströms (Qt) |  |
| Kopiering och inklistring av stil för formulär ignorerar redigeringswidgetens typ | [#37702](https://github.com/qgis/QGIS/issues/37702) | [PR #38836](https://github.com/qgis/QGIS/pull/38836) |  |
| Behåll ordningen vid dragning och släpp av flera widgetar | [#37038](https://github.com/qgis/QGIS/issues/37038) | [PR #38844](https://github.com/qgis/QGIS/pull/38844) | [PR #39239](https://github.com/qgis/QGIS/pull/39239) |
| QGIS kraschar när QgsAnnotation tas bort i Python | [#36098](https://github.com/qgis/QGIS/issues/36098) | Återkoppling |  |
| Fel i SQL-sats för virtuella lager kan låsa lager på kartduken | [#34378](https://github.com/qgis/QGIS/issues/34378) | [PR #38949](https://github.com/qgis/QGIS/pull/38949) | [PR #39023](https://github.com/qgis/QGIS/pull/39023) |
| Virtuellt fält i virtuellt lager hittas inte | [#38523](https://github.com/qgis/QGIS/issues/38523) | Återkoppling |  |
| Stängd: ID-kolumnen för ett tillfälligt lager identifieras inte när virtuella lager skapas med datakällhanteraren | [#34830](https://github.com/qgis/QGIS/issues/34830) | Kommer inte att rättas |  |
| Virtuellt booleskt fält kan inte användas i virtuella lager | [#31798](https://github.com/qgis/QGIS/issues/31798) | [PR #38957](https://github.com/qgis/QGIS/pull/38957) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| Kan inte skapa ett virtuellt geometrilager baserat på ett virtuellt WKT-fält | [#28265](https://github.com/qgis/QGIS/issues/28265) | Återkoppling |  |
| Stängt: Virtuella fält kan inte filtreras | [#28072](https://github.com/qgis/QGIS/issues/28072) | Inte återskapat |  |
| QGIS kraschar när ett beräknat fält tas bort | [#26486](https://github.com/qgis/QGIS/issues/26486) | Inte återskapat |  |
| SQL ”order by” fungerar inte med ”Lägg till/redigera virtuellt lager” | [#29043](https://github.com/qgis/QGIS/issues/29043) | Kommer inte att rättas |  |
| Formuläret kan inte initiera $geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #39041](https://github.com/qgis/QGIS/pull/39041) |  |
| Oracle – det går inte att skapa eller ändra en anslutning | [#38979](https://github.com/qgis/QGIS/issues/38979) | [PR #39131](https://github.com/qgis/QGIS/pull/39131) |  |
| Testanslutning till Oracle DB klar – OK är nedtonad! | [#39116](https://github.com/qgis/QGIS/issues/39116) | Dubblett #38979 |  |
| Skalberoende snappning aktiveras inte så länge skalan visas som ”1:xxxxxx” | [#39031](https://github.com/qgis/QGIS/issues/39031) | [PR #39133](https://github.com/qgis/QGIS/pull/39133) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Julien Cabieces](https://www.oslandia.com/)
### Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Avgör korrekt om variabler är statiska i aggregatuttryck och filter och tillhandahåll @parent i generiska aggregat | [#33382](https://github.com/qgis/QGIS/issues/33382) | [PR #39391](https://github.com/qgis/QGIS/pull/39391) | Nej |
| Låsning vid användning av aggregatfunktionen i ett virtuellt fält | [#39366](https://github.com/qgis/QGIS/issues/39366) | Kommer inte att rättas |  |
| Åtgärda beräkningen av SVG-markörens förankring och förbättra gränserna | [PR #39336](https://github.com/qgis/QGIS/pull/39336) |  |  |
| Förbättra SVG-gränssnittet och ta bort duplicerad kod | [PR #39421](https://github.com/qgis/QGIS/pull/39421) |  |  |
| Förbättra SVG-gränssnittet och ta bort duplicerad kod | [PR #39519](https://github.com/qgis/QGIS/pull/39519) |  |  |
| Förbättra SVG-gränssnittet och ta bort duplicerad kod | [PR #39524](https://github.com/qgis/QGIS/pull/39524) |  |  |
| Åtgärda duplicering av objekt | [PR #39548](https://github.com/qgis/QGIS/pull/39548) |  |  |
| Åtgärda att duplicering av objekt stannar efter en nivå | [PR #39550](https://github.com/qgis/QGIS/pull/39550) |  |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch/)
### Felrättningar av Olivier Dalang
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem i kärnans topologiåtgärdare | Inte rapporterat | [PR #39392](https://github.com/qgis/QGIS/pull/39392) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Olivier Dalang](https://www.opengis.ch/)
### Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad incheckning för 3.10 (GitHub) |
| --- | --- | --- | --- |
| Åtgärda krasch i DB Manager | [#38393](https://github.com/qgis/QGIS/issues/38393) | [Ändring 8c623b268ed94ef65aa19e2271be10b75e1ef36a](https://github.com/qgis/QGIS/commit/8c623b268ed94ef65aa19e2271be10b75e1ef36a) | Ej tillämpligt |
| Åtgärda problem med sidstorlek för GeoPDF i Acrobat Reader | [#33465](https://github.com/qgis/QGIS/issues/33465) | [Ändring 460bf8e534eb32ccba665918a615b55a8cbccadd](https://github.com/qgis/QGIS/commit/460bf8e534eb32ccba665918a615b55a8cbccadd) | Uppskjutet tills fler användare har testat |
| Förbättra standardbelysningen i 3D-scener | Inte rapporterat | [Ändring 350bc602e0ecd0f93dc2cc90ab34ce09993a687b](https://github.com/qgis/QGIS/commit/350bc602e0ecd0f93dc2cc90ab34ce09993a687b) | Ej tillämpligt |
| Tillåt konvertering av QgsFeatureStoreList-resultat till Python-objekt | [#39479](https://github.com/qgis/QGIS/issues/39479) | [Ändring 49c508921d7ccb59b1f1abaff4f890456cca1455](https://github.com/qgis/QGIS/commit/49c508921d7ccb59b1f1abaff4f890456cca1455) | För riskabelt |
| Åtgärdar felaktig symbolförhandsvisning vid förskjutning av punktsymboler | Inte rapporterat | [Ändring 62409b92ce20a84dd92188cf42a98d7cdc0b08c3](https://github.com/qgis/QGIS/commit/62409b92ce20a84dd92188cf42a98d7cdc0b08c3) | Ej tillämpligt |
| Använd klick-klick-beteende för verktygen för rotation och förskjutning av markörer | Inte rapporterat | [Ändring 00a3a6b8057f96dfa6c37943427a276cd3a5065d](https://github.com/qgis/QGIS/commit/00a3a6b8057f96dfa6c37943427a276cd3a5065d) | Ej tillämpligt |
| Undvik att gränssnittet låser sig när ett lager har komplicerade åtgärder | Inte rapporterat | [Ändring 9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668](https://github.com/qgis/QGIS/commit/9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668) | För riskabelt |
| Se till att verktyget för kartåtgärder använder visningsuttrycket, inte objektens råa id:n | Inte rapporterat | [Ändring e304d4d7e3eae0f48f336c7eb34542be6055df5d](https://github.com/qgis/QGIS/commit/e304d4d7e3eae0f48f336c7eb34542be6055df5d) | Låg prioritet |
| Förbättra användarupplevelsen vid konfigurering av ljus i en 3D-scen och åtgärda det förvirrande gränssnittet | Inte rapporterat | [Ändring 3019b82100d4fc405f64cebcddf9aaae253c4293](https://github.com/qgis/QGIS/commit/3019b82100d4fc405f64cebcddf9aaae253c4293) | Ej tillämpligt |
| Åtgärda att objekt med ogiltig geometri inte kan markeras | [#38460](https://github.com/qgis/QGIS/issues/38460) | [Ändring 22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d](https://github.com/qgis/QGIS/commit/22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d) | Ej tillämpligt |
| Visa metadatafliken för nätlager | Inte rapporterat | [Ändring 9482b1be70f36f778f6a409847244c5ff8a6a739](https://github.com/qgis/QGIS/commit/9482b1be70f36f778f6a409847244c5ff8a6a739) | Ej tillämpligt |
| Åtgärda saknade textkodekar i Windows-installationer | [#36871](https://github.com/qgis/QGIS/issues/36871) | [Ändring c3ca85e60bec73056bd87c426fd71c8f578363cb](https://github.com/qgis/QGIS/commit/c3ca85e60bec73056bd87c426fd71c8f578363cb) | För riskabelt |
| Tvinga inte hela layoutkartan att rasteriseras bara för att ett vektorlager har en opacitet under 100 % | Inte rapporterat | [Ändring 2d15a4cfad6c732cf640fbb0eabd625856b643ca](https://github.com/qgis/QGIS/commit/2d15a4cfad6c732cf640fbb0eabd625856b643ca) | För riskabelt |
| Se till att nätlagrets egenskaper har samma utseende som för andra lagertyper | Inte rapporterat | [Incheckning 3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac](https://github.com/qgis/QGIS/commit/3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac) | Ej tillämpligt |
| Påskynda trianguleringsalgoritmen för nät genom att undvika onödiga frånkopplingar av QVector | Inte rapporterat | [Incheckning 46ef391a7acf10515a11c19b69fafa4548046448](https://github.com/qgis/QGIS/commit/46ef391a7acf10515a11c19b69fafa4548046448) | Ej tillämpligt |
| Tillåt inte mesh eller DEM som 3D-terräng utan valt höjdlager. Visa i stället en tydlig varning. | Inte rapporterat | [Incheckning 0d9f1da846c70764fa6840309b5460f713b30e1f](https://github.com/qgis/QGIS/commit/0d9f1da846c70764fa6840309b5460f713b30e1f) | Ej tillämpligt |
| Undvik att dialogrutan för 3D-kartkonfiguration öppnas med felaktigt vald panel | Inte rapporterat | [Incheckning 8b6477208f3c34e228734f7c04d32625965c48ed](https://github.com/qgis/QGIS/commit/8b6477208f3c34e228734f7c04d32625965c48ed) | Ej tillämpligt |
| Åtgärdar att menyn inte visas när ”Lägg till” klickas i stilhanteraren med färgrampsfliken aktiv | Inte rapporterat | [Incheckning a085ce84b81a46896c9f00ee64eccaea63dad29a](https://github.com/qgis/QGIS/commit/a085ce84b81a46896c9f00ee64eccaea63dad29a) | Ej tillämpligt |
| Åtgärda att inget händer när en ny färgramp skapas från stilhanterarens första sida | Inte rapporterat | [Incheckning 34fb646f7ab69f20072b4d74ebec0595054089d7](https://github.com/qgis/QGIS/commit/34fb646f7ab69f20072b4d74ebec0595054089d7) | Ej tillämpligt |
| [Bearbetning] Åtgärdar att genererade lager lagrade i GeoPackage alltid rapporterar 0 objekt | Inte rapporterat | [Incheckning 0675d99b34ee209a09857dfcba47cb5a92f55154](https://github.com/qgis/QGIS/commit/0675d99b34ee209a09857dfcba47cb5a92f55154) | För riskabelt |
| Åtgärda att algoritmen Importera geotaggade foton tilldelar fel formulärwidgetar vid lagring i GPKG | Inte rapporterat | [Incheckning ff336ade18f4d6b307e4ed0e98fee77ee11a157c](https://github.com/qgis/QGIS/commit/ff336ade18f4d6b307e4ed0e98fee77ee11a157c) | [PR #39563](https://github.com/qgis/QGIS/pull/39563) |
| [Bearbetning] Säkerställ att driverName skickas till QgsVectorLayerExporter så att GPKG-optimeringar kan användas vid sparande till GeoPackage | Inte rapporterat | [Incheckning 501c63feb3887e18da35188062546186d8a767ac](https://github.com/qgis/QGIS/commit/501c63feb3887e18da35188062546186d8a767ac) | För riskabelt |
| Uppdatera strängar och gränssnitt för inställningen som åsidosätter lagrets referenssystem | [#32101](https://github.com/qgis/QGIS/issues/32101) | [Incheckning 06cfdd9563b15d8fbb27aee94b83d1b15773df77](https://github.com/qgis/QGIS/commit/06cfdd9563b15d8fbb27aee94b83d1b15773df77) | Ej tillämpligt |
| Använd en riktig SQL-kodredigerare i filtrets förhandsvisningswidget för vektorlageregenskaper och visa inte filtret som avaktiverat | Inte rapporterat | [Incheckning 0f4270cfe600e77f09db7727bd3ba965be7acb0e](https://github.com/qgis/QGIS/commit/0f4270cfe600e77f09db7727bd3ba965be7acb0e) | Ej tillämpligt |
| Åtgärda visningen av booleska literaler i dox/PyQGIS-dokumentationen | Inte rapporterat | [Incheckning 746ee315bd0a4140f6e84617d547cc89103f79aa](https://github.com/qgis/QGIS/commit/746ee315bd0a4140f6e84617d547cc89103f79aa) | Ej tillämpligt |
| Påskynda QGIS geometrivalidering | Inte rapporterat | [Incheckning 2a15c3b0a4a631db1b55ac7e46256fdbd89949f9](https://github.com/qgis/QGIS/commit/2a15c3b0a4a631db1b55ac7e46256fdbd89949f9) | För riskabelt |
| [Bearbetning] Kasta korrekt bort fid-fältvärden när algoritmer med flaggan RegeneratePrimaryKey körs på plats | [#37761](https://github.com/qgis/QGIS/issues/37761), [#33816](https://github.com/qgis/QGIS/issues/33816) | [Incheckning db7b97705967041d4eaca7e7f69cbf49f5692aef](https://github.com/qgis/QGIS/commit/db7b97705967041d4eaca7e7f69cbf49f5692aef) | För riskabelt |
| [Bearbetning] Ange även lagernamnet när ett objekt rapporteras som ogiltigt | [#26664](https://github.com/qgis/QGIS/issues/26664) | [Incheckning a53bb3d49b59a3f814d862f30202ff156f74d6bc](https://github.com/qgis/QGIS/commit/a53bb3d49b59a3f814d862f30202ff156f74d6bc) | För riskabelt |
| Tillåt att XLS-, ODS-, GPX- och PDF-filer expanderas i QGIS webbläsarpanel så att lagerkällor kan repareras för dessa filtyper | Inte rapporterat | [Incheckning 252976b739527e213f5d1c8c98a345911dfeab32](https://github.com/qgis/QGIS/commit/252976b739527e213f5d1c8c98a345911dfeab32) | Ej tillämpligt |
| [Bearbetning] Åtgärdar att algoritmen ”Dela med linjer” kan fastna i en oändlig loop | Inte rapporterat | [Incheckning 05645b320d8547f50a308843e961e343c383036d](https://github.com/qgis/QGIS/commit/05645b320d8547f50a308843e961e343c383036d) | För riskabelt |
| Visa inte varningar och återkoppling om kaskadradering om de sammanfogade objekten som raderats kom från ett hjälplager | Inte rapporterat | [Incheckning 8c79b94fcc14e41d4442a018554e889f81b8e080](https://github.com/qgis/QGIS/commit/8c79b94fcc14e41d4442a018554e889f81b8e080) | Ej tillämpligt |
| Åtgärda krasch i ångringspanelen när projektet rensas eller QGIS avslutas | [#38157](https://github.com/qgis/QGIS/issues/38157) | [Incheckning d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8](https://github.com/qgis/QGIS/commit/d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8) | [Incheckning 5c97ff66dd90d450a1ec60583da9626c14c9c08c](https://github.com/qgis/QGIS/commit/5c97ff66dd90d450a1ec60583da9626c14c9c08c) |
| Åtgärdar att kortkommandona för kopiering, inklistring och markering av allt inte fungerar när lagerträdet är markerat | [#38849](https://github.com/qgis/QGIS/issues/38849) | [Incheckning 02d7afae3f8699e83efacc781d3266700397d8b8](https://github.com/qgis/QGIS/commit/02d7afae3f8699e83efacc781d3266700397d8b8) | Ej tillämpligt |
| Åtgärda att redigerade och nya objekt inte längre visas med rätt färgton i objektlistan | Inte rapporterat | [Incheckning a195b056624c2fabe231be7c0e96c3d63e052e5b](https://github.com/qgis/QGIS/commit/a195b056624c2fabe231be7c0e96c3d63e052e5b) | För riskabelt/låg prioritet |
| Läs alltid in bearbetningsinsticksmodulen i qgis_process | [#37989](https://github.com/qgis/QGIS/issues/37989) | [Incheckning bc0df6d25e929a575d0821208f7d187737d80709](https://github.com/qgis/QGIS/commit/bc0df6d25e929a575d0821208f7d187737d80709) | Ej tillämpligt |
| Lägg till alternativet --json i qgis_process | <https://github.com/paleolimbot/qgisprocess/issues/21> | [Incheckning fc8d916b8dd444b3edaee3c18ec308e74a9bb91e](https://github.com/qgis/QGIS/commit/fc8d916b8dd444b3edaee3c18ec308e74a9bb91e) | Ej tillämpligt |
| Se till att alla kodredigerare i QGIS har samma utseende och beteende | Inte rapporterat | (många) | Ej tillämpligt |
| När ett referenssystem skapas från WKT och WKT-strängen innehåller ett namn på referenssystemet ska det användas som beskrivning för QgsCoordinateReferenceSystem | Inte rapporterat | [Incheckning 9a35b27630982d63101c57c3e3440dcbf1a7786f](https://github.com/qgis/QGIS/commit/9a35b27630982d63101c57c3e3440dcbf1a7786f) | Möjligt efter ytterligare användartester |
| Kraftig hastighetsökning för skript som gör många enskilda objektförfrågningar till en minnesbaserad lagerleverantör | Inte rapporterat | [Incheckning 1d2bb41752c51e6c9b84124a1ce1599d3d42b41c](https://github.com/qgis/QGIS/commit/1d2bb41752c51e6c9b84124a1ce1599d3d42b41c) | För riskabelt |
| [Konsol] Åtgärdar undantag vid körning av skript | Inte rapporterat | [Incheckning 5c8013df6129a2bc06d25a98ff20dbf27621bff5](https://github.com/qgis/QGIS/commit/5c8013df6129a2bc06d25a98ff20dbf27621bff5) | Ej tillämpligt |
| [Layouter] Åtgärdar storleksändring av flerradiga etikettobjekt så att de anpassas till texten | Inte rapporterat | [Incheckning 6829e6351e1dab18f1fa0c0443107eb7617794c7](https://github.com/qgis/QGIS/commit/6829e6351e1dab18f1fa0c0443107eb7617794c7) | För riskabelt |
| Förbättra utseendet på PyQGIS-dokumentationen för funktioner som returnerar flera värden | Inte rapporterat | [Incheckning 0001ec27a43cbf4c99d1525c3c5f75183e96f5c3](https://github.com/qgis/QGIS/commit/0001ec27a43cbf4c99d1525c3c5f75183e96f5c3) | Ej tillämpligt |
| [Bearbetning] Använd ett beskrivande undantag i stället för det generiska ”något gick fel” när processing.run() anropas | Inte rapporterat | [Incheckning 2207c30a247e5907a12185165b4bd220e255bbdc](https://github.com/qgis/QGIS/commit/2207c30a247e5907a12185165b4bd220e255bbdc) | För riskabelt |
| [Bearbetning] Åtgärdar körning av ”Eliminera markering” via Python | [#38808](https://github.com/qgis/QGIS/issues/38808) | [Incheckning ee7bea2305253fd276a69c25bb5d308942dcb190](https://github.com/qgis/QGIS/commit/ee7bea2305253fd276a69c25bb5d308942dcb190) | För riskabelt |
| [3D] Åtgärdar krasch när ett linjeobjekt inte kan buffras | Inte rapporterat | [Incheckning f6eed85729a8cbf913155ae16df7499f688ba0fa](https://github.com/qgis/QGIS/commit/f6eed85729a8cbf913155ae16df7499f688ba0fa) | [Incheckning d4c963e1c2fdc497dba038896caf2b3f975240ff](https://github.com/qgis/QGIS/commit/d4c963e1c2fdc497dba038896caf2b3f975240ff) |
| Åtgärda felaktig skalning av anpassade linjemönster när datadefinierad linjebredd används | [#39201](https://github.com/qgis/QGIS/issues/39201) | [Incheckning 03fdc0cd7992a7883183704cd68506f32afe9ca3](https://github.com/qgis/QGIS/commit/03fdc0cd7992a7883183704cd68506f32afe9ca3) | För riskabelt |
| Tillåt storleksändring av kolumner i tabellen för datumtransformation | [#39169](https://github.com/qgis/QGIS/issues/39169) | [Incheckning 1cd5a3358b235f67b6b4d95331ce561e9f8cb715](https://github.com/qgis/QGIS/commit/1cd5a3358b235f67b6b4d95331ce561e9f8cb715) | Ej tillämpligt |
| Åtgärda att inställningar visas för fel lagertyper i etikettens dialogruta | [#39168](https://github.com/qgis/QGIS/issues/39168) | [Incheckning 2e948884c029c9f79639201943ec4bc36dba3573](https://github.com/qgis/QGIS/commit/2e948884c029c9f79639201943ec4bc36dba3573) | Ej tillämpligt |
| [Bearbetning] Åtgärdar felrapportering från batchdialogrutan | [#39197](https://github.com/qgis/QGIS/issues/39197) | [Incheckning 5243a8594cc39540f2c01201415633801a22ff43](https://github.com/qgis/QGIS/commit/5243a8594cc39540f2c01201415633801a22ff43) | Ej tillämpligt |
| [Bearbetning] Åtgärdar krasch vid namnbyte av villkorsgren i modellbyggaren | [#39053](https://github.com/qgis/QGIS/issues/39053) | [Incheckning ddae53b7b789467bf17b21d6f4b884e827fbd3c5](https://github.com/qgis/QGIS/commit/ddae53b7b789467bf17b21d6f4b884e827fbd3c5) | Ej tillämpligt |
| [Bearbetning] Åtgärdar krasch i modellbyggaren när en underordnad algoritm har dolda parametrar | Inte rapporterat | [Incheckning f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0](https://github.com/qgis/QGIS/commit/f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0) | Ej tillämpligt |
| Se till att True/False behandlas som Python-nyckelord i Python-kodredigeraren | Inte rapporterat | [Incheckning 5f661045c078b7938550c2c9d0798664c6f65f5a](https://github.com/qgis/QGIS/commit/5f661045c078b7938550c2c9d0798664c6f65f5a) | Ej tillämpligt |
| Avsluta inte QGIS utan att varna om konsolens skriptredigerare har osparade ändringar | [#38529](https://github.com/qgis/QGIS/issues/38529) | [Incheckning 9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9](https://github.com/qgis/QGIS/commit/9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9) | För riskabelt |
| Åtgärda att en bearbetningsalgoritm inte längre körs när dess .py-fil släpps på QGIS | Inte rapporterat | [Incheckning 64bf347d7e1d664fc674c5ca602ce6c4bedecdf9](https://github.com/qgis/QGIS/commit/64bf347d7e1d664fc674c5ca602ce6c4bedecdf9) | Ej tillämpligt |
| Åtgärda att panelen för meddelandeloggen stör andra paneler i samma område | [#31955](https://github.com/qgis/QGIS/issues/31955) | [Incheckning 384f6a1d9257a05eaa58942921c94f1dd4941cd3](https://github.com/qgis/QGIS/commit/384f6a1d9257a05eaa58942921c94f1dd4941cd3) | För riskabelt |
| När ett anpassat referenssystem återställs från XML ska dess tidigare sparade namn återställas även om systemet inte matchar något av de användardefinierade systemen i QGIS-profilen | Inte rapporterat | [Incheckning e6d316ace7031821e04ca625e35f7c2c4d57f639](https://github.com/qgis/QGIS/commit/e6d316ace7031821e04ca625e35f7c2c4d57f639) | Möjligt efter ytterligare användartester |
| Kalla inte giltiga anpassade CRS för ”Okänt CRS” utan använd ”Anpassat CRS” | Inte rapporterat | [Incheckning d3833fd8d6c4b4f0673c4c2337044c224675185f](https://github.com/qgis/QGIS/commit/d3833fd8d6c4b4f0673c4c2337044c224675185f) | Möjligt efter ytterligare användartester |
| Förbättra prestandan för bearbetningens batchdialogruta med många filer | [#38987](https://github.com/qgis/QGIS/issues/38987) | [Incheckning 776768eb9f4ee2a8d13909b4ced5c175a0d05b3d](https://github.com/qgis/QGIS/commit/776768eb9f4ee2a8d13909b4ced5c175a0d05b3d) | För riskabelt |
| Förbättra beteendet hos väljaren för referenssystem och widgetarna för transformation | Inte rapporterat | många | Ej tillämpligt |
| [Layouter] Använd standardkontrollen för CRS när referenssystemet för kartnätet väljs | [#26548](https://github.com/qgis/QGIS/issues/26548) | [Incheckning 4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70](https://github.com/qgis/QGIS/commit/4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70) | För riskabelt |
| [Layouter] Visa inte det missvisande alternativet utan CRS överst i dialogrutan när ett CRS väljs för ett kartobjekt | Inte rapporterat | [Incheckning c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad](https://github.com/qgis/QGIS/commit/c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad) | För riskabelt |
| Åtgärdar att meddelandet ”Lagret saknar CRS” felaktigt visas överst i många dialogrutor för projektionsval | Inte rapporterat | [Incheckning c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c](https://github.com/qgis/QGIS/commit/c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c) | För riskabelt |
| Åtgärda krasch vid stilredigering och projektöppning | [#38920](https://github.com/qgis/QGIS/issues/38920) | [Incheckning 67ec244864ca6f9290e1f35a1a0c60b4888fe686](https://github.com/qgis/QGIS/commit/67ec244864ca6f9290e1f35a1a0c60b4888fe686) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/ecf96231aefa5628539f0b63ca313ea8b20c9548 |
| Undvik Qt-varning när ett objekt som inte är en färg dras över färgknappar | Inte rapporterat | [Incheckning fd771bba68da84b1ce8023898b9662b5dc619693](https://github.com/qgis/QGIS/commit/fd771bba68da84b1ce8023898b9662b5dc619693) | Ej tillämpligt |
| Åtgärda förskjutning av objektpositioner i GeoPDF vid användning av geografiskt referenssystem i stor skala | [#37755](https://github.com/qgis/QGIS/issues/37755) | [Incheckning 0b77f187ec5a14651457fd07f306cba2511fb854](https://github.com/qgis/QGIS/commit/0b77f187ec5a14651457fd07f306cba2511fb854) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/b705d29c73e81fe87e2e301c7028e5e659d80364 |
| Åtgärda att villkorsmetadata dupliceras när lageregenskaper öppnas | [#38916](https://github.com/qgis/QGIS/issues/38916) | [Incheckning 6a002573c00a8a8e11443eaca28b57a8ad6de4c0](https://github.com/qgis/QGIS/commit/6a002573c00a8a8e11443eaca28b57a8ad6de4c0) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/49260b8f1f4b1ddd9a25c7160f32570221f3989e |
| Åtgärda att PDF-exporten innehåller vektorinformation utanför intresseområdet | [#38878](https://github.com/qgis/QGIS/issues/38878) | [Incheckning f3f226aa69a19b31dd8a1b83c82319528e061cfe](https://github.com/qgis/QGIS/commit/f3f226aa69a19b31dd8a1b83c82319528e061cfe) | För riskabelt |
| [Layouter] Åtgärdar att teckenförklaringens symbolrendering inte tar hänsyn till länkad kartskala när symbolstorleken anges i kartenheter | [#38326](https://github.com/qgis/QGIS/issues/38326) | [Incheckning 426ee2120b33a8613f3e476da3c2eba0a00f65d7](https://github.com/qgis/QGIS/commit/426ee2120b33a8613f3e476da3c2eba0a00f65d7) | Ej tillämpligt |
| Försök inte skriva tomma renderade ringar eller geometrier till GeoPDF-utdata | Inte rapporterat | [Incheckning 96753cfd1b9e986841158675bda365e585c48c27](https://github.com/qgis/QGIS/commit/96753cfd1b9e986841158675bda365e585c48c27) | Möjligt efter ytterligare användartester |
| Tillämpa inställningen för versalisering korrekt när QgsTextRenderer används, inte bara vid etikettering | [#38898](https://github.com/qgis/QGIS/issues/38898) | [Incheckning e1ca83b2c24c51e7ff67a53278ffd2601c0459be](https://github.com/qgis/QGIS/commit/e1ca83b2c24c51e7ff67a53278ffd2601c0459be) | För riskabelt |
| Åtgärdar att qgis_process list utlöser ett undantag om en bearbetningsalgoritmleverantör är aktiverad | [#38862](https://github.com/qgis/QGIS/issues/38862) | [Incheckning 772181bc16820d7dd5ee8d967355dbdfde5a8efe](https://github.com/qgis/QGIS/commit/772181bc16820d7dd5ee8d967355dbdfde5a8efe) | Ej tillämpligt |
| Påskynda anrop till vissa ofta använda metoder från PyQGIS avsevärt | Inte rapporterat | [Incheckning d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca](https://github.com/qgis/QGIS/commit/d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca) | För riskabelt |
| [Bearbetning] Åtgärdar att vissa tecken visas HTML-kodade i bearbetningsloggen | [#37934](https://github.com/qgis/QGIS/issues/37934) | [Incheckning 965595d25bd0a69875ba8a405d3b365bedfe2a12](https://github.com/qgis/QGIS/commit/965595d25bd0a69875ba8a405d3b365bedfe2a12) | Ej tillämpligt |
| Åtgärda felaktig versalisering i dialogrutan för nya layouters namn | Inte rapporterat | [Incheckning 92d0ec59a1c26c4ac33d35b9e6c93344845eddca](https://github.com/qgis/QGIS/commit/92d0ec59a1c26c4ac33d35b9e6c93344845eddca) | Ej tillämpligt |
| Lägg till alternativet ”Rubrikstil” och döp om det förvirrande alternativet ”Versal för första bokstaven” till ”Gör första bokstaven till versal” | [#16539](https://github.com/qgis/QGIS/issues/16539) | [Incheckning 484ba6f979cdcaabffe823c72b35b57d1b1c7aad](https://github.com/qgis/QGIS/commit/484ba6f979cdcaabffe823c72b35b57d1b1c7aad) | Ej tillämpligt |
| Lägg till kategorin Teckenförklaring i stilvalswidgetarna och tillåt att inställningarna lagras och återställs i QML | [#37683](https://github.com/qgis/QGIS/issues/37683) | [Incheckning f018252023275f95c167d7f308d05c8819d6db0b](https://github.com/qgis/QGIS/commit/f018252023275f95c167d7f308d05c8819d6db0b) | För riskabelt |
| Åtgärda [Stil] Exportera → Spara som QGIS-lagerstil så att stilkategorier och utdataformat kan väljas | [#29145](https://github.com/qgis/QGIS/issues/29145) | [Incheckning 1ad2e78735e57cef218a7470d7eec645c2f45263](https://github.com/qgis/QGIS/commit/1ad2e78735e57cef218a7470d7eec645c2f45263) | För riskabelt |
| [Webbläsare] Spara korrekt vilka noder som är expanderade när QGIS avslutas | Inte rapporterat | [Incheckning 2eff061bf3cdcb3f36956e43098adfcb0359b5eb](https://github.com/qgis/QGIS/commit/2eff061bf3cdcb3f36956e43098adfcb0359b5eb) | För riskabelt |
| [Webbläsare] GPKG och andra behållartyper kan dras till kartan för att lägga till lager från dem | Inte rapporterat | [Incheckning 0234d4e9e10f3fbb5732f66e00eebd038f502ab0](https://github.com/qgis/QGIS/commit/0234d4e9e10f3fbb5732f66e00eebd038f502ab0) | För riskabelt |
| Fråga inte efter CRS för anteckningslager | [#38739](https://github.com/qgis/QGIS/issues/38739) | [Incheckning 15975c1d5191933311d81a494d87806f4e73ce57](https://github.com/qgis/QGIS/commit/15975c1d5191933311d81a494d87806f4e73ce57) | Ej tillämpligt |
| Åtgärdar inläsning av sparad färgkarta när en postetikett innehåller kommatecken | [#24112](https://github.com/qgis/QGIS/issues/24112) | [Incheckning 252149375c750d6a8f1ee281c1cc9d03de272170](https://github.com/qgis/QGIS/commit/252149375c750d6a8f1ee281c1cc9d03de272170) | För riskabelt |
| Åtgärda att diagraminställningar inte återställs korrekt vid inläsning av en QML-fil | [#35343](https://github.com/qgis/QGIS/issues/35343) | [Incheckning 4668927ce432b198b3c572535ff234343c5042f5](https://github.com/qgis/QGIS/commit/4668927ce432b198b3c572535ff234343c5042f5) | För riskabelt |
| Åtgärda att färger inte längre kan klistras in från textsträngar | Inte rapporterat | [PR #39561](https://github.com/qgis/QGIS/pull/39561) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
