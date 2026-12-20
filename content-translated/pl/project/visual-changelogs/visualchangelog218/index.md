---
HasBanner: false
draft: false
releaseDate: '2016-10-21'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 2.18
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 2.18{#changelog218 }
![obraz1](images/projects/ac3b0a08203e87505a823b0d8a0895d44489f916.png)

Data wydania: 2016-10-21

To ostatnie wydanie z serii 2.x. Bieżącym wydaniem z długoterminowym wsparciem (LTR) pozostaje wersja 2.14.x. To wydanie wprowadza stopniowe ulepszenia względem poprzedniego wydania. Większość prac koncentruje się obecnie na rozwoju QGIS 3.0 — naszego wydania nowej generacji, planowanego na koniec pierwszego kwartału 2017.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek w ramach wolontariatu (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Wam do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na [qgis.org](https://qgis.org) i pomóż nam!

QGIS jest wspierany przez darczyńców i sponsorów. Aktualną listę darczyńców, którzy wsparli projekt większymi i mniejszymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, szczegóły znajdziesz na [naszej stronie poświęconej sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsorowanie QGIS pomaga nam finansować odbywające się co pół roku spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Sponsorzy QGIS w wersji 2.18.0
Corocznie otrzymujemy również wsparcie od różnych organizacji które doceniają naszą pracę i chcą umożliwić dalsze rozwijanie projektu. Poniżej znajduje się lista sponsorów którym serdecznie dziękujemy!

{{<fund type="changelog" relativeImgPath=true >}}
## General
### Funkcja: Automatyczne linki w wynikach identyfikacji
Wszystkie linki `http` i `mailto` w wartościach atrybutów będą teraz automatycznie przekształcane w klikalne linki w panelu wyników identyfikacji.

![obraz58](images/entries/eab95eb0acb92a68edeee71a13ea23d77b88d307.png.400x300_q85_crop.webp)

Tę funkcję opracował [Sandro Mani (Sourcepole)](https://sourcepole.ch/)
### Funkcja: Obsługa suwaków w oknie dialogowym koloru za pomocą rolki myszy
W QGIS 2.18 możesz teraz obracać rolkę myszy nad dowolnym suwakiem w oknie dialogowym próbnika kolorów, aby zwiększać wartość małymi krokami. To wygodny sposób na drobne korekty składowych koloru.

![obraz59](images/entries/ab472e2c8270ba64bee64bbbf8c9f5104edc79de.gif)

Tę funkcję sfinansował [Nyall Dawson (North Road)](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Dodawanie własnych schematów kolorów do rozwijanego menu przycisku koloru
QGIS 2.18 umożliwia użytkownikom określenie, czy utworzony przez nich schemat kolorów ma się pojawiać w rozwijanych menu przycisków koloru. To ustawienie jest dostępne w oknie dialogowym próbnika kolorów, na zakładce list. Wystarczy dodać nowy schemat kolorów, a następnie w menu schematu zaznaczyć nową opcję \"pokaż w przyciskach\". To wygodny skrót, jeśli masz zestawy często używanych palet i chcesz mieć do nich natychmiastowy dostęp z menu kolorów.

![obraz60](images/entries/9453954d199c4950d7aecf153b6d5e53f820ff19.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Styl
### Funkcja: Próbnik kolorów jest teraz osadzony w panelu stylu warstwy
W QGIS 2.18 kliknięcie przycisku koloru w panelu stylu warstwy powoduje otwarcie okna dialogowego próbnika kolorów w samym panelu stylu, a nie w osobnym oknie dialogowym. Pozwala to na interaktywną zmianę kolorów z natychmiastowym podglądem wyniku.

![obraz42](images/entries/3af7533f5148810d0c26a221d7acdccaf1d7a835.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Etykietowanie
### Funkcja: Obsługa listy zamian przy etykietowaniu
Dodaje możliwość określenia listy zamian stosowanych w tekście etykiet, np. skracania określeń rodzajów ulic.

Użytkownicy mogą eksportować i importować listy zamian, aby łatwiej wykorzystywać je ponownie i udostępniać.

![obraz43](images/entries/a73aec5fad4c5e39800e462bbac6dd2597f98cba.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszony algorytm rozmieszczania etykiet linii
Tryb równoległego etykietowania warstw liniowych został znacząco poprawiony dzięki nowemu algorytmowi, który unika umieszczania etykiet na poszarpanych fragmentach geometrii obiektów.

![obraz44](images/entries/5b77d12263e0dabfb0649f27d92188613796f409.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Etykietowanie poligonów za pomocą zakrzywionych etykiet wzdłuż obwodu
Dodano nowy tryb etykietowania poligonów, w którym zakrzywione etykiety są umieszczane wzdłuż obwodu poligonu.

![obraz45](images/entries/c7a28cf09a0f1646210faaae85a56c2209ee15e9.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Renderowanie
### Funkcja: Podgląd kafelków rastrowych (warstwy WMTS i XYZ)
W poprzednich wersjach QGIS użytkownicy musieli czekać na zakończenie pobierania wszystkich kafelków warstwy, aby zobaczyć wynikową mapę. Teraz ten problem został rozwiązany: kafelki pojawiają się w obszarze mapy natychmiast po pobraniu, co poprawia komfort pracy, znacznie skracając czas oczekiwania na wyświetlenie czegokolwiek. Ponadto wcześniej pobrane kafelki o niższej lub wyższej rozdzielczości mogą być używane do podglądu w obszarach, dla których nie pobrano jeszcze kafelków o właściwej rozdzielczości.

![obraz46](images/entries/007bf6d09a1f67e0c0c4ee71d48081185c0c5c84.gif)

Tę funkcję sfinansowało [Land Information New Zealand](http://www.linz.govt.nz/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
### Funkcja: Możliwość anulowania renderowania rastrów (warstwy WMS, WMTS, WCS i XYZ)
To ulepszenie poprawia komfort pracy z warstwami rastrowymi pochodzącymi ze zdalnych serwerów. Wcześniej trzeba było czekać na zakończenie pobierania, aby ponownie zmienić skalę lub przesunąć mapę, ponieważ w tym czasie interfejs użytkownika nie reagował. Teraz ten problem został rozwiązany dzięki możliwości anulowania renderowania warstw rastrowych w dowolnym momencie.

Tę funkcję sfinansowało [Land Information New Zealand](http://www.linz.govt.nz/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## Zarządzanie danymi
### Funkcja: Dodanie opcji kopiowania tylko zaznaczonych obiektów
Wtyczka edycji offline jest domyślną wtyczką dostarczaną z QGIS i pozwala udostępnić zdalny zestaw danych (np. z bazy danych) do pracy offline, edytować go w terenie, a następnie ponownie zsynchronizować po powrocie do biura. Ta zmiana rozszerza możliwości edycji offline o pracę tylko na podzbiorze danych z dużych warstw.

![obraz47](images/entries/ec977674f356d5376d19be49534818a4cc830c64.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma DB Fahrwegdienste GmbH

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
## Formularze i widżety
### Funkcja: Sterowanie etykietami poszczególnych widżetów edycji
Umożliwia sterowanie etykietami poszczególnych widżetów edycji w formularzu. W projektancie typu „przeciągnij i upuść” dwukrotne kliknięcie elementu pozwala określić dla każdego elementu osobno, czy jego etykieta ma być wyświetlana.

Ponadto można ustawić, czy przyciski łączenia i rozłączania mają być wyświetlane w widżecie odwołania do relacji. Ich ukrycie jest przydatne w relacjach 1:n, w których element potomny nie może istnieć bez elementów nadrzędnych.

![obraz48](images/entries/6d827c6b286f137ec9de1d97a15c745764494d0a.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [jednostka ds. GIS kantonu Zug](http://geo.zg.ch/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funkcja: Warunkowa widoczność zakładek i ramek grup
Dodano nową opcję konfiguracji, która pozwala warunkowo wyświetlać lub ukrywać zakładki i ramki grupujące w formularzach tworzonych metodą „przeciągnij i upuść”.

Konfiguracja odbywa się przez dwukrotne kliknięcie w drzewie projektanta w interfejsie konfiguracji pól.

Można wprowadzić wyrażenie sterujące widocznością. Wyrażenie będzie obliczane ponownie przy każdej zmianie wartości w formularzu, a zakładka lub ramka grupująca będzie odpowiednio wyświetlana lub ukrywana.

![obraz49](images/entries/8adda1d639ba9b46b15f8a70b38c6cfd407d2515.png.400x300_q85_crop.webp)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funkcja: Domyślne wartości pól po stronie klienta
Umożliwia ustawienie dla pola warstwy wektorowej wyrażenia służącego do obliczania domyślnej wartości tego pola. Wyrażenia wartości domyślnych mogą wykorzystywać właściwości obiektu istniejące w chwili wywołania, takie jak zwektoryzowane geometrie. W wyrażeniach wartości domyślnych można również używać zmiennych wyrażeń, co ułatwia wstawianie np. nazwy użytkownika, bieżącej daty i godziny, ścieżki projektu itp.

![obraz50](images/entries/49a9d8a5c38f04d96cf37ad190a97dd4dc4b5025.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma DB Fahrwegdienste GmbH

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Wydruki map
### Funkcja: Strzałki północy wskazujące północ geograficzną
QGIS 2.18 dodaje możliwość ustawiania strzałek północy w kompozytorze wydruków tak, aby wskazywały północ geograficzną. Wcześniej wszystkie strzałki wskazywały północ siatki, co nie sprawdza się w regionach polarnych ani w odwzorowaniach, w których północ nie znajduje się u góry (takich jak niektóre układy odwzorowawcze stosowane w Republice Południowej Afryki). Teraz można wybrać, czy strzałki mają wskazywać północ siatki, czy północ geograficzną. Dostępny jest również opcjonalny kąt przesunięcia, który pozwala określić zbieżność siatki tak, aby strzałki wskazywały północ magnetyczną!

![obraz51](images/entries/b36b83066c2361e4a9647ee830b55b01a04ce4c5.png.400x300_q85_crop.webp)

Tę funkcję sfinansowano w ramach [projektu Quantarctica Norweskiego Instytutu Polarnego](http://quantarctica.npolar.no)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Processing
### Funkcja: Algorytm „Punkt na powierzchni”
Ten nowy algorytm jest podobny do algorytmu centroidów, ale podczas gdy centroid może znaleźć się poza odpowiadającym mu obiektem, algorytm \'Punkt na powierzchni\' gwarantuje utworzenie punktu wewnątrz odpowiedniego obiektu poligonowego (lub na odpowiednim obiekcie liniowym w przypadku warstw liniowych).

![obraz52](images/entries/133a854441e2ade7bec91a48e9a1f1d4b1d012ac.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytm przetwarzania „Agreguj” obsługuje wiele pól
Algorytm „Agreguj” pozwala teraz agregować obiekty na podstawie wartości więcej niż jednego pola. W poprzednich wersjach QGIS agregacja mogła grupować obiekty tylko według wartości jednego pola.

![obraz53](images/entries/a75b372f431c98592bdaccbc0bf4e90654969fa2.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zoptymalizowany algorytm przetwarzania „Przytnij”
Algorytm przetwarzania „Przytnij” został zoptymalizowany pod kątem typowych zastosowań, co znacznie przyspieszyło operacje przycinania. Na przykład:

**Przycinanie warstwy dróg zawierającej 1 milion linii za pomocą 2 poligonów**

| **Wcześniejsze wersje:** 5 min 30 sekund | **QGIS 2.18:** 10 sekund

**Przycinanie warstwy zawierającej 5 milionów punktów adresowych za pomocą 2 poligonów**

| **Wcześniejsze wersje:** 50 minut | **QGIS 2.18:** 30 sekund

![obraz54](images/entries/f975cb641b319e952264dc1e706deafdfd2b7496.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytm wyznaczania prostokątów ograniczających
Ten nowy algorytm wyznacza prostokąt ograniczający (obwiednię) każdego obiektu w warstwie wejściowej.

![obraz55](images/entries/398557f0cfe897a227fea70ceef700f9ab048e2d.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytm złączania połączonych linii
Ten algorytm złącza wszystkie połączone części geometrii wieloliniowych (MultiLineString) w pojedyncze geometrie liniowe (LineString). Jeśli jakieś części wejściowych geometrii wieloliniowych nie są ze sobą połączone, wynikowa geometria będzie wielolinią zawierającą wszystkie linie, które udało się złączyć, oraz wszystkie niepołączone części linii.

![obraz56](images/entries/7ebf10a71a1c3f28d48a2c19f7ad1f08ca75bf80.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytm wyznaczania granicy geometrii
Ten nowy algorytm zwraca domknięcie granicy kombinatorycznej geometrii wejściowych (tj. granicę topologiczną geometrii). Na przykład granica geometrii poligonowej będzie się składać z linii odpowiadających poszczególnym pierścieniom poligonu, a granica geometrii liniowej — z punktu początkowego i końcowego linii. Ten algorytm można stosować tylko do warstw poligonowych lub liniowych.

![obraz57](images/entries/907b7b5c36af36547f10f33f65e9655a5cbe5a67.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Źródła danych
### Funkcja: Natywna obsługa warstw kafelków XYZ
Kafelki rastrowe w formacie XYZ są teraz natywnie obsługiwane przez dostawców danych WMS, co pozwala użytkownikom wyświetlać podkłady mapowe z innych źródeł bez konieczności korzystania z zewnętrznych wtyczek, takich jak QuickMapServices czy OpenLayers.

Aby dodać połączenia z warstwami XYZ, wystarczy otworzyć panel przeglądarki, znaleźć pozycję \"Serwer kafelków (XYZ)\" i kliknąć ją prawym przyciskiem myszy, aby wyświetlić menu kontekstowe z poleceniem \"Nowe połączenie\". Pojawi się prośba o podanie adresu URL, w którym `{x}`, `{y}`, `{z}` będą zastępowane rzeczywistymi numerami kafelków zgodnie z bieżącym widokiem mapy. Na przykład, aby dodać podkład mapowy OpenStreetMap, można użyć tego adresu URL: `http://c.tile.openstreetmap.org/{z}/{x}/{y}.png`

Dostawca danych obsługuje również kodowanie numerów kafelków XYZ do postaci \"quadkeys\" używanych przez Bing. Wystarczy użyć `{q}` zamiast `{x}`, `{y}` i `{z}` w adresie URL.

![obraz61](images/entries/f69a3601e9201e38f9a561d40807512035da2298.gif)

Tę funkcję sfinansowało [Lutra Consulting](http://www.lutraconsulting.co.uk/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## QGIS Server
### Funkcja: Możliwość segmentacji geometrii w informacji o obiekcie na serwerze
Jest to niezbędne, gdy geometrie zawierają krzywe (CircularArc, CompoundCurve, CurvePolygon), a klient internetowy (np. QGIS Web Client) nie obsługuje wyświetlania tych typów geometrii.

Tę funkcję można włączyć na zakładce \"Serwer OWS\" w oknie dialogowym \"Właściwości projektu\".

![obraz62](images/entries/f4b9cf3ba10669b933eb3f3a5c401f675ad76533.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Marco Hugentobler (Sourcepole)](http://www.sourcepole.ch/)
## Wtyczki
### Funkcja: DB Manager: Dodanie możliwości aktualizacji warstwy SQL
Dzięki tej funkcji użytkownik może zaktualizować źródło danych warstwy, jeśli jest ono oparte na zapytaniu SQL.

Tę funkcję sfinansował [Ifremer](http://wwz.ifremer.fr)

Tę funkcję opracowała firma [3Liz](http://3liz.com)
## Programowalność
### Funkcja: Udostępnienie funkcji referencji liniowej GEOS w QgsGeometry
Dodano nową funkcję `QgsGeometry::lineLocatePoint()` do pobierania odległości mierzonej wzdłuż linii do miejsca na niej położonego najbliżej danego punktu.

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Nowość: Nowe klasy PyQGIS w wersji 2.18
### Nowe klasy rdzenia
- [QgsAnnotation](https://qgis.org/api/classQgsAnnotation.html) - interfejs dla elementów adnotacji rysowanych na mapie
- [QgsFeedback](https://qgis.org/api/classQgsFeedback.html) - klasa bazowa dla obiektów informacji zwrotnej służących do anulowania operacji wykonywanych w wątku roboczym
- [QgsOptionalExpression](https://qgis.org/api/classQgsOptionalExpression.html) - wyrażenie z dodatkową flagą włączenia

### Nowe klasy GUI, widżety wielokrotnego użytku
- [QgsExpressionLineEdit](https://qgis.org/api/classQgsExpressionLineEdit.html) - zawiera jednowierszowe pole edycji do wprowadzania wyrażeń oraz przycisk otwierający okno dialogowe tworzenia wyrażeń. Ten widżet jest przeznaczony do stosowania tam, gdzie żadne pola warstwy nie są dostępne do użycia w wyrażeniu, a miejsce jest ograniczone.
- [QgsTabWidget](https://qgis.org/api/classQgsTabWidget.html) - podobny do QTabWidget, ale z dodatkowymi metodami do tymczasowego ukrywania/pokazywania zakładek

## Nowość: Nowe funkcje wyrażeń
QGIS 2.18 wprowadza kilka nowych funkcji wyrażeń, w tym funkcje interpolacji kąta/odległości.
- `line_merge`: łączy geometrię typu wielolinia w połączone linie
- `boundary`: zwraca granicę topologiczną geometrii, tj. w przypadku poligonów jest to wielolinia reprezentująca pierścienie poligonu
- `angle_at_vertex`: zwraca średni kąt (kąt dwusiecznej) geometrii w wierzchołku o podanym indeksie
- `distance_to_vertex`: zwraca odległość wzdłuż geometrii do wierzchołka o podanym indeksie
- `line_interpolate_angle`: oblicza kąt kierunku równoległego do geometrii w podanej odległości wzdłuż niej
- `line_interpolate_point`: zwraca punkt na linii w podanej odległości
- `line_locate_point`: zwraca odległość wzdłuż linii do miejsca na niej położonego najbliżej wskazanego punktu

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)

{{<content-end >}}
