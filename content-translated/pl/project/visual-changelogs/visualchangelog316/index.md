---
HasBanner: false
draft: false
releaseDate: '2020-10-23'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 3.16
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 3.16{#changelog316 }
![obraz1](images/projects/dbc0cef663f2f652e0961ac2ed168eb45ed2e182.png)

Data wydania: 2020-10-23

Kolejny wspaniały dzień dla projektu QGIS! Nowe wydanie z długoterminowym wsparciem wprowadza szeroki zakres funkcji zarówno w QGIS Desktop, jak i QGIS Server. Przynosi mnóstwo nowych możliwości tworzenia map 3D, generowanie siatek z innych typów danych, dodatkowe narzędzia analizy przestrzennej oraz ulepszenia symbolizacji i interfejsu użytkownika — to tylko niektóre z nowości! Do stale rozbudowywanego środowiska przetwarzania włączono wiele narzędzi, a przeglądarka QGIS obsługuje teraz zaawansowane funkcje pracy z bazami danych, wcześniej dostępne tylko we wtyczce DB Manager. To kilka ulepszeń wprowadzonych w tym wydaniu, a użytkownicy poprzedniej wersji LTS znajdą ogromną liczbę nowych funkcji dodanych od wersji 3.10. Poniżej z przyjemnością przedstawiamy bardziej szczegółowo kolejne najważniejsze nowości tego wydania.

**Podziękowania**

Serdecznie dziękujemy programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstawać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcecie poświęcić swój czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyjcie na [QGIS.ORG](https://www.qgis.org/) i pomóżcie!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt duże i małe kwoty, można znaleźć na naszej [liście darczyńców](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, szczegóły znajdziesz na naszej [stronie członkostwa wspierającego](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — wszystkim naszym sponsorom bardzo dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania niezależnie od sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## General
### Dodanie ukrytej niespodzianki z grupami użytkowników
Wpisz słowa \"user groups\" w oknie bieżących współrzędnych i zobacz magię w działaniu.

![obraz2](images/entries/079434bceb5004b0ee2c4ad5d62edd1290c28575.webp)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Czas
### Możliwość eksportu klatek animacji czasowej
Umożliwia eksport klatek animacji czasowej do kolejnych obrazów, które można później połączyć w zewnętrznej aplikacji. Użytkownicy mają precyzyjną kontrolę nad rozmiarem obrazu i zasięgiem mapy.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Narzędzia mapy
### Lokalizator „Przejdź do”
Dodaliśmy nowy filtr „Przejdź do” w lokalizatorze.

Wskaźnik „Przejdź do” przyjmuje następujące ciągi znaków:
- Para współrzędnych x i y (oddzielonych przecinkiem lub spacją).
- Adres URL w formacie OSM, Leaflet lub OpenLayers.
- Adres URL Map Google.

Logika obsługi ciągu znaków XY jest następująca:
- Jeśli układ współrzędnych obszaru mapy jest inny niż WGS84:
  - Jeśli współrzędna mieści się w granicach WGS84, dodaj wynik w WGS84 (nadano mu wagę zapewniającą wyższy priorytet niż wynik w układzie współrzędnych obszaru mapy opisany poniżej).
  - Jeśli współrzędna mieści się w granicach układu współrzędnych obszaru mapy, dodaj wynik w tym układzie.
- Jeśli układem współrzędnych obszaru mapy jest WGS84:
  - Jeśli współrzędna mieści się w granicach WGS84, dodaj wynik w WGS84.

![obraz3](images/entries/acb9e856ac744d0e40d8de33c025deb075385856.gif)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Interfejs użytkownika
### Dodanie menu kontekstowego do obszaru mapy
Obszar mapy ma teraz menu kontekstowe otwierane kliknięciem prawym przyciskiem myszy. Domyślnie zawiera ono menu \"Kopiuj współrzędną\", wprowadzone w QGIS 3.14, jednak przewiduje się, że w przyszłości zostanie rozszerzone, aby umożliwić dostęp do znacznie większej liczby funkcji w kontekście przestrzennym.

![obraz4](images/entries/f6e3ce9dca04583c9fa791204fe7e1a3c49c61d0.webp)

Tę funkcję opracował [jakimowb](https://api.github.com/users/jakimowb)
## Styl
### Ulepszenia stylizacji kafelków wektorowych
Wprowadzono liczne ulepszenia edycji złożonych stylów kafelków wektorowych:
- Wyświetlanie podpowiedzi na listach, aby można było zobaczyć pełne reguły filtrowania i nazwy bez zmiany rozmiaru kolumn
- Wyświetlanie bieżącego poziomu powiększenia widoku mapy w widżetach
- Możliwość filtrowania listy stylów przez użytkowników tak, aby wyświetlała tylko te, które są obecnie widoczne
- Ustawianie właściwego poziomu powiększenia widoku mapy podczas edycji symboli, aby podglądy wyrażeń działały prawidłowo

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Możliwość opcjonalnego podania przez użytkowników adresu URL domyślnego stylu w połączeniach z kafelkami wektorowymi
Podczas konfigurowania połączenia ze źródłem kafelków wektorowych dostępna jest nowa opcja wprowadzenia adresu URL konfiguracji stylu MapBox GL JSON. Jeśli podano taki adres, styl ten będzie stosowany za każdym razem, gdy warstwy z tego połączenia zostaną dodane do QGIS.

Działa to również w przypadku połączeń z usługą ArcGIS Vector Tile Service, które będą korzystać z domyślnej konfiguracji stylu określonej w konfiguracji serwera.

![obraz5](images/entries/f93d5dca726eb94be82cc47479424b8fe42f5920.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Możliwość stosowania przesunięcia opartego na danych dla warstw symbolu wypełnienia
Każda warstwa symbolu wypełnienia, która obsługuje przesuwanie poligonów, w tym wypełnienie proste, obrazem rastrowym, gradientem od krawędzi i gradientowe, umożliwia teraz stosowanie przesunięć opartych na danych

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Import stylów MapBox GL JSON dla warstw kafelków wektorowych
Użytkownicy mogą teraz wczytywać pliki konfiguracji stylów MapBox GL JSON podczas importowania plików stylów dla warstw kafelków wektorowych

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Udostępnienie opcji przesuwania wzorów kreskowania linii zwykłej o zadaną wartość
Umożliwia dostosowanie rozmieszczenia kresek i przerw w linii tak, aby lepiej uwzględniało jej narożniki (można to również potencjalnie wykorzystać do \"wyrównania\" sąsiadujących obramowań ze wzorem kreskowania).

Przesunięcie można ustawić w różnych jednostkach, w tym w jednostkach mapy, a także określić na podstawie danych.

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodanie ustawień umożliwiających dynamiczne dostosowywanie wzoru kreskowania w warstwach symbolu linii zwykłej
Dodano ustawienia umożliwiające dostosowywanie wzorów kreskowania, aby zapewnić większą kontrolę nad jakością renderowania symboli liniowych. Ustawienia te obejmują:
- Wyrównaj wzór kreskowania do długości linii: Po zaznaczeniu tej opcji długości elementów wzoru kreskowania zostaną nieznacznie dostosowane, aby renderowana linia kończyła się pełną kreską zamiast przerwą lub fragmentem kreski.
- Dostosuj wzór kreskowania w ostrych narożnikach: Po zaznaczeniu tej opcji rozmieszczenie wzoru kreskowania jest dynamicznie dostosowywane tak, aby ostre narożniki były przedstawiane jako pełne kreski przechodzące przez narożnik i biegnące po obu jego stronach. Ma to na celu lepsze odwzorowanie geometrii podczas renderowania linii kreskowanych, zwłaszcza linii o poszarpanym przebiegu.

Poniższe obrazy ilustrują działanie zmiany \"Wyrównaj wzór kreskowania do długości linii\". Żółte linie wskazują rzeczywiste położenie początku i końca symbolizowanych obiektów liniowych.

Przed:

![obraz6](images/entries/87635346-39f11c00-c782-11ea-88bc-369866d7f57a.webp)

Po:

![obraz7](images/entries/87635368-44131a80-c782-11ea-95d9-07fb7d00ffcf.webp)

![obraz8](images/entries/e1a4d82c248cdd0f04f236443897178c12574885.gif)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Zarządzaj symbolami 3D za pomocą menedżera stylów
Dodano możliwość zarządzania symbolami 3D za pomocą menedżera stylów QGIS, w tym importowania i eksportowania bibliotek symboli 3D. Uzupełnia to niedawne prace nad pełną abstrakcją symboli 3D i procedur obsługi ich widżetów.

Niestety dla symboli 3D w bibliotece nie są generowane miniaturki i na razie wszystkie symbole 3D mają tę samą ogólną ikonę. Generowanie miniaturek nie jest prostym zadaniem, więc na razie odłożono je na później.

Ta funkcja rozwiązuje problem opisany w zgłoszeniu [31479](https://github.com/qgis/QGIS/issues/31479).

![obraz9](images/entries/7e4ee802abba7dfd7ec61cdd8b3db333b7a30fae.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Etykietowanie
### Dodaj opcję umożliwiającą użytkownikom kontrolowanie rozmieszczenia etykiet wzdłuż obiektów liniowych
Nowa sekcja \"Zakotwiczenie etykiet\" w ustawieniach rozmieszczenia etykiet wzdłuż linii pozwala użytkownikom określić, czy etykiety mają być umieszczane na środku, na początku czy na końcu linii. Ponadto umożliwia przesunięcie tych pozycji (o procent długości obiektu), które można określić statycznie lub za pomocą definicji opartej na danych.

![obraz10](images/entries/f5cc643fc4eafe75053c134b245e91d2e72e33d0.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Kontrola punktu zaczepienia etykiet linii
Udostępniono nową opcję, która pozwala użytkownikom określić, czy punkt zaczepienia przy etykietowaniu obiektów liniowych jest wskazówką, czy ścisłym wymogiem. Wynikające z tego zmiany zachowania obejmują:
- Ściśle: Etykiety są umieszczane wyłącznie dokładnie w punkcie zaczepienia etykiety i żadne położenia zastępcze nie są dozwolone.
- Wskazówka: Punkt zaczepienia etykiety jest traktowany jako wskazówka dotycząca preferowanego położenia etykiety, ale dozwolone są też inne położenia w pobliżu punktu zaczepienia.

![obraz11](images/entries/a6c67225ee3b55a021a395ffbf58bd05352ef6fb.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Kartodiagram
### Renderowanie osi skumulowanego diagramu słupkowego
Dodano obsługę renderowania osi na skumulowanych diagramach słupkowych, jeśli oś została ustawiona. Implementacja opiera się na renderowaniu osi histogramu.

Wartości ujemne nie są poprawnie obsługiwane przez skumulowane diagramy słupkowe, niezależnie od tego, czy oś jest wyświetlana.

Rozwiązuje [zgłoszenie 34915](https://github.com/qgis/QGIS/issues/34915)

![obraz12](images/entries/09739c5bed021a99baec41c98b87f5335a4bf8ec.webp)

Tę funkcję opracował [Dan Minor](https://api.github.com/users/dminor)
## Siatka
### Zestawy danych siatki w pamięci z możliwością trwałego zapisu
Ta funkcja wprowadza możliwość tworzenia w pamięci grup zestawów danych dla warstw siatkowych. Te grupy zestawów danych są tymczasowe i nie są zachowywane po zamknięciu projektu.

Do kalkulatora siatki dodano nową opcję umożliwiającą tworzenie w pamięci grup zestawów danych.

Funkcja ta umożliwia również usuwanie tych grup zestawów danych przechowywanych w pamięci lub zapisywanie ich do pliku przy użyciu wskazanego sterownika.

![obraz13](images/entries/85622744-4d9edc00-b635-11ea-91db-a02fa28e6bea.gif)

![obraz14](images/entries/b27519025102be3b07fc8241f0ff8f8f2f9b31c6.webp)

Tę funkcję sfinansowała firma [Artelia Group](https://www.arteliagroup.com/en)

Funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Identyfikacja wielu zestawów danych warstwy siatki
Narzędzie identyfikacji dostosowano do pracy z warstwami siatki. Wyświetla teraz dla wszystkich grup zestawów danych wartość zestawu danych odpowiadającą bieżącemu czasowi w kontrolerze czasowym. Najpierw wyświetlane są aktywne grupy zestawów danych (skalarna i ewentualnie wektorowa), a następnie pozostałe grupy. Wyświetlane są również inne informacje, w tym:
- Źródło, w którym przechowywany jest zestaw danych
- Krok czasowy wyświetlanego zestawu danych (może się różnić od czasu w kontrolerze czasowym). Jeśli grupa zestawów danych nie jest czasowa, nic nie jest wyświetlane
- Centroid odpowiadającej ściany
- Współrzędna wierzchołka, do którego nastąpiło przyciągnięcie (jeśli nastąpiło)
- Środek krawędzi, do której nastąpiło przyciągnięcie (jeśli nastąpiło)

Gdy w widoku mapy nie jest włączona nawigacja czasowa, wyniki identyfikacji zawierają jedynie informacje o aktywnych grupach zestawów danych, dla których w oknie dialogowym właściwości siatki zdefiniowano statyczne zestawy danych.

![obraz15](images/entries/c4974747f5bc0dcba02f30a97e68bb5edacc5f48.webp)

Tę funkcję sfinansowała firma [Artelia Group](https://www.arteliagroup.com/en)

Funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Wirtualne grupy zestawów danych dla warstwy siatki
Wprowadzono możliwość używania \"wirtualnych\" grup zestawów danych w warstwach siatki. Zastępuje to grupę zestawów danych \"w pamięci\" użytą w [37389](https://github.com/qgis/QGIS/pull/37389).

W kalkulatorze siatki użytkownicy mogą wybrać tworzenie takich \"wirtualnych\" grup zestawów danych, które zostaną dodane do warstwy. Wartości nie są przechowywane w pamięci — zamiast tego każdy zestaw danych jest obliczany w razie potrzeby według formuły wprowadzonej w kalkulatorze siatki.

Te wirtualne grupy zestawów danych są zapisywane w projekcie i można je usuwać lub zapisywać do pliku w celu trwałego przechowywania.

Trwałe i wirtualne grupy zestawów danych są rozróżniane w zakładce źródła we właściwościach warstwy siatki za pomocą koloru tła poszczególnych elementów, zgodnie z poniższymi oznaczeniami:

Trwałe: żółty

Wirtualne: fioletowy

![obraz16](images/entries/86540129-a8a3bf00-bed0-11ea-94b8-bf29b5818cb8.gif)

![obraz17](images/entries/803983acbaec38e8df0fb4fd12d28beef7399520.webp)

Tę funkcję sfinansowała firma [Artelia Group](https://www.arteliagroup.com/en)

Funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Dodanie metody eksportu do QgsMesh
Dodano metodę eksportu triangulacji do instancji QgsMesh, z możliwością utworzenia warstwy siatki z triangulacją na podstawie istniejących punktów i linii. Jest to pierwszy krok w kierunku umożliwienia uzyskiwania QgsMesh z innych warstw mapy.

Zmieniono również nazwy klas Triangulation i DualEdgeTriangulation oraz poddano je refaktoryzacji, aby były bardziej spójne z kodem QGIS.
- Dodano metodę eksportu triangulacji do instancji QgsMesh.

Tę funkcję opracował [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Tworzenie siatki TIN
Warstwy siatki TIN można tworzyć z danych warstwy wektorowej (wierzchołków i/lub linii nieciągłości). Wynikowa siatka jest konstruowana za pomocą triangulacji Delaunaya z ograniczeniami. Taką warstwę siatki można utworzyć za pomocą API Pythona lub algorytmu w panelu narzędzi przetwarzania.

![obraz18](images/entries/fc8a9633b87b29bba052dacd166c0735b4449c90.webp)

Tę funkcję opracował [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Renderowanie
### Filtr korekcji gamma dla warstw rastrowych
Dodano do potoku przetwarzania warstw rastrowych filtr korekcji gamma, uzupełniający istniejące filtry jasności, kontrastu, odcienia i nasycenia. Użytkownicy mogą dostosować wartość gamma w oknie dialogowym właściwości warstwy, za pomocą panelu stylizacji i/lub nowych przycisków na pasku narzędzi Raster. Domyślna wartość gamma wynosi 1.0 i można ją zmieniać w zakresie od 0.1 do 10.

Rozwiązuje problem opisany w [zgłoszeniu 13512](https://github.com/qgis/QGIS/issues/34915)

Dodano również test renderowania dla filtra jasności i kontrastu, który nie miał dotąd żadnego testu, oraz usunięto niektóre ostrzeżenia o użyciu przestarzałych elementów w teście klasy `QgsRasterLayer` w Pythonie.

![obraz19](images/entries/bf6076062db63bc4c789bc18d3b029c14b2ddc8e.gif)

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
## Funkcje 3D
### Możliwość osadzania plików tekstur materiałów 3D w stylu/projekcie
Wprowadzono drobne porządki w API i kodzie, a także zastosowano QgsImageCache do plików tekstur 3D, aby umożliwić ich osadzanie w projektach.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Renderowanie cieni
W widokach 3D można teraz renderować cienie.

![obraz20](images/entries/ef724bf261c7740d3cc92238d71d5ecb32a190c3.webp)

Za opracowanie tej funkcji odpowiada [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Eksport scen 3D
Sceny 3D można teraz eksportować do wykorzystania w innym oprogramowaniu 3D, takim jak Blender. Funkcja eksportu oferuje wiele dodatkowych możliwości, w tym uproszczenie modelu wynikowego przez określenie rozdzielczości wyjściowej, opcjonalne wygładzanie modelu oraz eksport warstw wektorowych 3D.

![obraz21](images/entries/91c112ba42358124faec9c3427542524d6b593f9.webp)

Za opracowanie tej funkcji odpowiada [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Obsługa oświetlenia kierunkowego w QGIS 3D
Dodano światła kierunkowe do QGIS 3D
- Użytkownik może teraz dodawać światła kierunkowe do widoków 3D.
- W sekcji oświetlenia okna dialogowego konfiguracji 3D został przeze mnie dodany widżet z zakładkami.
- Użytkownik może określić kierunek światła, jego kolor i natężenie.
- To jedynie kopia istniejącej już implementacji świateł punktowych z pewnymi zmianami.
- W przyszłości przydatne może być dodanie sposobu wizualizacji kierunku światła przez wyświetlanie siatki umieszczonej w punkcie obserwacji kamery, na przykład strzałki pokazującej, jak słońce oświetla scenę.

![obraz22](images/entries/4dcd7d7f4bcfb71d765656bfe734ec32ddcaca9c.webp)

Za opracowanie tej funkcji odpowiada [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Obsługa teksturowania warstwy wektorowej
W QGIS 3D dodano obsługę teksturowania z następującymi nowymi funkcjami:
- Użytkownicy mogą teraz we właściwościach symbolu wybrać obraz, który będzie wyświetlany na powierzchniach budynków jako mapa rozproszenia.
- Użytkownik może również zmienić skalę tekstur we właściwościach symbolu.

Podczas korzystania z tekstur mogą pojawić się pewne problemy z wyświetlaniem. Są one związane z wektorami normalnymi powierzchni i być może uda się je naprawić, zaznaczając opcję \"dodaj tylne ściany\" i eksperymentując z odwracaniem wektorów normalnych oraz trybem odrzucania ścian we właściwościach symbolu.

![obraz23](images/entries/1c4fc6ffc1b7a28aeff9c625fb6238998dd30b67.webp)

Za opracowanie tej funkcji odpowiada [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Włączenie obsługi osadzonych i zdalnych modeli 3D dla punktowych symboli 3D
Użytkownicy mogą teraz korzystać ze zdalnych modeli 3D dla punktowych symboli 3D i osadzać te modele.

![obraz24](images/entries/d4deaabbeddcf5f4784f602f19dabfac22b2d100.webp)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Dodanie opcji wyświetlania położenia źródeł światła
Funkcja umożliwiająca użytkownikom włączanie i wyłączanie wyświetlania kul w miejscach położenia źródeł światła w scenie 3D.

Ułatwia to przesuwanie i rozmieszczanie źródeł światła względem zawartości sceny.

Rozwiązuje [zgłoszenie #37726](https://github.com/qgis/QGIS/issues/37726).

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Usprawnienia obsługi materiałów
Wprowadzono dalsze usprawnienia obsługi materiałów i dodano model cieniowania Goocha. Usprawnia to API QgsAbstractMaterialSettings poprzez:
- Dodanie obsługi ikon dla zarejestrowanych typów materiałów (do wykorzystania w polu kombi wyboru materiału).
- Dodaje obsługę różnych technik renderowania do QgsAbstractMaterialSettings. Klasy materiałów mogą teraz wskazywać, które techniki renderowania obsługują (np. Triangles, Lines, InstancedPoints itp.), a materiał jest dostępny do wyboru tylko wtedy, gdy jest zgodny z wymaganą techniką.
- Usprawniono obsługę technik w widżecie materiału Goocha, aby nie wyświetlać ustawień, które nie mają wpływu w danym kontekście (np. w przypadku prostych symboli liniowych 2D ukrywane są wszystkie ustawienia poza wyborem koloru otoczenia).
- Dodano nowy materiał, \"Gooch\". Materiał ten pozwala uzyskać rendering 3D w stylu CAD, w którym cieniowanie nie zależy od odpowiedniej konfiguracji oświetlenia sceny, a szczegóły 3D są zawsze widoczne, niezależnie od wybranego oświetlenia.

![obraz25](images/entries/b6df518d57147bfdfd207d4499363c9d4653721b.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Układy wydruku
### Kontrola formatu i wyrównania tekstu w poszczególnych komórkach tabel tekstowych wypełnianych ręcznie
Dodano możliwość ustawiania formatu tekstu (np. pogrubienia, kursywy, bufora, cienia itp.) i jego wyrównania (w poziomie i w pionie) dla zawartości poszczególnych komórek tabeli tekstowej wypełnianej ręcznie.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Użycie QgsTextRenderer do renderowania tekstu tabeli atrybutów
Umożliwia korzystanie z pełnego zakresu ustawień formatowania tekstu w tabelach atrybutów w układach, w tym buforów, cieni, odstępów między wyrazami itp.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Użycie QgsTextRenderer do rysowania tekstu siatki mapy w układach
Umożliwia stosowanie adnotacji siatki z buforami, cieniami, kształtami tła itp.

![obraz26](images/entries/86863750-26550e00-c10f-11ea-8dd4-1b740017949e.gif)

![obraz27](images/entries/349efbc988ccbf3499e18ec4453b637abf893c38.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Możliwość wyboru metody kompresji obrazów podczas eksportu układów do PDF
Dostępne są kompresja stratna, czyli domyślnie stosowana kompresja JPEG, oraz kompresja bezstratna (która w większości przypadków tworzy większe pliki, ale znacznie lepiej nadaje się do profesjonalnego druku lub dalszej obróbki w innych programach, takich jak Illustrator itp.)

Niestety ta opcja jest dostępna tylko w kompilacjach opartych na Qt 5.13 lub nowszym.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodanie ustawień automatycznego przycinania map atlasu
Ta funkcja pozwala użytkownikom włączyć przycinanie map dla elementów mapy w układzie, tak aby mapy były przycinane do granicy bieżącego obiektu wyznaczającego obszar atlasu.

Dostępne ustawienia pozwalają na:
- Włączanie lub wyłączanie przycinania dla każdej mapy z osobna
- Określanie rodzaju przycinania:
  - "Przytnij tylko podczas renderowania": stosuje przycinanie za pomocą mechanizmu rysującego, tak że części obiektów wektorowych znajdujące się poza obiektem atlasu stają się niewidoczne
  - "Przytnij obiekt przed renderowaniem": stosuje przycinanie przed renderowaniem obiektów, dzięki czemu obrysy obiektów znajdujących się częściowo poza obiektem atlasu pozostają widoczne na granicy obiektu atlasu
  - "Renderuj przecinające się obiekty bez zmian": renderuje wszystkie obiekty przecinające się z bieżącym obiektem atlasu, ale bez przycinania ich geometrii
- Określanie, czy etykiety muszą być umieszczane wewnątrz obiektu atlasu, czy mogą być umieszczane poza nim
- Ograniczanie przycinania do podzbioru warstw w projekcie, tak aby przycinane były tylko niektóre z nich

![obraz28](images/entries/86433831-191ad680-bd3f-11ea-9289-cc6d2b3e2e11.gif)

![obraz29](images/entries/1f1343d09c75b0e1d131c25a79b905d7aaadbc35.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodanie API do QgsMapSettings do określania obszarów przycinania stosowanych podczas renderowania map
Obecnie funkcja ta jest dostępna wyłącznie przez API, ale dodano w zapleczu obsługę określania obszarów przycinania, które mogą być używane podczas renderowania map.

Chociaż API wprowadzono przede wszystkim po to, by umożliwić automatyczne przycinanie elementów mapy do geometrii bieżącego obiektu atlasu w układach wydruku, celowo zaimplementowano je w bardzo elastyczny sposób, aby umożliwić różne zastosowania wymagające przycinania obszarów podczas renderowania map.

W przypadku warstw innych niż wektorowe przycinanie odbywa się za pomocą ścieżki przycinania QPainter. Dla warstw wektorowych API udostępnia różne ustawienia sposobu przycinania:
1. Wyłącznie jako test typu \"przecina\": renderowane są wszystkie obiekty wektorowe, które przecinają ścieżkę, bez faktycznego przycinania geometrii obiektów
2. Przez modyfikację geometrii obiektu i przycięcie jej do obszaru: obrys lub kontur symbolu będą renderowane zgodnie z ustawieniami wzdłuż granicy obszaru przycinania, nawet jeśli obiekt faktycznie częściowo wykracza poza ten obszar.

lub
1. Za pomocą ścieżki przycinania mechanizmu rysującego: obiekty są przycinane do obszaru, ale dopiero podczas rysowania. Granice obiektu znajdujące się poza obszarem przycinania nie będą widoczne.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Maksymalny rozmiar znacznika w legendzie układu
Dodaje możliwość wprowadzenia maksymalnego rozmiaru znacznika (w mm) w widżecie legendy układu.

W niektórych przypadkach, na przykład gdy warstwy punktowe używają rozmiaru symbolu opartego na jednostkach mapy, znaczniki punktowe w legendzie układu mogą być dość duże. Funkcja ta dodaje do widżetu legendy układu ustawienie umożliwiające ograniczenie maksymalnego rozmiaru symbolu znacznika przy nadal włączonej automatycznej aktualizacji legendy.

Tę funkcję opracował [mhugent](https://api.github.com/users/mhugent)
### Możliwość ustalania zawartości komórek ręcznych tabel tekstowych na podstawie wyrażeń
Umożliwia poszczególnym komórkom ręcznej tabeli tekstowej pobieranie zawartości ze zdefiniowanego wcześniej wyrażenia. Wyrażenia mają dostęp do pełnego kontekstu wyrażeń elementu układu, dzięki czemu komórki mogą obliczać i wyświetlać wartości o charakterze metadanych lub wyniki obliczeń opartych na agregacji.

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Przycinanie map w układzie do kształtu
Wprowadzono nową funkcję, która pozwala użytkownikom przycinać element mapy do elementu typu kształt lub poligon z ich układu, umożliwiając tworzenie w układzie map o nieprostokątnym kształcie.

![obraz30](images/entries/88761088-c1428480-d1b1-11ea-90c0-a391d00b084d.gif)

![obraz31](images/entries/7179282b09e8d196251f543a9c5f059f89c701e2.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Obsługa obróconych kresek podziałki i adnotacji
Kreski podziałki i adnotacje na ramce mapy w kompozytorze wydruków można teraz obracać, aby wyrównać je do obróconej ramki mapy, zgodnie z opisem w [zgłoszeniu 36904](https://github.com/qgis/QGIS/issues/36904). Działa to zarówno w przypadku obróconych map, jak i siatek w zmienionym odwzorowaniu.

Dodano następujące ustawienia:
- Kreski podziałki:
  - Obracaj kreski podziałki (gdy opcja jest niezaznaczona, kreski są rysowane jak dotychczas, bez uwzględniania kąta)
  - Wyrównanie obróconych kresek podziałki (czy kreski mają mieć stałą długość, czy być wyrównane prostopadle)
  - Pomijaj kreski podziałki pod małym kątem (próg kąta, poniżej którego kreski nie są rysowane, co pozwala pomijać kreski dla linii siatki, które są na przykład niemal równoległe do krawędzi mapy)
- Adnotacje:
  - Równolegle do kreski podziałki (Obok/ Poziomo / Pionowo w górę / Pionowo w dół)
  - Rysuj przy małych kątach (jeśli opcja jest zaznaczona, pominięte powyżej kreski podziałki nadal otrzymają adnotacje)

![obraz32](images/entries/0da542215cefcd2e3ca120dd0381b47611734dce.gif)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
### Dodanie wyrażenia określającego przesunięcie strony dla pozycji Y
Dodano wyrażenie `layout_pageoffsets` dla układów wydruku, które zwraca tablicę współrzędnych Y górnej krawędzi każdej strony w układzie. Pozwala to użytkownikom dynamicznie rozmieszczać elementy na stronach w sytuacji, gdy rozmiary stron mogą się zmieniać.

Na przykład, aby umieścić element w odległości 2.5mm od górnej krawędzi strony 2 (dla pozycji Y elementu mapy opartej na danych): `@layout_pageoffsets[1] + 2.5`

Stanowi to obejście [problemu 37567](https://github.com/qgis/QGIS/issues/37567).

Tę funkcję sfinansowała firma [BikePlan](https://www.bikeplan.swiss/)

Tę funkcję opracował [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Wyrażenia
### Dodaj funkcję to_decimal() do konwersji DMS na DD
Dodano nową funkcję `QgsCoordinateUtils::dmsToDecimal`, która udostępnia funkcję `to_decimal` w wyrażeniach. Umożliwia to konwersję ciągów znaków w formacie DMS (stopnie/minuty/sekundy) na format DD (stopnie dziesiętne).

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Dodaj funkcję \"main_angle\" zwracającą szacowany główny kąt geometrii
Zwraca kąt zorientowanego minimalnego prostokąta ograniczającego, który obejmuje daną geometrię.

Przydatna do nadpisywania właściwości na podstawie danych w symbolizacji wyrażeń etykiet, np. do obracania etykiet tak, aby dopasować je do ogólnego kąta poligonu, i podobnie w przypadku wypełnienia wzorem liniowym. ![obraz33](images/entries/87367553-aae7d680-c5be-11ea-923a-e81200f2b90c.gif)

![obraz34](images/entries/03463ac0a8303444d94806fb2ff66d6a73c56ccb.webp)

Tę funkcję sfinansował [kanton Solothurn](https://geo.so.ch/)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Przenieś refFunctions do rdzenia
Do silnika wyrażeń dodano różne operacje nakładania. Obejmują one funkcjonalność wtyczki refFunctions.

![obraz35](images/entries/90797864-7bd92900-e311-11ea-945f-0c2ade14e801.gif)

Zaimplementowano następujące nowe funkcje wyrażeń:

    * overlay_intersects(layer[,expression][,filter][,limit][,cache])
    * overlay_contains(layer[,expression][,filter][,limit][,cache])
    * overlay_crosses(layer[,expression][,filter][,limit][,cache])
    * overlay_equals(layer[,expression][,filter][,limit][,cache])
    * overlay_touches(layer[,expression][,filter][,limit][,cache])
    * overlay_disjoint(layer[,expression][,filter][,limit][,cache])
    * overlay_within(layer[,expression][,filter][,limit][,cache])
    * overlay_nearest(layer[,expression][,filter][,limit][,max_distance][,cache])
    
We wszystkich przypadkach operator przestrzenny jest obliczany względem drugiej warstwy. Jeśli podano wyrażenie, zwracana jest tablica wyników. Jeśli nie podano wyrażenia, zwracana jest wartość logiczna wskazująca, czy istnieje dopasowanie dla co najmniej jednego obiektu. Obiekty można opcjonalnie filtrować za pomocą wyrażenia, a także ograniczyć ich liczbę.

Funkcja `overlay_nearest` ma dodatkowy filtr max_distance.

![obraz36](images/entries/d4bb059729eecfc689e001f731d59fff25225615.webp)

Tę funkcję opracował [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Wektoryzacja
### Dodanie opcji obliczania azymutu na podstawie kierunku ruchu
W przypadku odbiorników podających błędne pomiary azymutu opcja ta pozwala zamiast tego obliczać azymut GPS na podstawie dwóch poprzednich zarejestrowanych pozycji.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Digitalizacja i dzielenie obiektów o geometrii krzywoliniowej
Wprowadzono nową funkcjonalność umożliwiającą przełączanie między łamanymi a ciągami łuków kołowych podczas digitalizacji lub dzielenia obiektów warstwy wektorowej.

Użytkownik może użyć skrótu klawiszowego **Ctrl+Shift+G**, aby przełączać się między trybem liniowym a łukowym.

Do API dodano nowe przeciążenia metod służących do dzielenia obiektów. Podczas dzielenia krzywe są zachowywane. W tym celu krzywa jest przed podziałem dzielona na odcinki, a po podziale wszystkie powstałe obiekty są \"przekształcane z powrotem w krzywe\".

Dodano przycisk na pasku narzędzi umożliwiający przełączanie między trybem liniowym a łukowym: ![obraz37](images/entries/88101713-6505b200-cb6c-11ea-9feb-68a4130d6f52.gif)

![obraz38](images/entries/86938423-6a93de80-c10e-11ea-8511-489d8b4f006f.gif)

![obraz39](images/entries/86938444-7089bf80-c10e-11ea-8fd0-0f419f71b52e.gif)

![obraz40](images/entries/8145ccfa4e659f7d8315830cecfe2b2f391b9aa4.webp)

Tę funkcję opracował [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Zarządzanie danymi
### Algorytm przeskalowywania rastra w narzędziach przetwarzania
Dodano algorytm przeskalowywania rastra, który zmienia zakres wartości rastra, zachowując kształt jego histogramu. Przydaje się, gdy rastry z różnych źródeł mają być porównywane lub wspólnie przetwarzane, a wartości ich pikseli powinny mieścić się w tym samym zakresie. Domyślnie algorytm zachowuje wartość NODATA rastra wejściowego, ale dostępna jest opcja jej nadpisania.

Poniższy obraz przedstawia histogram NMT (zakres wartości to 85-243) ![obraz41](images/entries/86897604-53ee8700-c110-11ea-99ae-540d38f88154.webp) A kolejny obraz przedstawia histogram tego samego NMT przeskalowanego do zakresu 100-1000 ![obraz42](images/entries/86897671-67015700-c110-11ea-8183-e0d6bd013dbb.webp)

Rozwiązuje [problem 26099](https://github.com/qgis/QGIS/issues/26099).

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
## Formularze i widżety
### Wiele widżetów dla jednej relacji
Dla jednej relacji można teraz utworzyć wiele widżetów relacji, każdy z własną, odrębną konfiguracją.

Ta funkcja zmienia zachowanie widżetów relacji utworzonych w interfejsie „przeciągnij i upuść” i rozwiązuje [problem 37675](https://github.com/qgis/QGIS/issues/37675).

Podczas wczytywania projektu skonfigurowanego w starszych wersjach QGIS dotychczasowa konfiguracja jest przejmowana i zapisywana w nowej konfiguracji widżetu. Automatycznie generowane formularze nie pozwalają już konfigurować widżetów edytora relacji, ale jeśli skonfigurowano je w starszej wersji QGIS, formularz atrybutów nadal będzie odczytywać tę konfigurację.

![obraz44](images/entries/d3a51f9b7ea6ffa3c8c8c457e3d6278d57bcf125.gif)

Tę funkcję opracował [signedav](https://api.github.com/users/signedav)
### Wyświetlanie powiązanych obiektów w drzewie wyników identyfikacji
Użytkownicy będą teraz mogli zobaczyć powiązane obiekty (potomne) w oknie wyników podczas korzystania z narzędzia identyfikacji. Pod każdym zidentyfikowanym obiektem nadrzędnym pojawią się nowe grupy zawierające powiązane obiekty potomne. Będą one wyświetlać ich atrybuty i akcje oraz umożliwiać użytkownikowi bezpośrednie otwarcie formularza obiektu potomnego.

Ta funkcja rozwiązuje problem zgłoszony w [18634](https://github.com/qgis/QGIS/issues/18634).

![obraz45](images/entries/863b80851b995421b6f2ea455faf6b1c41211cd5.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Wyrażenia filtrujące w widżecie odwołania do relacji
Dodano opcję użycia statycznego wyrażenia filtrującego w widżecie odwołania do relacji.

![obraz46](images/entries/8048bb8df64e31bb733eea239c527f8be631ce6f.gif)

Tę funkcję opracował [Ivan Ivanov](https://api.github.com/users/suricactus)
## Narzędzia analizy
### Dodanie czasów profilowania wczytywania projektu do panelu narzędzi debugowania
Modyfikacja klasy QgsRuntimeProfiler, która realizuje następujące funkcje: 1. Zapewnia bezpieczeństwo wątkowe profilowania, umożliwiając rejestrowanie czasów w wielu wątkach 2. Umożliwia korzystanie z różnych \"grup\" profilowania

Nowe API grup służy tutaj do prezentowania w panelu debugowania czasów wczytywania projektu z podziałem na etapy, obok istniejącego profilowania uruchamiania QGIS. Teraz można uzyskać zestawienie czasów poszczególnych etapów wczytywania projektu, aby zidentyfikować przyczyny jego powolnego wczytywania.

TODO: W większości przypadków problemy z wydajnością będą powodowane przez jedną lub więcej warstw, więc warto byłoby uzyskać bardziej szczegółowy podział czasów wczytywania poszczególnych warstw. Na przykład dla pojedynczej warstwy WFS moglibyśmy zobaczyć czas początkowego zapytania o \"możliwości serwera\" lub innych zapytań. Dodaj grupę z czasami profilowania renderowania mapy, aby móc dokładnie zobaczyć, które warstwy w projekcie powodują powolne odrysowywanie mapy.

W obecnej postaci wyświetlany jest tylko całkowity czas wczytywania każdej warstwy.

![obraz47](images/entries/85852208-7bca1a80-b7f3-11ea-8882-b3253622b1b6.webp)

![obraz48](images/entries/943a79db68aee3458cb88cacd7a69b66fda3caea.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Processing
### Dodawanie tekstu pomocy dla parametrów
Teksty pomocy można teraz określać na poziomie parametrów.

Będą one widoczne w podpowiedzi, w interfejsie wiersza poleceń (CLI) i w API przetwarzania dla Pythona.

![obraz55](images/entries/2196bcb0123ced5e180ffb2b9469a65a38dcc41b.webp)

Tę funkcję opracował [Étienne Trimaille](https://api.github.com/users/Gustry)
### Nowy algorytm \"Wyrównaj punkty do obiektów\"
Ten algorytm oblicza obrót wymagany do wyrównania obiektów punktowych do najbliższych im obiektów z innej warstwy odniesienia. Do warstwy wynikowej dodawane jest nowe pole wypełniane kątem (w stopniach, zgodnie z ruchem wskazówek zegara) do najbliższego obiektu odniesienia.

Opcjonalnie można ustawić symbolizację warstwy wynikowej tak, aby automatycznie wykorzystywała pole z obliczonym kątem obrotu do obracania symboli znaczników.

W razie potrzeby można ustawić maksymalną odległość używaną przy wyrównywaniu punktów, aby uniknąć wyrównywania odosobnionych punktów do odległych obiektów.

Przykładem zastosowania jest wyrównywanie punktowych symboli budynków do kierunku najbliższej drogi za pomocą zdefiniowanej przez dane wartości obrotu wygenerowanej przez ten algorytm.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodawanie algorytmu tworzenia katalogów w Projektancie modeli
Ten algorytm umożliwia modelom tworzenie nowych katalogów plików. Jest przydatny w modelach, które muszą zapisywać wyniki pod określonymi, dynamicznie tworzonymi ścieżkami (np. w katalogu zawierającym bieżącą datę).

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodano algorytm projektanta modeli do ustawiania zmiennej wyrażeń projektu
Umożliwia modelowi ustawianie zmiennych wyrażeń na poziomie projektu podczas wykonywania. Jest to szczególnie przydatne w połączeniu z nowymi [algorytmami eksportu układów wydruku](https://github.com/qgis/QGIS/pull/36916), ponieważ pozwala tworzyć modele, które przed eksportem dynamicznie ustawiają zmienne używane w układzie.

Tę funkcję przeniesiono z <https://gis.stackexchange.com/questions/359386>

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodano algorytmy przetwarzania do eksportu układu wydruku jako PDF/obraz
Modele mogą eksportować układy wydruku z bieżącego projektu. Jednym z zastosowań jest umożliwienie użytkownikom utworzenia w projekcie modelu, który eksportuje określony zestaw układów z projektu do wybranych katalogów. Dzięki temu mogą oni łatwo ponownie wyeksportować bieżący projekt w jednej operacji, zamiast ręcznie otwierać wiele układów i eksportować je pojedynczo.

Dodatkowo, dzięki nowej możliwości określania plików wyjściowych w modelach za pomocą wyrażeń, możesz automatycznie eksportować układy do katalogu ze znacznikiem bieżącej daty i uwzględniać tę datę w nazwach eksportowanych plików!

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Dodano algorytm zapisu obiektów do pliku
Dostępny jest teraz natywny algorytm przetwarzania, który pozwala zapisywać obiekty wektorowe do plikowego zestawu danych w ramach modelu. Udostępnia dwie zaawansowane funkcje umożliwiające przekazywanie ustawień zestawu danych i warstwy do GDAL.

![obraz56](images/entries/b238631365830b019300700cf59c3a8dd3d05a4f.webp)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Algorytm eksportu atlasu układu do formatu PDF
Dodano nowy algorytm przetwarzania QGIS, który umożliwia eksport atlasu map do formatu PDF. Jest to odpowiednik dodanego niedawno algorytmu eksportu atlasu układu do obrazu, przeznaczony do eksportu w formacie PDF.

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Nowy algorytm \"Spłaszcz relację\"
Ten algorytm spłaszcza wszystkie relacje warstwy wektorowej, eksportując pojedynczą warstwę zawierającą po jednym obiekcie głównym na każdy powiązany obiekt. Ten obiekt główny zawiera wszystkie atrybuty powiązanych obiektów.

Służy on do szybkiej denormalizacji relacji w projekcie, np. w celu umożliwienia eksportu do CSV.

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algorytm eksportu układu atlasu jako obrazu
Dodano nowy natywny algorytm przetwarzania do eksportowania atlasów z układów jako obrazów.

Jest to przydatne w modelach, w których zdalne zestawy danych są przetwarzane z myślą o wykorzystaniu ich jako warstw pokrycia atlasu.

![obraz57](images/entries/e4f315e60743577c9f45ad44643fd5ba9778c040.webp)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Nowy algorytm Statystyki komórek
Dodaliśmy algorytm analizy rastrowej **Statystyki komórek**. Oblicza on statystyki dla poszczególnych komórek w stosie warstw rastrowych, uwzględniając wartości NoData. W bieżącej implementacji dostępne są następujące funkcje:

|
- Suma
- Średnia
- Mediana
- Odchylenie standardowe
- Wariancja
- Maksimum
- Minimum
- Większość (najczęściej występująca wartość)
- Mniejszość (najrzadziej występująca wartość)
- Zakres (max - min)
- Różnorodność (liczba unikalnych wartości)

![obraz49](images/entries/fca13f48b118ed13ebe84191a226ca0e20c37bfa.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Nowy algorytm „Częstotliwość wartości równych”
Dodaliśmy kilka nowych algorytmów rastrowych, które działają lokalnie, komórka po komórce, w stosie rastrów. Algorytm „Częstotliwość wartości równych” określa dla każdej komórki częstotliwość (liczbę przypadków), z jaką wartości z wejściowego stosu rastrów są równe wartości w rastrze wartości odniesienia.

![obraz50](images/entries/e368e10cfa5e19992176930121e0cb846c3d1ca8.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Nowy algorytm „Częstotliwość wartości większych”
Dodaliśmy kilka nowych algorytmów rastrowych, które działają lokalnie, komórka po komórce, w stosie rastrów. Algorytm „Częstotliwość wartości większych” określa dla każdej komórki częstotliwość (liczbę przypadków), z jaką wartości z wejściowego stosu rastrów są większe niż wartość w rastrze wartości odniesienia.

![obraz51](images/entries/97228db861367c2875dab0533ab616bb2ac2432c.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowy algorytm „Częstotliwość wartości mniejszych”
Dodaliśmy kilka nowych algorytmów rastrowych, które działają lokalnie, komórka po komórce, w stosie rastrów. Algorytm „Częstotliwość wartości mniejszych” określa dla każdej komórki częstotliwość (liczbę przypadków), z jaką wartości z wejściowego stosu rastrów są mniejsze niż wartość w rastrze wartości odniesienia.

![obraz52](images/entries/114853cd3d7c245b56edea0024704c853997275c.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowy algorytm „Pozycja najniższej wartości w stosie rastrów”
W tej nowej wersji QGIS dodaliśmy kilka narzędzi do analizy pozycji wartości rastrowych: algorytm *Pozycja najniższej wartości w stosie rastrów* określa dla każdej komórki pozycję rastra o najniższej wartości w stosie rastrów. Numeracja pozycji zaczyna się od 1 i kończy na łącznej liczbie rastrów wejściowych. Kolejność rastrów wejściowych ma znaczenie dla algorytmu.

![obraz53](images/entries/f3383f5583c9096b1b8d1873679e1a495fac0485.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowy algorytm Pozycja najwyższej wartości w stosie rastrów
W tej nowej wersji QGIS dodaliśmy narzędzia do analizy pozycji wartości w rastrach: algorytm *Pozycja najwyższej wartości w stosie rastrów* określa dla każdej komórki pozycję rastra o najwyższej wartości w stosie rastrów. Pozycje są numerowane od 1 do łącznej liczby rastrów wejściowych. Kolejność rastrów wejściowych ma znaczenie dla algorytmu.

![obraz54](images/entries/a730b8c1566c99bdebff09c783ae320b0c138d76.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Wczytywanie wyników przetwarzania do grupy warstw
Użytkownicy mogą teraz opcjonalnie ustawić nazwę grupy, dzięki czemu warstwy wynikowe dodawane do projektu przy użyciu opcji *Otwórz plik wynikowy po wykonaniu algorytmu* zostaną zgrupowane. Pozwala to zgrupować wszystkie wyniki kilku algorytmów przetwarzania, aby łatwo je odnaleźć w drzewie warstw, usunąć, wyeksportować lub przełączyć ich widoczność. ![obraz58](images/entries/414c68839518d5b658d6e6f1565f6c27e1f4336f.gif)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Dodano algorytm statystyk strefowych tworzący nowe dane wynikowe
Wcześniej podczas obliczania statystyk strefowych algorytm zawsze aktualizował pierwotne źródło danych, dodając kolejne pola. Dodano nowy algorytm statystyk strefowych, który zamiast tego tworzy nowe dane wynikowe. Ta funkcja stanowi realizację [propozycji funkcji nr 29504](https://github.com/qgis/QGIS/issues/29504).

Tę funkcję opracował [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Dodano parametr geometrii dla algorytmów przetwarzania
Dodano nowy `QgisProcessingParameterGeometry` do przekazywania geometrii jako parametru do algorytmów przetwarzania.

Pozwala to przekazywać proste geometrie do algorytmów bez konieczności użycia warstwy wejściowej.

Bezpośrednie zastosowania to:
- Algorytmy, które mogą wymagać operowania na geometriach w sposób atomowy.
- Delegowanie zadań przez algorytmy nadrzędne.
- Zastosowanie w samodzielnych narzędziach przetwarzania korzystających z przetwarzania QGIS bez interfejsu graficznego.

Funkcje:
- Parametr jest zgodny z parametrami tekstowymi, ponieważ może przekazywać jako wartość tekst w formacie Well-Known-Text.
- Obecnie interakcja z widżetem jest minimalistyczna, ponieważ do wprowadzania wartości w formacie WKT służy jedynie widżet pola tekstowego.

Tę funkcję opracował [David Marteau](https://api.github.com/users/dmarteau)
### Dodanie interfejsu do określania, czy można bezpiecznie zamknąć aplikację
Dodano interfejs umożliwiający wtyczkom i skryptom rejestrowanie własnej logiki zapobiegającej zamknięciu aplikacji QGIS. Pozwala to wtyczkom określać, czy można bezpiecznie zamknąć aplikację. Dzięki temu wtyczki mogą sprawdzać, czy istnieją niezapisane zmiany, które należy zapisać lub odrzucić przed zezwoleniem na zamknięcie QGIS. Funkcję tę wdrożono już w edytorze skryptów konsoli: zapobiega ona utracie danych, wyświetlając użytkownikom pytanie w przypadku niezapisanych zmian, zamiast zamykać aplikację bez ostrzeżenia.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Opcje projektu i programu
### Lista dostępnych sterowników wektorowych GDAL
W oknie ustawień GDAL w QGIS jest teraz dostępna zakładka *Sterowniki wektorowe*, która zawiera listę wszystkich dostępnych sterowników wektorowych GDAL i umożliwia użytkownikom ich włączanie i wyłączanie. Jeśli do otwarcia danych określonego typu można użyć kilku sterowników, użytkownicy mogą teraz zmienić te ustawienia, aby podczas importowania danych wektorowych danego typu używany był właściwy sterownik. Na przykład zarówno sterownik FileGDB, jak i OpenFileGDB umożliwiają importowanie plików .gdb, ale jeśli plik danych jest w wersji 9.x, sterownik FileGDB nie będzie mógł go otworzyć. W takim przypadku użytkownik może wyłączyć sterownik FileGDB i zapewnić wczytanie danych za pomocą sterownika OpenFileGDB.

Ta funkcja bezpośrednio rozwiązuje problem ograniczeń opisanych w [zgłoszeniu 18738](https://github.com/qgis/QGIS/issues/18738).

![obraz59](images/entries/5cc48d8ea8bc276446f8eae4a1c838e0d1f91a40.webp)

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Wykrywanie katalogu instalacyjnego GRASS w systemie MacOS
W systemie MacOS używano wcześniej niestandardowego ustawienia parametru Grass7Utils.GRASS_FOLDER, specyficznego dla tej platformy. Powodowało to awarie u wielu użytkowników, którzy mieli kilka instalacji QGIS lub nieprawidłowe ustawienia katalogów. Parametr usunięto i zastąpiono zmienną środowiskową GISBASE, która w skryptach GRASS powszechnie służy do wskazywania \"głównego\" katalogu instalacyjnego. W ten sposób odwzorowano mechanizm wykrywania GRASS stosowany w środowiskach Windows. Jeśli zmienna GISBASE nie jest ustawiona (domyślnie), katalogi GRASS są wyszukiwane w `QgsApplication.prefixPath()` (w przypadku dystrybucji w formacie bundle). Jeśli nie zostaną znalezione, wyszukiwana jest samodzielna instancja GRASS. Nowy sposób działania w przypadku GRASS jest zgodny z metodą stosowaną dla narzędzi przetwarzania GDAL i SAGA.

Rozwiązuje to problem opisany w [zgłoszeniu 38595](https://github.com/qgis/QGIS/issues/38595).

![obraz60](images/entries/e59bb83513293830df8ec4dcf825247b14dacc98.webp)

Tę funkcję opracowała firma [Lutra Consulting (Peter Petrik)](https://api.github.com/users/PeterPetrik)
## Przeglądarka
### Udostępnianie pól w Przeglądarce
Pierwsza część QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/171>

Udostępnia kolumny pól w przeglądarce dla dostawców danych, którzy implementują API połączeń:
- PG
- GPKG
- Spatialite
- MSSQL

Obsługiwane są następujące operacje na polach:
- dodaj nowe pole
- usuń pole

![obraz61](images/entries/87223743-a4b7e700-c37f-11ea-88a3-4b371bfadf89.gif)

![obraz62](images/entries/d4e761ad977a712aa1fc1fbc65d61c886e6e79fb.webp)

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
## Źródła danych
### Połączenia z usługami kafelków wektorowych ArcGIS
Dodano opcję tworzenia połączeń z usługami kafelków wektorowych ArcGIS, aby umożliwić użytkownikom łatwe wczytywanie warstw kafelków wektorowych z usług kafelków wektorowych ArcGIS Server. Dodano również obsługę uwierzytelniania, konfiguracji i niestandardowego ciągu znaków referer w połączeniach z kafelkami wektorowymi.

Ta zmiana dodaje w interfejsie użytkownika osobne ustawienia do dodawania i konfigurowania połączeń z usługami kafelków wektorowych ESRI. Chociaż usługi te korzystają ze standardowego mechanizmu pobierania danych kafelków wektorowych, można je dodawać bezpośrednio, tworząc połączenie z punktem końcowym API VectorTileService na serwerze ArcGIS.

Gdy użytkownik doda warstwę z usługi VectorTileService, automatycznie wczytywane są domyślne ustawienia stylu i etykietowania tej warstwy z serwera.

![obraz63](images/entries/e31c882fa9552ed6bd247f0092305ae8c153948a.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Przekazywanie ustawienia zaufania do metadanych warstwy
Flaga zaufania na poziomie projektu służy wyłącznie do odczytywania zasięgu warstwy wektorowej z XML, a nie od dostawcy.

Ta flaga nie była dostępna na poziomie warstwy wektorowej ani dostawcy danych. Nowa flaga odczytu QgsMapLayer służy do przekazywania ustawienia zaufania do metadanych warstwy z flagi odczytu projektu, a nowa flaga dostawcy — do określania zaufania do konfiguracji źródła danych.

Uznanie konfiguracji źródła danych za zaufaną pozwala dostawcy danych korzystać z szacowanych metadanych, zapewnia unikalność klucza głównego oraz zgodność wykrywalnego typu geometrii i identyfikatora SRID z żądanymi.

Tę funkcję opracował [rldhont](https://api.github.com/users/rldhont)
### Dodanie obsługi kolumn wirtualnych w Oracle
Dodano obsługę wirtualnych (generowanych) kolumn Oracle, które definiuje się następująco:

`sql CREATE TABLE QGIS.GENERATED_COLUMNS ( "pk" INTEGER PRIMARY KEY, "generated_field" GENERATED ALWAYS AS ('test:' || "pk") VIRTUAL);`

**Uwaga:** W Oracle nie można zdefiniować kolumny generowanej na podstawie pola SDO_GEOMETRY.

Obecnie podczas tworzenia nowego obiektu wygenerowane pole można edytować, choć nie powinno to być możliwe. Należy dodać nową metodę API do pobierania od dostawcy pola tylko do odczytu, zgodnie z omówieniem w [zgłoszeniu 35995](https://github.com/qgis/QGIS/pull/35995#issuecomment-633055700).

Tę funkcję opracował [Julien Cabieces](https://api.github.com/users/troopa81)
### Dodanie zaawansowanych ustawień importu danych
Wprowadzono nową funkcję, która pozwala określać zaawansowane parametry podczas importowania warstw przy użyciu dostawcy danych OGR, otwierając szeroki zakres nowych możliwości, zwłaszcza przy obchodzeniu spodziewanych problemów z zestawem danych.

![obraz64](images/entries/e1c7474d19828b39f5872b289a1e8ba994556a10-1.webp)

![obraz65](images/entries/4a2d99c6ef6ec12e5f63a29ad00d9ebc3cd534e2.webp)

Tę funkcję opracował [Even Rouault](https://api.github.com/users/rouault)
## QGIS Server
### Sortowanie w API WFS3 QGIS Server
Dodaje funkcję sortowania do API WFS3 QGIS Server

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Wtyczka strony startowej QGIS Server
Utworzono wtyczkę strony startowej dla QGIS Server, która jest wersją <https://github.com/elpaso/qgis-server-landing-page-plugin> przeniesioną do C++

![obraz66](images/entries/a2254bbef892835317a9f608afd8bd3722ee4b38.gif)

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Zmienna środowiskowa do wyłączania GetPrint i wczytywania układów
W QGIS Server dodano nową zmienną środowiskową `QGIS_SERVER_DISABLE_GETPRINT`, która zapobiega wczytywaniu układów podczas odczytu projektów i wyłącza żądanie WMS GetPrint, skracając czas odczytu projektów.

Tę funkcję sfinansował [Ifremer](https://wwz.ifremer.fr)

Tę funkcję opracowała firma [3Liz](https://www.3liz.com)
### Zmienna środowiskowa do włączania zaufania do metadanych warstw w ustawieniach serwera
Zaufanie do metadanych warstw można ustawić na poziomie projektu. Dodano nową flagę odczytu projektu, która pozwala wymusić zaufanie do metadanych warstw.

W QGIS Server opcję zaufania do metadanych warstw można nadpisać za pomocą zmiennej środowiskowej `QGIS_SERVER_TRUST_LAYER_METADATA`.

Tę funkcję sfinansował [Ifremer](https://wwz.ifremer.fr)

Tę funkcję opracowała firma [3Liz](https://www.3liz.com)
## Ważniejsze poprawki
### Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Przewijanie tabeli atrybutów warstwy dodanej za pomocą \"dostawcy tekstu rozdzielanego\" jest niemal niemożliwe | [#38068](https://github.com/qgis/QGIS/issues/38068) | [PR #38735](https://github.com/qgis/QGIS/pull/38735) | [PR #38745](https://github.com/qgis/QGIS/pull/38745) |
| obsługa kluczy API przekazywanych w zapytaniu dla API implementującego OGC API - Features | [#38436](https://github.com/qgis/QGIS/issues/38436) | [PR #38738](https://github.com/qgis/QGIS/pull/38738) | N/A |
| Parametry własnego układu współrzędnych nie zawsze są poprawnie przenoszone z WKT do ciągu PROJ | [#38689](https://github.com/qgis/QGIS/issues/38689) | nie można odtworzyć |  |
| Klient OGC API Features zawsze używa limit=1000 | [#38666](https://github.com/qgis/QGIS/issues/38666) | nie można odtworzyć |  |
| Eksport do GeoPackage zmienia typ pola z DATE na DATETIME | [#37857](https://github.com/qgis/QGIS/issues/37857) | to nie jest błąd |  |
| Pole daty w pliku CSV jest interpretowane jako pole typu czas | [#38091](https://github.com/qgis/QGIS/issues/38091) | [PR #38741](https://github.com/qgis/QGIS/pull/38741) | N/A |
| Różnica w transformacji współrzędnych między QGIS a Proj | [#38190](https://github.com/qgis/QGIS/issues/38190) | problem ze sposobem użycia |  |
| gdal_rasterize nie działa, gdy plik ma symbol \'&\' w nazwie | [#38674](https://github.com/qgis/QGIS/issues/38674) | [PR #38743](https://github.com/qgis/QGIS/pull/38743) | [PR #38747](https://github.com/qgis/QGIS/pull/38747) |
| Zrzut pamięci podczas używania narzędzia identyfikacji obiektów na poligonie wektorowym | [#36213](https://github.com/qgis/QGIS/issues/36213) | już naprawiono |  |
| Błąd histogramu rastra w QGIS 3.10.8(LTR) | [#38298](https://github.com/qgis/QGIS/issues/38298) | [PR #38769](https://github.com/qgis/QGIS/pull/38769) | Do zrobienia |
| \[Postgres\] Nie można edytować atrybutu, gdy brak klucza głównego | [#37917](https://github.com/qgis/QGIS/issues/37917) | moim skromnym zdaniem to nie błąd |  |
| Przełączanie między formatami informacji zwracanych przez WMS powoduje błąd: CRITICAL QTableWidget: nie można wstawić elementu, który należy już do innego obiektu QTableWidget | [#37215](https://github.com/qgis/QGIS/issues/37215) | [PR #38770](https://github.com/qgis/QGIS/pull/38770) | [PR #38783](https://github.com/qgis/QGIS/pull/38783) |
| Zapisz jako GeoPackage: pola TEXT są konwertowane na TEXT(255) | [#25405](https://github.com/qgis/QGIS/issues/25405) | już naprawiono |  |
| Narzędzie \"Złącz atrybuty według najbliższych obiektów\" domyślnie ustawia \"Brak\", gdy maksymalna odległość wynosi 0 | [#38761](https://github.com/qgis/QGIS/issues/38761) | [PR #38773](https://github.com/qgis/QGIS/pull/38773) | Nie, niewskazane (zob. [PR #38778](https://github.com/qgis/QGIS/pull/38778)) |
| Utrata zmian w warstwie należącej do tej samej grupy transakcji | [#38697](https://github.com/qgis/QGIS/issues/38697) | [Propozycja zmian #38779](https://github.com/qgis/QGIS/pull/38779) + [Propozycja zmian #38780](https://github.com/qgis/QGIS/pull/38780) | [Propozycja zmian #38824](https://github.com/qgis/QGIS/pull/38824) |
| Podgląd kreatora wyrażeń tekstowych \'zawiesza się\', jeśli ID obiektu przekracza dostępny zakres | [#38646](https://github.com/qgis/QGIS/issues/38646) | [Propozycja zmian #38797](https://github.com/qgis/QGIS/pull/38797) | N/A |
| VectorFileWriter/dostawca OGR: obejście błędu GDAL 3.1.x dotyczącego tworzenia plików XLSX i ODS | nie zgłoszono | [Propozycja zmian #38837](https://github.com/qgis/QGIS/pull/38837) | [Propozycja zmian #38853](https://github.com/qgis/QGIS/pull/38853) |
| Widżet operacji na współrzędnych: bez powtarzania zakresu zastosowania i uwag | nie zgłoszono | [Propozycja zmian #38847](https://github.com/qgis/QGIS/pull/38847) | N/A |
| Zawieszanie się podczas wyświetlania tabeli atrybutów warstwy WFS | [#37224](https://github.com/qgis/QGIS/issues/37224) | [Propozycja zmian #38952](https://github.com/qgis/QGIS/pull/38952) | [PR #38956](https://github.com/qgis/QGIS/pull/38956) |
| Błąd OGR podczas edycji pliku kml | [#39087](https://github.com/qgis/QGIS/issues/39087) | [Zmiana w GDAL 72e1a4d7c96e0381d2d335857697b5f8e1668450](https://github.com/OSGeo/gdal/commit/72e1a4d7c96e0381d2d335857697b5f8e1668450) | Przeniesiono również do gałęzi GDAL 3.1 |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Wczytywanie warstw PostGIS bez określonej geometrii powoduje wczytanie wszystkich obiektów do tabeli atrybutów. | [PR #35367](https://github.com/qgis/QGIS/pull/35367) [#38565](https://github.com/qgis/QGIS/issues/38565) | Tylko przeniesienie do starszej wersji | [PR #38736](https://github.com/qgis/QGIS/pull/38736) |
| API serwera: nie można już ustawić bieżącego projektu | [#38755](https://github.com/qgis/QGIS/issues/38755) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) |
| Warstwa PostGIS zapisana w projekcie w wersji 3.10 nie wczytuje się poprawnie w wersji 3.14 | [#38567](https://github.com/qgis/QGIS/issues/38567) | [PR #38763](https://github.com/qgis/QGIS/pull/38763) | N/A |
| Serwer WFS-T 1.1.0: nieprawidłowa wielkość liter w totalUpdated, totalInserted, totalDeleted | [#38558](https://github.com/qgis/QGIS/issues/38558) | [PR #38764](https://github.com/qgis/QGIS/pull/38764) | Do zrobienia |
| Serwer ulega awarii przy żądaniu GetLegendGraphics, gdy reguła RULE nie istnieje. | [#38766](https://github.com/qgis/QGIS/issues/38766) | [PR #38775](https://github.com/qgis/QGIS/pull/38775) | [PR #38794](https://github.com/qgis/QGIS/pull/38794) |
| Podczas przeglądania danych widok formularza dla niektórych atrybutów zatrzymuje się na ostatniej wyświetlonej wartości innej niż NULL | [#38552](https://github.com/qgis/QGIS/issues/38552) | [PR #38801](https://github.com/qgis/QGIS/pull/38801) | Do zrobienia |
| Nadpisanie obrotu prostego znacznika w linii znaczników nie uwzględnia ustawienia podążania za kierunkiem linii | [#38716](https://github.com/qgis/QGIS/issues/38716) | [PR #38815](https://github.com/qgis/QGIS/pull/38815) |  |
| Nie można zadokować widżetu \"ustawienia przyciągania\" | [#38604](https://github.com/qgis/QGIS/issues/38604) | u mnie działa |  |
| Nie można odczytać źródeł danych PG zapisanych w wersji 3.10 przy łącznym użyciu usługi / uwierzytelniania | [#38809](https://github.com/qgis/QGIS/issues/38809) | [PR #38833](https://github.com/qgis/QGIS/pull/38833) | N/A |
| Przycisk \"anuluj\" służący do zatrzymywania zapytania w DB Manager nie działa | [#38092](https://github.com/qgis/QGIS/issues/38092) | [PR #38870](https://github.com/qgis/QGIS/pull/38870) | N/A |
| Ulepszenie GDAL związane ze zgłoszeniem [#38092](https://github.com/qgis/QGIS/issues/38092) | [#38092](https://github.com/qgis/QGIS/issues/38092)2 | <https://github.com/OSGeo/gdal/pull/2953#event-3788638320> | N/A |
| Problem z przesunięciem wartości podczas tworzenia nowego pola w DB Manager | [#38800](https://github.com/qgis/QGIS/issues/38800) | u mnie działa |  |
| Problem z WMS VUV | [#38924](https://github.com/qgis/QGIS/issues/38924) | u mnie działa |  |
| Menedżer źródeł danych: nie można zmienić rozmiaru okna WMS/WMTS | [#38903](https://github.com/qgis/QGIS/issues/38903) | u mnie działa, czekam na informację zwrotną |  |
| Nie można zapisać ani zastosować opcji \"Pokaż jako ramkę grupy\" zakładki formularza | [#38539](https://github.com/qgis/QGIS/issues/38539) | u mnie działa |  |
| Blokada skali jest ignorowana podczas przesuwania mapy | [#38953](https://github.com/qgis/QGIS/issues/38953) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | N/A |
| Błąd: powiększenie do warstwy nadpisuje zablokowaną skalę | [#38417](https://github.com/qgis/QGIS/issues/38417) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | N/A |
| Powtórzone nazwy kolumn powodują problemy z wizualizacją w DB Manager | [#38976](https://github.com/qgis/QGIS/issues/38976) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | N/A |
| \"show search_path\" zwraca 0 wierszy | [#38975](https://github.com/qgis/QGIS/issues/38975) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | N/A |
| PG NOTIFY jest niedostępne | [#38986](https://github.com/qgis/QGIS/issues/38986) | u mnie działa |  |
| Naprawa zmiany nazwy schematu PG w narzędziu DB Manager | [#38998](https://github.com/qgis/QGIS/issues/38998) | [PR #39000](https://github.com/qgis/QGIS/pull/39000) | N/A |
| Kilka problemów z użytecznością elementów PG w przeglądarce | [#39001](https://github.com/qgis/QGIS/issues/39001) | [PR #39006](https://github.com/qgis/QGIS/pull/39006) | N/A |
| Wirtualna warstwa wektorowa nie wczytuje się poprawnie w systemie Windows | [#35016](https://github.com/qgis/QGIS/issues/35016) | u mnie działa w systemie Windows/na bieżącej gałęzi głównej |  |
| DB Manager: komentarze do pól PostgreSQL nie są wyświetlane poprawnie | [#38394](https://github.com/qgis/QGIS/issues/38394) | [Propozycja zmian #39026](https://github.com/qgis/QGIS/pull/39026) |  |
| Tylko pierwszy wiersz tabeli rastrowej PostGIS w podglądzie DB Manager i przy dodawaniu warstwy do obszaru mapy | [#39017](https://github.com/qgis/QGIS/issues/39017) | [Propozycja zmian #39039](https://github.com/qgis/QGIS/pull/39039) | N/A |
| błędne zapytanie PostGIS przy próbie wykrycia relacji | [#39036](https://github.com/qgis/QGIS/issues/39036) |  |  |
| wiele dodatkowych tabel, które są już wczytane do projektu, jest wczytywanych podczas wczytywania projektu z powodu zależności warstw | [#39025](https://github.com/qgis/QGIS/issues/39025) | [Propozycja zmian #39043](https://github.com/qgis/QGIS/pull/39043) | N/A |
| Częściowa poprawka: Błędne przypisania wartości rastra do symbolizacji Paleta/unikalne wartości lub Jednokanałowy pseudokolor | [#39058](https://github.com/qgis/QGIS/issues/39058) | [Propozycja zmian #39071](https://github.com/qgis/QGIS/pull/39071) | N/A |
| Umożliwienie ustawienia dokładności klasyfikacji jednokanałowego rastra w pseudokolorze | nie zgłoszono | [PR #39079](https://github.com/qgis/QGIS/pull/39079) |  |
| Pełna poprawka błędnego przypisywania wartości rastra do symbolizacji „Paleta/unikalne wartości” lub „Jednokanałowy pseudokolor” | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39088](https://github.com/qgis/QGIS/pull/39088) | Ryzykowne |
| Błąd sekwencji identyfikatorów podczas dodawania obiektu | [#39093](https://github.com/qgis/QGIS/issues/39093) | u mnie działa |  |
| Eksport raportu do PDF powoduje awarię QGIS, jeśli żaden układ nie jest w trybie edycji | [#39086](https://github.com/qgis/QGIS/issues/39086) | [PR #39135](https://github.com/qgis/QGIS/pull/39135) | Do zrobienia |
| Raster PG: rastry zmiennoprzecinkowe nie wyświetlają poprawnie wartości braku danych w master/3.14 | [#39142](https://github.com/qgis/QGIS/issues/39142) | [#39142](https://github.com/qgis/QGIS/issues/39142) |  |
| Wyjątki z wywołania QgsAbstractDatabaseProviderConnection::TableProperty w API Pythona nie są konwertowane na QgsProviderConnectionException | [#39151](https://github.com/qgis/QGIS/issues/39151) | [PR #39152](https://github.com/qgis/QGIS/pull/39152) | N/A |
| DB Manager nie może wyświetlić kolumny typu geography w PostGIS | [#37666](https://github.com/qgis/QGIS/issues/37666) | [PR #39154](https://github.com/qgis/QGIS/pull/39154) | N/A |
| ustawienie wartości pola na NULL za pomocą kalkulatora pól powoduje zawieszenie QGIS | [#39178](https://github.com/qgis/QGIS/issues/39178) | [PR #39257](https://github.com/qgis/QGIS/pull/39257) | Do zrobienia |
| Warstwa X: Obiekt ma zbyt wiele atrybutów (oczekiwano 5, otrzymano 7), gdy włączona jest opcja \"Automatyczne tworzenie grupy transakcji\" | [#39230](https://github.com/qgis/QGIS/issues/39230) | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | [PR #39278](https://github.com/qgis/QGIS/pull/39278) |
| Niezgłoszona awaria przy wywołaniu lastError dostawcy danych, gdy nie wystąpiły błędy | nie zgłoszono | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | N/A |
| Awaria podczas digitalizacji obiektu przy włączonej grupie transakcji (po zapisie) | [#39265](https://github.com/qgis/QGIS/issues/39265) | [PR #39283](https://github.com/qgis/QGIS/pull/39283) |  |
| Grupy transakcji: warstwy inne niż bieżąca po zapisie przestają być edytowalne | [#39282](https://github.com/qgis/QGIS/issues/39282) | [PR #39286](https://github.com/qgis/QGIS/pull/39286) | niekrytyczny |
| OGR decodeUri: tolerowanie różnic w wielkości liter w layerName | nie zgłoszono, ale ma wpływ na dokumentację QGIS | [PR #39328](https://github.com/qgis/QGIS/pull/39328) | N/A |
| Nieprawidłowa obsługa rozszerzeń w linkach, gdy nazwa warstwy zawiera kropki | nie zgłoszono | [PR #39346](https://github.com/qgis/QGIS/pull/39346) | N/A |
| Hasła są kodowane w formacie URL przed kodowaniem base64 na potrzeby uwierzytelniania HTTP Basic | [#39243](https://github.com/qgis/QGIS/issues/39243) | [PR #39347](https://github.com/qgis/QGIS/pull/39347) | [PR #39382](https://github.com/qgis/QGIS/pull/39382) |
| Awaria QGIS w menu Ustawienia, jeśli językiem NIE jest angielski | [#39430](https://github.com/qgis/QGIS/issues/39430) | [PR #39434](https://github.com/qgis/QGIS/pull/39434) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it/)
### Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem z wyświetlaniem siatki i obrotem widoku mapy | [#35147](https://github.com/qgis/QGIS/issues/35147) | [PR #38795](https://github.com/qgis/QGIS/pull/38795)/files | nie, błąd niekrytyczny |
| Awaria podczas próby użycia siatki | [#31773](https://github.com/qgis/QGIS/issues/31773) | nie można odtworzyć |  |
| Nieprawidłowe zachowanie menedżera zakładek przestrzennych i awarie aplikacji | [#35348](https://github.com/qgis/QGIS/issues/35348) | nie można odtworzyć |  |
| Błąd segmentacji 11 podczas zamykania QGIS w systemie MacOS | nie zgłoszono | [Propozycja zmian #38806](https://github.com/qgis/QGIS/pull/38806) | [Propozycja zmian #38748](https://github.com/qgis/QGIS/pull/38748) |
| Awaria podczas tworzenia nowego połączenia MSSQL w systemie macOS | [#35026](https://github.com/qgis/QGIS/issues/35026) | [Propozycja zmian #39084](https://github.com/qgis/QGIS/pull/39084) | inny system pakietowania\... |
| qgis_process jest instalowany w niewłaściwym miejscu w systemie MacOS | [#38447](https://github.com/qgis/QGIS/issues/38447) | [Zatwierdzenie w Mac Packager 97b0ec974e2309e447ebb69c4117580db27af6f0](https://github.com/qgis/QGIS-Mac-Packager/commit/97b0ec974e2309e447ebb69c4117580db27af6f0) | N/A |
| Nie można uruchomić wtyczki GRASS w systemie MacOS | [#32511](https://github.com/qgis/QGIS/issues/32511) | [Zatwierdzenie w Mac Packager 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | inny system pakietowania\... |
| Przetwarzanie: GRASS r.drain nie działa w macOS: \"Brak modułu o nazwie site\", \"Nie znaleziono rastra\" | [#36126](https://github.com/qgis/QGIS/issues/36126) | [Zatwierdzenie w Mac Packager 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | inny system pakietowania\... |
| Okno opcji Grass7 w panelu algorytmów przetwarzania powinno umożliwiać określenie ścieżki do pliku wykonywalnego GRASS, która zastąpi wartość Grass7Utils.command | [#29454](https://github.com/qgis/QGIS/issues/29454) | nie można odtworzyć |  |
| Błąd ścieżki we wtyczce GRASS w QGIS 3.14 | [#38595](https://github.com/qgis/QGIS/issues/38595) | [PR #38840](https://github.com/qgis/QGIS/pull/38840) | inny system pakietowania\... |
| Brak okien dialogowych drukowania i ustawień strony w macOS | [#30791](https://github.com/qgis/QGIS/issues/30791) | nie można odtworzyć |  |
| Ekran powitalny pozostaje widoczny, gdy otwarte jest okno dialogowe \'Obsługuj błędne warstwy\' | [#34784](https://github.com/qgis/QGIS/issues/34784) | [PR #38842](https://github.com/qgis/QGIS/pull/38842) | nie dotyczy |
| błąd wyskakującego okna z warunkami licencji QGIS | [#38588](https://github.com/qgis/QGIS/issues/38588) | nie można odtworzyć |  |
| Nie można już wczytywać obrazów w niestandardowych formularzach | [#30833](https://github.com/qgis/QGIS/issues/30833) | już naprawiono w ramach [zgłoszenia #3 w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/3) | nie dotyczy |
|  | [Zgłoszenie #83 w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/83) | [Zatwierdzenie 36f86759649abc4cb8f6875f6ad934070c13d56e w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/commit/36f86759649abc4cb8f6875f6ad934070c13d56e) | inny system pakietowania\... |
| Odwzorowania nie są wczytywane w wersji dla macOS z codziennego budowania oprogramowania | [#38919](https://github.com/qgis/QGIS/issues/38919) | [PR #38922](https://github.com/qgis/QGIS/pull/38922) | inny system pakietowania\... |
| warstwy w formacie .osm nie są wczytywane | [Zgłoszenie #84 w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/84) | nie można odtworzyć | działa w wersji 3.10 |
| brak pakietu Pythona metadata | [Zgłoszenie #87 w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/87) | [Zmiana 7c94749579acaf059e9b6c5094c7a2cb74d17f7a w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/commit/7c94749579acaf059e9b6c5094c7a2cb74d17f7a) | inny system pakietowania\... |
| Eksport do GeoPDF kończy się niepowodzeniem | [Zgłoszenie #75 w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/75) | działa teraz z qgis-deps-0.5.5 | inny system pakietowania\... |
| Konsola GRASS nie działa na Macu | [#38961](https://github.com/qgis/QGIS/issues/38961) | [Zmiana bfc4ca0717de0e496d98f91e7a28e85216763ab1 w Mac Packager](https://github.com/qgis/QGIS-Mac-Packager/commit/bfc4ca0717de0e496d98f91e7a28e85216763ab1) | inny system pakietowania\... |
| Wtyczka Przetwarzanie powoduje awarię QGIS w codziennej kompilacji dla macOS | [#38960](https://github.com/qgis/QGIS/issues/38960) | [PR #38973](https://github.com/qgis/QGIS/pull/38973) | inny system pakietowania\... |
| Awaria programu podczas wklejania nazwy pliku | [#38939](https://github.com/qgis/QGIS/issues/38939) | nie można odtworzyć |  |
| Nieprawidłowa domyślna ścieżka Pythona w QGIS Server w systemie macOS | [#29843](https://github.com/qgis/QGIS/issues/29843) | [Mac Packager: zmiana 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | inny system pakietowania\... |
| qgis_map.fcgi w systemie macOS nie znajduje bibliotek | [#29399](https://github.com/qgis/QGIS/issues/29399) | [Mac Packager: zmiana 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | inny system pakietowania\... |
| Dostawca GRASS nie może pobrać odwzorowania | [#31397](https://github.com/qgis/QGIS/issues/31397) | [Mac Packager: zmiana bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95](https://github.com/qgis/QGIS-Mac-Packager/commit/bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95) | inny system pakietowania\... |
| QGIS ulega awarii podczas uruchamiania na komputerze Mac | [#38858](https://github.com/qgis/QGIS/issues/38858) | uszkodzony profil użytkownika | N/A |
| Przeglądarka nie może otworzyć woluminów w systemie macOS | [#29702](https://github.com/qgis/QGIS/issues/29702) | [Propozycja zmian #39096](https://github.com/qgis/QGIS/pull/39096) | nie, błąd niekrytyczny |
| MetaSearch: nieoczekiwany argument nazwany \'auth\' | [#38074](https://github.com/qgis/QGIS/issues/38074) | nie można odtworzyć w gałęzi głównej | inny system pakietowania\... |
| Nie znaleziono wtyczek QGIS w /Applications/QGIS3.10.app/Contents/MacOS/../PlugIns/qgis | [#39044](https://github.com/qgis/QGIS/issues/39044) | nie można odtworzyć w gałęzi głównej | inny system pakietowania\... |
| Panel przeglądarki: nie można znaleźć wszystkich podłączonych dysków | [#24641](https://github.com/qgis/QGIS/issues/24641) | duplikat zgłoszenia [#29702](https://github.com/qgis/QGIS/issues/29702) dotyczącego systemu MacOS |  |
| Ustawienia dostawcy GRASS uniemożliwiają aktywację OTB | [#39112](https://github.com/qgis/QGIS/issues/39112) | nie można odtworzyć w gałęzi głównej |  |
| Nie można otworzyć danych wektorowych GeoJSON przez protokół HTTP w systemach Windows i macOS | [#37107](https://github.com/qgis/QGIS/issues/37107) | \"[Mac Packager — zmiana d06bc3ac933c75071f36937aaf8189920dccc503](https://github.com/qgis/QGIS-Mac-Packager/commit/d06bc3ac933c75071f36937aaf8189920dccc503) | inny system pakietowania\... |
| Awaria QGIS 3.0.1 — powiększanie widoku podczas przesuwania węzła powoduje awarię QGIS | [#26509](https://github.com/qgis/QGIS/issues/26509) | nie można odtworzyć |  |
| Awaria podczas przełączania profili użytkownika (zbyt wcześnie?) | [#26993](https://github.com/qgis/QGIS/issues/26993) | nie można odtworzyć |  |
| Przerwanie działania podczas debugowania wtyczki Pythona za pomocą pdb | [#27201](https://github.com/qgis/QGIS/issues/27201) | nie można odtworzyć/nieprawidłowe zgłoszenie |  |
| Dostosowywanie: narzędzie przechwytywania widżetów nie pozwala wybrać ikony z paska narzędzi, gdy należy ona do grupy ikon | [#22967](https://github.com/qgis/QGIS/issues/22967) | [PR #39209](https://github.com/qgis/QGIS/pull/39209) | niekrytyczny |
| QGIS w systemie macOS może zapisać plik w formacie qgz, ale nie otwiera plików w formacie qgz | [#39204](https://github.com/qgis/QGIS/issues/39204) | nie można odtworzyć |  |
| Wskaźnik myszy ciągle zmienia typ | [#32947](https://github.com/qgis/QGIS/issues/32947) | prawdopodobnie zamierzone działanie, a nie błąd |  |
| Błąd funkcji agregującej w wersji na macOS | \"[#32932](https://github.com/qgis/QGIS/issues/32932) | nie można odtworzyć w gałęzi głównej | inny system pakietowania\... |
| Wyczyszczenie filtra w „Pasek narzędzi przyciągania \> Edytuj zaawansowaną konfigurację” powoduje awarię | [#29750](https://github.com/qgis/QGIS/issues/29750) | nie można odtworzyć w gałęzi głównej |  |
| Niska czytelność okna ustawień przyciągania z motywem Night Mapping | [#29751](https://github.com/qgis/QGIS/issues/29751) | już naprawiono |  |
| Łączenie rastrów nie działa w systemie macOS | [#39213](https://github.com/qgis/QGIS/issues/39213) | nie można odtworzyć w gałęzi głównej | inny system pakietowania\... |
| Nie można uzyskać informacji o obiekcie WFS w codziennej kompilacji dla MacOS | [#39223](https://github.com/qgis/QGIS/issues/39223) | [Zmiana w Mac Packager 54872e06a43ef61bf6dae8242e121bd5cec8be11](https://github.com/qgis/QGIS-Mac-Packager/commit/54872e06a43ef61bf6dae8242e121bd5cec8be11) | inny system pakietowania\... |
| Awarie QGIS 3.4.10 - Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | już naprawiono | już naprawiono |
| Eksport wektora GRASS (zapisz jako\...) powoduje awarię QGIS | [#37508](https://github.com/qgis/QGIS/issues/37508) | [PR #39284](https://github.com/qgis/QGIS/pull/39284) | Do zrobienia |
| Awaria podczas wczytywania projektu 3D z terenem opartym na NMT i symbolami korzystającymi z wartości wysokości nad terenem | [#35483](https://github.com/qgis/QGIS/issues/35483) | [PR #39287](https://github.com/qgis/QGIS/pull/39287) | Do zrobienia |
| Tworzenie widoku 3D z rastra | [#37163](https://github.com/qgis/QGIS/issues/37163) | duplikat [#35483](https://github.com/qgis/QGIS/issues/35483) | N/A |
| Awaria podczas przesuwania kamery w 3D | \"[#37881](https://github.com/qgis/QGIS/issues/37881) | nie można odtworzyć w gałęzi głównej |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem z podziałem wierszy podczas edycji wyrażenia ozdobnika \"Etykieta tytułowa\" | [#37803](https://github.com/qgis/QGIS/issues/37803) | [PR #38817](https://github.com/qgis/QGIS/pull/38817) | [Propozycja zmian #38748](https://github.com/qgis/QGIS/pull/38748) |
| QGIS Server GetPrint: warstwa EXTERNAL_WMS nad warstwą QGIS | [#35873](https://github.com/qgis/QGIS/issues/35873) | [PR #38548](https://github.com/qgis/QGIS/pull/38548) | N/A |
| Poprawki dotyczące certyfikacji OGC API Features | nie zgłoszono | [PR #37622](https://github.com/qgis/QGIS/pull/37622) | N/A |
| Nieaktualna pomoc dotycząca ustawień w grupie \"oparte na danych\" dla rozmieszczenia etykiet | [#36680](https://github.com/qgis/QGIS/issues/36680) | [Propozycja zmian #37344](https://github.com/qgis/QGIS/pull/37344) |  |
| Serwer w odpowiedzi na GetFeatureInfo zwraca 0 tam, gdzie powinien zwracać NULL | [#37781](https://github.com/qgis/QGIS/issues/37781) | [Propozycja zmian #38807](https://github.com/qgis/QGIS/pull/38807) |  |
| Funkcja z zwraca Nan dla geometrii punktowej 2D | [#37772](https://github.com/qgis/QGIS/issues/37772) | [Propozycja zmian #38831](https://github.com/qgis/QGIS/pull/38831) |  |
| Funkcja m zwraca Nan dla geometrii punktowej 2D | nie zgłoszono | [PR #38831](https://github.com/qgis/QGIS/pull/38831)/commits/829ee25d431b2b3d1ea08fa8a930bb519ab2dd2f |  |
| processing.algorithmHelp z terminala (poza QGIS Desktop) | [#37524](https://github.com/qgis/QGIS/issues/37524) | nie można odtworzyć |  |
| Opcja Przechowuj warstwę złączenia w pamięci\" nie zmienia stanu podczas edycji właściwości złączenia | [#37326](https://github.com/qgis/QGIS/issues/37326) | [PR #38838](https://github.com/qgis/QGIS/pull/38838) |  |
| Podpowiedzi na mapie nie powinny pojawiać się dla niewidocznych obiektów | [#37066](https://github.com/qgis/QGIS/issues/37066) | [PR #38861](https://github.com/qgis/QGIS/pull/38861) |  |
| Złączanie obiektów: wartość wprowadzona ręcznie nie jest uwzględniana | [#37659](https://github.com/qgis/QGIS/issues/37659) | [PR #39083](https://github.com/qgis/QGIS/pull/39083) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Paul Blottiere](https://hytech-imaging.fr/)
### Poprawki błędów autorstwa Matthiasa Kuhna
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Węzły legendy nakładają się na siebie po wstawieniu | [#38881](https://github.com/qgis/QGIS/issues/38881) | [PR #38882](https://github.com/qgis/QGIS/pull/38882) | niekrytyczny |
| Niska wydajność obsługi złożonych legend | [#38890](https://github.com/qgis/QGIS/issues/38890) | [PR #38891](https://github.com/qgis/QGIS/pull/38891) | niekrytyczny |
| Nie można dodać warstw AMS, gdy nie ustawiono układu współrzędnych projektu | [#38892](https://github.com/qgis/QGIS/issues/38892) | [PR #38893](https://github.com/qgis/QGIS/pull/38893) | brak planów |
| Problemy z wydajnością legendy | [#38978](https://github.com/qgis/QGIS/issues/38978) | [PR #39066](https://github.com/qgis/QGIS/pull/39066) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Matthias Kuhn](https://www.opengis.ch/)
### Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Uruchomienie QgsProcessingAlgRunnerTask wewnątrz funkcji powoduje awarię QGIS | [#38583](https://github.com/qgis/QGIS/issues/38583) | Nie zostanie naprawione |  |
| Symbol generatora geometrii nie jest renderowany, jeśli sam obiekt nie znajduje się w obszarze mapy | [#38579](https://github.com/qgis/QGIS/issues/38579) | Oczekiwanie na odpowiedź |  |
| Widżet relacji w zakładkach formularza wprowadzania danych - wartość NULL zastępowana danymi w formularzu | [#38549](https://github.com/qgis/QGIS/issues/38549) | Poprawka nie zostanie przeniesiona do starszej wersji (zbyt duże ryzyko) | (Zamknięte) [#38549](https://github.com/qgis/QGIS/issues/38549) |
| Komunikat ostrzegawczy: Brak zależności formularza warstwy : warstwa \'layerX\' wymaga wczytania warstwy \'layerY\' | [Propozycja zmian #38802](https://github.com/qgis/QGIS/pull/38802) | [Propozycja zmian #38802](https://github.com/qgis/QGIS/pull/38802) | N/A |
| Podczas osadzania warstwy wyrażenie wyświetlania odwołania do relacji nie jest przenoszone | [#38422](https://github.com/qgis/QGIS/issues/38422) | Zamknięte (propozycja nowej funkcji) |  |
| skrót klawiaturowy CTRL+C kopiuje tylko pierwszą komórkę, a nie cały wiersz | [#37503](https://github.com/qgis/QGIS/issues/37503) | [Propozycja zmian #38810](https://github.com/qgis/QGIS/pull/38810) |  |
| po ustawieniu skrótu do kopiowania obiektów Ctrl+C przestaje działać | [#37401](https://github.com/qgis/QGIS/issues/37401) | Duplikat #37503 |  |
| Organizowanie kolumn nie działa, gdy tabela jest pusta | [#38653](https://github.com/qgis/QGIS/issues/38653) | Po stronie projektu nadrzędnego (Qt) |  |
| Podczas kopiowania i wklejania stylu formularzy pomijany jest typ widżetu edycji | [#37702](https://github.com/qgis/QGIS/issues/37702) | [Propozycja zmian #38836](https://github.com/qgis/QGIS/pull/38836) |  |
| Zachowaj kolejność podczas przeciągania i upuszczania wielu widżetów | [#37038](https://github.com/qgis/QGIS/issues/37038) | [Propozycja zmian #38844](https://github.com/qgis/QGIS/pull/38844) | [Propozycja zmian #39239](https://github.com/qgis/QGIS/pull/39239) |
| Awaria QGIS podczas usuwania QgsAnnotation w Pythonie | [#36098](https://github.com/qgis/QGIS/issues/36098) | Oczekiwanie na odpowiedź |  |
| Błąd w instrukcji SQL dla warstw wirtualnych może zablokować warstwy w obszarze mapy | [#34378](https://github.com/qgis/QGIS/issues/34378) | [Propozycja zmian #38949](https://github.com/qgis/QGIS/pull/38949) | [Propozycja zmian #39023](https://github.com/qgis/QGIS/pull/39023) |
| Nie znaleziono pola wirtualnego w warstwie wirtualnej | [#38523](https://github.com/qgis/QGIS/issues/38523) | Oczekiwanie na odpowiedź |  |
| Zamknięte: kolumna ID warstwy tymczasowej nie jest wykrywana podczas tworzenia warstw wirtualnych za pomocą Menedżera źródeł danych | [#34830](https://github.com/qgis/QGIS/issues/34830) | Nie zostanie naprawione |  |
| Nie można używać wirtualnego pola typu logicznego w warstwach wirtualnych | [#31798](https://github.com/qgis/QGIS/issues/31798) | [PR #38957](https://github.com/qgis/QGIS/pull/38957) | [Propozycja zmian #38748](https://github.com/qgis/QGIS/pull/38748) |
| nie udaje się utworzyć wirtualnej warstwy z geometrią na podstawie wirtualnego pola WKT | [#28265](https://github.com/qgis/QGIS/issues/28265) | Oczekiwanie na odpowiedź |  |
| Zamknięte: nie można filtrować pól wirtualnych | [#28072](https://github.com/qgis/QGIS/issues/28072) | Nie odtworzono |  |
| QGIS uległ awarii po usunięciu pola obliczeniowego | [#26486](https://github.com/qgis/QGIS/issues/26486) | Nie odtworzono |  |
| Klauzula SQL \"order by\" nie działa w funkcji \"Dodaj/edytuj warstwę wirtualną\" | [#29043](https://github.com/qgis/QGIS/issues/29043) | Nie zostanie naprawione |  |
| Formularz nie inicjalizuje \$geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #39041](https://github.com/qgis/QGIS/pull/39041) |  |
| Oracle - nie można utworzyć ani zmodyfikować połączenia | [#38979](https://github.com/qgis/QGIS/issues/38979) | [PR #39131](https://github.com/qgis/QGIS/pull/39131) |  |
| Test połączenia z Oracle DB zakończony - OK wyszarzone ! | [#39116](https://github.com/qgis/QGIS/issues/39116) | Duplikat #38979 |  |
| Przyciąganie zależne od skali nie aktywuje się, dopóki skala jest wyświetlana jako \"1:xxxxxx\" | [#39031](https://github.com/qgis/QGIS/issues/39031) | [PR #39133](https://github.com/qgis/QGIS/pull/39133) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://www.oslandia.com/)
### Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| poprawnie określaj, czy zmienne w wyrażeniu agregującym i filtrze są statyczne, udostępnij \@parent w ogólnych funkcjach agregujących | [#33382](https://github.com/qgis/QGIS/issues/33382) | [PR #39391](https://github.com/qgis/QGIS/pull/39391) | nie |
| Zawieszanie się programu podczas używania funkcji agregującej w polu wirtualnym | [#39366](https://github.com/qgis/QGIS/issues/39366) | Nie zostanie naprawione |  |
| Napraw obliczanie punktu zakotwiczenia znacznika SVG i popraw jego granice | [PR #39336](https://github.com/qgis/QGIS/pull/39336) |  |  |
| Ulepszenie interfejsu SVG + usunięcie powielonego kodu | [PR #39421](https://github.com/qgis/QGIS/pull/39421) |  |  |
| Ulepszenie interfejsu SVG + usunięcie powielonego kodu | [PR #39519](https://github.com/qgis/QGIS/pull/39519) |  |  |
| Ulepszenie interfejsu SVG + usunięcie powielonego kodu | [PR #39524](https://github.com/qgis/QGIS/pull/39524) |  |  |
| Naprawa duplikowania obiektów | [PR #39548](https://github.com/qgis/QGIS/pull/39548) |  |  |
| naprawa błędu, przez który duplikowanie obiektu kończyło się na głębokości 1 poziomu | [PR #39550](https://github.com/qgis/QGIS/pull/39550) |  |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch/)
### Poprawki błędów autorstwa Oliviera Dalanga
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problemy z mechanizmem naprawy topologii w rdzeniu programu | nie zgłoszono | [PR #39392](https://github.com/qgis/QGIS/pull/39392) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Olivier Dalang](https://www.opengis.ch/)
### Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Naprawa awarii w dbmanager | [#38393](https://github.com/qgis/QGIS/issues/38393) | [Zmiana 8c623b268ed94ef65aa19e2271be10b75e1ef36a](https://github.com/qgis/QGIS/commit/8c623b268ed94ef65aa19e2271be10b75e1ef36a) | N/A |
| Naprawa problemów z rozmiarem stron GeoPDF po otwarciu w programie Acrobat Reader | [#33465](https://github.com/qgis/QGIS/issues/33465) | [Zmiana 460bf8e534eb32ccba665918a615b55a8cbccadd](https://github.com/qgis/QGIS/commit/460bf8e534eb32ccba665918a615b55a8cbccadd) | Odłożono do czasu szerszych testów przez użytkowników |
| Poprawa domyślnego oświetlenia scen 3D | nie zgłoszono | [Zmiana 350bc602e0ecd0f93dc2cc90ab34ce09993a687b](https://github.com/qgis/QGIS/commit/350bc602e0ecd0f93dc2cc90ab34ce09993a687b) | N/A |
| Umożliwienie konwersji wyników QgsFeatureStoreList na obiekty Pythona | [#39479](https://github.com/qgis/QGIS/issues/39479) | [Zmiana 49c508921d7ccb59b1f1abaff4f890456cca1455](https://github.com/qgis/QGIS/commit/49c508921d7ccb59b1f1abaff4f890456cca1455) | Zbyt ryzykowne |
| Naprawa nieprawidłowego wyświetlania podglądu symbolu przy przesuwaniu symboli punktowych | nie zgłoszono | [Zatwierdzenie 62409b92ce20a84dd92188cf42a98d7cdc0b08c3](https://github.com/qgis/QGIS/commit/62409b92ce20a84dd92188cf42a98d7cdc0b08c3) | N/A |
| Zastosowanie trybu „kliknij–kliknij” w narzędziach obracania i przesuwania znaczników | nie zgłoszono | [Zatwierdzenie 00a3a6b8057f96dfa6c37943427a276cd3a5065d](https://github.com/qgis/QGIS/commit/00a3a6b8057f96dfa6c37943427a276cd3a5065d) | N/A |
| Zapobieganie długotrwałym zawieszeniom interfejsu, gdy dla warstwy zdefiniowano skomplikowane akcje | nie zgłoszono | [Zatwierdzenie 9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668](https://github.com/qgis/QGIS/commit/9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668) | Zbyt ryzykowne |
| Zapewnienie użycia wyrażenia wyświetlania w narzędziu akcji na mapie zamiast surowych identyfikatorów obiektów | nie zgłoszono | [Zatwierdzenie e304d4d7e3eae0f48f336c7eb34542be6055df5d](https://github.com/qgis/QGIS/commit/e304d4d7e3eae0f48f336c7eb34542be6055df5d) | Niski priorytet |
| Poprawa wygody konfiguracji świateł w scenie 3D i usunięcie niejasności w interfejsie | nie zgłoszono | [Zatwierdzenie 3019b82100d4fc405f64cebcddf9aaae253c4293](https://github.com/qgis/QGIS/commit/3019b82100d4fc405f64cebcddf9aaae253c4293) | N/A |
| Naprawa błędu uniemożliwiającego zaznaczanie obiektów o nieprawidłowych geometriach | [#38460](https://github.com/qgis/QGIS/issues/38460) | [Zmiana 22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d](https://github.com/qgis/QGIS/commit/22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d) | N/A |
| Udostępniono zakładkę metadanych dla warstw siatki | nie zgłoszono | [Zmiana 9482b1be70f36f778f6a409847244c5ff8a6a739](https://github.com/qgis/QGIS/commit/9482b1be70f36f778f6a409847244c5ff8a6a739) | N/A |
| Naprawiono problem braku kodeków tekstowych w instalacjach dla systemu Windows | [#36871](https://github.com/qgis/QGIS/issues/36871) | [Zmiana c3ca85e60bec73056bd87c426fd71c8f578363cb](https://github.com/qgis/QGIS/commit/c3ca85e60bec73056bd87c426fd71c8f578363cb) | Zbyt ryzykowne |
| Zrezygnowano z wymuszania rasteryzacji całej mapy w układzie tylko dlatego, że jedna warstwa wektorowa ma krycie inne niż 100% | nie zgłoszono | [Zmiana 2d15a4cfad6c732cf640fbb0eabd625856b643ca](https://github.com/qgis/QGIS/commit/2d15a4cfad6c732cf640fbb0eabd625856b643ca) | Zbyt ryzykowne |
| Dostosowano wygląd właściwości warstw siatki do wyglądu właściwości innych typów warstw | nie zgłoszono | [Zmiana 3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac](https://github.com/qgis/QGIS/commit/3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac) | N/A |
| Przyspieszono algorytm triangulacji siatki przez wyeliminowanie wielu zbędnych operacji odłączania danych QVector | nie zgłoszono | [Zmiana 46ef391a7acf10515a11c19b69fafa4548046448](https://github.com/qgis/QGIS/commit/46ef391a7acf10515a11c19b69fafa4548046448) | N/A |
| Nie pozwalaj użytkownikom ustawiać siatki ani NMT jako terenu 3D bez wybrania warstwy wysokościowej; zamiast tego wyświetlaj przyjazne ostrzeżenie | nie zgłoszono | [Zmiana 0d9f1da846c70764fa6840309b5460f713b30e1f](https://github.com/qgis/QGIS/commit/0d9f1da846c70764fa6840309b5460f713b30e1f) | N/A |
| Zapobiegaj otwieraniu okna dialogowego konfiguracji mapy 3D z początkowo niezsynchronizowanym wyborem panelu | nie zgłoszono | [Zmiana 8b6477208f3c34e228734f7c04d32625965c48ed](https://github.com/qgis/QGIS/commit/8b6477208f3c34e228734f7c04d32625965c48ed) | N/A |
| Napraw błąd powodujący, że menu nie pojawia się po kliknięciu pozycji \'dodaj\' w oknie dialogowym menedżera stylów, gdy aktywna jest zakładka palet kolorów | nie zgłoszono | [Zmiana a085ce84b81a46896c9f00ee64eccaea63dad29a](https://github.com/qgis/QGIS/commit/a085ce84b81a46896c9f00ee64eccaea63dad29a) | N/A |
| Napraw błąd powodujący, że próba utworzenia nowej palety kolorów z pierwszej strony okna dialogowego menedżera stylów nie daje żadnego efektu | nie zgłoszono | [Zmiana 34fb646f7ab69f20072b4d74ebec0595054089d7](https://github.com/qgis/QGIS/commit/34fb646f7ab69f20072b4d74ebec0595054089d7) | N/A |
| \[przetwarzanie\] Napraw błąd powodujący, że wygenerowane warstwy zapisane w GeoPackage zawsze zgłaszają liczbę obiektów równą 0 | nie zgłoszono | [Zmiana 0675d99b34ee209a09857dfcba47cb5a92f55154](https://github.com/qgis/QGIS/commit/0675d99b34ee209a09857dfcba47cb5a92f55154) | Zbyt ryzykowne |
| Napraw nieprawidłowe przypisywanie widżetów formularza przez algorytm Importuj zdjęcia z geotagami podczas zapisywania wyników do GPKG | nie zgłoszono | [Zmiana ff336ade18f4d6b307e4ed0e98fee77ee11a157c](https://github.com/qgis/QGIS/commit/ff336ade18f4d6b307e4ed0e98fee77ee11a157c) | [PR #39563](https://github.com/qgis/QGIS/pull/39563) |
| \[przetwarzanie\] Zapewnij przekazywanie driverName do QgsVectorLayerExporter, aby podczas zapisywania wyników w GeoPackage można było stosować optymalizacje specyficzne dla GPKG | nie zgłoszono | [Zmiana 501c63feb3887e18da35188062546186d8a767ac](https://github.com/qgis/QGIS/commit/501c63feb3887e18da35188062546186d8a767ac) | Zbyt ryzykowne |
| Zaktualizuj teksty i interfejs użytkownika dotyczące ustawienia nadpisywania układu współrzędnych warstwy | [#32101](https://github.com/qgis/QGIS/issues/32101) | [Zmiana 06cfdd9563b15d8fbb27aee94b83d1b15773df77](https://github.com/qgis/QGIS/commit/06cfdd9563b15d8fbb27aee94b83d1b15773df77) | N/A |
| Użyj właściwego edytora kodu SQL w widżecie podglądu filtra we właściwościach warstwy wektorowej, nie wyświetlaj filtra jako nieaktywnego | nie zgłoszono | [Zmiana 0f4270cfe600e77f09db7727bd3ba965be7acb0e](https://github.com/qgis/QGIS/commit/0f4270cfe600e77f09db7727bd3ba965be7acb0e) | N/A |
| Napraw wyświetlanie literałów logicznych w dokumentacji dox/PyQGIS | nie zgłoszono | [Zmiana 746ee315bd0a4140f6e84617d547cc89103f79aa](https://github.com/qgis/QGIS/commit/746ee315bd0a4140f6e84617d547cc89103f79aa) | N/A |
| Przyspiesz sprawdzanie poprawności geometrii w QGIS | nie zgłoszono | [Zmiana 2a15c3b0a4a631db1b55ac7e46256fdbd89949f9](https://github.com/qgis/QGIS/commit/2a15c3b0a4a631db1b55ac7e46256fdbd89949f9) | Zbyt ryzykowne |
| \[przetwarzanie\] Poprawiono odrzucanie wartości pola fid podczas uruchamiania algorytmów z flagą RegeneratePrimaryKey w trybie edycji w miejscu | [#37761](https://github.com/qgis/QGIS/issues/37761), [#33816](https://github.com/qgis/QGIS/issues/33816) | [Zmiana db7b97705967041d4eaca7e7f69cbf49f5692aef](https://github.com/qgis/QGIS/commit/db7b97705967041d4eaca7e7f69cbf49f5692aef) | Zbyt ryzykowne |
| \[przetwarzanie\] W komunikacie o nieprawidłowym obiekcie uwzględniono także nazwę warstwy | [#26664](https://github.com/qgis/QGIS/issues/26664) | [Zmiana a53bb3d49b59a3f814d862f30202ff156f74d6bc](https://github.com/qgis/QGIS/commit/a53bb3d49b59a3f814d862f30202ff156f74d6bc) | Zbyt ryzykowne |
| Umożliwiono rozwijanie plików xls, ods, gpx, pdf w przeglądarce, aby można było naprawiać źródła warstw dla tych typów plików | nie zgłoszono | [Zmiana 252976b739527e213f5d1c8c98a345911dfeab32](https://github.com/qgis/QGIS/commit/252976b739527e213f5d1c8c98a345911dfeab32) | N/A |
| \[przetwarzanie\] Naprawiono błąd, przez który algorytm \"Podziel liniami\" mógł utknąć w nieskończonej pętli | nie zgłoszono | [Zmiana 05645b320d8547f50a308843e961e343c383036d](https://github.com/qgis/QGIS/commit/05645b320d8547f50a308843e961e343c383036d) | Zbyt ryzykowne |
| Wyłączono wyświetlanie ostrzeżeń i komunikatów o kaskadowym usuwaniu obiektów, jeśli usuwane złączone obiekty pochodziły z warstwy pomocniczej | nie zgłoszono | [Zmiana 8c79b94fcc14e41d4442a018554e889f81b8e080](https://github.com/qgis/QGIS/commit/8c79b94fcc14e41d4442a018554e889f81b8e080) | N/A |
| Naprawiono awarię w panelu cofania podczas czyszczenia projektu/zamykania QGIS | [#38157](https://github.com/qgis/QGIS/issues/38157) | [Zmiana d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8](https://github.com/qgis/QGIS/commit/d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8) | [Zmiana 5c97ff66dd90d450a1ec60583da9626c14c9c08c](https://github.com/qgis/QGIS/commit/5c97ff66dd90d450a1ec60583da9626c14c9c08c) |
| Naprawiono niedziałające skróty kopiowania/wklejania/zaznaczania wszystkiego, gdy zaznaczone jest drzewo warstw | [#38849](https://github.com/qgis/QGIS/issues/38849) | [Zmiana 02d7afae3f8699e83efacc781d3266700397d8b8](https://github.com/qgis/QGIS/commit/02d7afae3f8699e83efacc781d3266700397d8b8) | N/A |
| Naprawiono błąd powodujący, że edytowane i nowe obiekty przestały być prawidłowo cieniowane odpowiednim kolorem w widoku listy obiektów | nie zgłoszono | [Zmiana a195b056624c2fabe231be7c0e96c3d63e052e5b](https://github.com/qgis/QGIS/commit/a195b056624c2fabe231be7c0e96c3d63e052e5b) | Zbyt ryzykowne/niski priorytet |
| ZAWSZE wczytuj wtyczkę przetwarzania w narzędziu qgis_process | [#37989](https://github.com/qgis/QGIS/issues/37989) | [Zmiana bc0df6d25e929a575d0821208f7d187737d80709](https://github.com/qgis/QGIS/commit/bc0df6d25e929a575d0821208f7d187737d80709) | N/A |
| Dodano opcję \--json do narzędzia qgis_process | <https://github.com/paleolimbot/qgisprocess/issues/21> | [Zmiana fc8d916b8dd444b3edaee3c18ec308e74a9bb91e](https://github.com/qgis/QGIS/commit/fc8d916b8dd444b3edaee3c18ec308e74a9bb91e) | N/A |
| Ujednolicono wygląd i zachowanie wszystkich edytorów kodu w QGIS | nie zgłoszono | (wiele) | N/A |
| Podczas tworzenia układu współrzędnych z WKT, jeśli WKT zawiera osadzoną nazwę układu współrzędnych, jest ona poprawnie wykorzystywana do ustawienia opisu QgsCoordinateReferenceSystem | nie zgłoszono | [Zmiana 9a35b27630982d63101c57c3e3440dcbf1a7786f](https://github.com/qgis/QGIS/commit/9a35b27630982d63101c57c3e3440dcbf1a7786f) | Możliwe po dalszych testach przeprowadzonych przez użytkowników |
| Znacznie przyspieszono działanie skryptów wysyłających wiele osobnych żądań pobrania obiektów do warstwy obsługiwanej przez dostawcę danych w pamięci | nie zgłoszono | [Zmiana 1d2bb41752c51e6c9b84124a1ce1599d3d42b41c](https://github.com/qgis/QGIS/commit/1d2bb41752c51e6c9b84124a1ce1599d3d42b41c) | Zbyt ryzykowne |
| \[konsola\] Naprawiono błąd powodujący wyjątek podczas uruchamiania skryptów | nie zgłoszono | [Zmiana 5c8013df6129a2bc06d25a98ff20dbf27621bff5](https://github.com/qgis/QGIS/commit/5c8013df6129a2bc06d25a98ff20dbf27621bff5) | N/A |
| \[układy\] Naprawiono dopasowywanie rozmiaru elementów etykiet wielowierszowych do rozmiaru ich tekstu | nie zgłoszono | [Zmiana 6829e6351e1dab18f1fa0c0443107eb7617794c7](https://github.com/qgis/QGIS/commit/6829e6351e1dab18f1fa0c0443107eb7617794c7) | Zbyt ryzykowne |
| Poprawiono wygląd dokumentacji PyQGIS dla funkcji zwracających wiele wartości | nie zgłoszono | [Zmiana 0001ec27a43cbf4c99d1525c3c5f75183e96f5c3](https://github.com/qgis/QGIS/commit/0001ec27a43cbf4c99d1525c3c5f75183e96f5c3) | N/A |
| \[przetwarzanie\] Przy wywołaniu processing.run() zamiast ogólnego wyjątku \"coś poszło nie tak\" zgłaszany jest odpowiedni wyjątek z opisem | nie zgłoszono | [Zmiana 2207c30a247e5907a12185165b4bd220e255bbdc](https://github.com/qgis/QGIS/commit/2207c30a247e5907a12185165b4bd220e255bbdc) | Zbyt ryzykowne |
| \[przetwarzanie\] Naprawiono wykonywanie algorytmu \"Eliminuj zaznaczenie\" za pomocą Pythona | [#38808](https://github.com/qgis/QGIS/issues/38808) | [Zmiana ee7bea2305253fd276a69c25bb5d308942dcb190](https://github.com/qgis/QGIS/commit/ee7bea2305253fd276a69c25bb5d308942dcb190) | Zbyt ryzykowne |
| \[3d\] Naprawiono awarię występującą, gdy nie można utworzyć bufora obiektu liniowego | nie zgłoszono | [Zmiana f6eed85729a8cbf913155ae16df7499f688ba0fa](https://github.com/qgis/QGIS/commit/f6eed85729a8cbf913155ae16df7499f688ba0fa) | [Zmiana d4c963e1c2fdc497dba038896caf2b3f975240ff](https://github.com/qgis/QGIS/commit/d4c963e1c2fdc497dba038896caf2b3f975240ff) |
| Naprawiono nieprawidłowe skalowanie niestandardowych wzorów obrysu, gdy szerokość obrysu jest określona przez dane | [#39201](https://github.com/qgis/QGIS/issues/39201) | [Zmiana 03fdc0cd7992a7883183704cd68506f32afe9ca3](https://github.com/qgis/QGIS/commit/03fdc0cd7992a7883183704cd68506f32afe9ca3) | Zbyt ryzykowne |
| Umożliwiono zmianę szerokości kolumn w tabeli transformacji układów odniesienia | [#39169](https://github.com/qgis/QGIS/issues/39169) | [Zmiana 1cd5a3358b235f67b6b4d95331ce561e9f8cb715](https://github.com/qgis/QGIS/commit/1cd5a3358b235f67b6b4d95331ce561e9f8cb715) | N/A |
| Naprawiono błędne wyświetlanie ustawień dla niewłaściwych typów warstw w oknie dialogowym etykietowania | [#39168](https://github.com/qgis/QGIS/issues/39168) | [Zmiana 2e948884c029c9f79639201943ec4bc36dba3573](https://github.com/qgis/QGIS/commit/2e948884c029c9f79639201943ec4bc36dba3573) | N/A |
| \[przetwarzanie\] Naprawiono zgłaszanie błędów z okna dialogowego przetwarzania wsadowego | [#39197](https://github.com/qgis/QGIS/issues/39197) | [Zmiana 5243a8594cc39540f2c01201415633801a22ff43](https://github.com/qgis/QGIS/commit/5243a8594cc39540f2c01201415633801a22ff43) | N/A |
| \[przetwarzanie\] Naprawiono awarię podczas zmiany nazwy gałęzi warunkowej w Projektancie modeli | [#39053](https://github.com/qgis/QGIS/issues/39053) | [Zmiana ddae53b7b789467bf17b21d6f4b884e827fbd3c5](https://github.com/qgis/QGIS/commit/ddae53b7b789467bf17b21d6f4b884e827fbd3c5) | N/A |
| \[przetwarzanie\] Naprawiono awarię w narzędziu Projektowanie modelu, gdy algorytm potomny zawiera ukryte parametry | nie zgłoszono | [Zmiana f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0](https://github.com/qgis/QGIS/commit/f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0) | N/A |
| Zapewniono traktowanie True/False jako słów kluczowych Pythona w edytorze kodu Pythona | nie zgłoszono | [Zmiana 5f661045c078b7938550c2c9d0798664c6f65f5a](https://github.com/qgis/QGIS/commit/5f661045c078b7938550c2c9d0798664c6f65f5a) | N/A |
| QGIS nie zamyka się już bez ostrzeżenia przy niezapisanych zmianach w edytorach skryptów konsoli | [#38529](https://github.com/qgis/QGIS/issues/38529) | [Zmiana 9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9](https://github.com/qgis/QGIS/commit/9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9) | Zbyt ryzykowne |
| Naprawiono błąd, przez który upuszczenie pliku .py ze skryptem algorytmu przetwarzania w QGIS nie uruchamiało już algorytmu | nie zgłoszono | [Zatwierdzenie 64bf347d7e1d664fc674c5ca602ce6c4bedecdf9](https://github.com/qgis/QGIS/commit/64bf347d7e1d664fc674c5ca602ce6c4bedecdf9) | N/A |
| Naprawiono problem, w którym panel dziennika komunikatów zakłócał działanie innych paneli umieszczonych w tym samym obszarze | [#31955](https://github.com/qgis/QGIS/issues/31955) | [Zmiana 384f6a1d9257a05eaa58942921c94f1dd4941cd3](https://github.com/qgis/QGIS/commit/384f6a1d9257a05eaa58942921c94f1dd4941cd3) | Zbyt ryzykowne |
| Podczas przywracania niestandardowego układu współrzędnych z XML przywróć również jego wcześniej zapisaną nazwę, nawet jeśli układ NIE odpowiada żadnemu z układów współrzędnych zdefiniowanych przez użytkownika w profilu QGIS | nie zgłoszono | [Zmiana e6d316ace7031821e04ca625e35f7c2c4d57f639](https://github.com/qgis/QGIS/commit/e6d316ace7031821e04ca625e35f7c2c4d57f639) | Możliwe po dalszych testach przeprowadzonych przez użytkowników |
| Nie określaj poprawnych, lecz niestandardowych układów współrzędnych jako \"Nieznany układ współrzędnych\", lecz używaj określenia \"Niestandardowy układ współrzędnych\" | nie zgłoszono | [Zmiana d3833fd8d6c4b4f0673c4c2337044c224675185f](https://github.com/qgis/QGIS/commit/d3833fd8d6c4b4f0673c4c2337044c224675185f) | Możliwe po dalszych testach przeprowadzonych przez użytkowników |
| Popraw wydajność okna dialogowego przetwarzania wsadowego przy dużej liczbie plików | [#38987](https://github.com/qgis/QGIS/issues/38987) | [Zmiana 776768eb9f4ee2a8d13909b4ced5c175a0d05b3d](https://github.com/qgis/QGIS/commit/776768eb9f4ee2a8d13909b4ced5c175a0d05b3d) | Zbyt ryzykowne |
| Popraw działanie selektora układu współrzędnych i widżetów transformacji | nie zgłoszono | wiele | N/A |
| \[układy\] Używaj standardowego widżetu wyboru układu współrzędnych do wybierania układu współrzędnych siatki mapy | [#26548](https://github.com/qgis/QGIS/issues/26548) | [Zmiana 4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70](https://github.com/qgis/QGIS/commit/4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70) | Zbyt ryzykowne |
| \[układy\] Przy wyborze układu współrzędnych dla elementu mapy nie pokazuj u góry okna dialogowego mylącej opcji braku układu współrzędnych | nie zgłoszono | [Zmiana c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad](https://github.com/qgis/QGIS/commit/c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad) | Zbyt ryzykowne |
| Naprawiono błędne wyświetlanie komunikatu \"warstwa nie ma układu współrzędnych\" u góry wielu okien dialogowych wyboru odwzorowania | nie zgłoszono | [Zmiana c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c](https://github.com/qgis/QGIS/commit/c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c) | Zbyt ryzykowne |
| Naprawiono awarię podczas edycji stylu i otwierania projektu | [#38920](https://github.com/qgis/QGIS/issues/38920) | [Zmiana 67ec244864ca6f9290e1f35a1a0c60b4888fe686](https://github.com/qgis/QGIS/commit/67ec244864ca6f9290e1f35a1a0c60b4888fe686) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/ecf96231aefa5628539f0b63ca313ea8b20c9548 |
| Zapobieżono wyświetlaniu ostrzeżenia Qt podczas przeciągania obiektu niebędącego kolorem nad przyciskami kolorów | nie zgłoszono | [Zmiana fd771bba68da84b1ce8023898b9662b5dc619693](https://github.com/qgis/QGIS/commit/fd771bba68da84b1ce8023898b9662b5dc619693) | N/A |
| Naprawiono przesunięcie położenia obiektów w GeoPDF przy korzystaniu z geograficznego układu współrzędnych w dużych skalach | [#37755](https://github.com/qgis/QGIS/issues/37755) | [Zatwierdzenie 0b77f187ec5a14651457fd07f306cba2511fb854](https://github.com/qgis/QGIS/commit/0b77f187ec5a14651457fd07f306cba2511fb854) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/b705d29c73e81fe87e2e301c7028e5e659d80364 |
| Naprawiono błąd powodujący powielanie metadanych ograniczeń po otwarciu właściwości warstwy | [#38916](https://github.com/qgis/QGIS/issues/38916) | [Zatwierdzenie 6a002573c00a8a8e11443eaca28b57a8ad6de4c0](https://github.com/qgis/QGIS/commit/6a002573c00a8a8e11443eaca28b57a8ad6de4c0) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/49260b8f1f4b1ddd9a25c7160f32570221f3989e |
| Naprawiono błąd powodujący uwzględnianie informacji wektorowych spoza obszaru zainteresowania przy eksporcie do PDF | [#38878](https://github.com/qgis/QGIS/issues/38878) | [Zatwierdzenie f3f226aa69a19b31dd8a1b83c82319528e061cfe](https://github.com/qgis/QGIS/commit/f3f226aa69a19b31dd8a1b83c82319528e061cfe) | Zbyt ryzykowne |
| \[układy\] Naprawiono błąd renderowania symbolu legendy polegający na nieuwzględnianiu skali powiązanej mapy, gdy rozmiar symbolu jest wyrażony w jednostkach mapy | [#38326](https://github.com/qgis/QGIS/issues/38326) | [Zatwierdzenie 426ee2120b33a8613f3e476da3c2eba0a00f65d7](https://github.com/qgis/QGIS/commit/426ee2120b33a8613f3e476da3c2eba0a00f65d7) | N/A |
| Nie próbuj zapisywać pustych wyrenderowanych pierścieni/geometrii w plikach wyjściowych GeoPDF | nie zgłoszono | [Zatwierdzenie 96753cfd1b9e986841158675bda365e585c48c27](https://github.com/qgis/QGIS/commit/96753cfd1b9e986841158675bda365e585c48c27) | Możliwe po dalszych testach przeprowadzonych przez użytkowników |
| Poprawnie stosuj ustawienie wielkości liter wszędzie tam, gdzie używany jest QgsTextRenderer, nie tylko przy etykietowaniu | [#38898](https://github.com/qgis/QGIS/issues/38898) | [Zatwierdzenie e1ca83b2c24c51e7ff67a53278ffd2601c0459be](https://github.com/qgis/QGIS/commit/e1ca83b2c24c51e7ff67a53278ffd2601c0459be) | Zbyt ryzykowne |
| Napraw zgłaszanie wyjątku przez polecenie qgis_process list, gdy dostawca algorytmów przetwarzania jest aktywowany | [#38862](https://github.com/qgis/QGIS/issues/38862) | [Zatwierdzenie 772181bc16820d7dd5ee8d967355dbdfde5a8efe](https://github.com/qgis/QGIS/commit/772181bc16820d7dd5ee8d967355dbdfde5a8efe) | N/A |
| Radykalne przyspieszenie wywoływania niektórych często używanych metod z PyQGIS | nie zgłoszono | [Zatwierdzenie d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca](https://github.com/qgis/QGIS/commit/d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca) | Zbyt ryzykowne |
| \[przetwarzanie\] Naprawiono wyświetlanie niektórych znaków jako encji HTML w dzienniku przetwarzania | [#37934](https://github.com/qgis/QGIS/issues/37934) | [Zmiana 965595d25bd0a69875ba8a405d3b365bedfe2a12](https://github.com/qgis/QGIS/commit/965595d25bd0a69875ba8a405d3b365bedfe2a12) | N/A |
| Poprawiono nieprawidłową wielkość liter w tytule okna dialogowego nadawania nazwy nowemu układowi | nie zgłoszono | [Zmiana 92d0ec59a1c26c4ac33d35b9e6c93344845eddca](https://github.com/qgis/QGIS/commit/92d0ec59a1c26c4ac33d35b9e6c93344845eddca) | N/A |
| Dodano nową opcję zmiany wielkości liter \"Zapis tytułowy\" i zmieniono mylącą nazwę opcji \"Pierwsza litera wielka\" na Wymuś wielką pierwszą literę | [#16539](https://github.com/qgis/QGIS/issues/16539) | [Zmiana 484ba6f979cdcaabffe823c72b35b57d1b1c7aad](https://github.com/qgis/QGIS/commit/484ba6f979cdcaabffe823c72b35b57d1b1c7aad) | N/A |
| Dodano kategorię Legenda do widżetów wyboru stylu i umożliwiono zapisywanie i przywracanie ustawień legendy w formacie QML | [#37683](https://github.com/qgis/QGIS/issues/37683) | [Zmiana f018252023275f95c167d7f308d05c8819d6db0b](https://github.com/qgis/QGIS/commit/f018252023275f95c167d7f308d05c8819d6db0b) | Zbyt ryzykowne |
| Naprawiono opcję \[Styl\] Eksportuj \--\> Zapisz jako plik stylu warstwy QGIS tak, aby umożliwiała wybór kategorii stylu (i formatu wyjściowego) | [#29145](https://github.com/qgis/QGIS/issues/29145) | [Zatwierdzenie 1ad2e78735e57cef218a7470d7eec645c2f45263](https://github.com/qgis/QGIS/commit/1ad2e78735e57cef218a7470d7eec645c2f45263) | Zbyt ryzykowne |
| \[przeglądarka\] Poprawiono zapisywanie stanu rozwinięcia węzła podczas zamykania QGIS | nie zgłoszono | [Zatwierdzenie 2eff061bf3cdcb3f36956e43098adfcb0359b5eb](https://github.com/qgis/QGIS/commit/2eff061bf3cdcb3f36956e43098adfcb0359b5eb) | Zbyt ryzykowne |
| \[przeglądarka\] Pliki GPKG i inne typy kontenerów można przeciągać na mapę, aby dodawać z nich warstwy | nie zgłoszono | [Zatwierdzenie 0234d4e9e10f3fbb5732f66e00eebd038f502ab0](https://github.com/qgis/QGIS/commit/0234d4e9e10f3fbb5732f66e00eebd038f502ab0) | Zbyt ryzykowne |
| Nie pytaj o układ współrzędnych dla warstw adnotacji | [#38739](https://github.com/qgis/QGIS/issues/38739) | [Zatwierdzenie 15975c1d5191933311d81a494d87806f4e73ce57](https://github.com/qgis/QGIS/commit/15975c1d5191933311d81a494d87806f4e73ce57) | N/A |
| Naprawiono odczyt zapisanego pliku mapy kolorów, gdy etykieta elementu zawiera przecinek | [#24112](https://github.com/qgis/QGIS/issues/24112) | [Zatwierdzenie 252149375c750d6a8f1ee281c1cc9d03de272170](https://github.com/qgis/QGIS/commit/252149375c750d6a8f1ee281c1cc9d03de272170) | Zbyt ryzykowne |
| Naprawiono nieprawidłowe przywracanie ustawień diagramów podczas wczytywania pliku QML | [#35343](https://github.com/qgis/QGIS/issues/35343) | [Zmiana 4668927ce432b198b3c572535ff234343c5042f5](https://github.com/qgis/QGIS/commit/4668927ce432b198b3c572535ff234343c5042f5) | Zbyt ryzykowne |
| Naprawiono błąd, przez który nie można już było wklejać kolorów z ciągów tekstowych | nie zgłoszono | [PR #39561](https://github.com/qgis/QGIS/pull/39561) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
