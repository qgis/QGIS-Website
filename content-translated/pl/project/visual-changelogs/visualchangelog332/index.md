---
HasBanner: false
draft: false
releaseDate: '2023-06-26'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.32
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.32{#changelog332 }
![obraz1](images/projects/0316fbcb7ba30bcf1caee80daf0662a1a15d99b0.png)

Data wydania: 2023-06-26

QGIS 3.32 to główne wydanie projektu QGIS, które wnosi znaczący postęp w technologii geoprzestrzennej do świata otwartego oprogramowania. Społeczność programistów wprowadziła szereg nowych funkcji i ulepszeń, aby wykorzystać potencjał danych geoprzestrzennych.

Oprócz licznych usprawnień ułatwiających korzystanie z szerokiego zakresu istniejących funkcji wydanie 3.32 zawiera długo oczekiwaną funkcję natywnego przetwarzania chmur punktów w QGIS, dzięki której QGIS Desktop staje się potężnym narzędziem do przetwarzania danych LIDAR.

Ten kamień milowy udało się osiągnąć w dużej mierze dzięki wsparciu społeczności w ramach skutecznej [kampanii finansowania społecznościowego](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/), z której sfinansowano te prace, społeczności QGIS i [propozycjom ulepszeń](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263) wykorzystywanym do sprawnego zarządzania tym wkładem, wspólnym wysiłkom zaangażowanych firm programistycznych, a także oczywiście wyjątkowemu wkładowi poszczególnych programistów, którzy tworzą te narzędzia dla dobra wszystkich.

To wydanie zawiera również wiele usprawnień ułatwiających pracę programistom, rozszerzenia nowych funkcji, takich jak wykresy profili i platformy przetwarzania, oraz nową platformę obsługi danych z czujników, aby ściśle zintegrować QGIS z aparaturą do gromadzenia danych i ułatwić tworzenie inteligentnych rozwiązań nowej generacji.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć film z najważniejszymi nowościami w serwisie YouTube pod adresem <https://www.youtube.com/watch?v=ZtE1Az-zpf0>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/ZtE1Az-zpf0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy wsparli projekt mniejszymi lub większymi wpłatami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby poznać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę obecnych sponsorów zamieszczamy poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Narzędzia mapy
### Funkcja: Podgląd podpowiedzi na mapie
W oknie dialogowym właściwości warstw rastrowych i wektorowych dodano okno podglądu podpowiedzi na mapie, aby ułatwić ich projektowanie.

![obraz3](images/entries/9e24454517900953b1b667e670c553ac29f10d58.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Kopiowanie współrzędnych w narzędziu pomiaru
Okno dialogowe pomiaru rozszerzono o następujące funkcje:
- Kolumny X i Y ze współrzędnymi X i Y
- Pierwszy wiersz tabeli zawiera tylko współrzędne (bez odległości)
- Po pomyślnym skopiowaniu wyświetlany jest komunikat
- W menu kontekstowym tabeli dostępna jest akcja `Copy all`
- Zapobiega błędom przy zmianie ustawień podczas pomiaru

Dodano ustawienia działania przycisku \"Kopiuj wszystko\", które pozwalają skonfigurować między innymi separator i dołączanie nagłówka.

![obraz4](images/entries/4eb0ded16e3b6be3c0696230eb63a7a88fab4197.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Nowość: Wyłączanie podpowiedzi mapy dla określonej warstwy
Nowa funkcja we właściwościach warstwy pozwala wyłączyć podpowiedzi mapy dla określonej warstwy.

Aby umożliwić korzystanie z tej funkcji, w API QGIS dodano właściwość Q_PROPERTY `mapTipsEnabled` do klasy `QgsMapLayer`.

![obraz5](images/entries/73c9d66fac45f948e63ead3f94be4ccddb3172b4.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Interfejs użytkownika
### Nowość: Wyświetlanie opisu relacji wartości po najechaniu kursorem na pole kombi
Po najechaniu kursorem na wartość w polu kombi widżetu edytora relacji wyświetlana jest teraz podpowiedź z opisem.

Podpowiedź zawiera opis obecnie wybranej pozycji, zdefiniowany w \'kolumnie opisu\' w panelu konfiguracji relacji wartości.

![obraz6](images/entries/369ecca5320fe09a8f2657463df647c5526a496c.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Nowość: Akcje dokowania widoków mapy 2D
Dodano akcję dokowania i odłączania widoków mapy 2D, aby działały tak samo jak widoki mapy 3D.

![obraz7](images/entries/d6aaec94112b3787b59d1d820b0335b9ab9b2385.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie przycisku do czyszczenia listy ostatnio używanych układów współrzędnych
Możliwość usuwania informacji o \"ostatnio używanych\" układach współrzędnych udostępniono na kilka sposobów, w tym:
- Naciśnięcie klawisza Del, gdy aktywna jest lista ostatnio używanych układów współrzędnych, usuwa zaznaczony układ współrzędnych
- Kolumna w tabeli ostatnio używanych układów współrzędnych z przyciskiem do usuwania pojedynczych układów współrzędnych
- Polecenie usuwania zaznaczonych pozycji w menu kontekstowym
- Polecenie usuwania wszystkich ostatnio używanych układów współrzędnych w menu kontekstowym, które prosi użytkownika o potwierdzenie

![obraz8](images/entries/564478bebbaeda3394d77001b46cb051a795c73f.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Odwrócenie kierunku zmiany skali rolką myszy
Dostępne jest teraz ustawienie odwracające kierunek zmiany skali za pomocą rolki myszy (przewijanie do przodu oddala widok)

To ustawienie wpływa na zmianę skali rolką myszy w różnych kontekstach, w tym:
- w widoku mapy (`QgsMapCanvas`)
- w przeglądzie mapy (`QgsMapOverviewCanvas`)
- w widoku układu (`QgsLayoutView`)
- w elementach mapy w układzie, gdy aktywne jest narzędzie \"przesuń zawartość elementu\" (`QgsLayoutViewToolMoveItemContent`)
- w obszarze profilu wysokościowego (`QgsElevationProfileCanvas`)
- W widoku graficznym edytora modeli (`QgsModelGraphicsView`)

![obraz9](images/entries/b242e0115f29586846d88d6d0cfb1d5f6f9760f0.webp)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Obrót w zakładkach przestrzennych
Obrót mapy można teraz zapisywać i stosować w zakładkach przestrzennych, a panel Menedżera zakładek przestrzennych zawiera nowe menu kontekstowe.

![obraz10](images/entries/ea7e07b0c6a753ab205dd31d20454a4006c17bba.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Przypisy
### Funkcja: Ulepszenia narzędzi adnotacji
Wprowadzono szereg ulepszeń w działaniu narzędzi adnotacji, w tym:
- Zapobieganie zmianie rozmiaru adnotacji, gdy kursor nie znajduje się faktycznie nad ramką
- Dodano menu kontekstowe dla elementów adnotacji (dostępne, gdy narzędzie adnotacji jest aktywne)
- Usunięto nieudokumentowaną funkcję `toggleTextItemVisibilities` (przełączała widoczność adnotacji tekstowych skrótem Ctrl+T)
- Ulepszono zaznaczanie i zmianę rozmiaru, w tym obsługę nakładających się adnotacji

![obraz11](images/entries/fe30ec582f3b10338c05db078429751c06c890af.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Podgląd adnotacji na żywo
Pole wyboru \"Aktualizacja na żywo\" w edytorach adnotacji umożliwia podgląd renderowanej treści adnotacji w locie.

![obraz12](images/entries/a969c1ce6990854c84031bc4b7085b799c03f32f.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Funkcje 3D
### Funkcja: Ulepszone narzędzie pomiaru 3D
W narzędziu pomiarowym w scenach 3D wprowadzono następujące ulepszenia:
- Umożliwiono wykonywanie pomiarów na punktach chmury punktów
- Dodano wyświetlanie okrągłych znaczników typu billboard na wierzchołkach tymczasowego obrysu 3D
- Ruch myszy przesuwa ostatni wierzchołek tymczasowego obrysu (jednak wyniki pomiarów są aktualizowane dopiero po kliknięciu przez użytkownika)
- Przesuwanie kamery nie usuwa bieżących pomiarów
- Umożliwia używanie klawiszy Backspace i Del do cofania (usuwania ostatniego pomiaru)
- Umożliwia używanie klawisza Esc do usuwania pomiarów, tak jak w odpowiedniku tego narzędzia w 2D
- Wyświetla linie pomocnicze 3D ponad innymi obiektami 3D, aby nie były zasłaniane

Przebudowano też logikę zaznaczania obiektów, aby zapewnić większą kontrolę, a narzędzie identyfikacji 3D ulepszono tak, by nie kolidowało z nawigacją kamerą. Naprawiono również błąd, przez który w określonych przypadkach zwracane były nieprawidłowe identyfikatory FID.

![obraz13](images/entries/65d6c0b4ab0c187c6a4b1e9f2f6c6483708cfce4.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
## Chmury punktów
### Funkcja: Natywny dostawca algorytmów przetwarzania chmur punktów
Dodano nowego natywnego dostawcę algorytmów przetwarzania chmur punktów, zgodnie z [QEP 263](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

Dostawca korzysta wewnętrznie z narzędzia wiersza poleceń [pdal_wrench](https://github.com/PDAL/wrench) i obecnie obsługuje następujące algorytmy:
- Informacje: zwraca podstawowe metadane chmury punktów (liczbę punktów, zasięg, układ współrzędnych itp.)
- Konwertuj format: konwertuje chmurę punktów do innego formatu, np. z las na laz
- Zmień układ współrzędnych: przekształć chmurę punktów do innego układu współrzędnych
- Napraw odwzorowanie: napraw (przypisz) układ współrzędnych pliku chmury punktów
- Przytnij: przytnij chmurę punktów za pomocą poligonu lub poligonów przycinających
- Złącz: złącz wiele chmur punktów w jednym pliku
- Podziel na kafelki: utwórz kafelki z danych wejściowych
- Przerzedź: utwórz przerzedzoną wersję chmury punktów
- Granica: wyeksportuj warstwę wektorową zawierającą granice chmury punktów
- Gęstość: wyeksportuj plik rastrowy, w którym każda komórka zawiera liczbę punktów znajdujących się w jej obszarze
- Eksportuj do rastra: wyeksportuj dane chmury punktów do siatki rastrowej 2D
- Eksportuj do warstwy wektorowej: wyeksportuj dane chmury punktów do warstwy wektorowej z punktami 3D
- Eksportuj do rastra (TIN): wyeksportuj dane chmury punktów do siatki rastrowej 2D z wykorzystaniem triangulacji punktów
- Filtruj: wyodrębnij podzbiór chmury punktów za pomocą wyrażeń PDAL

Ponieważ pdal_wrench wymaga PDAL \>= 2.5.0, nowy dostawca algorytmów przetwarzania będzie dostępny tylko tam, gdzie spełniony jest wymóg dotyczący wersji PDAL.

![obraz14](images/entries/e6c8922d1f55cc29aeceb514da8253f9b5b36edf.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Nowość: Kreator wyrażeń dla chmur punktów w środowisku przetwarzania
W interfejsie graficznym dostępny jest nowy widżet kreatora wyrażeń dla chmur punktów, który umożliwia tworzenie filtrów dla chmur punktów w sposób przyjazny dla użytkownika i spójny z istniejącymi interfejsami kreatora wyrażeń QGIS.

W API QGIS parametr `QgsProcessingParameterExpression` rozszerzono o typy `Qgis` i `PointCloud`. Jeśli parametr ma typ `PointCloud`, będzie korzystał z widżetu kreatora wyrażeń dla chmur punktów. Aby zachować zgodność wsteczną, parametr wyrażenia będzie domyślnie używał typu wyrażenia `Qgis`.

Klasę `QgsPointCloudExpression` rozszerzono również o nową metodę konwersji wyrażeń QGIS dla chmur punktów na [wyrażenia PDAL](https://pdal.io/en/latest/stages/expression.html).

Istniejące algorytmy PDAL korzystające z filtrów opartych na wyrażeniach zaktualizowano tak, aby używały parametrów wyrażeń zamiast ciągów znaków.

![obraz15](images/entries/f69a04fbddde3eee72333fab2c1af0c58582aaae.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Nowość: Dodanie filtrowania według prostokąta i wyrażenia do algorytmów PDAL
Dodano możliwość filtrowania wejściowej chmury punktów według prostokąta (zasięgu) i wyrażenia w następujących algorytmach PDAL:
- boundary
- przytnij
- gęstość
- eksport do rastra (wariant zwykły i TIN)
- eksportuj do formatu wektorowego
- złącz
- przerzedź

Pozwala to przetwarzać tylko podzbiór punktów z pliku lub plików wejściowych, bez konieczności wykonywania pośredniego etapu filtrowania lub generowania plików tymczasowych.

Dla tych, którzy potrzebują jedynie filtrowania, dostępny jest również osobny algorytm Filtruj, umożliwiający filtrowanie według zasięgu, wyrażenia lub połączenia obu tych kryteriów.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Nowy typ parametru dla atrybutu chmury punktów
Przydatny w algorytmach przetwarzania chmur punktów wykorzystujących atrybuty, takich jak eksportowanie określonych wartości atrybutów jako rastra czy filtrowanie chmur punktów.

W związku z tym wywołanie API `parameterAsFields` zostaje również oznaczone jako przestarzałe, a zamiast niego należy używać `parameterAsStrings` zarówno dla pól, jak i atrybutów chmur punktów.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Wyświetlanie wirtualnych chmur punktów (VPC) w widokach 3D
Wirtualne chmury punktów można renderować w widokach 3D. Aby zarządzać wydajnością, określa się próg dla podindeksu, dzięki któremu widok renderuje obiekt chmury punktów podzielony na fragmenty tylko wtedy, gdy jest to właściwe, a gdy kryteria progu nie są spełnione, renderuje zamiast niego obszar ograniczający danego podindeksu.

![obraz16](images/entries/ec9947c41a6b8caedcf2a72bf7b61ff4f2b8b04e.gif)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Wirtualne chmury punktów (VPC)
Dostępny jest nowy dostawca danych obsługujący pliki *wirtualnej chmury punktów* (VPC) utworzone za pomocą programu [pdal_wrench](https://github.com/PDAL/wrench) oraz narzędzia *Utwórz wirtualną chmurę punktów (VPC)* w ramach nowo wprowadzonego [natywnego dostawcy algorytmów przetwarzania chmur punktów](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

Plik VPC jest obsługiwany w QGIS jako pojedyncza warstwa i może zawierać dużą liczbę plików chmur punktów, których indeksy są wczytywane dopiero po dostatecznym przybliżeniu widoku mapy. Dla poszczególnych indeksów używany jest mechanizm renderowania zasięgu, dopóki ich zasięg mieści się w szerokości widoku mapy, a mechanizm renderowania zdefiniowany przez użytkownika jest używany dopiero po dalszym przybliżeniu.

Wirtualna chmura punktów to plik kontenera JSON z rozszerzeniem `.vpc`, odwołujący się do innych plików lub adresów URL, które zawierają właściwe dane chmury punktów. Jest to koncepcja podobna do wirtualnych rastrów (VRT) w GDAL. Zawartość JSON jest w istocie kolekcją ItemCollection interfejsu STAC API. Więcej szczegółów można znaleźć w [specyfikacji VPC](https://github.com/PDAL/wrench/blob/main/vpc-spec.md).

![obraz17](images/entries/ec51218d00c661a9fd68dbda499f13ab56974c6a.gif)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
## Układy wydruku
### Funkcja: Obsługa hiperłączy przy eksporcie etykiet z włączoną obsługą HTML
Etykiety QGIS zawierające treści HTML obsługują teraz osadzanie działających hiperłączy w odpowiednich formatach eksportu układów, takich jak PDF.

Tę funkcję sfinansował kanton Schaffhausen

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Obsługa filtrowania legend w układzie według wielu powiązanych elementów mapy
Ta zmiana pozwala filtrować legendy w układzie według wielu powiązanych map zamiast ograniczać filtrowanie do jednej powiązanej mapy. Odpowiada to sytuacji, gdy układ zawiera wiele map, być może w różnych skalach i przedstawiających różne zasięgi, a potrzebna jest jedna legenda obejmująca wszystkie symbole widoczne na wszystkich mapach.

Sposób obsługi zaprojektowano tak, aby nie zmieniać dotychczasowych metod pracy użytkowników: legendy nadal będą powiązane z jednym głównym elementem mapy. Ta mapa służy do określania skali (i innych właściwości zależnych od mapy), w której renderowane są symbole legendy. Zaznaczenie opcji \"Pokaż tylko elementy wewnątrz powiązanych map\" nadal będzie automatycznie filtrować legendę według zawartości głównych powiązanych map. Jednak obok pola wyboru \"Pokaż tylko elementy wewnątrz powiązanych map\" pojawił się nowy przycisk ustawień \"\...\", który pozwala użytkownikom wybrać także inne mapy z układu, uwzględniane przy określaniu widocznych elementów:

![obraz18](images/entries/3246252a68bf9e6ecbd8d54d20b477305ec8f79a.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wyrażenia
### Funkcja: Dodanie funkcji ltrim/rtrim
Umożliwia usuwanie spacji lub innych znaków tylko z początku lub końca ciągów znaków

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wektoryzacja
### Funkcja: Lista wartości pola w oknie dialogowym łączenia obiektów
Podczas łączenia obiektów użytkownicy mogą teraz wybierać z listy dostępnych wartości pochodzących z zaznaczonych obiektów, zamiast ręcznie wpisywać wartość pola.

![obraz19](images/entries/01bce8523b3c79ad48ae040c8a5d446c4aa338ae.webp)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
### Funkcja: Rozszerzone ustawienia typowych kątów w zaawansowanej digitalizacji
Ustawienia typowych kątów w zaawansowanej digitalizacji rozszerzono o następujące funkcje:
- Nowe typowe kąty: 0.1°, 0.5° i 1.0°
- Dodano nową opcję wyświetlania bieżącego typowego kąta w pływającym widżecie kontekstowym
- Nowe skróty klawiszowe \'N\' \'SHIFT+N\' umożliwiają przełączanie między kolejnymi ustawieniami typowych kątów

![obraz20](images/entries/7e402e89c5fb13d41c7e1e99d9fa13b51499c571.webp)

Tę funkcję sfinansowała firma ChartWorld International

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Ustawienia pływającego panelu i informacje o kącie kierunkowym w zaawansowanej digitalizacji
Nowe ustawienie konfiguracyjne narzędzia zaawansowanej digitalizacji pozwala użytkownikom włączać i wyłączać wyświetlanie \"pływającego\" menu kontekstowego, które podąża za kursorem podczas digitalizacji. Dodano też ustawienia umożliwiające umieszczanie dodatkowych informacji w pływającym panelu, takich jak kąt kierunkowy i azymut.

![obraz21](images/entries/1378170e362cd2b7f8ac14cbd5556b87ee593918.gif)

Tę funkcję sfinansowała firma ChartWorld International

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Tabela atrybutów
### Funkcja: Skrócenie czasu wczytywania tabel atrybutów z ukrytymi polami
Skrócono czas wczytywania tabeli atrybutów, gdy zawiera ona ukryte pola wirtualne oraz (w mniejszym stopniu) ukryte pola niewirtualne.

Tę funkcję sfinansowały QTIBIA Engineering i QCooperative.

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Zarządzanie danymi
### Funkcja: Możliwość kopiowania zakresu komórek z okna wyników SQL
Umożliwia zaznaczenie zakresu komórek do skopiowania do schowka. Wyniki są kopiowane zarówno jako zwykły tekst, jak i HTML, dzięki czemu można je łatwo wklejać jako tabele do arkuszy kalkulacyjnych i innych aplikacji

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zmienione zachowanie okna dialogowego nowego pola i obsługa aliasów
Podczas tworzenia nowych pól opcja \'Komentarz\' jest teraz widoczna tylko dla źródeł danych obsługujących edycję komentarzy (dzięki czemu QGIS nie odrzuca tych informacji bez powiadomienia).

Dodano również obsługę ustawiania aliasów pól w oknie dialogowym nowego pola oraz rozszerzono obsługę komentarzy i aliasów pól w obsługiwanych formatach OGR.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie wartości DistanceUnit dla cali
Cale są teraz dostępne w QGIS jako jednostki mapy.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wybór reguły podziału rekordów w oknie dialogowym formularza
W oknie dialogowym właściwości warstwy, w ustawieniach formularza, dostępna jest nowa opcja wyboru \"reguły podziału pola\". Pozwala ona użytkownikom łatwo sprawdzić bieżącą regułę podziału pola i zmienić ją w razie potrzeby.

Udostępniono następujące reguły:
- duplikuj wartości
- usuń wartości
- użyj wartości domyślnej
- użyj proporcji geometrii

![obraz22](images/entries/f53e5c49ba0c25415b7a5bd163cb94a1ab72ebcd.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Formularze i widżety
### Funkcja: Dodanie kontroli nad rozciąganiem widżetów formularza atrybutów w poziomie / pionie
Ta funkcja udostępnia dwa nowe ustawienia \"rozmiaru\" widżetów formularza edycji, pozwalające kontrolować współczynniki rozciągania widżetu w poziomie i pionie. Ustawiając rozciąganie w poziomie lub pionie, użytkownicy mogą kontrolować proporcje, w jakich widżety edycji zmieniają rozmiar podczas zmiany rozmiaru formularza atrybutów.

Na przykład użytkownik może ustawić wyższą wartość rozciągania w poziomie dla widżetów, które powinny \"zajmować\" więcej dostępnego miejsca w poziomie, choćby tych, w których spodziewane są dłuższe wartości. Podobnie ustawienie rozciągania w pionie (dostępne dla wybranych typów widżetów) pozwala kontrolować, jak widżety powiększają się w pionie względem okna dialogowego formularza podczas zmiany jego rozmiaru.

Łącznie ustawienia te dają użytkownikom większą kontrolę nad dokładnym układem i rozmiarami formularzy atrybutów.

Domyślnie wartości rozciągania są ustawione na \"Domyślne\", co odpowiada zachowaniu w poprzednich wersjach QGIS.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie nowego typu kontenera formularza atrybutów \"Wiersz\"
Ten kontener zawsze rozmieszcza widżety potomne w poziomym wierszu, w którym liczba kolumn jest automatycznie określana na podstawie liczby widżetów potomnych.

Przydaje się do tworzenia zwartych formularzy, w których nie marnuje się miejsca przez przydzielanie nadmiernej szerokości widżetom, których oczekiwane wartości będą zawsze krótkie.

Na przykład utworzenie 3 wierszy zawierających odpowiednio 3, 2, 1 widżetów potomnych daje następujący układ:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [...............................]
    
Bez możliwości użycia kontenerów wierszy wszystkie poziome wiersze będą miały taką samą liczbę kolumn, np.:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [...] Attr 5: [...] Attr 6: [...]
    
(pozostawiając zbyt mało miejsca w poziomie na atrybuty 4-6) lub

    Attr 1: [..........] Attr 2: [..........]
    Attr 2: [..........] Attr 3: [..........]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [..........]
    
(co powoduje marnowanie miejsca w poziomie obok atrybutu 6 i zajmowanie miejsca w pionie przez dodatkowy wiersz)

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Processing
### Funkcja: Algorytm pobierania kafelków wektorowych
Dodano nowy algorytm przetwarzania, który umożliwia pobieranie kafelków wektorowych ze zdalnego serwera. Funkcjonalność ta obejmuje obsługę kafelków wektorowych w parametrze warstwy mapy, a także nowy parametr docelowy kafelków wektorowych dla algorytmów przetwarzania. Wynikowe pliki w formacie MBTiles mogą być również automatycznie dodawane do widoku mapy po zakończeniu przetwarzania.

Tę funkcję sfinansowało [Mergin Maps](https://merginmaps.com/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Możliwość konfiguracji kolejności wyników tworzonych przez model
Do menu projektowania modelu dodano nową akcję \"Zmień kolejność warstw wynikowych\", która umożliwia twórcom modeli ustalenie kolejności, w jakiej wyniki ich modeli muszą być wczytywane do projektu. Dzięki temu twórca modelu może zapewnić logiczną kolejność warstw w widoku mapy po uruchomieniu modelu, na przykład umieścić wynikową warstwę wektorową nad wynikową warstwą rastrową lub warstwę punktową nad warstwą poligonową.

Twórca modelu może również ustawić dla wyników opcjonalną \"Nazwę grupy\", aby automatycznie grupować je w drzewie warstw w nowej grupie o podanej nazwie lub dodawać je do istniejącej grupy.

![obraz23](images/entries/a898507ce882d4e757064429471307a3cdd0e0e9.webp)

Tę funkcję sfinansowała [niemiecka grupa użytkowników QGIS](https://qgis.de/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Algorytm tworzenia plików COPC dla wejściowych chmur punktów
Nowy algorytm dodaje do dostawcy PDAL opcję \"Utwórz COPC\", służącą do generowania chmur punktów zoptymalizowanych pod kątem chmury obliczeniowej (Cloud Optimized Point Clouds). Algorytm tworzy plik COPC dla każdego wejściowego pliku chmury punktów i może być przydatny do indeksowania plików przed ich użyciem w QGIS lub podczas tworzenia VPC.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dodanie narzędzia odwracania zaznaczenia w narzędziu przetwarzania „Przekształć pola”
W interfejsie zarządzania polami narzędzia przetwarzania „Przekształć pola” dodano nowy przycisk, który pozwala użytkownikom odwrócić zaznaczenie. Umożliwia to sprawniejsze zarządzanie polami, na przykład ich zbiorcze usuwanie.

Tę funkcję dodano podczas [spotkania współtwórców QGIS 2023, s-hertogenbosch](https://github.com/qgis/QGIS/wiki/25th-Contributor-Meeting-in-'s-Hertogenbosch)

![obraz24](images/entries/ab43192e1204465860a221e323f478d9a1e8d2f6.gif)

Tę funkcję sfinansowała firma [camptocamp](https://camptocamp.com)

Tę funkcję opracował [Ismail Sunni](https://github.com/ismailsunni)
### Funkcja: Obsługa komentarzy i aliasów pól w algorytmach przetwarzania
Dodano obsługę komentarzy i aliasów pól w algorytmach przetwarzania \"Dodaj pole do tabeli atrybutów\" i \"Przekształć pola\". Ponadto komentarze i aliasy pól, jeśli istnieją, są kopiowane z warstw źródłowych do warstw docelowych.

Jeśli warstwy wyjściowe nie obsługują komentarzy/ aliasów, w dzienniku przetwarzania wyświetlane są zrozumiałe ostrzeżenia informujące użytkowników o tym ograniczeniu.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Algorytm tworzenia wirtualnej chmury punktów (VPC)
Nowy algorytm pozwala użytkownikowi tworzyć pliki [wirtualnej chmury punktów (VPC)](https://github.com/PDAL/wrench/blob/main/vpc-spec.md), które odwołują się do wielu istniejących zestawów danych chmur punktów. Umożliwia to wizualizację i przetwarzanie wielu plików chmur punktów jako jednej warstwy w QGIS.

W algorytmie przetwarzania \"Utwórz VPC\" dostępne są dodatkowe ustawienia, które umożliwiają wykonywanie następujących czynności podczas tworzenia wirtualnych chmur punktów:
- obliczanie statystyk na podstawie danych wejściowych
- wyznaczanie dokładnych granic na podstawie danych wejściowych
- utworzenie przeglądowej chmury punktów

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Zarządzanie wątkami w ustawieniach algorytmu
Dodano przydatne ustawienie środowiska pozwalające określić liczbę wątków, z których powinien korzystać algorytm obsługujący wiele rdzeni, taki jak TauDEM lub PDAL.

Tę funkcjonalność zastosowano w algorytmach PDAL i TileXYZ.

![obraz25](images/entries/d5a70cd3ed4a01b2e51381907b92b05256e13cc2.webp)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Możliwość czasowej zmiany katalogu tymczasowego w panelu ustawień algorytmu
Poszczególne algorytmy przetwarzania mogą teraz zawierać ustawienie środowiska umożliwiające wskazanie własnego katalogu tymczasowego, który zastępuje skonfigurowaną ścieżkę plików tymczasowych. Jest to przydatne, gdy dane narzędzie może zajmować dużo miejsca na dysku na pliki tymczasowe i wymagana jest wydzielona lokalizacja lub dysk roboczy, albo gdy dana operacja wymaga większej wydajności oferowanej przez określony dysk lub ścieżkę.

![obraz26](images/entries/e36dd209990541e93fdf7a3170596fe0f81ec920.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość zastępowania domyślnych ustawień kontekstu przetwarzania w oknie dialogowym przetwarzania
Do przycisku Zaawansowane w interfejsie algorytmów przetwarzania dodano nową akcję \"Ustawienia algorytmu\". Jej wybranie wyświetla panel, w którym użytkownicy mogą zmieniać ogólne ustawienia przetwarzania obowiązujące dla **konkretnego uruchomienia** algorytmu. Panel ten ma umożliwiać użytkownikowi doraźne zastępowanie globalnych ustawień przetwarzania bez konieczności zmiany zwykle używanych ustawień domyślnych.

Obejmuje ustawienia dotyczące:
- obsługi nieprawidłowych geometrii (w przeciwieństwie do istniejącej możliwości zastąpienia tego ustawienia dla pojedynczego parametru, wybrana tutaj metoda obsługi będzie stosowana do WSZYSTKICH wejść algorytmu)
- jednostka odległości i jednostki powierzchni używane do pomiarów odległości/powierzchni

![obraz27](images/entries/2039528616fa5e39d98dd01dc43899db654d3a45.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodatkowe parametry algorytmu gdal2xyz
Algorytm przetwarzania gdal2xyz dostawcy GDAL zawiera teraz parametry `skipnodata`, `src` i `dstnodata`.

Tę funkcję opracował [Luke Pinner](https://github.com/lpinner)
### Funkcja: Dodanie opcji \"Zachowaj rozłączne wyniki osobno\" do algorytmu buforowania
Po zaznaczeniu tej opcji wszystkie rozłączne części w wynikach buforowania będą zapisywane jako osobne obiekty jednoczęściowe. To ustawienie ma udostępniać funkcjonalność podobną do tej dostępnej w algorytmie \'agreguj\'.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość ustawiania wyrażeń filtrujących dla źródeł wektorowych
Ta zmiana dodaje nową opcję \"filtr obiektów\" obok istniejących ustawień limitu obiektów i obsługi nieprawidłowej geometrii, dostępnych dla wszystkich wektorowych danych wejściowych warstw przetwarzania.

Pozwala użytkownikom wprowadzić wyrażenie, które dynamicznie wybiera podzbiór warstwy podczas uruchamiania narzędzia, bez konieczności ustawiania filtrów warstwy lub tworzenia jej podzbiorów w osobnych krokach.

![obraz28](images/entries/032c4a9555a7debad18a2fd8fb4b84a09e94eb3b.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa obrazów w formacie \*.HEIC w algorytmie przetwarzania \"Importuj zdjęcia\"
Algorytm Importuj zdjęcia umożliwia teraz importowanie obrazów `*.heic` dzięki obsłudze obrazów HEIF w bibliotece GDAL.

Tę funkcję opracował [Chris Shucksmith](https://github.com/shuckc)
## Opcje projektu i programu
### Funkcja: Aktualizacje edytora ustawień
Interfejs edytorów ustawień został gruntownie przebudowany, a w interfejsie ustawień zaawansowanych wprowadzono następujące zmiany widoczne dla użytkownika:
- Możliwość wyboru starego lub nowego widżetu ustawień i zapamiętywanie tego wyboru
- \"Ukryte\" ustawienie pozwala pominąć ostrzeżenie przed wyświetleniem drzewa ustawień
- Ustawienia mają przeznaczone do ich edycji kontrolki (pole liczbowe ze strzałkami, pole wyboru, przycisk wyboru koloru itp.)
- Zmiany ustawień są teraz wprowadzane dopiero po naciśnięciu przycisku Zastosuj
- Bieżące ustawienia są wyświetlane kursywą, natomiast ustawienia, do których zostaną zastosowane zmiany, są wyświetlane na czerwono

Ponadto w API ustawień wprowadzono istotne zmiany, w tym:
- Usunięcie klasy QgsSettingsEntryByValue i korzystanie wyłącznie z wariantu działającego przez referencję
- Nazwę starego widżetu QgsSettingsTreeWidget zmieniono na QgsSettingsTreeWidgetOld (w aplikacji)

Wprowadzono następujące nowe klasy API:
- QgsSettingsTreeWidget i QgsSettingsTreeModel: widżet drzewa + model do wyświetlania i edycji ustawień
- QgsSettingsEditorWidgetWrapper (czysto wirtualna): bazowa klasa opakowująca do tworzenia i obsługi widżetu edytora ustawienia
- QgsSettingsEditorWidgetWrapperTemplate (czysto wirtualna): klasa bazowa dla klasy opakowującej ustawienia zadeklarowane w API C++ (z użyciem typowanych metod)
- Klasy edytorów ustawień: QgsSettingsStringEditorWidgetWrapper itd.
- QgsSettingsEditorWidgetRegistry: rejestr klas opakowujących edytory ustawień

![obraz29](images/entries/36a2db1e6a9448a1bdd4699bbeaa79057e912535.webp)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
### Funkcja: Wybór profilu użytkownika
W poprzednich wersjach QGIS przy zamykaniu QGIS Desktop bieżący profil był zapisywany w pliku konfiguracyjnym profiles.ini, więc profilem domyślnym był profil używany w ostatniej zamkniętej instancji QGIS.

Nowa funkcja zasad wyboru profilu pozwala użytkownikom określić sposób definiowania profili domyślnych zgodnie z jedną z trzech poniższych opcji:
- Ostatni profil: Dotychczasowy tryb, zachowujący działanie poprzednich wersji. Przy otwieraniu nowej instancji QGIS używany jest ostatnio zamknięty profil.
- Profil domyślny: Ręcznie wskaż spośród istniejących profili profil domyślny, który będzie zawsze używany domyślnie (bez używania flagi wiersza poleceń ani wybierania profilu w interfejsie QGIS)
- Pozwól użytkownikowi wybrać przy uruchamianiu

Gdy wybrana jest opcja \"Pozwól użytkownikowi wybrać\" i istnieją co najmniej 2 profile, przed ekranem powitalnym wyświetlane jest okno dialogowe, w którym użytkownik może wybrać profil do użycia lub utworzyć nowy profil, który zostanie automatycznie wczytany.

Niezależnie od wybranej zasady, jeśli istnieje tylko jeden profil, zostanie on użyty, a jeśli nie istnieje żaden, zostanie utworzony i użyty profil domyślny.

Dostępne są również ikony profili użytkownika, które pozwalają użytkownikom wizualnie odróżniać aktywne profile.

![obraz30](images/entries/ac274c8186837f23d80df6142030a416efcdcb1e.webp)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Wykresy profili
### Nowość: Wybór jednostki odległości dla profili wysokościowych
Użytkownicy mogą teraz wybierać spośród dostępnych jednostek odległości, zastępując jednostki domyślne (jednostki mapy w układzie współrzędnych widoku) zarówno w interaktywnych profilach wysokościowych (za pomocą przycisku ustawień na pasku narzędzi), jak i w profilach wysokościowych w układach.

W profilach w układach dostępna jest dodatkowa opcja określająca, gdzie mają być umieszczane przyrostki jednostek odległości. Wyświetlaniem przyrostków jednostek można zarządzać za pomocą następujących ustawień:
- ukryj przyrostki
- wyświetl dla wszystkich wartości
- wyświetl dla pierwszej wartości
- wyświetl dla ostatniej wartości
- wyświetlaj zarówno dla pierwszej, jak i ostatniej wartości.

Należy pamiętać, że obecnie nie można udostępnić wyboru jednostek dla osi pionowej, ponieważ jest ona obecnie bezwymiarowa. Będzie to wymagało opracowania obsługi pionowych układów współrzędnych w QGIS zgodnie z opisem w [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267).

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Eksport profili wysokościowych
Do paska narzędzi profilu wysokościowego dodano nowy element zawierający różne ustawienia eksportu profili wysokościowych.

Wykresy profili można teraz eksportować jako:
- Obiekty 3D: eksportuje linię profilu jako przekroje 3D, z wartościami z pobranymi z przekrojów wysokościowych
- Profil 2D: eksportuje profil jako wykres wysokości w funkcji odległości (tj. tak, jak jest on wyświetlany w widżecie profilu wysokościowego)
- Tabela odległości i wysokości: eksportuje próbki wartości odległości i wysokości jako tabelę

Wyniki można zapisać jako pliki DXF, pliki CSV lub w dowolnym ze standardowych formatów wektorowych danych przestrzennych obsługujących zapis, takich jak Shapefile czy GeoPackage.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Dodawanie warstw do profili wysokościowych
1. Do panelu profilu wysokościowego dodano osobny przycisk \"Dodaj warstwy\". Ułatwia on dodawanie nowych warstw do wykresu — po jego kliknięciu wyświetla się przefiltrowana lista warstw, które można dodać do wykresu, ale których obecnie na nim nie ma (tj. obejmuje ona wszystkie warstwy rastrowe projektu, które nie są oznaczone jako zawierające dane wysokościowe). Wybrane warstwy zostaną automatycznie oznaczone jako zawierające dane wysokościowe i natychmiast dodane do wykresu.
2. Warstwy można teraz dodawać do wykresów wysokościowych metodą przeciągnij i upuść z drzewa warstw. Niestety, ze względu na ograniczenia używanej biblioteki użytkownicy będą musieli przytrzymywać klawisz \"Ctrl\" podczas przeciągania, aby wymusić kopiowanie.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Dodanie trybu \"Wypełnij powyżej\" do rysowania przekroju wysokościowego
Nowy tryb rysowania wykresów przekroju z wypełnieniem powyżej zawiera również dodatkowe ustawienia ograniczające zakresy wysokości wypełniane w trybach \"Wypełnij powyżej\" i \"Wypełnij poniżej\" dla warstwy.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Dodanie opcji blokowania skali poziomej/ pionowej tak, aby obie były jednakowe
Po włączeniu tej opcji skale pozioma i pionowa są zawsze równe. Na przykład nachylenie 45 stopni będzie zawsze widoczne na przekroju jako nachylenie 45 stopni.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na przetwarzanie chmur punktów i usprawnienia obsługi danych 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Sensory
### Nowość: Infrastruktura obsługi czujników w rdzeniu
Infrastruktura obsługi czujników w rdzeniu udostępnia rejestr typów czujników, menedżer czujników oraz trzy proste typy czujników oparte na QIODevice:
- Gniazdo TCP
- Gniazdo UDP
- Port szeregowy

Do instancji projektów dołączony jest menedżer czujników, który umożliwia użytkownikom rejestrowanie czujników w plikach projektów. W przeciwieństwie do innych źródeł danych wejściowych, takich jak urządzenie pozycjonujące, czujniki uznaje się za źródła danych znacznie ściślej związane z konkretnym projektem. Dużą zaletą powiązania czujników z projektem jest to, że znacznie łatwiej je przenosić i udostępniać innym użytkownikom.

W zakresie projektu dodano nową funkcję `sensor_data()`, dostępną w wyrażeniach, która zwraca ostatnio zarejestrowane wartości danych z czujnika o określonej nazwie. Opcjonalny parametr czasu ważności (w milisekundach) pozwala tworzyć wyrażenia odrzucające wartość z czujnika, jeśli jest starsza niż podany czas ważności.

![obraz31](images/entries/79f13eef3f01b425e4523a9dd9b0922a97712d4f.gif)

Tę funkcję sfinansowała firma [Sevenson Environmental Services](https://sevenson.com/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Rejestr GUI czujników i widżety konfiguracji
Udostępniono widżety konfiguracji dla czujników typu TCP, UDP i port szeregowy, które pozwolą użytkownikom konfigurować, dodawać i usuwać czujniki w panelu czujników w oknie dialogowym właściwości projektu.

Implementacja obejmuje rejestr GUI czujników, który ułatwia tworzenie dodatkowych czujników w Pythonie i udostępnianie ich jako wtyczek.

![obraz32](images/entries/59e82c99ec67a2bd1778543c7fa649a02e5fcf70.webp)

Tę funkcję sfinansowała firma [Sevenson Environmental Services](https://sevenson.com/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Panel ustawień czujników w oknie dialogowym właściwości projektu
Udostępniono widżet tabeli czujników, który wyświetla czujniki zarejestrowane w projekcie wraz z akcjami umożliwiającymi łączenie się z czujnikami i rozłączanie z nimi. Tabela jest dostępna w nowym panelu czujników w oknie dialogowym właściwości projektu.

![obraz33](images/entries/e797ad206e4fbb63387d98411d8e08c6a6fe0f47.webp)

Tę funkcję sfinansowała firma [Sevenson Environmental Services](https://sevenson.com/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Przeglądarka
### Funkcja: Ustawianie komentarzy pól w przeglądarce
Jeśli dostawcy danych to obsługują, nowa akcja w menu kontekstowym pól w przeglądarce pozwala użytkownikom ustawiać/zmieniać komentarze pól w źródle danych.

Obecnie funkcja jest obsługiwana dla formatów OGR umożliwiających dodawanie komentarzy do pól, takich jak GPKG, ESRI File Geodatabase, NetCDF czy Geoparquet, a także dla źródeł danych PostgreSQL.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ustawianie aliasów pól w przeglądarce
Jeśli dostawcy danych to obsługują, nowe działanie w menu kontekstowym pól w panelu Przeglądarka pozwala użytkownikom ustawić/zmienić alias pola w źródle danych.

Obecnie obsługiwane są formaty OGR umożliwiające zapisywanie komentarzy do pól, takie jak GPKG, ESRI File Geodatabase, NetCDF lub Geoparquet.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Źródła danych
### Funkcja: Wczytywanie warstw w równoległych wątkach podczas otwierania projektu
QGIS wczytuje teraz obsługiwane warstwy równolegle podczas wczytywania projektu, co znacznie skraca czas wczytywania projektu w niektórych przypadkach, na przykład gdy projekt zawiera wiele warstw zdalnych.

Aby wczytać warstwę w równoległym wątku roboczym, dostawca danych warstwy musi obsługiwać wczytywanie równoległe (obecnie dostawcy GDAL i PostgreSQL).

Nowe ustawienie zaawansowane pozwala w razie potrzeby wyłączyć to zachowanie.

![obraz34](images/entries/809438ef5d3fd9f3574891be96131f9d113562d9.webp)

Tę funkcję sfinansowała firma [KoBold Metals](https://www.koboldmetals.com/)

Tę funkcję opracował [Vincent Cloarec](https://github.com/vcloarec)
### Funkcja: Filtrowanie po stronie serwera z wykorzystaniem części 1 lub części 3
Dostawcę danych WFS/ OGC API dla obiektów (OAPIF) rozszerzono o obsługę zaawansowanych kryteriów filtrowania zgodnych z otwartymi standardami.

Nowe funkcje obejmują:
- Obsługa filtrowania według właściwości obiektów (OGC API Features część 1 - /rec/core/fc-filters). Wykorzystuje ona punkt końcowy /api do pobrania listy elementów, o które można odpytywać.
- Obsługa filtrowania na podstawie OGC API Features część 3 - CQL2-text
- Przekazywanie wybranego układu współrzędnych do interfejsu kreatora zapytań
- Implementacja tłumaczenia wyrażenia getFeature()

Aby zapewnić zgodność z CQL2text, implementacja `/conformance` na serwerze musi deklarować co najmniej następujące dane:
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/filter>
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/features-filter>
- <http://www.opengis.net/spec/cql2/1.0/conf/cql2-text>
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-cql2>

Do punktu końcowego `/collections/{collid}/queryables` wysyłane jest żądanie pobrania właściwości, których można używać w zapytaniach.

Dodatkowe klasy zgodności dla zaawansowanego filtrowania obejmują następujące pozycje:
- <http://www.opengis.net/spec/cql2/1.0/conf/advanced-comparison-operators>: dla IN, BETWEEN, LIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/case-insensitive-comparison>: dla ILIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-spatial-operators>: dla `intersects(geomcolumn, geomFromWkt('POINT(x y)'))` i `bbox_intersects(geomcolumn, geomFromWkt('WKT LITERAL'))`

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Udostępnienie opcji wczytywania źródeł kafelków wektorowych z plików w Menedżerze źródeł danych
Zakładka Kafelki wektorowe zawiera teraz opcje wyboru \"Usługa\" (dotychczasowy sposób dodawania kafelków wektorowych ze źródeł internetowych, oparty na połączeniach) lub \"Plik\" (nowa opcja umożliwiająca bezpośrednie dodawanie źródła danych z plików kafelków wektorowych VTPK lub MBTiles).

![obraz35](images/entries/d882e2a88732692f8701f27c17fa60c6f376a29e.gif)

Tę funkcję sfinansował Landesamt für Vermessung und Geoinformation w Feldkirch w Austrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodatkowe właściwości kafelków wektorowych kontrolowane przez użytkownika
Źródła danych kafelków wektorowych obsługują teraz definiowane przez użytkownika ustawienia krycia warstwy i trybów mieszania.

Ponadto dodano standardowe zakładki \"Źródło\" i \"Renderowanie\" do okna dialogowego właściwości warstwy kafelków wektorowych. Zakładka Renderowanie zawiera ustawienia widoczności warstwy zależnej od skali (tak jak w przypadku innych typów warstw), a zakładka Źródło zawiera nazwę warstwy, ustawienie nadpisania układu współrzędnych oraz ustawienia źródła właściwe dla danego dostawcy.

Widżety źródła są dostępne również dla dostawców kafelków wektorowych VTPK i MBTiles, umożliwiając zmianę ścieżki do źródłowego pliku vtpk/mbtiles.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Naprawa obsługi warstw kafelków wektorowych vtpk/mbtile z niedostępnym źródłem, wyświetlanie plików vtpk w przeglądarce
Warstwy kafelków wektorowych udostępniają teraz wszystkie wymagane elementy API do obsługi i wykrywania warstw z niedostępnym źródłem, dzięki czemu zachowują się tak samo jak inne typy warstw. Ponadto dzięki wdrożeniu nowoczesnych interfejsów API metadanych dostawcy dla dostawcy VTPK zapewniamy wyświetlanie plików VTPK w panelu przeglądarki, co ułatwia ich znajdowanie.

Tę funkcję sfinansował Landesamt für Vermessung und Geoinformation w Feldkirch w Austrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funkcja: Ustawienia formatu PDF dla żądania WMS GetPrint
Parametru `FORMAT_OPTIONS` w QGIS Server można teraz używać również do przekazywania ustawień formatu PDF do żądania WMS GetPrint. Pozwala to na większą kontrolę w żądaniach GetPrint podczas generowania plików GeoPDF, na przykład nad ustawieniami georeferencji lub uproszczenia geometrii.

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Konfigurowalny rozmiar pamięci podręcznej dokumentów możliwości usługi
Rozmiar pamięci podręcznej żądań GetCapabilities w QGIS Server można teraz skonfigurować za pomocą parametru `QGIS_SERVER_CAPABILITIES_CACHE_SIZE`, który przyjmuje liczbę całkowitą określającą liczbę żądań przechowywanych w pamięci podręcznej. Gdy wszystkie miejsca są zajęte i dokument zostaje usunięty z pamięci podręcznej, w dzienniku zapisywany jest komunikat \"Usunięto dokument możliwości usługi WMS z pamięci podręcznej\".

Tę funkcję opracował [Jürgen Fischer](https://github.com/jef-n)
### Funkcja: Dodawanie nazwy wyświetlanej w odpowiedzi GetFeatureInfo
Nowy parametr `WITH_DISPLAY_NAME` w razie potrzeby doda nazwę wyświetlaną w odpowiedzi `GetFeatureInfo`, podobnie jak istniejący parametr `WITH_MAPTIP`.

Tę funkcję sfinansowała firma [3liz.com](https://3liz.com)

Tę funkcję opracował [Étienne Trimaille](https://github.com/Gustry)
### Funkcja: OGC API - Features: dodanie pełnego stronicowania na stronie HTML elementów kolekcji
Aby ułatwić przeglądanie obiektów i udostępnić więcej informacji, wdrożono i dodano do szablonu HTML następujące elementy:
- pełne stronicowanie, które zawsze wyświetla łączną liczbę stron
- liczba elementów na stronie ustawiana za pomocą listy rozwijanej
- liczba pasujących elementów
- liczba zwróconych elementów
- elementy sterujące liczbą elementów na stronie i stronicowaniem dostępne także na dole strony

![obraz36](images/entries/2fc23a3a7f310ae6cc53ae4ff676c5a96eb8c34a.webp)

Tę funkcję opracował [Björn Hinkeldey](https://github.com/pathmapper)
## Programowalność
### Funkcja: ulepszenia pomocy w konsoli Pythona
Do konsoli Pythona dodano specjalne polecenie `?`, które wyświetla przydatny komunikat pomocy, identyfikuje niektóre kluczowe zmienne i udostępnia funkcje pomocnicze ułatwiające pracę programistom w QGIS Desktop.

Funkcje pomocnicze `_pyqgis` i `_api` przyjmują parametr (instancję lub klasę) i wyświetlają odpowiednią stronę obiektu z dokumentacji QGIS lub Qt.

![obraz37](images/entries/5eae659a4df942e04095e38fa5256e7c1436ae39.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Uruchamianie poleceń powłoki z konsoli Pythona
Konsola Pythona w QGIS naśladuje zachowanie IPythona przy uruchamianiu poleceń systemowych.
- Uruchom dowolne polecenie działające w wierszu poleceń, używając składni `!<cmd>`. Konsola uruchomi podproces i przekaże jego dane wyjściowe do obszaru wyjściowego konsoli Pythona.
- Podczas działania podprocesu obszar wejściowy konsoli Pythona przełącza się w tryb STDIN i przekazuje wprowadzane znaki do procesu potomnego. Umożliwia to wysłanie potwierdzenia, gdy program potomny o nie poprosi.
- Zapewnia to łatwy dostęp do poleceń takich jak pip, ułatwiając instalowanie i usuwanie zależności bezpośrednio w kontekście projektu QGIS
- Gdy konsola jest w trybie STDIN, naciśnięcie Ctrl+C wymusi zakończenie podprocesu.
- Przypisz wynik polecenia do zmiennej, używając składni `var = !cmd`

![obraz38](images/entries/6f4da5dd9d63b6c8e0914c4ad4e7e79ccdfea109.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Akcja ponownego formatowania kodu w edytorach kodu
Do edytora konsoli Pythona dodano akcję \"formatuj kod\", która umożliwia automatyczną analizę statyczną/ formatowanie kodu w czytelnej postaci, zgodnie z możliwościami współczesnych edytorów kodu.

Dodatkowe ustawienia konfiguracyjne tej akcji obejmują:
- Formatuj przy zapisie: po włączeniu tej opcji formatowanie jest stosowane tuż przed zapisaniem skryptu
- Sortuj importy: sortuj instrukcje importu za pomocą isort
- Maksymalna długość linii: określa sposób zawijania linii przez narzędzie formatujące oraz ustawienie linijki edytora

Ustawienia formatowania umożliwiają wybór między narzędziami do lintowania autopep8 i black oraz udostępniają następujące dodatkowe ustawienia:
- Poziom (tylko autopep8) Zobacz [Poziom agresywności autopep8](https://pypi.org/project/autopep8/#more-advanced-usage)
- Ujednolić cudzysłowy (tylko black): zastąp wszystkie apostrofy proste podwójnymi cudzysłowami, jeśli to możliwe

Sortowanie odbywa się za pomocą isort, co umożliwia sortowanie instrukcji importu w trzech różnych grupach:
- importy z biblioteki standardowej (re, os, sys, json, \...)
- moduły zewnętrzne (PyQt5, pandas, dateutil, \...)
- moduły własne (qgis, processing, \...)

Operacje te ułatwią spójne tworzenie oprogramowania zgodnie z najlepszymi praktykami branżowymi oraz poprawią jakość, spójność i czytelność kodu, a także efektywność pracy (zwłaszcza w połączeniu z systemami kontroli wersji).

![obraz39](images/entries/4d955fb378b92e625bbfbd84e720d680fecbd063.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Przełączanie konsoli Pythona na całe okno główne
Dodano taki sam przycisk przełączania jak w widokach map 3D i tabelach atrybutów, aby bardzo łatwo można było przełączyć konsolę Pythona na całe okno główne lub z powrotem do postaci zadokowanego widżetu.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Ponowne formatowanie kodu HTML w edytorach kodu
Edytory korzystające z klasy `QgsCodeEditorHTML` będą mogły używać funkcji ponownego formatowania kodu, aby czytelnie formatować dane HTML w QGIS. Należy pamiętać, że funkcja ta będzie wymagała zainstalowania bibliotek BeautifulSoup4 lub lxml w środowisku Pythona do przetwarzania danych XML/ HTML.

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Identyfikatory GeoJSON są obsługiwane w bardzo ograniczonym zakresie (obsługiwany jest tylko odczyt identyfikatorów tekstowych) | [#53214](https://github.com/qgis/QGIS/issues/53214) | Tylko analiza - naprawa poza zakresem | niezgłoszone - \[porządki\] QgsOgrFeatureIterator(): usuń (miejmy nadzieję!) zbędny kod w przypadku użycia ciągu filtrującego |
| Wyciek pamięci przy \"Sortuj według\" | [#53198](https://github.com/qgis/QGIS/issues/53198) | [PR #53266](https://github.com/qgis/QGIS/pull/53266) | N/A |
| Przeglądarka działa bardzo wolno podczas otwierania katalogu zawierającego kilka baz GDB | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53267](https://github.com/qgis/QGIS/pull/53267) | Nie kompiluje się dla armv7 w openSUSE Tumbleweed |
| Dodaj .pgwx jako możliwy typ pliku georeferencji dla plików png z georeferencją | [#53125](https://github.com/qgis/QGIS/issues/53125) | [GDAL PR 7864](https://github.com/OSGeo/gdal/pull/7864) | Nie dotyczy - poprawka w GDAL |
| Błąd asercji podczas filtrowania warstwy GeoParquet | [#53301](https://github.com/qgis/QGIS/issues/53301) | [GDAL PR 7882](https://github.com/OSGeo/gdal/pull/7882) | Nie dotyczy - poprawka w GDAL |
| Podane parametry URL nie są zachowywane dla połączenia WFS OGC API - Features | [#49154](https://github.com/qgis/QGIS/issues/49154) | próbowano odtworzyć - zbyt skomplikowane | Nieprawidłowo utworzona domena pola |
| Nieprawidłowo utworzona domena pola | [#52318](https://github.com/qgis/QGIS/issues/52318) | [PR #53314](https://github.com/qgis/QGIS/pull/53314) | [PR #53349](https://github.com/qgis/QGIS/pull/53349) |
| Dłuższy czas otwierania pliku GPKG w nowszych wersjach | [#53525](https://github.com/qgis/QGIS/issues/53525) | [PR #53566](https://github.com/qgis/QGIS/pull/53566) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Sandro Santilliego (strk)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Problem z wyświetlaniem prostopadłych znaczników na odsuniętej linii w QGIS | [#53165](https://github.com/qgis/QGIS/issues/53165) | [PR #53234](https://github.com/qgis/QGIS/pull/53234) | [PR #53308](https://github.com/qgis/QGIS/pull/53308) |
| dziwne działanie algorytmu bufora jednostronnego | [#52795](https://github.com/qgis/QGIS/issues/52795) | [geos PR 912](https://github.com/libgeos/geos/pull/912) | Nie dotyczy - poprawka w GEOS |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Sandro Santilli (strk)](http://strk.kbt.io/)
### Funkcja: Poprawki błędów autorstwa Alessandro Pasottiego (itOpen / qcooperative)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Wyrażenie filtra legendy ma niepełny kontekst | [#53229](https://github.com/qgis/QGIS/issues/53229) | [PR #53296](https://github.com/qgis/QGIS/pull/53296) | w kolejce |
| Linia wyświetla się z przesunięciem w układzie współrzędnych 3857 podczas korzystania z narzędzia wierzchołków przy włączonej opcji \"Przytnij obiekty do zasięgu widoku mapy\" | [#45200](https://github.com/qgis/QGIS/issues/45200) | [PR #53384](https://github.com/qgis/QGIS/pull/53384) | w kolejce |
| Usługa WMTS QGIS Server zwraca nieprawidłowy WGS84BoundingBox dla warstwy | [#53213](https://github.com/qgis/QGIS/issues/53213) | nie można odtworzyć | Formularz (losowo) nie wyświetla wartości, chyba że zostanie włączony \"Tryb edycji\" |
| OGC API Features ignoruje nagłówek \"X-Qgis-Service-Url\" | [#53367](https://github.com/qgis/QGIS/issues/53367) | nie zostanie naprawione | Stały rozmiar legendy nie jest uwzględniany podczas eksportowania układu |
| Przyciąganie do losowych wierzchołków po podziale obiektów | [#53040](https://github.com/qgis/QGIS/issues/53040) | nie można odtworzyć | Przy kartograficznym rozmieszczaniu etykiet z ustawieniem \"Odległość odsunięcia: od granic symbolu\" widoczne jest przesunięcie dla obiektów o geometrii wielopunktowej |
| Warstwy renderowane jako grupa zdają się pomijać opcję \"Zablokuj warstwy\" w moim projektancie wydruków. | [#53379](https://github.com/qgis/QGIS/issues/53379) | [PR #53428](https://github.com/qgis/QGIS/pull/53428) | w kolejce, ale PR nadal nie został sprawdzony |
| Projektant układu mapy - wyrażenie elementu legendy nie jest poprawnie wyświetlane | [#53244](https://github.com/qgis/QGIS/issues/53244) | [PR #53434](https://github.com/qgis/QGIS/pull/53434) | nie warto, nie jest krytyczne |
| parametr opacities nie jest stosowany do etykiet w żądaniach GetMap | [#48020](https://github.com/qgis/QGIS/issues/48020) | [PR #53438](https://github.com/qgis/QGIS/pull/53438) | w kolejce, ale PR nadal nie został sprawdzony |
| Lista w \"Połącz z istniejącymi obiektami potomnymi\" nie pomaga w wyborze właściwych obiektów potomnych | [#53410](https://github.com/qgis/QGIS/issues/53410) | nie zostanie naprawione | Przyciąganie obiektów do linii nie działa dla elementów łukowych |
| Widżety formularza atrybutów nie są wyłączane, gdy stan \"Edytowalny\" jest oparty na danych, a warstwa nie jest w trybie edycji | [#53031](https://github.com/qgis/QGIS/issues/53031) | [PR #53506](https://github.com/qgis/QGIS/pull/53506) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Alexa Bruya (LutraConsulting)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| \[Wyrażenia\]: brak pomocy dla operatora \"//\" | [#52094](https://github.com/qgis/QGIS/issues/52094) | [PR #53355](https://github.com/qgis/QGIS/pull/53355) | [PR #53396](https://github.com/qgis/QGIS/pull/53396) |
| Nie można znaleźć resamplingu ani przeskalowania obrazu rastrowego w menu ani w panelu algorytmów przetwarzania | [#49208](https://github.com/qgis/QGIS/issues/49208) | [PR #53356](https://github.com/qgis/QGIS/pull/53356) | Błąd wywoływany zamykaniem okien dialogowych algorytmów: RuntimeError: wrapped C/C++ object of type QgsMapToolCapture has been deleted |
| Eksportowanie do Pythona/uruchamianie jako kodu Pythona w narzędziu Projektowanie modelu nie uwzględniało znaku nowego wiersza w komentarzach algorytmu | [#50715](https://github.com/qgis/QGIS/issues/50715) | [PR #53358](https://github.com/qgis/QGIS/pull/53358) | [PR #53397](https://github.com/qgis/QGIS/pull/53397) |
| Przycisk „Dodaj” do dodawania warstwy XYZ za pomocą Menedżera źródeł danych pozostaje nieaktywny | [#52622](https://github.com/qgis/QGIS/issues/52622) | [PR #53359](https://github.com/qgis/QGIS/pull/53359) | [PR #53404](https://github.com/qgis/QGIS/pull/53404) |
| Wynik algorytmu przeskakuje w lewy górny róg podczas przesuwania | [#51757](https://github.com/qgis/QGIS/issues/51757) | [PR #53363](https://github.com/qgis/QGIS/pull/53363) | [PR #53402](https://github.com/qgis/QGIS/pull/53402) |
| Kolumna „Nazwa” zawsze wyświetla alias zamiast nazwy pola w algorytmie „Przekształć pola” | [#53028](https://github.com/qgis/QGIS/issues/53028) | [PR #53365](https://github.com/qgis/QGIS/pull/53365) | [PR #53407](https://github.com/qgis/QGIS/pull/53407) |
| Zbiór danych Sentinel 1 nie działa prawidłowo | [#52694](https://github.com/qgis/QGIS/issues/52694) | To nie błąd, lecz niewłaściwy wybór formatu danych dla ogromnych i złożonych geometrii | Generuj kafelki XYZ (MBtiles) - błąd podczas uruchamiania |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alex Bruy (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Wyciek pamięci w QgsRasterIterator.readNextRasterPart() | [#53412](https://github.com/qgis/QGIS/issues/53412) | [PR #53444](https://github.com/qgis/QGIS/pull/53444) | [PR #53445](https://github.com/qgis/QGIS/pull/53445) |
| Ustawienia niektórych wartości w module przetwarzania nie są zapisywane po zamknięciu okna | [#53204](https://github.com/qgis/QGIS/issues/53204) | [PR #53458](https://github.com/qgis/QGIS/pull/53458) | nie |
| Nie można zaimportować warstwy z widoku lub widoku zmaterializowanego PostGIS, jeśli nie ma on klucza głównego | [#52943](https://github.com/qgis/QGIS/issues/52943) | To nie jest błąd |  |
| Niepożądane wierzchołki podczas trasowania | [#52935](https://github.com/qgis/QGIS/issues/52935) |  |  |
| Kontroler topologii nie wyróżnia wszystkich błędów nakładania się obiektów w widoku mapy | [#52903](https://github.com/qgis/QGIS/issues/52903) | [PR #53470](https://github.com/qgis/QGIS/pull/53470) |  |
| Nie można wprowadzić wielkości stałego interwału w module renderującym symbole stopniowane | [#52356](https://github.com/qgis/QGIS/issues/52356) | [PR #53479](https://github.com/qgis/QGIS/pull/53479) | [PR #53508](https://github.com/qgis/QGIS/pull/53508) |
| Warstwy kafelków wektorowych nie są przycinane do ramki mapy w układzie, gdy maska jest włączona | [#52347](https://github.com/qgis/QGIS/issues/52347) | Problem w bibliotece Qt |  |
| Funkcja Splitfeatures | [#52145](https://github.com/qgis/QGIS/issues/52145) | [PR #53526](https://github.com/qgis/QGIS/pull/53526) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Wyczyszczony wykres profilu jest rysowany ponownie po włączeniu lub wyłączeniu warstwy | [#48117](https://github.com/qgis/QGIS/issues/48117) | [PR #53468](https://github.com/qgis/QGIS/pull/53468) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa (Oslandia)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Legenda nie aktualizuje się dynamicznie podczas korzystania z atlasu | [#53442](https://github.com/qgis/QGIS/issues/53442) | Prace nadal trwają |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia (Github, jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Liczne poprawki regresji na ekranach hidpi powstałych po wdrożeniu ulepszonego podejścia w wersji 3.32 | Wiele | [PR #53556](https://github.com/qgis/QGIS/pull/53556) , [PR #53533](https://github.com/qgis/QGIS/pull/53533) , [PR #53531](https://github.com/qgis/QGIS/pull/53531) | [PR #53517](https://github.com/qgis/QGIS/pull/53517) |
| Zaimplementuj prawidłową obsługę nowych formatów archiwów vsi dodanych w GDAL 3.7 | [PR #53515](https://github.com/qgis/QGIS/pull/53515) | Nie dotyczy |  |
| Zapisuj zaktualizowane dane uwierzytelniające postgres w źródle warstwy | [#37632](https://github.com/qgis/QGIS/issues/37632) | [PR #53465](https://github.com/qgis/QGIS/pull/53465) | Nie dotyczy |
| Usuń połączenia sygnałów iface podczas wyładowywania wtyczki przetwarzania | [#53455](https://github.com/qgis/QGIS/issues/53455) | [PR #53461](https://github.com/qgis/QGIS/pull/53461) | Zbyt ryzykowne / niewielka korzyść |
| Zapobieżono blokowaniu interfejsu użytkownika podczas zamykania okna „Wykonaj SQL” | Nie zgłoszono | [PR #53448](https://github.com/qgis/QGIS/pull/53448) | Zbyt ryzykowne |
| Poprawiono usuwanie pustych plików dziennika modułu faulthandler Pythona | [#50609](https://github.com/qgis/QGIS/issues/50609) | [PR #53417](https://github.com/qgis/QGIS/pull/53417) | Zbyt ryzykowne |
| Naprawiono awarię podczas zamykania QGIS | Nie zgłoszono | [PR #53414](https://github.com/qgis/QGIS/pull/53414) | [PR #53418](https://github.com/qgis/QGIS/pull/53418) |
| Zapewniono prawidłowe usuwanie plików archiwum projektu przed próbą wyczyszczenia/zastąpienia archiwum | [#53034](https://github.com/qgis/QGIS/issues/53034) | [PR #53400](https://github.com/qgis/QGIS/pull/53400) | Zbyt ryzykowne |
| Zrezygnowano z otwierania zestawów danych w celu sprawdzenia obsługi upuszczania warstw podczas wypełniania katalogów przeglądarki | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53398](https://github.com/qgis/QGIS/pull/53398) | Odroczono |
| Naprawiono awarię podczas zapisywania wpisu w historii przetwarzania | Nie zgłoszono | [PR #53394](https://github.com/qgis/QGIS/pull/53394) | Nie dotyczy |
| Naprawiono błąd powodujący ignorowanie wyboru układu współrzędnych | [#53309](https://github.com/qgis/QGIS/issues/53309) | [PR #53393](https://github.com/qgis/QGIS/pull/53393) | Naprawiono rozmycie ikon stylów w oknie dialogowym właściwości projektu na ekranach HiDPI |
| Naprawiono odsyłacze dostawcy GRASS prowadzące do nieaktualnej dokumentacji pomocy | [#53105](https://github.com/qgis/QGIS/issues/53105) | [PR #53372](https://github.com/qgis/QGIS/pull/53372) | [PR #53375](https://github.com/qgis/QGIS/pull/53375) |
| Naprawiono problemy z obrotem i wyrównaniem punktowych adnotacji tekstowych | Nie zgłoszono | [PR #53337](https://github.com/qgis/QGIS/pull/53337) | Nie dotyczy |
| Rozszerzono zakres pola obrotowego indeksu z dla adnotacji | Nie zgłoszono | [PR #53319](https://github.com/qgis/QGIS/pull/53319) | [PR #53326](https://github.com/qgis/QGIS/pull/53326) |
| Naprawiono nieprawidłowe skalowanie znaczników tła tekstu w adnotacjach | Nie zgłoszono | [PR #53318](https://github.com/qgis/QGIS/pull/53318) | Naprawiono awarię występującą przy nieprawidłowych ścieżkach warstw GRASS |
| Oznaczono zdalne katalogi OneDrive jako ścieżki zdalne, których otwieranie w systemie Windows trwa długo | [#51710](https://github.com/qgis/QGIS/issues/51710) | [PR #53315](https://github.com/qgis/QGIS/pull/53315) | Zbyt ryzykowne |
| Naprawiono awarię podczas tworzenia nowych zestawów map GRASS po naciśnięciu \"Ustaw\", gdy nie wybrano regionu | Nie zgłoszono | [PR #53293](https://github.com/qgis/QGIS/pull/53293) | [PR #53311](https://github.com/qgis/QGIS/pull/53311) |
| Poprawiono wyniki testu niestandardowej transformacji współrzędnych | [#52184](https://github.com/qgis/QGIS/issues/52184) | [PR #53292](https://github.com/qgis/QGIS/pull/53292) | [PR #53353](https://github.com/qgis/QGIS/pull/53353) |
| Wyłączono tworzenie kanałów alfa dla nieobróconych rastrów z południem u góry | [#50879](https://github.com/qgis/QGIS/issues/50879) | [PR #53290](https://github.com/qgis/QGIS/pull/53290) | [PR #53310](https://github.com/qgis/QGIS/pull/53310) |
| Znacznie przyspieszono działanie przeglądarki, gdy widoczna jest duża liczba plików | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53268](https://github.com/qgis/QGIS/pull/53268) | [PR #53299](https://github.com/qgis/QGIS/pull/53299) |
| Przekazywanie informacji o sposobie użycia modułu renderującego z algorytmu pobierania kafelków wektorowych | [#53183](https://github.com/qgis/QGIS/issues/53183) | [PR #53258](https://github.com/qgis/QGIS/pull/53258) | Nie dotyczy |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
