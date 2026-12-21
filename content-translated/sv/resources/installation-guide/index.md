---
Reviewed: 4 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Installationsguide
type: page

---
{{<content-start >}}
# Installationsprogram för QGIS
QGIS finns för Windows, macOS, Linux, FreeBSD, OpenBSD, Android och iOS.

![Ikoner för operativsystem](img/icons.png)

Vi rekommenderar att du installerar långtidsversionen (LTR), eftersom den testas mer ingående före utgivningen och får felrättningsuppdateringar i minst ett år.

Se även [huvudsidan för installationsprogram]({{< ref "download" >}}).

För att utvärdera den kommande versionen och låta även andra än utvecklare stödja utvecklingen tillhandahåller vi testpaket (se [varningen](#warning)).

Under perioden före en utgåva då funktionerna är frysta (se [Utgivningsschema]({{< ref "roadmap#release-schedule" >}})) är dessa paket i praktiken **förhandsversioner som vi starkt uppmanar användarna att testa**.
# Windows
Det finns två alternativ för installation på Windows:
## Offlineinstallationsprogram (fristående)
Fristående installationsprogram innehåller allt som QGIS behöver i en enda nedladdning. När du har hämtat installationsprogrammet behövs ingen internetanslutning för att slutföra installationen. När en ny version finns måste du hämta hela installationsprogrammet igen för att uppgradera. För nybörjare är det fristående installationsprogrammet förmodligen det enklaste sättet att installera QGIS:
| Utgåva | Version | Paket | Alternativ |
| --- | --- | --- | --- |
| Senaste utgåvan | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Installationsprogram]({{< param "lr_msi" >}}) [Kontrollsumma]({{< param "lr_sha" >}}) | [Torrent]({{< param "lr_msi_torrent" >}}) [Magnet]({{< param "lr_msi_magnet" >}}) [Metalink]({{< param "lr_msi_meta4" >}}) |
| Långtidsversion | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Installationsprogram]({{< param "ltr_msi">}}) [Kontrollsumma]({{< param "ltr_sha">}}) | [Torrent]({{< param "ltr_msi_torrent" >}}) [Magnet]({{< param "ltr_msi_magnet" >}}) [Metalink]({{< param "ltr_msi_meta4" >}}) |
| Utveckling | {{< param "devversion" >}} master | [Veckovisa ögonblicksbilder]({{< param "weekly_msi">}}) | – |

På grund av sin stora storlek ingår de valfria projektionsnäten inte i standardinstallationsprogrammet. QGIS upptäcker under körning när nät behövs för omprojektering och ber dig hämta dem manuellt.

För miljöer där detta inte är möjligt eller lämpligt finns fortfarande fristående installationsprogram som inkluderar näten. Från och med 4.0.1 är det vanliga installationsprogrammet 0,5 GiB, medan det med alla nät är 1,2 GiB.
| Utgåva | Version | Paket | Alternativ |
| --- | --- | --- | --- |
| Senaste utgåvan | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Installationsprogram]({{< param "lr_grids_msi" >}}) [Kontrollsumma]({{< param "lr_grids_sha" >}}) | [Torrent]({{< param "lr_grids_msi_torrent" >}}) [Magnet]({{< param "lr_grids_msi_magnet" >}}) [Metalink]({{< param "lr_grids_msi_meta4" >}}) |
| Långtidsversion | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Installationsprogram]({{< param "ltr_grids_msi">}}) [Kontrollsumma]({{< param "ltr_grids_sha">}}) | [Torrent]({{< param "ltr_grids_msi_torrent" >}}) [Magnet]({{< param "ltr_grids_msi_magnet" >}}) [Metalink]({{< param "ltr_grids_msi_meta4" >}}) |

