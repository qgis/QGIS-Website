---
HasBanner: false
draft: false
releaseDate: '2021-06-18'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.20
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.20{#changelog320 }
![bild1](images/projects/712c5f48a25ce79a413e9cc34336e05100b7f0c1.png)

Utgivningsdatum: 2021-06-18

QGIS 3.20 Odenses startbild visar ett utsnitt av [den äldsta kartan](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object80440/en/) över Danmarks tredje största stad, [Odense](https://en.wikipedia.org/wiki/Odense), från 1593. Kartan publicerades av [Georg Braun](https://en.wikipedia.org/wiki/Georg_Braun) (1541–1622) i verket *Civitates orbis terrarum* (Världens städer). Georg Brauns kartor är alla vackra och framställdes på en för sin tid hög kartografisk nivå. *Civitates orbis terrarum* var länge huvudkällan till kartor över världens städer, såsom [Paris](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62269/en/), [London](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62684/en/), [Mexico City](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62261/en/) och [Aden](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62257/en/).

Namnet Odense betyder bokstavligen ”Odens tempel”, och platsen kan ursprungligen ha varit en helgedom åt den hedniske guden Oden. Längst ner till vänster på kartan syns ruinerna av en av de stora ringborgarna från vikingatiden, som byggdes i Danmark av den danske vikingakungen [Harald Blåtand](https://en.wikipedia.org/wiki/Harald_Bluetooth) (död omkring 985/86). Ringborgen i Odense kallas [Nonnebakken](https://odensebysmuseer.dk/nonnebakken-the-viking-ring-fortress-in-time-and-space/?lang=en).

Versionen innehåller många mindre ändringar och stabilitetsförbättringar som stärker det stora utbud av nya funktioner som införts i de senaste QGIS-versionerna. Här ingår flera förbättringar av datahanteringen och mer avancerade ändringar av hanteringen och visningen av referenssystem och projektionsinformation. Bland förbättringarna finns grundläggande stöd för koordinatens referensepok i dynamiska referenssystem och avancerade varningar om noggrannhet och integritet. Därmed ligger QGIS 3.20 långt fram inom GIS och datahantering för system med höga noggrannhetskrav.

Användare kan också vänta sig förbättrad hantering av metadata och vissa data- och metadatatyper. En annan viktig nyhet är den inbyggda integreringen av geokodningstjänsten [Nominatim](https://nominatim.org/), som gör det möjligt att söka efter platser och adresser med data från OpenStreetMap direkt i QGIS sökfält.

Aktiviteten i [QGIS HUB](https://plugins.qgis.org/) har också ökat inom QGIS-gemenskapen, liksom under de virtuella QGIS-dagarna. Under [Cutting Edge Open Day](https://github.com/qgis/qgis/wiki/QHF-May-2021) visades flera demonstrationer som utnyttjade avancerade QGIS-funktioner från senare utgåvor.

Vi vill också rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete (eller finansierar andras insatser) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://www.qgis.org/) och hjälpa till!

QGIS får stöd av givare och stödmedlemmar. På vår [givarlista](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors) finns en aktuell förteckning över dem som har bidragit ekonomiskt till projektet med stora och små belopp. Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om [stödmedlemskap](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Stödet till QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra alla att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för geografiskt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Allmänt
### Funktion: Fler alternativ för att öppna attributtabeller
De tidigare kortkommandona för att öppna attributtabeller med filter för enbart markerade objekt eller objekt som syns på kartduken har integrerats i menyverktygsfältet. Det gör dem lättare att använda och förbättrar användarupplevelsen, särskilt vid arbete med stora datamängder.

![bild2](images/entries/571fda8da2dc36cc6032354e4249ac9f642aad02.webp)

Funktionen utvecklades av [Raymond Nijssen](https://github.com/raymondnijssen)
### Funktion: Ange storlek för alla kolumner i attributtabellen
De befintliga alternativen ”Ange bredd” och ”Ändra storlek automatiskt” har utökats så att storleksändringen av ett fält kan tillämpas på alla kolumner.

Det går att ange en fast bredd eller ändra storleken automatiskt för alla kolumner. Åtgärderna finns i snabbmenyn som öppnas när du högerklickar på ett fälthuvud i attributtabellen.

![bild3](images/entries/424dea8c61279f20c7f3ca5bf3cd13c21f999987.webp)

Funktionen utvecklades av [Ben Wirf](https://github.com/benwirf)
### Funktion: Enkel export och import av autentiseringskonfigurationer
Från QGIS 3.20 kan användare enkelt exportera och importera autentiseringskonfigurationer med två åtgärder i autentiseringspanelen i QGIS inställningar. Exporterade konfigurationer kan lösenordsskyddas för att förhindra att känslig information läcker ut.

Det gör det betydligt enklare att dela olika autentiseringskonfigurationer mellan QGIS-användare, särskilt vid mer komplicerade konfigurationer som OAuth 2.

Funktionen finansierades av Ville d'Yverdon-les-Bains

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Tid
### Funktion: Steg vid tidsnavigering
Ett alternativ för tidsnavigeringssteg, ”Källans tidsstämplar”, har lagts till i tidsstyrenheten. När det väljs stegar tidsnavigeringen mellan alla tillgängliga tidsintervall i projektets lager. Det är användbart när ett projekt innehåller lager med tidsperioder som inte är sammanhängande, till exempel en WMS-T-tjänst med bilder från oregelbundna datum. Då går det att enbart stega mellan intervallen där nästa tillgängliga bild visas.

![bild4](images/entries/09959743079b809c8969b49f5fbbffe774aeb644.gif)

Funktionen finansierades av Natural Resources Canada, kontrakt 3000720707

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrade WMS-T-inställningar
WMS-T-inställningarna förenklades och nya kontroller infördes för att göra det lättare att välja önskad tid för vissa datakällor.

Ändringarna gjordes för att uppnå följande:
- Förtydliga exakt vad varje inställning styr
- Förtydliga samspelet och relationerna mellan inställningarna
- Gör det tydligt vilka inställningar som gäller oavsett om lagret styrs av tidsstyrenheten eller om inställningarna bara gäller statiska WMS-T-lager
- För servrar som visar en uppsättning åtskilda tidpunkter i stället för ett datumintervall finns nu en kombinationsruta, så att giltiga datum inte behöver anges manuellt.

Exempel på inställningar för en server som visar ett intervall av tillgängliga datum:

![available](images/entries/5959d2a149797fdbd8108653dad86b4ba93d54a1.gif)

Exempel på inställningar för en server som endast visar en lista över tillgängliga tidpunkter:

![datetime](images/entries/f8d2510c5cdf7241f1ed61a9bdd0211f1d6fb0f7.gif)

![bild7](images/entries/f8ab8c722dde210f851f838752916bfe76147420.webp)

Funktionen finansierades av Natural Resources Canada, kontrakt 3000720707

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tidsnavigering med horisontell rullning
Horisontell rullning med mushjulet där det stöds flyttar tidsnavigeringens skjutreglage bakåt och framåt när muspekaren är över kartans arbetsyta.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Kartverktyg
### Funktion: Integrering av Nominatim för geokodning
Nominatim-geokodaren är nu inbyggd i QGIS! QGIS har ett sökfilter för Nominatim och bearbetningsverktyget ”Massgeokodning med Nominatim” för att geokoda flera platser.

*Sökfilter för Nominatim*

QGIS sökfält (som standard i nedre vänstra hörnet, Ctrl+K) stöder nu geokodningssökningar med Nominatim genom prefixet '\>'.

Du kan nu söka efter platser med formatet `> söktext` i sökfältet och få ett urval av resultat. När du väljer ett sökresultat flyttas kartans utbredning till den platsen.

*Massgeokodning med Nominatim*

Dessutom har en ny algoritm, ”Massgeokodning med Nominatim”, lagts till under Vektorverktyg i QGIS bearbetningsverktygslåda. Den låter användare geokoda flera platser samtidigt.

Nominatim är en geokodningstjänst som använder data från OpenStreetMap-projektet. Användningsbegränsningar och en begränsning till en förfrågan per sekund gäller enligt OpenStreetMap Foundations (OSMF) användningsregler. Data tillhandahålls enligt villkoren i ODbL-licensen. Förfrågningar till Nominatim kan också innehålla telemetriinformation.

Att denna geokodningstjänst ingår som standard hade inte varit möjligt utan OSMF:s generositet och medverkan.

![bild8](images/entries/bd1b0900b9e2b2756dbc9c9aa90f8b8f34ef166e.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Användargränssnitt
### Funktion: Förbättrad dialogruta för bearbetningshistorik
Dialogrutan för bearbetningshistorik har förbättrats på flera sätt, bland annat genom att algoritmerna grupperats om i tydliga mappstrukturer och fått egna ikoner. Det har aldrig varit enklare att hitta algoritmen du körde förra veckan!

![bild9](images/entries/4e8fa82827363fa9b82ed5b79c1b84f12a220465.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Ikoner för kartlager i uttrycksbyggaren
Dialogrutan för uttrycksbyggaren visar nu kartlagerikoner bredvid lagerlistan i övergruppen ”Kartlager”. Det gör listan snabbare att skumma igenom och ger mer sammanhang.

![bild10](images/entries/2128b48e7c773959e0305181db1b4da9c917889d.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Filtrering i SVG-bläddraren
Gränssnittet för SVG-bläddraren stöder nu enkel textfiltrering av tillgängliga SVG-bilder.

![bild11](images/entries/3e4dfa0a3e25db1821ae914eeec5c34d7c125ebf.gif)

Funktionen utvecklades av [Denis Rouzaud](https://github.com/3nids)
## Symbolik
### Funktion: Interpolerat linjesymbollager för vektorlager
QGIS erbjuder en ny symbollagertyp, ”Interpolerad linje”, som ritar en linje med varierande färg eller bredd, eller båda.

Symbolen kan konfigureras på många sätt. Användarna kan bland annat koppla attribut eller uttryck till linjens ändpunkter eller kurvor. Värden interpoleras längs linjesträngen mellan ändpunkterna. Färgen ställs in i en widget för färgrampsskuggning.

![bild12](images/entries/ebfd1d989cdb0d61ab56ab5a629a82a716446666.gif)

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Vincent Cloarec](https://github.com/vcloarec)
### Funktion: Trimma den enkla linjesymbolen
Ett alternativ för att trimma början och slutet av enkla linjesymboler har lagts till. Linjeåtergivningen kan därmed korta av linjens första och sista delar med ett angivet avstånd. Det är användbart för komplexa symboler där ett linjelager inte ska överlappa markörsymbollager vid linjeobjektets ändpunkter, exempelvis för transportleder. Trimningsavståndet stöder flera enheter, inklusive procent av linjens totala längd, och kan anges som en datadefinierad egenskap.

Exempel på hur funktionen kan användas:

![bild13](images/entries/f0cad8bbc2de6c44b22c4875c45ed6e24e9f4bf6.webp)

![bild14](images/entries/14f48f5bcc891d1c97a8b187f53bb21c6dd6dff6.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Ny renderare för ”Inbäddad stilsättning” med stöd för OGR-objektstilar
En ny återgivare för ”Inbäddade stilar” har lagts till. Den ger tillgång till OGR-objektstilar och låter QGIS automatiskt symbolisera data från vissa datatyper med integrerad stilinformation, till exempel KML- och TAB-filer.

Funktionen implementerar [QEP-209](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/209)

Stödet bör automatiskt omfatta alla GDAL-drivrutiner som implementerar API:et för OGR-objektstilar.

För närvarande stöds endast konvertering av linjesymboler, men stöd för punkt- och polygonsymboler utvecklas.

![bild15](images/entries/44767fa890705c09d9c4b21b998807c7999ddde4.gif)

Funktionen stöder också direkt konvertering av inbäddade symbolåtergivare till kategoriserade eller regelbaserade återgivare. QGIS kan då automatiskt skapa kategorier eller regler som definierar symbologin utifrån relevanta objekt-id:n:

![bild16](images/entries/3a408fbcff1ee8d5889c3fe30c0d9d831b050698.gif)

![bild17](images/entries/be73e288ed1f46860868a6ae49e7d1f8604082b9.webp)

Funktionen finansierades av QGIS danska användargrupp

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Nya former och ändavslutningar för ellipsmarkörer
Flera nya former, halvbågar och pilsymboler, har lagts till i symbollagret för ellipsmarkörer, liksom en inställning för att ändra linjeavslutningen för ellipsformer med enbart kontur.

![bild18](images/entries/3b34a6b8ceb5cad5a423a10562511457c0c21396.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Ange ändavslutningar för enkla markörer
I QGIS går det nu att ange pennans avslutningsstil för enkla markörsymbollager. Det är användbart för symboler med enbart linjer, som kors och pilspetsar, där rundade avslutningar kan vara bättre än fyrkantiga.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tillåt pennans avslutningsstil för symbollager med ellipsmarkörer
Ellipsmarkörer stöder nu även pennans linjeavslutningar

![bild19](images/entries/5d01d2759751cf797586797a74beea3c9561677d.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Variabeln @geometry_ring_num för polygonringar
En ny variabel, `@geometry_ring_num`, har lagts till för datadefinierade stilar vid återgivning av polygonringar. Variabeln är tillgänglig när en polygonkontur återges, till exempel som en enkel linje eller markörlinje. Den datadefinierade egenskapen sätts till 0 för den yttre ringen och ökar sedan (1, 2, 3 och så vidare) för de inre ringarna.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Etikettering
### Funktion: Fyllningssymboler för etikettbakgrunder
Etikettbakgrunder kan nu använda fyllningssymboler för formerna rektangel, kvadrat, cirkel och ellips.

Tidigare kunde dessa bakgrunder använda enkel fyllning och kontur. Nu kan de utnyttja hela QGIS symbolsystem för återgivning, inklusive ”sparade stilar”.

![bild20](images/entries/5698488e5fae8bdd876dfe754b56bfad0c3fd950.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Blandningslägen för etikettutropare
Etikettutropare kan nu använda QGIS avancerade blandningslägen

![bild21](images/entries/4dd84f1e0b5ec295da997ffd84fb15b2cae25b13.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Förankra linjeetiketter efter hela linjen
I tidigare versioner tog QGIS bara hänsyn till objektets synliga utbredning när en förankringsposition för en linjeetikett beräknades. Det påverkade den förväntade etikettpositionen i vissa fall. Den nya inställningen ”Använd hela linjen” låter användare välja att ta hänsyn till hela objektet vid placeringen, även de delar som för tillfället inte syns.

![bild22](images/entries/1a1788cc98f860e53b8ba3b1b2d7ad5b0969179f.webp)

Funktionen finansierades av Stadt Zürich

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Hörnradie för pratbubblor
Pratbubblans stilar stöder nu rundade hörn genom alternativet ”Hörnradie”, vilket gör det enkelt att skapa tilltalande utformningar.

![bild23](images/entries/9c3d5b37de37e8db7168e68229a6bb3cd02138e6.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Pratbubblor för etiketter
En ny stil med pratbubblor har lagts till för etiketternas hänvisningslinjer.

![bild24](images/entries/7dcb80eacfb6e10dc6b6b05a160421a93ee78d14.webp)

Funktionen finansierades av SLYR

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Böjda linjer för etikettutropare
En ny stil, ”Böjd linje”, skapar kartografiskt tilltalande böjda hänvisningslinjer mellan etiketter och objekt

Alternativen omfattar:
- Välj en viss kurvriktning (medurs eller moturs)
- Automatisk riktning som avgör lämplig riktning för varje etikett
- Styr hur mycket utropslinjerna böjs.

![curved-callout](images/entries/fd1a05c782e4e2e487a5ed876dc6c396269b0acf.gif)

![bild26](images/entries/42e4e2dd600bceda0ff426996577761d9e8b1638.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Markera förankrade utropslinjers start- och slutpunkter
När alternativet ”Visa förankrade etiketter” är aktiverat markerar QGIS nu också förankrade start- och slutpunkter för hänvisningslinjer. Då ser användare direkt vilka punkter som placerats manuellt och vilka som placerats automatiskt.

![bild27](images/entries/e1de38ee6adde2a016b8d4550111ff766211f0f7.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Skapa hjälpfält för utropslinjer automatiskt
QGIS skapar nu automatiskt hjälpfält för hänvisningslinjer när användaren försöker flytta en start- eller slutpunkt interaktivt. Att flytta en hänvisningslinje fungerar därmed precis som att flytta en etikett, och användaren behöver inte skapa hjälpfälten i förväg.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Fästning av utropslinjer
När du flyttar en hänvisningslinje interaktivt kan du nu hålla ned Skift för att fästa vinkeln i steg om 15 grader

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Kortkommando för att växla etikettering av lager
En åtgärd för att växla etikettering har lagts till i snabbmenyn för vektorlager i lagerpanelen. Etiketter kan snabbt slås på och av utan att konfigurationen försvinner. Om lagret aldrig har haft etikettering försöker QGIS tillämpa en enkel etikettering med standardparametrar när åtgärden aktiveras.

![bild28](images/entries/023bb952056e1d7f41e7a06590000f17b76d6d45.gif)

Funktionen finansierades av Natural Resources Canada, kontrakt 3000720707

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Datadefinierade start- och slutpunkter för utropslinjer
Utropslinjernas start- och slutpunkter kan nu datadefinieras, vilket är användbart för att styra enskilda linjers exakta placering manuellt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Flytta utropslinjer interaktivt med verktyget Flytta etikett
Verktyget ”Flytta etiketter” kan nu även flytta hänvisningslinjernas ändpunkter när datadefinierade ursprungs- eller målfält har angetts.

![bild29](images/entries/8bb0e3614666059f3fe66065173f207d335d3800.gif)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Punktmoln
### Funktion: Stöd för fjärrlagrade dataset (EPT)
Punktmolnsdata som bearbetats till [EPT-format](https://entwine.io/entwine-point-tile.html) kan läsas in från externa HTTP(S)-servrar, på liknande sätt som raster- och vektorplattor. Då går det att komma åt stora punktmoln utan att först ladda ner dem som LAS/LAZ-filer. EPT-formatet är optimerat för plattor och strömning, så QGIS hämtar bara de små mängder data som behövs för aktuell vy och upplösning. Det fungerar i både 2D- och 3D-vyn.

Punktmoln i LAS/LAZ-format kan konverteras till EPT med [Entwine](https://github.com/connormanning/entwine) eller [Untwine](https://github.com/hobu/untwine), som också följer med QGIS.

Gör så här: Öppna Datakällhanteraren → Punktmoln → välj ”Protokoll” som källtyp och ange datamängdens webbadress (slutar normalt med ”ept.json”).

Du kan testa med [USGS LiDAR-data](https://usgs.entwine.io/). Använd bara länken i kolumnen ”EPT” för någon av datamängderna. Några exempel på slutpunkter är:
- [Chicago](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_IL_4County_Cook_2017_LAS_2019/ept.json)
- [Mount Baker](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_WA_MtBaker_2015_LAS_2017/ept.json)
- [Denmark](https://na-c.entwine.io/dk/ept.json)
- [Nederländerna AHN2](https://na-c.entwine.io/ahn/ept.json)

Alla punktmoln som QGIS läser in bearbetas först till EPT. Leta efter undermappen ”ept_XXX” där originaldata finns. Du kan kopiera den mappen till en HTTP(S)-server och sedan använda funktionen.

![bild30](images/entries/50ed450146655afb5c6ae68f0ead344cfc9eea73.webp)

Funktionen finansierades av [Hobu](https://hobu.co/)

Funktionen utvecklades av [Belgacem Nedjima (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Utskriftslayouter
### Funktion: Alternativet ”Konvertera till statisk text”
För dynamiska eller uttrycksbaserade etiketter kan användare nu välja ”Konvertera till statisk text” i rullgardinsmenyn bredvid ”Infoga/redigera uttryck…” i layoutens etikettegenskaper.

Alternativet utvärderar dynamiska delar av en etikett och ersätter dem med deras aktuella värden.

Det gör det enkelt att konvertera dynamiska etiketter till statiska och sedan finjustera dem manuellt vid behov.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrad förhandsvisning av XYZ-lager i kartobjekt
Förhandsvisningen av XYZ-lager i layoutens kartobjekt har förbättrats så att plattornas zoomnivåer motsvarar dem i den exporterade layouten när man zoomar i layoutredigeraren. Det blir lättare att finjustera placeringen av etiketter, teckenförklaringar och bilder mot en kartförhandsvisning som bättre motsvarar resultatet.

Funktionen finansierades av Kanton Zug – Amt für Raum und Verkehr (ARV)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Uttryck
### Funktion: Funktionen length3D
Funktionen ”length3D” har lagts till för att returnera 3D-längden för en geometri av typen LineGeometry. Den beräknar den kartesiska 3D-längden för ett linjeobjekts geometri. Om geometrin inte är ett 3D-linjeobjekt returneras dess 2D-längd.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Utökade uttrycksfunktioner för listor
Följande listuttryck har lagts till:
- array_count
- array_prioritize
- array_replace

Funktionen finansierades av Canton of Luzern

Funktionen utvecklades av [Damiano Lombardi](https://github.com/domi4484)
### Funktion: Uttryck för MIME-typ
Den nya uttrycksfunktionen `mime_type( bytes )` returnerar MIME-typen, eller [medietypen](https://en.wikipedia.org/wiki/Media_type), för ett byteobjekt i indata

![bild31](images/entries/c6aa4689915ec3337efac4284ed39a15e8cadddf.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Digitalisering
### Funktion: Välj attribut från den största geometrin vid sammanslagning
En knapp för att välja attribut från den största geometrin har lagts till i bekräftelsedialogrutan när redigeringsverktygen för att sammanfoga polygon- och linjeobjekt används.

![bild32](images/entries/e27a6a42f878cdfec87021d53241457aa1d8845f.webp)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
### Funktion: Strömmande digitaliseringsläge
När strömmande digitalisering är aktiverad läggs punkter automatiskt till när muspekaren rör sig, vilket gör att du kan rita på fri hand.

Med tangenten ”R” under digitalisering växlar du mellan strömmande och normal digitalisering (eller digitalisering med cirkulära strängar).

Fungerar med flera kartverktyg, bland annat för att skapa linje- eller polygonobjekt, lägga till ringar och delar, omforma samt dela objekt och delar.

![bild33](images/entries/854b65b029335216c7e37c89168389f945e62fe2.gif)

Funktionen finansierades av Natural Resources Canada, kontrakt 3000720707

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Nytt snappningsalternativ ”Linjeändpunkter”
När läget är aktiverat fäster det bara vid linjernas start- och slutnoder. För polygonlager fäster det endast vid ringarnas första nod.

Funktionen finansierades av Natural Resources Canada, kontrakt 3000720707

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Markera noder med polygon
Vid digitalisering kan användarna nu använda Alt för att markera noder med en polygon.

Det gör det enklare att välja specifika noder med nodverktyget och minskar behovet av flera omgångar med Skift eller Ctrl för att lägga till och ta bort noder i markeringen.

Det minskar också behovet av att rotera kartduken för att rikta in noderna inför markering och underlättar exempelvis val av noder längs bara ena sidan av en böjd väg.

Funktionen stöder följande åtgärder:
- Alt-klicka med nodverktyget för att börja digitalisera en polygon.
- Varje efterföljande klick lägger till en nod i den tillfälliga polygonen.
- Backsteg eller Delete tar bort den senast tillagda noden.
- Esc avbryter polygonmarkeringen, liksom om du tar bort alla polygonens hörn med Backsteg eller Delete.
- Högerklick slutför polygonen och markerar alla noder inom den.

![bild34](images/entries/d4a70011e9064862c99827f5b940805dd2d45182.gif)

Funktionen utvecklades av [Stefanos Natsis](https://github.com/uclaros)
## Datahantering
### Funktion: Varningsikon i lagerträdet för lager med inexakta referenssystem
Det nya alternativet ”Visa varningar om referenssystemens noggrannhet i projektets teckenförklaring” visar en varningsikon vid lager vars referenssystem har identifierade noggrannhetsproblem.

Exempel är lager med ett dynamiskt referenssystem utan koordinatens referensepok eller med ett system baserat på en datumensemble vars noggrannhet överskrider den gräns användaren angett.

Alternativet är avstängt som standard och avsett för teknik, BIM och andra områden där avvikelser på en meter eller mindre är mycket farliga.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Grundläggande stöd för referensepok i dynamiska referenssystem
Grundläggande stöd för koordinatens epok i dynamiska referenssystem som inte är fasta i förhållande till jordplattan har lagts till i linje med relevanta uppdateringar av [GDAL](https://github.com/OSGeo/gdal/pull/3810).

QGIS tar nu hänsyn till källans eller målets referensepok vid transformation till eller från ett dynamiskt referenssystem.

Om en transformation mellan dynamiska referenssystem vid olika epoker försöks, vilket PROJ för närvarande inte stöder, visas en varning om att resultaten kan vara missvisande och inte bör användas vid arbete med höga noggrannhetskrav.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrad projektionsinformation
Hanteringen och visningen av projektionsinformation i QGIS har förbättrats på flera sätt:
- Ett API för att hämta detaljer om PROJ-operationer för referenssystem
- Utökad information om lagrets CRS på informationsfliken i lageregenskaperna, inklusive varningar om noggrannhet
- Variabeln `@map_crs_projection` för att hämta ett läsbart namn på kartans projektion, till exempel ”Albers Equal Area”

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Varningar för referenssystem med datumensemble
QGIS visar nu en varning i projektionsväljaren när ett referenssystem baserat på en datumensemble väljs. Varningen upplyser användaren om att det valda systemet har en inneboende begränsning i noggrannhet.

![bild35](images/entries/b99e932e308d3b6d2b3868a88f3528386adb3d1f.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Bevara lagermetadata vid export av vektorfiler
En kryssruta, ”Bevara lagermetadata”, har lagts till i dialogrutan för export av vektorfiler. När den är markerad kopieras eventuella metadata från källagret och lagras i målfilen.

Funktionen är aktiverad som standard och ser till att metadata överförs korrekt till nyskapade objekt, vilket är särskilt användbart med GPKG-formatet.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Lageranteckningar
QGIS stöder nu lageranteckningar som skapas med åtgärden ”Lägg till lageranteckningar” i lagrets snabbmeny.

Anteckningarna sparas per lager och projekt. De kan innehålla viktiga meddelanden till projektanvändare, till exempel att-göra-listor, bearbetnings- eller hanteringsinstruktioner och andra textbaserade metadata.

En anteckningsikon i lagerpanelen visar vilka lager som har anteckningar. Klicka på ikonen för att redigera anteckningen.

Funktionen diskuterades i [QEP-206](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/206)

Anteckningarna kan kopieras och klistras in på samma sätt som när stilar överförs mellan lager i QGIS.

Lageranteckningar stöds och lagras även i QML-filer (QGIS Style) och QLR-filer (QGIS Layer Definition).

![bild36](images/entries/250d188c3987a1247b9e3a414d5d72c9c681b0ad.webp)

Funktionen finansierades av Alta Ehf

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läs in metadata från .shp.xml automatiskt
QGIS läser nu automatiskt in och konverterar Esri-metadata i en tillhörande .shp.xml-fil. När shapefilens data läses in och metadatafilen finns fylls lagrets metadata i automatiskt.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Överför automatiskt lagerdata från Esri-filgeodatabaser till QGIS lagermetadata
När data läses in från en .gdb-fil försöker QGIS automatiskt konvertera så mycket som möjligt av de ursprungliga Esri-metadata till metadata i QGIS så att de genast kan användas.

Funktionen finansierades av North Road / SLYR

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Läs fältdomäner från dataset
För format som stöder inbäddade fältdomäner, för närvarande GPKG och GDB, konverterar QGIS automatiskt domänen till motsvarande redigerarkonfiguration för fältet.

GPKG/GDB med kodade fältdomäner läses då in med rätt konfiguration av widgeten Värdekarta, så att beskrivningar visas i stället för råkoder. Fält med en intervalldomän (min/max) konverteras också till en intervallwidget.

Funktionen finansierades av North Road

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Tillåt inläsning av GPKG-lager med typen GEOMETRY
GeoPackage stöder lager med en generell ”geometry”-typ. Med QGIS 3.20 går det nu att läsa in dem och ange önskad geometrityp vid inläsningen, precis som i PostGIS.

![bild37](images/entries/a37aab7ea49b4870a931206e88811ebabcff6546.webp)

Funktionen utvecklades av [Marco Bernasocchi (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Stöd för offline-redigering av fälttyperna stränglista och tallista
Offline-redigeringen för PostGIS stöder nu fälttyper för listor med strängar och tal.

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Formulär och widgetar
### Funktion: Återanvänd senaste värdet per fält för nya objekt
Det går nu att styra om senast angivna fältvärden ska återanvändas när nya objekt skapas, oberoende för varje attributfält i varje lager.

Tidigare styrdes detta av en global inställning som fick alla fältvärden i alla lager att sparas och återanvändas när nya objekt skapades under en QGIS-session.

Det ger bättre kontroll över formulären när vissa värden bör återanvändas medan andra ska tömmas eller få ett standardvärde baserat på ett uttryck.

![bild38](images/entries/73f699bdf27a1b3b35de96e7a233d12a49b585d9.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Widget för JSON-visning
En ny visningswidget presenterar JSON-data på ett lättläst sätt. Data kan visas som syntaxmarkerad text eller som ett träd.

![bild39](images/entries/1061561e58e1b0807158ab415f4a13b43589d824.gif)

Funktionen finansierades av [Canton of Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/geoportal/)

Funktionen utvecklades av [Damiano Lombardi](http://damiano@opengis.ch)
## Lagerlegend
### Funktion: Poster för vektoretiketter i teckenförklaringen
QGIS stöder nu poster för lageretiketter i teckenförklaringen, som visar teckensnittsstil och etikettklasser för vektorobjekt.

Det gör det möjligt att identifiera objekt efter etikettstil även när ingen objektsymbologi används.

Beteendet kan styras med det nya alternativet ”Visa etikettförklaring” på fliken Teckenförklaring i vektorlagrets egenskaper.

![bild40](images/entries/89218cecca8823903e432b9cd1a38280cc5101a9.webp)

Funktionen finansierades av Canton of Glarus

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
## Bearbetning
### Funktion: Lägg till alternativ för att spara lagermetadata i algoritmen Paketera lager
Det nya alternativet utökar algoritmen Paketera lager och kopierar källagrets metadata till GeoPackage, där de används som standardmetadata för lagret.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Algoritm för rasterlagrets egenskaper
Algoritmen hämtar grundläggande egenskaper för rasterlager, till exempel storlek i pixlar, pixelmått (kartenheter per pixel), antal band och värdet för saknade data.

Den är avsedd för att hämta dessa egenskaper och använda dem som indatavärden för andra algoritmer i en modell, till exempel för att överföra ett befintligt rasters pixelmått till en GDAL-rasteralgoritm.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrad rasterisering med 3D-stöd
GDAL-processen för rasterisering från vektor till raster stöder nu 3D-data genom att kunna använda objektets Z-värde (höjd) som värde vid rasteriseringen.

Alternativet anger att rastervärdet ska hämtas från objektets Z-värden. Det fungerar för punkter och linjer, med linjär interpolering längs varje segment. För polygoner fungerar det korrekt endast om objekten är plana, det vill säga har samma Z-värde för alla brytpunkter.

Funktionen utvecklades av [talledodiego](https://github.com/talledodiego)
### Funktion: Spara markerade objekt i algoritmen Paketera lager
Algoritmen Paketera lager har ändrats så att den kan spara endast markerade objekt

Funktionen utvecklades av [Stefan Conrads](https://github.com/stefancon)
### Funktion: Loggnivåer för bearbetningssammanhang
En ny egenskap för loggnivå har lagts till i QgsProcessingContext.

Det gör att algoritmer kan anpassa sina utdata efter loggnivån.

Kommandoradsverktyget qgis_process har fått växeln \--verbose för utförlig loggutmatning.

Funktionen finansierades av Natural Resources Canada, kontrakt 3000720411

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Om arbetat verktyg för geometrifästning ger högre hastighet
Under den här utvecklingscykeln har den interna geometrifästningsalgoritmen i QGIS gjorts om, vilket har gett en betydande hastighetsökning. Datamängder som tidigare kunde ta över 10 minuter att bearbeta tar nu mindre än 10 sekunder.

Funktionen finansierades av [SwissTierras Colombia](https://www.swisstierrascolombia.com)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Lägg till funktionen last_value i aggregeringsalgoritmen
Bearbetningsverktyget för aggregering innehåller nu aggregatfunktionen `last_value`, som är särskilt användbar när indatas ordning har betydelse.

![bild41](images/entries/77afe9dba20e9134db3a1c628c5eeebab275b87a.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Program- och projektalternativ
### Funktion: Lägg till ett globalt alternativ för att inaktivera katalogövervakning
Användarna kan välja att inte övervaka kataloger i datakällor som standard. Funktionen gör det också möjligt att inaktivera detta potentiellt oönskade beteende i företagsinstallationer.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: API:er för export och import av autentiseringskonfigurationer i XML
QGIS tillhandahåller nu export- och importfunktioner för autentiseringshanteraren. Funktionen finns ännu inte i det grafiska gränssnittet. Komplexa autentiseringskonfigurationer, exempelvis OAuth 2, kan vid behov krypteras eller lagras som klartext för att underlätta hanteringen.

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
## Bläddrare
### Funktion: Anpassade ikonfärger för mappar i QGIS webbläsarpanel
QGIS låter nu användare ange en egen ikonfärg för olika mappar i bläddraren. På så sätt kan mappar ”märkas” med färger, vilket gör det snabbare att navigera i komplexa mappstrukturer.

![bild42](images/entries/5135bb429434786f87aca3d2deeb980ce874ae44.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: OWS-gruppen har tagits bort från QGIS webbläsarpanel
Den icke fungerande och överflödiga gruppen ”OWS” har tagits bort från QGIS webbläsarpanel.

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
## Dataleverantörer
### Funktion: Lägg till stöd för listor med heltal, reella tal och 64-bitars heltal i OGR
Ytterligare fälttyper för listor har lagts till i OGR-drivrutinen för format som stöder dem, exempelvis GeoJSON.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Utöka läsning av lageregenskaper till andra lagertyper
Tidigare var QGIS möjlighet att komma åt lagermetadata, till exempel för att läsa ett lagers utbredning från metadata, begränsad till vektorlager. Nu omfattar funktionen även andra lagertyper, däribland raster och punktmoln.

Den här funktionen finansierades av Ifremer

Funktionen utvecklades av [rldhont](https://github.com/rldhont)
## QGIS Server
### Funktion: Opacitet för externa lager
Stöd för att styra opaciteten för externa lager som tillhandahålls av QGIS Server

Funktionen utvecklades av [mhugent](https://github.com/mhugent)
### Funktion: Konfigurerbar tjänste-URL
Ytterligare alternativ har lagts till i QGIS Server för att förbättra GetCapabilities-svaret utan att behöva fylla i olika fält i projektkonfigurationen. Många alternativ kan nu också anges med en miljövariabel eller med huvuden från en proxy.

Följande alternativ har lagts till och behandlas av servern i denna ordning:
- Värde som angetts per tjänst i projektet.
- Miljövariabeln `<service>_SERVICE_URL`.
- Miljövariabeln `SERVICE_URL`.
- Den anpassade HTTP-huvudet `X-Qgis-<service>-Service-Url`.
- Det anpassade huvudet `X-Qgis-Service-Url`.
- Bygg från standardhuvudet `Forwarded`.
- Bygg från de halvstandardiserade HTTP-huvudena `X-Forwarded-Host` och `X-Forwarded-Proto`.
- Bygg från standardiserade HTTP-huvudet `Host` och serverprotokollet.
- Bygg från servernamnet och serverprotokollet.

Funktionen utvecklades av [Stéphane Brunner](https://github.com/sbrunner)
## Viktiga rättningar
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Kompileringsvarning i QgsMeshDatasetGroupStore::readXml() | inte rapporterat | [PR #43304](https://github.com/qgis/QGIS/pull/43304) | Ej tillämpligt |
| QGIS kraschar med GDAL 3.3 | [#43224](https://github.com/qgis/QGIS/issues/43224) | [PR #43306](https://github.com/qgis/QGIS/pull/43306) | [PR #43323](https://github.com/qgis/QGIS/pull/43323) |
| Data skadas när ett fält tas bort i ett visst GeoPackage-lager | [#42768](https://github.com/qgis/QGIS/issues/42768) | [PR #43309](https://github.com/qgis/QGIS/pull/43309) | [PR #43322](https://github.com/qgis/QGIS/pull/43322) |
| PyQGIS: WMS-T-lager-URI utan timeDimensionExtent får QGIS att krascha | [#43158](https://github.com/qgis/QGIS/issues/43158) | [PR #43310](https://github.com/qgis/QGIS/pull/43310) | [PR #43324](https://github.com/qgis/QGIS/pull/43324) |
| Datakorruption: Misslyckad överskrivning av GPKG OID/FID gör att värdet spiller över i nästa attributkolumn | [#42274](https://github.com/qgis/QGIS/issues/42274) | [PR #43311](https://github.com/qgis/QGIS/pull/43311) | [PR #43360](https://github.com/qgis/QGIS/pull/43360) |
| ”Dela objekt” orsakar dataförlust | [#41283](https://github.com/qgis/QGIS/issues/41283) | [PR #43328](https://github.com/qgis/QGIS/pull/43328) | [PR #43340](https://github.com/qgis/QGIS/pull/43340) |
| Kontroller av främmande nyckelvillkor ignoreras i GPKG | [#34728](https://github.com/qgis/QGIS/issues/34728) | [PR #43330](https://github.com/qgis/QGIS/pull/43330) | Inte lämpligt |
| Märkligt felmeddelande från SQL Query Composer i WFS-klienten | [#42985](https://github.com/qgis/QGIS/issues/42985) | [PR #43334](https://github.com/qgis/QGIS/pull/43334) | [PR #43341](https://github.com/qgis/QGIS/pull/43341) |
| Hantering av WFS 1.1.0 ExceptionReport: QGIS söker efter attributet 'exceptionCode' men specifikationen anger 'code' | [#42196](https://github.com/qgis/QGIS/issues/42196) | [PR #43335](https://github.com/qgis/QGIS/pull/43335) | [PR #43342](https://github.com/qgis/QGIS/pull/43342) |
| Export av markering från ett stort WFS-lager misslyckas | [#42049](https://github.com/qgis/QGIS/issues/42049) | [PR #43336](https://github.com/qgis/QGIS/pull/43336) | [PR #43343](https://github.com/qgis/QGIS/pull/43343) |
| Lång WKT-sträng gör att lager med avgränsad text misslyckas i 3.16 och 3.18 | [#43256](https://github.com/qgis/QGIS/issues/43256) | [PR #43337](https://github.com/qgis/QGIS/pull/43337) | [PR #43339](https://github.com/qgis/QGIS/pull/43339) |
| Fel referenssystem vid inläsning av ett PostGIS-lager | inte rapporterat | [PR #43338](https://github.com/qgis/QGIS/pull/43338) | Inte lämpligt |
| Nätdata i GRIB-format från ERA5 | [#41809](https://github.com/qgis/QGIS/issues/41809) | [GDAL PR 3875](https://github.com/OSGeo/gdal/pull/3875) | [GDAL PR 3877](https://github.com/OSGeo/gdal/pull/3877) |
| Två filtrerade OGR-lager med samma datakälla återställer inte rätt objektantal eller utbredning när projektet läses in igen | [#43361](https://github.com/qgis/QGIS/issues/43361) | [PR #43372](https://github.com/qgis/QGIS/pull/43372) | [PR #43394](https://github.com/qgis/QGIS/pull/43394) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](https://www.spatialys.com/en/home/)
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Datakällhanteraren kan inte härleda exakt 3D-geometrityp för PostGIS-tabeller med GeometryZ | [#43268](https://github.com/qgis/QGIS/issues/43268) | [PR #43326](https://github.com/qgis/QGIS/pull/43326) |  |
| Villkorsstyrd formatering av attributtabellen fungerar inte med $geometry IS NULL | [#43252](https://github.com/qgis/QGIS/issues/43252) | Fungerar för mig |  |
| QgsZonalStatistics.calculateStatistics() ger ofullständiga utdata | [#43245](https://github.com/qgis/QGIS/issues/43245) | [PR #43332](https://github.com/qgis/QGIS/pull/43332) | [PR #43378](https://github.com/qgis/QGIS/pull/43378) |
| Ogiltig begäran på feed.qgis.org | [#43232](https://github.com/qgis/QGIS/issues/43232) | [PR #43333](https://github.com/qgis/QGIS/pull/43333) | Inte relevant |
| Server: överlappande kolumner och innehåll för dataposter som HTML-sidor i WFS3/API Features | [#42269](https://github.com/qgis/QGIS/issues/42269) | [PR #43363](https://github.com/qgis/QGIS/pull/43363) | [PR #43380](https://github.com/qgis/QGIS/pull/43380) |
| Datumtransformation med anpassat gsb-rutnät för WMS-lager fungerar inte i QGIS Server | [#43072](https://github.com/qgis/QGIS/issues/43072) | [PR #43365](https://github.com/qgis/QGIS/pull/43365) | Inte relevant |
| Server: Åtgärda att QGIS_OPTIONS_PATH inte fungerar för PROJ | inte rapporterat | [PR #43366](https://github.com/qgis/QGIS/pull/43366) | Inte lämpligt |
| GetFeatureInfo för kedjad WFS misslyckas | [#42062](https://github.com/qgis/QGIS/issues/42062) | Fungerar för mig |  |
| Fristående server: åtgärda att orapporterad projektlagring inte stöds med -p | inte rapporterat | [PR #43381](https://github.com/qgis/QGIS/pull/43381) | [PR #43464](https://github.com/qgis/QGIS/pull/43464) |
| QGIS Server GetPrint: HIGHLIGHT_GEOM skrivs inte ut när kartlagren följer ett karttema | [#34178](https://github.com/qgis/QGIS/issues/34178) | [PR #43391](https://github.com/qgis/QGIS/pull/43391) | Riskabelt |
| Antalet objekt blir fel när objekt läggs till från en tabell med blandade geometrier | [#43199](https://github.com/qgis/QGIS/issues/43199) | Fungerar för mig |  |
| Alla geometrityper hittas inte i en PostGIS-tabell med Spatial Type of Geometry | [#43186](https://github.com/qgis/QGIS/issues/43186) | [PR #43419](https://github.com/qgis/QGIS/pull/43419) | Riskabelt |
| Ikonen uppdateras inte när ett arbetslager sparas | inte rapporterat | [PR #43431](https://github.com/qgis/QGIS/pull/43431) | [PR #43463](https://github.com/qgis/QGIS/pull/43463) |
| Åtgärda protokollistan i anpassad SSH-konfiguration | inte rapporterat | [PR #43432](https://github.com/qgis/QGIS/pull/43432) | Inte lämpligt |
| Krasch vid avslut av QGIS när en tabell med läget Visa synliga och sammanfogningar lämnas öppen | [#43287](https://github.com/qgis/QGIS/issues/43287) | [PR #43434](https://github.com/qgis/QGIS/pull/43434) | Inte lämpligt |
| ”Visa etikett” är inaktiverat i komponentdesignern men etiketten visas ändå i attributformuläret om flikar används i dra-och-släpp-designern och fältkomponenten placerats på en flik | [#43103](https://github.com/qgis/QGIS/issues/43103) | [PR #43435](https://github.com/qgis/QGIS/pull/43435) | Att göra |
| QGIS webbläsarpanel lägger till lager i projekt med ett inledande blanksteg i namnet | [#43129](https://github.com/qgis/QGIS/issues/43129) | [PR #43436](https://github.com/qgis/QGIS/pull/43436) | Inte lämpligt |
| Fel i saveStyleToDatabase() vid sparande av fler än ett lager till en GPKG-fil | [#42988](https://github.com/qgis/QGIS/issues/42988) | Fungerar för mig |  |
| Komponentparametrar för relationer i designern för dra och släpp sparas inte | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43468](https://github.com/qgis/QGIS/pull/43468) | Inte lämpligt |
| Regelbaserad rendering visar ibland inte alla resultat | [#43181](https://github.com/qgis/QGIS/issues/43181) | [PR #43502](https://github.com/qgis/QGIS/pull/43502) | Riskabelt |
| Åtgärda att rasterbandsstatistik saknas i informationspanelen utan att det rapporteras | inte rapporterat | [PR #43507](https://github.com/qgis/QGIS/pull/43507) |  |
| Rasterkalkylatorn skapar eller lagrar inte statistik för utdatarastren | [#42835](https://github.com/qgis/QGIS/issues/42835) | [PR #43512](https://github.com/qgis/QGIS/pull/43512) | Inte prioriterat |
| Formulärets värderelation respekterar inte kolumnens standardvärde | [#41951](https://github.com/qgis/QGIS/issues/41951) | Fungerar för mig |  |
| Attributtabellens formulärvy kan visa ”spökattribut” | [#43477](https://github.com/qgis/QGIS/issues/43477) | [PR #43533](https://github.com/qgis/QGIS/pull/43533) | Inte prioriterat |
| Problem med standardvillkoret för PG-identitet | <https://lists.osgeo.org/pipermail/qgis-user/2021-June/048983.html> | [PR #43529](https://github.com/qgis/QGIS/pull/43529) | Inte lämpligt |
| PyQGIS 3.18.3: fel när ett WMS-lager läggs till | [#43580](https://github.com/qgis/QGIS/issues/43580) | [PR #43581](https://github.com/qgis/QGIS/pull/43581) | Att göra |
| ”Återanvänd senast angivna attributvärden” gör att nya objekt skapas långsamt i stora vektorlager | [#42909](https://github.com/qgis/QGIS/issues/42909) | [PR #43584](https://github.com/qgis/QGIS/pull/43584) | Att göra |
| Borttagning av ”alla andra värden” förstör datumbaserad kategoriserad symbologi | [#43651](https://github.com/qgis/QGIS/issues/43651) | [GDAL PR 3978](https://github.com/OSGeo/gdal/pull/3978) |  |
| Åtgärda dokumentationens doctest-byggen | <https://github.com/qgis/QGIS-Documentation/pull/6747> | <https://github.com/qgis/QGIS-Documentation/pull/6747> | Inte relevant |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Funktion: Felrättningar av Paul Blottiere
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| VERSION är nu obligatoriskt i WMS 1.3.0 för GetMap-begäranden | inte rapporterat | [PR #43459](https://github.com/qgis/QGIS/pull/43459) | [PR #43467](https://github.com/qgis/QGIS/pull/43467) |
| WMTS GetCapabilities och axelordning | [#34826](https://github.com/qgis/QGIS/issues/34826) | [PR #43280](https://github.com/qgis/QGIS/pull/43280) | [PR #43772](https://github.com/qgis/QGIS/pull/43772) |
| Använd den lägsta versionen vid WMS-förhandling | [#41051](https://github.com/qgis/QGIS/issues/41051) | [PR #41376](https://github.com/qgis/QGIS/pull/41376) | Riskabelt |
| QGIS kraschar i vissa fall när en post läggs till i en lagertabell i minnet (”tillfälligt lager”) | [#42578](https://github.com/qgis/QGIS/issues/42578) | Fungerar för mig |  |
| QGIS misslyckas utan meddelande när ett hjälplager inte kan skapas | inte rapporterat | [PR #43543](https://github.com/qgis/QGIS/pull/43543) | [PR #43773](https://github.com/qgis/QGIS/pull/43773) |
| Det går inte att spara hjälplagringen | [#26365](https://github.com/qgis/QGIS/issues/26365) | [PR #43560](https://github.com/qgis/QGIS/pull/43560) | Riskabelt |
| WMS GetFeatureInfo skickar inte parametern TIME för ett tidsstyrt lager | [#42141](https://github.com/qgis/QGIS/issues/42141) | [PR #43599](https://github.com/qgis/QGIS/pull/43599) | [PR #43774](https://github.com/qgis/QGIS/pull/43774) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Paul Blottiere](https://www.qcooperative.net/)
### Funktion: Felrättningar av Denis Rouzaud
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Komponentparametrar för relationer i designern för dra och släpp sparas inte | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43479](https://github.com/qgis/QGIS/pull/43479) | Inte relevant |
| En skrivskyddad linjeredigerare i stället för en kombinationsruta för relationsreferenser gör att ett underordnat objekt inte kan läggas till från det överordnade | [#42813](https://github.com/qgis/QGIS/issues/42813) | [PR #43509](https://github.com/qgis/QGIS/pull/43509) | För riskabelt/värt det inte |
| Sökfiltret för objekt i alla lager saknar ”Öppna formulär” (det finns i det aktiva filtret). Visa formuläret i stället för ett fel för lager utan geometri. | inte rapporterat | [PR #43462](https://github.com/qgis/QGIS/pull/43462) | ? |
| Kan inte lägga till en polymorf relation | [#41959](https://github.com/qgis/QGIS/issues/41959) | [PR #43488](https://github.com/qgis/QGIS/pull/43488) | Inte relevant |
| Filteruttrycket från relationsreferenswidgeten i attributformuläret fungerar inte korrekt | [#42803](https://github.com/qgis/QGIS/issues/42803) | [PR #43523](https://github.com/qgis/QGIS/pull/43523) | Ja |
| Åtgärda att bildobjektet i layouten hanterar en obefintlig filsökväg från ett uttryck felaktigt | [#42280](https://github.com/qgis/QGIS/issues/42280) | [PR #43119](https://github.com/qgis/QGIS/pull/43119) |  |
| Relationsfel: knappen för att zooma till underordnat objekt försvinner | [#34477](https://github.com/qgis/QGIS/issues/34477) | Fungerar för mig |  |
| Widgetarna Värderelation och Relationsreferens: Poster sorteras trots att alternativet ”Sortera efter värde” inte är markerat | [#26468](https://github.com/qgis/QGIS/issues/26468) | Osäkert hur detta ska åtgärdas just nu |  |
| Fel när ett objekt med en polymorf relation läggs till | [#41962](https://github.com/qgis/QGIS/issues/41962) | Åtgärdat |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| QgsProjectionSelectionWidget::selectCrs() kan inte åsidosättas i Python | [#43019](https://github.com/qgis/QGIS/issues/43019) | Fungerar för mig. |  |
| Ett fel i FindPyQt5.py? | [#41913](https://github.com/qgis/QGIS/issues/41913) | [#41913](https://github.com/qgis/QGIS/issues/41913) | Inte relevant |
| Ikonen för kärninsticksmodulen Geometry Checker saknas | [#42708](https://github.com/qgis/QGIS/issues/42708) | [PR #43536](https://github.com/qgis/QGIS/pull/43536) | [PR #43549](https://github.com/qgis/QGIS/pull/43549) |
| Ta bort den icke fungerande OWS-gruppen från QGIS webbläsarpanel | [#24841](https://github.com/qgis/QGIS/issues/24841) | [PR #43559](https://github.com/qgis/QGIS/pull/43559) | Inte lämpligt |
| Bygget misslyckas med extern qwtpolar | [#41910](https://github.com/qgis/QGIS/issues/41910) | [PR #43551](https://github.com/qgis/QGIS/pull/43551) | [PR #43583](https://github.com/qgis/QGIS/pull/43583) |
| Verktyget Kontrollera geometrier sparar inte ändringar av standardåtgärden | [#42489](https://github.com/qgis/QGIS/issues/42489) | [PR #43550](https://github.com/qgis/QGIS/pull/43550) | [PR #43568](https://github.com/qgis/QGIS/pull/43568) |
| Felaktig plats för felutdata vid giltighetskontroll av data med en viss typ av 3D-fel | [#43582](https://github.com/qgis/QGIS/issues/43582) | [PR #43588](https://github.com/qgis/QGIS/pull/43588) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Loïc Bartoletti](https://www.oslandia.com/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| PostgreSQL-tabeller med intarray-fält som primärnyckel orsakar problem i Python-skript | [#42778](https://github.com/qgis/QGIS/issues/42778) | [PR #43493](https://github.com/qgis/QGIS/pull/43493) | [PR #43510](https://github.com/qgis/QGIS/pull/43510) |
| Kan inte skapa en QgsFeatureFilterModel-instans med PyQGIS | [#42488](https://github.com/qgis/QGIS/issues/42488) | [PR #43494](https://github.com/qgis/QGIS/pull/43494) | [PR #43516](https://github.com/qgis/QGIS/pull/43516) |
| QGIS kraschar vid inläsning av en ui-fil | [#42379](https://github.com/qgis/QGIS/issues/42379) | Fungerar |  |
| QVariantList-fält visar inget i attributtabellen när listan innehåller ett enda värde | [#33108](https://github.com/qgis/QGIS/issues/33108) | [PR #43508](https://github.com/qgis/QGIS/pull/43508) | [PR #43530](https://github.com/qgis/QGIS/pull/43530) |
| Kopiera referenssystemet till urklipp när markerade objekt kopieras | [#40117](https://github.com/qgis/QGIS/issues/40117) | [PR #43527](https://github.com/qgis/QGIS/pull/43527) | [PR #43532](https://github.com/qgis/QGIS/pull/43532) |
| En pågående anslutningsuppgift gör det omöjligt att avsluta QGIS | [#40001](https://github.com/qgis/QGIS/issues/40001) | [PR #43587](https://github.com/qgis/QGIS/pull/43587) |  |
| Insticksmodulhanteraren fungerar inte med en proxy | [#43284](https://github.com/qgis/QGIS/issues/43284) | Återkoppling |  |
| Formuläret kan inte initiera $geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #43617](https://github.com/qgis/QGIS/pull/43617) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Julien Cabieces](https://www.oslandia.com/)
### Funktion: Felrättningar av Peter Petrik
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Lösenord kan inte sparas i nyckelringen i macOS med QGIS 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | Återkoppling |  |
| Felaktig profil gör att två instanser startas | [#29379](https://github.com/qgis/QGIS/issues/29379) | Inte längre ett problem |  |
| Initieringsfel för GRASS-insticksmodulen i macOS | [#41782](https://github.com/qgis/QGIS/issues/41782) | Fungerar för mig. |  |
| Datakällhanteraren identifierar PostGIS-rastrets utbredning felaktigt i macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | Utredning |  |
| Krasch med punktmoln vid inzoomning i 3D-visaren [Mac] | [#41903](https://github.com/qgis/QGIS/issues/41903) | [PR #43743](https://github.com/qgis/QGIS/pull/43743) | Inte relevant |
| Krasch när ”Visa begränsningsrutor” markeras i 3D-vyinställningarna | [#40766](https://github.com/qgis/QGIS/issues/40766) | [PR #43755](https://github.com/qgis/QGIS/pull/43755) | backport_bot |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL (om rapporterat, GitHub) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Åtgärda att QGIS webbläsarpanel kan låsa QGIS när fjärrplatser genomsöks | Många PR |  |  |
| [3D] Åtgärda återgivning av böjda linjer med enkel linjeåtergivare | inte rapporterat | [Incheckning 700390a](https://github.com/qgis/QGIS/commit/700390abff6928636de010c49746a10129c215eb) |  |
| Åtgärda lagerförhandsvisning via datakällpanelen | [#43303](https://github.com/qgis/QGIS/issues/43303) | [Incheckning 7bf85a0](https://github.com/qgis/QGIS/commit/7bf85a0cccc105208a0a9563396ad8ca10a38810) |  |
| [Uttryck] Åtgärda utvärdering av round(...) när indatavärdet är en sträng med ett decimaltal | [#36467](https://github.com/qgis/QGIS/issues/36467) | [Incheckning 42c2061](https://github.com/qgis/QGIS/commit/42c2061c5418bbcfa2fde8aac35486ac7fcb26b1) |  |
| Åtgärda att etikettmaskningsinställningar försvinner för lager med ”,” eller ”;” i texten | [#37473](https://github.com/qgis/QGIS/issues/37473) | [Incheckning 3d4e2f4](https://github.com/qgis/QGIS/commit/3d4e2f460f5ca04a469a2549c69b96dea889b174) |  |
| Åtgärda att symbolmaskning utan överordnad symbol kan tvinga kartor till rasterisering | inte rapporterat | [Incheckning ffc500d](https://github.com/qgis/QGIS/commit/ffc500d79de02d9f83d36a8fa40b4436079be04d) |  |
| Åtgärda markering av objekt som använder variabler i filterregler | [#42006](https://github.com/qgis/QGIS/issues/42006) | [Incheckning d41c234](https://github.com/qgis/QGIS/commit/d41c2342676098e9c9991305711b9eea748bb858) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| [Etikettering] Använd ”Från symbolgränser” som standard för kartografisk punktetikettplacering | [#25866](https://github.com/qgis/QGIS/issues/25866) | [Incheckning 4ad5d36](https://github.com/qgis/QGIS/commit/4ad5d36d93df8eaf0105aed2c9918197f5bf67ef) |  |
| Åtgärda att konstruktorn QgsLineString i PyQGIS endast godtar listor med QgsPoint, inte QgsPointXY som dokumentationen anger | [#43200](https://github.com/qgis/QGIS/issues/43200) | [Incheckning 2b6c3c1](https://github.com/qgis/QGIS/commit/2b6c3c1db2cc3c8214a6c019c2c044b8bae712f2) |  |
| Åtgärda krasch vid ändring av symbolnivåer via stilpanelen | [#42671](https://github.com/qgis/QGIS/issues/42671) | [Incheckning f3f4c17](https://github.com/qgis/QGIS/commit/f3f4c17c5fa1d71670d505a2938da2345c683909) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Tillåt att datadefinierade knappar som pekar på obefintliga fält rensas | inte rapporterat | [Incheckning ee03ad5](https://github.com/qgis/QGIS/commit/ee03ad5991094ec975118c986075d0e830dec469) |  |
| [Bearbetning] Python-posten i historikdialogrutan bör vara en processing.run-rad, inte processing.execAlgorithmDialog | inte rapporterat | [Incheckning 61ac64c](https://github.com/qgis/QGIS/commit/61ac64c5a146adc72d38eaf5ab3fe35a6f51be20) |  |
| Försök inte återge teckensnittsmarkörsymboler med enorma teckenstorlekar, så undviks krascher | [#42270](https://github.com/qgis/QGIS/issues/42270) | [Incheckning 12d1078](https://github.com/qgis/QGIS/commit/12d1078a8bc11caef7002629e6315cf50522e732) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Åtgärda att Qgis::MessageLevel::None saknas i PyQGIS | [#42996](https://github.com/qgis/QGIS/issues/42996) | [Incheckning 02266ef](https://github.com/qgis/QGIS/commit/02266ef8e66ef6613d27e7818e0e7adf0d5a3271) |  |
| Åtgärda att markörsymbolens begränsningsruta felaktigt omfattar inaktiverade symbollager | inte rapporterat | [Incheckning ca54e8f](https://github.com/qgis/QGIS/commit/ca54e8f8520453954e06e4d91adbd375287ddadd) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Åtgärdar låsning vid återgivning av sammanfogade lager | [#38551](https://github.com/qgis/QGIS/issues/38551) | [Incheckning ca00377](https://github.com/qgis/QGIS/commit/ca00377027dc7ae6066d8ca5fc3da35ad46dd7c2) | [Incheckning cdbf722](https://github.com/qgis/QGIS/commit/cdbf7224f716a7272e89239895ae254d2ee31bcd) |
| [Tid] Åtgärdar trasiga animationer när intervallet inte är ett heltal (till exempel 1,5 timmar) | inte rapporterat | [Incheckning 81ec79c](https://github.com/qgis/QGIS/commit/81ec79c0e5d31f0e56413fdb01af320fbc00c564) |  |
| Åtgärda attributvalet för DXF-lagernamn | [#42575](https://github.com/qgis/QGIS/issues/42575) | [Incheckning 66c6ef9](https://github.com/qgis/QGIS/commit/66c6ef96bcd4bcce4fa06cfc4ea62c87ac2898c9) |  |
| Åtgärdar att båda alternativknapparna Filter och Annars kan avmarkeras i widgeten för regelbaserad etikettering | inte rapporterat | [Incheckning 1fcb9752](https://github.com/qgis/QGIS/commit/1fcb97522c34d319c18bab13e4ccc64d6161bbef) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Åtgärdar att en annars-regel för regelbaserad etikettering inte kan ändras tillbaka till en vanlig regel | inte rapporterat | [Incheckning de92ca0](https://github.com/qgis/QGIS/commit/de92ca034714452e8de139584518277092ea6c3c) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Åtgärda att datadefinierade egenskaper som är knutna till ett fält kan få fel värde när fältet har NULL-värde | inte rapporterat | [Incheckning 4e25c6b](https://github.com/qgis/QGIS/commit/4e25c6bcf413c8d93a09839696dbc93ae0e55f64) | [Incheckning 2a3bcc3](https://github.com/qgis/QGIS/commit/2a3bcc365d901c3d69270fd9c4a9a2165c2cbd31) |
| Åtgärda felaktig koordinattransformation vid export av objekt till DXF | [#43449](https://github.com/qgis/QGIS/issues/43449) | [Incheckning 65c02e0](https://github.com/qgis/QGIS/commit/65c02e024a767ccc57283ec29a9c1b6d6ef8003f) | [Incheckning 044f6a1](https://github.com/qgis/QGIS/commit/044f6a1ec2d96314805ee9ab9be73d8d25e38597) |
| [Bearbetning] Visa inte underordnade modellalgoritmers utdata som val för indata som tar flera lager vid modellkörning | [#41210](https://github.com/qgis/QGIS/issues/41210) | [Incheckning f4477b2](https://github.com/qgis/QGIS/commit/f4477b2cc4f29553ceb8c3d2d82139bc955ffd0c) |  |
| Utöka dokumentationen för QgsPoint/QgsPointXY så att det framgår när respektive klass ska användas | [#43598](https://github.com/qgis/QGIS/issues/43598) | [Incheckning ae83444](https://github.com/qgis/QGIS/commit/ae83444c9f0c5ce8056ac7b282d6fb1dedc43ad4) |  |
| Åtgärda krasch när verktyget Union avbryts | [#43553](https://github.com/qgis/QGIS/issues/43553) | [Incheckning b1f50bb](https://github.com/qgis/QGIS/commit/b1f50bbc2cefe593918b73af7d2b92ffac9b764d) | [Incheckning 1f25ba5](https://github.com/qgis/QGIS/commit/1f25ba5dbc58bc2f2efd1d930a6104110abe1569) |
| Åtgärdar att inställningen ”Tvinga återgivning av lager som raster” inte kopierades korrekt | [#43535](https://github.com/qgis/QGIS/issues/43535) | [Incheckning 1313786](https://github.com/qgis/QGIS/commit/131378650ff47f35588eed04162a7e2f2c728abf) | [Incheckning dcd016b](https://github.com/qgis/QGIS/commit/dcd016bace01506aa283aa7e6760ebe13bfa0d73) |
| Åtgärda kraftigt försämrad prestanda i attributtabellen | inte rapporterat | [Incheckning 5fdb88b](https://github.com/qgis/QGIS/commit/5fdb88bae3e40316a489d71594f17548f7a55f00) | [Incheckning 4970c3a](https://github.com/qgis/QGIS/commit/4970c3a9dbc66d1b2d155e3cdd07df200ee1c14a) |
| Åtgärdar prestandaproblem i attributtabellen när filtret ”Redigerade eller nya objekt” används | inte rapporterat | [Incheckning af021f1](https://github.com/qgis/QGIS/commit/af021f10fb73d4850a0486527775e7fdc101ef47) |  |
| Åtgärda ogiltigt felmeddelande när ett uttryck skapas för ett textobjekt i layouten | [#42884](https://github.com/qgis/QGIS/issues/42884) | [Incheckning db74013](https://github.com/qgis/QGIS/commit/db74013c7fc5966436fc41b3d912e93367bbec23) |  |
| Förtydliga etiketterna i tidsstyrenheten | inte rapporterat | [Incheckning ed346d8](https://github.com/qgis/QGIS/commit/ed346d88fd3ebdf16839fa5b750dc92731cecfb6) |  |
| Rita om kartans arbetsyta korrekt när ändringar i projektegenskaperna tillämpas | inte rapporterat | [Incheckning 41f9842](https://github.com/qgis/QGIS/commit/41f98420e028c251cd0619242b5c1e8d01f5d41e) | [Incheckning 607b44b](https://github.com/qgis/QGIS/commit/607b44b1e0175a97c103eb7c04f2450c1ff924d3) |
| Få de interaktiva etiketteringsverktygen att fungera korrekt med datadefinierade egenskaper som inte är kopplade till fält | inte rapporterat | [Incheckning c6bd366](https://github.com/qgis/QGIS/commit/c6bd366112f92e836dd071dd395f8b3dbf982d50) |  |
| Åtgärda krasch vid etikettering om etiketten har datadefinierade x/y-värden och ett projektionsfel uppstår när koordinaterna transformeras | inte rapporterat | [Incheckning 8943ac7](https://github.com/qgis/QGIS/commit/8943ac76d598f96c59d59a2ed530a972f07f89a1) | [Incheckning 2fe68cc](https://github.com/qgis/QGIS/commit/2fe68cc2f9c776f12fb94886d9c5d660a7d2a99f) |
| [Tid] Åtgärdar filtergenerering för tidsberoende vektorlager | [#38468](https://github.com/qgis/QGIS/issues/38468) | [Incheckning 544708f](https://github.com/qgis/QGIS/commit/544708f4aade5c4451463e045fd23c168552ab40) |  |
| Åtgärda formateringen av undantagsblock i PyQGIS-dokumentationen | inte rapporterat | [Incheckning 8359281](https://github.com/qgis/QGIS/commit/835928101213484c23f46e5c91b8329102478534) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Åtgärda att zonstatistiken inte hanterar koordinattransformationer korrekt | [#26858](https://github.com/qgis/QGIS/issues/26858) | [Incheckning e70cf8d](https://github.com/qgis/QGIS/commit/e70cf8da2747c13e02866bc940ce4dbb3af41815) | [Incheckning c82678d](https://github.com/qgis/QGIS/commit/c82678dd6136de79cd76206c9ca25b1f9e34abd2) |
| Förutsätt inte att owslib \>= 0.20 är tillgängligt | [#38074](https://github.com/qgis/QGIS/issues/38074) | [Incheckning 3cf9083](https://github.com/qgis/QGIS/commit/3cf9083743de2a72893d2efeddcfb29f3ea7130f) | [Incheckning eb1a55a](https://github.com/qgis/QGIS/commit/eb1a55a146d1dddb7ddf52da9c961e4c5a8cce96) |
| Åtgärda krasch i geometrikontrollen när tomma geometrier hittas | [#38983](https://github.com/qgis/QGIS/issues/38983) | [Incheckning 73a4948](https://github.com/qgis/QGIS/commit/73a49489c857ec492f62bb8ef0ec2494d93d368a) | [Incheckning 6938593](https://github.com/qgis/QGIS/commit/69385937d842cfa88ff65663591049ca210403b8) |
| [Tid] Åtgärdar felaktig bildrutelängd för sista bildrutan i animeringsläget | [#40777](https://github.com/qgis/QGIS/issues/40777) | [Incheckning f76747b](https://github.com/qgis/QGIS/commit/f76747b8b1ffd93844767ad9b66e3601b96a98a2) |  |
| Använd som standard de senaste 24 timmarna i steg om en timme i stället för ett förvirrande intervall med längden noll | [#40868](https://github.com/qgis/QGIS/issues/40868) | [Incheckning 5f5a3a7](https://github.com/qgis/QGIS/commit/5f5a3a7e46fac5a4939d90f2eaf57a8b61008789) |  |
| Åtgärda att tidsfält återställs om de tidigare saknade värde | [#43643](https://github.com/qgis/QGIS/issues/43643) | [Incheckning 9de5d25](https://github.com/qgis/QGIS/commit/9de5d2500bd358c1214b17434424d1c301444b03) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| [Bearbetning] Åtgärdar körning av modeller via QGIS webbläsarpanel eller dra och släpp | [#43698](https://github.com/qgis/QGIS/issues/43698) | [Incheckning cbe2678](https://github.com/qgis/QGIS/commit/cbe2678e34767f01dd3d2578261c4e55e40a00ba) | [Incheckning 9e0cdcb](https://github.com/qgis/QGIS/commit/9e0cdcba48de04a3fb3a6aa81276e68a0447a6fd) |
| Åtgärda QgsDistanceArea.bearing() | inte rapporterat | [Incheckning 0b499d3](https://github.com/qgis/QGIS/commit/0b499d3a0058dbb234ce54f6329015818a9ccde7) |  |
| Begränsa inte tillägget av valda CRS i listan över senaste CRS till några få dialogrutor | inte rapporterat | [Incheckning 870945c](https://github.com/qgis/QGIS/commit/870945c476c1a429eb410af2a793644a7b1db85f) |  |
| [Bearbetning] Åtgärdar användning av datadefinierade parametervärden vid redigering av objekt på plats | [#43758](https://github.com/qgis/QGIS/issues/43758) | [Incheckning 3ae9625](https://github.com/qgis/QGIS/commit/3ae96253de7efc5e8921e776ae91de4b9281d90c) |  |
| [Layouter] Åtgärdar att formers begränsningsruta inte inkluderar linjebredden efter inläsning från XML | [#43748](https://github.com/qgis/QGIS/issues/43748) | [Incheckning fad1800](https://github.com/qgis/QGIS/commit/fad18003b3560e6daa1c47080f5b2fe10ddef9e6) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
