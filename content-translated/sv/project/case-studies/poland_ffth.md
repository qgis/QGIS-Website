---
HasBanner: false
archived: true
date: 2016-10-30
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/poland_ffth/toolbox.png
title: QGIS för planering av FTTH/GPON-nät inom ramen för Europas digitala agenda
type: case-study

---
{{<content-start >}}
# QGIS för planering av FTTH/GPON-nät inom ramen för Europas digitala agenda
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 oktober 2016</span>
</p>

## Problemformulering
Under de senaste åren har många EU-länder startat operativa program för att genomföra den digitala agendan för Europa som kommissionen tog fram 2010. Enligt riktlinjerna skulle alla EU-medborgare senast 2020 ha tillgång till internet med 30 Mbit/s och minst hälften till en hastighet på 100 Mbit/s eller mer.

Polen är ett av länderna där agendan genomförs. Med EU-medel kan många lokala operatörer konkurrera med stora teleoperatörer om snabbt bredband. Att ansöka om finansiering kräver dock omfattande dokumentation, bland annat konceptkartor över planerade FTTH-nät (Fiber to the Home).

Det saknas också GIS-baserade IT-verktyg som hjälper de sökande att ta fram dokumentationen. Problemet kompliceras av att programmet måste kunna skapa dokumentation enligt särskilda programkrav, till exempel skyldigheten att ansluta utbildningsinstitutioner.

Vi har lång erfarenhet av telekombranschen och fick i uppdrag av sökande till EU-medel att skapa programvara för att ta fram konceptkartor över FTTH-nät. Resultaten från programmet skulle påskynda arbetet med ansökningarna avsevärt.
## Beskrivning av lösningen
QGIS var ett naturligt val som plattform för vår lösning tack vare programmets stora spridning, tillgänglighet, öppna källkod och omfattande funktioner.

Enligt riktlinjerna från FTTH Council Europe är det avgörande att först planera både den tekniska sidan (placering av kablar, skarvboxar och splittrar) och den ekonomiska sidan (efterfrågan) utifrån faktiska adresspunkter. Byggnadernas struktur och bebyggelsens täthet avgör tekniken vid utformning av GPON-nät (Gigabit Passive Optical Network). För att effektivt kunna planera nätets topologi behövs bland annat
- åtkomst till GIS-data,
- automatisering av GIS-databearbetning,
- tillämpning av algoritmer för nätverksoptimering,
- tillämpning av regler för projektering av GPON-nät.

Alla delarna kopplades samman i QGIS. Nedan beskrivs kort hur vi genomförde projektet och vilka funktioner vi samlade i en lösning.

För att nå vårt mål behövde vi några funktionella komponenter utöver standardplattformen för GIS:
- GRASS – en samling vektor- och nätverksalgoritmer,
- QGIS-insticksmoduler – OpenLayer, QuickOSM, Scipy Point Clustering, WorkContextTracer (vår insticksmodul),
- QGIS-modelleraren – verktyg för grafisk flödesmodellering,
- SpatiaLite – en lokal databas för lagring av in- och utdata.

Lösningen byggde på guider som steg för steg tog fram ett tekniskt förslag för FTTx-nätet. Med den grafiska modelleraren för geobearbetning skapade vi modeller där användaren bara behöver ange nödvändiga indata. Algoritmernas komplexitet hanteras i modellernas arbetsflöden, som använder befintliga QGIS-algoritmer och anropar särskilda skript.

![](../images/poland_ffth/toolbox.png)

För att resultaten från efterföljande analyser inte skulle blandas ihop skapade vi insticksmodulen WorkContextTracer, som grupperar vårt arbete i så kallade arbetssammanhang.

![](../images/poland_ffth/workorder.png)

Nätverksalgoritmerna bygger på GRASS graffunktioner, som vi kompletterade med telekommunikationsskript. Vi införde gruppering av efterfrågan så att efterfrågepunkter kan samlas med både k-means och hierarkiska metoder.

Geobearbetningsskriptet använder ett lager för kabeldragning och Dijkstras algoritm för att föreslå en kabelsträckning med lägen för fibernoder.

