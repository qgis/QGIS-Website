---
HasBanner: false
draft: false
releaseDate: '2019-02-22'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.6
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.6{#changelog36 }
![obraz1](images/projects/f335c2ee37b714ad6eec143246d947f09a5ff2f1.png)

Data wydania: 2019-02-22

Najlepsze wydanie QGIS w historii! QGIS 3.6 przynosi mnóstwo zmian — najważniejsze z nich postaramy się tutaj omówić. Jak zawsze przypominamy, że QGIS jest projektem otwartego oprogramowania. Jeśli możesz, rozważ wsparcie naszej pracy poprzez darowizny, sponsoring lub wkład w dokumentację kodu, stronę internetową i inne obszary.

Podziękowania

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyj na qgis.org i dołącz do nas!

QGIS jest wspierany przez darczyńców i sponsorów. Aktualny wykaz darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej liście darczyńców. Jeśli chcesz zostać oficjalnym sponsorem projektu, odwiedź naszą stronę poświęconą sponsoringowi, aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co pół roku, utrzymywać infrastrukturę projektu i finansować naprawianie błędów. Poniżej znajduje się pełna lista obecnych sponsorów — wszystkim naszym sponsorom serdecznie dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Narzędzia mapy
### Funkcja: Ozdobnik z etykietą tytułu
Dodano nowy ozdobnik, który umożliwia użytkownikom szybkie dodanie tytułu w widoku mapy. Ozdobnik ma pasek tła o konfigurowalnym kolorze i kryciu.

![obraz2](images/entries/400e617d8059eddcd1228f3ce6861d6087f65794.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Wyśrodkowanie ozdobników u góry lub u dołu
Ozdobnik z informacją o prawach autorskich oraz nowo dodany ozdobnik z tytułem można teraz wyśrodkować u góry lub u dołu widoku mapy.

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Poprawki i ulepszenia narzędzia wierzchołków
Uwaga: wszystkie wymienione poniżej zmiany przeniesiono do wersji LTR, więc pojawią się również w QGIS 3.4.5.
### Zaznacz (\"zablokuj\") obiekt przed edycją
W QGIS 2.18 przed edycją obiektu zawsze trzeba było go najpierw zaznaczyć. W QGIS 3 nie było takiego wymogu — można było edytować dowolny obiekt w dowolnym momencie. Teraz ponownie udostępniamy zaznaczanie obiektu (\"blokowanie\") — za pomocą **kliknięcia prawym przyciskiem myszy**.

We wcześniejszych wersjach QGIS 3 kliknięcie obiektu prawym przyciskiem myszy otwierało niewielkie menu podręczne z opcją wyświetlenia edytora wierzchołków. **Teraz kliknięcie obiektu prawym przyciskiem myszy natychmiast wyświetla edytor wierzchołków i wyłącza możliwość edycji pozostałych obiektów.**

Gdy obiekt jest \"zablokowany\", można go odblokować, klikając go ponownie lub klikając pusty obszar - spowoduje to powrót do domyślnego trybu, w którym można edytować wiele obiektów.

**Gdy pod kursorem myszy znajduje się wiele obiektów, kolejne kliknięcia prawym przyciskiem myszy będą je cyklicznie przełączać** - każde kliknięcie zablokuje inny obiekt. Gdy wszystkie obiekty zostaną już zaproponowane, żaden nie będzie zablokowany, a kolejne kliknięcia prawym przyciskiem myszy rozpoczną cykl od nowa.

Obiekt można zablokować, klikając jego wierzchołek, krawędź lub wnętrze (w przypadku poligonów).
### Dodawanie nowego wierzchołka bez jego przesuwania
Teraz można użyć **Shift + dwukrotnego kliknięcia, aby dodać nowy wierzchołek bez umieszczania go w nowym położeniu**. Bywa to przydatne, gdy użytkownicy chcą dodać kolejne wierzchołki na istniejących segmentach.
### Tryb \"Bieżąca warstwa\" jest teraz domyślny
Spośród dwóch trybów narzędzia wierzchołków domyślny był dotąd tryb \"wszystkie warstwy\". Z opinii użytkowników wynikało jednak, że jest on rzadziej używany i że wolą oni tryb \"bieżąca warstwa\" jako domyślny.

Tę funkcję sfinansowała [niemiecka grupa użytkowników QGIS](http://qgis.de/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Przytnij/wydłuż
W przeciwieństwie do wielu innych programów narzędzie pozwala modyfikować (multi)linie ORAZ (multi)poligony. Co więcej, modyfikacja nie musi dotyczyć końców linii; można zmienić dowolny segment geometrii. Z drugiej strony może to prowadzić do powstania nieprawidłowych geometrii, za co odpowiada użytkownik.

Narzędzie prosi o wybranie granicy (segmentu), do której inny segment zostanie wydłużony lub przycięty. W przeciwieństwie do narzędzia węzłów sprawdza ono, czy modyfikowana jest wyłącznie warstwa będąca w trybie edycji.

Gdy oba odcinki są w 3D, narzędzie wykonuje interpolację na odcinku granicznym, aby zwrócić współrzędną Z.

W przypadku przycinania należy kliknąć część, która ma zostać skrócona, aby ją zaznaczyć.

Tę funkcję sfinansował [Urząd Miasta Megève](https://www.megeve.fr/)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funkcja: Prostokąt z 3 punktów (rzutowany)
Istnieje już metoda tworzenia prostokąta z 3 punktów, w której długość jednego boku jest równa odległości między pierwszym a drugim punktem, a długość drugiego — odległości między 3. a 2. punktem.

Ta nowa metoda pozwala utworzyć prostokąt z 3 punktów, w którym długość drugiego boku jest równa odległości między punktem a jego rzutem prostopadłym na odcinek (lub jego przedłużenie).

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funkcja: Narzędzie identyfikacji dla warstw siatkowych
Narzędzie identyfikacji działa teraz na warstwie siatkowej. Wyświetla wartości składowych skalarnych i wektorowych siatki dla bieżącego czasu.

![obraz3](images/entries/62a172172d717af1b5399af4006db1ee0e82c7f5.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma Lutra Consulting

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Wyrażenia
### Funkcja: Nowe funkcje wyrażeń
- `force_rhr`: wymusza zgodność poligonów z regułą prawej ręki, według której obszar ograniczony poligonem znajduje się po prawej stronie granicy. W szczególności pierścień zewnętrzny jest zorientowany zgodnie z ruchem wskazówek zegara, a pierścienie wewnętrzne — przeciwnie do ruchu wskazówek zegara.
- `decode_uri`: przyjmuje parametr warstwy i opcjonalny parametr części URI. Zwraca szczegółowe informacje o źródle danych warstwy. Dostępne informacje zależą od dostawcy danych. Wywołanie tylko z parametrem warstwy zwraca mapę ze wszystkimi dostępnymi informacjami. Jeśli podano również część URI, z mapy zostanie pobrana tylko wartość odpowiadająca żądanej części.
- Dodano `path` jako opcję funkcji wyrażeń `layer_property`
- `array_sort`: sortuje tablicę elementów
- `nullif`
- sqlite_fetch_and_increment
- `make_rectangle_3points`: tworzy prostokąt z 3 punktów. Dostępne są dwie opcje tworzenia prostokąta: na podstawie odległości lub rzutu. Opcja odległości: druga odległość jest równa odległości między 2. a 3. punktem. Opcja rzutu: druga odległość jest równa odległości rzutu prostopadłego 3. punktu na odcinek lub jego przedłużenie.
- `make_square`: tworzy kwadrat na podstawie przekątnej.
- from_json
- to_json

### Nowość: nawiasy kwadratowe ułatwiające dostęp do elementów map i tablic
Umożliwia stosowanie wyrażeń takich jak:
- array(1,2,3)\[0\] -\> 1
- array(1,2,3)\[2\] -\> 3
- array(1,2,3)\[-1\] -\> 3 (jak w Pythonie, ujemne indeksy są liczone od końca tablicy)
- array(1,2,3)\[-3\] -\> 1
- map(\'a\',1,\'b\',2)\[\'a\'\] -\> 1
- map(\'a\',1,\'b\',2)\[\'b\'\] -\> 2

Tę funkcję opracowali Nyall Dawson, Mathieu Pellerin
### Funkcja: Nowe zmienne mapy w wyrażeniach
- \@map_crs_description: nazwa układu współrzędnych mapy.
- \@map_crs_acronym: akronim układu współrzędnych mapy.
- \@map_ellipsoid_acr: akronim elipsoidy układu współrzędnych mapy.
- \@map_crs_proj4: definicja układu współrzędnych w formacie Proj4.
- \@map_crs_wkt: definicja układu współrzędnych w formacie WKT.

Tę funkcję opracował Alexis Roy-Lizotte
### Funkcja: Nowa funkcja try() do przechwytywania błędów
Nowa funkcja try() próbuje obliczyć wyrażenie i zwraca jego wartość, jeśli nie wystąpi błąd. Jeśli wyrażenie zwróci błąd, funkcja zwróci wartość alternatywną, o ile ją podano, a w przeciwnym razie zwróci null.

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
## Interfejs użytkownika
### Funkcja: Nowy motyw w skali szarości: \"Blend of Gray\"
W QGIS pojawił się zupełnie nowy motyw interfejsu użytkownika o nazwie \"Blend of Gray\". Ponadto w dotychczasowym motywie \"Night Mapping\" wprowadzono setki poprawek, drobnych zmian i udoskonaleń.

![obraz4](images/entries/32e743ea5bf84c96b86ea31160b1677b6362eacf.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Zaznaczanie i edycja wielu wierszy w edytorach kodu i wyrażeń
Przytrzymanie klawisza ctrl podczas zaznaczania w edytorach wyrażeń QGIS i skryptów Pythona pozwala zaznaczyć wielowierszowy blok tekstu, który można edytować w całości naraz.

Funkcję opracował [Nyall Dawson ()](https://north-road.com)
## Styl
### Funkcja: Lepsza obsługa bibliotek stylów .XML
Panel przeglądarki wyświetla teraz biblioteki stylów QGIS w formacie xml, a pliki te można również przeciągać i upuszczać w oknie QGIS. Otwiera to okno dialogowe, które pozwala użytkownikom przeglądać bibliotekę stylów i importować z niej style do swojej instalacji QGIS.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Opcjonalne wymuszanie reguły prawej ręki podczas renderowania symboli poligonów
Ta nowa opcja, dostępna pod przyciskiem \"Zaawansowane\" dla symboli wypełnienia, pozwala wymusić stosowanie standardowej \"reguły prawej ręki\" do orientacji pierścieni renderowanych poligonów (pierścień zewnętrzny jest zorientowany zgodnie z ruchem wskazówek zegara, a wszystkie pierścienie wewnętrzne — przeciwnie do ruchu wskazówek zegara).

Korekta orientacji jest stosowana tylko podczas renderowania, a oryginalna geometria obiektu pozostaje niezmieniona.

Pozwala to tworzyć symbole wypełnienia o spójnym wyglądzie, niezależnie od renderowanego zestawu danych i orientacji pierścieni poszczególnych obiektów.

Tę funkcję sfinansowała niemiecka grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Opcja renderowania tylko pierścienia zewnętrznego lub tylko pierścieni wewnętrznych dla linii prostych i linii znaczników
Ta nowa opcja pojawia się, gdy symbol linii prostej lub linii znaczników jest używany jako część symbolu wypełnienia do renderowania poligonów. Domyślnie renderowane są zarówno pierścienie wewnętrzne, jak i zewnętrzne, ale nowe ustawienie pozwala użytkownikom skonfigurować warstwę symbolu tak, aby była renderowana tylko dla pierścienia zewnętrznego OR tylko dla pierścieni wewnętrznych. Umożliwia to symbolizację, która wcześniej nie była bezpośrednio dostępna, na przykład linię znaczników ze znacznikami na pierścieniach wewnętrznych skierowanymi do wnętrza poligonu.

Tę funkcję sfinansowała niemiecka grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Znacznik w postaci obrazu rastrowego
W QGIS dodano nowy typ symbolizacji — znacznik w postaci obrazu rastrowego — który pozwala użytkownikom wyświetlać plik obrazu rastrowego, tj. mapy bitowej, jako znacznik. Symbolizacja ta umożliwia dostosowanie szerokości, wysokości, proporcji obrazu, obrotu i krycia.

Dzięki źródłu obrazu opartemu na danych ta nowa symbolizacja stanowi świetny sposób na wyświetlanie obrazów z georeferencją w obszarze mapy.

![obraz5](images/entries/511ac83d3b841be6ae81db5f5d0f319e07e9656e.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Wypełnienie rastrowe może korzystać z obrazów pod zdalnymi adresami URL lub obrazów osadzonych
Podobnie jak w przypadku znaczników SVG i znaczników w postaci obrazów rastrowych, wypełnienie rastrowe można teraz skonfigurować tak, aby korzystało z adresów URL HTTP(s) lub z plików osadzonych bezpośrednio w samym symbolu.

Tę funkcję opracował Mathieu Pellerin
### Funkcja: Korzystanie z wartości prezentowanych w modułach renderujących z klasyfikacją
Jeśli dla pola skonfigurowano relację wartości, mapę wartości lub inny sposób \"prezentacji wartości\", a pole to jest używane jako źródło dla modułu renderującego z klasyfikacją, prezentowane wartości będą używane jako etykiety kategorii.

Tę funkcję opracował Matthias Kuhn
### Funkcja: Opcja łączenia kategorii w sklasyfikowanym mechanizmie renderującym
Ta zmiana pozwala użytkownikom zaznaczyć wiele istniejących kategorii i zgrupować je w jedną kategorię, która obejmuje dowolną z wartości należących do zaznaczenia.

Ułatwia to nadawanie stylu warstwom z dużą liczbą kategorii, gdy liczne odrębne kategorie można zgrupować w mniejszy, łatwiejszy w zarządzaniu zestaw kategorii obejmujących wiele wartości.

Opcja jest dostępna w menu kontekstowym otwieranym prawym przyciskiem myszy w widoku listy kategorii, gdy zaznaczono więcej niż jedną kategorię.

![obraz6](images/entries/159eb5270ab436adbbddba1c92799d8621a0b8e5.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Wyświetlanie kolorów projektu w przyciskach nadpisywania zdefiniowanego przez dane powiązanych z kolorem
Dodano nową sekcję \"Kolory projektu\" w przyciskach nadpisywania zdefiniowanego przez dane powiązanych z wartością koloru. Menu kolorów zawiera wszystkie kolory zdefiniowane w schemacie kolorów bieżącego projektu (określanym we właściwościach projektu).

Po wybraniu koloru projektu za pomocą przycisku właściwość zostaje powiązana z tym kolorem. Będzie automatycznie uwzględniać wszelkie późniejsze zmiany tego koloru wprowadzone we właściwościach projektu.

Pozwala to użytkownikom raz zdefiniować wspólne kolory projektu, a następnie \"powiązać\" kolory symboli, etykiet, układów itp. z tymi wcześniej zdefiniowanymi kolorami. Powiązanie działa na bieżąco, więc wystarczy zmienić kolor raz, a zmiana będzie widoczna WSZĘDZIE. To zdecydowanie lepsze niż zmienianie koloru 100 razy, gdy jest on używany w różnych symbolach, etykietach itp. w całym projekcie\...

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ulepszenia okna dialogowego menedżera stylów
W oknie dialogowym menedżera stylów wprowadzono szereg ulepszeń:
- Dodano nowy tryb \"widoku listy\"
- Dodano zakładkę \"wszystkie\", która wyświetla wszystkie pasujące symbole (niezależnie od typu symbolu)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Eksport stylów rastrów do SLD
QGIS umożliwia teraz eksport stylów rastrów do sld, na przykład do wykorzystania w Geoserver. Zobacz: <https://docs.geoserver.org/latest/en/user/styling/qgis/index.html#exporting-raster-symbology>

![obraz7](images/entries/7ab383dfaa0a0dbc9651168a56f44e2275b8c2df.png.400x300_q85_crop.webp)

Tę funkcję sfinansowali OSGeo UK, GeoServer PSC i Brad Hards

Tę funkcję opracowali [Luigi Pirelli i GeoSolutions](https://www.geo-solutions.it/)
## Wektoryzacja
### Funkcja: Ulepszenia narzędzia Georeferencja
- dodano dX, dY i błąd resztowy dla punktów GCP
- dodano opcję automatycznego zapisywania punktów GCP w lokalizacji zmodyfikowanego rastra

![obraz8](images/entries/2d6278e2e65be30ceb12ff30f26d34dae6196e42.png.400x300_q85_crop.webp)

Tę funkcję opracował [Faneva Andriamiadantsoa](https://github.com/Fanevanjanahary)
### Funkcja: Nowa opcja wyłączająca minimalizowanie okna Georeferencji podczas dodawania punktów
Użytkownicy mogą teraz wyłączyć automatyczne minimalizowanie okna Georeferencji podczas dodawania nowych punktów kontrolnych z obszaru mapy. Takie zachowanie może być uciążliwe przy pracy na wielu monitorach, gdy podczas dodawania punktów przydatna jest widoczność obu okien.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Zarządzanie danymi
### Funkcja: Opcja komentowania w DB Manager
Tę funkcję opracował [Corentin Falcone (SIRS)](https://www.sirs-fr.com/sirs/fr/)
## Formularze i widżety
### Funkcja: Nowy widżet formularza dla pól binarnych (blob)
Ten widżet jest dostępny wyłącznie dla pól binarnych (i jest dla nich widżetem domyślnym). Wyświetla etykietę wskazującą, czy pole blob jest puste, a jeśli nie jest puste, pokazuje rozmiar jego zawartości (w bajtach/kb/itd.).

Przycisk z rozwijanym menu pozwala użytkownikom zapisać bieżącą zawartość binarną pola do pliku na dysku, wyczyścić zawartość pola blob lub osadzić zawartość binarną przez wybranie pliku ze swojego systemu.

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Wydruki map
### Funkcja: Ulepszenia ramek siatki
Użytkownicy mogą teraz ustawić margines ramek siatki w elementach mapy w układzie. Dodano też nowe style ramek \"Zebra (morska)\" i \"Obramowanie liniowe (morskie)\", które po ustawieniu marginesu siatki wyświetlają w jej narożnikach bloki w stylu map morskich.

Tę funkcję opracował konst
### Funkcja: Ulepszona obsługa eksportu tekstu i etykiet
Podczas eksportowania układu wydruku do formatu PDF lub SVG użytkownicy mogą teraz wybrać sposób eksportu tekstu i etykiet znajdujących się w tym układzie. Dostępne ustawienia pozwalają przekształcić cały tekst w kontury/krzywe (poprzednie ustawienie domyślne) lub pozostawić tekst i etykiety jako obiekty tekstowe.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ulepszenia etykietowania map
Wprowadzono kilka ulepszeń renderowania etykiet w elementach mapy w układzie.
- Nowe ustawienie pozwala określić osobno dla każdej mapy, jak blisko krawędzi elementu mapy można umieszczać etykiety. Odległości można podawać w mm/calach/pikselach/itp., a marginesy etykiet można definiować na podstawie danych.
- Nowe ustawienie pozwala określić osobno dla każdej mapy, czy mają być na niej widoczne niepełne etykiety. Domyślnie jest ono wyłączone (w przeciwieństwie do ustawienia widoku mapy, które w nowym projekcie jest domyślnie włączone), ponieważ układy powinny zawsze domyślnie korzystać z ustawień zapewniających najwyższą jakość opracowań kartograficznych.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Zmiany w skrótach do ustawiania zasięgu/skali elementu mapy
Przyciski służące do dopasowywania elementów mapy w układzie do bieżącego widoku mapy (i odwrotnie) przeniesiono wyżej, na nowy pasek narzędzi w oknach właściwości elementów mapy.

Dodano również nowe akcje umożliwiające dopasowanie skali elementu mapy do skali głównego widoku mapy oraz skali głównego widoku mapy do skali wybranej mapy w układzie. Są one odpowiednikami istniejących ustawień służących do pobierania zasięgu z widoku mapy i przenoszenia zasięgu DO widoku mapy.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Elementy układu mogą \"blokować\" etykiety mapy
Ta funkcja pozwala oznaczyć inne elementy układu (takie jak podziałki, strzałki północy, mapy wstawione itp.) jako \"blokujące\" etykiety w elemencie mapy. Zapobiega to umieszczaniu jakichkolwiek etykiet mapy pod tymi elementami — silnik etykietowania próbuje wtedy znaleźć inne położenie dla tych etykiet (lub całkowicie je pomija).

Pozwala to tworzyć mapy o lepszej estetyce kartograficznej \-- umieszczanie etykiet pod innymi elementami może utrudniać ich odczytanie, jednak bez tego nowego ustawienia niełatwo skłonić QGIS do unikania etykietowania w tych zasłoniętych obszarach.

Elementy blokujące wskazuje się we właściwościach elementu mapy, w panelu ustawień etykiet. Ustawienie dotyczy pojedynczego elementu mapy, więc podziałka może blokować etykiety jednej mapy w układzie, a pozostałych nie (jeśli tak chcesz!).

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ostrzeżenia przy eksporcie
Podczas eksportowania układów wydruku QGIS automatycznie sprawdza teraz układ pod kątem typowych błędów i ostrzega użytkowników, gdy je wykryje:
- Podziałki niepowiązane z elementem mapy
- Elementy obrazu z nieprawidłowymi lub brakującymi ścieżkami albo powiązane z plikami obrazów, których nie można odczytać
- Podglądy map, które nie są już powiązane z prawidłowym elementem mapy

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Kontrola położenia zasięgów podglądu mapy w stosie warstw
QGIS umożliwia rysowanie zasięgów podglądu pod etykietami mapy (nowe ustawienie domyślne), ale w wersji 3.6 dodano opcje rysowania ich pod wszystkimi warstwami mapy lub nad albo pod wybraną warstwą mapy. Pozwala to użytkownikom dokładnie określić, w którym miejscu stosu warstw elementu mapy znajdzie się podgląd, np. narysować zasięg podglądu pod niektórymi warstwami obiektów, takimi jak drogi, a jednocześnie nad innymi warstwami tła.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Nowe zmienne wyrażeń dla elementów legendy
Dodano nowe zmienne do wykorzystania w wyrażeniach definiujących właściwości elementów legendy w układzie na podstawie danych, w tym:
- \@legend_title
- \@legend_column_count
- \@legend_split_layers
- \@legend_wrap_string
- \@legend_filter_by_map
- \@legend_filter_out_atlas

Jeśli legenda jest powiązana z mapą, używane w niej wyrażenia będą miały również dostęp do zmiennych powiązanej mapy, w tym \@map_scale, \@map_extent itd.

Ponadto symbole renderowane jako część legendy korzystają teraz z pełnego kontekstu wyrażeń dostępnego dla legendy. Oznacza to, że symbole będą miały dostęp do zmiennych takich jak bieżący obiekt atlasu.

Tę funkcję opracował Alexis Roy-Lizotte
### Funkcja: Wyrażenia w tekście elementów legendy
Ta funkcja umożliwia osadzanie wyrażeń bezpośrednio w tekście elementów legendy (np. w tekście grup, podgrup i elementów). Wyrażenia są obliczane podczas renderowania, z pełnym dostępem do kontekstu wyrażeń legendy (mogą więc korzystać ze zmiennych układu, elementu układu itd.)

Nie ma jeszcze interfejsu użytkownika do tej funkcji (pojawi się w wersji 3.8), ale wyrażenia wprowadza się w standardowym formacie \[% 1 + 2 %\].

Np. tekst elementu legendy

    My layer (rendered at 1:[% @map_scale %])
    
zostanie wyświetlony w wyniku jako

    My layer (rendered at 1:1000)
    
Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Narzędzia analizy
### Funkcja: Przyspieszenie sprzętowe dla kalkulatora rastrów
Przyspieszenie OpenCL jest teraz domyślnie dostępne dla operacji kalkulatora rastrów.

Tę funkcję sfinansował Alessandro Pasotti - ItOpen

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Kalkulator siatki
Podobnie jak kalkulator rastrów, kalkulator siatki działa na warstwach siatkowych. Oprócz funkcji ogólnych kalkulator siatki udostępnia również funkcje agregujące w czasie. Na przykład, jeśli masz plik netcdf z dziennymi temperaturami z jednego miesiąca, możesz obliczyć średnią temperaturę z całego miesiąca dla każdej komórki. Wynik można filtrować według przedziału czasu lub zasięgu przestrzennego.

Tę funkcję sfinansowała firma Lutra Consulting

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Processing
### Funkcja: Nowy algorytm \"Usuń duplikaty według atrybutu\"
Umożliwia usuwanie zduplikowanych obiektów, rozpoznawanych na podstawie wartości jednego (lub większej liczby) pól obiektów wejściowych. Opcjonalnie odrzucone (zduplikowane) obiekty można zapisać w osobnym zasobniku.

![obraz9](images/entries/ae0544826b7d16479b2e48ba97f1f530c80bbd42.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm rozbijania HStore
Ten algorytm tworzy kopię warstwy wejściowej i dodaje nowe pole dla każdego unikalnego klucza znalezionego w polu typu HStore. Na przykład pole HStore często występuje w zestawie danych OSM (\"other_tags\").

![obraz10](images/entries/304c29f7cc6d26aa823001b67a46744deec3c2dd.png.400x300_q85_crop.webp)

Tę funkcję opracował [Etienne Trimaille](https://github.com/Gustry)
### Funkcja: Wymuś regułę prawej ręki
Ten nowy algorytm wymusza zgodność geometrii poligonów z regułą prawej ręki, zgodnie z którą obszar ograniczony poligonem znajduje się po prawej stronie granicy. W szczególności pierścień zewnętrzny jest zorientowany zgodnie z ruchem wskazówek zegara, a pierścienie wewnętrzne — przeciwnie do ruchu wskazówek zegara.

![obraz11](images/entries/16db7b4b5931c9d96eba053701641defc6f52290.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała niemiecka grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm wyodrębniania pola binarnego
Ten nowy algorytm umożliwia użytkownikom wyodrębnianie pól binarnych do plików.

![obraz12](images/entries/6715290eac02e216394b3f24045da0b982069c7d.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm podziału linii według maksymalnej długości
Ten algorytm przyjmuje wejściową warstwę (wielo)liniową (lub krzywych) i dzieli każdy obiekt na wiele części tak, aby żadna z nich nie przekraczała określonej maksymalnej długości.

Obsługuje opartą na danych właściwość maksymalnej długości oraz edycję w miejscu.

![obraz13](images/entries/13c8c2fedfa76ff8decbc4d7e6d683d01bab1126.png.400x300_q85_crop.webp)

Tę funkcję opracowali Nyall Dawson i Nathan Woodrow
### Funkcja: Nowy typ parametru konfiguracji uwierzytelniania
Dodano nowy typ parametru dla algorytmów przetwarzania, QgsProcessingParameterAuthConfig, umożliwiający wybór spośród dostępnych konfiguracji uwierzytelniania (oraz tworzenie nowych).

Pozwala to tworzyć algorytmy przetwarzania, które mogą w pełni korzystać z dojrzałego mechanizmu obsługi uwierzytelniania w QGIS, bez konieczności używania niezabezpieczonych parametrów tekstowych do wprowadzania przez użytkowników poufnych danych uwierzytelniających.

Wartości parametrów QgsProcessingParameterAuthConfig są odczytywane za pomocą QgsProcessingAlgorithm.parameterAsString(), która zwraca ID wybranej konfiguracji uwierzytelniania.

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ustawienia przepróbkowania i formatu w algorytmie gdaladdo
Tę funkcję opracował Alex Bruy
### Funkcja: Algorytm rastrowych statystyk strefowych
Ten algorytm oblicza statystyki wartości warstwy rastrowej w podziale na strefy zdefiniowane w innej warstwie rastrowej.

![obraz14](images/entries/014272dcac2a228f8d8cc7a1587ac9b07865bc1f.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytmy Wyodrębnij wartości Z i Wyodrębnij wartości M
Te algorytmy pozwalają użytkownikom przekształcać wartości z lub m obecne w geometriach obiektów w atrybuty warstwy.

Domyślnie wyodrębniana jest wartość z/m z pierwszego wierzchołka obiektu, ale opcjonalnie można obliczyć statystyki dla WSZYSTKICH wartości z/m z geometrii (np. średnią/minimum/maksimum/sumę/itd. wartości z).

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm podziału linii geodezyjnej na południku 180 stopni
Ten algorytm dzieli linię na wiele segmentów geodezyjnych w miejscach, w których przecina ona południk 180 stopni (±180 stopni długości geograficznej). Podział na południku 180 stopni ułatwia wyświetlanie linii w niektórych odwzorowaniach. Zwracana geometria zawsze będzie geometrią wieloczęściową.

Gdy segmenty linii w geometrii wejściowej przecinają południk 180 stopni, zostaną podzielone na dwa segmenty, a szerokość geograficzna punktu podziału zostanie wyznaczona za pomocą linii geodezyjnej łączącej punkty na obu końcach danego segmentu. Przy obliczaniu położenia tego punktu podziału zostanie użyte bieżące ustawienie elipsoidy projektu.

Jeśli geometria wejściowa zawiera wartości M lub Z, zostaną one interpolowane liniowo dla nowych wierzchołków utworzonych na południku 180 stopni.

Obsługuje również tryb edycji w miejscu.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Tryb geodezyjny dla algorytmu \"Połącz liniami (linie hub)\"
Pozwala to opcjonalnie tworzyć linie geodezyjne, które odpowiadają najkrótszej odległości między punktami wyznaczonej na elipsoidzie.

W trybie geodezyjnym można dzielić utworzone linie na południku 180 stopni (±180 stopni długości geograficznej), co może poprawić ich wyświetlanie. Dodatkowo można określić odległość między wierzchołkami. Mniejsza odległość daje gęstszą, dokładniejszą linię.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm obliczania objętości powierzchni rastra
Algorytm obliczania objętości powierzchni rastra z SAGA został przeniesiony do QGIS jako algorytm natywny. Wersja tego algorytmu z SAGA ma ograniczone zastosowanie w QGIS, ponieważ obliczona objętość pojawia się wyłącznie w danych wyjściowych terminala SAGA. Uniemożliwia to zapisanie jej do pliku lub ponowne wykorzystanie w modelu jako danych wejściowych w kolejnym kroku modelu. Dlatego algorytm został przeniesiony do QGIS jako natywny algorytm w c++. Odwzorowuje on algorytm SAGA 1:1, ale zapisuje objętość (i pole powierzchni) w raporcie HTML lub tabeli wektorowej. Dodatkowo wyniki są eksportowane jako liczbowe dane wyjściowe algorytmu, co pozwala na ich ponowne wykorzystanie w modelach.

![obraz15](images/entries/e0a8089ec0653cf5628636354ec80ef317e68565.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Przywrócenie możliwości konwersji modelu na skrypt w Pythonie
Przywrócono dostępną w wersjach 2.x możliwość bezpośredniej konwersji modelu przetwarzania na równoważny skrypt w Pythonie i dostosowano ją do API przetwarzania w wersjach 3.x.

![obraz16](images/entries/42b342e04b54d5e106ba1051b210d83af8712dd8.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [Solspec](http://solspec.io)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Opcje projektu i programu
### Funkcja: Usuwanie ustawień z zakładki Zaawansowane w ustawieniach
Ta zmiana dodaje do ustawień widocznych w zakładce \"Zaawansowane\" w oknie dialogowym ustawień nowe menu otwierane prawym przyciskiem myszy, które pozwala użytkownikom usunąć dane ustawienie (lub grupę ustawień).

![obraz17](images/entries/6b012542ef9ca282ba6f9087758f85d818dd5ec9.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Przeglądarka
### Funkcja: Dodanie opcji \"eksportuj do pliku\" dla warstw rastrowych i wektorowych w przeglądarce
Umożliwia bezpośredni eksport tych plików (np. do innego formatu, układu współrzędnych itp.) bez konieczności wcześniejszego wczytywania ich do projektu.

![obraz18](images/entries/d939594c84d7aa186fe5f18f46ed7ad0c89d8c67.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [Nyall Dawson (North Road)](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Systemowe właściwości plików/katalogów
Możesz teraz kliknąć prawym przyciskiem myszy plik lub katalog w przeglądarce i wybrać \"Właściwości pliku\" lub \"Właściwości katalogu\", aby otworzyć systemowe okno dialogowe właściwości tego pliku lub katalogu. Zapewnia to szybki dostęp do właściwości pliku lub katalogu w systemie operacyjnym, takich jak uprawnienia do pliku i ustawienia udostępniania.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Podgląd warstw i atrybutów
QGIS 3.6 przywraca możliwość podglądu warstw i ich atrybutów, znaną z dawnej samodzielnej aplikacji \"przeglądarka\" w wersji 2.18. Funkcję tę przeniesiono do wbudowanego panelu przeglądarki. Jest dostępna po kliknięciu warstwy prawym przyciskiem myszy i wybraniu \"właściwości\" (lub po kliknięciu przycisku \"włącz widżet właściwości\" na pasku narzędzi przeglądarki).

![obraz19](images/entries/5058aa9a701e417271b0cbf0869669177a7f0fe4.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Przeglądanie plików projektów QGS/QGZ w przeglądarce
Poprzednie wersje QGIS wyświetlały pliki projektów QGS/QGZ w przeglądarce, umożliwiając otwieranie ich jako nowego aktywnego projektu. W QGIS 3.6 rozszerzono tę funkcję i pliki projektów można teraz przeglądać bezpośrednio WEWNĄTRZ przeglądarki. Projekty są teraz elementami, które można rozwijać, a ich rozwinięcie pokazuje pełną strukturę grup i warstw projektu. Dowolną warstwę można następnie przeciągnąć i upuścić w bieżącym projekcie.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Bezpośrednie tworzenie plików GeoPackage i Shapefile
Kliknięcie katalogu prawym przyciskiem myszy w panelu przeglądarki wyświetla teraz menu \"Nowy\", zawierające pozycje umożliwiające utworzenie nowego pliku GeoPackage, pliku Shapefile lub podkatalogu w wybranym katalogu.

![obraz20](images/entries/2bc8475b95a8413285b3c88a9a070f02f43cf5b9.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Otwieranie terminala dla danej ścieżki
W menu kontekstowym katalogów w panelu przeglądarki dodano nową pozycję, która otwiera nowe okno terminala w danym katalogu.

W systemie Windows nowy terminal dziedziczy środowisko QGIS, dzięki czemu polecenia GDAL i skrypty Pythona korzystające z poleceń PyQGIS działają bez dodatkowej konfiguracji środowiska.

Entuzjaści terminala, radujcie się!

![obraz21](images/entries/623ef55ae3918f72faa7ec796bbac01bf5063464.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## General
### Funkcja: Usprawniona obsługa \"brakującej warstwy\" podczas wczytywania projektu
![obraz22](images/entries/8e3fbce280478d8e88cab7e24b489b783c83fc13.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [A.R.P.A. Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](http://www.itopen.it)
### Funkcja: Opcjonalne ustawienie wyłączające sprawdzanie wersji
Do pliku konfiguracyjnego ini QGIS dodano nowe ustawienie \"allowVersionCheck\". Jeśli ma wartość true (domyślną), użytkownicy mogą włączać i wyłączać sprawdzanie wersji w oknie dialogowym ustawień QGIS. Gdy to ustawienie ma wartość false, wersja nie będzie sprawdzana ORAZ użytkownicy NIE będą mieli możliwości włączenia tego sprawdzania w oknie dialogowym ustawień.

To ustawienie jest przeznaczone do instalacji w przedsiębiorstwach, w których wersjami QGIS zarządza się centralnie.

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dodanie akcji przełączania do elementów legendy warstw wektorowych
![obraz23](images/entries/f3b822b5591367b7d246fbdd5173763a1633b9ec.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
## Źródła danych
### Funkcja: Otwieranie informacji o usłudze dla warstw ArcGIS Feature Server
Warstwy ArcGIS Feature Server mają nową opcję w menu kontekstowym dostępnym pod prawym przyciskiem myszy w panelu przeglądarki. Pozwala ona użytkownikom bezpośrednio otworzyć stronę internetową z informacjami o usłudze dla wybranej warstwy.

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa binarnych obiektów blob przez dostawców OGR
Zamiast konwertować pola binarne na obcięte ciągi znaków, można teraz pobierać ich wartości w oryginalnej postaci binarnej. Pozwala to wtyczkom i skryptom korzystać z pól binarnych, na przykład wyodrębniać ich zawartość.

Ponadto można tworzyć nowe pola binarne w źródłach danych, które je obsługują.

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa znaczników rastrowych i wypełnień rastrowych ArcGIS Feature Server
Podczas wczytywania warstwy Feature Server z symbolizacją wykorzystującą znaczniki rastrowe lub wypełnienia rastrowe QGIS automatycznie przekonwertuje symbole znaczników rastrowych i wypełnień rastrowych ESRI i użyje ich jako domyślnego stylu warstwy.

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracowali Nyall Dawson, Mathieu Pellerin
### Funkcja: Obsługa etykietowania ArcGIS Feature Server
Jeśli warstwa Feature Server ma etykietowanie zdefiniowane przez serwer, te ustawienia etykietowania będą automatycznie stosowane jako domyślne podczas wczytywania warstwy do QGIS.

Tę funkcję opracował Mathieu Pellerin
### Funkcja: Obsługa pól logicznych i binarnych w warstwach tymczasowych
Warstwy w pamięci (\"tymczasowe warstwy robocze\") mogą teraz używać pól typu binarnego i logicznego (prawda/fałsz).

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa JSON w GeoPackage
Obsługa JSON umożliwia przechowywanie danych strukturalnych w pojedynczym polu w plikach GeoPackage.

Dane zapisane jako JSON można przedstawiać i edytować w
- widżetach ValueRelation z włączoną opcją wielokrotnego wyboru
- widżetach KeyValue
- widżetach listy
- lub w [widżecie QML, który obsługuje również wizualizację danych JSON](https://www.opengis.ch/2018/11/13/visualize-postgres-json-data-in-qml-widgets/)

Tę funkcję sfinansował [kanton Zug, Urząd Geoinformacji](https://geo.zg.ch/)

Tę funkcję opracował David Signer (OPENGIS.ch)
### Funkcja: Dostawca danych Postgres: zapisywanie wyboru klucza głównego
Podczas wczytywania widoku z zakładki PostgreSQL w Menedżerze źródeł danych można wybrać kolumny klucza widoku (domyślnie używana jest pierwsza kolumna, co może być błędne). Ta zmiana zapisuje wybór w ustawieniach, dzięki czemu nie trzeba go powtarzać przy kolejnych wczytaniach. Zapisany wybór jest również używany podczas wczytywania z przeglądarki.

Tę funkcję opracował Jürgen Fischer
### Funkcja: Obsługa unikalnych wartości z wielu pól w ArcGIS Feature Server
QGIS może teraz wyświetlać warstwę z Feature Server z mechanizmem renderującym skonfigurowanym według unikalnych wartości z wielu pól.

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
## QGIS Server
### Funkcja: Możliwość ustawienia ATLAS_PK w żądaniu GetPrint w celu wydrukowania arkusza lub arkuszy atlasu
Nowy parametr GetPrint przyjmuje klucz główny lub klucze główne, oddzielone przecinkami, dla których mają zostać wydrukowane arkusze atlasu,

Takie żądanie wyglądałoby następująco:

    https://yourserver.name/path/to/qgisproject?SERVICE=WMS&REQUEST=GetPrint
    &TEMPLATE=A4&FORMAT=pdf&ATLAS_PK=1,3,7
    
Można również podać gwiazdkę (\*) jako wartość ATLAS_PK, aby zażądać wszystkich obiektów atlasu. Aby chronić serwer przed żądaniami obejmującymi zbyt wiele obiektów, można określić maksymalną liczbę obiektów, których może dotyczyć pojedyncze żądanie (zobacz załączony zrzut ekranu).

Ponieważ klienci mogą nie wiedzieć, który szablon zawiera atlas i który atrybut lub które atrybuty stanowią klucz główny warstwy pokrycia, ta nowa funkcja dodaje również te informacje do odpowiedzi GetProjectSettings usługi WMS.

![obraz24](images/entries/6a4648e447531099dfd8d5e113c2a79c8420df06.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [kanton Zug, Urząd Geoinformacji](https://geo.zg.ch/)

Tę funkcję opracował Marco Hugentobler
### Funkcja: Konfiguracja macierzy kafelków WMTS
W QGIS Server 3.4 dodano API WMTS, w którym macierze kafelków są obliczane z wyjątkiem EPSG:3857 i EPSG:4326.

Ta zmiana pozwala wybrać macierze kafelków używane w projekcie oraz skonfigurować lewy górny narożnik i ostatni poziom macierzy kafelków. W przypadku EPSG:3857 i EPSG:4326 użytkownik może wybrać jedynie ostatni poziom macierzy kafelków.

Tę funkcję sfinansował Ifremer

Tę funkcję opracowała firma 3liz
### Funkcja: dodano format JSON dla żądania GetFeatureInfo usługi WMS
Dzięki tej nowej funkcji parametr FORMAT żądania GetFeatureInfo usługi WMS może przyjmować wartości \'application/json\' lub \'application/geo+json\'. W takim przypadku dokument zwracany przez serwer wygląda mniej więcej tak:

    {"type": "FeatureCollection",
        "features":[
        {
           "type":"Feature",
           "id":"testlayer",
           "geometry":
           {"type": "Point", "coordinates": [913204.9128, 5606011.4565]},
           "properties":{
               "id":3,
               "name":"three",
               "utf8nameè":"three"
           }
        }]
    }
    
Tę funkcję sfinansowała firma [Veolia](https://www.veolia.com)

Tę funkcję opracował [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Wtyczki
### Funkcja: DB Manager: dodano przyciski do wczytywania i zapisywania zewnętrznego pliku SQL
Nowe przyciski pozwalają użytkownikowi wczytywać zapytanie z zewnętrznego pliku SQL i zapisywać je w takim pliku.

![obraz25](images/entries/7d8fbe3054bd3d8b311d26d9343a20041f3fb809.png.400x300_q85_crop.webp)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Programowalność
### Funkcja: Nowa klasa QgsExifTools
Zawiera narzędzia do odczytywania geotagów z obrazów i ustawiania geotagu obrazu.

Praca z geotagami (przed pojawieniem się tej klasy!) była strasznie irytująca i żmudna oraz wymagała albo parsowania wyników narzędzi wiersza poleceń, albo korzystania z niestandardowych bibliotek Pythona, które nie są wszędzie dostępne, a użytkownikom niektórych platform często bardzo trudno je zainstalować i poprawnie uruchomić.

Dzięki tej klasie mamy stabilne metody odczytywania i ustawiania geotagów, które są powszechnie dostępne i mogą być bezpiecznie używane przez wtyczki i skrypty.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Iteracja po częściach obiektu QgsGeometry
To nowe API PyQGIS umożliwia łatwą iterację po wszystkich częściach geometrii, niezależnie od jej typu. Np.

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
      print(part.asWkt())
    
    geometry = QgsGeometry.fromWkt( 'LineString( 0 0, 10 10 )' )
    for part in geometry.parts():
      print(part.asWkt())
    
Dostępne są dwa iteratory. QgsGeometry.parts() zwraca iterator typu non-const, który umożliwia modyfikowanie części w miejscu:

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
       part.transform(ct)
    
W przypadku iteracji typu const wywołanie .const_parts() zwraca iterator typu const, który nie pozwala edytować części, ale pozwala uniknąć potencjalnie kosztownego odłączenia i sklonowania obiektu QgsGeometry

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.const_parts():
       print(part.x())
    
Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ulepszone API PyQGIS klasy QgsLineString
Do API klasy QgsLineString dodano kilka przydatnych elementów:
- len(QgsCurve) zwraca liczbę punktów krzywej
- zgłaszanie wyjątków IndexError przy wywoływaniu pointN, xAt, yAt, zAt, mAt, setXAt, setYAt, setMAt, setZAt z nieprawidłowymi indeksami wierzchołków
- Dodano obsługę pobierania wybranych wierzchołków za pomocą \[\], np. ls\[0\] zwraca QgsPoint(\...)
- Dodano obsługę ustawiania wybranych (istniejących) wierzchołków za pomocą \[\], np. ls\[1\] = QgsPoint(1,2)
- Dodano obsługę del do usuwania wierzchołków, np. del ls\[1\] usuwa drugi wierzchołek

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Ulepszenia API PyQGIS do obsługi kolekcji geometrii
Ulepszono API PyQGIS do pracy z kolekcjami geometrii:
- Wywołanie removeGeometry z nieprawidłowym indeksem zgłasza teraz wyjątek IndexError
- Wywołanie collection\[0\] zwraca pierwszą geometrię w kolekcji, collection\[1\] drugą itd. Indeksy ujemne pozwalają pobierać geometrie od końca kolekcji, więc collection\[-1\] zwraca ostatnią geometrię w kolekcji.
- Geometrie można usuwać za pomocą `del collection[1]` (usuwa drugą geometrię z kolekcji). Obsługiwane są także indeksy ujemne, pozwalające liczyć od końca kolekcji.

Ponadto można teraz łatwo iterować po geometriach w kolekcji, co pozwala pisać kod tego typu:

    gc = QgsGeometryCollection()
    gc.fromWkt('GeometryCollection( Point(1 2), Point(11 12), LineString(33 34, 44 45))')
    for part in gc:
      print(part.asWkt())
    
Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Łatwiejsze tworzenie algorytmów przetwarzania za pomocą dekoratora \@alg
Umożliwia definiowanie skryptów przetwarzania w poniższy sposób, bez konieczności implementowania własnej klasy:

from qgis.processing import alg

| \@alg(name=\"test2\", label=\"test 2\", group=\"test\", groupid=\"test\") | \@alg.input(type=alg.STRING, name=\"IN1\", label=\"In string\") | \@alg.input(type=str, name=\"IN2\", label=\"In string 1\", optional=True) | \@alg.input(type=str, name=\"IN3\", label=\"In string 2\") | \@alg.input(type=alg.SINK, name=\"SINK\", label=\"Sink it!\") | \@alg.output(type=str, name=\"OUT\", label=\"WAT\") | \@alg.output(type=alg.MAPLAYER, name=\"OUT2\", label=\"WAT\") | \@alg.output(type=alg.VECTOR_LAYER, name=\"VECTOR_LAYER\", label=\"WAT\") | def testalg(instance, parms, context, feedback, inputs): | \"\"\" | This is a test function that does stuff | \"\"\" | feedback.pushInfo(\"We got these inputs!!\") | feedback.pushInfo(inputs\[\'IN1\'\]) | feedback.pushInfo(inputs\[\'IN2\'\]) | feedback.pushInfo(inputs\[\'IN3\'\]) | return { | \"OUT2\": \"wat\" | }

Tę funkcję opracował Nathan Woodrow
### Funkcja: Blokujące (nieasynchroniczne) żądania sieciowe
Dodano nowe API PyQGIS do wykonywania BEZPIECZNYCH żądań blokujących. Jest bezpieczne wątkowo i w pełni obsługuje ustawienia serwera proxy oraz uwierzytelniania w QGIS.

    reply = QgsNetworkAccessManager.blockingGet(...)
    reply = QgsNetworkAccessManager.blockingPut(...)
    
Tego API należy używać zawsze, gdy wymagane jest blokujące żądanie sieciowe. W przeciwieństwie do implementacji opartych na QApplication::processEvents() lub tworzeniu QEventLoop ta klasa jest całkowicie bezpieczna wątkowo i można jej bez problemu używać zarówno w wątku głównym, jak i w wątkach działających w tle.

Klasa automatycznie obsługuje przekierowania.

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Własne kontrole poprawności przy eksporcie układów
Zobacz <https://north-road.com/2019/01/14/on-custom-layout-checks-in-qgis-3-6-and-how-they-can-do-your-work-for-you/>

Tę funkcję sfinansowało [SMEC/SJ](http://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: API do obliczania linii geodezyjnych
Do QgsDistanceArea dodano nowe API PyQGIS do obliczania linii geodezyjnych (najkrótszej odległości na elipsoidzie), które wykorzystuje dojrzałą bibliotekę geographiclib do obliczeń geodezyjnych.
- QgsDistanceArea.geodesicLine : oblicza linię geodezyjną między dwoma punktami
- QgsDistanceArea.latitudeGeodesicCrossesAntimeridian oblicza szerokość geograficzną, na której linia geodezyjna łącząca dwa punkty przecina południk 180 stopni
- QgsDistanceArea.splitGeometryAtAntimeridian : dzieli linię jedno- lub wieloczęściową na południku 180 stopni, wykorzystując linie geodezyjne do obliczenia dokładnego punktu podziału na tym południku

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Nowość: Nowa klasa QgsQuadrilateral
QgsRectangle nie obsługuje orientacji ani współrzędnej Z, ponieważ służy do określania zasięgu. Utworzono nową klasę QgsQuadrilateral do zarządzania poligonami o 4 wierzchołkach. Na razie obsługuje ona tylko prostokąty, ale w przyszłości będzie można dodać inne kształty.

Ta refaktoryzacja upraszcza narzędzia mapy i pozwala używać klasy QgsQuadrilateral w innych narzędziach.

Ponadto pozwoli lepiej obsługiwać współrzędną Z w prostokątach wyznaczanych przez 3 punkty. Dotychczas używana jest pierwsza wartość Z, a teraz punkty będą miały własne wartości Z, natomiast 4. punkt będzie rzutowany na płaszczyznę.

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Funkcje 3D
### Nowość: Cieniowanie terenu
Dodano nowe ustawienia pozwalające użytkownikowi wybrać sposób renderowania terenu: - cieniowanie wyłączone - kolor terenu jest określany wyłącznie na podstawie tekstury mapy - cieniowanie włączone - kolor terenu jest określany za pomocą modelu cieniowania Phonga, z uwzględnieniem tekstury mapy, wektora normalnego terenu, źródeł światła w scenie oraz kolorów składowych oświetlenia otoczenia i odbicia zwierciadlanego, a także połyskliwości materiału terenu

Opcjonalnie teren można cieniować przy użyciu wcześniej zdefiniowanego motywu mapy.

Tę funkcję opracował Martin Dobias (Lutra Consulting)
### Nowość: Konfiguracja źródeł światła w scenach map 3D
Ta funkcja dodaje sekcję do definiowania punktowych źródeł światła w scenach 3D. Obsługiwanych jest do 8 źródeł światła (ograniczenie wynikające z implementacji materiałów). Dla każdego źródła światła można ustawić położenie, natężenie, kolor i tłumienie.

Tę funkcję opracował Martin Dobias (Lutra Consulting)
### Funkcja: Moduł renderujący 3D oparty na regułach
![obraz26](images/entries/0825fbe986d774f7f2d5a0bdfdbc2487453ef49c.png.400x300_q85_crop.webp)

Ta funkcja została sfinansowana przez społeczność QGIS

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funkcja: Obsługa warstwy siatki (ścian) w 3D
Dzięki tej funkcji można używać warstwy siatki w scenie 3D,

![obraz27](images/entries/82a388b33e8fb96df43fb32b9bc5ef013be0459c.jpg.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma Lutra Consulting

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server: problem z WFS przy użyciu parametru EXP_FILTER | [#20927](https://issues.qgis.org/issues/20927) | [PR #8924](https://github.com/qgis/QGIS/pull/8924) | Zamknij |
| Pusta odpowiedź GetFeatureInfo dla tabeli potomnej w relacji w QGIS Server 3 | [#20801](https://issues.qgis.org/issues/20801) | Nie można odtworzyć w wersji 3.5 |  |
| QGIS Server: operacja WFS DescribeFeatureType nie uwzględnia parametru TYPENAME | [#20198](https://issues.qgis.org/issues/20198) | [PR #8948](https://github.com/qgis/QGIS/pull/8948) | Zamknij |
| QGIS Server 3.4: nie można zresetować pola numerycznego za pomocą operacji WFS Update | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Zamknij |
| Dostawca WFS wyświetla 0 zamiast NULL w polach liczbowych o wartości NULL | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Zamknij |
| Nie można ustawić pustego tytułu projektu OWS we właściwościach projektu | nie zgłoszono | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Zamknij |
| Relacja wartości w formularzu oparta na warstwie WFS | [#21077](https://issues.qgis.org/issues/21077) | [PR #8970](https://github.com/qgis/QGIS/pull/8970) | Zamknij |
| Rozmieszczenie przycisków w oknie dialogowym menedżera stylów w bazie danych | [#21068](https://issues.qgis.org/issues/21068) | [PR #8971](https://github.com/qgis/QGIS/pull/8971) | Zamknij |
| kalkulator rastra w narzędziach przetwarzania nie działa z rastrem ekspozycji | [#21011](https://issues.qgis.org/issues/21011) | Nie można odtworzyć w wersji 3.5 |  |
| Błąd otwierania strony KML z sieci: ten serwer nie obsługuje pobierania zakresów! | [#21091](https://issues.qgis.org/issues/21091) | [Propozycja zmian #8985](https://github.com/qgis/QGIS/pull/8985) | Zamknij |
| Nie można dodać pola wirtualnego ani zaktualizować istniejącego pola warstwy WFS za pomocą kalkulatora pól | [#21086](https://issues.qgis.org/issues/21086) | [Propozycja zmian #8990](https://github.com/qgis/QGIS/pull/8990) | Zamknij |
| Otwieranie plików Shapefile w archiwum ZIP powoduje wyświetlenie komunikatu „Nieprawidłowe źródło danych” | [#21097](https://issues.qgis.org/issues/21097) | Nie można odtworzyć w wersji 3.5 |  |
| SpatiaLite, edycja tabeli w menedżerze baz danych nie działa w gałęzi głównej. Błąd: brak takiej tabeli: pg_description | [#21151](https://issues.qgis.org/issues/21151) | [Propozycja zmian #9086](https://github.com/qgis/QGIS/pull/9086) | N/A |
| Warstwa tekstu rozdzielanego zapisuje ścieżkę bezwzględną, gdy projekt jest w trybie ścieżek względnych | [#21150](https://issues.qgis.org/issues/21150) | [Propozycja zmian #9099](https://github.com/qgis/QGIS/pull/9099) | Zamknij |
| Kalkulator pól nie wczytuje wartości z GPKG zawierającego spacje lub półpauzę (łącznik) w nazwach pól | [#21100](https://issues.qgis.org/issues/21100) | [PR #9071](https://github.com/qgis/QGIS/pull/9071) | Zamknij |
| Nie można otworzyć formularza obiektu, gdy klucz główny warstwy SpatiaLite jest utworzony jako typ tekstowy | [#21176](https://issues.qgis.org/issues/21176) | [PR \#](https://issues.qgis.org/projects/qgis/repository/revisions/7f61dc495491752fd26c7f3bad56adc1f8950e3f) | Nie (odroczono) |
| Zmiana nazwy warstwy GeoPackage w DB Manager nie aktualizuje wartości f_table_name w tabeli layer_styles ani w wyzwalaczach | [#21227](https://issues.qgis.org/issues/21227) | [PR #9164](https://github.com/qgis/QGIS/pull/9164) | Niemożliwe, ponieważ zależy to od nowej funkcji zmiany nazwy zaimplementowanej w przeglądarce |
| Właściwości warstwy \> Wczytaj styl \> Z bazy danych \> \'Inne style \...\' \> Kolumna Opis zawiera tekst nazwy, a powinna zawierać tekst opisu (jest to warstwa GeoPackage) | [#21254](https://issues.qgis.org/issues/21254) | [PR #9170](https://github.com/qgis/QGIS/pull/9170) | Zamknij |
| Komentarze w zapytaniu SQL w DB Manager powodują, że zapytanie nie działa | [#21271](https://issues.qgis.org/issues/21271) | [PR #9180](https://github.com/qgis/QGIS/pull/9180) | N/A |
| Błąd przy wielu elementach Else w stylu opartym na regułach | [#21281](https://issues.qgis.org/issues/21281) | [PR #9181](https://github.com/qgis/QGIS/pull/9181) | Zamknij |
| GetFeatureInfo nie wysyła geometrii mimo włączenia jej wysyłania w projekcie | [#21172](https://issues.qgis.org/issues/21172) | Nie można odtworzyć w wersji 3.5 | N/A |
| Awarie narzędzia sprawdzania geometrii | [#21259](https://issues.qgis.org/issues/21259) | [PR #9191](https://github.com/qgis/QGIS/pull/9191) | Zamknij |
| QGIS ulega awarii, gdy createInstance() używa niewłaściwego konstruktora w klasie pochodnej QgsProcessingAlgorithm | [#21270](https://issues.qgis.org/issues/21270) | [PR #9193](https://github.com/qgis/QGIS/pull/9193) | Zamknij |
| wklejanie obiektów jest bardzo powolne | [#21305](https://issues.qgis.org/issues/21305) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nie (odroczono) |
| Formularze atrybutów nie wyświetlają już komunikatów o ograniczeniach | [#21266](https://issues.qgis.org/issues/21266) | Zgłoszenie zamknięto jako nieprawidłowe po kilku testach i rozmowach z Giovannim Manghim | N/A |
| Dostawca OGR zwraca pusty zbiór dla uniqueValues(0) w GPKG | [#21311](https://issues.qgis.org/issues/21311) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nie (odroczono) |
| \"wartość domyślna\" nie jest stosowana podczas wklejania obiektów | [#21304](https://issues.qgis.org/issues/21304) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Nie (odroczono) |
| PostGIS: bardzo wyraźne spowolnienie podczas otwierania tabeli atrybutów, jeśli tabela ma dużą liczbę kolumn | [#21303](https://issues.qgis.org/issues/21303) | [PR #9219](https://github.com/qgis/QGIS/pull/9219) | Nie (odroczono) |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it/)
### Nowość: Poprawki błędów autorstwa Alexandra Bruya
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| GDAL buildvrt: brak ważnego parametru | [#20586](https://issues.qgis.org/issues/20586) | [PR #8927](https://github.com/qgis/QGIS/pull/8927) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| gdal:warpreproject: brak dawnego parametru \'extra\' | [#20721](https://issues.qgis.org/issues/20721) | [PR #8930](https://github.com/qgis/QGIS/pull/8930) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| Punkty wewnątrz poligonów | [#20798](https://issues.qgis.org/issues/20798) | Nie można odtworzyć w wersji 3.5 |  |
| Interpolacja IDW na warstwie punktowej csv nie działa | [#20490](https://issues.qgis.org/issues/20490) | [PR #8942](https://github.com/qgis/QGIS/pull/8942) | [PR #8947](https://github.com/qgis/QGIS/pull/8947) |
| \[Przetwarzanie\] Algorytm kalkulatora pól nie używa wybranej warstwy jako domyślnej warstwy wejściowej | [#19686](https://issues.qgis.org/issues/19686) | [PR #8945](https://github.com/qgis/QGIS/pull/8945) | [PR #8949](https://github.com/qgis/QGIS/pull/8949) |
| v.surf.rst NIE DZIAŁA W QGIS 3.2.0 BONN | [#19472](https://issues.qgis.org/issues/19472) | [PR #8959](https://github.com/qgis/QGIS/pull/8959) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/c2465fc4a66425c296ffedb491d220a3db8ba453) |
| Klasyfikacja SVM, SupportVectorMachineClassification(OpenCV)-pole wektorowe | [#20796](https://issues.qgis.org/issues/20796) | [PR #8960](https://github.com/qgis/QGIS/pull/8960) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/e0a8de477b04a6aa355d934c25ba37257bc63584) |
| Algorytm „Agreguj” GDAL/OGR nie działa prawidłowo z warstwami punktowymi/wielopunktowymi | [#20025](https://issues.qgis.org/issues/20025) | [PR #8972](https://github.com/qgis/QGIS/pull/8972) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Narzędzie „Utwórz wirtualną warstwę wektorową”: utworzony plik nie wczytuje się prawidłowo | [#14374](https://issues.qgis.org/issues/14374) | Nie można odtworzyć w wersji 3.5 |  |
| Algorytm \"Konwertuj mapę na raster\" nie eksportuje z przezroczystym tłem mimo takiej opcji | [#19866](https://issues.qgis.org/issues/19866) | [PR #8965](https://github.com/qgis/QGIS/pull/8965) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| \[GUI\] Wyłącz narzędzia edycji, gdy nie ma wybranej/dostępnej warstwy ani wybranej warstwy w trybie edycji | [#18141](https://issues.qgis.org/issues/18141) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| \"Dodaj prostokąt z 3 punktów\" jest włączone w nowym projekcie | [#20333](https://issues.qgis.org/issues/20333) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| Algorytm przetwarzania v.buffer nie działa przy użyciu opcji \"Nazwa kolumny z odległościami buforowania\". | [#19377](https://issues.qgis.org/issues/19377) | [PR #8973](https://github.com/qgis/QGIS/pull/8973) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Problem z adresami URL wykluczanymi w ustawieniach sieci | [#20933](https://issues.qgis.org/issues/20933) | [PR #8995](https://github.com/qgis/QGIS/pull/8995) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Obcięte miejsca dziesiętne w rozmiarze piksela zbioru danych rastrowych | [#21023](https://issues.qgis.org/issues/21023) | [PR #8996](https://github.com/qgis/QGIS/pull/8996) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Właściwości stylu i etykiet osadzonej warstwy można modyfikować w panelu stylizacji warstw | [#16339](https://issues.qgis.org/issues/16339) | [PR #9006](https://github.com/qgis/QGIS/pull/9006) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| przetwarzanie: \"domyślne rozszerzenie wyjściowej warstwy wektorowej\" nie jest uwzględniane przez niektóre narzędzia | [#20557](https://issues.qgis.org/issues/20557) | [PR #8997](https://github.com/qgis/QGIS/pull/8997) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Nie można zatrzymać wykonywania algorytmu GDAL | [#20441](https://issues.qgis.org/issues/20441) | [PR #9026](https://github.com/qgis/QGIS/pull/9026) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Dodaj opcję sterowania eksportem obiektów bez kategorii w algorytmach GRASS w module Przetwarzanie | nie zgłoszono | [PR #9003](https://github.com/qgis/QGIS/pull/9003) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Przetwarzanie: narzędzia v.net (GRASS) zwracają puste wyniki | [#19904](https://issues.qgis.org/issues/19904) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Wynik HTML z sekwencją dla v.net.salesman | [#21142](https://issues.qgis.org/issues/21142) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Wykonanie algorytmów v.net.report i v.net.nreport nie powiodło się | nie zgłoszono | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Nie można dodać WCS – nieprawidłowe żądanie WCS | [#21045](https://issues.qgis.org/issues/21045) | [PR #9005](https://github.com/qgis/QGIS/pull/9005) | [PR #9098](https://github.com/qgis/QGIS/pull/9098) |
| Żądania API GeoNode wymagają bardziej niezawodnego parsowania numeru wersji podrzędnej | [#21093](https://issues.qgis.org/issues/21093) | [PR #9117](https://github.com/qgis/QGIS/pull/9117) | [PR #9141](https://github.com/qgis/QGIS/pull/9141) |
| Pola wyboru + ustawianie flag w Pythonie w systemie Ubuntu | [#20910](https://issues.qgis.org/issues/20910) | Nie można odtworzyć w wersji 3.5 |  |
| SAGA openCV i narzędzia przetwarzania | [#19540](https://issues.qgis.org/issues/19540) | Nie można odtworzyć w wersji 3.5 |  |
| Błąd kopiowania rekordów między tabelami | [#21154](https://issues.qgis.org/issues/21154) | [PR #9065](https://github.com/qgis/QGIS/pull/9065) | [PR #9185](https://github.com/qgis/QGIS/pull/9185) |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował Alexander Bruy
### Funkcja: Poprawki błędów autorstwa Jürgena Fischera
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Tabela atrybutów nie pozwala wprowadzić litery \'N\' | [#21019](https://issues.qgis.org/issues/21019) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/99904f1f5e7b86a92f3ff50132fd89750fe858e7) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3d4c6c4e3f3f270d46a419787eb20bd02f8e16d3) |
| Edycja widoku Oracle Spatial w QGIS | [#20109](https://issues.qgis.org/issues/20109) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/855b3b4e26377647de5c5f9d38485f9f00bc9257) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/1b6329c3c03a07e46d9b1c53ccd7bc3b42b3b247) |
| Brak kodowania CP949 (koreańskiego) w menu eksportu projektu do DXF | [#20838](https://issues.qgis.org/issues/20838) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/4e74c8b5480ac28aabc3c0b3eba2609d1a762e8a) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/c7a6b773f2a557b4f2082d0ef114edcd043def74) |
| Obsługa WEBP dla rastrów GeoPackage | [#21083](https://issues.qgis.org/issues/21083) |  |  |
| Algorytmy GRASS nie działają z poziomu panelu algorytmów przetwarzania (problem z katalogiem grass-7.7.svn) | [#21114](https://issues.qgis.org/issues/21114) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/febbc4f0b9e6f1e1c74c18bcb117148d6587ff87) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3221b1c83fc00d4f292b2b767a27e4bfcef0f88b) |
| Poprawka w pomocy funkcji substr | [#21192](https://issues.qgis.org/issues/21192) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/2bed7ab0018696dba76d2c8053d22633a271486e) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/eb8e36c27dad5413936218893393031e7d0a9915) |
| \[OSGeo4W\] wprowadzone wraz z spatialindex 1.9 | poprawka w spatialindex | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/29d44964529defd0aac94c89e747eee095a89f3a) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/af723c4942427fdce5b935560abd242c5c90ef0a) |
| OSGeo4W: poprawka do b6293f23c8c | [#21210](https://issues.qgis.org/issues/21210) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/eea4eda6a35f1a06f84f198249b51b169144c46f) |  |
| Rozwijanie ZipItem na pierwszym planie | [#21268](https://issues.qgis.org/issues/21268) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/407adc761ebe224a2d72df65551cdcf2addf1735) |  |
| Import dwg: wykrywanie błędnej interpretacji splajnów | [#20392](https://issues.qgis.org/issues/20392) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3aa2d9ff9bc673a6c11456524bb7bfb6532556a7) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Import dwg: obsługa kodowania dxf | [#15999](https://issues.qgis.org/issues/15999) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/e1562a7f1339952be186e924bf96241ce2d826bd) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Import dwg: wymuszanie ciągłości polilinii i kreskowań/pierścieni | [#21330](https://issues.qgis.org/issues/21330) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/b8c727f1d293b64d80c6d1cf29107e0477af3d42) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Import dwg/dxf: naprawa obsługi kąta i wyrównania obiektów (m)text | [#21330](https://issues.qgis.org/issues/21330) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/92e7faab665d1853191227c8aeb6c13a04c43537) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| import DWG: naprawiono błąd powodujący wyjątek | [#21177](https://issues.qgis.org/issues/21177) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/355deb5905861f263ae7bb03d2bc6fcea4ce5096) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| import DWG: dodano obsługę zagnieżdżonych bloków | [#20392](https://issues.qgis.org/issues/20392) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/d84c34e0b0ca3586543604a600f939c9024ca99a) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| import DWG: obsługa błędnej interpretacji kreskowania | [#20392](https://issues.qgis.org/issues/20392) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/fd15c3e5b6253c2898dd23dd561121ac1874396c) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| eksport DXF: naprawiono skalowanie SVG | brak zgłoszenia w Redmine | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/4b55dbef0b60349c74e40d9fd0109f33bca19510) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/23c01de492546e119d5c1c98f97694f470dbd817) |
| eksport DXF: poprawiono zapis zamkniętych polilinii 3D | [#20242](https://issues.qgis.org/issues/20242) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/56ec47328b9e24951b51c00144221c95f88c6c83) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/db823175cf5c89bc066621e34a8d922c2f80eb87) |
| eksport dxf: nie etykietuj niewidocznych obiektów | [#19604](https://issues.qgis.org/issues/19604) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/c389fad1ad0396cf9914dedc8d2e9a9c303cd8f8) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/87c9e18e5677d0d6e2c43d7ecb36afab84ff31fb) |
| obsługa szerokości polilinii i ogólnej szerokości linii | [#21330](https://issues.qgis.org/issues/21330) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/6bf2d9d4500977c65630add31bb2246f063e20e8) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/c10969e562eda37c0cb78d3ec6db4c1cd68b1106) |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Opracowanie tej funkcji: [Jürgen Fischer](https://www.norbit.de/)
### Funkcja: Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Awaria podczas dodawania istniejącego pola do warstwy wektorowej | [#18954](https://issues.qgis.org/issues/18954) | [PR #8982](https://github.com/qgis/QGIS/pull/8982) | [PR #9042](https://github.com/qgis/QGIS/pull/9042) |
| Paski kolorów w interfejsie wyboru koloru są renderowane z przeplatającymi się prążkami \[MAC\] | [#15984](https://issues.qgis.org/issues/15984) | [PR #9009](https://github.com/qgis/QGIS/pull/9009) | [PR #9020](https://github.com/qgis/QGIS/pull/9020) |
| Nie można zmienić nazwy stylu warstwy w panelu stylizacji | [#17652](https://issues.qgis.org/issues/17652) | [PR #9021](https://github.com/qgis/QGIS/pull/9021) | [PR #9041](https://github.com/qgis/QGIS/pull/9041) |
| Tabele ods nie są poprawnie wczytywane w QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | w projekcie nadrzędnym: <https://github.com/OSGeo/gdal/issues/1243> |  |
| Awaria QGIS 3.4.2 przy wywołaniu QgsApplication.initQgis() na komputerze Mac | [#20712](https://issues.qgis.org/issues/20712) | Nie można odtworzyć w wersji 3.5 |  |
| QGIS zawiesza się w systemie MacOS 10.14 po uruchomieniu przez Launch Services (działa poprawnie po uruchomieniu z terminala) | [#20381](https://issues.qgis.org/issues/20381) | przyczyną jest Qt 5.11 użyte w oficjalnym pakiecie dla MacOS. Pakiety trzeba utworzyć ponownie z użyciem Qt 5.12 |  |
| GeoTIFF z 32-bitowymi danymi zmiennoprzecinkowymi wyświetlany na czarno. Działał w 2.18 i 3.0 - nie działa w 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [PR #9035](https://github.com/qgis/QGIS/pull/9035) | [PR #9056](https://github.com/qgis/QGIS/pull/9056) |
| Błąd Pythona podczas uruchamiania narzędzi GRASS 7.6 w module przetwarzania w systemie mac OS | [#21269](https://issues.qgis.org/issues/21269) | problem w oficjalnym pakiecie dla MacOS, obejście/rozwiązanie zaproponowano w komentarzu |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Powtarzalna awaria QGIS 3.4 w stanie bezczynności | [#20581](https://issues.qgis.org/issues/20581) | [PR #8988](https://github.com/qgis/QGIS/pull/8988) i [PR #9019](https://github.com/qgis/QGIS/pull/9019) | [PR #9027](https://github.com/qgis/QGIS/pull/9027) i [bezpośrednie zatwierdzenie zmian](https://github.com/qgis/QGIS/commit/9ea7f1efa44c47d4070a1623b18059014e658017) |
| Awaria w processing\....qgis:snapgeometries | [#18497](https://issues.qgis.org/issues/18497) | [PR #8966](https://github.com/qgis/QGIS/pull/8966) | [PR #9010](https://github.com/qgis/QGIS/pull/9010) |
| Awarie QgsExternalResourceWidgetWrapper | [#20140](https://issues.qgis.org/issues/20140) | Duplikat |  |
| Awaria podczas edycji danych wektorowych w układzie współrzędnych 4326, przeliczanych na układ współrzędnych 3857 | [#19579](https://issues.qgis.org/issues/19579) | [zaproponował PR do libspatialindex](https://github.com/libspatialindex/libspatialindex/pull/126) |  |
| Dodawanie nowych obiektów w PostGIS nie działa, gdy pojawia się okno atrybutów | [#20523](https://issues.qgis.org/issues/20523) | U mnie działa |  |
| Nie można usunąć ograniczenia ustawionego dla pola po jego zapisaniu | [#20516](https://issues.qgis.org/issues/20516) | [PR #9032](https://github.com/qgis/QGIS/pull/9032) | [PR #9229](https://github.com/qgis/QGIS/pull/9229) |
| QGIS 3.5 nieprawidłowo wczytuje lub zapisuje tablice wielowymiarowe z warstw PostGIS | [#20872](https://issues.qgis.org/issues/20872) | [PR #9048](https://github.com/qgis/QGIS/pull/9048) | Do zrobienia |
| Problem z odświeżaniem tabeli atrybutów podczas usuwania obiektów z pliku Shapefile | [#18421](https://issues.qgis.org/issues/18421) | [PR #9152](https://github.com/qgis/QGIS/pull/9152) | [PR #9214](https://github.com/qgis/QGIS/pull/9214) |
| Problem z featureid w QgsVectorLayer ze SpatiaLite | [#20633](https://issues.qgis.org/issues/20633) | Działa w gałęziach 3.5 i 3.4 (nie w wersji 3.4.4) |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Podpowiedź przyciągania nie działa, gdy narzędzie zaawansowanej digitalizacji jest aktywne | [#18441](https://issues.qgis.org/issues/18441) | Nie można odtworzyć w wersji 3.5 |  |
| Usuń stare ustawienia znaczników wierzchołków | [#17366](https://issues.qgis.org/issues/17366) | Działa zgodnie z założeniami |  |
| Ustawienia przyciągania w metrach zaokrąglane do liczb całkowitych | [#20829](https://issues.qgis.org/issues/20829) | [PR #9168](https://github.com/qgis/QGIS/pull/9168) |  |
| Dodaj możliwość zwracania pliku shp, jeśli ogr nie został skompilowany z obsługą GPKG | nie zgłoszono | [PR #9037](https://github.com/qgis/QGIS/pull/9037) |  |
| napraw qgsRound dla liczb ujemnych | [#20861](https://issues.qgis.org/issues/20861) | [PR #9030](https://github.com/qgis/QGIS/pull/9030) i [PR #9025](https://github.com/qgis/QGIS/pull/9025) |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Victora Olayi
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| algorytm tworzenia siatki: problem z punktem odniesienia przy obliczaniu współrzędnych Y | [#20966](https://issues.qgis.org/issues/20966) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/e3516ab1b46137db36f3b7dbf4e4f2ee2df1eb70) |  |
| Błąd w modelarzu przetwarzania | [#20609](https://issues.qgis.org/issues/20609) | Problem już nie występuje. Nie można go odtworzyć. Zgłoszenie zostało zamknięte przez osobę, która je utworzyła |  |
| Nie zezwalaj na używanie plików jako danych wejściowych dla tabel lub warstw wektorowych, jeśli występują pola zależne | [#21055](https://issues.qgis.org/issues/21055) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/6eaa511eed775ce36328a3e1465c32dfb82507aa) |  |
| Dezaktywacja/odinstalowanie wtyczki powoduje błąd Pythona przy próbie edycji modelu przetwarzania | [#19607](https://issues.qgis.org/issues/19607) | [PR #8957](https://github.com/qgis/QGIS/pull/8957) |  |
| Selektor DB PostGIS dla danych wyjściowych nie wyświetla schematów w wybranej DB | [#21099](https://issues.qgis.org/issues/21099) | [PR #9004](https://github.com/qgis/QGIS/pull/9004) |  |
| Regresja: wynikom modeli przetwarzania nie są przypisywane określone style | [#20573](https://issues.qgis.org/issues/20573) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/eb47288fac06692748c7017f6f125a1fc66e9561) |  |
| QGIS3: SagaUtils.py nie działa, gdy polecenie zawiera znaki spoza alfabetu łacińskiego | [#18617](https://issues.qgis.org/issues/18617) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[przetwarzanie\] Nieprawidłowa obsługa ustawień regionalnych w ścieżce wyniku | [#19351](https://issues.qgis.org/issues/19351) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[przetwarzanie\] Algorytmy SAGA nie mogą tworzyć wyników w formacie innym niż shp | [#21089](https://issues.qgis.org/issues/21089) | [PR #9002](https://github.com/qgis/QGIS/pull/9002) |  |
| Selektor zasięgu wyświetla warstwy bez komponentu przestrzennego (tabele bez geometrii) | [#21129](https://issues.qgis.org/issues/21129) | [PR #9034](https://github.com/qgis/QGIS/pull/9034) (zaktualizowany przez Nyalla w [PR #9038](https://github.com/qgis/QGIS/pull/9038)) |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował Victor Olaya
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| GeoTIFF z 32-bitowymi danymi zmiennoprzecinkowymi wyświetlany na czarno. Działał w 2.18 i 3.0 - nie działa w 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [Commit w głównej gałęzi GDAL](https://github.com/OSGeo/gdal/commit/e261b7ff4fa15e762f7f3a73ff3dbc965181d991) i [commit w GDAL 2.4](https://github.com/OSGeo/gdal/commit/0a3d241f96e83b86073efc86b51376c7cd5f6e4f) | - |
| Tabele ods nie są poprawnie wczytywane w QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | [Commit w głównej gałęzi GDAL](https://github.com/OSGeo/gdal/commit/ee6278f8dd1be7064db87be87fe31fa8943730ec) i [commit w GDAL 2.4](https://github.com/OSGeo/gdal/commit/4e84cd44868e3b91def41057b7adf28767b4c273) | - |
| atrybuty w tabeli atrybutów nie odpowiadają atrybutowi w wynikach identyfikacji/etykietach dla warstwy WFS | [#20865](https://issues.qgis.org/issues/20865) | [PR #9105](https://github.com/qgis/QGIS/pull/9105) | [PR #9113](https://github.com/qgis/QGIS/pull/9113) |
| Błąd wczytywania KML | [#20173](https://issues.qgis.org/issues/20173) | [Commit w głównej gałęzi GDAL](https://github.com/OSGeo/gdal/commit/467b088edd18f90744bccac9ff6d83a6a5d92d93) i [w GDAL 2.4](https://github.com/OSGeo/gdal/commit/ec4bd32cd591b672274383f7c06da1d58a2a3500) | - |
| „Powiększ do warstwy” nie reaguje na filtrowaną warstwę WFS | [#20742](https://issues.qgis.org/issues/20742) | [PR #9118](https://github.com/qgis/QGIS/pull/9118) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/8834ec78207c091175cb0f48b518b6d2988f337d) |
| Czas przetwarzania GeoJSON 10 razy dłuższy w wersji 3.4 | [#21085](https://issues.qgis.org/issues/21085) | [Zatwierdzenie w głównej gałęzi GDAL](https://github.com/OSGeo/gdal/commit/bd668db37eb6f176226ebbe7efe34cfac86a3cf6a) i [zatwierdzenie w GDAL 2.4](https://github.com/OSGeo/gdal/commit/d6c38adfa28f75da0630f3e3ac26dbb501fc361e) |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Martina Dobiasa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[narzędzie wierzchołków\] Naprawa problemu umożliwiającego edycję ukrytych warstw | [#18434](https://issues.qgis.org/issues/18434) | [PR #8992](https://github.com/qgis/QGIS/pull/8992) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/2ad47198c446a1f541dca195439bb432da0dce6a) |
| \[narzędzie wierzchołków\] Naprawa dodawania wierzchołka do pierwszego segmentu poligonu | [#20774](https://issues.qgis.org/issues/20774) | [PR #9024](https://github.com/qgis/QGIS/pull/9024) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/4423caff0994de64185fcc7b3acb5058ca047c14) |
| \[narzędzie wierzchołków\] Mylący komunikat przy usuwaniu wszystkich węzłów pierścienia lub części | [#17754](https://issues.qgis.org/issues/17754) | nie naprawiono! wymaga dość złożonej poprawki |  |
| \[narzędzie wierzchołków\] Usprawnienia zachowania przy kliknięciu prawym przyciskiem myszy w celu wskazania zablokowanego obiektu | N/A | [PR #9052](https://github.com/qgis/QGIS/pull/9052) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[narzędzie wierzchołków\] kliknij prawym przyciskiem myszy, aby cyklicznie przełączać się między edytowalnymi obiektami | N/A | [PR #9087](https://github.com/qgis/QGIS/pull/9087) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[narzędzie wierzchołków\] różne drobne usprawnienia zwiększające wygodę obsługi | N/A | [PR #9116](https://github.com/qgis/QGIS/pull/9116) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[narzędzie wierzchołków\] dwie kolejne poprawki zwiększające wygodę obsługi | N/A | [PR #9130](https://github.com/qgis/QGIS/pull/9130) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[narzędzie wierzchołków\] Kilka kolejnych usprawnień zwiększających wygodę obsługi | [#21283](https://issues.qgis.org/issues/21283) | [PR #9222](https://github.com/qgis/QGIS/pull/9222) | [PR #9227](https://github.com/qgis/QGIS/pull/9227) |

Tę funkcję sfinansowała [niemiecka grupa użytkowników QGIS](https://www.qgis.de/)

Tę funkcję opracował [Martin Dobias](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[postgis\] Naprawiono tworzenie nowych warstw o krzywoliniowym typie geometrii z włączoną obsługą Z/M | N/A | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/07746dbc0e5b34e31e85e944fc6f53113721a696) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/a61abe5bb3b4c1b633f2f76b69a7f274abeb33d3) |
| \[sklasyfikowany\] Naprawiono wyświetlanie pustych warstw podczas korzystania ze sklasyfikowanego modułu renderującego | [#21188](https://issues.qgis.org/issues/21188) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/7714bfbfbe6acec1c193365a173c822cb72c4361) | N/A |
| Naprawiono błąd powodujący, że po przeciągnięciu i upuszczeniu warstw wektorowych w oknie QGIS zawsze wyświetlał się komunikat o nieprawidłowym źródle danych | N/A | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/a1d8d9ae5d8ff5130e3ccd179617b1e9c0bf4062) | N/A |
| \[przetwarzanie\] Algorytm buforowania powinien zawsze eksportować warstwy wielopoligonowe | [#21191](https://issues.qgis.org/issues/21191) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/f22f182bcfd7b7f5b5d8f782f3df08ee9d705115) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/f4866402f7ecf759598e652d5d640dd1fdc48c50) |
| \[przetwarzanie\]\[gdal\] Naprawiono błąd powodujący ignorowanie nazwy pola podczas poligonizacji | N/A | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/06d5b996bfc37f2877ecbf708af608952420ed45) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/ae21d07d4b082ede7b56941aaa1ce57fad8cdb9a) |
| \[przetwarzanie\] Umożliwiono poprawne ustawianie parametrów macierzowych dla algorytmów potomnych modelu | [#20914](https://issues.qgis.org/issues/20914) | [Bezpośredni commit](https://github.com/qgis/QGIS/commit/eeff02fc14b96a6d3f95ac2122d1d82654dcf268) | [Bezpośrednia zmiana](https://github.com/qgis/QGIS/commit/d5900557bdb25f4e285638bf1de85f43430ba15d) |
| \[przetwarzanie\]\[gdal\] Zapewnij, aby algorytmy GDAL zwracały POPRAWNĄ wygenerowaną nazwę pliku wyjściowego | N/A | [Bezpośrednia zmiana](https://github.com/qgis/QGIS/commit/c93775f6b177ab2f64bd347c9a6f78896cee78dd) | [Bezpośrednia zmiana](https://github.com/qgis/QGIS/commit/93c135f97cad06a1ff703ae1839397f14cb82b3d) |
| \[przetwarzanie\]\[gdal\] Napraw błędną definicję parametru extra_param w gdal_warp | N/A | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/f54f5a4fe70792f4d7ea376e28edad88c4d35d4a) | N/A |
| Umożliwiono dokładne obliczanie rozmiarów symboli przy różnych jednostkach warstw symbolu | [#21143](https://issues.qgis.org/issues/21143) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/867e39947b3f24d0b7714cd44e28126b61769340) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/33987fa5505ebc4cb9d83c195c49e5938f7c1f73) |
| Naprawiono zawieszanie się programu przy żądaniu danych uwierzytelniających WMS | [#20826](https://issues.qgis.org/issues/20826) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/c9e761649820f8444a41da5e18850061b207c09c) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/ad6e1566a70d4f1a9d959a4de9f18bcae9dbd566) |
| Naprawiono różne zakleszczenia i awarie podczas obsługi żądań sieciowych, zwłaszcza przy błędach SSL lub przekroczeniu limitu czasu | Wiele | Wiele | Nie dotyczy \-- zbyt duża ingerencja |
| \[przetwarzanie\]\[saga\] Naprawiono definicję algorytmu regresji wielorakiej dla punktów/siatek | [#21146](https://issues.qgis.org/issues/21146) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/4f8e2317d796881f942bbc6bdcbe60f3470f48fe) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/1916a7fd7ae4a3d5bb767bde76f3042dfd0a7474) |
| \[przetwarzanie\] Nie wyświetlaj warstw bez geometrii w selektorze zasięgu | [#21129](https://issues.qgis.org/issues/21129) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/5bfec27938ff95cd65c1cf5b88cc13ce26ca1d5d) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/06ee13263d842ea0d7e188107cb9033893b6c75f) |
| \[układy\] Dodano pole wyboru umożliwiające wyłączenie kafelkowania rastrów przy eksporcie do PDF/SVG | [#19500](https://issues.qgis.org/issues/19500) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/60b8d05278cd8133e1c06108ba875960d56e90e5) | Nie dotyczy \-- zbyt duża ingerencja |
| Naprawiono błąd, przez który puste ciągi znaków na liście wykluczeń serwera proxy powodowały pomijanie tego serwera dla WSZYSTKICH hostów | [#20213](https://issues.qgis.org/issues/20213) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/cf1cf0fe455a42edf6db4ab9fa07c1ad641b16cb) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/34625110327c5bec4969c2a42cfa8c210bd3b630) |
| Zapobieżono oznaczaniu projektu jako zmodyfikowanego tuż po jego otwarciu | N/A | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/394e5d8d76480c1235c49e46d52f5f4a277cf824) | N/A |
| Naprawiono błąd powodujący utratę projektu podczas zapisywania w formacie QGZ, gdy ścieżka zawiera znaki spoza ASCII | [#19567](https://issues.qgis.org/issues/19567) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/7d7462c33334a501167813d720fb2589d3c579ec) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/bfef851b1ca98a2c45117a2b1f911f7f1b7155b1) |
| Naprawiono obliczanie właściwości definiowanych danymi dla podsymboli zagnieżdżonych w podsymbolach | [#18384](https://issues.qgis.org/issues/18384) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/9cf2ff31d86e6b7671aaca137a60a7b7a975ef62) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/7e25cea7e939248c8816d2739ccd44a31c606f11) |
| Naprawiono błąd, przez który algorytm najkrótszej drogi mógł \"iść na skróty\" podczas korzystania z sieci we współrzędnych geograficznych | [#20997](https://issues.qgis.org/issues/20997) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/e75a88825665e7bb43c6c3cd1b2c22037cd29784) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/a3428e5f92b8b98cc753de0e9366f36e7ecc018e) |
| Naprawiono błąd, przez który zadanie wczytywania projektu nigdy się nie kończyło, gdy projekt zawierał osadzone warstwy | [#21012](https://issues.qgis.org/issues/21012) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/7ad4b05112af0c35bd9a8e0526e8823a6b695335) | [Bezpośrednie zatwierdzenie](https://github.com/qgis/QGIS/commit/6584fb295aed03c3167d056e1bac59a808a1abb5) |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)
### Nowość: Poprawki błędów autorstwa Hugona Merciera
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.4.1 ulega awarii podczas wywoływania metod obiektu | [#20752](https://issues.qgis.org/issues/20752) | zamknięte |  |
| Nieprawidłowe żądanie rozmiaru dla rastra z georeferencją | [#8272](https://issues.qgis.org/issues/8272) | Nie można już odtworzyć w wersji 3.5 |  |
| Postgresql: puste SAVEPOINTS | http://issues.qgis.org/issues/17535 | już nie dotyczy |  |
| Widżet zakresu nie uwzględnia wartości domyślnej w kolumnie z ograniczeniem NOT NULL | [#20831](https://issues.qgis.org/issues/20831) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) i [PR #9033](https://github.com/qgis/QGIS/pull/9033) |  |
| Widżet zakresu zwraca wartość NULL w formularzu/tabeli atrybutów | [#21125](https://issues.qgis.org/issues/21125) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| QGIS 3.4.1: zaawansowana edycja i przyciąganie blokują QGIS | [#20568](https://issues.qgis.org/issues/20568) | zamknięte |  |
| Znaczniki wierzchołków nie są wyświetlane prawidłowo dla obiektów typu MultiPolygon | [#19909](https://issues.qgis.org/issues/19909) | [PR #9036](https://github.com/qgis/QGIS/pull/9036) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Kontrolki kaskadowe w formularzach | [#11264](https://issues.qgis.org/issues/11264) | wstępna ocena, zamknięte |  |
| Nieprawidłowa wartość \$length w wyrażeniach | [#19355](https://issues.qgis.org/issues/19355) | [PR #9063](https://github.com/qgis/QGIS/pull/9063) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Hugo Mercier](https://oslandia.com/)

{{<content-end >}}
