---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Raporty
type: page

---
{{<content-start >}}
# Raporty dzienne
Codziennie generujemy raporty, aby monitorować stan QGIS Server.
## Certyfikacja OGC
QGIS Server 3.28 ma obecnie certyfikat zgodności z WMS 1.3.0 (zobacz [implementację referencyjną OGC](http://www.opengeospatial.org/resource/products)).

![](qgis_server_wms_ogc_badge.png)

Aby wykrywać regresje, codziennie uruchamiamy testy OGC na gałęzi **master**. Raporty są generowane dla kilku zestawów testów OGC:
- WMS 1.3.0 : http://test.qgis.org/ogc_cite/wms_130/
- OGC API Obiekty (znane też jako WFS 3) : http://test.qgis.org/ogc_cite/ogcapif/
- WFS 1.1.0 : http://test.qgis.org/ogc_cite/wfs_110/

Najnowsze raporty to [WMS 1.3.0](http://test.qgis.org/ogc_cite/wms_130/latest/report.html) i [WFS 1.1.0](http://test.qgis.org/ogc_cite/wfs_110/latest/report.html).
## Wydajność
Obecnie dostępne są dwa narzędzia do testowania wydajności i generowania raportów.

Pierwszym z nich jest [MS-Perfs](https://github.com/camptocamp/ms_perfs), które umożliwia porównywanie QGIS Server z innymi serwerami mapowymi (takimi jak GeoServer czy MapServer). Raporty są generowane co tydzień i dostępne [tutaj](http://test.qgis.org/perf_test/ms_perf/).

Drugim jest [Graffiti](https://github.com/pblottiere/graffiti), które umożliwia porównywanie wersji QGIS Server i/lub określonych ustawień projektu (renderowania równoległego, opcji zaufania itd.). Raporty są również generowane codziennie i dostępne [tutaj](http://test.qgis.org/perf_test/graffiti/). Warto zauważyć, że [QGIS-Server-PerfSuite](https://github.com/Oslandia/QGIS-Server-PerfSuite) zapewnia infrastrukturę wdrożeniową do uruchamiania Graffiti w ramach ciągłej integracji.
## Bezpieczeństwo
Ogólny przegląd naszego bezpieczeństwa można uzyskać za pomocą [narzędzia raportującego OpenSSF Scorecard](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Pozwala to szybko zapoznać się z najlepszymi praktykami stosowanymi w projekcie QGIS. Niektóre praktyki, takie jak testy fuzzingowe czy przypięte zależności, nie mają jednak zastosowania do interfejsu graficznego aplikacji desktopowej.

Dbanie o bezpieczeństwo to ciągły proces. Więcej szczegółów o naszym podejściu do bezpieczeństwa można znaleźć na [poświęconej mu stronie](/resources/support/security/).

{{<content-end >}}
