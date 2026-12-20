---
HasBanner: false
draft: false
releaseDate: '2016-02-26'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 2.14
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 2.14{#changelog214 }
![obraz1](images/projects/596e7e353771d2802f065352548e512b8d902d83.png)

Data wydania: 2016-02-26

Oto dziennik zmian kolejnego wydania QGIS — wersji 2.14 \'Essen\'. Essen było gospodarzem naszych spotkań programistów w październiku 2012 i 2014 roku.

**Wydanie z długoterminowym wsparciem**

To wydanie jest wyjątkowe, ponieważ otrzymało status \'LTR\' (wydania z długoterminowym wsparciem). Wydania LTR będą przez **rok** otrzymywać poprawki błędów przenoszone z nowszych wersji, a ich zakres funkcji pozostanie niezmienny (tj. nie będą dodawane nowe funkcje, a jedynie poprawki błędów i drobne aktualizacje). Obecnie rozmawiamy o wydłużeniu okresu wsparcia naszych wydań LTR do dwóch lat, ale ze względów technicznych nie zrobimy tego przed QGIS 3.2.

Celem wydań LTR jest zapewnienie stabilnej i rzadziej zmieniającej się platformy dla przedsiębiorstw i organizacji, które nie chcą zajmować się aktualizowaniem umiejętności użytkowników, materiałów szkoleniowych itp. częściej niż raz w roku. Sukces LTR w dużej mierze zależy od Was, nasi drodzy użytkownicy — potrzebujemy Waszego wsparcia w finansowaniu poprawek błędów oraz zadbania o to, by Wasze umowy z dostawcami wsparcia zawierały wymóg wprowadzania wszelkich poprawek błędów wykonywanych na Wasze zlecenie zarówno do gałęzi LTR, jak i do naszej zwykłej gałęzi rozwojowej.

Jeśli LTR jest dla Ciebie ważne, rozważ również bezpośrednie wsparcie projektu QGIS lub zachęć swojego komercyjnego dostawcę, by wykorzystał LTR jako podstawę rozwiązania dla Twojego przedsiębiorstwa, tak aby wszyscy mogli korzystać ze stabilnej platformy, która jest stale ulepszana i dopracowywana. Pamiętaj, że z myślą o użytkownikach i organizacjach, które lubią korzystać z najnowszych rozwiązań, będziemy nadal regularnie publikować wydania co cztery miesiące.

**Nowe funkcje w QGIS 2.14 \'Essen\'**

Jeśli aktualizujesz QGIS z wersji 2.8 (naszej poprzedniej wersji LTR), w tym wydaniu znajdziesz bardzo wiele nowych funkcji. Zachęcamy do zapoznania się z dziennikami zmian pośrednich wydań [2.10](../visualchangelog210/) i [2.12](../visualchangelog212/), które nie miały statusu LTR, ponieważ QGIS 2.14 zawiera również wszystkie funkcje opublikowane w tych wydaniach. Pamiętaj, że wersja 2.14 najpierw trafi do zwykłych repozytoriów pakietów i nie zastąpi od razu wersji 2.8 w repozytoriach pakietów LTR. Nastąpi to po wydaniu wersji 2.16.

Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org).

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek w ramach wolontariatu (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Wam do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na [qgis.org](https://qgis.org) i pomóż nam!

QGIS jest wspierany przez darczyńców i sponsorów. Aktualną listę darczyńców, którzy przekazali na rzecz projektu większe i mniejsze kwoty, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, odwiedź [naszą stronę poświęconą sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship), aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować odbywające się co pół roku spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawkami błędów. Poniżej znajduje się pełna lista obecnych sponsorów — wszystkim naszym sponsorom serdecznie dziękujemy!

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich statusu finansowego czy społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych pozwoli stworzyć lepsze społeczeństwo dla całej ludzkości. Jeśli możesz wesprzeć QGIS, możesz [![przekaż darowiznę tutaj](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html)

{{<table-of-contents >}}
## Aktualni sponsorzy QGIS
{{<fund type="changelog" >}}
## General
### Nowość: Zmiana działania funkcji strpos
Działanie funkcji strpos zostało zmienione: brak dopasowania daje teraz wartość \"0\", a wartość niezerowa oznacza dopasowanie na wskazanej pozycji znaku. W starszych wersjach QGIS wartość \"-1\" oznaczała brak dopasowania, a pozostałe zwracane wartości odpowiadały pozycji znaku - 1.

Pliki projektów z wcześniejszych wersji QGIS będą wymagały aktualizacji, aby uwzględnić tę zmianę.

![obraz47](images/entries/74ddb567a30e840405ca83656e76dd6476d00226.png.400x300_q85_crop.webp)

Tę funkcję opracował Jürgen Fischer
### Nowość: Powiększanie do obiektu po kliknięciu prawym przyciskiem myszy w tabeli atrybutów
Możesz teraz powiększyć widok do dowolnego obiektu z poziomu tabeli atrybutów (bez konieczności jego wcześniejszego zaznaczania), klikając prawym przyciskiem myszy i wybierając opcję powiększenia do obiektu.

![obraz48](images/entries/7a400f577a7d554f309297f8a1af05a61e448a27.png.400x300_q85_crop.webp)
### Nowość: Usprawnienia szybkości działania i wykorzystania pamięci
- **Zapisywanie zbioru zaznaczonych obiektów** z dużej warstwy jest teraz znacznie szybsze
- Aktualizowanie tylko zaznaczonych obiektów za pomocą **kalkulatora pól** jest szybsze
- **Szybsze powiększanie** do zaznaczonych obiektów w dużych warstwach
- Znacznie szybsza funkcja wyrażeń `get_feature` (zwłaszcza gdy używana jest indeksowana kolumna w warstwie, do której odwołuje się funkcja)
- Algorytmy przetwarzania `SelectByAttribute` i `ExtractByAttribute` są szybsze o rzędy wielkości i mogą korzystać z indeksów bazy danych utworzonych dla atrybutu
- Algorytm przetwarzania `PointsInPolygon` jest szybszy o wiele rzędów wielkości
- **Filtrowanie kategorii w mechanizmie renderującym według kategorii** (np. wyświetlanie tylko niektórych kategorii i odznaczanie pozostałych) jest znacznie szybsze, ponieważ teraz od dostawcy danych pobierane są tylko pasujące obiekty
- Znaczne **zmniejszenie ilości pamięci** wymaganej do otwierania dużych warstw wektorowych

### Funkcja: Więcej zmiennych w wyrażeniach
Podczas renderowania dostępne będą nowe zmienne:
- `@geometry_part_count`: Liczba części obecnie renderowanej geometrii (przydatna w przypadku obiektów o geometrii wieloczęściowej)
- `@geometry_part_num`: Indeks obecnie renderowanej części geometrii, liczony od 1

Zmienne te przydają się do stosowania różnych stylów do poszczególnych części obiektów wieloczęściowych:
- `@map_extent_width`: Szerokość obecnie renderowanej mapy w jednostkach mapy
- `@map_extent_height`: Wysokość obecnie renderowanej mapy w jednostkach mapy
- `@map_extent_center`: Punkt środkowy obecnie renderowanej mapy w jednostkach mapy

Dodano również zmienne dotyczące środowiska systemu operacyjnego:
- `@qgis_os_name`: np. \'Linux\',\'Windows\' lub \'OSX\'
- `@qgis_platform`: np. \'Desktop\' lub \'Server\'
- `@user_account_name`: nazwa konta bieżącego użytkownika w systemie operacyjnym
- `@user_full_name`: imię i nazwisko bieżącego użytkownika z konta w systemie operacyjnym (jeśli są dostępne)

![obraz49](images/entries/b2e29d9df21795416961b8b548f98078386eeecf.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann (zmienne dotyczące systemu operacyjnego i użytkownika)

Tę funkcję opracowali Nyall Dawson, Matthias Kuhn
### Funkcja: Lepsza kontrola nad rozmieszczeniem elementów mapy
QGIS 2.14 zapewnia dokładniejszą kontrolę nad rozmieszczeniem strzałek północy, podziałek i informacji o prawach autorskich w głównym widoku mapy. Teraz można precyzyjnie ustawić położenie tych elementów, korzystając z różnych jednostek (w tym milimetrów, pikseli i procentów).

![obraz50](images/entries/e2390ce8f4bc93ebf00228e1545b192315d2cb57.png.400x300_q85_crop.webp)
### Nowość: Program finansowania usuwania błędów
Przed każdym wydaniem prowadzimy program finansowania usuwania błędów, w ramach którego płacimy programistom za usunięcie jak największej liczby błędów. Postanowiliśmy zacząć zamieszczać raport z tego programu w naszym dzienniku zmian. Należy pamiętać, że ta lista **nie jest wyczerpująca**.
- Sandro Santilli: [Zawieszanie się połączenia PostGIS po naciśnięciu \"Ustaw filtr\" podczas wczytywania danych](http://hub.qgis.org/issues/13141)
- Sandro Santilli: [db_manager nie może wczytać rastrów z połączeń bez określonego dbname](http://hub.qgis.org/issues/10600)
- Sandro Santilli: [Warstwy wtyczek nie działają poprawnie przy obrocie](http://hub.qgis.org/issues/11900)
- Sandro Santilli: Awaria w QgsGeomColumnTypeThread podczas zatrzymywania skanowania połączenia [#14140](http://hub.qgis.org/issues/14140) [#13806](http://hub.qgis.org/issues/13806)
- Sandro Santilli: [Awaria po zbiorczej zmianie wartości atrybutu w pliku Shapefile](http://hub.qgis.org/issues/11422)
- Sandro Santilli: [KMZ powoduje awarię aplikacji QGIS (Mac)](http://hub.qgis.org/issues/13865)
- Sandro Santilli: [Awaria QGIS 2.8.1 podczas otwierania FileGDB (sterownik openGDB)](http://hub.qgis.org/issues/12416)
- Sandro Santilli: [QGIS ulega awarii podczas usuwania wierzchołka geometrii wieloczęściowej](http://hub.qgis.org/issues/14188)
- Sandro Santilli: [test -V -R qgis_analyzertest kończy się błędem segmentacji](http://hub.qgis.org/issues/14176)
- Sandro Santilli: [output/bin/qgis_diagramtest kończy się błędem segmentacji](http://hub.qgis.org/issues/14212)
- Sandro Santilli: Przepełnienie klucza głównego przy ujemnych wartościach; powoduje awarię QGIS podczas edycji [#13958](http://hub.qgis.org/issues/13958) [#14262](http://hub.qgis.org/issues/14262)
- Sandro Santilli: [Test PyQgsPostgresProvider zawiesza się przy braku testowej bazy danych](http://hub.qgis.org/issues/14269)
- Sandro Santilli: [TestVectorLayerJoinBuffer zawiesza się, gdy baza danych jest niedostępna](http://hub.qgis.org/issues/14308)
- Nyall Dawson: [BLOKUJĄCY: Awaria podczas otwierania okna dialogowego właściwości warstwy wektorowej bez geometrii](http://hub.qgis.org/issues/14116)
- Nyall Dawson: Niedziałające filtrowanie po stronie serwera dla warstw OGR, Oracle i SpatiaLite
- Nyall Dawson: [BLOKUJĄCY: Nieprawidłowa digitalizacja poligonów w gałęzi głównej](http://hub.qgis.org/issues/14117)
- Nyall Dawson: [BLOKUJĄCY: Mapa cieplna z wyrażeniem powoduje błąd segmentacji](http://hub.qgis.org/issues/14127)
- Nyall Dawson: [BLOKUJĄCY: Odznaczenie jednej podwarstwy w sklasyfikowanej symbolizacji powoduje, że żadne obiekty nie są rysowane](http://hub.qgis.org/issues/14118)
- Nyall Dawson: [WYSOKI PRIORYTET: Nie można wyświetlić obrazu wielokanałowego(np. landsat5,7,8) w systemie windows8](http://hub.qgis.org/issues/13155)
- Nyall Dawson: [BLOKUJĄCY: Obiekty CurvePolygon nie są rysowane](http://hub.qgis.org/issues/14028)
- Nyall Dawson: [BLOKUJĄCY: Narzędzie \"Połącz atrybuty\" nie zmienia wartości po ich wpisaniu](http://hub.qgis.org/issues/14146)
- Nyall Dawson: [WYSOKI: Filtrowanie legendy według zawartości nie działa, gdy moduł renderujący zawiera powielone symbole](http://hub.qgis.org/issues/14131)
- Nyall Dawson: Naprawiono problemy z konwersją modułów renderujących na moduł renderujący oparty na regułach, które powodowały jego nieprawidłowe działanie
- Nyall Dawson: Naprawiono błąd, przez który moduł renderujący według kategorii nie zapisywał zmian w symbolu źródłowym
- Nyall Dawson: [WYSOKI: Zapobieganie awarii kalkulatora rastra przy bardzo dużych rastrach wejściowych](http://hub.qgis.org/issues/13336)
- Nyall Dawson: [WYSOKI: Zmienna \@value koloru wypełnienia prostego symbolu jest błędnie modyfikowana w wyrażeniu opartym na danych](http://hub.qgis.org/issues/14148)
- Nyall Dawson: [WYSOKI: Edycja legendy w kompozytorze wydruków nie działa przy włączonym filtrowaniu](http://hub.qgis.org/issues/11459)
- Nyall Dawson: [NORMALNY: Usuwanie węzłów - niespójne działanie](http://hub.qgis.org/issues/14168)
- Nyall Dawson: Naprawiono obsługę wartości czasu w atrybutach
- Nyall Dawson: Poprawki kolejności przechodzenia klawiszem Tab w oknach dialogowych
- Nyall Dawson: [BLOKUJĄCY: Awaria przy dodawaniu wielu plików z panelu przeglądarki](http://hub.qgis.org/issues/14223)
- Nyall Dawson: [WYSOKI: Narzędzie łączenia zaznaczonych obiektów uszkadza dane, gdy kolumny są zdefiniowane jako \"ukryte\"](http://hub.qgis.org/issues/14235)
- Nyall Dawson: Poprawna obsługa pól LongLong w oknie dialogowym łączenia atrybutów
- Nyall Dawson: Poprawiono mylące wyświetlanie szczegółów obliczeń w oknie dialogowym narzędzia pomiaru (było mylące i niedokładne dla wielu kombinacji układów współrzędnych i jednostek)
- Nyall Dawson: [NORMALNY: maksymalna wartość opcji \"zwiększ rozmiar małych diagramów\" jest niewystarczająca](http://hub.qgis.org/issues/14282)
- Nyall Dawson: [BLOKUJĄCY: powierzchnia nie jest obliczana poprawnie przy włączonej transformacji w locie](http://hub.qgis.org/issues/13209)
- Nyall Dawson: [NORMALNY: niespójne współrzędne szerokości/długości geograficznej w projekcie z odwzorowanym układem współrzędnych](http://hub.qgis.org/issues/9730)
- Nyall Dawson: NORMALNY: umożliwienie obliczania powierzchni i długości w kalkulatorze pól w jednostkach innych niż jednostki mapy [#12939](http://hub.qgis.org/issues/12939) [#2402](http://hub.qgis.org/issues/2402) [#4857](http://hub.qgis.org/issues/4857)
- Nyall Dawson: [NORMALNY: różne wbudowane narzędzia obliczają niespójne wartości powierzchni poligonów](http://hub.qgis.org/issues/4252)
- Nyall Dawson: [NORMALNY: w polach wirtualnych funkcja \$area zawsze oblicza wartości przy ustawieniu elipsoidy \"Brak/planimetryczna\"](http://hub.qgis.org/issues/12622)
- Martin Dobias: warstwa rastrowa wyświetlana jako przypadkowe artefakty
- Martin Dobias: WYSOKI: problemy z renderowaniem wielowątkowym i transformacją w locie [#11441](http://hub.qgis.org/issues/11441) [#11746](http://hub.qgis.org/issues/11746)
- Martin Dobias: [BLOKUJĄCY: regresja w oknie dialogowym \"zapisz jako\" dla plików Shapefile](http://hub.qgis.org/issues/14158)
- Martin Dobias: Powolne wczytywanie tabeli atrybutów w trybie debugowania
- Martin Dobias: [BLOKUJĄCY: Awaria przy zmianie typu modułu renderującego](http://hub.qgis.org/issues/14164)
- Martin Dobias: [WYSOKI: Problemy z niestandardowym modułem renderującym w Pythonie #1](http://hub.qgis.org/issues/14025)
- Martin Dobias: [WYSOKI: Problemy z niestandardowym modułem renderującym w Pythonie #2](http://hub.qgis.org/issues/13973)
- Martin Dobias: Poprawki modułu renderującego 2.5d
- Martin Dobias: [WYSOKI: Długie zawieszenie podczas inicjalizacji przyciągania](http://hub.qgis.org/issues/12578)
- Martin Dobias: [NORMALNY: Wczytywanie ustawień opartych na danych z XML](http://hub.qgis.org/issues/14177)
- Martin Dobias: Napraw DB Manager, aby działał ze SpatiaLite \< 4.2
- Martin Dobias: [NORMALNY: Awaria podczas renderowania w trybie debugowania](http://hub.qgis.org/issues/14369)
- Martin Dobias: BLOKUJĄCY: Napraw zaznaczanie / wyświetlanie opisu w widokach SpatiaLite [#14232](http://hub.qgis.org/issues/14232) [#14233](http://hub.qgis.org/issues/14233)
- Martin Dobias: [BLOKUJĄCY: Napraw przeciąganie i upuszczanie tabel SpatiaLite](http://hub.qgis.org/issues/14237)
- Jürgen Fischer:[Powiększanie do warstwy działa nieprawidłowo podczas edycji warstwy](http://hub.qgis.org/issues/3155)
- Jürgen Fischer:[Proces przeglądarki pomocy działa w tle, mimo że przeglądarka pomocy (a nawet QGIS) nie jest otwarta](http://hub.qgis.org/issues/8305)
- Jürgen Fischer:[Brak ścieżki do plików nagłówkowych Spatialindex w niektórych komponentach](http://hub.qgis.org/issues/13197)
- Jürgen Fischer:[Kompilacja kończy się niepowodzeniem przy próbie wygenerowania qgsversion.h](http://hub.qgis.org/issues/13680)
- Jürgen Fischer:[Konfiguracja widżetu edycji jest zapisywana dwukrotnie](http://hub.qgis.org/issues/13960)
- Jürgen Fischer:[Dodatkowa spacja w operatorze \"IS NOT\" powoduje, że wyrażenie zwraca nieprawidłowe zaznaczenie](http://hub.qgis.org/issues/13938)
- Jürgen Fischer:[QGIS przydziela nadmierną ilość pamięci i ulega awarii podczas edycji umiarkowanie dużych plików Shapefile za pomocą narzędzia węzłów](http://hub.qgis.org/issues/13963)
- Jürgen Fischer:[Reprojekcja dla Francji: użyj ntf_r93.gsb (IGNF:LAMBE itd ..)](http://hub.qgis.org/issues/14101)
- Jürgen Fischer:[Digitalizacja: opcja \"Użyj ponownie ostatnio wprowadzonych wartości atrybutów\" nie powinna nadpisywać kolumny klucza głównego](http://hub.qgis.org/issues/14154)
- Jürgen Fischer:[Problemy w opisie wyrażenia Case](http://hub.qgis.org/issues/14189)
- Jürgen Fischer:[Moduł zapisu danych wektorowych Shapefile: pole daty i czasu zapisywane jako data, co powoduje utratę informacji o czasie](http://hub.qgis.org/issues/14190)
- Jürgen Fischer:[Dodaj pomoc dla niektórych funkcji obsługujących zmienne](http://hub.qgis.org/issues/14259)
- Jürgen Fischer:[Warstwy wirtualne nie działają w narzędziach przetwarzania](http://hub.qgis.org/issues/14313)
- Jürgen Fischer:[Błąd wczytywania pliku definicji warstwy](http://hub.qgis.org/issues/14340)
- Jürgen Fischer:[QgsGeometry::fromWkb nie działa, gdy WKB ma inną kolejność bajtów](http://hub.qgis.org/issues/14204)
- Jürgen Fischer:[Błąd kompilacji w Debianie.](http://hub.qgis.org/issues/14248)
- Jürgen Fischer:[Test PyQgsPostgresProvider zawiesza się, gdy brakuje testowej bazy danych](http://hub.qgis.org/issues/14269)
- Jürgen Fischer:[Dostęp poza zakresem w wkb](http://hub.qgis.org/issues/14315)
- Jürgen Fischer:[Import netCDF w QGIS w systemie Windows odwraca oś Y, a w systemie Linux nie](http://hub.qgis.org/issues/14316) [OSGeo4W #483](https://trac.osgeo.org/osgeo4w/ticket/483)
- Jürgen Fischer:[OSGeo4W: Uruchomienie instalacji offline powoduje awarię instalatora](https://trac.osgeo.org/osgeo4w/ticket/105)
- Jürgen Fischer:[OSGeo4W: Zależności nie są śledzone w systemie Windows Server 2003 x64](https://trac.osgeo.org/osgeo4w/ticket/117)
- Jürgen Fischer:[OSGeo4W: Instalacja z lokalnego pakietu nie sprawdza zależności](https://trac.osgeo.org/osgeo4w/ticket/151)
- Jürgen Fischer:[OSGeo4W: Instalator rozpoczyna pobieranie i instalowanie pakietów, zanim wyświetli listę do wyboru](https://trac.osgeo.org/osgeo4w/ticket/262)
- Jürgen Fischer:[OSGeo4W: Użycie -a dla trybu zaawansowanego powoduje zaznaczenie dwóch ustawień (instalacja z wiersza poleceń)](https://trac.osgeo.org/osgeo4w/ticket/351)
- Jürgen Fischer:[OSGeo4W: Niekończące się pobieranie licencji podczas cichej instalacji szip](https://trac.osgeo.org/osgeo4w/ticket/486)
- Jürgen Fischer:Zakleszczenie dostawcy Oracle
- Jürgen Fischer:naprawa ustawienia ścieżki do SAGA

### Funkcja: Kalkulator pól umożliwia aktualizację geometrii obiektu
Kalkulator pól pozwala teraz aktualizować geometrie obiektów na podstawie wyniku wyrażenia geometrycznego. To wygodny sposób na szybkie wykonywanie takich operacji jak tworzenie bufora wokół grupy zaznaczonych obiektów, a w połączeniu ze wszystkimi nowymi funkcjami geometrii dodanymi w wersji 2.14 znacznie ułatwia modyfikowanie geometrii!

![obraz51](images/entries/ba37e2e778a2349c7099e09fcf648238090d8af4.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Nowe funkcje wyrażeń w wersji 2.14
W wersji 2.14 dodano wiele nowych funkcji wyrażeń:
- `relate`: określa relację geometryczną według modelu DE-9IM, zwracając reprezentację relacji między dwiema geometriami w tym modelu lub sprawdzając, czy relacja DE-9IM odpowiada podanemu wzorcowi.
- funkcja `make_point` przyjmuje teraz opcjonalne wartości z i m, a do tworzenia geometrii PointM dodano nową funkcję `make_point_m`.
- funkcje `m` i `z` do pobierania wartości m i z z geometrii punktowej
- nowe funkcje `make_line` i `make_polygon` do tworzenia geometrii liniowych i poligonowych ze zbioru punktów
- `reverse`, do odwracania kierunku linii
- funkcja `eval`, która może obliczyć wartość ciągu znaków tak, jakby był on samodzielnym wyrażeniem
- funkcja `translate`, do przesuwania geometrii o zadane przesunięcie x/y
- funkcje `darker` i `lighter`, które przyjmują kolor jako argument i przyciemniają go lub rozjaśniają o określoną wartość
- `radians` i `degrees`: do przeliczania kątów między radianami a stopniami
- `point_on_surface`: zwraca punkt na powierzchni geometrii
- `exterior_ring`: zwraca zewnętrzny pierścień geometrii poligonowej
- `is_closed`: zwraca prawdę, jeśli linia jest zamknięta
- nowe funkcje dostępu do geometrii: `geometry_n` (zwraca określoną geometrię z kolekcji), `interior_ring_n` (zwraca pierścień wewnętrzny poligonu)
- `num_geometries`: zwraca liczbę geometrii w kolekcji
- `num_rings`: zwraca liczbę pierścieni w obiekcie o geometrii poligonowej
- `num_interior_rings`: zwraca liczbę pierścieni wewnętrznych poligonu
- `nodes_to_points`, do przekształcania wszystkich węzłów geometrii w geometrię wielopunktową
- `segments_to_lines`, do przekształcania wszystkich segmentów geometrii w geometrię wieloliniową
- `closest_point`: zwraca punkt w geometrii położony najbliżej drugiej geometrii
- `shortest_line`: zwraca najkrótszą możliwą linię łączącą dwie geometrie

`nodes_to_points` i `segments_to_lines` są przeznaczone do stosowania z symbolizacją opartą na generatorze geometrii, np. aby umożliwić wykorzystanie wartości m i z dla węzłów/linii w symbolizacji definiowanej danymi.

Inne ulepszenia:
- geometrie i obiekty mogą być teraz używane w funkcjach warunkowych. Umożliwia to na przykład stosowanie wyrażeń takich jak `case when $geometry then ... else ...` i `case when get_feature(...) then ... else ...`

![obraz52](images/entries/98616590f44281e09aa24f6c30d7f668c8665c31.png.400x300_q85_crop.webp)
## Narzędzia analizy
### Nowość: Więcej statystyk w narzędziu złączania atrybutów
Podczas korzystania z narzędzia złączania wartości atrybutów lub złączania obiektów dostępne są dodatkowe statystyki podsumowujące, których można użyć do ustawienia wynikowych wartości atrybutów. Obejmują one między innymi Q1, Q3, rozstępy międzykwartylowe, wartości większościowe i mniejszościowe oraz liczbę unikalnych wartości.

![obraz27](images/entries/3820507f3bffdaab2bafe7285a8c51791f0b1fdb.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Nowość: Wyświetlanie wartości z/m podczas korzystania z narzędzia identyfikacji
Narzędzie identyfikacji może teraz wyświetlać wszelkie wartości z lub m obecne w identyfikowanych obiektach. Jeśli obiekt jest linią lub poligonem, narzędzie wyświetli numer wierzchołka oraz wartości x/y/z/m dla wierzchołka najbliższego identyfikowanemu punktowi. Narzędzie identyfikacji wyświetla teraz także liczbę części i numer części w przypadku kolekcji.

![obraz28](images/entries/c9813d351340f46e28e6a0cb576a4b2ca72466a9.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Nowość: Ujednolicona obsługa jednostek odległości i powierzchni oraz formatów współrzędnych
W QGIS 2.14 ujednolicono i uproszczono obsługę różnych ustawień dotyczących jednostek odległości, jednostek powierzchni oraz wyświetlania współrzędnych, a same ustawienia przeniesiono do właściwości projektu. Ta zmiana przynosi liczne korzyści, w tym:
- Format współrzędnych określony we właściwościach projektu jest konsekwentnie stosowany wszędzie tam, gdzie współrzędne są wyświetlane użytkownikowi, w tym w wynikach narzędzia identyfikacji oraz na pasku stanu.
- Ustawienie jednostek odległości i powierzchni we właściwościach projektu jest uwzględniane we wszystkich obliczeniach odległości i powierzchni, w tym w narzędziu pomiaru, wynikach identyfikacji oraz przy użyciu funkcji `$area`, `$length` i `$perimeter`.
- Dodano kolejne jednostki powierzchni, w tym jardy kwadratowe, akry, hektary i inne.
- Do narzędzia pomiaru kątów dodano kolejne jednostki kątowe, w tym obroty, minuty i sekundy kątowe.
- Teraz można wyświetlać współrzędne jako szerokość i długość geograficzną na pasku stanu nawet przy korzystaniu z odwzorowanego układu współrzędnych.

![obraz29](images/entries/b086f236720ecb5cac0aa8bb7383275799affff4.png.400x300_q85_crop.webp)

Tę funkcję sfinansowano w ramach sponsorowanego przez QGIS programu naprawiania błędów

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
## Przeglądarka
### Funkcja: Ulepszenia przeglądarki
Przeglądarka QGIS to panel systemu plików, usług sieciowych OGC i połączeń z bazami danych, który pozwala łatwo przeciągnąć i upuścić dowolną warstwę z tych źródeł do obszaru mapy (lub do okna DB Manager). W tej wersji dodano dwa przydatne ulepszenia:
- **W panelu przeglądarki można ukrywać wybrane ścieżki** - pozwala to uporządkować listę źródeł i skupić się tylko na istotnych katalogach.
- **Wczytuj projekty bezpośrednio z przeglądarki** - teraz możesz przeciągnąć i upuścić cały projekt do obszaru mapy QGIS, aby go wczytać.

![obraz30](images/entries/8479ec7c4077c9602d6eacdb11d518bd55922074.png.400x300_q85_crop.webp)

Tę funkcję opracował Nathan Woodrow
## Źródła danych
### Funkcja: Przechowywanie informacji o możliwościach WMS w pamięci podręcznej
QGIS przechowuje teraz żądania WMS `GetCapabilities` w pamięci podręcznej, dzięki czemu przy kolejnym korzystaniu z danej usługi czas odpowiedzi będzie krótszy. Domyślny okres przechowywania w pamięci podręcznej wynosi 24 godziny, ale można go zmienić w zakładce `Network` w oknie dialogowym ustawień QGIS.

![obraz31](images/entries/743840449ddf09f45251e9710e9666cf4da86081.png.400x300_q85_crop.webp)

Tę funkcję opracował Jürgen Fischer
### Funkcja: Rozszerzona obsługa geometrii krzywoliniowych
Dostawca danych tekstowych rozdzielanych separatorami obsługuje teraz ciągi WKT opisujące geometrie krzywoliniowe, a dostawca danych w pamięci (np. \"tymczasowe warstwy robocze\") zyskał pełną obsługę geometrii krzywoliniowych. Ponadto, jeśli QGIS został skompilowany z użyciem biblioteki GDAL w wersji 2.0 lub nowszej, będzie w pełni obsługiwał geometrie krzywoliniowe w obsługiwanych typach plików (np. plikach GML).

![obraz32](images/entries/79f4b8256ab3507b192277c4f14d3bb04423dc52.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Lepsza obsługa pól typu czas oraz data i czas
W QGIS 2.14 ulepszono obsługę pól typu czas oraz data i czas, w tym:
- Pola znaczników czasu w PostgreSQL są poprawnie obsługiwane
- Silnik wyrażeń w pełni obsługuje teraz pola typu czas
- Kreator wyrażeń wyświetla teraz podgląd wyników obliczeń dla dat, czasu, daty i czasu oraz interwałów
- Pola typu czas są w pełni obsługiwane przez warstwy wektorowe oparte na plikach (w zależności od formatu pliku), PostgreSQL, MS SQL Server i tymczasowe warstwy robocze
- Zapis warstw do plików wektorowych zachowa pola typu czas, jeśli format warstwy wektorowej je obsługuje (np. pliki MapInfo .tab)

![obraz33](images/entries/2511118cd31ca53892ef5764cf8e80d9491d131a.png.400x300_q85_crop.webp)

Tę funkcję opracowali Jürgen Fischer i Nyall Dawson
### Funkcja: Obsługa Z/M w dostawcy danych z tekstu rozdzielanego
Dostawca danych z tekstu rozdzielanego obsługuje teraz ciągi znaków WKT zawierające współrzędne Z i M. Na przykład punkt ze współrzędną z i wartością pomiarową można zapisać następująco: `POINT ZM (1 1 5 60)`.

![obraz34](images/entries/41d5c223ac43b4f8f392894109414e9d053c9136.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Grupy transakcyjne podczas edycji danych w postgres
Dodano nową opcję umożliwiającą włączenie edycji transakcyjnej.

Gdy ta opcja jest włączona
- Wszystkie warstwy z tej samej bazy danych są umieszczane w jednej grupie transakcyjnej
- Gdy pierwsza warstwa z grupy zostaje przełączona w tryb edycji, wszystkie pozostałe również automatycznie przechodzą w tryb edycji
- Podczas edycji warstwy zmiany są natychmiast przesyłane do bazy danych, co pozwala od razu uruchamiać wyzwalacze i stosować ograniczenia
- Gdy zmiany w jednej warstwie z grupy transakcyjnej są zatwierdzane, zatwierdzane są zmiany we wszystkich warstwach (transakcja bazy danych)
- Gdy zmiany w jednej warstwie z grupy transakcyjnej są wycofywane, wycofywane są zmiany we wszystkich warstwach (transakcja bazy danych)

Ta funkcja jest obecnie **eksperymentalna**. Jeśli napotkasz jakiekolwiek problemy, prosimy o [ich zgłoszenie](https://www.qgis.org/en/site/getinvolved/development/bugreporting.html).

Obecnie jest to zaimplementowane tylko dla baz danych Postgres.

![obraz35](images/entries/bb8a03f09c9675985409cf4360308509830d38d4.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [SIGE](http://www.sige.ch/)

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch, na podstawie prac Sourcepole](https://opengis.ch)
### Funkcja: Uwierzytelnianie PKI w dostawcy danych Postgres
Z Menedżera uwierzytelniania QGIS, wprowadzonego w wersji 2.12, można teraz korzystać także z dostawcą danych PostGIS. Pozwala to łączyć się z Postgres przy użyciu uwierzytelniania podstawowego lub PKI, z danymi uwierzytelniającymi przechowywanymi w konfiguracji QGIS. Nowe uwierzytelnianie w dostawcy danych Postgres można również stosować w DB Manager.

![obraz36](images/entries/6e8f65042bd5981e585812ce2d957d0c6055ba3f.jpg.400x300_q85_crop.webp)

Tę funkcję sfinansowało [Boundless Spatial](http://boundlessgeo.com)

Tę funkcję opracował Luigi Pirelli
### Funkcja: Warstwy wirtualne
Dynamiczne zapytania SQL można teraz wykonywać na dowolnych warstwach wektorowych, które QGIS potrafi wczytać, nawet jeśli sam format warstwy nie obsługuje zapytań SQL!

Do tego celu dostępny jest teraz nowy rodzaj warstwy wektorowej o nazwie \"warstwa wirtualna\". Warstwę wirtualną można utworzyć, definiując zapytanie do innych warstw w projekcie (z obsługą agregacji i złączeń). Wynikowa warstwa będzie aktualizowanym na bieżąco, dynamicznym widokiem wyniku zapytania, więc wszelkie zmiany w warstwach źródłowych będą automatycznie i natychmiast odzwierciedlane w warstwie wirtualnej!

Obsługiwanym dialektem SQL jest SQLite z funkcjami SpatiaLite. W zapytaniach można również używać funkcji wyrażeń QGIS. Zapytanie może korzystać z dowolnego rodzaju warstw wektorowych, w tym z wielu warstw od różnych dostawców danych w celu tworzenia złączeń.

Obsługę warstw wirtualnych dodano również do DB Manager oraz do panelu narzędzi przetwarzania, w którym dostępne jest nowe narzędzie \'Wykonaj SQL\'.

![obraz37](images/entries/58bc1a2fea31fe8d6ab70ff33c763c9ddac40ade.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [MEDDE (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr)

Tę funkcję opracował [Hugo Mercier / Oslandia](http://oslandia.com)
### Funkcja: Więcej rozszerzeń plików w oknach wyboru pliku dostawców GDAL i OGR
Do obsługi plików wektorowych i rastrowych QGIS korzysta z biblioteki GDAL/OGR. Oznacza to, że niemal każdy format pliku, który można otworzyć za pomocą GDAL lub OGR, można też otworzyć bezpośrednio w QGIS. Dotychczas w oknach wyboru pliku GDAL lub OGR brakowało niektórych rozszerzeń plików, przez co użytkownicy sądzili, że QGIS nie potrafi otwierać ani obsługiwać tych formatów. Aby ograniczyć ten problem, do filtrów w oknach wyboru pliku GDAL i OGR dodano kilka nowych rozszerzeń:

**Dla plików wektorowych:**
- .thf dla francuskiego formatu katastralnego EDIGEO
- .ods dla formatu arkuszy kalkulacyjnych OpenDocument programu LibreOffice
- .xls dla formatu Microsoft Excel
- .xlsx dla formatu Microsoft Excel OpenXML
- .xml dla formatu NAS - ALKIS
- .map dla formatu WAsP
- .pix dla formatu PCIDSK
- .gtm i.gtz dla formatu GPSTrackMaker
- .vfk dla formatu VFK
- .osm i .pbf dla formatu OpenStreetMap
- .sua dla formatu SUA
- .txt dla formatu OpenAir
- .xml dla formatu Planetary Data Systems TABLE
- .htf dla formatu Hydrographic Transfer Format
- .svg dla formatu SVG
- .gen dla ARCGEN
- .sxf dla formatu Storage and eXchange Format
- .pdf dla wektorowego formatu Geospatial PDF
- .sgy i .segy dla formatu SEG-Y
- .seg, .seg1, .sp1, .uko, .ukooa dla formatu SEGUKOOA
- .ovf dla formatu plików wektorowych VRT
- .kmz dla skompresowanego formatu KML (KMZ)
- .db3, .s3db, .sqlite3, .db3, .s3db, .sqlite3 dla formatu SQLite/SpatiaLite
- .sl3 dla formatu SQLite Spatial (FDO)
- CouchDB Spatial (przez URL)

**Dla plików rastrowych:**
- .ovr dla formatu plików rastrowych VRT

![obraz38](images/entries/7a628a66f2f63454bd65fbedda309ff5a7d25f1e.png.400x300_q85_crop.webp)

Tę funkcję opracował [Médéric Ribreux](https://medspx.fr)
### Funkcja: Użycie ST_RemoveRepeatedPoints do upraszczania po stronie serwera dla warstw PostGIS 2.2 (lub nowszego)
Podczas korzystania z instancji PostGIS 2.2 QGIS używa teraz funkcji ST_RemoveRepeatedPoints zamiast ST_SnapToGrid do upraszczania po stronie serwera, zgodnie z opisem [Paula Ramseya](http://blog.cartodb.com/smaller-faster/).

Ta metoda zmniejszy liczbę wierzchołków geometrii, które QGIS musi pobrać z serwera, co przyspieszy renderowanie i zmniejszy wykorzystanie przepustowości między QGIS a serwerem PostgreSQL.

![obraz39](images/entries/bea701efeedd257314f507dfb2689fbf95403095.png.400x300_q85_crop.webp)

Tę funkcję opracował [Michaël Douchin \@kimaidou](http://3liz.com)
## Zarządzanie danymi
### Funkcja: Usunięcie wtyczki SPIT
Wtyczka \"SPIT\" nie jest już dołączana do QGIS, ponieważ nie była już utrzymywana, a DB Manager i algorytmy importu do baz danych modułu przetwarzania oferują większe możliwości.

![obraz40](images/entries/b496fc25b098575ece2a38ea5a601caf75bb51dc.png.400x300_q85_crop.webp)

Tę funkcję opracował Nathan Woodrow
### Funkcja: Eksport do DXF: opcja użycia tytułu zamiast nazwy jako nazwy warstwy DXF w aplikacji i na serwerze
![obraz41](images/entries/e09652676e15a883821ca9b269c03ab0239aacb3.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [miasto Uster](http://gis.uster.ch/)

Tę funkcję opracował Jürgen Fischer
### Funkcja: Możliwość nadpisania typu geometrii w oknie dialogowym „Zapisz jako” dla danych wektorowych
Umożliwia to na przykład zapisanie tabeli bez geometrii Z określonym typem geometrii, tak aby później można było ręcznie dodawać geometrie do wierszy. Wcześniej w QGIS było to możliwe tylko przy użyciu fikcyjnych złączeń lub innych obejść.

Dodano też ustawienia pozwalające wymusić typ wieloczęściowy w pliku wyjściowym lub uwzględnienie wymiaru Z.

![obraz42](images/entries/886630cb835b72865c5442a73a79b46cc5a7b60f.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Złączenia wektorowe są teraz zapisywane w plikach definicji warstw QLR
### Funkcja: Widżet zasobu zewnętrznego
Dostępny jest nowy widżet formularza. Nazywa się \"Zasób zewnętrzny\" i umożliwia pełniejszą obsługę atrybutów przeznaczonych do przechowywania ścieżek do plików. Oto pełne zestawienie funkcji tego widżetu:
- Możesz ustawić **filtr rozszerzeń**, aby wymusić zapisywanie określonych formatów plików. Jeśli filtr jest ustawiony, okno wyboru pliku wyświetli tylko nazwy plików pasujące do filtra (nadal można wybrać dowolny plik, wpisując znak \'\*\' w polu wyszukiwania). Składnia filtra jest taka sama jak w [widżecie Qt QFileDialog::getOpenFileName](https://doc.qt.io/qt-4.8/qfiledialog.html#getOpenFileName).
- Możesz ustawić **domyślną ścieżkę**. Za każdym razem, gdy użytkownik uruchomi widżet, okno wyboru pliku otworzy się w domyślnej ścieżce (jeśli została ustawiona). Jeśli nie ustawiono domyślnej ścieżki, okno wyboru pliku użyje ostatniej ścieżki wybranej w widżecie \"Zasób zewnętrzny\". Jeśli widżet nie był nigdy używany, okno wyboru pliku domyślnie otworzy się w ścieżce projektu.
- Możesz skonfigurować i włączyć **zapisywanie ścieżek względnych**. Pozwala ono zapisać tylko tę część ścieżki, która znajduje się po ścieżce domyślnej (jeśli została ustawiona) lub ścieżce bieżącego projektu. Jest to szczególnie przydatne, gdy chcesz zapisywać długie ścieżki w atrybutach o ograniczonym rozmiarze (takich jak atrybuty tekstowe w plikach Shapefile, których długość jest ograniczona do 254 znaków) lub tworzyć samowystarczalne archiwa projektu i plików danych do rozpowszechniania.
- Kolejną nową funkcją ułatwiającą korzystanie z widżetu jest to, że **ścieżki do plików mogą być teraz wyświetlane jako hiperłącza**. Kliknięcie hiperłącza otworzy powiązany plik bezpośrednio z QGIS. Możesz skonfigurować tę opcję tak, aby wyświetlała pełną ścieżkę do pliku lub tylko jego nazwę. Plik zostanie otwarty w domyślnej aplikacji przypisanej do danego formatu pliku w systemie operacyjnym.
- Możesz też **użyć adresu URL zamiast ścieżki do pliku**. Widżet zinterpretuje go jako adres URL i umożliwi otwarcie powiązanej strony internetowej bezpośrednio w domyślnej przeglądarce internetowej.
- Możesz wybrać **zapisywanie ścieżek do katalogów zamiast ścieżek do plików**.
- Ten widżet zawiera **zintegrowaną przeglądarkę dokumentów**. Możesz jej używać do wyświetlania obrazów lub stron internetowych bezpośrednio w QGIS. Wybór plików dla zintegrowanej przeglądarki będzie obsługiwał wszystkie wymienione wyżej ustawienia.

Więcej informacji o ustawieniach konfiguracji znajdziesz w podpowiedziach w oknie dialogowym konfiguracji.

Głównym celem tego nowego widżetu jest naprawienie i ulepszenie dwóch istniejących widżetów \'Nazwa pliku\' i \'Zdjęcie\' oraz zastąpienie ich jednym, ujednoliconym widżetem. Na razie możesz nadal używać starych widżetów, ale zostaną one wycofane i usunięte w QGIS 3.0. Zalecamy już teraz przełączyć projekty na nowy widżet \'Zasób zewnętrzny\'.

**Autorzy tej funkcji**:
- [Denis Rouzaud](https://github.com/3nids)
- Matthias Kuhn z [OPENGIS.ch](https://opengis.ch)
- [Médéric Ribreux](https://medspx.fr)

![obraz43](images/entries/d20edab2103d774f548a55552ca2dbe20ac39e67.png.400x300_q85_crop.webp)
### Funkcja: Edycja relacji N:M
Dodano możliwość zarządzania danymi w znormalizowanej relacyjnej bazie danych w relacjach N:M (wiele do wielu). W edytorze relacji w formularzu narzędzia do dodawania, usuwania, łączenia i rozłączania działają również na tabeli łączącej, jeśli relacja jest przedstawiona jako relacja N:M.

Konfigurację przeprowadza się na zakładce pól, gdzie dla danej relacji można wybrać drugą relację (jeśli istnieje odpowiednia druga relacja w tabeli łączącej).

**Ograniczenia:**

QGIS nie jest systemem zarządzania bazą danych.

Jego działanie opiera się na założeniach dotyczących używanego systemu baz danych. W szczególności:
- oczekuje zastosowania `ON DELETE CASCADE` lub podobnego mechanizmu w drugiej relacji
- nie ustawia klucza głównego podczas dodawania obiektów. Należy albo poinstruować użytkowników, aby ustawiali go ręcznie, albo - jeśli jest to wartość generowana przez bazę danych - warstwy muszą działać w trybie transakcyjnym

![obraz44](images/entries/9f033883617b01432aae23c35be54070c1a9f5b3.png.400x300_q85_crop.webp)

Tę funkcję sfinansowały Republika i Kanton Neuchâtel, miasto Pully oraz miasto Vevey

Tę funkcję opracował [Matthias Kuhn](http://opengis.ch)
## Wektoryzacja
### Funkcja: Konfigurowalny kolor tymczasowego obrysu
Możesz teraz ustawić szerokość i kolor tymczasowego obrysu używanego podczas digitalizacji.

![obraz45](images/entries/40ef6c2f93c7697133ebede324fe9dafe40f42f0.png.400x300_q85_crop.webp)
### Funkcja: Narzędzie digitalizacji z trasowaniem
Nowe narzędzie digitalizacji z trasowaniem to zaawansowane narzędzie digitalizacji, które pozwala tworzyć obiekty w jednej warstwie przez trasowanie obiektów w innej warstwie.

Narzędzie trasowania:
- wykorzystuje algorytm najkrótszej drogi Dijkstry do znajdowania tras, wzdłuż których można prowadzić trasowanie
- umożliwia trasowanie wzdłuż wielu odrębnych obiektów
- może być używane z narzędziami zaawansowanej digitalizacji (np. zmiany kształtu)
- można je włączać i wyłączać, naciskając klawisz **T** podczas digitalizacji
- działa szybko i jest łatwe w użyciu

Więcej o tej funkcji możesz przeczytać [tutaj](http://www.lutraconsulting.co.uk/blog/2016/02/16/qgis-trace-digitising/) oraz w [tym samouczku](http://www.lutraconsulting.co.uk/products/autotrace/TraceDigitising).

Tę funkcję sfinansowali: The Royal Borough of Windsor and Maidenhead, Neath Port Talbot County Borough Council, Ujaval Gandhi, Surrey Heath Borough Council, Matias Arnold, Northumberland National Park Authority, Buccleuch Estates Limited, Countryscape

![obraz46](images/entries/357ff84cf7685a2686a019ebe42f0012b495f79a.png.400x300_q85_crop.webp)

Tę funkcję opracowała firma [Lutra Consulting](http://www.lutraconsulting.co.uk)
## Etykietowanie
### Funkcja: \"Kartograficzny\" tryb rozmieszczania etykiet punktów
W tym trybie rozmieszczania możliwe położenia etykiet punktów są generowane zgodnie z regułami idealnego rozmieszczania kartograficznego, np. położeniom etykiet nadawane są priorytety w następującej kolejności:
- u góry po prawej
- u góry po lewej
- u dołu po prawej
- u dołu po lewej
- pośrodku po prawej
- pośrodku po lewej
- u góry, nieco w prawo
- u dołu, nieco w lewo

(zgodnie z wytycznymi Krygiera i Wooda (2011) oraz innych wybitnych dzieł kartograficznych)

Priorytet rozmieszczania można również ustawić dla pojedynczego obiektu za pomocą zdefiniowanej na podstawie danych listy pozycji uporządkowanych według priorytetu. Pozwala to także ograniczyć rozmieszczanie do wybranych pozycji, dzięki czemu np. w przypadku obiektów przybrzeżnych można zapobiec umieszczaniu etykiet nad lądem.

![obraz53](images/entries/23cdbb38f45b05ea930fbeec8ad461e2616ef2a9.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Odległość etykiety mierzona od granic symbolu
Gdy to ustawienie jest aktywne, odległość etykiety jest mierzona od granic wyrenderowanego symbolu punktu, a nie od samego punktu. Jest to szczególnie przydatne, gdy rozmiar symbolu nie jest stały, np. gdy jest definiowany na podstawie danych lub gdy w mechanizmie renderującym według kategorii używane są różne symbole.

Należy pamiętać, że to ustawienie jest dostępne tylko w nowym trybie rozmieszczania etykiet punktów „Kartograficzny”.

![obraz54](images/entries/9469a985c317ec310e8506e27da5148cedbb93c0.png.400x300_q85_crop.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Kontrola nad kolejnością renderowania etykiet
W oknie dialogowym właściwości etykietowania dodano nową opcję ustawiania wartości \"z-index\" etykiety. Opcja ta (która obsługuje również nadpisania oparte na danych dla poszczególnych obiektów) określa kolejność renderowania etykiet. Warstwy etykiet o wyższej wartości z-index są renderowane nad etykietami z warstwy o niższej wartości z-index.

Dodatkowo zmodyfikowano logikę tak, że jeśli 2 etykiety mają taką samą wartość z-index, to:
- jeśli pochodzą z tej samej warstwy, mniejsza etykieta będzie zawsze rysowana nad większą
- jeśli pochodzą z różnych warstw, etykiety będą rysowane w tej samej kolejności co same warstwy (tj. zgodnie z kolejnością ustawioną w legendzie)

Wartość z-index można ustawić również dla diagramów (ale nie w oparciu o dane), co pozwala kontrolować kolejność etykiet i diagramów.

Należy pamiętać, że *NIE* umożliwia to rysowania etykiet pod obiektami z innych warstw, a jedynie kontroluje kolejność rysowania etykiet na wierzchu mapy.

![obraz55](images/entries/52f3e941b047714fbaf81adc7a226e4808a82d09.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Faktycznie renderowany symbol jest teraz uwzględniany jako przeszkoda dla etykiet obiektów punktowych
Wcześniej tylko sam obiekt punktowy był traktowany jako przeszkoda dla proponowanych położeń etykiet. Jeśli dla punktu użyto dużego lub przesuniętego symbolu, etykiety mogły nakładać się na ten symbol bez naliczania kosztu związanego z przeszkodą.

Teraz przy wykrywaniu kolizji etykiety z obiektem punktowym uwzględniane są rzeczywisty rozmiar i przesunięcie renderowanego symbolu. Dzięki temu QGIS unika teraz rysowania etykiet na symbolach punktowych w większej liczbie sytuacji.

![obraz56](images/entries/7d4d3117427f938ec3a5a4a1ed013e8e4445db60.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało miasto Uster

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
## Legenda warstwy
### Funkcja: Wklejanie stylu do wielu zaznaczonych warstw lub do wszystkich warstw w grupie legendy
Ta funkcja umożliwia wklejenie stylu jednej warstwy do grupy warstw lub zaznaczonych warstw.

![obraz57](images/entries/63fd1bfff18a108796c400edf127367f30f93c4b.png.400x300_q85_crop.webp)

Tę funkcję opracował Salvatore Larosa
### Funkcja: Filtrowanie legendy za pomocą wyrażenia
Można teraz filtrować elementy legendy za pomocą wyrażenia. Funkcję tę zaprojektowano z myślą o filtrowaniu symbolizacji opartej na regułach lub sklasyfikowanej.

Filtrowanie legendy jest dostępne zarówno w legendzie głównego okna aplikacji, jak i dla elementów legendy w kompozytorze wydruków QGIS.

![obraz59](images/entries/8c957ae820bc98f0a23a7d660abd40264af6e31d.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Agence de l\'Eau Adour-Garonne (Agencja Wodna Adour-Garonne)](http://www.eau-adour-garonne.fr)

Tę funkcję opracował [Hugo Mercier / Oslandia](http://oslandia.com)
## Wydruki map
### Funkcja: Nowe ustawienia filtrowania elementów legendy
Dodano dwa nowe ustawienia filtrowania elementów legendy.

Pierwsza opcja, filtrowanie według wyrażenia, pozwala użytkownikom określić wyrażenie filtrujące obiekty, które mają być widoczne w legendzie. W legendzie pojawią się tylko symbole, którym odpowiada obiekt spełniający warunek wyrażenia.

Druga opcja filtrowania pozwala ograniczyć legendę w kompozytorze wydruków do elementów znajdujących się wewnątrz bieżącego poligonu atlasu.

![obraz58](images/entries/cf32cc889370df205de51af684c4e683c3ec2dc4.png.400x300_q85_crop.webp)

Tę funkcję opracował [Hugo Mercier (Oslandia)](http://oslandia.com/)
### Funkcja: Dodatkowe ścieżki do szablonów kompozytora wydruków
Możesz teraz zdefiniować własne ścieżki, w których QGIS ma szukać szablonów kompozytora wydruków. Oznacza to, że możesz na przykład umieścić zestaw szablonów w udziale sieciowym i udostępnić użytkownikom ten katalog oprócz katalogów lokalnych istniejących w ich systemach. Ścieżkami wyszukiwania szablonów kompozytora wydruków możesz zarządzać w `Settings -> Options -> Composer`

![obraz60](images/entries/bd36891d76ee01ee79e516b0167f403a89fa49de.png.400x300_q85_crop.webp)

Tę funkcję opracował Nathan Woodrow
### Funkcja: Zaznaczanie wielu kompozycji wydruku w menedżerze
Menedżer wydruków umożliwia teraz zarządzanie wieloma kompozycjami wydruku jednocześnie. Możesz teraz otwierać lub usuwać wiele kompozycji naraz, zaznaczając je na liście z użyciem klawisza Ctrl.

![obraz61](images/entries/2603b37c6a6ccec10f56f37951d9494cb44c8d0a.png.400x300_q85_crop.webp)

Tę funkcję opracował [Médéric Ribreux](https://medspx.fr)
## Wtyczki
### Funkcja: Obsługa systemu uwierzytelniania w menedżerze wtyczek
Do menedżera wtyczek dodano obsługę nowego systemu uwierzytelniania. Pozwala to użytkownikom stosować konfiguracje uwierzytelniania do połączeń z repozytoriami wtyczek, a administratorom systemów — tworzyć dostęp wymagający uwierzytelnienia do repozytoriów wtyczek i/lub pakietów wtyczek do pobrania.

![obraz62](images/entries/7b66e68eb37b27b0ecabcab7d0656985e222e8c0.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [Boundless Spatial](http://boundlessgeo.com)

Tę funkcję opracował Larry Shaffer
## Processing
### Nowość: Nowe algorytmy w wersji 2.14
#### Algorytmy geoprzetwarzania QGIS:
- Wygładź: do wygładzania warstw liniowych lub poligonowych.
- Odwróć kierunek linii.

#### Algorytmy geoprzetwarzania GDAL/OGR:
- gdal2tiles: tworzy katalog z kafelkami TMS, plikami KML i prostymi przeglądarkami internetowymi.
- gdal_retile: ponownie dzieli zestaw kafelków na kafelki i/lub tworzy poziomy piramidy kafelkowej.

### Nowość: Testy jednostkowe Q/A
Aby zagwarantować długoterminową stabilność modułu przetwarzania, wprowadzono nową platformę testową.

Algorytmy geoprzetwarzania modułu przetwarzania są uruchamiane po każdej zmianie w kodzie źródłowym QGIS, a wynik jest porównywany z kontrolnym zestawem danych, aby zagwarantować poprawne zachowanie. Daje to natychmiastową informację zwrotną o możliwych regresjach.

Dodawanie kolejnych testów jest możliwe - i pożądane. Możesz przeczytać więcej o tym, [jak wziąć udział](https://www.opengis.ch/2016/02/04/increasing-the-stability-of-processing-algorithms/).

![obraz63](images/entries/4121e58bd51cfe5c8b2c0cd14d1420eaeb1f4473.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [projekt QGIS](https://www.qgis.org)

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funkcja: Ulepszony panel narzędzi
Usunięto uproszczony interfejs i dodano nowy, bardziej przyjazny użytkownikowi system zarządzania dostawcami algorytmów. Wyszukiwarka algorytmów przeszukuje teraz również nieaktywnych dostawców i sugeruje ich aktywowanie.

![obraz64](images/entries/2a135d5384f592e77938c59c0563cc2d0f6c3ebf.jpg.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [Boundless Spatial](http://boundlessgeo.com/)

Tę funkcję opracował Víctor Olaya
### Funkcja: Procesy wsadowe można zapisywać i później odtwarzać w interfejsie przetwarzania wsadowego
![obraz65](images/entries/f8dec7fbc9e74dc3f4078f9710984d44b26c4fa3.jpg.400x300_q85_crop.webp)
### Funkcja: Więcej informacji w oknie dialogowym algorytmu
Wraz z parametrami algorytmu wyświetlany jest teraz krótki opis, który ułatwia zrozumienie jego przeznaczenia.

Przetwarzanie wsadowe można teraz uruchamiać także z okna dialogowego algorytmu, przyciskiem "Uruchom w trybie wsadowym..."

![obraz66](images/entries/c4039a87ddc906921e5e3ce47f8c7aadc7ab2263.jpg.400x300_q85_crop.webp)
### Funkcja: Moduły v.net z GRASS7
Narzędzia przetwarzania w QGIS 2.14 obejmują teraz moduły v.net z GRASS (tylko dla GRASS7). Moduły te to zestaw algorytmów działających na liniowych warstwach wektorowych reprezentujących grafy (sieci). [Graf](https://en.wikipedia.org/wiki/Graph_theory#Graph) to zbiór wierzchołków (lub węzłów albo punktów) połączonych ze sobą zbiorem krawędzi (lub łuków albo linii). Zbiór krawędzi jest często nazywany siecią.

Dzięki modułom v.net można łatwo obliczyć najkrótszą drogę między węzłami danego zbioru w sieci, a nawet wyznaczyć [mapę izochron](https://en.wikipedia.org/wiki/Isochrone_map) dla zbioru punktów centralnych. Można też łatwo rozwiązać [złożony problem komiwojażera](https://en.wikipedia.org/wiki/Travelling_salesman_problem) na podstawie sieci i zbioru węzłów podróży.

Algorytmy v.net często korzystają z liniowej warstwy wektorowej (reprezentującej sieć) oraz warstwy punktowej reprezentującej węzły, których chcesz użyć w obliczeniach. Aby uniknąć problemów, jako warstwy sieci używaj liniowej warstwy wektorowej reprezentującej rzeczywisty graf (krawędzie muszą być połączone w wierzchołkach, bez przecięć między krawędziami). Do obliczania kosztów możesz też użyć dowolnego atrybutu warstwy sieci (wartość atrybutu służy do obliczenia kosztu przebycia krawędzi).

Oto krótkie podsumowanie poszczególnych algorytmów dodanych do narzędzi przetwarzania:
- v.net.alloc: Przypisuje podsieci do najbliższych centrów.
- v.net.allpairs: Oblicza najkrótszą drogę między wszystkimi parami węzłów w sieci.
- v.net.arcs: Tworzy łuki na podstawie pliku punktów.
- v.net.articulation: Wyznacza [punkty artykulacji](https://en.wikipedia.org/wiki/Biconnected_component) w sieci.
- v.net.bridge: Wyznacza [mosty](https://en.wikipedia.org/wiki/Bridge_%28graph_theory%29) sieci.
- v.net.centrality: Oblicza stopień, centralność, pośrednictwo, bliskość i centralność wektora własnego każdego węzła sieci.
- v.net.components: Wyznacza silnie i słabo spójne składowe sieci.
- v.net.connect: Łączy punkty (węzły) z najbliższymi łukami sieci (i w razie potrzeby dodaje krawędzie).
- v.net.connectivity: Oblicza spójność wierzchołkową między dwoma zbiorami węzłów w sieci.
- v.net.distance: Wyznacza najkrótszą drogę przez sieć między dwoma zbiorami węzłów.
- v.net.flow: Oblicza maksymalny przepływ między dwoma zbiorami węzłów w sieci.
- v.net.iso: Wyznacza mapę izochron sieci na podstawie zbioru węzłów.
- v.net.nodes: Wyodrębnia węzły z warstwy sieci/grafu.
- v.net.nreports: Podaje informacje o węzłach.
- v.net.path: Znajduje najkrótszą drogę w sieci między dwoma węzłami.
- v.net.report: Podaje informacje o krawędziach sieci.
- v.net.salesman: Oblicza [ścieżkę komiwojażera](https://en.wikipedia.org/wiki/Travelling_salesman_problem) dla zbioru węzłów sieci.
- v.net.spanningtree: Oblicza [drzewo rozpinające](https://en.wikipedia.org/wiki/Spanning_tree) sieci.
- v.net.steiner: Tworzy [drzewo Steinera](https://en.wikipedia.org/wiki/Steiner_tree_problem) dla sieci i zadanych węzłów.
- v.net.visibility: Tworzy graf widoczności.

Użyj zakładki \"Pomoc\" w każdym algorytmie przetwarzania v.net, aby uzyskać więcej informacji bezpośrednio z [oficjalnej dokumentacji GRASS7](https://grass.osgeo.org/grass70/manuals/topic_network.html).

![obraz67](images/entries/655bbfccc4997a5a3e3d1f5c709da5277eef6000.png.400x300_q85_crop.webp)

Tę funkcję opracował [Médéric Ribreux](https://medspx.fr)
## Programowalność
### Funkcja: Przeprojektowany edytor funkcji wyrażeń
Z automatycznym zapisem

![obraz68](images/entries/b42e959476310932713777f75f5eced4826df20a.png.400x300_q85_crop.webp)
### Funkcja: Zapisywanie kodu inicjalizacyjnego Pythona w projekcie
Dodaje opcję i edytor kodu umożliwiające zapisanie w projekcie kodu inicjalizacyjnego formularza w Pythonie (a także w DB, ponieważ znajduje się on w sekcji stylu)

![obraz69](images/entries/67bad1306d40aa9b32b64f4d025b77649ae2f775.png.400x300_q85_crop.webp)
### Funkcja: Nowe ustawienia filtrowania i sortowania dla QgsFeatureRequest
QgsFeatureRequest umożliwia teraz ustawienie maksymalnej liczby zwracanych obiektów. W wielu przypadkach limit ten jest przekazywany do dostawcy danych, co znacznie zwiększa wydajność, gdy wymagana jest tylko określona liczba obiektów.

Ponadto QgsFeatureRequest umożliwia teraz ustawienie kolejności zwracanych obiektów. Również w tym przypadku sortowanie jest często zlecane dostawcy danych, aby odbywało się \"po stronie serwera\" w celu zapewnienia optymalnej wydajności.

![obraz70](images/entries/6e136c8a4bdf4361b9307f88175369b62d4648d6.png.400x300_q85_crop.webp)
### Funkcja: Ustawienia własnego kodu Pythona w formularzu obiektu
Ta funkcja dodaje więcej ustawień własnego kodu Pythona w formularzu obiektu:
- wczytaj z pliku (za pomocą widżetu wyboru pliku)
- wczytaj ze środowiska (tj. z wtyczki lub funkcji inicjalizującej w Pythonie)
- wprowadź kod bezpośrednio w widżecie wejściowym (nowa opcja)

Ustawienia konfiguracji, w tym własny kod w Pythonie wprowadzony w oknie dialogowym, są zapisywane w projekcie oraz w ustawieniach stylu QML i można je eksportować do DB oraz przywracać z DB.

![obraz71](images/entries/65e82ab529ee1287c631712127e1ac75f78d05c6.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.gov.it/)

Tę funkcję opracował [Alessandro Pasotti (ItOpen)](http://www.itopen.it)
### Funkcja: Nowe klasy PyQGIS w wersji 2.14
### Nowe klasy rdzenia
- [QgsAttributeEditorElement](https://qgis.org/api/classQgsAttributeEditorElement.html)
  - abstrakcyjna klasa bazowa dla dowolnych elementów formularza tworzonego metodą „przeciągnij i upuść”
- [QgsAttributeEditorContainer](https://qgis.org/api/classQgsAttributeEditorContainer.html)
  
  \- kontener edytorów atrybutów, służący do ich wizualnego grupowania w formularzu atrybutów
- [QgsAttributeEditorField](https://qgis.org/api/classQgsAttributeEditorField.html)
  - element służący do wczytywania widżetu pola do formularza
- [QgsAttributeEditorRelation](https://qgis.org/api/classQgsAttributeEditorRelation.html)
  - element służący do wczytywania widżetu edytora relacji do formularza
- [QgsEditFormConfig](https://qgis.org/api/classQgsEditFormConfig.html)
  - przechowuje i ustawia parametry konfiguracji formularzy edycji atrybutów
- [QgsFeatureFilterProvider](https://qgis.org/api/classQgsFeatureFilterProvider.html)
  
  \- udostępnia interfejs do bezpośredniego modyfikowania obiektu QgsFeatureRequest w celu zastosowania dodatkowych filtrów do żądania
- [QgsTracer](https://qgis.org/api/classQgsTracer.html) - umożliwia tworzenie grafów i wyszukiwanie najkrótszej drogi dla warstw wektorowych
- [QgsTransactionGroup](https://qgis.org/api/classQgsTransactionGroup.html)
  - interfejs do grupowania warstw w pojedyncze transakcje edycji
- [QgsUnitTypes](https://qgis.org/api/classQgsUnitTypes.html) -funkcje pomocnicze dla różnych typów jednostek i konwersji między jednostkami (np. jednostkami odległości i powierzchni)
- [QgsVirtualLayerDefinition](https://qgis.org/api/classQgsVirtualLayerDefinition.html)
  - klasa do operowania na definicjach warstw wirtualnych
- [QgsVirtualLayerDefinitionUtils](https://qgis.org/api/classQgsVirtualLayerDefinitionUtils.html)
  - narzędzia pomocnicze do pracy z obiektami QgsVirtualLayerDefinition
- [Qgs25DRenderer](https://qgis.org/api/classQgs25DRenderer.html) -mechanizm renderujący symbole 2.5D
- [QgsGeometryGeneratorSymbolLayerV2](https://qgis.org/api/classQgsGeometryGeneratorSymbolLayerV2.html)
  - warstwa symbolu typu generator geometrii
- [QgsFeatureRequest.OrderByClause](https://qgis.org/api/classQgsFeatureRequest_1_1OrderByClause.html)
  - klasa do określania kolejności sortowania według pola w żądaniach pobrania obiektów
- [QgsFeatureRequest.OrderBy](https://qgis.org/api/classQgsFeatureRequest_1_1OrderBy.html)
  - lista klauzul sortowania uporządkowana według priorytetu

### Nowe klasy GUI
#### Widżety wielokrotnego użytku:
- [QgsExternalResourceWidget](https://qgis.org/api/classQgsExternalResourceWidget.html)
  
  \- widżet do wyświetlania ścieżki pliku z przyciskiem otwierającym okno dialogowe \"otwórz plik\" i opcjonalną możliwością wyświetlania obrazów lub plików HTML
- [QgsFileWidget](https://qgis.org/api/classQgsFileWidget.html) -widżet do wybierania pliku lub katalogu
- [QgsLegendFilterButton](https://qgis.org/api/classQgsLegendFilterButton.html)
  
  \- widżet przycisku narzędziowego umożliwiający włączanie lub wyłączanie filtrowania legendy według zawartości mapy
- [QgsMapCanvasTracer](https://qgis.org/api/classQgsMapCanvasTracer.html)
  
  \- rozszerzenie klasy QgsTracer zapewniające dodatkowe funkcje interakcji z obszarami mapy
- [Qgs25DRendererWidget](https://qgis.org/api/classQgs25DRendererWidget.html)
  - widżet do ustawiania właściwości modułu renderującego 2.5D
- [QgsColorWidgetAction](https://qgis.org/api/classQgsColorWidgetAction.html)
  - akcja widżetu umożliwiająca osadzenie próbnika kolorów w menu

#### Okna dialogowe wielokrotnego użytku:
- [QgsStyleV2GroupSelectionDialog](https://qgis.org/api/classQgsStyleV2GroupSelectionDialog.html)
  - okno dialogowe do grupowania zaznaczeń w stylu
- [QgsGroupWMSDataDialog](https://qgis.org/api/classQgsGroupWMSDataDialog.html)
  - okno dialogowe do ustawiania właściwości grupy WMS
- [QgsOrderByDialog](https://qgis.org/api/classQgsOrderByDialog.html)
  - okno dialogowe do określania kolejności sortowania pól

## QGIS Server
### Funkcja: parametr STARTINDEX w żądaniu WFS GetFeature
`` `STARTINDEX `` jest standardowym parametrem w WFS 2.0, ale w WFS 1.0 stanowi rozszerzenie zaimplementowane w QGIS Server.

`STARTINDEX` pozwala pominąć część obiektów w zbiorze wyników, a w połączeniu z `MAXFEATURES` umożliwia przeglądanie wyników stronami za pomocą WFS GetFeature. Warto pamiętać, że `STARTINDEX=0` oznacza rozpoczęcie od pierwszego obiektu, bez pomijania żadnego.

Tę funkcję opracowała firma [3Liz](http://3liz.com)
### Funkcja: showFeatureCount w GetLegendGraphic
Dodaj niestandardowy parametr **showFeatureCount**, aby dodać liczbę obiektów do legendy. Aby aktywować tę funkcję,**showFeatureCount** można ustawić na *TRUE* lub *1*.

Ta funkcja wymaga wirtualnego serwera X.

![obraz72](images/entries/95f13aa3a1f4cb4ca8cbf7ce30e6bb278e6b9cd8.png.400x300_q85_crop.webp)

Tę funkcję opracowała firma [3Liz](http://3liz.com)
### Funkcja: opcja pozwalająca uniknąć artefaktów renderowania na krawędziach kafelków
![obraz73](images/entries/1ded32aa2bb962fde1b9f00b891b2a04406be621.png.400x300_q85_crop.webp)
### Funkcja: narzędzie do sprawdzania konfiguracji we właściwościach projektu
Aby ułatwić konfigurowanie projektu dla QGIS Server, we właściwościach projektu dodano nowe narzędzie do sprawdzania konfiguracji.

Narzędzie sprawdza, czy występują błędy takie jak:
- powtarzające się nazwy lub krótkie nazwy używane jako nazwy OWS
- nieprawidłowe nazwy OWS
- brakujące kodowania warstw wektorowych

![obraz74](images/entries/c548fc562785f400d3000e7ae1f61705c333026c.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [Ifremer](http://wwz.ifremer.fr/institut_eng/)

Tę funkcję opracowała firma [3Liz](http://3liz.com)
### Funkcja: Możliwości INSPIRE w WMS
We właściwościach projektu użytkownik może:
- aktywować możliwości INSPIRE
- wybrać język usługi spośród 24 języków urzędowych UE + 5 języków regionalnych
- wybrać scenariusz dla metadanych usługi i określić ich parametry

Opis możliwości WMS 1.3.0 odzwierciedla konfigurację INSPIRE.

![obraz75](images/entries/4ee445bcb5e9eab3fb9bf2eda8f9b1b81bbe21c0.png.400x300_q85_crop.webp)

Tę funkcję opracowała firma [3Liz](http://3liz.com)
### Funkcja: Dodawanie krótkich nazw warstwom, grupom i projektowi
Wiele elementów ma zarówno **Nazwę**, jak i **Tytuł**. Nazwa to ciąg znaków używany do komunikacji między maszynami, natomiast Tytuł jest przeznaczony dla ludzi. Na przykład zestaw danych może mieć opisowy Tytuł *Maksymalna temperatura atmosferyczna*, a żądania dostępu do niego mogą używać skróconej Nazwy *ATMAX*.

Użytkownicy mogą już ustawiać tytuł warstw i projektu. W usługach OpenGeospatial Web Services, OWS (WMS, WFS, WCS), nazwa opiera się na nazwie używanej w drzewie warstw. Jest ona raczej etykietą dla ludzi niż nazwą służącą do komunikacji między maszynami.

Aby umożliwić użytkownikom definiowanie Nazwy jako ciągu znaków do komunikacji między maszynami, funkcja ta dodaje:
- pola edycji krótkiej nazwy we właściwościach warstwy
- okno dialogowe danych WMS dla grupy w drzewie warstw (krótka nazwa, tytuł, streszczenie)
- pola edycji krótkiej nazwy we właściwościach projektu
- dodanie do pola edycji krótkiej nazwy walidatora wyrażenia regularnego \"\^\[A-Za-z\]\[A-Za-z0-9.\_-\]\*\", dostępnego za pośrednictwem metody statycznej
- dodanie elementu TreeName w fullProjectSettings

Jeśli dla warstw, grup i projektu ustawiono krótką nazwę, serwer QGIS używa jej jako nazwy warstwy.

![obraz76](images/entries/e2345455bda9f0ed3da5e1c2750d6e2239ab8a86.png.400x300_q85_crop.webp)

Tę funkcję opracowała firma [3Liz](http://3liz.com)
## Styl
### Funkcja: Asystent rozmiaru do zmiany szerokości linii
![obraz77](images/entries/1d891425b0e1b9927ced6aab3e0353aed92608de.png.400x300_q85_crop.webp)
### Funkcja: Obsługa przezroczystości w parametrach kolorów SVG
W plikach SVG niedołączonych do programu należy dodać:

`fill-opacity="param(fill-opacity)"`

and

`stroke-opacity="param(outline-opacity)"`

aby włączyć obsługę przezroczystości.

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Łatwe duplikowanie warstw symbolu
W oknie dialogowym właściwości symbolu dodano nowy przycisk \"Duplikuj\", który umożliwia łatwe duplikowanie warstw symbolu.

![obraz78](images/entries/a6e2ad682852a2fb8b635395ec75f83ef584621d.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Moduł renderujący 2.5D
Dodano interfejs konfiguracji i moduł renderujący, które ułatwiają połączenie wszystkich elementów wymaganych do uzyskania efektu 2.5D.

Umożliwia to konfigurację niektórych ustawień stylu i ma zapewniać łatwy w obsłudze zestaw ustawień.

Ponieważ każda część systemu opiera się na wewnętrznym silniku renderowania i symbolizacji QGIS, wiele elementów można precyzyjnie dostroić. Aby uzyskać dostęp do wszystkich możliwości, wystarczy po utworzeniu zmienić moduł renderujący na stopniowany, sklasyfikowany lub wykorzystujący pojedynczy symbol, co zapewni pełny dostęp do dostosowania stylu do własnych potrzeb.

**Autorzy tej funkcji**:
- Matthias Kuhn z [OPENGIS.ch](https://opengis.ch)

**Tę funkcję sfinansowali**:
- Rada Regionalna Pikardii
- ADUGA
- Miasto Nyon
- Wetu GIT cc

![obraz79](images/entries/8d66f8838011e7bc8fae540d56bf9ef6db20db68.jpg.400x300_q85_crop.webp)
### Funkcja: Możliwość określania kolejności renderowania obiektów
Gdy obiekty muszą być renderowane w określonej kolejności, można ją ustalić za pomocą dowolnego wyrażenia.

Można to skonfigurować w oknie dialogowym ustawień symbolizacji warstwy, wskazując zwykłe pole lub złożone wyrażenie.

Można również wybrać kolejność rosnącą lub malejącą oraz określić, czy wartości NULL mają być na początku, czy na końcu.

Jeśli to możliwe, żądanie zostanie wysłane do bazy danych (zależy to od złożoności wyrażenia oraz dostawcy danych warstwy). Jeśli nie można wysłać żądania do bazy danych, sortowanie zostanie wykonane na komputerze lokalnym.

Mechanizm renderujący 2.5D wykorzystuje tę funkcję do renderowania obiektów na podstawie ich odległości od \"kamery\".

Ta funkcja jest również dostępna dla wtyczek:

    layer.getFeatures( QgsFeatureRequest().setOrderBy( 'name' ) ) -- alphabetical by name
    
**Funkcję opracował**: Matthias Kuhn z [OPENGIS.ch](https://opengis.ch) **Funkcję sfinansowali**: Rada Regionalna Pikardii, ADUGA, Miasto Nyon, Wetu GIT cc

![obraz80](images/entries/e06cf21a35e070a28ce5b3b98c92f2fb1c1b881d.png.400x300_q85_crop.webp)

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funkcja: Symbole generatora geometrii
Symbole generatora geometrii pozwalają używać silnika wyrażeń do modyfikowania geometrii przed renderowaniem, a nawet tworzenia nowych geometrii podczas renderowania na podstawie atrybutów obiektów.

Można przy tym korzystać z różnego rodzaju operatorów przestrzennych, takich jak buforowanie, przesunięcie, wyznaczanie przecięcia czy wyciąganie, z parametrami opartymi na atrybutach, wyłącznie na potrzeby renderowania, bez faktycznej modyfikacji danych w źródle.
### Przykłady
#### Przesunięcie geometrii
Wykorzystywane do renderowania dachu w module renderującym 2.5D

    translate( $geometry, 10, 10 )
    
#### Styl wypełnienia obramowania poligonu
Generuje to poligon przedstawiający obrys pierwotnego poligonu (przykładowy obraz)

    difference( buffer( $geometry , 250 ), buffer( $geometry, -250 ) )
    
Różne warstwy symbolu mogą zawierać różne generatory geometrii, co pozwala wyświetlać jednocześnie różne wersje geometrii. Przykładem jest moduł renderujący 2.5D.

![obraz81](images/entries/b06b6bc93644c051c13de162b45d9486b7af769a.png.400x300_q85_crop.webp)

Tę funkcję sfinansowały Rada Regionalna Pikardii, ADUGA, miasto Nyon oraz Wetu GIT cc

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
## Interfejs użytkownika
### Funkcja: Możliwość odświeżania tabeli atrybutów
Dostępna jest teraz opcja ponownego wczytania atrybutów w tabeli atrybutów.

![obraz82](images/entries/4623399cb1f63e2c6fa80c72a6aea17b6c63bb3e.png.400x300_q85_crop.webp)
### Funkcja: Ustawianie kolorów symboli modułu renderującego i klas bezpośrednio z menu kontekstowego legendy
W menu pojawia się widżet koła barw, który pozwala interaktywnie edytować kolor symbolu bez otwierania choćby jednego okna dialogowego!

![obraz83](images/entries/3159457a414ea61f8f40659af5c9561882a44fe1.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Edycja symboli legendy bezpośrednio w drzewie warstw
Dodano nową pozycję \"edytuj symbol\" do menu otwieranego prawym przyciskiem myszy dla potomnego elementu legendy modułu renderującego (np. kategorii w przypadku modułu renderującego według kategorii). Jej wybranie otwiera okno dialogowe edytora symboli, które umożliwia bezpośrednią edycję symbolu klasy. Jest to znacznie szybsze niż otwieranie właściwości warstwy i przechodzenie do zakładki stylu. Możesz też dwukrotnie kliknąć element potomny, aby od razu otworzyć edytor symboli.

![obraz84](images/entries/e7b2447e329507f0b27e855111ffa038b1ccc353.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)
### Funkcja: Pokazywanie/ukrywanie wszystkich elementów legendy za pomocą menu kontekstowego
Umożliwia włączanie/wyłączanie wszystkich elementów symboli dla warstw sklasyfikowanych/stopniowanych/opartych na regułach za pomocą menu otwieranego po kliknięciu elementu prawym przyciskiem myszy. Wcześniej trzeba było przełączać każdy element ręcznie, jeden po drugim.

![obraz85](images/entries/c526cf9c28c92dde193490a2707c1fe2e0a58ea6.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson](http://nyalldawson.net)

{{<content-end >}}
