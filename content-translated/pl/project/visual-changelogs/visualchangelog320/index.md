---
HasBanner: false
draft: false
releaseDate: '2021-06-18'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.20
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.20{#changelog320 }
![obraz1](images/projects/712c5f48a25ce79a413e9cc34336e05100b7f0c1.png)

Data wydania: 2021-06-18

QGIS 3.20 Odense ma ekran powitalny przedstawiający fragment [najstarszej mapy](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object80440/en/) trzeciego co do wielkości miasta Danii, [Odense](https://en.wikipedia.org/wiki/Odense), z 1593 roku. Mapę opublikował [Georg Braun](https://en.wikipedia.org/wiki/Georg_Braun) (1541-1622) w dziele *Civitates orbis terrarum* (Miasta świata). Wszystkie mapy Georga Brauna są piękne i wykonano je na wysokim jak na owe czasy poziomie kartograficznym. *Civitates orbis terrarum* przez długi czas było głównym źródłem map miast świata, takich jak [Paryż](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62269/en/), [Londyn](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62684/en/), [Meksyk](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62261/en/) i [Aden](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62257/en/).

Nazwa Odense oznacza dosłownie „świątynię Odyna”, a miejsce to mogło pierwotnie być sanktuarium pogańskiego boga Odyna. W lewym dolnym rogu mapy widać ruiny jednej z dużych twierdz pierścieniowych z epoki wikingów, które wzniósł w Danii duński król wikingów [Harald Sinozęby](https://en.wikipedia.org/wiki/Harald_Bluetooth) (zm. ok. 985/86). Twierdza pierścieniowa w Odense nosi nazwę [Nonnebakken](https://odensebysmuseer.dk/nonnebakken-the-viking-ring-fortress-in-time-and-space/?lang=en).

To wydanie wprowadza wiele drobnych zmian i aktualizacji poprawiających stabilność, wzmacniając bogaty zestaw nowatorskich funkcji wprowadzonych w ostatnich wydaniach QGIS. Zawiera liczne usprawnienia w zarządzaniu danymi, w tym zaawansowane zmiany w zarządzaniu układami współrzędnych i informacjami o odwzorowaniach oraz ich wyświetlaniu. Wśród usprawnień zarządzania układami współrzędnych znalazły się podstawowa obsługa epoki współrzędnych w dynamicznych układach współrzędnych oraz zaawansowane ostrzeżenia dotyczące zachowania dokładności. Dzięki nim QGIS 3.20 zajmuje mocną pozycję w czołówce rozwiązań GIS i praktyk zarządzania danymi dla systemów o wysokiej dokładności.

Ponadto użytkownicy mogą oczekiwać lepszego zarządzania metadanymi oraz obsługi niektórych typów danych i metadanych. Kolejną ważną nowością jest natywna integracja usługi geokodowania [nominatim](https://nominatim.org/), która pozwoli użytkownikom wyszukiwać lokalizacje i adresy na podstawie danych z projektu OpenStreetMap bezpośrednio z paska lokalizatora QGIS.

W społeczności QGIS wzrosła również aktywność w serwisie [QGIS HUB](https://plugins.qgis.org/) oraz podczas wirtualnych dni otwartych QGIS. W ramach [dnia otwartego poświęconego najnowszym rozwiązaniom](https://github.com/qgis/qgis/wiki/QHF-May-2021) zaprezentowano szereg pokazów wykorzystujących bogate możliwości QGIS wprowadzone w nowszych wydaniach.

Chcielibyśmy również serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim tak licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcecie poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyjcie na [QGIS.ORG](https://www.qgis.org/) i dołączcie do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt duże i małe kwoty, można znaleźć na naszej [liście darczyńców](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, szczegóły znajdziesz na naszej [stronie członkostwa wspierającego](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — wszystkim naszym sponsorom bardzo dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania niezależnie od sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## General
### Funkcja: Dodatkowe ustawienia otwierania tabel atrybutów
Dostępne wcześniej skróty do otwierania tabel atrybutów z filtrami wyświetlającymi tylko zaznaczone elementy lub elementy widoczne w widoku mapy zostały zintegrowane z paskiem narzędzi menu, aby ułatwić korzystanie z nich i poprawić wygodę pracy, zwłaszcza z dużymi zestawami danych.

![obraz2](images/entries/571fda8da2dc36cc6032354e4249ac9f642aad02.webp)

Tę funkcję opracował [Raymond Nijssen](https://github.com/raymondnijssen)
### Funkcja: Ustawianie rozmiaru wszystkich kolumn w tabeli atrybutów
Dotychczasowe opcje \"Ustaw szerokość\" i \"Dopasuj automatycznie\" dla kolumn rozszerzono o możliwość zastosowania zmiany rozmiaru pola do wszystkich kolumn.

Obejmuje to możliwość ustawienia stałej szerokości lub użycia opcji \"Dopasuj automatycznie\" dla wszystkich kolumn. Działania te są dostępne w menu kontekstowym nagłówka tabeli atrybutów, otwieranym przez kliknięcie nagłówka pola prawym przyciskiem myszy.

![obraz3](images/entries/424dea8c61279f20c7f3ca5bf3cd13c21f999987.webp)

Tę funkcję opracował [Ben Wirf](https://github.com/benwirf)
### Funkcja: Łatwy eksport/import konfiguracji uwierzytelniania
Od wersji QGIS 3.20 użytkownicy mogą łatwo eksportować i importować konfiguracje uwierzytelniania za pomocą dwóch działań w panelu uwierzytelniania w ustawieniach QGIS. Wyeksportowane konfiguracje można zabezpieczyć hasłem, aby zapobiec wyciekowi poufnych informacji.

Znacznie ułatwia to współdzielenie różnych konfiguracji uwierzytelniania przez wielu użytkowników QGIS, zwłaszcza w przypadku bardziej złożonych metod konfiguracji, takich jak oauth2.

Tę funkcję sfinansowało miasto Yverdon-les-Bains

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Czas
### Funkcja: Kroki nawigacji czasowej
Do kontrolera czasowego dodano opcję kroku nawigacji czasowej \"znaczniki czasu źródła\". Po jej wybraniu nawigacja czasowa przechodzi między wszystkimi dostępnymi zakresami czasu z warstw w projekcie. Jest to przydatne, gdy projekt zawiera warstwy z nieciągłymi okresami dostępności danych, takie jak usługa WMS-T udostępniająca obrazy z nieregularnych dat. Opcja ta pozwoli użytkownikom przechodzić tylko między zakresami czasu, w których wyświetlany jest kolejny dostępny obraz.

![obraz4](images/entries/09959743079b809c8969b49f5fbbffe774aeb644.gif)

Tę funkcję sfinansowano ze środków Natural resources Canada w ramach umowy: 3000720707

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ulepszone ustawienia WMS-T
Uproszczono ustawienia WMS-T i wprowadzono elementy sterujące ułatwiające wybór żądanego czasu dla niektórych dostawców danych.

Zmiany wprowadzono, aby osiągnąć następujące cele:
- Wyraźniej pokazać, za co dokładnie odpowiada każde ustawienie
- Wyraźniej przedstawić współdziałanie i relacje między poszczególnymi ustawieniami
- Jasno wskazać, które ustawienia mają zastosowanie, niezależnie od tego, czy warstwą steruje kontroler czasowy, czy ustawienia dotyczą wyłącznie statycznych warstw WMS-T
- Dla serwerów udostępniających nieciągły zbiór dat i godzin zamiast zakresu dat wprowadzono pole kombi, eliminując konieczność ręcznego wprowadzania prawidłowych dat

Przykład ustawień dla serwera udostępniającego zakres dostępnych dat:

![dostępne](images/entries/5959d2a149797fdbd8108653dad86b4ba93d54a1.gif)

Przykład ustawień dla serwera udostępniającego jedynie listę dostępnych dat i godzin:

![data i godzina](images/entries/f8d2510c5cdf7241f1ed61a9bdd0211f1d6fb0f7.gif)

![obraz7](images/entries/f8ab8c722dde210f851f838752916bfe76147420.webp)

Tę funkcję sfinansowano ze środków Natural resources Canada w ramach umowy: 3000720707

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nawigacja czasowa za pomocą poziomego przewijania rolką myszy
Przewijanie w poziomie za pomocą rolki myszy (jeśli jest obsługiwane), gdy kursor znajduje się w obszarze mapy, pozwoli użytkownikom przesuwać suwak nawigacji czasowej wstecz i do przodu, czyli \"przewijać\" czas

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Narzędzia mapy
### Funkcja: Integracja geokodera Nominatim
Geokoder Nominatim jest teraz natywnie zintegrowany z QGIS i dostępny od razu po instalacji! QGIS udostępnia filtr Nominatim w lokalizatorze, a także narzędzie przetwarzania \"Wsadowy geokoder Nominatim\" do wsadowego geokodowania lokalizacji.

*Filtr Nominatim w lokalizatorze*

Widżet paska lokalizatora QGIS (domyślnie pasek wyszukiwania w lewym dolnym narożniku, CTRL+K) obsługuje teraz wyszukiwanie lokalizacji za pomocą geokodera Nominatim z użyciem przedrostka \'\>\'.

Użytkownicy mogą teraz wyszukiwać lokalizacje, wpisując w lokalizatorze zapytanie w formacie `> search string`, i otrzymają wybór wyników. Wybranie wyniku wyszukiwania przesunie zasięg widoku mapy do tej lokalizacji.

*Wsadowy geokoder Nominatim*

Ponadto do panelu narzędzi przetwarzania QGIS w grupie narzędzi wektorowych dodano nowy algorytm \"Wsadowy geokoder Nominatim\", który umożliwia użytkownikom geokodowanie wielu lokalizacji jednocześnie.

Nominatim to usługa geokodowania korzystająca z danych projektu OpenStreetMap. Obowiązują ograniczenia użytkowania i częstotliwości zapytań - 1 zapytanie na sekundę - zgodnie z zasadami użytkowania OpenStreetMap Foundation (OSMF), a dane są udostępniane na warunkach licencji ODbl. Ponadto zapytania do usługi Nominatim mogą zawierać informacje telemetryczne.

Domyślne udostępnienie tej znakomitej usługi geokodowania nie byłoby możliwe bez hojności i zaangażowania OSMF.

![obraz8](images/entries/bd1b0900b9e2b2756dbc9c9aa90f8b8f34ef166e.gif)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Interfejs użytkownika
### Funkcja: Ulepszenia okna dialogowego historii przetwarzania
W oknie dialogowym historii przetwarzania wprowadzono szereg ulepszeń interfejsu użytkownika, w tym przegrupowano algorytmy w logiczne struktury folderów i zastosowano osobne ikony dla poszczególnych algorytmów. Znalezienie algorytmu uruchomionego w zeszłym tygodniu nigdy nie było tak łatwe!

![obraz9](images/entries/4e8fa82827363fa9b82ed5b79c1b84f12a220465.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Ikony warstw mapy w oknie dialogowym kreatora wyrażeń
Okno dialogowe kreatora wyrażeń wyświetla teraz ikony warstw mapy obok listy warstw w grupie nadrzędnej \'Warstwy mapy\'. Przyspiesza to przeglądanie listy i zapewnia dodatkowy kontekst.

![obraz10](images/entries/2128b48e7c773959e0305181db1b4da9c917889d.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Filtrowanie w przeglądarce SVG
Interfejs przeglądarki SVG obsługuje teraz proste filtrowanie tekstowe, umożliwiając użytkownikom filtrowanie dostępnych obrazów SVG na podstawie podanego ciągu znaków.

![obraz11](images/entries/3e4dfa0a3e25db1821ae914eeec5c34d7c125ebf.gif)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
## Styl
### Funkcja: Typ warstwy symbolu „Linia interpolowana” dla warstw wektorowych
QGIS udostępnia nowy typ warstwy symbolu \"Linia interpolowana\", który pozwala renderować linię o zmiennym kolorze i/ lub szerokości.

Ten symbol oferuje szerokie możliwości konfiguracji i pozwala użytkownikom między innymi powiązać atrybuty lub wyrażenia z każdym końcem linii lub krzywej. Wartości są interpolowane wzdłuż linii między jej końcami. Kolor konfiguruje się za pomocą widżetu cieniowania opartego na palecie kolorów.

![obraz12](images/entries/ebfd1d989cdb0d61ab56ab5a629a82a716446666.gif)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracował [Vincent Cloarec](https://github.com/vcloarec)
### Funkcja: Przycinanie symbolu linii prostej
Dodano opcję przycinania początku i końca symboli linii prostej, która pozwala podczas renderowania pomijać początkowy i końcowy odcinek linii na odległość ustawioną przez użytkownika. Przydaje się to do tworzenia złożonych symboli, w których warstwa liniowa nie powinna nakładać się na warstwy symboli znaczników umieszczone na początku lub końcu obiektu liniowego, na przykład w przypadku tras transportowych. Odległość przycinania można określić w różnych jednostkach, w tym jako procent całkowitej długości linii, a także skonfigurować jako właściwość opartą na danych.

Galeria przykładów zastosowania tej funkcji:

![obraz13](images/entries/f0cad8bbc2de6c44b22c4875c45ed6e24e9f4bf6.webp)

![obraz14](images/entries/14f48f5bcc891d1c97a8b187f53bb21c6dd6dff6.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowy moduł renderujący \"Osadzone style\" z obsługą stylów obiektów OGR
Dodano nowy moduł renderujący \"Osadzone style\", który udostępnia style obiektów OGR, umożliwiając QGIS automatyczną symbolizację danych w niektórych formatach zawierających informacje o stylu, takich jak pliki KML lub TAB.

Ta funkcja implementuje [QEP-209](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/209)

Obsługa powinna automatycznie obejmować wszystkie sterowniki GDAL, które implementują API stylów obiektów OGR.

Obecnie obsługiwana jest tylko konwersja symboli liniowych, ale trwają prace nad obsługą symboli punktowych i poligonowych.

![obraz15](images/entries/44767fa890705c09d9c4b21b998807c7999ddde4.gif)

Ta funkcja obsługuje również bezpośrednią konwersję modułów renderujących osadzone symbole na moduły renderujące sklasyfikowane lub oparte na regułach. Umożliwia to QGIS automatyczne tworzenie kategorii lub reguł definiujących symbolizację na podstawie identyfikatorów odpowiednich obiektów:

![obraz16](images/entries/3a408fbcff1ee8d5889c3fe30c0d9d831b050698.gif)

![obraz17](images/entries/be73e288ed1f46860868a6ae49e7d1f8604082b9.webp)

Tę funkcję sfinansowała duńska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowe kształty i style zakończeń znaczników eliptycznych
Do warstwy symbolu znacznika eliptycznego dodano kilka nowych kształtów — półłuki i strzałki — a także ustawienie pozwalające zmieniać styl zakończenia kształtów eliptycznych złożonych wyłącznie z obrysu.

![obraz18](images/entries/3b34a6b8ceb5cad5a423a10562511457c0c21396.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Ustawianie stylów zakończeń prostych znaczników
QGIS umożliwia teraz ustawianie stylu zakończenia pióra (czyli końca linii) dla warstw symboli prostych znaczników. Jest to przydatne w przypadku symboli złożonych wyłącznie z obrysu, takich jak znaczniki krzyża i grotu strzałki, w których warto stosować zaokrąglone zakończenia zamiast kwadratowych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość ustawiania stylu zakończenia pióra dla warstw symboli znaczników eliptycznych
Znaczniki eliptyczne umożliwiają teraz również zmianę stylów zakończenia pióra (końca linii)

![obraz19](images/entries/5d01d2759751cf797586797a74beea3c9561677d.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Zmienna \@geometry_ring_num dla pierścieni poligonów
Dodano nową zmienną `@geometry_ring_num` do stylizacji opartej na danych podczas renderowania pierścieni poligonów. Zmienna jest dostępna zawsze, gdy renderowany jest obrys poligonu, na przykład jako linia prosta lub linia znaczników. Ta właściwość oparta na danych będzie miała wartość 0 dla pierścienia zewnętrznego i będzie odpowiednio zwiększana (1, 2, 3\... itd.) dla kolejnych pierścieni wewnętrznych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Etykietowanie
### Funkcja: Symbole wypełnienia tła etykiet
Tła etykiet w kształcie prostokąta, kwadratu, koła i elipsy mogą teraz korzystać z symboli wypełnienia.

Rozszerza to dotychczasową obsługę prostego wypełnienia i obrysu tych teł, pozwalając wykorzystać pełne możliwości symbolizacji QGIS do ich renderowania, w tym korzystać z \"zapisanych stylów\".

![obraz20](images/entries/5698488e5fae8bdd876dfe754b56bfad0c3fd950.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Ustawienia trybu mieszania dla odnośników etykiet
Odnośniki etykiet mogą teraz korzystać z zaawansowanych trybów mieszania dostępnych w QGIS

![obraz21](images/entries/4dd84f1e0b5ec295da997ffd84fb15b2cae25b13.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Kotwiczenie etykiet linii z uwzględnieniem całej linii
W poprzednich wersjach podczas obliczania położenia punktu zakotwiczenia etykiety linii QGIS uwzględniał tylko widoczną część obiektu. W niektórych przypadkach wpływało to na oczekiwane położenie etykiety. Nowe ustawienie \"Użyj całej linii\" pozwala użytkownikom dostosować to zachowanie do swoich potrzeb, tak aby przed umieszczeniem etykiety można było uwzględnić cały obiekt, a nie tylko jego obecnie widoczną część.

![obraz22](images/entries/1a1788cc98f860e53b8ba3b1b2d7ad5b0969179f.webp)

Tę funkcję sfinansowało miasto Zurych

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Promień zaokrąglenia narożników odnośników dymkowych
Style odnośników dymkowych obsługują teraz zaokrąglone narożniki dzięki wprowadzeniu opcji \"promień zaokrąglenia narożników\", co ułatwia tworzenie estetycznych projektów.

![obraz23](images/entries/9c3d5b37de37e8db7168e68229a6bb3cd02138e6.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Odnośniki balonowe (dymki dialogowe)
Dla etykiet dostępny jest nowy styl odnośnika \"balon\", czyli dymek dialogowy.

![obraz24](images/entries/7dcb80eacfb6e10dc6b6b05a160421a93ee78d14.webp)

Tę funkcję sfinansował SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Styl odnośnika w postaci krzywej
Dodano nowy styl odnośnika \"Krzywa\", który pozwala tworzyć estetyczne pod względem kartograficznym odnośniki w postaci krzywych między etykietami a obiektami

Ustawienia obejmują:
- Wybór określonej orientacji krzywej (zgodnie z ruchem wskazówek zegara lub przeciwnie do ruchu wskazówek zegara)
- Opcja automatycznej orientacji, która określa optymalną orientację dla każdej etykiety z osobna
- Regulacja stopnia krzywizny linii odnośników.

![odnośnik w postaci krzywej](images/entries/fd1a05c782e4e2e487a5ed876dc6c396269b0acf.gif)

![obraz26](images/entries/42e4e2dd600bceda0ff426996577761d9e8b1638.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wyróżnianie przypiętych punktów początkowych lub końcowych odnośników
Gdy opcja \"pokaż przypięte etykiety\" jest włączona, QGIS wyróżnia teraz również wszystkie przypięte punkty początkowe lub końcowe odnośników. Pozwala to użytkownikom od razu zobaczyć, które punkty odnośników zostały umieszczone ręcznie, a które automatycznie.

![obraz27](images/entries/e1de38ee6adde2a016b8d4550111ff766211f0f7.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Automatyczne tworzenie pól pomocniczych odnośników
QGIS zarządza teraz automatycznie tworzeniem pól pomocniczych odnośników przy próbie interaktywnego przesunięcia punktu początkowego lub końcowego odnośnika. Dzięki temu przesuwanie odnośnika przebiega dokładnie tak samo jak przesuwanie etykiety, a system nie wymaga od użytkowników wcześniejszego tworzenia pól pomocniczych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Przyciąganie odnośników
Podczas interaktywnego przesuwania linii odnośnika przytrzymanie klawisza Shift powoduje teraz przyciąganie odnośnika do kątów co 15 stopni

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Skrót do włączania i wyłączania etykiet warstw
Do menu kontekstowego warstw wektorowych w panelu warstw dodano skrót do włączania i wyłączania etykietowania. Pozwala to szybko włączać lub wyłączać etykiety bez utraty ich konfiguracji. Jeśli dla warstwy nigdy nie skonfigurowano etykietowania, a ta opcja zostanie zaznaczona, QGIS spróbuje zastosować do warstwy prostą konfigurację etykietowania z użyciem domyślnych parametrów.

![obraz28](images/entries/023bb952056e1d7f41e7a06590000f17b76d6d45.gif)

Tę funkcję sfinansowano ze środków Natural resources Canada w ramach umowy: 3000720707

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Punkty początkowe i końcowe odnośników oparte na danych
Linie odnośników etykiet mogą teraz mieć punkty początkowe i końcowe oparte na danych, co przydaje się do ręcznej kontroli dokładnego położenia poszczególnych linii odnośników.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Interaktywne przesuwanie odnośników za pomocą narzędzia Przesuń etykietę
Ta zmiana umożliwia przesuwanie punktów końcowych odnośników także za pomocą interaktywnego narzędzia \"Przesuń etykiety\", gdy dla odnośnika ustawiono oparte na danych pola początku lub końca.

![obraz29](images/entries/8bb0e3614666059f3fe66065173f207d335d3800.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Chmury punktów
### Funkcja: Obsługa zdalnych zestawów danych (EPT)
Zestawy danych chmur punktów przetworzone do [formatu EPT](https://entwine.io/entwine-point-tile.html) można wczytywać ze zdalnych serwerów HTTP(S), podobnie jak kafelki rastrowe/wektorowe. Umożliwia to dostęp do dużych zestawów danych chmur punktów bez konieczności wcześniejszego pobierania ich jako plików LAS/LAZ. Format EPT jest zoptymalizowany pod kątem podziału na kafelki i przesyłania strumieniowego, więc QGIS pobiera tylko niewielkie ilości danych niezbędne do wyświetlenia bieżącego widoku w danej rozdzielczości. Działa to zarówno w widoku 2D, jak i 3D.

Jeśli masz zestawy danych chmur punktów w formacie LAS/LAZ, możesz je przekonwertować do EPT za pomocą [Entwine](https://github.com/connormanning/entwine) lub [Untwine](https://github.com/hobu/untwine) (dostarczanego także z QGIS).

Sposób użycia: Menedżer źródeł danych \> zakładka Chmura punktów \> wybierz \"Protokół\" jako typ źródła i wprowadź URL zestawu danych (zwykle kończący się na \"ept.json\").

Możesz przeprowadzić test z użyciem [danych LIDAR z USGS](https://usgs.entwine.io/) - wystarczy użyć linku z kolumny \"EPT\" dla jednego z zestawów danych. Przykładowe punkty końcowe:
- [Chicago](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_IL_4County_Cook_2017_LAS_2019/ept.json)
- [Mount Baker](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_WA_MtBaker_2015_LAS_2017/ept.json)
- [Dania](https://na-c.entwine.io/dk/ept.json)
- [Niderlandy AHN2](https://na-c.entwine.io/ahn/ept.json)

Przy okazji, każdy zestaw danych chmury punktów wczytywany przez QGIS jest najpierw przetwarzany do formatu EPT (poszukaj podkatalogu \"ept_XXX\" w miejscu, w którym znajdują się oryginalne dane), więc wystarczy skopiować ten katalog \"ept_XXX\" na serwer HTTP(S), aby móc korzystać z tej funkcji.

![obraz30](images/entries/50ed450146655afb5c6ae68f0ead344cfc9eea73.webp)

Tę funkcję sfinansował [Hobu](https://hobu.co/)

Tę funkcję opracował [Belgacem Nedjima (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Układy wydruku
### Nowość: opcja \"Konwertuj na tekst statyczny\"
Podczas korzystania z etykiet dynamicznych lub opartych na wyrażeniach użytkownicy mogą teraz wybrać opcję \"Konwertuj na tekst statyczny\", dodaną do menu rozwijanego obok \"Wstaw/edytuj wyrażenie...\" w widżecie właściwości etykiety układu.

Ta opcja oblicza bieżące wartości wszystkich dynamicznych części treści etykiety i zastępuje te części obliczonymi wartościami.

Pozwala to łatwo przekształcić etykiety dynamiczne w statyczne, aby użytkownicy mogli w razie potrzeby ręcznie dopracować wyniki.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: ulepszony podgląd warstw XYZ w elementach mapy
Ulepszono obsługę warstw XYZ wyświetlanych w podglądzie elementów mapy w układzie, aby podczas powiększania i pomniejszania widoku w oknie dialogowym projektanta układów poziomy powiększenia ich kafelków odpowiadały poziomom w wyeksportowanym układzie. Użytkownicy mogą teraz łatwiej dopracować rozmieszczenie elementów (etykiet, legendy, obrazów itp.) na tle podglądu mapy, który lepiej odpowiada docelowemu wynikowi.

Tę funkcję sfinansował Kanton Zug - Amt für Raum und Verkehr (ARV)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Wyrażenia
### Nowość: funkcja length3D
Dodano funkcję \"length3D\", która zwraca długość 3D geometrii typu LineGeometry. Oblicza ona kartezjańską długość 3D liniowego obiektu geometrycznego. Jeśli geometria nie jest obiektem liniowym 3D, funkcja zwraca jej długość 2D.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Rozszerzone funkcje wyrażeń dla tablic
Dodano następujące wyrażenia dla tablic:
- array_count
- array_prioritize
- array_replace

Tę funkcję sfinansował kanton Lucerna

Tę funkcję opracował [Damiano Lombardi](https://github.com/domi4484)
### Nowość: Funkcja wyrażeń zwracająca typ MIME
Nowa funkcja wyrażeń `mime_type( bytes )` zwraca typ MIME, czyli [typ mediów](https://en.wikipedia.org/wiki/Media_type), wejściowego obiektu bajtowego

![obraz31](images/entries/c6aa4689915ec3337efac4284ed39a15e8cadddf.webp)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Wektoryzacja
### Nowość: Wybór atrybutów z największej geometrii podczas łączenia
W oknie potwierdzenia wyświetlanym podczas korzystania z narzędzi edycyjnych do łączenia obiektów na warstwach poligonowych i liniowych dodano przycisk wyboru atrybutów z największej geometrii.

![obraz32](images/entries/e27a6a42f878cdfec87021d53241457aa1d8845f.webp)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Nowość: Tryb digitalizacji strumieniowej
Gdy tryb digitalizacji strumieniowej jest aktywny, punkty są dodawane automatycznie w ślad za ruchem kursora myszy, co przypomina \"rysowanie odręczne\".

Naciśnięcie klawisza \"R\" podczas digitalizacji przełącza między digitalizacją strumieniową a zwykłą (lub digitalizacją ciągu łuków kołowych).

Działa z wieloma narzędziami mapy, m.in. do tworzenia nowych obiektów liniowych lub poligonowych, dodawania pierścieni, dodawania części, zmiany kształtu, dzielenia obiektów i dzielenia części.

![obraz33](images/entries/854b65b029335216c7e37c89168389f945e62fe2.gif)

Tę funkcję sfinansowano ze środków Natural resources Canada w ramach umowy: 3000720707

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowa opcja przyciągania \"Punkty końcowe linii\"
Po włączeniu tego trybu przyciąganie działa tylko do początkowych lub końcowych wierzchołków linii. W przypadku przyciągania do warstwy poligonowej uwzględniany jest tylko pierwszy wierzchołek każdego pierścienia.

Tę funkcję sfinansowano ze środków Natural resources Canada w ramach umowy: 3000720707

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zaznaczanie wierzchołków poligonem
Użytkownicy mogą teraz używać klawisza ALT do zaznaczania wierzchołków poligonem podczas digitalizacji.

Powinno to ułatwić zaznaczanie konkretnych wierzchołków za pomocą narzędzia wierzchołków, ograniczając potrzebę wielokrotnego dodawania wierzchołków do bieżącego zaznaczenia i usuwania ich z niego przy użyciu klawiszy SHIFT lub CTRL.

Ogranicza to również potrzebę pomysłowego obracania widoku mapy w celu odpowiedniego ustawienia wierzchołków do zaznaczenia i usprawnia edycję, na przykład zaznaczanie wierzchołków krętej drogi tylko po jednej stronie.

Funkcja ta obsługuje następujące operacje:
- Kliknij z wciśniętym klawiszem Alt, używając narzędzia wierzchołków, aby rozpocząć digitalizację poligonu.
- Każde kolejne kliknięcie dodaje nowy wierzchołek do tymczasowego poligonu zaznaczenia.
- Klawisz Backspace/ Delete usuwa ostatnio dodany wierzchołek tymczasowego poligonu zaznaczenia.
- Klawisz Esc anuluje tryb zaznaczania poligonem, podobnie jak usunięcie wszystkich wierzchołków tymczasowego poligonu zaznaczenia klawiszem Backspace lub Delete.
- Kliknięcie prawym przyciskiem myszy kończy digitalizację poligonu i zaznacza wszystkie wierzchołki wewnątrz tymczasowego poligonu.

![obraz34](images/entries/d4a70011e9064862c99827f5b940805dd2d45182.gif)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
## Zarządzanie danymi
### Funkcja: Ikona ostrzegawcza w drzewie warstw dla warstw z niedokładnościami układu współrzędnych
Dodano nową opcję \"Pokaż ostrzeżenia o dokładności układów współrzędnych dla warstw w legendzie projektu\". Po jej zaznaczeniu nowa ikona ostrzegawcza będzie wskazywać warstwy, w których układzie współrzędnych wykryto problemy z dokładnością.

Przykładami warstw o niskiej dokładności mogą być warstwy z dynamicznym układem współrzędnych bez dostępnej epoki współrzędnych lub z układem współrzędnych opartym na zespole układów odniesienia, którego dokładność przekracza limit ustawiony przez użytkownika.

Ta opcja jest domyślnie wyłączona i przeznaczona do zastosowań inżynierskich, BIM oraz innych branż, w których niedokładności rzędu metra lub mniejsze są bardzo niebezpieczne.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Podstawowa obsługa epoki współrzędnych dynamicznego układu współrzędnych
Dodano podstawową obsługę epoki współrzędnych dynamicznych układów współrzędnych (niepowiązanych na stałe z płytą tektoniczną), zgodnie z odpowiednimi aktualizacjami biblioteki [GDAL](https://github.com/OSGeo/gdal/pull/3810).

W QGIS dodano obsługę uwzględniania źródłowej lub docelowej epoki współrzędnych podczas transformacji do dynamicznego układu współrzędnych lub z niego.

Przy próbie transformacji między dynamicznymi układami współrzędnych o różnych epokach, co nie jest obecnie obsługiwane przez PROJ, użytkownikowi zostanie wyświetlony komunikat ostrzegający, że wyniki mogą być mylące i nie należy ich używać do prac wymagających wysokiej dokładności.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ulepszenia informacji o odwzorowaniach
W QGIS wprowadzono różne ulepszenia w obsłudze i prezentacji informacji o odwzorowaniach, w tym:
- Dodanie API do pobierania szczegółów operacji PROJ dla układów współrzędnych
- Możliwość wyświetlania rozszerzonych informacji o układzie współrzędnych warstwy w zakładce informacyjnej we właściwościach warstwy, w tym ostrzeżeń dotyczących dokładności
- Dodanie zmiennej `@map_crs_projection` do pobierania przystępnej nazwy odwzorowania mapy (np. \"odwzorowanie równopolowe Albersa\")

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ostrzeżenia dotyczące układów współrzędnych opartych na zespole układów odniesienia
Po wybraniu układu współrzędnych opartego na zespole układów odniesienia QGIS wyświetla teraz w widżecie wyboru odwzorowania ostrzeżenie informujące użytkownika o nieodłącznym ograniczeniu dokładności wybranego układu współrzędnych.

![obraz35](images/entries/b99e932e308d3b6d2b3868a88f3528386adb3d1f.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zachowywanie metadanych warstwy przy eksporcie do plików wektorowych
W oknie dialogowym eksportu do pliku wektorowego dodano pole wyboru \"Zachowaj metadane warstwy\". Po jego zaznaczeniu wszystkie metadane warstwy źródłowej zostaną skopiowane i zapisane w pliku docelowym.

Ta funkcja jest domyślnie włączona i zapewnia prawidłowe przenoszenie metadanych do nowo tworzonych elementów, co jest szczególnie skuteczne przy korzystaniu z formatu GPKG.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Notatki warstwy
QGIS obsługuje teraz \"notatki warstwy\", które można tworzyć za pomocą polecenia \"Dodaj notatki warstwy\" w menu kontekstowym warstwy.

Notatki te są zapisywane osobno dla każdej warstwy w każdym projekcie. Mogą służyć do przechowywania ważnych komunikatów dla użytkowników projektu, takich jak listy zadań, instrukcje przetwarzania lub zarządzania, a także dowolnych innych metadanych tekstowych.

Ikona notatnika w panelu warstw wskazuje warstwy, do których dołączono notatki. Kliknięcie ikony wskaźnika notatek otwiera notatkę do edycji.

Tę funkcję omówiono w [QEP-206](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/206)

Notatki te można kopiować i wklejać w tradycyjny sposób używany do przenoszenia stylów między warstwami w QGIS.

Notatki warstw są również obsługiwane i przechowywane w plikach QML (styl QGIS) i QLR (definicja warstwy QGIS).

![obraz36](images/entries/250d188c3987a1247b9e3a414d5d72c9c681b0ad.webp)

Tę funkcję sfinansowała firma Alta Ehf

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Automatyczne wczytywanie metadanych .shp.xml
QGIS będzie teraz automatycznie wczytywać i konwertować metadane ESRI zapisane w pomocniczym pliku .shp.xml. Jeśli podczas wczytywania danych Shapefile obecne są te pliki metadanych, zostaną one automatycznie wczytane, a metadane warstwy zostaną odpowiednio uzupełnione dostępnymi informacjami.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Automatyczne przekształcanie danych warstw z geobaz plikowych ESRI w metadane warstw QGIS
Podczas wczytywania danych z pliku .gdb QGIS automatycznie podejmie próbę przeniesienia jak największej części oryginalnych metadanych ESRI do metadanych QGIS, tak aby były od razu dostępne do użycia.

Tę funkcję sfinansowała firma North Road / SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Odczytywanie domen pól z zestawów danych
W przypadku formatów obsługujących osadzone definicje domen pól (obecnie GPKG i GDB) QGIS automatycznie przekształca osadzoną domenę pola w odpowiadającą jej konfigurację edytora tego pola w QGIS.

Oznacza to, że dane GPKG/GDB z domenami kodowanych wartości pól będą automatycznie wczytywane do QGIS z zachowaniem prawidłowej konfiguracji widżetu Mapa wartości, dzięki czemu użytkownicy zobaczą opisy wartości pól zamiast samych kodów. Dla pól z domeną typu zakres (min/max) również zostanie ustawiony odpowiedni widżet zakresu.

Tę funkcję sfinansowała firma North Road

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość wczytywania warstw GPKG typu GEOMETRY
GeoPackage obsługuje warstwy o ogólnym typie \"geometry\". W wydaniu QGIS 3.20 można już je wczytywać i określać żądany typ geometrii podczas wczytywania, tak jak w przypadku PostGIS.

![obraz37](images/entries/a37aab7ea49b4870a931206e88811ebabcff6546.webp)

Tę funkcję opracował [Marco Bernasocchi (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Obsługa pól typu lista tekstów i lista liczb podczas edycji offline
Użytkownicy PostGIS mają powód do radości: edycja offline stała się nieco inteligentniejsza i obsługuje teraz pola typu lista tekstów i lista liczb.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Formularze i widżety
### Funkcja: Używanie ostatnich wartości dla nowo tworzonych obiektów z ustawieniem osobno dla każdego pola
Rozszerzono kontrolę nad tym, czy ostatnio wprowadzone wartości pól mają być ponownie używane podczas tworzenia nowych obiektów — można to teraz ustawić niezależnie dla każdego pola atrybutowego w każdej warstwie.

Dotychczas tę funkcję konfigurowano za pomocą opcji globalnej, która powoduje zapamiętywanie wartości WSZYSTKICH pól we WSZYSTKICH warstwach i ich ponowne używanie podczas tworzenia nowych obiektów w trakcie sesji QGIS.

Pozwala to dokładniej kontrolować zachowanie formularza, gdy niektóre wartości warto wykorzystać ponownie, a inne należy wyczyścić lub ustawić na wartość domyślną na podstawie wyrażenia.

![obraz38](images/entries/73f699bdf27a1b3b35de96e7a233d12a49b585d9.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Widżet widoku JSON
Nowy widżet widoku do wyświetlania danych JSON w sposób przyjazny dla użytkownika. Dane można wyświetlać jako tekst z podświetlaniem składni lub jako drzewo.

![obraz39](images/entries/1061561e58e1b0807158ab415f4a13b43589d824.gif)

Tę funkcję sfinansował [kanton Solura](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/geoportal/)

Tę funkcję opracował [Damiano Lombardi](http://damiano@opengis.ch)
## Legenda warstwy
### Funkcja: Pozycje legendy dla \"etykiet\" warstw wektorowych
QGIS obsługuje teraz dodawanie pozycji legendy dla etykiet warstw, które będą przedstawiać styl czcionki i klasy etykietowania obiektów wektorowych.

Taka pozycja legendy pozwala użytkownikom jednoznacznie identyfikować obiekty na podstawie stylu etykiet, nawet gdy nie jest używana symbolizacja obiektów.

Sterowanie tym zachowaniem umożliwia opcja \"pokaż legendę etykiet\" dodana do zakładki legendy we właściwościach warstwy wektorowej.

![obraz40](images/entries/89218cecca8823903e432b9cd1a38280cc5101a9.webp)

Tę funkcję sfinansował kanton Glarus

Tę funkcję opracował [mhugent](https://github.com/mhugent)
## Processing
### Funkcja: Dodanie do algorytmu „Pakietuj warstwy” opcji zapisu metadanych warstwy
Ta dodatkowa opcja rozszerza algorytm „Pakietuj warstwy” i pozwala skopiować metadane warstwy źródłowej do pliku GeoPackage, gdzie będą używane jako domyślne metadane warstwy.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Algorytm „Właściwości warstwy rastrowej”
Ten algorytm pobiera podstawowe właściwości warstwy rastrowej, takie jak rozmiar w pikselach, wymiary piksela (jednostki mapy na piksel), liczba kanałów i wartość oznaczająca brak danych.

Służy on do wyodrębniania tych przydatnych właściwości w celu użycia ich jako wartości wejściowych w innych algorytmach modelu, na przykład do przekazania rozmiarów piksela istniejącego rastra do algorytmu rastrowego GDAL.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ulepszona operacja rasteryzacji z obsługą 3D
Proces rasteryzacji GDAL (konwersji danych wektorowych na raster) obsługuje teraz dane 3D, umożliwiając użycie wartości Z (wysokości) obiektu do wyodrębniania wartości wpisywanych do rastra.

Użycie tej opcji oznacza, że wartość wpisywana do rastra powinna być wyodrębniana z wartości „Z” obiektu. Działa z punktami i liniami (interpolacja liniowa wzdłuż każdego segmentu). W przypadku poligonów działa poprawnie tylko wtedy, gdy obiekty są płaskie (tj. mają tę samą wartość Z we wszystkich wierzchołkach)

Tę funkcję opracował [talledodiego](https://github.com/talledodiego)
### Funkcja: Zapis wybranej opcji w algorytmie „Pakietuj warstwy”
Algorytm „Pakietuj warstwy” zmodyfikowano tak, aby umożliwiał zapisywanie tylko zaznaczonych obiektów

Tę funkcję opracował [Stefan Conrads](https://github.com/stefancon)
### Funkcja: Poziomy rejestrowania dla kontekstu przetwarzania
Do QgsProcessingContext dodano nową właściwość określającą poziom rejestrowania

Pozwala to algorytmom dostosowywać komunikaty wyjściowe do poziomu rejestrowania.

Narzędzie wiersza poleceń qgis_process otrzymało przełącznik \--verbose, który włącza szczegółowe komunikaty dziennika.

Tę funkcję sfinansowała Natural resources Canada w ramach umowy: 3000720411

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Przebudowa algorytmu przyciągania geometrii znacznie przyspiesza jego działanie
W tym cyklu rozwoju przebudowano wewnętrzne mechanizmy algorytmu przyciągania geometrii w QGIS, co znacznie przyspieszyło jego działanie. Przetwarzanie zestawów danych, które mogło trwać ponad 10 minut, zajmuje teraz mniej niż 10 sekund.

Tę funkcję sfinansowała [SwissTierras Colombia](https://www.swisstierrascolombia.com)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Dodanie funkcji last_value do algorytmu „Agreguj”
Narzędzie przetwarzania „Agreguj” zawiera teraz funkcję agregującą `last_value`, która jest szczególnie przydatna podczas pracy z danymi wejściowymi, których kolejność ma znaczenie.

![obraz41](images/entries/77afe9dba20e9134db3a1c628c5eeebab275b87a.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Opcje projektu i programu
### Funkcja: Dodanie globalnej opcji wyłączania monitorowania katalogów
Pozwala użytkownikom ręcznie wyłączyć domyślne monitorowanie katalogów w przeglądarce, a także udostępnia mechanizm wyłączania tego potencjalnie niepożądanego zachowania we wdrożeniach firmowych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Interfejsy API do eksportu i importu konfiguracji uwierzytelniania w formacie XML
QGIS udostępnia teraz funkcje eksportu i importu w menedżerze uwierzytelniania QGIS. Ta funkcjonalność nie jest jeszcze dostępna w interfejsie użytkownika. Złożone konfiguracje uwierzytelniania z licznymi…, takie jak OAuth2, można opcjonalnie szyfrować lub przechowywać w postaci zwykłego tekstu, aby usprawnić zarządzanie uwierzytelnianiem.

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Przeglądarka
### Funkcja: Własne kolory ikon katalogów w przeglądarce
QGIS pozwala teraz użytkownikom ustawiać własny kolor ikony dla poszczególnych katalogów w przeglądarce. W praktyce umożliwia to użytkownikom \"oznaczanie\" katalogów, co ułatwia szybkie poruszanie się po złożonych strukturach katalogów w przeglądarce.

![obraz42](images/entries/5135bb429434786f87aca3d2deeb980ce874ae44.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Usunięcie grupy OWS z przeglądarki QGIS
Z panelu przeglądarki QGIS usunięto niedziałającą i zbędną grupę \"OWS\".

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
## Źródła danych
### Funkcja: Dodanie w OGR obsługi typów danych będących listami liczb całkowitych, rzeczywistych i 64-bitowych liczb całkowitych
Do sterownika OGR dodano kolejne typy pól listowych dla obsługiwanych typów danych, takich jak Geojson.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Rozszerzenie możliwości odczytu warstw wektorowych na inne typy warstw
Dostęp QGIS do metadanych warstwy, na przykład odczyt zasięgu warstwy z metadanych, był wcześniej ograniczony do warstw wektorowych. Teraz funkcjonalność tę rozszerzono na różne inne typy warstw, w tym warstwy rastrowe, chmury punktów i inne.

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [rldhont](https://github.com/rldhont)
## QGIS Server
### Funkcja: Krycie warstw zewnętrznych
Obsługa regulacji krycia warstw zewnętrznych/ zdalnych udostępnianych przez QGIS Server

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Konfigurowalny adres URL usługi
Do QGIS Server dodano kolejne ustawienia, aby poprawić zawartość odpowiedzi GetCapabilities, w szczególności bez konieczności wypełniania różnych pól w konfiguracji projektu QGIS. Aktualizacje te pozwalają również określać wiele ustawień za pomocą zmiennej środowiskowej lub nagłówków przekazywanych przez serwer proxy.

Dodano następujące ustawienia, które serwer będzie uwzględniał w podanej kolejności:
- Wartość zdefiniowana w projekcie dla danej usługi.
- Zmienna środowiskowa `<service>_SERVICE_URL`.
- Zmienna środowiskowa `SERVICE_URL`.
- Niestandardowy nagłówek `X-Qgis-<service>-Service-Url`.
- Niestandardowy nagłówek `X-Qgis-Service-Url`.
- Utworzenie na podstawie standardowego nagłówka `Forwarded`.
- Utworzenie na podstawie pseudostandardowych nagłówków `X-Forwarded-Host` i `X-Forwarded-Proto`.
- Utworzenie na podstawie standardowego nagłówka `Host` i protokołu serwera.
- Utworzenie na podstawie nazwy serwera i protokołu serwera.

Tę funkcję opracował [Stéphane Brunner](https://github.com/sbrunner)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| ostrzeżenie kompilatora w QgsMeshDatasetGroupStore::readXml() | nie zgłoszono | [Propozycja zmian #43304](https://github.com/qgis/QGIS/pull/43304) | N/A |
| Awaria QGIS przy użyciu GDAL 3.3 | [#43224](https://github.com/qgis/QGIS/issues/43224) | [Propozycja zmian #43306](https://github.com/qgis/QGIS/pull/43306) | [Propozycja zmian #43323](https://github.com/qgis/QGIS/pull/43323) |
| Uszkodzenie danych podczas usuwania pola w (konkretnej) warstwie GeoPackage | [#42768](https://github.com/qgis/QGIS/issues/42768) | [Propozycja zmian #43309](https://github.com/qgis/QGIS/pull/43309) | [PR #43322](https://github.com/qgis/QGIS/pull/43322) |
| PyQGIS: URI warstwy WMS-T bez timeDimensionExtent powoduje awarię QGIS | [#43158](https://github.com/qgis/QGIS/issues/43158) | [PR #43310](https://github.com/qgis/QGIS/pull/43310) | [PR #43324](https://github.com/qgis/QGIS/pull/43324) |
| Uszkodzenie danych: nieudane nadpisanie OID/FID w GPKG powoduje zapis wartości w następnej kolumnie atrybutów | [#42274](https://github.com/qgis/QGIS/issues/42274) | [PR #43311](https://github.com/qgis/QGIS/pull/43311) | [PR #43360](https://github.com/qgis/QGIS/pull/43360) |
| \"Podziel obiekty\" powoduje utratę danych | [#41283](https://github.com/qgis/QGIS/issues/41283) | [PR #43328](https://github.com/qgis/QGIS/pull/43328) | [PR #43340](https://github.com/qgis/QGIS/pull/43340) |
| Kontrole ograniczeń kluczy obcych są ignorowane w GPKG | [#34728](https://github.com/qgis/QGIS/issues/34728) | [PR #43330](https://github.com/qgis/QGIS/pull/43330) | Niewskazane |
| Dziwny komunikat o błędzie z kreatora zapytań SQL w kliencie WFS | [#42985](https://github.com/qgis/QGIS/issues/42985) | [PR #43334](https://github.com/qgis/QGIS/pull/43334) | [PR #43341](https://github.com/qgis/QGIS/pull/43341) |
| Obsługa odpowiedzi ExceptionReport w WFS 1.1.0: QGIS szuka atrybutu \'exceptionCode\', ale w specyfikacji jest to atrybut \'code\'. | [#42196](https://github.com/qgis/QGIS/issues/42196) | [Propozycja zmian #43335](https://github.com/qgis/QGIS/pull/43335) | [Propozycja zmian #43342](https://github.com/qgis/QGIS/pull/43342) |
| Eksport zaznaczenia z dużej warstwy WFS kończy się niepowodzeniem | [#42049](https://github.com/qgis/QGIS/issues/42049) | [Propozycja zmian #43336](https://github.com/qgis/QGIS/pull/43336) | [Propozycja zmian #43343](https://github.com/qgis/QGIS/pull/43343) |
| Długi (?) zapis WKT powoduje błąd warstwy tekstowej z separatorami w wersjach 3.16 i 3.18 | [#43256](https://github.com/qgis/QGIS/issues/43256) | [Propozycja zmian #43337](https://github.com/qgis/QGIS/pull/43337) | [Propozycja zmian #43339](https://github.com/qgis/QGIS/pull/43339) |
| Nieprawidłowy SRS podczas odczytu warstwy PostGIS | nie zgłoszono | [PR #43338](https://github.com/qgis/QGIS/pull/43338) | Niewskazane |
| Dane siatkowe z ERA5 w formacie GRIB | [#41809](https://github.com/qgis/QGIS/issues/41809) | [GDAL PR 3875](https://github.com/OSGeo/gdal/pull/3875) | [GDAL PR 3877](https://github.com/OSGeo/gdal/pull/3877) |
| Dwie przefiltrowane warstwy dostawcy OGR z tym samym źródłowym zestawem danych nie przywracają prawidłowej liczby obiektów / zasięgu po ponownym wczytaniu projektu | [#43361](https://github.com/qgis/QGIS/issues/43361) | [PR #43372](https://github.com/qgis/QGIS/pull/43372) | [PR #43394](https://github.com/qgis/QGIS/pull/43394) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](https://www.spatialys.com/en/home/)
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Menedżer źródeł danych nie potrafi ustalić dokładnego typu geometrii 3D dla tabel GeometryZ w PostGIS | [#43268](https://github.com/qgis/QGIS/issues/43268) | [PR #43326](https://github.com/qgis/QGIS/pull/43326) |  |
| Formatowanie warunkowe tabeli atrybutów nie działa przy użyciu \$geometry is NULL | [#43252](https://github.com/qgis/QGIS/issues/43252) | U mnie działa |  |
| QgsZonalStatistics.calculateStatistics() zwraca niekompletne wyniki | [#43245](https://github.com/qgis/QGIS/issues/43245) | [PR #43332](https://github.com/qgis/QGIS/pull/43332) | [PR #43378](https://github.com/qgis/QGIS/pull/43378) |
| Nieprawidłowe żądanie w feed.qgis.org | [#43232](https://github.com/qgis/QGIS/issues/43232) | [PR #43333](https://github.com/qgis/QGIS/pull/43333) | Nie dotyczy |
| Serwer: WFS3/API Features - nakładające się kolumny/treść na stronach HTML elementów danych | [#42269](https://github.com/qgis/QGIS/issues/42269) | [PR #43363](https://github.com/qgis/QGIS/pull/43363) | [PR #43380](https://github.com/qgis/QGIS/pull/43380) |
| Transformacja układu odniesienia z użyciem niestandardowej siatki gsb dla warstwy WMS w QGIS Server nie działa | [#43072](https://github.com/qgis/QGIS/issues/43072) | [PR #43365](https://github.com/qgis/QGIS/pull/43365) | Nie dotyczy |
| Serwer: naprawa niezgłoszonego błędu — QGIS_OPTIONS_PATH nie działa poprawnie dla PROJ | nie zgłoszono | [PR #43366](https://github.com/qgis/QGIS/pull/43366) | Niewskazane |
| getfeatureinfo nie działa w kaskadzie WFS | [#42062](https://github.com/qgis/QGIS/issues/42062) | U mnie działa |  |
| Samodzielny serwer: naprawa niezgłoszonego błędu — brak obsługi magazynu projektów z opcją -p | nie zgłoszono | [PR #43381](https://github.com/qgis/QGIS/pull/43381) | [PR #43464](https://github.com/qgis/QGIS/pull/43464) |
| QGIS Server GetPrint: HIGHLIGHT_GEOM nie jest drukowany, jeśli warstwy mapy skonfigurowano tak, aby korzystały z motywu mapy | [#34178](https://github.com/qgis/QGIS/issues/34178) | [PR #43391](https://github.com/qgis/QGIS/pull/43391) | Ryzykowne |
| Liczba obiektów jest nieprawidłowa podczas dodawania obiektów z tabeli zawierającej obiekty o różnych typach geometrii | [#43199](https://github.com/qgis/QGIS/issues/43199) | U mnie działa |  |
| Nie wszystkie typy geometrii są wykrywane w tabeli PostGIS o typie przestrzennym Geometry | [#43186](https://github.com/qgis/QGIS/issues/43186) | [PR #43419](https://github.com/qgis/QGIS/pull/43419) | Ryzykowne |
| Ikona nie jest aktualizowana podczas zapisywania warstwy tymczasowej | nie zgłoszono | [PR #43431](https://github.com/qgis/QGIS/pull/43431) | [PR #43463](https://github.com/qgis/QGIS/pull/43463) |
| Napraw listę protokołów w niestandardowej konfiguracji ssh | nie zgłoszono | [PR #43432](https://github.com/qgis/QGIS/pull/43432) | Niewskazane |
| Awaria przy zamykaniu QGIS, gdy pozostawiono otwartą tabelę ze złączeniami i ustawieniem „Pokaż widoczne” | [#43287](https://github.com/qgis/QGIS/issues/43287) | [PR #43434](https://github.com/qgis/QGIS/pull/43434) | Niewskazane |
| Opcja \"pokaż etykietę\" jest wyłączona w projektancie widżetów, ale etykieta nadal wyświetla się w formularzu atrybutów, jeśli używasz zakładek w projektancie „Przeciągnij i upuść”, a widżet pola został umieszczony w dowolnej zakładce | [#43103](https://github.com/qgis/QGIS/issues/43103) | [PR #43435](https://github.com/qgis/QGIS/pull/43435) | Do zrobienia |
| Przeglądarka dodaje do projektów warstwy ze spacją na początku nazwy | [#43129](https://github.com/qgis/QGIS/issues/43129) | [PR #43436](https://github.com/qgis/QGIS/pull/43436) | Niewskazane |
| Błąd saveStyleToDatabase() podczas zapisywania więcej niż jednej warstwy do GPKG | [#42988](https://github.com/qgis/QGIS/issues/42988) | U mnie działa |  |
| Parametry widżetów relacji nie są zachowywane w projektancie D&D | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43468](https://github.com/qgis/QGIS/pull/43468) | Niewskazane |
| Renderowanie oparte na regułach czasami nie pokazuje wszystkich wyników | [#43181](https://github.com/qgis/QGIS/issues/43181) | [PR #43502](https://github.com/qgis/QGIS/pull/43502) | Ryzykowne |
| Naprawa niezgłoszonego błędu braku statystyk kanału rastra w panelu informacji | nie zgłoszono | [PR #43507](https://github.com/qgis/QGIS/pull/43507) |  |
| Kalkulator rastrów nie tworzy ani nie zapisuje statystyk dla rastrów wynikowych | [#42835](https://github.com/qgis/QGIS/issues/42835) | [PR #43512](https://github.com/qgis/QGIS/pull/43512) | Nie jest priorytetem |
| Relacja wartości w formularzu atrybutów nie uwzględnia domyślnej wartości kolumny | [#41951](https://github.com/qgis/QGIS/issues/41951) | U mnie działa |  |
| Tabela atrybutów w widoku formularza może wyświetlać \"widmowe\" atrybuty | [#43477](https://github.com/qgis/QGIS/issues/43477) | [PR #43533](https://github.com/qgis/QGIS/pull/43533) | Nie jest priorytetem |
| Problem z klauzulą wartości domyślnej dla identity w PG | <https://lists.osgeo.org/pipermail/qgis-user/2021-June/048983.html> | [PR #43529](https://github.com/qgis/QGIS/pull/43529) | Niewskazane |
| Błąd w Pyqgis 3.18.3 podczas dodawania warstwy WMS | [#43580](https://github.com/qgis/QGIS/issues/43580) | [PR #43581](https://github.com/qgis/QGIS/pull/43581) | Do zrobienia |
| \"Użyj ponownie ostatnio wprowadzonych wartości atrybutów\" spowalnia tworzenie nowych obiektów na dużej warstwie wektorowej | [#42909](https://github.com/qgis/QGIS/issues/42909) | [PR #43584](https://github.com/qgis/QGIS/pull/43584) | Do zrobienia |
| Usunięcie \"wszystkich pozostałych wartości\" powoduje błędne działanie symbolizacji skategoryzowanej według daty | [#43651](https://github.com/qgis/QGIS/issues/43651) | [GDAL PR 3978](https://github.com/OSGeo/gdal/pull/3978) |  |
| Napraw budowanie dokumentacji z testami doctest | <https://github.com/qgis/QGIS-Documentation/pull/6747> | <https://github.com/qgis/QGIS-Documentation/pull/6747> | Nie dotyczy |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Parametr VERSION jest teraz obowiązkowy w WMS 1.3.0 dla żądań getmap | nie zgłoszono | [PR #43459](https://github.com/qgis/QGIS/pull/43459) | [PR #43467](https://github.com/qgis/QGIS/pull/43467) |
| GetCapabilities w WMTS i kolejność osi | [#34826](https://github.com/qgis/QGIS/issues/34826) | [PR #43280](https://github.com/qgis/QGIS/pull/43280) | [PR #43772](https://github.com/qgis/QGIS/pull/43772) |
| Użyj najniższej wersji podczas negocjacji WMS | [#41051](https://github.com/qgis/QGIS/issues/41051) | [PR #41376](https://github.com/qgis/QGIS/pull/41376) | Ryzykowne |
| QGIS w pewnych okolicznościach ulega awarii podczas dodawania rekordu do tabeli warstwy w pamięci (\"tymczasowej\") | [#42578](https://github.com/qgis/QGIS/issues/42578) | U mnie działa |  |
| QGIS nie sygnalizuje niepowodzenia, gdy nie można utworzyć warstwy pomocniczej | nie zgłoszono | [PR #43543](https://github.com/qgis/QGIS/pull/43543) | [PR #43773](https://github.com/qgis/QGIS/pull/43773) |
| Nie można zapisać pamięci zewnętrznej | [#26365](https://github.com/qgis/QGIS/issues/26365) | [PR #43560](https://github.com/qgis/QGIS/pull/43560) | Ryzykowne |
| Żądanie WMS GetFeatureInfo dla warstwy z włączoną obsługą czasu nie przekazuje parametru TIME | [#42141](https://github.com/qgis/QGIS/issues/42141) | [PR #43599](https://github.com/qgis/QGIS/pull/43599) | [PR #43774](https://github.com/qgis/QGIS/pull/43774) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Paul Blottiere](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Parametry widżetów relacji nie są zachowywane w projektancie D&D | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43479](https://github.com/qgis/QGIS/pull/43479) | nie dotyczy |
| Użycie pola tekstowego tylko do odczytu zamiast pola kombi w odwołaniu do relacji uniemożliwia dodanie elementu potomnego z poziomu elementu nadrzędnego | [#42813](https://github.com/qgis/QGIS/issues/42813) | [PR #43509](https://github.com/qgis/QGIS/pull/43509) | zbyt ryzykowne / nie warto |
| brak możliwości otwarcia formularza w filtrze lokalizatora wyszukującym obiekty we wszystkich warstwach (filtr aktywnej warstwy ma taką możliwość) + wyświetlanie formularza zamiast błędu dla warstw bez geometrii | nie zgłoszono | [PR #43462](https://github.com/qgis/QGIS/pull/43462) | ? |
| Nie można dodać relacji polimorficznych | [#41959](https://github.com/qgis/QGIS/issues/41959) | [PR #43488](https://github.com/qgis/QGIS/pull/43488) | nie dotyczy |
| Wyrażenie filtrujące z widżetu odwołania do relacji w formularzu atrybutów nie działa prawidłowo | [#42803](https://github.com/qgis/QGIS/issues/42803) | [PR #43523](https://github.com/qgis/QGIS/pull/43523) | tak |
| naprawa błędu: element układu Obraz nie obsługuje prawidłowo nieistniejącej ścieżki pliku podanej za pomocą wyrażenia | [#42280](https://github.com/qgis/QGIS/issues/42280) | [Propozycja zmian #43119](https://github.com/qgis/QGIS/pull/43119) |  |
| błąd relacji: znika przycisk powiększania do obiektu potomnego | [#34477](https://github.com/qgis/QGIS/issues/34477) | U mnie działa |  |
| Widżety relacji wartości i odwołania do relacji: wpisy są sortowane, mimo że opcja \"Sortuj według wartości\" NIE jest zaznaczona | [#26468](https://github.com/qgis/QGIS/issues/26468) | na razie nie mam pewności, jak to naprawić |  |
| Błędy podczas dodawania obiektu z relacją polimorficzną | [#41962](https://github.com/qgis/QGIS/issues/41962) | naprawiono |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Metody QgsProjectionSelectionWidget::selectCrs() nie można nadpisać w Pythonie | [#43019](https://github.com/qgis/QGIS/issues/43019) | U mnie działa. |  |
| Błąd? w FindPyQt5.py | [#41913](https://github.com/qgis/QGIS/issues/41913) | [#41913](https://github.com/qgis/QGIS/issues/41913) | nie dotyczy |
| Brak ikony wtyczki podstawowej „Kontrola geometrii” | [#42708](https://github.com/qgis/QGIS/issues/42708) | [PR #43536](https://github.com/qgis/QGIS/pull/43536) | [PR #43549](https://github.com/qgis/QGIS/pull/43549) |
| Proszę usunąć niedziałającą grupę OWS z przeglądarki QGIS | [#24841](https://github.com/qgis/QGIS/issues/24841) | [PR #43559](https://github.com/qgis/QGIS/pull/43559) | Niewskazane |
| Kompilacja z zewnętrzną biblioteką qwtpolar kończy się niepowodzeniem | [#41910](https://github.com/qgis/QGIS/issues/41910) | [PR #43551](https://github.com/qgis/QGIS/pull/43551) | [PR #43583](https://github.com/qgis/QGIS/pull/43583) |
| Narzędzie „Sprawdź geometrie” nie zapisuje zmian domyślnego działania | [#42489](https://github.com/qgis/QGIS/issues/42489) | [PR #43550](https://github.com/qgis/QGIS/pull/43550) | [PR #43568](https://github.com/qgis/QGIS/pull/43568) |
| Nieprawidłowe położenie błędu w danych wyjściowych przy użyciu narzędzia „Sprawdź poprawność” dla danych z określonym typem błędu 3D | [#43582](https://github.com/qgis/QGIS/issues/43582) | [PR #43588](https://github.com/qgis/QGIS/pull/43588) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Tabele PostgreSQL z polami intarray jako kluczem głównym powodują problemy w skryptach Pythona | [#42778](https://github.com/qgis/QGIS/issues/42778) | [PR #43493](https://github.com/qgis/QGIS/pull/43493) | [PR #43510](https://github.com/qgis/QGIS/pull/43510) |
| Nie można utworzyć instancji QgsFeatureFilterModel za pomocą PyQGIS | [#42488](https://github.com/qgis/QGIS/issues/42488) | [PR #43494](https://github.com/qgis/QGIS/pull/43494) | [PR #43516](https://github.com/qgis/QGIS/pull/43516) |
| Awaria QGIS podczas wczytywania pliku ui | [#42379](https://github.com/qgis/QGIS/issues/42379) | W trakcie prac |  |
| Pole QvariantList, brak zawartości w tabeli atrybutów, gdy lista zawiera pojedynczą wartość | [#33108](https://github.com/qgis/QGIS/issues/33108) | [PR #43508](https://github.com/qgis/QGIS/pull/43508) | [PR #43530](https://github.com/qgis/QGIS/pull/43530) |
| Kopiowanie układu współrzędnych do schowka podczas kopiowania zaznaczonych obiektów | [#40117](https://github.com/qgis/QGIS/issues/40117) | [PR #43527](https://github.com/qgis/QGIS/pull/43527) | [PR #43532](https://github.com/qgis/QGIS/pull/43532) |
| Otwarte, działające zadanie (połączenia) uniemożliwia zamknięcie QGIS | [#40001](https://github.com/qgis/QGIS/issues/40001) | [PR #43587](https://github.com/qgis/QGIS/pull/43587) |  |
| Menedżer wtyczek nie działa z serwerem proxy | [#43284](https://github.com/qgis/QGIS/issues/43284) | Oczekiwanie na odpowiedź |  |
| Formularz nie inicjalizuje \$geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #43617](https://github.com/qgis/QGIS/pull/43617) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Nie można zapisać haseł w pęku kluczy w systemie macOS w QGIS 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | informacja zwrotna |  |
| Błędny profil powoduje uruchomienie dwóch instancji | [#29379](https://github.com/qgis/QGIS/issues/29379) | problem już nie występuje |  |
| Błąd inicjalizacji wtyczki GRASS w systemie macOS | [#41782](https://github.com/qgis/QGIS/issues/41782) | U mnie działa. |  |
| Menedżer źródeł danych nieprawidłowo identyfikuje zasięg rastra PostGIS w systemie macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | analiza problemu |  |
| Awaria podczas przybliżania chmur punktów w przeglądarce 3D \[Mac\] | [#41903](https://github.com/qgis/QGIS/issues/41903) | [Propozycja zmian #43743](https://github.com/qgis/QGIS/pull/43743) | nie dotyczy |
| Awaria po zaznaczeniu opcji \"Pokaż prostokąty ograniczające\" w ustawieniach widoku 3D | [#40766](https://github.com/qgis/QGIS/issues/40766) | [Propozycja zmian #43755](https://github.com/qgis/QGIS/pull/43755) | backport_bot |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL (jeśli błąd zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono błąd, przez który skanowanie zdalnych lokalizacji w panelu przeglądarki mogło powodować zawieszanie się QGIS | wiele PR-ów |  |  |
| \[3d\] Naprawiono renderowanie krzywych za pomocą prostego modułu renderującego linie | nie zgłoszono | [Zatwierdzenie 700390a](https://github.com/qgis/QGIS/commit/700390abff6928636de010c49746a10129c215eb) |  |
| Naprawiono podgląd warstwy dostępny przez panel przeglądarki | [#43303](https://github.com/qgis/QGIS/issues/43303) | [Zatwierdzenie 7bf85a0](https://github.com/qgis/QGIS/commit/7bf85a0cccc105208a0a9563396ad8ca10a38810) |  |
| \[wyrażenia\] Naprawiono obliczanie round(\...), gdy wartość wejściowa jest ciągiem znaków zawierającym liczbę dziesiętną | [#36467](https://github.com/qgis/QGIS/issues/36467) | [Zatwierdzenie 42c2061](https://github.com/qgis/QGIS/commit/42c2061c5418bbcfa2fde8aac35486ac7fcb26b1) |  |
| Naprawiono utratę ustawień maskowania etykiet dla warstw ze znakami \",\" lub \";\" w tekście | [#37473](https://github.com/qgis/QGIS/issues/37473) | [Zmiana 3d4e2f4](https://github.com/qgis/QGIS/commit/3d4e2f460f5ca04a469a2549c69b96dea889b174) |  |
| Naprawiono błąd, przez który osierocone maskowanie symboli mogło wymuszać rasteryzację map | nie zgłoszono | [Zmiana ffc500d](https://github.com/qgis/QGIS/commit/ffc500d79de02d9f83d36a8fa40b4436079be04d) |  |
| Naprawiono zaznaczanie obiektów korzystających ze zmiennych w regułach filtrowania | [#42006](https://github.com/qgis/QGIS/issues/42006) | [Zmiana d41c234](https://github.com/qgis/QGIS/commit/d41c2342676098e9c9991305711b9eea748bb858) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| \[etykietowanie\] Ustawiono domyślną opcję \"od granic symbolu\" dla kartograficznego rozmieszczania etykiet punktów | [#25866](https://github.com/qgis/QGIS/issues/25866) | [Zmiana 4ad5d36](https://github.com/qgis/QGIS/commit/4ad5d36d93df8eaf0105aed2c9918197f5bf67ef) |  |
| Naprawiono błąd konstruktora QgsLineString w PyQGIS, który przyjmował tylko listy QgsPoint, a nie listy QgsPointXY, wbrew informacjom w dokumentacji | [#43200](https://github.com/qgis/QGIS/issues/43200) | [Zmiana 2b6c3c1](https://github.com/qgis/QGIS/commit/2b6c3c1db2cc3c8214a6c019c2c044b8bae712f2) |  |
| Napraw awarię podczas zmiany poziomów symboli w panelu stylu | [#42671](https://github.com/qgis/QGIS/issues/42671) | [Zmiana f3f4c17](https://github.com/qgis/QGIS/commit/f3f4c17c5fa1d71670d505a2938da2345c683909) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| Umożliw czyszczenie ustawień przycisków nadpisywania opartego na danych wskazujących nieistniejące pola | nie zgłoszono | [Zmiana ee03ad5](https://github.com/qgis/QGIS/commit/ee03ad5991094ec975118c986075d0e830dec469) |  |
| \[przetwarzanie\] Wpis w języku Python w oknie dialogowym historii powinien być linią kodu processing.run, a nie processing.execAlgorithmDialog | nie zgłoszono | [Zmiana 61ac64c](https://github.com/qgis/QGIS/commit/61ac64c5a146adc72d38eaf5ab3fe35a6f51be20) |  |
| Nie próbuj renderować symboli znaczników czcionkowych przy ogromnych rozmiarach czcionki, aby uniknąć awarii | [#42270](https://github.com/qgis/QGIS/issues/42270) | [Zmiana 12d1078](https://github.com/qgis/QGIS/commit/12d1078a8bc11caef7002629e6315cf50522e732) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| Naprawiono brak dostępności Qgis::MessageLevel::None w PyQGIS | [#42996](https://github.com/qgis/QGIS/issues/42996) | [Zmiana 02266ef](https://github.com/qgis/QGIS/commit/02266ef8e66ef6613d27e7818e0e7adf0d5a3271) |  |
| Naprawiono błędne uwzględnianie zasięgów wyłączonych warstw symbolu w zasięgu symbolu znacznika | nie zgłoszono | [Zmiana ca54e8f](https://github.com/qgis/QGIS/commit/ca54e8f8520453954e06e4d91adbd375287ddadd) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| Naprawiono zawieszanie się podczas renderowania złączonych warstw | [#38551](https://github.com/qgis/QGIS/issues/38551) | [Zmiana ca00377](https://github.com/qgis/QGIS/commit/ca00377027dc7ae6066d8ca5fc3da35ad46dd7c2) | [Zmiana cdbf722](https://github.com/qgis/QGIS/commit/cdbf7224f716a7272e89239895ae254d2ee31bcd) |
| \[czas\] Naprawiono nieprawidłowe działanie animacji przy niecałkowitej wartości interwału (np. 1.5 godziny) | nie zgłoszono | [Zmiana 81ec79c](https://github.com/qgis/QGIS/commit/81ec79c0e5d31f0e56413fdb01af320fbc00c564) |  |
| Naprawiono możliwość wyboru atrybutu dla nazwy warstwy DXF | [#42575](https://github.com/qgis/QGIS/issues/42575) | [Zmiana 66c6ef9](https://github.com/qgis/QGIS/commit/66c6ef96bcd4bcce4fa06cfc4ea62c87ac2898c9) |  |
| Naprawiono drobną usterkę widżetu etykietowania opartego na regułach, która pozwalała odznaczyć OBA przyciski opcji: filtr i else | nie zgłoszono | [Zmiana 1fcb9752](https://github.com/qgis/QGIS/commit/1fcb97522c34d319c18bab13e4ccc64d6161bbef) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| Naprawiono błąd uniemożliwiający zmianę reguły \"else\" etykietowania opartego na regułach z powrotem na zwykłą regułę | nie zgłoszono | [Zmiana de92ca0](https://github.com/qgis/QGIS/commit/de92ca034714452e8de139584518277092ea6c3c) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| Naprawiono błąd, przez który właściwości zdefiniowane przez dane i powiązane z polem mogły mieć nieprawidłowe wartości, gdy powiązane pole miało wartość NULL | nie zgłoszono | [Zmiana 4e25c6b](https://github.com/qgis/QGIS/commit/4e25c6bcf413c8d93a09839696dbc93ae0e55f64) | [Zmiana 2a3bcc3](https://github.com/qgis/QGIS/commit/2a3bcc365d901c3d69270fd9c4a9a2165c2cbd31) |
| Naprawiono błędną transformację współrzędnych podczas eksportowania obiektów do DXF | [#43449](https://github.com/qgis/QGIS/issues/43449) | [Zmiana 65c02e0](https://github.com/qgis/QGIS/commit/65c02e024a767ccc57283ec29a9c1b6d6ef8003f) | [Zmiana 044f6a1](https://github.com/qgis/QGIS/commit/044f6a1ec2d96314805ee9ab9be73d8d25e38597) |
| \[przetwarzanie\] Nie wyświetlaj wyników algorytmów potomnych modelu jako opcji do wyboru dla parametrów wejściowych przyjmujących wiele warstw podczas uruchamiania modelu | [#41210](https://github.com/qgis/QGIS/issues/41210) | [Zatwierdzenie f4477b2](https://github.com/qgis/QGIS/commit/f4477b2cc4f29553ceb8c3d2d82139bc955ffd0c) |  |
| Rozwiń dokumentację QgsPoint/QgsPointXY, aby wyjaśnić, kiedy należy używać każdej z tych klas | [#43598](https://github.com/qgis/QGIS/issues/43598) | [Zmiana ae83444](https://github.com/qgis/QGIS/commit/ae83444c9f0c5ce8056ac7b282d6fb1dedc43ad4) |  |
| Naprawiono awarię występującą przy anulowaniu działania narzędzia „Połącz w sumę” | [#43553](https://github.com/qgis/QGIS/issues/43553) | [Zmiana b1f50bb](https://github.com/qgis/QGIS/commit/b1f50bbc2cefe593918b73af7d2b92ffac9b764d) | [Zmiana 1f25ba5](https://github.com/qgis/QGIS/commit/1f25ba5dbc58bc2f2efd1d930a6104110abe1569) |
| Naprawiono nieprawidłowe kopiowanie ustawienia \"wymuś renderowanie warstwy jako rastra\" | [#43535](https://github.com/qgis/QGIS/issues/43535) | [Zmiana 1313786](https://github.com/qgis/QGIS/commit/131378650ff47f35588eed04162a7e2f2c728abf) | [Zmiana dcd016b](https://github.com/qgis/QGIS/commit/dcd016bace01506aa283aa7e6760ebe13bfa0d73) |
| Naprawiono znaczny spadek wydajności tabeli atrybutów | nie zgłoszono | [Zmiana 5fdb88b](https://github.com/qgis/QGIS/commit/5fdb88bae3e40316a489d71594f17548f7a55f00) | [Zmiana 4970c3a](https://github.com/qgis/QGIS/commit/4970c3a9dbc66d1b2d155e3cdd07df200ee1c14a) |
| Naprawiono problem z wydajnością podczas korzystania z tabeli atrybutów z włączonym filtrem \"edytowane lub nowe obiekty\" | nie zgłoszono | [Zmiana af021f1](https://github.com/qgis/QGIS/commit/af021f10fb73d4850a0486527775e7fdc101ef47) |  |
| Poprawiono nieprawidłowy komunikat o błędzie podczas tworzenia wyrażenia dla elementu tekstowego układu | [#42884](https://github.com/qgis/QGIS/issues/42884) | [Zmiana db74013](https://github.com/qgis/QGIS/commit/db74013c7fc5966436fc41b3d912e93367bbec23) |  |
| Doprecyzowano etykiety w kontrolerze czasowym | nie zgłoszono | [Zatwierdzenie ed346d8](https://github.com/qgis/QGIS/commit/ed346d88fd3ebdf16839fa5b750dc92731cecfb6) |  |
| Poprawne odrysowywanie widoku mapy podczas stosowania zmian we właściwościach projektu | nie zgłoszono | [Zatwierdzenie 41f9842](https://github.com/qgis/QGIS/commit/41f98420e028c251cd0619242b5c1e8d01f5d41e) | [Zatwierdzenie 607b44b](https://github.com/qgis/QGIS/commit/607b44b1e0175a97c103eb7c04f2450c1ff924d3) |
| Zapewniono poprawne działanie interaktywnych narzędzi etykietowania z właściwościami zdefiniowanymi na podstawie danych, które nie są powiązane z polami | nie zgłoszono | [Zmiana c6bd366](https://github.com/qgis/QGIS/commit/c6bd366112f92e836dd071dd395f8b3dbf982d50) |  |
| Naprawiono awarię podczas etykietowania, gdy etykieta ma współrzędne x/y zdefiniowane na podstawie danych, a podczas transformacji tych współrzędnych występuje błąd odwzorowania | nie zgłoszono | [Zmiana 8943ac7](https://github.com/qgis/QGIS/commit/8943ac76d598f96c59d59a2ed530a972f07f89a1) | [Zmiana 2fe68cc](https://github.com/qgis/QGIS/commit/2fe68cc2f9c776f12fb94886d9c5d660a7d2a99f) |
| \[czas\] Naprawiono generowanie filtrów dla czasowych warstw wektorowych | [#38468](https://github.com/qgis/QGIS/issues/38468) | [Zmiana 544708f](https://github.com/qgis/QGIS/commit/544708f4aade5c4451463e045fd23c168552ab40) |  |
| Naprawiono formatowanie bloków wyjątków w dokumentacji PyQGIS | nie zgłoszono | [Zmiana 8359281](https://github.com/qgis/QGIS/commit/835928101213484c23f46e5c91b8329102478534) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| Naprawiono nieprawidłową obsługę transformacji współrzędnych w statystykach strefowych | [#26858](https://github.com/qgis/QGIS/issues/26858) | [Zatwierdzenie e70cf8d](https://github.com/qgis/QGIS/commit/e70cf8da2747c13e02866bc940ce4dbb3af41815) | [Zatwierdzenie c82678d](https://github.com/qgis/QGIS/commit/c82678dd6136de79cd76206c9ca25b1f9e34abd2) |
| Nie zakładaj, że dostępna jest biblioteka owslib \>= 0.20 | [#38074](https://github.com/qgis/QGIS/issues/38074) | [Zatwierdzenie 3cf9083](https://github.com/qgis/QGIS/commit/3cf9083743de2a72893d2efeddcfb29f3ea7130f) | [Zatwierdzenie eb1a55a](https://github.com/qgis/QGIS/commit/eb1a55a146d1dddb7ddf52da9c961e4c5a8cce96) |
| Naprawiono awarię narzędzia sprawdzania geometrii występującą po wykryciu pustych geometrii | [#38983](https://github.com/qgis/QGIS/issues/38983) | [Zatwierdzenie 73a4948](https://github.com/qgis/QGIS/commit/73a49489c857ec492f62bb8ef0ec2494d93d368a) | [Zatwierdzenie 6938593](https://github.com/qgis/QGIS/commit/69385937d842cfa88ff65663591049ca210403b8) |
| \[czasowy\] Naprawiono nieprawidłowy czas trwania ostatniej klatki w trybie animacji | [#40777](https://github.com/qgis/QGIS/issues/40777) | [Zatwierdzenie f76747b](https://github.com/qgis/QGIS/commit/f76747b8b1ffd93844767ad9b66e3601b96a98a2) |  |
| Ustawiono domyślny zakres czasu na ostatnie 24 godziny, z krokiem 1 godziny, zamiast mylącego zakresu o \"zerowej długości\" | [#40868](https://github.com/qgis/QGIS/issues/40868) | [Zmiana 5f5a3a7](https://github.com/qgis/QGIS/commit/5f5a3a7e46fac5a4939d90f2eaf57a8b61008789) |  |
| Naprawiono resetowanie pól czasowych, jeśli wcześniej nie miały ustawionej wartości | [#43643](https://github.com/qgis/QGIS/issues/43643) | [Zmiana 9de5d25](https://github.com/qgis/QGIS/commit/9de5d2500bd358c1214b17434424d1c301444b03) | [Propozycja zmian #43235](https://github.com/qgis/QGIS/pull/43235) |
| \[przetwarzanie\] Naprawiono uruchamianie modeli przez przeglądarkę/przeciąganie i upuszczanie | [#43698](https://github.com/qgis/QGIS/issues/43698) | [Zmiana cbe2678](https://github.com/qgis/QGIS/commit/cbe2678e34767f01dd3d2578261c4e55e40a00ba) | [Zmiana 9e0cdcb](https://github.com/qgis/QGIS/commit/9e0cdcba48de04a3fb3a6aa81276e68a0447a6fd) |
| Naprawiono QgsDistanceArea.bearing() | nie zgłoszono | [Zmiana 0b499d3](https://github.com/qgis/QGIS/commit/0b499d3a0058dbb234ce54f6329015818a9ccde7) |  |
| Nie ograniczaj dodawania wybranych układów współrzędnych do listy ostatnio używanych układów tylko do kilku wybranych okien dialogowych | nie zgłoszono | [Zmiana 870945c](https://github.com/qgis/QGIS/commit/870945c476c1a429eb410af2a793644a7b1db85f) |  |
| \[przetwarzanie\] Napraw obsługę wartości parametrów definiowanych na podstawie danych podczas edycji obiektów w miejscu | [#43758](https://github.com/qgis/QGIS/issues/43758) | [Zmiana 3ae9625](https://github.com/qgis/QGIS/commit/3ae96253de7efc5e8921e776ae91de4b9281d90c) |  |
| \[układy\] Napraw nieuwzględnianie szerokości obrysu w prostokątach ograniczających kształty po wczytaniu z XML | [#43748](https://github.com/qgis/QGIS/issues/43748) | [Zmiana fad1800](https://github.com/qgis/QGIS/commit/fad18003b3560e6daa1c47080f5b2fe10ddef9e6) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
