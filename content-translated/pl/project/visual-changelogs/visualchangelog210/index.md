---
HasBanner: false
draft: false
releaseDate: '2015-06-26'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 2.10
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 2.10{#changelog210 }
Data wydania: 2015-06-26

Oto dziennik zmian kolejnego wydania QGIS — wersji 2.10.0 \' Pisa\' — nazwanego na cześć miasta, które gościło nasze spotkanie programistów w marcu 2010 roku.

**Najnowsze wydanie**

To kolejne wydanie w naszym czteromiesięcznym cyklu wydawniczym. Zapewnia wczesny dostęp do nowych funkcji, nad którymi pracowaliśmy, i reprezentuje \'najnowsze osiągnięcia\' w rozwoju QGIS. Jeśli pracujesz w środowisku produkcyjnym i chcesz ostrożniej wprowadzać nowe funkcje dla swoich użytkowników, udostępniamy również wersję QGIS z długoterminowym wsparciem (LTR). Aktualna wersja LTR to 2.8.2, dostępna pod adresem [download.qgis.org](http://download.qgis.org). Wydania LTR będą przez rok otrzymywać poprawki błędów przenoszone z nowszych wersji, a ich zestaw funkcji pozostanie niezmienny (tj. nie będą dodawane żadne nowe funkcje, a jedynie poprawki błędów i drobne aktualizacje). Funkcje udostępnione w QGIS 2.10 \'Pisa\' znajdą się w kolejnym wydaniu LTR (planowanym na 2016 rok), więc korzystanie z tego wydania to doskonała okazja do przetestowania nowych funkcji, które trafią do następnej wersji LTR.

**Nowe funkcje w QGIS 2.10 \'Pisa\'**

QGIS 2.10.0 zawiera wiele świetnych nowych funkcji, drobnych zmian i ulepszeń, dzięki którym najpopularniejszy wolny desktopowy GIS jest jeszcze bogatszy w funkcje i bardziej użyteczny. Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz jakiekolwiek problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org).

**Podziękowania**

Dziękujemy programistom, osobom piszącym dokumentację, testerom i wszystkim osobom, które  w ramach wolontariatu poświęcają swój czas i wysiłek (lub znajdują chętnych do pomocy).

