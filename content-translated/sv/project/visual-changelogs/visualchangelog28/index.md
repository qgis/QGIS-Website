---
HasBanner: false
draft: false
releaseDate: '2015-02-20'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.8
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.8{#changelog28 }
Utgivningsdatum: 2015-02-20

Detta är ändringsloggen för nästa utgåva av QGIS, version 2.8 "Wien". Wien är värdstaden för våra utvecklarmöten i november 2009 och återigen i mars 2014.

**Långtidsversion**

Det här är en särskild utgåva eftersom den betecknas "LTR" (långtidsutgåva). Långtidsutgåvor får tillbakaporterade felrättningar under ett år och har permanent funktionsstopp. Det innebär att endast felrättningar och mindre uppdateringar tillkommer.

Syftet med LTR-utgåvor är att ge företag och organisationer en stabil plattform som ändras mer sällan, så att de slipper uppdatera användarnas kunskaper, utbildningsmaterial med mera oftare än en gång om året. LTR:s framgång beror i hög grad på er användare. Vi behöver ert stöd för att finansiera felrättningar. Se också till att era supportavtal anger att fel som rättas på ert uppdrag ska rättas både i LTR-grenen och i vår vanliga utvecklingsgren.

Om en LTR är viktig för er kan ni överväga att stödja QGIS-projektet direkt eller uppmuntra er kommersiella leverantör att använda LTR som grund för er företagslösning. Då kan alla dra nytta av en stabil plattform som ständigt förbättras. För användare och organisationer som vill ligga i framkant fortsätter våra ordinarie utgåvor var fjärde månad som vanligt.

**Nya funktioner**

QGIS 2.8 är också en särskild utgåva eftersom den innehåller så många nya funktioner, justeringar och förbättringar som gör det populäraste fria GIS-programmet för skrivbordet ännu mer mångsidigt och användbart.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ned tid och arbete, eller finansierar andras arbete.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Till sist vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
- **Guldsponsor: Asia Air Survey, Japan** <http://www.asiaairsurvey.com/>
- Silversponsor: [Sourcepole AG, Schweiz](http://www.sourcepole.com/)
- Silversponsor: [Förbundslandet Vorarlberg, Österrike](http://www.vorarlberg.at/)
- Silversponsor: [Office of Public Works, Irland](http://www.opw.ie/)
- Bronssponsor: [GIS3W, Italien](http://www.gis3w.it/)
- Bronssponsor: [www.molitec.it, Italien](http://www.molitec.it/)
- Bronssponsor: [www.argusoft.de, Tyskland](http://www.argusoft.de)
- Bronssponsor: [www.openrunner.com, Frankrike](http://www.openrunner.com)
- Bronssponsor: [GKG Kassel (Dr.-Ing. Claas Leiner), Tyskland](http://www.gkg-kassel.de/)
- Bronssponsor: [Customer Analytics, USA](http://www.customeranalytics.com/)
- Bronssponsor: [Urbsol, Australien](http://www.urbsol.com.au/)
- Bronssponsor: [MappingGIS, Spanien](http://www.mappinggis.com/)
- Bronssponsor: [Lutra Consulting, Storbritannien](http://www.lutraconsulting.co.uk/)
- Bronssponsor: [ADLARES GmbH, Tyskland](http://www.adlares.com/)
- Bronssponsor: [Avioportolano Italia, Italien](http://www.avioportolano.it/)
- Bronssponsor: [Faculty of Geology, Geophysics and Environmental Protection, AGH, ​University of Science and Technology, Polen](http://www.wggios.agh.edu.pl/en)

En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell projektsponsor kan du läsa mer på vår [sponsringssida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsringen hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning.

Om du tycker om att använda QGIS får du gärna stödja projektet med ett [ekonomiskt bidrag](https://qgis.org/en/site/getinvolved/donations.html) eller genom att bidra med [tid och kunskap](https://qgis.org/en/site/getinvolved/index.html)! Vi vill också uppmuntra dig att stödja en utvecklares [särskilda insamling](http://blog.vitu.ch/10102014-1046/crowdfunding-initiative-automated-testing) för en fungerande testsvit för QGIS. Det skulle förbättra kvalitetssäkringen och hjälpa oss att leverera så bra utgåvor som möjligt.

QGIS är fri programvara och du är inte skyldig att betala något för att använda den. Vi vill uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle blir bättre när människor får verktyg för att fatta geografiskt grundade beslut.

{{<table-of-contents >}}
## Allmänt
### Funktion: Ange uttryck i spinnrutor
När du redigerar attribut i **attributtabellen eller formulär** kan du nu ange uttryck direkt i de numeriska inmatningsrutorna, till exempel `5 * 2.5`. De utvärderas automatiskt.

![](images/entries/e094287244ee1fe161c8ca95951c2d11ca1e6cdd.webp)
### Funktion: Bokmärken kan importeras och exporteras
Det går nu att spara bokmärken i en fil och läsa in dem därifrån. Det gör det enkelt att dela bokmärkta platser eller flytta dem mellan datorer.

**Funktionen utvecklades av:** Salvatore Larosa

![](images/entries/e3d35c32da659821bc0c657b8e7ba40587a1bfb2.webp)
### Funktion: Förbättringar av uttryck
- **Heltalsdivision ger ett decimaltal när det behövs**: Tidigare gav division av två heltal i ett uttryck alltid ett heltal, till exempel `5 / 2 = 2`. Nu blir resultatet ett decimaltal när det behövs, så att `5 / 2 = 2.5`, vilket användarna förväntar sig. En ny operator för heltalsdivision, `//`, har lagts till för att efterlikna det tidigare beteendet, till exempel `5 // 2 = 2`.
- **Ny funktion `if()`**: Det finns nu ett nytt uttryck, `if(cond, true, false)`
- **Kortsluten utvärdering av uttryck**
- **Hämta och transformera geometri**: Dessa nya nyckelord kan användas med `getFeature` för geometriska tester som intersects, crosses och contains.
- `geometry` – returnerar objektets geometri
- `transform` – returnerar den transformerade geometrin

![](images/entries/ec56f9b8331e619ad1a44970fde655b68125f9d8.webp)
### Funktion: Ramverk för kontinuerlig testning och förbättrad kvalitetssäkring
För att fortlöpande förbättra QGIS stabilitet och kvalitet testas nu varje incheckning mot en växande testsvit som automatiskt upptäcker regressioner. I bilden till höger ser du hur inkommande pull-begäranden på vår GitHub-sida automatiskt märks med en bock eller ett kryss beroende på om testsviten lyckades på [Travis.ci](https://travis-ci.org/qgis/QGIS) när begäran skapades eller uppdaterades.

Vi genomsöker också regelbundet källkoden till QGIS med Coverity. På så sätt har vi identifierat och rättat över 1 000 flaggade problem, bland annat minnesläckor och möjliga krascher. QGIS har en feltäthet på 0,01, medan genomsnittet för program av liknande storlek är omkring 1,0.

![](images/entries/4ec86080ff150743f1bdc88d3ac7881a6cd405de.webp)
## Analysverktyg
### Funktion: Förbättrad mätdialogruta
Mätverktyget har förbättrats så att du nu kan välja vilka enheter som ska användas i mätdialogrutan. En ny informationsdel visar också vilka inställningar som används vid mätberäkningarna.

![](images/entries/67a001d3d800feec8805de698ed364e91d00daab.webp)
## Bläddrare
### Snabbare webbläsare
Objekten i QGIS bläddrare expanderas nu i egna trådar, vilket förkortar inläsningstiden och gör bläddraren mer responsiv. Det går också mycket snabbare att navigera bland PostGIS-källor. Den animerade bilden till höger, som du kan klicka på för att se animationen, visar hur två långsamma WMS-servrar läses in parallellt. Bläddrarens tillstånd, inklusive vilka grenar som är expanderade, återställs vid start.

**Funktionen utvecklades av:** Radim Blazek

![](images/entries/c8df646572084b8f12027fd54c1210f14c80c8e1.gif)
## Dataleverantörer
### Funktion: Stöd för kontextberoende WMS-teckenförklaringar
Om din WMS-server stöder sammanhangsberoende teckenförklaringar kan du nu använda dem i QGIS. De hämtas med GetLegendGraphic-begäranden som bara returnerar den del av teckenförklaringen som är relevant för den aktuella kartvyn. Poster för sådant som inte syns på kartan tas alltså inte med.

**Funktionen finansierades av:** [Regione Toscana](http://www.regione.toscana.it/)

**Funktionen utvecklades av:** [Faunalia](http://www.faunalia.eu/)

![](images/entries/e516a25492b547113c487d00475cfe07bc7b131e.webp)
## Datahantering
### Funktion: Eget prefix för kopplingar
Du kan nu ange ett eget prefix i kopplingshanteraren i dialogrutan för lageregenskaper. När du använder ett prefix visar attributtabellen de kopplade attributens namn med det valda prefixet.

![](images/entries/372e6561a4db3ed3ca3d418c946f81bce0d0d134.webp)
### Funktion: Stöd för att skapa tillfälliga minneslager
Den här utgåvan har fått stöd för att skapa tillfälliga arbetslager direkt i QGIS. Du kan skapa dem via menyalternativet `Lager --> Skapa lager --> Nytt tillfälligt arbetslager`.

![](images/entries/bddbbd6cb55e9a19441ea564275dd480661e61de.webp)
### Funktion: Stöd för beräkningar på markerade rader
I attributtabellen kan du nu göra beräkningar enbart på markerade rader med den nya knappen i fältkalkylatorns verktygsfält.

![](images/entries/1b7ead001901ed4242d26556abac055834e367b2.webp)
## Digitalisering
### Funktion: Avancerade digitaliseringsverktyg
Har du önskat att du kunde digitalisera linjer exakt parallellt eller i rät vinkel, låsa dem till bestämda vinklar och så vidare i QGIS? Nu går det! De avancerade digitaliseringsverktygen är en portering av insticksmodulen CADinput och lägger till en ny panel i QGIS. Panelen aktiveras när du skapar nya geometrier eller delar av geometrier.

![](images/entries/50f726e5899eb72dcec76e4bed1936bcf957e75f.webp)
### Funktion: Förbättrat förenklingsverktyg
Förenklingsverktyget har gjorts om och har nu stöd för följande
- Omprojektion i realtid
- Du kan ange en exakt tolerans i stället för en svårtolkad relativ storlek
- Toleransen kan anges i kartans enheter, lagrets enheter eller bildpunkter
- Toleransinställningarna sparas
- Förenkla flera objekt samtidigt genom att dra en rektangel i stället för att klicka
- Stöd för objekt med flera delar
- Statistik över minskningen av antalet brytpunkter

**Funktionen finansierades av:** [Tracks for Africa](http://tracks4africa.com/)

**Funktionen utvecklades av:** [Lutra Consulting](http://www.lutraconsulting.co.uk/) i samarbete med [Kartoza](http://kartoza.com/)

![](images/entries/20b7f96ffc7d37b8c2ae09189d7957a929a716e5.webp)
### Funktion: Förbättrad fästning
Det finns ett nytt snäppläge: **Snäpp till alla lager**. Det gör det snabbt att aktivera snäppning mellan alla lager. QGIS underliggande snäppningsarkitektur har också gjorts om, vilket gör snäppningen mycket snabbare i stora projekt och förbättrar precisionen. Det är också tydligare om toleranser anges i kart- eller lagerenheter, så att en avsedd tolerans på 1 meter inte omärkligt blir 1 grad.

**Funktionen finansierades av:** [Ville de Vevey, SITNyon](http://www.vevey.ch/) och [QGIS Usergroup Switzerland](http://www.qgis.ch/)

**Funktionen utvecklades av:** [Lutra Consulting](http://www.lutraconsulting.co.uk/)

![](images/entries/8454af2743154585eb82325ab2694e50e7d9efcd.webp)
## Lagerlegend
### Funktion: Visa den regelbaserade renderarens teckenförklaring som ett träd
Avancerade användare av den regelbaserade renderaren i QGIS kan nu se reglerna som ett träd i teckenförklaringen. Varje nod i **trädet** kan dessutom **aktiveras och inaktiveras** individuellt. Det ger stor frihet att välja vilka dellager som renderas på kartan.

**Funktionen finansierades av:** [SIGE](http://www.sige.ch/)

**Funktionen utvecklades av:** [Lutra Consulting](http://www.lutraconsulting.co.uk/) i samarbete med [Kartoza](http://kartoza.com/)

![](images/entries/0d39448aa0893d7a71c5241aa2181750535e62c3.webp)
## Kartkomposition
### Funktion: Förbättrat gränssnitt i layouten
- Menyn Visa har fått ett alternativ för att **dölja begränsningsrutor**. Du kan dölja rutorna för markerade element i en layout och arbeta med elementen samtidigt som du ser exakt hur de ser ut vid export, utan stora rutor som skymmer.
- **Helskärmsläge för layouten**
- Du kan **visa och dölja paneler** i kartutläggaren via menyn `Visa`, med kortkommandot `F10` eller genom att trycka på `Tab` när kartutläggarens arbetsyta är markerad. Det ger mer utrymme när du planerar en kartlayout.

![](images/entries/10677c6e1612a4392e8bca0a9cbe31126426becf.webp)
### Funktion: Förbättrade rutnät
I layouten kan du nu styra visningen av ramar och annotationer mer detaljerat. För roterade kartor och omprojicerade rutnät ritade layouten tidigare ut alla koordinater på varje kartsida. Det gjorde att latitud- och y-koordinater blandades med longitud- och x-koordinater på samma sida. Nu kan du för varje sida av kartramen välja alla koordinater, endast latitud eller endast longitud. Liknande alternativ har lagts till för hur ramen till ett kartrutnät delas upp.

Ny vertikal, nedåtgående riktning för annotationer. Kartans rutnätsannotationer kan nu visas med nedåtgående vertikal text. Tidigare stöddes bara uppåtgående vertikal text.

![](images/entries/288d533cbed1f6beeef17004897060c8639bbbb4.webp)
### Funktion: Marginaler för etikettobjekt
- Du kan nu styra både horisontella och vertikala **marginaler för etikettobjekt**. Tidigare gällde en enda marginalinställning i båda riktningarna. Nu kan du ange olika horisontella och vertikala marginaler.
- Du kan nu ange negativa marginaler för etikettelement, vilket **låter texten ritas något utanför elementets gränser**. Det är användbart när du vill justera etikettelement mot andra element och få en optiskt jämn marginal för texten.

![](images/entries/7f4905d74ca140ed369bea8866357b9d952ee212.webp)
## Insticksmoduler
### Funktion: Förbättrad Python-konsol
Du kan nu dra och släppa Python-skript i QGIS-fönstret för att köra dem automatiskt. Vi har också lagt till en ikon i insticksmodulernas verktygsfält och kortkommandot `Ctrl-Alt-P` för snabb åtkomst till Python-konsolen.

![](images/entries/03be8f30ce341816bd3bcd1a58f3b913ddcea07c.webp)
## Bearbetning
### Funktion: Ny parametertyp för geometriska predikat
Med den nya parametertypen, som används i algoritmerna **Välj efter plats, Extrahera efter plats** och **Koppla attribut efter plats**, kan användaren välja exakt vilken rumslig operator som ska användas.

**Funktionen finansierades av:** [French Ministry of Ecology, Sustainable Development and Energy](http://www.developpement-durable.gouv.fr/)

**Funktionen utvecklades av:** [Camptocamp](http://www.camptocamp.com)

![](images/entries/cd198b98cf28e611f5c2e3be93bc5ec90dd0a5b4.webp)
### Funktion: Nya algoritmer
Ett antal nya algoritmer har lagts till i bearbetningsramverket:
- Algoritmen **Regelbundna punkter** (hanterar #5953)
- Algoritmen **Symmetrisk differens** (hanterar #5953)
- Algoritmen **Dela vektorlager** (hanterar #5953)
- Algoritmen **Vektorrutnät** (hanterar #5953)
- Algoritm för att beräkna **hypsometriska kurvor**
- **Dela linjer med linjer**
- Attributalgoritmen **Omstrukturera fält**

![](images/entries/b2403fae20cd24cfb1883d24e97de6fc51e40c88.webp)
## Programmerbarhet
### Funktion: Kommentarer i uttryck
Du kan nu lägga till kommentarer i uttryck med SQL-prefixet `--`.

![](images/entries/e1579eec6d8ab74330fb2f784c68ed16c83bb79d.webp)
### Funktion: Redigerare för egna uttrycksfunktioner
Du kan nu definiera egna uttrycksfunktioner i uttryckskomponenten. Läs mer i [det här blogginlägget](http://nathanw.net/2015/01/19/function-editor-for-qgis-expressions/).

![](images/entries/503dd9dadec4fb85ee5ab6335e4f03979a8e7d77.webp)
### Funktion: Stöd för Qt5
QGIS kan nu byggas med Qt5-biblioteken. Observera att de flesta binärfiler fortfarande använder Qt4 som standard.

![](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
### Funktion: Massinläsning av rumsliga index
I API:et har vi lagt till stöd för massinläsning av rumsliga index. Det är ett mycket snabbare sätt att initiera ett rumsligt index. Från Python är det så enkelt som att skriva

`index = QgsSpatialIndex( layer.getFeatures() )`

I ett enkelt test med 50 000 punkter i ett minneslager:

**massinläsning ~ 100 ms**

inmatning av objekt ~ 600 ms

Indexträdet bör också i teorin få en bättre struktur, vilket kan ge snabbare uppslag.

![](images/entries/80cea18c68b7885cb71c1682ca3777caa048ff9e.webp)
### Funktion: Kör bara den markerade delen av en SQL-fråga
I DB Managers SQL-redigerare kan du nu markera en del av SQL-frågan. När du trycker på `F5` eller klickar på knappen `Kör` körs bara den delen

![](images/entries/0d1343e84aa0946becab1e37880a58ceeffbd491.webp)
## QGIS Server
### Funktion: Python-insticksprogram på servern
Stödet för insticksmoduler i Python i QGIS Server gör att du kan använda Python på serversidan och utveckla och driftsätta nya funktioner snabbt och effektivt.

**Funktionen utvecklades av:** [Alessandro Pasotti (ItOpen)](http://www.itopen.it/)
### Funktion: Stöd för lagerstilar
- QGIS Server stöder nu fördefinierade lagerstilar i GetMap-begäranden
- QGIS Server stöder nu flera stilar i GetStyles-begäran (se avsnittet om symbolik nedan)

### Funktion: Lägg till metoden DescribeLayer i WMS
**Styled Layer Descriptor-profilen för Web Map Service: DescribeLayer**

<http://www.opengeospatial.org/standards/sld>

För att definiera en egen stil behövs information om objekten som ska symboliseras, eller åtminstone deras objekttyp eller täckningstyp. Eftersom egna stilar kan tillämpas på ett namngivet lager behövs en mekanism som låter klienten hämta information om objekt- eller täckningstypen för lagret. Detta är ytterligare ett exempel på hur WMS-begreppen lager och stilar knyts samman med WFS/WCS-begrepp som objekttyp och täckningslager. För detta kan en WMS valfritt stödja begäran **DescribeLayer**.

Metoden DescribeLayer ansågs vara ett bättre tillvägagångssätt än att belasta WMS-dokumentet med tjänstens egenskaper ytterligare.

För varje namngivet lager bör beskrivningen ange om det bygger på objektdata och i så fall vilken WFS/WCS som används (med ett URL-prefix) samt objekt- eller täckningstyperna. Ett namngivet lager behöver dock inte kunna beskrivas på detta sätt.
## Symbolik
### Funktion: Fyllning med rasterbild
Den här nya symbolskiktstypen låter dig fylla polygoner med en rasterbild som upprepas i plattor.

Alternativen omfattar filnamn (datadefinierat), opacitet, bildstorlek (i bildpunkter, mm eller kartans enheter), koordinatläge (objekt eller vy) och rotation.

![](images/entries/3c372b247f1f5583768532c2be96f169dcff1e8f.webp)
### Funktion: Dynamisk värmekarterenderare
Den nya värmekarterenderaren för vektorlager skapar dynamiska värmekartor för punktlager i realtid.

Du kan ange värmekartans radie i bildpunkter, mm eller kartans enheter, välja färgtoning, vikta punkter efter ett fält och använda ett reglage för avvägningen mellan renderingshastighet och kvalitet.

![](images/entries/a13862e4cf8707ec70ddb37a8e3e824db6af883d.webp)
### Funktion: Flera stilar per lager
Det går nu att ange flera stilar för ett lager och enkelt växla mellan dem. Funktionen finns i teckenförklaringens snabbmeny under `Stilar`, där du kan lägga till och ta bort stilar och snabbt växla mellan dem. Lageruppsättningar kommer ihåg stilar, och olika stilar kan också tillämpas på enskilda kartelement i kartutläggaren. Stilarna är även tillgängliga när projektet tillhandahålls via QGIS Server som ett WMS-lager. Läs mer i det här [blogginlägget](http://www.lutraconsulting.co.uk/blog/2015/02/19/towering-qgis-release/).

**Funktionen finansierades av:** [Regione Toscana](http://www.regione.toscana.it/)

**Funktionen utvecklades av:** [Gis3W](http://www.gis3w.it/), [Lutra Consulting](http://www.lutraconsulting.co.uk/)

![](images/entries/e6d0058bbae51c52fb9fffc79d4cc459fbaf853b.webp)
### Funktion: Fler datadefinierade symbolikinställningar
Gränssnittet för datadefinierade symbolikinställningar har förbättrats. Alternativet för datadefiniering finns nu intill varje egenskap som kan datadefinieras, på samma sätt som för exempelvis etikettegenskaperna. Många nya egenskaper kan också datadefinieras. Det är nu lättare att direkt se om en datadefinierad åsidosättning finns och att komma åt inställningarna.

![](images/entries/1af9b133ea80a4469e9be81107449b0e22df442b.webp)
### Funktion: DXF-export – förbättrad export av markörsymboler
Exporten till DXF har förbättrats så att de exporterade markörsymbolerna bättre återger den ursprungliga symboliken i QGIS.
### Funktion: Kartrotation i kartvyn och förbättrad rotation i kartutläggaren
Den här utgåvan innehåller inledande stöd för rotation av kartytan. Du kan rotera den med den nya rotationskontrollen i statusfältet. Stödet har också utökats i kartlayouten så att etiketter, symbolik med mera hanteras korrekt.

**Funktionen finansierades av:** [Japan Space Imaging Corporation (JSI)](http://www.spaceimaging.co.jp/)

**Funktionen utvecklades av:** [Faunalia](http://www.faunalia.eu/)

![](images/entries/b655549a3336c2fb16eef87f6f30fe50f5abe9f9.webp)
## Användargränssnitt
### Funktion: Förbättrat och enhetligt projektionsval
Alla dialogrutor använder nu en enhetlig kontroll för projektionsval, så att du snabbt kan välja bland senast använda projektioner och standardprojektioner i projektet eller QGIS.

![](images/entries/7a9b103d6b537f8fd6d2c53b81dc4f9a2e3f736c.webp)

.

{{<content-end >}}
