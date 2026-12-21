---
draft: 'true'

---
# Historisk ortnamnsförteckning över Krim
Varje dag tar osmanister världen över fram värdefullt material i sin forskning, men materialet är inte alltid tillgängligt för forskare med liknande intressen. Syftet med OpenOttoman (Amy Singer, OpenOttoman: A Collaborative Platform for Digital Scholarship, <https://networks.hnet.org/node/11419/discussions/166360/openottoman-collaborative-platform-digital-scholarship>, 2017) är att stimulera framtagningen av sådant material och ge öppen och enkel tillgång till det. OpenOttoman-portalen

Den främsta källan till uppgifterna i HGC-databaserna är Jankowskis ordbok över ortnamn på Krim före den ryska tiden (Henryk Jankowski, Historical-Etymological Dictionary of Pre-Russian Habitation Names of the Crimea, Brill, Leiden, 2006). Källan innehåller en karta som visar 137 befolkade platser. Av dessa har 99 kopplats till befintliga platser i GeoNames-databasen. Det är dessa som utgör posterna för befolkade platser i HGC, med latitud och longitud hämtade från GeoNames.

Jankowskis karta visar också gränserna för sex provinser och 43 distrikt. HGC:s positioner för dessa objekt är regionernas ungefärliga mittpunkter, beräknade utifrån gränserna på kartan. HGC innehåller poster för 14 av de 16 floder som visas på Jankowskis karta och ytterligare 61 floder för att underlätta lokaliseringen av befolkade platser samt distrikts- och provinsgränser.

Höjddata från Shuttle Radar Topography Mission (SRTM), som finns på <https://lta.cr.usgs.gov/SRTM1Arc>, införlivades i en baskarta över regionen på Jankowskis karta. Distrikts- och provinsgränserna uppskattades med hjälp av kartan och terrängföreteelser som floder, höjdryggar och dalar där gränserna var svåra att följa. Flodernas positioner i ortnamnsförteckningen är mynningarnas latitud och longitud från GeoNames. Som framgår av tabell 1 omfattar HGC tre separata uppsättningar databaser som finns på <http://epublications.marquette.edu/ottoman_crimea/>. Där finns också ett projekt med namnet HGC-QGIS-Project.qgs. När projektet öppnas i QGIS visas resultatet i figur 1. I floddatabaserna för KML och shapefiler ritades floderna av i QGIS med hjälp av terrängkartan i Google Maps.

![Tabell 1: ortnamnsdatabaser](./images/usa_polczynski_table1.png){.align-right}

När projektet öppnas i QGIS visas resultatet i figur 1. I floddatabaserna för KML och shapefiler ritades floderna av i QGIS med hjälp av terrängkartan i Google Maps.

![Figur 1: HGC-QGIS-Project.qgs öppnat i QGIS.](./images/usa_polczynski_figure1.png){.align-right}

Tabell 2 visar fälten i HGC-databasen. Lägg märke till hur varje plats i databasen får ett unikt ID. Eftersom varje plats hos Jankowski är kopplad till en plats i GeoNames och varje plats i GeoNames har ett unikt ID i form av en URL, fungerar platsens GeoNames-URL som unik identifierare för platsen i HGC.

![Tabell 2: fält i HGC-databasen.](./images/usa_polczynski_table2.png){.align-right}

ID:t kan öppnas i en webbläsare och visar då automatiskt en GeoNames-karta med platsen i centrum, som i figur 2.

![Figur 2: URL-ID:t för Qarağy öppnas i en webbläsare.](./images/usa_polczynski_figure2.png){.align-right}

Som framgår av tabell 2 har databaserna för distrikt, provinser och floder samma fält som för befolkade platser, förutom att fältet Page lämnas tomt eftersom distrikt, provinser och floder saknar poster i Jankowskis ordbok. De tilldelas URL-ID:n på samma sätt som befolkade platser. I tabell 2 är därför fältet Part of för platsen Qarağy GeoNames-URL:en för Tarɣan, distriktet där platsen ligger. Fälten Code och Class använder GeoNames nomenklatur. Koden P gäller generellt befolkade platser och klassen PPLH (underkod) gäller historiska befolkade platser som inte längre finns.

Fältet Confidence anger hur tillförlitliga uppgifterna i en viss databaspost bedöms vara. Eftersom alla befolkade platser i HGC kan kopplas till befintliga platser i GeoNames tilldelas de tillförlitlighetsnivå 1. Floderna tilldelas också nivå 1 eftersom de har ritats av direkt från Google Maps.

Utöver att vara en användbar ortnamnsförteckning skulle HGC framför allt fungera som testmiljö och användningsfall för hur andra ortnamnsförteckningar över den osmanska världen kunde införlivas i OOP. Erfarenheterna från projektet har lett till ett nytt projekt för att lokalisera omkring 3 000 befolkade platser, floder, vadställen, forsar, öar, skogar, berg och dalar på en uppsättning kartor över Ukraina från 1600-talet, skapade av Guillaume Le Vasseur, sieur de Beauplan. Projektet stöder direkt en av huvudforskarnas studier av gränsområdet mellan polsk-litauiska samväldet och Osmanska riket. Mer allmänt svarar arbetet mot det behov av ortnamnsförteckningar över den osmanska världen som OpenOttoman-initiativet uttryckt (<http://openottoman.org>).
## Författare
Figur 3: Michael och Mark Polczynski

![Michael and Mark Polczynski](./images/usa_polczynski_authors.jpg){.align-left}

Michael Polczynski (<Michael.Polczynski@georgetown.edu>) undervisar vid Georgetown University. Hans arbete gäller den tidigmoderna osmanska och öst- och centraleuropeiska historien, gränsområdenas historia, historisk geografi, diplomati och idéhistoria. Han studerar också Eurasien under senmedeltiden och europeiska emigranter i Osmanska riket på 1800-talet. Han arbetar mycket med historiskt GIS och driver flera akademiska nätgemenskaper.

Mark Polczynski (<mark_polczynski@marquette.edu>) är pensionerad från ingenjörsfakulteten vid Marquette University och ger för närvarande teknisk hjälp till OpenOttoman (openottoman.org), ett framväxande gränsöverskridande digitalt samarbete inom forskning och offentlig historieskrivning med fokus på den osmanska världen.