Jako społeczność QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc ulepszać QGIS, zajrzyj na [qgis.org](https://qgis.org) i włącz się w prace!

Dziękujemy również naszym oficjalnym sponsorom za nieocenione wsparcie finansowe, które przekazują na rzecz rozwoju projektu:
- **ZŁOTY sponsor:** [Asia Air Survey, Japonia,](http://www.asiaairsurvey.com/)
- SREBRNY sponsor: [Sourcepole AG, Szwajcaria](http://www.sourcepole.com/)
- SREBRNY sponsor: [Kraj związkowy Vorarlberg, Austria](http://www.vorarlberg.at/)
- SREBRNY sponsor: [Urząd Robót Publicznych, Irlandia, Irlandia](http://www.opw.ie/)
- SREBRNY sponsor: [Akademia Górniczo-Hutnicza, Kraków, Polska](http://www.agh.edu.pl/en)
- BRĄZOWY sponsor: [www.molitec.it, Włochy](http://www.molitec.it/)
- BRĄZOWY sponsor: [www.argusoft.de, Niemcy](http://www.argusoft.de)
- BRĄZOWY sponsor: [www.openrunner.com, Francja](http://www.openrunner.com)
- BRĄZOWY sponsor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Niemcy](http://www.gkg-kassel.de/)
- BRĄZOWY sponsor: [Customer Analytics, USA](http://www.customeranalytics.com/)
- BRĄZOWY sponsor: [Urbsol, Australia](http://www.urbsol.com.au/)
- BRĄZOWY sponsor: [MappingGIS, Hiszpania](http://www.mappinggis.com/)
- BRĄZOWY sponsor: [Lutra Consulting, Wielka Brytania](http://www.lutraconsulting.co.uk/)
- BRĄZOWY sponsor: [ADLARES GmbH, Niemcy](http://www.adlares.com/)
- BRĄZOWY sponsor: [Avioportolano Italia, Włochy](http://www.avioportolano.it/)
- BRĄZOWY sponsor: [GeoSynergy, Australia](http://www.geosynergy.com.au/)
- BRĄZOWY sponsor: [Gaia3D, Korea Południowa](http://www.gaia3d.com/)
- BRĄZOWY sponsor: [Royal Borough of Windsor and Maidenhead, Wielka Brytania](http://www.rbwm.gov.uk/)
- BRĄZOWY sponsor: [Chartwell Consultants Ltd, Kanada](http://www.chartwell-consultants.com/)
- BRĄZOWY sponsor: [Trage Wegen vzw, Belgia](http://www.tragewegen.be/)
- BRĄZOWY sponsor: [GIS-Support, Polska](http://www.gis-support.com/)
- BRĄZOWY sponsor: [GIS3W, Włochy](http://www.gis3w.it/)
- BRĄZOWY sponsor: [GFI - Gesellschaft fr Informations technologie mbH, Niemcy](http://www.gfi-gis.de/)
- BRĄZOWY sponsor: [Wydział Geologii, Geofizyki i Ochrony Środowiska Akademii Górniczo-Hutniczej, Polska](http://www.wggios.agh.edu.pl/en)

Aktualną listę darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, szczegóły znajdziesz na [naszej stronie poświęconej sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co sześć miesięcy, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów.

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## General
### Funkcja: Możliwość edycji parametrów złączenia
Można teraz edytować parametry złączenia (takie jak przedrostek złączenia lub kolumny do złączenia) po jego utworzeniu. Przed tą zmianą trzeba było usunąć całe złączenie i utworzyć je ponownie.

![obraz14](images/entries/bb09241b7b997dfa07942ee5172ad466ebb777f7.webp)
### Funkcja: Możliwość filtrowania warstw ze złączeniami
Przed wersją 2.10 nie można było filtrować warstwy, jeśli miała co najmniej jedno złączenie. Teraz można ją filtrować również w takim przypadku, ale tylko przy użyciu kolumn z oryginalnej tabeli głównej.

![obraz15](images/entries/a2a93d4e621c1a2cfd976f3b0ec9673739aafda3.webp)
### Funkcja: Ogólne ulepszenia
Oprócz licznych zmian wymienionych poniżej wprowadzono następujące ulepszenia:
- Obsługa warstw chmur punktów w PostGIS
- Ulepszone paski ikon i ikony w dokowalnych widżetach, aby zajmowały mniej miejsca na ekranie i lepiej wyglądały w OSX
- Ulepszenia wtyczki / dostawcy danych GRASS
- Obsługa pism niełacińskich w etykietach zakrzywionych
- Znacząco poprawione i bardziej niezawodne narzędzia kalkulatora rastrów i georeferencji
- Ulepszony interfejs i usprawniona praca w oknie właściwości etykiet definiowanych przez dane

![obraz16](images/entries/db0cb94196fd524d93236131418f6e5f3bbf6f25.webp)
### Funkcja: Lepsza obsługa potencjalnego nadpisania pliku projektu
QGIS 2.10 ostrzeże teraz przy próbie zapisania projektu, jeśli data ostatniej modyfikacji wczytanego projektu uległa zmianie. Jest to przydatne, gdy ten sam plik projektu jest otwarty przez więcej niż jednego użytkownika lub w więcej niż jednej sesji i podejmowane są w nich próby zapisania zmian w pliku projektu.

**Tę funkcję opracował:** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

![obraz17](images/entries/c30c07afc9123db564b766339daefe53af3cd348.webp)
### Funkcja: Nowy silnik geometrii
QGIS 2.10 ma nowy silnik geometrii. Ogólnie w interfejsie użytkownika nie zobaczysz jeszcze wielu różnic, ale stanowi to podstawę znacznie bogatszego zestawu możliwości geoprzestrzennych, które będziemy mogli obsługiwać w przyszłości. Nowa implementacja obsługuje krzywoliniowe typy geometrii (dzięki czemu na przykład można przedstawić rondo jako okrąg zamiast poligonu złożonego z odcinków, który ma przypominać okrąg) i zapewnia obsługę wartości z/m w geometriach na poziomie zaplecza. Aby korzystać z krzywych w QGIS, musisz użyć PostGIS lub podobnego magazynu danych, który potrafi zapisywać geometrie krzywoliniowe. Jeśli chcesz poeksperymentować, możesz wypróbować takie proste ćwiczenie w swojej bazie danych PostGIS:

    -- Table: curves DROP TABLE curves;
    CREATE TABLE curves (
       id bigserial NOT NULL,
       geometry geometry(CURVEPOLYGON, 4326),
       name text,
       CONSTRAINT p_key PRIMARY KEY (id)
       );
    
    INSERT INTO curves VALUES ( 1, st_geomfromtext(
       'CURVEPOLYGON(CIRCULARSTRING(1 1,1 2, 2 2, 2 1, 1 1))', 4326), 'test');
    
Następnie dodaj warstwę `curves` do swojego projektu.

**Tę funkcję opracował:** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Tę funkcję sfinansował:** [Kanton Solothurn, Szwajcaria](http://www.sogis.ch/)

![obraz18](images/entries/4f070e4075b4703edb40d8cb91d5fb527d1d3a93.webp)
## Narzędzia analizy
### Funkcja: Nowy dokowalny widżet podsumowania statystycznego
Umożliwia wyświetlanie statystyk podsumowujących (np. średniej, odchylenia standardowego, \...) dla pola lub wyrażenia z warstwy wektorowej lub zaznaczenia. Służy do tego nowy dokowalny panel, który można aktywować z menu `View -> Panels -> Statistics`. Pamiętaj, że statystyki można generować tylko dla **warstw wektorowych**, które mają **kolumnę numeryczną**.

![obraz1](images/entries/7d52fdffac5546ea3f39ee4dac5dbe19f961703a.webp)
### Funkcja: Używaj funkcji logarytmicznych w kalkulatorze rastra
Kalkulator rastra (`Raster -> Raster Calculator` w menu QGIS) to narzędzie, które umożliwia wykonywanie operacji macierzowych na jednej lub większej liczbie warstw rastrowych. W QGIS 2.10 można teraz używać funkcji `LN` i `LOG10` w kalkulatorze rastra.

![obraz2](images/entries/13c65100ab57ed8f97fa23b08704ca726a7c33da.webp)
### Funkcja: Nowe możliwości statystyk strefowych
Statystyki strefowe umożliwiają wyodrębnianie zagregowanych wartości dla pikseli znajdujących się pod poligonem. Do naszego narzędzia statystyk strefowych dodano następujące nowe funkcje:
- możesz teraz wybrać statystyki do obliczenia
- dodano kolejne statystyki (mediana, odchylenie standardowe, min, max, zakres, mniejszość, większość i różnorodność)
- możliwość wyboru kanału rastra do obliczania statystyk

Pamiętaj, że Statystyki strefowe to \'wtyczka podstawowa\' (wtyczka dostarczana z instalatorem QGIS), ale domyślnie jest wyłączona. Musisz ją włączyć w menedżerze wtyczek, a wtedy w menu `Raster` pojawi się pozycja statystyk strefowych.

![obraz3](images/entries/d86b8eb8a72d26a0fcb0bf043c9189e14a4ae125.webp)
## Przeglądarka
### Funkcja: Nowy widżet właściwości w przeglądarce
Korzystając z paneli przeglądarki QGIS (`View -> Panels -> Browser`), możesz teraz włączyć widżet właściwości u dołu drzewa systemu plików. W tym panelu będą wyświetlane właściwości każdego źródła danych, które klikniesz. Pozwala to szybko i wygodnie sprawdzić podstawowe informacje o wybranym zestawie danych. Aby włączyć lub wyłączyć widok właściwości, użyj ikony `i` u góry panelu przeglądarki.

![obraz4](images/entries/2f3fed9a32d761418704da2a7da378ba172164da.webp)
### Funkcja: Nowa ikona przeglądarki
Przeglądarka QGIS to oddzielna, samodzielna aplikacja, która pozwala przeglądać i wyświetlać dostępne zestawy danych GIS (z systemu plików, połączeń z bazami danych, połączeń z usługami internetowymi itp.). W poprzednich wydaniach QGIS używaliśmy ikony bardzo podobnej do ikony samej aplikacji QGIS, co było źródłem nieporozumień dla wielu użytkowników. Aby zmniejszyć prawdopodobieństwo otwarcia niewłaściwej aplikacji, stworzyliśmy nową ikonę przeglądarki QGIS.

![obraz5](images/entries/e76e98dffc99404f3cad540c42baebb434a696fe.webp)
## Źródła danych
### Funkcja: Usprawnienia eksportu do DXF
W trzech ostatnich wersjach QGIS stale ulepszano eksport do DXF. W tej wersji ulepszono konwersję znaczników SVG lub prostych znaczników na bloki DXF oraz naprawiono kilka błędów i problemów, które prowadziły do powstawania niekompletnych (nieczytelnych) plików DXF. Na zrzucie ekranu po lewej stronie widać oryginalny widok w QGIS, a po prawej — wyeksportowany plik DXF wyrenderowany w Autodesk TrueView.

Zobacz też [ten artykuł na qgis.ch](http://www.qgis.ch/en/projects/dxf-export), który wyjaśnia, co jest obsługiwane, a co nie.

**Tę funkcję opracował:** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

**Tę funkcję sfinansowały:** gminy Morges, Uster i Vevey oraz SIGE

![obraz6](images/entries/b5ee8bd7a3412e429782a5e56954dabee05c36ff.webp)
### Nowość: Filtry wyrażeń po stronie dostawcy PostGIS
W QGIS 2.10 można teraz filtrować obiekty po stronie serwera bazy danych. Do bazy danych będą wysyłane tylko obsługiwane wyrażenia. Wyrażenia używające nieobsługiwanych operatorów lub funkcji będą automatycznie obliczane lokalnie.

Aby korzystać z tej funkcji, musisz ją włączyć w `Settings -> Options -> data sources`. Jeśli wyrażenie filtra jest zgodne z PostgreSQL, zostanie automatycznie wykonane po stronie serwera. Z tej funkcji możesz też korzystać poprzez API Pythona, na przykład za pomocą poniższych wywołań.

`QgsFeatureRequest().setFilterExpression( expression )`

lub

`QgsVectorLayer::getFeatures( expression )`

![obraz7](images/entries/4d4076579ecc0b5aace30fa2743f616a9b691a02.webp)
## Zarządzanie danymi
### Nowość: Pola wirtualne można teraz aktualizować
Przed wersją 2.8 zmiana wyrażenia służącego do obliczania wartości pola wirtualnego wymagała usunięcia i ponownego utworzenia pól wirtualnych. W wersji 2.10 można teraz przejść do zakładki `Fields` i nacisnąć mały przycisk `Expression`, aby otworzyć edytor wyrażeń i zaktualizować wyrażenie używane dla pola wirtualnego.

**Tę funkcję opracował:** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Tę funkcję sfinansowało:** [Miasto Uster, Szwajcaria](http://gis.uster.ch/)

![obraz8](images/entries/f45d5a4447f28d96a2c5c4cc6c27b84285096a02.webp)
### Funkcja: Pole tekstowe z autouzupełnianiem w widżecie edycji „Relacja wartości”
Widżet edycji „Relacja wartości” dla warstw wektorowych (`Layer -> Properties -> Fields -> Edit Widget -> Value Relation`) można teraz skonfigurować tak, aby automatycznie uzupełniał tekst po rozpoczęciu wpisywania w polu, które tworzy w formularzu obiektu.

![obraz9](images/entries/4610dc0ab64a85ae020aeb22b4cbfcc8d45d0df3.webp)
### Funkcja: Usprawnienia w DB Manager
W DB Manager są dwie nowe funkcje :

**Zapytanie jako warstwa nie wymaga już kolumny z unikalnymi liczbami całkowitymi**

Wczytanie zapytania SQL jako warstwy QGIS nie wymaga już kolumny z unikalnymi liczbami całkowitymi. Zamiast niej używana będzie automatycznie zwiększana wartość.

**Integracja kreatora zapytań SQL**

Nowe okno w DB Manager ułatwia tworzenie zapytań SQL za pomocą widżetów, w których użytkownik może wybierać nazwy tabel, nazwy kolumn i funkcje. Zostało ono przeniesione z wtyczki QSpatialite i działa z dostawcami danych PostGIS i SpatiaLite.

**Te funkcje sfinansowało**: MEDDE (francuskie Ministerstwo Zrównoważonego Rozwoju)

**Te funkcje opracowali**: Hugo Mercier / Oslandia

![obraz10](images/entries/f5ad9f81ac37ff4dcfa754f83d23c2700ad4c9f8.webp)
### Funkcja: Łączenie filtrów w łańcuch w widżecie odwołania do relacji
Do wybierania powiązanych wpisów z innych tabel można używać widżetów odwołania do relacji. Elementy można wybierać graficznie, zaznaczając je na mapie, jeśli powiązany obiekt ma geometrię, lub wybrać element na podstawie powiązanego ID. Aby ułatwić wybór nieprzestrzenny, można teraz zawęzić dostępne opcje za pomocą filtrów (połączonych w łańcuch lub niezależnych). Jeśli filtry są niezależne, wybrane w nich wartości są łączone operatorem \"AND\", aby określić dostępne opcje. Jeśli zaznaczono łączenie w łańcuch, włączany jest tryb stopniowego zawężania wyników, w którym każdy filtr pokazuje tylko wpisy odpowiadające poprzedniemu filtrowi. Jest to przydatne przy wybieraniu z danych hierarchicznych, takich jak Miasto -\> Ulica -\> Numer.

**Tę funkcję opracował:** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Tę funkcję sfinansowano dzięki:** [SIGE](http://www.sige.ch/)

![obraz11](images/entries/fd0d2e726135033e8e5a61b8a718535074a2ac0c.webp)
## Kartodiagram
### Funkcja: Ulepszenia diagramów
Funkcja diagramów w QGIS pozwala nakładać małe wykresy kołowe lub histogramy na obiekty na mapie. W tym wydaniu wprowadziliśmy następujące ulepszenia obsługi diagramów:
- Diagramy można wyłączać bez utraty ustawień
- Dodano pole wyboru umożliwiające stałe wyświetlanie diagramów dla warstwy
- Odświeżono interfejs diagramów, aby uprościć okno dialogowe i ułatwić jego obsługę
- Klasy diagramów są teraz wyświetlane w legendzie warstwy

![obraz12](images/entries/cc5753de0538c89e3231f18c7ce62c7bc0afa5e8.webp)
## Wektoryzacja
### Funkcja: Ulepszone narzędzie obrotu geometrii
Narzędzie obrotu geometrii to zaawansowane narzędzie digitalizacji, które umożliwia dowolne obracanie geometrii obiektu. W narzędziu obrotu wprowadzono następujące ulepszenia:
- w narzędziu obrotu na mapie można teraz wprowadzać wartości liczbowe
- można ustawiać kąty za pomocą pola kombi
- dodano obsługę przyciągania do kątów (włączanego bezpośrednio przez `using`shift + click\`\`)
- punkt obrotu jest wyznaczany przez `CTRL+click`, a nie przez ruch myszy

![obraz13](images/entries/7ff32dd8c7ead358f9ffab4576dff33503154eb2.webp)
## Etykietowanie
### Funkcja: wyrównanie \"Podążaj za punktem\" dla etykiet wielowierszowych
W tym trybie wyrównanie tekstu etykiety zależy od jej ostatecznego położenia względem punktu. Na przykład jeśli etykieta zostanie umieszczona po lewej stronie punktu, jej tekst będzie wyrównany do prawej, a jeśli po prawej stronie punktu — do lewej. Znacznie poprawia to wygląd etykiet wielowierszowych w warstwach punktowych.

![obraz19](images/entries/851e7234a9509e2452dee69939d9de933a8bb90a.webp)
## Wydruki map
### Funkcja: dodanie trybu dopasowywania rozmiaru podziałki do żądanej szerokości
W poprzednich wersjach QGIS korzystanie z podziałek graficznych było trudne, gdy zakres możliwych skal był duży. Podziałka szybko stawała się zbyt szeroka lub zbyt wąska i po każdej zmianie skali trzeba było ręcznie dostosowywać rozmiary segmentów (liczbę jednostek na segment). Oznaczało to również, że podziałek graficznych nie dało się w praktyce używać przy seryjnym drukowaniu atlasu ani w QGIS Server, gdy końcowa skala mapy była nieznana. W QGIS 2.10 można teraz ustawić minimalną i maksymalną długość pojedynczego segmentu w mm, a QGIS automatycznie dostosuje liczbę jednostek na segment, zachowując przy tym okrągłe wartości.

Pamiętaj też o ustawieniu wyrównania podziałki, zwłaszcza jeśli chcesz ją wyśrodkować lub wyrównać do prawej!

**Tę funkcję opracował:** [Sandro Mani (Sourcepole AG)](http://www.sourcepole.ch/)

**Tę funkcję sfinansował:** [kanton Glarus, Szwajcaria](http://geo.gl.ch/)

![obraz20](images/entries/d435d4f94cf3d70a97c8d373aa08c28f8685defd.webp)
## Programowalność
### Funkcja: Usprawnienia dla programistów
Wprowadziliśmy szereg zmian i usprawnień, które zainteresują programistów:
- Podnieśliśmy minimalną wymaganą wersję Qt4 do 4.8. Qt4 to jeden z głównych zestawów narzędzi / bibliotek C++, których używamy do tworzenia QGIS.
- Nowa klasa `QgsStatisticalSummary` do obliczania statystyk na podstawie listy liczb.
- Możliwość zmiany źródła danych warstwy wektorowej.
- Niejawne współdzielenie klas : `QgsField`, `QgsFields`, `QgsDataDefined`, `QgsFeature`, `QgsGeometry`.
- Wtyczki mogą teraz tworzyć własne wpisy w widżecie przeglądarki dzięki dwóm nowym klasom : `QgsDataItemProvider` i `QgsDataItemProviderRegistry`.

![obraz21](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
## QGIS Server
### Funkcja: Obsługa parametru tolerancji w żądaniach WMS GetFeatureInfo
Korzystając z warstw WMS udostępnianych przez QGIS Server, możesz teraz określić tolerancję wskazującą, w jakiej odległości od miejsca kliknięcia obiekty mają być uwzględniane w żądaniach GetFeatureInfo. Jest to ważne na urządzeniach mobilnych, na których trudniej precyzyjnie wskazać obiekty. Przed wprowadzeniem tej funkcji identyfikowanie obiektów punktowych lub liniowych na urządzeniu mobilnym korzystającym z QGIS Server było praktycznie niemożliwe. Do żądań GetFeatureInfo możesz dodać następujące parametry:

FI_POINT_TOLERANCE=16&FI_LINE_TOLERANCE=8&FI_POLYGON_TOLERANCE=4

i dostosować wartości tolerancji (w pikselach) do swoich potrzeb.

**Tę funkcję opracował:** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Tę funkcję sfinansowało:** [Miasto Uster, Szwajcaria](http://gis.uster.ch/)

![obraz22](images/entries/29470cc51906dffe3a96d3e17a7e8c83b4504a18.webp)
## Styl
### Funkcja: Dopasowywanie kategorii do istniejących stylów
Dodano ustawienia w menu zaawansowanym mechanizmu renderującego według kategorii, które pozwalają przypisać kategoriom symbole o pasujących nazwach z biblioteki stylów lub pliku stylów XML.

![obraz23](images/entries/c3fe0d0389c267271cbd47b8c44f52ac079961d7.webp)
### Funkcja: Różnicowanie rozmiarów symboli za pomocą mechanizmu renderującego z symbolami stopniowanymi
Mechanizmy renderujące to podsystem QGIS umożliwiający tworzenie bogatych prezentacji kartograficznych danych. Mechanizm renderujący z symbolami stopniowanymi różnicuje symbolizację na podstawie wartości zmieniającej się w sposób ciągły w warstwie wektorowej. W poprzednich wersjach QGIS można było różnicować tylko kolor (np. używając koloru z palety kolorów). W QGIS 2.10 mechanizm renderujący z symbolami stopniowanymi pozwala teraz różnicować rozmiar *lub* kolor. W przypadku warstw punktowych można różnicować rozmiar punktów, a w przypadku linii — ich szerokość. Warstwy poligonowe nadal można różnicować jedynie według koloru; różnicowanie szerokości linii nie jest jeszcze obsługiwane.

**Tę funkcję opracował:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Tę funkcję sfinansowała:** [Agence de l\'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![obraz24](images/entries/1d170efe9ca0c76e971cfe0f1d0adb7c4e14f08f.webp)
### Funkcja: Nowa opcja zapobiegająca automatycznemu przycinaniu obiektów do zasięgu mapy
Ta opcja (dostępna w menu zaawansowanym symbolu) wyłącza automatyczne przycinanie linii/poligonów do zasięgu widoku mapy. W niektórych przypadkach przycinanie to daje niepożądane efekty symbolizacji (np. przy wypełnieniach centroidem, gdy centroid musi zawsze być rzeczywistym centroidem obiektu).

![obraz25](images/entries/ecd30b6893fd93d65c95df8f069cc3c3e0fff7be.webp)
### Funkcja: Skala rozmiaru i obrót zostały usunięte z menu zaawansowanego
Usunęliśmy `SizeScale` i `Rotation` z `` `Layer -> Properties -> Symbology tab -> Advanced Menu ``. Zamiast tego należy ustawiać obrót *osobno dla każdej warstwy symbolu*, używając wyrażenia lub pola. Wyrażenia używane w starych projektach są przekształcane we właściwości **rozmiaru i kąta definiowane na podstawie danych** na poziomie symbolu.

**Tę funkcję opracował:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Tę funkcję sfinansowała:** [Agence de l\'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![obraz26](images/entries/2e02fb11f0f967b1ea17331d9af3d5a22a63fed1.webp)
### Funkcja: Właściwości znacznika czcionkowego definiowane na podstawie danych
Większość właściwości znacznika czcionkowego można teraz definiować na podstawie danych, w tym rozmiar znacznika, obrót i znak.

![obraz27](images/entries/9ffd9d3284adcc85d6434f0b97f2db8974a7f647.webp)
### Funkcja: Wizualizacja i modyfikacja mechanizmu renderowania stopniowanego za pomocą histogramu
Do mechanizmu renderowania stopniowanego dodano nową zakładkę histogramu, która wyświetla interaktywny histogram wartości z przypisanego pola lub wyrażenia. Za pomocą histogramu można przesuwać lub dodawać granice klas.

**Tę funkcję sfinansowała:** [ADUGA](http://www.aduga.org)

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

![obraz28](images/entries/b519e61b5b50de563203adf8ef35a7c037536332.webp)
### Funkcja: Wyrażenia określające rozmiar, obrót i szerokość obrysu na poziomie listy symboli
Rozmiar i obrót można zdefiniować za pomocą wyrażenia dla wszystkich poziomów symbolu tworzących znacznik. Szerokość można zdefiniować za pomocą wyrażenia dla wszystkich symboli tworzących linię.

Dla symboli generowana jest legenda uwzględniająca różne rozmiary. Umożliwia to tworzenie legendy do analizy wielowymiarowej w przypadku sklasyfikowanych/stopniowanych kolorów.

Pod przyciskiem definiowania na podstawie danych dostępny jest asystent z podglądem, który pomaga użytkownikowi zdefiniować wyrażenie określające rozmiar. Dostępne są trzy metody: Flannery, powierzchnia i promień.

**Tę funkcję opracował:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Tę funkcję sfinansowała:** [Agence de l\'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![obraz29](images/entries/30f4392583400a0ed2fbdae3468265b91f39e675.webp)
### Funkcja: Efekty w czasie rzeczywistym dla warstw i warstw symboli
Efekty warstw w czasie rzeczywistym rozszerzają i tak już bogate możliwości kartograficzne QGIS, pozwalając dodawać różne efekty renderowania do łańcucha renderowania. Dzięki efektom w czasie rzeczywistym można między innymi umieszczać cienie pod symbolem oraz pochylać i ścinać renderowany symbol. Można również nakładać te efekty na siebie i określać, czy efekt ma działać narastająco (tj. być stosowany do dotychczasowego wyniku renderowania), czy niezależnie (przez ponowne wprowadzenie geometrii źródłowej do łańcucha renderowania).

**Uwaga**: Jest to funkcja dla zaawansowanych użytkowników. Należy zaznaczyć, że jej nadużywanie może znacznie wydłużyć czas renderowania, warto więc rozważyć przygotowanie różnych profili symbolizacji warstwy - jednego do tworzenia map w jakości końcowej i drugiego do trybu roboczego.

**Tę funkcję opracował:** [Nyall Dawson](http://nyalldawson.net/)

**Tę funkcję sfinansowano dzięki:** [zbiórce społecznościowej](https://www.kickstarter.com/projects/41633306/a-christmas-gift-for-qgis-live-layer-effects-for-q)

![obraz30](images/entries/2ce331bd884c14764989c1bc5e3c4d1f80ec588c.webp)

{{<content-end >}}
