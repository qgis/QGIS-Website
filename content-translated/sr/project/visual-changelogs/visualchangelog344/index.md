---
HasBanner: false
draft: false
releaseDate: '2025-06-20'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.44
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.44{#changelog344 }
<img src="images/projects/3807b5d1851cc87bda040f637e1f4024bc11c58a.png" class="img-responsive img-rounded center-block" />

Datum izdanja: 2025-06-20

Projekat QGIS sa ponosom objavljuje QGIS 3.44, važno izdanje koje zaokružuje seriju QGIS 3. Ono stiže u živom i sve većem ekosistemu slobodnih geoprostornih alatki i biblioteka otvorenog koda, uz podršku zajednice koja osnažuje korisnike širom sveta. Nadograđujući čvrste temelje prethodnih verzija, QGIS 3.44 svim korisnicima pruža stabilan i doteran rad dok projekat prelazi na savremeni okvir Qt6 sa predstojećim izdanjem [QGIS 4.0](https://blog.qgis.org/2025/04/17/qgis-is-moving-to-qt6-and-launching-qgis-4-0/) u oktobru 2025.

Kao poslednje izdanje sa novim mogućnostima u grani QGIS 3.x, ova verzija obezbeđuje pouzdano okruženje za postojeće postupke rada. Autori dodataka mogu očekivati lak prelazak između izdanja jer će QGIS 4.0 zadržati zastarele API-je radi smanjivanja napora oko kompatibilnosti i omogućavanja razvoja ekosistema zajedno sa osnovnom aplikacijom.

Iako usredsređeno na stabilnost i doterivanje, izdanje ipak donosi niz značajnih poboljšanja koja unapređuju rad i pomažu korisnicima u geoprostornim zadacima. Ona obuhvataju upravljanje bazama podataka i povezivanje, prilagodljivije dobavljače podataka i nove postavke projekta. Poboljšani su i omiljeni delovi poput alatki obrade i QGIS izraza, dok kartografske mogućnosti napreduju novinama za oznake i rasporede.

Za brz pregled svih novih mogućnosti pogledajte [video sa najvažnijim novinama na YouTube-u](https://www.youtube.com/watch?v=5a02yaDKAiE).

[![](https://img.youtube.com/vi/5a02yaDKAiE/0.jpg)](https://www.youtube.com/watch?v=5a02yaDKAiE)

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora koji su projektu dali veće ili manje finansijske priloge dostupna je na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za članove koji pružaju podršku](https://qgis.org/en/site/about/sustaining_members.html). Podrškom QGIS-u pomažete finansiranje redovnih sastanaka programera, održavanje projektne infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih sponzora navedena je ispod — veliko hvala svim sponzorima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.
## Временско
### Mogućnost: Vremenska dimenzija čvora WMS-T grupe
Za WMS-T slojeve dodata je opcija koja omogućava čvoru grupe u stablu slojeva da izloži vremensku dimenziju.

Polje za potvrdu u svojstvima WMS grupe uključuje izračunavanje vremenske dimenzije. Kada je uključeno, ona se rekurzivno generiše na osnovu vremenskih dimenzija podređenih slojeva.

Grupa sa isključenim izračunavanjem vremenske dimenzije ne prosleđuje vremenske dimenzije svojih podređenih slojeva nadređenoj grupi.

Dodat je i opseg datuma vremenske dimenzije u skladu sa standardima OGC WMS i ISO8601.

<img src="images/entries/4916ef1bc94c95cbcb5b66d83e4c4093fe411693" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Fiksni datum i vreme u vremenskom režimu rastera
Omogućava izbor fiksnog datuma i vremena u vremenskim svojstvima rasterskog sloja, tako da se početak i kraj vremenskog opsega izvode iz jedne ulazne vrednosti.

<img src="images/entries/d61699232fef2797a38e3fcbe18c65d889896308" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## Korisnički interfejs
### Mogućnost: Otvaranje određene kartice panela dnevnika poruka
QGIS sada podržava otvaranje poruka na određenoj kartici panela dnevnika poruka.

To se, na primer, može koristiti za neposredno otvaranje kartice određenog dobavljača ili dodatka.

Metoda `openMessageLog` proširena je tako da prihvata ime kartice kao parametar. Ako zadato ime ne postoji, panel se prikazuje u svom postojećem stanju.

Ova izmena uključuje i proširenu iface metodu `iface.openMessageLog( tab_name )`.

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Симбологија
### Mogućnost: Brisanje nekorišćenih kategorija u vidžetu kategorizovanog iscrtavača simbola
Vidžetu kategorizovanih simbola dodata je opcija za grupno uklanjanje nekorišćenih kategorija.

Ona automatski prepoznaje i uklanja sve kategorije za koje nema poklapanja u polju atributa ili izrazu korišćenom za kategorizaciju sloja.

To je naročito korisno za odsečeni podskup podataka koji je nasledio veliki skup kategorizovanih stilova.

<img src="images/entries/85eb6c595a8e44e2fd6deb1586215bc523861dfd.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Ben Wirf](https://github.com/benwirf)
## Postavljanje oznaka
### Mogućnost: Margine oko oznaka i sprečavanje dupliranih oznaka
Za oznake vektorskih slojeva uvedene su dve nove postavke:
- Margina oko oznaka: omogućava zadavanje margine oko oznaka sloja, sprečavajući postavljanje svih drugih oznaka bliže od zadatog rastojanja.
- Spreči duplirane oznake: uklanja oznake unutar najmanjeg rastojanja kroz SVE slojeve, uz razlikovanje velikih i malih slova.

Time se može poboljšati izgled oznaka u složenim geografskim situacijama, poput putnih mreža, gde kolovozi odvojenih smerova, servisni putevi i drugi elementi mogu proizvesti mnogo jednakih oznaka na malom prostoru.

<img src="images/entries/efc5a69fe9fa346ba7b2d6b9c3ec2b6d57b731d0.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## 3D mogućnosti
### Mogućnost: Alatka poprečnog preseka
Dodata je nova alatka za pravljenje poprečnih preseka u 3D sceni. Korisnik bira željenu oblast u 2D prikazu karte klikom na tri tačke — početnu, završnu i debljinu preseka. Zatim se u 3D prikazu filtrira sve izvan te oblasti, a kamera se pomera da oblast posmatra sa strane.

U poređenju sa podešavanjem obuhvata 3D prikaza, alatka poprečnog preseka brža je za upotrebu jer ne mora ponovo da učitava celu scenu pri uključivanju ili isključivanju preseka, a podržava i rotirane pravougaone oblasti.

<img src="images/entries/8034dbe7d55e297f052ef4d310beab10a56ddbb5.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su Septima i Klimadatastyrelsen

Ovu mogućnost je razvio [Matej Bagar](https://github.com/Withalion)
### Mogućnost: Prikaz globusa
Pored tradicionalnog 3D prikaza zasnovanog na projektovanom CRS-u, dostupan je novi režim 3D scena — prikaz globusa.

Svaki tip sloja karte može se koristiti kao 2D tekstura globusa, a podržani su i 3D iscrtavači slojeva popločanih scena i oblaka tačaka.

Prikaz globusa koristi elipsoid projekta za generisanje mreže globusa. Mogu se koristiti i druga nebeska tela, poput Marsa ili Meseca, ako je CRS projekta odgovarajuće podešen.

Više informacija:
- [QEP \#301 — Velike scene i globus u QGIS 3D-u](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301)
- [Tekst na Cesium blogu](https://cesium.com/blog/2025/06/20/3d-globe-view-now-available-in-qgis/)

<img src="images/entries/b0ebe685540c3191ad07235d63e45176e9694551.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Cesium Ecosystem Grant

Ovu mogućnost su razvili Lutra Consulting i North Road
### Mogućnost: Podrška za velike 3D scene
U ranijim verzijama QGIS-a 3D prikazi nisu ispravno radili sa scenama većim od 50–100 kilometara zbog problema brojčane preciznosti. Kamera se kretala nepredvidivo, čak do neupotrebljivosti, ili su objekti podrhtavali pri približavanju. To je sada ispravljeno za lokalne scene i scene globusa, kao što opisuje [QEP 301](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301).

Razvoj ove mogućnosti finansirao je Cesium Ecosystem Grant

Ovu mogućnost su razvili Lutra Consulting i North Road
## Oblaci tačaka
### Mogućnost: Ažuriranje pdal_wrench na verziju 1.2
To donosi:
- Bolju podršku za virtuelne oblake tačaka (VPC) u algoritmima obrade
- Mogućnost neposrednog izlaza u oblak tačaka optimizovan za oblak (COPC) za različite formate

Detalje drugih unapređenja potražite u [pregledu izmena pdal_wrench](https://github.com/PDAL/wrench/releases/tag/v1.2).

Razvoj ove mogućnosti finansirao je Landesamt für Vermessung und Geoinformation Vorarlberg

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: COPC izlaz za PDAL algoritme
Zahvaljujući nadograđenoj zavisnosti pdal_wrench, izlazi PDAL algoritama mogu se generisati kao oblaci tačaka optimizovani za oblak

Razvoj ove mogućnosti finansirao je Landesamt für Vermessung und Geoinformation Vorarlberg

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Automatsko korišćenje COPC indeksnih fajlova u alatkama obrade
Ako COPC fajl ima dostupan indeks, QGIS ga sada podrazumevano automatski koristi pri obradi. To ubrzava pojedine operacije, poput odsecanja.

Razvoj ove mogućnosti finansirao je Landesamt für Vermessung und Geoinformation Vorarlberg

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Uređivanje oblaka tačaka
Slojevi oblaka tačaka sada se mogu uređivati u 3D prikazima karte. Korisnici biraju atribut za izmenu, ciljnu vrednost i zatim interaktivno biraju tačke koje treba izmeniti.

Postoji više alatki karte za izbor tačaka za uređivanje:
- Изабери полигоном
- Изабери четкицом
- Izaberi iznad/ispod linije

Korisnici mogu filtrirati uređivane tačke QGIS izrazima, tako da se vrednost atributa promeni samo određenim tačkama.

<div class="col-lg-8 col-md-offset-1">

<div class="iframe">

<div id="player">

</div>

<div class="player-unavailable">

# Došlo je do greške.{#changelog344 }
<div class="submessage">

<a href="https://www.youtube.com/watch?v=TRxW-g0HYjU" target="_blank">Pogledajte ovaj video na www.youtube.com</a> ili uključite JavaScript ako je isključen u vašem pregledaču.

</div>

</div>

</div>

</div>

Razvoj ove mogućnosti finansirali su Septima i Klimadatastyrelsen

Ovu mogućnost je razvio Lutra Consulting
## Rasporedi za štampu
### Mogućnost: Automatsko prelamanje teksta legende rasporeda nakon zadate dužine
Postavka automatskog prelamanja omogućava prelamanje teksta legende posle fiksne dužine reda zadate u milimetrima.

Time se sprečava prevelika širina automatski generisanih legendi.

<img src="images/entries/ec81517776eea3e38142ca38436789fbdb9e7f9a.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je North Road zahvaljujući SLYR-u

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Izrazi
### Mogućnost: Funkcija repeat i tekstualna varijanta funkcije reverse
Novi izrazi uključuju:
- Novu funkciju 'repeat', koja ponavlja tekst zadati broj puta
- Tekstualnu varijantu funkcije 'reverse', koja omogućava obrtanje teksta

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Funkcije izraza za pravljenje CRS-a iz tekstualne definicije i preuzimanje authid iz CRS-a
Dodate su nove funkcije izraza za upravljanje koordinatnim referentnim sistemima:
- **crs_from_text**: pravi koordinatni referentni sistem iz tekstualne definicije. Definicija može biti CRS kod u formatu `auth:id`, WKT definicija ili PROJ tekstualna definicija CRS-a.
- **crs_to_authid**: vraća identifikator koordinatnog referentnog sistema u formatu `authority:id`, npr. `EPSG:4326`.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
## Digitalizacija
### Mogućnost: Pravila spajanja
Slično postojećim pravilima deljenja i dupliranja, QGIS sada podržava pravila spajanja, koja određuju početne vrednosti u dijalogu spajanja objekata.

Pravila se podešavaju za svako polje u obrascu atributa dijaloga svojstava sloja, u odeljku „Pravila” podešavanja polja.

Metode pravila obuhvataju:
- Zbir: samo brojčana polja, zbir vrednosti
- Ponderisano geometrijom: samo brojčana polja, koristi prosek ponderisan geometrijom
- Podrazumevana vrednost: koristi podrazumevanu vrednost zadatu u QGIS-u
- Poništi polje: prazni polje i koristi podrazumevanu vrednost dobavljača podataka, ako postoji. Ako vrednost nije zadata, koristi se vrednost prvog objekta, što je trenutno podrazumevano ponašanje
- Najveća geometrija: koristi vrednost objekta sa najvećom geometrijom, određenom dužinom za linije, površinom za poligone ili brojem delova za višetačkaste tipove
- Najmanja vrednost: samo brojčana polja, najmanja vrednost
- Najveća vrednost: samo brojčana polja, najveća vrednost
- Postavi na Null: postavlja vrednost polja objekta na NULL

<img src="images/entries/544229ddb1a9eb37b3deacd955241731f8aa4c59.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je Nacionalna geodetska uprava Finske.

Ovu mogućnost je razvio [Juho Ervasti](https://github.com/JuhoErvasti)
## Upravljanje podacima
### Mogućnost: Korišćenje HEIGHT_AVERAGE iz RPC-a kada je dostupan
QGIS sada preciznije postavlja satelitske snimke, naročito proizvode DIMAP / Pleiades NEO.

Zahvaljujući ovom poboljšanju, te vrste satelitskih snimaka prikazuju se na ispravnom geografskom položaju sa većom preciznošću, čak i bez dodatnih podataka o visini.

<img src="images/entries/6dac68ebcbe251181b8b878ca25e96bee1bf2b33" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Prilagođavanje polja pri uvozu tabela baze
Dijalog uvoza tabele baze proširen je novim odeljkom za mapiranje polja, koji korisnicima daje kontrolu nad poljima napravljene tabele.

Korisnici mogu preimenovati polja, zadati tačne odredišne tipove i prilagoditi izvorni izraz za svako izlazno polje.

Polja se mogu izostaviti iz uvoza, a mogu se praviti i nova polja koja ne postoje u izvornoj tabeli.

<img src="images/entries/100dca954811ba2396b0fa2fa7edbbaec32dadb0" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opciono filtriranje po obuhvatu ili izrazu pri uvozu tabela u bazu
Pri uvozu tabele u bazu preko pregledača korisnik sada može filtrirati kopirane zapise po obuhvatu ili izrazu.

<img src="images/entries/ac84f4eff2203d0b08b4577eeafa37cff09a6db1" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Sačuvani upiti u prozoru za izvršavanje SQL-a
Dijalog „Izvrši SQL” sada podržava sačuvane upite, prenoseći tu mogućnost DB Manager-a u nove alatke pregledača.

Korisnici mogu umetati sačuvane upite u trenutni upit, čuvati nove upite i uklanjati ih pomoću nove radnje na traci alatki.

Upiti se mogu čuvati u trenutnom projektu ili lokalnom korisničkom profilu.

<img src="images/entries/b4d094f69e11aee5f1e2de7ad1ea40d3118b32fb.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Čuvanje i učitavanje SQL upita iz dijaloga za izvršavanje i ažuriranje SQL-a
Dijalozima za izvršavanje i ažuriranje SQL-a dodata je podrška za čuvanje i učitavanje SQL upita u .sql tekstualne fajlove i iz njih. Time se mogućnost DB Manager-a prenosi u osnovne alatke za veze sa bazama zasnovane na pregledaču.

Korisnički interfejs prati isto ponašanje kao drugi standardni delovi QGIS-a, poput uređivača skripti za obradu, uz radnje trake alatki za čuvanje i učitavanje i nove standardne radnje kopiranja, nalepljivanja, opozivanja i ponavljanja.

<img src="images/entries/6f5e0b09c033f427fb7f9162d1b2be5a763d674c" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodavanje dodatnih OAuth2 tokena u zaglavlja
Napredne opcije podešavanja OAuth2 sada mogu dodavati tokene koje šalje krajnja tačka za OAuth2 tokene kao zaglavlja HTTP(S) zahteva. To omogućava prilagodljivije OAuth konfiguracije, na primer kada dobavljač u odgovor sa tokenom dodaje OpenID tokene.

Ova izmena integrisana je u upravljanje pristupnim podacima i dostupna je za sve OAuth2 servise.

<img src="images/entries/2a9dadb3cfbf35b2efea8c7cd9dd4fe49ffbc292" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Promena velikih i malih slova imena polja pri uvozu vektorskih slojeva
Dijalog uvoza vektora za prenos vektorskih slojeva u izvore podataka sada podržava automatsko pretvaranje svih imena polja u mala ili velika slova.

<img src="images/entries/dc2c1e575d451c7bd98fb6c3b0a7cebe2800fe04" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Uvoz samo izabranih objekata u tabelu baze
Pri uvozu objekata sloja u tabelu baze nova opcija dijaloga omogućava uvoz samo izabranih objekata. Opcija je dostupna samo ako na uvoznom sloju postoji trenutni izbor.

<img src="images/entries/4a0b7ca2843d5acb9b2c3b3b2a237d6f7e55a308" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Obrasci i vidžeti
### Mogućnost: Prebacivanje između imena polja i alternativnih naziva u obrascima
U skladu sa [QEP 401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md), svojstva vektorskog sloja prešla su na prikaze stabla zasnovane na modelima.

To je omogućilo nove mogućnosti, uključujući prebacivanje između imena i alternativnih naziva polja u panelima dostupnih vidžeta i rasporeda obrasca.

Dodatna unapređenja obuhvataju:
- Polja bez odgovarajućeg izvora istaknuta su u rasporedu obrasca, slično neispravnim relacijama.
- Poboljšanja neispravnih relacija: zadržavanje imena relacija kada je relacija i dalje dostupna u upravljaču relacijama,

<img src="images/entries/5501d969ec51c06d6ecf49c691c484bec4d08b33.gif" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://qgis.ch/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: Polje za pretragu u dizajneru obrasca atributa
U skladu sa [QEP#401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md), dizajner obrazaca prevlačenjem sada ima polje za pretragu i filtriranje stavki po imenu ili alternativnom nazivu. To znatno olakšava rad sa tabelama i skupovima podataka koji imaju mnogo atributskih polja.

Ovaj filter deluje u panelu dostupnih vidžeta i panelu rasporeda obrasca.

<img src="images/entries/3fefddf7d32b70bf849e390847eca7904ca85ea0.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://qgis.ch)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Alatke za analizu
### Mogućnost: Ulazni parametri u alatkama modelara
Grafičkom modelaru dodat je jedinstveni panel „Alatke”, koji objedinjuje objekte iz panela Ulazi i Algoritmi. To pojednostavljuje interfejs modelara, omogućavajući upotrebu filtera pretrage umesto upravljanja zasebnim karticama alatki.

<img src="images/entries/2372c98c1724436a5d872bab22bd356ab6bae5d8.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [Hauts-de-France](https://www.hautsdefrance.fr/)

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)
## Обрада
### Mogućnost: Prenošenje SAGA algoritma „Fill Sinks Wang & Liu” u izvornu alatku
Činilo se da je ova veoma tražena alatka nestabilna i sklona greškama pri pokretanju preko dodatka SAGA obrade.

Dostupna je nova izvorna alatka koja pruža optimizovan, stabilan i efikasan rad odmah po instaliranju.

Pošto je ova implementacija kopija SAGA implementacije, greške izvornog koda postojaće i u novoj izvornoj alatki.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Interfejs opcija pravljenja u rasterskom kalkulatoru
Opcije pravljenja rastera sada su dostupne u interfejsu rasterskog kalkulatora, i u izvornom dijalogu i u dijalogu algoritma obrade.

<img src="images/entries/f95b1f5cf9163bbb300ce45564d4e1a7a0877271.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Privremeni izlaz grupne obrade
Privremeni izlazni slojevi sada su podržani u grupnoj obradi, što olakšava generisanje međurezultata i efikasnije isprobavanje.

<img src="images/entries/6c4eab5ac90474f0d924f460586ff36b9c8df288.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Osnovna podrška za prevlačenje u dizajneru modela
QGIS grafički modelar sada podržava nezavisne priključke povezane sa čvorovima modela, koji se mogu interaktivno povezivati prevlačenjem.

Time korisnici mogu brzo i jednostavno povezati izlaz jednog čvora sa određenim ulazom drugog, bez pojedinačnog podešavanja ulaza svakog čvora.

<img src="images/entries/00050aa06ae1565769944d24e26b9d938da2df6c.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)
### Mogućnost: Algoritam obrade za rang rastera
Novi algoritam „Rang rastera” prima kolekciju rastera i pravi izlaz čije vrednosti ćelija odgovaraju zadatom rangu u uređenoj listi vrednosti ćelija preuzetih iz ulaznih rastera.

Na primer, ako je lista ulaznih vrednosti određene ćelije \[10,20,30,40\], a rang je 2, izlazna vrednost biće 20.

Algoritam podržava i negativni rang indeksa. Za istu listu ulaznih vrednosti, \[10,20,30,40\], uz rang -2 izlazna vrednost bila bi 30.

Algoritam nudi i dva načina obrade vrednosti bez podataka. Podrazumevano se one izostavljaju iz liste, a izlazna ćelija dobija vrednost bez podataka samo ako je rang veći od dužine liste vrednosti. Korisnici mogu izabrati i drugo ponašanje, u kome jedna ili više vrednosti bez podataka u ulaznim slojevima daju vrednost bez podataka i u odgovarajućoj izlaznoj ćeliji.

<img src="images/entries/8fe5df608b4c445246e6e0f4379304e062e20b88" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Opcije aplikacije i projekta
### Mogućnost: Postavka projekta za izračunavanje razmere, uključujući novu metodu „razmera na ekvatoru”
Dodata je nova postavka na nivou projekta za metodu izračunavanja razmere, sa opcijama:
- pri vrhu karte
- pri dnu karte
- u sredini karte
- horizontalni prosek
- razmera na ekvatoru

Promena metode razmere utiče na brojne delove sistema:
- Novi razmernici rasporeda podrazumevano koriste metodu izračunavanja razmere projekta
- Izračunavanje razmere se prilagođava i utiče na:
  - iscrtavanje karte u vidžetu statusne trake
  - `@map_scale` i slične API metode povezane sa razmerom
  - vidljivost slojeva i simbola zasnovanu na razmeri
- Algoritmi obrade koji iscrtavaju karte uvažavaju metodu izračunavanja razmere projekta
- Metoda razmere utiče na iscrtavanje karte QGIS servera

Ova postavka NE utiče na veličine simbolike zadate u jedinicama karte.

Nova metoda „razmera na ekvatoru” uvek izračunava razmeru na ekvatoru, bez obzira na stvarni vidljivi obuhvat karte. Može obezbediti doslednu, stalnu razmeru za karte u geografskim referentnim sistemima, nezavisno od vidljivih geografskih širina. Ova metoda primenjuje se samo pri izračunavanju razmera u referentnom sistemu zasnovanom na stepenima.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Filter više kodova država za Nominatim geokoder lokatora
Nova opciona vrednost podešavanja Nominatim geokodera lokatora omogućava ograničavanje rezultata na jednu ili više država unosom liste [dvoslovnih kodova država](https://wiki.openstreetmap.org/wiki/Nominatim/Country_Codes) razdvojenih zarezima.

<img src="images/entries/ad98e211c26bc952c65e8c84b0323c866cc293f0" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [level2](https://level2.si/)

Ovu mogućnost je razvio [Uroš Preložnik](https://github.com/uprel)
## Grafikoni profila
### Mogućnost: Podrška za pokazatelje pododeljaka
Grafikoni profila sada podržavaju pokazatelje pododeljaka, prikazane kao vertikalne linije u alatki profila. To se zasniva na rezultatima [QEP#260](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/260) i podržava prilagođenu simboliku pokazatelja, uz njihov prikaz u visinskom profilu i elementima rasporeda za štampu.

<img src="images/entries/4eb01abb7bde11412b39323f0dc89ac13958e050.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je BRGM

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## Претраживач
### Mogućnost: Istorija SQL upita u pregledaču
Panel istorije upita baze sada se prikazuje u dijalogu za izvršavanje SQL-a u pregledaču, u skladu sa [QEP#332](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-332-sql-query-history.md).

Time je dodata nova radnja najvišeg nivoa za otvaranje prozora istorije upita.

<img src="images/entries/0790aa10b23a8a21663586201234bb438b88bb21.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je QGIS grant program 2025

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Bolje upravljanje projektima sačuvanim u PostgreSQL-u
QGIS sada u pregledaču uključuje opcije za rad sa QGIS projektima sačuvanim u PostGIS bazi podataka. Nove mogućnosti uključuju:
- Преименуј пројекат
- Избриши пројекат
- Дуплирај пројекат
- Premesti projekat u šemu

<img src="images/entries/2ab1e23aae557053f6271e23db145fc791f425ee" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Dijalog sa opcijama za kontrolu uvoza tabela kroz pregledač
Novi dijalog traži detaljnije podešavanje uvoza pri prevlačenju slojeva u izvore podataka u QGIS pregledaču, prenoseći mogućnosti uvoza podataka iz dodatka DB Manager.

Ovo radi samo kada je izabran jedan sloj; pri izboru više slojeva uvoz se i dalje odmah izvršava.

Dodata je i stavka kontekstnog menija „Uvezi vektorsku tabelu..” za neposredan uvoz slojeva trenutnog projekta u ciljnu šemu.

Opcije dijaloga uključuju:
- Preimenovanje odredišne tabele
- Zamenu odredišta
- Postavljanje primarnog ključa
- Postavljanje kolone geometrije
- Postavljanje odredišnog CRS-a
- Postavljanje komentara izlazne tabele

Ovaj rad zahtevao je preradu više internih arhitektonskih elemenata implementacije QGIS pregledača i dobavljača podataka. Delimično se zasniva na radu [@JanCaha](https://github.com/JanCaha) na prenošenju uvoza u Postgres iz DB Manager-a u QGIS pregledač.

Ova mogućnost trenutno ne podržava Oracle baze zbog stare funkcionalnosti koju koristi Oracle dobavljač podataka.

<img src="images/entries/eedf110211aebb2acf61d89108d15ada41b616c8" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Premeštanje tabele u drugu šemu za PostgreSQL dobavljača
PostgreSQL tabele sada se mogu premeštati u drugu šemu neposredno u QGIS pregledaču.

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Preimenovanje polja za PostgreSQL
QGIS sada podržava preimenovanje polja PostgreSQL tabela neposredno u interfejsu QGIS pregledača.

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Dobavljači podataka
### Mogućnost: WFS parametar featureMode
URI i interfejs WFS dobavljača sada podržavaju parametar "featureMode", sa opcijama:
- default (koristi podrazumevano podešavanje servera)
- SimpleFeatures (uključuje pojednostavljivanje vraćenih objekata)
- ComplexFeatures (isključuje pojednostavljivanje vraćenih objekata)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Postavka veze za ograničavanje PostgreSQL šeme
Ova mogućnost omogućava zadavanje jedne šeme na koju se ograničava Postgres veza, slično odgovarajućoj postavci Oracle dobavljača.

Kada je postavljena, samo tabele odgovarajuće šeme uključuju se u panel pregledača i izbor izvora podataka za tu vezu.

Time se smanjuje rad baze potreban za popunjavanje tabela veze ka velikom skladištu baze podataka.

<img src="images/entries/14da725b2b420a05075ba1b09c83786bf5c839f3" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Regiodata

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Korišćenje POST zahteva za WFS veze
Povezivanje sa WFS serverom podrazumevano koristi GET zahteve, ali korisnici sada mogu podesiti pojedinačne WFS veze da koriste HTTP metodu POST, radi prilagodljivijeg podešavanja veb servisa.

<img src="images/entries/4a70618846a5eac6a459a0262887e3474bb1c091" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Dorset Council

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: SQL upiti kao izvori slojeva iz SQL Server-a
QGIS sada omogućava učitavanje SQL Server upita kao slojeva karte iz pregledača i ažuriranje SQL-a postojećih upitnih slojeva.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Mogućnost: Podešavanje veličine serverskog keša projekata
Dodata je nova promenljiva okruženja `QGIS_SERVER_PROJECT_CACHE_SIZE`, koja omogućava podešavanje troška QCache, ranije fiksno zadatog.

Ovu mogućnost je razvio [Sandro Mani](https://github.com/manisandro)
### Mogućnost: Serverska svojstva grupe stabla slojeva
Korisnici sada mogu uređivati dodatna serverska svojstva grupe stabla slojeva koja se vraćaju u zahtevu GetCapabilities. Pored kratkog imena, naslova i sažetka sada su dostupni:
- Кључне речи
- URL podataka sa formatom
- Naslov i URL pripisivanja autorstva
- URL-ови метаподатака
- URL i format legende (podrazumevano se generiše)

<img src="images/entries/41632eca99d103daf60c2d90b21ce9a543dfc53f.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## Mogućnosti programiranja
### Mogućnost: Metoda pretvaranja Shapely geometrije u QGIS geometriju
U skladu sa [QEP#227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227), dostupna je nova metoda `QgsGeometry.from_shapely()` za pravljenje objekta QgsGeometry iz Shapely objekta. Time je poboljšana integracija sa bibliotekom geometrije Shapely, koja i dalje ostaje opciona zavisnost.

Ovu mogućnost je razvio [Till Frankenbach](https://github.com/merydian)
### Mogućnost: Pristup QGIS GPS alatkama iz Python API-ja i dodataka
Klasa GPS alatki sada je dostupna u PyQGIS API-ju preko nove klase `QgsAppGpsTools`, kojoj se pristupa pomoću `QgisInterface::gpsTools()`, čime dodaci dobijaju veću kontrolu nad QGIS GPS sesijom praćenja.

Od QGIS-a 3.44 dodaci mogu praviti objekte vektorskog sloja iz trenutnog GPS traga pomoću metode `iface.gpsTools().createFeatureFromGpsTrack()`.

Dostupne su i dodatne mogućnosti, poput zadavanja simbola linije GPS traga promenom odgovarajuće postavke u `QgsOptions` i odgovarajućeg ažuriranja trenutne geometrije GPS traga, npr. `iface.gpsTools().setGpsTrackLineSymbol( line_symbol )`

Razvoj ove mogućnosti finansirala je [Danska agencija za prirodu, Naturstyrelsen](https://naturstyrelsen.dk/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Uvoz CSV-a u GeoPackage (x/y podaci) zanemaruje redove preko 5 miliona | [\#60966](https://github.com/qgis/QGIS/issues/60966) | Nije moguće ponoviti problem |  |
| OGC API: zahtev za pravljenje objekta ne uspeva kada je zaglavlje Location napisano malim slovima | [\#61729](https://github.com/qgis/QGIS/issues/61729) | [PR \#61814](https://github.com/qgis/QGIS/pull/61814) | [PR \#61835](https://github.com/qgis/QGIS/pull/61835) |
| \[Prenošenje u 3.40\] Preuzimanje nedostajućih izmena | [dopisna lista](https://lists.osgeo.org/pipermail/qgis-developer/2025-May/067555.html) |  | [PR \#61843](https://github.com/qgis/QGIS/pull/61843) |
| Obrada: nije moguće uvesti neprostornu tabelu u PostgreSQL pomoću OGR naredbe kroz obradu | [\#61655](https://github.com/qgis/QGIS/issues/61655) | [PR \#61868](https://github.com/qgis/QGIS/pull/61868) | [PR \#62023](https://github.com/qgis/QGIS/pull/62023) |
| Nije moguće sačuvati Null vrednost u polju Integer64 u GeoPackage fajlovima | [\#61787](https://github.com/qgis/QGIS/issues/61787) | nije moguće ponoviti problem |  |
| Greška obrade GML-a u odgovoru na zahtev GetFeature u WFS servisu | [\#60879](https://github.com/qgis/QGIS/issues/60879) | [PR \#61872](https://github.com/qgis/QGIS/pull/61872) | [PR \#61895](https://github.com/qgis/QGIS/pull/61895) |
| \[Testovi\] Ispravka i odblokiranje PyQgsLayerDefinition na QT6 |  | [PR \#61874](https://github.com/qgis/QGIS/pull/61874) | Није доступно |
| \[Testovi\] Ispravka test_core_ogcutils na QT6 |  | [PR \#61876](https://github.com/qgis/QGIS/pull/61876) | Није доступно |
| \[Testovi\] Ispravka PyQgsDelimitedTextProvider na QT6 |  | [PR \#61877](https://github.com/qgis/QGIS/pull/61877) | Није доступно |
| \[Testovi\] Ispravka PyQgsSymbolLayerReadSld na QT6 |  | [PR \#61878](https://github.com/qgis/QGIS/pull/61878) | Није доступно |
| Neobične putanje uključivanja koje sadrže CMake ključne reči | [\#61887](https://github.com/qgis/QGIS/issues/61887) | [PR \#61894](https://github.com/qgis/QGIS/pull/61894) | Није доступно |
| QGIS Server GetProjectSettings više ne daje EX_GeographicBoundingBox za projekcije sa obrnutim osama | [\#61999](https://github.com/qgis/QGIS/issues/61999) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Spilhaus se ne prikazuje u celosti u QGIS 3.42.1 | [\#61318](https://github.com/qgis/QGIS/issues/61318) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| QT6 testovi: ispravka PyQgsServerAccessControlWFSTransactional |  | [PR \#62034](https://github.com/qgis/QGIS/pull/62034) | Није доступно |
| OAPIF: izraz CQL filtera sloja ne koristi se u zahtevu | [\#60092](https://github.com/qgis/QGIS/issues/60092) | [PR \#62156](https://github.com/qgis/QGIS/pull/62156) | [PR \#62186](https://github.com/qgis/QGIS/pull/62186) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Qgis server — pozadina oznaka postaje providna prema providnosti sloja | [\#61801](https://github.com/qgis/QGIS/issues/61801) | Neće se ispravljati (nije greška) |  |
| Nedosledan sadržaj OpenAPI specifikacije za ogcapi | [\#61848](https://github.com/qgis/QGIS/issues/61848) | [PR \#61903](https://github.com/qgis/QGIS/pull/61903) | [PR \#61922](https://github.com/qgis/QGIS/pull/61922) |
| QGIS Server ne navodi jedan sloj u WMS GetCapabilities kada se koristi transformacija geodetskog datuma | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Povratne informacije |  |
| QGIS server 3.40.4 — neispravna strategija keširanja | [\#60947](https://github.com/qgis/QGIS/issues/60947) | [PR \#61907](https://github.com/qgis/QGIS/pull/61907) | Није доступно |
| Server LTR: opis kolekcija OAPIF/WFS3 ne radi ispravno — prazan PG sloj sa SRID-om UTM zone | [\#60686](https://github.com/qgis/QGIS/issues/60686) | nije moguće ponoviti problem |  |
| Pogrešno iscrtavanje za HIGHLIGHT_LABEL_ROTATION preko 89° | [\#54598](https://github.com/qgis/QGIS/issues/54598) | Stari problem: autor prijave upitan je za povratne informacije |  |
| Podrazumevani CGIDIR za UNIX je pogrešan (bin, a treba libexec/cgi-bin ili bar ne bin) | [\#54424](https://github.com/qgis/QGIS/issues/54424) | Stari problem: zatražene povratne informacije |  |
| Problem performansi pri uređivanju velikih PostGIS slojeva. | [\#61879](https://github.com/qgis/QGIS/issues/61879) | Nema dovoljno informacija: zatražene povratne informacije i preporučeno angažovanje konsultanta |  |
| Novi dijalog HTTP veza (WMS i slične) je previsok | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61912](https://github.com/qgis/QGIS/pull/61912) | Nije kritično |
| Problemi sa vrednošću \<NULL\> u mapi vrednosti | [\#61865](https://github.com/qgis/QGIS/issues/61865) | [PR \#61915](https://github.com/qgis/QGIS/pull/61915) | [PR \#61939](https://github.com/qgis/QGIS/pull/61939) |
| Ograničenje izraza zahteva razlikovanje velikih i malih slova u imenima polja dok je obrazac otvoren | [\#61740](https://github.com/qgis/QGIS/issues/61740) | [PR \#61928](https://github.com/qgis/QGIS/pull/61928) | [PR \#61949](https://github.com/qgis/QGIS/pull/61949) |
| Polja atributa sa JSON nizovima nisu podržana | [\#61728](https://github.com/qgis/QGIS/issues/61728) | [PR \#61938](https://github.com/qgis/QGIS/pull/61938) | Rizično |
| WMS: parser pogrešno pretpostavlja da PositionType sadrži samo jedan razmak, iako ih može biti više | [\#61399](https://github.com/qgis/QGIS/issues/61399) | [PR \#61963](https://github.com/qgis/QGIS/pull/61963) | [PR \#61986](https://github.com/qgis/QGIS/pull/61986) |
| Klasifikacija sa gradacijom nudi polja datuma i datuma/vremena, ali ih ne podržava | [\#61767](https://github.com/qgis/QGIS/issues/61767) | [PR \#61964](https://github.com/qgis/QGIS/pull/61964) | [PR \#61987](https://github.com/qgis/QGIS/pull/61987) |
| Napredna digitalizacija: plutajući vidžet ne radi ispravno | [\#61587](https://github.com/qgis/QGIS/issues/61587) | [PR \#61979](https://github.com/qgis/QGIS/pull/61979) | [PR \#62114](https://github.com/qgis/QGIS/pull/62114) |
| QGis Server stavlja HTML opisni prozor karte u navodnike | [\#61380](https://github.com/qgis/QGIS/issues/61380) | neće se ispravljati (nije greška) |  |
| Opcija skrivanja pokrivnog sloja ostaje aktivna nakon isključivanja generisanja atlasa u rasporedu | [\#61946](https://github.com/qgis/QGIS/issues/61946) | [PR \#61993](https://github.com/qgis/QGIS/pull/61993) | [PR \#62066](https://github.com/qgis/QGIS/pull/62066) |
| Korisnički izabrane jedinice rastojanja i površine neželjeno se vraćaju na početne u alatkama obrade | [\#61470](https://github.com/qgis/QGIS/issues/61470) | [PR \#61997](https://github.com/qgis/QGIS/pull/61997) | [PR \#62021](https://github.com/qgis/QGIS/pull/62021) |
| PG: nije moguće dodati ili ažurirati objekat kada je brojčano polje sa brojčanom podrazumevanom vrednošću postavljeno na podrazumevano | [\#61529](https://github.com/qgis/QGIS/issues/61529) | [PR \#62010](https://github.com/qgis/QGIS/pull/62010) | Rizično |
| U algoritmu za preuređivanje polja, polja za „Izvorni izraz” učitavaju se iz pogrešnog sloja kada je uključena opcija „samo izabrani objekti” | [\#62019](https://github.com/qgis/QGIS/issues/62019) | [PR \#62124](https://github.com/qgis/QGIS/pull/62124) | [PR \#62235](https://github.com/qgis/QGIS/pull/62235) |
| Pogrešna vremenska zona podrazumevane vrednosti pri dodavanju podređenog objekta | [\#62121](https://github.com/qgis/QGIS/issues/62121) | neće se ispravljati (nije greška) |  |
| Elipsoidno merenje ne radi kada projekat koristi prilagođeni CRS | [\#61299](https://github.com/qgis/QGIS/issues/61299) | [PR \#62212](https://github.com/qgis/QGIS/pull/62212) | [PR \#62252](https://github.com/qgis/QGIS/pull/62252) |
| \[Obrada\] „Izaberi po izrazu” ne radi sa pojedinim izrazima | [\#62231](https://github.com/qgis/QGIS/issues/62231) | [PR \#62233](https://github.com/qgis/QGIS/pull/62233) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: vrednost lokalnih postavki čuva se samo ako nije prazna | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Prostorni obuhvat se ne ažurira posle digitalizacije objekata u memorijskom sloju | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problem sa kombinovanjem geometrije i mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Pad pri aktiviranju atlasa | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: vrednost lokalnih postavki čuva se samo ako nije prazna | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Prostorni obuhvat se ne ažurira posle digitalizacije objekata u memorijskom sloju | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problem sa kombinovanjem geometrije i mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Pad pri aktiviranju atlasa | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Bolja podrška za SQL i virtuelne slojeve kao ulaze u obradi | [\#39138](https://github.com/qgis/QGIS/issues/39138) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| Korišćenje virtuelnog sloja izaziva grešku u GDAL algoritmima obrade | [\#59364](https://github.com/qgis/QGIS/issues/59364) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| Uključivanje GdalAlgorithmsVectorTest na QT6 |  | [PR \#61882](https://github.com/qgis/QGIS/pull/61882) | Није доступно |
| Ispravka testa PyQgsFloatingWidget na Qt6 |  | [PR \#61885](https://github.com/qgis/QGIS/pull/61885) | Није доступно |
| Ispravka testa PyQgsNetworkAccessManager na Qt6 |  | [PR \#61886](https://github.com/qgis/QGIS/pull/61886) | Није доступно |
| Uključivanje testova QGIS algoritama (drugi deo) na Qt6 |  | [PR \#61888](https://github.com/qgis/QGIS/pull/61888) | Није доступно |
| Usklađivanje GeoPackage terminologije | [\#60990](https://github.com/qgis/QGIS/issues/60990) | [PR \#61893](https://github.com/qgis/QGIS/pull/61893) | Није доступно |
| Neuravnoteženi pozivi QSettings.beginReadArray/endArray | [\#61373](https://github.com/qgis/QGIS/issues/61373) | [PR \#61904](https://github.com/qgis/QGIS/pull/61904) | [PR \#61923](https://github.com/qgis/QGIS/pull/61923) |
| Stilizovanje mreže — da li je preciznost premala? | [\#50950](https://github.com/qgis/QGIS/issues/50950) | [PR \#61905](https://github.com/qgis/QGIS/pull/61905) | [PR \#61926](https://github.com/qgis/QGIS/pull/61926) |
| Nedoslednosti dijaloga PostgreSQL/PostGIS veze i sloja | [\#59886](https://github.com/qgis/QGIS/issues/59886) | [PR \#61908](https://github.com/qgis/QGIS/pull/61908) | Није доступно |
| Pomeranje geometrije ne pravi 3D vektor iz 2D ako je deltaZ izraz | [\#56495](https://github.com/qgis/QGIS/issues/56495) | [PR \#61906](https://github.com/qgis/QGIS/pull/61906) | [PR \#61933](https://github.com/qgis/QGIS/pull/61933) |
| Nakon brisanja novododatog XYZ sloja... on i dalje postoji | [\#53933](https://github.com/qgis/QGIS/issues/53933) | nije moguće ponoviti problem |  |
| TypeError: EnumType.**call**()... | [\#58312](https://github.com/qgis/QGIS/issues/58312) | nije moguće ponoviti problem |  |
| projects/anonymize\_\*\_projects ne utiče na projectMetadata.author | [\#42413](https://github.com/qgis/QGIS/issues/42413) | [PR \#61945](https://github.com/qgis/QGIS/pull/61945) | [PR \#61959](https://github.com/qgis/QGIS/pull/61959) |
| Nedoslednosti dijaloga veza dobavljača | [\#43951](https://github.com/qgis/QGIS/issues/43951) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | Није доступно |
| Upravljač izvorima i dijalog podešavanja WMS-a su previsoki | [\#60477](https://github.com/qgis/QGIS/issues/60477) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | Није доступно |
| Novi dijalog HTTP veza (WMS i slične) je previsok | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | Није доступно |
| Duplirani objectName u Oracle dijalogu | neprijavljeno | [PR \#61944](https://github.com/qgis/QGIS/pull/61944) | Није доступно |
| „Sačuvaj kao” ne radi... | [\#30130](https://github.com/qgis/QGIS/issues/30130) | [PR \#61960](https://github.com/qgis/QGIS/pull/61960) | Није доступно |
| Promena CRS-a projekta... ne ažurira prikaz CRS-a koordinata | [\#61684](https://github.com/qgis/QGIS/issues/61684) | [PR \#61995](https://github.com/qgis/QGIS/pull/61995) | Није доступно |
| Vidžet izbora CRS-a ne ažurira se pri promeni CRS-a projekta | [\#56454](https://github.com/qgis/QGIS/issues/56454) | [PR \#61989](https://github.com/qgis/QGIS/pull/61989) | [PR \#62022](https://github.com/qgis/QGIS/pull/62022) |
| Nedostaje izbor podrazumevanih stilova/stilova projekta... | [\#58653](https://github.com/qgis/QGIS/issues/58653) | [PR \#62012](https://github.com/qgis/QGIS/pull/62012) | Није доступно |
| Promena CRS-a novog projekta ne menja CRS anotacija | [\#48046](https://github.com/qgis/QGIS/issues/48046) | nije moguće ponoviti problem, već je ispravljeno |  |
| Svojstvo "editable" je obmanjujuće u JSON prikazu | [\#47755](https://github.com/qgis/QGIS/issues/47755) | [PR \#62064](https://github.com/qgis/QGIS/pull/62064) | Није доступно |
| Ikona „Trenutni CRS” prikazuje prethodni CRS | [\#53768](https://github.com/qgis/QGIS/issues/53768) | [PR \#62209](https://github.com/qgis/QGIS/pull/62209) | [PR \#62236](https://github.com/qgis/QGIS/pull/62236) |
| Pad pri kliku na čvor tabele relacije | [\#56481](https://github.com/qgis/QGIS/issues/56481) | nije moguće ponoviti problem |  |
| Dokumentacioni fajl grass7.txt nije ažuran | [\#29140](https://github.com/qgis/QGIS/issues/29140) | [PR \#62210](https://github.com/qgis/QGIS/pull/62210) | Није доступно |
| AttributeError: objekat 'NoneType' nema atribut 'fields' | [\#62224](https://github.com/qgis/QGIS/issues/62224) | [PR \#62253](https://github.com/qgis/QGIS/pull/62253) | [PR \#62291](https://github.com/qgis/QGIS/pull/62291) |
| Izabrano polje se ne briše pri promeni sloja u obradi | [\#39351](https://github.com/qgis/QGIS/issues/39351) | [PR \#62241](https://github.com/qgis/QGIS/pull/62241) | [PR \#62305](https://github.com/qgis/QGIS/pull/62305) |
| pyqgis: QgsGraph | [\#56172](https://github.com/qgis/QGIS/issues/56172) | [PR \#62316](https://github.com/qgis/QGIS/pull/62316) | Није доступно |
| qgsidentifyresultsdialog.cpp: „najbolji pristup” naspram „starog krhkog pristupa” | [\#61499](https://github.com/qgis/QGIS/issues/61499) | nije moguće ponoviti problem |  |
| Izvoz u .dxf postavlja jedinice na imperijalne inče | [\#50579](https://github.com/qgis/QGIS/issues/50579) | kod mene radi, ispravljeno u izvornom projektu |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis (LutraConsulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Povezivanje STAC klijenta ne uspeva | [\#62232](https://github.com/qgis/QGIS/issues/62232) | [PR \#62258](https://github.com/qgis/QGIS/pull/62258) | Није доступно |
| \[pregledač\] Neodgovarajući meniji u kontekstnom meniju Postgres veze | [\#62183](https://github.com/qgis/QGIS/issues/62183) | [PR \#62270](https://github.com/qgis/QGIS/pull/62270#discussion_r2149355232) | Није доступно |
| QGIS master se ruši pri pokušaju korišćenja alatke za preoblikovanje objekata | [\#55859](https://github.com/qgis/QGIS/issues/55859) | [PR \#62295](https://github.com/qgis/QGIS/pull/62295) | [PR \#62326](https://github.com/qgis/QGIS/pull/62326) |
| Preoblikovanje objekata ne može da obradi nastale izdvojene delove | [\#24884](https://github.com/qgis/QGIS/issues/24884) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Alatka za preoblikovanje ne poštuje „Izbegni preklapanja” kada je objekat izabran. | [\#61720](https://github.com/qgis/QGIS/issues/61720) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Ispravka preoblikovanja pri prijanjanju uz segment | neprijavljeno | [PR \#62315](https://github.com/qgis/QGIS/pull/62315) |  |
| Neobrađeni GEOS izuzetak pri preoblikovanju | neprijavljeno | [PR \#62322](https://github.com/qgis/QGIS/pull/62322) |  |
| Preoblikovanje vraća Success umesto NothingHappened | neprijavljeno | [PR \#62323](https://github.com/qgis/QGIS/pull/62323) | [PR \#62336](https://github.com/qgis/QGIS/pull/62336) |
| Alatka za preoblikovanje pokušava da radi sa jednom digitalizovanom tačkom | neprijavljeno | [PR \#62324](https://github.com/qgis/QGIS/pull/62324) |  |
| Ispravka pada pri opozivanju prve digitalizovane tačke u alatkama karte za oblike | neprijavljeno | [PR \#62335](https://github.com/qgis/QGIS/pull/62335) |  |
| Ispravka pada alatki za oblike kada nije digitalizovano dovoljno tačaka | neprijavljeno | [PR \#62338](https://github.com/qgis/QGIS/pull/62338) |  |
| Pad pri svakom pokušaju izmene poligona sa uključenim praćenjem. | [\#60856](https://github.com/qgis/QGIS/issues/60856) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Funkcija praćenja u skupu alatki za prijanjanje izaziva gašenje QGIS-a pri pokretanju | [\#60978](https://github.com/qgis/QGIS/issues/60978) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Pad pri vektorskoj digitalizaciji alatkom praćenja | [\#62163](https://github.com/qgis/QGIS/issues/62163) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| QGIS 3.40.7 Bratislava ruši se pri svakom pokušaju pravljenja poligona alatkom praćenja | [\#62342](https://github.com/qgis/QGIS/issues/62342) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Neispravno ponašanje naprednih postavki topologije na nezavisnim slojevima | nije greška |  |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Germán Carrillo (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Stare relacije u obrascu ne mogu se obrisati nakon izvoza sloja u novi fajl i primene starog stila | [\#44683](https://github.com/qgis/QGIS/issues/44683) | Ne mogu da ponovim problem |  |
| \[Alatke obrade\] Polje za pretragu i rezultati ne ažuriraju se pri promeni liste dobavljača | [\#26435](https://github.com/qgis/QGIS/issues/26435) | [PR \#62162](https://github.com/qgis/QGIS/pull/62162) | Не |
| Nejasne JSON greške | [\#42832](https://github.com/qgis/QGIS/issues/42832) | [PR \#62247](https://github.com/qgis/QGIS/pull/62247) | [PR \#62262](https://github.com/qgis/QGIS/pull/62262) |
| Zabrana tačkastog sloja kao ulaza za orijentisani najmanji granični pravougaonik | [\#62126](https://github.com/qgis/QGIS/issues/62126) | [PR \#62300](https://github.com/qgis/QGIS/pull/62300) | [PR \#62330](https://github.com/qgis/QGIS/pull/62330) |
| Pri čuvanju SLD-a u bazu obezbediti prijavljivanje grešaka pozivaocima, poput algoritma za pakovanje slojeva | neprijavljeno | [PR \#62332](https://github.com/qgis/QGIS/pull/62332) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Mathieu Pellerin (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS ne uspeva da uveze sprajtove iz stilova OpenStreetMap vektorskih pločica | neprijavljeno | [PR \#62175](https://github.com/qgis/QGIS/pull/62175) |  |
| Traka menija ne uvažava zadatu veličinu fonta u izdanju sa Qt6 | [\#62007](https://github.com/qgis/QGIS/issues/62007) | [PR \#62086](https://github.com/qgis/QGIS/pull/62086) |  |
| QGIS Qt6: interfejs za izbor profila nije dobro vidljiv | [\#61557](https://github.com/qgis/QGIS/issues/61557) | [PR \#62083](https://github.com/qgis/QGIS/pull/62083) |  |
| Odsecanje po obuhvatu ispisuje grešku u konzoli | [\#61365](https://github.com/qgis/QGIS/issues/61365) | [PR \#62075](https://github.com/qgis/QGIS/pull/62075) | [PR \#62094](https://github.com/qgis/QGIS/pull/62094) |
| QGIS se zamrzava ili ne odgovara, uz veliku upotrebu procesora, kada se jedinice horizontalnog i vertikalnog razmaka u „ispuni tačkastom šarom” postave na „metre u razmeri” | [\#53550](https://github.com/qgis/QGIS/issues/53550) | [PR \#62074](https://github.com/qgis/QGIS/pull/62074) | [PR \#62106](https://github.com/qgis/QGIS/pull/62106) |
| Prevod projekta primenjuje se samo na .qgs, ne i na .qgz | [\#61485](https://github.com/qgis/QGIS/issues/61485) | [PR \#62070](https://github.com/qgis/QGIS/pull/62070) | [PR \#62101](https://github.com/qgis/QGIS/pull/62101) |
| Zaglavljivanje u režimu pomeranja pri istovremenoj upotrebi srednjeg dugmeta miša i razmaknice za pomeranje u modelu ili rasporedu | [\#61528](https://github.com/qgis/QGIS/issues/61528) | [PR \#62069](https://github.com/qgis/QGIS/pull/62069) | [PR \#62093](https://github.com/qgis/QGIS/pull/62093) |
| Isključivanje opcije „Uključi Z-dimenziju” i dalje uključuje Z kada je tip geometrije automatski | [\#61554](https://github.com/qgis/QGIS/issues/61554) | [PR \#62068](https://github.com/qgis/QGIS/pull/62068) | [PR \#62092](https://github.com/qgis/QGIS/pull/62092) |
| Stil fonta oznake vraća se na Regular u interfejsu koji nije na engleskom (LTR, Qt5) | [\#61660](https://github.com/qgis/QGIS/issues/61660) | [PR \#62067](https://github.com/qgis/QGIS/pull/62067) | [PR \#62080](https://github.com/qgis/QGIS/pull/62080) |
| Prilagođene prečice ne zamenjuju podrazumevane pri uvozu iz XML-a | [\#61717](https://github.com/qgis/QGIS/issues/61717) | [PR \#62063](https://github.com/qgis/QGIS/pull/62063) |  |
| QGIS ne uspeva da obradi izvor sa relativnom putanjom ka korenu servera na kom je JSON stila | neprijavljeno | [PR \#62062](https://github.com/qgis/QGIS/pull/62062) | [PR \#62084](https://github.com/qgis/QGIS/pull/62084) |
| Nije moguće čuvanje slojeva kao gpkg.zip | [\#61773](https://github.com/qgis/QGIS/issues/61773) | [PR \#62049](https://github.com/qgis/QGIS/pull/62049) | [PR \#62185](https://github.com/qgis/QGIS/pull/62185) |
| Polja za unos atributa izgleda ne prikazuju se kao označena | [\#61994](https://github.com/qgis/QGIS/issues/61994) | [PR \#62047](https://github.com/qgis/QGIS/pull/62047) | [PR \#62056](https://github.com/qgis/QGIS/pull/62056) |
| QGIS lokator: ponašanje se promenilo između 3.22 i 3.4x | [\#62013](https://github.com/qgis/QGIS/issues/62013) | [PR \#62043](https://github.com/qgis/QGIS/pull/62043) | [PR \#62058](https://github.com/qgis/QGIS/pull/62058) |
| Razni problemi razmaka i veličine u novim dijalozima veza | neprijavljeno | [PR \#62041](https://github.com/qgis/QGIS/pull/62041) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Boje u PDF izlazima izgledaju isprano i ne iscrtavaju se ispravno | [\#61674](https://github.com/qgis/QGIS/issues/61674) | [PR \#62091](https://github.com/qgis/QGIS/pull/62091) | [PR \#62107](https://github.com/qgis/QGIS/pull/62107) |
| \[Oracle\] Ispravka testa PyQgsProviderRegistry | Qt6 test ne prolazi | [PR \#62109](https://github.com/qgis/QGIS/pull/62109) | Не |
| Dizajner modela — pretvarač u Python ne generiše jedinstvene ključeve | [\#54150](https://github.com/qgis/QGIS/issues/54150) | [PR \#62261](https://github.com/qgis/QGIS/pull/62261) | [PR \#62329](https://github.com/qgis/QGIS/pull/62329) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Ispravka obrade tastera režima hodanja | Neprijavljeno | [PR \#62331](https://github.com/qgis/QGIS/pull/62331) | Није доступно |
| Povećavanje ograničenja alokacije QImageReader za izdanja sa Qt6 | Neprijavljeno | [PR \#62320](https://github.com/qgis/QGIS/pull/62320) | Није доступно |
| Ne pokušavati prosleđivanje nezadatih atributa ArcGIS REST servisima | [\#61673](https://github.com/qgis/QGIS/issues/61673) | [PR \#62061](https://github.com/qgis/QGIS/pull/62061) | [PR \#62249](https://github.com/qgis/QGIS/pull/62249) |
| Ispravka ozbiljne regresije obrade logičkih vrednosti u izrazima | [\#61072](https://github.com/qgis/QGIS/issues/61072) | [PR \#62217](https://github.com/qgis/QGIS/pull/62217) | [PR \#62248](https://github.com/qgis/QGIS/pull/62248) |
| Ne iscrtavati efekte koji zahtevaju rasterizaciju kada se nameće vektorski izlaz | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#62218](https://github.com/qgis/QGIS/pull/62218) | Није доступно |
| Ispravka broja objekata za null vrednosti u kategorizovanom iscrtavaču simbola | [\#52690](https://github.com/qgis/QGIS/issues/52690) | [PR \#62174](https://github.com/qgis/QGIS/pull/62174) | [PR \#62203](https://github.com/qgis/QGIS/pull/62203) |
| Pokušati izdvajanje samo poligona iz rezultata Voronojevog algoritma | [\#62158](https://github.com/qgis/QGIS/issues/62158) | [PR \#62173](https://github.com/qgis/QGIS/pull/62173) | [PR \#62194](https://github.com/qgis/QGIS/pull/62194) |
| \[Obrada\] Ispravka opcije prikaza broja objekata i redosleda izlaznih slojeva | [\#61146](https://github.com/qgis/QGIS/issues/61146) | [PR \#62143](https://github.com/qgis/QGIS/pull/62143) | [PR \#62172](https://github.com/qgis/QGIS/pull/62172) |
| Ne završavati statistiku teksta posle svakog dodavanja vrednosti | [\#62122](https://github.com/qgis/QGIS/issues/62122) | [PR \#62170](https://github.com/qgis/QGIS/pull/62170) | [PR \#62192](https://github.com/qgis/QGIS/pull/62192) |
| Ispravka izgradnje sa SIP \>= 6.11 | [\#61951](https://github.com/qgis/QGIS/issues/61951) | [PR \#62113](https://github.com/qgis/QGIS/pull/62113) | [PR \#62142](https://github.com/qgis/QGIS/pull/62142) |
| Korišćenje zaštićenih umesto privatnih virtuelnih metoda u klasama alatki karte | Neprijavljeno | [PR \#62097](https://github.com/qgis/QGIS/pull/62097) | [PR \#62112](https://github.com/qgis/QGIS/pull/62112) |
| Sprečavanje oštećenih preklopljenih usidrenih panela pri prvom prelasku iz dijaloga u panel | Neprijavljeno | [PR \#62102](https://github.com/qgis/QGIS/pull/62102) | Није доступно |
| Ispravka skakanja oblasti za pomeranje pri korišćenju točkića miša u izdanjima sa Qt6 | Neprijavljeno | [PR \#62099](https://github.com/qgis/QGIS/pull/62099) | Није доступно |
| Ispravka komparatora | [\#62045](https://github.com/qgis/QGIS/issues/62045) | [PR \#62081](https://github.com/qgis/QGIS/pull/62081) | [PR \#62118](https://github.com/qgis/QGIS/pull/62118) |
| \[Obrada\] Ispravka izvršavanja ugnežđenih modela | [\#60883](https://github.com/qgis/QGIS/issues/60883) | [PR \#62079](https://github.com/qgis/QGIS/pull/62079) | [PR \#62100](https://github.com/qgis/QGIS/pull/62100) |
| Ispravka izračunavanja troška za strategiju brzine sa null i negativnim vrednostima | [\#61667](https://github.com/qgis/QGIS/issues/61667) | [PR \#62044](https://github.com/qgis/QGIS/pull/62044) | [PR \#62059](https://github.com/qgis/QGIS/pull/62059) |
| Ispravka promenljivih dostupnih za anotacije mreže koje nedostaju za simbol mreže | Neprijavljeno | [PR \#61943](https://github.com/qgis/QGIS/pull/61943) | [PR \#61957](https://github.com/qgis/QGIS/pull/61957) |
| Dodavanje nove enumeracije za pravilo rasterizovanog iscrtavanja | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#61942](https://github.com/qgis/QGIS/pull/61942) | Није доступно |
| Ispravka zanemarenih režima stapanja kada je uključeno maskiranje oznaka | [\#43141](https://github.com/qgis/QGIS/issues/43141) | [PR \#61901](https://github.com/qgis/QGIS/pull/61901) | Није доступно |
| Test razgraničenog teksta sada se može pokrenuti na Qt6 | Neprijavljeno | [PR \#61900](https://github.com/qgis/QGIS/pull/61900) | Није доступно |
| Ispravka testova oznaka sloja mreže koji se zapravo nisu izvršavali | Neprijavljeno | [PR \#61899](https://github.com/qgis/QGIS/pull/61899) | [PR \#61909](https://github.com/qgis/QGIS/pull/61909) |
| \[ogr\] Obrada automatskog dodavanja prefiksa vsizip za vsicurl arhive | [\#61561](https://github.com/qgis/QGIS/issues/61561) | [PR \#61854](https://github.com/qgis/QGIS/pull/61854) | [PR \#61896](https://github.com/qgis/QGIS/pull/61896) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
