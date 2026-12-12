---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Извештаји
type: page

---
{{<content-start >}}
# Dnevni izveštaji
Svakodnevno generišemo izveštaje radi praćenja stanja QGIS Server-a.
## OGC sertifikacija
QGIS Server 3.28 trenutno je sertifikovan za WMS 1.3.0 (pogledajte [OGC referentnu implementaciju](http://www.opengeospatial.org/resource/products)).

![](qgis_server_wms_ogc_badge.png)

Radi otkrivanja regresija OGC testovi svakodnevno se izvršavaju na grani **master**. Izveštaji se generišu za više OGC skupova testova:
- WMS 1.3.0 : http://test.qgis.org/ogc_cite/wms_130/
- OGC API Features (poznat i kao WFS 3): http://test.qgis.org/ogc_cite/ogcapif/
- WFS 1.1.0 : http://test.qgis.org/ogc_cite/wfs_110/

Najnoviji izveštaji su [WMS 1.3.0](http://test.qgis.org/ogc_cite/wms_130/latest/report.html) i [WFS 1.1.0](http://test.qgis.org/ogc_cite/wfs_110/latest/report.html).
## Performanse
Trenutno su dostupne dve alatke za testiranje i izveštavanje o performansama.

Prva je [MS-Perfs](https://github.com/camptocamp/ms_perfs), za poređenje QGIS Server-a sa drugim serverima karata, poput GeoServer-a ili MapServer-a. Izveštaji se generišu nedeljno i dostupni su [ovde](http://test.qgis.org/perf_test/ms_perf/).

Druga je [Graffiti](https://github.com/pblottiere/graffiti), za poređenje QGIS Server verzija i/ili određenih opcija projekta, poput paralelnog iscrtavanja i poverenja. Izveštaji se generišu svakodnevno i dostupni su [ovde](http://test.qgis.org/perf_test/graffiti/). [QGIS-Server-PerfSuite](https://github.com/Oslandia/QGIS-Server-PerfSuite) obezbeđuje infrastrukturu za pokretanje Graffiti-ja u kontinualnoj integraciji.
## Bezbednost
Opšti pregled bezbednosti dostupan je pomoću [OpenSSF Scorecard izveštaja](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Daje brz pregled najboljih praksi QGIS projekta. Neke prakse, poput Fuzz testiranja ili fiksiranih zavisnosti, ipak nisu primenljive na desktop grafički interfejs.

Bezbednost je stalan proces. Detalji našeg pristupa nalaze se na [posebnoj stranici](/resources/support/security/).

{{<content-end >}}
