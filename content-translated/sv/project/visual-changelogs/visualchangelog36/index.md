---
HasBanner: false
draft: false
releaseDate: '2019-02-22'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.6
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.6{#changelog36 }
![bild1](images/projects/f335c2ee37b714ad6eec143246d947f09a5ff2f1.png)

Utgivningsdatum: 2019-02-22

Den bästa QGIS-utgåvan någonsin! QGIS 3.6 innehåller en lång rad ändringar. Här försöker vi beskriva höjdpunkterna. Vi vill som vanligt påminna om att QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom donationer, sponsring eller bidrag till koden, dokumentationen, webbplatsen och så vidare.

Tack

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete (eller finansierar andras arbete). Vi i QGIS-gemenskapen hoppas att du uppskattar den här utgåvan! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre är du välkommen till qgis.org!

QGIS stöds av givare och sponsorer. En aktuell lista över dem som har bidragit ekonomiskt till projektet, med stora och små belopp, finns i vår givarlista. Om du vill bli officiell projektsponsor kan du läsa mer på vår sponsringssida. Sponsring av QGIS hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och åtgärda fel. En fullständig lista över nuvarande sponsorer finns nedan. Ett stort tack till alla våra sponsorer!

{{<fund type="active" >}}

QGIS är fri programvara och du är inte skyldig att betala något för att använda den. Vi vill uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att ett samhälle blir bättre när människor får verktyg för att fatta geografiskt grundade beslut.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: Titel som dekoration
En ny dekoration gör det möjligt att snabbt lägga till en titel på kartvyn. Den har ett bakgrundsfält med anpassningsbar färg och opacitet.

![bild2](images/entries/400e617d8059eddcd1228f3ce6861d6087f65794.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Centrering upptill och nedtill för dekorationer
Kartytans upphovsrättstext och den nya titeldekorationen kan nu centreras upptill eller nedtill i kartvyn.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Rättningar och förbättringar av hörnverktyget
Obs! Alla punkter nedan har bakåtporterats till LTR och kommer därför också att finnas i QGIS 3.4.5.
### Välj (”lås”) objekt före redigering
I QGIS 2.18 behövde man alltid välja ett objekt innan det kunde redigeras. I QGIS 3 försvann detta krav och alla objekt kunde redigeras när som helst. Nu går det åter att välja (”låsa”) ett objekt med **högerklick**.

I tidigare QGIS 3-versioner öppnade ett högerklick på ett objekt en liten popupmeny med alternativet att visa hörnredigeraren. **Nu visas hörnredigeraren direkt när du högerklickar på ett objekt, och redigering av andra objekt inaktiveras.**

När ett objekt är ”låst” kan det låsas upp genom att klicka på det eller på en tom yta. Då återgår man till standardläget där flera objekt kan redigeras.

**Om flera objekt finns på samma musposition växlar upprepade högerklick mellan dem**. Varje högerklick låser ett annat objekt. När alla objekt har visats låses inget objekt, och ytterligare högerklick börjar om från början.

Det går att låsa objektet genom att klicka på en av dess noder, dess kant eller dess inre (för polygoner).
### Lägg till ett nytt hörn utan att flytta det
Det går nu att använda **Skift + dubbelklick** för att lägga till en ny nod utan att flytta den till en ny plats. Det är ibland användbart när man vill lägga till fler noder på befintliga segment.
### Läget ”Aktuellt lager” är nu standard
Av vertexverktygets två lägen var ”alla lager” tidigare standard. Användarnas återkoppling tyder på att det är det mindre vanliga fallet och att de föredrar ”aktuellt lager” som standard.

Funktionen finansierades av [German QGIS user group](http://qgis.de/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Trimma/förläng
Till skillnad från många andra program låter verktyget dig ändra både (multi)linjer och (multi)polygoner. Det behöver inte vara linjernas ändar som berörs. Vilket segment som helst i en geometri kan ändras. Det kan leda till ogiltiga geometrier, vilket användaren ansvarar för att hantera.

Verktyget ber dig välja en gräns (ett segment) till vilken ett annat segment ska förlängas eller trimmas. Till skillnad från nodverktyget görs en kontroll så att endast lagret som redigeras ändras.

När båda segmenten är i 3D interpolerar verktyget på gränssegmentet för att returnera Z-värdet.

Vid trimning måste du klicka på den del som ska förkortas.

Funktionen finansierades av [Mairie de Megève](https://www.megeve.fr/)

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funktion: Rektangel från tre punkter (projicerad)
Det finns redan en metod för att skapa en rektangel från tre punkter där den ena längden är avståndet mellan den första och andra punkten och den andra längden är avståndet mellan den tredje och andra punkten.

Den nya metoden skapar en rektangel från tre punkter där den andra längden är avståndet mellan punkten och dess vinkelräta projektion på segmentet (eller dess förlängning).

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funktion: Identifieringsverktyg för mesh-lager
Identifieringsverktyget fungerar nu på mesh-lagret. Det visar värdet för meshens skalär- och vektorkomponenter vid aktuell tidpunkt.

![bild3](images/entries/62a172172d717af1b5399af4006db1ee0e82c7f5.png.400x300_q85_crop.webp)

Den här funktionen finansierades av Lutra Consulting

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Uttryck
### Funktion: Nya uttrycksfunktioner
- `force_rhr`: tvingar polygoner att följa högerhandsregeln, där området som avgränsas av polygonen ligger till höger om gränsen. Ytterringen går närmare bestämt medurs och innerringarna moturs.
- `decode_uri`: tar en lagerparameter och en valfri parameter för en URI-del. Funktionen returnerar information om lagrets datakälla. Vilken information som finns beror på dataleverantören. Om endast lagerparametern anges returneras en karta med all tillgänglig information. Om delen också anges hämtas bara värdet för den begärda delen ur kartan.
- `path` har lagts till som alternativ för uttrycksfunktionen `layer_property`
- `array_sort`: sorterar elementen i en array
- `nullif`
- sqlite_fetch_and_increment
- `make_rectangle_3points`: Skapa en rektangel från tre punkter. Det finns två alternativ för att skapa rektangeln, avstånd eller projektion. Alternativet avstånd: Den andra längden är avståndet mellan den andra och tredje punkten. Alternativet projicerad: Den andra längden är avståndet till den vinkelräta projektionen av den tredje punkten på segmentet eller dess förlängning.
- `make_square`: Skapar en kvadrat från en diagonal.
- from_json
- to_json

### Funktion: Hakparenteser för enkel åtkomst till element i avbildningar och arrayer
Tillåter uttryck som
- array(1,2,3)\[0\] -\> 1
- array(1,2,3)\[2\] -\> 3
- array(1,2,3)\[-1\] -\> 3 (som i Python räknas negativa index från slutet av arrayen)
- array(1,2,3)\[-3\] -\> 1
- map(\'a\',1,\'b\',2)\[\'a\'\] -\> 1
- map(\'a\',1,\'b\',2)\[\'b\'\] -\> 2

Den här funktionen utvecklades av Nyall Dawson, Mathieu Pellerin
### Funktion: Nya kartvariabler för uttryck
- \@map_crs_description: namnet på kartans referenssystem för koordinater.
- \@map_crs_acronym: förkortningen för kartans koordinatreferenssystem.
- \@map_ellipsoid_acr: förkortningen för referensellipsoiden i kartans koordinatreferenssystem.
- \@map_crs_proj4: koordinatreferenssystemets Proj4-definition.
- \@map_crs_wkt: koordinatreferenssystemets WKT-definition.

Den här funktionen utvecklades av Alexis Roy-Lizotte
### Funktion: Ny try()-funktion för att fånga fel
Den nya funktionen try() försöker utvärdera ett uttryck och returnerar dess värde om det är felfritt. Om uttrycket ger ett fel returneras ett alternativt värde om ett sådant anges, annars returneras null.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
## Användargränssnitt
### Funktion: Ett nytt gråskaligt tema, ”Blend of Gray”
QGIS har fått ett helt nytt gränssnittstema med namnet ”Blend of Gray”. Dessutom har hundratals rättningar, justeringar och förbättringar gjorts i det befintliga temat ”Night Mapping”.

![bild4](images/entries/32e743ea5bf84c96b86ea31160b1677b6362eacf.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Markering och redigering av flera rader i kod- och uttrycksredigerarna
Om du håller ned Ctrl medan du markerar text i QGIS uttrycksredigerare eller Python-skriptredigerare kan du markera ett block med flera rader och redigera allt på en gång.

Funktionen utvecklades av [Nyall Dawson ()](https://north-road.com)
## Symbolik
### Funktion: Bättre hantering av stilsamlingar i XML-format
Datapanelen visar nu QGIS-stilbibliotek i XML-format. Filerna kan också dras till ett QGIS-fönster. Då öppnas en dialogruta där användaren kan utforska stilbiblioteket och importera stilar till sin QGIS-installation.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Tvinga vid behov högerhandsregeln vid återgivning av polygonsymboler
Det nya alternativet finns under knappen ”Avancerat” för fyllnadssymboler. Det gör att återgivna polygoner kan följa den vanliga högerhandsregeln för ringarnas riktning, där ytterringen går medurs och alla innerringar moturs.

Orienteringen korrigeras endast vid återgivningen. Det ursprungliga objektets geometri ändras inte.

Det gör det möjligt att skapa fyllnadssymboler med enhetligt utseende oavsett vilken datamängd som återges och hur de enskilda objektens ringar är orienterade.

Den här funktionen finansierades av QGIS User Group Germany

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Alternativ för enkla linjer och markörlinjer att endast återge ytterringen eller innerringarna
Det nya alternativet visas när en enkel linjesymbol eller markörlinjesymbol används som del av en fyllnadssymbol för polygoner. Som standard återges både inner- och ytterringar, men med den nya inställningen kan symbollagret återges enbart för ytterringen eller enbart för innerringarna. Det möjliggör exempelvis en markörlinje med markörer som vinklas in mot polygonens inre vid innerringarna.

Den här funktionen finansierades av QGIS User Group Germany

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Rasterbildsmarkör
En ny typ av symbologi för rasterbildsmarkörer har lagts till i QGIS och gör det möjligt att visa en rasterbild, det vill säga en bitmappsbild, som markör. Bredd, höjd, bildförhållande, rotation och opacitet kan anpassas.

Med datadefinierad bildkälla är den här symbologin ett utmärkt sätt att visa georefererade bilder på en kartyta.

![bild5](images/entries/511ac83d3b841be6ae81db5f5d0f319e07e9656e.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Rasterfyllning med fjärradresser eller inbäddade bilder
Precis som SVG- och rasterbildsmarkörer kan rasterfyllning nu använda HTTP(S)-adresser eller ha filer direkt inbäddade i själva symbolen.

Den här funktionen utvecklades av Mathieu Pellerin
### Funktion: Använd representationsvärden för kategoriserade återgivare
När ett fält är konfigurerat med en värderelation, värdekarta eller annan ”visningsbar värderepresentation” och används som källa för en klassificerad återgivare används de visade värdena som kategoriernas etiketter.

Den här funktionen utvecklades av Matthias Kuhn
### Funktion: Alternativ för att slå samman kategorier i kategoriserad återgivare
Ändringen gör att du kan välja flera befintliga kategorier och gruppera dem till en enda kategori som gäller för alla värden i urvalet.

Det förenklar stilinställningen av lager med många kategorier genom att flera skilda kategorier kan grupperas i ett mindre och mer lätthanterligt antal kategorier som gäller för flera värden.

Alternativet finns i snabbmenyn i kategorilistan när flera kategorier har markerats.

![bild6](images/entries/159eb5270ab436adbbddba1c92799d8621a0b8e5.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Visa projektfärger i datadefinierade färgknappar
Detta lägger till avsnittet ”Projektfärger” i datadefinierade knappar som är kopplade till ett färgvärde. Färgmenyn innehåller alla färger som definierats i det aktuella projektets färgschema under projektegenskaperna.

När du väljer en projektfärg från knappen kopplas egenskapen till färgen. Den följer automatiskt alla framtida ändringar av färgen i projektegenskaperna.

Användaren kan definiera gemensamma färger en gång för projektet och sedan koppla färger för symboler, etiketter, layouter och annat till dessa. Kopplingen gör att en enda ändring får genomslag överallt där färgen används...

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättringar i dialogrutan Stilhanteraren
Dialogrutan Stilhanteraren har fått flera förbättringar.
- Ett nytt listvyläge har lagts till
- En flik för ”alla” har lagts till som visar alla matchande symboler oavsett symboltyp

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: SLD-export för rasterstilar
QGIS kan nu exportera rasterstilar till SLD, exempelvis för användning i GeoServer. Se <https://docs.geoserver.org/latest/en/user/styling/qgis/index.html#exporting-raster-symbology>

![bild7](images/entries/7ab383dfaa0a0dbc9651168a56f44e2275b8c2df.png.400x300_q85_crop.webp)

Den här funktionen finansierades av OSGeo UK, GeoServer PSC, Brad Hards

Funktionen utvecklades av [Luigi Pirelli och GeoSolutions](https://www.geo-solutions.it/)
## Digitalisering
### Funktion: Förbättringar i georefereraren
- Lägg till dX, dY och residual för markkontrollpunkter
- Lägg till ett alternativ för att automatiskt spara markkontrollpunkter i den rastersökväg som ändrats

![bild8](images/entries/2d6278e2e65be30ceb12ff30f26d34dae6196e42.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Faneva Andriamiadantsoa](https://github.com/Fanevanjanahary)
### Funktion: Nytt alternativ för att undvika att minimera georefereraren när punkter läggs till
Användare kan nu välja att undvika att georefererarens fönster automatiskt minimeras när nya kontrollpunkter läggs till från kartytan. Det här beteendet kan vara störande med flera bildskärmar, där det kan vara önskvärt att se båda fönstren när punkter läggs till.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Datahantering
### Funktion: Kommentarsalternativ i databashanteraren
Funktionen utvecklades av [Corentin Falcone (SIRS)](https://www.sirs-fr.com/sirs/fr/)
## Formulär och widgetar
### Funktion: Ny formulärwidget för binärfält (blob)
Widgeten finns endast för binärfält och används som standard för dem. Den visar en etikett som anger om blobfältet är tomt och, om det innehåller data, innehållets storlek i byte, kilobyte och så vidare.

En knapp med rullgardinsmeny låter användare spara fältets aktuella binärinnehåll i en fil på disken, tömma ett blobfält eller bädda in binärinnehåll genom att välja en fil från systemet.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Kartkomposition
### Funktion: Förbättrade rutnätsramar
Användaren kan nu ange en marginal för rutnätsramarna i layoutens kartelement. Dessutom har de nya ramstilarna ”Zebra (nautisk)” och ”Linjekant (nautisk)” lagts till. De visar block i nautisk stil i rutnätets hörn när en marginal har angetts.

Den här funktionen utvecklades av konst
### Funktion: Förbättrad export av text och etiketter
När en utskriftslayout exporteras till PDF eller SVG kan användare nu välja hur text och etiketter i layouten ska exporteras. Alla texter kan konverteras till konturer eller kurvor, vilket tidigare var standard, eller lämnas kvar som textobjekt.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrad kartetikettering
Flera förbättringar har gjorts av hur etiketter återges i layoutens kartobjekt.
- En ny inställning styr för varje karta hur nära kartelementets kanter etiketter får placeras. Storlekar kan anges i millimeter, tum, pixlar och så vidare, och etikettmarginaler kan definieras med data.
- En ny inställning styr för varje karta om delvis synliga etiketter ska visas. Den är som standard avstängd, till skillnad från inställningen för kartytan som är på för nya projekt. Layouter bör som standard använda de inställningar som ger kartografiska resultat av högsta kvalitet.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Ombyggda genvägar för kartobjektets utbredning och skala
Knapparna för att anpassa layoutens kartobjekt till den aktuella kartvyn och tvärtom har flyttats till ett nytt verktygsfält i fönstren med kartobjektens egenskaper.

Nya åtgärder har också lagts till för att anpassa kartelementets skala till huvudkartans skala och huvudkartans skala till det valda kartelementets. De motsvarar de befintliga inställningarna för att hämta utbredningen från kartvyn och föra över utbredningen till den.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Layoutelement kan blockera kartetiketter
Funktionen gör det möjligt att markera andra layoutelement, som skalstockar, norrpilar och infällda kartor, som ”blockerare” för etiketterna i ett kartelement. Då placeras inga kartetiketter under dessa element och etiketteringsmotorn försöker hitta en annan placering eller utelämnar dem helt.

Det ger mer tilltalande kartor ur kartografisk synvinkel. Etiketter under andra element kan vara svåra att läsa, och utan den nya inställningen är det svårt att få QGIS att undvika att placera dem i dessa områden.

De blockerande elementen anges under etikettinställningarna i kartelementets egenskaper. Inställningen gäller per kartelement, så en skalstock kan blockera etiketterna för en karta i layouten och låta andra kartors etiketter vara kvar (om du vill!)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Varningar vid export
När utskriftslayouter exporteras kontrollerar QGIS nu automatiskt om det finns vanliga fel och varnar användaren när sådana hittas.
- Skalstockar som inte är länkade till ett kartobjekt
- Bildobjekt med trasiga eller saknade sökvägar eller länkar till oläsbara bildfiler
- Kartöversikter som inte längre är länkade till ett giltigt kartobjekt

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Styrning av kartöversiktens utbredning i lagerordningen
QGIS kan rita översiktens utbredning under kartetiketterna, vilket är ny standard. I 3.6 har alternativ lagts till för att rita den under alla kartlager eller över eller under ett visst kartlager. Det gör att användaren kan styra exakt var i kartelementets lagerordning översikten placeras, exempelvis under vissa objektlager som vägar men ovanför andra bakgrundslager.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Nya uttrycksvariabler för teckenförklaringar
Nya uttrycksvariabler har lagts till för användning i datadefinierade uttryck i layoutens teckenförklaringar, däribland:
- \@legend_title
- \@legend_column_count
- \@legend_split_layers
- \@legend_wrap_string
- \@legend_filter_by_map
- \@legend_filter_out_atlas

Om teckenförklaringen är länkad till en karta får uttryck i den även tillgång till de länkade variablerna, inklusive \@map_scale, \@map_extent och så vidare.

Symboler som återges i en teckenförklaring använder nu också hela den tillgängliga uttryckskontexten för teckenförklaringen. Det innebär att symbolerna får tillgång till variabler för exempelvis det aktuella atlasobjektet.

Den här funktionen utvecklades av Alexis Roy-Lizotte
### Funktion: Uttryck i texten för teckenförklaringens poster
Funktionen gör det möjligt att bädda in uttryck direkt i texten för teckenförklaringens element, exempelvis grupper, undergrupper och enskilda element. Uttrycken utvärderas vid återgivningen med full tillgång till teckenförklaringens uttryckskontext och kan därmed använda variabler från layouten, layoutelementen och så vidare

Det finns ännu inget gränssnitt för detta (det kommer i 3.8), men uttrycken anges i standardformatet \[% 1 + 2 %\].

Exempelvis visas en post i teckenförklaringen med texten

    My layer (rendered at 1:[% @map_scale %])
    
så här i utdata

    My layer (rendered at 1:1000)
    
Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Analysverktyg
### Funktion: Hårdvaruacceleration för rasterkalkylatorn
OpenCL-acceleration är nu tillgänglig som standard för rasterkalkylatorns operationer.

Den här funktionen finansierades av Alessandro Pasotti - ItOpen

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Mesh-kalkylator
Precis som rasterkalkylatorn fungerar mesh-kalkylatorn på lager, här mesh-lager. Utöver de allmänna funktionerna erbjuder den även funktioner för tidsaggregering. Om du till exempel har en NetCDF-fil med dagliga temperaturer under en månad kan du beräkna medeltemperaturen för hela månaden för varje cell. Utdata kan filtreras efter tidsintervall eller geografisk utbredning.

Den här funktionen finansierades av Lutra Consulting

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Bearbetning
### Funktion: Ny algoritm ”Ta bort dubbletter efter attribut”
Tar bort duplicerade objekt som identifieras med hjälp av värden i ett eller flera fält i indataobjekten. Bortvalda dubbletter kan sparas i en separat utmatning.

![bild9](images/entries/ae0544826b7d16479b2e48ba97f1f530c80bbd42.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Expandera HStore
Algoritmen skapar en kopia av indatalagret och lägger till ett nytt fält för varje unik nyckel i ett fält av typen HStore. Ett sådant fält finns exempelvis ofta i OSM-datamängder (”other_tags”).

![bild10](images/entries/304c29f7cc6d26aa823001b67a46744deec3c2dd.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Etienne Trimaille](https://github.com/Gustry)
### Funktion: Tvinga högerhandsregeln
Den här nya algoritmen tvingar polygongeometrier att följa högerhandsregeln, där området som avgränsas av en polygon ligger till höger om gränsen. Ytterringen orienteras medurs och innerringarna moturs.

![bild11](images/entries/16db7b4b5931c9d96eba053701641defc6f52290.png.400x300_q85_crop.webp)

Den här funktionen finansierades av QGIS User Group Germany

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Extrahera binärfält
Med den här nya algoritmen kan användare extrahera binärfält till filer.

![bild12](images/entries/6715290eac02e216394b3f24045da0b982069c7d.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Dela linjer efter maximal längd
Algoritmen tar ett (multi)linjelager eller ett kurvlager som indata och delar varje objekt i flera delar så att ingen del är längre än den angivna maximala längden.

Stöder datadefinierad maximal längd och redigering på plats.

![bild13](images/entries/13c8c2fedfa76ff8decbc4d7e6d683d01bab1126.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av Nyall Dawson, Nathan Woodrow
### Funktion: Ny parametertyp för autentiseringskonfiguration
En ny parametertyp för bearbetningsalgoritmer, QgsProcessingParameterAuthConfig, har lagts till. Den gör det möjligt att välja bland tillgängliga autentiseringskonfigurationer och skapa nya.

Det går därmed att skapa Processing-algoritmer som fullt ut utnyttjar QGIS etablerade autentiseringshantering. Användaren behöver då inte ange känsliga inloggningsuppgifter i osäkra strängparametrar.

Parametrar av typen QgsProcessingParameterAuthConfig utvärderas med QgsProcessingAlgorithm.parameterAsString(), som returnerar ID:t för den valda autentiseringskonfigurationen.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Alternativ för omsampling och format i algoritmen gdaladdo
Den här funktionen utvecklades av Alex Bruy
### Funktion: Algoritm för zonstatistik för raster
Algoritmen beräknar statistik för värden i ett rasterlager, uppdelade efter zoner som definieras i ett annat rasterlager.

![bild14](images/entries/014272dcac2a228f8d8cc7a1587ac9b07865bc1f.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmerna Extrahera Z-värden och Extrahera M-värden
Algoritmerna gör det möjligt att omvandla Z- eller M-värden i objektgeometrier till attribut i lagret.

Som standard extraheras z/m-värdet från objektets första hörn, men vid behov kan statistik beräknas för ALLA z/m-värden i geometrin, exempelvis medelvärde, minimum, maximum och summa.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för att dela geodetiska linjer vid antimeridianen
Algoritmen delar en linje i flera geodetiska segment varje gång den korsar antimeridianen (±180 graders longitud). Delningen underlättar visningen av linjerna i vissa projektioner. Den returnerade geometrin är alltid en flerdelsgeometri.

När linjesegment i indatageometrin korsar antimeridianen delas de i två segment. Brytpunktens latitud bestäms med en geodetisk linje som förbinder punkterna på vardera sidan om segmentet. Vid beräkningen används projektets aktuella ellipsoidinställning.

Om indatageometrin innehåller M- eller Z-värden interpoleras de linjärt för de nya noder som skapas vid antimeridianen.

Stöder även redigering på plats.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Geodetiskt läge för algoritmen ”Join by Lines (Hub lines)”
Det gör det möjligt att skapa geodetiska linjer, som motsvarar det kortaste avståndet mellan punkterna längs ellipsoiden.

I geodetiskt läge går det att dela de skapade linjerna vid antimeridianen (±180 graders longitud), vilket kan förbättra återgivningen. Det går också att ange avståndet mellan noderna. Ett mindre avstånd ger en tätare och mer exakt linje.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Rasterytvolym
SAGA:s beräkning av rasterytvolym har porterats till en inbyggd QGIS-algoritm. SAGA-versionen är av begränsad nytta i QGIS eftersom den beräknade volymen endast visas i SAGA:s terminalutdata. Den kan därför varken sparas i en fil eller återanvändas som indata i ett senare modellsteg. Algoritmen har därför porterats till inbyggd C++-kod i QGIS. Den motsvarar SAGA-algoritmen men matar ut volymen och arean till en HTML-rapport eller en vektortabell. Resultaten exporteras också som numeriska utdata och kan därmed återanvändas i modeller.

![bild15](images/entries/e0a8089ec0653cf5628636354ec80ef317e68565.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Återinförd funktion för att konvertera modeller till Python-skript
Möjligheten i 2.x att direkt konvertera en bearbetningsmodell till ett motsvarande Python-skript har återinförts och uppdaterats för bearbetnings-API:t i 3.x.

![bild16](images/entries/42b342e04b54d5e106ba1051b210d83af8712dd8.png.400x300_q85_crop.webp)

Funktionen finansierades av [Solspec](http://solspec.io)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Program- och projektalternativ
### Funktion: Ta bort inställningar från fliken Avancerat
Ändringen lägger till en ny snabbmeny för inställningarna på fliken ”Avancerat” i inställningsdialogrutan. Där kan användaren ta bort den aktuella inställningen eller en grupp inställningar.

![bild17](images/entries/6b012542ef9ca282ba6f9087758f85d818dd5ec9.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Bläddrare
### Funktion: Lägg till alternativet ”Exportera till fil” för raster- och vektorlager i webbläsaren
Filerna kan då exporteras direkt, exempelvis till ett annat format eller referenssystem, utan att först läsas in i ett projekt.

![bild18](images/entries/d939594c84d7aa186fe5f18f46ed7ad0c89d8c67.png.400x300_q85_crop.webp)

Funktionen finansierades av [Nyall Dawson (North Road)](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Inbyggda fil- och mappegenskaper
Nu går det att högerklicka på en fil eller mapp i webbläsaren och välja ”File Properties” eller ”Directory Properties” för att öppna systemets egenskapsdialogruta för posten. Det ger snabb åtkomst till filens eller mappens systemegenskaper, exempelvis behörigheter och delningsalternativ.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förhandsgranska lager och attribut
QGIS 3.6 återinför möjligheten att förhandsgranska lager och deras attribut från det fristående programmet ”browser” i 2.18. Funktionen har flyttats till den inbyggda datapanelen och nås genom att högerklicka på ett lager och välja ”Egenskaper” eller klicka på knappen ”Aktivera egenskapswidgeten” i datapanelens verktygsfält.

![bild19](images/entries/5058aa9a701e417271b0cbf0869669177a7f0fe4.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Utforska QGS/QGZ-projektfiler i bläddraren
Tidigare QGIS-versioner visade QGS/QGZ-projektfiler i bläddraren så att de kunde öppnas som nytt aktivt projekt. I QGIS 3.6 har funktionen utökats så att projektfiler kan utforskas direkt i bläddraren. Projekten kan nu fällas ut för att visa hela projektstrukturen med grupper och lager. Alla lager kan sedan dras och släppas i det aktuella projektet.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Skapa GeoPackage- och Shape-filer direkt
Om du högerklickar på en katalog i webbläsarpanelen visas nu menyn ”Ny” med alternativ för att skapa en GeoPackage-fil, en Shape-fil eller en underkatalog i den valda katalogen.

![bild20](images/entries/2bc8475b95a8413285b3c88a9a070f02f43cf5b9.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Öppna terminal på sökvägen
Ett nytt alternativ i snabbmenyn för katalogposter i bläddrarpanelen öppnar ett nytt terminalfönster i den katalogen.

På Windows ärver den nya terminalen QGIS miljö, så att GDAL-kommandon och Python-skript med PyQGIS-kommandon fungerar utan ytterligare miljöinställningar.

Gläd er, terminalentusiaster!

![bild21](images/entries/623ef55ae3918f72faa7ec796bbac01bf5063464.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Allmänt
### Funktion: Förbättrad hantering av ”saknat lager” när projekt läses in
![bild22](images/entries/8e3fbce280478d8e88cab7e24b489b783c83fc13.png.400x300_q85_crop.webp)

Funktionen finansierades av [A.R.P.A. Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](http://www.itopen.it)
### Funktion: Valfri inställning för att inaktivera versionskontroller
En ny inställning, ”allowVersionCheck”, har lagts till i QGIS ini-konfiguration. Om den är true (standard) kan användaren styra versionskontrollen i QGIS inställningsdialogruta. Om den är false utförs ingen versionskontroll och användaren kan INTE aktivera den i inställningsdialogrutan.

Inställningen är avsedd för företagsinstallationer där QGIS-versioner hanteras centralt.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Lägg till en växlingsåtgärd för vektorlagers poster i teckenförklaringen
![bild23](images/entries/f3b822b5591367b7d246fbdd5173763a1633b9ec.png.400x300_q85_crop.webp)

Funktionen finansierades av [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
## Dataleverantörer
### Funktion: Öppna tjänsteinformation för ArcGIS Feature Server-lager
ArcGIS Feature Server-lager har ett nytt alternativ i snabbmenyn i bläddrarpanelen som öppnar webbsidan med tjänsteinformation för det valda lagret direkt.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för binära blobfält för OGR-leverantörer
Binärfält konverteras inte längre till avkortade strängar. Värdena kan nu hämtas som sitt ursprungliga binärinnehåll. Insticksmoduler och skript kan därmed använda binärfält, exempelvis extrahera deras innehåll.

Dessutom kan nya binärfält skapas för kompatibla datakällor.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för bildmarkörer och bildfyllningar från ArcGIS Feature Server
När ett Feature Server-lager med bildmarkör- eller bildfyllningssymbologi läses in konverterar QGIS automatiskt ESRI:s bildmarkör- och fyllningssymboler och använder dem som standardstil för lagret.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Den här funktionen utvecklades av Nyall Dawson, Mathieu Pellerin
### Funktion: Stöd för etikettering från ArcGIS Feature Server
Om en Feature Server har definierat etiketter för ett lager används dessa etikettinställningar automatiskt som standard när lagret läses in i QGIS.

Den här funktionen utvecklades av Mathieu Pellerin
### Funktion: Stöd för booleska fält och binärfält i minneslager
Minneslager (”Temporary scratch”) kan nu använda binära och booleska fälttyper (true/false).

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: JSON-stöd för GeoPackage
Stöd för JSON gör det möjligt att lagra strukturerade data i ett enda fält i GeoPackage-filer.

Data som sparats som JSON kan visas och redigeras i
- ValueRelation-widgetar med flerval aktiverat
- KeyValue-widgetar
- List-widgetar
- eller [QML-komponenten som också stöder visualisering av JSON-data](https://www.opengis.ch/2018/11/13/visualize-postgres-json-data-in-qml-widgets/)

Funktionen finansierades av [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Den här funktionen utvecklades av David Signer (OPENGIS.ch)
### Funktion: PostgreSQL-leverantören sparar valet av primärnyckel
När en vy läses in från fliken PostgreSQL i datakällhanteraren kan du välja vyns nyckelkolumner. Som standard används den första kolumnen, vilket kan bli fel. Ändringen sparar urvalet i inställningarna så att det inte behöver göras om vid senare inläsningar. Det sparade urvalet används också när vyn läggs till från datapanelen.

Den här funktionen utvecklades av Jürgen Fischer
### Funktion: Stöd för unika värden i flera fält från ArcGIS Feature Server
QGIS kan nu visa ett Feature Server-lager med en återgivare för unika värden i flera fält.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
## QGIS Server
### Funktion: Möjlighet att ange ATLAS_PK i GetPrint-begäran för att skriva ut atlasblad
Den nya GetPrint-parametern tar emot en eller flera primärnycklar, separerade med kommatecken, för de atlasblad som ska skrivas ut.

En sådan begäran kan se ut så här:

    https://yourserver.name/path/to/qgisproject?SERVICE=WMS&REQUEST=GetPrint
    &TEMPLATE=A4&FORMAT=pdf&ATLAS_PK=1,3,7
    
Det går också att ange en asterisk (\*) för ATLAS_PK för att begära alla objekt i en atlas. För att skydda servern mot alltför stora begäranden går det att ange ett högsta antal objekt per begäran (se skärmbilden).

Eftersom klienter kanske inte vet vilken mall som har en atlas och vilka attribut som är täckningslagrets primärnyckel lägger funktionen även till den informationen i WMS-tjänstens GetProjectSettings-svar.

![bild24](images/entries/6a4648e447531099dfd8d5e113c2a79c8420df06.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Den här funktionen utvecklades av Marco Hugentobler
### Funktion: Konfiguration av WMTS-plattmatriser
I QGIS Server 3.4 lades ett WMTS-API till som beräknar plattmatriserna, utom för EPSG:3857 och EPSG:4326.

Ändringen gör det möjligt att välja vilka plattmatriser som ska användas i projektet och att konfigurera övre vänstra hörnet och plattmatrisens sista nivå. För EPSG:3857 och EPSG:4326 kan användaren endast välja plattmatrisernas sista nivå.

Den här funktionen finansierades av Ifremer

Den här funktionen utvecklades av 3liz
### Funktion: Lägg till JSON-format för WMS-begäran GetFeatureInfo
Med den nya funktionen kan parametern FORMAT för WMS-tjänstens GetFeatureInfo ha värdena 'application/json' eller 'application/geo+json'. Dokumentet som servern returnerar ser då ut ungefär så här:

    {"type": "FeatureCollection",
        "features":[
        {
           "type":"Feature",
           "id":"testlayer",
           "geometry":
           {"type": "Point", "coordinates": [913204.9128, 5606011.4565]},
           "properties":{
               "id":3,
               "name":"three",
               "utf8nameè":"three"
           }
        }]
    }
    
Funktionen finansierades av [Veolia](https://www.veolia.com)

Funktionen utvecklades av [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Insticksmoduler
### Funktion: DB Manager får knappar för att läsa in och spara en extern SQL-fil
De nya knapparna låter användaren läsa in och spara frågan i en extern SQL-fil.

![bild25](images/entries/7d8fbe3054bd3d8b311d26d9343a20041f3fb809.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Programmerbarhet
### Funktion: Ny klass, QgsExifTools
Innehåller verktyg för att hämta och ange en bilds geotagg.

Att arbeta med geotaggar har hittills varit krångligt och pilligt. Det kräver antingen tolkning av utdata från kommandoradsverktyg eller beroenden till ovanliga Python-bibliotek som inte finns överallt och som på vissa plattformar är svåra att installera och få att fungera korrekt.

Med den här klassen har vi stabila metoder för att hämta och ange geotaggar som finns tillgängliga överallt och kan användas säkert av insticksmoduler och skript.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Iterera över delarna i en QgsGeometry
Det nya PyQGIS-API:t gör det enkelt att iterera över alla delar av en geometri oavsett geometrityp. T.ex.

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
      print(part.asWkt())
    
    geometry = QgsGeometry.fromWkt( 'LineString( 0 0, 10 10 )' )
    for part in geometry.parts():
      print(part.asWkt())
    
Två iteratorer finns tillgängliga. QgsGeometry.parts() ger en icke-konstant iterator som låter dig ändra delarna på plats:

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
       part.transform(ct)
    
För en konstant iteration ger .const_parts() en konstant iterator som inte kan ändra delarna men undviker att frikoppla och klona QgsGeometry, vilket kan vara kostsamt

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.const_parts():
       print(part.x())
    
Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrat PyQGIS-API för QgsLineString
Flera användbara tillägg har gjorts till QgsLineString-API:t:
- len(QgsCurve) returnerar antalet punkter i kurvan
- utlöser IndexError när pointN, xAt, yAt, zAt, mAt, setXAt, setYAt, setMAt eller setZAt anropas med ogiltiga hörnindex
- Lägg till hämtning med \[\] för enskilda vertex, exempelvis returnerar ls\[0\] QgsPoint(\...)
- Lägg till tilldelning med \[\] för att ange enskilda befintliga vertex, exempelvis ls\[1\] = QgsPoint(1,2)
- Lägg till stöd för del för att ta bort noder, exempelvis tar del ls\\[1\\] bort den andra noden

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrat PyQGIS-API för geometrisamlingar
PyQGIS-API:t för arbete med geometrisamlingar har förbättrats:
- Ett anrop till removeGeometry med ett ogiltigt index utlöser nu IndexError
- Ett anrop till collection\[0\] returnerar den första geometrin i samlingen, collection\[1\] den andra och så vidare. Negativa index räknas från slutet, så collection\[-1\] returnerar den sista geometrin i samlingen.
- Geometrier kan tas bort genom att anropa `del collection[1]` för att ta bort den andra geometrin. Negativa index stöds också och räknas från samlingens slut.

Dessutom kan du nu enkelt iterera över samlingens geometrier, vilket möjliggör den här typen av kod:

    gc = QgsGeometryCollection()
    gc.fromWkt('GeometryCollection( Point(1 2), Point(11 12), LineString(33 34, 44 45))')
    for part in gc:
      print(part.asWkt())
    
Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Enklare skapande av Processing-algoritmer med dekoratorn \@alg
Gör det möjligt att definiera bearbetningsskript på följande sätt utan att implementera en egen klass:

from qgis.processing import alg

| \@alg(name=\"test2\", label=\"test 2\", group=\"test\", groupid=\"test\") | \@alg.input(type=alg.STRING, name=\"IN1\", label=\"In string\") | \@alg.input(type=str, name=\"IN2\", label=\"In string 1\", optional=True) | \@alg.input(type=str, name=\"IN3\", label=\"In string 2\") | \@alg.input(type=alg.SINK, name=\"SINK\", label=\"Sink it!\") | \@alg.output(type=str, name=\"OUT\", label=\"WAT\") | \@alg.output(type=alg.MAPLAYER, name=\"OUT2\", label=\"WAT\") | \@alg.output(type=alg.VECTOR_LAYER, name=\"VECTOR_LAYER\", label=\"WAT\") | def testalg(instance, parms, context, feedback, inputs): | \"\"\" | This is a test function that does stuff | \"\"\" | feedback.pushInfo(\"We got these inputs!!\") | feedback.pushInfo(inputs\[\'IN1\'\]) | feedback.pushInfo(inputs\[\'IN2\'\]) | feedback.pushInfo(inputs\[\'IN3\'\]) | return { | \"OUT2\": \"wat\" | }

Den här funktionen utvecklades av Nathan Woodrow
### Funktion: Blockerande (icke-asynkrona) nätverksbegäranden
Ett nytt PyQGIS-API har lagts till för att utföra SÄKRA blockerande begäranden. Det är trådsäkert och har fullt stöd för QGIS proxy- och autentiseringsinställningar.

    reply = QgsNetworkAccessManager.blockingGet(...)
    reply = QgsNetworkAccessManager.blockingPut(...)
    
Det här API:t bör användas när en blockerande nätverksbegäran behövs. Till skillnad från implementationer som förlitar sig på QApplication::processEvents() eller skapar en QEventLoop är klassen helt trådsäker och kan användas utan problem på både huvudtråden och bakgrundstrådar.

Omdirigeringar hanteras automatiskt av klassen.

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Egna giltighetskontroller vid layoutexport
Se <https://north-road.com/2019/01/14/on-custom-layout-checks-in-qgis-3-6-and-how-they-can-do-your-work-for-you/>

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: API för beräkning av geodetiska linjer
Ett nytt PyQGIS-API för beräkning av geodetiska linjer, det vill säga kortaste avståndet på en ellipsoid, har lagts till i QgsDistanceArea. Det använder det väl etablerade biblioteket geographiclib för geodetiska beräkningar.
- QgsDistanceArea.geodesicLine : beräknar den geodetiska linjen mellan två punkter
- QgsDistanceArea.latitudeGeodesicCrossesAntimeridian beräknar den latitud där den geodetiska linjen mellan två punkter korsar antimeridianen
- QgsDistanceArea.splitGeometryAtAntimeridian : delar en (multi)linjesträng vid antimeridianen och använder geodetiska linjer för att beräkna den exakta delningspunkten på antimeridianen

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny klass, QgsQuadrilateral
QgsRectangle stöder inte orientering eller Z eftersom dess uppgift är att beskriva utbredningen. Den nya klassen QgsQuadrilateral hanterar polygoner med fyra noder. Till en början stöds bara rektanglar, men fler former kan läggas till senare.

Omstruktureringen förenklar kartverktygen och gör det möjligt att använda klassen QgsQuadrilateral i andra verktyg.

Dessutom förbättrar den hanteringen av Z för rektanglar som skapas från tre punkter. I dag används det första Z-värdet. Nu behåller punkterna sina Z-värden och den fjärde punkten projiceras på planet.

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## 3D-funktioner
### Funktion: Terrängskuggning
De nya alternativen styr terrängens återgivning på följande sätt: Utan skuggning bestäms terrängens färg enbart av karttexturen. Med skuggning används Phongs skuggningsmodell utifrån karttexturen, terrängens normalvektor, scenens ljuskällor samt terrängmaterialets omgivnings- och spegelfärger och glansighet

Terrängen kan också skuggas med ett förinställt karttema.

Den här funktionen utvecklades av Martin Dobias (Lutra Consulting)
### Funktion: Konfiguration av ljuskällor i 3D-kartscener
Funktionen lägger till ett avsnitt för att definiera punktljus i 3D-scener. Upp till åtta ljuskällor stöds på grund av en begränsning i materialimplementationen. För varje ljuskälla kan position, intensitet, färg och avtagande anges.

Den här funktionen utvecklades av Martin Dobias (Lutra Consulting)
### Funktion: Regelbaserad 3D-återgivare
![bild26](images/entries/0825fbe986d774f7f2d5a0bdfdbc2487453ef49c.png.400x300_q85_crop.webp)

Den här funktionen finansierades av QGIS community

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Stöd för mesh-lager (ytor) i 3D
Med den här funktionen kan du använda mesh-lager i en 3D-scen,

![bild27](images/entries/82a388b33e8fb96df43fb32b9bc5ef013be0459c.jpg.400x300_q85_crop.webp)

Den här funktionen finansierades av Lutra Consulting

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Viktiga rättningar
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server: WFS-problem med parametern EXP_FILTER | [#20927](https://issues.qgis.org/issues/20927) | [PR #8924](https://github.com/qgis/QGIS/pull/8924) | Klart |
| GetFeatureInfo-svar är tomt för en underordnad relationstabell i QGIS Server 3 | [#20801](https://issues.qgis.org/issues/20801) | Kan inte återskapas med 3.5 |  |
| QGIS Server WFS DescribeFeatureType följer inte parametern TYPENAME | [#20198](https://issues.qgis.org/issues/20198) | [PR #8948](https://github.com/qgis/QGIS/pull/8948) | Klart |
| QGIS Server 3.4 kan inte nollställa numeriska fält med WFS Update | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Klart |
| WFS-leverantören visar numeriska NULL-fält som 0 i stället för NULL | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Klart |
| OWS-projekttiteln i projektegenskaperna kan inte lämnas tom | inte rapporterat | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Klart |
| Värderelation i formulär baserad på WFS-lager | [#21077](https://issues.qgis.org/issues/21077) | [PR #8970](https://github.com/qgis/QGIS/pull/8970) | Klart |
| Knapparnas placering i dialogrutan för hantering av databasstilar | [#21068](https://issues.qgis.org/issues/21068) | [PR #8971](https://github.com/qgis/QGIS/pull/8971) | Klart |
| Rasterkalkylatorn i bearbetning fungerar inte med rastret Aspect | [#21011](https://issues.qgis.org/issues/21011) | Kan inte återskapas med 3.5 |  |
| Fel när KML-sidan på nätverket öppnades. Servern stöder inte intervallhämtning! | [#21091](https://issues.qgis.org/issues/21091) | [PR #8985](https://github.com/qgis/QGIS/pull/8985) | Klart |
| Det går inte att lägga till ett virtuellt fält eller uppdatera ett befintligt fält i ett WFS-lager med fältkalkylatorn | [#21086](https://issues.qgis.org/issues/21086) | [PR #8990](https://github.com/qgis/QGIS/pull/8990) | Klart |
| Ogiltig datakälla när shapefiler öppnas från en ZIP-fil | [#21097](https://issues.qgis.org/issues/21097) | Kan inte återskapas med 3.5 |  |
| SpatiaLite: Redigering av tabell i DB Manager fungerar inte i master-versionen. Fel: ingen sådan tabell: pg_description | [#21151](https://issues.qgis.org/issues/21151) | [PR #9086](https://github.com/qgis/QGIS/pull/9086) | Ej tillämpligt |
| Ett lager med avgränsad text sparar en absolut sökväg när projektet använder relativa sökvägar | [#21150](https://issues.qgis.org/issues/21150) | [PR #9099](https://github.com/qgis/QGIS/pull/9099) | Klart |
| Fältkalkylatorn läser inte in värden för GeoPackage-filer med blanksteg eller bindestreck i fältnamnen | [#21100](https://issues.qgis.org/issues/21100) | [PR #9071](https://github.com/qgis/QGIS/pull/9071) | Klart |
| Det går inte att öppna objektformuläret när primärnyckeln för ett SpatiaLite-lager har skapats som text | [#21176](https://issues.qgis.org/issues/21176) | [PR \#](https://issues.qgis.org/projects/qgis/repository/revisions/7f61dc495491752fd26c7f3bad56adc1f8950e3f) | Nej (uppskjutet) |
| När ett GeoPackage-lager byter namn i DB Manager uppdateras inte värdena för f_table_name i tabellen layer_styles eller utlösarna | [#21227](https://issues.qgis.org/issues/21227) | [PR #9164](https://github.com/qgis/QGIS/pull/9164) | Inte möjligt eftersom det bygger på den nya namnbytesfunktionen i bläddraren |
| Lageregenskaper \> Läs in stil \> Från databas \> 'Andra stilar \...' \> Kolumnen Beskrivning innehåller namnet men ska innehålla beskrivningen (det är ett GeoPackage-lager) | [#21254](https://issues.qgis.org/issues/21254) | [PR #9170](https://github.com/qgis/QGIS/pull/9170) | Klart |
| Kommentarer i SQL-frågor i DB Manager gör att frågan inte fungerar | [#21271](https://issues.qgis.org/issues/21271) | [PR #9180](https://github.com/qgis/QGIS/pull/9180) | Ej tillämpligt |
| Fel med Else-poster i regelbaserad stil | [#21281](https://issues.qgis.org/issues/21281) | [PR #9181](https://github.com/qgis/QGIS/pull/9181) | Klart |
| GetFeatureInfo skickar inte geometri när det har angetts i projektet | [#21172](https://issues.qgis.org/issues/21172) | Kan inte återskapas med 3.5 | Ej tillämpligt |
| Geometrikontrollen kraschar | [#21259](https://issues.qgis.org/issues/21259) | [PR #9191](https://github.com/qgis/QGIS/pull/9191) | Klart |
| QGIS kraschar när createInstance() använder fel konstruktor i en underklass till QgsProcessingAlgorithm | [#21270](https://issues.qgis.org/issues/21270) | [PR #9193](https://github.com/qgis/QGIS/pull/9193) | Klart |
| Det går mycket långsamt att klistra in objekt | [#21305](https://issues.qgis.org/issues/21305) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nej (uppskjutet) |
| Objektformulären visar inte längre meddelanden om begränsningar | [#21266](https://issues.qgis.org/issues/21266) | Stängt som ogiltigt efter flera tester och samtal med Giovanni Manghi | Ej tillämpligt |
| OGR-leverantören returnerar en tom mängd för GPKG uniqueValues(0) | [#21311](https://issues.qgis.org/issues/21311) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nej (uppskjutet) |
| ”Standardvärde” tillämpas inte när objekt klistras in | [#21304](https://issues.qgis.org/issues/21304) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nej (uppskjutet) |
| PostGIS: mycket märkbar fördröjning när attributtabellen öppnas om den har många kolumner | [#21303](https://issues.qgis.org/issues/21303) | [PR #9219](https://github.com/qgis/QGIS/pull/9219) | Nej (uppskjutet) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| En viktig parameter saknas i gdal buildvrt | [#20586](https://issues.qgis.org/issues/20586) | [PR #8927](https://github.com/qgis/QGIS/pull/8927) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| gdal:warpreproject saknar den gamla parametern 'extra' | [#20721](https://issues.qgis.org/issues/20721) | [PR #8930](https://github.com/qgis/QGIS/pull/8930) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| Punkter inuti polygoner | [#20798](https://issues.qgis.org/issues/20798) | Kan inte återskapas med 3.5 |  |
| IDW-interpolering på CSV-punktlager fungerar inte | [#20490](https://issues.qgis.org/issues/20490) | [PR #8942](https://github.com/qgis/QGIS/pull/8942) | [PR #8947](https://github.com/qgis/QGIS/pull/8947) |
| \[Processing\] Algoritmen för fältkalkylatorn använder inte det valda lagret som standardindata | [#19686](https://issues.qgis.org/issues/19686) | [PR #8945](https://github.com/qgis/QGIS/pull/8945) | [PR #8949](https://github.com/qgis/QGIS/pull/8949) |
| v.surf.rst FUNGERAR INTE I QGIS 3.2.0 BONN | [#19472](https://issues.qgis.org/issues/19472) | [PR #8959](https://github.com/qgis/QGIS/pull/8959) | [Direkt ändring](https://github.com/qgis/QGIS/commit/c2465fc4a66425c296ffedb491d220a3db8ba453) |
| SVM-klassificering, SupportVectorMachineClassification (OpenCV) – vektorfält | [#20796](https://issues.qgis.org/issues/20796) | [PR #8960](https://github.com/qgis/QGIS/pull/8960) | [Direkt ändring](https://github.com/qgis/QGIS/commit/e0a8de477b04a6aa355d934c25ba37257bc63584) |
| GDAL/OGR:s sammanslagningsalgoritm fungerar inte korrekt med punkt- och multipunktlager | [#20025](https://issues.qgis.org/issues/20025) | [PR #8972](https://github.com/qgis/QGIS/pull/8972) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Verktyget Bygg virtuell vektor: den skapade filen läses inte in korrekt | [#14374](https://issues.qgis.org/issues/14374) | Kan inte återskapas med 3.5 |  |
| Algoritmen ”Convert map to raster” exporterar inte med genomskinlig bakgrund trots att alternativet är valt | [#19866](https://issues.qgis.org/issues/19866) | [PR #8965](https://github.com/qgis/QGIS/pull/8965) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| \[GUI\] Inaktivera redigeringsverktygen när inget lager är valt eller tillgängligt eller när det valda lagret inte är i redigeringsläge | [#18141](https://issues.qgis.org/issues/18141) | [Direkt ändring](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Direkt ändring](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| ”Add Rectangle From 3 Points” är aktiverat i ett nytt projekt | [#20333](https://issues.qgis.org/issues/20333) | [Direkt ändring](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Direkt ändring](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| Bearbetningsalgoritmen v.buffer misslyckas när alternativet ”Name of column to use for buffer distances” används. | [#19377](https://issues.qgis.org/issues/19377) | [PR #8973](https://github.com/qgis/QGIS/pull/8973) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Problem med URL:er som ska undantas i nätverksinställningarna | [#20933](https://issues.qgis.org/issues/20933) | [PR #8995](https://github.com/qgis/QGIS/pull/8995) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Decimaler avkortas i rasterdatamängdens pixelstorlek | [#21023](https://issues.qgis.org/issues/21023) | [PR #8996](https://github.com/qgis/QGIS/pull/8996) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Egenskaper för inbäddade lagerstilar och etiketter kan ändras i lagerstilspanelen | [#16339](https://issues.qgis.org/issues/16339) | [PR #9006](https://github.com/qgis/QGIS/pull/9006) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Processing: Vissa verktyg följer inte inställningen ”standardfiländelse för utdatalager med vektorer” | [#20557](https://issues.qgis.org/issues/20557) | [PR #8997](https://github.com/qgis/QGIS/pull/8997) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Det går inte att stoppa en körande GDAL-algoritm | [#20441](https://issues.qgis.org/issues/20441) | [PR #9026](https://github.com/qgis/QGIS/pull/9026) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Lägg till alternativ för att styra export av objekt utan kategorier i GRASS-algoritmer i Bearbetning | inte rapporterat | [PR #9003](https://github.com/qgis/QGIS/pull/9003) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Bearbetning: v.net-verktygen (GRASS) ger tomma utdata | [#19904](https://issues.qgis.org/issues/19904) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| HTML-utdata från v.net.salesman sequence | [#21142](https://issues.qgis.org/issues/21142) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Algoritmerna v.net.report och v.net.nreport misslyckades | inte rapporterat | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Det går inte att lägga till WCS – ogiltig WCS-begäran | [#21045](https://issues.qgis.org/issues/21045) | [PR #9005](https://github.com/qgis/QGIS/pull/9005) | [PR #9098](https://github.com/qgis/QGIS/pull/9098) |
| GeoNode API-begäranden kräver robustare tolkning av delversionsnummer | [#21093](https://issues.qgis.org/issues/21093) | [PR #9117](https://github.com/qgis/QGIS/pull/9117) | [PR #9141](https://github.com/qgis/QGIS/pull/9141) |
| Kryssrutor och inställning av flaggor i Python i Ubuntu | [#20910](https://issues.qgis.org/issues/20910) | Kan inte återskapas med 3.5 |  |
| SAGA OpenCV och bearbetningsverktyg | [#19540](https://issues.qgis.org/issues/19540) | Kan inte återskapas med 3.5 |  |
| Fel vid kopiering av poster mellan tabeller | [#21154](https://issues.qgis.org/issues/21154) | [PR #9065](https://github.com/qgis/QGIS/pull/9065) | [PR #9185](https://github.com/qgis/QGIS/pull/9185) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Den här funktionen utvecklades av Alexander Bruy
### Funktion: Felrättningar av Jürgen Fischer
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Det går inte att ange bokstaven ”N” i attributtabellen | [#21019](https://issues.qgis.org/issues/21019) | [Direkt ändring](https://github.com/qgis/QGIS/commit/99904f1f5e7b86a92f3ff50132fd89750fe858e7) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3d4c6c4e3f3f270d46a419787eb20bd02f8e16d3) |
| Redigering av Oracle Spatial-vy i QGIS | [#20109](https://issues.qgis.org/issues/20109) | [Direkt ändring](https://github.com/qgis/QGIS/commit/855b3b4e26377647de5c5f9d38485f9f00bc9257) | [Direkt ändring](https://github.com/qgis/QGIS/commit/1b6329c3c03a07e46d9b1c53ccd7bc3b42b3b247) |
| Kodningen CP949 (koreanska) saknas i menyn Exportera projekt till DXF | [#20838](https://issues.qgis.org/issues/20838) | [Direkt ändring](https://github.com/qgis/QGIS/commit/4e74c8b5480ac28aabc3c0b3eba2609d1a762e8a) | [Direkt ändring](https://github.com/qgis/QGIS/commit/c7a6b773f2a557b4f2082d0ef114edcd043def74) |
| Stöd för WEBP i GeoPackage-raster | [#21083](https://issues.qgis.org/issues/21083) |  |  |
| GRASS-algoritmer fungerar inte från Processing-verktygslådan (problem med katalogen grass-7.7.svn) | [#21114](https://issues.qgis.org/issues/21114) | [Direkt ändring](https://github.com/qgis/QGIS/commit/febbc4f0b9e6f1e1c74c18bcb117148d6587ff87) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3221b1c83fc00d4f292b2b767a27e4bfcef0f88b) |
| Fixa hjälpen för substr | [#21192](https://issues.qgis.org/issues/21192) | [Direkt ändring](https://github.com/qgis/QGIS/commit/2bed7ab0018696dba76d2c8053d22633a271486e) | [Direkt ändring](https://github.com/qgis/QGIS/commit/eb8e36c27dad5413936218893393031e7d0a9915) |
| \\[OSGeo4W\\] Innan med spatialindex 1.9 | Rättning i spatialindex | [Direkt ändring](https://github.com/qgis/QGIS/commit/29d44964529defd0aac94c89e747eee095a89f3a) | [Direkt ändring](https://github.com/qgis/QGIS/commit/af723c4942427fdce5b935560abd242c5c90ef0a) |
| OSGeo4W: rätta b6293f23c8c | [#21210](https://issues.qgis.org/issues/21210) | [Direkt ändring](https://github.com/qgis/QGIS/commit/eea4eda6a35f1a06f84f198249b51b169144c46f) |  |
| Expandera ZipItem i förgrunden | [#21268](https://issues.qgis.org/issues/21268) | [Direkt ändring](https://github.com/qgis/QGIS/commit/407adc761ebe224a2d72df65551cdcf2addf1735) |  |
| DWG-import: fånga feltolkning av splines | [#20392](https://issues.qgis.org/issues/20392) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3aa2d9ff9bc673a6c11456524bb7bfb6532556a7) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: stöd för DXF-kodning | [#15999](https://issues.qgis.org/issues/15999) | [Direkt ändring](https://github.com/qgis/QGIS/commit/e1562a7f1339952be186e924bf96241ce2d826bd) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: framtvinga kontinuitet för polylinjer och skrafferingar/ringar | [#21330](https://issues.qgis.org/issues/21330) | [Direkt ändring](https://github.com/qgis/QGIS/commit/b8c727f1d293b64d80c6d1cf29107e0477af3d42) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG/DXF-import: rätta vinkel- och justeringshanteringen för (m)texter | [#21330](https://issues.qgis.org/issues/21330) | [Direkt ändring](https://github.com/qgis/QGIS/commit/92e7faab665d1853191227c8aeb6c13a04c43537) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: rätta undantag | [#21177](https://issues.qgis.org/issues/21177) | [Direkt ändring](https://github.com/qgis/QGIS/commit/355deb5905861f263ae7bb03d2bc6fcea4ce5096) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: stöd för nästlade block | [#20392](https://issues.qgis.org/issues/20392) | [Direkt ändring](https://github.com/qgis/QGIS/commit/d84c34e0b0ca3586543604a600f939c9024ca99a) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: hantera felaktig tolkning av skraffering | [#20392](https://issues.qgis.org/issues/20392) | [Direkt ändring](https://github.com/qgis/QGIS/commit/fd15c3e5b6253c2898dd23dd561121ac1874396c) | [Direkt ändring](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DXF-export: rätta skalningen av SVG | inte i Redmine | [Direkt ändring](https://github.com/qgis/QGIS/commit/4b55dbef0b60349c74e40d9fd0109f33bca19510) | [Direkt ändring](https://github.com/qgis/QGIS/commit/23c01de492546e119d5c1c98f97694f470dbd817) |
| DXF-export: rätta utdata för slutna 3D-polylinjer | [#20242](https://issues.qgis.org/issues/20242) | [Direkt ändring](https://github.com/qgis/QGIS/commit/56ec47328b9e24951b51c00144221c95f88c6c83) | [Direkt ändring](https://github.com/qgis/QGIS/commit/db823175cf5c89bc066621e34a8d922c2f80eb87) |
| DXF-export: Etikettera inte osynliga objekt | [#19604](https://issues.qgis.org/issues/19604) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c389fad1ad0396cf9914dedc8d2e9a9c303cd8f8) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/87c9e18e5677d0d6e2c43d7ecb36afab84ff31fb) |
| Stöd för polylinjebredd och generell linjebredd | [#21330](https://issues.qgis.org/issues/21330) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/6bf2d9d4500977c65630add31bb2246f063e20e8) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c10969e562eda37c0cb78d3ec6db4c1cd68b1106) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Jürgen Fischer](https://www.norbit.de/)
### Funktion: Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Krasch när ett befintligt fält läggs till i ett vektorlager | [#18954](https://issues.qgis.org/issues/18954) | [PR #8982](https://github.com/qgis/QGIS/pull/8982) | [PR #9042](https://github.com/qgis/QGIS/pull/9042) |
| Färgstaplar i färgväljaren återges med överlappande ränder \[MAC\] | [#15984](https://issues.qgis.org/issues/15984) | [PR #9009](https://github.com/qgis/QGIS/pull/9009) | [PR #9020](https://github.com/qgis/QGIS/pull/9020) |
| Det går inte att byta namn på en lagerstil från stilpanelen | [#17652](https://issues.qgis.org/issues/17652) | [PR #9021](https://github.com/qgis/QGIS/pull/9021) | [PR #9041](https://github.com/qgis/QGIS/pull/9041) |
| ODS-tabeller läses inte in korrekt i QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | Uppströms: <https://github.com/OSGeo/gdal/issues/1243> |  |
| QGIS 3.4.2 kraschar i QgsApplication.initQgis() på Mac | [#20712](https://issues.qgis.org/issues/20712) | Kan inte återskapas med 3.5 |  |
| QGIS låser sig i macOS 10.14 när det startas via Launch Services (fungerar från terminalen) | [#20381](https://issues.qgis.org/issues/20381) | Orsakas av Qt 5.11 i det officiella macOS-paketet. Paketen måste återskapas med Qt 5.12 |  |
| 32-bitars geotiff med flyttal visas som svart. Fungerade i 2.18 och 3.0 men inte i 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [PR #9035](https://github.com/qgis/QGIS/pull/9035) | [PR #9056](https://github.com/qgis/QGIS/pull/9056) |
| Python-fel när GRASS 7.6-verktyg körs i Bearbetning på macOS | [#21269](https://issues.qgis.org/issues/21269) | Problem i det officiella macOS-paketet, en tillfällig lösning eller rättning föreslås i kommentaren |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.4 kraschar reproducerbart i viloläge | [#20581](https://issues.qgis.org/issues/20581) | [PR #8988](https://github.com/qgis/QGIS/pull/8988) och [PR #9019](https://github.com/qgis/QGIS/pull/9019) | [PR #9027](https://github.com/qgis/QGIS/pull/9027) och [direkt ändring](https://github.com/qgis/QGIS/commit/9ea7f1efa44c47d4070a1623b18059014e658017) |
| Krasch i Processing\....qgis:snapgeometries | [#18497](https://issues.qgis.org/issues/18497) | [PR #8966](https://github.com/qgis/QGIS/pull/8966) | [PR #9010](https://github.com/qgis/QGIS/pull/9010) |
| QgsExternalResourceWidgetWrapper kraschar | [#20140](https://issues.qgis.org/issues/20140) | Dubblett |  |
| Krasch när ett vektorlager med referenssystem 4326 redigeras och omprojiceras till 3857 | [#19579](https://issues.qgis.org/issues/19579) | [Föreslog en PR för libspatialindex](https://github.com/libspatialindex/libspatialindex/pull/126) |  |
| Det går inte att lägga till nya objekt i PostGIS när attributfönstret visas | [#20523](https://issues.qgis.org/issues/20523) | Fungerar för mig |  |
| Det går inte att ta bort ett villkor från ett fält när det har sparats | [#20516](https://issues.qgis.org/issues/20516) | [PR #9032](https://github.com/qgis/QGIS/pull/9032) | [PR #9229](https://github.com/qgis/QGIS/pull/9229) |
| QGIS 3.5 läser inte in eller sparar flerdimensionella arrayer korrekt i PostGIS-lager | [#20872](https://issues.qgis.org/issues/20872) | [PR #9048](https://github.com/qgis/QGIS/pull/9048) | Att göra |
| Problem med uppdatering av attributtabellen när objekt tas bort från en shapefil | [#18421](https://issues.qgis.org/issues/18421) | [PR #9152](https://github.com/qgis/QGIS/pull/9152) | [PR #9214](https://github.com/qgis/QGIS/pull/9214) |
| Problem med featureid för QgsVectorLayer från SpatiaLite | [#20633](https://issues.qgis.org/issues/20633) | Fungerar i 3.5 och 3.4-grenen (inte i 3.4.4) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Julien Cabieces](https://oslandia.com/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Verktygstipset för fästning fungerar inte när verktyget Avancerad digitalisering är aktiverat | [#18441](https://issues.qgis.org/issues/18441) | Kan inte återskapas med 3.5 |  |
| Ta bort gamla inställningar för nodmarkörer | [#17366](https://issues.qgis.org/issues/17366) | Fungerar som avsett |  |
| Alternativ för fästning i meter avrundas till heltal | [#20829](https://issues.qgis.org/issues/20829) | [PR #9168](https://github.com/qgis/QGIS/pull/9168) |  |
| Lägg till möjlighet att returnera en SHP-fil om OGR inte har kompilerats med stöd för GPKG | inte rapporterat | [PR #9037](https://github.com/qgis/QGIS/pull/9037) |  |
| Rätta qgsRound för negativa tal | [#20861](https://issues.qgis.org/issues/20861) | [PR #9030](https://github.com/qgis/QGIS/pull/9030) och [PR #9025](https://github.com/qgis/QGIS/pull/9025) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/)
### Funktion: Felrättningar av Victor Olaya
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Algoritmen Skapa rutnät: problem med referenspunkten vid beräkning av Y-koordinater | [#20966](https://issues.qgis.org/issues/20966) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/e3516ab1b46137db36f3b7dbf4e4f2ee2df1eb70) |  |
| Fel i bearbetningsmodellredigeraren | [#20609](https://issues.qgis.org/issues/20609) | Inte längre ett problem. Kan inte återskapas. Ärendet stängdes av den ursprungliga rapportören |  |
| Tillåt inte filindata för tabeller eller vektorlager om det finns beroende fält | [#21055](https://issues.qgis.org/issues/21055) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/6eaa511eed775ce36328a3e1465c32dfb82507aa) |  |
| Inaktivering eller avinstallation av en insticksmodul ger Python-fel när en bearbetningsmodell redigeras | [#19607](https://issues.qgis.org/issues/19607) | [PR #8957](https://github.com/qgis/QGIS/pull/8957) |  |
| PostGIS-databasväljaren för utdata listar inte scheman i den valda databasen | [#21099](https://issues.qgis.org/issues/21099) | [PR #9004](https://github.com/qgis/QGIS/pull/9004) |  |
| Regression: Bearbetningsmodellernas utdata tilldelas inte de angivna stilarna | [#20573](https://issues.qgis.org/issues/20573) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/eb47288fac06692748c7017f6f125a1fc66e9561) |  |
| QGIS 3: SagaUtils.py misslyckas när kommandot innehåller icke-latinska tecken | [#18617](https://issues.qgis.org/issues/18617) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[Processing\] Felaktig hantering av språkinställningar i sökvägen till utdata | [#19351](https://issues.qgis.org/issues/19351) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[Processing\] SAGA-algoritmer kan inte skapa andra utdataformat än SHP | [#21089](https://issues.qgis.org/issues/21089) | [PR #9002](https://github.com/qgis/QGIS/pull/9002) |  |
| Utbredningsväljaren visar lager utan rumslig komponent (tabeller utan geometri) | [#21129](https://issues.qgis.org/issues/21129) | [PR #9034](https://github.com/qgis/QGIS/pull/9034) (uppdaterad av Nyall i [PR #9038](https://github.com/qgis/QGIS/pull/9038)) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Den här funktionen utvecklades av Victor Olaya
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| 32-bitars geotiff med flyttal visas som svart. Fungerade i 2.18 och 3.0 men inte i 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [Ändring i GDAL:s huvudgren](https://github.com/OSGeo/gdal/commit/e261b7ff4fa15e762f7f3a73ff3dbc965181d991) och [ändring i GDAL 2.4](https://github.com/OSGeo/gdal/commit/0a3d241f96e83b86073efc86b51376c7cd5f6e4f) | - |
| ODS-tabeller läses inte in korrekt i QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | [Ändring i GDAL:s huvudgren](https://github.com/OSGeo/gdal/commit/ee6278f8dd1be7064db87be87fe31fa8943730ec) och [ändring i GDAL 2.4](https://github.com/OSGeo/gdal/commit/4e84cd44868e3b91def41057b7adf28767b4c273) | - |
| Attributen i attributtabellen stämmer inte med attributen i identifieringsresultaten eller etiketterna för ett WFS-lager | [#20865](https://issues.qgis.org/issues/20865) | [PR #9105](https://github.com/qgis/QGIS/pull/9105) | [PR #9113](https://github.com/qgis/QGIS/pull/9113) |
| Fel vid inläsning av KML | [#20173](https://issues.qgis.org/issues/20173) | [Ändring i GDAL:s huvudgren](https://github.com/OSGeo/gdal/commit/467b088edd18f90744bccac9ff6d83a6a5d92d93) och [ändring i GDAL 2.4](https://github.com/OSGeo/gdal/commit/ec4bd32cd591b672274383f7c06da1d58a2a3500) | - |
| Zooma till lager reagerar inte på filtrerade WFS-lager | [#20742](https://issues.qgis.org/issues/20742) | [PR #9118](https://github.com/qgis/QGIS/pull/9118) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/8834ec78207c091175cb0f48b518b6d2988f337d) |
| Bearbetningstiden för GeoJSON är tio gånger längre i 3.4 | [#21085](https://issues.qgis.org/issues/21085) | [Ändring i GDAL:s huvudgren](https://github.com/OSGeo/gdal/commit/bd668db37eb6f176226ebbe7efe34cfac86a3cf6a) och [ändring i GDAL 2.4](https://github.com/OSGeo/gdal/commit/d6c38adfa28f75da0630f3e3ac26dbb501fc361e) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Felrättningar av Martin Dobias
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[nodverktyget\] Åtgärda problemet med att dolda lager kan redigeras | [#18434](https://issues.qgis.org/issues/18434) | [PR #8992](https://github.com/qgis/QGIS/pull/8992) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/2ad47198c446a1f541dca195439bb432da0dce6a) |
| \\[vertexverktyget\\] Åtgärda tillägg av noder till polygonens första segment | [#20774](https://issues.qgis.org/issues/20774) | [PR #9024](https://github.com/qgis/QGIS/pull/9024) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/4423caff0994de64185fcc7b3acb5058ca047c14) |
| \[vertexverktyget\] Missvisande meddelande när alla noder i en ring eller del tas bort | [#17754](https://issues.qgis.org/issues/17754) | Inte rättat! Kräver en ganska omfattande rättning |  |
| \[vertexverktyget\] Förbättra högerklicksbeteendet vid val av låst objekt | Ej tillämpligt | [PR #9052](https://github.com/qgis/QGIS/pull/9052) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Högerklick för att växla mellan redigerbara objekt | Ej tillämpligt | [PR #9087](https://github.com/qgis/QGIS/pull/9087) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Små förbättringar av användarupplevelsen | Ej tillämpligt | [PR #9116](https://github.com/qgis/QGIS/pull/9116) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Två ytterligare förbättringar av användarupplevelsen | Ej tillämpligt | [PR #9130](https://github.com/qgis/QGIS/pull/9130) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Några fler förbättringar av användarupplevelsen | [#21283](https://issues.qgis.org/issues/21283) | [PR #9222](https://github.com/qgis/QGIS/pull/9222) | [PR #9227](https://github.com/qgis/QGIS/pull/9227) |

Funktionen finansierades av [QGIS user group Germany](https://www.qgis.de/)

Funktionen utvecklades av [Martin Dobias](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[postgis\] Åtgärda skapandet av nya lager med böjd geometrityp och stöd för Z/M | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/07746dbc0e5b34e31e85e944fc6f53113721a696) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/a61abe5bb3b4c1b633f2f76b69a7f274abeb33d3) |
| \[kategoriserad\] Åtgärda tomma lager vid användning av kategoriserad återgivare | [#21188](https://issues.qgis.org/issues/21188) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7714bfbfbe6acec1c193365a173c822cb72c4361) | Ej tillämpligt |
| Meddelandet om ogiltig datakälla visas alltid efter att vektorlager dragits och släppts i QGIS-fönstret | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/a1d8d9ae5d8ff5130e3ccd179617b1e9c0bf4062) | Ej tillämpligt |
| \[processing\] Buffertalgoritmen ska alltid exportera multipolygonlager | [#21191](https://issues.qgis.org/issues/21191) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/f22f182bcfd7b7f5b5d8f782f3df08ee9d705115) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/f4866402f7ecf759598e652d5d640dd1fdc48c50) |
| \[processing\]\[gdal\] Åtgärda att fältnamnet för polygonisering ignoreras | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/06d5b996bfc37f2877ecbf708af608952420ed45) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/ae21d07d4b082ede7b56941aaa1ce57fad8cdb9a) |
| \[processing\] Gör det möjligt att ange matrisparametrar korrekt för underordnade modellalgoritmer | [#20914](https://issues.qgis.org/issues/20914) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/eeff02fc14b96a6d3f95ac2122d1d82654dcf268) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/d5900557bdb25f4e285638bf1de85f43430ba15d) |
| \[processing\]\[gdal\] Se till att GDAL-algoritmerna returnerar RÄTT genererat filnamn för utdata | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c93775f6b177ab2f64bd347c9a6f78896cee78dd) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/93c135f97cad06a1ff703ae1839397f14cb82b3d) |
| \[processing\]\[gdal\] Åtgärda felaktig definition av parametern extra_param för gdal_warp | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/f54f5a4fe70792f4d7ea376e28edad88c4d35d4a) | Ej tillämpligt |
| Tillåt exakt beräkning av symbolstorlekar med blandade lagerenheter | [#21143](https://issues.qgis.org/issues/21143) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/867e39947b3f24d0b7714cd44e28126b61769340) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/33987fa5505ebc4cb9d83c195c49e5938f7c1f73) |
| Rätta låsning när WMS-inloggningsuppgifter efterfrågas | [#20826](https://issues.qgis.org/issues/20826) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c9e761649820f8444a41da5e18850061b207c09c) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/ad6e1566a70d4f1a9d959a4de9f18bcae9dbd566) |
| Rätta olika dödlägen och krascher i nätverksbegäranden, särskilt vid SSL-fel eller tidsgränser | Flera | Flera | Ej tillämpligt \-- alltför ingripande |
| \[processing\]\[saga\] Åtgärda definitionen av algoritmen Multiple regression points/grids | [#21146](https://issues.qgis.org/issues/21146) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/4f8e2317d796881f942bbc6bdcbe60f3470f48fe) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/1916a7fd7ae4a3d5bb767bde76f3042dfd0a7474) |
| \[processing\] Visa inte lager utan geometri i utbredningsväljaren | [#21129](https://issues.qgis.org/issues/21129) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/5bfec27938ff95cd65c1cf5b88cc13ce26ca1d5d) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/06ee13263d842ea0d7e188107cb9033893b6c75f) |
| \[layouts\] Lägg till en kryssruta för att inaktivera rasterindelning i plattor vid PDF-/SVG-export | [#19500](https://issues.qgis.org/issues/19500) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/60b8d05278cd8133e1c06108ba875960d56e90e5) | Ej tillämpligt \-- alltför ingripande |
| Rätta att tomma strängar i listan över undantag för proxy gör att proxyn hoppas över för ALLA värdar | [#20213](https://issues.qgis.org/issues/20213) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/cf1cf0fe455a42edf6db4ab9fa07c1ad641b16cb) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/34625110327c5bec4969c2a42cfa8c210bd3b630) |
| Undvik att projektet markeras som ändrat direkt när det öppnas | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/394e5d8d76480c1235c49e46d52f5f4a277cf824) | Ej tillämpligt |
| Rätta projektförlust vid sparande i QGZ-format när sökvägen innehåller andra tecken än ASCII | [#19567](https://issues.qgis.org/issues/19567) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7d7462c33334a501167813d720fb2589d3c579ec) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/bfef851b1ca98a2c45117a2b1f911f7f1b7155b1) |
| Rätta utvärderingen av datadefinierade egenskaper för undersymbolers undersymboler | [#18384](https://issues.qgis.org/issues/18384) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/9cf2ff31d86e6b7671aaca137a60a7b7a975ef62) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7e25cea7e939248c8816d2739ccd44a31c606f11) |
| Åtgärda att algoritmen för kortaste väg kan ta en ”genväg” vid användning av nätverk i geografiska koordinater | [#20997](https://issues.qgis.org/issues/20997) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/e75a88825665e7bb43c6c3cd1b2c22037cd29784) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/a3428e5f92b8b98cc753de0e9366f36e7ecc018e) |
| Rätta att projektinläsningen aldrig slutförs när projektet har inbäddade lager | [#21012](https://issues.qgis.org/issues/21012) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7ad4b05112af0c35bd9a8e0526e8823a6b695335) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/6584fb295aed03c3167d056e1bac59a808a1abb5) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)
### Funktion: Felrättningar av Hugo Mercier
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Bakåtporterad ändring för 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.4.1 kraschar när objektets metoder används | [#20752](https://issues.qgis.org/issues/20752) | Stängt |  |
| Felaktig storleksbegäran med ett georefererat raster | [#8272](https://issues.qgis.org/issues/8272) | Går inte längre att återskapa i 3.5 |  |
| PostgreSQL: tomma SAVEPOINT-satser | http://issues.qgis.org/issues/17535 | Inte längre tillämpligt |  |
| Intervallwidgeten följer inte standardvärdet för en kolumn som inte tillåter NULL | [#20831](https://issues.qgis.org/issues/20831) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) och [PR #9033](https://github.com/qgis/QGIS/pull/9033) |  |
| Intervallwidgeten ger NULL i attributformuläret eller attributtabellen | [#21125](https://issues.qgis.org/issues/21125) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| QGIS 3.4.1 låser sig vid avancerad redigering och fästning | [#20568](https://issues.qgis.org/issues/20568) | Stängt |  |
| Hörnmarkörer visas inte korrekt för MultiPolygon-objekt | [#19909](https://issues.qgis.org/issues/19909) | [PR #9036](https://github.com/qgis/QGIS/pull/9036) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Nästlade kontroller i formulär | [#11264](https://issues.qgis.org/issues/11264) | Bedömt och stängt |  |
| \$length är felaktigt i uttryck | [#19355](https://issues.qgis.org/issues/19355) | [PR #9063](https://github.com/qgis/QGIS/pull/9063) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Hugo Mercier](https://oslandia.com/)

{{<content-end >}}
