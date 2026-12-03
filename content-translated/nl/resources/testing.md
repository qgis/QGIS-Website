---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Testen
type: page

---
{{<content-start >}}
# Testen
## Doorlopende integratie testen (CI-tests)
Zowel QGIS Desktop als QGIS server worden rigoureus getest. Elk pull request (d.i. bijdrage aan de code) voor QGIS ondergaat geautomatiseerde Continuous Integration bouwtesten (GitHub werkstromen). Ons platform voor QGIS Server is getest met ons OGC conforme testpakket.

[![Testen](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush) [![Docker geautomatiseerde bouw](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

Bekijk [Eenheidstesten](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) in onze documentatie voor opmerkingen over het testpakket.
## OGC conformiteit
Bekijk [OGC conformiteit testen documentatie](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html) voor meer informatie en opmerkingen over hoe u deze testen zelf kunt uitvoeren.

*Please note that the OGC testing server is temporarily unavailable due to an ongoing migration. Thank you for your patience and understanding.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="OGC Cite-testen" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WMS 1.3.0-testen" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WFS 1.1.0-testen" >}}

{{<content-end >}}
