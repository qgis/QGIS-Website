---
HasBanner: false
archived: true
date: 2012-05-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/italy_vicenza1.png
title: QGIS u urbanističkom planiranju opštine Montekjo Mađore, Vičenca, Italija
type: case-study

---
{{<content-start >}}
# QGIS u urbanističkom planiranju opštine Montekjo Mađore, Vičenca, Italija
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. maj 2012.</span>
</p>

Montekjo Mađore je mali grad zapadno od Vičence sa oko 24.000 stanovnika. Kao i mnoge italijanske opštine, upravlja prostornim planiranjem, naročito urbanističkim planovima i „planom obnove”, odnosno PDR — Piani Di Recupero. Ovaj instrument namenjen je istorijskom gradskom jezgru i zahteva posebno istraživanje: stanje očuvanosti zgrada, namenu i istorijske podatke kroz snimanje i restituciju radi izrade osnova i fasadnih prikaza. Za to su korišćeni QGIS, baza PostgreSQL/PostGIS, PHP kod, LibreOffice i QCAD (LibreCAD).
## Zadatak
<figure>
<img src="../images/italy_vicenza1.png" class="align-right" alt="italy_vicenza1.png" />
<figcaption>Šema radnog toka</figcaption>
</figure>

Šema će pojasniti radni tok:

Podaci o svakoj zgradi prikupljeni su terenskim istraživanjem i zapisani u papirni obrazac. U kancelariji su kroz PHP obrazac u običnom pregledaču (Firefox ili Iceweasel) uneti u PostgreSQL/PostGIS. Potom je oblik svake zgrade iscrtan u QGIS-u i preko polja id povezan sa tabelom istraživanja (pogled PostgreSQL/PostGIS).

Istovremeno su fasade zgrada crtane u QCAD-u (LibreCAD-u).

PDR (piani di recupero) mora poštovati stroga pravila koja zahtevaju određene grafičke prikaze:
- Postojeće stanje
- Projektovano stanje
- Namena (postojeća)
- Namena (projektovana)
- Dozvoljena vrsta intervencije

Za svaki prikaz napravljene su tematske karte prema atributima i podacima prikupljenim na terenu (za postojeće stanje) i podacima izmenjenim tokom proučavanja i projektovanja.

Fotografija je povezana sa svakom zgradom radi lakšeg projektovanja i analize u GIS projektu pomoću mogućnosti „radnje”. SQL alati (pgquery, postgis manager, dbmanager i drugi) omogućili su složene upite sa neposrednim prikazom na karti, poput proračuna zapremine po nameni zgrade, proračuna standardnih površina kao procenta ukupnog planskog područja i drugih manjih upita. Sve su to korisne informacije za projekat i plansku studiju koje ne bi bile dostupne bez moćnog GIS alata, naročito QGIS-a.

<figure>
<img src="../images/italy_vicenza2.png" class="align-right" alt="italy_vicenza2.png" />
<figcaption>Projekat u QGIS-u sa prikazom podataka o zgradi</figcaption>
</figure>

Na kraju je za svaku zgradu napravljen sažeti izveštaj u paketu LibreOffice. Izveštaj sadrži pregledni obrazac sa fotografijom, izvodom iz karte koji pokazuje položaj zgrade u okruženju i podacima o postojećem stanju.

<figure>
<img src="../images/italy_vicenza3.png" class="align-right" alt="italy_vicenza3.png" />
<figcaption>Uređivač rasporeda za štampu QGIS-a za konačan grafički prikaz</figcaption>
</figure>

## Zaključak
Snaga QGIS-a je veoma pristupačan interfejs u kombinaciji sa brojnim alatima. Povezivanje sa različitim formatima (shapefile, baza SpatiaLite, PostgreSQL/PostGIS i drugi) olakšava i povećava interoperabilnost između različitih okruženja. Sloboda koju pruža slobodni softver (QGIS, PHP, LibreOffice, QCAD) podstiče rad i otvara nove horizonte.

I najzad, radili smo na različitim platformama (64-bitni Windows 7, 32-bitni Windows XP, Debian server i Debian klijent), ali nikada nismo naišli na nepremostive probleme.
## Autor
<figure>
<img src="../images/italy_vicenzaaut.png" class="align-left" height="200" alt="italy_vicenzaaut.png" />
<figcaption>Flavio Rigolon</figcaption>
</figure>

Članak je u maju 2012. pripremio Flavio Rigolon. Živi u Vičenci i radi u opštini Montekjo Mađore kao rukovodilac teritorijalnog informacionog sistema (SIT). Gotovo sve GIS podatke prebacio je sa vlasničke na slobodnu platformu (QGIS, PostgreSQL/PostGIS, SpatiaLite). Član je udruženja GFOSS.it (Associazione Italiana per l’Informazione Geografica Libera) od 2007, a bio je član njegovog odbora od 2010. do 2012.

{{<content-end >}}