Operatörerna behövde också koppla de skapade nätverksnoderna till adresspunkterna för att uppskatta kostnaden för varje nätgren. Vi skapade skript som gör detta och lagrar resultatet i en lokal SpatiaLite-databas. Uppgifterna behövde kunna exporteras till ett kalkylblad, så vi använde ett bibliotek med fri programvara för det.
## Så skapade användarna en plan för ett FTTH/GPON-nät
Användaren började med att öppna en ny arbetskontext och ange ett indatalager med adresspunkterna som skulle analyseras. I QGIS vanliga gränssnitt kunde användaren ange efterfrågan vid adresspunkterna och slutligen de parametrar som behövdes i algoritmens följande steg.

![](../images/poland_ffth/step1_inputlayer.png)

Eftersom uppgifter om befintlig infrastruktur saknades användes ett lämpligt filtrerat vägnät från OpenStreetMap som underlag för sträckningen. SciPy-algoritmerna grupperade adresspunkterna efter angivna parametrar och markerade varje grupp med en egen färg.

![](../images/poland_ffth/step1.png)

När alla adresspunkter hade grupperats startade användaren stegen för den övergripande nätplaneringen med lagren från föregående steg och ett lager med startpunkten för GPON-nätet.

![](../images/poland_ffth/step1-2_result.png)

När algoritmen är klar finns geometriska objekt i QGIS som visar planerade kablar och skarvboxarnas lägen. Utifrån efterfrågan och nätets topologi lagras även uppgifter som kabellängd, kabelprofil och nodernas täckningsområden i databasen.

![](../images/poland_ffth/step4_results.png)

Nu hade användaren all information för att ta fram ett övergripande tekniskt förslag för FTTx-nätet. Det sista steget var att skapa en rapport i kalkylbladsformat som visar alla beräknade data ur flera perspektiv.

![](../images/poland_ffth/report_generated.png)

![](../images/poland_ffth/report_generated_and_tranformed.png)
## Slutsats
Med QGIS och dess möjligheter att lägga till funktioner kunde vi utveckla en fri lösning med öppen källkod som hjälper teleoperatörer att förbereda dokumenten för en ansökan om medfinansiering inom EU-programmet för Europas digitala agenda.

Genom att kombinera flexibla vektoralgoritmer med tekniska telekomskript kunde vi använda matematiska algoritmer för praktiska problem i nätplaneringen. Användaren arbetar med begripliga objekt som kommuner, byggnader och vägar. Omvandlingen till en matematisk modell sker i bakgrunden.

Användaren fick flera fördelar:
- Automatisk planering av GPON-nät utifrån offentliga data och projekteringsregler för GPON-teknik.
- Möjlighet att anpassa verktyget till riktlinjerna för ett visst EU-program i ett land.
- Hög noggrannhet i resultaten i förhållande till verkliga mått.
- Generering av data som behövs för ansökningar om EU-medel, däribland en kartskiss över nätet och en rapport om kablar och skarvboxar med tilldelade täckningsområden.
- Möjlighet att exakt fastställa bygg- och avskrivningskostnaderna för varje nätdel och beräkna kostnaden för att ansluta varje adresspunkt.
- Möjlighet att prioritera adresspunkter från de mest lönsamma till de olönsamma.
- Möjlighet att utvärdera grundläggande ekonomiska nyckeltal som ROI och NPV.

## Användbara länkar och referenser
- <http://europa.eu/rapid/press-release_MEMO-10-200_en.htm> – information om Europas digitala agenda
- <http://www.ftthcouncil.eu/> – FTTH Council Europes webbplats
- <https://www.scipy.org/> – SciPy-projektets webbplats
- <https://ksavinetworkinventory.com/en/download-geospatial-network-inventory-free/>
  - Webbsida för hämtning av verktyget.

## Författare
Lösningen är ett helt fritt verktyg med öppen källkod. Den ingår i ett större projekt baserat på QGIS och FreeCAD som är avsett för telekombranschen.

Lösningen för QGIS har utvecklats av Softelnet (<https://www.softelnet.com>), ett företag som i över 15 år har utvecklat och integrerat programvara för telekombranschen.

{{<content-end >}}
