---
HasBanner: false
draft: false
releaseDate: '2024-10-25'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.40
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.40{#changelog340 }
![](images/projects/83f1bc659777bc49e8e237625dfaa08f054e929c.png)

Data wydania: 2024-10-25

Projekt QGIS z ogromną radością ogłasza wydanie QGIS 3.40, które udoskonala możliwości platformy zarówno dla specjalistów w dziedzinie danych geoprzestrzennych, jak i pasjonatów, oraz podkreśla zaangażowanie w dostarczanie użytkownikom przełomowych narzędzi do eksploracji przestrzennej.

To wydanie przynosi znaczne postępy w zarządzaniu kolorami, opisane w [QEP283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283): wprowadza obsługę kolorów CMYK oraz definiowanie profili kolorów International Color Consortium (ICC) do wykorzystania w widżetach, wyrażeniach i procesach pracy związanych z kartografią, aby zapewnić dokładne odwzorowanie kolorów na różnych rodzajach nośników.

Ponadto QGIS oferuje teraz natywną integrację ze źródłami danych [STAC](https://stacspec.org/en/), ułatwiając dostęp do zdalnych źródeł danych przez przeglądarkę QGIS. Nowa funkcja pozwala przechowywać własne wyrażenia i metody PyQGIS bezpośrednio w plikach projektu, dając użytkownikom większą elastyczność w procesach obsługi danych. Funkcja ta otworzy również nowe możliwości usprawniania automatyzacji i z pewnością zwiększy produktywność oraz ułatwi płynniejszą współpracę w zespołach.

To wydanie zawiera również wiele innych nowych funkcji, w tym ulepszenia etykietowania, widoków 3D, obsługi sieci, tabel atrybutów i wielu innych obszarów.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć [film z najważniejszymi nowościami w serwisie YouTube](https://www.youtube.com/watch?v=2Pk-etS1HNo).

[![](https://img.youtube.com/vi/2Pk-etS1HNo/0.jpg)](https://www.youtube.com/watch?v=2Pk-etS1HNo)

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt większe lub mniejsze kwoty, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby poznać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.
## Narzędzia mapy
### Funkcja: Uwzględnianie pionowego układu odniesienia warstwy/projektu w wynikach identyfikacji
Gdy warstwa wektorowa i projekt mają zdefiniowane różne pionowe układy odniesienia, dla zidentyfikowanych obiektów uwzględniana jest również wartość Z przeliczona do układu odniesienia projektu.

![](images/entries/2249cc72d87c0b0542213451037df8bbefbad6ba.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Wyświetlanie relacji odwołujących się do obiektu w narzędziu identyfikacji
W poprzednich wydaniach QGIS podczas przeglądania obiektu za pomocą narzędzia identyfikacji użytkownikom wyświetlano tylko relacje wskazywane (powiązane obiekty, na które wskazuje bieżący obiekt). Dodano obsługę wyświetlania relacji odwołujących się (powiązanych obiektów, które odwołują się do bieżącego obiektu), a relacje są teraz obsługiwane na dowolnym poziomie zagnieżdżenia.

Ponadto wprowadzono szereg zmian w obsłudze powiązanych obiektów w narzędziu identyfikacji, w tym:
- zapobieganie powielaniu odwołań do relacji
- wczytywanie relacji dopiero po rozwinięciu węzła (co zapobiega 'eksplozji' wczytywania powiązanych odwołań)
- przełącznik do włączania i wyłączania odwołań do relacji
- pozycja „Identyfikuj obiekt” w menu kontekstowym, umożliwiająca wczytanie zagnieżdżonego powiązanego obiektu na główny poziom kontekstu narzędzia identyfikacji

![](images/entries/c9580e44b7f4f2ec945843c468b661ded749b8a5.webp)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
## Interfejs użytkownika
### Funkcja: Opcja domyślnego automatycznego dopasowywania szerokości wszystkich kolumn przy otwieraniu tabeli atrybutów
Nowa opcja na zakładce Źródła danych w oknie ustawień (otwieranym z menu Ustawienia) pozwala skonfigurować QGIS tak, aby przy każdym otwarciu tabeli atrybutów szerokość jej kolumn była dopasowywana do zawartości.

![](images/entries/eb2cc3cadf1ebb453de585e564fb0a56ff1c6ccf.gif)

Tę funkcję opracował [Ben Wirf](https://github.com/benwirf)
### Funkcja: Przycisk „Duplikuj” w oknie dialogowym akcji
W oknie dialogowym akcji we właściwościach warstwy dodano przycisk „Duplikuj”.

![](images/entries/6f0479c9233e8193625e98494da97029a6d0d30b.webp)

Funkcję opracował(a) [Speedrace4](https://github.com/Speedrace4)
## Styl
### Funkcja: Kategorie stylów dla warstw rastrowych
QGIS obsługuje teraz kategorie przy kopiowaniu właściwości i stylów między warstwami rastrowymi (zamiast wymuszać użycie `AllStyleCategories` jak dotychczas) i obejmuje następujące kategorie danych rastrowych:
- `LayerConfiguration`
- `Temporal`
- `Elevation`
- `MapTips`
- `Notes`
- `CustomProperties`
- `Symbology`
- `Rendering`

Ponadto style te są obsługiwane przy imporcie i eksporcie plików definicji warstw i stylów QML/SLD, dzięki czemu zarządzanie warstwami rastrowymi jest bardziej spójne z obsługą warstw wektorowych.

![](images/entries/0a6aeadd40690988d3560966b673045e568f86a7.webp)

Tę funkcję sfinansował [kanton Solura](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Nowość: Dodano typ warstwy symbolu „Referencjonowanie liniowe”
Ten nowy typ warstwy symbolu umożliwia umieszczanie etykiet tekstowych w regularnych odstępach wzdłuż linii (lub w położeniach odpowiadających istniejącym wierzchołkom). Położenia można obliczać na podstawie odległości kartezjańskich lub interpolować na podstawie wartości z/m.

Dostępne możliwości:
- Etykiety można umieszczać w stałych odstępach mierzonych odległością kartezjańską w 2D, w regularnych odstępach obliczanych przez interpolację liniową na podstawie wartości Z lub M w geometriach albo w istniejących wierzchołkach
- Etykiety mogą pokazywać skumulowaną odległość lub interpolowaną liniowo wartość Z/M
- Do rysowania etykiet wykorzystywany jest moduł renderujący tekst, dzięki czemu etykiety mają dostęp do pełnego zakresu jego funkcji (w tym buforów, cieni itp.)
- Do formatowania liczb jako ciągów znaków wykorzystywane są klasy formatów liczbowych QGIS, dzięki czemu użytkownicy mają pełny zakres ustawień pozwalających dostosować np. liczbę miejsc dziesiętnych
- Opcjonalne ustawienie „Pomiń wielokrotności”. Po jego ustawieniu etykiety będące wielokrotnością podanej wartości będą pomijane. Pozwala to tworzyć złożone etykiety referencjonowania liniowego, np. gdy symbol ma dwie warstwy symbolu tego typu: jedną ustawioną tak, by umieszczać etykiety co 100m małą czcionką, z pominięciem wielokrotności 1000, a drugą — co 1000m dużą, pogrubioną czcionką
- Etykiety są renderowane pod kątem obliczanym przez uśrednienie przebiegu linii, dzięki czemu drobne, ostre załamania nie powodują nieestetycznego obrotu etykiet
- Opcjonalnie w punktach odniesienia na linii można umieszczać znaczniki, wykorzystując pełne możliwości symbolu znacznika QGIS (pozwala to np. wyświetlić poprzeczną kreskę w etykietowanym punkcie, tworząc linię w stylu „linijki”)
- Sterowanie na podstawie danych odstępami rozmieszczenia etykiet, ustawieniem pomijania wielokrotności, widocznością znaczników i długością odcinka do obliczania średniego kąta

Uwagi:
- Przy rozmieszczaniu lub etykietowaniu na podstawie odległości odległości są obliczane wyłącznie w 2D, metodą kartezjańską, w oryginalnym układzie współrzędnych warstwy. W przyszłości można by rozszerzyć tę funkcję o ustawienia umożliwiające obliczanie odległości kartezjańskich w 3D lub odległości elipsoidalnych.

![](images/entries/ac3d8027aaa1dce55a600831bbe0a51d890f9206.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://www.qgis.ch/de/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Implementacja interpolacji palety kolorów w modelu CMYK
Tę funkcję sfinansowała Bordeaux Métropôle

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Podgląd kolorów CMYK
Podglądy kolorów CMYK będą wyświetlać wartość koloru w postaci listy wartości zmiennoprzecinkowych

![](images/entries/bf96aab2e61c942bc43fbdab4f00d3f90ad5818d.webp)

Tę funkcję sfinansowała Métropôle de Bordeaux

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Wybór składowej koloru jako wartości zmiennoprzecinkowej
Widżet koloru w QGIS umożliwia teraz wybór składowej koloru jako wartości zmiennoprzecinkowej z 2 miejscami po przecinku

![](images/entries/ac91b68a5cbaf6376aa12091077f7b5133d2049b.webp)

Tę funkcję sfinansowała Bordeaux Métropôle

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Możliwość stosowania symboli znaczników w punkcie końcowym odnośników w stylu dymku
Umożliwia renderowanie symbolu znacznika pod punktem końcowym odnośnika dymkowego. Dzięki temu odnośniki dymkowe mogą wyglądać tak samo jak elementy starszego mechanizmu adnotacji.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Bufory symboli znaczników
QGIS obsługuje teraz „bufory” symboli znaczników. Podobnie jak bufory etykiet, bufory znaczników tworzą efekt otoczki wokół symboli znaczników, aby zwiększyć ich czytelność na różnych tłach.

Bufory są definiowane na poziomie symbolu (a nie poszczególnych warstw symbolu), a do ich obliczania i rysowania wykorzystywany jest kształt WSZYSTKICH warstw symbolu znacznika. Dzięki temu bardzo łatwo je skonfigurować, ponieważ ręczne uzyskanie tego samego efektu wymagałoby wielokrotnego powielania warstw symbolu i ich ustawień!

Ta zmiana ma na celu wypełnienie jednej z (bardzo nielicznych!) pozostałych dużych luk w możliwościach symbolizacji między ArcMap a QGIS — ArcMap od dziesięcioleci obsługuje jednokolorowe „otoczki” znaczników.

![](images/entries/391b7def075a5dcdc026d0e625bb3f6483bc580a.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa tolerancji wartości pikseli w QgsRasterTransparency
Umożliwia traktowanie jako przezroczystych także pikseli, których składowe koloru nieznacznie odbiegają od określonych wartości RGB

Przydatne w przypadku fotografii lub skompresowanych rastrów, w których trzeba nadać przezroczystość zakresowi wartości kolorów.

![](images/entries/73a7b62e6c22c27056a35c9d827f8ac3955f7b57.webp)

Tę funkcję sfinansowała firma [Middle Third Geological](https://www.linkedin.com/in/deryk-forster-44a415104/?original_referer=https%3A%2F%2Fwww%2Egoogle%2Ecom%2F&originalSubdomain=au)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Przypisy
### Funkcja: Automatyczna konwersja adnotacji SVG i tekstowych na elementy warstwy adnotacji podczas wczytywania projektu
Usprawniliśmy pracę z projektami zawierającymi starsze elementy adnotacji. W poprzednich wersjach QGIS starsze elementy adnotacji (tekst, html, svg i formularz) nie zostały przeniesione do nowego mechanizmu, co wpływało na pracę z nimi. W wersji 3.40 skupiliśmy się na elementach o wyższym priorytecie — tekście i svg — dzięki czemu mechanizm został zaktualizowany, a brakujące funkcje dodane. Teraz podczas wczytywania starych projektów wszystkie stare adnotacje SVG i tekstowe zostaną automatycznie przekształcone (bez powiadamiania) w elementy adnotacji nowszych typów: obraz i tekst w prostokącie.
- Przy okazji naprawiono różne błędy i dodano następujące funkcje:
- Odnośniki dla adnotacji, w tym tekstu w punkcie, tekstu w prostokącie i obrazów.
- Symbol znacznika rysowany jako część odnośnika w stylu „dymek”
- Powiązana „warstwa widoczności” dla adnotacji
- Widżet edytora tekstu sformatowanego umożliwiający interaktywne tworzenie treści HTML dla tekstu w punkcie i tekstu w prostokącie
- Uporządkowanie interfejsu użytkownika

Tę funkcję sfinansowano w ramach [Programu Grantowego QGIS 2024](https://github.com/qgis/PSC/issues/60)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dodanie obsługi odnośników dla elementów tekstu w punkcie, tekstu w prostokącie i obrazów
Umożliwia tworzenie linii odnośników (lub odnośników w formie dymków), które łączą tekst z lokalizacją na mapie. Aby utworzyć odnośnik, użytkownik zaznacza element tekstowy, a następnie przeciąga środkowy węzeł x do żądanego punktu końcowego odnośnika.

Style odnośników można modyfikować w panelu stylizacji warstw.

![](images/entries/87e3c18cbb4eb5bdb2ee4a2a690ffbb1f6ae2bde.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dodanie opcji powiązanej warstwy dla warstw adnotacji
Zgodnie z [QEP\#269](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/269) na stronie renderowania warstw adnotacji dodano nowe ustawienie „Powiązana warstwa”. Pozwala ono użytkownikom opcjonalnie wskazać warstwę, od której widoczności zależy widoczność warstwy adnotacji. Po jej wskazaniu adnotacje będą rysowane tylko wtedy, gdy powiązana warstwa jest widoczna na mapie.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dodanie obrazu jako typu elementu adnotacji
Umożliwia renderowanie obrazów SVG lub rastrowych jako elementów warstwy adnotacji. Dostępne ustawienia obejmują:
- Blokowanie proporcji obrazu
- Rysowanie z symbolem tła
- Rysowanie z symbolem obramowania
- Obrazy powiązane lub osadzone
- Renderowanie z rozmiarami zależnymi od skali lub stałymi

![](images/entries/14d168314617843058d4cfe38b8c15abb96114b4.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Funkcję opracował [Nyall Dawson (North Road)] (https://north-road.com)
## Etykietowanie
### Funkcja: Obsługa wyrównania w poziomie w etykietach HTML
W przypadku etykiet wielowierszowych umożliwia to użycie jednego z następujących rozwiązań:
- Atrybuty HTML
- CSS "text-align: xxx"
- Niektóre znaczniki tekstowe HTML

Obsługiwane są wyrównanie do lewej, do prawej, do środka oraz justowanie

Wyrównanie w poziomie można stosować wszędzie tam, gdzie renderowany jest tekst HTML, Z WYJĄTKIEM etykiet zakrzywionych (ponieważ są one ograniczone do tekstu jednowierszowego)

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Formatowanie nagłówków HTML w etykietach HTML
Etykiety HTML obsługują teraz znaczniki nagłówków (h1/h2/.../h6) oraz powiązane z nimi formatowanie.

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dodanie obsługi właściwości CSS word-spacing w etykietach HTML
W QGISm dodano obsługę właściwości CSS word-spacing w etykietach HTML i innych miejscach, w których można stosować formatowanie tekstu HTML. Umożliwia to używanie reguł CSS takich jak "word-spacing: 12" do zwiększania odstępów między wyrazami we fragmencie tekstu HTML. Odstępy między wyrazami są zawsze traktowane jako wartości wyrażone w punktach.

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Implementacja reguł silnika etykietowania
Zgodnie z [QEP\#299](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/299) zaimplementowano nową strukturę API do ustawiania zaawansowanych reguł silnika etykietowania w projekcie, obejmującą na początek 4 typy reguł:
- QgsLabelingEngineRuleMinimumDistanceLabelToFeature: zapobiega umieszczaniu etykiet zbyt *blisko* obiektów z innej warstwy
- QgsLabelingEngineRuleMaximumDistanceLabelToFeature: zapobiega umieszczaniu etykiet zbyt *daleko* od obiektów z innej warstwy
- QgsLabelingEngineRuleMinimumDistanceLabelToLabel: zapobiega umieszczaniu etykiet zbyt blisko etykiet z innej warstwy
- QgsLabelingEngineRuleAvoidLabelOverlapWithFeature: zapobiega umieszczaniu etykiet tak, by nakładały się na obiekty z innej warstwy

Należy pamiętać, że pierwsze 3 reguły wymagają kompilacji opartej na GEOS &gt;= 3.10 i nie są dostępne w kompilacjach ze starszą wersją GEOS.

Zaimplementowano również rejestr do przechowywania dostępnych klas reguł oraz serializację reguł i konfiguracji w projektach QGIS.

![](images/entries/f65ac82ccaa14f9017904db8badb25afc6e87bc5.webp)

Tę funkcję sfinansowała firma Rubicon Concierge Real Estate

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa znaczników img w tekście etykiet HTML
Umożliwia używanie znaczników img w treści etykiet HTML. Obowiązują następujące zasady:
- Ścieżkę obrazu ustawia się za pomocą atrybutu src="xxx". Dozwolone są ścieżki lokalne, HTTP oraz zakodowane w base64
- Można użyć dowolnego formatu obrazu odczytywanego przez QGIS
- Rozmiary obrazów można określić za pomocą atrybutów width="\#\#" i height="\#\#". Jeśli szerokość lub wysokość nie zostanie określona, zostanie automatycznie obliczona na podstawie oryginalnego rozmiaru obrazu
- Jeśli podano szerokość lub wysokość, przyjmuje się, że są wyrażone w PUNKTACH
- Ustawienia CSS width/height NIE są uwzględniane (jest to ograniczenie Qt)
- Obrazy nie są obsługiwane w etykietach z tekstem biegnącym po krzywej
- Obrazy są umieszczane wyłącznie w wierszu tekstu, obrazy opływane tekstem nie są obsługiwane

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Kartodiagram
### Nowość: Wprowadzenie diagramów skumulowanych
Diagramy skumulowane pozwalają zestawiać wiele sąsiadujących ze sobą (w poziomie lub w pionie) „diagramów podrzędnych” dla pojedynczego obiektu, umożliwiając tworzenie złożonych diagramów, takich jak piramidy ludności.

Implementacja wprowadza wiele nowych ustawień konfiguracji diagramów skumulowanych i diagramów podrzędnych, a modalne okno dialogowe ustawień diagramów przeniesiono do dokowalnego panelu stylizacji.

![](images/entries/798c8f7ffe9acd928e7df5820212b39f22ef42fd.webp)

Tę funkcję sfinansował [Landesamt für Vermessung und Geoinformation (LVG) Vorarlberg we współpracy ze szwajcarską grupą użytkowników QGIS.](https://vorarlberg.at/-/landesamt-fuer-vermessung-und-geoinformation-l-1)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Siatka
### Nowość: Interfejs graficzny do dodawania warstw Quantized Mesh
Dodano nowe elementy interfejsu graficznego do wczytywania źródeł danych i warstw Quantized Mesh w panelu przeglądarki QGIS oraz w Menedżerze źródeł danych.

![](images/entries/9873b9077c396a54266bed908c8b68a46e5ecd5c.webp)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [David Koňařík](https://github.com/dvdkon)
## Renderowanie
### Funkcja: Obsługa wielu źródeł kafelków wektorowych
Rozszerzono możliwości QGIS w zakresie wczytywania kafelków wektorowych, które zawierają wiele źródeł/ adresów URL w ramach jednej definicji stylu.

![](images/entries/c52b6dfb4751aed9c39b719d8d4c44c3eaec3a32.webp)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
## Funkcje 3D
### Funkcja: Uwzględnianie ustawień pionowego układu współrzędnych warstwy wektorowej w widokach mapy 3D
Konfiguracja pionowego układu współrzędnych na poziomie warstwy będzie uwzględniana w widokach mapy 3D, pod warunkiem że w projekcie ustawiono niegeograficzny układ współrzędnych 2D oraz pionowy układ współrzędnych.

Należy pamiętać, że dotyczy to tylko nowo tworzonych widoków mapy 3D, a obecnie użytkownicy nie mają dostępu do ustawienia pozwalającego zmienić układ współrzędnych istniejących widoków mapy 3D.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Odległość przycinania sceny 3D
Nowa opcja ustawiania `gl_clipistance` w widokach 3D pozwoli odpowiednio odfiltrować wierzchołki obiektów znajdujące się poza wyznaczonym zasięgiem, skutecznie przycinając widok w wielu płaszczyznach.

Tym ustawieniem steruje się za pomocą metod `enableClipping()` i `disableClipping()` obiektów `Qgs3DMapScene`.

![](images/entries/4ec6126f373e56755809edbabc74b0cd5a5ee160.webp)

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## Układy wydruku
### Funkcja: Dodanie obsługi łączenia komórek w tabelach tworzonych ręcznie
Umożliwia łączenie sąsiadujących komórek w elementach układu będących tabelami tworzonymi ręcznie.

W edytorze tabeli zaznacz wiele komórek tworzących prostokąt, a następnie w menu Tabela kliknij „Połącz zaznaczone komórki”. Połączone komórki można rozdzielić za pomocą polecenia „Podziel zaznaczone komórki” w menu.

![](images/entries/12309cc445c6d00d56ef0f724be0828bb3e094d0.webp)

Tę funkcję sfinansowano dzięki FLYGHT7

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Generowanie prawidłowych plików PDF/X-4
Zgodnie z [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283) QGIS wygeneruje poprawny plik PDF/X-4, jeśli ustawiono przestrzeń barw

Tę funkcję sfinansowała Bordeaux Métropôle

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Dodano opcję ustawiania nazwy grupy dla elementów w geoprzestrzennym pliku PDF
To nowe ustawienie, znajdujące się w sekcji „Renderowanie” elementu układu, pozwala użytkownikom ustawić opcjonalną „nazwę grupy” używaną przy eksporcie do geoprzestrzennego pliku PDF. Po jej ustawieniu w wyeksportowanym geoprzestrzennym pliku PDF zostanie utworzona odpowiednia grupa w drzewie warstw, a element będzie widoczny tylko wtedy, gdy ta grupa będzie zaznaczona.

Pozwala to osobom przeglądającym geoprzestrzenny plik PDF wybiórczo wyświetlać treści jako grupę. Na przykład dodatkowe treści układu, takie jak etykiety opisowe lub legendy, mogą być wyświetlane tylko wtedy, gdy warstwy z danej grupy są widoczne, co znacznie zwiększa elastyczność eksportu do geoprzestrzennego pliku PDF.

![](images/entries/a0f64c99c2a62dee9681d01dec7a39d991377a85.webp)

Tę funkcję sfinansowała firma Rubicon Concierge Real Estate Services

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano właściwości strony do menu głównego układu
Do menu głównego w interfejsie układu wydruku dodano opcję otwierania właściwości strony.

![](images/entries/44407afcb40294680e8aad845bb2cf0060cfe034.webp)

Tę funkcję opracował [Vedran Stojnović](https://github.com/phidrho)
### Funkcja: Dodano opcję wyboru metody obliczania skali dla podziałek w układzie
Dodano nową opcję wyboru zdefiniowanej przez użytkownika metody obliczania skali mapy w układach wydruku. Udostępnia ona następujące ustawienia obliczania skali:
- wzdłuż dolnej krawędzi ramki mapy
- wzdłuż środka ramki mapy
- wzdłuż górnej krawędzi ramki mapy
- jako średnia ze wszystkich trzech pomiarów

Domyślnie nowe podziałki będą korzystać z metody uśredniania (zamiast wcześniej używanej metody „wzdłuż dolnej krawędzi”), co pozwoli lepiej obsługiwać sytuacje, w których nie można obliczyć skali u góry lub u dołu mapy (np. gdy górna lub dolna część mapy wykracza poza obszary poprawnego stosowania układu współrzędnych mapy).

![](images/entries/ff809eacb3e8701d38d43292ae3d5694cb16076d.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wyrażenia
### Nowość: Dodano format liczbowy „Własne wyrażenie”
Ten format liczbowy pozwala użytkownikom tworzyć własne wyrażenia QGIS do formatowania liczb. Wyrażenie może używać zmiennej @value do pobrania wartości, która ma zostać sformatowana, a następnie dowolnej standardowej funkcji wyrażeń QGIS, aby sformatować ją w żądany sposób.

Można go używać wszędzie tam, gdzie akceptowany jest QgsNumericFormat, na przykład w podziałkach w układach, wykresach wysokości, tabelach w układach i legendach palet kolorów

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Dodano wyrażenia line\_interpolate\_point\_by\_m i line\_locate\_m
Do silnika wyrażeń dodano dwie nowe funkcje do pracy z wartościami M wzdłuż linii:
- `line_interpolate_point_by_m`: zwraca geometrię punktu o pasującej wartości m, interpolowanego wzdłuż linii zawierającej wymiar m.
- `line_locate_m`: zwraca odległość od początku linii do miejsca, w którym znaleziono pasującą wartość m.

Funkcje te są przydatne podczas pracy z danymi czasowymi (takimi jak linia reprezentująca ślad GPS, w której wartość M reprezentuje wartość epoki) i można je skutecznie wykorzystywać wraz z kontrolerem czasu do tworzenia pięknych animacji, które wcześniej trudniej było uzyskać.

![](images/entries/43d4feab4f7d4fb0fe167c7120b19a7cae13fc47.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Rozszerzona obsługa wartości kolorów
Zgodnie z [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283) nowe funkcje wyrażeń umożliwiają pobieranie kolorów. Należą do nich:
- color\_rgbf
- color\_cmykf
- color\_hsvf
- color\_hslf

Funkcje te różnią się od istniejących funkcji wyrażeń służących do pobierania kolorów (np. color\_rgb) tym, że zwracają wartości kolorów o innych wewnętrznych typach danych. Poprawia to wydajność i wierność odwzorowania dzięki unikaniu zbędnych konwersji kolorów w określonych kontekstach, takich jak zapisywanie plików PDF z natywnymi kolorami CMYK uzyskanymi z wartości wyrażeń.

Tę funkcję sfinansowała Bordeaux Métropôle

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Użytkownicy mogą zapisywać funkcje wyrażeń w pliku projektu QGIS
W oknie dialogowym kreatora wyrażeń dostępny jest teraz nowy element `[Project Functions]`, który umożliwia programowi QGIS przechowywanie własnych funkcji zdefiniowanych przez użytkownika, osadzonych w pliku projektu.

Ogranicza to potrzebę ręcznego udostępniania fragmentów kodu w Pythonie i kopiowania ich do katalogu profilu użytkownika lub importowania do okna dialogowego kreatora wyrażeń.

Funkcje projektu są usuwane z pamięci po zamknięciu projektu, a funkcje użytkownika są ponownie wczytywane, aby uniknąć ewentualnego nadpisania przez aktywowane funkcje projektu.

Ze względów bezpieczeństwa w ustawieniach użytkownika można określić, czy te funkcje mają być wczytywane przy otwieraniu projektu — na takich samych zasadach jak w przypadku zarządzania makrami projektu.

![](images/entries/fb459ca9362a65771713ed9b571b12a265e0b45d.webp)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Nowość: Dodanie informacji o dostępnym „dialekcie wyrażeń” do okna dialogowego filtra
Kreator zapytań służący do wprowadzania wyrażeń filtrujących dla warstw wektorowych wyświetla teraz obsługiwany dialekt wyrażeń.

![](images/entries/1bd0096fbd0fac4d612b2ca98bc7ef86cedac36e.webp)

Ta funkcja została sfinansowana przez WhereGroup GmbH.

Tę funkcję opracował [Hannes](https://github.com/kannes)
### Nowość: Dodanie funkcji project\_color\_object i ramp\_color\_object
Zgodnie z [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283) nowe funkcje wyrażeń umożliwiają ustawianie kolorów projektu i palet kolorów za pomocą wartości CMYK w wyrażeniach

Ta funkcja została sfinansowana przez Bordeaux Metropole

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Wektoryzacja
### Funkcja: Dodanie narzędzia digitalizacji punktów przecięcia okręgów
Nowe narzędzie zaawansowanej digitalizacji umożliwia użytkownikom wskazanie/ digitalizację punktu na przecięciu dwóch okręgów

Aby obsłużyć tę funkcję, API QGIS rozszerzono o nową klasę abstrakcyjną, która ułatwi rozwijanie podobnych rozwiązań „COGO” w przyszłości, a także udostępniono wiązania Pythona do tworzenia zaawansowanych narzędzi i wtyczek do digitalizacji.

![](images/entries/990ee4bd78f0d0732ca02562ce953bed4c9443a8.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Wizualne prowadnice konstrukcyjne do zaawansowanej digitalizacji
Do dokowanego widżetu zaawansowanej digitalizacji dodano wizualne prowadnice konstrukcyjne, rozbudowując istniejący tryb konstrukcyjny CAD.

Podczas rejestrowania prowadnic konstrukcyjnych QGIS będzie renderować wszystkie wykonane kroki konstrukcyjne jako linie przerywane, które pozostaną widoczne tak długo, jak długo włączona będzie zaawansowana digitalizacja. Do prowadnic można przyciągać, co pozwala rozpoczynać kolejne kroki konstrukcyjne także w środku wcześniejszej sekwencji kroków.

Prowadnice konstrukcyjne są przechowywane w warstwie wektorowej udostępnianej przez dokowany widżet zaawansowanej digitalizacji, co pozwala na dalsze dostosowywanie prowadnic za pomocą innych procesów aplikacji, takich jak wtyczki Pythona.

![](images/entries/d77759a3bc23a050b3e8e9cc5a5d3bb5cc91dff3.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Zarządzanie danymi
### Funkcja: Możliwość ustawiania danych uwierzytelniających VSI podczas wczytywania warstw OGR/GDAL
Ustawienia danych uwierzytelniających VSI są teraz dostępne dla użytkownika podczas dodawania warstw wektorowych OGR/rastrowych GDAL z Menedżera źródeł danych. Pozwala to określać dane uwierzytelniające osobno dla każdej warstwy pobieranej z usług chmurowych (zamiast używać jednego zestawu danych uwierzytelniających przez całą sesję QGIS za pomocą zmiennej środowiskowej lub podobnego rozwiązania).

Wymaga GDAL 3.5+

![](images/entries/e824e2a5aef50de87656d6beced8ea0ae0f60e41.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Formularze i widżety
### Funkcja: Zmiana kolejności pól w oknach dialogowych tworzenia nowych warstw wektorowych
Podczas tworzenia nowej warstwy wektorowej, w tym warstwy tymczasowej oraz warstw shp, gpkg i SpatiaLite, użytkownicy będą teraz mogli zmieniać kolejność definicji pól.

![](images/entries/3623fff590c84705c9e75fa22c3e0cc9c537c9e0.webp)

Tę funkcję sfinansowała duńska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie ustawienia metadanych pozwalającego zastąpić klasę opakowującą widżet używaną dla parametru
Choć można było dodawać nowe klasy opakowujące widżety dla parametrów przetwarzania, nie można było zastępować standardowych klas opakowujących widżety zdefiniowanych dla poszczególnych typów parametrów.

Dodano nowe ustawienie metadanych parametru „widget\_type”, które pozwala programistom zastąpić standardową klasę opakowującą widżet dla danego parametru, zapewniając większą kontrolę nad oknami dialogowymi aplikacji.

`param.setMetadata( } )`

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
## Processing
### Funkcja: Algorytm „Otwórz plik lub URL”
Dodano prosty algorytm natywny umożliwiający otwieranie plików lokalnych za pomocą odpowiednich programów systemowych lub adresów URL w przeglądarce internetowej.

Przydatny w połączeniu z algorytmem „Pobierz plik” do otwierania pobranego pliku lub do wyświetlania wyników po wykonaniu modeli uruchamiających systemy zewnętrzne.

![](images/entries/2ab9a02e47e9d3dc7a0c4e1dc5f65d195244869b.webp)

Tę funkcję sfinansował [kanton Solura](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Funkcja: Dodanie typów parametrów przetwarzania dla pola powierzchni i objętości
Dodano typy parametrów przeznaczone dla wartości pola powierzchni i objętości.

Są one ściśle wzorowane na istniejącym typie parametru Odległość.

![](images/entries/8324f615ac89f6d617619f34f6cc37ee2ae55a2a.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zaktualizowane algorytmy „Informacje o danych wektorowych”
Algorytm przetwarzania GDAL do uzyskiwania informacji o danych wektorowych zmodyfikowano tak, aby obsługiwał dodatkowe parametry wiersza poleceń, a także udostępniono nowy algorytm **Informacje o danych wektorowych (JSON)**, który będzie używał opcji [`-json`](https://gdal.org/programs/ogrinfo.html#cmdoption-ogrinfo-json) programu ogrinfo do tworzenia pliku wynikowego JSON zawierającego informacje o warstwie lub zestawie danych.

![](images/entries/b890a9ff0af7e1ef313c620c48150f871f1177f0.webp)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funkcja: Możliwość dodawania narzędzi przetwarzania do Ulubionych
Dodano nową funkcję „Ulubione” dla algorytmów przetwarzania, która pozwala użytkownikom przypinać wybrane algorytmy na stałe do wydzielonej sekcji u góry panelu narzędzi, aby ułatwić do nich dostęp.

![](images/entries/2108d8a4104ef9d50f44a72171274469bde1e429.webp)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dodanie obsługi ustawień tworzenia rastrów w niektórych natywnych algorytmach przetwarzania
Do natywnych algorytmów przetwarzania dodano więcej ustawień tworzenia rastrów, aby zapewnić większą kontrolę nad formatem wyjściowym (poziom kompresji, generowanie pliku georeferencji itp.). Zmiana obejmuje następujące algorytmy:
- Statystyki komórki
- Raster o stałej wartości
- Eksport siatki
- Wypełnij brak danych
- Rozmywanie rastra
- Gęstość linii
- Losowy raster
- Filtr NMT (oparty na nachyleniu)
- Równe częstotliwości
- Operacje logiczne AND/OR na rastrach
- Pozycja w stosie rastrów
- Reklasyfikacja
- Przeskalowanie
- Zaokrąglony

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Obsługa przeciągania i upuszczania dla parametrów wielowarstwowych
Umożliwia przeciąganie warstw z przeglądarki QGIS lub eksploratora plików i upuszczanie ich na panelu dowolnego parametru wielowarstwowego. Przydaje się, gdy trzeba dodać wiele warstw i łatwiej jest je zaznaczyć poza oknem dialogowym przetwarzania.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Opcje projektu i programu
### Funkcja: Implementacja inteligentnego doboru rozmiaru pamięci podręcznej
QGIS lepiej teraz zarządza dyskową pamięcią podręczną danych sieciowych dzięki wykorzystaniu mechanizmu inteligentnego doboru rozmiaru pamięci podręcznej, stosowanego obecnie w nowoczesnych przeglądarkach internetowych.

Pozwala to dynamicznie dostosowywać rozmiar pamięci podręcznej do dostępnego miejsca na dysku, na którym jest przechowywana, i zapewni większości użytkowników domyślnie większą pamięć podręczną (oraz lepszą wydajność sieci), a także ograniczy obciążenie zewnętrznych dostawców i usług kafelków XYZ.

Użytkownicy mogą wyłączyć inteligentne dostosowywanie rozmiaru pamięci podręcznej na rzecz stałego rozmiaru w zaktualizowanym oknie dialogowym ustawień.

![](images/entries/80e1931b0152bfe035105520396a775b6f9bfbaf.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie widżetu wyboru pionowego układu współrzędnych do właściwości warstwy wektorowej
Warstwy wektorowe mogą teraz zawierać osobne ustawienia do konfiguracji pionowego układu odniesienia.

Podczas definiowania odniesienia pionowego warstwy aplikacja będzie działać tak samo jak w przypadku ustawień projektu, a mianowicie:
- Jeśli warstwa ma ustawiony układ współrzędnych 3D, widżet jest nieaktywny i wyświetlana jest informacja wyjaśniająca
- Jeśli warstwa ma ustawiony układ współrzędnych 2D, użytkownik może wybrać odpowiedni pionowy układ współrzędnych

Dodano informację wyjaśniającą, w których obszarach aplikacji uwzględniane są ustawienia pionowego układu współrzędnych, wraz z ostrzeżeniem dla użytkowników, że wtyczki i inne narzędzia mogą nie uwzględniać konfiguracji pionowego układu współrzędnych warstw.

![](images/entries/54fd7f19dfda59d13b32525efe28d75af4f72adc.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Widżet właściwości trybu kolorów projektu
We właściwościach projektu dodano widżety konfiguracyjne do zarządzania trybami kolorów i profilami kolorów na poziomie projektu.

Podczas wczytywania profilu ICC QGIS wymusi spójność między modelem kolorów a przestrzenią barw.

**Część widżetu dotycząca profilu ICC jest widoczna tylko wtedy, gdy QGIS został zbudowany z użyciem Qt 6.8.0 lub nowszego**

![](images/entries/c763da512666981c58d3fe8b5dbfa5982ff53d4b.webp)

Tę funkcję sfinansowało Bordeaux Métrôpole\*\*

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Wykresy profili
### Funkcja: Zmiana nazwy profilu wysokościowego
W podmenu Ustawienia widżetu Profil wysokościowy dodano pozycję „Zmień nazwę profilu”, która umożliwia użytkownikowi zmianę nazwy okna profilu.

![](images/entries/81d350164ce88101c33692b9665063970ce72791.webp)

Tę funkcję opracował [Simon](https://github.com/Simon-Lopez)
### Funkcja: Uwzględnianie pionowych układów odniesienia warstwy/mapy w profilach wysokościowych warstw wektorowych
Jeśli dla mapy i/lub warstwy skonfigurowano pionowy układ odniesienia (układ współrzędnych 3D), będzie on uwzględniany na wykresach profili

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Przeglądarka
### Funkcja: Dodanie interfejsu do wczytywania warstw MVT na podstawie samego adresu URL stylu
Jeśli warstwa kafelków wektorowych jest tworzona z adresem URL stylu, ale bez źródła, styl jest pobierany, a źródła są z niego wyodrębniane.

Oto przykład z warstwą korzystającą z dwóch źródeł: https://vectortiles.geo.admin.ch/styles/ch.swisstopo.lightbasemap.vt/style.json

https://github.com/user-attachments/assets/948db86c-e79f-40cd-9060-6bc84a31fc2a

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
### Funkcja: Dodanie możliwości duplikowania połączeń w panelu Przeglądarka
QGIS ma teraz działanie „Duplikuj połączenie” w menu kontekstowym połączeń w panelu Przeglądarka. Pozwala ono użytkownikom szybko utworzyć kopię połączenia z tym samym źródłem danych, gdy różni się tylko kilka szczegółów (na przykład inna baza danych PostGIS na tym samym serwerze).

![](images/entries/44b28c871c4d86b6f2c52b326fea88b7e8c1c24e.webp)

Tę funkcję sfinansowała firma [NaturalGIS](https://www.naturalgis.pt/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dostosowanie działań „Utwórz bazę danych” w menu kontekstowym GeoPackage
W poprzednich wersjach QGIS tworzenie nowej bazy danych SpatiaLite za pomocą tego działania powodowało utworzenie pustej bazy danych i dodanie nowego połączenia do panelu Przeglądarka, natomiast to samo działanie wykonane dla plików GeoPackage tworzyło bazę danych z warstwą.

Dodano nowe działania „Utwórz bazę danych” oraz „Utwórz bazę danych i warstwę”, aby opcje tworzenia baz danych były bardziej jednoznaczne i spójne.

![](images/entries/0473ab08a8dd2cae040855020d570535088c4268.webp)

Tę funkcję sfinansowała firma [NaturalGIS](https://www.naturalgis.pt)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dodanie połączeń z dostawcami pamięci masowej w chmurze do panelu Przeglądarka
QGIS obsługuje teraz natywnie zapisywanie i przeglądanie połączeń z magazynami danych w chmurze w panelu przeglądarki QGIS. Wektorowe i rastrowe źródła danych obsługiwane przez GDAL można wczytywać bezpośrednio od dostawców usług chmurowych. Obsługiwane są wszystkie mechanizmy dostępu do chmury GDAL VSI (S3, Azure, Google Drive itd.).

Połączenia można również tworzyć, modyfikować, usuwać, a także eksportować do plików XML i importować z tych plików.

![](images/entries/e6758adb24f9db8651516fc25ae8eac0670988bd.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: integracja ze STAC
Ukończono pierwszą część implementacji [QEP300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300), co umożliwia użytkownikom natywną obsługę katalogów i elementów STAC w QGIS za pomocą przeglądarki.

Nowa pozycja STAC w przeglądarce umożliwia użytkownikom łączenie się ze statycznymi katalogami i punktami końcowymi API STAC.

Elementy STAC zawierające zasoby zoptymalizowane do pracy w chmurze (np. COG, COPC, EPT) można dodawać jako warstwy mapy metodą przeciągnij i upuść.

W menu kontekstowym STAC dostępne jest okno dialogowe „Pobierz zasoby”, które umożliwia zapisywanie elementów w pamięci lokalnej.

Wszystkie właściwości katalogu, kolekcji i elementu można przeglądać w oknie dialogowym „Szczegóły obiektu STAC”.

![](images/entries/c6899bc85d87fc36edba1bb71c4613e4b68a6cbe.gif)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
## Źródła danych
### Funkcja: Obsługa powierzchni wielościennych i TIN
QGIS obsługuje teraz obiekty proste `POLYHEDRALSURFACE` i `TIN` dzięki wprowadzeniu nowych typów geometrii dla `QgsPolyhedralSurface` i `QgsTriangulatedSurface`:
- `QgsPolyhedralSurface` dziedziczy po `QgsSurface`
- `QgsTriangulatedSurface` dziedziczy po `QgsPolyhedralSurface` jako szczególny przypadek zawierający wyłącznie trójkąty.

Ta funkcjonalność eliminuje potrzebę stosowania dotychczasowych obejść, takich jak: - TIN jest teraz wieloczęściową postacią trójkąta - Nie trzeba konwertować powierzchni wielościennej ani TIN na multipoligon podczas importowania tych typów danych z PostGIS.

Tę funkcję sfinansowali CEA/DAM, CP4SC, Oslandia

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## QGIS Server
### Funkcja: Definiowanie tytułu WFS dla warstw
W odpowiedzi na zgłoszenie [\#55317](https://github.com/qgis/QGIS/issues/55317) warstwy otrzymały dodatkową właściwość metadanych serwera „Tytuł WFS”, która umożliwia użytkownikom rozróżnianie kolekcji warstw wśród warstw udostępnianych przez WFS za pomocą QGIS Server.

Tę funkcję opracował [Jürgen Fischer](https://github.com/jef-n)
## Programowalność
### Funkcja: Zgłaszanie wyjątków w metodach QgsDistanceArea
Gdy w metodach QgsDistanceArea wystąpią błędy, zgłaszany jest teraz wyjątek QgsCsException, aby zapobiec mylącym wynikom analiz i prawidłowo obsługiwać propagację błędów w całej aplikacji

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Konwersja QgsRasterLayer na tablicę NumPy
W ramach częściowej realizacji [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227) w QGIS dodano nową metodę `as_numpy` dla obiektów `QgsRasterLayer` w PyQGIS, która umożliwia łatwą konwersję warstwy rastrowej na tablicę NumPy w celu usprawnienia procesów integracji i analizy danych rastrowych przy użyciu NumPy (należy pamiętać, że biblioteka NumPy jest opcjonalną zależnością, niedostarczaną z aplikacją QGIS).

Tę funkcję opracował [Till Frankenbach](https://github.com/merydian)
### Funkcja: Konwersja QgsGeometry do Shapely i NumPy
W ramach częściowej realizacji [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227) w QGIS dodano metody `as_numpy` i `as_shapely` dla obiektów `QgsGeometry` w PyQGIS, które umożliwiają łatwą konwersję geometrii na tablicę NumPy lub obiekt Shapely (bądź ich listy) w celu usprawnienia procesów integracji (należy pamiętać, że odpowiednie biblioteki są opcjonalnymi zależnościami, niedostarczanymi z aplikacją QGIS).

Tę funkcję opracował [Till Frankenbach](https://github.com/merydian)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Eksport z GeoPackage do File Geodatabase tworzy fid typu real, co powoduje niepowodzenie późniejszych konwersji danych wektorowych | [#58690](https://github.com/qgis/QGIS/issues/58690) | [PR #58705](https://github.com/qgis/QGIS/pull/58705) | N/A |
| W QGIS 3.38.2 podczas usuwania atrybutu z pliku gdb usuwane są również wszystkie pola w pozostałych atrybutach | [#58669](https://github.com/qgis/QGIS/issues/58669) | [PR #58733](https://github.com/qgis/QGIS/pull/58733) | [PR #58769](https://github.com/qgis/QGIS/pull/58769) |
| test_provider_ogr.py: nie zmieniaj źródłowych danych testowych, aby 'git status' nie wykazywał zmian | Nie zgłoszono | [PR #58734](https://github.com/qgis/QGIS/pull/58734) | N/A |
| GeoJSON: zmiany nie są zapisywane | [#58261](https://github.com/qgis/QGIS/issues/58261) | [GDAL PR 10794](https://github.com/OSGeo/gdal/pull/10794) | N/A |
| GeoJSON: zmiany nie są zapisywane | [#58261](https://github.com/qgis/QGIS/issues/58261) | [PR #58740](https://github.com/qgis/QGIS/pull/58740) | N/A |
| W QGIS 3.34.4 zapisanie tymczasowej wektorowej warstwy roboczej w formacie „GeoJSON - rozdzielany znakami nowego wiersza” powoduje błąd „Warstwa niedostępna!” | [#58760](https://github.com/qgis/QGIS/issues/58760) | [PR #58768](https://github.com/qgis/QGIS/pull/58768) | [PR #58771](https://github.com/qgis/QGIS/pull/58771) |
| plik parquet wyeksportowany z QGIS powoduje awarię po wczytaniu do projektu | [#58086](https://github.com/qgis/QGIS/issues/58086) | [GDAL PR 10815](https://github.com/OSGeo/gdal/pull/10815) | N/A |
| W QGIS 3.34.4 / 3.38.3 warstwa wektorowa zapisana jako KML nie pozwala na usuwanie obiektów poligonowych | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10840](https://github.com/OSGeo/gdal/pull/10840) | N/A |
| Notatki użytkownika dotyczące warstwy dostępne tylko dla QgsVectorLayer podczas odczytu projektu z flagą QgsProject.FlagDontResolveLayers | [#58818](https://github.com/qgis/QGIS/issues/58818) | [PR #58835](https://github.com/qgis/QGIS/pull/58835) | N/A |
| Pole warstwy z ValueMap w QgsJsonExporter | [#58861](https://github.com/qgis/QGIS/issues/58861) | [PR #58864](https://github.com/qgis/QGIS/pull/58864) | N/A |
| Eksport rastrów do geoprzestrzennego pliku PDF NIE działa | [#58891](https://github.com/qgis/QGIS/issues/58891) | [PR #58895](https://github.com/qgis/QGIS/pull/58895) | [PR #58903](https://github.com/qgis/QGIS/pull/58903) |
| QGIS nie rozpoznaje układu współrzędnych "EPSG:3301 - Estoński układ współrzędnych z 1997 roku" w formatach MapInfo mid/mif i tab | [#58283](https://github.com/qgis/QGIS/issues/58283) | [GDAL PR 10920](https://github.com/OSGeo/gdal/pull/10920) | N/A |
| Nie używaj Słowa, Którego Nie Wolno Używać | Niezgłoszone (a właściwie zgłoszone wrogimi kanałami) | [PR #59017](https://github.com/qgis/QGIS/pull/59017) | N/A |
| W QGIS 3.34.4 / 3.38.3 warstwa wektorowa zapisana jako KML nie pozwala na usuwanie obiektów poligonowych | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10991](https://github.com/OSGeo/gdal/pull/10991) | N/A |
| [POPRAWKA BŁĘDU] [PostgreSQL] Prawidłowe uwzględnianie typu 'name' | Nie zgłoszono | [PR #59147](https://github.com/qgis/QGIS/pull/59147) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Alessandro Pasottiego (itOpen / qcooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Filtr QGIS Server nie działa zgodnie z oczekiwaniami w przypadku filtrów przecięcia | [#58220](https://github.com/qgis/QGIS/issues/58220) | Nie można odtworzyć |  |
| [Układ] Brak atrybutów warstwy atlasu w grupie „Pola i wartości” wyrażeń dla elementu tabeli statycznej | [#58774](https://github.com/qgis/QGIS/issues/58774) | [PR #58778](https://github.com/qgis/QGIS/pull/58778) | Nie |
| Nie można anulować / cofnąć wyczyszczenia wyrażenia wartości domyślnej | [#58767](https://github.com/qgis/QGIS/issues/58767) | [PR #58787](https://github.com/qgis/QGIS/pull/58787) | Nie |
| Uwierzytelnianie PostgreSQL powraca do trybu podstawowego, gdy warstwa jest otwierana poleceniem „Wykonaj SQL” z panelu Przeglądarka QGIS | [#58784](https://github.com/qgis/QGIS/issues/58784) | Nie można odtworzyć |  |
| QGIS Server: stała szerokość 200 px legend kaskadowych warstw WMS | [#57422](https://github.com/qgis/QGIS/issues/57422) | [PR #58790](https://github.com/qgis/QGIS/pull/58790) | Nie |
| Algorytm „Losowe punkty w poligonach” działa niezgodnie z oczekiwaniami | [#58737](https://github.com/qgis/QGIS/issues/58737) | [PR #58815](https://github.com/qgis/QGIS/pull/58815) | Nie |
| Użycie pola obliczanego lub wirtualnego, które odwołuje się do pól o tej samej nazwie w innych warstwach, powoduje zwrócenie nieprawidłowej wartości | [#49469](https://github.com/qgis/QGIS/issues/49469) | [PR #58819](https://github.com/qgis/QGIS/pull/58819) | Do zrobienia |
| QGIS nie potrafi wyszukiwać PostGIS poza schematem public | [#58577](https://github.com/qgis/QGIS/issues/58577) | To nie błąd (zgłoszenie zamknięte przez autora) |  |
| Zaawansowana digitalizacja używa metrów zamiast ft, gdy ft są ustawione jako jednostka domyślna | [#58620](https://github.com/qgis/QGIS/issues/58620) | [PR #58844](https://github.com/qgis/QGIS/pull/58844) | w kolejce |
| Funkcja „lower” w filtrze warstwy nie działa ze znakami diakrytycznymi | [#58893](https://github.com/qgis/QGIS/issues/58893) | Nie można odtworzyć |  |
| Usunięcie wyrażenia w polu Wartość domyślna + kliknięcie innego pola w menedżerze formularza atrybutów = awaria | [#58887](https://github.com/qgis/QGIS/issues/58887) | [PR #58911](https://github.com/qgis/QGIS/pull/58911) | N/A |
| Usunięcie „wszystkich pozostałych wartości” zaburza działanie symbolizacji według kategorii | [#58875](https://github.com/qgis/QGIS/issues/58875) | [PR #58916](https://github.com/qgis/QGIS/pull/58916) | w kolejce |
| SLD, serwer - Service=WMS&Request=GetStyles: nieprawidłowe działanie LabelPlacement/Displacement | [#58862](https://github.com/qgis/QGIS/issues/58862) | [PR #58945](https://github.com/qgis/QGIS/pull/58945) | w kolejce |
| Podczas tworzenia tabeli w MSSQL długości kolumn varchar i nvarchar są ustawiane na 1 niezależnie od wartości wprowadzonych w interfejsie użytkownika | [#58809](https://github.com/qgis/QGIS/issues/58809) | [PR #58955](https://github.com/qgis/QGIS/pull/58955) | w kolejce |
| Niepożądane ograniczenie unikalności dodawane podczas eksportu do GeoPackage, gdy ograniczenie NOT NULL jest stosowane za pośrednictwem domyślnego stylu | [#58431](https://github.com/qgis/QGIS/issues/58431) | [PR #58986](https://github.com/qgis/QGIS/pull/58986) | Ryzykowne? |
| Georeferencja nie uwzględnia ustawień regionalnych w tabeli GCP | [#58765](https://github.com/qgis/QGIS/issues/58765) | [PR #59025](https://github.com/qgis/QGIS/pull/59025) | w kolejce |
| Podstawowa edycja z użyciem „Automatycznych grup transakcji” powoduje błąd krytyczny | [#58845](https://github.com/qgis/QGIS/issues/58845) | [PR #59076](https://github.com/qgis/QGIS/pull/59076) | w kolejce |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Powtarzająca się awaria podczas korzystania z narzędzia „Zmień kształt obiektu” | [#57225](https://github.com/qgis/QGIS/issues/57225) | [PR #58779](https://github.com/qgis/QGIS/pull/58779) | [PR #58792](https://github.com/qgis/QGIS/pull/58792) |
| pyqt5_to_pyqt6.py kończy się błędem z powodu nieskończonej rekurencji | [#58659](https://github.com/qgis/QGIS/issues/58659) | [PR #58785](https://github.com/qgis/QGIS/pull/58785) | Nie |
| Legenda w atlasie map zakotwiczona w lewym lub prawym dolnym rogu nie zmienia poprawnie położenia w pliku PDF | [#37566](https://github.com/qgis/QGIS/issues/37566) (Regresja) | [PR #58798](https://github.com/qgis/QGIS/pull/58798) | [PR #58920](https://github.com/qgis/QGIS/pull/58920) |
| Kilkukrotne wywołanie waitForFinished dla zadania powodowało zakleszczenie | Nie zgłoszono | [PR #58799](https://github.com/qgis/QGIS/pull/58799) | Nie |
| Debian sid, Qt6: kompilacja kończy się błędem podczas budowania powiązań Pythona za pomocą sip | [#57760](https://github.com/qgis/QGIS/issues/57760) | Teraz działa ze zaktualizowanym Debianem |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Napraw renderowanie symboli kierunku linii w etykietach, uporządkuj nieco kod renderowania etykiet | [#59107](https://github.com/qgis/QGIS/issues/59107) | [PR #59114](https://github.com/qgis/QGIS/pull/59114) | N/A |
| [gps] Akceptuj identyfikatory nadawcy, które nie zaczynają się od 'G' | Zgłoszono prywatnie | [PR #59124](https://github.com/qgis/QGIS/pull/59124) | N/A |
| Napraw niebezpieczne użycie QgsProject::instance w klasach warstw wektorowych | Nie zgłoszono | [PR #59118](https://github.com/qgis/QGIS/pull/59118) | Zbyt ryzykowne |
| Przy wykluczaniu testów wykluczaj tylko dokładne dopasowania | Nie zgłoszono | [PR #59116](https://github.com/qgis/QGIS/pull/59116) | N/A |
| Gdy ustawienia podziałki w układzie są nieprawidłowe, wyświetl ostrzeżenie | Nie zgłoszono | [PR #59088](https://github.com/qgis/QGIS/pull/59088) | N/A |
| Liczne poprawki związane z cppcheck, aby CI znów kończyło się powodzeniem | Oznaczenie wszystkich operatorów bool jako explicit i powiązane poprawki | [PR #59086](https://github.com/qgis/QGIS/pull/59086) | N/A |
| Naprawa losowych awarii | [#36125](https://github.com/qgis/QGIS/issues/36125) | [PR #59080](https://github.com/qgis/QGIS/pull/59080) | [PR #59087](https://github.com/qgis/QGIS/pull/59087) |
| Optymalizacja renderowania ozdobnika siatki | Zgłoszono prywatnie | [PR #59044](https://github.com/qgis/QGIS/pull/59044) | N/A |
| Optymalizacja renderowania tekstu w typowym scenariuszu | Zgłoszono prywatnie | [PR #59037](https://github.com/qgis/QGIS/pull/59037) | N/A |
| Pozostawienie kursora bez zmian w narzędziu przypinania etykiet na mapie | [#59016](https://github.com/qgis/QGIS/issues/59016) | [PR #59033](https://github.com/qgis/QGIS/pull/59033) | [PR #59035](https://github.com/qgis/QGIS/pull/59035) |
| Naprawiono zawieszanie się programu podczas wyszukiwania wyrażeń za pomocą wyrażeń regularnych | [#59002](https://github.com/qgis/QGIS/issues/59002) | [PR #59019](https://github.com/qgis/QGIS/pull/59019) | N/A |
| Naprawiono błąd powodujący zwracanie nieprawidłowych wyników przez funkcję aggregate | [#58221](https://github.com/qgis/QGIS/issues/58221) | [PR #59000](https://github.com/qgis/QGIS/pull/59000) | [PR #59085](https://github.com/qgis/QGIS/pull/59085) |
| Naprawiono problem niskiej wydajności filtrowania tabeli w układzie przy użyciu filtra geometrii punktowej atlasu | [#58274](https://github.com/qgis/QGIS/issues/58274) | [PR #58999](https://github.com/qgis/QGIS/pull/58999) | [PR #59030](https://github.com/qgis/QGIS/pull/59030) |
| Dodano zrozumiałe dla użytkownika ostrzeżenia wyświetlane przy otwieraniu układów z elementami HTML w wersji skompilowanej bez WebKit | [#58975](https://github.com/qgis/QGIS/issues/58975) | [PR #58997](https://github.com/qgis/QGIS/pull/58997) | N/A |
| Naprawiono edytowanie/kopiowanie/wklejanie symbolu dla warstw z mechanizmem renderującym odwrócone poligony | [#55426](https://github.com/qgis/QGIS/issues/55426) | [PR #58967](https://github.com/qgis/QGIS/pull/58967) | [PR #59034](https://github.com/qgis/QGIS/pull/59034) |
| Tryb mieszania inny niż domyślny powinien wymuszać renderowanie warstwy jako rastra | [#55629](https://github.com/qgis/QGIS/issues/55629) | [PR #58966](https://github.com/qgis/QGIS/pull/58966) | [PR #59036](https://github.com/qgis/QGIS/pull/59036) |
| Renderuj główną warstwę adnotacji tylko w głównym widoku mapy lub w zadokowanych widokach mapy | [#58766](https://github.com/qgis/QGIS/issues/58766) | [PR #58964](https://github.com/qgis/QGIS/pull/58964) | N/A |
| Generuj ponownie klucz główny podczas zapisywania warstwy na stałe, jeśli ustawiono właściwość warstwy | [#58942](https://github.com/qgis/QGIS/issues/58942) | [PR #58954](https://github.com/qgis/QGIS/pull/58954) | N/A |
| QgsMapLayer::setDataSource nie wymaga nazwy warstwy ani dostawcy | Nie zgłoszono | [PR #58953](https://github.com/qgis/QGIS/pull/58953) | N/A |
| Napraw niezgodność między zawijaniem tekstu a formatowaniem tekstu HTML | Nie zgłoszono | [PR #58952](https://github.com/qgis/QGIS/pull/58952) | N/A |
| Napraw użycie wartości obiektów niestandardowych z wyrażeń QGIS w warstwach wirtualnych | [#58644](https://github.com/qgis/QGIS/issues/58644) | [PR #58939](https://github.com/qgis/QGIS/pull/58939) | N/A |
| [processing] Napraw tłumaczenie tekstów informujących o czasie, który upłynął | [#58635](https://github.com/qgis/QGIS/issues/58635) | [PR #58928](https://github.com/qgis/QGIS/pull/58928) | N/A |
| Napraw zakleszczenie podczas eksportowania atlasu z legendą za pomocą PyQGIS | [#58496](https://github.com/qgis/QGIS/issues/58496) | [PR #58927](https://github.com/qgis/QGIS/pull/58927) | [PR #58969](https://github.com/qgis/QGIS/pull/58969) |
| Napraw przycinanie renderowanego obrazu podczas używania symbolu generatora geometrii w elementach układu | [#58909](https://github.com/qgis/QGIS/issues/58909) | [PR #58926](https://github.com/qgis/QGIS/pull/58926) | N/A |
| Pokaż w pomocy algorytmów ostrzeżenie o znanych problemach lub zagrożeniu bezpieczeństwa | Zgłoszono prywatnie | [PR #58925](https://github.com/qgis/QGIS/pull/58925) | N/A |
| [processing] Zastąp format zapisu parametrów przetwarzania wsadowego | Zgłoszono prywatnie | [PR #58923](https://github.com/qgis/QGIS/pull/58923) | N/A |
| Naprawiono problem z brakującymi zmiennymi widoku mapy w niektórych edytorach wyrażeń | Nie zgłoszono | [PR #58907](https://github.com/qgis/QGIS/pull/58907) | [PR #58934](https://github.com/qgis/QGIS/pull/58934) |
| Zapobieżono przywracaniu nieprawidłowych rozmiarów/pozycji podczas przywracania elementów układu | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58906](https://github.com/qgis/QGIS/pull/58906) | [PR #59103](https://github.com/qgis/QGIS/pull/59103) |
| Dodano opcję wyboru metody skalowania dla podziałek w układzie | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58904](https://github.com/qgis/QGIS/pull/58904) | N/A |
| Zapobieżono nadmiernemu zwiększaniu szerokości podziałki w układzie w skrajnych sytuacjach | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58794](https://github.com/qgis/QGIS/pull/58794) | N/A |
| Metody QgsDistanceArea powinny zgłaszać wyjątek QgsCsException w przypadku wystąpienia błędów | Nie zgłoszono | [PR #58795](https://github.com/qgis/QGIS/pull/58795) | N/A |
| Nie stosuj logiki zerowania przy wyznaczaniu wielkości kroku w polach liczbowych, gdy nie ustawiono tekstu wartości specjalnej | Nie zgłoszono | [PR #58836](https://github.com/qgis/QGIS/pull/58836) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Poprawki błędów wprowadzone przez Loïca Bartolettiego (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problem z dokładnością współrzędnych punktu przecięcia 2 okręgów | [#59039](https://github.com/qgis/QGIS/issues/59039) | [PR #59155](https://github.com/qgis/QGIS/pull/59155) | N/A |
| Narzędzie podziału w zaawansowanej digitalizacji zeruje wartości M w pliku Shapefile typu PolyLineZ | [#49971](https://github.com/qgis/QGIS/issues/49971) | Nie naprawiać (problem z M w GEOS) |  |
| Narzędzia QGIS dzielące poligony krzywoliniowe | [#57021](https://github.com/qgis/QGIS/issues/57021) | Nie naprawiać (problem z obsługą krzywych w GEOS) |  |
| Nieprawidłowy kierunek obiegu/orientacja/kolejność wierzchołków poligonu w warstwach tymczasowych | [#58333](https://github.com/qgis/QGIS/issues/58333) | [PR #59156](https://github.com/qgis/QGIS/pull/59156) | Zbyt ryzykowne? |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa (LutraConsulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Zmiana kolejności warstw nie aktualizuje widoku 3D | [#51291](https://github.com/qgis/QGIS/issues/51291) | [PR #59026](https://github.com/qgis/QGIS/pull/59026) | [PR #59187](https://github.com/qgis/QGIS/pull/59187) |
| Niepożądane wierzchołki podczas trasowania | [#52935](https://github.com/qgis/QGIS/issues/52935) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | N/A |
| Podczas śledzenia we wszystkich warstwach powstają dodatkowe wierzchołki | [#59041](https://github.com/qgis/QGIS/issues/59041) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | N/A |
| QGIS pomija dodatkowe pola bajtowe z plików laz (char i unsigned char) | [#56945](https://github.com/qgis/QGIS/issues/56945) | [PR #59160](https://github.com/qgis/QGIS/pull/59160) | N/A |
| Widok 3D - całkowicie płaskie geometrie MultiPolygonZ nie wyświetlają się w prawidłowym kolorze | [#52832](https://github.com/qgis/QGIS/issues/52832) | oczekuje |  |
| Po dodaniu więcej niż 250 plików lub katalogu z wieloma plikami narzędzie „Utwórz wirtualną chmurę punktów (VPC)” nie działa | [#58894](https://github.com/qgis/QGIS/issues/58894) | [PR #59200](https://github.com/qgis/QGIS/pull/59200) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Poprawa obsługi QgsReferencedGeometry w wyrażeniach | Nie zgłoszono | [PR #59180](https://github.com/qgis/QGIS/pull/59180) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Mathieu Pellerina (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Przycinanie długich ciągów WKT w parametrach geometrii przy użyciu naszego widżetu geometrii | Nie zgłoszono | [PR #59209](https://github.com/qgis/QGIS/pull/59209) | N/A |
| Instalacja czcionki Open Sans nie powiodła się | [#58988](https://github.com/qgis/QGIS/issues/58988) | [PR #59142](https://github.com/qgis/QGIS/pull/59142) | [PR #59152](https://github.com/qgis/QGIS/pull/59152) |
| Układ wydruku: przy obróconej mapie włączenie opcji „Kontrolowane przez atlas” (domyślnie atlasScalingMode = Auto) powoduje zawieszenie Menedżera układów i uszkodzenie pliku projektu | [#58245](https://github.com/qgis/QGIS/issues/58245) | [PR #58749](https://github.com/qgis/QGIS/pull/58749) | N/A |
| Dodatkowa wartość NoData nie jest poprawnie zapisywana we właściwościach warstwy rastrowej | [#58293](https://github.com/qgis/QGIS/issues/58293) | [PR #58748](https://github.com/qgis/QGIS/pull/58748) | [PR #58751](https://github.com/qgis/QGIS/pull/58751) |
| Nie kopiuj kolumny geometrii z warstw bez geometrii | [#58725](https://github.com/qgis/QGIS/issues/58725) | [PR #58746](https://github.com/qgis/QGIS/pull/58746) | [PR #58752](https://github.com/qgis/QGIS/pull/58752) |
| Tabela atrybutów: awaria i dziwne zachowanie, gdy pole ma pustą nazwę | [#58738](https://github.com/qgis/QGIS/issues/58738) | [PR #58745](https://github.com/qgis/QGIS/pull/58745) | [PR #58757](https://github.com/qgis/QGIS/pull/58757) |
| Nieprawidłowy wygląd pasków przewijania w oknie dialogowym menedżera wtyczek | Nie zgłoszono | [PR #58713](https://github.com/qgis/QGIS/pull/58713) | [PR #58721](https://github.com/qgis/QGIS/pull/58721) |
| Ustawienia „Odświeżaj warstwę w określonych odstępach” nie są zapisywane do QML | [#58656](https://github.com/qgis/QGIS/issues/58656) | [PR #58686](https://github.com/qgis/QGIS/pull/58686) | [PR #58714](https://github.com/qgis/QGIS/pull/58714) |
| Przycisk „Dodaj rekord” nie reaguje podczas edycji warstwy bez geometrii | [#55092](https://github.com/qgis/QGIS/issues/55092) | [PR #58680](https://github.com/qgis/QGIS/pull/58680) | [PR #58710](https://github.com/qgis/QGIS/pull/58710) |
| -- | [PR \#58747](https://github.com/qgis/QGIS/pull/58747) | -- | -- |
| Nie udaje się wykonać algorytmów z parametrem katalogu wyjściowego, jeśli dla tego katalogu wybrano opcję "Zapisz w katalogu tymczasowym" | [#58345](https://github.com/qgis/QGIS/issues/58345) | [Propozycja zmian #58619](https://github.com/qgis/QGIS/pull/58619) | [Propozycja zmian #58626](https://github.com/qgis/QGIS/pull/58626) |
| Tekst w oknie komunikatu 'Instalacja czcionki nie powiodła się' jest słabo czytelny w motywie Night Mapping | [#57290](https://github.com/qgis/QGIS/issues/57290) | [Propozycja zmian #58618](https://github.com/qgis/QGIS/pull/58618) | [Propozycja zmian #58628](https://github.com/qgis/QGIS/pull/58628) |
| Nieprawidłowy wygląd menedżera wtyczek w ciemnych motywach | Nie zgłoszono | [Propozycja zmian #58606](https://github.com/qgis/QGIS/pull/58606) |  |
| Ozdobniki są zbyt małe podczas eksportowania obrazów z kontrolera czasowego na komputerach Mac | [#58469](https://github.com/qgis/QGIS/issues/58469) | [Propozycja zmian #58605](https://github.com/qgis/QGIS/pull/58605) | [Propozycja zmian #58613](https://github.com/qgis/QGIS/pull/58613) |
| Warstwa z symbolizacją opartą na danych nie pojawia się po otwarciu QGIS | [#58508](https://github.com/qgis/QGIS/issues/58508) | [Propozycja zmian #58603](https://github.com/qgis/QGIS/pull/58603) | [Propozycja zmian #58615](https://github.com/qgis/QGIS/pull/58615) |
| QGIS (3.38.1) ulega awarii przy próbie wyświetlenia etykiet warstwy. QGIS zakończył działanie po otrzymaniu sygnału 11. | [#58570](https://github.com/qgis/QGIS/issues/58570) | [Propozycja zmian #58602](https://github.com/qgis/QGIS/pull/58602) | N/A |
| Naprawiono renderowanie warstw XYZ o znanej wartości dpi kafelków w podglądzie elementu mapy w układzie | Nie zgłoszono | [PR #58543](https://github.com/qgis/QGIS/pull/58543) | [PR #58566](https://github.com/qgis/QGIS/pull/58566) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Mathieu Pellerin (OPENGIS)](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Pozostająca linia pomocnicza i dane wykresu po wyczyszczeniu narzędzia profilu | [#50766](https://github.com/qgis/QGIS/issues/50766) | [PR #59181](https://github.com/qgis/QGIS/pull/59181) | N/A |
| Naprawiono problem z niewidocznymi liniami pionowymi w narzędziu profilu wysokościowego | nie zgłoszono | [PR #58959](https://github.com/qgis/QGIS/pull/58959) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Germána Carrillo (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Niespójności widoczności zależnej od skali na granicach przedziałów skali (symbolizacja, etykietowanie, diagramy) | [#58150](https://github.com/qgis/QGIS/issues/58150) <br> [#42443](https://github.com/qgis/QGIS/issues/42443) | [PR #58968](https://github.com/qgis/QGIS/pull/58968) <br> [PR #59022](https://github.com/qgis/QGIS/pull/59022) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
