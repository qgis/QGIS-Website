---
HasBanner: false
archived: true
date: 2016-10-30
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/poland_ffth/toolbox.png
title: Wykorzystanie QGIS do planowania sieci FTTH/GPON w związku z wdrażaniem Europejskiej
  agendy cyfrowej
type: case-study

---
{{<content-start >}}
# Wykorzystanie QGIS do planowania sieci FTTH/GPON w związku z wdrażaniem Europejskiej agendy cyfrowej
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 października 2016</span>
</p>

## Definicja problemu
W ciągu ostatnich kilku lat wiele krajów UE uruchomiło programy operacyjne służące realizacji Europejskiej agendy cyfrowej (EAC), opracowanej przez Komisję Europejską w 2010 roku. Zgodnie z jej wytycznymi do 2020 roku każdy obywatel Unii Europejskiej powinien mieć dostęp do internetu o przepustowości 30 Mbps, a co najmniej połowa z nich będzie miała dostęp do łączy o przepustowości nie mniejszej niż 100 Mbps.

Polska jest jednym z krajów, w których realizowana jest Agenda. Dzięki funduszom Unii Europejskiej wielu lokalnych operatorów może konkurować z dużymi dostawcami usług telekomunikacyjnych w zakresie szybkiego dostępu szerokopasmowego. Niestety ubieganie się o dofinansowanie wymaga dużego nakładu pracy przy sporządzaniu odpowiedniej dokumentacji, w tym między innymi opracowania map koncepcyjnych planowanej sieci FTTH (światłowód do domu).

Ponadto obecnie nie ma dostępnych narzędzi informatycznych opartych na GIS, które wspierałyby potencjalnych beneficjentów w przygotowaniu dokumentacji. Problem dodatkowo komplikuje fakt, że takie oprogramowanie powinno umożliwiać tworzenie dokumentacji zgodnej ze szczegółowymi wytycznymi programu (np. obowiązkiem podłączenia placówek oświatowych).

Ponieważ mamy bogate doświadczenie w branży telekomunikacyjnej, podmioty ubiegające się o fundusze unijne zwróciły się do nas z prośbą o stworzenie oprogramowania wspierającego opracowanie mapy koncepcyjnej sieci FTTH. Wyniki generowane przez opracowane oprogramowanie miały znacznie przyspieszyć proces przygotowania wniosku.
## Opis rozwiązania
Ze względu na dużą popularność, powszechną dostępność, otwartość oprogramowania i ogromne możliwości funkcjonalne naturalny wydawał się wybór QGIS jako platformy stanowiącej podstawę naszego rozwiązania.

Zgodnie z wytycznymi FTTH Council Europe kluczowe jest przygotowanie w pierwszej kolejności planu uwzględniającego zarówno aspekty techniczne (rozmieszczenie kabli, muf światłowodowych, splitterów), jak i ekonomiczne (zapotrzebowanie), na podstawie rzeczywistych danych o punktach adresowych. Struktura i gęstość zabudowy determinują technologię projektowania sieci GPON (gigabitowej pasywnej sieci optycznej). Aby sprawnie planować topologię sieci, niezbędne są między innymi:
- dostęp do danych GIS,
- automatyzacja przetwarzania danych GIS,
- zastosowanie algorytmów optymalizacji sieci,
- zastosowanie reguł projektowania sieci GPON.

Wszystkie te elementy połączyliśmy na platformie QGIS. Poniżej krótko opisujemy, jak zrealizowaliśmy projekt i jakie elementy funkcjonalne połączyliśmy w jedno rozwiązanie.

Aby osiągnąć nasz cel, oprócz standardowej platformy GIS potrzebowaliśmy kilku komponentów funkcjonalnych:
- GRASS - zbiór algorytmów wektorowych i sieciowych,
- wtyczki QGIS - OpenLayer, QuickOSM, Scipy Point Clustering, WorkContextTracer (nasza wtyczka),
- Projektant modeli QGIS -- narzędzie do graficznego modelowania przepływów,
- SpatiaLite - lokalna baza danych do przechowywania danych wejściowych i wyjściowych.

Całe rozwiązanie opierało się na koncepcji tak zwanych kreatorów, które krok po kroku prowadzą przez proces przygotowania koncepcji technicznej sieci FTTx. Korzystając z Projektanta modeli do \'geoprzetwarzania\', utworzyliśmy modele wymagające od operatora jedynie niezbędnych danych wejściowych. Złożoność algorytmiczną zamknęliśmy w modelach w postaci zaprojektowanego przepływu, który wykorzystuje istniejące algorytmy QGIS i wywołuje skrypty przeznaczone do tego celu.

![](../images/poland_ffth/toolbox.png)

Aby zapobiec mieszaniu się wyników kolejnych analiz, udostępniliśmy wtyczkę WorkContextTracer, która grupuje naszą pracę w tak zwane konteksty pracy.

![](../images/poland_ffth/workorder.png)

Algorytmy sieciowe oparte na funkcjach grafowych dostępnych w GRASS rozszerzono o skrypty telekomunikacyjne. Wprowadziliśmy koncepcję grupowania zapotrzebowania, która umożliwia wykorzystanie zarówno metody k-średnich, jak i metod hierarchicznych do agregowania punktów zapotrzebowania.

Skrypty geoprzetwarzania, korzystając z warstwy trasowania kabli i algorytmu Djikstra, tworzą propozycję trasy kablowej wraz z lokalizacjami węzłów światłowodowych.

