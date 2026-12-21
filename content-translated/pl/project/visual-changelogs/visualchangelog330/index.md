---
HasBanner: false
draft: false
releaseDate: '2023-03-04'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.30
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.30{#changelog330 }
![obraz1](images/projects/af9e5405a8329d7de8959238a3d499da780c1598.png)

Data wydania: 2023-03-04

Wydanie 3.30 \'s-Hertogenbosch przełomowego projektu QGIS wprowadza szeroki zakres zmian i optymalizacji opracowanych przez społeczność programistów QGIS.

Ekran powitalny przedstawia fragment „Gemeentekaart”, czyli mapy gminy \'s-Hertogenbosch, z 1867 roku. Jest ona częścią serii 1200 map wszystkich ówczesnych gmin w Niderlandach, opublikowanych w atlasach dla każdego z 11 regionów. Wszystkie mapy miały ten sam rozmiar, choć w przypadku dużych gmin stosowano podwójny format i skalowano mapy tak, by pasowały do strony. Seria zdobyła międzynarodowe nagrody za dokładność i kompletność. Mapę opracował Jacob Kuyper (1821-1908), najsłynniejszy geograf i kartograf swoich czasów w Niderlandach. Tekst i obraz mapy do ekranu powitalnego udostępnił serwis [atlasandmap.com](https://atlasandmap.com)

Wbudowaną integrację z GeoNode również przeniesiono do zewnętrznej wtyczki, wykorzystując rozbudowane rozszerzenia API QGIS dla wtyczek wprowadzone w ostatnich wydaniach.

Użytkownicy mogą również spodziewać się nowych funkcji i usprawnień w obsłudze programu, w tym obsługi tabel atrybutów rastra, inteligentnego i konfigurowalnego sortowania przy wczytywaniu warstw, ulepszeń narzędzi GPS, bardziej dynamicznych widżetów formularzy, wbudowanego podglądu multimediów w załącznikach, lepszej integracji z usługami chmurowymi, rozszerzeń standardów metadanych QGIS oraz wielu innych godnych uwagi dodatków.

Aby szybko zapoznać się ze wszystkimi nowymi funkcjami, obejrzyj film z najważniejszymi nowościami w serwisie YouTube pod adresem <https://www.youtube.com/watch?v=q7O819lFKc4>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/q7O819lFKc4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS powstaje dzięki wspólnemu wysiłkowi społeczności. Chcielibyśmy serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i siły (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS wyrażamy nadzieję, że korzystanie z tego wydania sprawi Wam przyjemność! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc uczynić QGIS jeszcze wspanialszym, zajrzyj na [QGIS.ORG](https://qgis.org) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy wsparli projekt mniejszymi lub większymi wpłatami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), aby poznać więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę obecnych sponsorów zamieszczamy poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego - wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego - wierzymy, że udostępnianie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Zmiany naruszające kompatybilność
### Funkcja: Rezygnacja ze zgodności wstecznej symbolizacji projektów z QGIS 3.16 i starszymi wersjami
Poprzednie wydania QGIS zapisywały w strukturze XML plików projektu duże ilości obiektów zapewniających wsteczną zgodność symbolizacji, aby umożliwić otwieranie plików projektu w QGIS 3.16 i starszych wersjach. W kolejnych wydaniach zrezygnowano z tej zgodności.

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)
## Narzędzia mapy
### Funkcja: Podpowiedzi mapy dla rastrów
w poprzednich wydaniach podpowiedzi mapy były dostępne tylko dla warstw wektorowych, ale nowe zmiany w API umożliwiły ich implementację dla innych typów warstw.

Warstwy rastrowe obsługują teraz podpowiedzi mapy. Dodano też nowe funkcje pomocnicze wyrażeń, które rozszerzają dotychczasowe możliwości podpowiedzi mapy:
- `map_to_html_table`: przekształca mapę (strukturę danych złożoną z par klucz–wartość) w tabelę HTML
- `map_to_html_dl`: przekształca mapę (strukturę danych złożoną z par klucz–wartość) w listę definicji HTML
- `raster_attributes`: tworzy mapę, w której kluczami są nazwy pól, a wartościami — wartości z wiersza tabeli atrybutów rastra odpowiadającego podanej wartości rastra
- nowy zakres wyrażeń \"Pozycja w warstwie mapy\", który definiuje zmienną `@layer_cursor_point` zawierającą współrzędne punktu pod kursorem myszy (w układzie współrzędnych warstwy)

![obraz3](images/entries/7cc33f0191d7461c103eef9eb792495d4b298dd6.webp)

Tę funkcję sfinansowało NOAA OCS Hydrography

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Identyfikacja przy ruchu myszy, bez klikania
Nowa opcja umożliwia wyzwalanie narzędzia identyfikacji ruchem myszy, bez konieczności klikania w obszarze mapy.

Ta opcja działa niemal identycznie jak domyślna opcja identyfikacji, z tą różnicą, że użytkownik nie musi klikać ani używać skrótu klawiszowego, aby uruchomić identyfikację. Dzięki temu narzędzie identyfikacji może działać podobnie do podpowiedzi mapy, a jednocześnie zapewniać użytkownikom korzyści narzędzia identyfikacji, takie jak obsługa wielu typów warstw i informacji pochodnych.

Domyślnie identyfikację uruchamia mechanizm czasowy z opóźnieniem 300 milisekund, zastosowany w celu uniknięcia problemów z wydajnością podczas poruszania myszą.

![obraz4](images/entries/36bfbae2b85c46b304ea84c05ce819fd69a66d38.gif)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Interfejs użytkownika
### Funkcja: Funkcje tabel atrybutów oparte na ograniczeniach
W tabeli atrybutów udostępniono nowe formatowanie warunkowe oparte na ograniczeniach oraz filtry obiektów naruszających ograniczenia.

Ta funkcja udostępnia ustawienia filtrowania pozwalające wyświetlać lub ukrywać obiekty naruszające ograniczenia (twarde lub miękkie) oraz wprowadza nowy typ formatowania warunkowego, który obok dotychczasowych typów dla wierszy i pól pozwala wyróżniać obiekty niespełniające ograniczeń warstwy.

