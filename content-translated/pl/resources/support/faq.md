---
draft: false
sidebar: true
subtitle: ''
title: FAQ
type: page

---
{{<content-start >}}
# FAQ
Tutaj zbieramy odpowiedzi na bardzo często pojawiające się pytania.
## Pytania użytkowników
### Problemy z pobieraniem
Jeśli próbujesz pobrać QGIS i wydaje się, że nic się nie dzieje, sprawdź menedżer pobierania w przeglądarce. Zwykle znajdziesz go pod ikoną (przedstawiającą strzałkę, stoper lub wykres kołowy) w prawym górnym narożniku okna przeglądarki. Kliknij tę ikonę, aby zobaczyć postęp pobierania lub anulować pobieranie. Zazwyczaj przy pobieraniu przeglądarka najpierw pyta, gdzie zapisać plik (w oknie dialogowym przeglądania plików), a następnie trzeba poczekać na zakończenie pobierania. Pakiety instalacyjne QGIS mogą być dość duże, zależnie od systemu operacyjnego, więc musisz uzbroić się w cierpliwość. Rozmiar pobieranych plików może wynosić od kilkuset megabajtów do niekiedy ponad jednego gigabajta (w przypadku pakietów MSI dla MS Windows). W zależności od szybkości pobierania i obciążenia serwera QGIS pobieranie może potrwać od kilku minut do kilku godzin.
### Czy muszę przekazać darowiznę, aby pobrać QGIS?
Od czasu do czasu spotykamy się z takim błędnym przekonaniem, ale nie jest to prawda. Przekazanie darowizny na rzecz QGIS jest dobrowolne. Po pobraniu QGIS pojawia się komunikat przypominający o możliwości przekazania darowizny na rzecz QGIS. Możesz jednak nacisnąć „Zamknij ten komunikat” i bez problemu kontynuować pobieranie. Chcemy, aby QGIS był dostępny dla każdego, niezależnie od sytuacji finansowej. Jeśli dopiero zaczynasz korzystać z QGIS, zalecamy najpierw pobrać, zainstalować i przetestować QGIS oraz sprawdzić, czy to oprogramowanie przydaje się do zadań, które chcesz wykonać. Dopiero jeśli QGIS ci się spodoba i znacząco pomaga w twojej działalności, zadaniach lub procesach, warto pomyśleć o przekazaniu darowizny na rzecz QGIS lub wsparciu go jako członek wspierający.
### Jak zadać pytanie dotyczące QGIS?
Jeśli zamierzasz zadać pytanie dotyczące QGIS na [listach dyskusyjnych]({{< ref "community/organisation/mailinglists" >}}), podaj wystarczająco dużo informacji, aby inni mogli łatwo zrozumieć, na czym polega twój problem. Bez jasnego i precyzyjnego pytania bardzo trudno komukolwiek odpowiedzieć albo zajmuje to po prostu zbyt dużo czasu, ponieważ odpowiedzią będzie kolejne pytanie do ciebie i tak dalej. Możesz podać takie informacje jak:
- opisowy, konkretny tytuł wiadomości e-mail
- używaną (dokładnie) wersję QGIS
- jaki wynik chcesz uzyskać
- jeśli dotyczy, jakie rozwiązania zostały już wypróbowane i z jakim wynikiem
- jeśli pytasz o coś, co nie działa, możesz też podać:
  - na czym dokładnie polega błąd (jeśli to możliwe: zrzut ekranu, ślad stosu, kopia tekstu błędu)
  - używany system operacyjny i jego wersję
  - sposób instalacji (osgeo4w? samodzielny instalator? własny?)
  - kiedy pojawił się problem (ponowna instalacja, nowa instalacja, aktualizacja systemu, zmiany w projekcie)

