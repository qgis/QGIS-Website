---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Säkerhet
type: page

---
{{<content-start >}}
# Säkerhet
## Säkerhetsinformation
QGIS-gemenskapen tar säkerheten på allvar. Vi vet att QGIS används i känsliga miljöer. På den här sidan beskrivs hur QGIS-projektet hanterar sårbarheter och säkerhetsfrågor.
### Vad är en sårbarhet i QGIS?
QGIS är ett projekt som kan användas i många sammanhang och har ett stort antal funktioner. För att tillhandahålla dem bygger det på många komponenter och en stor mängd externa beroenden, exempelvis GDAL, PROJ, Python-bibliotek och Qt. Säkerhetsproblem kan uppstå i QGIS av flera skäl, bland annat sårbarheter i beroendena, fel i QGIS egen kod eller felaktig användning av dess Python-bindningar. Här är huvudkategorierna:
#### Sårbarheter i underliggande bibliotek
Om du kör en kodskanner gäller de flesta rapporterade sårbarheterna QGIS beroenden. Vilka versioner av beroendena som levereras med QGIS beror på operativsystemet och paketeringssystemet.

**På Windows** använder QGIS.org OSGeo4W-projektet för att distribuera en komplett miljö. QGIS-projektet underhåller hela OSGeo4W-bygget.

