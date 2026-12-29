---
HasBanner: false
draft: false
releaseDate: '2022-02-18'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.24
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.24{#changelog324 }
![bild1](images/projects/dce49bc182a307d8b4d60cfa0ba8caede109cf69.png)

Utgivningsdatum: 2022-02-18

Till minne av Håvard Tveite: Utgåvan har fått namnet ”Tisler” efter en liten norsk ö som Håvard, som gick bort i maj 2021, gärna besökte. Han var en mycket aktiv medlem i QGIS-gemenskapen. Bland annat bidrog han värdefullt till dokumentationen, utvecklade många insticksmoduler och tog hand om QGIS Resources Sharing Repository. Kartan på startbilden för QGIS 3.24 är en orienteringskarta som Håvard skapade. Han tyckte om att tillbringa en del av året med att rita kartor på Tisler.

Vi vill också rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete (eller finansierar andras insatser) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://www.qgis.org/) och hjälpa till!

En snabb översikt över alla nya funktioner finns i videon på <https://youtu.be/gVgR4Oxqtkk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/gVgR4Oxqtkk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS får stöd av givare och stödmedlemmar. På vår [givarlista](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors) finns en aktuell förteckning över dem som har bidragit ekonomiskt till projektet med stora och små belopp. Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om [stödmedlemskap](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Stödet till QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda det. Vi vill tvärtom att människor överallt ska kunna använda det oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Användargränssnitt
### Funktion: Hämta kartutbredningar direkt från layoutkartor och bokmärken
Det sparar tid! Widgeten för utbredning i QGIS kan nu hämta och matcha kartors utbredning direkt från bokmärken och layouter i projektet.

![bild3](images/entries/2dc42086879501e4645c8f6b7bbaba0f90fa4164.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Enklare skapande av anpassade koordinatreferenssystem
När du väljer koordinatreferenssystem har ett nytt alternativ lagts till som låter dig ange en egen definition direkt från PROJ- eller WKT-strängar. Du behöver då inte först lägga till systemet i projektionsdatabasen.

Det är enklare när du bara behöver definiera en projektion för ett enstaka ändamål, till exempel en översiktskarta med en projektion för en viss latitud och longitud.

![bild4](images/entries/c0053c5fd55a77bc13f8e92bbf9d27ecd57535e4.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Symbolik
### Funktion: Markör- och strecklinjer kan förskjutas längs linjen med en procentandel av dess längd (även negativt!)
Du kan nu ange *förskjutning längs linjen* i procent för både markör- och strecklinjesymbollager. Förskjutningen räknas som en andel av linjens totala längd.

När inställningen *förskjutning längs linjen* för ett markör- eller strecklinjesymbollager är längre än en **sluten** ring fortsätter QGIS nu förskjutningen runt ringen. En förskjutning på 150 % behandlas exempelvis som 50 % av den slutna ringens längd.

Slutligen går det att ange en negativ *förskjutning längs linjen* för en sluten ring. Negativa avstånd beräknas bakåt längs ringen.

![bild5](images/entries/78402d91402744c434c0501a4fa078b686f31251.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Styr om placering vid första och sista hörnet gäller varje del av flerdelade geometrier
Det nya symbologialternativet för markör- och strecklinjesymboler styr om placeringen vid första och sista brytpunkten ska gälla varje del av en flerdelad linje eller polygon för sig, eller bara den allra första och sista brytpunkten i hela geometrin.

![bild6](images/entries/49ea4f5c6e67426b41fefcdcb38cb3625e03bd34.gif)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Placeringen ”På hörn” för markör- och strecklinjer ersätts av ”På inre hörn”
Det nya läget *På inre hörn* placerar symboler på alla inre hörn, alltså alla utom det första och sista.

Tidigare placerade läget ”Brytpunkt” symboler på både första och sista brytpunkten samt på alla inre brytpunkter. Det var därför i princip omöjligt att använda en **annan** markör på första eller sista brytpunkten. Med *På inre brytpunkter* är det nu enkelt!

(Ändringen passar bra ihop med att placeringsalternativen nu är kryssrutor. För att visa en markör på alla brytpunkter markerar du första, sista och inre brytpunkter.)

![bild7](images/entries/4eaf67cc6d084f5f22f2dea6bdac9b62ab0ae25a.webp)

Funktionen finansierades av North Road med tack till SLYR

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Placeringsalternativen i markör- och strecklinjesymbollager är nu kryssrutor i stället för ömsesidigt uteslutande knappar
Förbättringen gör det betydligt enklare att skapa markör- eller strecklinjer med symboler på både den första **och** sista brytpunkten, bland andra användbara kombinationer!

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Styr färgmodellen vid interpolering av toningsramper
När en färgramp återges kan vissa färgkombinationer ge dunkelt grå mellantoner om röd, grön och blå kanal interpoleras var för sig. Ett alternativ är att interpolera färger via nyans, mättnad och ljushet eller värde. Då kan dessa urvattnade mellantoner undvikas och toningarna bli mer tilltalande.

Färgspecifikationen kan nu anges för varje stopp i en färgtoning med flera stopp, så att användarna styr interpoleringsmetoden. Det finns också ett alternativ för att styra riktningen för nyanskomponenten vid HSL/HSV-interpolering, vilket i vissa fall undviker oönskad interpolering genom hela regnbågens färgspektrum!

Den här [videon](https://user-images.githubusercontent.com/1829991/140872101-b6d7dd66-3595-4584-8e1a-0a384f5ec82d.mp4) visar skillnaden i en färgramps mellantoner. RGB-interpoleringen ger dunkla färger medan HSL/HSV-interpoleringen förblir klar och färgstark.

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Storleksändringsbara miniatyrer i stilhanteraren
Ett nytt skjutreglage styr storleken på miniatyrbilderna i stilhanteraren. Ibland är de för små för att symbolerna ska återges tydligt!

![bild8](images/entries/48ee80e3b2307562c724664ce3d59fa8ac7cf477.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Symboler med linjetoning
En ny symbolskiktstyp, ”Lineburst”, återger en färgtoning längs linjens **bredd**. Återgivaren Interpolerad linje tonar i stället längs linjens **längd**. Det fungerar precis som fyllningstypen Shapeburst, fast för linjer!

![bild9](images/entries/e205aa8113a089b9911726a45b0c198e79af0b6b.webp)

Funktionen finansierades av [North Road med stöd från SLYR!](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Symboler med rasterlinjer
Den nya linjesymboltypen låter dig återge en rasterbild längs formen på ett linjeobjekt. Den ger nya möjligheter att symbolisera data i QGIS och är särskilt användbar för kartor med handritad eller målad stil.

Följande alternativ kan styras:
- bildens sökväg (även datadefinierad sökväg)
- linjebredd
- opacitet
- stilar för linjeskarvar och linjeändar

![bild10](images/entries/fa66229ff4db5e654b673579cde7d58dff4cc85d.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Välj klippningsbeteende för linjemönsterfyllningar
Du kan nu styra hur linjer i en linjemönsterfyllning klipps mot polygonformer. Följande alternativ finns:
- **Beskär endast vid återgivning**: Linjer skapas över objektets hela *begränsningsruta* och beskärs när de ritas. Linjernas ändpunkter syns inte, precis som i äldre QGIS-versioner.
- **Beskär linjer före återgivning**: Linjer beskärs till polygonens *exakta form* före återgivningen. Linjernas ändpunkter, inklusive linjeavslutningar och markörsymboler vid början och slutet, syns och kan ibland sträcka sig utanför polygonen beroende på linjesymbolens inställningar.
- **Ingen klippning**: Ingen klippning görs och linjerna täcker objektets hela begränsningsruta

![bild11](images/entries/d6195c4a0b58fd7a1f076e7d74dc82d85f453fcc.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Förbättrad rendering av linjemönsterfyllningar
Vid export till ett vektorformat, till exempel PDF eller SVG, eller när en delsymbol för linjer har dynamiska (datadefinierade) egenskaper, återges fyllningen nu automatiskt linje för linje. Tidigare användes alltid ett kaklat mönster som ofta gav oönskade artefakter och synliga skarvar.

Några av de många fördelarna är:
- Mindre PDF- och SVG-filer – linjemönsterfyllningarna lagras inte som rasterbilder i utdata, så den totala filstorleken blir ofta mycket mindre
- Exporterade PDF- och SVG-filer är enklare att ändra i externa program som Inkscape eller Adobe Illustrator, eftersom varje linje i mönstret kan ändras separat.
- Bättre PDF- och SVG-kvalitet eftersom fyllningen är oberoende av DPI och ser skarp ut oavsett zoomnivå
- Inga synliga artefakter vid vissa vinklar, avstånd eller linjesymbolstilar

Det öppnar också för nya symbolstilar, till exempel:
- linjemönster där enskilda linjer ändrar färg, bredd eller streckning
- linjemönster med markörlinjesymboler vid mittpunkten med mera
- geometrigeneratoreffekter per linje, till exempel vågiga linjemönster och handritade linjestilar

![bild12](images/entries/ddab2e2d054c9535c86e7a94c2045e9ffa2b0b48.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Rotationsvinkel för punktmönsterfyllningar
Du kan nu ange en valfri rotationsvinkel för punktmönsterfyllningar så att hela punktmönstret vinklas. Det är särskilt användbart när flera punktmönsterfyllningar läggs ovanpå varandra!

![bild13](images/entries/f43cb7d8a69d6765a0873888cbe6cc7f17bb8c51.gif)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Slumpmässiga punktförskjutningar för punktmönsterfyllningar
Den valfria inställningen låter varje punkt i en punktmönsterfyllning förskjutas slumpmässigt högst det angivna avståndet i x- eller y-led. Maximal förskjutning kan anges i millimeter, punkter, kartenheter eller procent av mönstrets bredd eller höjd.

Du kan ange ett valfritt slumptalsfrö för att undvika att symbolmönstren ”hoppar” mellan kartuppdateringar. Datadefinierade åsidosättningar stöds också.

Till skillnad från den befintliga symboltypen *slumpmässig markörfyllning* tillåter slumpmässig förskjutning i ett punktmönster en nästan ”regelbunden” placering av markörer. Punkterna är bundna till ett rutnät, vilket ger delvis slumpmässiga fyllningar utan tomma områden eller överlappande markörer. En slumpmässig markörfyllning placerar däremot alltid punkterna helt slumpmässigt och kan ge synliga kluster eller oönskade tomma områden.

![bild14](images/entries/1ccd4651fd333335c687c1195322df4b49f59b6f.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Referensläge för koordinater i linje- och punktmönsterfyllningar
Symbolskikt för linje- och punktmönster har ett nytt inställningsalternativ för koordinatreferens som justerar mönstrens förankring. Det gör att mönstren kan linjera snyggt över intilliggande eller överlappande objekt.

![relief](https://changelog.qgis.orgimages/entries/e36d0e51676a76cf1655adc1453fd2a2e8a449b6.gif)

![bild16](images/entries/afd8b9d9b32f494472a3787323764d9266f6f6ff.gif)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Styr beskärningen av markörer i punktmönsterfyllningar
Det nya alternativet styr hur markörer beskärs i en punktmönsterfyllning. Följande alternativ finns:
- **Klipp till form**: Markörer klipps vid formens gräns, så att ”avklippta” markörer kan synas (som i tidigare QGIS-versioner)
- **Markörens tyngdpunkt inom formen**: Markörer ritas bara om deras tyngdpunkt ligger inom formen och klipps **inte** vid gränsen
- **Markör helt inom formen**: Markörer ritas bara om de ryms helt inom formen
- **Ingen klippning**: Hela markörsymboler ritas om **någon** del av markören ligger inom formen

![bild17](images/entries/4fcff106088f49e8828b8dfcbaa0867c7735aa71.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Uttrycksfunktioner för att skapa triangulära, fyrkantiga och böjda vågor
Vi har lagt till uttrycksfunktioner som skapar vågiga linjer längs geometriers gränser. Flera vågformer finns, bland annat:
- Våg (sinusliknande)
- Triangulär
- Fyrkantig

Det finns också uttrycksfunktioner för att skapa regelbundna eller slumpmässiga vågor.

Tillsammans med geometrigeneratorer kan uttrycken användas för avancerade kartografiska effekter!

![bild18](images/entries/fc0f7dd38a16926620e0d1d62cce022b9d2618e5.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Etikettering
### Funktion: Procentenheter för textbuffertens storlek, skuggförskjutning och oskärperadie
Storleken på textbufferten, skuggans förskjutning och skuggans oskärperadie kan nu anges som procent av teckenstorleken. Då kan delarna skalas tillsammans med textstorleken, i stället för att fasta buffert- och skuggstorlekar måste justeras var för sig när textstorleken ändras.

![bild19](images/entries/4e05a38133304694f05b0c70e73750436581f3ef.gif)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Datadefinierade etikettpositioner med punktgeometrier
Du kan nu koppla datadefinierad etikettplacering till ett fält eller uttryck med punktgeometri. Tidigare kunde placeringen bara anges med två separata numeriska x- och y-fält.

Ändringen gör att verktyget *Flytta etikett* även kan flytta en etikett som är kopplad till ett punktgeometrifält. Den nya positionen lagras då som en punktgeometri i attributet.

![bild20](images/entries/0d4347d53e5b2383aab0b5207dcc9dd6317faf3f.webp)

Funktionen finansierades av den schweiziska QGIS-användargruppen

Funktionen utvecklades av [Damiano Lombardi](http://OPENGIS.ch)
### Funktion: Sträckt text för etiketter och textformat
Text kan nu sträckas ut eller komprimeras horisontellt med en procentfaktor. Det är ofta användbart för att få plats med lite mer text i etiketter. Använd det sparsamt, eftersom kraftig utdragning kan ge fula resultat!

**Obs!** Förbättringen kräver Qt 6.3 eller senare eller KDE:s 5.15-gren. I andra byggen är sträckningsalternativen dolda och kan inte anges.

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Rendering
### Funktion: Återge lager som grupper
Denna kartografiska förbättring öppnar nya möjligheter för symbolisering och kartvisualisering i QGIS!

Tidigare kunde QGIS gruppera lager i lagerträdet för att strukturera projekt, men grupperna påverkade inte hur de ingående lagren återgavs. I QGIS 3.24 har vi infört alternativet *Återge som grupp*, som gör att alla ingående lager återges som ett enda sammanfogat objekt när kartan ritas.

Alternativet finns i lagerstilpanelen när en lagergrupp är vald. Panelen låter dig också styra hela gruppens utseende med alternativ för opacitet, blandningsläge och lagereffekter!

När ett lager ingår i en grupp med det nya alternativet *Återge som grupp* aktiverat blir dessutom nya blandningslägen tillgängliga för beskärning vid återgivningen. De kan exempelvis användas för att beskära innehållet i ett lager med innehållet i ett annat, maskerande lager!

![bild21](images/entries/aa14990a802d70d0302c5441ea955248bc1dd40d.webp)

Funktionen finansierades av Andrew Fletcher.

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Stöd för linjemönster vid konvertering av Mapbox GL-stilar för vektorrutlager
Med det nya rasterlinjesymbollagret kan QGIS 3.24 nu återge Mapbox GL-linjemönster korrekt för nyligen tillagda vektorrutlager.

![bild22](images/entries/8a1550b27e8d8252b4b79267b0cef1c72ff10659.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Stöd för bakgrundsstilar i vektorrutlager med Mapbox GL-stilar
Vi återger nu fördefinierade bakgrundsstilar i vektorrutlager med Mapbox GL-stil korrekt. Det förbättrar utseendet på vektorrutlager med mörka stilar avsevärt!

![bild23](images/entries/38d362b08812fcb3d9129f2f8881d3bf02e77703.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## 3D-funktioner
### Funktion: Ta hänsyn till Z-ordning vid återgivning av punktmoln i 2D
Ett nytt alternativ återger punktmoln enligt deras Z-ordning i 2D-kartvyer. När ordningen *nedifrån och upp* är aktiverad täcker punkter med större Z-värden de lägre punkterna, vilket ger utseendet av ett riktigt ortofoto. Det finns också en omvänd sortering (*uppifrån och ned*), där scenen ser ut att betraktas underifrån.

![bild24](images/entries/7edd9bfb77f56b17d2c74c43a8ca1a8ab7456298.webp)

Funktionen finansierades genom [gräsrotsfinansiering för att förbättra höjddata och punktmoln i QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Funktionen utvecklades av [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Docka och frigör 3D-vyer
Dockade komponenter för 3D-kartor kunde vara besvärliga att ändra storlek på och flytta, eftersom de gärna dockade om sig. I QGIS 3.24 går det att växla en 3D-karta mellan en dockningsbar komponent och ett fristående fönster. Då kan kartvyn hanteras, storleksändras och flyttas som ett vanligt programfönster.

![bild25](images/entries/0ee88178c41fb6f57e0cc9ebe92256c58cfd9f55.gif)

Funktionen finansierades genom [gräsrotsfinansiering för att förbättra höjddata och punktmoln i QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Funktionen utvecklades av [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Hanterare för 3D-kartvyer
Tidigare försvann en stängd 3D-kartvy och alla dess inställningar när projektet sparades och sedan öppnades igen. I QGIS 3.24 finns en *hanterare för 3D-kartvyer* som listar, tar bort, byter namn på och duplicerar projektets 3D-kartvyer!

Vi har också lagt till en ny meny, ”*3D-kartvyer*”, med alla skapade 3D-kartvyer för snabb åtkomst!

![bild26](images/entries/4a38d45cc87a5068e3729f2d0091067178975164.webp)

Funktionen finansierades genom [gräsrotsfinansiering för att förbättra höjddata och punktmoln i QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Funktionen utvecklades av [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funktion: Förbättrad kameranavigering
Standardläget för navigering i tidigare QGIS-versioner kunde bete sig underligt när man förflyttade sig, roterade eller zoomade in och ut. Kamerastyrningen har förbättrats avsevärt, så sedan QGIS 3.24 bör navigeringen kännas naturligare och likna den i annan programvara för 3D-kartor.

Mer information finns i [Rätta terräng- och kameraproblem i 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/215)

Funktionen finansierades av ett bidrag från QGIS.org (2021)

Funktionen utvecklades av [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Utskriftslayouter
### Funktion: Fullständigt stöd för textåtergivning i layoutetiketter
I äldre QGIS-versioner behövdes omvägar med HTML och CSS för att exempelvis lägga till skuggor på text i kartlayouter. I QGIS 3.24 går det att använda de välbekanta textalternativen för etiketter även för layouttext. Nu kan du lägga till skuggor, textbuffertar, bakgrunder och bokstavs- och ordavstånd för layoutens textobjekt.

![bild27](images/entries/42e4f30b9e1adc647a7b7ef774186d8b90374a9f.gif)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Uttryck
### Funktion: geometry_type
Den nya funktionen `geometry_type` returnerar geometrins övergripande typ, det vill säga ”Point”, ”Line” eller ”Polygon”.

![bild28](images/entries/503ad2cbcbf9b3ac0b46a624fe4d501dbf2db89d.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Sortera overlay_intersects efter skärningens storlek
Vi har förbättrat funktionen `overlay_intersects` med två nya valfria argument:
- **return_details**: Gäller bara tillsammans med ett uttryck. Sätt värdet till true för att returnera en lista med kartobjekt som innehåller objektets ”id”, uttryckets ”result” och värdet ”overlap”. För ett målager med polygoner returneras även radien ”radius” för den största inskrivna cirkeln.
- **sort_by_intersection_size**: Gäller bara tillsammans med ett uttryck. Sätt värdet till true för att returnera resultaten i fallande ordning efter överlappningsvärdet.

![bild29](images/entries/74ef8569e9142ace7235302fd562a6729821ee7e.webp)

Funktionen finansierades av [Kanton Solothurn, Amt für Geoinformation](https://geo.so.ch/)

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Visa alla lagerfältnamn när uttryck byggs
För att spara tid visas nu alla fältnamn från projektets lager direkt i uttrycksbyggaren. Dubbelklicka på ett fältnamn för att lägga till det i uttrycket som ett strängvärde (`'field_name'`).

![bild30](images/entries/e08ee30c934aa44f05b3037531e9502fd0d1feee.webp)

Funktionen finansierades av ARPA Piemonte

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: represent_attributes
Den nya funktionen returnerar ett kartobjekt med alla attributnamn (fältnamn) som nycklar och de konfigurerade representationsvärdena som värden. Representationen för varje attribut beror på dess konfigurerade komponenttyp.

Funktionen kan användas med noll, ett eller flera argument:
- Utan parametrar returnerar funktionen representationen av attributen för det **aktuella objektet** i det aktuella lagret.
- Med enbart parametern ”feature” returneras attributens representation för det angivna objektet i det aktuella lagret.
- Med parametrarna ”layer” och ”feature” returneras attributens representation för det angivna objektet i det angivna lagret.

![bild31](images/entries/2d81dc010346379fa47fb7f2e301f41d0b7f42fb.webp)

Funktionen finansierades av Kanton Solothurn

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Valfri minsta överlappningsarea och cirkelradie för overlay_intersection
Vi har lagt till två valfria argument till uttrycksfunktionen `overlay_intersection()`:
- `min_overlap`: För polygoner anges en valfri minsta area för skärningen i det aktuella objektets kvadrerade enheter. Om skärningen ger flera polygoner returneras den om minst en polygon har en area som är större än eller lika med värdet. För linjer anges en valfri minsta längd i det aktuella objektets enheter. Om flera linjer bildas räcker det att minst en har en längd som är större än eller lika med värdet.
- `min_inscribed_circle_radius`: Enbart för polygoner. Anger en valfri minsta radie i det aktuella objektets enheter för skärningens största inskrivna cirkel. Om flera polygoner bildas returneras skärningen om minst en har en sådan radie som är större än eller lika med värdet. Läs mer om det underliggande GEOS-villkoret i beskrivningen av PostGIS-funktionen ST_MaximumInscribedCircle.

![bild32](images/entries/c94c8c8c3879b90c6c0a602d8d932c505a9a6868.webp)

Funktionen finansierades av Kanton Solothurn

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Funktionen map_prefix_keys
I QGIS 3.24 har vi lagt till funktionen `map_prefix_keys`, som tar en karta och ett prefix och returnerar en karta där alla nycklar har prefixet.

Exempel: `map_prefix_keys(map('1','one','2','two'), 'prefix-')`

returnerar: `{ 'prefix-1': 'one', 'prefix-2': 'two' }`

![bild33](images/entries/f8f2becdcaaa40fb07b3bb875928b3edcbdedcfc.webp)

Funktionen finansierades av Kanton Solothurn

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Funktionerna densify_by_count och densify_by_distance
Denna funktion fanns tidigare bara i verktygslådan för bearbetning och kan nu användas i uttryck!

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Rotera delar av flerdelade geometrier oberoende med uttrycksfunktionen ”rotate”
Det nya alternativet ”per_part” för uttrycksfunktionen ”rotate” låter dig rotera varje del av en flerdelad geometri kring den delens mittpunkt i stället för hela geometrins mittpunkt. Förbättringen är särskilt avsedd för symbolisering när rotate används som kartografiskt verktyg i ett symbolskikt med geometrigenerator.

![bild34](images/entries/c70899168f010b55fedad4b28e90aab687158a80.gif)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Funktionen apply_dash_pattern
Den nya uttrycksfunktionen tillämpar ett streckmönster på en geometri och returnerar en MultiLineString-geometri där indatageometrins linjer eller ringar har återgetts med streckmönstret.

Regler kan styra hur streckmönstret justeras vid linjernas ändar. Om du anger en start- eller slutregel avgör alternativet ”adjustment” om både streck och mellanrum, enbart streck eller enbart mellanrum ska justeras för att uppfylla reglerna.

Du kan också ange en valfri mönsterförskjutning för att bestämma var i mönstret resultatet ska börja.

![bild35](images/entries/ba54e83091593860e9e61425565b085ad082f5ff.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Funktionen scale
Den nya uttrycksfunktionen låter dig skala om en geometri. Precis som funktionen rotate accepterar den en valfri punkt att utgå från vid skalningen. Om ingen förankringspunkt anges sker skalningen från mitten av geometrins begränsningsruta.

![bild36](images/entries/6dd5dd5783c501d294a289cfbdabf9ce58b4c481.webp)

Funktionen finansierades av [North Road med stöd från SLYR](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Filtrera efter flera attribut i funktionen get_feature
Vi har utökat funktionen `get_feature` med stöd för filtrering efter flera attribut genom ett alternativ för att skicka en array med filtervärden.

Funktionen utvecklades av [Alex](https://github.com/roya0045)
## Datahantering
### Funktion: Stöd för multiredigering i relationsredigeraren
Relationsredigeraren har fått ett nytt läge för samtidig redigering där underordnade objekt snabbt kan läggas till för flera överordnade objekt. Du kan till exempel välja flera träd och lägga till en underhållspost för dem alla med ett klick.

![bild37](images/entries/c610c679ea1906d12ca9d4893e60796fd8a3ecab.gif)

Funktionen finansierades av [QGIS Model Baker](https://opengisch.github.io/QgisModelBaker)

Funktionen utvecklades av [Damiano Lombardi, OPENGIS.ch](https://github.com/domi4484)
## Metadata och metasökning
### Funktion: Stöd för OGC API – Records i MetaSearch
MetaSearch har uppdaterats med stöd för standarden [OGC API – Records](https://ogcapi.ogc.org/records) (OARec). I utvecklingen av OGC API efterträder Records OGC:CSW, på motsvarande sätt som OGC API – Features efterträder WFS.

Standarden OGC API – Records är under utveckling och den offentliga RFC-processen planeras för första kvartalet 2022. Observera att specifikationen är ett utkast och kan ändras ytterligare under de kommande månaderna. Hur länkar som kan användas för åtgärder ska hanteras behöver fortfarande utvecklas, vilket bör ge en betydande förbättring jämfört med arbetsflödet publicera/sök/bind i CSW.

Funktionen gör sökningen enklare i QGIS och hjälper både användare och leverantörer på längre sikt.

![bild38](images/entries/5422b5fd0f6fce0bff486b0268a425f7498b1efc.webp)

Funktionen utvecklades av [Tom Kralidis](https://github.com/tomkralidis)
## Formulär och komponenter
### Funktion: Åtgärder för formulärinskickning med HTTP POST
I QGIS 3.24 lade vi till två HTTP POST-åtgärder som liknar den befintliga åtgärden `Open`, vilken använder HTTP GET.

De två åtgärderna skiljer sig åt i hur formulärdata kodas:
1. application/x-www-form-urlencoded
2. multipart/form-data

I båda fallen skickas data till åtgärden i en URL-kodad adress.

En ny funktion, `url_encode(<map>)`, konverterar en ordlista (en avbildning) till det kodade formatet.

När innehållet har lagrats i en tillfällig fil öppnas svaret från den skickade adressen via operativsystemets `QDesktopServices::openUrl()`.

![bild39](images/entries/7d4d7ec8aa1eb9c16be7e2e8dad3af8c6fc900a1.webp)

Funktionen finansierades av Kanton Solothurn

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Ny knapp för att öppna attributtabellen med filtrerade objekt
Vi har lagt till en knapp i attributformulärets sökläge som öppnar en attributtabell med enbart matchande objekt.

![bild40](images/entries/1dfb86fa1bec6a73056c703ae49504cc2b61fb7a.gif)

Funktionen finansierades av ARPA Piemonte

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
## Analysverktyg
### Funktion: Lägg till roundness-metod för kurvpolygoner
Vi har lagt till metoden ”roundness” i `QgsCurvePolygon` för att beräkna ett ytobjekts rundhet enligt formeln `Roundness = (4 * pi * Area) / Perimeter^2`.

Det omfattar ett nytt uttryck och ett bearbetningsverktyg för att beräkna rundhet. Verktyget skapar ett nytt lager med varje objekts rundhet i ett nytt fält.

![bild41](images/entries/0ebc31c2437a3f5595257edd778d3f2fcbca9486.webp)

Funktionen utvecklades av [Antoine Facchini](https://github.com/Koyaani)
## Bearbetning
### Funktion: Algoritm för att extrahera etiketter
För version 3.24 lade vi till ett nytt verktyg i QGIS bearbetningsverktygslåda, ”Extrahera etiketter”. Algoritmen extraherar etikettinformation från en återgiven karta med en viss utbredning och skala.

Den extraherade informationen omfattar positionen som punktgeometri, tillhörande lagernamn och objekt-ID samt etikettens utseende, till exempel rotation, text, justering, teckensnitt, storlek och vikt.

Algoritmen skapar också en standardstil med etiketter men utan symboler för utdatalagret. Sparade lager kan då dras och släppas i projekt och etiketterna ritas precis som vid exporten.

Om ett karttema anges vid extraheringen motsvarar de exporterade etiketterna temats synlighet och symbolisering. Om fältet lämnas tomt används projektets för närvarande synliga lager.

![bild42](images/entries/b2149ac307c233bac0cfcb25166a573c8d55d200.webp)

Funktionen finansierades av [TEKSI](https://www.teksi.ch/)

Funktionen utvecklades av [Mathieu Pellerin](https://github.com/nirvn)
### Funktion: Valfri utbredningsparameter för utdatalagret i GDAL:s rasterkalkylator
Med GDAL 3.3 eller senare kan du nu ange en valfri ”utdatautbredning” i bearbetningsverktyget GDAL:s rasterkalkylator i QGIS. Det är användbart för stora datamängder och gör det ofta onödigt att först skapa ett mellanliggande beskuret raster.

![bild43](images/entries/7ebbfa145decc6a81678410d53e4d96709d6b2c7.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Valfri utbredningsparameter för GDAL-algoritmen Klipp raster med mask
Vi har lagt till en valfri utbredningsparameter i GDAL-algoritmen ”Klipp raster med mask”, vilket kan vara användbart för stora rasterdatamängder.

![bild44](images/entries/08731bc9d93110cb048f5ac8c9256c9b7556694d.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Omarbetad bearbetningshistorik
QGIS 3.24 innehåller en delvis implementerad version av ramverket i [QEP 130](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/130). Bearbetningsloggen har porterats till ramverket.

Det nya sättet att lagra bearbetningshistorik är flexiblare och låter oss spara obegränsad ytterligare information om verktyget, inklusive alla indataparametrar, utdataresultat och hela textloggen. Historiken lagras nu i en SQLite-databas i stället för i en textfil, vilket effektiviserar lagring, hämtning och filtrering.

Ramverket kan även användas för annat än bearbetning, till exempel för att lagra historiken för projektredigeringar och layoutexporter!

Vi kommer att använda ramverket för att vidareutveckla dialogrutan för bearbetningshistorik. I version 3.24 använder vi det för flera användbara tillägg:
- Om du högerklickar på en post i loggen kan du nu kopiera körningsparametrarna som ett motsvarande `qgis_process`-kommando. Det gör det mycket enkelt att skapa kommandon som kan köras från en kommandorad.
- När du högerklickar på en post visas också det nya alternativet ”Kopiera som JSON”, som kopierar en JSON-sträng med indataparametrarna och algoritmens inställningar

![bild45](images/entries/d20797cd802b8ecea77a8e1e1d96bf5fcc075f86.webp)

Funktionen finansierades av [Research Institute for Nature and Forest](https://www.inbo.be/en), den flamländska regeringen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Avancerade åtgärder i bearbetningsdialogrutor
Vi har lagt till nya åtgärder i bearbetningsdialogrutan, däribland **kopiera som qgis_process-kommando** och **kopiera/klistra in som JSON**. Tillsammans gör åtgärderna följande:
- Gör det enkelt att kopiera motsvarande PyQGIS-kommando för att köra verktyget med parametrarna i dialogrutan
- Gör det enkelt att skapa qgis_process-kommandon i QGIS gränssnitt, även för besvärliga parametervärden som utdata till särskilda GeoPackage-lager
- Gör det möjligt att kopiera dialogrutans inställningar som text, spara dem och senare återställa dem genom att klistra in värdena.
- Gör det enkelt att kopiera inställningarna till det JSON-format som qgis_process använder och se det förväntade formatet även för komplexa parametrar, som parametrar för TIN-interpolering.

![bild46](images/entries/d372e3463624cffbf522dd16d72d17570a7c511b.webp)

Funktionen finansierades av [Research Institute for Nature and Forest](https://www.inbo.be/en), den flamländska regeringen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Exportera kartbok till en enda PDF-fil
Du kan nu exportera en kartbokslayout till en enda sammanfogad PDF-fil med bearbetningsalgoritmen ”Exportera kartbokslayout som PDF”.

![bild47](images/entries/ced24ad63c3ff2bf6d47b975a965e6a0b9b28466.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Projektmodeller visas i projektmenyn
Vi har lagt till en undermeny i menyn ”Projekt” som listar alla bearbetningsmodeller som lagras i det aktuella projektet. Där kan du snabbt starta de projektspecifika modellerna enskilt eller i omgångar!

![bild48](images/entries/46c8c42ecd96ab046c3e8fcf944607621f43b2f8.webp)

Funktionen finansierades av Kanton Solothurn

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Lägg till en målparameter och utdata för punktmoln i bearbetning
Vi har utökat och förbättrat stödet för punktmoln i bearbetningsverktygen genom att:
- Rätta filtreringen av punktmolnslager i komponenten baserad på `QgsProcessingMapLayerComboBox` som används för parametrar
- Lägga till en målparametertyp för punktmoln och utdatatyper för punktmoln med motsvarande komponenter. De är för närvarande användbara för tredjepartsleverantörer och insticksmoduler som skapar punktmolnsutdata.
- Göra de nya punktmolnsparametrarna för utdata och mål tillgängliga i omslaget `algfactory`

Funktionen utvecklades av [Alexander Bruy](https://github.com/alexbruy)
### Funktion: Stöd för arrayfält
I QGIS 3.24 har vi gett arrayfält fullvärdigt stöd i bearbetningsverktygslådan! Följande algoritmer har uppdaterats för att stödja arrayfält:
- Algoritmen Omstrukturera;
- Aggregeringsalgoritmen;
- Algoritmen Lägg till fält i attributtabell;
- Algoritmen Fältkalkylator; och
- Den avancerade (Python-baserade) fältkalkylatorn

Funktionen finansierades av [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
## Program- och projektalternativ
### Funktion: Argumentet \--no-python för qgis_process
Den nya valfria kommandoradsparametern för qgis_process gör det möjligt att hoppa över starten av bearbetningsverktygen med Python-stöd när det inte behövs. Det kan förkorta starttiden för qgis_process avsevärt!

Funktionen finansierades av [North Road](https://north-road.com)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Inaktivera hanteraren för ”felaktiga lager” vid start
Programmet `qgis` stöder nu en ny kommandoradsflagga som stänger av standarddialogrutan som visas när ett projekt med saknade eller trasiga lager öppnas:

    [--skipbadlayers]       don't prompt for missing layers
    
Exempel: `./qgis --skipbadlayers` eller `./qgis -B`

Det är användbart när automatisering eller andra processer körs efter starten och användaren inte vill att starten avbryts av felaktiga lager i projektet. Efter starten ignorerar QGIS saknade lager, men de markeras fortfarande som trasiga i lagerlistan.

Funktionen föreslogs av Giuseppe Baiamonte och kodades direkt under QGIS Open Day den 17 december 2021.

![bild49](images/entries/3b60790eb1b2f970940e9280d3eccee6a6f2b8f9.webp)

Funktionen utvecklades av [Tim Sutton](https://github.com/timlinux)
### Funktion: Parametervärden för qgis_process kan anges som ett JSON-objekt via standardindata
Vi tillhandahåller nu en mekanism för komplexa indataparametrar till algoritmer när kommandoradsverktyget qgis_process används.

För att ange att parametrarna skickas via standardinmatningen måste qgis_process-kommandot följa formatet
``` 
qgis_process run algid -
```
(med ett avslutande `-` i stället för den vanliga argumentlistan).

JSON-objektet måste innehålla nyckeln ”inputs”, som är en avbildning av indataparametrarnas värden.
``` 
echo "{"inputs": {\"INPUT\": \"my_shape.shp\", DISTANCE: 5}}" | qgis_process run native:buffer -
```
Ytterligare inställningar som avståndsenheter, areaenheter, ellipsoid och projektsökväg kan också ingå i JSON-objektet:
``` 
{
    'ellipsoid': 'EPSG:7019',
    'distance_units': 'feet',
    'area_units': 'ha',
    'project_path': 'c:/temp/my_project.qgs'
    'inputs': {'DISTANCE': 5, ..... }
}
```
(När indataparametrar anges via standardinmatningen används automatiskt utdataformatet \--json.)

Ett viktigt syfte med förbättringen är att låta qgis_process R-bibliotek stödja parametertyper som aggregat!

Funktionen finansierades av [Research Institute for Nature and Forest](https://www.inbo.be/en), den flamländska regeringen

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Kör Python-skriptalgoritmer direkt via qgis_process
Kommandoradsverktyget qgis_process stöder nu att köra en Python-skriptalgoritm direkt genom att ange sökvägen till .py-filen i stället för ett algoritm-ID eller en sökväg till en modellfil!

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
## Dataleverantörer
### Funktion: Tydligare felmeddelanden från XYZ-rasterrutor, WMS och vektorrutor
Serverfel vid nätverksförfrågningar för XYZ, vektorrutor eller WMS visas nu direkt i QGIS-fönstrets meddelanderad. Felmeddelandena har gjorts tydligare och mer informativa genom att serverns ursprungliga feltext tas med när det är möjligt!

![bild50](images/entries/006a532d89422cfe5ddb6638ae635384e4f8b8f2.gif)

Funktionen finansierades av [MapTiler](https://www.maptiler.com/)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funktion: Lägg till en förinställd anslutning till Mapzen Global Terrain-rutor
QGIS har nu inbyggt stöd för Terrarium DEM-formatet för WMS/XYZ-lager. Det går också att direkt lägga till Mapzen Global Terrain Tiles som finns på AWS. Det nya alternativet MapZen finns i XYZ-avsnittet i bläddrarpanelen. Därmed finns en global höjdmodell omedelbart tillgänglig för projekten! Se även <https://registry.opendata.aws/terrain-tiles/>

![bild51](images/entries/68cfde8b146eb42d4e75fd089adb2fbe8e7e5012.webp)

Funktionen utvecklades av [Nyall Dawson](https://github.com/nyalldawson)
### Funktion: Autentiseringsmetoden HMAC SHA256 för MapTiler
Vi har lagt till en autentiseringsmetod för MapTiler som låter dig använda en token kodad med HMAC-SHA256.

![bild52](images/entries/3f4f8ef8eef605c25bf84e0e86420c6493e02729.webp)

Funktionen finansierades av [MapTiler](https://www.maptiler.com/)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funktion: Mallparametern {usage} för XYZ-raster- och vektorplattor
För rasterlager baserade på XYZ-plattor och för vektorplattelager går det nu att infoga mallparametern {usage}, utöver {x}, {y} och {z}. Om parametern finns ersätts den med det sammanhang där förfrågan görs.

Möjliga sammanhangsvärden är:
- **view** – när begäran kommer från en kartduk i 2D eller 3D
- **export** – när förfrågan kommer från export av ett lager eller en utskriftslayout med hög kvalitet. Kartförhandsvisningar i layoutdesignern räknas som ”view”
- **unknown** – när begäran kommer från något annat sammanhang och källan är okänd

Funktionen är användbar för MapTiler-klienter som behöver känna igen sammanhanget där rutorna används för att debitera användarna därefter.

Funktionen finansierades av [MapTiler](https://www.maptiler.com/)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funktion: Konvertera WMTS/XYZ-rasterrutor till terräng (DEM)
I QGIS 3.24 har vi infört möjligheten att konvertera WMTS/XYZ-rasterdatamängder till ett rasterlager med ett flyttalsband enligt ett fördefinierat kodningsschema.

Du kan aktivera alternativet och välja kodningsschema, för närvarande ”MapTiler Terrain RGB” eller ”Terrarium Terrain RGB”, i XYZ-anslutningens källinställningar eller i datakällhanteraren när du lägger till ett WMTS-lager.

Den valda konverteraren översätter RGB-källvärdena till flyttalsvärden för varje pixel. Efter inläsningen visas lagret som ett rasterlager med ett flyttalsband, redo att symboliseras med en pseudofärgs- eller terrängskuggningsåtergivare!

![bild53](images/entries/6010ce9b5ad8a9d4bc3130b537c74a567be6df23.webp)

Funktionen finansierades av [MapTiler](https://www.maptiler.com/)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funktion: Arrayfältstyper för tillfälliga lager
Du kan nu lägga till fälttyper för arrayer direkt när du skapar tillfälliga lager. Arbetslager har tidigare stött dessa fälttyper, men de gick inte att välja när ett nytt lager skapades.

![bild54](images/entries/57bd4059d12ad5ef94acb42989824a746de92582.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: JSON-fälttyper för nya GeoPackage-lager
Vi har lagt till stöd för att skapa JSON-fält direkt i nya GeoPackage-lager. GeoPackage har tidigare stött JSON-fält, men de gick inte att välja när ett nytt lager skapades.

![bild55](images/entries/a96a3edb24bb7e7132fdb353b77ea1a1c98ed9ef.webp)

Funktionen utvecklades av [Mathieu Pellerin](https://www.opengis.ch/)
### Funktion: Åsidosätt fälttyper i avgränsad text och andra förbättringar
Vi har förbättrat dataleverantören för avgränsad text i 3.24 på flera sätt:

**Stöd och automatisk identifiering av booleska typer**

Booleska datatyper identifieras nu automatiskt när alla poster i en kolumn innehåller något av följande värden, oavsett skiftläge:
- t/f
- true/false
- yes/no
- 0/1

Booleska fält identifieras också från en CSVT-fil, ett GDAL/GeoCSV-format, till exempel

`Integer(Boolean)`

Du kan också lägga till egna strängrepresentationer för TRUE/FALSE, till exempel lokaliserade ”ja”/”nej”.

**Åsidosätt kolumntyp**

Kolumntyperna bestäms automatiskt genom en första begränsad filsökning som ger omedelbar återkoppling och sedan en fullständig genomsökning i en separat tråd. Den senare blockerar inte gränssnittet och kan avbrytas. Typerna visas som kombinationsrutor där användaren kan åsidosätta de identifierade typerna.

**Förbättrat CSVT-stöd**.

CoordX, CoordY, Point(X/Y) och WKT känns nu igen enligt <https://giswiki.hsr.ch/GeoCSV>

![bild56](images/entries/998275eaa241752a63c889c4c428948f6702d7ed.webp)

Funktionen finansierades av Stadt Freiburg im Breisgau

Funktionen utvecklades av [Alessandro Pasotti](https://github.com/elpaso)
### Funktion: Ny autentiseringsmetod med HTTP-huvuden
En ny autentiseringsmetod för nätverksförfrågningar stöder användardefinierad autentisering med HTTP-huvuden. Flera egna huvuden kan ingå i förfrågningarna.

Det är användbart när en WMS-tjänst kräver en API-nyckel i ett HTTP-huvud med nyckeln `X-API-KEY`. QGIS kan nu inkludera den i förfrågningar för att autentisera sig mot WMS-slutpunkten.

![bild57](images/entries/72f6e13c97be1a5e3e4d3aafdee9eef6d77a5bfe.webp)

Funktionen utvecklades av [Tom C](https://github.com/Cumminsc9)
### Funktion: Visa sekundära PostGIS-geometrikolumner som refererade geometrier
Enligt diskussionen i [detta ärende](https://github.com/qgis/QGIS/pull/45007) har vi lagt till stöd för att tillgängliggöra ytterligare geometrikolumner från PostgreSQL-leverantören som QgsReferencedGeometry. Det gör det effektivare att arbeta med dem via API:et. Vid etikettplacering kan exempelvis den extra geometrikolumnen användas i stället för objektgeometrin. Fälten visas som `WKT [CRS User-Friendly Identifier]` i attributtabellen.

Det kan användas i uttryck och på fliken för etikettplacering, där du kan koppla placeringen till den andra geometrikolumnen med egenskapen Punkt. Vid etikettering uppdateras den andra geometrikolumnen automatiskt om flyttverktyget används och kolumntypen är Geometri. Om kolumntypen är text kan den också användas som en andra geometri genom att till exempel göra så här:

    geom_from_wkt("my wkt string field")
    
I detta fall är kolumnen dock skrivskyddad.

Nu kan du till exempel göra följande i uttryck om du har en sekundär geometrikolumn:

    buffer("my_second_geom_column", 10)
    
och det fungerar.

{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Varning
Detta ändrar beteendet i befintliga projekt.

{{<rich-content-end >}}

{{<rich-box-end >}}

![bild58](images/entries/2f2169f6a9927916d3841b63333982a5417a3a0c.webp)

Den här funktionen finansierades av [OPENGIS.ch](https://www.opengis.ch)

Funktionen utvecklades av [Matthias Kuhn, OPENGIS.ch](https://github.com/m-kuhn)
## QGIS Server
### Funktion: Bättre styrning av svarskedjan från serverfilter
Nya filter kan styra anropskedjan genom nya filteråteranrop som returnerar ett styrvärde för att stoppa fortplantningen. Det ger bättre kontroll över strömmade data och svarsflödet.
- Fasa ut `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()` och `bool QgsFilter::onResponseComplete()`
- Lägg till nya metoder, `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()`, som returnerar booleska värden för att styra dataflödet
- Hantera flödesstyrning i `QgsFilterResponseDecorator::flush()`

Funktionen utvecklades av [David Marteau](https://github.com/dmarteau)
## Viktiga rättelser
### Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Felaktig rasterprojektion på skärmar med hög bildpunktstäthet | [#46882](https://github.com/qgis/QGIS/issues/46882) | [PR #46931](https://github.com/qgis/QGIS/pull/46931) | Återstår |
| Titeln i Datakällhanteraren går inte att översätta | [#46929](https://github.com/qgis/QGIS/issues/46929) | [PR #46932](https://github.com/qgis/QGIS/pull/46932) | Återstår |
| QGIS 3.22 – Identiska kartnamn i utskriftskompositören | [#46927](https://github.com/qgis/QGIS/issues/46927) | Fungerar för mig |  |
| Etiketternas attribut för fetstil och kursiv stil återställs | [#46896](https://github.com/qgis/QGIS/issues/46896) | Fungerar för mig |  |
| NameError: namnet ”QGISAPP” är inte definierat vid användning av stop_app() | [#46883](https://github.com/qgis/QGIS/issues/46883) | Fungerar för mig på Linux/master, kan gälla enbart Windows |  |
| Virtuellt lager läses inte in korrekt när ett projekt öppnas igen | [#46834](https://github.com/qgis/QGIS/issues/46834) | [PR #46938](https://github.com/qgis/QGIS/pull/46938) | Återstår |
| QGIS kraschar vid anrop till readLayerXml() | [#46741](https://github.com/qgis/QGIS/issues/46741) | Fungerar för mig |  |
| Krasch när sidans orientering ändras i layouten | [#46575](https://github.com/qgis/QGIS/issues/46575) | [PR #46972](https://github.com/qgis/QGIS/pull/46972) | Återstår |
| Funktionen ”Sortera” i attributtabellen sorterar numeriska fält som text | [#34935](https://github.com/qgis/QGIS/issues/34935) | [PR #47035](https://github.com/qgis/QGIS/pull/47035) | Återstår |
| OAPIF: api-key inkluderas inte vid begäran till /collections | [#46535](https://github.com/qgis/QGIS/issues/46535) | [PR #47145](https://github.com/qgis/QGIS/pull/47145) | Återstår |
| XML-notation saknas i verktygstipsen i dialogrutan för vektorfilskrivaren | [#46508](https://github.com/qgis/QGIS/issues/46508) | [PR #47148](https://github.com/qgis/QGIS/pull/47148) | Återstår |
| Alternativet att ignorera värden utanför intervallet i interpolerad symbolåtergivare skapar artefakter om startvärdet ligger utanför intervallet | [#46362](https://github.com/qgis/QGIS/issues/46362) | [PR #47174](https://github.com/qgis/QGIS/pull/47174) | Återstår |
| Startbredd större än slutbredd ignoreras vid användning av metoden för ”exakt” färginterpolering | [#46371](https://github.com/qgis/QGIS/issues/46371) | [PR #47195](https://github.com/qgis/QGIS/pull/47195) | Återstår |
| QGIS Layouter: ”Datadefinierat åsidosättande” för HTML-källans webbadress fungerar inte | [#34395](https://github.com/qgis/QGIS/issues/34395) | Fungerar för mig (stängt – inget fel) |  |
| Tvinga eller upphäv döljning av formulär i relationswidgeten | [#47226](https://github.com/qgis/QGIS/issues/47226) | [PR #47245](https://github.com/qgis/QGIS/pull/47245) | Återstår |
| OAuth2-protokollet respekterar inte angivet portnummer i omdirigeringsadressen i QGIS 3.22.1 | [#46354](https://github.com/qgis/QGIS/issues/46354) | Fungerar för mig (lämnat öppet) |  |
| HTML/String-liknande QByteArray som resultat från en uttrycksfunktion förstör uttryckets förhandsvisning | [#46174](https://github.com/qgis/QGIS/issues/46174) | [PR #47229](https://github.com/qgis/QGIS/pull/47229) | Återstår |
| Rasterlager som exporterats till GeoPackage med tecknet ”ß” i namnet läses inte in omedelbart i projektet | [#45965](https://github.com/qgis/QGIS/issues/45965) | Fungerar för mig (stängt) |  |
| Sortering av attributtabeller i utskriftslayouter fungerar inte när kolumnnamnet innehåller blanksteg | [#43744](https://github.com/qgis/QGIS/issues/43744) | [PR #47249](https://github.com/qgis/QGIS/pull/47249) | Återstår |
| Felaktig förklaring av skalintervall efter tillämpning av logaritmisk graderad symbologi på ett vektorlager | [#45454](https://github.com/qgis/QGIS/issues/45454) | [PR #47259](https://github.com/qgis/QGIS/pull/47259) | Riskabelt? |
| Åtgärda serverkrasch | Ej rapporterat | [PR #47271](https://github.com/qgis/QGIS/pull/47271) | Återstår |
| Läs in QGIS-projekt från kommandoraden från ett PostgreSQL-projekt | [#47270](https://github.com/qgis/QGIS/issues/47270) | [PR #47272](https://github.com/qgis/QGIS/pull/47272) | Återstår |
| Aggregatfunktionen med filter fungerar inte i layouthanteraren | [#45552](https://github.com/qgis/QGIS/issues/45552) | Fungerar för mig (stängt) |  |
| Värdekartkontrollen: Inkonsistens mellan ”värde” och ”beskrivning” när en tabell läggs till i utskriftslayouter | [#41798](https://github.com/qgis/QGIS/issues/41798) | [PR #47300](https://github.com/qgis/QGIS/pull/47300) | Återstår |
| Poster saknas i layoutens attributtabell vid sidbrytning i atlasen | [#44086](https://github.com/qgis/QGIS/issues/44086) | [PR #47303](https://github.com/qgis/QGIS/pull/47303) | Återstår |
| Server OAPIF: bbox-filtret fungerar inte om datakällans CRS inte är EPSG:4326/WGS84 | [#47302](https://github.com/qgis/QGIS/issues/47302) | [PR #47318](https://github.com/qgis/QGIS/pull/47318) | Återstår |
| Synlighet med uttrycket field IS NOT NULL fungerar inte i designern för dra och släpp om fältet är konfigurerat med HTML | [#47363](https://github.com/qgis/QGIS/issues/47363) | [PR #47432](https://github.com/qgis/QGIS/pull/47432) | Riskabelt? |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Felrättningar av Sandro Santilli
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Algoritmen DistanceWithin misslyckas med PostgreSQL-leverantören | [#45352](https://github.com/qgis/QGIS/issues/45352) | [PR #46971](https://github.com/qgis/QGIS/pull/46971) | [PR #47076](https://github.com/qgis/QGIS/pull/47076) |
| GH_WORKSPACE → QGIS_WORKSPACE | [PR #47060](https://github.com/qgis/QGIS/pull/47060) |  |  |
| Förbättra dokumentationen om att köra tester | [PR #47057](https://github.com/qgis/QGIS/pull/47057) |  |  |
| Använd variabler för att ange PostgreSQL-anslutningen i authmanager-testet | [PR #47059](https://github.com/qgis/QGIS/pull/47059) |  |  |
| Återanvänd eventuellt cachad postgis_version från pgsql-beskrivningsmetoden | [PR #47393](https://github.com/qgis/QGIS/pull/47393) | [PR #47401](https://github.com/qgis/QGIS/pull/47401) |  |
| Lita på primärnyckeln för lager som ställts in av DBManager-insticksmodulen TopoViewer | [#47389](https://github.com/qgis/QGIS/issues/47389) | [PR #47390](https://github.com/qgis/QGIS/pull/47390) | [PR #47403](https://github.com/qgis/QGIS/pull/47403) |
| Förbättrad felsökningsutdata i klassen QgsPostgresConn | [PR #47396](https://github.com/qgis/QGIS/pull/47396) |  |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Sandro Santilli](https://strk.kbt.io/)
### Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.21.0: Förinställd transformation kräver ”nehpgn.gsb” men hämtar ”nehpgn.tif”, som inte fungerar | [#45470](https://github.com/qgis/QGIS/issues/45470) | [PR #46918](https://github.com/qgis/QGIS/pull/46918) | [PR #46952](https://github.com/qgis/QGIS/pull/46952) |
| Rasterlagret ligger fel när bbox är större än det projicerade rasterlagret | [#34518](https://github.com/qgis/QGIS/issues/34518) | [PR #46939](https://github.com/qgis/QGIS/pull/46939) | [PR #46956](https://github.com/qgis/QGIS/pull/46956) |
| Filter för WFS-lager: Knappen ”Tabeller” saknas | [#46887](https://github.com/qgis/QGIS/issues/46887) | Inget fel |  |
| Något enklare än SQL för att filtrera ett WFS-lager | [#46888](https://github.com/qgis/QGIS/issues/46888) | [PR #47056](https://github.com/qgis/QGIS/pull/47056) | [PR #47132](https://github.com/qgis/QGIS/pull/47132) |
| Namnbyte och borttagning av kolumner tar lång tid i stora vektorlager | [#47012](https://github.com/qgis/QGIS/issues/47012) | [GDAL PR 5193](https://github.com/OSGeo/gdal/pull/5193) | [GDAL PR 5204](https://github.com/OSGeo/gdal/pull/5204) |
| När ett vektor-GeoPackage öppnas i QGIS ändras filen trots att användaren inte gör några ändringar | [#23991](https://github.com/qgis/QGIS/issues/23991) | [PR #47098](https://github.com/qgis/QGIS/pull/47098) | [PR #47301](https://github.com/qgis/QGIS/pull/47301) |
| MapInfo-CRS identifieras inte korrekt | [GDAL issue #5217](https://github.com/OSGeo/gdal/issues/5217) | [PR #47149](https://github.com/qgis/QGIS/pull/47149) | [PR #47157](https://github.com/qgis/QGIS/pull/47157) |
| Krasch vid DXF-export med ”Symbollagersymbologi” | [#46245](https://github.com/qgis/QGIS/issues/46245) | [PR #47277](https://github.com/qgis/QGIS/pull/47277) | [PR #47297](https://github.com/qgis/QGIS/pull/47297) |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Even Rouault](https://www.spatialys.com/)
### Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Försök att lägga till GPKG från Datakällhanteraren kraschar QGIS master | [#46463](https://github.com/qgis/QGIS/issues/46463) | [PR #46928](https://github.com/qgis/QGIS/pull/46928) | Inte relevant |
| Visningsnamnet i lageregenskaperna fylls inte i automatiskt | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #47016](https://github.com/qgis/QGIS/pull/47016) |  |
| Rättningar i QgsGeometry::addPart och nya testfall | Ej rapporterat | [PR #47009](https://github.com/qgis/QGIS/pull/47009) |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Denis Rouzaud](http://www.opengis.ch/)
### Felrättningar av Alex Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Layoutbild: Datadefinierade SVG-parametrar bör vara avaktiverade för inkompatibla bilder | [#26524](https://github.com/qgis/QGIS/issues/26524) | [PR #46976](https://github.com/qgis/QGIS/pull/46976) |  |
| TypeError i MetaSearch när WFS-data läggs till | [#46135](https://github.com/qgis/QGIS/issues/46135) | [PR #46993](https://github.com/qgis/QGIS/pull/46993) | [PR #47003](https://github.com/qgis/QGIS/pull/47003) |
| Algoritmen Dela vektorlager exporterar inte både NULL och tomma värden | [#38105](https://github.com/qgis/QGIS/issues/38105) | [PR #46997](https://github.com/qgis/QGIS/pull/46997) | [PR #47030](https://github.com/qgis/QGIS/pull/47030) |
| Datakällhanteraren öppnas inte med rätt undermeny för punktmolnskällor | [#42881](https://github.com/qgis/QGIS/issues/42881) | [PR #46998](https://github.com/qgis/QGIS/pull/46998) | [PR #47002](https://github.com/qgis/QGIS/pull/47002) |
| SLD-import känner inte igen HTML-kodning i TTF-teckensnittsreferenser | [#27263](https://github.com/qgis/QGIS/issues/27263) | [PR #46975](https://github.com/qgis/QGIS/pull/46975) | [PR #47040](https://github.com/qgis/QGIS/pull/47040) |
| Fel när datainläsningsdialogrutan öppnas från MetaSearch | [#40490](https://github.com/qgis/QGIS/issues/40490) | Fungerar för mig |  |
| Visningsnamnet i lageregenskaperna fylls inte i automatiskt | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #46978](https://github.com/qgis/QGIS/pull/46978) |  |
| Det går bara att lägga till ett filbaserat MVT-paket i MBTiles genom dra och släpp | [#36449](https://github.com/qgis/QGIS/issues/36449) | [PR #47028](https://github.com/qgis/QGIS/pull/47028) | [PR #47068](https://github.com/qgis/QGIS/pull/47068) |
| ”GDAL-rasterisering med överskrivning efter attribut” uppdaterar eller läser inte in utdata igen | [#45729](https://github.com/qgis/QGIS/issues/45729) | [PR #47055](https://github.com/qgis/QGIS/pull/47055) | [PR #47105](https://github.com/qgis/QGIS/pull/47105) |
| Ta bort kolumn i matrisparameter i den grafiska modellbyggaren fungerar inte | [#45694](https://github.com/qgis/QGIS/issues/45694) | [PR #47064](https://github.com/qgis/QGIS/pull/47064) | [PR #47067](https://github.com/qgis/QGIS/pull/47067) |
| Felaktig signatur för QgsProcessingParameterMeshDatasetGroups vid export till Python | Ej rapporterat | [PR #47152](https://github.com/qgis/QGIS/pull/47152) | [PR #47156](https://github.com/qgis/QGIS/pull/47156) |
| Felmeddelandet när GRASS-verktyg inte kan köras är nu felaktigt | [#46052](https://github.com/qgis/QGIS/issues/46052) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Placeringen av bearbetningsinställningen ”Ignorera ogiltiga indataobjekt” är missvisande | [#42557](https://github.com/qgis/QGIS/issues/42557) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Varierande antal decimaler i identifieringsverktyget | [#27929](https://github.com/qgis/QGIS/issues/27929) | [PR #47173](https://github.com/qgis/QGIS/pull/47173) |  |
| qgis_process visar inte algoritmleverantörer som installerats via en Python-insticksmodul | [#41120](https://github.com/qgis/QGIS/issues/41120) | [PR #47258](https://github.com/qgis/QGIS/pull/47258) | [PR #47263](https://github.com/qgis/QGIS/pull/47263) |
| Det går inte att radera .shp- och .dbf-filer med Python-kod (removeMapLayers, deleteShapeFile) | [#39428](https://github.com/qgis/QGIS/issues/39428) | Fungerar för mig |  |
| Alternativ för filändelse i QgsProcessingParameterFile | [#45633](https://github.com/qgis/QGIS/issues/45633) | Inget fel |  |
| Gör etikettkontrollen ”Redigera regel” till en riktig dialogruta med knappar | [#36761](https://github.com/qgis/QGIS/issues/36761) | [PR #47305](https://github.com/qgis/QGIS/pull/47305) |  |
| Förväxling av tabbar och blanksteg i formulärets Python-redigerare | [#46988](https://github.com/qgis/QGIS/issues/46988) | [PR #47345](https://github.com/qgis/QGIS/pull/47345) | [PR #47352](https://github.com/qgis/QGIS/pull/47352) |
| Fel när en buffert skapas från ett tomt lager med alternativet ”Sammanfoga resultat” markerat | [#46396](https://github.com/qgis/QGIS/issues/46396) | [PR #47348](https://github.com/qgis/QGIS/pull/47348) | [PR #47384](https://github.com/qgis/QGIS/pull/47384) |
| QGIS ersätter inte kommatecken i lagernamn vid DXF-export och resultatet blir inkompatibelt med AutoCAD | [#47381](https://github.com/qgis/QGIS/issues/47381) | [PR #47418](https://github.com/qgis/QGIS/pull/47418) | [PR #47430](https://github.com/qgis/QGIS/pull/47430) |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Fel rättade av Alex Bruy
### Felrättningar av Paul Blottiere
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Rättar tolkningen av WFS EXP_FILTER i GetFeature-begäran | [E-postlista](https://www.mail-archive.com/qgis-user@lists.osgeo.org/msg50029.html) | [PR #47029](https://github.com/qgis/QGIS/pull/47029) | För riskabelt |
| Rättar filnamnet för utdata när ett raster sparas i ett format utan filändelse | Ej rapporterat | [PR #46992](https://github.com/qgis/QGIS/pull/46992) | Återstår |
| WFS GetFeature-dokument och undantag | Ej rapporterat | [PR #47198](https://github.com/qgis/QGIS/pull/47198) | Återstår |
| När en utskriftslayout utesluts i projektegenskaperna hindrar servern ändå inte GetPrint-begäranden för layouten | [#46140](https://github.com/qgis/QGIS/issues/46140) | [PR #47199](https://github.com/qgis/QGIS/pull/47199) | Återstår |
| Server: Det går inte att aktivera WFS3 API:s uppdateringsslutpunkt (PUT/PATCH) för lager utan geometri | [#46119](https://github.com/qgis/QGIS/issues/46119) | Fungerar för mig |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Pau Blottiere](https://hytech-imaging.fr/)
### Felrättningar av Matthias Kuhn
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdar HTTP POST med MultiPart | [#46989](https://github.com/qgis/QGIS/issues/46989) | [PR #47006](https://github.com/qgis/QGIS/pull/47006) | Behövs inte |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Matthias Kuhn](https://www.opengis.ch/)
### Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Lägg till .tsv i filfiltret för avgränsad text | Rapporterat i en skärminspelning på YouTube | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | väntar |
| Åtgärdar omvända förankringspunkter för etiketter under linjer | Ej rapporterat | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | [PR #47181](https://github.com/qgis/QGIS/pull/47181) |
| Åtgärdar felaktig returkod från QgsProcessingModelAlgorithm::fromFile när filen saknas | Ej rapporterat | [PR #47161](https://github.com/qgis/QGIS/pull/47161) | [PR #47162](https://github.com/qgis/QGIS/pull/47162) |
| Åtgärdar flera regressioner i georefereraren | flera | Ej rapporterat | väntar |
| Undvik oönskade dialogrutor om ”ohanterade undantag” som kan visas när musen flyttas | Rapporterat i en skärminspelning på YouTube | [PR #47138](https://github.com/qgis/QGIS/pull/47138) | [PR #47154](https://github.com/qgis/QGIS/pull/47154) |
| Använd inte en anpassad palett i kraschhanterarens dialogruta, eftersom texten blir oläslig med mörka teman | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47110](https://github.com/qgis/QGIS/pull/47110) | [PR #47136](https://github.com/qgis/QGIS/pull/47136) |
| Färglägg inte ikonerna för markerade poster i listor | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47133](https://github.com/qgis/QGIS/pull/47133) | Olämpligt |
| Åtgärdar Python-undantag efter körning av en algoritm på plats som saknar parametrar | Rapporterat i en skärminspelning på YouTube | [PR #47108](https://github.com/qgis/QGIS/pull/47108) | [PR #47130](https://github.com/qgis/QGIS/pull/47130) |
| Åtgärdar att etiketter visas för objekt utanför tidskontrollens datumintervall | [#45160](https://github.com/qgis/QGIS/issues/45160) | [PR #47119](https://github.com/qgis/QGIS/pull/47119) | [PR #47126](https://github.com/qgis/QGIS/pull/47126) |
| Åtgärdar linjeberoende orientering vid återgivning av böjda etiketter | [#45051](https://github.com/qgis/QGIS/issues/45051) | [PR #47118](https://github.com/qgis/QGIS/pull/47118) | [PR #47137](https://github.com/qgis/QGIS/pull/47137) |
| När Bearbetning initieras i externa skript ska leverantörerna GRASS, SAGA och OTB inkluderas som standard | [#45935](https://github.com/qgis/QGIS/issues/45935) | [PR #47114](https://github.com/qgis/QGIS/pull/47114) | [PR #47121](https://github.com/qgis/QGIS/pull/47121) |
| Visa ett beskrivande fel när verktyget för etikettrotation inte kan användas på grund av ogiltiga uttryck | [#47091](https://github.com/qgis/QGIS/issues/47091) | [PR #47112](https://github.com/qgis/QGIS/pull/47112) | Olämpligt |
| QgsRasterDataProvider.block() returnerar ett ogiltigt QgsRasterBlock om begärd blockstorlek överskrider ett visst tröskelvärde | [#47097](https://github.com/qgis/QGIS/issues/47097) | [PR #47106](https://github.com/qgis/QGIS/pull/47106) | [PR #47129](https://github.com/qgis/QGIS/pull/47129) |
| Åtgärdar saknade ikoner för arrayfälttyper | [#47078](https://github.com/qgis/QGIS/issues/47078) | [PR #47086](https://github.com/qgis/QGIS/pull/47086) | Olämpligt |
| Använd rätt metod för att återställa det datadefinierade fältet för etikettposition när en hjälpkolumn tas bort | [#46403](https://github.com/qgis/QGIS/issues/46403) | [PR #47085](https://github.com/qgis/QGIS/pull/47085) | [PR #47088](https://github.com/qgis/QGIS/pull/47088) |
| Åtgärdar atlassortering med komplexa fältnamn | [#40332](https://github.com/qgis/QGIS/issues/40332) | [PR #47083](https://github.com/qgis/QGIS/pull/47083) | [PR #47103](https://github.com/qgis/QGIS/pull/47103) |
| Förbättra fälthanteringen vid konvertering till regelbaserad symbologi | [#46459](https://github.com/qgis/QGIS/issues/46459) | [PR #47081](https://github.com/qgis/QGIS/pull/47081) | [PR #47104](https://github.com/qgis/QGIS/pull/47104) |
| ”Spara alla stilar/Spara aktuell stil” visas först när dialogrutan för lageregenskaper stängts och öppnats igen | [#46596](https://github.com/qgis/QGIS/issues/46596) | [PR #47080](https://github.com/qgis/QGIS/pull/47080) | Olämpligt |
| Förbättrar textens läsbarhet med mörka teman | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47071](https://github.com/qgis/QGIS/pull/47071) | [PR #47074](https://github.com/qgis/QGIS/pull/47074) |
| Åtgärdar SQLite-fel vid start som orsakas av importlogiken för standardstilens databas | Ej rapporterat | [PR #47070](https://github.com/qgis/QGIS/pull/47070) | Olämpligt |
| Färgkontroller ändrar felaktigt färg när muspekaren hålls över dem | Ej rapporterat | [PR #47069](https://github.com/qgis/QGIS/pull/47069) | [PR #47077](https://github.com/qgis/QGIS/pull/47077) |
| Undvik fel i CRS-definitioner när alternativdialogrutan stängs | [#47014](https://github.com/qgis/QGIS/issues/47014) | [PR #47061](https://github.com/qgis/QGIS/pull/47061) | Ej tillämpligt |
| Åtgärdar varning om dubbelt registrerat kortkommando vid start | Ej rapporterat | [PR #46983](https://github.com/qgis/QGIS/pull/46983) | Olämpligt |
| Åtgärdar att mushjulshändelser fastnar vid rullning till nederkanten av områden | Ej rapporterat | [PR #46958](https://github.com/qgis/QGIS/pull/46958) | [PR #46987](https://github.com/qgis/QGIS/pull/46987) |
| Markera fler fall där ungefärliga transformationer är lämpliga så att varningar inte visas | [#45621](https://github.com/qgis/QGIS/issues/45621) | [PR #46957](https://github.com/qgis/QGIS/pull/46957) | [PR #46961](https://github.com/qgis/QGIS/pull/46961) |
| Åtgärdar krascher vid sparande av lagerstilar | [#46954](https://github.com/qgis/QGIS/issues/46954) | [PR #46955](https://github.com/qgis/QGIS/pull/46955) | Olämpligt |
| Åtgärdar verktyget för att sammanfoga objekt | Ej rapporterat | [PR #46924](https://github.com/qgis/QGIS/pull/46924) | Ej tillämpligt |
| \[mssql\] Åtgärda leverantören för databaslokaler som skiljer på stora och små bokstäver | [#46907](https://github.com/qgis/QGIS/issues/46907) | [PR #46923](https://github.com/qgis/QGIS/pull/46923) | [PR #46949](https://github.com/qgis/QGIS/pull/46949) |
| \[mssql\] Åtgärda infogning av objekt när primärnyckelns attributnamn innehåller specialtecken | [#42290](https://github.com/qgis/QGIS/issues/42290) | [PR #46876](https://github.com/qgis/QGIS/pull/46876) | [PR #46903](https://github.com/qgis/QGIS/pull/46903) |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Nyall Dawson](https://north-road.com/)
### Felrättningar av Damiano Lombardi
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Ändring för bakåtportering till 3.22 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdar #47089: Fel rotationspunkt i förhandsvisningen för verktyget Rotera etikett | [#47089](https://github.com/qgis/QGIS/issues/47089) | [PR #47124](https://github.com/qgis/QGIS/pull/47124) |  |

Dessa felrättningar finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://qgis.org/)

Felen rättades av [Damiano Lombardi](https://www.opengis.ch/)

{{<content-end >}}
