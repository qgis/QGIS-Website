---
HasBanner: false
draft: false
releaseDate: '2016-07-08'
section: projekt
sidebar: true
title: Wykaz zmian dla QGIS 2.16
type: visual-changelog

---
{{<content-start >}}
# Wykaz zmian dla QGIS 2.16{#changelog216 }
![obraz1](images/projects/b4bbe21d5002a4b73ba27f5abf4e4aaea61d161f.png)

Data wydania: 2016-07-08

Oto dziennik zmian kolejnego wydania QGIS — wersji 2.16.0 \'Nødebo\'. Department of Geoscience and Natural Resource Management Forest and Landscape College w Nødebo był gospodarzem pierwszej międzynarodowej konferencji QGIS i spotkania programistów w maju 2015 r.

**To nie jest wydanie z długoterminowym wsparciem**

To wydanie nie jest oznaczone jako wydanie z długoterminowym wsparciem (LTR). Użytkowników, którzy chcą mieć wersję QGIS, która się nie zmienia i otrzymuje poprawki błędów przez co najmniej 1 rok, zachęcamy do korzystania z aktualnego wydania LTR 2.14 (które wraz z wydaniem QGIS 2.16 staje się naszym oficjalnym wydaniem LTR).

**Nowe funkcje w QGIS 2.16 \'Nødebo\'**

Jeśli aktualizujesz QGIS z wersji 2.14, w tym wydaniu znajdziesz wiele nowych funkcji. Zachęcamy do zapoznania się z dziennikami zmian [poprzednich wydań](https://www.qgis.org/en/site/forusers/visualchangelogs.html), ponieważ QGIS 2.16 zawiera również wszystkie funkcje udostępnione w tych wydaniach.

Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org).

