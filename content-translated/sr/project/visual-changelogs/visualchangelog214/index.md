---
HasBanner: false
draft: false
releaseDate: '2016-02-26'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.14
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.14{#changelog214 }
![image1](images/projects/596e7e353771d2802f065352548e512b8d902d83.png)

Datum objavljivanja: 2016-02-26

Ovo je dnevnik izmena sledećeg izdanja QGIS-a, verzije 2.14 „Essen”. Esen je bio domaćin naših sastanaka programera u oktobru 2012. i 2014.

**Dugoročno podržano izdanje**

Ovo je posebno izdanje jer je označeno kao LTR, odnosno dugoročno podržano izdanje. LTR izdanja dobijaju prenete ispravke grešaka **godinu dana**, uz trajno nepromenjen skup mogućnosti: dodaju se samo ispravke i sitna ažuriranja. Razmatramo produženje podrške za LTR izdanja na dve godine, ali iz tehničkih razloga to nećemo uraditi pre QGIS-a 3.2.

Svrha LTR izdanja je stabilna platforma koja se ređe menja, namenjena preduzećima i organizacijama koje ne žele da više od jednom godišnje ažuriraju znanja korisnika, materijale za obuku i slično. Uspeh LTR-a u velikoj meri zavisi od vas, naših dragih korisnika: potrebna nam je podrška u finansiranju ispravki grešaka. U ugovorima sa pružaocima podrške predvidite da se sve ispravke urađene za vas primene i na LTR granu i na redovnu razvojnu granu.

Ako vam je LTR važan, razmotrite direktnu podršku projektu QGIS ili podstaknite komercijalnog dobavljača da vaše poslovno rešenje zasnuje na LTR-u, kako bi svi imali korist od stabilne platforme koja se stalno unapređuje. Korisnicima i organizacijama koji žele najnovije mogućnosti i dalje će bez prekida biti dostupna redovna izdanja na četiri meseca.

**Nove mogućnosti u QGIS-u 2.14 „Essen”**

Ako prelazite sa QGIS-a 2.8, našeg prethodnog LTR izdanja, u ovom izdanju naći ćete mnogo novih mogućnosti. Preporučujemo da pogledate dnevnike izmena međuvremenskih izdanja [2.10](../visualchangelog210/) i [2.12](../visualchangelog212/), jer QGIS 2.14 uključuje sve njihove mogućnosti. Verzija 2.14 prvo ulazi u redovna skladišta paketa i neće odmah zameniti 2.8 u LTR skladištima. To će se dogoditi kada izađe 2.16.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i sponzori. Aktuelni spisak donatora koji su projektu uplatili veće ili manje novčane priloge nalazi se na [listi donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Ako želite da postanete zvanični sponzor projekta, dodatne informacije potražite na [stranici o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponzorisanje QGIS-a pomaže nam da finansiramo polugodišnje sastanke programera, održavamo infrastrukturu projekta i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo. Ako možete da podržite QGIS, možete [![donirati ovde](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html)

{{<table-of-contents >}}
## Trenutni sponzori QGIS-a
{{<fund type="changelog" >}}
## Опште
### Mogućnost: Promenjeno ponašanje funkcije strpos
Ponašanje funkcije strpos promenjeno je tako da vrednost „0” sada znači da nema podudaranja, a nenulta vrednost označava podudaranje na zadatoj poziciji znaka. U starijim verzijama QGIS-a „-1” je značilo da nema podudaranja, a ostale povratne vrednosti predstavljale su poziciju znaka umanjenu za 1.

Projektne datoteke iz ranijih verzija QGIS-a treba ažurirati zbog ove promene.

![image47](images/entries/74ddb567a30e840405ca83656e76dd6476d00226.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: Zumiranje na objekat desnim klikom u tabeli atributa
Sada možete zumirati na bilo koji objekat iz tabele atributa, bez prethodnog biranja, desnim klikom i izborom zumiranja na objekat.

![image48](images/entries/7a400f577a7d554f309297f8a1af05a61e448a27.png.400x300_q85_crop.webp)
### Mogućnost: Unapređenja brzine i upotrebe memorije
- **Čuvanje skupa izabranih objekata** iz velikog sloja sada je znatno brže
- Ažuriranje samo izabranih objekata pomoću **kalkulatora polja** je brže
- **Brže zumiranje** na izabrane objekte u velikim slojevima
- Znatno brža funkcija izraza `get_feature`, naročito kada se koristi indeksirana kolona povezanog sloja
- Algoritmi obrade `SelectByAttribute` i `ExtractByAttribute` brži su za više redova veličine i mogu koristiti indekse baze napravljene nad atributom
- Algoritam obrade `PointsInPolygon` brži je za više redova veličine
- **Filtriranje kategorija u kategorisanom iscrtavaču**, na primer prikazivanje samo nekih kategorija uz isključivanje drugih, mnogo je brže jer se od dobavljača podataka sada preuzimaju samo odgovarajući objekti
- Znatno **smanjena količina memorije** potrebna za otvaranje velikih vektorskih slojeva

### Mogućnost: Još promenljivih izraza
Tokom iscrtavanja biće dostupne nove promenljive:
- `@geometry_part_count`: broj delova geometrije koja se trenutno iscrtava, korisno za višedelne objekte
- `@geometry_part_num`: redni broj dela geometrije koja se trenutno iscrtava, počevši od 1

Korisne su za primenu različitih stilova na delove višedelnih objekata:
- `@map_extent_width`: širina trenutno iscrtane karte u jedinicama karte
- `@map_extent_height`: visina trenutno iscrtane karte u jedinicama karte
- `@map_extent_center`: središnja tačka trenutno iscrtane karte u jedinicama karte

Dodate su i promenljive okruženja operativnog sistema:
- `@qgis_os_name`: npr. „Linux”, „Windows” ili „OSX”
- `@qgis_platform`: npr. „Desktop” ili „Server”
- `@user_account_name`: naziv naloga tekućeg korisnika u operativnom sistemu
- `@user_full_name`: ime tekućeg korisnika iz naloga operativnog sistema, ako je dostupno

![image49](images/entries/b2e29d9df21795416961b8b548f98078386eeecf.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann (promenljive operativnog sistema i korisnika)

Ovu mogućnost razvili su Nyall Dawson i Matthias Kuhn
### Mogućnost: Bolja kontrola položaja elemenata karte
QGIS 2.14 omogućava preciznije postavljanje strelica severa, razmernika i obaveštenja o autorskim pravima u glavnom prikazu karte. Njihov položaj sada možete tačno zadati različitim jedinicama, uključujući milimetre, piksele i procente.

![image50](images/entries/e2390ce8f4bc93ebf00228e1545b192315d2cb57.png.400x300_q85_crop.webp)
### Mogućnost: Program plaćenog ispravljanja grešaka
Pre svakog izdanja sprovodimo program plaćenog ispravljanja grešaka, kroz koji finansiramo programere da otklone što više problema. Odlučili smo da izveštaj o ovom programu uključimo u dnevnik izmena. Imajte u vidu da ovaj spisak **nije potpun**.
- Sandro Santilli: [PostGIS veza se zamrzava ako se tokom učitavanja podataka pritisne „Postavi filter”](http://hub.qgis.org/issues/13141)
- Sandro Santilli: [db_manager ne može da učita rastere iz veza bez navedenog dbname](http://hub.qgis.org/issues/10600)
- Sandro Santilli: [Slojevi dodataka ne rade ispravno sa rotacijom](http://hub.qgis.org/issues/11900)
- Sandro Santilli: pad u QgsGeomColumnTypeThread pri zaustavljanju pretrage veze [#14140](http://hub.qgis.org/issues/14140) [#13806](http://hub.qgis.org/issues/13806)
- Sandro Santilli: [Pad posle grupne promene vrednosti atributa u shapefile-u](http://hub.qgis.org/issues/11422)
- Sandro Santilli: [KMZ izaziva pad QGIS aplikacije (Mac)](http://hub.qgis.org/issues/13865)
- Sandro Santilli: [QGIS 2.8.1 se ruši pri otvaranju FileGDB-a (openGDB drajver)](http://hub.qgis.org/issues/12416)
- Sandro Santilli: [QGIS se ruši pri uklanjanju temena višedelne geometrije](http://hub.qgis.org/issues/14188)
- Sandro Santilli: [test -V -R qgis_analyzertest izaziva grešku segmentacije](http://hub.qgis.org/issues/14176)
- Sandro Santilli: [output/bin/qgis_diagramtest izaziva grešku segmentacije](http://hub.qgis.org/issues/14212)
- Sandro Santilli: prekoračenje primarnog ključa sa negativnim vrednostima ruši QGIS pri uređivanju [#13958](http://hub.qgis.org/issues/13958) [#14262](http://hub.qgis.org/issues/14262)
- Sandro Santilli: [Test PyQgsPostgresProvider zastaje ako nema testne baze podataka](http://hub.qgis.org/issues/14269)
- Sandro Santilli: [TestVectorLayerJoinBuffer zastaje ako baza podataka nije dostupna](http://hub.qgis.org/issues/14308)
- Nyall Dawson: [BLOKIRAJUĆE: pad pri otvaranju dijaloga svojstava vektorskog sloja bez geometrije](http://hub.qgis.org/issues/14116)
- Nyall Dawson: neispravno filtriranje na serveru za OGR, Oracle i Spatialite slojeve
- Nyall Dawson: [BLOKIRAJUĆE: neispravna digitalizacija poligona u razvojnoj grani master](http://hub.qgis.org/issues/14117)
- Nyall Dawson: [BLOKIRAJUĆE: toplotna karta sa izrazom izaziva grešku segmentacije](http://hub.qgis.org/issues/14127)
- Nyall Dawson: [BLOKIRAJUĆE: isključivanje jednog podsloja kategorisane simbolike sprečava iscrtavanje svih objekata](http://hub.qgis.org/issues/14118)
- Nyall Dawson: [VISOK PRIORITET: višekanalna slika, npr. landsat5,7,8, ne može se prikazati u Windows-u 8](http://hub.qgis.org/issues/13155)
- Nyall Dawson: [BLOKIRAJUĆE: CurvePolygons se ne iscrtavaju](http://hub.qgis.org/issues/14028)
- Nyall Dawson: [BLOKIRAJUĆE: alatka „Spoji atribute” ne menja vrednosti posle njihovog unosa](http://hub.qgis.org/issues/14146)
- Nyall Dawson: [VISOK PRIORITET: filtriranje legende po sadržaju ne radi kada iscrtavač sadrži duplirane simbole](http://hub.qgis.org/issues/14131)
- Nyall Dawson: ispravka problema pri pretvaranju iscrtavača u iscrtavač zasnovan na pravilima, zbog kojih iscrtavač nije radio
- Nyall Dawson: ispravka kategorisanog iscrtavača koji ne čuva izmene izvornog simbola
- Nyall Dawson: [VISOK PRIORITET: sprečavanje pada rasterskog kalkulatora sa ogromnim ulaznim rasterima](http://hub.qgis.org/issues/13336)
- Nyall Dawson: [VISOK PRIORITET: promenljiva \@value boje jednostavne ispune simbola pogrešno se menja u izrazu definisanom podacima](http://hub.qgis.org/issues/14148)
- Nyall Dawson: [VISOK PRIORITET: uređivanje filtrirane legende rasporeda ne radi](http://hub.qgis.org/issues/11459)
- Nyall Dawson: [NORMALAN PRIORITET: nedosledno ponašanje pri brisanju čvorova](http://hub.qgis.org/issues/14168)
- Nyall Dawson: ispravan rad sa vremenskim vrednostima atributa
- Nyall Dawson: ispravke redosleda kretanja kroz dijalog tasterom Tab
- Nyall Dawson: [BLOKIRAJUĆE: pad pri dodavanju više datoteka iz panela pregledača](http://hub.qgis.org/issues/14223)
- Nyall Dawson: [VISOK PRIORITET: alatka za spajanje izabranih objekata oštećuje podatke kada su kolone definisane kao „skrivene”](http://hub.qgis.org/issues/14235)
- Nyall Dawson: ispravan rad sa LongLong poljima u dijalogu spajanja atributa
- Nyall Dawson: ispravka obmanjujućeg prikaza detalja proračuna u dijalogu alatke za merenje, koji je bio netačan za mnoge kombinacije CRS-a i jedinica
- Nyall Dawson: [NORMALAN PRIORITET: najveća vrednost opcije „povećaj male dijagrame” nije dovoljna](http://hub.qgis.org/issues/14282)
- Nyall Dawson: [BLOKIRAJUĆE: površina se ne izračunava ispravno kada je uključena reprojekcija u hodu](http://hub.qgis.org/issues/13209)
- Nyall Dawson: [NORMALAN PRIORITET: nedosledne koordinate geografske širine i dužine u projektu sa projektovanim koordinatnim sistemom](http://hub.qgis.org/issues/9730)
- Nyall Dawson: NORMALAN PRIORITET: izračunavanje površina i dužina kalkulatorom polja u jedinicama različitim od jedinica karte [#12939](http://hub.qgis.org/issues/12939) [#2402](http://hub.qgis.org/issues/2402) [#4857](http://hub.qgis.org/issues/4857)
- Nyall Dawson: [NORMALAN PRIORITET: različite ugrađene alatke izračunavaju nedosledne površine poligona](http://hub.qgis.org/issues/4252)
- Nyall Dawson: [NORMALAN PRIORITET: funkcija \$area u virtuelnim poljima uvek računa vrednosti pomoću elipsoida „Bez elipsoida/planimetrijski”](http://hub.qgis.org/issues/12622)
- Martin Dobias: rasterski sloj iscrtava se kao besmislen sadržaj
- Martin Dobias: VISOK PRIORITET: problemi iscrtavanja u više niti i reprojekcije u hodu [#11441](http://hub.qgis.org/issues/11441) [#11746](http://hub.qgis.org/issues/11746)
- Martin Dobias: [BLOKIRAJUĆE: regresija u dijalogu „Sačuvaj kao” za shapefile datoteke](http://hub.qgis.org/issues/14158)
- Martin Dobias: sporo učitavanje tabele atributa u režimu otklanjanja grešaka
- Martin Dobias: [BLOKIRAJUĆE: pad pri promeni tipa iscrtavača](http://hub.qgis.org/issues/14164)
- Martin Dobias: [VISOK PRIORITET: problemi prilagođenog Python iscrtavača br. 1](http://hub.qgis.org/issues/14025)
- Martin Dobias: [VISOK PRIORITET: problemi prilagođenog Python iscrtavača br. 2](http://hub.qgis.org/issues/13973)
- Martin Dobias: ispravke 2.5D iscrtavača
- Martin Dobias: [VISOK PRIORITET: dug zastoj pri inicijalizaciji prijanjanja](http://hub.qgis.org/issues/12578)
- Martin Dobias: [NORMALAN PRIORITET: učitavanje svojstava definisanih podacima iz XML-a](http://hub.qgis.org/issues/14177)
- Martin Dobias: prilagođavanje upravljača bazama za rad sa SpatiaLite \< 4.2
- Martin Dobias: [NORMALAN PRIORITET: pad pri iscrtavanju u režimu otklanjanja grešaka](http://hub.qgis.org/issues/14369)
- Martin Dobias: BLOKIRAJUĆE: ispravka izbora i identifikacije u Spatialite pogledima [#14232](http://hub.qgis.org/issues/14232) [#14233](http://hub.qgis.org/issues/14233)
- Martin Dobias: [BLOKIRAJUĆE: ispravka prevlačenja Spatialite tabela](http://hub.qgis.org/issues/14237)
- Jürgen Fischer:[Zumiranje na sloj ne radi ispravno tokom njegovog uređivanja](http://hub.qgis.org/issues/3155)
- Jürgen Fischer:[Proces preglednika pomoći radi u pozadini i kada preglednik pomoći, pa čak ni QGIS, nije otvoren](http://hub.qgis.org/issues/8305)
- Jürgen Fischer:[U nekim komponentama nedostaje putanja za uključivanje Spatialindex-a](http://hub.qgis.org/issues/13197)
- Jürgen Fischer:[Prevođenje koda ne uspeva pri pokušaju generisanja qgsversion.h](http://hub.qgis.org/issues/13680)
- Jürgen Fischer:[Podešavanje vidžeta za uređivanje čuva se dvaput](http://hub.qgis.org/issues/13960)
- Jürgen Fischer:[Dodatni razmak u operatoru „IS NOT” dovodi do pogrešnog izbora izrazom](http://hub.qgis.org/issues/13938)
- Jürgen Fischer:[QGIS prekomerno zauzima memoriju i ruši se pri uređivanju umereno velikih shapefile datoteka alatkom za čvorove](http://hub.qgis.org/issues/13963)
- Jürgen Fischer:[Francuska reprojekcija koristi ntf_r93.gsb (IGNF:LAMBE itd.)](http://hub.qgis.org/issues/14101)
- Jürgen Fischer:[Digitalizacija: opcija „Ponovo koristi poslednje unete vrednosti atributa” ne treba da prepisuje kolonu primarnog ključa](http://hub.qgis.org/issues/14154)
- Jürgen Fischer:[Problemi u opisu izraza Case](http://hub.qgis.org/issues/14189)
- Jürgen Fischer:[Upisivanje vektorskog shapefile-a: datetime polje čuva se kao datum i gubi vreme](http://hub.qgis.org/issues/14190)
- Jürgen Fischer:[Dodavanje pomoći za neke funkcije promenljivih](http://hub.qgis.org/issues/14259)
- Jürgen Fischer:[Virtuelni slojevi ne rade u obradi](http://hub.qgis.org/issues/14313)
- Jürgen Fischer:[Greška pri učitavanju datoteke definicije sloja](http://hub.qgis.org/issues/14340)
- Jürgen Fischer:[QgsGeometry::fromWkb ne uspeva ako WKB koristi drugačiji redosled bajtova](http://hub.qgis.org/issues/14204)
- Jürgen Fischer:[Neuspešna izgradnja na Debian-u.](http://hub.qgis.org/issues/14248)
- Jürgen Fischer:[Test PyQgsPostgresProvider zastaje ako nema testne baze podataka](http://hub.qgis.org/issues/14269)
- Jürgen Fischer:[WKB pristup van granica](http://hub.qgis.org/issues/14315)
- Jürgen Fischer:[Uvoz netCDF-a u QGIS-u na Windows-u obrće osu Y, a na Linux-u ne](http://hub.qgis.org/issues/14316) [OSGeo4W #483](https://trac.osgeo.org/osgeo4w/ticket/483)
- Jürgen Fischer:[OSGEO4W: pokretanje instalacije bez interneta ruši instalacioni program](https://trac.osgeo.org/osgeo4w/ticket/105)
- Jürgen Fischer:[OSGEO4W: zavisnosti se ne prate na Windows Server-u 2003 x64](https://trac.osgeo.org/osgeo4w/ticket/117)
- Jürgen Fischer:[OSGEO4W: instalacija iz lokalnog paketa ne proverava zavisnosti](https://trac.osgeo.org/osgeo4w/ticket/151)
- Jürgen Fischer:[OSGEO4W: instalacioni program počinje preuzimanje i instalaciju paketa pre prikazivanja spiska za izbor](https://trac.osgeo.org/osgeo4w/ticket/262)
- Jürgen Fischer:[OSGEO4W: opcija -a za napredni režim bira dve opcije pri instalaciji iz komandne linije](https://trac.osgeo.org/osgeo4w/ticket/351)
- Jürgen Fischer:[OSGEO4W: beskrajno preuzimanje licence tokom tihe instalacije szip-a](https://trac.osgeo.org/osgeo4w/ticket/486)
- Jürgen Fischer: zastoj zbog međusobnog zaključavanja u Oracle dobavljaču
- Jürgen Fischer: ispravka podešavanja putanje za SAGA-u

### Mogućnost: Ažuriranje geometrije objekta pomoću kalkulatora polja
Kalkulator polja sada može ažurirati geometrije objekata rezultatom geometrijskog izraza. To je praktična prečica za operacije poput primene bafera na grupu izabranih objekata. Zajedno sa svim novim geometrijskim funkcijama iz verzije 2.14 pruža veoma praktičan način rada sa geometrijama!

![image51](images/entries/ba37e2e778a2349c7099e09fcf648238090d8af4.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Nove funkcije izraza u verziji 2.14
U verziji 2.14 dodato je mnogo novih funkcija izraza:
- `relate`: određuje DE-9IM odnos geometrija, vraćanjem DE-9IM predstave odnosa dve geometrije ili proverom da li taj odnos odgovara zadatom obrascu.
- funkcija `make_point` sada prihvata opcione vrednosti z i m, a dodata je i nova funkcija `make_point_m` za izradu PointM geometrija.
- funkcije `m` i `z` za dobijanje vrednosti m i z iz tačkaste geometrije
- nove funkcije `make_line` i `make_polygon` za izradu linijskih i poligonskih geometrija od skupa tačaka
- `reverse`, za obrtanje redosleda tačaka linijskog niza
- funkcija `eval`, koja može izračunati tekst kao zaseban izraz
- funkcija `translate`, za pomeranje geometrija za zadati pomeraj po x i y
- funkcije `darker` i `lighter`, koje primaju boju i zatamnjuju je ili posvetljuju za zadatu vrednost
- `radians` i `degrees`: za pretvaranje uglova između radijana i stepeni
- `point_on_surface`: vraća tačku na površini geometrije
- `exterior_ring`: vraća spoljašnji prsten poligonske geometrije
- `is_closed`: vraća tačno ako je linijski niz zatvoren
- nove funkcije za pristup delovima geometrije: `geometry_n` vraća određenu geometriju iz kolekcije, a `interior_ring_n` unutrašnji prsten poligona
- `num_geometries`: vraća broj geometrija u kolekciji
- `num_rings`: vraća broj prstenova poligonskog geometrijskog objekta
- `num_interior_rings`: vraća broj unutrašnjih prstenova poligona
- `nodes_to_points`, za pretvaranje svih čvorova geometrije u višetačkastu geometriju
- `segments_to_lines`, za pretvaranje svih segmenata geometrije u višelinijsku geometriju
- `closest_point`: vraća tačku jedne geometrije najbližu drugoj geometriji
- `shortest_line`: vraća najkraću moguću liniju koja spaja dve geometrije

`nodes_to_points` i `segments_to_lines` namenjene su simbolici generatora geometrija, na primer za korišćenje vrednosti m i z čvorova i linija u simbolici definisanoj podacima.

Ostala unapređenja:
- geometrije i objekti sada se mogu koristiti u uslovnim funkcijama. To, na primer, omogućava izraze `case when $geometry then ... else ...` i `case when get_feature(...) then ... else ...`

![image52](images/entries/98616590f44281e09aa24f6c30d7f668c8665c31.png.400x300_q85_crop.webp)
## Alatke za analizu
### Mogućnost: Više statistika u alatki za spajanje atributa
Pri spajanju vrednosti atributa ili objekata dostupne su dodatne zbirne statistike za određivanje konačnih vrednosti atributa. Među njima su prvi i treći kvartil, interkvartilni raspon, najčešće i najmanje zastupljene vrednosti i broj jedinstvenih vrednosti.

![image27](images/entries/3820507f3bffdaab2bafe7285a8c51791f0b1fdb.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Prikaz vrednosti z/m u alatki za identifikaciju
Alatka za identifikaciju sada prikazuje sve vrednosti z i m prisutne u prepoznatim objektima. Za liniju ili poligon prikazuje redni broj temena i x/y/z/m vrednosti temena najbližeg identifikovanoj tački. Za kolekcije sada prikazuje i broj delova i redni broj dela.

![image28](images/entries/c9813d351340f46e28e6a0cb576a4b2ca72466a9.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Ujednačen rad sa jedinicama rastojanja i površine i formatima koordinata
U QGIS-u 2.14 opcije jedinica rastojanja i površine i prikaza koordinata objedinjene su, pojednostavljene i premeštene u svojstva projekta. Promena donosi brojne prednosti, uključujući:
- Format koordinata iz svojstava projekta dosledno se koristi pri svakom prikazivanju koordinata korisniku, uključujući rezultate identifikacije i statusnu traku.
- Jedinice rastojanja i površine iz svojstava projekta poštuju se u svim proračunima, uključujući alatku za merenje, rezultate identifikacije i funkcije `$area`, `$length` i `$perimeter`.
- Dodate su nove jedinice površine, uključujući kvadratne jarde, akre, hektare i druge.
- Alatki za merenje uglova dodate su jedinice, uključujući pune obrtaje, ugaone minute i ugaone sekunde.
- Koordinate geografske širine i dužine sada se mogu prikazivati na statusnoj traci čak i kada se koristi projektovani CRS.

![image29](images/entries/b086f236720ecb5cac0aa8bb7383275799affff4.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiran je kroz QGIS program sponzorisanog ispravljanja grešaka

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
## Претраживач
### Mogućnost: Unapređenja pregledača
QGIS pregledač je panel za sistem datoteka, OGC veb servise i veze sa bazama podataka, iz koga lako možete prevući sloj u prikaz karte ili prozor upravljača bazama. U ovom izdanju dodata su dva korisna unapređenja:
- **Putanje se mogu pojedinačno sakriti u panelu pregledača**, što pomaže da se spisak izvora pojednostavi i usredsredi na važne direktorijume.
- **Učitavanje projekata direktno iz pregledača**: sada možete prevući ceo projekat u QGIS prikaz karte da biste ga učitali.

![image30](images/entries/8479ec7c4077c9602d6eacdb11d518bd55922074.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Nathan Woodrow
## Dobavljači podataka
### Mogućnost: Keširanje WMS mogućnosti
QGIS sada kešira WMS zahteve `GetCapabilities`, pa se pri ponovnom korišćenju servisa brže dobija odgovor. Podrazumevano trajanje keša je 24 sata, ali ga možete promeniti na kartici `Network` u dijalogu QGIS podešavanja.

![image31](images/entries/743840449ddf09f45251e9710e9666cf4da86081.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: Proširena podrška za zakrivljene geometrije
Dobavljač razgraničenog teksta sada podržava zakrivljene WKT zapise, a memorijski dobavljač, na primer za privremene radne slojeve, dobio je potpunu podršku za zakrivljene geometrije. Ako je QGIS izgrađen uz GDAL 2.0 ili noviji, potpuno podržava zakrivljene geometrije i u odgovarajućim tipovima datoteka, poput GML-a.

![image32](images/entries/79f4b8256ab3507b192277c4f14d3bb04423dc52.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Bolji rad sa poljima vremena i datuma sa vremenom
QGIS 2.14 unapređuje rad sa poljima vremena i datuma sa vremenom, uključujući:
- Ispravan rad sa PostgreSQL timestamp poljima
- Mehanizam izraza sada u potpunosti podržava vremenska polja
- Uređivač izraza sada prikazuje pregled rezultata proračuna sa datumima, vremenom, datumima sa vremenom i intervalima
- Vremenska polja u potpunosti su podržana u vektorskim datotekama, zavisno od formata, u PostgreSQL-u, MS SQL Server-u i privremenim radnim slojevima
- Čuvanje slojeva u vektorske datoteke zadržava vremenska polja ako ih format podržava, na primer u MapInfo .tab datotekama

![image33](images/entries/2511118cd31ca53892ef5764cf8e80d9491d131a.png.400x300_q85_crop.webp)

Ovu mogućnost razvili su Jürgen Fischer i Nyall Dawson
### Mogućnost: Podrška za Z/M u dobavljaču razgraničenog teksta
Dobavljač razgraničenog teksta dobio je podršku za WKT zapise sa koordinatama Z i M. Na primer, tačku sa visinskom i mernom komponentom možete zapisati ovako: `POINT ZM (1 1 5 60)`.

![image34](images/entries/41d5c223ac43b4f8f392894109414e9d053c9136.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Grupe transakcija za uređivanje u Postgres-u
Uvedena je opcija za transakciono uređivanje.

Kada je ova opcija uključena
- Svi slojevi iz iste baze stavljaju se u grupu transakcije
- Kada se prvi sloj grupe prebaci u režim uređivanja, svi ostali automatski prelaze u isti režim
- Pri uređivanju sloja izmene se odmah šalju bazi, pa se okidači i ograničenja odmah primenjuju
- Potvrđivanjem izmena jednog sloja potvrđuju se svi slojevi u grupi, u okviru transakcije baze
- Poništavanjem izmena jednog sloja poništavaju se svi slojevi u grupi, u okviru transakcije baze

Ova mogućnost trenutno je **eksperimentalna**. Ako naiđete na probleme, [prijavite ih](https://www.qgis.org/en/site/getinvolved/development/bugreporting.html).

Trenutno je realizovana samo za Postgres baze.

![image35](images/entries/bb8a03f09c9675985409cf4360308509830d38d4.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [SIGE](http://www.sige.ch/)

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch, na osnovu rada Sourcepole-a](https://opengis.ch)
### Mogućnost: PKI autentifikacija u Postgres dobavljaču
Mogućnost korišćenja upravljača autentifikacijom QGIS-a, uvedena u verziji 2.12, proširena je na PostGIS dobavljača. Time se omogućava povezivanje sa Postgres-om osnovnom ili PKI autentifikacijom, uz pristupne podatke sačuvane u QGIS podešavanjima. Nova autentifikacija Postgres dobavljača može se koristiti i u upravljaču bazama.

![image36](images/entries/6e8f65042bd5981e585812ce2d957d0c6055ba3f.jpg.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Boundless Spatial](http://boundlessgeo.com)

Ovu mogućnost je razvio Luigi Pirelli
### Mogućnost: Virtuelni slojevi
Dinamički SQL upiti sada se mogu koristiti nad svim vrstama vektorskih slojeva koje QGIS može učitati, čak i kada sam format sloja ne podržava SQL upite!

Za tu namenu dostupan je novi tip vektorskog sloja, „virtuelni sloj”. Izrađuje se definisanjem upita nad drugim slojevima projekta, uz podršku za agregatne funkcije i spajanja. Dobijeni sloj je dinamički prikaz rezultata upita, pa se svaka promena izvornih slojeva automatski i odmah odražava u virtuelnom sloju!

Podržan je SQL dijalekat SQLite-a sa Spatialite funkcijama. U upitima se mogu koristiti i funkcije QGIS izraza. Upit može pristupati svim vrstama vektorskih slojeva, uključujući više slojeva različitih dobavljača radi spajanja.

Podrška za virtuelne slojeve dodata je i upravljaču bazama i panelu alatki za obradu, u kome je dostupna nova alatka „Izvrši SQL”.

![image37](images/entries/58bc1a2fea31fe8d6ab70ff33c763c9ddac40ade.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiralo je [MEDDE (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr)

Ovu mogućnost razvio je [Hugo Mercier / Oslandia](http://oslandia.com)
### Mogućnost: Više ekstenzija u biračima datoteka dobavljača GDAL i OGR
Za vektorske i rasterske datoteke QGIS se oslanja na biblioteku GDAL/OGR. To znači da se gotovo svaki format koji GDAL ili OGR mogu otvoriti može direktno otvoriti i u QGIS-u. Do sada neke ekstenzije nisu bile uključene u birače datoteka GDAL-a i OGR-a, pa su korisnici mislili da QGIS ne može otvoriti ili obraditi te formate. Da bismo smanjili taj problem, filterima birača datoteka dodate su nove ekstenzije:

**Za vektorske datoteke:**
- .thf za francuski katastarski format EDIGEO
- .ods za format LibreOffice OpenDocument Spreadsheet
- .xls za format Microsoft Excel
- .xlsx za format Microsoft Excel OpenXML
- .xml za format NAS - ALKIS
- .map za format WAsP
- .pix za format PCIDSK
- .gtm i .gtz za format GPSTrackMaker
- .vfk za format VFK
- .osm i .pbf za format OpenStreetMap
- .sua za format SUA
- .txt za format OpenAir
- .xml za format Planetary Data Systems TABLE
- .htf za Hydrographic Transfer Format
- .svg za format SVG
- .gen za ARCGEN
- .sxf za Storage and eXchange Format
- .pdf za vektorski format Geospatial PDF
- .sgy i .segy za format SEG-Y
- .seg, .seg1, .sp1, .uko, .ukooa za format SEGUKOOA
- .ovf za format vektorske datoteke VRT
- .kmz za komprimovani KML format (KMZ)
- .db3, .s3db, .sqlite3, .db3, .s3db, .sqlite3 za format SQLite/Spatialite
- .sl3 za format SQLite Spatial (FDO)
- CouchDB Spatial (preko URL-a)

**Za rasterske datoteke:**
- .ovr za format rasterske datoteke vrt

![image38](images/entries/7a628a66f2f63454bd65fbedda309ff5a7d25f1e.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Médéric Ribreux](https://medspx.fr)
### Mogućnost: ST_RemoveRepeatedPoints za serversko pojednostavljivanje PostGIS 2.2 i novijih slojeva
Pri radu sa PostGIS-om 2.2 QGIS sada koristi funkciju ST_RemoveRepeatedPoints umesto ST_SnapToGrid za pojednostavljivanje na serveru, kako opisuje [Paul Ramsey](http://blog.cartodb.com/smaller-faster/).

Ova metoda smanjuje broj temena geometrija koje QGIS mora da preuzme sa servera, čime ubrzava iscrtavanje i smanjuje mrežni saobraćaj između QGIS-a i PostgreSQL servera.

![image39](images/entries/bea701efeedd257314f507dfb2689fbf95403095.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Michaël Douchin \@kimaidou](http://3liz.com)
## Upravljanje podacima
### Mogućnost: Uklanjanje dodatka SPIT
Dodatak „SPIT” više se ne isporučuje uz QGIS jer nije održavan, a prevazišli su ga upravljač bazama i algoritmi obrade za uvoz u baze.

![image40](images/entries/b496fc25b098575ece2a38ea5a601caf75bb51dc.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Nathan Woodrow
### Mogućnost: DXF izvoz sa naslovom umesto naziva kao imenom DXF sloja u aplikaciji i na serveru
![image41](images/entries/e09652676e15a883821ca9b269c03ab0239aacb3.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [grad Uster](http://gis.uster.ch/)

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: Promena tipa geometrije u dijalogu za čuvanje vektorskog sloja
Ovo omogućava, na primer, čuvanje tabele bez geometrije UZ zadati tip geometrije, kako bi se geometrije kasnije ručno dodale redovima. Ranije je to u QGIS-u bilo moguće samo pomoću pomoćnih spojeva i drugih zaobilaznih postupaka.

Dodate su i opcije kojima se izlazna datoteka prisilno postavlja na višedelni tip ili uključuje dimenzija z.

![image42](images/entries/886630cb835b72865c5442a73a79b46cc5a7b60f.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Vektorski spojevi sada se čuvaju u QLR datotekama definicije sloja
### Mogućnost: Vidžet spoljnog resursa
Dostupan je novi vidžet obrasca „Spoljni resurs”, koji pruža potpuniji rad sa atributima namenjenim čuvanju putanja datoteka. Sledi celovit pregled njegovih mogućnosti:
- Možete zadati **filter ekstenzija** radi čuvanja samo određenih formata datoteka. Kada je filter podešen, birač prikazuje samo nazive koji mu odgovaraju; bilo koja datoteka i dalje se može izabrati upotrebom znaka \* u polju za pretragu. Sintaksa filtera ista je kao za [Qt vidžet QFileDialog::getOpenFileName](https://doc.qt.io/qt-4.8/qfiledialog.html#getOpenFileName).
- Možete zadati **podrazumevanu putanju**. Svaki put kada korisnik pokrene vidžet, birač datoteka otvara tu putanju, ako je podešena. U suprotnom koristi poslednju putanju izabranu kroz vidžet „Spoljni resurs”. Ako vidžet još nije korišćen, otvara putanju projekta.
- Možete uključiti **čuvanje relativnih putanja**. Tako se čuva samo deo putanje posle podrazumevane putanje, ako je podešena, ili putanje tekućeg projekta. To je posebno korisno za duge putanje u atributima ograničene dužine, poput tekstualnih shapefile atributa ograničenih na 254 znaka, ili pri izradi samostalnih arhiva projekta i podataka za distribuciju.
- Još jedna pogodnost je da se **putanje datoteka sada mogu prikazati kao hiperveze**. Klikom se povezana datoteka otvara direktno iz QGIS-a. Možete izabrati prikaz cele putanje ili samo naziva datoteke. Datoteka se otvara podrazumevanim programom operativnog sistema za njen format.
- Možete **koristiti URL umesto putanje datoteke**. Vidžet ga prepoznaje kao URL i omogućava direktno otvaranje povezane veb stranice u podrazumevanom pregledaču.
- Možete izabrati **čuvanje putanja direktorijuma umesto putanja datoteka**.
- Vidžet sadrži **ugrađeni preglednik dokumenata** za prikaz slika ili veb stranica direktno u QGIS-u. Njegov birač datoteka koristi sve prethodno navedene opcije.

Dodatna objašnjenja opcija nalaze se u oblačićima pomoći dijaloga podešavanja.

Glavni cilj novog vidžeta je ispravljanje i unapređivanje postojećih vidžeta „Naziv datoteke” i „Fotografija” i njihova zamena jedinstvenim vidžetom. Stari vidžeti trenutno su i dalje dostupni, ali će biti označeni kao zastareli i uklonjeni u QGIS-u 3.0. Preporučujemo da projekte već sada prebacite na novi vidžet „Spoljni resurs”.

**Ovu mogućnost razvili su**:
- [Denis Rouzaud](https://github.com/3nids)
- Matthias Kuhn iz [OPENGIS.ch](https://opengis.ch)
- [Médéric Ribreux](https://medspx.fr)

![image43](images/entries/d20edab2103d774f548a55552ca2dbe20ac39e67.png.400x300_q85_crop.webp)
### Mogućnost: Uređivanje relacija N:M
Ovo omogućava upravljanje podacima normalizovane relacione baze kroz relacije N:M, odnosno više prema više. U uređivaču relacija obrasca alatke za dodavanje, brisanje, povezivanje i raskidanje veza deluju i na spojnu tabelu kada se relacija prikazuje kao N:M.

Podešava se na kartici polja, gde se za relaciju može izabrati druga relacija, ako na spojnoj tabeli postoji odgovarajuća.

**Ograničenja:**

QGIS nije sistem za upravljanje bazama podataka.

Rad se zasniva na pretpostavkama o osnovnom sistemu baze podataka. Konkretno:
- na drugoj relaciji očekuje se `ON DELETE CASCADE` ili sličan mehanizam
- pri dodavanju objekata ne postavlja se automatski primarni ključ. Korisnike treba uputiti da ga zadaju ručno ili, ako vrednost dodeljuje baza, slojevi moraju biti u transakcionom režimu

![image44](images/entries/9f033883617b01432aae23c35be54070c1a9f5b3.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su Republika i kanton Nešatel i gradovi Pully i Vevey

Ovu mogućnost je razvio [Matthias Kuhn](http://opengis.ch)
## Digitalizacija
### Mogućnost: Podesiva boja privremene linije digitalizacije
Sada možete podesiti širinu i boju privremene linije koja se koristi pri digitalizaciji.

![image45](images/entries/40ef6c2f93c7697133ebede324fe9dafe40f42f0.png.400x300_q85_crop.webp)
### Mogućnost: Alatka za digitalizaciju praćenjem
Nova napredna alatka omogućava digitalizaciju objekata u jednom sloju praćenjem objekata drugog sloja.

Alatka za praćenje:
- koristi Dajkstrin algoritam najkraćeg puta da pronađe trase koje može pratiti
- može pratiti trase preko više zasebnih objekata
- može se koristiti sa naprednim alatkama za digitalizaciju, na primer za preoblikovanje
- može se uključiti i isključiti pritiskom na **T** tokom digitalizacije
- brza je i jednostavna za korišćenje

Više o ovoj mogućnosti pročitajte [ovde](http://www.lutraconsulting.co.uk/blog/2016/02/16/qgis-trace-digitising/) i u [ovom uputstvu](http://www.lutraconsulting.co.uk/products/autotrace/TraceDigitising).

Razvoj ove mogućnosti finansirali su: The Royal Borough of Windsor and Maidenhead, Neath Port Talbot County Borough Council, Ujaval Gandhi, Surrey Heath Borough Council, Matias Arnold, Northumberland National Park Authority, Buccleuch Estates Limited, Countryscape

![image46](images/entries/357ff84cf7685a2686a019ebe42f0012b495f79a.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Lutra Consulting](http://www.lutraconsulting.co.uk)
## Postavljanje oznaka
### Mogućnost: Kartografski režim postavljanja oznaka tačaka
U ovom režimu mogući položaji oznaka tačaka generišu se prema pravilima idealnog kartografskog postavljanja. Na primer, prednost se daje sledećim položajima, ovim redom:
- gore desno
- gore levo
- dole desno
- dole levo
- desno po sredini
- levo po sredini
- gore, blago udesno
- dole, blago ulevo

u skladu sa smernicama Krygiera i Wooda (2011) i drugih temeljnih kartografskih dela

Prioritet postavljanja može se zadati i za pojedinačni objekat pomoću liste prioritetnih položaja definisane podacima. Time se dozvoljavaju samo određeni položaji, pa, na primer, za priobalne objekte možete sprečiti postavljanje oznaka preko kopna.

![image53](images/entries/23cdbb38f45b05ea930fbeec8ad461e2616ef2a9.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Merenje rastojanja oznake od granica simbola
Kada je ovo podešavanje uključeno, rastojanje oznake meri se od granica iscrtanog simbola tačke umesto od same tačke. Posebno je korisno kada veličina simbola nije stalna, na primer ako je definisana podacima ili se u kategorisanom iscrtavaču koriste različiti simboli.

Ovo podešavanje dostupno je samo u novom kartografskom režimu postavljanja oznaka tačaka.

![image54](images/entries/9469a985c317ec310e8506e27da5148cedbb93c0.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Kontrola redosleda iscrtavanja oznaka
U dijalog svojstava oznaka dodata je kontrola njihovog z-indeksa. Ona prihvata i vrednosti definisane podacima za pojedinačne objekte i određuje redosled iscrtavanja. Oznake slojeva sa većim z-indeksom iscrtavaju se preko oznaka slojeva sa manjim.

Logika je dodatno prilagođena tako da, kada dve oznake imaju isti z-indeks:
- ako su iz istog sloja, manja oznaka uvek se iscrtava preko veće
- ako su iz različitih slojeva, iscrtavaju se istim redosledom kao slojevi, prema poretku u legendi

I dijagramima se može zadati z-indeks, ali bez definisanja podacima, radi kontrole redosleda oznaka i dijagrama.

Ovo *NE* omogućava iscrtavanje oznaka ispod objekata drugih slojeva, već samo kontroliše redosled oznaka preko karte.

![image55](images/entries/52f3e941b047714fbaf81adc7a226e4808a82d09.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Stvarno iscrtani simbol kao prepreka za oznake tačkastih objekata
Ranije se samo tačkasti objekat smatrao preprekom za moguće položaje oznaka. Ako se za tačku koristio veliki ili pomeren simbol, oznake su mogle da ga prekrivaju bez kazne za preklapanje sa preprekom.

Sada se pri utvrđivanju sudara oznake sa tačkastim objektom uzimaju u obzir stvarna veličina i pomeraj iscrtanog simbola. Zato QGIS u više situacija izbegava iscrtavanje oznaka preko simbola tačaka.

![image56](images/entries/7d4d3117427f938ec3a5a4a1ed013e8e4445db60.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je grad Uster

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
## Легенда слоја
### Mogućnost: Lepljenje stila na više izabranih slojeva ili sve slojeve grupe u legendi
Ova mogućnost omogućava lepljenje stila jednog sloja na grupu ili na izabrane slojeve.

![image57](images/entries/63fd1bfff18a108796c400edf127367f30f93c4b.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Salvatore Larosa
### Mogućnost: Filtriranje legende izrazom
Elementi legende sada se mogu filtrirati izrazom. Mogućnost je osmišljena prvenstveno za filtriranje simbolike zasnovane na pravilima ili kategorijama.

Filtriranje je dostupno i u legendi glavne aplikacije i u stavkama legende QGIS rasporeda.

![image59](images/entries/8c957ae820bc98f0a23a7d660abd40264af6e31d.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [Agence de l'Eau Adour-Garonne (Agencija za vode Adur–Garona)](http://www.eau-adour-garonne.fr)

Ovu mogućnost razvio je [Hugo Mercier / Oslandia](http://oslandia.com)
## Uređivač rasporeda karte
### Mogućnost: Nove opcije filtriranja elemenata legende
Uvedene su dve nove opcije filtriranja elemenata legende.

Prva, filtriranje izrazom, omogućava korisniku da zada izraz koji određuje koje objekte prikazati u legendi. Prikazuju se samo simboli za koje postoji odgovarajući objekat.

Druga opcija filtrira legendu rasporeda tako da sadrži samo stavke unutar tekućeg poligona atlasa.

![image58](images/entries/cf32cc889370df205de51af684c4e683c3ec2dc4.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Hugo Mercier (Oslandia)](http://oslandia.com/)
### Mogućnost: Dodatne putanje za šablone rasporeda
Sada možete zadati sopstvene putanje na kojima QGIS traži šablone rasporeda. Na primer, možete smestiti skup šablona u deljeni mrežni direktorijum i omogućiti korisnicima pristup pored lokalnih šablona na njihovim računarima. Putanjama za pretragu šablona upravlja se u `Settings -> Options -> Composer`.

![image60](images/entries/bd36891d76ee01ee79e516b0167f403a89fa49de.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Nathan Woodrow
### Mogućnost: Višestruki izbor rasporeda u upravljaču
Upravljač rasporedima sada podržava istovremeni rad sa više rasporeda. Možete otvoriti ili obrisati više njih odjednom tako što ih izaberete sa liste uz pritisnut taster Ctrl.

![image61](images/entries/2603b37c6a6ccec10f56f37951d9494cb44c8d0a.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Médéric Ribreux](https://medspx.fr)
## Додаци
### Mogućnost: Podrška za sistem autentifikacije u upravljaču dodacima
Upravljaču dodacima dodata je podrška za novi sistem autentifikacije. Korisnici mogu primeniti podešavanja autentifikacije pri povezivanju sa skladištima dodataka, a administratori uspostaviti pristup skladištima i/ili paketima za preuzimanje koji zahteva autentifikaciju.

![image62](images/entries/7b66e68eb37b27b0ecabcab7d0656985e222e8c0.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Boundless Spatial](http://boundlessgeo.com)

Ovu mogućnost je razvio Larry Shaffer
## Обрада
### Mogućnost: Novi algoritmi u verziji 2.14
#### QGIS geoalgoritmi:
- Uglađivanje: za uglađivanje linijskih ili poligonskih slojeva.
- Obrtanje smera linije.

#### GDAL/OGR geoalgoritmi:
- gdal2tiles: izrađuje direktorijum sa TMS pločicama, KML datotekama i jednostavnim veb preglednicima.
- gdal_retile: ponovo deli skup pločica i/ili izrađuje nivoe piramide popločanih podataka.

### Mogućnost: Obezbeđivanje kvaliteta jediničnim testovima
Radi dugoročne stabilnosti modula obrade uveden je novi okvir za testiranje.

Geoalgoritmi obrade izvršavaju se posle svake promene izvornog koda QGIS-a, a rezultat se poredi sa kontrolnim skupom podataka radi potvrde ispravnog ponašanja. Time se odmah dobija povratna informacija o mogućim regresijama.

Dodavanje novih testova moguće je i poželjno. Pročitajte više o tome [kako da učestvujete](https://www.opengis.ch/2016/02/04/increasing-the-stability-of-processing-algorithms/).

![image63](images/entries/4121e58bd51cfe5c8b2c0cd14d1420eaeb1f4473.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [projekat QGIS](https://www.qgis.org)

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Mogućnost: Unapređen panel alatki
Pojednostavljeni interfejs je uklonjen, a dodat je novi, pristupačniji sistem za upravljanje dobavljačima. Pretraga algoritama sada obuhvata i neaktivne dobavljače i predlaže njihovo uključivanje.

![image64](images/entries/2a135d5384f592e77938c59c0563cc2d0f6c3ebf.jpg.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Boundless Spatial](http://boundlessgeo.com/)

Ovu mogućnost je razvio Víctor Olaya
### Mogućnost: Grupne obrade mogu se sačuvati i kasnije ponovo učitati iz interfejsa grupne obrade
![image65](images/entries/f8dec7fbc9e74dc3f4078f9710984d44b26c4fa3.jpg.400x300_q85_crop.webp)
### Mogućnost: Informativniji dijalog algoritma
Uz parametre algoritma sada se prikazuje kratak opis, koji olakšava razumevanje njegove namene.

Grupne obrade sada se mogu pokrenuti i iz dijaloga algoritma, dugmetom „Pokreni kao grupnu obradu…”

![image66](images/entries/c4039a87ddc906921e5e3ce47f8c7aadc7ab2263.jpg.400x300_q85_crop.webp)
### Mogućnost: GRASS7 moduli v.net
Obrada u QGIS-u 2.14 sada uključuje GRASS module v.net, samo za GRASS7. To je skup algoritama za rad nad linijskim vektorskim slojevima koji predstavljaju grafove, odnosno mreže. [Graf](https://en.wikipedia.org/wiki/Graph_theory#Graph) je skup temena, čvorova ili tačaka međusobno povezanih granama, lukovima ili linijama. Skup grana često se naziva mrežom.

Pomoću modula v.net lako možete izračunati najkraći put između skupa čvorova mreže ili čak [kartu izohrona](https://en.wikipedia.org/wiki/Isochrone_map) iz skupa centralnih tačaka. Takođe možete jednostavno rešiti [složeni problem trgovačkog putnika](https://en.wikipedia.org/wiki/Travelling_salesman_problem) na osnovu mreže i skupa tačaka obilaska.

Algoritmi v.net često koriste linijski vektorski sloj za mrežu i tačkasti sloj sa čvorovima za proračun. Da biste izbegli probleme, mreža mora biti pravi graf: grane treba da budu povezane u temenima, bez presecanja između njih. Za izračunavanje troškova možete koristiti bilo koji atribut mrežnog sloja; njegova vrednost služi za obračun troška prolaska granom.

Sledi kratak pregled različitih algoritama uključenih u Obradu:
- v.net.alloc: dodeljuje podmreže najbližim centrima.
- v.net.allpairs: izračunava najkraće puteve između svih parova čvorova mreže.
- v.net.arcs: izrađuje lukove iz datoteke tačaka.
- v.net.articulation: izračunava [artikulacione tačke](https://en.wikipedia.org/wiki/Biconnected_component) mreže.
- v.net.bridge: izračunava [mostove](https://en.wikipedia.org/wiki/Bridge_%28graph_theory%29) mreže.
- v.net.centrality: izračunava stepen, centralnost, posredničku centralnost, bliskost i centralnost sopstvenog vektora svakog čvora mreže.
- v.net.components: izračunava jako i slabo povezane komponente mreže.
- v.net.connect: povezuje tačke, odnosno čvorove, sa najbližim lukovima mreže i po potrebi dodaje grane.
- v.net.connectivity: izračunava povezanost po temenima između dva skupa čvorova mreže.
- v.net.distance: izračunava najkraći put kroz mrežu između dva skupa čvorova.
- v.net.flow: izračunava najveći protok između dva skupa čvorova mreže.
- v.net.iso: izračunava kartu izohrona mreže iz skupa čvorova.
- v.net.nodes: izdvaja čvorove sloja mreže ili grafa.
- v.net.nreports: daje informacije o čvorovima.
- v.net.path: pronalazi najkraći put između dva čvora mreže.
- v.net.report: daje informacije o granama mreže.
- v.net.salesman: izračunava [put trgovačkog putnika](https://en.wikipedia.org/wiki/Travelling_salesman_problem) za zadati skup čvorova mreže.
- v.net.spanningtree: izračunava [razapinjuće stablo](https://en.wikipedia.org/wiki/Spanning_tree) mreže.
- v.net.steiner: izrađuje [Štajnerovo stablo](https://en.wikipedia.org/wiki/Steiner_tree_problem) za mrežu i zadate čvorove.
- v.net.visibility: izrađuje graf vidljivosti.

Za više informacija koristite karticu „Pomoć” svakog algoritma obrade v.net i direktno pročitajte [zvaničnu dokumentaciju GRASS-a 7](https://grass.osgeo.org/grass70/manuals/topic_network.html).

![image67](images/entries/655bbfccc4997a5a3e3d1f5c709da5277eef6000.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Médéric Ribreux](https://medspx.fr)
## Mogućnosti programiranja
### Mogućnost: Preuređen uređivač funkcija izraza
Sa automatskim čuvanjem

![image68](images/entries/b42e959476310932713777f75f5eced4826df20a.png.400x300_q85_crop.webp)
### Mogućnost: Čuvanje početnog Python koda u projektu
Dodaje opciju i uređivač za čuvanje početnog Python koda obrasca u projektu i bazi podataka, pošto pripada odeljku stilova.

![image69](images/entries/67bad1306d40aa9b32b64f4d025b77649ae2f775.png.400x300_q85_crop.webp)
### Mogućnost: Nove opcije filtriranja i sortiranja za QgsFeatureRequest
QgsFeatureRequest sada podržava zadavanje najvećeg broja vraćenih objekata. U mnogim slučajevima ograničenje se prosleđuje dobavljaču, što znatno poboljšava performanse kada je potreban samo određeni broj objekata.

QgsFeatureRequest sada podržava i zadavanje redosleda vraćenih objekata. I ovde se u mnogim slučajevima sortiranje prepušta dobavljaču i izvršava na serveru radi najboljih performansi.

![image70](images/entries/6e136c8a4bdf4361b9307f88175369b62d4648d6.png.400x300_q85_crop.webp)
### Mogućnost: Opcije prilagođenog Python koda obrasca objekta
Dodato je više opcija za prilagođeni Python kod obrasca objekta:
- učitavanje iz datoteke, pomoću vidžeta za izbor datoteke
- učitavanje iz okruženja, na primer iz dodatka ili početne Python funkcije
- direktan unos koda u vidžet za unos, kao nova opcija

Podešavanja, uključujući prilagođeni Python kod unet u dijalog, čuvaju se u projektu i QML podešavanjima stila i mogu se izvesti u bazu i vratiti iz nje.

![image71](images/entries/65e82ab529ee1287c631712127e1ac75f78d05c6.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.gov.it/)

Ovu mogućnost je razvio [Alessandro Pasotti (ItOpen)](http://www.itopen.it)
### Mogućnost: Nove PyQGIS klase u verziji 2.14
### Nove osnovne klase
- [QgsAttributeEditorElement](https://qgis.org/api/classQgsAttributeEditorElement.html)
  - apstraktna osnovna klasa za sve elemente obrasca sa prevlačenjem
- [QgsAttributeEditorContainer](https://qgis.org/api/classQgsAttributeEditorContainer.html)
  
  \- kontejner uređivača atributa, za njihovo vizuelno grupisanje u obrascu atributa
- [QgsAttributeEditorField](https://qgis.org/api/classQgsAttributeEditorField.html)
  - element za učitavanje vidžeta polja u obrazac
- [QgsAttributeEditorRelation](https://qgis.org/api/classQgsAttributeEditorRelation.html)
  - element za učitavanje vidžeta uređivača relacija u obrazac
- [QgsEditFormConfig](https://qgis.org/api/classQgsEditFormConfig.html)
  - čuva i postavlja parametre podešavanja obrazaca za uređivanje atributa
- [QgsFeatureFilterProvider](https://qgis.org/api/classQgsFeatureFilterProvider.html)
  
  \- pruža interfejs za neposrednu izmenu QgsFeatureRequest zahteva radi primene dodatnih filtera
- [QgsTracer](https://qgis.org/api/classQgsTracer.html) - omogućava izradu grafova i pretragu najkraćeg puta za vektorske slojeve
- [QgsTransactionGroup](https://qgis.org/api/classQgsTransactionGroup.html)
  - interfejs za grupisanje slojeva u jedinstvene transakcije uređivanja
- [QgsUnitTypes](https://qgis.org/api/classQgsUnitTypes.html) - pomoćne funkcije za različite jedinice i njihovo pretvaranje, na primer jedinice rastojanja i površine
- [QgsVirtualLayerDefinition](https://qgis.org/api/classQgsVirtualLayerDefinition.html)
  - klasa za rad sa definicijama virtuelnih slojeva
- [QgsVirtualLayerDefinitionUtils](https://qgis.org/api/classQgsVirtualLayerDefinitionUtils.html)
  - pomoćne alatke za rad sa objektima QgsVirtualLayerDefinition
- [Qgs25DRenderer](https://qgis.org/api/classQgs25DRenderer.html) - iscrtavač 2.5D simbola
- [QgsGeometryGeneratorSymbolLayerV2](https://qgis.org/api/classQgsGeometryGeneratorSymbolLayerV2.html)
  - sloj simbola generatora geometrija
- [QgsFeatureRequest.OrderByClause](https://qgis.org/api/classQgsFeatureRequest_1_1OrderByClause.html)
  - klasa za određivanje redosleda sortiranja polja u zahtevima za objekte
- [QgsFeatureRequest.OrderBy](https://qgis.org/api/classQgsFeatureRequest_1_1OrderBy.html)
  - lista klauzula za sortiranje prema prioritetu

### Nove klase grafičkog interfejsa
#### Vidžeti za ponovnu upotrebu:
- [QgsExternalResourceWidget](https://qgis.org/api/classQgsExternalResourceWidget.html)
  
  \- vidžet za prikaz putanje datoteke sa dugmetom za dijalog otvaranja i opcionim prikazom slika ili HTML datoteka
- [QgsFileWidget](https://qgis.org/api/classQgsFileWidget.html) - vidžet za izbor datoteke ili direktorijuma
- [QgsLegendFilterButton](https://qgis.org/api/classQgsLegendFilterButton.html)
  
  \- dugme alatke koje uključuje ili isključuje filtriranje legende prema sadržaju karte
- [QgsMapCanvasTracer](https://qgis.org/api/classQgsMapCanvasTracer.html)
  
  \- proširenje QgsTracer-a sa dodatnim funkcijama za rad sa prikazima karata
- [Qgs25DRendererWidget](https://qgis.org/api/classQgs25DRendererWidget.html)
  - vidžet za podešavanje svojstava 2.5D iscrtavača
- [QgsColorWidgetAction](https://qgis.org/api/classQgsColorWidgetAction.html)
  - radnja vidžeta za ugrađivanje birača boje u meni

#### Dijalozi za ponovnu upotrebu:
- [QgsStyleV2GroupSelectionDialog](https://qgis.org/api/classQgsStyleV2GroupSelectionDialog.html)
  - dijalog za grupisanje izbora u stilu
- [QgsGroupWMSDataDialog](https://qgis.org/api/classQgsGroupWMSDataDialog.html)
  - dijalog za podešavanje svojstava WMS grupe
- [QgsOrderByDialog](https://qgis.org/api/classQgsOrderByDialog.html)
  - dijalog za određivanje redosleda sortiranja polja

## QGIS Server
### Mogućnost: Parametar STARTINDEX u WFS GetFeature zahtevu
`` `STARTINDEX `` je standardan u WFS-u 2.0, a u WFS-u 1.0 predstavlja proširenje koje realizuje QGIS Server.

`STARTINDEX` omogućava preskakanje određenog broja objekata u rezultatu. U kombinaciji sa `MAXFEATURES` omogućava listanje rezultata WFS GetFeature zahteva po stranicama. Vrednost `STARTINDEX=0` znači početak od prvog objekta, bez preskakanja.

Ovu mogućnost je razvio [3Liz](http://3liz.com)
### Mogućnost: showFeatureCount u GetLegendGraphic
Dodat je nestandardni parametar **showFeatureCount** za prikaz broja objekata u legendi. Uključuje se postavljanjem parametra **showFeatureCount** na *TRUE* ili *1*.

Za ovu mogućnost potreban je virtuelni X server.

![image72](images/entries/95f13aa3a1f4cb4ca8cbf7ce30e6bb278e6b9cd8.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [3Liz](http://3liz.com)
### Mogućnost: Opcija za izbegavanje artefakata iscrtavanja uz ivice pločica
![image73](images/entries/1ded32aa2bb962fde1b9f00b891b2a04406be621.png.400x300_q85_crop.webp)
### Mogućnost: Provera podešavanja u svojstvima projekta
U svojstva projekta dodata je provera podešavanja radi lakše pripreme projekta za QGIS Server.

Provera otkriva greške poput:
- dupliranih naziva ili kratkih naziva koji se koriste kao OWS nazivi
- neispravnih OWS naziva
- nedostajućih kodiranja vektorskih slojeva

![image74](images/entries/c548fc562785f400d3000e7ae1f61705c333026c.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Ifremer](http://wwz.ifremer.fr/institut_eng/)

Ovu mogućnost je razvio [3Liz](http://3liz.com)
### Mogućnost: WMS INSPIRE mogućnosti
U svojstvima projekta korisnik može:
- uključiti INSPIRE mogućnosti
- izabrati jezik servisa među 24 zvanična jezika EU i 5 regionalnih jezika
- izabrati scenario metapodataka servisa i zadati njegove parametre

WMS 1.3.0 dokument mogućnosti odražava INSPIRE podešavanja.

![image75](images/entries/4ee445bcb5e9eab3fb9bf2eda8f9b1b81bbe21c0.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [3Liz](http://3liz.com)
### Mogućnost: Kratki nazivi slojeva, grupa i projekta
Brojni elementi imaju i **naziv** i **naslov**. Naziv je tekst za komunikaciju između računara, a naslov je namenjen ljudima. Na primer, skup podataka može imati opisni naslov *Najviša atmosferska temperatura*, a tražiti se skraćenim nazivom *ATMAX*.

Korisnici već mogu zadati naslove slojeva i projekta. Naziv za OpenGeospatial veb servise, OWS (WMS, WFS, WCS), zasniva se na nazivu iz stabla slojeva. Taj naziv više predstavlja oznaku za ljude nego identifikator za komunikaciju između računara.

Da bi korisnici mogli zadati naziv kao tekst za komunikaciju između računara, dodati su:
- polja kratkog naziva u svojstvima sloja
- dijalog WMS podataka za grupu stabla slojeva: kratki naziv, naslov i sažetak
- polja kratkog naziva u svojstvima projekta
- provera regularnim izrazom „\^\[A-Za-z\]\[A-Za-z0-9.\_-\]\*” u polju kratkog naziva, dostupna preko statičke metode
- element TreeName u fullProjectSettings

Ako su kratki nazivi zadati za slojeve, grupe i projekat, QGIS Server ih koristi kao nazive slojeva.

![image76](images/entries/e2345455bda9f0ed3da5e1c2750d6e2239ab8a86.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [3Liz](http://3liz.com)
## Симбологија
### Mogućnost: Pomoćnik za veličinu kod promenljive širine linije
![image77](images/entries/1d891425b0e1b9927ced6aab3e0353aed92608de.png.400x300_q85_crop.webp)
### Mogućnost: Providnost u parametrima boja SVG-a
U SVG datoteke koje nisu uključene u paket treba dodati:

`fill-opacity="param(fill-opacity)"`

and

`stroke-opacity="param(outline-opacity)"`

radi podrške za providnost.

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Jednostavno dupliranje slojeva simbola
U dijalog svojstava simbola dodato je dugme za dupliranje, koje olakšava dupliranje slojeva simbola.

![image78](images/entries/a6e2ad682852a2fb8b635395ec75f83ef584621d.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: 2.5D iscrtavač
Dodat je interfejs za podešavanje i iscrtavač koji olakšavaju objedinjavanje svih elemenata potrebnih za 2.5D efekat.

Omogućava podešavanje dela stila i namenjen je jednostavnoj pripremi prikaza.

Pošto je svaki deo sistema zasnovan na unutrašnjem mehanizmu iscrtavanja i simbolike QGIS-a, postoji mnogo prostora za fino podešavanje. Da biste pristupili svim mogućnostima, posle izrade promenite iscrtavač u stepenovani, kategorisani ili iscrtavač sa jednim simbolom i moći ćete da stil potpuno prilagodite svojim potrebama.

**Ovu mogućnost razvili su**:
- Matthias Kuhn iz [OPENGIS.ch](https://opengis.ch)

**Razvoj ove mogućnosti finansirali su**:
- Regionalni savet Pikardije
- ADUGA
- Grad Nion
- Wetu GIT cc

![image79](images/entries/8d66f8838011e7bc8fae540d56bf9ef6db20db68.jpg.400x300_q85_crop.webp)
### Mogućnost: Definisanje redosleda iscrtavanja objekata
Kada objekte treba iscrtati određenim redosledom, možete ga zadati proizvoljnim izrazom.

To se podešava u dijalogu simbolike sloja i može biti jednostavno polje ili složen izraz.

Možete izabrati rastući ili opadajući redosled i da li NULL vrednosti dolaze prve ili poslednje.

Ako je moguće, zahtev se šalje bazi, zavisno od složenosti izraza i dobavljača sloja. U suprotnom se sortiranje izvršava na lokalnom računaru.

2.5D iscrtavač to koristi za iscrtavanje objekata prema udaljenosti od „kamere”.

Dostupno je i dodacima:

    layer.getFeatures( QgsFeatureRequest().setOrderBy( 'name' ) ) -- alphabetical by name
    
**Ovu mogućnost razvio je**: Matthias Kuhn iz [OPENGIS.ch](https://opengis.ch) **Razvoj su finansirali**: Regionalni savet Pikardije, ADUGA, Grad Nion, Wetu GIT cc

![image80](images/entries/e06cf21a35e070a28ce5b3b98c92f2fb1c1b881d.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Mogućnost: Simboli generatora geometrije
Simboli generatora geometrije koriste mehanizam izraza za izmenu geometrije pre iscrtavanja ili čak izradu novih geometrija tokom iscrtavanja prema atributima objekta.

Mogu se koristiti različiti prostorni operatori, poput bafera, pomeranja, preseka i izvlačenja, sa parametrima zasnovanim na atributima, samo za iscrtavanje, bez menjanja izvornih podataka.
### Примери
#### Pomeranje geometrije
Koristi se za krov u 2.5D iscrtavaču

    translate( $geometry, 10, 10 )
    
#### Stil ispune za granicu poligona
Generiše poligon koji predstavlja konturu izvornog poligona, kao na primeru

    difference( buffer( $geometry , 250 ), buffer( $geometry, -250 ) )
    
Različiti slojevi simbola mogu sadržati različite generatore geometrije, što omogućava istovremeni prikaz više verzija geometrije. Primer je 2.5D iscrtavač.

![image81](images/entries/b06b6bc93644c051c13de162b45d9486b7af769a.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su Regionalni savet Pikardije, ADUGA, Grad Nion, Wetu GIT cc

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
## Korisnički interfejs
### Mogućnost: Osvežavanje tabele atributa
Sada je dostupna opcija za ponovno učitavanje atributa u tabeli atributa.

![image82](images/entries/4623399cb1f63e2c6fa80c72a6aea17b6c63bb3e.png.400x300_q85_crop.webp)
### Mogućnost: Direktno podešavanje boja simbola iscrtavača i klasa iz kontekstnog menija legende
U meniju se prikazuje kružni birač boje, kojim možete interaktivno menjati boju simbola bez otvaranja dijaloga!

![image83](images/entries/3159457a414ea61f8f40659af5c9561882a44fe1.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Direktno uređivanje simbola legende iz stabla slojeva
U meni desnog klika podređene stavke legende iscrtavača, na primer kategorije kategorisanog iscrtavača, dodata je stavka „Uredi simbol”. Otvara dijalog uređivača simbola za direktnu izmenu simbola klase. Mnogo je brže od otvaranja svojstava sloja i kartice stila. Uređivač možete odmah otvoriti i dvostrukim klikom na podređenu stavku.

![image84](images/entries/e7b2447e329507f0b27e855111ffa038b1ccc353.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)
### Mogućnost: Prikazivanje i skrivanje svih stavki legende kroz kontekstni meni
Omogućava uključivanje ili isključivanje svih simbola kategorisanih, stepenovanih i slojeva zasnovanih na pravilima kroz meni desnog klika na stavku. Ranije je svaka stavka morala ručno da se uključi ili isključi.

![image85](images/entries/c526cf9c28c92dde193490a2707c1fe2e0a58ea6.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Nyall Dawson](http://nyalldawson.net)

{{<content-end >}}
