---
HasBanner: false
archived: true
date: 2014-05-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/india_pune1.png
title: Wykorzystanie konsoli Pythona do przygotowania mapy offline z WMS (pobieranie
  kafelków)
type: case-study

---
{{<content-start >}}
# Wykorzystanie konsoli Pythona do przygotowania mapy offline z WMS (pobieranie kafelków)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 maja 2014</span>
</p>

W tym opracowaniu wyjaśniono, jak przygotować mapy offline z WMS/WFS lub dowolnej mapy wczytanej do widoku mapy QGIS, pobierając kafelki za pomocą skryptu w konsoli Pythona. Skrypt generuje również mozaikę wszystkich kafelków do dalszego wykorzystania.

Dostęp do map rastrowych/wektorowych za pośrednictwem usługi Web Mapping Service (WMS) jest bardzo powszechny i wydajny. Ma wiele zalet, takich jak bezpieczeństwo oraz scentralizowane i elastyczne style map. Przykładami są mapy Google, Yahoo, Bing, MODIS, Landsat oraz mapy publikowane przez NASA i NRSC (Indie). Wadą/ograniczeniem WMS jest działanie przez internet lub intranet. Nie zawsze można uzyskać połączenie z internetem, zwłaszcza podczas pomiarów terenowych. Ponadto WMS działa wolno w porównaniu z dowolnym formatem obrazu dostępnym offline, takim jak GeoTiff, jpg, img itp.
## Wykorzystanie QGIS
QGIS udostępnia narzędzie do łączenia się z dowolną usługą WMS i uzyskiwania do niej dostępu. Połączenie WMS opiera się na prostym adresie URL, a po jego nawiązaniu mapę można zobaczyć w widoku mapy QGIS. Jeśli zapiszemy mapę widocznego zasięgu z widoku mapy QGIS jako jpg (Plik \> Zapisz jako obraz), zostanie utworzony plik georeferencyjny zawierający informacje o współrzędnych geograficznych danego obszaru. Na przykład sample.jpg jest mapą, a sample.jpgw zawiera współrzędne. Oznacza to, że pobrany obraz ma georeferencję. Możemy ręcznie pobierać kafelki w układzie siatki i korzystać z nich później offline. Ręczne pobieranie jest możliwe, jeśli obszar jest bardzo mały lub wystarczą obrazy o niskiej rozdzielczości.

<figure>
<img src="../images/india_pune1.png" class="align-left" alt="india_pune1.png" />
<figcaption>QGIS z kafelkami WMS</figcaption>
</figure>

## Konsola Pythona
W „Konsoli Pythona” napisano krótki skrypt, korzystając z pomocy dostępnej w podręczniku PyQGIS Developer Cookbook na oficjalnej stronie internetowej QGIS. Skrypt składa się zasadniczo z 4 następujących elementów:
1. Współrzędne X,Y lewego górnego i prawego dolnego narożnika pierwszego kafelka
2. Rozmiar kafelka do pobrania (np. 0.001 X 0.001 stopni)
3. Liczba kafelków do pobrania (obliczona na podstawie pełnego zasięgu mapy i rozmiaru kafelka)
4. Katalog wyjściowy do przechowywania wynikowych kafelków/plików

Skrypt działa w dwóch prostych pętlach for, które wyznaczają zasięg mapy w widoku mapy QGIS i przechodzą przez wiersze/kolumny. Po ustawieniu zasięgu mapa jest wczytywana w QGIS. Przed zapisaniem mapy jako jpg w katalogu wskazanym przez użytkownika wprowadzono opóźnienie wynoszące 3 sekundy (zależne od połączenia internetowego). Po wykonaniu skryptu wszystkie kafelki utworzone w katalogu można bezpośrednio wczytać w QGIS lub przygotować jedną mozaikę, wybierając Raster \> Różne \> Złącz lub Buduj raster wirtualny (katalog). Oba narzędzia tworzą mozaikę, ale podstawowa różnica polega na tym, że narzędzie Złącz tworzy obraz niezależny od kafelków, natomiast raster wirtualny tworzy odwołania do wszystkich poszczególnych kafelków (kafelki są wymagane).

<figure>
<img src="../images/india_pune2.png" class="align-left" alt="india_pune2.png" />
<figcaption>Skrypt Pythona i katalog, w którym przechowywane są kafelki</figcaption>
</figure>

Ograniczeniem tej metody jest to, że zmiany mapy po stronie serwera nie będą widoczne na mapie offline (pobranej mapie). W takim przypadku użytkownik będzie musiał powtórzyć proces i wygenerować nową mapę offline. Drugim ograniczeniem jest to, że utworzona mapa offline będzie miała format obrazu; nie można jej użyć do tworzenia map tematycznych ani klasyfikacji obrazów. Przy dodatkowym nakładzie pracy niektóre mapy użytkowania terenu można przekształcić do postaci wektorowej, z pewną utratą danych.
## Zakres
Wygenerowana mozaika jest wyłącznie obrazem, nawet jeśli pobrano ją z mapy tematycznej (7-8 kolorów). Za pomocą zaawansowanych narzędzi, takich jak reklasyfikacja czy łączenie warstw/kanałów w stos, raster ten można przekształcić do postaci wektorowej z poligonami. WMS obsługuje szereg żądań, takich jak getcapabilities, getmap, getfeatureinfo itp. Za pomocą getgeatureinfo można pobrać informacje o atrybutach każdego poligonu. Skrypt można przekształcić we wtyczkę, aby mogły z niego korzystać także osoby bez znajomości pisania skryptów.
## Wnioski
Powyższe doświadczenia pokazują, że QGIS można używać na dowolnym poziomie zaawansowania. Mając podstawowe umiejętności programowania, można napisać niewielki skrypt lub wtyczkę, aby poprawić jakość pracy i zaoszczędzić czas. Największą zaletą QGIS jest dostęp z poziomu programu do repozytorium wtyczek tworzonych na całym świecie. PyQGIS Developer Cookbook to znakomite źródło wiedzy przy pisaniu skryptów, a dzięki narzędziom GDAL przetwarzanie danych rastrowych jest teraz znacznie łatwiejsze.
## Autorzy
Artykuł nadesłał w maju 2014 roku Prashant Kadgi, który mieszka w Pune (Indie) i obecnie pracuje jako konsultant w GIS APP Consultancy Services. Od 2009 roku wykorzystuje GIS i RS w NRM, leśnictwie, e-administracji oraz projektach tworzenia oprogramowania w różnych regionach Indii i świata.
- Kontakt: <kadgiprashant@gmail.com>
- Strona internetowa www.gisappco.com (w budowie)

{{<content-end >}}
