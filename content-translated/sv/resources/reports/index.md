---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Rapporter
type: page

---
{{<content-start >}}
# Dagliga rapporter
Vi skapar dagligen rapporter för att övervaka statusen för QGIS Server.
## OGC-certifiering
QGIS Server 3.28 är för närvarande certifierad för WMS 1.3.0 (se [OGC:s referensimplementation](http://www.opengeospatial.org/resource/products)).

![](qgis_server_wms_ogc_badge.png)

För att upptäcka regressioner körs OGC-tester dagligen på grenen **master**. Rapporter skapas för flera OGC-testsviter:
- WMS 1.3.0: http://test.qgis.org/ogc_cite/wms_130/
- OGC API Features (även kallat WFS 3): http://test.qgis.org/ogc_cite/ogcapif/
- WFS 1.1.0: http://test.qgis.org/ogc_cite/wfs_110/

De senaste rapporterna är [WMS 1.3.0](http://test.qgis.org/ogc_cite/wms_130/latest/report.html) och [WFS 1.1.0](http://test.qgis.org/ogc_cite/wfs_110/latest/report.html).
## Prestanda
För närvarande finns två verktyg för att testa prestanda och skapa prestandarapporter.

Det första är [MS-Perfs](https://github.com/camptocamp/ms_perfs), som stöder jämförelser mellan QGIS Server och andra kartservrar, exempelvis GeoServer och MapServer. Rapporter skapas varje vecka och finns [här](http://test.qgis.org/perf_test/ms_perf/).

Det andra är [Graffiti](https://github.com/pblottiere/graffiti), som kan jämföra versioner av QGIS Server och/eller särskilda projektalternativ, exempelvis parallell rendering och tillitsalternativet. Rapporter skapas också dagligen och finns [här](http://test.qgis.org/perf_test/graffiti/). [QGIS-Server-PerfSuite](https://github.com/Oslandia/QGIS-Server-PerfSuite) tillhandahåller infrastrukturen för att köra Graffiti i kontinuerlig integration.
## Säkerhet
En övergripande bild av vår säkerhet finns i [OpenSSF Scorecard-rapporten](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Detta ger en snabb överblick över bästa praxis i QGIS-projektet. Vissa metoder, som fuzztestning och låsta beroenden, är dock inte tillämpliga på ett grafiskt skrivbordsgränssnitt.

Säkerhetsarbete pågår ständigt. Mer information finns på [vår särskilda sida](/resources/support/security/).

{{<content-end >}}
