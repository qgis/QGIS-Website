---
HasBanner: false
draft: false
releaseDate: '2019-06-21'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.8
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.8{#changelog38 }
![obraz1](images/projects/403e44c7e958cff5d07a1eaf12af76ade88c564d.png)

Data wydania: 2019-06-21

QGIS 3.8 przynosi obszerną listę zmian i wiele udoskonaleń istniejących funkcji — najważniejsze z nich postaramy się tutaj przedstawić. Jak zawsze przypominamy, że QGIS jest projektem otwartego oprogramowania. Jeśli masz taką możliwość, rozważ wsparcie naszej pracy darowizną, sponsoringiem lub wkładem w dokumentację kodu, stronę internetową i tak dalej.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyj na qgis.org i dołącz do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualny wykaz darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej [liście darczyńców]({{< ref "/funding/donate/donors.md" >}}). Jeśli chcesz zostać oficjalnym członkiem wspierającym, szczegóły znajdziesz na [naszej stronie członków wspierających]({{< ref "/funding/membership.md" >}}). Wsparcie QGIS pomaga nam finansować spotkania programistów odbywające się co sześć miesięcy, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych członków wspierających zamieszczamy poniżej — serdecznie dziękujemy wszystkim, którzy nas wspierają!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Narzędzia mapy
### Nowość: Wymuszanie pomiarów kartezjańskich przy pomiarze odległości i powierzchni
W wersji 3.8 dodaliśmy do narzędzia pomiarowego opcję wymuszającą pomiary kartezjańskie przy pomiarze odległości lub pola powierzchni. Wcześniej narzędzia pomiarowe zawsze obliczały pola powierzchni i odległości metodami elipsoidalnymi/geodezyjnymi, ale w niektórych sytuacjach jest to niepożądane i użytkownicy potrzebują zamiast tego obliczeń czysto kartezjańskich.

![obraz2](images/entries/e912304d18194a43111a2f054b7f1dba931985d4.webp)

Tę funkcję sfinansowała [Oslandia](https://oslandia.com)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://oslandia.com)
## Interfejs użytkownika
### Funkcja: Przycisk zapisu do szablonu
Choć QGIS obsługuje szablony projektów od wielu lat, w wersji 3.8 ulepszyliśmy tę funkcję i znacznie ułatwiliśmy użytkownikom tworzenie nowych szablonów. Teraz użytkownicy mogą utworzyć nowy szablon na podstawie bieżącego projektu, wybierając \"Zapisz do -\> Szablony\" z menu \"Projekt\".

![obraz3](images/entries/8a99e041656f5d3d1fa504636aa36b0046efe532.webp)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funkcja: Ulepszone działanie polecenia \"Powiększ do rozdzielczości natywnej\"
Ulepszyliśmy polecenie \"Powiększ do rozdzielczości natywnej\", dzięki czemu działa teraz poprawnie z warstwami kafelkowymi (np. WMTS/XYZ/ArcGIS MapServer), powiększając mapę do najbliższej natywnej rozdzielczości kafelków. Dodatkowo dostosowaliśmy renderowanie kafelków tak, aby mapa wyświetlana w natywnej rozdzielczości kafelków była renderowana z dokładnością co do piksela. Rezultat: wyjątkowo ostry obraz mapy przy korzystaniu z kafelkowych źródeł warstw!

![obraz4](images/entries/61f13b52d685dcd67c7c9cc8dbb6daa269ed096a.webp)
### Funkcja: Przeciąganie i upuszczanie warstw w widżetach wyboru warstwy mapy
Aby ułatwić pracę z dużymi projektami QGIS, dodaliśmy możliwość przeciągania i upuszczania warstw bezpośrednio z drzewa warstw projektu do dowolnego widżetu wymagającego wyboru warstwy mapy (np. w algorytmach przetwarzania). W złożonych projektach znalezienie warstwy w drzewie warstw i przeciągnięcie jej jest znacznie łatwiejsze niż wybieranie jej z płaskiej listy w polu kombi widżetu warstwy mapy!

Dodatkowo w algorytmach przetwarzania można przeciągać warstwy bezpośrednio z panelu przeglądarki do pól wyboru warstw wejściowych.

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Styl
### Funkcja: Wieloznakowe ciągi dla znaczników czcionkowych
QGIS od dawna umożliwia renderowanie punktów za pomocą znaczników opartych na znakach czcionki, ale w wersji 3.8 rozbudowaliśmy tę funkcję i teraz można renderować wieloznakowe ciągi! A ponieważ zawsze staramy się, by interfejs QGIS był jak najbardziej przyjazny dla użytkownika i przyjemny w obsłudze, przy okazji wprowadziliśmy też poprawki w interfejsie znaczników czcionkowych i usunęliśmy szereg irytujących problemów z interfejsem graficznym występujących w poprzednich wersjach.

![obraz5](images/entries/a0f55caed98366ae6eaa0e413d425259aa613b9b.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Współczynnik odległości etykiet przy przesunięciu punktów
Kolejną nowością wśród funkcji symbolizacji dodanych w wersji 3.8 jest ustawienie współczynnika odległości etykiet dla znaczników w trybie przesunięcia punktów. Opcja ta pozwala umieszczać etykiety przesuniętych znaczników w odległości opartej na rzeczywistej długości przekątnej znacznika zamiast w stałej odległości.

![obraz6](images/entries/7be374a464bde6d79745c1fedfc6075886f09b31.webp)

Tę funkcję opracował henrik
### Funkcja: Typ symbolu „Linia kreskowana”
QGIS kocha kartografię, a my wiemy, że uwielbiacie tworzyć piękne mapy! Dlatego dodaliśmy zupełnie nową opcję symbolizacji linii: „Linie kreskowane”. Ten typ symbolu liniowego ma odwzorowywać typ warstwy symbolu Hash Line z ArcGIS i umożliwia rysowanie powtarzających się odcinków wzdłuż obiektu (każdy odcinek jest renderowany za pomocą podrzędnego symbolu liniowego).

Wszystkie ustawienia dostępne dla istniejącej warstwy symbolu „Linia znaczników” są również dostępne dla linii kreskowanych — np. pierwszy/ostatni wierzchołek, punkty środkowe, regularne odstępy, odstępy oparte na danych itp. Długość i kąt kresek również można nadpisywać na podstawie danych, przy czym wartości te są obliczane dla każdego odcinka linii. Pozwala to zmieniać rozmiar i kąt kresek wzdłuż pojedynczego renderowanego obiektu.

![obraz7](images/entries/d540197d4a5088df43cac495dc1a88b931131cfe.webp)

Tę funkcję sfinansowano anonimowo

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Uśrednianie kątów linii w symbolizacji linii ze znacznikami i kreskami
W poprzednich wersjach QGIS, gdy linia ze znacznikami była renderowana z rozmieszczeniem znaczników w określonych odstępach lub w punkcie środkowym, kąty symboli wyznaczano na podstawie dokładnej orientacji linii w miejscu symbolu. Często prowadzi to do niepożądanych efektów renderowania: drobne \"ząbki\" lub narożniki linii występujące dokładnie w miejscu symbolu powodują, że znacznik jest zorientowany pod zupełnie innym kątem, niż oczekuje tego oko.

Chcemy, aby Twoje mapy były jak najpiękniejsze, dlatego w QGIS 3.8 kąt znacznika jest obliczany przez uśrednienie kierunku linii na określonej odległości po obu stronach symbolu. Na przykład uśrednienie kąta linii na odcinku 4mm oznacza, że bierzemy punkty leżące na linii w odległości 2mm po obu stronach miejsca umieszczenia symbolu i to na ich podstawie obliczamy kąt linii dla tego symbolu. Wygładza to (lub usuwa!) wszelkie drobne lokalne odchylenia od ogólnego kierunku linii, dzięki czemu orientacja znaczników lub kresek wzdłuż linii wygląda znacznie lepiej.

Podobnie jak wszystkie ustawienia symbolu, odległość wygładzania przy uśrednianiu kąta można określić w mm/pikselach/jednostkach mapy/itd., a jej wartość może być oparta na danych. W przypadku zamkniętych pierścieni uśrednianie kątów prawidłowo uwzględnia także przejście przez wierzchołek początkowy/końcowy.

To ustawienie jest dostępne zarówno dla symboli typu linia ze znacznikami, jak i dla nowych symboli typu linia z kreskami.

![obraz8](images/entries/4101a09e0fa63aada9acce23092bb29e16db1114.webp)

Tę funkcję sfinansowano anonimowo

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ustawienia przesunięcia dla warstw symbolu wypełnienia wzorem punktowym
Uzupełnieniem nowych ustawień symbolizacji, które dodaliśmy w wersji 3.8, jest nowe ustawienie symbolu typu Wypełnienie wzorem punktowym, pozwalające przesuwać znaczniki we wzorze o zadaną wielkość (lub wielkość opartą na danych!). Otwiera to wiele możliwości stylizacji niedostępnych we wcześniejszych wersjach i dodatkowo zwiększa zgodność z przekonwertowanymi stylami symboli i warstw z ArcGIS.

![obraz9](images/entries/0cda10ddf2bac42e77b7cfc9ada813e4a26353a5.gif)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Promień rozmycia efektów na żywo uwzględnia teraz wysokie DPI
QGIS 3.8 wprowadza bardzo oczekiwaną poprawkę dotyczącą promienia (inaczej siły) rozmycia w efektach warstw. We wcześniejszych wersjach QGIS ustawienia rozmycia nie uwzględniały DPI renderowanej mapy --- co powodowało niedokładne renderowanie efektów podczas eksportowania widoków mapy/układów w wysokiej rozdzielczości. W wersji 3.8 zostało to naprawione i eksportowane mapy w wysokiej rozdzielczości odpowiadają teraz temu, co widać w widoku mapy, a ich wygląd jest całkowicie niezależny od rozdzielczości.

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
## Etykietowanie
### Funkcja: Generatory geometrii do etykietowania
To ogromna zmiana! Podczas spotkania programistów w A Coruña Matthias Kuhn skorzystał z okazji, by zaimplementować w naszym silniku etykietowania często zgłaszaną funkcję: obsługę generatora geometrii.

Podobnie jak w przypadku generatorów geometrii dla symboli, umożliwiamy teraz obliczanie ścieżek i położenia etykiet za pomocą dynamicznie obliczanych wyrażeń geometrii. Możesz skorzystać z bogatych możliwości przetwarzania geometrii, które udostępnia silnik wyrażeń QGIS, aby poddać geometrie obiektów WSZELKIM rodzajom wstępnego przetwarzania przed ich etykietowaniem. Chcesz umieścić etykiety wokół punktu początkowego lub końcowego geometrii liniowych? A może dynamicznie wygładzać i upraszczać ścieżkę używaną do etykietowania obiektów rzecznych w zależności od bieżącej skali mapy? Albo buforować obiekty poligonowe do wewnątrz o pewien procent ich powierzchni, a następnie rozmieszczać etykiety wzdłuż obwodu tak zmniejszonego obszaru? Teraz WSZYSTKO to jest możliwe dzięki możliwościom generatorów geometrii do etykietowania!

![obraz10](images/entries/abc08ecfe2a879424b3f8e96c26b0391e342090e.webp)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Narzędzia mapy do etykiet działają teraz w trybie kliknięcie–kliknięcie
Podobnie jak inne narzędzia digitalizacji i narzędzia mapy w QGIS, narzędzia \"Przesuń etykietę\" i \"Obróć etykietę\" działają teraz w standardowy sposób: kliknięcie lewym przyciskiem myszy rozpoczyna edycję, a kolejne ją kończy. Spójność jest dobra!
## Funkcje 3D
### Funkcja: Szerokie linie i wyróżnianie krawędzi poligonów
Podobnie jak we wszystkich ostatnich wydaniach QGIS, w wersji 3.8 znacznie rozszerzyliśmy możliwości renderowania 3D w QGIS. Nowe funkcje renderowania 3D obejmują:
- Konfigurowalna szerokość linii (w jednostkach ekranowych) dla \"prostych\" linii 3D (w poprzednich wersjach zawsze miały szerokość 1px)
- Opcjonalne wyróżnianie krawędzi poligonów 3D

![obraz11](images/entries/6e77320c7766d11f25893f9c2de2e7de57eab488.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funkcja: Eksport animacji 3D
Kolejną ekscytującą zmianą, którą wprowadziliśmy w QGIS 3.8, jest możliwość eksportowania animacji 3D! Są one eksportowane jako seria obrazów png/jpg/\..., które można łatwo połączyć w pliki .avi lub inne standardowe pliki wideo (za pomocą zewnętrznych narzędzi).

![obraz12](images/entries/f0d7bb5632bfaa9c9feafb12e7b258c312ba66a6.webp)

Tę funkcję sfinansował [Zarząd Parku Narodowego Northumberland](https://www.northumberlandnationalpark.org.uk/)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funkcja: Teren ze źródeł internetowych
Dzięki tej nowej funkcji w wersji 3.8 możesz teraz pobierać teren do swoich scen 3D bezpośrednio ze źródeł internetowych (np. kafelków udostępnianych w AWS). Nie musisz już szukać i przygotowywać rastrów z NMT — wystarczy włączyć tę opcję, aby od razu zobaczyć piękne sceny 3D!

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej: Więcej QGIS 3D](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funkcja: Konfiguracja kąta pola widzenia kamery
W QGIS 3.8 dodano nowe ustawienia pozwalające konfigurować pole widzenia kamery, za pomocą której renderowane są sceny 3D.

![obraz13](images/entries/13a7660953586fea69df8afea7f75dd5d457fce8.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
## Układy wydruku
### Funkcja: Równe odstępy między elementami
Aby ułatwić tworzenie idealnego układu wydruku w QGIS, dodaliśmy nowe narzędzia do automatycznego zmieniania położenia elementów tak, aby poziome lub pionowe odstępy między nimi były równe. Ten dodatek dobrze uzupełnia istniejące ustawienia wyrównywania elementów, udostępniając więcej możliwości specjalistycznego programu DTP bezpośrednio w projektancie układów wydruku QGIS!

Tę funkcję opracował Matteo Nastasi
### Funkcja: Tworzenie strzałki północy
Wysłuchaliśmy opinii użytkowników, z których wynikało, że dotychczasowy sposób tworzenia strzałek północy w układach wydruku był zbyt trudny. Dlatego dodaliśmy w projektancie układów wydruku nowy przycisk do bezpośredniego tworzenia strzałki północy. Przycisk ten zastępuje dodanie elementu obrazu, wybranie dla niego obrazu strzałki północy i powiązanie go z mapą. Efekt końcowy jest identyczny, ale nowym użytkownikom znacznie łatwiej to zrozumieć, gdy udostępniamy go jako osobny element \"Strzałka północy\"!

Nawet doświadczeni użytkownicy zapewne docenią usprawniony sposób pracy, w tym automatyczne powiązanie obrotu obrazu z rozsądnie dobraną mapą domyślną (jeśli mapa jest zaznaczona, zostaje użyta. Jeśli nie, używany jest najwyżej położony element mapy pod nowo narysowaną strzałką północy. Jeśli takiego nie ma, w zastępstwie używana jest \'mapa referencyjna\' układu lub największa mapa).

![obraz14](images/entries/7a0dd68c9a38f6e4b4f0177ae53978710df89ad5.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Wyrażenia
### Funkcja: Obsługa sortowania w funkcjach agregujących i łączących ciągi znaków w wyrażeniach
Ponieważ niektóre wyrażenia agregujące i łączące ciągi znaków wymagają wyników w określonej kolejności, umożliwiamy teraz kontrolowanie kolejności dodawania obiektów do agregacji podczas obliczania wyrażenia.

Np. `concatenate("Station",concatenator:=',', order_by:="Station")` zwróci listę nazw stacji oddzielonych przecinkami w kolejności alfabetycznej, a nie w kolejności obiektów w warstwie.

![obraz15](images/entries/024918bb03f4620a2b5d32926322d0644c782bb8.webp)

Tę funkcję sfinansowano dzięki [SMEC/SJ](https://www.smec.com/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Uproszczony wariant funkcji \"attribute\"
To ulepszenie wprowadza drugi wariant istniejącej funkcji \"attribute\". W poprzednich wersjach QGIS funkcja \"attribute\" wymagała podania zarówno obiektu docelowego, jak i nazwy atrybutu. Nowa wersja jest znacznie prostsza: automatycznie korzysta z bieżącego obiektu i wymaga jedynie nazwy atrybutu.

Np.

Poprzednie zachowanie:

`attribute($currentfeature, 'name' )` -\> zwraca wartość zapisaną w atrybucie \'name\' bieżącego obiektu

Ulepszone zachowanie:

`attribute( 'name' )` -\> zwraca wartość zapisaną w atrybucie \'name\' bieżącego obiektu

To po prostu szybszy, skrócony zapis!

![obraz16](images/entries/13f09f754dea12a13b9d9aeb8606e86582e87e3f.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Pobieranie wierzchołków od końca geometrii
Dodaliśmy obsługę ujemnych indeksów w funkcjach point_n(), angle_at_vertex() i distance_to_vertex(), co pozwala pobierać wierzchołki, licząc od końca geometrii.

![obraz17](images/entries/6eac3dcc7d9053f16733306878fb0cebf993737a.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Nowość: Nowe funkcje wyrażeń
Jak zawsze nowe wydanie QGIS przynosi wiele nowych funkcji do wykorzystania w silniku wyrażeń QGIS. Funkcje te zwiększają elastyczność i możliwości silnika wyrażeń, a także wszystkich miejsc w QGIS, w których jest on używany. Tym razem dodaliśmy zestaw nowych funkcji, które sprawiają, że operowanie na nazwach plików i ścieżkach jest niezwykle proste.

Nowe funkcje wyrażeń opracowane przez Nyalla Dawsona z North Road:
- **base_file_name:** Zwraca bazową nazwę pliku bez katalogu ani przyrostka.
- **file_exists:** Zwraca true, jeśli plik istnieje
- **file_name:** Zwraca nazwę pliku z pełnej ścieżki
- **file_path:** Zwraca katalog/ścieżkę z pełnej ścieżki pliku
- **file_size:** Zwraca rozmiar pliku
- **file_suffix:** Zwraca przyrostek/rozszerzenie pliku
- **is_directory:** Zwraca true, jeśli ścieżka pliku wskazuje katalog
- **is_file:** Zwraca true, jeśli ścieżka pliku wskazuje plik

Nowe funkcje wyrażeń opracowane przez Mathieu Pellerina z iMHere Asia:
- **array_all:** Zwraca true, jeśli tablica zawiera wszystkie wartości podanej tablicy.
- **concatenate_unique:** Zwraca wszystkie unikalne ciągi znaków z pola lub wyrażenia, połączone separatorem.

![obraz18](images/entries/e83795c8c525c092fa9b68172ecdf9f713e5f15a.webp)
### Funkcja: Nowa metoda agregacji: concatenate_unique
Dodaliśmy nową funkcję `concatenate_unique()` do silnika wyrażeń (oraz algorytmu \"agreguj\" w narzędziach przetwarzania), aby umożliwić łączenie wyłącznie unikalnych wartości z listy lub zbioru obiektów.

![obraz19](images/entries/77c53d02f719feaf03e7e3d9cea8468645aa81e3.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
## Wektoryzacja
### Funkcja: Pływający widżet zaawansowanego wprowadzania danych obok kursora
Aby ułatwić korzystanie z istniejących narzędzi zaawansowanej digitalizacji, dodaliśmy opcję wyświetlania bieżących wartości odległości/kąta/x/y w pływającym widżecie obok kursora myszy.

![obraz20](images/entries/c0703ea4a49115bfb398d174aa727c7e0fc67240.gif)

Tę funkcję sfinansował [kanton Szafuza](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Tę funkcję opracowali [Olivier Dalang i OPENGIS.ch](https://www.opengis.ch)
### Funkcja: Dodawanie kolejnych wierzchołków w punkcie końcowym
W QGIS 3.0 dodaliśmy możliwość przedłużania istniejącego obiektu liniowego przez kliknięcie wskaźnika \"+\" na początku lub końcu obiektu liniowego podczas korzystania z narzędzia węzłów. Wersja 3.8 rozszerza tę funkcję, umożliwiając dodawanie więcej niż jednego wierzchołka za pomocą przycisku \"+\".

![obraz21](images/entries/a58caabea738a7e34529b9aeb2bb1d4cd307cf50.gif)

Tę funkcję sfinansował [kanton Szafuza](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Tę funkcję opracowali [Olivier Dalang i OPENGIS.ch](https://www.opengis.ch)
### Funkcja: Usprawnienia edytora wierzchołków
W tym wydaniu usprawniliśmy edytor wierzchołków, tak aby poprawnie wiązał *wierzchołki zaznaczone w widoku mapy* z *wierzchołkami do ręcznej edycji współrzędnych w tabeli*.

![obraz22](images/entries/e518f5fc5b2decdbaba6272249cdfb3b6c2ad2fe.gif)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://qgis.ch)

Tę funkcję opracował [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Formularze i widżety
### Funkcja: Przeglądanie listy obiektów
| strzałki umożliwiają przeglądanie listy obiektów w tabeli atrybutów w widoku formularza | aktualnie edytowany obiekt można wyróżnić, a widok mapy automatycznie przesunąć lub przybliżyć
### Funkcja: Widżet formularza HTML
Dzięki hojnemu wsparciu finansowemu A.R.P.A Piemonte (jednej z włoskich regionalnych agencji ochrony środowiska) opracowaliśmy nowy widżet formularza z treścią HTML i dostępem do wartości obiektu oraz wyrażeń.

![obraz23](images/entries/3932162893e8bb8d20d284d7a99ead2de9dac601.gif)

Tę funkcję sfinansowała [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Własny kolor tła widżetów formularza
Dzięki hojnemu wsparciu finansowemu A.R.P.A Piemonte (jednej z włoskich regionalnych agencji ochrony środowiska) wreszcie uwolniliśmy was od nudy szarych teł.

![obraz24](images/entries/8627ae1acd4ed30ae116e3b79679ecb5cad3241a.gif)

Tę funkcję sfinansowała [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Przeglądanie obiektów w widoku formularza tabeli atrybutów
Dodaliśmy możliwość przeglądania atrybutów obiektów w warstwie. To **znacznie** ułatwia pracę przy *zarządzaniu majątkiem*! Możesz:
1. Zdefiniować filtr
2. Przeglądaj wszystkie pasujące obiekty
3. Sprawdź i dostosuj

Podczas przeglądania możesz także przesuwać i przybliżać widok do geometrii obiektu lub wyróżniać bieżący obiekt.

(Zastępuje to dotychczasową wtyczkę ItemBrowser równoważną, wbudowaną funkcjonalnością.)

![obraz25](images/entries/f034aaf2a173be885b5f8fca36e3b577795ad1de.webp)

Tę funkcję sfinansowała firma [regioDATA](https://www.regiodata-gmbh.de/)

Tę funkcję opracował [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Processing
### Nowość: Dodanie opcji \"Zapisz style warstw w GeoPackage\" do algorytmu Pakietuj warstwy
QGIS uwielbia GeoPackage, więc zapewne nie dziwi, że każda nowa wersja QGIS przynosi ulepszenia obsługi tego formatu! W wersji 3.8 ulepszyliśmy algorytm przetwarzania \"Pakietuj warstwy\", dzięki czemu pozwala teraz osadzać bieżące style warstw bezpośrednio w pakietowanych warstwach!

![obraz26](images/entries/ebabefc4ccc4b71dcffda0508834b709fddec635.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Nowość: Analiza nakładania
Ten nowy algorytm przetwarzania oblicza powierzchnię i procent pokrycia obiektów warstwy wejściowej przez obiekty z wybranych warstw nakładanych. Do warstwy wynikowej dodawane są nowe atrybuty zawierające łączną powierzchnię nakładania oraz procent pokrycia obiektu wejściowego przez każdą z wybranych warstw nakładanych.

To dość często zlecane zadanie GIS, ale kryje wiele pułapek dla niedoświadczonych użytkowników, a ilość ręcznej pracy z danymi, którą użytkownicy zwykle wykonują, aby obliczyć te wartości, może często prowadzić do pomyłek i niedokładnych wyników. Chcemy, aby analiza przestrzenna była jak najprostsza i jak najbardziej odporna na błędy, dlatego dodaliśmy Analizę nakładania jako wbudowane narzędzie, które pozwala wykonać to zadanie w jednym kroku, bez ryzyka błędu ludzkiego.

![obraz27](images/entries/d265fa2b9bab9184d25244f0cd8aececb5136e66.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Możliwość zaokrąglania wartości w algorytmie „Wyodrębnij zasięg warstwy”
Dodaliśmy do algorytmu przetwarzania „Wyodrębnij zasięg warstwy” parametr umożliwiający zaokrąglanie współrzędnych prostokąta ograniczającego zasięg do wielokrotności określonego interwału. Podczas zaokrąglania prostokąt ograniczający może być jedynie powiększany, aby zawsze obejmował wejściowy zbiór danych. (Tj. minimalne współrzędne x i y są zaokrąglane w dół, a maksymalne współrzędne x i y — w górę).

![obraz28](images/entries/6b783ea6f8bb83c8f45844681ed7221126be4782.webp)

Tę funkcję opracował Raymond Nijssen
### Funkcja: Nowe ustawienia automatycznego wypełniania w przetwarzaniu wsadowym
W QGIS 3.8 przenieśliśmy dotychczasową funkcję wypełniania wartości w dół przez dwukrotne kliknięcie nagłówka kolumny do nowego przycisku „Wypełnij automatycznie” w oknie dialogowym przetwarzania wsadowego, dzięki czemu użytkownikom znacznie łatwiej ją znaleźć (podejrzewamy, że wielu użytkowników nie miało pojęcia o istnieniu tego przydatnego skrótu!). Ponadto dodaliśmy MNÓSTWO nowych funkcji ułatwiających automatyczne wypełnianie tabeli przetwarzania wsadowego. Obejmują one:
- Parametry plików lub warstw można teraz wypełniać wsadowo, wyszukując w katalogu pliki o nazwach pasujących do wzorca (także z wyszukiwaniem rekurencyjnym!). Zdarzyło ci się potrzebować automatycznej konwersji setek plików Shapefile z wielu katalogów? Teraz to proste!
- Opcję dodawania wartości obliczonych za pomocą wyrażenia QGIS, umożliwiającą wprowadzanie do okna dialogowego złożonych zestawów wartości opartych na zakresach (np. wartości 100-1000, rosnących co 50)
- Opcja „Oblicz za pomocą wyrażenia” umożliwia aktualizowanie istniejących komórek tabeli przetwarzania wsadowego wynikami wyrażenia QGIS. Wyrażenia te mogą swobodnie korzystać z wartości innych parametrów w wejściowych wierszach tabeli przetwarzania wsadowego, co ułatwia tworzenie dokładnie takiej nazwy pliku wyjściowego, jakiej potrzebujesz, na podstawie wartości w pozostałych kolumnach danego wiersza.

![obraz29](images/entries/e20e687223b884d70737f09130f0e9792974eed6.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Generowanie rastrowych kafelków XYZ
Dodaliśmy zupełnie nowy algorytm do generowania rastrowych kafelków \"XYZ\" na podstawie bieżącego projektu QGIS. Obrazy kafelków można zapisywać jako osobne obrazy w strukturze katalogów lub jako pojedynczy plik w formacie \"MBTiles\".

![obraz30](images/entries/b9af6c101c6c22836c4dec3b78a6ce3d6b7e1bcd.webp)

Tę funkcję sfinansowały Hansestadt Herford, SWK mbH, Datenbankgesellschaft mbH

Tę funkcję opracowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funkcja: Przywrócenie dostawcy OTB
QGIS 3.8 przywraca dostawcę algorytmów OTB w module Przetwarzanie, usuniętego w aktualizacji do QGIS 3.0. Dostawcę zaktualizowano, aby korzystał ze wszystkich nowości dostępnych w module Przetwarzanie w QGIS 3. Jest on ponownie dostępny od razu po instalacji, by zaspokoić wszystkie twoje potrzeby w zakresie analizy zobrazowań!

(*Należy pamiętać, że OTB jest zewnętrzną zależnością, którą użytkownicy muszą zainstalować ręcznie. Instrukcje instalacji OTB są dostępne \`tutaj \<https://gitlab.orfeo-toolbox.org/orfeotoolbox/qgis-otb-plugin#open-processing-settings\>\`\_\_*)

![obraz31](images/entries/77dfad7d869283213cfc54a96e5ced2ad69d259a.webp)

Tę funkcję opracował Rashad Kanavath
### Funkcja: Zmienne wyrażeń dla modelu
Dodaliśmy do edytora modeli nowy dokowalny panel \"Zmienne modelu\", który pozwala tworzyć własne zmienne wyrażeń i ustawiać ich wartości do wykorzystania w modelach modułu Przetwarzanie. Zmienne te są dostępne wszędzie tam, gdzie w modelu obliczane są wyrażenia, więc można ich używać jako wartości parametrów wejściowych algorytmów potomnych, w dynamicznych parametrach opartych na danych itp.

Głównym zastosowaniem są tu modele, które wykorzystują stałą wartość w wielu krokach (np. \@target_resolution: docelowa rozdzielczość rastra, \@max_simplification: wartość uproszczenia dla obiektów wejściowych pochodzących z różnych źródeł itp.). Wcześniej zmiana tych wartości wymagała ich wyszukania i zastąpienia w wielu miejscach. Po zastąpieniu ich zmiennymi w modelu wystarczy edytować te wartości w jednym miejscu, aby je dostosować!

Zmienne modelu są przechowywane w samym modelu modułu Przetwarzanie i nie są udostępniane poza oknem dialogowym projektowania modelu.

![obraz32](images/entries/dfd820ccdc499878a5d7c818f03cd2d586311945.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszony interfejs Projektanta modeli
Wprowadziliśmy liczne usprawnienia ułatwiające korzystanie z graficznego Projektanta modeli przetwarzania, w tym
- Dodanie pomocnych podpowiedzi wyświetlanych po najechaniu kursorem na elementy modelu
- Algorytmy i wejścia połączone z elementami modelu są podświetlane po najechaniu kursorem na różne części modelu, co znacznie ułatwia prześledzenie przepływu i połączeń w złożonych modelach
- Typy parametrów wejściowych są teraz wyświetlane w tytule okna dialogowego definiowania parametru
- Można teraz określić typ danych dla parametrów liczbowych, co pozwala ograniczyć wartości wejściowe modeli do liczb całkowitych

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Oznaczanie algorytmów ze znanymi problemami
Domyślnie ukrywamy teraz w panelu algorytmów przetwarzania algorytmy zewnętrznych dostawców, które mają znane problemy, pomagając uniknąć frustracji (lub mylących wyników) podczas ich uruchamiania. Nowe ustawienie w oknie ustawień przetwarzania pozwala wyświetlić te algorytmy, ale będą one wyróżnione w panelu ikoną ostrzeżenia. Używaj ich na własne ryzyko!

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytmy operacji logicznych OR/AND na rastrach
W wersji 3.8 dodaliśmy nowe algorytmy wykonujące operacje logiczne OR lub AND na zbiorze rastrów wejściowych. W przypadku AND, jeśli wszystkie rastry wejściowe mają dla danego piksela wartość różną od zera, piksel ten otrzyma w rastrze wynikowym wartość 1, a w przeciwnym razie — 0. W przypadku OR, jeśli KTÓRYKOLWIEK z rastrów wejściowych ma dla danego piksela wartość różną od zera, piksel ten otrzyma w rastrze wynikowym wartość 1, a w przeciwnym razie — 0.

Parametr warstwy odniesienia pozwala wskazać istniejącą warstwę rastrową jako odniesienie przy tworzeniu rastra wynikowego. Raster wynikowy będzie miał taki sam zasięg, układ współrzędnych i wymiary pikseli jak ta warstwa.

Domyślnie piksel nodata w KTÓREJKOLWIEK z warstw wejściowych spowoduje powstanie piksela nodata w rastrze wynikowym. Jeśli zaznaczysz opcję \'Traktuj wartości nodata jako fałsz\', wejściowe wartości nodata będą traktowane tak samo jak wartość wejściowa 0.

Te nowe algorytmy znacznie upraszczają obliczenia logiczne na rastrach, bez komplikacji związanych z używaniem kalkulatora rastra. Dynamicznie dostosowują się też do dowolnej liczby rastrów wejściowych (w przeciwieństwie do kalkulatora rastra), dzięki czemu są znacznie bardziej elastyczne w modelach przetwarzania.

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowe typy parametrów wejściowych dla układów wydruku i ich elementów
Dodając nowe typy parametrów dla układów wydruku i ich elementów, otworzyliśmy w QGIS 3.8 zupełnie nowe możliwości tworzenia algorytmów przetwarzania działających na układach wydruku. Te nowe typy parametrów pozwalają tworzyć algorytmy przetwarzania i modele graficzne, które przy uruchomieniu proszą użytkowników o wybranie układu wydruku i/lub elementu w tym układzie.

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowy typ parametru dla skali mapy
Dodaliśmy nowy typ parametru przeznaczony specjalnie dla skali mapy, QgsProcessingParameterScale. Wartości skali są odczytywane za pomocą self.parameterAsDouble, która zwraca mianownik skali mapy (zgodnie ze standardem w innych częściach API QGIS).

Parametry skali są wyświetlane użytkownikom za pomocą standardowego widżetu QgsScaleWidget, który zawiera pole kombi z predefiniowanymi skalami oraz przycisk skrótu pozwalający dopasować skalę do bieżącej skali mapy. Dodanie tego nowego typu parametru pozwala tworzyć algorytmy i modele przetwarzania wymagające wyboru skali przy uruchomieniu.

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszona obsługa parametru \"punkt\"
Usprawniliśmy pracę z algorytmami z parametrem wejściowym \"punkt\". Przy wskazywaniu współrzędnych punktu na mapie możesz teraz korzystać z narzędzi przyciągania QGIS, co pozwala dokładnie dopasować położenie punktu określanego przez ten parametr do granicy obiektu.

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowy algorytm \"Zasięg mapy układu wydruku do warstwy\"
Korzystając z nowych możliwości dostępu do układów wydruku w narzędziach przetwarzania, dodaliśmy nowy algorytm, który tworzy warstwę poligonową zawierającą zasięg elementu mapy w układzie wydruku. Warstwa wynikowa zawiera również przydatne atrybuty określające rozmiar mapy (w jednostkach układu), skalę i obrót.

Jeśli zdarzyło Ci się chcieć utworzyć zaawansowany wskaźnik zasięgu, a wbudowane narzędzia układu nie wystarczały --- ten nowy algorytm jest dla Ciebie!

![obraz33](images/entries/a10b7ebe75528742860a666be9de2d1365de3b73.webp)

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Dodaj pola X/Y do warstwy
Ten nowy algorytm pozwala szybko i wygodnie dodać pola X i Y (lub szerokości/długości geograficznej) do warstwy punktowej. Możesz nawet obliczyć wartości X/Y w innym układzie współrzędnych niż układ warstwy (np. tworząc pola szerokości/długości geograficznej dla warstwy w odwzorowanym układzie współrzędnych).

![obraz34](images/entries/5633452beec85bb6486092463af4553c02aa6165.webp)

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytm \"Złącz atrybuty według najbliższych obiektów\"
Teraz możesz wykonywać złączenia według K najbliższych sąsiadów z panelu narzędzi przetwarzania!

QGIS 3.8 wprowadza nowy algorytm, który na podstawie wejściowej warstwy wektorowej tworzy nową warstwę wektorową z dodatkowymi atrybutami w tabeli atrybutów. Dodatkowe atrybuty i ich wartości są pobierane z drugiej warstwy wektorowej, a obiekty są złączane przez wyszukanie najbliższych obiektów z każdej warstwy.

Domyślnie złączany jest tylko jeden najbliższy obiekt, ale opcjonalnie złączenie może zamiast tego uwzględniać n najbliższych sąsiednich obiektów. Jeśli określono maksymalną odległość, dopasowane zostaną tylko obiekty znajdujące się bliżej niż ta odległość.

![obraz35](images/entries/f78e2f7a712f8a5cc1d5e9e20b4bb378598c1180.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Algorytm r.geomorphon z GRASS
Zespół rozwijający GRASS intensywnie pracował nad nowym modułem GRASS do analizy terenu --- \"r.geomorphon\". W wersji 3.8 udostępniamy efekty tej pracy za pośrednictwem nowego narzędzia przetwarzania, które wyznacza geomorfony (formy terenu) i powiązaną z nimi geometrię z wykorzystaniem uczenia maszynowego.

![obraz36](images/entries/a0026a05eea40004dfd250cf1a2ff492fdeb1b58.webp)
### Funkcja: Algorytm wyostrzania panchromatycznego GDAL
Kolejnym narzędziem zewnętrznym, które dodaliśmy do panelu algorytmów przetwarzania w QGIS 3.8, jest narzędzie wyostrzania panchromatycznego GDAL. Teraz łatwo skorzystasz z tego szybkiego narzędzia o dużych możliwościach w swoich skryptach i modelach analiz przetwarzania.

![obraz37](images/entries/35c02288524968f8ea021f9a64fcd64b9ec328f9.webp)

Tę funkcję opracował Alexander Bruy
### Funkcja: Nowy parametr przedrostka nazw pól w algorytmach nakładania
Dodaliśmy parametr przedrostka nazw pól warstwy nakładanej do następujących algorytmów:
- algorytm przecięcia
- algorytm przecięcia linii
- algorytm różnicy symetrycznej
- algorytm sumy

Może to być bardzo przydatne, by uniknąć arbitralnych zmian kolidujących nazw pól podczas łączenia warstw.

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
## Przeglądarka
### Funkcja: Bezpośredni dostęp do arkuszy z plików XLSX/ODS
QGIS 3.8 jeszcze bardziej rozszerza możliwości panelu przeglądarki i wyświetla teraz wszystkie arkusze z plików arkuszy kalkulacyjnych (np. plików Microsoft Excel i LibreOffice Calc) w drzewie plików przeglądarki.

![obraz38](images/entries/f311137d05c73b9ba673d6b68669b7117589dacd.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## General
### Funkcja: Projekty QGIS w plikach GeoPackage
Czy już wspominaliśmy, że QGIS uwielbia GeoPackage? Potrzebujesz kolejnych dowodów? Otóż w QGIS 3.8 dodaliśmy możliwość zapisywania projektów QGIS bezpośrednio w plikach GeoPackage! Teraz możesz utworzyć całkowicie samowystarczalny plik GeoPackage, który zawiera projekt QGIS ORAZ wszystkie dane używane przez ten projekt. (Zobaczmy, czy pliki Shapefile temu dorównają!)

![obraz39](images/entries/8750f1c2e3c3919926fd2cb97488da071f7efc85.webp)

Tę funkcję sfinansowała [QCooperative](https://www.qcooperative.net)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Znacznie ulepszona obsługa transformacji współrzędnych
Dzięki pracy niestrudzonych zespołów PROJ i GDAL nad podstawowymi bibliotekami QGIS oferuje teraz wiele znaczących ulepszeń w zakresie geodezji i transformacji! Najważniejsze z nich to:
- Baza danych układów współrzędnych PROJ służy teraz do wypełniania list wyboru układów współrzędnych w QGIS, zastępując naszą własną bazę danych używaną w poprzednich wydaniach. Oznacza to, że CAŁA odpowiedzialność za definicje układów współrzędnych i ich aktualizowanie spoczywa tam, gdzie powinna — po stronie biblioteki PROJ \-- w rezultacie można oczekiwać, że definicje układów współrzędnych w QGIS będą bardziej zgodne z oficjalnymi definicjami, a nowe definicje będą dodawane znacznie szybciej niż w poprzednich wydaniach. Ta zmiana oznacza również, że obsługa odwzorowań będzie dokładnie taka sama jak we wszystkich innych otwartych narzędziach geoprzestrzennych, które zostały już dostosowane do najnowszej wersji PROJ, takich jak GDAL 3.0.
- Teraz całkowicie polegamy na znakomitej logice PROJ przy wyznaczaniu najlepszej operacji na współrzędnych do transformacji między parami układów współrzędnych. Oznacza to między innymi, że poprawnie obsługujemy złożone przypadki, takie jak operacje wymagające \"pośredniego układu odniesienia\", np. transformacje do układów współrzędnych GDA2020 i z tych układów.
- Zamiast wcześniejszego podejścia QGIS do transformacji układów odniesienia (utrzymywania własnej tabeli określającej, kiedy można używać plików siatek przesunięć), używamy teraz PROJ do ich wyznaczania. Znacznie zmienia to interfejs wyświetlany użytkownikowi, który zdecydował się ręcznie wybierać transformację, gdy istnieje ich kilka — teraz pokazujemy uproszczoną listę dostępnych (i niedostępnych) ścieżek transformacji.
- Bazy danych PROJ używamy również do wypełniania list elipsoid dostępnych do obliczania odległości i powierzchni. Znacznie uporządkowało to wybór elipsoid i pozwoliło dodać wiele kolejnych definicji elipsoid.
- Znacznie poprawiono sposób powiadamiania użytkowników o problemach z transformacjami współrzędnych, np. użytkownicy są teraz informowani, gdy możliwa jest dokładniejsza transformacja, ale nie można jej użyć w ich systemie (z powodu brakujących plików siatek przesunięć .GSB). Tam, gdzie to możliwe, udostępniamy użytkownikom bezpośrednie linki do pobrania tych wymaganych lub zalecanych plików siatek przesunięć. Chodzi o to, by informować użytkowników, kiedy można poprawić dokładność transformacji, zamiast bez powiadomienia korzystać z mniej dokładnych rozwiązań.
- Użytkownicy mogą teraz również umieszczać pliki siatek przesunięć w katalogu \"proj\" w swoim profilu użytkownika QGIS. Ta zmiana oznacza, że użytkownicy mogą instalować pliki siatek przesunięć i udostępniać je w QGIS bez uprawnień administratora.
- Ukończyliśmy też projekt rozpoczęty jeszcze podczas przygotowań do wersji 3.0, który zapewnia prawidłowe uwzględnianie ustawień ścieżek transformacji właściwych dla danego projektu WSZĘDZIE tam, gdzie wykonywana jest transformacja współrzędnych. Oznacza to również, że jesteśmy gotowi na kolejny etap obsługi transformacji współrzędnych 4d uwzględniających czas (gdy zaczną się one pojawiać w 2020 roku i później).

Wiele z tych zmian jest możliwych tylko dzięki ulepszeniom w bazowych bibliotekach PROJ i GDAL, wprowadzonym w ramach wspólnej inicjatywy GDAL \"barn raising\". Po stronie QGIS było to możliwe WYŁĄCZNIE dzięki finansowaniu przez australijski ICSM.

Tę funkcję sfinansował [ICSM](https://www.icsm.gov.au/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Źródła danych
### Funkcja: dostawca danych postgres: dodanie obsługi generowanych kolumn tożsamościowych
Tę funkcję opracował jef-n
### Funkcja: Obsługa list ciągów znaków w zgodnych warstwach
QGIS 3.8 w pełni obsługuje teraz warstwy zapisane na dysku z polami typu lista ciągów znaków, co pozwala korzystać z elastycznej obsługi pól listowych w QGIS także w tych formatach.

Tę funkcję opracował Mathieu Pellerin
### Funkcja: Znacznie ulepszona obsługa ArcGIS MapServer
Przebudowaliśmy dostawcę danych ArcGIS MapServer, wprowadzając istotne ulepszenia w stosunku do poprzednich wersji:
- Warstwy kafelkowe są teraz wczytywane stopniowo, a efekty są od razu widoczne
- Znacznie zoptymalizowaliśmy dostawcę danych, dzięki czemu mapa odświeża się dużo szybciej
- Warstwy MapServer prawidłowo uwzględniają teraz ustawienia uwierzytelniania i ustawienia odsyłacza HTTP.
- \"Zagnieżdżone\" usługi są prawidłowo wyświetlane w panelu przeglądarki QGIS
- Za pomocą tego dostawcy danych można dodawać usługi ImageServer

Efekt końcowy: warstwy MapServer działają teraz w QGIS niezwykle płynnie!

Tę funkcję opracowali Nyall Dawson (North Road) i Mathieu Pellerin (iMHere Asia)
### Funkcja: SQL Server: obsługa geometrii w wersji 2, w tym geometrii krzywych i Z/M
Użytkownicy SQL Server mogą się cieszyć: QGIS w pełni obsługuje teraz typy geometrii krzywych (i inne pola geometrii \"wersji 2\")!

W poprzednich wersjach QGIS dostawca danych SQL Server obsługiwał tylko geometrie w wersji 1 i mógł wyświetlać jedynie obiekty o geometrii prostoliniowej. W wersji 3.8 dodaliśmy pełną obsługę geometrii w wersji 2. Ta zmiana umożliwia również pełną obsługę typów geometrii z wartościami Z lub M! Dodatkowo naprawiliśmy kilka znanych problemów z polami typu geography.

Tę funkcję opracował [Tamas Szekeres](https://github.com/szekerest)
### Funkcja: WMS: definiowanie jednego filtra dla kilku warstw
Czasami podczas wysyłania żądania WMS trzeba zdefiniować ten sam filtr dla każdej wybranej warstwy (np. przy dostępie do danych konkretnego użytkownika). W poprzednich wersjach QGIS musieliśmy definiować filtr w formacie:

`&FILTER=layer1:"column1" = 'value1';layer2:"column1" = 'value1';layer3:"column1" = 'value1'`

W QGIS 3.8 uprościliśmy to i teraz umożliwiamy stosowanie filtra w formacie:

`&FILTER=layer1,layer2,layer3:"column1" = 'value1'`

Tę funkcję sfinansowała VEOLIA

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: obsługa krzywych przy eksporcie do DXF
Możesz teraz eksportować warstwy z geometrią krzywą do formatu DXF bez aproksymowania geometrii obiektów odcinkami --- koniec z utratą krzywych!

![obraz41](images/entries/d0543abc36459754e4e3630e3703f0f1169ba7b3.webp)

Tę funkcję sfinansował [kanton Szafuza](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Tę funkcję opracował Jürgen Fischer we współpracy z Matthiasem Kuhnem
## QGIS Server
### Funkcja: Możliwość konfigurowania rozmiaru dla GetLegendGraphics
| W tym wydaniu ulepszyliśmy sposób, w jaki legenda na serwerach QGIS obsługuje rozmiar symboli skalowanych w jednostkach mapy. | Gdy tylko będzie to możliwe, serwer określi rozmiar legendy na podstawie obszaru mapy i rozdzielczości. Co więcej, gdy te informacje nie są dostępne w żądaniu GetLegend, można teraz skonfigurować w projekcie *domyślną skalę*. Symbole w legendzie będą wówczas rysowane w takim rozmiarze, jaki będą miały podczas renderowania w tej skali.

Tę funkcję opracował [David Signer, OPENGIS.ch](https://www.opengis.ch)
## Wtyczki
### Funkcja: Obsługa zależności wtyczek
W QGIS 3.8 wprowadziliśmy długo wyczekiwaną przez programistów wtyczek QGIS funkcję: możliwość określania zależności dla swoich wtyczek.

Aby dodać zależność wtyczki, możesz użyć nowego pola metadanych \"plugin_dependencies\". Jego format to lista nazw wtyczek rozdzielonych przecinkami (z opcjonalną wersją), zapisana podobnie jak w PIP. Np.:

`plugin_dependencies=GeoCoding,IPyConsole==1.9`

Powyższy przykład wymaga:
- Dowolnej wersji GeoCoding
- Wersji 1.9 IPyConsole

Podczas instalacji wtyczki metadane są analizowane, a użytkownikowi wyświetlane jest okno dialogowe z listą zależności. Użytkownik może następnie zdecydować, co zrobić z zależnościami:
- Instaluj
- Zmień na nowszą/starszą wersję
- Nic nie rób

![obraz40](images/entries/28da67ad96ccda7a8a64b261db17bf33be4b3f69.gif)

Tę funkcję sfinansowało [GISCE TI](https://gisce.net/)

Tę funkcję opracował [Alessandro Pasotti](http://www.itopen.it/)
## Programowalność
### Funkcja: Obsługa składni SQL REGEXP w dostawcy SpatiaLite i połączeniach Pythona
Umożliwiliśmy korzystanie z REGEX w dostawcy SpatiaLite. (Przydaje się to przy ustawianiu filtrów!). Dodaliśmy także obsługę tej składni we wszystkich połączeniach Pythona nawiązywanych przez API \"spatialite_connection\" w Qgis.utils - dzięki temu można używać REGEXP w zapytaniach SQL z poziomu DB Manager.

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Wyszukiwanie najbliższych sąsiadów w QgsSpatialIndex
Dodaliśmy API umożliwiające dokładne wyszukiwanie najbliższych sąsiadów między obiektami QgsGeometry za pomocą QgsSpatialIndex. W poprzednich wersjach QGIS możliwe było jedynie wyszukiwanie najbliższych sąsiadów między punktem a geometrią. Dzięki tej zmianie można jednak bezpiecznie i dokładnie wyznaczać najbliższych sąsiadów między dowolnymi typami geometrii za pomocą QgsSpatialIndex.

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Błędne wyniki kalkulatora rastra | [#21405](https://issues.qgis.org/issues/21405) | naprawiono w gałęzi głównej |  |
| QGIS Server ignoruje niestandardową kolejność renderowania podczas wczytywania grupy nadrzędnej | [#21917](https://issues.qgis.org/issues/21917) | [PR #9878](https://github.com/qgis/QGIS/pull/9878) | Zamknij |
| Klient WMS: GetFeatureInfo w formacie JSON nie wyświetla liczbowych wartości atrybutów | [#21735](https://issues.qgis.org/issues/21735) | [PR #9879](https://github.com/qgis/QGIS/pull/9879) | Zamknij |
| Awaria podczas dodawania nowego pola do warstwy Shapefile | [#22100](https://issues.qgis.org/issues/22100) |  |  |
| Priorytet etykietowania nie jest wyszarzony, gdy włączone są ustawienia definiowane przez dane | [#22077](https://issues.qgis.org/issues/22077) | Niesprawne |  |
| \$length zwraca błędną wartość | [#22105](https://issues.qgis.org/issues/22105) | u mnie działa (i u wszystkich) |  |
| Niewłaściwy obiekt w widżecie odwołania do relacji podczas \"opisu na mapie\" | [#22071](https://issues.qgis.org/issues/22071) |  |  |
| Kompozytor map: problem z atrybutem HTML \"href\" w wynikowym pliku PDF | [#22075](https://issues.qgis.org/issues/22075) | nie zostanie naprawione |  |
| Problem z eksportem warstwy rastrowej do GeoPackage | [#20848](https://issues.qgis.org/issues/20848) | [PR #10036](https://github.com/qgis/QGIS/pull/10036) | Zamknij |
| Utwórz nowy plik wektorowy Shapefile typu POLYGON | [#22107](https://issues.qgis.org/issues/22107) | nieprawidłowy |  |
| \"Eksport do PostgreSQL\" — błąd Pythona, jeśli nazwa schematu zawiera wielką literę | [#22035](https://issues.qgis.org/issues/22035) | [PR #10063](https://github.com/qgis/QGIS/pull/10063) |  |
| Niewłaściwy obiekt w widżecie odwołania do relacji podczas \"opisu na mapie\" | [#22071](https://issues.qgis.org/issues/22071) | [PR #10047](https://github.com/qgis/QGIS/pull/10047) | Zamknij |
| Menedżer baz danych importuje niewłaściwe dane | [#22033](https://issues.qgis.org/issues/22033) | [PR #10077](https://github.com/qgis/QGIS/pull/10077) | Zamknij |
| Awaria QGIS podczas filtrowania warstwy z polem załącznika | [#21775](https://issues.qgis.org/issues/21775) | Poprawione przez Nyalla |  |
| Kalkulator rastra, abs() nie działa | [#29824](https://github.com/qgis/QGIS/issues/29824) | [PR #29965](https://github.com/qgis/QGIS/pull/29965) | Zamknij |
| Prawidłowy link URL do pliku nie działa w oknie identyfikacji | [#29879](https://github.com/qgis/QGIS/issues/29879) | [PR #29967](https://github.com/qgis/QGIS/pull/29967) | Zamknij |
| QgsProject.instance().clear() powoduje awarię QGIS, gdy otwarte jest okno projektanta układu wydruku | [#29821](https://github.com/qgis/QGIS/issues/29821) | [PR #29968](https://github.com/qgis/QGIS/pull/29968) | Zamknij |
| QGIS Server w odpowiedzi WFS DescribeFeatureType deklaruje wirtualne pola podwójnej precyzji jako pola liczb całkowitych | [#29767](https://github.com/qgis/QGIS/issues/29767) | [PR #29970](https://github.com/qgis/QGIS/pull/29970) | Zamknij |
| Awaria QGIS podczas eksportowania szablonu | [#29798](https://github.com/qgis/QGIS/issues/29798) | [PR #29981](https://github.com/qgis/QGIS/pull/29981) | Zamknij |
| Eksport atlasu jako obrazu nie działa, gdy nazwa pliku utworzona za pomocą wyrażenia zawiera kropkę | [#29980](https://github.com/qgis/QGIS/issues/29980) | [PR #29983](https://github.com/qgis/QGIS/pull/29983) | Zamknij |
| Przyciski do zmiany rozmiaru znacznika w zakładce digitalizacji w oknie dialogowym ustawień ogólnych nie działają | [#29987](https://github.com/qgis/QGIS/issues/29987) | [PR #29991](https://github.com/qgis/QGIS/pull/29991) |  |
| Kompozytor map powoduje awarię QGIS podczas kopiowania różnych elementów w układzie strony | [#29747](https://github.com/qgis/QGIS/issues/29747) | [PR #30017](https://github.com/qgis/QGIS/pull/30017) | Do zrobienia |
| QGIS ulega awarii podczas pracy z widokami PostgreSQL | [#29673](https://github.com/qgis/QGIS/issues/29673) | nie można odtworzyć błędu ani poprosić o dodatkowe informacje |  |
| Przeglądarka - skrót do katalogu \"Katalog domowy projektu\" nie pojawia się po zapisaniu nowego projektu | [#29919](https://github.com/qgis/QGIS/issues/29919) | [PR #30025](https://github.com/qgis/QGIS/pull/30025) | Do zrobienia |
| Awaria podczas wywoływania QgsRasterHistogram.histogramVector | [#29700](https://github.com/qgis/QGIS/issues/29700) | [PR #30033](https://github.com/qgis/QGIS/pull/30033) | Zamknij |
| Nie proponuj opcji \"Importuj ustawienia z Qgis2?\", jeśli takie ustawienia nie istnieją | [#30082](https://github.com/qgis/QGIS/issues/30082) | [PR #30092](https://github.com/qgis/QGIS/pull/30092) | Zamknij |
| W GPKG kreator zapytań uniemożliwia automatyczne generowanie wklejanego obiektu o takim samym fid jak ukryty obiekt | [#30062](https://github.com/qgis/QGIS/issues/30062) | [PR #30096](https://github.com/qgis/QGIS/pull/30096) | Do zrobienia |
| Przeciągnięcie i upuszczenie pliku GeoPackage z systemu plików na mapę pomija warstwy wektorowe i powoduje utratę nazw warstw rastrowych | [#30050](https://github.com/qgis/QGIS/issues/30050) | [PR #30098](https://github.com/qgis/QGIS/pull/30098) | Zamknij |
| QGIS ulega awarii przy próbie identyfikacji warstwy ze zduplikowanymi polami | [#29937](https://github.com/qgis/QGIS/issues/29937) | [PR #30100](https://github.com/qgis/QGIS/pull/30100) | Do zrobienia |
| Właściwości etykiet nie są zapisywane w plikach projektu (bufor i tło) | [#29882](https://github.com/qgis/QGIS/issues/29882) | u mnie działa na gałęziach release-3_4 i master |  |
| Zapisywanie zmian w warstwie z polem JSON powoduje błąd | [#30131](https://github.com/qgis/QGIS/issues/30131) | [PR #30137](https://github.com/qgis/QGIS/pull/30137) | Ryzykowne? |
| Utrata ustawień widżetu relacji wartości przy imporcie pliku definicji warstwy | [#30115](https://github.com/qgis/QGIS/issues/30115) | [PR #30151](https://github.com/qgis/QGIS/pull/30151) | Ryzykowne? |
| Nie można dodawać nowych obiektów w QGIS do tabeli PostGIS używającej sekwencji dla gid. Typ danych serial: \'integer overflow\' | [#30041](https://github.com/qgis/QGIS/issues/30041) | [PR #30184](https://github.com/qgis/QGIS/pull/30184) | Zamknij |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it/)
### Nowość: Poprawki błędów autorstwa Alexandra Bruya
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| v.net.distance - kolumna kosztu węzła | [#22013](https://issues.qgis.org/issues/22013) | [PR #10060](https://github.com/qgis/QGIS/pull/10060) | Zamknij |
| Konwersja pliku Shapefile na raster nie działa | [#21922](https://issues.qgis.org/issues/21922) |  |  |
| GRASS r.in.lidar.info, można wybrać tylko *.txt zamiast przewidzianych plików* .las | [#21910](https://issues.qgis.org/issues/21910) | [PR #10061](https://github.com/qgis/QGIS/pull/10061) | Zamknij |
| Analiza obrazów SAGA OpenCV | [#21746](https://issues.qgis.org/issues/21746) |  |  |
| Narzędzie SAGA \"saga rozdziel kanały RGB\" nie znajduje się w żadnej grupie narzędzi (SAGA) | [#21849](https://issues.qgis.org/issues/21849) | [PR #10062](https://github.com/qgis/QGIS/pull/10062) | Zamknij |
| Nie można uruchomić r.sun, ponieważ używa dwóch niezgodnych ustawień | [#21637](https://issues.qgis.org/issues/21637) | [PR #10074](https://github.com/qgis/QGIS/pull/10074) | Zamknij |
| i.segment (GRASS 7.4.2) tworzy tylko raster jakości, ale nie tworzy rastra segmentacji | [#20646](https://issues.qgis.org/issues/20646) | działa poprawnie w gałęzi głównej i w wersji 3.4 |  |
| Filtr większościowy (SAGA) zwraca błędne wyniki, gdy dane wejściowe są w formacie .tif | [#22118](https://issues.qgis.org/issues/22118) | nieprawidłowy |  |
| Interfejs przetwarzania wsadowego w module Przetwarzanie: brak możliwości powrotu | [#16893](https://issues.qgis.org/issues/16893) | [PR #10080](https://github.com/qgis/QGIS/pull/10080) | Zamknij |
| Błąd zmiany nazwy kolumny PostGIS w DB Manager | [#21425](https://issues.qgis.org/issues/21425) | [PR #10082](https://github.com/qgis/QGIS/pull/10082) | nie jest potrzebne |
| Zawijanie tekstu nie działa w podpowiedziach mapy | [#21388](https://issues.qgis.org/issues/21388) | [PR #10081](https://github.com/qgis/QGIS/pull/10081) | Zamknij |
| Style zapisane w plikach QML o tej samej nazwie co warstwa nie są już automatycznie wczytywane | [#21691](https://issues.qgis.org/issues/21691) | [PR #14660](https://github.com/qgis/QGIS/pull/14660) | Zamknij |
| QGIS 3.4.6 uległ awarii podczas mojej próby klasyfikacji warstwy | [#21693](https://issues.qgis.org/issues/21693) | [PR #29951](https://github.com/qgis/QGIS/pull/29951) | Zamknij |
| Tabela stała nie działa w filtrze zdefiniowanym przez użytkownika (SAGA) | [#29999](https://github.com/qgis/QGIS/issues/29999) | [PR #30001](https://github.com/qgis/QGIS/pull/30001) | Zamknij |
| Wersjonowanie w DB Manager: widok \_current nie ma klucza głównego | [#25888](https://github.com/qgis/QGIS/issues/25888) | [PR #30045](https://github.com/qgis/QGIS/pull/30045) |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Alexander Bruy](https://bruy.me/)
### Funkcja: Poprawki błędów autorstwa Victora Olayi
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Opcja \"iteruj\" w przetwarzaniu już nie działa | [#21524](https://issues.qgis.org/issues/21524) | [Propozycja zmian #10078](https://github.com/qgis/QGIS/pull/10078) |  |
| błąd typu parametru w filtrze Gaussa SAGA | [#21797](https://issues.qgis.org/issues/21797) | [Zatwierdzenie](https://github.com/qgis/QGIS/commit/83e6dd3efe302de4749d68be23217d8dd4e667d2) |  |
| Macierz odległości nie zachowuje typu ani dokładności danych wejściowej warstwy punktowej w trybie liniowym (N\*k x 3) | [#21501](https://issues.qgis.org/issues/21501) |  |  |
| Algorytm przetwarzania \"Utwórz wirtualną warstwę wektorową\" nie działa teraz w niektórych przypadkach | [#21519](https://issues.qgis.org/issues/21519) | [Propozycja zmian #10083](https://github.com/qgis/QGIS/pull/10083) |  |
| Kalkulator rastrów SAGA wczytuje więcej siatek, niż wybrano, gdy w XGRIDS podano plik sdat | [#22131](https://issues.qgis.org/issues/22131) | [Propozycja zmian #10085](https://github.com/qgis/QGIS/pull/10085) |  |
| Warstwy liniowej utworzonej przez „Eksportuj zaznaczone obiekty” nie można wybrać w modelarzu graficznym | [#21705](https://issues.qgis.org/issues/21705) | [Propozycja zmian #10093](https://github.com/qgis/QGIS/pull/10093) |  |
| Błąd przetwarzania wsadowego w r.mapcalc.simple | [#29822](https://github.com/qgis/QGIS/issues/29822) |  |  |
| Pomoc dla algorytmów niewidoczna w modelarzu | [#21536](https://issues.qgis.org/issues/21536) |  |  |
| Poprawki błędów związanych z interfejsem przetwarzania wsadowego, niepowiązane z żadnym zgłoszeniem błędu. Są to regresje wprowadzone w ostatnich zmianach, które znalazłem podczas pracy nad innym problemem | [PR #29948](https://github.com/qgis/QGIS/pull/29948) |  |  |
|  | [PR #29950](https://github.com/qgis/QGIS/pull/29950) |  |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował Victor Olaya
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Sterownik ENVI ignoruje metadane \"geo point\" (GCP) podczas odczytu | [#1528](https://github.com/OSGeo/gdal/issues/1528) | [Zmiana](https://github.com/rouault/gdal/commit/f2f29cd3a7708a4a9553f127b2d19b3cd72f9180) |  |
| Żądanie WFS GetFeature kończy się błędem przy użyciu parametru TypeNames | [#21768](https://issues.qgis.org/issues/21768) | [PR #29946](https://github.com/qgis/QGIS/pull/29946) | Zamknij |
| Nie można automatycznie wczytać pliku GPX po jego utworzeniu — QGIS 3.4.7 QGIS 3.6.2 | [#22005](https://issues.qgis.org/issues/22005) | [PR #29947](https://github.com/qgis/QGIS/pull/29947) | Zamknij |
| Nie można utworzyć tymczasowej pamięci podręcznej SpatiaLite | [#29819](https://github.com/qgis/QGIS/issues/29819) | [PR #29949](https://github.com/qgis/QGIS/pull/29949) | Zamknij |
| Zamknięty okrąg w poligonie krzywoliniowym PostGIS nie jest wyświetlany | [#29895](https://github.com/qgis/QGIS/issues/29895) | [PR #30010](https://github.com/qgis/QGIS/pull/30010) | Zamknij |
| Napraw zapis MultiPolygon/MultiSurface w formacie GeoJSON | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | Niepotrzebne |
| Obiekty Multipatch nie są już wyświetlane | [#29376](https://github.com/qgis/QGIS/issues/29376) | [PR #30024](https://github.com/qgis/QGIS/pull/30024) | Zamknij |
| Liczne problemy i zakleszczenia przy korzystaniu z WFS | [#29258](https://github.com/qgis/QGIS/issues/29258) | [PR #30026](https://github.com/qgis/QGIS/pull/30026) | Zamknij |
| Dostawca WFS: nie pozostawiaj otwartego okna dialogowego postępu pobierania | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | Zamknij |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| problemy w osadzonych warstwach | [#29678](https://github.com/qgis/QGIS/issues/29678) | [PR #9993](https://github.com/qgis/QGIS/pull/9993) i [PR #10004](https://github.com/qgis/QGIS/pull/10004) |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Edycja obiektu GeoPackage ze spacjami w nazwach pól może spowodować awarię QGIS | [#29630](https://github.com/qgis/QGIS/issues/29630) | [PR #29997](https://github.com/qgis/QGIS/pull/29997) | Do zrobienia |
| Awaria podczas aktualizacji warstwy pg | [#29814](https://github.com/qgis/QGIS/issues/29814) | duplikat | N/A |
| Brak typu pliku XMDF w wersji Madiera 3.4.5 | [#29381](https://github.com/qgis/QGIS/issues/29381) | nieprawidłowy | N/A |
| Kalkulator siatki: awaria po kliknięciu przycisku \'Wszystkie czasy wybranego zestawu danych\' | [#30003](https://github.com/qgis/QGIS/issues/30003) | [PR #30005](https://github.com/qgis/QGIS/pull/30005) | N/A |
| Awaria podczas edycji pól | [#29200](https://github.com/qgis/QGIS/issues/29200) | nie udało się odtworzyć | N/A |
| Zamknięcie edytora wierzchołków powoduje awarię aplikacji | [#30028](https://github.com/qgis/QGIS/issues/30028) | [PR #30030](https://github.com/qgis/QGIS/pull/30030) | Do zrobienia |
| Awaria odłączonego widoku 3D \[macOS\] | [#29169](https://github.com/qgis/QGIS/issues/29169) | nie udało się odtworzyć |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.4 (GitHub) |
| --- | --- | --- | --- |
| Brak przyciągania podczas wybierania punktu obrotu | [#29706](https://github.com/qgis/QGIS/issues/29706) | duplikat / nie jest błędem |  |
| Awarie podczas pracy z etykietami w pamięci zewnętrznej i właściwościami definiowanymi przez dane | [#30078](https://github.com/qgis/QGIS/issues/30078) | nie udało się odtworzyć |  |
| Usprawnij zaawansowaną digitalizację z użyciem kąta | [#30133](https://github.com/qgis/QGIS/issues/30133) | to nie jest błąd |  |
| Napraw zmianę kształtu dla przyciągniętego punktu ze współrzędną Z | [PR #30108](https://github.com/qgis/QGIS/pull/30108) |  |  |

Tę funkcję sfinansowali [darczyńcy i sponsorzy QGIS.ORG](https://www.qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://oslandia.com/en/)

{{<content-end >}}
