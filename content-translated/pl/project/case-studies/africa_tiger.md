---
HasBanner: false
archived: true
date: 2012-06-30
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/africa_tiger1.jpg
title: 'System obserwacji i informacji o wodach: wykorzystanie danych z obserwacji
  Ziemi do zintegrowanego zarządzania zasobami wodnymi w Afryce'
type: case-study

---
{{<content-start >}}
# System obserwacji i informacji o wodach: wykorzystanie danych z obserwacji Ziemi do zintegrowanego zarządzania zasobami wodnymi w Afryce
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 czerwca 2012</span>
</p>

System obserwacji i informacji o wodach (WOIS) to otwarte oprogramowanie służące do monitorowania, oceny i inwentaryzacji zasobów wodnych w sposób efektywny kosztowo z wykorzystaniem danych z obserwacji Ziemi (EO). WOIS opracowano w ramach projektu TIGER-NET, który jest ważnym elementem inicjatywy TIGER Europejskiej Agencji Kosmicznej (ESA) i którego głównym celem jest wspieranie afrykańskich zdolności do wykorzystywania obserwacji Ziemi w monitorowaniu zasobów wodnych. TIGER-NET ma na celu wspieranie oceny i monitorowania zasobów wodnych z wykorzystaniem danych satelitarnych, od poziomu zlewni po dorzecza transgraniczne, poprzez udostępnienie afrykańskim organom administracji wolnego pakietu oprogramowania o dużych możliwościach wraz ze wsparciem w rozwijaniu kompetencji.
## Opis systemu
WOIS można postrzegać jako wielofunkcyjny system obejmujący przestrzenną bazę danych, narzędzia do pozyskiwania i przetwarzania danych z obserwacji Ziemi (EO) oraz zintegrowane narzędzia i modele wspomagające podejmowanie decyzji, np. modelowanie hydrologiczne oraz narzędzia do wizualizacji i analizy osadzone w GIS. WOIS zaprojektowano w oparciu o QGIS, który pełni funkcję graficznego interfejsu użytkownika (GUI). QGIS wybrano jako centralną platformę integracyjną ze względu na przejrzysty i przystępny interfejs graficzny, silną społeczność programistów, łatwość wdrażania dodatkowych funkcji za pomocą wtyczek w Pythonie oraz wysoki poziom interoperacyjności z głównymi formatami danych GIS dzięki wykorzystaniu biblioteki Geospatial Data Abstraction Library (GDAL/OGR).

Ponadto zintegrowany Panel algorytmów, znany wcześniej jako SEXTANTE, umożliwia łatwe włączanie do QGIS algorytmów geoprzetwarzania z różnych aplikacji. Pełni on funkcję wspólnego repozytorium szerokiej gamy algorytmów — zarówno natywnych dla QGIS, jak i importowanych z aplikacji zewnętrznych, takich jak GRASS GIS czy Orfeo Toolbox. Podczas prac nad WOIS do Panelu algorytmów dodano obsługę algorytmów z oprogramowania ESA: BEAM, NEST i Sentinel-1 Toolbox, a także możliwość konfigurowania i uruchamiania modeli hydrologicznych opartych na SWAT. Panel umożliwia również łatwe dodawanie własnych skryptów w R i Pythonie. Dane wejściowe i wyjściowe algorytmów Panelu algorytmów można oceniać za pomocą dostępnych w QGIS funkcji wczytywania i zapisywania danych, renderowania oraz tworzenia map.

Kluczową zaletą Panelu algorytmów jest możliwość płynnego korzystania z funkcji różnych dostawców algorytmów do przetwarzania i analizy danych. Pozwala to tworzyć modele automatycznego przetwarzania, a za pomocą wtyczki QGIS opracowanej w ramach projektu TIGER-NET — łączyć kolejno algorytmy różnych dostawców w łańcuchy przetwarzania obsługiwane przez kreatory. Funkcję tę wykorzystano do utworzenia biblioteki ustandaryzowanych procedur przetwarzania (wraz z instrukcjami), służących do wykonywania typowych, lecz złożonych zadań związanych z analizą danych z obserwacji Ziemi w gospodarowaniu zasobami wodnymi.

<figure>
<img src="../images/africa_tiger1.jpg" class="align-center" style="width:100.0%" alt="africa_tiger1.jpg" />
<figcaption>Graficzny interfejs użytkownika WOIS z wbudowaną biblioteką procedur przetwarzania (pośrodku) i procedurą przetwarzania obsługiwaną przez kreator (po prawej)</figcaption>
</figure>

Operacyjne i praktyczne zastosowanie WOIS do wspierania zintegrowanego gospodarowania zasobami wodnymi w Afryce zaprezentowano na przykładzie serii demonstracji dostosowanych do potrzeb poszczególnych użytkowników, obejmujących szeroki zakres zagadnień i produktów informacyjnych. Dotyczą one: jakości wody w jeziorach; monitorowania powodzi; degradacji gruntów i charakterystyki pokrycia terenu; kartowania zbiorników wodnych oraz modelowania hydrologicznego. Demonstracje te składają się z kilku etapów. Najpierw opracowuje się dostosowane do potrzeb, kompleksowe procedury przetwarzania dla zamówionych produktów i zastosowań. Następnie procedury te wykorzystuje się do wytwarzania produktów dla rozległych obszarów i długich okresów, zgodnie z potrzebami użytkowników. Na ostatnim etapie, w ścisłym dialogu z użytkownikami, ocenia się zarówno procedury przetwarzania (tj. ich stabilność, wydajność i łatwość obsługi), jak i uzyskane produkty.