Det går också att lägga till näten senare genom att använda medföljande ”OSGeo4W Setup” för att installera paketet `proj-data`. Du kan även använda det medföljande kommandoradsverktyget [projsync](https://proj.org/en/stable/apps/projsync.html) för att hämta nät för ett visst område.

De veckovisa ögonblicksbilderna av det nattligt byggda OSGeo4W-paketet qgis-dev är avsedda för användare som av någon anledning inte kan använda OSGeo4W (se nedan) eller föredrar fristående installationsprogram. Under funktionsfrysningen fungerar de också som installationsprogram för **utgåvekandidater**.
## Onlineinstallationsprogram (OSGeo4W)
Mer avancerade QGIS-användare bör använda OSGeo4W-paketen. Installationsprogrammet gör det möjligt att installera flera QGIS-versioner parallellt och att uppdatera betydligt effektivare, eftersom bara ändrade komponenter hämtas och installeras vid varje ny utgåva.

OSGeo4W-arkivet innehåller mycket programvara från OSGeo-projekt. Där ingår QGIS och alla dess beroenden samt Python, GRASS, GDAL med mera. Installationsprogrammet kan installera från internet eller hämta alla nödvändiga paket i förväg. De hämtade filerna sparas i en lokal katalog för framtida installationer och kan även användas för installation offline.

Gör så här för att installera:
- Hämta [OSGeo4W Installer](https://download.osgeo.org/osgeo4w/v2/osgeo4w-setup.exe) och kör det.
- Välj _Express Install_ och välj _QGIS_ för att installera _den senaste utgåvan_ och/eller _QGIS LTR_ för att installera _långtidsversionen_.

Du kan i stället välja _Advanced Install_, gå till avsnittet _Desktop_ och välja ett eller flera av följande paket:
| Utgåva | Version | Paket | Beskrivning |
| --- | --- | --- | --- |
| Senaste utgåvan | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | qgis | Utgåva |
|  |  | qgis-rel-dev [[1]](#id1) | Nattligt bygge av den kommande punktutgåvan |
| Långtidsversion | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | qgis-ltr | Utgåva |
|  |  | qgis-ltr-dev [[1]](#id1) | Nattligt bygge av den kommande långsiktigt stödda punktutgåvan (Qt 5) |
| Utveckling | {{< param "devversion" >}} master | qgis-dev [[1]](#id1) | Nattligt bygge av utvecklingsversionen[[2]](#id2) |

{{< footnote "1" >}} Nattliga byggen är felsökningsbyggen med felsökningsutdata som utvecklare kan använda för att bättre förstå problem med bygget.

{{< footnote "2" >}} Med 4.0 övergår QGIS till Qt 6. Tidigare versioner hade experimentellt stöd för Qt 6. Från och med 4.0 stöds endast Qt 6.

Paketen i tabellen ovan installerar bara de beroenden som krävs för att köra QGIS. För dessa paket finns också metapaket med suffixen `-full-free` och `-full`. `-full-free` innehåller ytterligare valfria beroenden som används av vissa populära insticksmoduler som inte ingår i standardinstallationen av QGIS. `-full` innehåller allt i `-full-free` och lägger dessutom till proprietära tillägg som Oracle-drivrutiner, ECW och MrSID.

Express-installationerna hänvisar till motsvarande `-full`-variant och även de fristående installationsprogrammen byggs från dessa OSGeo4W-paketuppsättningar.

Varianterna `-full-grids` innehåller de valfria projektionsnäten, alltså `-full` plus paketet `proj-data`. De mycket stora fristående installationsprogrammen bygger på dessa.

Läs [varningarna](#warning) nedan innan du installerar något av de nattliga byggena.
# Linux
De flesta Linuxdistributioner delar upp QGIS i flera paket. Du behöver troligen `qgis` och `qgis-python` för att köra insticksmoduler. Paket som `qgis-grass` (eller `qgis-plugin-grass`) och `qgis-server` kan installeras vid behov.

Nedan finns särskilda instruktioner för varje distribution. För de flesta distributioner finns instruktioner för att installera både stabila QGIS och en aktuell utvecklingsversion av QGIS testing (se [varningen](#warning)).
## Debian / Ubuntu
### Snabbstart
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
I nästa avsnitt finns alla alternativ för att installera olika QGIS-versioner på olika versioner av Debian/Ubuntu. Om du får problem bör du kontrollera om distributionen fortfarande stöds. Arkiven innehåller även äldre **distributioner utan stöd** med den senaste QGIS-version som då stöddes. De kan ha slutat fungera sedan dess.

{{<rich-content-end >}}

{{<rich-box-end >}}

Installera enkelt senaste stabila QGIS ({{< param "version" >}}.x {{< param "codename" >}}) på Debian eller Ubuntu utan att behöva redigera konfigurationsfiler.

{{<rich-box-start icon="🌀" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Även om det står ”Debian” på vissa ställen fungerar detta också för ”Ubuntu”, eftersom den ena faktiskt är en symbolisk länk till den andra på vår server.

{{<rich-content-end >}}

{{<rich-box-end >}}

Installera först några verktyg som behövs för dessa instruktioner:
```
sudo apt install gnupg software-properties-common
```
Installera nu QGIS signeringsnyckel så att QGIS-programvara från QGIS-arkivet kan betros och installeras:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Lägg till QGIS-arkivet för senaste stabila QGIS ({{< param "version" >}}.x {{< param "codename" >}}) i `/etc/apt/sources.list.d/qgis.sources`. Öppna filen i en textredigerare (t.ex. `sudo editor /etc/apt/sources.list.d/qgis.sources`) och klistra in följande innehåll. Ersätt `your-distributions-codename` med distributionens faktiska kodnamn, se [Tillgängliga kodnamn](#available-codenames):
```
Types: deb deb-src
URIs: https://qgis.org/debian
Suites: your-distributions-codename
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
{{<rich-box-start icon="💬" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
`Suites` i raderna ovan beror på din distribution. `lsb_release -cs` visar distributionens namn.

På vissa distributioner, som Linux Mint, visar `. /etc/os-release; echo "$UBUNTU_CODENAME"` rätt distributionsnamn.

Se [Tillgängliga kodnamn](#available-codenames).

{{<rich-content-end >}}

{{<rich-box-end >}}

Spara och stäng filen och uppdatera sedan informationen om paketskällorna:
```
sudo apt update
```
Kör följande för att installera QGIS:
```
sudo apt install qgis qgis-plugin-grass
```
{{<rich-box-start icon="✍️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Lägg till `qgis-server` på raden ovan om du också vill installera QGIS Server

{{<rich-content-end >}}

{{<rich-box-end >}}
### Paketförråd
Debians och Ubuntus vanliga paketförråd innehåller ofta äldre QGIS-versioner.

För att få nyare versioner måste du lägga till alternativa paketförråd genom att lägga till en av deb-raderna nedan i filen `/etc/apt/sources.list.d/qgis.sources`.

Vårt huvudförråd innehåller flera paketserier för olika versioner av **Debian och Ubuntu**, baserade på de beroenden som respektive distribution tillhandahåller.

För Ubuntu brukade vi också ha extra paket i ett separat förråd baserat på [ubuntugis](https://launchpad.net/~ubuntugis), som för LTS-versionerna hade nyare versioner av andra GIS-paket än Ubuntu självt. Om du vill använda dem behöver du också lägga till ubuntugis-unstable ppa i filen /etc/apt/sources.list.d/qgis.list (se [dokumentationen för ubuntugis](https://trac.osgeo.org/ubuntugis/wiki/UbuntuGISRepository)).

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Utgåvepaketen skapas bara en gång, kort efter en ny utgåva. Eftersom instabila, ännu inte utgivna Debian-versioner (testing) och ubuntugis-unstable kan få ändrade bibliotek kan paketen för dessa mål så småningom sluta fungera när utvecklingen i Debian, Ubuntu eller ubuntugis-unstable går vidare och de paket som QGIS är beroende av ändras. I så fall kan du antingen
- gå över till en stabil Debian-version och använda utgåvepaketen för den,
- vänta på nästa punktutgåva (planerad till {{< param "nextpointreleasedate" >}}), som kommer varje månad och innehåller de uppdaterade beroendena,
- byta till ett nattligt paketförråd (tillgängligt för de **två** utgåvegrenarna och master), vars paket byggs om regelbundet och automatiskt hämtar uppdaterade beroenden, eller
- bygga egna paket (se [build-debian-packages](https://github.com/qgis/QGIS/blob/master/INSTALL.md#310-building-debian-packages)).

{{<rich-content-end >}}

{{<rich-box-end >}}

Paketserier:
| Utgåva | Version | Beskrivning | Paketförråd |
| --- | --- | --- | --- |
| Senaste utgåvan | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} | Utgåva för **Debian och Ubuntu** | https://qgis.org/debian <br> https://qgis.org/ubuntu |
|  |  | Utgåva med beroenden från ubuntugis-unstable | https://qgis.org/ubuntugis |
|  |  | Nattligt bygge av kommande punktutgåva för Debian och Ubuntu | https://qgis.org/debian-nightly-release <br> https://qgis.org/ubuntu-nightly-release |
|  |  | Nattligt bygge av kommande punktutgåva med beroenden från ubuntugis-unstable | https://qgis.org/ubuntugis-nightly-release |
| Förråd för långtidsversionen | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | Utgåva för **Debian och Ubuntu** | https://qgis.org/debian-ltr https://qgis.org/ubuntu-ltr |
|  |  | Utgåva med beroenden från ubuntugis-unstable | https://qgis.org/ubuntugis-ltr |
|  |  | Nattligt bygge av kommande punktutgåva för Debian och Ubuntu | https://qgis.org/debian-nightly-ltr <br> https://qgis.org/ubuntu-nightly-ltr |
|  |  | Nattligt bygge av kommande punktutgåva med beroenden från ubuntugis-unstable | https://qgis.org/ubuntugis-nightly-ltr |
| Utvecklingsversion | {{< param "devversion" >}} master | Nattligt bygge för **Debian och Ubuntu** [[2]](#id2) | https://qgis.org/debian-nightly <br> https://qgis.org/ubuntu-nightly |
|  |  | Nattligt bygge med beroenden från ubuntugis-unstable [[2]](#id2) | https://qgis.org/ubuntugis-nightly |

{{< footnote "2" >}} Nattliga byggen är felsökningsbyggen (inklusive felsökningsutdata)

<small>
Nästa punktutgåva: {{< param "nextpointreleasedate" >}}

Nästa utgåva: {{< param "nextreleasedate" >}}

(Fler datum finns i utgivningsschemat på [färdplanen]({{< ref "resources/roadmap" >}})) </small>
#### Distributioner som stöds:{#available-codenames }
| Distribution | Version | Kodnamn | Endast LTR[[1]](#id1) | ubuntugis[[2]](#id2) |
| --- | --- | --- | --- | --- |
| Debian | 12.x (tidigare stabil) | bookworm | Ja |  |
|  | 13.x (stabil) | trixie[[3]](#id3) |  |  |
|  | unstable | sid |  |  |
| Ubuntu | 26.04 (LTS) | resolute[[5]](#id5) |  |  |
|  | 25.10 | questing[[4]](#id4) |  |  |
|  | 25.04 | plucky[[3]](#id3) |  |  |
|  | 24.04 (LTS) | noble | Ja | Ja |
|  | 22.04 (LTS) | jammy | Ja | Ja |

{{< footnote "1" >}} Tillgängliga beroenden i Debian/Ubuntu är inte redo för QGIS 4 (Qt 6 eller beroendepaket, Python eller SIP är för gamla)

{{< footnote "2" >}} Byggen baserade på beroenden från ubuntugis

{{< footnote "3" >}} från och med 3.40.8/3.44.0

{{< footnote "4" >}} från och med 3.40.11/3.44.3

{{< footnote "5" >}} från och med 4.0.1/3.44.9

För att använda QGIS-arkivet måste du först lägga till förrådets publika nyckel:
```
wget https://download.qgis.org/downloads/qgis-archive-keyring.gpg
gpg --no-default-keyring --keyring ./qgis-archive-keyring.gpg --list-keys
```
Bör ge följande utdata:
```
./qgis-archive-keyring.gpg
--------------------------
pub   rsa4096 2022-08-08 [SCEA] [expires: 2027-08-08]
      2D7E3441A707FDB3E7059441D155B8E6A419C5BE
uid           [ unknown] QGIS Archive Automatic Signing Key (2022-2027) <qgis-developer@lists.osgeo.org>
```
När du har verifierat utdata kan du installera nyckeln med:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo cp qgis-archive-keyring.gpg /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Du kan också hämta nyckeln direkt utan manuell verifiering:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
När nyckelringen finns på plats kan du lägga till förrådet. Skapa eller öppna filen `/etc/apt/sources.list.d/qgis.sources` för redigering (t.ex. `sudo editor /etc/apt/sources.list.d/qgis.sources`) och lägg till följande innehåll. Ersätt `*repository*` och `*codename*` med värden från tabellen ovan:
```
Types: deb deb-src
URIs: *repository*
Suites: *codename*
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Exempel för den senaste långtidsversionen för Ubuntu 22.04 Jammy:
```
Types: deb deb-src
URIs: https://qgis.org/ubuntu-ltr
Suites: jammy
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Skriv sedan följande kommandon för att installera QGIS:
```
sudo apt update
sudo apt install qgis qgis-plugin-grass
```
Om du vill installera QGIS Server skriver du:
```
sudo apt update
sudo apt install qgis-server --no-install-recommends --no-install-suggests
# if you want to install server Python plugins
apt install python3-qgis
```
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Ta bort alla QGIS- och GRASS-paket som du eventuellt har installerat från andra förråd innan du uppdaterar.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Flatpak
{{<rich-box-start icon="💡" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Flatpak är ett universellt paketformat för alla Linuxdistributioner. Paketen är isolerade från systemet, vilket kan ge bättre säkerhet och stabilitet. Du kan till exempel använda den senaste QGIS-versionen på en stabil distribution.

Flatpak-paket installeras som standard för alla användare, men kan också installeras för en enda användare med argumentet `--user`.

Bara användare med `sudo`-behörighet kan ändra systemomfattande Flatpak-program och förråd, men alla användare kan uppdatera dem. Det kan vara användbart på administrerade datorer.

{{<rich-content-end >}}

{{<rich-box-end >}}

Det finns ett Flatpak-paket som Flathub-gemenskapen underhåller enbart för den stabila QGIS-versionen.

Allmän information om installation finns på [Flathubs webbplats](https://flatpak.org/setup).

[Här hittar du QGIS på Flathub](https://flathub.org/apps/details/org.qgis.qgis).

För att installera:
```
flatpak install flathub org.qgis.qgis
```
Du får välja vilken QGIS-version du vill använda.

Programmet bör visas i programstartaren, annars kan du använda detta kommando:
```
flatpak run org.qgis.qgis
```
För att uppdatera dina Flatpak-program, inklusive QGIS:
```
flatpak update
```
På vissa distributioner kan du också behöva installera paketen `xdg-desktop-portal` tillsammans med `xdg-desktop-portal-gtk`, `xdg-desktop-portal-kde` eller `xdg-desktop-portal-cosmic` för att fildialogrutor ska visas.

Se [Flathub-filerna här](https://github.com/flathub/org.qgis.qgis) och [rapportera problem här](https://github.com/flathub/org.qgis.qgis/issues).
### Visa version av körmiljön
Om du behöver följande tillägg vill du veta vilken körmiljö QGIS använder:
```
flatpak info org.qgis.qgis --show-runtime
```
### Stöd för tillägg
Om du behöver installera ytterligare Python-moduler som krävs av en insticksmodul kan du installera dem med följande kommando (här för modulen `scipy`):
```
flatpak run --devel --command=pip3 org.qgis.qgis install scipy --user

# NOTE: you will likely get an error like: "error: runtime/org.kde.Sdk/x86_64/VERSION not installed" then also do:
flatpak install runtime/org.kde.Sdk/x86_64/VERSION
```
### HTML-rendering
Om du vill använda HTML, till exempel i kartlayouter, behövs `QtWebkit`. Du kan installera det från Flatpaks kommandoradsgränssnitt
```
flatpak install app/io.qt.qtwebkit.BaseApp/x86_64/VERSION
# ⚠️ WARNING: This is considered insecure and is therefore not provided by default.
```
## Fedora
{{<rich-box-start icon="🙋‍♂️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Det är inte vanligt att installera både klient- och serverprogram på samma dator.

{{<rich-content-end >}}

{{<rich-box-end >}}

Hämta paket för Fedora-varianter med `dnf` genom att skriva:
```
sudo dnf install qgis python3-qgis qgis-grass qgis-server
```
Om du använder **Fedora Atomic Desktops** har du tre alternativ:
1. Installera Flatpak-paketet

Flatpak är det rekommenderade sättet att installera paket på Fedora Atomic Desktops. [Hoppa till instruktionerna](#flatpak).
2. Installera QGIS på systemet

Detta är den enklaste metoden och sparar data och diskutrymme, men gör systemuppdateringarna något långsammare
```
rpm-ostree install qgis python3-qgis qgis-grass qgis-server
```
3. Installera i en verktygslåda eller distributionslåda

Följ instruktionerna för [toolbx och distrobox](#distrobox--toolbx).

Fedora växlar mellan den aktuella QGIS-utgåvan och LTR-utgåvorna. Den instabila grenen ”Rawhide” levereras med nyare men möjligen felaktiga QGIS-versioner.
| Distribution | Version | QGIS-version |
| --- | --- | --- |
| Fedora | 40 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} |
|  | 41 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote">}} |
|  | 42 | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} |

Alltid aktuell versionsinformation:
- [QGIS](https://packages.fedoraproject.org/pkgs/qgis/qgis)
- [QGIS-GRASS](https://packages.fedoraproject.org/pkgs/qgis/qgis-grass)

## NixOS
De senaste stabila paketen och LTR-paketen finns i [nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=qgis). Du kan också köra de allra senaste utvecklingsversionerna med ett enda kommando.
### Grundinstallation
**Tillfällig användning:**
```
nix-shell -p qgis --command qgis
```
eller
```
nix-shell -p qgis-ltr  --command qgis
```
**Eller lägg till det i din configuration.nix för NixOS så att det blir en del av systeminstallationen:**

För LTR:
```  
  environment.systemPackages = [
    pkgs.qgis-ltr
  ];
```
För senaste stabila versionen:
```
environment.systemPackages = [
    pkgs.qgis
  ];
```
### Kör utvecklingsögonblicksbilder – fjärrkällor
Du kan köra utvecklingsversioner av QGIS med ett enda kommando direkt från GitHub för valfri Git-revision efter den 9 juli 2025, från en gren eller pullbegäran. Nix bygger och kör automatiskt den version du anger.

Kör QGIS från den aktuella incheckningen i master-grenen:
```
nix run github:qgis/QGIS#qgis
```
Kör en viss revision:
```
nix run github:qgis/QGIS/<git revision>#qgis
```
Kör en pullbegäran eller gren:
```
nix run github:qgis/QGIS/<git branch>#qgis
```
### Kör utvecklingsögonblicksbilder – lokalt
Om du har en lokal Git-utcheckning av QGIS kan du köra ditt lokala källkodsträd:
```
nix run .#qgis
```
Du kan också skapa en utvecklingsmiljö genom att köra följande kommando i rotkatalogen för din QGIS-utcheckning:
```
nix develop
```
När du har kört kommandot visas ytterligare bygginstruktioner i terminalen.
### Kör med extra Python-paket:
Eftersom Nix-paketen är isolerade måste du åsidosätta paketet om extra Python-paket ska vara tillgängliga för QGIS. För att till exempel köra QGIS med Python-biblioteken numpy, geopandas och rasterio kan du göra så här:

**Tillfällig användning:**
```
nix-shell -p \
      'qgis.override { extraPythonPackages = (ps: [ ps.numpy ps.future ps.geopandas ps.rasterio ps.debugpy ]);}' \
      --command "qgis"
```
**Eller lägg till det i din configuration.nix för NixOS så att det blir en del av systeminstallationen:**
```
{
  config,
  pkgs,
  ...
}: {
  environment.systemPackages = with pkgs; [
    (qgis.override {
      extraPythonPackages = ps:
        with ps; [
          numpy
          geopandas
          rasterio
        ];
    })
    # other packages
  ];
}

```
## SUSE / OpenSUSE
De senaste stabila paketen och LTR-paketen, med namnen `qgis` och `qgis-ltr`, finns i följande förråd:
| Distribution | Paketförråd |
| --- | --- |
| Tumbleweed | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Tumbleweed/ |
| Leap 15.2 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.2/ |
| Leap 15.1 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.1/ |
| Factory ARM | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_ARM/ |
| Factory PowerPC | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_PowerPC/ |
| SLE 15 SP1 Backports | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports/ |
| SLE 15 SP1 Backports debug | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports_debug/ |

Alla paket innehåller stöd för GRASS och Python.

Alla Geo-förråd för openSUSE finns här: https://download.opensuse.org/repositories/Application:/Geo/

Installera QGIS med detta kommando:
```
sudo zypper in qgis qgis-plugin-grass 
```
På OpenSUSE MicroOS, Kalpa, Aeon och andra varianter med oföränderligt system bör du följa [instruktionerna för `distrobox`](#distrobox--toolbx). Det går att installera på bassystemet, men det rekommenderas inte.
## Mandriva
### Stabila QGIS-versionen
Nuvarande:
```
urpmi qgis-python qgis-grass
```
## Slackware
### Stabila QGIS-versionen
Paket finns på https://slackbuilds.org/result/?search=qgis
## Arch Linux
### Stabila QGIS-versionen
Den stabila QGIS-versionen finns i Arch Linux officiella förråd: https://archlinux.org/packages/extra/x86_64/qgis/

Installera med:
```
pacman -S qgis
```
### QGIS LTR
QGIS långtidsversion finns i AUR (Arch User Repository).

Installera med yaourt eller en annan pakethanterare som stöder AUR:
```
yaourt -S qgis-ltr
```
Läs kommentarerna här om fel och annat beteende: https://aur.archlinux.org/packages/qgis-ltr/
### QGIS testing
QGIS testing finns i AUR (Arch User Repository).

Installera med yaourt eller en annan pakethanterare som stöder AUR:
```
yaourt -S qgis-git
```
Läs kommentarerna här om fel och annat beteende: https://aur.archlinux.org/packages/qgis-git
## Spack
Spack är en distributionsoberoende pakethanterare för Linux som utvecklats för högprestandaberäkningar.

Allmän information om installation av Spack: https://github.com/spack/spack

Information om QGIS-paketet på Spacks webbplats: https://packages.spack.io/package.html?name=qgis

För att installera:
```
spack install qgis
```
som bygger och installerar QGIS och **alla** beroenden från grunden. Därefter kan QGIS användas via:
```
spack load qgis
```
Om ytterligare Python-paket behöver installeras rekommenderas en Spack-miljö. Till exempel:
```
spack env create myenv
spack env activate -p myenv
spack add qgis py-lz4
spack install
```
Problem med Spack bör rapporteras på https://github.com/spack/spack/issues
## Distrobox och Toolbx
För att installera QGIS på valfritt Linuxsystem kan du också använda `distrobox` eller `toolbx`. De låter dig installera vanliga distributioner som Fedora, OpenSUSE eller Ubuntu i en behållare. Där kan du använda en annan version än i ditt huvudsakliga operativsystem och därmed få en nyare, en test- eller en stabilare QGIS-version.

{{<rich-box-start icon="🙋‍♀️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
OpenSUSE och uBlues Fedora-baserade system har `distrobox` förinstallerat, medan Fedora har `toolbx` förinstallerat på sina ”Atomic Desktops”. `distrobox` ger enkel grafisk integration. För `toolbx` måste du själv lägga till en skrivbordspost. Du kan använda alla tillgängliga systemavbilder med båda verktygen, även om `distrobox` visar fler alternativ.

{{<rich-content-end >}}

{{<rich-box-end >}}

Så här skapar du en distrobox, här med OpenSUSE Tumbleweed som exempel:
```
distrobox-create box -i registry.opensuse.org/opensuse/toolbox:latest

distrobox-enter box
sudo zypper in qgis
distrobox-export --app qgis qgis-plugin-grass
```
Uppdatera QGIS i en distrobox:
```
distrobox upgrade --all
```
Så här skapar du en toolbx:
```
toolbox create box -i registry.fedoraproject.org/fedora-toolbox:rawhide

toolbox enter box
sudo dnf install qgis qgis-grass python3-qgis
```
Uppdatera QGIS i en toolbx:
```
toolbx run -c box sudo dnf update
```
# Mac OS X / macOS
## Binary packages (installers)
Officiella allt-i-ett-installationsprogram för macOS, signerade och notariserade, kan hämtas från [QGIS nedladdningssida]({{< ref "download" >}}). De är kompatibla med High Sierra (10.14) och senare på Intel x64 och Apple silicon (ARM).

När du har hämtat QGIS öppnar du DMG-filen. Dra QGIS-programmet till mappen Program.
| Utgåva | Version | Paket | Alternativ |
| --- | --- | --- | --- |
| Senaste utgåvan | {{< param "release" >}} {{< param "codename" >}} | [Installationsprogram]({{< param "lr_dmg" >}}) [Kontrollsumma]({{< param "lr_dmg_sha" >}}) | [Torrent]({{< param "lr_dmg_torrent" >}}) [Magnet]({{< param "lr_dmg_magnet" >}}) [Metalink]({{< param "lr_dmg_meta4" >}}) |
| Långtidsversion | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Installationsprogram]({{< param "ltr_dmg" >}}) [Kontrollsumma]({{< param "ltr_dmg_sha" >}}) | [Torrent]({{< param "ltr_dmg_torrent" >}}) [Magnet]({{< param "ltr_dmg_magnet" >}}) [Metalink]({{< param "ltr_dmg_meta4" >}}) |

## MacPorts
Pakethanteraren [MacPorts](https://www.macports.org) erbjuder både den senaste utgåvan av QGIS 3.x (porten `qgis3`) och långtidsversionen (porten `qgis3-ltr`). QGIS installeras för den inbyggda arkitekturen, Intel x64 eller Apple silicon. Viktiga programberoenden som GDAL, PDAL och GRASS GIS är vanligen de senaste tillgängliga versionerna.

[Installation och uppdatering av MacPorts](https://guide.macports.org) och dess _portar_ görs i _Terminal_. QGIS installeras dock som programpaketet `/Applications/MacPorts/QGIS3.app`.

Hämta information om en port:
```
sudo port info qgis3
```
Installera en port, till exempel med GRASS GIS:
```
sudo port install qgis3 +grass
```
Uppdatera:
```
sudo port selfupdate
sudo port upgrade outdated
```
{{<rich-box-start icon="👩‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Homebrew och MacPorts är inte kompatibla när de är installerade samtidigt och leder nästan säkert till konflikter. Om du väljer att installera det ena paketsystemet måste du avinstallera det andra.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Äldre utgåvor
Tidigare utgåvor av det officiella installationsprogrammet kan hämtas från https://qgis.org/downloads/macos/.

Tidigare utgåvor av kyngchaos installationsprogram kan hämtas från https://www.kyngchaos.com/software/archive/qgis/. De äldsta stöder macOS 10.4 Tiger.
# FreeBSD
## Stabila QGIS-versionen
Skriv följande för att installera QGIS från binärpaket
```
pkg install qgis
```
Du kan också bygga det från FreeBSD Ports för att anpassa kompileringsalternativen
```
cd /usr/ports/graphics/qgis
make install clean
```
## QGIS LTR
Skriv följande för att installera QGIS från binärpaket
```
pkg install qgis-ltr
```
Du kan också bygga det från FreeBSD Ports för att anpassa kompileringsalternativen
```
cd /usr/ports/graphics/qgis-ltr
make install clean
```
# OpenBSD
Stabila QGIS-versionen

Installera QGIS från ett tredjepartspaket
```
pkg_add qgis
```
Se:
- https://openbsd.app/?search=qgis för -stable OpenBSD
- https://openbsd.app/?search=qgis&current=on för -current OpenBSD

# Behållaravbilder
Experimentella QGIS-behållaravbilder för JupyterLab på flera arkitekturer med GPU-acceleration.
- Nuvarande `os/arch`: `linux/amd64`, `linux/arm64/v8`
  - Kör på Apple M-serien med [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - eller med [Podman Desktop](https://podman-desktop.io) (rotlöst läge).
- Basavbilder: [Debian](https://hub.docker.com/_/debian) och [Ubuntu](https://hub.docker.com/_/ubuntu)
  - De GPU-accelererade avbilderna är baserade på [CUDA](https://hub.docker.com/r/nvidia/cuda) (Ubuntu).
- [TurboVNC](https://turbovnc.org): VNC-version med hög hastighet
  - CUDA-baserade avbilder kör [VirtualGL](https://virtualgl.org) för att accelerera OpenGL-program.
- Bara Python – ingen [Conda](https://github.com/conda/conda) / [Mamba](https://github.com/mamba-org/mamba)

{{<rich-box-start icon="🧑‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Det är känt att JupyterLab-avbilderna för QGIS med `linux/arm64/v8` kan krascha slumpmässigt på Apple M-serien.

GPU-acceleration kräver en NVIDIA-GPU, NVIDIAs Linux-drivrutin och NVIDIA Container Toolkit.

{{<rich-content-end >}}

{{<rich-box-end >}}

Mer information finns på <https://github.com/b-data/jupyterlab-qgis-docker-stack>.
## Stabila QGIS-versionen
Kör följande kommando för att starta behållaren med den senaste stabila QGIS-versionen
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base
```
Kör följande kommando för att starta den GPU-accelererade behållaren med den senaste stabila QGIS-versionen
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base
```
## QGIS LTR
Kör följande kommando för att starta behållaren med den senaste QGIS LTR-versionen
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:ltr
```
Kör följande kommando för att starta den GPU-accelererade behållaren med den senaste QGIS LTR-versionen
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:ltr
```
## QGIS-version
Kör följande kommando för att starta en behållare med en viss QGIS-version
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🐳" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
Behållaravbilder på Quay finns för QGIS-versioner ≥ 3.40.4.

För QGIS-versioner 3.28.4 till 3.40.3 används `glcr.b-data.ch/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}

Kör följande kommando för att starta en GPU-accelererad behållare med en viss QGIS-version
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🔥" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Obs!
GPU-accelererade behållaravbilder på Quay finns för QGIS-versioner ≥ 3.40.4.

För QGIS-versioner 3.34.0 till 3.40.3 används `glcr.b-data.ch/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}
# Varning för QGIS testing
{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Varning
För vissa plattformar finns paket för QGIS testing utöver den stabila versionen. QGIS testing innehåller ännu inte utgiven programvara som det pågår arbete med. Paketen erbjuds enbart för att tidiga användare ska kunna testa om fel har rättats och om nya fel har tillkommit. Vi försöker noga undvika problem, men programmet kan när som helst sluta fungera eller skada dina data. Var försiktig. Du är varnad!

{{<rich-content-end >}}

{{<rich-box-end >}}
# Installera från källkod
Se [utvecklarnas installationsanvisningar](https://github.com/qgis/QGIS/blob/master/INSTALL.md) för information om hur du bygger och installerar QGIS från källkod på de olika plattformar som stöds.

{{<content-end >}}
