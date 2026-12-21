---
HasBanner: false
draft: false
releaseDate: '2022-02-18'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 3.24
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 3.24{#changelog324 }
![obraz1](images/projects/dce49bc182a307d8b4d60cfa0ba8caede109cf69.png)

Data wydania: 2022-02-18

Ku pamięci: To wydanie nosi nazwę \'Tisler\' od małej norweskiej wyspy, którą szczególnie lubił odwiedzać Håvard Tveite, zmarły w maju 2021 roku. Håvard był bardzo aktywnym członkiem społeczności QGIS — wnosił cenny wkład w dokumentację, tworzył liczne wtyczki i opiekował się repozytorium udostępniania zasobów QGIS, by wymienić tylko niektóre z jego zasług. Mapa na ekranie powitalnym QGIS 3.24 to stworzona przez Håvarda mapa do biegów na orientację. Lubił co roku spędzać trochę czasu na tworzeniu map na Tisler.

Chcielibyśmy również serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim tak licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcecie poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyjcie na [QGIS.ORG](https://www.qgis.org/) i dołączcie do nas!

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć film z najważniejszymi nowościami w serwisie YouTube pod adresem <https://youtu.be/gVgR4Oxqtkk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/gVgR4Oxqtkk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt duże i małe kwoty, można znaleźć na naszej [liście darczyńców](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, szczegóły znajdziesz na naszej [stronie członkostwa wspierającego](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — wszystkim naszym sponsorom bardzo dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania niezależnie od sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Interfejs użytkownika
### Funkcja: Pobieranie zasięgów map bezpośrednio z map w układach i zakładek
To wygodny sposób na oszczędność czasu! Widżet zasięgu w QGIS pozwala teraz bezpośrednio pobierać i dopasowywać zasięg map na podstawie zakładek i układów w projekcie.

![obraz3](images/entries/2dc42086879501e4645c8f6b7bbaba0f90fa4164.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Łatwiejsze tworzenie niestandardowych układów współrzędnych
Dodaliśmy nową opcję przy wyborze układu współrzędnych (CRS), która pozwala bezpośrednio wprowadzić definicję niestandardowego układu współrzędnych (w postaci ciągu znaków proj lub WKT), bez konieczności wcześniejszego dodawania takich układów do bazy danych odwzorowań.

To znacznie wygodniejsze rozwiązanie, gdy chcesz zdefiniować niestandardowe odwzorowanie do jednego konkretnego zastosowania, np. mapy podglądu z odwzorowaniem zaprojektowanym dla miejsca o określonej szerokości i długości geograficznej.

![obraz4](images/entries/c0053c5fd55a77bc13f8e92bbf9d27ecd57535e4.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Styl
### Funkcja: Linia znaczników/kresek: przesunięcia wzdłuż linii wyrażone jako \"procent\" jej długości (także przesunięcia ujemne!)
Możesz teraz określić *przesunięcie wzdłuż linii* w procentach zarówno dla warstwy symbolu typu linia znaczników, jak i linia kresek. (Przesunięcia te są traktowane jako wartości procentowe całkowitej długości linii).

Dodatkowo, gdy wartość ustawienia *przesunięcie wzdłuż linii* dla warstwy symbolu typu linia znaczników lub linia kresek przekracza długość **zamkniętego** pierścienia, QGIS traktuje teraz przesunięcie jako biegnące dalej wokół pierścienia. Na przykład ustawienie przesunięcia na 150% sprawia, że jest ono traktowane jako 50% długości zamkniętego pierścienia.

Umożliwiliśmy też określanie ujemnego *przesunięcia wzdłuż linii* dla zamkniętego pierścienia. Ujemne przesunięcia są obliczane w przeciwnym kierunku wzdłuż pierścienia.

![obraz5](images/entries/78402d91402744c434c0501a4fa078b686f31251.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wybór, czy umieszczanie symboli na pierwszym i ostatnim wierzchołku dotyczy każdej części geometrii wieloczęściowej
To nowe ustawienie symbolizacji dla typów symboli „Linia znaczników” i „Linia kreskowana” pozwala określić, czy ustawienia umieszczania symboli na pierwszym i ostatnim wierzchołku mają dotyczyć każdej części linii wieloczęściowej (lub poligonu) z osobna, czy tylko pierwszego i ostatniego wierzchołka w całej geometrii wieloczęściowej.

![obraz6](images/entries/49ea4f5c6e67426b41fefcdcb38cb3625e03bd34.gif)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ustawienie umieszczania symboli \"na wierzchołkach\" w liniach znaczników i liniach kreskowanych zastąpione ustawieniem \"na wierzchołkach wewnętrznych\"
Nowy tryb *Na wierzchołkach wewnętrznych* umieszcza symbole tylko na wszystkich wierzchołkach **wewnętrznych** (tj. wszystkich wierzchołkach z wyjątkiem pierwszego i ostatniego).

Wcześniej stary tryb \"Wierzchołek\" umieszczał symbole na pierwszym i ostatnim wierzchołku oraz na wszystkich wierzchołkach wewnętrznych, przez co praktycznie niemożliwe było nadanie linii stylu z **innym** znacznikiem na pierwszym lub ostatnim wierzchołku niż na pozostałych wierzchołkach linii. Dzięki nowemu ustawieniu *Na wierzchołkach wewnętrznych* łatwo utworzyć styl, w którym linia ma inny znacznik na pierwszym lub ostatnim wierzchołku niż na pozostałych!

(Ta zmiana dobrze współgra z wprowadzeniem pól wyboru w ustawieniach rozmieszczenia \-- aby znacznik pojawiał się na wszystkich wierzchołkach, wystarczy zaznaczyć ustawienia dla pierwszego, ostatniego i wewnętrznych wierzchołków).

![obraz7](images/entries/4eaf67cc6d084f5f22f2dea6bdac9b62ab0ae25a.webp)

Tę funkcję sfinansowała firma North Road dzięki SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ustawienia rozmieszczenia w warstwach symbolu typu „Linia znaczników” i „Linia kreskowana” są teraz polami wyboru zamiast wzajemnie wykluczających się przycisków
To ulepszenie znacznie ułatwia tworzenie linii znaczników (lub linii kreskowanych) ze znacznikami zarówno na pierwszym, **jak i** ostatnim wierzchołku (a także w innych przydatnych kombinacjach!)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wybór modelu kolorów używanego podczas interpolacji palet gradientowych
Podczas renderowania palety gradientowej niektóre kombinacje kolorów powodują pojawienie się przygaszonych, szarych tonów pośrednich, jeśli interpolacja jest wykonywana niezależnie w kanałach czerwonym, zielonym i niebieskim. Alternatywnym podejściem jest interpolacja kolorów w kanałach odcienia, nasycenia i jasności lub wartości. Pozwala to uniknąć tych nienasyconych tonów pośrednich i uzyskać przyjemniejsze wizualnie gradienty.

Umożliwiamy teraz ustawienie modelu kolorów dla każdego punktu kontrolnego w gradiencie z wieloma punktami kontrolnymi, aby użytkownicy mogli wybrać technikę interpolacji. Dostępna jest też opcja określania kierunku interpolacji składowej odcienia w modelu kolorów HSL/HSV, co w niektórych sytuacjach może pomóc uniknąć niepożądanej interpolacji przez całe tęczowe spektrum odcieni!

Ten [film](https://user-images.githubusercontent.com/1829991/140872101-b6d7dd66-3595-4584-8e1a-0a384f5ec82d.mp4) pokazuje różnicę w tonach pośrednich palety kolorów: interpolacja RGB daje przygaszone kolory, natomiast przy interpolacji HSL/HSV pozostają one przyjemne i żywe.

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Zmiana rozmiaru miniaturek w oknie dialogowym menedżera stylów
Dodaliśmy nowy suwak do zmiany rozmiaru miniaturek wyświetlanych w oknie dialogowym menedżera stylów, ponieważ czasem są one po prostu zbyt małe, by dobrze pokazać symbol!

![obraz8](images/entries/48ee80e3b2307562c724664ce3d59fa8ac7cf477.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Symbole \"Rozbłysk linii\"
Dodaliśmy zupełnie nowy typ warstwy symbolu — \"Rozbłysk linii\", który renderuje gradient wzdłuż **szerokości** linii (w przeciwieństwie do mechanizmu renderującego linię interpolowaną, który renderuje gradient wzdłuż **długości** linii). Działa tak samo jak symbol wypełnienia gradientem od krawędzi, ale dla linii!

![obraz9](images/entries/e205aa8113a089b9911726a45b0c198e79af0b6b.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR!](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Symbole \"Linia rastrowa\"
Z ogromną radością udostępniamy ten zupełnie nowy typ symbolu liniowego, który umożliwia renderowanie obrazu rastrowego wzdłuż kształtu obiektu liniowego. Ten typ symbolu otwiera zupełnie nowe możliwości symbolizacji w QGIS i jest szczególnie przydatny przy tworzeniu map w stylu odręcznego rysunku lub malarstwa.

Ustawienia pozwalają określić:
- ścieżkę do obrazu (w tym ścieżkę definiowaną przez dane)
- szerokość linii
- krycie
- style połączeń i zakończeń linii

![obraz10](images/entries/fa66229ff4db5e654b673579cde7d58dff4cc85d.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Wybór sposobu przycinania wypełnień deseniem liniowym
Możesz teraz określić, jak linie w symbolu wypełnienia deseniem liniowym są przycinane do kształtów poligonów. Dostępne ustawienia obejmują:
- **Przytnij tylko podczas renderowania**: tworzone są linie pokrywające cały *prostokąt ograniczający* obiektu, a następnie przycinane podczas rysowania. Końce linii (początek i koniec) nie będą widoczne (tak samo jak w starszych wydaniach QGIS).
- **Przytnij linie przed renderowaniem**: linie są przycinane do *dokładnego kształtu* poligonu przed renderowaniem. Końce linii (w tym style zakończeń, symbole znaczników na początku i końcu linii itp.) będą widoczne i mogą czasami wystawać poza poligon (w zależności od ustawień symbolu linii).
- **Bez przycinania**: przycinanie nie jest wykonywane — linie będą pokrywać cały prostokąt ograniczający obiektu

![obraz11](images/entries/d6195c4a0b58fd7a1f076e7d74dc82d85f453fcc.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ulepszone renderowanie wypełnień wzorem liniowym
Podczas eksportu do formatu wektorowego (np. PDF lub SVG) lub gdy podsymbol linii ma właściwości dynamiczne (zdefiniowane na podstawie danych), automatycznie przełączamy się teraz na renderowanie wypełnienia linia po linii. (Wcześniej zawsze stosowano powielanie kafelków wzoru, co często powodowało niepożądane artefakty i widoczne łączenia we wzorze).

Oto niektóre z wielu korzyści tej zmiany:
- Mniejsze rozmiary plików wynikowych PDF/SVG \-- wypełnienia wzorem liniowym nie są zapisywane w pliku wynikowym jako obrazy rastrowe, więc całkowity rozmiar pliku będzie często znacznie mniejszy
- Wyeksportowane pliki PDF/SVG łatwiej modyfikować w zewnętrznych aplikacjach (takich jak Inkscape czy Adobe Illustrator) podczas dalszej obróbki, ponieważ można modyfikować każdą linię wzoru z osobna.
- Lepsza jakość plików wynikowych PDF/SVG, ponieważ wypełnienie nie zależy od DPI i wygląda idealnie w każdym pikselu niezależnie od stopnia powiększenia
- Brak widocznych artefaktów przy określonych kątach, odległościach lub stylach symboli linii

Co jeszcze bardziej ekscytujące, otwiera to drogę do wielu nowych stylów symboli, na przykład:
- wzory liniowe, w których poszczególne linie zmieniają kolor/szerokość/układ kresek/ itp.
- wzory liniowe z symbolami linii ze znacznikami w punkcie środkowym/itp.
- efekty generatora geometrii dla każdej linii, np. wzory z falistych linii, style linii rysowanych odręcznie itp.

![obraz12](images/entries/ddab2e2d054c9535c86e7a94c2045e9ffa2b0b48.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Kąt obrotu wypełnień wzorem punktowym
Teraz możesz określić opcjonalny kąt obrotu wypełnień wzorem punktowym, co powoduje obrót całego wzoru punktowego. Może to być niezwykle przydatne przy nakładaniu na siebie wielu wypełnień wzorem punktowym!

![obraz13](images/entries/f43cb7d8a69d6765a0873888cbe6cc7f17bb8c51.gif)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Losowe przesunięcia punktów w wypełnieniach wzorem punktowym
To (opcjonalne) ustawienie pozwala losowo przesunąć każdy punkt wypełnienia wzorem punktowym w kierunku x lub y o odległość nie większą niż określona wartość maksymalna. Maksymalne przesunięcie możesz określić w milimetrach, punktach, jednostkach mapy, a nawet w jednostkach \"procentowych\" (gdzie procent odnosi się do szerokości lub wysokości wzoru).

Możesz opcjonalnie ustawić ziarno generatora liczb losowych, aby uniknąć \"przeskakiwania\" wzorów symboli między kolejnymi odświeżeniami mapy. Obsługiwane jest również nadpisywanie wartości na podstawie danych.

Główna różnica między tym nowym ustawieniem a istniejącym typem symbolu *wypełnienie losowymi znacznikami* polega na tym, że losowe przesunięcie we wzorze punktowym pozwala na quasi-\"regularne\" rozmieszczenie znaczników \-- ponieważ punkty wzoru są w praktyce ograniczone do siatki, umożliwia to tworzenie częściowo losowych wypełnień bez pustych obszarów ani nakładających się znaczników. (W przeciwieństwie do wypełnienia losowymi znacznikami, które zawsze rozmieszcza punkty całkowicie losowo\... co czasami prowadzi do powstawania widocznych skupisk punktów lub niepożądanych pustych obszarów).

![obraz14](images/entries/1ccd4651fd333335c687c1195322df4b49f59b6f.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ustawienie trybu odniesienia współrzędnych dla warstw symbolu wypełnienia wzorem liniowym i punktowym
Warstwy symbolu wypełnienia wzorem liniowym i punktowym mają nowe ustawienie trybu odniesienia współrzędnych, które pozwala dostosować zakotwiczenie wzorów. W praktyce umożliwia to spójne wyrównanie wzorów na sąsiadujących i nakładających się obiektach.

![rzeźba terenu](https://changelog.qgis.orgimages/entries/e36d0e51676a76cf1655adc1453fd2a2e8a449b6.gif)

![obraz16](images/entries/afd8b9d9b32f494472a3787323764d9266f6f6ff.gif)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Kontrola przycinania znaczników w wypełnieniach wzorem punktowym
Ta nowa opcja pozwala kontrolować sposób przycinania znaczników w wypełnieniu wzorem punktowym. Dostępne ustawienia obejmują:
- **Przytnij do kształtu**: znaczniki będą przycinane na granicy kształtu, więc mogą być widoczne \"ucięte\" znaczniki (tak samo jak w poprzednich wersjach QGIS)
- **Centroid znacznika wewnątrz kształtu**: znaczniki będą rysowane tylko wtedy, gdy ich centroid znajduje się wewnątrz kształtu, i **nie** będą przycinane do granicy kształtu
- **Znacznik całkowicie wewnątrz kształtu**: znaczniki będą rysowane tylko wtedy, gdy mieszczą się całkowicie wewnątrz kształtu
- **Bez przycinania**: całe symbole znaczników będą rysowane, jeśli **dowolna** część znacznika znajduje się wewnątrz kształtu

![obraz17](images/entries/4fcff106088f49e8828b8dfcbaa0867c7735aa71.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Funkcje wyrażeń do tworzenia fal trójkątnych/prostokątnych/krzywoliniowych
Dodaliśmy kilka nowych funkcji wyrażeń, które tworzą \"faliste linie\" wzdłuż granic geometrii. Dostępne są różne kształty fal, w tym:
- Fala (zbliżona do sinusoidy)
- trójkątna
- kwadratowy

Dodano też funkcje wyrażeń do tworzenia fal w sposób regularny lub z elementem losowości.

W połączeniu z generatorami geometrii wyrażenia te pozwalają uzyskać bardzo zaawansowane efekty kartograficzne!

![obraz18](images/entries/fc0f7dd38a16926620e0d1d62cce022b9d2618e5.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Etykietowanie
### Nowość: Jednostki \"procentowe\" dla rozmiaru bufora tekstu, przesunięcia cienia i promienia rozmycia
Teraz można ustawiać rozmiar bufora tekstu, przesunięcie cienia i promień rozmycia cienia jako procent rozmiaru czcionki. Pozwala to tworzyć formaty tekstu, których składniki proporcjonalnie skalują się przy zmianie rozmiaru tekstu, zamiast stosować stałe rozmiary bufora i cienia, które trzeba dostosowywać osobno po zmianie rozmiaru tekstu.

![obraz19](images/entries/4e05a38133304694f05b0c70e73750436581f3ef.gif)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Położenie etykiet definiowane danymi za pomocą geometrii punktowych
Można teraz powiązać położenie etykiet definiowane danymi z polem lub wyrażeniem zawierającym geometrię punktową. (Poprzednie wersje QGIS pozwalały ustawiać położenie definiowane danymi tylko za pomocą dwóch osobnych pól liczbowych x i y).

Ta zmiana pozwala również używać narzędzia *Przesuń etykietę* do zmiany położenia etykiety powiązanej z polem zawierającym geometrię punktową. Nowe położenie etykiety jest wówczas zapisywane w tym atrybucie jako geometria punktowa.

![obraz20](images/entries/0d4347d53e5b2383aab0b5207dcc9dd6317faf3f.webp)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Damiano Lombardi](http://OPENGIS.ch)
### Nowość: Rozciąganie tekstu w etykietach i formatach tekstu
To ulepszenie pozwala rozciągać lub zwężać tekst w poziomie o współczynnik procentowy. Często przydaje się to do dostosowywania szerokości czcionek, aby zmieścić nieco więcej tekstu w etykietach (oczywiście przy zachowaniu umiaru\... nadużywanie rozciągania czcionek może dać naprawdę koszmarne rezultaty!)

**Uwaga:** To ulepszenie wymaga Qt 6.3+ lub forka wersji 5.15 rozwijanego przez KDE. (W innych kompilacjach ustawienia rozciągania są ukryte i nie można ich zmieniać)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Renderowanie
### Funkcja: Renderowanie warstw jako grup
To kolejne ekscytujące ulepszenie kartograficzne, które otwiera zupełnie nowe możliwości symbolizacji i wizualizacji map w QGIS!

Przed tym ulepszeniem QGIS umożliwiał grupowanie warstw w drzewie warstw w celu porządkowania projektów, ale grupy te nie wpływały na sposób renderowania warstw składowych. W QGIS 3.24 wprowadziliśmy nową opcję \"*Renderuj jako grupę*\" dla tych grup warstw, która sprawia, że podczas renderowania mapy wszystkie warstwy składowe są renderowane jako jeden spłaszczony obiekt.

Ta opcja jest dostępna w panelu stylizacji warstw po zaznaczeniu warstwy grupowej. Panel ten umożliwia również sterowanie wyglądem grupy jako całości za pomocą ustawień krycia całej grupy, trybu mieszania i efektów warstwy!

Dodatkowo, gdy warstwa należy do grupy z włączoną nową opcją *Renderuj jako grupę*, dostępne będą nowe tryby mieszania, które podczas renderowania wykonują operacje typu \"przycinanie\". Pozwalają one uzyskać bardzo efektowne rezultaty, takie jak przycinanie renderowanej zawartości jednej warstwy na podstawie zawartości drugiej warstwy — \"maski\"!

![obraz21](images/entries/aa14990a802d70d0302c5441ea955248bc1dd40d.webp)

Tę funkcję sfinansował Andrew Fletcher.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa \"Wzoru linii\" podczas konwersji stylów warstw kafelków wektorowych Mapbox GL
Dzięki zupełnie nowej warstwie symbolu linii rastrowej QGIS 3.24 poprawnie renderuje teraz stylizację wzoru linii Mapbox GL w nowo dodanych warstwach kafelków wektorowych.

![obraz22](images/entries/8a1550b27e8d8252b4b79267b0cef1c72ff10659.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Obsługa stylów tła w warstwach kafelków wektorowych ze stylizacją Mapbox GL
Teraz poprawnie renderujemy wszystkie predefiniowane style tła w warstwach kafelków wektorowych ze stylami Mapbox GL. Znacznie poprawia to wygląd warstw kafelków wektorowych z ciemnymi stylami!

![obraz23](images/entries/38d362b08812fcb3d9129f2f8881d3bf02e77703.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Funkcje 3D
### Funkcja: Uwzględnianie kolejności według Z podczas renderowania chmur punktów w 2D
Dodaliśmy opcję renderowania chmur punktów w widokach mapy 2D zgodnie z kolejnością według Z. Po włączeniu nowej opcji porządkowania *od dołu do góry* punkty o większych wartościach Z będą zasłaniać punkty położone niżej \-- dając efekt prawdziwego zdjęcia w rzucie ortogonalnym. Dostępna jest też opcja odwrotnego sortowania (*od góry do dołu*), przy której scena wygląda tak, jakby oglądano ją od spodu.

![obraz24](images/entries/7edd9bfb77f56b17d2c74c43a8ca1a8ab7456298.webp)

Tę funkcję sfinansowano w ramach [finansowania społecznościowego: Ulepszenia obsługi danych wysokościowych i chmur punktów w QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Dokowanie i oddokowywanie widoków 3D
Zdawaliśmy sobie sprawę, że korzystanie z dokowanych widżetów do wyświetlania map 3D bywa niewygodne, a zmiana ich rozmiaru i przesuwanie w wielu sytuacjach frustrują, ponieważ widżety mają tendencję do ponownego dokowania podczas zmiany rozmiaru! W QGIS 3.24 dodaliśmy możliwość przełączania map 3D z dokowalnego widżetu na samodzielne okno (i z powrotem na dokowany widżet), dzięki czemu tymi widokami mapy można teraz zarządzać, zmieniać ich rozmiar i przesuwać je tak jak standardowe okno aplikacji.

![obraz25](images/entries/0ee88178c41fb6f57e0cc9ebe92256c58cfd9f55.gif)

Tę funkcję sfinansowano w ramach [finansowania społecznościowego: Ulepszenia obsługi danych wysokościowych i chmur punktów w QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Tę funkcję opracowała [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Menedżer widoków mapy 3D
Wcześniej zamknięcie widoku mapy 3D, a następnie zapisanie projektu powodowało utratę tego widoku i wszystkich jego ustawień po ponownym otwarciu projektu. Dlatego w QGIS 3.24 dodaliśmy \"*Menedżer widoków mapy 3D\"*, który umożliwia wyświetlanie listy widoków mapy 3D w projektach, ich usuwanie, zmianę nazw i powielanie!

Dodaliśmy również nowe menu \"*Widoki mapy 3D*\", które zawiera wszystkie utworzone widoki mapy 3D, zapewniając do nich łatwy dostęp!

![obraz26](images/entries/4a38d45cc87a5068e3729f2d0091067178975164.webp)

Tę funkcję sfinansowano w ramach [finansowania społecznościowego: Ulepszenia obsługi danych wysokościowych i chmur punktów w QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Tę funkcję opracowała [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Ulepszona nawigacja kamerą
Domyślny tryb nawigacji we wcześniejszych wersjach QGIS czasami zachowywał się dziwnie podczas przemieszczania się, obracania lub przybliżania i oddalania. Włożyliśmy wiele wysiłku w ulepszenie sterowania kamerą, więc od QGIS 3.24 nawigacja kamerą powinna działać bardziej naturalnie i podobnie jak w innych programach do tworzenia map 3D.

Więcej szczegółów znajdziesz we wpisie [Rozwiązywanie problemów z terenem i kamerą w 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/215)

Tę funkcję sfinansowano z grantu QGIS.org (2021)

Tę funkcję opracowała [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Układy wydruku
### Funkcja: Pełne możliwości renderowania tekstu w etykietach tekstowych układu
W starszych wersjach QGIS dodawanie do tekstu w układach map efektów takich jak cień wymagało stosowania sztuczek, na przykład użycia HTML i CSS. Koniec ze sztuczkami! W wersji 3.24 umożliwiamy korzystanie ze znanych właściwości dostępnych w ustawieniach tekstu etykiet także w tekście w układach! Oznacza to, że do elementów tekstowych w układach można teraz dodawać cienie, bufory tekstu, tła, odstępy między literami i wyrazami itp.

![obraz27](images/entries/42e4f30b9e1adc647a7b7ef774186d8b90374a9f.gif)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wyrażenia
### Funkcja: Funkcja geometry_type
Nowa funkcja `geometry_type` zwraca ogólny typ geometrii (tj. \'Point\', \'Line\' lub \'Polygon\').

![obraz28](images/entries/503ad2cbcbf9b3ac0b46a624fe4d501dbf2db89d.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: sortowanie według rozmiaru przecięcia w funkcji overlay_intersects
Wprowadziliśmy kolejne ulepszenia funkcji `overlay_intersects`. Zmiana dodaje do istniejącej funkcji dwa nowe opcjonalne argumenty:
- **return_details**: działa tylko w połączeniu z wyrażeniem. Ustaw na true, aby zwrócić listę map zawierających (nazwy kluczy w cudzysłowach) identyfikator obiektu \'id\', wynik wyrażenia \'result\' i wartość nakładania się \'overlap\'. Gdy warstwa docelowa jest poligonowa, zwracany jest również promień największego koła wpisanego \'radius\'.
- **sort_by_intersection_size**: działa tylko w połączeniu z wyrażeniem. Ustaw na true, aby zwrócić wyniki uporządkowane malejąco według wartości nakładania się.

![obraz29](images/entries/74ef8569e9142ace7235302fd562a6729821ee7e.webp)

Tę funkcję sfinansował [Urząd Geoinformacji Kantonu Solura](https://geo.so.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Nowość: wyświetlanie wszystkich nazw pól warstw podczas tworzenia wyrażeń
Aby zaoszczędzić czas, udostępniamy teraz listę wszystkich nazw pól ze wszystkich warstw projektu bezpośrednio w kreatorze wyrażeń. Podwójne kliknięcie dowolnej z tych nazw pól doda ją do wyrażenia jako wartość tekstową (`'field_name'`).

![obraz30](images/entries/e08ee30c934aa44f05b3037531e9502fd0d1feee.webp)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Nowość: funkcja represent_attributes
Ta nowa funkcja zwraca mapę, w której kluczami są wszystkie nazwy atrybutów (pól), a wartościami — skonfigurowane wartości reprezentacji. Wartość reprezentacji atrybutu zależy od typu widżetu skonfigurowanego dla tego atrybutu.

Funkcji można używać bez argumentów, z jednym lub z większą liczbą argumentów:
- Jeśli funkcja zostanie wywołana bez parametrów, zwróci reprezentację atrybutów **bieżącego obiektu** z bieżącej warstwy.
- Jeśli funkcja zostanie wywołana tylko z parametrem \'feature\', zwróci reprezentację atrybutów wskazanego obiektu z bieżącej warstwy.
- Jeśli funkcja zostanie wywołana z parametrami \'layer\' i \'feature\', zwróci reprezentację atrybutów wskazanego obiektu ze wskazanej warstwy.

![obraz31](images/entries/2d81dc010346379fa47fb7f2e301f41d0b7f42fb.webp)

Tę funkcję sfinansował kanton Solura

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Opcjonalne minimalne pole części wspólnej i minimalny promień koła dla overlay_intersection
Dodaliśmy dwa opcjonalne argumenty do funkcji wyrażeń `overlay_intersection()`:
- `min_overlap`: dla poligonów opcjonalna minimalna powierzchnia przecięcia w jednostkach bieżącego obiektu podniesionych do kwadratu (jeśli wynikiem przecięcia jest wiele poligonów, przecięcie zostanie zwrócone, gdy co najmniej jeden z poligonów ma powierzchnię większą lub równą podanej wartości), dla linii opcjonalna minimalna długość w jednostkach bieżącego obiektu (jeśli wynikiem przecięcia jest wiele linii, przecięcie zostanie zwrócone, gdy co najmniej jedna z linii ma długość większą lub równą podanej wartości)
- `min_inscribed_circle_radius`: tylko dla poligonów opcjonalny minimalny promień największego okręgu wpisanego w przecięcie, wyrażony w jednostkach bieżącego obiektu (jeśli wynikiem przecięcia jest wiele poligonów, przecięcie zostanie zwrócone, gdy co najmniej jeden z poligonów ma promień największego okręgu wpisanego większy lub równy podanej wartości). Więcej informacji o predykacie GEOS, na którym opiera się ta funkcja, znajdziesz w opisie funkcji ST_MaximumInscribedCircle w PostGIS.

![obraz32](images/entries/c94c8c8c3879b90c6c0a602d8d932c505a9a6868.webp)

Tę funkcję sfinansował kanton Solura

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Nowość: funkcja map_prefix_keys
W QGIS 3.24 dodaliśmy nową funkcję `map_prefix_keys`, która przyjmuje mapę i przedrostek, a zwraca mapę ze wszystkimi kluczami poprzedzonymi tym przedrostkiem.

Przykład: `map_prefix_keys(map('1','one','2','two'), 'prefix-')`

zwraca: `{ 'prefix-1': 'one', 'prefix-2': 'two' }`

![obraz33](images/entries/f8f2becdcaaa40fb07b3bb875928b3edcbdedcfc.webp)

Tę funkcję sfinansował kanton Solura

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Nowość: funkcje densify_by_count i densify_by_distance
Z tej możliwości, dostępnej wcześniej tylko w panelu narzędzi przetwarzania, można teraz korzystać także w wyrażeniach!

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: niezależne obracanie części geometrii wieloczęściowych za pomocą funkcji wyrażeń \"rotate\"
Nowa opcja \"per_part\" funkcji wyrażeń \"rotate\" pozwala obracać każdą część geometrii wieloczęściowej wokół środka tej części (zamiast wokół środka całej geometrii). To ulepszenie ma wspomagać symbolizację, gdy funkcja rotate jest używana jako narzędzie kartograficzne w warstwie symbolu typu generator geometrii.

![obraz34](images/entries/c70899168f010b55fedad4b28e90aab687158a80.gif)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: funkcja apply_dash_pattern
Ta interesująca nowa funkcja wyrażeń stosuje wzór kreskowania do geometrii, zwracając wielolinię utworzoną przez wykreślenie każdej linii (lub pierścienia) geometrii wejściowej zgodnie ze wzorem linii przerywanej.

Można ustawić reguły określające sposób dopasowania wzoru kreskowania na końcach linii. Jeśli określisz regułę początku lub końca, opcja \"adjustment\" określa, czy w celu zastosowania tych reguł dopasowywane są długości zarówno kresek, jak i przerw, czy tylko kresek lub tylko przerw.

Możesz też ustawić opcjonalne przesunięcie wzoru, aby określić, w którym miejscu wzoru ma zaczynać się wynik.

![obraz35](images/entries/ba54e83091593860e9e61425565b085ad082f5ff.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: funkcja scale
Ta nowa funkcja wyrażeń pozwala skalować geometrię (zmieniać jej rozmiar). Podobnie jak funkcja \'rotate\', przyjmuje opcjonalne położenie punktu, względem którego ma być wykonywane skalowanie. Jeśli nie określono punktu zaczepienia, skalowanie odbywa się względem środka prostokąta ograniczającego geometrię.

![obraz36](images/entries/6dd5dd5783c501d294a289cfbdabf9ce58b4c481.webp)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: filtrowanie według wielu atrybutów w funkcji get_feature
Rozszerzyliśmy funkcję `get_feature` o filtrowanie według wielu atrybutów, dodając możliwość przekazania na wejściu tablicy wartości filtra.

Tę funkcję opracował [Alex](https://github.com/roya0045)
## Zarządzanie danymi
### Funkcja: Obsługa edycji zbiorczej w edytorze relacji
Dodaliśmy nowy tryb edycji zbiorczej w edytorze relacji, który umożliwia szybkie dodawanie obiektów potomnych do wielu obiektów nadrzędnych. Usprawnia to zarządzanie danymi, pozwalając na przykład zaznaczyć wiele drzew i jednym kliknięciem dodać do wszystkich wpis dotyczący pielęgnacji.

![obraz37](images/entries/c610c679ea1906d12ca9d4893e60796fd8a3ecab.gif)

Tę funkcję sfinansował [QGIS Model Baker](https://opengisch.github.io/QgisModelBaker)

Tę funkcję opracował [Damiano Lombardi, OPENGIS.ch](https://github.com/domi4484)
## Metadane i MetaSearch
### Funkcja: Obsługa OGC API - Records w MetaSearch
Zaktualizowaliśmy narzędzie MetaSearch, dodając obsługę standardu [OGC API - Records](https://ogcapi.ogc.org/records) (OARec). W ramach rozwoju OGC API standard OGC API - Records jest następcą OGC:CSW (podobnie jak OGC API - Features jest następcą WFS itd.).

Standard OGC API - Records jest obecnie w trakcie opracowywania, a aktualny harmonogram przewiduje publikację RFC przez OGC w 1. kwartale 2022 r. Prosimy zatem pamiętać, że specyfikacja ma status projektu i w ciągu najbliższych kilku miesięcy może jeszcze ulec pewnym zmianom. W ciągu najbliższych kilku miesięcy musimy jeszcze dopracować sposób obsługi linków umożliwiających wykonywanie działań (co powinno być znaczącym usprawnieniem w porównaniu z procesem publikowania, wyszukiwania i wiązania w CSW).

Dodanie tej funkcji do QGIS znacznie ułatwia wyszukiwanie i przyniesie długoterminowe korzyści zarówno użytkownikom, jak i dostawcom.

![obraz38](images/entries/5422b5fd0f6fce0bff486b0268a425f7498b1efc.webp)

Tę funkcję opracował [Tom Kralidis](https://github.com/tomkralidis)
## Formularze i widżety
### Funkcja: Akcje wysyłania formularzy metodą HTTP POST
W QGIS 3.24 dodaliśmy dwie nowe akcje HTTP POST, podobne do istniejącej akcji `Open`, która używa żądania HTTP GET.

Te dwie akcje różnią się sposobem kodowania danych formularza:
1. application/x-www-form-urlencoded
2. multipart/form-data

W obu przypadkach dane są przekazywane do akcji w adresie URL zakodowanym zgodnie z zasadami kodowania URL.

Nowa funkcja `url_encode(<map>)` umożliwia przekształcenie słownika (mapy) do zakodowanego formatu.

Odpowiedź z przesłanego adresu URL jest otwierana przez system operacyjny za pośrednictwem `QDesktopServices::openUrl()` po zapisaniu jej treści w pliku tymczasowym.

![obraz39](images/entries/7d4d7ec8aa1eb9c16be7e2e8dad3af8c6fc900a1.webp)

Tę funkcję sfinansował kanton Solura

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Nowy przycisk do otwierania tabeli atrybutów dla odfiltrowanych obiektów
Dodaliśmy do formularza atrybutów (w trybie wyszukiwania) nowy przycisk, który umożliwia otwarcie tabeli atrybutów przefiltrowanej tak, aby wyświetlała tylko pasujące obiekty.

![obraz40](images/entries/1dfb86fa1bec6a73056c703ae49504cc2b61fb7a.gif)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Narzędzia analizy
### Funkcja: Dodanie metody obliczania okrągłości do poligonu krzywoliniowego
Dodaliśmy do `QgsCurvePolygon` metodę \"roundness\", która pozwala obliczyć \"okrągłość\" obiektu powierzchniowego na podstawie formuły `Roundness = (4 * pi * Area) / Perimeter^2`.

Dodaliśmy także nowe wyrażenie i narzędzie przetwarzania do obliczania okrągłości. Narzędzie przetwarzania tworzy nową warstwę z okrągłością każdego obiektu zapisaną w nowym polu.

![obraz41](images/entries/0ebc31c2437a3f5595257edd778d3f2fcbca9486.webp)

Tę funkcję opracował [Antoine Facchini](https://github.com/Koyaani)
## Processing
### Funkcja: Algorytm wyodrębniania etykiet
W wersji 3.24 dodaliśmy do panelu narzędzi przetwarzania QGIS nowe narzędzie: \"Wyodrębnij etykiety\". Jak sugeruje nazwa, algorytm ten wyodrębnia informacje o etykietach z mapy wyrenderowanej w określonym zasięgu i skali.

Wyodrębnione informacje o etykietach obejmują ich położenie (w postaci geometrii punktowych), nazwę powiązanej warstwy i ID obiektu, a także właściwości wyglądu etykiet, takie jak obrót, tekst, wyrównanie, rodzina czcionki, rozmiar, waga itp.

Algorytm generuje również dla warstwy wynikowej domyślny styl bez symboli, ale z etykietami. Pozwala to przeciągać i upuszczać zapisane warstwy w projektach, a etykiety są wyświetlane dokładnie tak, jak zostały wyeksportowane.

Jeśli podczas wyodrębniania etykiet zostanie wskazany motyw mapy, wyeksportowane etykiety będą zgodne z widocznością i symbolizacją tego motywu. Jeśli pole pozostanie puste, zostaną użyte warstwy aktualnie widoczne w projekcie.

![obraz42](images/entries/b2149ac307c233bac0cfcb25166a573c8d55d200.webp)

Tę funkcję sfinansowało [TEKSI](https://www.teksi.ch/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Opcjonalny parametr zasięgu wyjściowego w algorytmie kalkulatora rastra GDAL
Przy korzystaniu z GDAL 3.3 lub nowszego algorytm kalkulatora rastra GDAL w panelu algorytmów przetwarzania QGIS pozwala teraz określić opcjonalny parametr \"zasięg wyjściowy\". Może to być bardzo przydatne podczas pracy z dużymi zestawami danych, często pozwalając uniknąć tworzenia pośredniego przyciętego rastra przed uruchomieniem algorytmu kalkulatora.

![obraz43](images/entries/7ebbfa145decc6a81678410d53e4d96709d6b2c7.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Opcjonalny parametr zasięgu w algorytmie GDAL przycinania rastra według maski
Dodaliśmy opcjonalny parametr zasięgu do algorytmu GDAL \"Przytnij raster według maski\", który może się przydać podczas pracy z dużymi zestawami danych rastrowych.

![obraz44](images/entries/08731bc9d93110cb048f5ac8c9256c9b7556694d.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Przebudowa historii przetwarzania
QGIS 3.24 zawiera częściową implementację mechanizmu opisanego w [QEP 130](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/130) i przenosi dziennik historii przetwarzania do tego mechanizmu.

Jest to znacznie bardziej elastyczne podejście do przechowywania historii przetwarzania, ponieważ pozwala nam zapisywać nieograniczoną ilość dodatkowych informacji o uruchomionym narzędziu (w tym wszystkie parametry wejściowe, wyniki wyjściowe, a także pełny dziennik tekstowy!). Dziennik historii jest teraz przechowywany w bazie danych sqlite zamiast w używanym wcześniej pliku tekstowym, co pozwala wydajniej zapisywać, odczytywać i filtrować dane.

Nowy mechanizm może znaleźć zastosowanie nie tylko w przetwarzaniu — mógłby również służyć do przechowywania historii innych operacji użytkownika, takich jak edycja projektu, eksport układów itp.!

W przyszłości będziemy korzystać z tego mechanizmu, aby dalej rozbudowywać okno dialogowe historii przetwarzania. W wersji 3.24 wykorzystujemy go do udostępnienia kilku przydatnych dodatków w oknie historii:
- Po kliknięciu wpisu w dzienniku prawym przyciskiem myszy dostępna jest nowa opcja kopiowania parametrów wykonania jako równoważnego polecenia \"qgis_process\" wiersza poleceń. Daje to niezwykle prosty sposób generowania poleceń qgis_process do wykonania w interfejsie wiersza poleceń (CLI).
- Kliknięcie wpisu prawym przyciskiem myszy wyświetla również nową opcję \"Kopiuj jako JSON\", która kopiuje ciąg znaków JSON zawierający parametry wejściowe i ustawienia algorytmu

![obraz45](images/entries/d20797cd802b8ecea77a8e1e1d96bf5fcc075f86.webp)

Funkcję tę sfinansował [Instytut Badań nad Przyrodą i Lasami](https://www.inbo.be/en) rządu Flandrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zaawansowane działania w oknach dialogowych przetwarzania
Dodaliśmy nowe działania w oknie dialogowym przetwarzania, w tym **kopiuj jako polecenie qgis_process** oraz **kopiuj/wklej jako JSON**. Łącznie działania te:
- Umożliwiają łatwe skopiowanie równoważnego polecenia PyQGIS, które uruchamia narzędzie z parametrami zdefiniowanymi w oknie dialogowym
- Umożliwiają łatwe generowanie poleceń qgis_process za pomocą graficznego interfejsu QGIS, także ze złożonymi wartościami parametrów, takimi jak wyniki w formacie GeoPackage z określonymi warstwami
- Pozwalają skopiować ustawienia zdefiniowane w oknie dialogowym w formacie tekstowym, aby można je było łatwo zapisać, a następnie przywrócić, wklejając wartości.
- Umożliwiają łatwe skopiowanie ustawień do formatu JSON odczytywanego przez qgis_process, co pozwala łatwo sprawdzić oczekiwany format nawet w przypadku złożonych parametrów (takich jak parametry interpolacji TIN).

![obraz46](images/entries/d372e3463624cffbf522dd16d72d17570a7c511b.webp)

Funkcję tę sfinansował [Instytut Badań nad Przyrodą i Lasami](https://www.inbo.be/en) rządu Flandrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Eksport do pojedynczego pliku w algorytmie eksportu atlasu do PDF
Możesz teraz wyeksportować układ atlasu do pojedynczego (zbiorczego) pliku PDF za pomocą algorytmu przetwarzania \"Eksportuj układ atlasu jako PDF\".

![obraz47](images/entries/ced24ad63c3ff2bf6d47b975a965e6a0b9b28466.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Modele projektu widoczne w menu Projekt
Dodaliśmy nowe podmenu do menu \"Projekt\", które wyświetla wszystkie modele przetwarzania zapisane w bieżącym projekcie. Pozwala to szybko uruchamiać modele właściwe dla danego projektu, zarówno pojedynczo, jak i w trybie wsadowym!

![obraz48](images/entries/46c8c42ecd96ab046c3e8fcf944607621f43b2f8.webp)

Tę funkcję sfinansował kanton Solura

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dodanie parametru docelowego i wyniku typu chmura punktów do narzędzi przetwarzania
Rozszerzyliśmy i usprawniliśmy obsługę chmur punktów w narzędziach przetwarzania poprzez:
- Naprawienie filtrowania warstw chmur punktów w widżecie opartym na `QgsProcessingMapLayerComboBox`, używanym do obsługi parametrów
- Dodanie typu parametru docelowej chmury punktów oraz typów wyników w postaci chmur punktów wraz z odpowiednimi widżetami. (Obecnie są one przydatne dla zewnętrznych dostawców algorytmów i wtyczek, które tworzą wyniki w postaci chmur punktów.)
- Udostępnienie nowo dodanych parametrów wynikowych i docelowych chmury punktów w otoczce `algfactory`

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Obsługa pól tablicowych
W QGIS 3.24 zapewniliśmy polom typu tablicowego pełnoprawną obsługę w panelu Algorytmy przetwarzania! Wszystkie poniższe algorytmy zostały zaktualizowane, aby obsługiwać pola tablicowe:
- Algorytm „Przekształć pola”;
- Algorytm „Agreguj”;
- Algorytm „Dodaj pole do tabeli atrybutów”;
- Algorytm „Kalkulator pól”; oraz
- Algorytm zaawansowanego kalkulatora pól (tj. w Pythonie)

Tę funkcję sfinansowała firma [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Opcje projektu i programu
### Funkcja: Argument \--no-python narzędzia qgis_process
Ten nowy, opcjonalny parametr wiersza poleceń narzędzia qgis_process pozwala pominąć uruchamianie modułu Przetwarzanie z obsługą Pythona, gdy nie jest ona wymagana. Może to znacznie skrócić czas uruchamiania qgis_process!

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Pomijanie obsługi \"uszkodzonych warstw\" podczas uruchamiania
Dodaliśmy obsługę nowej flagi wiersza poleceń dla pliku wykonywalnego `qgis`, która pozwala wyłączyć domyślne okno dialogowe wyświetlane podczas otwierania projektu z brakującymi lub uszkodzonymi warstwami:

    [--skipbadlayers]       don't prompt for missing layers
    
Przykładowe wywołanie: `./qgis --skipbadlayers` lub `./qgis -B`

Ta opcja przydaje się, gdy użytkownicy korzystają z automatyzacji lub innych procesów wykonywanych po uruchomieniu programu i nie chcą, by obecność uszkodzonych warstw w projekcie przerywała jego uruchamianie. Po uruchomieniu QGIS zignoruje brakujące warstwy, ale nadal będą one oznaczone jako uszkodzone na liście warstw.

Tę funkcję zaproponował Giuseppe Baiamonte podczas QGIS Open Day 17 grudnia 2021 r. i zaimplementowano ją na żywo w trakcie tego wydarzenia.

![obraz49](images/entries/3b60790eb1b2f970940e9280d3eccee6a6f2b8f9.webp)

Tę funkcję opracował [Tim Sutton](https://github.com/timlinux)
### Funkcja: Wartości parametrów qgis_process można przekazywać jako obiekt JSON przez stdin
Udostępniamy teraz mechanizm obsługi złożonych parametrów wejściowych algorytmów podczas uruchamiania narzędzia wiersza poleceń qgis_process.

Aby wskazać, że parametry będą przekazywane przez stdin, polecenie qgis_process musi mieć następujący format
``` 
qgis_process run algid -
```
(ze znakiem `-` na końcu zamiast zwykłej listy argumentów).

Obiekt JSON musi zawierać klucz \"inputs\", którego wartością jest mapa wartości parametrów wejściowych.
``` 
echo "{"inputs": {\"INPUT\": \"my_shape.shp\", DISTANCE: 5}}" | qgis_process run native:buffer -
```
W tym obiekcie JSON można też uwzględnić dodatkowe ustawienia, takie jak jednostki odległości, jednostki powierzchni, elipsoida i ścieżka do projektu:
``` 
{
    'ellipsoid': 'EPSG:7019',
    'distance_units': 'feet',
    'area_units': 'ha',
    'project_path': 'c:/temp/my_project.qgs'
    'inputs': {'DISTANCE': 5, ..... }
}
```
(Przekazanie parametrów wejściowych przez stdin automatycznie ustawia format wyjściowy wyników na \--json.)

Jednym z głównych powodów wprowadzenia tego ulepszenia jest umożliwienie bibliotekom qgis_process dla języka R obsługi takich typów parametrów jak agregaty!

Funkcję tę sfinansował [Instytut Badań nad Przyrodą i Lasami](https://www.inbo.be/en) rządu Flandrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Uruchamianie algorytmów skryptowych Pythona bezpośrednio przez qgis_process
Narzędzie wiersza poleceń qgis_process obsługuje teraz bezpośrednie uruchamianie algorytmu skryptowego Pythona przez podanie ścieżki do pliku .py zamiast ID algorytmu lub ścieżki do pliku modelu!

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Źródła danych
### Funkcja: Bardziej zrozumiałe komunikaty o błędach kafelków rastrowych XYZ, WMS i kafelków wektorowych
Błędy serwera występujące podczas żądań sieciowych XYZ, kafelków wektorowych lub WMS są teraz wyświetlane bezpośrednio w oknie QGIS na pasku komunikatów. Komunikaty o tych błędach są teraz znacznie bardziej szczegółowe i pomocne, ponieważ wszędzie tam, gdzie to możliwe, uwzględniliśmy oryginalny tekst błędu z odpowiedzi!

![obraz50](images/entries/006a532d89422cfe5ddb6638ae635384e4f8b8f2.gif)

Tę funkcję sfinansowała firma [MapTiler](https://www.maptiler.com/)

Tę funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funkcja: Gotowe połączenie z kafelkami Mapzen Global Terrain
QGIS ma teraz wbudowaną obsługę formatu NMT Terrarium dla warstw WMS/XYZ. Ponadto można teraz bez dodatkowej konfiguracji dodawać kafelki Mapzen Global Terrain udostępniane na AWS. Nową opcję MapZen znajdziesz w sekcji XYZ panelu przeglądarki. Użytkownicy mają teraz natychmiastowy dostęp do globalnego źródła NMT dla swoich projektów!! Zobacz także <https://registry.opendata.aws/terrain-tiles/>

![obraz51](images/entries/68cfde8b146eb42d4e75fd089adb2fbe8e7e5012.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Metoda uwierzytelniania HMAC SHA256 dla MapTiler
Dodaliśmy nową metodę uwierzytelniania przeznaczoną dla MapTiler, która umożliwia korzystanie z tokena zaszyfrowanego za pomocą HMAC-SHA256.

![obraz52](images/entries/3f4f8ef8eef605c25bf84e0e86420c6493e02729.webp)

Tę funkcję sfinansowała firma [MapTiler](https://www.maptiler.com/)

Tę funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funkcja: Parametr szablonu {usage} dla kafelków rastrowych XYZ i kafelków wektorowych
W przypadku warstw rastrowych opartych na kafelkach XYZ oraz warstw kafelków wektorowych umożliwiamy teraz wstawianie parametru szablonu {usage} (oprócz {x}, {y}, {z}). Jeśli ten parametr jest obecny, zostanie zastąpiony kontekstem, w którym wykonywane jest żądanie.

Możliwe wartości kontekstu to:
- **view** - gdy żądanie pochodzi z widoku mapy 2D lub 3D
- **export** - gdy żądanie pochodzi z eksportu warstwy lub układu wydruku w celu uzyskania wysokiej jakości wyników (podglądy map w projektancie układu wydruku są klasyfikowane jako "view")
- **unknown** - gdy żądanie pochodzi z innego kontekstu, ale jego źródło jest nieznane

Ta funkcja jest przydatna dla klientów MapTiler, którzy muszą rozpoznawać kontekst wykorzystania kafelków, aby odpowiednio naliczać opłaty użytkownikom.

Tę funkcję sfinansowała firma [MapTiler](https://www.maptiler.com/)

Tę funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Nowość: Konwersja kafelków rastrowych WMTS/XYZ na model terenu (NMT)
W QGIS 3.24 wprowadziliśmy możliwość konwersji rastrowych zestawów danych WMTS/XYZ na jednokanałową warstwę rastrową typu zmiennoprzecinkowego zgodnie z predefiniowanym schematem kodowania.

Możesz aktywować tę opcję i wybrać schemat kodowania (obecnie dostępne są \"MapTiler Terrain RGB\" i \"Terrarium Terrain RGB\") w ustawieniach źródła połączenia XYZ lub w Menedżerze źródeł danych podczas dodawania warstwy WMST.

Wybrany konwerter przekształci źródłowe wartości RGB na wartości zmiennoprzecinkowe dla każdego piksela. Po wczytaniu warstwa będzie prezentowana jako jednokanałowa warstwa rastrowa typu zmiennoprzecinkowego, gotowa do nadania stylu za pomocą mechanizmu renderującego pseudokolor lub cieniowanie rzeźby terenu!

![obraz53](images/entries/6010ce9b5ad8a9d4bc3130b537c74a567be6df23.webp)

Tę funkcję sfinansowała firma [MapTiler](https://www.maptiler.com/)

Tę funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Nowość: Pola typu tablicowego w warstwach tymczasowych
Możesz teraz dodawać pola typu tablicowego bezpośrednio do nowo tworzonych warstw tymczasowych. (Choć warstwy tymczasowe już wcześniej obsługiwały pola typu tablicowego, użytkownicy nie mieli możliwości ich dodawania podczas tworzenia nowej warstwy tymczasowej.)

![obraz54](images/entries/57bd4059d12ad5ef94acb42989824a746de92582.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Pola typu JSON w nowych warstwach GeoPackage
Dodaliśmy obsługę tworzenia pól typu JSON bezpośrednio w nowo tworzonych warstwach GeoPackage. (Choć warstwy GeoPackage już wcześniej obsługiwały pola typu JSON, użytkownicy nie mogli ich dodawać podczas tworzenia nowej warstwy.)

![obraz55](images/entries/a96a3edb24bb7e7132fdb353b77ea1a1c98ed9ef.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Nadpisywanie typów danych w tekście rozdzielanym i inne ulepszenia
W wersji 3.24 poświęciliśmy nieco uwagi dostawcy danych tekstu rozdzielanego, wprowadzając kilka ulepszeń, w tym:

**Obsługa i automatyczne wykrywanie typu logicznego**

Typy danych logicznych są teraz w pełni obsługiwane i automatycznie rozpoznawane, gdy wszystkie rekordy w kolumnie zawierają jedną z poniższych wartości (bez rozróżniania wielkości liter):
- t/f
- true/false
- yes/no
- 0/1

Pola logiczne są również wykrywane na podstawie pliku CSVT w formacie GDAL/GeoCSV, np.

`Integer(Boolean)`

Możesz też dodać własne reprezentacje tekstowe wartości TRUE/FALSE (na przykład zlokalizowane wartości \"tak\"/\"nie\").

**Zmiana automatycznie określonego typu kolumny**

Typy kolumn są określane automatycznie (najpierw przez skanowanie ograniczonej części pliku, aby zapewnić natychmiastową informację zwrotną, a następnie przez pełne skanowanie pliku, które odbywa się w osobnym wątku, aby nie blokować interfejsu graficznego, i które użytkownik może przerwać). Typy są prezentowane w interfejsie graficznym w polach kombi, a użytkownik może zmienić automatycznie określone typy.

**Ulepszona obsługa CSVT**.

CoordX, CoordY, Point(X/Y), WKT są teraz rozpoznawane zgodnie ze specyfikacją na stronie <https://giswiki.hsr.ch/GeoCSV>

![obraz56](images/entries/998275eaa241752a63c889c4c428948f6702d7ed.webp)

Tę funkcję sfinansowało miasto Freiburg im Breisgau

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Nowa metoda uwierzytelniania oparta na nagłówkach HTTP
Dla żądań sieciowych dostępna jest nowa metoda uwierzytelniania, która obsługuje uwierzytelnianie za pomocą nagłówków HTTP zdefiniowanych przez użytkownika. W żądaniach tych można uwzględnić wiele niestandardowych nagłówków.

Jest to przydatne w różnych sytuacjach, na przykład gdy usługa WMS wymaga klucza API przekazywanego w nagłówku HTTP o nazwie `X-API-KEY`. Nagłówek ten można teraz dołączać do żądań wysyłanych z QGIS w celu uwierzytelnienia w punkcie końcowym usługi WMS.

![obraz57](images/entries/72f6e13c97be1a5e3e4d3aafdee9eef6d77a5bfe.webp)

Tę funkcję opracował [Tom C](https://github.com/Cumminsc9)
### Funkcja: Udostępnianie dodatkowych kolumn geometrii PostGIS jako geometrii z przypisanym układem współrzędnych
Zgodnie z dyskusją w [tym zgłoszeniu](https://github.com/qgis/QGIS/pull/45007) dodaliśmy obsługę udostępniania dodatkowych kolumn geometrii z dostawcy danych Postgres jako QgsReferencedGeometry. Pozwala to wydajniej korzystać z dodatkowych kolumn geometrii za pośrednictwem API. Na przykład przy rozmieszczaniu etykiet można użyć dodatkowej kolumny geometrii zamiast geometrii obiektu. Pola będą prezentowane w tabeli atrybutów jako `WKT [CRS User-Friendly Identifier]`.

Można z tego korzystać w wyrażeniach oraz na karcie właściwości rozmieszczania etykiet, gdzie za pomocą właściwości Punkt można powiązać położenie etykiety z drugą kolumną geometrii. Jeśli używasz jej do etykietowania, druga kolumna geometrii będzie aktualizowana automatycznie, gdy użyjesz narzędzia przesuwania, a kolumna jest typu Geometria. Jeśli kolumna jest typu tekstowego, również można jej użyć jako drugiej geometrii, stosując np.

    geom_from_wkt("my wkt string field")
    
W tym przypadku kolumna będzie jednak tylko do odczytu.

Teraz więc, jeśli masz dodatkową kolumnę geometrii, możesz np. użyć w wyrażeniach:

    buffer("my_second_geom_column", 10)
    
i to zadziała.

{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Ostrzeżenie
Zmienia to zachowanie istniejących projektów.

{{<rich-content-end >}}

{{<rich-box-end >}}

![obraz58](images/entries/2f2169f6a9927916d3841b63333982a5417a3a0c.webp)

Tę funkcję sfinansowała firma [OPENGIS.ch](https://www.opengis.ch)

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch](https://github.com/m-kuhn)
## QGIS Server
### Funkcja: Lepsza kontrola łańcucha przepływu odpowiedzi za pomocą filtrów serwera
Nowe filtry umożliwiają sterowanie łańcuchem wywołań dzięki nowym funkcjom wywołania zwrotnego filtrów, które mogą zwracać wartość sterującą zatrzymującą propagację. Pozwala to lepiej kontrolować dane przesyłane strumieniowo i przepływ odpowiedzi.
- Oznacz `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()` jako przestarzałe
- Dodaj nowe metody `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()`, które zwracają wartości logiczne służące do sterowania przepływem danych
- Obsługuj sterowanie przepływem w `QgsFilterResponseDecorator::flush()`

Tę funkcję opracował [David Marteau](https://github.com/dmarteau)
## Ważniejsze poprawki
### Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Nieprawidłowe odwzorowanie rastra na ekranach HIDPI | [#46882](https://github.com/qgis/QGIS/issues/46882) | [PR #46931](https://github.com/qgis/QGIS/pull/46931) | Do zrobienia |
| Brak możliwości przetłumaczenia tytułu Menedżera źródeł danych | [#46929](https://github.com/qgis/QGIS/issues/46929) | [PR #46932](https://github.com/qgis/QGIS/pull/46932) | Do zrobienia |
| QGIS 3.22 - Identyczne nazwy map w kompozytorze wydruków | [#46927](https://github.com/qgis/QGIS/issues/46927) | U mnie działa |  |
| Resetujące się atrybuty pogrubienia i kursywy etykiet | [#46896](https://github.com/qgis/QGIS/issues/46896) | U mnie działa |  |
| NameError: name \'QGISAPP\' is not defined podczas używania stop_app() | [#46883](https://github.com/qgis/QGIS/issues/46883) | U mnie działa w systemie Linux na gałęzi master, problem może dotyczyć tylko systemu Windows |  |
| Warstwa wirtualna nie wczytuje się poprawnie po ponownym otwarciu projektu | [#46834](https://github.com/qgis/QGIS/issues/46834) | [PR #46938](https://github.com/qgis/QGIS/pull/46938) | Do zrobienia |
| Awaria QGIS podczas wywoływania readLayerXml() | [#46741](https://github.com/qgis/QGIS/issues/46741) | U mnie działa |  |
| Awaria podczas zmiany orientacji strony w układzie | [#46575](https://github.com/qgis/QGIS/issues/46575) | [PR #46972](https://github.com/qgis/QGIS/pull/46972) | Do zrobienia |
| Funkcja \"sortuj\" w tabeli atrybutów sortuje pola liczbowe jako tekst | [#34935](https://github.com/qgis/QGIS/issues/34935) | [PR #47035](https://github.com/qgis/QGIS/pull/47035) | Do zrobienia |
| OAPIF: brak api-key w żądaniu do punktu końcowego /collections | [#46535](https://github.com/qgis/QGIS/issues/46535) | [PR #47145](https://github.com/qgis/QGIS/pull/47145) | Do zrobienia |
| Brak zapisu XML w podpowiedziach w oknie dialogowym zapisu plików wektorowych | [#46508](https://github.com/qgis/QGIS/issues/46508) | [PR #47148](https://github.com/qgis/QGIS/pull/47148) | Do zrobienia |
| Opcja pomijania wartości spoza zakresu w mechanizmie renderującym symbole interpolowane powoduje artefakty, jeśli wartość początkowa jest poza zakresem | [#46362](https://github.com/qgis/QGIS/issues/46362) | [PR #47174](https://github.com/qgis/QGIS/pull/47174) | Do zrobienia |
| Warunek szerokość początkowa \> szerokość końcowa jest ignorowany przy użyciu \"dokładnej\" metody interpolacji kolorów | [#46371](https://github.com/qgis/QGIS/issues/46371) | [PR #47195](https://github.com/qgis/QGIS/pull/47195) | Do zrobienia |
| Układy QGIS: \"Nadpisywanie zdefiniowane przez dane\" nie działa dla adresu URL źródła HTML | [#34395](https://github.com/qgis/QGIS/issues/34395) | U mnie działa (zamknięte - to nie błąd) |  |
| (Nie)wymuszanie ukrycia formularza w widżecie relacji | [#47226](https://github.com/qgis/QGIS/issues/47226) | [PR #47245](https://github.com/qgis/QGIS/pull/47245) | Do zrobienia |
| Protokół uwierzytelniania Oauth2 nie uwzględnia zdefiniowanego numeru portu w adresie URL przekierowania w QGIS 3.22.1 | [#46354](https://github.com/qgis/QGIS/issues/46354) | u mnie działa (zgłoszenie pozostawione otwarte) |  |
| QByteArray z zawartością HTML/tekstową jako wynik funkcji wyrażenia zakłóca wyświetlanie podglądu wyrażenia | [#46174](https://github.com/qgis/QGIS/issues/46174) | [PR #47229](https://github.com/qgis/QGIS/pull/47229) | Do zrobienia |
| Warstwa rastrowa wyeksportowana do GeoPackage ze znakiem \'ß\' w nazwie nie jest od razu wczytywana do projektu | [#45965](https://github.com/qgis/QGIS/issues/45965) | u mnie działa (zgłoszenie zamknięte) |  |
| Sortowanie tabeli atrybutów w układach wydruku nie działa, gdy nazwa kolumny zawiera spacje | [#43744](https://github.com/qgis/QGIS/issues/43744) | [PR #47249](https://github.com/qgis/QGIS/pull/47249) | Do zrobienia |
| Nieprawidłowa legenda zakresu skali po zastosowaniu logarytmicznej symbolizacji stopniowanej do warstwy wektorowej | [#45454](https://github.com/qgis/QGIS/issues/45454) | [PR #47259](https://github.com/qgis/QGIS/pull/47259) | Ryzykowne? |
| naprawa awarii serwera | nie zgłoszono | [PR #47271](https://github.com/qgis/QGIS/pull/47271) | Do zrobienia |
| Wczytywanie z wiersza poleceń projektu QGIS z projektu PostgreSQL | [#47270](https://github.com/qgis/QGIS/issues/47270) | [PR #47272](https://github.com/qgis/QGIS/pull/47272) | Do zrobienia |
| Funkcja agregująca z filtrem nie działa w menedżerze układów | [#45552](https://github.com/qgis/QGIS/issues/45552) | U mnie działa (zamknięte) |  |
| Widżet mapy wartości: niespójność między \"wartością\" a \"opisem\" po dodaniu tabeli do układów wydruku | [#41798](https://github.com/qgis/QGIS/issues/41798) | [PR #47300](https://github.com/qgis/QGIS/pull/47300) | Do zrobienia |
| Brakujące wpisy w tabeli atrybutów w układzie z atlasem przy podziale strony | [#44086](https://github.com/qgis/QGIS/issues/44086) | [PR #47303](https://github.com/qgis/QGIS/pull/47303) | Do zrobienia |
| Serwer OAPIF: filtr bbox nie działa, jeśli układ współrzędnych źródła danych jest inny niż EPSG:4326/WGS84 | [#47302](https://github.com/qgis/QGIS/issues/47302) | [PR #47318](https://github.com/qgis/QGIS/pull/47318) | Do zrobienia |
| Sterowanie widocznością w projektancie „przeciągnij i upuść” za pomocą wyrażenia z warunkiem IS NOT NULL dla pola nie działa, jeśli pole jest skonfigurowane z użyciem HTML | [#47363](https://github.com/qgis/QGIS/issues/47363) | [PR #47432](https://github.com/qgis/QGIS/pull/47432) | Ryzykowne? |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Alessandro Pasotti](https://www.qcooperative.net/)
### Poprawki błędów — Sandro Santilli
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Algorytm DistanceWithin nie działa z dostawcą danych PostgreSQL | [#45352](https://github.com/qgis/QGIS/issues/45352) | [PR #46971](https://github.com/qgis/QGIS/pull/46971) | [PR #47076](https://github.com/qgis/QGIS/pull/47076) |
| GH_WORKSPACE -\> QGIS_WORKSPACE | [PR #47060](https://github.com/qgis/QGIS/pull/47060) |  |  |
| Ulepszenie dokumentacji dotyczącej uruchamiania testów | [PR #47057](https://github.com/qgis/QGIS/pull/47057) |  |  |
| Użyj zmiennych do konfiguracji połączenia PostgreSQL w teście authmanager | [PR #47059](https://github.com/qgis/QGIS/pull/47059) |  |  |
| Wykorzystaj ponownie wartość postgis_version z metody opisu pgsql, mogącą pochodzić z pamięci podręcznej | [PR #47393](https://github.com/qgis/QGIS/pull/47393) | [PR #47401](https://github.com/qgis/QGIS/pull/47401) |  |
| Ufaj kluczom głównym warstw skonfigurowanych przez wtyczkę DBManager TopoViewer | [#47389](https://github.com/qgis/QGIS/issues/47389) | [PR #47390](https://github.com/qgis/QGIS/pull/47390) | [PR #47403](https://github.com/qgis/QGIS/pull/47403) |
| Ulepszone komunikaty debugowania w klasie QgsPostgresConn | [PR #47396](https://github.com/qgis/QGIS/pull/47396) |  |  |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawione przez [Sandra Santilliego](https://strk.kbt.io/)
### Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.21.0: predefiniowana transformacja wymagała pliku \"nehpgn.gsb\", ale pobiera plik \"nehpgn.tif\", który nie działa | [#45470](https://github.com/qgis/QGIS/issues/45470) | [PR #46918](https://github.com/qgis/QGIS/pull/46918) | [PR #46952](https://github.com/qgis/QGIS/pull/46952) |
| Warstwa rastrowa jest przesunięta, gdy bbox jest większy niż odwzorowana warstwa rastrowa | [#34518](https://github.com/qgis/QGIS/issues/34518) | [PR #46939](https://github.com/qgis/QGIS/pull/46939) | [PR #46956](https://github.com/qgis/QGIS/pull/46956) |
| Filtr dla warstwy WFS: brak przycisku \"Tabele\" | [#46887](https://github.com/qgis/QGIS/issues/46887) | To nie jest błąd |  |
| Coś prostszego niż SQL do filtrowania warstwy WFS | [#46888](https://github.com/qgis/QGIS/issues/46888) | [PR #47056](https://github.com/qgis/QGIS/pull/47056) | [PR #47132](https://github.com/qgis/QGIS/pull/47132) |
| zmiana nazw/usuwanie kolumn zajmuje dużo czasu w przypadku dużych warstw wektorowych | [#47012](https://github.com/qgis/QGIS/issues/47012) | [GDAL PR 5193](https://github.com/OSGeo/gdal/pull/5193) | [GDAL PR 5204](https://github.com/OSGeo/gdal/pull/5204) |
| Otwarcie wektorowego pliku GeoPackage w QGIS modyfikuje ten plik, nawet gdy użytkownik nie wprowadza żadnych zmian | [#23991](https://github.com/qgis/QGIS/issues/23991) | [PR #47098](https://github.com/qgis/QGIS/pull/47098) | [PR #47301](https://github.com/qgis/QGIS/pull/47301) |
| Nieprawidłowe rozpoznawanie układu współrzędnych Mapinfo | [Zgłoszenie GDAL #5217](https://github.com/OSGeo/gdal/issues/5217) | [PR #47149](https://github.com/qgis/QGIS/pull/47149) | [PR #47157](https://github.com/qgis/QGIS/pull/47157) |
| Awaria podczas eksportu do dxf z opcją \"Symbolizacja warstwy symbolu\" | [#46245](https://github.com/qgis/QGIS/issues/46245) | [PR #47277](https://github.com/qgis/QGIS/pull/47277) | [PR #47297](https://github.com/qgis/QGIS/pull/47297) |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Even Rouault](https://www.spatialys.com/)
### Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Próba dodania GPKG z Menedżera źródeł danych powoduje awarię QGIS z gałęzi głównej | [#46463](https://github.com/qgis/QGIS/issues/46463) | [PR #46928](https://github.com/qgis/QGIS/pull/46928) | nie dotyczy |
| Nazwa wyświetlana we właściwościach warstwy nie jest automatycznie uzupełniana | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #47016](https://github.com/qgis/QGIS/pull/47016) |  |
| Poprawki w QgsGeometry::addPart + nowe przypadki testowe | nie zgłoszono | [PR #47009](https://github.com/qgis/QGIS/pull/47009) |  |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawione przez [Denisa Rouzauda](http://www.opengis.ch/)
### Poprawki błędów autorstwa Alexa Bruya
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Obraz w układzie: parametry SVG oparte na danych powinny być nieaktywne dla niezgodnych obrazów | [#26524](https://github.com/qgis/QGIS/issues/26524) | [PR #46976](https://github.com/qgis/QGIS/pull/46976) |  |
| TypeError w MetaSearch podczas dodawania danych WFS | [#46135](https://github.com/qgis/QGIS/issues/46135) | [PR #46993](https://github.com/qgis/QGIS/pull/46993) | [PR #47003](https://github.com/qgis/QGIS/pull/47003) |
| Algorytm „Podziel warstwę wektorową” nie eksportuje jednocześnie wartości null i pustych | [#38105](https://github.com/qgis/QGIS/issues/38105) | [PR #46997](https://github.com/qgis/QGIS/pull/46997) | [PR #47030](https://github.com/qgis/QGIS/pull/47030) |
| menedżer źródeł danych nie otwiera się z właściwym podmenu dla źródeł danych chmur punktów | [#42881](https://github.com/qgis/QGIS/issues/42881) | [PR #46998](https://github.com/qgis/QGIS/pull/46998) | [PR #47002](https://github.com/qgis/QGIS/pull/47002) |
| Import SLD nie rozpoznaje kodowania HTML w odwołaniach do czcionek TTF | [#27263](https://github.com/qgis/QGIS/issues/27263) | [PR #46975](https://github.com/qgis/QGIS/pull/46975) | [PR #47040](https://github.com/qgis/QGIS/pull/47040) |
| Błąd podczas otwierania okna dialogowego wczytywania danych z MetaSearch | [#40490](https://github.com/qgis/QGIS/issues/40490) | U mnie działa |  |
| Nazwa wyświetlana we właściwościach warstwy nie jest automatycznie uzupełniana | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #46978](https://github.com/qgis/QGIS/pull/46978) |  |
| Brak możliwości dodania pakietu MVT zapisanego w pliku MBtiles inaczej niż metodą „przeciągnij i upuść” | [#36449](https://github.com/qgis/QGIS/issues/36449) | [PR #47028](https://github.com/qgis/QGIS/pull/47028) | [PR #47068](https://github.com/qgis/QGIS/pull/47068) |
| \"GDAL: rasteryzuj z nadpisaniem na podstawie atrybutu\" nie odświeża/nie wczytuje ponownie danych wynikowych | [#45729](https://github.com/qgis/QGIS/issues/45729) | [PR #47055](https://github.com/qgis/QGIS/pull/47055) | [PR #47105](https://github.com/qgis/QGIS/pull/47105) |
| Nie działa usuwanie kolumny w parametrze macierzowym w Projektancie modeli | [#45694](https://github.com/qgis/QGIS/issues/45694) | [PR #47064](https://github.com/qgis/QGIS/pull/47064) | [PR #47067](https://github.com/qgis/QGIS/pull/47067) |
| Nieprawidłowa sygnatura QgsProcessingParameterMeshDatasetGroups przy eksporcie do Pythona | nie zgłoszono | [PR #47152](https://github.com/qgis/QGIS/pull/47152) | [PR #47156](https://github.com/qgis/QGIS/pull/47156) |
| Komunikat o błędzie wyświetlany, gdy nie można uruchomić narzędzi GRASS, jest (teraz) nieprawidłowy | [#46052](https://github.com/qgis/QGIS/issues/46052) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Umiejscowienie ustawienia przetwarzania \"Pomiń nieprawidłowe obiekty wejściowe\" wprowadza w błąd | [#42557](https://github.com/qgis/QGIS/issues/42557) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Niespójna liczba miejsc dziesiętnych w narzędziu Identyfikuj | [#27929](https://github.com/qgis/QGIS/issues/27929) | [PR #47173](https://github.com/qgis/QGIS/pull/47173) |  |
| qgis_process nie wyświetla dostawców algorytmów zainstalowanych za pośrednictwem wtyczki Pythona | [#41120](https://github.com/qgis/QGIS/issues/41120) | [PR #47258](https://github.com/qgis/QGIS/pull/47258) | [PR #47263](https://github.com/qgis/QGIS/pull/47263) |
| Nie można usunąć plików .shp i .dbf za pomocą kodu Pythona (removeMapLayers, deleteShapeFile) | [#39428](https://github.com/qgis/QGIS/issues/39428) | U mnie działa |  |
| Opcja rozszerzenia w QgsProcessingParameterFile | [#45633](https://github.com/qgis/QGIS/issues/45633) | To nie jest błąd |  |
| Zmień widżet \"edytuj regułę\" etykiet w pełnoprawne okno dialogowe z przyciskami | [#36761](https://github.com/qgis/QGIS/issues/36761) | [PR #47305](https://github.com/qgis/QGIS/pull/47305) |  |
| Mylenie tabulatorów i spacji w edytorze Pythona formularza edycji | [#46988](https://github.com/qgis/QGIS/issues/46988) | [PR #47345](https://github.com/qgis/QGIS/pull/47345) | [PR #47352](https://github.com/qgis/QGIS/pull/47352) |
| Błąd podczas tworzenia bufora z pustej warstwy z zaznaczoną opcją \'Agreguj wynik\' | [#46396](https://github.com/qgis/QGIS/issues/46396) | [PR #47348](https://github.com/qgis/QGIS/pull/47348) | [PR #47384](https://github.com/qgis/QGIS/pull/47384) |
| QGIS nie zastępuje przecinków w nazwach warstw podczas eksportu do DXF (przez co jest niezgodny z programem AutoCAD) | [#47381](https://github.com/qgis/QGIS/issues/47381) | [PR #47418](https://github.com/qgis/QGIS/pull/47418) | [PR #47430](https://github.com/qgis/QGIS/pull/47430) |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawione przez Alexa Bruya
### Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Poprawka parsowania EXP_FILTER w żądaniu WFS GetFeature | [lista dyskusyjna](https://www.mail-archive.com/qgis-user@lists.osgeo.org/msg50029.html) | [PR #47029](https://github.com/qgis/QGIS/pull/47029) | Zbyt ryzykowne |
| Poprawka nazwy pliku wyjściowego przy zapisie rastra w formacie bez rozszerzenia | nie zgłoszono | [PR #46992](https://github.com/qgis/QGIS/pull/46992) | Do zrobienia |
| Dokument i wyjątki WFS GetFeature | nie zgłoszono | [PR #47198](https://github.com/qgis/QGIS/pull/47198) | Do zrobienia |
| Wykluczenie układu wydruku we właściwościach projektu -\> serwer nie uniemożliwia wykonania żądania GetPrint dla tego układu | [#46140](https://github.com/qgis/QGIS/issues/46140) | [PR #47199](https://github.com/qgis/QGIS/pull/47199) | Do zrobienia |
| Serwer: nie można włączyć punktu końcowego aktualizacji API WFS3 (PUT/PATCH) dla warstw bez geometrii | [#46119](https://github.com/qgis/QGIS/issues/46119) | U mnie działa |  |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Pau Blottiere](https://hytech-imaging.fr/)
### Poprawki błędów autorstwa Matthiasa Kuhna
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono obsługę wieloczęściowych żądań HTTP POST | [#46989](https://github.com/qgis/QGIS/issues/46989) | [PR #47006](https://github.com/qgis/QGIS/pull/47006) | nie jest potrzebne |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Matthias Kuhn](https://www.opengis.ch/)
### Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Dodano rozszerzenie .tsv do filtra obsługiwanych plików tekstowych z separatorami | zgłoszono w nagraniu ekranu w serwisie YouTube | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | oczekuje |
| Naprawiono odwrócone położenie punktów zakotwiczenia na linii dla etykiet umieszczonych poniżej linii | nie zgłoszono | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | [PR #47181](https://github.com/qgis/QGIS/pull/47181) |
| Naprawiono nieprawidłowy kod zwracany przez QgsProcessingModelAlgorithm::fromFile, gdy plik nie istnieje | nie zgłoszono | [PR #47161](https://github.com/qgis/QGIS/pull/47161) | [PR #47162](https://github.com/qgis/QGIS/pull/47162) |
| Naprawiono liczne regresje w narzędziu Georeferencja | wiele | nie zgłoszono | oczekuje |
| Zapobieżono wyświetlaniu niektórych niepożądanych okien komunikatu \"nieobsłużony wyjątek\", które mogą pojawiać się podczas poruszania myszą | zgłoszono w nagraniu ekranu w serwisie YouTube | [Propozycja zmian #47138](https://github.com/qgis/QGIS/pull/47138) | [Propozycja zmian #47154](https://github.com/qgis/QGIS/pull/47154) |
| Nie używaj niestandardowej palety w oknie dialogowym obsługi awarii, ponieważ powoduje ona nieczytelność tekstu w ciemnych motywach | [#47065](https://github.com/qgis/QGIS/issues/47065) | [Propozycja zmian #47110](https://github.com/qgis/QGIS/pull/47110) | [Propozycja zmian #47136](https://github.com/qgis/QGIS/pull/47136) |
| Nie podbarwiaj lekko ikon zaznaczonych elementów na listach | [#47065](https://github.com/qgis/QGIS/issues/47065) | [Propozycja zmian #47133](https://github.com/qgis/QGIS/pull/47133) | nie nadaje się |
| Napraw wyjątek Pythona zgłaszany po uruchomieniu algorytmu działającego w miejscu, który nie wymaga parametrów | zgłoszono w nagraniu ekranu w serwisie YouTube | [Propozycja zmian #47108](https://github.com/qgis/QGIS/pull/47108) | [Propozycja zmian #47130](https://github.com/qgis/QGIS/pull/47130) |
| Naprawiono wyświetlanie etykiet obiektów spoza zakresu dat kontrolera czasu | [#45160](https://github.com/qgis/QGIS/issues/45160) | [PR #47119](https://github.com/qgis/QGIS/pull/47119) | [PR #47126](https://github.com/qgis/QGIS/pull/47126) |
| Naprawiono renderowanie zakrzywionych etykiet z orientacją zależną od linii | [#45051](https://github.com/qgis/QGIS/issues/45051) | [PR #47118](https://github.com/qgis/QGIS/pull/47118) | [PR #47137](https://github.com/qgis/QGIS/pull/47137) |
| Zapewniono domyślne uwzględnianie dostawców GRASS, SAGA i OTB podczas inicjalizacji przetwarzania w zewnętrznych skryptach | [#45935](https://github.com/qgis/QGIS/issues/45935) | [PR #47114](https://github.com/qgis/QGIS/pull/47114) | [PR #47121](https://github.com/qgis/QGIS/pull/47121) |
| Wyświetl opisowy komunikat o błędzie, gdy nie można użyć narzędzia obrotu etykiet z powodu nieprawidłowych wyrażeń | [#47091](https://github.com/qgis/QGIS/issues/47091) | [Propozycja zmian #47112](https://github.com/qgis/QGIS/pull/47112) | nie nadaje się |
| QgsRasterDataProvider.block() zwraca nieprawidłowy obiekt QgsRasterBlock, jeśli żądany rozmiar bloku przekracza określony próg | [#47097](https://github.com/qgis/QGIS/issues/47097) | [Propozycja zmian #47106](https://github.com/qgis/QGIS/pull/47106) | [PR #47129](https://github.com/qgis/QGIS/pull/47129) |
| Naprawiono brak ikon dla pól typu tablicowego | [#47078](https://github.com/qgis/QGIS/issues/47078) | [PR #47086](https://github.com/qgis/QGIS/pull/47086) | nie nadaje się |
| Zastosowano prawidłowy sposób usuwania przypisania pola definiującego położenie etykiety po usunięciu kolumny pomocniczej | [#46403](https://github.com/qgis/QGIS/issues/46403) | [PR #47085](https://github.com/qgis/QGIS/pull/47085) | [PR #47088](https://github.com/qgis/QGIS/pull/47088) |
| Naprawiono sortowanie atlasu przy złożonych nazwach pól | [#40332](https://github.com/qgis/QGIS/issues/40332) | [PR #47083](https://github.com/qgis/QGIS/pull/47083) | [PR #47103](https://github.com/qgis/QGIS/pull/47103) |
| poprawiono obsługę pól przy konwersji do trybu opartego na regułach | [#46459](https://github.com/qgis/QGIS/issues/46459) | [PR #47081](https://github.com/qgis/QGIS/pull/47081) | [PR #47104](https://github.com/qgis/QGIS/pull/47104) |
| Naprawiono błąd, przez który opcje \'Zapisz wszystkie style/Zapisz bieżący styl\' pojawiały się dopiero po zamknięciu i ponownym otwarciu okna właściwości warstwy | [#46596](https://github.com/qgis/QGIS/issues/46596) | [PR #47080](https://github.com/qgis/QGIS/pull/47080) | nie nadaje się |
| Poprawiono czytelność tekstu przy korzystaniu z ciemnych motywów | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47071](https://github.com/qgis/QGIS/pull/47071) | [PR #47074](https://github.com/qgis/QGIS/pull/47074) |
| Naprawiono błędy sqlite przy uruchamianiu spowodowane logiką importu domyślnej bazy danych stylów | nie zgłoszono | [PR #47070](https://github.com/qgis/QGIS/pull/47070) | nie nadaje się |
| Naprawiono nieprawidłową zmianę kolorów w widżetach kolorów po najechaniu na nie wskaźnikiem myszy | nie zgłoszono | [PR #47069](https://github.com/qgis/QGIS/pull/47069) | [PR #47077](https://github.com/qgis/QGIS/pull/47077) |
| Zapobieżono błędom definicji układu współrzędnych podczas zamykania okna dialogowego ustawień | [#47014](https://github.com/qgis/QGIS/issues/47014) | [PR #47061](https://github.com/qgis/QGIS/pull/47061) | n/a |
| Naprawiono problem z ostrzeżeniem o zduplikowanym skrócie przy uruchamianiu | nie zgłoszono | [PR #46983](https://github.com/qgis/QGIS/pull/46983) | nie nadaje się |
| Naprawiono problem z \"blokowaniem się\" zdarzeń rolki myszy przy przewijaniu do dołu obszarów | nie zgłoszono | [PR #46958](https://github.com/qgis/QGIS/pull/46958) | [PR #46987](https://github.com/qgis/QGIS/pull/46987) |
| Oznaczono wiele sytuacji, w których transformacje przybliżone są odpowiednie, aby nie wyświetlać ostrzeżeń | [#45621](https://github.com/qgis/QGIS/issues/45621) | [PR #46957](https://github.com/qgis/QGIS/pull/46957) | [PR #46961](https://github.com/qgis/QGIS/pull/46961) |
| Naprawiono awarie podczas zapisywania stylów warstw | [#46954](https://github.com/qgis/QGIS/issues/46954) | [PR #46955](https://github.com/qgis/QGIS/pull/46955) | nie nadaje się |
| Naprawiono niedziałające narzędzie do łączenia obiektów | nie zgłoszono | [PR #46924](https://github.com/qgis/QGIS/pull/46924) | n/a |
| \[mssql\] Naprawiono działanie dostawcy przy ustawieniach regionalnych bazy danych uwzględniających wielkość liter | [#46907](https://github.com/qgis/QGIS/issues/46907) | [PR #46923](https://github.com/qgis/QGIS/pull/46923) | [PR #46949](https://github.com/qgis/QGIS/pull/46949) |
| \[mssql\] Naprawiono wstawianie obiektów, gdy nazwa atrybutu klucza głównego zawiera znaki specjalne | [#42290](https://github.com/qgis/QGIS/issues/42290) | [PR #46876](https://github.com/qgis/QGIS/pull/46876) | [PR #46903](https://github.com/qgis/QGIS/pull/46903) |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Nyall Dawson](https://north-road.com/)
### Poprawki błędów autorstwa Damiana Lombardiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono błąd #47089: nieprawidłowy punkt obrotu w podglądzie narzędzia obracania etykiet | [#47089](https://github.com/qgis/QGIS/issues/47089) | [PR #47124](https://github.com/qgis/QGIS/pull/47124) |  |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Damiano Lombardi](https://www.opengis.ch/)

{{<content-end >}}
