---
HasBanner: false
draft: false
releaseDate: '2015-06-26'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.10
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.10{#changelog210 }
Utgivningsdatum: 2015-06-26

Det här är ändringsloggen för nästa QGIS-utgåva, version 2.10.0 ”Pisa”, efter staden som stod värd för utvecklarmötet i mars 2010.

**Senaste utgåvan**

Detta är nästa utgåva i serien med utgåvor var fjärde månad. Den ger dig tidig tillgång till de nya funktioner vi arbetat med och ligger i framkant av QGIS-utvecklingen. Om du arbetar i en produktionsmiljö där du vill införa nya funktioner mer försiktigt för användarna erbjuder vi också en långtidsversion (LTR) av QGIS. Den aktuella LTR-versionen är 2.8.2 och finns på [download.qgis.org](http://download.qgis.org). Långtidsversioner får bakåtporterade felrättningar under ett år och har permanent funktionsstopp. Endast felrättningar och mindre uppdateringar tillkommer. Funktionerna i QGIS 2.10 ”Pisa” kommer att ingå i nästa LTR-version, som planeras till 2016. Denna utgåva ger dig därför ett utmärkt tillfälle att testa de nya funktionerna i nästa långtidsversion.

**Nya funktioner i QGIS 2.10 ”Pisa”**

QGIS 2.10.0 innehåller många fina nya funktioner, justeringar och förbättringar som gör det populäraste fria GIS-programmet för skrivbordet ännu mer mångsidigt och användbart. När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ned tid och arbete, eller finansierar andras arbete.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Till sist vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
- **Guldsponsor:** [Asia Air Survey, Japan,](http://www.asiaairsurvey.com/)
- Silversponsor: [Sourcepole AG, Schweiz](http://www.sourcepole.com/)
- Silversponsor: [Förbundslandet Vorarlberg, Österrike](http://www.vorarlberg.at/)
- Silversponsor: [Office of Public Works, Irland](http://www.opw.ie/)
- Silversponsor: [AGH University of Science and Technology, Kraków, Polen](http://www.agh.edu.pl/en)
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
- Bronssponsor: [GeoSynergy, Australien](http://www.geosynergy.com.au/)
- Bronssponsor: [Gaia3D, Sydkorea](http://www.gaia3d.com/)
- Bronssponsor: [Royal Borough of Windsor and Maidenhead, Storbritannien](http://www.rbwm.gov.uk/)
- Bronssponsor: [Chartwell Consultants Ltd, Kanada](http://www.chartwell-consultants.com/)
- Bronssponsor: [Trage Wegen vzw, Belgien](http://www.tragewegen.be/)
- Bronssponsor: [GIS-Support, Polen](http://www.gis-support.com/)
- Bronssponsor: [GIS3W, Italien](http://www.gis3w.it/)
- Bronssponsor: [GFI - Gesellschaft fr Informations technologie mbH, Tyskland](http://www.gfi-gis.de/)
- Bronssponsor: [Faculty of Geology, Geophysics and Environmental Protection, AGH, University of Science and Technology, Polen](http://www.wggios.agh.edu.pl/en)

En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Om du vill bli officiell sponsor för projektet kan du läsa mer på [vår sponsorsida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Genom att sponsra QGIS hjälper du oss att finansiera våra utvecklarträffar var sjätte månad, underhålla projektets infrastruktur och bekosta felrättningar.

QGIS är fri programvara och du är inte skyldig att betala något för att använda den. Vi vill uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle blir bättre när människor får verktyg för att fatta geografiskt grundade beslut.

{{<table-of-contents >}}
## Allmänt
### Funktion: Kopplingsparametrar kan nu redigeras
Det går nu att redigera kopplingsparametrar, som prefix eller vilka kolumner som ska kopplas, när en koppling har skapats. Tidigare behövde du ta bort och skapa om kopplingen.

![bild14](images/entries/bb09241b7b997dfa07942ee5172ad466ebb777f7.webp)
### Funktion: Lager med kopplingar kan nu filtreras
Före version 2.10 gick det inte att filtrera ett lager som hade minst en koppling. Nu går det att filtrera även sådana lager, men bara med kolumner från den ursprungliga huvudtabellen.

![bild15](images/entries/a2a93d4e621c1a2cfd976f3b0ec9673739aafda3.webp)
### Funktion: Allmänna förbättringar
Utöver de många punkterna nedan har följande förbättringar gjorts:
- Stöd för punktmolnslager i PostGIS
- Förbättrade ikonfält och ikoner i dockningsbara komponenter som tar mindre plats och ser bättre ut i OS X
- Förbättringar av insticksmodulen och datakällestödet för GRASS
- Stöd för icke-latinska skriftsystem i böjda etiketter
- Betydligt förbättrade och robustare verktyg för rasterberäkning och georeferering
- Förbättrat gränssnitt och arbetsflöde i fönstret för datadefinierade symboletikettegenskaper

![bild16](images/entries/db0cb94196fd524d93236131418f6e5f3bbf6f25.webp)
### Funktion: Förbättrad hantering när projektfiler kan skrivas över
QGIS 2.10 varnar dig nu när du försöker spara projektet om ändringsdatumet för ett inläst projekt har ändrats. Det är användbart om flera användare eller sessioner har samma projektfil öppen och försöker spara ändringar i den.

**Funktionen utvecklades av** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

![bild17](images/entries/c30c07afc9123db564b766339daefe53af3cd348.webp)
### Funktion: Ny geometrimotor
QGIS 2.10 har en ny geometrimotor. Än så länge märks i regel inte så stor skillnad i gränssnittet, men detta lägger grunden för ett mycket rikare utbud av geografiska funktioner som vi kan stödja framöver. Den nya implementationen stöder böjda geometrityper. En rondell kan till exempel representeras som en cirkel i stället för en segmenterad polygon som ser ut som en cirkel. Den har också stöd för z- och m-värden i underliggande system. För att använda kurvor i QGIS behöver du PostGIS eller ett liknande datalager som kan uttrycka kurvgeometrier. Om du vill prova kan du testa en enkel övning i din PostGIS-databas:

    -- Table: curves DROP TABLE curves;
    CREATE TABLE curves (
       id bigserial NOT NULL,
       geometry geometry(CURVEPOLYGON, 4326),
       name text,
       CONSTRAINT p_key PRIMARY KEY (id)
       );
    
    INSERT INTO curves VALUES ( 1, st_geomfromtext(
       'CURVEPOLYGON(CIRCULARSTRING(1 1,1 2, 2 2, 2 1, 1 1))', 4326), 'test');
    
Lägg sedan till lagret `curves` i projektet.

**Funktionen utvecklades av** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Funktionen finansierades av** [Kanton Solothurn, Schweiz](http://www.sogis.ch/)

![bild18](images/entries/4f070e4075b4703edb40d8cb91d5fb527d1d3a93.webp)
## Analysverktyg
### Funktion: Ny dockningspanel för statistisk sammanställning
Kan visa sammanfattande statistik (till exempel medelvärde, standardavvikelse, ...) för ett fält eller uttryck i ett vektorlager eller ett urval. Funktionen finns i en ny dockningspanel som du kan aktivera via menyn `View -> Panels -> Statistics`. Observera att du bara kan beräkna statistik för **vektorlager** med en **numerisk kolumn**.

![bild1](images/entries/7d52fdffac5546ea3f39ee4dac5dbe19f961703a.webp)
### Funktion: Använd logaritmiska funktioner i rasterkalkylatorn
Rasterkalkylatorn (`Raster -> Raster Calculator` i QGIS-menyn) är ett verktyg för att utföra matrisoperationer på ett eller flera rasterlager. I QGIS 2.10 kan du använda funktionerna `LN` och `LOG10` i rasterkalkylatorn.

![bild2](images/entries/13c65100ab57ed8f97fa23b08704ca726a7c33da.webp)
### Funktion: Nya funktioner för zonstatistik
Zonstatistik är ett sätt att ta fram aggregerade värden för pixlarna under en polygon. Följande nya funktioner har lagts till i vårt verktyg för zonstatistik:
- du kan nu välja vilken statistik som ska beräknas
- ytterligare statistik har lagts till (median, standardavvikelse, min, max, variationsbredd, minoritet, majoritet och variation)
- möjlighet att välja vilket rasterband statistiken ska hämtas från

Observera att zonstatistik är en ”inbyggd insticksmodul”, alltså en insticksmodul som följer med installationen av QGIS, men den är inaktiverad som standard. Aktivera den i hanteraren för insticksmoduler så visas ett menyalternativ för zonstatistik i menyn `Raster`.

![bild3](images/entries/d86b8eb8a72d26a0fcb0bf043c9189e14a4ae125.webp)
## Bläddrare
### Funktion: Ny egenskapspanel i bläddraren
När du använder QGIS dockningsbara bläddrarpaneler (`View -> Panels -> Browser`) kan du nu aktivera en egenskapswidget längst ned i filsystemsträdet. När du klickar på en datakälla visas dess egenskaper i panelen. Det gör det snabbt och enkelt att se grundläggande information om den valda datamängden. Klicka på ikonen `i` överst i bläddrarpanelen för att visa eller dölja egenskaperna.

![bild4](images/entries/2f3fed9a32d761418704da2a7da378ba172164da.webp)
### Funktion: Ny bläddrarikon
QGIS Bläddrare är ett separat fristående program där du kan bläddra bland och visa tillgängliga GIS-datamängder från filsystemet, databasanslutningar, webbtjänstanslutningar med mera. I tidigare QGIS-versioner använde vi en ikon som var mycket lik själva QGIS-programmets ikon, vilket förvirrade många användare. För att minska risken att öppna fel program har vi skapat en ny ikon för QGIS Bläddrare.

![bild5](images/entries/e76e98dffc99404f3cad540c42baebb434a696fe.webp)
## Dataleverantörer
### Funktion: Förbättrad DXF-export
DXF-exporten har förbättrats fortlöpande under de tre senaste QGIS-versionerna. Den här versionen förbättrar konverteringen av SVG-markörer och enkla markörer till DXF-block och rättar några fel som gav ofullständiga (oläsbara) DXF-filer. I skärmbilden ser du originalvyn i QGIS till vänster och den exporterade DXF-filen återgiven i Autodesk TrueView till höger.

Se även [den här artikeln på qgis.ch](http://www.qgis.ch/en/projects/dxf-export), som beskriver vad som stöds och vad som inte stöds.

**Funktionen utvecklades av** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

**Funktionen finansierades av:** kommunerna Morges, Uster, Vevey och SIGE

![bild6](images/entries/b5ee8bd7a3412e429782a5e56954dabee05c36ff.webp)
### Funktion: Uttrycksfilter på PostGIS-leverantörens sida
I QGIS 2.10 kan du nu filtrera objekt på databasservern. Endast uttryck som stöds skickas till databasen. Uttryck med operatorer eller funktioner som inte stöds utvärderas lokalt i stället.

Aktivera funktionen under `Settings -> Options -> data sources` för att använda den. Om filteruttrycket är kompatibelt med PostgreSQL körs det automatiskt på servern. Du kan också använda funktionen via Python-API:et, till exempel med följande anrop.

`QgsFeatureRequest().setFilterExpression( expression )`

eller

`QgsVectorLayer::getFeatures( expression )`

![bild7](images/entries/4d4076579ecc0b5aace30fa2743f616a9b691a02.webp)
## Datahantering
### Funktion: Virtuella fält kan nu uppdateras
Före version 2.8 behövde du ta bort och återskapa virtuella fält om du ville ändra uttrycket som beräknar fältet. I 2.10 kan du gå till fliken `Fält` och trycka på den lilla knappen `Uttryck` för att öppna uttrycksredigeraren och uppdatera uttrycket för det virtuella fältet.

**Funktionen utvecklades av** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Funktionen finansierades av** [Staden Uster, Schweiz](http://gis.uster.ch/)

![bild8](images/entries/f45d5a4447f28d96a2c5c4cc6c27b84285096a02.webp)
### Funktion: Textrad med automatisk komplettering för ValueRelation-redigeringskomponenten
Redigeringswidgeten för värderelationer i vektorlager (`Layer -> Properties -> Fields -> Edit Widget -> Value Relation`) kan nu ställas in för automatisk komplettering när du börjar skriva i inmatningsrutan som den skapar i objektformuläret.

![bild9](images/entries/4610dc0ab64a85ae020aeb22b4cbfcc8d45d0df3.webp)
### Funktion: Förbättringar av DB Manager
Det finns två nya funktioner i DB Manager:

**SQL-frågor som lager kräver inte längre en unik heltalskolumn**

En kolumn med unika heltal behövs inte längre för att läsa in en SQL-fråga som QGIS-lager. Ett automatiskt uppräknat värde används i stället.

**Integrering av en SQL-frågebyggare**

Ett nytt fönster i DB Manager hjälper dig att skapa SQL-frågor med komponenter där du kan välja tabellnamn, kolumnnamn och funktioner. Det har porterats från insticksmodulen QSpatialite och fungerar för dataleverantörerna PostGIS och SpatiaLite.

**Dessa funktioner finansierades av**: MEDDE (Frankrikes ministerium för hållbar utveckling)

**Dessa funktioner utvecklades av**: Hugo Mercier / Oslandia

![bild10](images/entries/f5ad9f81ac37ff4dcfa754f83d23c2700ad4c9f8.webp)
### Funktion: Kedjade filter för relationsreferenskomponenten
Med widgetar för relationsreferenser kan du välja kopplade poster från andra tabeller. Du kan välja objekt grafiskt i kartan om det kopplade objektet har en geometri, eller välja det via dess ID. För att underlätta val utan geografisk information kan du nu begränsa alternativen med filter som kan vara kedjade eller okedjade. Om filtren är okedjade kombineras valen med ”AND” för att bestämma tillgängliga alternativ. Om du markerar alternativet för kedjning aktiveras stegvis filtrering så att varje filter bara visar poster som motsvarar föregående filter. Det är användbart för hierarkiska data som stad -> gata -> nummer.

**Funktionen utvecklades av** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Funktionen finansierades av:** [SIGE](http://www.sige.ch/)

![bild11](images/entries/fd0d2e726135033e8e5a61b8a718535074a2ac0c.webp)
## Diagram
### Funktion: Förbättrade diagram
Med diagramfunktionen i QGIS kan du lägga små cirkeldiagram eller histogram över objekt i kartan. I denna utgåva har vi gjort följande förbättringar av diagramstödet:
- Diagram kan inaktiveras utan att inställningarna går förlorade
- Kryssruta för att alltid visa diagram för ett lager har lagts till
- Diagrammens användargränssnitt har uppdaterats för att förenkla dialogrutan och göra den mer lättanvänd
- Diagramklasser visas nu i lagrets teckenförklaring

![bild12](images/entries/cc5753de0538c89e3231f18c7ce62c7bc0afa5e8.webp)
## Digitalisering
### Funktion: Förbättrat verktyg för geometrirotation
Verktyget för geometrirotation är ett avancerat digitaliseringsverktyg som låter dig rotera ett objekts geometri fritt. Följande förbättringar har gjorts i rotationsverktyget:
- du kan nu ange värden numeriskt i kartverktyget för rotation
- du kan använda en kombinationsruta för att ange vinklarna
- stöd har lagts till för fästning vid vinklar (aktiveras direkt med `Skift + klick`)
- rotationsankaret anges med `Ctrl+klick` och inte när musen flyttas

![bild13](images/entries/7ff32dd8c7ead358f9ffab4576dff33503154eb2.webp)
## Etikettering
### Funktion: Justering enligt ”Follow point” för flerradiga etiketter
I det här läget beror textjusteringen på etikettens slutliga placering i förhållande till punkten. Om etiketten placeras till vänster om punkten högerjusteras den och om den placeras till höger vänsterjusteras den. Det förbättrar utseendet på flerradiga etiketter för punktlager.

![bild19](images/entries/851e7234a9509e2452dee69939d9de933a8bb90a.webp)
## Kartkomposition
### Funktion: Anpassa skalstockens storlek efter önskad bredd
I tidigare QGIS-versioner var det svårt att använda grafiska skalstockar när de möjliga skalorna varierade mycket. Skalstocken blev lätt för bred eller för smal och segmentstorleken (enheter per segment) behövde justeras manuellt efter varje skaländring. Det innebar också att grafiska skalstockar knappast gick att använda vid serieutskrift med Atlas eller med QGIS Server när den slutliga kartskalan var okänd. I QGIS 2.10 kan du ange minimi- och maximistorlek i millimeter för ett segment. QGIS anpassar då automatiskt antalet enheter per segment och behåller samtidigt jämna värden.

Glöm inte att också ange skalstockens justering, särskilt om du vill centrera eller högerjustera den!

**Funktionen utvecklades av:** [Sandro Mani (Sourcepole AG)](http://www.sourcepole.ch/)

**Funktionen finansierades av:** [Kanton Glarus, Schweiz](http://geo.gl.ch/)

![bild20](images/entries/d435d4f94cf3d70a97c8d373aa08c28f8685defd.webp)
## Programmerbarhet
### Funktion: Förbättringar för programmerare
Vi har gjort ett antal ändringar och förbättringar som kan vara av intresse för utvecklare:
- Vi har höjt minimikravet för Qt4 till version 4.8. Qt4 är ett av de huvudsakliga C++-ramverken vi använder för att skapa QGIS.
- Den nya klassen `QgsStatisticalSummary` beräknar statistik från en lista med tal.
- Tillåt byte av datakälla för vektorlager.
- Implicit delning av klasserna `QgsField`, `QgsFields`, `QgsDataDefined`, `QgsFeature`, `QgsGeometry`.
- Insticksmoduler kan nu skapa egna poster i bläddrarpanelen med de två nya klasserna `QgsDataItemProvider` och `QgsDataItemProviderRegistry`.

![bild21](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
## QGIS Server
### Funktion: Stöd för toleransparameter i WMS-anrop till GetFeatureInfo
När du använder WMS-lager från QGIS Server kan du nu ange hur långt från klickpunkten anrop till GetFeatureInfo ska ta hänsyn till objekt. Det är viktigt för mobila enheter där det är svårare att peka exakt på objekt. Tidigare var det i praktiken omöjligt att identifiera punkt- eller linjeobjekt på en mobil enhet med QGIS Server. Du kan lägga till följande parametrar i dina GetFeatureInfo-anrop:

FI_POINT_TOLERANCE=16&FI_LINE_TOLERANCE=8&FI_POLYGON_TOLERANCE=4

och ändra toleransvärdena (i pixlar) efter dina behov.

**Funktionen utvecklades av** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Funktionen finansierades av** [Staden Uster, Schweiz](http://gis.uster.ch/)

![bild22](images/entries/29470cc51906dffe3a96d3e17a7e8c83b4504a18.webp)
## Symbolik
### Funktion: Matcha kategorier mot befintliga stilar
Lägg till alternativ i den avancerade menyn för kategoriserad rendering för att koppla kategorier till symboler med matchande namn i stilbiblioteket eller en XML-stilfil.

![bild23](images/entries/c3fe0d0389c267271cbd47b8c44f52ac079961d7.webp)
### Funktion: Variera symbolstorlekar med graderad rendering
Renderare är det delsystem i QGIS som låter dig skapa rika kartografiska representationer av dina data. En graderad renderare varierar symbologin utifrån ett kontinuerligt varierande värde i ett vektorlager. I tidigare QGIS-versioner kunde du bara variera färgen, t.ex. med en färg från en färgramp. I QGIS 2.10 kan den graderade symbolrenderaren variera storlek *eller* färg. För punktlager kan du variera punktstorleken och för linjer linjebredden. För polygonlager kan du fortfarande bara variera färgen, eftersom linjebredd ännu inte stöds.

**Funktionen utvecklades av:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Funktionen finansierades av:** [Agence de l’eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![bild24](images/entries/1d170efe9ca0c76e971cfe0f1d0adb7c4e14f08f.webp)
### Funktion: Nytt alternativ för att förhindra automatisk klippning av objekt till kartans utbredning
Det här alternativet, som finns i symbolens avancerade meny, inaktiverar automatisk beskärning av linjer och polygoner till kartdukens utbredning. I vissa fall ger beskärningen olämplig symbolik, till exempel vid fyllning med centroider där centroiden alltid måste vara det faktiska objektets centroid.

![bild25](images/entries/ecd30b6893fd93d65c95df8f069cc3c3e0fff7be.webp)
### Funktion: Storleksskalning och rotation har tagits bort från den avancerade menyn
Vi har tagit bort `SizeScale` och `Rotation` från `Layer -> Properties -> Symbology tab -> Advanced Menu`. Ange i stället rotationen för varje symbollager med ett uttryck eller fält. Uttrycken i äldre projekt konverteras till egenskaperna **datadefinierad storlek och vinkel** på symbolnivå.

**Funktionen utvecklades av:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Funktionen finansierades av:** [Agence de l’eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![bild26](images/entries/2e02fb11f0f967b1ea17331d9af3d5a22a63fed1.webp)
### Funktion: Datadefinierade egenskaper för teckensnittsmarkörer
De flesta egenskaper för teckensnittsmarkören kan nu datadefinieras, inklusive markörens storlek, rotation och tecken.

![bild27](images/entries/9ffd9d3284adcc85d6434f0b97f2db8974a7f647.webp)
### Funktion: Visa och ändra graderad rendering med ett histogram
En ny histogramflik har lagts till för graderad rendering. Den visar ett interaktivt histogram över värdena från det tilldelade fältet eller uttrycket. Klassgränser kan flyttas eller läggas till med hjälp av histogrammet.

**Funktionen finansierades av:** [ADUGA](http://www.aduga.org)

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

![bild28](images/entries/b519e61b5b50de563203adf8ef35a7c037536332.webp)
### Funktion: Uttryck för storlek, rotation och linjebredd på symbollagernivå
Storlek och rotation kan definieras med ett uttryck för alla symbolnivåer som utgör en markör. Bredden kan definieras med ett uttryck för alla symboler som utgör en linje.

För symboler skapas en teckenförklaring med varierande storlekar. Det möjliggör en teckenförklaring för multivariat analys vid klassificerade eller graderade färger.

En guide med förhandsvisning nås via knappen för datadefinierade egenskaper och hjälper dig att definiera storleksuttrycket. Tre metoder finns: Flannery, Area och Radius.

**Funktionen utvecklades av:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Funktionen finansierades av:** [Agence de l’eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![bild29](images/entries/30f4392583400a0ed2fbdae3468265b91f39e675.webp)
### Funktion: Direkta lagereffekter för lager och symbollager
Direkta lagereffekter utökar QGIS redan omfattande kartografiska möjligheter genom att lägga till olika renderingseffekter i renderingskedjan. Du kan exempelvis lägga skuggor under symbolen, skeva och skjuva den renderade symbolen. Du kan också lägga effekter ovanpå varandra och ange om effekten ska vara progressiv (tillämpas på det hittills renderade resultatet) eller fristående (för in källgeometrin på nytt i renderingskedjan).

**Obs!** Funktionen är avsedd för avancerade användare. Överanvändning kan förlänga renderingstiderna avsevärt. Överväg därför att ha olika symbologiprofiler för lagret, en för kartor av publiceringskvalitet och en för utkast.

**Funktionen utvecklades av:** [Nyall Dawson](http://nyalldawson.net/)

**Funktionen finansierades av:** [ett gräsrotsfinansierat initiativ](https://www.kickstarter.com/projects/41633306/a-christmas-gift-for-qgis-live-layer-effects-for-q)

![bild30](images/entries/2ce331bd884c14764989c1bc5e3c4d1f80ec588c.webp)

{{<content-end >}}