Operatorzy potrzebowali również powiązania utworzonych węzłów sieci z punktami adresowymi, aby oszacować koszt każdej gałęzi sieci z osobna. W tym celu stworzyliśmy skrypty, które wykonują tę operację, zapisując wyniki w lokalnej bazie danych SpatiaLite. Dane musiały nadawać się do eksportu do arkusza kalkulacyjnego, więc aby spełnić ten wymóg, wykorzystaliśmy bibliotekę wolnego oprogramowania.
## Jak użytkownicy korzystali z narzędzia do tworzenia planu sieci FTTH/GPON
Użytkownik rozpoczynał pracę od otwarcia nowego kontekstu pracy i wskazania warstwy wejściowej punktów adresowych do analizy. Korzystając ze standardowego interfejsu QGIS, mógł określić zapotrzebowanie w punktach adresowych, a na koniec podać parametry niezbędne do dalszych kroków algorytmu.

![](../images/poland_ffth/step1_inputlayer.png)

Ze względu na brak informacji o istniejącej infrastrukturze technicznej jako warstwę trasowania wykorzystano odpowiednio przefiltrowaną sieć drogową OpenStreet. Algorytmy Scipy, zasilone parametrami wejściowymi, grupowały punkty adresowe w agregaty zapotrzebowania, oznaczając je odrębnymi kolorami wskazującymi przynależność do poszczególnych grup.

![](../images/poland_ffth/step1.png)

Po pogrupowaniu wszystkich punktów adresowych użytkownik uruchamiał kolejne kroki ogólnego planowania sieci, podając warstwy przygotowane w poprzednich krokach oraz warstwę z punktem początkowym sieci GPON.

![](../images/poland_ffth/step1-2_result.png)

Po zakończeniu działania algorytmu w QGIS znajdują się obiekty geometryczne reprezentujące planowane kable i lokalizacje muf światłowodowych. Na podstawie danych o zapotrzebowaniu i topologii sieci w bazie danych zapisywane są dodatkowe informacje, takie jak długość kabla, jego profil czy obszary obsługiwane przez węzły.

![](../images/poland_ffth/step4_results.png)

Na tym etapie użytkownik miał już wszystkie informacje potrzebne do opracowania ogólnej koncepcji technicznej sieci FTTx. Ostatnim krokiem było wygenerowanie arkusza kalkulacyjnego z raportem przedstawiającym wszystkie obliczone dane w kilku różnych ujęciach.

![](../images/poland_ffth/report_generated.png)

![](../images/poland_ffth/report_generated_and_tranformed.png)
## Wnioski
Dzięki wykorzystaniu platformy QGIS oraz możliwości jej rozszerzania udało nam się opracować wolne i otwarte rozwiązanie umożliwiające operatorom telekomunikacyjnym przygotowanie dokumentów niezbędnych do złożenia wniosku o dofinansowanie w ramach unijnego programu realizującego Europejską agendę cyfrową.

Łącząc elastyczne algorytmy wektorowe ze skryptami z zakresu inżynierii telekomunikacyjnej, umożliwiliśmy praktyczne wykorzystanie algorytmów matematycznych do rozwiązywania rzeczywistych problemów związanych z planowaniem sieci telekomunikacyjnych. Użytkownik pracuje na zrozumiałym dla niego zakresie danych (gmina, budynek, droga), natomiast transformacja tych informacji w model matematyczny jest przed nim ukryta.

Użytkownik odniósł wiele praktycznych korzyści:
- Automatyczne opracowywanie planu sieci GPON na podstawie publicznie dostępnych danych i reguł projektowania w technologii GPON.
- Możliwość dostosowania narzędzia do szczegółowych wytycznych programu unijnego w danym kraju.
- Duża dokładność wyników odpowiadających rzeczywistym wymiarom.
- Generowanie danych potrzebnych do ubiegania się o fundusze unijne: mapy koncepcyjnej sieci oraz raportu kabli i muf światłowodowych z przypisaniem obszarów obsługi.
- Możliwość precyzyjnego określenia kosztów budowy i amortyzacji każdej części sieci wraz z obliczeniem kosztu podłączenia każdego punktu adresowego.
- Możliwość nadawania priorytetów punktom adresowym od najbardziej rentownych po nierentowne.
- Możliwość oceny podstawowych wskaźników ekonomicznych, takich jak ROI, NPV.

## Przydatne linki i bibliografia
- <http://europa.eu/rapid/press-release_MEMO-10-200_en.htm> - informacje o Europejskiej agendzie cyfrowej
- <http://www.ftthcouncil.eu/> - strona internetowa FTTH Council Europe
- <https://www.scipy.org/> - strona internetowa projektu SciPy
- <https://ksavinetworkinventory.com/en/download-geospatial-network-inventory-free/>
  - strona internetowa do pobrania narzędzia.

## Autorzy
Rozwiązanie to jest całkowicie bezpłatnym narzędziem o otwartym kodzie źródłowym. Stanowi część większego projektu opartego na platformach QGIS i FreeCAD, przeznaczonego do wykorzystania w branży telekomunikacyjnej.

Autorem tego rozwiązania opartego na QGIS jest Softelnet (<https://www.softelnet.com>), firma tworząca i integrująca oprogramowanie dla branży telekomunikacyjnej od ponad 15 lat.

{{<content-end >}}
