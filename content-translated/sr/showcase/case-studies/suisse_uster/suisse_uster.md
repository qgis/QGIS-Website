---
draft: 'true'

---
# Korišćenje QGIS-a u infrastrukturi prostornih podataka grada Ustera
Grad Uster koristi QGIS od 2007. Podstaknut odlukom kantona Zoloturn da QGIS koristi kao zamenu za desktop GIS ArcView, Uster je odlučio da ga takođe isproba. Grad se uključio u dalji razvoj QGIS-a predlaganjem i proveravanjem novih mogućnosti i finansiranjem razvoja. Zauzvrat dobija desktop GIS i WebGIS rešenje koje se brzo razvija, nezavisno je od platforme i ima podršku svetske zajednice korisnika i programera.

![](./images/suisse_uster1.png){.align-right}

Postgis/PostgreSQL koristi se kao centralno skladište prostornih podataka. Druge baze i izvori podataka redovno se preslikavaju u PostgreSQL pomoću alatki kao što su OGR i FME. U početku je QGIS uglavnom služio kao preglednik. Prvi korisnik QGIS-a bio je poljoprivrednik zadužen za proveru prijava lokalnih poljoprivrednika za dobijanje subvencija. Kasnije je QGIS, uz unapređivanje alatki za uređivanje i uređivača za štampu, uveden i za uređivanje podataka i objavljivanje karata. Zajedno sa drugim švajcarskim korisnicima QGIS-a — Zoloturnom, Tunom i CDE-om Univerziteta u Bernu — koordiniramo i finansiramo unapređivanje tih alatki, kao i simbolike definisane podacima, automatskog postavljanja oznaka, rada sa atributima i obrazaca.

![](./images/suisse_uster2.png){.align-right}

Gradska uprava koristi i komercijalni GIS softver: Autodesk Topobase za prikupljanje i uređivanje podataka o katastru i kanalizacionoj infrastrukturi, i GE Smallworld za upravljanje gasnom, vodovodnom i elektrodistributivnom mrežom. Međutim, to su specijalizovani sistemi kojima rukuje posebno obučeno osoblje. Svi ostali GIS projekti i pregled svih podataka obavljaju se u QGIS-u.

U drugoj polovini 2010. sprovedene su prve provere QGIS servera. Tokom 2011. uveli smo novi WebGIS sistem zasnovan na QGIS WMS serveru, sa GeoExt/OpenLayers-om kao veb klijentom. Glavni razlog za izbor QGIS servera bila je velika ušteda vremena zahvaljujući ponovnoj upotrebi postojećih podešavanja desktop QGIS projekata, umesto održavanja zasebnih podešavanja veb projekata. Dodatne prednosti su bogat izbor mogućnosti simbolike i postavljanja oznaka, kao i dosledno iscrtavanje karata u desktop GIS aplikaciji i WebGIS-u. QGIS veb klijent može se isprobati i koristiti na <http://gis.uster.ch/>

![](./images/suisse_uster3.png){.align-right}

Danas se QGIS koristi za sledeće GIS projekte:
- pregled podataka o kanalizaciji, integracija dodatnih baza podataka i direktan pristup video-snimcima kanala i zapisnicima o inspekciji
- pregled i uređivanje radi praćenja i ekološkog i urbanističkog planiranja kanalizacionih i hidroloških sistema (na nemačkom: Genereller Entwässerungsplan)
- pregled podataka katastra podzemnih vodova (kanalizaciona, vodovodna, gasna i elektrodistributivna mreža, a kasnije i telekomunikaciona) (na nemačkom: Leitungskataster)
- pregled katastarskih i geodetskih podataka
- pregled i uređivanje opštinskog registra zaštićenih prirodnih područja
- pregled i uređivanje podataka urbanističkog i regionalnog planiranja
- pregled i uređivanje podataka o putnoj infrastrukturi
- pregled statistika dobijenih direktno iz baze sadašnjih i ranijih stanovnika
- planiranje i vizuelizacija u energetici (područja snabdevanja gasom, korišćenje toplote otpadnih voda, plitka geotermalna energija, blokovske toplane itd.)

Trenutno se razvijaju i dodatni projekti.

![](./images/suisse_uster4.png){.align-right}

Tokom 2007. nije bilo sasvim jasno kojom će se brzinom QGIS razvijati i kako će se razvijati podrška zajednice i komercijalna podrška. Danas možemo reći da su brzina razvoja i unapređenja zajednice QGIS-a premašili naša očekivanja. Podrška zajednice i komercijalna podrška kompanija Sourcepole i Norbit odlične su. Komunikacija sa programerima je neposredna, bez posredovanja timova za upravljanje proizvodom ili prodaju. Programeri ovih kompanija ujedno su i vodeći programeri projekta QGIS i odlično poznaju izvorni kod.

Greške se često ispravljaju u roku od nekoliko sati ili dana od prijave, a novine se uvode za kratko vreme. Nove mogućnosti mogu se proveriti odmah po razvoju i dostaviti korisnicima čim dostignu dovoljan kvalitet. Nije potrebno čekati zvanična softverska izdanja. Uživamo u slobodi da utičemo na projekat i instaliramo softver na koliko god računara želimo, bez upravljanja licencama. Radujemo se budućoj saradnji sa QGIS zajednicom i našim komercijalnim pružaocima podrške na unapređenju projekta.
## Autor
![Andreas Neumann](./images/suisse_usteraut.jpg){.align-left height="200px"}

Ovaj članak je u aprilu 2011. priložio dr Andreas Neumann. On je GIS koordinator grada Ustera u Švajcarskoj.
