---
draft: 'true'

---
# QGIS u urbanističkom planiranju opštine Montekjo Mađore, Vičenca, Italija
Montecchio Maggiore je mali grad u središnjem zapadnom delu Vićence, sa oko 24.000 stanovnika. Kao i mnoge italijanske opštine, bavi se prostornim, naročito urbanističkim planiranjem i takozvanim planovima obnove, PDR — Piani Di Recupero. Ovaj urbanistički instrument odnosi se na istorijsko jezgro i zahteva posebno istraživanje stanja očuvanosti zgrada, njihove namene i istorijskih podataka, kroz premer i obradu radi izrade planimetrijskih crteža i izgleda fasada. Za to je korišćen QGIS uz bazu Postgresql/Postgis, PHP kod, paket LibreOffice i QCAD (LibreCAD).
## Zadatak
![Šema toka rada](./images/italy_vicenza1.png){.align-right}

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

![QGIS projekat sa prikazom podataka o zgradama](./images/italy_vicenza2.png){.align-right}

Na kraju je za svaku zgradu napravljen sažeti izveštaj u paketu LibreOffice. Izveštaj sadrži pregledni obrazac sa fotografijom, izvodom iz karte koji pokazuje položaj zgrade u okruženju i podacima o postojećem stanju.

![QGIS uređivač za štampu sa konačnim grafičkim rasporedom](./images/italy_vicenza3.png){.align-right}
## Zaključak
Snaga QGIS-a je veoma pristupačan interfejs u kombinaciji sa brojnim alatima. Povezivanje sa različitim formatima (shapefile, baza SpatiaLite, PostgreSQL/PostGIS i drugi) olakšava i povećava interoperabilnost između različitih okruženja. Sloboda koju pruža slobodni softver (QGIS, PHP, LibreOffice, QCAD) podstiče rad i otvara nove horizonte.

I najzad, radili smo na različitim platformama (64-bitni Windows 7, 32-bitni Windows XP, Debian server i Debian klijent), ali nikada nismo naišli na nepremostive probleme.
## Autor
![Flavio Rigolon](./images/italy_vicenzaaut.png){.align-left height="200px"}

Članak je u maju 2012. pripremio Flavio Rigolon. Živi u Vičenci i radi u opštini Montekjo Mađore kao rukovodilac teritorijalnog informacionog sistema (SIT). Gotovo sve GIS podatke prebacio je sa vlasničke na slobodnu platformu (QGIS, PostgreSQL/PostGIS, SpatiaLite). Član je udruženja GFOSS.it (Associazione Italiana per l’Informazione Geografica Libera) od 2007, a bio je član njegovog odbora od 2010. do 2012.
