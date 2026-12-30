---
HasBanner: false
draft: false
releaseDate: '2015-10-23'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.12
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.12{#changelog212 }
![bild1](images/projects/3648539707d0789903fdfedac3705584f12fa6ac.png)

Utgivningsdatum: 2015-10-23

Det här är ändringsloggen för nästa QGIS-utgåva, version 2.12.0 ”Lyon”, efter staden som stod värd för utvecklarmötet i april 2012.

**Nya funktioner i QGIS 2.12 ”Lyon”**

Detta är nästa utgåva i serien med utgåvor var fjärde månad. Den ger dig tillgång till de nya funktioner vi arbetat med och ligger i framkant av QGIS-utvecklingen.

QGIS ”Lyon” är fullspäckat med fina nya funktioner. Särskilt märks stödet för regelbaserad etikettering och stilformatering av attributtabeller, en avancerad geometrikontroll, stöd för att digitalisera kurvbaserade geometrier och bättre hantering av autentisering. QGIS 2.12 innehåller också många felrättningar och åtgärdade minnesläckor. Funktionerna i QGIS 2.12 kommer att ingå i nästa LTR-version, som planeras till 2016. Denna utgåva ger dig därför ett utmärkt tillfälle att testa de nya funktionerna i nästa långtidsversion.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org). Om du arbetar i en produktionsmiljö där du vill införa nya funktioner mer försiktigt för användarna erbjuder vi också en långtidsversion (LTR) av QGIS. Den aktuella LTR-versionen är 2.8.3 och finns på [download.qgis.org](http://download.qgis.org).

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ned tid och arbete, eller finansierar andras arbete.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Till sist vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
- **Guldsponsor:** [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- Silversponsor: [AGH University of Science and Technology, Kraków, Polen](http://www.agh.edu.pl/en)
- Silversponsor: [Förbundslandet Vorarlberg, Österrike](http://www.vorarlberg.at/)
- Silversponsor: [Office of Public Works, Irland](http://www.opw.ie/)
- Silversponsor: [Sourcepole AG, Schweiz](http://www.sourcepole.com/)
- Bronssponsor: [Lutra Consulting, Storbritannien](http://www.lutraconsulting.co.uk/)
- Bronssponsor: [WhereGroup GmbH & Co. KG, Tyskland](http://wheregroup.com/)
- Bronssponsor: [Nicholas Pearson Associates, Storbritannien](http://www.npaconsult.co.uk/)
- Bronssponsor: [QGIS Poland, Polen](http://qgis-polska.org/)
- Bronssponsor: [www.terrelogiche.com, Italien](http://www.terrelogiche.com/)
- Bronssponsor: [GeoSynergy, Australien](http://www.geosynergy.com.au/)
- Bronssponsor: [Gaia3D, Sydkorea](http://www.gaia3d.com/)
- Bronssponsor: [Royal Borough of Windsor and Maidenhead, Storbritannien](http://www.rbwm.gov.uk/)
- Bronssponsor: [Chartwell Consultants Ltd, Kanada](http://www.chartwell-consultants.com/)
- Bronssponsor: [Trage Wegen vzw, Belgien](http://www.tragewegen.be/)
- Bronssponsor: [GFI - Gesellschaft fr Informations technologie mbH, Tyskland](http://www.gfi-gis.de/)
- Bronssponsor: [GKG Kassel (Dr.-Ing. Claas Leiner), Tyskland](http://www.gkg-kassel.de/)
- Bronssponsor: [GIS-Support, Polen](http://www.gis-support.com/)
- Bronssponsor: [ADLARES GmbH, Tyskland](http://www.adlares.com/)
- Bronssponsor: [www.molitec.it, Italien](http://www.molitec.it/)
- Bronssponsor: [www.argusoft.de, Tyskland](http://www.argusoft.de)
- Bronssponsor: [Customer Analytics, USA](http://www.customeranalytics.com/)
- Bronssponsor: [Avioportolano Italia, Italien](http://www.avioportolano.it/)
- Bronssponsor: [Faculty of Geology, Geophysics and Environmental Protection, AGH, University of Science and Technology, Polen](http://www.wggios.agh.edu.pl/en)
- Bronssponsor: [Urbsol, Australien](http://www.urbsol.com.au/)
- Bronssponsor: [MappingGIS, Spanien](http://www.mappinggis.com/)
- Bronssponsor: [GIS3W, Italien](http://www.gis3w.it/)

En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell sponsor för projektet kan du läsa mer på [vår sponsorsida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Genom att sponsra QGIS hjälper du oss att finansiera våra utvecklarträffar var sjätte månad, underhålla projektets infrastruktur och bekosta felrättningar.

QGIS är fri programvara och du är inte skyldig att betala något för att använda den. Vi vill uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle blir bättre när människor får verktyg för att fatta geografiskt grundade beslut.

{{<table-of-contents >}}
## Allmänt
### Funktion: Ny välkomstskärm
I stället för en tom, vit kartvy visar QGIS nu en lista över dina senaste projekt med miniatyrbilder, så att du snabbt och enkelt kan återuppta arbetet från förra sessionen.

**Funktionen utvecklades av:** Matthias Kuhn på [OPENGIS.ch](http://www.opengis.ch)

![bild11](images/entries/30f2ab32f4ae0d135a26b6a6ddb6705f0f6dd74a.webp)
### Funktion: Fortlöpande förbättringar av kodkvaliteten
Med biblioteket address sanitizer har hundratals minnesläckor identifierats och rättats. Automatiska kodgenomsökningar med Coverity Scan har regelbundet använts för att hitta möjliga problem, och feltätheten enligt Coverity är nu imponerande låg med bara 0,02 fel per 1 000 kodrader. Biblioteket med automatiserade enhetstester har också vuxit betydligt under arbetet med 2.12, vilket gjort att fler regressioner upptäckts och rättats omedelbart. I 2.12 lade vi också till kontinuerlig testning på OS X, så att varje incheckning testas med enhetstestsviten på både Linux och OS X.

![bild12](images/entries/774d1839283f357009c64811bd000e2f8ad97c7a.webp)
### Funktion: Redigerare för avancerade inställningar
En ny panel i inställningsdialogrutan låter dig redigera alla alternativ som redan definierats i din profil. Den är endast avsedd för vana användare eftersom ändringar utan full förståelse kan leda till oväntat beteende i QGIS.

**Funktionen utvecklades av:** Matthias Kuhn på [OpenGIS](http://www.opengis.ch/)

![bild13](images/entries/6d59988bf11726192579915cff18f2b81e3f9c8f.webp)
### Funktion: Ömsesidigt uteslutande lagergrupper
Med den här funktionen kan du skapa lagergrupper där bara ett lager i gruppen kan visas åt gången. Du kan aktivera funktionen separat för varje grupp via lagerträdets snabbmeny.

**Funktionen utvecklades av:** Martin Dobias på [Lutra Consulting](http://www.lutraconsulting.co.uk/) på underentreprenad åt [Gis3W](http://www.gis3w.it/)

**Funktionen finansierades av:** regionen Toscana (Italien) – SITA (CIG: 63526840AE)

![bild14](images/entries/5c68a4deab4d6058d05d3129fec89c6f9abb8530.webp)
### Funktion: Filtrera fältvärden i uttrycksredigeraren
När du skapar ett uttryck som använder värden från ett fält kan du nu filtrera panelen med förhandsvisade fältvärden.

**Funktionen utvecklades av:** Salvatore Larosa

![bild15](images/entries/5d41174bdf2a059d41824590520857002a70a056.webp)
### Funktion: Stöd för teman i användargränssnittet
QGIS 2.12 stöder nu teman för användargränssnittet som du kan använda för att anpassa bland annat fönsterbakgrunder och knappar. Som standard medföljer två teman, **Default** och **Night mapping**. Det senare är ett mörkt tema som vissa kanske föredrar om ljusa teman anstränger ögonen. Med lite kunskaper i CSS kan du också ganska enkelt skapa egna teman ...

Läs mer om temastödet i [Nathan Woodrows bloggartikel](http://nathanw.net/2015/08/29/ui-theme-support-now-core-in-qgis/).

**Funktionen utvecklades av:** [Nathan Woodrow](http://nathanw.net/)

![bild16](images/entries/2ec302b12a3b0db8e7a66465afccb227bc543a3e.webp)
### Funktion: Nya uttrycksfunktioner i 2.12
En uppsättning funktioner för ”ungefärlig matchning” har lagts till. Här finns funktioner för att hitta likheter mellan två strängar och för att matcha strängar efter uttal. De gör det möjligt att filtrera poster som ”nästan matchar” en angiven sträng.

Fler geometribaserade funktioner har lagts till, bland annat:
- `num_points(geom)` beräknar antalet noder i en geometri
- `area(geom)`, `length(geom)` och `perimeter(geom)` för att beräkna area, längd och omkrets för valfritt geometriobjekt. Tidigare kunde bara arean, längden och omkretsen för det aktuella objektets geometri beräknas.
- `start_point(geom)`, `end_point(geom)`, `point_n(geom, n)` hämtar den första, sista respektive angivna punkten från en geometri
- `make_point(x,y)` skapar en punktgeometri manuellt
- Funktionerna `x(geom)` och `y(geom)` returnerar x- och y-koordinaterna för punktgeometrier eller koordinaterna för centroiden för andra geometrier

En ny funktion, `project_color`, har lagts till. Den hämtar en färg från projektets färgschema med hjälp av namnet. Det gör att du kan skapa ”länkade färger” där färgen för symbol- eller etikettkomponenter binds till en färg i projektets färgschema. När du uppdaterar färgen i schemat uppdateras alla länkade färger automatiskt så att de stämmer överens!

Dessutom har några användbara uttryck porterats från insticksmodulen expressions+, bland annat:
- `color_part`: hämtar en viss färgkomponent, till exempel rödkanal, nyans eller alfa, från en färg
- `set_color_part`: låter dig ändra en viss färgkomponent, till exempel alfavärdet (opaciteten)
- `day_of_week`: returnerar veckodagen som ett tal från ett datum

Dessutom har kontexthjälpen för uttrycksfunktioner förbättrats för att bli lättare att läsa.

![bild17](images/entries/b56f529af78b2d970f057c2c25ba89b87a85ce85.webp)
### Funktion: Variabler i uttryck
Du kan nu definiera egna variabler för uttryck. Variabler kan definieras globalt för programmet, för projekt, lager och kartkomponeringar. Precis som i CSS kan variabler åsidosättas. En variabel på projektnivå åsidosätter exempelvis en variabel på programnivå. Du kan använda variablerna för att bygga textsträngar eller andra egna uttryck. Skapa exempelvis en etikett med följande innehåll i kartkomponeringen:

`Den här kartan skapades med QGIS [% @qgis_version %].` `Projektfilen för den här kartan är: [% @project_path %]`

Återges etiketten så här:

`Den här kartan skapades med QGIS 2.12.` `Projektfilen för den här kartan är: /gis/qgis-user-conference-2015.qgs`

Du kan hantera globala variabler via menyn `Inställningar -> Alternativ` och projektvariabler via `Projektegenskaper`, där du också kan lägga till egna variabler.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild18](images/entries/19aca1d680543a4013c53ba80406bdd5ebff88c5.webp)
## Analysverktyg
### Funktion: Antal hörn som härlett attribut i identifieringsverktyget
När du använder identifieringsverktyget på ett linjeobjekt visas nu antalet hörn i objektet som ett extra härlett attribut.
### Funktion: Verktyg för rasterjustering
Det nya verktyget i biblioteket qgis_analysis kan ta emot flera raster som indata och:
- omprojicera till samma referenskoordinatsystem
- sampla om till samma cellstorlek och förskjutning i rutnätet
- klippa till ett intresseområde
- skala om värden vid behov

**Funktionen utvecklades av:** Martin Dobias på [Lutra Consulting](http://www.lutraconsulting.co.uk/) på underentreprenad åt [Kartoza](http://kartoza.com/)

**Funktionen finansierades av:** [DFAT](http://dfat.gov.au) för [InaSAFE-projektet](http://inasafe.org/)

![bild2](images/entries/c613bb210ba0e85eb3b479ab79cd895827c22602.webp)
### Funktion: Insticksmodulerna Geometry Checker och Geometry Snapper
Två nya insticksmoduler finns för att validera och rätta geometrier. Du måste aktivera dem manuellt i hanteraren för insticksmoduler. **Geometry Checker** (till höger på bilden) kontrollerar och korrigerar dina vektordata för flera typer av systematiska fel och försöker lösa dem åt dig. När ett fel har rättats uppdateras fellistan automatiskt. Om rättningen också löser andra fel tas samtliga bort från listan.

Med verktyget **Geometry Snapper** kan du anpassa kanter och hörn i ett vektorlager till kanter och hörn i ett annat lager med en användardefinierad tolerans.

**Funktionen utvecklades av:** Sandro Mani på [Sourcepole AG](http://www.sourcepole.ch/)

**Funktionen finansierades av:** [Kanton Solothurn](http://www.sogis.so.ch/)

![bild3](images/entries/319136e65a51c7a8d76adac7aef89806db170c2e.webp)
## Program- och projektalternativ
### Funktion: Krypterad lösenordshantering
QGIS 2.12 introducerar ett nytt autentiseringssystem (se [PR 2330, QEP 14](https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/qep-14-authentication-system.rst)). Det omfattar följande:
- Autentiseringskonfigurationer krypterade med ett huvudlösenord och lagrade i en SQLite-databas
- En arkitektur för insticksmoduler med autentiseringsmetoder (som för dataleverantörer)
- Insticksmodul för grundläggande autentisering
- Insticksmodulen för grundläggande autentisering är integrerad med PostGIS- och OWS-anslutningar
- Direkt i den nuvarande konfigurationen av användarnamn och lösenord (fungerar fortfarande fullt ut)
- Konfigurationer för SSL-serveranslutningar (spara undantag eller egna konfigurationer för SSL-anslutningsfel)

PKI-relaterad autentisering:
- Importera ytterligare certifikatutfärdare, mellanliggande certifikatutfärdare och paket med personliga identiteter
- Hantera certifikatkomponenter som i Firefox
- Insticksmoduler för autentisering med PEM- och PKCS#12-paket på disken och med lagrade personliga identiteter
- Integrerat med anslutningar till OWS-datakällor (PostGIS och andra databaser kräver lite mer arbete)

För delade projekt, även med nätverksenheter, kan du ändra id:t för autentiseringskonfigurationen (authcfg) till ett värde som delas mellan användarna.

Eftersom authcfg-ID:t finns i projektfilen behöver varje användare bara skapa en autentiseringskonfiguration med sina egna inloggningsuppgifter för resursen och sedan ändra dess ID till samma ID som i projektfilen, antingen när konfigurationen skapas eller senare. När resursen läses in hämtar varje användares QGIS då samma konfiguration med användarens egna uppgifter för den aktuella autentiseringsmetoden.

I dialogrutan Handle Bad Layers kan användare lägga till, redigera och ta bort autentiseringskonfigurationer och få datakällans URI uppdaterad därefter. För ett delat projekt kan användaren alltså genast lägga till en lämplig konfiguration när projektet läses in och se exakt vilket gemensamt authcfg-id som ska användas.

För närvarande kan huvudlösenordet anges automatiskt vid start via Python eller en egen insticksmodul i C++ med anropet `QgsAuthManager::instance()->setMasterPassword( "mypassword", true )`. Du kan också använda miljövariabeln QGIS_AUTH_PASSWORD_FILE för att ange sökvägen till en fil med huvudlösenordet.

**Obs:** För Server kan du också använda QGIS_AUTH_DB_DIR_PATH för att ange sökvägen till en katalog med qgis-auth.db och QGIS_AUTH_PASSWORD_FILE för att ange sökvägen till en fil med huvudlösenordet på servern.

Dokumentation med PKI-exempel: <https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/extras/auth-system/pkiuser.rst>

**Funktionen utvecklades av:** Larry Shaffer

**Funktionen finansierades av:** [Boundless Spatial, Inc.](http://boundlessgeo.com/)

![bild4](images/entries/d6c9305a8dcaea3a5a6c039dec40d50e0caf23ff.webp)
## Bläddrare
### Funktion: Förbättrade PostGIS-anslutningar i webbläsaren
QGIS webbläsare stöder nu fler funktioner för PostGIS-anslutningar, bland annat möjligheten att **skapa, byta namn på och ta bort scheman**, **byta namn på och tömma lager** samt **kopiera tabeller mellan scheman**.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

**Tabellkopiering av:** Jürgen Fischer på [norBIT GmbH](http://www.norbit.de/)

![bild5](images/entries/00820dbcf67c97b61154e7e1f41af0397009b548.webp)
## Dataleverantörer
### Funktion: Förbättringar av PostGIS-leverantören
Följande förbättringar har gjorts i PostGIS-datakällestödet:
- bättre prestanda för regelbaserad rendering av PostGIS-lager
- stöd har lagts till för sammansatta nycklar i vyer

**Stödet för sammansatta nycklar utvecklades av:** Jürgen Fischer på [norBIT GmbH](http://www.norbit.de/)

![bild6](images/entries/bc56564581d97034137956cd27e945b3d3ceb3df.webp)
## Datahantering
### Funktion: Förbättringar av DB Manager
Verktyget DB Manager har fått flera förbättringar:
- I DB Manager kan du nu exportera dina data till alla dataformat som stöds av OGR. I föregående version var endast Shapefile tillgängligt.
- Oracle Spatial stöds nu i DB Manager
- När du importerar data till en tabell kan du använda det nya alternativet **importera endast markerade objekt** för att begränsa vad som importeras.
- Nya frågefönster skapas nu som flikar för att minska antalet dialogrutor

![bild7](images/entries/daa22cc4517b58f2457d78781d4dbab12663ce9d.webp)
### Funktion: Villkorsstyrd formatering av celler i attributtabeller
Det här är en stor förbättring av hur QGIS återger attributtabeller. Du kan nu formatera tabellceller enligt regler. Du kan till exempel färga alla celler med ett invånarantal under 50 000 röda. Alternativet aktiveras med en ny ikon i tabellens verktygsfält högst upp till höger i attributtabellens fönster. Läs mer om funktionen i [Nathan Woodrows bloggartikel](http://nathanw.net/2015/08/20/mixing-a-bit-of-excel-into-qgis-conditional-formatted-table-cells/).

**Funktionen utvecklades av:** [Nathan Woodrow](http://nathanw.net/)

![bild8](images/entries/ae9afefda043d31ef7718528d506d98e90e7a1f7.webp)
### Funktion: Stöd för relativa sökvägar i gränssnittselement
För följande typer av redigeringskomponenter:
- Filnamn
- Foto
- Webbvy

Om sökvägen du väljer i filbläddraren finns i samma katalog som .qgs-projektfilen eller i en underkatalog omvandlas den till en relativ sökväg. Det gör ett QGIS-projekt med bifogad multimedieinformation lättare att flytta.

**Funktionen utvecklades av:** Matthias Kuhn på [OpenGIS](http://www.opengis.ch/)

**Funktionen finansierades av:** [Alta ehf](http://www.alta.is/)

![bild9](images/entries/fcf703990b5cb743ffa5cc7778cb151022ff2d20.webp)
## Digitalisering
### Funktion: Förbättrad digitalisering
I QGIS 2.10 nämnde vi den nya geometriarkitekturen i QGIS, men digitaliseringsverktygen hade ännu inte stöd för alla funktioner. I QGIS 2.12 finns nu redigeringsstöd för **att skapa kurvor eller cirkelbågssträngar**. Du behöver fortfarande en dataleverantör med stöd för kurvor, till exempel PostGIS, GML eller WFS. Följande förbättringar av digitaliseringsverktygen infördes också i QGIS 2.12:
- verktyg för att lägga till cirkelbågar med två punkter och radie
- verktyg för att lägga till cirkelbågar med startpunkt, kurvpunkt och slutpunkt
- låt Esc avbryta ritning av nya objekt
- visa en nodtabell vid redigering med nodverktyget, så att du kan ange exakta x- och y-koordinater samt z- och m-värden för noderna beroende på lagertyp

Dessutom har fler verktyg för geometriredigering och ändring uppdaterats så att de fungerar korrekt med lager som innehåller z- eller m-dimensioner.

**Funktionen utvecklades av:** Marco Hugentobler på [Sourcepole AG](http://www.sourcepole.ch/)

**Funktionen finansierades av:** [Kanton Solothurn](http://www.sogis.so.ch/)

![bild10](images/entries/215ead2dd5e43e394d47169a7fd82aa5cc08b6b6.webp)
## Etikettering
### Funktion: Datadefinierad kvadrant i läget ”Around Point”
Nu går det att ange en datadefinierad kvadrant när en punktetikett placeras i läget Around Point. Du kan då manuellt åsidosätta kvadrantplaceringen för en viss etikett medan övriga etiketter placeras automatiskt.

Läs mer i [den här artikeln](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild19](images/entries/27a58b65cf449505c92cc6c8470a93d1f09893a1.webp)
### Funktion: Rita bara etiketter som ryms inuti polygoner
Ett alternativ har lagts till för polygonlager som bara ritar etiketter som ryms helt inom polygonobjekten.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild20](images/entries/5c8461abe3aa5483c3243c0f145940b0d5fd1310.webp)
### Funktion: Styr prioriteten för hinder vid etikettering
I 2.12 kan du ange prioritet för hinder vid etikettering. Det gör att du kan styra vilka lagers objekt etiketterna helst får överlappa. Prioriteten kan också styras av data så att vissa objekt oftare täcks än andra. Med datadefinierade uttryck eller fält kan du även styra om ett visst objekt i lagret ska fungera som hinder för etiketter.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild21](images/entries/f07a082bd4e62f059788c18a9de353107b8bdc44.webp)
### Funktion: Nya alternativ för hur polygonlager fungerar som hinder
Nya alternativ styr hur etiketter placeras för att undvika att överlappa objekt i polygonlager. Du kan undvika att placera etiketter över polygonernas inre eller över deras gränser. Det senare är användbart för regionala gränslager där objekten täcker ett helt område. Då är det omöjligt att placera etiketterna utanför objekten, och det ser mycket bättre ut om de i stället undviker gränserna mellan dem. Det ger en bättre kartografisk placering av etiketterna i sådana fall.

Läs mer i [den här artikeln](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild22](images/entries/e37943c654080e33219acb5e519970cf748c87bf.webp)
### Funktion: Datadefinierad prioritet för etiketter
Den här efterfrågade funktionen låter dig ange prioriteten för enskilda etiketter. I tidigare utgåvor kunde du ange prioritet för ett helt lager men inte för objekt inom lagret. Nu kan du använda ett datadefinierat uttryck eller fält för att prioritera etiketter för vissa objekt!

Läs mer i [den här artikeln](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/)

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild23](images/entries/bd185cde38420f50fb540d742d178768d28ac577.webp)
### Funktion: Alternativ för lager som enbart fungerar som hinder
Du kan ange att ett lager enbart ska fungera som hinder för andra lagers etiketter utan att rita några egna. Ett lager utan etiketter kan då hindra andra lagers etiketter från att placeras över dess objekt. Det förbättrar den automatiska placeringen genom att minska överlappningen mellan etiketter och objekt från andra lager.

På skärmbilden ser du att alternativet ”Discourage other labels from covering features in this layer” är aktiverat för Streets. De röda etiketterna från polygongeometrier placeras därför så att de undviker gatans mittlinje. Du måste aktivera ”Horizontal” eller ”Free” för polygonlagret för att få rätt resultat.

Du kan också både förse ett lager med etiketter och låta det fungera som hinder genom att markera ”Discourage labels from covering features” på fliken ”rendering” i etikettinställningarna.

Läs mer i [den här artikeln](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild24](images/entries/de1eae1359ce92045d51c6fa9bc3f014a3f3ae67.webp)
### Funktion: Regelbaserad etikettering
Etiketter på objekt kan nu formateras med regler för att ge ännu bättre kontroll över placering och stil. Precis som vid regelbaserad kartografisk rendering kan etikettregler nästlas för att ge mycket flexibla stilalternativ. Du kan exempelvis rendera etiketter olika beroende på storleken på objektet som de ska visas i, som i skärmbilden.

Läs mer i det här [blogginlägget](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/)

**Funktionen utvecklades av:** Martin Dobias på [Lutra Consulting](http://www.lutraconsulting.co.uk/) på underentreprenad åt [Gis3W](http://www.gis3w.it/)

**Funktionen finansierades av:** regionen Toscana (Italien) – SITA (CIG: 63526840AE)

![bild25](images/entries/8846f57f0395e7f6b2543a92a5c55b67e8b19923.webp)
## Kartkomposition
### Funktion: Förbättrad atlasnavigering
Du kan nu ange ett fält eller uttryck som ”sidnamn” för atlaslayouter. En kombinationsruta för sidnummer har lagts till i atlasverktygsfältet och visar både tillgängliga sidnummer och namn. Därmed kan du gå direkt till en viss sida i atlasen.

Sidnamnet kan också användas i uttryck för symbolik och etikettering för att möjliggöra avancerad stil i atlasobjekt utifrån deras sidnamn.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild26](images/entries/bbf6147ef8be9d209fa188d6c524bce9d13d5ba8.webp)
### Funktion: Eget format för rutnätsannoteringar
Rutnätsannoteringar för kartor i kartkomponeringen kan nu formateras med egna format som utvärderas av uttrycksmotorn. Du kan använda det rutnätsnumreringsformat som dina kartor kräver!

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild27](images/entries/a6cd03594ca802015ef4a5bf7806cc1ce291214b.webp)
### Funktion: Flerradstext och automatisk radbrytning i layouternas attributtabeller
Kartkomponeringens attributtabeller har nu fullt stöd för flerradiga strängar. Du kan också styra textens vertikala justering i en cell och välja radbrytning vid vissa tecken eller låta radbrytningen anpassas automatiskt till kolumnbredden. För automatisk radbrytning med automatiska radhöjder anger du en fast kolumnbredd.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

**Funktionen finansierades av:** [Staden Uster](http://gis.uster.ch/)

![bild28](images/entries/db66b56f79949779ea32126bd22f2f1c9d4b55e6.webp)
### Funktion: Avancerad anpassning av cellernas bakgrundsfärg
Ändringen låter dig ange olika färger för alternerande rader och kolumner, första och sista raden eller kolumnen samt rubrikraden i kartkomponeringens attributtabeller.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

**Funktionen finansierades av:** [Ville de Morges](http://www.morges.ch/)

![bild29](images/entries/68266f6b11599dfa226952455ca150448a5d082a.webp)
### Funktion: Anpassa sidan till innehållet och beskär exporter till innehållet
Ett nytt alternativ i kompositionspanelen låter dig ändra en kompositions storlek efter innehållet, med extra marginaler vid behov.

Exporter från layouten kan också beskäras efter innehållet. Om du väljer detta alternativ innehåller bilderna från layoutverktyget bara den del av layouten som har innehåll. Vid behov kan du också lägga till marginaler runt objektens gränser.

Om layouten har en enda sida anpassas resultatet så att allt på layouten kommer med. Om layouten har flera sidor beskärs varje sida så att bara den del som innehåller objekt kommer med.

En ny dialogruta för bildexportalternativ har lagts till för detta. Den innehåller också genvägar för att åsidosätta utskriftsupplösningen eller den exporterade bildens mått.

**Sponsrat av:** [NIWA](https://www.niwa.co.nz/)

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild30](images/entries/38572cf4aa662cc4463c2a29f3d5ca38aa382632.webp)
### Funktion: Tvinga vektorlager att renderas som raster
På fliken för rendering i lageregenskaperna finns nu ett alternativ för att tvinga ett vektorlager att renderas som raster. Mycket detaljerade lager, till exempel polygonlager med väldigt många noder, kan göra exporter från layouten till PDF eller SVG enormt stora eftersom alla noder inkluderas i filen. Det kan också göra den färdiga filen mycket långsam att öppna eller arbeta med i externa program. Nu kan du välja rasterisering för varje lager så att de exporterade filerna slipper innehålla alla lagrens noder. Resultatet blir mindre filer och PDF- och SVG-filer som går snabbare att öppna.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild31](images/entries/0127fe10ecae31dbcd133492c93f33b0d569dcba.webp)
### Funktion: Datadefinierad styrning av kartlager och stilförinställningar
En ny datadefinierad kontroll har lagts till för kartlagren och stilförinställningarna som visas i kartkomponeringen. Det datadefinierade uttrycket för kartlagren ska ge en lista med lagernamn åtskilda av lodräta streck (|), eller så ska uttrycket för stilförinställningen ge namnet på en befintlig förinställning.

Med denna styrning av kartlager kan du skapa ”lagerbaserade” atlaser där kartlagren ändras mellan atlassets sidor, i stället för eller samtidigt som kartans utbredning ändras. Ett exempel är en atlas som går igenom olika administrativa enheter och samtidigt växlar mellan flera historiska kartor eller flygbilder.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

**Funktionen finansierades av:** [Staden Uster](http://gis.uster.ch/)

![bild32](images/entries/a8dc3b35df4020897e39c81bd22a469ab5ea6225.webp)
### Funktion: Dölj sidor från visning och export
Nu kan du dölja sidorna när du redigerar och exporterar layouter. Det är användbart för layouter som inte är avsedda för utskrift och inte begränsas av förinställda sidstorlekar. Du kan dölja sidorna och sedan lägga till och ändra storlek på objekten som du vill utan att sidgränserna stör!

**Sponsrat av:** [NIWA](https://www.niwa.co.nz/)

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)
## Insticksmoduler
### Funktion: Uppdatering av GRASS-insticksmodulen
GRASS-insticksmodulen har uppdaterats med stöd för GRASS 7. Du kan bläddra bland och läsa in GRASS-lager från QGIS webbläsare eller webbläsarpanel. GRASS-vektordata kan redigeras.
- Uppgradering av insticksbiblioteket och byggen för flera versioner
- Integrering av QGIS bläddrare och bläddrarpanel
- Stöd för kartuppsättningar, moduler och skal för dataanalys
- Vektorredigering

För användare av både GRASS 6 och GRASS 7 är integrationen mellan GRASS och QGIS nu betydligt smidigare. Du kan skapa GRASS-lager direkt i QGIS webbläsarpanel, formatera GRASS-vektorlager med QGIS vanliga stilverktyg och använda välbekanta digitaliseringsverktyg i QGIS för att skapa nya vektorgeometrier i en GRASS-kartuppsättning.

Se även [projektets sida för uppgradering av QGIS GRASS-insticksmodul](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/) och [lägesrapporten](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/progress.html)

**Funktionen utvecklades av:** [Radim Blazek](http://www.gissula.eu/)

**Funktionen finansierades genom:** gräsrotsfinansiering, se [projektsidan](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/)

![bild33](images/entries/fb9ac25e9ca6c5e4030167e289435e995f5af8f5.webp)
## Programmerbarhet
### Funktion: Kartverktyg flyttade från app till gui
Ändringen gör att kartverktygen kan återanvändas i PyQGIS-skript och Python-insticksmoduler.

**Funktionen utvecklades av:** Matthias Kuhn på [OpenGIS](http://www.opengis.ch/)

**Funktionen finansierades av:** [SIGE](http://www.sige.ch/)
### Funktion: Redigera lager med `with edit(layer):`
Exempel:

    from qgis.core import edit
    
    with edit(layer):
       f=layer.getFeatures().next()
       f[0]=5
       layer.updateFeature(f)
    
Det här anropar automatiskt commitChanges() när det är klart. Om ett undantag inträffar återställer rollBack() alla ändringar.

**Funktionen utvecklades av:** Matthias Kuhn på [OpenGIS](http://www.opengis.ch/)
### Funktion: Nytt gränssnitt för etikettmotorn (QgsLabelingEngineV2)
Tanken är att göra motorn mer flexibel än implementationen av QgsPalLabeling:
> - separera hanteringen av textetiketter och diagram från själva motorn
> - tillåt flera typer av etiketter per lager
> - stöd för egna etikettleverantörer, t.ex. via insticksmoduler
> - gör etikettmotorn oberoende av kartrenderingsmotorn
> - göra det enklare att testa automatiskt etikettmotorn och dess komponenter

Läs mer i det här [blogginlägget](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/)

**Funktionen utvecklades av:** Martin Dobias på [Lutra Consulting](http://www.lutraconsulting.co.uk/) på underentreprenad åt [Gis3W](http://www.gis3w.it/)

**Funktionen finansierades av:** regionen Toscana (Italien) – SITA (CIG: 63526840AE)
### Funktion: Öppna skript i en extern redigerare
Gläd er, Python-utvecklare! Nu kan du öppna dina skript i en extern redigerare med den nya knappen i konsolen.

**Funktionen utvecklades av:** [Nathan Woodrow](http://nathanw.net/)

![bild34](images/entries/78acf0058f4306bf408a58df3762dff5986633a7.webp)
### Funktion: Nya klasser för PyQGIS-program
Den nya klassen QgsStringUtils låter PyQGIS-skript använda de nya algoritmerna för approximativ matchning i 2.12. De omfattar funktioner för att hitta Levenshtein-avståndet mellan två strängar och beräkna den fonetiska Soundex-representationen av en sträng. Algoritmerna har optimerats kraftigt för prestanda och är redo att användas för matchning av miljontals strängar!

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)
## QGIS Server
### Funktion: Python-gränssnitt för QGIS Server
QGIS Server distribueras nu som ett bibliotek med ett inledande, men växande, gränssnitt och Python-bindningar. Med det nya gränssnittet har vi en uppsättning Python-tester för serverns huvudkomponent och insticksmoduler. Så här enkelt kan du nu anropa servern från Python:

    from qgis.server import QgsServer
    headers, body =  QgsServer().handleRequest(my_query_string)
    
Mer information finns i [den här artikeln](http://www.itopen.it/qgis-server-binding-news/)

**Arbetet utvecklades och finansierades av:** Alessandro Pasotti på [ItOpen](http://www.itopen.it/)
### Funktion: getMap i DXF-format
Det går nu att hämta resultatet av en GetMap-begäran till WMS i DXF-format. Det stöder samma funktioner och alternativ som QGIS för datorer, med samma begränsningar.

| Exempel på webbadress: | `http://yourserver.org/cgi-bin/qgismapserver.fcgi?` | `map=/path/to/your/projectfile.qgs&` | `SERVICE=WMS&` | `VERSION=1.3.0&` | `REQUEST=GetMAP&` | `FORMAT=application/dxf&` | `FORMAT_OPTIONS=SCALE:500;MODE:SYMBOLLAYERSYMBOLOGY&` | `FILE_NAME=youroutputfilename.dxf&` | `CRS=EPSG:EPSG:21781&` | `BBOX=695558.73070825,244430.77224034,697158.88528251,245722.25976142&` | `WIDTH=1042&` | `HEIGHT=841&` | `LAYERS=yourdxfexportlayers`

Se även [QGIS som OGC-dataserver](http://docs.qgis.org/2.18/en/docs/user_manual/working_with_ogc/ogc_server_support.html#dxf-export) för alla tillgängliga alternativ.

I skärmbilden ser du QGIS Web Client till vänster med DXF-exportfunktionen via QGIS Server och samma utbredning i Autodesk TrueView till höger.

**Funktionen utvecklades av:** Marco Hugentobler, [Sourcepole AG](http://www.sourcepole.ch/)

**Funktionen finansierades av:** [Staden Uster](http://gis.uster.ch/)

![bild35](images/entries/beb2e9c00102c67ae703eac097ffba8866379609.webp)
## Symbolik
### Funktion: Exportera miniatyrbilder från stilhanteraren
Stilhanteraren låter dig nu exportera valda stilminiatyrbilder som SVG- eller PNG-bilder.

**Funktionen utvecklades av:** [Nathan Woodrow](http://nathanw.net/)

![bild36](images/entries/8861a040751804f6c2691ee4d93d410efd6d99ac.webp)
### Funktion: Nytt alternativ för att begränsa storleken i mm vid användning av kartenheter
Tidigare kunde du bara begränsa skalintervallet för storlekar angivna i kartenheter. Nu kan du också begränsa motsvarande renderade storlek i millimeter.

![bild37](images/entries/b822235ddb09b4184b926bf2e0acc5c892147d0b.webp)
### Funktion: Förbättringar av renderaren för förskjutning
- Tillåt tolerans i mm/pixlar för renderaren för förskjutning
- Tillåt inställning av färgernas genomskinlighet
- Placeringsläge med koncentriska ringar (ger kompaktare visning än enbart ringar)

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild38](images/entries/33b5f15429279a7ec75dd1f6a2e01b1a7df789ca.webp)
### Funktion: Alla färgramper kan nu redigeras
I QGIS 2.12 har knappar för redigering lagts till bredvid varje val av färgramp. Du kan då enkelt redigera en befintlig färgramp utan att skapa en ny ramp och skriva över den befintliga.

![bild39](images/entries/6ca1426e6e9bfd5500b08fb2185ae50a77258892.webp)
### Funktion: Förbättrad hantering av SVG-markörers konturer
QGIS 2.12 rättar flera problem med konturer i SVG-markörer och SVG-fyllnadssymboler.

Tidigare QGIS-versioner renderade konturerna i betydligt mindre storlek än angivet, och det gick inte att rita SVG-filer med konturstorlekar i kartenheter.

Dessa problem har rättats i QGIS 2.12. Om du tidigare har gjort symbolernas konturer extra stora för att kompensera för felen kan du därför behöva uppdatera projektets symbolik. Bilden visar SVG-markörer i dialogrutorna för symbollager i QGIS 2.12 jämfört med QGIS 2.10.

![bild40](images/entries/a678d22393345b4fcc07b5bd023babe383151b46.webp)
### Funktion: Lägg till pixlar som storleksenhet i alla symbologiinställningar
För alla storleksfält finns nu ett tredje alternativ, ”pixel”, utöver ”mm” och ”kartenheter”. Det gäller symbolstorlekar, linjebredder, strecklängder, förskjutningar med mera. Det kan vara till hjälp när du utformar för skärm i stället för utskrift.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild41](images/entries/cbc683061bcc06764361ab79874f1020ccfe8eb7.webp)

{{<content-end >}}