OSGeo4W tillhandahåller uppdateringsskript som gör att du bara behöver uppgradera nödvändiga bibliotek utan att hämta hela paketet igen. Läs [OSGeo4W-dokumentationen](https://trac.osgeo.org/osgeo4w/) om hur skripten ställs in för din installation.

På **[Ubuntu / Debian](/resources/installation-guide/#debian--ubuntu)** tillhandahåller vi QGIS-binärpaket och samarbetar nära med paketerarna av OSGeo-bibliotek (GDAL / PROJ / GRASS). Se till att Python- och Qt-biblioteken, som är beroende av operativsystemet, uppdateras regelbundet med systemets uppdateringshanterare. På Ubuntu/Debian innebär det vanligen kommandon som `sudo apt update` och `sudo apt upgrade`.

Andra Linuxdistributioners paket underhålls av gemenskapen, exempelvis Conda och Flatpak. Problem bör rapporteras till respektive paketansvariga.
#### Falska positiva resultat
Varningar från kodskannrar kan vara oroande, men många av de aktuella varningarna är falska positiva resultat.

Ett vanligt falskt positivt resultat kan till exempel vara att PostgreSQL-klientbiblioteket (libpq) flaggas för sårbarheter på serversidan som inte gäller QGIS användning.

Om du upptäcker en potentiell sårbarhet, läs CVE-rapporten och beskrivningen hos ursprungsprojektet och kontrollera att den verkligen berör QGIS.

Meddela också leverantören av kodskannern om resultaten så att katalogen kan uppdateras och färre falska positiva resultat rapporteras framöver.

QGIS bidragsgivare kan inte göra mycket åt rapporter där beroendena klassificeras felaktigt i CVE-databasen.
### Sårbarheter i själva QGIS
De är mycket ovanliga men kan förekomma, som i all programvara.

QGIS Server och QGIS Desktop har skrivits för att begränsa möjligheten till SQL-injektioner och andra kända angreppsvägar och har använts av stora företag och myndigheter i många år.
## Vad gör jag om jag tror att jag har hittat ett säkerhetsproblem?
Om du tror att du har hittat ett säkerhetsproblem, exempelvis en sårbarhet i QGIS eller dess beroenden, gör följande:
- Kontrollera att du använder den senaste QGIS-versionen och kasta en blick på den nattliga versionen för att se om pågående ändringar kan ha rättat eller orsakat problemet.
- Kontrollera om problemet gäller QGIS Desktop eller QGIS Server.
- Kontrollera vår [ärendehanterare](https://github.com/qgis/QGIS/issues) för att se om det redan finns en möjlig rättning.
- Om du fortfarande behöver rapportera problemet, lämna en privat rapport till säkerhetsteamet via [vår säkerhetssida på GitHub](https://github.com/qgis/QGIS/security). Undvik att offentliggöra sårbarheten innan den har åtgärdats för att förhindra att den utnyttjas.

#### Köra QGIS med Python
Python-bindningarna gör det möjligt att utöka QGIS med insticksmoduler, bearbetningsmodeller, åtgärder och projektmakron eller till och med skriva om ett helt program.

I en skrivbordsmiljö har ett skriptspråk vanligen full tillgång till användarens resurser och kan köra godtycklig kod med användarens behörigheter. Extern kod kan orsaka stor skada om du kör den.

[Arkivet för QGIS-insticksmoduler](https://plugins.qgis.org) är öppet för alla som vill publicera sitt arbete. Vi granskar bidragen manuellt. Vi gör inga avancerade kvalitetsbedömningar av koden. Insticksmodulerna bör inte innehålla kompilerad kod, så att du vet vad du får och kan granska koden.

Om du arbetar i en känslig miljö rekommenderar vi att du:
- Granskar varje insticksmodul noggrant i en isolerad miljö innan användarna får använda den.
- Installerar ett eget arkiv för insticksmoduler så att du kan styra vilka moduler användarna får tillgång till.
- Använder QGIS avancerade anpassningsmöjligheter för att begränsa inställningar för bland annat anslutningar och autentisering.
- Ta även hänsyn till hur användare hanterar inloggningsuppgifter och risken för att uppgifter läcker från projektfiler om de insisterar på grundläggande autentisering, vilket gör att uppgifterna lagras i klartext i projektfilerna.

### Tilldelar vi identifierare för kända sårbarheter (CVE)?
Vi kan tillhandahålla CVE-identifierare om du rapporterar sårbarheten via [GitHub-rådgivningarna](https://github.com/qgis/QGIS/security). Vi tilldelar inte CVE om sårbarheten gäller ett uppströmsberoende.
### Hantering och offentliggörande av säkerhetssårbarheter
Rapporter diskuteras i privata [GitHub-rådgivningar](https://github.com/qgis/QGIS/security).

Rättningar levereras så snart som möjligt i punktutgåvor, beroende på hur allvarligt problemet är.

Om du vill säkra din företagsinstallation av QGIS, se till att du snabbt kan distribuera rättningar till datorerna du hanterar.

OSGeo4W tillhandahåller uppdateringsskript som kan köras utan tillsyn. Skripten låter dig också uppgradera bara de bibliotek som behövs utan att hämta hela paketet igen. Läs [OSGeo4W-dokumentationen](https://trac.osgeo.org/osgeo4w/) om hur du ställer in skripten för din installation.
### Finns det oberoende säkerhetsgranskningar?
Den senaste tillgängliga offentliga granskningen utfördes av Schweiz nationella cybersäkerhetscentrum (NCSC) under ett [pilotprojekt för testning av säkerhetssårbarheter i programvara med öppen källkod](https://www.bacs.admin.ch/en/25-ntc-oss-en).

{{<rich-list listLink="../media/ntc-test-report-qgis-v1-2025-10-13.pdf" linkAttr="download" layoutClass="third" listTitle="Säkerhetsgranskning av QGIS Server och QWC2 – testrapport från NCSC 2025-10-13" listSubtitle="Hämta PDF" >}}

Många organisationer har gjort privata bedömningar av QGIS, ibland i mycket känsliga sammanhang som säkerhetshantering och nätverksverktyg.<br />QGIS Server är den mest kritiska delen eftersom den är en webbserver som kommunicerar med databaser. Den har härdats mot SQL-injektioner.
### Har penetrationstester genomförts?
QGIS Desktop är ett skrivbordsverktyg och kräver ingen fjärrinfrastruktur som en SaaS-tjänst.

QGIS Server har testats för sårbarheter och följer ett vedertaget förfarande för rapportering och rättning.
### Säker programvaruutveckling och kodgranskning
En övergripande bild av vår säkerhet finns i [OpenSSF Scorecard-rapporten](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Flerfaktorsautentisering är obligatorisk i våra GitHub-arkiv.
### Mekanismer för utgåvornas integritet och verifiering
Varje [tillgängligt paket](https://www.qgis.org/resources/installation-guide/) har en kontrollsumma. Paketen för macOS är notariserade. Vi känner till riskerna för leveranskedjeangrepp av den typ som drabbade XZ. Bidragsgivare kan få behörigheter först efter en lång tids engagerat arbete och efter att ha träffat oss personligen på våra bidragsgivarmöten.
### Vilka versioner stöds och vilken policy gäller för säkerhetsrättningar och supportslut?
Se <https://www.qgis.org/resources/roadmap/>.
### Hur hanteras säkerheten för beroenden från tredje part?
QGIS.org stöder endast paketeringen för Ubuntu/Debian och Windows.

För Ubuntu/Debian hanteras beroendena av användarens distribution och ligger inte inom QGIS.orgs ansvarsområde.

Windows-installationsprogrammet paketerar bibliotek via [OSGEO4W-projektet](https://trac.osgeo.org/osgeo4w). Våra underhållare strävar efter att reagera så snabbt som möjligt beroende på sårbarhetens allvarlighetsgrad.
### Säkerhetskontroller och granskningsprocesser för QGIS-insticksmoduler från tredje part
QGIS Desktop levereras med ett installationsprogram för Python-insticksmoduler som låter användare installera tillägg från tredje part, precis som i webbläsare.

Se <https://plugins.qgis.org/docs/security-scanning>

Python-kod som körs i en skrivbordsmiljö ärver användarens alla behörigheter. I känsliga miljöer bör direktåtkomst till arkivet därför inaktiveras och ersättas med ett internt arkiv som bara innehåller granskade insticksmoduler.
### Tillhandahåller ni ISO 27001-certifiering, SOC 2 eller CRA-intyg?
Nej. Om du behöver dem, kontakta oss och överväg att finansiera QGIS.org för att täcka det arbete som efterlevnadskraven medför. QGIS.org är ingen tjänsteleverantör och QGIS är tillgängligt enligt GPL 2-licensen.
### Kan QGIS.org fylla i mitt eget formulär om efterlevnad?
QGIS.org är en stiftelse som drivs av donationer och medlemsavgifter. Våra volontärer och anställda har begränsade resurser. Allt fler organisationer tar fram egna formulär. Vi kan inte fylla i dem åt er, men vi publicerar så mycket information som möjligt på webbplatsen för att hjälpa er att fylla i dem. Vi publicerar dem gärna när de följer en nationell eller internationell standard.

De amerikanska HECVAT- och VPAT-formulären, som hanteras av den amerikanska användargruppen, finns exempelvis på <https://www.qgis-us.org/hecvat/> och <https://www.qgis-us.org/vpat/>.

{{<content-end >}}
