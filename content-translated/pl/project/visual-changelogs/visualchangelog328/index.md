---
HasBanner: false
draft: false
releaseDate: '2022-10-21'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 3.28
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 3.28{#changelog328 }
![obraz1](images/projects/19a3cf4af4fcad7ecec62560b72067b903097054.png)

Data wydania: 2022-10-21

QGIS 3.28 Firenze wprowadza liczne aktualizacje funkcji, zmiany w obsłudze programu, usprawnienia ułatwiające korzystanie z niego oraz lepszą integrację z różnymi usługami własnościowymi i systemami zaplecza danych. Ma również udostępnić w wydaniu z długoterminowym wsparciem długo wyczekiwane funkcje z poprzednich wydań, zgodnie z [planem rozwoju QGIS](https://www.qgis.org/en/site/getinvolved/development/roadmap.html).

Ekran powitalny przedstawia rzadką i niezwykłą mapę Firenze, czyli Florencji we Włoszech, autorstwa Giuseppe Moliniego z 1847 roku. Pierwowzór tej wspaniale rytowanej mapy narysował w 1731 roku florencki architekt Ferdinando Ruggieri. Mapa jest zorientowana na południe i obejmuje dawne, otoczone murami centrum Florencji, rozciągające się po obu stronach rzeki Arno. W prawym górnym kwadrancie widnieje lilia — symbol Florencji. Choć mapę wydrukowano w 1847 roku, wykonano ją w stylu XVII-wiecznym techniką miedziorytu na grubym papierze żeberkowanym. Florencja w 1847 roku stała u progu przemian politycznych. Rok po powstaniu tej rzadkiej mapy wielki książę Toskanii, w odpowiedzi na demonstracje polityczne w całej Florencji, nadał Toskanii jej pierwszą konstytucję.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć film z najważniejszymi nowościami w serwisie YouTube pod adresem <https://youtu.be/IEkOhQezQMk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/IEkOhQezQMk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Chcemy również serdecznie podziękować programistom, autorom dokumentacji, testerom i wielu innym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstawać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na rzecz projektu duże i małe kwoty, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą stronę dla członków wspierających, aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — wszystkim naszym sponsorom bardzo dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Zmiany naruszające kompatybilność
### Funkcja: Rezygnacja ze zgodności wstecznej symbolizacji projektów z QGIS 3.16 i starszymi wersjami
Poprzednie wydania QGIS zapisywały w strukturze XML plików projektów znaczną liczbę obiektów zapewniających zgodność wsteczną symbolizacji, aby umożliwić otwieranie plików projektów w QGIS 3.16 i starszych wersjach. W przyszłych wydaniach zrezygnowano z tej zgodności, co znacznie optymalizuje strukturę pliku projektu.
## Czas
### Funkcja: Dodanie obsługi warstw WMTS z wymiarem TIME w menedżerze czasowym
To usprawnienie udostępnia wszystkie wymiary \"time\" WMTS mechanizmom obsługi czasu, umożliwiając między innymi animowanie tych warstw i sterowanie nimi za pomocą kontrolera czasowego.

Gdy wykryjemy wymiar czasowy w warstwie WMTS, nie udostępniamy go już w taki sam sposób jak pozostałych wymiarów niezwiązanych z czasem. Panel przeglądarki nie wyświetla wartości tego wymiaru, a dodawanie warstwy przez Menedżer źródeł danych nie wymaga już od użytkownika wyboru jednej z dostępnych wartości czasu. Zamiast tego warstwy te są oznaczane nową ikoną \"warstwy rastrowej z obsługą czasu\" i dodawane do projektu bez określania wartości czasu przez użytkownika.

Podobnie jak warstwa WMS(T), warstwa WMTS z włączonym wymiarem czasowym po dodaniu do projektu domyślnie działa w \"automatycznym\" trybie czasowym, co oznacza, że domyślnie podąża za bieżącym zakresem czasu kontrolera czasowego. Użytkownik może następnie wybrać wyświetlanie określonej, stałej wartości czasu dla warstwy na stronie jej właściwości czasowych, odznaczając \"Dynamiczne sterowanie czasowe\" i wybierając konkretny dostępny zakres czasu w opcji \"Predefiniowana data\".

Powinno to ujednolicić obsługę, tak aby korzystanie z warstw WMTS z obsługą czasu było zasadniczo identyczne jak korzystanie z warstw WMS(T).

![obraz3](images/entries/8f0a6c8e4850886732633ab76d5873dffd7746c4.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Narzędzia mapy
### Funkcja: Możliwość zaznaczania obiektów w warstwach kafelków wektorowych
Dodano obsługę zaznaczania obiektów z warstw kafelków wektorowych, co pozwala użytkownikom interaktywnie zaznaczać obiekty z tych źródeł za pomocą standardowych narzędzi zaznaczania na mapie.

Gdy w warstwie kafelków wektorowych są zaznaczone obiekty, użytkownik może:
- Skopiować obiekty i wkleić je do innych warstw lub do warstwy tymczasowej
- Użyć innych narzędzi działających na zaznaczeniu (niezwiązanych z edycją), takich jak \"powiększ do zaznaczonych obiektów\"/\"przesuń do zaznaczonych obiektów\"

Obiekty można zaznaczać za pomocą dowolnego interaktywnego narzędzia zaznaczania na mapie, np. prostokątem, odręcznie, poligonem lub promieniem. Działają również wszystkie skróty służące do dodawania do zaznaczenia, odejmowania od niego i wyznaczania części wspólnej zaznaczeń w warstwach wektorowych.

Zaznaczanie obiektów odbywa się na poziomie powiększenia kafelków odpowiadającym bieżącemu widokowi mapy, a obiekty zaznaczone na tym poziomie pozostają zaznaczone nawet wtedy, gdy użytkownik zmieni skalę mapy na inny poziom powiększenia kafelków wektorowych. Oznacza to, że użytkownik może przybliżyć mapę i zaznaczyć mały/ szczegółowy obiekt, a następnie oddalić mapę i nadal widzieć na niej zaznaczony obiekt.

Tę funkcję sfinansowała organizacja Toitū Te Whenua Land Information New Zealand

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Interfejs użytkownika
### Funkcja: Obsługa menedżera źródeł danych wyłącznie w osobnym oknie
Okno dialogowe menedżera źródeł danych jest teraz ZAWSZE niemodalne, a ustawienia pozwalające włączyć ten tryb zostały usunięte. Okno dialogowe działa teraz tak samo jak inne okna typu \"menedżer\" w QGIS, takie jak menedżer stylów czy menedżer układów.

Menedżer źródeł danych będzie natomiast traktowany jako osobne okno, które jest wysuwane na pierwszy plan po każdym naciśnięciu przycisku Menedżer źródeł danych.

![obraz4](images/entries/9bbc312e9b1362ae660a9719c910ab209d3e8a55.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano działanie Pokaż w tabeli atrybutów do menu kontekstowego symboli klas legendy
Do menu kontekstowego symboli klas legendy w drzewie warstw, otwieranego prawym przyciskiem myszy, dodano nowe działanie \"Pokaż w tabeli atrybutów\". Umożliwia ono użytkownikom otwarcie tabeli atrybutów z filtrem uwzględniającym tylko obiekty należące do danej grupy symboli. Zapewnia to znaczną poprawę wydajności w przypadku niektórych zestawów danych, takich jak duże warstwy wektorowe wczytywane ze zdalnego źródła.

![obraz5](images/entries/8b43481bcab479b040b0a5ac5400ddc89c77dd0a.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodano ustawienie ukrywania wartości NULL w wynikach identyfikacji
Narzędzie \"Identyfikuj obiekty\" umożliwia teraz ukrywanie wartości NULL w zwracanych wynikach

![obraz6](images/entries/f0c7217db5f0104999a3d87c2229010dcc62cb50.gif)

Ta funkcja została sfinansowana przez [Camptocamp](https://www.camptocamp.com/)

Tę funkcję opracował [Ismail Sunni](https://github.com/ismailsunni)
## Styl
### Funkcja: Umożliwiono konfigurowanie znacznika pozycji GPS
Wprowadzono nową stronę ogólnych ustawień GPS, która zawiera nowe ustawienia symbolu znacznika bieżącej pozycji GPS oraz pozwala określić, czy symbol ten ma być obracany zgodnie z kierunkiem GPS.

![obraz7](images/entries/411b2d3b0f1b180857eda6d4e0c73144f1aeee57.gif)

Tę funkcję sfinansowały Tiwi Resources, Bush Heritage, Australian Wildlife Conservancy

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano nowe kształty znacznika eliptycznego
Style symboli dla znacznika typu elipsa obejmują teraz dodatkowe kształty:
- Pięciokąt
- Sześciokąt
- Ośmiokąt
- Jedna trzecia koła
- Ćwierć koła
- Gwiazda

![obraz8](images/entries/3e749b405f10a24f95665cd0ad3e1ea0f199811b.webp)

Tę funkcję sfinansowała firma North Road

Tę funkcję opracował [ZayneTomlins](https://github.com/ZayneTomlins)
## Etykietowanie
### Funkcja: Dodano w etykietowaniu obsługę pogrubienia, kursywy, rozmiaru i rodziny czcionki w HTML
Dodano obsługę dodatkowych znaczników formatowania HTML w etykietowaniu (i wszędzie indziej, gdzie używany jest mechanizm renderujący tekst).

Obsługiwane znaczniki obejmują w szczególności:
- rodzina czcionek
- rozmiar czcionki
- pogrubienie
- kursywa

![obraz9](images/entries/b49f780e98b4276b76cf3022b34da26dd4ed9d1f.webp)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano opcję określania wysokości wiersza w jednostkach bezwzględnych
Wcześniej wysokość wiersza zawsze określano jako wielokrotność odstępu między wierszami tekstu, jednak teraz można ją wyrażać w jednostkach bezwzględnych (co jest przydatne, gdy w jednym dokumencie używa się tekstu o różnych rozmiarach).

![obraz10](images/entries/b413c593933bc197886a97919ae015880e119aa7.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Siatka
### Funkcja: Dodano opcję ponownego wczytywania właściwości czasowych warstwy siatki
Dla warstw siatki dodano opcję \"Zawsze pobieraj czas odniesienia ze źródła danych\". Jej zaznaczenie zapewnia ponowne wczytywanie czasu odniesienia ze źródła danych, a przy każdym ponownym wczytaniu warstwy lub otwarciu projektu właściwości czasowe będą automatycznie aktualizowane na podstawie pliku.

W poprzednich wydaniach, gdy w pliku warstwy siatki zmieniały się czas odniesienia i zakres czasu, właściwości czasowe warstwy nie były aktualizowane po ponownym wczytaniu projektu lub warstwy, a użytkownik musiał ręcznie przejść do funkcji \"Wczytaj ponownie od dostawcy danych\" w zakładce właściwości czasowych we właściwościach warstwy.

![obraz11](images/entries/8bf480abed6701e5535110f8069ba1f63ecf2de4.gif)

Tę funkcję opracował [Vincent Cloarec](https://github.com/vcloarec)
## Funkcje 3D
### Funkcja: Efekt okluzji otoczenia w 3D
Nowy efekt okluzji otoczenia dostępny podczas renderowania danych w widokach 3D pomaga poprawić postrzeganie głębi danych w 3D. Jest to efekt przetwarzania końcowego, który można nawet łączyć z cieniowaniem EDL, uzyskując dość ciekawe rezultaty. W dużym uproszczeniu efekt polega na tym, że obiekty niewidoczne dla kamery służą do teksturowania i przyciemniania sąsiednich elementów, co poprawia kontrast, wyrazistość obiektów i ich rozróżnialność.

W menu konfiguracji widoków 3D pojawiła się nowa pozycja do sterowania stanem efektu okluzji otoczenia, a w sekcji zaawansowanej okna dialogowego konfiguracji — dodatkowe parametry umożliwiające precyzyjne ustawianie:
- Promień: Próg odległości do obliczania okluzji otoczenia
- Natężenie: Siła efektu (wyższe wartości powodują większe przyciemnienie)
- Próg okluzji: Liczba sąsiednich punktów, które muszą być przesłonięte, aby efekt się pojawił (wartości niższe niż 50% spowodują przyciemnienie wyniku, ale mogą zapewnić większy zakres okluzji)

![obraz12](images/entries/996b020346252bc10d87279d9e0cac766802c1d4.webp)

Tę funkcję opracowali [Martin Dobias i Belgacem Nedjima](https://github.com/wonder-sk)
## Chmury punktów
### Funkcja: Eksport warstwy chmury punktów
Warstwy chmur punktów można teraz eksportować do formatów danych wektorowych lub chmur punktów, z opcjonalnym filtrowaniem.

Obsługiwane formaty obejmują:
- Warstwa tymczasowa (warstwa w pamięci)
- GeoPackage
- Shapefile
- DXF
- LAZ (wymaga kompilacji z WITH_PDAL)
- Nieskompresowane pliki LAS

Operacje eksportu umożliwiają filtrowanie według:
- Zasięg
- Filtrowanie według zakresu Z
- Ograniczanie liczby eksportowanych punktów
- Filtrowanie przestrzenne na podstawie warstwy poligonowej

Ponadto można zdefiniować wyjściowy układ współrzędnych i wykonać reprojekcję.

![obraz13](images/entries/9b7102f1bbd9286c16285a43158904395e56c4bc.webp)

Tę funkcję sfinansowały kraj związkowy Vorarlberg i szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Cieniowanie EDL dla chmur punktów w widoku mapy 2D
Efekt cieniowania EDL jest teraz dostępny dla chmur punktów w modułach renderujących 2D

![obraz14](images/entries/99c16bf2efe3bdcf020a41ad088e29ec7437573e.webp)

Za opracowanie tej funkcji odpowiada [Nedjima Belgacem](https://github.com/NEDJIMAbelgacem)
## Układy wydruku
### Funkcja: Dodanie parametrów FORCE_RASTER i IMAGE_COMPRESSION do algorytmów PDF
Parametry `FORCE_RASTER` i `IMAGE_COMPRESSION` dodano do różnych algorytmów \"Eksportuj układ wydruku do PDF\", w tym obsługujących eksport atlasu i eksport do wielu plików.

Parametr `FORCE_RASTER` wyklucza się wzajemnie z parametrem `FORCE_VECTOR` i ma nad nim pierwszeństwo.

![obraz15](images/entries/06cc045f6a69f9caaacde8f8b3ead9e89f02af22.webp)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Wyrażenia
### Nowość: Dodanie zmiennych jako nowej postaci funkcji wyrażeń dla bieżącego obiektu
Dodano nowszą postać zapisu — zmienne służące do odwoływania się do bieżącego obiektu i jego atrybutów w wyrażeniach.

Nowo wprowadzone zmienne to:
- `@feature`: zamiennik \$currentfeature, zawiera bieżący obiekt
- `@id`: zamiennik \$id, zawiera ID bieżącego obiektu
- `@geometry`: zamiennik \$geometry, zawiera geometrię bieżącego obiektu

To krok w kierunku uznania w przyszłości starszych funkcji w stylu `$` za przestarzałe i zapewnienia bardziej spójnego podejścia do wyrażeń zamiast nieprzewidywalnej mieszanki `@`/`$`.

Starsze funkcje i odwołania do zmiennych będą nadal działać (i prawdopodobnie pozostanie tak bezterminowo ze względu na zgodność ze starszymi projektami). Będą też nadal (na razie) widoczne w interfejsie użytkownika, aby uniknąć dezorientacji użytkowników.

![obraz16](images/entries/b9666dee9322ba767162310e6958503e639d1148.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Dodano nową funkcję shared_paths
Dodano nową funkcję `shared_paths`, która zwraca kolekcję zawierającą ścieżki wspólne dla dwóch geometrii wejściowych. Ścieżki biegnące w tym samym kierunku znajdują się w pierwszym elemencie kolekcji, a te biegnące w przeciwnych kierunkach — w drugim. Same ścieżki są zwracane zgodnie z kierunkiem pierwszej geometrii.

![obraz17](images/entries/f02946a8f1e45527366c30e6d0ea5a4947c7f86a.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Funkcje Make_valid i geom_to_array
Dodano dodatkowe funkcje:
- `make_valid`: Naprawia niepoprawne geometrie wejściowe i zwraca poprawione geometrie
- `geometries_to_array`: Przekształca kolekcję geometrii w tablicę, ułatwiając obsługę i iterację

![obraz18](images/entries/bc2bbd8d26e2ebb4fd7dc02f0ce7ec6460f3a3bc.webp)

Tę funkcję opracował [Alex](https://github.com/roya0045)
### Nowość: Funkcja otoczki wklęsłej
W wyrażeniach QGIS jest teraz dostępna nowa funkcja `concave_hull` (GEOS 3.11+)

![obraz19](images/entries/e434b7356dc93f9c43fa3142c7f8f914a4aa5615.webp)

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Nowość: Prośba o potwierdzenie przy odrzucaniu zmian w wyrażeniu
Nowe okno dialogowe potwierdzenia chroni użytkowników przed przypadkowym odrzuceniem niezastosowanych zmian w oknach edytora wyrażeń. To zabezpieczenie jest używane w kreatorze wyrażeń, oknie dialogowym wyrażeń (ikona Epsilon, np. dla generatorów geometrii lub wstępnie obliczanych wartości w kreatorze modeli) oraz filtrze opartym na wyrażeniu (Tabela atrybutów -\> Zaawansowane wyrażenie filtra).

![obraz36](images/entries/cebe844ae2c28045a8b6e2e89cb2b40cdbbd38c6.webp)

Tę funkcję sfinansowała firma [WhereGroup GmbH](https://wheregroup.com/)

Tę funkcję opracował [Johannes Kröger](https://github.com/kannes)
## Zarządzanie danymi
### Funkcja: Pytanie o potwierdzenie przy usuwaniu obiektów
Nowe okno dialogowe potwierdzenia pojawia się domyślnie, gdy użytkownicy wykonują czynność, która spowodowałaby usunięcie rekordów, na przykład używają klawisza DEL lub poleceń na pasku narzędzi, aby jeszcze bardziej ograniczyć ryzyko przypadkowego usunięcia obiektów. Ponadto liczba obiektów jest teraz podana w samym komunikacie okna dialogowego (i nadal jest wyświetlana na pasku tytułu), dzięki czemu łączna liczba usuwanych obiektów jest dla użytkowników bardziej czytelna.

W poprzednich wydaniach podobne pytania o potwierdzenie wyświetlały się tylko wtedy, gdy niektóre obiekty znajdowały się poza zasięgiem obszaru mapy lub gdy usunięcie powodowało usunięcie obiektów potomnych w relacji. Teraz pytanie jest domyślnie włączone i można je wyłączyć za pomocą pola wyboru \"Nie pokazuj ponownie tego komunikatu\".

![obraz20](images/entries/677952561ec24d417a74cf46842a6c52aec49587.webp)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Metadane i MetaSearch
### Funkcja: Wyszukiwanie i przechowywanie metadanych warstw przez dostawców danych
Zakończono implementację elementów inicjatywy [QEP #250 \"Przechowywanie metadanych w bazie danych\"](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/250), a funkcjonalność ta obejmuje utworzenie nowego API metadanych warstw i komponentów GUI.

Przechowywanie metadanych warstw i zarządzanie nimi w QGIS jest obsługiwane przez następujących dostawców danych i formaty:
- GPKG (obsługa była już zaimplementowana, jedynie dostosowałem ją do nowego API)
- Postgres
- Postgres Raster

Ponadto w Menedżerze źródeł danych dostępna jest nowa zakładka wyszukiwania metadanych warstw, a lokalizator QGIS umożliwia interaktywne wyszukiwanie metadanych warstw.

![obraz21](images/entries/17fc26636b3c1fe423ec8f715e69365495519add.webp)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Processing
### Funkcja: Obsługa stałej dokładności w wybranych narzędziach przetwarzania
W niektórych narzędziach przetwarzania dostępny jest nowy parametr zaawansowany, który pozwala korzystać z parametru [stałej dokładności](https://blog.cleverelephant.ca/2020/12/waiting-postgis-31-3.html#fixed-precision-overlay) udostępnianego przez GEOS \>= 3.9.0. Parametr ten znajduje się wśród parametrów zaawansowanych pod nazwą \"Rozmiar siatki\" i jest obecnie obsługiwany w następujących narzędziach:
- Nachodzenie
- Przecięcie (intersection)
- różnica
- Różnica symetryczna
- Suma

![obraz22](images/entries/b2ef315dc1013852d3316023c62af5ff06626e93.webp)

Tę funkcję sfinansowała firma Orange Telecom FR

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Funkcja: Ulepszone algorytmy \"Napraw geometrie\"
QGIS może teraz korzystać z nowszych, udoskonalonych metod GEOS 3.10+ do sprawdzania poprawności i naprawiania geometrii obiektów.

![obraz23](images/entries/4b320e5bad078f1a0eb23fe958d86e330b08c10e.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Opcja domyślnego wyświetlania liczby obiektów w wektorowych wynikach przetwarzania
Dostępne jest nowe ustawienie `Show feature count for output vector layers` (domyślnie wyłączone ze względu na wydajność), które automatycznie włącza opcję \"pokaż liczbę obiektów\" dla warstw wynikowych wczytywanych po przetwarzaniu w QGIS. Pozwala to użytkownikom wstępnie ocenić, czego mogą się spodziewać po wyniku algorytmu przetwarzania.

![obraz24](images/entries/e804b2accbcf155f4db2ea4024bd89ed5883097f.webp)

Funkcję opracował [Germap](https://github.com/gacarrillor)
### Funkcja: Dodanie opcji eksportu relacji do algorytmu pakietowania warstw
Narzędzie przetwarzania \"Pakietuj warstwy\" pozwala teraz opcjonalnie podążać za relacjami w projekcie i eksportować powiązane tabele zarówno w górę, jak i w dół hierarchii, uwzględniając przy tym zaznaczone obiekty.

![obraz25](images/entries/26076b13de92a8ac2a1fea1511e03776c1aeae13.webp)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dodanie parametru \"Przesunięcie\" do algorytmów \"Nałóż\"
Dodano parametr \"Przesunięcie\" do algorytmów \"Nałóż (ustaw wartość Z z rastra)\" i \"Ustaw wartość M z rastra\". Wartość \"Przesunięcie\" jest dodawana algebraicznie do wartości kanału po zastosowaniu \"Współczynnika skali\".

![obraz26](images/entries/78e9cb5b82c872604fc3616c2c7b3772e7d26bef.webp)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Opcje projektu i programu
### Funkcja: Zmodyfikowane ustawienia wyświetlania współrzędnych i azymutu w projekcie
Opcje wyświetlania współrzędnych i azymutu w ustawieniach projektu zaktualizowano zgodnie z poniższymi zasadami:
- Jednostki mapy (zachowanie takie samo jak w poprzednich wydaniach)
- Współrzędne geograficzne mapy (zmienione zachowanie)
- Jednostki niestandardowego odwzorowania (nowy typ)

Dotychczasowa opcja Współrzędne geograficzne (szerokość/ długość geograficzna) wyświetlała wartości we współrzędnych układu mapy, *jeśli* był to układ geograficzny. W przeciwnym razie przekształcała współrzędne do zakodowanego na stałe układu WGS84.

Zaktualizowana opcja Współrzędne geograficzne mapy (stopnie), która zastępuje dotychczasowe podejście, będzie wyświetlać wartości we współrzędnych układu mapy, *jeśli* jest to układ geograficzny. W przeciwnym razie wewnętrzne API `QgsCoordinateReferenceSystem::toGeographicCrs()` zostanie użyte do przekształcenia współrzędnych do geograficznego układu współrzędnych powiązanego z układem mapy. Jest to przydatne w różnych kontekstach, na przykład podczas analizowania ciał niebieskich innych niż Ziemia.

Jednostki niestandardowego odwzorowania to nowy typ, który domyślnie korzysta z układu WGS84 i pozwala użytkownikom wybrać dowolny układ współrzędnych do wyświetlania współrzędnych.

![obraz27](images/entries/7af6704f72373fec3c1e9c212366fd3d8cfa0218.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie obsługi czcionek \"użytkownika\" i automatycznego pobierania czcionek na wolnych licencjach
W oknie dialogowym ustawień dodano nowy panel \"Czcionki\", który udostępnia następujące funkcje:
- Możliwość tworzenia przez użytkowników listy automatycznych zamian czcionek, stosowanych podczas wczytywania projektów lub stylów, co ułatwia korzystanie z projektów i stylów w różnych systemach operacyjnych (np. zastępowanie \"Arial\" czcionką \"Helvetica\").
- Użytkownicy mogą teraz umieszczać czcionki TTF lub OTF w podkatalogu \"fonts\" swojego profilu użytkownika. Czcionki te będą automatycznie wczytywane podczas uruchamiania QGIS. Pozwala to użytkownikom korzystać z czcionek bez konieczności instalowania ich na poziomie systemu operacyjnego, co jest często blokowane w środowiskach firmowych. Panel ustawień Czcionki wyświetla listę wszystkich zainstalowanych czcionek użytkownika i umożliwia zarządzanie wcześniej zainstalowanymi czcionkami użytkownika (tj. ich usuwanie)
- Udostępniono API, dzięki któremu inne narzędzia, takie jak wtyczki i inne aplikacje klienckie, mogą wskazywać dodatkowe katalogi czcionek użytkownika, które mają być przeszukiwane podczas uruchamiania QGIS
- Automatyczne pobieranie brakujących czcionek jest teraz obsługiwane w określonych sytuacjach. Jeśli użytkownik otworzy projekt lub styl albo spróbuje wczytać warstwę kafelków wektorowych odwołującą się do czcionek, które nie są obecnie dostępne, program sprawdzi zapisaną na stałe w kodzie listę czcionek na wolnych licencjach dostępnych do pobrania przez URL, aby ustalić, czy można automatycznie pobrać czcionkę do katalogu czcionek użytkownika (i powiadomić go o licencji czcionki). W panelu Czcionki dostępne jest ustawienie pozwalające w razie potrzeby wyłączyć to zachowanie.

![obraz28](images/entries/77e17395ccb70e466ad4c5a80675ad0ff8ec070e.gif)

Tę funkcję sfinansowała organizacja Toitū Te Whenua Land Information New Zealand

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Przeglądarka
### Funkcja: Wykrywanie relacji dla warstw OGR i wyświetlanie relacji w przeglądarce
Funkcja Właściwości projektu → Relacje → Wykryj relacje obsługuje teraz warstwy OGR, które obsługują relacje, takie jak GeoPackage (za pośrednictwem rozszerzenia powiązanych tabel) i geobazy plikowe ESRI.

Panel przeglądarki QGIS umożliwia teraz wyświetlanie szczegółowych informacji o relacjach dla tych źródeł danych.

![obraz29](images/entries/11c3f493eff806b4eccbf9af27c96894ea3223a3.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zmiany w sposobie tworzenia GeoPackage i geobaz plikowych ESRI
Do menu kontekstowego otwieranego prawym przyciskiem myszy dla katalogów w przeglądarce QGIS dodano działanie \"Nowa geobaza plikowa ESRI\", a dla plików GDB dostępne jest nowe działanie \"vacuum\". (wymaga GDAL 3.6+)

Ponadto utworzenie nowego GeoPackage z tego samego menu powoduje teraz natychmiastowe utworzenie pustego GPKG, zamiast domyślnego otwierania okna dialogowego tworzenia tabeli, jak to było wcześniej (co wymagało utworzenia tabeli lub wprowadzenia przez użytkownika fikcyjnych danych).

<https://user-images.githubusercontent.com/1829991/178902332-0e112e73-0140-45b9-84bf-fc7875cb7b98.gif>

![obraz30](images/entries/7a0e8f73e24aa061244e30d6bf1b8154e5eebce4.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość przeciągania i upuszczania warstw wektorowych do zestawów danych bazodanowych OGR innych niż GPKG
QGIS umożliwia teraz przeciąganie i upuszczanie warstw wektorowych między zestawami danych w bazach OGR, które nie są przechowywane w formacie GPKG, na przykład przeciągnięcie warstwy na bazę GDB w celu zaimportowania tego zestawu danych do geobazy

![obraz31](images/entries/c1c17d31db79a4beaab864daf13257e6e7ed0ba0.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Udostępnienie zarządzania domenami pól dla źródeł OGR innych niż GPKG
Przeglądarka QGIS obsługuje teraz bardziej zaawansowane funkcje dla baz danych OGR w formatach innych niż GPKG, w tym zarządzanie domenami pól (tworzenie i wyświetlanie listy domen) oraz tworzenie tabel. Oznacza to, że użytkownicy mogą zarządzać domenami pól i tworzyć nowe tabele w istniejącej bazie danych ESRI FileGeodatabase z poziomu interfejsu przeglądarki QGIS.

![obraz32](images/entries/cc1f815593c28352dffaad020061004db91f8ded.webp)

Tę funkcję sfinansowała prowincja Geldria

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Źródła danych
### Funkcja: Określanie roli sesji dla połączeń PostgreSQL
Dla połączeń PostgreSQL można teraz określić ustawienie `session_role`, aby ustawić identyfikator użytkownika aktywnej sesji SQL. Uprawnienia do wykonywania poleceń SQL są wówczas sprawdzane dla roli o podanej nazwie.

Jest to bardzo przydatne w sytuacjach, gdy chcemy automatycznie przypisywać własność nowych obiektów (tabel/ widoków/ funkcji itp.) grupie `session_role` oraz współdzielić własność i związane z nią uprawnienia ze wszystkimi członkami grupy `session_role`.

Wartość `session_role` musi wskazywać rolę, do której należy użytkownik bieżącej sesji, a jeśli użytkownik sesji jest superużytkownikiem, można wybrać dowolną rolę.

Tę funkcję sfinansowała firma [3liz](https://3liz.com/)

Tę funkcję opracował [rldhont](https://github.com/rldhont)
### Funkcja: Automatyczne dodawanie powiązanych tabel podczas dodawania warstw z zestawów danych GDAL z osadzonymi informacjami o relacjach
W przypadku formatów danych GDAL z osadzonymi informacjami o relacjach QGIS potrafi teraz przy każdym dodaniu tabeli wykryć relacje i natychmiast dodać wszystkie powiązane tabele do bieżącego projektu (jeśli jeszcze ich w nim nie ma). Ponadto podczas dodawania tych powiązanych warstw QGIS automatycznie skonfiguruje odpowiadające im relacje QGIS.

Działa to we wszystkich formatach obsługujących API relacji GDAL, w tym:
- GeoPackage (za pośrednictwem rozszerzenia tabel powiązanych)
- ESRI FileGDB/ OpenFileGDB
- Geobaza osobista ESRI
- Formaty SQLite/ SpatiaLite.

Tę funkcję sfinansował Uniwersytet w Uppsali

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie obsługi ciągu znaków definiującego podzbiór (filtra) dla warstw ArcGIS REST
Może to **znacznie** poprawić wydajność pracy z dużymi warstwami!

Tę funkcję sfinansowały [Naturstyrelsen i Miljøstyrelsen, duńskie Ministerstwo Środowiska](https://eng.naturstyrelsen.dk/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Abstrakcyjny dostawca baz danych do zmiany nazw pól
Dodano interfejs `QgsAbstractDatabaseProviderConnection` obsługujący zmianę nazw pól i zaimplementowano go dla połączeń OGR, a także umożliwiono zmianę nazw istniejących pól w obsługiwanych połączeniach z bazami danych za pomocą interfejsu Przeglądarki QGIS.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wykonywanie binarnych operacji przestrzennych w wyrażeniach po stronie serwera WFS
QGIS umożliwiał wcześniej wykonywanie na serwerze filtrów wyrażeń z binarnymi operacjami przestrzennymi, gdy geometria była podana jako WKT lub w formacie GML. Ta zmiana przekształca geometrię ze statycznej zmiennej w wyrażeniu w filtr OGC. Adres URL usługi WFS jest następnie tworzony przez połączenie prostokąta ograniczającego, filtra warstwy i wyrażenia filtrującego.

Żądanie pobrania obiektów oblicza wyrażenie z wyprzedzeniem, aby ustalić, czy można je wykonać na serwerze. Następnie wyrażenie jest zapisywane w `QgsBackgroundCachedSharedData`, gdzie uruchamiane jest nowe pobieranie.

Jeśli żądanie filtrowania nie jest wyłącznie binarną operacją przestrzenną, nie zostanie obliczone na serwerze.

Tę funkcję sfinansował kanton Schaffhausen

Tę funkcję opracował [signedav](https://github.com/signedav)
### Funkcja: Edycja warstw ArcGIS REST
QGIS obsługuje teraz edycję warstw serwera obiektów ArcGIS, takich jak warstwy udostępniane w ArcGIS Online. Jeśli użytkownik ma odpowiednie uprawnienia do edycji warstwy, może używać do tego natywnych narzędzi QGIS. Zmiany te obejmują obsługę następujących operacji:
- Usuwanie obiektów
- Dodawanie nowych obiektów
- Geometrie krzywoliniowe (obsługiwane tylko przez serwer ArcGIS Enterprise, ponieważ [ArcGIS Online obecnie nie obsługuje krzywych](https://support.esri.com/en/technical-article/000014684))
- Modyfikowanie istniejących obiektów
- Modyfikowanie atrybutów (tworzenie pól, usuwanie pól, tworzenie indeksów atrybutowych)

Tę funkcję sfinansowały [Naturstyrelsen i Miljøstyrelsen, duńskie Ministerstwo Środowiska](https://eng.naturstyrelsen.dk/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Automatyczne wczytywanie rastrowych warstw podrzędnych ze stylów kafelków wektorowych
Podczas wczytywania do projektu nowego źródła kafelków wektorowych, jeśli powiązany styl MapBox GL zawiera rastrowe warstwy podrzędne, są one również wczytywane do projektu wraz z przekonwertowanymi stylami.

Naprawia błąd <https://github.com/qgis/QGIS/issues/46593>

![Peek 2022-06-20 12-31](https://user-images.githubusercontent.com/1829991/174514930-77887a1d-4679-49a2-9ff0-7c360bc0fc01.gif)

Tę funkcję sfinansowała organizacja Toitū Te Whenua Land Information New Zealand

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodawanie warstw WMS osobno
W poprzednich wydaniach wybrane warstwy z serwerów WMS były wczytywane do QGIS jako jedna warstwa projektu. Nowa funkcja udostępnia opcjonalne pole wyboru, które pozwala wczytać każdą z wybranych warstw WMS do QGIS jako odrębną warstwę projektu.

![obraz34](images/entries/2685710315d58fc03e1557e3381a41fdd8eb5a02.gif)

Ta funkcja została sfinansowana przez [Camptocamp](https://www.camptocamp.com/)

Tę funkcję opracował [Ismail Sunni](https://github.com/ismailsunni)
### Funkcja: Zapisywanie projektów za pośrednictwem dostawcy baz danych Oracle
QGIS obsługuje teraz zapisywanie projektów w bazach danych Oracle.

![obraz35](images/entries/6a575714dfc905211f3518a4f5f3803c32e8afa9.webp)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## QGIS Server
### Funkcja: Zmienna ustawień QGIS_SERVER_ALLOWED_EXTRA_SQL_TOKENS
Ta nowa funkcja umożliwia określenie dodatkowych tokenów, których można używać w definicji FILTER usługi WMS. Obecna lista akceptowanych tokenów jest dość krótka, a to ustawienie pozwoli administratorom systemów łatwo rozszerzyć listę dozwolonych tokenów.

Tę funkcję sfinansował Zweckverband Grevesmühlen

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Otwieranie warstw w trybie tylko do odczytu w QGIS Server
Nowa zmienna środowiskowa `QGIS_SERVER_FORCE_READONLY_LAYERS` wymusza otwieranie warstw przez QGIS Server w trybie tylko do odczytu.

Obejmuje to różne zmiany w bazowym API, które umożliwiają obsługę konfiguracji trybu tylko do odczytu przy tworzeniu dostawców danych oraz w strukturze projektu i właściwościach warstw.

Tę funkcję sfinansował [Ifremer](https://wwz.ifremer.fr/)

Tę funkcję opracował [rldhont](https://github.com/rldhont)
## Wtyczki
### Funkcja: Zmiany w działaniu automatycznych aktualizacji wtyczek
Ta zmiana przenosi dotychczasowy klucz ustawienia `app/plugin_installer/checkOnStart` do nowego klucza `plugins/automatically-check-for-updates` i zmienia wartość domyślną tak, aby włączyć automatyczne sprawdzanie aktualizacji.

Ma to na celu przełączenie wszystkich dotychczasowych użytkowników QGIS na nowe domyślne zachowanie, polegające na sprawdzaniu aktualizacji wtyczek przy uruchamianiu (maksymalnie raz na 3 dni).

Ma to poprawić komfort korzystania z QGIS dzięki informowaniu z wyprzedzeniem wszystkich użytkowników o potrzebie aktualizacji wtyczek, zwiększając prawdopodobieństwo, że WSZYSCY użytkownicy będą aktualizować wtyczki i szybko otrzymywać poprawki ich błędów.

**Użytkownicy korporacyjni, którzy dostosowali to ustawienie w swoich wdrożeniach, będą musieli dostosować swoje skrypty do nowego klucza ustawienia.**

Ponadto usunięto opcję określania liczby dni między sprawdzeniami aktualizacji wtyczek przy uruchamianiu, a odstęp ten zapisano na stałe w kodzie jako 3 dni.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Programowalność
### Funkcja: Dodanie obsługi czasu do map w QGIS Quick
Dodano nową implementację, która umożliwia obsługę funkcji czasowych w widoku mapy i ustawieniach mapy w [QGIS Quick](https://api.qgis.org/api/qgsquick.html).

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie parametru wiersza poleceń py-args
Podczas uruchamiania QGIS z wiersza poleceń z parametrem `--code` nowa opcja `--py-args` umożliwia przekazywanie argumentów do interpretera Pythona.

Argumenty między `--py-args` a `--` są przekazywane do interpretera Pythona i ignorowane przez QGIS, więc na przykład przy użyciu następującego polecenia:

    qgis --code /home/user/example.py --py-args --specialScriptArguments "arg1" 'arg2' -- layer1 layer2
    
W przypadku skryptu `example.py` argumenty `--specialScriptArguments`, `arg1` i `arg2` zostaną przekazane interpreterowi Pythona jako argumenty systemowe, natomiast `layer1` i `layer2` zostaną obsłużone przez QGIS w zwykły sposób i wczytane jako warstwy mapy

Tę funkcję sfinansował Landesamt für Vermessung und Geoinformation Vorarlberg

Tę funkcję opracował [Damiano Lombardi](https://github.com/domi4484)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Żądanie GetPrint dla szablonu atlasu nie uwzględnia skal projektu | [#49900](https://github.com/qgis/QGIS/issues/49900) | [PR #50199](https://github.com/qgis/QGIS/pull/50199) | [PR #50214](https://github.com/qgis/QGIS/pull/50214) |
| Wartości całkowitoliczbowe w tabeli atrybutów nie wyświetlają się ze względu na rozmiar okna | [#50181](https://github.com/qgis/QGIS/issues/50181) | [PR #50201](https://github.com/qgis/QGIS/pull/50201) | Niezalecane |
| Mylenie pól name/displayName kolekcji WFS3 w żądaniu/odpowiedzi | [#49399](https://github.com/qgis/QGIS/issues/49399) | [PR #50203](https://github.com/qgis/QGIS/pull/50203) | Niezalecane |
| Żądanie WMS GetFeatureInfo w QGIS Server nie oblicza wyrażenia represent_value w podpowiedzi mapy | [#30719](https://github.com/qgis/QGIS/issues/30719) | [PR #50216](https://github.com/qgis/QGIS/pull/50216) | [PR #50223](https://github.com/qgis/QGIS/pull/50223) |
| \"obliczaj wartość domyślną po stronie dostawcy\" blokuje wstawianie do tabeli w schemacie z autoinkrementacją | [#50168](https://github.com/qgis/QGIS/issues/50168) | [PR #50230](https://github.com/qgis/QGIS/pull/50230) | [PR #50333](https://github.com/qgis/QGIS/pull/50333) |
| QGIS nie odpowiada podczas wprowadzania rozmiaru strony w polach niestandardowej szerokości lub wysokości | [#50104](https://github.com/qgis/QGIS/issues/50104) | Nie można odtworzyć |  |
| \"Dodaj katalog\...\" za pierwszym razem wczytuje pliki z poprzednio wybranego katalogu, a następnie z właściwego. | [#50055](https://github.com/qgis/QGIS/issues/50055) | [PR #50232](https://github.com/qgis/QGIS/pull/50232) | [PR #50241](https://github.com/qgis/QGIS/pull/50241) |
| Panel stylu warstwy i panel warstw nie pokazują tych samych ustawień widoczności stylu warstwy | [#49998](https://github.com/qgis/QGIS/issues/49998) | Nie można odtworzyć |  |
| Awaria podczas otwierania okna dialogowego „Ustawienia” po zmianie ustawień regionalnych | [#50239](https://github.com/qgis/QGIS/issues/50239)9 | [PR #50263](https://github.com/qgis/QGIS/pull/50263) | Niepotrzebne |
| Niezgłoszony błąd API połączeń MSSQL | Nie zgłoszono | [PR #50194](https://github.com/qgis/QGIS/pull/50194) | [PR #50454](https://github.com/qgis/QGIS/pull/50454) |
| Narzędzia identyfikacji i zaznaczania nie działają z warstwami zapytań opartych na geometrii | [#50242](https://github.com/qgis/QGIS/issues/50242) | Nie można odtworzyć |  |
| Problem z ponownym wczytywaniem pliku SLD w QGIS | [#50152](https://github.com/qgis/QGIS/issues/50152) | [PR #50266](https://github.com/qgis/QGIS/pull/50266) | w kolejce |
| Niezgłoszony problem z niekończącym się działaniem algorytmu splitwithlines | Nie zgłoszono | [PR #50279](https://github.com/qgis/QGIS/pull/50279) | Niezalecane |
| Algorytm przetwarzania \"Podziel liniami\" nie dzieli poligonu | [#50227](https://github.com/qgis/QGIS/issues/50227) | To nie jest błąd |  |
| Wyrażenie nie dzieli tekstu na wiele wierszy | [#49666](https://github.com/qgis/QGIS/issues/49666) | [PR #50295](https://github.com/qgis/QGIS/pull/50295) | [PR #50455](https://github.com/qgis/QGIS/pull/50455) |
| Problem z eksportem złożonego SLD | [#42348](https://github.com/qgis/QGIS/issues/42348) | [PR #50342](https://github.com/qgis/QGIS/pull/50342) | [PR #50354](https://github.com/qgis/QGIS/pull/50354) |
| Błędna interpretacja krycia koloru w SLD | [#44657](https://github.com/qgis/QGIS/issues/44657) | To nie jest błąd |  |
| Nieprawidłowy rozmiar etykiety przy eksporcie/imporcie SLD | [#35561](https://github.com/qgis/QGIS/issues/35561) | [PR #50347](https://github.com/qgis/QGIS/pull/50347) | Niepotrzebne |
| Eksport SLD nie uwzględnia fill-opacity | [#33376](https://github.com/qgis/QGIS/issues/33376) | [PR #50349](https://github.com/qgis/QGIS/pull/50349) | [PR #50436](https://github.com/qgis/QGIS/pull/50436) |
| SpatiaLite - Dodany obiekt znika, okno dialogowe atrybutów nie wyświetla wymaganych pól | [#50523](https://github.com/qgis/QGIS/issues/50523) | [PR #50573](https://github.com/qgis/QGIS/pull/50573) | w kolejce |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Import GML pomija jeden obiekt bez geometrii | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Niewskazane |
| WFS/QgsOapifProvider nie uwzględnia wartości pageSize z okna dialogowego | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Niepotrzebne |
| \[WFS\] Warstwa jest nieprawidłowo dodawana jako kolekcja geometrii różnych typów | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: brak przedrostka przestrzeni nazw w elementach geometrii i atrybutów w FILTER dla żądania WFS GetFeature | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Przetwarzanie\] Poprawienie literówki w nazwie parametru wygładzania w algorytmach gdal_grid | Nie zgłoszono | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| Klient WFS wyświetla nieprawidłowy układ współrzędnych | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| QGIS nie działa poprawnie z WFS 2.0.0 przy zapisie srsName w formacie OGC HTTP URI (np. <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [Propozycja zmian #50281](https://github.com/qgis/QGIS/pull/50281) | [Propozycja zmian #50386](https://github.com/qgis/QGIS/pull/50386) |
| QGIS ignoruje pole odziedziczone z nadrzędnego typu obiektu w usługach WFS 2.0 | [#42660](https://github.com/qgis/QGIS/issues/42660) | [Propozycja zmian #50300](https://github.com/qgis/QGIS/pull/50300) | Niewskazane |
| Wczytywanie i wyświetlanie danych CADRG/NITF trwa dłużej niż wcześniej | [#49439](https://github.com/qgis/QGIS/issues/49439) | [Propozycja zmian #50302](https://github.com/qgis/QGIS/pull/50302) | [Propozycja zmian #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: drobna poprawka zapobiegająca ostrzeżeniu w nowszych wersjach GDAL | Nie zgłoszono | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Niepotrzebne |
| QGIS 3.24.1 (Windows) niszczy moją mozaikę rastrową VRT | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328)Tytuł błędu |
| \-- | \-- | \-- | \-- |
| Import GML pomija jeden obiekt bez geometrii | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Niewskazane |
| WFS/QgsOapifProvider nie uwzględnia wartości pageSize z okna dialogowego | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Niepotrzebne |
| \[WFS\] Warstwa jest nieprawidłowo dodawana jako kolekcja geometrii różnych typów | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: brak przedrostka przestrzeni nazw w elementach geometrii i atrybutów w FILTER dla żądania WFS GetFeature | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Przetwarzanie\] Poprawienie literówki w nazwie parametru wygładzania w algorytmach gdal_grid | Nie zgłoszono | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| Klient WFS wyświetla nieprawidłowy układ współrzędnych | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| QGIS nie działa poprawnie z WFS 2.0.0 przy zapisie srsName w formacie OGC HTTP URI (np. <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [Propozycja zmian #50281](https://github.com/qgis/QGIS/pull/50281) | [Propozycja zmian #50386](https://github.com/qgis/QGIS/pull/50386) |
| QGIS ignoruje pole odziedziczone z nadrzędnego typu obiektu w usługach WFS 2.0 | [#42660](https://github.com/qgis/QGIS/issues/42660) | [Propozycja zmian #50300](https://github.com/qgis/QGIS/pull/50300) | Niewskazane |
| Wczytywanie i wyświetlanie danych CADRG/NITF trwa dłużej niż wcześniej | [#49439](https://github.com/qgis/QGIS/issues/49439) | [Propozycja zmian #50302](https://github.com/qgis/QGIS/pull/50302) | [Propozycja zmian #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: drobna poprawka zapobiegająca ostrzeżeniu w nowszych wersjach GDAL | Nie zgłoszono | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Niepotrzebne |
| QGIS 3.24.1 (Windows) niszczy moją mozaikę rastrową VRT | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS w wersji 3.26 nie pobiera sekwencji z PostGIS | [#49463](https://github.com/qgis/QGIS/issues/49463) | [PR #50247](https://github.com/qgis/QGIS/pull/50247) | nie trzeba przenosić do starszej wersji |
| Grafika SVG nie jest renderowana dla symbolu znacznika SVG | [#50208](https://github.com/qgis/QGIS/issues/50208) | Nie można naprawić, problem w Qt |  |
| Jeśli opcja \"szacowane metadane\" jest zaznaczona, zliczanie obiektów dla tabel/PostGIS nie działa | [#46790](https://github.com/qgis/QGIS/issues/46790) | [PR #50256](https://github.com/qgis/QGIS/pull/50256) | [PR #50425](https://github.com/qgis/QGIS/pull/50425) |
| Zmienne źródło obrazu rastrowego w kompozytorze wydruku nie działa | [#47981](https://github.com/qgis/QGIS/issues/47981) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Ramka obrazu w układzie wydruku samoczynnie wraca do SVG | [#38031](https://github.com/qgis/QGIS/issues/38031) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Obraz w układzie: nie można zmienić obrazu SVG na obraz rastrowy | [#37804](https://github.com/qgis/QGIS/issues/37804) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| QgsOptionsPageWidget - helpKey i helpSearchPath nie działają | [#49421](https://github.com/qgis/QGIS/issues/49421) | [PR #50282](https://github.com/qgis/QGIS/pull/50282) | [PR #50330](https://github.com/qgis/QGIS/pull/50330) |
| Zawieszanie się podczas otwierania tabeli atrybutów WFS z serwera HTTPS z wyjątkiem SSL | [#42615](https://github.com/qgis/QGIS/issues/42615) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | brak backportu |
| Kanał aktualności nie wczytuje się w przypadku użycia instalatora MSI | [#49097](https://github.com/qgis/QGIS/issues/49097) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | brak backportu |
| .ci/run_tests.sh: test_core_networkaccessmanager (przekroczono limit czasu) | [#50234](https://github.com/qgis/QGIS/issues/50234) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) |  |
| Symbol SVG w nowszej wersji QGIS (testowano 3.22.7/8/10) znacznie spowalnia działanie oprogramowania (ale nie w wersji 3.4). | [#49818](https://github.com/qgis/QGIS/issues/49818) | Informacja zwrotna, nie mam pewności, czy to błąd |  |
| Puste menu rozwijane Ustawienia w zakładce Rejestr zapytań | [#50403](https://github.com/qgis/QGIS/issues/50403) | [PR #50527](https://github.com/qgis/QGIS/pull/50527) | brak backportu |
| Kompilacja nie udaje się przy WITH_POSTGRESQL=OFF | [#50075](https://github.com/qgis/QGIS/issues/50075) | Oczekiwanie na odpowiedź |  |
| Kompilacja nie udaje się przy WITH_GSL=OFF | [#50076](https://github.com/qgis/QGIS/issues/50076) | [PR #50555](https://github.com/qgis/QGIS/pull/50555) |  |
| QGIS z gałęzi głównej eksportuje poza granice w układzie | [#48624](https://github.com/qgis/QGIS/issues/48624) | Nie można naprawić, problem w Qt |  |
| Zawartość układu wychodzi poza krawędź okna mapy | [#49638](https://github.com/qgis/QGIS/issues/49638) | Nie można naprawić, problem w Qt |  |
| Zawieszanie się programu przy użyciu pola wirtualnego opartego na \$area jako parametru funkcji sum | [#49589](https://github.com/qgis/QGIS/issues/49589) | [PR #50533](https://github.com/qgis/QGIS/pull/50533) | [PR #50565](https://github.com/qgis/QGIS/pull/50565) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Odpowiedź GetFeature WFS 1.1.0 w QGIS Server — właściwości z xsi:nil=\"true\" | [#45243](https://github.com/qgis/QGIS/issues/45243) | [PR #50495](https://github.com/qgis/QGIS/pull/50495) |  |
| Nie można przesuwać etykiet | [#47542](https://github.com/qgis/QGIS/issues/47542) | Nie można odtworzyć |  |
| Pamięć zewnętrzna a usunięte warstwy | [#44667](https://github.com/qgis/QGIS/issues/44667) | [PR #50479](https://github.com/qgis/QGIS/pull/50479) | Niezalecane |
| Parametr OPACITIES nie jest obsługiwany dla warstwy kafelków wektorowych w GetMap/GetPrint | [#50364](https://github.com/qgis/QGIS/issues/50364) | [PR #50374](https://github.com/qgis/QGIS/pull/50374) | [PR #50539](https://github.com/qgis/QGIS/pull/50539) |
| Poprawiono komunikaty dziennika, gdy błąd zadania nie dotyczy konkretnej warstwy | Nie zgłoszono | [PR #50372](https://github.com/qgis/QGIS/pull/50372) | Niepotrzebne |
| Etykiety: nadpisywanie ustawienia \"Pokaż etykietę\" na podstawie danych zawsze wymaga opcji pamięci zewnętrznej | [#47993](https://github.com/qgis/QGIS/issues/47993) | [PR #50496](https://github.com/qgis/QGIS/pull/50496) | [PR #50538](https://github.com/qgis/QGIS/pull/50538) |
| Pola obrotu lub przesunięcia w pamięci zewnętrznej dla symboli są domyślnie widoczne, natomiast dla etykiet nie | [#28548](https://github.com/qgis/QGIS/issues/28548) | [PR #50498](https://github.com/qgis/QGIS/pull/50498) |  |
| Usprawniono wybór piramid rastrów PostGIS | Nie zgłoszono | [PR #50554](https://github.com/qgis/QGIS/pull/50554) | [PR #50575](https://github.com/qgis/QGIS/pull/50575) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Paul Blottiere](https://hytech-imaging.fr/)
### Funkcja: Poprawki błędów — Sandro Santilli
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Awaria podczas konwersji warstwy z pustym poligonem do projektu offline za pomocą wtyczki offline-editing-core-plugin | [#50466](https://github.com/qgis/QGIS/issues/50466) | [PR #50577](https://github.com/qgis/QGIS/pull/50577) |  |
| Usuwanie na żądanie tymczasowej ścieżki konfiguracji testów Pythona | [#48884](https://github.com/qgis/QGIS/issues/48884) | [PR #50608](https://github.com/qgis/QGIS/pull/50608) |  |
| Uwzględnij nazwę typu w komunikacie o nieobsługiwanych walidacjach qfield | Nie zgłoszono | [PR #50589](https://github.com/qgis/QGIS/pull/50589) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Sandro Santilli (strk)](https://strk.kbt.io/)
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Napraw regresję w obliczaniu podziałów kolumn w legendach | [#42672](https://github.com/qgis/QGIS/issues/42672) | [PR #50597](https://github.com/qgis/QGIS/pull/50597) | Nie nadaje się \-- zbyt ryzykowne |
| Napraw błędy trasowania, gdy układ współrzędnych warstwy różni się od układu współrzędnych mapy | [#49247](https://github.com/qgis/QGIS/issues/49247) | [PR #50612](https://github.com/qgis/QGIS/pull/50612) | Niewymagane |
| Pokaż tylko dostępne układy współrzędnych w widżecie wyboru warstwy WMS | [#45918](https://github.com/qgis/QGIS/issues/45918) | [PR #50572](https://github.com/qgis/QGIS/pull/50572) | Niewymagane |
| Naprawiono błąd, przez który niektóre algorytmy nakładania zwracały geometrie wielopunktowe, ale warstwa wynikowa miała geometrię pojedynczych punktów, co powodowało błędy wstawiania | [#49456](https://github.com/qgis/QGIS/issues/49456) | [PR #50567](https://github.com/qgis/QGIS/pull/50567) | [PR #50641](https://github.com/qgis/QGIS/pull/50641) |
| Naprawiono problem z brakującymi informacjami w raportach o awariach w systemie Windows | [#50472](https://github.com/qgis/QGIS/issues/50472) | [PR #50595](https://github.com/qgis/QGIS/pull/50595) | Niewymagane |
| Naprawiono regresję, przez którą okna dialogowe tabeli atrybutów nie otwierały się prawidłowo jako okna najwyższego poziomu z własnymi przyciskami na pasku zadań | [#49286](https://github.com/qgis/QGIS/issues/49286) | [PR #50594](https://github.com/qgis/QGIS/pull/50594) | Niewymagane |
| \[Georeferencja\] Naprawiono ignorowanie ustawień, gdy włączona jest opcja \"Utwórz tylko plik georeferencji\" | [#49331](https://github.com/qgis/QGIS/issues/49331) | [PR #50566](https://github.com/qgis/QGIS/pull/50566) | Niewymagane |
| Zapewnij stosowanie przez narzędzie identyfikacji poprawnych etykiet wartości x/y, gdy kolejność osi współrzędnych w projekcie to y/x | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Niewymagane |
| Zapewnij natychmiastową aktualizację wyświetlanych na pasku stanu współrzędnych po zmianie powiązanych ustawień i zaktualizuj podpowiedź, aby odpowiadała wartościom faktycznie wyświetlanym w widżecie | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Niewymagane |
| Napraw renderowanie linii z wartościami z równymi nan | [#50510](https://github.com/qgis/QGIS/issues/50510) | [PR #50549](https://github.com/qgis/QGIS/pull/50549) | Niewymagane |
| Napraw błędną logikę czyszczenia historii konsoli Pythona | Nie zgłoszono | [PR #50504](https://github.com/qgis/QGIS/pull/50504) | [PR #50515](https://github.com/qgis/QGIS/pull/50515) |
| Napraw błąd powodujący, że QgsFileWidget nie uaktywnia ponownie okna widżetu po wybraniu pliku/katalogu przyciskiem przeglądania na Macu | Nie zgłoszono | [PR #50501](https://github.com/qgis/QGIS/pull/50501) | [PR #50502](https://github.com/qgis/QGIS/pull/50502) |
| Naprawiono brak wyświetlania zwijania kodu w klasach edytora kodu dla języków innych niż Python | Nie zgłoszono | [PR #50492](https://github.com/qgis/QGIS/pull/50492) |  |
| Naprawiono wyciek pamięci przy korzystaniu z biblioteki geometrii GEOS | Nie zgłoszono | [PR #50379](https://github.com/qgis/QGIS/pull/50379) |  |
| Naprawiono ignorowanie ustawienia krycia przez mechanizm renderujący warstwice rastra | [#41663](https://github.com/qgis/QGIS/issues/41663) | [PR #50382](https://github.com/qgis/QGIS/pull/50382) | Nie nadaje się \-- zbyt ryzykowne |
| Naprawiono błąd, przez który skracanie listy ostatnich projektów usuwało zbyt wiele pozycji i powodowało wyświetlenie ostrzeżenia | Nie zgłoszono | [PR #50394](https://github.com/qgis/QGIS/pull/50394) | [PR #50397](https://github.com/qgis/QGIS/pull/50397) |
| Naprawiono easter egg „dizzy” | [#50345](https://github.com/qgis/QGIS/issues/50345) | [PR #50380](https://github.com/qgis/QGIS/pull/50380) | Niewymagane |
| Naprawiono błąd, przez który wypełnienie wzorem punktowym czasami ignorowało ustawienie krycia symbolu | [#48031](https://github.com/qgis/QGIS/issues/48031) | [PR #50384](https://github.com/qgis/QGIS/pull/50384) | Nie nadaje się \-- zbyt ryzykowne |
| Naprawiono błąd, przez który nieprawidłowa ścieżka w SVG wywoływała ostrzeżenia Qt podczas renderowania | Nie zgłoszono | [PR #50383](https://github.com/qgis/QGIS/pull/50383) |  |
| Zapewniono użycie właściwego kontekstu wyrażenia podczas generowania ikon podglądu symboli | [#49106](https://github.com/qgis/QGIS/issues/49106) | [PR #50393](https://github.com/qgis/QGIS/pull/50393) | Nie nadaje się \-- zbyt ryzykowne |
| \[SpatiaLite\] Naprawiono błąd powodujący uszkodzenie domyślnych wartości atrybutów podczas wczytywania pól za pomocą gaiaVectorLayer | Zgłoszono prywatnie | [PR #50360](https://github.com/qgis/QGIS/pull/50360) | [PR #50361](https://github.com/qgis/QGIS/pull/50361) |
| Naprawiono obsługę kafelków wektorowych, gdy poziom powiększenia 0 jest niedostępny | [#47934](https://github.com/qgis/QGIS/issues/47934) | [PR #50337](https://github.com/qgis/QGIS/pull/50337) | Niewymagane |
| Naprawiono przeciąganie i upuszczanie plików w oknie Georeferencji | [#49175](https://github.com/qgis/QGIS/issues/49175) | [PR #50338](https://github.com/qgis/QGIS/pull/50338) | Niewymagane |
| Wykluczono próby obsługi wartości podstawowego typu parametru jako warstw mapy w metodach QgsProcessingParameterDefinition::valueAs\* | [#48598](https://github.com/qgis/QGIS/issues/48598) | [PR #50327](https://github.com/qgis/QGIS/pull/50327) | Niewymagane |
| Wyeliminowano zbędne obliczanie zasięgu widocznej warstwy w widoku przeglądowym | Nie zgłoszono | [PR #50329](https://github.com/qgis/QGIS/pull/50329) | [PR #50336](https://github.com/qgis/QGIS/pull/50336) |
| Wyświetlono standardową zakładkę „Renderowanie” we właściwościach warstwy chmury punktów, dodano brakujący widżet zakresu skal we właściwościach warstwy siatki | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Nie nadaje się |
| Wyświetlono standardową zakładkę „Renderowanie” we właściwościach warstwy chmury punktów, dodano brakujący widżet zakresu skal we właściwościach warstwy siatki | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Nie nadaje się |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono błąd: narzędzie \"Dodaj pierścień\" nie uwzględniało wszystkich nakładających się obiektów | [#23113](https://github.com/qgis/QGIS/issues/23113) | [#50447](https://github.com/qgis/QGIS/pull/50447) | Nie nadaje się - dodanie nowych metod |
| Naprawiono rzutowanie typu OGR 25D na wkbType | [#50218](https://github.com/qgis/QGIS/issues/50218) | [#50233](https://github.com/qgis/QGIS/pull/50233) | [#50251](https://github.com/qgis/QGIS/pull/50251) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://oslandia.com/)

{{<content-end >}}
