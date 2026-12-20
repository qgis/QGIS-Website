---
HasBanner: false
archived: false
date: 2026-03-23
draft: false
featured: true
section: projekt
sidebar: true
thumbnail: images/thumbnail_openko.webp
title: Wolne dane KOSTRA na openko.de
type: case-study

---
{{<content-start >}}
# Wolne dane KOSTRA na openko.de
Artykuł przedstawia projekt [openko.de](https://www.openko.de/), który udostępnia **dane KOSTRA w uporządkowanej, przyjaznej dla użytkownika formie, bez opłat**. Zawartość platformy opracowano w dużej mierze przy użyciu QGIS.
## O KOSTRA
KOSTRA (znany również jako KOSTRA-DWD) to katalog intensywnych opadów deszczu publikowany przez Niemiecką Służbę Meteorologiczną (po niemiecku „Deutscher Wetterdienst”, DWD). Skrót ten oznacza *Skoordynowaną regionalizację i ocenę intensywnych opadów* (po niemiecku „Koordinierte Starkniederschlagsregionalisierung und -auswertung”).

Katalog zawiera dane rastrowe dotyczące wysokości i natężenia opadów w zależności od czasu trwania deszczu i okresu powtarzalności. Zestaw danych obejmuje całe terytorium Niemiec.

Przez dziesięciolecia dane KOSTRA były dostępne w DWD wyłącznie odpłatnie. Po nowelizacji ustawy o DWD w 2017 roku te zestawy danych udostępniono bezpłatnie.

Choć dane są dostępne zarówno z odniesieniem przestrzennym, jak i bez niego, ich struktura nie jest szczególnie przyjazna dla użytkownika, a korzystanie z nich wymaga doświadczenia. Przejrzyście uporządkowane tabele PDF zestawiające wartości opadów są nadal dostępne wyłącznie za opłatą, obecnie €70 (netto) za komórkę siatki.
## Czym jest openko.de?
Od 2022 roku strona internetowa openko.de oferuje do bezpłatnego pobrania ponad **21,000 alternatywnych tabel i map w formacie PDF**. Oprócz danych tabelarycznych każdy plik PDF zawiera mapę przedstawiającą położenie odpowiedniej komórki siatki.

![Przykładowy fragment tabeli KOSTRA w formacie PDF wraz z mapą](../images/screenshot_pdf_example_table_and_map.webp)

Przejście do odpowiedniej komórki siatki KOSTRA umożliwia mapa internetowa ([Interaktywna mapa KOSTRA-DWD-2020](https://www.openko.de/kostra-dwd-2020-tabellen-kostenlos-herunterladen/)) ze zintegrowaną wyszukiwarką adresów (kliknij „Interaktive Karte KOSTRA-DWD-2020”, aby przejść do mapy).

![Wybór komórek siatki za pomocą mapy internetowej](../images/screenshot_qgis2web_raster_selection.webp)

Projekt został bardzo dobrze przyjęty. Korzystają z niego głównie firmy doradztwa inżynieryjnego, przedsiębiorstwa budowlane i organy administracji publicznej, które potrzebują danych KOSTRA do projektowania i weryfikacji infrastruktury hydrotechnicznej. Również uczelnie korzystają z openko.de, aby zapewnić studentom łatwy dostęp do danych KOSTRA.

Sukces projektu można również wyrazić liczbowo: od jego uruchomienia w lipcu 2022 do marca 2026 **pobrano ponad 200,000 tabel**. Przy cenie €70 za tabelę (cena DWD) odpowiada to **łącznej wartości ponad 14,000,000 euro**!
## Jak powstało openko.de i jaką rolę odegrał QGIS
Tabele utworzono za pomocą **układu wydruku QGIS**. Pokazują one, jak standardowe funkcje QGIS pozwalają przekształcić surowe dane w dobrze uporządkowane i atrakcyjne wizualnie materiały.

Aby ułatwić przetwarzanie w QGIS, tabele opadów najpierw scalono w jeden plik CSV za pomocą skryptu w Pythonie. W rezultacie powstał zestaw danych o rozmiarze ponad 45 MB, **zawierający 351,759 wierszy i ponad 10.2 miliona wartości danych**.

Każdy wiersz zawiera ID komórki siatki, co pozwala odpowiednio przypisać dane. W układzie wartości opadów i informacje o niepewności są zestawiane w tabelach.

Choć to podejście sprawdziło się w przypadku mniejszego zestawu danych KOSTRA-DWD-2010, przy KOSTRA-DWD-2020 pojawiły się problemy z wydajnością. Generowanie **atlasu** wymagało nadmiernie długiego czasu przetwarzania, ponieważ dane trzeba było wczytywać ponownie dla każdej komórki siatki. Według wstępnych szacunków utworzenie około 16,000 tabel zajęłoby około 11 dni.

Rozwiązanie było proste: zestaw danych podzielono na cztery części, a tabele generowano jednocześnie w czterech równolegle działających instancjach QGIS. Skróciło to łączny czas przetwarzania do około jednego dnia.

Opracowano dodatkowe skrypty w Pythonie do:
- Generowania stron pobierania w formacie HTML, zawierających metadane, takie jak gminy, kraje związkowe i kody pocztowe
- Przesyłania obrazów podglądu i plików PDF za pośrednictwem API WordPressa

Mapę internetową utworzono za pomocą [wtyczki qgis2web](https://plugins.qgis.org/plugins/qgis2web/). Zawiera ona tylko dwie warstwy: topograficzny podkład mapowy i siatkę rastrową.

Linki do pobrania są generowane systematycznie na podstawie identyfikatorów komórek siatki, dzięki czemu każdy obiekt może zawierać bezpośredni link do odpowiadającej mu strony pobierania. Kliknięcie komórki siatki otwiera wyskakujące okno z właściwym linkiem prowadzącym do strony pobierania.
## Źródła danych
Wykorzystano następujące źródła otwartych danych:
- Dane KOSTRA z DWD:<br />https://opendata.dwd.de/climate_environment/CDC/grids_germany/return_periods/precipitation/KOSTRA/
- Topograficzna mapa podkładowa TopPlusOpen z Federalnego Urzędu Kartografii i Geodezji (niem. „Bundesamt für Kartographie und Geodäsie”):<br />https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/Datenquellen_TopPlusOpen.html

## Perspektywy
Niedawno opracowano interfejs REST API ([REST API](https://www.openko.de/rest-api-kostra-dwd-2020/)), aby zapewnić dostęp do danych KOSTRA. Obecnie jest dostępny w wersji beta i działa niezawodnie.

Oficjalne wydanie planowane jest na lipiec 2026 roku, w czwartą rocznicę powstania openko.de. Wydanie to będzie częścią całkowitej przebudowy strony internetowej, która również **wprowadzi dodatkowe formaty danych** obok dotychczasowych plików PDF.
## Autor
![Alexander Altnöder](../images/alexander_altnoeder.webp)

Alexander Altnöder jest geologiem inżynierskim pracującym w Zagłębiu Ruhry w Niemczech. Intensywnie zajmuje się GIS i programowaniem, zarówno zawodowo, jak i prywatnie.

{{<content-end >}}
