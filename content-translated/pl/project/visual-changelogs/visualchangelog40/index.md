---
HasBanner: false
draft: false
releaseDate: '2026-03-06'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 4.0
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 4.0{#changelog40 }
<img src="images/projects/388120cc4ef54e6b606481e3c2b08ba3738b5c17.png" class="img-responsive img-rounded center-block" />

Data wydania: 2026-03-06

Koniec czekania! QGIS 4.0 już jest!

[QGIS](https://qgis.org) (<https://qgis.org>) to najpopularniejszy na świecie desktopowy system informacji geograficznej (GIS) o otwartym kodzie źródłowym. Ludzie na całym świecie używają go do przeglądania, edycji, analizy i udostępniania danych przestrzennych. Pozwala tworzyć profesjonalne opracowania kartograficzne i obsługuje setki formatów danych przestrzennych. QGIS jest projektem członkowskim OSGEO, fundacji Open Source Geospatial Foundation, która demokratyzuje dostęp do platform przestrzennych (<https://osgeo.org>).

Od skromnych początków ponad 20 lat temu nasz projekt stale rośnie w siłę — zarówno pod względem oferowanego oprogramowania, jak i naszej silnej, różnorodnej i aktywnej społeczności, która na całym świecie wspiera QGIS i korzysta z jego możliwości.

Z wielką przyjemnością ogłaszamy nowe główne wydanie QGIS 4.0, które stanowi pomyślne zwieńczenie długo planowanej migracji technicznej — przeniesienia rdzenia QGIS na platformę Qt6.

Z perspektywy dotychczasowych użytkowników praca z GIS powinna przypominać to, co znają i lubią z poprzednich wydań QGIS. Od strony technicznej nowe wydanie wprowadza jednak istotne zmiany wpływające na łatwość utrzymania i użyteczność. Dzięki tym zmianom QGIS 4.0 może w szerszym zakresie korzystać z nowoczesnych bibliotek, a jednocześnie w bazie kodu pojawiają się bardzo potrzebne usprawnienia wydajności i bezpieczeństwa.

Aby zapewnić płynne przejście naszemu prężnemu ekosystemowi, zachowaliśmy niezalecane API wszędzie tam, gdzie było to możliwe, ograniczając do minimum nakład pracy wymagany od programistów wtyczek przy aktualizacji ich narzędzi. Choć niektóre starsze API (takie jak API przetwarzania z QGIS 2.x) nie będą miały zagwarantowanego przyszłego wsparcia ani zgodności wstecznej przez cały okres rozwoju serii QGIS 4.x, programiści utrzymujący istniejące wtyczki mogą łatwo zapewnić ich zgodność z nowym wydaniem, korzystając z [przewodnika zgodności z Qt6](https://github.com/qgis/QGIS/wiki/Plugin-migration-to-be-compatible-with-Qt5-and-Qt6).

Podczas przygotowań do migracji na QGIS 4.0 społeczność programistów dodała ponad 100 nowych funkcji w całej aplikacji, dzięki czemu QGIS ma większe możliwości, jest bardziej elastyczny, bezpieczniejszy i po prostu jeszcze wspanialszy. Równolegle z rozwojem bazy kodu rosnąca społeczność użytkowników QGIS nadal udostępniała zasoby, w tym projekty, style, skrypty i wiele innych, co zapoczątkowało ekscytujący okres rozwoju odnowionego [QGIS Hub](https://hub.qgis.org/) i powiązanych stron społecznościowych.

Jeśli chcesz dowiedzieć się więcej o naszym wydaniu, zobacz, jak [nasza społeczność dzieli się tą wiadomością](https://youtu.be/SQJZm5Y0EKs)!

[![](https://img.youtube.com/vi/SQJZm5Y0EKs/0.jpg)](https://www.youtube.com/watch?v=SQJZm5Y0EKs)

Aby szybko zapoznać się ze wszystkimi nowymi funkcjami wprowadzonymi w tym wydaniu, możesz obejrzeć [film z najważniejszymi nowościami w YouTube](https://youtu.be/wTK1exokBA8), a szczegółowy przegląd nowych funkcji i usprawnień znajdziesz w [wizualnym dzienniku zmian](https://qgis.org/project/visual-changelogs/visualchangelog40/) dla tego wydania.

[![](https://img.youtube.com/vi/wTK1exokBA8/0.jpg)](https://www.youtube.com/watch?v=wTK1exokBA8)

QGIS powstaje dzięki wspólnej pracy społeczności. Serdecznie dziękujemy programistom, autorom dokumentacji, testerom i wszystkim osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstawać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu!

Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc nam ulepszać QGIS, zajrzyj na [QGIS.ORG](https://qgis.org/) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualny wykaz darczyńców, którzy przekazali na rzecz projektu większe lub mniejsze kwoty, znajdziesz na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), gdzie znajdziesz więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — wszystkim naszym sponsorom serdecznie dziękujemy!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie musisz nic płacić, aby z niego korzystać — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnianie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.
## Czas
### Funkcja: Nowe ustawienie kumulowania pikseli w trybie reprezentowania wartości czasowych
Dodano nową opcję kumulowania pikseli, dostępną po ustawieniu trybu czasowego warstwy rastrowej na reprezentowanie wartości czasowych. Działa ona podobnie jak jej odpowiednik dla warstw wektorowych, w których obiekty mogą się kumulować w czasie, gdy stan czasowy obiektu jest reprezentowany przez pojedyncze pole daty i czasu.<br />Jest to szczególnie przydatne podczas animowanej nawigacji w czasie, gdy łączy się warstwy wektorowe i rastrowe.

<img src="images/entries/bcb3022b31756fa9b9bb2a161bdc74633e53c515.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Narzędzia mapy
### Funkcja: Nowe narzędzie mapy do edycji pustych odcinków
Dodano nowe narzędzie mapy do edycji pustych odcinków, opisane w [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345)<br />Pozwala ono użytkownikom definiować puste odcinki dla poszczególnych obiektów na podstawie symbolizacji linii opartej na szablonie i zapobiega rysowaniu kresek lub znaczników wewnątrz tych odcinków.<br />Puste odcinki są zapisywane we właściwości opartej na danych (w polu danych lub polu pamięci zewnętrznej). Narzędzie to pozwala użytkownikom:
- Kliknij w sąsiedztwie linii, aby rozpocząć tworzenie odcinka, kliknij ponownie, aby zakończyć edycję
- Zaznacz odcinek i naciśnij klawisz Del, aby go usunąć
- Przeciągnij początek/koniec istniejącego segmentu wzdłuż linii, aby go skrócić/wydłużyć

<img src="images/entries/05d17bd62aaa441e7756a5bf5970d4ddc90760da" class="img-responsive img-rounded" />

Tę funkcję sfinansowały [miasto Frankfurt – Stadtplanungsamt i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Kopiowanie obiektów w szyku wzdłuż linii
Nowe narzędzie mapy pozwala użytkownikom kopiować obiekty w szyku wzdłuż linii i jest dostępne dla geometrii typu poligon/linia/punkt.

<img src="images/entries/60adf287a322741a4f92f851fcfc369b068ed097.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)
## Interfejs użytkownika
### Funkcja: Nowy wygląd strony powitalnej
QGIS 4.0 ma efektowną nową stronę powitalną, której konstrukcja umożliwia rozbudowę i zapewnia większą wygodę użytkowania zgodnie z [QEP 347](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/351).

<img src="images/entries/26a97dc32083858218bfe1bfd34d00af243b6bef.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Możliwość dostarczania motywów za pomocą wtyczek
Dodawanie nowych motywów dostarczanych wraz z rdzeniem QGIS (takich jak Night Mapping i Blend of Gray) wiąże się z wysokimi kosztami utrzymania i ogranicza kreatywność ich autorów, ponieważ motywy te zazwyczaj muszą być neutralne, uniwersalne i dostępne.<br />QGIS rozszerzono teraz o obsługę motywów za pośrednictwem API wtyczek, dzięki czemu społeczność może stosować motywy i własne style aplikacji bez zmian w głównej aplikacji QGIS, co otwiera zupełnie nowy wymiar korzystania z QGIS.

Tę funkcję sfinansował [wolny czas, z inspiracji :)](https://github.com/qgis/QGIS/pull/64495)

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Tworzenie własnego paska narzędzi i menu
QGIS umożliwia teraz użytkownikom tworzenie własnych menu i pasków narzędzi, zapewniając rozbudowane możliwości dostosowywania.<br />W ten sposób zrealizowano [QEP \#343](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-343-customized-toolbars-and-menus.md).

<img src="images/entries/553f1a2b5712a2f02d6a5a038197c1baefe6c012" class="img-responsive img-rounded" />

Tę funkcję sfinansowały [miasto Frankfurt – Stadtplanungsamt i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Przybliżanie dwukrotnym kliknięciem w tabeli atrybutów
Użytkownicy mogą teraz dwukrotnie kliknąć pozycję w tabeli atrybutów, aby natychmiast zaznaczyć obiekt i przybliżyć do niego widok.

<img src="images/entries/50fa542fa614721b36cac2efce700c9800a33c59.gif" class="img-responsive img-rounded" />

Tę funkcję opracował [Nass](https://github.com/lanckmann)
## Styl
### Funkcja: Kopiowanie/wklejanie wszystkich stylów z jednej warstwy do drugiej
Gdy warstwa ma wiele stylów, menu kontekstowe w drzewie warstw zawiera teraz nową akcję „Kopiuj wszystkie style”. Jej wywołanie kopiuje do schowka definicje WSZYSTKICH stylów warstwy.<br />Użytkownicy mogą otworzyć menu kontekstowe innej warstwy i użyć nowej funkcji „Wklej wszystkie style”, aby wkleić do warstwy docelowej kopie WSZYSTKICH stylów warstwy źródłowej. Nie trzeba już ręcznie przechodzić przez kolejne style warstwy źródłowej i wklejać ich pojedynczo.

<img src="images/entries/76ce4e014c2eb3e29ac33b4b5708834c66961430.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dodatkowe grupy kategorii stylu w interfejsie kopiowania/wklejania
W podmenu kopiowania/wklejania stylu w menu drzewa warstw dodano nowe skróty do grup kategorii. Umożliwia to użytkownikom szybkie kopiowanie/wklejanie zestawu zgrupowanych kategorii między warstwami.

<img src="images/entries/86c35bb07f30070746cfeed9bd533c786bba0df4.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Przypisy
### Funkcja: Całkowicie nowe narzędzie do zaznaczania adnotacji
W ramach implementacji [QEP \#344](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/344), której celem jest wprowadzenie funkcji kopiowania, przesuwania i obracania warstw adnotacji, nowe narzędzie zaznaczania umożliwia interaktywne operacje na elementach adnotacji, w tym:
- zaznaczanie elementu lub elementów adnotacji, z możliwością przełączania zaznaczenia dodatkowych elementów przy użyciu klawisza Shift
- przesuwanie zaznaczonego elementu lub elementów za pomocą myszy i klawiatury
- usuwanie zaznaczonego elementu lub elementów
- zmiana rozmiaru zaznaczonego elementu lub elementów za pomocą uchwytów obsługiwanych myszą
- obracanie zaznaczonego elementu lub elementów za pomocą uchwytów obsługiwanych myszą

<img src="images/entries/db55791d9e7c92428f8165d661bc264fd09ae61c.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
### Funkcja: Wyświetlanie adnotacji tekstowych w widokach mapy 3D
Gdy warstwa adnotacji jest ustawiona na renderowanie w postaci billboardów 3D, adnotacje tekstowe również są renderowane jako billboardy.<br />W przypadku liniowych/prostokątnych adnotacji tekstowych billboard jest umieszczany w środku linii/prostokąta. Użytkownicy mogą określać format tekstu używany dla billboardu 3D. Oryginalny format tekstu adnotacji 2D jest ignorowany, co pozwala użytkownikom<br />zaprojektować czytelny/bardziej odpowiedni format tekstu wyłącznie dla tekstu 3D.

<img src="images/entries/ce930ee001993bd8bd7ecf0477aac6e5e9436da1.png" class="img-responsive img-rounded" />

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Obsługa renderowania znaczników warstwy adnotacji jako billboardów 3D
Dodano nową opcję wyświetlania warstw adnotacji na mapach 3D. We właściwościach warstwy adnotacji, na zakładce 3D, użytkownicy mogą ustawić renderowanie warstwy jako billboardów 3D. Po włączeniu tej opcji wszystkie ZNACZNIKI z warstwy będą wyświetlane jako symbole billboardów unoszące się nad mapą 3D (linie i poligony z warstwy są pomijane).<br />Użytkownicy mogą określić przywiązanie billboardów do terenu i ich przesunięcie, a także zdecydować, czy mają być wyświetlane linie „odnośników” (pionowe linie łączące billboard z odpowiadającym mu miejscem na powierzchni terenu).

<img src="images/entries/a74b316080040084674f70ed22492ad06da3c5be.png" class="img-responsive img-rounded" />

Tę funkcję opracowała firma [North Road](https://north-road.com/)
## Etykietowanie
### Funkcja: Dodanie opcji pomijania białych znaków przy wykrywaniu kolizji etykiet
Ta nowa opcja (dostępna TYLKO w trybach rozmieszczania etykiet wzdłuż krzywej) określa, jak QGIS traktuje białe znaki (tj. spacje lub tabulatory) w tekście etykiety podczas ustalania, czy dwie etykiety kolidują ze sobą (lub czy etykieta koliduje z obiektem stanowiącym przeszkodę). Dotychczasowe (i domyślne) zachowanie polega na traktowaniu spacji tak samo jak znaków tekstu, a etykieta nie może nakładać się na spacje w innej etykiecie.<br />Po zaznaczeniu nowej opcji „Pomijaj białe znaki w etykietach przy wykrywaniu kolizji” białe znaki w tekście będą pomijane podczas sprawdzania nakładania się etykiet (lub kolizji etykiet z przeszkodami).<br />Jest to przydatne podczas etykietowania długich obiektów liniowych, gdy odstępy między słowami są duże i pożądane jest umożliwienie umieszczania tekstu lub innych obiektów w odstępach w etykiecie (np. podczas etykietowania rzek lub dróg). Ustawienie może być oparte na danych, co umożliwia zaawansowane sterowanie za pomocą wyrażeń, np. włączanie go tylko dla obiektów o wystarczającej długości itp.

<img src="images/entries/25ba4e122bd28db3d8cbf57717e1b4576dc790a5.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Przebudowa etykietowania geometrii wieloczęściowych
Dotychczasowe pole wyboru „Etykietuj każdą część obiektów wieloczęściowych” zastąpiono polem kombi umożliwiającym wybór sposobu obsługi geometrii wieloczęściowych.<br />Dostępne są następujące opcje:
- **Etykietuj tylko największą część**: Odpowiada to obecnemu domyślnemu zachowaniu, tj. gdy użytkownik pozostawił pole wyboru „Etykietuj każdą część” niezaznaczone.
- **Etykietuj każdą część tym samym tekstem**: Odpowiada to obecnemu zachowaniu włączanemu, gdy użytkownik ręcznie zaznaczy pole wyboru „Etykietuj każdą część”.
- **Rozdziel wiersze tekstu etykiety między części**: To zupełnie nowe zachowanie, które rozdziela tekst etykiety między części obiektu o geometrii wieloczęściowej. Tekst etykiety będzie dzielony w miejscach wystąpienia znaków nowego wiersza, a każdy wiersz zostanie umieszczony osobno przy odpowiedniej części geometrii obiektu wejściowego. Należy pamiętać, że podział nastąpi PO zastosowaniu istniejącego ustawienia „Zawijaj na znaku”, więc każdy niestandardowy znak nowego wiersza skonfigurowany przez użytkownika w tym ustawieniu zostanie uwzględniony podczas rozmieszczania etykiet geometrii wieloczęściowych. Jeśli geometria wieloczęściowa nie zawiera wystarczającej liczby części dla tekstu etykiety, nadmiarowe wiersze zostaną pominięte.

<img src="images/entries/69d0f632877a1a7380e957dd0b4d7321906d7005.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Tryby rozmieszczania etykiet wzdłuż krzywej
Nowo dodane „tryby” rozmieszczania są teraz dostępne dla etykiet wzdłuż krzywej i pozwalają znacznie dokładniej kontrolować położenie tekstu takich etykiet, zgodnie z [QEP 404](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-404-curved-placement-modes.md).<br />Te dodatkowe tryby są dostępne jako ustawienia widoczne i włączone zawsze, gdy dla warstwy o liniowym typie geometrii wybrano rozmieszczanie etykiet wzdłuż krzywej. Nowe tryby rozmieszczania wzdłuż krzywej można nadpisywać w oparciu o dane, co pozwala stosować różne tryby dla obiektów w jednej warstwie.<br />Nowe tryby to:
- **Domyślny**: Dotychczasowe zachowanie, bez zmian. Glify są rozmieszczane wzdłuż geometrii zakrzywionej linii z zachowaniem zwykłych odstępów między znakami i wyrazami.
- **Umieść znaki w wierzchołkach**: Po wybraniu tego trybu każdy znak tekstu etykiety jest umieszczany tak, aby lewy punkt jego linii bazowej znajdował się w odpowiednim wierzchołku geometrii zakrzywionej linii, tj. pierwszy znak zostanie umieszczony na początku linii, drugi w drugim wierzchołku, trzeci w trzecim itd. Jeśli geometria zakrzywionej linii nie zawiera wystarczającej liczby wierzchołków dla znaków w tekście etykiety, nadmiarowe znaki są pomijane i nie będą renderowane. Jeśli ustawienie „odległość” etykiety ma wartość różną od zera, znak zostanie przesunięty w pionie względem położenia wierzchołka o tę odległość. Znaki są obracane zgodnie z kątem linii w danym wierzchołku.
- **Rozciągnij odstępy między znakami, aby dopasować tekst do linii**: Po wybraniu tego trybu odstępy między znakami każdej etykiety są zwiększane (lub zmniejszane), aby dopasować cały tekst do rzeczywistej długości geometrii zakrzywionej linii.
- **Rozciągnij odstępy między wyrazami, aby dopasować tekst do linii**: Po wybraniu tego trybu odstępy między wyrazami każdej etykiety są zwiększane (lub zmniejszane), aby dopasować cały tekst do rzeczywistej długości geometrii zakrzywionej linii.

<img src="images/entries/1c0ce144f536089eabaaf9066453d60a5ae2ca01.gif" class="img-responsive img-rounded" />

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
## Renderowanie
### Funkcja: Wprowadzenie zestawów ustawień maskowania selektywnego
Podczas konfigurowania maskowania warstwy użytkownicy mogą teraz skorzystać z listy rozwijanej pod nagłówkiem „Źródła masek” i wybrać jeden z zestawów ustawień, aby sprawnie zastosować maskowanie bez skomplikowanego zarządzania. Jest to szczególnie przydatne w dużych projektach, gdy wiele różnych warstw musi odwoływać się do tego samego złożonego zestawu źródeł masek, na przykład gdy wiele warstw jest maskowanych przez ten sam zestaw odrębnych warstw z etykietami.<br />Domyślną wartością jest „niestandardowe”, co odpowiada dotychczasowej doraźnej konfiguracji dla każdej warstwy z osobna. Użytkownicy mogą jednak w razie potrzeby tworzyć zestawy ustawień maskowania selektywnego, zmieniać ich nazwy lub je usuwać, a wszelkie zmiany zaznaczonych źródeł w zestawie ustawień zostaną automatycznie zastosowane do WSZYSTKICH warstw powiązanych z tym zestawem.

<img src="images/entries/a73331ff4395c78b8152d289d1759a55aeafd04d.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
## Funkcje 3D
### Funkcja: Dodanie opcji wyłączania eksportu terenu podczas eksportowania scen 3D
W oknie dialogowym eksportu scen 3D dostępna jest nowa opcja włączania lub wyłączania eksportu terenu. Ustawienia terenu są zawsze aktywne, nawet gdy renderowanie terenu jest wyłączone. Opcja `terrain resolution` ma zastosowanie tylko do NMT lub terenu ze źródeł online — dla innych typów terenu należy ją wyłączyć.

<img src="images/entries/45d755c8e01bb45c2b728dd1dc59dc6afabe8856.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Podświetlanie zidentyfikowanych obiektów w widokach 3D
QGIS obsługuje teraz podświetlanie obiektów wektorowych w widokach 3D. Zidentyfikowane obiekty poligonowe są podświetlane w widokach 3D za pomocą półprzezroczystej nakładki i grubej linii obrysu, podobnie jak w przypadku efektu podświetlenia w widoku mapy 2D, z dopasowanym kolorem i przezroczystością. Efekt podświetlenia jest zawsze renderowany nad innymi elementami. Gdy podświetlone obiekty nakładają się na siebie z bieżącego punktu widzenia, renderowany jest jeden wspólny obrys wzdłuż widocznego obwodu.

<img src="images/entries/49c5a902146f5890162179a952c10a44757a8437.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Funkcja: Przekroje poprzeczne: stała tolerancja (szerokość) i przesuwanie w lewo/prawo
Podczas definiowania przekroju poprzecznego użytkownik zazwyczaj wskazuje dwa punkty końcowe, a następnie trzecim kliknięciem myszy wybiera szerokość (tolerancję) przekroju. Nowa wersja pozwala zablokować tolerancję, dzięki czemu użytkownik wskazuje tylko dwa punkty końcowe, bez konieczności każdorazowego wybierania szerokości (tolerancji). Ponadto można zmienić tolerancję aktywnego przekroju poprzecznego, edytując jej wartość w graficznym interfejsie użytkownika.<br />Widoki mapy 3D umożliwiają teraz również przesuwanie aktywnego przekroju poprzecznego w lewo lub w prawo, tak samo jak w widżecie profilu wysokościowego (za pomocą przycisków menu lub skrótów klawiszowych).

<img src="images/entries/d6998552d0292c6f65ef77d8ad881abdd252e88f.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [Duńska Agencja Danych Klimatycznych](https://www.klimadatastyrelsen.dk/)

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funkcja: Dynamiczny podział danych wektorowych na fragmenty
W poprzednich wersjach QGIS warstwy wektorowe były dzielone na fragmenty w widokach 3D przy użyciu stałych poziomów powiększenia. Zmieniono to zachowanie tak, aby głębokość drzewa czwórkowego była dostosowywana dynamicznie, a na każdym poziomie powiększenia wczytywano nie więcej obiektów, niż określa podana przez użytkownika wartość „Maksymalna liczba obiektów na fragment”. Pozwala to renderować większe warstwy bez konieczności wczytywania wszystkich ich obiektów przy oddalonym widoku.

<img src="images/entries/7d0ed17befd3fb5d351c9d3ea603ae1ea4741fdd.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Funkcja: Renderowanie dolnych podstaw wyciągniętych poligonów
Symbole poligonów 3D mogą teraz opcjonalnie uwzględniać dolne podstawy podczas renderowania obiektów. Wcześniej nie były one uwzględniane, przez co przy renderowaniu danych wolumetrycznych jako prostopadłościanów brakowało dolnej części.

<img src="images/entries/74053b5b39cc9e15d7175643786aa48edb459486.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funkcja: Dodanie obsługi nakładki z mapą 2D
Nowa funkcja widoków mapy 3D pozwala użytkownikom wyświetlać nakładkę z mapą 2D wyśrodkowaną na pozycji kamery 3D, a opcjonalnie także bryłę widzenia kamery.

<img src="images/entries/0c322a45de5780379e95e0f0d7467482e1d6661a.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Warstwy sceny Esri
Dodano nowego dostawcę danych dla kafelkowanych warstw sceny ESRI I3S (znanych też jako „warstwy sceny” / „serwery sceny”). Renderowanie danych jest dostępne zarówno w widokach mapy 2D, jak i 3D.<br />Jak wczytać dane I3S:
- z serwerów ArcGIS REST - za pomocą menedżera źródeł danych lub panelu przeglądarki (wcześniej warstwy sceny nie były widoczne, teraz są)
- otwórz lokalny plik SLPK - przeciągając go z przeglądarki plików i upuszczając lub korzystając z panelu przeglądarki albo menedżera źródeł danych (zakładka Scena)<br />Uwagi:
- obsługa I3S \>= 1.7
- obsługa warstw typu 3DObject i IntegratedMesh
- obsługa zestawów danych zarówno w trybie "globalnym" (tj. EPSG:4326), jak i "lokalnym" (tj. w dowolnym układzie współrzędnych odwzorowanych)

<img src="images/entries/b7a22f419d8b99a1cdf1fcbeacf768021b3afe33.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://github.com/wonder-sk)
### Funkcja: Przywrócenie działania kamery ortograficznej
Widoki 3D miały już opcję używania kamery ortograficznej zamiast perspektywicznej, ale od wielu wydań opcja ta nie działała. Teraz można już korzystać z kamery ortograficznej, co może być bardzo przydatne podczas pracy z przekrojami.

<img src="images/entries/9caebdb681257fd8ef96886833d26f278da61ae8.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [David Konarik (Lutra Consulting)](https://github.com/dvdkon)
## Chmury punktów
### Funkcja: Ulepszenia algorytmu Utwórz wirtualną chmurę punktów (VPC)
Algorytm Utwórz wirtualną chmurę punktów (VPC) ostrzeże użytkowników, gdy pliki LAS lub LAZ zostaną użyte jako dane wejściowe dla VPC (takiej VPC nie można w pełni wyświetlić w QGIS bez konwersji plików wejściowych do formatu COPC). Algorytm udostępnia również opcję **Konwertuj pliki wejściowe do formatu COPC** - automatycznie przekonwertuje ona wszystkie pliki wejściowe (np. LAS/LAZ) do formatu COPC, umożliwiając wyświetlanie VPC w 2D/3D w QGIS.

Tę funkcję sfinansowała [Duńska Agencja Danych Klimatycznych](https://www.klimadatastyrelsen.dk/)

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funkcja: Nowy algorytm przetwarzania: Porównaj chmury punktów (M3C2)
Dostępny jest nowy algorytm do porównywania dwóch warstw chmur punktów.<br />Algorytm M3C2 (Multiscale Model to Model Cloud Comparison) oblicza odległości między dwiema chmurami punktów 3D wzdłuż lokalnie oszacowanych normalnych do powierzchni, zamiast używać stałego kierunku rzutowania. Działa w wielu skalach, aby wiarygodnie oszacować zarówno orientację powierzchni, jak i odległość ze znakiem, dzięki czemu dobrze nadaje się do wykrywania zmian na złożonych powierzchniach 3D, takich jak ściany skalne czy brzegi rzek.<br />Uwaga: algorytm korzysta z `filters.m3c2` z biblioteki PDAL — będzie działać tylko wtedy, gdy instalacja QGIS zawiera bibliotekę PDAL w wersji \>2.10.

<img src="images/entries/d9a6459aac43a28b79857ac0c6a48870abbe1681.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [Duńska Agencja Danych Klimatycznych](https://www.klimadatastyrelsen.dk/)

Tę funkcję opracował [Jan Caha (Lutra Consulting), a implementację PDAL — Hobu Inc.](https://github.com/JanCaha)
### Funkcja: Wybór poziomu powiększenia, przy którym VPC wyświetli rzeczywiste punkty
We właściwościach stylu 2D/3D dla VPC dostępne jest nowe pole kombi, które określa poziom powiększenia, przy którym QGIS przełączy się z wyświetlania zasięgu kafelka lub poglądowej chmury punktów na wyświetlanie punktów z plików danych wskazanych w VPC. Pozwala to użytkownikom dokładniej kontrolować kompromis między wydajnością a szczegółowością wyświetlania chmur punktów i udostępnia następujące ustawienia:
- Później
- Zwykły
- Wcześniej
- Znacznie wcześniej

<img src="images/entries/a0c145b876b64361435d38986cdf8cef786d7857.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [Duńska Agencja Danych Klimatycznych](https://www.klimadatastyrelsen.dk/)

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funkcja: Dodanie obsługi zdalnych zestawów danych wirtualnych chmur punktów
QGIS może teraz wczytywać wirtualne chmury punktów przechowywane na zdalnym serwerze. Ułatwia to udostępnianie dużych zestawów danych chmur punktów — użytkownicy nie muszą wcześniej pobierać pliku .vpc, ponieważ QGIS zrobi to automatycznie.

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funkcja: Edycja wirtualnych chmur punktów
Można teraz edytować dane chmur punktów w obrębie wirtualnych chmur punktów (VPC). Warunkiem jest, aby VPC i powiązane z nią pliki danych były dostępne jako lokalne pliki COPC (nie na zdalnym serwerze).

Tę funkcję sfinansowała [Duńska Agencja Danych Klimatycznych](https://www.klimadatastyrelsen.dk/)

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funkcja: Nowy algorytm przetwarzania: Wysokość nad gruntem
Algorytm „Wysokość nad gruntem” oblicza pionową odległość każdego punktu od oszacowanej powierzchni gruntu, co jest niezbędne do normalizacji danych wysokościowych na zróżnicowanym terenie. Przydaje się to do zadań takich jak wyznaczanie wysokości budynków czy szacowanie wysokości roślinności.<br />Algorytm zwraca tę samą chmurę punktów z nowym atrybutem („HeightAboveGround”) zawierającym obliczoną wysokość. Opcjonalnie użytkownik może zastąpić wartości Z punktów obliczoną wysokością nad gruntem — bywa to przydatne do wizualizacji 3D lub dalszego przetwarzania.<br />Dostępne są dwa warianty algorytmu — podstawowy szacuje powierzchnię gruntu na podstawie pewnej liczby pobliskich punktów gruntu, a drugi tworzy triangulację punktów gruntu i na jej podstawie szacuje wysokość.<br />Wejściowa chmura punktów musi zawierać punkty sklasyfikowane jako grunt (classification=2).

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funkcja: Nowy algorytm przetwarzania: Klasyfikuj punkty gruntu
Ten algorytm klasyfikuje punkty gruntu za pomocą algorytmu Simple Morphological Filter (SMRF).<br />SMRF to algorytm filtrowania gruntu, który wykorzystuje stopniowe operacje morfologiczne do oddzielania punktów gruntu od pozostałych punktów (takich jak roślinność i budynki) w chmurach punktów LIDAR. Iteracyjnie stosuje operacje otwarcia przy coraz większych rozmiarach okna w połączeniu z progiem wysokości, dzięki czemu jest wydajny obliczeniowo i skuteczny w tworzeniu numerycznych modeli terenu przedstawiających samą powierzchnię gruntu.

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funkcja: Nowy algorytm przetwarzania: Filtruj szum
Dostępne są dwa nowe algorytmy filtrowania szumu w chmurach punktów (z wykorzystaniem metody statystycznej lub promienia).<br />Algorytmy filtrowania szumu identyfikują i usuwają z chmury punktów punkty odstające, które powstają wskutek błędów czujników, odbić wielodrogowych lub zakłóceń atmosferycznych. Analizują lokalne sąsiedztwo każdego punktu i oznaczają punkty znacznie odbiegające od otoczenia.

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Funkcja: Nowy algorytm przetwarzania: Transformuj chmurę punktów
Algorytm transformacji stosuje przesunięcie, obrót i skalowanie, aby wyrównać warstwę chmury punktów bez zmiany jej kształtu.<br />Jest to powszechnie wykorzystywane do korygowania systematycznych przesunięć między pomiarami przy użyciu znanych punktów kontrolnych lub odpowiadających sobie punktów.

Tę funkcję sfinansowano dzięki [QGIS 3D dla cyfrowych bliźniaków opartych na otwartym oprogramowaniu (kampania crowdfundingowa)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
## Układy wydruku
### Funkcja: Dodanie ustawienia wyrównania w poziomie adnotacji siatki mapy w układzie
Nowe ustawienie pozwala użytkownikom wybrać wyrównanie adnotacji siatki na mapach w układach, zamiast zawsze wyrównywać je do lewej. Jest to szczególnie przydatne w przypadku adnotacji wielowierszowych, które mogą wyglądać nieestetycznie, gdy są wyrównane do lewej po lewej stronie mapy.

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Przebudowa obsługi początkowego zestawu warstw i synchronizacji legend w układach
W QGIS wprowadzono tryby synchronizacji warstw dla legend w układach wydruku, zgodnie z [QEP 253](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/253).<br />Dotychczasowe pole wyboru „Automatyczna aktualizacja” dla legend w układach zastąpiono przyjaznym dla użytkownika polem kombi z trybami wypełniania legendy, w tym:
- **Synchronizuj ze wszystkimi warstwami projektu**: Ta opcja odpowiada obecnemu działaniu pola wyboru „Automatyczna synchronizacja”. Po jej wybraniu wszystkie nowe warstwy dodane do projektu natychmiast pojawią się w legendzie, a wszelkie zmiany w tych warstwach zostaną od razu uwzględnione w legendzie.
- **Synchronizuj z widocznymi warstwami**: Ta opcja uwzględnia warstwy aktualnie widoczne na mapie powiązanej z elementem legendy (lub w głównym drzewie warstw projektu, jeśli z legendą nie powiązano żadnej mapy). Gdy ten tryb jest aktywny, każda zmiana zestawu warstw widocznych na mapie powoduje dopasowanie warstw legendy do tego zestawu. Należy pamiętać, że ten tryb różni się od dotychczasowej opcji „Pokaż tylko elementy na powiązanej mapie”, ponieważ tryb „Synchronizuj z widocznymi warstwami” w ogóle nie uwzględnia zasięgu powiązanej mapy — jeśli warstwa jest zaznaczona i widoczna na mapie, pojawi się w legendzie niezależnie od tego, czy wszystkie jej obiekty znajdują się poza widocznym zasięgiem mapy. Podobnie jak w przypadku opcji „Synchronizuj ze wszystkimi warstwami projektu”, wszelkie zmiany nazw lub innych ustawień związanych z legendą w głównym drzewie warstw projektu zostaną automatycznie przeniesione do legendy w układzie.
- **Ręczny wybór warstw**: Użytkownik może ręcznie kontrolować całą zawartość legendy, a zestaw uwzględnionych warstw nie będzie automatycznie synchronizowany. Odpowiada to obecnemu działaniu QGIS, gdy opcja „automatyczna aktualizacja” nie jest zaznaczona.

Dotychczasową operację „Aktualizuj wszystko” dla legend zastąpiono nową funkcją „Resetuj”, która przywraca konfigurację legendy z uwzględnieniem wybranego trybu.<br />W ramach tej zmiany na stronie Ustawienia - Układ dodano nowe ustawienie globalne, które pozwala użytkownikom określić domyślny tryb dla nowo tworzonych legend. Domyślnie QGIS będzie używać trybu „Synchronizuj z widocznymi warstwami”, aby użytkownikom pracującym z dużymi projektami wygodniej korzystało się z programu od razu po uruchomieniu; mogą oni jednak przywrócić poprzednie domyślne działanie, odpowiednio zmieniając to ustawienie.

<img src="images/entries/3b47cf11887bdd0717b6cef55fdcb5f7b7ac0c13.gif" class="img-responsive img-rounded" />

Tę funkcję sfinansowała duńska grupa użytkowników QGIS

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Sterowanie widocznością adnotacji siatki mapy w układzie na podstawie danych oraz dodatkowe zmienne wyrażeń dla siatek
Pozwala to sterować widocznością tekstu siatki mapy DLA KAŻDEJ ADNOTACJI Z OSOBNA, tj. wybiórczo ukrywać lub wyświetlać poszczególne adnotacje siatki. W wyrażeniu można użyć zmiennych `@grid_axis` i `@grid_number`. Wprowadzono także nowe zmienne wyrażeń, które ułatwiają m.in. wybiórcze ukrywanie pierwszych/ostatnich adnotacji siatki:
- @grid_count: Łączna liczba widocznych linii siatki dla bieżącej osi siatki.
- @grid_index: Indeks aktualnie rysowanej linii siatki (począwszy od 1 dla pierwszej linii siatki). Indeks jest określany osobno dla bieżącej osi siatki.

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dopasowywanie kształtu ramek elementów mapy do geometrii atlasu
Dodano nową funkcję przycinania ramki, która po włączeniu dopasowuje kształt ramek elementów mapy w układzie do geometrii (poligonowej) bieżącego obiektu atlasu. Umożliwia to elastyczne przycinanie i maskowanie elementów atlasu, zwłaszcza gdy kolor tła widoku mapy jest integralną częścią renderowania (np. w przypadku podkładów mapowych z kafelków wektorowych).

<img src="images/entries/6cadd40d1ebfa64b6190c75334df0340c00a4d93.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
### Funkcja: Zupełnie nowy typ wykresu — wykres kołowy
Do typów wykresów dostępnych w QGIS i jego projektancie układów dodano nowy wykres kołowy.

<img src="images/entries/ae30dae66281636965dbff50915b96b6ecbabacc.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
### Funkcja: Implementacja wykresów w układzie wydruku
Dodano nowy element wykresu w układzie, który pozwala użytkownikom korzystać z renderowania wykresów w układach wydruku i atlasu. Konfigurację wykresów określa się za pomocą rozbudowanego zestawu właściwości dostępnych w panelu właściwości i szeregu podpaneli.<br />Element wykresu tworzy wizualizacje na podstawie serii danych z wartościami X i Y, pochodzącymi z warstwy źródłowej skonfigurowanej w grupie źródła danych we właściwościach elementu. Każdą serię definiuje się za pomocą wyrażeń obliczających wartości X i Y, z możliwością filtrowania warstwy źródłowej, a każdą właściwość konfiguruje się w podpanelu. Można ustalić kolejność przeglądania obiektów warstwy źródłowej, co zostanie uwzględnione na wykresach słupkowych/liniowych.

<img src="images/entries/65b7cdfcb7c7595f007a1911e51894e3cfab80dc.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
### Funkcja: Nowa opcja atlasu ograniczająca renderowanie warstwy pokrycia do bieżącego obiektu
Dodano nową opcję atlasu ograniczającą renderowanie obiektów warstwy pokrycia wyłącznie do bieżącego obiektu. Pozwala to dynamicznie wykluczać pozostałe obiekty bez konieczności stosowania złożonych wyrażeń odwołujących się do aktywnego obiektu atlasu.

<img src="images/entries/7f1b58c91bf273f63b125dc5fe30327ae18068ed.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
### Nowość: Dodano opcję dopasowania zasięgu do warstwy w menu paska narzędzi elementu mapy
Do menu paska narzędzi map w układzie dodano nowe działanie, które pozwala użytkownikom szybko dopasować zasięg danego elementu mapy do zasięgu warstwy przestrzennej w projekcie.

<img src="images/entries/e4ba1fa83ed9a5601b434666eb8952eb270b970e" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
### Nowość: Zupełnie nowe uchwyty obrotu elementów układu
Dodano uchwyty obrotu zaznaczonych elementów układu, dzięki którym użytkownicy mogą precyzyjnie dostosować obrót elementów i dopracować swoje układy.

<img src="images/entries/eaed49778b763c98749a2d37a9e4654602911616.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało miasto Frankfurt – Stadtplanungsamt

Tę funkcję opracował [Mathieu Pellerin](https://opengis.ch)
## Wyrażenia
### Nowość: Dodano funkcję geometrii „equals”
Dodano nową funkcję geometrii `equals(geometry1, geometry2)`, która sprawdza równość dwóch geometrii (w taki sam sposób jak `overlay_equals`).

<img src="images/entries/8bd21615869e1defb47183b43aa131ecb2dbab17.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Nowość: Dodano funkcje wyrażeń do pracy z modelami magnetycznymi
Dostępne są teraz nowe wyrażenia do obsługi parametrów modeli magnetycznych, w tym::
- magnetic_declination: Zwraca deklinację pola magnetycznego w punkcie, w stopniach na wschód od północy
- magnetic_inclination: Zwraca inklinację pola magnetycznego w punkcie, w stopniach w dół od poziomu
- magnetic_declination_rate_of_change: Zwraca tempo zmian deklinacji pola magnetycznego w punkcie, w stopniach na rok
- magnetic_inclination_rate_of_change: Zwraca tempo zmian inklinacji pola magnetycznego w punkcie, w stopniach na rok

Jest to bardzo przydatne w przypadku metadanych w układach wydruku i

<img src="images/entries/54affd11032e735eee18b4ef94d8f654a8d7acf8.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Dodano funkcje extract_degrees, extract_minutes, extract_seconds
Funkcje te ułatwiają dostosowanie sposobu wyświetlania adnotacji siatki w stopniach, pozwalając łatwo wyodrębnić poszczególne składowe wartości w stopniach dziesiętnych i osobno je sformatować (np. wyświetlić stopnie pogrubioną czcionką)
- extract_degrees: Wyodrębnia całkowitą liczbę stopni z wartości w stopniach dziesiętnych. Składowe minut i sekund są pomijane. Wyodrębnione wartości stopni są obcinane w kierunku zera (nie są zaokrąglane).
- extract_minutes: Wyodrębnia całkowitą liczbę minut z wartości w stopniach dziesiętnych. Składowe stopni i sekund są pomijane. Wyodrębnione wartości minut są obcinane w kierunku zera (nie są zaokrąglane) i zawsze są dodatnie.
- Wyodrębnia liczbę sekund z częścią dziesiętną z wartości w stopniach dziesiętnych. Składowe stopni i minut są pomijane. Wyodrębniona wartość sekund jest zawsze dodatnia.

<img src="images/entries/afca4fe52738eae1b242ae2720e0bbbb97f119fe.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała organizacja [LINZ](https://www.linz.govt.nz/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Dodano funkcję unaccent opartą na unaccent z PostgreSQL
Udostępniono nową metodę unaccent, która usuwa akcenty (znaki diakrytyczne) z leksemów, np. `unaccent( "ï" )`.

<img src="images/entries/1d59428a063df21c5d83676b45e83771e56f5aca.png" class="img-responsive img-rounded" />

Tę funkcjonalność opracował [Tudor Barascu](https://github.com/tudorbarascu)
### Nowość: Dodano wyrażenie substr_count
Nowe wyrażenie `substr_count` pozwala użytkownikom w prosty sposób zliczać wystąpienia podciągu w ciągu znaków.

<img src="images/entries/09cbb9e54d4b4326ced2b4bdcf8c93736960af0a.png" class="img-responsive img-rounded" />

Tę funkcjonalność opracował [Tudor Barascu](https://github.com/tudorbarascu)
### Nowość: Dodano funkcje wyrażeń do obsługi stref czasowych
Dodano funkcje do pracy ze strefami czasowymi w wyrażeniach:
- `timezone_from_id`: Tworzy obiekt strefy czasowej na podstawie ID w postaci ciągu znaków (z bazy danych stref czasowych IANA).
- `timezone_id`: Zwraca ID obiektu strefy czasowej w postaci ciągu znaków, używając identyfikatorów z bazy danych stref czasowych IANA.
- `get_timezone`: Zwraca obiekt strefy czasowej powiązany z wartością daty i czasu.
- `convert_timezone`: Przekształca obiekt daty i czasu do innej strefy czasowej.
- `set_timezone`: Ustawia obiekt strefy czasowej powiązany z wartością daty i czasu, bez zmiany składowych daty ani czasu. Ta funkcja może służyć do zastąpienia strefy czasowej dla wartości daty i czasu.

<img src="images/entries/67fe7d4aa19caa1698e52c9d27e2dd954b809bb9.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
## Wektoryzacja
### Nowość: Narzędzie mapowe do krzywych Béziera
Dodano nowe elementy sterujące w interfejsie graficznym do digitalizacji części za pomocą krzywych NURBS, wprowadzając tryb krzywej „poly-bézier” / „freeform”, który wykorzystuje punkty kotwiczące i uchwyty do sterowania kształtem krzywej, podobnie jak w wielu narzędziach do projektowania graficznego.<br />Użytkownicy mogą kliknąć i przeciągnąć, aby dodać punkt z uchwytami, oraz zresetować uchwyty punktu za pomocą `alt+click`.

<img src="images/entries/584c6a12ea7a79081fa1fce9f86d9c7d80ecf31c.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowały [miasto Frankfurt – Stadtplanungsamt i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Loïc Bartoletti](https://github.com/lbartoletti)
### Nowość: Dodano wartości pola powierzchni i całkowitej długości/obwodu w pływających wskazaniach panelu CAD
W interfejsie narzędzi CAD do zaawansowanej digitalizacji dostępne są nowe wartości w pływających etykietach. Umożliwiają one wyświetlanie pola powierzchni i całkowitej długości/obwodu z użyciem obliczeń kartezjańskich lub elipsoidalnych, zależnie od wyboru użytkownika (należy pamiętać, że narzędzia CAD używają do digitalizacji współrzędnych kartezjańskich, co może powodować różnice między wyświetlanymi wartościami elipsoidalnymi).

<img src="images/entries/03e5d6b7b5c5ad9449f6abcb73c3dc21706b5ec5.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [duńska grupa użytkowników QGIS](https://qgis.dk/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dodanie narzędzia mapy do fazowania i zaokrąglania poligonów
Nowe narzędzie mapy do digitalizacji umożliwia użytkownikom fazowanie lub zaokrąglanie poligonów.

<img src="images/entries/58ace0c2995032999b366d0171a78857e687d3c4.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowały [miasto Frankfurt – Stadtplanungsamt i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Zarządzanie danymi
### Funkcja: Ulepszona obsługa COG przy eksporcie rastrów
Okna dialogowe eksportu i zapisu rastrów pozwalają teraz jednoznacznie określić w ustawieniach, że wynik ma zostać wyeksportowany z optymalizacją Cloud Optimized GeoTiff, a także udostępniają dodatkowe funkcje piramid specyficzne dla COG, w tym usprawnienia w zakresie:
- informowania o postępie
- obsługi błędów
- operacji generowania piramid

Należy pamiętać, że wymaga to GDAL \>= 3.13.0

<img src="images/entries/60cec0aa212eb189e7749c242ba1ca49423ca845.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [QGIS-DE - Grupa Użytkowników w Niemczech e.V.](https://qgis.de/)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Kopiowanie surowych wartości atrybutów
QGIS umożliwia teraz wyświetlanie i kopiowanie surowych (oryginalnych) wartości atrybutów zarówno w tabelach atrybutów, jak i w interfejsie wyników identyfikacji.<br />W poprzednich wersjach wartości danych były kopiowane tylko w postaci „prezentowanej”, tj. wartości wyznaczanych na podstawie ustawień regionalnych, wyrażeń lub wartości wyświetlanych (np. wartości kluczy obcych).<br />Nowa opcja „Kopiuj surową zawartość komórki”, dostępna w menu kontekstowym, kopiuje do schowka dosłowne wartości z danych źródłowych.

<img src="images/entries/cbc449f46c49440ac88d7f89a36e490d4d1deb20.png" class="img-responsive img-rounded" />

Tę funkcję sfinansował kanton Solothurn

Tę funkcję opracował [signedav](https://github.com/signedav)
### Funkcja: Możliwość zapisywania komentarzy w projektach QGIS przechowywanych w PostgreSQL
Projekty QGIS przechowywane w PostgreSQL mogą teraz zawierać komentarze z dodatkowymi informacjami, które są wyświetlane w przeglądarce w formie podpowiedzi.

<img src="images/entries/fa9f5d8b4ba7be7475799d104df2c4e96cc26f71.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Nazwane warstwy jako wyniki tymczasowe
Ta funkcja pozwala użytkownikowi nadać nazwę tymczasowej warstwie wynikowej algorytmu przetwarzania. O tym, że warstwa jest tymczasowa, informuje ikona warstwy tymczasowej (układ pamięci), wyświetlana przed nazwą warstwy zdefiniowaną przez użytkownika.

<img src="images/entries/3fec097dc50545f03ab62e3cff5688b719d23916" class="img-responsive img-rounded" />

Tę funkcję sfinansowała grupa użytkowników QGIS DK

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Możliwość zmiany nazwy warstwy w panelu warstw podczas zapisywania warstwy tymczasowej
Podczas zapisywania warstwy tymczasowej jako warstwy trwałej pod nową nazwą (z nazwą pliku inną niż nazwa w panelu warstw) wyświetlany jest pasek komunikatów. Użytkownik może na nim wybrać automatyczną zmianę nazwy w panelu warstw na nową nazwę warstwy.<br />Ten pasek komunikatów jest wyświetlany tylko wtedy, gdy warstwa jest zapisywana pod nową nazwą. Obecnie działa to tylko w przypadku niektórych typów plików (działa dla plików GeoPackage, ale nie dla plików Shapefile).

<img src="images/entries/f4d0c0c524eed26129c8c59c406018085e071220" class="img-responsive img-rounded" />

Tę funkcję sfinansowała grupa użytkowników QGIS DK

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Sugerowanie nazwy pliku podczas eksportowania warstwy lub grupy jako pliku definicji warstwy
Podczas zapisywania warstwy lub grupy warstw jako pliku definicji warstwy (.qlr) pole nazwy pliku było domyślnie puste. Teraz QGIS wypełnia je nazwą warstwy lub grupy jako sugerowaną nazwą pliku, aby ułatwić eksportowanie stylów.

Ta funkcja została opracowana przez [pgipper](https://github.com/pgipper)
## Formularze i widżety
### Funkcja: Dodanie możliwości podglądu formularza atrybutów w oknie dialogowym właściwości warstwy wektorowej
QGIS umożliwia teraz podgląd formularza atrybutów podczas jego konfigurowania w oknie dialogowym właściwości warstwy wektorowej.

<img src="images/entries/c0bb362e1f57600a820c2d185f77993abbd48318.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Udoskonalenie ponownego używania ostatniej wartości i wprowadzenie przełącznika zapamiętywania
W formularzach atrybutów QGIS usprawniono obsługę ponownego używania „ostatnio wprowadzonych” wartości. Ikona pinezki w formularzach będzie wizualnie informować użytkowników, czy wartość pola zostanie zapamiętana i ponownie użyta, a także pozwoli włączać i wyłączać jej dalsze używanie. Dodatkowe usprawnienia konfiguracji formularza pozwalają ustalać zasady ponownego używania wartości na poziomie sesji, określać ich domyślny stan (włączone/wyłączone) oraz wyłączać je dla wszystkich pól warstwy.

<img src="images/entries/b06e53bc63de8ea4643beb74c69781076b613d07.png" class="img-responsive img-rounded" />

Ta funkcja została sfinansowana przez Sfinansowane przez DB Fahrwegdienste GmbH

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
## Legenda warstwy
### Nowość: Kontrola nad uwzględnianiem warstw w automatycznych legendach układu wydruku
W zakładce legendy we właściwościach warstwy (dla warstw wektorowych, rastrowych, siatkowych i chmur punktów) dodano nowe ustawienie „Automatycznie uwzględniaj w elementach legendy układu wydruku”. Jest ono domyślnie zaznaczone. Aby wykluczyć daną warstwę z legend układu wydruku, należy je odznaczyć.<br />Dodano je również na stronie legendy dla warstw siatkowych i chmur punktów, wraz z ogólnym ustawieniem sterującym osadzonymi widżetami legendy.

<img src="images/entries/798344535f33fdaf2047bfbd3070def6d28bb6fb.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [duńska grupa użytkowników QGIS](https://qgis.dk/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Niestandardowe źródła profili wysokościowych
QGIS oferuje teraz większe możliwości interakcji z profilami wysokościowymi, w tym zmianę widoczności warstw i kolejności renderowania w powiązanych obszarach mapy oraz powiązanie drzewa warstw projektu ze źródłami wykresu profilu.<br />Funkcjonalność tę umożliwiło wprowadzenie klasy `QgsLayerTreeCustomNode`, która pozwala reprezentować obiekty aplikacji (inne niż warstwy i grupy) w drzewach warstw QGIS.

<img src="images/entries/8218225f95e403fe8e543f34b0427561371265b6.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://qgis.ch/)

Funkcję opracował [Germap](https://github.com/gacarrillor)
## Processing
### Nowość: Natywne algorytmy orientacji poligonów
Do algorytmów przetwarzania dodano nowe algorytmy **Wymuś orientację poligonów zgodnie z ruchem wskazówek zegara** (`native:forcecw`) i **Wymuś orientację poligonów przeciwnie do ruchu wskazówek zegara** (`native:forceccw`).<br />Algorytm wymuszający orientację poligonów zgodnie z ruchem wskazówek zegara odtwarza działanie istniejącej operacji „Wymuś regułę prawej ręki” i wymusza zgodność geometrii poligonów z konwencją, w której pierścień zewnętrzny jest zorientowany zgodnie z ruchem wskazówek zegara, a pierścienie wewnętrzne — przeciwnie do ruchu wskazówek zegara.<br />Algorytm wymuszający orientację poligonów przeciwnie do ruchu wskazówek zegara działa odwrotnie i wymusza zgodność geometrii poligonów z konwencją, w której pierścień zewnętrzny jest zorientowany przeciwnie do ruchu wskazówek zegara, a pierścienie wewnętrzne — zgodnie z ruchem wskazówek zegara.

<img src="images/entries/a0c4136c269a5cd474bdc29e15c26831baa8706f.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Nowość: Konfigurowanie komponentów modelu we wbudowanym panelu zamiast w modalnych oknach dialogowych
Dodano nowy panel konfiguracji, zadokowany po prawej stronie okna Projektowanie modelu narzędzi przetwarzania. Pozwala on edytować komponenty modelu bez modalnych okien dialogowych, odtwarzając sposób pracy znany z panelu Stylizacja warstw. Usprawnia to edycję modeli i zapobiega blokowaniu interakcji użytkownika z innymi elementami QGIS przez modalne okna konfiguracji modelu podczas edycji jego komponentów. Użytkownicy nadal mogą otwierać okna dialogowe, klikając dwukrotnie dany element.

<img src="images/entries/c6368e5609a680adf719ca6cd1a95739278db0d2.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Canning](https://www.canning.wa.gov.au/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dodanie algorytmów walidacji do analizy sieciowej
Dodano dwa nowe algorytmy przydatne do walidacji sieci:
- Sprawdź poprawność sieci
- Wyodrębnij punkty końcowe sieci

**Waliduj sieć**<br />Ten algorytm analizuje warstwę wektorową sieci, aby zidentyfikować błędy danych i topologii, które mogą wpływać na działanie narzędzi analizy sieciowej (takich jak najkrótsza droga). Opcjonalne kontrole obejmują:
1. Walidację pola „Kierunek” w celu sprawdzenia, czy wszystkie wartości pola kierunku w warstwie wejściowej odpowiadają skonfigurowanym wartościom dla kierunków w przód/w tył/w obu kierunkach. Błędy zostaną zgłoszone, jeśli wartość pola kierunku jest różna od NULL i nie odpowiada żadnej ze skonfigurowanych wartości.
2. Sprawdzanie odległości między węzłami. Ta kontrola identyfikuje węzły grafu sieci, które znajdują się bliżej innych węzłów, niż dopuszcza określona tolerancja odległości. Często wskazuje to na brak przyciągnięcia lub krótkie odcinki w warstwie wejściowej. Jeśli węzeł narusza ten warunek względem wielu innych węzłów, zgłoszone zostanie tylko naruszenie dotyczące najbliższego z nich.
3. Sprawdzanie odległości między węzłem a odcinkiem: Ta kontrola identyfikuje węzły, które znajdują się bliżej odcinka linii (np. krawędzi grafu), niż dopuszcza określona tolerancja odległości, ale nie są z nim połączone. Jeśli węzeł narusza ten warunek względem wielu innych krawędzi, zgłoszone zostanie tylko naruszenie dotyczące najbliższej z nich.

Ten algorytm tworzy dwie warstwy wynikowe:
1. Warstwa wynikowa zawierająca obiekty z oryginalnej warstwy sieci, które nie przeszły walidacji kierunku.
2. Warstwa wynikowa przedstawiająca lokalizacje problematycznych węzłów, z polem 'error' opisującym błąd. Jest to warstwa liniowa, której obiekty łączą problematyczny węzeł z węzłem lub segmentem, który nie przeszedł kontroli tolerancji.

**Wyodrębnij punkty końcowe sieci**<br />Ten algorytm wyodrębnia punkty końcowe (węzły) z liniowej warstwy sieci. Do identyfikacji punktów końcowych dostępne są dwie definicje:
1. Węzły z wyłącznie wchodzącymi lub wyłącznie wychodzącymi krawędziami: Identyfikuje węzły będące 'źródłami' lub 'ujściami' na podstawie kierunku przepływu. Są to węzły, w których przepływ może się rozpoczynać (tylko krawędzie wychodzące) lub kończyć (tylko krawędzie wchodzące).
2. Węzły połączone z jedną krawędzią: Identyfikuje topologiczne 'ślepe zakończenia' lub 'wiszące węzły', niezależnie od kierunku. Sprawdza, czy węzeł jest połączony tylko z jednym innym, odrębnym węzłem.

<img src="images/entries/a26779141bcb3e43adeea67400b4666419f3a17f.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Canning](https://www.canning.wa.gov.au/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dodano algorytm wygładzania rastra z zachowaniem form terenu
Jest to przeniesiony z narzędzia Whitebox odpowiednik algorytmu, implementujący metodę opisaną w publikacji Lindsay, John et al (2019): LiDAR DEM Smoothing and the Preservation of Drainage Features.<br />Skutecznie usuwa szorstkość powierzchni z NMT) bez znaczącego zmieniania wyraźnych form terenu, takich jak załamania stoków, brzegi strumieni czy skarpy teras.<br />Dzięki temu przewyższa standardowe filtry dolnoprzepustowe (np. uśredniający, medianowy, Gaussa) lub przepróbkowanie, które często rozmywają wyraźne formy topograficzne.<br />Algorytm działa w trzech krokach:
1. Obliczanie wektorów normalnych 3D do powierzchni dla każdej komórki siatki.
2. Wygładzanie pola wektorów normalnych za pomocą filtra, który przypisuje większą wagę sąsiadom o podobnych wektorach normalnych do powierzchni (zachowując krawędzie).
3. Iteracyjne aktualizowanie wysokości w NMT w celu dopasowania ich do wygładzonego pola wektorów normalnych.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dodano natywny algorytm rozmycia Gaussa dla rastrów
Umożliwia zastosowanie rozmycia Gaussa do warstwy rastrowej

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Dodanie natywnego algorytmu krzywizny całkowitej z biblioteki analizy terenu
Dodano algorytm Krzywizna całkowita do narzędzi przetwarzania. Filtr krzywizny całkowitej od lat istniał w bibliotece analizy terenu, ale nigdy nie był dostępny w graficznym interfejsie użytkownika. Teraz jest dostępny w środowisku przetwarzania obok istniejących filtrów analizy terenu.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Udostępnienie ustawień NODATA i tworzenia rastrów wynikowych w narzędziach analizy terenu
Udostępniono ustawienia wyjściowej wartości NODATA i tworzenia rastrów w natywnych narzędziach rastrowej analizy terenu (nachylenie, ekspozycja, cieniowanie, wskaźnik nieregularności terenu).

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dodanie algorytmu przetwarzania GDAL Opis zestawu danych
Nowy algorytm Opis danych umożliwia automatyczne pozyskiwanie metadanych za pomocą GDAL.<br />Algorytm wymaga GDAL \>= 3.13.0, ponieważ korzysta z nowych możliwości [gdal dataset identify](https://gdal.org/en/stable/programs/gdal_dataset_identify.html).

<img src="images/entries/76dfc1189b899bedaa208692766fc765ccb76175.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [QGIS-DE - Grupa Użytkowników w Niemczech e.V.](https://qgis.de/)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Dodanie możliwości określenia formatu rastrów wynikowych w algorytmach przetwarzania
Ta funkcja umożliwia określenie formatu wyjściowego rastrów za pomocą flag konfiguracyjnych GDAL, przede wszystkim w celu wymuszenia zapisu w formacie Cloud Optimized GeoTiff.<br />W poprzednich wersjach format wyjściowy był ustalany na podstawie rozszerzenia pliku, co nie działa w przypadku COG, ponieważ zarówno sterownik GDAL GTiff, jak i COG używają rozszerzenia `.tif/.tiff`. Użytkownicy mogą teraz jawnie podać `-of COG`, aby wymusić eksport w formacie COG.

Tę funkcję sfinansowała [QGIS-DE - Grupa Użytkowników w Niemczech e.V.](https://qgis.de/)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Wyświetlanie liczby obiektów przepływających przez model w narzędziu Projektowanie modelu
Dodano od dawna oczekiwaną możliwość wyświetlania liczby obiektów przepływających przez model. Liczba obiektów jest wyświetlana przy połączeniach wejściowych i wyjściowych między algorytmami i dotyczy tylko warstw wektorowych. Wyświetlanie liczby obiektów można wyłączyć za pomocą opcji „Pokaż liczbę obiektów” w menu Widok.<br />Uwaga: Aby można było wyświetlić liczbę obiektów, model musi zostać najpierw uruchomiony co najmniej raz.

<img src="images/entries/468164c721e2407abaf86e0629d35377741dc2a6.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)
### Funkcja: obsługa parametru max-triangle-edge-length w algorytmie PDAL Eksportuj do rastra (TIN)
Do algorytmu PDAL Eksportuj do rastra (TIN) dodano obsługę parametru max-triangle-edge-length, co pozwala pomijać trójkąty, których długość krawędzi przekracza określony próg.<br />Ta funkcja wymaga PDAL \>= 2.6.0 i wrench \>=1.2.2.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: aktualizacja narzędzia Projektowanie modelu
W narzędziu Projektowanie modelu w QGIS znacznie zmieniono sposób obsługi wartości wejściowych i wyjściowych między węzłami, aby prezentować je wizualnie w znacznie bardziej czytelny sposób.<br />Poszczególne parametry konfiguracji węzłów są teraz widoczne, a połączenia wartości z narzędzi i zmiennych są doprowadzane do węzłów przy konkretnych parametrach, które służą odpowiednio jako wejścia i wyjścia.<br />Wartości parametrów są oznaczone kolorami według typu danych (zarówno ogólnych typów danych, takich jak liczba całkowita i ciąg znaków, jak i złożonych typów charakterystycznych dla QGIS, takich jak warstwy wektorowe i rastrowe), co ułatwia wizualną identyfikację i śledzenie operacji na danych w miarę ich przepływu przez model.

<img src="images/entries/92bf8916e1ddc8d0e44b31f130d2029ac93b438f.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [Géo2France](https://www.geo2france.fr/portal/public/overview)

Tę funkcję opracował [Jonathan Lurie](https://github.com/jonathanlurie)
### Funkcja: możliwość transformacji współrzędnych Z w algorytmie Zmień odwzorowanie warstwy
Do algorytmu *Zmień odwzorowanie warstwy* dodano opcjonalny parametr logiczny umożliwiający transformację współrzędnych Z.

<img src="images/entries/b93161af43e09fc6189680f8f8b323b86555d499.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: dodanie algorytmu tworzącego pliki GeoTIFF zoptymalizowane do pracy w chmurze na podstawie danych z katalogu źródłowego
Dodano nowy algorytm tworzenia plików Cloud Optimized GeoTIFF, który umożliwia tworzenie plików COG z zestawu wejściowych plików rastrowych umieszczonych w wydzielonym katalogu i wykorzystuje GDAL do ich zbiorczej konwersji.

<img src="images/entries/7a822b6086fbf156b8f3528499f78a5d83eb7b29.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Dodanie algorytmu przetwarzania SFCGAL do wyznaczania przybliżonej osi medialnej
Dodano nowy algorytm przetwarzania do wyznaczania przybliżonej osi medialnej, oparty na nowo zintegrowanym silniku SFCGAL.<br />Algorytm Przybliżona oś medialna generuje uproszczony szkielet kształtu przez przybliżenie jego osi medialnej. Na wyjściu powstaje zbiór linii biegnących wzdłuż centralnej struktury kształtu. Wynikiem jest stabilny układ cienkich krzywych, które odwzorowują zasadniczą topologię z pominięciem szumu. Algorytm ignoruje wymiar Z. Jeśli geometria jest trójwymiarowa (3D), przybliżona oś medialna zostanie obliczona na podstawie jej rzutu 2D.

<img src="images/entries/0804299923000a846f55b0b8fb0b50e19e3893d5.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Ustawienia skali i rozdzielczości przy wyodrębnianiu danych z WMS
QGIS umożliwia teraz algorytmom wyodrębniania rastrów pracę z danymi WMS pobieranymi w określonej skali, dzięki czemu renderowanie zależne od skali (symbolizacja/etykietowanie) zostaje zachowane w rastrze wyjściowym.<br />Ulepszone algorytmy to `Clip raster by extent` i `Clip raster by mask layer`.<br />Dla warstw WMS używanych jako źródło w tych algorytmach dostępny jest nowy panel ustawień zaawansowanych, który umożliwia określenie:
- **Skala odniesienia**: Skala, w której raster WMS ma być pobierany/renderowany.
- **Rozdzielczość usługi**: Rozdzielczość (w DPI) używana przez serwer do renderowania rastra WMS (domyślnie 96 dpi).<br />Zmiany te były możliwe dzięki wprowadzeniu klas `QgsProcessingRasterLayerDefinition` i `QgsWmsUtils`.

<img src="images/entries/532bbcaddf65f8d815ecdddd48ed71b067cdb855.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Germap](https://opengis.ch)
### Funkcja: Dodanie parametru warstwy wyjściowej ze zduplikowanymi obiektami do algorytmu Usuń zduplikowane geometrie
Ta funkcja rozszerza algorytm przetwarzania „Usuń zduplikowane geometrie”, umożliwiając wyodrębnienie zidentyfikowanych, usuwanych duplikatów obiektów i zapisanie ich w odrębnym pliku do dalszej analizy.

<img src="images/entries/85ee1e8469a32c107d2bfc08ec468915399689a7.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Nowość: Dodano algorytmy filtrowania części według długości/powierzchni
Nowe algorytmy „Usuń części według długości” i „Usuń części według powierzchni” odfiltrowują części geometrii z warstwy wektorowej, porównując ich powierzchnię lub długość z parametrem minimalnego rozmiaru.<br />Jeśli geometria wejściowa jest wieloczęściowa, części będą filtrowane według ich indywidualnych rozmiarów. Jeśli żadna z części nie osiąga wymaganego minimalnego rozmiaru, obiekt zostanie pominięty i nie znajdzie się w warstwie wyjściowej. Jeśli geometria wejściowa jest jednoczęściowa, a jej rozmiar jest mniejszy od wymaganego, obiekt zostanie pominięty i nie znajdzie się w warstwie wyjściowej. Atrybuty nie są modyfikowane.

<img src="images/entries/a3a539941a16aa0765fd05436e4e7228e3864553.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Dodano opcjonalny docelowy układ współrzędnych w algorytmie „Pakietuj warstwy”
Umożliwia transformację warstw do wskazanego wyjściowego układu współrzędnych, jeśli został ustawiony.

Tę funkcję sfinansowała firma [North Road](https://north-road.com/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Nowość: Algorytm „Pakietuj warstwy” - eksport tylko obiektów przecinających podany zasięg
Do algorytmu „Pakietuj warstwy” dodano opcjonalny parametr `Extent`, który pozwala użytkownikom eksportować ze wszystkich wybranych warstw tylko obiekty przecinające podany zasięg. Jeśli żaden z obiektów danej wybranej warstwy nie przecina podanego zasięgu, warstwa i tak zostanie utworzona w wyjściowym pliku GeoPackage, ale będzie pusta.

<img src="images/entries/33644c3a135003c6e8df79e9eda8878004b6ea28" class="img-responsive img-rounded" />

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Funkcję opracował [Germap](https://github.com/gacarrillor)
### Nowość: Nieograniczony rozmiar obszaru roboczego modelu w narzędziu „Projektowanie modelu”
W poprzednich wersjach narzędzia „Projektowanie modelu” w QGIS obszar roboczy miał stały rozmiar 4000 x 4000, a tworzenie nowych modeli rozpoczynało się w jego lewym górnym rogu, co mogło powodować frustrację, gdy elementy wychodziły poza jego granice. Kreator modeli QGIS będzie teraz dynamicznie zarządzać obszarem przewijania, zapewniając znacznie płynniejszą pracę.

<img src="images/entries/6347778c8c50b9fa330e4985d19b980c2c8b676f.png" class="img-responsive img-rounded" />

Tę funkcję sfinansował region Hauts-de-France

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)
## Opcje projektu i programu
### Funkcja: Automatyczne odświeżanie OAuth2
QGIS zawiera teraz mechanizm automatycznego odświeżania połączeń OAuth2.<br />Czyszczenie pamięci podręcznej w celu zatrzymania automatycznego odświeżania jest uruchamiane okresowo oraz po usunięciu warstwy z projektu. Jest to wymagane, aby uniknąć niepotrzebnego, niekończącego się odświeżania nieużywanych tokenów.

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
### Funkcja: Usprawnienie mechanizmu zaufania do projektu w zakresie osadzonego kodu
QGIS zawiera teraz mechanizm „zaufania” na poziomie projektu, który zezwala na wykonywanie kodu Pythona osadzonego w projektach lub je blokuje. Wdrożono go zgodnie z [propozycją QEP dotyczącą zaufanych projektów i katalogów](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-336-trusted-projects-and-folders.md).<br />Zgodnie z ustaleniami zawartymi w QEP mechanizm obejmuje następujące typy osadzonego kodu:
- makra;
- funkcje wyrażeń;
- akcje; oraz
- kod inicjalizujący formularz atrybutów

Daje to użytkownikom możliwość szczegółowego określania uprawnień do wykonywania kodu na poziomie projektu zamiast korzystania z ustawień globalnych ograniczonych jedynie konfiguracją profilu użytkownika.<br />QGIS udostępni użytkownikom okno dialogowe zaufania do projektu, zawierające ogólne informacje o funkcjach, na które mogą zezwolić, oraz podgląd odpowiedniego kodu. Dostępne są ustawienia globalne pozwalające zezwalać na wykonywanie funkcji lub je blokować na poziomie projektów i ścieżek.

<img src="images/entries/8325ef4b8268626c5af3c9699370dbeb6faedcd4.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Menedżer przekrojów wysokościowych
QGIS łączy teraz obsługę przekrojów wysokościowych w aplikacji z nowym menedżerem przekrojów wysokościowych na poziomie projektu. Przekroje wysokościowe zapisane w projekcie można teraz ponownie otwierać po otwarciu projektu, a zmiany wprowadzone w przekroju będą zapisywane w projekcie.<br />Dostępne jest również w pełni funkcjonalne okno dialogowe menedżera przekrojów wysokościowych, które pozwala wyświetlać przekroje wysokościowe, zmieniać ich nazwy i usuwać je z projektu.

Tę funkcję sfinansował [Erftverband](https://www.erftverband.eu/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Obsługa lokalizacji metadanych projektu i warstw
Do systemu tłumaczenia projektów QGIS dodano obsługę tłumaczenia niektórych kluczowych wartości metadanych projektu i warstw. To ulepszenie zapewnia możliwość wykorzystania odpowiednich wartości metadanych w tłumaczeniu projektu na potrzeby elementów układu, takich jak etykiety, ozdobniki obszaru mapy itp.<br />*Prace te są finansowane w ramach trwających działań na rzecz dodania do QField obsługi zlokalizowanych/przetłumaczonych projektów*

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)
### Funkcja: Dodanie ustawienia projektu włączającego tryb odpowiedzi HTML GetFeatureInfo zawierającej wyłącznie podpowiedź mapy
Dodano nowe ustawienie projektu dla QGIS Server, które włącza tryb odpowiedzi HTML GetFeatureInfo zawierającej wyłącznie podpowiedź mapy.<br />[Pozwala to QGIS Server używać parametru WMS specyficznego dla dostawcy](https://docs.qgis.org/3.40/en/docs/server_manual/services/wms.html#with-maptip) `WITH_MAPTIP=HTML_FI_ONLY_MAPTIP` i zwracać wyłącznie podpowiedź mapy w odpowiedzi HTML GetFeatureInfo.

<img src="images/entries/5cefab81d09c5bf0e1b757238d74940a2c9d9c55" class="img-responsive img-rounded" />

Tę funkcję opracował [Björn Hinkeldey](https://github.com/pathmapper)
## Wykresy profili
### Funkcja: Dodanie opcji synchronizacji warstw profilu wysokościowego z warstwami projektu
Nowa opcja jest dostępna w menu ustawień profilu wysokościowego jako „Synchronizuj warstwy z projektem”. Domyślnie jest niezaznaczona, ale po jej zaznaczeniu warstwy profilu wysokościowego będą zawsze dokładnie odpowiadać strukturze warstw głównego widoku mapy projektu, łącznie z grupami i kolejnością warstw.<br />W profilu wysokościowym nie można tworzyć grup. Wszelkie zmiany w drzewie warstw głównego projektu zostaną natychmiast odzwierciedlone w układzie warstw profilu wysokościowego.

Tę funkcję sfinansowała firma [Lutra](https://www.lutraconsulting.co.uk/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
### Funkcja: Renderowanie chmury punktów jako ciągłej linii wysokości
Wykresy profili w QGIS umożliwiają teraz wyświetlanie profilu wysokościowego warstwy chmury punktów jako ciągłej linii wysokości zamiast pojedynczych punktów, co pozwala renderować chmury punktów podobnie jak warstwy wektorowe lub rastrowe. Użytkownicy mogą dostosować ustawienie tolerancji, aby poprawić wyniki, gdy w widoku znajduje się zbyt mało punktów, bez triangulacji całej warstwy

<img src="images/entries/ab52589956629cc34cb09bef22e63478a65a96bf.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [Duńska Agencja Danych Klimatycznych](https://www.klimadatastyrelsen.dk/)

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Funkcja: Wyświetlanie stosunku skali odległości do skali wysokości w menu ustawień profilu
Dodano nowy widżet wyświetlający bieżący stosunek skali odległości do skali wysokości na wykresach profili wysokościowych. Widżet pozwala również ustawić określony stosunek skal. Jeśli dla wykresu włączono opcję „zablokuj”, podczas powiększania i nawigacji po wykresie będzie używany ten stosunek skal zamiast domyślnego stosunku 1:1.

<img src="images/entries/a4300b20ef89e4ad71f70a114af7438e4eff9cfb" class="img-responsive img-rounded" />

Tę funkcję sfinansował [Erftverband](https://www.erftverband.eu/)

Tę funkcję opracowała firma [North Road](https://north-road.com/)
## Przeglądarka
### Funkcja: Przenoszenie wielu tabel w bazie danych do innego schematu
Umożliwiono jednoczesne przenoszenie wielu tabel do wskazanego schematu.

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Komentarz do tabeli DB w przeglądarce
Przeglądarka QGIS umożliwia teraz bezpośrednią edycję **komentarza do tabeli** w bazach danych, które obsługują tę funkcję.

<img src="images/entries/84b05ee5021e434fc16c6bc60bb1695584de7ecb.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Dodanie opcji tworzenia lub usuwania indeksu przestrzennego do menu Zarządzaj w przeglądarce
Dodano nową opcję menu kontekstowego umożliwiającą **tworzenie** lub **usuwanie** indeksów przestrzennych u dostawców danych, którzy obsługują tę funkcję.

<img src="images/entries/797d36c2dd01a3e0120c3835d360861033d5b516.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
## Źródła danych
### Funkcja: Dodanie obsługi GML jako formatu obiektów dla OAPIF
Konfiguracja źródła OGC API for Features obejmuje teraz obsługę danych wyjściowych w formacie GML. Użytkownicy mogą wybrać ten format w polu kombi w oknie dialogowym „Modyfikuj połączenie WFS”, jeśli serwer udostępnia go jako format obiektów.<br />Obsługiwanych jest kilka scenariuszy:
- Dostęp do źródeł jest możliwy zarówno wtedy, gdy schemat XML jest dostępny (poprzez link rel=describedby), jak i wtedy, gdy go nie ma. Podobnie jak w przypadku WFS, schemat XML można analizować za pomocą prostego parsera schematów QGIS lub parsera GDAL GMLAS, zależnie od wybranego „Trybu obiektów”.
- Obiekty można pobierać zarówno wtedy, gdy dostępny jest link do pobierania zbiorczego (udostępniany poprzez link rel=enclosure), jak i wtedy, gdy go nie ma

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Umożliwienie użytkownikom OAPIF wyboru formatu innego niż GeoJSON do pobierania obiektów
Usługi obiektowe udostępniane przez źródła OGC API for Features, które uwzględniają parametr `outputFormat` w identyfikatorach URI połączeń, powinny obsługiwać dodatkowe formaty wyjściowe pobieranych obiektów (np. FlatGeoBuf, GeoJSON itp.). Pozwala to użytkownikom wybierać formaty pobierania obiektów inne niż GeoJSON ze źródeł, które je obsługują, aby poprawić wydajność, zgodność lub rozszerzalność zgodnie ze swoimi potrzebami.<br />W oknie dialogowym połączenia z usługą użytkownicy mogą wybrać preferowany format wyjściowy za pomocą nowego pola kombi. Ponadto nowe ustawienie globalne „lastFeatureFormatEncoding” pozwala używać wcześniej zdefiniowanej wartości jako domyślnej dla nowych połączeń.

<img src="images/entries/3f0add13c921416314030ca3f9ff12118dd288b2.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [QGIS-DE - Grupa Użytkowników w Niemczech e.V.](https://qgis.de/)

Tę funkcję opracował [Even Rouault](https://github.com/rouault)
### Funkcja: Możliwość aktualizacji i usuwania domen pól w GPKG
Nowe pozycje menu umożliwiają użytkownikom aktualizację i usuwanie domen pól w źródłach danych GPKG. Wymaga GDAL \>= 3.12

<img src="images/entries/3e5c8b252b192ecd9022ac7a0a638307c46bc52f.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Zapisywanie i importowanie projektów QGIS do PostgreSQL za pomocą panelu Przeglądarka
QGIS obsługuje teraz natywnie zapisywanie bieżącego projektu QGIS w bazie danych PostgreSQL, a także importowanie projektów QGIS z katalogu do bazy danych PostgreSQL.<br />Dodano dwie nowe pozycje menu dla połączeń PostgreSQL:
- Jedna służy do zapisywania aktualnie otwartego projektu QGIS bezpośrednio w schemacie.
- Druga pozycja umożliwia wsadowy import projektów QGIS do schematu. Nazwy projektów są sprawdzane pod kątem konfliktów nazw, a jeśli nazwa projektu już istnieje w schemacie, dodawane są przyrostki o automatycznie zwiększanych wartościach (np. `_1`, `_2` itd.).

<img src="images/entries/b139e1711b8d62c9064db1df0e8bce5b242cea96.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Dodanie informacji we właściwościach warstwy dla dostawcy PostgreSQL
QGIS udostępnia dodatkowe informacje we **Właściwościach warstwy** dla warstw PostgreSQL, w tym:
- Uprawnienia użytkownika do tabeli
- Szacunkowa liczba wierszy
- Informacje o indeksach przestrzennych

<img src="images/entries/37e33067b2665adbfd5202b1825df30a71b1ce37.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Dodanie metody uwierzytelniania dla Planetary Computer
Udostępniono nową metodę uwierzytelniania do korzystania z katalogu STAC Microsoft Planetary Computer. Planetary Computer wymaga użycia tokenów podpisu SAS do uzyskania dostępu do danych większości zasobów. Obsługę tę zaimplementowano w starej wtyczce STAC, ale brakowało jej w implementacji STAC w rdzeniu QGIS.<br />Nowa metoda uwierzytelniania ma dwa tryby:
- Pierwszy jest przeznaczony dla otwartej wersji Planetary Computer i realizuje podpisywanie zasobów przy użyciu SAS
- Drugi jest przeznaczony dla Planetary Computer Pro GeoCatalogs, gdzie oprócz podpisywania zasobów przy użyciu SAS wymagane jest również uwierzytelnianie OAuth2<br />Nowej metody uwierzytelniania można używać w połączeniach STAC lub stosować ją bezpośrednio do poszczególnych warstw GDAL lub chmur punktów, których źródło danych znajduje się w Planetary Computer. Gdy warstwa jest dodawana z katalogu STAC lub bezpośrednio za pomocą menedżera źródeł danych, do jej URI dołączany jest `authcfg`, dzięki czemu QGIS będzie używać tej konfiguracji do żądań sieciowych. Dodano również kodowanie i dekodowanie authcfg dla warstw chmur punktów.

<img src="images/entries/0ed79ce1c54933c720853f364cdd505ea4292261.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Microsoft

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Funkcja: Wersjonowanie projektów QGIS w PostgreSQL
Dla projektów QGIS zapisywanych bezpośrednio w PostgreSQL można włączyć automatyczną kontrolę wersji, która umożliwia użytkownikom zapisywanie, wczytywanie, edytowanie i przywracanie historycznych kopii projektu. Proces ten jest w większości obsługiwany przez funkcję i wyzwalacz w bazie danych PostgreSQL. Udostępniono też wiele nowych pozycji menu i okien dialogowych, aby umożliwić użytkownikom szczegółową kontrolę nad procesem zarządzania wersjami.

<img src="images/entries/e6362175a8d1662e590efecd2b1e48f62ec79c51.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha](https://github.com/JanCaha)
### Funkcja: Zapisywanie dostępnych formatów obrazu i formatu domyślnego dla połączeń
Zapisuje w ustawieniach preferowany format dla połączenia WMS.

Umożliwia wykrywanie formatów faktycznie zgłaszanych przez serwer i zapisuje je w ustawieniach do późniejszego użycia.

<img src="images/entries/9736fdc6bcb34c3bbdf6d85cf3d9eaa567176313.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [QGIS-DE - Grupa Użytkowników w Niemczech e.V.](https://qgis.de/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Funkcja: Próba ponownego wczytania nieprawidłowych warstw projektu
W QGIS Server istnieje opcja pomijania nieprawidłowych warstw; jednak warstwy uznane za nieprawidłowe mogą stać się dostępne później, na przykład po przywróceniu działania usługi sieciowej po awarii (serwera WWW, bazy danych itp.).<br />Dlatego QGIS Server ma nową opcję `QGIS_SERVER_RETRY_BAD_LAYERS`. Jeśli ta opcja ma wartość true, serwer przy każdym żądaniu sprawdza, czy nieprawidłowe warstwy są ponownie dostępne. Jeśli warstwa jest dostępna, zostaje oznaczona jako prawidłowa i będzie używana przez serwer.

Tę funkcję sfinansowało Stadtwerke München (SWM)

Tę funkcję opracował [mhugent](https://github.com/mhugent)
### Funkcja: Implementacja GetFeatureInfo dla warstw siatki
QGIS Server udziela teraz odpowiedzi na żądania GetFeatureInfo dla warstw siatki.

<img src="images/entries/fd8d94bd934381d9c5670b78bba29159ddcfcf93.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Jorge Gustavo Rocha](https://github.com/jgrocha)
### Funkcja: Opcja konfiguracji głównej ścieżki URL OAPIF
Umożliw konfigurowanie głównej ścieżki usługi OAPIF za pomocą nowego ustawienia serwera<br />QGIS_SERVER_API_WFS3_ROOT_PATH

Zmień wartość domyślną z „/wfs3” na „/ogcapi”.

Tę funkcję sfinansowała [QGIS-DE - Grupa Użytkowników w Niemczech e.V.](https://qgis.de/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)
## Programowalność
### Funkcja: Dodanie obsługi area3D do QgsGeometry
Klasę QgsGeometry rozszerzono o `area3D`, czyli pole powierzchni geometrii w trzech wymiarach.
- Dla punktu lub linii jest ono zawsze równe 0.
- Dla poligonu jest ono równe polu powierzchni 3D pierścienia zewnętrznego pomniejszonemu o pole powierzchni 3D pierścieni wewnętrznych.
- Dla powierzchni wielościennej i TIN jest ono równe sumie pól powierzchni 3D wszystkich ich płatów.
- Dla GeometryCollection jest ono równe sumie pól powierzchni 3D wszystkich geometrii w tej kolekcji.

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Dodanie obsługi punktów 3D w metodzie pointsAreCollinear klasy QgsGeometryutils
Poprzednie wersje metody `QgsGeometryUtilsBase::pointsAreCollinear` działały tylko dla punktów 2D; teraz rozszerzono ją o obsługę punktów 2D i 3D i wywołuje ona odpowiednią funkcję `QgsGeometryUtilsBase`. Wprowadzono również nową metodę `QgsGeometryUtilsBase::points3DAreCollinear`, która działa dla punktów 3D.

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)
### Funkcja: Implementacja QgsVectorLayer.as_geopandas()
API PyQgis udostępnia teraz metodę natywnej konwersji obiektów QgsVectorLayer na ramki danych Geopandas wraz z atrybutami. Wymaga to biblioteki GeoPandas jako zależności w środowisku QGIS.

<img src="images/entries/cf6f4588f8da7d899a519e10117847b68fcbe292.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Till Frankenbach](https://github.com/merydian)
### Funkcja: Udostępnienie narzędzi mapy 3D w API PyQgis
Użytkownicy mogą teraz tworzyć własne narzędzia mapy do interakcji z widokiem mapy 3D, korzystając z klasy bazowej `Qgs3DMapTool`.

Tę funkcję sfinansowała firma [SIGNON Deutschland GmbH](https://signon-group.com/en)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Udostępnienie trybu przekroju widoku mapy 3D w API PyQgis
Funkcjonalność *narzędzia przekroju* 3D jest teraz dostępna w API PyQgis. Można teraz łatwo tworzyć cztery płaszczyzny przycinania i stosować je w widoku mapy 3D, korzystając z Pythona i współrzędnych mapy w widoku 3D.

Tę funkcję sfinansowała firma [SIGNON Deutschland GmbH](https://signon-group.com/en)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: Refaktoryzacja rzutowania promieni i udostępnienie go w API PyQgis
Usunięto powieloną klasę `Ray3D` na rzecz `QgsRay3D`, do której dodano odpowiednie brakujące metody. Udostępnienie `Qgs3DMapCanvas::castRay()` w API PyQgis umożliwi wtyczkom napisanym w Pythonie rzutowanie promieni w widokach mapy 3D i zarządzanie uzyskanymi trafieniami.

Tę funkcję sfinansowała firma [SIGNON Deutschland GmbH](https://signon-group.com/en)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)
### Funkcja: TemplatedLineSymbolLayer umożliwia implementację pustych obszarów
API QGIS rozszerzono o obsługę implementacji operacji na pustych obszarach zgodnie z [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345).

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)
### Funkcja: Przeniesienie algorytmu odległości do huba do C++
Algorytm przetwarzania „Odległość do huba” przeniesiono z Pythona do C++.<br />Zastępuje on algorytmy „Odległość do najbliższego huba (punkty)” i „Odległość do najbliższego huba (linia do huba)”, ponieważ oferuje dwa opcjonalne wyniki odpowiadające wynikom tych dwóch algorytmów. Pierwotne algorytmy oznaczono jako niezalecane.

Tę funkcję opracował [Alexander Bruy](https://github.com/alexbruy)
### Funkcja: Dodanie obsługi biblioteki SFCGAL
Do QGIS dodano natywną obsługę SFCGAL, biblioteki do zaawansowanych obliczeń geometrycznych, zgodnie z [QEP \#340](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/340).<br />Funkcja ta dodaje do API QGIS dwie główne klasy:
- QgsSfcgalEngine: Udostępnia QGIS interfejs API biblioteki SFCGAL dla języka C. Dodaje również zarządzanie pamięcią i obsługę błędów.
- QgsSfcgalGeometry: Przechowuje uchwyt do reprezentacji geometrii SFCGAL, aby ograniczyć konwersje geometrii między QGIS a SFCGAL<br />Opracowano przy wsparciu:
- CEA/DAM
- CP4SC/France Relance/Unia Europejska
- Miasto Frankfurt nad Menem
- Oslandia
- OPENGIS.ch

Tę funkcję sfinansowało [miasto Frankfurt – Urząd Planowania Przestrzennego](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Tę funkcję opracował [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server nie renderuje VRT w żądaniach WMS | [\#64733](https://github.com/qgis/QGIS/issues/64733) | To nie błąd: lokalny problem z konfiguracją środowiska |  |
| QGIS Server ignoruje nadpisanie parametru MAP, gdy ustawiona jest zmienna QGIS_PROJECT_FILE | [\#64723](https://github.com/qgis/QGIS/issues/64723) | Nie zostanie naprawione (to nie błąd) |  |
| Serwer: aplikacja internetowa strony startowej działa tylko po skompilowaniu z obsługą serwerowych wtyczek Pythona | [\#64556](https://github.com/qgis/QGIS/issues/64556) | [PR \#64763](https://github.com/qgis/QGIS/pull/64763) | Nie |
| Kalkulator rastra nie działa przy włączonym przyspieszeniu OpenCL | [\#64574](https://github.com/qgis/QGIS/issues/64574) | [PR \#64779](https://github.com/qgis/QGIS/pull/64779) | Nie |
| Moduł cieniujący pojedynczego kanału w skali szarości powinien tworzyć wartości 32-bitowe, a nie tylko 16-bitowe | [\#64560](https://github.com/qgis/QGIS/issues/64560) | Nie zostanie naprawione (to nie błąd) |  |
| Wyciek pamięci w dostawcy rastrów wirtualnych - pamięć nie jest zwalniana aż do zamknięcia QGIS | [\#64559](https://github.com/qgis/QGIS/issues/64559) | [PR \#64785](https://github.com/qgis/QGIS/pull/64785) | Do zrobienia |
| \[gdal\] Traktuj kanały maski jako zwykły kanał alfa | [\#64642](https://github.com/qgis/QGIS/issues/64642) | [PR \#64795](https://github.com/qgis/QGIS/pull/64795) |  |
| Tabela atrybutów rastra dla S-102 nie wyświetla się poprawnie | [\#64797](https://github.com/qgis/QGIS/issues/64797) | [PR \#64811](https://github.com/qgis/QGIS/pull/64811) | Do zrobienia |
| Właściwości oparte na danych warstwy symbolu strzałki nie korzystają z wartości domyślnych dla NULL |  | [PR \#64680](https://github.com/qgis/QGIS/pull/64680), [PR \#64828](https://github.com/qgis/QGIS/pull/64828) |  |
| Opcja "Użyj ponownie ostatnio wprowadzonej wartości" nie jest stosowana podczas korzystania z PyQGIS | [\#64655](https://github.com/qgis/QGIS/issues/64655) | Nie zostanie naprawione (to nie błąd) |  |
| Dostawca danych SpatiaLite zwraca nieprawidłowy schemat widoków (przechowuje w pamięci podręcznej kolumny bazowych złączonych tabel zamiast definicji widoku) | [\#64742](https://github.com/qgis/QGIS/issues/64742) | [PR \#64902](https://github.com/qgis/QGIS/pull/64902) | Do zrobienia |
| Po odświeżeniu widoku mapy wartości Min / Max i zakresy kolorów są niespójne dla rastra lokalnego i tego samego rastra w postgres | [\#64917](https://github.com/qgis/QGIS/issues/64917) | [PR \#64953](https://github.com/qgis/QGIS/pull/64953) | [PR \#64998](https://github.com/qgis/QGIS/pull/64998) |
| Kanały są czyszczone po nieudanej próbie utworzenia tabeli atrybutów, co powoduje problemy z renderowaniem i awarie | [\#65040](https://github.com/qgis/QGIS/issues/65040) | [PR \#65052](https://github.com/qgis/QGIS/pull/65052) |  |
| \[ogr\]\[gpkg\] Napraw nieprawidłową liczbę wierszy przy zastosowaniu filtra atrybutów | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#65097](https://github.com/qgis/QGIS/pull/65097) | Nie |
| \[ogr\] Dodaj OGR_L_GetAttributeFilter | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#14005](https://github.com/OSGeo/gdal/pull/14005) | N/A |
| wizualizacja rastra GDAL z wartościami skali i przesunięcia kanału spowoduje dodanie do rastra bardzo dużych histogramów | [\#59461](https://github.com/qgis/QGIS/issues/59461) | [PR \#63294](https://github.com/qgis/QGIS/pull/63294) |  |
| Renderowanie rastrów PostGIS ignoruje ustawienie wartości NoData dla przezroczystości | [\#63171](https://github.com/qgis/QGIS/issues/63171) | [PR \#63258](https://github.com/qgis/QGIS/pull/63258) | Tak |
| Dodaj dodatkowe wpisy QStringLiteral do narzędzi pomocniczych SQLite | [\#50553](https://github.com/qgis/QGIS/issues/50553) | [PR \#63105](https://github.com/qgis/QGIS/pull/63105) |  |
| Moduły renderujące symbole stopniowane „Stały interwał” i „Ładne przedziały” nie działają, gdy wszystkie wartości pola są jednakowe | [\#63277](https://github.com/qgis/QGIS/issues/63277) | [PR \#63298](https://github.com/qgis/QGIS/pull/63298) |  |
| Narzędzie „Identyfikuj obiekty” ignoruje ustawienie wartości NoData w opcjach przezroczystości dla rastrów PostGIS | [\#63133](https://github.com/qgis/QGIS/issues/63133) | [PR \#63321](https://github.com/qgis/QGIS/pull/63321) |  |
| Wyświetl ostrzeżenie przy próbie modyfikacji warstwy tylko do odczytu za pomocą kalkulatora pól | [\#63111](https://github.com/qgis/QGIS/issues/63111) | [PR \#63337](https://github.com/qgis/QGIS/pull/63337) |  |
| QGIS Server nie wymienia jednej z warstw w odpowiedzi WMS GetCapabilities, gdy używana jest transformacja układu odniesienia | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Nie można odtworzyć (ponownie) |  |
| Wyjątek „Nieprawidłowa warstwa lub warstwy” w QGIS Server, gdy wiele projektów korzysta z tej samej warstwy WMS | [\#62608](https://github.com/qgis/QGIS/issues/62608) | Nie można odtworzyć |  |
| Dostosowywanie progów min/max odcięcia skumulowanej liczebności dla rastrów w panelu stylizacji warstw | [\#63075](https://github.com/qgis/QGIS/issues/63075) | Nie można odtworzyć (informacja zwrotna) |  |
| Odświeżanie warstwy w określonych odstępach czasu nie działa po wczytaniu projektu | [\#63007](https://github.com/qgis/QGIS/issues/63007) | [PR \#63389](https://github.com/qgis/QGIS/pull/63389) |  |
| Przeglądarka nie wyświetla geometrii CurvePolygon w wersji LTR ani w najnowszej wersji |  | [PR \#63404](https://github.com/qgis/QGIS/pull/63404) |  |
| Skopiowanie jednej kategorii stylu i wklejenie jej zbiorczo do wielu warstw usuwa ustawienia pozostałych kategorii stylu | [\#63167](https://github.com/qgis/QGIS/issues/63167) | [PR \#63408](https://github.com/qgis/QGIS/pull/63408) |  |
| Widżet relacji wartości wykonuje nadmierną liczbę wywołań do bazy danych PostGIS | [\#63410](https://github.com/qgis/QGIS/issues/63410) | [PR \#63418](https://github.com/qgis/QGIS/pull/63418) |  |
| Dodanie warstwy wektorowej z pliku sieciowego skutkuje wieloma żądaniami do serwera o te same dane | [\#63407](https://github.com/qgis/QGIS/issues/63407) | Nie można odtworzyć (informacja zwrotna) |  |
| Błąd eksportu do SLD przy etykietach opartych na wyrażeniach | [\#63402](https://github.com/qgis/QGIS/issues/63402) | [PR \#63419](https://github.com/qgis/QGIS/pull/63419) |  |
| Selektywne wklejanie stylu nie zmienia ustawienia „Automatycznie wstawiaj do elementów legendy w układzie wydruku” w warstwach rastrowych | [\#63346](https://github.com/qgis/QGIS/issues/63346) | [PR \#63430](https://github.com/qgis/QGIS/pull/63430) |  |
| Relacja wartości z current_value() nie aktualizuje się po zmianach wprowadzonych poza formularzem atrybutów | [\#63448](https://github.com/qgis/QGIS/issues/63448) | [PR \#63468](https://github.com/qgis/QGIS/pull/63468) |  |
| @current_feature a @feature | [\#63488](https://github.com/qgis/QGIS/issues/63488) | To nie błąd w kodzie (być może w dokumentacji) |  |
| QGIS Desktop nie uwzględnia kolejności warstw z odpowiedzi GetCapabilities zewnętrznej usługi WMS | [\#62918](https://github.com/qgis/QGIS/issues/62918) | [PR \#63492](https://github.com/qgis/QGIS/pull/63492) |  |
| „Filtr podzbioru” z okna dialogowego „Wykonaj SQL” nie jest stosowany | [\#62542](https://github.com/qgis/QGIS/issues/62542) | [PR \#63605](https://github.com/qgis/QGIS/pull/63605) |  |
| Edytor SQL: możliwość cofania po wyczyszczeniu | [wątek na liście dyskusyjnej](https://lists.osgeo.org/pipermail/qgis-developer/2025-October/067839.html) | [PR \#63621](https://github.com/qgis/QGIS/pull/63621) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta (Spatialys)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Odśmiecanie pamięci w qgis/gdal powoduje błąd segmentacji | [\#58724](https://github.com/qgis/QGIS/issues/58724) | [PR \#64766](https://github.com/qgis/QGIS/pull/64766) | Nie |
| Nieprawidłowe położenie danych NetCDF w EPSG:3416 w najnowszej wersji QGIS LTR | [\#64873](https://github.com/qgis/QGIS/issues/64873) | [PR \#13886](https://github.com/OSGeo/gdal/pull/13886) | N/A |
| Błąd w QgsVectorFileWriter przy podawaniu nazwy pola FID | [\#63320](https://github.com/qgis/QGIS/issues/63320) | [PR \#64878](https://github.com/qgis/QGIS/pull/64878) | [PR \#64903](https://github.com/qgis/QGIS/pull/64903) |
| QgsVectorFileWriter: napraw zapis krzywych NurbsCurve do OGR przez ich konwersję na linie LineString | Nie zgłoszono | [PR \#64906](https://github.com/qgis/QGIS/pull/64906) | N/A |
| Problem z kompilacją w NixOS | [\#64937](https://github.com/qgis/QGIS/issues/64937) | Niesprawne |  |
| Rastry Float16 nie są poprawnie renderowane | [\#64923](https://github.com/qgis/QGIS/issues/64923) | [PR \#64990](https://github.com/qgis/QGIS/pull/64990) | [PR \#65024](https://github.com/qgis/QGIS/pull/65024) |
| kompilowanie gałęzi głównej w pkgsrc; w większości ok! | [wątek na liście dyskusyjnej](https://lists.osgeo.org/pipermail/qgis-developer/2026-February/068072.html) | To nie jest błąd |  |
| Rastry z punktami GCP i piramidami są nieprawidłowo renderowane po oddaleniu widoku | [\#65011](https://github.com/qgis/QGIS/issues/65011) | [PR \#13968](https://github.com/OSGeo/gdal/pull/13968) | N/A |
| Ogromny spadek wydajności przy korzystaniu z VRT w wersjach \> 3.40.6 | [\#63293](https://github.com/qgis/QGIS/issues/63293) | [PR \#13116](https://github.com/OSGeo/gdal/pull/13116) | Nie dotyczy (poprawka w GDAL) |
| Problem z odczytem pliku Shapefile | [\#63787](https://github.com/qgis/QGIS/issues/63787) | [PR \#4599](https://github.com/OSGeo/PROJ/pull/4599) | Nie dotyczy (poprawka w PROJ) |
| Problem związany z USE_PRECOMPILED_HEADERS | [wątek na liście mailingowej](https://lists.osgeo.org/pipermail/qgis-developer/2025-November/067871.html) | [PR \#63794](https://github.com/qgis/QGIS/pull/63794) | [PR \#63811](https://github.com/qgis/QGIS/pull/63811) |
| Awaria przy próbie otwarcia pliku Shapefile | [\#63826](https://github.com/qgis/QGIS/issues/63826) | [PR \#13350](https://github.com/OSGeo/gdal/pull/13350) | Nie dotyczy (poprawka w GDAL) |
| Zastąp wszystkie pozostałe użycia connect(,SIGNAL,,SLOT) w src/ | Nie zgłoszono | [PR \#63832](https://github.com/qgis/QGIS/pull/63832) | N/A |
| Awaria przy nieprawidłowym źródle WMS/WMTS | [\#62372](https://github.com/qgis/QGIS/issues/62372) | [PR \#63833](https://github.com/qgis/QGIS/pull/63833) | [PR \#64016](https://github.com/qgis/QGIS/pull/64016) |
| Kolumna JSON z GeoPackage nie jest poprawnie odczytywana | [\#62377](https://github.com/qgis/QGIS/issues/62377) | Nie można już odtworzyć problemu / prawdopodobnie naprawiony |  |
| Usunięcie ostrzeżeń podczas kompilacji w systemie Fedora | Nie zgłoszono | [PR \#63910](https://github.com/qgis/QGIS/pull/63910) | N/A |
| Usunięcie ostrzeżeń missingOverride i functionConst narzędzia cppcheck | Nie zgłoszono | [PR \#63913](https://github.com/qgis/QGIS/pull/63913) | N/A |
| \[CI\] Przeniesienie testów OGC na ubuntu:25.10 Qt6 | Nie zgłoszono | [PR \#64135](https://github.com/qgis/QGIS/pull/64135) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| pyqt5_to_pyqt6.py: Niektóre znane niezgodności nie powodują zwrócenia kodu zakończenia sygnalizującego błąd | [\#62559](https://github.com/qgis/QGIS/issues/62559) | [PR \#63526](https://github.com/qgis/QGIS/pull/63526) | Nie |
| \[PyQt5_to_PyQt6\] Poprawienie wszystkich importów z modułu Qt | Nie zgłoszono | [PR \#63565](https://github.com/qgis/QGIS/pull/63565) |  |
| Typ wartości zwracanej przez QgsLayoutExporter.exportToPdf() zależy od tego, czy przekazano iterator | [\#62501](https://github.com/qgis/QGIS/issues/62501) | Nie zostanie naprawione? |  |
| Niedziałające motywy w geoprzestrzennym pliku PDF | [\#62014](https://github.com/qgis/QGIS/issues/62014) | [PR \#63580](https://github.com/qgis/QGIS/pull/63580) | Do zrobienia |
| pyqt5_to_pyqt6.py generuje błędną składnię instrukcji importu | [\#64185](https://github.com/qgis/QGIS/issues/64185) | [PR \#64926](https://github.com/qgis/QGIS/pull/64926) | [PR \#64941](https://github.com/qgis/QGIS/pull/64941) |
| pyqt5_to_pyqt6.py nie wykrywa instrukcji "from PyQt5 import QtWidgets" itp. | [\#63711](https://github.com/qgis/QGIS/issues/63711) | [PR \#64930](https://github.com/qgis/QGIS/pull/64930) | [PR \#64939](https://github.com/qgis/QGIS/pull/64939) |
| Funkcja „Rola sesji” nie jest stosowana do wczytanych warstw | [\#62930](https://github.com/qgis/QGIS/issues/62930) | Już naprawiono |  |
| Ustawianie roli sesji nie działa podczas tworzenia tabel i schematu | [\#63866](https://github.com/qgis/QGIS/issues/63866) | Odtworzenie nie powiodło się |  |
| Eksport układu do GeoPDF: nieprawidłowa kolejność warstw po ustawieniu „Grupy PDF” | [\#63475](https://github.com/qgis/QGIS/issues/63475) | [PR \#64983](https://github.com/qgis/QGIS/pull/64983) | Do zrobienia |
| pyqt5_to_pyqt6.py: niektóre sugestie odwołują się do niewłaściwej klasy | [\#64462](https://github.com/qgis/QGIS/issues/64462) | [PR \#64989](https://github.com/qgis/QGIS/pull/64989) | Do zrobienia |
| \[GeoPdfExport\] Zapobiegaj wpływowi motywu mapy na elementy bez motywu mapy | Zgłoszono bezpośrednio, bez wpisu w systemie zgłoszeń | [PR \#65008](https://github.com/qgis/QGIS/pull/65008) | [PR \#65108](https://github.com/qgis/QGIS/pull/65108) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów autorstwa Denisa Rouzauda (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Wymuszony tryb dokowalny i niemodalny tabeli atrybutów — wielokrotne awarie | [\#62416](https://github.com/qgis/QGIS/issues/62416) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) |
| \- | \- | [PR \#65055](https://github.com/qgis/QGIS/pull/65055) | ? |
| W przypadku złożonych kluczy obcych wszystkie widżety są domyślnie skonfigurowane | [\#32048](https://github.com/qgis/QGIS/issues/32048) | [PR \#65059](https://github.com/qgis/QGIS/pull/65059) | nie |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Denis Rouzaud (OPENGIS)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Germána Carrilla (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Funkcje projektu w edytorze, polecenie „Zapisz” tak naprawdę nie zapisuje...? | [\#62752](https://github.com/qgis/QGIS/issues/62752) | [PR \#63425](https://github.com/qgis/QGIS/pull/63425) |  |
| Właściwości diagramu związane ze zmiennymi i wyrażeniami nie są zapisywane | [\#62936](https://github.com/qgis/QGIS/issues/62936) | [PR \#63479](https://github.com/qgis/QGIS/pull/63479) |  |
| Awaria w panelu stylizacji warstwy podczas zamykania projektu, gdy otwarty jest asystent właściwości DD | Nie zgłoszono | [PR \#63549](https://github.com/qgis/QGIS/pull/63549) |  |
| QGIS ulega awarii podczas otwierania układu wydruku | [\#64218](https://github.com/qgis/QGIS/issues/64218) | [PR \#64813](https://github.com/qgis/QGIS/pull/64813) | N/A |
| Naprawa inicjalizacji niestandardowych węzłów dla niestandardowych profili wysokościowych | [\#65058](https://github.com/qgis/QGIS/issues/65058) | [PR \#64762](https://github.com/qgis/QGIS/pull/64762) | N/A |
| Diagramy: histogramy zawierające wyłącznie wartości ujemne nie są renderowane | [\#63980](https://github.com/qgis/QGIS/issues/63980) | [PR \#64992](https://github.com/qgis/QGIS/pull/64992) | [PR \#65211](https://github.com/qgis/QGIS/pull/65211) |
| Formularz atrybutów wywoływany przez GUI różni się od formularza wywoływanego przez PyQGIS | [\#65010](https://github.com/qgis/QGIS/issues/65010) | To nie jest błąd |  |
| Warstw dodanych za pomocą pliku .qlr nie można dodać do otwartego widoku przekroju wysokościowego | [\#58533](https://github.com/qgis/QGIS/issues/58533) | Już naprawiono |  |
| Tytuł grupy nie jest aktualizowany w pliku .qgs | [\#65085](https://github.com/qgis/QGIS/issues/65085) | Nieprawidłowe zgłoszenie błędu, problem dotyczy wtyczki |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Tilla Frankenbacha (OPENGIS)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Nie działa przechodzenie klawiszem Tab na początek pola daty/czasu o niestandardowym formacie w formularzu atrybutów | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |
| Menedżer wtyczek wyświetla dziennik zmian bieżącej wersji, nawet dla wtyczek, które można zaktualizować | [\#64792](https://github.com/qgis/QGIS/issues/64792) | do ustalenia |  |
| QGIS nie wysyła żądania domyślnego stylu dla warstwy WMS znajdującej się w grupie/kontenerze | [\#63754](https://github.com/qgis/QGIS/issues/63754) | [PR \#65081](https://github.com/qgis/QGIS/pull/65081) |  |
| Kilka problemów z czasową usługą WMS (podczas korzystania z kontrolera czasowego wyświetlany jest tylko jeden obraz) I | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64925](https://github.com/qgis/QGIS/pull/64925) |  |
| Kilka problemów z czasową usługą WMS (podczas korzystania z kontrolera czasowego wyświetlany jest tylko jeden obraz) II | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64863](https://github.com/qgis/QGIS/pull/64863) |  |
| \[mvt\] Rastrowe źródła WMS nie działają | [\#61040](https://github.com/qgis/QGIS/issues/61040) | [PR \#65087](https://github.com/qgis/QGIS/pull/65087) |  |
| Dodaj testy jednostkowe funkcji unzip w instalatorze pyplugin | Zgłoszono prośbę w [PR \#65051](https://github.com/qgis/QGIS/pull/65051) | [PR \#65119](https://github.com/qgis/QGIS/pull/65119) |  |
| Napraw wybór resourceURL w opisie możliwości czasowych warstw WMTS-T | [\#54043](https://github.com/qgis/QGIS/issues/54043) | [PR \#65190](https://github.com/qgis/QGIS/pull/65190) |  |
| Ustaw pierwszą sekcję jako zaznaczoną po uzyskaniu fokusu przez QgsDateTimeEdit | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Till Frankenbach (OPENGIS)](https://opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Stefanosa Natsisa (LutraConsulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Funkcja 'Identyfikuj' w klasie pochodnej od 'QgsMapToolIdentify' powoduje awarię | [\#61372](https://github.com/qgis/QGIS/issues/61372) |  |  |
| VPC Wirtualna chmura punktów - Chmura punktów nie wyświetla się w Vue2D lub pojawia się z dużym opóźnieniem | [\#59793](https://github.com/qgis/QGIS/issues/59793) |  |  |
| Błąd SSL w Curl | [\#33](https://github.com/PDAL/wrench/issues/33) |  |  |
| VPC Wirtualna chmura punktów - Błąd podczas tworzenia VPC ze źródeł HTTPS/URI | [\#59802](https://github.com/qgis/QGIS/issues/59802) | [PR \#66](https://github.com/PDAL/wrench/pull/66) |  |
| Nie można wczytać pliku LAS/LAZ bez układu współrzędnych | [\#50438](https://github.com/qgis/QGIS/issues/50438) |  |  |
| PDAL uniemożliwia otwarcie plików LAS/LAZ 1.4, jeśli global_encoding ma wartość 1 | [\#51862](https://github.com/qgis/QGIS/issues/51862) |  |  |
| Naprawa skrótów w widoku 3D | Nie zgłoszono | [PR \#63523](https://github.com/qgis/QGIS/pull/63523) |  |
| Naprawa zmiany powiększenia prawym przyciskiem myszy w widokach 3D | Nie zgłoszono | [PR \#63537](https://github.com/qgis/QGIS/pull/63537) |  |
| Naprawa punktowych źródeł światła w 3D | Nie zgłoszono | [PR \#63525](https://github.com/qgis/QGIS/pull/63525) |  |
| Widok mapy 3D nie aktualizuje się po zmianach filtra warstwy | [\#62925](https://github.com/qgis/QGIS/issues/62925) | [PR \#63477](https://github.com/qgis/QGIS/pull/63477) | [PR \#63511](https://github.com/qgis/QGIS/pull/63511) |
| Naprawa renderowania 2D zdalnych plików COPC w wirtualnych chmurach punktów | [komentarz](https://github.com/qgis/QGIS/issues/59793#issuecomment-3351352812) | [PR \#63471](https://github.com/qgis/QGIS/pull/63471) |  |
| 3D Tiles w widoku 3D: wczytywanie 2 kafelków | [\#63340](https://github.com/qgis/QGIS/issues/63340) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Wersja 3.44.1 zawiesza się po wyeksportowaniu 256 obrazów animacji 3D | [\#62959](https://github.com/qgis/QGIS/issues/62959) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Aktualizacja untwine do wersji 1.5.1 |  | [PR \#63543](https://github.com/qgis/QGIS/pull/63543) |  |
| Aktualizacja pdal_wrench do wersji 1.2.2 z projektu macierzystego |  | [PR \#63544](https://github.com/qgis/QGIS/pull/63544) |  |
| Aktualizacja MDAL do wersji 1.3.2 z projektu macierzystego |  | [PR \#63546](https://github.com/qgis/QGIS/pull/63546) |  |
| \[3D\] Zapobieganie przyciąganiu wierzchołków do faktycznej wartości oznaczającej brak danych | Nie zgłoszono | [PR \#64845](https://github.com/qgis/QGIS/pull/64845) |  |
| Uszkodzenie danych podczas używania narzędzia "Podziel obiekty" na geometrii LineStringZ w formacie GeoJSON | [\#63581](https://github.com/qgis/QGIS/issues/63581) | [PR \#64986](https://github.com/qgis/QGIS/pull/64986) | W oczekiwaniu |
| Zmiana stylizacji warstwy VPC resetuje poprzednią stylizację | [\#59419](https://github.com/qgis/QGIS/issues/59419) | [PR \#64988](https://github.com/qgis/QGIS/pull/64988) | [PR \#65020](https://github.com/qgis/QGIS/pull/65020) |
| Napraw sip_include.sh po usunięciu pyqt5 | Nie zgłoszono | [PR \#64974](https://github.com/qgis/QGIS/pull/64974) | N/A |
| Zachowaj pełną dokładność wybranego zasięgu w widżecie zasięgu | Nie zgłoszono | [PR \#64919](https://github.com/qgis/QGIS/pull/64919) |  |
| Napraw niekończące się generowanie poziomów terenu | Nie zgłoszono | [PR \#64875](https://github.com/qgis/QGIS/pull/64875) |  |
| Zawsze sprawdzaj wskaźnik inicjalizowany w inicjalizatorze instrukcji if | Nie zgłoszono | [PR \#64871](https://github.com/qgis/QGIS/pull/64871) |  |
| Brak zakładki "Menedżer stylów" dla chmur punktów w panelu stylizacji warstw | [\#64789](https://github.com/qgis/QGIS/issues/64789) | [PR \#64868](https://github.com/qgis/QGIS/pull/64868) |  |
| Uporządkuj dyrektywy include w kodzie obsługi chmur punktów i 3D | Nie zgłoszono | [PR \#64820](https://github.com/qgis/QGIS/pull/64820) |  |
| Usuń kod dla wersji QT \< 6.6 | Nie zgłoszono | [PR \#64809](https://github.com/qgis/QGIS/pull/64809) |  |
| Instalator wtyczek może pozostawić wtyczkę w niedziałającym stanie po nieudanej aktualizacji | [\#64790](https://github.com/qgis/QGIS/issues/64790) | [PR \#64807](https://github.com/qgis/QGIS/pull/64807) | Do zrobienia |
| Unikaj importowania QtConcurrent na poziomie całego modułu | Nie zgłoszono | [PR \#64775](https://github.com/qgis/QGIS/pull/64775) |  |
| Zapobiegaj awarii po usunięciu warstwy edytowanej w miejscu | Nie zgłoszono | [PR \#65107](https://github.com/qgis/QGIS/pull/65107) | Topo |
| Widok mapy 3D powoduje awarię QGIS, gdy projekt używa odwzorowania UTM | [\#41171](https://github.com/qgis/QGIS/issues/41171) | Nie można już odtworzyć problemu |  |
| Proste linie są nieprawidłowo renderowane w 3D | [\#51286](https://github.com/qgis/QGIS/issues/51286) | Nie można już odtworzyć problemu |  |
| Niektóre obiekty nie są renderowane w widoku mapy 3D przy użyciu mechanizmu renderującego opartego na regułach | [\#47581](https://github.com/qgis/QGIS/issues/47581) | Już naprawiono |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxis: Napraw widoczność etykiet osi w qt6 | Nie zgłoszono | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| qgs3daxis: Napraw wybieranie sześcianu w qt6 po kliknięciu etykiety | Nie zgłoszono | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| \[3D\] napraw eksport terenu do formatu obj | Nie zgłoszono | [PR \#63173](https://github.com/qgis/QGIS/pull/63173) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Funkcja: Poprawki błędów wprowadzone przez Alexandra Bruya (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Przetwarzanie PDAL nie jest dostępne, jeśli QGIS zbudowano bez obsługi PDAL | [\#63106](https://github.com/qgis/QGIS/issues/63106) | [PR \#63181](https://github.com/qgis/QGIS/pull/63181) |  |
| Georeferencja: okno „Ustawienia transformacji” jest zbyt wysokie i znika przy próbie zmiany jego rozmiaru | [\#63157](https://github.com/qgis/QGIS/issues/63157) | [PR \#63192](https://github.com/qgis/QGIS/pull/63192) |  |
| Okno „Właściwości warstwy -\> Legenda” warstwy wektorowej jest zbyt wysokie i znika przy próbie zmiany jego rozmiaru | [\#63159](https://github.com/qgis/QGIS/issues/63159) | [PR \#63204](https://github.com/qgis/QGIS/pull/63204) | [PR \#63290](https://github.com/qgis/QGIS/pull/63290) |
| Niejasny komunikat dotyczący niezgodnych wtyczek w menedżerze wtyczek | [\#62606](https://github.com/qgis/QGIS/issues/62606) | [PR \#63205](https://github.com/qgis/QGIS/pull/63205) |  |
| Algorytm ExecuteSQL nie pozwala używać warstw wejściowych bez geometrii | [\#63218](https://github.com/qgis/QGIS/issues/63218) | [PR \#63229](https://github.com/qgis/QGIS/pull/63229) | [PR \#63237](https://github.com/qgis/QGIS/pull/63237) |
| Narzędzie „Importuj zdjęcia ze znacznikami geograficznymi” nie odczytuje danych EXIF z plików HEIC | [\#60853](https://github.com/qgis/QGIS/issues/60853) |  |  |
| Rzutowanie geometrii punktowej obiektu na QgsPointXY powoduje awarię QGIS 3.40 | [\#60963](https://github.com/qgis/QGIS/issues/60963) |  |  |
| QGIS renderuje jednokanałowy obraz z paletą barw i maską poprawnych danych jako obraz wielokanałowy | [\#61283](https://github.com/qgis/QGIS/issues/61283) | [PR \#63254](https://github.com/qgis/QGIS/pull/63254) | [PR \#63363](https://github.com/qgis/QGIS/pull/63363) |
| Powiadomienie „Nie” podczas włączania „Dostawcy algorytmów przetwarzania GRASS GIS” bez zainstalowanego GRASS | [\#61672](https://github.com/qgis/QGIS/issues/61672) | [PR \#63303](https://github.com/qgis/QGIS/pull/63303) |  |
| Napraw obsługę warstw scen kafelkowych i kafelków wektorowych w module przetwarzania | Nie zgłoszono | [PR \#63323](https://github.com/qgis/QGIS/pull/63323) | [PR \#63343](https://github.com/qgis/QGIS/pull/63343) |
| Parametr „Katalog wyjściowy” w module przetwarzania wydaje się działać zawodnie, gdy pozostawiono wartość domyślną | [\#61965](https://github.com/qgis/QGIS/issues/61965) | [PR \#63328](https://github.com/qgis/QGIS/pull/63328) | [PR \#63396](https://github.com/qgis/QGIS/pull/63396) |
| Brak nazwy warstwy w menu kontekstowym „Wymuś według zaznaczonych geometrii”, gdy obiekty wektorowe nakładają się na siebie | [\#50049](https://github.com/qgis/QGIS/issues/50049) | [PR \#63342](https://github.com/qgis/QGIS/pull/63342) |  |
| Warstwy tymczasowe są niewidoczne w widoku mapy w QGIS 3.28+ | [\#52149](https://github.com/qgis/QGIS/issues/52149) |  |  |
| Interfejs graficzny QGIS nie wyświetla kodów IAU obecnych w PROJ.db | [\#54514](https://github.com/qgis/QGIS/issues/54514) |  |  |
| Lepsza kontrola zakresu działania akcji „Uruchom sipify” | [\#62313](https://github.com/qgis/QGIS/issues/62313) | [PR \#63403](https://github.com/qgis/QGIS/pull/63403) |  |
| Lista „Ostatnio używane czcionki” jest zawsze pusta | [\#52169](https://github.com/qgis/QGIS/issues/52169) | [PR \#63423](https://github.com/qgis/QGIS/pull/63423) | [PR \#63485](https://github.com/qgis/QGIS/pull/63485) |
| Skopiowanie i wklejenie elementu „ustawienia etykiety” zmienia go w element „format tekstu” | [\#40217](https://github.com/qgis/QGIS/issues/40217) | [PR \#63440](https://github.com/qgis/QGIS/pull/63440) | [PR \#63490](https://github.com/qgis/QGIS/pull/63490) |
| Panel ustawień projektu - brak dostępu do przycisków okna dialogowego przy dużych rozmiarach czcionki | [\#58290](https://github.com/qgis/QGIS/issues/58290) |  |  |
| Lista rozwijana „Kodowanie źródła danych” nie jest wyświetlana we właściwościach warstwy tekstu rozdzielanego | [\#55443](https://github.com/qgis/QGIS/issues/55443) | [PR \#63478](https://github.com/qgis/QGIS/pull/63478) | [PR \#63552](https://github.com/qgis/QGIS/pull/63552) |
| Dodanie opcji wyboru ulubionych narzędzi w menu przetwarzania | [\#56806](https://github.com/qgis/QGIS/issues/56806) |  |  |
| Cofanie/ponawianie w panelu stylizacji nie odświeża widoku mapy po zmianie etykietowania | [\#60250](https://github.com/qgis/QGIS/issues/60250) | [PR \#63493](https://github.com/qgis/QGIS/pull/63493) | [PR \#63506](https://github.com/qgis/QGIS/pull/63506) |
| Sprawdzanie geometrii (kąt) nie sprawdza, czy ID obiektu jest unikalne | [\#61398](https://github.com/qgis/QGIS/issues/61398) | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| Kompilacja gałęzi master (63a8d7b) kończy się błędem "call of overloaded (... QByteArray ...) is ambiguous" | [\#63560](https://github.com/qgis/QGIS/issues/63560) | [PR \#63574](https://github.com/qgis/QGIS/pull/63574) | [PR \#63606](https://github.com/qgis/QGIS/pull/63606) |
| Opcjonalny wynik „Błędy luk” w rzeczywistości nie jest opcjonalny | [\#63614](https://github.com/qgis/QGIS/issues/63614) | [PR \#63616](https://github.com/qgis/QGIS/pull/63616) |  |
| Napraw awarię i nieprawidłową kolejność współrzędnych w widżecie źródła WCS | Nie zgłoszono | [PR \#63615](https://github.com/qgis/QGIS/pull/63615) | [PR \#63632](https://github.com/qgis/QGIS/pull/63632) |
| Naprawiono kilka problemów z algorytmami sprawdzania geometrii | Nie zgłoszono | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| Żądanie WCS kończy się niepowodzeniem z powodu błędnego BBox przy użyciu opcji "Zasięg obszaru mapy" lub "Rysuj na obszarze mapy" | [\#62528](https://github.com/qgis/QGIS/issues/62528) | [PR \#63542](https://github.com/qgis/QGIS/pull/63542) | Do zrobienia |
| zasięg przestrzenny wcs używa niewłaściwego odwzorowania | [\#50432](https://github.com/qgis/QGIS/issues/50432) |  |  |
| Funkcje związane z agregacją ciągów znaków traktują NULL i puste ciągi znaków zamiennie | [\#35433](https://github.com/qgis/QGIS/issues/35433) | [PR \#63324](https://github.com/qgis/QGIS/pull/63324) | Do zrobienia |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Autorem tej funkcji jest [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funkcja: poprawki błędów autorstwa Nyalla Dawsona (North Road)
## Nyall Dawson
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.40 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono brak reakcji przy powiększaniu do bardzo małego zasięgu obiektu liniowego | Nie zgłoszono | [PR \#65215](https://github.com/qgis/QGIS/pull/65215) | [PR \#65274](https://github.com/qgis/QGIS/pull/65274) |
| Zrezygnowano z natychmiastowego sprawdzania poprawności algorytmów potomnych w modelach | Nie zgłoszono | [PR \#65183](https://github.com/qgis/QGIS/pull/65183) | N/A |
| \[przeglądarka\] Zablokowano zmianę nazw tabel otwartych w bieżącym projekcie | Nie zgłoszono | [PR \#65182](https://github.com/qgis/QGIS/pull/65182) | N/A |
| Wydłużono limit czasu testów programu wykonywalnego do przetwarzania | Nie zgłoszono | [PR \#65161](https://github.com/qgis/QGIS/pull/65161) | [PR \#65224](https://github.com/qgis/QGIS/pull/65224) |
| Zmiana sprawdzania bezpieczeństwa wątkowego tak, aby nie przerywało działania programu | Nie zgłoszono | [PR \#65148](https://github.com/qgis/QGIS/pull/65148) | N/A |
| Napraw problem z nigdy niekończącymi się zadaniami pobierania danych z sieci, uruchamianymi podczas renderowania warstw mapy używających warstwy symbolu znacznika rastrowego | [\#65137](https://github.com/qgis/QGIS/issues/65137) | [PR \#65147](https://github.com/qgis/QGIS/pull/65147) | Zbyt ryzykowne, ewentualne przeniesienie poprawki do starszej wersji po 3.44.10? |
| \[serwer\] Napraw całkowicie niedziałającą obsługę ustawienia adresu URL usługi | Nie zgłoszono | [PR \#65117](https://github.com/qgis/QGIS/pull/65117) | [PR \#65226](https://github.com/qgis/QGIS/pull/65226) |
| Napraw nieprawidłowy zakres wartości przy wywoływaniu niezalecanego wariantu setComponentValue dla typu int | Nie zgłoszono | [PR \#65115](https://github.com/qgis/QGIS/pull/65115) | [PR \#65135](https://github.com/qgis/QGIS/pull/65135) |
| \[wms\] Napraw regresję w encode/decodeUri | Nie zgłoszono | [PR \#65114](https://github.com/qgis/QGIS/pull/65114) | N/A |
| Naprawiono problem z wieloma testami Pythona, które nie były faktycznie uruchamiane w CI | Nie zgłoszono | [PR \#65113](https://github.com/qgis/QGIS/pull/65113) |  |
| Naprawiono błąd asercji występujący w kompilacjach z qt6 | Nie zgłoszono | [PR \#65079](https://github.com/qgis/QGIS/pull/65079) | N/A |
| \[gdal\] Naprawiono dekodowanie/kodowanie ścieżek rastrów openfilegdb | Nie zgłoszono | [PR \#65078](https://github.com/qgis/QGIS/pull/65078) | [PR \#65096](https://github.com/qgis/QGIS/pull/65096) |
| Naprawiono niewyświetlanie plików mdb w przeglądarce na platformach innych niż Windows | Nie zgłoszono | [PR \#65077](https://github.com/qgis/QGIS/pull/65077) | [PR \#65098](https://github.com/qgis/QGIS/pull/65098) |
| Naprawiono test dokowalnego widżetu, który kończył się niepowodzeniem w nowszych wersjach Qt | Nie zgłoszono | [PR \#65073](https://github.com/qgis/QGIS/pull/65073) | N/A |
| \[przeglądarka\] Uniemożliwiono usuwanie pól lub zmianę ich nazw, gdy tabela jest otwarta w projekcie | Nie zgłoszono | [PR \#64958](https://github.com/qgis/QGIS/pull/64958) | Nie nadaje się |
| Naprawiono ścisłe kotwiczenie zakrzywionych etykiet przy umieszczaniu na linii | Nie zgłoszono | [PR \#64736](https://github.com/qgis/QGIS/pull/64736) | [PR \#64801](https://github.com/qgis/QGIS/pull/64801) |
| Przełączono na magazyn ustawień QGIS4, dodano migrację z QGIS3 | [\#61636](https://github.com/qgis/QGIS/issues/61636) | [PR \#64752](https://github.com/qgis/QGIS/pull/64752) | N/A |
| Zapewnienie dostępności QString i przestrzeni nazw Qt::StringLiterals, gdy są potrzebne | Nie zgłoszono | [PR \#64724](https://github.com/qgis/QGIS/pull/64724) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
