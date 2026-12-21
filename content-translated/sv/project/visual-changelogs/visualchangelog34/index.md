---
HasBanner: false
draft: false
releaseDate: '2018-10-26'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.4
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.4{#changelog34 }
![bild0](images/entries/splash34vs.webp)

Utgivningsdatum: 2018-10-26

Den första långtidsversionen (LTR) av QGIS 3, QGIS 3.4, har släppts. Efter fem stabiliseringsutgåvor (3.4.5) ersätter den föregående LTR i paketförråden i februari 2019, enligt [utgivningsschemat]({{< ref "resources/roadmap#release-schedule" >}}). Det är ett stort steg för projektet och dess första långtidsversion baserad på plattformen 3.x. För den som går över från LTR 2.18 innehåller den nya versionen en lång lista över funktioner och betydande ändringar. Insticksmoduler för 3.x är inkompatibla med dem för 2.x, så se över vilka du använder och hjälp om möjligt till att migrera äldre insticksmoduler. Läs gärna ändringsloggarna för [version 3.0](../visualchangelog30) och [version 3.2](../visualchangelog32) för en fullständig bild av ändringarna i 3.4.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla de många som frivilligt lägger ned tid och arbete eller finansierar andra som gör det. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

QGIS får stöd av givare och stödmedlemmar. En aktuell lista över givare som har bidragit ekonomiskt till projektet, med stora eller små belopp, finns i vår [givarlista]({{< ref "/funding/donate/donors.md" >}}). Vill du bli officiell stödmedlem finns mer information på [sidan för stödmedlemmar]({{< ref "/funding/membership.md" >}}). Stöd till QGIS hjälper oss att finansiera våra halvårsvisa utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över våra nuvarande stödgivare. Ett stort tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

![bild1](images/projects/750d7d9b7e9dbd498202c4b1288a0cbceb1cd65b.png)

{{<table-of-contents >}}
## Allmänt
### Funktion: Flatpak
QGIS finns nu som Flatpak-program på [Flathub](https://flathub.org/apps/search/qgis). Flatpak, tidigare xdg-app, är ett verktyg för programdistribution, pakethantering och programvirtualisering på Linux-skrivbord. Det gör att användaren kan installera olika QGIS-versioner utan att kompilera om dem eller använda Docker. Paketet innehåller alla bibliotek och använder egna platser för användarprofiler. Det kräver en del diskutrymme och nya arbetsvanor, men fungerar fint!

[![bild28](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)

Funktionen finansierades av [Aleix Pol](https://github.com/aleixpol)

Funktionen utvecklades av [Aleix Pol](https://github.com/aleixpol)
### Funktion: SVG-filer kan bäddas in i projekt och symboler
SVG-bilder för symbolisering, etiketter med mera kan bäddas in direkt i en projektfil, QML-stil eller QPT-utskriftsmall genom att SVG kodas som en vanlig base64-sträng.

Inbäddade filer kan också extraheras från projekt och symboler och sparas på disken som SVG-filer.

Funktionen finansierades av [SMEC/SJ](http://smec.com)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com)
### Funktion: OpenCL-baserad acceleration
Funktionen finansierades av [QGIS.org](https://qgis.org)

Funktionen utvecklades av [Alessandro Pasotti](https://qgis.org)
## Uttryck
### Funktion: Nya uttrycksfunktioner och variabler
Många nya uttrycksfunktioner har lagts till i QGIS 3.4, bland annat hjälpfunktioner för att arbeta med och manipulera arrayer och avbildningar (ordböcker).
- **json_to_map**: Konverterar en JSON-kodad sträng till ett objekt av typen avbildning (ordbok)
- **map_to_json**: Konverterar en avbildning (ordbok) till en JSON-kodad sträng
- **hstore_to_map**: Konverterar ett hstore-värde till en avbildning (ordbok)
- **map_to_hstore**: Konverterar en avbildning (ordbok) till ett hstore-värde
- **array_foreach** : Går igenom en array och kör ett uttryck för varje element. Returnerar en ny array med de beräknade värdena
- **array_filter** : Filtrerar en array enligt ett uttryck
- **raster_value**: Returnerar ett värde som samplats från ett rasterlager vid en angiven punkt
- **to_dms**: Konverterar ett tal till en sträng i grader, minuter och sekunder
- **to_dm**: Konverterar ett tal till en sträng i grader och minuter
- **line_substring**: Returnerar den del av en linje- eller kurvgeometri som ligger mellan angivna start- och slutavstånd, mätta från linjens början. Z- och M-värden interpoleras linjärt från befintliga värden.
- **generate_series(start,stop,step)**: Skapar en array med en talföljd.

Dessutom finns nu nya variabler för användning i QGIS-uttryck:
- **\@canvas_cursor_point**: Innehåller ett punktvärde som motsvarar muspekarens aktuella position på den huvudsakliga kartytan
- **\@map_layers**: Innehåller en array med alla lager som är synliga på kartan
- **\@map_layer_ids**: Innehåller en array med ID:n för alla lager som är synliga på kartan

[![bild2](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)

Funktionen utvecklades av [Etienne Trimaille, Matteo Ghetta, Matthias Kuhn, Mathieu Pellerin, Nyall Dawson](https://qgis.org)
### Funktion: Kodkomplettering för uttrycksbyggaren
Automatisk kodkomplettering i uttrycksredigeraren.
- Variabler, funktionsnamn och fältnamn föreslås och infogas automatiskt när användaren skriver uttryck
- Funktionsparametrar visas medan de anges

[![bild3](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)

Funktionen finansierades av [OPENGIS.ch](https://www.opengis.ch/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch/)
## Kartverktyg
### Funktion: Identifiera eller markera objekt med en befintlig polygon
Det är ofta användbart att identifiera eller markera objekt som täcks av en befintlig polygon. Verktygen ”Select Features by Polygon” och ”Identify Features by Polygon” kräver att användaren ritar polygonens kontur manuellt. Nu går det att högerklicka på kartan och välja en befintlig polygon på platsen i snabbmenyn. Polygonen används sedan för markeringen eller identifieringen.

[![bild4](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)

Funktionen finansierades av Leicestershire County Council

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Användargränssnitt
### Funktion: Markera exporterade filer automatiskt i filhanteraren
När en post i meddelandefältet länkar till en skapad fil, exempelvis efter export av en layout eller ett kartlager, öppnar länken nu mappen som innehåller filen i operativsystemets filhanterare och markerar filen. Det gör filhanteringen efter export från QGIS snabbare!

[![bild5](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Nytt alternativ för att öppna katalog för otillgängliga projekt på välkomstsidan
Det nya alternativet i snabbmenyn för otillgängliga poster på välkomstsidan öppnar den närmaste befintliga sökvägen till projektets ursprungliga plats i filhanteraren. Det kan hjälpa användaren att hitta projekt som saknas, har flyttats eller bytt namn.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrat gränssnitt för tillfälliga arbetslager
Tillfälliga arbetslager i QGIS är praktiska när ett lager bara behövs tillfälligt, exempelvis vid databearbetning i flera steg. Innehållet går dock förlorat när det aktuella projektet stängs, vilket kan vara lätt att missa. En ny indikatorikon visas därför bredvid tillfälliga arbetslager i lagerträdet så att de känns igen direkt.

Det är också enklare att spara tillfälliga lager i beständiga filformat. Klicka på indikatorikonen eller välj ”Make Permanent” i lagrets snabbmeny. QGIS frågar då var lagret ska sparas och ersätter det på plats med samma lager-ID, stil och formulärinställningar.

[![bild6](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrad uppgiftshanterare
QGIS uppgiftshanterare, som visas i statusfältet när en bakgrundsuppgift körs, visar nu beräknad återstående tid och sluttid för långvariga uppgifter. Tiden beräknas genom enkel linjär interpolering utifrån förfluten tid och aktuellt förlopp. Användaren kan därmed bedöma om tiden räcker till en snabb kopp kaffe i köket eller en promenad till baristan innan uppgiften är klar…

QGIS använder också operativsystemets vanliga mekanismer för förloppsrapportering på fler plattformar och i fler situationer i version 3.4. Vissa långvariga uppgifter som inte körs i bakgrunden, exempelvis atlasexport, visar nu förloppet via operativsystemet och meddelar när de är klara.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Hyperlänkar till lokala vektor- och rasterdataset i informationspanelen
För lokala vektor- och rasterdataset visar informationsfliken i dialogrutan för lageregenskaper nu källfilernas sökvägar som hyperlänkar. När användaren klickar på en länk öppnas systemets filhanterare och datasetet markeras automatiskt.

[![bild7](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)

Funktionen finansierades av [iMhere Asia](https://www.imhere-asia.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.imhere-asia.com/)
### Funktion: Förbättrad stilhanterare
Dialogrutan för QGIS stilhanterare, där användaren kan skapa och hantera egna bibliotek med symboler och färgramper, öppnas nu icke-modalt. Den kan därmed användas tillsammans med huvudfönstret, precis som layouthanteraren och utskriftslayoutdesignern.

Symbolförhandsvisningen i panelen för lagerstilar har också förbättrats. Det går att växla mellan stora ikoner och en detaljerad lista. När pekaren hålls över symboler eller färger visas en stor förhandsvisning. Symbollistorna fungerar dessutom bättre på skärmar med hög DPI.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrat gränssnitt i webbläsarpanelen
Webbläsarpanelens gränssnitt har förbättrats med rättningar för hög DPI, bättre hantering av komprimerade vektor- och rasterdataset samt nya ikoner.

Det går nu också att skapa en ny katalog direkt från webbläsarens snabbmeny. Webbläsaren visar dessutom fler alternativ för SQL Server-anslutningar, i nivå med dem som redan fanns för andra databasanslutningar.

[![bild8](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)

Funktionen utvecklades av Mathieu Pellerin (iMHere Asia) och Nyall Dawson (North Road)
### Funktion: QML-widget för diagram och ritningar
QGIS 3.4 har fått en ny formulärwidget för vektorlager som visar grafiska och interaktiva objekt, exempelvis diagram och tekniska ritningar, i attributformuläret. Widgeten kan konfigureras flexibelt med exempelmallar och stöd för uttryck.

[![bild9](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)

Funktionen finansierades av [QGIS Project](https://qgis.org/)

Funktionen utvecklades av [David Signer och Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Symbolik
### Funktion: Stilar för nätlager
- Lägg till dataset i nätlager från egenskapspanelen
- Informations- och källpaneler i egenskapspanelen
- Val av aktivt dataset i egenskaps- eller stilpanelen
- Stilar för konturer och skalärer i egenskaps- eller stilpanelen
- Stilar för nätets ram i egenskaps- eller stilpanelen
- Stilar för vektorpilar i egenskaps- eller stilpanelen

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)
### Funktion: Symmetrisk klassificering i graderad återgivning
Funktionen finansierades av <https://github.com/pierreloicq>

Funktionen utvecklades av <https://github.com/pierreloicq>
### Funktion: Partiell export och import av QML
När stilar exporteras till och importeras från `.qml`-filer går det nu att välja vissa avsnitt. Det gör att delar av en lagerkonfiguration kan sparas och återställas medan andra utelämnas. Det går till exempel att exportera enbart ett lagers symbologi. När QML-stilfilen sedan importeras till ett lager påverkas inga inställningar för formulär, komponenter eller andra egenskaper. Vid kopiering och inklistring går det också att hantera enskilda avsnitt av en stil.

[![bild10](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)

Funktionen finansierades av [qwat group](http://qwat.org/)

Funktionen utvecklades av [Denis Rouzaud (OPENGIS.ch GmbH)](https://www.opengis.ch)
## Digitalisering
### Funktion: Förbättrad GPS-spårning
I QGIS 3.4 utökas det inbyggda stödet för GPS-spårning med parametrarna "hämtningsintervall" och "avståndströskel". Alternativen kan användas för att hålla markören stilla när mottagaren står stilla.

Funktionen finansierades av [Andrea Rossi](https://github.com/rossia)

Funktionen utvecklades av [Andrea Rossi](https://github.com/rossia)
### Funktion: Fler vinkelalternativ i panelen för avancerad digitalisering
Alternativ har lagts till för att fästa vid 5/10/15/18/22,5 graders vinkel i konstruktionsläget.

[![bild11](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)

Funktionen finansierades av [lbartoletti](https://github.com/lbartoletti)

Funktionen utvecklades av [lbartoletti](https://github.com/lbartoletti)
### Funktion: Nodverktyget kan arbeta enbart på det aktuella lagret
Det nya nodverktyget är nu betydligt effektivare. Det kan flytta noder i alla redigerbara lager samtidigt, vilket är utmärkt för att bevara topologin mellan lager. I många fall vill man dock inte ändra alla lager samtidigt. Därför har vi lagt till en variant av nodverktyget för kartan.

[![bild12](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)

Funktionen finansierades av [Oslandia](https://oslandia.com)

Funktionen utvecklades av [Paul Blottiere (Oslandia)](https://oslandia.com/en/home-en/)
### Funktion: Verktyg för att vända en linjes riktning
En efterlängtad funktion! Nu behövs ingen extern insticksmodul eller algoritm för att vända en linjes riktning!

[![bild13](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)

Funktionen finansierades av [OSLANDIA](https://oslandia.com)

Funktionen utvecklades av [Loïc Bartoletti](https://github.com/lbartoletti)
### Funktion: Geometriprecision
För vektorlager går det att ställa in precisionen. Precisionen anger hur noggrant nodernas lägen ska lagras. Varje nod i nya eller redigerade geometrier fästs vid ett rutnät med denna upplösning. Vid digitalisering visas rutnätet som stöd för användaren.

[![bild14](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)

Funktionen finansierades av [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Ta automatiskt bort dubbla noder
När geometrier läggs till eller redigeras i ett vektorlager kan QGIS automatiskt ta bort dubbla noder. Alternativet kan ställas in på fliken Digitalisering för vektorlager.

Funktionen finansierades av [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Kontrollera geometriernas giltighet
När alternativet är aktiverat kan varje ny eller redigerad geometri kontrolleras för giltighet. Användaren kan då direkt få besked om ogiltiga geometrier som skapats under den aktuella redigeringen.

[![bild15](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)

Funktionen finansierades av [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Topologikontroller vid redigering
Topologikontroller kan aktiveras för ett lager. De kan utföras på nya och redigerade geometrier. Kontrollerna utförs när lagret sparas eller när man klickar på knappen för topologikontroll i panelen för geometrivalidering.

Följande kontroller är tillgängliga:
- Luckor
- Överlappningar
- Saknade noder på angränsande polygoner

Detta bygger vidare på funktionerna i insticksmodulen för geometrikontroll som utvecklades av [Sourcepole](https://sourcepole.ch).

[![bild16](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)

Funktionen finansierades av [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Datahantering
### Funktion: Översättning av QGIS-projekt
Precis som QGIS och dess insticksmoduler översätts projekten med Qt:s översättningsprocess. Översättningen läses alltså från en kompilerad Qt-översättningsfil (`.qm`-fil). När användaren öppnar ett projekt letar QGIS efter en `.qm`-fil i samma mapp som `.qgs`-filen. Filen ska ha samma namn som `.qgs`-filen med språkkoden för användarens språk som suffix. Språket anges i QGIS-inställningarna. I projektinställningarna finns ett alternativ för att skapa en `.ts`-fil för översättning. Den kan redigeras i exempelvis Qt Linguist eller Transifex.

Mer information finns i [det här blogginlägget](https://new.opengis.ch/2018/09/11/qgis-speaks-a-lot-of-languages/)

Funktionen finansierades av [QGIS Usergroup Switzerland och QGEP Project](https://www.qgis.ch/en)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](https://www.opengis.ch/)
### Funktion: Växla vid behov mellan dockad och fristående attributtabell
En knapp har lagts till i attributtabellens verktygsfält för att växla mellan dockat läge och fönsterläge. Tidigare behövde användaren ändra ett alternativ i inställningsdialogrutan och öppna en ny tabell för att växla läge. Det är besvärligt om man *efter* att ha öppnat en tabell vill docka eller frigöra den...!

[![bild17](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Nytt lokaliseringsfilter för sökning i alla lager
Ett nytt lokaliseringsfilter gör det möjligt att söka i *alla* lager i projektet med hjälp av respektive lagers visningsuttryck.

Filtret kan aktiveras med prefixet 'af' eller göras till standardsökning via QGIS alternativ -> Lokalisering -> Objekt i alla lager. Visningsuttryck anges på fliken Visning i vektorlagrets egenskaper. Enskilda lager kan markeras som ej sökbara på fliken Datakällor i dialogrutan Projektegenskaper.

[![bild18](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)

Funktionen finansierades av [Opengis.ch](https://www.opengis.ch/)

Den här funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch/)
### Funktion: Lager som inte kan tas bort (obligatoriska lager) markeras i lagerträdet
En ny låsikon visas för alla lager som markerats som obligatoriska i det aktuella projektet. Ikonen visar direkt att ett visst lager inte kan tas bort från projektet.

Obligatoriska lager anges på fliken Datakällor i dialogrutan Projektegenskaper.

[![bild19](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)

Funktionen finansierades av [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) inom ERIKUS-projektet](https://www.arpa.piemonte.it/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
### Funktion: Lägg till rasterlager i en befintlig GeoPackage-fil
När ett rasterlager sparas till en GeoPackage-databas går det nu att lägga till lagret i en befintlig fil.

[![bild20](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)

Funktionen finansierades av [Borys Jurgiel](https://github.com/borysiasty)

Funktionen utvecklades av [Borys Jurgiel](https://github.com/borysiasty)
## Formulär och komponenter
### Funktion: Beroende formulär (kaskadformulär) med QGIS-komponenter för värderelationer
Nya funktioner och ny logik i QGIS komponenter för värderelationer gör det möjligt att skapa komplexa, dynamiska filter i attributformulär. Funktionen kan användas för formulär där de tillgängliga värdena i ett fält beror på värdena i andra fält:

[![bild21](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)

Funktionen finansierades av [QGIS-communityn genom gräsrotsfinansiering](https://north-road.com/drill-down-cascading-forms/)

Funktionen utvecklades av Alessandro Pasotti (med North Road)
## Kartlayout
### Funktion: 3D-kartobjekt
Funktionen gör det möjligt att lägga till sin 3D-kartvy i utskriftslayouten.

[![bild22](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)

Funktionen finansierades av [QGIS-communityn genom gräsrotsfinansiering](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Funktionen utvecklades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)
## Bearbetning
### Funktion: Nytt läge för redigering på plats
Tack vare ett stort antal [generösa bidragsgivare](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/) fick Processing ett gräsrotsfinansierat läge för redigering på plats i version 3.4. När ett vektorlager är aktivt och redigerbart kan användaren köra lämpliga algoritmer direkt på lagrets objekt och ändra deras attribut och geometrier på plats. Alla redigeringar läggs i lagrets redigeringsbuffert, så att ändringarna enkelt kan ångras och göras om innan de sparas till datakällan.

För avancerade användare som ofta redigerar data finns funktionen också i QGIS 3.0:s sökfält (fältet ”skriv för att söka” längst ned till vänster). Genom att skriva ”ef” (”edit features”) följt av namnet på den aktuella åtgärden går det att redigera direkt med tangentbordet. Exempelvis kan du
- markera ett antal linjeobjekt,
- trycka på Ctrl + K (aktiverar sökfältet),
- skriva ”ef reverse” och
- trycka på Enter – de markerade linjeobjektens riktning vänds omedelbart!

[![bild23](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)

Funktionen finansierades genom en [gräsrotsfinansieringskampanj](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/)

Funktionen utvecklades av [North Road](https://north-road.com)
### Funktion: Lagra modeller i projektet
Vissa Processing-modeller är så nära knutna till logiken i ett visst projekt att de saknar mening (eller inte fungerar alls) utanför projektet, exempelvis modeller som kräver vissa kartlager eller relationer. Från och med QGIS 3.4 kan Processing-modeller därför lagras i QGIS-projektfiler. Modeller som lagras i ett projekt blir tillgängliga så snart projektet öppnas. Det gör också att den ”globala” modellprovidern slipper fyllas med modeller som saknar mening där och att det blir enklare att distribuera ett projekt med alla relevanta modeller.

Modeller lagras i projekt genom att klicka på den nya knappen ”Bädda in i projekt” i verktygsfältet i modelldialogrutan. Modeller kan tas bort från ett projekt via modellens snabbmeny i verktygslådan.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Sampla rastervärden
En ny algoritm har lagts till för att sampla värden i rasterlager vid punktlägen.

[![bild24](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)

Funktionen finansierades av [Faunalia](https://www.faunalia.eu)

Funktionen utvecklades av [Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Funktion: Ny algoritm för att omvandla rasterpixlar till polygoner
Algoritmen omvandlar ett rasterlager till ett vektorlager med ett polygonobjekt för varje pixel i rastret och ett enda fält med bandvärdet från rastret.

Funktionen finansierades av [SMEC/SJ](http://smec.com)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com)
### Funktion: Algoritm för k-means-klustring
QGIS 3.4 innehåller en inbyggd algoritm för k-means-klustring. Algoritmen bygger på en portning av PostGIS-funktionen ST_ClusterKMeans och lägger till ett nytt fält med kluster-ID för en uppsättning indataobjekt. Fältet anger vilket kluster objektet tillhör enligt k-means-metoden. Om indata består av andra geometrier än punkter baseras klustringen på deras centroider.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för rumslig DBSCAN-klustring
Den här nya inbyggda algoritmen använder en optimerad täthetsbaserad DBSCAN-metod för att klustra tvådimensionella punktobjekt.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Förbättrade algoritmer
Bland förbättringarna av befintliga Processing-algoritmer finns följande:
- Algoritmen *Vänd linjens riktning* fungerar nu även med geometrin MultiLineString som indata.
- *Förläng linjer*: Stöd har lagts till för dynamiska (datadefinierade) start- och slutavstånd.
- *Förskjut linjer*: Stöd har lagts till för dynamiskt förskjutningsavstånd.
- Algoritmerna *Sammanfoga efter fältvärde* och *Sammanfoga efter läge* kan nu vid behov exportera poster som saknar en motsvarighet.
- *Sammanfoga efter fältvärde* redovisar också antalet matchande och icke matchande objekt.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmerna Filtrera noder efter M och Filtrera noder efter Z
Två nya algoritmer har lagts till för att filtrera linjers och polygoners noder efter deras M- eller Z-värden. Ett minsta och ett största M- eller Z-värde kan anges. Noder utanför intervallet tas då bort från utdatas geometrin. Båda gränsvärdena kan också vara datadefinierade och därmed variera mellan objekten.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen ”Matris av förskjutna objekt”
Den här nya algoritmen skapar kopior av objekten i ett lager genom att skapa flera förskjutna versioner av varje objekt. Varje kopia förskjuts ett förinställt avstånd längs x-, y-, z- och m-axlarna.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen ”Matris av förskjutna (parallella) linjer”
Den här nya algoritmen skapar kopior av linjeobjekten i ett lager genom att skapa flera parallella versioner av varje objekt. Varje kopia förskjuts ett förinställt avstånd.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Val av enhet för avstånd som inte anges i grader eller har okänd enhet
När en algoritm har en avståndsparameter i meter, fot eller liknande (alltså avstånd som inte anges i geografiska grader) visas nu en kombinationsruta där enheten kan väljas.

(QGIS visar inte detta för avstånd i grader och bör **aldrig** göra det. I sådana fall måste användaren välja en lämplig lokal projektion och omprojicera sina data.)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com)
### Funktion: Algoritmer för att tilldela objekt Z- och M-värden från raster
De här två nya algoritmerna kan sätta nodernas Z- eller M-värden till värden som hämtats från ett rasterband. Värdena kan vid behov skalas med ett skalvärde som kan definieras utifrån data.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen Rasterpixlar till punkter
I QGIS 3.4 tillkom en ny algoritm för att omvandla pixlar till punkter. Den skapar ett punktobjekt i mitten av varje pixel. Pixlar utan data hoppas över.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritm för linjeutsnitt
Den här efterfrågade algoritmen returnerar den del av en linje eller kurva som ligger mellan angivna start- och slutavstånd, mätta från linjens början. Z- och M-värden interpoleras linjärt från befintliga värden.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen ”Interpolera punkt på linje”
Den här nya algoritmen skapar en punktgeometri på ett angivet avstånd längs en linje eller polygongräns genom interpolation. Krökta indatageometrier stöds fullt ut. Z- eller M-värden interpoleras linjärt utifrån befintliga värden.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Konkavt hölje med k grannar
Funktionen finansierades av <https://qgis.org>

Funktionen utvecklades av [Detlev Neumann, Rudi von Staden](https://qgis.org)
### Funktion: Python-skript som implementerar algoritmer startar nu algoritmen vid dragning och släppning eller dubbelklickning i webbläsaren
När det är tillämpligt öppnar skripten nu en dialogruta för en Processing-algoritm när man
- drar och släpper ett Python-skript i huvudfönstret
- väljer Kör skript i webbläsarpanelens snabbmeny.

[![bild25](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)

Funktionen finansierades av [iMhere Asia](https://www.imhere-asia.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.imhere-asia.com/)
### Funktion: Ny GDAL-algoritm för att ordna om band
En ny algoritm för att ordna om band från GDAL har lagts till i bearbetningsverktygslådan. Den kan skapa raster med ett urval av banden från ett indataraster och ändra bandens ordning.

[![bild26](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)

Funktionen finansierades av [iMHere Asia](https://www.imhere-asia.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.imhere-asia.com/)
### Funktion: ”Förberäknade” värden för modellalgoritmers parametrar
För alla parametrar finns nu alternativet att använda ett ”förberäknat uttryck”. Uttrycket utvärderas en gång innan den underordnade algoritmen körs och används när algoritmen körs.

Funktionen finansierades av [QGIS](https://qgis.org)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Algoritmen ”Kategorisera ett lager med en stil-XML-fil”
Den här nya algoritmen ställer in ett vektorlagers återgivning till kategoriserad återgivning med matchande symboler från en stildatabas.

Ett angivet uttryck (eller fältnamn) används för att skapa kategorier för återgivningen. QGIS skapar en kategori för varje unikt värde i lagret. Varje kategori matchas mot symbolerna i den angivna QGIS-stildatabasen i XML-format. När ett matchande symbolnamn hittas tilldelas kategorin den symbolen.

Matchningen är som standard skiftlägesokänslig, men kan vid behov göras skiftlägeskänslig. Det går också att bortse från tecken som varken är bokstäver eller siffror i både kategorivärdet och symbolnamnet. Det ger större tolerans vid matchning av kategorier mot symboler.

Vid behov kan algoritmen också skapa tabeller med listor över kategorier som inte kunde matchas mot symboler och symboler som inte matchades mot kategorier.

[![bild27](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Nytt läge för algoritmen Fäst geometrier
Det nya läget ”Fäst vid förankringsnoder (endast ett lager)” säkerställer att avståndet mellan två noder i vektorlagret är minst lika stort som tröskelvärdet.

Algoritmen är användbar vid vektoröverlagringar som snitt, union eller differens för att undvika topologiska fel till följd av avrundningsfel när koordinater ligger mycket nära varandra. Vissa tidigare giltiga geometrier kan bli ogiltiga när algoritmen har körts. Det kan därför vara lämpligt att köra algoritmen Fixa geometrier efteråt.

Funktionen finansierades av [InaSAFE DFAT](https://www.dfat.gov.au/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Dataleverantörer
### Funktion: Insticksmodul för OAuth2-autentisering
- Stöder flödena authorization code, implicit och resource owner
- Tillåter förkonfigurerade anslutningar som läses från standardplatser
- Gör det möjligt att cachelagra åtkomsttoken även efter omstart av QGIS
- Spara/läs in konfigurationer

Funktionen finansierades av [Monsanto Company](https://monsanto.com/)

Funktionen utvecklades av [Larry Shaffer, Alessandro Pasotti](https://qgis.org)
### Funktion: Mesh-lager: Stöd för nya format
Mesh-lager representerar data i ett rutnät med varierande cellstorlek och ytterligare komponenter (till exempel tid och vektorer). Med MDAL kan användare läsa in följande format direkt i QGIS och utforska alla övriga komponenter:
- GRIB
- XMDF
- NetCDF

[![bild29](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)

Funktionen utvecklades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funktion: Mesh-lager: Lägg till en funktion för att identifiera värden i mesh-lager
Med detta API kan utvecklare undersöka mesh-element och hämta värden utifrån läge och tid. Det går till exempel att skapa ett tidsseriediagram från ett mesh-lager.

[![bild30](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funktion: Mesh-lager: Välj olika vektor- och skalärdataset
Ett mesh-lager innehåller ofta flera storheter. En NetCDF- eller GRIB-fil kan till exempel innehålla flera meteorologiska storheter. Varje storhet kan också ha flera komponenter. Vinddata kan till exempel innehålla hastighet (skalär) och värden i ett rutnät. Med det här alternativet kan du överlagra skalärer och rutnät från olika storheter. I bilden nedan visas temperatur (rutnät) och vind (skalär).

[![bild31](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funktion: Mesh-lager: Visa vektorer eller pilar i ett användardefinierat rutnät
Skalärdata genereras vanligtvis i mitten eller hörnen av varje mesh-element. När skalärdata visas kan pilarna se glesa ut, vilket ofta gör det svårt att se den övergripande trenden. Med det här alternativet kan pilar visas i ett användardefinierat rutnät. Ytterligare skalärvärden interpoleras löpande och placeras i rutnätet.

[![bild32](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funktion: Stöd för typerna JSON och JSONB
PostgreSQL:s JSON-typer kan läsas. JSON-data kan visas i komponenterna som ”Nyckel/värde” (avbildningar), som ”Lista” (arrayer) eller som text.

[![bild33](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)

Funktionen finansierades av [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Stöd för ESRI:s tokenbaserade autentisering
QGIS autentiseringssystem har fått stöd för ESRI:s autentisering med tillfälliga token. Det gör det möjligt att ansluta till ArcGIS Feature Server och Map Server med en tilldelad tillfällig token.

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Hantering av ogiltiga geometrier i SQL Server
I senare versioner av QGIS används en säkrare metod för att läsa lager från SQL Server. Den kontrollerar automatiskt geometrin och reparerar den vid behov. Den här lösningen behövs på grund av hur SQL Server hanterar geometrier. Om en rad med ogiltig geometri påträffas kan en begäran avbrytas utan något felmeddelande och utan att alla objekt i lagret returneras. Tyvärr medför lösningen en betydande prestandaförlust.

I QGIS 3.4 tillkom en inställning som gör det möjligt att manuellt stänga av QGIS hantering av ogiltiga geometrier i SQL Server. Om inställningen ”Hoppa över hantering av ogiltiga geometrier” aktiveras i en SQL Server-anslutnings egenskaper hoppar QGIS över den resurskrävande geometrivalideringen. Användaren eller databasadministratören ansvarar då helt för att alla objekt i databasen har giltiga geometrier. **Det här alternativet används på egen risk. Felaktig aktivering kan leda till att objekt saknas och att data går förlorade.**

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
## QGIS Server
### Funktion: Insticksmoduler kan hantera serverns cache
Som standard cachelagrar QGIS Server endast WMS-dokumentet GetCapabilities i minnet. För WMTS behövs även ett sätt att cachelagra plattor. Cachehanteraren har dock inte utvecklats enbart för plattor.

Cachehanterarens insticksmodul kan användas för att cachelagra:
- WMS-, WFS-, WCS- och WMTS-dokumenten GetCapabilities
- WFS-dokumenten DescribeFeatureType
- WCS-dokumenten DescribeCoverage
- WMTS-bilderna GetTile
- WMS-bilderna GetLegendGraphic

Här är en cachehanterarklass i Python som inte kontrollerar om QGIS-projektet har ändrats:

    class PyServerCache(QgsServerCacheFilter):
    
        """ Used to have cache control """
    
        def __init__(self, server_iface):
            super(QgsServerCacheFilter, self).__init__(server_iface)
    
            self._cache_dir = os.path.join(tempfile.gettempdir(), "qgs_server_cache")
            if not os.path.exists(self._cache_dir):
                os.mkdir(self._cache_dir)
    
            self._tile_cache_dir = os.path.join(self._cache_dir, 'tiles')
            if not os.path.exists(self._tile_cache_dir):
                os.mkdir(self._tile_cache_dir)
    
        def getCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                return QByteArray()
    
            doc = QDomDocument(m.hexdigest() + ".xml")
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "r") as f:
                statusOK, errorStr, errorLine, errorColumn = doc.setContent(f.read(), True)
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            return doc.toByteArray()
    
        def setCachedDocument(self, doc, project, request, key):
            if not doc:
                print("Could not cache None document")
                return False
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "w") as f:
                f.write(doc.toString())
            return os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                os.remove(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
            return not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocuments(self, project):
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            for f in filelist:
                os.remove(os.path.join(self._cache_dir, f))
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            return len(filelist) == 0
    
        def getCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                return QByteArray()
    
            img = QImage(m.hexdigest() + ".png")
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "rb") as f:
                statusOK = img.loadFromData(f.read())
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            ba = QByteArray()
            buff = QBuffer(ba)
            buff.open(QIODevice.WriteOnly)
            img.save(buff, 'PNG')
            return ba
    
        def setCachedImage(self, img, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "wb") as f:
                f.write(img)
            return os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                os.remove(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
            return not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImages(self, project):
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            for f in filelist:
                os.remove(os.path.join(self._tile_cache_dir, f))
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            return len(filelist) == 0
    
Och så här läggs den till i QGIS Servers cachehanterare.

`servercache = PyServerCache(server_iface) server_iface.registerServerCache(servercache, 100)`

Funktionen finansierades av [Ifremer](https://wwz.ifremer.fr/)

Funktionen utvecklades av [3Liz](https://3liz.com)
### Funktion: Stöd för WMTS 1.0.0
QGIS Server 3.4 stöder OGC-standarden WMTS 1.0.0.

I projektets egenskaper kan användaren ange:
- vilken del av projektet (hela projektet, lagergrupper eller lager) som ska publiceras via WMTS
- plattornas minsta skala

QGIS Server återanvänder det referenssystem (CRS) som definierats i WMS för WMTS.

För att hantera plattornas cache måste en insticksmodul för QGIS Server med klassen QgsServerCacheFilter installeras och läsas in av QGIS Server.

[![bild34](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)

Funktionen finansierades av [Ifremer](https://wwz.ifremer.fr/)

Funktionen utvecklades av [3Liz](https://3liz.com)
### Funktion: Ange minsta skala för WMTS
Funktionen finansierades av <https://github.com/rldhont>

Funktionen utvecklades av <https://github.com/rldhont>
### Funktion: Stöd för loggning från QGIS Server till stderr
QGIS Server kan nu konfigureras att skriva loggar till stderr. Det görs genom att sätta miljövariabeln QGIS_SERVER_LOG_FILE till specialvärdet ”stderr”.

Funktionen finansierades av [OSLANDIA](https://oslandia.com)

Funktionen utvecklades av [Eric Lemoine](https://github.com/elemoine)
## Insticksmoduler
### Funktion: Stöd för krypterade zip-filer i insticksmodulhanteraren
Insticksmodulhanteraren kan nu installera insticksmoduler från lokala zip-filer även om de är krypterade.

[![bild35](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)

Funktionen finansierades av [Borys Jurgiel](https://github.com/borysiasty)

Funktionen utvecklades av [Borys Jurgiel](https://github.com/borysiasty)
### Funktion: Offline-redigering med GeoPackage
Vid offlineredigering går det att välja om exporten ska skapa en SpatiaLite- eller GeoPackage-fil för användning offline.

Funktionen finansierades av [Oester Messtechnik](https://messtechnik.ch/)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](https://www.opengis.ch)
## Programmerbarhet
### Funktion: QgsSpatialIndexKDBush
Ett mycket snabbt statiskt rumsindex för tvådimensionella punkter, baserat på ett kompakt kd-träd med hjälp av <https://github.com/mourner/kdbush.hpp>

Jämfört med QgsSpatialIndex har detta index följande egenskaper. Det stöder endast enskilda punktobjekt (inga multipunkter), är statiskt (objekt kan inte läggas till eller tas bort efter att indexet skapats), är mycket snabbare och stöder riktiga ”avståndsbaserade” sökningar som returnerar alla punkter inom en radie från sökpunkten.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Metoden QgsRasterDataProvider::sample för effektiv sampling av raster vid en given punkt
Detta är ett alternativ till metoden `QgsRasterDataProvider::identify`, som är mindre effektiv men har fler funktioner

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Nytt API-anrop för att returnera ett kurvutsnitt
Ett nytt PyQGIS-API gör det enkelt att hämta ett utsnitt från en LineString/Curve-geometri:

`QgsCurve::curveSubstring - Returns a new curve representing a substring of a curve, from a start distance and end distance.`

Om Z- eller M-värden finns interpoleras utdatafältens Z- och M-värden utifrån de befintliga nodernas värden. Metoden hanterar också krökta geometrier utan informationsförlust eller segmentering.

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](https://north-road.com)
### Funktion: Ändringar i sip-modulens API
På grund av ändringar i PyQt/sip-biblioteket har det rekommenderade sättet att importera modulen ändrats i QGIS 3.4. För bästa portabilitet bör insticksmoduler använda `from qgis.PyQt import sip` i stället för att direkt anropa `import sip`. Det nya importsättet säkerställer att koden fungerar på alla plattformar och i framtida QGIS-versioner.
### Funktion: Vektordataleverantörer i Python
Utveckling av API:et, en exempelprovider och tester som gör det möjligt att skapa en vektordataleverantör helt i Python.

[![bild36](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)

Funktionen finansierades av Good will

Funktionen utvecklades av Alessandro Pasotti
## 3D-funktioner
### Funktion: Förbättrad navigering
Det här uppdaterar kamerans vycentrum när kameran flyttas. Tidigare låg vycentrum alltid på höjden noll. När terrängen låg långt från nollnivån kändes det därför konstigt att luta och rotera kameran, eftersom centrum låg så långt bort.

Flytta kameran uppåt eller nedåt med Page Up och Page Down

Flytta kameran med bibehållen position med Ctrl + piltangenterna eller musen

[![bild37](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)

Funktionen finansierades av [QGIS-communityn genom gräsrotsfinansiering](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Animering
Du kan skapa en animering utifrån en uppsättning nyckelrutor med kamerapositioner vid bestämda tidpunkter. QGIS 3D interpolerar sedan kamerans positioner och rotationer mellan nyckelrutorna.

Skapa nyckelrutorna genom att först ställa in kartscenen genom att rotera, zooma eller flytta kameran. Tilldela sedan rutan en tidpunkt. Det finns flera metoder för interpolering mellan nyckelrutorna.

[![bild38](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)

Funktionen finansierades av [QGIS-communityn genom gräsrotsfinansiering](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Funktionen utvecklades av [Martian Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Enkel återgivning av 3D-linjesträngar
Det här läget för återgivning av 3D-linjer använder OpenGL:s linjeåtergivning i stället för att buffra linjer till polygoner och återge dem som mesh.

Fördelen är att 3D-linjerna inte förlorar sin Z-koordinat, vilket sker vid vanlig 3D-återgivning efter buffring.

Nackdelen är att linjerna inte kan vara breda (stöd finns i Qt3D först från 5.10, och även då saknar återgivningen snygga fogar och ändavslutningar) och att endast materialets omgivningsfärg används.

[![bild39](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Identifieringsverktyg för 3D-vyer
Ett nytt identifieringsverktyg har införts i 3D-kartan. Med verktyget kan du undersöka objekt i 3D-scenen.

[![bild40](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)

Funktionen finansierades av [Department of Environment, Land and Infrastructure Engineering (DIATI)](https://www.faunalia.eu/en/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) och [Faunalia](https://www.faunalia.eu)
### Funktion: Experimentellt Python-API
Vissa klasser från QGIS 3D har gjorts tillgängliga för Python-utvecklare. Det går nu att fråga efter eller ändra kartlagers 3D-renderare och läsa och skriva egenskaper hos ingående 3D-symboler, till exempel materialfärger. Observera att API:et tills vidare betraktas som experimentellt och därför kan ändras i kommande 3.x-versioner.

Funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Funktionen utvecklades av [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
