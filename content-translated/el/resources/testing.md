---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Δοκιμή
type: page

---
{{<content-start >}}
# Δοκιμές
## Δοκιμές Συνεχούς Ολοκλήρωσης
Τόσο το QGIS Desktop όσο και ο εξυπηρετητής QGIS ελέγχονται ενδελεχώς. Κάθε pull request (δηλ. συνεισφορά κώδικα) στο QGIS υποβάλλεται σε αυτοματοποιημένες δοκιμές δόμησης Συνεχούς Ολοκλήρωσης (github workflows). Η πλατφόρμα QGIS Server ελέγχεται χρησιμοποιώντας το δικό μας σύνολο δοκιμών συμμόρφωσης OGC.

[![Tests](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush)[![Docker Automated Build](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

Δείτε την [δοκιμή μονάδων](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) στην τεκμηρίωσή μας για σημειώσεις σχετικά με το σύνολο δοκιμών.
## Συμμόρφωση OGC
Δείτε την [τεκμηρίωση δοκιμών συμμόρφωσης OGC](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html) για περισσότερες πληροφορίες και σημειώσεις σχετικά με το πώς να εκτελέσετε αυτές τις δοκιμές μόνοι σας.

*Παρακαλούμε σημειώστε ότι ο OGC testing server είναι προσωρινά μη διαθέσιμος λόγω μιας συνεχούς μετεγκατάστασης. Σας ευχαριστούμε για την υπομονή και την κατανόησή σας.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="OGC Cite δοκιμές" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WMS 1.3.0 Δοκιμές" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="WFS 1.1.0 Δοκιμές" >}}

{{<content-end >}}
