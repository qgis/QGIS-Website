---
HasBanner: false
draft: false
releaseDate: '2024-02-23'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.36
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.36{#changelog336 }
![](images/projects/fc93f461b927dd4960936f3391cf00321f9552cc.png)

Data wydania: 2024-02-23

Projekt QGIS nieustannie przesuwa granice możliwości technologii geoprzestrzennych o otwartym kodzie źródłowym, czego wyrazem jest wydanie QGIS 3.36. Dzięki nowym funkcjom i ulepszeniom projekt nadal umożliwia użytkownikom podejmowanie jeszcze lepszych decyzji przestrzennych, a także wprowadza nowego wbudowanego dostawcę danych dla źródeł danych OGC SensorThings API.

O nazwie tego wydania: rada gminy Windsor and Maidenhead była jednym z pierwszych brytyjskich samorządów, które przeszły na QGIS (w wersji 1.8!) już w latach 2010/11. To właśnie w Windsor and Maidenhead Simon Miles i Matt Travis założyli brytyjską grupę użytkowników QGIS. Odbyło się tam nawet pierwsze w historii spotkanie brytyjskiej grupy użytkowników. Windsor and Maidenhead wspierało też finansowo wiele wtyczek QGIS i było brązowym sponsorem.

Wśród ciekawych nowości w tym wydaniu znalazł się nowy „tryb filmowy” kontrolera czasowego, który ułatwia tworzenie animowanych map. To wydanie przynosi również nowe funkcje podpowiedzi mapy (w QGIS Desktop i QGIS Server) oraz ulepszenia rosnącego zestawu funkcji 3D, które pozwalają użytkownikom korzystać z zaawansowanych typów danych, takich jak siatki, chmury punktów i kafelki 3D.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi funkcjami, możesz obejrzeć [film z najważniejszymi nowościami w YouTube](https://www.youtube.com/watch?v=WS9W1fo9Aso).

[![](https://img.youtube.com/vi/WS9W1fo9Aso/0.jpg)](https://www.youtube.com/watch?v=WS9W1fo9Aso)

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na rzecz projektu większe lub mniejsze kwoty, znajdziesz na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projektu, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby uzyskać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.
## Zmiany naruszające kompatybilność
### Nowość: usunięcie dostawcy algorytmów przetwarzania OTB
**Ze względu na brak bieżącego utrzymania podjęliśmy trudną decyzję o usunięciu z QGIS dostawcy algorytmów przetwarzania Orfeo ToolBox (OTB). Użytkownicy korzystający z tej funkcjonalności będą musieli wprowadzić odpowiednie zmiany; dostosowania będą wymagać także wtyczki i skrypty, które jej potrzebują.**

Zachęcamy chętnych członków społeczności QGIS do stworzenia niezależnej wtyczki utrzymywanej przez społeczność, która przywróci obsługę OTB.
## Czas
### Nowość: „tryb filmowy” kontrolera czasowego
Dodaliśmy do kontrolera czasowego zupełnie nowy tryb „Film”. Tryb ten zaprojektowano z myślą o ułatwieniu tworzenia animowanych filmów z map. W przeciwieństwie do pozostałych trybów kontrolera czasowego, w trybie filmowym dane nie są filtrowane według czasu.

W trybie filmowym możesz ustawić całkowitą liczbę klatek filmu, a animacja będzie odtwarzana klatka po klatce przez zadaną liczbę klatek, w każdym kroku zwiększając numer bieżącej klatki w ustawieniach mapy (oraz wartość zmiennej wyrażenia @frame\_number). Możesz następnie użyć animowanych symboli lub zmieniać symbolizację za pomocą zmiennej wyrażenia @frame\_number, aby tworzyć dynamiczne, animowane mapy.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Interfejs użytkownika
### Nowość: niestandardowe właściwości warstwy we właściwościach warstwy mapy
Dodaliśmy wyświetlanie niestandardowych właściwości warstw mapy na zakładce informacji we właściwościach warstwy, ułatwiając użytkownikom przeglądanie wszelkich dodatkowych metadanych i właściwości przypisanych do ich warstw mapy.

![](images/entries/393384efc22e1add7f41288a80b6e4bbd681b68d.webp)

Tę funkcję opracował [Jorge Alexandre Delesderrier da Silva](https://github.com/jadsilva)
### Funkcja: Łatwiejsze zapisywanie projektów i obrazów
W wersji 3.36 sprawiliśmy, że QGIS nieco inteligentniej obsługuje zapisywanie projektów i obrazów. Typ projektu (.qgz, .qgs) lub format obrazu (.png, .jpg, .tif itd.) jest teraz (domyślnie) określany na podstawie rozszerzenia pliku wpisanego w oknie dialogowym zapisu. Przyspiesza to zmianę jednego formatu na inny, ponieważ nie musisz już wcześniej ręcznie wybierać konkretnego formatu w polu kombi!

![](images/entries/6585d31ab7870351c8b58c9bec57e36df50f3018.webp)

Tę funkcję opracował [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
## Styl
### Funkcja: Ustawianie wysokości obrazu w warstwach symbolu z wypełnieniem rastrowym
Wprowadziliśmy nowe ustawienie dla typu symbolu „Wypełnienie rastrowe”, które pozwala niezależnie ustawiać szerokość i wysokość wzoru wypełnienia. (Wcześniej te ustawienia były ze sobą powiązane). Możesz teraz tworzyć wypełnienia rastrowe rozciągnięte w poziomie lub w pionie, co daje większą swobodę przy tworzeniu własnych symboli.

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Nowy typ warstwy symbolu „Linia z wypełnieniem”
Dodaliśmy zupełnie nowy typ symbolu liniowego — „Linia z wypełnieniem”. Podobnie jak istniejący już typ symbolu „Znacznik z wypełnieniem” w przypadku symboli znaczników, ta opcja pozwala renderować linie przy użyciu **dowolnego** symbolu wypełnienia QGIS. Oznacza to, że możesz teraz renderować linie wypełnione gradientami, szrafowaniem liniowym, wypełnieniami rastrowymi i nie tylko!

![](images/entries/5117e44fbe7ec55216b8fd1242c2721a78032dc0.gif)

Tę funkcję sfinansowała firma [North Road, dzięki SLYR](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Siatka
### Funkcja: Etykietowanie siatki
W wersji 3.36 dodaliśmy obsługę etykietowania warstw siatkowych. Etykiety można przypisywać do wierzchołków lub ścian siatki i korzystać ze wszystkich zaawansowanych ustawień formatowania i wyglądu dostępnych dla etykiet wektorowych. Ustawienia etykietowania są dostępne w oknie dialogowym właściwości warstwy oraz w panelu stylizacji warstwy. Etykiety siatki można też wygodnie włączać i wyłączać za pomocą menu kontekstowego w panelu warstw.

![](images/entries/42674b6a42180aa567bf76ec53db917e191f4595.webp)

Tę funkcję sfinansowało GÖTEBORGS STAD

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Funkcje 3D
### Funkcja: Sterowanie kolorem oparte na danych przy renderowaniu prostych linii 3D
Można teraz ustawić dynamiczny kolor oparty na danych dla linii 3D renderowanych przy użyciu opcji „Renderuj jako proste linie 3D”. Jest to niezwykle przydatne przy wizualizacji obiektów liniowych w 3D, np. przy wyświetlaniu podziemnych rurociągów w różnych kolorach w zależności od ich klasyfikacji.

![](images/entries/609eca4c0ebaa0b4dbf12d0dc4f4fae3fab5dc29.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ulepszony materiał „Phong” i oświetlenie
Shader Phonga jest używany jako domyślny materiał do wyświetlania obiektów wektorowych w widokach 3D QGIS. W wersji 3.36 ulepszyliśmy ten shader, aby lepiej obsługiwał parametry oświetlenia otoczenia i połyskliwości. Zadbaliśmy również o to, aby stosowane było dokładnie takie samo cieniowanie niezależnie od typu geometrii (punkty, linie lub poligony) oraz od tego, czy używane są kolory symboli oparte na danych. Dzięki temu użytkownicy otrzymują materiał do swoich widoków 3D, który zachowuje się znacznie bardziej przewidywalnie i jest łatwiejszy w konfiguracji.

Aby ułatwić konfigurowanie lepiej wyglądających materiałów, dodaliśmy również nowe elementy sterujące do zmiany siły składowych oświetlenia: otoczenia, rozproszonej i zwierciadlanej.

![](images/entries/267232fa32fc1510a5c27c0364451699c1f415a1.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: „Oparty na fizyce” materiał z parametrami metaliczności i chropowatości
Aby mapy 3D były jeszcze piękniejsze, dodaliśmy nowy rodzaj materiału wykorzystujący „renderowanie oparte na fizyce” (PBR). Materiał ten pozwala określić podstawowy kolor powierzchni oraz to, jak bardzo „metaliczna” i „chropowata” ma się ona wydawać. Łatwo go skonfigurować i uzyskać świetne rezultaty. Przewiduje się, że w jednym z przyszłych wydań QGIS stanie się on materiałem domyślnym.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Określanie zasięgu sceny 3D na mapach 2D
Dodaliśmy do paska narzędzi mapy 3D przycisk szybkiego dostępu, który pozwala użytkownikom szybko narysować granicę zasięgu sceny na mapie 2D.

![](images/entries/41d95a9ad7be81ca3c8dd95a47674b356d625f1b.gif)

Tę funkcję sfinansowała instytucja Natural Resources Canada

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Chmury punktów
### Funkcja: Nadpisywanie rozmiaru punktów w klasyfikacji chmury punktów
W QGIS 3.36 można teraz nadpisać domyślny rozmiar punktów dla poszczególnych kategorii zarówno w widokach 2D, jak i 3D.

Do widżetu kategorii dodano nową kolumnę „Rozmiar”, która pozostaje pusta, gdy kategoria dziedziczy domyślny rozmiar punktów, ale pozwala ręcznie określić rozmiar przez wpisanie liczby. Ustawienie wartości Rozmiar na 0 dla danej kategorii przywróci w niej domyślny rozmiar punktów warstwy.

Można też użyć menu kontekstowego otwieranego prawym przyciskiem myszy, aby ustawić rozmiar punktów dla wielu zaznaczonych kategorii jednocześnie.

![](images/entries/1be03fcdc04fd2f382222b9de4c41a8528090b0d.webp)

Tę funkcję sfinansowała instytucja Natural Resources Canada

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Renderowanie chmur punktów jako powierzchni na mapach 2D
Dodaliśmy nową opcję stylizacji chmur punktów w 2D: „Renderuj jako powierzchnię (triangulacja)”.

Po włączeniu tej opcji QGIS wykona w locie triangulację Delaunaya punktów w bieżącym widoku mapy i wyrenderuje warstwę jako wypełnione trójkąty zamiast pojedynczych punktów. Kolor każdego punktu jest zachowywany i interpolowany wewnątrz każdego trójkąta.

Nowa opcja obsługuje również globalne cieniowanie mapy: po jej włączeniu wysokości punktów są zachowywane, a zrasteryzowana reprezentacja trójkątów z interpolowanymi wysokościami może zostać przekazana do mapy wysokości.

Gdy opcja „Renderuj jako powierzchnię” jest włączona, kolejność rysowania jest ignorowana, a wszystkie punkty wejściowe biorą udział w triangulacji.

Dodaliśmy również opcję filtrowania dużych trójkątów (na podstawie maksymalnej długości krawędzi trójkąta), co pozwala uwidocznić luki w danych, ale renderowanie 2D umożliwia filtrowanie jedynie na podstawie długości trójkątów w poziomie.

Koniecznie zajrzyj do [propozycji zmian](https://github.com/qgis/QGIS/pull/55332) dotyczącej tej funkcji w serwisie GitHub, aby zobaczyć prezentację nowej funkcjonalności w różnych trybach i kontekstach.

![](images/entries/cc7d5061c43b895106162fc314cbd6712ee8256c.webp)

Tę funkcję sfinansowała instytucja National Resources Canada

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Szybsze renderowanie chmur punktów dzięki buforowaniu zdekodowanych bloków danych
Chcesz jeszcze szybszego renderowania chmur punktów? QGIS renderuje teraz chmury punktów szybciej dzięki pamięci podręcznej, w której przechowuje już zdekodowane węzły.

Ta optymalizacja pozwala uniknąć wielokrotnej dekompresji tych samych węzłów podczas przesuwania lub zmiany powiększenia, zwłaszcza przy korzystaniu ze skompresowanych źródeł danych, takich jak pliki w formacie LAZ.

(Pamięć podręczna ma stały rozmiar 200MB i jest współdzielona przez wszystkie warstwy chmur punktów oraz obszary wyświetlania (2D, 3D i wykresy profili).)

Tę funkcję sfinansowała instytucja Natural Resources Canada

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Zachowywanie metadanych podczas konwersji do COPC
Narzędzie Untwine (odpowiedzialne za konwersję chmur punktów do formatu COPC w QGIS) zostało zaktualizowane do wersji 1.3. Obejmuje ona różne poprawki i drobne ulepszenia. Jednym z ulepszeń jest zachowywanie podczas konwersji do COPC następujących metadanych z plików LAS/LAZ:
- Kodowanie globalne
- Czas utworzenia (rok+dzień)
- Przesunięcie XYZ

Tę funkcję sfinansowała instytucja Natural Resources Canada

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Lepsza obsługa flag klasyfikacji
Pliki LAS/LAZ mogą zawierać cztery flagi dla każdego punktu (syntetyczny, punkt kluczowy, wykluczony, nakładanie się). W starszych wydaniach QGIS wszystkie były udostępniane w `ClassificationFlags` jako jedna łączna wartość. Było to niepraktyczne, gdy użytkownik potrzebował jednej z tych flag do filtrowania lub wizualizacji.

W wersji 3.36 wprowadziliśmy zmiany, dzięki którym flagi te są dostępne jako osobne atrybuty zarówno do wizualizacji (np. przy użyciu modułu renderującego Klasyfikacja), jak i do filtrowania w wyrażeniach. W związku z tym usunęliśmy dotychczasowy atrybut `ClassificationFlags`.

Tę funkcję sfinansowała instytucja National Resources Canada

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Wyrażenia
### Nowość: Aliasy minimum/maximum dla min/max w agregacjach
Dodaliśmy nowe aliasy argumentów funkcji agregujących w wyrażeniach, dzięki czemu w tych funkcjach można używać „minimum” i „maximum” zamiast „min” i „max”.

![](images/entries/7f06f7f34b8a3fb756e8a982bb734d0439eadbdd.webp)

Tę funkcję opracował [Harrissou Sant-anna](https://github.com/DelazJ)
### Nowość: Zmienna @counter dla array\_foreach
Dodaliśmy nową zmienną „@counter” do funkcji `array_foreach` w wyrażeniach. Pozwala ona między innymi łączyć wartości z wielu pól tablicowych.

Przykład:

`array_foreach( "field_1", @element || ' ' || "field_2"[@counter] )`

Tę funkcję opracował [Björn Hinkeldey](https://github.com/pathmapper)
### Nowość: Usprawnione wstawianie wyrażeń
Aby QGIS 3.36 był jeszcze bardziej przyjazny dla użytkownika, zmodyfikowaliśmy działanie opcji „Wstaw/edytuj wyrażenie”. Teraz:
- Jeśli zaznaczony tekst znajduje się wewnątrz wyrażenia (tj. między „\[%” a „%\]”), edytor wyrażeń zaznaczy całe wyrażenie
- Jeśli żaden tekst nie jest zaznaczony, a kursor znajduje się wewnątrz wyrażenia, zaznaczone zostanie całe wyrażenie
- W przeciwnym razie edytor wyrażeń otworzy się z dotychczasowym zaznaczeniem.

Dodaliśmy też nowy przycisk „Wstaw/edytuj wyrażenie” na zakładce podpowiedzi mapy we właściwościach warstwy wektorowej.

Ten nowy sposób edycji wyrażeń dotyczy również etykiet w układzie wydruku, ozdobników tytułu i praw autorskich oraz elementów adnotacji.

![](images/entries/47a92c468b14da4ef7fc15ad131e52bb3ee4e477.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Zarządzanie danymi
### Funkcja: Odwracanie zaznaczenia w oknie organizacji kolumn
Dodaliśmy przycisk „Odwróć zaznaczenie” do okna dialogowego organizacji kolumn, aby ułatwić zarządzanie zestawami danych z dużą liczbą pól.

Nowy przycisk „Odwróć zaznaczenie” (podobnie jak przyciski „Odznacz” i „Zaznacz wszystko”) pojawi się tylko wtedy, gdy warstwa ma więcej niż 5 pól.

![](images/entries/d42005a9561cdc035cfa20f034b7a33fc9829522.gif)

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)
## Processing
### Funkcja: Flaga --skip-loading-plugins dla qgis\_process
Narzędzie wiersza poleceń `qgis_process` zyskało nowy argument `--skip-loading-plugins`. Jego podanie może skrócić czas wykonywania poleceń takich jak `qgis_process plugins`, które może teraz wyświetlić listę zainstalowanych wtyczek \*\*bez\*\* ich wczytywania.

Tę funkcję sfinansował [Instytut Badań nad Przyrodą i Lasami (INBO)](http://www.inbo.be/en)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Otwieranie ścieżek wyjściowych kliknięciem w dziennikach przetwarzania
Bardzo przydatnym ułatwieniem, które dodaliśmy w wersji 3.36, jest możliwość klikania wszystkich ścieżek wynikowych (np. do plików, katalogów lub wyników HTML) w dzienniku przetwarzania, co pozwala bezpośrednio otworzyć katalog zawierający wygenerowany plik i od razu go zaznaczyć!

![](images/entries/52699edf93f7fb8710fe715ccc5482ac2f299c9c.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytmy do pracy z pokryciami wektorowymi
QGIS 3.36 wprowadza szereg nowych narzędzi do pracy z warstwami pokryć wektorowych. „Pokrycia wektorowe” to warstwy poligonowe, których obiekty powinny ze sobą sąsiadować, bez nakładania się ani luk, na przykład warstwy granic administracyjnych. Te nowe algorytmy przetwarzania udostępniają narzędzia do pracy z pokryciami, w tym:
- **Sprawdź poprawność pokrycia**: Ten algorytm analizuje pokrycie, aby znaleźć miejsca, w których nie jest spełnione założenie dokładnego dopasowania krawędzi.
- **Uprość pokrycie**: Ten algorytm stosuje uproszczenie Visvalingama–Whyatta do krawędzi pokrycia, zachowując jego poprawność (tj. po uproszczeniu żadne krawędzie nie będą się przecinać ani stykać)
- **Agreguj pokrycie**: Ten algorytm oferuje metodę łączenia poligonów z warstwy pokrycia, która jest znacznie bardziej zoptymalizowana niż standardowe narzędzia agregacji.

Te nowe narzędzia korzystają z funkcjonalności biblioteki GEOS do obsługi geometrii. Dziękujemy opiekunom biblioteki GEOS za umożliwienie realizacji tych prac!

![](images/entries/c9fa268bf003676d082860bdc8f8bfe53bee66d8.webp)

<div class="col-lg-8 col-md-offset-1">

</div>

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ulepszony algorytm eksportu warstw do DXF
Dodaliśmy szereg nowych parametrów do algorytmu „Eksportuj warstwy do DXF”, aby dorównywał funkcjonalnością swojemu odpowiednikowi spoza modułu Przetwarzanie:
- Parametr zasięgu do filtrowania obiektów przeznaczonych do eksportu
- Parametr motywu mapy do zastępowania symbolizacji warstw podczas eksportu

Poprawiliśmy też kilka niedociągnięć algorytmu, w tym pomijanie warstw, z których nie wyeksportowano żadnych obiektów.

![](images/entries/c151ba5e35152faf79d23401181bf21da3f46bca.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS (QGIS-CH)](https://www.qgis.ch/)

Tę funkcję opracował [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
### Funkcja: Szybsze uruchamianie dostawcy GRASS
Przebudowaliśmy zaplecze dostawcy GRASS w module Przetwarzanie, co pomaga skrócić czas uruchamiania tej wtyczki (zwłaszcza w instalacjach w systemie Windows!). Skorzystają na tym szczególnie użytkownicy narzędzia `qgis_process`, którzy zauważą wyraźne skrócenie czasu jego działania.

Tę funkcję sfinansował [Instytut Badań nad Przyrodą i Lasami (INBO)](http://www.inbo.be/en)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Szybsze uruchamianie qgis\_process
W wersji 3.36 znacznie przyspieszyliśmy uruchamianie polecenia `qgis_process`. Osiągnęliśmy to dzięki różnym optymalizacjom wewnątrz QGIS, takim jak ładowanie mechanizmów uwierzytelniania i biblioteki stylów na żądanie, tak aby były inicjalizowane tylko wtedy, gdy są potrzebne, oraz przebudowie logiki migracji ustawień użytkownika między różnymi wersjami QGIS, aby uniknąć niepotrzebnych operacji.

Łącznie te usprawnienia skróciły czas uruchamiania `qgis_process` z wielu sekund do mniej niż jednej sekundy!

Tę funkcję sfinansował [Instytut Badań nad Przyrodą i Lasami (INBO)](http://www.inbo.be/en)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Opcje projektu i programu
### Funkcja: Opcja „localhost” dla przekierowań OAuth2
Niektórzy dostawcy OAuth2, tacy jak Microsoft Sharepoint, ze względów bezpieczeństwa wymagają określonych hostów przekierowania. Mogą nie akceptować standardowego przekierowania na "http://127.0.0.1", zezwalając zamiast tego tylko na "https://127.0.0.1" lub "http://localhost".

Aby zapewnić zgodność z tymi dostawcami bez skomplikowanej konfiguracji HTTPS, dodaliśmy nową opcję używania "localhost" jako hosta przekierowania przy uwierzytelnianiu OAuth2.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Wybór szybkości transmisji dla czujników podłączonych do portu szeregowego
W wersji 3.36 możesz teraz dostosować szybkość połączenia (w bodach) dla czujników podłączonych do portu szeregowego. Wcześniej parametr ten był ustawiony na stałe w kodzie na 9600 bodów, co ograniczało zgodność z różnymi typami czujników, takimi jak czujniki NMEA wymagające 4800 bodów. Teraz możesz podłączyć więcej rodzajów czujników, dostosowując szybkość transmisji do ich konkretnych wymagań.

![](images/entries/5c594b33da01255f2c3b2b126ee2221ff484fc6f.webp)

Tę funkcję opracował [Jorge Tornero](https://github.com/jtornero)
## Przeglądarka
### Funkcja: Otwieranie warstw z przeglądarki za pomocą Menedżera źródeł danych
Wprowadziliśmy nową opcję "Otwórz za pomocą Menedżera źródeł danych..." w menu kontekstowym przeglądarki QGIS. Opcja ta jest dostępna dla warstw korzystających z dostawcy OGR (w tym źródeł GPKG), dostawcy GDAL (warstw rastrowych) oraz warstw SpatiaLite. Po jej wybraniu otworzy się okno dialogowe na zakładce źródła danych we właściwościach warstwy, z odpowiednimi polami wstępnie wypełnionymi wartościami umożliwiającymi otwarcie warstwy bezpośrednio w QGIS. Pozwala to dokładniej dostosować ustawienia otwierania plików bezpośrednio z przeglądarki.

Wraz z tą funkcją wprowadzono metodę `ConfigureFromUri`, opracowaną dla API Pythona i C++. Metoda ta umożliwi widżetom wyboru źródła otwieranie i konfigurowanie Menedżera źródeł danych bezpośrednio na podstawie URI źródła danych, co pozwoli tworzyć bardziej zaawansowane ustawienia wczytywania danych, na przykład we wtyczkach i podczas korzystania z narzędzia Zmień źródło danych.

![](images/entries/b4ae363066776c62fe90d2dd926089f7a764d37f.gif)

Tę funkcję sfinansowała NOAA

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Źródła danych
### Funkcja: Dostawca danych SensorThings
W wersji 3.36 wprowadziliśmy zupełnie nowego, wbudowanego dostawcę danych dla źródeł danych OGC SensorThings API.

[SensorThings API](https://docs.ogc.org/is/15-078r6/15-078r6.html) to specyfikacja OGC dla czujników internetu rzeczy, która uzupełnia istniejące protokoły komunikacyjne w ekosystemie IoT.

Funkcjonalność tę opracowano zgodnie z [QEP 257](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/257). Wprowadza ona nowe panele w Przeglądarce QGIS, Menedżerze źródeł danych i zakładce Źródło we właściwościach warstwy, umożliwiając użytkownikom konfigurowanie połączeń ze źródłami danych SensorThings.

Zadbaliśmy o to, by źródła danych SensorThings były wczytywane w możliwie najbardziej zoptymalizowany sposób, zapewniając sprawne i przyjazne użytkownikowi wczytywanie danych SensorThings do projektów QGIS. To jednak dopiero początek — w QGIS 3.38 planujemy kolejne funkcje i ulepszenia dostępu do źródeł SensorThings!

![](images/entries/3802b455a5bdad53b1c7b8e9a7877b3c5988106f.webp)

Tę funkcję sfinansowali [BRGM](https://www.brgm.fr/en), francuski program PEPR OneWater - Eau Bien Commun ([https://www.onewater.fr/en](https://www.onewater.fr/en), ANR-22-PEXO-0009, w ramach programu na rzecz przyszłości France 2030) oraz [partnerstwo Water4All](https://www.water4all-partnership.eu/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa dokumentów WFS ze złożonymi schematami obiektów
Ulepszyliśmy dostawcę WFS, dodając obsługę złożonych schematów obiektów. Implementacja udostępnia właściwości złożonych typów WFS w postaci danych JSON, uzyskanych przez konwersję ich oryginalnych reprezentacji XML.

Więcej szczegółów znajdziesz w [propozycji ulepszenia QGIS](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/277).

![](images/entries/587b31f23c77cdbd1589932f716759d3c2d3c015.webp)

Tę funkcję sfinansowała [niemiecka grupa użytkowników QGIS](https://qgis.de/)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
## QGIS Server
### Funkcja: WMS GetMap w formacie PDF
QGIS Server będzie teraz obsługiwać odpowiedzi w formacie PDF na żądania GetMap.

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: zakładka właściwości QGIS Server dla warstw kafelków wektorowych
Okno dialogowe właściwości warstw kafelków wektorowych będzie teraz zawierać sekcję do edycji ustawień warstwy dla QGIS Server, umożliwiającą konfigurowanie ustawień poszczególnych warstw, takich jak nazwa skrócona, streszczenie i inne metadane.

![](images/entries/4dd2ce2af31695f8e917b037c7dfcaaa798dd575.webp)

Tę funkcję opracował [Sandro Mani](https://github.com/manisandro)
### Funkcja: reguła w formacie JSON dla GetLegendGraphics
Dodaliśmy nowy parametr `SHOWRULEDETAILS` dla usług WMS, który będzie dodawać element **rule** do wpisu legendy. Reguła opisuje wyrażenie filtrujące stosowane do danej warstwy podczas wykonywania żądania `GetLegendGraphic` z wybraną opcją formatu JSON.

Na przykład żądanie:

`text GET /?SERVICE=WMS&VERSION=1.30&REQUEST=GetLegendGraphic&LAYERS=layer1&FORMAT=application/json&SHOWRULEDETAILS=1`

Zwróci odpowiedź w formacie JSON, która w odpowiednich przypadkach zawiera pole `rule`:

`json `

Ta funkcja została sfinansowana przez Kristianstadt

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dodano podpowiedzi mapy do odpowiedzi GetFeatureInfo dla warstw rastrowych
Dodano obsługę podpowiedzi mapy w odpowiedziach GetFeatureInfo dla warstw rastrowych przy wysyłaniu żądań z parametrem `WITH_MAPTIP=TRUE`. Odpowiada to dotychczasowemu zachowaniu dla warstw wektorowych.

W tym kontekście zmienna `layer_cursor_point` przechowuje położenie wskazane w żądaniu GetFeatureInfo, dzięki czemu podpowiedzi mapy działające w QGIS Desktop działają również w odpowiedziach GetFeatureInfo z QGIS Server.

Tę funkcję opracował [Björn Hinkeldey](https://github.com/pathmapper)
### Funkcja: Parametr WMS pozwalający żądać wyłącznie podpowiedzi mapy w odpowiedziach z informacjami o obiektach w formacie HTML
Dodaliśmy nową wartość `HTML_FI_ONLY_MAPTIP` dla istniejącego parametru WMS specyficznego dla dostawcy — `WITH_MAPTIP`.

Po ustawieniu tej wartości odpowiedź z informacjami o obiektach w formacie HTML zawiera tylko podpowiedź mapy, co daje pełną kontrolę nad odpowiedzią HTML, np. za pomocą wbudowanego edytora podpowiedzi mapy, który oferuje wygodny podgląd.

Tę funkcję opracował [Björn Hinkeldey](https://github.com/pathmapper)
### Funkcja: Opcja pomijania atrybutu "name" dla grup w WMS GetCapabilities
Dodaliśmy nowe ustawienie na poziomie projektu: **Pomiń atrybut nazwy dla grup**. Domyślnie jest ono wyłączone, ale jego włączenie pozwala wykluczyć nazwy grup z odpowiedzi GetCapabilities na żądanie WMS. Zapobiega to powielaniu nazw, gdy warstwa i grupa mają tę samą nazwę, a jednocześnie zachowuje element grupy i zwiększa zgodność opisu możliwości QGIS Server ze specyfikacją OGC WMS.

Na przykład:

`text <Layer queryable="1"> <Name>layer_name</Name> <--- this will be skipped when option is enabled <Title>Human readable name</Title>`

Tę funkcję opracował [Tomas Straupis](https://github.com/tomass)
## Wtyczki
### Funkcja: Używanie aktywnej warstwy podczas importowania danych wektorowych za pomocą DB Manager
Podczas importowania danych wektorowych we wtyczce podstawowej DB Manager pole kombi „Wejście”, zawierające wszystkie dane wektorowe z drzewa warstw, jest teraz automatycznie ustawiane na aktywną warstwę, gdy tylko jest to możliwe. Ta drobna zmiana znacznie ułatwia obsługę, zwłaszcza podczas pracy z dużymi i złożonymi projektami!

![](images/entries/1c69e30e80b5ef71d5dec8a3c6b4854f191f22cc.webp)

Tę funkcję opracował [Patrice Pineault](https://github.com/TurboGraphxBeige)
## Programowalność
### Funkcja: Udostępnienie widoków 3D w PyQGIS
Możesz teraz tworzyć widoki 3D, pobierać ich listę i zamykać je z poziomu Pythona, tak jak w przypadku widoków 2D.

Zrefaktoryzowaliśmy szereg klas aplikacji, aby dodać obsługę następujących metod `iface`:
- `createNewMapCanvas3D`: Tworzy instancję widoku 3D o podanej nazwie
- `closeMapCanvas3D`: Zamyka widok 3D na podstawie nazwy
- `mapCanvases3D`: Zwraca listę istniejących widoków 3D w kontekście projektu

Przykład:

\`\`\`
> > > iface.createNewMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] iface.closeMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] \`\`\`
> > 
> 

Tę funkcję sfinansowała instytucja Natural Resources Canada

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Zoptymalizowane metody konwersji geometrii GeoJSON do QgsGeometry
Dodaliśmy kilka wysoce zoptymalizowanych metod, które umożliwiają bezpośrednie tworzenie geometrii (QgsGeometry) z surowych obiektów JSON, bez konieczności konwersji za pośrednictwem struktur geometrii innej biblioteki. Metody te są dostępne za pośrednictwem nowego wywołania API `QgsJsonUtils.geometryFromGeoJson`.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Wtyczki mogą teraz korzystać z klas Qt WebEngine
W starszych wersjach QGIS niezgodność między nowoczesnymi klasami Qt „WebEngine” a infrastrukturą 3D QGIS uniemożliwiała wtyczkom QGIS korzystanie z jakichkolwiek widżetów WebEngine. Było to istotne ograniczenie, ponieważ starsze widżety Qt „WebKit” miały bardzo ograniczone możliwości, działały wolno i nie obsługiwały wielu podstawowych mechanizmów współczesnego JavaScript.

W wersji 3.36 zmieniliśmy sposób inicjalizacji QGIS 3D, aby usunąć tę niezgodność. Skrypty i wtyczki mogą teraz bezpiecznie i bez problemów korzystać z klas WebEngine biblioteki Qt!

Tę funkcję sfinansowano dzięki <https://qgis.org>

Tę funkcję opracowała organizacja QGIS.org
### Funkcja: Obsługa pionowych i złożonych układów współrzędnych w widżetach układów współrzędnych
W ramach trwającego projektu grantowego QGIS dotyczącego obsługi pionowych układów współrzędnych (zobacz [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267)) wszystkie widżety układów współrzędnych w QGIS można teraz skonfigurować tak, aby wyświetlały tylko pionowe lub złożone układy współrzędnych. Pozwala to wtyczkom i skryptom udostępniać użytkownikom wybór pionowych układów współrzędnych, gotowych do użycia w obiektach QgsCoordinateTransform do transformacji pionowych układów współrzędnych.

Dostępne ustawienia filtrowania układów współrzędnych, które można zastosować w tych widżetach, znajdziesz w QgsCoordinateReferenceSystemProxyModel.Filter.

Ta funkcja została sfinansowana przez [QGIS.org](https://qgis.org)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa Pythona w kompilacjach z Qt6
Choć wersja 5.15 pozostaje zalecaną wersją Qt do kompilowania QGIS, intensywnie pracujemy nad dodaniem pełnej obsługi kompilacji QGIS z Qt 6. Jest to konieczne, aby sprostać wymaganiom współczesnych środowisk pulpitu, takim jak pełna zgodność ze środowiskami Linux opartymi na Wayland, a także umożliwić tworzenie zoptymalizowanych kompilacji dla procesorów Apple silicon.

QGIS 3.36 wprowadza obsługę uruchamiania Pythona w kompilacjach z Qt 6 i umożliwia korzystanie z biblioteki PyQGIS w Qt 6. To ważny kamień milowy na naszej drodze do pełnej obsługi Qt 6!

Ta funkcja została sfinansowana przez [QGIS.org](https://qgis.org)
### Funkcja: Dodanie meshMenu do interfejsu QGIS
Do obiektu `iface` dodano `meshMenu`, co pozwala wtyczkom i skryptom łatwo rozszerzać menu Siatka.

Tę funkcję opracował [Loïc Bartoletti](https://oslandia.com/)
### Funkcja: Serwer: metoda onProjectReady dla wtyczek filtrujących
Nowa metoda `onProjectReady` jest wywoływana, gdy instancja `QgsProject` jest już gotowa do obsługi żądania serwera, a przed przejściem do głównej logiki podstawowych usług.

Metoda `onRequestReady` jest wywoływana, gdy `QgsRequestHandler` jest już gotowy i wypełniony parametrami, ale zanim instancja `QgsProject` będzie gotowa.

Możesz używać `onProjectReady` do wykonywania operacji na poziomie projektu, takich jak dodawanie zmiennych, sprawdzanie kategorii warstw wektorowych itp.

Tę funkcję sfinansowała firma 3Liz

Tę funkcję opracował [rldhont](https://github.com/rldhont)
### Funkcja: Dodanie metod porównań rozmytych
Dodaliśmy do klas geometrii QGIS nowe metody `fuzzyEquals` i `fuzzyDistanceEquals`. Metody te porównują obiekty geometryczne z tolerancją na niewielkie różnice, zwiększając dokładność sprawdzania równości i obliczania odległości. Będą szczególnie przydatne w sytuacjach, w których dokładne dopasowania mogą nie być możliwe lub konieczne.

\`\`\`python epsilon = 0.001 geom1 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.001, 0.001)) geom2 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.002, 0.002))

self.assertNotEqual(geom1, geom2) \# epsilon = 1e-8 tutaj

self.assertTrue(geom1.fuzzyEqual(geom2, epsilon)) self.assertFalse(geom1.fuzzyDistanceEqual(geom2, epsilon)) \`\`\`

Tę funkcję sfinansowała organizacja [QGIS.ORG (w ramach grantu)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://oslandia.com/)
### Funkcja: Metody obsługi linii z wartościami M
W QGIS 3.36 wprowadziliśmy metodę `measuredLine` w `Qgs(Multi)LineString`. Metoda ta opiera się na kodzie PostGIS używanym przez ST\_AddMeasure.

Tę funkcję opracował [Loïc Bartoletti](https://oslandia.com/)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandro Pasottiego (itOpen / qcooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Nieprawidłowa granica kafelka WMS w QGIS Server | [#55747](https://github.com/qgis/QGIS/issues/55747) | U mnie działa (czekam na informację zwrotną) |  |
| SLD: Zawieszanie się podczas zapisywania sld z orientacją wzoru liniowego większą niż 90 | [#55920](https://github.com/qgis/QGIS/issues/55920) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| Zapisywanie SLD ignoruje ustawienie eksportu wypełnień poligonów jako kafelków png | [#55921](https://github.com/qgis/QGIS/issues/55921) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| Widżet wyboru kaskadowego nie działa, gdy w polu nadrzędnym włączona jest opcja autouzupełniania | [#55922](https://github.com/qgis/QGIS/issues/55922) | [PR #55940](https://github.com/qgis/QGIS/pull/55940) | [PR #55951](https://github.com/qgis/QGIS/pull/55951) |
| Awaria podczas otwierania kalkulatora pól | [#55898](https://github.com/qgis/QGIS/issues/55898) | informacja zwrotna |  |
| Regresja obsługi zabezpieczonych usług WMS w 3.28 / 3.34?; usługa nie wczytuje się, ale wczytuje się we wcześniejszych wersjach QGIS / innych klientach WMS. | [#55984](https://github.com/qgis/QGIS/issues/55984) | U mnie działa |  |
| [QGIS Server][WMS] getLegend - wartości warstw rastrowych nie są wyświetlane w legendzie | [#55651](https://github.com/qgis/QGIS/issues/55651) | [PR #56026](https://github.com/qgis/QGIS/pull/56026) | [PR #56257](https://github.com/qgis/QGIS/pull/56257) |
| Ramka tabeli atrybutów z opcją "zezwalaj na odczyt adresu URL w formacie HTML" nie daje oczekiwanego wyniku w postaci hiperłącza, gdy wyjściowy plik PDF jest tworzony w odpowiedzi na żądanie "GetPrint" w QGIS Server | [#52370](https://github.com/qgis/QGIS/issues/52370) | To nie jest błąd |  |
| Błąd dostawcy WMS „Nie można obliczyć zasięgu” podczas dodawania warstwy WMTS z QGIS Server | [#47349](https://github.com/qgis/QGIS/issues/47349) | U mnie działa |  |
| Kalkulator rastra w menu Raster - nazwa warstwy nadawana w locie powoduje problemy | [#55890](https://github.com/qgis/QGIS/issues/55890) | [PR #56067](https://github.com/qgis/QGIS/pull/56067) | Do zrobienia |
| Rozwinięcie tabeli/schematu PostGIS w panelu przeglądarki uruchamia powolne sprawdzanie wszystkich tabel w schemacie | [#56069](https://github.com/qgis/QGIS/issues/56069) | [PR #56090](https://github.com/qgis/QGIS/pull/56090) | [PR #56385](https://github.com/qgis/QGIS/pull/56385) |
| Regresja w obsłudze zabezpieczonej usługi WMS w 3.28 / 3.34?; usługa nie wczytuje się, ale wczytuje się we wcześniejszych wersjach QGIS | [#55984](https://github.com/qgis/QGIS/issues/55984) | Po debugowaniu przekształcono w prośbę o nową funkcję |  |
| Awaria QGIS podczas digitalizacji z przyciąganiem | [#53956](https://github.com/qgis/QGIS/issues/53956) | [PR #56131](https://github.com/qgis/QGIS/pull/56131) | [PR #56204](https://github.com/qgis/QGIS/pull/56204) |
| Jednostki rozmiaru symbolu elipsy są tracone przy zamykaniu okna dialogowego | [#56236](https://github.com/qgis/QGIS/issues/56236) | [PR #56237](https://github.com/qgis/QGIS/pull/56237) | [PR #56248](https://github.com/qgis/QGIS/pull/56248) |
| Obiekty QgsFields są uznawane za takie same mimo różnych obiektów QgsEditorWidgetSetup | [#55873](https://github.com/qgis/QGIS/issues/55873) | [PR #56264](https://github.com/qgis/QGIS/pull/56264) | [PR #56272](https://github.com/qgis/QGIS/pull/56272) |
| Wyrażenie ze znakiem nowego wiersza i cudzysłowami w komentarzu wielowierszowym powoduje błąd składni | [#55518](https://github.com/qgis/QGIS/issues/55518) | [PR #56315](https://github.com/qgis/QGIS/pull/56315) | [PR #56339](https://github.com/qgis/QGIS/pull/56339) |
| Podział wiersza i tekst znikają w etykiecie HTML | [#55532](https://github.com/qgis/QGIS/issues/55532) | [PR #56334](https://github.com/qgis/QGIS/pull/56334) | brak (ryzykowne) |
| Raster Postgres: rzadko występujące wartości rastrów nie są wyświetlane poprawnie | [#55784](https://github.com/qgis/QGIS/issues/55784) | [PR #56363](https://github.com/qgis/QGIS/pull/56363) | Nie powiodło się z powodu niezwiązanego z tym błędu |
| Uruchomienie VACUUM z przeglądarki powoduje wyświetlenie komunikatów o błędach bez identyfikatorów | [#56377](https://github.com/qgis/QGIS/issues/56377) | [PR #56380](https://github.com/qgis/QGIS/pull/56380) | Do zrobienia |
| SHP: Napraw niezgłoszony problem z indeksem przestrzennym | nie zgłoszono | [PR #56366](https://github.com/qgis/QGIS/pull/56366) | [PR #56399](https://github.com/qgis/QGIS/pull/56399) |
| Brak warstwy podrzędnej WFS po dodaniu FeatureType z przeglądarki QGIS | [#56403](https://github.com/qgis/QGIS/issues/56403) | [PR #56404](https://github.com/qgis/QGIS/pull/56404) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Domyślnie sortuj warstwy WFS w porządku ASC (a nie DESC) | [#55693](https://github.com/qgis/QGIS/issues/55693) | [PR #55947](https://github.com/qgis/QGIS/pull/55947) | [PR #55953](https://github.com/qgis/QGIS/pull/55953) |
| Widżet relacji wartości z wyrażeniem filtrującym powoduje awarię QGIS w trybie edycji | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55948](https://github.com/qgis/QGIS/pull/55948) | [PR #55952](https://github.com/qgis/QGIS/pull/55952) |
| Zawieszenie/awaria podczas próby przeciągnięcia i upuszczenia wielu warstw do GPKG | [#29510](https://github.com/qgis/QGIS/issues/29510) | [PR #55950](https://github.com/qgis/QGIS/pull/55950) | Do zrobienia |
| Awaria podczas wczytywania KML | [#55963](https://github.com/qgis/QGIS/issues/55963) | [GDAL PR 9131](https://github.com/OSGeo/gdal/pull/9131) | [GDAL PR 9204](https://github.com/OSGeo/gdal/pull/9204) |
| Widżet relacji wartości z wyrażeniem filtrującym powoduje awarię QGIS w trybie edycji | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55980](https://github.com/qgis/QGIS/pull/55980) | [PR #55986](https://github.com/qgis/QGIS/pull/55986) |
| QGIS ulega awarii, gdy narzędzie przesuwania jest aktywne i wybrana jest warstwa niewektorowa | [#55492](https://github.com/qgis/QGIS/issues/55492) | [PR #55981](https://github.com/qgis/QGIS/pull/55981) | [PR #55985](https://github.com/qgis/QGIS/pull/55985) |
| Końcowe ukośniki są usuwane z ciągów znaków filtrów bez powiadomienia | [#55975](https://github.com/qgis/QGIS/issues/55975) | [PR #55988](https://github.com/qgis/QGIS/pull/55988) | [PR #55993](https://github.com/qgis/QGIS/pull/55993) |
| Punkty warstwy wektorowej ze źródła danych MySQL nie są importowane/wyświetlane | [#55463](https://github.com/qgis/QGIS/issues/55463) | [GDAL PR 9152](https://github.com/OSGeo/gdal/pull/9152) | [GDAL PR 9180](https://github.com/OSGeo/gdal/pull/9180) |
| OAPIF: dodanie warstwy z dużą liczbą wierzchołków powoduje zawieszenie QGIS | [#56059](https://github.com/qgis/QGIS/issues/56059) | [PR #56066](https://github.com/qgis/QGIS/pull/56066) | [PR #56095](https://github.com/qgis/QGIS/pull/56095) |
| [Dostawca PostgreSQL] Dodaj brakujące maskowanie przestrzeni nazw w zapytaniach SQL | nie zgłoszono | [PR #56173](https://github.com/qgis/QGIS/pull/56173) | [PR #56186](https://github.com/qgis/QGIS/pull/56186) |
| Eksport do gpkg za pomocą „Zapisz obiekty” nie zachowuje domen pól, natomiast użycie „Konwertuj format” je zachowuje | [#56184](https://github.com/qgis/QGIS/issues/56184) | [PR #56209](https://github.com/qgis/QGIS/pull/56209) | Niewskazane |
| Awaria QGIS po nawiązaniu połączenia z GeoPackage | [#56203](https://github.com/qgis/QGIS/issues/56203) | [PR #56210](https://github.com/qgis/QGIS/pull/56210) | [PR #56214](https://github.com/qgis/QGIS/pull/56214) |
| Przechwytywanie potencjalnych wyjątków QgsCsException w różnych miejscach; poprawa dokumentacji qgscoordinatetransform.h | nie zgłoszono | [PR #56212](https://github.com/qgis/QGIS/pull/56212) | [PR #56244](https://github.com/qgis/QGIS/pull/56244) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Połączenie z bazą danych Oracle wielokrotnie wyświetla tę samą tabelę | [#55961](https://github.com/qgis/QGIS/issues/55961) | Do zrobienia |  |
| Niespójność wartości logicznych między edytorem wyrażeń a właściwością warstwy | [#55923](https://github.com/qgis/QGIS/issues/55923) | [Propozycja zmian #56369](https://github.com/qgis/QGIS/pull/56369) | Nie |
| Użycie TypeVectorAnyGeometry w parametrze wejściowym przyjmującym wiele wartości nie odfiltrowuje warstw nieprzestrzennych | [#55636](https://github.com/qgis/QGIS/issues/55636) | [Propozycja zmian #56453](https://github.com/qgis/QGIS/pull/56453) | [Propozycja zmian #56459](https://github.com/qgis/QGIS/pull/56459) |
| Usuń obliczanie wyrażeń w widżecie legendy układu | [#53442](https://github.com/qgis/QGIS/issues/53442) | [Propozycja zmian #56372](https://github.com/qgis/QGIS/pull/56372) | Nie |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Nowość: Poprawki błędów autorstwa Alexandra Bruya
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Opisy kanałów rastra są wyświetlane dwukrotnie | [#55156](https://github.com/qgis/QGIS/issues/55156) | [Propozycja zmian #55971](https://github.com/qgis/QGIS/pull/55971) |  |
| Błąd Bad_alloc podczas używania „Obrys: linia zwykła” z opcją „Wyrównaj wzór kreskowania do długości linii” | [#45432](https://github.com/qgis/QGIS/issues/45432) | [Propozycja zmian #55969](https://github.com/qgis/QGIS/pull/55969) | [Propozycja zmian #55991](https://github.com/qgis/QGIS/pull/55991) |
| DBManager używa niezalecanego konstruktora QgsCoordinateReferenceSystem | [#54916](https://github.com/qgis/QGIS/issues/54916) | [Propozycja zmian #55968](https://github.com/qgis/QGIS/pull/55968) |  |
| Ujednolicenie użycia pola hasła w edytorach metod uwierzytelniania | nie zgłoszono | [PR #55970](https://github.com/qgis/QGIS/pull/55970) |  |
| [Asystent ustawień opartych na danych] Podgląd symboli nie aktualizuje się, gdy pole wyboru „Zastosuj krzywą transformacji” jest niezaznaczone | [#24961](https://github.com/qgis/QGIS/issues/24961) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Nazwy okien dialogowych asystenta ustawień opartych na danych mają nieprawidłową wielkość liter | [#26925](https://github.com/qgis/QGIS/issues/26925) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Narzędzie „Identyfikuj obiekty” nie wyświetla jednostek elipsoidy po wybraniu opcji „Jednostki mapy” | [#26995](https://github.com/qgis/QGIS/issues/26995) | [PR #56003](https://github.com/qgis/QGIS/pull/56003) |  |
| (api) Użycie None w QgsMeshRendererScalarSettings powoduje problemy w Pythonie | [#51033](https://github.com/qgis/QGIS/issues/51033) | [PR #55999](https://github.com/qgis/QGIS/pull/55999) |  |
| Awaria/zawieszenie podczas analizy Woronoja z dużym wejściowym zestawem danych | [#37263](https://github.com/qgis/QGIS/issues/37263) | u mnie działa (naprawiono w QEP #217) |  |
| Zakładka Tabele atrybutów rastra w panelu Stylizacja warstw nie powinna być w każdym przypadku wypełniana przyciskami | [#55501](https://github.com/qgis/QGIS/issues/55501) | u mnie działa |  |
| Lista predefiniowanych skal w widoku mapy 2D nie aktualizuje się | [#51327](https://github.com/qgis/QGIS/issues/51327) | u mnie działa |  |
| Asystent definiowania na podstawie danych: zamknięcie okna dialogowego bez ustawienia wyrażenia unieważnia widżet | [#24665](https://github.com/qgis/QGIS/issues/24665) | u mnie działa |  |
| Ujednolicenie zachowania warstw punktowych w algorytmach wyodrębniania/filtrowania wierzchołków | [#33502](https://github.com/qgis/QGIS/issues/33502) | [PR #55996](https://github.com/qgis/QGIS/pull/55996) |  |
| Eksportowany obraz jest obcinany przy 32768 pikselach | [#41045](https://github.com/qgis/QGIS/issues/41045) | [PR #56054](https://github.com/qgis/QGIS/pull/56054) |  |
| Użycie asystenta do definiowania kolorów na podstawie danych powoduje błędne wyświetlanie nazwy „niestandardowa paleta” zamiast prawidłowej nazwy palety kolorów | [#48889](https://github.com/qgis/QGIS/issues/48889) | [PR #56057](https://github.com/qgis/QGIS/pull/56057) |  |
| Skale predefiniowane w projekcie nie zastępują skal globalnych w etykietach i widżetach widoku mapy 2D | [#51326](https://github.com/qgis/QGIS/issues/51326) | [PR #55998](https://github.com/qgis/QGIS/pull/55998) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował Alexander Bruy
### Funkcja: Poprawki błędów wprowadzone przez Loïca Bartolettiego (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Zaznacz przez lokalizację - punkt przyciągnięty do linii jest zaznaczany tylko przy użyciu predykatu 'Rozłączny' | [#53826](https://github.com/qgis/QGIS/issues/53826) | To nie błąd (problem z tolerancją i przyciąganiem) |  |
| [Kontrola topologii] Umożliwienie sprawdzania reguły „nie może mieć wiszących węzłów” na drugiej warstwie | [#52881](https://github.com/qgis/QGIS/issues/52881) | To nie błąd. Oznaczono jako prośbę o nową funkcję |  |
| Domyślny styl warstwy poliliniowej w narzędziu importu DWG - gruby symbol stosowany, gdy pole "width" ma wartość NULL | [#55512](https://github.com/qgis/QGIS/issues/55512) | [PR #56187](https://github.com/qgis/QGIS/pull/56187) | [PR #56228](https://github.com/qgis/QGIS/pull/56228) |
| Losowe punkty w poligonach - awaria | [#55445](https://github.com/qgis/QGIS/issues/55445) | Nie można odtworzyć |  |
| Błędna walidacja zamkniętej geometrii QgsLineString | [#54022](https://github.com/qgis/QGIS/issues/54022) | [PR #56130](https://github.com/qgis/QGIS/pull/56130) | [PR #56229](https://github.com/qgis/QGIS/pull/56229) |
| TIN: Włącz fromWkb/fromWkt | nie zgłoszono | [PR #56071](https://github.com/qgis/QGIS/pull/56071) | nie |
| [OGC] Poligon: napraw kolejność pierścieni | nie zgłoszono | [PR #55306](https://github.com/qgis/QGIS/pull/55306) | nie |
| Nie można dodać z PostGIS warstw z geometriami M (pomiar) | [#55223](https://github.com/qgis/QGIS/issues/55223) | [PR #56199](https://github.com/qgis/QGIS/pull/56199) | [PR #56211](https://github.com/qgis/QGIS/pull/56211) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| [3D] wyłącz wiązanie wysokości, gdy wybrano bezwzględne odniesienie wysokości | nie zgłoszono | [PR #56154](https://github.com/qgis/QGIS/pull/56154) | [PR #56198](https://github.com/qgis/QGIS/pull/56198) |
| Nieprawidłowe rzutowanie tekstowego klucza głównego podczas importu za pomocą DB Manager | [#55856](https://github.com/qgis/QGIS/issues/55856) | [PR #56243](https://github.com/qgis/QGIS/pull/56243) | [PR #56259](https://github.com/qgis/QGIS/pull/56259) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa (LutraConsulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| [Przetwarzanie] Algorytm „Punkty na ścieżkę” oblicza nieprawidłowe wartości atrybutów | [#55860](https://github.com/qgis/QGIS/issues/55860) | [PR #55917](https://github.com/qgis/QGIS/pull/55917) | [PR #55932](https://github.com/qgis/QGIS/pull/55932) |
| Naprawa zawieszania się GUI podczas zmiany sposobu renderowania rastra | nie zgłoszono | [PR #56000](https://github.com/qgis/QGIS/pull/56000) | [PR #56077](https://github.com/qgis/QGIS/pull/56077) |
| Problem ze zmianą rozmiaru okna właściwości chmury punktów | [#43276](https://github.com/qgis/QGIS/issues/43276) | [PR #55976](https://github.com/qgis/QGIS/pull/55976) | [PR #56253](https://github.com/qgis/QGIS/pull/56253) |
| Okna dialogowe są zbyt wysokie dla niektórych ekranów, co uniemożliwia korzystanie z tych okien | [#32021](https://github.com/qgis/QGIS/issues/32021) | [PR #55978](https://github.com/qgis/QGIS/pull/55978) |  |
| Moduł renderujący chmurę punktów traktuje dane Unsigned8 jako Signed8 | [#55236](https://github.com/qgis/QGIS/issues/55236) | [PR #56159](https://github.com/qgis/QGIS/pull/56159) | [PR #56252](https://github.com/qgis/QGIS/pull/56252) |
| Powielenie warstwy przez przeciągnięcie z wciśniętym klawiszem Ctrl tworzy warstwę, której nazwy nie można zmienić niezależnie | [#28674](https://github.com/qgis/QGIS/issues/28674) | [PR #56188](https://github.com/qgis/QGIS/pull/56188) | [PR #56193](https://github.com/qgis/QGIS/pull/56193) |
| Zapobiegaj otwieraniu właściwości warstwy po dwukrotnym kliknięciu pola wyboru widoczności w panelu Warstwy | [#38179](https://github.com/qgis/QGIS/issues/38179) | [PR #56190](https://github.com/qgis/QGIS/pull/56190) | [PR #56231](https://github.com/qgis/QGIS/pull/56231) |
| Po pomiarze kąta/azymutu QGIS ulega awarii | [#54773](https://github.com/qgis/QGIS/issues/54773) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Zamknięcie okna dialogowego wyników „Pomiar azymutu” lub „Pomiar kąta” powoduje awarię | [#46151](https://github.com/qgis/QGIS/issues/46151) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Okno dialogowe pomiaru kąta może pojawić się poza ekranem | [#56192](https://github.com/qgis/QGIS/issues/56192) | [PR #56205](https://github.com/qgis/QGIS/pull/56205) | [PR #56217](https://github.com/qgis/QGIS/pull/56217) |
| Wczytywanie zdalnego pliku COPC zatrzymuje się podczas obliczania statystyk i w widoku 3D | [#55210](https://github.com/qgis/QGIS/issues/55210) | [PR #56265](https://github.com/qgis/QGIS/pull/56265) | [PR #56278](https://github.com/qgis/QGIS/pull/56278) |
| Awaria po kliknięciu prawym przyciskiem myszy podczas rysowania adnotacji w postaci kształtów | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56157](https://github.com/qgis/QGIS/pull/56157) |  |
| Umożliw usuwanie części geometrii obiektów jednoczęściowych | nie zgłoszono | [PR #56279](https://github.com/qgis/QGIS/pull/56279) |  |
| Okno dialogowe Ustawienia->Opcje nie otwiera się już na odpowiedniej stronie ustawień przetwarzania ani na stronie ustawień GPS | [#56381](https://github.com/qgis/QGIS/issues/56381) | [PR #56384](https://github.com/qgis/QGIS/pull/56384) | tylko w gałęzi głównej |
| Widok mapy 3D - zmiany symbolizacji chmur punktów według klasyfikacji (zaznaczanie/odznaczanie klas) nie są uwzględniane | [#56109](https://github.com/qgis/QGIS/issues/56109) | [PR #56391](https://github.com/qgis/QGIS/pull/56391) | [PR #56398](https://github.com/qgis/QGIS/pull/56398) |
| Problem z narzędziem georeferencji-QGIS 3.28.12 Firenze | [#55167](https://github.com/qgis/QGIS/issues/55167) | To nie jest błąd |  |
| Nie można otworzyć pliku LAS z bardzo małą skalą X/Y/Z | [#49317](https://github.com/qgis/QGIS/issues/49317) | Naprawiono w projekcie źródłowym |  |
| Brak komunikatu o błędzie, gdy podczas indeksowania dochodzi do awarii untwine | [#48307](https://github.com/qgis/QGIS/issues/48307) | [Untwine PR #159](https://github.com/hobuinc/untwine/pull/159) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (LutraConsulting)](https://lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Mathieu Pellerina
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Tekst na pasku komunikatu o dostępności nowej wersji jest słabo widoczny w motywie Night mapping | [#56091](https://github.com/qgis/QGIS/issues/56091) | [PR #56455](https://github.com/qgis/QGIS/pull/56455) | [PR #56469](https://github.com/qgis/QGIS/pull/56469) |
| Tekst na paskach tytułu w menedżerze baz danych jest słabo widoczny w motywie Night Mapping | [#56105](https://github.com/qgis/QGIS/issues/56105) | [PR #56448](https://github.com/qgis/QGIS/pull/56448) | [PR #56474](https://github.com/qgis/QGIS/pull/56474) |
| Awaria po kliknięciu prawym przyciskiem myszy podczas rysowania adnotacji w postaci kształtów | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56447](https://github.com/qgis/QGIS/pull/56447) | [PR #56470](https://github.com/qgis/QGIS/pull/56470) |
| Pole kombi interpretacji w oknie wyboru źródła WMS nie ustawia właściwego indeksu dla pustego ciągu znaków interpretacji | [#56418](https://github.com/qgis/QGIS/pull/56418#issuecomment-1954156134) | [PR #56441](https://github.com/qgis/QGIS/pull/56441) | [PR #56473](https://github.com/qgis/QGIS/pull/56473) |
| QGIS: Przyciągaj geometrie do warstwy - nie wszystkie punkty są przyciągane | [#56424](https://github.com/qgis/QGIS/issues/56424) | [PR #56426](https://github.com/qgis/QGIS/pull/56426) | [PR #56449](https://github.com/qgis/QGIS/pull/56449) |
| Nie można usuwać wierzchołków, gdy tabela atrybutów jest zadokowana | [#56262](https://github.com/qgis/QGIS/issues/56262) | [PR #56423](https://github.com/qgis/QGIS/pull/56423) | [PR #56439](https://github.com/qgis/QGIS/pull/56439) |
| Dodaj brakującą podpowiedź dla kategorii stylu „Właściwości niestandardowe” | [#56362](https://github.com/qgis/QGIS/issues/56362) | [PR #56421](https://github.com/qgis/QGIS/pull/56421) | [PR #56440](https://github.com/qgis/QGIS/pull/56440) |
| Zadbaj, aby zapis [widoku] mapy jako obrazu/PDF uwzględniał współczynnik skalowania dla wysokiego DPI | nie zgłoszono | [PR #56400](https://github.com/qgis/QGIS/pull/56400) |  |
| Warstwy MBtiles są prawidłowe, gdy brakuje zestawu danych | nie zgłoszono | [PR #56296](https://github.com/qgis/QGIS/pull/56296) | [PR #56298](https://github.com/qgis/QGIS/pull/56298) |
| Wynik sprawdzania ograniczeń czasami różni się między formularzem a widokiem tabeli atrybutów | [#55390](https://github.com/qgis/QGIS/issues/55390) | [PR #56287](https://github.com/qgis/QGIS/pull/56287) | [PR #56318](https://github.com/qgis/QGIS/pull/56318) |
| Ograniczenia nie działają poprawnie w widżecie zakresu, gdy pole jest wyświetlane dwukrotnie w formularzu | [#55607](https://github.com/qgis/QGIS/issues/55607) | [PR #56163](https://github.com/qgis/QGIS/pull/56163) | [PR #56254](https://github.com/qgis/QGIS/pull/56254) |
| Nadpisanie stylu z motywu mapy nie jest uwzględniane w DXF | nie zgłoszono | [PR #56162](https://github.com/qgis/QGIS/pull/56162) | [PR #56164](https://github.com/qgis/QGIS/pull/56164) |
| Obraz z serwerów kafelków jest zawsze rozmyty | [#55644](https://github.com/qgis/QGIS/issues/55644) | [PR #56047](https://github.com/qgis/QGIS/pull/56047) | [PR #56088](https://github.com/qgis/QGIS/pull/56088) |
| Rozmyte układy w v3.32.2, ale nie po v3.28.2 | [#54579](https://github.com/qgis/QGIS/issues/54579) | [PR #56085](https://github.com/qgis/QGIS/pull/56085) | [PR #56101](https://github.com/qgis/QGIS/pull/56101) |
| Logo QGIS z widocznymi pikselami w oknie dialogowym wyboru profilu użytkownika na ekranach o wysokim DPI | nie zgłoszono | [PR #56053](https://github.com/qgis/QGIS/pull/56053) | [PR #56065](https://github.com/qgis/QGIS/pull/56065) |
| Obraz renderowany w panelu podglądu ma widoczne piksele na ekranach o wysokim DPI | nie zgłoszono | [PR #56050](https://github.com/qgis/QGIS/pull/56050) | [PR #56087](https://github.com/qgis/QGIS/pull/56087) |
| Problemy z ekranem powitalnym na ekranach o wysokim dpi | nie zgłoszono | [PR #56048](https://github.com/qgis/QGIS/pull/56048) | [PR #56084](https://github.com/qgis/QGIS/pull/56084) |
| „Złącz warstwy wektorowe” dodaje również pliki dbf przy użyciu opcji „Dodaj katalog” | [#56010](https://github.com/qgis/QGIS/issues/56010) | [PR #56020](https://github.com/qgis/QGIS/pull/56020) | [PR #56056](https://github.com/qgis/QGIS/pull/56056) |
| Relacje kompozycji: uwzględniana jest tylko pierwsza relacja | [#55892](https://github.com/qgis/QGIS/issues/55892) | [PR #55944](https://github.com/qgis/QGIS/pull/55944) | [PR #56038](https://github.com/qgis/QGIS/pull/56038) |
| qgis_process zgłasza błędy przy 'native:dissolve', gdy SEPARATE_DISJOINT=true i OUTPUT wskazuje jawnie określony plik | [#55587](https://github.com/qgis/QGIS/issues/55587) | [PR #55966](https://github.com/qgis/QGIS/pull/55966) | [PR #55982](https://github.com/qgis/QGIS/pull/55982) |
| Przycisk „Usuń zaznaczone” nie działa prawidłowo w warstwie bez geometrii | [#55618](https://github.com/qgis/QGIS/issues/55618) | [PR #55965](https://github.com/qgis/QGIS/pull/55965) | [PR #56006](https://github.com/qgis/QGIS/pull/56006) |
| Formularze oparte na plikach UI (zawierające pola kombi) przestały działać w QGIS 3.34 | [#55621](https://github.com/qgis/QGIS/issues/55621) | [PR #55964](https://github.com/qgis/QGIS/pull/55964) | [PR #55987](https://github.com/qgis/QGIS/pull/55987) |
| Nie można zmienić miejsca przechowywania ani grupy zakładki przestrzennej metodą „przeciągnij i upuść” | [#55819](https://github.com/qgis/QGIS/issues/55819) | [PR #55957](https://github.com/qgis/QGIS/pull/55957) |  |
| Układ wydruku: kursor przeskakuje podczas zmiany rozmiaru komórki tabeli stałej | [#50257](https://github.com/qgis/QGIS/issues/50257) | [PR #55941](https://github.com/qgis/QGIS/pull/55941) | [PR #55992](https://github.com/qgis/QGIS/pull/55992) |
| Trzeba zamknąć okno dialogowe właściwości warstwy, aby nowo utworzone pole pojawiło się w formularzu atrybutów | [#26350](https://github.com/qgis/QGIS/issues/26350) | [PR #55938](https://github.com/qgis/QGIS/pull/55938) | zbyt ryzykowne |
| Brak stylu dla częściowo zaznaczonego pola wyboru w motywach innych niż domyślny | nie zgłoszono | [PR #56290](https://github.com/qgis/QGIS/pull/56290) | [PR #56306](https://github.com/qgis/QGIS/pull/56306) |
| Nie można odczytać plików MBtiles ze ścieżek zawierających znaki wielobajtowe | [#56023](https://github.com/qgis/QGIS/issues/56023) | [PR #56462](https://github.com/qgis/QGIS/pull/56462) |  |
| [Menedżer źródeł danych] Nie można już dodać lokalnego katalogu rastrowych kafelków XYZ jako warstwy | [#56371](https://github.com/qgis/QGIS/issues/56371) | [PR #56418](https://github.com/qgis/QGIS/pull/56418) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował Mathieu Pellerin
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono niedziałające transformacje współrzędnych w kompilacjach z qt6 | nie zgłoszono | [PR #55914](https://github.com/qgis/QGIS/pull/55914) | [PR #55935](https://github.com/qgis/QGIS/pull/55935) |
| Naprawiono awarię w QgsRasterPipe podczas usuwania ról | nie zgłoszono | [PR #55955](https://github.com/qgis/QGIS/pull/55955) | [PR #56008](https://github.com/qgis/QGIS/pull/56008) |
| Naprawiono niedziałające przyciski nadpisywania opartego na danych w widżecie formatu tekstu, gdy nie jest powiązana żadna warstwa | nie zgłoszono | [PR #55989](https://github.com/qgis/QGIS/pull/55989) | N/A |
| Uniknięto użycia pygments w metasearch | nie zgłoszono | [PR #56160](https://github.com/qgis/QGIS/pull/56160) | N/A |
| Naprawiono błąd, przez który filtry zastosowane do zduplikowanej warstwy AFS były nieprawidłowo stosowane również do warstwy oryginalnej | nie zgłoszono | [PR #56195](https://github.com/qgis/QGIS/pull/56195) | [PR #56221](https://github.com/qgis/QGIS/pull/56221) |
| [przetwarzanie] Nie próbuj interpretować wartości widżetu odległości jako układu współrzędnych | nie zgłoszono | [PR #56292](https://github.com/qgis/QGIS/pull/56292) | [PR #56297](https://github.com/qgis/QGIS/pull/56297) |
| [3dtiles] Pomiń całkowicie przezroczyste prymitywy | [#55579](https://github.com/qgis/QGIS/issues/55579) | [PR #56303](https://github.com/qgis/QGIS/pull/56303) | [PR #56323](https://github.com/qgis/QGIS/pull/56323) |
| Napraw obliczanie statystyk tekstu w przypadku występowania wartości NULL | nie zgłoszono | [PR #56305](https://github.com/qgis/QGIS/pull/56305) | [PR #56322](https://github.com/qgis/QGIS/pull/56322) |
| Nie używaj (niedziałającej) metody QgsCoordinateReferenceSystem::createFromSrsId dla wirtualnych chmur punktów | nie zgłoszono | [PR #56325](https://github.com/qgis/QGIS/pull/56325) | [PR #56333](https://github.com/qgis/QGIS/pull/56333) |
| Zapewnij spójność typu zakresu w statystykach daty i czasu między wersjami Qt | nie zgłoszono | [PR #56355](https://github.com/qgis/QGIS/pull/56355) | [PR #56437](https://github.com/qgis/QGIS/pull/56437) |
| Naprawiono awarię w QgsStringUtils::truncateMiddleOfString w Qt 6 | nie zgłoszono | [PR #56356](https://github.com/qgis/QGIS/pull/56356) | N/A |
| Naprawiono obsługę rodziny czcionek z HTML w kompilacjach z Qt 6 | nie zgłoszono | [PR #56358](https://github.com/qgis/QGIS/pull/56358) | [PR #56436](https://github.com/qgis/QGIS/pull/56436) |
| Brakujący zakres wyrażeń w kreatorze wyrażeń przetwarzania wsadowego | [#56132](https://github.com/qgis/QGIS/issues/56132) | [PR #56411](https://github.com/qgis/QGIS/pull/56411) | [PR #56435](https://github.com/qgis/QGIS/pull/56435) |
| Naprawiono awarię podczas zatwierdzania zmian w oknie dialogowym właściwości warstwy wektorowej | nie zgłoszono | [PR #56412](https://github.com/qgis/QGIS/pull/56412) | N/A |
| Nie wymuszaj obliczania zasięgów warstw podczas ich zapisywania | nie zgłoszono | [PR #56433](https://github.com/qgis/QGIS/pull/56433) | [PR #56444](https://github.com/qgis/QGIS/pull/56444) |
| Nie wymuszaj pełnego obliczania zasięgu warstwy podczas klonowania warstw | nie zgłoszono | [PR #56434](https://github.com/qgis/QGIS/pull/56434) | N/A |
| Naprawiono błąd, przez który działające wtyczki nie były ponownie uruchamiane po aktualizacji | [#56277](https://github.com/qgis/QGIS/issues/56277) | [PR #56443](https://github.com/qgis/QGIS/pull/56443) | [PR #56475](https://github.com/qgis/QGIS/pull/56475) |
| Generuj ponownie klucze główne w wynikach narzędzia „Podziel linie według długości” | [#56486](https://github.com/qgis/QGIS/issues/56486) | [PR #56490](https://github.com/qgis/QGIS/pull/56490) | [PR #56494](https://github.com/qgis/QGIS/pull/56494) |
| Naprawiono zapisywanie znaków " i \\ do źródeł ArcGIS REST | [#55946](https://github.com/qgis/QGIS/issues/55946) | [PR #56492](https://github.com/qgis/QGIS/pull/56492) |  |
| Setki poprawek w PyQGIS pod kątem zgodności z qt6 | N/A |  |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Poprawki błędów autorstwa Martina Dobiasa (LutraConsulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Nieprawidłowe cieniowanie zestawu danych 3D Tiles bez tekstur | [#55752](https://github.com/qgis/QGIS/issues/55752) | [PR #56185](https://github.com/qgis/QGIS/pull/56185) | N/A |
| Awaria podczas tworzenia widoku 3D | [#53941](https://github.com/qgis/QGIS/issues/53941) | [PR #56320](https://github.com/qgis/QGIS/pull/56320) | [PR #56330](https://github.com/qgis/QGIS/pull/56330) |
| Naprawiono zakleszczenie podczas obsługi zdalnych danych COPC (widoki 3D) | nie zgłoszono | [PR #56388](https://github.com/qgis/QGIS/pull/56388) | [PR #56419](https://github.com/qgis/QGIS/pull/56419) |
| Naprawiono awarię modułu renderującego chmury punktów podczas zwalniania zasobów obiektu rysującego podgląd | nie zgłoszono | [PR #56409](https://github.com/qgis/QGIS/pull/56409) | N/A |
| Naprawiono zakleszczenie podczas renderowania lokalnych plików COPC w 2D | nie zgłoszono | [PR #56432](https://github.com/qgis/QGIS/pull/56432) | [PR #56458](https://github.com/qgis/QGIS/pull/56458) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował Martin Dobias (LutraConsulting)

{{<content-end >}}
