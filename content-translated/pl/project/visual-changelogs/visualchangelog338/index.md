---
HasBanner: false
draft: false
releaseDate: '2024-06-21'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.38
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.38{#changelog338 }
![](images/projects/77e273e90ec2f1953a8c0b5b0097a235c85f2425.png)

Data wydania: 2024-06-21

Projekt QGIS z dumą ogłasza wydanie QGIS 3.38 Grenoble — przełomowej aktualizacji pełnej usprawnień, które mają wspierać użytkowników w odkrywaniu przestrzeni. Wydanie to oferuje rozszerzone możliwości filtrowania danych oraz ścisłą integrację kryteriów filtrowania w różnych elementach projektu, dając użytkownikom większą kontrolę nad doskonaleniem procesów eksploracji danych.

Wprowadzono różne usprawnienia w zarządzaniu wysokością, w tym nowy kontroler wysokości oraz możliwość jawnego zadeklarowania pionowego układu współrzędnych dla projektu. Poprzednie wydania usuwały informacje o pionowym układzie współrzędnych ze względów technicznych, jak opisano w [propozycji ulepszenia QGIS nr 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267), jednak ten istotny aspekt zarządzania danymi przestrzennymi jest teraz ponownie wprowadzany do projektu QGIS.

Poza tymi kluczowymi usprawnieniami QGIS 3.38 oferuje wiele ulepszeń i zmian ułatwiających codzienną pracę, w tym różne udoskonalenia obsługi, obsługę kolorów CMYK, ulepszone funkcje wyszukiwania oraz nowe funkcje dla takich typów danych jak DXF, siatki i SensorThings.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi funkcjami, możesz obejrzeć [film z najważniejszymi nowościami w serwisie YouTube](https://www.youtube.com/watch?v=oktjj7xBZ54).

[![](https://img.youtube.com/vi/oktjj7xBZ54/0.jpg)](https://www.youtube.com/watch?v=oktjj7xBZ54)

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na rzecz projektu większe lub mniejsze kwoty, znajdziesz na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projektu, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby uzyskać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.
## Czas
### Funkcja: Nowy tryb czasowy: wartość piksela jako data i czas
Dostępny jest nowy tryb czasowy dla warstw rastrowych, który interpretuje każdy piksel jako wartość daty i czasu.

Podczas renderowania warstwy rastrowej w tym trybie czasowym piksele będą ukrywane, gdy znajdą się poza zakresem czasowym przypisanym do kontekstu renderowania.

Przykłady interesujących zastosowań związanych z czasem:
- przedstawianie zmian użytkowania terenu, takich jak utrata lasów
- przedstawienie zalewania terenu w czasie
- przedstawienie kosztu przemieszczania się (np. `r.walk` w GRASS)

![](images/entries/e9349bf2255cb4e027d1f91460eb4fea9710c4c1.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Narzędzia mapy
### Funkcja: Dodanie kontrolera wysokości do filtrowania danych według wysokości na mapach 2D
Nowy kontroler wysokości umożliwia użytkownikom filtrowanie danych według wysokości na mapach 2D. Pozwala wyodrębniać dane według zakresu wysokości z w sposób analogiczny do kontrolera czasu, zgodnie z [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201).

Ta funkcja jest dostępna w nowym podmenu „Filtrowanie danych” w menu Widok, wraz z nowymi pozycjami menu dotyczącymi kontrolera czasu.

Kontroler jest wyświetlany jako suwak zakresu po lewej stronie mapy. Dostępna jest akcja konfiguracji, która pozwala ustawić zakres wysokości projektu, określający zakres dostępny w widżecie.

![](images/entries/09e8196d117fbd9dc521e59ed5e206ced16e14ab.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie obsługi zakresu Z w elementach widoku mapy / ustawień mapy
Widoki mapy obsługują teraz filtrowanie według wysokości

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie opcji ustawiania stałej szerokości przedziału wysokości w kontrolerze wysokości
W menu konfiguracji kontrolera wysokości dostępna jest nowa opcja, która pozwala ustawić stałą szerokość przedziału wysokości.

Można jej użyć, gdy potrzebna jest określona szerokość zakresu wysokości lub gdy zakres powinien zawsze mieć zerową szerokość.

![](images/entries/89ac87d5ec596dbd04f45be17dac9532d4a120b4.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Interfejs użytkownika
### Nowość: Opcja wyszukiwania za pomocą wyrażeń regularnych
W zaawansowanych ustawieniach wyszukiwania udostępniono nowy, opcjonalny tryb wyrażeń regularnych, zastosowany w zaktualizowanej funkcji wyszukiwania w edytorze kodu.

![](images/entries/2ab6a0a0e6837a51cf7e50a7104359fc063ced7e.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Nadpisywanie oparte na danych: użyj środkowego przycisku myszy, aby otworzyć okno dialogowe kreatora wyrażeń
## Opis
Kliknięcie środkowym przyciskiem myszy ikony nadpisywania opartego na danych otwiera okno dialogowe kreatora wyrażeń. To wygodny skrót zastępujący kliknięcie prawym przyciskiem myszy, a następnie kliknięcie lewym przyciskiem pozycji „Edytuj” w menu.

![](images/entries/f44815b85558f76d7a6e6791370f683def53d51d.gif)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Styl
### Nowość: Nowy mechanizm renderujący rastry w jednym kolorze
Dodano nową jednokolorową symbolizację warstw rastrowych. Pozwala ona renderować raster w jednym kolorze w bardzo prosty i przyjazny sposób.

![](images/entries/73049b50b1c9d2e2c0c22fbfdd00db58d4ffc5c0.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Nowość: Obsługa renderowania chorągiewek wiatrowych dla wektorowych zestawów danych siatki
Chorągiewki wiatrowe to powszechny sposób przedstawiania siły i kierunku wiatru na mapach, a nowy typ symbolizacji „Chorągiewki wiatrowe” ułatwia użytkownikom stosowanie tego efektywnego stylu wizualizacji do wektorowych zestawów danych siatki.

Chorągiewki wiatrowe kodują prędkość wiatru w węzłach (milach morskich na godzinę), więc aby dane wyświetlały się poprawnie, użytkownicy muszą jawnie wybrać odpowiednie jednostki danych lub użyć własnego mnożnika do przeliczenia wartości na węzły.

![](images/entries/1f5b158227f114192f411835adfb8dd40d0a8900.webp)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
## Etykietowanie
### Funkcja: Dodano ustawienie maksymalnej odległości etykiet punktów
W trybach rozmieszczania „Wokół punktu” i „Kartograficzny” dodano nowe opcjonalne ustawienie określające maksymalną odległość etykiet od obiektu. W połączeniu z istniejącym ustawieniem odległości pozwala ono określić zakres odległości, w jakich można umieszczać etykiety od odpowiadających im obiektów punktowych.

Zapewnia to większą elastyczność rozmieszczania tych warstw, co ostatecznie pozwala umieścić więcej etykiet na mapach o dużym zagęszczeniu treści.

Gdy warstwa jest ustawiona w trybie „wokół punktu”, kandydackie położenia etykiet bliżej punktu będą zawsze preferowane względem tych bardziej oddalonych.

Gdy warstwa jest ustawiona w trybie „kartograficznym”, domyślnie również priorytet mają etykiety położone bliżej punktu. Nowe pole kombi pozwala użytkownikom kontrolować priorytet, oferując opcję preferowania kolejności pozycji. Po jej wybraniu preferowane są kandydackie położenia w odpowiednich pozycjach (np. u góry po lewej), niezależnie od ich odległości od punktu, a etykietowanie przechodzi do alternatywnych pozycji dopiero wtedy, gdy w granicach maksymalnej odległości etykiety nie można umieścić żadnej etykiety.

![](images/entries/cf8223309d9bf77cf5634a7166706e3b9841bda9.webp)

Tę funkcję sfinansowała firma Rubicon Concierge Real Estate Services

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano opcję rozmieszczania „na punkcie” w kartograficznym trybie etykietowania
Dodano nową opcję rozmieszczania etykiet „O” = „na punkcie”, dostępną, gdy tryb rozmieszczania etykiet jest ustawiony na „kartograficzny”.

Gdy oparte na danych priorytety rozmieszczania dla obiektu obejmują nową opcję 'O', etykietę można umieścić bezpośrednio na odpowiadającym jej punkcie.

![](images/entries/25c00222d0e6f17efda6784e8ce9a577275618a8.webp)

Tę funkcję sfinansowała firma Rubicon Concierge Real Estate Services

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Renderowanie
### Funkcja: Dodano oparte na danych sterowanie promieniem i wartością maksymalną mapy cieplnej
Pozwala to użytkownikom określać promień i wartość maksymalną odpowiednio do bieżącej sytuacji, np. bieżącej skali mapy, bieżącego obiektu atlasu wydruku lub bieżącego zakresu czasowego.

Obejmuje to również podstawowe zmiany wymagane do obsługi właściwości opartych na danych na poziomie modułu renderującego obiekty, co może być przydatne przy rozszerzaniu innych klas modułów renderujących dane wektorowe (np. grupowania/rozsuwania punktów).

Tę funkcję sfinansowała firma Rubicon Concierge Real Estate Services

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Układy wydruku
### Funkcja: Obsługa znaków tabulacji w QgsTextFormat i QgsTextRenderer
[Regresja](https://github.com/qgis/QGIS/issues/56981) powodowała, że QGIS usuwał znaki tabulacji i ograniczał możliwość ich używania w niektórych kontekstach, np. do wyrównywania znaków w legendach.

![](images/entries/b8934ab8ad907adbc628a9e168fcbd9c88af83ee.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Kopiowanie siatek w układzie wydruku
W układzie wydruku dodano przycisk do kopiowania (duplikowania) zaznaczonej siatki.

Upraszcza to tworzenie nowych siatek, które tylko nieznacznie różnią się od istniejącej siatki, lub wykorzystywanie istniejącej siatki jako szablonu.

![](images/entries/bad634a873669247fe13d334d080b0b1cb6e1363.webp)

Tę funkcję sfinansowała firma [NaturalGIS](https://naturalgis.pt/)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dodanie opcji filtrowania według zakresu z dla map w układach
Nowe ustawienie elementów mapy w układzie pozwala użytkownikom określić zakres wysokości/z do filtrowania map 2D w układach, podobnie jak istniejące ustawienie filtrów czasowych.

Po ustawieniu tego zakresu warstwy mapy obsługujące filtrowanie 2D według zakresu z będą filtrowane tak, aby wyświetlać tylko zawartość mieszczącą się w tym zakresie.

Dodatkowo zakres filtrowania według z może być oparty na danych, co pozwala stosować różne zakresy z dla obiektów atlasu lub raportu na podstawie zależnych od danych właściwości obiektów.

![](images/entries/c7f2cc35cfaf4a101ee2be654688142fb83ac055.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie przycisków do rozwijania lub zwijania drzewa legendy w układzie
Dodano nowe przyciski, które pozwalają użytkownikom łatwo rozwijać lub zwijać drzewa legendy w układach wydruku.

![](images/entries/e3ada0021b7137123133b645093168bd483530a7.webp)

Tę funkcję opracował [Harrissou Sant-anna](https://github.com/DelazJ)
## Wyrażenia
### Funkcja: Dodanie zmiennych @map\_z\_range odzwierciedlających wartości zakresu z mapy
Do wyrażeń QGIS dodano nowe zmienne służące do pobierania bieżących wartości `@map_z_range_lower` i `@map_z_range_upper`, które odzwierciedlają zakres z obszaru mapy.

![](images/entries/ab7a53d114337665cded7fd178658144222d1962.gif)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Zarządzanie danymi
### Funkcja: Reguła duplikowania pól podczas duplikowania obiektów
Podczas duplikowania obiektu (i jego obiektów podrzędnych) w obiektach QgsField dostępna będzie nowa reguła duplikowania.

To zachowanie można skonfigurować za pomocą interfejsu reguł w definicji formularza obiektów warstwy, jednak aktualnie zdefiniowana reguła będzie stosowana do wszystkich obiektów duplikowanych za pomocą ogólnych narzędzi mapy przy każdym kopiowaniu obiektu (np. podczas digitalizacji za pomocą narzędzia „przesuń i kopiuj” lub kopiowania i wklejania z widoku mapy bądź tabeli atrybutów).

Obecnie dostępne są trzy ustawienia reguły:
- **Duplikuj wartość** (tryb domyślny): Tworzy kopię wartości atrybutu obiektu źródłowego.
- **Wartość domyślna**: Tego ustawienia nie należy mylić z trybem domyślnym. Ustawienie wartości domyślnej przywraca w nowych obiektach wartość domyślną formularza obiektu określoną w projektancie formularzy (zwykle wyrażenie QGIS).
- **Usuń wartość**: Czyści i usuwa wartość pola (NULL).

![](images/entries/76e7f27309a07b9bb7e61a074efa81c1340bfbed.webp)

Tę funkcję opracował [signedav](https://github.com/signedav)
### Funkcja: Dodanie trybu „Stały zakres czasu dla każdego kanału” do sterowania czasowego rastrów
Tego trybu można używać, gdy każdy kanał warstwy rastrowej jest powiązany ze stałym zakresem czasu, np. w plikach NetCDF.

Użytkownik może ręcznie wypełnić tabelę datami początku i końca dla każdego kanału rastra lub utworzyć ją za pomocą wyrażeń QGIS zwracających wartości daty i czasu

![](images/entries/7075b0b60ec0f0d4e5901e4d94452fa187b9a787.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wprowadzenie stałego zakresu wysokości dla warstw rastrowych
Wprowadzono nową opcję określania sposobu powiązania wysokości z warstwami rastrowymi. Pozwala ona ustawić stały zakres wysokości dla warstwy i może być używana, gdy warstwa ma jedną stałą wysokość lub zakres (wycinek) wartości wysokości.

Użytkownicy mogą ustawić dolną i górną granicę zakresu wysokości dla warstwy oraz określić, czy granice te należą do zakresu, czy są z niego wyłączone.

Po włączeniu tej opcji warstwa będzie widoczna na mapach 2D z aktywnym filtrowaniem według wysokości tylko wtedy, gdy zakres warstwy mieści się w zakresie z mapy.

![](images/entries/64a2386154517472b58a41f2551b0d8d30951770.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wprowadzenie stałego zakresu wysokości dla warstw siatkowych
Dla warstw siatkowych dostępny jest nowy tryb stałego zakresu wysokości, odpowiadający trybowi stałego zakresu wysokości dla warstw rastrowych. Zapewnia on nową opcję określania sposobu powiązania wysokości z warstwami siatkowymi. Pozwala ustawić stały zakres wysokości dla warstwy. Może być używany, gdy warstwa ma jedną stałą wysokość lub zakres (wycinek) wartości wysokości.

Użytkownicy mogą ustawić dolną i górną granicę zakresu wysokości dla warstwy oraz określić, czy granice te należą do zakresu, czy są z niego wyłączone.

Po włączeniu tej opcji warstwa będzie widoczna na mapach 2D z aktywnym filtrowaniem według wysokości tylko wtedy, gdy zakres warstwy mieści się w zakresie z mapy.

![](images/entries/88a53a76a505418c2ed776f70fb56cd5bd85031b.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie trybu wysokości „stały zakres na kanał” dla rastrów
W tym nowym trybie każdy kanał rastra może mieć przypisany stały zakres wysokości.

Tryb ten jest przeznaczony dla źródeł danych, które udostępniają w kanałach dane powiązane z wysokością, np. rastra NetCDF z danymi o temperaturze na różnych głębokościach oceanu.

Podczas renderowania zostanie wybrany NAJWYŻSZY pasujący kanał i posłuży on jako źródło danych warstwy. Konfiguracja modułu renderującego pozostanie niezmieniona niezależnie od pasującego kanału, dlatego użytkownicy muszą skonfigurować ustawienia renderowania warstwy, używając reprezentatywnego zakresu obejmującego dane ze wszystkich kanałów.

Konfiguracja warstwy jest dostępna w postaci edytowalnej tabeli kanałów rastra z wartościami dolnymi i górnymi. Użytkownicy mogą wprowadzić te wartości ręcznie lub użyć wyrażenia QGIS, aby automatycznie uzupełnić wartości dla wszystkich kanałów.

Definiowanie wartości za pomocą wyrażeń pozwoli użytkownikom tworzyć wyrażenia wyodrębniające przydatne informacje z metadanych pliku, które w przeciwnym razie mogłyby być trudne do przetworzenia, takich jak same nazwy kanałów, np. „Kanał 001: depth=-5500 (metrów)”.

![](images/entries/9622032fd646ac79cc63e48ed30eca1841c9993b.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie trybu „dynamiczny zakres wysokości dla każdego kanału” dla rastrów
Udostępniono nowy dynamiczny tryb konfiguracji wysokości rastra, w którym zakres wysokości dla kanałów rastra jest obliczany za pomocą pary wyrażeń QGIS określających dolną i górną granicę zakresu wysokości warstwy.

W tym trybie użytkownik może określić wyrażenie QGIS dla dolnej i górnej wartości odpowiadającej kanałom rastra, używając zmiennych takich jak @band, @band\_name i @band\_description obok standardowych wartości wyrażeń QGIS, zmiennych globalnych i zmiennych projektu.

Na przykład:

    @band * 100
    
Można to wykorzystać, gdy każdy kanał reprezentuje wycinek danych o pionowym zasięgu 100 m.

Wyrażenie będzie obliczane w razie potrzeby, aby ustalić rzeczywisty zakres wysokości odpowiadający każdemu kanałowi.

Różni się to od trybu „Stały zakres wysokości dla każdego kanału”, który wymaga od użytkowników ręcznego wprowadzenia wysokości osobno dla każdego kanału, a wartości te są następnie traktowane jako stałe. Tamten tryb sprawdza się najlepiej w przypadku rastrów o nieregularnych odstępach między wartościami wysokości kanałów, natomiast tryb dynamiczny jest bardziej odpowiedni dla danych o regularnych odstępach wysokości między kanałami.

![](images/entries/d40450a1bcc9d3d2d3c5565681228b1d52256b69.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie trybu stałego zakresu wysokości dla każdej grupy zestawów danych w warstwach siatkowych
Dodatkowa funkcja ustawiania stałego zakresu wysokości dla każdej grupy zestawów danych w warstwach siatkowych działa podobnie jak nowy tryb „stały zakres dla każdego kanału” w warstwach rastrowych, ale pozwala ustawić zakres wysokości dla każdej grupy zestawów danych w warstwach siatkowych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano ustawienie eksportu wszystkich linii z minimalną szerokością do DXF
Do eksportu do DXF dodano opcjonalne ustawienie, które pozwoli użytkownikom zapisywać wszystkie linie z minimalną szerokością 0 (linia o zerowej grubości).

Linie o zerowej szerokości w plikach DXF zazwyczaj zachowują minimalną szerokość w oprogramowaniu CAD niezależnie od poziomu powiększenia, więc funkcja ta może być przydatna do zapewnienia zgodności eksportowanych plików DXF edytowanych w innym oprogramowaniu, zwłaszcza gdy problemem jest duża gęstość danych.

![](images/entries/1c7a18b41d42049e6c6ab7538d74d69406b837bb.webp)

Tę funkcję sfinansowało [Stadtwerke München](http://www.swm.de/)

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Możliwość nadpisywania nazw warstw eksportowanych do DXF
Można teraz nadpisywać nazwy wynikowe poszczególnych eksportowanych warstw dzięki nowym ustawieniom dodanym w oknach dialogowych eksportu projektów i warstw do DXF oraz w algorytmie przetwarzania „Eksportuj warstwy do DXF”.

![](images/entries/83f65d9f8afbd45ecc0fa6b2804a7981f6192e7e.webp)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Funkcja: Tworzenie bloków DXF dla symboli punktowych o właściwościach opartych na danych
Wprowadzono dodatkowe ulepszenia w korzystaniu z odwołań wewnątrz plików DXF, zwłaszcza w przypadku złożonych właściwości opartych na danych, co pozwala uzyskać znacznie mniejsze pliki wynikowe DXF dla złożonych warstw zawierających powtarzające się symbole punktowe.

Aby zoptymalizować wydajność i uwzględnić wszystkie możliwe kombinacje atrybutów, stosuje się proces haszowania atrybutów. Gdy wiele kombinacji jest unikalnych, każdy blok byłby używany praktycznie tylko raz, co skutkowałoby dużym plikiem wynikowym. Aby obsłużyć takie przypadki, w oknie dialogowym „Eksportuj projekt do DXF” dodano nowe ustawienia ograniczające liczbę bloków na warstwę symbolu (-1 oznacza brak ograniczenia). Jeśli limit zostanie ustawiony na liczbę całkowitą, np. 5, tworzonych jest tylko 5 bloków z największą liczbą odwołań, a pozostałe symbole są zapisywane bezpośrednio.

![](images/entries/5de078fe33adb052f1177d7359432e69c84d81fa.webp)

Tę funkcję sfinansowało [Stadtwerke München](http://www.swm.de)

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Dodanie opcji „Użyj tylko zaznaczonych obiektów” do eksportu do DXF
W oknach dialogowych eksportu do DXF dodano nową opcję, która pozwoli użytkownikom eksportować tylko obiekty należące do bieżącego zaznaczenia.

Domyślnie to ustawienie będzie miało wartość false.

![](images/entries/28e6ac14aac9b118efadc23167f795da2bc0c19c.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Funkcja: Import/ eksport ustawień okna dialogowego „Eksport do DXF”
Użytkownicy mogą zapisywać i przywracać ustawienia interfejsu graficznego okna dialogowego „Eksport do DXF”, co pozwala eksportować dowolną liczbę konfiguracji, aby łatwiej używać ich ponownie lub udostępniać je współpracownikom w celu usprawnienia współpracy.

Ustawienia są eksportowane do pliku XML, który można wczytać w interfejsie konfiguracji eksportu do DXF, nadpisując istniejące wartości konfiguracji.

![](images/entries/7f343b6a090823e6a090f4a33423cdd52fb655a8.webp)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Formularze i widżety
### Funkcja: Dodanie obsługi CMYK w widżecie koloru
W widżecie koloru dodano obsługę kolorów CMYK zgodnie z [propozycją QEP dotyczącą CMYK](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283).

![](images/entries/b5572a60bcc06b580b55f42d2b87f6825daa5774.webp)

Tę funkcję sfinansowała Métropôle de Bordeaux

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Dodanie zakresu obiektu nadrzędnego podczas dodawania/edycji obiektu potomnego za pomocą widżetu edytora relacji
Podczas dodawania i edycji obiektów potomnych za pomocą widżetu edytora relacji w formularzu atrybutów dostępny jest teraz zakres current\_parent\_\*.

Jest to bardzo przydatne w sytuacjach, gdy tworzony obiekt lub wprowadzana wartość mogą zależeć od tworzonego w tym samym czasie obiektu nadrzędnego, ale ponieważ obiekt nadrzędny nie został jeszcze utworzony, nie można pobrać jego atrybutów ani geometrii.

Tę funkcję sfinansowało [miasto hanzeatyckie Herford](https://www.herford.de/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie dopasowania typu „zawiera” do autouzupełniania w widżecie relacji wartości
Wcześniej funkcja autouzupełniania dopasowywała wartości tylko od początku ciągu znaków, ale nowa opcja w postaci pola wyboru pozwala użytkownikom dopasowywać wartości zawarte w dowolnym miejscu ciągu.

Dotychczasowe zachowanie autouzupełniania pozostaje domyślne, więc nowe ustawienie wymaga włączenia przez użytkownika.

![](images/entries/3834e0b22600cce776ac149910fd9246bda6bd9c.webp)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Wdrożenie funkcji grupowania w relacji wartości
Do widżetu edycji relacji wartości dodano funkcję grupowania, która umożliwia użytkownikom łączenie elementów w grupy wartości. Użytkownicy mogą też wyświetlać wartość grupy jako nazwę jej nagłówka w widżetach pola kombi i tabeli.

![](images/entries/3ef4fa48ee89cc91babb736dd477a1db6b66bcbc.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Legenda warstwy
### Funkcja: Wyświetlanie legendy palety kolorów dla wektorowych warstw map cieplnych
Zamiast pozostawiać te warstwy bez legendy, QGIS wyświetla teraz paletę kolorów w postaci paska gradientu.

Użytkownicy mogą określać tekst etykiet wartości minimalnej i maksymalnej, kierunek paska oraz ustawienia czcionki.

W tej aktualizacji wprowadzono również zmiany w wewnętrznym API modułów renderujących warstwy wektorowe, dzięki którym moduły te mogą tworzyć węzły legendy innych typów niż `QgsSymbolLegendNodes`. Otwiera to możliwość rozbudowy istniejących modułów renderujących w przyszłości.

![](images/entries/06b024c9294de21d36cc6efb702c342106a6242d.webp)

Tę funkcję sfinansowała firma Rubicon Concierge Real Estate Services

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie filtra drzewa warstw „Pokaż tylko uszkodzone warstwy”
Po zaznaczeniu tej opcji w drzewie będą wyświetlane tylko warstwy z uszkodzonymi źródłami.

Pozwala to użytkownikom łatwo znaleźć uszkodzone warstwy w dużych, złożonych projektach, w których mogłyby inaczej pozostać niezauważone!

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Processing
### Funkcja: Wyświetlanie większej liczby szczegółów w oknie dialogowym historii
Dodano nowy widok drzewa do przeglądania wpisów historii przetwarzania. Kliknięcie elementu głównego danego wpisu wyświetla pełny dziennik algorytmu, a odpowiednie polecenia Pythona lub qgis\_process są wyświetlane jako elementy potomne.

Dostarcza to użytkownikom przeglądającym historię więcej przydatnych informacji, a jednocześnie zachowuje dostęp do wszystkich dotychczasowych informacji.

![](images/entries/34df4b46463545d3d9fc20168d386ffc04d9341d.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie opcji „Uruchom zaznaczone kroki” w oknie projektowania modelu
Nowa akcja pozwoli użytkownikom uruchamiać tylko zaznaczone kroki modelu, co w praktyce umożliwi im wykonywanie podzbioru kroków modelu.

Stan początkowy zostanie pobrany z wcześniejszych uruchomień modelu w oknie projektowania modelu, dzięki czemu wyniki poprzednich kroków modelu będą dostępne dla zaznaczonych kroków.

Pozwala to użytkownikowi naprawiać części dużego modelu bez konieczności ciągłego uruchamiania całego modelu w celu przetestowania zmian. Jest to szczególnie<br />przydatne, gdy wcześniejsze kroki modelu są czasochłonne!

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie opcji „Wyświetl warstwy wynikowe” dla algorytmów potomnych modelu
Podczas edycji modelu w projektancie w menu kontekstowym dostępnym po kliknięciu prawym przyciskiem myszy dodano opcję „Wyświetl warstwy wynikowe” dla każdego etapu potomnego modelu,<br />który już uruchomiono. Wybranie tej opcji doda warstwy wynikowe tego etapu jako nowe warstwy w bieżącym projekcie QGIS.

Ta akcja jest dostępna dla wszystkich algorytmów potomnych modelu, nawet jeśli model nie jest skonfigurowany tak, aby wykorzystywać ich wyniki jako wyniki modelu. Akcja ta jest również zawsze dostępna po uruchomieniu modelu, nawet jeśli jego wykonanie zakończy się niepowodzeniem (np. z powodu błędnie skonfigurowanego późniejszego etapu modelu).

Ta akcja ma pomagać w debugowaniu. Jeśli wykonanie modelu użytkownika zakończy się niepowodzeniem (lub da nieoczekiwane wyniki), użytkownik będzie mógł teraz prześledzić model i wyświetlić wyniki etapów podejrzewanych o powodowanie problemów, bez konieczności dodawania tymczasowych wyników do modelu i ponownego uruchamiania go w celach testowych.

Udostępniono również dodatkową akcję „Wyświetl dziennik”, dzięki której użytkownicy mogą przeglądać dziennik każdego algorytmu potomnego po zamknięciu okna dialogowego algorytmu.

![](images/entries/f4357f5df60617753cb9fc215f4cce96f34139b2.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Próg odległości punktów końcowych w analizie sieciowej
Do narzędzi analizy sieciowej dodano opcjonalny parametr progu odległości punktów końcowych.

Dotychczasowe (i nadal domyślne) zachowanie polega na tym, że punkty końcowe są ZAWSZE przyciągane do najbliższego punktu w warstwie sieciowej, niezależnie od tego, jak daleko znajdują się od sieci. Prowadzi to do błędów, gdy punkty są przyciągane do krawędzi odległej o dowolną odległość.

Działanie progu zależy od algorytmu:
- W narzędziu „Obszar obsługi (z warstwy)” dodano nowe opcjonalne wyjście dla „obiektów, dla których nie można wyznaczyć trasy”. Będzie ono zawierać wszystkie obiekty uznane za zbyt odległe od sieci. Wszystkie pozostałe obiekty, których odległość od sieci mieści się w granicach tolerancji, zostaną zapisane w standardowym wyniku narzędzia.
- W narzędziu „Obszar obsługi (z punktu)” zostanie zgłoszony błąd, jeśli punkt znajduje się zbyt daleko od sieci
- W narzędziu „Najkrótsza droga (punkt do punktu)” zostanie zgłoszony błąd, jeśli punkt początkowy lub końcowy znajduje się zbyt daleko od sieci.
- W narzędziach „Najkrótsza droga (warstwa do punktu)” i „Najkrótsza droga (punkt do warstwy)”:
- Zostanie zgłoszony błąd, jeśli **punkt** znajduje się zbyt daleko od sieci.
- Dodano nowe opcjonalne wyjście dla „obiektów, dla których nie można wyznaczyć trasy”. Będzie ono zawierać wszystkie obiekty uznane za zbyt odległe od sieci. Wszystkie pozostałe obiekty, których odległość od sieci mieści się w granicach tolerancji, zostaną zapisane w standardowym wyjściu narzędzia.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie obsługi dekoratorów dla samej daty i samego czasu
Dotychczas moduł przetwarzania QGIS obsługiwał generowanie i przetwarzanie wartości daty i czasu jako jawnego typu datetime, ale to wydanie będzie obsługiwać definiowanie obiektów daty i czasu, czasu oraz daty jako odrębnych typów danych.

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## Opcje projektu i programu
### Funkcja: Dodanie opcji pionowego układu współrzędnych dla projektów
Zgodnie z [QEP \#267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267) w projektach dodano nową opcję pionowego układu współrzędnych.

Jeśli układ współrzędnych projektu jest układem złożonym, pionowym układem współrzędnych projektu będzie pionowa składowa głównego układu współrzędnych projektu. W przeciwnym razie będzie to wartość jawnie ustawiona przez użytkownika.

Użytkownicy mogą określić pionowy układ współrzędnych na zakładce Wysokość we właściwościach projektu.

Jeśli jako aktywny układ współrzędnych projektu zdefiniowano układ złożony, pionowy układ odniesienia wyznaczy definicję pionowego układu współrzędnych. Jeśli bieżący układ współrzędnych projektu jest układem 2D/poziomym, użytkownicy będą mogli zdefiniować własny, jawnie wybrany pionowy układ współrzędnych.

Ta funkcjonalność nie wpływa na renderowanie ani obsługę obiektów i obecnie jest jedynie właściwością metadanych.

API obiektów projektu również rozszerzono o obsługę tej funkcjonalności. Obejmuje ono teraz następujące metody:
- crs(): Istniejąca metoda projektu zwracająca zdefiniowany układ współrzędnych projektu
- verticalCrs(): Nowa metoda projektu do pobierania pionowego układu odniesienia
- [crs3D()](https://github.com/qgis/QGIS/pull/57107): Jawna metoda pobierająca złożony układ odniesienia (połączenie crs i verticalCrs)

![](images/entries/83cc370834aa045a61e3021da640753f406f4a23.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie zakresu wysokości do właściwości projektu
To ustawienie pozwala użytkownikom określić górną i dolną granicę wysokości powiązane z projektem zgodnie z [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201). Filtrowanie zakresu wysokości odbywa się w sposób analogiczny do konfigurowania zakresu czasowego w projektach, który użytkownicy mogą już znać.

Zakres ten można określić w zakładce Wysokość (wcześniej „Teren”) we właściwościach projektu, a jego obsługa rozszerza API klasy QgsProjectElevationProperties.

![](images/entries/c9f0765306562047cdba7a675587d484d5a7ce51.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Sensory
### Funkcja: Obsługa rozwijania obiektów
Ta zmiana umożliwia rozwijanie encji SensorThings tak, aby zawierały atrybuty powiązanych obiektów potomnych, udostępniając relacyjny model SensorThings w postaci tradycyjnej, „płaskiej” struktury tabelarycznej, dogodnej do pracy w GIS.

Na przykład podczas wybierania encji Location użytkownicy mogą teraz wybrać rozwinięcie do „Things &gt; Datastreams &gt; Observations”. W rezultacie powstałoby wiele punktowych obiektów lokalizacji „nałożonych na siebie”, po jednym dla każdej obserwacji, a atrybuty każdego obiektu punktowego obejmowałyby atrybuty lokalizacji, rzeczy, strumienia danych i obserwacji.

Z tej funkcji najlepiej korzystać w połączeniu z ograniczeniem zasięgu, limitem liczby obiektów lub niestandardowym filtrem, ponieważ w przeciwnym razie może ona generować żądania bardzo obciążające usługę zaplecza!

Udostępniono opcję ograniczenia liczby obiektów potomnych zwracanych podczas rozwijania. Domyślnie zwracana będzie niewielka liczba obiektów, aby zmniejszyć obciążenie usług i wymagać od użytkowników świadomego włączenia pobierania dużej liczby obiektów.

![](images/entries/457f84d686c8c91d0fc894920ab462511226c0d2.webp)

Tę funkcję sfinansowały [BRGM](https://www.brgm.fr/en) i [partnerstwo Water4All](https://www.water4all-partnership.eu)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie obsługi MultiDatastreams w SensorThings
Dodano obsługę typu encji Multidatastream zgodnie z implementacją w „rozszerzeniu MultiDatastream” w SensorThings w wersji 1.1.

Choć zgodnie z wymogami specyfikacji encje MultiDatastreams mają opcjonalną geometrię poligonową, wiele serwerów udostępnia dla tej encji inne typy geometrii lub zwraca błędy podczas próby odczytu geometrii z MultiDatastreams. Dlatego QGIS udostępnia teraz opcję wczytywania MultiDatastreams jako warstw bez geometrii obok domyślnej opcji wczytywania ich jako warstw poligonowych, co pozwala użytkownikom obsługiwać szerszy zakres połączeń.

Tę funkcję sfinansowały [BRGM](https://www.brgm.fr/en) i [partnerstwo Water4All](https://www.water4all-partnership.eu)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Separator ramek danych czujnika portu szeregowego
W konfiguracji czujnika portu szeregowego dodano nową opcję separatora ramek danych.

Jeśli w ostatniej porcji danych przesłanej przez port szeregowy znajduje się wiele ramek danych, ta implementacja zwróci wszystkie ramki danych. Użytkownicy mogą następnie użyć wyrażenia, aby podzielić ostatnią zwróconą wartość danych z czujnika na poszczególne ramki (np. za pomocą string\_to\_array).

![](images/entries/6cc5c72f2a9ff329f8a507e63e28d3771b26c0d3.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie opcjonalnego ustawienia limitu liczby obiektów
Pozwala ustawić maksymalną liczbę obiektów pobieranych z usługi, aby uniknąć przeciążenia usług zbyt dużą liczbą żądań

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa ciągu znaków definiującego podzbiór w SensorThings
Pozwala to ustawiać własne filtry dla warstwy przy użyciu składni filtrów SensorThings.

Dla filtrów warstw SensorThings udostępniono dedykowany interfejs graficzny, który ułatwia użytkownikom tworzenie poprawnych filtrów w języku filtrów SensorThings.

Tę funkcję sfinansowały [BRGM](https://www.brgm.fr/en) i [partnerstwo Water4All](https://www.water4all-partnership.eu)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wykresy profili
### Funkcja: Dodanie tolerancji dla linii i poligonów
Narzędzie profilu wysokościowego ulepszono, dodając obsługę tolerancji dla linii i poligonów (2D/ 3D), co zilustrowano na przykładzie reprezentacji otworów wiertniczych (z [wtyczki OpenLog](https://plugins.qgis.org/plugins/openlog/)).

Bez obsługi tolerancji każdy obiekt liniowy lub poligonowy jest wyświetlany w całości na wykresie profilu wysokościowego, gdy tylko przecina krzywą profilu. Dzięki dodaniu obsługi tolerancji określanych przez użytkownika na wykresie są renderowane tylko fragmenty obiektu przecinające profil i mieszczące się w zdefiniowanym obszarze.

![](images/entries/25b1f63397246b4195891a08956b38239e78df07.gif)

Finansowanie tej funkcji: CEA/DAM François Renard

Tę funkcję opracował [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Źródła danych
### Funkcja: Dodanie filtrowania według zasięgu dla warstw SensorThings
Pozwala użytkownikom ograniczyć zasięg warstwy, tak aby obiekty były wczytywane wyłącznie w obrębie tego zasięgu.

Zasięg można ustawić w menedżerze źródeł danych przed pierwszym dodaniem warstwy lub zmienić w zakładce Źródło we właściwościach warstwy.

Tę funkcję sfinansowały [BRGM](https://www.brgm.fr/en) i [partnerstwo Water4All](https://www.water4all-partnership.eu)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa przedrostka internetowego serwera proxy w adresach URL ArcGIS
W oknach dialogowych ustawień ArcGIS dodano nowe pole przedrostka, które pozwala użytkownikom określić przedrostek adresu URL internetowego serwera proxy używanego do dostępu do usług ArcGIS. Przedrostek ten będzie dodawany na początku wszystkich żądań.

![](images/entries/671e0f4b015b4a575c6bb1255317f0af56a6c056.webp)

Opracowanie funkcji: [Vytax](https://github.com/Vytax)
### Funkcja: Dodano obsługę szybkiego szacowania zasięgu dla połączeń SAP HANA
Zapisane metadane zasięgu można wykorzystać w nowym połączeniu "użyj szacowanych metadanych", co pozwala korzystać z wcześniej obliczonego oszacowania zasięgu i znacznie szybciej nawiązywać połączenia w przypadku dużych tabel.

Choć przy ponownym obliczaniu zasięgu unika się kosztownych funkcji agregujących, informacje o zasięgu tabel HANA są dostępne dopiero po operacji delta merge. Domyślnie ta opcja zapewnia powrót do standardowego sposobu działania, czyli obliczania zasięgów za pomocą funkcji agregujących, gdy dane są niedostępne(lub nie zostały jeszcze obliczone).

![](images/entries/cf6ffc5f71ca8d57e9f3f717bf3e960c5afb51e4.webp)

Tę funkcję opracował [Johannes Quast](https://github.com/jatsqi)
## QGIS Server
### Funkcja: Domyślny limit wyników GetFeatureInfo
Nowe ustawienie pozwala użytkownikom określić domyślną wartość FEATURE\_COUNT osobno dla każdego połączenia WMS. Wstępnie ustawiona wartość domyślna wynosi 10.

Ta wartość domyślna obowiązuje również przy dodawaniu warstw WMS z przeglądarki i można ją zmienić dla każdej warstwy dodawanej z Menedżera źródeł danych.

Domyślny sposób dodawania warstw z Menedżera źródeł danych nie uległ zmianie, więc nadal obowiązuje domyślna wartość 10, chyba że zostanie ona jawnie określona w ustawieniach połączenia.

![](images/entries/aa3907488d32cf1e90bb04115dfacffb5cdfee21.webp)

Tę funkcję sfinansowała [niemiecka grupa użytkowników QGIS (QGIS Anwendergruppe Deutschland e.V.)](https://qgis.de/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dodawanie informacji o układzie współrzędnych w odpowiedzi WMS GetFeatureInfo, gdy różni się on od WGS84
GeoJSON jednoznacznie wymaga użycia OGC:CRS84, ale gdy do usługi WMS w QGIS Server zostanie wysłane żądanie GetFeatureInfo jawnie wskazujące układ współrzędnych inny niż WGS84, odpowiedź będzie teraz zawierać definicję układu współrzędnych w sposób zgodny ze starszym [formatem specyfikacji GeoJSON](http://wiki.geojson.org/GeoJSON_draft_version_6#Specification), który obsługiwał wiele układów współrzędnych.

Tę funkcję sfinansowała Eurométropole de Strasbourg

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Programowalność
### Funkcja: Dodanie funkcji zastąp/ zastąp wszystko do QgsCodeEditorWidget
Nowa funkcja zastępowania pozwala zastępować pasujący tekst. Jeśli włączona jest opcja wyszukiwania za pomocą wyrażeń regularnych, przechwycone grupy ze wzorca wyrażenia regularnego można wykorzystać w tekście zastępującym, podając identyfikator liczbowy grupy (np. za pomocą `\1`).

Ponadto edytor skryptów przetwarzania został dostosowany do korzystania z klasy `QgsCodeEditorWidget` i jej funkcji.

![](images/entries/286b7da77b39735f963327f8c0c373a4530023fc.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Rejestrowanie niestandardowych źródeł przekrojów wysokościowych
Dodaliśmy nową klasę `QgsProfileSourceRegistry`, aby umożliwić programistom zarówno rdzenia, jak i wtyczek rejestrowanie źródeł profili innych niż warstwy mapy (np. opartych na usługach internetowych udostępniających profile).

Te niestandardowe źródła profili mogą generować profile wysokościowe wyświetlane w głównym panelu Profil wysokościowy oraz jako elementy układu.

W tym celu wtyczki powinny tworzyć klasę pochodną `QgsAbstractPluginSource` i przekazywać ją do rejestru za pomocą `registerProfileSource()`. Analogicznie wtyczki powinny wyrejestrowywać swoje zarejestrowane źródła za pomocą `unregisterProfileSource()` (najczęściej w swojej metodzie `unload()`).

Podobnie jak inne rejestry QGIS, rejestr źródeł profili jest dostępny z obiektu `QgsApplication`: `QgsApplication.profileSourceRegistry()`.

![Przykład niestandardowego źródła profili](images/entries/custom_profile_source.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| QGIS nie może wczytać klas obiektów z pliku .gdb z 64-bitowym identyfikatorem ObjectID | [#57471](https://github.com/qgis/QGIS/issues/57471) | Prawdopodobnie błąd już nie występuje z GDAL 3.9 |  |
| QGIS ulega awarii podczas eksportowania danych z usługi WFS do pliku DXF | [#57139](https://github.com/qgis/QGIS/issues/57139) | Nie można odtworzyć |  |
| Problemy z połączeniem WFS po aktualizacji QGIS z LTR 3.28.2 do LTR 3.34.4 | [#56931](https://github.com/qgis/QGIS/issues/56931) | To nie jest błąd QGIS |  |
| [GML] asGml3() tworzy nieprawidłowy GML dla CurvePolygon | [#57355](https://github.com/qgis/QGIS/issues/57355) | [PR #57476](https://github.com/qgis/QGIS/pull/57476) | [PR #57485](https://github.com/qgis/QGIS/pull/57485) |
| Dostawca algorytmów przetwarzania GDAL: ostrzeżenie "FutureWarning: Nie wywołano jawnie ani ogr.UseExceptions(), ani ogr.DontUseExceptions()" | [#57344](https://github.com/qgis/QGIS/issues/57344) | [PR #57477](https://github.com/qgis/QGIS/pull/57477) | Niewskazane |
| QGIS nie może tworzyć zgodnych ze specyfikacją plików GeoPackage ze znacznikami czasu UTC z oznaczeniem "Z" | [#57262](https://github.com/qgis/QGIS/issues/57262) | [PR #57483](https://github.com/qgis/QGIS/pull/57483) | [PR #57548](https://github.com/qgis/QGIS/pull/57548) |
| QGIS nie może wczytać klas obiektów z pliku .gdb z 64-bitowym identyfikatorem ObjectID | [#57471](https://github.com/qgis/QGIS/issues/57471) | [GDAL PR 9980](https://github.com/OSGeo/gdal/pull/9980) | N/A |
| [OAPIF] Pola zdefiniowane przez serwer nie są pobierane podczas tworzenia nowego obiektu | [#57486](https://github.com/qgis/QGIS/issues/57486) | [PR #57547](https://github.com/qgis/QGIS/pull/57547) | [PR #57549](https://github.com/qgis/QGIS/pull/57549) |
| QGIS3.28.15:Obiekty poligonowe z ArcGIS GDB zmieniają się w TABELĘ po edycji w QGIS | [#57536](https://github.com/qgis/QGIS/issues/57536) | [GDAL PR 10008](https://github.com/OSGeo/gdal/pull/10008) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Alessandro Pasottiego (itOpen / qcooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problem z GetFeatureInfo w QGIS Server dla warstwy WMTS | [#57441](https://github.com/qgis/QGIS/issues/57441) | [PR #57491](https://github.com/qgis/QGIS/pull/57491) | w kolejce |
| Nie można połączyć się z SQL Server w QGIS 3.34.3 | [#56136](https://github.com/qgis/QGIS/issues/56136) | Nie można odtworzyć |  |
| Adnotacje w dymkach nie uwzględniają formatowania tekstu | [#57423](https://github.com/qgis/QGIS/issues/57423) | Nie można odtworzyć |  |
| „Generuj kafelki XYZ” nie renderuje etykiet z warstw usługi kafelków wektorowych ArcGIS | [#57443](https://github.com/qgis/QGIS/issues/57443) | [PR #57517](https://github.com/qgis/QGIS/pull/57517) | w kolejce |
| Spacja po nazwie hosta w SQL Server powoduje niespójny błąd | [#57358](https://github.com/qgis/QGIS/issues/57358) | [PR #57518](https://github.com/qgis/QGIS/pull/57518) | w kolejce |
| Algorytmy przetwarzania GDAL/OGR mogą zwracać nieprawidłowy wynik bez ostrzeżenia, jeśli wejściem jest warstwa wektorowa "memory" z kolumną "fid" | [#57343](https://github.com/qgis/QGIS/issues/57343) | [PR #57522](https://github.com/qgis/QGIS/pull/57522) | w kolejce |
| sortowanie wierszy tabeli atrybutów nie działa | [#57338](https://github.com/qgis/QGIS/issues/57338) | [PR #57624](https://github.com/qgis/QGIS/pull/57624) | w kolejce |
| Nie można edytować elementów w układzie wydruku po zablokowaniu jednego z nich | [#57331](https://github.com/qgis/QGIS/issues/57331) | [PR #57543](https://github.com/qgis/QGIS/pull/57543) | w kolejce |
| QGIS 3.34 LTR nie wczytuje usług REST z nagłówkami Referer | [#57288](https://github.com/qgis/QGIS/issues/57288) | Nie można odtworzyć (w gałęzi głównej) |  |
| Nowe połączenie PostGIS/Postgres NIE zapisuje nazwy użytkownika/hasła mimo takiego żądania | [#57284](https://github.com/qgis/QGIS/issues/57284) | [PR #57544](https://github.com/qgis/QGIS/pull/57544) |  |
| Ustawienie rozmiaru czcionki etykiet na mniej niż 0.3 przy jednostkach w metrach powoduje zawieszenie QGIS | [#57336](https://github.com/qgis/QGIS/issues/57336) | [PR #57560](https://github.com/qgis/QGIS/pull/57560) |  |
| Serwer: niezgodność ID kolekcji w usłudze OAPIF/WFS3 | [#57556](https://github.com/qgis/QGIS/issues/57556) | [PR #57561](https://github.com/qgis/QGIS/pull/57561) | w kolejce |
| [Menedżer układów] Funkcja wyrażeń wordwrap nie działa, gdy element legendy jest ukryty | [#57589](https://github.com/qgis/QGIS/issues/57589) | Nie można odtworzyć (w gałęzi głównej) - zgłoszenie zamknięte przez autora |  |
| [ux][layouts] Napraw wzajemne wykluczanie stylów elementu legendy | nie zgłoszono | [PR #57605](https://github.com/qgis/QGIS/pull/57605) | N/A |
| Wynik wyrażenia nie wyświetla się do czasu otwarcia tabeli atrybutów (warstwy PostGIS) | [#57578](https://github.com/qgis/QGIS/issues/57578) | Nie można odtworzyć (w gałęzi głównej i w wersji 3.36) |  |
| QGIS Server nieprawidłowo rozmieszcza obiekty mapy w wyniku, gdy jest więcej niż jedna mapa | [#57631](https://github.com/qgis/QGIS/issues/57631) | To nie jest błąd |  |
| Aktualnie zaznaczony obiekt nadal oznaczony jako „zmodyfikowany” po zapisaniu w widoku formularza tabeli atrybutów | [#57644](https://github.com/qgis/QGIS/issues/57644) | [PR #57674](https://github.com/qgis/QGIS/pull/57674) |  |
| Ciąg znaków JSON nie jest odczytywany z GPKG | [#57673](https://github.com/qgis/QGIS/issues/57673) | [PR #57707](https://github.com/qgis/QGIS/pull/57707) | N/A |
| mapy wartości ignorują długość pola | [#57634](https://github.com/qgis/QGIS/issues/57634) | [PR #57690](https://github.com/qgis/QGIS/pull/57690) |  |
| Wyniki identyfikacji nie używają prawidłowego separatora dziesiętnego dla wartości danych rastrowych | [#57765](https://github.com/qgis/QGIS/issues/57765) | [PR #57769](https://github.com/qgis/QGIS/pull/57769) | w kolejce |
| Problem z listą rozwijaną relacji wartości — wybór na liście rozwijanej wraca do wartości domyślnej po wybraniu opcji podtypu | [#57808](https://github.com/qgis/QGIS/issues/57808) | Nie można odtworzyć (oczekiwanie na informację zwrotną) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Davida Signera (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Nieprawidłowo wyświetlany widżet akcji | [#33464](https://github.com/qgis/QGIS/issues/33464), [#57398](https://github.com/qgis/QGIS/issues/57398), [#56966](https://github.com/qgis/QGIS/issues/56966) | [PR #57475](https://github.com/qgis/QGIS/pull/57475) | Niewskazane |
| Właściwości niestandardowe variableNames i variableValues są czyszczone, gdy istnieje więcej niż jedna niestandardowa zmienna warstwy | [#57334](https://github.com/qgis/QGIS/issues/57334) | [PR #57490](https://github.com/qgis/QGIS/pull/57490) | Niewskazane |
| Wartości domyślne zależne od innych pól nie są poprawnie stosowane, gdy pole nie jest częścią formularza utworzonego w projektancie „przeciągnij i upuść” | [#57411](https://github.com/qgis/QGIS/issues/57411) | [PR #57527](https://github.com/qgis/QGIS/pull/57527) | Niewskazane |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [David Signer (OPENGIS)](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Sandro Santilliego (strk)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ulepszenia dokumentacji w drzewie kodu źródłowego | nie zgłoszono | [PR #57594](https://github.com/qgis/QGIS/pull/57594) |  |
| Konwersja na małe litery w DB Manager w QGIS nie działa | [#52898](https://github.com/qgis/QGIS/issues/52898) | [PR #57645](https://github.com/qgis/QGIS/pull/57645) |  |
| Typ "money" (postgresql) interpretowany jako ciąg znaków | [#25529](https://github.com/qgis/QGIS/issues/25529) | [PR #57513](https://github.com/qgis/QGIS/pull/57513) |  |
| Napraw uruchamianie testów w kontenerach przy użyciu narzędzia podman | [#57724](https://github.com/qgis/QGIS/issues/57724) | [PR #57688](https://github.com/qgis/QGIS/pull/57688) |  |
| QGIS 3.34 nie potrafi rozpoznać relacji PostgreSQL utworzonych przy użyciu kluczy złożonych | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Napraw wykrywanie kluczy złożonych w PostgreSQL | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Nie można zmienić zasięgu danych pobranych z kolumny typu GEOGRAPHY w PostGIS | [#30294](https://github.com/qgis/QGIS/issues/30294) | [PR #57514](https://github.com/qgis/QGIS/pull/57514) |  |
| Test test_core_project kończy się niepowodzeniem, jeśli TMPDIR ma wartość inną niż /tmp | [#57610](https://github.com/qgis/QGIS/issues/57610) | [PR #57606](https://github.com/qgis/QGIS/pull/57606) |  |
| Testy tworzą katalogi w ~/.local/share | [#50587](https://github.com/qgis/QGIS/issues/50587) |  |  |
| Katalog /tmp pełen plików tymczasowych QGIS po uruchomieniu ctest | [#48884](https://github.com/qgis/QGIS/issues/48884) |  |  |
| test_provider_postgresprovider TestPyQgsPostgresProvider.testExtent nie sprawdza zasięgu | [#57818](https://github.com/qgis/QGIS/issues/57818) | [PR #57829](https://github.com/qgis/QGIS/pull/57829) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Sandro Santilli (strk)](https://strk.kbt.io/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Zapobieganie awarii w podsumowaniu, gdy lista błędów jest pusta | nie zgłoszono | [PR #57658](https://github.com/qgis/QGIS/pull/57658) | [PR #57661](https://github.com/qgis/QGIS/pull/57661) |
| Symbol maskujący bieżącej warstwy nie jest wyświetlany w panelu stylu | [#57248](https://github.com/qgis/QGIS/issues/57248) | [PR #57679](https://github.com/qgis/QGIS/pull/57679) | [PR #57783](https://github.com/qgis/QGIS/pull/57783) |
| Maskowanie linii znaczników nie działa na wydrukach układów ani przy eksporcie do PDF | [#57564](https://github.com/qgis/QGIS/issues/57564) | [PR #57694](https://github.com/qgis/QGIS/pull/57694) |  |
| Awaria QGIS podczas digitalizacji linii | [#57617](https://github.com/qgis/QGIS/issues/57617) | Nie można odtworzyć |  |
| Awaria podczas uruchamiania narzędzia Kontrola topologii w celu sprawdzenia wprowadzonych poprawek. | [#53425](https://github.com/qgis/QGIS/issues/53425) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Awarie narzędzia Kontrola topologii | [#57627](https://github.com/qgis/QGIS/issues/57627) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Debian sid, Qt6: kompilacja kończy się błędem podczas budowania powiązań Pythona za pomocą sip | [#57760](https://github.com/qgis/QGIS/issues/57760) | problem po stronie zależności, oczekiwanie na odpowiedź na liście dyskusyjnej PyQt/sip |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| narzędzie kopiowania/wklejania obiektów ustawia wartość 0 w polach liczb całkowitych/dziesiętnych obiektu docelowego, jeśli pola obiektu źródłowego mają wartość NULL | [#57710](https://github.com/qgis/QGIS/issues/57710) | [PR #57851](https://github.com/qgis/QGIS/pull/57851) | [PR #57855](https://github.com/qgis/QGIS/pull/57855) |
| Nie można wyeksportować warstwy Postgres z wieloma kolumnami geometrii | [#57757](https://github.com/qgis/QGIS/issues/57757) | To nie jest błąd |  |
| Narzędzie georeferencji: domyślna nazwa eksportu ze znakiem diakrytycznym w języku francuskim (_modifié) | [#55389](https://github.com/qgis/QGIS/issues/55389) | [Transifex](https://app.transifex.com/qgis/QGIS/translate/#fr/$/412589941?q=text%3A_modified) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| qgsabstractmaterialsettings: Obsługa zaznaczenia w addParametersToEffect | nie zgłoszono | [PR #57803](https://github.com/qgis/QGIS/pull/57803) | nie przeniesiono do starszej wersji |
| qgs3daxis: Naprawa wybierania ścian sześcianu | nie zgłoszono | [PR #57848](https://github.com/qgis/QGIS/pull/57848) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.34 (GitHub) |
| --- | --- | --- | --- |
| Naprawa błędów związanych z eksportem wektorowym z maskowaniem selektywnym | [#50734](https://github.com/qgis/QGIS/issues/50734) | [PR #57843](https://github.com/qgis/QGIS/pull/57843) | Zbyt daleko idące zmiany |
| Naprawa błędów związanych z eksportem wektorowym z maskowaniem selektywnym | [#54788](https://github.com/qgis/QGIS/issues/54788) | [PR #57703](https://github.com/qgis/QGIS/pull/57703) | Zbyt daleko idące zmiany |
| Naprawa błędów związanych z eksportem wektorowym z maskowaniem selektywnym | [PR #57623](https://github.com/qgis/QGIS/pull/57623) | Zbyt daleko idące zmiany |  |
| Naprawa błędów związanych z eksportem wektorowym z maskowaniem selektywnym | [PR #57498](https://github.com/qgis/QGIS/pull/57498) | Zbyt daleko idące zmiany |  |
| Naciśnięcie klawisza Escape powinno wyczyścić bieżące wyniki identyfikacji | [#47984](https://github.com/qgis/QGIS/issues/47984) | [PR #57774](https://github.com/qgis/QGIS/pull/57774) | N/A |
| Naprawa błędnego wyświetlania niektórych map wektorowych GRASS jako zestawów danych | nie zgłoszono | [PR #57780](https://github.com/qgis/QGIS/pull/57780) | [PR #57786](https://github.com/qgis/QGIS/pull/57786) |
| Nie próbuj wczytywać ciągów znaków opisujących zasięg jako warstw | [#57758](https://github.com/qgis/QGIS/issues/57758) | [PR #57772](https://github.com/qgis/QGIS/pull/57772) | [PR #57787](https://github.com/qgis/QGIS/pull/57787) |
| Ograniczenie klasyfikacji ze stałym interwałem do generowania najwyżej 999 klas | [PR #50290](https://github.com/qgis/QGIS/pull/50290) | [PR #57722](https://github.com/qgis/QGIS/pull/57722) | Niewskazane |
| Zaprzestanie prób łączenia widżetu z warstwami kafelków wektorowych o wartości null | nie zgłoszono | [PR #57721](https://github.com/qgis/QGIS/pull/57721) | N/A |
| Wyłączenie niezasadnego ostrzeżenia „Nie znaleziono stylu w bazie danych” podczas dodawania warstw kafelków wektorowych | nie zgłoszono | [PR #57714](https://github.com/qgis/QGIS/pull/57714) | Niewskazane |
| Zastąpienie ustawienia domyślnego rozszerzenia w przetwarzaniu ustawieniem tekstowym | [#57676](https://github.com/qgis/QGIS/issues/57676) | [PR #57702](https://github.com/qgis/QGIS/pull/57702) | Niewskazane |
| Naprawa błędnych prób wczytywania wyników modeli do projektów | [#57698](https://github.com/qgis/QGIS/issues/57698) | [PR #57701](https://github.com/qgis/QGIS/pull/57701) | [PR #57715](https://github.com/qgis/QGIS/pull/57715) |
| Naprawiono błąd, przez który okno dialogowe dodawania obiektu nie przywracało swojego położenia przy wyświetlaniu w trybie modalnym | nie zgłoszono | [PR #57686](https://github.com/qgis/QGIS/pull/57686) | [PR #57700](https://github.com/qgis/QGIS/pull/57700) |
| Naprawiono działanie akcji "otwórz w zewnętrznym edytorze" w edytorze skryptów Pythona | nie zgłoszono | [PR #57682](https://github.com/qgis/QGIS/pull/57682) | Niewskazane |
| Naprawiono niedziałające pobieranie z wyprzedzeniem dla warstw rastrowych | nie zgłoszono | [PR #57663](https://github.com/qgis/QGIS/pull/57663) | [PR #57667](https://github.com/qgis/QGIS/pull/57667) |
| Naprawiono brak informacji o typie pola m.in. w podpowiedziach poziomego nagłówka tabeli atrybutów | nie zgłoszono | [PR #57621](https://github.com/qgis/QGIS/pull/57621) | Niewskazane |
| Zrezygnowano z prób rysowania na obrazie indeksowanym | nie zgłoszono | [PR #57601](https://github.com/qgis/QGIS/pull/57601) |  |
| Ograniczono wartości dla funkcji set_color_part do dopuszczalnego zakresu, aby uniknąć ostrzeżeń Qt po podaniu wartości spoza tego zakresu | nie zgłoszono | [PR #57600](https://github.com/qgis/QGIS/pull/57600) |  |
| Dodano kilka testów renderowania tekstu ze znacznikami RTL | [Propozycja zmian #57586](https://github.com/qgis/QGIS/pull/57586) |  |  |
| Naprawiono orientację zależną od obrotu przy włączonym etykietowaniu HTML | nie zgłoszono | [Propozycja zmian #57582](https://github.com/qgis/QGIS/pull/57582) | Zbyt daleko idące zmiany |
| Naprawiono ignorowanie rozmiaru czcionki określonego na podstawie danych przy włączonym etykietowaniu HTML | nie zgłoszono | [Propozycja zmian #57582](https://github.com/qgis/QGIS/pull/57582) | Zbyt daleko idące zmiany |
| Nie ustawiaj @value na wysokość wiersza podczas obliczania wyrównania tekstu wielowierszowego | nie zgłoszono | [Propozycja zmian #57582](https://github.com/qgis/QGIS/pull/57582) | Zbyt daleko idące zmiany |
| Nie próbuj wczytywać ciągów znaków definiujących układy współrzędnych jako warstw mapy | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57508](https://github.com/qgis/QGIS/pull/57508) | [PR #57541](https://github.com/qgis/QGIS/pull/57541) |
| Nie próbuj wczytywać ciągów znaków definiujących układy współrzędnych jako warstw mapy | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57576](https://github.com/qgis/QGIS/pull/57576) | [PR #57579](https://github.com/qgis/QGIS/pull/57579) |
| Napraw narzędzie przedłużania linii, gdy układ współrzędnych warstwy != układ współrzędnych mapy | [#49267](https://github.com/qgis/QGIS/issues/49267) | [PR #57575](https://github.com/qgis/QGIS/pull/57575) |  |
| Napraw nieprawidłowe rysowanie otoczek dla elementu etykiety HTML | nie zgłoszono | [PR #57551](https://github.com/qgis/QGIS/pull/57551) | [PR #57571](https://github.com/qgis/QGIS/pull/57571) |
| Napraw resetowanie rozmiarów masek etykiet do 0 | nie zgłoszono | [PR #57555](https://github.com/qgis/QGIS/pull/57555) | [PR #57569](https://github.com/qgis/QGIS/pull/57569) |
| Napraw pozycje tabulatorów w tekście legendy | [#56981](https://github.com/qgis/QGIS/issues/56981) | [PR #57554](https://github.com/qgis/QGIS/pull/57554) | N/A |
| Naprawiono błąd, przez który kolory nowych kategorii diagramów nie były wybierane losowo | [#56862](https://github.com/qgis/QGIS/issues/56862) | [PR #57532](https://github.com/qgis/QGIS/pull/57532) | [PR #57539](https://github.com/qgis/QGIS/pull/57539) |
| Zapewniono widoczność ikon w polach kombi stylu wypełnienia i obrysu w ciemnych motywach | nie zgłoszono | [PR #57506](https://github.com/qgis/QGIS/pull/57506) | [PR #57510](https://github.com/qgis/QGIS/pull/57510) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
