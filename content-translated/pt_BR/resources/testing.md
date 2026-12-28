---
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Testando
type: page

---
{{<content-start >}}
# Testes
## Testes de Integração Contínua
Tanto o QGIS Desktop quanto o QGIS Server são testados rigorosamente. Cada solicitação depull (ou seja, contribuição de código) para o QGIS passa por testes automatizados de compilação de Integração Contínua (fluxos de trabalho do GitHub). Nossa plataforma QGIS Server é testada usando nossa suíte de testes de conformidade OGC.

[![Testes](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml/badge.svg)](https://github.com/qgis/QGIS/actions/workflows/run-tests.yml?query=branch%3Amaster+event%3Apush) [![Build Automatizado do Docker](https://img.shields.io/docker/automated/qgis/qgis.svg)](https://hub.docker.com/r/qgis/qgis/tags)

Consulte [Teste de unidade](https://docs.qgis.org/testing/en/docs/developers_guide/unittesting.html) em nossa documentação para notas sobre a suíte de testes.
## Conformidade OGC
Consulte a [documentação de testes de conformidade OGC](https://docs.qgis.org/testing/en/docs/developers_guide/ogcconformancetesting.html) para obter mais informações e notas sobre como executar esses testes por conta própria.

*Observe que o servidor de testes OGC está temporariamente indisponível devido a uma migração em andamento. Obrigado pela sua paciência e compreensão.*

{{<button class="is-primary1 is-small" link="#" disabled="true" text="Testes OGC Cite" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="Testes WMS 1.3.0" >}}

{{<button class="is-primary1 is-small" link="#" disabled="true" text="Testes WFS 1.1.0" >}}

{{<content-end >}}
