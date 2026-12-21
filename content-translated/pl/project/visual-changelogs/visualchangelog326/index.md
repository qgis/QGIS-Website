---
HasBanner: false
draft: false
releaseDate: '2022-06-17'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.26
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.26{#changelog326 }
![obraz1](images/projects/916ce336f8f5939eb158506ea38290af6f1ce0f0.png)

Data wydania: 2022-06-17

Bogate w funkcje wydanie QGIS 3.26 Buenos Aires zawiera wiele udoskonaleń zaawansowanych funkcji podstawowych. Obejmują one liczne usprawnienia możliwości 3D, ulepszone narzędzia do pracy z chmurami punktów oraz nowy mechanizm rysowania profili, który umożliwia tworzenie przekrojów i profili wysokościowych. Co najlepsze, nowy mechanizm korzysta z natywnych możliwości renderowania QGIS i ma wbudowaną obsługę wszystkich opcji stylizacji, symbolizacji i właściwości sterowanych danymi, które tak dobrze znamy i lubimy!

Aby szybko zapoznać się ze wszystkimi nowymi funkcjami, możesz obejrzeć film z najważniejszymi nowościami w serwisie YouTube pod adresem <https://youtu.be/pZmrw_zR7sA>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/pZmrw_zR7sA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Społeczność QGIS angażowała się również w różne kampanie finansowania społecznościowego i [wydarzenia Open Day](https://github.com/qgis/QGIS/wiki#qgis-open-day), a rozwój [ekosystemu STAC](https://medium.com/radiant-earth-insights/stac-updates-february-2022-e02a194861e) zaowocował inicjatywami współpracy między instytucjami. Do ich rezultatów należy [wtyczka STAC Browser do QGIS](https://stac-utils.github.io/qgis-stac-plugin/), dzięki której tworzenie [mozaik rastrowych](https://www.youtube.com/watch?v=se2Xd7CKhHg) z danych obserwacji Ziemi przy użyciu otwartego oprogramowania i otwartych danych staje się niemal banalnie proste. Dostępny jest też nowy [internetowy panel analityczny](https://blog.qgis.org/2022/06/16/qgis-userbase-analytics/), który zbiera informacje z kanału aktualności QGIS, aby spróbować pokazać, jak i gdzie używany jest QGIS, dostarczając cennych informacji programistom i społeczności QGIS.

Chcemy również serdecznie podziękować programistom, autorom dokumentacji, testerom i wielu innym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstawać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualny wykaz darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projektu, odwiedź naszą stronę członków wspierających, aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — wszystkim naszym sponsorom serdecznie dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie musisz nic płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania, niezależnie od ich sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do powstania lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Zmiany naruszające kompatybilność
### Funkcja: usunięcie obsługi DB2
Dostawca danych DB2 od kilku wydań był oznaczony jako niezalecany i ukryty w interfejsie QGIS. Ponieważ nie zgłosił się nikt chętny do jego utrzymywania, został usunięty i nie będzie już dostępny w QGIS.
## Narzędzia mapy
### Funkcja: Zaznaczanie wszystkich obiektów według wartości atrybutu z panelu Wyniki identyfikacji
Narzędzia wyników identyfikacji udostępniają teraz w menu kontekstowym wartości pola atrybutu opcję, która pozwala szybko zaznaczyć wszystkie obiekty w danej warstwie o pasującej wartości.

![obraz3](images/entries/d2f2d4bf5b05b7e21aa6ff0957ad8be8ccda082f.gif)

Tę funkcję sfinansowała firma [Camptocamp](https://www.camptocamp.com)

Tę funkcję opracował [Ismail Sunni](https://github.com/ismailsunni)
## Interfejs użytkownika
### Funkcja: Kolejność współrzędnych zgodna z układem współrzędnych
QGIS stosuje teraz kolejność współrzędnych właściwą dla układu współrzędnych projektu podczas wyświetlania współrzędnych na pasku stanu (oraz w wynikach identyfikacji). We właściwościach projektu dodano ustawienie, które pozwala użytkownikom w razie potrzeby zastąpić tę kolejność wybraną kolejnością współrzędnych (x/y lub y/x).

Oznacza to konkretnie, że w projektach z geograficznym układem współrzędnych, takim jak EPSG:4326, współrzędne będą teraz wyświetlane w kolejności szerokość/długość geograficzna zamiast długość/szerokość geograficzna (chyba że dany układ współrzędnych ma inną domyślną kolejność).

![obraz4](images/entries/7dada94231069c7f647d9a4a239d57506ad14bfd.gif)

Tę funkcję sfinansowała firma SevenCs GmbH

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Zaznaczanie obiektów na podstawie symboli opartych na wyrażeniach
Do menu kontekstowego otwieranego prawym przyciskiem myszy na symbolach klas w legendzie dodano działanie \"Zaznacz obiekty\". Pozwala ono szybko zaznaczyć wszystkie obiekty w warstwie, które odpowiadają danej klasie symbolu w symbolizacji skategoryzowanej, stopniowanej i opartej na regułach.

![obraz5](images/entries/965a5e626ced053fd00fc33288c17330b7f920a0.gif)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Kopiowanie wartości z podglądu wyrażenia do schowka
Do interfejsu kreatora wyrażeń dodano nowy przycisk, który umożliwia skopiowanie wartości z pola podglądu wyrażenia do schowka.

![obraz6](images/entries/0ecfdc2b0f6dae82ab5650f4d1d97d37df33aee4.gif)

Ta funkcja została sfinansowana przez [Camptocamp](https://www.camptocamp.com/)

Tę funkcję opracował [Ismail Sunni](https://github.com/ismailsunni)
### Funkcja: Opcja synchronizacji panelu statystyk z wyborem warstwy
Do panelu statystyk dodano pole wyboru \"Synchronizuj z TOC\", które umożliwia automatyczną synchronizację panelu z listą warstw w drzewie warstw, tak aby statystyki obliczane i wyświetlane w panelu dotyczyły aktywnej warstwy.

Ostatnio zdefiniowane wyrażenie służące do obliczania statystyk dla warstwy będzie zachowywane niezależnie dla każdej warstwy.

![obraz7](images/entries/0075fa6cc3b8410072eeec8bb43ac4cef4c38e61.webp)

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
### Funkcja: Obsługa rolki myszy w przyciskach koloru i symbolu
Obracanie rolką myszy, gdy kursor znajduje się nad warstwą symbolu, automatycznie zmienia teraz jeden z atrybutów stylu, co usprawnia dostosowywanie typowych reguł symbolizacji. Funkcja ta wpływa na różne style symboli w różny sposób, zależnie od wybranego elementu interfejsu.
- W przypadku symboli znaczników rozmiar znacznika zwiększa się / zmniejsza się
- W przypadku symboli liniowych szerokość linii zwiększa się / zmniejsza się

Ponadto obracanie rolką myszy, gdy kursor znajduje się nad symbolem koloru, zwiększa / zmniejsza krycie koloru.

![obraz8](images/entries/ab668355973259b389bd2623c4b1ba01b5e8f237.gif)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Dostępność
### Funkcja: Przewijanie tabeli w poziomie za pomocą shift+rolka myszy
Tabele atrybutów można teraz przewijać w poziomie za pomocą kombinacji Shift+ rolka myszy, zamiast domyślnie przewijać je w pionie.

Odpowiada to zachowaniu LibreOffice i pozwala wygodnie i szybko przewijać tabele w poziomie, gdy mysz nie ma osobnej rolki do przewijania w poziomie.

![obraz9](images/entries/7bf2a8d0d0500149ed7b1cb5edb22b8cd6258c86.gif)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Styl
### Funkcja: Nowy typ symbolu \"Animowany znacznik\"
Nowy typ symbolu punktowego umożliwia renderowanie punktów za pomocą animowanego znacznika wykorzystującego animację gif, webp lub mng. Dostępne są ustawienia pliku znacznika, rozmiaru, kąta i liczby klatek na sekundę.

Animowane symbole są obsługiwane na dwa sposoby.
- Jeśli mapa NIE jest traktowana jako animacja (tj. jest to zwykły projekt QGIS), klatka do wyrenderowania będzie wyznaczana wyłącznie na podstawie bieżącego znacznika czasu.
- Jeśli sama mapa jest traktowana jako animacja, klatka renderowana dla animowanego znacznika jest wyznaczana na podstawie klatki animacji mapy i liczby klatek na sekundę. Dzieje się tak, gdy kontroler czasowy jest ustawiony w trybie Animacja. W takim przypadku animowane znaczniki będą podążać za animacją kontrolera czasowego, np. zatrzymywać się po wstrzymaniu animacji, przechodzić do kolejnych klatek wraz z animacją itd. Tryb ten ma również zastosowanie podczas eksportowania animacji z kontrolera czasowego i jest używany, gdy wtyczka jawnie ustawia właściwości określające liczbę klatek na sekundę i bieżącą klatkę.

![obraz10](images/entries/e5330839c8c13220ccbbb2ea1c5fc556548a21be.gif)

Tę funkcję sfinansowała firma [North Road Consulting](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Możliwość animowania dowolnego symbolu
Użytkownicy mogą teraz wskazać, że symbol ma być traktowany jako animowany, za pomocą nowej opcji \"Ustawienia animacji\" w menu Zaawansowane widżetu symbolu.

Ten panel ustawień umożliwia użytkownikom włączenie animacji symbolu i ustawienie określonej liczby klatek na sekundę, z jaką symbol ma być przerysowywany. Po włączeniu animacji zmienną \@symbol_frame można wykorzystać w dowolnej właściwości symbolu definiowanej na podstawie danych, aby animować tę właściwość.

Na przykład ustawienie obrotu symbolu za pomocą poniższego wyrażenia opartego na danych spowoduje, że symbol będzie się obracał z upływem czasu, z prędkością zależną od częstotliwości odświeżania symbolu.

    @symbol_frame % 360
    
![obraz11](images/entries/c5c8938147137d9264d57a56c00548cc535cdaa2.gif)

Tę funkcję sfinansowała firma [North Road Consulting](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Dodanie nowej metody klasyfikacji \"Stały interwał\"
Umożliwia użytkownikom wyznaczanie granic przedziałów w symbolizacji stopniowanej poprzez określenie szerokości przedziałów (zamiast całkowitej liczby klas).

![obraz13](images/entries/5f4efe2866e8ba166c3948fb22946ec1ed3fa02b.gif)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Panel niestandardowego wzoru kreskowania wyświetla całkowitą długość wzoru
Panel niestandardowego wzoru kreskowania wyświetla teraz całkowitą długość wzoru, ułatwiając użytkownikom dopasowanie jej do rozmiarów innych części symbolu.

![obraz14](images/entries/201cc3be8689d55102c675c4af0ffdf4204c2a2b.webp)

Tę funkcję sfinansowała firma [North Road Consulting](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Wybór kategorii stylu przy zapisywaniu stylów w bazie danych
QGIS obsługuje zapisywanie stylów warstw w źródłowej bazie danych lub w lokalnej bazie stylów. Następnie QGIS umożliwia używanie tych stylów jako domyślnego stylu warstwy lub udostępnianie ich za pośrednictwem menedżera stylów.

W poprzednich wydaniach QGIS proces ten zapisywał w bazie danych wszystkie dostępne kategorie stylu, jednak nowa funkcja pozwala użytkownikom wybrać konkretne kategorie do zapisania, zapewniając przy zapisywaniu stylów w źródłach bazodanowych podobną elastyczność, jaka wcześniej była dostępna tylko dla formatów stylów QML i SLD.

![obraz15](images/entries/0bd238b2326485fe91d8dd6f2aa8956e5534a5e3.webp)

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
## Etykietowanie
### Funkcja: Oparte na danych sterowanie typem zakotwiczenia na linii
Umożliwia oparty na danych wybór typu zakotwiczenia: \'wskazówka\' lub \'ścisły\'.

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Sterowanie położeniem punktu zakotwiczenia etykiety względem pozycji tekstu
Dostępne jest teraz ustawienie pozwalające określić, która część tekstu etykiet linii (początek, środek czy koniec) odpowiada punktowi zakotwiczenia określonemu w ustawieniach rozmieszczania etykiet. Pozwala to precyzyjniej rozmieszczać etykiety zgodnie z konkretnymi wymaganiami, na przykład wyrównać koniec tekstu etykiety do określonego punktu na obiekcie liniowym.

We wcześniejszych wydaniach QGIS etykiety były zawsze wyśrodkowane względem punktu zakotwiczenia na linii, z wyjątkiem etykiet zakrzywionych, w których do określenia orientacji punktu zakotwiczenia używano początku etykiety.

Dodano również nową opcję \"Zgodnie z rozmieszczeniem\", dzięki której punkt zakotwiczenia tekstu zależy od ustawienia rozmieszczenia wzdłuż linii. Opcja ta próbuje automatycznie określić odpowiednie wyrównanie na podstawie rozmieszczenia etykiety na obiekcie i działa następująco:
- W przypadku etykiet zakotwiczonych blisko początku linii (0-25%) punktem zakotwiczenia będzie **początek** tekstu etykiety
- W przypadku etykiet zakotwiczonych blisko końca linii (75-100%) punktem zakotwiczenia będzie **koniec** tekstu etykiety
- W przypadku punktów zakotwiczenia położonych między 25 a 75% długości linii punktem zakotwiczenia będzie **środek** tekstu etykiety

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com/slyr/)
### Funkcja: Interaktywne przesuwanie zakrzywionych etykiet obiektów liniowych wzdłuż tych obiektów
Położenie tekstu zakrzywionych etykiet można teraz zmieniać za pomocą interaktywnego narzędzia \"Przesuń etykiety\".

![obraz16](images/entries/31ad531d280be178c752850a8860a95f2b8c3bf2.gif)

Tę funkcję sfinansowało miasto Fryburg Bryzgowijski

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Renderowanie
### Funkcja: Przepróbkowanie w dostawcy WMS
Po wprowadzeniu w QGIS 3.24 możliwości przekształcania kafelków rastrowych WMS w dane wysokościowe QGIS rozszerzono o różne metody przepróbkowania, aby ograniczyć artefakty renderowania źródeł NMT z WMS, takie jak pikselizacja występująca przy renderowaniu cieniowania.

![obraz17](images/entries/60b9ae3354e9c6e2086986aee3b0828dc738187f.gif)

Tę funkcję sfinansowała firma [Maptiler](https://www.maptiler.com/)

Tę funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Funkcja: Wektoryzacja maskowania selektywnego
W QGIS wprowadzono funkcję maskowania selektywnego w [wersji 3.12](https://changelog.qgis.org/en/qgis/version/3.12/#selective-masking), jednak jej implementacja opierała się na rasteryzacji wynikowych map, przez co nie nadawała się do niektórych prac kartograficznych.

Ta długo oczekiwana funkcja realizuje maskowanie selektywne w sposób, który wektoryzuje odpowiednie maskowane lub przycięte obiekty wszędzie tam, gdzie to możliwe, umożliwiając uzyskanie wysokiej jakości wyników wektorowych dla map SVG i PDF wykorzystujących funkcje maskowania w QGIS.

Zaimplementowano to zgodnie z [QEP 186](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/186).

![obraz18](images/entries/c717fac5bdd68a9f803738c77a5637fc070823e0.webp)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Funkcje 3D
### Funkcja: Obsługa przezroczystości materiału Phonga w 3D
Umożliwia renderowanie półprzezroczystych obiektów w 3D. W widżecie materiału Phonga dostępny jest suwak krycia z domyślną wartością 100% (pełna nieprzezroczystość).

![obraz19](images/entries/38a2c9b60971a3056d2749373b2153e59eb0b3e1.webp)

Tę funkcję sfinansowała [szwedzka grupa użytkowników QGIS.](https://www.qgis.se/)

Funkcja została opracowana przez [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Funkcja: Mapy 3D dziedziczą ustawienia terenu z projektu
Nowa mapa 3D utworzona w projekcie domyślnie korzysta z tych samych ustawień terenu, które zdefiniowano dla projektu. Ułatwia to tworzenie i usuwanie map 3D bez konieczności ponownego konfigurowania ich ustawień terenu za każdym razem.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Synchronizacja nawigacji 2D i 3D
Nowe ustawienie \"Synchronizacja nawigacji\" dla ramek map 3D umożliwia automatyczną synchronizację zasięgu głównego widoku mapy 2D i obszaru widoku 3D zgodnie z różnymi ustawieniami nawigacji.
- Opcja 1: Po każdym przesunięciu kamery w widoku 3D zasięg głównego widoku mapy (2D) zostanie ustawiony na oglądany obszar
- Opcja 2: Każda zmiana położenia w głównym widoku mapy (2D) spowoduje zmianę orientacji kamery 3D tak, aby pokazywała z góry w przybliżeniu ten sam zasięg (widok nadirowy)
- Opcja 3: W głównym widoku mapy (2D) zostanie narysowany obszar w kształcie trapezu przedstawiający pole widzenia z ramki mapy 3D

Dostępne są także akcje umożliwiające szybkie włączanie i wyłączanie tych ustawień.

![obraz20](images/entries/9438a5861c6891d7123bdba4918fd4cd9da82343.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Funkcja została opracowana przez [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Funkcja: Oś 3D w przeglądarce map 3D
Do przeglądarki map 3D dodano adnotację osi 3D, która ułatwia użytkownikom orientację widoku względem danych.

Dodatek ten obejmuje różne elementy sterujące i ustawienia umożliwiające:
- Wyświetlanie osi X/Y/Z lub kierunków północ/wschód/południe/zachód na podstawie układu współrzędnych (CRS) ramki
- Wyświetlanie sześcianu z opisanymi ścianami zamiast typowych strzałek osi

![obraz21](images/entries/bc7d732eed29aa4c9cd5a3888d2b80262960f41a.gif)

Tę funkcję opracował [benoitdm-oslandia](https://github.com/benoitdm-oslandia)
## Chmury punktów
### Funkcja: Triangulacja chmury punktów w widokach 3D
QGIS może teraz renderować warstwy chmur punktów w widoku 3D jako ciągłą powierzchnię uzyskaną przez triangulację 2.5D.

Triangulację konfiguruje się za pomocą pola wyboru w ustawieniach stylu 3D, a ustawienia konfiguracji umożliwiają wykluczenie trójkątów, których szerokość lub wysokość przekracza progi określone przez użytkownika.

Ta triangulacja jest dostępna dla wszystkich stylów renderowania chmur punktów 3D, w tym koloru unikalnego, rampy kolorów, klasyfikacji i RGB.

![obraz22](images/entries/4b103066398ae065f4e3eb1e898356fceda8ef1d.webp)

Tę funkcję opracował [Vincent Cloarec](https://github.com/vcloarec)
### Funkcja: Obsługa formatu Cloud Optimized Point Clouds (COPC)
QGIS obsługuje teraz odczyt chmur punktów w formacie Cloud Optimized Point Clouds z lokalnych i zdalnych źródeł danych.

Więcej informacji o formacie COPC znajdziesz na stronie <https://copc.io/>.

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracowano w [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk/)
### Funkcja: Filtrowanie chmur punktów
Dodano obsługę filtrowania warstw chmur punktów, w tym graficzne narzędzie do tworzenia zapytań. Wyrażenia filtrujące umożliwiają warunkowe wyświetlanie punktów chmury w widokach 2D i 3D na podstawie współrzędnych xyz i/lub atrybutów LAS.

![obraz23](images/entries/a86ac2e8e5f5f1dbdc9630e2b71d4e62686362d9.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracowano w [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Funkcja: Synchronizacja stylów chmur punktów
Nowy styl \"Zgodnie z mechanizmem renderującym 2D\" w symbolizacji chmur punktów 3D umożliwia synchronizację symbolu 3D warstwy chmury punktów z jego odpowiednikiem 2D. Wszelkie zmiany w symbolizacji 2D będą automatycznie stosowane w symbolizacji 3D.

![obraz12](images/entries/9fde94a418b67018b72ad7d0e71c01cf9bc19afa.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracowano w [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Funkcja: Ulepszenia mechanizmu renderującego według klas
Mechanizm renderujący chmury punktów według klas został ulepszony i teraz umożliwia:
- Wyświetlanie tylko klas występujących w zestawie danych (zamiast listy zapisanej na stałe w kodzie) oraz wyświetlanie również klas niestandardowych
- Wyświetlanie procentowego udziału punktów dla każdej klasy
- Obsługę również innych atrybutów (numeru odbicia, liczby odbić, źródła punktu i kilku innych klas)

![obraz55](images/entries/74d4c97f9c4d402e928893c88f331e9.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracowano w [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
## Układy wydruku
### Funkcja: Stosowanie ustawień czcionki ze stylizacji warunkowej warstwy w tabelach atrybutów w układach
Wcześniej w tabelach atrybutów w układach stosowano jedynie ustawienia koloru czcionki i koloru tła z reguł stylizacji warunkowej. Teraz z reguł warunkowych stosowane są również dodatkowe ustawienia stylizacji, takie jak rodzina czcionki, pogrubienie, kursywa, przekreślenie i podkreślenie.

![obraz24](images/entries/a15e95f80ef5f86dd2de37e4e1642984db89f8a9.gif)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Nadpisywanie właściwości podziałki na podstawie danych
Dodaje możliwość nadpisywania ustawień podziałki w układzie na podstawie danych. Ta funkcja jest przydatna podczas generowania atlasu, gdy obiekt atlasu zawiera skalę w jednym z pól. Ta wartość może sterować mapą, ale nie podziałką. Zmiana realizuje zgłoszenie #48084 i pozwala sterować właściwościami podziałki na podstawie danych obiektu atlasu.

![obraz56](images/entries/d3e680f3e4facc9078e4755045152d57f7dc680f.webp)

Tę funkcję opracował [Ethan Snyder](https://github.com/esnyder-rve)
## Wyrażenia
### Funkcja: Operatory Between/Not between
QGIS obsługuje teraz operatory `BETWEEN` i `NOT BETWEEN` w klauzulach wyrażeń, podobnie jak w SQL.

![obraz25](images/entries/01fbc5c6454d48b126daa9597332ca8e94811608.gif)

Tę funkcję sfinansował kanton Solura

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Statyczna zmienna elementu nadrzędnego w funkcjach agregujących w wyrażeniach
We wcześniejszych wersjach QGIS wyrażenia agregujące nie przekazywały parametrów obiektu nadrzędnego jako zmiennych statycznych, co uniemożliwiało wykonywanie tych wyrażeń przez dostawcę danych (np. PostgreSQL). Ta zmiana znacznie zwiększy wydajność wielu wyrażeń agregujących. Na przykład w wyrażeniu agregującym:

`IF(aggregate(layer:='parks',aggregate:='count', expression:= 't_id', filter:=intersects( $geometry, geometry(@parent))) < 1, 'FALSE', 'TRUE')`

Filtr `intersects( $geometry, geometry(@parent))` będzie wykonywany bezpośrednio przez dostawcę danych.

Tę funkcję sfinansował [Urząd Geoinformacji Kantonu Szafuza](https://agi.sh.ch)

Tę funkcję opracował [David Signer](https://github.com/signedav)
## Wektoryzacja
### Funkcja: Dodanie pola wyboru wyłączającego automatyczne otwieranie panelu narzędzia wierzchołków
Panel narzędzia wierzchołków ma teraz nowe pole wyboru \"Automatycznie otwieraj tabelę\", które jest domyślnie zaznaczone i zachowuje dotychczasowe zachowanie.

Jeśli użytkownik odznaczy to pole, automatyczne otwieranie i zamykanie panelu edytora wierzchołków zostanie wyłączone, a panel będzie działać tak samo jak każdy inny panel QGIS.

Jest to przydatne w sytuacjach, gdy:
- Użytkownik prowadzi edycję w trybie pełnoekranowym z ukrytymi panelami i nie chce, aby panel edytora wierzchołków ciągle sam się otwierał
- Użytkownik ma mocno dostosowany układ paneli ułożonych jeden nad drugim, zgrupowanych w kartach lub rozmieszczonych w innych miejscach i nie chce, aby panel edytora wierzchołków ciągle się pojawiał i znikał, powodując zmianę rozmieszczenia pozostałych paneli

Jeśli użytkownik wyłączył automatyczne otwieranie tabeli, panel można zamknąć i nie pojawi się on od razu po przełączeniu na narzędzie wierzchołków. Panel można następnie otworzyć ponownie za pomocą standardowego menu Widok - Panele (lub klikając pasek narzędzi prawym przyciskiem myszy), LUB za pomocą nowej akcji \"Pokaż edytor wierzchołków\", dodanej do menu rozwijanego przycisku edytora wierzchołków na pasku narzędzi.

![obraz26](images/entries/b8569c513e1dffa0fabb253e8074588d44cce5eb.gif)

Tę funkcję sfinansowała firma SevenCs GmbH

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Integracja narzędzi mapowych do rysowania kształtów z digitalizacją obiektów
Narzędzia do rysowania kształtów zostały rozszerzone i zintegrowane z funkcjami narzędzi digitalizacji, co pozwala używać narzędzi mapowych do wykonywania operacji digitalizacji z wykorzystaniem kształtów.

Obejmuje to obsługę digitalizacji z wykorzystaniem takich elementów jak:
- Odcinki proste
- Ciągi łuków kołowych
- Tryb strumieniowy
- Kształty

Umożliwia to korzystanie z operacji dodawania części, dodawania pierścienia lub dowolnych innych operacji digitalizacji w połączeniu z narzędziami kształtów w ramach digitalizacji hybrydowej, na przykład używanie narzędzi ciągu łuków kołowych lub prostokąta do tworzenia pierścieni w istniejących obiektach powierzchniowych.

Wymagało to znacznej refaktoryzacji i przeniesienia kodu z `QgsMapToolDigitizeFeature` do `QgsMapToolCapture`.

![obraz27](images/entries/c0a8faef50107305ea8a04e92f68f9d7518507ff.gif)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
### Funkcja: Nowe ograniczenia w panelu zaawansowanej digitalizacji
Panel zaawansowanej digitalizacji zawiera teraz dwa dodatkowe miękkie ograniczenia (prowadnice przyciągania), które pozwalają użytkownikom przechwytywać pozycje względem istniejących obiektów. Ograniczenia te można opcjonalnie włączyć. Są to:
- **Przedłużenie linii**: QGIS udostępni ograniczenie biegnące wzdłuż przedłużenia linii, na podstawie orientacji odcinka określonej przez wybrany wierzchołek
- **Wierzchołek XY**: QGIS udostępni ograniczenie biegnące prostopadle do istniejącego wierzchołka, w orientacji pionowej lub poziomej.

![obraz28](images/entries/4a68cb3c6e9a4f55c5f95ca4b827405ce0aed526.gif)

Tę funkcję sfinansowała Métropole Européenne de Lille \@Jean-Roc

Tę funkcję opracował [Antoine Facchini](https://github.com/Koyaani)
## Zarządzanie danymi
### Funkcja: Dodanie pola wyszukiwania \"filtruj reguły\" do widżetów mechanizmu renderującego i etykietowania kafelków wektorowych
Użytkownicy mogą teraz filtrować widoczne reguły według fragmentu tekstu ich etykiety, warstwy lub filtra. Może to znacznie ułatwić znajdowanie reguł w złożonych stylach kafelków wektorowych.

![obraz29](images/entries/1cb1d1557bac8d4552a3ef617a27e0fcf9c082ff.gif)

Tę funkcję sfinansowała firma [North Road Consulting](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Nazwy pól definiowane przez użytkownika przy eksporcie
Podczas eksportowania warstw użytkownicy mogą teraz zmieniać nazwy pól w warstwach wynikowych.

W interfejsie obsługi pól w oknie dialogowym eksportu wprowadzono następujące zmiany:
- Do tabeli pól dodano nową kolumnę \"Nazwy przy eksporcie\"
- Dla wygody dodano pole wyboru umożliwiające automatyczne generowanie aliasów lub przywrócenie oryginalnych nazw pól
- Gdy użytkownik zmieni nazwy pól, pole wyboru będzie wyświetlać wskaźnik stanu \"PartiallyChecked\"

![obraz30](images/entries/77669a9cc8355f9fae0e331a28de7ace46e730d6.gif)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Damiano Lombardi](https://github.com/domi4484)
### Funkcja: Nadawanie georeferencji warstwom wektorowym w narzędziu Georeferencja
QGIS obsługuje teraz nadawanie georeferencji warstwom wektorowym w narzędziu Georeferencja. Umożliwia to interaktywne nadawanie georeferencji warstwom wektorowym bez odniesienia przestrzennego lub ponowne jej nadawanie warstwom, które już je mają, podobnie jak w przypadku danych rastrowych. Nadawanie georeferencji odbywa się w ramach zadania, więc QGIS powinien nadal reagować na działania użytkownika, nawet przy dużych zestawach danych.

Na podstawie [#41386](https://github.com/qgis/QGIS/pull/41386)

![obraz31](images/entries/b6e89fcd31aec118497af05f94586d2bbf6f4491.gif)

Tę funkcję sfinansowała duńska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Dodanie możliwości zarządzania domenami pól w przeglądarce
Dodano nowe API do zarządzania domenami pól za pośrednictwem połączeń z bazami danych, a QGIS udostępnia teraz tę funkcjonalność w panelu przeglądarki.

Ta funkcjonalność jest obecnie dostępna tylko dla plików GeoPackage, ale w przyszłości może zostać udostępniona także dla innych dostawców danych.

Ta funkcjonalność obejmuje tworzenie nowych domen pól oraz przypisywanie domen do pól tabel GeoPackage.

![obraz32](images/entries/e5f0feb4e3c4d925c98336d8938170ac9bb9fc1c.gif)

Tę funkcję sfinansowała prowincja Geldria

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Buforowana edycja transakcyjna
W tym trybie edycji tryb edycji wszystkich edytowalnych warstw jest włączany i wyłączany jednocześnie, a wszystkie zmiany są zapisywane w lokalnym buforze edycji. Zapis zmian odbywa się w ramach jednej transakcji dla wszystkich warstw danego dostawcy danych.

Ten nowy tryb edycji ma oferować hybrydową alternatywę dla sposobów zarządzania edycją danych stosowanych w obecnych trybach — lokalnych buforów edycji i edycji transakcyjnej — i został zaimplementowany zgodnie z [QEP 203](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/203)

![obraz33](images/entries/c7c3eea32a0cf34a07a9325fd87fdefcf8afb280.webp)

Funkcję tę sfinansował kanton Glarus

Tę funkcję opracował [Damiano Lombardi](https://github.com/domi4484)
## Formularze i widżety
### Funkcja: Dostęp do referencji formularza w akcjach formularza napisanych w Pythonie
Instancja formularza, czyli obiekt `QgsAttributeForm`, została udostępniona w API Pythona dla akcji formularzy typu „przeciągnij i upuść”.

Oznacza to, że użytkownicy QGIS mogą teraz odwoływać się do bieżącego formularza i tworzyć akcje zmieniające wartości w samym formularzu, takie jak przywracanie wartości domyślnych czy szybkie akcje stosujące inne zestawy ustawień zdefiniowane przez użytkownika.

Implementację tę wykonano zgodnie z [QEP 251](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/251)

![obraz34](images/entries/8f71244038218dae15182ee507699de0050b405d.gif)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dostosowywanie czcionki i koloru etykiet w formularzach typu „przeciągnij i upuść”
Czcionkę i kolor etykiet formularza oraz tytułów grup lub zakładek można teraz dostosować w interfejsie projektanta formularzy typu „przeciągnij i upuść”.

![obraz35](images/entries/df03bff457eac65712cad54d0acee177526a3f13.webp)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Zwijanie grupy formularza na podstawie wyrażenia
Dla ramek grup w formularzach typu „przeciągnij i upuść” dostępne są teraz nowe ustawienia, które umożliwiają określenie wyrażenia decydującego o tym, czy grupa formularza ma być zwinięta.

![obraz36](images/entries/d601af9dff97189a63c0c9d7125ad9d50de3ff66.webp)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Narzędzia analizy
### Funkcja: Opcja \"Zachowaj rozłączne obiekty oddzielnie\" w algorytmie Agreguj
Do algorytmu Agreguj dodano opcję \"Zachowaj rozłączne obiekty oddzielnie\", dzięki której obiekty i części, które nie nakładają się ani nie stykają, będą eksportowane jako osobne obiekty zamiast jako części jednego obiektu wieloczęściowego. Znacznie ułatwia to proste agregowanie obiektów w obrębie jednej klasy.

![obraz37](images/entries/350b223b3d7b647643338f57158c2b139df11f87.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Processing
### Funkcja: Narzędzie modelu do zgłaszania komunikatów
Do narzędzi modelu dodano algorytm zgłaszania komunikatów, który umożliwia użytkownikom zapisywanie dodatkowych informacji w dziennikach modeli. Zapobiega to nadużywaniu algorytmów zgłaszania błędów i ostrzeżeń oraz zapewnia dokładniejszą kontrolę nad poziomami rejestrowania w dziennikach modeli.

![obraz38](images/entries/e2433bb4fe23b076129ea4accd516e3b7939d64f.gif)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
### Funkcja: Wykonywanie kroków przetwarzania wsadowego w zadaniach
Poszczególne kroki z okna dialogowego przetwarzania wsadowego są teraz wykonywane jako osobne zadania, gdy tylko jest to możliwe. Choć nadal są wykonywane kolejno, a nie równolegle, pozwala to zachować responsywność interfejsu oraz zapewnia szybką reakcję na anulowanie i bieżące raportowanie postępu.

Ta funkcja została sfinansowana przez NRCan w ramach umowy nr 3000739399

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Przetwarzanie algorytmów modeli w tle
Wcześniej wszystkie modele graficzne utworzone w narzędziach przetwarzania musiały być wykonywane w głównym wątku i nie obsługiwały wykonywania w tle. QGIS obsługuje teraz wykonywanie algorytmów modeli poza głównym wątkiem, dzięki czemu można je bezpiecznie uruchamiać w zadaniach w tle.

Ta funkcja została sfinansowana przez NRCan w ramach umowy nr 3000739399

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Możliwość dodawania przykładów w pomocy modelu graficznego
W oknie dialogowym edytora pomocy modelu graficznego dodano nową sekcję \'Przykłady\', w której użytkownicy mogą wprowadzać własne przykłady objaśniające sposób korzystania z modelu.

W narzędziu qgis_process wyświetlana jest teraz bardziej szczegółowa pomoc dotycząca modeli, obejmująca również wszelkie zdefiniowane przykłady użycia.

![obraz39](images/entries/64e788f716481fbb085a0ba70e8cc4f2333ad744.gif)

Ta funkcja została sfinansowana przez NRCan w ramach umowy nr 3000739399

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Narzędzia nakładania z obsługą wielu warstw nakładanych
Dodano nowe narzędzia Wyznacz przecięcie, Połącz w sumę i Różnica, które obsługują wiele wejściowych warstw \"nakładanych\" zamiast jednej warstwy nakładanej. Bieżący tok pracy obejmuje wybór kolejności warstw nakładanych używanych w operacji. Warstwy te są wykorzystywane iteracyjnie: wynik operacji na dwóch warstwach służy jako wejście do tej samej operacji z kolejną warstwą.

Jest to przydatna abstrakcja, którą można wykorzystać w różnych sytuacjach, na przykład w modelach przetwarzania, w których możliwości stosowania procesów iteracyjnych lub pętli mogą być ograniczone.

![obraz40](images/entries/419403e295be2748e89100cb31117685b151e409.webp)

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
## Opcje projektu i programu
### Funkcja: Mechanizm obsługi właściwości wysokościowych projektu
Ustawienia wysokości/terenu są teraz ustawieniami na poziomie projektu, definiowanymi w zakładce Teren we Właściwościach projektu, zgodnie z [QEP 246](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/246) i w celu obsługi nowych narzędzi przekrojów wysokościowych.

Mechanizm ten udostępnia ustawienia dla:
- **Płaskiego terenu** z możliwością ustawienia wysokości terenu
- **NMT (warstwy rastrowej)** z ustawieniami źródłowej warstwy rastrowej, skali pionowej i przesunięcia
- **Siatka** z ustawieniami do określania źródłowej warstwy siatkowej, skali pionowej i przesunięcia

![obraz41](images/entries/c58fa193b00b77b743b17b9ef50336f1b13d1b9f.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Opcjonalne zapisywanie konfiguracji interfejsu użytkownika w projektach
Dodano opcjonalne ustawienie projektu \"Zapamiętaj okna i panele dokowane tabel atrybutów między sesjami\". Jeśli zostanie zaznaczone dla danego projektu, wszystkie otwarte tabele atrybutów zostaną zapisane w projekcie i natychmiast przywrócone podczas jego wczytywania.

Ma to usprawnić pracę w sytuacji, gdy użytkownik utworzył projekt z określonym zestawem konfiguracji tabel atrybutów dostosowanych do swoich potrzeb, a ponowne konfigurowanie tych tabel jest uciążliwe.

![obraz42](images/entries/a9b8aad7c60417bb1d7a811da40af7a1b763efbe.gif)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Opcjonalne zapisywanie stanu edycji warstw w projektach
We właściwościach projektu dodano domyślnie wyłączone ustawienie \"Zapamiętaj stan edycji warstw między sesjami\". Po jego zaznaczeniu podczas zapisywania projektu zostaną zapamiętane wszystkie warstwy będące w trybie edycji, a przy każdym ponownym otwarciu projektu tryb edycji zostanie dla nich natychmiast włączony. Ułatwi to użytkownikom tworzącym złożone projekty nastawione na edycję danych zapisywanie konfiguracji osobno dla każdego projektu.

![obraz43](images/entries/04bf91d7cd37549d0949e2d3c67be6e7a809a3a5.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Obsługa baz danych stylów w projektach
Nowa funkcja pozwala użytkownikom określić listę baz danych stylów QGIS dla projektu. Umożliwia to powiązanie projektu z wieloma bazami danych stylów, a następnie wyświetlanie wszystkich symboli i elementów z tych baz w interfejsie stylizacji warstw.

Ścieżki stylów mogą wskazywać bazy danych stylów .db lub pliki eksportu .xml. Po wczytaniu projektu selektory stylów symboli i etykiet będą wyświetlać WSZYSTKIE symbole ze WSZYSTKICH stylów powiązanych z projektem. Ponadto każdy projekt ma teraz własną bazę danych stylów (przechowywaną obok projektu), służącą do zapisywania symboli, formatów tekstu itp. specyficznych dla danego projektu.

**Ta funkcja wymaga kompilacji QGIS opartej na Qt 5.13 lub nowszym i jest ukryta w starszych kompilacjach (np. w Ubuntu 20.04)**

![obraz44](images/entries/6172a0a8196db373e0eac8edbcbf790ae9532ba8.webp)

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS.

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Dodano ustawienie domyślnego wyświetlania liczby obiektów dla nowo dodanych warstw
Włączenie tej opcji spowoduje włączenie wyświetlania liczby obiektów dla wszystkich nowo dodanych/utworzonych warstw mapy. To ustawienie pozostanie domyślnie wyłączone.

![obraz45](images/entries/3706248ef1ca50af9877d04df93d6f3455bce9ca.webp)

Tę funkcję sfinansowała firma SevenCs GmbH

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Dodanie opcji \"Pomiń\" dla niestandardowych zmiennych środowiskowych
Ustawienia QGIS pozwalają modyfikować systemowe zmienne środowiskowe w ramach konkretnego profilu użytkownika, zapewniając większą elastyczność. Można to zrobić w Ustawienia \--\> Opcje \--\> Środowisko.

Funkcjonalność ta obejmowała opcje \"Nadpisz\", \"Jeśli niezdefiniowana\", \"Usuń\", \"Dodaj na początku\" i \"Dopisz na końcu\", które pozwalały użytkownikom wykonywać różne zadania — od konfigurowania danych uwierzytelniających po rozszerzanie zmiennych PATH.

Dostępna jest teraz nowa opcja \"Pomiń\", która pozwala użytkownikom ignorować wartości z istniejącego pola bez utraty zapisanych wartości ani konieczności usuwania ich z ustawień w celu ich wyłączenia.

![obraz46](images/entries/31251db3a673149dcd900737dd9aada0fafb93ff.gif)

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Funkcja: Ulepszone domyślne symbole, paleta kolorów i format tekstu w projektach
W tej nowej wersji QGIS zmieniono sposób obsługi domyślnych symboli projektów, aby ulepszyć interfejs i komfort użytkowania oraz zapewnić poprawne działanie w środowiskach z wieloma użytkownikami. Zmiany obejmują:
- Domyślne symbole i palety kolorów projektów są teraz zapisywane jako symbolizacja w formacie XML zamiast odwołań, co ułatwia ich przenoszenie oraz integrację z zewnętrznymi aplikacjami i usługami
- Dodano nowe ustawienie domyślnego formatu tekstu na poziomie projektu, które pozwala użytkownikowi skonfigurować domyślną czcionkę projektu dla nowo dodawanych warstw wektorowych
- Ulepszono interfejs użytkownika, aby korzystał z przycisków symboli i palet kolorów QGIS

![obraz47](images/entries/5fca0da47e4af53c46a12dcd5b68a1982afff16b.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Wykresy profili
### Funkcja: Narzędzie do tworzenia wykresów profili wysokościowych
QGIS ma teraz wbudowane narzędzie do tworzenia wykresów profili wysokościowych.

Narzędzie oferuje następujące funkcje:
- Obsługa warstw wektorowych, rastrowych, siatkowych i chmur punktów na podstawie ustawień wysokości danej warstwy.
- Interaktywne rysowanie linii profili za pomocą narzędzia mapy, które obsługuje przyciąganie, śledzenie, digitalizację swobodną i krzywe
- Wskazywanie istniejącego obiektu liniowego jako linii profilu. Gdy to narzędzie jest aktywne, użytkownicy mogą kliknąć dowolny obiekt liniowy na mapie, aby wygenerować krzywą profilu wzdłuż tej linii. Jeśli w klikniętym punkcie znajduje się wiele obiektów, pojawi się menu podręczne umożliwiające wybór jednego z dostępnych obiektów.
- Wykresy można eksportować do formatu PDF (jako obiekty wektorowe wysokiej jakości) lub do różnych formatów obrazów
- Profile są renderowane przy użyciu standardowych symboli linii QGIS, dzięki czemu można korzystać z zaawansowanych możliwości projektowania i konfiguracji, w tym z generatorów geometrii i efektów rysowania.
- Pomiar odległości na wykresach
- Identyfikowanie obiektów na wykresie pojedynczym kliknięciem lub przez zaznaczenie prostokątem za pomocą kliknięcia i przeciągnięcia. Wyniki są wyświetlane w standardowym panelu wyników identyfikacji i obejmują warstwy wektorowe, rastrowe, siatkowe i chmur punktów.

Interaktywna nawigacja w obszarze wykresu jest możliwa za pomocą standardowych skrótów QGIS do przesuwania i zmiany powiększenia, takich jak:
- Środkowy przycisk myszy: Przesuń
- Spacja: Przesuń
- Ctrl + Spacja: Zmień skalę
- Ctrl + Rolka myszy: Precyzyjnie zmień skalę

Dostępne są skróty do przesuwania krzywej przekroju wysokościowego małymi krokami w lewo i w prawo, co pozwala użytkownikom \"przesuwać\" krzywą po obszarze mapy i znajdować optymalną linię przekroju. Długość kroku jest dopasowana do tolerancji odległości na wykresie, dzięki czemu pojedynczy krok powoduje wyświetlenie na wykresie innego zestawu obiektów punktowych i obiektów chmury punktów.

Skróty klawiszowe do przesuwania małymi krokami:
- Ctrl+Alt+,: Przesuń w lewo
- Ctrl+Alt+.: Przesuń w prawo

Aby dowiedzieć się więcej o tej świetnej funkcji i jej mechanizmach, koniecznie obejrzyj prezentację [Szczegółowe omówienie przekrojów wysokościowych w QGIS](https://www.youtube.com/watch?v=AknJjNPystU) w serwisie YouTube.

![obraz48](images/entries/6c530f4bfd565313f515ae9f6a79662d1682bfc7.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Elastyczna symbolizacja warstw wektorowych na przekrojach wysokościowych
Warstwy wektorowe dodane do wykresów przekroju będą domyślnie zachowywać swoją symbolizację. We właściwościach wysokościowych warstwy dodano pole wyboru pozwalające wyłączyć to zachowanie.

Oznacza to, że wyniki dla warstw wektorowych na wykresach przekroju wysokościowego będą domyślnie przedstawiać obiekty przy użyciu odpowiadających im mechanizmów renderujących 2D, dzięki czemu niestandardowe style, takie jak klasy symbolizacji sklasyfikowanej, będą domyślnie widoczne na wykresie przekroju.

Dostępne są również ustawienia pozwalające zmienić sposób interpretacji przekroju wysokościowego dla warstw wektorowych. Domyślnie narzędzie przekroju wysokościowego używa opcji \"pojedyncze obiekty\", która pobiera próbki w odrębnych miejscach przecięcia linii przekroju z obiektami wektorowymi. Dostępna jest także opcja \"ciągła powierzchnia\", która tworzy interpretację powierzchni przez interpolację między miejscami pobrania próbek w celu poprawy wizualizacji, na przykład tworząc ciągłą linię powierzchni na podstawie warstwic lub pomierzonych punktów wysokościowych.

Dla opcji interpretacji \"ciągła powierzchnia\" dostępne są dodatkowe możliwości renderowania, takie jak styl symbolu \"wypełnienie poniżej\". W niektórych przypadkach może to ułatwiać interpretację i pomaga dostosować symbolizację do konwencji przyjętych w określonych dziedzinach.

![obraz49](images/entries/50ff18ed7962a0fbc09ca17f3b0688db6ed33bd3.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Elastyczna symbolizacja przy tworzeniu wykresów przekroju chmur punktów
Warstwy chmur punktów na wykresach przekroju oferują następujące możliwości symbolizacji:
- Wyświetlanie punktów w jednym kolorze lub ustawienie dziedziczenia klasyfikacji i kolorystyki z symbolizacji 2D (np. kolorów RGB)
- Uwzględnianie ustawienia tolerancji odległości od krzywej przekroju
- Opcja zmniejszania krycia punktów położonych dalej od krzywej przekroju
- Automatyczne uszczegóławianie na podstawie widocznego obszaru i skali wykresu, z maksymalnym błędem ekranowym regulowanym przez użytkownika
- Kontrola nad wyglądem punktów (kolorem, rozmiarem i kształtem)

![obraz50](images/entries/c8cf49088468d798190f56a32c0e6c6d1cefe72f.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Wyniesienie obiektów wektorowych na wykresach przekroju
Narzędzie przekroju wysokościowego obsługuje wyniesienie obiektów wektorowych i przesunięcie wysokości, co pozwala uwzględniać dane wektorowe 2D na wykresach przekroju. Właściwości te mogą być sterowane danymi i będą również używane jako domyślne ustawienia przesunięcia/wyniesienia dla wszystkich nowych symboli poligonowych 3D tworzonych dla tej warstwy.

![obraz51](images/entries/3bfe2bcf8051167fd7729ef3c5a2a4f5249f823b.webp)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na ulepszenia obsługi rastrów i chmur punktów](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Przeglądarka
### Funkcja: Zmiana nazw grup zakładek w menu kontekstowym
Nowe zakładki przestrzenne tworzone w przeglądarce będą teraz domyślnie przypisywane do kategorii \"zakładka projektu\". Dodano też opcję menu kontekstowego umożliwiającą zmianę nazw grup zakładek. Dotychczasowy sposób zmiany nazw grup zakładek za pomocą klawisza F2 pozostaje bez zmian.

![obraz52](images/entries/79d5021866775b2eb429eb60c96f697ac0c6af49.gif)

Tę funkcję sfinansowała firma [Camptocamp](https://www.camptocamp.com)

Tę funkcję opracował [Ismail Sunni](https://github.com/ismailsunni)
## Źródła danych
### Funkcja: Obsługa bezpośredniego odczytu pakietów kafelków wektorowych ESRI (.vtpk)
Pakiety kafelków wektorowych ESRI (pliki VTPK) można teraz otwierać bezpośrednio jako warstwy kafelków wektorowych metodą „przeciągnij i upuść”, z obsługą konwersji stylów.

Tę funkcję sfinansowała firma [North Road Consulting, dzięki SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Funkcja: Rejestrowanie zapytań SQL w panelu debugowania/programowania
Panel debugowania/programowania obsługuje teraz rejestrowanie zapytań SQL kierowanych przez QGIS do dostawców danych zaplecza.

Zapewnia to skuteczny sposób debugowania algorytmów i dostawców danych, a także przechwytywania instrukcji SQL służących do wykonywania określonych działań u poszczególnych dostawców.

Należy pamiętać, że rozwiązanie to zaprojektowano specjalnie jako narzędzie do debugowania i prac programistycznych, a nie jako zamiennik funkcji rejestrowania zdarzeń w systemach baz danych zaplecza.

Zaimplementowano to zgodnie z [QEP 242](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/242).

![obraz53](images/entries/62594ee3295e3276fe9510f42e2ba54d05153ebd.webp)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Funkcja: Alternatywna strategia okresowego sprawdzania w celu wykrywania aktualizacji projektu
QGIS Server udostępnia teraz alternatywną strategię unieważniania wewnętrznej pamięci podręcznej projektów, opartą na lastModified(). Rozwiązuje ona problemy z unieważnianiem pamięci podręcznej przez QGIS Server, gdy plik projektu zostaje zaktualizowany w nietypowym systemie plików, takim jak NFS, lub gdy plik projektu jest przechowywany w systemie baz danych, takim jak PostgreSQL.

Do wykrywania zmian w konfiguracji projektu dostępna jest teraz strategia asynchronicznego okresowego sprawdzania, wykorzystująca wartość czasu ostatniej modyfikacji projektu.

Zmienna środowiskowa `QGIS_SERVER_PROJECT_CACHE_STRATEGY` pozwala skonfigurować strategię buforowania na serwerze przy użyciu następujących wartości:
- `periodic` dla strategii alternatywnej
- `filesystem`, aby używać strategii monitorowania systemu plików
- `off`, aby całkowicie wyłączyć wewnętrzne buforowanie.

`QGIS_SERVER_PROJECT_CACHE_CHECK_INTERVAL` służy do ustawiania odstępu między sprawdzeniami w strategii okresowej.

Strategia `QFileSystemWatcher` pozostaje ustawieniem domyślnym.

Tę funkcję sfinansowała firma [3Liz](https://3liz.com)

Tę funkcję opracował [David Marteau](https://github.com/dmarteau)
### Funkcja: Dodanie kolejnych parametrów etykiet wyróżnień na serwerze
Dodano nowe parametry umożliwiające lepszą kontrolę nad rozmieszczeniem etykiet wyróżnień na serwerze WMS, w tym:
- `HIGHLIGHT_LABELDISTANCE`: Odległość między obiektem a etykietą, określona w mm
- `HIGHLIGHT_LABELROTATION`: Obrót etykiety, określony w stopniach
- `HIGHLIGHT_LABELVALI`: Wyrównanie w pionie przy umieszczaniu etykiety bezpośrednio na punkcie
- `HIGHLIGHT_LABELHALI`: Wyrównanie w poziomie przy umieszczaniu etykiety bezpośrednio na punkcie

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Obsługa właściwości czasowych na serwerze WMS
Wcześniejsze wydania QGIS Server obsługiwały wymiary czasu i wysokości tylko dla warstw wektorowych i nie zapewniały integracji ze zaktualizowanym API właściwości czasowych udostępnianym przez QGIS.

QGIS Server rozszerzono teraz o obsługę wymiaru czasu w odpowiedzi `GetCapabilities` dla usług WMS oraz przyjmowanie parametru `TIME` w ciągu zapytania, co umożliwia filtrowanie danych według czasu.

Wartości czasu będą analizowane zgodnie ze specyfikacją implementacyjną OGC API - Features (OAPIF), z użyciem następującej struktury:

\| interwał\| składnia \| \|\-\--\|\-\--\| \| interval-closed \| date-time \"/\" date-time \| \| interval-open-start \| \[\"..\"\] \"/\" date-time \| \| interval-open-end \| date-time \"/\" \[\"..\"\] \| \| interval \| interval-closed / interval-open-start / interval-open-end \| \| datetime \| date-time / interval \|

Należy pamiętać, że filtrowanie to dotyczy tylko pojedynczych wartości, a lista chwil lub zakresów czasu nie jest obecnie obsługiwana.

Aby uniknąć konfliktu z istniejącymi definicjami wymiaru TIME w starszych projektach, jeśli dla warstwy wektorowej jawnie zdefiniowano wymiar `TIME`, właściwości czasowe tej warstwy nie zostaną aktywowane, a zamiast nich zostanie uwzględniony jawnie ustawiony wymiar `TIME`.

Tę funkcję sfinansowała firma Gis3W

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Programowalność
### Funkcja: Dodanie funkcji QgsScaleCalculator do obliczania szerokości obszaru mapy na podstawie podanego zasięgu, skali i dpi
Do klasy `QgsScaleCalculator` dodano nową funkcję `calculateCanvasWidth( extent, scale )`, która oblicza szerokość obszaru mapy w pikselach na podstawie podanego zasięgu, skali i DPI.

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Akcja czyszczenia bieżącego symbolu w widżecie przycisku symbolu
Dodano akcję ustawiania wartości null / czyszczenia bieżącego symbolu, która usuwa bieżący symbol przypisany do widżetu przycisku symbolu.

![obraz54](images/entries/e7c6ed595485dd51c3bccb87f2a31f9691ad4aae.webp)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)
## Ważniejsze poprawki
### Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | Adresy URL zgłoszeń (jeśli zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Dostawca WFS nie rozpoznaje ciągów znaków określających układ współrzędnych innych niż identyfikatory URN OGC | [#46485](https://github.com/qgis/QGIS/issues/46485) | [PR #48550](https://github.com/qgis/QGIS/pull/48550) | N/A |
| Naruszenie zasad dostępu w QgsMapCanvas::showEvent / awaria QGIS | [#48438](https://github.com/qgis/QGIS/issues/48438) | [PR #48551](https://github.com/qgis/QGIS/pull/48551) | [PR #48558](https://github.com/qgis/QGIS/pull/48558) |
| \[Dostawca GDAL\] Minimalna obsługa GDT_Int64/GDT_UInt64 z GDAL 3.5.0 | (nie zgłoszono) | [PR #48553](https://github.com/qgis/QGIS/pull/48553) |  |
| Dostęp do metod QgsRubberBand powoduje awarię QGIS | [#48471](https://github.com/qgis/QGIS/issues/48471) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| annotationManager z dostępem do elementów widoku mapy powoduje awarię QGIS | [#48436](https://github.com/qgis/QGIS/issues/48436) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| Nie można zaimportować pliku Excela w nowej wersji QGIS | [#47838](https://github.com/qgis/QGIS/issues/47838) | Nie dotyczy - błąd freexl. Poprawka przesłana do projektu nadrzędnego | N/A |
| Warstwy dodawane przez QGIS są nieprawidłowe, jeśli źródło danych jest kolekcją | [#47610](https://github.com/qgis/QGIS/issues/47610) | [PR #48556](https://github.com/qgis/QGIS/pull/48556) | [PR #48572](https://github.com/qgis/QGIS/pull/48572) |
| SQLite: indeks przestrzenny nie jest tworzony, choć QGIS błędnie zgłasza powodzenie | [#44513](https://github.com/qgis/QGIS/issues/44513) | [PR #48557](https://github.com/qgis/QGIS/pull/48557) | [PR #48565](https://github.com/qgis/QGIS/pull/48565) |
| Zapisywanie dużej edytowanej warstwy punktowej trwa zdecydowanie za długo | [#46355](https://github.com/qgis/QGIS/issues/46355) | [GDAL PR 5730](https://github.com/OSGeo/gdal/pull/5730) | [GDAL PR 5753](https://github.com/OSGeo/gdal/pull/5753) |
| Nieistniejąca, ale zarejestrowana tabela atrybutów w GPKG jest dodawana jako pusta tabela | [#30670](https://github.com/qgis/QGIS/issues/30670) | [Propozycja zmian GDAL 5752](https://github.com/OSGeo/gdal/pull/5752) | Niewskazane |
| Nieprawidłowe wyświetlanie znaków diakrytycznych podczas zapisywania metadanych do GeoPackage | [#47435](https://github.com/qgis/QGIS/issues/47435) | [Propozycja zmian #48625](https://github.com/qgis/QGIS/pull/48625) | [Propozycja zmian #48631](https://github.com/qgis/QGIS/pull/48631) |
| Kafelki rastrowe są przycinane na podstawie prostokąta ograniczającego z gpkg_contents w GeoPackage | [#45530](https://github.com/qgis/QGIS/issues/45530) | To nie jest błąd |  |
| Zablokowanie przesuwania po użyciu środkowego przycisku myszy i \'kopiuj współrzędną\' | [#48645](https://github.com/qgis/QGIS/issues/48645) | [Propozycja zmian #48666](https://github.com/qgis/QGIS/pull/48666) | [Propozycja zmian #48684](https://github.com/qgis/QGIS/pull/48684) |
| Nie można wczytać nowej warstwy GeoPackage (QGIS uznaje ją za nieprawidłową, choć w rzeczywistości jest prawidłowa) | [#48671](https://github.com/qgis/QGIS/issues/48671) | [PR #48692](https://github.com/qgis/QGIS/pull/48692) | [PR #48774](https://github.com/qgis/QGIS/pull/48774) |
| \[regresja\] Nowy filtr dla zduplikowanej warstwy WFS jest stosowany również do warstwy źródłowej | [#48465](https://github.com/qgis/QGIS/issues/48465) | [PR #48998](https://github.com/qgis/QGIS/pull/48998) | N/A |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Even Rouault](https://www.spatialys.com/)
### Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | Adresy URL zgłoszeń (jeśli zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| \@project_keywords nie są już sprawdzane w filtrach opartych na regułach | [#48480](https://github.com/qgis/QGIS/issues/48480) | To nie jest błąd |  |
| Brak stylów po zduplikowaniu warstwy i zmianie filtra w Kreatorze zapytań w wersji 3.22.6 | [#48467](https://github.com/qgis/QGIS/issues/48467) | U mnie działa w wersji 3.24.2 i w gałęzi głównej |  |
| Przycisk OK w oknie dodawania połączenia MSSQL nigdy nie staje się aktywny | [#48462](https://github.com/qgis/QGIS/issues/48462) | U mnie działa w gałęzi głównej |  |
| Podświetlenie zidentyfikowanego obiektu nie wyświetla się poprawnie na znaczniku \"generator geometrii\" z innego układu współrzędnych | [#48439](https://github.com/qgis/QGIS/issues/48439) | [PR #48579](https://github.com/qgis/QGIS/pull/48579) | Do zrobienia |
| Nie można wkleić skopiowanych obiektów jako tymczasowej warstwy roboczej | [#48401](https://github.com/qgis/QGIS/issues/48401) | [PR #48611](https://github.com/qgis/QGIS/pull/48611) | Do zrobienia |
| Awaria QGIS przy otwieraniu formularza z zawartością relacji | [#48443](https://github.com/qgis/QGIS/issues/48443) | [PR #48616](https://github.com/qgis/QGIS/pull/48616) | Do zrobienia |
| Widżet odwołania do relacji: wyrażenie filtra nie działa ze zmiennymi | [#48190](https://github.com/qgis/QGIS/issues/48190) | [PR #48619](https://github.com/qgis/QGIS/pull/48619) | Do zrobienia |
| Losowa kolejność atrybutów w zapytaniu o obiekty w Oracle | [#35309](https://github.com/qgis/QGIS/issues/35309) | [PR #48668](https://github.com/qgis/QGIS/pull/48668) | nie |
| Nieprawidłowa konwersja źródła danych CSV z wersji 3.16 do 3.22 - projekty nie nadają się już do użytku | [#48587](https://github.com/qgis/QGIS/issues/48587) | U mnie działa w wersji 3.24 i w gałęzi głównej |  |
| Niepowodzenie testu doctest w dokumentacji | [Lista dyskusyjna programistów QGIS](https://lists.osgeo.org/pipermail/qgis-developer/2022-May/064720.html) | [PR 7581 do dokumentacji QGIS](https://github.com/qgis/QGIS-Documentation/pull/7581) | nie |
| Opcja \"Dodaj do grupy\" w oknie podwarstw zawsze dodaje na górze drzewa warstw | [#48694](https://github.com/qgis/QGIS/issues/48694) | [PR #48696](https://github.com/qgis/QGIS/pull/48696) | nie |
| Nazwy/ID obiektów mapy w GetProjectSettings występują w kolejności odwrotnej do kolejności dodawania tych obiektów do układu | [#46143](https://github.com/qgis/QGIS/issues/46143) | [PR #48728](https://github.com/qgis/QGIS/pull/48728) | nie |
| Dane wstawiane do tabel PostGIS bez geometrii są zapisywane mimo anulowania operacji | [#48171](https://github.com/qgis/QGIS/issues/48171) | [PR #48741](https://github.com/qgis/QGIS/pull/48741) | nie |
| Niespójne zaokrąglanie współrzędnych w oknie \"Właściwości warstwy\" rastrowej | [#48767](https://github.com/qgis/QGIS/issues/48767) | [PR #48790](https://github.com/qgis/QGIS/pull/48790) | Do zrobienia |
| Przeciągnięcie i upuszczenie tabeli PostGIS w przeglądarce QGIS zmienia nazwę kolumny geometrii | [#48748](https://github.com/qgis/QGIS/issues/48748) | [PR #48796](https://github.com/qgis/QGIS/pull/48796) | nie |
| Filtr warstwy nie działa dla wielowierszowych wartości tekstowych zawierających znaki końca wiersza | [#47530](https://github.com/qgis/QGIS/issues/47530) | [PR #48818](https://github.com/qgis/QGIS/pull/48818) | nie ma potrzeby |
| QGIS ulega awarii podczas wyszukiwania w kreatorze wyrażeń | [#48189](https://github.com/qgis/QGIS/issues/48189) | [PR #48856](https://github.com/qgis/QGIS/pull/48856) | [PR #48864](https://github.com/qgis/QGIS/pull/48864) |
| Żądanie GetPrint na serwerze z wieloma mapami korzystającymi z motywów map stosuje parametr LAYERS z prefiksem (map0:LAYERS) do wszystkich map | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | Do zrobienia |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Alessandro Pasotti](https://www.qcooperative.net/)
### Poprawki błędów autorstwa Alexa Bruya
| Tytuł błędu | Adresy URL zgłoszeń (jeśli zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| QgsProcessingParameterMultipleLayers dodaje dodatkowy element listy podczas zmiany kolejności wejść | [#45634](https://github.com/qgis/QGIS/issues/45634) | U mnie działa w wersji 3.24 i w gałęzi głównej |  |
| Narzędzie GDAL Wektor na raster (gdal_rasterize) nie generuje wyniku w formacie ESRI ASCII | [#39140](https://github.com/qgis/QGIS/issues/39140) | To nie jest błąd |  |
| Przetwarzanie: Nałóż / qgis:setzfromraster — niespójne zachowanie przy wartościach NODATA | [#43650](https://github.com/qgis/QGIS/issues/43650) | U mnie działa w gałęzi głównej |  |
| Węzeł wyjściowy algorytmu jest umieszczany w połowie poza obszarem modelu | [#48132](https://github.com/qgis/QGIS/issues/48132) | [PR #48600](https://github.com/qgis/QGIS/pull/48600) | [PR #48661](https://github.com/qgis/QGIS/pull/48661) |
| Niespójne nazwy/ID układów współrzędnych w funkcji „Kopiuj współrzędne” w widoku mapy | [#37226](https://github.com/qgis/QGIS/issues/37226) | [PR #48599](https://github.com/qgis/QGIS/pull/48599) |  |
| Wypełnianie formularza w trybie wsadowym QGIS powoduje powstawanie luk między wierszami | [#43869](https://github.com/qgis/QGIS/issues/43869) | [PR #48601](https://github.com/qgis/QGIS/pull/48601) | [PR #48636](https://github.com/qgis/QGIS/pull/48636) |
| Okno dialogowe ustawień przetwarzania staje się puste po wyszukiwaniu w oknie dialogowym ustawień | [#34543](https://github.com/qgis/QGIS/issues/34543) | [PR #48602](https://github.com/qgis/QGIS/pull/48602) | [PR #48633](https://github.com/qgis/QGIS/pull/48633) |
| QgsProcessingAlgorithm z flagą FlagHideFromModeler nadal jest widoczny w oknie Projektowanie modelu | [#48586](https://github.com/qgis/QGIS/issues/48586) | [PR #48603](https://github.com/qgis/QGIS/pull/48603) | [PR #48632](https://github.com/qgis/QGIS/pull/48632) |
| Wynik algorytmu „Wsadowy geokoder Nominatim” zapisany bezpośrednio do pliku nie ma układu współrzędnych | [#48385](https://github.com/qgis/QGIS/issues/48385) | [PR #48618](https://github.com/qgis/QGIS/pull/48618) | [PR #48708](https://github.com/qgis/QGIS/pull/48708) |
| Iteracja po obiektach w algorytmie przetwarzania nie tworzy prawidłowego katalogu docelowego | [#48383](https://github.com/qgis/QGIS/issues/48383) | [PR #48646](https://github.com/qgis/QGIS/pull/48646) | [PR #48657](https://github.com/qgis/QGIS/pull/48657) |
| Przeciąganie wielu warstw w widżecie wyboru warstw algorytmu przetwarzania powoduje awarię QGIS | [#47728](https://github.com/qgis/QGIS/issues/47728) | [PR #48649](https://github.com/qgis/QGIS/pull/48649) | [PR #48656](https://github.com/qgis/QGIS/pull/48656) |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Autor poprawek błędów: [Alex Bruy](https://www.qcooperative.net/)
### Poprawki błędów — Sandro Santilli
| Tytuł błędu | Adresy URL zgłoszeń (jeśli zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| Dodaj prosty skrypt bash do uruchamiania testów tak jak w CI | [QGIS QEP #244](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/244) | [PR #48617](https://github.com/qgis/QGIS/pull/48617) | Niewskazane |
| test_provider_eptprovider czasami przerywa działanie | [#48778](https://github.com/qgis/QGIS/issues/48778) | [PR #48793](https://github.com/qgis/QGIS/pull/48793) | nie jest potrzebne |
| Problem z klasą QgsVectorLayerUndoCommand (awaria QGIS) | [#23243](https://github.com/qgis/QGIS/issues/23243) | [PR #48700](https://github.com/qgis/QGIS/pull/48700) | [PR #48934](https://github.com/qgis/QGIS/pull/48934) |
| Sprawdź, czy pliki źródłowe nie są nadpisywane | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #48654](https://github.com/qgis/QGIS/pull/48654) | Niewskazane |
| Niepowodzenia testu TestQgsGdalProvider przy braku obsługi netcdf | [#48906](https://github.com/qgis/QGIS/issues/48906) | [PR #48907](https://github.com/qgis/QGIS/pull/48907) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| test_core_gdalprovider modyfikuje plik źródłowy tests/testdata/zip/landsat_b1.zip | [#48846](https://github.com/qgis/QGIS/issues/48846) | [PR #48917](https://github.com/qgis/QGIS/pull/48917) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| Usuń wyzwalacz gpkg_metadata_reference_column_name_update wygenerowany przez GDAL \< 2.4.0 | N/A | [PR #48953](https://github.com/qgis/QGIS/pull/48953) | [PR #48957](https://github.com/qgis/QGIS/pull/48957) |
| Napraw modyfikowanie plików źródłowych w teście przetwarzania analiz | [#48937](https://github.com/qgis/QGIS/issues/48937) | [PR #48959](https://github.com/qgis/QGIS/pull/48959) | [PR #48961](https://github.com/qgis/QGIS/pull/48961) |
| ctest: Brak modułu o nazwie \'qgis.server\' | [#48958](https://github.com/qgis/QGIS/issues/48958) | [PR #48993](https://github.com/qgis/QGIS/pull/48993) | [PR #48999](https://github.com/qgis/QGIS/pull/48999) |
| Test PyQgsLocalServer kończy się niepowodzeniem: AttributeError: moduł \'platform\' nie ma atrybutu \'dist\' | [#48962](https://github.com/qgis/QGIS/issues/48962) | [PR #48976](https://github.com/qgis/QGIS/pull/48976) | [PR #49028](https://github.com/qgis/QGIS/pull/49028) |
| Napraw stare wyzwalacze GDAL w plikach GeoPackage | N/A | [PR #49037](https://github.com/qgis/QGIS/pull/49037) | [PR #49039](https://github.com/qgis/QGIS/pull/49039) |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Sandro Santilli (strk)](https://strk.kbt.io/)
### Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | Adresy URL zgłoszeń (jeśli zgłoszono, Github) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.22 (GitHub) |
| --- | --- | --- | --- |
| layer_property(\..., \'path\') powinno działać dla wszystkich typów warstw | [#49011](https://github.com/qgis/QGIS/issues/49011) | [PR #49042](https://github.com/qgis/QGIS/pull/49042) | [PR #49046](https://github.com/qgis/QGIS/pull/49046) |
| Popraw komfort korzystania z okna dialogowego tworzenia warstwy wirtualnej | nie zgłoszono | [PR #49015](https://github.com/qgis/QGIS/pull/49015) | Niewskazane |
| \[DB Manager\] Niewczytywanie warstw podglądu do projektu | [#47159](https://github.com/qgis/QGIS/issues/47159) | [PR #49016](https://github.com/qgis/QGIS/pull/49016) | [PR #49019](https://github.com/qgis/QGIS/pull/49019) |
| Zapobieganie zawieszaniu się programu w razie błędu podczas próby utworzenia warstwy wirtualnej | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Zmiana 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | Zbyt daleko idące zmiany |
| Nieproponowanie dostawców warstw innych niż wektorowe jako opcji dla warstwy wirtualnej | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Zmiana 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | Zbyt daleko idące zmiany |
| Naprawiono zaznaczanie/odznaczanie wszystkich warstw w oknie dialogowym edycji offline, gdy niektóre warstwy znajdują się w niezaznaczonych grupach | [#48971](https://github.com/qgis/QGIS/issues/48971) | [PR #48985](https://github.com/qgis/QGIS/pull/48985) | [PR #49002](https://github.com/qgis/QGIS/pull/49002) |
| Naprawiono błąd powodujący zaznaczanie obiektów po najechaniu na nie kursorem w tabeli atrybutów przy użyciu ciemnych motywów | [#48914](https://github.com/qgis/QGIS/issues/48914) | [PR #48986](https://github.com/qgis/QGIS/pull/48986) | [PR #49001](https://github.com/qgis/QGIS/pull/49001) |
| Naprawiono brak dostępu do kontekstu wyrażeń atlasu podczas renderowania ramek podglądu elementu | [#48963](https://github.com/qgis/QGIS/issues/48963) | [PR #48967](https://github.com/qgis/QGIS/pull/48967) | [PR #48984](https://github.com/qgis/QGIS/pull/48984) |
| Naprawiono regresję powodującą niestosowanie stylów warunkowych w tabeli atrybutów w układzie | [#48965](https://github.com/qgis/QGIS/issues/48965) | [PR #48968](https://github.com/qgis/QGIS/pull/48968) | [PR #48973](https://github.com/qgis/QGIS/pull/48973) |
| Przegląd i ukończenie otwartego PR [PR #48314](https://github.com/qgis/QGIS/pull/48314) |  |  |  |
| Naprawiono atrybuty diagramów definiowane wyrażeniami opartymi na geometrii | [#47800](https://github.com/qgis/QGIS/issues/47800) | [PR #48893](https://github.com/qgis/QGIS/pull/48893) | [PR #48911](https://github.com/qgis/QGIS/pull/48911) |
| Naprawiono utratę dokładności podczas ręcznego wprowadzania zasięgu w widżetach zasięgu narzędzi przetwarzania | [#48887](https://github.com/qgis/QGIS/issues/48887) | [PR #48895](https://github.com/qgis/QGIS/pull/48895) | [PR #48910](https://github.com/qgis/QGIS/pull/48910) |
| Poprawiono zbyt małe rozmiary niektórych ikon na ekranach HiDPI | nie zgłoszono | [PR #48875](https://github.com/qgis/QGIS/pull/48875) | Niewskazane |
| Udostępniono warstwę pokrycia atlasu w kreatorze wyrażeń dla niestandardowego formatu siatki | [#48833](https://github.com/qgis/QGIS/issues/48833) | [PR #48839](https://github.com/qgis/QGIS/pull/48839) | [PR #48894](https://github.com/qgis/QGIS/pull/48894) |
| Naprawiono regresję, przez którą domyślny styl zdefiniowany przez użytkownika nie był stosowany do plików Mapinfo TAB | [#48667](https://github.com/qgis/QGIS/issues/48667) | [PR #48840](https://github.com/qgis/QGIS/pull/48840) | [PR #48892](https://github.com/qgis/QGIS/pull/48892) |
| Naprawiono wybieranie wartości z QgsFeatureListComboBox | [#48459](https://github.com/qgis/QGIS/issues/48459) | [PR #48841](https://github.com/qgis/QGIS/pull/48841) | [PR #48881](https://github.com/qgis/QGIS/pull/48881) |
| Poprawiono wartości przywracane przy czyszczeniu pól liczbowych przesunięcia wzdłuż linii | nie zgłoszono | [PR #48872](https://github.com/qgis/QGIS/pull/48872) | [PR #48878](https://github.com/qgis/QGIS/pull/48878) |
| Popraw niejednoznaczne ustawienie \"pokaż wszystkie etykiety\" i usuń regresje w etykietowaniu występujące przy błędnej interpretacji tego ustawienia | [#41043](https://github.com/qgis/QGIS/issues/41043) | [PR #48771](https://github.com/qgis/QGIS/pull/48771) | Zbyt daleko idące zmiany |
| Główna warstwa adnotacji powinna korzystać z układu współrzędnych projektu, o ile nie dodano do niej elementów | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | Zbyt daleko idące zmiany |
| Popraw niektóre mylące ostrzeżenia dotyczące transformacji dla układów współrzędnych niezwiązanych z Ziemią | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | Zbyt daleko idące zmiany |
| Nigdy nie wyświetlaj okna dialogowego wyboru transformacji dla pierwszej warstwy dodanej do projektu | nie zgłoszono | [PR #48811](https://github.com/qgis/QGIS/pull/48811) | [PR #48814](https://github.com/qgis/QGIS/pull/48814) |
| Zapewnij poprawne działanie wyrażeń na poziomie warstwy dla diagramów | [#47800](https://github.com/qgis/QGIS/issues/47800)0 | [PR #48803](https://github.com/qgis/QGIS/pull/48803) | [PR #48813](https://github.com/qgis/QGIS/pull/48813) |
| Naprawa obsługi źródeł WMTS z wymiarami w przeglądarce | [#36264](https://github.com/qgis/QGIS/issues/36264) | [PR #48800](https://github.com/qgis/QGIS/pull/48800) | [PR #48812](https://github.com/qgis/QGIS/pull/48812) |
| Zapewnienie zmiany wszystkich jednostek podczas ustawiania jednostki wyjściowej symbolu | [#45961](https://github.com/qgis/QGIS/issues/45961) | [PR #48786](https://github.com/qgis/QGIS/pull/48786) |  |
| Naprawa utraty stylu warstwy siatki podczas poprawiania nieprawidłowej ścieżki do warstwy siatki | nie zgłoszono | [PR #48765](https://github.com/qgis/QGIS/pull/48765) | [PR #48768](https://github.com/qgis/QGIS/pull/48768) |
| Wyświetlanie podświetlenia przypiętych etykiet również dla przypiętych etykiet zakrzywionych | [#48753](https://github.com/qgis/QGIS/issues/48753) | [PR #48764](https://github.com/qgis/QGIS/pull/48764) | N/A |
| Nieukrywanie części widżetu modułu renderującego siatkę, gdy warstwa jest nieprawidłowa | nie zgłoszono | [PR #48757](https://github.com/qgis/QGIS/pull/48757) |  |
| Dodanie widżetu krycia warstwy w widżecie właściwości modułu renderującego warstwę siatki | nie zgłoszono | [PR #48756](https://github.com/qgis/QGIS/pull/48756) |  |
| Przegląd i dokończenie otwartego PR [PR #44941](https://github.com/qgis/QGIS/pull/44941) |  |  |  |
| Naprawa awarii przy dostępie do QgsProject::instance(), gdy nie istnieje QgsApplication | nie zgłoszono | [PR #48721](https://github.com/qgis/QGIS/pull/48721) | N/A |
| Lepszy sposób filtrowania list według znaczników, działający w różnych stylach | [#48659](https://github.com/qgis/QGIS/issues/48659) | [PR #48689](https://github.com/qgis/QGIS/pull/48689) | N/A |
| Naprawa powolnego działania widoku układu przy włączonym atlasie i filtrze legendy | [#47033](https://github.com/qgis/QGIS/issues/47033) | [PR #48686](https://github.com/qgis/QGIS/pull/48686) | [PR #48704](https://github.com/qgis/QGIS/pull/48704) |
| Naprawa awarii po uruchomieniu modelu z okna dialogowego historii | [#40258](https://github.com/qgis/QGIS/issues/40258) | [PR #48687](https://github.com/qgis/QGIS/pull/48687) | [PR #48709](https://github.com/qgis/QGIS/pull/48709) |
| Naprawiono awarię przy zamykaniu QGIS | prawdopodobnie rozwiązuje szereg otwartych zgłoszeń, ale wymaga potwierdzenia przez użytkowników końcowych | [Zmiana 5b052730b5](https://github.com/qgis/QGIS/commit/5b052730b5c10f12570dd5e68fca1962f113b3f3) | Zbyt daleko idące zmiany |
| Dodano obsługę pól typu mapa do dostawcy danych w pamięci, zapobiegając utracie danych w modelach/przetwarzaniu | nie zgłoszono | [PR #48638](https://github.com/qgis/QGIS/pull/48638) | Zbyt daleko idące zmiany |
| Naprawiono awarię podczas konwersji geometrii krzywoliniowej na krzywe | [#48045](https://github.com/qgis/QGIS/issues/48045) | [#48045](https://github.com/qgis/QGIS/issues/48045) | [PR #49024](https://github.com/qgis/QGIS/pull/49024) |
| Usunięto liczne wycieki pamięci | nie zgłoszono | [PR #48590](https://github.com/qgis/QGIS/pull/48590) | N/A |
| Naprawiono przewijanie z wciśniętym klawiszem Ctrl na przyciskach symboli | nie zgłoszono | [PR #48581](https://github.com/qgis/QGIS/pull/48581) | N/A |

Poprawki tych błędów sfinansowała [QGIS.ORG (dzięki darowiznom i członkostwom wspierającym)](https://qgis.org/)

Błędy naprawił [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
