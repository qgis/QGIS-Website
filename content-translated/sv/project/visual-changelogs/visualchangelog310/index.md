---
HasBanner: false
draft: false
releaseDate: '2019-10-25'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.10
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.10{#changelog310 }
![bild1](images/projects/ce6ba8fc893e51ec721c9dded4dd98d11806a223.png)

Utgivningsdatum: 2019-10-25

QGIS 3.10 innehåller många ändringar och en hel del finslipning av befintliga funktioner. Här försöker vi beskriva de viktigaste. QGIS är ett projekt med öppen källkod. Om du har möjlighet får du gärna stödja arbetet genom donationer eller bidra till kod, dokumentation, webbplats och annat.

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som bidrar med sin tid och sitt arbete eller finansierar andras insatser. Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka qgis.org och hjälpa till!

QGIS får stöd av givare och stödmedlemmar. En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår [givarlista]({{< ref "/funding/donate.md" >}}). Om du vill bli officiell stödmedlem kan du läsa mer på [sidan om stödmedlemskap]({{< ref "/funding/membership.md" >}}). Stödet hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning. Nedan finns en fullständig lista över aktuella stödmedlemmar. Ett varmt tack till alla våra supportrar!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda den. Vi vill tvärtom uppmuntra människor överallt att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande i människors händer leder till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Kartverktyg
### Funktion: 3D-längder för linjer visas i identifieringsverktygets resultat
När du använder verktyget Identifiera objekt på en linjesträng i 3D visas nu linjens tredimensionella kartesiska längd i resultatet, tillsammans med de befintliga tvådimensionella kartesiska och ellipsoidiska längderna.

![bild2](images/entries/b1aba6e9334ee1d862bde8f66f9ae4d30d945703.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Symbolik
### Funktion: Standardinställning för omsampling av nya rasterlager
I QGIS 3.10 har vi lagt till en inställning för den omsamplingsmetod som ska användas som standard för nya rasterdatamängder. Du hittar den i panelen Rendering i dialogrutan Alternativ.

![bild3](images/entries/07ae51e244cc5b1d6a971e386ea98f1314a3dfb1.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Förbättrad kopiering och inklistring av symboler
Vi vill göra QGIS till ett användarvänligt kartverktyg som är roligt att arbeta med. Därför har vi lagt till flera kortkommandon i gränssnittet för att kopiera och klistra in symboler mellan olika delar av QGIS. Du kan till exempel kopiera en symbol från en kategori och klistra in den direkt i en annan kategori, i ett formobjekt i layouten eller i dialogrutan för stilhantering!

![bild4](images/entries/79f8365571da7b6c60f001f388d9c02d9e8920b2.webp)

Funktionen finansierades av [SMEC/SJ](https://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Placeringsläget ”Mitt på segmentet” för markör- och strecklinjesymbollager
Vi har lagt till ett nytt läge, ”Mitt på segmentet”, för placering av markörlinjer och strecklinjer. Det låter dig placera markörer eller streck mitt på enskilda linjesegment och ger kartografiska effekter som tidigare inte var möjliga. Det förbättrar också kvaliteten på lager som konverterats från ArcMap med verktyget [SLYR](https://north-road.com/slyr/).

![bild5](images/entries/c1f50067d50b909e38b7333ad5d8d415e763801d.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Flexiblare datadefinierade förskjutningsuttryck
I tidigare QGIS-utgåvor tilläts bara strängvärden i formatet ”x,y” för datadefinierade förskjutningar av symboler och etiketter. Användarna tyckte att det var förvirrande. I QGIS 3.10 tillåter vi därför även talarrayer som giltiga uttrycksresultat för förskjutningar, till exempel ”array(3,5)”.

![bild6](images/entries/1ccab8f4328238f5275e41c3d466bf27a5d097a2.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Etikettering
### Funktion: Skapa och hantera textformat och etikettinställningar i QGIS-stilar
I QGIS 3.10 har vi äntligen infört en efterlängtad funktion som låter användare hantera egna bibliotek med textformat och etikettinställningar tillsammans med sina befintliga symbolbibliotek!

I dialogrutan för stilhantering kan du nu hantera textformat, som lagrar teckensnitt, färg, konturer, skuggor och bakgrunder, samt lagerövergripande etikettinställningar. Ett ”textformat” innehåller bara teckensnitts- och andra utseendeinställningar, medan en ”etikettinställning” också innehåller lagertypsspecifika inställningar för bland annat placering, prioritet och rendering.

Textformat och etikettinställningar har samma funktioner som du är van vid för symboler och färgtoningar i stilar, däribland import och export till XML-filer, taggar, smartgrupper och favoriter ...

![bild7](images/entries/bf657c21ba6deaff10ff80611a77b435e12155e5.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [North Road](http://north-road.com)
### Funktion: Markörsymboler som etikettbakgrunder
Utöver de andra förbättringarna av etiketteringen i 3.10 kan du nu använda markörsymboler som bakgrund för etiketter. Du kan därmed använda markörsymbolernas alla funktioner för etikettbakgrunder, som ett komplement till befintliga former och SVG-bakgrunder!

![bild8](images/entries/3a9fd11192cdbdaa2f139a28d63cc33e1d10c3bc.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [North Road](http://north-road.com)
### Funktion: Hänvisningslinjer för etiketter
När man placerar etiketter på en tät karta är det vanligt att använda hänvisningslinjer. Etiketterna placeras då utanför sina objekt och förbinds med dem med en linje. I QGIS 3.10 finns inbyggt stöd för att snabbt skapa sådana hänvisningslinjer utan att behöva krångla med uttryck eller rita för hand!

Det finns många inställningar för hur hänvisningslinjerna ritas. Du kan använda alla QGIS funktioner för linjesymboler, däribland befintliga linjesymbolstilar, lagereffekter och datadefinierade inställningar!

I 3.10 kan du välja mellan stilarna \"Enkel\" (direkt linje) och \"Manhattan\" (räta linjesegment). Om du vill sponsra fler stilar i en kommande utgåva kan du kontakta QGIS-teamet för att få veta hur du kan bidra!

![bild9](images/entries/7bcc02d06eb7030a289e129b9bed2656d6c6fefb.webp)

Funktionen finansierades av [SMEC/SJ](https://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ändra justering av flerradstext för enskilda etiketter
Du kan nu styra justeringen av flerradig text för varje etikett. Aktivera verktyget Etikettegenskaper och klicka på en etikett i kartan för att se den nya inställningen för textjustering.

![bild10](images/entries/14b307efef5de1085e4c402d3e06e5dd10a64ae2.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Visa oplacerade etiketter
Om du har oroat dig för att den automatiska etikettplaceringen döljer viktiga etiketter på kartan är den här funktionen för dig! I QGIS 3.10 finns alternativet \"Oplacerade etiketter\" som visar exakt vilka etiketter som har dolts. Nu kan du se det som annars är dolt!

Den nya inställningen i verktygsfältet för etikettering visar oplacerade etiketter i rött. Färgen kan ändras i dialogrutan med projektets etikettinställningar. När du har hittat saknade etiketter kan du använda befintliga verktyg som \"Flytta etikett\" eller \"Visa/dölj etikett\" för att ordna om dem och göra dem synliga igen.

![bild11](images/entries/4e53a6482dacb6e2d6d1ff2a8c4592d98f82430a.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Överhängssträcka för linjeetiketter
I QGIS 3.10 har böjda etiketter fått inställningen \"Överlappningsavstånd\". Den styr hur långt en böjd etikett får sträcka sig förbi ett linjeobjekts ändar. Ett större avstånd ger etikettmotorn mer frihet att placera fler etiketter på bättre platser. Inställningen fungerar för både böjda och parallella etiketter och stöder millimeter, kartenheter, pixlar och datadefinierade avstånd.

![bild12](images/entries/0b830e5ea769aacfd9c5bf9d8028ed278590d803.gif)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Datadefinierad styrning av \"Etikettera alla delar av flerdelade objekt\"
Alternativet att etikettera alla delar var tidigare en av få etikettinställningar som inte kunde datadefinieras. I QGIS 3.10 kan du nu styra för varje objekt om alla delar ska etiketteras!

![bild13](images/entries/9db2c54c0d65bc61da8c0c46cfefcbab96c833df.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Styr \"Etikettera alla delar\" med verktyget Etikettegenskaper
En annan nyhet i QGIS 3.10 är att du interaktivt kan styra om alla delar av ett objekt ska etiketteras med verktyget Etikettegenskaper.

![bild14](images/entries/737cd2f8bc569ee9ad7df9aee02eec83b4e6facd.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Lodrät textorientering
Från version 3.10 kan QGIS återge lodrätt orienterade etiketter fullt ut. Berätta gärna om det för våra kinesiska, japanska och koreanska användare! :)

Du kan välja mellan två lodräta orienteringslägen. Det ena renderar alltid etiketter lodrätt och det andra väljer orientering dynamiskt utifrån etikettens rotation.

![bild15](images/entries/e49baccdb83da1b88433e2c7718642ae4a78810d.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Styr teckenavstånd
För att förbättra konverteringen av ArcMaps symbolik till QGIS med [SLYR](https://north-road.com/slyr/) har en ny inställning lagts till för att styra om etikettens teckensnitt ska använda kerning.

![bild16](images/entries/b2a650a874e263173a56d93b046df7f031eb8d6e.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Rendering
### Funktion: Rendera rasterlager utanför angiven utbredning
Beroende på servertekniken kan rasterlager rapportera en mindre kartutbredning än den yta som faktiskt kan renderas. Det märks särskilt för WMS-servrar med symbolik som sträcker sig utanför datans utbredning. Tidigare beskärde QGIS rasterlagren till den rapporterade utbredningen, vilket klippte av symboler vid lagrens kanter. Ett nytt alternativ låter dig åsidosätta beteendet och ignorera den rapporterade utbredningen för berörda servrar.

Funktionen utvecklades av Matthias Kuhn (Opengis.ch)
### Funktion: Georeferera PDF- och TIF-filer när kartduken sparas som bild eller PDF
I QGIS 3.10 har vi infört stöd för inbäddad georeferering i PDF- och TIF-filer när du sparar kartvyn som bild eller PDF.

![bild17](images/entries/1030adf0c9c0c46ff5a38a09ae16a735bdff3684.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Ny bilddekoration för kartduken
Vi har lagt till en ny dekoration för QGIS huvudkartduk där du kan lägga en rasterbild eller SVG-bild, till exempel en logotyp eller teckenförklaring, ovanpå kartan.

Precis som i andra delar av QGIS stöder bilddekorationen anpassade fyllnings- och konturfärger för parametriserade SVG-filer.

![bild18](images/entries/41ab256b477b0baf0971b398f882a6633cd12615.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Logaritmisk klassificering
Du kan nu använda logaritmisk klassificering när du skapar intervall för den graderade renderaren.

![bild19](images/entries/bb6303d9589972781988549283ef150700ba5863.webp)

Funktionen utvecklades av [OPENGIS.ch](https://www.opengis.ch)
## 3D-funktioner
### Funktion: Mätverktyg i 3D-kartvyn
Nu kan du mäta avstånd i 3D-kartvyer! Det nya verktyget finns i 3D-kartvyns verktygsfält och fungerar som 2D-mätverktyget, med samma inställningar för bland annat hjälplinjens färg, enheter och antal decimaler. Vänsterklicka för att lägga till en punkt, mittklicka för att ta bort den senaste och högerklicka för att börja om. Du kan till exempel mäta avståndet mellan två hustak eller längden på en flod som rinner nedför ett berg. Här visas mätverktyget i 3D:

Funktionen finansierades av [Google Summer of Code Program](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Funktionen utvecklades av [Ismail Sunni](http://ismailsunni.id)
### Funktion: Bildplansrendering av punkter
Vi har lagt till en ny renderingsstil för punktlager. Punkten kan visas med en QGIS-symbol, till exempel en markör eller SVG-bild, som alltid är vänd mot användaren och alltid har samma storlek. Du kan se exempel på användning i videon.

Funktionen finansierades av [Google Summer of Code Program](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Funktionen utvecklades av [Ismail Sunni](http://ismailsunni.id)
### Funktion: Navigering på skärmen i 3D
I tidigare QGIS-versioner kunde du navigera i 3D med mus och tangentbord. Det kan vara svårt för nya användare att komma igång. Med navigeringskontrollerna på skärmen kan du zooma in och ut, luta, panorera uppåt, nedåt, åt vänster och höger samt rotera 3D-kartvyn. Funktionen aktiveras från 3D-kartvyns verktygsfält. I videon visas hur den används:

![bild20](images/entries/570ff6f8c365a78d05bb56cfdbd8647f83aac331.webp)

Funktionen finansierades av [Google Summer of Code Program](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Funktionen utvecklades av [Ismail Sunni](http://ismailsunni.id)
## Utskriftslayouter
### Funktion: Teckenförklaringar med höger-till-vänster-ordning
Tack vare finansiering från användare med språk som skrivs från höger till vänster har vi lagt till nya alternativ för ordningen på teckenförklaringens element. Symbolerna kan placeras till vänster eller höger om texten, och det finns justeringsalternativ för grupper, undergrupper och elementtext.

Det går därmed att skapa teckenförklaringar anpassade för språk som skrivs från höger till vänster. När du skapar en ny teckenförklaring med en sådan språk- och regioninställning används denna justering som standard.

![bild21](images/entries/420b784c4fc79a09358201c8814cfe48b82dbbca.webp)

Funktionen finansierades av [Kaplan Open Source](https://kaplanopensource.co.il/)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Styr marginalen under grupp- och underrubriker i teckenförklaringen
Om du vill styra teckenförklaringens utseende med pixelprecision kan du nu i QGIS 3.10 justera avståndet under grupp- och underrubriker.

![bild22](images/entries/78263d3350afd05147928378f81dddba13961acc.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Datadefinierade inställningar i textformat
Mycket av den kartografiska styrkan i QGIS kommer från flexibiliteten i de datadefinierade symbolinställningarna. Nu kan du använda dem även för textformat, till exempel i skalstockarnas text i layouter.

![bild23](images/entries/69961f6faa732b683ccfb1ab539250b21ea5bd26.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Variabeln @scale_value
Som komplement till stödet för datadefinierade inställningar i textformat har vi lagt till uttrycksvariabeln @scale_value. Den kan användas när datadefinierade textformategenskaper utvärderas vid rendering av skalstockstext. Du kan då anpassa textformatet för varje etikett i skalstocken, till exempel visa vissa avståndsetiketter i fetstil.

![bild24](images/entries/ec2940b4222b8172403b20b0f70af0588c38f0cc.gif)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Alternativ för placering av skalstockens etiketter
Skalstockarna i layouter har fått två nya inställningar för etikettplacering. Du kan välja om etiketterna ska visas ovanför eller nedanför skalstocken och om de ska centreras på ett segment eller placeras vid dess slut.

![bild25](images/entries/e571fc1811ccf58e007a7913600b65377e31ed41.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Förenkla PDF- eller SVG-export
Tidigare QGIS-versioner skapade ofta mycket stora PDF- eller SVG-filer med många överflödiga hörn som inte gick att skilja åt vid exportens punktäthet. Nu förenklas geometrier som standard när PDF- eller SVG-filer skrivs, så att överflödiga hörn tas bort automatiskt. Vid 300 dpi tas exempelvis hörn som ligger närmare varandra än 1/600 tum bort.

Den nya inställningen \"Förenkla geometrier för att minska filstorleken\" finns i exportdialogerna för SVG och PDF när du exporterar en layout, atlas eller rapport.

Dina utskriftslayouter i QGIS behöver inte längre ge orimligt stora och komplexa exportfiler! Förutom filstorleken kan det skapa problem när filerna öppnas i andra program, till exempel Inkscape, som kan bli mycket långsamt av alla vertexar ... aj!

![bild26](images/entries/7eea84e316a148c6872369d3df5fb63a6bc2f043.webp)

Funktionen finansierades av GeoPDF-exportgruppen: Land Vorarlberg, kantonerna Zug, Thurgau och Neuchâtel, städerna Wien och Dornbirn samt Biodiversity Information Service for Powys & Brecon Beacons National Park

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrad SVG-export med lager
Enligt användarnas återkoppling var tidigare versioners lagerindelade SVG-filer besvärliga att arbeta med. I QGIS 3.10 har funktionen gjorts om, så att SVG-lagrens namn nu motsvarar lagernamnen i QGIS. Det gör innehållet mycket lättare att förstå för formgivare! Läs mer om detta och relaterade funktioner [här](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/).

![bild27](images/entries/dac35ad47f56dd24456df6d318359a0d70efeb15.webp)

Funktionen finansierades av GeoPDF-exportgruppen

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Indikator för omritning av layoutkartor
I tidigare QGIS-utgåvor gick det inte att se om en kartuppdatering i utskriftslayoutens redigerare var klar. En ny indikator i statusfältet visar nu när en omritning pågår i bakgrunden. Då ser du direkt när kartan är klar!

![bild28](images/entries/8c6426a723b9fdc1cead1949f3304db4763ecb9c.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: GeoPDF-export
När du exporterar PDF-filer från QGIS kan du nu välja GeoPDF. I en PDF-läsare som stöder formatet kan du visa och dölja lager, panorera och zooma i dokumentet samt identifiera objekt interaktivt! Du kan också läsa in GeoPDF-dokumenten i QGIS igen som vektorlager och se alla objekt på sina ursprungliga platser med sina ursprungliga attributvärden.

GeoPDF kan exporteras från både utskriftslayouter och kartvyn. Du kan bland annat styra vilka lager som exporteras som interaktiva lager. Du kan även exportera flera kartteman till ett enda GeoPDF-dokument så att läsarna kan växla mellan dem!

Observera att export till GeoPDF kräver en QGIS-version byggd med GDAL 3.0 eller senare.

Läs mer på [QGIS 3.10 Loves GeoPdf](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/)

![bild29](images/entries/9f73cce9c3f3ff81c6b66adab654ff4e23524ae1.webp)

Funktionen finansierades av GeoPDF-exportgruppen: Land Vorarlberg, kantonerna Zug, Thurgau och Neuchâtel, städerna Wien och Dornbirn samt Biodiversity Information Service for Powys & Brecon Beacons National Park

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Datadefinierade rutnätsegenskaper
Du kan nu styra kartrutnät i layouter datadefinierat. Det ger större frihet att utforma rutnäten och styra deras beteende och gör det möjligt att skapa layoutmallar och atlaser där rutnäten anpassas dynamiskt när kartskalan ändras.

Nu kan du ange datadefinierad styrning för:
- om rutnätet är aktiverat
- rutnätets intervall i x- och y-led
- rutnätets förskjutning i x- och y-led
- rutnätsramens storlek och marginal
- annoteringarnas avstånd från rutnätsramen
- rutnätskorsens storlek
- rutnätsramens linjebredd

![bild30](images/entries/e219a18e997a6506314c1777c94050bf4a69cf9b.webp)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Dynamiska storlekar för rutnätssegment
Precis som den befintliga inställningen med samma namn för skalstockar låter den här inställningen dig ange ett intervall för kartrutnätet utifrån sidstorleken. Rutnätsintervallet beräknas dynamiskt utifrån kartans utbredning och skala. Det största lämpliga avrundade intervallet väljs så att rutnätsstorlekarna hamnar inom önskat spann.

Ändringen gör att du kan skapa layouter och layoutmallar med rutnät som anpassar sig till ett brett intervall av kartskalor.

![bild31](images/entries/245ada907ba2e14ad291dae54b93adb327b64225.webp)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Geografiska bokmärken för layoutkartor
En annan efterlängtad funktion i QGIS 3.10 är en ny knapp i verktygsfältet för kartobjektets egenskaper i layouten. Den låter dig direkt ange utbredningen från ett geografiskt bokmärke!

![bild32](images/entries/4b8ed681a38435a2f0bf299fd28f299e2873848c.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Uttryck
### Funktion: Nya uttrycksfunktioner
- **attributes()**: returnerar en avbildning med alla attribut från ett objekt, där fältnamnen är nycklar. Nu finns flexibelt stöd för att arbeta med avbildningar i uttryck, så du kan snabbt omvandla objektets alla attribut till en avbildning som fungerar med dessa funktioner!
- Nya valfria formatparametrar har lagts till i funktionerna **to_date**, **to_datetime** och **to_time**
- | **collect_geometries**: den nya funktionen samlar geometrier till ett flerdelat geometriobjekt. Geometridelarna kan anges som separata argument eller, mer flexibelt, som en array. Du kan till exempel skapa geometrier genom att omvandla en array från generate_series med en iterator: | `collect_geometries( array_foreach( generate_series( 0, 330, 30), project($geometry, .2, radians(@element)) ) )` | Det ger en fin radiell effekt med punkter runt objektets centrala punkt när det används som en MultiPoint-georigenerator
- En ny variant av uttrycksfunktionen **make_line** tar emot en array med punkter. Då kan du skapa linjer av ett varierande antal punkter och av sekvenser från aggregat eller dynamiskt skapade följder.

## Digitalisering
### Funktion: Stöd för GPS-tidsstämplar
GPS-funktionerna i QGIS har gjorts om i 3.10. Nya alternativ gör att GPS-tidsstämplar automatiskt kan hämtas och lagras tillsammans med GPS-baserade objekt.

Funktionen finansierades av [NIWA](https://niwa.co.nz/)

Funktionen utvecklades av [Alessandro Pasotti (North Road)](http://north-road.com)
### Funktion: Tillåtna undantag för luckor
I QGIS 3.4 infördes möjligheten att konfigurera topologikontroller som körs när lager sparas. I 3.10 har kontrollen av \"mellanrum\" fått ett alternativ för att uttryckligen tillåta vissa mellanrum. Undantagen sparas i ett separat lager som du kan välja. När ett mellanrum upptäcks kan du antingen rätta det eller lägga till det bland de tillåtna undantagen med ett knapptryck.

![bild33](images/entries/4a7b306942755ac96cfa9bc97abbfd7815d17ad4.webp)

Funktionen finansierades av [Kanton Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Datahantering
### Funktion: Sammansatta främmande nycklar
I QGIS 3.10 kan du skapa lagerrelationer som använder sammansatta främmande nycklar. QGIS stöder nu fullständigt redigering av överordnade och underordnade objekt som länkas med fler än ett attribut. Funktionen finns under Projektegenskaper -> Relationer.

![bild34](images/entries/6b2177a5781bc2d5cdfb63f121501a734897e4a1.webp)

Funktionen finansierades av [California Geological Survey](https://www.conservation.ca.gov/cgs)

Funktionen utvecklades av [OPENGIS.ch](https://www.opengis.ch)
### Funktion: Lägg till cirkulära databeroenden
Har du haft problem med snäppning när ett objekt ändras av någon annan eller av en databasutlösare? Databeroenden gör att innehållet i beroende lager kan uppdateras när data ändras. Stödet har förbättrats så att även det ändrade lagret kan uppdateras, vilket ger ett slags cirkulärt beroende, till exempel när ett punktlager och ett linjelager är beroende av varandra. Då slipper du snäppa till objekt som inte längre finns!

Mer information finns i [pull request](https://github.com/qgis/QGIS/pull/30947)

![bild35](images/entries/3b93e7b25eef3e3f149ba8db022e467258a74116.webp)

Funktionen finansierades av [QGIS.org](https://qgis.org)

Funktionen utvecklades av [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Formulär och komponenter
### Funktion: Uppdatera beroende widgetar i realtid
Komponenternas värden uppdateras i realtid när de refererade fälten redigeras. Om komponent A har ett standardvärde som beror på komponent B uppdateras A så snart B redigeras.

![bild36](images/entries/0f24e8e2746cb4b7890d015c2ae476f1f1bf96ef.webp)

Funktionen finansierades av [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](http://www.opengis.ch)
## Analysverktyg
### Funktion: Sparade filteruttryck för attributtabeller
I tidigare QGIS-versioner kunde du filtrera attributtabeller med egna uttryck, men uttrycken försvann när tabellen stängdes. Nu kan du spara och hantera egna uttrycksfilter i attributtabellens dialogruta. Du kan bygga upp en personlig samling användbara filter som alltid finns tillgängliga för återanvändning med några enkla musklick!

![bild37](images/entries/d6791d32d649fdc3b2e86aa257a33796391e13e0.webp)

Funktionen finansierades av [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Funktionen utvecklades av [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Funktion: Nya operatorer för rasterkalkylatorn
Funktionerna `abs`, `min` och `max` finns nu i rasterkalkylatorns gränssnitt!

![bild38](images/entries/8a0081e087a6f9ff9180615f34bb56ea6dccc649.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net)
## Bearbetning
### Funktion: Ny algoritm ”Punkt till lager”
Algoritmen skapar ett nytt vektorlager med ett enda objekt vars geometri motsvarar en angiven punkt. I modeller kan den omvandla en punkt som indata till ett lager som sedan kan användas av andra algoritmer som kräver lagerindata.

![bild39](images/entries/9f61759f0b8d6a61ea070a5328c4f641c582778e.webp)

Funktionen utvecklades av Olivier Dalang
### Funktion: Avancerade modellparametrar
När du skapar indata för en bearbetningsmodell kan du nu markera parametrarna som **Avancerade**. De är som standard dolda när användare kör modellen via bearbetningsverktygslådan

![bild40](images/entries/d9224e26da62b092d56fd091195942d4142e9bd7.webp)

Funktionen utvecklades av Alex Bruy
### Alla GDAL-baserade algoritmer stöder nu fritt angivna ”ytterligare parametrar”
Vi har lagt till den valfria parametern ”Ytterligare kommandoradsparametrar” i alla GDAL-algoritmer. Den är användbar när du behöver ange kommandoradsargument som inte finns i algoritmens gränssnitt.

![bild41](images/entries/18f42d184246ed167be10dee72f5000671d7ac01.webp)

Funktionen utvecklades av Alex Bruy
### Funktion: Metarutstorlek för XYZ-rutor
Du kan nu ange en egen metarutstorlek när du skapar XYZ-kartplattor. Större värden kan påskynda renderingen och förbättra etiketteringen med färre luckor utan etiketter, men kräver mer minne.

![bild42](images/entries/471f15d2616ffc1531c8eef95d4d8ed87d161998.webp)

Funktionen utvecklades av Martin Dobias
### Funktion: Ny parametertyp för färger
QGIS 3.10 har fått en ny parametertyp för bearbetningsmodeller och skript som låter användaren välja ett färgvärde. Den är användbar i modeller och algoritmer som behöver en färg som indata!

![bild43](images/entries/87cae0401b93aa308c156a615e63a71e98d25980.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny algoritm ”Skapa stildatabas från projekt”
Algoritmen extraherar alla stilobjekt, däribland symboler, färgtoningar, textformat och etikettinställningar, från ett QGIS-projekt och lagrar dem i en ny XML-stildatabas. Den kan sedan hanteras och importeras via dialogrutan för stilhantering.

![bild44](images/entries/8d6075eb1c4fc38b76f9761836048e940be408f8.webp)

Funktionen finansierades av [SMEC/SJ](https://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Filfilter och standardvärden för fil- och mappindata i modeller
För fil- och katalogindata i bearbetningsmodeller har vi lagt till ett filfilter med några standardformat som valfria förinställningar. Du kan nu också ange ett standardvärde för dessa indata.

![bild45](images/entries/94fe90f54308a81c5f031066c132e1ad5e8e6ac2.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny algoritm ”Kombinera stildatabaser”
Den nya algoritmen kombinerar flera QGIS-stildatabaser till en enda utdatafil. Om symboler i olika källdatabaser har samma namn får de unika namn i den kombinerade databasen. Det gör det enkelt att slå samman flera separata stildatabaser.

Det fungerar utmärkt med resultat som skapats genom att köra ”Skapa stildatabas från projekt” i batchläge!

![bild46](images/entries/479f2a711f8c4b254e72348eda3c79187d4117f2.webp)

Funktionen finansierades av [SMEC/SJ](https://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Skapa XYZ-rutor med flera trådar
Den befintliga algoritmen Skapa XYZ-rutor har optimerats och kan nu skapa rutor med flera bearbetningstrådar.

![bild47](images/entries/60aac076d447f244dd232a8e8766a109032a9540.webp)

Funktionen utvecklades av Isghj5
### Funktion: Nya algoritmer för att exportera och importera bokmärken till och från kartlager
Som komplement till omarbetningen av geografiska bokmärken i QGIS 3.10 har nya algoritmer lagts till i bearbetningsverktyget. De kan skapa bokmärken som motsvarar objekten i ett lager eller exportera befintliga geografiska bokmärkens utbredningar till ett nytt polygonlager.

![bild48](images/entries/d0471bc7ea65e476537c8828a7850a64ca9120ef.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny algoritm ”Dela objekt efter tecken”
Den nya algoritmen delar upp objekt i flera utdataobjekt genom att dela ett fältvärde vid ett angivet tecken.

Om ett lager till exempel innehåller objekt med flera kommaseparerade värden i ett enda fält kan algoritmen fördela värdena över flera utdataobjekt. Geometrier och övriga attribut förblir oförändrade.

Avgränsarsträngen kan också vara ett reguljärt uttryck för större flexibilitet.

Algoritmen är avsedd för modeller som behöver bearbeta indatafiler med flera sammanfogade värden i ett enda attribut, till exempel vid geokodning av en tabell med strängar i formatet ”address1,address2,address3”.

![bild49](images/entries/a0adf902641c8ace142d9749e632e114262342cd.webp)

Funktionen finansierades av [SMEC/SJ](https://www.smec.com/en_au)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Ny algoritm för att stiga längs en linje
Algoritmen ”Climb Along Line”, som tidigare fanns som insticksmodul, ingår nu i QGIS verktygslåda. Den beräknar de sammanlagda höjdskillnaderna längs linjer i ett indatalager utifrån hörnens Z-värden. En kopia av indatalagret returneras med extra attribut för sammanlagd stigning och nedstigning samt lägsta och högsta Z-värde för varje linje.

![bild50](images/entries/1b68212fa4a991c79f7d352b5ee3798d0e9a10a3.webp)

Funktionen utvecklades av [Håvard Tveite (NMBU) och Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Funktion: Portera algoritmen Skapa rutnät till C++
Algoritmen Skapa rutnät har flyttats från Python till C++ för att öka hastigheten. Den är nu mycket snabbare och kan skapa regelbundna vektorrutnät med punkter, linjer, rektanglar, romber eller hexagoner med hög upplösning över mycket stora områden, till exempel hela länder, på rimlig tid.

![bild51](images/entries/6ef35bc88e69aaf92f5f223249bf792ffd4d28d5.webp)

Funktionen finansierades av [Clemens Raffler](https://twitter.com/root676)

Funktionen utvecklades av [Clemens Raffler](https://github.com/root676)
## Bläddraren
### Funktion: Extrahera symboler från QGIS-projekt i bläddraren
Panelen Bläddrare i QGIS har fått allt fler funktioner! I 3.10 finns ett nytt alternativ: ”Extrahera symboler” när du högerklickar på ett QGIS-projekt i bläddraren. Det öppnar stilhanteraren med alla symboler, färgtoningar, textformat och etikettinställningar från projektet, så att du enkelt kan exportera dem.

![bild52](images/entries/4c9dd54203cbce44f91e85ed1ff01f1cbb4a40c5.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
## Allmänt
### Funktion: Visa nyheter på välkomstsidan
Ett utvalt nyhetsflöde från QGIS visas nu på välkomstsidan. Projektet har därmed en direkt kanal för nyheter till alla användare! Där kan du vänta dig nyheter, tips och evenemang från QGIS!

![bild53](images/entries/d3822539302bcd15ae05ef697abafaa1aa5c3ae4.webp)

Funktionen finansierades av QGIS.org

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Enheterna milliradianer (SI) och mil (Nato)
I QGIS 3.10 kan du mäta vinklar i två nya enheter, milliradianer (SI-definition) och mil (Nato).

![bild54](images/entries/f208b7c32bfe608a448dc2e9359de20e3e4397dd.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Filtrering i dialogrutan för gränssnittsanpassning
Vi har lagt till ett nytt sökfält i dialogrutan Anpassa gränssnittet. Där kan du filtrera komponenterna och enkelt hitta den du vill anpassa...

![bild55](images/entries/57f395b303ba963e67242e0f2cfe7104e61f2ad0.webp)

Funktionen utvecklades av DelazJ
### Funktion: Förbättrad automatisk reparation av trasiga lager
När sökvägen till ett lager rättas i ett projekt söker QGIS 3.10 automatiskt igenom alla andra brutna sökvägar och försöker rätta dem som pekade på samma ursprungliga filsökväg. Allt som gör det snabbare att rätta lagrens sökvägar är välkommet!

![bild56](images/entries/0119e6f0b3d950d613d224d7bbd53a38575b3579.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Förbättrade geografiska bokmärken
I QGIS 3.10 har visningen och hanteringen av geografiska bokmärken gjorts om. De visas nu i bläddrarpanelen och kan ordnas i egna kategoriserade mappar. Det gör det mycket enklare att navigera bland och hantera bokmärkena.

Vi har också lagt till en ny bokmärkesredigerare med en widget för utbredning som gör bokmärken enklare att redigera.

Du kan nu även dra och släppa bokmärken på kartvyer så att sekundära kartvyer zoomar till ett visst bokmärke. I projekt med flera kartvyer kan du alltså släppa bokmärket på den vy du vill zooma.

![bild57](images/entries/8329961bfa04631c5a970888f9a21bad66ddc6fa.webp)

Funktionen utvecklades av Mathieu Pellerin och Nyall Dawson
### Funktion: Åtgärden ”Välj objekt igen” på menyn Redigera -> Välj
Har du någon gång lagt tio minuter på att markera objekt och sedan råkat avmarkera alla med ett felaktigt musklick? Nu kan du återställa lagrets urval efter att det rensats med det nya alternativet ”Välj objekt igen” på menyn Redigera!

![bild58](images/entries/e1234a3ca30866b91f64f97b83fdf0fb90838cb6.webp)

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Parallellisera uppbyggnaden av snäppindex
Beräkningen av snäppcachen har parallelliserats för varje lager och sker nu utan att blockera gränssnittet. Du kan fortsätta använda QGIS medan cachen byggs upp, till exempel börja redigera noder.

Funktionen utvecklades av Oslandia
### Funktion: Mallar för QGIS-projekt
I QGIS 3.10 kan du använda projektmallar direkt från välkomstsidan. Du kan också tillhandahålla mallar för hela organisationen genom att placera dem i en systemkatalog. Det går sedan tidigare att lägga dem i en användarprofils katalog.

![bild59](images/entries/5adaa5a973e0b232bae3a8dbab8739c8887ac70e.webp)

Funktionen finansierades av [QGIS-projektet](https://www.qgis.org)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Dataleverantörer
### Funktion: Läs- och skrivstöd för .shz och .shp.zip
I QGIS-versioner byggda med GDAL 3.1 kan du nu öppna och redigera ZIP-komprimerade shapefiler med ett lager (.shz) eller flera lager (.shp.zip). Oavsett vad du tycker om shapefile och GeoPackage kan du glädjas åt att hålla katalogerna prydliga genom att lagra shapefiler som en enda fil!

Funktionen utvecklades av Even Rouault
### Funktion: Autentisering för Oracle-datakällan
Vi har uppdaterat datakällan för Oracle med fullt stöd för det inbyggda autentiseringssystemet i QGIS.

Funktionen utvecklades av Jürgen Fischer
### Funktion: Bättre stöd för PostGIS-raster
Rasterlager i PostGIS visas nu i bläddrarpanelen och i dialogrutan för hantering av datakällor, så att du enkelt kan hantera och lägga till dem i projekten. Bläddraren stöder för närvarande bara läsning. Du kan inte dra raster till en PostGIS-databas därifrån.

Funktionen utvecklades av Alessandro Pasotti
### Funktion: Oracle – stöd för databastransaktioner
I version 3.10 har vi förbättrat datakällan för Oracle och lagt till stöd för att redigera lager via transaktioner.

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Z- och M-dimensioner i lager med avgränsad text
Vi har lagt till valfritt stöd för Z- och M-fält i datakällan i QGIS för avgränsad text. Du kan nu skapa lager med Z- eller M-värden direkt från CSV-filer.

![bild60](images/entries/bfaa5fc4c03d27e5345475172f5e7bdb20a4f6ff.webp)

Funktionen utvecklades av [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funktion: Statiska datakällor
Ett omfattande arbete bakom kulisserna inför QGIS 3.10 var omstruktureringen av datakällornas infrastruktur. Datakällor stöder nu både dynamisk och statisk länkning. Det var en förutsättning för att bygga QGIS-bibliotek på plattformar som inte stöder dynamisk länkning, som iOS. Det gör att QGIS-baserade verktyg som insamlingsappen Input kan distribueras för iOS-enheter!

Funktionen finansierades av [Lutra Consulting Ltd.](http://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Peter Petrik, Martin Dobias](http://www.lutraconsulting.co.uk/about)
## QGIS Server
### Funktion: Använd SVG i QGIS Server
Tidigare versioner av QGIS Server hade renderingsproblem när ett projekt använde externa SVG-filer, till exempel filer på externa HTTP-servrar. QGIS Server hämtar nu dessa resurser på ett förbättrat sätt. Du kan därför använda externa SVG-sökvägar i lager och publicera dem som WMS utan renderingsproblem i QGIS Server.

![bild61](images/entries/71d731c71f864fcb542f2f7ec52c68e4c03068d3.webp)

Funktionen finansierades av [Ifremer](https://sextant.ifremer.fr/)

Funktionen utvecklades av [René-Luc D'Hont (3Liz)](https://www.3liz.com/)
### Funktion: WMS-dimension
I QGIS 3.10 kan en WMS-server stödja flera typer av dimensioner, till exempel tid och höjd. Dimensionen måste definieras på lagernivå och kan användas av WMS-klienten för att filtrera den begärda informationen. WMS Time ingår i WMS Dimension.

![bild62](images/entries/45744c5a4a4c94e1c71a91bcfa7b672333002e75.webp)

Funktionen finansierades av [Ifremer](https://sextant.ifremer.fr/)

Funktionen utvecklades av [René-Luc D'Hont (3Liz)](https://www.3liz.com/)
### Funktion: Stöd för OAPIF (även kallat WFS3) i QGIS Server
QGIS Server 3.10 är en av de allra första geodatservrarna som stöder den nya standarden [OGC API - Features - Part 1: Core](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html), även känd som WFS3!

Den helt nya implementationen ger en HTML- och JSON-baserad tjänst för webbkartutveckling, inklusive ett enkelt WebGIS-gränssnitt som fungerar direkt och enkelt kan anpassas med ett system för HTML-mallar.

Mer information finns i [dokumentationen](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html#wfs3-ogc-api-features)

![bild63](images/entries/81af9beefcd8522ecc0f953b2a6b9b4895e35675.webp)

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net)
## Programmerbarhet
### Funktion: Ny klass QgsBookmarkManager
Den nya klassen är knuten till QgsProject och QgsApplication och ger ett stabilt, understött sätt att hantera projektets och globala bokmärken. Tidigare behövde du ändra projektnycklar eller en SQLite-databas direkt med en odokumenterad och instabil metod. Nu kan insticksmoduler och skript läsa, ändra och hantera rumsliga bokmärken!

Funktionen finansierades av [North Road](http://north-road.com)

Funktionen utvecklades av [Nyall Dawson (North Road)](http://north-road.com)
### Funktion: Nytt API för databasanslutningar för datakällor
Tack vare finansiering från bidragsprogrammet för QGIS kan du nu använda ett [nytt API](https://github.com/qgis/QGIS/pull/31190) för enhetlig hantering av databasanslutningar. Det nya anslutnings-API:et ger också utvecklare av insticksmoduler användbara metoder för att hämta information om tabeller och scheman, köra valfria SQL-frågor och få resultaten som en Python-array.

Funktionen finansierades av QGIS

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net)
## Viktiga rättelser
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| Krasch när element i utskriftslayouten tas bort | [#31549](https://github.com/qgis/QGIS/issues/31549) |  |  |
| Python-fel i DB Manager | [#31457](https://github.com/qgis/QGIS/issues/31457) |  |  |
| QGIS 3.4.11: När du klickar på en PDF-adress i ett GetFeatureInfo-svar uppstår ett fel | [#31542](https://github.com/qgis/QGIS/issues/31542) | Redan åtgärdat av mig i 3.8 och Master |  |
| Filbevakning lägger inte till nya kolumner | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Etiketternas bakgrund saknas i äldre projekt och stilar | [#31427](https://github.com/qgis/QGIS/issues/31427) | [PR #3164](https://github.com/qgis/QGIS/pull/31647) |  |
| Dialogrutan ”Textformat” visar redigerbara buffertegenskaper trots att ”Rita textbuffert” är avmarkerat | [#31428](https://github.com/qgis/QGIS/issues/31428) | [PR #3173](https://github.com/qgis/QGIS/pull/31734) |  |
| Widgeten på symbologifliken expanderar inte horisontellt i dialogrutan för lageregenskaper | [#31449](https://github.com/qgis/QGIS/issues/31449) | [PR #3166](https://github.com/qgis/QGIS/pull/31665) |  |
| Filbevakning lägger inte till nya kolumner | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Ej rapporterat men relaterat till #31452 | [PR #3168](https://github.com/qgis/QGIS/pull/31688) |  |  |
| Det går inte att lägga till WMS-tjänsten i QGIS, men samma webbadress fungerar i andra klienter | [#31661](https://github.com/qgis/QGIS/issues/31661) |  |  |
| QGIS Server – hämtning av funktionsbeskrivning misslyckades: SSL-handskakningen misslyckades | [#31675](https://github.com/qgis/QGIS/issues/31675) |  |  |
| Trolig regression vid multiplikation av villkor i rasterkalkylatorn | [#31193](https://github.com/qgis/QGIS/issues/31193) | [PR #3169](https://github.com/qgis/QGIS/pull/31690) |  |
| Trasiga GPKG-åtgärder i bläddraren | [#31730](https://github.com/qgis/QGIS/issues/31730) | [PR #3173](https://github.com/qgis/QGIS/pull/31731) |  |
| När dialogrutan för datakällor ändrar storlek ändras inte storleken på paneler utan fokus | [#31732](https://github.com/qgis/QGIS/issues/31732) | [PR #3174](https://github.com/qgis/QGIS/pull/31741) |  |
| Bearbetning på plats som omvandlar flerdelade objekt till enskilda objekt hanterar inte unikhetsbegränsningar | [#31634](https://github.com/qgis/QGIS/issues/31634) | [PR #3175](https://github.com/qgis/QGIS/pull/31750) | [PR #3181](https://github.com/qgis/QGIS/pull/31810) |
| Krasch när en teckenförklaring läggs till via Python | [#31713](https://github.com/qgis/QGIS/issues/31713) |  |  |
| Gränssnittet: Teckenförklaringen uppdateras inte när klassificeringsgränserna ändras | [#31643](https://github.com/qgis/QGIS/issues/31643) | Påverkas inte | [PR #3183](https://github.com/qgis/QGIS/pull/31834) |
| Gränssnittet: Felmeddelandet för PostGIS-lager är till föga hjälp för användaren, försvinner och borde inte visas | [#31799](https://github.com/qgis/QGIS/issues/31799) | [PR #3184](https://github.com/qgis/QGIS/pull/31841) |  |
| Server: Kontextberoende GetLegendGraphics (BBOX) misslyckas om WIDTH och HEIGHT saknas | [#31846](https://github.com/qgis/QGIS/issues/31846) | [PR #3186](https://github.com/qgis/QGIS/pull/31865) | [PR #3188](https://github.com/qgis/QGIS/pull/31882) |
| Krasch vid förlängning/beskärning | [#31864](https://github.com/qgis/QGIS/issues/31864) |  |  |
| Gränssnittet: Varje klick på upp- eller nedpilen för antalet klasser utlöser händelsen två gånger | [#31635](https://github.com/qgis/QGIS/issues/31635) | [PR #3187](https://github.com/qgis/QGIS/pull/31871) |  |
| GPKG-projekt markeras inte som ändrat när det tas bort från lagringen | [#30550](https://github.com/qgis/QGIS/issues/30550) | [PR #3187](https://github.com/qgis/QGIS/pull/31876) |  |
| Åtgärda ej rapporterat fel vid konvertering från QVariantList till JSON i QgsJsonUtils | Ej rapporterat | [PR #3192](https://github.com/qgis/QGIS/pull/31920) |  |
| Krasch när WMS läggs till | [#31927](https://github.com/qgis/QGIS/issues/31927) | [#31927](https://github.com/qgis/QGIS/issues/31927) | [PR #3197](https://github.com/qgis/QGIS/pull/31979) |
| Teckenändring i rasterkalkylatorn fungerar inte när OpenCL är aktiverat | [#32023](https://github.com/qgis/QGIS/issues/32023) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Kartans snappningsenheter visas alltid som ”meter” även när projektet använder andra enheter | [#31961](https://github.com/qgis/QGIS/issues/31961) | [PR #3201](https://github.com/qgis/QGIS/pull/32018) |  |
| Rasterkalkylatorn i QGIS skapar raster som enbart innehåller nodata | [#32025](https://github.com/qgis/QGIS/issues/32025) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Problem när projekt öppnas från PostgreSQL | [#32050](https://github.com/qgis/QGIS/issues/32050) | [PR #3206](https://github.com/qgis/QGIS/pull/32062) |  |
| GetLegendGraphic visar samma symbol för alla poster i en innehållsbaserad teckenförklaring | [#32020](https://github.com/qgis/QGIS/issues/32020) |  |  |
| WFS känner inte igen den annonserade GeoJSON-strängen för outputFormat | [#32065](https://github.com/qgis/QGIS/issues/32065) | [PR #3210](https://github.com/qgis/QGIS/pull/32106) |  |
| Det går inte att skapa index i GeoPackage (QGIS 3.8.3) | [#32094](https://github.com/qgis/QGIS/issues/32094) |  |  |
| Importalternativet ”Skapa endelsgeometrier i stället för flerdelade” i DB Manager fungerar inte | [#32089](https://github.com/qgis/QGIS/issues/32089) | [PR #3210](https://github.com/qgis/QGIS/pull/32108) |  |
| GetLegendGraphic visar samma symbol för alla poster i en innehållsbaserad teckenförklaring | [#32020](https://github.com/qgis/QGIS/issues/32020) | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| Problem med kontextberoende WFS-teckenförklaring när kartdukens CRS skiljer sig från lagrets CRS | Ej rapporterat | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| PostGIS/GeoJSON: Det går inte att ange negativa tal i heltalsfält | [#32149](https://github.com/qgis/QGIS/issues/32149) | [PR #3216](https://github.com/qgis/QGIS/pull/32161) |  |
| Informationsfliken i WMS-lageregenskaper svarar inte om WMS-tjänsten innehåller många lager | [#32213](https://github.com/qgis/QGIS/issues/32213) | [PR #3226](https://github.com/qgis/QGIS/pull/32269) |  |
| Datakällor: Flerradiga kommentarer för PostgreSQL-tabeller gör rutnätet svårläst | [#32257](https://github.com/qgis/QGIS/issues/32257) | [PR #3233](https://github.com/qgis/QGIS/pull/32336) |  |
| Fler avrefereringar av null-pekare när insticksmoduler är avstängda | [#32347](https://github.com/qgis/QGIS/issues/32347) | [PR #3235](https://github.com/qgis/QGIS/pull/32351) |  |
| Avrefereringar av null-pekare när insticksmoduler är avstängda | [#32338](https://github.com/qgis/QGIS/issues/32338) | [PR #3234](https://github.com/qgis/QGIS/pull/32345) |  |
| ”Slå samman objekt” och ”Slå samman objektegenskaper” har trasiga numeriska funktioner | [PR #3236](https://github.com/qgis/QGIS/pull/32360) | [PR #3236](https://github.com/qgis/QGIS/pull/32360) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| GDAL-skript i Bearbetning behöver citattecken runt attributnamn | [#30878](https://github.com/qgis/QGIS/issues/30878) | [PR #3171](https://github.com/qgis/QGIS/pull/31712) | [PR #3171](https://github.com/qgis/QGIS/pull/31717) |
| GDAL-algoritmer i Bearbetning hanterar inte WFS-indatalager korrekt | [#29663](https://github.com/qgis/QGIS/issues/29663) | [PR #3173](https://github.com/qgis/QGIS/pull/31735) |  |
| Shapefiler i zip-filer kan inte användas i Bearbetning med externa datakällor (SAGA, GRASS …) | [#29001](https://github.com/qgis/QGIS/issues/29001) | [PR #3174](https://github.com/qgis/QGIS/pull/31744) | [PR #3178](https://github.com/qgis/QGIS/pull/31787) |
| Det går inte att växla alternativet Använd markerade objekt i Bearbetnings kombinationsruta för lager | [#30636](https://github.com/qgis/QGIS/issues/30636) | [PR #3173](https://github.com/qgis/QGIS/pull/31739) |  |
| Anslutning till PostGIS misslyckas i ”Lager – Lägg till PostGIS-lager” för databaser med ovanliga tabellnamn | [#27040](https://github.com/qgis/QGIS/issues/27040) | [PR #3176](https://github.com/qgis/QGIS/pull/31763) |  |
| GRASS v.build.polylines fungerar inte i QGIS 3.4.10 | [#31037](https://github.com/qgis/QGIS/issues/31037) |  |  |
| Bearbetningsalgoritmer skrivna med dekoratorn @alg får ingen kugghjulsikon | [#31252](https://github.com/qgis/QGIS/issues/31252) | [PR #3188](https://github.com/qgis/QGIS/pull/31887) |  |
| v.drape – ingen 2,5D-export med SpatiaLite-format | [#30066](https://github.com/qgis/QGIS/issues/30066) |  |  |
| Tjänstens webbadress kan inte innehålla egna frågeparametrar | [#26761](https://github.com/qgis/QGIS/issues/26761) |  |  |
| Bearbetning: Python-fel vid start | [#29535](https://github.com/qgis/QGIS/issues/29535) |  |  |
| När standardalternativet för tillfälliga utdata används för bearbetningsalgoritm Paketera lager skapas inget resultat | [#30535](https://github.com/qgis/QGIS/issues/30535) |  |  |
| [Georefererare] GDAL-skriptet anger inte målreferenssystemet | [#31353](https://github.com/qgis/QGIS/issues/31353) | [PR #3189](https://github.com/qgis/QGIS/pull/31898) |  |
| Bearbetning: ”Bygg virtuell vektor” misslyckas nu i vissa fall | [#29336](https://github.com/qgis/QGIS/issues/29336) | [PR #3190](https://github.com/qgis/QGIS/pull/31901) |  |
| Ej rapporterat fel med saknad import i dialogrutan för bearbetningsalgoritmer | Ej rapporterat | [PR #3190](https://github.com/qgis/QGIS/pull/31902) |  |
| DB Manager: Python-fel när du klickar på ”Redigera tabell” för ett PostGIS-raster | [#30214](https://github.com/qgis/QGIS/issues/30214) | [PR #3190](https://github.com/qgis/QGIS/pull/31904) |  |
| DB Manager: När en PostGIS-geometrikolumn byter namn förlorar den sin geometrityp och sitt SRS | [#27613](https://github.com/qgis/QGIS/issues/27613) | [PR #3192](https://github.com/qgis/QGIS/pull/31929) |  |
| Georefereraren visar felaktigt den senaste bilden när den öppnas igen | [#26700](https://github.com/qgis/QGIS/issues/26700) | [PR #3193](https://github.com/qgis/QGIS/pull/31932) |  |
| DB Manager: Dialogrutan Skapa lager bör stängas eller tömmas när det nya lagret har skapats | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #3195](https://github.com/qgis/QGIS/pull/31956) |  |
| [Spara vektor som …] Filändelsen byts inte ut när formatet ändras | [#26054](https://github.com/qgis/QGIS/issues/26054) | [PR #3196](https://github.com/qgis/QGIS/pull/31960) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av Alexander Bruy
### Funktion: Felrättningar av Peter Petrik
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| Reproducerbar krasch: Hämtning av QgsHighlight-instans lagrad som widgetegenskap | [#30766](https://github.com/qgis/QGIS/issues/30766) | [PR #3173](https://github.com/qgis/QGIS/pull/31733) | [PR #3197](https://github.com/qgis/QGIS/pull/31977) |
| Stilhanteringen för meshlager reagerar inte första gången färgrampen ändras | [#29188](https://github.com/qgis/QGIS/issues/29188) | [PR #3198](https://github.com/qgis/QGIS/pull/31981) |  |
| QGIS kraschar vid stängning i QSortFilterProxyModel | [#31721](https://github.com/qgis/QGIS/issues/31721) |  |  |
| QGIS låser sig | [#29742](https://github.com/qgis/QGIS/issues/29742) |  |  |
| Krasch vid försök att spara ett projekt | [#29896](https://github.com/qgis/QGIS/issues/29896) |  |  |
| Krasch vid avslut när avancerad digitalisering är aktiv | [#29143](https://github.com/qgis/QGIS/issues/29143) |  |  |
| Namnbyte på macOS-programmet orsakar autentiseringsfel | [#32163](https://github.com/qgis/QGIS/issues/32163) |  |  |
| QGIS kan inte öppnas efter uppdatering till macOS Catalina | [#32167](https://github.com/qgis/QGIS/issues/32167) |  |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| QGIS Master kraschar vid avslut i QgsCoordinateTransformPrivate::freeProj på Windows | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3176](https://github.com/qgis/QGIS/pull/31764) | [Incheckning 08bb3fe](https://github.com/qgis/QGIS/commit/08bb3fea3fc3f574755ecc0a7dc8381a9822e4cd) |
| QGIS Master kraschar vid avslut i QgsCoordinateTransformPrivate::freeProj på Windows | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3184](https://github.com/qgis/QGIS/pull/31848) | [PR #3185](https://github.com/qgis/QGIS/pull/31850) |
| WFS i QGIS tar bort viewparam-KVP från WFS-objektförfrågningar | [#31026](https://github.com/qgis/QGIS/issues/31026) | [PR #3176](https://github.com/qgis/QGIS/pull/31765) | [PR #3188](https://github.com/qgis/QGIS/pull/31883) |
| Krasch: Högerklicka på bilden → Exportera → Spara som → Spara rasterlager som | [#30937](https://github.com/qgis/QGIS/issues/30937) | [PR #3176](https://github.com/qgis/QGIS/pull/31766) | [PR #3178](https://github.com/qgis/QGIS/pull/31780) |
| Krasch när relationer identifieras för PostgreSQL-lager | [#31213](https://github.com/qgis/QGIS/issues/31213) | [PR #3176](https://github.com/qgis/QGIS/pull/31768) | [PR #3177](https://github.com/qgis/QGIS/pull/31779) |
| Export av raster som rådata till GeoPackage misslyckas utan felmeddelande | [#30644](https://github.com/qgis/QGIS/issues/30644) | [PR #3177](https://github.com/qgis/QGIS/pull/31771) | [PR #3178](https://github.com/qgis/QGIS/pull/31781) |
| QGIS kraschar när en GDAL-drivrutin som används i projektet avaktiveras | [#29212](https://github.com/qgis/QGIS/issues/29212) | [PR #3177](https://github.com/qgis/QGIS/pull/31772) | [PR #3180](https://github.com/qgis/QGIS/pull/31802) |
| Krasch vid export till GS7BG-format | [#31775](https://github.com/qgis/QGIS/issues/31775) | [PR #3178](https://github.com/qgis/QGIS/pull/31785) | [PR #3183](https://github.com/qgis/QGIS/pull/31836) |
| pgdump känns inte längre igen som format av GDAL/OGR-algoritmen för formatkonvertering | [#31421](https://github.com/qgis/QGIS/issues/31421) | [PR #3181](https://github.com/qgis/QGIS/pull/31811) | Inte värt besväret |
| PBF-filer läses inte in korrekt | [#31062](https://github.com/qgis/QGIS/issues/31062) | [PR #3181](https://github.com/qgis/QGIS/pull/31812) | [PR #31835](https://github.com/qgis/QGIS/pull/31835) |
| Fel vid import av täckning från GeoServer WFS-tjänst | [#29844](https://github.com/qgis/QGIS/issues/29844) | [PR #31813](https://github.com/qgis/QGIS/pull/31813) | [PR #31867](https://github.com/qgis/QGIS/pull/31867) |
| Antalet objekt från GeoJSON på nätet uppdateras inte vid omläsning | [#30518](https://github.com/qgis/QGIS/issues/30518) | [PR #31860](https://github.com/qgis/QGIS/pull/31860) | Inte värt besväret |
| Ändringar i GeoJSON-datakällor sparas inte längre | [#28580](https://github.com/qgis/QGIS/issues/28580) | GDAL <https://github.com/OSGeo/gdal/pull/1846> | Bakåtporterat till underhållsgrenarna för GDAL 3.0 och 2.4 |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Felrättningar av Sandro Santilli
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| När PostGIS-raster läggs till från DB Manager efterfrågas lösenord för varje lager | [#31162](https://github.com/qgis/QGIS/issues/31162) |  |  |
| [Bearbetning] segmentizebymaxdistance får QGIS att fastna i en oändlig CPU-loop | [#31832](https://github.com/qgis/QGIS/issues/31832) | [Incheckning 6942b4b9](https://github.com/qgis/QGIS/commit/6942b4b93d252bc3a031db08a34f378d8d3c726d) | [Incheckning 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) |
| Installationen kan inte hitta filen doc/api/html | [#31842](https://github.com/qgis/QGIS/issues/31842) | [Incheckning 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) | Ej tillämpligt |
| QGIS avslutades med signal 11 vid start | [#31350](https://github.com/qgis/QGIS/issues/31350) |  |  |
| Filer i kodförrådet ändras av `make check` | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #31980](https://github.com/qgis/QGIS/pull/31980) |  |
| CMake-fel i cmake/FindGEOS.cmake:162 | [#32170](https://github.com/qgis/QGIS/issues/32170) | [Incheckning bc9bb888](https://github.com/qgis/QGIS/commit/bc9bb8880a3db5a05c697f5d56708757a2ce999d) | [Incheckning 27f13936](https://github.com/qgis/QGIS/commit/27f13936afd970d766f398584a1ea509dc15b907) |
| OGR-datakällans committChanges rapporterar felaktigt att åtgärden lyckades | [#32144](https://github.com/qgis/QGIS/issues/32144) | [Incheckning f421dc4f](https://github.com/qgis/QGIS/commit/f421dc4f92cfc019eec9823556d3c8f3e9589d95) | [Incheckning 136cec24](https://github.com/qgis/QGIS/commit/136cec244111748627c59db151002fddfc5f1708) |
| TestSagaAlgorithms: rad 139, i check_algorithm: ”NoneType” saknar attributet ”checkParameterValues” | [#32143](https://github.com/qgis/QGIS/issues/32143) | [Incheckning 76b39de1](https://github.com/qgis/QGIS/commit/76b39de1b85375f48d7a5d35ebe39a52224d1809) | Ej tillämpligt |
| Inläsning av PostGIS-data går extremt långsamt | [#26186](https://github.com/qgis/QGIS/issues/26186) | [PR #31858](https://github.com/qgis/QGIS/pull/31858) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Sandro Santilli](http://strk.kbt.io/)
### Funktion: Felrättningar av Matthias Kuhn
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| Krasch när symbologifliken för ett ogiltigt lager öppnas | [#32041](https://github.com/qgis/QGIS/issues/32041) | [#32041](https://github.com/qgis/QGIS/issues/32041) | Ej tillämpligt |
| Granskningar av pull requester | Många :D |  |  |
| qgz-filer markeras som tillfälliga i Windows | [#32118](https://github.com/qgis/QGIS/issues/32118) |  |  |
| Tillåt val av geometrityp i snabbmenyn | [#32121](https://github.com/qgis/QGIS/issues/32121) | [PR #32125](https://github.com/qgis/QGIS/pull/32125) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Matthias Kuhn](https://www.opengis.ch/)
### Funktion: Felrättningar av Paul Blottiere
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| Rättar ogiltig schemaLocation i GetCapabilities-dokumentet | [#32085](https://github.com/qgis/QGIS/issues/32085) | [PR #32352](https://github.com/qgis/QGIS/pull/32352) |  |
| Ogiltigt WMS GetFeatureInfo-svar med json som info_format | [#32326](https://github.com/qgis/QGIS/issues/32326) | [PR #32386](https://github.com/qgis/QGIS/pull/32386)/files |  |
| QGIS Server SELECTION fungerar inte med Postgres-id:n av typen bigint eller text | [#29779](https://github.com/qgis/QGIS/issues/29779) |  |  |
| Regression för opacitet i WMS-anropet GetPrint | [#29317](https://github.com/qgis/QGIS/issues/29317) |  |  |
| Ej rapporterad regression: Ogiltig renderartyp efter inläsning av en QML-stilfil | Ej rapporterad regression | [PR #32388](https://github.com/qgis/QGIS/pull/32388) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av Paul Blottiere
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till ärende (om rapporterat) | URL till pull request eller incheckning | Bakåtportering till 3.4: pull request eller incheckning |
| --- | --- | --- | --- |
| Åtgärdar krasch när layouter tas bort från designfönstret | [#32465](https://github.com/qgis/QGIS/issues/32465) | [Incheckning e643e7f6](https://github.com/qgis/QGIS/commit/e643e7f6abe63aff123e07a0137afdda3987d4e6) | Ej tillämpligt |
| Åtgärdar konvertering till Python när modellen saknar indataparametrar | [Incheckning 6f1c42e7](https://github.com/qgis/QGIS/commit/6f1c42e7bc9fa6ddfae3bbc1304ebeb53fe6a014) | Ej tillämpligt |  |
| Åtgärdar maskering av specialtecken i strängar vid konvertering av modeller till Python-kod | [#32451](https://github.com/qgis/QGIS/issues/32451) | [Incheckning e3eb4f54](https://github.com/qgis/QGIS/commit/e3eb4f54abdd8c6d4f4de443e3517775e9e565e1) | Ej tillämpligt |
| Åtgärdar minnesläcka | [Incheckning 5be31915](https://github.com/qgis/QGIS/commit/5be319157f112a2fdbab7f03d0010d69f1e79157) | Ej tillämpligt |  |
| Åtgärdar potentiellt spill i rasterrenderaren | [Incheckning 1ba8db41](https://github.com/qgis/QGIS/commit/1ba8db41b67c7c481affd5271864cc2318ce06e4) | Ej tillämpligt |  |
| Återställer projektvariabler tidigt när projektet läses in | [#32382](https://github.com/qgis/QGIS/issues/32382) | [Incheckning d76835fe](https://github.com/qgis/QGIS/commit/d76835fec5a9217a5ea1996374d142f7319f8d08) | Ej tillämpligt |
| Förbättrar dokumentationen för Join by Nearest och skriver en varning i loggen | [#32317](https://github.com/qgis/QGIS/issues/32317) | [Incheckning 670c81f9](https://github.com/qgis/QGIS/commit/670c81f9212ada60f56c1c70ee9d37280052622c) | Ej tillämpligt |
| Fångar vissa undantag vid omprojektion under rasterrendering | [#32301](https://github.com/qgis/QGIS/issues/32301) | [Incheckning 1dfc0c1e](https://github.com/qgis/QGIS/commit/1dfc0c1e4eb8be26bb7214e3978aa6d80974c221) | Ej tillämpligt |
| [Etikettering] Åtgärdar trasiga inställningar för talformat och lägger till tester | [#32393](https://github.com/qgis/QGIS/issues/32393) | [Incheckning b58dd674](https://github.com/qgis/QGIS/commit/b58dd6745fabf8bccd6dbeb684b37393d5953cb7) | Ej tillämpligt |
| Åtgärdar ohanterat transformationsundantag vid bestämning av AFS-lagrets utbredning | Ej rapporterat | [Incheckning 857697dd](https://github.com/qgis/QGIS/commit/857697dd9919e80fc03e0c2059e56ce7311e9b49) | Ej tillämpligt |
| Åtgärdar Qt-varning vid konvertering av ett 2.18-projekt | Ej rapporterat | [Incheckning 12ad9fca](https://github.com/qgis/QGIS/commit/12ad9fca1ed5027129161ee5b5c764b8374d0b51) | Ej tillämpligt |
| Lägger till alternativet att inte vidta någon åtgärd (”Lämna som okänt CRS”) när ett lager utan CRS läses in | #19762, #27634, #24815 (och troligen fler) | [Incheckning ffe66bff](https://github.com/qgis/QGIS/commit/ffe66bff82be16dd90cd95f13331e5be7ca2c628) | Ej tillämpligt |
| Tvinga inte fram WGS84 som reserv för lager med okänt CRS | Ej rapporterat | [Incheckning 93741566](https://github.com/qgis/QGIS/commit/937415663f609fa7e41056aeb1176a0a145accc1) | Ej tillämpligt |
| Åtgärdar att minneslager inte kan använda CRS-koder som inte ingår i EPSG | Ej rapporterat, men troligen orsaken till många fel | [Incheckning 2dad68f7](https://github.com/qgis/QGIS/commit/2dad68f76396a419b25fa8dad2b7b16552086740) | Ej tillämpligt |
| Åtgärdar krasch efter borttagning av rapportavsnitt | [#31302](https://github.com/qgis/QGIS/issues/31302) | [Incheckning 3356460c](https://github.com/qgis/QGIS/commit/3356460ce70af15105880d135271595dccfc397c) | [Incheckning d3230ac0](https://github.com/qgis/QGIS/commit/d3230ac0c545604a97fa3028ca3e846bff65004c) |
| Säkerställ att polygonringar som skapas för rendering alltid är slutna | Ej rapporterat | [Incheckning a69e38d9](https://github.com/qgis/QGIS/commit/a69e38d9c358faea5ae4a8628add1e6721cc23e8) | Ej tillämpligt |
| Undvik krasch i QgsTessellator när en tom polygon läggs till | Ej rapporterat | [Incheckning 761b2e77](https://github.com/qgis/QGIS/commit/761b2e778594f4051a72d02b898354f501e336fe) | Ej tillämpligt |
| Åtgärdar krasch i topologikontrollens insticksmodul efter avbruten kontroll | Ej rapporterat | [Incheckning 606bcd35](https://github.com/qgis/QGIS/commit/606bcd35143d09cca5b1ec45bdb5b13236e4376b) | Ej tillämpligt |
| Åtgärdar topologikontrollens kontroll av flerdelade objekt | [#28361](https://github.com/qgis/QGIS/issues/28361) | [Incheckning 5101386b](https://github.com/qgis/QGIS/commit/5101386b37fb4d180d32d31663404e3bcc647cec) | Ej tillämpligt |
| Åtgärdar krasch vid avslut när topologikontrollens dockningspanel är öppen med synliga resultat | Ej rapporterat | [Incheckning 64375ad4](https://github.com/qgis/QGIS/commit/64375ad4d28597eb97808f64e1481915df7a676c) | Ej tillämpligt |
| Läs inte in utskriftslayouter när projektobjekt öppnas i webbläsaren | via e-post | [Incheckning 9f1ce084](https://github.com/qgis/QGIS/commit/9f1ce08418db9545ed18d6711c472833f9889e1d) | Ej tillämpligt |
| Lägger till en flagga i QgsProject för att undvika inläsning av utskriftslayouter och krascher när projekt läses in i en bakgrundstråd | via e-post | [Incheckning d0ed3746](https://github.com/qgis/QGIS/commit/d0ed3746629ae9c9349fe2e9c75550679120026d) | Ej tillämpligt |
| Försök inte läsa in HTML-innehåll när en layout skapas i en bakgrundstråd | via e-post | [Incheckning 53252496](https://github.com/qgis/QGIS/commit/532524961c0880b33e1d7ed4a3ce0805d7f0bc71) | [Incheckning 5fcab0e7](https://github.com/qgis/QGIS/commit/5fcab0e713a1e9ffde8b049f620d4a5cd6a81ff3) |
| Kraftigt förbättrad hastighet för QgsTessellator | [Incheckning 577e1e96](https://github.com/qgis/QGIS/commit/577e1e962d4004f9cd11a169860e0b099216c963) | Ej tillämpligt |  |
| [Bearbetning] Säkerställer att alla objekt som modellen använder importeras korrekt | [#32004](https://github.com/qgis/QGIS/issues/32004) | [Incheckning e5e3fe47](https://github.com/qgis/QGIS/commit/e5e3fe473e8e6764f528b4a40095a7a047e9c357) | Ej tillämpligt |
| [Bearbetning] Undviker förvirrande användning av uttrycksparametertypen i algoritmen Random Points in Polygon | [#27640](https://github.com/qgis/QGIS/issues/27640) | [Incheckning 196e15a0](https://github.com/qgis/QGIS/commit/196e15a0ff974622bfa1e7dfdeb9fe8567a7f3b7) | Ej tillämpligt |
| [Layouter] Uppdaterar kartinställningarnas variabler i gränssnittet när kartans utbredning eller rotation ändras | [#24136](https://github.com/qgis/QGIS/issues/24136) | [Incheckning 86c83537](https://github.com/qgis/QGIS/commit/86c83537f9b03816ba5b8f90c8cf8a2820077441) | Ej tillämpligt |
| [Layouter] Åtgärdar att layoutvariabler som anges programmatiskt inte visas i gränssnittet | [#28837](https://github.com/qgis/QGIS/issues/28837) | [Incheckning 1afdd935](https://github.com/qgis/QGIS/commit/1afdd935cf84cbd702093935a676672d1e349da1) | Ej tillämpligt |
| [Layouter] Säkerställer att variabelpanelerna uppdateras när layout- eller atlasegenskaper ändras | [#26402](https://github.com/qgis/QGIS/issues/26402) | [Incheckning 2b31e03a](https://github.com/qgis/QGIS/commit/2b31e03ad0659500a733d71c10c54e17e6817c10) | Ej tillämpligt |
| [Layouter] Flyttar inställningen för sidbakgrund till ett alternativ per sida | [#25695](https://github.com/qgis/QGIS/issues/25695) | [Incheckning 45e847ef](https://github.com/qgis/QGIS/commit/45e847ef69b56b4c12774363e20a7a05f49e8618) | Ej tillämpligt |
| Optimerar QgsContrastEnhancementFunction | [Incheckning f5c21a0f](https://github.com/qgis/QGIS/commit/f5c21a0fbd72fe840900e0ad35c4af285fbd8a79) | Ej tillämpligt |  |
| [Layouter] Förhindrar att den sista sidan i en layout tas bort | via e-post | [Incheckning e6ecfdd3](https://github.com/qgis/QGIS/commit/e6ecfdd39bc2ae842c437700508899a9e1aa9dcd) | [Incheckning b65f23f8](https://github.com/qgis/QGIS/commit/b65f23f86b4630b4b5157400a713c36081bd56b9) |
| [Layouter] Åtgärdar krasch vid export av en layout utan sidor | via e-post | [Incheckning b784d698](https://github.com/qgis/QGIS/commit/b784d6982826039bd9fa35b7ecd1a362e29c0b04) | [Incheckning f8355cbb](https://github.com/qgis/QGIS/commit/f8355cbbbe4bdbbae9c3f1b135ed59bbc51226a2) |
| Åtgärdar problem med hög bildpunktstäthet i panelen för villkorsstyrd formatering | [Incheckning 1f033fe8](https://github.com/qgis/QGIS/commit/1f033fe83d63a2edb6ddc2b6d90169e3b814764e) | Ej tillämpligt |  |
| Åtgärdar att teckensnittsinställningen försvinner när villkorsstyrt format redigeras | [Incheckning 72efc1ed](https://github.com/qgis/QGIS/commit/72efc1edde693800b6604e8ec3afcc892ea5239e) | Ej tillämpligt |  |
| Undviker spill i QgsImageOperation | [Incheckning aefbf662](https://github.com/qgis/QGIS/commit/aefbf6627256637cf455b2df409b3a4bf8171b33) | [Incheckning 9f4d3a87](https://github.com/qgis/QGIS/commit/9f4d3a8745b2d89faeb6a9272369eaa772e3638c) |  |
| [Bearbetning] Utökar API:et för att hämta ett lager i ett kompatibelt format | via felrapporteringssystemet för en insticksmodul från tredje part | [Incheckning 651c5071](https://github.com/qgis/QGIS/commit/651c5071806d6f4f4dafc800e6b0d67f043a9ef0) | Ej tillämpligt |
| Åtgärdar att villkorsstyrda stilar i objektlistan inte uppdateras när lagrets villkorsstyrda stilar ändras | [Incheckning bccd5a46](https://github.com/qgis/QGIS/commit/bccd5a46106d7c5a63b3bd8c64ad1491a60205af) | Ej tillämpligt |  |
| Åtgärdar felaktig visning av villkorsstyrda stilar i objektlistan | [Incheckning 5f7264d4](https://github.com/qgis/QGIS/commit/5f7264d4d18d6894c4d33017439dc517a932fd75) | Ej tillämpligt |  |
| Åtgärdar att fel villkorsstyrd stil tillämpas på rader i vissa fall | [Incheckning c15c7271](https://github.com/qgis/QGIS/commit/c15c72718909f4bce2d172b819c74ec7d8d4d9b3) | Ej tillämpligt |  |
| Använder ogiltiga färger i stället för genomskinliga för färger som inte har angetts i villkorsstyrda format och rättar färgerna på villkorsstyrda rader | [Incheckning bc82cffd](https://github.com/qgis/QGIS/commit/bc82cffd85342d92435600547c220eb1eaf90257) | Ej tillämpligt |  |
| [Etikettering] När ett extremt stort antal objekt i ett enda lager ska etiketteras, begränsa ytterligare det maximala antalet |  |  |  |
| etikettkandidater som skapas för objekten i lagret | [Incheckning 61bfced6](https://github.com/qgis/QGIS/commit/61bfced6a7ae109bc97a0924eae108c0e51916d5) | Ej tillämpligt |  |
| [Layouter] Åtgärdar felaktig justering av objekt när verktygen för justering eller fördelning används med andra referenspunkter än övre vänstra hörnet | [#31900](https://github.com/qgis/QGIS/issues/31900) | [Incheckning b4550dc4](https://github.com/qgis/QGIS/commit/b4550dc4c06eec23ace4cbc5c6f1f8b23c8ee14f) | Ej tillämpligt |
| [Bearbetning] Respekterar användarens standardformat för vektorutdata i algoritmen för vektoruppdelning | [Incheckning 90bac82f](https://github.com/qgis/QGIS/commit/90bac82f124ccb53e43bb99f5d483105bea1c967) | Ej tillämpligt |  |
| Åtgärdar att gränssnittet inte uppdateras när layoutatlasen ställs in på standarduttrycket för filnamn | [#20786](https://github.com/qgis/QGIS/issues/20786) | [Incheckning a4da849e](https://github.com/qgis/QGIS/commit/a4da849e9d190ece1b748303cc8f68333f1e0e78) | Ej tillämpligt |
| [Rapporter] Tar bort en överflödig uppsättning exportåtgärder | [#26384](https://github.com/qgis/QGIS/issues/26384) | [Incheckning d6b41813](https://github.com/qgis/QGIS/commit/d6b4181349a274e8d34196a340f4b806403af06b) | Ej tillämpligt |
| [Rapporter] Åtgärdar krasch när utskriftsknappen klickas innan ett rapportavsnitt har öppnats | Ej rapporterat | [Incheckning c93fd0a4](https://github.com/qgis/QGIS/commit/c93fd0a4350ea14db9728ad17ada06e70eb9ffd6) | Ej tillämpligt |
| Minskar minsta bredden på rapporthanterarens dockningspanel | [#25916](https://github.com/qgis/QGIS/issues/25916) | [Incheckning 7c490848](https://github.com/qgis/QGIS/commit/7c4908481269f38e1b96c730542d5299903963fb) | Ej tillämpligt |
| [Layouter] Lägger till en kombinationsruta för val av sidnummer överst i linjalhanterarens dockningspanel | [#25700](https://github.com/qgis/QGIS/issues/25700) | [Incheckning 2f22aeaf](https://github.com/qgis/QGIS/commit/2f22aeaf276785867ed850f54c691a0a5b7c0aeb) | Ej tillämpligt |
| Visar färgknappsstilarna ”Välj färg” och ”Välj färg” samt symbolknappens meny | [#25696](https://github.com/qgis/QGIS/issues/25696) | [Incheckning 39cfd0f9](https://github.com/qgis/QGIS/commit/39cfd0f935bb8c6669237bc7abe6ca89c6a82a32) | Ej tillämpligt |
| Åtgärdar osynkroniserad layoututbredning efter att en sida tagits bort | [#26665](https://github.com/qgis/QGIS/issues/26665) | [Incheckning d498eed0](https://github.com/qgis/QGIS/commit/d498eed0a5caf01b914a2c25f0c1d255d955b4a9) | Ej tillämpligt |
| [Layouter] Åtgärdar märkligt markeringsbeteende när tangentmodifierare trycks ned när en rektangulär markering avslutas | [Incheckning 37b5af54](https://github.com/qgis/QGIS/commit/37b5af54d9423563d17422f5b90d6a7dbdfe0299) | Ej tillämpligt |  |
| Åtgärdar interaktion med gruppmedlemmar i objektpanelen | [#26674](https://github.com/qgis/QGIS/issues/26674) | [Incheckning 5154240f](https://github.com/qgis/QGIS/commit/5154240fa94401952329138300dd2035e5519d5e) | Ej tillämpligt |
| [Layout] Åtgärdar ogiltig SVG-export när metadata inkluderas | [#28130](https://github.com/qgis/QGIS/issues/28130) | [Incheckning cc94aebc](https://github.com/qgis/QGIS/commit/cc94aebc6fa2e53adc99902b7f7ac4f87e0361db) | Ej tillämpligt |
| [Teckenförklaringar] Åtgärdar saknade symboler för inverterade polygonlager vid filtrering efter kartinnehåll | [#22718](https://github.com/qgis/QGIS/issues/22718) | [Incheckning abc9f47c](https://github.com/qgis/QGIS/commit/abc9f47ca471540c9b0f9dd6159d3ac7f9791a3c) | Ej tillämpligt |
| Använder något större teckensnitt i CRS-detaljer i Windows | [#31297](https://github.com/qgis/QGIS/issues/31297) | [Incheckning 757017c2](https://github.com/qgis/QGIS/commit/757017c2c29a0ea4b72527e4cd98e700c720022c) | Ej tillämpligt |
| [Bearbetning] Lägger till en varning när en GeoPackage utan lager paketeras | [#31888](https://github.com/qgis/QGIS/issues/31888) | [Incheckning f11e6603](https://github.com/qgis/QGIS/commit/f11e6603957f69a34ad7aa9893aa144cc5020ca4) | Ej tillämpligt |
| [Layouter] Åtgärdar krasch när en layout med dynamisk bild i en HTML-etikett öppnas | [#28996](https://github.com/qgis/QGIS/issues/28996) | [Incheckning 5db6165f](https://github.com/qgis/QGIS/commit/5db6165fb597c2db278e678953578992789fa38b) | [Incheckning e29865cd](https://github.com/qgis/QGIS/commit/e29865cd485c3576db27aab4cad86614f3eff2f3) |
| Visar inställningar för rapportobjekt när en attributtabell används i en atlas | [#28441](https://github.com/qgis/QGIS/issues/28441) | [Incheckning 9fd17c8f](https://github.com/qgis/QGIS/commit/9fd17c8f3cce8fb5864db137da71c3cb61b44510) | Ej tillämpligt |
| [Layouter] Åtgärdar att attributtabellen ignorerar cellmarginaler för över- och underkantjusterad text | [#31259](https://github.com/qgis/QGIS/issues/31259) | [Incheckning 7b356fe4](https://github.com/qgis/QGIS/commit/7b356fe4cde1b030ddfb589a22cb59229311074e) | Ej tillämpligt |
| Åtgärdar avklippta symbolkanter i teckenförklaringen när lagret har inställd opacitet | [Incheckning 30e14938](https://github.com/qgis/QGIS/commit/30e149387bcccbd14f057a16cb27729c57c9a210) | Ej tillämpligt |  |
| Åtgärdar att tillägg och flyttning av teckenförklaringen går mycket långsamt i stora projekt | [#29058](https://github.com/qgis/QGIS/issues/29058) | [Incheckning 758ac909](https://github.com/qgis/QGIS/commit/758ac9092f9fac3f7533766f329f17832b2dcd35) | Ej tillämpligt |
| [Rapporter] Åtgärdar att läget för fördefinierad skala är oförenligt med rapportutdata | [#29196](https://github.com/qgis/QGIS/issues/29196) | [Incheckning fcd21e48](https://github.com/qgis/QGIS/commit/fcd21e485068d8082bdef0a5a7393b57fe5bf3c1) | Ej tillämpligt |
| Säkerställer att utvärderingen av atlasuttryck har tillgång till täckningslagrets kontext | [#31807](https://github.com/qgis/QGIS/issues/31807) | [Incheckning 3de05939](https://github.com/qgis/QGIS/commit/3de059395706a225ca137b3d4a7a34b27d3cc9ae) | Ej tillämpligt |
| Ändring av sidstorlek efter innehåll ska inte skapa tom sidstorlek när inga objekt finns | [#29034](https://github.com/qgis/QGIS/issues/29034) | [Incheckning 421e68cf](https://github.com/qgis/QGIS/commit/421e68cf5ae5637001765842e257caf6becdb876) | Ej tillämpligt |
| Åtgärdar att kartrotationen inte återställs omedelbart i rapporter | [#31217](https://github.com/qgis/QGIS/issues/31217) | [Incheckning f5afebe5](https://github.com/qgis/QGIS/commit/f5afebe5dd0228ceb612a9823a80c77ccd51a1e6) | Ej tillämpligt |
| Returnera inte nan-värden när en assistent används med minvärde == maxvärde | [#31242](https://github.com/qgis/QGIS/issues/31242) | [Incheckning 97923751](https://github.com/qgis/QGIS/commit/979237515ce2921b9552a99eda071e9e9a14297a) | Ej tillämpligt |
| Layouter: Rätta att etikettelement inte uppdateras när deras opacitet är mindre än 100 procent | [#29079](https://github.com/qgis/QGIS/issues/29079) | [Incheckning f9a47738](https://github.com/qgis/QGIS/commit/f9a47738aaaec7504f912b2442195662a216b9e3) | Ej tillämpligt |
| Åtgärdar att statusindikatorn för projektinläsning kan fastna efter inläsningen | Ej rapporterat | [Incheckning 40d95b69](https://github.com/qgis/QGIS/commit/40d95b69d91ade71473f5ea0182040d8398cc668) | Ej tillämpligt |
| Åtgärdar skadade uttryck i filterindikatorns verktygstips | [Incheckning 393e623b](https://github.com/qgis/QGIS/commit/393e623ba7d278eabc4f09aeaabb92f56fa269c9) | [Incheckning 8e0e368f](https://github.com/qgis/QGIS/commit/8e0e368f255ba10c530afd445ecd1ab53bf266bb) |  |
| Åtgärdar att GPS-panelen inte kan användas för att rita objekt i flerdelade polygoner eller linjer | [#29144](https://github.com/qgis/QGIS/issues/29144) | [Incheckning dc2b209d](https://github.com/qgis/QGIS/commit/dc2b209da3609a47b1457c0cb12417afbcb36344) | Ej tillämpligt |
| Åtgärdar att inställningar för etikettbakgrund försvinner när projekt återställs. | [#31427](https://github.com/qgis/QGIS/issues/31427) | [Incheckning aa4a8da3](https://github.com/qgis/QGIS/commit/aa4a8da3a713b6961fccce019c5e9b5778f68b23) | Ej tillämpligt |
| Åtgärdar krasch i punktförskjutningsrenderaren | [Incheckning 7043933f](https://github.com/qgis/QGIS/commit/7043933ff2bed42df5ae3439867330e39fe60f53) | Ej tillämpligt |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
