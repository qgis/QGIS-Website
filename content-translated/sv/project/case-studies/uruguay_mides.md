---
HasBanner: false
archived: true
date: 2016-03-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/uruguay_mides1.png
title: Användning av QGIS vid Uruguays ministerium för social utveckling (MIDES)
type: case-study

---
{{<content-start >}}
# Användning av QGIS vid Uruguays ministerium för social utveckling (MIDES)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 mars 2016</span>
</p>

## Introduktion
Uruguays ministerium för social utveckling ([MIDES,](http://www.mides.gub.uy/innovaportal/v/4376/3/innova.front/mision) efter den spanska förkortningen) ansvarar för den nationella socialpolitiken. MIDES ansvarar också för att samordna, sammanföra, följa upp, övervaka och utvärdera planer, program och projekt inom sina ansvarsområden, både sektorsvis och geografiskt, i syfte att befästa en progressiv och omfördelande socialpolitik.

Den nationella avdelningen för utvärdering och uppföljning ([DINEM](http://dinem.mides.gub.uy/innovaportal/v/25948/11/innova.front/mision-y-cometidos)) är en del av MIDES och ansvarar för att övervaka och utvärdera planer, program, insatser, stödåtgärder och sociala projekt i hela landet. DINEM tar också fram och förvaltar den information som behövs för att förbättra deras utformning och genomförande.

[DINEM:s geografiska avdelning](http://dinem.mides.gub.uy/innovaportal/v/25507/11/innova.front/departamento-de-geografia) ansvarar för att ta fram, förvalta och analysera geografisk information.
## QGIS vid DINEM:s geografiavdelning
Sedan den geografiska avdelningen etablerades 2012 har vi försökt införliva program med öppen källkod i vårt arbete. Det gäller särskilt samordningen av ett omfattande fältarbete med omkring 40 000 årliga besök hos socialt utsatta hushåll i hela landet. Målet var att skapa en heltäckande georefererad databas över målgruppens hushåll för att förbättra genomförandet av socialpolitiken. Uppgifter samlades särskilt in för att förbättra räckvidden för program för ekonomiska transfereringar ([”Asignaciones Familiares – Plan de Equidad”](https://www.bps.gub.uy/3540/plan-de-equidad.html) och [”Tarjeta Uruguay Social”](http://www.mides.gub.uy/innovaportal/v/55480/3/innova.front/tarjeta-uruguay-social-tus)). Enkäten omfattade sociala aspekter, boendeförhållanden och miljöaspekter.

Logistiken kring fältarbetet krävde statistiska program för att hantera databasen, tillsammans med intensiv användning av GIS för att organisera fältbesöken och georeferera insamlade data.

<figure>
<img src="../images/uruguay_mides1.png" class="align-center" alt="uruguay_mides1.png" />
<figcaption>QGIS i arbete: identifiering av hus i informella bosättningar inför fältbesök</figcaption>
</figure>


När arbetet inleddes användes proprietär programvara, men arbetsuppgifternas utveckling gjorde det efter hand nödvändigt att gå över till program med öppen källkod. När hela processen blev mer datoriserad, med en arbetsflödesmotor och en geodatabas i PostGIS, fick licenskraven och fördelarna med fri programvara och öppen källkod oss att byta. Allteftersom QGIS förbättrades med färre fel och fler funktioner kunde vi tillgodose våra behov med det. Verktygen kring PostGIS gjorde det möjligt för arbetsgruppen att snabbt samordna det dagliga fältarbetet och därefter analysera de data som samlats in, kort efter insamlingen och digitaliseringen.

<figure>
<img src="../images/uruguay_mides2.png" class="align-center" alt="uruguay_mides2.png" />
<figcaption>QGIS i arbete: över Montevideo, Uruguays huvudstad och folkrikaste stad, visas ett PostGIS-lager med planerade besök, främst hos socialt utsatta hushåll i stadens utkanter.</figcaption>
</figure>


Utöver informationshantering och fältarbete använder vi ständigt QGIS geografiska verktyg för tematisk kartläggning och rumslig analys. Vi analyserar både data från fältarbetet och information från andra program inom ministeriet, ofta också till stöd för projekt mellan institutioner. Med [”qgis2web”](https://plugins.qgis.org/plugins/qgis2web/) kunde vi skapa interaktiva kartor, som har blivit det främsta sättet att förmedla resultaten av sådana undersökningar. De gör det möjligt för personal vid andra program och myndigheter att enkelt och effektivt hantera större informationsmängder än med en samling statiska kartor, även när de inte är vana vid att läsa rumsliga data.
## Slutsats
QGIS har blivit ett grundläggande verktyg för DINEM:s geografiska avdelning. Det fungerar mycket bra med stora filer och tillsammans med PostGIS och vår arbetsflödesmotor. Det ger oss god geodatahantering och gör det möjligt att framställa baskartor och tematiska kartor av hög kvalitet.

Samtidigt är de extra funktioner som tillkommer genom insticksmoduler mycket värdefulla för oss. Vi kan till exempel exportera kartvisare i Leaflet och föra in satellitbilder med hög upplösning direkt i GIS-arbetsytan via ”OpenLayers” för att vektorisera information manuellt.

Det är just detta breda utbud som under de senaste åren har gjort det möjligt att utveckla de specifika och sinsemellan mycket olika tekniska lösningar som program och myndigheter behövt. Som framgår av artikeln uppfyller QGIS kraven för att användas som GIS på skrivbordet inom offentlig förvaltning. Det har också varit en grund för institutionens webbkarta, som ger allmänheten mycket information om sociala frågor ([SIG MIDES](https://mapas.mides.gub.uy/), ett webbaserat GIS byggt på OpenLayers och utvecklat av IT-avdelningen).
## Författare
Guillermo D’Angelo – chef för geografiavdelningen (DINEM-MIDES, Uruguay). Examen i geografi.

Richard Detomasi – rådgivare vid enheten för rumslig analys på den geografiska avdelningen (DINEM-MIDES, Uruguay). Doktorand i samhällsvetenskap med inriktning på befolkningsstudier. Masterexamen i samtida Latinamerikastudier. Examen i antropologi.

Martín Hahn – rådgivare vid enheten för rumslig analys på geografiavdelningen (DINEM-MIDES, Uruguay). Läser för närvarande till en kandidatexamen i geografi.

Även om artikeln skrevs av de tre ovan nämnda medverkade över hundra personer i det beskrivna arbetet. Det är därför främst deras verk.

Kontakt: <mapas@mides.gub.uy>

{{<content-end >}}
