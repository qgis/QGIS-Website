---
HasBanner: false
draft: false
releaseDate: '2024-02-23'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.36
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.36{#changelog336 }
![](images/projects/fc93f461b927dd4960936f3391cf00321f9552cc.png)

Datum objavljivanja: 2024-02-23

Izdanje QGIS-a 3.36 nastavlja pomeranje granica prostornih tehnologija otvorenog koda. Nove mogućnosti omogućavaju bolje prostorne odluke, a uveden je i osnovni dobavljač za OGC SensorThings API izvore.

O nazivu izdanja: opština Vindzor i Mejdenhed bila je među prvim britanskim lokalnim upravama koje su 2010/11. prešle na QGIS, još u verziji 1.8. Tamo su Simon Miles i Matt Travis osnovali britansku korisničku grupu i održan je njen prvi sastanak. Opština je finansirala mnoge dodatke i bila bronzani sponzor.

Među novinama je filmski režim vremenskog kontrolera za animirane karte. Tu su i bolje funkcije oblačića za Desktop i Server i 3D unapređenja za mreže, oblake tačaka i 3D pločice.

Kratak pregled svih novina pogledajte u [video-prikazu na YouTube-u](https://www.youtube.com/watch?v=WS9W1fo9Aso).

[![](https://img.youtube.com/vi/WS9W1fo9Aso/0.jpg)](https://www.youtube.com/watch?v=WS9W1fo9Aso)

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni prilozi navedeni su na [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Za zvanično članstvo pogledajte [stranicu pokrovitelja](https://qgis.org/en/site/about/sustaining_members.html). Sponzorstva finansiraju sastanke programera, infrastrukturu i ispravke grešaka. Potpun spisak sponzora nalazi se u nastavku — hvala svima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.
## Promene koje narušavaju kompatibilnost
### Mogućnost: Uklonjen OTB dobavljač obrade
**Zbog nedostatka održavanja doneli smo tešku odluku da uklonimo Orfeo ToolBox (OTB) dobavljača. Korisnici, dodaci i skripte koji ga koriste moraju se prilagoditi.**

Pozivamo motivisane članove zajednice da naprave spoljni zajednički održavan dodatak koji vraća OTB podršku.
## Временско
### Mogućnost: Filmski režim vremenskog kontrolera
Novi filmski režim olakšava izradu filmova od karata. Za razliku od ostalih vremenskih režima, ne filtrira podatke po vremenu.

Zadaje se ukupan broj kadrova, a animacija napreduje kadar po kadar, menjajući tekući kadar u podešavanjima karte i promenljivu @frame\_number. Animirani simboli i simbolika zasnovana na njoj daju dinamičke karte.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Korisnički interfejs
### Mogućnost: Prilagođena svojstva u svojstvima sloja karte
Informaciona kartica sada prikazuje prilagođena svojstva, pa se lako pregledaju dodatni metapodaci sloja.

![](images/entries/393384efc22e1add7f41288a80b6e4bbd681b68d.webp)

Ovu mogućnost je razvio [Jorge Alexandre Delesderrier da Silva](https://github.com/jadsilva)
### Mogućnost: Lakše čuvanje projekata i slika
QGIS 3.36 podrazumevano određuje tip projekta .qgz/.qgs ili format slike .png/.jpg/.tif prema ekstenziji unetoj u dijalog. Promena formata je brža bez prethodnog izbora u kombinovanom polju.

![](images/entries/6585d31ab7870351c8b58c9bec57e36df50f3018.webp)

Ovu mogućnost je razvio [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
## Симбологија
### Mogućnost: Visina slike rasterske ispune
Širina i visina obrasca rasterske ispune sada se kontrolišu nezavisno, umesto vezano. Tako se ispuna može razvući horizontalno ili vertikalno radi prilagođenih simbola.

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Novi sloj simbola ispunjene linije
Novi tip linijskog simbola, slično ispunjenom markeru, koristi **bilo koji** QGIS simbol ispune. Linije se tako ispunjavaju prelivima, šrafurama, rasterima i drugim stilovima!

![](images/entries/5117e44fbe7ec55216b8fd1242c2721a78032dc0.gif)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Мрежа
### Mogućnost: Oznake mrežnih slojeva
Verzija 3.36 dodaje oznake temena i površina mreže, sa svim naprednim formatima i izgledom vektorskih oznaka. Podešavaju se u svojstvima i panelu stilizovanja, a uključuju i isključuju i kroz kontekstni meni sloja.

![](images/entries/42674b6a42180aa567bf76ec53db917e191f4595.webp)

Razvoj ove mogućnosti finansirao je GÖTEBORGS STAD

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## 3D mogućnosti
### Mogućnost: Boja jednostavnih 3D linija definisana podacima
Jednostavne 3D linije sada mogu imati dinamičku boju definisanu podacima, korisno za različite klase podzemnih vodova i druge 3D linijske objekte.

![](images/entries/609eca4c0ebaa0b4dbf12d0dc4f4fae3fab5dc29.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Unapređen Phong materijal i osvetljenje
Phong, podrazumevani materijal vektorskih 3D objekata, bolje obrađuje ambijentalne parametre i sjaj. Senčenje je isto za tačke, linije i poligone i za boje definisane podacima, pa je materijal predvidiviji i lakši za podešavanje.

Nove kontrole jačine ambijentalnog, difuznog i odsjajnog svetla olakšavaju lepši izgled.

![](images/entries/267232fa32fc1510a5c27c0364451699c1f415a1.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Fizički zasnovan metalni hrapavi materijal
Novi materijal fizički zasnovanog iscrtavanja (PBR) zadaje osnovnu boju površi, metalnost i hrapavost. Jednostavno daje dobre rezultate i očekuje se da postane podrazumevani u budućem izdanju.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Obuhvat 3D scene na 2D karti
Nova prečica 3D trake alatki brzo crta granični obuhvat scene na 2D karti.

![](images/entries/41d95a9ad7be81ca3c8dd95a47674b356d625f1b.gif)

Razvoj ove mogućnosti finansirao je Natural Resources Canada

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Oblaci tačaka
### Mogućnost: Veličina tačaka prema klasifikaciji oblaka
Podrazumevana veličina tačke sada se može zameniti za pojedinačne kategorije u 2D i 3D.

Nova kolona veličine prazna je pri nasleđivanju vrednosti, a prihvata ručni broj. Vrednost 0 vraća podrazumevanu veličinu sloja.

Kontekstni meni postavlja veličinu više izabranih kategorija odjednom.

![](images/entries/1be03fcdc04fd2f382222b9de4c41a8528090b0d.webp)

Razvoj ove mogućnosti finansirao je Natural Resources Canada

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Oblak tačaka kao površ u 2D karti
Nova opcija 2D stila iscrtava oblak kao triangulisanu površ.

U hodu se obavlja Deloneova triangulacija vidljivih tačaka i crtaju ispunjeni trouglovi. Boja tačaka zadržava se i interpolira unutar svakog trougla.

Podržano je globalno senčenje: visine tačaka se zadržavaju, a rasterizovani trouglovi sa interpoliranim visinama dostavljaju se visinskoj karti.

U ovom režimu redosled crtanja zanemaruje se i sve ulazne tačke učestvuju u triangulaciji.

Dodata je opcija filtriranja velikih trouglova prema najvećoj dužini ivice, radi prikaza praznina u podacima. U 2D filtriranje koristi samo horizontalnu dužinu.

Pogledajte [zahtev za izmenu](https://github.com/qgis/QGIS/pull/55332) na GitHub-u za prikaz nove mogućnosti u različitim režimima.

![](images/entries/cc7d5061c43b895106162fc314cbd6712ee8256c.webp)

Razvoj ove mogućnosti finansirao je National Resources Canada

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Brže iscrtavanje oblaka tačaka keširanjem dekodiranih blokova
QGIS sada brže iscrtava oblake čuvanjem već dekodiranih čvorova u kešu.

Time se izbegava višestruko raspakivanje istih čvorova pri pomeranju i zumiranju, naročito kod komprimovanih izvora poput LAZ-a.

Keš od 200 MB zajednički je svim slojevima i prikazima oblaka: 2D, 3D i profilima.

Razvoj ove mogućnosti finansirao je Natural Resources Canada

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Očuvanje metapodataka pri COPC pretvaranju
Untwine, alat za pretvaranje oblaka u COPC unutar QGIS-a, ažuriran je na 1.3, sa ispravkama i manjim unapređenjima. Sada čuva sledeće LAS/LAZ metapodatke:
- Globalno kodiranje
- Vreme izrade, godina i dan
- XYZ pomeraj

Razvoj ove mogućnosti finansirao je Natural Resources Canada

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Bolji rad sa zastavicama klasifikacije
LAS/LAZ tačke mogu imati četiri zastavice: synthetic, key-point, withheld i overlap. Ranije su bile spojene u `ClassificationFlags`, što je otežavalo korišćenje jedne za filtriranje ili prikaz.

U verziji 3.36 dostupne su kao zasebni atributi za prikaz, na primer klasifikacionim iscrtavačem, i filtere izraza. Stari atribut `ClassificationFlags` zato je uklonjen.

Razvoj ove mogućnosti finansirao je National Resources Canada

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Izrazi
### Mogućnost: Alternativni nazivi minimum/maximum za min/max agregate
Funkcije agregatnih izraza dobile su alternativne nazive argumenata: „minimum” i „maximum” umesto „min” i „max”.

![](images/entries/7f06f7f34b8a3fb756e8a982bb734d0439eadbdd.webp)

Ovu mogućnost je razvio [Harrissou Sant-anna](https://github.com/DelazJ)
### Mogućnost: Promenljiva @counter za array\_foreach
Nova promenljiva @counter u funkciji `array_foreach` omogućava, između ostalog, kombinovanje vrednosti više polja sa nizovima.

Primer:

`array_foreach( "field_1", @element || ' ' || "field_2"[@counter] )`

Ovu mogućnost je razvio [Björn Hinkeldey](https://github.com/pathmapper)
### Mogućnost: Bolje umetanje izraza
U QGIS-u 3.36 ponašanje umetanja i uređivanja izraza je unapređeno:
- Ako je izabrani tekst unutar izraza, između „\[%” i „%\]”, bira se ceo izraz
- Ako nema izbora, a pokazivač je unutar izraza, bira se ceo izraz
- Inače se uređivač otvara sa postojećim izborom.

Novo dugme umetanja/uređivanja izraza dodato je i kartici oblačića svojstava vektorskog sloja.

Isto ponašanje važi za oznake rasporeda, naslove, autorska prava i napomene.

![](images/entries/47a92c468b14da4ef7fc15ad131e52bb3ee4e477.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Upravljanje podacima
### Mogućnost: Obrtanje izbora u organizovanju kolona
Novo dugme obrće izbor kolona i olakšava rad sa mnogo polja.

Dugme, kao i biranje svih i poništavanje izbora, pojavljuje se samo kada sloj ima više od pet polja.

![](images/entries/d42005a9561cdc035cfa20f034b7a33fc9829522.gif)

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)
## Обрада
### Mogućnost: Zastavica --skip-loading-plugins za qgis\_process
Nova opcija `--skip-loading-plugins` alatke `qgis_process` ubrzava komande poput `qgis_process plugins`, koja prikazuje instalirane dodatke **bez** učitavanja.

Razvoj ove mogućnosti finansirao je [Istraživački institut za prirodu i šume (INBO)](http://www.inbo.be/en)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Klik za otvaranje izlaznih putanja u dnevniku obrade
Izlazne putanje datoteka, direktorijuma i HTML izlaza u dnevniku obrade sada se otvaraju klikom, uz otvaranje matičnog direktorijuma i izbor generisane datoteke!

![](images/entries/52699edf93f7fb8710fe715ccc5482ac2f299c9c.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritmi vektorskog pokrivanja
QGIS 3.36 donosi alatke za vektorska pokrivanja: poligonske slojeve čiji objekti treba da se graniče bez praznina i preklapanja, poput administrativnih oblasti. Novi algoritmi uključuju:
- **Provera pokrivanja**: otkriva mesta gde se ivice ne podudaraju tačno.
- **Pojednostavljivanje pokrivanja**: primenjuje Visvalingam–Whyatt na ivice uz očuvanje ispravnog pokrivanja, bez naknadnog presecanja ili dodirivanja ivica.
- **Rastapanje pokrivanja**: veoma optimizovano objedinjavanje poligona u poređenju sa standardnim rastapanjem.

Alatke koriste biblioteku geometrija GEOS. Hvala njenim održavaocima što su ovo omogućili!

![](images/entries/c9fa268bf003676d082860bdc8f8bfe53bee66d8.webp)

<div class="col-lg-8 col-md-offset-1">

</div>

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Unapređen algoritam izvoza slojeva u DXF
Dodati su parametri radi usklađivanja sa odgovarajućom alatkom van obrade:
- obuhvat za filtriranje izvezenih objekata
- tema karte za zamenu simbolike slojeva pri izvozu

Ispravljeni su i nedostaci, uključujući preskakanje slojeva bez izvezenih objekata.

![](images/entries/c151ba5e35152faf79d23401181bf21da3f46bca.webp)

Razvoj ove mogućnosti finansirala je [švajcarska QGIS korisnička grupa (QGIS-CH)](https://www.qgis.ch/)

Ovu mogućnost je razvio [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
### Mogućnost: Brže pokretanje GRASS dobavljača
Prerađena je osnova dobavljača GRASS obrade, što ubrzava pokretanje, naročito na Windows-u. Posebno koristi korisnicima `qgis_process`, čije komande sada traju kraće.

Razvoj ove mogućnosti finansirao je [Istraživački institut za prirodu i šume (INBO)](http://www.inbo.be/en)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Brže pokretanje qgis\_process
Pokretanje `qgis_process` znatno je ubrzano optimizacijama poput odloženog učitavanja autentifikacije i biblioteke stilova samo kada zatrebaju, kao i boljeg prenosa korisničkih podešavanja između verzija bez suvišnog rada.

Zajedno su skratile pokretanje `qgis_process` sa više sekundi na manje od jedne!

Razvoj ove mogućnosti finansirao je [Istraživački institut za prirodu i šume (INBO)](http://www.inbo.be/en)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Opcije aplikacije i projekta
### Mogućnost: localhost za OAuth2 preusmeravanja
Neki OAuth2 dobavljači, poput Microsoft Sharepoint-a, iz bezbednosnih razloga prihvataju samo određena odredišta. Umesto "http://127.0.0.1" zahtevaju "https://127.0.0.1" ili "http://localhost".

Nova opcija koristi localhost kao OAuth2 odredište radi kompatibilnosti bez složenog podešavanja HTTPS-a.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Izbor brzine serijskog senzora
Brzina serijske veze sada se podešava. Ranijih fiksnih 9600 bauda ograničavalo je senzore poput NMEA uređaja koji zahtevaju 4800. Izbor brzine omogućava širi raspon uređaja.

![](images/entries/5c594b33da01255f2c3b2b126ee2221ff484fc6f.webp)

Ovu mogućnost je razvio [Jorge Tornero](https://github.com/jtornero)
## Претраживач
### Mogućnost: Otvaranje slojeva upravljačem izvorima iz pregledača
Nova radnja „Otvori upravljačem izvorima…” dostupna je za OGR, uključujući GPKG, GDAL rastere i Spatialite. Otvara karticu izvora sa popunjenim vrednostima za neposredno učitavanje, uz naprednije opcije otvaranja.

Nova metoda Python i C++ API-ja `ConfigureFromUri` omogućava vidžetima izbora izvora da direktno otvore i podese upravljač iz URI-ja, radi složenijeg učitavanja u dodacima ili promeni izvora.

![](images/entries/b4ae363066776c62fe90d2dd926089f7a764d37f.gif)

Razvoj ove mogućnosti finansirao je NOAA

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Dobavljači podataka
### Mogućnost: SensorThings dobavljač podataka
Verzija 3.36 donosi novi osnovni dobavljač OGC SensorThings API izvora.

[SensorThings API](https://docs.ogc.org/is/15-078r6/15-078r6.html) je OGC specifikacija senzora interneta stvari, dopuna postojećim komunikacionim protokolima IoT ekosistema.

Razvijen prema [QEP-u 257](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/257), uvodi panele u pregledač, upravljač izvorima i karticu izvora svojstava sloja za podešavanje SensorThings veza.

Učitavanje SensorThings izvora je optimizovano i jednostavno. Ovo je početak; dodatne mogućnosti i unapređenja pristupa planirani su za QGIS 3.38!

![](images/entries/3802b455a5bdad53b1c7b8e9a7877b3c5988106f.webp)

Razvoj ove mogućnosti finansirali su [BRGM](https://www.brgm.fr/en), francuski PEPR OneWater - Eau Bien Commun ([https://www.onewater.fr/en](https://www.onewater.fr/en), ANR-22-PEXO-0009, u okviru programa France 2030) i [Water4All Partnership](https://www.water4all-partnership.eu/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: WFS dokumenti sa složenim šemama objekata
WFS dobavljač sada podržava složene šeme, pretvarajući svojstva složenih WFS tipova iz izvornog XML-a u JSON.

Detalji su u [predlogu unapređenja QGIS-a](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/277).

![](images/entries/587b31f23c77cdbd1589932f716759d3c2d3c015.webp)

Razvoj ove mogućnosti finansirala je [nemačka QGIS korisnička grupa](https://qgis.de/)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
## QGIS Server
### Mogućnost: WMS GetMap u PDF formatu
QGIS Server sada podržava PDF odgovore na GetMap zahteve.

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Kartica QGIS Server svojstava za vektorske pločice
Svojstva vektorskih pločica sada imaju odeljak serverskih podešavanja sloja, poput kratkog naziva, sažetka i drugih metapodataka.

![](images/entries/4dd2ce2af31695f8e917b037c7dfcaaa798dd575.webp)

Ovu mogućnost je razvio [Sandro Mani](https://github.com/manisandro)
### Mogućnost: JSON pravilo GetLegendGraphics
Novi parametar `SHOWRULEDETAILS` WMS servisa dodaje stavku **rule** legendi. Ona opisuje izraz filtera sloja pri `GetLegendGraphic` zahtevu sa JSON formatom.

Na primer, zahtev:

`text GET /?SERVICE=WMS&VERSION=1.30&REQUEST=GetLegendGraphic&LAYERS=layer1&FORMAT=application/json&SHOWRULEDETAILS=1`

Vraća JSON odgovor sa poljem `rule` kada je primenljivo:

`json `

Razvoj ove mogućnosti finansirao je Kristianstadt

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Oblačić karte za GetFeatureInfo rasterskog sloja
Dodata je podrška za opisne prozore karte u odgovorima GetFeatureInfo za rasterske slojeve, kada se zahtev šalje sa parametrom `WITH_MAPTIP=TRUE`. Time je ponašanje usklađeno sa postojećim ponašanjem za vektorske slojeve.

U ovom kontekstu promenljiva `layer_cursor_point` sadrži položaj iz zahteva GetFeatureInfo, pa opisni prozori karte koji rade u QGIS Desktop-u rade i sa zahtevom GetFeatureInfo na QGIS Server-u.

Ovu mogućnost je razvio [Björn Hinkeldey](https://github.com/pathmapper)
### Mogućnost: WMS parametar za traženje samo opisnog prozora karte u HTML odgovorima sa podacima o objektu
Dodali smo novu vrednost `HTML_FI_ONLY_MAPTIP` za postojeći prošireni WMS parametar `WITH_MAPTIP`.

Ako je postavljen, HTML odgovor sa podacima o objektu uključuje samo opisni prozor karte, što omogućava potpunu kontrolu nad HTML odgovorom, na primer pomoću ugrađenog uređivača opisnih prozora karte sa praktičnim pregledom.

Ovu mogućnost je razvio [Björn Hinkeldey](https://github.com/pathmapper)
### Mogućnost: Opcija za izostavljanje atributa "name" za grupe u WMS odgovoru GetCapabilities
Dodali smo novu postavku na nivou projekta **Preskoči atribut imena za grupe**. Podrazumevano je isključena, ali njenim uključivanjem možete izostaviti imena grupa iz odgovora GetCapabilities na WMS zahtev. Time se sprečava dupliranje imena kada sloj i grupa imaju isto ime, dok se element grupe zadržava, a mogućnosti QGIS Server-a bolje usklađuju sa OGC WMS specifikacijom.

Na primer:

`text <Layer queryable="1"> <Name>layer_name</Name> <--- this will be skipped when option is enabled <Title>Human readable name</Title>`

Ovu mogućnost je razvio [Tomas Straupis](https://github.com/tomass)
## Додаци
### Mogućnost: Korišćenje aktivnog sloja pri uvozu vektorskih podataka pomoću DB Manager-a
Pri uvozu vektorskih podataka u osnovnom dodatku DB Manager, padajuća lista "Ulaz", koja sadrži sve vektorske podatke u stablu slojeva, sada se automatski postavlja na aktivni sloj kad god je to moguće. Ova mala izmena znatno olakšava rad, posebno sa velikim i složenim projektima!

![](images/entries/1c69e30e80b5ef71d5dec8a3c6b4854f191f22cc.webp)

Ovu mogućnost je razvio [Patrice Pineault](https://github.com/TurboGraphxBeige)
## Mogućnosti programiranja
### Mogućnost: Pristup 3D prikazima iz PyQGIS-a
Sada možete da pravite, izlistavate i zatvarate 3D prikaze iz Python-a, kao što je već bilo moguće sa 2D prikazima.

Preradili smo više klasa aplikacije da bismo podržali sledeće metode objekta `iface`:
- `createNewMapCanvas3D`: pravi imenovanu instancu 3D prikaza
- `closeMapCanvas3D`: zatvara 3D prikaz po imenu
- `mapCanvases3D`: izlistava postojeće 3D prikaze u kontekstu projekta

Primer:

\`\`\`
> > > iface.createNewMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] iface.closeMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] \`\`\`
> > 
> 

Razvoj ove mogućnosti finansirao je Natural Resources Canada

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Optimizovane metode za pretvaranje GeoJSON geometrija u QgsGeometry
Dodali smo visoko optimizovane metode koje omogućavaju neposredno pravljenje geometrija (QgsGeometry) iz sirovih JSON objekata, bez posrednog pretvaranja kroz strukture geometrije druge biblioteke. Ove metode su dostupne preko novog API poziva `QgsJsonUtils.geometryFromGeoJson`.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Dodaci sada mogu da koriste Qt WebEngine klase
U starijim verzijama QGIS-a, nekompatibilnost između savremenih Qt klasa "WebEngine" i QGIS-ovog 3D okvira sprečavala je dodatke za QGIS da koriste WebEngine vidžete. To je bio značajan nedostatak jer su stariji Qt "WebKit" vidžeti bili veoma ograničeni, spori i nisu podržavali mnoge osnovne mogućnosti savremenog JavaScript-a.

U verziji 3.36 preradili smo inicijalizaciju QGIS 3D-a da bismo uklonili ovu nekompatibilnost. Skripte i dodaci sada mogu bezbedno da koriste Qt WebEngine klase bez problema!

Razvoj ove mogućnosti finansirao je <https://qgis.org>

Ovu mogućnost je razvio QGIS.org
### Mogućnost: Podrška za vertikalne i složene koordinatne referentne sisteme u vidžetima za CRS
U okviru tekućeg projekta koji QGIS finansira za rad sa vertikalnim CRS-ovima (pogledajte [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267)), svi QGIS-ovi birači koordinatnih referentnih sistema sada mogu da prikazuju samo vertikalne ili složene CRS-ove. To omogućava dodacima i skriptama da korisnicima ponude izbor vertikalnih CRS-ova, spremnih za upotrebu u objektima QgsCoordinateTransform za transformacije vertikalnih CRS-ova.

Dostupne opcije filtriranja CRS-ova za ove vidžete potražite u QgsCoordinateReferenceSystemProxyModel.Filter.

Razvoj ove mogućnosti finansirao je [QGIS.org](https://qgis.org)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška za Python u izdanjima sa Qt6
Iako verzija 5.15 ostaje preporučena verzija Qt-a za kompajliranje QGIS-a, intenzivno smo radili na dodavanju pune podrške za izdanja QGIS-a sa Qt 6. To je neophodno za savremene zahteve radnih okruženja, poput pune kompatibilnosti sa Linux okruženjima zasnovanim na Wayland-u i optimizovanih izdanja za Apple silicon.

QGIS 3.36 donosi podršku za pokretanje Python-a u izdanjima sa Qt 6 i omogućava upotrebu biblioteke PyQGIS sa Qt 6. Ovo je važna prekretnica na putu ka punoj podršci za Qt 6!

Razvoj ove mogućnosti finansirao je [QGIS.org](https://qgis.org)
### Mogućnost: Dodavanje meshMenu u QGIS interfejs
`meshMenu` je dodat objektu `iface`, čime dodaci i skripte dobijaju jednostavan način da prošire meni za mreže.

Ovu mogućnost je razvio [Loïc Bartoletti](https://oslandia.com/)
### Mogućnost: Server: metoda onProjectReady za dodatke sa filterima
Nova metoda `onProjectReady` poziva se kada je instanca `QgsProject` spremna za serverski zahtev, a pre ulaska u glavnu logiku osnovnih servisa.

Metoda `onRequestReady` poziva se kada je `QgsRequestHandler` spreman i popunjen parametrima, ali pre nego što je instanca `QgsProject` spremna.

Pomoću metode `onProjectReady` možete obavljati operacije na nivou projekta, kao što su dodavanje promenljivih, provera kategorija vektorskih slojeva i slično.

Razvoj ove mogućnosti finansirao je 3Liz

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
### Mogućnost: Dodavanje metoda za približna poređenja
Dodali smo nove metode `fuzzyEquals` i `fuzzyDistanceEquals` u QGIS klase geometrije. Ove metode porede geometrijske objekte uz toleranciju na male razlike, poboljšavajući preciznost izračunavanja jednakosti i rastojanja. Posebno su korisne kada potpuno poklapanje nije izvodljivo ili nije potrebno.

\`\`\`python epsilon = 0.001 geom1 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.001, 0.001)) geom2 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.002, 0.002))

self.assertNotEqual(geom1, geom2) \# epsilon = 1e-8 here

self.assertTrue(geom1.fuzzyEqual(geom2, epsilon)) self.assertFalse(geom1.fuzzyDistanceEqual(geom2, epsilon)) \`\`\`

Razvoj ove mogućnosti finansirao je [QGIS.ORG (kroz GRANT)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://oslandia.com/)
### Mogućnost: Metode za linije sa merama
U QGIS 3.36 uveli smo metodu `measuredLine` u klasi `Qgs(Multi)LineString`. Ova metoda se nadovezuje na kod iz PostGIS-a koji stoji iza ST\_AddMeasure.

Ovu mogućnost je razvio [Loïc Bartoletti](https://oslandia.com/)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (itOpen / qcooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server WMS: pogrešna granica pločice | [#55747](https://github.com/qgis/QGIS/issues/55747) | Kod mene radi (čeka se povratna informacija) |  |
| SLD: zastoj pri čuvanju SLD-a sa orijentacijom linijske šare većom od 90 | [#55920](https://github.com/qgis/QGIS/issues/55920) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| Čuvanje SLD-a zanemaruje postavku za izvoz ispune poligona u obliku PNG pločica | [#55921](https://github.com/qgis/QGIS/issues/55921) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| Vidžet za hijerarhijski izbor ne radi kada je u nadređenom polju uključena opcija automatskog dovršavanja | [#55922](https://github.com/qgis/QGIS/issues/55922) | [PR #55940](https://github.com/qgis/QGIS/pull/55940) | [PR #55951](https://github.com/qgis/QGIS/pull/55951) |
| Pad pri otvaranju kalkulatora polja | [#55898](https://github.com/qgis/QGIS/issues/55898) | Povratne informacije |  |
| Regresija za zaštićeni WMS u verzijama 3.28 / 3.34? Servis se ne učitava, ali se učitava u ranijim verzijama QGIS-a i drugim WMS klijentima. | [#55984](https://github.com/qgis/QGIS/issues/55984) | Kod mene radi |  |
| [QGIS Server][WMS] getLegend — vrednosti rasterskih slojeva nisu prikazane u legendi | [#55651](https://github.com/qgis/QGIS/issues/55651) | [PR #56026](https://github.com/qgis/QGIS/pull/56026) | [PR #56257](https://github.com/qgis/QGIS/pull/56257) |
| Okvir tabele atributa sa opcijom "dozvoli čitanje URL-a kao HTML-a" ne daje očekivanu hipervezu kada se izlazni PDF pravi iz zahteva "GetPrint" ka QGIS Server-u | [#52370](https://github.com/qgis/QGIS/issues/52370) | Nije greška |  |
| WMS dobavljač: greška „Cannot calculate extent” pri dodavanju WMTS sloja sa QGIS servera | [#47349](https://github.com/qgis/QGIS/issues/47349) | Kod mene radi |  |
| Rasterski kalkulator u meniju Raster — problemi sa imenom sloja pri radu u hodu | [#55890](https://github.com/qgis/QGIS/issues/55890) | [PR #56067](https://github.com/qgis/QGIS/pull/56067) | Treba uraditi |
| Proširivanje PostGIS tabele/šeme u panelu pregledača pokreće sporo ispitivanje svih tabela u šemi | [#56069](https://github.com/qgis/QGIS/issues/56069) | [PR #56090](https://github.com/qgis/QGIS/pull/56090) | [PR #56385](https://github.com/qgis/QGIS/pull/56385) |
| Regresija za zaštićeni WMS u verzijama 3.28 / 3.34? Servis se ne učitava, ali se učitava u ranijim verzijama QGIS-a | [#55984](https://github.com/qgis/QGIS/issues/55984) | Posle analize greške pretvoreno u zahtev za novu mogućnost |  |
| QGis se ruši pri digitalizaciji sa prijanjanjem | [#53956](https://github.com/qgis/QGIS/issues/53956) | [PR #56131](https://github.com/qgis/QGIS/pull/56131) | [PR #56204](https://github.com/qgis/QGIS/pull/56204) |
| Jedinice veličine simbola elipse gube se pri zatvaranju dijaloga | [#56236](https://github.com/qgis/QGIS/issues/56236) | [PR #56237](https://github.com/qgis/QGIS/pull/56237) | [PR #56248](https://github.com/qgis/QGIS/pull/56248) |
| QgsFields se smatraju istim iako imaju različite QgsEditorWidgetSetup postavke | [#55873](https://github.com/qgis/QGIS/issues/55873) | [PR #56264](https://github.com/qgis/QGIS/pull/56264) | [PR #56272](https://github.com/qgis/QGIS/pull/56272) |
| Izraz sa novim redom i navodnicima u višerednom komentaru dovodi do sintaksne greške | [#55518](https://github.com/qgis/QGIS/issues/55518) | [PR #56315](https://github.com/qgis/QGIS/pull/56315) | [PR #56339](https://github.com/qgis/QGIS/pull/56339) |
| Prelom reda i tekst nestaju u HTML oznaci | [#55532](https://github.com/qgis/QGIS/issues/55532) | [PR #56334](https://github.com/qgis/QGIS/pull/56334) | ne (rizično) |
| Postgres raster: retko raspoređene vrednosti rastera ne prikazuju se ispravno | [#55784](https://github.com/qgis/QGIS/issues/55784) | [PR #56363](https://github.com/qgis/QGIS/pull/56363) | Neuspešno zbog nepovezane greške |
| Pokretanje VACUUM iz pregledača prikazuje poruku o grešci bez identifikatora | [#56377](https://github.com/qgis/QGIS/issues/56377) | [PR #56380](https://github.com/qgis/QGIS/pull/56380) | Treba uraditi |
| SHP: ispravka neprijavljenog problema sa prostornim indeksom | neprijavljeno | [PR #56366](https://github.com/qgis/QGIS/pull/56366) | [PR #56399](https://github.com/qgis/QGIS/pull/56399) |
| WFS podsloj nedostaje kada se FeatureType doda iz QGIS pregledača | [#56403](https://github.com/qgis/QGIS/issues/56403) | [PR #56404](https://github.com/qgis/QGIS/pull/56404) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Podrazumevano sortiranje WFS slojeva rastuće (ASC), umesto opadajuće (DESC) | [#55693](https://github.com/qgis/QGIS/issues/55693) | [PR #55947](https://github.com/qgis/QGIS/pull/55947) | [PR #55953](https://github.com/qgis/QGIS/pull/55953) |
| Vidžet veze vrednosti sa izrazom filtera ruši QGIS u režimu uređivanja | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55948](https://github.com/qgis/QGIS/pull/55948) | [PR #55952](https://github.com/qgis/QGIS/pull/55952) |
| Zastoj/pad pri pokušaju prevlačenja više slojeva u GPKG | [#29510](https://github.com/qgis/QGIS/issues/29510) | [PR #55950](https://github.com/qgis/QGIS/pull/55950) | Treba uraditi |
| Pad pri učitavanju KML-a | [#55963](https://github.com/qgis/QGIS/issues/55963) | [GDAL PR 9131](https://github.com/OSGeo/gdal/pull/9131) | [GDAL PR 9204](https://github.com/OSGeo/gdal/pull/9204) |
| Vidžet veze vrednosti sa izrazom filtera ruši QGIS u režimu uređivanja | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55980](https://github.com/qgis/QGIS/pull/55980) | [PR #55986](https://github.com/qgis/QGIS/pull/55986) |
| QGIS se ruši kada je alatka za pomeranje aktivna, a izabran je nevektorski sloj | [#55492](https://github.com/qgis/QGIS/issues/55492) | [PR #55981](https://github.com/qgis/QGIS/pull/55981) | [PR #55985](https://github.com/qgis/QGIS/pull/55985) |
| Završne kose crte neprimetno se uklanjaju iz tekstova filtera | [#55975](https://github.com/qgis/QGIS/issues/55975) | [PR #55988](https://github.com/qgis/QGIS/pull/55988) | [PR #55993](https://github.com/qgis/QGIS/pull/55993) |
| Tačke vektorskog sloja ne uvoze se i ne prikazuju iz MySQL izvora podataka | [#55463](https://github.com/qgis/QGIS/issues/55463) | [GDAL PR 9152](https://github.com/OSGeo/gdal/pull/9152) | [GDAL PR 9180](https://github.com/OSGeo/gdal/pull/9180) |
| OAPIF: dodavanje sloja sa mnogo temena zamrzava QGIS | [#56059](https://github.com/qgis/QGIS/issues/56059) | [PR #56066](https://github.com/qgis/QGIS/pull/56066) | [PR #56095](https://github.com/qgis/QGIS/pull/56095) |
| [PostgreSQL dobavljač] Dodavanje nedostajućeg zaštićivanja prostora imena u SQL zahtevima | neprijavljeno | [PR #56173](https://github.com/qgis/QGIS/pull/56173) | [PR #56186](https://github.com/qgis/QGIS/pull/56186) |
| Izvoz pomoću „Sačuvaj objekte” u GPKG ne čuva domene polja, dok ih „Pretvori format” čuva | [#56184](https://github.com/qgis/QGIS/issues/56184) | [PR #56209](https://github.com/qgis/QGIS/pull/56209) | Nije odgovarajuće |
| QGIS se ruši nakon uspostavljanja veze sa GeoPackage-om | [#56203](https://github.com/qgis/QGIS/issues/56203) | [PR #56210](https://github.com/qgis/QGIS/pull/56210) | [PR #56214](https://github.com/qgis/QGIS/pull/56214) |
| Hvatanje mogućeg QgsCsException na više mesta; poboljšanje dokumentacije qgscoordinatetransform.h | neprijavljeno | [PR #56212](https://github.com/qgis/QGIS/pull/56212) | [PR #56244](https://github.com/qgis/QGIS/pull/56244) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Veza sa Oracle bazom podataka prikazuje istu tabelu više puta | [#55961](https://github.com/qgis/QGIS/issues/55961) | Treba uraditi |  |
| Neslaganje logičkih vrednosti između uređivača izraza i svojstva sloja | [#55923](https://github.com/qgis/QGIS/issues/55923) | [PR #56369](https://github.com/qgis/QGIS/pull/56369) | Не |
| Korišćenje TypeVectorAnyGeometry u parametru sa više ulaza ne filtrira neprostorne slojeve | [#55636](https://github.com/qgis/QGIS/issues/55636) | [PR #56453](https://github.com/qgis/QGIS/pull/56453) | [PR #56459](https://github.com/qgis/QGIS/pull/56459) |
| Uklanjanje izračunavanja izraza iz vidžeta legende u rasporedu | [#53442](https://github.com/qgis/QGIS/issues/53442) | [PR #56372](https://github.com/qgis/QGIS/pull/56372) | Не |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Opisi rasterskih kanala prikazuju se dvaput | [#55156](https://github.com/qgis/QGIS/issues/55156) | [PR #55971](https://github.com/qgis/QGIS/pull/55971) |  |
| Bad_alloc pri korišćenju „Kontura: jednostavna linija” sa poravnavanjem šare crtica sa dužinom linije | [#45432](https://github.com/qgis/QGIS/issues/45432) | [PR #55969](https://github.com/qgis/QGIS/pull/55969) | [PR #55991](https://github.com/qgis/QGIS/pull/55991) |
| DBManager koristi zastareli konstruktor za QgsCoordinateReferenceSystem | [#54916](https://github.com/qgis/QGIS/issues/54916) | [PR #55968](https://github.com/qgis/QGIS/pull/55968) |  |
| Ujednačavanje upotrebe polja za lozinku u uređivačima metoda autentifikacije | nije prijavljeno | [PR #55970](https://github.com/qgis/QGIS/pull/55970) |  |
| [Pomoćnik za definisanje podacima] Pregled simbola se ne ažurira kada polje „Primeni krivu transformacije” nije označeno | [#24961](https://github.com/qgis/QGIS/issues/24961) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Dijalozi pomoćnika za definisanje podacima ne koriste odgovarajuća velika i mala slova u naslovima | [#26925](https://github.com/qgis/QGIS/issues/26925) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Alatka za identifikaciju objekata ne prikazuje jedinice elipsoida kada su izabrane „Jedinice karte” | [#26995](https://github.com/qgis/QGIS/issues/26995) | [PR #56003](https://github.com/qgis/QGIS/pull/56003) |  |
| (API) Upotreba None u QgsMeshRendererScalarSettings izaziva probleme u Python-u | [#51033](https://github.com/qgis/QGIS/issues/51033) | [PR #55999](https://github.com/qgis/QGIS/pull/55999) |  |
| Pad/zamrzavanje tokom Voronojeve analize sa velikim ulaznim skupom podataka | [#37263](https://github.com/qgis/QGIS/issues/37263) | kod mene radi (ispravljeno u QEP #217) |  |
| Popunjavanje kartice tabela atributa rastera dugmadima ne treba da bude obavezno u panelu Stilizovanje sloja | [#55501](https://github.com/qgis/QGIS/issues/55501) | kod mene radi |  |
| Lista unapred definisanih razmera u 2D prikazu karte ne ažurira se | [#51327](https://github.com/qgis/QGIS/issues/51327) | kod mene radi |  |
| Pomoćnik za definisanje podacima: zatvaranje dijaloga bez postavljanja izraza čini vidžet nevažećim | [#24665](https://github.com/qgis/QGIS/issues/24665) | kod mene radi |  |
| Ujednačavanje ponašanja tačkastih slojeva u algoritmima za izdvajanje i filtriranje temena | [#33502](https://github.com/qgis/QGIS/issues/33502) | [PR #55996](https://github.com/qgis/QGIS/pull/55996) |  |
| Izvoz slike se odseca na 32768 piksela | [#41045](https://github.com/qgis/QGIS/issues/41045) | [PR #56054](https://github.com/qgis/QGIS/pull/56054) |  |
| Pomoćnik za boje definisane podacima pogrešno prikazuje „prilagođeni preliv” umesto ispravnog naziva preliva boja | [#48889](https://github.com/qgis/QGIS/issues/48889) | [PR #56057](https://github.com/qgis/QGIS/pull/56057) |  |
| Unapred definisane razmere projekta ne zamenjuju globalne razmere u vidžetima oznaka i 2D prikaza karte | [#51326](https://github.com/qgis/QGIS/issues/51326) | [PR #55998](https://github.com/qgis/QGIS/pull/55998) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Izbor po lokaciji — tačka prijanjajuća uz liniju bira se samo uz predikat „Disjoint” | [#53826](https://github.com/qgis/QGIS/issues/53826) | Nije greška (problem tolerancije i prijanjanja) |  |
| [Provera topologije] Omogućavanje provere odsustva visećih krajeva na drugom sloju | [#52881](https://github.com/qgis/QGIS/issues/52881) | Nije greška. Označeno kao zahtev za novu mogućnost |  |
| Podrazumevani stil sloja polilinija u alatki za uvoz DWG-a — primenjuje se debeo simbol kada polje "width" ima vrednost NULL | [#55512](https://github.com/qgis/QGIS/issues/55512) | [PR #56187](https://github.com/qgis/QGIS/pull/56187) | [PR #56228](https://github.com/qgis/QGIS/pull/56228) |
| Nasumične tačke u poligonima — pad | [#55445](https://github.com/qgis/QGIS/issues/55445) | Ne mogu da ponovim problem |  |
| Neispravna provera zatvorenog QgsLineString | [#54022](https://github.com/qgis/QGIS/issues/54022) | [PR #56130](https://github.com/qgis/QGIS/pull/56130) | [PR #56229](https://github.com/qgis/QGIS/pull/56229) |
| TIN: omogućavanje fromWkb/fromWkt | neprijavljeno | [PR #56071](https://github.com/qgis/QGIS/pull/56071) | не |
| [OGC] Poligon: ispravka redosleda prstenova | neprijavljeno | [PR #55306](https://github.com/qgis/QGIS/pull/55306) | не |
| Nije moguće dodati slojeve sa M geometrijama (sa merom) iz PostGIS-a | [#55223](https://github.com/qgis/QGIS/issues/55223) | [PR #56199](https://github.com/qgis/QGIS/pull/56199) | [PR #56211](https://github.com/qgis/QGIS/pull/56211) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| [3D] Isključivanje vezivanja visine kada je ograničavanje visine apsolutno | neprijavljeno | [PR #56154](https://github.com/qgis/QGIS/pull/56154) | [PR #56198](https://github.com/qgis/QGIS/pull/56198) |
| Neodgovarajuće pretvaranje tipa tekstualnog primarnog ključa pri uvozu pomoću DB Manager-a | [#55856](https://github.com/qgis/QGIS/issues/55856) | [PR #56243](https://github.com/qgis/QGIS/pull/56243) | [PR #56259](https://github.com/qgis/QGIS/pull/56259) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis (LutraConsulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| [Obrada] Algoritam "Points to path" izračunava pogrešne vrednosti atributa | [#55860](https://github.com/qgis/QGIS/issues/55860) | [PR #55917](https://github.com/qgis/QGIS/pull/55917) | [PR #55932](https://github.com/qgis/QGIS/pull/55932) |
| Ispravka zamrzavanja grafičkog interfejsa pri promeni iscrtavača rastera | neprijavljeno | [PR #56000](https://github.com/qgis/QGIS/pull/56000) | [PR #56077](https://github.com/qgis/QGIS/pull/56077) |
| Problem promene veličine prozora svojstava oblaka tačaka | [#43276](https://github.com/qgis/QGIS/issues/43276) | [PR #55976](https://github.com/qgis/QGIS/pull/55976) | [PR #56253](https://github.com/qgis/QGIS/pull/56253) |
| Dijaloški prozori su previsoki za neke ekrane, zbog čega su neupotrebljivi | [#32021](https://github.com/qgis/QGIS/issues/32021) | [PR #55978](https://github.com/qgis/QGIS/pull/55978) |  |
| Iscrtavač oblaka tačaka tumači podatke Unsigned8 kao Signed8 | [#55236](https://github.com/qgis/QGIS/issues/55236) | [PR #56159](https://github.com/qgis/QGIS/pull/56159) | [PR #56252](https://github.com/qgis/QGIS/pull/56252) |
| Dupliranje sloja držanjem tastera Ctrl tokom prevlačenja daje sloj kome se ime ne može zasebno promeniti | [#28674](https://github.com/qgis/QGIS/issues/28674) | [PR #56188](https://github.com/qgis/QGIS/pull/56188) | [PR #56193](https://github.com/qgis/QGIS/pull/56193) |
| Sprečavanje otvaranja svojstava sloja pri dvostrukom kliku na polje vidljivosti u panelu Slojevi | [#38179](https://github.com/qgis/QGIS/issues/38179) | [PR #56190](https://github.com/qgis/QGIS/pull/56190) | [PR #56231](https://github.com/qgis/QGIS/pull/56231) |
| QGIS se ruši posle merenja ugla ili azimuta | [#54773](https://github.com/qgis/QGIS/issues/54773) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Zatvaranje dijaloga sa rezultatima „Izmeri azimut” ili „Izmeri ugao” izaziva pad | [#46151](https://github.com/qgis/QGIS/issues/46151) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Dijalog za merenje ugla može se pojaviti van ekrana | [#56192](https://github.com/qgis/QGIS/issues/56192) | [PR #56205](https://github.com/qgis/QGIS/pull/56205) | [PR #56217](https://github.com/qgis/QGIS/pull/56217) |
| Učitavanje udaljenog COPC-a zastaje pri izračunavanju statistike i u 3D prikazu | [#55210](https://github.com/qgis/QGIS/issues/55210) | [PR #56265](https://github.com/qgis/QGIS/pull/56265) | [PR #56278](https://github.com/qgis/QGIS/pull/56278) |
| Pad posle desnog klika tokom crtanja napomena u obliku geometrijskih figura | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56157](https://github.com/qgis/QGIS/pull/56157) |  |
| Omogućavanje brisanja dela geometrije jednodelnih objekata | neprijavljeno | [PR #56279](https://github.com/qgis/QGIS/pull/56279) |  |
| Dijalog Podešavanja->Opcije više se ne otvara na određenoj stranici opcija obrade ili GPS-a | [#56381](https://github.com/qgis/QGIS/issues/56381) | [PR #56384](https://github.com/qgis/QGIS/pull/56384) | samo master |
| 3D prikaz karte — promene simbolike klasifikacije oblaka tačaka (uključivanje/isključivanje klasa) ne primenjuju se | [#56109](https://github.com/qgis/QGIS/issues/56109) | [PR #56391](https://github.com/qgis/QGIS/pull/56391) | [PR #56398](https://github.com/qgis/QGIS/pull/56398) |
| Problem sa alatkom za georeferenciranje — QGIS 3.28.12 Firenze | [#55167](https://github.com/qgis/QGIS/issues/55167) | Nije greška |  |
| Nije moguće otvoriti LAS datoteku sa veoma malim faktorom skaliranja koordinata X/Y/Z | [#49317](https://github.com/qgis/QGIS/issues/49317) | Ispravljeno u izvornom projektu |  |
| Pri indeksiranju se ne prikazuje greška kada se untwine sruši | [#48307](https://github.com/qgis/QGIS/issues/48307) | [Untwine PR #159](https://github.com/hobuinc/untwine/pull/159) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (LutraConsulting)](https://lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Mathieu Pellerin
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Tekst na traci sa porukom o dostupnosti nove verzije slabo je vidljiv u temi Night mapping | [#56091](https://github.com/qgis/QGIS/issues/56091) | [PR #56455](https://github.com/qgis/QGIS/pull/56455) | [PR #56469](https://github.com/qgis/QGIS/pull/56469) |
| Tekst naslovnih traka u upravljaču bazama podataka slabo je vidljiv u temi Night Mapping | [#56105](https://github.com/qgis/QGIS/issues/56105) | [PR #56448](https://github.com/qgis/QGIS/pull/56448) | [PR #56474](https://github.com/qgis/QGIS/pull/56474) |
| Pad posle desnog klika tokom crtanja napomena u obliku geometrijskih figura | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56447](https://github.com/qgis/QGIS/pull/56447) | [PR #56470](https://github.com/qgis/QGIS/pull/56470) |
| Padajuća lista za tumačenje u izboru WMS izvora ne postavlja odgovarajući indeks kada je tekst tumačenja prazan | [#56418](https://github.com/qgis/QGIS/pull/56418#issuecomment-1954156134) | [PR #56441](https://github.com/qgis/QGIS/pull/56441) | [PR #56473](https://github.com/qgis/QGIS/pull/56473) |
| QGIS: prijanjanje geometrija uz sloj — ne prijanjaju sve tačke | [#56424](https://github.com/qgis/QGIS/issues/56424) | [PR #56426](https://github.com/qgis/QGIS/pull/56426) | [PR #56449](https://github.com/qgis/QGIS/pull/56449) |
| Nije moguće brisati temena kada je tabela atributa usidrena | [#56262](https://github.com/qgis/QGIS/issues/56262) | [PR #56423](https://github.com/qgis/QGIS/pull/56423) | [PR #56439](https://github.com/qgis/QGIS/pull/56439) |
| Dodavanje nedostajućeg objašnjenja za kategoriju stila „Prilagođena svojstva” | [#56362](https://github.com/qgis/QGIS/issues/56362) | [PR #56421](https://github.com/qgis/QGIS/pull/56421) | [PR #56440](https://github.com/qgis/QGIS/pull/56440) |
| Čuvanje prikaza karte kao slike/PDF-a treba da uzme u obzir faktor skaliranja pri visokom DPI-ju | neprijavljeno | [PR #56400](https://github.com/qgis/QGIS/pull/56400) |  |
| MBTiles slojevi označavaju se kao ispravni kada skup podataka nedostaje | neprijavljeno | [PR #56296](https://github.com/qgis/QGIS/pull/56296) | [PR #56298](https://github.com/qgis/QGIS/pull/56298) |
| Rezultat provere ograničenja ponekad se razlikuje u obrascu i prikazu tabele atributa | [#55390](https://github.com/qgis/QGIS/issues/55390) | [PR #56287](https://github.com/qgis/QGIS/pull/56287) | [PR #56318](https://github.com/qgis/QGIS/pull/56318) |
| Ograničenja ne rade ispravno u vidžetu opsega kada je polje dvaput prikazano u obrascu | [#55607](https://github.com/qgis/QGIS/issues/55607) | [PR #56163](https://github.com/qgis/QGIS/pull/56163) | [PR #56254](https://github.com/qgis/QGIS/pull/56254) |
| Zamena stila temom karte za DXF ne primenjuje se | neprijavljeno | [PR #56162](https://github.com/qgis/QGIS/pull/56162) | [PR #56164](https://github.com/qgis/QGIS/pull/56164) |
| Serveri pločica uvek daju zamućen prikaz | [#55644](https://github.com/qgis/QGIS/issues/55644) | [PR #56047](https://github.com/qgis/QGIS/pull/56047) | [PR #56088](https://github.com/qgis/QGIS/pull/56088) |
| Zamućeni rasporedi u verziji 3.32.2, za razliku od verzije 3.28.2 | [#54579](https://github.com/qgis/QGIS/issues/54579) | [PR #56085](https://github.com/qgis/QGIS/pull/56085) | [PR #56101](https://github.com/qgis/QGIS/pull/56101) |
| Pikselizovan QGIS logotip u dijalogu za izbor korisničkog profila na ekranima sa visokim DPI-jem | neprijavljeno | [PR #56053](https://github.com/qgis/QGIS/pull/56053) | [PR #56065](https://github.com/qgis/QGIS/pull/56065) |
| Pikselizovano iscrtavanje panela pregleda na ekranima sa visokim DPI-jem | neprijavljeno | [PR #56050](https://github.com/qgis/QGIS/pull/56050) | [PR #56087](https://github.com/qgis/QGIS/pull/56087) |
| Problemi početnog ekrana na ekranima sa visokim DPI-jem | neprijavljeno | [PR #56048](https://github.com/qgis/QGIS/pull/56048) | [PR #56084](https://github.com/qgis/QGIS/pull/56084) |
| Spajanje vektorskih slojeva dodaje i DBF fajlove pri korišćenju opcije „Dodaj direktorijum” | [#56010](https://github.com/qgis/QGIS/issues/56010) | [PR #56020](https://github.com/qgis/QGIS/pull/56020) | [PR #56056](https://github.com/qgis/QGIS/pull/56056) |
| Kompozitne relacije: uzima se u obzir samo prva relacija | [#55892](https://github.com/qgis/QGIS/issues/55892) | [PR #55944](https://github.com/qgis/QGIS/pull/55944) | [PR #56038](https://github.com/qgis/QGIS/pull/56038) |
| qgis_process prijavljuje greške sa 'native:dissolve' kada je SEPARATE_DISJOINT=true, a OUTPUT je izričito naveden fajl | [#55587](https://github.com/qgis/QGIS/issues/55587) | [PR #55966](https://github.com/qgis/QGIS/pull/55966) | [PR #55982](https://github.com/qgis/QGIS/pull/55982) |
| Dugme „Obriši izabrano” ne radi ispravno u negeometrijskom sloju | [#55618](https://github.com/qgis/QGIS/issues/55618) | [PR #55965](https://github.com/qgis/QGIS/pull/55965) | [PR #56006](https://github.com/qgis/QGIS/pull/56006) |
| Obrasci zasnovani na UI fajlovima koji sadrže padajuće liste više ne rade u QGIS 3.34 | [#55621](https://github.com/qgis/QGIS/issues/55621) | [PR #55964](https://github.com/qgis/QGIS/pull/55964) | [PR #55987](https://github.com/qgis/QGIS/pull/55987) |
| Nije moguće promeniti skladište ili grupu prostornih obeleživača prevlačenjem | [#55819](https://github.com/qgis/QGIS/issues/55819) | [PR #55957](https://github.com/qgis/QGIS/pull/55957) |  |
| Raspored za štampu: pokazivač skače pri promeni veličine ćelije fiksne tabele | [#50257](https://github.com/qgis/QGIS/issues/50257) | [PR #55941](https://github.com/qgis/QGIS/pull/55941) | [PR #55992](https://github.com/qgis/QGIS/pull/55992) |
| Dijalog svojstava sloja mora da se zatvori pre nego što se novonapravljeno polje pojavi u obrascu atributa | [#26350](https://github.com/qgis/QGIS/issues/26350) | [PR #55938](https://github.com/qgis/QGIS/pull/55938) | previše rizično |
| Nedostaje stil delimično označenog polja za potvrdu u temama koje nisu podrazumevane | neprijavljeno | [PR #56290](https://github.com/qgis/QGIS/pull/56290) | [PR #56306](https://github.com/qgis/QGIS/pull/56306) |
| Nije moguće čitati MBTiles sa putanja koje sadrže višebajtne znakove | [#56023](https://github.com/qgis/QGIS/issues/56023) | [PR #56462](https://github.com/qgis/QGIS/pull/56462) |  |
| [Upravljač izvorima podataka] Više nije moguće dodati lokalni direktorijum rasterskih XYZ pločica kao sloj | [#56371](https://github.com/qgis/QGIS/issues/56371) | [PR #56418](https://github.com/qgis/QGIS/pull/56418) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ispravka neispravnih transformacija koordinata u izdanjima sa Qt6 | neprijavljeno | [PR #55914](https://github.com/qgis/QGIS/pull/55914) | [PR #55935](https://github.com/qgis/QGIS/pull/55935) |
| Ispravka pada u QgsRasterPipe pri uklanjanju uloga | neprijavljeno | [PR #55955](https://github.com/qgis/QGIS/pull/55955) | [PR #56008](https://github.com/qgis/QGIS/pull/56008) |
| Ispravka neispravnih dugmadi za zamenu definisanu podacima u vidžetu formata teksta kada sloj nije povezan | neprijavljeno | [PR #55989](https://github.com/qgis/QGIS/pull/55989) | Није доступно |
| Izbegavanje upotrebe pygments u metasearch-u | neprijavljeno | [PR #56160](https://github.com/qgis/QGIS/pull/56160) | Није доступно |
| Ispravka filtera koji se primenjuju na duplirani AFS sloj, a pogrešno se primenjuju i na izvorni sloj | neprijavljeno | [PR #56195](https://github.com/qgis/QGIS/pull/56195) | [PR #56221](https://github.com/qgis/QGIS/pull/56221) |
| [Obrada] Vrednost vidžeta rastojanja ne treba tumačiti kao CRS | neprijavljeno | [PR #56292](https://github.com/qgis/QGIS/pull/56292) | [PR #56297](https://github.com/qgis/QGIS/pull/56297) |
| [3dtiles] Preskakanje potpuno providnih primitiva | [#55579](https://github.com/qgis/QGIS/issues/55579) | [PR #56303](https://github.com/qgis/QGIS/pull/56303) | [PR #56323](https://github.com/qgis/QGIS/pull/56323) |
| Ispravka izračunavanja statistike teksta kada postoje null vrednosti | neprijavljeno | [PR #56305](https://github.com/qgis/QGIS/pull/56305) | [PR #56322](https://github.com/qgis/QGIS/pull/56322) |
| Za virtuelne oblake tačaka ne koristiti neispravnu metodu QgsCoordinateReferenceSystem::createFromSrsId | neprijavljeno | [PR #56325](https://github.com/qgis/QGIS/pull/56325) | [PR #56333](https://github.com/qgis/QGIS/pull/56333) |
| Ujednačavanje tipa opsega statistike datuma i vremena u različitim verzijama Qt-a | neprijavljeno | [PR #56355](https://github.com/qgis/QGIS/pull/56355) | [PR #56437](https://github.com/qgis/QGIS/pull/56437) |
| Ispravka pada u QgsStringUtils::truncateMiddleOfString na Qt 6 | neprijavljeno | [PR #56356](https://github.com/qgis/QGIS/pull/56356) | Није доступно |
| Ispravka obrade porodice fontova iz HTML-a u izdanjima sa Qt 6 | neprijavljeno | [PR #56358](https://github.com/qgis/QGIS/pull/56358) | [PR #56436](https://github.com/qgis/QGIS/pull/56436) |
| Nedostaje opseg izraza u uređivaču izraza za grupnu obradu | [#56132](https://github.com/qgis/QGIS/issues/56132) | [PR #56411](https://github.com/qgis/QGIS/pull/56411) | [PR #56435](https://github.com/qgis/QGIS/pull/56435) |
| Ispravka pada pri primeni dijaloga svojstava vektora | neprijavljeno | [PR #56412](https://github.com/qgis/QGIS/pull/56412) | Није доступно |
| Ne nametati izračunavanje obuhvata slojeva pri njihovom čuvanju | neprijavljeno | [PR #56433](https://github.com/qgis/QGIS/pull/56433) | [PR #56444](https://github.com/qgis/QGIS/pull/56444) |
| Ne nametati potpuno izračunavanje obuhvata sloja pri kloniranju slojeva | neprijavljeno | [PR #56434](https://github.com/qgis/QGIS/pull/56434) | Није доступно |
| Ispravka dodataka koji su pokrenuti, ali se ne pokreću ponovo posle nadogradnje | [#56277](https://github.com/qgis/QGIS/issues/56277) | [PR #56443](https://github.com/qgis/QGIS/pull/56443) | [PR #56475](https://github.com/qgis/QGIS/pull/56475) |
| Ponovno generisanje primarnih ključeva za izlaze algoritma „Podeli linije po dužini” | [#56486](https://github.com/qgis/QGIS/issues/56486) | [PR #56490](https://github.com/qgis/QGIS/pull/56490) | [PR #56494](https://github.com/qgis/QGIS/pull/56494) |
| Ispravka čuvanja znakova " i \\ u ArcGIS REST izvorima | [#55946](https://github.com/qgis/QGIS/issues/55946) | [PR #56492](https://github.com/qgis/QGIS/pull/56492) |  |
| Stotine ispravki u PyQGIS-u za kompatibilnost sa Qt6 | Није доступно |  |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Martin Dobias (LutraConsulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Skup podataka 3D Tiles bez tekstura ne senči se ispravno | [#55752](https://github.com/qgis/QGIS/issues/55752) | [PR #56185](https://github.com/qgis/QGIS/pull/56185) | Није доступно |
| Pad pri pravljenju 3D prikaza | [#53941](https://github.com/qgis/QGIS/issues/53941) | [PR #56320](https://github.com/qgis/QGIS/pull/56320) | [PR #56330](https://github.com/qgis/QGIS/pull/56330) |
| Ispravka uzajamnog blokiranja pri radu sa udaljenim COPC podacima (3D prikazi) | neprijavljeno | [PR #56388](https://github.com/qgis/QGIS/pull/56388) | [PR #56419](https://github.com/qgis/QGIS/pull/56419) |
| Ispravka pada iscrtavača oblaka tačaka pri čišćenju objekta za crtanje pregleda | neprijavljeno | [PR #56409](https://github.com/qgis/QGIS/pull/56409) | Није доступно |
| Ispravka uzajamnog blokiranja sa lokalnim COPC fajlovima pri 2D iscrtavanju | neprijavljeno | [PR #56432](https://github.com/qgis/QGIS/pull/56432) | [PR #56458](https://github.com/qgis/QGIS/pull/56458) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio Martin Dobias (LutraConsulting)

{{<content-end >}}
