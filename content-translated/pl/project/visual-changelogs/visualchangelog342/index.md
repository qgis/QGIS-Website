---
HasBanner: false
draft: false
releaseDate: '2025-02-21'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.42
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.42{#changelog342 }
![](images/projects/b5beabaeef257557086b43ccdceffed3c78d8676.png)

Data wydania: 2025-02-21

Projekt QGIS z dumą ogłasza wydanie QGIS 3.42, które stanowi znaczący krok naprzód w rozwoju wolnych i otwartych systemów informacji geoprzestrzennej. To wydanie opiera się na solidnych podstawach poprzednich wydań, a jednocześnie wprowadza ekscytujące nowe funkcje i ulepszenia, które usprawnią pracę i dadzą użytkownikom większe możliwości prowadzenia analiz przestrzennych.

Wprowadzono istotne ulepszenia funkcji wykraczających poza tradycyjną ramkę mapy, obejmujące różne aspekty widoków mapy 3D, wykresów i profili, a także nowy widżet podglądu wirtualnej chmury punktów, który ułatwia poruszanie się po złożonych zestawach danych. Użytkownicy mają większą kontrolę nad funkcjami kartograficznymi dzięki takim zmianom jak właściwości etykiet oparte na CSS i rozszerzenia API Pythona. Wiele ulepszeń wprowadzono również w obsłudze zaawansowanych typów danych, takich jak siatki i chmury punktów.

Do panelu Algorytmy przetwarzania dodano nowy zestaw narzędzi do metadanych (wraz z różnymi innymi nowościami i ulepszeniami), a nowa funkcja pozwoli użytkownikom etykietować piksele danych rastrowych. Nie zapomniano o narzędziach układu, a konsola Pythona w QGIS również zyskała nową funkcję interaktywnej pomocy, bezpośrednio zintegrowaną ze źródłami dokumentacji projektu, aby ułatwić pracę programistom.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć [film z przeglądem nowości na YouTube](https://www.youtube.com/watch?v=v6Ejov4u7xk).

[![](https://img.youtube.com/vi/v6Ejov4u7xk/0.jpg)](https://www.youtube.com/watch?v=v6Ejov4u7xk)

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt większe lub mniejsze kwoty, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby poznać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.
## Styl
### Funkcja: Dodanie konfigurowalnego bufora zasięgu do symboli
W poprzednich wersjach QGIS w pewnych warunkach do renderowania uwzględniano tylko obiekty znajdujące się w zasięgu widoku mapy.

Powodowało to problemy z niektórymi rodzajami symbolizacji, zwłaszcza przy korzystaniu ze złożonych generatorów geometrii, ponieważ użytkownicy nie widzieli obiektów, których wyrenderowany symbol mógłby się pojawić w widoku mapy, ale sam obiekt źródłowy znajdował się poza nim.

Na przykład przy użyciu obiektu punktowego do wygenerowania poligonu bufora, np. za pomocą `buffer(@geometry, 7)`, bufor nie był renderowany, jeśli punkt znajdował się poza zasięgiem widoku mapy.

Nowa opcja konfiguracji symboli pozwala utworzyć bufor wokół zasięgu widoku mapy, aby objąć nim te dodatkowe obiekty w granicach określonych przez użytkownika i pogodzić wydajność z wymaganiami złożonych wizualizacji danych.

![](images/entries/bf954ba6632135c099f5e5d7f8db594e19dc01a2.png)

Opracowanie tej funkcji sfinansował Krajowy Urząd Geodezji Finlandii.

Tę funkcję opracował [Juho Ervasti](https://github.com/JuhoErvasti)
## Etykietowanie
### Funkcja: Etykietowanie rastrów
QGIS umożliwia teraz etykietowanie pikseli rastra wartościami pobranymi z kanału rastra. Etykiety są rejestrowane w silniku etykietowania, dzięki czemu są uwzględniane przy rozwiązywaniu konfliktów między etykietami i zapobieganiu ich nakładaniu się. Dostępne ustawienia obejmują:
- Wybór kanału, z którego pobierane są wartości
- Dostosowanie formatu liczb w etykietach za pomocą QgsNumericFormat
- Wykorzystuje mechanizm renderowania tekstu, dzięki czemu obsługuje bufory, cienie itp.
- Priorytet etykiety
- Widoczność zależna od skali
- Opcjonalna widoczność zależna od rozmiaru pikseli, tj. wyświetlanie tylko wtedy, gdy piksele mają rozmiar &gt; 4mm
- Sterowanie indeksem Z, tryb unikania nakładania się
- Opcja wyświetlania wartości przepróbkowanych na podstawie sąsiednich pikseli

![](images/entries/0ac302054a6a0e64bc140f4e7ebd403f0894a634.png)

Tę funkcję sfinansował kanton Neuchâtel

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Niestandardowe odstępy tabulacji w etykietach
Umożliwia ustawienie w etykietach listy niestandardowych odstępów tabulacji zamiast jednego odstępu. Pozwala to stosować różne progi między kolejnymi tabulatorami.

![](images/entries/fb24a7593018d5732f9e3b64a68912e38d431dd3.png)

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Obsługa właściwości tła CSS w module renderującym etykiety/tekst
QGIS obsługuje teraz właściwości CSS background-color i background-image w etykietach HTML.
- Tła są obsługiwane dla elementów blokowych (np. `<div>`) lub elementów w wierszu (np. `<span>`)
- W przypadku obrazów zapis CSS powinien mieć postać background-image: url(xx). Obsługiwane są ścieżki do plików lokalnych, linki http lub osadzona zawartość base64
- Tła nie są obsługiwane dla tekstu wzdłuż krzywej
- Tła HTML są zawsze renderowane nad dowolnym kształtem tła etykiety, a pod cieniami/buforami

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa marginesów CSS dla elementów blokowych w etykietach HTML
W QGIS dodano obsługę właściwości marginesów CSS dla elementów blokowych w module renderującym tekst. Szczegóły:
- Ta funkcja jest dostępna tylko dla elementów blokowych, np. DIV, P, H1-H6.
- Marginesy NIE są dostępne dla elementów span ani innych treści nieblokowych (ze względu na ograniczenia Qt)
- Marginesy można określać tylko w jednostkach pt
- Marginesy można określać za pomocą zapisu "margin-left: 5pt; margin-right: 10pt" itd. lub "margin: 5pt 0pt 10pt 0pt"
- Wartości ujemne są obsługiwane TYLKO dla dolnego marginesu (ze względu na ograniczenia Qt)

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa właściwości CSS line-height w etykietach HTML
W QGIS dodano obsługę właściwości CSS line-height w etykietach formatowanych w HTML.

Obsługuje właściwość line-height wyrażoną w punktach lub procentach, np. "line-height: 40pt" lub "line-height: 40%"

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Siatka
### Funkcja: Ustawienia zasięgu renderowania siatki
Ustawienia mechanizmu renderującego siatki obejmują teraz opcję wyznaczania granic Min/Max dla mechanizmu renderującego z paletą kolorów na podstawie bieżącego zasięgu widoku mapy. Można je powiązać z konkretnym widokiem mapy lub zmieniać w zależności od aktywnego widoku, stosując takie same zasady renderowania jak w przypadku warstw rastrowych.

![](images/entries/36f92b26c173dbaddf798eb572e795a1759b2b5e)

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Ulepszanie siatki metodą Delaunaya podczas edycji
Edycja siatki obejmuje teraz nową opcję ulepszania metodą Delaunaya. Podczas dodawania wierzchołka do ściany siatki funkcja ta umożliwia automatyczne ulepszanie sąsiednich ścian trójkątnych. Algorytm sprawdza, czy krawędzie tych sąsiednich ścian spełniają warunek Delaunaya, a jeśli nie, automatycznie odwraca krawędzie, aby poprawić jakość siatki.

![](images/entries/80bfb4d962708d894f5ae8735a8cf19d5de14dad.gif)

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Zarządzanie grupami zestawów danych w warstwach siatkowych
Warstwy siatkowe oferują teraz bardziej elastyczne zarządzanie grupami zestawów danych. Użytkownicy mogą dodawać do warstwy siatkowej grupy zestawów danych o tej samej nazwie (choć nie z tego samego URI). Aby uniknąć nieporozumień, do powtarzających się nazw będzie automatycznie dopisywany numer (np. "Pierwotna nazwa\_1").

Ponadto użytkownicy mogą teraz usuwać grupy zestawów danych z warstwy siatkowej, jednak można usuwać tylko dodane grupy zestawów danych (te, które nie są powiązane z pierwotnym plikiem źródłowym siatki), co zapobiega przypadkowemu usunięciu podstawowych danych.

![](images/entries/dc92e7714bf34361837b67c23cd3faf1ea5bb797)

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Akcje zaznaczania w siatce
Dodano dwie nowe akcje do zaznaczania wierzchołków na warstwach siatki:
- zaznacz izolowane wierzchołki, które nie należą do żadnej ściany
- zaznacz wszystkie wierzchołki warstwy siatki

Daje to użytkownikom większą kontrolę nad kryteriami zaznaczania konkretnych wierzchołków.

![](images/entries/537402aa2d62c6db821d0f6eea457785adfbfc86)

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Tryby przypisywania wysokości dodawanym wierzchołkom siatki
Narzędzie „Digitalizuj element siatki” ma dodatkowe menu, które pozwala użytkownikom wybrać metodę przypisywania wartości Z nowo tworzonym wierzchołkom. Nowe ustawienia obejmują:
- Preferuj siatkę, potem widżet Z (interpoluje wartość z z siatki, jeśli wierzchołek znajduje się wewnątrz ściany siatki, a w przeciwnym razie używa wartości z widżetu Z)
- Preferuj siatkę, potem teren (interpoluje wartość z z siatki, jeśli wierzchołek znajduje się wewnątrz ściany siatki, a w przeciwnym razie używa wartości terenu)
- Teren projektu (zawsze używa wartości Z terenu projektu)
- Widżet Z (zawsze pobiera wartości Z z widżetu)

W panelu „Przekształć wierzchołki siatki” dodano także nowy przycisk, który pozwala użytkownikom ustawić wartość Z zaznaczonych wierzchołków na podstawie wartości wyznaczonych z ustawień terenu projektu.

![](images/entries/134e4b88cb478ff8c1d72fc1eb35cf873e416ab4.png)

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Funkcje 3D
### Nowość: Widżet debugowania widoków 3D
Nowy boczny panel debugowania widoków mapy 3D skupia wszystkie związane z tym ustawienia w jednym miejscu.

![](images/entries/b676f80f03eeac81a44dd5d95c21a1dd1d968d42)

Tę funkcję opracował [Matej Bagar](https://github.com/Withalion)
## Chmury punktów
### Nowość: Podglądy wirtualnych chmur punktów w 2D
Zmieniono domyślny sposób wyświetlania VPC: jeśli podgląd jest dostępny, jest wyświetlany, a w przeciwnym razie przy oddalaniu widoku wyświetlane są zasięgi. Konfiguracja warstwy w panelu stylizacji zapewnia zaawansowaną kontrolę nad preferowanym sposobem wyświetlania, umożliwiając użytkownikom płynne przełączanie między wyświetlaniem samych zasięgów, samego podglądu lub obu naraz.

![](images/entries/76df45b4beff919f1428f39e13370c5bd48facb1.png)

Tę funkcję sfinansowała Klimadatastyrelsen

Tę funkcję opracował [Matej Bagar](https://github.com/Withalion)
## Układy wydruku
### Nowość: Dwukrotne kliknięcie uchwytu etykiety w układzie dopasowuje jej rozmiar do tekstu
Dwukrotne kliknięcie uchwytu automatycznie dopasuje rozmiar etykiety dokładnie do zawartego w niej tekstu (powiększając ją lub pomniejszając w razie potrzeby). Przeciwległy bok etykiety pozostanie na swoim miejscu, więc na przykład dwukrotne kliknięcie prawego dolnego uchwytu spowoduje przesunięcie prawego dolnego narożnika etykiety.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Działanie po dwukrotnym kliknięciu elementu układu
API QGIS rozszerzono o zdarzenie podwójnego kliknięcia elementów układu wydruku, co umożliwia wprowadzanie w przyszłości bardziej zaawansowanych funkcji (np. edycji elementu po dwukrotnym kliknięciu).

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Usprawnione tworzenie elementów opartych na węzłach w układzie
Zmieniono zachowanie narzędzi układu podczas digitalizacji kształtów, aby lepiej odpowiadało dotychczasowemu sposobowi pracy z narzędziami digitalizacji, co pozwala użytkownikom usuwać błędnie wprowadzone wierzchołki kształtów.

![](images/entries/65a754c47bc5d678e9716fc168d3802a96b04a2e.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Stosowanie rozmiaru strony układu do wszystkich stron
W panelu właściwości strony dla układów wielostronicowych dodano nowy przycisk "Zastosuj do wszystkich stron", aby użytkownicy mogli sprawniej zmieniać właściwości złożonych układów.

![](images/entries/17edee9a6187866ed824fe92134f088e32327056)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Nowy parametr jakości eksportu układu do JPG
Do ustawień eksportu układów wydruku do obrazów JPEG/JPG dodano nowy parametr jakości, aby zapewnić użytkownikom większą kontrolę nad ustawieniami eksportu.

![](images/entries/ddc1fa979771c938ec22dabcadefda2cd79aa96b)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Wektoryzacja
### Funkcja: Podświetlanie płaszczyzny przecięcia przy przycinaniu/wydłużaniu
Zmieniono wygląd i zachowanie funkcji Przytnij/wydłuż, aby lepiej odpowiadały sposobowi obsługi narzędzi zaawansowanej digitalizacji, tak aby granice geometrii były wyraźniej widoczne dla użytkowników.

![](images/entries/afff864bb555fcfba93b700cf4f63c7e2eb65390)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Zarządzanie danymi
### Funkcja: Włączenie przyciągania w Georeferencji
Do interfejsu Georeferencji dodano panel zaawansowanej digitalizacji i ustawienia przyciągania, aby zapewnić użytkownikom większą kontrolę nad punktami odniesienia podczas wyrównywania zestawów danych.

![](images/entries/5d2403406b6bf2644f6ba0d60a77364dc80b4c7b.png)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
### Funkcja: Ulepszenia obsługi STAC w Menedżerze źródeł danych
Klient STAC w QGIS rozszerza możliwości wprowadzone w QGIS 3.40 w ramach [QEP\#300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300) i obsługuje teraz dodatkowe funkcje, w tym:
- Wyszukiwanie w katalogu STAC w Menedżerze źródeł danych
- Zaawansowane filtrowanie zwróconych wyników
- Wyświetlanie lub ukrywanie w obszarze mapy zasięgów elementów wyników wyszukiwania
- Podświetlanie zasięgu wybranego elementu

![](images/entries/86d59b6e6bbcafcd505cc6301d26f55b295566db)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
## Formularze i widżety
### Funkcja: Dodatkowe ustawienia sortowania w widżecie „Relacja wartości”
Widżet „Relacja wartości” ma teraz kilka nowych ustawień sortowania, w tym:
- odwrócenie kolejności
- sortowanie według wybranego pola

![](images/entries/ea40b733da3f998b83590ce985986cf8438fe2d7)

Tę funkcję sfinansowało Consorzio della Bonifica Renana

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Kopiowanie i wklejanie konfiguracji widżetów podczas projektowania formularzy
Do panelu `Available Widgets` w oknie dialogowym właściwości warstwy wektorowej dodano menu kontekstowe, które umożliwia użytkownikom kopiowanie i wklejanie konfiguracji widżetów między polami tej samej warstwy, między polami różnych warstw w projekcie QGIS lub między polami warstw w różnych instancjach QGIS.

![Menu kontekstowe kopiowania i wklejania](images/entries/copy_paste_widget_configuration)

Tę funkcję sfinansowało miasto Pully (Szwajcaria)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Processing
### Funkcja: Narzędzia przetwarzania do obsługi metadanych
Do panelu narzędzi przetwarzania dodano nowe natywne algorytmy usprawniające obsługę metadanych warstw.
- Kopiuj metadane warstwy — kopiuje metadane z warstwy wejściowej do warstwy docelowej
- Zastosuj metadane warstwy — ustawia metadane warstwy na podstawie pliku QMD
- Eksportuj metadane warstwy — eksportuje metadane warstwy do pliku QMD
- Dodaj metadane historii — dodaje nowy wpis historii do istniejących wpisów zdefiniowanych dla warstwy
- Aktualizuj metadane warstwy — kopiuje niepuste pola metadanych z warstwy wejściowej do warstwy docelowej i pozostawia bez zmian te pola w warstwie docelowej, które są puste w warstwie wejściowej
- Ustaw pola metadanych — ustawia proste pola metadanych (identyfikator, identyfikator nadrzędny, tytuł, typ, kodowanie, język, układ współrzędnych, streszczenie, opłaty)

![](images/entries/a61da0150028588dafa6e2fb98c0f71d628bdd29.png)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Treść wyświetlana po najechaniu kursorem na wykresy punktowe oparta na wyrażeniach
Nowe ustawienia algorytmu przetwarzania „Wykres punktowy warstwy wektorowej” umożliwiają użytkownikom opcjonalne dodawanie tekstu wyświetlanego po najechaniu kursorem za pomocą wyrażeń QGIS.

![](images/entries/43b93ee8f5a7632654207f5d31345ea9a66ec538)

Tę funkcję opracował [Florian Neukirchen](https://github.com/florianneukirchen)
### Funkcja: Dodanie opcji uwzględniania atrybutów 'layer' i 'path' w narzędziu Złącz warstwy wektorowe
Do narzędzia przetwarzania „Złącz warstwy wektorowe” dodano nową opcję w postaci pola wyboru. Pozwala ona użytkownikom zdecydować, czy w wynikowej połączonej warstwie uwzględnić atrybuty layer i path z poszczególnych wejściowych warstw wektorowych. Domyślnie opcja ta jest włączona, aby zachować zgodność wsteczną.

Tę funkcję opracował [Nass](https://github.com/lanckmann)
### Funkcja: Przeniesienie narzędzia sprawdzania geometrii do narzędzi przetwarzania
Zgodnie z celami [QEP\#236](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/236), który zakłada uspójnienie i ujednolicenie wszystkich metod weryfikacji/ walidacji geometrii i topologii, narzędzie sprawdzania geometrii zostało teraz zintegrowane z panelem algorytmów przetwarzania QGIS.

Algorytmy te dodano odpowiednio do kategorii „Sprawdź geometrię” i „Napraw geometrię”, a każdy z nich zapewnia spójny sposób obsługi, przyjmując jedną warstwę wejściową i tworząc dwie warstwy wyjściowe.

W przypadku algorytmów przetwarzania służących do sprawdzania wyniki to:
- warstwa tego samego typu co warstwa wejściowa, zawierająca wyłącznie błędne geometrie
- warstwa punktowa z lokalizacjami błędów i informacjami o nich (ID obiektu, część, numer wierzchołka itp.)

W przypadku algorytmów przetwarzania służących do naprawy wynikami są:
- naprawiona warstwa tego samego typu co warstwa wejściowa, z obiektami poprawionymi zgodnie z wybraną metodą
- warstwa punktowa z lokalizacjami błędów i raportem z naprawy (informacją, czy błąd został naprawiony, oraz komunikatem o przetworzonym obiekcie)

![](images/entries/f1b235d2feb5b4fe396603fc0f0bbc039f9321fd.png)

Ta funkcja została sfinansowana przez QGIS (Grant OpenSource 2023) i Oslandia

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
### Funkcja: Dodanie tytułu, tytułów osi i osi logarytmicznych do wykresów
Algorytmy tworzenia wykresów w sekcji „Wykresy” narzędzi przetwarzania zostały rozszerzone o nowe funkcje.

Algorytmy wykresu punktowego, wykresu słupkowego i wykresu pudełkowego umożliwiają teraz określenie tytułów wykresów oraz tytułów osi jako parametrów opcjonalnych. Jeśli tytuły osi są puste, jako tytuł osi domyślnie używana jest nazwa pola.

Po wprowadzeniu pojedynczej spacji tytuł osi nie jest wyświetlany (co przywraca dotychczasowe zachowanie).

Wykresy punktowe obsługują teraz również skalę logarytmiczną na dowolnej z osi.

![](images/entries/5c84aa9c7e5fc0f4dcf6ba72b6f721a10380777a)

Tę funkcję opracował [Florian Neukirchen](https://github.com/florianneukirchen)
### Funkcja: Algorytm wyznaczania minimum i maksimum rastra w strefach
Dodano nowy algorytm, który wyodrębnia obiekty punktowe odpowiadające minimalnym i maksymalnym wartościom pikseli w obrębie stref poligonowych.

Wynik będzie zawierał po jednym obiekcie punktowym dla minimalnej i maksymalnej wartości rastra w każdej strefie wyznaczonej przez obiekt z warstwy poligonowej.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Algorytm wyodrębniania z rastra pikseli o wartości minimalnej i maksymalnej
Dodano nowy algorytm, który wyodrębnia wartości ekstremalne (minimalną i maksymalną) z danego kanału wejściowej warstwy rastrowej.

Wynikiem jest warstwa wektorowa zawierająca obiekty punktowe dla wybranych ekstremów, położone w środkach odpowiadających im pikseli.

Jeśli wiele pikseli rastra ma tę samą wartość minimalną lub maksymalną, w wyniku zostanie uwzględniony tylko jeden z tych pikseli.

Algorytm korzysta z iteratora rastra, aby zachować wydajność przy pracy z ogromnymi rastrami, i nie wymaga wczytywania całego rastra do pamięci

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowy algorytm generowania obrazów przekrojów wysokościowych
Utworzono nowy algorytm przetwarzania, który umożliwia użytkownikom generowanie obrazów przekrojów wysokościowych. Można go skutecznie wykorzystywać w modelach, co pozwoli użytkownikom wydajnie tworzyć przekroje wysokościowe dla wielu krzywych.

![](images/entries/e1ed046394798d715f1f08a00bc0233668b860b9)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Nowy algorytm dla siatek: powierzchnia na poligon
Dodano nowy algorytm przetwarzania dla zestawów danych siatkowych, który eksportuje powierzchnię siatki do wyniku typu MultiPolygon.

![](images/entries/9c057e645861d7ac5f6e83128845095e60c9cf35)

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Wykresy profili
### Funkcja: Własna tolerancja dla warstw wektorowych
Użytkownicy mogą zdefiniować własną tolerancję, dodając właściwość `custom tolerance` do właściwości wysokościowych warstwy. Po ustawieniu zastąpi ona globalny parametr tolerancji zdefiniowany w widżecie profilu wysokościowego.

![](images/entries/235450d3d9a4e73de42c567c3fc7120b31b5185f)

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## Źródła danych
### Funkcja: Wykonywanie zapytań SQL z menu kontekstowego warstwy
Użytkownicy mogą teraz wykonywać zapytania SQL na obsługiwanych warstwach bezpośrednio z drzewa warstw projektu.

![](images/entries/17dd1deefc986be713c4c6b007ed345dbde449d2)

Tę funkcję opracował [Jürgen Fischer](https://github.com/jef-n)
### Funkcja: Dostawca rastrów Postgres - zapisywanie stylu rastra w bazie danych
Ten PR umożliwia zapisywanie stylów rastrów w bazie danych PostGIS.

Tę funkcję sfinansowała firma Ocean Winds.

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Dostawca danych PostgreSQL/PostGIS — ukrywanie piramid rastrowych
Dodaje do połączenia PostGIS opcję ukrywania tabel piramid rastrowych w panelu Przeglądarka. Lista tabel piramid rastrowych jest pobierana z widoku raster_overviews w PostGIS.

![](images/entries/401532722-4fab3810-07d9-453e-beb0-9efe1e397bfd)

Tę funkcję sfinansowała firma Ocean Winds.

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Wtyczki
### Wielowierszowe komentarze do tabel w DB Manager
Umożliwia wpisywanie wielowierszowych komentarzy do tabel w DB Manager (zastępując dotychczasowy QLineEdit przez QTextEdit). Naprawia również drobny błąd, który powodował, że komentarz nie był prawidłowo aktualizowany przy drugim otwarciu okna „Właściwości tabeli”.

![](images/entries/395182951-bffa7117-bc19-41a6-952a-adc0ed6187ae)

![](images/entries/395182959-9b082901-56a7-4465-ba46-d1c6c10b896a)

Tę funkcję sfinansowała firma Ocean Winds.

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Programowalność
### Funkcja: Udostępnienie klasy QgsGeos w PyQGIS
Funkcje specyficzne dla GEOS, których nie udostępnia klasa bazowa QgsGeometryEngine, są teraz dostępne bezpośrednio za pośrednictwem nowej klasy QgsGeos.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Udostępnienie wartości Z i M za pośrednictwem QgsGeometry.as\_numpy()
W poprzednich wersjach QGIS metoda `QgsGeometry.as_numpy()` zwracała współrzędne zawierające tylko wartości XY.

W tym wydaniu zmodyfikowano `as_numpy` tak, aby współrzędne geometrii z wartościami z i/lub m były zwracane odpowiednio jako xyz, xym lub xyzm.

Tę funkcję opracował [Till Frankenbach](https://github.com/merydian)
### Funkcja: Interaktywna pomoc w konsoli Pythona
Po naciśnięciu F1 w konsoli Pythona QGIS automatycznie otworzy stronę API odpowiadającą:
- zaznaczonemu tekstowi, jeśli taki jest, OR
- słowu pod wskaźnikiem myszy (jeśli włączono tę opcję w ustawieniach, patrz poniżej) OR
- słowu w miejscu kursora tekstowego

Dokumentacja zostanie otwarta w nowej sekcji dokumentacji dodanej do panelu narzędzi debugowania i programowania, aby programiści mieli łatwy dostęp do dokumentacji API bieżących obiektów kodu bezpośrednio w aplikacji.

Dodano również nowe ustawienia QGIS, aby programiści mogli łatwiej dostosować to zachowanie do swojego sposobu pracy.

![](images/entries/e5590d57719aa11a7cdefd0014fa56ea830c535c.png)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Umożliwienie używania dodatkowych pól w danych uwierzytelniających połączenia z magazynem w chmurze (a być może ogólniej w danych uwierzytelniających GDAL) | [#60174](https://github.com/qgis/QGIS/issues/60174) | [GDAL PR 11699](https://github.com/OSGeo/gdal/pull/11699) | N/A |
| Dodanie metody geometryColumnName() dla dostawców WFS i OAPIF | [#60055](https://github.com/qgis/QGIS/issues/60055) | [PR #60191](https://github.com/qgis/QGIS/pull/60191) | N/A |
| OAPIF: wyrażenie CQL filtra warstwy nie jest używane w żądaniu | [#60092](https://github.com/qgis/QGIS/issues/60092) | To nie jest błąd |  |
| Dodanie obsługi eksportu/konwersji do plików .gpkg.zip | [#59959](https://github.com/qgis/QGIS/issues/59959) | [PR #60202](https://github.com/qgis/QGIS/pull/60202) | N/A |
| WMS-T z wartością czasu YYYY | [#60264](https://github.com/qgis/QGIS/issues/60264) | [PR #60290](https://github.com/qgis/QGIS/pull/60290) | [PR #60307](https://github.com/qgis/QGIS/pull/60307) |
| Narzędzie GDAL „Przytnij raster warstwą maski” nie działa, gdy podano warstwę GeoPackage ze znakami diakrytycznymi (akcentami) w nazwie | [#59573](https://github.com/qgis/QGIS/issues/59573) | Pobieżna analiza |  |
| XML webconnections jest nieprawidłowy z powodu brakującego przedrostka przestrzeni nazw | [#60242](https://github.com/qgis/QGIS/issues/60242) | [PR #60293](https://github.com/qgis/QGIS/pull/60293) | [PR #60353](https://github.com/qgis/QGIS/pull/60353) |
| „Nieobsługiwane źródło danych” podczas dodawania warstw rastrowych GDAL AWS S3 z ustawieniami danych uwierzytelniających | [#60288](https://github.com/qgis/QGIS/issues/60288) | [Zmiana w GDAL 4d2e65347ee0207328b14753ee2ea5628ced7d17](https://github.com/OSGeo/gdal/commit/4d2e65347ee0207328b14753ee2ea5628ced7d17) | N/A |
| Tworzenie warstwy Shapefile: umożliwienie tworzenia pól typu Bool | [#60324](https://github.com/qgis/QGIS/issues/60324) | [PR #60327](https://github.com/qgis/QGIS/pull/60327) | [PR #60332](https://github.com/qgis/QGIS/pull/60332) |
| [porządkowanie kodu] Ogranicz liczbę zapisanych na stałe w kodzie ciągów znaków określających typ warstwy, wykorzystując QgsMapLayerFactory::typeToString() | Brak | [PR #60360](https://github.com/qgis/QGIS/pull/60360) | N/A |
| Dodaj warstwę rastrową: nie uwzględniaj danych uwierzytelniających w nazwie warstwy | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60380](https://github.com/qgis/QGIS/pull/60380) | [PR #60387](https://github.com/qgis/QGIS/pull/60387) |
| QgsMapLayer::publicSource(): dodaj maskowanie/usuwanie danych uwierzytelniających GDAL | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60384](https://github.com/qgis/QGIS/pull/60384) | [PR #60400](https://github.com/qgis/QGIS/pull/60400) |
| QgsLayoutExporter: unikaj wypisywania komunikatu błędu GDAL "BŁĄD 6: Sterownik PNG nie obsługuje dostępu w trybie aktualizacji do istniejących zestawów danych." | [PR #60208](https://github.com/qgis/QGIS/pull/60208) | [GDAL PR 11708](https://github.com/OSGeo/gdal/pull/11708) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Średnik po niestandardowym zapytaniu SQL powoduje, że QGIS generuje nieprawidłową warstwę | [#56993](https://github.com/qgis/QGIS/issues/56993) | [PR #60209](https://github.com/qgis/QGIS/pull/60209) | [PR #60230](https://github.com/qgis/QGIS/pull/60230) |
| QGIS Server nie uwzględnia transformacji układu odniesienia | [#60216](https://github.com/qgis/QGIS/issues/60216) | [PR #60239](https://github.com/qgis/QGIS/pull/60239) | [PR #60302](https://github.com/qgis/QGIS/pull/60302) |
| [OGR] Naprawa edycji transakcyjnej dla GPKG/SQLite | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | Nie |
| QGIS Server: Domyślna tolerancja GetFeatureInfo może być zbyt mała dla obiektów liniowych i punktowych | [#59818](https://github.com/qgis/QGIS/issues/59818) | [PR #60243](https://github.com/qgis/QGIS/pull/60243) | [PR #60259](https://github.com/qgis/QGIS/pull/60259) |
| Brak operacji aktualizacji dla warstw WFS bez geometrii | [#60185](https://github.com/qgis/QGIS/issues/60185) | [PR #60266](https://github.com/qgis/QGIS/pull/60266) | [PR #60271](https://github.com/qgis/QGIS/pull/60271) |
| QGIS Server OGC: ignorowanie opcji „Użyj ustawień formularza atrybutów w odpowiedzi GetFeatureInfo” w danych wyjściowych GML | [#59355](https://github.com/qgis/QGIS/issues/59355) | [PR #60281](https://github.com/qgis/QGIS/pull/60281) | Nie |
| Pierwsze pole w tabeli atrybutów jest czyszczone przy zaznaczaniu, gdy ustawiono typ widżetu Data/czas | [#60223](https://github.com/qgis/QGIS/issues/60223) | Nie można odtworzyć | Nie |
| Menedżer źródeł danych przy uruchomieniu nawiązuje wszystkie połączenia PostgreSQL | [#60018](https://github.com/qgis/QGIS/issues/60018) | [PR #60319](https://github.com/qgis/QGIS/pull/60319) | [PR #60326](https://github.com/qgis/QGIS/pull/60326) |
| Warstwa wirtualna ze złączeniem JOIN na warstwach PostGIS już nie działa | [#60104](https://github.com/qgis/QGIS/issues/60104) | Nie można odtworzyć | Nie |
| Włączenie przyspieszenia OpenCL powoduje nieprzewidywalne zachowanie podczas operacji na rastrach | [#60077](https://github.com/qgis/QGIS/issues/60077) | [PR #60339](https://github.com/qgis/QGIS/pull/60339) | [PR #60347](https://github.com/qgis/QGIS/pull/60347) |
| QGIS Server OGC: nazwa wyświetlana nie jest podawana w odpowiedzi GetFeatureInfo w formacie json/gml | [#59353](https://github.com/qgis/QGIS/issues/59353) | [PR #60343](https://github.com/qgis/QGIS/pull/60343) | Nie |
| Źródłowa geometria typu Multipolygon jest odczytywana jako geometria typu Polygon w formacie Mapinfo TAB | [#60396](https://github.com/qgis/QGIS/issues/60396) | [PR #60410](https://github.com/qgis/QGIS/pull/60410) | Nie |
| Narzędzie sprawdzania geometrii akceptuje nieprawidłowy poligon | [#60464](https://github.com/qgis/QGIS/issues/60464) | Nie można odtworzyć | Nie |
| Etykiety z wartościami dziesiętnymi nie uwzględniają ustawień regionalnych, gdy liczba dziesiętna jest użyta w wyrażeniu tekstowym | [#60440](https://github.com/qgis/QGIS/issues/60440) | Nie mam pewności, czy to błąd, sprawa otwarta do dyskusji [PR #60479](https://github.com/qgis/QGIS/pull/60479) | Nie |
| Nowe połączenia z usługami OGC zawieszają się w profilach z połączeniami PostGIS | [#60335](https://github.com/qgis/QGIS/issues/60335) | [PR #60495](https://github.com/qgis/QGIS/pull/60495) | Do zrobienia |
| [Regresja] Żądania API OGC-Features nie wysyłają nagłówka Authorization w wersji v3.40.3 | [#60473](https://github.com/qgis/QGIS/issues/60473) | [PR #60511](https://github.com/qgis/QGIS/pull/60511) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Qt6: skrypt migracji wymusza użycie modułów Qt, których nie obejmuje qgis.PyQt | [#59351](https://github.com/qgis/QGIS/issues/59351) | [PR #60280](https://github.com/qgis/QGIS/pull/60280) | [PR #60298](https://github.com/qgis/QGIS/pull/60298) |
| Nie można utworzyć archiwum ZIP ani wyeksportować do PDF/obrazu | [#59911](https://github.com/qgis/QGIS/issues/59911) | To nie jest błąd | N/A |
| Metoda addTopologicalPoints w QgisVectorLayerEditUtils powoduje nakładanie się geometrii | [#58350](https://github.com/qgis/QGIS/issues/58350) | To nie jest błąd | N/A |
| QGIS nigdy nie powinien odpytywać połączeń PostGIS/WMS/WFS/itp. bez wyraźnego żądania | [#58303](https://github.com/qgis/QGIS/issues/58303) | Nie można odtworzyć | N/A |
| Maskowanie etykiet nie działa przy etykietowaniu opartym na regułach | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60325](https://github.com/qgis/QGIS/pull/60325) | [PR #60458](https://github.com/qgis/QGIS/pull/60458) |
| [Clang] Usuń część ostrzeżeń o użyciu niezalecanych elementów | Nie zgłoszono | [PR #60428](https://github.com/qgis/QGIS/pull/60428) | N/A |
| Maska etykiety w GeoPackage | [#59245](https://github.com/qgis/QGIS/issues/59245) | Nie można odtworzyć | N/A |
| Awaria wtyczki QMS w gałęzi głównej | [#60286](https://github.com/qgis/QGIS/issues/60286) | [PR #60363](https://github.com/qgis/QGIS/pull/60363) | N/A |
| Adnotacja SIP oznaczająca element jako niezalecany powoduje awarię QGIS | Niezgłoszony problem w SIP | [SIP PR #67](https://github.com/Python-SIP/sip/pull/67) | N/A |
| Maskowanie etykiet nie działa przy etykietowaniu opartym na regułach | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60490](https://github.com/qgis/QGIS/pull/60490) | [PR #60509](https://github.com/qgis/QGIS/pull/60509) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Sortowanie symbolizacji opartej na regułach ze wszystkimi polami w legendzie, gdy zaznaczono opcję tylko powiązanych map | [#60383](https://github.com/qgis/QGIS/issues/60383) | [PR #60536](https://github.com/qgis/QGIS/pull/60536) |  |
| Naprawa błędnych wyników sprawdzania nakładania się obiektów QgsRange i obiektów klas pochodnych (zakres int, zakres dat...) | nie zgłoszono | [PR #60139](https://github.com/qgis/QGIS/pull/60139) | [PR #60532](https://github.com/qgis/QGIS/pull/60532) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Naprawa wycieków pamięci w kodzie wczytywania definicji warstwy | nie zgłoszono | [PR #60650](https://github.com/qgis/QGIS/pull/60650) | oczekuje |
| Naprawa ignorowania nadpisań opartych na danych w formacie tekstu legendy | [#60628](https://github.com/qgis/QGIS/issues/60628) | [PR #60632](https://github.com/qgis/QGIS/pull/60632) | oczekuje |
| Poprawka stałej normalizacyjnej w jądrze czwartego stopnia | [#60616](https://github.com/qgis/QGIS/issues/60616) | [PR #60631](https://github.com/qgis/QGIS/pull/60631) | [PR #60633](https://github.com/qgis/QGIS/pull/60633) |
| Naprawa nieprawidłowej kompilacji "field IN (...) or field NOT IN (...)" | nie zgłoszono | [PR #60630](https://github.com/qgis/QGIS/pull/60630) | N/A |
| Liczne poprawki wycieków pamięci | nie zgłoszono | [PR #60629](https://github.com/qgis/QGIS/pull/60629) | [PR #60651](https://github.com/qgis/QGIS/pull/60651) |
| [stac] Dostosowanie kolejnych części API do używania unique_ptr | nie zgłoszono | [PR #60627](https://github.com/qgis/QGIS/pull/60627) | N/A |
| Naprawiono powolne działanie znacznika w postaci obrazu rastrowego | [#51273](https://github.com/qgis/QGIS/issues/51273) | [PR #60604](https://github.com/qgis/QGIS/pull/60604) | zbyt ryzykowne |
| Naprawiono zawieszanie się programu, gdy projekt z dużą liczbą warstw zawiera złączenia do tych samych warstw | [#55026](https://github.com/qgis/QGIS/issues/55026) | [PR #60577](https://github.com/qgis/QGIS/pull/60577) | oczekuje |
| Usunięto niektóre przyczyny spowolnienia aplikacji, gdy w panelu dziennika sieci/bazy danych widocznych jest wiele zapytań | nie zgłoszono | [PR #60576](https://github.com/qgis/QGIS/pull/60576) | [PR #60583](https://github.com/qgis/QGIS/pull/60583) |
| Poprawiono kolejność renderowania warstw symbolu dla podsymbolu wypełnionego znacznika/wypełnionej linii/strzałki | nie zgłoszono | [PR #60575](https://github.com/qgis/QGIS/pull/60575) | [PR #60613](https://github.com/qgis/QGIS/pull/60613) |
| Kształt znacznika w postaci romboidalnej gwiazdy nie jest zamknięty | nie zgłoszono | [PR #60574](https://github.com/qgis/QGIS/pull/60574) | [PR #60579](https://github.com/qgis/QGIS/pull/60579) |
| Usunięto artefakty podczas renderowania symbolu wypełnionej linii | [#59689](https://github.com/qgis/QGIS/issues/59689) | [PR #60554](https://github.com/qgis/QGIS/pull/60554) | [PR #60578](https://github.com/qgis/QGIS/pull/60578) |
| Naprawiono klasę opakowującą widżet wyszukiwania z polem wyboru dla pól typu logicznego | [#60152](https://github.com/qgis/QGIS/issues/60152) | [PR #60552](https://github.com/qgis/QGIS/pull/60552) | [PR #60558](https://github.com/qgis/QGIS/pull/60558) |
| [przetwarzanie] Użyj wartości z panelu edytora macierzy, jeśli jest otwarty | [#60442](https://github.com/qgis/QGIS/issues/60442) | [PR #60551](https://github.com/qgis/QGIS/pull/60551) | [PR #60556](https://github.com/qgis/QGIS/pull/60556) |
| [przetwarzanie] Naprawiono błąd powodujący wyjątek, gdy algorytm nie ma warstw wyjściowych | nie zgłoszono | [PR #60550](https://github.com/qgis/QGIS/pull/60550) | [PR #60560](https://github.com/qgis/QGIS/pull/60560) |
| Naprawa wyświetlania współrzędnych na pasku stanu, gdy projekt nie ma układu współrzędnych | [#56954](https://github.com/qgis/QGIS/issues/56954) | [PR #60549](https://github.com/qgis/QGIS/pull/60549) | [PR #60561](https://github.com/qgis/QGIS/pull/60561) |
| Poprawki dla warstw ze złożonym układem współrzędnych | [#55173](https://github.com/qgis/QGIS/issues/55173) | [PR #60548](https://github.com/qgis/QGIS/pull/60548) | [PR #60557](https://github.com/qgis/QGIS/pull/60557) |
| [oracle] Naprawa dodawania obiektów z atrybutami o wartości NULL | nie zgłoszono | [PR #60540](https://github.com/qgis/QGIS/pull/60540) | [PR #60566](https://github.com/qgis/QGIS/pull/60566) |
| [ams] Naprawiono awarię występującą, gdy identyfikatory warstw nie tworzą ciągłej sekwencji | [#60483](https://github.com/qgis/QGIS/issues/60483) | [PR #60520](https://github.com/qgis/QGIS/pull/60520) | [PR #60538](https://github.com/qgis/QGIS/pull/60538) |
| Naprawiono wklejanie niezapisanych zmian jako tymczasowych warstw roboczych | [#38913](https://github.com/qgis/QGIS/issues/38913) | [PR #60474](https://github.com/qgis/QGIS/pull/60474) | zbyt ryzykowne |
| Bardziej szczegółowe komunikaty o błędach parsowania wyrażeń, gdy nie znaleziono funkcji | nie zgłoszono | [PR #60472](https://github.com/qgis/QGIS/pull/60472) | [PR #60475](https://github.com/qgis/QGIS/pull/60475) |
| Naprawiono błąd, przez który efekty rysowania czasami powodowały renderowanie bez wygładzania krawędzi | nie zgłoszono | [PR #60453](https://github.com/qgis/QGIS/pull/60453) | [PR #60468](https://github.com/qgis/QGIS/pull/60468) |
| Kolejne poprawki obsługi zawartości SVG w postaci danych osadzonych | [#60427](https://github.com/qgis/QGIS/issues/60427) | [PR #60448](https://github.com/qgis/QGIS/pull/60448) | [PR #60452](https://github.com/qgis/QGIS/pull/60452) |
| Naprawiono potencjalne awarie występujące po usunięciu grupy docelowej wstawiania w drzewie warstw | nie zgłoszono | [Propozycja zmian #60446](https://github.com/qgis/QGIS/pull/60446) | [Propozycja zmian #60449](https://github.com/qgis/QGIS/pull/60449) |
| Przy przełączaniu prostokątnej adnotacji tekstowej w tryb stałego rozmiaru użyj bieżącego rozmiaru | [#59189](https://github.com/qgis/QGIS/issues/59189) | [Propozycja zmian #60424](https://github.com/qgis/QGIS/pull/60424) | [Propozycja zmian #60451](https://github.com/qgis/QGIS/pull/60451) |
| Napraw awarię modułu renderującego tekst podczas zawijania pojedynczego słowa w małym prostokącie | [#60256](https://github.com/qgis/QGIS/issues/60256) | [Propozycja zmian #60423](https://github.com/qgis/QGIS/pull/60423) | [Propozycja zmian #60450](https://github.com/qgis/QGIS/pull/60450) |
| [sensorthings] Udostępnij MultiDatastreams jako prawidłowe cele rozwijania | [#59531](https://github.com/qgis/QGIS/issues/59531) | [PR #60420](https://github.com/qgis/QGIS/pull/60420) | [PR #60426](https://github.com/qgis/QGIS/pull/60426) |
| [sensorthings] Napraw błąd uniemożliwiający działanie dostawcy z metodą konfiguracji oauth2 | [#60407](https://github.com/qgis/QGIS/issues/60407) | [PR #60419](https://github.com/qgis/QGIS/pull/60419) | [PR #60425](https://github.com/qgis/QGIS/pull/60425) |
| [sensorthings] zezwól na usuwanie rozwinięć tylko od końca tabeli | [#59532](https://github.com/qgis/QGIS/issues/59532) | [PR #60403](https://github.com/qgis/QGIS/pull/60403) | [PR #60405](https://github.com/qgis/QGIS/pull/60405) |
| [sensorthings] Usuń opcję uwierzytelniania podstawowego | [#59721](https://github.com/qgis/QGIS/issues/59721) | [PR #60376](https://github.com/qgis/QGIS/pull/60376) | [PR #60421](https://github.com/qgis/QGIS/pull/60421) |
| [sensorthings] Udostępnij geometrię dla encji Datastream | [#59525](https://github.com/qgis/QGIS/issues/59525) | [PR #60375](https://github.com/qgis/QGIS/pull/60375) | zbyt ryzykowne |
| [sensorthings] Ukryj pola pośredniczące dla pól interwałowych w kreatorze filtrów | [#59528](https://github.com/qgis/QGIS/issues/59528) | [PR #60374](https://github.com/qgis/QGIS/pull/60374) | [PR #60457](https://github.com/qgis/QGIS/pull/60457) |
| [sensorthings] Udostępnij wybór typów geometrii innych niż poligonowe dla encji MultiDatastream | [#59719](https://github.com/qgis/QGIS/issues/59719) | [PR #60373](https://github.com/qgis/QGIS/pull/60373) | zbyt ryzykowne |
| [sensorthings] Nie zezwalaj na rozwijanie z powrotem do bazowego typu encji | [#59722](https://github.com/qgis/QGIS/issues/59722) | [PR #60372](https://github.com/qgis/QGIS/pull/60372) | [PR #60398](https://github.com/qgis/QGIS/pull/60398) |
| Gdy warstwa zmienia się z nieprzestrzennej na przestrzenną, aktualizuj warstwy widoku mapy | [#59723](https://github.com/qgis/QGIS/issues/59723) | [PR #60371](https://github.com/qgis/QGIS/pull/60371) | zbyt ryzykowne |
| Zapewniono deterministyczność rozwiązań etykietowania | nie zgłoszono | [PR #60369](https://github.com/qgis/QGIS/pull/60369) | [PR #60388](https://github.com/qgis/QGIS/pull/60388) |
| Usunięto zbędne ustawianie zakresu warstwy dla wektorów | [#60112](https://github.com/qgis/QGIS/issues/60112) | [PR #60367](https://github.com/qgis/QGIS/pull/60367) | zbyt ryzykowne |
| Zastosowano przycisk wyboru czcionki w widżetach adnotacji zamiast pełnego widżetu formatowania tekstu | nie zgłoszono | [PR #60354](https://github.com/qgis/QGIS/pull/60354) | [PR #60368](https://github.com/qgis/QGIS/pull/60368) |
| Naprawiono wyświetlanie nieprawidłowego kodu HTML adnotacji podczas przełączania się między adnotacjami przez klikanie | nie zgłoszono | [PR #60333](https://github.com/qgis/QGIS/pull/60333) | [PR #60365](https://github.com/qgis/QGIS/pull/60365) |
| Przekazano transformację prostokąta ograniczającego bibliotece PROJ | [#59821](https://github.com/qgis/QGIS/issues/59821) | [PR #60331](https://github.com/qgis/QGIS/pull/60331) | [PR #60439](https://github.com/qgis/QGIS/pull/60439) |
| Naprawiono logikę aktualizacji postępu w zadaniu indeksowania PDAL | nie zgłoszono | [PR #60312](https://github.com/qgis/QGIS/pull/60312) | [PR #60315](https://github.com/qgis/QGIS/pull/60315) |
| Naprawiono obsługę wielu kolejnych tabulatorów podczas renderowania tekstu HTML | [#60098](https://github.com/qgis/QGIS/issues/60098) | [PR #60299](https://github.com/qgis/QGIS/pull/60299) | [PR #60422](https://github.com/qgis/QGIS/pull/60422) |
| Jawnie zablokowano wywołania initQgis i exitQgis z poziomu aplikacji | [#60025](https://github.com/qgis/QGIS/issues/60025) | [PR #60297](https://github.com/qgis/QGIS/pull/60297) | zbyt ryzykowne |
| Naprawiono błąd mogący spowodować (mało prawdopodobną) awarię w algorytmie otoczki wklęsłej | [#59778](https://github.com/qgis/QGIS/issues/59778) | [PR #60296](https://github.com/qgis/QGIS/pull/60296) |  |
| Przechwytywanie błędów transformacji w QgsWFSProvider::getCapabilities | [#60622](https://github.com/qgis/QGIS/issues/60622) | [PR #60653](https://github.com/qgis/QGIS/pull/60653) | oczekuje |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Poprawki błędów wprowadzone przez Alexandra Bruya (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Histogram strefowy zwraca bezużyteczne wyniki, jeśli wartości rastra wejściowego mają wiele miejsc po przecinku | [#30822](https://github.com/qgis/QGIS/issues/30822) | [PR#60212](https://github.com/qgis/QGIS/pull/60212) | [PR#60234](https://github.com/qgis/QGIS/pull/60234) |
| PyQGIS / Przetwarzanie: QgsProcessingParameterMapLayer nie uwzględnia QgsProcessing.TypeVector | [#56344](https://github.com/qgis/QGIS/issues/56344) | [PR#60213](https://github.com/qgis/QGIS/pull/60213) | [PR#60305](https://github.com/qgis/QGIS/pull/60305) |
| „Nazwa warstwy” jest w rzeczywistości tytułem warstwy | [#28857](https://github.com/qgis/QGIS/issues/28857) | [PR#60215](https://github.com/qgis/QGIS/pull/60215) | nie |
| Warstwy WMS dodawane za pomocą panelu przeglądarki ignorują ustawienia formatu obrazu i domyślnie używają PNG | [#57666](https://github.com/qgis/QGIS/issues/57666) | [PR#60221](https://github.com/qgis/QGIS/pull/60221) | [PR#60309](https://github.com/qgis/QGIS/pull/60309) |
| Wydaje się, że występuje problem z działaniem algorytmu łączenia chmur punktów w kreatorze modeli | [#57550](https://github.com/qgis/QGIS/issues/57550) | [PR#60236](https://github.com/qgis/QGIS/pull/60236) | [PR#60304](https://github.com/qgis/QGIS/pull/60304) |
| TypeError: nieobsługiwane typy operandów dla +: 'Modifier' i 'Key' | [#60063](https://github.com/qgis/QGIS/issues/60063) | [PR#60289](https://github.com/qgis/QGIS/pull/60289) | [PR#60294](https://github.com/qgis/QGIS/pull/60294) |
| Algorytmy „Interpolacja TIN” i „Interpolacja IDW” zawsze tworzą raster w formacie siatki ASCII (AAIGrid), niezależnie od rozszerzenia pliku wyjściowego | [#56653](https://github.com/qgis/QGIS/issues/56653) | [PR#60320](https://github.com/qgis/QGIS/pull/60320) | [PR#60351](https://github.com/qgis/QGIS/pull/60351) |
| Podczas edycji połączenia ze sceną zamiast jego zmiany tworzone jest nowe połączenie ze sceną | [#57570](https://github.com/qgis/QGIS/issues/57570) | [PR#60321](https://github.com/qgis/QGIS/pull/60321) | [PR#60329](https://github.com/qgis/QGIS/pull/60329) |
| Problemy z wykonywaniem zapytań SQL w SpatiaLite | [#53904](https://github.com/qgis/QGIS/issues/53904) | [PR#60337](https://github.com/qgis/QGIS/pull/60337) | [PR#60348](https://github.com/qgis/QGIS/pull/60348) |
| Zaznaczony element podrzędny złączenia nie jest uwzględniany przy edycji | [#29709](https://github.com/qgis/QGIS/issues/29709) | [PR#60338](https://github.com/qgis/QGIS/pull/60338) | [PR#60356](https://github.com/qgis/QGIS/pull/60356) |
| Narzędzie przetwarzania „Eksportuj informacje o warstwach” proponuje nieobsługiwaną warstwę adnotacji jako dane wejściowe | [#49010](https://github.com/qgis/QGIS/issues/49010) | [PR#60341](https://github.com/qgis/QGIS/pull/60341) | [PR#60460](https://github.com/qgis/QGIS/pull/60460) |
| Dodaj opcję zapisu BIGTIFF do narzędzia Georeferencja | [#47362](https://github.com/qgis/QGIS/issues/47362) | [PR#60344](https://github.com/qgis/QGIS/pull/60344) | nie |
| Ustawienia przepróbkowania rastra nie są stosowane podczas importowania stylu | [#56771](https://github.com/qgis/QGIS/issues/56771) | [PR#60358](https://github.com/qgis/QGIS/pull/60358) | [PR#60377](https://github.com/qgis/QGIS/pull/60377) |
| Powrót do prostokątnego stylu podziałki po przełączeniu na styl pusty nie resetuje pędzla wypełnienia | [#37413](https://github.com/qgis/QGIS/issues/37413) | [PR#60430](https://github.com/qgis/QGIS/pull/60430) | [PR#60471](https://github.com/qgis/QGIS/pull/60471) |
| Błąd podczas zapisu do pliku wektorowego: ścieżka do odpowiedniego pliku wektorowego nie jest wyświetlana | [#49567](https://github.com/qgis/QGIS/issues/49567) | [PR#60433](https://github.com/qgis/QGIS/pull/60433) | [PR#60444](https://github.com/qgis/QGIS/pull/60444) |
| Żądanie WFS GetFeature nie używa układu współrzędnych projektu, mimo że jest on oferowany przez usługę WFS | [#44325](https://github.com/qgis/QGIS/issues/44325) | [PR#60476](https://github.com/qgis/QGIS/pull/60476) | [PR#60505](https://github.com/qgis/QGIS/pull/60505) |
| Dodaj brakujący import i popraw nieprawidłowe wywołanie getThemeIcon() | nie zgłoszono | [PR#60480](https://github.com/qgis/QGIS/pull/60480) | [PR#60484](https://github.com/qgis/QGIS/pull/60484) |
| Zmienna „CRS” nie działa w narzędziach przetwarzania/kalkulatorze wyrażeń podczas definiowania nazwy wyjściowej w trybie wsadowym | [#58313](https://github.com/qgis/QGIS/issues/58313) | [PR#60485](https://github.com/qgis/QGIS/pull/60485) | nie |
| [WMS] Nie można użyć opcji „Ignoruj zgłaszane zasięgi warstw” | [#60496](https://github.com/qgis/QGIS/issues/60496) | [PR#60513](https://github.com/qgis/QGIS/pull/60513) | [PR#60529](https://github.com/qgis/QGIS/pull/60529) |
| Alias nie jest eksportowany przez algorytm „Eksportuj do arkusza kalkulacyjnego” przy użyciu widżetu „Relacja wartości” | [#59403](https://github.com/qgis/QGIS/issues/59403) | [PR#60542](https://github.com/qgis/QGIS/pull/60542) | [PR#60544](https://github.com/qgis/QGIS/pull/60544) |
| Rozmiar obrazu tworzonego przez „Utwórz raster o stałej wartości” różni się od rozmiaru obrazu z narzędzia „Rasteryzuj” | [#43547](https://github.com/qgis/QGIS/issues/43547) | [PR#60587](https://github.com/qgis/QGIS/pull/60587) | [PR#60608](https://github.com/qgis/QGIS/pull/60608) |
| [przeglądarka] „edytuj” wiele połączeń naraz? | [#31928](https://github.com/qgis/QGIS/issues/31928) | [PR#60639](https://github.com/qgis/QGIS/pull/60639) | [PR#60648](https://github.com/qgis/QGIS/pull/60648) |
| Usuń WSZYSTKIE odwołania do wtyczki | [#56808](https://github.com/qgis/QGIS/issues/56808) | To nie jest błąd |  |
| native:savefeatures — nie można określić warstwy wyjściowej | [#56517](https://github.com/qgis/QGIS/issues/56517) | Nie można odtworzyć |  |
| Kalkulator rastra narzędzi przetwarzania nie działa w graficznym Projektancie modeli przetwarzania | [#37831](https://github.com/qgis/QGIS/issues/37831) | Nie można odtworzyć problemu, naprawiono w natywnym algorytmie |  |
| [przetwarzanie] Kalkulator rastra w osadzonym modelu nie może odwoływać się do wejścia osadzonego modelu | [#42825](https://github.com/qgis/QGIS/issues/42825) | Nie można odtworzyć problemu, naprawiono w natywnym algorytmie |  |
| Kalkulator rastra w graficznym Projektancie modeli odwraca definicje warstw przy każdym otwarciu programu | [#33338](https://github.com/qgis/QGIS/issues/33338) | Nie można odtworzyć problemu, naprawiono w natywnym algorytmie |  |
| Projektant modeli i Kalkulator rastra nie wykonują obliczeń | [#32753](https://github.com/qgis/QGIS/issues/32753) | Nie można odtworzyć problemu, naprawiono w natywnym algorytmie |  |
| Cieniowanie nie jest tworzone po użyciu opcji Zapisz plik jako | [#57247](https://github.com/qgis/QGIS/issues/57247) | To nie jest błąd |  |
| Dostosowywanie: narzędzia zaznaczone za pomocą selektora widżetów pozostają zaznaczone nawet po anulowaniu okna dialogowego | [#23199](https://github.com/qgis/QGIS/issues/23199) | [PR#60643](https://github.com/qgis/QGIS/pull/60643) | [PR#60678](https://github.com/qgis/QGIS/pull/60678) |
| Wyłączenie domyślnych akcji dla tabel nieprzestrzennych | [#57916](https://github.com/qgis/QGIS/issues/57916) | [PR#60657](https://github.com/qgis/QGIS/pull/60657) | [PR#60670](https://github.com/qgis/QGIS/pull/60670) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Autorem tej funkcji jest [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Mathieu Pellerina (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Regresja w przetwarzaniu końcowym algorytmu powodująca, że do projektu dodawany jest tylko jeden wynik | Nie zgłoszono | [PR #60624](https://github.com/qgis/QGIS/pull/60624) | [PR #60626](https://github.com/qgis/QGIS/pull/60626) |
| Wartość `$id` w wyrażeniu może ulec przepełnieniu z powodu nieprawidłowego rzutowania na int | Nie zgłoszono | [PR #60521](https://github.com/qgis/QGIS/pull/60521) | - |
| Okno dialogowe wyboru symbolu nie przekazuje swojego kontekstu swojemu widżetowi | [#58985](https://github.com/qgis/QGIS/issues/58985) | [PR #60482](https://github.com/qgis/QGIS/pull/60482) | [PR #60667](https://github.com/qgis/QGIS/pull/60667) |
| Brak zmiennej `cluster_size` w oknie dialogowym konstruktora wyrażeń dla symbolu klastra | [#58985](https://github.com/qgis/QGIS/issues/58985) | [#58985](https://github.com/qgis/QGIS/issues/58985) | [Zmiana 068e27c](https://github.com/qgis/QGIS/commit/068e27c0d30babc6582e2db511cd848ec6f0095c) |
| Nieprawidłowo ustawione jednostki stałego rozmiaru adnotacji w interfejsie użytkownika | [#59188](https://github.com/qgis/QGIS/issues/59188) | [PR #60392](https://github.com/qgis/QGIS/pull/60392) | [PR #60397](https://github.com/qgis/QGIS/pull/60397) |
| MBtiles nie wczytuje poziomów powiększenia wyższych niż 14 | [#59309](https://github.com/qgis/QGIS/issues/59309) | [PR #60391](https://github.com/qgis/QGIS/pull/60391) | [PR #60395](https://github.com/qgis/QGIS/pull/60395) |
| Zadokowane okno georeferencji nie otwiera się ponownie po zamknięciu | [#60382](https://github.com/qgis/QGIS/issues/60382) | [PR #60390](https://github.com/qgis/QGIS/pull/60390) | [PR #60401](https://github.com/qgis/QGIS/pull/60401) |
| Nie można zmienić kolejności poddiagramów w oknie dialogowym diagramów ułożonych w stos | [#59505](https://github.com/qgis/QGIS/issues/59505) | [PR #60278](https://github.com/qgis/QGIS/pull/60278) | [PR #60519](https://github.com/qgis/QGIS/pull/60519) |
| Brak możliwości zapisu po wystąpieniu błędu podczas walidacji geometrii | [#59688](https://github.com/qgis/QGIS/issues/59688) | [PR #60263](https://github.com/qgis/QGIS/pull/60263) | [PR #60303](https://github.com/qgis/QGIS/pull/60303) |
| Ledwo widoczna ikona w edytorze Pythona w szarym motywie | [#59772](https://github.com/qgis/QGIS/issues/59772) | [PR #60261](https://github.com/qgis/QGIS/pull/60261) | [PR #60352](https://github.com/qgis/QGIS/pull/60352) |
| Okno Pomoc->O programie wyświetla nieaktualną listę aktywnych wtyczek Pythona po włączeniu/wyłączeniu lub zainstalowaniu/odinstalowaniu wtyczek | [#59779](https://github.com/qgis/QGIS/issues/59779) | [PR #60257](https://github.com/qgis/QGIS/pull/60257) | [PR #60270](https://github.com/qgis/QGIS/pull/60270) |
| Obsługa przekierowań żądań sieciowych w QGIS nie działa prawidłowo z Qt6 | [#60235](https://github.com/qgis/QGIS/issues/60235) | [PR #60238](https://github.com/qgis/QGIS/pull/60238) | [PR #60269](https://github.com/qgis/QGIS/pull/60269) |
| Utrata danych w nowych wierszach, jeśli kolumnę dodano po dodaniu wiersza w tabeli atrybutów | [#59783](https://github.com/qgis/QGIS/issues/59783) | [PR #60226](https://github.com/qgis/QGIS/pull/60226) | [PR #60310](https://github.com/qgis/QGIS/pull/60310) |
| Tekst adnotacji niesformatowanych w HTML jest usuwany przy każdej zmianie ustawienia | [#59804](https://github.com/qgis/QGIS/issues/59804) | [PR #60222](https://github.com/qgis/QGIS/pull/60222) | [PR #60334](https://github.com/qgis/QGIS/pull/60334) |
| `outputCrs` jest nieznanym argumentem nazwanym w QgsRasterCalculator | [#59890](https://github.com/qgis/QGIS/issues/59890) | [PR #60218](https://github.com/qgis/QGIS/pull/60218) | - |
| Nieprawidłowy układ współrzędnych po zapisie w QgsRasterCalculator | [#59898](https://github.com/qgis/QGIS/issues/59898) | [PR #60214](https://github.com/qgis/QGIS/pull/60214) | [PR #60253](https://github.com/qgis/QGIS/pull/60253) |
| Wyrażenie oparte na danych określające „odległość między tabulatorami” w etykietach wydaje się nie działać | [#60004](https://github.com/qgis/QGIS/issues/60004) | [PR #60211](https://github.com/qgis/QGIS/pull/60211) | Niepotrzebne |
| Awaria QGIS z powodu błędnego zasięgu / nieprawidłowego układu współrzędnych w algorytmach tworzenia XYZ | [#60069](https://github.com/qgis/QGIS/issues/60069) | [PR #60199](https://github.com/qgis/QGIS/pull/60199) | [PR #60220](https://github.com/qgis/QGIS/pull/60220) |
| Pole wyboru „Tylko zaznaczone obiekty” jest błędnie wyłączone / włączone, mimo że warstwa zawiera / nie zawiera zaznaczonych obiektów | [#60108](https://github.com/qgis/QGIS/issues/60108) | [PR #60197](https://github.com/qgis/QGIS/pull/60197) | [PR #60306](https://github.com/qgis/QGIS/pull/60306) |
| Projektant modeli - iteracja po obiektach nie działa | [#60131](https://github.com/qgis/QGIS/issues/60131) | [PR #60194](https://github.com/qgis/QGIS/pull/60194) | [PR #60300](https://github.com/qgis/QGIS/pull/60300) |
| Zmiany w formularzu nie są domyślnie stosowane | [#60181](https://github.com/qgis/QGIS/issues/60181) | [PR #60192](https://github.com/qgis/QGIS/pull/60192) | [PR #60591](https://github.com/qgis/QGIS/pull/60591) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa (LutraConsulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Chmura punktów - konwersja LAZ do COPC.LAZ: utrata informacji o układzie współrzędnych w pliku COPC.LAZ | [#59662](https://github.com/qgis/QGIS/issues/59662) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Utrata układu współrzędnych w pliku .copc.laz utworzonym z pliku .laz metodą przeciągnij i upuść | [#57983](https://github.com/qgis/QGIS/issues/57983) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Untwine nie działa, jeśli ścieżka zawiera szwedzkie znaki | [#57913](https://github.com/qgis/QGIS/issues/57913) | [hobuinc/untwine PR #191](https://github.com/hobuinc/untwine/pull/191) | - |
| Po wczytaniu siatki w bieżącej wersji gałęzi master panel stylizacji warstw nie nadaje się do użytku | [#60083](https://github.com/qgis/QGIS/issues/60083) | Już naprawiono | - |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Dodaj opcję CMAKE umożliwiającą całkowite wyłączenie Pythona | security@ | [PR #60463](https://github.com/qgis/QGIS/pull/60463) | - |
| Umożliw przyciąganie punktu w innym układzie współrzędnych | [#59792](https://github.com/qgis/QGIS/issues/59792) | [PR #60456](https://github.com/qgis/QGIS/pull/60456) | [PR #60478](https://github.com/qgis/QGIS/pull/60478) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów autorstwa Germána Carrilla (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Przenoszenie klas symbolizacji metodą „przeciągnij i upuść” działa nieprawidłowo <br> Nie można przenosić elementów legendy podczas klasyfikacji <br> Metoda „przeciągnij i upuść” w klasyfikacji chmury punktów jest myląca | [#50823](https://github.com/qgis/QGIS/issues/50823) <br> [#55267](https://github.com/qgis/QGIS/issues/55267) <br> [#60559](https://github.com/qgis/QGIS/issues/60559) | [PR #60546](https://github.com/qgis/QGIS/pull/60546) | [PR #60750](https://github.com/qgis/QGIS/pull/60750) |
| (Nadal) nie można zmienić kolejności poddiagramów w oknie dialogowym diagramów skumulowanych | [#60596](https://github.com/qgis/QGIS/issues/60596) | [PR #60600](https://github.com/qgis/QGIS/pull/60600) | [PR #61126](https://github.com/qgis/QGIS/pull/61126) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
