---
HasBanner: false
draft: false
releaseDate: '2023-10-29'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 3.34
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 3.34{#changelog334 }
![obraz0](images/entries/334splash.webp)

Data wydania: 2023-10-29

Przedstawiamy QGIS 3.34, główne wydanie projektu QGIS, które znacząco rozszerza możliwości QGIS — otwartego oprogramowania do analizy i wizualizacji danych geoprzestrzennych.

To wydanie zawiera liczne ulepszenia istniejących interfejsów API, wyrażeń i narzędzi, zmiany w układach wydruku oraz ulepszenia ustawień renderowania zarówno w 2D, jak i 3D.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć film z najważniejszymi nowościami w serwisie YouTube pod adresem <https://www.youtube.com/watch?v=LHFVo0edaXE>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/LHFVo0edaXE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy wsparli projekt mniejszymi lub większymi wpłatami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby poznać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę obecnych sponsorów zamieszczamy poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.
## Kafle 3D Cesium
Dzięki grantowi w ramach ekosystemu projektu [Cesium](https://www.cesium.com/) QGIS obsługuje teraz wczytywanie treści 3D w formacie Cesium 3D Tiles! Kafelki można wczytywać z lokalnych lub zdalnych źródeł danych (w tym z platformy Cesium ion oraz z fotorealistycznych kafelków Google Earth) i są one widoczne zarówno w widokach mapy 2D, jak i 3D. W widokach 2D użytkownicy mogą sterować wyglądem zawartości kafelków, wyświetlając je z oryginalnymi teksturami lub w widoku szkieletowym ich geometrii, a także ustawiać żądany poziom szczegółowości zarówno w widokach 3D, jak i 2D.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/lvl8zVZ8glY" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Tę funkcję opracowali [Martin Dobias](https://github.com/wonder-sk) i [Nyall Dawson](https://github.com/nyalldawson)
## Narzędzia mapy
### Funkcja: Opcjonalne wymuszanie \"kropki\" jako separatora dziesiętnego w narzędziu pomiaru
Do narzędzia pomiaru dodano nowe pole wyboru `Always use decimal point`. Ta opcja zapewnia kopiowanie pomiarów i współrzędnych do schowka z kropką jako separatorem dziesiętnym, nawet jeśli bieżące ustawienia regionalne używają przecinka.

Umożliwia to kopiowanie danych rozdzielanych przecinkami (csv) nawet wtedy, gdy ustawienia regionalne użytkownika używają przecinka jako separatora dziesiętnego.

![obraz1](images/entries/ec6084247b2b698045a783e2b007b0e0dde90ddd.webp)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Nowość: Podświetlanie zidentyfikowanych pikseli rastra podczas korzystania z narzędzia identyfikacji
QGIS wyświetla teraz w obszarze mapy geometrię zidentyfikowanego obiektu dla pikseli rastra. Odpowiada to dotychczasowemu działaniu narzędzia identyfikacji w przypadku obiektów wektorowych, kafelków wektorowych i chmur punktów.

Jest to przydatne podczas identyfikacji rastra, który zawiera obszary z pikselami o podobnych kolorach, gdy trudno wzrokowo określić dokładny zasięg piksela.

![obraz2](images/entries/dc219caa150c9bbcb15aece90744f63e54ec25a1.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wyświetlanie wiersza/kolumny rastra dla klikniętego punktu w wynikach identyfikacji
Podczas korzystania z narzędzia identyfikacji na warstwach rastrowych wyniki pochodne będą teraz zawierać numer wiersza i kolumny zidentyfikowanego piksela.

![obraz3](images/entries/0889d275dfefea4c7c7d13ebc5dc6fd237573076.webp)

Tę funkcję opracowali [Hannes i Nyall Dawson](https://github.com/kannes)
## Styl
### Funkcja: Ustawienia nadpisywania koloru i symbolu zaznaczenia dla warstw wektorowych
Nowe ustawienia renderowania warstw pozwalają użytkownikom określić kolor i symbol, które będą używane do wyróżniania zaznaczonych obiektów zamiast domyślnych ustawień systemu lub projektu.

To ustawienie definiuje się dla każdej warstwy. Pozwala ono poprawić widoczność zaznaczonych obiektów przez zastosowanie jawnie określonej symbolizacji.

Jest to przydatne w różnych sytuacjach, między innymi gdy:
- Warstwa używa koloru lub stylu symbolu zgodnego z symbolizacją zaznaczenia, przez co zaznaczenie obiektów jest niewidoczne
- Warstwa liniowa używa symbolu cienkiej linii, a zmiana koloru zaznaczonych linii nie zapewnia ich wystarczającej widoczności
- W warstwach o złożonej symbolizacji (takiej jak wypełnienia rastrowe/ gradientowe/ linie/ wypełnienia gradientem od krawędzi z paletą kolorów) domyślny kolor zaznaczenia nie był stosowany. W takich sytuacjach użytkownik może teraz określić prostszy symbol dla zaznaczonych obiektów w warstwie.

![obraz4](images/entries/c648e5905c6c69e7a1e7c1dc91e3a15de1c8d523.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Etykietowanie
### Funkcja: Włączanie i wyłączanie etykiet warstw kafelków wektorowych
Użytkownicy mogą teraz włączać i wyłączać etykiety warstw kafelków wektorowych za pomocą panelu stylizacji warstwy kafelków wektorowych oraz menu kontekstowego warstwy w drzewie warstw w panelu warstw, tak jak w przypadku warstw wektorowych.

Umożliwia to dodanie do API `QgsVectorTileLayer` nowych funkcji, które odwzorowują funkcjonalność dostępną już w `QgsVectorLayer`.

![obraz5](images/entries/9e04c9c98886edf1d34eeb9750dc8f5c94946b51.gif)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Renderowanie
### Funkcja: \"Przyklejone\" ozdobniki mapy
Dynamiczne ozdobniki mapy są teraz renderowane na przezroczystej nakładce, co zapobiega ponownemu renderowaniu ozdobników (takich jak tytuł czy podziałka) podczas nawigacji. `QgsMapDecoration` zawiera teraz także `hasFixedMapPosition`, co pozwala przypisać ozdobnikowi stałe położenie geograficzne.

![obraz6](images/entries/00e6bc11fa3025317740f955962ef50cc1b95336.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Dodanie profilera renderowania mapy
Narzędzia do profilowania na potrzeby debugowania/ prac programistycznych zostały rozszerzone o nowy profil \"renderowanie mapy\" (obok istniejących profili uruchamiania i wczytywania projektu).

Dzięki temu narzędziu użytkownicy mogą zidentyfikować wąskie gardła w renderowaniu mapy i ustalić dokładnie, które warstwy powodują długie przerysowywanie mapy.

![obraz7](images/entries/50fd809522d42944942ca7a059807f59fdcec5d2.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie wyboru dwóch różnych trybów opcji \"Odświeżaj warstwę w określonych odstępach czasu\"
Podczas korzystania z opcji \"Odświeżaj warstwę w określonych odstępach czasu\" dla warstw wektorowych poprzednie wersje QGIS jedynie przerysowywały warstwę (na potrzeby animacji itp.), bez odświeżania danych ze źródła danych.

Dodano nowy widżet, który umożliwia użytkownikom wybór ustawień odświeżania warstwy zgodnie z preferowanym sposobem jej wykorzystania:
- \"Wczytaj dane ponownie\": Warstwa zostanie całkowicie odświeżona. Wszystkie dane z pamięci podręcznej zostaną odrzucone i ponownie pobrane od dostawcy danych. Ten tryb może spowolnić odświeżanie mapy.
- \"Tylko przerysuj warstwę\": Ten tryb jest przydatny w animacjach lub gdy styl warstwy powinien być aktualizowany w regularnych odstępach czasu. Aktualizacje widoku mapy są odraczane, aby uniknąć wielokrotnego odświeżania, jeśli więcej niż jedna warstwa ma ustawiony interwał automatycznej aktualizacji.

![obraz8](images/entries/e0b0d4561cf7963d9a16bef9f77ea8214fe15f7b.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Funkcje 3D
### Funkcja: Możliwość konfiguracji limitu pamięci GPU
Użytkownicy mogą teraz ustawiać limit pamięci GPU dla każdej warstwy (wcześniej wynosił on niezmiennie 500MB na encję/ warstwę)

Po osiągnięciu limitu wyświetlane jest również ostrzeżenie, co powinno pomóc w rozwiązywaniu problemów z dużymi scenami.

Ta funkcja jest przydatna dla użytkowników pracujących z dużymi scenami 3D, które wyczerpują dostępne zasoby pamięci GPU.

![obraz9](images/entries/161c61a6ec3ca078e4483279c54f25319bed2c20.webp)

Tę funkcję opracował [Martin Dobias](https://github.com/wonder-sk)
### Funkcja: Dodanie obsługi boundingbox3d
W odpowiednich klasach geometrii są teraz dostępne dodatkowe metody API `boundingBox3D` i `calculateBoundingBox3D`, a metody `boundingBoxIntersects` rozszerzono o obsługę sprawdzania przecięć zasięgów 3D.

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## Układy wydruku
### Funkcja: Zaznaczanie wielu elementów układu
Nowa funkcja umożliwia jednoczesne zaznaczanie wielu elementów na liście elementów w układach wydruku.

Usprawnia to także korzystanie z istniejącej funkcji wizualnego zaznaczania wielu elementów, utrzymując synchronizację zaznaczenia elementów z ich listą.

![obraz10](images/entries/85d915ba102341669b4ccccab308a987b0927d68.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Numer strony układu widoczny we właściwościach strony
Gdy układ ma więcej niż jedną stronę, numer bieżącej strony będzie wyświetlany w nagłówku sekcji właściwości elementu w formacie `page_number`/`pagecount`.

![obraz11](images/entries/367986f087f878b47fe1296fcd8143ef677b3430.webp)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Automatyczne otwieranie wyeksportowanych układów
W ustawieniach eksportu do formatów PDF, SVG i obrazów dodano nowe pole wyboru \"Otwórz plik po wyeksportowaniu\". Po jego zaznaczeniu program spróbuje automatycznie otworzyć plik wyjściowy po zakończeniu eksportu.

Do otwarcia pliku zostanie użyta domyślna aplikacja skonfigurowana w systemie dla danego typu pliku (za pomocą `QDesktopServices::openUrl`). Funkcja ta wykorzysta API ustawień użytkownika, aby zapamiętać wybór dla aktywnego profilu użytkownika.

![obraz12](images/entries/502d122401e26d6dca10146dbdb9ccd1b01e8bd3.webp)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Wyrażenia
### Funkcja: Dodanie funkcji wyrażeń obliczającej azymut
Dodano nową funkcję `bearing`, która oblicza azymut (w radianach) między dwoma punktami.

Azymut jest wyznaczany w danym układzie współrzędnych i mierzony zgodnie z ruchem wskazówek zegara na danej elipsoidzie.

![obraz13](images/entries/a1d3176b8434f43bb248926df46c406f4b5f2625.webp)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funkcja: Dodanie \"layer_crs_ellipsoid\"
Wyrażenia QGIS obejmują teraz zmienną warstwy `layer_crs_ellipsoid`, a także właściwość `crs_ellipsoid` dostępną za pośrednictwem funkcji `layer_property`. Zwracaną wartością będzie akronim elipsoidy układu współrzędnych warstwy.

![obraz14](images/entries/25fa0e9a64d6d1ea6b22e0e9b29ced356bbc96c8.webp)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Wektoryzacja
### Funkcja: Lepsze rozpoznawanie typów przy \"unikaniu nakładania\"
Podczas digitalizacji obiektów z opcją \"unikaj nakładania\" QGIS lepiej radzi sobie z automatycznym dostosowywaniem typu obiektu i wyświetla bardziej zrozumiałe komunikaty informujące użytkowników o automatycznych działaniach.

Przykładem jest digitalizacja poligonu wieloczęściowego na docelowej warstwie poligonów jednoczęściowych — takiego obiektu nie można zapisać. QGIS automatycznie zachowa teraz tylko największą część geometrii i zapyta użytkowników, czy przywrócić dodatkowe obiekty jako poligony jednoczęściowe.

Zapobiega to digitalizacji poligonów \"szczątkowych\" i frustracji związanej z niewłaściwymi typami obiektów.

![obraz15](images/entries/e86392da95484a83eb7edbfd554526865d4195ff.gif)

Tę funkcję opracował [Matthias Kuhn](https://github.com/m-kuhn)
## Zarządzanie danymi
### Funkcja: Ulepszona obsługa istniejących plików przy zapisywaniu obiektów wektorowych
Podczas korzystania z algorytmu zapisywania obiektów wektorowych do pliku QGIS poinformuje użytkowników o domyślnym sposobie postępowania z istniejącymi plikami (nadpisanie pliku) i umożliwi wybór spośród innych sposobów (takich jak nadpisanie warstwy lub dołączenie nowych obiektów do istniejącej warstwy)

Znacznie ułatwia to użytkownikom zarządzanie danymi w formatach opartych na płaskich plikach, takich jak GeoPackage, a jednocześnie minimalizuje ryzyko utraty danych lub niepożądanych skutków ubocznych.

![obraz16](images/entries/2eaef470fbd823689e50cfd9fde3a747b888bc83.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Zachowywanie relacji kopiowanych obiektów
Nowa funkcja zapewnia, że obiekty kopiowane w obrębie tej samej warstwy nadal będą uwzględniać siłę relacji w projekcie.

Podczas kopiowania obiektów w obrębie tej samej warstwy wektorowej za pomocą mapy, tabeli atrybutów lub narzędzia kopiowania/przenoszenia obiektów QGIS będzie teraz śledzić wszystkie relacje w otwartym projekcie i duplikować obiekty z zachowaniem tych relacji.

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Narzędzia analizy
### Funkcja: Obsługa opisu kanału rastra
QGIS będzie teraz wyświetlać opisy kanałów w zakładce symbolizacji warstw rastrowych, oprócz numeru kanału.

![obraz17](images/entries/5a45eb1db489ef62f677a745efcca6c07935c4e8.webp)

Tę funkcję sfinansował Summer is getting warmer and warmer.

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Processing
### Funkcja: Ustawienie antyaliasingu we wtyczce przetwarzania kafelków rastrowych
Do narzędzia przetwarzania \"Generuj kafelki XYZ\" dodano nowy parametr \"Włącz antyaliasing\".

Ta opcja będzie domyślnie włączona (zachowując dotychczasowe działanie), ale pozwoli użytkownikom wyłączyć antyaliasing treści mapy.

![obraz18](images/entries/9c9b07222673e23caf2dcc73ff1db8a8f9257106.webp)

Tę funkcję opracował [ASAI Hitoshi](https://github.com/hito-asa)
### Funkcja: Pola row_index i col_index w narzędziu Utwórz siatkę
Do wyników algorytmu przetwarzania \"Utwórz siatkę\" dodano pola `row_index` i `col_index`. Pola są dodawane do wszystkich wyników typu punkt, prostokąt i sześciokąt.

Wartości pól są liczbami całkowitymi, których numeracja zaczyna się od 0 i rośnie od lewej do prawej (indeks kolumny) oraz od góry do dołu (indeks wiersza).

![obraz19](images/entries/54157595e9bf9c58b4b906ea28b3c335a737696b.webp)

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)
### Funkcja: Nowy algorytm \'Oblicz wyrażenie\' do użycia w modelach
Nowy algorytm \"Oblicz wyrażenie\" obliczy wynik wyrażenia QGIS i udostępni go do wykorzystania w innych częściach modelu.

Eliminuje to potrzebę wielokrotnego używania tego samego wyrażenia w modelu, gdy ten sam wynik jest potrzebny więcej niż raz, a także umożliwia dodatkowe zastosowania (takie jak generowanie stałej wartości znacznika czasu do wykorzystania w całym modelu).

![obraz20](images/entries/90b9d8da0ec1f13c638525cedd360a5c65d89c1a.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie algorytmu do konwersji zawartości pliku GLTF/GLB na standardowe obiekty warstwy wektorowej
QGIS umożliwia teraz konwersję zawartości kafelków 3D w formatach GLTF i GLB na formaty edytowalnych obiektów wektorowych.

![obraz21](images/entries/6c95d6382b9e6abe72607df57dfefb8a4d9e8442.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Przeniesienie narzędzia SAGA \"Filtr NMT (oparty na nachyleniu)\" do natywnego algorytmu QGIS
Narzędzie SAGA [Filtr NMT](https://saga-gis.sourceforge.io/saga_tool_doc/8.1.0/grid_filter_7.html) zostało przeniesione do natywnego algorytmu QGIS.

![obraz22](images/entries/740fdd036b19e5e0d2c13493d66e785fca89b46a.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Opcje projektu i programu
### Funkcja: Czyszczenie listy ostatnio otwieranych projektów
Na dole menu `Project → Open Recent` jest teraz dostępna akcja \"Wyczyść ostatnio otwierane\", która usuwa z menu wszystkie odpięte projekty.

Dostępne jest również dodatkowe menu kontekstowe, które umożliwia usuwanie pojedynczych projektów z listy ostatnio otwieranych projektów, a także wykonywanie poleceń \"Przypnij\" i \"Odepnij\" dla poszczególnych pozycji.

Stan będzie synchronizowany między menu ostatnio otwieranych projektów a stroną powitalną QGIS.

![obraz23](images/entries/4ff4dd8614e4857810fc1b636d8700b143ec98b6.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Kod autoryzacyjny OAUTH2 z PKCE
Dodano implementację Proof Key for Code Exchange (PKCE, [RFC 7636](http://tools.ietf.org/html/rfc7636)) dla przepływów OAUTH2 z [kodem autoryzacyjnym](https://oauth.net/2/grant-types/authorization-code/), zwiększając odporność na ataki CSRF i ataki polegające na wstrzykiwaniu kodu.

Tę funkcję sfinansowało Comune di Roma

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Ustawianie domyślnych wartości przetwarzania z pliku konfiguracyjnego QGIS
QGIS umożliwia teraz konfigurowanie wartości domyślnych narzędzi z interfejsem graficznym w środowisku przetwarzania QGIS za pomocą parametrów określonych w pliku ustawień QGIS.ini.

Pozwala to skonfigurować wartości domyślne niektórych algorytmów dla konkretnego użytkownika lub całej organizacji. Na przykład, aby ustawić domyślną wartość parametru GRID_SIZE (dokładność) w algorytmie przecięcia, można dodać następującą konfigurację do pliku `QGIS/QGIS3.ini` w katalogu głównym aktywnego profilu użytkownika:

    [Processing]
    DefaultGuiParam\native%3Aintersection\GRID_SIZE=0.01
    
Gdy użytkownik z taką konfiguracją otworzy odpowiedni panel narzędzi, aby uruchomić algorytm, wartość domyślna zostanie ustawiona automatycznie.

Tę funkcję opracował [mhugent](https://github.com/mhugent)
## Wykresy profili
### Funkcja: Dodanie ustawienia koloru tła wykresów przekroju wysokościowego
Ta opcja (dostępna na nowej zakładce Ustawienia → Ustawienia → Wysokość) pozwala użytkownikom ustawić określony kolor tła profili wysokościowych.

Może to poprawić czytelność wykresu dla niektórych zestawów danych, np. chmur punktów z kolorami RGB, gdy domyślny kolor tła jest zbyt podobny do kolorów punktów, by można je było łatwo rozróżnić.

To ustawienie wymaga włączenia przez użytkownika — domyślnie profile wysokościowe będą nadal wyświetlane ze standardowym systemowym kolorem tła.

![obraz24](images/entries/e3bae5cc601894eca9775d5603cc3af6bd03c747.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Źródła danych
### Funkcja: Wykrywanie relacji dla dostawcy danych Oracle
QGIS obsługuje teraz automatyczne wykrywanie relacji dla dostawcy danych Oracle.

![obraz25](images/entries/951d7ccce5b34532595a21373d721f581938c65b.webp)

Tę funkcję sfinansowała Métropole de Lille

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
## Wtyczki
### Funkcja: Usunięcie interaktywnej powłoki z wtyczki GRASS C++
Ze względów związanych z utrzymaniem oprogramowania z przyszłych wydań usunięto interaktywną powłokę wtyczki GRASS C++ oraz osadzony komponent QTermWidget.

Przewiduje się, że dalszy rozwój i utrzymanie wtyczki przetwarzania GRASS będą traktowane priorytetowo, a udostępnianie interaktywnej powłoki GRASS nie jest kluczową funkcją samego QGIS, lecz czymś, czym użytkownicy mogą zarządzać poza programem.

Więcej szczegółów na temat tego uporządkowania funkcjonalności można znaleźć w [propozycji zmian](https://github.com/qgis/QGIS/pull/53597).

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Programowalność
### Funkcja: Eksport zawartości modelu profilera czasu wykonania w postaci tekstu
Dodano nową funkcję umożliwiającą eksport bieżącej zawartości modelu profilera czasu wykonania (`QgsRuntimeProfiler`) w postaci wielowierszowego ciągu znaków.

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandro Pasottiego (itOpen / qcooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| QGIS nie może połączyć się z MySQL, jeśli hasło użytkownika zawiera przecinki. | [#54493](https://github.com/qgis/QGIS/issues/54493) | [PR #54573](https://github.com/qgis/QGIS/pull/54573) | Nie |
| Serwer WFS QGIS będzie szukać pliku .qgz w niewłaściwym miejscu, jeśli ścieżka zawiera \"map\" | [#54533](https://github.com/qgis/QGIS/issues/54533) | [PR #54639](https://github.com/qgis/QGIS/pull/54639) | [PR #54855](https://github.com/qgis/QGIS/pull/54855) |
| Przezroczystość/krycie warstwy rastrowej nie są zapisywane w zapisanym stylu | [#54496](https://github.com/qgis/QGIS/issues/54496) | [PR #54644](https://github.com/qgis/QGIS/pull/54644) | [PR #54854](https://github.com/qgis/QGIS/pull/54854) |
| Nieprawidłowa widoczność warstw w WMS GetPrint z ATLAS_PK w wersjach \>= 3.22 | [#54475](https://github.com/qgis/QGIS/issues/54475) | [PR #54651](https://github.com/qgis/QGIS/pull/54651) | [PR #54663](https://github.com/qgis/QGIS/pull/54663) |
| Błąd zapisu zmian w geometrii PostGIS, gdy tabela zawiera również dane typu geography | [#54572](https://github.com/qgis/QGIS/issues/54572) | [PR #54664](https://github.com/qgis/QGIS/pull/54664) | [PR #54714](https://github.com/qgis/QGIS/pull/54714) |
| Nie można odejmować ani dodawać kątów od czasu dodania symbolu stopni | [#54501](https://github.com/qgis/QGIS/issues/54501) | [PR #54687](https://github.com/qgis/QGIS/pull/54687) | N/A |
| WCS — zachowaj niedostępne warstwy | [#54702](https://github.com/qgis/QGIS/issues/54702) | [PR #54707](https://github.com/qgis/QGIS/pull/54707) | N/A |
| Legenda taksonów z mapy przy użyciu atlasu | [#54654](https://github.com/qgis/QGIS/issues/54654) | [PR #54692](https://github.com/qgis/QGIS/pull/54692) | N/A |
| Pole numeryczne odstępu między kolumnami legendy nie pozwala ustawić wartości powyżej 99.99 jednostek | [#54682](https://github.com/qgis/QGIS/issues/54682) | [PR #54709](https://github.com/qgis/QGIS/pull/54709) | N/A |
| Błąd geometrii w bazie danych SpatiaLite | [#54662](https://github.com/qgis/QGIS/issues/54662) | [PR #54734](https://github.com/qgis/QGIS/pull/54734) | N/A |
| Dzielenie geometrii MultiLineString daje dziwne wyniki | [#54155](https://github.com/qgis/QGIS/issues/54155) | [PR #54744](https://github.com/qgis/QGIS/pull/54744) | [PR #54851](https://github.com/qgis/QGIS/pull/54851) |
| Otwórz projekt, następnie właściwości warstwy, zamknij je, zamknij projekt: QGIS uważa, że coś się zmieniło | [#54741](https://github.com/qgis/QGIS/issues/54741) | [PR #54757](https://github.com/qgis/QGIS/pull/54757) | N/A |
| Pole szerokości tabel atrybutów w układach wydruku uwzględnia ustawienia regionalne tylko podczas edycji | [#54204](https://github.com/qgis/QGIS/issues/54204) | [PR #54769](https://github.com/qgis/QGIS/pull/54769) | [PR #54781](https://github.com/qgis/QGIS/pull/54781) |
| Menedżer źródeł danych - Przeglądarka: brak przycisków Zamknij i Pomoc | [#54171](https://github.com/qgis/QGIS/issues/54171) | [PR #54770](https://github.com/qgis/QGIS/pull/54770) | N/A |
| Port 0 w adresie URI wywołania zwrotnego OAuth2 | [#54562](https://github.com/qgis/QGIS/issues/54562) | Nie można odtworzyć | N/A |
| Awaria QGIS podczas jednoczesnej edycji wielu obiektów z polem typu „Relacja wartości” | [#54164](https://github.com/qgis/QGIS/issues/54164) | [PR #54889](https://github.com/qgis/QGIS/pull/54889) | Do zrobienia |
| Awaria podczas pracy ze zduplikowanymi legendami w układzie | [#52268](https://github.com/qgis/QGIS/issues/52268) | [PR #54947](https://github.com/qgis/QGIS/pull/54947) |  |
| QGIS nie może wysłać żądania dotyczącego więcej niż jednej warstwy WMS | [#55042](https://github.com/qgis/QGIS/issues/55042) | [PR #55064](https://github.com/qgis/QGIS/pull/55064) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgsgeos.cpp: usuń ostrzeżenie -Wunused-variable | nie zgłoszono | [PR #54612](https://github.com/qgis/QGIS/pull/54612) | N/A |
| qgsvirtualpointcloudprovider.cpp: dodaj brakującą inicjalizację zmiennej | nie zgłoszono | [PR #54613](https://github.com/qgis/QGIS/pull/54613) | N/A |
| OAPIF nie uwzględnia zasięgu widoku | [Lista dyskusyjna użytkowników QGIS](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053400.html) | [PR #54617](https://github.com/qgis/QGIS/pull/54617) | [PR #54792](https://github.com/qgis/QGIS/pull/54792) |
| Czy QGIS wymaga jednostek \"m\" dla zmiennych współrzędnych odwzorowania w pliku netCDF/CF? | [Lista dyskusyjna użytkowników QGIS](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053413.html) | [GDAL PR 8407](https://github.com/OSGeo/gdal/pull/8407) | N/A |
| Błąd składni przy użyciu == zamiast = do porównania w klauzuli WHERE | [#54608](https://github.com/qgis/QGIS/issues/54608) | Już naprawiono | Nie można zapisać żadnych dodatkowych warstw w istniejącej bazie FGDB |
| Dodaj minimalne informacje o układzie współrzędnych do eksportów sqlite | [#54560](https://github.com/qgis/QGIS/issues/54560) | [PR #54630](https://github.com/qgis/QGIS/pull/54630) | [PR #54715](https://github.com/qgis/QGIS/pull/54715) |
| Złożone atrybuty obiektów OGC API mają pustą zawartość | [#54275](https://github.com/qgis/QGIS/issues/54275) | [PR #54631](https://github.com/qgis/QGIS/pull/54631) | [PR #54679](https://github.com/qgis/QGIS/pull/54679) |
| Dostawca danych GPX: brak elementu podczas importowania pliku gpx | [#54119](https://github.com/qgis/QGIS/issues/54119) | [PR #54632](https://github.com/qgis/QGIS/pull/54632) | N/A |
| Zapisywanie zmian w większych warstwach wektorowych jest powolne | [#53043](https://github.com/qgis/QGIS/issues/53043) | [PR #54633](https://github.com/qgis/QGIS/pull/54633) | N/A |
| QgsVectorLayerSaveAsDialog: odznacz \'Dodaj zapisany plik do mapy\' przy wyborze sterownika PGDump (zob. #54548) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | Nie warto |
| Nie działa filtrowanie przestrzenne wieloczęściowych poligonów w zestawie danych Shapefile | [Problem GDAL 8481](https://github.com/OSGeo/gdal/issues/8481) | To nie jest błąd |  |
| QGIS nie może znaleźć/zidentyfikować obiektu poligonowego po kliknięciu nowo utworzonej części (multi)poligonu | [#54537](https://github.com/qgis/QGIS/issues/54537) | [PR #54761](https://github.com/qgis/QGIS/pull/54761) | [PR #54782](https://github.com/qgis/QGIS/pull/54782) |
| QGIS nie może znaleźć/zidentyfikować obiektu poligonowego po kliknięciu nowo utworzonej części (multi)poligonu | [#54537](https://github.com/qgis/QGIS/issues/54537) | [GDAL PR 8483](https://github.com/OSGeo/gdal/pull/8483) | [GDAL PR 8503](https://github.com/OSGeo/gdal/pull/8503) |
| Eksport do arkusza kalkulacyjnego tworzy plik xlsx z błędami przy eksportowaniu pustych tabel/warstw | [#42945](https://github.com/qgis/QGIS/issues/42945) | [GDAL PR 8484](https://github.com/OSGeo/gdal/pull/8484) | [GDAL PR 8515](https://github.com/OSGeo/gdal/pull/8515) |
| nieprawidłowy prostokąt ograniczający przy eksporcie, gdy obiekt przecina południk 180 st. | [#42827](https://github.com/qgis/QGIS/issues/42827) | [GDAL PR 8485](https://github.com/OSGeo/gdal/pull/8485) | Nie warto |
| QgsVectorDataProvider.changeAttributeValues() zwraca True nawet w przypadku niepowodzenia | [#54816](https://github.com/qgis/QGIS/issues/54816) | [PR #54905](https://github.com/qgis/QGIS/pull/54905) | [PR #54909](https://github.com/qgis/QGIS/pull/54909) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Paula Blottiere’a (Hytech-imaging)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Naprawa błędu ochrony pamięci podczas transformacji współrzędnych | nie zgłoszono | [PR #54609](https://github.com/qgis/QGIS/pull/54609) | N/A |
| Nieprawidłowe renderowanie dla HIGHLIGHT_LABEL_ROTATION powyżej 89° | [#54598](https://github.com/qgis/QGIS/issues/54598) | [PR #54667](https://github.com/qgis/QGIS/pull/54667) | N/A |
| Ciąg połączenia z bazą danych widoczny na pasku komunikatów/w dziennikach QGIS | [#54437](https://github.com/qgis/QGIS/issues/54437) | [PR #54650](https://github.com/qgis/QGIS/pull/54650) | N/A |
| Ustawienie \"Rola sesji\" połączenia PostGIS nie jest zachowywane | [#54638](https://github.com/qgis/QGIS/issues/54638) | [PR #54681](https://github.com/qgis/QGIS/pull/54681) | N/A |
| Pliki przykładowe są instalowane podczas budowania serwera, a dodatkowo trafiają w niewłaściwe miejsce | [#54423](https://github.com/qgis/QGIS/issues/54423) | [PR #54708](https://github.com/qgis/QGIS/pull/54708) | N/A |
| Narzędzie „Punkty do ścieżki” powoduje awarię QGIS | [#54686](https://github.com/qgis/QGIS/issues/54686) | [PR #54710](https://github.com/qgis/QGIS/pull/54710) | [PR #54784](https://github.com/qgis/QGIS/pull/54784) |
| Projekt qgs/qgz nie zapisuje poprawnie symbolizacji siatki | [#54384](https://github.com/qgis/QGIS/issues/54384) | [PR #54711](https://github.com/qgis/QGIS/pull/54711) | N/A |
| Nieskończona pętla, gdy profil jest rysowany poza zasięgiem warstwy | [#54349](https://github.com/qgis/QGIS/issues/54349) | [PR #54745](https://github.com/qgis/QGIS/pull/54745) | N/A |
| Serwer: nie można włączyć punktu końcowego aktualizacji API WFS3 (PUT/PATCH) dla warstw bez geometrii | [#46119](https://github.com/qgis/QGIS/issues/46119) | [PR #54789](https://github.com/qgis/QGIS/pull/54789) | N/A |
| Dodaj zabezpieczenie dla opcji -of w poleceniu GDAL przy przetwarzaniu wsadowym | [#54122](https://github.com/qgis/QGIS/issues/54122) | [PR #54800](https://github.com/qgis/QGIS/pull/54800) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Paul Blottiere (Hytech-imaging)](https://hytech-imaging.fr/)
### Funkcja: Poprawki błędów autorstwa Sandro Santilliego (strk)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Zapisuj prostokąt QgsRectangle o wartości null jako EMPTY w WKT | nie zgłoszono | [PR #54831](https://github.com/qgis/QGIS/pull/54831) | N/A |
| Napraw obliczanie proporcji w QgsLayoutItemMap::zoomToExtent | nie zgłoszono | [PR #54827](https://github.com/qgis/QGIS/pull/54827) | N/A |
| Nie dołączaj znacznika BoundingBox do odpowiedzi GetFeatureInfo, gdy ma wartość null | nie zgłoszono | [PR #54858](https://github.com/qgis/QGIS/pull/54858) | N/A |
| Zawsze uruchamiaj narzędzia do sprawdzania pisowni i skryptów powłoki, jeśli to możliwe, a w przeciwnym razie wyświetl ostrzeżenie | nie zgłoszono | [PR #54847](https://github.com/qgis/QGIS/pull/54847) | N/A |
| Dostosowanie obsługi prostokątów o wartości Null | nie zgłoszono | [PR #54872](https://github.com/qgis/QGIS/pull/54872) | N/A |
| Uruchamianie sprawdzania pisowni tylko dla zmienionych plików w prepare_commit.sh | nie zgłoszono | [PR #54893](https://github.com/qgis/QGIS/pull/54893) | N/A |
| Naprawa prepare_commit.sh | nie zgłoszono | [PR #54918](https://github.com/qgis/QGIS/pull/54918) | N/A |
| Naprawa obliczania zasięgu w QgsSpatiaLiteProvider | nie zgłoszono | [PR #54917](https://github.com/qgis/QGIS/pull/54917) | N/A |
| Wyłączenie wymuszania szczegółowych komunikatów podczas budowania w mingw | [#54932](https://github.com/qgis/QGIS/issues/54932) | [PR #54924](https://github.com/qgis/QGIS/pull/54924) | N/A |
| Doprecyzowanie tekstowej reprezentacji QgsBookmark, aby wyraźniej wskazywała, że obiekt jest PUSTY | nie zgłoszono | [PR #54923](https://github.com/qgis/QGIS/pull/54923) | N/A |
| Naprawiono obliczanie zasięgu w QgsAFSProvider | nie zgłoszono | [PR #54944](https://github.com/qgis/QGIS/pull/54944) | N/A |
| Dodano cel `tags` dla make | nie zgłoszono | [PR #54948](https://github.com/qgis/QGIS/pull/54948) | N/A |
| Dodano obsługę prostokątów null w QgsExtentWidget::outputExtent | nie zgłoszono | [PR #54953](https://github.com/qgis/QGIS/pull/54953) | N/A |
| Dodano obsługę wartości null w metodach grow() i include() klasy QgsRectangle | nie zgłoszono | [PR #54955](https://github.com/qgis/QGIS/pull/54955) | N/A |
| Dodano metodę QgsRectangle::setNull(), oznaczając metodę setMinimal() jako przestarzałą | nie zgłoszono | [PR #54934](https://github.com/qgis/QGIS/pull/54934) | N/A |
| Dodano obsługę prostokąta null w QgsRectangle::buffered | nie zgłoszono | [PR #54967](https://github.com/qgis/QGIS/pull/54967) | N/A |
| Naprawiono obliczanie zasięgu w QgsVirtualLayerProvider | nie zgłoszono | [PR #54976](https://github.com/qgis/QGIS/pull/54976) | N/A |
| Dodano tymczasową metodę statyczną QgsRectangle::createNull() | nie zgłoszono | [PR #55008](https://github.com/qgis/QGIS/pull/55008) | N/A |
| Naprawiono testRegisterFeatureUnprojectible - Użyto prawidłowego zasięgu w testRegisterFeatureUnprojectible | nie zgłoszono | [PR #55011](https://github.com/qgis/QGIS/pull/55011) | N/A |
| Zwracaj prostokąt null dla geometrii null w QgsGeometry::boundingBox | nie zgłoszono | [Propozycja zmian #55012](https://github.com/qgis/QGIS/pull/55012) | N/A |
| Zwracaj geometrię null w QgsGeometry::fromRect(NULL RECT) | nie zgłoszono | [Propozycja zmian #54954](https://github.com/qgis/QGIS/pull/54954) | N/A |
| Przestań traktować Rectangle(0,0,0,0) jako null - podczas gdy Rectangle(1,1,1,1) nie jest null | [#45563](https://github.com/qgis/QGIS/issues/45563) | [Propozycja zmian #54646](https://github.com/qgis/QGIS/pull/54646) | N/A |
| Uruchamiaj narzędzie sprawdzające układ doxygen w skrypcie prepare-commit, gdy to możliwe | nie zgłoszono | [Propozycja zmian #54936](https://github.com/qgis/QGIS/pull/54936) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Sandro Santilli (strk)](http://strk.kbt.io/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxissettings: Poprawnie odczytuj współczynnik obszaru widoku z zapisanego projektu | nie zgłoszono | [Propozycja zmian #54870](https://github.com/qgis/QGIS/pull/54870) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Nie wyświetlaj pomocy dla algorytmów, których nie można uruchomić w qgis_process | [#54914](https://github.com/qgis/QGIS/issues/54914) | [Propozycja zmian #54920](https://github.com/qgis/QGIS/pull/54920) | oczekuje |
| Napraw awarie w projektancie układów | [#52079](https://github.com/qgis/QGIS/issues/52079) | [Propozycja zmian #54907](https://github.com/qgis/QGIS/pull/54907) | Zbyt daleko idące zmiany |
| Napraw logikę dopasowywania rozmiaru etykiety układu do tekstu | nie zgłoszono | [PR #54896](https://github.com/qgis/QGIS/pull/54896) | oczekuje |
| Naprawiono błąd, przez który przełączanie widoczności warstw grupowych resetowało tryby mieszania masek warstw potomnych | [#53088](https://github.com/qgis/QGIS/issues/53088) | [PR #54897](https://github.com/qgis/QGIS/pull/54897) | N/A |
| Zapewniono działanie podświetlania podczas identyfikacji w przypadku bardzo przezroczystych symboli | [#54830](https://github.com/qgis/QGIS/issues/54830) | [PR #54864](https://github.com/qgis/QGIS/pull/54864) | [PR #54883](https://github.com/qgis/QGIS/pull/54883) |
| Naprawiono błąd, przez który mapy w układzie wymuszały rasteryzację całego układu, gdy element mapy miał ustawioną przezroczystość | nie zgłoszono | [PR #54882](https://github.com/qgis/QGIS/pull/54882) | Zbyt daleko idące zmiany |
| Naprawiono awarię w oknie dialogowym łączenia obiektów występującą, gdy pole ma ustawione ograniczenie unikalności | [#54856](https://github.com/qgis/QGIS/issues/54856) | [PR #54862](https://github.com/qgis/QGIS/pull/54862) | [PR #54878](https://github.com/qgis/QGIS/pull/54878) |
| Naprawiono początkowy poziom powiększenia przy otwieraniu okien projektanta układu | [#44421](https://github.com/qgis/QGIS/issues/44421) | [PR #54849](https://github.com/qgis/QGIS/pull/54849) | [PR #54880](https://github.com/qgis/QGIS/pull/54880) |
| Naprawiono zawieszanie się programu podczas eksportowania map 3D | [#50067](https://github.com/qgis/QGIS/issues/50067) | [PR #54845](https://github.com/qgis/QGIS/pull/54845) | Zbyt ryzykowne |
| Naprawiono błąd powodujący, że półprzezroczyste etykiety w układzie nie reagowały natychmiast na zmiany | nie zgłoszono | [PR #54839](https://github.com/qgis/QGIS/pull/54839) | [PR #54863](https://github.com/qgis/QGIS/pull/54863) |
| Naprawiono błąd powodujący awarię podczas otwierania właściwości warstwy rastrowej z niedziałającym źródłem danych | [#49176](https://github.com/qgis/QGIS/issues/49176) | [PR #54812](https://github.com/qgis/QGIS/pull/54812) | [PR #54838](https://github.com/qgis/QGIS/pull/54838) |
| Naprawiono błąd powodujący wyjątek w funkcji „Wykonaj SQL” | [#54833](https://github.com/qgis/QGIS/issues/54833) | [PR #54837](https://github.com/qgis/QGIS/pull/54837) | [PR #54842](https://github.com/qgis/QGIS/pull/54842) |
| Usuwanie wszystkich okien dialogowych właściwości warstw w przeglądarce przed zakończeniem pracy | [#39094](https://github.com/qgis/QGIS/issues/39094) | [PR #54808](https://github.com/qgis/QGIS/pull/54808) | [PR #54822](https://github.com/qgis/QGIS/pull/54822) |
| Zapobieganie utracie atrybutów podczas obliczania pól | [#47385](https://github.com/qgis/QGIS/issues/47385) | [PR #54815](https://github.com/qgis/QGIS/pull/54815) | [PR #54879](https://github.com/qgis/QGIS/pull/54879) |
| Naprawiono awarię podczas przełączania między warstwami edytowalnymi i nieedytowalnymi | [#54802](https://github.com/qgis/QGIS/issues/54802) | [PR #54813](https://github.com/qgis/QGIS/pull/54813) | N/A |
| Naprawiono błąd składni powodowany przez QgsField::ConfigurationFlag::None podczas uruchamiania PyQGIS | nie zgłoszono | [PR #54809](https://github.com/qgis/QGIS/pull/54809) | N/A |
| Obsługa sql=\'\' lub sql=\"\" jako pustych ciągów znaków SQL zamiast literałów \'\' / \"\" | [#53736](https://github.com/qgis/QGIS/issues/53736) | [PR #54806](https://github.com/qgis/QGIS/pull/54806) | [PR #54826](https://github.com/qgis/QGIS/pull/54826) |
| Naprawiono awarię podczas zamykania QGIS lub otwierania nowego projektu, gdy w panelu stylów otwarte są określone strony symboli | nie zgłoszono | [PR #54749](https://github.com/qgis/QGIS/pull/54749) | Zbyt daleko idące zmiany |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Maskowanie z użyciem symbolu SVG nie działa | [#54926](https://github.com/qgis/QGIS/issues/54926) | [PR #54927](https://github.com/qgis/QGIS/pull/54927) |  |
| Błąd symbolizacji stopniowanej we francuskiej wersji QGIS 3.28.10 | [#54549](https://github.com/qgis/QGIS/issues/54549) | [PR #54943](https://github.com/qgis/QGIS/pull/54943) | [PR #54963](https://github.com/qgis/QGIS/pull/54963) |
| QGIS ulega awarii podczas cofania przesunięcia elementów w układzie mapy | [#52740](https://github.com/qgis/QGIS/issues/52740) | [PR #54959](https://github.com/qgis/QGIS/pull/54959) | [PR #54969](https://github.com/qgis/QGIS/pull/54969) |
| QGIS ulega awarii podczas eksportu układu do PDF przy użyciu symbolizacji z wypełnieniem losowymi punktami | [#54065](https://github.com/qgis/QGIS/issues/54065) | Zgłoszenie dotyczące poly2tri <https://github.com/jhasse/poly2tri/issues/55> |  |
| Wyrażenie etykiety zawierające ponad 32767 znaków staje się nieprawidłowe po powrocie z okna dialogowego wyrażeń do właściwości warstwy | [#54141](https://github.com/qgis/QGIS/issues/54141) | [PR #55051](https://github.com/qgis/QGIS/pull/55051) | [PR #55052](https://github.com/qgis/QGIS/pull/55052) |
| Włączenie funkcji notify/listen powoduje awarię QGIS | [#54260](https://github.com/qgis/QGIS/issues/54260) | [PR #55062](https://github.com/qgis/QGIS/pull/55062) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/)

{{<content-end >}}
