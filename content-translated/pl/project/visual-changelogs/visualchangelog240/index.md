---
HasBanner: false
draft: false
releaseDate: '2014-06-27'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 2.4
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 2.4{#changelog24 }
Data wydania: 2014-06-27

Dziennik zmian kolejnego wydania QGIS 2.4.0. W tym wydaniu położyliśmy szczególny nacisk na dopracowanie szczegółów i wydajność - dodaliśmy wiele nowych funkcji, drobnych poprawek i ulepszeń, aby interfejs użytkownika był bardziej spójny i wyglądał bardziej profesjonalnie (a także, mamy nadzieję, był łatwiejszy w obsłudze). Wiele pracy poświęciliśmy kompozytorowi wydruków (służącemu do tworzenia map gotowych do druku), aby lepiej sprawdzał się jako narzędzie do tworzenia znakomitych opracowań kartograficznych.

Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org).

Dziękujemy programistom, osobom piszącym dokumentację, testerom i wszystkim osobom, które  w ramach wolontariatu poświęcają swój czas i wysiłek (lub znajdują chętnych do pomocy).

Jako społeczność QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc ulepszać QGIS, zajrzyj na [qgis.org](https://qgis.org) i włącz się w prace!

Dziękujemy również naszym oficjalnym sponsorom za nieocenione wsparcie finansowe, które przekazują na rzecz rozwoju projektu:
- ZŁOTY Sponsor: [Asia Air Survey, Japonia](http://www.asiaairsurvey.com/)
- SREBRNY Sponsor: [G.A.I.A. mbH, Niemcy](http://www.gaia-mbh.de/)
- SREBRNY sponsor: [Kraj związkowy Vorarlberg, Austria](http://www.vorarlberg.at/)
- BRĄZOWY sponsor: [www.molitec.it, Włochy](http://www.molitec.it/)
- BRĄZOWY sponsor: [www.argusoft.de, Niemcy](http://www.argusoft.de)
- BRĄZOWY sponsor: [www.openrunner.com, Francja](http://www.openrunner.com)
- BRĄZOWY sponsor: [www.eschenlaub.de, Niemcy](http://www.eschenlaub.de)

Aktualny wykaz darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors).

Jeśli chcesz przekazać darowiznę lub sponsorować nasz projekt, odwiedź [naszą stronę poświęconą sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship), aby poznać szczegóły. QGIS jest wolnym oprogramowaniem i nie masz obowiązku wspierać go finansowo. Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co sześć miesięcy, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów.

{{<table-of-contents >}}
## General
### Funkcja: Generowanie nazwy kanału z wykorzystaniem NetCDF EXTRA_DIM
NetCDF dostarczał dodatkowych informacji o wymiarach. Informacje te stanowią metadane każdego kanału. Metadane te można wykorzystać do objaśnienia nazwy każdego kanału. Na przykład kanały pliku NetCDF reprezentują temperaturę na danej głębokości. Użytkownikowi łatwiej jest wybrać kanał na podstawie informacji o głębokości niż samego numeru kanału.

![obraz1](images/entries/becafd815f152b53503b33048beb8bc95cdfdaf6.webp)
### Funkcja: Stosowanie skali i przesunięcia do danych rastrowych
W niektórych rastrowych źródłach danych dane są przechowywane jako liczby całkowite, a skala i przesunięcie są zapisane w metadanych. Skalę i przesunięcie można wykorzystać do uzyskania prawidłowych danych. QGIS stosuje je do danych rastrowych, aby dostarczać użytkownikom prawidłowe informacje w legendzie, histogramie i podczas identyfikacji.

![obraz2](images/entries/9ec1681e4318f92a886405cf8215ec98068cf8ba.webp)
### Funkcja: Pasek szybkiego kalkulatora pól w tabeli atrybutów
Mamy świetną nową funkcję dla osób pracujących z polami obliczeniowymi w tabelach atrybutów danych wektorowych. Nowy pasek szybkich obliczeń pozwala szybko i łatwo aktualizować wartości w kolumnie tabeli atrybutów.

![obraz3](images/entries/386f372e4b7be45426a62005813c8d58a9a2cb43.webp)
### Funkcja: Tryby podglądu kolorów w kompozytorze wydruków i widoku mapy
Prawdziwie innowacyjną funkcją dodaną w wersji 2.4 jest obsługa podglądu w skali szarości i symulacji zaburzeń widzenia barw. Pozwala to zobaczyć, jak osoby z zaburzeniami widzenia barw będą postrzegać Twoje opracowanie kartograficzne i układ mapy lub jak Twoja mapa będzie wyglądać po wydrukowaniu w skali szarości. Więcej o tej nowej funkcji możesz przeczytać [tutaj](http://nyalldawson.net/2014/05/colour-blindness-and-grayscale-previews-in-qgis-2-4/).

![obraz4](images/entries/d3d6193f1a37c8201c9be786ef798c5419eb4c79.webp)
### Funkcja: Pliki warstw QGIS — QLR
Dodano obsługę plików definicji warstw QGIS, w skrócie QLR (zobacz <http://nathanw.net/2014/03/12/qgis-qlr/>). Plik QLR wskazuje dane, zawiera wszystkie ustawienia stylu oraz inne informacje. Wystarczy dodać ten plik, a on zrobi za Ciebie całą resztę. QLR ułatwia dodawanie tej samej warstwy do wielu dokumentów mapowych z zachowaniem wszystkich ustawionych właściwości i działa z każdą warstwą obsługiwaną przez QGIS, z wyjątkiem specjalnych warstw wtyczek.
### Nowość: Nowe funkcje wyrażeń
W kreatorze wyrażeń mamy kilka nowych funkcji.
- prostokąt ograniczający (bounds)
- szerokość & wysokość prostokąta ograniczającego (bounds_width/bounds_height)
- minimalne/maksymalne współrzędne x/y (xmin/xmax/ymin/ymax)
- nowa funkcja wordwrap, która zwraca ciąg znaków zawinięty do maksymalnej/minimalnej liczby znaków w wierszu

![obraz5](images/entries/b8f4b0adf2c8f7ba8303f5aa6df8d2294a0b4c7b.webp)
### Funkcja: Kopiowanie, wklejanie oraz przeciąganie i upuszczanie kolorów
Możesz teraz kopiować, wklejać, przeciągać i upuszczać kolory między dowolnymi widżetami do wprowadzania kolorów w QGIS. Więcej informacji o działaniu tej nowej funkcji znajdziesz w tym [artykule](http://nyalldawson.net/2014/05/colour-shortcuts-in-qgis-2-4/). Na przyciski kolorów można również wklejać szesnastkowe kody kolorów i ciągi rgb, co umożliwia importowanie kolorów spoza QGIS.

![obraz6](images/entries/d2e1cdce5ed643c88f1630fa36b667e53ec8e4de.webp)
### Funkcja: Renderowanie wielowątkowe
To jedna z tych funkcji, których po prostu nie da się należycie przedstawić na zrzucie ekranu — QGIS obsługuje teraz renderowanie wielowątkowe! Oznacza to, że podczas rysowania mapy QGIS rozdziela pracę między wszystkie rdzenie procesora, zwiększając wydajność i responsywność. Przez **responsywność** rozumiemy to, że nie musisz już czekać na aktualizację widoku mapy, aby ponownie ją przesunąć lub zmienić powiększenie. Ponadto widok mapy aktualizuje się stopniowo, dzięki czemu już na wczesnym etapie rysowania możesz sprawdzić, czy mapa jest prawidłowo ustawiona. W [tym artykule](http://www.lutraconsulting.co.uk/casestudies/qgis-multi-threaded-rendering) znajdziesz bardziej szczegółowy opis systemu renderowania wielowątkowego. W oknie dialogowym ustawień QGIS znajdziesz opcje pozwalające zarządzać działaniem renderowania wielowątkowego.

![obraz7](images/entries/ebcacf7c2623f7ea3e87c929d77bfe4113c75549.webp)
## Etykietowanie
### Funkcja: Wielokrotne etykietowanie obiektów
Długie linie (takie jak warstwice lub drogi) można teraz etykietować wielokrotnie w regularnych odstępach. Odstęp między powtórzeniami można określić w mm lub jednostkach mapy. W chwili wydania tej wersji nadal występuje problem z ustawieniem \"złącz połączone linie, aby uniknąć duplikatów\".

![obraz8](images/entries/4b996cdf33f0d18a5266e6b6053ab88d4dca9372.webp)
## Wydruki map
### Funkcja: Ulepszenia elementów obrazu w kompozytorze wydruków
Element obrazu w kompozytorze wydruków jest teraz \'przyjazny atlasom\' — możesz użyć **wyrażenia, aby określić, który obraz** ma być wyświetlany na każdej stronie atlasu. Możesz też teraz ustawić **tryb zmiany rozmiaru** (powiększanie, przycinanie, rozciąganie itp.) obrazu względem rozmiaru i wymiarów jego ramki. Możesz również określić położenie obrazu względem ramki za pomocą nowej właściwości elementu — **położenie**.

![obraz9](images/entries/59c029be33ba4cbdf7fb48879350e699cf5f9897.webp)
### Funkcja: Tryb predefiniowanych skal dla map atlasu
Podczas pracy z elementami mapy atlasu możesz teraz wybrać dla mapy tryb predefiniowanych skal. W tym trybie użyta zostanie najlepiej dopasowana skala z listy predefiniowanych skal we właściwościach projektu (aby skonfigurować te skale, wybierz Projekt -\> Właściwości projektu -\> Ogólne -\> Skale projektu).

![obraz10](images/entries/45aa708b7c1ba7dd42bd71e3ee293349262853f7.webp)
### Funkcja: Ulepszone tabele atrybutów w kompozytorze wydruków
Wprowadziliśmy szereg ulepszeń w wyświetlaniu tabel w układach kompozytora wydruków:
- Dodano możliwość zmiany kolejności kolumn w tabeli
- Dodano obsługę kolumn opartych na wyrażeniach
- Możesz teraz ustawić wyrównanie poszczególnych kolumn tabeli, a także określić wyrównanie komórek nagłówka tabeli
- Zawartość tabeli można filtrować za pomocą wyrażenia

![obraz11](images/entries/e39937a4b6533c14856b12d4a1064425eac52a31.webp)
### Funkcja: Ogólne usprawnienia kompozytora wydruków
W kompozytorze wydruków wprowadzono szereg dodatków ułatwiających pracę w trybie kompozycji mapy:
- Dodano przycisk do wyświetlania bieżącego zasięgu elementu mapy w głównym widoku mapy
- Możliwość eksportowania z kompozytora wydruków obrazów SVG z warstwami
- Ustaw styl połączenia i zakończenia linii podziałek
- Możliwość ustawiania stylu połączenia linii ramek elementów

![obraz12](images/entries/cff24f3259e286e405ca13c94fcf5e19dbe98c64.webp)
### Funkcja: Usprawnienia ramek HTML
Usprawniono ramki HTML w kompozytorze wydruków. Nowy przycisk **dodaj ramkę** pozwala ręcznie tworzyć wiele połączonych ramek. Usprawniliśmy również mechanizm podziału stron, zmniejszając prawdopodobieństwo, że podczas dzielenia ramek HTML na strony podział strony przetnie wiersz tekstu w połowie.

![obraz13](images/entries/792d6c3cfc682d2132caec8b6be0ce30c855e39f.webp)
## Wtyczki
### Funkcja: MetaSearch — wtyczka klienta usług katalogowych
MetaSearch to wtyczka QGIS do komunikacji z usługami katalogowymi metadanych, obsługująca standard OGC Catalogue Service for the Web (CSW). Wtyczka umożliwia łatwe i intuicyjne przeszukiwanie katalogów metadanych w QGIS za pomocą przyjaznego interfejsu i jest teraz domyślnie dołączana do podstawowego pakietu QGIS.

![obraz14](images/entries/a80155cfd652a9e83c5f2564e371357a92ae115f.webp)
## Styl
### Funkcja: Styl wypełnienia gradientem od krawędzi
W QGIS 2.4 mamy świetny nowy mechanizm renderujący. Mechanizm wypełnienia gradientem od krawędzi pozwoli wypełniać poligony gradientem rozciągającym się od krawędzi w kierunku wnętrza poligonu. Więcej o **wypełnieniu gradientem od krawędzi** przeczytasz [tutaj](http://nyalldawson.net/2014/06/shapeburst-fill-styles-in-qgis-2-4/?utm_source=rss&utm_medium=rss&utm_campaign=shapeburst-fill-styles-in-qgis-2-4).

![obraz15](images/entries/1d85daf70119e7a58d5ef18ae5a0ac2daf18ff4f.webp)
### Funkcja: Opcja przesunięcia położenia linii znaczników
Korzystając z linii znaczników wzdłuż linii lub krawędzi poligonu, możesz teraz określić **przesunięcie**, tak aby linia znaczników zaczynała się w ustalonej odległości od początku linii. Jeśli linia znaczników działa w trybie \"pierwszy wierzchołek\" lub \"ostatni wierzchołek\", przesunięcie to określa, w jakiej odległości wzdłuż linii od wierzchołka zostanie umieszczony znacznik.

![obraz16](images/entries/884f1735cee30abc7024f6fc21756b8609770173.webp)
### Funkcja: Nowy mechanizm renderujący odwrócone poligony
Dodano nowy mechanizm renderujący obiekty poligonowe, który pozwala nadawać styl wszystkiemu **poza** poligonami. Może się to przydać do wyróżniania obszarów lub tworzenia masek kartograficznych. W połączeniu z nowym stylem wypełnienia gradientem od krawędzi pozwala teraz uzyskać efekt pokazany na ilustracji do tego wpisu.

**Uwaga:** Nowa wersja wtyczki mask ułatwia tworzenie warstw masek na podstawie bieżącego zaznaczenia, etykietowanie obiektów tylko w tych obszarach oraz automatyczne generowanie maski podczas tworzenia map atlasu.

![obraz17](images/entries/b58dd06d363524d112de7a40748f599730c4276e.webp)
### Funkcja: Zapisywanie i przywracanie stylów warstw SpatiaLite
W poprzedniej wersji można było zapisywać style warstw postgres, teraz będzie to możliwe również dla warstw SpatiaLite. Funkcje te pozwalają osadzać różne style w kontenerze SpatiaLite, co ułatwia udostępnianie danych i ich prezentację. Samouczek wideo dotyczący tej funkcji można znaleźć tutaj <http://pvanb.wordpress.com/2014/05/15/saving-layer-styles-to-your-spatialite-database/>

![obraz18](images/entries/b52c9d3fab8a6281c0e8869702328521a2445994.webp)

{{<content-end >}}