[![Przedstawiamy Nødebo](images/pronouncingnodebo.png)](http://www.youtube.com/watch?v=GKg2SHmBExs)

Jak wymawiać Nødebo\...

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek w ramach wolontariatu (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Wam do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na [qgis.org](https://qgis.org) i pomóż nam!

QGIS jest wspierany przez darczyńców i sponsorów. Aktualną listę darczyńców, którzy wsparli projekt większymi i mniejszymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, szczegóły znajdziesz na [naszej stronie poświęconej sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co sześć miesięcy, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę obecnych sponsorów zamieszczamy poniżej — serdecznie dziękujemy wszystkim naszym sponsorom!

QGIS jest wolnym oprogramowaniem i nie musisz nic płacić, aby z niego korzystać — chcemy wręcz zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi do podejmowania decyzji przestrzennych przyczyni się do stworzenia lepszego społeczeństwa dla całej ludzkości. Jeśli możesz wesprzeć QGIS, możesz [![przekazać darowiznę tutaj](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html).

{{<table-of-contents >}}
## Sponsorzy QGIS w wersji 2.16.0
Corocznie otrzymujemy również wsparcie od różnych organizacji które doceniają naszą pracę i chcą umożliwić dalsze rozwijanie projektu. Poniżej znajduje się lista sponsorów którym serdecznie dziękujemy!

{{<fund type="changelog" >}}
## General
### Funkcja: Kopiowanie obiektów w formacie GeoJSON
Dotychczasowe ustawienie dołączania WKT podczas kopiowania obiektów zastąpiono możliwością wyboru sposobu kopiowania obiektów: \"Zwykły tekst, tylko atrybuty\", \"Zwykły tekst, geometria WKT\" oraz nową opcją \"GeoJSON\". Po wybraniu opcji \"GeoJSON\" kopiowanie obiektów w QGIS umieści w schowku ich tekstową reprezentację w formacie GeoJSON, co ułatwi wklejanie do innych aplikacji lub kodu JavaScript. Ustawienia te można znaleźć w `Settings -> Options -> Data Sources -> Copy features as`.

![obraz95](images/entries/826068a22b7e7d472720f2404e293fc81de32850.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zapisywanie zakładek przestrzennych w plikach projektu
Tworząc zakładkę przestrzenną, możesz teraz wybrać zapisanie jej w pliku aktywnego projektu. Przewiń zawartość panelu zakładek w poziomie, aby znaleźć pole wyboru włączające tę możliwość.

![obraz96](images/entries/fe01b36ab39b8cc21e6ec875c4baadc890cf6519.png.400x300_q85_crop.webp)

Autorem tej funkcji jest [Stéphane Brunner](http://www.camptocamp.com/)
### Funkcja: Obsługa komunikatów GNSS GNRMC
QGIS może teraz obsługiwać dane satelitarne GLONASS (wiersze \$GN\*), aby uzyskać dokładniejszą pozycję z zewnętrznych odbiorników GPS/GNSS.

![obraz97](images/entries/9d13c0c632da1e70199f035ce5a186c018da2cef.png.400x300_q85_crop.webp)

Autorem tej funkcji jest Ondřej Fibich
### Funkcja: Wklejanie obiektów GeoJSON bezpośrednio do QGIS
Mechanizm obsługi schowka w QGIS potrafi teraz odczytywać wiele dodatkowych formatów tekstowych, w tym natywnie obsługuje kolekcje obiektów GeoJSON. Pozwala to kopiować ciągi znaków GeoJSON i wklejać je bezpośrednio do QGIS, gdzie są automatycznie przekształcane w obiekty i geometrie QGIS.

![obraz98](images/entries/b649df59dc031b26896e9bba2e20c8380081b741.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszenia podpowiedzi na mapie
- Ustawienie widoczności podpowiedzi na mapie jest teraz zachowywane między sesjami
- Podpowiedzi na mapie mogą teraz wyświetlać treści HTML, w tym obrazy, filmy i linki URL

![obraz99](images/entries/96467c2c86ede6392190f021d266ee0e7ed6cbb5.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [OPENGIS.ch GmbH](http://www.opengis.ch)

Tę funkcję opracował [Marco Bernasocchi (OpenGIS.ch)](http://www.opengis.ch)
### Funkcja: Ikony MIME na pulpicie dla typów plików QGIS
Teraz łatwiej rozpoznać i rozróżnić typy plików QGIS w menedżerze plików systemu operacyjnego. Dostępne są teraz ikony MIME na pulpicie dla następujących typów plików:
- \*.qgs - plik projektu QGIS
- \*.qml - plik ustawień warstwy
- \*.qlr - plik definicji warstwy
- \*.qpt - plik szablonu kompozytora wydruków

![obraz100](images/entries/9161a4c36a0149b32cd18119954ac32ce42788a6.PNG.400x300_q85_crop.webp)

Tę funkcję opracował [Alexandre Neto](https://gisunchained.wordpress.com/)
## Interfejs użytkownika
### Funkcja: Lupa widoku mapy
Do QGIS dodano narzędzie lupy, które pozwala powiększać mapę przy zadanej skali. Umożliwia to powiększenie mapy bez zmiany jej skali, co ułatwia precyzyjne dostosowanie położenia etykiet i symboli. Dodatkowo w ustawieniach można określić domyślną wartość powiększenia, co jest bardzo przydatne w przypadku ekranów o wysokiej rozdzielczości!

![obraz41](images/entries/4991ffccebf8da94cd01acc1139f52d389731549.gif)

Tę funkcję sfinansował [projekt QWAT](https://github.com/qwat)

Tę funkcję opracował [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funkcja: Usprawnienia powiększania i pomniejszania mapy
QGIS 2.16 wprowadza usprawnienia sposobu powiększania i pomniejszania widoku mapy.
- Przytrzymanie klawisza `Ctrl` podczas powiększania lub pomniejszania mapy rolką myszy pozwala teraz zmieniać powiększenie mniejszymi krokami. Dzięki temu widok mapy zachowuje się tak samo jak kompozytor wydruków.
- Naciśnięcie `Ctrl++` lub `Ctrl+-` natychmiast powiększa lub pomniejsza widok mapy
- Gdy aktywne są niektóre narzędzia mapy, możesz powiększyć widok w sposób znany z map internetowych: przytrzymaj `Shift` i narysuj prostokąt na mapie, aby przybliżyć wskazany obszar. Ta funkcja jest włączona dla narzędzi mapy innych niż narzędzia zaznaczania (ponieważ używają one klawisza Shift do dodawania do zaznaczenia) i narzędzia edycji.

![obraz42](images/entries/5817785cf3d18db78669c2eb2c2be0cf606c3783.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Przeprojektowany interaktywny edytor gradientów
Edytor palet gradientowych został przebudowany i wyposażony w interaktywne elementy sterujące, które ułatwiają modyfikowanie gradientów. Okno dialogowe zawiera teraz także interaktywny wykres do modyfikowania węzłów gradientu za pomocą wartości kolorów HSV lub RGB. Nowy edytor oferuje:
- przeciągaj, aby przesuwać punkty kontrolne gradientu
- kliknij dwukrotnie, aby dodać nowy punkt kontrolny
- naciśnięcie klawisza Delete usunie zaznaczony punkt kontrolny
- naciskanie klawiszy strzałek przesuwa zaznaczony punkt kontrolny, a przytrzymanie klawisza Shift podczas naciskania klawisza strzałki powoduje większe przesunięcie
- przeciągnij i upuść kolor na widżet, aby dodać nowy punkt kontrolny

![obraz43](images/entries/dca557436392cf51e05a0c77fa915b5e94013d2c.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Wybór domyślnego widoku okna dialogowego atrybutów
W poprzednich wersjach QGIS okno dialogowe atrybutów zawsze otwierało się w widoku tabeli. Teraz możesz wybrać, czy okno ma domyślnie otwierać się zawsze w widoku tabeli, w widoku formularza, czy też zapamiętywać ostatnio używany widok.

![obraz44](images/entries/53f72a9cf1bf32d73eb5174c37e54c60002b9707.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszenia wyskakujących kalendarzy
Dzisiejsza data jest teraz wyróżniona w wyskakujących widżetach kalendarza, co ułatwia wybór daty względem bieżącego dnia.

![obraz45](images/entries/83b0414698c309c7afacb9da1b01370cff94497d.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszone próbniki kolorów
Rozwijane menu przycisków kolorów wyświetlają teraz koło barw, co pozwala bardzo szybko dostosowywać kolory.

![obraz46](images/entries/1f485fa58f218aa481acf0c118907a1cd60fd682.gif)

Tę funkcję opracował [Nathan Woodrow](http://nathanw.net)
### Funkcja: Kopiowanie zawartości komórki z tabeli atrybutów
W menu kontekstowym otwieranym po kliknięciu prawym przyciskiem myszy komórki w tabeli atrybutów dostępna jest teraz nowa pozycja o nazwie `Copy cell content`. Kliknięcie tego przycisku kopiuje zawartość komórki do schowka, niezależnie od rodzaju widżetu.

![obraz47](images/entries/968170742ce1d075c6ab1c462e682ea4fd8c5225.png.400x300_q85_crop.webp)

Tę funkcję opracował [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funkcja: Ulepszona obsługa HiDPI
Użytkownicy ekranów HiDPI zauważą ulepszony interfejs użytkownika dzięki dalszym pracom nad dostosowaniem ikon do korzystania z obrazów SVG. Od wersji QGIS 2.16 wszystkie paski narzędzi są zgodne z HiDPI.

![obraz48](images/entries/e60e55de87e8d2558134f9c9552ef41295642217.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Ulepszone działanie narzędzia zaznaczania na mapie
Dopracowano zachowanie narzędzi zaznaczania na mapie, wprowadzając następujące zmiany:

Przy zaznaczaniu przez kliknięcie i przeciągnięcie:
- przytrzymanie `Shift` = dodanie do zaznaczenia
- przytrzymanie `Ctrl` = odjęcie od zaznaczenia
- przytrzymanie `Ctrl+Shift` = wyznaczenie przecięcia z bieżącym zaznaczeniem
- przytrzymanie `Alt` (można go też używać z `Shift`/`Ctrl`) = zmiana trybu zaznaczania z \"przecina\" na \"całkowicie zawiera\"

Przy zaznaczaniu pojedynczym kliknięciem:
- przytrzymanie `Shift` lub `Ctrl` = przełączenie stanu zaznaczenia obiektu (tj. dodanie do bieżącego zaznaczenia lub usunięcie z niego)

Ta zmiana ujednolica zachowanie widoku mapy z zachowaniem innych aplikacji do projektowania, a także kompozytora wydruków.

![obraz49](images/entries/4688ab87c97f9c773a62e3c1d5ceaa615cab8b0e.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Aktualizacje dokumentacji
### Nowość: Dokumentacja QGIS 2.14
Dzięki automatycznemu tworzeniu zgłoszeń w repozytorium dokumentacji dla każdej nowej funkcji QGIS mamy teraz pewność, że wszystkie nowe funkcje są już opisane w dokumentacji.

Zespół dokumentacji intensywnie pracował nad trzema wydaniami QGIS: 2.10, 2.12 i 2.14, dzięki czemu dokumentacja jest teraz aktualna dla bieżącego wydania QGIS z długoterminowym wsparciem. To około 180 nowych funkcji udokumentowanych w ciągu 4 miesięcy.

Jeśli uważasz, że w dokumentacji brakuje opisu jakichś funkcji, śmiało dodaj nowe zgłoszenie, napisz krótki tekst opisujący daną funkcję lub, jeszcze lepiej, prześlij własne uzupełnienia.

Zespół dokumentacji pracował także nad ulepszeniem wytycznych dotyczących dokumentacji, aby ułatwić nowym autorom wnoszenie wkładu i pomóc tłumaczom.

W najbliższych miesiącach zespół dokumentacji będzie intensywnie pracował nad udokumentowaniem bieżącego stabilnego wydania QGIS (2.16).

![obraz51](images/entries/3d6aea22a76278945fcbaebcb6e959c6f4f8790e.png.400x300_q85_crop.webp)

Sprawdź kamienie milowe 2.10, 2.12 i 2.14, aby zobaczyć wszystkie wykonane prace nad dokumentacją:
- <https://github.com/qgis/QGIS-Documentation/milestone/5>
- <https://github.com/qgis/QGIS-Documentation/milestone/4>
- <https://github.com/qgis/QGIS-Documentation/milestone/3>

### Funkcja: Dokumentacja systemu uwierzytelniania w podręczniku użytkownika
Funkcje systemu uwierzytelniania wprowadzone we wcześniejszych wersjach QGIS (2.12 i 2.14) są teraz w pełni udokumentowane w podręczniku użytkownika, co znacznie ułatwi zrozumienie systemu i rozpoczęcie korzystania z niego.

![obraz50](images/entries/2408c7661583ab3114123624225f8f8422c634a3.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [Boundless](http://boundlessgeo.com/)

Tę funkcję opracował Larry Shaffer
## Styl
### Funkcja: Warstwa symbolu strzałki
Warstwa symbolu \"strzałka\" umożliwia rysowanie prostych lub zakrzywionych strzałek na podstawie warstwy liniowej.

W trybie zakrzywionym węzły warstwy liniowej, do której zastosowano tę warstwę symbolu, służą jako punkty kontrolne łuków okręgów. Strzałki można wypełniać dowolnym istniejącym stylem wypełnienia obsługiwanym przez QGIS. Ustawienia pozwalają również wybrać typ strzałki (z jednym lub dwoma grotami, pełnej lub połówkowej), jej szerokość (która może być zmienna) oraz rozmiar grotów.

![obraz52](images/entries/000cc7827fe96aa72aedb646e6497cc69a050396.png.400x300_q85_crop.webp)

Tę funkcję sfinansowali [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/) i Andreas Neumann

Tę funkcję opracował [Hugo Mercier](http://oslandia.com/)
### Funkcja: Nowy typ warstwy symbolu \"Wypełniony znacznik\"
\"Wypełniony znacznik\" przypomina warstwę symbolu prostego znacznika, z tą różnicą, że do renderowania znacznika używa podrzędnego symbolu wypełnienia. Pozwala to stosować do renderowania znaczników wszystkie istniejące w QGIS style wypełnienia (i obrysu), np. wypełnienie gradientowe lub wypełnienie gradientem od krawędzi.

![obraz53](images/entries/6107e2a6192e6d459fce2f0a1d9da99680dc53b0.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowe symbole dostępności i symbole dla osób słabowidzących
W kolekcji symboli SVG programu QGIS są teraz dostępne dodatkowe symbole związane z dostępnością i osobami słabowidzącymi.

![obraz54](images/entries/7f6fc338b6f85fb59cd6e5e79b27899724e1c33e.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Nowość: Nowe proste symbole znaczników
- półkole, jedna trzecia i ćwiartka koła
- znaczniki w kształcie połowy trójkąta
- wypełnione znaczniki w kształcie krzyża i sześciokąta
- znacznik eliptyczny w kształcie rombu

![obraz55](images/entries/e5f7ea942c155a0a8dff05c60aca0f299907ee02.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Nowość: Mechanizm renderujący \"Brak symbolu\"
Po wybraniu nowego mechanizmu renderującego \"Brak symbolu\" w QGIS 2.16 dla obiektów nie będą rysowane żadne symbole, ale etykiety, diagramy i inne elementy niebędące symbolami nadal będą wyświetlane.

Nadal można zaznaczać obiekty warstwy w widoku mapy, a zaznaczone obiekty będą renderowane z użyciem domyślnego symbolu. Obiekty poddawane edycji również będą wyświetlane.

To wygodny sposób obsługi warstw, dla których chcesz wyświetlać tylko etykiety lub diagramy, bez konieczności renderowania symboli z całkowicie przezroczystym wypełnieniem/obrysem, aby osiągnąć ten efekt. Sam tytuł może nie sugerować niczego przydatnego — ale to całkiem wygodne rozwiązanie!

![obraz56](images/entries/4e02691b64446f5a36f4faf3cc4906726cf57aad.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Większa kontrola nad renderowaniem punktów w wypełnieniu centroidem
Dodano opcję określającą, czy znacznik ma być rysowany na wszystkich częściach obiektów wieloczęściowych, czy tylko na jednej z nich.

![obraz57](images/entries/1a5e1daeefff5beb028c3230fffd86624974acea.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Ustawienie obrysu znaczników z czcionki
Znaczniki z czcionki mogą teraz mieć obrys, co może poprawić widoczność takich symboli dzięki dodaniu kolorowej otoczki. Znaki z czcionek obsługujących emoji mogą służyć jako atrakcyjne znaczniki, gdy zastosuje się gruby obrys.

![obraz58](images/entries/be266e3dace9cc7011bfea6bab34ee8e4ade414e.jpeg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Ustawianie stylu połączenia obrysu znaczników prostych, eliptycznych i z czcionki
Użytkownicy mogą teraz zmieniać styl połączenia obrysów znaczników prostych, eliptycznych i z czcionki, aby precyzyjnie dostosować ich symbolizację.

![obraz59](images/entries/c6b3a2f051a8c4e3f82c5cb6a995ae150acccb4b.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Nowe narzędzie mapy do interaktywnego ustawiania przesunięcia symbolu punktowego
Umożliwia ustawianie przesunięcia punktu, jeśli przesunięcie jest powiązane z polem za pomocą nadpisania opartego na danych. Pole przesunięcia powinno być polem tekstowym. Narzędzie mapy do interaktywnego ustawiania przesunięcia znajduje się na pasku narzędzi `Advanced digitizing`, w grupie ikon z narzędziem `Rotate Point Symbols`. Przykład pokazano na załączonej animacji. Pamiętaj, że przy kolejnych korektach przesunięcia należy rozpoczynać przeciąganie od znacznika pierwotnego wierzchołka punktu, a nie od bieżącego położenia symbolu wyświetlanego na mapie.

![obraz60](images/entries/56a9953a6923d6b9b481b099a5a9dfec0146ba90.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Panel stylów
Panel stylów to nowy, znacznie wydajniejszy sposób zarządzania stylami warstw w QGIS. Zapewnia podgląd zmian stylu na bieżąco, pełną obsługę cofania / ponawiania oraz pozwala pracować nad opracowaniem kartograficznym mapy z mniejszą liczbą rozpraszających elementów. Szczegółowy przegląd funkcji panelu stylów znajdziesz w artykułach [panel stylów — część 1](https://nathanw.net/2016/06/25/improving-you-styling-with-the-qgis-style-dock-part-1/) i [panel stylów — część 2](https://nathanw.net/2016/06/29/qgis-style-dock-part-2-plugin-panels/).

![obraz61](images/entries/92389e4750d63c3842286fa43fe5ef2214f7c6dd.gif)

Autorem tej funkcji jest [Nathan Woodrow](https://nathanw.net/)
## Etykietowanie
### Funkcja: Narzędzia etykietowania na mapie działają teraz z etykietowaniem opartym na regułach
W poprzednich wersjach QGIS przy etykietowaniu opartym na regułach nie można było używać narzędzi etykietowania na mapie do interaktywnego rozmieszczania i obracania etykiet. Teraz jest to możliwe.

![obraz62](images/entries/fffc27648a04732d7d051734705ccef544b24fba.gif)

Autorem tej funkcji jest Martin Dobias
## Kartodiagram
### Funkcja: Pozycje legendy dla rozmiaru diagramów
We właściwościach diagramów dodano nową zakładkę \"legenda\", która pozwala włączać/wyłączać zarówno dotychczasową legendę atrybutów, jak i nową legendę rozmiaru. Legenda rozmiaru ma konfigurowalny symbol znacznika.

![obraz63](images/entries/eb51ab12f096acf0422786510fc15324060fe9e1.png.400x300_q85_crop.webp)

Ta funkcja została sfinansowana przez [ADUGA](http://www.aduga.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Wybór jednostki szerokości obrysu
Można teraz wybrać jednostkę szerokości obrysu. Pozwala to tworzyć diagramy o rozmiarach wyrażonych w jednostkach mapy, które będą się powiększać i zmniejszać w zależności od skali mapy, zachowując stałą szerokość obrysu wyrażoną w milimetrach.

![obraz64](images/entries/932c792c43a94b8236ea803ae334c1a3d9f447ef.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://imhere-asia.com/)
### Funkcja: Diagramy zachowują się jak etykiety i można nimi zarządzać z paska narzędzi
Pierwotnie dostępny był pasek narzędzi etykiet umożliwiający:
- określać ustawienia etykietowania dla etykiet bieżącej warstwy
- wyróżniać przypięte etykiety. Wyróżnienie jest zielone na warstwie w trybie edycji, a niebieskie w pozostałych przypadkach.
- przypinać lub odpinać etykiety
- przesuwać, pokazywać i ukrywać etykiety

Dzięki tej nowej funkcji na pasku narzędzi etykiet dostępne jest nowe narzędzie pozwalające ustawiać właściwości diagramów bieżącej warstwy. Ponadto każde z wymienionych powyżej narzędzi można teraz w pełni wykorzystywać także do pracy z diagramami.

![obraz65](images/entries/eb337b7d02cd7ecb923134de80a63aa62c3e8bb8.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Renderowanie
### Nowość: Nowe ustawienia upraszczania w locie
Użytkownik może wybrać algorytm używany podczas lokalnego upraszczania w celu szybszego rysowania geometrii. QGIS udostępnia teraz trzy algorytmy:
- Odległość (algorytm domyślny i jedyna opcja dostępna w poprzednich wydaniach QGIS)
- DociągajDoSiatki
- Visvalingam

Ta zmiana przenosi również lokalne upraszczanie \"w locie\" z klas dostawcy i iteratora do kodu renderowania. Pozwala to uniknąć sytuacji, w których upraszczanie zmienia geometrię pobraną od dostawców danych wektorowych, co może wpływać na symbolizację opartą na regułach i inne rodzaje symbolizacji opartej na wyrażeniach. Jest to ważne, gdy używane są wyrażenia korzystające z geometrii obiektu (np. obliczające powierzchnię) — chcemy mieć pewność, że te obliczenia są wykonywane na oryginalnej geometrii, a nie na geometriach uproszczonych.

![obraz66](images/entries/9460e7d5f10a8c89697cef1f80674ca30d1c3aef.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Alvaro Huarte](https://es.linkedin.com/in/alvarohuarte)
### Funkcja: Klasyfikacja kwantylowa warstw rastrowych
Opcja ta jest dostępna dla jednokanałowych rastrów w pseudokolorze w oknie dialogowym trybu (`mode`) klasyfikacji.

![obraz67](images/entries/844d12273c1d3d42e5f1b20367e92bc1144b77fe.png.400x300_q85_crop.webp)

Tę funkcję opracował Piers Titus van der Torren
### Funkcja: Moduł renderujący cieniowanie w czasie rzeczywistym
QGIS 2.16 ma nowy moduł renderujący rastry, który dynamicznie tworzy model cieniowania na podstawie numerycznego modelu terenu.

![obraz68](images/entries/62f9492d1949677e316625b415ec732e63fcd3ec.gif)

Tę funkcję opracowali Asger Skovbo Petersen i Nathan Woodrow
## Digitalizacja
### Funkcja: \"Powtarzalny\" tryb blokowania ograniczeń
Po włączeniu blokady powtarzalne nie są automatycznie usuwane po dodaniu nowego punktu. Przydają się, gdy to samo ograniczenie musi być powtarzane dla wielu punktów (np. przy dodawaniu wierzchołków oddalonych od siebie zawsze o 50 metrów). Ta funkcja jest dostępna w `Advanced Digitizing Panel`.

![obraz69](images/entries/f7dced55540bf500c4d9ca5a0efa9bef617c86e5.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Wydłużanie geometrii liniowych narzędziem zmiany kształtu
Narzędzie zmiany kształtu pozwala teraz wydłużać linie przez rozpoczęcie zmiany kształtu w punkcie początkowym lub końcowym linii.

![obraz70](images/entries/52726f3b8cd8b62d63a32b9628dd8d3cef53172c.gif)

Autorem tej funkcji jest Martin Dobias
### Funkcja: Tolerancja segmentacji
Dodano możliwość ustawienia tolerancji segmentacji (maksymalnego kąta lub maksymalnej różnicy). To ustawienie określa sposób renderowania łuków kołowych. Im mniejszy maksymalny kąt (w stopniach) lub maksymalna różnica (w jednostkach mapy), tym więcej prostych odcinków zostanie użytych podczas renderowania. Opcję tę znajdziesz w `Settings -> Options -> Rendering -> Curve Segmentation`.

![obraz71](images/entries/c86e3cd9ebab19e1581568eb5804c69ba279787d.png.400x300_q85_crop.webp)

Tę funkcję opracował Marco Hugentobler
## Zarządzanie danymi
### Funkcja: Nowe ustawienia tabeli atrybutów
- Możliwość zmiany kolejności kolumn tabeli atrybutów (kliknij prawym przyciskiem myszy nagłówek z nazwą pola \--\> okno dialogowe \"Organizuj kolumny\"; przeciągnij i upuść, aby zmienić kolejność)
- Możliwość dodania do tabeli atrybutów nowej kolumny z przyciskami uruchamiającymi akcję dla wybranego obiektu
- Kolumny można ukrywać w tabeli atrybutów (klikając prawym przyciskiem myszy nagłówek z nazwą pola)
- QGIS zapamiętuje teraz szerokość wszystkich kolumn, których rozmiar zmieniono

![obraz72](images/entries/4ac86473163c0b1e322343de1e4013262c2492ce.gif)

Tę funkcję sfinansowali [kanton Zug w Szwajcarii](http://geo.zg.ch/) oraz [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracowali [Stéphane Brunner (Camptocamp)](http://www.camptocamp.com/) i [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funkcja: Wiele kolumn w formularzach atrybutów
Korzystając z projektanta formularzy „przeciągnij i upuść”, użytkownik może określić, w ilu kolumnach mają być rozmieszczone pola.

Aby włączyć wiele kolumn w zakładce \"Pola\" we właściwościach warstwy:
- Upewnij się, że korzystasz z trybu projektanta formularzy „przeciągnij i upuść”
- Kliknij dwukrotnie kontenery grupujące, takie jak zakładki lub grupy
- pojawi się małe okno dialogowe, w którym możesz wybrać liczbę kolumn

Kolejność będzie następująca: pierwsza kolumna, druga kolumna, n-ta kolumna, następny wiersz itd.

![obraz73](images/entries/f8297ba9ee600c3d41114db96f56b00bb278ba4e.gif)

Tę funkcję sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch/)
### Funkcja: Wybór atrybutów do eksportu podczas zapisywania warstwy wektorowej
Dodano pola wyboru, dzięki którym można wybrać atrybuty do uwzględnienia w eksporcie, a także opcję zapisywania wartości \"wyświetlanych\" zamiast wartości surowych. Ta opcja jest przydatna w przypadku warstw z relacjami, gdy zamiast identyfikatora liczbowego chcemy uwzględnić wartość tekstową.

Zależnie od formatu danych opcja \"wartość wyświetlana\" jest domyślnie włączona, np. przy eksporcie do formatów arkuszy kalkulacyjnych (ODF, XLSX, CSV/Text).

![obraz74](images/entries/1c9b2b234c1ccb7a1b92af1f5856817f65dc70f1.png.400x300_q85_crop.webp)

Tę funkcję częściowo sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracowali Jürgen Fischer, Even Rouault
### Funkcja: Widok formularza: możliwość sortowania kolumny bocznej
W trybie formularza tabeli atrybutów QGIS znajduje się kolumna boczna, która pozwala przejść bezpośrednio do konkretnego obiektu. Do tego wydania nie można było sortować tego widoku bocznego. Aby posortować obiekty, trzeba było przełączyć się do trybu tabeli, a następnie wrócić do trybu formularza. Teraz można sortować obiekty bezpośrednio według podglądu ich atrybutów w panelu bocznym, wybierając funkcję sortowania z menu rozwijanego przycisku wyrażeń nad kolumną boczną.

![obraz75](images/entries/3d6b97523db9d4389e5dbac8f0befb10d9d8f020.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracował [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)
### Funkcja: Widżet odwołania do relacji: szybsze dodawanie nowych wartości
Usprawniono widżet odwołania do relacji, aby umożliwić szybsze rozszerzanie list powiązanych wartości. Jeśli we właściwościach widżetu (dostępnych na zakładce \"Pola\" we właściwościach warstwy) zaznaczono pole wyboru \"Zezwalaj na dodawanie nowych obiektów\", po prawej stronie widżetu pojawi się zielony przycisk z plusem. Po naciśnięciu przycisku \"Plus\" otworzy się okno dialogowe powiązanej tabeli w trybie \"nowy rekord\", w którym można dodać kolejny wpis.

![obraz76](images/entries/5788b370bc8535629699d8b69656335974ca6feb.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracował [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)
### Funkcja: Usprawnienia eksportu do DXF
Dodano obsługę etykietowania opartego na regułach, obróconych symboli oraz zapisu geometrii 3D.

![obraz77](images/entries/8a21b400f4e417df6e25f32c8b23191f1ff83628.png.400x300_q85_crop.webp)

Tę funkcję opracował Jürgen Fischer
### Funkcja: Widżety najwyższego poziomu w projektancie „przeciągnij i upuść”
W projektancie „przeciągnij i upuść” można teraz umieszczać widżety bezpośrednio na formularzu. Formularz utworzony w tym projektancie może zatem nie mieć żadnych zakładek.

![obraz78](images/entries/720df275d40a2d527f2492bde7db4dcdc94fc3da.png.400x300_q85_crop.webp)

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch)
### Funkcja: Zaznaczanie i filtrowanie za pomocą formularza
W QGIS 2.16 dodano do okna dialogowego tabeli atrybutów nowy tryb wyszukiwania i filtrowania obiektów. Po jego włączeniu (przyciskiem na pasku narzędzi lub skrótem `CTRL+F`) okno dialogowe przełączy się na widok formularza, a wszystkie widżety zostaną zastąpione ich wariantami z nakładką wyszukiwania.

Obok każdego widżetu znajduje się przycisk narzędzia z ustawieniami wyszukiwania/filtrowania dla danego pola, np. \"równe\", \"różne od\", \"jest NULL\", \"większe niż\" itd., przy czym dostępne ustawienia są dopasowane do typu pola i widżetu.

U dołu formularza pojawiają się nowe przyciski do zaznaczania pasujących obiektów (z możliwością dodania do zaznaczenia/usunięcia z zaznaczenia/zaznaczenia w obrębie bieżącego zaznaczenia) lub filtrowania obiektów w tabeli (z możliwością dodawania obiektów do bieżącego filtra lub dalszego zawężania bieżącego filtra).

Ten tryb można też włączyć za pomocą nowej opcji \"Zaznacz według wartości\" lub naciskając F3 przy zaznaczonej warstwie.

![obraz79](images/entries/481596921dd3e432cb4414b42e17fce6e7d9e84c.gif)

Tę funkcję sfinansowano ze środków SIGE, miasta Uster i Morges

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Tworzenie warstw GeoPackage
Format [GeoPackage](http://www.geopackage.org) to otwarty standard danych geoprzestrzennych, na który warto zwrócić uwagę jako zamiennik formatu ESRI Shapefile. Eliminuje on wiele niedostatków formatu Shapefile, w tym ograniczenia liczby i szerokości pól. W QGIS 2.16 tworzenie nowego GeoPackage jest teraz łatwe dzięki integracji z paskiem narzędzi `Layer` i menu `Layer -> Create Layer`.

![obraz80](images/entries/34cfb4a4532464ab1983e561228a9a16d16dfd54.png.400x300_q85_crop.webp)

Tę funkcję opracował Even Rouault
### Funkcja: Ograniczenia w widżetach
W poprzednich wersjach QGIS nie było możliwości sprawdzania poprawności wartości wprowadzanych przez użytkownika dla atrybutów obiektu. Teraz użytkownik może określić ograniczenie dla każdego widżetu w formularzu atrybutów warstwy. Ograniczenia tworzy się za pomocą wyrażeń QGIS, np. `"min_population" > 50000`. Dostępne jest też pole wyboru \"Nie NULL\", które wskazuje, że w danym polu trzeba wprowadzić wartość. Dodatkowo można dodać tekst opisowy, aby przekazać użytkownikowi pomocne informacje, gdy ograniczenie nie jest spełnione.

Ograniczenia są sprawdzane w locie podczas modyfikowania obiektu przez użytkownika. Dla każdego pola z ograniczeniem dostępna jest podpowiedź pokazująca wyrażenie ograniczenia, wynik jego obliczenia i opis ograniczenia. U góry formularza wyświetlany jest również pasek komunikatów z zestawieniem pól, które nie spełniają kryteriów ograniczeń.

![obraz81](images/entries/ab562b71015b29b17a6b86e8e3c5f71838e25d50.png.400x300_q85_crop.webp)

Funkcja została sfinansowana przez [projekt QWAT](https://github.com/qwat) i [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracowali [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch) i [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funkcja: Jednoczesna edycja atrybutów wielu obiektów
Ta zmiana umożliwia jednoczesną edycję atrybutów wielu obiektów. Włącza się ją nowym przyciskiem \"edycji zbiorczej\" na pasku narzędzi, gdy okno dialogowe tabeli atrybutów jest w \"trybie formularza\". Dostępny jest również skrót do edycji wielu zaznaczonych obiektów: `Edit -> Modify Attributes of Selected Features`.

W tym trybie zmiany wartości atrybutów zostaną zastosowane do wszystkich zaznaczonych obiektów. Obok każdego widżetu edycyjnego pojawiają się nowe widżety, które pokazują bieżący stan edycji zbiorczej i pozwalają wycofywać zmiany w poszczególnych polach.

Zmiany są wprowadzane jako jedno polecenie edycji, więc naciśnięcie przycisku Cofnij wycofa zmiany atrybutów wszystkich zaznaczonych obiektów jednocześnie.

Tryb edycji zbiorczej jest dostępny tylko dla formularzy generowanych automatycznie i tworzonych metodą przeciągnij i upuść — nie jest obsługiwany w niestandardowych formularzach UI.

![obraz82](images/entries/d0d864bec8d2ec5bd1fa12e48ad7268a30455c82.gif)

Funkcja została sfinansowana przez [kanton Bazylea-Miasto](http://www.geo.bs.ch/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Legenda warstwy
### Funkcja: Nowa opcja dopasowania skali do zakresu widoczności warstwy
W przypadku warstw z ustawionym zakresem skal widoczności wybranie tej opcji automatycznie ustawi najbliższą skalę, w której warstwa jest widoczna. Dodatkowo zmodyfikowano interfejs tak, aby warstwy znajdujące się poza swoim zakresem skal i przez to ukryte były wyszarzone w drzewie warstw.

![obraz83](images/entries/e15880a6d0d095c8be69eec510f8563b569e5342.gif)

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
## Wydruki map
### Nowość: Nowe narzędzia do rysowania poligonów i polilinii
W kompozytorze wydruków są teraz dostępne dwa nowe typy elementów kształtu opartych na węzłach. Dzięki nim możesz rysować poligony lub polilinie w kompozycji za pomocą zaledwie kilku kliknięć.

Dodano też nowe narzędzia umożliwiające edycję węzłów (tj. ich przesuwanie lub usuwanie), a także dodawanie nowych węzłów do istniejącego kształtu. Elementom poligonowym i poliliniowym w kompozytorze można również nadawać styl, korzystając ze wszystkich stylów symboli dostępnych dla warstw liniowych i poligonowych!

![obraz84](images/entries/52e5ebd093c119ee882b1c354fefc97f5e823ffc.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Nowość: Linki względne w etykietach kompozytora wydruków
Etykiety i ramki HTML mogą teraz zawierać względne adresy URL. Jeśli nie mamy bazowego adresu URL, jako baza zostanie użyty plik projektu.

![obraz85](images/entries/5efabc11a312d90df04591a62cbafbb85b0ffc4d.png.400x300_q85_crop.webp)

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
### Nowość: Osadzanie obiektów atlasu w źródle HTML kompozytora wydruków jako GeoJSON
Ta zmiana udostępnia bieżący obiekt atlasu (a dodatkowo wszystkie atrybuty powiązanych obiektów potomnych) w źródle elementu HTML kompozytora wydruków, umożliwiając temu elementowi dynamiczne dostosowywanie renderowanego kodu HTML do właściwości obiektu. Przykładowym zastosowaniem jest dynamiczne wypełnianie tabeli HTML wszystkimi atrybutami obiektów potomnych powiązanych z obiektem atlasu.

Aby z tego skorzystać, w źródle HTML należy zaimplementować funkcję JavaScript \"setFeature(feature)\". Funkcja ta jest wywoływana przy każdej zmianie obiektu atlasu i otrzymuje obiekt atlasu (wraz ze wszystkimi powiązanymi atrybutami) jako obiekt GeoJSON Feature.

![obraz86](images/entries/15b7c338bb2fa76444929f3c7ae6fd6614018032.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com/)
### Funkcja: Obsługa parametryzowanych plików SVG w obrazach SVG kompozytora wydruków
Ta zmiana umożliwia zmianę kolorów wypełnienia i obrysu oraz szerokości obrysu w parametryzowanych plikach SVG, takich jak te dołączone do QGIS. Więcej szczegółów na temat parametryzowanych plików SVG znajdziesz w [tym artykule](http://blog.sourcepole.ch/2011/06/30/svg-symbols-in-qgis-with-modifiable-colors/).

![obraz87](images/entries/f9766e2ad952c9a3d4a7fe2ddbdfa20d63b2aff4.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Łatwiejsze korzystanie z HTML w etykietach
W QGIS 2.16 podstawowy arkusz styli etykiet kompozytora wydruków będzie automatycznie ustawiał czcionkę i marginesy etykiety zgodnie z jej ustawieniami. Umożliwia to interaktywny wybór czcionki, marginesów i kolorów oraz eliminuje konieczność ich ręcznego ustawiania za pomocą CSS w kodzie HTML etykiety.

![obraz88](images/entries/d078efbe63f71e8bdf28d476f9da0396f4b7dc0a.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nadawanie georeferencji plikom wynikowym (np. PDF) z kompozytora wydruków
W QGIS 2.16 kompozytor wydruków automatycznie nadaje georeferencję plikom wynikowym (gdy pozwala na to format wyjściowy, np. TIF i PDF).

Dotychczasowa opcja tworzenia pliku georeferencji została oddzielona od wyboru mapy do georeferencji. Teraz georeferencja jest zawsze nadawana plikom wynikowym, a osobny plik georeferencji jest tworzony tylko wtedy, gdy ta opcja jest zaznaczona.

![obraz89](images/entries/e05ee773025d69f028f01ffa15521578be7d3dc3.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Mapy w kompozytorze wydruku aktualizują się teraz automatycznie zgodnie z zestawami ustawień
Gdy mapa w kompozytorze wydruku jest powiązana z zestawem ustawień stylu, będzie automatycznie aktualizowana przy każdej zmianie stylu.

We właściwościach mapy w kompozytorze wydruku dodano nową opcję: \"Podążaj za zestawem ustawień widoczności\" z polem kombi do wyboru aktywnego zestawu ustawień. Jest to alternatywa dla funkcji \"zablokuj warstwy\" (i \"zablokuj style warstw\"), które jedynie kopiują konfigurację zestawu ustawień, podczas gdy nowa opcja tworzy powiązanie z tym zestawem.

Różnica polega na tym, że po aktualizacji zestawu ustawień powiązana z nim mapa w kompozytorze wydruku automatycznie przyjmie nową konfigurację, natomiast przy użyciu opcji \"zablokuj warstwy\" (i \"zablokuj style warstw\") aktualizacja nie nastąpi.

![obraz90](images/entries/6ef5520185d80b38adcbba6c54e4fbdb6c2584fc.gif)

Autorem tej funkcji jest Martin Dobias
## Narzędzia analizy
### Funkcja: Nazwane parametry w wyrażeniach
W QGIS 2.16 silnik wyrażeń obsługuje teraz nazwane parametry. Oznacza to, że zamiast pisać nieczytelne wyrażenie: `clamp(1,2,3)` możesz użyć: `clamp( min:=1, value:=2, max:=3)`. Ta zmiana pozwala również zmieniać kolejność argumentów, np.: `clamp( value:=2, max:=3, min:=1)`.

Używanie nazwanych parametrów pomaga wyjaśnić, do czego odnoszą się argumenty funkcji w wyrażeniu, co przydaje się, gdy próbujesz zinterpretować wyrażenie po pewnym czasie!

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Więcej jednostek odległości
Rozszerzono wybór jednostek odległości o nowe możliwości, w tym kilometry, jardy i mile. Korzystanie z tych jednostek eliminuje potrzebę ręcznego przeliczania odległości (np. ze stóp na mile).

![obraz91](images/entries/a550363f123d3bf08bd53fef79dc92559ae8965d.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zmiany w wyrażeniach
- Obsługa obliczeń `date + time` = datetime
- Obsługa obliczeń typu `date - date`, `time - time` i `datetime - datetime`, które zwracają interwał.
- Nowa funkcja `char()` zwracająca znak odpowiadający podanej wartości Unicode

### Funkcja: Statystyki dla pól tekstowych i pól daty
Panel podsumowania statystycznego może teraz obliczać statystyki zbiorcze dla pól tekstowych i pól daty.

![obraz92](images/entries/819559c98282bcf044fae47ddcc00908be3adf69.png.400x300_q85_crop.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Wyświetlanie promienia krzywizny w punkcie w narzędziu identyfikacji
Po kliknięciu krzywej linii narzędziem identyfikacji QGIS wyświetli teraz promień w tym narzędziu.

![obraz93](images/entries/70f085e8494b3f65fd801b79fe6e15fe4ec7f012.png.400x300_q85_crop.webp)

Tę funkcję opracował Marco Hugentobler
### Funkcja: Obsługa agregacji w wyrażeniach
QGIS 2.16 dodaje do silnika wyrażeń obsługę kilku rodzajów agregacji. Obejmują one:
1. Agregacje w obrębie bieżącej warstwy, np. `sum("passengers")`. Obsługiwane są podwyrażenia (tj. `sum("passengers"/2)` ), grupowanie ( `sum("passengers", group_by:="line_segment")` ) i opcjonalne filtry ( `sum("passengers", filter:= "station_class" > 3 )` )
2. Agregacje relacyjne, które obliczają wartość zagregowaną dla wszystkich pasujących obiektów potomnych z relacji, np. `relation_aggregate( 'my_relation', 'mean', "some_child_field" )`
3. Podsumowująca funkcja agregująca do obliczania agregacji w innych warstwach. Np. `aggregate('rail_station_layer','sum',"passengers")`. Podsumowująca funkcja agregująca obsługuje opcjonalny filtr, co pozwala wykonywać obliczenia takie jak: `aggregate('rail_stations','sum',"passengers", intersects(@atlas_geometry, $geometry ) )` w celu obliczenia łącznej liczby pasażerów dla stacji wewnątrz bieżącego obiektu atlasu

We wszystkich przypadkach wyniki obliczeń są przechowywane w pamięci podręcznej w kontekście wyrażenia, więc obliczenia wystarczy wykonać tylko raz dla każdego zestawu obliczeń wartości wyrażeń.

Tę funkcję sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: wtyczka fTools została zastąpiona algorytmami przetwarzania
fTools to wtyczka podstawowa, która przez wiele lat udostępniała narzędzia znajdujące się w menu `Vector` w QGIS. Wraz z pojawieniem się środowiska przetwarzania QGIS rozwijanie fTools zaczęło oznaczać powielanie pracy, a odpowiedniki wielu narzędzi w środowisku przetwarzania zostały ulepszone. Aby temu zaradzić, usunięto wtyczkę fTools z QGIS, a do menu wektorowego dodano równoważne pozycje, które uruchamiają narzędzia środowiska przetwarzania wykonujące te same zadania.

![obraz94](images/entries/99f9e994013dd63cdbba44a765ae5b5a0595d533.png.400x300_q85_crop.webp)

Tę funkcję opracował Alex Bruy
## Processing
### Funkcja: Ustawianie położenia punktów przez klikanie w obszarze mapy
Parametry przetwarzania wymagające podania położenia punktu można teraz ustawiać przez kliknięcie miejsca w obszarze mapy. Wcześniej współrzędne trzeba było wprowadzać ręcznie.

Tę funkcję opracował Alex Bruy
### Funkcja: Obsługa wyrażeń i zmiennych
Wejścia i wyjścia w oknach dialogowych algorytmów obsługują teraz wyrażenia QGIS i zmienne.

Tę funkcję opracował Victor Olaya
### Funkcja: Wstępnie skonfigurowane algorytmy
Algorytmy ze wstępnie skonfigurowanymi parametrami można teraz dodawać do panelu narzędzi przetwarzania jako skróty do danego procesu.

Tę funkcję opracował Victor Olaya
### Funkcja: Tworzenie wtyczki z algorytmami opartymi na skryptach z poziomu panelu narzędzi
Wcześniej jedynym sposobem utworzenia wtyczki QGIS dodającej nowe algorytmy do modułu Przetwarzanie było ręczne opracowanie tych algorytmów i utworzenie nowego dostawcy algorytmów. Teraz algorytmy można pisać jako proste skrypty przetwarzania, a zawierającą je wtyczkę można utworzyć bezpośrednio z panelu narzędzi przetwarzania. Taką wtyczkę można następnie rozpowszechniać jak zwykłą wtyczkę, a po włączeniu będzie ona rozszerzać możliwości modułu Przetwarzanie.

Tę funkcję opracował Victor Olaya
### Funkcja: Wykorzystanie menedżera uwierzytelniania w algorytmach związanych z PostGIS
Algorytmy związane z PostGIS korzystają teraz z menedżera uwierzytelniania QGIS do pobierania danych uwierzytelniających do bazy danych PostGIS.
- Jeśli dla połączenia PostGIS ustawiono metodę uwierzytelniania, użytkownik zostanie poproszony o podanie hasła głównego.
- Jeśli dla połączenia nie ustawiono metody uwierzytelniania, dane uwierzytelniające zostaną pobrane z pamięci podręcznej, a jeśli ich tam nie ma, użytkownik zostanie poproszony o ich podanie. Zostaną one następnie zapisane w pamięci podręcznej do dalszego wykorzystania.

Dzięki temu korzystanie z algorytmów związanych z PostGIS nie wymaga już przechowywania haseł jawnym tekstem w ustawieniach połączenia.

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Funkcja: Obsługa zapisu tabel bez geometrii
Algorytm OutputVector obsługuje teraz zapis tabel bez geometrii.

Na razie zastosowano to tylko w algorytmie Refactor Fields, ale można łatwo rozszerzyć tę obsługę na inne algorytmy związane z atrybutami.

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Funkcja: Dodatkowe algorytmy GRASS w narzędziach przetwarzania
W tym wydaniu narzędzia przetwarzania QGIS obejmują już wszystkie algorytmy GRASS7 do pracy z [danymi wektorowymi](https://grass.osgeo.org/grass70/manuals/vector.html), [rastrami](https://grass.osgeo.org/grass70/manuals/raster.html) i [zobrazowaniami](https://grass.osgeo.org/grass70/manuals/imagery.html). Teraz możesz korzystać z ponad 300 algorytmów bezpośrednio w interfejsie QGIS. Masz do dyspozycji wszystkie możliwości GRASS7 wbudowane bezpośrednio w QGIS i możesz łączyć algorytmy GRASS7 ze wszystkimi innymi algorytmami przetwarzania bez konieczności korzystania z bazy danych GRASS7.

Dodano również testy jednostkowe dla niektórych algorytmów (głównie do pracy z rastrami i zobrazowaniami), co ułatwia wykrywanie i analizowanie błędów.

Pamiętaj, że obecnie algorytmy przetwarzania GRASS7 mogą odczytywać i tworzyć tylko warstwy wektorowe Shapefile i rastry GeoTiff. Istnieje też ograniczenie dotyczące niektórych algorytmów rastrowych GRASS7 (wszystkich algorytmów operujących na tabelach kolorów), które kopiują warstwy rastrowe do katalogów tymczasowych. W zależności od rozmiaru rastrów źródłowych prawdopodobnie będziesz potrzebować pewnej ilości miejsca na dysku, aby je obsłużyć.

Tę funkcję opracował [Médéric Ribreux](https://medspx.fr)
## Źródła danych
### Funkcja: Zestawy danych OGR są domyślnie otwierane w trybie tylko do odczytu
Umożliwia jednoczesną edycję plików Shapefile i Tabfile w QGIS i MapInfo.

Tę funkcję sfinansowało [MEEM (francuskie Ministerstwo Zrównoważonego Rozwoju)](http://www.developpement-durable.gouv.fr/)

Tę funkcję opracował Even Rouault
### Funkcja: Ulepszona obsługa pól typu DOMAIN w Postgres
QGIS wyświetla teraz prawidłowy typ domenowy jako nazwę typu pola i potrafi poprawnie określić długość oraz dokładność typów domenowych. Więcej informacji o typach DOMAIN znajdziesz w [dokumentacji](https://www.postgresql.org/docs/9.1/static/sql-createdomain.html) PostgreSQL.

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Możliwość konfigurowania trybu tylko do odczytu dla warstw wektorowych w projekcie
Ta opcja pozwala zapobiec przypadkowej edycji warstw przez użytkowników. Przejdź do `Project properties -> Identify layers`, aby określić, które warstwy mają być dostępne tylko do odczytu.

![obraz101](images/entries/9fce381bdf92bd039a26282a93579d5d5ef22e92.png.400x300_q85_crop.webp)

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch/)
### Funkcja: Obsługa baz danych DB2
Tę funkcję opracował David Adler
### Funkcja: Odświeżanie widoków zmaterializowanych Postgres w DB Manager
### Funkcja: Wyświetlanie atrybutu FID z OGR
QGIS udostępnia teraz FID z OGR jako pierwszy atrybut, gdy ma to sens, np. w przypadku GPKG i innych sterowników opartych na bazach danych.

Tę funkcję opracował Even Rouault
### Funkcja: Usługi REST ArcGIS Map i ArcGIS Feature
QGIS może teraz łączyć się z usługami REST ArcGIS.

Możesz łączyć się z usługami ArcGIS Feature (odpowiednikiem WFS w świecie ESRI) i ArcGIS Map (odpowiednikiem WMS). Dostawca danych umożliwia odczyt map i warstw wektorowych z tych usług.

Ta funkcja jest sporym udogodnieniem dla użytkowników, którzy chcieliby odejść od zestawu narzędzi GIS firmy ESRI bez utraty czegokolwiek, co już stworzyli w oparciu o prywatne lub publiczne usługi mapowe. Możesz również łączyć się z publicznymi usługami udostępnianymi przez ESRI.

Tę funkcję sfinansował [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Tę funkcję opracował [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Funkcja: Zapisywanie stylów w bazach danych MS SQL i Oracle
Tę funkcję opracowali Jürgen Fischer i Christian Frugard
### Funkcja: Zmiana nazw pól w warstwach
W QGIS 2.16 możesz teraz zmieniać nazwy pól w warstwach Postgres, Oracle, OGR i warstwach tymczasowych, klikając dwukrotnie nazwę pola w oknie właściwości warstwy.

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Podstawowa obsługa Oracle Workspace Manager
Dodano obsługę Oracle Workspace Manager przy korzystaniu z dostawcy danych Oracle.

Zobacz <https://github.com/qgis/QGIS/commit/d161612bd216d36dc23ab2307636cf1bc0a36192>

Tę funkcję sfinansowała firma [ENEL](https://www.enel.com)

Tę funkcję opracował [Jürgen Fischer dla Faunalia](http://faunalia.it)
### Funkcja: Znaczące ulepszenia dostawcy danych WFS
QGIS 2.16 przynosi gruntowną przebudowę dostawcy danych WFS, w tym
- Automatyczne wykrywanie wersji
- Buforowanie pobranych obiektów na dysku
- Pobieranie w tle i stopniowe renderowanie
- Obsługa WFS 1.1 i 2.0
- Stronicowanie GetFeature w WFS 2.0
- Dodanie testów dostawcy danych
- Obsługa złączeń WFS 2.0
- Parametr URI z zapytaniem SQL zawierającym klauzule SELECT / FROM / JOIN / WHERE / ORDER BY
- Obsługa pól DateTime
- Domyślne włączenie opcji \"Żądaj tylko obiektów pokrywających się z zasięgiem widoku\" (i zapamiętywanie ustawień)
- Obsługa dodatkowych/mieszanych typów geometrii (CurvePolygon, CompoundCurve)
- Większa tolerancja wobec serwerów WFS niezgodnych ze standardem

![obraz102](images/entries/d69f2cc2fcc59b26d830bb84c82d5e6c9d89beae.png.400x300_q85_crop.webp)

Tę funkcję sfinansowały [Land Information New Zealand i kanton Zug w Szwajcarii](http://www.linz.govt.nz/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Funkcja: Generowanie wartości domyślnych w warstwach Postgres \"we właściwym momencie\"
Wyrażenie używane do generowania wartości domyślnych dla pola w bazie danych Postgres jest obecnie wyświetlane w formularzu obiektu.

    nextval('serial')
    
Nowa opcja we \"właściwościach projektu\" (zakładka \"Źródła danych\") pozwala obliczyć wartość wyrażenia przed otwarciem formularza i wyświetli nową wartość bezpośrednio w formularzu obiektu.

    23
    
Główną zaletą tego ulepszenia jest możliwość bezpośredniego tworzenia i łączenia rekordów powiązanych tabel bez konieczności wcześniejszego zapisywania danych, ponieważ klucz główny jest już dostępny przed zapisaniem obiektu.

![obraz103](images/entries/6d4b378f46ee1338b7aa80f15adf2ea8e510909e.png.400x300_q85_crop.webp)

Tę funkcję sfinansował [kanton Zug w Szwajcarii](http://geo.zg.ch/)

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch/)
## QGIS Server
### Funkcja: Obsługa nanoszenia adnotacji w GetMap i GetPrint
Tę funkcję sfinansował kanton Solothurn

Tę funkcję opracował [Marco Hugentobler z firmy Sourcepole](https://www.sourcepole.com/)
### Funkcja: Domyślna transformacja układu odniesienia dla serwera
Trzeba będzie przejrzeć <https://github.com/qgis/QGIS/commit/70863ecaf0ccfcb538e3892af4b528304b21a0a2>, aby poznać szczegóły

Tę funkcję opracował [Marco Hugentobler (Sourcepole)](https://www.sourcepole.com/)
## Wtyczki
### Funkcja: Odświeżona wtyczka Globe
- Aktualizacja do OsgEarth 2.8
- Napisanie od nowa sterownika kafelków wtyczki Globe w QGIS
- Napisanie od nowa logiki synchronizacji między 2D a 3D
- Migracja do nowego jądra geometrii
- Obsługa wielu warstw tła
- Menu osadzone w oknie wtyczki Globe
- Niezależny wybór warstw dla wtyczki Globe
- Przeniesienie rozwiązań z pracy magisterskiej Mathiasa Kuhna z QGIS 2.1/OsgEarth 2.4

![obraz104](images/entries/f709cc02852b833f459f30431f38f868d69ebfad.jpg.400x300_q85_crop.webp)

Tę funkcję sfinansował [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Tę funkcję opracował [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Funkcja: Globe: Wyciąganie obiektów
Możliwość wyciągania obiektów w trzecim wymiarze.

Na podstawie stałej wartości, atrybutu lub wyrażenia.

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch)
### Funkcja: API: Dodawanie stron do właściwości warstwy wektorowej
Możliwość dodawania kolejnych stron do okna dialogowego właściwości warstwy wektorowej.

Pozwala to umieścić konfigurację ustawień warstwy udostępnianych przez wtyczkę dokładnie tam, gdzie powinna się znajdować, aby ułatwić użytkownikom pracę.

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch)
### Funkcja: Globe: Obsługa danych wektorowych
Podczas wyświetlania warstw w Globe dane wektorowe są zachowywane.

Finansowanie tej funkcji: Master Thesis UZH

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch)
### Funkcja: Globe: Przewyższenie pionowe NMT
Bo czasem po prostu miło jest przesadzić z wielkością.

Tę funkcję opracował [Matthias Kuhn](http://www.opengis.ch)
## Programowalność
### Funkcja: Widżety osadzone w drzewie warstw
Pozwala to definiować widżety osadzone w drzewie warstw dla poszczególnych warstw w oknie dialogowym właściwości warstwy (na nowej zakładce Legenda). Chodzi o zapewnienie szybkiego dostępu do niektórych działań często wykonywanych na warstwie.

Implementacja zawiera widżet przezroczystości, a w przyszłości mogą pojawić się kolejne standardowe widżety, np. do ustawiania filtrowania, zaznaczenia, stylu lub innych rzeczy. API pozwala wtyczkom rejestrować własne widżety, co przyda się różnym wtyczkom dziedzinowym do przypisywania niestandardowych widżetów do warstw, którymi zarządzają.

![obraz105](images/entries/f6cd05f9d927a47543b0c3b1fba740d86a226076.png.400x300_q85_crop.webp)

Tę funkcję opracował Martian Dobias
### Funkcja: Wtyczki mogą dodawać strony do właściwości warstwy wektorowej
Tę funkcję opracował [Sandro Mani (Sourcepole)](https://www.sourcepole.com/)
### Funkcja: Nowe klasy PyQGIS w wersji 2.16
### Nowe klasy rdzenia
- [QgsComposerNodesItem](https://qgis.org/api/classQgsComposerNodesItem.html) -abstrakcyjna klasa bazowa elementów kompozytora wydruków, która udostępnia ogólne metody dla kształtów opartych na węzłach, takich jak poligony lub polilinie
- [QgsComposerPolygon](https://qgis.org/api/classQgsComposerPolygon.html) - element kompozytora wydruków dla kształtów poligonowych
- [QgsComposerPolyline](https://qgis.org/api/classQgsComposerPolyline.html) -element kompozytora wydruków dla kształtów poliliniowych
- [QgsGroupUngroupItemsCommand](https://qgis.org/api/classQgsGroupUngroupItemsCommand.htmll) -klasa polecenia cofania operacji grupowania / rozgrupowywania elementów kompozytora wydruków
- [QgsConstWkbSimplifierPtr](https://qgis.org/api/classQgsConstWkbSimplifierPtr.html) -czytnik WKB, który upraszcza geometrie w locie
- [QgsAction](https://qgis.org/api/classQgsAction.html) - klasa pomocnicza hermetyzująca akcję opartą na atrybutach obiektów wektorowych
- [QgsActionManager](https://qgis.org/api/classQgsActionManager.html) - przechowuje akcje powiązane z warstwą i zarządza nimi
- [QgsAggregateCalculator](https://qgis.org/api/classQgsAggregateCalculator.html) -klasa pomocnicza do obliczania agregatów dla pola (lub wyrażenia) na podstawie obiektów z warstwy wektorowej
- [QgsAttributeTableConfig](https://qgis.org/api/classQgsAttributeTableConfig.html) -kontener konfiguracji tabeli atrybutów warstwy wektorowej
- [QgsDateTimeStatisticalSummary](https://qgis.org/api/classQgsDateTimeStatisticalSummary.html) -kalkulator statystyk podsumowujących i agregatów dla listy wartości daty i czasu
- [QgsInterval](https://qgis.org/api/classQgsInterval.html) - reprezentacja odstępu między dwiema wartościami daty i czasu
- [QgsJSONExporter](https://qgis.org/api/classQgsJSONExporter.html) - obsługuje eksport obiektów QgsFeature do obiektów GeoJSON
- [QgsJSONUtils](https://qgis.org/api/classQgsJSONUtils.html) - narzędzia pomocnicze do konwersji JSON i GeoJSON
- [QgsRuntimeProfiler](https://qgis.org/api/classQgsRuntimeProfiler.html) -prosty profiler do pomiaru czasu wykonywania ścieżek kodu
- [QgsSQLStatement](https://qgis.org/api/classQgsSQLStatement.html) - klasa pomocnicza do analizy składniowej instrukcji SQL
- [QgsStringStatisticalSummary](https://qgis.org/api/classQgsStringStatisticalSummary.html) -kalkulator statystyk opisowych i agregatów dla listy ciągów znaków
- [QgsHillshadeRenderer](https://qgis.org/api/classQgsHillshadeRenderer.html) - moduł renderujący do generowania na bieżąco modeli cieniowania
- [QgsArrowSymbolLayer](https://qgis.org/api/classQgsArrowSymbolLayer.html) -warstwa symbolu liniowego służąca do przedstawiania linii jako strzałek
- [QgsNullSymbolRenderer](https://qgis.org/api/classQgsNullSymbolRenderer.html) -moduł renderujący, który domyślnie nie rysuje symboli obiektów, ale umożliwia etykietowanie i wyświetlanie diagramów dla warstwy
- [QgsSimpleMarkerSymbolLayerBase](https://qgis.org/api/classQgsSimpleMarkerSymbolLayerBase.html) -abstrakcyjna klasa bazowa dla warstw prostych symboli znaczników. Obsługuje tworzenie kształtów symboli, ale samo rysowanie symboli pozostawia podklasom.
- [QgsFilledMarkerSymbolLayer](https://qgis.org/api/classQgsFilledMarkerSymbolLayer.html) -warstwa symbolu wypełnionego znacznika, składająca się z kształtu renderowanego za pomocą QgsFillSymbolV2

### Nowe klasy GUI
#### Widżety wielokrotnego użytku:
- [QgsMultiEditToolButton](https://qgis.org/api/classQgsMultiEditToolButton.html) -widżet przycisku narzędziowego wyświetlany obok widżetów edycyjnych w formularzach atrybutów, który umożliwia sterowanie zachowaniem widżetu i jego interakcją z formularzem w trybie edycji wielu obiektów
- [QgsSearchWidgetToolButton](https://qgis.org/api/classQgsSearchWidgetToolButton.html) -widżet przycisku narzędzia wyświetlany obok widżetów wyszukiwania w formularzach, umożliwiający sterowanie zachowaniem widżetu oraz działaniem filtrowania/wyszukiwania
- [QgsLayerTreeEmbeddedConfigWidget](https://qgis.org/api/classQgsLayerTreeEmbeddedConfigWidget.html) -widżet do konfigurowania widżetów osadzonych w drzewie warstw dla określonej warstwy mapy
- [QgsLayerTreeEmbeddedWidgetProvider](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetProvider.html) -interfejs dostawcy, który należy zaimplementować, aby wprowadzić nowe rodzaje widżetów osadzonych do użytku w drzewie warstw
- [QgsLayerTreeEmbeddedWidgetRegistry](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetRegistry.html) -rejestr widżetów, które można osadzać w widoku drzewa warstw
- [QgsAttributeFormEditorWidget](https://qgis.org/api/classQgsAttributeFormEditorWidget.html) -widżet składający się z widżetu edytora oraz dodatkowych widżetów do sterowania jego zachowaniem w zależności od jednego z wielu możliwych trybów
- [QgsComposerItemComboBox](https://qgis.org/api/classQgsComposerItemComboBox.html) -pole kombi wyświetlające elementy kompozycji pasującego typu
- [QgsCompoundColorWidget](https://qgis.org/api/classQgsCompoundColorWidget.html) -niestandardowy widżet QGIS do wybierania koloru, zawierający ustawienia wyboru kolorów za pomocą
- koła odcieni, wzorników kolorów i próbnika kolorów
- [QgsDockWidget](https://qgis.org/api/classQgsDockWidget.html) - podklasa QDockWidget zapewniająca bardziej szczegółową kontrolę nad sposobem zamykania i otwierania widżetu
- [QgsFocusWatcher](https://qgis.org/api/classQgsFocusWatcher.html) - filtr zdarzeń do monitorowania zdarzeń fokusu w obiekcie nadrzędnym
- [QgsGradientStopEditor](https://qgis.org/api/classQgsGradientStopEditor.html) -interaktywny edytor do podglądu gradientowej palety kolorów i zmiany położenia punktów kontrolnych kolorów wzdłuż gradientu
- [QgsMapLayerConfigWidget](https://qgis.org/api/classQgsMapLayerConfigWidget.html) -widżet panelu, który można wyświetlać w dokowanym panelu stylu mapy
- [QgsMapLayerConfigWidgetFactory](https://qgis.org/api/classQgsMapLayerConfigWidgetFactory.html) -klasa fabryki do tworzenia niestandardowych stron właściwości warstwy mapy
- [QgsPanelWidget](https://qgis.org/api/classQgsPanelWidget.html) - klasa bazowa dla dowolnego widżetu, który można wyświetlić jako wbudowany panel
- [QgsPanelWidgetWrapper](https://qgis.org/api/classQgsPanelWidgetWrapper.html) -widżet wbudowanego panelu opakowujący istniejące widżety, których drzewa dziedziczenia nie można zmienić, np. okna dialogowe
- [QgsPanelWidgetStack](https://qgis.org/api/classQgsPanelWidgetStack.html) -widżet stosu do zarządzania panelami w interfejsie
- [QgsShortcutsManager](https://qgis.org/api/classQgsShortcutsManager.html) -klasa zawierająca listę zarejestrowanych obiektów QAction i QShortcut oraz umożliwiająca zmianę ich skrótów klawiszowych
- [QgsTableWidgetItem](https://qgis.org/api/classQgsTableWidgetItem.html) -można go używać jak zwykłego QTableWidgetItem, z tą różnicą, że można ustawić konkretną rolę do sortowania
- [QgsHillshadeRendererWidget](https://qgis.org/api/classQgsHillshadeRendererWidget.html) -widżet renderowania do konfiguracji mechanizmu renderującego cieniowanie rzeźby terenu
- [QgsRasterTransparencyWidget](https://qgis.org/api/classQgsRasterTransparencyWidget.html) -widżet do sterowania przezroczystością warstwy rastrowej i powiązanymi ustawieniami
- [QgsArrowSymbolLayerWidget](https://qgis.org/api/classQgsArrowSymbolLayerWidget.html) -widżet modułu renderującego do konfigurowania warstw symbolu strzałki

#### Okna dialogowe wielokrotnego użytku:
- [QgsOrganizeTableColumnsDialog](https://qgis.org/api/classQgsOrganizeTableColumnsDialog.html) -okno dialogowe do organizowania kolumn (ukrywania i zmiany kolejności) w tabeli atrybutów
- [QgsConfigureShortcutsDialog](https://qgis.org/api/classQgsConfigureShortcutsDialog.html) -okno dialogowe umożliwiające użytkownikom konfigurowanie skrótów zawartych w QgsShortcutsManager
- [QgsNewGeoPackageLayerDialog](https://qgis.org/api/classQgsNewGeoPackageLayerDialog.html) -okno dialogowe do ustawiania parametrów tworzenia nowej warstwy GeoPackage
- [QgsSourceSelectDialog](https://qgis.org/api/classQgsSourceSelectDialog.html) -uniwersalna klasa widżetu do wyświetlania listy warstw dostępnych w usłudze zdalnej

## Ważniejsze poprawki
### Funkcja: Program płatnego usuwania błędów QGIS
Przeprowadziliśmy kolejną rundę płatnego usuwania błędów (dzięki naszym sponsorom i darczyńcom!). Poniżej znajdują się podsumowania prac programistów, którzy w niej uczestniczyli:
### Nyall Dawson
Oto pełna lista (posortowana według priorytetu):
- Napraw niedziałającą transformację rzutową w narzędziu Georeferencja (#14551 - poważny)
- Napraw niedziałające zaznaczanie obiektów w promieniu (#14748 - poważny)
- Naprawiono błędne obliczanie powierzchni poligonu (#14675 - krytyczny, choć bardzo mało prawdopodobny. Dodano testy jednostkowe obejmujące ten przypadek brzegowy)
- Naprawiono układ dokowanego widżetu (#15011 - krytyczny)
- Naprawiono awarię w warstwie symbolu strzałki (niezgłoszona)
- Naprawiono awarię podczas tworzenia nieprawidłowego złączenia (niezgłoszona)
- Naprawiono niewyświetlanie parametryzowanych plików SVG dla elementów strzałek w kompozytorze wydruków (#14997 - wysoki)
- Klasyfikacje oparte na złączonych polach powinny uwzględniać tylko wartości dopasowane do obiektów warstwy (#9051 - wysoki)
- Zawsze używaj porównywania ciągów znaków w wyrażeniach dla pól tekstowych (#13204 - wysoki)
- Naprawiono dodawanie katalogu domowego jako domyślnej ścieżki do plików SVG i szablonów (#14662, #14652, #14883 - wysoki)
- Naprawiono awarię podczas używania odwróconych poligonów z modułem renderującym mapę cieplną (#14968 - wysoki)
- Zapisuj wartości symbolizacji rastra z pełną dokładnością (#14950 - normalny)
- Akcje nie są włączane podczas wczytywania warstwy z domyślnym stylem (#13910 - normalny)
- Usuń tekst \"tabela atrybutów\" z tytułu okna dialogowego (#14959 - normalny)
- Naprawiono błąd uniemożliwiający wyłączenie przechwytywania widżetów podczas dostosowywania interfejsu (#9732 - normalny)
- Naprawiono zamianę szerokości i wysokości grotu w warstwie symbolu strzałki (#15002 - normalny)
- Naprawiono błąd uniemożliwiający odtworzenie złączeń podczas wczytywania projektu z nieprawidłowymi warstwami (#10500 - normalny)
- Dodano unieważnianie pamięci podręcznej złączenia po zmodyfikowaniu warstwy (#11140 - normalny)
- Zapewniono poprawną obsługę złączeń wykorzystujących pola wirtualne (#14820 - normalny)
- Naprawiono błąd, przez który pola wirtualne zależne od innych pól wirtualnych mogły w niektórych okolicznościach nie być obliczane (#14939 - normalny)
- Naprawiono błąd powodujący niewyświetlanie etykiet opartych na regułach przy użyciu funkcji wyrażeń napisanych w Pythonie (#14985 - normalny)
- Dodano automatyczne odświeżanie po zmianie poziomów symboli w panelu stylu (#14861 - normalny)
- Naprawiono brak synchronizacji przycisku panelu stylu ze stanem panelu (#14862 - normalny)
- Naprawiono problemy z renderowaniem SVG zawierających tekst (#14644, #14794 - normalny)
- Zapewniono, że pola wyświetlane w przycisku definiowania na podstawie danych są zawsze aktualne (#14809 - normalny)
- Naprawiono błąd uniemożliwiający ustawienie skrótu do powiększania (#14958 - normalny)
- Naprawiono brak obsługi kliknięcia prawym przyciskiem myszy elementów legendy w modułach renderowania odwróconych poligonów i przesunięcia punktów (#14966 - normalny)
- Naprawiono brak koła barw w menu legendy w modułach renderowania odwróconych poligonów i przesunięcia punktów (#14967 - normalny)
- Dodano brakujące przekazywanie obsługi zaznaczania elementów legendy do podrzędnych modułów renderujących w modułach renderowania odwróconych poligonów i przesunięcia punktów (niezgłoszone)
- Naprawiono błąd uniemożliwiający używanie złączonych atrybutów w wyrażeniach filtrujących (#13176 - niski)
- Dodano wyświetlanie typu WKB w metadanych warstwy wektorowej (niezgłoszone)
- Dodano brakujące ciągi znaków opisujące możliwości w metadanych warstwy (niezgłoszone)
- Usunięto zbędne komunikaty debugowania podczas korzystania z warstw z geometrią 25D (niezgłoszone)
- Naprawiono błąd uniemożliwiający ukrycie niektórych widżetów paska stanu za pomocą dostosowywania interfejsu (niezgłoszone)
- Dodano zapamiętywanie ustawienia stosowania zmian na bieżąco w widżecie stylizacji (niezgłoszone)
- Wyłączono wyświetlanie komunikatów o ograniczeniach, gdy formularz jest w trybie wyszukiwania (niezgłoszone)
- Dodano paski przewijania w formularzu atrybutów wyświetlanym jako wyniki identyfikacji (niezgłoszone)
- Przycisk „Zastosuj” w panelu stylu jest teraz zawsze włączony (niezgłoszone)
- Naprawiono niektóre przypadki braku automatycznej aktualizacji z panelu stylu (niezgłoszone)

Przeniosłem też szereg poprawek z forka Sourcepole do nowszej wersji.
### Even Rouault
Oto zgłoszenia, którymi zajął się w czasie przydzielonym mu na naprawianie błędów w QGIS 2.16.

**Poważne/O wysokim priorytecie:**
- <https://issues.qgis.org/issues/15006>: Awarie samodzielnej przeglądarki
- <https://issues.qgis.org/issues/14876>: Niedziałający klient WFS w głównej gałęzi QGIS
- <https://issues.qgis.org/issues/13762>: Błąd dostępu do zewnętrznego serwera WMS \--Dostawca WMS: Nie można obliczyć zasięgu
- <https://issues.qgis.org/issues/14927>: Problem z sortowaniem tabeli atrybutów w qgis-rel-dev (regresja w 2.14.X)
- <https://issues.qgis.org/issues/15064>: QGIS ulega awarii przy warstwach OGR o typie geometrii wkbUnknown25D, wkbUnknownM/Z/ZM
- <https://issues.qgis.org/issues/14844>: Ukośne odwzorowanie Merkatora powoduje zawieszenie podczas renderowania mapy
- <https://issues.qgis.org/issues/15047>: Błąd asercji ASSERT w QVector\[HTML_REMOVED\]::at: \"indeks poza zakresem\" w qgis_attributetabletest (TestQgsAttributeTable)
- <https://issues.qgis.org/issues/15087>: Awaria podczas usuwania ostatniego segmentu krzywej złożonej

**Normalny**
- <https://issues.qgis.org/issues/14965>: Dostawca WFS kopiuje obiekty podczas przybliżania i oddalania
- <https://issues.qgis.org/issues/14928>: Żądanie WMS bez BBOX
- <https://issues.qgis.org/issues/14999>: Dostawca SpatiaLite nie obsługuje alfanumerycznych kluczy głównych (poprawka przeniesiona do wersji 2.14)
- <http://hub.qgis.org/issues/15061>: Nie można dodać warstwy WFS
- <https://issues.qgis.org/issues/15065>: W pewnych warunkach wykrywanie typu geometrii nie powiodło się
- <https://issues.qgis.org/issues/15066>: OGR: Warstwy podrzędne są czasami wykrywane bez potrzeby (Polygon/CurvePolygon)
- <https://issues.qgis.org/issues/15067>: Eksport do DXF tworzy nieprawidłowy plik
- <https://issues.qgis.org/issues/15081>: Nie można usunąć geometrii obiektu z pliku Shapefile
- niezgłoszone \[Geometria\] Naprawa różnych problemów związanych z importem WKB/WKT

**Inne:**
- <https://issues.qgis.org/issues/14981>: Import pliku Shapefile do bazy danych GeoPackage w Menedżerze DB kończy się niepowodzeniem (analiza)
- <https://issues.qgis.org/issues/15011>: Panel przeglądarki nie nadaje się do użytku (bisekcja i analiza)
- <https://issues.qgis.org/issues/14909>: regresja: awaria QGIS podczas zamykania zadokowanej tabeli atrybutów (analiza)
- <https://issues.qgis.org/issues/13353>: QGIS i GDAL 2.0.0 (zamknięte: dalsze działania nie są potrzebne)
- <https://issues.qgis.org/issues/15053>: WMS z EPSG:31255 jest przesunięty (datum=hermannskogel) (analiza. prawdopodobnie przestarzała wersja proj.4)

### Sandro Santilli
- <http://hub.qgis.org/issues/14262>: Przepełnienie klucza głównego przy wartościach ujemnych; nie można zapisać zmian
- <http://hub.qgis.org/issues/12228>: Zakleszczenie spowodowane renderowaniem równoległym
- <http://hub.qgis.org/issues/11371>: Kompozytor map: grupuj + przesuń + rozgrupuj + cofnij = awaria
- <http://hub.qgis.org/issues/14976>: Pliki repozytorium modyfikowane przez \"make check\"
- <http://hub.qgis.org/issues/13635>: Różnice w obsłudze nieprawidłowych geometrii między wersją LTR a wersją z gałęzi głównej
- <http://hub.qgis.org/issues/13952>: Narzędzie węzłów QGIS powoduje losowe przyciąganie do innego obiektu

### Martin Dobias
- Digitalizacja: \"Uprość obiekt\" nie powinno otwierać okna dialogowego, gdy nie kliknięto żadnego obiektu
- Digitalizacja: sposób przerwania działania narzędzia \"Uprość obiekt\" lub \"Obróć obiekt\" nie jest oczywisty
- Brakuje jednej drogi po użyciu opcji Dodaj warstwę wektorową!
- Automatyczne śledzenie nie działa dla geometrii zawierających łuki kołowe
- WMS nie działa w gałęzi master a625eeb (2.15.0-80)
- Przetwarzanie: błąd Pythona we wstępnie skonfigurowanych algorytmach
- GPS nie zapisuje geometrii punktu, a jedynie wartości atrybutów\...
- panel stylu: panel przezroczystości (przezroczystość globalna, przezroczysty piksel itp.) nie działa dla modułu renderującego cieniowanie
- panel stylu: brak przycisku wstecz & ścieżki nawigacji podczas edycji reguły etykietowania opartego na regułach
- Napraw cofanie/ponawianie dla renderowania/etykietowania opartego na regułach w panelu stylizacji
- Napraw aktualizacje widżetu cofania w panelu stylizacji
- panel stylu: wartość przezroczystości globalnej modułu renderującego cieniowanie jest resetowana po zmianie ustawień symbolizacji
- panel stylu: wartości ustawień renderowania warstwy rastrowej nie są prawidłowo przywracane

### Matthias Kuhn
- Poprawa stabilności QgsMapLayerRegistry
- Przetwarzanie: algorytm Różnica: domyślnie nie ignoruj nieprawidłowych geometrii
- Naprawiono niektóre problemy ze zgodnością z Pythonem 3
- Prace nad ponownym włączeniem testów osx (scalone po wydaniu 2.16)
- API dla programistów (ang.)
- startup.py jest wykonywany dwukrotnie
- Poprawki UX:
  - Tabela atrybutów: zawsze wyświetlaj kolejne numery nagłówków kolumn
  - Widżet odwołania do relacji: włączaj przycisk formularza tylko wtedy, gdy ustawiono obiekt
  - Wyświetlaj ID obiektu w podpowiedzi w tabeli atrybutów
  - Początkowe ustawienie fokusu na widżecie w oknie dialogowym danych uwierzytelniających
  - Domyślny czas wyświetlania elementów paska komunikatów
  - Stan przycisku Dodaj\" w oknie dialogowym wyboru źródła PostGIS
- Instalowanie brakujących plików nagłówkowych
- Awaria przy zamykaniu
- Katalog sieciowej pamięci podręcznej
- Formularz obiektu ukryty za głównym oknem w systemie Windows
- Edycja offline: uwzględniono ścieżki względne
- Edycja offline: zmienione atrybuty trafiają do niewłaściwego obiektu
- Edycja offline: wyeliminowano awarie przy warstwach rastrowych
- Formularz relacji powiększa się bez końca
- Naprawiono awarię podczas wczytywania stylu we właściwościach warstwy
- Naprawiono awarię podczas zamykania zadokowanej tabeli atrybutów
- Naprawiono błędnie skonfigurowaną domyślną ścieżkę do gpsbabel
- Wyświetlanie prawidłowej liczby obiektów przy regule wymagającej geometrii
- Naprawiono awarię podczas używania mechanizmu renderującego 2.5D z niezgodną warstwą

{{<content-end >}}
