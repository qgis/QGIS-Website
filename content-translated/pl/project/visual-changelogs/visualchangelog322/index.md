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
### Funkcja: Typ parametru warstwy adnotacji w przetwarzaniu
Do środowiska przetwarzania QGIS dodano typ parametru warstwy adnotacji oraz nowy algorytm do przekształcania elementów głównej warstwy adnotacji w dodatkowe warstwy adnotacji. Przydaje się to do przenoszenia elementów utworzonych w warstwie głównej do warstwy dodatkowej, co pozwala dostosować ich położenie w stosie warstw.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie opcji POST do algorytmu przetwarzania FileDownloader
Dodano możliwość wyboru między żądaniami GET a POST podczas pobierania pliku za pomocą narzędzia przetwarzania FileDownloader.

Jeśli określono parametr POST, do zapytania można dodać dane DATA.

Przydaje się to w wielu sytuacjach, na przykład do wysyłania dłuższych żądań do API Overpass metodą POST w celu pobrania danych OSM.

![obraz35](images/entries/89bee20177cb03e453300ae291ae879649e963ab.webp)

Tę funkcję sfinansowała firma [3Liz](https://www.3liz.com)

Tę funkcję opracował [Étienne Trimaille](https://github.com/Gustry)
### Funkcja: Dodanie nowych algorytmów \"Zaznacz w zasięgu odległości\" i \"Wyodrębnij w zasięgu odległości\"
Udostępniono nowe algorytmy, które umożliwiają użytkownikom zaznaczanie lub wyodrębnianie obiektów z jednej warstwy, znajdujących się w określonej odległości od obiektów z innej warstwy odniesienia.

Sprawdzanie odległości jest znacznie zoptymalizowane: wykorzystuje indeksy przestrzenne do ograniczenia liczby pobieranych obiektów, a w przypadku warstw korzystających z dostawcy danych PostGIS automatycznie przekazuje sprawdzanie serwerowi bazy danych.

Ponadto parametr odległości może być właściwością opartą na danych.

Tę funkcję sfinansowała firma QTIBIA Engineering

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Parametr chmury punktów w narzędziach przetwarzania
Do środowiska przetwarzania QGIS dodano nowy parametr chmury punktów. Umożliwia on filtrowanie warstw chmur punktów w parametrach warstwy mapy i wielu warstw. Otwiera to drogę do natywnych algorytmów przetwarzania chmur punktów i poprawia obsługę chmur punktów u zewnętrznych dostawców algorytmów.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Usunięcie wtyczki importera GPS
Pozostałe funkcje narzędzi GPS przeniesiono do trzech nowych algorytmów przetwarzania, a mianowicie:
- Konwertuj dane GPS
- Prześlij dane GPS do odbiornika
- Pobierz dane GPS z odbiornika

W rezultacie wtyczka importera GPS stała się zbędna i została całkowicie usunięta z QGIS.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Algorytm przetwarzania „Konwertuj typ obiektów GPX”
Narzędzie „Konwertuj typ obiektów GPX” przeniesiono z narzędzi GPS do nowego algorytmu przetwarzania, który wykorzystuje narzędzie GPSBabel do konwersji obiektów GPX z jednego typu na inny (np. do konwersji wszystkich punktów nawigacyjnych na obiekt trasy).

Zaprojektowano go jako bezpośredni zamiennik w schematach pracy, które wcześniej korzystały z tej funkcji we wtyczce narzędzi GPS, ale ze wszystkimi korzyściami i usprawnieniami wynikającymi automatycznie z przynależności do środowiska przetwarzania QGIS.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodawanie pola z wartościami przyrostowymi z opcją modulo
Ten algorytm pozwala użytkownikowi dodać kolumnę z liczbą całkowitą, która będzie zwiększana od START do wartości granicznej, z możliwością grupowania, aby w kolejnej grupie ponownie zaczynać od wartości START.

Dodano opcję \"licznik modulo\", która przywraca początkową wartość licznika po osiągnięciu wartości modulo. Ustawienie wartości 0 dla opcji modulo wyłącza ją.

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Funkcja: Parametr czasu trwania
Do środowiska przetwarzania dodano zupełnie nowy parametr czasu trwania, aby ułatwić tworzenie algorytmów związanych z czasem.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Algorytm grupowania czasoprzestrzennego ST-DBSCAN
QGIS 3.22 zawiera zupełnie nowy algorytm grupowania czasoprzestrzennego ST-DBSCAN, który grupuje obiekty punktowe na podstawie implementacji 2D algorytmu czasoprzestrzennego grupowania gęstościowego zastosowań z szumem (ST-DBSCAN).

Więcej szczegółów można znaleźć w następujących publikacjach:
- Ester, M., H. P. Kriegel, J. Sander i X. Xu, \"Algorytm oparty na gęstości do wykrywania skupień w dużych przestrzennych bazach danych z szumem\". W: Proceedings of the 2nd International Conference on Knowledge Discovery and Data Mining, Portland, OR, AAAI Press, s. 226-231. 1996
- Birant, Derya i Alp Kut. \"ST-DBSCAN: Algorytm grupowania danych przestrzenno--czasowych.\" Data & Knowledge Engineering 60.1 (2007): 208-221.
- Peca, I., Fuchs, G., Vrotsou, K., Andrienko, N. V. i Andrienko, G. L. (2012). Skalowalna analiza skupień zdarzeń przestrzennych. W EuroVA@ EuroVis.

![obraz36](images/entries/10136b7563df169c40e2c20a96fe75b6ed93e16f.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Przeniesienie nienatywnych dostawców algorytmów przetwarzania do niezależnych wtyczek
Zgodnie z dyskusją w [QEP 226](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/226) dostawcy SAGA, GRASS i OTB zostali wydzieleni do niezależnych wtyczek.

Powinno to zapobiec problemom z wczytywaniem wtyczki Przetwarzanie w przypadku nieprawidłowego działania któregokolwiek z tych dostawców. Ułatwi to również przekształcenie ich w przyszłości we wtyczki zewnętrzne.

Wtyczki SAGA i GRASS są domyślnie włączone, więc sposób korzystania z programu pozostaje bez zmian. Dostawcę OTB można w razie potrzeby włączyć w Menedżerze wtyczek, jednak włączanie i wyłączanie każdego z tych dostawców odbywa się teraz przez Menedżer wtyczek, tak jak w przypadku każdej innej wtyczki.

Jest to głównie zmiana wewnętrzna, a jedyną zmianą widoczną dla użytkowników końcowych jest korzystanie z Menedżera wtyczek do aktywowania i dezaktywowania dostawców SAGA, GRASS i OTB.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
## Opcje projektu i programu
### Funkcja: Eksport wszystkich skrótów klawiszowych do XML lub PDF
Dotychczas podczas eksportowania skrótów klawiszowych do pliku XML QGIS eksportował tylko skróty zdefiniowane przez użytkownika. Jeśli nie znaleziono żadnych niestandardowych skrótów, tworzony był pusty plik.

Dodano nową opcję umożliwiającą eksport wszystkich dostępnych skrótów klawiszowych do wynikowego pliku XML lub wygenerowanie pliku PDF z listą wszystkich zdefiniowanych skrótów QGIS.

![obraz37](images/entries/1822a5ace82d1e8030ed3d563c07f6b9b6fc3901.webp)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Przeniesienie widżetu konfiguracji odbiorników GPSbabel z Narzędzi GPS do ustawień globalnych
Ustawienia konfiguracji GPS babel przeniesiono ze strony ustawień w niezalecanej już wtyczce Narzędzia GPS na nową stronę w głównym oknie dialogowym ustawień.

![obraz38](images/entries/d61c12a455d85b290431d5ff461de15db0afb446.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ustawianie domyślnej struktury ścieżek dla nowych projektów
QGIS Desktop już wcześniej umożliwiał określenie we właściwościach projektu, czy dany projekt korzysta ze ścieżek bezwzględnych, czy względnych, jednak domyślnym ustawieniem tej funkcji było zawsze używanie ścieżek względnych.

W ustawieniach programu udostępniono nowe ustawienie, które pozwala użytkownikom wybrać, czy w nowych projektach mają być domyślnie używane ścieżki bezwzględne czy względne. Podobnie jak domyślny format projektu można ustawić na qgz lub qgs, tak i to ustawienie jest dostępne jako właściwość globalna odrębna dla każdego profilu użytkownika.

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Konfiguracja maksymalnego rozmiaru pamięci podręcznej w ustawieniach QGIS
W pliku `qgis_global_settings.ini` można ustawić maksymalny rozmiar pamięci podręcznej obrazów w bajtach.

Pamięć podręczna służy do przechowywania obrazów symbolizacji i układów. Jeśli do drukowania układu używane są obrazy o wysokiej rozdzielczości, należy odpowiednio zwiększyć tę wartość.

Wartość domyślna to 100mb.

Tę funkcję sfinansowała firma [3Liz](https://www.3liz.com/)

Tę funkcję opracował [David Marteau](https://github.com/dmarteau)
## Przeglądarka
### Funkcja: Ulepszona akcja usuwania plików w przeglądarce
Akcję usuwania dostępną w przeglądarce QGIS ulepszono na kilka sposobów, w tym:
- Akcja działa bardziej spójnie i jest dostępna dla wszystkich elementów będących plikami
- Można teraz usuwać wiele plików naraz po zaznaczeniu ich w przeglądarce, a operacja wymaga potwierdzenia
- Przed usunięciem plików sprawdzane jest, czy bieżący projekt korzysta z któregoś z nich. Jeśli tak, pojawia się pytanie, czy użytkownik chce anulować usuwanie, usunąć pliki wraz z warstwami, czy usunąć pliki i zachować warstwy.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Widżet wyników API połączeń
W ramach trwających prac nad przeniesieniem funkcji zarządzania tabelami z DB Manager do przeglądarki QGIS, opisanych szczegółowo w [QEP 205](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/205), z panelu przeglądarki dostępne jest nowe okno dialogowe SQL, które umożliwia wykonywanie zapytań i instrukcji SQL dla następujących elementów:
- Połączenia z bazami danych
- Elementy reprezentujące schematy
- Elementy reprezentujące tabele

Implementacja obsługuje również następujące zaawansowane funkcje:
- Wielowątkowa implementacja zarówno pobierania tokenów API, jak i pobierania wierszy pozwala uniknąć blokowania graficznego interfejsu użytkownika
- Możliwość przerywania wszystkich operacji API
- Obsługa stopniowego wczytywania obiektów w widoku wyników (API fetchMore)

![obraz39](images/entries/a4d260146fe4267a34d9db97495df2b244f5d7ff.gif)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Źródła danych
### Funkcja: Transakcje w dostawcy MSSQL
Dodano obsługę transakcji w dostawcy danych MSSQL.

Nie wprowadzono zmian w graficznym interfejsie użytkownika — edycję transakcyjną można włączyć tak samo jak w przypadku innych dostawców. W tym celu należy przejść do właściwości projektu i na zakładce Źródła danych zaznaczyć opcję \"Automatycznie twórz grupy transakcji, gdy to możliwe\".

Domyślnie trwająca transakcja w MSSQL blokuje innym klientom dostęp do tych samych danych. Na przykład jeśli jeden klient rozpocznie transakcję i doda lub zmodyfikuje obiekt w tabeli, próby odczytu jakichkolwiek danych z tej tabeli przez innych klientów będą blokowane do czasu zakończenia transakcji.

Na poziomie bazy danych dostępna jest opcja konfiguracyjna `READ_COMMITTED_SNAPSHOT`, która domyślnie ma wartość `OFF`.

Włączenie tej opcji zmieni sposób działania na podobny do innych systemów RDBMS, takich jak PostgreSQL: transakcje nie będą powodować blokad, a baza danych będzie mogła obsługiwać wiele wersji danych. Jest to właściwość na poziomie bazy danych, konfigurowana przez administratora, i QGIS nie może jej ustawić automatycznie podczas łączenia się z bazą danych. Można ją jednak włączyć za pomocą następującego zapytania:
``` sql
ALTER DATABASE my_db SET READ_COMMITTED_SNAPSHOT ON
```
W większości przypadków, w których potrzebne są transakcje, prawdopodobnie warto włączyć tę opcję, aby zapobiec zawieszaniu się QGIS lub innych klientów.

Tę funkcję sfinansowała firma [ms.GIS](http://www.msgis.com)

Ta funkcja została opracowana przez [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funkcja: Wyświetlanie tabel systemowych i wewnętrznych podczas wyboru warstw podrzędnych
W oknie dialogowym wyboru warstw podrzędnych dodano pole wyboru określające, czy mają być wyświetlane tabele systemowe i wewnętrzne. Domyślnie będzie ono odznaczone, ale przyda się użytkownikom, którzy potrzebują wczytać tabelę systemową do QGIS, aby ją przeglądać lub modyfikować.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Automatyczny odczyt i konwersja metadanych z geobaz osobistych ESRI
Wcześniej funkcja ta obsługiwała geobazy plikowe i metadane shp.xml, a teraz obsługuje również geobazy osobiste ESRI (pliki .mdb)

Wymaga GDAL 3.4+

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Utworzenie uniwersalnego dostawcy elementów danych dla wszystkich źródeł danych opartych na plikach
Ten dostawca używa API QgsProviderRegistry::querySublayers do automatycznego tworzenia odpowiednich elementów danych w przeglądarce dla wszystkich źródeł opartych na plikach, niezależnie od dostawcy obsługującego dane — mdal, gdal, ogr, pdal czy ept.

Pozwala to łączyć źródła, które mogą być obsługiwane przez wielu różnych dostawców, w pojedyncze elementy kontenerowe w przeglądarce. Można je rozwijać, aby wyświetlić wszystkie powiązane lub zagnieżdżone elementy. Wiele typów plików, takich jak GeoPDF czy KML/KMZ, często zawiera warstwy rastrowe i wektorowe, a pliki .nc mogą być odczytywane jako siatka lub raster w zależności od dostawcy danych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funkcja: Obsługa wielu MetadataUrls
Dotychczas QGIS Server obsługiwał tylko jeden adres URL metadanych, ale teraz umożliwi określenie wielu punktów końcowych metadanych w definicji usługi.

![obraz40](images/entries/8e644bb4823b8da291e1e2b2dd1ca472d3d57246.webp)

Tę funkcję sfinansował [Ifremer](https://wwz.ifremer.fr/)

Tę funkcję opracował [Étienne Trimaille](https://github.com/Gustry)
### Funkcja: Dodanie informacji o wersji do narzędzi wiersza poleceń QGIS Server
Stosowanie argumentów takich jak `-v` i `--version` w narzędziach uruchamianych z wiersza poleceń (CLI) jest dość powszechną praktyką, dlatego dodano nowy argument `--version` i jego alias `-v`, aby wyświetlać informacje o wersji QGIS w następujących narzędziach:
- qgis_process
- qgis_mapserv.fcgi
- qgis_mapserver

Tę funkcję sfinansowała firma [3Liz](https://www.3liz.com/)

Tę funkcję opracował [Étienne Trimaille](https://github.com/Gustry)
## Programowalność
### Funkcja: Udostępnienie kodera kafelków wektorowych w skryptach
Udostępniono dodatkową metodę `writeSingleTile` w `QgsVectorTileWriter`, która umożliwia zakodowanie pojedynczego kafelka wektorowego do bufora pamięci. Może to wspomóc procesy robocze w PyQgis i QGIS Server, które obejmują obsługę kafelków wektorowych.

Tę funkcję opracował [David Marteau](https://github.com/dmarteau)
### Funkcja: Kodowanie i zapisywanie kafelków wektorowych w układzie współrzędnych innym niż EPSG:3857
API QGIS rozszerzono o obsługę kodowania i zapisywania kafelków wektorowych w układzie współrzędnych innym niż EPSG:3857.

Należy pamiętać, że zgodnie ze specyfikacją Mapbox Vector Tile kafelek wektorowy reprezentuje dane o kwadratowym zasięgu w danym odwzorowaniu. Kafelek wektorowy powinien zawierać informacje o swoich granicach i odwzorowaniu. Format pliku zakłada, że dekoder zna granice i odwzorowanie kafelka wektorowego przed jego zdekodowaniem.

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [rldhont](https://github.com/rldhont)
### Funkcja: Filtr DistanceWithin w QgsFeatureRequest
Do QgsFeatureRequest dodano opcję pobierania obiektów znajdujących się w określonej odległości od geometrii odniesienia

Umożliwia to nowy typ wyliczeniowy Qgis::SpatialFilterType, który dodano, aby wskazywał, czy żądanie nie używa filtra przestrzennego, używa filtra BoundingBox (za pośrednictwem setFilterRect), czy nowego filtra DistanceWithin.

Na przykład poniższe żądanie pobierze wszystkie obiekty w odległości do 50 jednostek mapy od podanej linii:
``` python
QgsFeatureRequest().setDistanceWithin(QgsGeometry.fromWkt('LineString(0 0, 10 0, 12 1)'), 50)
```
Filtry odległości są traktowane tak jak filtry prostokąta ograniczającego — są niezależne od wszelkich filtrów atrybutów lub identyfikatorów (takich jak identyfikatory obiektów lub wyrażenia).

Iteratory obiektów dostawcy danych mogą potencjalnie zlecać wyszukiwanie w określonej odległości warstwie zaplecza. Na przykład dostawca danych PostgreSQL mógłby używać zapytania `ST_DWithin`, aby optymalnie wykorzystać indeks.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: API do predefiniowanych wartości pola kombi
Dodano API umożliwiające wyświetlanie parametru tekstowego jako pola kombi z predefiniowanymi opcjami w graficznym interfejsie narzędzi przetwarzania.

W niektórych sytuacjach pożądane jest ograniczenie dostępnych wartości, gdy użytkownik ma wprowadzić parametr tekstowy, którego wartość powinna pochodzić z listy z góry określonych \"prawidłowych\" wartości, choć wartości te będą się różnić między instalacjami.

Na przykład w przypadku parametru \"nazwa drukarki\" pożądane może być umożliwienie użytkownikom wskazania nazwy z listy drukarek zainstalowanych w systemie, ale ponieważ nazwy drukarek będą się różnić między instalacjami, parametr wyliczeniowy nie jest odpowiednim wyborem.

Jest to teraz możliwe dzięki ustawieniu opcji \"value_hints\" w metadanych otoczki widżetu, jak pokazano poniżej.

Choć mechanizm ten pomaga użytkownikom wybierać prawidłowe wartości tekstowe podczas uruchamiania algorytmu przetwarzania przez GUI, nie nakłada żadnych ograniczeń na wartości tekstowe przyjmowane za pośrednictwem kodu PyQGIS ani podczas uruchamiania algorytmu innymi sposobami, które nie korzystają z GUI. Algorytmy powinny zatem odpowiednio obsługiwać także inne wartości.
``` python
param = QgsProcessingParameterString( 'PRINTER_NAME', 'Printer name')
# show only printers which are available on the current system as options
# for the string input.
param.setMetadata( {'widget_wrapper': { 'value_hints': ['Inkjet printer', 'Laser printer'] } })
```
Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: obsługa pobierania wartości znaczników w klasie QgsExifTools
Klasa QgsExifTools może teraz odczytywać poszczególne znaczniki EXIF z obrazów za pomocą funkcji readTag.

Np.: `QgsExifTools.readTag('/my/photo/0997.JPG'), 'Exif.Image.DateTime')`

Znane znaczniki EXIF reprezentujące wartości czasu są automatycznie konwertowane na obiekty Q{Date,Time,DateTime}. Znacznie ułatwia to pracę z tymi znacznikami i dobrze współgra z innymi częściami API QGIS.

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Ważniejsze poprawki
### Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Problem z odczytem WFS / GML, ale QGIS poprawnie wczytuje GML jako plik? | [#45017](https://github.com/qgis/QGIS/issues/45017) | To nie jest błąd |  |  |
| Żądanie POST modyfikujące znacznik czasu nie uwzględnia zdefiniowanego formatu | [#44990](https://github.com/qgis/QGIS/issues/44990) | Nie zostanie naprawione / to nie błąd |  |  |
| Komunikat ostrzegawczy \'Nie można utworzyć tymczasowej pamięci podręcznej SpatiaLite\' podczas dodawania wielu warstw WFS | [#44971](https://github.com/qgis/QGIS/issues/44971) | Duplikat |  |  |
| QGIS tworzy nieprawidłowy filtr dla żądania WFS GetFeature | [#43957](https://github.com/qgis/QGIS/issues/43957) | [PR #45043](https://github.com/qgis/QGIS/pull/45043) | [PR #45053](https://github.com/qgis/QGIS/pull/45053) |  |
| Warstwa WFS nie jest renderowana, gdy żądany układ współrzędnych nie jest zgodny z układem współrzędnych projektu i włączona jest opcja \"Pobieraj tylko obiekty nakładające się na zasięg widoku\" | [#44054](https://github.com/qgis/QGIS/issues/44054) | [PR #45044](https://github.com/qgis/QGIS/pull/45044) | [PR #45047](https://github.com/qgis/QGIS/pull/45047) |  |
| Dodanie warstwy WFS z filtrem dla nieistniejącego atrybutu powoduje nieprawidłowe działanie warstwy | [#43950](https://github.com/qgis/QGIS/issues/43950) | [PR #45045](https://github.com/qgis/QGIS/pull/45045) | [PR #45052](https://github.com/qgis/QGIS/pull/45052) |  |
| Nowa warstwa Shapefile nadpisuje istniejące pliki bez ostrzeżenia | [#44299](https://github.com/qgis/QGIS/issues/44299) | [PR #45207](https://github.com/qgis/QGIS/pull/45207) | [PR #45240](https://github.com/qgis/QGIS/pull/45240) |  |
| QGIS w systemie Linux ulega awarii podczas otwierania wielu plików GeoPackage naraz | [#43620](https://github.com/qgis/QGIS/issues/43620) | [PR #45211](https://github.com/qgis/QGIS/pull/45211) | Nie |  |
| Awaria w QgsPointCloudLayerRenderer podczas zamykania, gdy renderowanie nadal trwa | [#44144](https://github.com/qgis/QGIS/issues/44144) | [PR #45227](https://github.com/qgis/QGIS/pull/45227) | [PR #45241](https://github.com/qgis/QGIS/pull/45241) |  |
| Narzędzia geoprzetwarzania powodują zgłaszanie sygnału SIGBUS przez libgeos | [#45226](https://github.com/qgis/QGIS/issues/45226) | [geos PR 481](https://github.com/libgeos/geos/pull/481) | N/A |  |
| Awaria QGIS po wczytaniu warstwy WMS za pomocą skryptu oraz powiększaniu i pomniejszaniu widoku | [#44095](https://github.com/qgis/QGIS/issues/44095) | [PR #45254](https://github.com/qgis/QGIS/pull/45254) | Nie | Problem wynika głównie ze sposobu użytkowania |
| Nieoczekiwanie duża liczba całkowita w GeoPackage | [#45178](https://github.com/qgis/QGIS/issues/45178) | To nie jest błąd |  |  |
| Atrybuty - przycisk Aktualizuj wszystkie - tworzy uszkodzone pola - plik GeoJSON | [#45139](https://github.com/qgis/QGIS/issues/45139) | [GDAL PR 4552](https://github.com/OSGeo/gdal/pull/4552) | N/A |  |
| Menedżer połączeń WFS: adresy URL z dokumentu GetCapabilities nie są używane w spójny sposób | [#45242](https://github.com/qgis/QGIS/issues/45242) | [PR #45267](https://github.com/qgis/QGIS/pull/45267) | [PR #45273](https://github.com/qgis/QGIS/pull/45273) |  |
| QGIS ulega awarii, gdy połączenie sieciowe zostaje utracone, a warstwa rastrowa jest wczytana | [#45293](https://github.com/qgis/QGIS/issues/45293) | [GDAL PR 4560](https://github.com/OSGeo/gdal/pull/4560) | N/A |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawił [Even Rouault](https://www.spatialys.com/)
### Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Menedżer źródeł danych - serwer ArcGIS REST - okno dialogowe/okno zamyka się podczas dodawania warstwy | [#45050](https://github.com/qgis/QGIS/issues/45050) | [PR #45059](https://github.com/qgis/QGIS/pull/45059) | n/a |  |
| Opcja \"Wyświetlaj wartość braku danych jako\" nie jest dostępna we właściwościach warstwy rastrowej | [#44949](https://github.com/qgis/QGIS/issues/44949) | [PR #45063](https://github.com/qgis/QGIS/pull/45063) | Niekrytyczny |  |
| Warstwa rastrowa nie wyświetla się po zmianie źródła danych, gdy jest używana w połączeniu z określonym elementem układu | [#44929](https://github.com/qgis/QGIS/issues/44929) | [PR #45074](https://github.com/qgis/QGIS/pull/45074) | [PR #45083](https://github.com/qgis/QGIS/pull/45083) |  |
| Aktualizuj identyfikatory zaznaczonych obiektów przed emisją sygnału featuresDeleted | [#44921](https://github.com/qgis/QGIS/issues/44921) | [PR #45078](https://github.com/qgis/QGIS/pull/45078) | Niekrytyczny |  |
| Metody sample() i identify() z QgsRasterDataProvider nie zawsze zwracają tę samą wartość | [#44902](https://github.com/qgis/QGIS/issues/44902) | [PR #45086](https://github.com/qgis/QGIS/pull/45086) | [PR #45145](https://github.com/qgis/QGIS/pull/45145) |  |
| Kopiowanie obiektów zawierających wielowierszowe ciągi znaków do innego projektu nie działa prawidłowo | [#44989](https://github.com/qgis/QGIS/issues/44989) | [PR #45129](https://github.com/qgis/QGIS/pull/45129) | Niekrytyczny |  |
| Transformacja współrzędnych etykiet dla geometrii wielopunktowej powoduje awarię QGIS | [#45148](https://github.com/qgis/QGIS/issues/45148) | [PR #45150](https://github.com/qgis/QGIS/pull/45150) | Nie |  |
| Kopiowanie/wklejanie kategorii stylu \"Formularz\" pomija niektóre ustawienia | [#45146](https://github.com/qgis/QGIS/issues/45146) | Być może nie zostanie naprawione, konsultacja z m-kuhn i 3nids w toku |  |  |
| Dodanie nowego punktu do warstwy w pamięci o geometrii wielopunktowej powoduje awarię QGIS | [#45152](https://github.com/qgis/QGIS/issues/45152) | [PR #45157](https://github.com/qgis/QGIS/pull/45157) |  |  |
| Atrybuty - przycisk Aktualizuj wszystkie - tworzy uszkodzone pola - plik GeoJSON | [#45139](https://github.com/qgis/QGIS/issues/45139) | [PR #45174](https://github.com/qgis/QGIS/pull/45174) | Nie |  |
| Nadrzędna warstwa WMS dodana za pomocą przeglądarki QGIS nie używa domyślnego stylu | [#45192](https://github.com/qgis/QGIS/issues/45192) | [PR #45209](https://github.com/qgis/QGIS/pull/45209) | Nie |  |
| Widżet koloru \"Wyświetl brak danych jako\" nie jest automatycznie aktualizowany w panelu stylizacji warstw | [#45132](https://github.com/qgis/QGIS/issues/45132) | [PR #45264](https://github.com/qgis/QGIS/pull/45264) | n/a |  |
| Błąd PostGIS podczas zmiany atrybutów (wartości pola i geometrii): przygotowana instrukcja \"updatefeature\" już istnieje | [#45100](https://github.com/qgis/QGIS/issues/45100) | [PR #45266](https://github.com/qgis/QGIS/pull/45266) | w kolejce |  |
| Brak pól przy nadpisywaniu stylu czcionki tabeli atrybutów w menedżerze układów | [#45098](https://github.com/qgis/QGIS/issues/45098) | [PR #45269](https://github.com/qgis/QGIS/pull/45269) | w kolejce |  |
| Warstwa WFS z QGIS Server nie jest renderowana z powodu problemu z kolejnością osi współrzędnych | [#45216](https://github.com/qgis/QGIS/issues/45216) | [PR #45270](https://github.com/qgis/QGIS/pull/45270) | Niekrytyczny |  |
| Brak renderowania rastra z transformacją tożsamościową utworzonego za pomocą rasterio | [#45324](https://github.com/qgis/QGIS/issues/45324) | Sprawdzono, prawdopodobnie nie jest to błąd |  |  |
| Zapytanie SQL z DB Manager jest wykonywane dwukrotnie | [#45318](https://github.com/qgis/QGIS/issues/45318) | [PR #45351](https://github.com/qgis/QGIS/pull/45351) | w kolejce |  |
| nie można używać w warstwie wirtualnej warstw, których nazwa zaczyna się od cyfry | [#45347](https://github.com/qgis/QGIS/issues/45347) | [PR #45354](https://github.com/qgis/QGIS/pull/45354) | w kolejce |  |
| „Pokaż liczbę obiektów” zlicza wartości null w kategorii zerowej | [#45280](https://github.com/qgis/QGIS/issues/45280) | [PR #45361](https://github.com/qgis/QGIS/pull/45361) | w kolejce |  |
| Kopiowanie tabeli metodą przeciągnij i upuść w panelu Przeglądarka (2) nie kopiuje poprawnie struktury tabeli | [#45286](https://github.com/qgis/QGIS/issues/45286) | [PR #45375](https://github.com/qgis/QGIS/pull/45375) | Nie |  |
| Nieprawidłowy wykres histogramu, gdy dane rastra są typu byte | [#45379](https://github.com/qgis/QGIS/issues/45379) | [PR #45400](https://github.com/qgis/QGIS/pull/45400) | w kolejce |  |
| Niespójność w obsłudze wzorców w QgsServerOgcApiHandler | [#45439](https://github.com/qgis/QGIS/issues/45439) | [PR #45450](https://github.com/qgis/QGIS/pull/45450) | w kolejce |  |
| QGIS Server - żądanie WMS GetPrint z parametrem ATLAS_PK kończy się niepowodzeniem | [#30817](https://github.com/qgis/QGIS/issues/30817) | [PR #45521](https://github.com/qgis/QGIS/pull/45521) | w kolejce |  |
| Klucz projectsInDatabase nie jest zapisywany w XML dla połączeń PostGIS | [#45508](https://github.com/qgis/QGIS/issues/45508) | [PR #45523](https://github.com/qgis/QGIS/pull/45523) | w kolejce |  |
| Zmiana wartości w trybie formularza tabeli atrybutów nie uaktywnia przycisku Zapisz | [#45527](https://github.com/qgis/QGIS/issues/45527) | [PR #45532](https://github.com/qgis/QGIS/pull/45532) | w kolejce |  |
| Tworzenie wyzwalacza SpatiaLite za pomocą Menedżera baz danych nie działa | [#45420](https://github.com/qgis/QGIS/issues/45420) | [PR #45553](https://github.com/qgis/QGIS/pull/45553) | Nie |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawił [Alessandro Pasotti](https://www.qcooperative.net/)
### Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| QGIS 3.20 na Macu ulega awarii po wyemitowaniu niektórych sygnałów Qt | [#44182](https://github.com/qgis/QGIS/issues/44182) | [QGIS-Mac-Packager — zmiana bf925f311](https://github.com/qgis/QGIS-Mac-Packager/commit/bf925f3118a5d51080dfed46dddcb7cba3bbbc00) | n/a |  |
| Nie można wyświetlić plików LAS zapisanych we współrzędnych WGS84 (EPSG:4326) | [#44755](https://github.com/qgis/QGIS/issues/44755) | duplikat zgłoszenia [#41765](https://github.com/qgis/QGIS/issues/41765) |  |  |
| macOS: Nie znaleziono symbolu: \_\_cg_jpeg_resync_to_restart podczas zmiany odwzorowania warstwy rastrowej za pomocą GDAL warp w systemie macOS | [#40164](https://github.com/qgis/QGIS/issues/40164) | nie | nie | Problem nie występuje już w kompilacji nocnej (qgis-deps-0.9) |
| Menedżer źródeł danych nieprawidłowo identyfikuje zasięg rastra PostGIS w systemie macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | [PR #45322](https://github.com/qgis/QGIS/pull/45322) | w kolejce |  |
| ikony niewidoczne w notatkach warstwy | [#44425](https://github.com/qgis/QGIS/issues/44425) | [PR #45332](https://github.com/qgis/QGIS/pull/45332) | n/a |  |
| nie można otworzyć żadnych plików ASCII FLO-2D w warstwie siatki | nie zgłoszono | [PR #45349](https://github.com/qgis/QGIS/pull/45349) | n/a |  |
| problem z kodowaniem podczas korzystania z narzędzia przetwarzania GRASS w systemie macOS | [#41870](https://github.com/qgis/QGIS/issues/41870) | [PR #45399](https://github.com/qgis/QGIS/pull/45399) | Nie jest krytyczny - istnieje obejście |  |
| Importy backendu QT biblioteki Matplotlib nie działają w systemie MacOS | [#45398](https://github.com/qgis/QGIS/issues/45398) | analiza problemu |  |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawione przez [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Poprawki błędów — Sandro Santilli
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Zapewnij idempotentność metod QgsGeos::prepareGeometry i QgsGeos::cacheGeos | nie zgłoszono | [PR #45147](https://github.com/qgis/QGIS/pull/45147) |  |  |
| Dodaj metodę distanceWithin do klasy wirtualnej QgsGeometryEngine | nie zgłoszono | [PR #45057](https://github.com/qgis/QGIS/pull/45057) |  |  |
| Umożliw uruchamianie testdata_pg.sh z dowolnego katalogu | nie zgłoszono | [PR #45378](https://github.com/qgis/QGIS/pull/45378) |  |  |
| Zapewnij idempotentność metody TestPyQgsPostgresProvider.testGeneratedColumns | nie zgłoszono | [Propozycja zmian #45415](https://github.com/qgis/QGIS/pull/45415) |  |  |
| Poprawa dokumentacji i skryptu konfiguracji testowej DB PostgreSQL | nie zgłoszono | [Propozycja zmian #45413](https://github.com/qgis/QGIS/pull/45413) |  |  |
| Dodanie API DistanceWithin w GEOS | [Zgłoszenie GEOS #1124](https://trac.osgeo.org/geos/ticket/1124) | [Zatwierdzenie w GEOS #ba10ba4508a](https://trac.osgeo.org/geos/changeset/ba10ba4508af887a1a78bbc632ab45d89ce3242c/git) | [Zgłoszenie GEOS #472](https://github.com/libgeos/geos/issues/472) |  |
| Zapewnij idempotentność testu dostawcy Postgres | [#45417](https://github.com/qgis/QGIS/issues/45417) | [Propozycja zmian #45418](https://github.com/qgis/QGIS/pull/45418) |  |  |
| Używaj GEOSDistanceWithin, gdy jest dostępna | nie zgłoszono | [Propozycja zmian #45340](https://github.com/qgis/QGIS/pull/45340) |  |  |
| Ogranicz liczbę konwersji i operacji przygotowania geometrii w GEOS | nie zgłoszono | [Propozycja zmian #45195](https://github.com/qgis/QGIS/pull/45195) |  |  |
| Więcej heurystyk do określania, czy iterować po źródle docelowym | nie zgłoszono | [PR #45339](https://github.com/qgis/QGIS/pull/45339) |  |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawione przez [Sandra Santilliego](https://strk.kbt.io/)
### Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Szersze użycie const w geometrii | Nie zgłoszono / wydajność | [PR #45217](https://github.com/qgis/QGIS/pull/45217) |  |  |
| QgsFeature::setId: uzupełnienie dokumentacji o ostrzeżenie | [#44898](https://github.com/qgis/QGIS/issues/44898) | [PR #45189](https://github.com/qgis/QGIS/pull/45189) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Kontrola geometrii: powiększenie FeatureID | [#44250](https://github.com/qgis/QGIS/issues/44250) | [PR #45191](https://github.com/qgis/QGIS/pull/45191) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| VertexTool. Poprawka przesuwania wierzchołka na warstwie Z, gdy układy współrzędnych są różne (wspólnie z Vincentem Cloarekiem) | Nie zgłoszono | [PR #45020](https://github.com/qgis/QGIS/pull/45020) | Nie przeniesiono do starszej wersji. Wprowadza nowe metody. |  |
| Poprawka wymiarów Z/M w URI przy korzystaniu z DB Manager. | [#34894](https://github.com/qgis/QGIS/issues/34894) | [PR #45223](https://github.com/qgis/QGIS/pull/45223) | [PR #45304](https://github.com/qgis/QGIS/pull/45304) |  |
| \[POPRAWKA\] Obsługa krzywych podczas inicjalizacji GeometryValidator | Nie zgłoszono | [PR #45272](https://github.com/qgis/QGIS/pull/45272) |  |  |
| Kompilacja kończy się niepowodzeniem, \'None\' nie jest elementem \'QgsField::ConfigurationFlags\' | [#44681](https://github.com/qgis/QGIS/issues/44681) | Nie zostanie naprawione / to nie błąd |  |  |
| Operacja sumy nie działa przy użyciu warstwy punktowej i warstwy poligonowej | [#44801](https://github.com/qgis/QGIS/issues/44801) | Różnica między GEOS 3.8 a 3.9 |  |  |
| Kolejność pierścieni w ciągu WKT typu MultiPolygon może powodować pozostawienie nakładających się części podczas usuwania dziur (native:deleteholes) | [#44424](https://github.com/qgis/QGIS/issues/44424) | Na razie nie będzie poprawki. Możemy użyć Geos do rozwiązania problemu, ale spowoduje to usunięcie Z/M i podział łuku na odcinki. |  |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawił [Loïc Bartoletti](https://www.oslandia.com/)
### Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Regresja: próba uruchomienia algorytmu konwersji geometrii wieloczęściowych na geometrie jednoczęściowe powoduje błąd Pythona | [#45331](https://github.com/qgis/QGIS/issues/45331) | [PR #45348](https://github.com/qgis/QGIS/pull/45348) |  |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawił [Denis Rouzaud](https://www.opengis.ch/)
### Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Style w bazie danych nie działają w przypadku dostawcy postgres i warstw bez geometrii | [#44749](https://github.com/qgis/QGIS/issues/44749) | [PR #45075](https://github.com/qgis/QGIS/pull/45075) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Ikona \"Notatki warstwy\" nie jest wyświetlana po skopiowaniu i wklejeniu stylu | [#44692](https://github.com/qgis/QGIS/issues/44692) | [PR #45302](https://github.com/qgis/QGIS/pull/45302) | nie ma potrzeby |  |
| Niejednoznaczne błędy JSON | [#42832](https://github.com/qgis/QGIS/issues/42832) | Odtworzenie nie powiodło się |  |  |
| Tabela atrybutów: brakujące obiekty podczas kopiowania i wklejania z warstwy tymczasowej | [#42798](https://github.com/qgis/QGIS/issues/42798) | Nie można odtworzyć (Zamknięte) |  |  |
| Widok formularza wyświetla niewłaściwe załączniki graficzne podczas przewijania obiektów | [#42705](https://github.com/qgis/QGIS/issues/42705) | Już naprawiono |  |  |
| Narzędzie Buduj wirtualny raster tworzy dodatkową warstwę podczas wybierania warstw i zmiany ich kolejności | [#44270](https://github.com/qgis/QGIS/issues/44270) | [PR #45092](https://github.com/qgis/QGIS/pull/45092) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Ustawienia widżetu załącznika są resetowane po ponownym otwarciu właściwości widżetu pola | [#45089](https://github.com/qgis/QGIS/issues/45089) | Duplikat |  |  |
| Atrybuty obiektów po wyczyszczeniu zachowują się tak, jakby nie zostały wyczyszczone, i uniemożliwiają zapis warstwy | [#39146](https://github.com/qgis/QGIS/issues/39146) | [PR #45176](https://github.com/qgis/QGIS/pull/45176) | [PR #45292](https://github.com/qgis/QGIS/pull/45292) |  |
| \[Postgres\] wartość domyślna wyświetlana zamiast NULL | [#45198](https://github.com/qgis/QGIS/issues/45198) | [PR #45199](https://github.com/qgis/QGIS/pull/45199) | [PR #45291](https://github.com/qgis/QGIS/pull/45291) |  |
| kopiowanie i wklejanie obiektu ustawia pole o wartości NULL na jego \"wartość domyślną\" w GeoPackage | [#44544](https://github.com/qgis/QGIS/issues/44544) | Pytanie: Czy obliczamy wartość domyślną dla pola o wartości NULL podczas kopiowania i wklejania obiektu ? |  |  |
| Kreator wyrażeń QGIS nie potrafi poprawnie interpretować tablic tekstowych PostgreSQL | [#45290](https://github.com/qgis/QGIS/issues/45290) | [PR #45321](https://github.com/qgis/QGIS/pull/45321) |  |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawił [Julien Cabieces](https://www.oslandia.com/)
### Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) | Uwaga |
| --- | --- | --- | --- | --- |
| Nie resetuj stylu warstwy siatki przy zmianie źródła danych warstwy | [#45391](https://github.com/qgis/QGIS/issues/45391) | [PR #45392](https://github.com/qgis/QGIS/pull/45392) | N/A |  |
| Naprawiono awarię podczas renderowania przyciętych obiektów i wynikowych przyciętych kształtów | [#45190](https://github.com/qgis/QGIS/issues/45190) | [Zmiana 6a4cdb36](https://github.com/qgis/QGIS/commit/6a4cdb36c91085c5bb1544fb02da1f83467a29d7) | [PR #45422](https://github.com/qgis/QGIS/pull/45422) |  |
| Naprawiono awarię podczas korzystania z narzędzi do etykiet mapy w projektach zawierających warstwy kafelków wektorowych | [#44486](https://github.com/qgis/QGIS/issues/44486) | [PR #45311](https://github.com/qgis/QGIS/pull/45311) | [PR #45390](https://github.com/qgis/QGIS/pull/45390) |  |
| Naprawiono brak możliwości ustawiania ujemnych rozmiarów symboli w metrach w skali mapy | [#45298](https://github.com/qgis/QGIS/issues/45298) | [Zmiana 360351a](https://github.com/qgis/QGIS/commit/360351a02704c370545fb8f92c0bdafbdfa35b2e) | Nie nadaje się do przeniesienia do starszej wersji |  |
| Naprawiono nadpisywanie domyślnego stylu warstw GeoPackage | [#42811](https://github.com/qgis/QGIS/issues/42811) | [Zatwierdzenie eef6939b96](https://github.com/qgis/QGIS/commit/eef6939b96407b3d050988be4a0eeb692ffc5b68) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Naprawiono zawieszanie się podczas renderowania linii ze wzorami kreskowania, w których wszystkie wartości wynoszą 0 | [#41994](https://github.com/qgis/QGIS/issues/41994) | [Zatwierdzenie f4e2e900](https://github.com/qgis/QGIS/commit/f4e2e900eed16633ef0198f7b9a9152f395e173a) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Zaktualizowano domyślne rozmieszczenie pasków narzędzi | nie zgłoszono | [Zatwierdzenie 77be95feac](https://github.com/qgis/QGIS/commit/77be95feac7391e58f6bd487f30e09ed8ed63651) | N/A |  |
| Zapobieżono nadpisywaniu istniejących wyrażeń właściwości definiowanych przez dane podczas przesuwania/obracania/edycji etykiet za pomocą interaktywnego narzędzia mapy | [PR #45279](https://github.com/qgis/QGIS/pull/45279) | [Zatwierdzenie b30c17f0](https://github.com/qgis/QGIS/commit/b30c17f07d00850597d8bb1b2cfb1f454498b391) | N/A |  |
| Naprawiono awarię przy zamykaniu programu z otwartym panelem CAD | nie zgłoszono | [Zatwierdzenie 1fb21f69f](https://github.com/qgis/QGIS/commit/1fb21f69fede05cabb8f1d27a8ad24564ae16f3d) | N/A |  |
| Naprawiono niedziałającą symbolizację opartą na regułach dla kolumn z \'-\' w nazwie | [#44379](https://github.com/qgis/QGIS/issues/44379) | [Zatwierdzenie 51fa9840](https://github.com/qgis/QGIS/commit/51fa9840248135a7fe7ee181b7d645f3c591c9cc) | [Zatwierdzenie 797367dde](https://github.com/qgis/QGIS/commit/797367dde65d6ab06f39f5c4636c2127c67aa9d1) |  |
| Zapobieżono zawieszaniu się programu podczas rysowania ikon symboli o nieodpowiednich rozmiarach w jednostkach mapy | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45233](https://github.com/qgis/QGIS/pull/45233) | Nie nadaje się do przeniesienia do starszej wersji |  |
| Naprawiono nieprawidłowe wyświetlanie wartości z/m w panelu CAD po wybraniu warstwy bez z/m | nie zgłoszono | [Zmiana 55a76d1d](https://github.com/qgis/QGIS/commit/55a76d1d867c32f52ae4bd38ed671d44aa3ae92e) | N/A |  |
| Zaimplementowano szybszą reakcję na anulowanie renderowania map wykorzystujących złożone efekty | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45212](https://github.com/qgis/QGIS/pull/45212) | Nie nadaje się do przeniesienia do starszej wersji |  |
| Umożliwiono korzystanie z panelu CAD w geograficznych układach współrzędnych, ale z możliwością ustawiania tylko ograniczeń x/y/z/m | nie zgłoszono | [PR #45185](https://github.com/qgis/QGIS/pull/45185) | Nie nadaje się do przeniesienia do starszej wersji |  |
| Naprawiono awarię podczas otwierania właściwości symbolizacji warstwy, dla której ustawiono osadzony moduł renderujący, mimo że warstwa nie jest zgodna z osadzonymi modułami renderującymi | [#45159](https://github.com/qgis/QGIS/issues/45159) | [PR #45193](https://github.com/qgis/QGIS/pull/45193) | N/A |  |
| Poprawiono współrzędne QgsMapToolCapture przy powiązaniu z warstwą niewektorową, gdy układ współrzędnych warstwy != układ współrzędnych widoku mapy | nie zgłoszono | [PR #45183](https://github.com/qgis/QGIS/pull/45183) | N/A |  |
| Naprawiono renderowanie generatora geometrii poza warstwami wektorowymi | [#39159](https://github.com/qgis/QGIS/issues/39159) | [PR #45165](https://github.com/qgis/QGIS/pull/45165) | Nie nadaje się do przeniesienia do starszej wersji |  |
| Naprawiono utratę niestandardowych ustawień koloru podczas konfigurowania mechanizmów renderujących korzystających z generatorów geometrii | [#38377](https://github.com/qgis/QGIS/issues/38377) | [PR #45166](https://github.com/qgis/QGIS/pull/45166) | Nie nadaje się do przeniesienia do starszej wersji |  |
| Naprawiono renderowanie warstwy symbolu linii interpolowanej poza warstwami wektorowymi | [#45028](https://github.com/qgis/QGIS/issues/45028) | [PR #45164](https://github.com/qgis/QGIS/pull/45164) | N/A |  |
| Poprawiono dokumentację QgsGeometry.fromPolygonXY | [#45099](https://github.com/qgis/QGIS/issues/45099) | [Zmiana 3d599fe4](https://github.com/qgis/QGIS/commit/3d599fe4b5574e7c916133171e097163cae51e32) | N/A |  |
| Naprawiono digitalizację obiektów za pomocą panelu CAD, gdy układ współrzędnych warstwy != układ współrzędnych widoku mapy | nie zgłoszono | [PR #45108](https://github.com/qgis/QGIS/pull/45108) | N/A |  |
| Naprawiono przesunięcie tła podczas rysowania obróconego tekstu | [#44907](https://github.com/qgis/QGIS/issues/44907) | [PR #45425](https://github.com/qgis/QGIS/pull/45425) | oczekuje |  |
| Poprawiono stosowanie sekwencji ucieczki w złożonych ciągach źródłowych w dzienniku historii przetwarzania | [#45403](https://github.com/qgis/QGIS/issues/45403) | [PR #45426](https://github.com/qgis/QGIS/pull/45426) | oczekuje |  |
| Naprawiono obsługę plików ADF w przeglądarce | nie zgłoszono | [PR #45393](https://github.com/qgis/QGIS/pull/45393) | Nie nadaje się do przeniesienia do starszej wersji |  |

Naprawy tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://www.qgis.org/)

Błędy naprawił [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
