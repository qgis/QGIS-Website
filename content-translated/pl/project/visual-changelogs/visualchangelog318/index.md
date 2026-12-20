---
HasBanner: false
draft: false
releaseDate: '2021-02-19'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.18
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.18{#changelog318 }
![obraz1](images/projects/606afcefcc3f5fd4ff00db9b4cb04b22485044db.png)

Data wydania: 2021-02-19

Po bogatych w funkcje wydaniach [QGIS 3.14](https://qgis.org/en/site/forusers/visualchangelog314/) i [QGIS 3.16](https://qgis.org/en/site/forusers/visualchangelog316/) QGIS 3.18 wprowadza wiele ulepszeń i nowych funkcji, w tym długo oczekiwaną natywną obsługę chmur punktów w QGIS! Dzięki wysiłkom firm [Lutra](https://www.lutraconsulting.co.uk/), [North Road](https://north-road.com/) i [Hobu](https://hobu.co/) QGIS może teraz importować i renderować dane chmur punktów w różnych formatach, korzystając z otwartej biblioteki PDAL. Wprowadzenie tej funkcji było możliwe dzięki sukcesowi [kampanii finansowania społecznościowego](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) i nie byłoby możliwe bez wsparcia społeczności QGIS oraz współtwórców. Dziękujemy wszystkim, którzy przyczynili się do osiągnięcia tego niezwykłego kamienia milowego!

QGIS Desktop 3.18 żegna się z dostawcą bazy danych DB2, a jednocześnie wprowadza obsługę systemu baz danych SAP HANA dla jego użytkowników.

W ekosystemie QGIS również pojawiły się interesujące zmiany w postaci [QGIS HUB](https://plugins.qgis.org/), czyli rozszerzenia witryny wtyczek, która umożliwia teraz udostępnianie tworzonych przez społeczność [stylów](https://plugins.qgis.org/styles/), [projektów](https://plugins.qgis.org/geopackages/), a nawet [modeli przetwarzania](https://plugins.qgis.org/models/).

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/Yeo6sXVpXvA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Chcielibyśmy również serdecznie podziękować programistom, autorom dokumentacji, testerom i wszystkim tak licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcecie poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyjcie na [QGIS.ORG](https://www.qgis.org/) i dołączcie do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt duże i małe kwoty, można znaleźć na naszej [liście darczyńców](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, szczegóły znajdziesz na naszej [stronie członkostwa wspierającego](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — wszystkim naszym sponsorom bardzo dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania niezależnie od sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Interfejs użytkownika
### Funkcja: Ukrywanie atrybutów pochodnych w wynikach identyfikacji
Dotychczas narzędzie *Identyfikuj* w QGIS Desktop wyświetlało wiele atrybutów pochodnych, takich jak informacje o geometrii. Choć są one niezwykle cenne, w wielu zastosowaniach okazują się zbyt szczegółowe. Użytkownicy będą teraz mogli włączać i wyłączać wyświetlanie atrybutów pochodnych, aby uzyskać bardziej zwięzły widok wyników identyfikacji.

![obraz2](images/entries/96178054-1aa78d80-0f2f-11eb-8d75-299bfd6aa73e.webp)

![obraz3](images/entries/c9eea14d2c01670795967bd1e42fcb8777330718.webp)

Tę funkcję opracował [Richard Duivenvoorde](https://api.github.com/users/rduivenvoorde)
### Funkcja: Zamykanie wszystkich zakładek naraz w interfejsie dziennika komunikatów
W QgsMessageLogViewer dodano do menu kontekstowego panelu przeglądarki dziennika polecenie **\"Wyczyść zakładkę i zamknij pozostałe\"**, które pozwala szybciej uporządkować interfejs podczas debugowania.

![obraz4](images/entries/5adbd9ce0bfeb73ec308ed003603aacceab728d4.webp)

Tę funkcję opracował [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Funkcja: API dla widżetów źródeł warstw
W interfejsie graficznym dostawcy danych dodano API, które umożliwia dostawcy utworzenie własnego widżetu udostępniającego ustawienia pozwalające dostosować i zmienić źródło warstwy. Na przykład dostawca warstw opartych na plikach mógłby udostępniać widżet do wyboru nowej ścieżki pliku, a dostawca danych online — widżety do zmiany hosta lub danych uwierzytelniania.

Dodano dwie implementacje tego rozwiązania:
1. Widżet wyboru pliku dla warstw GDAL opartych na plikach.
2. Widżet do dostosowywania właściwości warstw XYZ.

![obraz5](images/entries/24c8af6d1314e7a22f8f70a7628f3aeae9b3ce1a-1.webp)

![obraz6](images/entries/14df1b85a3e3ada3024a39499a245bbdd7e2ca64-1.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Graficzny interfejs użytkownika dla dynamicznych grafik SVG
QGIS obsługuje teraz dynamiczne elementy grafiki wektorowej w formacie SVG, zgodnie z opisem w [QEP #199](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/199). Umożliwia to QGIS dynamiczne zastępowanie atrybutów lub wartości węzłów w kodzie XML grafiki SVG i stosowanie wartości opartych na danych do elementów SVG. W QGIS Desktop dodano ponadto edytor z graficznym interfejsem użytkownika, aby użytkownicy mogli właściwie korzystać z tej nowej funkcjonalności.

![obraz7](images/entries/c6d55ffc6be5f0e4962d9b971cac6e54ab316717.webp)

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: Powiększanie do wielu warstw
Funkcja \"Powiększ do warstwy\", dostępna w menu kontekstowym, menu Widok oraz na pasku narzędzi Nawigacja mapy, pozwala teraz powiększyć widok do zasięgu wszystkich warstw zaznaczonych w drzewie warstw.

![obraz8](images/entries/101234295-f1cc8a80-368b-11eb-9b52-8f42a4f994a2.gif)

Tę funkcję opracował [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Funkcja: Powiększanie i przesuwanie do zaznaczenia na wielu warstwach
Funkcje \"Powiększ do zaznaczenia\" i \"Przesuń mapę do zaznaczenia\", dostępne w menu kontekstowym, menu Widok lub przyborniku Nawigacja mapy, umożliwiają teraz przejście do zasięgu zaznaczenia na warstwach wybranych w drzewie warstw.

![obraz9](images/entries/a76fca5cfc367779584da0655cd18474e4518329-1.gif)

Tę funkcję opracował [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Funkcja: Powiększanie i pomniejszanie przez obracanie rolki myszy nad panelem przeglądu mapy
Użytkownicy mogą teraz powiększać i pomniejszać mapę za pomocą rolki myszy w panelu Przegląd mapy.

![obraz10](images/entries/77b55b4c85c9c4f5076b1a735f7971819cc2a2ee.gif)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Dostępność
### Funkcja: Ulepszona symulacja zaburzeń widzenia kolorów
Zmiana ta modyfikuje dotychczasową obsługę skali szarości oraz symulacji protanopii i deuteranopii opartych na LMS, dostosowując ją do metodologii stosowanej obecnie w Chromium i Firefoksie. QGIS używa teraz zaktualizowanych obliczeń luminancji w skali szarości (po zmianie nazwy na achromatopsję), wstępnie obliczonej macierzy protanopii (wcześniej pod nazwą „protanope”), wstępnie obliczonej macierzy deuteranopii (wcześniej pod nazwą „deuteranope”) oraz dodatkowego trybu tritanopii, który wykorzystuje podobnie wstępnie obliczoną macierz.

Tę funkcję opracował [Will Cohen](https://api.github.com/users/willcohen)
### Funkcja: Widżet obrotu w narzędziu Georeferencja
Widok w narzędziu Georeferencja można teraz obracać, aby ułatwić umieszczanie punktów odniesienia. Jest to szczególnie przydatne w przypadku zeskanowanych obrazów, które mogą mieć różne orientacje.

![obraz11](images/entries/aba35ba4bb5ff0f2a8c1afcb55673e496efea18a.gif)

Tę funkcję opracował [uclaros](https://api.github.com/users/uclaros)
## Styl
### Funkcja: Krycie całego symbolu definiowane przez dane
Wcześniej można było ustawiać krycie kolorów poszczególnych warstw symbolu za pomocą wyrażeń opartych na danych, a teraz można ustawić takie wyrażenie, aby sterować kryciem całego symbolu.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Otwieranie galerii stylów z menedżera stylów
Interfejs menedżera stylów zawiera teraz przycisk otwierający [galerię stylów](https://plugins.qgis.org/styles/) w QGIS HUB.

![obraz12](images/entries/0d6dd72f8089ee52196001751451d42c7107fbe8.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Siatka
### Funkcja: Nowe algorytmy eksportu siatki
Dodano nowe ustawienia eksportu warstw siatki. Przy eksporcie siatki do warstwy wektorowej umożliwiają one:
- Eksport ścian
- Eksport krawędzi (siatka 1D)
- Eksport jako siatka

![obraz13](images/entries/4738ffe8180f8fc320cf464121ec10fc27bd4c33.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk)

Tę funkcję opracowała [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Funkcja: Natywny eksport warstw siatki
W poprzednich wersjach QGIS konieczne było korzystanie z wtyczki crayfish, jednak teraz tę funkcję włączono do rdzenia QGIS. Pozwala ona użytkownikom eksportować warstwy siatki do warstw wektorowych i dodawać wartość zestawu danych jako atrybut.

![obraz14](images/entries/41bdfc3d3c6afabc0e3e23986e42dbc22eb794df.gif)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk)

Tę funkcję opracowała [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Funkcja: Uproszczenie siatki dla 3D
Dane siatki można teraz upraszczać, określając poziom szczegółowości renderowania 3D. Poprawia to wydajność w przypadku złożonych zestawów danych i zapewnia płynniejszą pracę, gdy wymagana jest nawigacja w 3D.

![obraz15](images/entries/6461d329ef7d4936ddbc932b0bf96edcb071b398.gif)

Tę funkcję opracował [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Funkcja: Wiele natywnych algorytmów przetwarzania siatki
Z wtyczki crayfish przeniesiono szereg nowych algorytmów przetwarzania, w tym:
- Rasteryzuj warstwę siatki
- Eksportuj warstwice do warstw wektorowych
- Eksportuj przekrój poprzeczny do pliku tekstowego (csv)
- Eksport szeregów czasowych do pliku tekstowego (csv)

![obraz16](images/entries/3acf2cfe05dc7550f16e183026350914d028a6da.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk)

Tę funkcję opracowała [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
## Renderowanie
### Nowość: sposób renderowania \"Scalony obiekt\" dla warstw poligonowych i liniowych
Nowa opcja renderowania umożliwia \"scalenie\" obiektów powierzchniowych i liniowych w jeden obiekt przed renderowaniem, aby złożone symbole lub nakładające się obiekty były przedstawiane za pomocą jednolitego, ciągłego symbolu kartograficznego.

![obraz17](images/entries/4f1a29b4c0552c362d0bd87f3034af0ef07b642c.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Nowość: inteligentniejsze odświeżanie mapy
Wcześniej przy ponownym rysowaniu mapy podejmowano próbę narysowania od nowa wszystkich elementów w ramce. Renderowanie mapy zostało znacznie usprawnione i teraz podczas ponownego rysowania wykorzystywane są istniejące elementy ramki mapy. Prace te zrealizowano w ramach [QEP #181](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/181) i sfinansowano z programu grantowego QGIS na rok 2020.

Poniższa animacja przedstawia przebieg ponownego rysowania przed usprawnieniem:

![obraz18](images/entries/7d0a503ab9ae05427e42e2987335ef569c761a3e-1.gif)

Tę funkcję sfinansowano z [grantu QGIS 2020](https://qgis.org/)

Tę funkcję opracowała firma [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
## Funkcje 3D
### Funkcja: Cieniowanie EDL
Cieniowanie EDL to efekt przetwarzania końcowego, który porównuje głębokość każdego piksela (odległość od kamery) z głębokościami sąsiednich pikseli i uwydatnia krawędzie na podstawie obliczonych różnic.

Na zakładce ustawień zaawansowanych w oknie dialogowym konfiguracji widoku 3D dodano element konfiguracji EDL. Siła efektu EDL zwiększa kontrast, ułatwiając postrzeganie głębi (przy przybliżaniu może być konieczne dostosowanie siły efektu). Odległość EDL to odległość wykorzystywanych pikseli od piksela centralnego; jej zwiększenie powoduje pogrubienie krawędzi.

Cieniowanie EDL jest z założenia rozwiązaniem renderowania opartym na obrazie, podobnym do SSAO (okluzji otoczenia w przestrzeni ekranu), dlatego działa na całą scenę i nie rozróżnia chmur punktów ani zwykłych obiektów 3D.

![obraz19](images/entries/4e7b365e9e991bf06f15a3ad15ff50a0ac9692e2.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk)

Tę funkcję opracowała firma [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk)
### Funkcja: Kolory materiałów 3D definiowane na podstawie danych
Kolory materiałów 3D można teraz definiować na podstawie danych, co pozwala określać kolory obiektów za pomocą wartości atrybutu lub wyrażenia.

Poligony można obecnie renderować przy użyciu wielu typów materiałów, z których każdy ma odrębny wygląd i konfigurację kolorów:
- Materiał realistyczny (Phong) - obliczany przy użyciu 3 kolorów (rozproszenia, otoczenia, odbicia zwierciadlanego), z uwzględnieniem konfiguracji oświetlenia widoku 3D
- Materiał CAD (Gooch) - obliczany przy użyciu 4 kolorów (rozproszenia, ciepłego, chłodnego, odbicia zwierciadlanego), z pominięciem konfiguracji oświetlenia widoku 3D

Materiały z teksturami nie są obecnie obsługiwane.

![obraz20](images/entries/97449982-9da1ee00-1908-11eb-9276-32c863c3f6e1.webp)

![obraz21](images/entries/504010202dcff6a9b78450fedfa493b6e726b5c0.webp)

Tę funkcję sfinansowało [Kristianstad](https://www.kristianstad.se)

Funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Funkcja: Obsługa rzutu ortogonalnego 3D
QGIS oferuje teraz obsługę rzutu ortogonalnego scen 3D — funkcję często pożądaną w architekturze, archeologii i innych dziedzinach.

![obraz22](images/entries/7e43323cea578f6f50e83de6307c22bdef948f8d.gif)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Chmury punktów
### Funkcja: Obsługa chmur punktów
Dzięki udanej [zbiórce społecznościowej](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) na obsługę chmur punktów w QGIS inżynierowie z firm Lutra, North Road i Hobu mogli wprowadzić do QGIS możliwość importowania i renderowania danych chmur punktów.

Obejmuje to możliwość dodawania warstw chmur punktów do projektów QGIS, z obsługą formatu EPT, oraz renderowania ich w widokach 2D i 3D.

![obraz23](images/entries/3d87d5647d363b53b1a19ffd67de7406632df572.webp)

Finansowanie tej funkcji: [Obsługa danych chmur punktów w QGIS](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Tę funkcję opracowała firma [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
### Funkcja: Dodawanie chmur punktów do przeglądarki
Przeglądarka QGIS i interfejs zarządzania źródłami danych obsługują teraz podstawową strukturę warstw chmur punktów obsługiwanych przez PDAL.

![obraz24](images/entries/96aca5c2d2f428f0aa7fee0d11b5c8600c5c523c.webp)

Tę funkcję sfinansowano dzięki [zbiórce społecznościowej na obsługę danych chmur punktów w QGIS](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Tę funkcję opracowała firma [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Funkcja: Integracja Untwine z dostawcą danych PDAL
Możliwość generowania indeksu EPT dla (mniejszych) plików laz bezpośrednio w QGIS za pomocą biblioteki [untwine](https://github.com/hobu/untwine)

Tę funkcję sfinansowano w ramach [zbiórki społecznościowej na obsługę danych chmur punktów w QGIS](https://www.lutraconsulting.co.uk)

Tę funkcję opracowała firma [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
## Układy wydruku
### Funkcja: Legendy oparte na paletach gradientowych
Dodano nową klasę QgsColorRampLegendNode, która umożliwia tworzenie węzłów legendy opartych na paletach kolorów. Jest ona teraz używana dla warstw rastrowych korzystających z modułu renderującego w pseudokolorze z interpolacją liniową lub jednokanałowego modułu renderującego w skali szarości, a także dla chmur punktów korzystających z modułu renderującego opartego na palecie kolorów.

W legendzie układu element palety kolorów dziedziczy domyślną szerokość i wysokość symbolu legendy, ale można zmienić to zachowanie.

Uwzględniono etykiety minimalnej i maksymalnej wartości palety kolorów, które są renderowane z takimi samymi ustawieniami czcionki jak tekst pozostałych elementów legendy:

![obraz25](images/entries/86e6d57200857c701d9438eabe246289e74f5194-1.gif)

Wyrównanie etykiet będzie zgodne z ustawieniami legendy:

![obraz26](images/entries/7c80cc107b0e3fb1098d416834463478367b555e-1.gif)

Oczywiście elementy te będą też dobrze działać w legendach wielokolumnowych:

![obraz27](images/entries/145e2d7f00d3a2b33f383e3cbd808a6b21a792c4-1.gif)

![obraz28](images/entries/0dad8d8307a3c3fe1f5b28aa56790b307c090f33-1.gif)

Tę funkcję sfinansował [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Ulepszenia legendy palety kolorów
Elementy legendy palety kolorów obsługują teraz następujące ustawienia:
- Przedrostek i przyrostek tekstu palety kolorów
- Formatowanie liczb
- Kierunek palety kolorów
- Dostosowywanie formatowania tekstu
- Możliwość tworzenia poziomych pasków.

Użytkownicy mogą też dostosować te ustawienia dla konkretnego elementu legendy w układzie. Funkcja ta jest dostępna dla wszystkich elementów palet kolorów, w tym dla warstw rastrowych, chmur punktów lub warstw siatkowych.

![obraz29](images/entries/9a48f9d2970e50c7d4f70358b6cfd870033427a5-1.gif)

![obraz30](images/entries/fb52826e81fd08763c269aaab50ea0c25b7af9b8-1.gif)

Tę funkcję sfinansował [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Gotowe teksty dynamiczne
Nowe menu *Dodaj element -\> Tekst dynamiczny* zawiera gotowe wyrażenia tekstu dynamicznego, których użytkownicy mogą użyć do wstawienia etykiety automatycznie uzupełnianej odpowiednim wyrażeniem.

Na przykład użycie elementu tekstu dynamicznego **Nazwa układu** spowoduje wstawienie etykiety zawierającej wyrażenie \[% \@layout_name %\]. Ułatwia to użytkownikom poznanie i odnalezienie tej funkcji oraz zapewnia prosty sposób dostępu do dynamicznych atrybutów.

![obraz31](images/entries/c41a7d2a5ec018bfba237429aa5d125d11ad9310.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Wyrażenia
### Nowość: Opcjonalne formatowanie wyników UUID
Funkcja `uuid()` w wyrażeniach QGIS ma teraz parametr formatu ciągu znaków. Użytkownicy mają do dyspozycji różne ustawienia pozwalające określić format zwracanej wartości UUID, w tym:
- `uuid()`: **{0bd2f60f-f157-4a6d-96af-d4ba4cb366a1}**
- `uuid('WithoutBraces')`: **0bd2f60f-f157-4a6d-96af-d4ba4cb366a1**
- `uuid('Id128')`: **0bd2f60ff1574a6d96afd4ba4cb366a1**

![obraz32](images/entries/3f0471353b72cffc4b69defb87cea2d7a1c44017.webp)

Tę funkcję opracował [signedav](https://api.github.com/users/signedav)
### Nowość: Zmienna układu współrzędnych warstwy w wyrażeniach
Wyrażenia QGIS obsługują teraz zmienną *layer_crs*, która zwraca AuthID układu współrzędnych danej warstwy. Umożliwia to dynamiczne rozpoznawanie układu współrzędnych warstwy w wyrażeniach i wykonywanie transformacji bez konieczności ręcznego określania układu współrzędnych.

Tę funkcję opracował [Alex](https://api.github.com/users/roya0045)
### Nowość: Obsługa funkcji minimum, maksimum, większości, sumy, średniej i mediany dla tablic liczbowych
Wyrażenia QGIS zawierają teraz funkcje agregujące dla tablic, które umożliwiają łatwe pobieranie określonych wartości z tablicy do wykorzystania w elementach QGIS, takich jak symbolizacje. Wprowadzono następujące funkcje:
- array_min
- array_max
- array_majority
- array_sum
- array_mean
- array_median

Tę funkcję opracował [uclaros](https://api.github.com/users/uclaros)
### Nowość: Ujemny indeks w funkcji array_get
Funkcja array_get obsługuje teraz ujemne wartości indeksu.

Tę funkcję opracował [Alex](https://api.github.com/users/roya0045)
### Nowość: Dodanie funkcji map_credits
Dodano funkcję *map_credits*, która tworzy listę wszystkich tekstów z informacjami o autorstwie zawartych w metadanych warstw wyświetlanych w określonym elemencie mapy.

Na przykład:

    array_to_string( map_credits( 'Main Map' ) )
    
Zwraca rozdzieloną przecinkami listę informacji o autorstwie warstw wyświetlanych w elemencie układu \'Main Map\', np. \'CC-BY-NC, CC-BY-SA\'

Opcjonalny argument *include_layer_names* pozwala umieścić nazwy warstw przed informacjami o ich autorstwie:

    array_to_string( map_credits( 'Main Map',
       include_layer_names := true,
       layer_name_separator := ': ' ) )
    
Zwróciłoby to rozdzieloną przecinkami listę nazw warstw i informacji o ich autorstwie dla warstw wyświetlanych w elemencie układu \'Main Map\', np. \'Linie kolejowe: CC-BY-NC, Mapa podkładowa: CC-BY-SA\'

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Wektoryzacja
### Nowość: Menu kontekstowe do zaznaczania obiektów
Można teraz zaznaczać obiekty za pomocą menu kontekstowego w obszarze mapy. Kliknięcie mapy prawym przyciskiem myszy inteligentnie zidentyfikuje obiekty pod kursorem myszy i umożliwi dodanie dostępnych obiektów do bieżącego zaznaczenia lub usunięcie ich z niego. Gdy dostępnych jest wiele obiektów, może wystąpić krótkie opóźnienie, podczas którego system próbuje wyszukać dostępne obiekty, które będzie można zaznaczyć w podmenu. Użytkownicy mogą też po prostu użyć funkcji *zaznacz wszystko*, aby zaznaczyć wszystkie obiekty dostępne w danym miejscu.

![obraz33](images/entries/edec99086412445b929c0926f69600279e56d4fb.gif)

Tę funkcję sfinansowało [Kristianstad](https://www.kristianstad.se)

Funkcję opracowała firma [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Nowość: Dodanie ustawień trasowania krzywych do interfejsu użytkownika
Ustawienia trasowania krzywych [wprowadzono już wcześniej](https://github.com/qgis/QGIS/pull/37826), a teraz udostępniono je w interfejsie użytkownika, aby umożliwić stopniowe dostosowywanie ustawień w celu optymalizacji wyników podczas pozyskiwania danych o krzywych.

![obraz34](images/entries/29b75d5574181d5b7570090b9801ede92bec2fcd.webp)

Tę funkcję opracował [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Funkcja: Narzędzie do skalowania obiektów
Nowe narzędzie do digitalizacji umożliwia skalowanie zaznaczonych obiektów w trybie edycji. Implementację oparto na pracy [\@roya0045](https://github.com/roya0045) w ramach [#40650](https://github.com/qgis/QGIS/pull/40650).

![obraz35](images/entries/16ac8bca1e78da740dc8ea8b6b46a916f8f0b83d.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Zarządzanie danymi
### Funkcja: Nowy algorytm eksportu do arkusza kalkulacyjnego
Użytkownicy mogą eksportować wybrane warstwy wektorowe jako arkusze w nowym skoroszycie lub dołączać je jako dodatkowe arkusze do istniejącego skoroszytu

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Transformacja współrzędnych w narzędziu Georeferencja
Narzędzie Georeferencja przekształca teraz punkty danych do żądanego odwzorowania wyjściowego, zamiast używać układu współrzędnych widoku mapy do określania ich położenia. Daje to użytkownikom większą elastyczność i kontrolę podczas pozyskiwania punktów kontrolnych.

![obraz36](images/entries/50d4d1d6353ebfa251c53ea29c28821bf4c5ac18.gif)

Tę funkcję opracował [Alex](https://api.github.com/users/roya0045)
### Funkcja: Relacje polimorficzne/ System zarządzania dokumentami
Dostępny jest nowy graficzny interfejs użytkownika do zarządzania relacjami polimorficznymi, zaimplementowanymi jako część relacji dynamicznych opisanych w [QEP #79](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/79).

Przycisk \"Dodaj relację\" w oknie menedżera relacji ma teraz dodatkowe opcje dodawania i edycji relacji polimorficznych:

Opcje \"Dodaj relację polimorficzną\" i \"Edytuj relację polimorficzną\" otwierają to samo okno dialogowe, przy czym w drugim przypadku zostanie ono automatycznie wypełnione istniejącymi wartościami.

Po zapisaniu lista relacji jest wyświetlana jako widżet drzewa, w którym obiekty relacji wygenerowane dla relacji polimorficznej są widoczne jako elementy podrzędne. Nazw wygenerowanych relacji nie można zmieniać.

Relacje polimorficzne są przechowywane w projekcie i obecnie nie można ich eksportować.

![obraz37](images/entries/6628cd483a00a52f51cd963febd883d2756eb299.webp)

Tę funkcję opracował [Ivan Ivanov](https://api.github.com/users/suricactus)
## Formularze i widżety
### Funkcja: Miękkie i twarde ograniczenia w formularzach
Dotychczas niewypełnione pola wymagane całkowicie uniemożliwiały zapisanie formularza. Miękkie ograniczenia pozwalają powiadamiać użytkowników o pominięciu oczekiwanych informacji bez blokowania przesłania formularza. Twarde ograniczenia działają natomiast tak samo jak dotychczasowa funkcja \"pól wymaganych\" i uniemożliwiają przesłanie formularza, dopóki dane w danym polu nie zostaną poprawnie wprowadzone.

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk)

Tę funkcję opracowała firma [Lutra Consulting (Viktor Sklencar)](https://www.lutraconsulting.co.uk)
## Narzędzia analizy
### Funkcja: API geokodera Nominatim
QGIS zawiera teraz klasę geokodera korzystającą z API Nominatim, choć nie jest ona dostępna przez lokalizator ani jako algorytm. Implementacja klasy geokodera zapewnia zgodność z warunkami użytkowania Fundacji OpenStreetMap dzięki domyślnemu buforowaniu wyników i ograniczaniu częstotliwości żądań.

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Processing
### Funkcja: Możliwość użycia wyrażenia dla pól określających kolejność w algorytmie PointsToPath
`$id` można użyć jako wyrażenia dla pliku csv z uporządkowanymi wartościami, a do algorytmu PointsToPath dodano parametr `ORDER_EXPRESSION`.

Tę funkcję opracował [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funkcja: Nadpisywanie układu współrzędnych wyniku algorytmu „Przytnij raster według zasięgu”
W niektórych przypadkach algorytm **Przytnij raster według zasięgu** może zwracać obiekty bez określonego układu współrzędnych. Teraz można to zmienić, jawnie wymuszając dziedziczenie układu współrzędnych warstwy wejściowej przez wynik.

Tę funkcję opracował [rldhont](https://api.github.com/users/rldhont)
### Funkcja: Dodanie algorytmu \"Zachowaj pola\"
Umożliwia użytkownikom wybranie listy pól do zachowania. Wszystkie pozostałe pola zostaną usunięte z warstwy. Pomaga tworzyć elastyczne modele, w których wejściowe zestawy danych mogą zawierać różne pola, a zachować trzeba tylko określony ich podzbiór. Inspiracją do tych prac było zgłoszenie [#39114](https://github.com/qgis/QGIS/pull/39114)

![obraz38](images/entries/c02ae93517a537925c870d3a9d477cc26af5f9e7.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Odwołanie do parametru wspólnego pola dla wielu warstw
Parametry pól w narzędziach przetwarzania mogą obsługiwać przetwarzanie wspólnego pola dla wielu warstw wektorowych. Implementację zainspirowało zachowanie niektórych algorytmów przetwarzania w Orfeo ToolBox.

Tę funkcję opracował [Julien Cabieces](https://api.github.com/users/troopa81)
### Funkcja: Rozszerzenie importu zdjęć z geoznacznikami o exif_orientation
Narzędzie \"Importuj zdjęcia z geoznacznikami\" zostało zaktualizowane tak, aby wartość parametru exif_orientation była odczytywana i zapisywana w tabeli wynikowej. Dzięki temu podpowiedzi mapy i inne widżety HTML można skonfigurować tak, aby odpowiednio przekształcały zdjęcia i wyświetlały je poprawnie na podstawie wartości orientacji.

Tę funkcję opracował [Pelle Rosenbeck Gøeg](https://api.github.com/users/pellegoeg)
### Funkcja: Algorytm eksportu informacji o warstwie
Do panelu narzędzi przetwarzania dodano nowy algorytm o nazwie „Eksportuj informacje o warstwach”. Umożliwia on tworzenie warstwy poligonowej odpowiadającej zasięgowi warstwy lub warstw zdefiniowanych przez użytkownika, z dodatkowymi informacjami o warstwach dołączanymi jako atrybuty do każdego obiektu poligonowego. Obecnie zbierane informacje obejmują następujące elementy:
- Ukłąd współrzędnych
- Nazwa dostawcy
- Ścieżka do pliku
- Nazwa warstwy
- Filtr obiektór
- Streszczenie
- Źródło

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funkcja: Algorytmy obliczania percentyli i rang procentowych dla stosu komórek
Właściwości narzędzia przetwarzania **Statystyki komórek** odtworzono i zmodyfikowano na potrzeby trzech nowych algorytmów przetwarzania, które umożliwiają QGIS obliczanie statystyk komórek w sposób podobny do popularnych funkcji procentowych używanych w arkuszach kalkulacyjnych. Nowe algorytmy przetwarzania to:
- **Percentyl stosu komórek**
- **Ranga procentowa w stosie komórek na podstawie wartości**
- **Ranga procentowa w stosie komórek na podstawie warstwy rastrowej**

O ile algorytm percentyli umożliwia jedynie obliczanie percentyli na podstawie wejściowej wartości ułamkowej (z zakresu od 0 do 1), raster rang procentowych można obliczyć także na podstawie wejściowego rastra wartości. Daje to użytkownikowi możliwość obliczania rang procentowych dla poszczególnych komórek na podstawie wartości wejściowych pochodzących z zestawu danych (np. przykładowych warstw).

Wszystkie algorytmy udostępniają różne metody obliczania percentyli i rang procentowych:

**Percentyl:** - Najbliższa ranga - Interpolacja liniowa z uwzględnieniem krańców przedziału (zob. funkcja *PERCENTILE.INC* w LibreOffice i Microsoft Excel) - Interpolacja liniowa z wyłączeniem krańców przedziału (zob. funkcja *PERCENTILE.EXC* w LibreOffice i Microsoft Excel)

**Ranga procentowa:** - Interpolacja liniowa z uwzględnieniem krańców przedziału (zob. funkcja *PERCENTRANK.INC* w LibreOffice i Microsoft Excel) - Interpolacja liniowa z wyłączeniem krańców przedziału (zob. funkcja *PERCENTRANK.EXC* w LibreOffice i Microsoft Excel)

![obraz39](images/entries/febde74bab33bb165971509e90fb112c4b643001.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Funkcja: Algorytm przetwarzania „Punkty na linie”
Dodano natywny algorytm przetwarzania napisany w c++, który tworzy warstwy liniowe z warstw punktowych, podobnie jak istniejący algorytm *Punkty do ścieżki* napisany w Pythonie, ale z rozszerzoną funkcjonalnością:
- Dodano obsługę *sortowania naturalnego* ( \'10\' \> \'9\' )
- Zapobieganie tworzeniu nieprawidłowych linii z jednym wierzchołkiem
- Zapobieganie tworzeniu zamkniętych linii z dwoma wierzchołkami

Tę funkcję opracował [uclaros](https://api.github.com/users/uclaros)
## Opcje projektu i programu
### Funkcja: Ukryte warstwy
Projekty QGIS obsługują teraz ukryte warstwy, które mogą być częścią projektu, ale nie są widoczne w drzewie warstw.

Tę właściwość warstwy można skonfigurować na zakładce **Źródła danych** we właściwościach projektu; dostępna jest także obsługa filtrowania tekstowego przez API.

![obraz40](images/entries/95af3e621abc52bc04d94eca629279df2b987961.gif)

Tę funkcję sfinansowała **ARPA Piemonte**

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Własna definicja \"pełnego zasięgu\"
We właściwościach projektu dodano nową zakładkę \"Ustawienia widoku\" z opcją ręcznego określenia pełnego zasięgu projektu. Zdefiniowany tu zasięg będzie używany przy powiększaniu do pełnego zasięgu mapy zamiast obliczonego lub maksymalnego zasięgu wszystkich warstw. Pozwala to określić konkretny obszar zainteresowania dla projektu i nie ogranicza użytkownikowi możliwości dalszego \"oddalania\" widoku poza zdefiniowany zasięg.

![obraz41](images/entries/d0109e9db23e15765f201c3b292f23fa4230b608.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Włączanie i wyłączanie pamięci podręcznej sieci w QgsNetworkAccessManager
Pole wyboru w panelu rejestratora sieci pozwala teraz użytkownikom tymczasowo wyłączyć pamięć podręczną sieci, co przydaje się podczas debugowania aktywności sieciowej QGIS lub używania QGIS do testowania zmian po stronie serwera.

Z założenia jest to ustawienie tymczasowe, które przestaje obowiązywać z chwilą zamknięcia QGIS.

![obraz42](images/entries/0115a38666f35166fa9e6fd53791a7bc8f73b6dc.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Przeglądarka
### Funkcja: Ujednolicenie połączeń z usługami obiektowymi ArcGis i usługami mapowymi ArcGIS w przeglądarce
Oddzielne połączenia \"Usługa obiektowa ArcGis\" i \"Usługa mapowa ArcGIS\" w przeglądarce zastąpiono jednym, ujednoliconym połączeniem i węzłem przeglądarki **\"Serwery ArcGIS REST\"**, który przedstawia jednoznaczny obraz serwera i udostępnia oba typy usług.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość przeglądania ArcGIS REST według grup zasobów
Połączenia ArcGIS Feature Service, dla których ustawiono adresy URL odpowiednich punktów końcowych portalu, można przeglądać według grup zasobów w panelu przeglądarki.

Jeśli dla połączenia ustawiono punkty końcowe portalu, rozwinięcie tego połączenia w przeglądarce wyświetli foldery \"Grupy\" i \"Usługi\" zamiast zwykle wyświetlanej pełnej listy usług. Rozwinięcie folderu grup wyświetli listę wszystkich grup zasobów, do których należy użytkownik. Każdą z nich można rozwinąć, aby wyświetlić elementy usług należące do danej grupy.

Tę funkcję sfinansowała firma [SRK Consulting](https://www.srk.com)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Źródła danych
### Funkcja: Natywny algorytm eksportu do DXF
Umożliwia eksport jednej lub wielu warstw do pojedynczego pliku DXF. Dla każdej warstwy wejściowej użytkownicy mogą wybrać atrybut używany do podziału pojedynczej warstwy na wiele warstw wyjściowych.

Implementuje natywny algorytm eksportu do DXF wykorzystujący funkcjonalność `QgsDxfExport`, z której korzysta również polecenie `Project -> Import/Export -> Export Project to DXF`.

![obraz43](images/entries/7800af6d2597ad04650532f201c8d4ee005c8e53.gif)

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Dodatkowe typy geometrii przy eksporcie do PostGIS
Do interfejsu narzędzia dodano niektóre typy geometrii dostępne w operacji ogr2ogr biblioteki GDAL, używanej do eksportowania danych do baz danych PostGIS. Ta funkcjonalność obejmuje również możliwość określenia wymiarowości danych wektorowych przy eksporcie i rozwiązuje problem [39003](https://github.com/qgis/QGIS/issues/39003).

![obraz44](images/entries/48415fefe669fa93d5c7e13959c4a35e6dab60e2.gif)

Tę funkcję opracował użytkownik [mazano](https://api.github.com/users/NyakudyaA)
### Funkcja: Usprawnione żądania sieciowe w GDAL
Dodano klasę pomocniczą QgsCPLHTTPFetchOverrider i użyto jej w dostawcy OGR do przekierowywania wywołań HTTP biblioteki CPL w GDAL przez QgsBlockingNetworkRequest. Dzięki temu GDAL może korzystać z dostawcy sieciowego QGIS zamiast przekierowywać żądania przez cURL. Do QgsBlockingNetworkRequest dodano metody head(), put() i deleteResource().

Tę funkcję opracował [Even Rouault](https://api.github.com/users/rouault)
### Funkcja: Generowane pola tylko do odczytu
Dodano metodę API, która zapewnia, że generowane kolumny tylko do odczytu nie są udostępniane w edytorach.

Tę funkcję opracował [Julien Cabieces](https://api.github.com/users/troopa81)
### Funkcja: Usprawnione wczytywanie z MSSQL dzięki wstępnie zdefiniowanym parametrom
Aby skrócić czas wczytywania warstw, można wcześniej obliczyć zasięg warstwy mapy i określić klucze główne, dzięki czemu QGIS nie musi wyznaczać tych właściwości, co poprawia wydajność.

W tym celu rozszerza się tabele dbo.geometry_columns o następujące dodatkowe kolumny, które administratorzy baz danych mogą odpowiednio wypełnić:
- Zasięg : qgis_xmin, qgis_xmax, qgis_ymin, qgis_ymax
- Klucz główny : qgis_pkey

W widżecie konfiguracji połączenia z bazą danych są teraz dwa dodatkowe pola wyboru, które pozwalają korzystać z tych parametrów:
- Użyj zasięgu warstwy z dodatkowych kolumn
- Użyj klucza głównego z dodatkowej kolumny

![obraz45](images/entries/3d77459436d542190afa88f6d927be7f8245dbf0.gif)

Tę funkcję sfinansowała firma [ms.GIS](http://msgis.com/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Filtrowanie schematów dla MS SQL
Użytkownicy mogą teraz filtrować schematy dostępne dla połączeń MS SQL. Widżet połączenia z bazą danych zawiera teraz ustawienia filtrowania dostępnych schematów, dzięki czemu w przeglądarce QGIS dostępne są tylko wybrane schematy.

![obraz46](images/entries/1e2fe1a94747c9aa2fbbaab3053bfc6631cfbb22.gif)

Tę funkcję sfinansowała firma [ms.GIS](http://msgis.com/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Obsługa baz danych SAP HANA
QGIS obsługuje teraz bazy danych SAP HANA. SAP HANA to baza danych działająca w pamięci operacyjnej, z silnikiem przestrzennym zgodnym ze standardami OGC i bezpłatną edycją express dostępną na www.sap.com

Tę funkcję opracował [Maxim Rylov](https://api.github.com/users/mrylov)
### Funkcja: Oznaczenie obsługi DB2 jako niezalecanej
**Dostawca danych DB2 został oznaczony jako niezalecany** i jest domyślnie ukryty w interfejsie użytkownika QGIS.

W QGIS przyjęto łagodne podejście do usuwania dostawców wbudowanych w rdzeń programu, którzy nie są już utrzymywani, a użytkownicy niezalecanych dostawców mogą włączyć ich obsługę, ustawiając ukryty klucz ustawień \"providers/showDeprecated\" na *true*.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: API połączenia z Oracle
API QGIS obejmuje teraz *QgsAbstractDatabaseProviderConnection* dla dostawcy danych Oracle.

Tę funkcję sfinansowała Metropole de Lille

Tę funkcję opracował [Julien Cabieces](https://api.github.com/users/troopa81)
### Funkcja: Dodanie zaawansowanych ustawień importu danych rastrowych
Wprowadzono nową funkcję, która umożliwia określanie zaawansowanych parametrów podczas importowania warstw za pomocą dostawcy danych GDAL. Otwiera to szeroki zakres nowych możliwości, zwłaszcza przy obchodzeniu przewidywanych problemów i niedoskonałości zestawów danych.

![obraz47](images/entries/5d7ccf71a162d927706fd6e6517a67452ec653e1.webp)

Tę funkcję opracował Mathieu Pellerin
## QGIS Server
### Funkcja: Skala symboli w GetLegendGraphics
Żądanie WMS GetLegendGraphics w QGIS Server obsługuje teraz dołączanie mianowników minimalnej i maksymalnej skali do symboli eksportowanych do formatu json

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Obsługa przeciągania i upuszczania dla odpowiedzi WMS GetFeatureInfo
Formularz edycji z obsługą przeciągania i upuszczania umożliwia zmianę kolejności atrybutów oraz dodawanie grup lub podgrup bezpośrednio w formularzu. Funkcję tę rozszerzono, aby można było uwzględniać grupy i podgrupy w odpowiedzi WMS GetFeatureInfo, a także modyfikować zawartość odpowiedzi i zmieniać jej kolejność za pomocą formularza edycji z obsługą przeciągania i upuszczania.

Tę funkcję opracował [mhugent](https://api.github.com/users/mhugent)
## Programowalność
### Funkcja: Wykonywanie wielu poleceń z okna dialogowego historii poleceń
Konsola Pythona w QGIS obsługuje teraz wykonywanie wielu zaznaczonych poleceń z okna dialogowego historii dzięki dodaniu nowego przycisku **Wklej**.

![obraz48](images/entries/1de42c7dc35c2b73dce1605a3c36b97166d81850.webp)

Tę funkcję opracował [Salvatore Larosa](https://api.github.com/users/slarosa)
### Funkcja: Włączanie i wyłączanie wtyczek z wiersza poleceń
Do narzędzia wiersza poleceń qgis_process dodano nowe polecenia, które umożliwiają użytkownikom włączanie i wyłączanie wtyczek w sposób opisany poniżej:
- `qgis_process plugins enable plugin_name`: włącza wtyczkę o podanej nazwie
- `qgis_process plugins disable plugin_name`: wyłącza wtyczkę o podanej nazwie

Zwiększa to możliwości automatyzacji w QGIS i pozwala używać wtyczek w środowiskach bez interfejsu graficznego za pomocą narzędzia qgis_process.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Awaria przy korzystaniu z warstw VRT z funkcjami pikselowymi napisanymi w Pythonie | [#41048](https://github.com/qgis/QGIS/issues/41048) | U mnie działa |  |
| Nie można wprowadzać atrybutów ani zapisywać zmian w tabeli PostGIS, gdy użytkownik ma tylko uprawnienie INSERT | [#40922](https://github.com/qgis/QGIS/issues/40922) | [PR #41059](https://github.com/qgis/QGIS/pull/41059) | nie |
| Nazwa warstwy GeoPackage jest obcinana, gdy nazwa pliku zawiera więcej niż jedną kropkę | [#40864](https://github.com/qgis/QGIS/issues/40864) | [PR #41061](https://github.com/qgis/QGIS/pull/41061) | nie |
| Nie można kliknąć prawym przyciskiem myszy tabeli GeoPackage w przeglądarce | [#40856](https://github.com/qgis/QGIS/issues/40856) | U mnie działa |  |
| Nie można edytować pustej warstwy tymczasowej po zapisaniu jej na stałe | [#38834](https://github.com/qgis/QGIS/issues/38834) | [PR #41075](https://github.com/qgis/QGIS/pull/41075) | nie |
| Aktualizacja kompilacji MXE, kilka problemów | wiele zgłoszeń | [Zmiana afff8ba7be2794fe521a462feaf83b1a5d7cce63](https://github.com/qgis/QGIS/commit/afff8ba7be2794fe521a462feaf83b1a5d7cce63) [PR #40923](https://github.com/qgis/QGIS/pull/40923) | tak (CI) |
| nie można zmienić wartości w edytorze wierzchołków, jeśli ustawienia \"regionalne\" używają przecinka jako separatora dziesiętnego | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #41082](https://github.com/qgis/QGIS/pull/41082) | [PR #41607](https://github.com/qgis/QGIS/pull/41607) |
| Pusty ciąg znaków \'\' jest wyświetlany jako NULL w warstwie SpatiaLite korzystającej z dostawcy danych OGR | [#41076](https://github.com/qgis/QGIS/issues/41076) | [PR #41109](https://github.com/qgis/QGIS/pull/41109) | [PR #41123](https://github.com/qgis/QGIS/pull/41123) |
| Błędne żądanie WFS 2.0.0 zwraca zduplikowane obiekty | [#41087](https://github.com/qgis/QGIS/issues/41087) | [PR #41169](https://github.com/qgis/QGIS/pull/41169) | nie |
| Niespójności ID obiektów w GetFeatureInfo usługi WMS na serwerze | [#41124](https://github.com/qgis/QGIS/issues/41124) | [PR #41137](https://github.com/qgis/QGIS/pull/41137) | [PR #41148](https://github.com/qgis/QGIS/pull/41148) |
| WMS zgłasza błąd LayerNotDefined, gdy nazwa warstwy zawiera znak plus (+) | [#41116](https://github.com/qgis/QGIS/issues/41116) | [PR #41211](https://github.com/qgis/QGIS/pull/41211) | [PR #41331](https://github.com/qgis/QGIS/pull/41331) |
| QGIS Server WFS 1.1: problem z kolejnością osi | [#36584](https://github.com/qgis/QGIS/issues/36584) | [PR #41242](https://github.com/qgis/QGIS/pull/41242) | [PR #41608](https://github.com/qgis/QGIS/pull/41608) |
| eksport rastra (zapisz jako\...) nie działa, jeśli ustawienia regionalne QGIS używają przecinka jako separatora dziesiętnego | [#41284](https://github.com/qgis/QGIS/issues/41284) | [PR #41316](https://github.com/qgis/QGIS/pull/41316) | [PR #41330](https://github.com/qgis/QGIS/pull/41330) |
| WFS w QGIS Server zwraca nieprawidłowy GML w przypadku kaskadowej usługi WFS | [#41292](https://github.com/qgis/QGIS/issues/41292) | [PR #41335](https://github.com/qgis/QGIS/pull/41335) | [PR #41387](https://github.com/qgis/QGIS/pull/41387) |
| Lepsza obsługa zduplikowanych identyfikatorów FID w plikach GPKG | [#41156](https://github.com/qgis/QGIS/issues/41156) | U mnie działa |  |
| Nie można tworzyć nowych tabel w GeoPackage (przeglądarka) | [#41342](https://github.com/qgis/QGIS/issues/41342) | [PR #41355](https://github.com/qgis/QGIS/pull/41355) | [PR #41403](https://github.com/qgis/QGIS/pull/41403) |
| QGIS ulega awarii podczas anulowania formularza dodawania elementu potomnego | [#41295](https://github.com/qgis/QGIS/issues/41295) | [PR #41375](https://github.com/qgis/QGIS/pull/41375) | N/A |
| Grupa nie ma nazwy przy importowaniu warstw podrzędnych z panelu przeglądarki | [#41343](https://github.com/qgis/QGIS/issues/41343) | [PR #41379](https://github.com/qgis/QGIS/pull/41379) | [PR #41402](https://github.com/qgis/QGIS/pull/41402) |
| Narzędzie identyfikacji obiektów przestało działać na warstwach usług mapowych ArcGIS | [#41311](https://github.com/qgis/QGIS/issues/41311) | [PR #41427](https://github.com/qgis/QGIS/pull/41427) | [PR #41430](https://github.com/qgis/QGIS/pull/41430) |
| Sygnał committedAttributeValuesChanges nie jest emitowany, gdy projekt działa w trybie automatycznych transakcji | [#41477](https://github.com/qgis/QGIS/issues/41477) | [PR #41539](https://github.com/qgis/QGIS/pull/41539) | ryzykowne |
| Plik projektu nie zapisuje zmiennych zawierających sformatowany tekst | [#41541](https://github.com/qgis/QGIS/issues/41541) | Błąd po stronie biblioteki QT |  |
| Nowa tabela przestrzenna z indeksem w GeoPackage zawsze wywołuje ostrzeżenie | [#41436](https://github.com/qgis/QGIS/issues/41436) | [PR #41556](https://github.com/qgis/QGIS/pull/41556) | [PR #41609](https://github.com/qgis/QGIS/pull/41609) |
| Pusta lista wyboru \"Wyklucz warstwy\" w oknie ustawień serwera podczas korzystania z projektów zapisanych w plikach GPKG lub bazach danych PGSQL | [#40552](https://github.com/qgis/QGIS/issues/40552) | [PR #41605](https://github.com/qgis/QGIS/pull/41605) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Pomijanie nieznanego typu warstwy circle w kafelkach wektorowych | [#41529](https://github.com/qgis/QGIS/issues/41529) | [PR #41584](https://github.com/qgis/QGIS/pull/41584) | do zrobienia |
| Nie można zapisać haseł w pęku kluczy w systemie macOS w QGIS 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | automatycznie |
| Nie znaleziono symbolu: \_curl_mime_addpart podczas łączenia w GDAL | [Zgłoszenie #111 w QGIS-Mac-Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/111) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | automatycznie |
| initGUI() powoduje błąd segmentacji w systemie macOS w samodzielnej aplikacji PyQgis | [#40378](https://github.com/qgis/QGIS/issues/40378) | udzielono odpowiedzi z poprawką do skryptu |  |
| Awaria instancji QgsCompoundColorWidget, gdy rejestr QgsApplication::colorSchemeRegistry() jest pusty \\ | [#28208](https://github.com/qgis/QGIS/issues/28208) | nieprawidłowy |  |
| Dołącz brakujące czcionki do kompilacji | [Zgłoszenie #105 w QGIS-Mac-Packager](https://github.com/qgis/QGIS-Mac-Packager/issues/105) | [Propozycja zmian #41412](https://github.com/qgis/QGIS/pull/41412) | niepotrzebne? |
| Nieprawidłowa obsługa wartości danych GRIB | [#37504](https://github.com/qgis/QGIS/issues/37504) | nie udało się odtworzyć w QGIS 3.16 na macOS |  |
| Błąd otwierania danych siatki .2dm i .xmdf | [#40385](https://github.com/qgis/QGIS/issues/40385) | [Propozycja zmian libspatialindex #221](https://github.com/libspatialindex/libspatialindex/pull/221) | automatycznie |
| Błąd r.watershed na macOS | [#40996](https://github.com/qgis/QGIS/issues/40996) | [QGIS-Mac-Packager — zmiana 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) | [QGIS-Mac-Packager — zmiana 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) |
| Nie znaleziono akceleracji OpenCL na macOS | [#41182](https://github.com/qgis/QGIS/issues/41182) | [PR #41374](https://github.com/qgis/QGIS/pull/41374) | [Zatwierdzenie w GitHub](https://github.com/nyalldawson/QGIS/commit/997d3c1ab8386a5035b70a65e9843ec64feaa377) |
| Nie znaleziono Proj.db dla narzędzi SAGA w nocnej kompilacji QGIS 3.17 na Maca | [#41606](https://github.com/qgis/QGIS/issues/41606) | [QGIS-Mac-Packager — zatwierdzenie 7a71390](https://github.com/qgis/QGIS-Mac-Packager/commit/7a713903cf001a9e156eac60e25e84789e1e534a) | automatycznie |
| \[mesh\]\[ui\] Zmiana ustawień modułu cieniującego palety kolorów warstwic 2D powoduje wyświetlanie mylących widżetów | \"[#39571](https://github.com/qgis/QGIS/issues/39571) | [PR #41442](https://github.com/qgis/QGIS/pull/41442) | niepotrzebne? |
| QGIS ulega awarii po wybraniu opcji \"Otwórz katalog\" z menu kontekstowego ostatnich projektów | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | do zrobienia |
| Ustawienie oparte na danych w ramce HTML nie działa | [#41590](https://github.com/qgis/QGIS/issues/41590) | zakończono analizę |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Dostawca PostgreSQL nie obsługuje znaków specjalnych podczas uwierzytelniania w systemie Windows | [#41132](https://github.com/qgis/QGIS/issues/41132) | [PR #41144](https://github.com/qgis/QGIS/pull/41144) | [PR #41179](https://github.com/qgis/QGIS/pull/41179) |
| Import połączeń WMS/WFS z pliku XML kończy się niepowodzeniem bez komunikatu o błędzie, jeśli istnieją dwa połączenia o tej samej nazwie | [#39758](https://github.com/qgis/QGIS/issues/39758) | [PR #41145](https://github.com/qgis/QGIS/pull/41145) | [PR #41195](https://github.com/qgis/QGIS/pull/41195) |
| QgsAttributeWidgetRelationEditWidget::setRelationEditorConfiguration(): zapobieganie awarii w przypadku uszkodzonej relacji | [#40495](https://github.com/qgis/QGIS/issues/40495) | [PR #41147](https://github.com/qgis/QGIS/pull/41147) | [PR #41175](https://github.com/qgis/QGIS/pull/41175) |
| \[Przetwarzanie\] Przeskalowanie rastra daje błędne wyniki | [#41084](https://github.com/qgis/QGIS/issues/41084) | [PR #41155](https://github.com/qgis/QGIS/pull/41155) | [PR #41194](https://github.com/qgis/QGIS/pull/41194) |
| QGIS nie korzysta z indeksu przestrzennego PostGIS dla kolumny typu geography | [#39453](https://github.com/qgis/QGIS/issues/39453) | [PR #41296](https://github.com/qgis/QGIS/pull/41296) | [PR #41301](https://github.com/qgis/QGIS/pull/41301) |
| GeoPackage z polem daty i czasu (wybór czasowy) zachowuje się inaczej podczas renderowania i w tabeli atrybutów | [#41074](https://github.com/qgis/QGIS/issues/41074) | Analiza problemu |  |
| Awaria przy korzystaniu z warstw VRT z funkcjami pikselowymi napisanymi w Pythonie | [#41048](https://github.com/qgis/QGIS/issues/41048) | [GDAL PR 3424](https://github.com/OSGeo/gdal/pull/3424) | [GDAL — zatwierdzenie a2ed089](https://github.com/OSGeo/gdal/commit/a2ed0894b83e023e21a6dfa19fa399d0784b339a) |
| Puste nazwy warstw przy dodawaniu warstwy rastrowej za pomocą sterownika GDAL / OGCAPI | [#41428](https://github.com/qgis/QGIS/issues/41428) | [PR #41452](https://github.com/qgis/QGIS/pull/41452) | nie dotyczy |
| Przy imporcie pliku GeoTIFF zasięg danych nie jest używany do wyboru układu współrzędnych - NAD83 a NAD83(CSRS) | [#41456](https://github.com/qgis/QGIS/issues/41456) | nieprawidłowy |  |
| Georeferencja: naprawa awarii przy obsłudze plików .points wygenerowanych przez starsze wersje QGIS | nie zgłoszono | [PR #41480](https://github.com/qgis/QGIS/pull/41480) | N/A |
| Awaria przy próbie wczytania kafelków wektorowych mapy społecznościowej ArcGis | [#41401](https://github.com/qgis/QGIS/issues/41401) | [PR #41481](https://github.com/qgis/QGIS/pull/41481) | [PR #41516](https://github.com/qgis/QGIS/pull/41516) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Regresja w zliczaniu rekordów w widokach | [#41188](https://github.com/qgis/QGIS/issues/41188) | Nie zostanie naprawione |  |
| Błędy przepełnienia liczb całkowitych podczas tworzenia i zapisywania warstw wirtualnych | [#40503](https://github.com/qgis/QGIS/issues/40503) | [PR #41332](https://github.com/qgis/QGIS/pull/41332) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Narzędzie wierzchołków używa starych danych z pamięci podręcznej, co powoduje uszkodzenie danych w DB | [#40720](https://github.com/qgis/QGIS/issues/40720) | [PR #41357](https://github.com/qgis/QGIS/pull/41357) | [PR #41509](https://github.com/qgis/QGIS/pull/41509) |
| Metadane warstwy WMS - nieprawidłowa liczba dostępnych układów współrzędnych | [#40318](https://github.com/qgis/QGIS/issues/40318) | [PR #41363](https://github.com/qgis/QGIS/pull/41363) |  |
| Brak zmiennych warstwy w algorytmie kalkulatora pól w QGIS 3.16.1 | [#40255](https://github.com/qgis/QGIS/issues/40255) | [PR #41417](https://github.com/qgis/QGIS/pull/41417) | [PR #41510](https://github.com/qgis/QGIS/pull/41510)/ |
| Filtr nie jest stosowany w zduplikowanych warstwach | [#40349](https://github.com/qgis/QGIS/issues/40349) | Oczekiwanie na odpowiedź |  |
| Nie można zapisać wyników w bazie danych PostgreSQL podczas iteracji po obiektach w algorytmach przetwarzania | [#39620](https://github.com/qgis/QGIS/issues/39620) | [PR #41446](https://github.com/qgis/QGIS/pull/41446) |  |
| Zamknięte wywołanie w Pythonie \--processing.run(\'qgis:fieldcalculator\'\-- nie przechwytuje błędu dzielenia przez zero | [#37737](https://github.com/qgis/QGIS/issues/37737) | Już naprawiono |  |
| Widżet wyrażeń nie wyświetla pól, gdy zaznaczona jest opcja „Tylko zaznaczone obiekty” | [#40055](https://github.com/qgis/QGIS/issues/40055) | [PR #41457](https://github.com/qgis/QGIS/pull/41457) | [PR #41511](https://github.com/qgis/QGIS/pull/41511) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://oslandia.com/en/)
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmianę do wersji 3.16 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono nieprawidłowe wyświetlanie ciągu znaków \"NULL\" przez otoczkę widżetu edycji tekstu w stanie nieokreślonym | nie zgłoszono | [Zatwierdzenie fa91357](https://github.com/qgis/QGIS/commit/fa9135792574ff5dbbd1ab53d15faec3d190e3db) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| \[układy\] Udostępniono właściwy kontekst wyrażeń widżetom formatu tekstu tabel atrybutów i tabel ręcznych | nie zgłoszono | [Zatwierdzenie f337271](https://github.com/qgis/QGIS/commit/f3372716060f2c1eecff46c99c999b66505504fc) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Naprawiono błędne zgłaszanie błędu podczas zapisywania zmian atrybutów w warstwach ze złączeniami | nie zgłoszono | [Zatwierdzenie 01889d9](https://github.com/qgis/QGIS/commit/01889d96b22757028e62c156a945ae8b86e69a68) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Poprawiono mylący komunikat o błędzie JSON wyświetlany, gdy nie udaje się zapisać zmian w formularzu atrybutów | nie zgłoszono | [Zatwierdzenie fd657be](https://github.com/qgis/QGIS/commit/fd657bee96c2b58c035a69a71fd58d1cb409770e) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Naprawiono błąd powodujący, że ustawienie projektu \"Unikaj artefaktów kafelków\" nie miało wpływu na działanie serwera | [#37679](https://github.com/qgis/QGIS/issues/37679) | [Zatwierdzenie 04d6ea9](https://github.com/qgis/QGIS/commit/04d6ea99b43fb8e426dc1cb31b2b7e913aca203c) | Niewskazane |
| Zapobieżono awarii podczas tworzenia relacji, w której zdefiniowane nazwy pól różnią się wielkością liter od nazw pól warstwy | nie zgłoszono | [Zatwierdzenie 0f49cb9](https://github.com/qgis/QGIS/commit/0f49cb909732882e4c0b3ba26a6987fff95e29ea) | [Zatwierdzenie c708ca58](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Naprawiono brak ikon na przyciskach dodawania i usuwania w oknach dialogowych tworzenia relacji | nie zgłoszono | [Zatwierdzenie 2e81dbc](https://github.com/qgis/QGIS/commit/2e81dbcc50e510afc9033be9a99bfcb2512f6fd9) | N/A |
| Naprawiono przywracanie poprzednich ustawień tworzenia rastra w algorytmie GDAL podczas uruchamiania algorytmu z historii przetwarzania | nie zgłoszono | [Zmiana 645397e](https://github.com/qgis/QGIS/commit/645397e83d88c124e8ca8faa46b304c2e74ec3e9) | [Zmiana c708ca5](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Naprawiono błąd, przez który określanie ustawień bieżącego profilu GDAL tymczasowo nadpisywało definicję jednego z zapisanych profili GDAL | [#41378](https://github.com/qgis/QGIS/issues/41378) | [Zmiana 7ff0187](https://github.com/qgis/QGIS/commit/7ff01871d0c72b92070aed3b66f95f7f268ce6e0) | [Zmiana c708ca58e](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Naprawiono awarię podczas uruchamiania modelu z pliku za pomocą qgis_process z przełącznikiem \--json | nie zgłoszono | [Zmiana ccd4fb6](https://github.com/qgis/QGIS/commit/ccd4fb67eb309a077e959df60c0d3556321453da) | [Zmiana 8bda37c](https://github.com/qgis/QGIS/commit/8bda37ca0f2b914fa5fe9916398a2d08c1ef774d) |
| Gdy renderowanie etykiet trwa długo, nie czyść obszaru mapy między zakończeniem renderowania warstw a osiągnięciem stanu końcowego | nie zgłoszono | [Zmiana 1beb1bd](https://github.com/qgis/QGIS/commit/1beb1bdc788ba64f826c54d3ab587fcc5289afb4) | N/A |
| Nie przechodź wielokrotnie przez wszystkie zaznaczone obiekty (raz dla każdego pola) podczas otwierania formularza atrybutów | [#41366](https://github.com/qgis/QGIS/issues/41366) | [Zmiana c661359](https://github.com/qgis/QGIS/commit/c6613593c72ac0411417d5a9aacf0335d52c4e66) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Napraw nieprawidłowe wyrażenie filtrujące żądania pobrania obiektów, generowane, gdy mechanizm renderujący oparty na regułach używa reguły NOT IN | nie zgłoszono | [Zmiana a895598](https://github.com/qgis/QGIS/commit/a89559879743242d2b7138c2d3d73179c380af97) | [Zmiana 5eec9e4](https://github.com/qgis/QGIS/commit/5eec9e42f3e4ddeb17f63a194df7a1f9ccb2e5e5) |
| Pytaj użytkowników o istniejące pola docelowe dla pól wynikowych algorytmów „Sumuj długości linii” i „Zlicz punkty w poligonach” podczas pracy w trybie edycji w miejscu | [#39807](https://github.com/qgis/QGIS/issues/39807) | [Zmiana 12e8130](https://github.com/qgis/QGIS/commit/12e8130beb0836fe18bf741f5ad26bf599feb84f) | Niewskazane |
| Napraw awarię występującą, gdy w projekcie nie ma żadnych warstw | nie zgłoszono | [Zmiana 039bc20](https://github.com/qgis/QGIS/commit/039bc202733d57e5daaa13d417eb78b2c072851d) | N/A |
| \[przetwarzanie\] Napraw wyjątek w filtrze lokalizatora algorytmów występujący, gdy algorytm nie ma przypisanej grupy | nie zgłoszono | [Zmiana 46dbd8b](https://github.com/qgis/QGIS/commit/46dbd8b2d6275256779c14938de7424ab1053d7a) | [Zmiana 7ef7b17](https://github.com/qgis/QGIS/commit/7ef7b17f2601bd8ee8f31dc5be7a69b90c89550f) |
| Udostępnij dodatkowe metody resamplingu obsługiwane przez GDAL jako ustawienia \"wczesnego\" resamplingu rastra | [#40746](https://github.com/qgis/QGIS/issues/40746) | [Zmiana 13fbcd1c](https://github.com/qgis/QGIS/commit/13fbcd1cff3dfa31a7c592566de9d2f5be1cf965) | Niewskazane |
| \[przetwarzanie\] Dodaj do narzędzia qgis_process polecenia umożliwiające włączanie i wyłączanie wtyczek z wiersza poleceń | [#41218](https://github.com/qgis/QGIS/issues/41218) | [Zmiana d140970](https://github.com/qgis/QGIS/commit/d1409703fbc1eff1c80cc0895e53e2764f332e92) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Napraw przezroczystość warstw ImageServer dodanych za pomocą przeglądarki | [#41126](https://github.com/qgis/QGIS/issues/41126) | [Zmiana 9fb554f](https://github.com/qgis/QGIS/commit/9fb554fde0348c3a78aad6070c6c83986e5470ab) | Niewskazane |
| \[serwer\] Po prostu pomiń wszystkie uszkodzone projekty na stronie startowej, zamiast blokować całą stronę startową | nie zgłoszono | [Zmiana e4a4b83](https://github.com/qgis/QGIS/commit/e4a4b832dff47e552271c8b024eb8105b88483cb) | Niewskazane |
| Automatycznie aktualizuj widok mapy i układy, jeśli mają ustawiony układ współrzędnych użytkownika, a użytkownik zmieni jego definicję | nie zgłoszono | [Zmiana ea57cfe](https://github.com/qgis/QGIS/commit/ea57cfea1ff4320b2bd6b7e6be5aea699bdeabe3) | Niewskazane |
| Nie wyświetlaj zduplikowanych wierszy \"źródło\"/\"ścieżka\" dla plików lokalnych | nie zgłoszono | [Zmiana 8aa9c6a](https://github.com/qgis/QGIS/commit/8aa9c6a142523aed85ce74d70b93c04553e13dc0) | N/A |
| Napraw pobieranie wyników zapytań SQL z plików GeoPackage | [#40856](https://github.com/qgis/QGIS/issues/40856) | [Zmiana f65fe3d](https://github.com/qgis/QGIS/commit/f65fe3dbc95a7f38b24271e9fb979eed68823cff) |  |
| Nie wybieraj domyślnie pola wejściowego dla opcjonalnych parametrów wyrażeń | [#41063](https://github.com/qgis/QGIS/issues/41063) | [Zmiana 1fed902](https://github.com/qgis/QGIS/commit/1fed9020a21a3f3deb9cece03ebb533aeae8c6a2) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| \[układy\] Zawsze aktualizuj etykietę po zmianie tekstu | [#40203](https://github.com/qgis/QGIS/issues/40203) | [Zmiana 5d14c61](https://github.com/qgis/QGIS/commit/5d14c61f224e0f3621f701f96aa499ab355e1888) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Napraw błąd powodujący, że w niektórych sytuacjach dla symboli liniowych wyświetlane są właściwości dotyczące wyłącznie symboli wypełnienia (takie jak filtry pierścieni). | [#33398](https://github.com/qgis/QGIS/issues/33398) | [Zmiana 9cba248](https://github.com/qgis/QGIS/commit/9cba2489bcde55ee6e072dc7690ff2401928c507) | Niewskazane |
| Zapewnij aktualizację panelu stylu warstwy przy przełączaniu elementów legendy za pomocą menu drzewa warstw | [#40630](https://github.com/qgis/QGIS/issues/40630) | [Zmiana 457d661](https://github.com/qgis/QGIS/commit/457d6618ad6e9843b785854cf85ab5a0b815cd8c) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Napraw renderowanie warstwy symbolu znacznika „Pole wektorowe”, gdy mapa jest obrócona | [#40916](https://github.com/qgis/QGIS/issues/40916) | [Zmiana 157bdca](https://github.com/qgis/QGIS/commit/157bdcab884dde6523e78897ec1a8618a26b6d06) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Naprawiono błąd powodujący, że warstwa symbolu „Linia znaczników” renderowała wierzchołki geometrii krzywych aproksymowanych odcinkami zamiast ich rzeczywistych wierzchołków | [#39750](https://github.com/qgis/QGIS/issues/39750) | [Zatwierdzenie 71090b0](https://github.com/qgis/QGIS/commit/71090b077f6968eef2c428d2de74c63c78f3f3a1) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Naprawiono błąd powodujący, że ozdobnik podziałki używał nieprawidłowego zasięgu mapy podczas przywracania projektu | [#40748](https://github.com/qgis/QGIS/issues/40748) | [Zatwierdzenie f1ea5a9](https://github.com/qgis/QGIS/commit/f1ea5a9c560eaba6f3947cc8447d6f25226c2b5d) | [Zatwierdzenie 6b1e67d](https://github.com/qgis/QGIS/commit/6b1e67dd947e41359a7ad3d1a8f44ef1ec20b442) |
| Przywrócono brakujące pozycje menu kontekstowego wyników identyfikacji dla warstw innych niż wektorowe | nie zgłoszono | [Zatwierdzenie 176e972](https://github.com/qgis/QGIS/commit/176e9728c5ebb24f309369878664c2c49dc6eb16) | Niewskazane |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