![obraz5](images/entries/4ad89600c1e78bca863927f30581319b86afe6f1.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodatkowe pola w panelu informacji GPS i na pasku narzędzi GPS
Panel informacji GPS zawiera teraz bieżącą całkowitą długość śladu oraz odległość od początku śladu. Informacje te są również dostępne w ramach opcji (domyślnie wyłączonej), która pozwala wyświetlać je w etykiecie informacyjnej na pasku narzędzi GPS.

Panel informacji GPS zawiera również wysokość elipsoidalną wśród dostępnych wartości informacji GPS.

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Wygoda obsługi i refaktoryzacja panelu informacji GPS
Gruntownie przebudowano panel informacji GPS, aby uprościć i usprawnić korzystanie z GPS w QGIS.

Dotychczas **wszystkie** funkcje GPS na poziomie aplikacji były dostępne w jednym panelu \"Informacje GPS\", który obejmował ustawienia połączenia GPS, digitalizację z użyciem GPS oraz samo wyświetlanie informacji GPS. Interfejs ten stał się przeładowany i trudny w obsłudze

Funkcje GPS podzielono teraz na odrębne części:
1. Rzadko zmieniane ustawienia GPS na poziomie aplikacji znajdują się w zakładce GPS okna Opcje, dostępnego w menu Ustawienia QGIS.
2. Dodano nowy pływający \"Pasek narzędzi GPS\", który zawiera najczęściej używane operacje związane z GPS.
3. Ostatnia akcja na pasku narzędzi GPS otwiera wyskakujące menu \"Ustawienia GPS\", które zawiera różne ustawienia przewidziane do zmiany w trakcie sesji i wymagające łatwiejszego dostępu.
4. Widżet informacji GPS przeprojektowano tak, aby wyświetlał wyłącznie **informacje** GPS. Pozostały w nim tylko zakładki \"Informacje\" i \"Sygnał\". Widżet informacji GPS nadal zawiera skrót do akcji łączenia/rozłączania, a także przycisk ustawień, który otwiera to samo menu ustawień GPS co pasek narzędzi GPS.

Klasa widżetu informacji GPS odpowiada teraz WYŁĄCZNIE za wyświetlanie informacji GPS w panelu. Utworzono też nowe, wydzielone klasy do obsługi odpowiednio digitalizacji z użyciem GPS, nowego paska narzędzi GPS i ustawień GPS.

![obraz6](images/entries/206ae34a728a37cae967f60887b5a7f2bbd94c0f.webp)

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Styl
### Funkcja: Ulepszone ustawienia eksportu SLD
Opracowano nowe rozszerzenie API eksportu Styled Layer Descriptor (SLD), które działa równolegle z dotychczasowymi ustawieniami eksportu SLD, ale udostępnia dodatkowe funkcje pozwalające szczegółowo sterować eksportem SLD.

Zmiana ta obejmuje eksport złożonych stylów warstw poligonowych jako zewnętrznych symboli graficznych, zapisywanych obok wyeksportowanego pliku SLD.

![obraz7](images/entries/cce332a4adc8cc7a24ead53acd8924431f1085f2.webp)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Renderowanie
### Funkcja: Globalne cieniowanie terenu na mapie
Użytkownicy mogą teraz zastosować na mapie globalny efekt cieniowania terenu oparty na wysokościach ze *wszystkich* aktywnych warstw obsługujących dane wysokościowe, w tym :
- Warstwy rastrowe (jeśli we właściwościach warstwy zaznaczono opcję \"Reprezentuje powierzchnię wysokościową\")
- Warstwy siatkowe
- Warstwy chmur punktów.

Wartości wysokości w danym położeniu ze wszystkich odpowiednich warstw są łączone, a uwzględniana wysokość jest wybierana według jednej z dwóch metod zdefiniowanych przez użytkownika:
- Uwzględniana jest największa wysokość
- Uwzględniana jest wysokość z warstwy położonej najwyżej w drzewie warstw

Obecnie zaimplementowane metody cieniowania to cieniowanie EDL i efekt cieniowania rzeźby terenu.

Ustawienia cieniowania na podstawie wysokości są dostępne w następujących miejscach interfejsu użytkownika:
- We właściwościach projektu, w tej samej zakładce co ustawienia wysokości projektu
- W panelu stylizacji warstw utworzono nową zakładkę do określania globalnych ustawień cieniowania terenu

![obraz8](images/entries/e75c69fb42f1916ceaf4b30f589154dc47881c6f.webp)

Tę funkcję sfinansowano dzięki [zbiórkom społeczności QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Tę funkcję opracował [Vincent Cloarec](https://github.com/vcloarec)
### Funkcja: Dodanie obsługi indeksów górnych i dolnych w module renderującym tekst
Elementy tekstowe w QGIS obsługują teraz indeksy górne i dolne.

Pozwala to na:
- stosowanie w tekście elementów `<sup>superscript</sup>` / `<sub>subscript</sub>`, których tekst jest wyrównywany w pionie do pozycji indeksu górnego lub dolnego, a rozmiar czcionki automatycznie ustawiany na 2/3 rozmiaru czcionki elementu nadrzędnego. Użytkownicy mogą również ustawić stały rozmiar czcionki indeksu górnego lub dolnego, dodając odpowiednie reguły CSS w kodzie HTML, np. `<sup style="font-size:33pt">super</sup>`
- stosowanie reguł formatowania CSS `vertical-align: super` lub `vertical-align: sub` w dowolnym innym elemencie HTML

![obraz9](images/entries/24e510e32b919b373d09e5fe8536cfc0dfd0d66e.webp)

Tę funkcję sfinansowała OSGEO UK

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Funkcje 3D
### Funkcja: Ograniczanie zasięgu 2D sceny 3D
Renderowany zasięg sceny 3D można teraz ograniczyć do obiektów, które przecinają się z zasięgiem 2D określonym przez użytkownika.

Sposób ograniczania renderowanych obiektów zależy od typu źródłowej warstwy danych:
- Teren płaski, NMT i teren online są *przycinane* do określonego zasięgu
- Warstwy chmur punktów *wczytują tylko punkty znajdujące się w obrębie* określonego zasięgu
- Warstwy wektorowe *wczytują tylko obiekty przecinające* określony zasięg

Nadal trwają prace nad filtrowaniem obiektów na podstawie zasięgu w warstwach siatkowych.

![obraz10](images/entries/a8135c9cfcaa91fdc540512f36cf276a2cdb4f02.webp)

Tę funkcję sfinansowano dzięki [zbiórkom społeczności QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Ulepszone sterowanie kamerą
Wprowadzono kilka usprawnień ułatwiających korzystanie z programu:
- Zakres wysokości jest uwzględniany przy użyciu opcji \"Pełny zasięg\" (użytkownicy nie powinni już trafiać \"za\" swoją scenę)
- Przesuwaj kamerę w pionie za pomocą Ctrl + Shift + lewego przycisku myszy
- Umożliwiono zmianę powiększenia rolką myszy podczas poruszania myszą
- Zmiana powiększenia prawym przyciskiem myszy jest kontynuowana, gdy wskaźnik opuści obszar widoku

Tę funkcję sfinansowano dzięki [zbiórkom społeczności QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Układy wydruku
### Funkcja: Menedżer skrótów w układach wydruku
Menedżer skrótów, dostępny w menu ustawień głównego interfejsu QGIS, umożliwia użytkownikom konfigurowanie i zastępowanie istniejących skrótów klawiszowych oraz obsługuje zdefiniowane przez użytkownika sposoby wykonywania akcji QGIS.

Podobne okno dialogowe konfiguracji menedżera skrótów klawiszowych dodano teraz do interfejsu układu wydruku, aby usprawnić pracę.

![obraz11](images/entries/ce065abd5dfe0a678e461a12e0efef92c5acaae3.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Użycie mechanizmu renderowania tekstu w legendach układu
Ta zmiana umożliwia wykorzystanie pełnych możliwości mechanizmu renderowania tekstu w tytułach, podtytułach i tekstach elementów legendy.

Umożliwia to konfigurowanie buforów, cieni, odstępów między znakami i innych dostępnych ustawień (w tym mieszanego formatowania HTML), które można stosować w formatach tekstu.

Tę funkcję sfinansowało NIBIO

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wyrażenia
### Funkcja: Dodanie funkcji feature_id()
Nowa funkcja wyrażeń `feature_id($feature)` umożliwia teraz pobranie ID obiektu z obiektu typu feature.

Funkcja przyjmuje jeden argument, który musi być obiektem typu feature. Można jej zatem używać z wynikami dowolnej innej funkcji zwracającej obiekty typu feature, takiej jak \"get_feature\", \"overlay\_\*\" itp.

![obraz12](images/entries/6536913b10d68dded9a54bc58ba003b821b100f6.webp)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowe funkcje is_feature_valid() i is_attribute_valid()
W wyrażeniach QGIS dostępne są nowe funkcje `is_feature_valid()` i `is_attribute_valid()`. Obie funkcje sprawdzają poprawność obiektu lub atrybutu na podstawie ograniczeń przypisanych do pól danej warstwy wektorowej. Pozwala to użytkownikom korzystać z narzędzia zaznaczania według wyrażenia do wyszukiwania obiektów, które nie spełniają ograniczeń. Ponadto użytkownicy mogą teraz korzystać z mechanizmu renderującego opartego na regułach, aby za pomocą symbolizacji wizualnie wskazywać, czy renderowane obiekty spełniają ograniczenia.

![obraz13](images/entries/f6a73012edcc84033d40e91bc6216365fd4f5ae6.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie funkcji wyrażeń x_at, y_at, z_at, m_at
Dostępne \$functions uznaje się za niezalecane (\$x_at`and`\$y_at\`), a funkcje, zamiast działać na geometrii bieżącego obiektu, przyjmują geometrię obiektu jako argumenty.

Zmiany w tych wyrażeniach obejmują utworzenie podobnych funkcji dla innych miar geometrii. Nowe funkcje to:
- x_at(geometry, i)
- y_at(geometry, i)
- z_at(geometry, i)
- m_at(geometry, i)

Tę funkcję sfinansowała [Métropole Européenne de Lille](https://www.lillemetropole.fr/)

Tę funkcję opracował [Antoine Facchini](https://github.com/Koyaani)
## Zarządzanie danymi
### Funkcja: Edycja pól daty i czasu: rozdzielenie formatu wyświetlania i formatu wartości pola
Usprawnienia w zarządzaniu informacjami w polach daty i czasu obejmują jawne określenie formatu zgodnego z ustawieniami regionalnymi na potrzeby *wyświetlania* tych pól, przy jednoczesnym zapewnieniu zgodności edycji, przechwytywania i przechowywania wartości pól z międzynarodowymi standardami formatowania czasu.

Prace nad tą funkcją sfinansowała firma [3liz](https://3liz.com)

Tę funkcję opracował [rldhont](https://github.com/rldhont)
### Funkcja: Dodanie opcji bezpośredniego rejestrowania punktów i śladów GPS w bazie danych GeoPackage lub SpatiaLite
Po włączeniu w ustawieniach paska narzędzi GPS działanie \"Rejestruj w GeoPackage/SpatiaLite\" poprosi użytkownika o wybranie istniejącego pliku GPKG lub SpatiaLite albo wprowadzenie nazwy nowego pliku. W pliku zostaną utworzone tabele \"gps_points\" i \"gps_tracks\" o z góry określonej strukturze.

Wszystkie przychodzące komunikaty GPS będą rejestrowane w warstwie gps_points wraz z informacjami z GPS o prędkości/azymucie/wysokości/dokładności.

Po odłączeniu GPS (lub zamknięciu QGIS) cały zarejestrowany ślad GPS zostanie dodany do tabeli gps_tracks wraz z pewnymi obliczonymi informacjami (np. długością śladu oraz czasem rozpoczęcia i zakończenia)

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie jawnej opcji \"Przesunięcie względem UTC\" do zapisywania znaczników czasu obiektów GPS
Ta opcja pozwala użytkownikom ręcznie wprowadzić żądane przesunięcie względem UTC na potrzeby zapisywania znaczników czasu GPS. Daje to pełną elastyczność użytkownikom, którzy muszą uwzględniać przesunięcia związane z czasem letnim lub inne złożone kwestie dotyczące stref czasowych.

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa tabel atrybutów rastra (RAT)
QGIS oferuje teraz rozbudowaną obsługę tabel atrybutów rastra (RAT).

Te aktualizacje wprowadzają nowy interfejs RAT w API QGIS oraz obsługę tabel RAT zarządzanych przez dostawców danych rastrowych (GDAL), a także ogólnych plików tabel atrybutów wartości (VAT), pod warunkiem że są one przechowywane w pomocniczym pliku DBF.

Znaczną część funkcji [wtyczki Python RAT](https://github.com/noaa-ocs-hydrography/qgis-raster-attribute-table-plugin) przeniesiono do QGIS, aby zapewnić natywną obsługę tabel RAT, a nowy zestaw operacji w graficznym interfejsie użytkownika udostępnia następujące zaawansowane funkcje:
- **Automatyczne nadawanie stylu rastrom**: Jeśli podczas dodawania rastra do projektu dostępna jest tabela RAT zawierająca informacje o stylu, QGIS domyślnie zastosuje odpowiednie style do warstwy rastrowej. Automatyczne wczytywanie działa zarówno w przypadku osadzonych tabel RAT, jak i pomocniczych plików VAT.DBF o tej samej nazwie bazowej co raster.
- **Reklasyfikacja RAT**: Reklasyfikację rastra można przeprowadzić, wybierając inną kolumnę
- **Identyfikacja RAT**: Wartości z wiersza tabeli RAT odpowiadającego danej wartości piksela są wyświetlane w narzędziu identyfikacji na mapie
- **Właściwości RAT**: W oknie właściwości warstw rastrowych dostępna jest nowa zakładka \"Tabela atrybutów\"
- **Edycja RAT**: Tabele RAT oferują podstawowe możliwości edycji
- **Tworzenie RAT na podstawie bieżącej klasyfikacji**: Tabele RAT można tworzyć na podstawie istniejących stylów paletowych lub jednokanałowych w pseudokolorze

Galeria prezentująca te funkcje w działaniu jest [dostępna w serwisie GitHub](https://github.com/qgis/QGIS/pull/50687)

![obraz14](images/entries/4406611cee132d2bfae92d9ba01681464f333928.gif)

Tę funkcję sfinansowało NOAA OCS Hydrography

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Metadane i MetaSearch
### Funkcja: Dodawanie kluczowych dat do metadanych warstwy i projektu
Do standardu metadanych warstwy/projektu QGIS dodano następujące pola:
- Data utworzenia
- Data publikacji
- Data aktualizacji
- Data zastąpienia

W poprzednich wydaniach metadane warstw nie zawierały pól dat, a metadane projektu zawierały jedynie pole daty utworzenia

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Formularze i widżety
### Funkcja: Obsługa załączników audio i wideo w atrybutach
Nowa funkcja wprowadza obsługę multimediów w widżecie zasobów zewnętrznych, umożliwiając użytkownikom odtwarzanie plików audio i wideo w przeglądarce załączników.

Ta zmiana obejmuje dodatkowe ustawienia zasobów zewnętrznych, w tym dwie nowe pozycje w polu kombi typu zintegrowanej przeglądarki. Typ wideo będzie uwzględniać wysokość ustawioną przez użytkownika. Jeśli pozostanie ona ustawiona na automatyczną, widżet wideo powiększy się, aby wypełnić dostępną przestrzeń.

Ta funkcja obejmuje wprowadzenie do API QGIS obiektu `QgsMediaWidget`, który rozszerza obsługę multimediów.

![obraz15](images/entries/75fcba5750d9ce4bb1b7ad41089dd39fd11ae827.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Możliwość edycji widżetów formularza określana przez dane
Stan pola wyboru \"Edytowalne\" można teraz kontrolować za pomocą wyrażenia. Wyrażenie obsługuje kontekst \"form\", co oznacza, że może używać `current_value( '<field_name>' )` do dynamicznej zmiany możliwości edycji w zależności od zmian w innych polach formularza.

![obraz16](images/entries/ce2bc7938c4c5f28d3f0d872e9045c856ef79ef1.gif)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Widżet odstępu w formularzach atrybutów tworzonych metodą przeciągnij i upuść
Dodano nowy widżet odstępu z opcją rysowania poziomej linii. Daje on użytkownikom większą kontrolę nad sposobem wyświetlania formularzy użytkownikom końcowym i rozszerza możliwości poprawy wygody korzystania z nich dzięki podziałom tematycznym i lepszemu wyrównaniu.

Widżet jest wyświetlany jako pusta przestrzeń w formularzu, co pozwala ręcznie oddzielać inne obiekty formularza.

Po włączeniu opcji \"Rysuj linię\" w ustawieniach widżet wypełni pustą przestrzeń linią, podobnie jak separator poziomy, czyli znacznik `<hr>` w HTML.

![obraz17](images/entries/72c262227fb339abd30833edc712ead25d943044.webp)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dynamiczne widżety tekstowe z obsługą current_value
Widżety tekstowe obsługują teraz dynamiczną konfigurację na podstawie wartości pól dostępnych w bieżącym kontekście formularza dzięki funkcji `current_value()`, której wartość można obliczać wewnątrz obiektu `QLabel`.

Użycie wyrażenia `current_value( '<field_name>' )` spowoduje przeliczenie i aktualizację formularza po zmianie wartości pola formularza.

![obraz18](images/entries/6de3cc5d5a6d002fd014717e57f251ec9b0147d9.gif)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Dynamiczne widżety HTML z obsługą current_value
Widżety HTML obsługują teraz dynamiczną konfigurację na podstawie wartości pól dostępnych w bieżącym kontekście formularza dzięki funkcji `current_value`.

Użycie wyrażenia `current_value( '<field_name>' )` spowoduje przeliczenie i aktualizację formularza po zmianie wartości pola formularza.

![obraz19](images/entries/f04157ac77cf00862595f8b75707c8126e121ce4.gif)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Wielokrotny wybór z filtrowaniem w widżecie relacji wartości
Widżet relacji wartości wcześniej ignorował opcję \"Użyj autouzupełniania\", gdy włączona była opcja \"Zezwól na wielokrotny wybór\". Teraz te dwie opcje działają razem, a u góry tabeli znajduje się pole wyszukiwania umożliwiające filtrowanie wartości. Gdy opcja \"Użyj autouzupełniania\" nie jest włączona, pole wyszukiwania nie jest wyświetlane, tak jak wcześniej.

![obraz20](images/entries/3ec355e558ca705d17be8f21c79c613d1022630a.gif)

Tę funkcję sfinansowała organizacja [QGIS Norway](http://www.qgis.no/)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Legenda warstwy
### Funkcja: Nowe usprawnienia ustalania kolejności warstw
W QGIS są teraz dostępne nowe ustawienia pozwalające skonfigurować sposób wstawiania warstw do drzewa warstw oraz automatyczne sortowanie warstw dodawanych metodą „przeciągnij i upuść”.

Dotychczas QGIS zawsze wczytywał nowe warstwy nad aktualnie aktywną warstwą.

Dodano nowe ustawienia, które zapewniają większą kontrolę nad sposobem dodawania nowych warstw do projektów:
- (Zawsze) Na górze drzewa warstw
- Optymalny indeks/pozycja w grupie aktualnie aktywnej warstwy

Mechanizm optymalnego indeksu będzie próbował inteligentnie porządkować warstwy według typu (np. punkty nad obszarami itd.) i znacznie ułatwi pracę nowym użytkownikom.

Ponadto warstwy dodawane metodą „przeciągnij i upuść” będą umieszczane w drzewie warstw w miejscu wskazywanym przez kursor w chwili upuszczenia, aby zapewnić przewidywalne i intuicyjne renderowanie warstwy.

![obraz21](images/entries/a2f44bdf5df6e8b33dc71c975cbb9c01cfa4845c.webp)

Finansowanie tej funkcji: [Sfinansowane przez szwajcarską grupę użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Processing
### Funkcja: Dodatkowe ustawienia eksportu kafelków XYZ przy generowaniu pliku HTML z mapą Leaflet
W algorytmie generowania kafelków XYZ udostępniono trzy nowe opcjonalne parametry zaawansowane:
- Tytuł wyjściowego HTML Leaflet
- Źródło wyjściowego HTML Leaflet
- Dołącz mapę bazową OpenStreetMap do wyjściowego pliku HTML Leaflet

![obraz22](images/entries/a96f4972c9664c8887220b0a218103c053050e71.webp)

Tę funkcję opracował [Björn Hinkeldey](https://github.com/pathmapper)
### Funkcja: Obsługa wartości parametrów opartych na danych w narzędziu qgis_process
Choć wiele algorytmów przetwarzania obsługiwało wartości parametrów oparte na danych, nie można było ich określić podczas korzystania z narzędzia qgis_process (ani podczas przedstawiania ustawień algorytmu w formacie JSON i jako poleceń qgis_process), co ograniczało możliwości wykorzystania QGIS do przetwarzania w wierszu poleceń.

Nowa składnia umożliwia określanie wartości parametrów opartych na danych podczas wykonywania operacji qgis_process, a kopiowanie ustawień algorytmu z QGIS poprawnie obsługuje teraz wartości oparte na danych.

Argumenty wiersza poleceń podaje się z przedrostkiem `expression:` w ciągu znaków ujętym w cudzysłowy, natomiast definicja w formacie JSON wykorzystuje obiekt wyrażenia z definicją typu `data_defined`. Należy pamiętać, że znaki specjalne w wyrażeniu wymagają użycia odpowiednich znaków ucieczki, zależnych od kontekstu, w którym są używane.

Dla wyrażenia `@variable*"field_name"*to_int('2')/100` użytego w poniższych przykładach składnia wiersza poleceń wyglądałaby następująco:

    --PARAMETER='expression:@variable*"field_name"*to_int('\''2'\'')/100'
    
Natomiast zapis w formacie JSON wyglądałby następująco:

    "inputs": {
      "PARAMETER": {
        "expression": "@variable*\"field_name\"*to_int('2')/100",
        "type": "data_defined"
      },
      "OUTPUT": "TEMPORARY_OUTPUT"
    }
    
Tę funkcję sfinansował Instytut Badawczy Przyrody i Lasów rządu Flandrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Nowa funkcja \"load_layer\"
Udostępniono nową funkcję wyrażeń `load_layer` (na razie wyłącznie dla wyrażeń przetwarzania), która umożliwia wczytanie warstwy mapy na podstawie ciągu znaków określającego źródło oraz nazwy dostawcy.

Zaprojektowano ją tak, aby umożliwiała korzystanie z funkcji wyrażeń odwołujących się bezpośrednio do warstw mapy (takich jak funkcje agregujące) ze ścieżką do warstwy wpisaną na stałe.

Pozwala to korzystać z tych funkcji poza projektem (na przykład za pomocą narzędzia qgis_process) i wykonywać operacje takie jak użycie złożonych funkcji agregujących w algorytmie przekształcania pól za pośrednictwem narzędzia qgis_process, bez tworzenia tymczasowego projektu do przetwarzania danych.

Tę funkcję sfinansował Instytut Badawczy Przyrody i Lasów rządu Flandrii

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie interfejsu użytkownika do definiowania zasięgu w kalkulatorze rastra GDAL
Kalkulator rastra GDAL ma teraz interfejs do definiowania zasięgu przez użytkownika, dzięki czemu nie trzeba już określać kryterium `--extent` w ustawieniach zaawansowanych.

Tę funkcję opracował [Nicolas Godet](https://github.com/nicogodet)
## Opcje projektu i programu
### Funkcja: Dodanie możliwości zapisywania wybranej składowej GPS w wartościach M geometrii
To nowe ustawienie, dostępne w panelu ustawień GPS, pozwala użytkownikom włączyć tworzenie geometrii z wartościami M za pomocą wbudowanych narzędzi rejestrowania GPS. Dotyczy to zarówno obiektów digitalizowanych na podstawie dzienników GPS, jak i tworzonych za pomocą nowej funkcji \"Rejestruj w GeoPackage/SpatiaLite\".

Można zapisywać jako wartości m znaczniki czasu (w milisekundach od początku epoki), prędkość względem ziemi, wysokości, azymuty i składowe dokładności.

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Jawny wybór warstwy docelowej śladu GPS przez użytkownika i zapamiętywanie jej w projekcie
W poprzednich wydaniach warstwą docelową dla nowo tworzonych obiektów digitalizowanych za pomocą GPS była zawsze aktualnie wybrana warstwa. Bardzo utrudniało to przygotowywanie projektów do digitalizacji z użyciem GPS, ponieważ gdy użytkownik zaczynał pracować z projektem, rejestrowane obiekty GPS trafiały do nieprzewidywalnych warstw spośród dostępnych.

Warstwę docelową obiektów GPS użytkownik wybiera teraz jawnie. Może wskazać tę warstwę, a następnie pracować z pozostałymi warstwami projektu, mając pewność, że za każdym razem, gdy uruchomi działanie tworzące obiekty GPS, trafią one do właściwej warstwy. Warstwa docelowa jest zapisywana w bieżącym projekcie, więc ponowne otwarcie wcześniejszego projektu automatycznie przywróci warstwę docelową GPS (ułatwia to również personelowi lub skryptom przygotowywanie z wyprzedzeniem projektów do digitalizacji z użyciem GPS dla innych użytkowników, z pewnością, że będą one działać poprawnie w terenie).

Dodatkowe usprawnienia obejmują:
- Przy tworzeniu obiektu warstwa docelowa GPS jest teraz automatycznie przełączana w tryb edycji, o czym użytkownik otrzymuje powiadomienie. Jest to zgodne z podejściem stosowanym w interaktywnych narzędziach etykietowania i pozwala uniknąć frustracji użytkowników, gdy wcześniej obiekty nie były zapisywane bez żadnej informacji o przyczynie.
- Działania na pasku narzędzi GPS lepiej uwzględniają teraz stan projektu, GPS i bieżącego śladu GPS, dzięki czemu są włączone tylko wtedy, gdy ich użycie ma sens
- Usprawnienia interfejsu użytkownika i lepsze podpowiedzi

![obraz23](images/entries/9563911d7eeb4412cd32f237969579aa1ed6aa90.gif)

Tę funkcję sfinansowała NIWA

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wykresy profili
### Funkcja: Nowy element widoku profilu wysokościowego dla QGIS Quick
W [QGIS Quick](https://api.qgis.org/api/qgsquick.html) dostępny jest nowy element widoku profilu wysokościowego, który pozwala używać narzędzi profilu wysokościowego w innych wieloplatformowych i mobilnych aplikacjach QGIS.

![obraz24](images/entries/f870a9112a3577742c6f8c6a98b142b23145d525.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Wykresy profili wysokościowych w układach wydruku
Teraz można umieszczać wykresy profili w układach wydruku! Na pasku narzędzi jest nowy przycisk \"Dodaj profil wysokościowy\", który początkowo tworzy pusty wykres. Wykres można zainicjować, klikając przycisk \"Kopiuj z profilu\" we właściwościach elementu profilu wysokościowego - spowoduje to użycie aktywnego profilu wysokościowego z głównego okna QGIS.

Profil wysokościowy oferuje szerokie możliwości konfiguracji - możesz określić:
- które warstwy uwzględnić
- tolerancję krzywej profilu
- zakresy wykresu (minimalną i maksymalną odległość/wysokość)
- obramowania i kolory obszaru wykresu
- właściwości osi odległości i wysokości - odstępy między etykietami, wygląd linii siatki, czcionki i inne

![obraz25](images/entries/ca6f01c1c76d7cff23ff8d27492734c74b8c3973.webp)

Tę funkcję sfinansowano dzięki [zbiórkom społeczności QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Przeglądarka
### Funkcja: Dodanie możliwości edycji i tworzenia relacji zestawów danych w przeglądarce
Ta funkcja umożliwia tworzenie nowych, osadzonych definicji relacji w plikach baz danych ESRI FileGeodatabases, GeoPackage i sqlite.

Obsługiwane są również usuwanie i modyfikowanie istniejących relacji, jednak dostępne możliwości mogą zależeć od ograniczeń danego formatu bazy danych.

![obraz26](images/entries/2e902df01faff7f71bdfe3854c5b1a38e013e8d8.gif)

Finansowanie tej funkcji: Provincie Zuid-Holland

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Źródła danych
### Funkcja: Usunięcie natywnego dostawcy GeoNode
Natywny dostawca GeoNode został usunięty z QGIS i jest teraz dostępny jako [wtyczka](https://geonode.org/QGISGeoNodePlugin/).

Ta zmiana wynika z rozszerzenia API wtyczek o obsługę niezbędnych funkcji, takich jak Menedżer źródeł danych, i została wprowadzona zgodnie z [QEP 262](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/262).

Tę funkcję opracował [Giovanni Allegri](https://github.com/giohappy)
### Funkcja: Możliwość bezpośredniego dodawania warstwy kafelków XYZ w Menedżerze źródeł danych bez konieczności wcześniejszego tworzenia połączenia
Użytkownicy mogą teraz dodawać warstwę kafelków XYZ bezpośrednio w Menedżerze źródeł danych, bez konieczności wcześniejszego tworzenia nowego połączenia.

Pozwala to użytkownikom łatwo dodawać doraźnie warstwy XYZ do mapy bez zaśmiecania list zapisanych połączeń.

![obraz27](images/entries/1e5a07f058db3b16265d94f6e535ac7c79664bcd.gif)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Rejestrowanie zapytań SQL dla dostawcy OGR
Ponieważ GDAL obsługuje teraz funkcje zwrotne do rejestrowania zapytań dla warstw opartych na SQLite, QGIS wykorzystuje tę funkcjonalność, aby umożliwić rejestrowanie zapytań w narzędziach debugowania QGIS.

Funkcja ta jest dostępna dla źródeł danych SQLite obsługiwanych przez OGR (SpatiaLite/ GPKG).

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Obsługa pamięci masowej w chmurze S3
Pamięć masowa w chmurze zgodna z S3, taka jak AWS S3 i MinIO, jest teraz obsługiwana jako sposób dostępu do plików zewnętrznych i ich przechowywania. Można z niej korzystać za pomocą interfejsu zewnętrznej pamięci masowej do przechowywania załączników w chmurze.

Dodano nową metodę uwierzytelniania QGIS o nazwie \"AWS S3\", która umożliwia łączenie się z usługami za pomocą protokołu S3.

Tę funkcję sfinansowała Métropole Grand Lyon\*\*

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
### Funkcja: Warstwy WMTS uwzględniające rozdzielczość z automatycznym skalowaniem w górę
QGIS pozwala teraz warstwom WMTS uwzględniać rozdzielczość ekranu urządzenia, czyli liczbę punktów na cal (DPI), i zwiększać rozdzielczość kafelków na ekranach o wysokim DPI.

W nowym oknie dialogowym serwera WMS i WMTS dodano pole kombi do konfiguracji współczynnika pikseli kafelków WMTS. Pozwala to QGIS automatycznie skalować w górę i w dół kafelki pobrane z usługi na podstawie DPI renderowania.

Pamiętaj, że przy aktywnym automatycznym powiększaniu zaleca się włączenie wygładzania przy przekształcaniu map pikselowych

![obraz28](images/entries/a921de87af46b4774b94bd632e704527f840ea55.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Usunięcie nieutrzymywanego dostawcy SAGA z instalacji QGIS
Ten dostawca nie był utrzymywany i nie działa z nowszymi wersjami SAGA. Zachęcamy użytkowników do korzystania zamiast niego z wtyczki zewnętrznej \"Processing Saga NextGen\".

Po wielu, wielu latach dyskusji czas pożegnać wbudowanego dostawcę!

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Lepsza obsługa warstw o nieznanym typie geometrii przez dostawcę WFS
Dostawca WFS w QGIS został ulepszony i teraz sprawdza w odpowiedzi na żądanie GetCapabilities (w przypadku korzystania z WFS 2.0), czy dostępne są rozszerzone funkcje filtrowania `IsPoint`, `IsCurve`, `IsSurface`.

Podczas dodawania takiej warstwy do projektu wyświetlane jest okno dialogowe \"Wybierz elementy do dodania\".

Pozwala to użytkownikowi wybrać jedną lub kilka warstw spośród warstw typu `NoGeometry`, `MultiPoint`, `MultiCurve`, `MultiSurface`, `GeometryCollection`.

![obraz32](images/entries/2068734219e240ca90b22435ca1381f3c8e4b9ef.webp)

Tę funkcję sfinansowała [grupa użytkowników QGIS-DE](https://qgis.de)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
## QGIS Server
### Funkcja: zmienna środowiskowa QGIS_APPLICATION_FULL_NAME
Ta zmiana definiuje metodę `QgsApplication::applicationFullName()` do użytku z `application_name` w PostgreSQL oraz przy rejestrowaniu zdarzeń w QGIS Server.

W przypadku QGIS Server można zamiast tego określić `QGIS_SERVER_APPLICATION_NAME`, które będzie miało pierwszeństwo przed ustawieniem `QGIS_APPLICATION_FULL_NAME`.

Wartość można również określić w zmiennej `/qgis/application_full_name` w pliku konfiguracyjnym QGIS Server.

Domyślnie wartość ta będzie określona przez wartość wyrażenia `QgsApplication::applicationName()+' '+QgsApplication::platform()`.

Prace nad tą funkcją sfinansowała firma [3liz](https://3liz.com)

Tę funkcję opracował [rldhont](https://github.com/rldhont)
### Funkcja: obsługa GeoJSON dla DescribeFeatureType w WFS
Dodano obsługę JSON jako formatu wyjściowego dla żądań DescribeFeatureType kierowanych do usługi WFS w QGIS Server. Choć specyfikacje WFS nie wymagają tego wprost, funkcja ta umożliwia zwracanie odpowiedzi zgodnych z odpowiedziami innych dostawców usług WFS, takich jak GeoServer.

Tę funkcję sfinansowała [gmina Kristianstad](https://www.kristianstad.se/)

Tę funkcję opracował [David Marteau](https://github.com/dmarteau)
## Wtyczki
### Funkcja: włączanie/wyłączanie reguł i filtrowanie w Kontroli topologii
Wtyczkę Kontrola topologii ulepszono, aby ułatwić zarządzanie regułami oraz filtrowanie dużych zbiorów błędów. Dodatkowe ulepszenia sprawiają, że obsługa wtyczki jest bardziej spójna z późniejszymi wydaniami QGIS, i pozwalają usprawnić pracę dzięki takim możliwościom jak zbiorcze usuwanie i wyłączanie reguł.

Okno dialogowe reguł Kontroli topologii ma teraz pola wyboru przypisane do poszczególnych reguł, które umożliwiają ich włączanie/wyłączanie podczas sprawdzania poprawności *bez konieczności ich usuwania*. Dzięki temu użytkownicy mogą sprawdzać tylko podzbiór reguł, nie tracąc pozostałych.

Panel Kontroli topologii ma również nowe pole kombi pod paskiem narzędzi, które umożliwia szybkie filtrowanie błędów, aby użytkownicy mogli skupić się na konkretnym typie błędu. Domyślnie nadal będą jednak wyświetlane wszystkie typy błędów.

![obraz29](images/entries/52e54d9f31a12f024d3c452ecbc77fb3278c18e4.webp)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Programowalność
### Funkcja: Usprawnienia QgsExifTools
Do klasy QgsExifTools dodano nowe możliwości, w tym:
- Funkcje `readTag()` i `readTags()` obsługują teraz znaczniki metadanych Xmp
- Nowa funkcja `tagImage()` umożliwia dodawanie pojedynczych znaczników metadanych do danego obrazu i może być używana obok istniejącej już funkcji `geoTagImage()`

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Aktualizacje inteligentnego autouzupełniania nawiasów w edytorach kodu
Poprzednie wydania QGIS zawierały ustawienie `autoCloseBracket` dla konsoli Pythona, którego działanie miało szereg ograniczeń, między innymi można było z niego korzystać tylko w interfejsach konsoli Pythona i edytora skryptów.

Aktualizacje ustawień autouzupełniania rozszerzają tę funkcjonalność na inne interfejsy edytorów kodu, takie jak edytor wyrażeń, edytor makr projektu i edytor skryptów. Działanie `autoCloseBracket` dostosowano też tak, aby lepiej naśladowało zachowanie współczesnych zintegrowanych środowisk programistycznych (IDE), a także dodano ustawienie `autoSurround`, które pozwala otaczać zaznaczony tekst przy użyciu następujących zestawów znaków:
- nawiasy klamrowe: `{}`
- nawiasy kwadratowe: `[]`
- nawiasy okrągłe: `()`
- cudzysłów podwójny: `"`
- pojedynczy cudzysłów: `'`
- odwrotne apostrofy: ``\`
- gwiazdka: `*`

Z wyjątkiem odwrotnego apostrofu i gwiazdki funkcja autoCloseBracket jest dostępna przy otaczaniu nowych danych znakami bez aktywnego zaznaczenia tekstu.

W nowych wydaniach konfiguracja autouzupełniania jest domyślnie włączona, ale udostępniono nowy interfejs ustawień, który zapewnia użytkownikom szczegółową kontrolę.

![obraz30](images/entries/2ed531d2789b12d258d1503c8fb74e396f06e63d.webp)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Funkcja: Dodanie działania \"przełącz komentarz\" do zintegrowanej konsoli Pythona
Działania komentowania i odkomentowywania w osadzonym edytorze Pythona zastąpiono działaniem przełączania komentarza, które jest teraz dostępne również w edytorze skryptów przetwarzania.

Dzięki temu sposób obsługi edytora jest zgodny z innymi zintegrowanymi środowiskami programistycznymi, takimi jak VSCode, które umożliwiają przełączanie komentarzy.

Domyślny skrót tego działania to `Ctrl+:`

Działanie przełączania komentarza jest również dostępne w edytorach **makr projektu** i **wyrażeń**, jednak można z niego korzystać wyłącznie za pomocą skrótu `Ctrl+:` — w interfejsie nie ma przycisku tego działania.

![obraz31](images/entries/fb255d60095471377459f1c6907df83e6f54bea4.gif)

Tę funkcję opracował [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Zadanie: uwzględnić GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51586](https://github.com/qgis/QGIS/pull/51586) | [PR #51602](https://github.com/qgis/QGIS/pull/51602) |
| Zadanie: uwzględnić GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51587](https://github.com/qgis/QGIS/pull/51587) | N/A |
| Wielolinia z OpenFileGDB znika przy zmianie skali | [#32534](https://github.com/qgis/QGIS/issues/32534) | [GDAL PR 7137](https://github.com/OSGeo/gdal/pull/7137) |  |
| DATETIME: nieprawidłowa strefa czasowa dla UTC w tabeli atrybutów | [#48393](https://github.com/qgis/QGIS/issues/48393) | [PR #51625](https://github.com/qgis/QGIS/pull/51625) | [PR #51645](https://github.com/qgis/QGIS/pull/51645) |
| distutils jest niezalecany, ale nadal używany | [#51532](https://github.com/qgis/QGIS/issues/51532) | [PR #51630](https://github.com/qgis/QGIS/pull/51630) | [PR #51644](https://github.com/qgis/QGIS/pull/51644) |
| Importowanie danych do geobazy plikowej utworzonej w QGIS | [#51435](https://github.com/qgis/QGIS/issues/51435) | <https://github.com/nyalldawson/QGIS/pull/36> | N/A |
| Importowanie danych do geobazy plikowej utworzonej w QGIS | [#51435](https://github.com/qgis/QGIS/issues/51435) | [GDAL PR 7147](https://github.com/OSGeo/gdal/pull/7147) | [GDAL PR 7176](https://github.com/OSGeo/gdal/pull/7176) |
| OGCAPI Features: adres URL kolekcji z kropką | [#51663](https://github.com/qgis/QGIS/issues/51663) | [PR #51671](https://github.com/qgis/QGIS/pull/51671) | [PR #51987](https://github.com/qgis/QGIS/pull/51987) |
| Import CityGML nie działa z plikami LoD2 | [#51647](https://github.com/qgis/QGIS/issues/51647) | [GDAL PR 7168](https://github.com/OSGeo/gdal/pull/7168) | N/A |
| Uszkodzone warstwy przy tworzeniu nowej tabeli w pliku GPKG utworzonym przez stronę trzecią | [#51721](https://github.com/qgis/QGIS/issues/51721) | [GDAL PR 7174](https://github.com/OSGeo/gdal/pull/7174) | N/A |
| \"Zapisz zmiany warstwy\" po użyciu \"Dodaj obiekt poligonowy\" usuwa dodane poligony, gdy obiekty nie mają atrybutów | [#51247](https://github.com/qgis/QGIS/issues/51247) | [GDAL PR 7184](https://github.com/OSGeo/gdal/pull/7184) | [GDAL PR 7188](https://github.com/OSGeo/gdal/pull/7188) |
| gis nieprawidłowo transformuje współrzędne | [#51792](https://github.com/qgis/QGIS/issues/51792) | [Proj PR 3621](https://github.com/OSGeo/PROJ/pull/3621) | N/A |
| Niektóre wersje QGIS nie potrafią odczytać kolumn o mieszanych typach danych w GeoJSON | [#51911](https://github.com/qgis/QGIS/issues/51911) | Brak: jedynie analiza i wstępna próba naprawy |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Dodaj wiersz nie działa w przypadku kolumn tożsamości w postgres zawierających wiele znaków | [#51563](https://github.com/qgis/QGIS/issues/51563) | [PR #51641](https://github.com/qgis/QGIS/pull/51641) | [PR #52059](https://github.com/qgis/QGIS/pull/52059) |
| Jeśli niektóre warstwy nie umożliwiają identyfikacji, żądanie WMS \"GetFeatureInfo\" w QGIS Server zwraca LayerNotQueryable | [#51613](https://github.com/qgis/QGIS/issues/51613) | [PR #51646](https://github.com/qgis/QGIS/pull/51646) (tylko testy, nie można odtworzyć) | N/A |
| Analiza i diagnoza: błąd czy nowe zachowanie domyślnych wartości pól w QGIS 3.28.X | [#51543](https://github.com/qgis/QGIS/issues/51543) | Poproszono programistę, który pierwotnie stworzył \"funkcję\", o opinię |  |
| \[dostawca ogr\] Zapisywanie zmian w dużym pliku CSV jest bardzo powolne, gdy trzeba zaktualizować cały plik (np. przy dodawaniu nowego pola) | [#51668](https://github.com/qgis/QGIS/issues/51668) | [PR #51686](https://github.com/qgis/QGIS/pull/51686) | [PR #51700](https://github.com/qgis/QGIS/pull/51700) |
| Dane wektorowe - Symbolizacja stopniowana - Format legendy - Używaj tylko górnej granicy | [#51691](https://github.com/qgis/QGIS/issues/51691) | [PR #51692](https://github.com/qgis/QGIS/pull/51692) | [PR #51696](https://github.com/qgis/QGIS/pull/51696) |
| Nietypowe zachowanie pola interwału QgsDoubleSpinbox w symbolizacji stopniowanej ze stałym interwałem | [#51687](https://github.com/qgis/QGIS/issues/51687) | [PR #51714](https://github.com/qgis/QGIS/pull/51714) | Nie |
| Predefiniowane skale projektu są obcinane na separatorze tysięcy po ponownym uruchomieniu projektu/ponownym otwarciu właściwości | [#51735](https://github.com/qgis/QGIS/issues/51735) | [PR #51749](https://github.com/qgis/QGIS/pull/51749) | [PR #51766](https://github.com/qgis/QGIS/pull/51766) |
| Żądanie WMS getLegendGraphic odwołuje się do grupy zamiast do warstwy, gdy z przeglądarki dodawane są warstwy z wieloma stylami | [#51759](https://github.com/qgis/QGIS/issues/51759) | [PR #51765](https://github.com/qgis/QGIS/pull/51765) | Nie |
| overlay_intersects\' nie działa z warstwą WFS | [#51492](https://github.com/qgis/QGIS/issues/51492) | [PR #51773](https://github.com/qgis/QGIS/pull/51773) | [PR #51793](https://github.com/qgis/QGIS/pull/51793) |
| Edycja zbiorcza w tabeli atrybutów nie działa poprawnie w wersji \>=3.22 | [#48077](https://github.com/qgis/QGIS/issues/48077) | [PR #51801](https://github.com/qgis/QGIS/pull/51801) | Ryzykowne? |
| Ograniczenie oparte na wyrażeniu dla Klucza/Wartości nie jest aktualizowane | [#51791](https://github.com/qgis/QGIS/issues/51791) | [PR #51804](https://github.com/qgis/QGIS/pull/51804) | [PR #51811](https://github.com/qgis/QGIS/pull/51811) |
| Pola typu Float utworzone w ArcGIS są konwertowane na Real 12, 11 - dokładność jest zbyt wysoka | [#51849](https://github.com/qgis/QGIS/issues/51849) | Nie zostanie naprawione |  |
| Nieprawidłowa konwersja źródła danych CSV z wersji 3.16 do 3.22 - projekty nie nadają się już do użytku | [#48587](https://github.com/qgis/QGIS/issues/48587) | [PR #51881](https://github.com/qgis/QGIS/pull/51881) | [PR #51950](https://github.com/qgis/QGIS/pull/51950) |
| Zmiany geometrii są odrzucane podczas zapisywania zmian, gdy włączony jest filtr warstwy (warstwa GPKG) | [#51934](https://github.com/qgis/QGIS/issues/51934) | U mnie działa |  |
| Jeśli wartość domyślna widżetu jest ustawiona na NULL, ustawienie to nie działa, ponieważ jest nadpisywane przez wartość domyślną kolumny bazy danych | [#51818](https://github.com/qgis/QGIS/issues/51818) | Nie zostanie naprawione (prawdopodobnie: dyskusja nadal trwa) |  |
| Nie można używać symboliki rastrowej „Wartości unikalne” dla rastrów całkowitoliczbowych z jedyną wartością 1 | [#51822](https://github.com/qgis/QGIS/issues/51822) | [PR #51975](https://github.com/qgis/QGIS/pull/51975) | [PR #51979](https://github.com/qgis/QGIS/pull/51979) |
| Tworzenie QgsPolygon w PyQGIS powoduje awarię | [#51978](https://github.com/qgis/QGIS/issues/51978) | [PR #52004](https://github.com/qgis/QGIS/pull/52004) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Upraszczanie według pola powierzchni usuwa wartości Z i M | [#50742](https://github.com/qgis/QGIS/issues/50742) | [PR #51695](https://github.com/qgis/QGIS/pull/51695) | [PR #51742](https://github.com/qgis/QGIS/pull/51742) |
| Wartość NULL jest wyświetlana jako link HTML o treści NULL w widżecie Plik | [#50892](https://github.com/qgis/QGIS/issues/50892) | [PR #51770](https://github.com/qgis/QGIS/pull/51770) | [PR #51775](https://github.com/qgis/QGIS/pull/51775) |
| Tabela edytora wierzchołków wyświetla nieprawidłowe kolumny w QGIS 3.28 | [#51433](https://github.com/qgis/QGIS/issues/51433) | [PR #51774](https://github.com/qgis/QGIS/pull/51774) | [PR #51986](https://github.com/qgis/QGIS/pull/51986) |
| Podczas kopiowania obiektów do warstwy PostgreSQL wartość atrybutu o tej samej nazwie nie jest kopiowana | [#51121](https://github.com/qgis/QGIS/issues/51121) | Nie zostanie naprawione |  |
| Awaria podczas zmiany stylu z generatora geometrii na przesunięcie punktów | [#51070](https://github.com/qgis/QGIS/issues/51070) | [PR #51784](https://github.com/qgis/QGIS/pull/51784) | Do zrobienia |
| Naprawiono zapisywanie i odczytywanie parametru trust | nie zgłoszono | [PR #51854](https://github.com/qgis/QGIS/pull/51854) | Do zrobienia |
| Ozdobnik strzałki północy: okno wyboru pliku dla niestandardowego SVG nie działa poprawnie | [#51850](https://github.com/qgis/QGIS/issues/51850) | [PR #51882](https://github.com/qgis/QGIS/pull/51882) | [PR #51949](https://github.com/qgis/QGIS/pull/51949) |
| Okno dialogowe filtrowania warstw wektorowych w trybie edycji nadal można otworzyć za pomocą ikony filtra w menu warstw | [#51816](https://github.com/qgis/QGIS/issues/51816) | [PR #51884](https://github.com/qgis/QGIS/pull/51884) | [PR #51990](https://github.com/qgis/QGIS/pull/51990) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://oslandia.com/)
### Funkcja: Poprawki błędów — Sandro Santilli
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| CI kończy się niepowodzeniem po zmianie pliku src/test/qgistest.h | [#51917](https://github.com/qgis/QGIS/issues/51917) |  |  |
| TestQgsTileDownloadManager::testIdleThread jest niestabilny | [#48927](https://github.com/qgis/QGIS/issues/48927) | [PR #51916](https://github.com/qgis/QGIS/pull/51916) |  |
| Awaria podczas zamykania przy użyciu statycznego obiektu `QgsCoordinateReferenceSystem` | [#51893](https://github.com/qgis/QGIS/issues/51893) | [PR #51891](https://github.com/qgis/QGIS/pull/51891) | [PR #51954](https://github.com/qgis/QGIS/pull/51954) |
| Umożliwienie pomijania testów zależnych od zaplecza PostgreSQL w czasie wykonywania | [Dyskusja w PR #51891](https://github.com/qgis/QGIS/pull/51891#discussion_r1109132667) | [PR #51910](https://github.com/qgis/QGIS/pull/51910) | N/A |
| Nie odrzucaj atrybutów geometrii bez SRID | [#49380](https://github.com/qgis/QGIS/issues/49380#issuecomment-1282913470) | [PR #51885](https://github.com/qgis/QGIS/pull/51885) | [PR #51997](https://github.com/qgis/QGIS/pull/51997) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Sandro Santilli (strk)](https://strk.kbt.io/)
### Funkcja: poprawki błędów autorstwa Jeana Feldera
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Operacja getcapabilities WMS powoduje awarię w przypadku danych z wymiarami, jeśli nie ma wartości | nie zgłoszono | [PR #51930](https://github.com/qgis/QGIS/pull/51930) | [PR #51933](https://github.com/qgis/QGIS/pull/51933) |
| \[3D\] Naprawa odwrócenia Y-Z w point3dsymbolwidget | nie zgłoszono | [PR #51855](https://github.com/qgis/QGIS/pull/51855) | [PR #51938](https://github.com/qgis/QGIS/pull/51938) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Autorem tej funkcji jest [Jean Felder](https://oslandia.com/)
### Funkcja: poprawki błędów autorstwa Jacky’ego Volpesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Brakująca ikona \"Zapisz styl\...\" w panelu stylu warstwy | [#51515](https://github.com/qgis/QGIS/issues/51515) | [PR #52037](https://github.com/qgis/QGIS/pull/52037) | Ryzykowne? |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jacky Volpes](https://oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Przeciąganie i upuszczanie chmur punktów z przeglądarki powoduje dwukrotne dodanie warstwy | nie zgłoszono | [PR #51685](https://github.com/qgis/QGIS/pull/51685) |  |
| Otwarcie więcej niż 16 warstw wektorowych naraz powoduje awarię | nie zgłoszono | [PR #51782](https://github.com/qgis/QGIS/pull/51782) |  |
| Awaria przy próbie podziału linii punktem | [#51501](https://github.com/qgis/QGIS/issues/51501) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| QGIS 3.26 ulega awarii podczas wykonywania operacji \"podziel linią\". | [#50948](https://github.com/qgis/QGIS/issues/50948) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Nie można podzielić geometrii liniowej w wierzchołku, jeśli geometria ma wymiar Z | [#49403](https://github.com/qgis/QGIS/issues/49403) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Obecna implementacja wklejania stylu do wielu warstw nie działa przy użyciu polecenia menu \"Warstwa / Wklej styl\". | [#25214](https://github.com/qgis/QGIS/issues/25214) | [PR #51799](https://github.com/qgis/QGIS/pull/51799) |  |
| Kopiuj atrybut / Kopiuj atrybuty obiektu nie zwraca wartości, jeśli jest ona identyfikatorem URI | [#26899](https://github.com/qgis/QGIS/issues/26899) | [PR #51803](https://github.com/qgis/QGIS/pull/51803) |  |
| Narzędzie podziału próbuje dokonać podziału nawet bez zdigitalizowanych punktów | nie zgłoszono | [PR #51831](https://github.com/qgis/QGIS/pull/51831) | [PR #51955](https://github.com/qgis/QGIS/pull/51955) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Naprawa użycia warstwy symbolu linii interpolowanej do obrysów poligonów | Nie zgłoszono | [PR #52030](https://github.com/qgis/QGIS/pull/52030) | [PR #52032](https://github.com/qgis/QGIS/pull/52032) |
| \[przetwarzanie\] Nie zgłaszaj nieprzechwyconych wyjątków podczas próby generowania poleceń GDAL dla nieprawidłowych warstw | [#51958](https://github.com/qgis/QGIS/issues/51958) | [PR #51994](https://github.com/qgis/QGIS/pull/51994) | [PR #52001](https://github.com/qgis/QGIS/pull/52001) |
| Nie używaj notacji naukowej podczas generowania polecenia gdal_translate w narzędziu Georeferencja | [#51813](https://github.com/qgis/QGIS/issues/51813) | [PR #51993](https://github.com/qgis/QGIS/pull/51993) | [PR #52071](https://github.com/qgis/QGIS/pull/52071) |
| Natychmiast stosuj zmiany dokładności i przyrostka etykiet palety kolorów, gdy zaznaczona jest opcja automatycznego stosowania | Nie zgłoszono | [PR #51989](https://github.com/qgis/QGIS/pull/51989) | Niewskazane |
| \[przetwarzanie\] Napraw błąd wywołujący wyjątek podczas ustawiania plików wyjściowych w przetwarzaniu wsadowym po usunięciu wierszy | [#51664](https://github.com/qgis/QGIS/issues/51664) | [PR #51988](https://github.com/qgis/QGIS/pull/51988) | [PR #51998](https://github.com/qgis/QGIS/pull/51998) |
| \[przetwarzanie\] Poprawnie obsługuj algorytmy bez ustawionego dostawcy | [#51971](https://github.com/qgis/QGIS/issues/51971) | [PR #51985](https://github.com/qgis/QGIS/pull/51985) | [PR #51999](https://github.com/qgis/QGIS/pull/51999) |
| Wartości z równe Nan nie powinny być przycinane z renderowanych geometrii | [#51796](https://github.com/qgis/QGIS/issues/51796) | [PR #51984](https://github.com/qgis/QGIS/pull/51984) | [PR #51996](https://github.com/qgis/QGIS/pull/51996) |
| Nie próbuj pobierać lokalnie całego pliku COG w celu określenia ustawień otwierania | Nie zgłoszono | [PR #51982](https://github.com/qgis/QGIS/pull/51982) | Niewskazane |
| Napraw utratę pierwszego koloru warstw symbolu rozbłysku linii w interfejsie graficznym | [#51942](https://github.com/qgis/QGIS/issues/51942) | [PR #51952](https://github.com/qgis/QGIS/pull/51952) | [PR #51968](https://github.com/qgis/QGIS/pull/51968) |
| Napraw nieefektywną iterację po obiektach wektorowych, gdy żadna reguła renderowania opartego na regułach nie pasuje do bieżącej skali mapy | Nie zgłoszono | [PR #51904](https://github.com/qgis/QGIS/pull/51904) | Niewskazane |
| Naprawiono logikę wyzwalania pełnego resetu modelu w tabeli atrybutów po zmianie atrybutów | Nie zgłoszono | [PR #51890](https://github.com/qgis/QGIS/pull/51890) | [PR #51892](https://github.com/qgis/QGIS/pull/51892) |
| Naprawiono rozmieszczanie etykiet wzdłuż obwodu przy włączonym formatowaniu HTML | [#51829](https://github.com/qgis/QGIS/issues/51829) | [PR #51840](https://github.com/qgis/QGIS/pull/51840) | [PR #51868](https://github.com/qgis/QGIS/pull/51868) |
| Naprawiono błąd powodujący utratę danych w dodatkowych kolumnach geometrii podczas wyświetlania w formularzu atrybutów | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51863](https://github.com/qgis/QGIS/pull/51863) | Niewskazane |
| Naprawiono błąd powodujący utratę danych podczas używania warstw z dodatkowymi kolumnami geometrii w narzędziach przetwarzania | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51846](https://github.com/qgis/QGIS/pull/51846) | Niewskazane |
| Poprawnie obsługuj konwersję wartości geometrii w polach geometrii | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51845](https://github.com/qgis/QGIS/pull/51845) | [PR #51859](https://github.com/qgis/QGIS/pull/51859) |
| Wyświetlaj ikonę dla pól geometrii | Nie zgłoszono | [PR #51844](https://github.com/qgis/QGIS/pull/51844) | Niewskazane |
| Napraw nieprawidłowe wyświetlanie pól geometrii jako typu \"zakres\" na liście pól | Nie zgłoszono | [PR #51842](https://github.com/qgis/QGIS/pull/51842) | [PR #51860](https://github.com/qgis/QGIS/pull/51860) |
| Zapewnij dostępność prawidłowego układu współrzędnych QgsMapCanvas dla slotów połączonych z sygnałem extentsChanged po zmianie układu współrzędnych widoku mapy | [#51833](https://github.com/qgis/QGIS/issues/51833) | [PR #51841](https://github.com/qgis/QGIS/pull/51841) | [PR #51873](https://github.com/qgis/QGIS/pull/51873) |
| Naprawa działania funkcji array_remove_all podczas usuwania wartości null z tablicy | [#51820](https://github.com/qgis/QGIS/issues/51820) | [PR #51838](https://github.com/qgis/QGIS/pull/51838) | [PR #51869](https://github.com/qgis/QGIS/pull/51869) |
| Zastosowanie lepszego sposobu aktualizacji zapytań warstw wirtualnych, który nie powoduje utraty wszystkich właściwości warstwy | [#51118](https://github.com/qgis/QGIS/issues/51118) | [PR #51780](https://github.com/qgis/QGIS/pull/51780) | [PR #51872](https://github.com/qgis/QGIS/pull/51872) |
| \[układy\] Zastosowanie estetyczniejszego formatowania liczb w dynamicznych etykietach skali mapy | [#51764](https://github.com/qgis/QGIS/issues/51764) | [PR #51768](https://github.com/qgis/QGIS/pull/51768) | Niemożliwe |
| Przywrócenie możliwości pomijania separatorów grup cyfr przez format_number | Nie zgłoszono | [PR #51761](https://github.com/qgis/QGIS/pull/51761) | [PR #51763](https://github.com/qgis/QGIS/pull/51763) |
| Zapamiętywanie stanu zwinięcia ramki grupującej ustawienia mechanizmu renderującego warstwy wektorowej | Nie zgłoszono | [PR #51719](https://github.com/qgis/QGIS/pull/51719) | Niewskazane |
| Zapewnienie, że po wyłączeniu renderowania warstw jako grupy warstwy potomne nie używają trybów mieszania z przycinaniem | [#51358](https://github.com/qgis/QGIS/issues/51358) | [PR #51707](https://github.com/qgis/QGIS/pull/51707) | Zbyt daleko idące zmiany |
| Naprawa nieprawidłowej georeferencji obrazów | [#51699](https://github.com/qgis/QGIS/issues/51699) | [PR #51705](https://github.com/qgis/QGIS/pull/51705) | [PR #51736](https://github.com/qgis/QGIS/pull/51736) |
| Naprawa awarii podczas wyświetlania podpowiedzi dla nieprawidłowych warstw | Nie zgłoszono | [PR #51703](https://github.com/qgis/QGIS/pull/51703) | [PR #51708](https://github.com/qgis/QGIS/pull/51708) |
| Naprawa niewyświetlania się podpowiedzi na mapie dla warstw wektorowych, w których nie jest używana opcja podpowiedzi HTML | Nie zgłoszono | [PR #51702](https://github.com/qgis/QGIS/pull/51702) | Nie dotyczy |
| Naprawiono tworzenie plików GeoPDF z wyeksportowanymi motywami zawierającymi ukośniki | [#51480](https://github.com/qgis/QGIS/issues/51480) | [PR #51633](https://github.com/qgis/QGIS/pull/51633) | [PR #51677](https://github.com/qgis/QGIS/pull/51677) |
| Pomijanie ponownego testu widoczności symboli legendy po zmianach w legendzie, które nie wpływają na symbole legendy widoczne na mapie | [#51455](https://github.com/qgis/QGIS/issues/51455) | [Propozycja zmian #51681](https://github.com/qgis/QGIS/pull/51681) | [Propozycja zmian #51738](https://github.com/qgis/QGIS/pull/51738) |
| Optymalizacja obliczeń przy filtrowaniu legendy według mapy/wyrażenia | [#51233](https://github.com/qgis/QGIS/issues/51233) | [Propozycja zmian #51675](https://github.com/qgis/QGIS/pull/51675) | Zbyt ryzykowne |
| \[Georeferencja\] Naprawiono ostrzeżenie o braku nazwy pliku wyjściowego, które nie zawsze się wyświetlało | Nie zgłoszono | [Propozycja zmian #51673](https://github.com/qgis/QGIS/pull/51673) | [Propozycja zmian #51739](https://github.com/qgis/QGIS/pull/51739) |
| Zapewnienie, że użycie zmiennych \@geometry/@feature powoduje pobieranie geometrii podczas obliczania wyrażenia | [#50791](https://github.com/qgis/QGIS/issues/50791) | [PR #51655](https://github.com/qgis/QGIS/pull/51655) | [PR #51678](https://github.com/qgis/QGIS/pull/51678) |
| Naprawiono generowanie przekrojów wysokościowych z rastra dla linii idealnie poziomych/pionowych | [#51196](https://github.com/qgis/QGIS/issues/51196) | [PR #51637](https://github.com/qgis/QGIS/pull/51637) | [PR #52072](https://github.com/qgis/QGIS/pull/52072) |
| Zastosowano kodowanie procentowe wartości tekstowych podczas tworzenia/aktualizowania pól w usługach obiektowych ArcGIS | [#51509](https://github.com/qgis/QGIS/issues/51509) | [PR #51636](https://github.com/qgis/QGIS/pull/51636) | [PR #51654](https://github.com/qgis/QGIS/pull/51654) |
| Naprawiono błąd powodujący przesunięcie kolumn o jedną pozycję podczas przeciągania i upuszczania do GDB | [#51435](https://github.com/qgis/QGIS/issues/51435) | [PR #51634](https://github.com/qgis/QGIS/pull/51634) | [PR #51969](https://github.com/qgis/QGIS/pull/51969) |
| Udostępniono opcję nieregularnych kroków czasowych podczas eksportowania animacji mapy | [#51546](https://github.com/qgis/QGIS/issues/51546) | [PR #51632](https://github.com/qgis/QGIS/pull/51632) | [PR #51638](https://github.com/qgis/QGIS/pull/51638) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)
### Funkcja: Poprawki błędów wprowadzone przez Davida Signera
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Zmiana przeniesiona do wersji 3.28 (GitHub) |
| --- | --- | --- | --- |
| Brak symbolu w legendzie WMS przy symbolizacji \"Metry w skali mapy\" i odwzorowanym układzie współrzędnych | [#50366](https://github.com/qgis/QGIS/issues/50366) | [PR #52015](https://github.com/qgis/QGIS/pull/52015) |  |
| Widok formularza tabeli atrybutów traci indeks po zmianie warstwy, od której zależy | [#43902](https://github.com/qgis/QGIS/issues/43902) | [PR #52046](https://github.com/qgis/QGIS/pull/52046) |  |
| Widok formularza tabeli atrybutów traci indeks po zmianie \"żółtego\" zaznaczenia | nie zgłoszono | [PR #52045](https://github.com/qgis/QGIS/pull/52045) |  |
| Nie można już zaznaczać obiektów w edytorze relacji | nie zgłoszono | [PR #51914](https://github.com/qgis/QGIS/pull/51914) | Nie dotyczy |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [David Signer](https://opengis.ch/)

{{<content-end >}}