Pamiętaj, że im precyzyjniejsze jest twoje pytanie, tym szybciej możesz otrzymać trafniejszą odpowiedź.

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Jeśli jakaś funkcja nie działa, przed wysłaniem wiadomości na listę możesz zajrzeć do [systemu zgłoszeń QGIS](https://github.com/qgis/QGIS/issues). Więcej informacji znajdziesz na stronie [zgłaszania błędów]({{< ref "resources/support/bug-reporting" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}
### Jak wybierane są nazwy wydań QGIS?
Po udanym spotkaniu programistów w Zurychu (Szwajcaria) zdecydowaliśmy, że kolejne wydanie powinno do niego nawiązywać. Od tego czasu wszystkie wydania noszą nazwy miejsc, w których odbywały się nasze spotkania programistów.
### Czy mogę otworzyć pliki ECW w QGIS?
ECW to własnościowy format plików — zapoznaj się ze [stroną dotyczącą licencjonowania](https://supportsi.hexagon.com/s/article/License-for-reading-or-writing-ECW-in-third-party-software), aby dowiedzieć się, na jakich zasadach możesz z niego korzystać. Jeśli masz płatną wersję ECW, zapoznaj się również z [dokumentacją GDAL](https://gdal.org/en/stable/drivers/raster/ecw.html#creation-options-1), w której znajdziesz wskazówki dotyczące włączania funkcji objętych licencją. Obsługa ECW nie jest domyślnie dostępna we wszystkich wersjach binarnych QGIS ani na wszystkich platformach.

**Uwagi dotyczące poszczególnych platform:**

***Windows***: Jeśli korzystasz z systemu Windows i pobrano **instalatory offline** (dostępne pod przyciskami pobierania oznaczonymi **Wersja z długoterminowym wsparciem dla Windows ({{< param "ltrversion" >}} {{< param "ltrnote" >}})** oraz **Najnowsza wersja dla Windows ({{< param "version" >}})**), obsługa odczytu ECW jest domyślnie dostępna.

Jeśli korzystasz z **instalatora sieciowego OSGeo4W**, obsługa ECW jest instalowana domyślnie w trybie instalacji ekspresowej. Przy ręcznym wyborze składników musisz wyraźnie zaznaczyć pakiet `gdal-ecw`, aby zapewnić obsługę ECW w swojej instalacji.

***macOS***: Jeśli korzystasz z systemu macOS, możesz pobrać plik DMG ze [strony pobierania QGIS](https://qgis.org/download/). Domyślnie zawiera on obsługę ECW.

***Linux***: Wersje binarne QGIS dla większości dystrybucji Linuksa domyślnie *nie zawierają* obsługi ECW. W różnych źródłach możesz jednak znaleźć dyskusje i rozwiązania ze wskazówkami, jak dodać tę obsługę.

W przypadku Ubuntu możesz na przykład sprawdzić następujące źródła:
- [Github - GDAL: Jak otwierać mapy ECW w QGIS 3.22](https://github.com/OSGeo/gdal/issues/8239)
- [Reddit - QGIS: Problem z wczytywaniem pliku ECW w Ubuntu (Linux)](https://www.reddit.com/r/QGIS/comments/icw98f/problem_loading_ecw_file_in_ubuntu_linux/?rdt=54968)
- [GIS Stack Exchange: Instalowanie QGIS z obsługą ECW w Ubuntu 20.04](https://gis.stackexchange.com/questions/429214/installing-qgis-with-ecw-support-on-ubuntu-20-04/434980#434980).

### Jak uzyskać formularz VPAT / HECVAT / inny formularz dotyczący zgodności z wymogami w USA lub informacje na ten temat?
Skontaktuj się z grupą użytkowników w USA. Grupa ta zajmuje się tymi zagadnieniami. Więcej informacji i dane kontaktowe: https://www.qgis-us.org
## Pytania programistów
### Czy mogę samodzielnie skompilować QGIS?
Tak, kompilacja QGIS z kodu źródłowego jest możliwa niezależnie od używanego systemu operacyjnego (Windows, macOS, Linux). Zapoznaj się z instrukcją [Budowanie QGIS z kodu źródłowego](https://github.com/qgis/QGIS/blob/master/INSTALL.md)
## Informacje o cytowaniu
### Jak cytować QGIS?
Jeśli potrzebujesz zacytować QGIS w swojej pracy lub w zadaniu, użyj stylu cytowania, który będzie najbardziej przydatny:

Oto kilka sposobów cytowania projektu oprogramowania QGIS jako całości, konkretnej używanej wersji QGIS lub dokumentacji QGIS, aby umożliwić odtworzenie wyników:

**Projekt QGIS jako rozwijający się projekt oprogramowania, niezależnie od konkretnego wydania oprogramowania, z użyciem cyfrowego identyfikatora obiektu (DOI całego projektu)**

Użyj DOI całego projektu [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6139224.svg)](https://doi.org/10.5281/zenodo.6139224), gdy
- odwołujesz się do oprogramowania QGIS ogólnie (np. we wstępach lub sekcjach przedstawiających kontekst)
- opisujesz procesy pracy, w których dokładna wersja nie ma kluczowego znaczenia
- cytujesz QGIS jako narzędzie badawcze lub infrastrukturę wykorzystywane długoterminowo

Ogólny identyfikator DOI będzie zawsze prowadzić do najnowszej wersji QGIS i zapewniać trwałe odniesienie do projektu oprogramowania.

**Konkretne wydania oprogramowania QGIS według cyfrowego identyfikatora obiektu (DOI wersji)**

Każde wydanie QGIS od wydania 3.22.4 (2022) ma własny identyfikator DOI wersji, który wskazuje konkretną, zarchiwizowaną migawkę oprogramowania (np. określone wydanie oprogramowania). Wszystkie identyfikatory DOI wersji są powiązane z ogólnym identyfikatorem DOI projektu QGIS.

Wszystkie identyfikatory DOI poszczególnych wersji znajdziesz na stronie QGIS w Zenodo ([strona QGIS w Zenodo](https://zenodo.org/search?q=parent.id%3A6139224&f=allversions%3Atrue&l=list&p=1&s=10&sort=version)).
- QGIS 4.0.0 [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18889261.svg)](https://doi.org/10.5281/zenodo.18889261)
- QGIS 3.44 LTR [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15705458.svg)](https://doi.org/10.5281/zenodo.15705458)

**Cytuj projekt QGIS jako całość**

QGIS.org, {{< yeartag >}}. System informacji geograficznej QGIS. Stowarzyszenie QGIS. http://www.qgis.org

**Cytuj podręcznik dla programistów QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Podręcznik dla programistów systemu informacji geograficznej. Stowarzyszenie QGIS. Dokument elektroniczny: {{< param-link "devcite" >}}

**Cytuj instrukcję instalacji QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Instrukcja instalacji systemu informacji geograficznej. Stowarzyszenie QGIS. Dokument elektroniczny: https://github.com/qgis/QGIS/blob/master/INSTALL.md

**Cytuj podręcznik użytkownika QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Podręcznik użytkownika systemu informacji geograficznej. Stowarzyszenie QGIS. Dokument elektroniczny: {{< param-link "userguidecite" >}}

**Cytuj dokumentację QGIS Server**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Dokumentacja API systemu informacji geograficznej. Stowarzyszenie QGIS. Dokument elektroniczny: {{< param-link "servercite" >}}

**Cytowanie dokumentacji API QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Dokumentacja API systemu informacji geograficznej. QGIS Association. Dokument elektroniczny: {{< param-link "apicite" >}}

**Preferowany format:** [BibTeX](https://en.wikipedia.org/wiki/BibTeX)

Przykładowy wpis BibTeX:
```
@Manual{QGIS_software,
  title = {QGIS Geographic Information System},
  author = {{QGIS Development Team}},
  organization = {QGIS Association},
  year = {{{< yeartag >}}},
  url = {https://www.qgis.org},
}
```
**Cytowanie artykułu o QGIS w czasopiśmie Patterns**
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
### Utworzyłem mapę w QGIS, czy muszę wspomnieć o QGIS?
Nie ma obowiązku wspominania o QGIS na mapach utworzonych za jego pomocą. Oczywiście bardzo mile widziane jest dodanie informacji, że mapa powstała w QGIS. "Wykonano w QGIS" lub "Mapa utworzona za pomocą wolnego i otwartego oprogramowania QGIS" to dobre przykłady takiej adnotacji.

{{<rich-box-start icon="✋" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Uwaga
Nie umieszczaj zapisu ©QGIS, ponieważ QGIS nie ma praw autorskich do twojej pracy.

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<content-end >}}
