---
Reviewed: 4 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Instrukcja instalacji
type: page

---
{{<content-start >}}
# Instalatory QGIS
QGIS jest dostępny w systemach Windows, macOS, Linux, FreeBSD, OpenBSD, Android i iOS.

![Ikony systemów operacyjnych](img/icons.png)

Zalecamy instalowanie pakietów wydania z długoterminowym wsparciem (LTR), ponieważ nasze wersje LTR przechodzą bardziej rygorystyczne testy przed wydaniem i przez co najmniej rok otrzymują aktualizacje z poprawkami błędów.

Zobacz także [główną stronę instalatorów]({{< ref "download" >}}).

Aby umożliwić ocenę nadchodzącego wydania i wspieranie rozwoju osobom niebędącym programistami, udostępniamy również pakiety testowe (zwróć uwagę na [ostrzeżenie](#warning)).

Na etapie zamrożenia funkcjonalności poprzedzającym wydanie (zobacz [Harmonogram wydań]({{< ref "roadmap#release-schedule" >}})) pakiety te są w praktyce **wydaniami wstępnymi, do których testowania gorąco zachęcamy użytkowników**.
# Windows
Istnieją dwa sposoby instalacji w systemie Windows:
## Instalatory offline (samodzielne)
Samodzielne instalatory zawierają wszystko, czego potrzebuje QGIS, w jednym pliku do pobrania. Po pobraniu instalatora do ukończenia instalacji nie jest wymagane połączenie z internetem. Gdy pojawi się nowe wydanie, trzeba ponownie pobrać cały instalator, aby zaktualizować program. Dla początkujących samodzielny instalator jest prawdopodobnie najłatwiejszym sposobem instalacji QGIS:
| Wydanie | Wersja | Pakiet | Alternatywa |
| --- | --- | --- | --- |
| Najnowsze wydanie | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Instalator]({{< param "lr_msi" >}}) [Suma kontrolna]({{< param "lr_sha" >}}) | [Torrent]({{< param "lr_msi_torrent" >}}) [Magnet]({{< param "lr_msi_magnet" >}}) [Metalink]({{< param "lr_msi_meta4" >}}) |
| Wydanie długoterminowe | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalator]({{< param "ltr_msi">}}) [Suma kontrolna]({{< param "ltr_sha">}}) | [Torrent]({{< param "ltr_msi_torrent" >}}) [Magnet]({{< param "ltr_msi_magnet" >}}) [Metalink]({{< param "ltr_msi_meta4" >}}) |
| Rozwój | {{< param "devversion" >}} gałąź główna | [Cotygodniowe migawki]({{< param "weekly_msi">}}) | – |

Ze względu na duży rozmiar opcjonalne siatki transformacyjne wyłączono z domyślnego instalatora. QGIS rozpozna podczas działania, kiedy siatki są wymagane do reprojekcji, i poprosi o ich ręczne pobranie.

Dla środowisk, w których nie jest to możliwe lub jest niewygodne, nadal dostępne są samodzielne instalatory zawierające siatki. W wersji 4.0.1 standardowy instalator ma rozmiar 0.5 GiB, a instalator zawierający wszystkie siatki — 1.2 GiB.
| Wydanie | Wersja | Pakiet | Alternatywa |
| --- | --- | --- | --- |
| Najnowsze wydanie | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Instalator]({{< param "lr_grids_msi" >}}) [Suma kontrolna]({{< param "lr_grids_sha" >}}) | [Torrent]({{< param "lr_grids_msi_torrent" >}}) [Magnet]({{< param "lr_grids_msi_magnet" >}}) [Metalink]({{< param "lr_grids_msi_meta4" >}}) |
| Wydanie długoterminowe | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalator]({{< param "ltr_grids_msi">}}) [Suma kontrolna]({{< param "ltr_grids_sha">}}) | [Torrent]({{< param "ltr_grids_msi_torrent" >}}) [Magnet]({{< param "ltr_grids_msi_magnet" >}}) [Metalink]({{< param "ltr_grids_msi_meta4" >}}) |

