---
draft: 'true'

---
# Tworzenie mapy szlaku Fundy Footpath w QGIS
![](./images/canada_brunswick1.jpg){.align-left}

Fundy Footpath to pieszy szlak turystyczny biegnący przez dzikie tereny wzdłuż wybrzeża zatoki Fundy w kanadyjskiej prowincji Nowy Brunszwik. Jest członkiem założycielem [Rezerwatu Biosfery UNESCO Fundy](http://fundy-biosphere.ca/en/about-us/the-reserve) i jest powiązany z [NB Trails Council Inc.](http://www.sentiernbtrail.com/) oraz szlakiem Trans Canada Trail. Szlak prowadzi wędrowców przez nadmorski las akadyjski — obszar o najwyższych pływach na świecie, ze starodrzewami oraz szeregiem rzadkich i unikalnych gatunków flory i fauny.

Szlak został utworzony przez grupę wolontariuszy znaną jako Fundy Hiking Trail Association Inc. (FHTA)(1975), która zajmuje się jego utrzymaniem i promocją. Jako organizacja non-profit FHTA pozyskuje fundusze na swoją działalność ze sprzedaży przewodników zawierających mapę szlaku. W 2011 roku zgłosiłem się do FHTA z propozycją aktualizacji oficjalnej mapy szlaku w ramach wolontariatu. Gdy jako wolontariusz tworzyłem mapę dla organizacji non-profit, QGIS spełnił moje potrzeby zarówno jako narzędzie do edycji danych, jak i do przygotowania końcowego układu mapy. Dzięki moim wysiłkom oraz pracy członków FHTA nowa oficjalna mapa szlaku Fundy Footpath, dołączana do przewodnika, powstała od początku do końca w QGIS.

![Wtyczka Narzędzia GPS w QGIS do zbierania danych](./images/canada_brunswick2.jpg){.align-right}
## Projekt
Proces tworzenia nowej mapy szlaku Fundy Footpath w QGIS można podzielić na trzy odrębne części:
- Zbieranie danych.
- Edycja i przygotowanie danych.
- Opracowanie mapy.

Dane zbierano zarówno za pomocą ręcznych odbiorników GPS, jak i z różnych bezpłatnych źródeł danych. Dane dotyczące szlaku (np. jego oś, lokalizacje miejsc biwakowych i przejścia przez obszary pływowe) zebrano za pomocą odbiornika Garmin GPSMap 60CSX. Następnie przeniesiono te dane z odbiornika GPS do formatu Shapefile w QGIS za pomocą wtyczki GPS. Bezpłatne dane w formatach wektorowych pozyskano następnie ze strony internetowej [Natural Resources Canada (NRCan) CanVec](http://geogratis.cgdi.gc.ca/geogratis/en/product/search.do?id=5460AA9D-54CD-8349-C95E-1A4D03172FDF) oraz z [serwisu internetowego Service New Brunswick (SNB)](http://www.snb.ca/gdam-igec/e/2900e_1.asp).

![Tworzenie mapy szlaku pieszego w QGIS](./images/canada_brunswick3.jpg){.align-right}

Aby przygotować dane do wykorzystania na docelowej mapie, do wykonania poszczególnych zadań użyto następujących narzędzi QGIS:
- Dane zebrane za pomocą GPS oczyszczono przy użyciu paska narzędzi edycji.
- Dane wektorowe pozyskane z NRCan i SNB scalono, poddano zapytaniom i przycięto do obszaru docelowej mapy za pomocą narzędzi wektorowych.
- Plik z danymi rozdzielanymi przecinkami, pozyskany z SNB, zaimportowano do QGIS jako warstwę punktową za pomocą wtyczki Dodaj warstwę tekstową z separatorami. Wtyczki Interpolacja użyto do utworzenia rastra wysokościowego, na podstawie którego następnie utworzono raster cieniowania i warstwę warstwic za pomocą wtyczki narzędzi rastrowych GDAL.

![Mapa szlaku pieszego w kompozytorze wydruków](./images/canada_brunswick4.jpg){.align-right}

Po zebraniu danych wymaganych do utworzenia mapy i przygotowaniu ich w użytecznym formacie rozpoczęto tworzenie ostatecznej mapy. Aby utworzyć mapę turystyczną, nadano danym symbolikę i etykiety za pomocą okna dialogowego właściwości symboliki, a do etykietowania wykorzystano bardzo funkcjonalny mechanizm etykietowania QGIS. Po przygotowaniu etykiet i symboliki uruchomiono kompozytor map, aby utworzyć układ. Dodanie w kompozytorze wydruków przydatnych elementów mapy, takich jak własna strzałka północy i przekrój wysokościowy, było bardzo łatwe. Utworzono dwa układy, ponieważ mapa miała być dwustronna. Po utworzeniu obu układów wyeksportowano je do plików PDF i wysłano do drukarni.
## Wnioski
Mapę turystyczną wydrukowano na wytrzymałym, wodoodpornym papierze, złożono i umieszczono z tyłu nowego wydania przewodnika Fundy Footpath Hiker's Guide Book. QGIS był najlepszym i najbardziej funkcjonalnym wyborem do utworzenia tej mapy. Ponieważ jest wolnym oprogramowaniem, jego cena była odpowiednia dla wolontariusza tworzącego mapę dla organizacji non-profit. Jednak prawdziwą zaletą QGIS było to, że oferował wszystkie funkcje i narzędzia wymagane do stworzenia od początku do końca bardzo użytecznej i szczegółowej mapy turystycznej. Zdecydowanie polecam QGIS zarówno doświadczonym, jak i początkującym użytkownikom GIS.

![Ostateczna mapa szlaku Fundy Footpath wraz z przewodnikiem](./images/canada_brunswick5.jpg){.align-right}
## Linki
- <http://fundy-biosphere.ca/en/about-us/the-reserve>
- <http://www.sentiernbtrail.com>
- <http://www.snb.ca/gdam-igec/e/2900e_1.asp>

## Autor
![Jarrett Totton](./images/canada_brunswickaut.jpg){.align-left height="200px"}

Artykuł nadesłał Jarrett Totton w styczniu 2013 roku. Jarrett jest specjalistą ds. technologii GIS i mieszka w Albercie w Kanadzie.
