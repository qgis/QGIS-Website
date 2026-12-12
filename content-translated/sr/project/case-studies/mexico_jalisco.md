---
HasBanner: false
archived: true
date: 2010-07-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/mexico_jalisco1.jpg
title: Rad sa QGIS-om u infrastrukturi prostornih podataka Haliska u Meksiku
type: case-study

---
{{<content-start >}}
# Rad sa QGIS-om u infrastrukturi prostornih podataka Haliska u Meksiku
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. jul 2010.</span>
</p>

Instituto de Información Territorial del Estado de Jalisco je državna organizacija osnovana 1998. za razmenu geografskih informacija između državnih agencija Haliska u Meksiku.

<figure>
<img src="../images/mexico_jalisco1.jpg" class="align-right" alt="mexico_jalisco1.jpg" />
<figcaption>Istraživanje podataka u onlajn pregledaču</figcaption>
</figure>

Tokom godina ustanova je prikupila mnoštvo podataka u formatima SHP, DWG, DXF, GeoTIFF, ECW i drugim. Želeli smo da sve informacije budu dostupne, organizovane i u zajedničkom formatu kako bismo ih pružali i prikazivali preko interneta.

<figure>
<img src="../images/mexico_jalisco2.jpg" class="align-right" alt="mexico_jalisco2.jpg" />
<figcaption>Povezivanje sa infrastrukturom prostornih podataka preko WMS-a</figcaption>
</figure>

Tako je razvijen Sistema de Información Territorial Estatal en Línea, sa glavnim ciljem izgradnje infrastrukture prostornih podataka koja državnim agencijama omogućava razmenu ovih informacija i uključivanje u njihove projekte, poput zdravstva, bezbednosti ili mobilnosti.
## Odluka za QGIS
Odlučio sam da koristim Mapserver i PostgreSQL sa proširenjem PostGIS kako bismo naše satelitske snimke, ortofoto snimke, digitalne modele visina i vektorske podatke pružali putem veb servisa karata, smatrajući da će bilo koja aplikacija moći da koristi naše servise. Međutim, problem je bio u tome što mnoge komercijalne i besplatne aplikacije ne rade u skladu sa OGC standardima, naročito sa WFS-om. Posle isprobavanja mnogih geografskih informacionih sistema shvatio sam da je QGIS jedini koji se uspešno povezuje sa WMS, WCS i WFS servisima.
## Za šta koristimo QGIS
Unutar organizacije koristimo QGIS za proveru rasterskih i vektorskih podataka ustanova pre objavljivanja, a posle njihove integracije ponovo smo ga koristili za proveru veb servisa koje smo napravili. Takođe smo u QGIS-u sproveli mnoge prostorne analize, preuzimajući podatke direktno iz naše prostorne baze PostgreSQL, a zatim smo rezultate izvozili kao shapefile datoteke.

<figure>
<img src="../images/mexico_jalisco3.jpg" class="align-right" alt="mexico_jalisco3.jpg" />
<figcaption>Povezivanje sa infrastrukturom prostornih podataka putem WFS-a</figcaption>
</figure>

Podstičemo korisnike da preuzmu QGIS i direktno se povežu sa našim sistemom Sistema de Información Territorial Estatal en Línea, prvenstveno zato što u potpunosti podržava OGC standarde i ima mnoge zanimljive mogućnosti, poput alatki za geoobradu koje im omogućavaju da sprovode analize koje ih zanimaju, i sve to potpuno besplatno.
## Zaključak
Ovaj projekat, kao tehnološka komponenta infrastrukture prostornih podataka, predstavljen je kao studija primene PostGIS-a. Moram reći da je rad sa otvorenim kodom u svim fazama našeg sistema bio zadovoljavajući i pouzdan — najbolje rešenje koje smo pronašli za deljenje naših geografskih informacija.
## Autor
<figure>
<img src="../images/mexico_jaliscoaut.jpg" class="align-left" height="200" alt="mexico_jaliscoaut.jpg" />
<figcaption>Carlos Ruiz</figcaption>
</figure>

Ovaj članak je u julu 2010. priložio IC Carlos Ruiz. Radi kao koordinator projekta u ustanovi Instituto de Información Territorial del Estado de Jalisco u Meksiku.

{{<content-end >}}
