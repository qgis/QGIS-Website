---
HasBanner: false
draft: false
releaseDate: '2015-10-23'
section: projekt
sidebar: true
title: Wykaz zmian dla QGIS 2.12
type: visual-changelog

---
{{<content-start >}}
# Wykaz zmian dla QGIS 2.12{#changelog212 }
![obraz1](images/projects/3648539707d0789903fdfedac3705584f12fa6ac.png)

Data wydania: 2015-10-23

Oto dziennik zmian kolejnego wydania QGIS — wersji 2.12.0 \'Lyon\', nazwanej na cześć miasta, w którym w kwietniu 2012 roku odbyło się nasze spotkanie programistów.

**Nowe funkcje w QGIS 2.12 \'Lyon\'**

To kolejne wydanie w naszym czteromiesięcznym cyklu wydawniczym. Daje dostęp do nowych funkcji, nad którymi pracowaliśmy, i prezentuje najnowsze osiągnięcia w rozwoju QGIS.

QGIS \'Lyon\' jest pełen świetnych nowych funkcji. Na szczególną uwagę zasługują etykietowanie oparte na regułach, stylizacja tabel atrybutów oparta na regułach, zaawansowane narzędzie do sprawdzania geometrii, obsługa digitalizacji geometrii opartych na krzywych, lepsze zarządzanie uwierzytelnianiem i wiele, wiele więcej! W QGIS 2.12 naprawiono także liczne błędy i wycieki pamięci. Funkcje udostępnione w QGIS 2.12 zostaną uwzględnione w kolejnym wydaniu LTR (planowanym na 2016 rok), więc korzystanie z tego wydania to doskonała okazja do przetestowania nowych funkcji, które trafią do następnego LTR.

Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz jakiekolwiek problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org). Jeśli pracujesz w środowisku produkcyjnym i chcesz ostrożniej wdrażać nowe funkcje dla swoich użytkowników, udostępniamy również wersję QGIS o długoterminowym wsparciu (LTR). Aktualna wersja LTR to 2.8.3 i jest dostępna na stronie [download.qgis.org](http://download.qgis.org).

**Podziękowania**

Dziękujemy programistom, osobom piszącym dokumentację, testerom i wszystkim osobom, które  w ramach wolontariatu poświęcają swój czas i wysiłek (lub znajdują chętnych do pomocy).

Jako społeczność QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc ulepszać QGIS, zajrzyj na [qgis.org](https://qgis.org) i włącz się w prace!

Dziękujemy również naszym oficjalnym sponsorom za nieocenione wsparcie finansowe, które przekazują na rzecz rozwoju projektu:
- **ZŁOTY sponsor:** [Asia Air Survey, Japonia](http://www.asiaairsurvey.com/)
- SREBRNY sponsor: [Akademia Górniczo-Hutnicza, Kraków, Polska](http://www.agh.edu.pl/en)
- SREBRNY sponsor: [Kraj związkowy Vorarlberg, Austria](http://www.vorarlberg.at/)
- SREBRNY sponsor: [Urząd Robót Publicznych, Irlandia, Irlandia](http://www.opw.ie/)
- SREBRNY sponsor: [Sourcepole AG, Szwajcaria](http://www.sourcepole.com/)
- BRĄZOWY sponsor: [Lutra Consulting, Wielka Brytania](http://www.lutraconsulting.co.uk/)
- BRĄZOWY sponsor: [WhereGroup GmbH & Co. KG, Niemcy](http://wheregroup.com/)
- BRĄZOWY sponsor: [Nicholas Pearson Associates, Wielka Brytania](http://www.npaconsult.co.uk/)
- BRĄZOWY sponsor: [QGIS Polska, Polska](http://qgis-polska.org/)
- BRĄZOWY sponsor: [www.terrelogiche.com, Włochy](http://www.terrelogiche.com/)
- BRĄZOWY sponsor: [GeoSynergy, Australia](http://www.geosynergy.com.au/)
- BRĄZOWY sponsor: [Gaia3D, Korea Południowa](http://www.gaia3d.com/)
- BRĄZOWY sponsor: [Royal Borough of Windsor and Maidenhead, Wielka Brytania](http://www.rbwm.gov.uk/)
- BRĄZOWY sponsor: [Chartwell Consultants Ltd, Kanada](http://www.chartwell-consultants.com/)
- BRĄZOWY sponsor: [Trage Wegen vzw, Belgia](http://www.tragewegen.be/)
- BRĄZOWY sponsor: [GFI - Gesellschaft fr Informations technologie mbH, Niemcy](http://www.gfi-gis.de/)
- BRĄZOWY sponsor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Niemcy](http://www.gkg-kassel.de/)
- BRĄZOWY sponsor: [GIS-Support, Polska](http://www.gis-support.com/)
- BRĄZOWY sponsor: [ADLARES GmbH, Niemcy](http://www.adlares.com/)
- BRĄZOWY sponsor: [www.molitec.it, Włochy](http://www.molitec.it/)
- BRĄZOWY sponsor: [www.argusoft.de, Niemcy](http://www.argusoft.de)
- BRĄZOWY sponsor: [Customer Analytics, USA](http://www.customeranalytics.com/)
- BRĄZOWY sponsor: [Avioportolano Italia, Włochy](http://www.avioportolano.it/)
- BRĄZOWY sponsor: [Wydział Geologii, Geofizyki i Ochrony Środowiska Akademii Górniczo-Hutniczej, Polska](http://www.wggios.agh.edu.pl/en)
- BRĄZOWY sponsor: [Urbsol, Australia](http://www.urbsol.com.au/)
- BRĄZOWY sponsor: [MappingGIS, Hiszpania](http://www.mappinggis.com/)
- BRĄZOWY sponsor: [GIS3W, Włochy](http://www.gis3w.it/)

Aktualną listę darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, szczegóły znajdziesz na [naszej stronie poświęconej sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co sześć miesięcy, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów.

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## General
### Funkcjonalność: Nowy ekran powitalny
Zamiast widoku pustego, białego płótna mapy, po otwarciu programu zobaczysz teraz listę ostatnich projektów wraz z ich miniaturami, aby łatwo i przyjemnie wrócić do pracy wykonywanej w ostatnich sesjach.

**Tę funkcję opracował:** Matthias Kuhn z [OPENGIS.ch](http://www.opengis.ch)

![obraz11](images/entries/30f2ab32f4ae0d135a26b6a6ddb6705f0f6dd74a.webp)
### Funkcjonalność: Kolejne ulepszenia jakości kodu
Dzięki użyciu biblioteki AddressSanitizer wykryto i usunięto setki wycieków pamięci. Regularnie przeprowadzano automatyczne skanowanie kodu za pomocą Coverity Scan, aby wykrywać potencjalne problemy, a gęstość defektów wykrywanych przez Coverity jest teraz imponująco niska i wynosi zaledwie 0.02 defektu na 1000 linii kodu. Podczas prac nad wersją 2.12 znacznie rozrosła się także biblioteka automatycznych testów jednostkowych, dzięki czemu więcej regresji jest wykrywanych i natychmiast usuwanych. W wersji 2.12 dodaliśmy również ciągłe testowanie na OSX, dzięki czemu każde zatwierdzenie zmian jest sprawdzane za pomocą zestawu testów jednostkowych zarówno na platformie Linux, jak i OSX.

![obraz12](images/entries/774d1839283f357009c64811bd000e2f8ad97c7a.webp)
### Funkcjonalność: Edytor ustawień zaawansowanych
Do okna dialogowego ustawień dodano nowy panel, który pozwala edytować dowolne ustawienia już zdefiniowane w Twoim profilu. Jest on przeznaczony wyłącznie dla zaawansowanych użytkowników, ponieważ zmiana tych ustawień bez pełnego zrozumienia ich działania może spowodować nieoczekiwane zachowanie QGIS.

**Tę funkcję opracował:** Matthias Kuhn z [OpenGIS](http://www.opengis.ch/)

![obraz13](images/entries/6d59988bf11726192579915cff18f2b81e3f9c8f.webp)
### Funkcjonalność: Wzajemne wykluczanie się warstw w grupach na liście warstw
Używając tej opcji możesz tworzyć grupy warstw, w których tylko jedna warstwa w grupie jest widoczna w tym samym czasie. Opcja jest uruchamiana indywidualnie dla grup w menu kontekstowym listy warstw.

**Tę funkcję opracował:** Martin Dobias z [Lutra Consulting](http://www.lutraconsulting.co.uk/) jako podwykonawca [Gis3W](http://www.gis3w.it/)

**Ufundowane przez:** Region Toskanii (Włochy) - SITA (CIG: 63526840AE)

![obraz14](images/entries/5c68a4deab4d6058d05d3129fec89c6f9abb8530.webp)
### Funkcjonalność: Filtrowanie wartości pól w oknie wyrażenia
Podczas tworzenia wyrażenia korzystającego z wartości pola możesz teraz filtrować zawartość panelu podglądu wartości tego pola.

**Zaprogramował:** Salvatore Larosa

![obraz15](images/entries/5d41174bdf2a059d41824590520857002a70a056.webp)
### Funkcjonalność: Możliwość zmiany skórki interfejsu użytkownika
QGIS 2.12 obsługuje teraz motywy interfejsu użytkownika, które pozwalają dostosować wygląd tła okien, przycisków itp. Domyślnie udostępniamy dwa motywy: **Domyślny** i **Mapowanie nocne**. Ten drugi to ciemny motyw, który mogą preferować osoby odczuwające zmęczenie oczu przy korzystaniu z jasnych motywów. Jeśli znasz trochę CSS, możesz też dość łatwo tworzyć własne motywy\...

Więcej o obsłudze motywów dowiesz się z [artykułu na blogu Nathana Woodrowa](http://nathanw.net/2015/08/29/ui-theme-support-now-core-in-qgis/).

**Tę funkcję opracował:** [Nathan Woodrow](http://nathanw.net/)

![obraz16](images/entries/2ec302b12a3b0db8e7a66465afccb227bc543a3e.webp)
### Funkcjonalność: Nowe funkcje wyrażeń w 2.12
Dodano zestaw funkcji do \"dopasowywania rozmytego\". Obejmują one funkcje określające podobieństwo dwóch ciągów znaków, a także dopasowujące ciągi znaków fonetycznie. Umożliwiają filtrowanie rekordów, które \"niemal pasują\" do podanego ciągu znaków.

Dodano więcej funkcji operujących na geometrii, w tym:
- `num_points(geom)` do obliczania liczby węzłów geometrii
- `area(geom)`, `length(geom)` i `perimeter(geom)` do obliczania pola powierzchni, długości i obwodu dowolnego obiektu geometrycznego. Wcześniej można było obliczać pole powierzchni, długość i obwód jedynie dla geometrii bieżącego obiektu.
- `start_point(geom)`, `end_point(geom)`, `point_n(geom, n)` do pobierania z geometrii pierwszego i ostatniego punktu oraz punktu o podanym numerze
- `make_point(x,y)` do ręcznego tworzenia geometrii punktowej
- `x(geom)`, `y(geom)` — funkcje zwracające współrzędne x i y geometrii punktowych lub współrzędne x/y centroidu geometrii niepunktowych

Dodano nową funkcję `project_color`, która umożliwia pobieranie koloru ze schematu kolorów projektu na podstawie nazwy. Pozwala to tworzyć \'powiązane kolory\', wiążąc kolor elementów symbolu lub etykietowania z kolorem w schemacie kolorów projektu. Zaktualizuj kolor w schemacie, a wszystkie powiązane kolory zostaną automatycznie odświeżone, aby odpowiadały nowemu kolorowi!

Ponadto, kilka bardzo użytecznych wyrażeń zostało zaczerpniętych z wtyczki expressions+, włączając w to:
- `color_part`: umożliwia pobranie określonej składowej koloru (np. czerwieni, odcienia, alfy) z danego koloru
- `set_color_part`: umożliwia nadpisanie określonej składowej koloru, np. zmianę wartości alfa (krycia) koloru
- `day_of_week`: zwraca dzień tygodnia jako liczbę na podstawie daty

Ponadto poprawiono czytelność pomocy kontekstowej dotyczącej funkcji wyrażeń.

![obraz17](images/entries/b56f529af78b2d970f057c2c25ba89b87a85ce85.webp)
### Funkcjonalność: Zmienne i wyrażenia
Możesz teraz definiować własne zmienne do użycia w wyrażeniach. Zmienne można definiować globalnie na poziomie aplikacji, a także na poziomie projektu, warstwy i kompozycji wydruku. Podobnie jak w przypadku reguł kaskadowych CSS, zmienne mogą być nadpisywane - np. zmienna na poziomie projektu nadpisze każdą ustawioną zmienną o tej samej nazwie na poziomie aplikacji. Możesz używać tych zmiennych do tworzenia ciągów znaków lub innych własnych wyrażeń. Na przykład w kompozytorze wydruków, tworząc etykietę o takiej treści:

`This map was made using QGIS [% @qgis_version %].` `The project file for this map is: [% @project_path %]`

Wyświetli etykietę w ten sposób:

`This map was made using QGIS 2.12.` `The project file for this map is: /gis/qgis-user-conference-2015.qgs`

Zmiennymi globalnymi możesz zarządzać z menu `Settings -> Options`, a zmiennymi na poziomie projektu z poziomu `Project properties` (w tym dodawać własne zmienne).

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz18](images/entries/19aca1d680543a4013c53ba80406bdd5ebff88c5.webp)
## Narzędzia analizy
### Nowość: Dodano liczbę wierzchołków do pól pochodnych w narzędziu identyfikacji
Użycie narzędzia identyfikacji na obiekcie liniowym powoduje teraz wyświetlenie liczby jego wierzchołków jako dodatkowego atrybutu pochodnego.
### Funkcjonalność: Narzędzie wpasowywania rastrów
To nowe narzędzie w bibliotece qgis_analysis może przyjąć kilka rastrów jako dane wejściowe i:
- przeprojektować do tego samego układu współrzędnych
- przepróbkować do tego samego rozmiaru komórki i offsetu
- przyciąć do obszaru zainteresowania
- przeskalować wartości według potrzeb

**Tę funkcję opracował:** Martin Dobias z [Lutra Consulting](http://www.lutraconsulting.co.uk/) w ramach podwykonawstwa dla [Kartoza](http://kartoza.com/)

**Tę funkcję sfinansował:** [DFAT](http://dfat.gov.au) dla [projektu InaSAFE](http://inasafe.org/)

![obraz2](images/entries/c613bb210ba0e85eb3b479ab79cd895827c22602.webp)
### Funkcje programu: Wtyczki sprawdzania i dociągania geometrii - Geometry Checker i Geometry Snapper
Dostępne są dwie nowe wtyczki do walidacji i poprawiania geometrii (trzeba je ręcznie włączyć w menedżerze wtyczek). Wtyczka **Geometry Checker** (na ilustracji po prawej) sprawdzi i skoryguje Twój zestaw danych wektorowych pod kątem różnych rodzajów błędów systematycznych oraz spróbuje je usunąć. Po naprawieniu błędu lista błędów jest automatycznie aktualizowana, dzięki czemu jeśli na przykład naprawienie jednego błędu usuwa również inne błędy, wszystkie te błędy znikają z listy problemów.

Za pomocą narzędzia **Geometry Snapper** możesz wyrównać krawędzie i wierzchołki jednej warstwy wektorowej do krawędzi i wierzchołków drugiej warstwy, stosując tolerancję określoną przez użytkownika.

**Tę funkcję opracował:** Sandro Mani z [Sourcepole AG](http://www.sourcepole.ch/)

**Tę funkcję sfinansował:** [Kanton Solura](http://www.sogis.so.ch/)

![obraz3](images/entries/319136e65a51c7a8d76adac7aef89806db170c2e.webp)
## Opcje projektu i programu
### Nowość: Zarządzanie szyfrowanymi hasłami
QGIS 2.12 wprowadza nowy system uwierzytelniania (zob. [PR 2330, QEP 14](https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/qep-14-authentication-system.rst)). Obejmuje on:
- Konfiguracje uwierzytelniania szyfrowane hasłem głównym i przechowywane w bazie danych SQLite
- Architektura wtyczek metod uwierzytelniania (podobnie jak w przypadku dostawców danych)
- Wtyczka metody uwierzytelniania Basic
- Wtyczka Basic zintegrowana z połączeniami dostawców PostGIS i OWS
- Zgodność z dotychczasową konfiguracją nazwy użytkownika i hasła (nadal w pełni funkcjonalną)
- Konfiguracje połączeń SSL z serwerami (zapisywanie wyjątków lub własnych konfiguracji w przypadku błędów połączeń SSL)

W zakresie uwierzytelniania PKI:
- Importuj dodatkowe urzędy certyfikacji, pośrednich wystawców certyfikatów i pakiety tożsamości osobistej
- Zarządzaj składnikami certyfikatów tak jak w Firefoksie
- Wtyczki metod uwierzytelniania dla pakietów PEM i PKCS#12 na dysku oraz zapisanych tożsamości osobistych
- Integracja z połączeniami dostawcy OWS (PostGIS i inne bazy danych będą wymagały nieco więcej pracy)

W przypadku współdzielonych projektów, także tych na dysku sieciowym, możesz zmienić ID konfiguracji uwierzytelniania (authcfg) na wspólne dla wszystkich użytkowników.

Ponieważ ID authcfg jest osadzone w pliku projektu, każdy użytkownik musi jedynie utworzyć konfigurację uwierzytelniania z własnymi danymi uwierzytelniającymi dla danego zasobu, a następnie zmienić jej ID (podczas tworzenia konfiguracji lub później) na takie samo jak w pliku projektu. Wówczas podczas wczytywania zasobu QGIS każdego użytkownika odwoła się do tej samej konfiguracji, ale z danymi uwierzytelniającymi danego użytkownika dla używanej metody uwierzytelniania.

W oknie dialogowym „Obsługa nieprawidłowych warstw” użytkownicy mogą dodawać/edytować/usuwać konfiguracje uwierzytelniania, a URI źródła danych jest odpowiednio aktualizowany. Dzięki temu w przypadku współdzielonego projektu użytkownik może od razu dodać odpowiednią nową konfigurację uwierzytelniania (i zobaczyć dokładnie, jakiego wspólnego ID authcfg należy użyć) podczas wczytywania projektu .

Obecnie automatyczne ustawianie hasła głównego można skonfigurować podczas uruchamiania za pomocą Pythona lub własnej wtyczki C++, używając wywołania `QgsAuthManager::instance()->setMasterPassword( "mypassword", true )`, albo za pomocą zmiennej środowiskowej QGIS_AUTH_PASSWORD_FILE wskazującej ścieżkę do pliku z hasłem głównym.

**Uwaga:** w przypadku serwera możesz także użyć QGIS_AUTH_DB_DIR_PATH, aby ustawić ścieżkę do katalogu qgis-auth.db, oraz QGIS_AUTH_PASSWORD_FILE, aby ustawić ścieżkę do pliku z hasłem głównym na serwerze.

Przykładowa dokumentacja PKI: <https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/extras/auth-system/pkiuser.rst>

**Zaprogramował:** Larry Shaffer

**Tę funkcję sfinansowała firma:** [Boundless Spatial, Inc.](http://boundlessgeo.com/)

![obraz4](images/entries/d6c9305a8dcaea3a5a6c039dec40d50e0caf23ff.webp)
## Przeglądarka
### Funkcja: Usprawnienia połączeń z PostGIS w przeglądarce
Przeglądarka QGIS oferuje teraz dodatkowe funkcje dla połączeń z PostGIS, w tym możliwość **tworzenia, zmiany nazw i usuwania schematów**, **obsługę zmiany nazw i opróżniania warstw** oraz **kopiowania tabel z jednego schematu do innego**.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

**Kopiowanie tabel opracował:** Jürgen Fischer z [norBIT GmbH](http://www.norbit.de/)

![obraz5](images/entries/00820dbcf67c97b61154e7e1f41af0397009b548.webp)
## Źródła danych
### Funkcja: Usprawnienia dostawcy danych PostGIS
W dostawcy danych PostGIS wprowadzono następujące usprawnienia:
- poprawiono wydajność mechanizmu renderującego opartego na regułach dla warstw PostGIS
- dodano obsługę kluczy złożonych w widokach

**Obsługę kluczy złożonych opracował:** Jürgen Fischer z [norBIT GmbH](http://www.norbit.de/)

![obraz6](images/entries/bc56564581d97034137956cd27e945b3d3ceb3df.webp)
## Zarządzanie danymi
### Funkcjonalność: Ulepszenia Menadżera baz danych
W narzędziu DB Manager wprowadzono szereg usprawnień:
- W narzędziu DB Manager możesz teraz eksportować dane do dowolnego formatu danych obsługiwanego przez OGR, a nie tylko do formatu Shapefile, który był jedyną opcją dostępną w poprzedniej wersji.
- DBManager obsługuje teraz Oracle Spatial
- Podczas importowania danych do tabeli możesz użyć nowej opcji **importuj tylko zaznaczone obiekty**, aby ograniczyć zakres importowanych danych.
- Nowe okna zapytań są teraz tworzone jako zakładki, aby zmniejszyć liczbę okien dialogowych

![obraz7](images/entries/daa22cc4517b58f2457d78781d4dbab12663ce9d.webp)
### Funkcja: Formatowanie warunkowe komórek tabeli atrybutów
To znaczące usprawnienie wyświetlania tabeli atrybutów w QGIS. Możesz teraz nadawać komórkom tabeli styl zgodnie z regułami. Na przykład możesz pokolorować na czerwono wszystkie komórki z liczbą ludności mniejszą niż 50 000. Opcję włącza się za pomocą nowej ikony na pasku narzędzi tabeli, w prawym górnym rogu okna tabeli atrybutów. Więcej o tej funkcji przeczytasz w [artykule na blogu Nathana Woodrowa](http://nathanw.net/2015/08/20/mixing-a-bit-of-excel-into-qgis-conditional-formatted-table-cells/).

**Tę funkcję opracował:** [Nathan Woodrow](http://nathanw.net/)

![obraz8](images/entries/ae9afefda043d31ef7718528d506d98e90e7a1f7.webp)
### Funkcja: Obsługa ścieżek względnych w widżetach
Dla następujących typów widżetów edycji:
- Nazwa pliku
- Zdjęcie
- widok strony internetowej

Jeśli ścieżka wybrana za pomocą przeglądarki plików wskazuje lokalizację w tym samym katalogu co plik projektu .qgs lub w jego podkatalogu, ścieżki są przekształcane w ścieżki względne. Ułatwia to przenoszenie projektu QGIS z dołączonymi informacjami multimedialnymi.

**Tę funkcję opracował:** Matthias Kuhn z [OpenGIS](http://www.opengis.ch/)

**Tę funkcję sfinansowała firma:** [Alta ehf](http://www.alta.is/)

![obraz9](images/entries/fcf703990b5cb743ffa5cc7778cb151022ff2d20.webp)
## Wektoryzacja
### Funkcje programu: Usprawnienie wektoryzacji
Przy okazji wydania QGIS 2.10 wspominaliśmy o nowej architekturze geometrii w QGIS, zaznaczając, że narzędzia digitalizacji nie obsługują jeszcze wszystkich funkcji. W QGIS 2.12 narzędzia edycji obsługują już **tworzenie krzywych / \'ciągów łuków kołowych\`**. Przypominamy, że trzeba korzystać z dostawcy danych (np. PostGIS, GML lub WFS), który obsługuje krzywe. W QGIS 2.12 dodano również następujące ulepszenia narzędzi digitalizacji:
- narzędzie do dodawania ciągów łuków kołowych za pomocą dwóch punktów i promienia
- narzędzie do dodawania ciągów łuków kołowych za pomocą punktu początkowego, punktu na krzywej i punktu końcowego
- możliwość anulowania rysowania nowych obiektów klawiszem Escape
- wyświetlanie tabeli węzłów podczas edycji narzędziem węzłów, co pozwala ręcznie wprowadzać dokładne współrzędne x i y węzłów, a także wartości z i m (w zależności od typu warstwy)

Ponadto zaktualizowano kolejne narzędzia edycji i modyfikacji geometrii, aby poprawnie działały z warstwami zawierającymi wymiary z lub m.

**Tę funkcję opracował:** Marco Hugentobler z [Sourcepole AG](http://www.sourcepole.ch/)

**Tę funkcję sfinansował:** [Kanton Solura](http://www.sogis.so.ch/)

![obraz10](images/entries/215ead2dd5e43e394d47169a7fd82aa5cc08b6b6.webp)
## Etykietowanie
### Funkcja: Kwadrant definiowany przez dane w trybie \"wokół punktu\"
Można teraz określić kwadrant definiowany przez dane, gdy dla etykiety punktu wybrano tryb rozmieszczenia Wokół punktu. Pozwala to ręcznie nadpisać położenie w kwadrancie dla konkretnej etykiety, pozostawiając automatyczne rozmieszczanie pozostałych etykiet.

Więcej szczegółów znajdziesz w [tym artykule](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz19](images/entries/27a58b65cf449505c92cc6c8470a93d1f09893a1.webp)
### Funkcjonalność: Rysowanie etykiet, które zawierają się w poligonach
Do warstw poligonowych została dodana opcja umożliwiająca rysowanie tylko tych etykiet, które całkowicie mieszczą się w obiektach poligonowych.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz20](images/entries/5c8461abe3aa5483c3243c0f145940b0d5fd1310.webp)
### Funkcja: Ustawianie priorytetu przeszkód dla etykiet
W wersji 2.12 można teraz określać priorytet przeszkód dla etykiet. Pozwala to ustalić, by etykiety w pierwszej kolejności nakładały się na obiekty z wybranych warstw, a nie z innych. Priorytet można również określać na podstawie danych, tak aby niektóre obiekty były bardziej narażone na zasłonięcie niż inne. Za pomocą wyrażeń lub pól można też określać na podstawie danych, czy dany obiekt w warstwie będzie przeszkodą dla etykiet.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz21](images/entries/f07a082bd4e62f059788c18a9de353107b8bdc44.webp)
### Funkcja: Nowe ustawienia określające, jak warstwy poligonowe działają jako przeszkody
Dodano nowe ustawienia określające sposób rozmieszczania etykiet, aby unikać ich nakładania się na obiekty w warstwach poligonowych. Ustawienia pozwalają unikać umieszczania etykiet wewnątrz poligonów lub na ich granicach. Unikanie umieszczania etykiet na granicach jest przydatne w przypadku warstw granic regionów, w których obiekty pokrywają cały obszar. W takim przypadku nie da się uniknąć umieszczania etykiet wewnątrz tych obiektów, a znacznie lepszy efekt wizualny daje unikanie umieszczania ich na granicach między obiektami. Rezultatem jest lepsze pod względem kartograficznym rozmieszczenie etykiet w takiej sytuacji.

Więcej szczegółów znajdziesz w [tym artykule](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz22](images/entries/e37943c654080e33219acb5e519970cf748c87bf.webp)
### Funkcja: Ustawianie priorytetu etykiet na podstawie danych
Ta często zgłaszana przez użytkowników funkcja pozwala ustawiać priorytet poszczególnych etykiet. W poprzednich wydaniach QGIS umożliwiał ustawianie priorytetu etykiet dla całej warstwy, ale nie pozwalał na ustawianie priorytetu obiektów w obrębie warstwy. Teraz za pomocą wyrażenia lub pola można na podstawie danych nadawać etykietowaniu wybranych obiektów wyższy priorytet niż pozostałym obiektom w tej samej warstwie!

Więcej szczegółów znajdziesz w [tym artykule](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/)

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz23](images/entries/bd185cde38420f50fb540d742d178768d28ac577.webp)
### Funkcja: Możliwość ustawienia warstw wyłącznie jako przeszkód
Pozwala to użytkownikom ustawić warstwę wyłącznie jako przeszkodę dla etykiet innych warstw, bez renderowania jej własnych etykiet. Oznacza to, że warstwa bez etykiet może stanowić przeszkodę dla etykiet innych warstw, tak aby unikały one obiektów w warstwie przeszkód. Usprawnia to automatyczne rozmieszczanie etykiet, zapobiegając nakładaniu się etykiet i obiektów z innych warstw.

Na zrzucie ekranu widać, że dla warstwy Streets włączono opcję \"Unikaj zasłaniania obiektów tej warstwy przez inne etykiety\". Czerwone etykiety pochodzące z geometrii poligonowych są więc rozmieszczane tak, aby nie przecinały osi ulic. Aby uzyskać poprawne wyniki, musisz włączyć opcję \"Poziomo\" lub \"Swobodnie\" dla warstwy poligonowej.

Pamiętaj, że warstwa może jednocześnie mieć etykiety i pełnić funkcję warstwy przeszkód. W tym celu zaznacz pole \"Unikaj zasłaniania obiektów przez etykiety\" na zakładce \"renderowanie\" w ustawieniach etykiet.

Więcej szczegółów znajdziesz w [tym artykule](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz24](images/entries/de1eae1359ce92045d51c6fa9bc3f014a3f3ae67.webp)
### Funkcjonalność: Etykietowanie przy użyciu reguł
Etykiety obiektów można teraz stylizować za pomocą reguł, co daje jeszcze większą kontrolę nad ich rozmieszczeniem i stylem. Podobnie jak w renderowaniu kartograficznym opartym na regułach, reguły etykietowania można zagnieżdżać, co zapewnia niezwykle elastyczne ustawienia stylu. Na przykład etykiety można renderować różnie w zależności od rozmiaru obiektu, wewnątrz którego będą wyświetlane (jak pokazano na zrzucie ekranu).

Więcej szczegółów znajdziesz we [wpisie na blogu](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/)

**Tę funkcję opracował:** Martin Dobias z [Lutra Consulting](http://www.lutraconsulting.co.uk/) jako podwykonawca [Gis3W](http://www.gis3w.it/)

**Ufundowane przez:** Region Toskanii (Włochy) - SITA (CIG: 63526840AE)

![obraz25](images/entries/8846f57f0395e7f6b2543a92a5c55b67e8b19923.webp)
## Wydruki map
### Funkcje programu: Poprawa nawigacji w Atlasie
Możesz teraz ustawić pole lub wyrażenie jako \"nazwę strony\" w kompozycjach atlasu. Do paska narzędzi atlasu dodano pole kombi z numerem strony, które wyświetla listę dostępnych numerów i nazw stron. Pozwala to przejść bezpośrednio do konkretnej strony atlasu.

Nazwy strony można też używać w wyrażeniach symbolizacji i etykietowania, co umożliwia zaawansowaną stylizację obiektów atlasu na podstawie nazwy ich strony.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz26](images/entries/bbf6147ef8be9d209fa188d6c524bce9d13d5ba8.webp)
### Funkcja: Własny format adnotacji siatki
Adnotacje siatki mapy w kompozytorze można teraz formatować we własnych formatach, obliczanych przez silnik wyrażeń. Teraz możesz używać dowolnego, nawet najbardziej nietypowego formatu numeracji siatki, jakiego wymagają twoje mapy!

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz27](images/entries/a6cd03594ca802015ef4a5bf7806cc1ce291214b.webp)
### Funkcja: Obsługa tekstu wielowierszowego i automatyczne zawijanie tekstu w tabelach atrybutów kompozytora wydruków
Tabele atrybutów w kompozytorze wydruków w pełni obsługują teraz wielowierszowe ciągi znaków. Dodano również możliwość ustawiania pionowego wyrównania tekstu w komórce oraz opcje zawijania tekstu na określonych znakach lub automatycznego dopasowywania zawijania tekstu do szerokości kolumn. Aby wymusić automatyczne zawijanie tekstu z automatycznym doborem wysokości wierszy, ustaw stałą szerokość kolumny.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

**Tę funkcję sfinansowało:** [Miasto Uster](http://gis.uster.ch/)

![obraz28](images/entries/db66b56f79949779ea32126bd22f2f1c9d4b55e6.webp)
### Funkcja: Zaawansowane dostosowywanie koloru tła komórek
Ta zmiana pozwala użytkownikom ustawiać różne kolory dla naprzemiennych wierszy i kolumn, pierwszego/ostatniego wiersza i pierwszej/ostatniej kolumny oraz wiersza nagłówka w tabelach atrybutów kompozytora wydruków.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

**Tę funkcję sfinansowało:** [Miasto Morges](http://www.morges.ch/)

![obraz29](images/entries/68266f6b11599dfa226952455ca150448a5d082a.webp)
### Funkcja: Dodanie opcji dopasowania strony do zawartości i opcji przycinania eksportu do zawartości
W panelu kompozycji dodano nową opcję dopasowania rozmiaru kompozycji do jej zawartości, w razie potrzeby z dodatkowymi marginesami.

Eksport z kompozytora wydruków można również przyciąć do zawartości. Po zaznaczeniu tej opcji obrazy generowane przez kompozytor będą obejmować tylko obszar kompozycji zawierający treść. Dostępna jest również opcja dodania w razie potrzeby marginesów wokół granic elementów.

Jeśli kompozycja zawiera jedną stronę, rozmiar wyniku zostanie dopasowany tak, aby objąć WSZYSTKO, co znajduje się w kompozycji. Jeśli kompozycja jest wielostronicowa, każda strona zostanie przycięta tak, aby obejmowała tylko obszar tej strony zawierający elementy.

Aby to ułatwić, dodano nowe okno dialogowe ustawień eksportu obrazu, które zawiera również wygodne skróty umożliwiające zmianę rozdzielczości wydruku lub wymiarów eksportowanego obrazu.

**Sponsor:** [NIWA](https://www.niwa.co.nz/)

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz30](images/entries/38572cf4aa662cc4463c2a29f3d5ca38aa382632.webp)
### Funkcja: Wymuszanie renderowania warstw wektorowych jako obrazów rastrowych
We właściwościach warstwy, na zakładce renderowania, dodano nową opcję wymuszającą renderowanie warstwy wektorowej jako rastra. Niezwykle szczegółowe warstwy (np. warstwy poligonowe z ogromną liczbą węzłów) mogą powodować, że pliki eksportowane z kompozytora wydruków do formatu PDF/SVG są ogromne, ponieważ zawierają wszystkie węzły. Może to również znacznie spowalniać pracę z plikiem wynikowym lub jego otwieranie w programach zewnętrznych. Teraz można wymusić rasteryzację poszczególnych warstw, dzięki czemu eksportowane pliki nie będą musiały zawierać wszystkich węzłów tych warstw. W rezultacie pliki są mniejsze, a pliki PDF/SVG otwierają się szybciej.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz31](images/entries/0127fe10ecae31dbcd133492c93f33b0d569dcba.webp)
### Funkcja: Sterowanie warstwami mapy i zestawami stylów na podstawie danych
Dodano nową możliwość sterowania na podstawie danych warstwami mapy i zestawami stylów wyświetlanymi na mapie w kompozytorze wydruków. Wyrażenie sterujące warstwami mapy powinno zwracać listę nazw warstw, które zostaną wyświetlone na mapie, rozdzielonych znakiem \| (pionową kreską), a wyrażenie sterujące zestawem stylów powinno zwracać nazwę istniejącego zestawu stylów.

Takie sterowanie warstwami mapy umożliwia tworzenie atlasów \"opartych na warstwach\", w których między stronami atlasu mają zmieniać się warstwy mapy zamiast jej zasięgu lub jednocześnie z nim. Przykładem może być atlas przechodzący przez różne jednostki administracyjne, a jednocześnie przez kilka map historycznych lub zdjęć lotniczych.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

**Tę funkcję sfinansowało:** [Miasto Uster](http://gis.uster.ch/)

![obraz32](images/entries/a8dc3b35df4020897e39c81bd22a469ab5ea6225.webp)
### Funkcjonalność: Opcja ukrycia stron z widoku/eksportu
Dostępna jest teraz opcja ukrywania stron podczas edycji i eksportowania kompozycji. Przydaje się ona w kompozycjach, które nie są przeznaczone do druku i nie są ograniczone żadnymi z góry ustalonymi rozmiarami stron. Możesz ukryć strony, a następnie dowolnie dodawać elementy i zmieniać ich rozmiary, nie rozpraszając się widocznymi granicami stron!

**Sponsor:** [NIWA](https://www.niwa.co.nz/)

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)
## Wtyczki
### Funkcje programu: Aktualizacja wtyczki GRASS
Wtyczkę GRASS zaktualizowano, aby zapewnić obsługę GRASS 7. Warstwy GRASS można przeglądać i wczytywać z przeglądarki QGIS lub panelu przeglądarki. Dane wektorowe GRASS można edytować bezpośrednio w QGIS. Projekt obejmuje następujące pakiety prac:
- Aktualizacja biblioteki wtyczki i kompilacja dla wielu wersji
- Integracja przeglądarki QGIS z panelem przeglądania
- Wsparcie mapsetów, modułów i powłoki shell umożliwiające analizę danych
- edycja warstw wektorowych

Zarówno użytkownicy GRASS 6, jak i GRASS 7 zauważą, że integracja GRASS z QGIS działa znacznie płynniej. Możesz tworzyć warstwy GRASS bezpośrednio w panelu przeglądarki QGIS, nadawać style warstwom wektorowym GRASS za pomocą standardowych narzędzi QGIS do stylizacji oraz używać znanych narzędzi QGIS do digitalizacji, aby tworzyć nowe geometrie wektorowe w zestawie map GRASS.

Zobacz także [stronę projektu aktualizacji wtyczki GRASS dla QGIS](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/) oraz [raport z postępów prac](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/progress.html)

**Tę funkcję opracował:** [Radim Blazek](http://www.gissula.eu/)

**Finansowanie tej funkcji:** zbiórka społecznościowa, zobacz [stronę projektu](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/)

![obraz33](images/entries/fb9ac25e9ca6c5e4030167e289435e995f5af8f5.webp)
## Programowalność
### Funkcja: Przeniesienie narzędzi mapy (app-\>gui)
Ta zmiana umożliwia ponowne wykorzystanie narzędzi mapy w skryptach PyQGIS i wtyczkach napisanych w Pythonie.

**Tę funkcję opracował:** Matthias Kuhn z [OpenGIS](http://www.opengis.ch/)

**Tę funkcję sfinansowano dzięki:** [SIGE](http://www.sige.ch/)
### Funkcja: Edycja warstw za pomocą \`with edit(layer):\`
Przykład:

    from qgis.core import edit
    
    with edit(layer):
       f=layer.getFeatures().next()
       f[0]=5
       layer.updateFeature(f)
    
Spowoduje to automatyczne wywołanie commitChanges() na końcu. Jeśli wystąpi jakikolwiek wyjątek, wszystkie zmiany zostaną wycofane za pomocą rollBack().

**Tę funkcję opracował:** Matthias Kuhn z [OpenGIS](http://www.opengis.ch/)
### Funkcja: Nowe API silnika etykietowania (QgsLabelingEngineV2)
Celem jest zwiększenie elastyczności silnika w porównaniu z implementacją QgsPalLabeling:
> - oddzielić obsługę etykiet tekstowych / diagramów od samego silnika
> - umożliwić stosowanie wielu typów etykiet na jednej warstwie
> - obsługiwać niestandardowych dostawców etykiet (np. zaimplementowanych we wtyczkach)
> - uniezależnić silnik etykietowania od silnika renderowania mapy
> - ułatwić automatyczne testowanie silnika etykietowania i jego komponentów

Więcej szczegółów znajdziesz we [wpisie na blogu](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/)

**Tę funkcję opracował:** Martin Dobias z [Lutra Consulting](http://www.lutraconsulting.co.uk/) jako podwykonawca [Gis3W](http://www.gis3w.it/)

**Ufundowane przez:** Region Toskanii (Włochy) - SITA (CIG: 63526840AE)
### Funkcja: Otwieranie skryptów w zewnętrznym edytorze
Miłośnicy Pythona, radujcie się – możecie teraz otwierać swoje skrypty w zewnętrznym edytorze za pomocą nowego przycisku dodanego do konsoli.

**Tę funkcję opracował:** [Nathan Woodrow](http://nathanw.net/)

![obraz34](images/entries/78acf0058f4306bf408a58df3762dff5986633a7.webp)
### Funkcja: Nowe klasy dla programów PyQGIS
Dodano nową klasę QgsStringUtils, która umożliwia skryptom PyQGIS korzystanie z nowych algorytmów dopasowywania przybliżonego dodanych w wersji 2.12. Obejmują one funkcje wyznaczania odległości edycyjnej Levenshteina między dwoma ciągami znaków oraz obliczania reprezentacji fonetycznej ciągu znaków za pomocą algorytmu soundex. Algorytmy te zostały gruntownie zoptymalizowane pod kątem wydajności, więc możecie już rozpocząć dopasowywanie przybliżone wśród milionów ciągów znaków!

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)
## QGIS Server
### Funkcja: API QGIS Server dla Pythona
QGIS Server jest teraz udostępniany jako biblioteka z API w początkowej (ale rozwijanej) postaci i wiązaniami dla Pythona. Dzięki nowemu API mamy zestaw testów w Pythonie dla głównego komponentu serwera i jego wtyczek. Wywołanie serwera z Pythona jest teraz tak proste jak:

    from qgis.server import QgsServer
    headers, body =  QgsServer().handleRequest(my_query_string)
    
Więcej informacji znajdziesz w [tym artykule](http://www.itopen.it/qgis-server-binding-news/)

**Te prace wykonał i sfinansował**: Alessandro Pasotti z [ItOpen](http://www.itopen.it/)
### Funkcjonalność : getMap w formacie dxf 
Można teraz pobrać wynik żądania WMS GetMap w formacie DXF. Obsługiwane są te same funkcje i ustawienia co w QGIS Desktop. Z tymi samymi ograniczeniami.

| Przykładowy URL: | `http://yourserver.org/cgi-bin/qgismapserver.fcgi?` | `map=/path/to/your/projectfile.qgs&` | `SERVICE=WMS&` | `VERSION=1.3.0&` | `REQUEST=GetMAP&` | `FORMAT=application/dxf&` | `FORMAT_OPTIONS=SCALE:500;MODE:SYMBOLLAYERSYMBOLOGY&` | `FILE_NAME=youroutputfilename.dxf&` | `CRS=EPSG:EPSG:21781&` | `BBOX=695558.73070825,244430.77224034,697158.88528251,245722.25976142&` | `WIDTH=1042&` | `HEIGHT=841&` | `LAYERS=yourdxfexportlayers`

Zobacz także [QGIS jako serwer danych OGC](http://docs.qgis.org/2.18/en/docs/user_manual/working_with_ogc/ogc_server_support.html#dxf-export), gdzie opisano wszystkie dostępne ustawienia.

Na zrzucie ekranu po lewej stronie widać QGIS Web Client z funkcją eksportu do DXF (wykorzystującą QGIS Server), a po prawej ten sam zasięg wyświetlony w Autodesk TrueView.

**Tę funkcję opracował:** Marco Hugentobler [Sourcepole AG](http://www.sourcepole.ch/)

**Tę funkcję sfinansowało:** [Miasto Uster](http://gis.uster.ch/)

![obraz35](images/entries/beb2e9c00102c67ae703eac097ffba8866379609.webp)
## Styl
### Funkcjonalność: Eksport miniaturek z menadżera stylów
Menedżer stylów umożliwia teraz eksport wybranych miniaturek stylów jako obrazów SVG lub PNG.

**Tę funkcję opracował:** [Nathan Woodrow](http://nathanw.net/)

![obraz36](images/entries/8861a040751804f6c2691ee4d93d410efd6d99ac.webp)
### Funkcja: Nowa opcja ograniczania rozmiaru w mm przy użyciu rozmiarów w jednostkach mapy
Wcześniej można było jedynie ograniczać zakres skal dla rozmiarów wyrażonych w jednostkach mapy. Teraz można również ograniczyć odpowiadający im rozmiar wyświetlany w mm.

![obraz37](images/entries/b822235ddb09b4184b926bf2e0acc5c892147d0b.webp)
### Funkcja: Ulepszenia modułu renderującego z przesunięciem punktów
- Można określać tolerancję w mm/pikselach dla modułu renderującego z przesunięciem punktów
- Możliwość ustawienia przezroczystości kolorów
- Tryb rozmieszczania na współśrodkowych pierścieniach (umożliwia bardziej zwarte wyświetlanie niż przy użyciu samych pierścieni)

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz38](images/entries/33b5f15429279a7ec75dd1f6a2e01b1a7df789ca.webp)
### Funkcjonalność: Wszystkie palety kolorów są teraz edytowalne
W QGIS 2.12 obok każdego pola wyboru palety kolorów dodano przyciski \"edytuj\". Pozwala to łatwo edytować istniejącą paletę kolorów bez konieczności tworzenia nowej i nadpisywania istniejącej.

![obraz39](images/entries/6ca1426e6e9bfd5500b08fb2185ae50a77258892.webp)
### Funkcja: Ulepszona obsługa obrysów znaczników SVG
W QGIS 2.12 naprawiono szereg problemów z obsługą obrysów w symbolach znaczników SVG i wypełnień SVG.

Poprzednie wersje QGIS renderowały obrysy o grubości znacznie mniejszej niż ustawiona, a rysowanie SVG z grubością obrysu wyrażoną w jednostkach mapy nie działało poprawnie.

Problemy te naprawiono w QGIS 2.12, ale w rezultacie może być konieczna aktualizacja symbolizacji projektu, jeśli wcześniej ustawiono zbyt grube obrysy symboli, aby obejść te błędy. Na obrazie widać porównanie znaczników SVG w oknach dialogowych warstwy symbolu w QGIS 2.12 i QGIS 2.10.

![obraz40](images/entries/a678d22393345b4fcc07b5bd023babe383151b46.webp)
### Funkcjonalność: Dodano piksele do wszystkich list wyboru opcji rozmiar symboli
We wszystkich widżetach służących do wprowadzania rozmiaru dostępna jest teraz trzecia opcja \"piksel\", obok \"mm\" i \"jednostek mapy\". Dotyczy to rozmiarów symboli, szerokości obrysów, rozmiarów kresek, przesunięć itp. Może to pomóc przy projektowaniu na potrzeby ekranów, a nie druku.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz41](images/entries/cbc683061bcc06764361ab79874f1020ccfe8eb7.webp)

{{<content-end >}}
