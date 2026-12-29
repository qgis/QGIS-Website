---
HasBanner: false
draft: false
releaseDate: '2018-06-22'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.2
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.2{#changelog32 }
![bild1](images/projects/8f04d904f903b8bff930e6c968fe46928e6cc012.png)

Utgivningsdatum: 2018-06-22

QGIS bästa utgåva någonsin! QGIS 3.2 innehåller en mycket lång lista med nyheter – här försöker vi beskriva höjdpunkterna. QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom [donationer]({{< ref "/funding/donate.md" >}}), [stödmedlemskap]({{< ref "/funding/membership.md" >}}) eller bidrag till koden, dokumentationen, webbplatsen och så vidare.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete eller finansierar andra som gör det. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår [givarlista]({{< ref "/funding/donate.md" >}}). Om du vill bli officiell stödmedlem kan du läsa mer på [sidan om stödmedlemskap]({{< ref "/funding/membership.md" >}}). Stödet hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning. Nedan finns en fullständig lista över aktuella stödmedlemmar. Ett varmt tack till alla våra supportrar!

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Sponsorer för QGIS version 3.2
Ett särskilt tack till alla våra [stödmedlemmar, sponsorer och givare]({{< ref "/funding/membership.md" >}}) som hjälpt oss att möjliggöra denna utgåva!
## Allmänt
### Funktion: Det nya komprimerade projektformatet .qgz är nu standard
QGZ lades till som ett valfritt format i version 3.0. När formatet blir standard blir det mycket enklare att gå över till en behållare som kan innehålla resurser som SVG-filer, offlinedata i GPKG, färgramper, insticksmoduler eller skript.

![bild29](images/entries/15e0d291ccc9722a61ed5d2611d3ac4c0eef3685.png.400x300_q85_crop.webp)

Funktionen utvecklades av [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Funktion: Filtrera fältvärden i Frågebyggaren
När du skapar ett nytt uttrycksfilter i frågebyggaren kan du nu filtrera panelen med förhandsvisade fältvärden.

![bild30](images/entries/731d930d07ca6d35f6bff727ef94a6322fcf21d0.gif.400x300_q85_crop.webp)

Funktionen utvecklades av [Salvatore Larosa](https://github.com/slarosa)
### Funktion: Helskärmskarta med Ctrl-Shift-Tab
Utöver Ctrl-Tab kan du nu använda Ctrl-Shift-Tab för att visa enbart kartan, utan verktygsfält eller knappar. I kombination med F11 försvinner även fönsterrubriken. Det passar bra för kartprojektion i helskärm med projektor eller på stora skärmar. Det går fortfarande att zooma och panorera! (Baserat på arbete av Mathieu Pellerin)

![bild31](images/entries/e05bfa8d423465a0ec6697fac1d21dfeee177aea.png.400x300_q85_crop.webp)

Funktionen utvecklades av Richard Duivenvoorde
## Kartverktyg
### Funktion: Kartverktyget Förenkla kan nu också jämna ut objekt
Kartverktyget Förenkla objekt har bytt namn till ”Förenkla/Jämna ut objekt” och stöder nu interaktiv utjämning av objekt.

![bild2](images/entries/eca7851f8710661b929a99722afd28707f5926b3.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Identifieringsverktyg med fler alternativ
Med förbättringarna kan användaren nu använda verktyg liknande dem för markering för att identifiera flera objekt.

Funktionen finansierades av Leicestershire County Council och East Hampshire District Council

Funktionen utvecklades av [Martin Dobias och Viktor Sklencar](https://www.lutraconsulting.co.uk)
### Funktion: Spara även expanderat eller hopfällt tillstånd för noder i kartteman
Varje karttema sparar nu också vilka lager, grupper och poster i teckenförklaringen som är utfällda. När ett karttema väljs tillämpas dessa tillstånd i lagerträdet.

![bild3](images/entries/0cfc7d80448436d67a4b1e92773e66eda5900a57.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet](https://www.arpa.piemonte.it/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
### Funktion: Automatiskt läge för ”Zooma till markering” i nya kartvyer
En ny kartvy kan konfigureras att automatiskt zooma till den aktuella markeringen. Detta kan kombineras med olika kartteman, som i exemplet.

![bild4](images/entries/17848d809ce5a999115619ace229b6f07dba272a.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [Technology One](https://www.technologyonecorp.com/)

Funktionen utvecklades av [Nathan Woodrow](https://nathanw.net/)
### Funktion: Välj förenklingsmetod för kartverktyget Förenkla
Det gör det möjligt att använda olika tekniker för förenkling i det interaktiva kartverktyget, däribland den mer kartografiskt tilltalande förenklingsalgoritmen ”Visvalingam”.

![bild5](images/entries/085ad891fdc2b416a89603a6962544d165f2cef1.PNG.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Lägg till zoomning till relaterade objekt i formulär
En ny knapp visas i underformuläret för objektattribut när en eller flera poster i en relaterad tabell är markerade. Knappen zoomar kartan till dessa objekt om de har geometrier.

![bild6](images/entries/697d671bf6227445e10f9c899c0740b4225c1e7f.PNG.400x300_q85_crop.webp)

Funktionen utvecklades av Jürgen Fischer
### Kartesiska areor, längder och omkretsar i identifieringsresultaten
I QGIS 3.2 visas nu både ellipsoidiska och kartesiska areor, längder och omkretsar separat i panelen med identifieringsresultat. De två skilda mätningarna hjälper användarna att förstå möjliga problem i area- eller avståndsberäkningar som orsakas av felaktiga val av projektion eller ellipsoid.

![bild7](images/entries/28e185f928be7d08fd2971828a1daed53c224394.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Uttryck
### Funktion: Nya uttrycksfunktioner
- color_grayscale_average()
- color_mix_rgb()
- flip_coordinates()
- wedge_buffer()
- tapered_buffer()
- buffer_by_m()

Nya variabler:
- \@project_home
- \@project_author
- \@project_abstract
- \@project_creation_date
- \@project_identifier
- \@project_keywords

Funktionen utvecklades av Mathieu Pellerin och Nyall Dawson
### Funktion: En mer hjälpsam uttrycksbyggare
Uttrycksbyggaren gör det nu enklare att bygga uttryck i QGIS!
- Uttrycksbyggaren visar nu beskrivningen av datadefinierade värden, inklusive intervallet av förväntade värden från uttrycket
- Ctrl+klick på ett funktionsnamn i det aktuella uttrycket öppnar automatiskt hjälpen för funktionen
- Den visar nu indikatorer för de delar av uttrycket som innehåller fel
- Den visar en fullständig lista över felmeddelanden från tolkningen av uttrycket

![bild8](images/entries/a296b411a0950f6bbd9af3c3cffec90b509b6e78.png.400x300_q85_crop.webp)

Funktionen finansierades av [Technology One](https://www.technologyonecorp.com/)

Funktionen utvecklades av [Nathan Woodrow](https://nathanw.net/)
## Användargränssnitt
### Funktion: Indikatorer för filtrerade kartlager i lagerpanelen
Huvudfönstrets lagerträd (innehållsförteckningen) stöder nu indikatorer som visas när ett vektorlager har ett filter. Det gör det lättare att förstå att bara en del av alla data visas. Klicka på indikatorns ikon för att öppna frågebyggaren.

Detta lägger till ett litet ramverk för extra ikoner bredvid lager- och gruppnamn i lagerträdet. Indikatorerna kan ha verktygstips som ger ytterligare information. När användaren klickar på en indikator skickas dessutom en signal, och egna åtgärder kan definieras. Indikatorerna kan framöver användas för att diskret visa olika slags information, till exempel:
- kartlager med ogiltiga geometrier
- kartlager med undantag vid omprojektion i realtid
- kartlagret saknar datakälla
- kartlager med ogiltigt CRS

![bild9](images/entries/ff2206aa7147ca68357ea4e3a1354bc231fb49cc.png.400x300_q85_crop.webp)

Funktionen finansierades av [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet](https://www.arpa.piemonte.it/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
### Funktion: Tillåt anpassning av prefix för sökfilter
Prefixen för sökfilter kan nu anpassas på fliken ”Sökare” i programinställningarna

![bild10](images/entries/d45b0ff62c8013eed8171c3bc42c9cdacc7dac10.png.400x300_q85_crop.webp)

Funktionen finansierades av [QGIS User Group Switzerland](https://qgis.ch)

Den här funktionen utvecklades av [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Funktion: Öppna vektor- och rasterdata från HTTP(S), FTP eller molntjänster
I version 3.2 har datakällhanterarens paneler för vektor och raster uppdaterats för att förenkla öppning av datamängder som lagras på HTTP(S)-, FTP- eller molntjänster. Grundläggande autentisering för HTTP(S) stöds.

![bild11](images/entries/06e06201fb4db385ae14d6932353ce0b0b035e83.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Snabbkalkylator i sökfältet
I QGIS 3.2 kan du beräkna enkla uttryck (faktiskt vilket QGIS-uttryck som helst, så det går även att använda aggregat och liknande) genom att skriva ”= ” följt av ett uttryck i sökfältet. Om uttrycket är giltigt kan du kopiera resultatet till Urklipp.

Om du till exempel skriver ”= 10/3” visas sökposten ”Kopiera ’3.3333333’ till urklipp”.

![bild12](images/entries/873ea8846c5f2f2cea56e8d4602bb41ac0567d7d.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Kortkommandon för att växla paneler
Ctrl+{no} kortkommando

Funktionen finansierades av [Technology One](https://www.technologyonecorp.com/)

Funktionen utvecklades av [Nathan Woodrow](https://nathanw.net/)
### Funktion: Sök efter bokmärken i sökaren
Gör det möjligt att söka efter rumsliga bokmärken. Dubbelklicka på ett sökresultat för att zooma till bokmärket.

Kort video: <https://www.youtube.com/watch?v=ymW4TU8QWy4>

Det nya filtret har prefixet ”b” och visningsnamnet tr( ”Spatial bookmarks” ).

Funktionen utvecklades av Klavs Pihlkjær
### Funktion: Åtgärderna Stäng och Återställ projekt
Två nya åtgärder har lagts till i menyn ”Projekt”
- ”Stäng”: Stänger det aktiva projektet och återgår till listan ”Senaste projekt” i QGIS
- ”Återställ”: Återställer det aktiva projektet till senast sparade tillstånd och kastar alla osparade ändringar

![bild13](images/entries/3801ee06f51aa6517fd1c4a5de5eafffd4114f71.png.400x300_q85_crop.webp)

Funktionen utvecklades av Nathan Woodrow, Nyall Dawson
### Funktion: Indikator för osparade ändringar i namnlisten
QGIS 3.2 följer nu det vanliga sättet att visa osparade ändringar i det aktuella projektet genom att lägga till ett ”\*” före projektnamnet i programmets namnlist. Då ser du direkt om du har osparade ändringar!

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Ställ in fördröjning för karttips
Funktionen utvecklades av jdugge
### Funktion: Flytta lager eller grupp överst i lagerpanelen
Flyttar markerade lager eller grupper överst i lagerpanelen.

Funktionen utvecklades av Mie Winstrup
### Funktion: Knapp för att kopiera statistikpanelens innehåll till urklipp
Det går nu att kopiera statistikrutan med utdata från statistikpanelen till urklipp.

![bild14](images/entries/0d1f4be90052251c05a1fc351dd099aaa92c65f7.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Sök efter sidor för inställningar, alternativ och projektegenskaper i sökaren
Kort video: <https://www.youtube.com/watch?v=duB2YekUmV0>

Det nya filtret har prefixet ”s” och visningsnamnet tr( ”Settings” ).

Funktionen utvecklades av Klavs Pihlkjær
### Funktion: Indikatorer för inbäddade lager och grupper
Inbäddade projektlager och grupper markeras nu med en ”inbäddad”-indikator så att det direkt framgår vilka lager och grupper som har bäddats in i ett projekt.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Symbolik
### Funktion: Bättre färger för nya lager
De ”slumpmässiga” färgerna som tilldelas nya kartlager är nu slumpmässigt valda från en fördefinierad palett med ”harmoniska” färger. Säg adjö till fula, kräkgröna lager!

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Rendering
### Funktion: Förbättrad upphovsrättsdekoration för kartor
- Stöd för uttryck i upphovsrättstexten.
- Förbättrade textformateringsalternativ, inklusive skuggor, konturer och bakgrunder.

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Anpassa skalstockens teckenstorlek och teckensnittsfamilj i huvudfönstret
Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Anpassad SVG-sökväg och storlek för norrpilen
Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
## Datahantering
### Funktion: Uppdatera en materialiserad vy
Du kan nu uppdatera en materialiserad vy genom att högerklicka på den i webbläsaren.

![bild15](images/entries/125ee6837700d992fb8b6452ab1b346ba96c5cce.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Etienne Trimaille](https://github.com/Gustry)
### Funktion: Stöd för Z och M vid offline-redigering
Offlineredigering stöder nu även lager med Z- och M-koordinater.

Funktionen finansierades av [Oester Messtechnik](https://messtechnik.ch/)

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funktion: Metadata för QGIS-projekt
Arbetet med metadata som påbörjades i QGIS 3.0 fortsätter. Version 3.2 stöder nu metadata för QGIS-projekt. I projektegenskaperna går det att ange detaljerade metadata, inklusive sammanfattningar, nyckelord, kontaktuppgifter och länkar.

![bild16](images/entries/eb1394b46bf05e8a9b6be480cac4382c2f22a865.png.400x300_q85_crop.webp)

Funktionen finansierades av Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com) och [Faunalia](https://www.faunalia.eu)
## Formulär och komponenter
### Funktion: Flerspaltig layout för komponenten Värderelation med flerval
Komponenten Värderelation stöder nu flera kolumner när flerval är aktiverat. Det gör att skärmens bredd kan utnyttjas bättre.

![bild17](images/entries/5fb9e551ed835b45161f3a2e9a94320dc50d5b97.gif.400x300_q85_crop.webp)

Funktionen finansierades av [Grundbuch- und Vermessungsamt des Kanton Zug](https://www.zg.ch/behoerden/direktion-des-innern/grundbuch-und-vermessungsamt/gis-fachstelle)

Funktionen utvecklades av [David Signer, OPENGIS.ch](https://opengis.ch)
### Funktion: Tillåt en URL för anpassade attributformulär (UI-fil)
UI-filen hämtas första gången den används under varje session. Det gör det enkelt att distribuera uppdaterade UI-filer till klienter.

Funktionen finansierades av [SIRS](http://www.sirs-fr.com)

Den här funktionen utvecklades av [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Funktion: Hierarkiska (kaskadkopplade) formulär
QGIS 3.2 inför stöd för hierarkiska formulär där värdena som är tillgängliga i ett fält beror på värdena i andra fält. Funktionen gör det möjligt att skapa ”värderelationsuttryck” som utgår från det aktuella värdet i ett annat fält i samma formulär. När användaren ändrar ett fältvärde filtreras alternativen i alla relaterade fält så att de matchar det nya värdet. På så sätt går det att filtrera hierarkiskt i formuläret.

![bild18](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif.400x300_q85_crop.webp)

Funktionen finansierades av Grant Boxer, NaturalGIS, Tudor Bărăscu, NotioGIS, République et canton de Neuchâtel, Arpa Piemonte, Nelson Silva, QGIS Danish User Group, Bo Victor Thomsen och Lene Fischer samt North River Geographic

Funktionen utvecklades av [Alessandro Pasotti (North Road)](https://north-road.com)
## Lagerpanelen
### Funktion: Valfri text ovanpå symboler för vektorlager
Funktionen gör det möjligt att lägga till extra information om symbolerna i teckenförklaringen.

![bild19](images/entries/2e1e6a3c4b154c35642096a4c2235c2b2d706200.png.400x300_q85_crop.webp)

Funktionen finansierades av [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet](https://www.arpa.piemonte.it/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
### Funktion: Kopiera och klistra in grupper och lager mellan QGIS-projekt.
Gör det möjligt att kopiera och klistra in grupper eller lager mellan projekt och profiler.

Funktionen utvecklades av [Salvatore Larosa](https://github.com/slarosa)
## Kartlayout
### Funktion: Datadefinierad tabellkälla för attributtabellobjekt
När en attributtabell har ”Lagerobjekt” som källa gör den nya funktionen det möjligt att datadefiniera vilket underliggande vektorlager objekten hämtas från.

(Alla befintliga tabellattribut, det vill säga kolumninställningarna, bevaras. Om en datadefinierad tabell ställs in på ett lager med andra fält blir vissa kolumner i tabellen tomma.)

Funktionen finansierades av [Kartoza/InaSAFE](http://kartoza.com/en/)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Projektmetadata bäddas in i layoutexporter
När en utskriftslayout sparas som SVG, PDF eller bild bäddas nu projektets metadata in i den skapade filen. Stödet för olika metadataelement beror på exportformatet.

Funktionen finansierades av Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Bättre formatering av skalstockstext
QGIS 3.2 låter dig använda alla alternativ för textformatering i skalstockens text, till exempel buffertar, skuggor och bakgrundsformer.

Oläslig text i skalstocken hör till det förflutna!

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Bearbetning
### Funktion: Förbättrad algoritm för ”Koppla via attributtabell”
Algoritmen ”Koppla via attributtabell” stöder nu en-till-många-kopplingar, det vill säga separata objekt för varje matchande objekt, samt ett alternativ för att utesluta poster som inte kunde kopplas. Det går också att ange ett valfritt prefix för de kopplade fälten.

![bild20](images/entries/93dd2a52ae3ed2b7a3842f6379d033fabc7932fe.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin, Nyall Dawson](http://www.imhere-asia.com/)
### Funktion: Läs in skript från mall
Nytt alternativ för att läsa in bearbetningsskript från en anpassad mall

![bild21](images/entries/fce801da5d7b82a1038f19d603d64046e6a399a0.gif.400x300_q85_crop.webp)

Funktionen utvecklades av [Matteo Ghetta (Faunalia)](http://www.faunalia.eu/)
### Funktion: Algoritm för objektfilter i bearbetningsmodeller
En ny objektfilteralgoritm har lagts till i modellbyggaren. Den filtrerar objekt från en källa utifrån uttryck och skickar matchande objekt till olika utdata som slutprodukter eller till olika algoritmkedjor för vidare bearbetning.

Läs [blogginlägget för mer information](http://www.opengis.ch/2018/05/28/how-to-filter-features-in-qgis-using-the-graphical-processing-modeler/).

![bild22](images/entries/3b1e5e0d5b1874d2e3f0cbb8070eb82dedd89a4e.png.400x300_q85_crop.webp)

Funktionen finansierades av [QGIS User Group Switzerland](https://qgis.ch)

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funktion: Zonalhistogram
Den nya algoritmen lägger till fält som anger antalet av varje unikt rastervärde inom zoner definierade som polygoner.

![bild23](images/entries/577c3ed7ed7875d51e968a135bfd532f97d692c8.jpg.400x300_q85_crop.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Porta algoritmerna Union, Differens och Skärning till C++
QGIS inbyggda geobearbetningsalgoritmer har porterats från Python till C++. Uppdateringen förbättrar prestandan och åtgärdar flera fel.

Funktionen finansierades av [InaSAFE DFAT](https://www.dfat.gov.au/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Algoritmen ”Projicera punkter (kartesiskt)”
Den nya bearbetningsalgoritmen projicerar punkter från ett indatapunktlager med ett angivet avstånd och en riktning (azimut). Den stöder dynamiska parametrar för avstånd och riktning, så att de kan hämtas från fältvärden eller uttryck.

Funktionen finansierades av [Nyall Dawson (North Road)](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Dynamiska parametervärden för fler algoritmer
QGIS 3.2 fortsätter arbetet från version 3.0 med ”dynamiska” parametrar för vissa bearbetningsalgoritmer. Med dynamiska parametrar kan användare ange ett parametervärde med uttryck eller fältvärden medan algoritmen körs. Till exempel kan buffertstorleken beräknas dynamiskt för varje enskilt objekt som buffras.

I 3.2 stöder följande algoritmer nu dynamiska parametrar:
- Ta bort hål
- Ta bort dubblerade hörn
- Förenkla
- Jämna ut
- Fäst mot rutnät
- Dela upp
- Tvärsektion
- Förskjut

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för flerringsbuffert (konstant avstånd)
Den nya algoritmen beräknar buffertar med flera ringar (så kallade munkar) för alla objekt i ett indatalager med ett fast eller dynamiskt avstånd och antal ringar.

Funktionen utvecklades av Alex Bruy
### Funktion: Nya algoritmer för segmentering
I QGIS 3.2 har två nya algoritmer för att segmentera kurvgeometrier lagts till i Bearbetning.

”Segmentera efter maximalt avstånd”: Segmenteringen utförs genom att ange största tillåtna avstånd mellan den ursprungliga kurvan och den segmenterade representationen.

”Segmentera efter maximal vinkel”: Segmenteringen utförs genom att ange största tillåtna vinkel mellan brytpunkterna på den uträtade geometrin, mätt från den ursprungliga bågens medelpunkt till två på varandra följande brytpunkter i den linjäriserade geometrin.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Alternativ för att skapa punkter på alla polygondelar
Algoritmerna ”Tyngdpunkt” och ”Punkt på yta” har ett nytt alternativ för att skapa punkter för varje del av indatageometrierna.

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Algoritm för att rotera objekt
Den nya algoritmen roterar objekt med en angiven vinkel kring en förinställd punkt eller varje objekts tyngdpunkt.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Linjers slingrighet i ”Lägg till geometriattribut”
Algoritmen ”Lägg till geometriattribut” beräknar nu linjernas slingrighet och fågelvägsavstånd för linjelager.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Importera geotaggade foton
I QGIS 3.2 har en ny algoritm, ”Importera geotaggade foton”, lagts till i bearbetningsverktygen. Den söker igenom en vald mapp efter geotaggade JPG-filer och skapar ett PointZ-lager med attribut för fotosökväg, höjd, riktning och tidsstämpel.

Vid behov kan sökningen vara rekursiv och en separat tabell skapas för foton som inte kunde läsas eller saknade geotaggar.

Algoritmen ställer automatiskt in utdatatabellen så att en widget för externa resurser visar de länkade fotona i attributformuläret.

![bild24](images/entries/399ace1f3d437044b9fb478afb820372195b79d8.png.400x300_q85_crop.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för att byta plats på x- och y-koordinater
Algoritmen byter plats på X- och Y-koordinaterna i indatageometrierna. Den kan rätta geometrier där latitud och longitud av misstag har kastats om.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Sorteringsordning för ”Lägg till inkrementellt fält”
Ändringen gör det möjligt att ange en sorteringsordning när värden tilldelas med algoritmen Lägg till inkrementellt fält. Tidigare tilldelades värden alltid i objektens ursprungliga ordning. Nu kan användare styra ordningen.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Indikator för avståndsparameterns enheter
När en algoritm använder en parameter av typen ”avstånd” visas nu enheterna bredvid parametern. Det minskar förvirringen när en algoritms avståndsenhet beror på ett lager eller referenssystem. Avståndsparametern i buffertalgoritmen anger till exempel avståndet i lagrets enheter, som nu visas direkt i dialogrutan i QGIS 3.2. Förhoppningsvis minskar det risken för förvirring och oavsiktliga ”buffertar på 1 000 grader”!

Om enheten är grader visas dessutom en liten varningsikon bredvid parametern. Verktygstipset rekommenderar att data omprojiceras till ett lämpligt lokalt projicerat koordinatsystem.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmloggen kan sparas, rensas och kopieras
I dialogrutan för algoritmkörning finns nya knappar för att spara den aktuella loggen som text- eller HTML-fil, kopiera logginnehållet till Urklipp och rensa loggen.

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för kilbuffert
Den nya algoritmen skapar kilformade buffertar från indatapunkter.

Parametern azimut anger vinkeln i grader som kilens mitt pekar åt. Breddparametern anger buffertens vinkelbredd i grader. Kilen sträcker sig halva vinkelbredden åt vardera sidan om azimutens riktning. Ytterradien anges med ytterradie och en innerradie kan också anges.

Algoritmen stöder dynamiska parametrar för azimut, bredd och radie.

Algoritmens inbyggda utdata är CurvePolygon-geometrier, men dessa kan automatiskt segmenteras till Polygon beroende på utdataformatet.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Buffertar med varierande bredd
Nya bearbetningsalgoritmer skapar buffertar med varierande bredd, inklusive avsmalnande buffertar med angiven start- och slutdiameter samt buffertar vars bredd varierar med linjesträngens M-värden.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmer för omklassificering av raster
Två nya inbyggda QGIS-algoritmer för omklassificering av raster har lagts till i bearbetningsverktygen. De är enkla, snabba och stabila och fungerar för alla typer av rasterlager som QGIS stöder!
- Omklassificera efter lager: klassificerar om ett raster med intervall som anges i minimi-, maximi- och värdefält i en vektortabell
- Omklassificera efter tabell: klassificerar om ett raster med en fast tabell som användaren anger i algoritmdialogrutan

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Unionsalgoritm med ett enda lager
Unionsalgoritmen kan nu köras med bara ett indatalager för att lösa upp överlappningar mellan lagrets objekt. Om ett område täcks av tre objekt skärs det till exempel ut från dessa och tre nya objekt läggs till med attribut kopierade från originalobjekten.

![bild25](images/entries/a32fa9ccc63bd3f91e6696ee8f9aef32f61b4691.png.400x300_q85_crop.webp)

Funktionen finansierades av [InaSAFE DFAT](https://www.dfat.gov.au/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Program- och projektalternativ
### Funktion: Obligatoriska lager i projekt
Obligatoriska lager får inte tas bort från projektet. Det ger ett extra skydd mot att användare tar bort lager som de tror är onödiga men som exempelvis används i kopplingar, relationer eller uttryck.

![bild26](images/entries/b65c47d1a41ab4a7ad545696b4985ebd7edb9f75.png.400x300_q85_crop.webp)

Funktionen finansierades av [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet](https://www.arpa.piemonte.it/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
### Funktion: Spara och läsa in projekt i PostgreSQL-databas
Användare kan nu spara sina projekt i en PostgreSQL-databas. Projekt kan sparas via **Projekt \> Spara till \> PostgreSQL** och läsas in via **Projekt \> Läs in från \> PostgreSQL**. Projekt som sparats i databasen kan också läsas in via bläddrarpanelen. De visas då tillsammans med andra lager under det schema där de sparades.

Möjligheten att spara och läsa in QGIS-projekt måste uttryckligen aktiveras i PostgreSQL-anslutningens inställningar. Det nya alternativet ”Tillåt att QGIS-projekt sparas och läses in i databasen” är inaktiverat som standard.

Ett nytt API gör det möjligt att skapa egna implementationer för projektlagring, som kan användas av insticksmoduler. Relaterat QEP: <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/118>

Funktionen finansierades av [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet](https://www.arpa.piemonte.it/)

Funktionen utvecklades av [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
## Bläddraren
### Funktion: Spara och läsa in anslutningar för XYZ-rutor
I webbläsarpanelen kan poster för XYZ-rutor exporteras till och importeras från en XML-fil.

![bild27](images/entries/678a1f4686de353f4a04fc83877e27c18d2fca7d.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Salvatore Larosa](https://github.com/slarosa)
### Funktion: Ange projektets sökväg till hemmappen manuellt
Den nya funktionen i QGIS 3.2 gör att användare kan ange sökvägen till projektets hemmapp, som QGIS webbläsarpanel använder för posten ”Projektets hem”. Sökvägen behöver alltså inte alltid vara platsen där projektet sparats.

Det gör det möjligt att ange en mapp med data och annat innehåll som projektets hemmapp. Det är särskilt användbart för organisationer där QGIS-projekt inte sparas i det organisatoriska ”projektets” rotmapp.

Sökvägen till projektets hemmapp kan också vara relativ till platsen där projektet sparats.

Sökvägen kan anges i dialogrutan Projektegenskaper eller genom att högerklicka på Projektets hemmapp i QGIS webbläsarpanel och välja ”Ange projektets hem”.

![bild28](images/entries/db297eb148a7d62dd58aab40dca32ee91d148831.png.400x300_q85_crop.webp)

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Dataleverantörer
### Funktion: Stöd för meshlager
Ett första arbete har gjorts för att införa meshlager som visar data på strukturerade eller ostrukturerade nät (rutnät), utöver raster- och vektorlager. Arbetet pågår och väntas bli helt klart i QGIS 3.4. Hittills har ett nytt bibliotek, MDAL, skapats för olika format av nätbaserade data och nya API:er har införts i bakgrunden. Användargränssnittet är ännu inte implementerat.

Mer information finns på:

<https://github.com/qgis/QGIS-Enhancement-Proposals/issues/119>

och

<https://github.com/lutraconsulting/MDAL>

![bild32](images/entries/91c7bf725bc4afecc9efbeaedc8e98ad153b73b4.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Peter Petrik och Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funktion: Ange automatiskt standardstil för lager från ArcGIS Feature Server
När lager från en Feature Server läses in i QGIS 3.2 får de automatiskt den stil som angetts för lagret på servern. Lagret får då samma utseende som när det läses in i ArcGIS.

Funktionen finansierades av SMEC/SJ

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Snabbare Oracle-frågor
Vissa åtgärder går mycket snabbare för Oracle-lager, till exempel matchning av objektvärden utan hänsyn till skiftläge.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Begränsa tabellistan för en Oracle-anslutning till ett förinställt schema
Ändringen gör det möjligt att ange ett schema i egenskaperna för en Oracle-databasanslutning. Då genomsöks och listas endast tabeller i det schemat för anslutningen.

Tidigare gick det att begränsa sökningen till tabeller som tillhör användaren. Det fungerar inte när en anslutning behöver komma åt en annan användares tabeller. Standardalternativet ”sök igenom allt” är samtidigt för resurskrävande, eftersom det ofta tar flera minuter, särskilt när tabeller utan geometri visas.

Funktionen finansierades av [Open Spatial](http://www.openspatial.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Skrivskyddat stöd för krökta Oracle-geometrier
Tidigare utelämnades dessa geometrier utan meddelande.

Funktionen finansierades av [Open Spatial](http://www.openspatial.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## Insticksmoduler
### Funktion: Lägg till frågehistorik i DB Manager
I 3.2 går det att spara SQL-frågor. Frågehistoriken finns på fliken SQL-fönster i insticksmodulen DB Manager.

![bild33](images/entries/9c6074aaf1e989c460833535788d0b396a677e34.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Salvatore Larosa](https://github.com/slarosa)
### Funktion: Kör SQL i DB Manager i bakgrunden
Funktionen utvecklades av Paul Blottiere
## 3D-funktioner
### Funktion: 3D-polygoner – skapa vid behov baksidor
Ibland har datamängder med 3D-polygoner inte en enhetlig ordning på brytpunkterna (medurs eller moturs). Det ger sämre resultat i 3D-vyn. Antingen verkar vissa polygoner (väggar) saknas när bortsortering av baksidor är aktiverad, eller så skuggas vissa polygoner fel när den är avstängd. Med det nya alternativet **Lägg till baksidor** aktiverat skapar tesselleraren trianglar i båda riktningarna, vilket förbättrar återgivningskvaliteten avsevärt för sådana datamängder.

Den enda nackdelen med alternativet är att mer grafikminne används (dubbelt så mycket brytpunktsdata). Se till att välja ”Bak” som bortsorteringsläge, annars syns ingen skillnad eftersom scenen fortfarande återger polygoner med felaktig skuggning.

Bilden innehåller en fritt tillgänglig datamängd med Prags 3D-byggnader.

![bild34](images/entries/875e423e7a857a509812da6f46d468486fb7fd99.png.400x300_q85_crop.webp)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
