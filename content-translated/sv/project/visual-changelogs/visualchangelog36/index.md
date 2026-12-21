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

Releasedatum: 2019-02-22

QGIS bästa utgåva någonsin! QGIS 3.6 innehåller en enorm mängd ändringar. Här försöker vi beskriva de viktigaste. Som alltid vill vi påminna om att QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom donationer, sponsring eller bidrag till koden, dokumentationen, webbplatsen och så vidare.

Tack

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som bidrar med sin tid och sitt arbete eller finansierar andras insatser. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka qgis.org och hjälpa till!

QGIS får stöd av givare och sponsorer. En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår givarlista. Om du vill bli officiell projektsponsor kan du läsa mer på vår sponsringssida. Sponsringen hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning. Nedan finns en fullständig lista över aktuella sponsorer. Ett varmt tack till alla våra sponsorer!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: Titel som dekorering
En ny dekorering gör det möjligt att snabbt lägga till en titel på kartduken. Den har ett bakgrundsfält med anpassningsbar färg och opacitet.

![bild2](images/entries/400e617d8059eddcd1228f3ce6861d6087f65794.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Centrera dekorationer upptill eller nedtill
Copyrightinformationen på kartduken och den nya titeldekorationen kan nu centreras upptill eller nedtill i kartvyn.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Rättningar och förbättringar av vertexverktyget
Obs! Alla ändringar nedan har bakåtporterats till LTR och kommer därför även att finnas i QGIS 3.4.5.
### Välj (”lås”) objekt före redigering
I QGIS 2.18 behövde man alltid välja ett objekt innan det kunde redigeras. I QGIS 3 försvann detta krav och alla objekt kunde redigeras när som helst. Nu går det åter att välja (”låsa”) ett objekt med **högerklick**.

I tidigare versioner av QGIS 3 öppnade ett högerklick på ett objekt en liten snabbmeny med alternativet att visa vertexredigeraren. **Nu visar ett högerklick på ett objekt omedelbart vertexredigeraren och inaktiverar redigering av alla andra objekt.**

När ett objekt är ”låst” kan det låsas upp genom att klicka på det eller på en tom yta. Då återgår man till standardläget där flera objekt kan redigeras.

**När flera objekt finns på samma musposition växlar upprepade högerklick mellan dem**. Varje högerklick låser ett annat objekt. När alla objekt har visats låses inget objekt, och nästa högerklick börjar om från början.

Det går att låsa genom att klicka på ett objekts vertex, kant eller inre (för polygoner).
### Lägg till en ny vertex utan att flytta den
Det går nu att använda **Skift + dubbelklick** för att lägga till en ny vertex utan att placera den på en ny plats. Det är ibland användbart när man vill lägga till fler vertex på befintliga segment.
### Läget ”Aktuellt lager” är nu standard
Av vertexverktygets två lägen var ”alla lager” tidigare standard. Användarnas återkoppling tyder på att det är det mindre vanliga fallet och att de föredrar ”aktuellt lager” som standard.

Funktionen finansierades av [German QGIS user group](http://qgis.de/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Trimma/förläng
Till skillnad från många andra program låter verktyget dig ändra både (multi)linjer och (multi)polygoner. Det behöver inte heller vara linjernas ändar som berörs. Alla segment i en geometri kan ändras. Detta kan dock leda till ogiltiga geometrier, vilket användaren ansvarar för.

Verktyget ber dig välja en gräns (ett segment) som ett annat segment ska förlängas eller trimmas mot. Till skillnad från vertexverktyget görs en kontroll så att endast lagret som redigeras ändras.

När båda segmenten är i 3D interpolerar verktyget på gränssegmentet för att få Z-värdet.

Vid trimning måste du klicka på den del som ska förkortas.

Funktionen finansierades av [Mairie de Megève](https://www.megeve.fr/)

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funktion: Rektangel från tre punkter (projicerad)
Det finns redan en metod för att skapa en rektangel från tre punkter där den ena längden är avståndet mellan den första och andra punkten och den andra längden är avståndet mellan den tredje och andra punkten.

Den nya metoden skapar en rektangel från tre punkter där den andra längden är avståndet mellan punkten och dess vinkelräta projektion på segmentet (eller dess förlängning).

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funktion: Identifieringsverktyg för nätlager
Identifieringsverktyget fungerar nu på nätlager. Det visar värdet för nätets skalär- och vektorkomponenter vid den aktuella tidpunkten.

![bild3](images/entries/62a172172d717af1b5399af4006db1ee0e82c7f5.png.400x300_q85_crop.webp)

Funktionen finansierades av Lutra Consulting

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Uttryck
### Funktion: Nya uttrycksfunktioner
- `force_rhr`: tvingar polygoner att följa högerhandsregeln, där området som avgränsas av polygonen ligger till höger om gränsen. Ytterringen går närmare bestämt medurs och innerringarna moturs.
- `decode_uri`: tar en lagerparameter och en valfri parameter för en URI-del. Funktionen returnerar information om lagrets datakälla. Vilken information som finns beror på dataleverantören. Om endast lagerparametern anges returneras en karta med all tillgänglig information. Om delen också anges hämtas bara värdet för den begärda delen ur kartan.
- `path` har lagts till som alternativ för uttrycksfunktionen `layer_property`
- `array_sort`: sorterar elementen i en matris
- `nullif`
- sqlite_fetch_and_increment
- `make_rectangle_3points`: Skapa en rektangel från tre punkter. Det finns två alternativ för att skapa rektangeln, avstånd eller projektion. Alternativet avstånd: Den andra längden är avståndet mellan den andra och tredje punkten. Alternativet projicerad: Den andra längden är avståndet till den vinkelräta projektionen av den tredje punkten på segmentet eller dess förlängning.
- `make_square`: Skapar en kvadrat från en diagonal.
- from_json
- to_json

### Funktion: Hakparenteser för enkel åtkomst till element i kartor och matriser
Tillåter uttryck som:
- array(1,2,3)\[0\] -\> 1
- array(1,2,3)\[2\] -\> 3
- array(1,2,3)\[-1\] -\> 3 (som i Python räknas negativa index från matrisens slut)
- array(1,2,3)\[-3\] -\> 1
- map(\'a\',1,\'b\',2)\[\'a\'\] -\> 1
- map(\'a\',1,\'b\',2)\[\'b\'\] -\> 2

Funktionen utvecklades av Nyall Dawson och Mathieu Pellerin
### Funktion: Nya kartvariabler för uttryck
- \@map_crs_description: namnet på kartans referenssystem för koordinater.
- \@map_crs_acronym: förkortningen för kartans referenssystem för koordinater.
- \@map_ellipsoid_acr: förkortningen för referensellipsoiden i kartans koordinatreferenssystem.
- \@map_crs_proj4: koordinatreferenssystemets Proj4-definition.
- \@map_crs_wkt: koordinatreferenssystemets WKT-definition.

Funktionen utvecklades av Alexis Roy-Lizotte
### Funktion: Ny try()-funktion för att fånga fel
Den nya funktionen try() testar ett uttryck och returnerar dess värde om det är felfritt. Om uttrycket ger ett fel returneras ett alternativt värde om ett sådant angetts, annars returneras null.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
## Användargränssnitt
### Funktion: Ett nytt gråskaligt tema, ”Blend of Gray”
QGIS har fått ett helt nytt gränssnittstema med namnet ”Blend of Gray”. Dessutom har hundratals rättningar, justeringar och förbättringar gjorts i det befintliga temat ”Night Mapping”.

![bild4](images/entries/32e743ea5bf84c96b86ea31160b1677b6362eacf.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Flerradiga markeringar och redigering i kod- och uttrycksredigerare
Om du håller ned Ctrl när du markerar text i QGIS redigerare för uttryck och Python-skript kan du markera ett textblock med flera rader och redigera allt på en gång.

Funktionen utvecklades av [Nyall Dawson ()](https://north-road.com)
## Symbolik
### Funktion: Bättre hantering av stilbibliotek i .XML-format
Webbläsarpanelen visar nu QGIS stilbibliotek i XML-format. Filerna kan också dras till ett QGIS-fönster. Då öppnas en dialogruta där användaren kan utforska stilbiblioteket och importera stilar till sin QGIS-installation.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Valfri tillämpning av högerhandsregeln vid återgivning av polygontecken
Det nya alternativet finns under knappen ”Avancerat” för fyllnadssymboler. Det gör att återgivna polygoner kan följa den vanliga högerhandsregeln för ringarnas riktning, där ytterringen går medurs och alla innerringar moturs.

Riktningen korrigeras bara vid återgivningen. Objektets ursprungliga geometri ändras inte.

Det gör det möjligt att skapa fyllnadssymboler med enhetligt utseende oavsett vilken datamängd som återges och i vilken riktning de enskilda objektens ringar går.

Funktionen finansierades av QGIS User Group Germany

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Låt enkla linjer och markörlinjer återge enbart ytter- eller innerringar
Det nya alternativet visas när en enkel linjesymbol eller markörlinjesymbol används som del av en fyllnadssymbol för polygoner. Som standard återges både inner- och ytterringar, men med den nya inställningen kan symbollagret återges enbart för ytterringen eller enbart för innerringarna. Det möjliggör exempelvis en markörlinje med markörer som vinklas in mot polygonens inre vid innerringarna.

Funktionen finansierades av QGIS User Group Germany

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Rasterbildsmarkör
En ny symboltyp för rasterbildsmarkörer har lagts till i QGIS. Den gör det möjligt att visa en rasterbild, alltså en bitmappsbild, som markör. Bredd, höjd, bildförhållande, rotation och opacitet kan anpassas.

Med en datadefinierad bildkälla ger den nya symboltypen ett bra sätt att visa georefererade bilder på kartduken.

![bild5](images/entries/511ac83d3b841be6ae81db5f5d0f319e07e9656e.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
### Funktion: Rasterfyllning kan använda fjärradresser eller inbäddade bilder
Precis som för SVG- och rasterbildsmarkörer kan rasterfyllning nu använda HTTP(S)-adresser eller ha filer direkt inbäddade i symbolen.

Funktionen utvecklades av Mathieu Pellerin
### Funktion: Använd visningsvärden för klassificerade återgivare
När ett fält är konfigurerat med en värderelation, värdekarta eller annan ”visningsbar värderepresentation” och används som källa för en klassificerad återgivare används de visade värdena som kategoriernas etiketter.

Funktionen utvecklades av Matthias Kuhn
### Funktion: Alternativ för att slå ihop kategorier i kategoriserad återgivare
Ändringen gör det möjligt att välja flera befintliga kategorier och gruppera dem till en enda kategori som gäller för alla värden i urvalet.

Det förenklar stilinställningen för lager med många kategorier genom att flera skilda kategorier kan samlas i en mindre och mer lätthanterlig uppsättning som gäller för flera värden.

Alternativet finns i snabbmenyn vid högerklick i kategorilistan när flera kategorier är valda.

![bild6](images/entries/159eb5270ab436adbbddba1c92799d8621a0b8e5.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Visa projektfärger i datadefinierade färgknappar
Detta lägger till avsnittet ”Projektfärger” i datadefinierade knappar som är kopplade till ett färgvärde. Färgmenyn innehåller alla färger som definierats i det aktuella projektets färgschema under projektegenskaperna.

När en projektfärg väljs via knappen kopplas egenskapen till färgen. Den följer automatiskt alla framtida ändringar av färgen i projektegenskaperna.

Användaren kan definiera gemensamma färger en gång för projektet och sedan koppla färger för symboler, etiketter, layouter och annat till dessa. Kopplingen gör att en enda ändring får genomslag överallt där färgen används...

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättringar av dialogrutan Stilhanteraren
Dialogrutan Stilhanteraren har fått flera förbättringar:
- Ett nytt listvy-läge har lagts till
- En flik för ”alla” har lagts till som visar alla matchande symboler oavsett symboltyp

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Export till SLD för rasterstilar
QGIS kan nu exportera rasterstilar till SLD, exempelvis för användning i GeoServer. Se <https://docs.geoserver.org/latest/en/user/styling/qgis/index.html#exporting-raster-symbology>

![bild7](images/entries/7ab383dfaa0a0dbc9651168a56f44e2275b8c2df.png.400x300_q85_crop.webp)

Funktionen finansierades av OSGeo UK, GeoServer PSC och Brad Hards

Funktionen utvecklades av [Luigi Pirelli och GeoSolutions](https://www.geo-solutions.it/)
## Digitalisering
### Funktion: Förbättringar av georefereraren
- Lägg till dX, dY och residualer för kontrollpunkter (GCP)
- Lägg till ett alternativ för att automatiskt spara kontrollpunkter i sökvägen för det ändrade rastret

![bild8](images/entries/2d6278e2e65be30ceb12ff30f26d34dae6196e42.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Faneva Andriamiadantsoa](https://github.com/Fanevanjanahary)
### Funktion: Nytt alternativ för att undvika att minimera georefereraren när punkter läggs till
Användaren kan nu välja att undvika den automatiska minimeringen av georefererarens fönster när nya kontrollpunkter läggs till från kartduken. Beteendet kan vara störande med flera bildskärmar, där det kan vara önskvärt att se båda fönstren när punkter läggs till.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Datahantering
### Funktion: Kommentarsalternativ i databashanteraren
Funktionen utvecklades av [Corentin Falcone (SIRS)](https://www.sirs-fr.com/sirs/fr/)
## Formulär och komponenter
### Funktion: Ny formulärkomponent för binära fält (blob)
Komponenten är bara tillgänglig för binära fält och är standardkomponenten för dem. Den visar om blob-fältet är tomt och, om det innehåller data, innehållets storlek i byte, kB och så vidare.

En knapp med en rullgardinsmeny låter användaren spara fältets aktuella binära innehåll till en fil på disken, tömma ett blob-fält eller bädda in binärt innehåll genom att välja en fil på datorn.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Kartlayout
### Funktion: Förbättringar av rutnätsramar
Användaren kan nu ange en marginal för rutnätsramarna i layoutens kartelement. Dessutom har de nya ramstilarna ”Zebra (nautisk)” och ”Linjekant (nautisk)” lagts till. De visar block i nautisk stil i rutnätets hörn när en marginal har angetts.

Funktionen utvecklades av konst
### Funktion: Förbättrad hantering av export av text och etiketter
När en utskriftslayout exporteras till PDF eller SVG kan användaren nu välja hur text och etiketter i layouten ska exporteras. All text kan konverteras till konturer eller kurvor, vilket tidigare var standard, eller behållas som textobjekt.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättringar av kartetiketter
Flera förbättringar har gjorts av hur etiketter återges i layoutens kartelement.
- En ny inställning styr för varje karta hur nära kartelementets kanter etiketter får placeras. Storlekar kan anges i millimeter, tum, pixlar och så vidare, och etikettmarginaler kan definieras med data.
- En ny inställning styr för varje karta om delvisa etiketter ska visas. Som standard är detta avstängt, till skillnad från inställningen för kartduken som är på för nya projekt. Layoutens standardinställningar bör ge bästa möjliga kartografiska resultat.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Omarbetning av kortkommandon för kartelementets utbredning och skala
Knapparna för att anpassa layoutens kartelement till den aktuella kartvyn och tvärtom har flyttats till ett nytt verktygsfält i fönstret med kartelementets egenskaper.

Nya åtgärder har också lagts till för att anpassa kartelementets skala till huvudkartans skala och huvudkartans skala till det valda kartelementets. De motsvarar de befintliga inställningarna för att hämta utbredningen från kartduken och föra över utbredningen till den.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Layoutelement kan blockera kartetiketter
Funktionen gör det möjligt att markera andra layoutelement, som skalstockar, norrpilar och infällda kartor, som ”blockerare” för etiketterna i ett kartelement. Då placeras inga kartetiketter under dessa element och etiketteringsmotorn försöker hitta en annan placering eller utelämnar dem helt.

Det ger mer tilltalande kartor ur kartografisk synvinkel. Etiketter under andra element kan vara svåra att läsa, och utan den nya inställningen är det svårt att få QGIS att undvika att placera dem i dessa områden.

De blockerande elementen anges under etikettinställningarna i kartelementets egenskaper. Inställningen gäller per kartelement, så en skalstock kan blockera etiketterna för en karta i layouten och låta andra kartors etiketter vara kvar (om du vill!)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Varningar vid export
När utskriftslayouter exporteras söker QGIS nu automatiskt efter vanliga fel i layouten och varnar användaren när de upptäcks:
- Skalstockar som inte är länkade till ett kartelement
- Bildelement med trasiga eller saknade sökvägar eller länkar till oläsbara bildfiler
- Kartöversikter är inte längre länkade till ett giltigt kartelement

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Styr staplingsordningen för kartöversiktens utbredning
QGIS kan rita översiktens utbredning under kartetiketterna, vilket är ny standard. I 3.6 har alternativ lagts till för att rita den under alla kartlager eller över eller under ett visst kartlager. Det gör att användaren kan styra exakt var i kartelementets lagerordning översikten placeras, exempelvis under vissa objektlager som vägar men ovanför andra bakgrundslager.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Nya uttrycksvariabler för teckenförklaringens element
Nya uttrycksvariabler har lagts till för datadefinierade uttryck i layoutens teckenförklaring, bland annat:
- \@legend_title
- \@legend_column_count
- \@legend_split_layers
- \@legend_wrap_string
- \@legend_filter_by_map
- \@legend_filter_out_atlas

Om teckenförklaringen är länkad till en karta får uttryck i den även tillgång till de länkade variablerna, inklusive \@map_scale, \@map_extent och så vidare.

Symboler som återges i en teckenförklaring använder nu också hela den tillgängliga uttryckskontexten för teckenförklaringen. Det innebär att symbolerna får tillgång till variabler som det aktuella atlasobjektet.

Funktionen utvecklades av Alexis Roy-Lizotte
### Funktion: Uttryck i texten för teckenförklaringens element
Funktionen gör det möjligt att bädda in uttryck direkt i texten för teckenförklaringens element, exempelvis grupper, undergrupper och enskilda element. Uttrycken utvärderas vid återgivningen med full tillgång till teckenförklaringens uttryckskontext och kan därmed använda variabler från layouten, layoutelementen och så vidare

Det finns ännu inget gränssnitt för detta (det kommer i 3.8), men uttrycken anges i standardformatet \[% 1 + 2 %\].

Exempelvis visas texten i ett element i teckenförklaringen som

    My layer (rendered at 1:[% @map_scale %])
    
följande i utdata

    My layer (rendered at 1:1000)
    
Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Analysverktyg
### Funktion: Hårdvaruacceleration för rasterkalkylatorn
OpenCL-acceleration är nu tillgänglig som standard för rasterkalkylatorns operationer.

Funktionen finansierades av Alessandro Pasotti – ItOpen

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Nätkalkylator
Nätkalkylatorn fungerar som rasterkalkylatorn men arbetar med nätlager. Utöver de allmänna funktionerna erbjuder den även funktioner för tidsaggregering. Om du exempelvis har en NetCDF-fil med dagliga temperaturer under en månad kan du beräkna medeltemperaturen för hela månaden för varje cell. Utdata kan filtreras efter tidsintervall eller rumslig utbredning.

Funktionen finansierades av Lutra Consulting

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Bearbetning
### Funktion: Ny algoritm ”Ta bort dubbletter efter attribut”
Tar bort dubbletter av objekt utifrån värdena i ett eller flera fält i indataobjekten. Bortvalda dubbletter kan vid behov sparas som separata utdata.

![bild9](images/entries/ae0544826b7d16479b2e48ba97f1f530c80bbd42.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Explode HStore
Algoritmen skapar en kopia av indatalagret och lägger till ett nytt fält för varje unik nyckel i ett fält av typen HStore. Ett sådant fält finns exempelvis ofta i OSM-datamängder (”other_tags”).

![bild10](images/entries/304c29f7cc6d26aa823001b67a46744deec3c2dd.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Etienne Trimaille](https://github.com/Gustry)
### Funktion: Tvinga högerhandsregeln
Den nya algoritmen tvingar polygongeometrier att följa högerhandsregeln, där området som avgränsas av polygonen ligger till höger om gränsen. Ytterringen går närmare bestämt medurs och innerringarna moturs.

![bild11](images/entries/16db7b4b5931c9d96eba053701641defc6f52290.png.400x300_q85_crop.webp)

Funktionen finansierades av QGIS User Group Germany

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Extrahera binärt fält
Den nya algoritmen låter användaren extrahera binära fält till filer.

![bild12](images/entries/6715290eac02e216394b3f24045da0b982069c7d.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Dela linjer efter maximal längd
Algoritmen tar ett (multi)linje- eller kurvlager som indata och delar varje objekt i flera delar så att ingen del är längre än den angivna maxlängden.

Stöder datadefinierad maxlängd och redigering på plats.

![bild13](images/entries/13c8c2fedfa76ff8decbc4d7e6d683d01bab1126.png.400x300_q85_crop.webp)

Funktionen utvecklades av Nyall Dawson och Nathan Woodrow
### Funktion: Ny parametertyp för autentiseringskonfiguration
En ny parametertyp för Processing-algoritmer, QgsProcessingParameterAuthConfig, har lagts till. Den gör det möjligt att välja bland tillgängliga autentiseringskonfigurationer och skapa nya.

Det går därmed att skapa Processing-algoritmer som fullt ut utnyttjar QGIS etablerade autentiseringshantering. Användaren behöver då inte ange känsliga inloggningsuppgifter i osäkra strängparametrar.

Parametrar av typen QgsProcessingParameterAuthConfig utvärderas med QgsProcessingAlgorithm.parameterAsString(), som returnerar ID:t för den valda autentiseringskonfigurationen.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Alternativ för omsampling och format i algoritmen gdaladdo
Funktionen utvecklades av Alex Bruy
### Funktion: Algoritm för zonstatistik för raster
Algoritmen beräknar statistik för värden i ett rasterlager, uppdelade efter zoner som definieras i ett annat rasterlager.

![bild14](images/entries/014272dcac2a228f8d8cc7a1587ac9b07865bc1f.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmerna Extrahera Z-värden och Extrahera M-värden
Algoritmerna gör det möjligt att omvandla z- eller m-värden i objektgeometrier till attribut i lagret.

Som standard extraheras z-/m-värdet från objektets första vertex, men det går också att beräkna statistik för ALLA z-/m-värden i geometrin, exempelvis medelvärde, minimum, maximum och summa.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för att dela geodetiska linjer vid antimeridianen
Algoritmen delar en linje i flera geodetiska segment när den korsar antimeridianen (±180 graders longitud). Delningen förbättrar visningen av linjerna i vissa projektioner. Den returnerade geometrin är alltid en flerdelsgeometri.

När linjesegment i indatageometrin korsar antimeridianen delas de i två segment. Brytpunktens latitud bestäms med hjälp av en geodetisk linje mellan punkterna på vardera sidan om segmentet. Vid beräkningen används projektets aktuella ellipsoidinställning.

Om indatageometrin innehåller M- eller Z-värden interpoleras de linjärt för de nya vertex som skapas vid antimeridianen.

Stöder även redigering på plats.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Geodetiskt läge för algoritmen ”Join by Lines (Hub lines)”
Detta gör det möjligt att välja att skapa geodetiska linjer, som motsvarar det kortaste avståndet mellan punkterna på ellipsoiden.

I geodetiskt läge går det att dela de skapade linjerna vid antimeridianen (±180 graders longitud), vilket kan förbättra återgivningen. Det går också att ange avståndet mellan vertex. Ett mindre avstånd ger en tätare och mer exakt linje.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för rasterytans volym
SAGA-algoritmen för rasterytans volym har porterats till en inbyggd QGIS-algoritm. SAGA-versionen har begränsad användbarhet i QGIS: den beräknade volymen visas bara i SAGA-terminalens utdata. Därmed går den inte att spara till en fil eller återanvända som indata i ett senare modellsteg. Algoritmen har därför porterats till en inbyggd C++-algoritm i QGIS. Den återger SAGA-algoritmens beräkning exakt men skriver volymen och arean till en HTML-rapport eller en vektortabell. Dessutom exporteras resultaten som numeriska utdata som kan återanvändas i modeller.

![bild15](images/entries/e0a8089ec0653cf5628636354ec80ef317e68565.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Återinförd funktion för att konvertera modeller till Python-skript
Möjligheten i 2.x att konvertera en Processing-modell direkt till ett motsvarande Python-skript har återinförts och uppdaterats för Processing-API:t i 3.x.

![bild16](images/entries/42b342e04b54d5e106ba1051b210d83af8712dd8.png.400x300_q85_crop.webp)

Funktionen finansierades av [Solspec](http://solspec.io)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Program- och projektalternativ
### Funktion: Ta bort inställningar från fliken Avancerat i inställningarna
Ändringen lägger till en ny snabbmeny för inställningarna på fliken ”Avancerat” i inställningsdialogrutan. Där kan användaren ta bort den aktuella inställningen eller en grupp inställningar.

![bild17](images/entries/6b012542ef9ca282ba6f9087758f85d818dd5ec9.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Bläddraren
### Funktion: Lägg till alternativet ”Exportera till fil” för raster- och vektorlager i webbläsaren
Filerna kan då exporteras direkt, exempelvis till ett annat format eller CRS, utan att först läsas in i ett projekt.

![bild18](images/entries/d939594c84d7aa186fe5f18f46ed7ad0c89d8c67.png.400x300_q85_crop.webp)

Funktionen finansierades av [Nyall Dawson (North Road)](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Inbyggda egenskapsdialogrutor för filer och mappar
Nu går det att högerklicka på en fil eller mapp i webbläsaren och välja ”File Properties” eller ”Directory Properties” för att öppna systemets egenskapsdialogruta för posten. Det ger snabb åtkomst till filens eller mappens systemegenskaper, exempelvis behörigheter och delningsalternativ.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förhandsgranska lager och attribut
QGIS 3.6 återinför möjligheten att förhandsgranska lager och deras attribut från det fristående programmet ”browser” i 2.18. Funktionen har flyttats till den inbyggda webbläsarpanelen och nås genom att högerklicka på ett lager och välja ”Egenskaper” eller klicka på knappen ”Aktivera egenskapskomponenten” i webbläsarens verktygsfält.

![bild19](images/entries/5058aa9a701e417271b0cbf0869669177a7f0fe4.png.400x300_q85_crop.webp)

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Utforska QGS-/QGZ-projektfiler i webbläsaren
Tidigare versioner av QGIS visade QGS-/QGZ-projektfiler i webbläsaren så att de kunde öppnas som nytt aktivt projekt. I QGIS 3.6 går det även att utforska projektfiler direkt i webbläsaren. Projekten kan nu fällas ut så att hela projektstrukturen med grupper och lager visas. Valfritt lager kan sedan dras till det aktuella projektet.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Skapa GeoPackage- och Shape-filer direkt
Om du högerklickar på en katalog i webbläsarpanelen visas nu menyn ”Ny” med alternativ för att skapa en GeoPackage-fil, en Shape-fil eller en underkatalog i den valda katalogen.

![bild20](images/entries/2bc8475b95a8413285b3c88a9a070f02f43cf5b9.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Öppna terminal i sökvägen
Ett nytt alternativ i snabbmenyn för kataloger i webbläsarpanelen öppnar ett terminalfönster i katalogen.

I Windows ärver den nya terminalen QGIS-miljön. Därför fungerar GDAL-kommandon och Python-skript med PyQGIS-kommandon utan ytterligare miljöinställningar.

Gläd er, terminalanvändare!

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
### Funktion: Lägg till en växlingsåtgärd för vektorlagrens element i teckenförklaringen
![bild23](images/entries/f3b822b5591367b7d246fbdd5173763a1633b9ec.png.400x300_q85_crop.webp)

Funktionen finansierades av [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
## Dataleverantörer
### Funktion: Öppna tjänsteinformation för ArcGIS Feature Server-lager
ArcGIS Feature Server-lager har ett nytt alternativ i webbläsarens snabbmeny som öppnar webbsidan med tjänsteinformation för det valda lagret.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för binära blob-fält hos OGR-leverantörer
Binära fält kan nu hämtas med sitt ursprungliga binära innehåll i stället för att omvandlas till avkortade strängar. Det gör att insticksmoduler och skript kan använda binära fält, exempelvis extrahera innehållet.

Nya binära fält kan också skapas för datakällor som stöder dem.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Stöd för bildmarkörer och bildfyllning i ArcGIS Feature Server
När ett Feature Server-lager med bildmarkör- eller bildfyllningssymbolik läses in konverterar QGIS automatiskt ESRI:s bildmarkör- och fyllnadssymboler och använder dem som lagrets standardstil.

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av Nyall Dawson och Mathieu Pellerin
### Funktion: Stöd för etiketter i ArcGIS Feature Server
Om servern har definierat etiketter för ett Feature Server-lager används dessa etikettinställningar automatiskt som standard när lagret läses in i QGIS.

Funktionen utvecklades av Mathieu Pellerin
### Funktion: Stöd för booleska och binära fält i minneslager
Minneslager (”Tillfälligt skraplager”) kan nu använda binära och booleska fälttyper (true/false).

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: JSON-stöd för GeoPackage
JSON-stödet gör det möjligt att lagra strukturerade data i ett enda fält i GeoPackage-filer.

Data som sparas som JSON kan visas och redigeras i
- ValueRelation-komponenter med flerval aktiverat
- KeyValue-komponenter
- List-komponenter
- eller [QML-komponenten som också stöder visualisering av JSON-data](https://www.opengis.ch/2018/11/13/visualize-postgres-json-data-in-qml-widgets/)

Funktionen finansierades av [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Funktionen utvecklades av David Signer (OPENGIS.ch)
### Funktion: Postgres-leverantören sparar valet av primärnyckel
När en vy läses in från fliken PostgreSQL i datakällhanteraren kan du välja vyns nyckelkolumner. Som standard används den första kolumnen, vilket kan bli fel. Ändringen sparar urvalet i inställningarna så att det inte behöver göras om vid senare inläsningar. Det sparade urvalet används också vid inläsning från webbläsaren.

Funktionen utvecklades av Jürgen Fischer
### Funktion: Stöd för unika värden i flera fält i ArcGIS Feature Server
QGIS kan nu visa ett Feature Server-lager med en återgivare för unika värden i flera fält.

Funktionen utvecklades av [Mathieu Pellerin](http://imhere-asia.com/)
## QGIS Server
### Funktion: Möjlighet att ange ATLAS_PK i GetPrint-begäran för att skriva ut atlasblad
Den nya GetPrint-parametern tar emot kommaseparerade primärnycklar för de atlasblad som ska skrivas ut,

En sådan begäran kan se ut så här:

    https://yourserver.name/path/to/qgisproject?SERVICE=WMS&REQUEST=GetPrint
    &TEMPLATE=A4&FORMAT=pdf&ATLAS_PK=1,3,7
    
Det går också att ange en asterisk (\*) för ATLAS_PK för att begära alla objekt i en atlas. För att skydda servern mot alltför stora begäranden går det att ange ett högsta antal objekt per begäran (se skärmbilden).

Eftersom klienterna kanske inte vet vilken mall som har en atlas eller vilka attribut som utgör täckningslagrets primärnyckel läggs denna information nu också till i WMS-tjänstens GetProjectSettings-svar.

![bild24](images/entries/6a4648e447531099dfd8d5e113c2a79c8420df06.png.400x300_q85_crop.webp)

Funktionen finansierades av [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Funktionen utvecklades av Marco Hugentobler
### Funktion: Konfiguration av WMTS-plattmatriser
I QGIS Server 3.4 lades WMTS-API:t till, där plattmatriserna beräknas utom för EPSG:3857 och EPSG:4326.

Ändringen gör det möjligt att välja plattmatriser för projektet och konfigurera det övre vänstra hörnet och plattmatrisens sista nivå. För EPSG:3857 och EPSG:4326 kan användaren bara välja plattmatrisernas sista nivå.

Funktionen finansierades av Ifremer

Funktionen utvecklades av 3liz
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
### Funktion: DB Manager: Lägg till knappar för att läsa in och spara en extern SQL-fil
De nya knapparna gör det möjligt att läsa in och spara frågan i en extern SQL-fil.

![bild25](images/entries/7d8fbe3054bd3d8b311d26d9343a20041f3fb809.png.400x300_q85_crop.webp)

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Programmerbarhet
### Funktion: Ny klass, QgsExifTools
Innehåller verktyg för att hämta och ange en bilds geotagg.

Att arbeta med geotaggar har hittills varit krångligt och pilligt. Det kräver antingen tolkning av kommandoradsverktyg eller beroenden till ovanliga Python-bibliotek som inte finns överallt och som på vissa plattformar är svåra att installera och få att fungera korrekt.

Med den här klassen finns stabila metoder för att hämta och ange geotaggar som är allmänt tillgängliga och kan användas säkert av insticksmoduler och skript.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Iterera över delarna i en QgsGeometry
Det nya PyQGIS-API:t gör det enkelt att iterera över alla delar av en geometri oavsett geometrityp. T.ex.

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
      print(part.asWkt())
    
    geometry = QgsGeometry.fromWkt( 'LineString( 0 0, 10 10 )' )
    for part in geometry.parts():
      print(part.asWkt())
    
Det finns två iteratorer. QgsGeometry.parts() ger en icke-konstant iterator som låter delarna ändras på plats:

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
       part.transform(ct)
    
För en konstant iteration ger .const_parts() en konstant iterator som inte kan ändra delarna men undviker att frigöra och klona en potentiellt kostsam QgsGeometry

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.const_parts():
       print(part.x())
    
Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrat PyQGIS-API för QgsLineString
QgsLineString-API:t har fått flera nya möjligheter:
- len(QgsCurve) returnerar antalet punkter i kurvan
- IndexError utlöses när pointN, xAt, yAt, zAt, mAt, setXAt, setYAt, setMAt eller setZAt anropas med ogiltiga vertexindex
- Lägg till hämtning med \[\] för enskilda vertex, exempelvis returnerar ls\[0\] QgsPoint(\...)
- Lägg till tilldelning med \[\] för att ange enskilda befintliga vertex, exempelvis ls\[1\] = QgsPoint(1,2)
- Lägg till stöd för del för att ta bort vertex, exempelvis tar del ls\[1\] bort den andra punkten

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättringar av PyQGIS-API:t för geometrisamlingar
PyQGIS-API:t för arbete med geometrisamlingar har förbättrats:
- Anrop till removeGeometry med ett ogiltigt index utlöser nu IndexError
- Ett anrop till collection\[0\] returnerar den första geometrin i samlingen, collection\[1\] den andra och så vidare. Negativa index räknas från slutet, så collection\[-1\] returnerar den sista geometrin i samlingen.
- Geometrier kan tas bort genom att anropa `del collection[1]` för att ta bort den andra geometrin. Negativa index stöds också och räknas från samlingens slut.

Dessutom går det nu enkelt att iterera över geometrierna i samlingen, vilket möjliggör den här typen av kod:

    gc = QgsGeometryCollection()
    gc.fromWkt('GeometryCollection( Point(1 2), Point(11 12), LineString(33 34, 44 45))')
    for part in gc:
      print(part.asWkt())
    
Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Enklare skapande av Processing-algoritmer med dekoratorn \@alg
Följande kan användas för att definiera Processing-skript utan att implementera en egen klass:

from qgis.processing import alg

| \@alg(name=\"test2\", label=\"test 2\", group=\"test\", groupid=\"test\") | \@alg.input(type=alg.STRING, name=\"IN1\", label=\"In string\") | \@alg.input(type=str, name=\"IN2\", label=\"In string 1\", optional=True) | \@alg.input(type=str, name=\"IN3\", label=\"In string 2\") | \@alg.input(type=alg.SINK, name=\"SINK\", label=\"Sink it!\") | \@alg.output(type=str, name=\"OUT\", label=\"WAT\") | \@alg.output(type=alg.MAPLAYER, name=\"OUT2\", label=\"WAT\") | \@alg.output(type=alg.VECTOR_LAYER, name=\"VECTOR_LAYER\", label=\"WAT\") | def testalg(instance, parms, context, feedback, inputs): | \"\"\" | This is a test function that does stuff | \"\"\" | feedback.pushInfo(\"We got these inputs!!\") | feedback.pushInfo(inputs\[\'IN1\'\]) | feedback.pushInfo(inputs\[\'IN2\'\]) | feedback.pushInfo(inputs\[\'IN3\'\]) | return { | \"OUT2\": \"wat\" | }

Funktionen utvecklades av Nathan Woodrow
### Funktion: Blockerande (icke-asynkrona) nätverksbegäranden
Ett nytt PyQGIS-API har lagts till för säkra blockerande begäranden. Det är trådsäkert och har fullt stöd för QGIS proxy- och autentiseringsinställningar.

    reply = QgsNetworkAccessManager.blockingGet(...)
    reply = QgsNetworkAccessManager.blockingPut(...)
    
API:t bör användas när en blockerande nätverksbegäran krävs. Till skillnad från implementationer som använder QApplication::processEvents() eller skapar en QEventLoop är den här klassen helt trådsäker och kan användas problemfritt i både huvudtråden och bakgrundstrådar.

Klassen hanterar automatiskt omdirigeringar.

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Anpassade giltighetskontroller vid export av layouter
Se <https://north-road.com/2019/01/14/on-custom-layout-checks-in-qgis-3-6-and-how-they-can-do-your-work-for-you/>

Funktionen finansierades av [SMEC/SJ](http://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: API för beräkning av geodetiska linjer
Ett nytt PyQGIS-API för beräkning av geodetiska linjer, det kortaste avståndet på en ellipsoid, har lagts till i QgsDistanceArea. Det använder biblioteket geographiclib för geodetiska beräkningar.
- QgsDistanceArea.geodesicLine: beräknar den geodetiska linjen mellan två punkter
- QgsDistanceArea.latitudeGeodesicCrossesAntimeridian beräknar latituden där den geodetiska linjen mellan två punkter korsar antimeridianen
- QgsDistanceArea.splitGeometryAtAntimeridian: delar en (multi)linjesträng vid antimeridianen och använder geodetiska linjer för att beräkna den exakta delningspunkten

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny klass, QgsQuadrilateral
QgsRectangle stöder inte orientering eller Z eftersom dess uppgift är att beskriva utbredningen. Den nya klassen QgsQuadrilateral hanterar polygoner med fyra vertex. Till en början stöds bara rektanglar, men fler former kan läggas till senare.

Omstruktureringen förenklar kartverktygen och gör det möjligt att använda QgsQuadrilateral i andra verktyg.

Dessutom förbättras hanteringen av Z för rektanglar från tre punkter. I dag används det första Z-värdet. Nu får punkterna sina egna Z-värden och den fjärde projiceras på planet.

Den här funktionen utvecklades av [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## 3D-funktioner
### Funktion: Terrängskuggning
De nya alternativen styr terrängens återgivning på följande sätt: Utan skuggning bestäms terrängens färg enbart av karttexturen. Med skuggning används Phongs skuggningsmodell utifrån karttexturen, terrängens normalvektor, scenens ljuskällor samt terrängmaterialets omgivnings- och spegelfärger och glansighet

Terrängen kan också skuggas med ett förinställt karttema.

Funktionen utvecklades av Martin Dobias (Lutra Consulting)
### Funktion: Konfigurera ljus i 3D-kartscener
Funktionen lägger till ett avsnitt för att definiera punktljus i 3D-scener. Upp till åtta ljus stöds, en begränsning i materialens implementation. För varje ljus kan position, intensitet, färg och dämpning anges.

Funktionen utvecklades av Martin Dobias (Lutra Consulting)
### Funktion: Regelbaserad 3D-renderare
![bild26](images/entries/0825fbe986d774f7f2d5a0bdfdbc2487453ef49c.png.400x300_q85_crop.webp)

Funktionen finansierades av QGIS-gemenskapen

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Stöd för nätlager (ytor) i 3D
Med den här funktionen kan du använda nätlager i en 3D-scen,

![bild27](images/entries/82a388b33e8fb96df43fb32b9bc5ef013be0459c.jpg.400x300_q85_crop.webp)

Funktionen finansierades av Lutra Consulting

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Viktiga rättelser
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server: WFS-problem med parametern EXP_FILTER | [#20927](https://issues.qgis.org/issues/20927) | [PR #8924](https://github.com/qgis/QGIS/pull/8924) | Klart |
| GetFeatureInfo-svaret är tomt för en underordnad relationstabell i QGIS Server 3 | [#20801](https://issues.qgis.org/issues/20801) | Kan inte återskapas med 3.5 |  |
| QGIS Server WFS DescribeFeatureType följer inte parametern TYPENAME | [#20198](https://issues.qgis.org/issues/20198) | [PR #8948](https://github.com/qgis/QGIS/pull/8948) | Klart |
| QGIS Server 3.4 kan inte nollställa numeriska fält med WFS Update | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Klart |
| WFS-leverantören visar numeriska NULL-fält som 0 i stället för NULL | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Klart |
| OWS-projekttiteln i projektegenskaperna kan inte lämnas tom | Ej rapporterat | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Klart |
| Formulärens värderelation baserad på WFS-lager | [#21077](https://issues.qgis.org/issues/21077) | [PR #8970](https://github.com/qgis/QGIS/pull/8970) | Klart |
| Knapparnas placering i dialogrutan Databasens stilhanterare | [#21068](https://issues.qgis.org/issues/21068) | [PR #8971](https://github.com/qgis/QGIS/pull/8971) | Klart |
| Rasterkalkylatorn i Processing fungerar inte med raster av typen Aspect | [#21011](https://issues.qgis.org/issues/21011) | Kan inte återskapas med 3.5 |  |
| Fel när KML-sida i nätverket öppnas: Servern stöder inte intervallhämtning! | [#21091](https://issues.qgis.org/issues/21091) | [PR #8985](https://github.com/qgis/QGIS/pull/8985) | Klart |
| Det går inte att lägga till ett virtuellt fält eller uppdatera ett befintligt fält i ett WFS-lager med fältkalkylatorn | [#21086](https://issues.qgis.org/issues/21086) | [PR #8990](https://github.com/qgis/QGIS/pull/8990) | Klart |
| Ogiltig datakälla när Shape-filer öppnas från en ZIP-fil | [#21097](https://issues.qgis.org/issues/21097) | Kan inte återskapas med 3.5 |  |
| SpatiaLite: Redigering av tabell i DB Manager fungerar inte i master. Fel: ingen sådan tabell: pg_description | [#21151](https://issues.qgis.org/issues/21151) | [PR #9086](https://github.com/qgis/QGIS/pull/9086) | Ej tillämpligt |
| Textavgränsat lager sparar absolut sökväg när projektet använder relativa sökvägar | [#21150](https://issues.qgis.org/issues/21150) | [PR #9099](https://github.com/qgis/QGIS/pull/9099) | Klart |
| Fältkalkylatorn läser inte in värden för GeoPackage-filer med blanksteg eller bindestreck i fältnamnen | [#21100](https://issues.qgis.org/issues/21100) | [PR #9071](https://github.com/qgis/QGIS/pull/9071) | Klart |
| Det går inte att öppna objektformuläret när primärnyckeln för ett SpatiaLite-lager har skapats som text | [#21176](https://issues.qgis.org/issues/21176) | [PR \#](https://issues.qgis.org/projects/qgis/repository/revisions/7f61dc495491752fd26c7f3bad56adc1f8950e3f) | Nej (uppskjutet) |
| När ett GeoPackage-lager byter namn i DB Manager uppdateras inte värdena för f_table_name i tabellen layer_styles eller utlösarna | [#21227](https://issues.qgis.org/issues/21227) | [PR #9164](https://github.com/qgis/QGIS/pull/9164) | Inte möjligt eftersom det beror på den nya namnbytesfunktionen i webbläsaren |
| Lageregenskaper \> Läs in stil \> Från databas \> 'Andra stilar \...' \> Kolumnen Beskrivning innehåller namnet men ska innehålla beskrivningen (det är ett GeoPackage-lager) | [#21254](https://issues.qgis.org/issues/21254) | [PR #9170](https://github.com/qgis/QGIS/pull/9170) | Klart |
| Kommentarer i SQL-frågor i DB Manager gör att frågan misslyckas | [#21271](https://issues.qgis.org/issues/21271) | [PR #9180](https://github.com/qgis/QGIS/pull/9180) | Ej tillämpligt |
| Fel med flera Else-element i regelbaserad stil | [#21281](https://issues.qgis.org/issues/21281) | [PR #9181](https://github.com/qgis/QGIS/pull/9181) | Klart |
| GetFeatureInfo skickar inte geometrin när den har angetts i projektet | [#21172](https://issues.qgis.org/issues/21172) | Kan inte återskapas med 3.5 | Ej tillämpligt |
| Geometrikontrollen kraschar | [#21259](https://issues.qgis.org/issues/21259) | [PR #9191](https://github.com/qgis/QGIS/pull/9191) | Klart |
| QGIS kraschar när createInstance() använder fel konstruktor i en underklass till QgsProcessingAlgorithm | [#21270](https://issues.qgis.org/issues/21270) | [PR #9193](https://github.com/qgis/QGIS/pull/9193) | Klart |
| Det går mycket långsamt att klistra in objekt | [#21305](https://issues.qgis.org/issues/21305) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nej (uppskjutet) |
| Attributformulären visar inte längre villkorsmeddelanden | [#21266](https://issues.qgis.org/issues/21266) | Stängt som ogiltigt efter flera tester och samtal med Giovanni Manghi | Ej tillämpligt |
| OGR-leverantören returnerar en tom mängd för GPKG uniqueValues(0) | [#21311](https://issues.qgis.org/issues/21311) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nej (uppskjutet) |
| ”Standardvärde” tillämpas inte när objekt klistras in | [#21304](https://issues.qgis.org/issues/21304) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nej (uppskjutet) |
| PostGIS blir märkbart långsammare när attributtabellen öppnas om den har många kolumner | [#21303](https://issues.qgis.org/issues/21303) | [PR #9219](https://github.com/qgis/QGIS/pull/9219) | Nej (uppskjutet) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| En viktig parameter saknas i gdal buildvrt | [#20586](https://issues.qgis.org/issues/20586) | [PR #8927](https://github.com/qgis/QGIS/pull/8927) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| gdal:warpreproject saknar den gamla parametern 'extra' | [#20721](https://issues.qgis.org/issues/20721) | [PR #8930](https://github.com/qgis/QGIS/pull/8930) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| Punkter inuti polygoner | [#20798](https://issues.qgis.org/issues/20798) | Kan inte återskapas med 3.5 |  |
| IDW-interpolering på ett CSV-punktlager fungerar inte | [#20490](https://issues.qgis.org/issues/20490) | [PR #8942](https://github.com/qgis/QGIS/pull/8942) | [PR #8947](https://github.com/qgis/QGIS/pull/8947) |
| \[Processing\] Algoritmen för fältkalkylatorn använder inte det valda lagret som standardindata | [#19686](https://issues.qgis.org/issues/19686) | [PR #8945](https://github.com/qgis/QGIS/pull/8945) | [PR #8949](https://github.com/qgis/QGIS/pull/8949) |
| v.surf.rst FUNGERAR INTE I QGIS 3.2.0 BONN | [#19472](https://issues.qgis.org/issues/19472) | [PR #8959](https://github.com/qgis/QGIS/pull/8959) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c2465fc4a66425c296ffedb491d220a3db8ba453) |
| SVM-klassificering, SupportVectorMachineClassification (OpenCV) – vektorfält | [#20796](https://issues.qgis.org/issues/20796) | [PR #8960](https://github.com/qgis/QGIS/pull/8960) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/e0a8de477b04a6aa355d934c25ba37257bc63584) |
| GDAL/OGR-algoritmen Dissolve fungerar inte korrekt med punkt- och multipunktlager | [#20025](https://issues.qgis.org/issues/20025) | [PR #8972](https://github.com/qgis/QGIS/pull/8972) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Verktyget Build Virtual Vector: Den skapade filen läses inte in korrekt | [#14374](https://issues.qgis.org/issues/14374) | Kan inte återskapas med 3.5 |  |
| Algoritmen ”Convert map to raster” exporterar inte med genomskinlig bakgrund trots att alternativet är valt | [#19866](https://issues.qgis.org/issues/19866) | [PR #8965](https://github.com/qgis/QGIS/pull/8965) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| \[GUI\] Inaktivera redigeringsverktygen när inget lager är valt eller tillgängligt eller när det valda lagret inte är i redigeringsläge | [#18141](https://issues.qgis.org/issues/18141) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| ”Add Rectangle From 3 Points” är aktiverat i ett nytt projekt | [#20333](https://issues.qgis.org/issues/20333) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| Processing-algoritmen v.buffer misslyckas när alternativet ”Name of column to use for buffer distances” används. | [#19377](https://issues.qgis.org/issues/19377) | [PR #8973](https://github.com/qgis/QGIS/pull/8973) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Problem med webbadresser som ska undantas i nätverksinställningarna | [#20933](https://issues.qgis.org/issues/20933) | [PR #8995](https://github.com/qgis/QGIS/pull/8995) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Decimaler kapas för pixelstorleken i rasterdatamängder | [#21023](https://issues.qgis.org/issues/21023) | [PR #8996](https://github.com/qgis/QGIS/pull/8996) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Det inbäddade lagrets stil- och etikettegenskaper kan ändras i panelen för lagerstilar | [#16339](https://issues.qgis.org/issues/16339) | [PR #9006](https://github.com/qgis/QGIS/pull/9006) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Processing: Vissa verktyg följer inte inställningen ”standardfiländelse för utdatalager med vektorer” | [#20557](https://issues.qgis.org/issues/20557) | [PR #8997](https://github.com/qgis/QGIS/pull/8997) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Det går inte att stoppa en GDAL-algoritm som körs | [#20441](https://issues.qgis.org/issues/20441) | [PR #9026](https://github.com/qgis/QGIS/pull/9026) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Lägg till ett alternativ för att styra export av objekt utan kategorier i Processing-algoritmer för GRASS | Ej rapporterat | [PR #9003](https://github.com/qgis/QGIS/pull/9003) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Processing: Verktygen v.net (GRASS) ger tomma utdata | [#19904](https://issues.qgis.org/issues/19904) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| HTML-utdata från v.net.salesman sequence | [#21142](https://issues.qgis.org/issues/21142) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Algoritmerna v.net.report och v.net.nreport misslyckades | Ej rapporterat | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Det går inte att lägga till WCS – felaktig WCS-begäran | [#21045](https://issues.qgis.org/issues/21045) | [PR #9005](https://github.com/qgis/QGIS/pull/9005) | [PR #9098](https://github.com/qgis/QGIS/pull/9098) |
| GeoNode API-begäranden kräver robustare tolkning av delversionsnummer | [#21093](https://issues.qgis.org/issues/21093) | [PR #9117](https://github.com/qgis/QGIS/pull/9117) | [PR #9141](https://github.com/qgis/QGIS/pull/9141) |
| Kryssrutor och inställning av flaggor i Python i Ubuntu | [#20910](https://issues.qgis.org/issues/20910) | Kan inte återskapas med 3.5 |  |
| SAGA, OpenCV och Processing-verktyg | [#19540](https://issues.qgis.org/issues/19540) | Kan inte återskapas med 3.5 |  |
| Fel vid kopiering av poster mellan tabeller | [#21154](https://issues.qgis.org/issues/21154) | [PR #9065](https://github.com/qgis/QGIS/pull/9065) | [PR #9185](https://github.com/qgis/QGIS/pull/9185) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av Alexander Bruy
### Funktion: Felrättningar av Jürgen Fischer
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Det går inte att ange bokstaven ”N” i attributtabellen | [#21019](https://issues.qgis.org/issues/21019) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/99904f1f5e7b86a92f3ff50132fd89750fe858e7) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3d4c6c4e3f3f270d46a419787eb20bd02f8e16d3) |
| Redigering av Oracle Spatial-vy i QGIS | [#20109](https://issues.qgis.org/issues/20109) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/855b3b4e26377647de5c5f9d38485f9f00bc9257) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/1b6329c3c03a07e46d9b1c53ccd7bc3b42b3b247) |
| Kodningen CP949 (koreanska) saknas i menyn Exportera projekt till DXF | [#20838](https://issues.qgis.org/issues/20838) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/4e74c8b5480ac28aabc3c0b3eba2609d1a762e8a) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c7a6b773f2a557b4f2082d0ef114edcd043def74) |
| Stöd för WEBP i GeoPackage-raster | [#21083](https://issues.qgis.org/issues/21083) |  |  |
| GRASS-algoritmer fungerar inte från Processing-verktygslådan (problem med katalogen grass-7.7.svn) | [#21114](https://issues.qgis.org/issues/21114) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/febbc4f0b9e6f1e1c74c18bcb117148d6587ff87) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3221b1c83fc00d4f292b2b767a27e4bfcef0f88b) |
| Åtgärda hjälpen för substr | [#21192](https://issues.qgis.org/issues/21192) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/2bed7ab0018696dba76d2c8053d22633a271486e) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/eb8e36c27dad5413936218893393031e7d0a9915) |
| \[OSGeo4W\] Introducera med spatialindex 1.9 | Rättning i spatialindex | [Direkt incheckning](https://github.com/qgis/QGIS/commit/29d44964529defd0aac94c89e747eee095a89f3a) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/af723c4942427fdce5b935560abd242c5c90ef0a) |
| OSGeo4W: Åtgärda b6293f23c8c | [#21210](https://issues.qgis.org/issues/21210) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/eea4eda6a35f1a06f84f198249b51b169144c46f) |  |
| Expandera ZipItem i förgrunden | [#21268](https://issues.qgis.org/issues/21268) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/407adc761ebe224a2d72df65551cdcf2addf1735) |  |
| DWG-import: Hantera feltolkning av splines | [#20392](https://issues.qgis.org/issues/20392) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3aa2d9ff9bc673a6c11456524bb7bfb6532556a7) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: Stöd för DXF-kodning | [#15999](https://issues.qgis.org/issues/15999) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/e1562a7f1339952be186e924bf96241ce2d826bd) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: Tvinga sammanhängande polylinjer och skrafferingsringar | [#21330](https://issues.qgis.org/issues/21330) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/b8c727f1d293b64d80c6d1cf29107e0477af3d42) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-/DXF-import: Åtgärda hanteringen av vinkel och justering för (M)TEXT | [#21330](https://issues.qgis.org/issues/21330) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/92e7faab665d1853191227c8aeb6c13a04c43537) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: Åtgärda undantag | [#21177](https://issues.qgis.org/issues/21177) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/355deb5905861f263ae7bb03d2bc6fcea4ce5096) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: Stöd för nästlade block | [#20392](https://issues.qgis.org/issues/20392) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/d84c34e0b0ca3586543604a600f939c9024ca99a) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DWG-import: Hantera feltolkad skraffering | [#20392](https://issues.qgis.org/issues/20392) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/fd15c3e5b6253c2898dd23dd561121ac1874396c) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| DXF-export: Åtgärda SVG-skalningen | Finns inte i Redmine | [Direkt incheckning](https://github.com/qgis/QGIS/commit/4b55dbef0b60349c74e40d9fd0109f33bca19510) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/23c01de492546e119d5c1c98f97694f470dbd817) |
| DXF-export: Åtgärda utdata för slutna 3D-polylinjer | [#20242](https://issues.qgis.org/issues/20242) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/56ec47328b9e24951b51c00144221c95f88c6c83) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/db823175cf5c89bc066621e34a8d922c2f80eb87) |
| DXF-export: Etikettera inte osynliga objekt | [#19604](https://issues.qgis.org/issues/19604) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c389fad1ad0396cf9914dedc8d2e9a9c303cd8f8) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/87c9e18e5677d0d6e2c43d7ecb36afab84ff31fb) |
| Stöd för polylinjebredd och generell linjebredd | [#21330](https://issues.qgis.org/issues/21330) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/6bf2d9d4500977c65630add31bb2246f063e20e8) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c10969e562eda37c0cb78d3ec6db4c1cd68b1106) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Jürgen Fischer](https://www.norbit.de/)
### Funktion: Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Krasch när ett befintligt fält läggs till i ett vektorlager | [#18954](https://issues.qgis.org/issues/18954) | [PR #8982](https://github.com/qgis/QGIS/pull/8982) | [PR #9042](https://github.com/qgis/QGIS/pull/9042) |
| Färgstaplar i färgväljaren återges med överlappande ränder \[MAC\] | [#15984](https://issues.qgis.org/issues/15984) | [PR #9009](https://github.com/qgis/QGIS/pull/9009) | [PR #9020](https://github.com/qgis/QGIS/pull/9020) |
| Det går inte att byta namn på en lagerstil från stilpanelen | [#17652](https://issues.qgis.org/issues/17652) | [PR #9021](https://github.com/qgis/QGIS/pull/9021) | [PR #9041](https://github.com/qgis/QGIS/pull/9041) |
| ODS-tabeller läses inte in korrekt i QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | Uppströms: <https://github.com/OSGeo/gdal/issues/1243> |  |
| QGIS 3.4.2 kraschar i QgsApplication.initQgis() på Mac | [#20712](https://issues.qgis.org/issues/20712) | Kan inte återskapas med 3.5 |  |
| QGIS fryser i macOS 10.14 när det startas från Launch Services (fungerar vid start från terminalen) | [#20381](https://issues.qgis.org/issues/20381) | Orsakas av Qt 5.11 i det officiella macOS-paketet. Paketen måste byggas om med Qt 5.12 |  |
| GeoTIFF med 32-bitars flyttal visas som svart. Fungerade i 2.18 och 3.0 men inte i 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [PR #9035](https://github.com/qgis/QGIS/pull/9035) | [PR #9056](https://github.com/qgis/QGIS/pull/9056) |
| Python-fel vid körning av GRASS 7.6-verktyg i Processing på macOS | [#21269](https://issues.qgis.org/issues/21269) | Problem i det officiella macOS-paketet, en tillfällig lösning eller rättning föreslås i kommentaren |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Reproducerbar krasch i QGIS 3.4 i viloläge | [#20581](https://issues.qgis.org/issues/20581) | [PR #8988](https://github.com/qgis/QGIS/pull/8988) och [PR #9019](https://github.com/qgis/QGIS/pull/9019) | [PR #9027](https://github.com/qgis/QGIS/pull/9027) och [direkt incheckning](https://github.com/qgis/QGIS/commit/9ea7f1efa44c47d4070a1623b18059014e658017) |
| Krasch i Processing\....qgis:snapgeometries | [#18497](https://issues.qgis.org/issues/18497) | [PR #8966](https://github.com/qgis/QGIS/pull/8966) | [PR #9010](https://github.com/qgis/QGIS/pull/9010) |
| QgsExternalResourceWidgetWrapper kraschar | [#20140](https://issues.qgis.org/issues/20140) | Dubblett |  |
| Krasch vid redigering av vektor i CRS 4326 som omprojiceras till CRS 3857 | [#19579](https://issues.qgis.org/issues/19579) | [Föreslagen PR för libspatialindex](https://github.com/libspatialindex/libspatialindex/pull/126) |  |
| Det går inte att lägga till nya objekt i PostGIS via attributfönstret | [#20523](https://issues.qgis.org/issues/20523) | Fungerar för mig |  |
| Det går inte att ta bort ett villkor från ett fält när det har sparats | [#20516](https://issues.qgis.org/issues/20516) | [PR #9032](https://github.com/qgis/QGIS/pull/9032) | [PR #9229](https://github.com/qgis/QGIS/pull/9229) |
| QGIS 3.5 läser inte in eller sparar flerdimensionella matriser korrekt i PostGIS-lager | [#20872](https://issues.qgis.org/issues/20872) | [PR #9048](https://github.com/qgis/QGIS/pull/9048) | Återstår |
| Problem med uppdatering av attributtabellen när objekt tas bort från en Shape-fil | [#18421](https://issues.qgis.org/issues/18421) | [PR #9152](https://github.com/qgis/QGIS/pull/9152) | [PR #9214](https://github.com/qgis/QGIS/pull/9214) |
| Problem med objekt-ID för QgsVectorLayer från SpatiaLite | [#20633](https://issues.qgis.org/issues/20633) | Fungerar i 3.5 och 3.4-grenen (inte i 3.4.4) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Julien Cabieces](https://oslandia.com/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Verktygstipset för snappning fungerar inte när verktyget Avancerad digitalisering är aktiverat | [#18441](https://issues.qgis.org/issues/18441) | Kan inte återskapas med 3.5 |  |
| Ta bort gamla inställningar för vertexmarkörer | [#17366](https://issues.qgis.org/issues/17366) | Fungerar som avsett |  |
| Snappningsalternativ i meter avrundas till heltal | [#20829](https://issues.qgis.org/issues/20829) | [PR #9168](https://github.com/qgis/QGIS/pull/9168) |  |
| Gör det möjligt att returnera en SHP-fil om OGR saknar stöd för GPKG | Ej rapporterat | [PR #9037](https://github.com/qgis/QGIS/pull/9037) |  |
| Åtgärda qgsRound för negativa tal | [#20861](https://issues.qgis.org/issues/20861) | [PR #9030](https://github.com/qgis/QGIS/pull/9030) och [PR #9025](https://github.com/qgis/QGIS/pull/9025) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Loïc Bartoletti](https://oslandia.com/)
### Funktion: Felrättningar av Victor Olaya
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| Algoritmen Create grid: Problem med referenspunkten vid beräkning av Y-koordinater | [#20966](https://issues.qgis.org/issues/20966) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/e3516ab1b46137db36f3b7dbf4e4f2ee2df1eb70) |  |
| Fel i Processing-modellredigeraren | [#20609](https://issues.qgis.org/issues/20609) | Inte längre ett problem. Går inte att återskapa. Ärendet har stängts av den som rapporterade det |  |
| Tillåt inte filindata för tabeller eller vektorlager om det finns beroende fält | [#21055](https://issues.qgis.org/issues/21055) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/6eaa511eed775ce36328a3e1465c32dfb82507aa) |  |
| Avaktivering eller avinstallation av en insticksmodul orsakar Python-fel när en Processing-modell ska redigeras | [#19607](https://issues.qgis.org/issues/19607) | [PR #8957](https://github.com/qgis/QGIS/pull/8957) |  |
| PostGIS-databasväljaren för utdata listar inte scheman i den valda databasen | [#21099](https://issues.qgis.org/issues/21099) | [PR #9004](https://github.com/qgis/QGIS/pull/9004) |  |
| Regression: Processing-modellernas utdata tilldelas inte de angivna stilarna | [#20573](https://issues.qgis.org/issues/20573) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/eb47288fac06692748c7017f6f125a1fc66e9561) |  |
| QGIS 3: SagaUtils.py misslyckas när kommandot innehåller icke-latinska tecken | [#18617](https://issues.qgis.org/issues/18617) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[Processing\] Felaktig hantering av språkinställningar i sökvägen till utdata | [#19351](https://issues.qgis.org/issues/19351) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[Processing\] SAGA-algoritmer kan inte skapa andra utdataformat än SHP | [#21089](https://issues.qgis.org/issues/21089) | [PR #9002](https://github.com/qgis/QGIS/pull/9002) |  |
| Utbredningsväljaren visar lager utan rumslig komponent (tabeller utan geometri) | [#21129](https://issues.qgis.org/issues/21129) | [PR #9034](https://github.com/qgis/QGIS/pull/9034) (uppdaterad av Nyall i [PR #9038](https://github.com/qgis/QGIS/pull/9038)) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av Victor Olaya
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| GeoTIFF med 32-bitars flyttal visas som svart. Fungerade i 2.18 och 3.0 men inte i 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [Incheckning i GDAL master](https://github.com/OSGeo/gdal/commit/e261b7ff4fa15e762f7f3a73ff3dbc965181d991) och [incheckning i GDAL 2.4](https://github.com/OSGeo/gdal/commit/0a3d241f96e83b86073efc86b51376c7cd5f6e4f) | - |
| ODS-tabeller läses inte in korrekt i QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | [Incheckning i GDAL master](https://github.com/OSGeo/gdal/commit/ee6278f8dd1be7064db87be87fe31fa8943730ec) och [incheckning i GDAL 2.4](https://github.com/OSGeo/gdal/commit/4e84cd44868e3b91def41057b7adf28767b4c273) | - |
| Attributen i attributtabellen stämmer inte med attributen i identifieringsresultaten eller etiketterna för ett WFS-lager | [#20865](https://issues.qgis.org/issues/20865) | [PR #9105](https://github.com/qgis/QGIS/pull/9105) | [PR #9113](https://github.com/qgis/QGIS/pull/9113) |
| Fel vid inläsning av KML | [#20173](https://issues.qgis.org/issues/20173) | [Incheckning i GDAL master](https://github.com/OSGeo/gdal/commit/467b088edd18f90744bccac9ff6d83a6a5d92d93) och [incheckning i GDAL 2.4](https://github.com/OSGeo/gdal/commit/ec4bd32cd591b672274383f7c06da1d58a2a3500) | - |
| Zooma till lager reagerar inte på filtrerade WFS-lager | [#20742](https://issues.qgis.org/issues/20742) | [PR #9118](https://github.com/qgis/QGIS/pull/9118) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/8834ec78207c091175cb0f48b518b6d2988f337d) |
| Bearbetningen av GeoJSON tar tio gånger längre tid i 3.4 | [#21085](https://issues.qgis.org/issues/21085) | [Incheckning i GDAL:s huvudgren](https://github.com/OSGeo/gdal/commit/bd668db37eb6f176226ebbe7efe34cfac86a3cf6a) och [incheckning i GDAL 2.4](https://github.com/OSGeo/gdal/commit/d6c38adfa28f75da0630f3e3ac26dbb501fc361e) |  |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Felrättningar av Martin Dobias
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[vertexverktyget\] Åtgärda problemet med att dolda lager kan redigeras | [#18434](https://issues.qgis.org/issues/18434) | [PR #8992](https://github.com/qgis/QGIS/pull/8992) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/2ad47198c446a1f541dca195439bb432da0dce6a) |
| \[vertexverktyget\] Åtgärda tillägg av vertex till polygonens första segment | [#20774](https://issues.qgis.org/issues/20774) | [PR #9024](https://github.com/qgis/QGIS/pull/9024) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/4423caff0994de64185fcc7b3acb5058ca047c14) |
| \[vertexverktyget\] Missvisande meddelande när alla noder i en ring eller del tas bort | [#17754](https://issues.qgis.org/issues/17754) | Inte åtgärdat! Kräver en ganska omfattande rättning |  |
| \[vertexverktyget\] Förbättra högerklicksbeteendet vid val av låst objekt | Ej tillämpligt | [PR #9052](https://github.com/qgis/QGIS/pull/9052) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Högerklick för att växla mellan redigerbara objekt | Ej tillämpligt | [PR #9087](https://github.com/qgis/QGIS/pull/9087) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Små förbättringar av användarupplevelsen | Ej tillämpligt | [PR #9116](https://github.com/qgis/QGIS/pull/9116) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Två ytterligare förbättringar av användarupplevelsen | Ej tillämpligt | [PR #9130](https://github.com/qgis/QGIS/pull/9130) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertexverktyget\] Några fler förbättringar av användarupplevelsen | [#21283](https://issues.qgis.org/issues/21283) | [PR #9222](https://github.com/qgis/QGIS/pull/9222) | [PR #9227](https://github.com/qgis/QGIS/pull/9227) |

Funktionen finansierades av [QGIS user group Germany](https://www.qgis.de/)

Funktionen utvecklades av [Martin Dobias](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[postgis\] Åtgärda skapandet av nya lager med böjd geometrityp och stöd för Z/M | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/07746dbc0e5b34e31e85e944fc6f53113721a696) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/a61abe5bb3b4c1b633f2f76b69a7f274abeb33d3) |
| \[kategoriserad\] Åtgärda tomma lager vid användning av kategoriserad återgivare | [#21188](https://issues.qgis.org/issues/21188) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7714bfbfbe6acec1c193365a173c822cb72c4361) | Ej tillämpligt |
| Meddelandet om ogiltig datakälla visas alltid efter att vektorlager dragits till QGIS-fönstret | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/a1d8d9ae5d8ff5130e3ccd179617b1e9c0bf4062) | Ej tillämpligt |
| \[processing\] Buffertalgoritmen ska alltid exportera multipolygonlager | [#21191](https://issues.qgis.org/issues/21191) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/f22f182bcfd7b7f5b5d8f782f3df08ee9d705115) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/f4866402f7ecf759598e652d5d640dd1fdc48c50) |
| \[processing\]\[gdal\] Åtgärda att fältnamnet för polygonisering ignoreras | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/06d5b996bfc37f2877ecbf708af608952420ed45) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/ae21d07d4b082ede7b56941aaa1ce57fad8cdb9a) |
| \[processing\] Gör det möjligt att ange matrisparametrar korrekt för underordnade modellalgoritmer | [#20914](https://issues.qgis.org/issues/20914) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/eeff02fc14b96a6d3f95ac2122d1d82654dcf268) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/d5900557bdb25f4e285638bf1de85f43430ba15d) |
| \[processing\]\[gdal\] Se till att GDAL-algoritmerna returnerar RÄTT genererat filnamn för utdata | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c93775f6b177ab2f64bd347c9a6f78896cee78dd) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/93c135f97cad06a1ff703ae1839397f14cb82b3d) |
| \[processing\]\[gdal\] Åtgärda felaktig definition av parametern extra_param för gdal_warp | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/f54f5a4fe70792f4d7ea376e28edad88c4d35d4a) | Ej tillämpligt |
| Möjliggör exakt beräkning av symbolstorlekar med blandade lagerenheter | [#21143](https://issues.qgis.org/issues/21143) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/867e39947b3f24d0b7714cd44e28126b61769340) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/33987fa5505ebc4cb9d83c195c49e5938f7c1f73) |
| Åtgärda låsning när WMS-inloggningsuppgifter efterfrågas | [#20826](https://issues.qgis.org/issues/20826) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/c9e761649820f8444a41da5e18850061b207c09c) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/ad6e1566a70d4f1a9d959a4de9f18bcae9dbd566) |
| Åtgärda olika dödlägen och krascher i nätverksbegäranden, särskilt vid SSL-fel eller tidsgränser | Flera | Flera | Ej tillämpligt \-- alltför ingripande |
| \[processing\]\[saga\] Åtgärda definitionen av algoritmen Multiple regression points/grids | [#21146](https://issues.qgis.org/issues/21146) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/4f8e2317d796881f942bbc6bdcbe60f3470f48fe) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/1916a7fd7ae4a3d5bb767bde76f3042dfd0a7474) |
| \[processing\] Visa inte lager utan geometri i utbredningsväljaren | [#21129](https://issues.qgis.org/issues/21129) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/5bfec27938ff95cd65c1cf5b88cc13ce26ca1d5d) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/06ee13263d842ea0d7e188107cb9033893b6c75f) |
| \[layouts\] Lägg till en kryssruta för att inaktivera rasterindelning i plattor vid PDF-/SVG-export | [#19500](https://issues.qgis.org/issues/19500) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/60b8d05278cd8133e1c06108ba875960d56e90e5) | Ej tillämpligt \-- alltför ingripande |
| Åtgärda att tomma strängar i proxyns undantagslista gör att proxyn hoppas över för ALLA värdar | [#20213](https://issues.qgis.org/issues/20213) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/cf1cf0fe455a42edf6db4ab9fa07c1ad641b16cb) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/34625110327c5bec4969c2a42cfa8c210bd3b630) |
| Undvik att projektet markeras som ändrat direkt när det öppnas | Ej tillämpligt | [Direkt incheckning](https://github.com/qgis/QGIS/commit/394e5d8d76480c1235c49e46d52f5f4a277cf824) | Ej tillämpligt |
| Åtgärda att projektet försvinner vid sparande i QGZ-format om sökvägen innehåller andra tecken än ASCII | [#19567](https://issues.qgis.org/issues/19567) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7d7462c33334a501167813d720fb2589d3c579ec) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/bfef851b1ca98a2c45117a2b1f911f7f1b7155b1) |
| Åtgärda utvärderingen av datadefinierade egenskaper för undersymbolers undersymboler | [#18384](https://issues.qgis.org/issues/18384) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/9cf2ff31d86e6b7671aaca137a60a7b7a975ef62) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7e25cea7e939248c8816d2739ccd44a31c606f11) |
| Åtgärda att algoritmen för kortaste väg kan ta en ”genväg” vid användning av nätverk i geografiska koordinater | [#20997](https://issues.qgis.org/issues/20997) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/e75a88825665e7bb43c6c3cd1b2c22037cd29784) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/a3428e5f92b8b98cc753de0e9366f36e7ecc018e) |
| Åtgärda att projektinläsningen aldrig slutförs när projektet har inbäddade lager | [#21012](https://issues.qgis.org/issues/21012) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/7ad4b05112af0c35bd9a8e0526e8823a6b695335) | [Direkt incheckning](https://github.com/qgis/QGIS/commit/6584fb295aed03c3167d056e1bac59a808a1abb5) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)
### Funktion: Felrättningar av Hugo Mercier
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Bakåtporterad incheckning för 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.4.1 kraschar vid åtkomst till objektets metoder | [#20752](https://issues.qgis.org/issues/20752) | Stängt |  |
| Felaktig storleksbegäran med ett georefererat raster | [#8272](https://issues.qgis.org/issues/8272) | Går inte längre att återskapa i 3.5 |  |
| PostgreSQL: Tomma SAVEPOINTS | http://issues.qgis.org/issues/17535 | Inte längre tillämpligt |  |
| Intervallkomponenten följer inte standardvärdet för en kolumn som inte får vara NULL | [#20831](https://issues.qgis.org/issues/20831) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) och [PR #9033](https://github.com/qgis/QGIS/pull/9033) |  |
| Intervallkomponenten ger NULL-värde i attributformuläret eller attributtabellen | [#21125](https://issues.qgis.org/issues/21125) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Avancerad ändring och snappning i QGIS 3.4.1 blockerar QGIS | [#20568](https://issues.qgis.org/issues/20568) | Stängt |  |
| Vertexmarkörer visas felaktigt för multipolygonobjekt | [#19909](https://issues.qgis.org/issues/19909) | [PR #9036](https://github.com/qgis/QGIS/pull/9036) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Kaskadstyrning i formulär | [#11264](https://issues.qgis.org/issues/11264) | Bedömt, stängt |  |
| \$length är felaktigt i uttryck | [#19355](https://issues.qgis.org/issues/19355) | [PR #9063](https://github.com/qgis/QGIS/pull/9063) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |

Funktionen finansierades av [QGIS.ORG:s givare och sponsorer](https://www.qgis.org/)

Funktionen utvecklades av [Hugo Mercier](https://oslandia.com/)

{{<content-end >}}