Siatki można też dodać później, instalując pakiet `proj-data` za pomocą dołączonego programu „OSGeo4W Setup”. Można również użyć dołączonego narzędzia wiersza poleceń [projsync](https://proj.org/en/stable/apps/projsync.html), aby pobrać siatki dla danego obszaru.

Cotygodniowe migawki nocnych kompilacji pakietu qgis-dev z OSGeo4W są przeznaczone dla użytkowników, którzy z jakiegoś powodu nie mogą korzystać z OSGeo4W (patrz niżej) lub po prostu wolą samodzielne instalatory. W fazie zamrożenia funkcjonalności pełnią one również rolę instalatorów **wersji kandydującej do wydania**.
## Instalator online (OSGeo4W)
Bardziej zaawansowani użytkownicy QGIS powinni korzystać z pakietów OSGeo4W. Ten instalator pozwala zainstalować równolegle kilka wersji QGIS, a także znacznie sprawniej je aktualizować, ponieważ przy każdym nowym wydaniu pobierane i instalowane są tylko zmienione komponenty.

Repozytorium OSGeo4W zawiera wiele programów z projektów OSGeo. Obejmuje QGIS i wszystkie jego zależności, a także Python, GRASS, GDAL itp. Instalator umożliwia instalację z internetu lub wcześniejsze pobranie wszystkich potrzebnych pakietów. Pobrane pliki są przechowywane w lokalnym katalogu na potrzeby przyszłych instalacji i mogą też służyć do instalacji bez dostępu do internetu.

Kroki instalacji:
- Pobierz [instalator OSGeo4W](https://download.osgeo.org/osgeo4w/v2/osgeo4w-setup.exe) i uruchom go.
- Wybierz _Instalacja ekspresowa_ i zaznacz _QGIS_, aby zainstalować _najnowsze wydanie_, i/lub _QGIS LTR_, aby zainstalować _wydanie z długoterminowym wsparciem_.

Zamiast instalacji _ekspresowej_ możesz też wybrać opcję _Instalacja zaawansowana_, przejść do sekcji _Pulpit_ i wskazać jeden lub więcej z następujących pakietów:
| Wydanie | Wersja | Pakiet | Opis |
| --- | --- | --- | --- |
| Najnowsze wydanie | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | qgis | Wydanie |
|  |  | qgis-rel-dev [[1]](#id1) | Conocna kompilacja nadchodzącego wydania punktowego |
| Wydanie długoterminowe | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | qgis-ltr | Wydanie |
|  |  | qgis-ltr-dev [[1]](#id1) | Wersja z codziennego budowania nadchodzącego wydania poprawkowego z długoterminowym wsparciem (Qt5) |
| Rozwój | {{< param "devversion" >}} gałąź główna | qgis-dev [[1]](#id1) | Wersja rozwojowa z codziennego budowania[[2]](#id2) |

{{< footnote "1" >}} Wersje z codziennego budowania to kompilacje do debugowania (zawierające komunikaty diagnostyczne, które programiści mogą wykorzystać, aby lepiej zrozumieć problemy z daną kompilacją).

{{< footnote "2" >}} Wersja 4.0 oznacza przejście na Qt6. We wcześniejszych wersjach QGIS obsługa Qt6 była eksperymentalna. Począwszy od wersji 4.0 obsługiwane jest tylko Qt6.

Pakiety wymienione w powyższej tabeli instalują tylko zależności niezbędne do uruchomienia QGIS. Odpowiadają im również metapakiety z przyrostkami `-full-free` i `-full`. Metapakiet `-full-free` zawiera dodatkowe, opcjonalne zależności używane przez niektóre popularne wtyczki (nieuwzględnione w domyślnej instalacji QGIS). Metapakiet `-full` zawiera wszystko z `-full-free`, a także rozszerzenia własnościowe, takie jak sterowniki Oracle, ECW i MrSID.

Instalacje w trybie Express korzystają z odpowiedniego wariantu `-full`, a samodzielne instalatory również są tworzone na podstawie tych zestawów pakietów OSGeo4W.

Warianty `-full-grids` zawierają opcjonalne siatki transformacyjne (tj. `-full` oraz pakiet `proj-data`). Na ich podstawie tworzone są samodzielne instalatory o bardzo dużym rozmiarze.

Przed instalacją dowolnej z codziennie budowanych wersji oprogramowania zapoznaj się z poniższymi [ostrzeżeniami](#warning).
# Linux
Większość dystrybucji Linuksa dzieli QGIS na kilka pakietów; prawdopodobnie będziesz potrzebować `qgis` i `qgis-python` (do uruchamiania wtyczek). Pakiety takie jak `qgis-grass` (lub `qgis-plugin-grass`) czy `qgis-server` możesz zainstalować, gdy będą potrzebne.

Poniżej znajdziesz szczegółowe instrukcje dla poszczególnych dystrybucji. Dla większości z nich dostępne są instrukcje instalacji stabilnej wersji QGIS oraz najnowszej kompilacji testowej QGIS (zwróć uwagę na [ostrzeżenie](#warning)).
## Debian / Ubuntu
### Szybki start
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
W następnej sekcji znajdziesz WSZYSTKIE możliwe sposoby instalacji różnych wersji QGIS w różnych wersjach Debiana/Ubuntu. Jeśli napotkasz problemy, zweryfikuj, czy twoja dystrybucja jest nadal wspierana, ponieważ repozytoria zawierają również starsze, **niewspierane** dystrybucje z ostatnią wersją QGIS, która była dla nich wspierana. Pamiętaj, że w międzyczasie mogły one przestać działać.

{{<rich-content-end >}}

{{<rich-box-end >}}

Po prostu zainstaluj najnowszą stabilną wersję QGIS ({{< param "version" >}}.x {{< param "codename" >}}) w swoim Debianie lub Ubuntu bez konieczności edytowania plików konfiguracyjnych.

{{<rich-box-start icon="🌀" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Chociaż w niektórych miejscach widzisz nazwę „Debian”, instrukcje działają również dla „Ubuntu”, ponieważ na naszym serwerze jedna z tych nazw jest w rzeczywistości dowiązaniem symbolicznym do drugiej.

{{<rich-content-end >}}

{{<rich-box-end >}}

Najpierw zainstaluj narzędzia potrzebne do wykonania tych instrukcji:
```
sudo apt install gnupg software-properties-common
```
Teraz zainstaluj klucz do podpisywania QGIS, aby oprogramowanie QGIS z repozytorium QGIS było uznawane za zaufane i mogło zostać zainstalowane:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Dodaj repozytorium QGIS z najnowszą stabilną wersją QGIS ({{< param "version" >}}.x {{< param "codename" >}}) do `/etc/apt/sources.list.d/qgis.sources`. Otwórz plik w edytorze tekstu (np. `sudo editor /etc/apt/sources.list.d/qgis.sources`) i wklej poniższą zawartość (zastąp `your-distributions-codename` nazwą kodową swojej dystrybucji, zobacz [Dostępne nazwy kodowe](#available-codenames)):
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
##### Uwaga
Wartość `Suites` w powyższych wierszach zależy od twojej dystrybucji. Polecenie `lsb_release -cs` wyświetli nazwę twojej dystrybucji.

W niektórych dystrybucjach (takich jak Linux Mint) polecenie `. /etc/os-release; echo "$UBUNTU_CODENAME"` wyświetli prawidłową nazwę dystrybucji.

Zobacz [Dostępne nazwy kodowe](#available-codenames).

{{<rich-content-end >}}

{{<rich-box-end >}}

Zapisz i zamknij plik, a następnie zaktualizuj informacje o repozytoriach:
```
sudo apt update
```
Aby zainstalować QGIS, wykonaj:
```
sudo apt install qgis qgis-plugin-grass
```
{{<rich-box-start icon="✍️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Dodaj `qgis-server` do powyższej linii, jeśli chcesz również zainstalować QGIS Server

{{<rich-content-end >}}

{{<rich-box-end >}}
### Repozytoria
Domyślne repozytoria oprogramowania Debiana i Ubuntu często zawierają starsze wersje QGIS.

Aby uzyskać nowsze wersje, musisz dodać alternatywne repozytoria oprogramowania, dopisując jedną z poniższych linii deb do pliku `/etc/apt/sources.list.d/qgis.sources`.

Nasze główne repozytorium zawiera wiele odmian pakietów dla różnych wersji **Debiana i Ubuntu** korzystających z zależności udostępnianych przez dane dystrybucje.

Dla Ubuntu udostępnialiśmy też w osobnym repozytorium dodatkowe pakiety oparte na [ubuntugis](https://launchpad.net/~ubuntugis), które zawierało nowsze wersje innych pakietów GIS niż samo Ubuntu w wydaniach LTS. Jeśli chcesz z nich korzystać, musisz również dodać repozytorium PPA ubuntugis-unstable do pliku /etc/apt/sources.list.d/qgis.list (zobacz [dokumentację ubuntugis](https://trac.osgeo.org/ubuntugis/wiki/UbuntuGISRepository)).

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Pakiety dla danego wydania są tworzone tylko raz, krótko po opublikowaniu nowej wersji. Ponieważ w niestabilnych, jeszcze niewydanych wersjach Debiana (testing) oraz w ubuntugis-unstable mogą zmieniać się biblioteki, pakiety dla tych środowisk mogą prędzej czy później przestać działać, gdy wraz z rozwojem Debiana, Ubuntu lub ubuntugis-unstable zmienią się ich pakiety używane jako zależności QGIS. W takiej sytuacji możesz:
- przejść na stabilną wersję Debiana i używać opublikowanych dla niej pakietów,
- poczekać na kolejne wydanie poprawkowe (planowane na {{< param "nextpointreleasedate" >}}), które ukazuje się co miesiąc i będzie zawierać zaktualizowane zależności,
- przełączyć się na repozytorium kompilacji nocnych (dostępne dla **dwóch** gałęzi wydań oraz gałęzi master), którego pakiety są regularnie przebudowywane i również automatycznie uwzględnią zaktualizowane zależności, lub
- zbudować własny zestaw pakietów (zobacz [budowanie pakietów Debiana](https://github.com/qgis/QGIS/blob/master/INSTALL.md#310-building-debian-packages)).

{{<rich-content-end >}}

{{<rich-box-end >}}

Gałęzie pakietów:
| Wydanie | Wersja | Opis | Repozytorium |
| --- | --- | --- | --- |
| Najnowsze wydanie | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} | Wydania do **Debiana i Ubuntu** | https://qgis.org/debian <br> https://qgis.org/ubuntu |
|  |  | Wydanie z zależnościami z ubuntugis-unstable | https://qgis.org/ubuntugis |
|  |  | Conocna kompilacja nadchodzącego wydania punktowego do Debiana i Ubuntu | https://qgis.org/debian-nightly-release <br> https://qgis.org/ubuntu-nightly-release |
|  |  | Codzienne budowanie oprogramowania nadchodzącego wydania poprawkowego z zależnościami z ubuntugis-unstable | https://qgis.org/ubuntugis-nightly-release |
| Repozytorium wydania z długoterminowym wsparciem | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | Wydania do **Debiana i Ubuntu** | https://qgis.org/debian-ltr https://qgis.org/ubuntu-ltr |
|  |  | Wydanie z zależnościami z ubuntugis-unstable | https://qgis.org/ubuntugis-ltr |
|  |  | Conocna kompilacja nadchodzącego wydania punktowego do Debiana i Ubuntu | https://qgis.org/debian-nightly-ltr <br> https://qgis.org/ubuntu-nightly-ltr |
|  |  | Codzienne budowanie oprogramowania nadchodzącego wydania poprawkowego z zależnościami z ubuntugis-unstable | https://qgis.org/ubuntugis-nightly-ltr |
| Wersja rozwojowa | {{< param "devversion" >}} gałąź główna | Codzienne budowanie oprogramowania dla **Debiana i Ubuntu** [[2]](#id2) | https://qgis.org/debian-nightly <br> https://qgis.org/ubuntu-nightly |
|  |  | Codzienne budowanie oprogramowania z zależnościami z ubuntugis-unstable [[2]](#id2) | https://qgis.org/ubuntugis-nightly |

{{< footnote "2" >}} Codzienne kompilacje są kompilacjami do debugowania (zawierają komunikaty diagnostyczne)

<small>
Następne wydanie poprawkowe: {{< param "nextpointreleasedate" >}}

Następne wydanie: {{< param "nextreleasedate" >}}

(Więcej dat znajdziesz w harmonogramie wydań na stronie [Plan rozwoju]({{< ref "resources/roadmap" >}})) </small>
#### Obsługiwane wersje dystrybucji:{#available-codenames }
| Dystrybucja | Wersja | Nazwa kodowa | Tylko LTR[[1]](#id1) | ubuntugis[[2]](#id2) |
| --- | --- | --- | --- | --- |
| Debian | 12.x (oldstable) | bookworm | tak |  |
|  | 13.x (stable) | trixie[[3]](#id3) |  |  |
|  | niestabilna | sid |  |  |
| Ubuntu | 26.04 (LTS) | resolute[[5]](#id5) |  |  |
|  | 25.10 | questing[[4]](#id4) |  |  |
|  | 25.04 | plucky[[3]](#id3) |  |  |
|  | 24.04 (LTS) | noble | tak | tak |
|  | 22.04 (LTS) | jammy | tak | tak |

{{< footnote "1" >}} zależności dostępne w Debianie/Ubuntu nie są gotowe do obsługi QGIS 4 (zbyt stare wersje Qt6 lub zależnego pakietu, Pythona lub sip)

{{< footnote "2" >}} kompilacje oparte na zależnościach z ubuntugis

{{< footnote "3" >}} począwszy od wersji 3.40.8/3.44.0

{{< footnote "4" >}} począwszy od wersji 3.40.11/3.44.3

{{< footnote "5" >}} począwszy od wersji 4.0.1/3.44.9

Aby korzystać z archiwum QGIS, musisz najpierw dodać klucz publiczny repozytorium tego archiwum:
```
wget https://download.qgis.org/downloads/qgis-archive-keyring.gpg
gpg --no-default-keyring --keyring ./qgis-archive-keyring.gpg --list-keys
```
Polecenie powinno zwrócić:
```
./qgis-archive-keyring.gpg
--------------------------
pub   rsa4096 2022-08-08 [SCEA] [expires: 2027-08-08]
      2D7E3441A707FDB3E7059441D155B8E6A419C5BE
uid           [ unknown] QGIS Archive Automatic Signing Key (2022-2027) <qgis-developer@lists.osgeo.org>
```
Po zweryfikowaniu wyniku możesz zainstalować klucz za pomocą:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo cp qgis-archive-keyring.gpg /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Możesz też pobrać klucz bezpośrednio, bez ręcznej weryfikacji:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Po umieszczeniu zbioru kluczy we właściwym miejscu możesz dodać repozytorium. Utwórz lub otwórz do edycji plik `/etc/apt/sources.list.d/qgis.sources` (np. `sudo editor /etc/apt/sources.list.d/qgis.sources`) i dodaj następującą treść (zastąp `*repository*` i `*codename*` wartościami z powyższej tabeli):
```
Types: deb deb-src
URIs: *repository*
Suites: *codename*
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Przykład dla najnowszego wydania z długoterminowym wsparciem dla Ubuntu 22.04 Jammy:
```
Types: deb deb-src
URIs: https://qgis.org/ubuntu-ltr
Suites: jammy
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Następnie wpisz poniższe polecenia, aby zainstalować QGIS:
```
sudo apt update
sudo apt install qgis qgis-plugin-grass
```
Jeśli chcesz zainstalować QGIS Server, wpisz:
```
sudo apt update
sudo apt install qgis-server --no-install-recommends --no-install-suggests
# if you want to install server Python plugins
apt install python3-qgis
```
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Prosimy o usunięcie wszelkich pakietów QGIS i GRASS zainstalowanych z innych repozytoriów przed dokonaniem aktualizacji.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Flatpak
{{<rich-box-start icon="💡" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Flatpak to uniwersalny format pakietów dla wszystkich dystrybucji Linuksa. Pakiety są odizolowane od systemu, co może przynieść korzyści pod względem bezpieczeństwa i stabilności. Na przykład możesz korzystać z najnowszej wersji QGIS w stabilnej dystrybucji.

Pakiety Flatpak są domyślnie instalowane dla wszystkich użytkowników, ale można je też zainstalować tylko dla jednego użytkownika, używając argumentu `--user`.

Tylko użytkownicy z uprawnieniami `sudo` mogą zmieniać aplikacje i repozytoria Flatpak zainstalowane dla całego systemu, ale wszyscy użytkownicy mogą je aktualizować. Może to być przydatne na zarządzanych komputerach.

{{<rich-content-end >}}

{{<rich-box-end >}}

Społeczność Flathub utrzymuje pakiet Flatpak wyłącznie dla stabilnej wersji QGIS.

Ogólne wskazówki dotyczące instalacji znajdziesz na [stronie internetowej Flathub](https://flatpak.org/setup).

[Tutaj znajdziesz QGIS na Flathub](https://flathub.org/apps/details/org.qgis.qgis).

Aby zainstalować:
```
flatpak install flathub org.qgis.qgis
```
Pojawi się prośba o wybór wersji QGIS, której chcesz używać.

Aplikacja powinna pojawić się w menu aplikacji. Możesz też użyć tego polecenia:
```
flatpak run org.qgis.qgis
```
Aby zaktualizować aplikacje Flatpak, w tym QGIS:
```
flatpak update
```
W niektórych dystrybucjach do wyświetlania okien dialogowych plików może być też konieczne zainstalowanie pakietu `xdg-desktop-portal` wraz z pakietem `xdg-desktop-portal-gtk`, `xdg-desktop-portal-kde` lub `xdg-desktop-portal-cosmic`.

Zobacz [pliki Flathub tutaj](https://github.com/flathub/org.qgis.qgis) i [zgłoś problemy tutaj](https://github.com/flathub/org.qgis.qgis/issues).
### Pokaż wersję środowiska uruchomieniowego
Jeśli potrzebujesz poniższych dodatków, warto wiedzieć, z którego środowiska uruchomieniowego korzysta QGIS:
```
flatpak info org.qgis.qgis --show-runtime
```
### Obsługa rozszerzeń
Jeśli musisz zainstalować dodatkowe moduły Pythona, ponieważ wymaga ich wtyczka, możesz zainstalować moduł za pomocą następującego polecenia (tutaj instalujemy moduł `scipy`):
```
flatpak run --devel --command=pip3 org.qgis.qgis install scipy --user

# NOTE: you will likely get an error like: "error: runtime/org.kde.Sdk/x86_64/VERSION not installed" then also do:
flatpak install runtime/org.kde.Sdk/x86_64/VERSION
```
### Renderowanie HTML
Jeśli chcesz używać HTML, na przykład w układach map, potrzebujesz `QtWebkit`. Możesz go zainstalować za pomocą interfejsu wiersza poleceń flatpak
```
flatpak install app/io.qt.qtwebkit.BaseApp/x86_64/VERSION
# ⚠️ WARNING: This is considered insecure and is therefore not provided by default.
```
## Fedora
{{<rich-box-start icon="🙋‍♂️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Instalowanie aplikacji klienckich i serwerowych na tym samym komputerze nie jest powszechną praktyką.

{{<rich-content-end >}}

{{<rich-box-end >}}

Pobierz pakiety dla wariantów Fedory za pomocą `dnf`, wpisując:
```
sudo dnf install qgis python3-qgis qgis-grass qgis-server
```
Jeśli korzystasz z **Fedora Atomic Desktops**, masz 3 możliwości:
1. Zainstaluj wersję Flatpak

Flatpak to zalecany sposób instalowania pakietów w Fedora Atomic Desktops, [przejdź do instrukcji](#flatpak).
2. Zainstaluj QGIS w systemie

To najłatwiejsza metoda, która pozwala oszczędzić dane i miejsce na dysku, ale nieco spowolni aktualizacje systemu
```
rpm-ostree install qgis python3-qgis qgis-grass qgis-server
```
3. Zainstaluj w środowisku toolbox lub distrobox

Postępuj zgodnie z [instrukcjami](#distrobox--toolbx) dla `toolbx` i `distrobox`.

Fedora korzysta naprzemiennie z bieżącego wydania QGIS i wydań LTR. Niestabilna gałąź „Rawhide” będzie dostarczać nowsze, ale potencjalnie zawierające błędy wersje QGIS.
| Dystrybucja | Wersja | Wersja QGIS |
| --- | --- | --- |
| Fedora | 40 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} |
|  | 41 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote">}} |
|  | 42 | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} |

Zawsze aktualne informacje o wersjach:
- [QGIS](https://packages.fedoraproject.org/pkgs/qgis/qgis)
- [QGIS-GRASS](https://packages.fedoraproject.org/pkgs/qgis/qgis-grass)

## NixOS
Pakiety najnowszej wersji stabilnej oraz wersji LTR są [dostępne w nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=qgis). Możesz także uruchamiać najnowsze wersje rozwojowe jednym poleceniem.
### Podstawowa instalacja
**Użycie tymczasowe:**
```
nix-shell -p qgis --command qgis
```
lub
```
nix-shell -p qgis-ltr  --command qgis
```
**Lub dodaj QGIS do pliku configuration.nix w NixOS, aby stał się częścią instalacji systemu:**

Dla wersji LTR:
```  
  environment.systemPackages = [
    pkgs.qgis-ltr
  ];
```
Dla najnowszej wersji stabilnej:
```
environment.systemPackages = [
    pkgs.qgis
  ];
```
### Uruchamianie migawek wersji rozwojowych - zdalnie
Możesz uruchamiać rozwojowe wersje QGIS jednym poleceniem bezpośrednio z GitHuba, dla dowolnej rewizji Git (późniejszej niż 9 lipca 2025) z gałęzi lub PR. Nix automatycznie zbuduje i uruchomi wskazaną wersję.

Aby uruchomić QGIS z bieżącego commitu gałęzi master:
```
nix run github:qgis/QGIS#qgis
```
Aby uruchomić określoną rewizję:
```
nix run github:qgis/QGIS/<git revision>#qgis
```
Aby uruchomić wersję z propozycji zmian lub gałęzi:
```
nix run github:qgis/QGIS/<git branch>#qgis
```
### Uruchamianie migawek wersji rozwojowych - lokalnie
Jeśli masz lokalną kopię roboczą repozytorium Git QGIS, możesz uruchomić QGIS z lokalnego drzewa kodu źródłowego:
```
nix run .#qgis
```
Możesz też utworzyć środowisko programistyczne, wykonując następujące polecenie w katalogu głównym lokalnej kopii roboczej repozytorium Git QGIS:
```
nix develop
```
Po wykonaniu tego polecenia w terminalu zobaczysz dodatkowe instrukcje dotyczące budowania.
### Uruchamianie z dodatkowymi pakietami Pythona:
Ze względu na izolację pakietów Nix musisz nadpisać pakiet, jeśli chcesz, aby dodatkowe pakiety Pythona były dostępne w QGIS. Na przykład, aby uruchomić QGIS z bibliotekami Pythona numpy, geopandas i rasterio, możesz wykonać:

**Użycie tymczasowe:**
```
nix-shell -p \
      'qgis.override { extraPythonPackages = (ps: [ ps.numpy ps.future ps.geopandas ps.rasterio ps.debugpy ]);}' \
      --command "qgis"
```
**Lub dodaj QGIS do pliku configuration.nix w NixOS, aby stał się częścią instalacji systemu:**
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
Pakiety najnowszego wydania stabilnego i wydania LTR o nazwach `qgis` i `qgis-ltr` są dostępne w następujących repozytoriach:
| Dystrybucja | Repozytorium |
| --- | --- |
| Tumbleweed | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Tumbleweed/ |
| Leap 15.2 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.2/ |
| Leap 15.1 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.1/ |
| Factory ARM | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_ARM/ |
| Factory PowerPC | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_PowerPC/ |
| SLE 15 SP1 Backports | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports/ |
| SLE 15 SP1 Backports debug | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports_debug/ |

Wszystkie pakiety posiadają obsługę GRASS i Pythona.

Wszystkie repozytoria openSUSE Geo znajdziesz tutaj: https://download.opensuse.org/repositories/Application:/Geo/

Zainstaluj QGIS tym poleceniem:
```
sudo zypper in qgis qgis-plugin-grass 
```
W OpenSUSE microOS, Kalpa, Aeon i innych niemodyfikowalnych wariantach skorzystaj z [instrukcji](#distrobox--toolbx) dotyczących `distrobox`. Instalacja w systemie bazowym jest możliwa, ale niezalecana.
## Mandriva
### Stabilna wersja QGIS
Bieżąca wersja:
```
urpmi qgis-python qgis-grass
```
## Slackware
### Stabilna wersja QGIS
Pakiety na https://slackbuilds.org/result/?search=qgis
## Arch Linux
### Stabilna wersja QGIS
Stabilna wersja QGIS jest dostępna w oficjalnym repozytorium Arch Linux : https://archlinux.org/packages/extra/x86_64/qgis/

Zainstaluj poleceniem:
```
pacman -S qgis
```
### QGIS LTR
Wydanie QGIS z długoterminowym wsparciem jest dostępne w AUR (repozytorium użytkowników Arch).

Zainstaluj za pomocą yaourt lub innego menedżera pakietów obsługującego AUR:
```
yaourt -S qgis-ltr
```
Informacje o błędach i innych aspektach działania znajdziesz w komentarzach tutaj: https://aur.archlinux.org/packages/qgis-ltr/
### Testowa wersja QGIS
Wersja testowa QGIS jest dostępna w AUR (Arch User Repository).

Zainstaluj za pomocą yaourt lub innego menedżera pakietów obsługującego AUR:
```
yaourt -S qgis-git
```
Informacje o błędach i innych aspektach działania znajdziesz w komentarzach tutaj: https://aur.archlinux.org/packages/qgis-git
## Spack
Spack to niezależny od dystrybucji menedżer pakietów dla systemu Linux, rozwijany z myślą o obliczeniach o wysokiej wydajności.

Ogólne informacje o instalacji Spack: https://github.com/spack/spack

Informacje o pakiecie QGIS na stronie internetowej Spack: https://packages.spack.io/package.html?name=qgis

Aby zainstalować:
```
spack install qgis
```
co buduje i instaluje od podstaw QGIS oraz **wszystkie** zależności. Następnie z QGIS można korzystać za pomocą:
```
spack load qgis
```
Jeśli trzeba zainstalować dodatkowe pakiety Pythona, zaleca się korzystanie ze środowiska Spack. Na przykład:
```
spack env create myenv
spack env activate -p myenv
spack add qgis py-lz4
spack install
```
Problemy związane ze Spack należy zgłaszać pod adresem: https://github.com/spack/spack/issues
## Distrobox i Toolbx
Aby zainstalować QGIS w dowolnym systemie Linux, możesz też użyć `distrobox` lub `toolbx`. Narzędzia te pozwalają zainstalować popularne dystrybucje, takie jak Fedora, OpenSUSE czy Ubuntu, wewnątrz kontenera. Może to być inna wersja niż wersja głównego systemu operacyjnego, co pozwala korzystać z nowszej, testowej lub bardziej stabilnej wersji QGIS.

{{<rich-box-start icon="🙋‍♀️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
OpenSUSE oraz oparte na Fedorze systemy uBlue mają preinstalowany `distrobox`, a Fedora preinstaluje `toolbx` w swoich systemach „Atomic Desktops”. `distrobox` umożliwia łatwą integrację ze środowiskiem graficznym, natomiast w przypadku `toolbx` musisz samodzielnie dodać wpis pulpitu. W `distrobox` i `toolbx` możesz używać wszystkich dostępnych obrazów systemów, mimo że `distrobox` wyświetla więcej dostępnych opcji.

{{<rich-content-end >}}

{{<rich-box-end >}}

Aby skonfigurować kontener distrobox, tutaj na przykładzie OpenSUSE Tumbleweed:
```
distrobox-create box -i registry.opensuse.org/opensuse/toolbox:latest

distrobox-enter box
sudo zypper in qgis
distrobox-export --app qgis qgis-plugin-grass
```
Zaktualizuj QGIS w kontenerze distrobox:
```
distrobox upgrade --all
```
Aby utworzyć kontener toolbx:
```
toolbox create box -i registry.fedoraproject.org/fedora-toolbox:rawhide

toolbox enter box
sudo dnf install qgis qgis-grass python3-qgis
```
Zaktualizuj QGIS w kontenerze toolbx:
```
toolbx run -c box sudo dnf update
```
# Mac OS X / macOS
## Pakiety binarne (instalatory)
Oficjalne, podpisane i poddane notaryzacji instalatory typu „wszystko w jednym” dla macOS można pobrać ze [strony pobierania QGIS]({{< ref "download" >}}). Są zgodne z systemem High Sierra (10.14) i nowszymi na urządzeniach Intel x64 oraz Apple silicon (ARM).

Po pobraniu QGIS otwórz plik DMG. Przeciągnij i upuść aplikację QGIS do katalogu Aplikacje.
| Wydanie | Wersja | Pakiet | Alternatywa |
| --- | --- | --- | --- |
| Najnowsze wydanie | {{< param "release" >}} {{< param "codename" >}} | [Instalator]({{< param "lr_dmg" >}}) [Suma kontrolna]({{< param "lr_dmg_sha" >}}) | [Torrent]({{< param "lr_dmg_torrent" >}}) [Magnet]({{< param "lr_dmg_magnet" >}}) [Metalink]({{< param "lr_dmg_meta4" >}}) |
| Wydanie długoterminowe | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalator]({{< param "ltr_dmg" >}}) [Suma kontrolna]({{< param "ltr_dmg_sha" >}}) | [Torrent]({{< param "ltr_dmg_torrent" >}}) [Magnet]({{< param "ltr_dmg_magnet" >}}) [Metalink]({{< param "ltr_dmg_meta4" >}}) |

## MacPorts
System zarządzania pakietami [MacPorts](https://www.macports.org) oferuje zarówno najnowsze wydanie QGIS 3.x (port `qgis3`), jak i wersję z długoterminowym wsparciem (port `qgis3-ltr`). W ten sposób zainstalujesz QGIS dla natywnej architektury Intel x64 lub Apple silicon. Główne zależności programowe, takie jak GDAL, PDAL i GRASS GIS, są zwykle w najnowszych dostępnych wersjach.

[Instalację i aktualizację MacPorts](https://guide.macports.org) oraz aktualizację _portów_ przeprowadza się w _Terminalu_. Sam QGIS jest jednak instalowany jako pakiet aplikacji w `/Applications/MacPorts/QGIS3.app`.

Uzyskaj informacje o porcie:
```
sudo port info qgis3
```
Zainstaluj port, np. z GRASS GIS:
```
sudo port install qgis3 +grass
```
Zaktualizuj:
```
sudo port selfupdate
sudo port upgrade outdated
```
{{<rich-box-start icon="👩‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Jednoczesne zainstalowanie Homebrew i MacPorts powoduje niezgodności i niemal na pewno doprowadzi do konfliktów. Jeśli zdecydujesz się zainstalować jeden z tych systemów zarządzania pakietami, musisz odinstalować drugi.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Stare wydania
Poprzednie wydania oficjalnego instalatora można pobrać z https://qgis.org/downloads/macos/.

Poprzednie wydania instalatora kyngchaos można pobrać z https://www.kyngchaos.com/software/archive/qgis/. Najstarsze instalatory obsługują macOS 10.4 Tiger.
# FreeBSD
## Stabilna wersja QGIS
Aby zainstalować QGIS z pakietów binarnych, wpisz
```
pkg install qgis
```
Aby dostosować ustawienia kompilacji, możesz też zbudować QGIS z portów FreeBSD
```
cd /usr/ports/graphics/qgis
make install clean
```
## QGIS LTR
Aby zainstalować QGIS z pakietów binarnych, wpisz
```
pkg install qgis-ltr
```
Aby dostosować ustawienia kompilacji, możesz też zbudować QGIS z portów FreeBSD
```
cd /usr/ports/graphics/qgis-ltr
make install clean
```
# OpenBSD
QGIS — wersja stabilna

Aby zainstalować QGIS z pakietu pochodzącego od zewnętrznego dostawcy
```
pkg_add qgis
```
Zobacz:
- https://openbsd.app/?search=qgis dla OpenBSD -stable
- https://openbsd.app/?search=qgis&current=on dla OpenBSD -current

# Obrazy kontenerów
Eksperymentalne obrazy kontenerów JupyterLab QGIS dla wielu architektur (z akceleracją GPU).
- Bieżące warianty `os/arch`: `linux/amd64`, `linux/arm64/v8`
  - Uruchom na układach Apple serii M za pomocą [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - lub za pomocą [Podman Desktop](https://podman-desktop.io) (w trybie bez uprawnień roota).
- Obrazy bazowe: [Debian](https://hub.docker.com/_/debian) i [Ubuntu](https://hub.docker.com/_/ubuntu)
  - Obrazy z akceleracją GPU są oparte na [CUDA](https://hub.docker.com/r/nvidia/cuda) (Ubuntu).
- [TurboVNC](https://turbovnc.org): Wysokowydajna wersja VNC
  - Obrazy oparte na CUDA uruchamiają [VirtualGL](https://virtualgl.org), aby przyspieszyć działanie aplikacji OpenGL.
- Sam Python – bez [Conda](https://github.com/conda/conda) / [Mamba](https://github.com/mamba-org/mamba)

{{<rich-box-start icon="🧑‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Wiadomo, że obrazy kontenerów JupyterLab QGIS dla `linux/arm64/v8` ulegają losowym awariom na układach Apple z serii M.

Akceleracja GPU wymaga procesora graficznego NVIDIA, sterownika NVIDIA dla systemu Linux oraz zestawu narzędzi NVIDIA Container Toolkit.

{{<rich-content-end >}}

{{<rich-box-end >}}

Więcej informacji znajdziesz na stronie <https://github.com/b-data/jupyterlab-qgis-docker-stack>.
## Stabilna wersja QGIS
Aby uruchomić kontener z najnowszą stabilną wersją QGIS, wpisz polecenie
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base
```
Aby uruchomić kontener z akceleracją GPU i najnowszą stabilną wersją QGIS, wpisz polecenie
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base
```
## QGIS LTR
Aby uruchomić kontener z najnowszą wersją QGIS LTR, wpisz polecenie
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:ltr
```
Aby uruchomić kontener z akceleracją GPU i najnowszą wersją QGIS LTR, wpisz polecenie
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:ltr
```
## Wersja QGIS
Aby uruchomić kontener z określoną wersją QGIS, wpisz polecenie
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🐳" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Obrazy kontenerów w serwisie Quay są dostępne dla wersji QGIS ≥ 3.40.4.

Dla wersji QGIS od 3.28.4 do 3.40.3 użyj `glcr.b-data.ch/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}

Aby uruchomić kontener z akceleracją GPU i określoną wersją QGIS, wpisz polecenie
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🔥" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Obrazy kontenerów z akceleracją GPU w serwisie Quay są dostępne dla wersji QGIS ≥ 3.40.4.

Dla wersji QGIS od 3.34.0 do 3.40.3 użyj `glcr.b-data.ch/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}
# Ostrzeżenie o QGIS Testing
{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Ostrzeżenie
Oprócz stabilnej wersji QGIS na niektórych platformach dostępne są pakiety testowe QGIS. Wersja testowa QGIS zawiera jeszcze niewydane oprogramowanie, nad którym obecnie trwają prace. Pakiety te udostępniamy wyłącznie do testowania osobom, które chcą wypróbować nowe wersje na wczesnym etapie, aby mogły sprawdzić, czy błędy zostały naprawione i czy nie pojawiły się nowe. Choć dokładamy starań, aby uniknąć awarii, oprogramowanie może w każdej chwili przestać działać lub uszkodzić twoje dane. Zachowaj ostrożność. Ostrzegaliśmy!

{{<rich-content-end >}}

{{<rich-box-end >}}
# Instalacja ze źródeł
W [uwagach dotyczących instalacji dla programistów](https://github.com/qgis/QGIS/blob/master/INSTALL.md) znajdziesz informacje o tym, jak zbudować i zainstalować QGIS z kodu źródłowego na różnych obsługiwanych przez nas platformach.

{{<content-end >}}
