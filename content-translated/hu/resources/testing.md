---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Tesztelés
type: page

---
{{<content-start >}}
# Tesztek
## Continuous Integration Tests
Mind a QGIS asztali, mind a szerver kiadása szigorúan tesztelt. Minden egyes pull request (azaz kód-hozzájárulás) a QGIS-hez automatizált folyamatos integrációs teszteken megy keresztül (github munkafolyamatok). A QGIS Szerver platformunkat az OGC megfelelőségi tesztcsomagunkkal teszteljük.

[![Tests](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush) [![Docker Automated Build](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

A tesztkészletekkel kapcsolatos megjegyzéseket lásd a dokumentációnk [Unit tesztelés](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) fejezetében.
## OGC-megfelelőség
További információkért és a tesztek saját futtatására vonatkozó megjegyzésekért lásd az [OGC megfelelőségi tesztelési dokumentációt](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html).

*Please note that the OGC testing server is temporarily unavailable due to an ongoing migration. Thank you for your patience and understanding.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="OGC Cite tests" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WMS 1.3.0 Tests" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WFS 1.1.0 Tests" >}}

{{<content-end >}}