<figure>
<img src="../images/africa_tiger2.jpg" class="align-center" style="width:100.0%" alt="africa_tiger2.jpg" />
<figcaption>Monitorowanie powodzi na równinie zalewowej Caprivi w Namibii z wykorzystaniem danych Sentinel-1.</figcaption>
</figure>

## Wnioski
Prace nad WOIS stanowią udany przykład modelu rozwoju opartego na współpracy i potrzebach użytkowników. Funkcje systemu projektowano, rozwijano i oceniano na przykładach wskazanych przez użytkowników, aby wykazać rzeczywisty wpływ systemu na usprawnienie gospodarki wodnej i planów zintegrowanego gospodarowania zasobami wodnymi. WOIS wdrożono już w głównych afrykańskich instytucjach zarządzających dorzeczami, w kilku afrykańskich ministerstwach i agencjach, a także w organizacjach badawczych i humanitarnych. System będzie zatem nadal rozwijany w odpowiedzi na kolejne potrzeby użytkowników dotyczące nowych funkcji i ulepszeń funkcjonalnych, a także w związku z ogólnym doskonaleniem oprogramowania, algorytmów i metod.

Szczególny nacisk zostanie położony na zapewnienie obsługi i wdrożenie możliwości przetwarzania danych z nowego systemu satelitarnego Sentinel poprzez zintegrowanie pakietów narzędzi ESA Sentinel z WOIS i opracowanie odpowiednich procedur wytwarzania produktów. Kolejne wydanie WOIS (planowane na drugą połowę kwietnia 2015 r.) będzie już zawierać Sentinel-1 Toolbox oraz szereg procedur przetwarzania wykorzystujących ten nowy zestaw danych radarowych do monitorowania powodzi, kartowania zbiorników wodnych itp. Dzięki temu WOIS stanie się w pełni operacyjnym systemem monitorowania. Udostępniając ten rozbudowany i rozszerzalny system, niewymagający opłat licencyjnych, a także kontynuując działania służące budowaniu kompetencji i szkolenia, projekt dąży do stworzenia podstaw do rozszerzenia wdrożeń, tj. objęcia nimi kolejnych krajów i regionów w Afryce i poza nią.
## Odniesienia
- Bauer-Gottwein, P., Jensen, I. H., Guzinski, R., Bredtoft, G. K. T., Hansen, S., & Michailovsky, C. I. (2015). Operacyjne prognozowanie przepływu rzecznego w zlewniach o słabej sieci pomiarowej: studium przypadku dorzecza Kavango. Hydrology and Earth System Sciences, 19(3), 1469-1485.
- Guzinski, R.; Kass, S.; Huber, S.; Bauer-Gottwein, P.; Jensen, I.H.; Naeimi, V.; Doubkova, M.; Walli, A.; Tottrup, C. Umożliwienie wykorzystania danych z obserwacji Ziemi do zintegrowanego gospodarowania zasobami wodnymi w Afryce za pomocą systemu Water Observation and Information System. Remote Sens. 2014, 6, 7819-7839.
- Walli, A., Tottrup, C., Naeimi, V., Bauer-Gottwein, P., Bila, M., Mufeti, P., Tumbulto, J.W., Rajah, C., Moloele, L.S. & Koetz, B. "TIGER-NET---Tworzenie możliwości wykorzystania obserwacji Ziemi do zintegrowanego gospodarowania zasobami wodnymi w Afryce", zaprezentowano na sympozjum ESA Living Planet, Edynburg, Wielka Brytania, 11--13 września 2013.

## Linki
- Więcej informacji o oprogramowaniu WOIS i projekcie TIGER-NET można znaleźć na stronie internetowej projektu: www.tiger-net.org
- Więcej informacji o inicjatywie TIGER prowadzonej przez ESA można znaleźć na stronie internetowej inicjatywy: <http://www.tiger.esa.int/>. WOIS można pobrać (po rejestracji) ze strony TIGER (<http://www.tiger.esa.int/page_eoservices_wois.php>), a kod źródłowy opracowanych wtyczek, skryptów, modeli i procedur przetwarzania jest dostępny na stronie projektu w serwisie GitHub (<https://github.com/TIGER-NET>)
- Więcej informacji o nowych satelitach Sentinel można znaleźć na stronie internetowej ESA: <http://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Overview4>

### Autor
Autorem artykułu jest Radoslaw Guzinski (programista oprogramowania WOIS), a w jego powstaniu uczestniczyły zespoły techniczne TIGER-NET z DHI-GRAS (www.dhi-gras.com), GeoVille (www.geoville.com), uczelni technicznych w Wiedniu (<http://rs.geo.tuwien.ac.at/>) i Kopenhadze (<http://www.env.dtu.dk/>), a także z Europejskiej Agencji Kosmicznej ( www.esa.int).

{{<content-end >}}
