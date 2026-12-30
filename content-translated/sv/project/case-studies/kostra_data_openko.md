---
HasBanner: false
archived: false
date: 2026-03-23
draft: false
featured: true
section: projekt
sidebar: true
thumbnail: images/thumbnail_openko.webp
title: Fria KOSTRA-data på openko.de
type: case-study

---
{{<content-start >}}
# Fria KOSTRA-data på openko.de
Artikeln presenterar projektet [openko.de](https://www.openko.de/), som tillhandahåller **KOSTRA-data kostnadsfritt i strukturerad och användarvänlig form**. Stora delar av plattformens innehåll skapades med QGIS.
## Om KOSTRA
KOSTRA, även kallat KOSTRA-DWD, är en katalog över kraftig nederbörd som publiceras av Tysklands meteorologiska tjänst (Deutscher Wetterdienst, DWD). Förkortningen står för *Coordinated Heavy Precipitation Regionalization and Evaluation* (tyska ”Koordinierte Starkniederschlagsregionalisierung und -auswertung”).

Katalogen innehåller rasterdata om nederbördsmängder och intensiteter beroende på nederbördens varaktighet och återkomsttid. Datamängden täcker hela Tyskland.

I årtionden var KOSTRA-data endast tillgängliga mot avgift från DWD. Efter en ändring av DWD-lagen 2017 blev dessa data fritt tillgängliga.

Uppgifterna finns med och utan geografisk referens, men strukturen är inte särskilt användarvänlig och kräver vana användare. Välstrukturerade PDF-tabeller med sammanställda nederbördsvärden kostar fortfarande pengar, för närvarande 70 euro exklusive skatt per rutcell.
## Vad är openko.de?
Sedan 2022 har webbplatsen openko.de erbjudit över **21 000 alternativa PDF-tabeller och kartor** för kostnadsfri hämtning. Varje PDF innehåller, utöver tabelluppgifterna, en karta som visar var motsvarande rutcell ligger.

![Exempel på en del av en KOSTRA-tabell i PDF-format med karta](../images/screenshot_pdf_example_table_and_map.webp)

Du hittar rätt KOSTRA-rutcell via en webbkarta ([Interaktiv karta KOSTRA-DWD-2020](https://www.openko.de/kostra-dwd-2020-tabellen-kostenlos-herunterladen/)) med inbyggd adressökning. Klicka på ”Interaktive Karte KOSTRA-DWD-2020” för att öppna kartan.

![Val av rutor via webbkartan](../images/screenshot_qgis2web_raster_selection.webp)

Projektet har fått ett mycket gott mottagande. Användarna är främst teknikkonsulter, byggföretag och myndigheter som behöver KOSTRA-data för att utforma och kontrollera vattenbyggnadsinfrastruktur. Universitet använder också openko.de för att ge studenter enkel tillgång till KOSTRA-data.

Projektets framgång kan också uttryckas i siffror. Från starten i juli 2022 till mars 2026 hämtades **över 200 000 tabeller**. Med DWD:s pris på 70 euro per tabell motsvarar det ett **sammanlagt värde på över 14 000 000 euro**!
## Så skapades openko.de och vilken roll QGIS spelade
Tabellerna skapades med **QGIS layoutverktyg** och visar hur QGIS standardfunktioner kan omvandla rådata till välstrukturerade och visuellt tilltalande resultat.

För att förenkla bearbetningen i QGIS slogs nederbördstabellerna först samman till en enda CSV-fil med ett Python-skript. Resultatet är ett dataset på över 45 MB som **innehåller 351 759 rader och över 10,2 miljoner dataposter**.

Varje rad innehåller ett rutnätscells-ID så att uppgifterna kan kopplas rätt. I layouten sammanförs nederbördsvärden och osäkerhetsuppgifter i tabeller.

Metoden fungerade bra för det mindre datasetet KOSTRA-DWD-2010, men med KOSTRA-DWD-2020 uppstod prestandaproblem. Att generera **atlasen** krävde mycket lång bearbetningstid eftersom data behövde läsas in på nytt för varje rutcell. En grov uppskattning visade att omkring 16 000 tabeller skulle ta cirka 11 dagar att skapa.

Lösningen var enkel. Datasetet delades i fyra delar och tabellerna skapades samtidigt i fyra parallella QGIS-instanser. Det minskade den totala bearbetningstiden till ungefär en dag.

Ytterligare Python-skript utvecklades för att:
- Skapa hämtningssidor i HTML-format med metadata som kommuner, delstater och postnummer
- Ladda upp förhandsbilder och PDF-filer via WordPress API

Webbkartan skapades med [insticksmodulen qgis2web](https://plugins.qgis.org/plugins/qgis2web/). Den innehåller bara två lager, en topografisk baskarta och rasterrutnätet.

Hämtningslänkar skapas systematiskt utifrån rutcellernas id så att varje objekt får en direktlänk till sin hämtningssida. När du klickar på en rutcell öppnas ett popupfönster med rätt länk till sidan.
## Datakällor
Följande öppna datakällor användes:
- KOSTRA-data från DWD:<br />https://opendata.dwd.de/climate_environment/CDC/grids_germany/return_periods/precipitation/KOSTRA/
- Den topografiska baskartan TopPlusOpen från den federala myndigheten för kartografi och geodesi (Bundesamt für Kartographie und Geodäsie):<br />https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/Datenquellen_TopPlusOpen.html

## Framtidsutsikter
Ett REST-API ([REST API](https://www.openko.de/rest-api-kostra-dwd-2020/)) har nyligen utvecklats för åtkomst till KOSTRA-data. Det finns nu i en betaversion och fungerar tillförlitligt.

Den officiella lanseringen planeras till juli 2026, samtidigt som openko.de firar fyra år. Den blir en del av en fullständig omarbetning av webbplatsen som också ska **införa fler dataformat** utöver nuvarande PDF-filer.
## Författare
![Alexander Altnöder](../images/alexander_altnoeder.webp)

Alexander Altnöder är ingenjörsgeolog i Ruhrområdet i Tyskland. Han arbetar mycket med GIS och programmering både yrkesmässigt och privat.

{{<content-end >}}
