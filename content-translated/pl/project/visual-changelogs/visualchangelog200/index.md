---
HasBanner: false
draft: false
releaseDate: '2013-09-09'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 2.0
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 2.0{#changelog20 }
Data wydania: 2013-09-09

{{<table-of-contents >}}
## Narzędzia analizy
### Funkcja: Panel poleceń przetwarzania
Aby szybko uzyskać dostęp do funkcji geoprzetwarzania, wystarczy uruchomić panel poleceń przetwarzania (Ctrl + Alt + M) i zacząć wpisywać nazwę szukanego narzędzia. Panel wyświetli dostępne opcje i pozwoli je uruchomić. Nie musisz już przeszukiwać menu, by znaleźć narzędzia. Teraz masz je na wyciągnięcie ręki.

![obraz1](images/processing_commander_2.png)
### Funkcja: Ulepszenia wtyczki map cieplnych
We wtyczce map cieplnych wprowadzono liczne ulepszenia i optymalizacje, dzięki którym tworzenie map cieplnych jest znacznie szybsze. Dodatkowo możesz teraz wybrać funkcję jądra używaną do tworzenia mapy cieplnej.

![obraz2](images/Selection_027.png)
### Funkcja: Obsługa przetwarzania
Projekt SEXTANTE został przeniesiony do QGIS i włączony do jego podstawowych funkcji. SEXTANTE zmienił nazwę na \'Przetwarzanie\' i wprowadza w QGIS nowe menu, z którego można uzyskać dostęp do bogatego zestawu narzędzi analizy przestrzennej. Panel narzędzi przetwarzania oferuje niezwykle bogate możliwości - z API do programowania w Pythonie, które pozwala łatwo dodawać nowe narzędzia, oraz mechanizmami integracji zapewniającymi dostęp do możliwości analitycznych wielu popularnych narzędzi o otwartym kodzie źródłowym, takich jak GRASS, OTB, SAGA itd.

![obraz3](images/Selection_028.png)
### Funkcja: Modelarz przetwarzania
Jedną ze świetnych funkcji nowego środowiska przetwarzania jest możliwość graficznego łączenia narzędzi. Za pomocą **Modelarza przetwarzania** możesz budować złożone analizy z szeregu małych modułów, z których każdy służy jednemu celowi. Możesz zapisywać te modele, a następnie wykorzystywać je jako elementy składowe jeszcze bardziej złożonych modeli. Ogromne możliwości zintegrowane bezpośrednio z QGIS i bardzo łatwe w użyciu!

![obraz4](images/Processing_modeler_029.png)
## Opcje projektu i programu
### Funkcja: Określanie domyślnego projektu startowego i szablonów projektów
W QGIS 2.0 możesz określić, co program ma robić przy uruchamianiu: `New Project` (dotychczasowe zachowanie, uruchamianie z pustym projektem), `Most recent` (przy uruchamianiu QGIS wczyta ostatni projekt, nad którym pracowano), `Specific` (przy uruchamianiu QGIS zawsze wczyta określony projekt). Możesz wskazać katalog szablonów projektów, aby określić, gdzie mają być przechowywane projekty służące jako szablony. Każdy projekt zapisany w tym katalogu będzie dostępny jako szablon po wybraniu z menu `Project --> New from template`.

![obraz5](images/Screen_Shot_2013-09-12_at_11.23.02_PM.png)
### Funkcja: Systemowe zmienne środowiskowe
Bieżące systemowe zmienne środowiskowe można teraz przeglądać, a wiele z nich także konfigurować w oknie dialogowym ustawień aplikacji. Jest to przydatne na platformach takich jak Mac, gdzie aplikacja z interfejsem graficznym nie zawsze dziedziczy środowisko powłoki użytkownika. Przydaje się również do ustawiania i przeglądania zmiennych środowiskowych dla zewnętrznych zestawów narzędzi obsługiwanych przez panel narzędzi przetwarzania, np. SAGA, GRASS, oraz do włączania komunikatów diagnostycznych dla określonych sekcji kodu źródłowego.

![obraz6](images/changelog-2.0_sys-env-options.png)
### Funkcja: Skale powiększenia zdefiniowane przez użytkownika
Można teraz skonfigurować listę skal powiększenia dla aplikacji i opcjonalnie zastąpić ją osobną listą dla każdego projektu. Lista pojawi się w rozwijanym polu kombi `Scale` na pasku stanu okna głównego, zapewniając szybki dostęp do znanych skal, co ułatwia przeglądanie bieżących źródeł danych i pracę z nimi. Zdefiniowane skale można wyeksportować do pliku XML, który można zaimportować do innych projektów lub innej aplikacji QGIS.

![obraz7](images/changelog-2.0_predefined-scales.png)
## Przeglądarka
### Funkcja: Ulepszenia panelu przeglądarki w aplikacji
- Katalogi można filtrować za pomocą symboli wieloznacznych lub wyrażeń regularnych
- Nowa pozycja `Project home` (katalog nadrzędny bieżącego projektu)
- Wyświetl `Properties` wybranego katalogu w oknie dialogowym
- Wybierz katalogi do skanowania w trybie `Fast scan`
- Wybierz opcję `Add a directory`, aby dodać katalog bezpośrednio do `Favourites` za pomocą okna dialogowego przeglądania systemu plików
- Nowy katalog `/Volumes` na komputerach Mac (ukryty katalog umożliwiający dostęp do dysków zewnętrznych)
- Nowa grupa `OWS` (zbiór dostępnych połączeń z serwerami map)
- Otwórz drugą przeglądarkę (`View -> Panels -> Browser (2)`), aby przeciągać i upuszczać elementy między panelami przeglądarki
- Ikony są teraz sortowane według typu grupy elementów (system plików, bazy danych, serwery map)
- Okno `Properties` warstwy ma teraz lepszy układ elementów

![obraz8](images/changelog-2.0_browser.png)
## Źródła danych
### Nowość: gruntowna przebudowa dostawcy danych rastrowych
System dostawców danych rastrowych został całkowicie przebudowany. Jedną z najlepszych nowych funkcji, które powstały w wyniku tych prac, jest możliwość zapisania dowolnej warstwy rastrowej jako nowej warstwy za pomocą polecenia \'Warstwa -\> Zapisz jako\...\'. Podczas zapisu możesz przyciąć warstwę, wykonać resampling i przekształcić ją do nowego układu współrzędnych. Możesz również zapisać warstwę rastrową jako wyrenderowany obraz, więc jeśli na przykład masz raster z pojedynczym kanałem, do którego zastosowano paletę kolorów, możesz zapisać wyrenderowaną warstwę jako warstwę RGB z georeferencją.

![obraz9](images/Selection_017.png)
### Nowość: obsługa Oracle Spatial
QGIS 2.0 obsługuje teraz Oracle Spatial.

![obraz10](images/oracle.png)
### Nowość: dodano dostawcę usługi Web Coverage Service
QGIS zapewnia teraz natywną obsługę warstw usługi Web Coverage Service - proces dodawania WCS jest podobny do dodawania warstwy WMS lub WFS.
### Nowość: domyślne skumulowane odcięcie 2% dla rastrów
Wiele produktów rastrowych zawiera dużą liczbę elementów odstających, przez co obrazy wyglądają na wyblakłe. QGIS 2.0 wprowadza znacznie dokładniejszą kontrolę nad renderowaniem rastrów, w tym domyślne stosowanie skumulowanego odcięcia w zakresie 2% - 98% przy określaniu przestrzeni barw obrazu. Poniższy obraz przedstawia porównanie renderowania tego samego obrazu przy ustawieniach domyślnych w QGIS 1.8 (po lewej) i QGIS 2.0 (po prawej).

![obraz11](images/Selection_023.png)
### Nowość: Format wyników identyfikacji WMS
Można teraz wybrać format wyników narzędzia identyfikacji dla warstw WMS, jeśli serwer obsługuje wiele znanych formatów. Obsługiwane formaty to HTML, obiekty (GML) i zwykły tekst. Po wybraniu formatu obiektów (GML) wynik ma taką samą postać jak dla warstw wektorowych, geometrię można podświetlić, a obiekt wraz z atrybutami i geometrią można skopiować do schowka i wkleić do innej warstwy.

![obraz12](images/wms-identify.png)
### Nowość: Obsługa WMTS
Klient WMS w QGIS obsługuje teraz WMTS (Web Mapping Tile Service), w tym wybór podzbiorów danych, takich jak przekroje czasowe. Podczas dodawania warstwy WMS z serwera zgodnego ze standardem pojawi się prośba o wybranie przekroju czasowego do wyświetlenia.

![obraz13](images/Selection_035.png)
## General
### Nowość: Quantum GIS nosi teraz wyłącznie nazwę \'QGIS\'
Słowo \'Quantum\' w nazwie \'Quantum GIS\' nigdy nie miało żadnego szczególnego znaczenia, a używanie dwóch nazw naszego projektu, `Quantum GIS` i `QGIS`, powodowało pewne zamieszanie. Porządkujemy nasz projekt i w ramach tego procesu oficjalnie rezygnujemy z używania słowa `Quantum` — odtąd będziemy znani wyłącznie jako `QGIS` (zapisywane w całości wielkimi literami). Będziemy odpowiednio aktualizować cały nasz kod i materiały promocyjne.

![obraz14](images/qgis.png)
## Etykietowanie
### Nowość: Nowy system etykietowania
System etykietowania został całkowicie przebudowany — zawiera teraz wiele nowych funkcji, takich jak cienie, \'tarcze numerów dróg\', znacznie więcej ustawień powiązanych z danymi oraz różne usprawnienia wydajności. Stopniowo wycofujemy system \'starych etykiet\'. Choć ta funkcja jest nadal dostępna w tym wydaniu, należy się spodziewać, że zniknie w jednym z kolejnych wydań.

![obraz15](images/Layer_labeling_settings_003_1.png)
### Funkcja: Właściwości etykiet oparte na wyrażeniach
Pełnię możliwości standardowych wyrażeń używanych w etykietach i regułach można teraz wykorzystać do określania właściwości etykiet. Niemal każdą właściwość można zdefiniować za pomocą wyrażenia lub wartości pola, co daje większą kontrolę nad wynikowym wyglądem etykiet. Wyrażenia mogą odwoływać się do pola (np. ustawiać rozmiar czcionki na wartość pola \'font\') lub zawierać bardziej złożoną logikę.

Przykłady właściwości, które można powiązać z danymi:
- Czcionka
- Rozmiar
- Styl
- Rozmiar bufora

![obraz16](images/2013-09-05_09_44_59-qgis-dev-bin.png)
### Funkcja: Starszy mechanizm etykietowania uznany za niezalecany
Korzystanie ze starszego mechanizmu etykietowania, dostępnego w QGIS \<= 1.8, jest teraz odradzane (tj. mechanizm uznano za niezalecany), ale nie został on usunięty. Ma to umożliwić użytkownikom przeniesienie istniejących projektów ze starego mechanizmu etykietowania na nowy.

Podczas pracy ze starszym mechanizmem w QGIS 2.0 obowiązują następujące wytyczne:
- Zakładka niezalecanego mechanizmu etykietowania jest usuwana z okna dialogowego właściwości warstwy wektorowej w nowych projektach oraz otwieranych starszych projektach, które nie korzystają z tego mechanizmu etykietowania.
- Zakładka niezalecanego mechanizmu pozostaje aktywna w otwieranych starszych projektach, jeśli korzysta z niego dowolna warstwa, i nie znika nawet po zapisaniu projektu, w którym żadna warstwa nie ma już włączonego starszego mechanizmu etykietowania.

Zakładkę niezalecanego mechanizmu etykietowania można włączyć lub wyłączyć w bieżącym projekcie za pomocą poleceń konsoli Pythona, np.:

    >>> QgsProject.instance().writeEntry('DeprecatedLabels', '/Enabled', True | False)
    # or
    >>> QgsProject.instance().removeEntry('DeprecatedLabels', '/')
    
**UWAGA**: Istnieje *bardzo duże prawdopodobieństwo*, że niezalecany mechanizm etykietowania zostanie całkowicie usunięty przed następnym stabilnym wydaniem QGIS. Prosimy o przeniesienie starszych projektów na nowy mechanizm.

![obraz17](images/changelog-2.0_labels-deprecated.png)
## Legenda warstwy
### Funkcja: Wizualne wskaźniki i ustawienia legendy
- Łączna liczba obiektów w warstwie oraz liczba obiektów dla poszczególnych symboli
- Warstwy wektorowe w trybie edycji mają teraz czerwony ołówek wskazujący niezatwierdzone (niezapisane) zmiany
- Aktywna warstwa jest teraz podkreślona, aby można było ją rozpoznać przy zaznaczeniu wielu warstw lub braku zaznaczenia
- Kliknięcie w pustym obszarze poza elementami listy usuwa teraz zaznaczenie
- `Right-clicks` są teraz traktowane jak `left-clicks` przed wyświetleniem menu kontekstowego, dzięki czemu wystarczy jedno kliknięcie zamiast dwóch
- Grupy i warstwy można opcjonalnie wyświetlać pogrubioną czcionką
- Można teraz wyłączyć ikony podglądu generowane dla warstw rastrowych w projektach, w których takie renderowanie może być powolne

![obraz18](images/changelog-2.0_visual-options.png)
### Funkcja: Duplikowanie istniejącej warstwy mapy
Duplikuj zaznaczone warstwy wektorowe i rastrowe w legendzie warstw mapy. Działa to podobnie do ponownego zaimportowania tego samego źródła danych jako osobnej warstwy, a następnie skopiowania i wklejenia atrybutów stylu i symbolizacji.

![obraz19](images/changelog-2.0_dup-layer_1.png)
### Funkcja: Polecenia przełączania trybu edycji wielu warstw
Użytkownik może teraz zaznaczyć wiele warstw w legendzie i, jeśli wśród nich są warstwy wektorowe w trybie edycji, zapisać, wycofać lub anulować bieżące, niezatwierdzone zmiany. Może też zastosować te działania do wszystkich warstw, niezależnie od zaznaczenia.

![obraz20](images/changelog-2.0_current-edits.png)
## Wydruki map
### Funkcja: Elementy HTML na mapie
Możesz teraz umieszczać elementy HTML na mapie.

![obraz21](images/Composer_1_006.png)
### Funkcja: Obsługa wielu stron
Jedno okno kompozytora wydruków może teraz zawierać więcej niż jedną stronę.

![obraz22](images/2013-09-08_22_31_33-Composer_1.png)
### Funkcja: Wyrażenia w etykietach kompozytora wydruków
W wersji 1.8 element etykiety w kompozytorze wydruków miał dość ograniczone możliwości i pozwalał używać tylko jednego tokenu \$CURRENT_DATE. W wersji 2.0 dodano pełną obsługę wyrażeń, co daje większe możliwości i kontrolę nad ostateczną postacią etykiet.

Etykieta z wyrażeniem takim jak:

    This was printed on: [% format_date( $now, 'dd.MM.yyyy')%]
    
zostanie przetworzona podczas drukowania (i wyświetlania), dając wynik:

    This was printed on: 06.09.2013
    
Po włączeniu generowania atlasu w wyrażeniach będą również dostępne wartości atrybutów aktualnie aktywnych obiektów, co pozwoli na przykład uzyskać:

    Asset ID [% "ID" %] and the Tree Type is [% "TreeType" %]
    
![obraz23](images/2013-09-06_09_53_30-Composer_1.png)
### Funkcja: Automatyczne linie przyciągania
Staranne wyrównanie elementów mapy ma kluczowe znaczenie dla estetyki map drukowanych. Dodano automatyczne linie przyciągania, które ułatwiają wyrównywanie obiektów w kompozytorze wydruków — wystarczy przeciągnąć jeden obiekt w pobliże drugiego.

![obraz24](images/2013-09-05_10_05_01-Composer_1.png)
### Funkcja: Ręczne linie przyciągania
Czasami trzeba wyrównać obiekty w kompozytorze wydruków w określonej odległości. Nowa funkcja ręcznych linii przyciągania pozwala dodawać je samodzielnie i lepiej wyrównywać obiekty względem wspólnej linii. Aby dodać nową prowadnicę, wystarczy przeciągnąć ją z górnej lub bocznej linijki.

![obraz25](images/2013-09-05_10_09_41-Composer_1.png)
### Funkcja: Generowanie serii map
Czy trzeba Ci było kiedyś wygenerować serię map? Oczywiście, że tak. Kompozytor wydruków ma teraz wbudowaną możliwość generowania serii map za pomocą funkcji atlasu. Warstwy pokrycia mogą być punktowe, liniowe lub poligonowe, a dane atrybutowe bieżącego obiektu są dostępne w etykietach, co pozwala podmieniać wartości w locie.

![obraz26](images/Picture1.png)
### Funkcja: Automatyczna obsługa mapy przeglądowej w ramce mapy
Chcesz pokazać bieżący obszar głównej ramki mapy w mniejszym oknie mapy przeglądowej? Teraz możesz. Ramka mapy może teraz pokazywać zasięgi innych ramek i aktualizuje się po ich przesunięciu. W połączeniu z funkcją generowania atlasu, wbudowaną teraz w kompozytor wydruków, pozwala to tworzyć efektowne mapy. Ramka mapy przeglądowej korzysta z tych samych ustawień stylu co zwykły obiekt poligonowy na mapie, więc nic nie ogranicza twojej kreatywności.

![obraz27](images/Picture1_1.png)
### Funkcja: Mieszanie warstw
Mieszanie warstw pozwala łączyć je na nowe, ciekawe sposoby. W starszych wersjach można było jedynie nadać warstwie przezroczystość, a teraz masz do wyboru znacznie bardziej zaawansowane ustawienia, takie jak \"mnóż\", \"tylko przyciemniaj\" i wiele innych.

Mieszania można używać zarówno w zwykłym widoku mapy, jak i w kompozytorze wydruków. Krótki poradnik pokazujący, jak używać mieszania w kompozytorze wydruków, aby w pełni wykorzystać obrazy tła, znajdziesz w artykule [\"Projektowanie map w stylu vintage w QGIS\"](http://anitagraser.com/2013/07/29/vintage-map-design-using-qgis/).

![obraz28](images/printcomposer_blending_1.png)
### Funkcja: Obsługa etykiet HTML
Do elementu etykiety w kompozytorze wydruków dodano obsługę HTML, aby dać ci jeszcze większą kontrolę nad ostatecznym wyglądem map. Etykiety HTML w pełni obsługują arkusze stylów CSS, HTML, a nawet JavaScript, jeśli masz ochotę z niego skorzystać.

![obraz29](images/html.png)
### Funkcja: Wielokolumnowa legenda w kompozytorze wydruków
Legenda kompozycji wydruku obsługuje teraz wiele kolumn. Podział pojedynczej warstwy z wieloma klasami na kilka kolumn jest opcjonalny. Warstwy z pojedynczym symbolem są teraz domyślnie dodawane jako pozycje jednowierszowe. Tytułowi warstwy lub grupy można przypisać jeden z trzech stylów: Grupa, Podgrupa lub Ukryty. Style tytułów umożliwiają dowolne wizualne grupowanie pozycji. Na przykład warstwa z pojedynczym symbolem może być wyświetlana jako pozycja jednowierszowa lub z tytułem warstwy (jak w wersji 1.8), symbole z kilku kolejnych warstw można połączyć w jedną grupę (ukrywając tytuły) itd. Do etykiet można dodać liczbę obiektów.

![obraz30](images/multicolumn-legend.png)
### Nowość: Zmiany w zarządzaniu kompozycjami wydruku
W zarządzaniu kompozycjami wydruku wprowadzono następujące ulepszenia:
- Nazwę kompozycji wydruku można teraz określić podczas jej tworzenia, opcjonalnie wykorzystując nazwy innych kompozycji jako punkt wyjścia
- Kompozycje wydruku można teraz powielać
- Opcja `New from Template` z wybraną pozycją `Specific` (w menedżerze kompozycji wydruku) tworzy kompozycję na podstawie szablonu znajdującego się w dowolnym miejscu w systemie plików
- Projekt nadrzędny można teraz zapisać bezpośrednio z obszaru roboczego kompozycji wydruku
- Wszystkie działania związane z zarządzaniem kompozycjami wydruku są teraz dostępne bezpośrednio z obszaru roboczego kompozycji

![obraz31](images/changelog-2.0_composer-mngmnt.png)
## Wtyczki
### Nowość: Przebudowany menedżer wtyczek
W QGIS 1.x zarządzanie wtyczkami było nieco mylące ze względu na dwa interfejsy — jeden do zarządzania już zainstalowanymi wtyczkami, a drugi do pobierania wtyczek Pythona z jedynego repozytorium wtyczek. W QGIS 2.0 wprowadzamy **nowy, ujednolicony menedżer wtyczek**, który pozwala *w jednym miejscu* pobierać, włączać i wyłączać wtyczki oraz ogólnie nimi zarządzać. A do tego interfejs użytkownika wygląda świetnie, z bocznymi zakładkami i łatwo rozpoznawalnymi ikonami!

![obraz32](images/Plugin_Manager_024.png)
## Programowalność
### Funkcja: Nowa konsola Pythona
Nowa konsola Pythona daje Ci jeszcze większe możliwości. Teraz oferuje automatyczne uzupełnianie, podświetlanie składni i konfigurowalne ustawienia czcionki. Umieszczony z boku edytor kodu ułatwia wprowadzanie większych bloków kodu i umożliwia otwieranie oraz uruchamianie dowolnych plików Pythona w sesji QGIS.

![obraz33](images/pyconsole.png)
### Funkcja: Jeszcze więcej funkcji wyrażeń
Ponieważ silnik wyrażeń jest coraz szerzej wykorzystywany w QGIS, umożliwiając między innymi tworzenie etykiet i symboli opartych na wyrażeniach, do kreatora wyrażeń dodano wiele nowych funkcji. Wszystkie są dostępne w kreatorze wyrażeń. Każda funkcja zawiera obszerną pomoc i wskazówki dotyczące jej użycia, co ułatwia korzystanie z niej.

![obraz34](images/2013-09-06_09_10_49-Expression_based_label.png)
### Funkcja: Własne funkcje wyrażeń
Jeśli w silniku wyrażeń brakuje potrzebnej ci funkcji, nie martw się. Nowe funkcje można dodawać za pomocą wtyczki, korzystając z prostego API Pythona.

![obraz35](images/2013-09-06_09_14_58-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Funkcja: Nowe, przejrzystsze API Pythona
API Pythona zostało przebudowane, aby umożliwić bardziej przejrzyste programowanie, zgodne ze stylem tego języka. API QGIS 2.0 korzysta z SIP V2, co eliminuje nieporęczną logikę toString(), toInt(), niezbędną wcześniej przy pracy z wartościami. Typy są teraz konwertowane na natywne typy Pythona, dzięki czemu korzystanie z API jest znacznie przyjemniejsze. Dostęp do atrybutów odbywa się teraz bezpośrednio w obiekcie przez proste odwołanie do klucza, bez konieczności wyszukiwania indeksów i korzystania z map atrybutów.

    >>> feature['mycolumn'] = 10
    >>> feature['mycolumn']
    10
    
Ulepszono również sposób odczytywania obiektów z warstwy, co umożliwi obsługę wielowątkowości w przyszłych wersjach.

    for feature in layer.getFeatures():
           print feature['mycolumn']
    
![obraz36](images/2013-09-06_09_28_08-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Funkcja: Zgodność kodu z wydaniami 1.x
Ponieważ jest to wydanie główne, jego API nie jest w pełni zgodne z poprzednimi wydaniami 1.x. W większości przypadków dostosowanie kodu powinno być dość proste - na początek możesz skorzystać z [tego przewodnika](https://github.com/qgis/QGIS/wiki/Python_plugin_API_changes_from_18_to_20). Jeśli potrzebujesz dalszej pomocy, skorzystaj z listy dyskusyjnej programistów.

![obraz37](images/Selection_021.png)
### Funkcja: Makra projektu w Pythonie
Moduł Pythona zapisany w pliku project.qgs można wczytać, a jego określone funkcje uruchamiać przy następujących zdarzeniach projektu:
- `openProject()`
- `saveProject()`
- `closeProject()`

To, czy makra są uruchamiane, można skonfigurować w ustawieniach aplikacji.

![obraz38](images/changelog-2.0_project-macros_w-setttings.png)
## Styl
### Funkcja: Właściwości definiowane danymi
Nowe właściwości definiowane danymi pozwalają sterować typem, rozmiarem, kolorem, obrotem i wieloma innymi właściwościami symbolu za pomocą atrybutów obiektu.

![obraz39](images/datadefinedproperties2.png)
### Funkcja: Usprawnione zarządzanie warstwami symbolu
Nowy widok warstw symbolu ma przejrzysty układ drzewa, który umożliwia łatwy i szybki dostęp do wszystkich warstw symbolu.

![obraz40](images/symbollayertree.png)
### Funkcja: Obsługa przezroczystości w definicjach kolorów
W większości miejsc, w których wybierasz kolory, QGIS pozwala teraz określić kanał alfa (który decyduje o stopniu przezroczystości koloru). Pozwala to tworzyć świetnie wyglądające mapy i łatwo ukrywać dane, których nie chcesz pokazywać użytkownikom.

![obraz41](images/Layer_Properties_-_nat_026_1.png)
### Funkcja: Kontrola kolorów warstw rastrowych
QGIS 2.0 pozwala precyzyjnie dostosować wygląd warstw rastrowych do twoich potrzeb. Masz teraz pełną kontrolę nad jasnością, kontrastem i nasyceniem warstw rastrowych. Dostępne są nawet ustawienia umożliwiające wyświetlanie rastrów w skali szarości lub barwienie ich wybranym kolorem.

![obraz42](images/Layer_Properties_-_blue_marble_032.png)
### Funkcja: Kopiowanie symbolizacji między warstwami
Kopiowanie symbolizacji z jednej warstwy do drugiej jest teraz niezwykle proste. Jeśli pracujesz z kilkoma podobnymi warstwami, wystarczy kliknąć jedną warstwę prawym przyciskiem myszy (`right-click`), wybrać `Copy Style` z menu kontekstowego, a następnie kliknąć inną warstwę prawym przyciskiem myszy (`right-click`) i wybrać `Paste-Style`.

![obraz43](images/Selection_034.png)
### Funkcja: Zapisywanie stylów w bazie danych
Jeśli przechowujesz dane wektorowe w bazie danych, możesz teraz zapisywać definicje stylów warstw bezpośrednio w tej bazie. Ułatwia to udostępnianie warstw z przypisanymi stylami w środowisku firmowym lub wieloużytkownikowym.

![obraz44](images/Selection_037.png)
### Funkcja: Obsługa palet kolorów
Palety kolorów są teraz dostępne w wielu miejscach w ustawieniach symbolizacji QGIS, a program zawiera bogaty zestaw palet kolorów, który można rozszerzać. Możesz też projektować własne palety, a wiele motywów [cpt-city](http://soliton.vm.bytemark.co.uk/pub/cpt-city/) jest teraz dostępnych w QGIS \'od razu po instalacji\'. Palety kolorów mają nawet pełną obsługę przezroczystości!

![obraz45](images/Selection_038.png)
### Funkcja: Ustawianie własnych stylów domyślnych dla wszystkich typów warstw
QGIS pozwala teraz określić, jak będą rysowane nowe warstwy, które nie mają zdefiniowanego stylu `.qml`. Możesz też ustawić domyślny poziom przezroczystości nowych warstw oraz określić, czy symbolom mają być przypisywane losowe kolory.

![obraz46](images/Screen_Shot_2013-09-12_at_11.18.52_PM.png)
## Interfejs użytkownika
### Funkcja: Nowy motyw ikon
Zmieniliśmy motyw ikon na \'GIS\', dzięki czemu interfejs użytkownika QGIS jest bardziej spójny i profesjonalny.

![obraz47](images/Selection_001_1.png)
### Funkcja: Boczne zakładki, zwijane grupy
Ujednoliciliśmy układ zakładek i wprowadziliśmy zwijane ramki grup w wielu oknach dialogowych, aby ułatwić poruszanie się po różnych ustawieniach i lepiej wykorzystać miejsce na ekranie.

![obraz48](images/Selection_005.png)
### Funkcja: Dyskretne powiadomienia
Często chcemy Ci coś przekazać, ale nie chcemy przerywać Ci pracy ani przeszkadzać. Dzięki nowemu systemowi powiadomień QGIS może przekazywać ważne informacje za pomocą żółtego paska komunikatów, który pojawia się u góry obszaru mapy, ale nie wymusza reakcji, gdy zajmujesz się czymś innym. Programiści również mogą tworzyć takie powiadomienia (np. z poziomu wtyczki), korzystając z naszego API Pythona.

![obraz49](images/Selection_030.png)
### Funkcja: Własna czcionka aplikacji i arkusz styli Qt
Można teraz ustawić czcionkę systemową używaną w interfejsie użytkownika aplikacji. Każda wtyczka w C++ lub Pythonie, która jest elementem potomnym aplikacji GUI QGIS lub ma skopiowany/zastosowany arkusz styli GUI aplikacji, może dziedziczyć jej styl. Jest to przydatne przy wprowadzaniu poprawek GUI na różnych platformach oraz przy korzystaniu z niestandardowych widżetów Qt QGIS, takich jak `QgsCollapsibleGroupBox`.

Po uruchomieniu aplikacji można uzyskać dostęp do wygenerowanego arkusza styli GUI QGIS dla bieżącej platformy za pomocą (w PyQGIS):

    qgis.utils.iface.mainWindow().styleSheet()
    
![obraz50](images/changelog-2.0_app-font.png)
### Funkcja: Okna dialogowe i przyciski wyboru koloru z podglądem na żywo
Każdy przycisk wyboru koloru w interfejsie został zaktualizowany tak, aby wizualnie wskazywał, czy bieżący kolor ma składową przezroczystości, czyli „alfa”. Nowe przyciski koloru będą teraz zawsze otwierać domyślne okno wyboru koloru systemu operacyjnego. Jeśli użytkownik ma zaznaczone `Use live-updating color chooser dialogs` w `Options -> General -> Application`, każda zmiana w oknie wyboru koloru będzie natychmiast widoczna na przycisku koloru oraz — tam, gdzie ma to zastosowanie — w aktualnie edytowanym elemencie.

![obraz51](images/changelog-2.0_live-color-dlgs.png)
### Funkcja: Adnotacje SVG
W QGIS 2.0 możesz teraz dodawać do mapy adnotacje SVG - przypięte do konkretnego miejsca lub umieszczone w położeniu względnym w obszarze mapy.

![obraz52](images/Screen_Shot_2013-09-14_at_9.39.11_AM.png)
### Funkcja: Kreator formularzy „przeciągnij i upuść”
QGIS 2.0 oferuje świetny nowy system tworzenia formularzy do wprowadzania danych. Za pomocą projektanta formularzy „przeciągnij i upuść” możesz tworzyć eleganckie formularze z zakładkami grupującymi powiązane pola. Teraz znacznie łatwiej możesz kontrolować sposób, w jaki twoi użytkownicy wprowadzają dane.

![obraz53](images/Screen_Shot_2013-09-14_at_2.17.27_PM.png)
### Funkcja: Narzędzie domyślnej akcji
Jeśli korzystasz z akcji warstw wektorowych (niewielkich zadań, które można uruchamiać po kliknięciu obiektu), pokochasz nowe narzędzie akcji na pasku narzędzi. Pozwala ono wybrać aktywną akcję, a następnie klikać obiekty, aby ją wywołać.

![obraz54](images/Screen_Shot_2013-09-14_at_2.27.03_PM.png)

{{<content-end >}}
