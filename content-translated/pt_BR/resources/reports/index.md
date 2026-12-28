---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Relatórios
type: page

---
{{<content-start >}}
# Reportagens diárias
Geramos relatórios diariamente para monitorar o status do QGIS Server.
## Certificado OGC
O QGIS Server 3.28 está atualmente certificado para WMS 1.3.0 (consulte a [Implementação de Referência OGC](http://www.opengeospatial.org/resource/products)).

![](qgis_server_wms_ogc_badge.png)

Para detectar regressões, os testes OGC são executados diariamente na ramificação **master**. Os relatórios são gerados para vários conjuntos de testes OGC:
- WMS 1.3.0 : http://test.qgis.org/ogc_cite/wms_130/
- OGC API Features (também conhecido como WFS 3) : http://test.qgis.org/ogc_cite/ogcapif/
- WFS 1.1.0 : http://test.qgis.org/ogc_cite/wfs_110/

Os relatórios mais recentes são [WMS 1.3.0](http://test.qgis.org/ogc_cite/wms_130/latest/report.html) e [WFS 1.1.0](http://test.qgis.org/ogc_cite/wfs_110/latest/report.html).
## Atuação
No momento, duas ferramentas estão disponíveis para testar e gerar relatórios de desempenho.

A primeira é o [MS-Perfs](https://github.com/camptocamp/ms_perfs), que suporta a comparação do QGIS Server com outros servidores de mapas (como GeoServer ou MapServer). Os relatórios são gerados semanalmente e estão disponíveis [aqui](http://test.qgis.org/perf_test/ms_perf/).

A segunda é o [Graffiti](https://github.com/pblottiere/graffiti), que suporta a comparação de versões do QGIS Server e/ou opções específicas de projeto (renderização paralela, opção de confiança e assim por diante). Os relatórios também são gerados diariamente e estão disponíveis [em](http://test.qgis.org/perf_test/graffiti/). Observe que o [QGIS-Server-PerfSuite](https://github.com/Oslandia/QGIS-Server-PerfSuite) fornece a infraestrutura de implantação para executar o Graffiti em integração contínua.
## Segurança
Uma visão geral global da nossa segurança pode ser encontrada usando a [ferramenta de relatórios OpenSSF Scorecard](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Isso fornece uma visão geral rápida das práticas recomendadas usadas no projeto QGIS. No entanto, algumas práticas não são aplicáveis a uma GUI de desktop, como testes Fuzz ou Dependências Fixadas.

A segurança é um processo permanente, mais detalhes sobre nossa abordagem de segurança estão disponíveis em [nossa página dedicada](/resources/support/security/).

{{<content-end >}}
