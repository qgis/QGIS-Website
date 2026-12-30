---
draft: false
sidebar: true
subtitle: ''
title: Vanliga frågor
type: page

---
{{<content-start >}}
# Vanliga frågor
Här samlar vi svar på frågor som ofta återkommer.
## Användarfrågor
### Nedladdningsproblem
Om inget verkar hända när du försöker hämta QGIS bör du titta i webbläsarens hämtningshanterare. Den visas vanligen som en ikon med en pil, ett stoppur eller ett cirkeldiagram i webbläsarfönstrets övre högra hörn. Klicka på ikonen för att se hur hämtningen fortskrider eller för att avbryta den. Normalt frågar webbläsaren först var filen ska sparas i en fildialogruta, och sedan behöver du vänta tills hämtningen är klar. Installationspaketen för QGIS kan vara stora beroende på operativsystem, så du kan behöva ha tålamod. Storleken kan variera från flera hundra megabyte till ibland mer än en gigabyte, exempelvis för MSI-paket till MS Windows. Beroende på din anslutningshastighet och belastningen på QGIS-servern kan hämtningen ta från flera minuter till flera timmar.
### Måste jag donera för att hämta QGIS?
Det är en missuppfattning som vi hör ibland, men det stämmer inte. Att donera till QGIS är frivilligt. Efter hämtningen av QGIS visas ett meddelande om att du kan donera. Du kan dock klicka på ”Close this message” och fortsätta hämtningen utan problem. Vi vill att QGIS ska vara tillgängligt för alla oavsett ekonomisk situation. Om du använder QGIS för första gången rekommenderar vi att du först hämtar, installerar och testar QGIS för att se om programmet passar dina uppgifter. Först om du tycker om QGIS och det ger stor hjälp i din verksamhet, dina uppgifter eller processer bör du överväga att donera eller bli stödmedlem.
### Hur ställer jag en QGIS-fråga?
Om du tänker ställa en QGIS-relaterad fråga via [e-postlistorna]({{< ref "community/organisation/mailinglists" >}}), ange tillräckligt med information för att andra lätt ska förstå problemet. Utan en tydlig och precis fråga är det svårt att svara, och det kan ta onödigt lång tid om svaret blir en motfråga. Du kan ange exempelvis:
- helst en beskrivande ämnesrad för ditt mejl
- exakt vilken QGIS-version du använde vid tillfället
- vad du förväntar dig att få
- vad du har försökt och vilket resultat du fick, om relevant
- om frågan gäller något som är trasigt kan du också ange
  - exakt vilket fel som uppstår, gärna en skärmbild, anropsstack eller kopia av feltexten
  - vilket operativsystem och vilken version du använder
  - hur du installerade det, exempelvis osgeo4w, fristående installationsprogram eller eget bygge
  - när det slutade fungera, exempelvis efter ominstallation, ny installation, systemuppdatering eller projektändringar

