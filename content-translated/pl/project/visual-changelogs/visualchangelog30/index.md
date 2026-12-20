---
HasBanner: false
draft: false
releaseDate: '2018-02-23'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.0
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.0{#changelog30 }
![obraz1](images/projects/8c7c6c5ded71fa7284d9e31144e2c0cdb02059ee.png)

Data wydania: 2018-02-23

Najwspanialsze wydanie QGIS w historii! QGIS 3.0 to gruntowna przebudowa i uporządkowanie naszego ukochanego otwartego oprogramowania GIS. QGIS 3.0 przynosi ogromną listę zmian — najważniejsze z nich postaramy się tutaj omówić. Jak zawsze przypominamy, że QGIS jest projektem otwartego oprogramowania. Jeśli możesz, rozważ wsparcie naszej pracy poprzez [darowizny](http://www.qgis.org/en/site/getinvolved/donations.html?highlight=donate), [sponsoring](http://www.qgis.org/en/site/getinvolved/governance/sponsorship/sponsorship.html) lub udział w pracach nad dokumentacją kodu, stroną internetową i tym podobnymi.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek w ramach wolontariatu (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Wam do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na [qgis.org](https://qgis.org) i pomóż nam!

QGIS jest wspierany przez darczyńców i sponsorów. Aktualną listę darczyńców, którzy wsparli projekt większymi i mniejszymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, szczegóły znajdziesz na [naszej stronie poświęconej sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsorowanie QGIS pomaga nam finansować odbywające się co pół roku spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Sponsorzy QGIS w wersji 3.0
{{<fund type="changelog" relativeImgPath=true >}}
### Funkcja: Usunięcie wtyczki konwertera dxf2shp
Ta funkcja jest dostępna w OGR i nie potrzeba już osobnej wtyczki QGIS do wykonywania tego zadania
### Funkcja: Usunięcie nieutrzymywanej wtyczki rastrowej Oracle
### Funkcja: Usunięcie dostawcy TauDEM z rdzenia modułu Przetwarzanie
TauDEM to dość specyficzny zestaw narzędzi, który wymaga instalacji dodatkowych narzędzi. Dlatego zdecydowaliśmy się przekształcić go w osobnego dostawcę, zmniejszając rozmiar kodu źródłowego rdzenia i nakład pracy związany z jego utrzymaniem.
### Funkcja: Więcej pomocy i możliwość konfiguracji lokalizacji plików pomocy QGIS
Dodano więcej przycisków pomocy dla algorytmów i okien dialogowych, które teraz prowadzą do dokumentacji QGIS online.

Konfiguracja umożliwia dostęp do pomocy kontekstowej przechowywanej online, w sieci organizacji lub na komputerze lokalnym. Można również łączyć różne źródła pomocy.

![obraz112](images/entries/7c17e43c0c6738c9588f3bef149ca7f3d8a13948.png.400x300_q85_crop.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Migracja widżetów „Zdjęcie”, „Widok strony internetowej” i „Nazwa pliku” do widżetu „Załącznik”
![obraz113](images/entries/d2e949a9804de76d196af6e58996165d01350fec.jpeg.400x300_q85_crop.webp)
### Funkcja: Usunięcie dostawców otb i lidartools z modułu przetwarzania
Nowe podejście będzie polegać na rozwijaniu dostawców w postaci wtyczek, które będą mogły nadążać za cyklem życia zewnętrznego oprogramowania.
## Interfejs użytkownika
### Funkcja: Włączenie obsługi zakładek w pływających panelach
W kompilacjach z qt \> 5.6 można upuścić kilka pływających paneli w tym samym pływającym oknie, gdzie pojawią się jako zakładki <https://woboq.com/blog/qdockwidget-changes-in-56.html>

![obraz66](images/entries/02137f3073c3f8a32bc505bd4916a8df751db79f.gif)
### Funkcja: Dodanie obsługi zmiany powiększenia rolką myszy o wysokiej rozdzielczości
Niektóre myszy / urządzenia wskazujące (zwłaszcza na komputerach Mac) mają wyższą rozdzielczość. Wysyłają zdarzenia rolki myszy z dużą częstotliwością, ale z mniejszymi wartościami przyrostu. Zmiana powiększenia za pomocą takich urządzeń nie nadawała się do szybkiego przybliżania i oddalania. Naprawiono to w wersji 3.0.

Tę funkcję opracował Matthias Kuhn
### Funkcja: Dodanie paska wyszukiwania do okna dialogowego konfiguracji skrótów
Umożliwia wyszukiwanie według nazwy akcji i skrótu

![obraz67](images/entries/5f9439417546fff26fe410b5a860a7680b07c53e.png.400x300_q85_crop.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Pasek lokalizatora
Pasek lokalizatora to szybkie, zawsze gotowe do użycia, uniwersalne narzędzie wyszukiwania z możliwością rozszerzania za pomocą wtyczek, umieszczone w lewym dolnym narożniku okna QGIS.

Obecnie umożliwia wyszukiwanie algorytmów, akcji i nazw warstw, a także zaznaczanie obiektu na aktualnie aktywnej warstwie przez wpisanie wartości atrybutu.

Można go \'łatwo\' rozszerzać, więc każdy może utworzyć QgsLocatorFilter dla usługi geokodowania w swoim kraju lub innego narzędzia do wyszukiwania w internecie lub bazie danych.

![obraz68](images/entries/c5eba5f5e5a6745d1a81df88eb55f01a68fcc1ad.gif)

Tę funkcję opracował Nyall Dawson
### Funkcja: Więcej możliwości edycji bezpośredniej bez blokowania interfejsu
- skalowanie w jednostkach mapy
- edytory ramp kolorów ColorBrewer i losowych ramp z ograniczeniami
- edycja kolorów na liście kolorów bezpośrednio w panelu stylu
- bezpośrednia edycja kolorów i symboli w kompozytorze wydruków

teraz wyświetlane bezpośrednio w panelu stylu
### Funkcja: Dodanie opcji wyświetlania schematów kolorów użytkownika w menu
Użytkownicy mogą teraz określić, czy utworzony przez nich schemat kolorów ma się pojawiać w menu rozwijanych przycisków wyboru koloru.

Opcja jest dostępna w oknie dialogowym próbnika kolorów, na zakładce list. Wystarczy dodać nowy schemat kolorów, a następnie w menu schematu zaznaczyć nową opcję \"pokaż w przyciskach\".

Przydaje się to, jeśli masz zestawy często używanych palet i chcesz mieć do nich natychmiastowy dostęp przez menu kolorów.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Ustawianie koloru ozdobnika strzałki północy w widoku mapy
Dodano możliwość ustawiania koloru dla wszystkich ozdobników strzałki północy w widoku mapy.

![obraz69](images/entries/6a3fa6fb065a02defaa42440f301847e8fbbeb75.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Ulepszony zapis widoku mapy jako obrazu
Funkcja zapisu widoku mapy jako obrazu została rozbudowana i umożliwia teraz użytkownikom dostosowywanie skali, rozdzielczości i zasięgu na bieżąco. Zasięg można ograniczyć do określonego stosunku wysokości do szerokości. Dodano również funkcję zapisu jako PDF, która pozwala szybko wyeksportować widok mapy do pliku PDF niezależnego od rozdzielczości.

![obraz70](images/entries/a2adf1e9930f23fa739e68a6e2c55e1b553867b9.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann (częściowe finansowanie)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Przełączanie widoczności otwartych paneli w oknie głównym
Dostępne przez: - menu Widok \> Przełącz widoczność paneli - skrót klawiszowy **Ctrl+Tab**

![obraz71](images/entries/68249b50c2813f4b204cb0305587b2850e7cd61e.gif)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Większa spójność interfejsu użytkownika
Prace nad \"ujednoliceniem kontrolek interfejsu użytkownika\", finansowane w ramach programu grantowego QGIS, zostały już zakończone, a zmiany włączono do gałęzi master. W ramach tych prac wykonano następujące zadania:
- Całe API dotyczące **przezroczystości/krycia/alfy** ujednolicono, stosując metody **setOpacity()** i **opacity()**. Metody te przyjmują wartość typu double z zakresu od 0 (przezroczysty) do 1 (nieprzezroczysty), zachowując spójność z API Qt.
- Utworzono **nowy widżet QgsOpacityWidget**, który jest teraz używany wszędzie w interfejsie użytkownika, gdzie ustawia się krycie. Zapewnia to spójne zachowanie i wygląd kontrolek krycia w całym interfejsie.
- Ujednolicono **obrót** w API i interfejsie użytkownika, dzięki czemu jest on teraz zawsze wykonywany zgodnie z ruchem wskazówek zegara. Wszystkie widżety obrotu zaktualizowano tak, aby przyjmowały wartości od -360 do 360.
- Projekty 2.x z etykietowaniem wykorzystującym obrót i obrót definiowany przez dane są automatycznie **aktualizowane** przy otwieraniu w wersji 3.0
- Ujednolicono interfejsy obsługi skali w całym API QGIS. **Wyeliminowano mylące stosowanie na przemian mianowników skali i rzeczywistych wartości skali** — teraz wszystkie operacje wykorzystują mianowniki skali. Ujednolicono zachowanie wszystkich wywołań dotyczących zakresu skal, przyjmując wspólne znaczenie skali minimalnej i maksymalnej (i jednoznacznie opisując je w dokumentacji API)
- Wszystkie kontrolki skali korzystają teraz ze standardowych widżetów skali, aby zapewnić spójność całego interfejsu użytkownika
- Etykietowanie korzysta teraz z tej samej definicji skali minimalnej i maksymalnej co reszta interfejsu użytkownika, a istniejące projekty są automatycznie aktualizowane przy otwieraniu w wersji 3.0.
- Naprawiono większość dotychczas nierozwiązanych błędów związanych z użyciem skali, w tym błędy zakłócające działanie ograniczeń skali opartych na regułach

Podziękowania dla Komitetu Sterującego Projektu QGIS (PSC) i darczyńców projektu za sfinansowanie tych prac i umożliwienie ich realizacji!

Tę funkcję sfinansowali sponsorzy i darczyńcy QGIS

Tę funkcję opracował [Nyall Dawson](https://north-road.com)
### Funkcja: Otwieranie warstw w jednej grupie
Jeśli próbujesz otworzyć wiele warstw podrzędnych, możesz teraz otworzyć je wszystkie w tej samej grupie w legendzie.

![obraz72](images/entries/a64155774fee81370dfb5a786cf7386bffb7a089.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [Kartoza](http://www.kartoza.com)

Tę funkcję opracował [Etienne Trimaille](https://github.com/Gustry)
## Funkcje 3D
### Funkcja: Widok mapy 3D i generowanie terenu
Mamy w QGIS zupełnie nowy, natywny widok mapy 3D! Widok mapy 3D wyświetla mapę 2D (renderowaną z warstw projektu) na powierzchni terenu. Domyślnie teren jest płaską powierzchnią, ale jako źródła danych wysokościowych można użyć warstw rastrowych z numerycznym modelem terenu.

Użyj menu Widok \> Nowy widok mapy 3D, aby dodać widok 3D projektu. Spowoduje to utworzenie nowego dokowalnego widżetu z obszarem mapy 3D. Widok 3D korzysta z tych samych elementów sterujących co widoki mapy 2D do przeglądania mapy za pomocą myszy (przeciąganie mapy, aby ją przesunąć, rolka myszy, aby zmienić powiększenie) lub klawiszy strzałek na klawiaturze. Ponadto dostępne są elementy sterowania kamerą właściwe dla widoków 3D: kamerę można obracać i pochylać na jeden z następujących sposobów:
- przesuwając mysz z wciśniętym środkowym przyciskiem myszy
- przytrzymując Shift i przesuwając mysz z wciśniętym lewym przyciskiem myszy
- przytrzymując Shift i używając klawiszy strzałek w górę/w dół/w lewo/w prawo

![obraz121](images/entries/86e6303419d84812266eada5327e74dbc6d507a4.jpg.400x300_q85_crop.webp)

Tę funkcję sfinansowała organizacja [QGIS.ORG](https://qgis.org/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Moduły renderujące 3D dla warstw mapy
W domyślnej konfiguracji warstwy mapy są renderowane jako obrazy mapy 2D na powierzchni terenu. Można jednak lepiej wykorzystać przestrzeń 3D, konfigurując moduły renderujące 3D dla niektórych warstw mapy. Dzięki modułom renderującym 3D dane można wyświetlać w widokach 3D jako rzeczywiste obiekty 3D - obecnie jest to obsługiwane dla warstw wektorowych (wszystkich typów geometrii - punktów, linii lub poligonów). Umożliwia to znacznie lepszą wizualizację, na przykład:
- poligony przedstawiające obrysy budynków można wyciągać (ewentualnie z wysokością opartą na danych), aby uzyskać wygląd 3D
- punkty wskazujące położenie drzew można renderować za pomocą symboli 3D drzew (prostych kształtów geometrycznych lub istniejących modeli 3D wczytanych z obsługiwanego formatu pliku)

Aby skonfigurować moduły renderujące 3D, użyj zadokowanego panelu stylizacji warstw lub okna dialogowego właściwości warstwy wektorowej - jest tam nowa zakładka do konfiguracji modułów renderujących 3D.

![obraz122](images/entries/311f1b52d068ccca9ef74f9ea1dcba259c7ed674.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała organizacja [QGIS.ORG](https://qgis.org/)

Tę funkcję opracowali [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Wyrażenia
### Funkcja: Nowe zmienne wyrażeń
Dodaje zmienne `@project_crs` i `@project_crs_definition` do pobierania układu współrzędnych bieżącego projektu
### Funkcja: nowa globalna zmienna wyrażeń \@qgis_locale
Zwraca bieżące ustawienia regionalne używane przez QGIS. Domyślnie są to bieżące ustawienia regionalne systemu. Jeśli użytkownik włączył zastępowanie ustawień regionalnych w ustawieniach QGIS, zwrócone zostaną ustawienia regionalne wybrane przez użytkownika.

![obraz63](images/entries/23e0bd2bc2cd560dad2d2a873e7d9ab98c532fb0.png.400x300_q85_crop.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Nowe zmienne wyrażeń dla ustawień mapy
    - map_crs, map_crs_definition: retrieves crs details for map
    - map_units: retrieves units for map (eg 'meters','degrees')
    
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Nowość: Nowe funkcje wyrażeń
**Wyrażenia atlasu**
- **atlas_layerid** i **atlas_layername**: Zwracają ID i nazwę bieżącej warstwy w atlasie.

**Wyrażenia agregujące**
- **array_agg(expression, group_by, filter)**: Zwraca tablicę zagregowanych wartości z pola lub wyrażenia.

**Wyrażenia tablicowe**

Nowa grupa zawierająca funkcje wyrażeń do tworzenia i modyfikowania tablic (znanych również jako struktury danych typu lista). Kolejność wartości w tablicy ma znaczenie, w przeciwieństwie do struktury danych \'map\', w której kolejność par klucz-wartość jest nieistotna, a wartości są identyfikowane przez ich klucze.
- **array(value1, value2, ...)** : Zwraca tablicę zawierającą wszystkie wartości przekazane jako parametr.
- **array_append(array, value)**: Zwraca tablicę z podaną wartością dodaną na końcu.
- **array_cat(array1, array2, ...)**: Zwraca tablicę powstałą z połączenia wszystkich podanych tablic.
- **array_contains(array, value)**: Zwraca true, jeśli tablica zawiera podaną wartość.
- **array_distinct(array)**: Zwraca tablicę zawierającą różne wartości z podanej tablicy.
- **array_find(array, value)**: Zwraca indeks wartości w tablicy (0 dla pierwszej wartości). Zwraca -1, jeśli nie znaleziono wartości.
- **array_first(array)**: Zwraca pierwszą wartość tablicy.
- **array_get(array, index)**: Zwraca N-tą wartość tablicy (0 oznacza pierwszą).
- **array_insert(array, pos, value)**: Zwraca tablicę z podaną wartością dodaną na podanej pozycji.
- **array_intersect(array1, array2)**: Zwraca true, jeśli dowolny element tablicy array1 występuje w tablicy array2.
- **array_last(array)**: Zwraca ostatnią wartość tablicy.
- **array_length(array)**: Zwraca liczbę elementów tablicy.
- **array_prepend(array, value)**: Zwraca tablicę z podaną wartością dodaną na początku.
- **array_remove_all(array, value)**: Zwraca tablicę z usuniętymi wszystkimi elementami o podanej wartości.
- **array_remove_at(array, pos)**: Zwraca tablicę z usuniętym elementem o podanym indeksie.
- **array_reverse(array)**: Zwraca podaną tablicę z wartościami w odwrotnej kolejności.
- **array_slice(array, start_pos, end_pos)**: Zwraca fragment tablicy. Fragment jest określony przez argumenty start_pos i end_pos.
- **array_to_string(array, delimiter, empty_value)**: Łączy elementy tablicy w ciąg znaków, rozdzielając je separatorem i używając opcjonalnego ciągu znaków dla pustych wartości.
- **regexp_matches(string, regex, empty_value)**: Zwraca tablicę wszystkich ciągów znaków przechwyconych przez grupy przechwytujące, w kolejności występowania tych grup w podanym wyrażeniu regularnym dopasowywanym do ciągu znaków.
- **string_to_array(string, delimiter, empty_value)**: Dzieli ciąg znaków na tablicę, używając podanego separatora i opcjonalnego ciągu znaków dla pustych wartości.

**Wyrażenia dotyczące kolorów**
- **create_ramp(map, discrete)**: Zwraca paletę gradientową na podstawie mapy ciągów znaków określających kolory i kroków.

**Wyrażenia dotyczące daty i czasu**
- **epoch(date)**: Zwraca odstęp w milisekundach między epoką Uniksa a podaną wartością daty.

**Wyrażenia ogólne**
- **env(name)**: Pobiera zmienną środowiskową i zwraca jej zawartość jako ciąg znaków. Jeśli zmienna nie zostanie znaleziona, zwrócona zostanie wartość NULL.
- **raster_statistic(layer, band, property)**: Zwraca statystyki warstwy rastrowej. Właściwości: min/max/avg/range/stdev/sum
- **with_variable(name, value, node)**: Ta funkcja ustawia zmienną dla dowolnego kodu wyrażenia przekazanego jako 3. argument. Jest to przydatne tylko w złożonych wyrażeniach, w których tę samą obliczoną wartość trzeba wykorzystać w różnych miejscach.

**Wyrażenia dotyczące geometrii**
- **extend(geometry, start_distance, end_distance)**: Wydłuża linie o określoną odległość na początku i końcu linii
- **hausdorff_distance(geometry a, geometry b, densify_fraction)**: Zwraca odległość Hausdorffa między dwiema geometriami. Jest to zasadniczo miara podobieństwa lub odmienności 2 geometrii — mniejsza odległość oznacza większe podobieństwo geometrii.
- **inclination(inclination(point_a, point_b)**: Zwraca nachylenie od point_a do point_b, mierzone od zenitu (0) do nadiru (180).
- **make_circle(center, radius, segment)**: Tworzy kolisty poligon złożony z odcinków.
- **make_ellipse(center, semi_major_axis, semi_minor_axis, azimuth, segment)**: Tworzy eliptyczny poligon złożony z odcinków.
- **make_regular_polygon(center, radius, number_sides, circle)**: Tworzy poligon foremny.
- **make_triangle()**: nadal brak opisu pomocy
- **minimal_circle(geometry, segment)**: Zwraca najmniejszy okrąg otaczający geometrię. Reprezentuje on najmniejszy okrąg, który otacza wszystkie geometrie w zbiorze.
- **offset_curve(geometry, distance, segments, join, miter_limit)**: Zwraca geometrię utworzoną przez odsunięcie geometrii liniowej w bok. Odległości są wyrażone w jednostkach układu współrzędnych tej geometrii.
- **oriented_bbox(geom)**: Zwraca geometrię reprezentującą najmniejszy zorientowany prostokąt ograniczający geometrię wejściową.
- **pole_of_inaccessibility(geometry, tolerance)**: Oblicza przybliżone położenie bieguna niedostępności powierzchni, czyli punktu wewnętrznego najbardziej oddalonego od jej granicy. Funkcja ta wykorzystuje algorytm \'polylabel\' (Vladimir Agafonkin, 2016), który stosuje podejście iteracyjne gwarantujące znalezienie rzeczywistego bieguna niedostępności z zadaną tolerancją.
- **simplify(geometry, tolerance)**: Upraszcza geometrię przez usuwanie węzłów z zastosowaniem progu opartego na odległości (tj. algorytmu Douglasa-Peuckera). Algorytm zachowuje duże odchylenia w geometriach i zmniejsza liczbę wierzchołków w niemal prostych segmentach.
- **simplify_vw(geometry, tolerance)**: Upraszcza geometrię przez usuwanie węzłów z zastosowaniem progu opartego na polu powierzchni (algorytm Visvalingama-Whyatta). Algorytm usuwa wierzchołki, które tworzą w geometriach obszary o małym polu powierzchni, np. wąskie wypustki lub niemal proste segmenty.
- **smooth(geometry, iterations, offset, min_length, max_angle)**: Wygładza geometrię przez dodanie węzłów, które zaokrąglają jej narożniki.
- **single_sided_buffer(geometry, distance, segments, join, miter_limit)**: Zwraca geometrię utworzoną przez buforowanie tylko jednej strony geometrii liniowej. Odległości są wyrażone w układzie współrzędnych tej geometrii.

**Właściwość warstwy**
- **crs_description** zwraca opis układu współrzędnych warstwy.

**Wyrażenia operujące na mapach**

Ta grupa zawiera funkcje wyrażeń służące do tworzenia i przekształcania struktur danych typu \'mapa\' (znanych również jako obiekty słownikowe, pary klucz-wartość lub tablice asocjacyjne). Danym kluczom można przypisywać wartości. Kolejność par klucz-wartość w obiekcie mapy nie ma znaczenia.
- **map(key1, value1, key2, value2, , ...)**: Zwraca mapę zawierającą wszystkie klucze i wartości przekazane jako pary parametrów.
- **map_akeys(map)**: Zwraca wszystkie klucze mapy jako tablicę.
- **map_avals(map)**: Zwraca wszystkie wartości mapy jako tablicę.
- **map_concat(map1, map2, ...)**: Zwraca mapę zawierającą wszystkie wpisy z podanych map. Jeśli dwie mapy zawierają ten sam klucz, przyjmowana jest wartość z drugiej mapy.
- **map_delete(map, key)**: Zwraca mapę z usuniętym podanym kluczem i odpowiadającą mu wartością.
- **map_exist(map, key)**: Zwraca true, jeśli podany klucz istnieje w mapie.
- **map_get(map, key)**: Zwraca wartość z mapy dla podanego klucza.
- **map_insert(map, key, value)**: Zwraca mapę z dodaną parą klucz/wartość.

**Warstwy mapy**

Nowa grupa zawierająca listę warstw mapy dostępnych w bieżącym projekcie. Zwraca wewnętrzne identyfikatory warstw mapy. Są one używane w wielu innych funkcjach wyrażeń odwołujących się do warstw mapy.

**Wyrażenia matematyczne**
- **inclination(point_a, point_b)**: Zwraca kąt nachylenia od point_a do point_b, mierzony od zenitu (0) do nadiru (180).

**Operatory**
- **\~:** Dopasowuje wyrażenie regularne do ciągu znaków.

**Wyrażenia dotyczące rekordów i atrybutów**

zmieniono nazwę z samego \"Rekord\"
- **get_feature_by_id(layer, feature_id)**: Zwraca obiekt o podanym ID z warstwy.
- **is_selected(feature, layer)**: Zwraca informację, czy obiekt jest zaznaczony. Wywołana bez parametrów sprawdza bieżący obiekt.
- **num_selected(layer)**: Zwraca liczbę zaznaczonych obiektów na danej warstwie. Domyślnie działa na warstwie, dla której obliczane jest wyrażenie.
- **represent_value(value, fieldName)**: Zwraca skonfigurowaną reprezentację wartości pola. Zależy ona od skonfigurowanego typu widżetu. Jest to często przydatne w przypadku widżetów \'Mapa wartości\'.
- **uuid()**: Generuje uniwersalny unikalny identyfikator (UUID) dla każdego wiersza za pomocą metody Qt QUuid::createUuid. Każdy UUID ma długość 38 znaków.

**Relacje**

Nowa grupa zawierająca wszystkie dostępne relacje między tabelami w projekcie. Przydatna przy korzystaniu z funkcji relation_aggregate.

**Niezalecane**
- **\$scale**: dawna zmienna do pobierania bieżącej skali mapy. Zastąpiona przez **maps_scale**

**Zmiany**
- Zmiana w funkcji **substr()**
  - obsługa ujemnej wartości początkowej (np. substr(\'hello\',-2) zwraca \'lo\')
  - obsługa ujemnej wartości długości (np. substr(\'hello\',3,-1) zwraca \'ll\')
  - parametr długości jest teraz opcjonalny, domyślnie obejmuje tekst do końca ciągu znaków (np. substr(\'hello world\',7) zwraca \'world\')
- **strpos()** opiera się teraz na prostym wyszukiwaniu ciągu znaków w innym ciągu znaków
- **regexp_match()** zwraca teraz pozycję dopasowania wyrażenia regularnego

Tę funkcję opracowało wielu programistów
### Nowość: Udostępnienie zmiennej \@parent w funkcjach agregujących
Umożliwia to dostęp do atrybutów i geometrii obiektu nadrzędnego w filtrze funkcji wyrażenia \"aggregate\". Dzięki temu można obliczać agregaty dla poszczególnych obiektów.

    E.g. max "measurement" for each point_station per polygon_research_area.
    
Lub domyślna wartość atrybutu podczas digitalizacji obiektów:

`aggregate(layer:='countries', aggregate:='max', expression:=\"code\", filter:=intersects( $geometry, geometry(@parent) ) )`

![obraz64](images/entries/7666e6f1fd7a95ec3e099c27c6bf9ef6b145c956.jpeg.400x300_q85_crop.webp)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://opengis.ch)
### Nowość: Funkcja wyrażenia Item_variables w kompozycjach
Dodano nową funkcję wyrażenia item_variables, dostępną przy używaniu wyrażeń w kontekście kompozycji.

Funkcja przyjmuje jeden argument — ID elementu w kompozycji — i zwraca mapę przyporządkowującą nazwy zmiennych ich wartościom dla tego elementu. Pozwala to na przykład wstawić do etykiety tekst pobierający właściwości innego elementu kompozycji, np.

Wstaw skalę mapy do etykiety:

`map_get( item_variables( 'map'),'map_scale')`

Wstaw współrzędną x środka mapy do etykiety:

`x(map_get( item_variables( 'map'),'map_extent_center'))`

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
## Dokumentacja
### Funkcja: Ulepszenia algorytmów przetwarzania
Algorytmy przetwarzania zostały przejrzane i udokumentowane. Kliknięcie przycisku Pomoc otworzy stronę internetową QGIS i wyświetli opis algorytmu z ulepszoną dokumentacją i ilustracjami.

![obraz65](images/entries/ca710bbcb3e67a83217d5894ccccfcb5103b1bf4.png.400x300_q85_crop.webp)

Tę funkcję sfinansowano w ramach grantu QGIS

Autorzy tej funkcji to [Matteo Ghetta (Faunalia), Alexander Bruy](http://www.faunalia.eu/)
## Styl
### Funkcja: Widoczność warstwy symbolu określana na podstawie danych
Dodaje możliwość nadpisywania widoczności warstwy symbolu na podstawie danych. Pozwala użytkownikom wyłączyć rysowanie określonych warstw symbolu dla pasujących obiektów.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: zapisywanie i przywracanie palety kolorów używanej do renderowania pojedynczego kanału w pseudokolorze
Tę funkcję opracował Alexander Bruy
### Funkcja: Dodanie punktów i cali do dostępnych jednostek symboli
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy widżet przycisku palety kolorów
W QGIS 3.0 obsługa palet kolorów znacznie się poprawiła dzięki nowemu widżetowi przycisku palety kolorów. Ulepszenia obejmują: - zapamiętywanie niestandardowych ustawień palet kolorów przy ponownym otwieraniu projektów - odwracanie palety kolorów bezpośrednio w widżecie, co umożliwia wykonywanie tej operacji w całym QGIS - szybki dostęp do \"ulubionych\" palet kolorów w menu podręcznym widżetu - znacznie wygodniejsze korzystanie z katalogów (cpt-city i ColorBrewer)

![obraz73](images/entries/547ffa26f79435ff28198820bb0d95dc495b4f13.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Przebudowa i usprawnienie zarządzania stylami
Znacznie usprawniono zarządzanie stylami. Ulepszenia obejmują:
- Dodano nowy system grupowania ulubionych, z którego domyślnie korzysta widżet listy symboli
- Wybrany znacznik / grupa inteligentna w widżecie listy symboli są teraz zachowywane przy przełączaniu warstw (a także między sesjami)
- Widżet listy symboli aktualizuje pole kombi znaczników / grup inteligentnych, gdy użytkownicy dodają kategorie / zmieniają ich nazwy / usuwają je
- Użytkownicy mogą teraz bezpośrednio przypisywać znaczniki do symboli, a także dodawać je do ulubionych podczas zapisywania ich w bazie danych stylów
- Aby usprawnić zarządzanie stylami, usunięto grupy i całkowicie zastąpiono je znacznikami
- Znaczniki zintegrowano z interfejsem użytkownika do importu/eksportu

![obraz74](images/entries/bb43cc8a048018b0f54463674ebf2d11bb0abc21.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Ustawianie koloru i przezroczystości wielu pozycji w modułach renderujących rastry
Można teraz zmieniać kolor i przezroczystość wielu wartości jednocześnie w modułach renderujących opartych na jednokanałowym pseudokolorze i na palecie. Wystarczy zaznaczyć wartości na liście wartości i kliknąć prawym przyciskiem myszy, aby wyświetlić menu podręczne.

![obraz75](images/entries/dc60a3f5fdc3a6568e8f3b9bf635066fcde9926d.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Suwak alfa w menu rozwijanym przycisku koloru
Umożliwia szybką regulację wartości alfa koloru

![obraz76](images/entries/669437f416c6ef5c18dd87ecdfc52772e0b597c7.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Obsługa działań z paska narzędzi rozciągania rastra w module renderującym pseudokolor
Tę funkcję opracował Mathieu Pellerin
### Funkcja: Obsługa przezroczystości w paletowym module renderującym
W QGIS 3.0 można teraz zmieniać przezroczystość unikalnych wartości w paletowym module renderującym.

![obraz77](images/entries/603b73fbf8ad7db9cdb43689641eb70326c11bbf.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: automatyczne rozciąganie kontrastu rastra przy odświeżaniu widoku mapy
zobacz <https://lists.osgeo.org/pipermail/qgis-developer/2016-September/044393.html> — kontynuacja prac nad automatyczną klasyfikacją rastra w pseudokolorze dla zaktualizowanego zasięgu.

Tę funkcję opracował Even Rouault
### Funkcja: kontrola marginesów treści adnotacji
Umożliwia ustawienie lewego/górnego/prawego/dolnego marginesu treści wewnątrz adnotacji.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: nadawanie stylu adnotacjom za pomocą stylów symboli wypełnienia
Ta zmiana sprawia, że do renderowania ramek adnotacji używany jest mechanizm symbolizacji QGIS, co oznacza, że do nadawania stylu ramkom adnotacji można teraz używać wszystkich istniejących stylów wypełnienia.

Także efekty rysowania i parametry symboli definiowane danymi.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: mechanizm renderujący grupowanie punktów
Nowy mechanizm renderujący symbole, który grupuje pobliskie punkty w jeden wyświetlany symbol znacznika. Opcjonalnie etykieta wyświetla liczbę obiektów połączonych w pojedynczy symbol.

Dodatkowo wprowadzono pewne ulepszenia w mechanizmie renderującym przesunięcie punktów, a konkretnie:
- punkty są teraz przypisywane do grupy, która jest im \"najbliższa\", zamiast po prostu do pierwszej grupy w zasięgu wyszukiwania. W niektórych przypadkach powodowało to przypisywanie obiektów do bardziej odległego skupiska, co prowadziło do mniej przewidywalnego układu skupisk
- poszczególne punkty są teraz poprawnie wyświetlane zgodnie z własnym stanem zaznaczenia
- sporo porządków w kodzie + także dokumentacja.

Dla programistów: z klasy QgsPointDisplacementRenderer wydzielono nową czysto wirtualną klasę bazową QgsPointDistanceRenderer, która odpowiada za wykrywanie skupisk i grupowanie punktów. Nowy moduł renderujący skupiska korzysta z tej klasy bazowej, aby uniknąć powielania kodu.

Więcej szczegółów znajdziesz w [programie finansowania społecznościowego](https://north-road.com/qgis-cluster-renderer-crowdfunding/).

![obraz78](images/entries/a9a26b2c7154f918f8b218c2e01f3b38f599436a.png.400x300_q85_crop.webp)

Tę funkcję sfinansowali Andreas Neumann, Qtibia Engineering (Tudor Barascu), Karl-Magnus Jönsson, Geonesia (Nicolas Ponzo) oraz liczni inni anonimowi darczyńcy, których hojne wsparcie jest również bardzo cenione!

Tę funkcję opracował [Nyall Dawson](https://north-road.com/qgis-cluster-renderer-crowdfunding/)
### Funkcja: NOWE ALGORYTMY KOLOROWANIA MAP W QGIS 3.0
zobacz <http://nyalldawson.net/2017/02/new-map-coloring-algorithms-in-qgis-3-0/>

![obraz79](images/entries/1a507363f0c35065d8c2751e167531b96600d700.png.400x300_q85_crop.webp)

Tę funkcję opracował Nyall Dawson
### Funkcja: Nowa opcja palety kolorów: kolory \"predefiniowane\"
Umożliwia korzystanie z palety kolorów składającej się z listy wybranych kolorów. Obecnie w QGIS nie można przeprowadzić klasyfikacji w module renderującym przy użyciu listy wcześniej wybranych kolorów. Możesz więc zmienić kolory ręcznie po klasyfikacji, ale jest to uciążliwe, jeśli regularnie korzystasz z tego samego schematu kolorów. Zasadniczo działa to podobnie do ustawień palet kolorów ColorBrewer, ale pozwala użytkownikom wybrać własną predefiniowaną listę kolorów do wykorzystania (bo Cynthia Brewer nie jest jedyną ekspertką od kolorów w kartografii!)

![obraz80](images/entries/ea1e2fe7215ea888b9de00329e230f6b665610a6.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Możliwość tymczasowego wyłączania warstw symbolu
Dodano nowe pole wyboru u dołu właściwości każdej warstwy symbolu, które pozwala określić, czy warstwa jest włączona. Wyłączone warstwy nie są rysowane, ale są zapisywane i można je później włączyć. Ułatwia to dopracowywanie wyglądu symbolu bez konieczności całkowitego usuwania warstwy symbolu.

![obraz81](images/entries/555204a38e13852e4717179a9981cb522244613a.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Łatwe nadawanie stylu rastrom dyskretnym
W QGIS 3.0 dotychczasowy mechanizm renderowania rastrów z paletą dostosowano tak, aby umożliwić łatwe nadawanie stylu dyskretnym warstwom rastrowym, takim jak rastry pokrycia terenu czy rastry logiczne. Teraz użytkownicy mogą wybrać mechanizm renderujący o zmienionej nazwie \"Paleta/unikalne wartości\" i kliknąć przycisk \"Dodaj unikalne wartości\", aby wczytać wszystkie unikalne wartości rastra z warstwy. Kolory są im przypisywane automatycznie na podstawie wybranej palety kolorów.

Wyznaczanie unikalnych wartości odbywa się w wątku działającym w tle, dzięki czemu interfejs użytkownika pozostaje responsywny w przypadku dużych (lub zdalnych) warstw rastrowych. Ponadto użytkownicy mogą w razie potrzeby ręcznie dodawać pojedyncze nowe klasy i edytować wartość piksela powiązaną z dowolną istniejącą klasą. Można również usuwać wiele klas jednocześnie, a także jednocześnie zmieniać kolor, przezroczystość i etykiety wielu klas.

Palety kolorów można wczytywać z pliku tekstowego; obsługiwane są formaty tabel kolorów ESRI clr/GDAL/GRASS. Palety kolorów można zapisywać w pliku tekstowym clr, aby je udostępniać.

![obraz82](images/entries/536a7bce4d526e2d5fbeeb3189de6f60b2d79256.png.400x300_q85_crop.webp)

Tę funkcję sfinansowali: Stéphane Henriod, Satelligence (<http://satelligence.com/>), Bird\'s Eye View (<https://www.birdseyeviewgis.com/>), inni anonimowi darczyńcy

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Etykietowanie
### Nowość: Możliwość określania rozmiaru czcionki etykiet w mm/pikselach
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Nowość: Pasek narzędzi dostosowywania etykiet jest teraz zawsze włączony
Dzięki znakomitemu **przechowywaniu danych pomocniczych** i edytowalnej złączonej tabeli ręczne dostosowywanie etykiet jest teraz zawsze włączone. Nie musisz już dodawać do źródła danych specjalnych pól do zmiany położenia, obrotu ani innych dostępnych ustawień etykiet, aby aktywować pasek narzędzi. **Koniec z kopiowaniem źródeł danych tylko do odczytu i o wiele szybsze etykietowanie !** **Uwaga**, etykiety są **zapisywane tylko wraz z plikiem projektu** w bazie danych sqlite .qgd lub wewnątrz spakowanego pliku projektu .qgz, jeśli wybierzesz ten format. Nie zapomnij udostępnić pliku .qgd, jeśli chcesz udostępnić plik projektu.

Zaawansowani użytkownicy nadal mogą korzystać z dotychczasowego sposobu definiowania ustawień za pomocą pól w źródle danych. Wystarczy zdefiniować je we właściwościach warstwy, tak jak wcześniej!

![obraz83](images/entries/546a77b230bf9b0b28bf61bb231b78cbb6bd5b5f.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [francuskie Ministerstwo Ekologii i Zrównoważonego Rozwoju](https://www.ecologique-solidaire.gouv.fr/)

Tę funkcję opracował [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
## Kartodiagram
### Nowość: Właściwości definiowane danymi
Dodano obsługę kolejnych właściwości diagramów definiowanych danymi:
- odległość
- Priorytet
- Indeks Z
- Jest przeszkodą
- Wyświetl
- Zawsze pokazuj
- Kąt początkowy diagramu

Tę funkcję sfinansowano w ramach programu grantowego QGIS

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
## Renderowanie
### Funkcja: Obsługa warstw aktualizowanych na żywo
QGIS 3.0 obsługuje teraz warstwy aktualizowane na żywo. Warstwy te są automatycznie renderowane ponownie w określonych przez ciebie odstępach czasu, płynnie i bez migotania. Warstwy aktualizowane na żywo świetnie nadają się do śledzenia stale zmieniających się danych, na przykład dotyczących floty samochodów czy stada ptaków, dla którego masz dane telemetryczne, i tak dalej.

![obraz84](images/entries/5a9cd3df6f804b903fee30a08f7018887c1d8710.gif)

Tę funkcję opracowały firmy Kartoza i North Road
### Funkcja: Wyzwalanie odświeżania warstwy lub akcji warstwy sygnałem NOTIFY z PostgreSQL
Kolejna funkcja związana z warstwami aktualizowanymi na żywo pozwala wyzwalać akcje lub odświeżanie warstwy w QGIS tylko wtedy, gdy baza danych powiadomi QGIS, że powinien coś zrobić. Będzie to wymagało mniej zasobów niż odświeżanie w regularnych odstępach czasu, a dzięki temu możesz nawet napisać w QGIS aplikację do czatowania :)

Zobacz <https://vimeo.com/236604742>

<http://oslandia.com/en/2017/10/07/refresh-your-maps-from-postgresql/>

Funkcję sfinansowano dzięki [wnioskowi o grant QGIS.org](https://qgis.org)

Funkcję opracował [OSLANDIA - Vincent Mora](https://github.com/vmora)
### Funkcja: Buforowanie wyników etykietowania w celu uniknięcia zbędnego przerysowywania podczas odświeżania widoku mapy
Ta zmiana umożliwia buforowanie wyników etykietowania w postaci obrazu po wyrenderowaniu mapy. Jeśli zapisany w buforze obraz etykiet można wykorzystać przy kolejnym renderowaniu, zostanie on użyty ponownie, co pozwala uniknąć przerysowywania wszystkich warstw biorących udział w etykietowaniu i ponownego wyznaczania rozmieszczenia etykiet. W praktyce oznacza to, że **odświeżanie widoku mapy wskutek zmian w dowolnej warstwie BEZ ETYKIET jest znacznie szybsze**. (Zmiana warstwy biorącej udział w rozmieszczaniu etykiet nadal wymaga całkowitego przerysowania wszystkich etykietowanych warstw)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Siatkowy mechanizm renderowania przesunięcia punktów
Siatkowy mechanizm renderowania przesunięcia punktów

![obraz85](images/entries/0247dfa555b6a80139f399b69071a2cc9bd278b3.png.400x300_q85_crop.webp)

Funkcję opracował [Muhammad Yarjuna Rohmat (Kartoza)](http://www.kartoza.com)
## Wektoryzacja
### Funkcja: Zaznaczanie zakresu wierzchołków w narzędziu węzłów
Ta funkcja umożliwia zaznaczenie **zakresu wierzchołków** jednego obiektu.

Można ją włączyć, naciskając **Shift+R** - następnie należy kliknąć punkt początkowy i końcowy w obrębie obiektu - spowoduje to zaznaczenie wszystkich wierzchołków pomiędzy tymi punktami.

Zaznaczanie zakresu można anulować w dowolnym momencie, klikając prawym przyciskiem myszy lub naciskając klawisz Esc.

W przypadku krzywych zamkniętych (poligonów) można przełączyć się na \"dłuższą\" drogę wokół pierścienia, przytrzymując **Ctrl** podczas klikania punktu końcowego.

![obraz86](images/entries/b44524fe2864249a334cb7d21fd1a0c1d885ff15.gif)

Tę funkcję sfinansowało [francuskie ministerstwo odpowiedzialne za ekologię](https://www.ecologique-solidaire.gouv.fr/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Dodano opcję domyślnej wartości Z
Tworzenie plików GeoPackage/Shapefile: teraz z opcją uwzględniania wartości Z

![obraz87](images/entries/80e8c78a1b38dfde5120144fac7354e800b9daff.png.400x300_q85_crop.webp)

Tę funkcję opracowali Alexander Lisovenko / Paul Blottiere
### Funkcja: Przesuwanie obiektów korzysta teraz z zaawansowanej digitalizacji
Wystarczy przesunąć obiekt, korzystając z nowego sposobu obsługi \"kliknięcie - kliknięcie\", i użyć panelu zaawansowanej digitalizacji oraz skrótu klawiszowego, aby ustawić ograniczenia kątów, odległości i dokładnych współrzędnych XY.

Tę funkcję opracował Denis Rouzaud
### Funkcja: Dodano możliwość kopiowania/przesuwania obiektów w narzędziu przesuwania obiektów
Pozwala to w jednej operacji zduplikować zaznaczony obiekt i przesunąć jego kopię

![obraz88](images/entries/eea327329365ad80c7fc3363ad0fb455fc9d4335.png.400x300_q85_crop.webp)

Tę funkcję opracował Denis Rouzaud
### Funkcja: Trasowanie z odsunięciem
Możesz teraz używać narzędzia digitalizacji przez trasowanie z odsunięciem, jak pokazano na załączonym obrazie.

![obraz89](images/entries/974604dc8908668c2d727e12975707560cffb493.gif)

Tę funkcję sfinansowała firma [d.b.g. Datenbankgesellschaft mbH](http://www.datenbankgesellschaft.de/)

Tę funkcję opracował [Martin Dobias](http://www.lutraconsulting.co.uk)
### Funkcja: Gruntowna przebudowa narzędzia wierzchołków
Narzędzie węzłów (obecnie przemianowane na narzędzie wierzchołków) zostało całkowicie przebudowane, aby zapewnić większą elastyczność. Oto niektóre z ważniejszych zmian:
1. Zamiast wymagać od użytkownika najpierw zaznaczenia obiektu, a dopiero potem edycji jego wierzchołków, narzędzie pozwala teraz pracować z wieloma obiektami jednocześnie. Dzięki temu łatwo zaznaczyć wierzchołki kilku obiektów i przesunąć je lub usunąć za jednym razem. Jeśli trzeba ograniczyć zaznaczanie wierzchołków do konkretnych obiektów, można najpierw zaznaczyć te obiekty narzędziem zaznaczania — w takim przypadku narzędzie wierzchołków będzie działać tylko na wierzchołkach zaznaczonych obiektów.
2. Zamiast działać tylko na aktualnie zaznaczonej warstwie, narzędzie może teraz pracować jednocześnie ze wszystkimi warstwami w trybie edycji. Przesuwanie obiektów, które są ze sobą logicznie powiązane, ale znajdują się na różnych warstwach, stało się znacznie łatwiejsze. Bieżąca warstwa jest jednak nadal uwzględniana, gdy podczas wskazywania wierzchołków istnieje kilka możliwości wyboru.
3. Obiekty i ich wierzchołki są podświetlane, gdy użytkownik przesuwa nad nimi wskaźnik myszy, co zapewnia czytelniejszą informację wizualną.
4. W QGIS 2.x wierzchołki przesuwało się przez kliknięcie wierzchołka, przeciągnięcie go z wciśniętym lewym przyciskiem myszy i upuszczenie przez zwolnienie przycisku. Ten sposób działania zmieniono na podejście \"kliknij-kliknij\", w którym użytkownik najpierw klika wierzchołek, aby go wskazać, następnie przeciąga go bez wciskania żadnego przycisku myszy i upuszcza, klikając ponownie w miejscu docelowym. Za tą zmianą przemawiały następujące argumenty:
5. łatwiej jest precyzyjnie umieszczać węzły (bez konieczności ciągłego naciskania przycisku myszy)
6. nie przesuwa się węzłów przypadkowo
7. można anulować operację
8. umożliwia przesuwanie mapy po naciśnięciu spacji podczas przesuwania węzła

Więcej informacji: <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/69>.

![obraz90](images/entries/c2761555d13be6b8a1893da2bd3240dd6343c9a6.gif)

Tę funkcję sfinansował [QWAT](http://qwat.org/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Narzędzie wierzchołków: znaczniki w środkach segmentów do dodawania wierzchołków
Ulepszone narzędzie wierzchołków wyświetla teraz także dodatkowe znaczniki w środkach segmentów linii obiektów. Kliknięcie takiego znacznika dodaje nowy wierzchołek. Zachowano dotychczasowy sposób dodawania wierzchołków przez dwukrotne kliknięcie segmentu.

![obraz91](images/entries/b47f105d5ea3ecf5176a8296cc386c65bce21da7.gif)

Tę funkcję sfinansował [QWAT](http://qwat.org/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Nowość: Narzędzie edycji wierzchołków: kontynuowanie linii
Podczas edycji geometrii liniowych narzędziem edycji wierzchołków zbliżenie kursora myszy do pierwszego lub ostatniego wierzchołka spowoduje wyświetlenie dodatkowego znacznika tuż obok punktu końcowego. Kliknięcie znacznika doda wierzchołek na końcu geometrii.

![obraz92](images/entries/b355e0701d6b395d25a965cc7d31b9f8acce49d7.gif)

Tę funkcję sfinansował [QWAT](http://qwat.org/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Nowość: Narzędzie edycji wierzchołków: obsługa panelu zaawansowanej digitalizacji
Panel zaawansowanej digitalizacji działa teraz również z narzędziem edycji wierzchołków – można w nim wprowadzać współrzędne nowych lub istniejących wierzchołków, tak jak w innych narzędziach digitalizacji na mapie.

![obraz93](images/entries/297f18356a626066332b4c28e13ce4c94bb70166.gif)

Tę funkcję sfinansował [QWAT](http://qwat.org/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Zarządzanie danymi
### Nowość: Przesuwanie mapy do bieżącego obiektu w tabeli atrybutów
![obraz94](images/entries/2f488f086cb64fb0394d1848b4a41f28f80a2adf.gif)

Tę funkcję opracował Marco Hugentobler
### Nowość: Mapa zasięgu układu współrzędnych we właściwościach projektu
![obraz95](images/entries/d56d5d68aff5b7f10999751041490769b79e619d.png.400x300_q85_crop.webp)
### Nowość: Obsługa pamięci zewnętrznej
We właściwościach warstwy wektorowej dostępna jest nowa zakładka do zarządzania pamięcią zewnętrzną :

W menu definiowania na podstawie danych dostępna jest nowa akcja *Przechowuj dane w projekcie*, która ułatwia zarządzanie danymi pomocniczymi dla danej właściwości :

Dane pomocnicze są przechowywane w bazie danych sqlite i zarządzane za pomocą dostawcy danych OGR (zamiast dostawcy SpatiaLite), aby plik bazy danych był jak najmniejszy. Ten plik bazy danych (z rozszerzeniem *.qgd*) jest zapisywany tuż obok pliku projektu lub osadzany bezpośrednio w nowym formacie *.qgz*.

Zobacz pierwotną [propozycję zmian](https://github.com/qgis/QGIS/pull/5086) oraz artykuł, [który wyjaśnia więcej](http://oslandia.com/en/2017/10/17/auxiliary-storage-support-in-qgis-3/)

![obraz96](images/entries/f0fded6f5276d4b7e51b11834bad3d615e2b4f2d.png.400x300_q85_crop.webp)

Tę funkcję opracował [Paul Blottiere / Oslandia](http://oslandia.com/)
### Funkcja: Przebudowa systemu metadanych
System metadanych w QGIS został przebudowany. W QGIS 3.0 wprowadzamy własny wewnętrzny, sformalizowany schemat metadanych, niezależny od formatu pliku projektu QGIS. Wprowadzamy nowe możliwości API w zakresie odczytu i zapisu metadanych warstw. Oddzieliliśmy wyświetlanie metadanych od ich edycji i dodaliśmy nowe narzędzie do edycji metadanych. Metadane są obecnie zapisywane w pliku projektu. Można je również zapisać w pliku XML obok warstw opartych na plikach lub w lokalnej bazie danych sqlite w przypadku warstw zdalnych (np. PostGIS).

więcej o założeniach projektowych przyjętych w tych pracach można przeczytać w propozycji udoskonalenia QGIS (QEP) – [QEP-92](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/91)

Należy pamiętać, że jest to pierwszy etap tworzenia kompletnej i zgodnej ze standardami infrastruktury metadanych dla QGIS. Poszukujemy dalszego finansowania, aby wdrożyć pełniejszy system metadanych – szczegóły planowanych pakietów prac, które wymagają finansowania, można znaleźć w [tym dokumencie](https://docs.google.com/document/d/1twE8J345Sz1rk1z34672eqlEiL2mJT4bZbuF5oRTCoM/edit?usp=sharing).

Specyfikacja schematu metadanych QGIS jest dostępna [tutaj](https://github.com/qgis/QGIS/blob/master/resources/qgis-resource-metadata.xsd).

Głównym podmiotem finansującym te prace był [Bank Światowy/GFDRR](https://www.gfdrr.org), a dodatkowe środki zapewniła [NINA](https://www.nina.no/english).

![obraz97](images/entries/a26adc99ea62733e65222769095537e3be3fb29a.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [Bank Światowy/GFDRR](http://gfdrr.org)

Tę funkcję opracowali [Kartoza i współpracownicy](http://kartoza.com)
### Funkcja: Ujednolicone okno dialogowe menedżera źródeł danych
Jedno ujednolicone okno dialogowe do zarządzania źródłami danych i wczytywania warstw.

![obraz98](images/entries/3d6a40ee709ca4f18d8532291f3cbc97997f1932.gif)

Tę funkcję sfinansowała firma Boundless

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Usunięcie narzędzia do pobierania danych OSM
Usunęliśmy narzędzie do pobierania danych OSM dostępne w wydaniach QGIS 2.x. Zachęcamy do korzystania zamiast niego z wtyczki QuickOSM, którą dostosowano do QGIS 3.0.
## Formularze i widżety
### Funkcja: Sterowanie etykietami poszczególnych widżetów edycji
W projektancie typu „przeciągnij i upuść” dwukrotne kliknięcie elementu pozwoli określić dla każdego elementu osobno, czy ma być wyświetlana jego etykieta.

Tę funkcję opracował Matthias Kuhn
### Funkcja: Możliwość konfigurowania przycisków łączenia i odłączania obiektów w widżecie edytora relacji
Tę funkcję opracował Matthias Kuhn
### Funkcja: Warunkowa widoczność zakładek i ramek grupujących
Dodano nową opcję konfiguracji umożliwiającą warunkowe wyświetlanie lub ukrywanie zakładek i ramek grupujących w formularzach tworzonych metodą „przeciągnij i upuść”. Konfigurację otwiera się dwukrotnym kliknięciem w drzewie projektanta w interfejsie konfiguracji pól. Można wprowadzić wyrażenie sterujące widocznością. Wyrażenie będzie obliczane ponownie przy każdej zmianie wartości w formularzu, a zakładka lub ramka grupująca będzie odpowiednio wyświetlana lub ukrywana.

Tę funkcję opracował Matthias Kuhn
### Funkcja: Inteligentniejsze domyślne widżety edycji i wtyczki do ich wyboru
Widżety mogą teraz określać punktowo, jak dobrze nadają się do obsługi danego typu pola. Pozwala to lepiej dobierać domyślne widżety.

Dodatkowo można dodawać wtyczki wybierające typ widżetu na podstawie informacji zewnętrznych. Jedna z nich korzysta z tabeli w PostgreSQL, umożliwiając określenie typu i konfiguracji widżetu dla każdego pola.

Automatycznie wybieraj widżety RelationReference dla kluczy obcych.

Tę funkcję opracował Patrick Valsecchi
### Funkcja: Ograniczenia pól mogą być wymuszane lub nie
Niewymuszane ograniczenia jedynie wyświetlają użytkownikowi ostrzeżenie, ale nie uniemożliwiają zatwierdzenia obiektu. Wymuszane ograniczenia blokują zatwierdzanie obiektów, które ich nie spełniają. Mamy więc teraz ostrzeżenia nieblokujące! Wszelkie ograniczenia wykryte przez dostawcę danych są zawsze wymuszane.

![obraz99](images/entries/da468dc209eb7e7da3696ee26850af6b9017312c.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało OpenGIS.ch

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodano akcje na poziomie warstwy
W tabeli atrybutów pojawił się nowy przycisk do uruchamiania akcji, które nie dotyczą pojedynczych obiektów, lecz całej warstwy. Zazwyczaj akcje te będą wykonywane na wszystkich obiektach lub na zaznaczeniu.

Tę funkcję opracował Matthias Kuhn
### Funkcja: Wyświetlanie wartości pól w mechanizmie autouzupełniania w trybie filtrowania za pomocą formularza
Mechanizm autouzupełniania jest sprawnie aktualizowany w tle, dzięki czemu interfejs działa płynnie i szybko reaguje, nawet jeśli powiązana tabela zawiera miliony rekordów.

Jest teraz używany jako widżet wyszukiwania dla pól tekstowych, więc pojawia się w oknie przeglądarki po ustawieniu filtra na pole tekstowe lub po uruchomieniu zaznaczania/filtrowania za pomocą formularza przez wybranie warstwy i naciśnięcie F3.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie skrótów do powiększania do obiektów i ich migania w oknie dialogowym zaznaczania za pomocą formularza
Umożliwia bardzo szybkie przechodzenie do obiektów spełniających kryteria formularza i ich identyfikację

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie operatorów „pomiędzy” i „nie pomiędzy” dla pól liczbowych przy zaznaczaniu za pomocą formularza
![obraz100](images/entries/4bfb34794edbff35e6336c165993278e9a515644.jpeg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
## Legenda warstwy
### Funkcja: Akcja „Ukryj niezaznaczone warstwy”
Pozwala szybko ukryć wszystkie niezaznaczone warstwy. Jest to bardzo przydatne, gdy masz duży projekt i chcesz szybko ukryć wszystkie warstwy poza kilkoma

![obraz101](images/entries/a8419d6027de9351afa6f8a99700509b24cc7418.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Zmiana obsługi widoczności warstw w grupach
- Zaznaczenie lub odznaczenie grupy nie zmienia stanu zaznaczenia jej elementów podrzędnych. Węzeł jest widoczny wtedy i tylko wtedy, gdy jest zaznaczony i wszystkie jego elementy nadrzędne również są zaznaczone.
- Grupa nie ma już stanu częściowego zaznaczenia
- **Kliknięcie z klawiszem Ctrl** niezaznaczonej grupy zaznaczy grupę i wszystkie jej elementy potomne.
- Kliknięcie niezaznaczonej warstwy zaznaczy warstwę i wszystkie jej elementy nadrzędne.
- Kliknięcie z klawiszem Ctrl zaznaczonej grupy odznaczy grupę i wszystkie jej elementy potomne.
- Kliknięcie z klawiszem Ctrl zaznaczonej warstwy odznaczy warstwę i wszystkie jej elementy nadrzędne.
- Te działania są dostępne w menu kontekstowym w widoku drzewa.
- Warstwy niewidoczne z powodu niezaznaczenia ich samych lub ich elementów nadrzędnych są wyszarzone.

Tę funkcję opracował Even Rouault
## Wydruki map
### Funkcja: Kontrola nad rysowaniem poziomych i pionowych linii siatki tabeli w układzie wydruku
Można teraz niezależnie sterować renderowaniem poziomych i pionowych linii tabel w układzie wydruku. Ta dodatkowa elastyczność poszerza możliwości stylizacji tego elementu bezpośrednio w QGIS.

![obraz102](images/entries/ac1b2079c9e6c19747322d246d666df7e3c4ac0d.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Przeciągnij qpt do QGIS, aby utworzyć nowy układ wydruku z szablonu
Tę funkcję sfinansowała firma [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dostosowywanie odstępów między wierszami etykiet legendy w kompozytorze wydruków
Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Wybór układu współrzędnych dla elementów mapy
Pozwala to ustawić dla elementów mapy układ współrzędnych inny niż układ widoku mapy/projektu. Umożliwia także przypisanie różnym elementom mapy różnych układów współrzędnych, np. mapa podglądu może mieć inny układ współrzędnych niż mapa główna.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Przytrzymanie klawisza Shift podczas rysowania polilinii/poligonu ogranicza kąty linii
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Więcej ustawień definiowanych na podstawie danych
Kolory **ramki** i **tła** elementu. Definiowane na podstawie danych **kolory SVG i szerokość obrysu elementów obrazu w kompozytorze wydruków** (szczególnie przydatne, gdy obraz przedstawia strzałkę północy!). Definiowane na podstawie danych **tytuły legendy i liczba kolumn**. Definiowane na podstawie danych **kolory podziałki i szerokość linii**.

Tę funkcję sfinansowano w ramach programu grantowego QGIS

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Gruntowna przebudowa kompozytora wydruków
To gruntowna przebudowa sposobu zarządzania układami wydruku w kodzie QGIS.

Najważniejsze zmiany:
- Nowa klasa QgsLayoutManager służąca do przechowywania oraz serializacji/deserializacji układów wydruku. Obiekt QgsLayoutManager jest powiązany z QgsProject. Umożliwia to kodowi rdzenia dostęp do układów wydruku powiązanych z projektem. Całą obsługę układów wydruku przeniesiono z części aplikacyjnej do rdzenia, co ułatwia serwerowi (i innym projektom nieopartym na części aplikacyjnej — QField/roam?) dostęp do układów wydruku projektu bez uciekania się do podatnego na błędy parsowania XML.
- Okna kompozytora wydruków są tworzone na żądanie i niszczone przy zamykaniu. Pozwala to uniknąć kosztownego tworzenia wszystkich okien kompozytora i widżetów dla każdego elementu układu wydruku podczas wczytywania projektów. **To był główny powód, dla którego wczytywanie projektów z układami wydruku trwało wcześniej tak długo**. Teraz okna kompozytora są tworzone dopiero przy otwieraniu i niszczone przy zamykaniu. Widżety konfiguracji elementów układu wydruku również są tworzone tylko na żądanie (po zaznaczeniu elementu), zamiast tworzenia wszystkich widżetów z wyprzedzeniem.
- Dodatkową korzyścią z niszczenia okien kompozytora przy zamykaniu jest to, że **nie odczuwamy już skutków błędu Qt**, który uniemożliwiał korzystanie z odłączanych paneli w oknach kompozytora. Teraz możesz odłączać panele elementu, układu wydruku itd.! Dzięki temu praca z układami wydruku na pełnym ekranie w konfiguracjach wielomonitorowych jest znacznie wygodniejsza.
- **Przebudowane API do pracy z kompozytorami wydruków za pośrednictwem iface**. Ponieważ okna kompozytora istnieją tylko wtedy, gdy są otwarte, wszystkie metody iface służące do interakcji z kompozytorami zostały przebudowane, aby jasno wskazywały, że dotyczą wyłącznie otwartych okien. Dodano też prosty interfejs kompozytora, który udostępnia stabilne API do pracy z jego oknami we wtyczkach i skryptach. Na razie jest bardzo podstawowy, ale w przyszłości możemy go rozszerzyć o kolejne punkty zaczepienia umożliwiające wtyczkom interakcję z oknami kompozytora.
- Liczne porządki w kodzie i usunięcie wielu jego fragmentów

Więcej informacji na <https://north-road.com/qgis-layout-and-reporting-engine-campaign/>

![obraz103](images/entries/fa298be4fea348f58b9bd2f4bea30f2e7f1c2ee5.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała Szwajcarska Grupa Użytkowników QGIS oraz wielu innych darczyńców!

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Narzędzia analizy
### Funkcja: Zliczanie unikalnych wartości rastra w narzędziach przetwarzania
<http://imhere-asia.com/blog/post/qgis-raster-layer-unique-values-count>

Autor tej funkcji: <http://imhere-asia.com/>
## Processing
### Funkcja: Nowy algorytm przesuwania linii
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy algorytm tworzenia buforów jednostronnych
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie wyboru metody w algorytmie upraszczania
Ta zmiana pozwala użytkownikom wybrać metodę podczas uruchamiania algorytmu upraszczania geometrii. Do wyboru są: dotychczasowy algorytm oparty na odległości (Douglas Peucker), algorytm oparty na powierzchni (Visvalingam) oraz przyciąganie do siatki.

W szczególności metoda Visvalingama zwykle daje uproszczenie korzystniejsze pod względem kartograficznym niż standardowe metody oparte na odległości.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Obsługa wyjściowych typów geometrii w modelach
Dane wejściowe algorytmów potomnych w modelu są teraz filtrowane tak, aby uwzględniać tylko te, które generują typy geometrii odpowiednie jako dane wejściowe innego algorytmu potomnego

Tę funkcję opracował Alexander Bruy
### Funkcja: Próg kąta w algorytmie wygładzania
Dodaj do QgsGeometry::smooth opcję pomijania wygładzania segmentów krótszych niż określony próg lub ostrych narożników o kącie przekraczającym wartość progową

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Lepsza obsługa wymiarów Z/M i geometrii krzywych
Znacznie więcej algorytmów uwzględnia teraz wartości Z/M i nie odrzuca tych informacji, a ponadto wiele algorytmów poprawnie zachowuje geometrie krzywoliniowe bez wymuszania ich segmentyzacji.
### Funkcja: Algorytmy analizy rastrów dodane do modułu Processing
Do modułu Processing dodano następujące algorytmy z wtyczki Analiza rastra:
- Ekspozycja
- Nachylenie
- Szorstkość
- Cieniowanie (hillshade)
- Relief

Teraz można używać tych algorytmów w skryptach, modelach i do przetwarzania wsadowego.

![obraz104](images/entries/f5980f4840b9c822e5a228ec03da59168cd9c5e9.png.400x300_q85_crop.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Nowy algorytm wyodrębniania określonych węzłów
Ten algorytm umożliwia wyodrębnianie określonych węzłów z geometrii. Można na przykład wyodrębnić pierwszy lub ostatni węzeł geometrii.

Algorytm przyjmuje rozdzieloną przecinkami listę indeksów węzłów do wyodrębnienia, np. 0 = pierwszy węzeł, 1 = drugi węzeł itd. Indeksy ujemne pozwalają wyodrębniać węzły od końca geometrii. Na przykład -1 = ostatni węzeł, -2 = przedostatni węzeł.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Udostępnienie statystyk strefowych z wtyczki Statystyki strefowe w panelu narzędzi
Tę funkcję opracował Alexander Bruy
### Funkcja: Dodanie algorytmu wykonywania poleceń SQL w SpatiaLite
Tę funkcję opracował Mathieu Pellerin
### Funkcja: Nowy algorytm wydłużania linii
Umożliwia wydłużanie linii o określoną odległość na ich początku i końcu

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy algorytm wyodrębniania według wyrażenia
Filtruje warstwę wejściową według wyrażenia

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie algorytmu importu do SpatiaLite
Tę funkcję opracował Mathieu Pellerin
### Funkcja: Algorytmy interpolacji
Udostępniono interpolację IDW i TIN z wtyczki Interpolacja w panelu narzędzi

W związku z tym usunięto wtyczkę Interpolacja

Tę funkcję opracował Alexander Bruy
### Funkcja: Nowy algorytm obliczania geometrii na podstawie wyrażenia
Ten algorytm aktualizuje istniejące geometrie (lub tworzy nowe geometrie) obiektów wejściowych za pomocą wyrażenia QGIS. Pozwala to na złożone modyfikacje geometrii, które mogą wykorzystywać pełną elastyczność silnika wyrażeń QGIS do modyfikowania i tworzenia geometrii obiektów wyjściowych.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Algorytm przyciągania geometrii do warstwy
Przeniesiono wtyczkę Geometry Snapper do narzędzi przetwarzania

Algorytm przyciągania geometrii umożliwia przyciąganie do innych typów warstw, obsługuje warstwy punktowe i liniowe

Algorytm przyciągania do warstwy przyjmuje parametr trybu. Dostępna jest nowa opcja preferowania przyciągania do najbliższego punktu na geometrii. Wcześniej preferowane było przyciąganie do węzłów, nawet jeśli węzeł znajdował się dalej od geometrii wejściowej niż segment. Nowa opcja pozwala przyciągać geometrie do najbliższego punktu, niezależnie od tego, czy jest to węzeł, czy punkt na segmencie.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy typ wejścia dla wyrażeń
Dodaje nowy typ wejścia przeznaczony do wprowadzania wyrażeń. Wejścia wyrażeń można powiązać z warstwą nadrzędną, aby kreator wyświetlał odpowiednie pola i zmienne warstwy.

Jest przeznaczony do stosowania wtedy, gdy algorytm wymaga właśnie wyrażenia, np. Zaznacz według wyrażenia i Wyodrębnij według wyrażenia.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: SplitWithLines
Zmień nazwę algorytmu SplitLinesWithLines na SplitWithLines. Przyjmuj również poligony jako dane wejściowe. Używaj do podziału tylko zaznaczonych linii (jeśli przetwarzanie jest ustawione na używanie wyłącznie zaznaczenia). Zapisuj komunikat w dzienniku przy próbie podziału geometrii wieloczęściowych. Zaktualizuj pomoc.

Tę funkcję opracował Bernhard Ströbl
### Funkcja: Algorytm wyznaczania bieguna niedostępności
Wprowadza algorytm przetwarzania do obliczania bieguna niedostępności powierzchni, czyli punktu w jej wnętrzu najbardziej oddalonego od jej granicy. Ta funkcja wykorzystuje algorytm \'polylabel\' (Vladimir Agafonkin, 2016), który stosuje podejście iteracyjne gwarantujące znalezienie rzeczywistego bieguna niedostępności w granicach określonej tolerancji. Mniejsze tolerancje wymagają większej liczby iteracji i wydłużają czas obliczeń.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Wyodrębnij według atrybutu umożliwia wyodrębnianie dla wartości null/notnull
Dodaje obsługę filtrowania według tego, czy wartość atrybutu jest null, czy nie jest null

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Algorytm tworzenia indeksu atrybutowego
Umożliwia utworzenie indeksu dla atrybutu w warstwie w celu przyspieszenia filtrowania według atrybutów

Obsługa zależy od dostawcy danych warstwy

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy algorytm \'usuń geometrie\'
Po prostu usuwa wszystkie geometrie z warstwy wejściowej i zwraca obiekty zawierające wyłącznie atrybuty

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy uniwersalny algorytm \'podstawowe statystyki dla pola\'
Zastępuje istniejące algorytmy \'Podstawowe statystyki dla pól liczbowych\' i \'Podstawowe statystyki dla pól tekstowych\' oraz dodaje obsługę pól daty/czasu/daty i czasu.

Jeden wspólny algorytm pozwala tworzyć bardziej elastyczne modele, w których typ pola może nie być z góry znany.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Przekształcenie wtyczki mapy cieplnej w algorytm przetwarzania
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy algorytm ortogonalizacji geometrii
Dodaje nowy algorytm, który próbuje tak zmienić kąty w geometriach, aby powstały kąty proste lub linie proste

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Algorytmy analizy sieci
dodano do modułu Przetwarzanie algorytmy najkrótszej drogi i obszaru obsługi

umożliwiają również obliczanie najkrótszej drogi od punktu do wszystkich punktów w warstwie lub od wszystkich punktów w warstwie do punktu końcowego. A także tworzenie obszarów obsługi dla wszystkich punktów w warstwie.

W rezultacie usunięto wtyczkę Roadgraph.

Tę funkcję opracował Alexander Bruy
### Funkcja: Eksport modeli przetwarzania do formatów PDF/SVG
Oprócz eksportowania modeli przetwarzania jako map bitowych można teraz eksportować je jako niezależne od rozdzielczości pliki PDF i SVG. Pozwala to eksportować modele w wysokiej rozdzielczości i osadzać je w publikowanych artykułach i książkach.

![obraz105](images/entries/0ad81df99f01b91d2421263ad35fdc4430c483e0.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Nowy algorytm opróżniania tabel
Nieodwracalnie usuwa wszystkie obiekty z tabeli\... używaj ostrożnie!

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodano opcję „obsługa nieprawidłowych obiektów”
Tę funkcję opracował Victor Olaya
### Funkcja: Algorytm naprawiania nieprawidłowych geometrii z użyciem natywnej implementacji makeValid()
Tę funkcję opracował Alexander Bruy
### Funkcja: Dodano wyszukiwanie w oknie dialogowym „Pobierz skrypty i modele”
Tę funkcję opracował Alexander Bruy
### Funkcja: Uniwersalny algorytm wyznaczania centroidów
Przerobiony algorytm wyznaczania centroidów, który obsługuje warstwy inne niż poligonowe

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Ulepszony algorytm „Wyodrębnij węzły”
Algorytm „Wyodrębnij węzły” zapisuje teraz indeks węzła, odległość wzdłuż linii i kąt w węźle

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy algorytm do translacji (przesuwania) punktów
Umożliwia przesuwanie geometrii o zadane przesunięcie x/y

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Ulepszone okno projektanta modeli przetwarzania
W tym wydaniu wiele uwagi poświęcono oknu projektanta modeli przetwarzania. Ulepszenia obejmują: - narzędzia zmiany powiększenia na pasku narzędzi okna - możliwość dostosowania położenia paneli wejść i algorytmów - panele mogą teraz unosić się nad oknem przetwarzania

![obraz106](images/entries/d7d74d9113516f51289380755f1862324c83feb5.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Nowy algorytm tworzenia raportu unikalnych wartości rastra
Do narzędzi przetwarzania dodano nowy algorytm, który zwraca liczbę wystąpień i powierzchnię każdej unikalnej wartości w danej warstwie rastrowej.

![obraz107](images/entries/096af77b050265c85d7ee203c2ab4d974b8be126.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Usunięcie dostawcy algorytmów TauDEM z podstawowego zestawu narzędzi przetwarzania
Usunęliśmy dostawcę algorytmów TauDEM z narzędzi przetwarzania.

![obraz108](images/entries/c48a25965a147b866502d10771bea3e831a4d28e.jpeg.400x300_q85_crop.webp)
### Funkcja: Pobieranie pliku z poziomu narzędzi przetwarzania
Pobierz plik z poziomu narzędzi przetwarzania. Odpytaj zdalne API, aby uzyskać plik geojson

Tę funkcję opracował [Etienne Trimaille](https://github.com/Gustry)
### Funkcja: Zoptymalizowany algorytm punktów wzdłuż geometrii
Obsługuje również geometrie poligonowe i geometrie o wartości null, a dla każdego punktu zapisuje kąt linii źródłowej wraz z odległością.

![obraz109](images/entries/9b24dc337e4896a8be9b0e651e32b3dc9cb11593.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Algorytm sortowania według wyrażenia
Ta funkcja została sfinansowana przez [DFAT/DMI](http://dfat.gov.au/pages/default.aspx)

Tę funkcję opracował [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Opcje projektu i programu
### Funkcja: Nowy format skompresowanego pliku projektu .qgz
Dawno temu na liście dyskusyjnej programistów rozmawialiśmy o kontenerze przechowującym plik xml i inne zasoby. Teraz jest to możliwe, choć nadal pozostaje opcjonalne. Funkcja pamięci zewnętrznej korzysta z tej możliwości, zapisując powiązaną bazę danych sqlite .qgd. Mamy nadzieję, że w kolejnych wersjach pojawi się obsługa osadzania innych zasobów, takich jak SVG, palety kolorów, źródła danych, obrazy itp\...

![obraz110](images/entries/b954811defffce51a7375ae24c640e0d1dcf88da.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [francuskie Ministerstwo Ekologii i Zrównoważonego Rozwoju](https://www.ecologique-solidaire.gouv.fr/)

Tę funkcję opracował [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Funkcja: Dodanie obsługi profili użytkowników
Wszystkie ustawienia użytkownika, wtyczki itp. są teraz wczytywane z lokalizacji danych aplikacji właściwej dla danej platformy, a nie z .qgis3/2. Ustawienia i wtyczki poszczególnych profili są teraz od siebie odizolowane.

Pozwala to korzystać z różnych konfiguracji środowiska pracy zależnie od potrzeb użytkownika, np. testowej, produkcyjnej, demonstracyjnej itp.

Menu profili umożliwia przełączanie się między profilami lub tworzenie nowych.

![obraz111](images/entries/82d90b2a02b84584279b5e2b75774631a0cd4a44.jpeg.400x300_q85_crop.webp)

Tę funkcję opracował [Nathan Woodrow](https://github.com/NathanW2)
## Przeglądarka
### Funkcja: Przeciąganie i upuszczanie warstw z widoku drzewa warstw do panelu przeglądarki
Ułatwia to np. zapisywanie warstw tymczasowych w PostGIS

Autorem tej funkcji jest Martin Dobias
### Funkcja: Usunięcie samodzielnej aplikacji Przeglądarka QGIS
Usunęliśmy samodzielną aplikację Przeglądarka QGIS, która była dostarczana z QGIS 2.x. Niewielu użytkowników z niej korzystało, a jej utrzymanie wymagało dodatkowych nakładów, których nie chcemy ponosić w bazie kodu wersji 3.0.
## Źródła danych
### Funkcja: Nowe ujednolicone okno dialogowe \'Dodaj warstwę\'
Teraz możesz używać jednego okna dialogowego do dodawania do QGIS danych w bardzo wielu różnych formatach.

![obraz114](images/entries/d81a5fba0df198b53ef60293ade556125499e5e8.png.400x300_q85_crop.webp)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: GeoPackage
- przetwarzanie domyślnie korzysta z pkg
- zapisz jako domyślnie korzysta z pkg
- tworzenie nowej warstwy domyślnie korzysta z pkg
- importowanie warstw w przeglądarce metodą przeciągnij i upuść

Tę funkcję opracował Alessandro Pasotti
### Funkcja: Obsługa wszystkich formatów rastrowych obsługiwanych przez GDAL w trybie zapisu w oknie dialogowym \'Zapisz jako\' dla warstw rastrowych
Tę funkcję opracował Nyall Dawson
### Funkcja: Obsługa geometrii Z/M u dostawców danych GPKG, SpatiaLite i warstw tymczasowych
U dostawców danych GPKG, SpatiaLite i warstw tymczasowych w QGIS dodano obsługę wymiaru Z i wartości M. W oknach dialogowych \"Utwórz nową warstwę\" dodano również opcję dodawania wymiarów Z i M

![obraz115](images/entries/63c518b689c749b106944c9d48826abba90887f0.jpg.400x300_q85_crop.webp)

Tę funkcję sfinansowała [grupa QWAT, http://www.imhere-asia.com/](http://www.qwat.org)

Tę funkcję opracowali Mathieu Pellerin, Alexander Bury, Paul Blottiere
### Funkcja: Obsługa ograniczeń unikalności i zakazu wartości NULL
Zaimplementowano automatyczne wykrywanie ograniczeń unikalności i zakazu wartości NULL po stronie dostawców danych postgres, SpatiaLite i ogr

Ograniczenia unikalności i zakazu wartości NULL po stronie klienta można ustawić w QGIS.

W formularzu atrybutów wymuszane są ograniczenia unikalności

Tę funkcję sfinansowało OpenGIS.ch

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Integracja z GeoNode
[GeoNode](http://geonode.org) to otwarty system zarządzania treścią geoprzestrzenną, który ułatwia publikowanie danych geoprzestrzennych w internecie. QGIS 3.0 zawiera nową funkcję, która pozwoli bardzo łatwo dodać instancję GeoNode do drzewa przeglądarki i dowolne warstwy z tej witryny do projektu jako WMS, WFS lub XYZ. Nie trzeba szukać adresów punktów końcowych WMS/WFS — QGIS zrobi wszystko za Ciebie. W przypadku warstw WMS i warstw kafelkowych XYZ zostanie użyty styl warstwy opublikowanej w GeoNode.

Jeśli instancja GeoNode korzysta z zaplecza QGIS Server zamiast GeoServer, możesz skopiować i wkleić style z serwera oraz zastosować je do lokalnej warstwy, aby warstwa WFS była renderowana dokładnie tak samo jak na serwerze (jak pokazano na zamieszczonej tu animacji GIF).

Dostępne są również wiązania Pythona, dzięki którym możesz dodawać warstwy GeoServer do QGIS ze swoich wtyczek. Jeśli chcesz uruchomić własną instancję GeoNode z zapleczem QGIS Server, zajrzyj na [tę stronę](https://github.com/kartoza/kartoza-rancher-catalogue/blob/master/README.md), gdzie znajdziesz szczegóły, jak to zrobić przy użyciu narzędzi docker i rancher.

![obraz116](images/entries/8f23a63a25a4ad14c8a35ccf52029aa8f8c96379.gif)

Tę funkcję sfinansował [Bank Światowy/GFDRR](https://www.gfdrr.org)

Tę funkcję opracowała firma [Kartoza](http://kartoza.com)
### Funkcja: Wykrywanie wartości domyślnych zapisanych jako literały dla dostawcy danych SpatiaLite
Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Obsługa tworzenia indeksów atrybutowych przez dostawcę danych SpatiaLite
Umożliwia tworzenie indeksów atrybutowych dla warstw SpatiaLite

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie obsługi tablic
Obsługiwane przez postgres i SpatiaLite

Tę funkcję opracował Patrick Valsecchi
### Funkcja: Obsługa HStore w dostawcy danych PostGIS
### Funkcja: Dodanie automatycznego wykrywania relacji dla PostgresQL
Tę funkcję opracował Patrick Valsecchi
### Funkcja: Zależności danych między warstwami
Umożliwia to deklarowanie zależności danych między warstwami. Zależność danych występuje wtedy, gdy zmiana danych w jednej warstwie może spowodować zmianę danych w innych warstwach bez bezpośredniej ingerencji użytkownika. Dzieje się tak na przykład wtedy, gdy geometria jednej warstwy jest aktualizowana przez wyzwalacz bazy danych po zmianie geometrii innej warstwy.

Tę funkcję opracował Hugo Mercier
### Funkcja: Eksport dxf: obsługa reprojekcji
Tę funkcję opracował Juergen E. Fischer
### Funkcja: Wczytywanie/zapisywanie stylu w bazie danych dla GPKG i SpatiaLite
Tę funkcję opracował Even Rouault
### Funkcja: Usprawniona obsługa wartości domyślnych
Usprawnienie obsługi wartości domyślnych (w tym klauzul wartości domyślnych dostawcy danych, wartości domyślnych podanych jako literały oraz wartości domyślnych wyznaczanych przez wyrażenia QGIS) oraz automatyczna obsługa ograniczeń unikalności wartości w warstwach

Wszystkie pola z ograniczeniem unikalności wartości będą miały zagwarantowaną wartość unikalną w obrębie danego pola.

Oznacza to również, że po niektórych operacjach edycji (np. kopiowaniu i wklejaniu, dzieleniu obiektów itp.) atrybuty będą teraz przyjmować swoje wartości domyślne, jeśli mają one zastosowanie.

Tę funkcję sfinansowali kanton Zug i projekt QGEP

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
## QGIS Server
### Funkcja: Gruntowna przebudowa QGIS Server
Jak być może wiecie, QGIS przechodzi na nową wersję główną (tak!). Było to konieczne ze względu na potrzebę przejścia na python 3 i QT5, ale także dlatego, że musieliśmy w kilku miejscach wprowadzić niezgodne wstecz zmiany w API QGIS. (<http://blog.qgis.org/2016/02/10/qgis-3-0-plans/>)

Rok temu mały troll ze Szwajcarii zaalarmował nas, że kod serwera pilnie potrzebuje troski. Rzeczywiście, niektóre stare metody QGIS Server blokowały zmiany w API. Krótko mówiąc, QGIS Server ponownie parsował plik projektu qgs na swój własny sposób, tworząc zależności od części QGIS, które musieliśmy usunąć.

Ponieważ wydzielenie kodu serwera nie wchodziło w grę, musieliśmy poddać go refaktoryzacji. Zaangażowane strony postanowiły wziąć udział w sprincie programistycznym w Lyonie we Francji, aby podzielić się swoimi wizjami, zaplanować prace i ostatecznie zrealizować wszystkie poniższe zmiany:

Refaktoryzacja na wyższym poziomie

Wszystkie usługi (WMS GetMap, WFS GetFeature, GetLegendGraphics, WCS, GetPrint itd.) zostały przepisane. Niektóre, jak WMS, przepisano w całości. Brawa dla programistów!

Nowe funkcje
- Wielowątkowe renderowanie, tak jak w wersji desktopowej
- Nowa opcja pozwalająca zaufać metadanym warstw i dzięki temu przyspieszyć wczytywanie projektu
- Obsługa WFS 1.1 <https://github.com/qgis/QGIS/pull/5297>
- Pełne wiązania API serwera dla Pythona
- Usługi serwera jako wtyczki, podobnie jak dostawcy

Dogłębne, złożone i niewdzięczne zadania
- Usuń wszystkie wywołania singletonów
- Usuń wszystkie zależności od starego parsera plików projektu QGIS
- Zminimalizuj zależności od biblioteki GUI. Ponieważ czcionki są niezbędne do renderowania map, całkowite usunięcie tych zależności nie było możliwe.

Zadania związane z infrastrukturą
- Zbuduj platformę do testowania zgodności ze standardami OGC i połącz ją z platformą ciągłej integracji. Raporty zgodności są teraz przesyłane do tests.qgis.org
- Dodaj testy jednostkowe \... i jeszcze więcej testów jednostkowych
- Poddaj QGIS Server testom obciążeniowym pod kątem luk w zabezpieczeniach (wstrzykiwania SQL i innych złośliwych ataków)
- Rozpocznij profilowanie i testy porównawcze wydajności. Ukończenie tych prac nadal wymaga nieco uwagi - i finansowania

Prezentację przedstawiono w lipcu na FOSS4G-EU.

Tę funkcję sfinansowali darczyńcy QGIS.ORG
### Funkcja: Możliwość segmentacji geometrii w informacji o obiekcie na serwerze
Wiele klientów internetowych nie potrafi wyświetlać łuków kołowych w geometriach. Aby umożliwić takim klientom wyświetlanie geometrii obiektu (np. w celu jego wyróżnienia), wprowadzono nową opcję QGIS Server ustawianą dla każdego projektu (menu \"Projekt\" -\> \"Właściwości projektu\" -\> \"QGIS Server\"), która pozwala aproksymować geometrię odcinkami przed wysłaniem jej do klienta w odpowiedzi GetFeatureInfo.

![obraz117](images/entries/c6e36e36b5dc6fb0f5534ef11cb773781db4bf8c.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [kanton Zug](https://geo.zg.ch/)

Tę funkcję opracował [Marco Hugentobler](https://www.sourcepole.ch/)
## Wtyczki
### Funkcja: Usunięcie statusu „zaufana” z menedżera wtyczek
<https://github.com/qgis/QGIS/pull/5272>
### Funkcja: Edycja offline: Dodanie flagi umożliwiającej kopiowanie tylko zaznaczonych obiektów
Rozszerza to możliwości edycji offline o pracę wyłącznie na podzbiorze obiektów dużych warstw

Tę funkcję sfinansowała firma DB Fahrwegdienste GmbH

Tę funkcję opracował Matthias Kuhn
### Funkcja: Przeniesienie GDALTools do modułu Przetwarzanie
Wtyczka GDALTools została usunięta.

Wszystkie funkcje dostępne wcześniej we wtyczce GDALTools przeniesiono do modułu Przetwarzanie QGIS, co pozwala używać tych narzędzi w skryptach i modelach oraz uruchamiać je w trybie wsadowym. Ponadto dodaliśmy do algorytmów nowe parametry wprowadzone w najnowszych wersjach GDAL i ogólnie poprawiliśmy interfejs oraz wygodę obsługi, udostępniając niektóre zaawansowane parametry, takie jak ustawienia tworzenia, ustawienia wartości NODATA itp.

![obraz118](images/entries/ee1c51737225b6dac80a044f272319534fee2832.png.400x300_q85_crop.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Możliwość instalowania wtyczek z lokalnych pakietów ZIP
Teraz łatwiej jest instalować wtyczki ręcznie, bez konieczności samodzielnego rozpakowywania ich w katalogu profilu użytkownika.

![obraz119](images/entries/b0311613cf73564f4dc104772abfab551c391dad.jpg.400x300_q85_crop.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Wtyczki mogą udostępniać własną pomoc w oknie wyrażeń
Wtyczki udostępniające wyrażenia mogą dodawać własną pomoc utworzoną z ciągów znaków HTML.

![obraz120](images/entries/ef610ef1efd507e9bf0ee905d8f8d24a40c753e5.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [DFAT/DMI](http://dfat.gov.au)

Tę funkcję opracował [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Programowalność
### Funkcja: Aktualizacje klas geometrii
Klasy geometrii w QGIS zostały gruntownie przebudowane. Zmieniono nazwy starych klas (zgodnie z poniższą tabelą). Nowe klasy geometrii będą poprawnie zachowywać atrybuty Z i M, jeśli są obecne.

Odsyłacze [https://github.com/qgis/qgis3.0\\\_api/issues/11](https://github.com/qgis/qgis3.0\_api/issues/11)

Przywraca to wreszcie spójność nazewnictwa w API geometrii
### Zmiany nazw
| QGIS 2 | QGIS 3 |
| --- | --- |
| QgsPolygon | QgsPolygonXY |
| QgsMultiPoint | QgsMultiPointXY |
| QgsMultiPolyline | QgsMultiPolylineXY |
| QgsMultiPolygon | QgsMultiPolygonXY |
| QgsPolygonV2 | QgsPolygon |
| QgsMultiPointV2 | QgsMultiPoint |
| QgsMultiPolylineV2 | QgsMultiPolyline |
| QgsMultiPolygonV2 | QgsMultiPolygon |

Zobacz także <https://github.com/qgis/QGIS/pull/5491>

Tę funkcję opracowali Matthias, Nyall i inni
### Funkcja: Menedżer zadań
Wprowadzono infrastrukturę do tworzenia zadań działających w tle, obsługiwanych za pośrednictwem centralnego menedżera

Dodano nowe klasy: - QgsTask. Interfejs dla długotrwałych zadań działających w tle - QgsTaskManager. Obsługuje grupy zadań - dostępny również jako składowa QgsApplication do śledzenia zadań w całej aplikacji

Dodano prostą metodę Pythona QgsTask.fromFunction do tworzenia zadań na podstawie funkcji bez konieczności tworzenia podklasy QgsTask

Obsługa zadań zależnych

Anulowanie zadania, od którego zależą inne zadania, powoduje również anulowanie wszystkich tych zadań.

Dodano w menedżerze zadań obsługę warstw, od których zależą zadania

Jeśli warstwy, od których zależy zadanie, mają zostać usunięte, zadanie zostanie automatycznie anulowane

Zadania QgsTask mogą mieć podzadania

Zadanie QgsTask może teraz mieć podzadania QgsTask przypisane przez wywołanie QgsTask::addSubTask. Podzadania mogą mieć własny zestaw zadań zależnych.

Podzadania nie są widoczne dla użytkowników, którzy widzą jedynie ogólny postęp i stan zadania nadrzędnego.

Umożliwia to tworzenie zadań złożonych z wielu mniejszych zadań składowych. Menedżer zadań nadal będzie obsługiwał uruchamianie i planowanie podzadań, dzięki czemu na przykład podzadania mogą być wykonywane równolegle (jeśli pozwalają na to ich zależności).

Podzadania mogą mieć własne podzadania.

Ta zmiana ma umożliwić bezpośrednie odwzorowanie koncepcji algorytmów i algorytmów modelarza stosowanej w przetwarzaniu w architekturze menedżera zadań.

Tę funkcję sfinansowano w ramach programu grantowego QGIS

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Nowość: API umożliwiające przeciąganie i upuszczanie niestandardowych elementów przeglądarki
Implementacje QgsDataItem mogą udostępniać hasDragEnabled(), mimeUri() oraz implementację QgsCustomDropHandler do obsługi upuszczania niestandardowych elementów.

Autorem tej funkcji jest Martin Dobias

{{<content-end >}}
