---
HasBanner: false
draft: false
releaseDate: '2018-10-26'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.4
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.4{#changelog34 }
![obraz0](images/entries/splash34vs.webp)

Data wydania: 2018-10-26

Pierwsze wydanie z długoterminowym wsparciem (LTR) QGIS 3. Właśnie ukazał się QGIS 3.4. Po pięciu wydaniach poprawkowych stabilizujących tę wersję (3.4.5) zastąpi ona poprzednie wydanie LTR w repozytoriach pakietów w lutym 2019 roku (zobacz [harmonogram wydań]({{< ref "resources/roadmap#release-schedule" >}})). To ogromny krok naprzód dla projektu - nasze pierwsze wydanie z długoterminowym wsparciem oparte na platformie 3.x. Użytkownicy przechodzący z wersji 2.18 LTR znajdą w nowej wersji LTR mnóstwo nowych funkcji i istotnych zmian. Pamiętaj, że wtyczki do wersji 3.x są niezgodne z wtyczkami do wersji 2.x, więc dokładnie przyjrzyj się używanym wtyczkom - a jeśli możesz, pomóż przenieść stare wtyczki na nową platformę. Jeśli jeszcze nie znasz dzienników zmian [wersji 3.0](../visualchangelog30) i [wersji 3.2](../visualchangelog32), zajrzyj do nich, aby poznać pełny zakres zmian w wydaniu 3.4.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek w ramach wolontariatu (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Wam do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na [qgis.org](https://qgis.org) i pomóż nam!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt duże i małe kwoty, znajdziesz na naszej [liście darczyńców]({{< ref "/funding/donate/donors.md" >}}). Jeśli chcesz zostać oficjalnym członkiem wspierającym, odwiedź [naszą stronę członków wspierających]({{< ref "/funding/membership.md" >}}), aby poznać szczegóły. Wspierając QGIS, pomagasz nam finansować odbywające się co sześć miesięcy spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę osób i organizacji, które obecnie nas wspierają, zamieszczamy poniżej - wszystkim serdecznie dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

![obraz1](images/projects/750d7d9b7e9dbd498202c4b1288a0cbceb1cd65b.png)

{{<table-of-contents >}}
## General
### Funkcja: Flatpak
QGIS jest teraz dostępny jako aplikacja Flatpak w serwisie [flathub](https://flathub.org/apps/search/qgis). Flatpak (dawniej xdg-app) to narzędzie do wdrażania oprogramowania, zarządzania pakietami i wirtualizacji aplikacji na komputerach z systemem Linux i środowiskiem graficznym. Pozwala użytkownikom instalować różne wersje QGIS w systemie Linux bez konieczności ponownej kompilacji lub korzystania z Dockera. Jest to kompletny pakiet zawierający wszystkie biblioteki, który korzysta z własnych lokalizacji profili użytkownika. Praca z Flatpakiem wymaga więc trochę miejsca na dysku i nowych przyzwyczajeń, ale jest świetny!

[![obraz28](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)

Tę funkcję sfinansował [Aleix Pol](https://github.com/aleixpol)

Tę funkcję opracował [Aleix Pol](https://github.com/aleixpol)
### Funkcja: Osadzanie plików SVG w projektach i symbolach
Umożliwia osadzanie obrazów SVG używanych w symbolizacji, etykietach itp. bezpośrednio w pliku projektu (lub w stylu QML albo szablonie wydruku QPT!) przez zakodowanie obrazu SVG jako standardowego ciągu znaków base64.

Ponadto osadzone pliki można wyodrębnić z projektów i symboli, a następnie zapisać ponownie jako pliki SVG na dysku.

Tę funkcję sfinansowano ze środków [SMEC/SJ](http://smec.com)

Tę funkcję opracował [Nyall Dawson](https://north-road.com)
### Funkcjonalność: Przyspieszenie z użyciem OpenCL
Ta funkcja została sfinansowana przez [QGIS.org](https://qgis.org)

Tę funkcjonalność opracował [Alessandro Pasotti](https://qgis.org)
## Wyrażenia
### Funkcjonalność: Nowe funkcje i zmienne wyrażeń
W QGIS 3.4 dodano wiele nowych funkcji wyrażeń. Wśród nich jest wiele przydatnych funkcji do pracy z tablicami i obiektami typu mapa (słownik) oraz do ich przekształcania.
- **json_to_map**: Konwertuje ciąg znaków zakodowany w formacie JSON na obiekt typu mapa (słownik)
- **map_to_json**: Konwertuje obiekt typu mapa (słownik) na ciąg znaków zakodowany w formacie JSON
- **hstore_to_map**: Konwertuje wartość hstore na obiekt typu mapa (słownik)
- **map_to_hstore**: Konwertuje obiekt typu mapa (słownik) na wartość hstore
- **array_foreach** : Przechodzi w pętli przez tablicę i oblicza wyrażenie dla każdego jej elementu, zwracając nową tablicę zawierającą wszystkie obliczone wartości
- **array_filter** : Filtruje tablicę zgodnie z wyrażeniem
- **raster_value**: Zwraca wartość pobraną z warstwy rastrowej w określonym punkcie
- **to_dms**: Przekształca wartość liczbową w ciąg znaków w formacie stopnie, minuty, sekundy
- **to_dm**: Przekształca wartość liczbową w ciąg znaków w formacie stopnie, minuty
- **line_substring**: Zwraca fragment geometrii linii (lub krzywej) znajdujący się między określonymi odległościami początkową i końcową (mierzonymi od początku linii). Wartości Z i M są interpolowane liniowo na podstawie istniejących wartości.
- **generate_series(start,stop,step)**: Tworzy tablicę zawierającą ciąg liczb.

Udostępniono również kilka nowych zmiennych do użycia w wyrażeniach QGIS:
- **\@canvas_cursor_point**: Zawiera wartość punktową reprezentującą bieżące położenie kursora myszy w głównym widoku mapy
- **\@map_layers**: Zawiera tablicę wszystkich warstw widocznych na mapie
- **\@map_layer_ids**: Zawiera tablicę identyfikatorów wszystkich warstw widocznych na mapie

[![obraz2](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)

Tę funkcję opracowali [Etienne Trimaille, Matteo Ghetta, Matthias Kuhn, Mathieu Pellerin, Nyall Dawson](https://qgis.org)
### Funkcja: Uzupełnianie kodu w kreatorze wyrażeń
Autouzupełnianie kodu w edytorze wyrażeń.
- Podczas pisania wyrażeń zmienne, nazwy funkcji i nazwy pól są automatycznie podpowiadane i wstawiane
- Parametry funkcji są wyświetlane podczas ich wprowadzania

[![obraz3](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)

Tę funkcję sfinansowała firma [OPENGIS.ch](https://www.opengis.ch/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch/)
## Narzędzia mapy
### Funkcja: Identyfikowanie lub zaznaczanie obiektów na podstawie istniejącego poligonu
Często przydaje się zaznaczanie/identyfikowanie obiektów pokrytych przez istniejący poligon. W tym celu użytkownicy mogą korzystać z narzędzi \"Zaznacz obiekty poligonem\" i \"Identyfikuj obiekty poligonem\", ale dotychczas konieczne było ręczne obrysowanie interesującego ich poligonu. Nowa funkcja pozwala użytkownikowi kliknąć mapę prawym przyciskiem myszy i wskazać w menu podręcznym istniejący w tym miejscu obiekt poligonowy — ten poligon zostanie użyty jako dane wejściowe do zaznaczania lub identyfikacji.

[![obraz4](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)

Tę funkcję sfinansowała Rada Hrabstwa Leicestershire

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Interfejs użytkownika
### Funkcja: Automatyczne zaznaczanie wyeksportowanych plików w menedżerze plików
Gdy element paska komunikatów zawiera link do utworzonego pliku (np. po wyeksportowaniu układu lub warstwy mapy), link otwiera teraz bezpośrednio katalog zawierający ten plik w przeglądarce plików systemu operacyjnego ORAZ od razu zaznacza utworzony plik. To niezwykle przydatny skrót, który przyspiesza operacje na plikach po eksporcie z QGIS!

[![obraz5](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Nowa opcja \"Otwórz katalog\" dla nieaktywnych projektów na stronie powitalnej
Ta nowa opcja w menu kontekstowym otwieranym prawym przyciskiem myszy dla nieaktywnych wpisów na stronie powitalnej pozwala użytkownikom otworzyć w menedżerze plików najbliższą istniejącą lokalizację na ścieżce do pierwotnego położenia projektu, co — mamy nadzieję — pomoże im odnaleźć brakujące lub przeniesione projekty bądź te, których nazwy zmieniono.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Usprawnienia obsługi tymczasowych warstw roboczych
Tymczasowe warstwy robocze w QGIS bywają bardzo przydatne, gdy potrzebna jest warstwa \"jednorazowego użytku\", na przykład podczas wieloetapowego wstępnego przetwarzania danych. Mogą jednak stanowić pułapkę dla nieświadomych użytkowników, którzy nie zdają sobie sprawy, że zawartość warstwy zostanie bezpowrotnie utracona po zamknięciu bieżącego projektu QGIS. Dlatego dodano nową ikonę wskaźnika, która pojawia się obok każdej tymczasowej warstwy roboczej w drzewie warstw i od razu wyraźnie wskazuje, które warstwy są tylko tymczasowe.

Znacznie łatwiej jest też przekształcić te warstwy tymczasowe w trwałe warstwy zapisane na dysku. Możesz kliknąć nową ikonę wskaźnika lub wybrać \"Zapisz na stałe\" z menu kontekstowego warstwy. QGIS poprosi wtedy o wskazanie lokalizacji zapisu warstwy tymczasowej, a następnie zastąpi ją w miejscu (zachowując ten sam ID warstwy, styl, ustawienia formularza itp.).

[![obraz6](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Usprawnienia menedżera zadań
Widżet menedżera zadań QGIS (widoczny na pasku stanu, gdy wykonywane jest zadanie w tle) pokazuje teraz szacowany pozostały czas oraz przewidywany czas zakończenia długotrwałych zadań wykonywanych w tle. Przewidywany czas zakończenia jest obliczany za pomocą prostej interpolacji liniowej na podstawie czasu, który upłynął od rozpoczęcia zadania, oraz bieżącego postępu. Dzięki temu użytkownicy wiedzą, czy przed zakończeniem długiego zadania przetwarzania zdążą tylko zrobić kawę rozpuszczalną w biurowej kuchni, czy też mogą wyjść na spacer wokół kwartału po porządną kawę od baristy\...

Ponadto QGIS 3.4 korzysta ze standardowych mechanizmów systemu operacyjnego do raportowania postępu na większej liczbie platform i w większej liczbie sytuacji. Niektóre długotrwałe zadania (które nie są wykonywane w tle), takie jak eksport atlasu, pokazują teraz postęp za pomocą mechanizmu systemu operacyjnego i wyświetlają przydatne powiadomienia o zakończeniu.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Hiperłącza do lokalnych zestawów danych wektorowych i rastrowych w panelu informacji
W przypadku lokalnych zestawów danych wektorowych i rastrowych zakładka Informacje w oknie właściwości warstwy zawiera teraz hiperłącza do ścieżek plików źródłowych. Kliknięcie hiperłącza otwiera systemowy menedżer plików i automatycznie zaznacza zestaw danych.

[![obraz7](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)

Tę funkcję sfinansowała firma [iMhere Asia](https://www.imhere-asia.com/)

Tę funkcję opracował [Mathieu Pellerin](https://www.imhere-asia.com/)
### Funkcja: Ulepszenia menedżera stylów
Okno dialogowe Menedżera stylów QGIS (które pozwala użytkownikom tworzyć własne biblioteki symboli i palet kolorów oraz nimi zarządzać) otwiera się teraz w trybie niemodalnym, dzięki czemu można z niego korzystać równolegle z głównym oknem QGIS (tak jak z okna dialogowego Menedżera układów i okien projektanta układów wydruku).

Ulepszyliśmy również podgląd symboli w panelu Stylizacja warstw, dodając przełącznik między widokiem dużych ikon a szczegółową listą symboli. Po najechaniu kursorem na symbole (i kolory!) wyświetla się teraz duży podgląd symbolu. Ponadto dostosowaliśmy listy symboli do ekranów o wysokiej gęstości pikseli (HiDPI).

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dopracowany interfejs i obsługa panelu przeglądarki
W tym wydaniu wykonano mnóstwo pracy nad ulepszeniem interfejsu i obsługi panelu przeglądarki, w tym wprowadzono poprawki dotyczące HiDPI, usprawniono obsługę skompresowanych zestawów danych wektorowych i rastrowych oraz odświeżono zestaw ikon.

Dodano również nowe funkcje, w tym możliwość tworzenia nowego katalogu bezpośrednio z menu kontekstowego przeglądarki. Przeglądarka wyświetla teraz także szerszy zakres ustawień połączeń z SQL Server, odpowiadający ustawieniom dostępnym już dla połączeń z innymi bazami danych.

[![obraz8](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)

Tę funkcję opracowali Mathieu Pellerin (iMHere Asia), Nyall Dawson (North Road)
### Funkcja: Widżet QML do wykresów i rysunków
W QGIS 3.4 dodano nowy typ widżetu formularza warstwy wektorowej, który pozwala wyświetlać w formularzu atrybutów atrakcyjne wizualnie i interaktywne elementy, takie jak wykresy czy rysunki techniczne. Widżet oferuje elastyczną konfigurację, w tym przykładowe szablony i obsługę wyrażeń.

[![obraz9](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)

Tę funkcję sfinansował [projekt QGIS](https://qgis.org/)

Tę funkcję opracowali [David Signer i Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Styl
### Funkcja: Stylizacja warstwy siatki
- Dodawanie zestawów danych do warstwy siatki z panelu właściwości
- Panel informacji i źródła w panelu właściwości
- Wybór aktywnego zestawu danych (panel właściwości lub stylizacji)
- Stylizacja warstwic/skalarów (panel właściwości lub stylizacji)
- Stylizacja szkieletu siatki (panel właściwości lub stylizacji)
- Stylizacja strzałek wektorowych (właściwości lub panel stylizacji)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)
### Funkcja: Klasyfikacja symetryczna w module renderowania stopniowanego
Finansowanie tej funkcji: <https://github.com/pierreloicq>

Opracowanie tej funkcji: <https://github.com/pierreloicq>
### Funkcja: Częściowy eksport i import QML
Podczas eksportowania i importowania stylów do i z plików `.qml` można teraz wybrać podzbiór sekcji. Pozwala to zapisywać i przywracać części konfiguracji warstwy z pominięciem pozostałych. Na przykład można wyeksportować tylko symbolizację warstwy, a podczas importowania tego pliku stylu QML do warstwy ustawienia formularzy i widżetów oraz inne właściwości pozostaną niezmienione. Można również kopiować i wklejać tylko pojedyncze sekcje stylu.

[![obraz10](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)

Tę funkcję sfinansowała [grupa qwat](http://qwat.org/)

Tę funkcję opracował [Denis Rouzaud (OPENGIS.ch GmbH)](https://www.opengis.ch)
## Wektoryzacja
### Funkcja: Ulepszenia śledzenia GPS
QGIS 3.4 rozszerza wbudowaną obsługę śledzenia GPS, dodając parametry \"interwał pozyskiwania\" i \"próg odległości\". Ustawienia te pozwalają utrzymać kursor w miejscu, gdy odbiornik pozostaje nieruchomy.

Tę funkcję sfinansował [Andrea Rossi](https://github.com/rossia)

Tę funkcję opracował [Andrea Rossi](https://github.com/rossia)
### Funkcja: Więcej kątów do wyboru w panelu zaawansowanej digitalizacji
Dodano ustawienia umożliwiające przyciąganie do kątów 5/10/15/18/22.5 stopni w trybie konstrukcyjnym.

[![obraz11](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)

Tę funkcję sfinansował [lbartoletti](https://github.com/lbartoletti)

Tę funkcję opracował [lbartoletti](https://github.com/lbartoletti)
### Funkcja: Narzędzie edycji wierzchołków może działać tylko na bieżącej warstwie
Nowe narzędzie edycji wierzchołków pozwala teraz pracować znacznie wydajniej. Może przesuwać wierzchołki wszystkich edytowalnych warstw jednocześnie, co świetnie pomaga zachować topologię między warstwami. Jednak w wielu przypadkach wielu z nas nie chce modyfikować wszystkich warstw naraz. Właśnie w tym celu dodaliśmy wariant narzędzia edycji wierzchołków na mapie.

[![obraz12](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)

Tę funkcję sfinansowała [Oslandia](https://oslandia.com)

Tę funkcję opracował [Paul Blottiere (Oslandia)](https://oslandia.com/en/home-en/)
### Funkcja: Dodanie narzędzi mapy do odwracania kierunku linii
Długo oczekiwana funkcja! Nie potrzeba już zewnętrznej wtyczki ani algorytmu, by odwrócić kierunek linii!

[![obraz13](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)

Tę funkcję sfinansowała firma [OSLANDIA](https://oslandia.com)

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Funkcja: Dokładność geometrii
Warstwy wektorowe mają opcję konfiguracji dokładności. Określa ona, z jaką dokładnością ma być zapisywane położenie węzłów. Każdy węzeł nowej lub edytowanej geometrii jest przyciągany do siatki o tej rozdzielczości. Podczas digitalizacji siatka jest wyświetlana, aby ułatwić użytkownikowi pracę.

[![obraz14](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)

Tę funkcję sfinansował [kanton Solura](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Automatyczne usuwanie powielonych węzłów
Podczas dodawania lub edytowania geometrii na warstwie wektorowej QGIS może automatycznie usuwać z geometrii powielone węzły. Opcję tę można skonfigurować w zakładce digitalizacji warstw wektorowych.

Tę funkcję sfinansował [kanton Solura](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Sprawdzanie poprawności geometrii
Po włączeniu tej opcji każda nowa lub edytowana geometria może być sprawdzana pod kątem poprawności. Pozwala to w przejrzysty sposób informować użytkownika o błędnych geometriach powstałych podczas bieżącej sesji edycji.

[![obraz15](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)

Tę funkcję sfinansował [kanton Solura](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Kontrola topologii podczas edycji
Kontrolę topologii można włączyć dla warstwy. Można nią objąć nowo dodane i edytowane geometrie. Kontrola zostanie przeprowadzona przy zapisywaniu warstwy lub po kliknięciu przycisku kontroli topologii w panelu walidacji geometrii.

Dostępne są następujące kontrole:
- Luki
- Nachodzi na (overlaps)
- Brakujące wierzchołki w sąsiadujących poligonach

Rozwiązanie to opiera się na funkcjonalności wtyczki do sprawdzania geometrii, którą opracowała firma [Sourcepole](https://sourcepole.ch).

[![obraz16](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)

Tę funkcję sfinansował [kanton Solura](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Zarządzanie danymi
### Funkcja: Tłumaczenie projektów QGIS
Podobnie jak QGIS i wtyczki, projekty są tłumaczone z wykorzystaniem procesu tłumaczenia Qt. Oznacza to, że tłumaczenie odbywa się na podstawie skompilowanego pliku źródłowego tłumaczenia Qt (pliku `.qm`). Gdy użytkownik otwiera projekt, QGIS sprawdza, czy w tym samym katalogu co plik `.qgs` znajduje się plik `.qm` o tej samej nazwie co plik `.qgs`, z przyrostkiem zawierającym kod języka użytkownika (języka skonfigurowanego w ustawieniach QGIS). Aby utworzyć tłumaczenie, można skorzystać z dostępnej w ustawieniach projektu opcji generowania pliku `.ts`, który można edytować w programach takich jak Qt Linguist lub Transifex.

Więcej informacji w [tym wpisie na blogu](https://new.opengis.ch/2018/09/11/qgis-speaks-a-lot-of-languages/)

Tę funkcję sfinansowały [szwajcarska grupa użytkowników QGIS i projekt QGEP](https://www.qgis.ch/en)

Tę funkcję opracował [David Signer (OPENGIS.ch)](https://www.opengis.ch/)
### Funkcja: Przełączanie trybu dokowania tabeli atrybutów na żądanie
Na pasku narzędzi tabeli atrybutów dodano przycisk umożliwiający przełączanie między trybem zadokowanym a trybem osobnego okna w dowolnej chwili. Wcześniej, aby przełączyć się między trybem zadokowanym a odłączonym, użytkownicy musieli zmienić opcję w oknie dialogowym ustawień i otworzyć nową tabelę. Było to jednak uciążliwe, jeśli decyzja o zadokowaniu lub odłączeniu tabeli zapadła *po* jej otwarciu\...!

[![obraz17](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Nowy filtr lokalizatora do przeszukiwania wszystkich warstw
Dodano nowy filtr lokalizatora, który umożliwia użytkownikom przeszukiwanie *wszystkich* warstw w projekcie na podstawie wyrażenia wyświetlania każdej warstwy.

Filtr można włączyć za pomocą przedrostka \'af\' lub ustawić go jako domyślny filtr wyszukiwania, wybierając Ustawienia QGIS -\> Lokalizator -\> Obiekty we wszystkich warstwach. Wyrażenia wyświetlania definiuje się we właściwościach warstwy wektorowej, w zakładce Wyświetlanie. Poszczególne warstwy można wykluczyć z wyszukiwania w oknie dialogowym Właściwości projektu, w zakładce Źródła danych.

[![obraz18](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)

Ta funkcja została sfinansowana przez [Opengis.ch](https://www.opengis.ch/)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch/)
### Funkcja: Wyróżnianie warstw nieusuwalnych (wymaganych) w drzewie warstw
Przy wszystkich warstwach oznaczonych w bieżącym projekcie jako \"wymagane\" wyświetlana jest nowa ikona wskazująca \"blokadę\". Dzięki niej użytkownicy od razu wiedzą, że danej warstwy nie można usunąć z projektu.

Warstwy wymagane konfiguruje się w oknie dialogowym Właściwości projektu, w zakładce Źródła danych.

[![obraz19](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)

Tę funkcję sfinansowała [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS](https://www.arpa.piemonte.it/)

Tę funkcję opracowali [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Funkcja: Dodawanie warstwy rastrowej do istniejącego pliku GeoPackage
Podczas zapisywania warstwy rastrowej w bazie danych GeoPackage można teraz dodać warstwę do istniejącego pliku.

[![obraz20](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)

Tę funkcję sfinansował [Borys Jurgiel](https://github.com/borysiasty)

Tę funkcję opracował [Borys Jurgiel](https://github.com/borysiasty)
## Formularze i widżety
### Funkcja: Formularze z zawężaniem wyboru (kaskadowe) w widżetach „Relacja wartości” w QGIS
Nowe funkcje i logika w widżetach „Relacja wartości” w QGIS, umożliwiające implementację złożonych, dynamicznych filtrów w formularzach atrybutów QGIS. Funkcjonalność tę można wykorzystać do tworzenia w QGIS formularzy z zawężaniem wyboru, w których wartości dostępne w jednym polu zależą od wartości innych pól:

[![obraz21](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)

Tę funkcję sfinansowała [społeczność QGIS w ramach zbiórki społecznościowej](https://north-road.com/drill-down-cascading-forms/)

Tę funkcję opracował Alessandro Pasotti (we współpracy z North Road)
## Wydruki map
### Funkcja: Elementy mapy 3D
Ta funkcja pozwala użytkownikom dodawać widok mapy 3D do układu wydruku.

[![obraz22](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)

Tę funkcję sfinansowała [społeczność QGIS w ramach zbiórki społecznościowej](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Tę funkcję opracowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)
## Processing
### Funkcja: Nowy tryb \"Edycja w miejscu\"
Dzięki licznym [hojnym darczyńcom](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/) w wersji 3.4 do modułu Przetwarzanie dodano sfinansowany społecznościowo tryb \"edycji w miejscu\". Gdy warstwa wektorowa jest aktywna i dostępna do edycji, tryb ten pozwala użytkownikom uruchamiać odpowiednie algorytmy bezpośrednio na obiektach tej warstwy, modyfikując ich atrybuty i geometrie w miejscu. Wszystkie zmiany trafiają do "bufora edycji" warstwy, dzięki czemu można je łatwo cofać i ponawiać przed zapisaniem ich w źródle danych.

Zaawansowanym użytkownikom, którzy często edytują dane, funkcja ta jest również dostępna za pośrednictwem "paska lokalizatora" w QGIS 3.0 (paska w lewym dolnym narożniku, w którym wpisuje się tekst, aby coś znaleźć). Wpisanie 'ef' ("edytuj obiekty"), a następnie nazwy odpowiedniej operacji pozwala edytować obiekty bezpośrednio za pomocą klawiatury. Np.
- Zaznacz kilka obiektów liniowych
- Naciśnij Ctrl + K (aktywuje pasek lokalizatora)
- Wpisz "ef reverse"
- Naciśnij Enter -- kierunek zaznaczonych obiektów liniowych zostanie natychmiast odwrócony!

[![obraz23](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)

Tę funkcję sfinansowano w ramach [kampanii crowdfundingowej](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/)

Tę funkcję opracowała firma [North Road](https://north-road.com)
### Funkcja: Przechowywanie modeli w projekcie
Niektóre modele przetwarzania są tak ściśle powiązane z logiką konkretnego projektu, że poza nim nie mają sensu (lub w ogóle nie działają) — np. modele, które wymagają obecności określonych warstw mapy, relacji itp. Dlatego od QGIS 3.4 modele przetwarzania można przechowywać w plikach projektów QGIS. Wszystkie modele zapisane w projekcie są dostępne od razu po jego otwarciu. Pozwala to również uniknąć zaśmiecania \"globalnego\" dostawcy modeli modelami, które poza danym projektem nie mają sensu, oraz ułatwia udostępnianie pojedynczego projektu wraz ze wszystkimi powiązanymi modelami.

Modele zapisuje się w projektach, klikając nowy przycisk \"Osadź w projekcie\" na pasku narzędzi okna dialogowego Projektanta modeli. Model można usunąć z projektu za pomocą menu dostępnego po kliknięciu go prawym przyciskiem myszy w panelu algorytmów.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Pobierz wartości rastra
Dodano nowy algorytm do próbkowania wartości warstwy rastrowej w lokalizacjach punktów.

[![obraz24](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)

Tę funkcję sfinansowała firma [Faunalia](https://www.faunalia.eu)

Tę funkcję opracował [Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Nowość: nowy algorytm \'Piksele rastra na poligony\'
Ten algorytm przekształca warstwę rastrową w warstwę wektorową, w której każdemu pikselowi rastra odpowiada obiekt poligonowy, a jedno pole zawiera wartość kanału rastra.

Tę funkcję sfinansowano ze środków [SMEC/SJ](http://smec.com)

Tę funkcję opracował [Nyall Dawson](https://north-road.com)
### Nowość: algorytm grupowania metodą k-średnich
QGIS 3.4 wprowadza natywny algorytm \"grupowania metodą k-średnich\". Algorytm ten, oparty na przeniesionej funkcji ST_ClusterKMeans z PostGIS, dodaje do zbioru obiektów wejściowych nowe pole z ID grupy, które identyfikuje grupę obiektu wyznaczoną metodą k-średnich. Jeśli na wejściu użyto geometrii innych niż punktowe, grupowanie opiera się na centroidach geometrii wejściowych.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: algorytm grupowania przestrzennego dbscan
Ten nowy natywny algorytm implementuje zoptymalizowaną metodę DBSCAN, opartą na skanowaniu gęstości, do grupowania obiektów punktowych 2D.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: ulepszone algorytmy
Różne ulepszenia istniejących algorytmów przetwarzania obejmują:
- Algorytm *Odwróć kierunek linii* obsługuje teraz geometrie wejściowe typu wielolinia
- *Wydłuż linie*: dodano obsługę dynamicznych (zdefiniowanych przez dane) odległości wydłużenia na początku i końcu linii
- *Przesuń linie*: dodano obsługę dynamicznej odległości przesunięcia
- Algorytmy *Złącz według wartości pola* i *Złącz według lokalizacji* umożliwiają teraz opcjonalny eksport niedopasowanych rekordów
- *Złącz według wartości pola* podaje również liczbę dopasowanych i niedopasowanych obiektów

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytmy Filtruj wierzchołki według M i Filtruj wierzchołki według Z
Dodano dwa nowe algorytmy do filtrowania wierzchołków linii i poligonów według ich wartości M lub Z. Można podać minimalną i maksymalną wartość M/Z, a wierzchołki, których wartości wykraczają poza te zakresy, zostaną usunięte z geometrii wyjściowej. Zarówno minimalna, jak i maksymalna wartość filtra mogą być również zdefiniowane przez dane, a więc różnić się dla poszczególnych obiektów.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytm \"Szyk przesuniętych obiektów\"
Ten nowy algorytm tworzy kopie obiektów w warstwie, generując wiele przesuniętych wersji obiektu. Każda kopia jest przesunięta o zadaną wartość wzdłuż osi x/y/z/m.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytm \"Szyk przesuniętych (równoległych) linii\"
Ten nowy algorytm tworzy kopie obiektów liniowych w warstwie, generując wiele równoległych wersji każdego obiektu. Każda kopia jest przesunięta o zadaną odległość.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Wybór jednostek dla odległości wyrażonych w jednostkach innych niż stopnie lub jednostki nieznane
Gdy algorytm ma parametr odległości w metrach/stopach/itp. (tj. odległości niegeograficznych), dodano pole kombi umożliwiające wybór rodzaju jednostki.

(QGIS nie udostępnia tej opcji dla odległości w stopniach (i **nigdy** nie powinien) \-- w takiej sytuacji użytkownicy muszą wybrać odpowiednie odwzorowanie lokalne i przetransformować do niego swoje dane.)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson](https://north-road.com)
### Nowość: Algorytmy \"Nałóż wartości z/m na obiekty\"
Te dwa nowe algorytmy pozwalają ustawić wartości z lub m wierzchołków geometrii na wartości pobrane z kanału rastra. Wartości można opcjonalnie przeskalować za pomocą współczynnika skali (który można zdefiniować na podstawie danych).

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytm \"Piksele rastra na punkty\"
W QGIS 3.4 dodano nowy algorytm \"Piksele na punkty\", który tworzy obiekt punktowy w środku każdego piksela. Piksele bez danych są pomijane.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytm wyodrębniania fragmentu linii
Ten nowy algorytm, o który często proszono, zwraca fragment linii (lub krzywej) pomiędzy określonymi odległościami początkową i końcową (mierzonymi od początku linii). Wartości Z i M są interpolowane liniowo na podstawie istniejących wartości.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytm \"Interpoluj punkt na linii\"
Ten nowy algorytm tworzy geometrię punktową interpolowaną w określonej odległości wzdłuż geometrii linii (lub granicy poligonu). Wejściowe geometrie krzywoliniowe są w pełni obsługiwane. Wartości Z lub M są interpolowane liniowo na podstawie istniejących wartości.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Otoczka wklęsła oparta na k sąsiadach
Tę funkcję sfinansowano dzięki <https://qgis.org>

Tę funkcję opracowali [Detlev Neumann, Rudi von Staden](https://qgis.org)
### Funkcja: Skrypty Pythona implementujące algorytmy uruchamiają teraz algorytm po przeciągnięciu i upuszczeniu lub dwukrotnym kliknięciu w przeglądarce
W odpowiednich przypadkach skrypty otwierają teraz okno dialogowe algorytmu przetwarzania po:
- Przeciągnięciu i upuszczeniu skryptu Pythona na okno główne
- Użyciu polecenia uruchomienia skryptu dostępnego po kliknięciu prawym przyciskiem myszy w panelu przeglądarki

[![obraz25](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)

Tę funkcję sfinansowała firma [iMhere Asia](https://www.imhere-asia.com/)

Tę funkcję opracował [Mathieu Pellerin](https://www.imhere-asia.com/)
### Funkcja: Nowy algorytm GDAL do zmiany kolejności kanałów
Do panelu algorytmów przetwarzania dodano nowy algorytm dostawcy GDAL „Zmień kolejność kanałów”. Algorytm pozwala tworzyć rastry zawierające podzbiór kanałów danego rastra wejściowego i umożliwia zmianę kolejności kanałów.

[![obraz26](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)

Tę funkcję sfinansowała firma [iMHere Asia](https://www.imhere-asia.com/)

Tę funkcję opracował [Mathieu Pellerin](https://www.imhere-asia.com/)
### Funkcja: „Wstępnie obliczone” wartości parametrów algorytmów w modelu
Dla wszystkich parametrów dostępna jest nowa opcja użycia „wstępnie obliczonego wyrażenia”. Wyrażenie to jest obliczane raz, przed uruchomieniem algorytmu potomnego, a jego wynik jest używany podczas wykonywania tego algorytmu.

Tę funkcję sfinansował projekt [QGIS](https://qgis.org)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowa funkcja: algorytm \"Kategoryzuj warstwę na podstawie pliku stylu XML\"
Ten nowy algorytm ustawia dla warstwy wektorowej sklasyfikowany sposób renderowania, wykorzystując pasujące symbole z bazy danych stylów.

Podane wyrażenie (lub nazwa pola) służy do tworzenia kategorii dla mechanizmu renderującego — QGIS tworzy kategorię dla każdej unikalnej wartości w warstwie. Każda kategoria jest indywidualnie dopasowywana do symboli znajdujących się we wskazanej bazie danych stylów QGIS w formacie XML. Po znalezieniu pasującej nazwy symbolu zostaje on przypisany do kategorii.

Domyślnie dopasowywanie nie uwzględnia wielkości liter, ale w razie potrzeby można włączyć jej rozróżnianie. Opcjonalnie podczas dopasowywania można ignorować znaki niealfanumeryczne zarówno w wartości kategorii, jak i w nazwie symbolu. Pozwala to na większą tolerancję przy dopasowywaniu kategorii do symboli.

W razie potrzeby można również utworzyć tabele wynikowe zawierające listy kategorii, których nie udało się dopasować do symboli, oraz symboli, których nie dopasowano do kategorii.

[![obraz27](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowa funkcja: nowy tryb algorytmu Przyciągaj geometrie
Nowy tryb \"Przyciągaj do węzłów kotwiczących (tylko pojedyncza warstwa)\" zapewnia, że odległość między dowolnymi dwoma wierzchołkami warstwy wektorowej jest nie mniejsza niż wartość progowa.

Ten algorytm przydaje się podczas operacji nakładania warstw wektorowych, takich jak przecięcie, suma czy różnica, aby zapobiec potencjalnym błędom topologicznym spowodowanym błędami numerycznymi, gdy współrzędne są bardzo bliskie sobie. Po uruchomieniu algorytmu niektóre wcześniej poprawne geometrie mogą stać się niepoprawne, dlatego warto następnie uruchomić algorytm Napraw geometrie.

Tę funkcję sfinansowano ze środków [InaSAFE DFAT](https://www.dfat.gov.au/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Źródła danych
### Nowa funkcja: wtyczka metody uwierzytelniania OAuth2
- Obsługuje przepływy udzielania dostępu: z kodem autoryzacyjnym, uproszczony oraz z danymi uwierzytelniającymi właściciela zasobu
- Umożliwia korzystanie ze wstępnie skonfigurowanych połączeń, odczytywanych z domyślnych lokalizacji
- Umożliwia przechowywanie tokenu dostępu w pamięci podręcznej także po ponownym uruchomieniu QGIS
- Zapis/wczytywanie konfiguracji

Tę funkcję sfinansowała firma [Monsanto Company](https://monsanto.com/)

Tę funkcję opracowali [Larry Shaffer, Alessandro Pasotti](https://qgis.org)
### Funkcja: Warstwa siatki: Obsługa nowych formatów warstw siatki
Warstwy siatki przedstawiają dane na siatce o zmiennej wielkości z dodatkowymi składowymi (np. czasem i wektorem). Dzięki wprowadzeniu MDAL użytkownicy mogą wczytywać następujące formaty bezpośrednio w QGIS i przeglądać wszystkie pozostałe składowe:
- GRIB
- XMDF
- Netcdf

[![obraz29](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)

Tę funkcję opracowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funkcja: Warstwa siatki: dodanie funkcji identyfikacji wartości na warstwach siatki
Dzięki temu API programiści mogą analizować elementy siatki i pobierać wartości w przestrzeni i czasie. Można na przykład utworzyć wykres szeregu czasowego na podstawie warstwy siatki.

[![obraz30](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funkcja: Warstwa siatki: możliwość wyboru różnych zestawów danych wektorowych i skalarnych
Warstwa siatki często zawiera kilka wielkości. Na przykład plik netcdf/grib może zawierać kilka wielkości meteorologicznych. Każda wielkość może też mieć wiele składowych. Na przykład dane o wietrze mogą zawierać prędkość (skalar) i wartości (siatka). Ta opcja pozwala nakładać na siebie dane skalarne i siatki różnych wielkości. Na poniższym obrazie widać temperaturę (siatka) i wiatr (skalar).

[![obraz31](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funkcja: Warstwa siatki: możliwość renderowania wektorów/strzałek na siatce zdefiniowanej przez użytkownika
Dane skalarne są zwykle generowane w środku/narożniku każdego elementu siatki. Podczas wyświetlania danych skalarnych strzałki mogą być rozmieszczone rzadko i często nie da się dostrzec ogólnej tendencji. Ta opcja pozwala wyświetlać strzałki na siatce zdefiniowanej przez użytkownika. Dodatkowe wartości skalarne będą interpolowane w locie i umieszczane na siatce zdefiniowanej przez użytkownika.

[![obraz32](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Funkcja: Obsługa typów JSON/JSONB
Obsługiwany jest odczyt typów JSON z PostgreSQL. Dane JSON mogą być wyświetlane w widżetach jako \"Klucz/Wartość\" (mapy), jako \"Lista\" (tablice) lub jako tekst.

[![obraz33](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)

Tę funkcję sfinansował [kanton Solura](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Obsługa uwierzytelniania za pomocą tokenów ESRI
Do systemu uwierzytelniania QGIS dodano obsługę uwierzytelniania ESRI opartego na tokenach tymczasowych. Umożliwia to łączenie się z serwerami obiektów i map ArcGIS za pomocą przydzielonego tokenu tymczasowego.

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: SQL Server — obsługa nieprawidłowych geometrii
W ostatnich wersjach QGIS wprowadzono bezpieczniejszy sposób odczytu warstw z SQL Server, który automatycznie sprawdza poprawność geometrii i w razie potrzeby je naprawia. To obejście jest niezbędne, aby uniknąć problemów wynikających ze sposobu obsługi geometrii w SQL Server: napotkanie dowolnego wiersza z nieprawidłową geometrią może spowodować przerwanie żądania bez ostrzeżenia i bez zwrócenia wszystkich obiektów z warstwy. Niestety to obejście znacznie obniża wydajność.

W QGIS 3.4 dodano nowe ustawienie umożliwiające użytkownikom ręczne wyłączenie obsługi nieprawidłowych geometrii z SQL Server w QGIS. Włączenie ustawienia \"Pomiń obsługę nieprawidłowych geometrii\" we właściwościach połączenia z SQL Server powoduje, że QGIS pomija wszystkie kosztowne obliczeniowo operacje sprawdzania poprawności geometrii, ale jednoznacznie przenosi odpowiedzialność za zapewnienie poprawnych geometrii wszystkich obiektów w bazie danych z powrotem na użytkownika lub administratora bazy danych. **Tego ustawienia używasz na własne ryzyko. Nieodpowiednie włączenie tej opcji może prowadzić do brakujących obiektów i utraty danych.**

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## QGIS Server
### Funkcja: Zarządzanie pamięcią podręczną serwera za pomocą wtyczek
Domyślnie QGIS Server przechowuje w pamięci podręcznej jedynie dokument GetCapabilities WMS. Wraz z implementacją WMTS konieczne stało się zapewnienie sposobu przechowywania kafelków w pamięci podręcznej. Menedżer pamięci podręcznej nie został jednak opracowany wyłącznie do przechowywania kafelków.

Wtyczka menedżera pamięci podręcznej może służyć do przechowywania w pamięci podręcznej:
- dokumentów GetCapabilities WMS, WFS, WCS, WMTS
- dokumentów DescribeFeatureType WFS
- dokumentów DescribeCoverage WCS
- obrazów GetTile WMTS
- obrazów GetLegendGraphic WMS

Oto klasa menedżera pamięci podręcznej w języku Python, która nie sprawdza, czy projekt QGIS uległ zmianie:

    class PyServerCache(QgsServerCacheFilter):
    
        """ Used to have cache control """
    
        def __init__(self, server_iface):
            super(QgsServerCacheFilter, self).__init__(server_iface)
    
            self._cache_dir = os.path.join(tempfile.gettempdir(), "qgs_server_cache")
            if not os.path.exists(self._cache_dir):
                os.mkdir(self._cache_dir)
    
            self._tile_cache_dir = os.path.join(self._cache_dir, 'tiles')
            if not os.path.exists(self._tile_cache_dir):
                os.mkdir(self._tile_cache_dir)
    
        def getCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                return QByteArray()
    
            doc = QDomDocument(m.hexdigest() + ".xml")
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "r") as f:
                statusOK, errorStr, errorLine, errorColumn = doc.setContent(f.read(), True)
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            return doc.toByteArray()
    
        def setCachedDocument(self, doc, project, request, key):
            if not doc:
                print("Could not cache None document")
                return False
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "w") as f:
                f.write(doc.toString())
            return os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                os.remove(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
            return not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocuments(self, project):
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            for f in filelist:
                os.remove(os.path.join(self._cache_dir, f))
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            return len(filelist) == 0
    
        def getCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                return QByteArray()
    
            img = QImage(m.hexdigest() + ".png")
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "rb") as f:
                statusOK = img.loadFromData(f.read())
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            ba = QByteArray()
            buff = QBuffer(ba)
            buff.open(QIODevice.WriteOnly)
            img.save(buff, 'PNG')
            return ba
    
        def setCachedImage(self, img, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "wb") as f:
                f.write(img)
            return os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                os.remove(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
            return not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImages(self, project):
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            for f in filelist:
                os.remove(os.path.join(self._tile_cache_dir, f))
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            return len(filelist) == 0
    
A oto sposób dodania jej do menedżera pamięci podręcznej QGIS Server.

`servercache = PyServerCache(server_iface) server_iface.registerServerCache(servercache, 100)`

Tę funkcję sfinansował [Ifremer](https://wwz.ifremer.fr/)

Tę funkcję opracowała firma [3Liz](https://3liz.com)
### Funkcja: Obsługa WMTS 1.0.0
QGIS Server 3.4 obsługuje standard OGC WMTS 1.0.0.

We właściwościach projektu QGIS użytkownik może określić:
- która część projektu (cały projekt, grupy warstw lub warstwy) ma być publikowana za pośrednictwem standardu WMTS
- minimalną skalę kafelków

QGIS Server wykorzystuje dla WMTS układ współrzędnych zdefiniowany w WMS.

Aby zarządzać pamięcią podręczną kafelków, trzeba zainstalować wtyczkę QGIS Server z klasą QgsServerCacheFilter i zapewnić jej wczytanie przez QGIS Server.

[![obraz34](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)

Tę funkcję sfinansował [Ifremer](https://wwz.ifremer.fr/)

Tę funkcję opracowała firma [3Liz](https://3liz.com)
### Funkcja: Możliwość określenia minimalnej skali dla WMTS
Funkcja została sfinansowana przez <https://github.com/rldhont>

Funkcja została opracowana przez <https://github.com/rldhont>
### Funkcja: Obsługa zapisu dzienników QGIS Server do stderr
Można teraz skonfigurować QGIS Server tak, aby zapisywał swoje dzienniki do strumienia stderr. W tym celu należy ustawić zmienną środowiskową QGIS_SERVER_LOG_FILE na specjalną wartość \"stderr\".

Tę funkcję sfinansowała firma [OSLANDIA](https://oslandia.com)

Funkcję opracował [Eric Lemoine](https://github.com/elemoine)
## Wtyczki
### Funkcja: Obsługa zaszyfrowanych archiwów ZIP w Menedżerze wtyczek
Menedżer wtyczek umożliwia teraz instalowanie wtyczek z lokalnych plików ZIP, nawet jeśli są zaszyfrowane.

[![obraz35](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)

Tę funkcję sfinansował [Borys Jurgiel](https://github.com/borysiasty)

Tę funkcję opracował [Borys Jurgiel](https://github.com/borysiasty)
### Funkcja: Edycja offline z użyciem GeoPackage
Funkcja edycji offline pozwala wybrać, czy podczas eksportu ma zostać utworzony plik SpatiaLite, czy GeoPackage do użytku offline.

Tę funkcję sfinansowała firma [Oester Messtechnik](https://messtechnik.ch/)

Tę funkcję opracował [David Signer (OPENGIS.ch)](https://www.opengis.ch)
## Programowalność
### Funkcja: QgsSpatialIndexKDBush
Bardzo szybki statyczny indeks przestrzenny dla punktów 2D, oparty na płaskim drzewie KD, wykorzystujący <https://github.com/mourner/kdbush.hpp>

W porównaniu z QgsSpatialIndex ten indeks: - obsługuje tylko obiekty o geometrii pojedynczego punktu (bez geometrii wielopunktowych) - jest statyczny (po utworzeniu indeksu nie można dodawać do niego obiektów ani ich z niego usuwać) - jest znacznie szybszy! - obsługuje rzeczywiste wyszukiwanie \"oparte na odległości\", tj. zwraca wszystkie punkty w zadanym promieniu od punktu wyszukiwania

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Metoda QgsRasterDataProvider::sample do wydajnego próbkowania rastrów w danym punkcie
Jest to alternatywa dla metody `QgsRasterDataProvider::identify`, która jest mniej wydajna, ale oferuje większe możliwości

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Nowe wywołanie API geometrii zwracające podciąg krzywej
Dodano nowe API PyQGIS ułatwiające pobieranie podciągu z geometrii typu LineString/Curve:

`QgsCurve::curveSubstring - Returns a new curve representing a substring of a curve, from a start distance and end distance.`

Jeśli występują wartości z lub m, wynikowe wartości z i m zostaną interpolowane na podstawie wartości z lub m istniejących wierzchołków. Metoda obsługuje również geometrie krzywoliniowe bez strat ani segmentacji.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Zmiany w API modułu sip
Ze względu na zmiany w bibliotece PyQt/sip wprowadzone przez jej twórców, w QGIS 3.4 zmienił się zalecany sposób importowania tego modułu. Aby zapewnić maksymalną przenośność, zamiast bezpośredniego wywołania: `import sip` wtyczki powinny używać: `from qgis.PyQt import sip` Ten nowszy sposób importowania zapewni poprawne działanie kodu na wszystkich platformach i w przyszłych wersjach QGIS.
### Nowość: Dostawcy danych wektorowych w Pythonie
Opracowanie API, przykładowego dostawcy i testów umożliwiających tworzenie dostawcy danych wektorowych w czystym Pythonie.

[![obraz36](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)

Finansowanie tej funkcji: Good will

Tę funkcję opracował Alessandro Pasotti
## Funkcje 3D
### Funkcja: Usprawniona nawigacja
Środek widoku kamery będzie aktualizowany podczas jej przemieszczania. Wcześniej środek widoku zawsze znajdował się na wysokości zerowej, co oznaczało, że przy terenie znacznie oddalonym od tej wysokości pochylanie i obracanie kamery sprawiało dziwne wrażenie z powodu dużej odległości od punktu środkowego.

Możliwość przesuwania kamery w górę/w dół za pomocą klawiszy Page Up/Page Down

Przesuwaj kamerę, zachowując jej położenie, za pomocą Ctrl + klawiszy strzałek / myszy

[![obraz37](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)

Tę funkcję sfinansowała [społeczność QGIS w ramach zbiórki społecznościowej](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Animacja
Możesz utworzyć animację na podstawie zestawu klatek kluczowych - położeń kamery w określonych momentach. QGIS 3D interpoluje następnie położenia/obroty kamery pomiędzy klatkami kluczowymi.

Aby utworzyć klatki kluczowe, najpierw ustaw scenę dla swojej mapy, obracając kamerę, zmieniając przybliżenie lub przesuwając kamerę. Następnie przypisz klatce czas. Dostępnych jest kilka metod interpolacji między klatkami kluczowymi.

[![obraz38](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)

Tę funkcję sfinansowała [społeczność QGIS w ramach zbiórki społecznościowej](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Tę funkcję opracował [Martian Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Proste renderowanie linii 3D
Ten tryb renderowania linii 3D będzie wykorzystywał renderowanie linii w OpenGL zamiast buforowania linii do poligonów i renderowania ich jako siatek.

Zaletą jest to, że linie 3D nie tracą współrzędnej Z, którą obecnie tracą przy \"zwykłym\" renderowaniu 3D po buforowaniu.

Wadą jest to, że linie nie mogą być szerokie (Qt3D obsługuje szerokie linie dopiero od wersji 5.10, ale nawet wtedy ich połączenia i zakończenia nie będą ładnie renderowane), a z materiału wykorzystywany jest tylko kolor otoczenia.

[![obraz39](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Narzędzie identyfikacji na mapie dla widoków 3D
Do mapy 3D dodano nowe narzędzie Identyfikuj. Za jego pomocą możesz przeglądać informacje o obiektach ze sceny 3D.

[![obraz40](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)

Tę funkcję sfinansował [Wydział Inżynierii Środowiska, Terenu i Infrastruktury (DIATI)](https://www.faunalia.eu/en/)

Tę funkcję opracowali [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Funkcja: Eksperymentalne API Pythona
Niektóre klasy QGIS 3D udostępniono programistom Pythona. Można teraz odczytywać lub zmieniać mechanizmy renderujące 3D warstw mapy oraz odczytywać i zapisywać właściwości zawartych w nich symboli 3D, takie jak kolory materiałów. Pamiętaj, że na razie API jest uznawane za eksperymentalne, więc może się zmienić w przyszłych wydaniach 3.x.

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
