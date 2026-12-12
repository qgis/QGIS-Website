---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Testiranje
type: page

---
{{<content-start >}}
# Testovi
## Testovi kontinuirane integracije
I QGIS Desktop i QGIS Server temeljno se testiraju. Svaki zahtev za uključivanje koda u QGIS prolazi automatizovane provere izgradnje u kontinuiranoj integraciji, kroz GitHub tokove rada. Naša QGIS Server platforma proverava se skupom testova usaglašenosti sa OGC-om.

[![Testovi](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush) [![Automatska Docker izgradnja](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

Napomene o skupu testova nalaze se u odeljku [Jedinično testiranje](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) naše dokumentacije.
## Usaglašenost sa OGC-om
Dodatne informacije i uputstva za samostalno pokretanje ovih testova nalaze se u [dokumentaciji za ispitivanje usaglašenosti sa OGC-om](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html).

*Server za OGC testiranje trenutno nije dostupan zbog migracije koja je u toku. Hvala na strpljenju i razumevanju.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="OGC CITE testovi" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WMS 1.3.0 testovi" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WFS 1.1.0 testovi" >}}

{{<content-end >}}
