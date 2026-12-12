---
draft: 'true'

---
# Rad sa QGIS-om u infrastrukturi prostornih podataka Haliska u Meksiku
Instituto de Información Territorial del Estado de Jalisco je državna organizacija osnovana 1998. za razmenu geografskih informacija između državnih agencija Haliska u Meksiku.

![Istraživanje podataka u mrežnom pregledniku](./images/mexico_jalisco1.jpg){.align-right}

Tokom godina ustanova je prikupila mnoštvo podataka u formatima SHP, DWG, DXF, GeoTIFF, ECW i drugim. Želeli smo da sve informacije budu dostupne, organizovane i u zajedničkom formatu kako bismo ih pružali i prikazivali preko interneta.

![Povezivanje sa infrastrukturom prostornih podataka putem WMS-a](./images/mexico_jalisco2.jpg){.align-right}

Tako je razvijen Sistema de Información Territorial Estatal en Línea, sa glavnim ciljem izgradnje infrastrukture prostornih podataka koja državnim agencijama omogućava razmenu ovih informacija i uključivanje u njihove projekte, poput zdravstva, bezbednosti ili mobilnosti.
## Odluka za QGIS
Odlučio sam da koristim Mapserver i PostgreSQL sa proširenjem PostGIS kako bismo naše satelitske snimke, ortofoto snimke, digitalne modele visina i vektorske podatke pružali putem veb servisa karata, smatrajući da će bilo koja aplikacija moći da koristi naše servise. Međutim, problem je bio u tome što mnoge komercijalne i besplatne aplikacije ne rade u skladu sa OGC standardima, naročito sa WFS-om. Posle isprobavanja mnogih geografskih informacionih sistema shvatio sam da je QGIS jedini koji se uspešno povezuje sa WMS, WCS i WFS servisima.
## Za šta koristimo QGIS
Unutar organizacije koristimo QGIS za proveru rasterskih i vektorskih podataka ustanova pre objavljivanja, a posle njihove integracije ponovo smo ga koristili za proveru veb servisa koje smo napravili. Takođe smo u QGIS-u sproveli mnoge prostorne analize, preuzimajući podatke direktno iz naše prostorne baze PostgreSQL, a zatim smo rezultate izvozili kao shapefile datoteke.

![Povezivanje sa infrastrukturom prostornih podataka putem WFS-a](./images/mexico_jalisco3.jpg){.align-right}

Podstičemo korisnike da preuzmu QGIS i direktno se povežu sa našim sistemom Sistema de Información Territorial Estatal en Línea, prvenstveno zato što u potpunosti podržava OGC standarde i ima mnoge zanimljive mogućnosti, poput alatki za geoobradu koje im omogućavaju da sprovode analize koje ih zanimaju, i sve to potpuno besplatno.
## Zaključak
Ovaj projekat, kao tehnološka komponenta infrastrukture prostornih podataka, predstavljen je kao studija primene PostGIS-a. Moram reći da je rad sa otvorenim kodom u svim fazama našeg sistema bio zadovoljavajući i pouzdan — najbolje rešenje koje smo pronašli za deljenje naših geografskih informacija.
## Autor
![Carlos Ruiz](./images/mexico_jaliscoaut.jpg){.align-left height="200px"}

Ovaj članak je u julu 2010. priložio IC Carlos Ruiz. Radi kao koordinator projekta u ustanovi Instituto de Información Territorial del Estado de Jalisco u Meksiku.
