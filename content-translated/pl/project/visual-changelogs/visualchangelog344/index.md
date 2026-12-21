---
HasBanner: false
draft: false
releaseDate: '2025-06-20'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.44
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.44{#changelog344 }
<img src="images/projects/3807b5d1851cc87bda040f637e1f4024bc11c58a.png" class="img-responsive img-rounded center-block" />

Data wydania: 2025-06-20

Projekt QGIS z dumą ogłasza wydanie QGIS 3.44 — ważnej wersji, która stanowi zwieńczenie serii QGIS 3. Wydanie to pojawia się w dynamicznym i stale rozwijającym się ekosystemie wolnych i otwartych narzędzi geoprzestrzennych, bibliotek oraz wsparcia społeczności, który poszerza możliwości użytkowników na całym świecie. Bazując na solidnych fundamentach poprzednich wydań, QGIS 3.44 zapewnia wszystkim użytkownikom stabilną i dopracowaną pracę, podczas gdy projekt przechodzi na nowoczesny framework Qt6 wraz z nadchodzącym wydaniem [QGIS 4.0](https://blog.qgis.org/2025/04/17/qgis-is-moving-to-qt6-and-launching-qgis-4-0/) w październiku 2025 roku.

Jako ostatnie wydanie gałęzi QGIS 3.x wprowadzające nowe funkcje, ta wersja zapewnia niezawodne środowisko dla dotychczasowych procesów pracy, a twórcy wtyczek mogą spodziewać się płynnego przejścia między wydaniami, ponieważ QGIS 4.0 zachowa niezalecane interfejsy API, aby zminimalizować nakład pracy potrzebny do zapewnienia zgodności i umożliwić ekosystemowi rozwój wraz z główną aplikacją.

Choć wydanie skupia się na stabilności i dopracowaniu programu, zawiera też szereg istotnych ulepszeń, które usprawniają procesy pracy i poszerzają możliwości użytkowników w działaniach geoprzestrzennych. Obejmują one usprawnienia w zarządzaniu bazami danych i łączeniu się z nimi, większą elastyczność dostawców danych oraz nowe ustawienia projektu. Dobrze znane i lubiane narzędzia, takie jak panel narzędzi przetwarzania i wyrażenia QGIS, również doczekały się wielu ulepszeń, a możliwości kartograficzne poszerzono dzięki nowościom w etykietowaniu i układach.

Aby szybko zapoznać się ze wszystkimi wprowadzonymi nowymi funkcjami, możesz obejrzeć [film z najważniejszymi nowościami w YouTube](https://www.youtube.com/watch?v=5a02yaDKAiE).

[![](https://img.youtube.com/vi/5a02yaDKAiE/0.jpg)](https://www.youtube.com/watch?v=5a02yaDKAiE)

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt większe lub mniejsze kwoty, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby poznać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.
## Czas
### Funkcja: Udostępnianie wymiaru czasowego przez węzeł grupy WMS-T
Dla warstw WMS-T dodano nową opcję, która umożliwia węzłowi grupy w drzewie warstw udostępnianie wymiaru czasowego.

Pole wyboru we właściwościach grupy WMS umożliwia włączanie i wyłączanie obliczania tego wymiaru czasowego. Po włączeniu tej opcji wymiar czasowy byłby generowany rekurencyjnie na podstawie wymiarów czasowych warstw potomnych.

Grupa z wyłączonym obliczaniem wymiaru czasowego nie przekazywałaby wymiaru czasowego swoich elementów potomnych do elementu nadrzędnego.

Dodano również zakres dat dla wymiaru czasowego zgodnie ze standardami OGC WMS i ISO8601.

<img src="images/entries/4916ef1bc94c95cbcb5b66d83e4c4093fe411693" class="img-responsive img-rounded" />

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Dodanie stałej daty i godziny do trybu czasowego rastra
Umożliwia użytkownikowi wybór stałej daty i godziny we właściwościach czasowych warstwy rastrowej, co pozwala wyznaczyć początek i koniec zakresu czasowego na podstawie jednej wartości wejściowej.

<img src="images/entries/d61699232fef2797a38e3fcbe18c65d889896308" class="img-responsive img-rounded" />

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Interfejs użytkownika
### Funkcja: Otwieranie określonej zakładki w panelu dziennika komunikatów
QGIS obsługuje teraz otwieranie komunikatów w określonej zakładce panelu dziennika komunikatów.

Można to wykorzystać na przykład do bezpośredniego otwierania określonej zakładki dla danego dostawcy lub wtyczki.

W tym celu rozszerzono metodę `openMessageLog`, aby przyjmowała nazwę zakładki jako parametr. Jeśli zakładka o podanej nazwie nie zostanie znaleziona, panel zostanie wyświetlony w dotychczasowym stanie.

Zmiana obejmuje również rozszerzenie metody iface: `iface.openMessageLog( tab_name )`.

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Styl
### Funkcja: Dodanie opcji usuwania nieużywanych kategorii w widżecie renderowania symboli sklasyfikowanych
Do widżetu symboli sklasyfikowanych dodano nową opcję, która umożliwia użytkownikom zbiorcze usuwanie nieużywanych kategorii.

Użycie tej opcji spowoduje automatyczne zidentyfikowanie i usunięcie wszystkich kategorii, które nie mają odpowiedników w wartościach pola atrybutów lub wyrażenia używanego do kategoryzacji warstwy.

Jest to szczególnie przydatne podczas korzystania z przyciętego podzbioru danych, który odziedziczył duży zestaw sklasyfikowanych stylów.

<img src="images/entries/85eb6c595a8e44e2fd6deb1586215bc523861dfd.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Ben Wirf](https://github.com/benwirf)
## Etykietowanie
### Funkcja: Dodanie ustawień marginesu wokół etykiet i zapobiegania powtarzaniu się etykiet
Wprowadzono dwa nowe ustawienia etykiet warstw wektorowych:
- Margines wokół etykiet: Pozwala ustawić margines wokół etykiet warstwy, dzięki któremu żadne inne etykiety nie będą umieszczane w odległości od etykiet tej warstwy mniejszej niż szerokość marginesu.
- Zapobiegaj powtarzaniu się etykiet: Usuwa powtarzające się etykiety w odległości mniejszej niż minimalna we WSZYSTKICH warstwach, uwzględniając wielkość liter przy porównywaniu.

Można to wykorzystać do poprawy wyglądu etykiet podczas renderowania złożonych sytuacji geograficznych, na przykład danych sieci drogowej, gdzie drogi dwujezdniowe, drogi serwisowe i inne obiekty mogą powodować wyświetlanie wielu identycznych elementów etykiet blisko siebie.

<img src="images/entries/efc5a69fe9fa346ba7b2d6b9c3ec2b6d57b731d0.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Funkcje 3D
### Funkcja: Narzędzie przekroju
Dodano nowe narzędzie do tworzenia przekrojów w scenie 3D. Użytkownik może wskazać interesujący go obszar w widoku mapy 2D (klikając trzy punkty - punkt początkowy, punkt końcowy i punkt określający grubość przekroju), co spowoduje odfiltrowanie z widoku 3D wszystkiego poza tym obszarem. Kamera w widoku 3D również zostaje przesunięta tak, aby pokazywać interesujący obszar z boku.

W porównaniu z konfiguracją zasięgu widoku 3D narzędzie przekroju jest szybsze w użyciu (nie wymaga ponownego wczytywania całej sceny przy włączaniu i wyłączaniu przekroju), a także pozwala korzystać z obróconych obszarów prostokątnych.

<img src="images/entries/8034dbe7d55e297f052ef4d310beab10a56ddbb5.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowały Septima i Klimadatastyrelsen

Tę funkcję opracował [Matej Bagar](https://github.com/Withalion)
### Funkcja: Widok globe
Oprócz tradycyjnego widoku 3D opartego na odwzorowanym układzie współrzędnych dostępny jest nowy tryb scen 3D — widok globe.

Dowolny typ warstwy mapy może służyć jako tekstura 2D dla modelu globe. Obsługiwane są też moduły renderujące 3D dla warstw scen kafelkowych i warstw chmur punktów.

Widok globe wykorzystuje elipsoidę projektu do generowania siatki modelu globe. Można nawet używać innych ciał niebieskich, takich jak Mars czy Księżyc, jeśli układ współrzędnych projektu jest odpowiednio skonfigurowany.

Więcej informacji:
- [QEP \#301 - Duże sceny i globe w QGIS 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301)
- [Wpis na blogu Cesium](https://cesium.com/blog/2025/06/20/3d-globe-view-now-available-in-qgis/)

<img src="images/entries/b0ebe685540c3191ad07235d63e45176e9694551.png" class="img-responsive img-rounded" />

Funkcję sfinansowano z grantu Cesium Ecosystem Grant

Funkcję opracowały firmy Lutra Consulting i North Road
### Funkcja: Obsługa dużych scen 3D
We wcześniejszych wersjach QGIS widoki map 3D nie działały poprawnie ze scenami większymi niż 50-100 kilometrów z powodu problemów z dokładnością numeryczną — kamera poruszała się chaotycznie (do tego stopnia, że nie dało się z niej korzystać) lub obiekty drgały przy dużym powiększeniu. Problem ten został już rozwiązany — zarówno dla scen lokalnych, jak i scen w widoku globe, zgodnie z opisem w [QEP 301](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301).

Funkcję sfinansowano z grantu Cesium Ecosystem Grant

Funkcję opracowały firmy Lutra Consulting i North Road
## Chmury punktów
### Funkcja: Aktualizacja pdal_wrench do wersji v1.2
Zapewnia to:
- Lepszą obsługę wirtualnych chmur punktów (VPC) w algorytmach przetwarzania
- Możliwość bezpośredniego zapisu w formacie Cloud Optimized Point Cloud (COPC) dla różnych formatów danych

Więcej szczegółów na temat pozostałych ulepszeń znajdziesz w [dzienniku zmian pdal_wrench](https://github.com/PDAL/wrench/releases/tag/v1.2).

Tę funkcję sfinansował Landesamt für Vermessung und Geoinformation Vorarlberg

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Możliwość zapisu wyników algorytmów PDAL w formacie COPC
Dzięki zaktualizowanej zależności pdal_wrench wyniki algorytmów PDAL można generować jako chmury punktów zoptymalizowane do pracy w chmurze

Tę funkcję sfinansował Landesamt für Vermessung und Geoinformation Vorarlberg

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Automatyczne wykorzystywanie plików indeksu COPC w narzędziach przetwarzania
Jeśli plik COPC ma dostępny indeks, QGIS będzie teraz domyślnie korzystać z niego automatycznie podczas wykonywania operacji przetwarzania. Przyspieszy to niektóre operacje (np. przycinanie).

Tę funkcję sfinansował Landesamt für Vermessung und Geoinformation Vorarlberg

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Edycja chmur punktów
Można teraz edytować warstwy chmur punktów w widokach mapy 3D. Użytkownicy mogą wybrać atrybut do zmodyfikowania i wartość docelową, a następnie interaktywnie zaznaczyć punkty, które mają zostać zmodyfikowane.

Dostępnych jest kilka narzędzi mapy do zaznaczania punktów do edycji:
- Zaznacz poligonem
- Zaznacz pędzlem
- Zaznacz powyżej/poniżej linii

Użytkownicy mogą skonfigurować filtrowanie edytowanych punktów za pomocą wyrażeń QGIS, tak aby wartość atrybutu była zmieniana tylko dla niektórych punktów.

<div class="col-lg-8 col-md-offset-1">

<div class="iframe">

<div id="player">

</div>

<div class="player-unavailable">

# Wystąpił błąd.{#changelog344 }
<div class="submessage">

<a href="https://www.youtube.com/watch?v=TRxW-g0HYjU" target="_blank">Obejrzyj ten film na www.youtube.com</a> lub włącz JavaScript, jeśli jest wyłączony w przeglądarce.

</div>

</div>

</div>

</div>

Tę funkcję sfinansowały Septima i Klimadatastyrelsen

Tę funkcję opracowała firma Lutra Consulting
## Układy wydruku
### Funkcja: Dodano ustawienie długości wiersza do automatycznego zawijania tekstu legend w układach
Ustawienie automatycznego zawijania pozwala automatycznie zawijać tekst legendy po osiągnięciu stałej długości wiersza (określonej w milimetrach).

Można w ten sposób zapobiec nadmiernej szerokości automatycznie generowanych legend.

<img src="images/entries/ec81517776eea3e38142ca38436789fbdb9e7f9a.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma North Road dzięki SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wyrażenia
### Nowość: Dodanie funkcji repeat i wariantu funkcji reverse dla ciągów znaków
Nowe wyrażenia obejmują:
- Nową funkcję 'repeat', która powtarza ciąg znaków określoną liczbę razy
- Wariant funkcji 'reverse' dla ciągów znaków, który umożliwia ich odwracanie

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Nowość: Funkcje wyrażeń do tworzenia układu współrzędnych na podstawie definicji tekstowej i pobierania jego authid
Dodano nowe funkcje wyrażeń wspomagające zarządzanie układami współrzędnych, a mianowicie:
- **crs_from_text**: Tworzy układ współrzędnych na podstawie definicji tekstowej. Definicję można przedstawić jako kod układu współrzędnych w formacie `auth:id`, definicję WKT lub definicję tekstową układu współrzędnych w formacie PROJ.
- **crs_to_authid**: Zwraca identyfikator układu współrzędnych jako ciąg znaków w formacie `authority:id`, np. `EPSG:4326`.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
## Wektoryzacja
### Nowość: Dodanie zasad złączania
Podobnie jak w przypadku istniejących już „zasad” podziału i duplikowania, QGIS obsługuje teraz zasady złączania, które można skonfigurować, aby określić wartości początkowe w oknie dialogowym Złącz obiekty.

Zasady można ustawić osobno dla każdego pola na karcie Formularz atrybutów w oknie dialogowym Właściwości warstwy, w sekcji „Zasady” konfiguracji pola.

Zasady obejmują następujące metody:
- Suma: (Tylko pola liczbowe) Suma wartości
- Ważenie geometrią: (Tylko pola liczbowe) Stosuje średnią ważoną według geometrii
- Wartość domyślna: Używa wartości domyślnej ustawionej w QGIS
- Wyczyść pole: Czyści pole i używa wartości domyślnej od dostawcy danych (jeśli istnieje). Jeśli nie określono wartości, używana jest wartość z pierwszego obiektu (obecne zachowanie domyślne)
- Największa geometria: Używa wartości z obiektu o największej geometrii (określanej na podstawie długości (typy liniowe), powierzchni (typy poligonowe), liczby części (typy wielopunktowe))
- Wartość minimalna: (Tylko pola liczbowe) Najniższa wartość
- Wartość maksymalna: (Tylko pola liczbowe) Najwyższa wartość
- Ustaw na NULL: Ustawia wartość pola obiektu na NULL

<img src="images/entries/544229ddb1a9eb37b3deacd955241731f8aa4c59.png" class="img-responsive img-rounded" />

Opracowanie tej funkcji sfinansował Krajowy Urząd Geodezji Finlandii.

Tę funkcję opracował [Juho Ervasti](https://github.com/JuhoErvasti)
## Zarządzanie danymi
### Funkcja: Używanie HEIGHT_AVERAGE z RPC, gdy jest dostępne
QGIS może teraz dokładniej pozycjonować obrazy satelitarne, zwłaszcza te z produktów DIMAP / Pleiades NEO.

Dzięki temu ulepszeniu obrazy satelitarne tego typu będą wyświetlane we właściwym położeniu geograficznym z większą dokładnością, nawet bez dodatkowych danych wysokościowych.

<img src="images/entries/6dac68ebcbe251181b8b878ca25e96bee1bf2b33" class="img-responsive img-rounded" />

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Możliwość dostosowywania pól podczas importowania tabel bazy danych
Okno dialogowe importu tabel do bazy danych rozszerzono o nową sekcję mapowania pól, która daje użytkownikom kontrolę nad polami w tworzonej tabeli.

Użytkownicy mogą zmieniać nazwę, ustawiać dokładny typ docelowy i dostosowywać wyrażenie źródłowe dla każdego pola wyjściowego.

Można także wykluczać pola z importu lub tworzyć nowe pola, które nie istnieją w tabeli źródłowej.

<img src="images/entries/100dca954811ba2396b0fa2fa7edbbaec32dadb0" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie opcjonalnego filtrowania według zasięgu lub wyrażenia podczas importowania tabel do bazy danych
Podczas importowania tabeli do bazy danych za pośrednictwem przeglądarki użytkownik może teraz filtrować kopiowane rekordy według zasięgu lub wyrażenia.

<img src="images/entries/ac84f4eff2203d0b08b4577eeafa37cff09a6db1" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie obsługi zapisanych zapytań w oknie Wykonaj SQL
Okno dialogowe „Wykonaj SQL” obsługuje teraz zapisane zapytania, udostępniając funkcjonalność DB Managera w nowych narzędziach przeglądarki.

Użytkownicy mogą wstawiać zapisane zapytania do bieżącego zapytania, zapisywać nowe zapytania i usuwać zapytania za pomocą nowej akcji na pasku narzędzi.

Zapytania można przechowywać w bieżącym projekcie lub w lokalnym profilu użytkownika.

<img src="images/entries/b4d094f69e11aee5f1e2de7ad1ea40d3118b32fb.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Zapisywanie/wczytywanie zapytań SQL w oknach dialogowych „Wykonaj SQL”/„Aktualizuj SQL”
W oknach dialogowych „Wykonaj SQL” i „Aktualizuj SQL” dodano możliwość zapisywania zapytań SQL do plików tekstowych .sql i wczytywania ich z takich plików. Przenosi to funkcjonalność dostępną w DB Manager do podstawowych narzędzi obsługi połączeń z bazami danych w przeglądarce.

Interfejs zaprojektowano tak, aby działał podobnie jak inne standardowe elementy QGIS, takie jak edytor skryptów przetwarzania: na pasku narzędzi umieszczono działania „Zapisz” i „Wczytaj”, a także nowe działania dla innych standardowych operacji, w tym „Kopiuj”, „Wklej”, „Cofnij” i „Ponów”.

<img src="images/entries/6f5e0b09c033f427fb7f9162d1b2be5a763d674c" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość dodawania dodatkowych tokenów OAuth2 do nagłówków
Zaawansowane ustawienia konfiguracji OAuth2 umożliwiają teraz dołączanie dodatkowych tokenów wysyłanych przez punkt końcowy tokenów OAuth2 jako nagłówków żądań HTTP(S). Pozwala to na bardziej elastyczną obsługę konfiguracji OAuth, na przykład gdy niektórzy dostawcy dołączają tokeny OpenID do odpowiedzi zawierających tokeny.

Zmianę tę zintegrowano z zarządzaniem danymi uwierzytelniającymi i jest ona dostępna dla wszystkich usług OAuth2.

<img src="images/entries/2a9dadb3cfbf35b2efea8c7cd9dd4fe49ffbc292" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Zmiana wielkości liter w nazwach pól podczas importowania warstw wektorowych
Okno dialogowe „Importuj dane wektorowe”, służące do przenoszenia warstw wektorowych do źródeł danych, oferuje teraz opcję automatycznej zamiany wszystkich nazw pól na małe lub wielkie litery.

<img src="images/entries/dc2c1e575d451c7bd98fb6c3b0a7cebe2800fe04" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Importowanie tylko zaznaczonych obiektów do tabeli bazy danych
Podczas importowania obiektów warstwy do tabeli bazy danych nowa opcja w oknie dialogowym pozwala ograniczyć import do zaznaczonych obiektów. Opcja ta jest dostępna tylko wtedy, gdy na importowanej warstwie są aktualnie zaznaczone obiekty.

<img src="images/entries/4a0b7ca2843d5acb9b2c3b3b2a237d6f7e55a308" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Formularze i widżety
### Funkcja: Przełączanie między nazwami pól a ich aliasami w formularzach
Zgodnie z [QEP 401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md) we właściwościach warstwy wektorowej zastosowano widoki drzewa oparte na modelach.

Umożliwiło to wprowadzenie nowych funkcji, w tym przełączania między nazwami pól a ich aliasami zarówno w panelu Dostępne widżety, jak i w panelu Układ formularza.

Dodatkowe usprawnienia obejmują:
- Osierocone pola są wyróżniane w układzie formularza w taki sam sposób jak uszkodzone relacje.
- Usprawnienia dotyczące uszkodzonych relacji: zachowywanie nazw relacji, gdy relacja jest nadal dostępna w menedżerze relacji,

<img src="images/entries/5501d969ec51c06d6ecf49c691c484bec4d08b33.gif" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Funkcja: Dodanie pola wyszukiwania w projektancie formularzy atrybutów
Zgodnie z [QEP#401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md) projektant formularzy „przeciągnij i upuść” zawiera teraz pole wyszukiwania, które pozwala filtrować elementy według nazwy lub aliasu, co znacznie ułatwia pracę z tabelami i zestawami danych zawierającymi wiele pól atrybutów.

Ten filtr działa zarówno w panelu Dostępne widżety, jak i w panelu Układ formularza.

<img src="images/entries/3fefddf7d32b70bf849e390847eca7904ca85ea0.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Narzędzia analizy
### Funkcja: Dodanie parametrów wejściowych do panelu narzędzi w Projektancie modeli
Do Graficznego projektanta modeli dodano wspólny panel „Narzędzia”, który łączy obiekty z paneli „Wejście” i „Algorytm” w jednym panelu. Upraszcza to obsługę Graficznego projektanta modeli, pozwalając użytkownikom korzystać z filtrów wyszukiwania zamiast zarządzać osobnymi zakładkami z narzędziami projektanta modeli.

<img src="images/entries/2372c98c1724436a5d872bab22bd356ab6bae5d8.png" class="img-responsive img-rounded" />

Tę funkcję sfinansował region [Hauts-de-France](https://www.hautsdefrance.fr/)

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)
## Processing
### Funkcja: Przeniesienie narzędzia SAGA „Wypełnij obszary bezodpływowe Wang & Liu” do narzędzi natywnych
To narzędzie, na które było duże zapotrzebowanie, wydawało się niestabilne i podatne na błędy przy uruchamianiu za pośrednictwem wtyczki przetwarzania SAGA.

Udostępniono nowe narzędzie natywne, aby zapewnić zoptymalizowane, gotowe do użycia narzędzie, które działa stabilnie i skutecznie.

Należy pamiętać, że ta implementacja jest kopią implementacji SAGA, więc błędy obecne w kodzie źródłowym będą również występować w nowym narzędziu natywnym.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie interfejsu ustawień tworzenia rastra do kalkulatora rastrów
Ustawienia tworzenia rastra są teraz dostępne w interfejsie kalkulatora rastrów, zarówno w jego natywnym oknie dialogowym, jak i w oknie dialogowym algorytmu przetwarzania.

<img src="images/entries/f95b1f5cf9163bbb300ce45564d4e1a7a0877271.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Tymczasowe wyniki przetwarzania wsadowego
Narzędzie przetwarzania wsadowego obsługuje teraz tymczasowe warstwy wynikowe, co ułatwia tworzenie pośrednich źródeł danych i pozwala sprawniej eksperymentować.

<img src="images/entries/6c4eab5ac90474f0d924f460586ff36b9c8df288.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Dodanie podstawowej obsługi przeciągania i upuszczania w projektancie modeli
Graficzny projektant modeli QGIS obsługuje teraz niezależne gniazda powiązane z węzłami modelu, które można interaktywnie łączyć metodą „przeciągnij i upuść”.

Pozwala to użytkownikom szybko i łatwo połączyć wyjście jednego węzła z określonym wejściem innego bez konieczności osobnego konfigurowania wejść każdego węzła.

<img src="images/entries/00050aa06ae1565769944d24e26b9d938da2df6c.png" class="img-responsive img-rounded" />

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)
### Funkcja: Algorytm rangi rastra w narzędziach przetwarzania
Nowy algorytm „Ranga rastra” przyjmuje na wejściu zbiór rastrów i tworzy wynik z wartościami komórek odpowiadającymi wskazanej pozycji w uporządkowanej liście wartości komórek pobranych z wejściowego zbioru rastrów.

Na przykład, jeśli lista wartości wejściowych dla danej komórki to \[10,20,30,40\], a ranga wynosi 2, wartością wynikową będzie 20.

Algorytm pozwala również użyć ujemnego indeksu rangi. Dla tej samej listy wartości wejściowych, \[10,20,30,40\], i rangi -2 wartością wynikową byłoby 30.

Algorytm umożliwia też wybór sposobu obsługi wartości nodata. Domyślnie wartości nodata są wykluczane z listy, a dana komórka wynikowa otrzyma wartość nodata tylko wtedy, gdy ranga jest większa niż liczba wartości na liście. Użytkownicy mogą również wybrać alternatywny sposób działania, w którym wystąpienie co najmniej jednej wartości nodata dla danej komórki w warstwach wejściowych spowoduje nadanie wartości nodata tej komórce wynikowej.

<img src="images/entries/8fe5df608b4c445246e6e0f4379304e062e20b88" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Opcje projektu i programu
### Nowość: Dodanie ustawienia projektu dotyczącego obliczania skali, w tym nowej metody „skala na równiku”
Dodano ustawienie metody obliczania skali na poziomie projektu, z następującymi opcjami:
- przy górnej krawędzi mapy
- przy dolnej krawędzi mapy
- w środku mapy
- średnia w poziomie
- skala na równiku

Zmiana metody obliczania skali wpływa na działanie systemu w wielu obszarach, w tym:
- Nowe podziałki w układach będą domyślnie korzystać z metody obliczania skali ustawionej w projekcie
- Obliczenia skali zostaną dostosowane, co wpłynie m.in. na następujące elementy projektu:
  - renderowanie map w widżecie paska stanu
  - `@map_scale` i podobne metody API związane ze skalą
  - widoczność warstw i symboli zależna od skali
- Algorytmy przetwarzania renderujące mapy będą uwzględniać metodę obliczania skali wybraną w projekcie
- Metoda obliczania skali wpływa na renderowanie map w QGIS Server

Uwaga: to ustawienie NIE wpływa na rozmiary symbolizacji określone w jednostkach mapy.

Nowa metoda obliczania skali „skala na równiku” zawsze oblicza skalę na równiku, niezależnie od rzeczywistego zasięgu widocznej mapy. Można jej użyć do zapewnienia spójnej, stałej skali map w geograficznych układach odniesienia, niezależnie od szerokości geograficznych faktycznie widocznych na mapie. Uwaga: ta metoda ma zastosowanie wyłącznie przy obliczaniu skali w układzie odniesienia, którego jednostką są stopnie.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie filtra według wielu kodów krajów do lokalizatora geokodera Nominatim
Nowa opcjonalna wartość konfiguracyjna wyszukiwarki geokodera Nominatim pozwala ograniczyć wyniki do jednego lub większej liczby krajów przez podanie [dwuliterowych kodów krajów](https://wiki.openstreetmap.org/wiki/Nominatim/Country_Codes), do których użytkownik chce ograniczyć wyniki, w postaci ciągu znaków rozdzielonych przecinkami.

<img src="images/entries/ad98e211c26bc952c65e8c84b0323c866cc293f0" class="img-responsive img-rounded" />

Tę funkcję sfinansował [level2](https://level2.si/)

Tę funkcję opracował [Uroš Preložnik](https://github.com/uprel)
## Wykresy profili
### Funkcja: Dodanie obsługi wskaźników podsekcji
Wykresy przekrojów obsługują teraz wyświetlanie wskaźników podsekcji, które są rysowane jako pionowe linie w narzędziu przekroju. Rozwiązanie opiera się na ustaleniach z [QEP#260](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/260) i umożliwia dostosowanie symbolizacji wskaźników oraz wyświetlanie wskaźników podsekcji zarówno w widoku przekroju wysokościowego, jak i w elementach układu wydruku.

<img src="images/entries/4eb01abb7bde11412b39323f0dc89ac13958e050.png" class="img-responsive img-rounded" />

Tę funkcję sfinansował BRGM

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## Przeglądarka
### Funkcja: Przeniesienie historii zapytań SQL do przeglądarki
Panel historii zapytań do bazy danych jest teraz wyświetlany w oknie dialogowym Wykonaj SQL w przeglądarce, zgodnie z [QEP#332](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-332-sql-query-history.md).

Dodano w ten sposób nową akcję najwyższego poziomu, która otwiera okno historii zapytań.

<img src="images/entries/0790aa10b23a8a21663586201234bb438b88bb21.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowano z programu grantowego QGIS 2025

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Usprawnione zarządzanie projektami zapisanymi w PostgreSQL
QGIS udostępnia teraz w przeglądarce ustawienia umożliwiające zarządzanie projektami QGIS zapisanymi w bazie danych PostGIS. Nowe funkcje umożliwiają:
- Zmień nazwę projektu
- Usuń projekt
- Duplikuj projekt
- Przenieś projekt do schematu

<img src="images/entries/2ab1e23aae557053f6271e23db145fc791f425ee" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Wyświetlanie okna dialogowego podczas importowania tabel za pomocą przeglądarki i udostępnianie użytkownikom ustawień sterujących importem
Podczas przeciągania warstw do źródeł danych w przeglądarce QGIS nowe okno dialogowe będzie prosić użytkowników o bardziej szczegółową konfigurację importu, podobnie jak przy importowaniu danych za pomocą wtyczki DB Manager.

Należy pamiętać, że działa to tylko wtedy, gdy zaznaczona jest jedna warstwa. Zaznaczenie wielu warstw nadal będzie powodować natychmiastowy import.

Dodano również pozycję „Importuj tabelę wektorową..” w menu kontekstowym, która umożliwia importowanie bezpośrednio z warstw bieżącego projektu do schematu docelowego.

Ustawienia w oknie dialogowym obejmują:
- Zmiana nazwy tabeli docelowej
- Zastąp tabelę docelową
- Ustaw klucz główny
- Ustaw kolumnę geometrii
- Ustaw docelowy układ współrzędnych
- Ustaw komentarz do tabeli wynikowej

Prace te wymagały refaktoryzacji szeregu elementów wewnętrznej architektury związanych z implementacją przeglądarki QGIS i dostawców danych. Częściowo opierały się na pracach [@JanCaha](https://github.com/JanCaha) nad przeniesieniem funkcji importu do Postgresa z DB Managera do przeglądarki QGIS.

Należy pamiętać, że ta funkcja nie obsługuje obecnie baz danych Oracle ze względu na starsze mechanizmy wykorzystywane przez dostawcę danych Oracle.

<img src="images/entries/eedf110211aebb2acf61d89108d15ada41b616c8" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Przenoszenie tabeli do innego schematu w dostawcy PostgreSQL
Tabele PostgreSQL można teraz przenosić do innego schematu bezpośrednio w przeglądarce QGIS.

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Możliwość zmiany nazw pól w PostgreSQL
QGIS umożliwia teraz zmianę nazw pól w tabelach PostgreSQL bezpośrednio w interfejsie przeglądarki QGIS.

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Źródła danych
### Funkcja: Dodanie parametru featureMode dla WFS
URI i interfejs użytkownika dostawcy WFS obsługują teraz parametr „featureMode” z następującymi ustawieniami:
- default (Użyj domyślnej konfiguracji serwera)
- SimpleFeatures (Włącz uproszczenie zwracanych obiektów)
- ComplexFeatures (Wyłącz uproszczenie zwracanych obiektów)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Dodaj ustawienie połączenia ograniczające je do wybranego schematu PostgreSQL
Ta funkcja pozwala użytkownikom wskazać pojedynczy schemat, do którego zostanie ograniczone połączenie z bazą Postgres, podobnie jak równoważne ustawienie dostawcy Oracle.

Po skonfigurowaniu tego ustawienia w panelu przeglądarki i w oknie wyboru źródła danych dla tego połączenia będą uwzględniane tylko tabele ze wskazanego schematu.

Pozwala to ograniczyć obciążenie bazy danych związane z wczytywaniem listy tabel dla połączenia z dużą bazą danych.

<img src="images/entries/14da725b2b420a05075ba1b09c83786bf5c839f3" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Regiodata

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodaj opcję używania żądań POST w połączeniach WFS
Domyślnie połączenia z serwerem WFS będą nawiązywane za pomocą żądań GET; użytkownicy będą jednak mogli teraz przełączać wybrane połączenia WFS na metodę HTTP POST, co zapewni większą elastyczność konfiguracji usług sieciowych.

<img src="images/entries/4a70618846a5eac6a459a0262887e3474bb1c091" class="img-responsive img-rounded" />

Tę funkcję sfinansowała rada Dorset.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość używania zapytań SQL jako źródeł warstw z SQL Server
QGIS umożliwia teraz wczytywanie zapytań SQL Server jako warstw mapy z przeglądarki oraz aktualizowanie kodu SQL istniejących warstw zapytań.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Funkcja: Możliwość konfigurowania rozmiaru pamięci podręcznej projektów na serwerze
Dodano nową zmienną środowiskową `QGIS_SERVER_PROJECT_CACHE_SIZE`, która umożliwia konfigurowanie kosztu QCache — wcześniej wartość ta była zapisana na stałe w kodzie.

Tę funkcję opracował [Sandro Mani](https://github.com/manisandro)
### Funkcja: Dodawanie właściwości serwera do grupy w drzewie warstw
Użytkownicy mogą teraz edytować dodatkowe właściwości serwera dla grupy w drzewie warstw, które będą zwracane w żądaniu GetCapabilities. Zestaw dostępnych właściwości, obejmujący dotąd krótką nazwę, tytuł i streszczenie, rozszerzono o:
- Słowa kluczowe
- Adres URL danych (z formatem)
- Tytuł i adres URL informacji o autorstwie
- URL metadanych
- Adres URL i format legendy (domyślnie legenda zostanie wygenerowana)

<img src="images/entries/41632eca99d103daf60c2d90b21ce9a543dfc53f.png" class="img-responsive img-rounded" />

Tę funkcję sfinansował Ifremer

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Programowalność
### Funkcja: Dodanie metody konwersji geometrii shapely na geometrię QGIS
Zgodnie z [QEP#227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227) dodano nową metodę `QgsGeometry.from_shapely()`, która tworzy obiekt QgsGeometry z obiektu shapely, aby usprawnić integrację z biblioteką geometrii shapely, zachowując ją jako zależność opcjonalną.

Tę funkcję opracował [Till Frankenbach](https://github.com/merydian)
### Funkcja: Udostępnienie narzędzi GPS QGIS w API Pythona i wtyczkom
Klasa narzędzi GPS jest teraz dostępna w API PyQGIS za pośrednictwem zupełnie nowej klasy `QgsAppGpsTools`, do której dostęp zapewnia `QgisInterface::gpsTools()`, dzięki czemu wtyczki mają większą kontrolę nad sesją śledzenia GPS w QGIS.

Od wersji QGIS 3.44 wtyczki mogą tworzyć obiekt warstwy wektorowej na podstawie bieżącego śladu GPS za pomocą metody `iface.gpsTools().createFeatureFromGpsTrack()`.

Udostępnia to również dodatkowe funkcje, takie jak ustawianie symbolu linii śladu GPS przez zmianę odpowiedniego ustawienia w `QgsOptions` i odpowiednią aktualizację geometrii bieżącego śladu GPS, jeśli taki istnieje, np. `iface.gpsTools().setGpsTrackLineSymbol( line_symbol )`

Tę funkcję sfinansowała [Duńska Agencja Przyrody, Naturstyrelsen](https://naturstyrelsen.dk/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Import CSV do GeoPackage ( dane x/y) pomija ponad 5 mln wierszy | [\#60966](https://github.com/qgis/QGIS/issues/60966) | Nie udało się odtworzyć |  |
| OGC API: Żądanie utworzenia obiektu kończy się niepowodzeniem, gdy nagłówek Location jest zapisany małymi literami | [\#61729](https://github.com/qgis/QGIS/issues/61729) | [PR \#61814](https://github.com/qgis/QGIS/pull/61814) | [PR \#61835](https://github.com/qgis/QGIS/pull/61835) |
| \[Przeniesienie do wersji 3.40\] Przenieś brakujące commity | [lista dyskusyjna](https://lists.osgeo.org/pipermail/qgis-developer/2025-May/067555.html) |  | [PR \#61843](https://github.com/qgis/QGIS/pull/61843) |
| Przetwarzanie : nie można zaimportować tabeli nieprzestrzennej do PostGreSQL za pomocą polecenia OGR w narzędziach przetwarzania | [\#61655](https://github.com/qgis/QGIS/issues/61655) | [PR \#61868](https://github.com/qgis/QGIS/pull/61868) | [PR \#62023](https://github.com/qgis/QGIS/pull/62023) |
| Nie można zapisać wartości Null w polu typu Interger64 w plikach GeoPackage | [\#61787](https://github.com/qgis/QGIS/issues/61787) | nie mogę odtworzyć |  |
| Błąd obsługi GML w odpowiedzi na żądanie GetFeature w usłudze WFS | [\#60879](https://github.com/qgis/QGIS/issues/60879) | [PR \#61872](https://github.com/qgis/QGIS/pull/61872) | [PR \#61895](https://github.com/qgis/QGIS/pull/61895) |
| \[Testy\] Napraw i odblokuj PyQgsLayerDefinition w QT6 |  | [PR \#61874](https://github.com/qgis/QGIS/pull/61874) | N/A |
| \[Testy\] Napraw test_core_ogcutils w QT6 |  | [PR \#61876](https://github.com/qgis/QGIS/pull/61876) | N/A |
| \[Testy\] Napraw PyQgsDelimitedTextProvider w QT6 |  | [PR \#61877](https://github.com/qgis/QGIS/pull/61877) | N/A |
| \[Testy\] Napraw PyQgsSymbolLayerReadSld w QT6 |  | [PR \#61878](https://github.com/qgis/QGIS/pull/61878) | N/A |
| nietypowe ścieżki dołączania zawierające słowa kluczowe cmake | [\#61887](https://github.com/qgis/QGIS/issues/61887) | [PR \#61894](https://github.com/qgis/QGIS/pull/61894) | N/A |
| Operacja GetProjectSettings w QGIS Server nie zwraca już EX_GeographicBoundingBox dla odwzorowań o odwróconej kolejności osi | [\#61999](https://github.com/qgis/QGIS/issues/61999) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Odwzorowanie Spilhausa nie jest wyświetlane w całości w QGIS 3.42.1 | [\#61318](https://github.com/qgis/QGIS/issues/61318) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Testy QT6: napraw PyQgsServerAccessControlWFSTransactional |  | [PR \#62034](https://github.com/qgis/QGIS/pull/62034) | N/A |
| OAPIF: wyrażenie CQL filtra warstwy nie jest używane w żądaniu | [\#60092](https://github.com/qgis/QGIS/issues/60092) | [PR \#62156](https://github.com/qgis/QGIS/pull/62156) | [PR \#62186](https://github.com/qgis/QGIS/pull/62186) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server - Tło etykiet staje się przezroczyste w zależności od przezroczystości warstwy | [\#61801](https://github.com/qgis/QGIS/issues/61801) | Nie zostanie naprawione (to nie błąd) |  |
| Niespójna zawartość specyfikacji OpenAPI dla OGC API | [\#61848](https://github.com/qgis/QGIS/issues/61848) | [PR \#61903](https://github.com/qgis/QGIS/pull/61903) | [PR \#61922](https://github.com/qgis/QGIS/pull/61922) |
| QGIS Server nie wymienia jednej z warstw w odpowiedzi WMS GetCapabilities, gdy używana jest transformacja układu odniesienia | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Oczekiwanie na odpowiedź |  |
| QGIS Server 3.40.4 - Nieprawidłowa strategia buforowania | [\#60947](https://github.com/qgis/QGIS/issues/60947) | [PR \#61907](https://github.com/qgis/QGIS/pull/61907) | N/A |
| Serwer LTR: nieprawidłowe działanie opisu kolekcji OAPIF/WFS3 - pusta warstwa pg z identyfikatorem SRID strefy UTM | [\#60686](https://github.com/qgis/QGIS/issues/60686) | nie mogę odtworzyć |  |
| Nieprawidłowe renderowanie dla HIGHLIGHT_LABEL_ROTATION powyżej 89° | [\#54598](https://github.com/qgis/QGIS/issues/54598) | Stare zgłoszenie: zapytano autora i oznaczono jako oczekujące na informacje zwrotne |  |
| Domyślna wartość CGIDIR dla systemu UNIX jest błędna (bin, powinno być libexec/cgi-bin, a przynajmniej nie bin) | [\#54424](https://github.com/qgis/QGIS/issues/54424) | Stare zgłoszenie: poproszono o informacje zwrotne |  |
| Problem z wydajnością podczas edycji dużych warstw PostGIS. | [\#61879](https://github.com/qgis/QGIS/issues/61879) | Za mało informacji: ustawiono status oczekiwania na informacje zwrotne i zalecono zatrudnienie konsultanta |  |
| Nowe okno dialogowe połączenia HTTP (WMS i pokrewne usługi) jest zbyt wysokie | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61912](https://github.com/qgis/QGIS/pull/61912) | Niekrytyczny |
| Problemy z wartością \<NULL\> w mapie wartości | [\#61865](https://github.com/qgis/QGIS/issues/61865) | [PR \#61915](https://github.com/qgis/QGIS/pull/61915) | [PR \#61939](https://github.com/qgis/QGIS/pull/61939) |
| Ograniczenie oparte na wyrażeniu wymaga uwzględniania wielkości liter w nazwach pól, gdy formularz jest otwarty | [\#61740](https://github.com/qgis/QGIS/issues/61740) | [PR \#61928](https://github.com/qgis/QGIS/pull/61928) | [PR \#61949](https://github.com/qgis/QGIS/pull/61949) |
| Pola atrybutów zawierające tablice JSON nie są obsługiwane | [\#61728](https://github.com/qgis/QGIS/issues/61728) | [PR \#61938](https://github.com/qgis/QGIS/pull/61938) | Ryzykowne |
| WMS: Parser błędnie zakłada, że PositionType zawiera tylko jedną spację (choć może ich być więcej) | [\#61399](https://github.com/qgis/QGIS/issues/61399) | [PR \#61963](https://github.com/qgis/QGIS/pull/61963) | [PR \#61986](https://github.com/qgis/QGIS/pull/61986) |
| Klasyfikacja stopniowa pozwala wybrać pola daty oraz daty i czasu, ale ich nie obsługuje | [\#61767](https://github.com/qgis/QGIS/issues/61767) | [PR \#61964](https://github.com/qgis/QGIS/pull/61964) | [PR \#61987](https://github.com/qgis/QGIS/pull/61987) |
| Zaawansowana digitalizacja: pływający panel nie działa poprawnie | [\#61587](https://github.com/qgis/QGIS/issues/61587) | [PR \#61979](https://github.com/qgis/QGIS/pull/61979) | [PR \#62114](https://github.com/qgis/QGIS/pull/62114) |
| QGIS Server ujmuje podpowiedź mapy w formacie HTML w cudzysłowy | [\#61380](https://github.com/qgis/QGIS/issues/61380) | nie będzie naprawiane (to nie błąd) |  |
| Opcja ukrywania warstwy pokrycia pozostaje aktywna po wyłączeniu generowania atlasu w układzie | [\#61946](https://github.com/qgis/QGIS/issues/61946) | [PR \#61993](https://github.com/qgis/QGIS/pull/61993) | [PR \#62066](https://github.com/qgis/QGIS/pull/62066) |
| Niepożądane resetowanie jednostki odległości/powierzchni wybranej przez użytkownika w narzędziach przetwarzania | [\#61470](https://github.com/qgis/QGIS/issues/61470) | [PR \#61997](https://github.com/qgis/QGIS/pull/61997) | [Propozycja zmian \#62021](https://github.com/qgis/QGIS/pull/62021) |
| PG: Nie można dodać/zaktualizować obiektu, gdy pole liczbowe z liczbową wartością domyślną jest ustawione na wartość domyślną | [\#61529](https://github.com/qgis/QGIS/issues/61529) | [Propozycja zmian \#62010](https://github.com/qgis/QGIS/pull/62010) | Ryzykowne |
| W algorytmie „Przekształć pola” pola dla „Wyrażenia źródłowego” są wczytywane z niewłaściwej warstwy, gdy zaznaczona jest opcja „Tylko zaznaczone obiekty” | [\#62019](https://github.com/qgis/QGIS/issues/62019) | [PR \#62124](https://github.com/qgis/QGIS/pull/62124) | [PR \#62235](https://github.com/qgis/QGIS/pull/62235) |
| Nieprawidłowa strefa czasowa z wartości domyślnej podczas dodawania obiektu potomnego | [\#62121](https://github.com/qgis/QGIS/issues/62121) | nie będzie naprawiane (to nie błąd) |  |
| Pomiar elipsoidalny nie działa, gdy projekt korzysta z niestandardowego układu współrzędnych | [\#61299](https://github.com/qgis/QGIS/issues/61299) | [PR \#62212](https://github.com/qgis/QGIS/pull/62212) | [PR \#62252](https://github.com/qgis/QGIS/pull/62252) |
| \[Przetwarzanie\] „Zaznacz wyrażeniem” nie działa z niektórymi wyrażeniami | [\#62231](https://github.com/qgis/QGIS/issues/62231) | [PR \#62233](https://github.com/qgis/QGIS/pull/62233) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: wartość ustawień regionalnych jest zapisywana tylko wtedy, gdy nie jest pusta | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Zasięg nie jest aktualizowany po digitalizacji obiektów w warstwie tymczasowej | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problem z operacjami geometrii combine i mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Awaria podczas aktywacji atlasu | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: wartość ustawień regionalnych jest zapisywana tylko wtedy, gdy nie jest pusta | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Zasięg nie jest aktualizowany po digitalizacji obiektów w warstwie tymczasowej | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problem z operacjami geometrii combine i mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Awaria podczas aktywacji atlasu | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów wprowadzone przez Alexandra Bruya (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Lepsza obsługa SQL i warstw wirtualnych jako danych wejściowych w module Przetwarzanie | [\#39138](https://github.com/qgis/QGIS/issues/39138) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| Użycie warstwy wirtualnej powoduje błąd w algorytmach przetwarzania GDAL | [\#59364](https://github.com/qgis/QGIS/issues/59364) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| włącz GdalAlgorithmsVectorTest w QT6 |  | [PR \#61882](https://github.com/qgis/QGIS/pull/61882) | N/A |
| napraw test PyQgsFloatingWidget w Qt6 |  | [PR \#61885](https://github.com/qgis/QGIS/pull/61885) | N/A |
| napraw test PyQgsNetworkAccessManager w Qt6 |  | [PR \#61886](https://github.com/qgis/QGIS/pull/61886) | N/A |
| włącz testy algorytmów QGIS (część 2) w Qt6 |  | [PR \#61888](https://github.com/qgis/QGIS/pull/61888) | N/A |
| Ujednolicenie terminologii GeoPackage | [\#60990](https://github.com/qgis/QGIS/issues/60990) | [PR \#61893](https://github.com/qgis/QGIS/pull/61893) | N/A |
| Niesparowane wywołania QSettings.beginReadArray/endArray | [\#61373](https://github.com/qgis/QGIS/issues/61373) | [PR \#61904](https://github.com/qgis/QGIS/pull/61904) | [PR \#61923](https://github.com/qgis/QGIS/pull/61923) |
| Stylizacja siatki, dokładność wydaje się zbyt mała? | [\#50950](https://github.com/qgis/QGIS/issues/50950) | [PR \#61905](https://github.com/qgis/QGIS/pull/61905) | [PR \#61926](https://github.com/qgis/QGIS/pull/61926) |
| Niespójność w oknach dialogowych połączeń / warstw PostgreSQL / PostGIS | [\#59886](https://github.com/qgis/QGIS/issues/59886) | [PR \#61908](https://github.com/qgis/QGIS/pull/61908) | N/A |
| „Przesuń geometrię” nie tworzy wektora 3D z 2D, jeśli deltaZ jest wyrażeniem | [\#56495](https://github.com/qgis/QGIS/issues/56495) | [PR \#61906](https://github.com/qgis/QGIS/pull/61906) | [PR \#61933](https://github.com/qgis/QGIS/pull/61933) |
| Po usunięciu nowo dodanej warstwy XYZ...nadal istnieje | [\#53933](https://github.com/qgis/QGIS/issues/53933) | nie mogę odtworzyć |  |
| TypeError: EnumType.**call**()... | [\#58312](https://github.com/qgis/QGIS/issues/58312) | nie mogę odtworzyć |  |
| projects/anonymize\_\*\_projects nie wpływa na projectMetadata.author | [\#42413](https://github.com/qgis/QGIS/issues/42413) | [PR \#61945](https://github.com/qgis/QGIS/pull/61945) | [PR \#61959](https://github.com/qgis/QGIS/pull/61959) |
| Niespójności w oknach dialogowych połączeń dostawców danych | [\#43951](https://github.com/qgis/QGIS/issues/43951) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | N/A |
| Zbyt wysokie okna menedżera źródeł i konfiguracji WMS | [\#60477](https://github.com/qgis/QGIS/issues/60477) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | N/A |
| Nowe okno dialogowe połączenia HTTP (WMS i pokrewne usługi) jest zbyt wysokie | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | N/A |
| Powielone objectName w oknie dialogowym Oracle | nie zgłoszono | [PR \#61944](https://github.com/qgis/QGIS/pull/61944) | N/A |
| „Zapisz jako” nie działa... | [\#30130](https://github.com/qgis/QGIS/issues/30130) | [PR \#61960](https://github.com/qgis/QGIS/pull/61960) | N/A |
| Zmiana układu współrzędnych projektu...nie aktualizuje informacji o układzie wyświetlanych współrzędnych | [\#61684](https://github.com/qgis/QGIS/issues/61684) | [PR \#61995](https://github.com/qgis/QGIS/pull/61995) | N/A |
| Widżet wyboru układu współrzędnych nie jest aktualizowany po zmianie układu współrzędnych projektu | [\#56454](https://github.com/qgis/QGIS/issues/56454) | [PR \#61989](https://github.com/qgis/QGIS/pull/61989) | [PR \#62022](https://github.com/qgis/QGIS/pull/62022) |
| Brak możliwości wyboru stylów domyślnych/projektu... | [\#58653](https://github.com/qgis/QGIS/issues/58653) | [PR \#62012](https://github.com/qgis/QGIS/pull/62012) | N/A |
| Zmiana układu współrzędnych nowego projektu nie zmienia układu współrzędnych adnotacji | [\#48046](https://github.com/qgis/QGIS/issues/48046) | nie można odtworzyć, już naprawiono |  |
| Właściwość „editable” wprowadza w błąd w widoku JSON | [\#47755](https://github.com/qgis/QGIS/issues/47755) | [PR \#62064](https://github.com/qgis/QGIS/pull/62064) | N/A |
| Ikona „Bieżący układ współrzędnych” pokazuje poprzedni układ współrzędnych | [\#53768](https://github.com/qgis/QGIS/issues/53768) | [PR \#62209](https://github.com/qgis/QGIS/pull/62209) | [PR \#62236](https://github.com/qgis/QGIS/pull/62236) |
| Awaria po kliknięciu węzła tabeli relacji | [\#56481](https://github.com/qgis/QGIS/issues/56481) | nie mogę odtworzyć |  |
| Plik dokumentacji grass7.txt jest nieaktualny | [\#29140](https://github.com/qgis/QGIS/issues/29140) | [PR \#62210](https://github.com/qgis/QGIS/pull/62210) | N/A |
| AttributeError: obiekt 'NoneType' nie ma atrybutu 'fields' | [\#62224](https://github.com/qgis/QGIS/issues/62224) | [PR \#62253](https://github.com/qgis/QGIS/pull/62253) | [PR \#62291](https://github.com/qgis/QGIS/pull/62291) |
| Wybór pola nie jest usuwany przy zmianie warstwy w narzędziach przetwarzania | [\#39351](https://github.com/qgis/QGIS/issues/39351) | [PR \#62241](https://github.com/qgis/QGIS/pull/62241) | [PR \#62305](https://github.com/qgis/QGIS/pull/62305) |
| pyqgis: QgsGraph | [\#56172](https://github.com/qgis/QGIS/issues/56172) | [PR \#62316](https://github.com/qgis/QGIS/pull/62316) | N/A |
| qgsidentifyresultsdialog.cpp: „najlepsze podejście” a „stare, podatne na błędy podejście” | [\#61499](https://github.com/qgis/QGIS/issues/61499) | nie mogę odtworzyć |  |
| eksport do .dxf ustawia jednostki na cale systemu imperialnego | [\#50579](https://github.com/qgis/QGIS/issues/50579) | u mnie działa, naprawiono w projekcie nadrzędnym |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Autorem tej funkcji jest [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa (LutraConsulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Błąd połączenia klienta STAC | [\#62232](https://github.com/qgis/QGIS/issues/62232) | [PR \#62258](https://github.com/qgis/QGIS/pull/62258) | N/A |
| \[przeglądarka\] Niewłaściwe menu w menu kontekstowym połączenia Postgres | [\#62183](https://github.com/qgis/QGIS/issues/62183) | [PR \#62270](https://github.com/qgis/QGIS/pull/62270#discussion_r2149355232) | N/A |
| Awaria QGIS z gałęzi głównej przy próbie użycia narzędzia zmiany kształtu obiektów | [\#55859](https://github.com/qgis/QGIS/issues/55859) | [PR \#62295](https://github.com/qgis/QGIS/pull/62295) | [PR \#62326](https://github.com/qgis/QGIS/pull/62326) |
| Narzędzie „Zmień kształt obiektów” nie obsługuje powstających eksklaw | [\#24884](https://github.com/qgis/QGIS/issues/24884) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Narzędzie zmiany kształtu nie uwzględnia opcji „Unikaj nakładania się”, gdy obiekt jest zaznaczony. | [\#61720](https://github.com/qgis/QGIS/issues/61720) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Naprawa zmiany kształtu podczas przyciągania do segmentu | nie zgłoszono | [PR \#62315](https://github.com/qgis/QGIS/pull/62315) |  |
| Nieobsłużony wyjątek GEOS podczas zmiany kształtu | nie zgłoszono | [PR \#62322](https://github.com/qgis/QGIS/pull/62322) |  |
| Zmiana kształtu zwraca Success zamiast NothingHappened | nie zgłoszono | [PR \#62323](https://github.com/qgis/QGIS/pull/62323) | [PR \#62336](https://github.com/qgis/QGIS/pull/62336) |
| Narzędzie zmiany kształtu próbuje wykonać operację po wprowadzeniu tylko jednego punktu podczas digitalizacji | nie zgłoszono | [PR \#62324](https://github.com/qgis/QGIS/pull/62324) |  |
| Naprawa awarii podczas cofania wprowadzenia pierwszego punktu w narzędziach mapy do rysowania kształtów | nie zgłoszono | [PR \#62335](https://github.com/qgis/QGIS/pull/62335) |  |
| Naprawiono awarie narzędzi rysowania kształtów przy zbyt małej liczbie wprowadzonych punktów | nie zgłoszono | [PR \#62338](https://github.com/qgis/QGIS/pull/62338) |  |
| Awaria przy każdej próbie modyfikacji poligonu z aktywną opcją „Włącz trasowanie”. | [\#60856](https://github.com/qgis/QGIS/issues/60856) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| uruchomienie funkcji trasowania w zestawie narzędzi przyciągania powoduje zamknięcie QGIS | [\#60978](https://github.com/qgis/QGIS/issues/60978) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Awaria podczas digitalizacji wektorowej z użyciem narzędzia trasowania | [\#62163](https://github.com/qgis/QGIS/issues/62163) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| QGIS 3.40.7 Bratislava ulega awarii za każdym razem, gdy próbuję użyć narzędzia trasowania do tworzenia poligonów | [\#62342](https://github.com/qgis/QGIS/issues/62342) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Nieprawidłowe działanie zaawansowanych ustawień topologii na niezależnych warstwach | to nie jest błąd |  |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Germána Carrilla (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Nie można usunąć starych relacji w formularzu (po wyeksportowaniu warstwy do nowego pliku i zastosowaniu starego stylu) | [\#44683](https://github.com/qgis/QGIS/issues/44683) | Nie można odtworzyć |  |
| \[Panel algorytmów przetwarzania\] Pole wyszukiwania (wynik) nie jest aktualizowane po zmianie listy dostawców | [\#26435](https://github.com/qgis/QGIS/issues/26435) | [PR \#62162](https://github.com/qgis/QGIS/pull/62162) | Nie |
| Niejednoznaczne błędy JSON | [\#42832](https://github.com/qgis/QGIS/issues/42832) | [PR \#62247](https://github.com/qgis/QGIS/pull/62247) | [PR \#62262](https://github.com/qgis/QGIS/pull/62262) |
| Zablokuj użycie warstwy punktowej jako danych wejściowych algorytmu „Zorientowany minimalny prostokąt ograniczający” | [\#62126](https://github.com/qgis/QGIS/issues/62126) | [PR \#62300](https://github.com/qgis/QGIS/pull/62300) | [PR \#62330](https://github.com/qgis/QGIS/pull/62330) |
| Podczas zapisywania SLD w DB zadbaj, aby błędy były zgłaszane kodowi wywołującemu (np. algorytmowi „Pakietuj warstwy”) | nie zgłoszono | [PR \#62332](https://github.com/qgis/QGIS/pull/62332) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Mathieu Pellerina (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS nie może zaimportować grafik sprite ze stylów kafelków wektorowych OpenStreetMap | nie zgłoszono | [PR \#62175](https://github.com/qgis/QGIS/pull/62175) |  |
| Pasek menu nie uwzględnia ustawionego rozmiaru czcionki w kompilacji z qt6 | [\#62007](https://github.com/qgis/QGIS/issues/62007) | [PR \#62086](https://github.com/qgis/QGIS/pull/62086) |  |
| Interfejs wyboru profilu w QGIS z Qt6 jest słabo widoczny | [\#61557](https://github.com/qgis/QGIS/issues/61557) | [PR \#62083](https://github.com/qgis/QGIS/pull/62083) |  |
| Narzędzie „Przytnij do zasięgu” wypisuje błąd w konsoli | [\#61365](https://github.com/qgis/QGIS/issues/61365) | [PR \#62075](https://github.com/qgis/QGIS/pull/62075) | [PR \#62094](https://github.com/qgis/QGIS/pull/62094) |
| QGIS zawiesza się/nie odpowiada, wysokie użycie CPU przy ustawianiu jednostek odstępu w poziomie i pionie w "wypełnieniu wzorem punktowym" na "metry w skali mapy" | [\#53550](https://github.com/qgis/QGIS/issues/53550) | [PR \#62074](https://github.com/qgis/QGIS/pull/62074) | [PR \#62106](https://github.com/qgis/QGIS/pull/62106) |
| Tłumaczenie projektu działa tylko dla plików .qgs, a nie .qgz | [\#61485](https://github.com/qgis/QGIS/issues/61485) | [PR \#62070](https://github.com/qgis/QGIS/pull/62070) | [PR \#62101](https://github.com/qgis/QGIS/pull/62101) |
| Brak możliwości wyjścia z trybu przesuwania przy korzystaniu zarówno ze środkowego przycisku myszy, jak i ze spacji do przesuwania w modelu lub układzie | [\#61528](https://github.com/qgis/QGIS/issues/61528) | [PR \#62069](https://github.com/qgis/QGIS/pull/62069) | [PR \#62093](https://github.com/qgis/QGIS/pull/62093) |
| Mimo odznaczenia opcji „Uwzględnij wymiar Z” wymiar Z jest nadal uwzględniany, gdy typ geometrii jest ustawiony na „Automatyczny” | [\#61554](https://github.com/qgis/QGIS/issues/61554) | [PR \#62068](https://github.com/qgis/QGIS/pull/62068) | [PR \#62092](https://github.com/qgis/QGIS/pull/62092) |
| Styl czcionki etykiety wraca do ustawienia „Zwykły” w interfejsie w języku innym niż angielski (LTR, Qt5) | [\#61660](https://github.com/qgis/QGIS/issues/61660) | [PR \#62067](https://github.com/qgis/QGIS/pull/62067) | [PR \#62080](https://github.com/qgis/QGIS/pull/62080) |
| Niestandardowe skróty klawiszowe nie zastępują domyślnych po zaimportowaniu z XML | [\#61717](https://github.com/qgis/QGIS/issues/61717) | [PR \#62063](https://github.com/qgis/QGIS/pull/62063) |  |
| QGIS nie obsługuje poprawnie źródła zawierającego ścieżkę względną do katalogu głównego serwera, na którym znajduje się plik JSON stylu | nie zgłoszono | [PR \#62062](https://github.com/qgis/QGIS/pull/62062) | [PR \#62084](https://github.com/qgis/QGIS/pull/62084) |
| Nie można zapisać warstw jako gpkg.zip | [\#61773](https://github.com/qgis/QGIS/issues/61773) | [PR \#62049](https://github.com/qgis/QGIS/pull/62049) | [PR \#62185](https://github.com/qgis/QGIS/pull/62185) |
| Pola wyboru atrybutów wejściowych nie są wyświetlane jako zaznaczone | [\#61994](https://github.com/qgis/QGIS/issues/61994) | [PR \#62047](https://github.com/qgis/QGIS/pull/62047) | [PR \#62056](https://github.com/qgis/QGIS/pull/62056) |
| Lokalizator QGIS, zmiana zachowania między wersjami 3.22 a 3.4x | [\#62013](https://github.com/qgis/QGIS/issues/62013) | [PR \#62043](https://github.com/qgis/QGIS/pull/62043) | [PR \#62058](https://github.com/qgis/QGIS/pull/62058) |
| Różne problemy z odstępami i rozmiarem okna dialogowego nowego połączenia | nie zgłoszono | [PR \#62041](https://github.com/qgis/QGIS/pull/62041) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Kolory w wynikowych plikach PDF wyglądają na wyblakłe i nie są poprawnie renderowane | [\#61674](https://github.com/qgis/QGIS/issues/61674) | [PR \#62091](https://github.com/qgis/QGIS/pull/62091) | [PR \#62107](https://github.com/qgis/QGIS/pull/62107) |
| \[Oracle\] Napraw test PyQgsProviderRegistry | Test qt6 kończy się niepowodzeniem | [PR \#62109](https://github.com/qgis/QGIS/pull/62109) | Nie |
| Projektowanie modelu - konwerter do Pythona nie generuje unikalnych kluczy | [\#54150](https://github.com/qgis/QGIS/issues/54150) | [PR \#62261](https://github.com/qgis/QGIS/pull/62261) | [PR \#62329](https://github.com/qgis/QGIS/pull/62329) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Napraw obsługę klawiszy w trybie spaceru | Nie zgłoszono | [PR \#62331](https://github.com/qgis/QGIS/pull/62331) | N/A |
| Zwiększ limit przydziału pamięci QImageReader dla kompilacji qt6 | Nie zgłoszono | [PR \#62320](https://github.com/qgis/QGIS/pull/62320) | N/A |
| Nie próbuj przekazywać atrybutów bez ustawionej wartości do backendów ArcGIS REST | [\#61673](https://github.com/qgis/QGIS/issues/61673) | [PR \#62061](https://github.com/qgis/QGIS/pull/62061) | [PR \#62249](https://github.com/qgis/QGIS/pull/62249) |
| Napraw poważną regresję w obsłudze wartości logicznych w wyrażeniach | [\#61072](https://github.com/qgis/QGIS/issues/61072) | [PR \#62217](https://github.com/qgis/QGIS/pull/62217) | [PR \#62248](https://github.com/qgis/QGIS/pull/62248) |
| Nie renderuj efektów wymagających rasteryzacji przy wymuszaniu renderowania wektorowego | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#62218](https://github.com/qgis/QGIS/pull/62218) | N/A |
| Napraw zliczanie obiektów dla wartości null w module renderującym symbole sklasyfikowane | [\#52690](https://github.com/qgis/QGIS/issues/52690) | [PR \#62174](https://github.com/qgis/QGIS/pull/62174) | [PR \#62203](https://github.com/qgis/QGIS/pull/62203) |
| Spróbuj wyodrębnić tylko poligony z wyników algorytmu Voronoi | [\#62158](https://github.com/qgis/QGIS/issues/62158) | [PR \#62173](https://github.com/qgis/QGIS/pull/62173) | [PR \#62194](https://github.com/qgis/QGIS/pull/62194) |
| \[przetwarzanie\] Naprawiono opcję wyświetlania liczby obiektów i kolejność warstw wynikowych | [\#61146](https://github.com/qgis/QGIS/issues/61146) | [PR \#62143](https://github.com/qgis/QGIS/pull/62143) | [PR \#62172](https://github.com/qgis/QGIS/pull/62172) |
| Zrezygnowano z finalizowania statystyk ciągów znaków po każdym dodaniu wartości | [\#62122](https://github.com/qgis/QGIS/issues/62122) | [PR \#62170](https://github.com/qgis/QGIS/pull/62170) | [PR \#62192](https://github.com/qgis/QGIS/pull/62192) |
| Naprawiono kompilację z SIP \>= 6.11 | [\#61951](https://github.com/qgis/QGIS/issues/61951) | [PR \#62113](https://github.com/qgis/QGIS/pull/62113) | [PR \#62142](https://github.com/qgis/QGIS/pull/62142) |
| Używaj chronionych, a nie prywatnych metod wirtualnych w klasach narzędzi mapy | Nie zgłoszono | [PR \#62097](https://github.com/qgis/QGIS/pull/62097) | [PR \#62112](https://github.com/qgis/QGIS/pull/62112) |
| Zapobiegaj błędnemu wyświetlaniu i nakładaniu się paneli przy pierwszym przełączeniu z okna dialogowego na panel | Nie zgłoszono | [PR \#62102](https://github.com/qgis/QGIS/pull/62102) | N/A |
| Napraw skokowe przewijanie obszaru przy użyciu rolki myszy w kompilacjach z qt6 | Nie zgłoszono | [PR \#62099](https://github.com/qgis/QGIS/pull/62099) | N/A |
| Napraw komparatory | [\#62045](https://github.com/qgis/QGIS/issues/62045) | [PR \#62081](https://github.com/qgis/QGIS/pull/62081) | [PR \#62118](https://github.com/qgis/QGIS/pull/62118) |
| \[przetwarzanie\] Naprawiono wykonywanie zagnieżdżonych modeli | [\#60883](https://github.com/qgis/QGIS/issues/60883) | [PR \#62079](https://github.com/qgis/QGIS/pull/62079) | [PR \#62100](https://github.com/qgis/QGIS/pull/62100) |
| Naprawiono obliczanie kosztu dla strategii opartej na prędkości przy wartościach null/ujemnych | [\#61667](https://github.com/qgis/QGIS/issues/61667) | [PR \#62044](https://github.com/qgis/QGIS/pull/62044) | [PR \#62059](https://github.com/qgis/QGIS/pull/62059) |
| Naprawiono brak dostępu dla symbolu siatki do zmiennych dostępnych dla adnotacji siatki | Nie zgłoszono | [PR \#61943](https://github.com/qgis/QGIS/pull/61943) | [PR \#61957](https://github.com/qgis/QGIS/pull/61957) |
| Dodano nowy typ wyliczeniowy określający zasady renderowania rastrowego | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#61942](https://github.com/qgis/QGIS/pull/61942) | N/A |
| Naprawiono ignorowanie trybów mieszania przy włączonym maskowaniu etykiet | [\#43141](https://github.com/qgis/QGIS/issues/43141) | [PR \#61901](https://github.com/qgis/QGIS/pull/61901) | N/A |
| Test tekstu rozdzielanego separatorami można teraz uruchomić w qt6 | Nie zgłoszono | [PR \#61900](https://github.com/qgis/QGIS/pull/61900) | N/A |
| Naprawiono problem z niewykonywaniem testów etykietowania warstwy siatki | Nie zgłoszono | [PR \#61899](https://github.com/qgis/QGIS/pull/61899) | [PR \#61909](https://github.com/qgis/QGIS/pull/61909) |
| \[ogr\] Obsługa automatycznego dodawania przedrostka vsizip dla archiwów vsicurl | [\#61561](https://github.com/qgis/QGIS/issues/61561) | [PR \#61854](https://github.com/qgis/QGIS/pull/61854) | [PR \#61896](https://github.com/qgis/QGIS/pull/61896) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
