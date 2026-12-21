---
HasBanner: false
draft: false
releaseDate: '2026-07-03'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 4.2
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 4.2{#changelog42 }
<img src="images/projects/b7fa0af07e61fe7036f463d15cbba685c11baae2.png" class="img-responsive img-rounded center-block" />

Data wydania: 2026-07-03

[QGIS](https://qgis.org) (<https://qgis.org>) jest najpopularniejszym na świecie (otwartoźródłowym) desktopowym systemem informacji geograficznej (GIS). Ludzie na całym świecie używają go do przeglądania, edytowania, analizowania i udostępniania danych przestrzennych. Umożliwia tworzenie profesjonalnych opracowań kartograficznych i obsługuje setki formatów danych przestrzennych. QGIS jest projektem członkowskim OSGEO, fundacji Open Source Geospatial Foundation, która demokratyzuje dostęp do platform przestrzennych (<https://osgeo.org>).

Z przyjemnością ogłaszamy nowe główne wydanie QGIS 4.2, które opiera się na solidnych podstawach aktualizacji do głównej wersji 4.0, w ramach której przeniesiono rdzeń QGIS na nowoczesny framework Qt6. To wydanie zawiera również wiele optymalizacji wydajności i nowych funkcji, w tym liczne ulepszenia możliwości 3D i narzędzi przetwarzania.

Aby szybko zapoznać się ze wszystkimi nowymi funkcjami wprowadzonymi w tym wydaniu, możesz obejrzeć [film z przeglądem najważniejszych nowości na YouTube](https://www.youtube.com/watch?v=5X1JKx7CXZY).

[![](https://img.youtube.com/vi/5X1JKx7CXZY/0.jpg)](https://www.youtube.com/watch?v=5X1JKx7CXZY)

QGIS powstaje dzięki wspólnej pracy społeczności. Serdecznie dziękujemy programistom, autorom dokumentacji, testerom i wszystkim osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstawać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu!

Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc nam ulepszać QGIS, zajrzyj na [QGIS.ORG](https://qgis.org/) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualny wykaz darczyńców, którzy przekazali na rzecz projektu większe lub mniejsze kwoty, znajdziesz na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), gdzie znajdziesz więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — wszystkim naszym sponsorom serdecznie dziękujemy!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie musisz nic płacić, aby z niego korzystać — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnianie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.
## Zmiany naruszające kompatybilność
### Funkcja: Zmiana lokalizacji przechowywania ustawień QGIS4 z automatyczną migracją z QGIS3
Aby zapobiec uszkodzeniu plików konfiguracyjnych wskutek zmian ustawień użytkownika dokonywanych zarówno w QGIS3, jak i w QGIS4 w tym samym systemie, ustawienia QGIS 4 są teraz całkowicie odizolowane w osobnym katalogu.<br />**UWAGA: Wpłynie to na skrypty automatycznej instalacji, zarządzanie profilami i wdrożenia w przedsiębiorstwach.**<br />Przy pierwszym uruchomieniu QGIS4 skopiuje dane profilu użytkownika z dotychczasowej ścieżki QGIS3 i sklonuje ustawienia do nowej ścieżki QGIS4. Zautomatyzowane wdrożenia i skrypty zarządzania profilami trzeba zaktualizować tak, aby korzystały z tej nowej lokalizacji. Rozwiązuje to zgłoszone problemy [\#61636](https://github.com/qgis/QGIS/issues/61636) i [\#60088](https://github.com/qgis/QGIS/issues/60088).<br />Pamiętaj:
- Ta migracja odbywa się TYLKO RAZ
- Migracja zachowuje bez strat dotychczasowe ustawienia WCZYTANEGO PROFILU UŻYTKOWNIKA
- Późniejsze zmiany profilu nie będą synchronizowane między QGIS3 a QGIS4

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Interfejs użytkownika
### Funkcja: Dodanie menu warstwy do wczytywania i zapisywania stylów
Dodano polecenia **Wczytaj styl...** i **Zapisz styl...** bezpośrednio w podmenu **Style** w menu warstwy. Pozwoli to użytkownikom szybko wczytać lub zapisać styl warstwy bez otwierania innego interfejsu lub menu.

<img src="images/entries/3649f31a4a1358779fd933bddce5e20161257fd9.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Edycja etykiet legendy bezpośrednio w panelu Warstwy
Etykiety elementów legendy (np. w modułach renderujących: sklasyfikowanym, stopniowanym i opartym na regułach) można teraz zmieniać bezpośrednio w panelu **Warstwy**. Naciśnięcie **F2** na elemencie legendy rozpoczyna edycję jego etykiety.

<img src="images/entries/35e66a67e68cb36039b4407ed01f1efe75c5445d.gif" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Styl
### Funkcja: Dodanie sklasyfikowanego modułu renderującego dla symboli 3D
Renderowanie sklasyfikowane i oparte na regułach jest teraz dostępne w symbolizacji 3D w QGIS.<br />Obie implementacje są podobne do istniejących wektorowych modułów renderujących służących do nadawania stylów 2D, dzięki czemu użytkownicy mają do dyspozycji znane elementy sterujące dla scen 3D. Wprowadzono też liczne ulepszenia API, aby obsłużyć ten rozbudowany zestaw funkcji.

<img src="images/entries/c5fb95c208d6bc03a05ac923f019475a50310cb6.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Frankfurt nad Menem

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Dodanie materiału opartego na modelu fizycznym z obsługą tekstur
Dodano nowy typ materiału 3D, który udostępnia materiał oparty na modelu fizycznym z pełną obsługą map tekstur.<br />Tekstury można określić dla:
- kolor bazowy
- metaliczność
- szorstkość
- okluzja otoczenia

<img src="images/entries/ee3d3005794174302de3f65232c8cace82357987.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie odległości przycięcia na początku i końcu dla warstw symbolu linii z kreskami lub znacznikami
Rozszerza to możliwości dostępne już dla linii prostej na warstwy symbolu linii z kreskami i znacznikami.

<img src="images/entries/bb0088d635bc91e52e14fec777c191861410d687" class="img-responsive img-rounded" />

Tę funkcję sfinansowały miasto Frankfurt nad Menem i firma Oslandia

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Dodanie sterowania opartego na danych dla koloru bazowego i koloru emisji materiału metalicznego o określonej szorstkości
Dodano oparte na danych sterowanie kolorem podstawowym i kolorem emisji materiału metal rough, usuwając jedną z niewielu pozostałych różnic funkcjonalnych między starszymi materiałami Phonga a materiałem opartym na właściwościach fizycznych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Oparte na danych sterowanie skalą, obrotem i przesunięciem tekstur materiałów Phonga i metal rough
Dodano oparte na danych sterowanie skalą, obrotem i przesunięciem tekstur poligonów 3D przy użyciu teksturowanych materiałów metal rough lub Phonga.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie opcjonalnego jednolitego koloru emisji do materiału metal rough
Do materiału metal rough dodano nowe, niedomyślne ustawienie jednolitego koloru emisji oraz pole liczbowe ze strzałkami do regulacji jej natężenia. W praktyce pozwala to użytkownikom tworzyć materiały, na które nie wpływa oświetlenie sceny.<br />Załączony obraz przedstawia porównanie ciemnego oświetlenia sceny bez emisji, z żółtą emisją o natężeniu 100% oraz z żółtą emisją o natężeniu 1000%, aby pokazać działanie tej funkcji.

<img src="images/entries/260c863c37dddb6f738615df50851b8eb06185bf.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie obsługi krycia do materiałów metal rough
Materiały renderowane na podstawie właściwości fizycznych obsługują teraz krycie, co zbliża ich możliwości do możliwości starszych materiałów Phonga.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie ustawień materiałów 3D do bazy danych stylów
QGIS obsługuje teraz zarządzanie ustawieniami materiałów 3D w bazie danych stylów (oraz w oknie dialogowym menedżera stylów).<br />Użytkownicy mogą tworzyć gotowe zestawy ustawień materiałów 3D i zarządzać nimi wraz z innymi obiektami stylów (np. korzystając z metadanych, takich jak znaczniki, oznaczenie jako ulubione itp.).

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Możliwość wyboru osi skierowanych w górę i do przodu dla symboli punktowych w postaci modeli 3D
Zamiast zawsze zakładać, że plik modelu utworzono zgodnie z konwencją, w której oś z jest skierowana w górę, a oś y do przodu, udostępniono ustawienia pozwalające użytkownikom ręcznie wskazać osie skierowane do przodu i w górę.<br />Ułatwia to używanie dowolnych plików obj pobranych z internetu jako symboli punktowych 3D w QGIS. Wcześniejsze obejścia wymagały ręcznego obracania symbolu, ale uniemożliwiało to ponowne wykorzystanie wartości obrotu i skali oraz wyrażeń opartych na danych używanych przez inne symbole punktowe 3D.

<img src="images/entries/70b6d2509f1fb98c8a582a95c7abe3d58c22066a.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodawanie dodatkowych elementów do warstwy symbolu liniowego opartej na szablonie
Dostępne są teraz narzędzia do tworzenia, przesuwania, obracania i usuwania nowych znaczników/kresek w warstwie symbolu linii ze znaczników/kresek.<br />Nowe znaczniki będą miały ten sam styl co znaczniki oryginalne oraz ten sam stan zaznaczenia lub widoczności.<br />Jest to implementacja [QEP \#406](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/356).

<img src="images/entries/ab98e9fb9b4fd3111e4329ec44cf60c777761fd6" class="img-responsive img-rounded" />

Tę funkcję sfinansowały miasto Frankfurt nad Menem i Oslandia\*\*

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
## Funkcje 3D
### Funkcja: Generowanie oświetlenia środowiskowego na podstawie skyboxa
Dodano nowe efekty oświetlenia środowiskowego dla materiałów opartych na modelu fizycznym, gdy używany jest skybox z mapą sześcienną. Oświetlenie środowiskowe jest obliczane dynamicznie na podstawie tekstur skyboxa.<br />Efekty te wykorzystują przybliżenie natężenia napromienienia za pomocą harmonik sferycznych, aby uniknąć konieczności wcześniejszego obliczania tekstur natężenia napromienienia i uprościć obsługę.<br />Funkcja ta jest włączona tylko wtedy, gdy używany jest skybox (a nie stały gradient), i można ją w razie potrzeby wyłączyć.

<img src="images/entries/80ed241c2adbea51749cc1d0d5d892ef17f7f6d6.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa instancjonowania modeli 3D
Dodano obsługę instancjonowania symboli 3D.<br />Wprowadzono w tym celu nową bibliotekę, tinyobjloader: https://github.com/tinyobjloader/tinyobjloader<br />Utworzono qgsobj3dutils (podobne do qgsgltf3dutils), które wczytuje dane OBJ do geometrii, odczytując i tworząc materiał z teksturą, jeśli taki istnieje.<br />Inne zmiany:
- PhongTexturedMaterial obsługuje teraz instancjonowanie dzięki implementacji setInstancingEnabled(), podobnie jak phong i gooch.
- Przeprowadzono refaktoryzację HighlightMaterial, usuwając przekazywanie techniki w wywołaniu konstruktora, a także zaimplementowano setInstacingEnabled() z flagami. Naprawia to również błąd, przez który modele 3D nie były wcześniej podświetlane w widoku 3D po zaznaczeniu w 2D.

„A gdy długo spoglądasz w otchłań, otchłań również spogląda w ciebie”.

<img src="images/entries/71e571c0902c1d2a576fe09198e69dc0cb7d479f.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
### Funkcja: Możliwość sterowania efektami korekcji kolorów mapy 3D
Udostępniono nowe ustawienia mapowania tonów, korekty ekspozycji i gammy dla scen 3D.<br />Nowa sekcja „Korekcja kolorów” w zakładce „Efekty” mapy 3D pozwala użytkownikom sterować tymi ustawieniami. Dzięki temu użytkownicy mogą zmodyfikować scenę tak, aby była renderowana z bardziej wyrazistymi kolorami i większym kontrastem, lub użyć efektów poświaty, które mogą sprawić, że bardzo jasne emitowane światło będzie wyświetlane jako prześwietlone światło w nocnej scenie.

<img src="images/entries/460ceb890c6261ddc51ce3659dde777121d649e5.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Opcjonalne efekty poświaty
Dodano nowy efekt poświaty oparty na prawach fizyki, który nadaje jasnym fragmentom mapy 3D realistyczną poświatę. Dzięki temu obszary te rzeczywiście wyglądają, jakby emitowały światło, a nie tylko miały jasne kolory, co może nadać scenom 3D znacznie bardziej wyrazisty wygląd.

<img src="images/entries/0c981146a38a83d08ffff1f8c49193662e5cf725.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie antyaliasingu wielopróbkowego (MSAA)
Dodano nowe globalne ustawienie 3D, które włącza lub wyłącza antyaliasing wielopróbkowy na mapach 3D.

<img src="images/entries/ca69a2e049f207e2a0a57f5c5d57b3420207605c.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
### Funkcja: Dodanie gradientowego tła do sceny 3D
QGIS obsługuje teraz konfigurowalne gradienty jako efekty tła w widokach mapy 3D, pozwalając użytkownikom uzyskać przekonujący efekt własnego skyboxa bez tekstur.

<img src="images/entries/139a726cacbde4fdffaee78e66c974efbef509c3.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
### Funkcja: 3D Tiles: dodanie obsługi instancjonowania
Dodano obsługę instancjonowanych siatek w 3D Tiles, co pozwala użytkownikom wydajnie wyświetlać powtarzające się obiekty 3D, takie jak drzewa czy latarnie uliczne, o różnych pozycjach, obrotach i skalach. Ta implementacja ukrywa złożone różnice strukturalne między 3D Tiles 1.0 a 1.1, zapewniając bezproblemowe renderowanie.
- Obsługa zarówno w widokach mapy 2D, jak i 3D.
- Widoki 3D wykorzystują wysoce wydajne renderowanie instancjonowane na GPU.
- Obsługuje 3D Tiles 1.0 z wykorzystaniem formatu i3dm.
- Obsługuje 3D Tiles 1.1 poprzez instancjonowanie na GPU w glTF.
- Automatycznie koryguje obroty kafelków w odwzorowanych układach współrzędnych.
- Skwantyzowane pozycje i obroty kodowane oktaedrycznie nadal nie są obsługiwane.
- W tej implementacji identyfikatory obiektów nie są odczytywane.

<img src="images/entries/adb08002b421eee278c571fd52325e7e93251b69.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała instytucja Natural Resources Canada

Tę funkcję opracował [Martin Dobias](https://github.com/wonder-sk)
### Funkcja: Dodanie niejawnego kafelkowania dla 3D Tiles
Dodano obsługę niejawnych kafelków zgodnie ze standardem 3D Tiles 1.1. Funkcja ta zwiększa wydajność wczytywania i parsowania ogromnych zestawów danych 3D dzięki wykorzystaniu ustrukturyzowanych schematów podziału przestrzeni.<br />Logikę realizuje nowa klasa rdzenia `QgsCesiumImplicitTiling`. Obecnie obsługiwany jest schemat podziału oparty na drzewie czwórkowym (obsługa drzewa ósemkowego jest możliwa w przyszłej aktualizacji).

<img src="images/entries/3031b5c8facbd4e11ddd450b7314d92f9684c083.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Martin Dobias](https://github.com/wonder-sk)
### Funkcja: Dodanie okna dialogowego do sterowania kamerą 3D we współrzędnych mapy
Nowe okno dialogowe pozwala sterować kamerą skierowaną na punkt XYZ w układzie współrzędnych mapy 3D, a także ustawiać kąty pochylenia i kierunku oraz odległość od punktu centralnego.<br />W oknie dialogowym dodano przycisk `Live update`, który działa podobnie jak panel Stylizacja warstw. Po jego włączeniu zmiany ustawień wprowadzane przez użytkownika są automatycznie odzwierciedlane na mapie 3D.<br />Nie wpływa to na aktualizowanie wartości na podstawie mapy 3D. Gdy użytkownik porusza kamerą, wartości są aktualizowane w czasie rzeczywistym, niezależnie od stanu pola wyboru `Live update`.

<img src="images/entries/1f896ef8c6f67e8a925e31712a4c543525d8987c.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
### Funkcja: Dodanie obsługi złożonych kafelków 3D ("cmpt")
QGIS obsługuje teraz [kafelki złożone](https://github.com/CesiumGS/3d-tiles/blob/main/specification/TileFormats/Composite/README.adoc#tileformats-composite-composite) zgodne ze specyfikacją 3D Tiles 1.0, które łączą wiele kafelków (np. b3dm lub i3dm) w jednym pliku. Obsługa obejmuje renderowanie zarówno 2D, jak i 3D.

<img src="images/entries/7196a54d0d5835b1cefa9efd8b4143c67130d5ab.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Martin Dobias](https://github.com/wonder-sk)
### Funkcja: Ulepszenie ustawienia „Odwróć oś pionową” w widoku mapy 3D.
Ustawienie odwrócenia osi Y w widokach 3D przebudowano na konfigurację opartą na QFlag, przypisując niezależny bit każdemu scenariuszowi nawigacji (przeciąganiu w trybie chodzenia, przechwytywaniu myszy w trybie chodzenia i trybowi terenu).
- Ustawienia można edytować globalnie za pomocą pola kombi z polami wyboru.
- Zaktualizowano interfejs C++ dla ustawień odwrócenia osi Y.
- Interfejs Pythona zachowuje zgodność dzięki typowaniu kaczkowemu.

<img src="images/entries/9ae04d9318d5c9662a84821de7c113ed1f48eb66.png" class="img-responsive img-rounded" />

Tę funkcję opracował [David Koňařík](https://github.com/dvdkon)
### Nowość: Eksport 3D do STL
QGIS obsługuje teraz eksport sceny 3D w formacie [STL](https://en.wikipedia.org/wiki/STL_(file_format)), oprócz dotychczasowej funkcji eksportu do formatu `OBJ`. Format `STL` jest znacznie prostszy niż `OBJ` i nie obsługuje tekstur.

<img src="images/entries/e0e80d41fe495959ba786ad4261a947b766ac321.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Frankfurt nad Menem

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
## Chmury punktów
### Nowość: Dodano opcjonalny parametr overview-length do algorytmu tworzenia VPC
Do algorytmu tworzenia VPC dodano nowy opcjonalny parametr `--overview-length`

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Nowość: Dodano obsługę odczytu plików VPC z wieloma reprezentacjami przeglądowymi
Zasoby przeglądowe są teraz analizowane na podstawie roli "overview", a nie identyfikatora "overview".<br />Pliki VPC mogą zawierać wiele reprezentacji przeglądowych o dowolnych identyfikatorach dla każdego zasobu. Wszystkie zasoby o roli "overview" są teraz uznawane za reprezentacje przeglądowe, wczytywane i renderowane przy oddalaniu widoku.<br />`QgsPointCloudLayer` i `QgsVirtualPointCloudProvider` mają teraz metodę `overviews()`, która zwraca listę wszystkich reprezentacji przeglądowych zamiast jednej.

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Nowość: Dodano obsługę formatu wirtualnej chmury punktów vpc-in-zip (.vpz)
Pliki wirtualnej chmury punktów (VPC) mogą osiągać znaczne rozmiary, a format JSON oparty na ASCII nie pomaga w ich ograniczaniu.<br />Wraz z dodaniem w QGIS obsługi odczytu zdalnych plików `.vpc` potrzeba zmniejszenia rozmiaru plików staje się bardziej widoczna, dlatego dodano obsługę formatu `.vpz`, tworzonego przez spakowanie pliku `.vpc` do archiwum ZIP (podobnie jak pliki projektów QGIS `.qgz`, które zawierają spakowany plik `.qgs`).

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Dodanie cieniowania wysokościowego dla poszczególnych warstw
QGIS obsługuje teraz cieniowanie wysokościowe dla poszczególnych warstw chmur punktów. Funkcja ta zapewnia dokładniejszą kontrolę nad wyglądem, pozwalając uniknąć artefaktów mieszania i renderowania, które mogą wystąpić przy stosowaniu globalnego cieniowania wysokościowego do całej sceny mapy.
- Sterowanie za pomocą rozbudowanego interfejsu graficznego w ustawieniach symbolizacji 2D.
- Całkowicie eliminuje artefakty globalnego cieniowania wysokościowego.
- Zapobiega niepożądanemu mieszaniu odrębnych elementów mapy.

<img src="images/entries/41a69a819d5d1446c2bcf2ddfcc4319bdb3b9f39.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
### Funkcja: Obsługa operatorów arytmetycznych dla obiektów koloru w wyrażeniach
QGIS umożliwia teraz modyfikowanie obiektów koloru w danych chmur punktów bezpośrednio w wyrażeniach za pomocą podstawowych operacji arytmetycznych. Upraszcza to dynamiczne modyfikowanie kolorów dzięki automatycznemu rozdzielaniu koloru na podstawowe składowe i wykonywaniu operacji matematycznej na każdym kanale, eliminując potrzebę stosowania złożonych formuł wyodrębniania składowych.
- Operacje arytmetyczne są wykonywane bezpośrednio na kanałach RGBA koloru.
- Mnożenie działa z kolorem po dowolnej stronie operatora.
- Pozostałe operacje wymagają koloru po lewej stronie operatora.
- Ta funkcja pozwala uniknąć złożonych formuł wyodrębniania składowych koloru.
- Dynamiczne cieniowanie na podstawie atrybutów jest znacznie prostsze.

Na przykład:

`@point_color * scale_linear( @NumberOfReturns, 0, 8, 0.5, 1 )`

<img src="images/entries/d215e96ce1bf086ec558dbf3587894a22cc75af1.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
### Funkcja: Modyfikowanie koloru modułu renderującego za pomocą wyrażenia
Do modułu renderującego chmurę punktów dodano modyfikator umożliwiający dostosowywanie kolorów za pomocą wyrażeń.<br />W wyrażeniu można używać wszystkich atrybutów chmury punktów, a także koloru bazowego modułu renderującego. Użytkownicy mogą łączyć wartość koloru bazowego z innym atrybutem punktu, takim jak natężenie, aby uzyskać lepszy wynik klasyfikacji i stylizacji punktów.<br />Na przykład:<br />`@point_color * (@intensity / 65535)`

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
## Układy wydruku
### Funkcja: Dodanie do elementów wykresów w układzie możliwości pobierania danych i stylu z modułu renderującego źródłowej warstwy wektorowej
Do elementów wykresów w układzie dodano nowe ustawienia:
- przełącznik 'generuj kategorie na podstawie symbolizacji warstwy', dzięki któremu oś X serii wykresu odpowiada kategoriom z modułu renderującego źródłowej warstwy wektorowej
- przełącznik 'zastosuj kolory symbolizacji warstwy', dzięki któremu renderowane wykresy przyjmują kolory symbolu przypisanego do modułu renderującego warstwy wektorowej

Użytkownik może użyć pustej serii, aby *zliczać* pasujące obiekty, lub własnego wyrażenia Y (samego pola lub pełnego wyrażenia), aby uzyskać sumę dostosowaną do swoich potrzeb (np. długości linii lub wartości atrybutu, które można sumować, itp.)

<img src="images/entries/ba82a958973bddc5c128c2b24c7cd249a81d737c.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie nowej opcji przycinania obrazu za pomocą elementu typu kształt
QGIS umożliwia teraz przycinanie obrazu w układzie za pomocą elementu typu kształt.<br />To świetny sposób na tworzenie ramek o ciekawych kształtach i maskowanie elementów obrazami (zarówno sterowanymi dynamicznie przez atrybut obiektu atlasu, jak i pochodzącymi ze statycznego źródła).<br />Przycinanie można włączyć i skonfigurować w nowej sekcji panelu właściwości obrazu.

<img src="images/entries/08cbd88117433df3beb02050b1e690886b7ee27b.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Usprawnienie zarządzania warstwami w geoprzestrzennych plikach PDF
Dodano nowe ustawienia umożliwiające uwzględnienie konfiguracji drzewa warstw QGIS (grup, kolejności, nazw, widoczności, warstw grupowych) podczas eksportu do geoprzestrzennego pliku PDF. Pozwala to użytkownikom zachować strukturę warstw, w tym zagnieżdżone grupy, przy eksporcie do geoprzestrzennego pliku PDF. Funkcja ta jest obsługiwana w układach wydruku, ale nie w standardowych zadaniach renderowania map.
- Funkcja wymaga mapy bez zablokowanych warstw.
- Eksportowane są zarówno widoczne, jak i niewidoczne warstwy projektu.
- Pliki PDF są renderowane z uwzględnieniem niestandardowej kolejności przy zachowaniu standardowych struktur drzewa.
- Atrybuty obiektów są eksportowane dla wszystkich warstw albo dla żadnej.
- Warstwy grupowe są obsługiwane jako pojedyncze warstwy mapy.
- Pasujące grupy PDF bezpośrednio obsługują widoczność elementów układu.
- Niedopasowane grupy PDF pojawiają się na dole drzewa.
- Grupy wzajemnie wykluczające się nie są obecnie obsługiwane.

<img src="images/entries/c4c92f09dc1381fac13768b1b52a192c9ed64eb8.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Berno

Funkcję opracował [Germap](https://github.com/gacarrillor)
### Funkcja: Zmiana sposobu edycji położenia prowadnic układu
Wcześniej lista prowadnic w panelu **Prowadnice** układu była ponownie sortowana przy każdej zmianie wartości położenia prowadnicy, co utrudniało edycję. Teraz lista jest sortowana dopiero po zakończeniu edycji wartości. Prowadnice w obszarze układu nadal przesuwają się na bieżąco wraz ze zmianą wartości.

<img src="images/entries/094356e9888560e7c8219f78961d49b95c317543.gif" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Wyrażenia
### Funkcja: Dodanie funkcji wyrażeń scale_cubic_bezier, obsługa interpolacji krzywą Béziera trzeciego stopnia podczas konwersji stylów MapBox
Uzupełnia istniejące funkcje scale_linear, scale_exponential i dodaje nową metodę interpolacji opartą na krzywej Béziera trzeciego stopnia. Metoda ta jest następnie używana podczas konwersji stylów MapBox korzystających z typu interpolacji "cubic-bezier".

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie funkcji wyrażeń concat_ws
Łączy wszystkie argumenty z wyjątkiem pierwszego, rozdzielając je separatorami. Pierwszy parametr służy jako separator.<br />Argumenty NULL są pomijane.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Zarządzanie danymi
### Funkcja: Dodanie pozycji „Kalkulator pól” do menu nagłówka tabeli atrybutów
W menu kontekstowym nagłówków kolumn tabeli atrybutów warstwy wektorowej dodano pozycję „Kalkulator pól”.<br />Okno kalkulatora pól otworzy się z automatycznie zaznaczonym polem wyboru „Aktualizuj istniejące pole” i odpowiednim polem wybranym już w polu kombi.<br />Działanie jest dostępne tylko dla pól, które można edytować.

<img src="images/entries/8ade61ae18cd9ec8014958f35d175ed4e5d0ed4f.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Patrice Pineault](https://github.com/TurboGraphxBeige)
### Funkcja: Dodanie kolumny domeny do zakładki Pola we właściwościach warstwy wektorowej
W zakładce **Pola** we **Właściwościach warstwy** wektorowej dodano kolumnę **Domena**, która wyświetla nazwę domeny przypisanej do każdego pola. Kolumna jest ukryta, jeśli dostawca danych nie obsługuje domen pól.

<img src="images/entries/1c3f00498dcdc50cfe69639e956828fbc74f0195.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Processing
### Funkcja: Dynamiczne wyświetlanie liczby obiektów w krokach potomnych w miarę wykonywania modelu
Podczas wykonywania modelu w oknie projektanta QGIS wyświetla teraz aktualizowaną liczbę obiektów przepływających przez połączenia modelu. W tym celu wprowadzono nowy, elastyczny element — „plakietkę” dołączaną do strzałek.<br />Uwaga:
- W plakietkach strzałek wyświetlamy teraz także wyniki inne niż liczba obiektów, np. wartości wyjść liczbowych połączonych z innym algorytmem. (Aby uniknąć przeładowania interfejsu, ciągi znaków są skracane.)
- Plakietki dziedziczą teraz kolor linii powiązanej strzałki w jej punkcie środkowym.
- Ze względów wydajnościowych liczba obiektów jest aktualizowana tylko co 100 obiektów.
- Ponieważ nie wszystkie algorytmy na bieżąco zgłaszają postęp zliczania obiektów (np. algorytmy z zewnętrznych wtyczek nie będą tego robić, przynajmniej dopóki autor wtyczki nie wykorzysta w tym celu zaktualizowanego API), QGIS zawsze zaktualizuje liczby obiektów do dokładnych wartości końcowych po zakończeniu wykonywania całego modelu. W przypadku takich modeli użytkownik zobaczy jednorazową aktualizację liczby przy strzałce na koniec wykonywania modelu, a nie w trakcie wykonywania danego kroku potomnego.

<img src="images/entries/e78e514a83f210185705a81bc6e1a8311bc025c0.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodano parametr progu pola powierzchni
Narzędzie przetwarzania do sprawdzania dziur zawiera teraz próg wielkości, który umożliwia użytkownikom filtrowanie zwracanych wyników. Jeśli pole powierzchni dziury jest większe niż podany próg, dziura nie jest uznawana za błąd.

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
### Funkcja: Dodano obsługę parametru SFCGAL wydłużania do krawędzi w algorytmie osi medialnej
W SFCGAL 2.3 algorytm przybliżonej osi medialnej ma nowy parametr `extendToEdges`. Po włączeniu tego parametru punkty końcowe osi medialnej są wydłużane do granicy poligonu wejściowego. Załączona ilustracja przedstawia różnicę między uruchomieniem algorytmu osi medialnej z tą opcją ustawioną na fałsz (kolor czerwony) i prawdę (kolor zielony).

<img src="images/entries/d1cf8c4c5dd1ef1d172745817db02a6e2628191e.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Frankfurt nad Menem

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Dodawanie algorytmów przetwarzania do menu lub paska narzędzi zdefiniowanych przez użytkownika
Użytkownicy mogą teraz dodać akcję algorytmu przetwarzania do menu lub paska narzędzi zdefiniowanych przez użytkownika. Wywołanie takiej akcji otworzy okno dialogowe umożliwiające ustawienie parametrów i uruchomienie powiązanego algorytmu przetwarzania.

<img src="images/entries/5ae9ce29dd7d2e8a7b094e3f7c129171af8a6d8f" class="img-responsive img-rounded" />

Tę funkcję sfinansowały miasto Frankfurt nad Menem i firma Oslandia

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Algorytmy losowych podzbiorów przeniesione do C++
Algorytmy przetwarzania Losowe wyodrębnianie w podzbiorach i Losowe zaznaczanie w podzbiorach zostały przeniesione z Pythona do C++, co zwiększyło ich wydajność.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
## Opcje projektu i programu
### Funkcja: Odwzorowanie topocentryczne
W QGIS dodano obsługę topocentrycznych układów współrzędnych wraz z nowym widżetem do ustawiania punktu początkowego odwzorowania, który jest włączany, gdy użytkownik jawnie wybierze opcję topocentrycznego układu współrzędnych z menu wyboru układu współrzędnych.

<img src="images/entries/405bc086bd84189e5113544155ac4ef7d85ed836.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
## Sensory
### Funkcja: Dodanie obsługi SensorThings 2.0, w tym rozszerzeń Sensing, Sampling i Relations
QGIS obsługuje teraz warstwy korzystające ze specyfikacji SensorThings 2.0, w tym z nowych rozszerzeń Sensing, Sampling i Relations.<br />Opcje te są również dostępne dla usług obsługujących SensorThings 2.0. Wersja usługi i rozszerzenia są określane dynamicznie podczas łączenia się z usługą za pośrednictwem przeglądarki lub Menedżera źródeł danych.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Wykresy profili
### Funkcja: Wyświetlanie krzywej profilu wysokościowego w 3D
QGIS udostępnia teraz w menu ustawień wykresu profilu opcję "Pokaż profil w widokach 3D", która umożliwia wyświetlanie krzywej profilu wysokościowego w 3D.<br />Krzywa jest pobierana z profilu wysokościowego, a wartości Z są ustawiane na podstawie obliczonych minimalnych i maksymalnych wartości Z danych mieszczących się w obrębie krzywej.<br />Tymczasowe obrysy poligonowe i liniowe podążają za kursorem, wskazując pozycję w profilu wysokościowym, nad którą użytkownik aktualnie zatrzymuje kursor.

<img src="images/entries/51b9332232c56ecf122b5d6205744c01a2371e42.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Dominik Cindric](https://github.com/ViperMiniQ)
## Przeglądarka
### Funkcja: Zmiana sposobu prezentowania usług ESRI REST w przeglądarce
Wprowadzono zmiany, które pomagają uporządkować zawartość usług ESRI REST w przeglądarce:
- Zduplikowane pozycje tej samej usługi udostępnianej zarówno jako mapserver (raster), jak i featureserver (wektor) są teraz ukryte. Zamiast tego wyświetlana jest tylko pozycja serwera obiektów, a możliwość wczytania jako rastra przeniesiono do menu kontekstowego otwieranego po kliknięciu tej pozycji prawym przyciskiem myszy. Naśladuje to sposób prezentowania tych usług w ArcPro, z tą różnicą, że ArcPro pozwala wczytywać je WYŁĄCZNIE jako wektory. Nie ma w nim możliwości wczytania jako rastra, gdy usługa udostępnia możliwość wykonywania zapytań.
- Nie wyświetlamy już pseudowarstwy „Wszystkie warstwy” dla pozycji mapserver. Zamiast tego przeniesiono tę funkcję do menu kontekstowego otwieranego po kliknięciu pozycji usługi mapowej prawym przyciskiem myszy. Dzięki temu zawartość usługi w przeglądarce nie jest zaśmiecana rzadko używanymi pozycjami, które nie odpowiadają rzeczywistej zawartości usługi.

Tę funkcję sfinansowała République et canton de Genève

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Dodanie polecenia Odśwież do pozycji Chmura w przeglądarce
Do menu kontekstowego pozycji **Chmura** w przeglądarce dodano polecenie **Odśwież**, które pozwala użytkownikom odświeżyć tę pozycję i wszystkie jej podpozycje.

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Źródła danych
### Funkcja: Znaczne przyspieszenie działania dostawcy danych FeatureServer podczas przeglądania map
W QGIS przebudowano sposób pobierania danych za pomocą dostawcy danych FeatureServer, znacznie zwiększając wydajność i ograniczając liczbę żądań potrzebnych do pobrania podzbioru obiektów w danym zasięgu mapy.<br />Należy pamiętać, że rzeczywista ŁĄCZNA liczba żądań potrzebnych do pobrania KAŻDEGO obiektu z usługi nie zmienia się, więc na przykład otwarcie tabeli atrybutów spowoduje wysłanie takiej samej łącznej liczby żądań.

<img src="images/entries/e3ea1f5568a403cb6c293d963c0b04351df8ea21.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała République et canton de Genève

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Włączenie równoległego wczytywania dostawców danych AFS i AMS oraz kilka powiązanych poprawek
W QGIS włączono równoległe wczytywanie dostawców danych ArcGIS FeatureServer/MapServer, co znacznie skraca czas wczytywania projektu zawierającego wiele warstw FeatureServer/MapServer.

Tę funkcję sfinansowała République et canton de Genève

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
### Funkcja: Obsługa zasobów STAC dla innych typów danych zoptymalizowanych do pracy w chmurze i magazynów blob
W QGIS dodano obsługę zasobów STAC od innych dostawców obiektowych magazynów danych w chmurze, w tym Azure i Google.<br />Rozszerza to również obsługę o inne niż GeoTiff typy danych zoptymalizowane do pracy w chmurze, takie jak JPEG2000, TileDB, chmury punktów i inne, pod warunkiem że są publikowane z odpowiednim typem MIME oznaczonym jako `cloud-optimized` lub deklaracją obsługiwanego typu zasobu.

Tę funkcję opracował [Norman Barker](https://github.com/normanb)
## QGIS Server
### Funkcja: Dodanie obsługi parametrów WMS dla ustawień HIGHLIGHT_LABELFRAME
Nowe parametry usług WMS umożliwiają konfigurację właściwości stylu ramek etykiet, w tym:
- `HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINECOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINEWIDTH`
- `HIGHLIGHT_LABELFRAMESIZE`

Na przykład:

`&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF`<br />`&MAP0:HIGHLIGHT_LABELFRAMESIZE=5`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2`

<img src="images/entries/e2ce00c7b18b3fbb012ee8e08e0def43db4959c5.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Sandro Mani](https://github.com/manisandro)
### Funkcja: Eksport OAPIF do formatu FlatGeobuf i różne poprawki
Do usługi OAPIF w QGIS Server dodano format eksportu FlatGeobuf zgodnie z [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md)

Tę funkcję sfinansowała [niemiecka grupa użytkowników QGIS (QGIS Anwendergruppe Deutschland e.V.)](https://www.qgis.de/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Programowalność
### Funkcja: Udostępnienie funkcjonalności otoczki wklęsłej poligonów
QGIS obsługuje teraz algorytm otoczki wklęsłej poligonów z biblioteki GEOS, udostępniony w PyQGIS.
1. Umożliwia użycie obiektów poligonowych (i liniowych) jako danych wejściowych algorytmu „Otoczka wklęsła dla obiektu”. Wcześniej użytkownik musiał najpierw wyodrębnić wierzchołki poligonu, aby obliczyć otoczkę wklęsłą na podstawie punktów, ale takie podejście pomija wnętrze poligonu.
2. Dodaje osobny algorytm „Wypełnij luki między poligonami”:

W odróżnieniu od standardowego algorytmu otoczki wklęsłej, otoczka wklęsła poligonów jest (potencjalnie) niewypukłym poligonem zawierającym wszystkie poligony wejściowe. Obliczona otoczka wypełnia luki między poligonami bez przecinania ich wnętrz. Ściśle podąża za zewnętrznymi granicami poligonów wejściowych, umożliwiając wypełnianie luk między nimi bez zniekształcania ich pierwotnych kształtów. Jest szczególnie przydatna w takich przypadkach jak generalizacja grup obrysów budynków, tworzenie poligonów „dzielnic” wokół kwartałów zabudowy czy usuwanie luk i łączenie rozłącznych zbiorów poligonów.<br />Więcej szczegółów na stronie https://lin-ear-th-inking.blogspot.com/2022/05/concave-hulls-of-polygons.html?m=1

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Brak .ASC przy wyodrębnianiu rastrów | [\#66319](https://github.com/qgis/QGIS/issues/66319) | [PR \#66368](https://github.com/qgis/QGIS/pull/66368) | N/A |
| \[OAPIF\] Zmiana powiększenia powoduje pobranie już wczytanych danych | [\#66358](https://github.com/qgis/QGIS/issues/66358) | To nie jest błąd |  |
| Format Gdb w QGIS wyświetla także .gdbtable i .gdbtablex, a nie tylko .gdb | [\#66279](https://github.com/qgis/QGIS/issues/66279) | To nie błąd / niepożądane |  |
| Udostępnij opcję konfiguracyjną AZURE_STORAGE_SAS_TOKEN dla połączenia z magazynem w chmurze w panelu Przeglądarka | [\#66274](https://github.com/qgis/QGIS/issues/66274) | [PR \#14731](https://github.com/OSGeo/gdal/pull/14731) | N/A |
| Filtrowanie WFS całkowicie uniemożliwia wyświetlenie warstwy | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) |
| \[OAPIF\]\[serwer\] Stronicowanie nie działa dla formatu FlatGeobuf z QGIS Server | [\#66365](https://github.com/qgis/QGIS/issues/66365) | [PR \#66399](https://github.com/qgis/QGIS/pull/66399) | N/A |
| GML do GML — konwersja powiodła się, dane wejściowe i wyjściowe w QGIS nie są takie same | [\#66413](https://github.com/qgis/QGIS/issues/66413) | To nie jest błąd |  |
| Brak limitu czasu dla warstw vsicurl podczas wczytywania projektu | [\#66496](https://github.com/qgis/QGIS/issues/66496) | [PR \#66510](https://github.com/qgis/QGIS/pull/66510) | [PR \#66539](https://github.com/qgis/QGIS/pull/66539) |
| Tabela atrybutów rastra: konwersja pustej wartości DateTime pochodzącej z GDAL jako ciąg znaków na wartość NULL | [\#66544](https://github.com/qgis/QGIS/issues/66544) | [PR \#66547](https://github.com/qgis/QGIS/pull/66547) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/en/home/)
### Funkcja: Poprawki błędów autorstwa Denisa Rouzauda (OPENGIS.ch)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| QgsSettings + QGIS4.ini + dostawca kafelków XYZ = awaria | [\#66424](https://github.com/qgis/QGIS/issues/66424) | [PR \#66450](https://github.com/qgis/QGIS/pull/66450) | N/A |
| Nie można wczytać warstwy VT na podstawie samego stylu z okna dialogowego (działa w przeglądarce) | nie zgłoszono | [PR \#66500](https://github.com/qgis/QGIS/pull/66500) | Do zrobienia |
| "naprawa": każdy wpis w widżecie odwołania do relacji jest wyświetlany kursywą | nie zgłoszono | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Denis Rouzaud (OPENGIS.ch)](http://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| \[OAPIF\] Interfejs OGC API w QGIS Server jest wykrywany jako WFS 1.1 | [\#66362](https://github.com/qgis/QGIS/issues/66362) | [PR \#66369](https://github.com/qgis/QGIS/pull/66369) | N/A |
| \[OAPIF\] Zmiana formatu obiektów nie przynosi efektu | [\#66359](https://github.com/qgis/QGIS/issues/66359) | [PR \#66386](https://github.com/qgis/QGIS/pull/66386) | N/A |
| represent_value nie działa | [\#66339](https://github.com/qgis/QGIS/issues/66339) | [PR \#66392](https://github.com/qgis/QGIS/pull/66392) | [PR \#66436](https://github.com/qgis/QGIS/pull/66436) |
| Usuń &key=pk z testów warstw tymczasowych | [\#66350](https://github.com/qgis/QGIS/issues/66350) | [PR \#66397](https://github.com/qgis/QGIS/pull/66397) | N/A |
| \[serwer\] Napraw odczyt ustawień sieciowej pamięci podręcznej ze środowiska | [\#59613](https://github.com/qgis/QGIS/issues/59613) | [PR \#66425](https://github.com/qgis/QGIS/pull/66425) | N/A |
| \[postgres\] Napraw dodawanie obiektów z danymi json/b i bytea w grupie transakcji | [\#65323](https://github.com/qgis/QGIS/issues/65323) | [PR \#66478](https://github.com/qgis/QGIS/pull/66478) | N/A |
| Nie można wczytać stylu z bazy danych źródła danych dla warstw bez geometrii. | [\#66341](https://github.com/qgis/QGIS/issues/66341) | [PR \#66486](https://github.com/qgis/QGIS/pull/66486) | N/A |
| \[wyrażenia\] Naprawa nodes() operatora IN | [\#66313](https://github.com/qgis/QGIS/issues/66313) | [PR \#66485](https://github.com/qgis/QGIS/pull/66485) | [PR \#66499](https://github.com/qgis/QGIS/pull/66499) |
| Brak limitu czasu dla warstw vsicurl podczas wczytywania projektu | [\#66496](https://github.com/qgis/QGIS/issues/66496) | Nie można odtworzyć |  |
| Kalkulator pól dopuszczał operację ciąg znaków \* liczba zmiennoprzecinkowa, co powodowało awarię programu | [\#66507](https://github.com/qgis/QGIS/issues/66507) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | N/A |
| Obliczanie wartości pola typu liczba całkowita za pomocą "id"=@row_number powodowało awarię QGIS podczas zapisywania | [\#66268](https://github.com/qgis/QGIS/issues/66268) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | N/A |
| Awaria przy próbie wczytania kafelków wektorowych OpenHistoricalMap | [\#66466](https://github.com/qgis/QGIS/issues/66466) | [PR \#66533](https://github.com/qgis/QGIS/pull/66533) | N/A |
| Wyrażenie nadpisania opartego na danych dla pola nie jest obliczane, dopóki nie zostanie edytowane dowolne pole formularza | [\#66504](https://github.com/qgis/QGIS/issues/66504) | Nie można odtworzyć |  |
| Eksport do PostgreSQL (dostępne połączenie) usuwa tabelę źródłową | [\#66228](https://github.com/qgis/QGIS/issues/66228) | [PR \#66536](https://github.com/qgis/QGIS/pull/66536) | [PR \#66570](https://github.com/qgis/QGIS/pull/66570) |
| Typy danych SpatiaLite nie są poprawnie rozpoznawane podczas tworzenia warstw zapytań za pomocą SQL | [\#66329](https://github.com/qgis/QGIS/issues/66329) | [PR \#66538](https://github.com/qgis/QGIS/pull/66538) | N/A |
| Edycja właściwości nieprawidłowej warstwy (uszkodzone źródło) nie działa | [\#66324](https://github.com/qgis/QGIS/issues/66324) | [PR \#66607](https://github.com/qgis/QGIS/pull/66607) | Niezalecane |
| QGIS ma problem z renderowaniem GeometryCollection w formacie GML, a inne przeglądarki, np. na stronie internetowej mygeodata, renderują poprawnie | [\#66225](https://github.com/qgis/QGIS/issues/66225) | Duplikat |  |
| Awaria wersji 3.44.7-Solothurn przy nowym pliku Shapefile | [\#66220](https://github.com/qgis/QGIS/issues/66220) | [PR \#66609](https://github.com/qgis/QGIS/pull/66609) | [PR \#66648](https://github.com/qgis/QGIS/pull/66648) |
| Dodaj funkcję escape() biblioteki inja do zastępowania znaków specjalnych w wartościach encjami HTML | [GHSA-cr49-pm9v-m788](https://github.com/qgis/QGIS/security/advisories/GHSA-cr49-pm9v-m788) | [PR \#66616](https://github.com/qgis/QGIS/pull/66616) | [PR \#66670](https://github.com/qgis/QGIS/pull/66670) |
| Regresja w obsłudze wartości dziesiętnych i liczby ujemnej w gradiencie kolorów w panelu stylu warstwy | [\#65566](https://github.com/qgis/QGIS/issues/65566) | [PR \#66619](https://github.com/qgis/QGIS/pull/66619) | [PR \#66671](https://github.com/qgis/QGIS/pull/66671) |
| QGIS Server: GetProjectSettings zwraca komunikat błędu „Nieprawidłowe warstwy” przy dwóch warstwach WMS | [\#65872](https://github.com/qgis/QGIS/issues/65872) | Nie można odtworzyć |  |
| histogram rastra nie działa dla rastra ze współczynnikiem skali | [\#65920](https://github.com/qgis/QGIS/issues/65920) | [PR \#66640](https://github.com/qgis/QGIS/pull/66640) | Do zrobienia |
| Pływający panel zaawansowanej digitalizacji jest zbyt wąski, by wyświetlić całą wartość | [\#65171](https://github.com/qgis/QGIS/issues/65171) | [PR \#66663](https://github.com/qgis/QGIS/pull/66663) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Utrata niestandardowego położenia paska narzędzi | [\#65862](https://github.com/qgis/QGIS/issues/65862) | [PR \#66483](https://github.com/qgis/QGIS/pull/66483) | N/A |
| Eksport układu do PDF zmienia kolory | [\#42935](https://github.com/qgis/QGIS/issues/42935) | To nie błąd (moim skromnym zdaniem problem leżał po stronie Adobe) |  |
| Zawartość układu wychodzi poza krawędź okna mapy | [\#49638](https://github.com/qgis/QGIS/issues/49638) | stała |  |
| Napraw niestabilny test test_gui_fileuploader | Nie zgłoszono | [PR \#66543](https://github.com/qgis/QGIS/pull/66543) |  |
| Ukryte akcje z paska narzędzi zdefiniowanego przez użytkownika są nadal widoczne. | Nie zgłoszono | [PR \#66620](https://github.com/qgis/QGIS/pull/66620) |  |
| QGIS nigdy nie powinien odpytywać połączeń PostGIS/WMS/WFS/itp. bez wyraźnego żądania | [\#58303](https://github.com/qgis/QGIS/issues/58303) | [PR \#66621](https://github.com/qgis/QGIS/pull/66621) | Do zrobienia |
| Hasło nie jest usuwane, gdy znajduje się na końcu URI | Nie zgłoszono | [PR \#66625](https://github.com/qgis/QGIS/pull/66625) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów autorstwa Germána Carrillo (OPENGIS.ch)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Umożliwienie QGIS dostępu do krzywych z dostawcy OGC API | Nie zgłoszono | [PR \#66452](https://github.com/qgis/QGIS/pull/66452) | N/A |
| Przekrój wysokościowy - zmiana symbolizacji warstwy powoduje awarię QGIS / Nieprawidłowa kolejność renderowania elementów przekroju wysokościowego po zmianie koloru elementu przekroju / Przekrój wysokościowy przestaje uwzględniać kolejność warstw po zmianie właściwości warstwy | [\#64952](https://github.com/qgis/QGIS/issues/64952), [\#62677](https://github.com/qgis/QGIS/issues/62677), [\#64806](https://github.com/qgis/QGIS/issues/64806) | [PR \#66360](https://github.com/qgis/QGIS/pull/66360) | N/A |
| QGIS ulega awarii podczas rejestrowania niestandardowego źródła przekroju przy włączonej opcji 'Synchronizuj warstwy z projektem' | [\#65056](https://github.com/qgis/QGIS/issues/65056) | [PR \#66455](https://github.com/qgis/QGIS/pull/66455) | N/A |
| QGIS zawiesza się podczas otwierania kalkulatora rastra (Mój QGIS zawiesza się przy próbie otwarcia kalkulatora rastra) | [\#66327](https://github.com/qgis/QGIS/issues/66327) | Nie można odtworzyć |  |
| Zapewnij spójność w MultiCurves: nie zezwalaj na NurbsCurves | Nie zgłoszono | [PR \#66676](https://github.com/qgis/QGIS/pull/66676) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Davida Signera (OPENGIS.ch)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Naprawa działania displayString pola dla prostych wartości JSON | Nie zgłoszono | [PR \#66575](https://github.com/qgis/QGIS/pull/66575) | N/A |
| Naprawa nieprawidłowego zachowania przy wykrywaniu widżetów dla pól JSON | [\#62377](https://github.com/qgis/QGIS/issues/62377) | [PR \#66494](https://github.com/qgis/QGIS/pull/66494) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [David Signer (OPENGIS.ch)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa (Lutra Consulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| QGIS 4 w systemie Windows instaluje wtyczkę z listą ACL, która nie uwzględnia SYSTEM ani Administrators | [\#66515](https://github.com/qgis/QGIS/issues/66515) | [PR \#66576](https://github.com/qgis/QGIS/pull/66576) | N/A |
| Awaria po kliknięciu niedostępnej warstwy w panelu Warstwy | [\#65913](https://github.com/qgis/QGIS/issues/65913) | [PR \#66578](https://github.com/qgis/QGIS/pull/66578) | Do zrobienia |
| OGC API w QGIS Server: Parametry limitu i przesunięcia ignorowane, gdy wtyczka zmienia parametry | [\#65858](https://github.com/qgis/QGIS/issues/65858) | stała | [PR \#66480](https://github.com/qgis/QGIS/pull/66480) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów wprowadzone przez Loïca Bartolettiego (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Przywrócenie działania QGIS z GDAL \>= 3.13 | [zatwierdzenie ffdb8e3](https://github.com/qgis/QGIS/commit/ffdb8e3b27035478c533f37087505e749cc15b9b) | [PR \#66615](https://github.com/qgis/QGIS/pull/66615) | N/A |
| concat() zwraca NULL, gdy wszystkie argumenty mają wartość NULL: powinna zwracać pusty ciąg znaków | [\#65808](https://github.com/qgis/QGIS/issues/65808) | [PR \#66618](https://github.com/qgis/QGIS/pull/66618) | Do zrobienia |
| Usunięcie wszystkich części geometrii tworzy pustą geometrię zamiast NULL | [\#65453](https://github.com/qgis/QGIS/issues/65453) | Prace w toku | Do zrobienia / Niezalecane ? |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów wprowadzone przez Alexandra Bruya (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Usunięta ostatnia seria nadal widoczna na wykresie | [\#63466](https://github.com/qgis/QGIS/issues/63466) | Nie można odtworzyć |  |
| Wyszarz opcję „Używaj tylko obiektów przecinających obiekty atlasu” dla elementu wykresu w układzie, jeśli atlas nie jest włączony | [\#65612](https://github.com/qgis/QGIS/issues/65612) | [PR \#66283](https://github.com/qgis/QGIS/pull/66283) | N/A |
| Zarządzanie bazami danych | [\#59470](https://github.com/qgis/QGIS/issues/59470) | Nie można odtworzyć |  |
| Algorytm „Generuj obraz profilu wysokościowego” nie proponuje formatów obrazu dla pliku wyjściowego | [\#64915](https://github.com/qgis/QGIS/issues/64915) | [PR \#66286](https://github.com/qgis/QGIS/pull/66286) | [PR \#66445](https://github.com/qgis/QGIS/pull/66445) |
| Ubuntu 23.04: nie można załadować biblioteki /usr/lib/qgis/plugins/libplugin_grass8.so | [\#55159](https://github.com/qgis/QGIS/issues/55159) | To nie błąd/informacja zwrotna |  |
| Wynik zwracany przez layer_property (layer, 'type') zależy od języka interfejsu użytkownika | [\#65009](https://github.com/qgis/QGIS/issues/65009) | [PR \#66300](https://github.com/qgis/QGIS/pull/66300) | [PR \#66446](https://github.com/qgis/QGIS/pull/66446) |
| Pływający panel zaawansowanej digitalizacji nie powinien umożliwiać edycji wszystkich pól | [\#65173](https://github.com/qgis/QGIS/issues/65173) | [PR \#66303](https://github.com/qgis/QGIS/pull/66303) | [PR \#66447](https://github.com/qgis/QGIS/pull/66447) |
| Zliczanie w algorytmie „Złącz atrybuty według lokalizacji (podsumowanie)” zwraca Null | [\#40108](https://github.com/qgis/QGIS/issues/40108) | [PR \#66322](https://github.com/qgis/QGIS/pull/66322) | [PR \#66448](https://github.com/qgis/QGIS/pull/66448) |
| Przenoszenie na Qt6: użyj size_t jako typu zwracanego przez qHash() | [\#44351](https://github.com/qgis/QGIS/issues/44351) | [PR \#66477](https://github.com/qgis/QGIS/pull/66477) | N/A |
| Okno wyboru pliku źródłowego obrazu nie otwiera się w katalogu biblioteki symboli programu (Windows) | [\#37308](https://github.com/qgis/QGIS/issues/37308) | [PR \#66342](https://github.com/qgis/QGIS/pull/66342) | [PR \#66449](https://github.com/qgis/QGIS/pull/66449) |
| TestQgsProcessingAlgsPt2::exportMeshOnGrid() | [\#48605](https://github.com/qgis/QGIS/issues/48605) | Nie można odtworzyć |  |
| TestQgsProcessingAlgs::convertGpsData() kończy się niepowodzeniem | [\#45588](https://github.com/qgis/QGIS/issues/45588) | Nie można odtworzyć/To nie błąd |  |
| Parametr OPTIONS algorytmu gdal:merge nie jest wyświetlany przy użyciu execAlgorithmDialog | [\#66396](https://github.com/qgis/QGIS/issues/66396) | To nie jest błąd |  |
| projects/anonymize_saved_projects wydaje się niedostępne w nowym drzewie ustawień | [\#65844](https://github.com/qgis/QGIS/issues/65844) | To nie jest błąd |  |
| Błąd dotyczący nazwy pliku .Shp | [\#62655](https://github.com/qgis/QGIS/issues/62655) | To nie jest błąd |  |
| Utwórz wirtualną chmurę punktów (VPC): okno dialogowe dodaje rozszerzenie .las do pliku wynikowego | [\#61934](https://github.com/qgis/QGIS/issues/61934) | Nie można odtworzyć |  |
| QGIS deklaruje możliwość otwierania wszystkich plików .jpg (w Lubuntu) | [\#60911](https://github.com/qgis/QGIS/issues/60911) | [PR \#66472](https://github.com/qgis/QGIS/pull/66472) |  |
| QGIS chce otwierać wszystkie pliki .json, również te niezwiązane z żadnymi danymi przestrzennymi | [\#61215](https://github.com/qgis/QGIS/issues/61215) | Nie można odtworzyć |  |
| Macierz odległości nie generuje prawidłowych pól przy użyciu macierzy typu N x T | [\#29165](https://github.com/qgis/QGIS/issues/29165) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Macierz odległości zwraca nieprawidłowy rekord/wynik przy użyciu liniowej macierzy odległości z k=1 | [\#45493](https://github.com/qgis/QGIS/issues/45493) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Pliki QLR nie są skojarzone z QGIS | [\#56844](https://github.com/qgis/QGIS/issues/56844) | Nie można odtworzyć |  |
| TestQgsDatumTransformDialog kończy się niepowodzeniem | [\#48883](https://github.com/qgis/QGIS/issues/48883) | Nie można odtworzyć |  |
| TestProcessingGui::testDatabaseSchemaWrapper() Przechwycono nieobsłużony wyjątek | [\#48885](https://github.com/qgis/QGIS/issues/48885) | Nie można odtworzyć |  |
| Element strzałki w układzie ma znacznik początkowy skierowany w niewłaściwą stronę | [\#59078](https://github.com/qgis/QGIS/issues/59078) | [PR \#66558](https://github.com/qgis/QGIS/pull/66558) |  |
| Układ współrzędnych zdefiniowany przez użytkownika znika | [\#57806](https://github.com/qgis/QGIS/issues/57806) | [PR \#66572](https://github.com/qgis/QGIS/pull/66572) |  |
| Narzędzia rastrowe - Generuj kafelki XYZ (katalog) zawsze tworzy 0 kafelków | [\#60069](https://github.com/qgis/QGIS/issues/60069) | To nie jest błąd |  |
| Błąd zliczania kafelków na poszczególnych poziomach w narzędziu Generuj kafelki XYZ (katalog) | [\#62157](https://github.com/qgis/QGIS/issues/62157) | [PR \#66606](https://github.com/qgis/QGIS/pull/66606) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Autorem tej funkcji jest [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono zakleszczenie podczas renderowania warstw adnotacji | Nie zgłoszono | [PR \#66712](https://github.com/qgis/QGIS/pull/66712) | [PR \#66742](https://github.com/qgis/QGIS/pull/66742) |
| Naprawiono błędy powodujące awarie w QgsFeatureListComboBox, gdy warstwa jest wyładowana | Nie zgłoszono | [PR \#66697](https://github.com/qgis/QGIS/pull/66697) | [PR \#66708](https://github.com/qgis/QGIS/pull/66708) |
| Każdy wpis w widżecie odwołania do relacji jest wyświetlany kursywą | Nie zgłoszono | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) | Niewskazane |
| Naprawiono błędnie działający widżet kolorów rzeźby terenu w narzędziach przetwarzania | Nie zgłoszono | [PR \#66602](https://github.com/qgis/QGIS/pull/66602) | Niewskazane |
| Naprawiono stratną konwersję obrazów w QgsImageCache | Nie zgłoszono | [PR \#66585](https://github.com/qgis/QGIS/pull/66585) | Niewskazane |
| Naprawiono błąd powodujący awarię przy ustawianiu niekwadratowych tekstur skyboxa 3D | [\#66560](https://github.com/qgis/QGIS/issues/66560) | [PR \#66580](https://github.com/qgis/QGIS/pull/66580) | N/A |
| Naprawiono sporadycznie występujące błędy testów rastrów GRASS | Nie zgłoszono | [PR \#66546](https://github.com/qgis/QGIS/pull/66546) | N/A |
| Naprawiono problemy ze skalowaniem symbolizacji na ekranach HiDPI | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66531](https://github.com/qgis/QGIS/pull/66531) | Niewskazane |
| Naprawiono problemy ze skalowaniem symbolizacji na ekranach HiDPI | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66530](https://github.com/qgis/QGIS/pull/66530) | Niewskazane |
| Naprawiono działanie widżetu koła kolorów na urządzeniach ze współczynnikiem skalowania pikseli | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66529](https://github.com/qgis/QGIS/pull/66529) | Niewskazane |
| Zastosowano poprawną metodę bezstratnego zapisu kolorów materiałów typu metaliczność–chropowatość | Nie zgłoszono | [PR \#66521](https://github.com/qgis/QGIS/pull/66521) | N/A |
| Zapewniono otwieranie próbnika kolorów bezpośrednio w panelu stylu dla ustawień 3D | Nie zgłoszono | [PR \#66520](https://github.com/qgis/QGIS/pull/66520) | Niewskazane |
| Naprawiono nieprawidłowe wyrównanie pól liczbowych ze strzałkami w oknie dialogowym kolorów | Nie zgłoszono | [PR \#66498](https://github.com/qgis/QGIS/pull/66498) | Niewskazane |
| Zastosowano materiał niepodlegający oświetleniu zamiast materiału Phonga tam, gdzie jest to bardziej odpowiednie | Nie zgłoszono | [PR \#66490](https://github.com/qgis/QGIS/pull/66490) | Niewskazane |
| Zwiększono limit liczby rysowanych znaczników siatki | [\#45113](https://github.com/qgis/QGIS/issues/45113) | [PR \#66403](https://github.com/qgis/QGIS/pull/66403) | Niewskazane |
| Naprawiono nieprawidłowo sformatowane metadane HTML warstw Postgres | Zgłoszono na liście dyskusyjnej | [PR \#66402](https://github.com/qgis/QGIS/pull/66402) | Nie dotyczy - tylko qt 6 |
| Naprawiono powolne zliczanie obiektów w filtrowanych warstwach SQL Server | [\#64894](https://github.com/qgis/QGIS/issues/64894) | [PR \#66401](https://github.com/qgis/QGIS/pull/66401) | Niewskazane |
| Częściowe skrócenie czasu tworzenia widżetu kreatora wyrażeń | Nie zgłoszono | [PR \#66385](https://github.com/qgis/QGIS/pull/66385) | Niewskazane |
| Użycie prawidłowej domyślnej czcionki tekstu legendy na symbolu | Powiązane z [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66384](https://github.com/qgis/QGIS/pull/66384) | Niewskazane |
| Wyłączenie ostrzeżeń o brakującej czcionce MS Shell Dlg | [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66383](https://github.com/qgis/QGIS/pull/66383) | Niewskazane |
| Dodanie jawnego operatora konwersji do bool w QgsLayerTreeNode | [\#65755](https://github.com/qgis/QGIS/issues/65755) | [PR \#66381](https://github.com/qgis/QGIS/pull/66381) | Tylko QGIS 4 |
| WMS: zapewnienie zapisywania ustalonego układu współrzędnych w źródłach dostawcy/warstwy | Nie zgłoszono | [PR \#66379](https://github.com/qgis/QGIS/pull/66379) | Niewskazane |
| Naprawa zawijania tekstu tytułu/grupy/podgrupy legendy według maksymalnej długości wiersza | [\#66281](https://github.com/qgis/QGIS/issues/66281) | [PR \#66338](https://github.com/qgis/QGIS/pull/66338) |  |
| Naprawiono błąd powodujący nadmierne oddalenie widoku modelu przy otwieraniu okna Projektowanie modelu | Nie zgłoszono | [PR \#66335](https://github.com/qgis/QGIS/pull/66335) | Tylko QGIS 4 |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
