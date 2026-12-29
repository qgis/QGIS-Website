---
HasBanner: false
draft: false
releaseDate: '2014-02-22'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.2
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.2{#changelog22 }
Utgivningsdatum: 2014-02-22

Ändringslogg för nästa utgåva av QGIS, 2.2.0. Tyngdpunkten i denna utgåva ligger på finslipning och prestanda. Vi har lagt till många nya funktioner och gjort justeringar och förbättringar för att ge gränssnittet ett mer enhetligt och professionellt utseende och förhoppningsvis göra det enklare att använda. Kartutläggaren, som används för att skapa utskriftsklara kartor, har bearbetats ingående för att bli ett bättre verktyg för att skapa avancerade kartografiska produkter.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

Vi vill tacka utvecklare, dokumentationsskribenter, testare och alla andra som frivilligt lägger ned tid och arbete eller finansierar sådana insatser.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Slutligen vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
- GULDsponsor: [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- SILVERsponsor: [G.A.I.A. mbH, Tyskland](http://www.gaia-mbh.de/)
- Silversponsor: [Förbundslandet Vorarlberg, Österrike](http://www.vorarlberg.at/)
- Bronssponsor: [www.molitec.it, Italien](http://www.molitec.it/)
- Bronssponsor: [www.argusoft.de, Tyskland](http://www.argusoft.de)

En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors).

Om du vill ge ett bidrag eller sponsra projektet kan du läsa mer på vår [sponsorsida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). QGIS är fri programvara och du har ingen skyldighet att bidra. Sponsring av QGIS hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning.

{{<table-of-contents >}}
## Program- och projektalternativ
### Funktion: Stöd för mätning i nautiska mil
För alla sjöfarare går det nu att mäta avstånd i nautiska mil. Aktivera detta i alternativpanelen `Inställningar -> Alternativ -> Kartverktyg`.

![bild1](images/entries/e1115ca7d43ec24fceaee93f976848583148724f.webp)
## Dataleverantörer
### Funktion: Stöd för en-till-många-relationer
I denna utgåva går det att definiera 1:n-relationer. Relationerna definieras i dialogrutan för projektegenskaper. När det finns relationer för ett lager visas de relaterade entiteterna i en ny gränssnittskomponent i formulärvyn, till exempel när du identifierar ett objekt och öppnar dess formulär. Det är ett kraftfullt sätt att exempelvis visa inspektionshistoriken för en ledningssträcka eller ett vägavsnitt. Läs mer om relationsstödet [här](http://blog.vitu.ch/10112013-1201/qgis-relations).

![bild2](images/entries/0e5e0d1b9dfafe9d64dd5b79866877980f03d099.webp)
### Funktion: Verktyg för DXF-export
Ett nytt verktyg för att exportera DXF-filer har lagts till på menyn `Projekt`

![bild3](images/entries/452e7692b5b8d2704b4d31067265eb71986d969f.webp)
### Funktion: Klistra in som nytt vektorlager
Det är vanligt i GIS att göra ett delurval och sedan skapa ett nytt lager från urvalet. I QGIS kan du redan använda `spara urval som` för att spara ett lager från ditt urval. Nu kan du även skapa en ny fil eller ett minneslager från innehållet i urklipp. Markera några objekt, kopiera dem till urklipp och välj sedan `Redigera -> Klistra in objekt som` och antingen `Nytt vektorlager` eller `Nytt minneslager` i undermenyn. Det fina med den nya funktionen är att du också kan klistra in objekt i Well Known Text-format (WKT) från en annan app som ett nytt lager i QGIS.

![bild4](images/entries/636db14446809f9e284013113a7b881868591ed3.webp)
### Funktion: WMS-teckenförklaring i innehållsförteckningen och utskriftslayouten
Före QGIS 2.2 kunde WMS-datakällan inte visa någon teckenförklaring i lagerlistan. Inte heller i kartutläggaren kunde någon teckenförklaring visas. QGIS 2.2 löser båda problemen.

Om du klickar på lagrets teckenförklaring öppnas en ram med teckenförklaringen i full upplösning. Den visar sammanhangsberoende information utifrån aktuell skala. WMS-teckenförklaringen visas bara om WMS-servern stöder GetLegendGraphic. Upplösningen kan ändras i alternativen för kartvy och teckenförklaring.

![bild5](images/entries/6e7cd4849824a802558c0e029f605145d5c885aa.webp)
## Digitalisering
### Funktion: Digitaliseringsverktyg för att fylla ringar
Det nya verktyget skär ut hål i polygoner och fyller dem automatiskt med nya objekt. Om du håller ned `Ctrl` när du slutför objektet hämtas attributen från det överordnade objektet.

![bild6](images/entries/a8c671765578b660cb5d33cca51efa66ecdb17a4.webp)
## Allmänt
### Funktion: Spara senaste uttrycken
Uttrycksbyggaren minns nu de 20 senast använda uttrycken.

![bild7](images/entries/90a6b4d181fb2dc7699402d17c1f31522c4f3409.webp)
### Funktion: Klistra in WKT från urklipp
QGIS kan nu klistra in och skapa ett nytt objekt utifrån WKT i urklipp. Kopiera helt enkelt WKT och klistra in det i ett redigerbart lager. Du kan också skapa ett nytt lager genom att välja `Redigera -> Klistra in som -> Nytt minneslager`
## Kartlayout
### Funktion: Förbättrad zebrarand runt kartan
Du kan nu ange färgerna för kartobjektets `Zebra`-ram i utskriftslayouten.

![bild8](images/entries/682c36e3ac96b491e2e0a99a7ff9d94b9e0dc4e5.webp)
### Funktion: Stöd för rotation av element
Alla typer av element i kartutläggaren kan nu roteras, däribland skalstockar, tabeller och teckenförklaringar. Du kan till exempel rotera en etikett i layouten så att den passar bättre i sidlayouten, som i bilden. Storleksändring av roterade element har också förbättrats.

![bild9](images/entries/700e0999552bc2e2bb2cef86ed14240b05f1da4e.webp)
### Funktion: Skala i utskriftslayouten och förbättrade linjaler
Linjalerna har fått ett förbättrat utseende med justerad skalningslogik för skalor, finare gradering och roterad text på de lodräta linjalerna. Det finns också en ny åtgärd i kartutläggaren för att dölja och visa linjalerna. Med det nya verktyget `Zooma till 100%` i verktygsfältet kan du snabbt visa sidan i skala 1:1. Du kan nu också snabbt ändra sidskalan med en ny kombinationsruta i statusfältet. En ny indikator visar markörens exakta pixelposition. Knapparna `Stäng` och `Hjälp` har tagits bort från nederkanten av kartutläggarens fönster för att ge layoutarbetet så mycket skärmutrymme som möjligt.

![bild10](images/entries/8b148acf4ef24204b42f14ee7cec43d57c87911a.webp)
### Funktion: Skapa världsfil
Nu kan du skapa georefererade kartor i kartutläggaren. Välj rätt kartelement på fliken `Layout` och exportera sedan kartan som en PNG-fil. En tillhörande världsfil skapas, så att du kan läsa in den exporterade layouten som ett rasterlager i QGIS.

![bild11](images/entries/d5887511afbe8379f9e240c3763f6b68766cac88.webp)
### Funktion: Arbeta med flera objekt
Det går nu att flytta och ändra storlek på flera element samtidigt. Håll ned Skift när du ändrar storlek för att behålla elementets proportioner eller Ctrl för att ändra storleken från mitten. Kortkommandona gäller även när du flyttar element. Med Skift nedtryckt begränsas förflyttningen till vågrätt eller lodrätt läge och med Ctrl nedtryckt inaktiveras snäppning tillfälligt. Du kan också hålla ned Skift och trycka på en piltangent för att flytta alla markerade element ett längre steg.
### Funktion: Förbättringar av atlasen
Du kan nu förhandsvisa de enskilda sidorna i kartatlasen som skapas i kartutläggaren. I atlasens förhandsvisningsläge kan du skriva ut eller exportera den aktuella sidan utan att behandla hela atlasen. Du kan också justera kartans utbredning eller skala för varje objekt när du förhandsvisar sidan. Atlasens kartinställningar har flyttats från atlaspanelen till panelen med kartans egenskaper, så att atlasen nu kan styra flera kartor. Ett nytt alternativ centrerar automatiskt en översiktskarta, vilket är användbart när du skapar atlasbaserade kartor. Mer sammanhangsinformation finns nu tillgänglig så att du kan anpassa symboliken efter om objektet är det aktuella atlasobjektet. Läs mer i [den här artikeln](http://nathanw.net/2013/12/02/waiting-for-qgis-22-highlighting-current-atlas-feature/).

![bild12](images/entries/fe668e5f257efec81db855a91fc7d6febc221261.webp)
### Funktion: Förbättrad objektmarkering
Du kan nu markera flera element genom att dra en ruta runt dem. Det finns kortkommandon för att lägga till i urvalet (håll ned Skift medan du drar), ta bort från urvalet (håll ned Ctrl medan du drar) och växla till läget \"inuti\" (håll ned Alt medan du drar). Om du Skift-klickar på ett redan markerat element tas det bort från urvalet. Det finns också kortkommandon och menyalternativ för att markera alla element, rensa urvalet och invertera det. Du kan även markera element som döljs under andra element genom att Ctrl-klicka på ett element eller välja \"Markera nästa element ovanför/nedanför\" på den nya menyn Redigera i kartutläggaren.
### Funktion: Bättre navigering i layouter
QGIS 2.2 innehåller många förbättringar som gör det enklare att navigera i layouter. Du kan nu zooma in och ut med mushjulet. Ett särskilt panoreringsverktyg låter dig dra layouten, och du kan växla direkt till panorering genom att hålla ned blanksteg eller musens mittknapp. Ett nytt zoomverktyg låter dig zooma exakt till ett visst område i layouten. Du kan också när som helst växla till zoomläge genom att hålla ned Ctrl och blanksteg och rita ett zoomområde i layouten.
### Funktion: Förbättrad stilhantering för sidor och former
Du kan nu styra layoutens bakgrund med alla alternativ för symbolik i QGIS. Det går att exportera layouter med genomskinlig eller delvis genomskinlig bakgrund. Formelement som rektanglar, trianglar och ellipser kan också formges med samma alternativ som polygonlager. Du kan till och med styra sidbakgrunden eller formerna med datadefinierade inställningar utifrån det aktuella atlasobjektet! Det finns också ett nytt alternativ för att avrunda rektanglarnas hörn.
## QGIS Server
### Funktion: WCS-stöd i QGIS Server
QGIS Server stöder redan standarderna Web Map Service (WMS version 1.3.0 och 1.1.1), Web Feature Service (WFS version 1.0.0) och Web Feature Service med transaktioner (WFS-T). I denna utgåva av QGIS kan du även tillhandahålla rasterlager enligt standarden Web Coverage Service (WCS version 1.0.0).

![bild13](images/entries/b93abbe00e7a32ffb06144ac839619ab50521e5c.webp)
## Symbolik
### Funktion: Stöd för gradientfyllning
Med den nya toningsfyllningen kan du skapa ännu bättre kartografi. Funktionen har många alternativ som ger stor frihet när du använder toningar i dina objekt. Bland alternativen finns:
- Fyllning med två färger eller färggradient
- Gradienternas ursprung i kartduken eller objektet
- Gradienter med ursprung i ett objekts centroid
- Koniska, linjära och radiella gradienttyper
- Datadefinierade alternativ (uttryck eller tabellkolumn) för alla gradientegenskaper.

Läs mer om hur du använder toningsfyllningar [här](http://nyalldawson.net/2014/01/waiting-for-qgis-2-2-gradient-fills/).

![bild14](images/entries/7c4cb6c7ce981ca88b27cd2ae55bc4e503a1234f.webp)
### Funktion: Etikettstöd för palettraster
För raster med en fast färgpalett, som en marktäckekarta, kan du nu ange kategorietiketter som visas i kartans och kartutläggarens teckenförklaringar.

![bild15](images/entries/232d60f2aa3accb19eb4da3a08b75ad4c15d068a.webp)
### Funktion: Färggradienter kan inverteras
Ett nytt alternativ i dialogrutorna för symbologi med färggradienter låter dig invertera gradienten när den skapas.

![bild16](images/entries/3b1e65705f751bb468cc6495267633d613edbe34.webp)
### Funktion: Kopiera och klistra in i regelbaserad rendering
I den regelbaserade renderaren kan du nu högerklicka på en regel och kopiera och klistra in den som en ny regel.

![bild17](images/entries/8e69ef57ed6ae838e813d798312d7d1e39913749.webp)
### Funktion: Generalisera objekt direkt
QGIS 2.2 har stöd för att generalisera objekt vid rendering. Det kan minska renderingstiden när många komplexa objekt ritas i liten skala. Funktionen kan aktiveras eller inaktiveras i lageregenskaperna. Det finns också en ny global inställning som aktiverar generalisering som standard för nya lager. **Obs!** Generalisering kan i vissa fall ge artefakter i det renderade resultatet, till exempel smala springor mellan polygoner och felaktig rendering med förskjutna symbollager.

![bild18](images/entries/baa801841f58883d93d0ea6ecb5363da963e4ee2.webp)
### Funktion: Ankarpunkter kan anges för markörlager
När du definierar symbolik med markörlager, till exempel ett punktlager med SVG-markörer, kan du nu ange vilken del av bilden som ska motsvara \"ankarpunkten\". Du kan till exempel ange att bildens nedre vänstra hörn ska sammanfalla med objektets position. Med `datadefinierade egenskaper` kan du också ställa in egenskapen vid rendering utifrån ett attribut i lagrets datatabell eller ett valfritt uttryck.

![bild19](images/entries/ecac63dad2e0da0702b2fe5bc361d68f0c0c6a0f.webp)
### Funktion: Tematiska kartor baserade på uttryck
Kategoriserade och graderade temakartor kan nu skapas utifrån resultatet av ett uttryck. I dialogrutan med vektorlagrets egenskaper har attributväljaren fått en uttrycksbyggare. Du behöver därför inte längre skriva klassificeringsattributet till en ny kolumn i attributtabellen när det består av flera fält eller en formel.

![bild20](images/entries/cc5cad88da77d1868e394a115606f4b1e6ee8c29.webp)
### Funktion: Uttrycksstöd för storlek och attribut i symboldiagram
Du kan nu använda ett uttryck för att ange storlek och attribut för diagram i QGIS. Läs mer i [Pull 1039](https://github.com/qgis/QGIS/pull/1039)

![bild21](images/entries/547b5058efeca906c00ee65ee2504f2669ff52f9.webp)
### Funktion: Annars-regel i regelbaserad rendering
Den regelbaserade renderaren stöder nu en ELSE-regel som körs när ingen annan regel på samma nivå matchar. Else-regler kan kapslas precis som andra regler.

Ett exempel kan vara:

| `type = 'water' (grå stil)` | `ELSE (röd stil)`

![bild22](images/entries/4c38bdd63e64274d22e6a57a6541920ed47bc4be.webp)
### Funktion: Stöd för inre polygonkonturer
Det finns nu stöd för att begränsa polygonsträck till polygonens insida så att de inte går över i en angränsande polygon.

Mer information om funktionen finns i [den andra delen av artikeln](http://nyalldawson.net/2014/01/qgis-two-neat-features-in-2-2/).

![bild23](images/entries/81597f0bc2b848fe39e078a2684c57d44fbda79d.webp)
## Användargränssnitt
### Funktion: Förbättrade egenskapsdialoger
Huvudmenyerna i alla våra egenskapsdialogrutor har fått ett modernare utseende med en inverterad färg på sidofältet. Ändringen är rent visuell men bör göra det lättare att se var i dialogrutan du befinner dig.

![bild24](images/entries/9d817847f89a3ea7836f86ddff3317040543a78f.webp)
### Funktion: Förbättrad uttrycksdialog
Vi har justerat uttrycksdialogen. Avancerade användare kan nu dölja operatorknapparna. Det finns också avdelare mellan funktionslistan och funktionshjälpen samt mellan uttrycket och funktionslistan. Se [den ursprungliga pull-begäran](https://github.com/qgis/QGIS/pull/1073) för detaljer.

![bild25](images/entries/150ae30a6d905e008131c28e4befe862f1bf8ed6.webp)
### Funktion: Nya kortkommandon
Vi har uppdaterat kortkommandona i QGIS för att göra återkommande uppgifter effektivare.
- `Ctrl+D` – Ta bort markerade lager i innehållsförteckningen
- `>` – Markera nästa hörn med nodverktyget
- `<` – Markera föregående vertex när nodverktyget används
- `Delete` eller `Backspace` – ta bort markerade objekt (åtgärden kan ångras) eller ett hörn med nodverktyget.
- `F5` uppdaterar kartduken (i stället för Ctrl+R)

Se även [Ärende 9094](http://hub.qgis.org/issues/9094) och [Pull request 1010](https://github.com/qgis/QGIS/pull/1010) för mer information.

![bild26](images/entries/e8766bfccf2da60b09acde28f5d766eb3d76cec9.webp)

{{<content-end >}}
