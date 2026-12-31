---
draft: false
sidebar: true
subtitle: ''
title: Integritetspolicy
type: page

---
{{<content-start >}}
# Vår integritetspolicy
## Instrumentpanel för QGIS-flöden och analys
På **QGIS instrumentpanel för flödesanalys** ([https://analytics.qgis.org](https://analytics.qgis.org)) samlas minimala, icke identifierande användningsdata in för att förbättra QGIS-projektet. När QGIS söker efter nyheter på [QGIS Feed-webbplatsen](https://feed.qgis.org) registreras följande information:
- **Datum för begäran** (avrundat till närmaste dag)
- **QGIS-version** som används
- **Användarens land** (avgörs utifrån IP-adressen, som omedelbart förkastas)
- **Operativsystemets plattform**

Ingen beständig eller personligt identifierbar information lagras eller delas. IP-adressen används bara för att avgöra landet och sparas inte. Data sammanställs varje timme i tabeller efter datum, land, QGIS-version och plattform. Det hjälper QGIS-teamet att förstå användningsmönster och prioritera utvecklingsarbetet.

**Deltagandet är frivilligt:** Användare kan när som helst inaktivera nyhetsflödet i QGIS.

Vid frågor eller funderingar, kontakta QGIS-projektets styrgrupp på [info@qgis.org](mailto:info@qgis.org).
## Instrumentpanel för analys av QGIS-insticksmoduler
**Analysinstrumentpanelen för QGIS-insticksmoduler** ([https://plugins-analytics.qgis.org](https://plugins-analytics.qgis.org)) samlar in minimala, icke identifierande data när en insticksmodul hämtas från QGIS insticksmodulhanterare eller [QGIS webbplats för insticksmoduler](https://plugins.qgis.org). Följande information registreras:
- **Datum för hämtning** (avrundat till närmaste dag)
- **Version av insticksmodulen** som hämtats
- **Användarens land** (avgörs utifrån IP-adressen, som omedelbart förkastas)

Ingen beständig eller personligt identifierbar information lagras eller delas. IP-adressen används bara för att avgöra landet och sparas inte.
- **Hämtningsaktivitet** har registrerats sedan **16 juli 2024**
- **Statistik per land** har samlats in sedan **30 maj 2024**

Insticksmodulernas popularitet beräknas med formeln:
```
downloads * (1 + (rating_score / (rating_votes + 0.01) / 3))
```
Dessa data hjälper QGIS-teamet att förstå hur insticksmoduler används och förbättra deras ekosystem.

Vid frågor eller funderingar, kontakta QGIS-projektets styrgrupp på [info@qgis.org](mailto:info@qgis.org).

{{<content-end >}}
