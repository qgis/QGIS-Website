---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Testowanie
type: page

---
{{<content-start >}}
# Testy
## Testy ciągłej integracji
Zarówno QGIS Desktop, jak i QGIS Server są rygorystycznie testowane. Każda propozycja zmian (tj. wkład w kod) w QGIS przechodzi automatyczne testy kompilacji w ramach ciągłej integracji (przepływy pracy GitHub). Nasza platforma QGIS Server jest testowana za pomocą naszego zestawu testów zgodności ze standardami OGC.

[![Testy](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush) [![Automatyczna kompilacja Docker](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

Informacje o zestawie testów znajdziesz w sekcji [Testy jednostkowe](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) w naszej dokumentacji.
## Zgodność ze standardami OGC
Więcej informacji oraz wskazówki dotyczące samodzielnego uruchamiania tych testów znajdziesz w [dokumentacji testów zgodności ze standardami OGC](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html).

*Uwaga: serwer testów OGC jest tymczasowo niedostępny z powodu trwającej migracji. Dziękujemy za cierpliwość i wyrozumiałość.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="Testy OGC Cite" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="Testy WMS 1.3.0" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="Testy WFS 1.1.0" >}}

{{<content-end >}}
