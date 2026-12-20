---
HasBanner: false
draft: false
releaseDate: '2021-10-22'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.22
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.22{#changelog322 }
![obraz1](images/projects/badbeb89221e014ed31e7ea07919c9e734df39b2.png)

Data wydania: 2021-10-22

Wydanie QGIS 3.22 Białowieża ma uczcić 100. rocznicę powstania [Białowieskiego Parku Narodowego](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_National_Park) w Polsce, założonego w 1921 roku. [Puszcza Białowieska](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_Forest), położona na granicy Polski i Białorusi, jest jednym z ostatnich lasów pierwotnych na świecie. To jeden z nielicznych naturalnych lasów o charakterze pierwotnym na nizinach Europy w strefie klimatu umiarkowanego, objęty ochroną od ponad 600 lat. Wyjątkową wartość Puszczy Białowieskiej potwierdzono wpisaniem jej na [Listę światowego dziedzictwa przyrodniczego UNESCO](https://whc.unesco.org/en/list/33).

Puszcza Białowieska zawdzięcza swoją nazwę wsi Białowieża, położonej w samym jej środku. Jest to jedna z najstarszych osad w okolicy, obecnie miejsce licznych badań naukowych i aktywności turystycznych. Dziś we wsi działają trzy placówki badawcze: [Białowieska Stacja Geobotaniczna Uniwersytetu Warszawskiego](https://bsg.bialowieza.pl/en/), [Instytut Biologii Ssaków Polskiej Akademii Nauk](https://ibs.bialowieza.pl/en/) oraz [Zakład Lasów Naturalnych Instytutu Badawczego Leśnictwa](https://www.ibles.pl/en/web/guest/home). Ponadto do Białowieży przyjeżdża wielu naukowców z Polski i zagranicy, aby prowadzić badania, więc w okolicy są też inni użytkownicy QGIS, a także kolejne projekty wzbogacające ekosystemy otwartych danych i otwartego oprogramowania, takie jak projekt [Open Forest Data](https://openforestdata.pl/).

Więcej o projekcie i tym wydaniu QGIS dowiesz się na poświęconej projektowi stronie internetowej <https://qgisbialowieza.pl>.

To bogate w funkcje wydanie zawiera mnóstwo usprawnień ułatwiających korzystanie z programu oraz elementów sterujących dodanych do różnych zaawansowanych funkcji. Oprócz wielu dodatkowych funkcji związanych z siatkami i usprawnień działania QGIS Desktop oferuje teraz narzędzia adnotacji i obsługę warstw adnotacji, a także wiele, wiele więcej. Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, obejrzyj film prezentujący najważniejsze z nich: <https://youtu.be/U-RHBt6WZi8>

Chcielibyśmy również serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim tak licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcecie poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyjcie na [QGIS.ORG](https://www.qgis.org/) i dołączcie do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na rzecz projektu małe i duże kwoty, znajdziesz na naszej [liście darczyńców]({{< ref "/funding/donate/donors.md" >}}). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę członkostwa wspierającego]({{< ref "/funding/membership.md" >}}), aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełną listę obecnych sponsorów zamieszczamy poniżej — wszystkim naszym sponsorom bardzo serdecznie dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do używania go niezależnie od ich sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Przypisy
### Nowość: Właściwości i efekty warstw adnotacji
Dodatkowe właściwości warstw adnotacji obejmują teraz:
- Okno właściwości warstwy adnotacji, zawierające podstawowe informacje o warstwie oraz ustawienia zakresów skali, krycia, trybu mieszania i efektów rysowania warstwy
- Możliwość wyświetlenia właściwości głównej warstwy adnotacji za pomocą paska narzędzi adnotacji (główna warstwa adnotacji jest ukrytą warstwą, która zawsze znajduje się nad wszystkimi innymi warstwami mapy, więc nie można otworzyć jej okna właściwości z poziomu drzewa warstw)
- Ustawienia krycia/trybu mieszania/efektu rysowania warstwy adnotacji w panelu stylizacji warstw, umożliwiające interaktywne wprowadzanie zmian

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Edycja węzłów elementu adnotacji
Narzędzie modyfikacji adnotacji pozwala teraz edytować węzły elementu adnotacji przez kliknięcie istniejącego węzła i przesunięcie go. Obsługa jest zgodna ze standardowymi schematami QGIS i wygląda następująco:
- Kliknij lewym przyciskiem myszy, aby rozpocząć przesuwanie
- Kliknij ponownie lewym przyciskiem myszy, aby zastosować zmiany
- Kliknij prawym przyciskiem myszy, aby anulować
- Zaznaczenie węzła i naciśnięcie klawisza Delete spowoduje usunięcie węzła
- Dwukrotne kliknięcie segmentu spowoduje dodanie węzła

![obraz2](images/entries/4510afc65b63bab4ab46e0408a6c4c4207aff40f.gif)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Przesuwanie zaznaczonej adnotacji klawiszami strzałek
Zaznaczony element adnotacji można przesuwać klawiszami strzałek.

Ta funkcja umożliwia korzystanie ze skrótów klawiszowych według tego samego schematu obsługi co w przypadku elementów układu:
- `shift + cursor`: Duże przesunięcie
- `alt + cursor`: przesunięcie o 1px

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Narzędzia do tworzenia liniowych/ poligonowych elementów adnotacji
Do narzędzi adnotacji dodano funkcje tworzenia nowych liniowych i poligonowych elementów adnotacji.

Obsługują one te same interakcje co rysowanie obiektów wektorowych, takie jak przyciąganie, trasowanie, korzystanie z panelu CAD, usuwanie wierzchołków klawiszem Backspace, tryby digitalizacji krzywych i digitalizacji swobodnej oraz inne.

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowe narzędzie do tworzenia tekstu punktowego
Opracowano mechanizm tworzenia nowych elementów adnotacji za pomocą narzędzi mapy, umożliwiający również tworzenie nowych punktowych adnotacji tekstowych.

![obraz3](images/entries/4822b0a64c8a57a049ae15acb8c77a27709172d5.gif)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Pasek narzędzi adnotacji
Dodano nowy pasek narzędzi adnotacji, który udostępnia następujące działania:
- Utwórz nową pustą warstwę adnotacji w bieżącym projekcie.
- Narzędzie \"Modyfikuj adnotacje\", które udostępnia interfejs do edycji istniejących adnotacji.

Funkcja modyfikowania adnotacji obsługuje następujące operacje:
- Kliknięcie istniejącej adnotacji zaznacza ją i wyświetla jej właściwości w panelu stylu warstwy, w tym symbol, skalę odniesienia, indeks z itp./
- Kliknij lewym przyciskiem myszy zaznaczony element adnotacji, aby rozpocząć jego przesuwanie. Kliknięcie prawym przyciskiem myszy lub naciśnięcie klawisza Escape anuluje przesunięcie, a ponowne kliknięcie lewym przyciskiem myszy je zatwierdzi.
- Naciśnięcie klawisza Delete, gdy adnotacja jest zaznaczona, spowoduje jej usunięcie

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Narzędzia mapy
### Funkcja: Dodanie narzędzia mapy \"Pomiar azymutu\"
To narzędzie działa podobnie do istniejącego narzędzia mapy \"Pomiar kąta\", ale wymaga od użytkownika kliknięcia tylko dwóch punktów na mapie i wyświetla azymut między nimi.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Interfejs użytkownika
### Funkcja: Przełączanie trybu edycji wielu zaznaczonych warstw
Działanie *Przełącz tryb edycji* zmodyfikowano tak, aby można je było uruchomić dla wszystkich zaznaczonych warstw, co ułatwia jednoczesne rozpoczynanie i kończenie sesji edycji wielu warstw. Choć stan sesji edycji może być różny dla poszczególnych zaznaczonych warstw, edycja zostanie włączona lub wyłączona dla wszystkich zaznaczonych warstw — przeciwnie do bieżącego stanu aktualnie aktywnej warstwy. Ta funkcjonalność obejmuje pozycję menu *Warstwa \> Przełącz tryb edycji*, przycisk *Przełącz tryb edycji* na pasku narzędzi digitalizacji oraz pozycję *Przełącz tryb edycji* w menu kontekstowym warstw.

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Identyfikacja w grupach warstw i we wszystkich zaznaczonych warstwach
Narzędzie identyfikacji obiektów obsługiwało już wiele trybów wyboru, a teraz tryb \"bieżąca warstwa\" rozszerzono o obsługę wyboru grup warstw i identyfikację obiektów ze wszystkich zaznaczonych warstw. Identyfikowane będą tylko obiekty z widocznych warstw w grupie warstw.

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Nowość: Dodanie działania \'Pokaż w plikach\' dla wszystkich plików w przeglądarce
Otwiera okno eksploratora plików i od razu zaznacza plik

Naprawia też istniejące działanie \"Właściwości pliku\", tak aby było wyświetlane niezależnie od typu pliku i nie pojawiało się błędnie w niektórych sytuacjach.

![obraz4](images/entries/f80090adb3c2f85fa81b5689741afd936f8d5439.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Styl
### Nowość: Niestandardowe jednostki dla warstw symbolu typu generator geometrii
Generatory geometrii udostępniają teraz opcję wyboru jednostek, w których mają być zwracane geometrie, zamiast obsługiwać wyłącznie jednostki zdefiniowane w układzie współrzędnych warstwy. Jest to szczególnie przydatne, gdy symbol nie jest powiązany z warstwą, na przykład gdy jest używany w elementach układu.

Aktualizacja udostępnia następujące jednostki do wyboru:
- Jednostki mapy (opcja domyślna, zgodna z poprzednim zachowaniem)
- milimetry
- piksele
- cale
- Punkty

Po wybraniu milimetrów, pikseli, cali lub punktów w wyrażeniu będzie dostępna zmienna \@map_geometry, zawierająca geometrię obiektu w określonych jednostkach (względem ramki mapy), natomiast zmienna \$geometry pozostaje dostępna w wyrażeniu w jednostkach mapy układu współrzędnych warstwy.

![obraz5](images/entries/d1c6b0c69cf9dd8247d1dc0e370d0182b550f48a.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Skala odniesienia symbolizacji dla warstw wektorowych
Udostępniono opcję umożliwiającą konfigurację skal odniesienia dla symbolizacji obiektów na warstwach wektorowych.

W praktyce określa to skalę mapy, przy której skonfigurowane rozmiary symboli i etykiet można wyrazić w jednostkach stosowanych na papierze, takich jak milimetry czy punkty. Rozmiary te będą następnie automatycznie skalowane na podstawie stosunku skali odniesienia do skali bieżącego widoku mapy.

Na przykład, jeśli warstwę liniową skonfigurowano tak, aby używała linii o szerokości 2mm przy skali odniesienia 1:2000, obiekt będzie renderowany liniami o szerokości 4mm przy skali mapy 1:1000 lub 1mm przy skali mapy 1:4000.

Tę funkcję sfinansowała firma North Road dzięki SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Opcja filtra odwracającego kolory przy renderowaniu rastrów
Nowa opcja odwracania kolorów pozwala teraz odwrócić kolory renderowanego rastra. Może się to przydać w wielu sytuacjach. Na przykład jasny rastrowy podkład mapowy można szybko zmienić w ciemny bez konieczności ponownego tworzenia rastrowego zestawu danych.

![obraz6](images/entries/0fc6bce9e9240b7e354b84d7477439798fd64a59.gif)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Etykietowanie
### Funkcja: Określanie jednostki obrotu etykiet definiowanego przez dane
Określ jednostkę kąta obrotu etykiet definiowanego przez dane

![obraz](images/entries/126294292-06c91bd5-83d2-4d6f-88a2-38fa2d303c86.webp)

![Peek 2021-08-29 14-38](images/entries/131250678-52360214-31a9-4cf9-ad84-b10a4f78c431.gif)

Tę funkcję opracował [Damiano Lombardi](https://github.com/domi4484)
## Siatka
### Funkcja: Tworzenie nowej warstwy siatki
QGIS obsługuje teraz tworzenie nowych warstw siatki.

Siatki można tworzyć w następujących wariantach:
- Nowa pusta warstwa siatki
- Nowy szkielet siatki na podstawie istniejącej siatki w projekcie
- Nowy szkielet siatki na podstawie istniejącej siatki z pliku

![obraz9](images/entries/8ba4033bf4f8eea7e3776db420b34d6c51358859.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Edycja szkieletu siatki
QGIS obsługuje teraz edycję szkieletu siatki, co pozwala zapewnić spójność siatki oraz cofać i ponawiać operacje edycji.

Wprowadza to do API Pythona w QGIS klasę `QgsMeshEditor`, która umożliwia wykonywanie operacji edycji, oraz klasę QgsTopologicalMesh, która nie jest dostępna w API Pythona, ale służy do zapewnienia poprawności topologicznej edytowanych elementów siatki i modyfikowania danych.

![obraz10](images/entries/71bed70b1ced3fef5e3b8190cc613f3cb60f0fac.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Cykl edycji struktury siatki
Funkcję tę wprowadzono w ramach [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), który opisuje wprowadzenie narzędzi edycji siatki, wprowadza zmiany w interfejsie użytkownika i udostępnia nowe funkcje w API.

Edycja struktury siatki obsługuje teraz pełny zestaw funkcji do zarządzania cyklem edycji, w tym rozpoczynanie, zatwierdzanie, wycofywanie i anulowanie, podobnie jak w przypadku warstw wektorowych.

![obraz11](images/entries/9463f4559796ff4808fcd05d1ffbec3aa6d6bae4.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Narzędzie mapowe do edycji siatki
Funkcję tę wprowadzono w ramach [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), który opisuje wprowadzenie narzędzi edycji siatki.

Narzędzie mapowe do edycji siatki obsługuje teraz następujące operacje:
- Dodaj wierzchołki/ ściany
- Zaznacz wierzchołki/ ściany
- Usuń wierzchołki/ ściany
- Zmień wartości Z wierzchołków
- Przesuń wierzchołki
- Interakcja z krawędziami
- Podziel ściany

![obraz12](images/entries/ce164b754aff6438bb6db52a4d5c2eb3e103af62.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Usprawnienia zaawansowanej edycji siatki
Funkcję tę wprowadzono w ramach [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), który opisuje wprowadzenie narzędzi edycji siatki, wprowadza zmiany w interfejsie użytkownika i udostępnia nowe funkcje w API.

Interfejs użytkownika QGIS udostępnia funkcje triangulacji Delaunaya i zagęszczania ścian, dostępne w menu kontekstowym na mapie po zaznaczeniu wierzchołków i/ lub ścian warstwy siatkowej. Po wprowadzeniu kolejnych funkcji opcje te mogą zostać przeniesione do przycisków na pasku narzędzi siatki.

![Narzędzie mapy do zagęszczania](images/entries/125721486-055c4cc3-5309-4455-bc5c-e00d6f349bc4.gif)

API QGIS również rozszerzono o obsługę zaawansowanej edycji siatek, którą wprowadza nowa abstrakcyjna klasa interfejsu QgsMeshAdvancedEditing. Można implementować klasy pochodne tej klasy, aby wykonywać zaawansowane operacje edycji siatki: generować ściany do dodania do siatki lub wykonywać określone operacje na wielu ścianach lub wierzchołkach. Zaawansowaną edycję wykonuje się przez przekazanie instancji QgsMeshAdvancedEditing do instancji QgsmeshEditor, a zmiany są stosowane tak jak w przypadku innych operacji edycji.

W ramach tej funkcji zaimplementowano dwie funkcje zaawansowanej edycji:
- Triangulacja Delone
- Zagęszczanie ścian

![obraz14](images/entries/a914bfb8a85bf2ab2232e8bfad6c3af3cdd751cb.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Zaznaczanie edytowalnych elementów siatki za pomocą poligonu
Podczas edycji siatki użytkownicy mogą teraz zaznaczać jej elementy w obrębie zdigitalizowanego obszaru. Każdy wierzchołek poligonu wprowadza się lewym przyciskiem myszy, a kliknięcie prawym przyciskiem kończy i zatwierdza poligon, zaznaczając przecinające się z nim elementy siatki (ściany i wierzchołki). Klawisz Backspace pozwala usunąć ostatni wierzchołek, a klawisz Escape umożliwia powrót do zwykłego trybu digitalizacji.

Funkcja obsługuje dwa tryby działania z różnymi predykatami zaznaczania:
- Zaznaczane będą elementy stykające się (domyślnie), czyli częściowo zawarte lub przecinające się (zielony tymczasowy obrys).
- Zaznaczane będą elementy zawarte, czyli mieszczące się w całości wewnątrz (niebieski tymczasowy obrys).

![obraz15](images/entries/6a687b260a4d3a41c432360336393ee2746997c8.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Zaznaczanie elementów siatki na podstawie istniejących geometrii
Dodano dwie akcje do zaznaczania elementów siatki na podstawie geometrii z istniejących warstw wektorowych.

Po zaznaczeniu geometrii warstwy wektorowej użytkownik może użyć tych narzędzi do zaznaczenia elementów siatki za pomocą predykatów stykania się lub zawierania.

![obraz16](images/entries/4a918fc1feabd7e3c68282b1b6d052c8504d6013.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Zaznaczanie elementów siatki za pomocą wyrażenia
Utworzono interfejs do zaznaczania elementów siatki za pomocą wyrażenia podczas jej edycji. Dodano również kontekstową funkcję wyrażeń `$face_area`, która zwraca pole powierzchni ściany siatki.

![obraz17](images/entries/141acf32014c3ce387ff61e39cabf3e04c6d3896.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Przekształcanie pojedynczego wierzchołka
Nowy tryb edycji w narzędziu do przekształcania siatki pozwala użytkownikowi importować współrzędne pojedynczego zaznaczonego wierzchołka.

Przycisk narzędzia w prawym górnym rogu okna Przekształć wierzchołki siatki przełącza ten tryb, a po każdym zaznaczeniu pojedynczego wierzchołka dostępne pola są automatycznie wypełniane, aby użytkownik mógł odpowiednio dostosować jego współrzędne.

![obraz18](images/entries/2148b3024a51a218bafafbbe26f74c30692222f6.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Przeindeksowanie/ przenumerowanie warstwy siatki
Użytkownicy mogą teraz przeindeksować (lub przenumerować) wierzchołki i ściany warstwy siatki podczas edycji. Przenumerowanie optymalizuje siatkę za pomocą algorytmu Cuthilla-McKee.

![obraz19](images/entries/5da7e6705568488c08fbf7faaf311b2eca46c9da.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Wymuszanie dopasowania siatki do polilinii
Podczas edycji obiektów siatki użytkownicy mogą teraz je przekształcać, wymuszając ich dopasowanie do powierzchni określonej przez istniejące polilinie, czyli linie nieciągłości. Ściany są dopasowywane do przebiegu linii nieciągłości, co oznacza, że krawędzie napotkanych ścian muszą leżeć na tych liniach. Użytkownicy mogą zaznaczyć geometrie linii nieciągłości, a następnie użyć przeznaczonego do tego przycisku, aby przekształcić przecinające się z nimi elementy siatki.

Dostępne ustawienia przekształcenia obejmują:
- Dodawanie nowych wierzchołków w miejscach, gdzie linie przecinają krawędzie wewnętrzne
- Interpolowanie wartości Z nowo dodanych wierzchołków na podstawie siatki lub linii
- Ustawienie tolerancji pozwalające przesuwać istniejące wierzchołki na właściwe miejsca i zapobiegać tworzeniu nowych wierzchołków wzdłuż linii w określonej odległości

![Dopasowanie do linii nieciągłości](images/entries/132239197-096d733b-b519-4aab-9384-79724fd84331.gif)

Choć termin \"linie nieciągłości\" zwykle odnosi się do polilinii, które narzucają powierzchni lub siatce TIN określony przebieg, linie te często stanowią część samej siatki, a przy kolejnych operacjach powierzchnia nadal musiałaby się do nich dopasowywać. Ta funkcja przekształca powierzchnię w sposób statyczny, dzięki czemu przyszłe operacje nie są ograniczone liniami użytymi do transformacji elementów siatki.

![obraz21](images/entries/704c731583ce48d963fe9878177bc40639ae3078.webp)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Transformacja siatki za pomocą wyrażenia
Użytkownik może wykonywać transformacje geometryczne siatki, używając wyrażenia do zmiany współrzędnych wierzchołków. Wszystkie współrzędne (X,Y,Z) zaznaczonych wierzchołków można obliczyć za pomocą wyrażenia, co pozwala przekształcać siatkę z zachowaniem jej poprawności.

Jeśli wyrażenie jest poprawne, wybranie opcji \"Podgląd transformacji\" spowoduje obliczenie na jego podstawie nowych współrzędnych siatki i sprawdzenie, czy transformacja jest poprawna i można ją zastosować.

Jeśli podgląd jest zielony, przekształcona siatka jest poprawna i użytkownik może zastosować transformację. Jeśli podgląd jest czerwony, przekształcona siatka jest niepoprawna i użytkownik nie może zastosować transformacji.

Po zastosowaniu transformacji użytkownicy mogą cofnąć lub ponowić operację.

![obraz22](images/entries/04937a2d9bba1e27712351f52e6b6f4d5fc0be4d.gif)

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Renderowanie
### Funkcja: Możliwość używania fizycznego dpi w widoku mapy
Udostępniono nowe ustawienie umożliwiające prawidłowe używanie fizycznego DPI ekranu zamiast logicznego DPI, dzięki czemu symbole mogą być renderowane jednakowo na różnych podłączonych urządzeniach (o wysokim i niskim dpi) oraz w aplikacjach mobilnych, takich jak QField.

To ustawienie jest domyślnie wyłączone, aby symbole nie były skalowane inaczej niż w poprzednich wersjach QGIS.

Tę funkcję opracował [Matthias Kuhn](https://github.com/m-kuhn)
### Funkcja: Krycie warstwy rastrowej definiowane na podstawie danych
Udostępniono nową kontrolkę umożliwiającą definiowanie krycia rastra na podstawie danych. Pozwala to różnicować sposób prezentacji warstwy rastrowej w różnych kontekstach, np. na poszczególnych stronach atlasu, uzależniać go od widoczności innej warstwy lub dostosowywać za pomocą zmiennych czasowych itp.

Dodatkowo dla warstw rastrowych dodano tryb czasowy \"tylko przerysowuj warstwę\", który powoduje przerysowanie warstwy rastrowej w każdej nowej klatce animacji, podobnie jak analogiczna funkcja dla warstw wektorowych. Może to być przydatne w wielu kontekstach, np. gdy warstwa korzysta z zależnych od czasu wartości wyrażeń, takich jak krycie modułu renderującego definiowane na podstawie danych, aby stopniowo wyświetlać lub wygaszać warstwę rastrową w animacji.

![obraz23](images/entries/881acd52afafba75698f1d7668794b80b594baef.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Układy wydruku
### Funkcja: Obsługa predefiniowanych skal w atlasach opartych na obiektach punktowych
Elementy mapy w układzie zyskały obsługę trybu predefiniowanej skali, gdy są sterowane przez atlasy oparte na obiektach punktowych. Zapewnia to prawidłowe działanie, gdy obiekty atlasu mają geometrie wielopunktowe o obwiedniach o różnej powierzchni.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Wcięcia grup i podgrup legendy
Do sekcji \"Odstępy\" we właściwościach legendy dodano dwie nowe pozycje:
- Wcięcie elementów grupy
- Wcięcie elementów podgrupy

Elementy należące do grup lub podgrup zostaną przesunięte w prawo o podaną wartość. Kształty legendy dodane po lewej stronie pozycji również zostaną objęte wcięciem.

![obraz24](images/entries/3792e9ae5124b81f1b4289cab220fdbb237851a8.webp)

Tę funkcję opracował [Jürnjakob Dugge](https://github.com/jdugge)
## Wyrażenia
### Nowość: Funkcje wyrażeń dla siatek — vertex_as_point i vertex_z
Dodano wyrażenia do pracy z warstwami siatkowymi, z następującymi funkcjami zwracającymi wartości związane z bieżącym wierzchołkiem:
- `$vertex_as_point`: zwraca bieżący wierzchołek jako geometrię punktową
- `$vertex_z`: zwraca wartość Z bieżącego wierzchołka.

Te dwie funkcje są kontekstowe i należy je dodać do `QgsExpressionContext` za pomocą `QgsExpressionContextUtils::meshExpressionScope()`, aby utworzyć odpowiedni `QgsExpressionScope`.

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Funkcja wyrażenia \$z
Wartość z bieżącego obiektu w kontekście wyrażenia można teraz pobrać za pomocą `$z`

Tę funkcję sfinansowała firma [Hydrotec](https://www.hydrotec.de/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Nowość: Wyrażenie transformacji afinicznej
Do wyrażeń QGIS dodano funkcję affine_transform.

Tę funkcję opracował [Antoine Facchini](https://github.com/Koyaani)
### Nowość: Wyrażenie odległości w linii prostej 2D
W wyrażeniach QGIS jest teraz dostępna funkcja straight_distance2d, która zwraca odległość w linii prostej (euklidesową) między pierwszym a ostatnim wierzchołkiem obiektu o geometrii krzywej.

Tę funkcję opracował [Antoine Facchini](https://github.com/Koyaani)
### Nowość: Dodanie wyrażenia sinuosity
Do wyrażeń QGIS dodano funkcję sinuosity.

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Nowość: Nowe funkcje exif() i exif_geotag()
Do silnika wyrażeń QGIS dodano dwie nowe funkcje do odczytu znaczników exif z plików obrazów. Są to:
- exif(path, tag) : ta funkcja zwraca wartość znacznika wskazanego ciągiem znaków dla pliku obrazu o podanej ścieżce; jeśli drugi, opcjonalny parametr nie zostanie podany, funkcja zwróci obiekt typu mapa zawierający *wszystkie* znaczniki exif i ich wartości.
- exif_geotag(path) : ta funkcja zwraca geometrię punktową na podstawie geotagów exif zawartych w pliku obrazu o podanej ścieżce.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Wektoryzacja
### Nowość: Optymalizacja algorytmu przyciągania geometrii
Dzięki kolejnym pracom optymalizacyjnym przyciąganie geometrii działa teraz błyskawicznie. Małe wartości odległości przyciągania, które zawieszały QGIS na dobre, należą już do przeszłości.

Tę funkcję sfinansowała firma [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Nowość: Konwersja na krzywą za pomocą narzędzia wierzchołków
Narzędzie wierzchołków obsługuje teraz konwersję wierzchołków na wierzchołki krzywych i odwrotnie, umożliwiając użytkownikom przekształcanie wierzchołków za pomocą klawiszy \"C\" i \"O\".

Dodatkowo w API QGIS wprowadzono metody `convertVertex()` dla obiektów `QgsGeometry` i `QgsCompoundCurve`.

![obraz25](images/entries/fcc006352c7b09e37d6d8511ecb7fe2ae6a8be50.gif)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch/)

Tę funkcję opracował [Olivier Dalang](https://github.com/olivierdalang)
### Funkcja: Dodanie obsługi Z/M do zaawansowanej digitalizacji
Narzędzia zaawansowanej digitalizacji QGIS obsługują teraz wprowadzanie wartości Z i M określonych przez użytkownika, co znacznie zwiększa kontrolę nad nowo digitalizowanymi obiektami, takimi jak elementy sieci 3D.

![obraz26](images/entries/287d041be909700393995e3018fba76f41e09a67.gif)

Tę funkcję sfinansowała Métropole Européenne de Lille \@Jean-Roc

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
## Zarządzanie danymi
### Funkcja: Obsługa metody „przeciągnij i upuść” w widżecie plików zewnętrznego magazynu danych
Użytkownicy mogą teraz korzystać z metody „przeciągnij i upuść” w widżecie zasobów zewnętrznych, jeśli zdefiniowano i odpowiednio skonfigurowano zewnętrzny magazyn danych.

![obraz27](images/entries/038bb187a174a4c491f3f2db6ef03cec5b75e43d.gif)

Tę funkcję sfinansowało [Lille Metropole](https://www.lillemetropole.fr/)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Rozmiar i data ostatniej modyfikacji zestawu danych zapisanego w plikach w oknie właściwości warstwy
Panel informacyjny w oknie właściwości warstwy wyświetla teraz rozmiar i datę ostatniej modyfikacji zestawów danych zapisanych w plikach, dzięki czemu nie trzeba już sprawdzać tych szczegółów w menedżerze plików. Te dodatkowe informacje są również widoczne w sekcji informacyjnej panelu przeglądarki. W przypadku zestawów danych składających się z więcej niż jednego pliku rozmiar będzie odpowiadał sumie rozmiarów wszystkich plików pomocniczych tworzących zestaw danych.

![obraz28](images/entries/10c72ab958bb1e7a59f8f81afb81d33780ed0834.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Zmiana nazw plików w przeglądarce QGIS
W przeglądarce QGIS do podmenu Zarządzaj dla plików dodano działanie Zmień nazwę. Jeśli plik, którego nazwa jest zmieniana, odpowiada zestawowi danych przestrzennych z wieloma plikami pomocniczymi, ich nazwy również zostaną odpowiednio zmienione.

Ponadto, jeśli plik jest warstwą obecną w bieżącym projekcie, użytkownicy otrzymują ostrzeżenie oraz pytanie, czy chcą automatycznie zaktualizować wszystkie ścieżki warstw, aby uwzględnić tę zmianę.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Przeniesienie funkcji \"dodaj warstwę gpx\" z narzędzi GPS do Menedżera źródeł danych
Funkcję dodawania warstw GPX z wtyczki Narzędzia GPS przeniesiono na nową stronę \"Dodaj dane GPS\" w Menedżerze źródeł danych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wczytywanie projektów z GPKG metodą przeciągnij i upuść
Dotychczas przy korzystaniu z metody przeciągnij i upuść dla formatu GPKG do wczytania do QGIS wyświetlane były jedynie warstwy obiektowe.

QGIS będzie teraz wyświetlać projekty osadzone w pliku GPKG po dodaniu tego pliku do widoku mapy QGIS metodą „przeciągnij i upuść”.

![obraz29](images/entries/3672e8bb8d50bf1593252343da8fd8ff78a46535.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa zewnętrznych magazynów danych
QGIS zawiera teraz API zewnętrznych magazynów danych, zgodnie z propozycją przedstawioną w [QEP 196](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/196).

Implementacja obejmuje następujące funkcje:
- API zewnętrznych magazynów danych
- Rejestr zawierający wszystkie mechanizmy obsługi zewnętrznych magazynów danych
- Zewnętrzny magazyn danych SimpleCopy, który zapisuje wybrany zasób zewnętrzny w określonym miejscu na dysku
- Obsługa WebDAV

Ponadto dodano widżet umożliwiający konfigurację i wizualizację mechanizmów obsługi oraz komponentów zewnętrznych magazynów danych. Widżet trybu przechowywania (Plik lub Katalog) nie jest obecnie widoczny po wybraniu zewnętrznego magazynu danych, a ustawienia ścieżek względnych są ukryte, ponieważ ścieżki względne nie mają zastosowania do danych w magazynach zewnętrznych.

![obraz30](images/entries/c16663cabec529b113bb73919141bf50bf142c9e.gif)

Tę funkcję sfinansowało [Lille Metropole](https://www.lillemetropole.fr/)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Formularze i widżety
### Funkcja: Akcje w formularzach projektowanych metodą „przeciągnij i upuść”
Akcje warstw są teraz dostępne w formularzach tworzonych w projektancie metodą „przeciągnij i upuść”

![obraz31](images/entries/d8af279071ac38fdc63fbd3980077155db39bd0f.gif)

Tę funkcję sfinansował [Urząd Geoinformacji Kantonu Solura](https://geo.so.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Legenda warstwy
### Nowość: Używanie ikony zastępczej w legendzie warstw rastrowych
Dodano nową funkcję umożliwiającą wybór obrazu zastępczego, który można wykorzystać w pozycji legendy warstwy rastrowej lub wektorowej. Jest to bardzo przydatne w niektórych sytuacjach, na przykład podczas korzystania z warstw rastrowych w QGIS Server: zamiast długich list wartości z palety w odpowiedzi na żądania GetLegendGraphic zwracany jest dostosowany wynik. To tylko jeden z wielu przypadków zastosowania.

![obraz32](images/entries/f06524b9f422ee1ced55d9d79b816cabc5ea212d.webp)

Tę funkcję sfinansował [kanton Glarus](https://www.gl.ch/verwaltung/bau-und-umwelt/hochbau/raumentwicklung-und-geoinformation/geoportal-kanton-glarus.html/808)

Tę funkcję opracował [mhugent](https://github.com/mhugent)
## Narzędzia analizy
### Nowość: Dodanie funkcji if() do kalkulatora rastrów
Obsługa prostych instrukcji if() w kalkulatorze rastrów była od dawna oczekiwaną funkcją QGIS.

Chociaż kalkulator rastrów od pewnego czasu obsługiwał instrukcje warunkowe, składnia i struktura wyrażeń były często rozwlekłe i złożone.

Kalkulator rastrów będzie teraz obsługiwał proste instrukcje warunkowe z powszechnie stosowaną składnią `if ( condition , option1 , option2 )`, w której pierwsza opcja zostanie użyta, jeśli warunek jest prawdziwy, a w przeciwnym razie zostanie użyta druga opcja.

![obraz33](images/entries/c5d6968380879133ddb31ab2d0f755d6d2048402.gif)

Tę funkcję opracował [Francesco Bursi](https://github.com/Franc-Brs)
### Funkcja: Obsługa rastrów wirtualnych w kalkulatorze rastra
Do kalkulatora rastra QGIS dodano obsługę dostawcy danych rastrów wirtualnych, co pozwala teraz użytkownikom wykonywać operacje w kalkulatorze rastra bez określania pliku wyjściowego ani zapisywania wynikowego rastra na dysku.

Opcję tę włącza się w interfejsie użytkownika, zaznaczając pole wyboru \"Utwórz raster w locie zamiast zapisywać warstwę na dysku\" w kalkulatorze rastra. Jest ona również obsługiwana przez API PyQgis.

Wynikowe warstwy rastrowe można wykorzystywać w dalszych operacjach analitycznych i nadawać im nazwy określone przez użytkownika. Jeśli nie podano nazwy wynikowego rastra, zostanie ona nadana na podstawie formuły użytej do jego wygenerowania.

![obraz34](images/entries/844b2b463a26d035fe25d43d7221a24a570ac615.gif)

Tę funkcję opracował [Francesco Bursi](https://github.com/Franc-Brs)
## Processing
### Feature: Annotation layer parameter type for processing
An annotation layer parameter type has been added to the QGIS Processing Framework, which includes a new algorithm for converting main annotation layer items to secondary annotation layers. This is useful for moving items created in the main layer to a secondary layer, so that the item placement can be adjusted within the layer stack.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Add a POST option to the FileDownloader processing algorithm
Add a choice between performing GET or POST requests when downloading a file using the FileDownloader processing tool.

If the POST parameter is specified, some DATA can be added in the query.

This is useful in many contexts, such as for sending longer requests to the Overpass API using POST to download OSM data.

![image35](images/entries/89bee20177cb03e453300ae291ae879649e963ab.webp)

Tę funkcję sfinansowała firma [3Liz](https://www.3liz.com)

This feature was developed by [Étienne Trimaille](https://github.com/Gustry)
### Feature: Add new \"Select within distance\" and \"Extract within distance\" algorithms
New algorithms have been provided which allow users to select or extract features from one layer which are within a certain distance of features from another reference layer.

The distance checking is heavily optimized, using spatial indices to restrict the number of features retrieved, and also automatically handling off the check to the database server for layers using the PostGIS provider.

Additionally, the distance parameter may be a data-defined. property

This feature was funded by QTIBIA Engineering

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Point cloud parameter for Processing
A new point cloud parameter has been added to the QGIS Processing. Framework. this allows for the filtering of point cloud layers in the map layer and multiple layers parameters. This opens the door for native point cloud algorithms and improves point cloud support for 3rd party providers.

This feature was developed by [Alexander Bruy](https://github.com/alexbruy)
### Feature: Remove the GPS importer plugin
The last of the GPS tools functionality has been ported to three new processing algorithms, namely:
- Konwertuj dane GPS
- Prześlij dane GPS do odbiornika
- Pobierz dane GPS z odbiornika

As a result, the GPS importer plugin has been made redundant and has been completely removed from QGIS.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Convert GPX feature type processing algorithm
The Convert GPX feature type tool has been ported from the GPS tools to a new processing algorithm, which uses the GPSBabel tool to convert GPX features from one type to another (e.g. converting all waypoint features to a route feature).

It is designed as a drop-in replacement for workflows which previously used this functionality from the GPS tools plugin, but with all the benefits and improvements that come automatically from being a part of of the QGIS Processing Framework.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Add incremental field with modulo option
This algorithm allows the user to add a column with an integer that will be incremented from START to the limit, with the possibility of grouping to resume at the value of START following the group.

An option called \"modulo counter\" is included which will reset the counter to the starting value if the modulo value is reached. Using a value of 0 for the modulo option will disable it.

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Feature: Duration parameter
A brand new duration parameter was added to the processing framework to facilitate the creation of temporal-related algorithms.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Feature: Spatiotemporal ST-DBSCAN clustering algorithm
QGIS 3.22 ships with a brand new spatiotemporal ST-DBSCAN clustering algorithm which clusters point features based on a 2D implementation of spatiotemporal density-based clustering of applications with noise (ST-DBSCAN) algorithm.

For more details, please see the following papers:
- Ester, M., H. P. Kriegel, J. Sander, and X. Xu, \"A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise\". In: Proceedings of the 2nd International Conference on Knowledge Discovery and Data Mining, Portland, OR, AAAI Press, pp. 226-231. 1996
- Birant, Derya, and Alp Kut. \"ST-DBSCAN: An algorithm for clustering spatial--temporal data.\" Data & Knowledge Engineering 60.1 (2007): 208-221.
- Peca, I., Fuchs, G., Vrotsou, K., Andrienko, N. V., & Andrienko, G. L. (2012). Scalable Cluster Analysis of Spatial Events. In EuroVA@ EuroVis.

![image36](images/entries/10136b7563df169c40e2c20a96fe75b6ed93e16f.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Feature: Move non-native processing providers into independent plugins
In line with the discussion in [QEP 226](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/226), the SAGA, GRASS, and OTB providers have been separated into independent plugins.

This should prevent issues with the loading of the Processing plugin in cases where any one of these providers is broken. It will also make it easier to convert them into third-party plugins in the future.

The SAGA and GRASS plugins are enabled by default, leaving the UX unchanged. The OTB provider can be enabled in the Plugin Manager if necessary, however, the enabling or disabling of any of these providers is now performed via the Plugin Manager as with any other plugin.

This is mostly an internal change, with the only visible change on the part of end-users being that the Plugin Manager is used to activate or deactivate the SAGA, GRASS, and OTB providers.

This feature was developed by [Alexander Bruy](https://github.com/alexbruy)
## Opcje projektu i programu
### Feature: Export all keyboard shortcuts to XML or PDF
Historically, when exporting keyboard shortcuts to an XML file, QGIS would only export user-defined shortcuts. In instances where no customized shortcuts were found, an empty file would be created.

A new option has been provided to export all available keyboard shortcuts to the resulting XML file, or to generate a PDF output with a list of all defined QGIS shortcuts.

![image37](images/entries/1822a5ace82d1e8030ed3d563c07f6b9b6fc3901.webp)

This feature was developed by [Alexander Bruy](https://github.com/alexbruy)
### Feature: Move GPS Tools GPSbabel device configuration widget to global settings
The GPS babel configuration settings has been moved from a settings page in the deprecated GPS Tools plugin, to a new page in the main settings dialog.

![image38](images/entries/d61c12a455d85b290431d5ff461de15db0afb446.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Set default path structure for new projects
QGIS Desktop historically supported the definition of whether a particular project used an absolute or relative structure from the project properties, however, the default setting for this functionality was always configured to use relative paths.

A new setting has been exposed which allows users to set the default path structure to use either absolute or relative for new projects under the program options. In much the same way the default project format may be configured to use qgz or qgs, this is made available as a global property specific to each user profile.

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Feature: Allow configuration of the max cache size from QGIS settings
In the `qgis_global_settings.ini` file, it\'s possible to set the max image cache size in bytes.

The cache is used for caching symbology and layout images, If high resolution images are used for printing layout, then this value should be increased accordingly.

Default value is 100mb.

This feature was funded by [3Liz](https://www.3liz.com/)

This feature was developed by [David Marteau](https://github.com/dmarteau)
## Przeglądarka
### Feature: Improved delete action for browser files
The delete action used from the QGIS browser has been improved in various ways, including:
- The action is more consistent and applied to all file type items
- Multiple file deletion is now supported by selecting multiple file items in the browser which includes a confirmation prompt
- Before deleting files, the current project is scanned to see if it is using any of the files. If so, a prompt is shown asking users if they want to cancel the deletion, or delete and remove layers, or delete and retain layers.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Connections API result widget
As a part of the ongoing efforts to port the table management functionalities from the DB Manager to the QGIS Browser, as detailed in [QEP 205](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/205), a new SQL dialog is available from the browser panel which provides the ability to execute queries and SQL statements for the following elements:
- DB connections
- Schema items
- Table items

The implementation also supports the following advanced functionalities:
- A multi-threaded implementation for both API token fetching and row fetching results in non-blocking GUI operations
- Fully interruptible API
- Support for progressive loading of features in the results view (fetchMore API)

![image39](images/entries/a4d260146fe4267a34d9db97495df2b244f5d7ff.gif)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Źródła danych
### Feature: Transactions in MSSQL provider
Addition of transaction support to the MSSQL data provider.

There are no GUI-related changes, as users can enable transactional editing as with other providers. This is done by going to the Project Properties and checking \"Automatically create transaction groups where possible\" in the Data Sources tab.

By default, a running transaction in MSSQL will block other clients from accessing the same data. For example, if one client starts a transaction and adds or modifies a feature in a table, other clients will get blocked when trying to read any data from the table until the transaction is completed.

There is database-level configuration option, `READ_COMMITTED_SNAPSHOT`, which is `OFF` by default.

Activating this will change the behavior to function in a similar fashion as other RDBMS systems such as PostgreSQL, in that transactions do not cause blocking and enables the database to support multiple versions of data. This is a database-level property configured by the administrator and can not be automatically set by QGIS when connecting to the database, however it may be activated using the following query:
``` sql
ALTER DATABASE my_db SET READ_COMMITTED_SNAPSHOT ON
```
In most instances where transactions are desired, activating this option is likely recommended to prevent freezing in QGIS or other clients.

This feature was funded by [ms.GIS](http://www.msgis.com)

Ta funkcja została opracowana przez [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Feature: Show system and internal tables in sublayer selection
A check box has been added to the sublayer selection dialog to control whether system and internal tables should be shown. This will be turned off by default, but will be useful in instances where users have a particular need to load a system table into QGIS for viewing or manipulation purposes.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Automatically read and convert metadata from ESRI Personal Geodatabases
Previously this was supported for File Geodatabases and shp.xml metadata, but it is now also supported for ESRI personal geodatabases (.mdb files)

Requires GDAL 3.4+

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: Create a generic data item provider for all file based datasources
This provider uses the QgsProviderRegistry::querySublayers API to automatically create appropriate browser data items for all file based sources, regardless of the underlying provider whether it may be mdal, gdal, ogr, pdal, or ept.

This allows the merging of sources which can be handled by multiple different providers into single container items in the browser, which may be expanded to display all related or nested elements. It is common for many file types, such as GeoPDF or KML/KMZ files to may contain raster and vector layers, or .nc files which may be accessed as a mesh or raster depending on the data provider.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Feature: Enable multiple MetadataUrls
QGIS Server historically only supported the provision of a single metadata URL, but will now allow multiple metadata endpoints to be specified in the service definition.

![image40](images/entries/8e644bb4823b8da291e1e2b2dd1ca472d3d57246.webp)

This feature was funded by [Ifremer](https://wwz.ifremer.fr/)

This feature was developed by [Étienne Trimaille](https://github.com/Gustry)
### Feature: Add version to QGIS Server CLI tools
It\'s quite a common practice to have arguments like `-v` and `--version` for tools accessed via command line interfaces (CLIs), so new `--version` and it\'s alias `-v` have been added to identify QGIS version information for the following tools:
- qgis_process
- qgis_mapserv.fcgi
- qgis_mapserver

This feature was funded by [3Liz](https://www.3liz.com/)

This feature was developed by [Étienne Trimaille](https://github.com/Gustry)
## Programowalność
### Feature: Expose scriptable vector tile encoder
An additional `writeSingleTile` method in `QgsVectorTileWriter` has been exposed to enable the encoding of a single vector tile to a memory buffer. This may support workflows for PyQgis and QGIS Server which include support for vector tiles.

This feature was developed by [David Marteau](https://github.com/dmarteau)
### Feature: Encode and write vector tiles in different CRS than EPSG:3857
The QGIS API has been extended to support encoding and writing vector tiles in a different CRS than EPSG:3857.

Note that according to the Mapbox Vector Tile specification, a Vector Tile represents data based on a square extent within a projection. A Vector Tile should contain information about its bounds and projection. The file format assumes that the decoder knows the bounds and projection of a Vector Tile before decoding it.

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [rldhont](https://github.com/rldhont)
### Feature: DistanceWithin filter for QgsFeatureRequest
An option has been added to QgsFeatureRequest to request features within a certain distance of a reference geometry

This is made possible by the new enum Qgis::SpatialFilterType which has been added to reflect whether a request uses no spatial filter, a BoundingBox filter (via setFilterRect), or the new DistanceWithin filter.

For example, the following request will retrieve all features within 50 map units of the provided linestring:
``` python
QgsFeatureRequest().setDistanceWithin(QgsGeometry.fromWkt('LineString(0 0, 10 0, 12 1)'), 50)
```
Distance within filters are treated like bounding box filters, in that they are independent of any attribute/id filters (such as feature ids or expressions).

Provider feature iterators can potentially delegate the distance within search to the backend. So, for example, the PostgreSQL data provider could use an `ST_DWithin` query for optimal index use.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: API for preset combobox values
An API has been added to allow a string parameter to show as a combobox with preset choices in processing GUI tools.

In some circumstances, it is desirable to restrict the values available when a user is asked to enter a string parameter that should match a list of predetermined \"valid\" values, yet these values will vary installation by installation.

For example, a \"printer name\" parameter, where it may be desired that users may pick a name value from a list of printers installed on the system, but since the printer names will vary between installations, an enum parameter is not a suitable choice.

This is now supported by setting the \"value_hints\" option in the widget wrapper metadata, as demonstrated below.

Whilst this provides a mechanism for guiding users to select from valid string values when running a Processing algorithm through the GUI, it does not place any limits on the string values accepted via PyQGIS codes or when running the algorithm via other means that do not use the GUI. Algorithms should gracefully handle other values accordingly.
``` python
param = QgsProcessingParameterString( 'PRINTER_NAME', 'Printer name')
# show only printers which are available on the current system as options
# for the string input.
param.setMetadata( {'widget_wrapper': { 'value_hints': ['Inkjet printer', 'Laser printer'] } })
```
Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Feature: QgsExifTools class support for fetching tag values
The QgsExifTools class can now retrieve individual exif tags from images using the readTag function.

E.g.: `QgsExifTools.readTag('/my/photo/0997.JPG'), 'Exif.Image.DateTime')`

Known exif tags representing time values are automatically converted to Q{Date,Time,DateTime} objects. This makes working with those tags much easier and integrates well with other parts of the QGIS API.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Ważniejsze poprawki
### Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| WFS / GML parse issue, but QGIS loads GML as file fine? | [#45017](https://github.com/qgis/QGIS/issues/45017) | Not a bug |  |  |
| POST request to modify timestamp does not respect defined format | [#44990](https://github.com/qgis/QGIS/issues/44990) | Wontfix / not a bug |  |  |
| Warning message \'Cannot create temporary SpatiaLite cache\' when adding many WFS-layers | [#44971](https://github.com/qgis/QGIS/issues/44971) | Duplikat |  |  |
| QGIS creates invalid filter for WFS GetFeature request | [#43957](https://github.com/qgis/QGIS/issues/43957) | [PR #45043](https://github.com/qgis/QGIS/pull/45043) | [PR #45053](https://github.com/qgis/QGIS/pull/45053) |  |
| WFS Layer is not rendered when requested CRS is not matching project CRS and \"Only request features overlapping the view extent\" option is set | [#44054](https://github.com/qgis/QGIS/issues/44054) | [PR #45044](https://github.com/qgis/QGIS/pull/45044) | [PR #45047](https://github.com/qgis/QGIS/pull/45047) |  |
| Adding a WFS layer with filter for non-existent attribute leads to broken layer | [#43950](https://github.com/qgis/QGIS/issues/43950) | [PR #45045](https://github.com/qgis/QGIS/pull/45045) | [PR #45052](https://github.com/qgis/QGIS/pull/45052) |  |
| New Shapefile layer silently overwrite existing files | [#44299](https://github.com/qgis/QGIS/issues/44299) | [PR #45207](https://github.com/qgis/QGIS/pull/45207) | [PR #45240](https://github.com/qgis/QGIS/pull/45240) |  |
| QGIS on linux crashes when opening many geopackages at once | [#43620](https://github.com/qgis/QGIS/issues/43620) | [PR #45211](https://github.com/qgis/QGIS/pull/45211) | Nie |  |
| Crash in QgsPointCloudLayerRenderer when closing while rendering still active | [#44144](https://github.com/qgis/QGIS/issues/44144) | [PR #45227](https://github.com/qgis/QGIS/pull/45227) | [PR #45241](https://github.com/qgis/QGIS/pull/45241) |  |
| Geoprocessing tools cause libgeos to throw SIGBUS | [#45226](https://github.com/qgis/QGIS/issues/45226) | [geos PR 481](https://github.com/libgeos/geos/pull/481) | N/A |  |
| QGIS crash after loading WMS layer via script and zooming in and out | [#44095](https://github.com/qgis/QGIS/issues/44095) | [PR #45254](https://github.com/qgis/QGIS/pull/45254) | Nie | Mostly a usage issue |
| Integer unexpectedly large in GeoPackage | [#45178](https://github.com/qgis/QGIS/issues/45178) | Not a bug |  |  |
| Attributes - Update All button - Creates Corrupted Fields - GeoJSON file | [#45139](https://github.com/qgis/QGIS/issues/45139) | [GDAL PR 4552](https://github.com/OSGeo/gdal/pull/4552) | N/A |  |
| WFS connection manager: GetCapabilities document\'s URLs not being used consistently | [#45242](https://github.com/qgis/QGIS/issues/45242) | [PR #45267](https://github.com/qgis/QGIS/pull/45267) | [PR #45273](https://github.com/qgis/QGIS/pull/45273) |  |
| QGIS crashes if network connexion is lost and a raster layer is loaded | [#45293](https://github.com/qgis/QGIS/issues/45293) | [GDAL PR 4560](https://github.com/OSGeo/gdal/pull/4560) | N/A |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Even Rouault](https://www.spatialys.com/)
### Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| Data Source Manager - ArcGIS REST Server - dialog/window closes when adding a layer | [#45050](https://github.com/qgis/QGIS/issues/45050) | [PR #45059](https://github.com/qgis/QGIS/pull/45059) | n/a |  |
| \"Display no data value as\" option is not available in raster layer properties | [#44949](https://github.com/qgis/QGIS/issues/44949) | [PR #45063](https://github.com/qgis/QGIS/pull/45063) | Not critical |  |
| Raster layer not rendering after data-source change when combined with certain layout element | [#44929](https://github.com/qgis/QGIS/issues/44929) | [PR #45074](https://github.com/qgis/QGIS/pull/45074) | [PR #45083](https://github.com/qgis/QGIS/pull/45083) |  |
| Update selected feature ids before emitting featuresDeleted | [#44921](https://github.com/qgis/QGIS/issues/44921) | [PR #45078](https://github.com/qgis/QGIS/pull/45078) | Not critical |  |
| sample() and identify() from QgsRasterDataProvider don\'t always provide the same value | [#44902](https://github.com/qgis/QGIS/issues/44902) | [PR #45086](https://github.com/qgis/QGIS/pull/45086) | [PR #45145](https://github.com/qgis/QGIS/pull/45145) |  |
| Copying objects containing multiline strings into another project does not work properly | [#44989](https://github.com/qgis/QGIS/issues/44989) | [PR #45129](https://github.com/qgis/QGIS/pull/45129) | Not critical |  |
| projecting label coordinates for multiPoint geometry crashes QGIS | [#45148](https://github.com/qgis/QGIS/issues/45148) | [PR #45150](https://github.com/qgis/QGIS/pull/45150) | Nie |  |
| Copy/paste style category \"Form\" is missing some settings | [#45146](https://github.com/qgis/QGIS/issues/45146) | Maybe won\'t fix, checking with m-kuhn and 3nids |  |  |
| Adding a new point onto a memory multipoint layer kills QGIS | [#45152](https://github.com/qgis/QGIS/issues/45152) | [PR #45157](https://github.com/qgis/QGIS/pull/45157) |  |  |
| Attributes - Update All button - Creates Corrupted Fields - GeoJSON file | [#45139](https://github.com/qgis/QGIS/issues/45139) | [PR #45174](https://github.com/qgis/QGIS/pull/45174) | Nie |  |
| WMS parent layer added via QGIS Browser doesn\'t use default style | [#45192](https://github.com/qgis/QGIS/issues/45192) | [PR #45209](https://github.com/qgis/QGIS/pull/45209) | Nie |  |
| \"Display nodata as\" color widget is not automatically updated in layer styling panel | [#45132](https://github.com/qgis/QGIS/issues/45132) | [PR #45264](https://github.com/qgis/QGIS/pull/45264) | n/a |  |
| PostGIS error while changing attributes (field value and geometry): prepared statement \"updatefeature\" already exists | [#45100](https://github.com/qgis/QGIS/issues/45100) | [PR #45266](https://github.com/qgis/QGIS/pull/45266) | queued |  |
| Attribute Table in Layout Manager Font Style Override Doesn\'t Show Fields | [#45098](https://github.com/qgis/QGIS/issues/45098) | [PR #45269](https://github.com/qgis/QGIS/pull/45269) | queued |  |
| WFS Layer from QGIS Server is not rendered because of an issue with coordinate axis order | [#45216](https://github.com/qgis/QGIS/issues/45216) | [PR #45270](https://github.com/qgis/QGIS/pull/45270) | Not critical |  |
| Not rendering with identity transform raster created with rasterio | [#45324](https://github.com/qgis/QGIS/issues/45324) | Checked out, probably not a bug |  |  |
| SQL query from DB Manager is executed twice | [#45318](https://github.com/qgis/QGIS/issues/45318) | [PR #45351](https://github.com/qgis/QGIS/pull/45351) | queued |  |
| can\'t use layers where name starts with number in virtual layer | [#45347](https://github.com/qgis/QGIS/issues/45347) | [PR #45354](https://github.com/qgis/QGIS/pull/45354) | queued |  |
| Show Feature Count counts null in zero category | [#45280](https://github.com/qgis/QGIS/issues/45280) | [PR #45361](https://github.com/qgis/QGIS/pull/45361) | queued |  |
| Copying table by Drag&Drop in Browser (2) doesn\'t copy the table structure correctly | [#45286](https://github.com/qgis/QGIS/issues/45286) | [PR #45375](https://github.com/qgis/QGIS/pull/45375) | Nie |  |
| Wrong histogram plot if raster data type is byte | [#45379](https://github.com/qgis/QGIS/issues/45379) | [PR #45400](https://github.com/qgis/QGIS/pull/45400) | queued |  |
| Inconsistency regarding pattern handling for QgsServerOgcApiHandler | [#45439](https://github.com/qgis/QGIS/issues/45439) | [PR #45450](https://github.com/qgis/QGIS/pull/45450) | queued |  |
| QGIS Server - żądanie WMS GetPrint z parametrem ATLAS_PK kończy się niepowodzeniem | [#30817](https://github.com/qgis/QGIS/issues/30817) | [PR #45521](https://github.com/qgis/QGIS/pull/45521) | queued |  |
| projectsInDatabase key is not stored to xml for PostGIS connections | [#45508](https://github.com/qgis/QGIS/issues/45508) | [PR #45523](https://github.com/qgis/QGIS/pull/45523) | queued |  |
| Changing values in Form mode of attribute table doesn\'t set active the Save button | [#45527](https://github.com/qgis/QGIS/issues/45527) | [PR #45532](https://github.com/qgis/QGIS/pull/45532) | queued |  |
| Create spatialite trigger with DBManager do not work | [#45420](https://github.com/qgis/QGIS/issues/45420) | [PR #45553](https://github.com/qgis/QGIS/pull/45553) | Nie |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Alessandro Pasotti](https://www.qcooperative.net/)
### Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| QGIS 3.20 on Mac crashes when certain Qt signals are emitted | [#44182](https://github.com/qgis/QGIS/issues/44182) | [QGIS-Mac-Packager Commit bf925f311](https://github.com/qgis/QGIS-Mac-Packager/commit/bf925f3118a5d51080dfed46dddcb7cba3bbbc00) | n/a |  |
| Unable to view LAS files written in WGS84 (EPSG:4326) coordinates | [#44755](https://github.com/qgis/QGIS/issues/44755) | duplicate of [#41765](https://github.com/qgis/QGIS/issues/41765) |  |  |
| macOS: Symbol not found: \_\_cg_jpeg_resync_to_restart when reprojecting raster layer with GDAL warp on macOS | [#40164](https://github.com/qgis/QGIS/issues/40164) | nie | nie | Not an issue with the nightly (qgis-deps-0.9) anymore |
| Menedżer źródeł danych nieprawidłowo identyfikuje zasięg rastra PostGIS w systemie macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | [PR #45322](https://github.com/qgis/QGIS/pull/45322) | queued |  |
| icons not visible in the Layer Notes | [#44425](https://github.com/qgis/QGIS/issues/44425) | [PR #45332](https://github.com/qgis/QGIS/pull/45332) | n/a |  |
| unable to open any ascii FLO-2D files in Mesh Layer | nie zgłoszono | [PR #45349](https://github.com/qgis/QGIS/pull/45349) | n/a |  |
| encoding issue when using GRASS processing tool on macOS | [#41870](https://github.com/qgis/QGIS/issues/41870) | [PR #45399](https://github.com/qgis/QGIS/pull/45399) | Not critical - workaround exists |  |
| Matplotlib QT backend imports not working on MacOS | [#45398](https://github.com/qgis/QGIS/issues/45398) | analiza problemu |  |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Bug fixes by Sandro Santilli
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| Make QgsGeos::prepareGeometry and QgsGeos::cacheGeos idempotent | nie zgłoszono | [PR #45147](https://github.com/qgis/QGIS/pull/45147) |  |  |
| Add a distanceWithin method to the QgsGeometryEngine virtual class | nie zgłoszono | [PR #45057](https://github.com/qgis/QGIS/pull/45057) |  |  |
| Allow calling testdata_pg.sh from any directory | nie zgłoszono | [PR #45378](https://github.com/qgis/QGIS/pull/45378) |  |  |
| Make TestPyQgsPostgresProvider.testGeneratedColumns idempotent | nie zgłoszono | [PR #45415](https://github.com/qgis/QGIS/pull/45415) |  |  |
| Improve PostgreSQL test DB setup documentation and script | nie zgłoszono | [PR #45413](https://github.com/qgis/QGIS/pull/45413) |  |  |
| Add GEOS DistanceWithin API | [GEOS Ticket #1124](https://trac.osgeo.org/geos/ticket/1124) | [GEOS commit #ba10ba4508a](https://trac.osgeo.org/geos/changeset/ba10ba4508af887a1a78bbc632ab45d89ce3242c/git) | [GEOS Issue #472](https://github.com/libgeos/geos/issues/472) |  |
| Make Postgres provider test idempotent | [#45417](https://github.com/qgis/QGIS/issues/45417) | [PR #45418](https://github.com/qgis/QGIS/pull/45418) |  |  |
| Use GEOSDistanceWithin when available | nie zgłoszono | [PR #45340](https://github.com/qgis/QGIS/pull/45340) |  |  |
| Reduce GEOS conversions and preparations of geometries | nie zgłoszono | [PR #45195](https://github.com/qgis/QGIS/pull/45195) |  |  |
| More heuristics to determine whether to iterate over target source | nie zgłoszono | [PR #45339](https://github.com/qgis/QGIS/pull/45339) |  |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Sandro Santilli](https://strk.kbt.io/)
### Bug fixes by Loïc Bartoletti
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| More const in geometry | Not reported / performance | [PR #45217](https://github.com/qgis/QGIS/pull/45217) |  |  |
| QgsFeature::setId improve documentation with a warning | [#44898](https://github.com/qgis/QGIS/issues/44898) | [PR #45189](https://github.com/qgis/QGIS/pull/45189) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Geometry Checker: Enlarge FeatureID | [#44250](https://github.com/qgis/QGIS/issues/44250) | [PR #45191](https://github.com/qgis/QGIS/pull/45191) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| VertexTool. Fixes move vertex on Z layer if CRS are differents (with Vincent Cloarec) | Not reported | [PR #45020](https://github.com/qgis/QGIS/pull/45020) | Not backported. Introduce new methods. |  |
| Fix Z/M dimension URI via DB Manager. | [#34894](https://github.com/qgis/QGIS/issues/34894) | [PR #45223](https://github.com/qgis/QGIS/pull/45223) | [PR #45304](https://github.com/qgis/QGIS/pull/45304) |  |
| \[FIX\] GeometryValidator init curve support | Not reported | [PR #45272](https://github.com/qgis/QGIS/pull/45272) |  |  |
| Compile fails, \'None\' is not a member of \'QgsField::ConfigurationFlags\' | [#44681](https://github.com/qgis/QGIS/issues/44681) | Wontfix / not a bug |  |  |
| Union fails when using a point and a polygon layer | [#44801](https://github.com/qgis/QGIS/issues/44801) | Difference between GEOS 3.8 and 3.9 |  |  |
| Rings order in MultiPolygon WKT string may leave overlapping parts when deleting holes (native:deleteholes) | [#44424](https://github.com/qgis/QGIS/issues/44424) | Wontfix for now. We can use Geos to fix the issue, but will remove Z/M and segmentize arc. |  |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Loïc Bartoletti](https://www.oslandia.com/)
### Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| Regression: trying to run the multipart to singleparts algorithm throws a python error | [#45331](https://github.com/qgis/QGIS/issues/45331) | [PR #45348](https://github.com/qgis/QGIS/pull/45348) |  |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Denis Rouzaud](https://www.opengis.ch/)
### Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| Styles in database not working for postgres provider and non-geometric layers | [#44749](https://github.com/qgis/QGIS/issues/44749) | [PR #45075](https://github.com/qgis/QGIS/pull/45075) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| \"Layer notes\" icon is not displayed when copy-pasting a style | [#44692](https://github.com/qgis/QGIS/issues/44692) | [PR #45302](https://github.com/qgis/QGIS/pull/45302) | no need |  |
| Ambiguous JSON errors | [#42832](https://github.com/qgis/QGIS/issues/42832) | Failed to reproduce |  |  |
| Attribute table: missing features when copying/pasting from scratch layer | [#42798](https://github.com/qgis/QGIS/issues/42798) | Can't reproduce (Closed) |  |  |
| Form view shows wrong image attachments when scrolling through features | [#42705](https://github.com/qgis/QGIS/issues/42705) | Już naprawiono |  |  |
| Build Virtual Raster tool creates an additional layer when selecting and reordering layers | [#44270](https://github.com/qgis/QGIS/issues/44270) | [PR #45092](https://github.com/qgis/QGIS/pull/45092) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Attachment widget options are reset when you reopen the field widget properties | [#45089](https://github.com/qgis/QGIS/issues/45089) | Duplikat |  |  |
| Cleared feature attributes not acting like they have been cleared, and preventing saving of layer | [#39146](https://github.com/qgis/QGIS/issues/39146) | [PR #45176](https://github.com/qgis/QGIS/pull/45176) | [PR #45292](https://github.com/qgis/QGIS/pull/45292) |  |
| \[Postgres\] default value displayed instead of NULL | [#45198](https://github.com/qgis/QGIS/issues/45198) | [PR #45199](https://github.com/qgis/QGIS/pull/45199) | [PR #45291](https://github.com/qgis/QGIS/pull/45291) |  |
| a feature copy/paste sets a NULL field to its \"default value\" in a geopackage | [#44544](https://github.com/qgis/QGIS/issues/44544) | Question: Do we evaluate default value on NULL field when copy-pasting feature ? |  |  |
| QGIS expression builder can not resolve PostgreSQL text arrays correctly | [#45290](https://github.com/qgis/QGIS/issues/45290) | [PR #45321](https://github.com/qgis/QGIS/pull/45321) |  |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Julien Cabieces](https://www.oslandia.com/)
### Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Remark |
| --- | --- | --- | --- | --- |
| Don\'t reset mesh layer styling when changing data source for layer | [#45391](https://github.com/qgis/QGIS/issues/45391) | [PR #45392](https://github.com/qgis/QGIS/pull/45392) | N/A |  |
| Fix crash when rendering clipped features and clipped shape results | [#45190](https://github.com/qgis/QGIS/issues/45190) | [Commit 6a4cdb36](https://github.com/qgis/QGIS/commit/6a4cdb36c91085c5bb1544fb02da1f83467a29d7) | [PR #45422](https://github.com/qgis/QGIS/pull/45422) |  |
| Fix crash when using map label tools with projects containing vector tile layers | [#44486](https://github.com/qgis/QGIS/issues/44486) | [PR #45311](https://github.com/qgis/QGIS/pull/45311) | [PR #45390](https://github.com/qgis/QGIS/pull/45390) |  |
| Fix symbol sizes in Meters at Scale cannot be negative | [#45298](https://github.com/qgis/QGIS/issues/45298) | [Commit 360351a](https://github.com/qgis/QGIS/commit/360351a02704c370545fb8f92c0bdafbdfa35b2e) | Not suitable for backport |  |
| Fix overwriting default style of geopackage layers | [#42811](https://github.com/qgis/QGIS/issues/42811) | [Commit eef6939b96](https://github.com/qgis/QGIS/commit/eef6939b96407b3d050988be4a0eeb692ffc5b68) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Fix hang when rendering lines with dash patterns with all 0 values | [#41994](https://github.com/qgis/QGIS/issues/41994) | [Commit f4e2e900](https://github.com/qgis/QGIS/commit/f4e2e900eed16633ef0198f7b9a9152f395e173a) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Update default toolbar locations | nie zgłoszono | [Commit 77be95feac](https://github.com/qgis/QGIS/commit/77be95feac7391e58f6bd487f30e09ed8ed63651) | N/A |  |
| Don\'t overwrite existing data defined property expressions when an interactive map tool is used to move/rotate/edit labels | [PR #45279](https://github.com/qgis/QGIS/pull/45279) | [Commit b30c17f0](https://github.com/qgis/QGIS/commit/b30c17f07d00850597d8bb1b2cfb1f454498b391) | N/A |  |
| Fix crash on exit with CAD dock open | nie zgłoszono | [Commit 1fb21f69f](https://github.com/qgis/QGIS/commit/1fb21f69fede05cabb8f1d27a8ad24564ae16f3d) | N/A |  |
| Fix rule based symbology doesn\'t work for columns with \'-\' in name | [#44379](https://github.com/qgis/QGIS/issues/44379) | [Commit 51fa9840](https://github.com/qgis/QGIS/commit/51fa9840248135a7fe7ee181b7d645f3c591c9cc) | [Commit 797367dde](https://github.com/qgis/QGIS/commit/797367dde65d6ab06f39f5c4636c2127c67aa9d1) |  |
| Avoid hangs when drawing symbol icons using inappropriate sizes in map units | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45233](https://github.com/qgis/QGIS/pull/45233) | Not suitable for backport |  |
| Fix inappropriate display of z/m values in cad dock when non-z/m layer is selected | nie zgłoszono | [Commit 55a76d1d](https://github.com/qgis/QGIS/commit/55a76d1d867c32f52ae4bd38ed671d44aa3ae92e) | N/A |  |
| Implement more responsive cancelation of map render for maps using complex effects | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45212](https://github.com/qgis/QGIS/pull/45212) | Not suitable for backport |  |
| Allow CAD dock to be used for geographic CRS, but only allow the x/y/z/m constraints to be set | nie zgłoszono | [PR #45185](https://github.com/qgis/QGIS/pull/45185) | Not suitable for backport |  |
| Fix crash when opening symbology properties of a layer set to embedded renderer which is not compatible with embedded renderers | [#45159](https://github.com/qgis/QGIS/issues/45159) | [PR #45193](https://github.com/qgis/QGIS/pull/45193) | N/A |  |
| Fix QgsMapToolCapture coordinates when associated with a non-vector layer where the layer CRS != canvas CRS | nie zgłoszono | [PR #45183](https://github.com/qgis/QGIS/pull/45183) | N/A |  |
| Fix geometry generator rendering outside of vector layers | [#39159](https://github.com/qgis/QGIS/issues/39159) | [PR #45165](https://github.com/qgis/QGIS/pull/45165) | Not suitable for backport |  |
| Fix color customisation is lost when configuring renderers using geometry generators | [#38377](https://github.com/qgis/QGIS/issues/38377) | [PR #45166](https://github.com/qgis/QGIS/pull/45166) | Not suitable for backport |  |
| Fix rendering of interpolated line symbol layer outside of vector layers | [#45028](https://github.com/qgis/QGIS/issues/45028) | [PR #45164](https://github.com/qgis/QGIS/pull/45164) | N/A |  |
| Fix QgsGeometry.fromPolygonXY docs | [#45099](https://github.com/qgis/QGIS/issues/45099) | [Commit 3d599fe4](https://github.com/qgis/QGIS/commit/3d599fe4b5574e7c916133171e097163cae51e32) | N/A |  |
| Fix digitizing features using CAD dock when layer CRS != canvas CRS | nie zgłoszono | [PR #45108](https://github.com/qgis/QGIS/pull/45108) | N/A |  |
| Fix offset background when drawing rotated text | [#44907](https://github.com/qgis/QGIS/issues/44907) | [PR #45425](https://github.com/qgis/QGIS/pull/45425) | pending |  |
| Correctly escape complex source strings in processing history log | [#45403](https://github.com/qgis/QGIS/issues/45403) | [PR #45426](https://github.com/qgis/QGIS/pull/45426) | pending |  |
| Fix handling of ADF files in browser | nie zgłoszono | [PR #45393](https://github.com/qgis/QGIS/pull/45393) | Not suitable for backport |  |

These bug fixes were funded by [QGIS.ORG (through donations and sustaining memberships)](https://www.qgis.org/)

Bugs fixed by [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
