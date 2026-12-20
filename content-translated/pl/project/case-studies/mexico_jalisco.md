---
HasBanner: false
archived: true
date: 2010-07-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/mexico_jalisco1.jpg
title: Praca z QGIS w infrastrukturze danych przestrzennych stanu Jalisco w Meksyku
type: case-study

---
{{<content-start >}}
# Praca z QGIS w infrastrukturze danych przestrzennych stanu Jalisco w Meksyku
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 lipca 2010</span>
</p>

Instituto de Información Territorial del Estado de Jalisco to instytucja rządowa założona w 1998 roku w celu wymiany informacji geograficznej między organami administracji stanu Jalisco w Meksyku.

<figure>
<img src="../images/mexico_jalisco1.jpg" class="align-right" alt="mexico_jalisco1.jpg" />
<figcaption>Przeglądanie danych w przeglądarce internetowej instytucji</figcaption>
</figure>

Przez lata instytucja zgromadziła ogromne ilości informacji w różnych formatach, między innymi SHP, DWG, DXF, GeoTIFF i ECW. Chcieliśmy więc, aby wszystkie te informacje były dostępne, uporządkowane i zapisane we wspólnym formacie, co pozwoliłoby je udostępniać i wyświetlać przez internet.

<figure>
<img src="../images/mexico_jalisco2.jpg" class="align-right" alt="mexico_jalisco2.jpg" />
<figcaption>Łączenie się z infrastrukturą danych przestrzennych za pomocą WMS</figcaption>
</figure>

Tak powstał Sistema de Información Territorial Estatal en Línea, którego głównym celem było zbudowanie infrastruktury danych przestrzennych umożliwiającej naszym organom administracji wymianę tego rodzaju informacji na potrzeby własnych projektów dotyczących zdrowia, bezpieczeństwa czy mobilności.
## Wybór QGIS
Zdecydowałem się użyć Mapserver i PostgreSQL z rozszerzeniem PostGIS, aby udostępniać nasze zobrazowania satelitarne, ortofotomapy, numeryczne modele terenu i dane wektorowe za pomocą usług Web Map Service, sądząc, że każda aplikacja będzie mogła korzystać z naszych usług. Problem polegał jednak na tym, że wiele komercyjnych i wolnych aplikacji nie obsługuje standardów OGC, zwłaszcza WFS. Po zapoznaniu się z wieloma systemami informacji geograficznej zdałem sobie sprawę, że QGIS jest jedynym, który potrafi pomyślnie łączyć się z WMS, WCS i WFS.
## Do czego używamy QGIS
W naszej instytucji używamy QGIS do sprawdzania danych rastrowych i wektorowych pochodzących od organów administracji przed ich publikacją, a po ich integracji ponownie używaliśmy go do testowania utworzonych przez nas usług sieciowych. Przeprowadziliśmy też wiele analiz przestrzennych w QGIS, pobierając dane bezpośrednio z naszej przestrzennej bazy danych PostgreSQL, a następnie eksportujemy wyniki do plików Shapefile.

<figure>
<img src="../images/mexico_jalisco3.jpg" class="align-right" alt="mexico_jalisco3.jpg" />
<figcaption>Łączenie się z infrastrukturą danych przestrzennych za pomocą WFS</figcaption>
</figure>

Zachęcamy naszych użytkowników do pobrania QGIS i bezpośredniego łączenia się z naszym Sistema de Información Territorial Estatal en Línea, głównie dlatego, że QGIS w pełni obsługuje standardy OGC i oferuje wiele interesujących funkcji, takich jak narzędzia geoprzetwarzania, które pozwalają im wykonywać interesujące ich analizy — a wszystko to całkowicie bezpłatnie.
## Wnioski
Projekt ten, rozumiany jako technologiczny komponent infrastruktury danych przestrzennych, został uznany za studium przypadku zastosowania PostGIS. Muszę powiedzieć, że korzystanie z otwartego oprogramowania w całym cyklu życia naszego systemu przyniosło satysfakcjonujące rezultaty i okazało się niezawodne — to najlepsze rozwiązanie, jakie znaleźliśmy do udostępniania naszych informacji geograficznych.
## Autor
<figure>
<img src="../images/mexico_jaliscoaut.jpg" class="align-left" height="200" alt="mexico_jaliscoaut.jpg" />
<figcaption>Carlos Ruiz</figcaption>
</figure>

Autorem artykułu, przekazanego w lipcu 2010 roku, jest IC Carlos Ruiz. Pracuje jako koordynator projektu w Instituto de Información Territorial del Estado de Jalisco w Meksyku.

{{<content-end >}}
