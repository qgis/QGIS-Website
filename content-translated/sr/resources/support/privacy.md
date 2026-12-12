---
draft: false
sidebar: true
subtitle: ''
title: Politika privatnosti
type: page

---
{{<content-start >}}
# Naša politika privatnosti
## Kontrolna tabla analitike QGIS vesti
**Kontrolna tabla analitike QGIS vesti** ([https://analytics.qgis.org](https://analytics.qgis.org)) prikuplja minimalne podatke o upotrebi koji ne identifikuju korisnika radi unapređivanja projekta. Kada QGIS proverava vesti na [sajtu QGIS vesti](https://feed.qgis.org), beleže se:
- **Datum zahteva**, zaokružen na najbliži dan
- **Korišćena QGIS verzija**
- **Država korisnika**, određena iz IP adrese koja se odmah odbacuje
- **Platforma operativnog sistema**

Trajne informacije i podaci koji mogu identifikovati osobu ne čuvaju se niti dele. IP adresa koristi se samo za određivanje države i ne zadržava se. Podaci se svakog sata objedinjuju u zbirne tabele po datumu, državi, QGIS verziji i platformi. To pomaže timu da razume upotrebu i odredi razvojne prioritete.

**Učešće je dobrovoljno:** korisnici mogu u svakom trenutku isključiti QGIS vesti.

Za pitanja i nedoumice kontaktirajte upravni odbor QGIS-a na [info@qgis.org](mailto:info@qgis.org).
## Kontrolna tabla analitike QGIS dodataka
**Kontrolna tabla analitike QGIS dodataka** ([https://plugins-analytics.qgis.org](https://plugins-analytics.qgis.org)) prikuplja minimalne neidentifikujuće podatke pri preuzimanju dodatka iz upravljača dodacima ili sa [sajta dodataka](https://plugins.qgis.org). Beleže se:
- **Datum preuzimanja**, zaokružen na najbliži dan
- **Preuzeta verzija dodatka**
- **Država korisnika**, određena iz IP adrese koja se odmah odbacuje

Trajni ili lično identifikujući podaci ne čuvaju se niti dele. IP adresa koristi se samo za određivanje države i ne zadržava se.
- **Aktivnost preuzimanja** beleži se od **16. jula 2024.**
- **Statistika po državama** prikuplja se od **30. maja 2024.**

Popularnost dodatka izračunava se formulom:
```
downloads * (1 + (rating_score / (rating_votes + 0.01) / 3))
```
Ovi podaci pomažu timu da razume korišćenje dodataka i unapredi njihov ekosistem.

Za pitanja i nedoumice obratite se upravnom odboru QGIS-a na [info@qgis.org](mailto:info@qgis.org).

{{<content-end >}}