Tänk på att ju tydligare din fråga är, desto snabbare och mer precist kan du få svar.

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Om en funktion inte fungerar kan du titta i [QGIS ärendehanterare](https://github.com/qgis/QGIS/issues) innan du skriver till listan. Mer information finns under [felrapportering]({{< ref "resources/support/bug-reporting" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}
### Hur väljs namnen på QGIS-utgåvor?
Efter ett lyckat utvecklarmöte i Zürich i Schweiz bestämde vi att nästa utgåva skulle få ett namn med anknytning till mötet. Sedan dess har alla utgåvor fått namn efter platser där utvecklarmöten hållits.
### Kan jag öppna ECW-filer med QGIS?
ECW är ett proprietärt filformat. Läs deras [licenssida](https://supportsi.hexagon.com/s/article/License-for-reading-or-writing-ECW-in-third-party-software) för att förstå hur du får använda det. Läs också [GDAL-dokumentationen](https://gdal.org/en/stable/drivers/raster/ecw.html#creation-options-1) om hur licensierade funktioner aktiveras om du har en betald ECW-version. Stöd för ECW ingår som standard inte i alla QGIS-binärversioner eller på alla plattformar.

**Plattformsspecifika kommentarer:**

***Windows***: Om du använder Windows och har hämtat **offlineinstallationsprogrammen** (via knapparna **Long Term Version for Windows ({{< param "ltrversion" >}} {{< param "ltrnote" >}})** och **Latest Version for Windows ({{< param "version" >}})**) ingår lässtöd för ECW som standard.

Om du använder **OSGeo4W Network Installer** installeras ECW-stöd som standard när du väljer expressinstallationen. Om du väljer komponenter manuellt måste du uttryckligen aktivera paketet `gdal-ecw` för att få stöd för ECW.

***macOS***: Om du använder macOS kan du hämta DMG-filen från [QGIS Downloads](https://qgis.org/download/). Den innehåller ECW-stöd som standard.

***Linux***: QGIS-binärfilerna för de flesta Linuxdistributioner innehåller som standard *inte* stöd för ECW. Du kan dock hitta diskussioner och lösningar för att lägga till stödet i olika källor.

För Ubuntu kan du exempelvis titta på följande resurser:
- [GitHub – GDAL: Hur öppnar man ECW-kartor i QGIS 3.22?](https://github.com/OSGeo/gdal/issues/8239)
- [Reddit – QGIS: Problem med att läsa in en ECW-fil i Ubuntu (Linux)](https://www.reddit.com/r/QGIS/comments/icw98f/problem_loading_ecw_file_in_ubuntu_linux/?rdt=54968)
- [GIS Stack Exchange: Installera QGIS med ECW-stöd på Ubuntu 20.04](https://gis.stackexchange.com/questions/429214/installing-qgis-with-ecw-support-on-ubuntu-20-04/434980#434980).

### Hur får jag ett VPAT-, HECVAT- eller annat amerikanskt formulär eller information om efterlevnad?
Kontakta den amerikanska användargruppen som arbetar med dessa frågor. Mer information och kontaktuppgifter finns på https://www.qgis-us.org
## Utvecklarfrågor
### Kan jag kompilera QGIS själv?
Ja, det går att kompilera QGIS från källkod oavsett operativsystem (Windows, macOS, Linux). Läs [Bygg QGIS från källkod](https://github.com/qgis/QGIS/blob/master/INSTALL.md)
## Citeringsinformation
### Hur citerar man QGIS?
Om du behöver citera QGIS i ditt arbete eller en uppgift kan du använda den citeringsstil som passar bäst:

Här finns några alternativ för att citera QGIS-projektet som helhet, en viss QGIS-version eller QGIS-dokumentationen för att möjliggöra reproducerbarhet:

**QGIS som ett fortlöpande programvaruprojekt, oberoende av en viss utgåva, med digital objektidentifierare (koncept-DOI)**

Använd koncept-DOI:n [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6139224.svg)](https://doi.org/10.5281/zenodo.6139224) när du
- hänvisar till QGIS-programvaran i allmänhet, exempelvis i inledningar eller bakgrundsavsnitt
- beskriver arbetsflöden där den exakta versionen saknar betydelse
- citerar QGIS som ett långsiktigt forskningsverktyg eller en infrastruktur

Koncept-DOI:n leder alltid till den senaste QGIS-versionen och ger en beständig referens till programvaruprojektet över tid.

**Specifika QGIS-utgåvor med digital objektidentifierare (versions-DOI)**

Varje QGIS-utgåva sedan 3.22.4 (2022) har en egen versions-DOI som identifierar en exakt arkiverad ögonblicksbild av programvaran, exempelvis en viss utgåva. Alla versions-DOI är kopplade till QGIS-projektets koncept-DOI.

Se QGIS sida på Zenodo ([QGIS Zenodo Landing Page](https://zenodo.org/search?q=parent.id%3A6139224&f=allversions%3Atrue&l=list&p=1&s=10&sort=version)) för alla enskilda versions-DOI.
- QGIS 4.0.0 [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18889261.svg)](https://doi.org/10.5281/zenodo.18889261)
- QGIS 3.44 LTR [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15705458.svg)](https://doi.org/10.5281/zenodo.15705458)

**Citera QGIS-projektet i allmänhet**

QGIS.org, {{< yeartag >}}. QGIS Geographic Information System. QGIS Association. http://www.qgis.org

**Citera QGIS utvecklarhandbok**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System Developers Manual. QGIS Association. Electronic document: {{< param-link "devcite" >}}

**Citera QGIS installationsguide**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System Installation Guide. QGIS Association. Electronic document: https://github.com/qgis/QGIS/blob/master/INSTALL.md

**Citera QGIS användarhandbok**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System User Guide. QGIS Association. Electronic document: {{< param-link "userguidecite" >}}

**Citera QGIS Server-dokumentationen**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System API Documentation. QGIS Association. Electronic document: {{< param-link "servercite" >}}

**Citera dokumentationen av QGIS API**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System API Documentation. QGIS Association. Electronic document: {{< param-link "apicite" >}}

**Föredraget format:** [BibTeX](https://en.wikipedia.org/wiki/BibTeX)

Exempel på en BibTeX-post:
```
@Manual{QGIS_software,
  title = {QGIS Geographic Information System},
  author = {{QGIS Development Team}},
  organization = {QGIS Association},
  year = {{{< yeartag >}}},
  url = {https://www.qgis.org},
}
```
**Citera QGIS-artikeln i Patterns**
```
@article{graser2025,
  title = {The QGIS project: Spatial without compromise},
  journal = {Patterns},
  volume = {6},
  number = {7},
  pages = {101265},
  year = {2025},
  issn = {2666-3899},
  doi = {https://doi.org/10.1016/j.patter.2025.101265},
  url = {https://www.sciencedirect.com/science/article/pii/S2666389925001138},
  author = {Anita Graser and Tim Sutton and Marco Bernasocchi}
}
```
### Jag skapade en karta med QGIS, måste jag nämna QGIS?
Det finns inget krav på att nämna QGIS för kartor som skapats med programmet. Du får förstås gärna lägga till en upplysning om att kartan skapades med QGIS. ”Skapad med QGIS” eller ”Kartan skapades med QGIS, fri programvara med öppen källkod” är bra exempel på sådana upplysningar.

{{<rich-box-start icon="✋" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Skriv inte ©QGIS eftersom QGIS inte har upphovsrätten till ditt arbete.

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<content-end >}}
