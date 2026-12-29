---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Testning
type: page

---
{{<content-start >}}
# Tester
## Tester i kontinuerlig integration
Både QGIS Desktop och QGIS Server testas grundligt. Varje pullbegäran (kodbidrag) till QGIS genomgår automatiserade byggtester i kontinuerlig integration (GitHub-arbetsflöden). QGIS Server testas med vår uppsättning tester för OGC-överensstämmelse.

[![Tester](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush) [![Automatiskt Docker-bygge](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

Se [Enhetstestning](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) i dokumentationen för information om testsviten.
## Överensstämmelse med OGC:s standarder
Se [dokumentationen om OGC-överensstämmelsetester](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html) för mer information och anvisningar om hur du kör testerna själv.

*Observera att OGC-testservern tillfälligt är otillgänglig på grund av en pågående migrering. Tack för ditt tålamod och din förståelse.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="OGC Cite-tester" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WMS 1.3.0-tester" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WFS 1.1.0-tester" >}}

{{<content-end >}}
