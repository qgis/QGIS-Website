---
HasBanner: false
archived: false
date: 2016-04-01
draft: false
featured: true
section: projekt
sidebar: true
thumbnail: images/ft_europe_migration_balkan-route.png
title: Wykorzystanie QGIS w zespole graficznym Financial Times
type: case-study

---
{{<content-start >}}
# Wykorzystanie QGIS w zespole graficznym Financial Times
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 kwietnia 2016</span>
</p>

## Wywiad ze Stevenem Bernardem (redaktorem ds. projektowania interaktywnego)
Steven jest redaktorem ds. projektowania interaktywnego w Financial Times. Można go znaleźć na [Twitterze](https://twitter.com/sdbernard). Publikuje również przydatne [poradniki wideo na YouTube](https://t.co/6aTE6G8h0T), pokazujące, jak wykonywać niektóre zadania kartograficzne w QGIS.

**QGIS**: Steven, jak nazywa się zespół, w którym pracujesz w FT? Czy możesz nam krótko przybliżyć, czym zajmuje się Twój zespół w FT?

**Steve**: Nasz zespół przechodzi obecnie zmiany. Mamy nowego redaktora ds. wizualizacji danych, Alana Smitha OBE (wcześniej z ONS), który wprowadza spore zmiany i tworzy jeden zespół graficzny. Wcześniej mieliśmy osobny zespół grafiki internetowej i zespół grafiki do druku. Zespół zajmujący się drukiem odpowiadał za wszystkie grafiki do gazety, a także za tworzenie ich wersji dostosowanych do internetu. Mój zespół odpowiadał za wszystkie treści przeznaczone wyłącznie do internetu, a także ściśle współpracował z producentami/programistami materiałów interaktywnych przy projektowaniu interaktywnych grafik.

Nowo utworzony zespół pozwoli w znacznie większym stopniu wykorzystywać umiejętności z różnych mediów.

Alan wprowadził w naszym zespole jednolity cyfrowy sposób pracy, obejmujący wykorzystanie d3 do poszerzania repertuaru środków graficznych i skracania czasu potrzebnego na tworzenie wizualizacji.

![](../images/ft_europe_migration_balkan-route.png)

*Przykład: Przepływy migrantów. Trasa przez Bałkany Zachodnie.*

**QGIS**: Ile osób pracuje w twoim zespole?

**Steven**: Licząc wszystkich projektantów, programistów, producentów i statystyków, nasz zespół liczy 24 osoby

**QGIS**: Jaką dokładnie rolę pełnisz w zespole?

**Steven**: Jesteśmy działem interdyscyplinarnym, więc nie mam jednej ściśle określonej roli. Do moich zadań należy tworzenie responsywnych projektów interaktywnych grafik, a także programowanie warstwy front-end mniej skomplikowanych materiałów interaktywnych (np. [ISIS Inc od środka: podróż baryłki ropy](http://ig.ft.com/sites/2015/isis-oil/)). Codziennie tworzę też standardowe wykresy i mapy związane z bieżącymi wiadomościami. Przez ostatnie dwa lata skupiałem się na rozwijaniu naszych materiałów kartograficznych w FT. QGIS odegrał kluczową rolę w zmianie sposobu, w jaki tworzymy mapy, a w połączeniu z innymi narzędziami, takimi jak Blender, pomógł mi bardziej kreatywnie podchodzić do map.

![](../images/ft_nigeria-migration_animation.gif)

*Przykład: Animacja podróży Dory z Nigerii na Sycylię — jednej z tysięcy podróży, które co roku odbywają kobiety będące ofiarami handlu ludźmi.*

**QGIS**: Czy możesz nam trochę o sobie opowiedzieć? Jakie masz wykształcenie? Czym zajmowałeś się przed dołączeniem do zespołu wizualizacji danych w FT?

![](../images/ft_gotthard-tunnel.png)

*Przykład: tunel kolejowy i drogowy Gotarda w Alpach Szwajcarskich.*

**Steven**: Mam tradycyjne wykształcenie w zakresie ilustracji naukowej. Co to takiego, pytacie? Chodzi o tworzenie ilustracji do czasopism medycznych, publikacji przyrodniczych — wszędzie tam, gdzie trzeba przekazać informacje wizualnie, a fotografia nie wystarcza. Pomyślcie o diagramach przedstawiających ludzki układ krążenia lub zabieg nastawiania złamanej kości. Niestety, kiedy skończyłem studia, nie było dużego zapotrzebowania na taką pracę i w zasadzie przypadkiem trafiłem do FT. Zawsze byłem dobry z matematyki, co moim zdaniem jest ważne przy pracy nad wizualizacjami danych. Z pewnością pomogło mi to również w programowaniu.

**QGIS**: Jak odkryłeś QGIS?

**Steven**: Natknąłem się na QGIS w 2013 roku, kiedy pracowaliśmy nad [projektem przedstawiającym na mapie strukturę etniczną Bliskiego Wschodu](http://ig.ft.com/features/2013-07-19_middleeast_religion_map/dist/index.html)

Użyliśmy go do nadania georeferencji mapom stworzonym przez profesora z Uniwersytetu Columbia. Początkowo korzystanie z narzędzia do rysowania służącego do dodawania obiektów sprawiało mi spore trudności, prawdopodobnie dlatego, że nie przypominało niczego, czego używałem w programie Adobe Illustrator przez poprzednie 17 lat! Frustrowała mnie też konieczność dwukrotnego zapisywania: raz po zakończeniu edycji pliku Shapefile, a potem ponownie, aby zapisać projekt. Wynikało to jednak tylko z braku doświadczenia z programem, który ostatecznie zrobił dokładnie to, czego potrzebowaliśmy, czyli pozwolił utworzyć pliki Shapefile, które mogliśmy dodać do podkładu mapowego Mapbox.

**QGIS**: Jaką rolę odgrywa QGIS w waszej codziennej pracy?

**Steven**: QGIS jest teraz integralną częścią naszego procesu tworzenia map. Do tworzenia naszych map nie używam żadnego innego narzędzia GIS. Choć kilka osób z naszego zespołu używa też Map Publisher, ponieważ wolą pracować w znanym sobie środowisku Adobe Illustrator. Powiedziałbym, że 80% naszych map powstaje teraz w QGIS.

![](../images/ft_blm-federal-land-map.png)

*Przykład: grunty publiczne w USA.*

**QGIS**: Jakich innych narzędzi używacie poza QGIS i jak łączycie pracę z nimi?

**Steven**: Jeśli chodzi tylko o prostą mapę lokalizacyjną, 95% pracy wykonujemy w QGIS, a ostatnie poprawki wprowadzamy w programie Adobe Illustrator.

Jeśli tworzę mapę rzeźby terenu, proces jest znacznie bardziej złożony. Pobieram pliki NMT z serwisu Nasa Earth Explorer i wczytuję je do QGIS, aby przyciąć je do odpowiedniego rozmiaru. Następnie wczytuję przycięty NMT do Blendera, aby utworzyć render 3D. Jeśli na cieniowanie nakładam obraz satelitarny, pobieram obraz BlueMarble z NASA i również wczytuję go do Blendera. Render wyeksportowany z Blendera wczytuję z powrotem do QGIS, aby wykorzystać go jako warstwę tła. W razie potrzeby mogę go wcześniej nieco poprawić w Photoshopie.

W przypadku map responsywnych, takich jak te w [materiale o ropie Państwa Islamskiego](http://ig.ft.com/sites/2015/isis-oil/), korzystałem ze wszystkich powyższych narzędzi, ale ostatnim krokiem jest użycie skryptu o otwartym kodzie źródłowym do programu Adobe Illustrator, opracowanego przez Archiego Tse z New York Timesa. Pozwala mi to tworzyć responsywne wersje moich map, które działają na wszystkich urządzeniach.

Innym przydatnym narzędziem jest Google My Maps, które pozwala reporterom na całym świecie zaznaczać lokalizacje na mapie, a nam następnie pobierać je w postaci pliku kmz i importować bezpośrednio do QGIS.

Ostatnim narzędziem, którego używam, jest Adobe After Effects, ponieważ ostatnio zacząłem animować swoje mapy, aby zabrać użytkownika w podróż. Takie animacje wykorzystałem niedawno w serii „Gorączka ziemi”:
- [Gorączka ziemi – Etiopia](https://ig.ft.com/sites/land-rush-investment/ethiopia/)
- [Gorączka ziemi – Mjanma](https://ig.ft.com/sites/land-rush-investment/myanmar/)
- [Gorączka ziemi – Indonezja](https://ig.ft.com/sites/land-rush-investment/indonesia/)

**QGIS**: Czy poza QGIS używasz innych narzędzi do pracy z danymi przestrzennymi lub systemów GIS, a jeśli tak, to jakich?

**Steven**: Ja zdecydowanie stawiam na QGIS, ale jak wspomniałem wcześniej, niektórzy z moich współpracowników używają też Map Publisher.

![](../images/ft_isis-air-strikes_febupdate.png)

*Przykład: Naloty na Syrię w lutym 2016 r.*

**QGIS**: Czy możesz opisać mocne i słabe strony QGIS w kontekście zadań, które wykonujesz?

**Steven**: Kiedy po raz pierwszy użyłem QGIS, uznałem go za specjalistyczne narzędzie, nadające się tylko do konkretnych zadań. Naprawdę nie widziałem w nim narzędzia do codziennej pracy produkcyjnej. Pod koniec 2014 roku dwóch moich kolegów wzięło udział w kursie QGIS prowadzonym przez Alasdaira Rae na Uniwersytecie w Sheffield. Obaj z entuzjazmem opowiadali, jak dobry jest QGIS, więc postanowiłem sam sprawdzić, czy można go używać do tworzenia wszystkich naszych map.

Po około dwóch tygodniach byłem przekonany, że to się sprawdzi. Głównym atutem była możliwość ustalenia zasad stylizacji wszystkiego, w tym stylizacji zależnej od poziomu powiększenia na mapach ulicznych.

Skonfigurowałem system, w którym mamy zestawy Arkuszy Google z kolumnami name, lat, long, marker-icon, fontweight, fontsize oraz kolumną określającą, czy znacznik ma być widoczny.

Ikonę znacznika wybiera się z listy rozwijanej połączonej z tabelą vLookUp, która uzupełnia wszystkie szczegóły dotyczące tego znacznika.

Wystarczy więc, że pobiorę plik csv, zaimportuję go do QGIS, zastosuję styl i mam mapę gotową w 95%.

Szczerze mówiąc, nie przychodzi mi do głowy żadna słaba strona. Jest kilka rzeczy, które chciałbym zobaczyć lub móc zrobić, ale nie uważam tego za słabość, a jedynie za brakującą funkcję.

![](../images/ft_chinaMigration.png)

*Przykład: Siła przyciągania miast i migracje wewnętrzne w Chinach.*

**QGIS**: Jakie koncepcje lub funkcje najbardziej lubisz w QGIS?

**Steven**: Jest mnóstwo funkcji, które nazwałbym ratunkiem w trudnych chwilach! Ale przede wszystkim Quick OSM i narzędzie Georeferencja zaoszczędziły mi mnóstwo czasu, co jest absolutnie niezbędne, gdy terminy są napięte. A w pracy w redakcji to zwykle 90% czasu.

![](../images/ft_china_henanGuangdong.png)

*Przykład: Siła przyciągania miast i migracje wewnętrzne w Chinach. Widoki szczegółowe.*

**QGIS**: Jakich funkcji lub możliwości najbardziej brakuje ci w QGIS? Czy masz listę brakujących funkcji, które bardzo by ci pomogły, gdyby zostały wdrożone?

**Steven**: Kilka rzeczy, które chciałbym zobaczyć w przyszłych wersjach, to\...

Obsługa krzywych Béziera — byłaby szczególnie przydatna w połączeniu z narzędziem Georeferencja. Wiem, że istnieje wtyczka do splajnów, ale nie daje tak pełnej kontroli jak krzywa Béziera.

Możliwość zapisywania obrazów o większych rozmiarach. Obecnie tylko w ten sposób mogę utworzyć wycinek pliku NMT z georeferencją, by przenieść go do Blendera. Jednak rozmiar obrazu jest ograniczony rozmiarem ekranu. Gdybym miał w QGIS wczytany plik NMT o rozmiarze 8,000 pikseli, chciałbym móc wyeksportować wycinek o rozmiarze większym niż mój ekran, na przykład do wykorzystania w filmie HD.

**QGIS**: Jeśli brakuje ci w QGIS pewnych funkcji, które ułatwiłyby ci pracę — czy rozważyłbyś samodzielne ulepszenie QGIS (przez programowanie w rdzeniu QGIS lub tworzenie wtyczek w Pythonie) albo zatrudnienie programisty QGIS, który wdrożyłby dla ciebie brakującą funkcję? A może zamiast tego poszukałbyś innych narzędzi, by uzupełnić ten brak?

**Steven**: Z pewnością nie mam umiejętności potrzebnych, by samemu to zaprogramować. Dość sprawnie posługuję się językiem Javascript, ale z Pythonem miałbym trudności. Chętnie zatrudniłbym programistę, żeby wdrożył potrzebne funkcje, ale niestety nie dysponuję żadnym budżetem, więc radzę sobie, korzystając z innych narzędzi.

![](../images/ft_us_broadband_internet_subscription.png)

*Przykład: Odsetek gospodarstw domowych z abonamentem na szerokopasmowy dostęp do internetu w USA.*

**QGIS**: Porozmawiajmy o doświadczeniach użytkowników — zespół QGIS zdaje sobie sprawę, że wiele elementów interfejsu (okna dialogowe, panele itp.) można znacznie ulepszyć. Czy możesz nam krótko powiedzieć, gdzie widzisz największy potencjał do gruntownej przebudowy interfejsu?

**Steven**: Myślę, że główne narzędzia są w porządku takie, jakie są — gdy się je pozna, ich obsługa jest dość oczywista. Jednak nieco frustruje mnie szukanie wtyczki po jej zainstalowaniu. Wtyczki albo tworzą własne menu (MMQGIS), albo znajdują się w jednym z menu (Georeferencja), albo tworzą własną ikonę (threejs). Przydałoby się okno wtyczek ze wszystkimi zainstalowanymi wtyczkami. To również nie jest problem, który przekreślałby korzystanie z QGIS, ale byłoby to łatwiejsze niż szukanie w kilku różnych miejscach.

**QGIS**: Dziękujemy za poświęcony czas oraz za twoją pracę nad promowaniem i dokumentowaniem sposobów pracy w QGIS!

![](../images/ft_potrait_steve_bernard.jpg)

*Portret Steve’a Bernarda. Redaktor ds. projektowania interaktywnego w Financial Times.*

**Steven**: Cała przyjemność po mojej stronie, mam niemal misyjny zapał do QGIS! Stąd [31 samouczków wideo](https://t.co/6aTE6G8h0T) i zawsze chętnie go popularyzuję.

Pytania do wywiadu przygotowali A. Neumann i T. Sutton. Kwiecień 2016.

{{<content-end >}}
