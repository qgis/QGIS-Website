---
draft: false
sidebar: true
subtitle: ''
title: Zgłaszanie błędów
type: page

---
{{<content-start >}}
# Błędy, zgłoszenia i zagadnienia
QGIS to projekt rozwijany w dużej mierze przez wolontariuszy, będący dziełem zaangażowanego zespołu programistów, autorów dokumentacji, tłumaczy i osób wspierających. Mimo starań zespołu, by wydawać QGIS bez błędów, niektóre z nich mogą pozostać. Jeśli znajdziesz błąd lub chcesz, by dodano nowe funkcje, zgłoś to!
## Gdzie zgłaszać?
Każda część projektu QGIS ma wydzielone miejsce, w którym można przesyłać zgłoszenia (propozycje nowych funkcji lub błędy), zarządzać nimi i je omawiać. Poniższa tabela wskazuje właściwe repozytorium do przesłania zgłoszenia w zależności od obszaru, w którym napotkano problem:
| Obszar, w którym znaleziono błąd lub którego dotyczy propozycja nowej funkcji | Miejsce przesyłania zgłoszeń |
| --- | --- |
| Aplikacje (QGIS Desktop, QGIS Server) | https://github.com/qgis/QGIS/issues |
| Strona internetowa QGIS (https://qgis.org) | https://github.com/qgis/QGIS-Website/issues |
| Dokumentacja QGIS (https://docs.qgis.org) | https://github.com/qgis/QGIS-Documentation/issues |
| API C++ (https://qgis.org/api) | https://github.com/qgis/QGIS/issues |
| API PyQGIS (https://qgis.org/pyqgis) | https://github.com/qgis/QGIS/issues (w sprawie treści) i https://github.com/qgis/pyqgis/issues (w sprawie formatowania) |
| Strona internetowa wtyczek QGIS (https://plugins.qgis.org) | https://github.com/qgis/QGIS-Plugins-Website/issues |
| Strona internetowa QGIS Hub (https://hub.qgis.org) | https://github.com/qgis/QGIS-Hub-Website/issues |
| Strona internetowa QGIS Planet (https://planet.qgis.org) | https://github.com/qgis/QGIS-Planet-Website/issues |
| Strona internetowa dziennika zmian QGIS (https://changelog.qgis.org) | https://github.com/kartoza/prj.app/issues |
| Strona internetowa QGIS Feed (https://feed.qgis.org) | https://github.com/qgis/qgis-feed/issues |
| Wtyczki zewnętrzne | Repozytorium autora wskazane w opisie wtyczki |

Jeśli potrzebujesz pomocy lub masz pytania, skontaktuj się z nami za pośrednictwem [list dyskusyjnych]({{< ref "community/organisation/mailinglists" >}}).
## Zgłaszanie problemów z aplikacjami QGIS
Zgłoszenia problemów z aplikacjami QGIS (QGIS Desktop i QGIS Server) są dostępne w serwisie [Github](https://github.com/qgis/QGIS/issues). Aby przesłać lub skomentować raport, musisz się zarejestrować i zalogować.
### Zanim zgłosisz problem
Zanim zgłosisz problem, sprawdź, czy korzystasz z obecnie wspieranej wersji {{< param "ltrrelease" >}} lub {{< param "release" >}} albo z wersji rozwojowej {{< param "devversion" >}} (zobacz też [Harmonogram wydań]({{< ref "resources/roadmap#release-schedule" >}})), i przejrzyj obecnie otwarte zgłoszenia, aby upewnić się, że nie tworzysz duplikatu. Jeśli masz dodatkowe informacje o problemie, możesz dodać je do istniejącego zgłoszenia. Wtyczki innych autorów również mogą powodować problemy. Jeśli masz takie wtyczki zainstalowane, sprawdź też, czy problem nadal daje się odtworzyć bez nich. Nie zgłaszaj wielu niepowiązanych błędów w jednym raporcie.

Po zalogowaniu dostępny jest przycisk `New Issue`. Wybierz go i postępuj zgodnie z wyświetlonymi instrukcjami.

Przed wysłaniem raportu sprawdź jego formatowanie, klikając „Podgląd”. Unikaj edytowania istniejących raportów, chyba że poprawiasz literówki. W pozostałych przypadkach lepiej dodawać kolejne komentarze.
#### Tworzenie śladu stosu wywołań
W razie awarii przydatne może być dołączenie śladu stosu wywołań, ponieważ błąd może nie dać się odtworzyć na innym komputerze.

W systemie Linux QGIS automatycznie próbuje użyć `gdb`, aby połączyć się z procesem ulegającym awarii i wygenerować ślad stosu. Niektóre dystrybucje blokują jednak możliwość podłączania debugerów do działających procesów. W takim przypadku `gdb` wyświetla jedynie niezbyt przydatny komunikat, taki jak:

QGIS zakończył działanie po otrzymaniu sygnału 11Nie można podłączyć się do procesu. Jeśli twój uid jest zgodny z uid procesu docelowego, sprawdź ustawienie /proc/sys/kernel/yama/ptrace_scope lub spróbuj ponownie jako użytkownik root. Więcej szczegółów znajdziesz w /etc/sysctl.d/10-ptrace.conf ptrace: Operacja niedozwolona. Nie wybrano wątku Brak stosu. gdb zwrócił 0 Przerwano (zrzut pamięci)

W takim przypadku ponownie włącz tę opcję, ustawiając `kernel.yama.ptrace_scope` na 0 w pliku `/etc/sysctl.d/10-ptrace.conf` (lub `/etc/sysctl.conf` albo innym pliku w `/etc/sysctl.d/`), i wykonaj `sysctl -p` jako root. Gdy następnie odtworzysz awarię, zamiast tego komunikatu zostanie wyświetlony ślad stosu.

Jeśli nie możesz odtworzyć awarii, w bieżącym katalogu nadal powinien znajdować się zrzut pamięci, który można przeanalizować już po zakończeniu procesu. Nosi on nazwę `core`, choć w niektórych systemach nazwa pliku może zawierać kropkę, a po niej identyfikator procesu.

W niektórych dystrybucjach tworzenie zrzutów pamięci również jest wyłączone. Jeśli podczas awarii pojawia się jedynie `Aborted` zamiast `Aborted (core dumped)`, przed uruchomieniem QGIS wykonaj `ulimit -c unlimited`. Możesz też dodać to polecenie do swojego pliku `.profile`, aby tworzenie zrzutów było zawsze włączone po zalogowaniu.

Aby wygenerować ślad stosu z pliku zrzutu pamięci, uruchom `gdb /path/to/the/qgis/binary core`. Plik binarny to zwykle `/usr/bin/qgis` lub `/usr/bin/qgis.bin` w systemie Debian z zainstalowaną wtyczką GRASS. W `gdb` wykonaj `bt`, aby wygenerować ślad stosu.
#### Komunikaty dziennika w systemie Windows
Codziennie budowana wersja w [OSGeo4W](https://trac.osgeo.org/osgeo4w) (pakiet qgis-dev) generuje komunikaty diagnostyczne, które można przeglądać za pomocą [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview). Jeśli problem trudno odtworzyć, komunikaty te mogą pomóc ustalić, w którym miejscu QGIS ulega awarii.
## Zgłaszanie problemów ze stroną internetową lub dokumentacją QGIS
Projekt QGIS udostępnia aktywną [stronę internetową](https://qgis.org) i obszerną [dokumentację](https://qgis.org/en/docs/index.html). Jeśli mimo naszych starań znajdziesz nieaktualne informacje, błędne lub niejasne stwierdzenie albo zauważysz brak ważnych informacji, zachęcamy do zgłoszenia tego.

Główne źródła tych dokumentów są przechowywane i zarządzane w repozytoriach GitHub, więc aby zgłaszać błędy lub przesyłać poprawki, musisz mieć konto w serwisie GitHub i się zalogować.

Na początek [utwórz konto w serwisie GitHub](https://github.com/join).

Następnie wybierz odpowiednie repozytorium:
- https://github.com/qgis/QGIS-Documentation/issues dla dokumentacji QGIS
- https://github.com/qgis/QGIS-Website/issues dla strony internetowej

Sprawdź, czy problem, który chcesz zgłosić, nie został już zgłoszony.

Kliknij **Nowe zgłoszenie**, wpisz tytuł i jasny opis problemu.

Po zakończeniu kliknij **Wyślij nowe zgłoszenie**.

Uwaga

U dołu każdej strony w witrynie znajduje się link `Fix me`, który pomaga bezpośrednio poprawić tę stronę i przesłać propozycję zmian.

Ta opcja jest również dostępna w stopce dokumentacji.
## Zgłaszanie problemów z wtyczkami
Większość wtyczek do QGIS jest publikowana w oficjalnym [repozytorium wtyczek QGIS](https://plugins.qgis.org/plugins/). Błędy lub propozycje nowych funkcji dotyczące tych wtyczek **muszą** być zgłaszane w ich odpowiednich systemach śledzenia błędów:
- W metadanych każdej wtyczki dostępnej w repozytorium QGIS znajdziesz link do jej systemu śledzenia błędów. W przeciwnym razie zajrzyj do dokumentacji wtyczki, aby znaleźć adres odpowiedniego systemu śledzenia błędów lub programistę, z którym można się skontaktować.
  
  Jeśli nie ma żadnych informacji, zgłoś to na [liście mailingowej programistów](https://lists.osgeo.org/mailman/listinfo/qgis-developer).
- W przypadku innych wtyczek nie mamy możliwości zapewnienia, że takie informacje zostaną udostępnione.

## Przesyłanie poprawki do projektów QGIS
Oprócz zgłaszania problemów możesz też pomagać w ich rozwiązywaniu. Problemy rozwiązuje się w serwisie GitHub za pomocą zgłoszeń pull request. Musisz [utworzyć fork repozytorium](https://help.github.com/articles/working-with-forks/), do którego chcesz wnieść wkład, i przesyłać zgłoszenia pull request pod adresem:
- https://github.com/qgis/QGIS dla aplikacji QGIS Desktop lub QGIS Server
- https://github.com/qgis/QGIS-Website dla strony internetowej pod adresem https://qgis.org
- https://github.com/qgis/QGIS-Documentation dla dokumentacji dostępnej pod adresem https://docs.qgis.org

W sekcji [Przesyłanie zgłoszeń pull request](https://docs.qgis.org/testing/en/docs/developers_guide/git.html#submitting-pull-requests) znajdziesz kilka wytycznych, które ułatwią włączenie twoich poprawek i zgłoszeń pull request do projektów QGIS. Aby poznać szerszy kontekst, być może warto przeczytać rozdział [Proces rozwoju](https://docs.qgis.org/testing/en/docs/developers_guide/git.html).

{{<content-end >}}
