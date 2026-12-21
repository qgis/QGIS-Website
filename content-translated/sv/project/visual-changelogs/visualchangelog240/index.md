---
HasBanner: false
draft: false
releaseDate: '2014-06-27'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 2.4
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 2.4{#changelog24 }
Utgivningsdatum: 2014-06-27

Ändringslogg för nästa utgåva av QGIS, 2.4.0. Tyngdpunkten i denna utgåva ligger på finslipning och prestanda. Vi har lagt till många nya funktioner och gjort justeringar och förbättringar för att ge gränssnittet ett mer enhetligt och professionellt utseende och förhoppningsvis göra det enklare att använda. Kartutläggaren, som används för att skapa utskriftsklara kartor, har bearbetats ingående för att bli ett bättre verktyg för att skapa avancerade kartografiska produkter.

När nya funktioner läggs till i programvara kan också nya fel uppstå. Om du stöter på problem med denna utgåva kan du registrera dem [i QGIS felrapporteringssystem](http://hub.qgis.org).

Vi vill tacka utvecklare, dokumentationsskribenter, testare och alla andra som frivilligt lägger ned tid och arbete eller finansierar sådana insatser.

Vi i QGIS-gemenskapen hoppas att du uppskattar utgåvan! Om du vill bidra med tid, pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre, besök gärna [qgis.org](https://qgis.org) och hjälp till!

Slutligen vill vi tacka våra officiella sponsorer för det ovärderliga ekonomiska stöd de ger projektet:
- GULDSsponsor: [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- SILVERsponsor: [G.A.I.A. mbH, Tyskland](http://www.gaia-mbh.de/)
- Silversponsor: [Delstaten Vorarlberg, Österrike](http://www.vorarlberg.at/)
- Bronssponsor: [www.molitec.it, Italien](http://www.molitec.it/)
- Bronssponsor: [www.argusoft.de, Tyskland](http://www.argusoft.de)
- Bronssponsor: [www.openrunner.com, Frankrike](http://www.openrunner.com)
- Brons­sponsor: [www.eschenlaub.de, Tyskland](http://www.eschenlaub.de)

En aktuell förteckning över givare som lämnat stora och små ekonomiska bidrag till projektet finns i vår [givarlista](https://qgis.org/en/site/about/sponsorship.html#list-of-donors).

Om du vill ge ett bidrag eller sponsra projektet kan du läsa mer på vår [sponsringssida](https://qgis.org/en/site/about/sponsorship.html#sponsorship). QGIS är fri programvara och du har ingen skyldighet att bidra. Sponsring av QGIS hjälper oss att finansiera våra halvårliga utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättning.

{{<table-of-contents >}}
## Allmänt
### Funktion: Skapa bandnamn med NetCDF EXTRA_DIM
NetCDF tillhandahåller extra dimensionsinformation. Den ger metadata för varje band som kan användas för att förklara bandets namn. Banden i en NetCDF-fil kan till exempel representera temperaturen på ett visst djup. Det är enklare för användaren att välja ett band med djupinformation än att bara välja ett bandnummer.

![bild1](images/entries/becafd815f152b53503b33048beb8bc95cdfdaf6.webp)
### Funktion: Tillämpa skala och förskjutning på rasterdata
I vissa rasterdatakällor lagras data som heltal med en skala och en förskjutning i metadata. Skalan och förskjutningen kan användas för att få fram rätt data. QGIS tillämpar dem på rasterdata för att visa rätt information i teckenförklaringen, histogrammet och identifieringsresultaten.

![bild2](images/entries/9ec1681e4318f92a886405cf8215ec98068cf8ba.webp)
### Funktion: Snabb fältkalkylator i attributtabellen
Vi har en ny funktion för dem som arbetar med beräknade fält i vektorlagrens attributtabeller. Det nya snabbfältet för beräkning gör det enkelt att snabbt uppdatera värdena i en kolumn i attributtabellen.

![bild3](images/entries/386f372e4b7be45426a62005813c8d58a9a2cb43.webp)
### Funktion: Färgförhandsvisningslägen i layouten och på kartduken
QGIS 2.4 har fått stöd för förhandsvisning i gråskala och vid färgblindhet. Det gör att du kan se hur personer med färgblindhet uppfattar din kartografi och kartlayout, eller hur kartan ser ut vid utskrift i gråskala. Läs mer om funktionen [här](http://nyalldawson.net/2014/05/colour-blindness-and-grayscale-previews-in-qgis-2-4/).

![bild4](images/entries/d3d6193f1a37c8201c9be786ef798c5419eb4c79.webp)
### Funktion: QLR-lagerfiler för QGIS
Stöd har lagts till för QGIS-lagerdefinitionsfiler, eller QLR (se <http://nathanw.net/2014/03/12/qgis-qlr/>). En QLR-fil pekar på data och innehåller all information om stil och andra egenskaper. När du lägger till filen används dessa inställningar automatiskt. QLR gör det enkelt att lägga till samma lager i flera kartdokument med alla inställda egenskaper. Det fungerar med alla lager som stöds i QGIS, förutom särskilda insticksmodulslager.
### Funktion: Nya uttrycksfunktioner
Uttrycksbyggaren har fått några nya funktioner.
- begränsningsruta (bounds)
- begränsningsrutans bredd och höjd (bounds_width/bounds_height)
- minsta och största x- och y-koordinater (xmin/xmax/ymin/ymax)
- ny funktion för radbrytning av ord som returnerar en sträng bruten vid ett minsta eller största antal tecken

![bild5](images/entries/b8f4b0adf2c8f7ba8303f5aa6df8d2294a0b4c7b.webp)
### Funktion: Kopiera, klistra in och dra och släpp färger
Du kan nu kopiera, klistra in och dra och släppa färger mellan alla komponenter för färginmatning i QGIS. Läs mer om funktionen i [den här artikeln](http://nyalldawson.net/2014/05/colour-shortcuts-in-qgis-2-4/). Hexadecimala färgkoder och RGB-strängar kan också klistras in på färgknappar för att importera färger utifrån.

![bild6](images/entries/d2e1cdce5ed643c88f1630fa36b667e53ec8e4de.webp)
### Funktion: Flertrådad rendering
Den här funktionen är svår att visa rättvist på en skärmbild – QGIS stöder nu flertrådad rendering! När kartan ritas fördelar QGIS arbetet mellan alla kärnor i processorn, vilket gör processen effektivare och gränssnittet mer responsivt. Det innebär att du inte längre behöver vänta på att kartvyn ska uppdateras innan du kan panorera eller zooma igen. Kartan uppdateras också stegvis så att du tidigt kan se om den ligger rätt. Läs [den här artikeln](http://www.lutraconsulting.co.uk/casestudies/qgis-multi-threaded-rendering) för en närmare beskrivning av systemet. I QGIS inställningsdialog finns alternativ för att styra den flertrådade renderingen.

![bild7](images/entries/ebcacf7c2623f7ea3e87c929d77bfe4113c75549.webp)
## Etikettering
### Funktion: Etikettera objekt flera gånger
Långa linjer, till exempel höjdkurvor och vägar, kan nu etiketteras upprepade gånger med jämna mellanrum. Du kan ange intervallet i millimeter eller kartenheter. Vid utgivningen finns fortfarande ett problem med inställningen \"Sammanfoga sammanhängande linjer för att undvika dubbletter\".

![bild8](images/entries/4b996cdf33f0d18a5266e6b6053ab88d4dca9372.webp)
## Kartlayout
### Funktion: Förbättrade bildobjekt i utskriftslayouten
Bildobjektet i kartutläggaren fungerar nu med atlasen. Du kan använda ett **uttryck för att ange vilken bild** som ska visas på varje atlassida. Du kan också ställa in **storleksändringsläget** (zooma, beskära, sträcka osv.) för bilden i förhållande till ramen. Med den nya objektegenskapen **placering** kan du även ange bildens placering i ramen.

![bild9](images/entries/59c029be33ba4cbdf7fb48879350e699cf5f9897.webp)
### Funktion: Fördefinierade skalor för atlaskartor
För kartobjekt i atlasen kan du nu ange läget för fördefinierade skalor. Då används den skala som passar bäst ur listan i projektegenskaperna. Konfigurera skalorna under Projekt -> Projektegenskaper -> Allmänt -> Projektskalor.

![bild10](images/entries/45aa708b7c1ba7dd42bd71e3ee293349262853f7.webp)
### Funktion: Förbättrade attributtabeller i utskriftslayouten
Vi har förbättrat möjligheterna att visa tabeller i utskriftslayouterna:
- Det går nu att ändra kolumnernas ordning i en tabell
- Stöd för uttrycksbaserade kolumner har lagts till
- Du kan nu ange justeringen för enskilda tabellkolumner och för tabellens rubrikceller
- Tabellinnehållet kan filtreras med ett uttryck

![bild11](images/entries/e39937a4b6533c14856b12d4a1064425eac52a31.webp)
### Funktion: Allmänna förbättringar av utskriftslayouten
Kartlayouten har fått flera tillägg som förenklar arbetet:
- Knapp för att visa kartobjektets aktuella utbredning på huvudkartduken
- Möjlighet att exportera SVG-bilder med lager från utskriftslayouten
- Ange sammanfognings- och ändstil för skalstockar
- Stöd för att ange sammanfogningsstil för objektramar

![bild12](images/entries/cff24f3259e286e405ca13c94fcf5e19dbe98c64.webp)
### Funktion: Förbättrade HTML-ramar
HTML-ramarna i kartutläggaren har förbättrats. Den nya knappen **Lägg till ram** kan användas för att manuellt skapa flera länkade ramar. Vi har också förbättrat sidbrytningslogiken så att sidbrytningar mer sällan skär genom textrader när HTML-ramar sidindelas.

![bild13](images/entries/792d6c3cfc682d2132caec8b6be0ce30c855e39f.webp)
## Insticksmoduler
### Funktion: Insticksmodulen MetaSearch Catalogue Client
MetaSearch är en QGIS-insticksmodul för att arbeta med metadatakatalogtjänster och stöder OGC-standarden Catalogue Service for the Web (CSW). Insticksmodulen ger ett enkelt och intuitivt gränssnitt för att söka i metadatakataloger direkt i QGIS och följer nu med QGIS som standard.

![bild14](images/entries/a80155cfd652a9e83c5f2564e371357a92ae115f.webp)
## Symbolik
### Funktion: Fyllningsstilen formgradient
QGIS 2.4 har fått en ny renderare för formtoning. Den fyller polygoner med en toning som sträcker sig från kanten in mot polygonens inre. Läs mer om **formtoning** [här](http://nyalldawson.net/2014/06/shapeburst-fill-styles-in-qgis-2-4/?utm_source=rss&utm_medium=rss&utm_campaign=shapeburst-fill-styles-in-qgis-2-4).

![bild15](images/entries/1d85daf70119e7a58d5ef18ae5a0ac2daf18ff4f.webp)
### Funktion: Alternativ för att förskjuta markörlinjens placering
När du använder en markörlinje längs en linje eller polygongräns kan du nu ange en **förskjutning** så att markörlinjen börjar på ett bestämt avstånd från linjens början. I lägena \"första vertex\" och \"sista vertex\" styr förskjutningen hur långt från vertexen längs linjen markören placeras.

![bild16](images/entries/884f1735cee30abc7024f6fc21756b8609770173.webp)
### Funktion: Ny renderare för inverterade polygoner
En ny renderare för polygonobjekt gör att du kan styla allt **utanför** polygonerna. Det är användbart för att framhäva områden eller skapa kartografiska masker. Tillsammans med den nya formtoningsstilen kan du skapa resultat som det som visas i bilden.

**Obs!** Den nya versionen av insticksmodulen mask gör det enkelt att skapa masklager från det aktuella urvalet, etikettera objekt enbart i dessa områden och generera en automatisk mask när atlaskartor skapas.

![bild17](images/entries/b58dd06d363524d112de7a40748f599730c4276e.webp)
### Funktion: Spara och hämta stilar för SpatiaLite-lager
I föregående version gick det att spara stilar för Postgres-lager. Nu går det även för SpatiaLite-lager. Du kan lagra flera stilar i en SpatiaLite-databas, vilket förenklar delning av data och deras presentation. En videohandledning finns på <http://pvanb.wordpress.com/2014/05/15/saving-layer-styles-to-your-spatialite-database/>

![bild18](images/entries/b52c9d3fab8a6281c0e8869702328521a2445994.webp)

{{<content-end >}}
