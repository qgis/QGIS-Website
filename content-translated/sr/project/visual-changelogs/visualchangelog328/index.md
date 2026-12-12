---
HasBanner: false
draft: false
releaseDate: '2022-10-21'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.28
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.28{#changelog328 }
![image1](images/projects/19a3cf4af4fcad7ecec62560b72067b903097054.png)

Datum objavljivanja: 2022-10-21

QGIS 3.28 Firenze donosi različite nove mogućnosti, promene korisničkog iskustva, lakše korišćenje i bolju integraciju sa vlasničkim servisima i izvorima podataka. Ujedno donosi dugo očekivane mogućnosti prethodnih verzija u dugoročno podržano izdanje, prema [planu razvoja QGIS-a](https://www.qgis.org/en/site/getinvolved/development/roadmap.html).

Početni ekran prikazuje retku i izuzetnu kartu Firence iz 1847, autora Giuseppea Molinija. Ovu veličanstveno graviranu kartu prvobitno je 1731. nacrtao firentinski arhitekta Ferdinando Ruggieri. Orijentisana prema jugu, prikazuje stari, zidinama opasani centar Firence sa obe strane reke Arno. U gornjem desnom delu nalazi se ljiljan, simbol grada. Iako je štampana 1847, izrađena je u stilu 17. veka, bakrorezom na debelom rebrastom papiru. Firenca je 1847. bila na pragu političkog preobražaja. Godinu dana posle nastanka ove retke karte, veliki vojvoda Toskane, reagujući na političke demonstracije širom Firence, dodelio je Toskani prvi ustav.

Kratak pregled svih novih funkcionalnosti možete pogledati u video-prikazu na YouTube-u: <https://youtu.be/IEkOhQezQMk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/IEkOhQezQMk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Zahvaljujemo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu vreme i trud ili ih finansiraju. QGIS zajednica vam želi prijatan rad! Ako želite da doprinesete vremenom, novcem ili drugačije, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora koji su projektu uplatili veće ili manje novčane priloge nalazi se na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član pokrovitelj projekta, posetite stranicu članstva za detalje. Sponzorisanje QGIS-a pomaže nam da finansiramo redovne sastanke programera, održavamo infrastrukturu projekta i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Promene koje narušavaju kompatibilnost
### Mogućnost: Ukidanje kompatibilnosti simbolike projekta sa QGIS-om 3.16 i starijim
Prethodne verzije QGIS-a upisivale su veliku količinu objekata za kompatibilnost u XML strukturu projektnih datoteka, kako bi simbolika mogla da se otvori u QGIS-u 3.16 i starijim verzijama. Ta podrška uklonjena je iz budućih izdanja, čime se znatno optimizuje struktura projektne datoteke.
## Временско
### Mogućnost: Podrška vremenskog upravljača za WMTS slojeve sa dimenzijom TIME
Ovo unapređenje omogućava korišćenje vremenskih dimenzija WMTS-a u vremenskom okviru, uključujući animiranje slojeva i upravljanje njima preko vremenskog kontrolera.

Kada WMTS sloj ima vremensku dimenziju, ona se više ne prikazuje kao ostale dimenzije. Panel pregledača ne prikazuje njene vrednosti, a dodavanje preko upravljača izvorima podataka više ne traži izbor vremena. Umesto toga, sloj ima novu ikonicu rasterskog sloja sa vremenskom podrškom i dodaje se u projekat bez zadavanja vremena.

Kao kod WMS(T) sloja, WMTS sloj sa vremenskom dimenzijom podrazumevano koristi automatski vremenski režim, odnosno prati tekući vremenski raspon kontrolera. Korisnik može prikazati i stalno vreme preko vremenskih svojstava sloja: isključiti dinamičku vremensku kontrolu i izabrati raspoloživ vremenski raspon iz opcije unapred definisanog datuma.

Time se ujednačava korisničko iskustvo, pa je korišćenje WMTS slojeva sa vremenskom podrškom praktično isto kao kod WMS(T) slojeva.

![image3](images/entries/8f0a6c8e4850886732633ab76d5873dffd7746c4.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Алати карте
### Mogućnost: Izbor objekata u slojevima vektorskih pločica
Dodata je podrška za izbor objekata iz slojeva vektorskih pločica standardnim interaktivnim alatkama za izbor na karti.

Kada u sloju vektorskih pločica postoje izabrani objekti, korisnik može:
- kopirati objekte u druge slojeve ili ih nalepiti u privremeni radni sloj
- koristiti druge alatke koje rade sa izborom, osim uređivanja, poput zumiranja ili pomeranja na izabrane objekte

Izbor je moguć svim interaktivnim alatkama na karti: pravougaonikom, slobodnom rukom, poligonom ili poluprečnikom. Važe i sve prečice vektorskog izbora za dodavanje, oduzimanje i presek izbora.

Objekti se biraju na nivou zumiranja pločica u prikazu, a izbor ostaje sačuvan i kada se razmera promeni na drugi nivo vektorskih pločica. Tako korisnik može uvećati prikaz, izabrati mali detaljan objekat, zatim ga umanjiti i i dalje videti izabrani objekat.

Razvoj ove mogućnosti finansirao je Toitū Te Whenua Land Information New Zealand

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Korisnički interfejs
### Mogućnost: Zaseban prozor upravljača izvorima podataka
Dijalog upravljača izvorima podataka sada je UVEK nemodalan, a opcije koje su to podešavale uklonjene su. Radi kao drugi upravljački prozori QGIS-a, poput upravljača stilovima ili rasporedima.

Upravljač izvorima podataka sada se tretira kao zaseban prozor, koji se izdiže u prvi plan pri svakom pritisku na njegovo dugme.

![image4](images/entries/9bbc312e9b1362ae660a9719c910ab209d3e8a55.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Radnja prikaza u tabeli atributa u kontekstnom meniju simbola klasa legende
Kontekstnom meniju simbola klasa legende u sadržaju dodata je radnja „Prikaži u tabeli atributa”. Ona otvara tabelu sa filterom koji odgovara samo objektima određene grupe simbola. To znatno poboljšava performanse za neke skupove podataka, poput velikih vektorskih slojeva iz udaljenih izvora.

![image5](images/entries/8b43481bcab479b040b0a5ac5400ddc89c77dd0a.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Skrivanje NULL vrednosti u rezultatima identifikacije
Alatka za identifikaciju objekata sada omogućava skrivanje NULL vrednosti iz rezultata

![image6](images/entries/f0c7217db5f0104999a3d87c2229010dcc62cb50.gif)

Razvoj ove mogućnosti finansirao je [Camptocamp](https://www.camptocamp.com/)

Ovu mogućnost je razvio [Ismail Sunni](https://github.com/ismailsunni)
## Симбологија
### Mogućnost: Kontrola markera GPS lokacije
Dodata je nova stranica opštih GPS opcija, sa podešavanjem simbola markera tekuće GPS lokacije i njegovog rotiranja prema GPS smeru.

![image7](images/entries/411b2d3b0f1b180857eda6d4e0c73144f1aeee57.gif)

Razvoj ove mogućnosti finansirali su Tiwi Resources, Bush Heritage, Australian Wildlife Conservancy

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Novi oblici eliptičnih markera
Stilovi simbola eliptičnog markera sada uključuju i:
- Petougao
- Šestougao
- Osmougao
- Trećina kruga
- Četvrtina kruga
- Zvezda

![image8](images/entries/3e749b405f10a24f95665cd0ad3e1ea0f199811b.webp)

Razvoj ove mogućnosti finansirao je North Road

Ovu mogućnost je razvio [ZayneTomlins](https://github.com/ZayneTomlins)
## Postavljanje oznaka
### Mogućnost: HTML podrška za podebljan i kurzivni tekst, veličinu i porodicu fonta u oznakama
Dodata je podrška za još HTML oznaka oblikovanja u oznakama i svuda gde se koristi iscrtavač teksta.

Podržane su oznake za:
- porodicu fonta
- veličinu fonta
- podebljan tekst
- kurziv

![image9](images/entries/b49f780e98b4276b76cf3022b34da26dd4ed9d1f.webp)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Apsolutne jedinice visine reda
Ranije je visina reda uvek zadavana umnoškom proreda, a sada se mogu koristiti apsolutne jedinice. To je korisno kada dokument sadrži tekst različitih veličina.

![image10](images/entries/b413c593933bc197886a97919ae015880e119aa7.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Мрежа
### Mogućnost: Ponovno učitavanje vremenskih svojstava mrežnog sloja
Mrežnim slojevima dodata je opcija „Uvek preuzmi referentno vreme iz izvora podataka”. Kada je uključena, referentno vreme ponovo se čita iz izvora, pa se pri svakom ponovnom učitavanju sloja ili otvaranju projekta vremenska svojstva automatski ažuriraju iz datoteke.

U prethodnim izdanjima, promene referentnog vremena i vremenskog obuhvata datoteke mrežnog sloja nisu ažurirale vremenska svojstva pri ponovnom učitavanju projekta ili sloja. Korisnik je morao ručno da izabere ponovno učitavanje od dobavljača na vremenskoj kartici svojstava sloja.

![image11](images/entries/8bf480abed6701e5535110f8069ba1f63ecf2de4.gif)

Ovu mogućnost je razvio [Vincent Cloarec](https://github.com/vcloarec)
## 3D mogućnosti
### Mogućnost: 3D efekat ambijentalnog zaklanjanja
Novi efekat ambijentalnog zaklanjanja dostupan je pri iscrtavanju podataka u 3D prikazima i poboljšava opažanje dubine. Primenjuje se naknadnom obradom i može se kombinovati sa osvetljenjem očne kupole (EDL). Pojednostavljeno, objekti koje kamera ne vidi koriste se za teksturisanje i zatamnjivanje susednih elemenata, čime se poboljšavaju kontrast, jasnoća i razlikovanje objekata.

U meni podešavanja 3D prikaza dodata je stavka za uključivanje ambijentalnog zaklanjanja, a u napredni odeljak dijaloga dodatni parametri za preciznu kontrolu:
- Poluprečnik: granično rastojanje za izračunavanje ambijentalnog zaklanjanja
- Intenzitet: jačina efekta; veće vrednosti daju tamniji prikaz
- Prag zaklanjanja: broj susednih tačaka koje treba da budu zaklonjene da bi se efekat pojavio; vrednosti manje od 50% zatamnjuju rezultat, ali mogu dati širi raspon zaklanjanja

![image12](images/entries/996b020346252bc10d87279d9e0cac766802c1d4.webp)

Ovu mogućnost razvili su [Martin Dobias i Belgacem Nedjima](https://github.com/wonder-sk)
## Oblaci tačaka
### Mogućnost: Izvoz sloja oblaka tačaka
Slojevi oblaka tačaka sada se mogu izvesti u vektorske formate ili formate oblaka tačaka, uz opciono filtriranje.

Podržani formati uključuju:
- Privremeni radni sloj (memorijski sloj)
- GeoPackage
- Shapefile
- DXF
- LAZ (zahteva izgradnju WITH_PDAL)
- Nekomprimovane LAS datoteke

Izvoz podržava filtriranje prema:
- Опсег
- rasponu Z vrednosti
- ograničenju broja izvezenih tačaka
- poligonskom sloju kao prostornom filteru

Podržani su i zadavanje izlaznog CRS-a i reprojekcija.

![image13](images/entries/9b7102f1bbd9286c16285a43158904395e56c4bc.webp)

Razvoj ove mogućnosti finansirali su pokrajina Forarlberg i švajcarska QGIS korisnička grupa

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Osvetljenje očne kupole za oblake tačaka u 2D prikazu karte
Efekat osvetljenja očne kupole sada je dostupan za oblake tačaka u 2D iscrtavačima

![image14](images/entries/99c16bf2efe3bdcf020a41ad088e29ec7437573e.webp)

Ovu mogućnost je razvio [Nedjima Belgacem](https://github.com/NEDJIMAbelgacem)
## Rasporedi za štampu
### Mogućnost: Parametri FORCE_RASTER i IMAGE_COMPRESSION u PDF algoritmima
Parametri `FORCE_RASTER` i `IMAGE_COMPRESSION` dodati su različitim algoritmima za izvoz rasporeda za štampu u PDF, uključujući podršku za atlas i izvoz u više datoteka.

`FORCE_RASTER` se međusobno isključuje sa parametrom `FORCE_VECTOR` i ima prednost nad njim.

![image15](images/entries/06cc045f6a69f9caaacde8f8b3ead9e89f02af22.webp)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Izrazi
### Mogućnost: Novi oblik promenljivih za funkcije izraza tekućeg objekta
Dodat je noviji oblik promenljivih za upućivanje na tekući objekat i njegove atribute u izrazima.

Uvedene su sledeće promenljive:
- `@feature`: zamena za \$currentfeature, sadrži tekući objekat
- `@id`: zamena za \$id, sadrži ID tekućeg objekta
- `@geometry`: zamena za \$geometry, sadrži geometriju tekućeg objekta

Ovo je korak ka postepenom napuštanju starijih funkcija sa oznakom `$` i doslednijim izrazima umesto nepredvidive mešavine `@`/`$`.

Starije funkcije i reference promenljivih nastaviće da rade, verovatno neograničeno radi kompatibilnosti sa starim projektima. Za sada ostaju vidljive i u interfejsu da ne bi zbunjivale korisnike.

![image16](images/entries/b9666dee9322ba767162310e6958503e639d1148.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Nova funkcija shared_paths
Dodata je funkcija `shared_paths`, koja vraća kolekciju putanja zajedničkih za dve ulazne geometrije. Putanje istog smera nalaze se u prvom elementu kolekcije, a suprotnog smera u drugom. Smer putanja odgovara prvoj geometriji.

![image17](images/entries/f02946a8f1e45527366c30e6d0ea5a4947c7f86a.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Funkcije make_valid i geom_to_array
Dodate su funkcije za:
- `make_valid`: popravlja neispravne ulazne geometrije i vraća ispravljene
- `geometries_to_array`: pretvara kolekciju geometrija u niz radi lakšeg rada i iteriranja

![image18](images/entries/bc2bbd8d26e2ebb4fd7dc02f0ce7ec6460f3a3bc.webp)

Ovu mogućnost je razvio [Alex](https://github.com/roya0045)
### Mogućnost: Funkcija konkavnog omotača
Nova funkcija `concave_hull` sada je dostupna u QGIS izrazima (GEOS 3.11+)

![image19](images/entries/e434b7356dc93f9c43fa3142c7f8f914a4aa5615.webp)

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
### Mogućnost: Potvrda pri odbacivanju izmena izraza
Novi dijalog potvrde štiti korisnike od slučajnog odbacivanja neprimenjenih izmena u uređivačima izraza. Zaštita se koristi u uređivaču tekstualnih izraza, dijalogu izraza (ikonica epsilon, na primer za generatore geometrija ili unapred izračunate vrednosti u uređivaču modela) i filteru zasnovanom na izrazu (tabela atributa — napredni izraz filtera).

![image36](images/entries/cebe844ae2c28045a8b6e2e89cb2b40cdbbd38c6.webp)

Razvoj ove mogućnosti finansirala je [WhereGroup GmbH](https://wheregroup.com/)

Ovu mogućnost je razvio [Johannes Kröger](https://github.com/kannes)
## Upravljanje podacima
### Mogućnost: Potvrda pri brisanju objekata
Novi dijalog potvrde podrazumevano se pojavljuje pri radnjama koje brišu zapise, poput tastera DEL i radnji sa trake alatki, čime se dodatno smanjuje rizik slučajnog brisanja. Broj objekata sada je naveden i u poruci dijaloga, pored naslovne trake, pa je ukupna količina jasnija.

Ranije se potvrda prikazivala samo kada su neki objekti bili van obuhvata prikaza karte ili bi brisanje uklonilo povezane podređene objekte. Sada je potvrda podrazumevano uključena, a isključuje se poljem „Ne prikazuj ponovo ovu poruku”.

![image20](images/entries/677952561ec24d417a74cf46842a6c52aec49587.webp)

Razvoj ove mogućnosti finansirala je [švajcarska QGIS korisnička grupa](https://www.qgis.ch/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Metapodaci i MetaSearch
### Mogućnost: Pretraga i čuvanje metapodataka slojeva kod dobavljača podataka
Završeni su elementi inicijative [QEP #250 „Čuvanje metapodataka u bazama”](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/250), uključujući novi API za metapodatke slojeva i komponente grafičkog interfejsa.

Za čuvanje i upravljanje metapodacima slojeva podržani su sledeći dobavljači i formati:
- GPKG (već je bio realizovan, sada je samo prilagođen novom API-ju)
- Postgres
- Postgres raster

Dodata je i kartica pretrage metapodataka slojeva u upravljaču izvorima podataka, a interaktivna pretraga dostupna je kroz QGIS pretraživač.

![image21](images/entries/17fc26636b3c1fe423ec8f715e69365495519add.webp)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Обрада
### Mogućnost: Fiksna preciznost u određenim alatkama obrade
Novi napredni parametar nekih alatki omogućava korišćenje [fiksne preciznosti](https://blog.cleverelephant.ca/2020/12/waiting-postgis-31-3.html#fixed-precision-overlay) iz GEOS-a \>= 3.9.0. Naveden je kao „Veličina mreže” u naprednim parametrima i trenutno je podržan u sledećim alatkama:
- Преклапање
- Пресек
- Разлика
- Simetrična razlika
- Унија

![image22](images/entries/b2ef315dc1013852d3316023c62af5ff06626e93.webp)

Razvoj ove mogućnosti finansirao je Orange Telecom FR

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
### Mogućnost: Unapređeni algoritmi za ispravljanje geometrija
QGIS sada može koristiti novije i usavršenije metode GEOS-a 3.10+ za proveru i popravljanje geometrija objekata.

![image23](images/entries/4b320e5bad078f1a0eb23fe958d86e330b08c10e.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrazumevani prikaz broja objekata vektorskih izlaza obrade
Dostupno je novo podešavanje `Show feature count for output vector layers`, podrazumevano isključeno zbog performansi, koje automatski uključuje prikaz broja objekata za izlazne slojeve učitane iz QGIS obrade. Tako korisnici mogu odmah steći prvi utisak o rezultatu algoritma.

![image24](images/entries/e804b2accbcf155f4db2ea4024bd89ed5883097f.webp)

Ovu mogućnost je razvio [Germap](https://github.com/gacarrillor)
### Mogućnost: Opcija izvoza relacija u algoritmu pakovanja slojeva
Alatka „Spakuj slojeve” sada opciono prati relacije projekta i izvozi povezane tabele duž hijerarhije u oba smera, uz uvažavanje izabranih objekata.

![image25](images/entries/26076b13de92a8ac2a1fea1511e03776c1aeae13.webp)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Parametar pomeraja u algoritmima prilagođavanja visine rasteru
Dodaje parametar „Pomeraj” algoritmima za postavljanje Z i M vrednosti iz rastera. Pomeraj se algebarski dodaje vrednostima kanala posle primene faktora skaliranja.

![image26](images/entries/78e9cb5b82c872604fc3616c2c7b3772e7d26bef.webp)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Opcije aplikacije i projekta
### Mogućnost: Izmenjena podešavanja prikaza koordinata i azimuta u projektu
Opcije prikaza koordinata i azimuta u podešavanjima projekta ažurirane su ovako:
- Jedinice karte (isto ponašanje kao ranije)
- Geografske koordinate karte (izmenjeno ponašanje)
- Jedinice prilagođene projekcije (novi tip)

Stara opcija geografskih koordinata, širine i dužine, prikazivala je koordinate CRS-a karte *ako* je taj CRS geografski; inače ih je pretvarala u unapred zadati WGS84.

Nova opcija geografskih koordinata karte u stepenima zamenjuje stari pristup. Prikazuje koordinate CRS-a karte *ako* je on geografski, a inače koristi interni API `QgsCoordinateReferenceSystem::toGeographicCrs()` za transformaciju u geografski CRS povezan sa CRS-om karte. To je korisno, na primer, pri analizi drugih nebeskih tela.

Novi tip jedinica prilagođene projekcije podrazumevano koristi WGS84, a korisniku omogućava izbor bilo kog CRS-a za prikaz koordinata.

![image27](images/entries/7af6704f72373fec3c1e9c212366fd3d8cfa0218.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Korisnički fontovi i automatsko preuzimanje fontova sa slobodnim licencama
U dijalog podešavanja dodat je panel „Fontovi” sa sledećim mogućnostima:
- Korisnici mogu napraviti listu automatskih zamena fontova pri učitavanju projekata i stilova, radi bolje prenosivosti između operativnih sistema, na primer zamenom Arial-a fontom Helvetica.
- TTF i OTF fontovi mogu se smestiti u poddirektorijum „fonts” korisničkog profila i automatski se učitavaju pri pokretanju QGIS-a. Tako se mogu koristiti bez instalacije u operativni sistem, koja je često zabranjena u poslovnim okruženjima. Panel fontova prikazuje sve korisničke fontove i omogućava upravljanje njima i njihovo uklanjanje.
- Dostupan je API kojim drugi alati, poput dodataka i klijenata, mogu zadati dodatne direktorijume korisničkih fontova za pregled pri pokretanju QGIS-a.
- U određenim slučajevima podržano je automatsko preuzimanje nedostajućih fontova. Kada projekat, stil ili sloj vektorskih pločica zahteva nedostupan font, proverava se unapred definisana lista slobodno licenciranih fontova i URL-ova. Ako je moguće, font se preuzima u korisnički direktorijum, uz obaveštenje o licenci. Ovo ponašanje može se isključiti u panelu fontova.

![image28](images/entries/77e17395ccb70e466ad4c5a80675ad0ff8ec070e.gif)

Razvoj ove mogućnosti finansirao je Toitū Te Whenua Land Information New Zealand

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Претраживач
### Mogućnost: Otkrivanje relacija OGR slojeva i njihov prikaz u pregledaču
Svojstva projekta → Relacije → Otkrij relacije sada podržava OGR slojeve sa relacijama, poput GeoPackage-a preko proširenja povezanih tabela i ESRI FileGeodatabase baza.

Panel QGIS pregledača sada može prikazati detaljne informacije o relacijama ovih izvora podataka.

![image29](images/entries/11c3f493eff806b4eccbf9af27c96894ea3223a3.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izmenjen postupak izrade GeoPackage i ESRI File Geodatabase baza
Kontekstnom meniju direktorijuma u QGIS pregledaču dodata je radnja „Nova ESRI File Geodatabase”, a za GDB datoteke dostupna je nova radnja „vacuum” (zahteva GDAL 3.6+).

Izrada GeoPackage-a iz istog menija sada odmah pravi praznu GPKG datoteku, umesto prethodnog otvaranja dijaloga za tabelu koje je zahtevalo njenu izradu ili unos pomoćnih podataka.

<https://user-images.githubusercontent.com/1829991/178902332-0e112e73-0140-45b9-84bf-fc7875cb7b98.gif>

![image30](images/entries/7a0e8f73e24aa061244e30d6bf1b8154e5eebce4.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prevlačenje vektorskih slojeva u OGR baze koje nisu GPKG
QGIS sada dozvoljava prevlačenje vektorskih slojeva između OGR baza koje nisu u GPKG formatu, na primer prevlačenje sloja na GDB radi uvoza u geobazu.

![image31](images/entries/c1c17d31db79a4beaab864daf13257e6e7ed0ba0.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Upravljanje domenima polja za OGR izvore koji nisu GPKG
QGIS pregledač sada podržava naprednije funkcije OGR baza koje nisu GPKG: izradu i pregled domena polja i izradu tabela. Tako korisnik može upravljati domenima i dodavati tabele u postojeću ESRI FileGeodatabase bazu iz pregledača.

![image32](images/entries/cc1f815593c28352dffaad020061004db91f8ded.webp)

Razvoj ove mogućnosti finansirala je pokrajina Gelderland

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Dobavljači podataka
### Mogućnost: Zadavanje uloge sesije za PostgreSQL veze
Za PostgreSQL veze sada se može zadati `session_role`, korisnički identifikator aktivne SQL sesije. Provere ovlašćenja SQL komandi zatim se izvršavaju sa tom ulogom.

To je korisno kada nove objekte, poput tabela, pogleda i funkcija, treba automatski dati u vlasništvo grupi `session_role` i podeliti vlasništvo i prava sa svim članovima grupe `session_role`.

Zadata `session_role` mora biti uloga kojoj pripada korisnik tekuće sesije; superkorisnik može izabrati bilo koju ulogu.

Razvoj ove mogućnosti finansirao je [3liz](https://3liz.com/)

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
### Mogućnost: Automatsko dodavanje povezanih tabela iz GDAL skupova sa podacima o relacijama
Za GDAL formate sa ugrađenim informacijama o relacijama, QGIS pri dodavanju tabele otkriva relacije i odmah dodaje sve povezane tabele u projekat, ako već ne postoje. Pri tome automatski podešava i odgovarajuće QGIS relacije.

Ovo radi sa svim formatima koji podržavaju GDAL API relacija, uključujući:
- GeoPackage (preko proširenja povezanih tabela)
- ESRI FileGDB/ OpenFileGDB
- ESRI Personal Geodatabase
- SQLite/Spatialite formate.

Razvoj ove mogućnosti finansirao je Univerzitet u Upsali

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Filter podskupa za ArcGIS REST slojeve
Ovo može **znatno** poboljšati performanse velikih slojeva!

Razvoj ove mogućnosti finansirali su [Naturstyrelsen i Miljøstyrelsen, dansko Ministarstvo životne sredine](https://eng.naturstyrelsen.dk/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Preimenovanje polja preko apstraktnog dobavljača baze
Interfejsu `QgsAbstractDatabaseProviderConnection` dodata je podrška za preimenovanje polja, realizovana za OGR veze. Postojeća polja podržanih baza mogu se preimenovati iz QGIS pregledača.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Serversko izvršavanje binarnih prostornih operacija izraza preko WFS-a
QGIS je mogao izvršavati filtere izraza binarnih prostornih operacija na serveru kada je geometrija zadavana kao WKT ili GML. Ova promena pretvara geometriju iz statičke promenljive izraza u OGC filter. WFS URL zatim kombinuje granični pravougaonik, filter sloja i izraz filtera.

Zahtev za objekte unapred izračunava izraz da utvrdi može li se izvršiti na serveru, a zatim ga čuva u `QgsBackgroundCachedSharedData`, gde se pokreće novo preuzimanje.

Ako zahtev filtera nije čista binarna prostorna operacija, neće se izračunavati na serveru.

Razvoj ove mogućnosti finansirao je kanton Šafhauzen

Ovu mogućnost je razvio [signedav](https://github.com/signedav)
### Mogućnost: Uređivanje ArcGIS REST slojeva
QGIS sada podržava uređivanje slojeva ArcGIS servera objekata, poput onih na ArcGIS Online-u. Ako korisnik ima odgovarajuća prava, može koristiti izvorne QGIS alatke za uređivanje sloja. Podržane su sledeće operacije:
- Brisanje objekata
- Dodavanje novih objekata
- Zakrivljene geometrije, samo za poslovni ArcGIS server, jer [ArcGIS Online trenutno ne podržava krive](https://support.esri.com/en/technical-article/000014684)
- Izmena postojećih objekata
- Izmena atributa: izrada i brisanje polja i izrada indeksa atributa

Razvoj ove mogućnosti finansirali su [Naturstyrelsen i Miljøstyrelsen, dansko Ministarstvo životne sredine](https://eng.naturstyrelsen.dk/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Automatsko učitavanje rasterskih podslojeva iz stilova vektorskih pločica
Ako MapBox GL stil novog izvora vektorskih pločica sadrži rasterske podslojeve, pri učitavanju se i oni dodaju projektu sa pretvorenim stilovima.

Ispravlja <https://github.com/qgis/QGIS/issues/46593>

![Peek 2022-06-20 12-31](https://user-images.githubusercontent.com/1829991/174514930-77887a1d-4679-49a2-9ff0-7c360bc0fc01.gif)

Razvoj ove mogućnosti finansirao je Toitū Te Whenua Land Information New Zealand

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Pojedinačno dodavanje WMS slojeva
U prethodnim izdanjima izabrani WMS slojevi učitavani su kao jedan sloj projekta. Nova opciona potvrda omogućava učitavanje svakog izabranog WMS sloja kao zasebnog sloja projekta.

![image34](images/entries/2685710315d58fc03e1557e3381a41fdd8eb5a02.gif)

Razvoj ove mogućnosti finansirao je [Camptocamp](https://www.camptocamp.com/)

Ovu mogućnost je razvio [Ismail Sunni](https://github.com/ismailsunni)
### Mogućnost: Čuvanje projekata u Oracle bazi
QGIS sada podržava čuvanje projekata u Oracle bazama.

![image35](images/entries/6a575714dfc905211f3518a4f5f3803c32e8afa9.webp)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## QGIS Server
### Mogućnost: Promenljiva podešavanja QGIS_SERVER_ALLOWED_EXTRA_SQL_TOKENS
Ova mogućnost omogućava zadavanje dodatnih tokena za WMS FILTER definiciju. Sadašnja lista prihvaćenih tokena prilično je mala, a ovo podešavanje administratorima omogućava njeno jednostavno proširivanje.

Razvoj ove mogućnosti finansirao je Zweckverband Grevesmühlen

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Otvaranje slojeva samo za čitanje na QGIS Server-u
Nova promenljiva okruženja `QGIS_SERVER_FORCE_READONLY_LAYERS` primorava QGIS Server da slojeve otvara samo za čitanje.

To uključuje promene API-ja za podešavanje režima samo za čitanje pri izradi dobavljača podataka, strukture projekta i svojstava sloja.

Razvoj ove mogućnosti finansirao je [Ifremer](https://wwz.ifremer.fr/)

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
## Додаци
### Mogućnost: Promene automatskog ažuriranja dodataka
Staro podešavanje `app/plugin_installer/checkOnStart` premešteno je na novi ključ `plugins/automatically-check-for-updates`, sa podrazumevano uključenom automatskom proverom.

Time svi postojeći korisnici prelaze na proveru ažuriranja dodataka pri pokretanju, najviše jednom u tri dana.

Cilj je bolje iskustvo QGIS-a: blagovremeno obaveštavanje svih korisnika o ažuriranju dodataka povećava verovatnoću da SVI preuzmu nove verzije i njihove ispravke grešaka.

**Poslovni korisnici koji su prilagodili ovo podešavanje moraće da izmene skripte prema novom ključu.**

Opcija broja dana između provera pri pokretanju uklonjena je i period je fiksiran na tri dana.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Mogućnosti programiranja
### Mogućnost: Vremenske funkcije karata u QGIS Quick-u
Nova realizacija omogućava prikazu i podešavanjima karte u [QGIS Quick-u](https://api.qgis.org/api/qgsquick.html) rad sa vremenskim funkcijama.

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Parametar komandne linije py-args
Pri pokretanju QGIS-a iz komandne linije sa parametrom `--code`, novi `--py-args` omogućava prosleđivanje argumenata Python interpreteru.

Argumenti između `--py-args` i `--` prosleđuju se Python interpreteru, a QGIS ih zanemaruje; na primer, u sledećoj komandi:

    qgis --code /home/user/example.py --py-args --specialScriptArguments "arg1" 'arg2' -- layer1 layer2
    
Skripta `example.py` dobija `--specialScriptArguments`, `arg1` i `arg2` kao sistemske argumente Python interpretera, dok QGIS normalno obrađuje `layer1` i `layer2` i učitava ih kao slojeve karte

Razvoj ove mogućnosti finansirao je Landesamt für Vermessung und Geoinformation Vorarlberg

Ovu mogućnost je razvio [Damiano Lombardi](https://github.com/domi4484)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| GetPrint zahtev šablona atlasa ne poštuje razmere projekta | [#49900](https://github.com/qgis/QGIS/issues/49900) | [PR #50199](https://github.com/qgis/QGIS/pull/50199) | [PR #50214](https://github.com/qgis/QGIS/pull/50214) |
| Celobrojni unosi tabele atributa ne prikazuju se zbog veličine prozora | [#50181](https://github.com/qgis/QGIS/issues/50181) | [PR #50201](https://github.com/qgis/QGIS/pull/50201) | Ne preporučuje se |
| Mešanje naziva polja name/displayName u zahtevima i odgovorima WFS3 kolekcija | [#49399](https://github.com/qgis/QGIS/issues/49399) | [PR #50203](https://github.com/qgis/QGIS/pull/50203) | Ne preporučuje se |
| QGIS Server WMS GetFeatureInfo ne izračunava izraz represent_value u oblačiću karte | [#30719](https://github.com/qgis/QGIS/issues/30719) | [PR #50216](https://github.com/qgis/QGIS/pull/50216) | [PR #50223](https://github.com/qgis/QGIS/pull/50223) |
| Opcija „izračunaj podrazumevanu vrednost kod dobavljača” blokira unos u tabelu šeme sa automatskim uvećavanjem | [#50168](https://github.com/qgis/QGIS/issues/50168) | [PR #50230](https://github.com/qgis/QGIS/pull/50230) | [PR #50333](https://github.com/qgis/QGIS/pull/50333) |
| QGIS ne odgovara pri unosu veličine stranice kroz polja prilagođene širine ili visine | [#50104](https://github.com/qgis/QGIS/issues/50104) | Nije moguće reprodukovati |  |
| Opcija „Dodaj direktorijum…” najpre unosi datoteke iz prethodno izabranog direktorijuma, pa tek zatim iz ispravnog | [#50055](https://github.com/qgis/QGIS/issues/50055) | [PR #50232](https://github.com/qgis/QGIS/pull/50232) | [PR #50241](https://github.com/qgis/QGIS/pull/50241) |
| Panel stila sloja i panel slojeva ne prikazuju ista podešavanja vidljivosti stila sloja | [#49998](https://github.com/qgis/QGIS/issues/49998) | Nije moguće reprodukovati |  |
| Pad pri otvaranju dijaloga opcija posle promene regionalnih podešavanja | [#50239](https://github.com/qgis/QGIS/issues/50239)9 | [PR #50263](https://github.com/qgis/QGIS/pull/50263) | Nije potrebno |
| Neprijavljena API greška MSSQL veza | Neprijavljeno | [PR #50194](https://github.com/qgis/QGIS/pull/50194) | [PR #50454](https://github.com/qgis/QGIS/pull/50454) |
| Alatke za identifikaciju i izbor ne rade sa slojevima upita zasnovanih na geometriji | [#50242](https://github.com/qgis/QGIS/issues/50242) | Nije moguće reprodukovati |  |
| Problem pri ponovnom učitavanju SLD datoteke u QGIS-u | [#50152](https://github.com/qgis/QGIS/issues/50152) | [PR #50266](https://github.com/qgis/QGIS/pull/50266) | Na čekanju |
| Neprijavljena beskrajna petlja algoritma splitwithlines | Neprijavljeno | [PR #50279](https://github.com/qgis/QGIS/pull/50279) | Ne preporučuje se |
| Algoritam obrade „Podeli linijama” ne deli poligon | [#50227](https://github.com/qgis/QGIS/issues/50227) | Nije greška |  |
| Izraz ne deli tekst na više redova | [#49666](https://github.com/qgis/QGIS/issues/49666) | [PR #50295](https://github.com/qgis/QGIS/pull/50295) | [PR #50455](https://github.com/qgis/QGIS/pull/50455) |
| Problem pri izvozu složenog SLD-a | [#42348](https://github.com/qgis/QGIS/issues/42348) | [PR #50342](https://github.com/qgis/QGIS/pull/50342) | [PR #50354](https://github.com/qgis/QGIS/pull/50354) |
| Pogrešno tumačenje neprozirnosti SLD boje | [#44657](https://github.com/qgis/QGIS/issues/44657) | Nije greška |  |
| Pogrešna veličina oznake pri SLD izvozu i uvozu | [#35561](https://github.com/qgis/QGIS/issues/35561) | [PR #50347](https://github.com/qgis/QGIS/pull/50347) | Nije potrebno |
| SLD izvoz ne uključuje fill-opacity | [#33376](https://github.com/qgis/QGIS/issues/33376) | [PR #50349](https://github.com/qgis/QGIS/pull/50349) | [PR #50436](https://github.com/qgis/QGIS/pull/50436) |
| SpatiaLite — dodati objekat nestaje, a dijalog atributa ne prikazuje obavezna polja | [#50523](https://github.com/qgis/QGIS/issues/50523) | [PR #50573](https://github.com/qgis/QGIS/pull/50573) | Na čekanju |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Pri GML uvozu nedostaje jedan objekat bez geometrije | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Nije odgovarajuće |
| WFS/QgsOapifProvider ne uzima u obzir pageSize iz dijaloga | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Nije potrebno |
| \[WFS\] Sloj se pogrešno dodaje kao kolekcija mešanih geometrija | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: nedostaje prefiks prostora imena na elementima geometrije i atributa u FILTER-u WFS GetFeature zahteva | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Obrada\] Ispravka greške u nazivu parametra uglađivanja gdal_grid algoritama | Neprijavljeno | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| WFS klijent prikazuje pogrešan CRS | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| QGIS ne radi ispravno sa WFS-om 2.0.0 i OGC HTTP URI stilom srsName (npr. <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [PR #50281](https://github.com/qgis/QGIS/pull/50281) | [PR #50386](https://github.com/qgis/QGIS/pull/50386) |
| QGIS zanemaruje polje nasleđeno iz nadređenog tipa objekta u WFS 2.0 servisima | [#42660](https://github.com/qgis/QGIS/issues/42660) | [PR #50300](https://github.com/qgis/QGIS/pull/50300) | Nije odgovarajuće |
| Učitavanje i prikaz CADRG/NITF podataka sporiji su nego ranije | [#49439](https://github.com/qgis/QGIS/issues/49439) | [PR #50302](https://github.com/qgis/QGIS/pull/50302) | [PR #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: mala ispravka radi izbegavanja upozorenja u novijim verzijama GDAL-a | Neprijavljeno | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Nije potrebno |
| QGIS 3.24.1 (Windows) uništava moj VRT rasterski mozaik | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328)Naslov greške |
| \-- | \-- | \-- | \-- |
| Pri GML uvozu nedostaje jedan objekat bez geometrije | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Nije odgovarajuće |
| WFS/QgsOapifProvider ne uzima u obzir pageSize iz dijaloga | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Nije potrebno |
| \[WFS\] Sloj se pogrešno dodaje kao kolekcija mešanih geometrija | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: nedostaje prefiks prostora imena na elementima geometrije i atributa u FILTER-u WFS GetFeature zahteva | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Obrada\] Ispravka greške u nazivu parametra uglađivanja gdal_grid algoritama | Neprijavljeno | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| WFS klijent prikazuje pogrešan CRS | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| QGIS ne radi ispravno sa WFS-om 2.0.0 i OGC HTTP URI stilom srsName (npr. <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [PR #50281](https://github.com/qgis/QGIS/pull/50281) | [PR #50386](https://github.com/qgis/QGIS/pull/50386) |
| QGIS zanemaruje polje nasleđeno iz nadređenog tipa objekta u WFS 2.0 servisima | [#42660](https://github.com/qgis/QGIS/issues/42660) | [PR #50300](https://github.com/qgis/QGIS/pull/50300) | Nije odgovarajuće |
| Učitavanje i prikaz CADRG/NITF podataka sporiji su nego ranije | [#49439](https://github.com/qgis/QGIS/issues/49439) | [PR #50302](https://github.com/qgis/QGIS/pull/50302) | [PR #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: mala ispravka radi izbegavanja upozorenja u novijim verzijama GDAL-a | Neprijavljeno | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Nije potrebno |
| QGIS 3.24.1 (Windows) uništava moj VRT rasterski mozaik | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS ne preuzima sekvencu iz PostGIS-a u verziji 3.26 | [#49463](https://github.com/qgis/QGIS/issues/49463) | [PR #50247](https://github.com/qgis/QGIS/pull/50247) | nije potrebno prenošenje ispravke u stariju granu |
| SVG se ne iscrtava za simbol SVG markera | [#50208](https://github.com/qgis/QGIS/issues/50208) | Ne može se ispraviti, problem u Qt-u |  |
| Ako je uključena opcija procenjenih metapodataka, brojanje objekata tabela/PostGIS-a ne radi | [#46790](https://github.com/qgis/QGIS/issues/46790) | [PR #50256](https://github.com/qgis/QGIS/pull/50256) | [PR #50425](https://github.com/qgis/QGIS/pull/50425) |
| Promenljivi izvor rasterske slike u rasporedu ne radi | [#47981](https://github.com/qgis/QGIS/issues/47981) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Okvir slike u rasporedu za štampu vraća se na SVG | [#38031](https://github.com/qgis/QGIS/issues/38031) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Slika rasporeda ne može da se promeni iz SVG u rastersku | [#37804](https://github.com/qgis/QGIS/issues/37804) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| QgsOptionsPageWidget — helpKey i helpSearchPath ne rade | [#49421](https://github.com/qgis/QGIS/issues/49421) | [PR #50282](https://github.com/qgis/QGIS/pull/50282) | [PR #50330](https://github.com/qgis/QGIS/pull/50330) |
| Zamrzavanje pri otvaranju WFS tabele atributa sa HTTPS servera sa SSL izuzetkom | [#42615](https://github.com/qgis/QGIS/issues/42615) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | bez prenošenja u stariju granu |
| Novosti se ne učitavaju pri korišćenju MSI instalacionog paketa | [#49097](https://github.com/qgis/QGIS/issues/49097) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | bez prenošenja u stariju granu |
| .ci/run_tests.sh: test_core_networkaccessmanager (istek vremena) | [#50234](https://github.com/qgis/QGIS/issues/50234) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) |  |
| SVG simbol u novijim verzijama QGIS-a (proverene 3.22.7/8/10) veoma usporava softver, za razliku od verzije 3.4. | [#49818](https://github.com/qgis/QGIS/issues/49818) | Povratna informacija, nije sigurno da je greška |  |
| Prazan padajući meni opcija na kartici dnevnika upita | [#50403](https://github.com/qgis/QGIS/issues/50403) | [PR #50527](https://github.com/qgis/QGIS/pull/50527) | bez prenošenja u stariju granu |
| Izgradnja ne uspeva sa WITH_POSTGRESQL=OFF | [#50075](https://github.com/qgis/QGIS/issues/50075) | Povratne informacije |  |
| Izgradnja ne uspeva sa WITH_GSL=OFF | [#50076](https://github.com/qgis/QGIS/issues/50076) | [PR #50555](https://github.com/qgis/QGIS/pull/50555) |  |
| Razvojna verzija QGIS-a izvozi van granica rasporeda | [#48624](https://github.com/qgis/QGIS/issues/48624) | Ne može se ispraviti, problem u Qt-u |  |
| Sadržaj rasporeda preliva se preko ivice prozora karte | [#49638](https://github.com/qgis/QGIS/issues/49638) | Ne može se ispraviti, problem u Qt-u |  |
| Zamrzavanje kada se virtuelno polje zasnovano na \$area koristi kao parametar funkcije sum | [#49589](https://github.com/qgis/QGIS/issues/49589) | [PR #50533](https://github.com/qgis/QGIS/pull/50533) | [PR #50565](https://github.com/qgis/QGIS/pull/50565) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Paul Blottiere
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server WFS 1.1.0 GetFeature odgovor — svojstva sa xsi:nil=\"true\" | [#45243](https://github.com/qgis/QGIS/issues/45243) | [PR #50495](https://github.com/qgis/QGIS/pull/50495) |  |
| Oznake ne mogu da se pomeraju | [#47542](https://github.com/qgis/QGIS/issues/47542) | Nije moguće reprodukovati |  |
| Pomoćno skladište i uklonjeni slojevi | [#44667](https://github.com/qgis/QGIS/issues/44667) | [PR #50479](https://github.com/qgis/QGIS/pull/50479) | Ne preporučuje se |
| Parametar OPACITIES ne obrađuje se za sloj vektorskih pločica u GetMap/GetPrint | [#50364](https://github.com/qgis/QGIS/issues/50364) | [PR #50374](https://github.com/qgis/QGIS/pull/50374) | [PR #50539](https://github.com/qgis/QGIS/pull/50539) |
| Ispravka poruka dnevnika kada greška zadatka nije povezana sa određenim slojem | Neprijavljeno | [PR #50372](https://github.com/qgis/QGIS/pull/50372) | Nije potrebno |
| Oznake: definisanje opcije „Prikaži oznaku” podacima uvek traži pomoćno skladište | [#47993](https://github.com/qgis/QGIS/issues/47993) | [PR #50496](https://github.com/qgis/QGIS/pull/50496) | [PR #50538](https://github.com/qgis/QGIS/pull/50538) |
| Polja rotacije ili pomeraja simbola iz pomoćnog skladišta podrazumevano su vidljiva, a polja oznaka nisu | [#28548](https://github.com/qgis/QGIS/issues/28548) | [PR #50498](https://github.com/qgis/QGIS/pull/50498) |  |
| Unapređenje izbora pregleda PostGIS rastera | Neprijavljeno | [PR #50554](https://github.com/qgis/QGIS/pull/50554) | [PR #50575](https://github.com/qgis/QGIS/pull/50575) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Paul Blottiere](https://hytech-imaging.fr/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Pad osnovnog dodatka za rad bez mreže pri pretvaranju sloja sa praznim poligonom u projekat bez mreže | [#50466](https://github.com/qgis/QGIS/issues/50466) | [PR #50577](https://github.com/qgis/QGIS/pull/50577) |  |
| Čišćenje privremene putanje podešavanja Python testova na zahtev | [#48884](https://github.com/qgis/QGIS/issues/48884) | [PR #50608](https://github.com/qgis/QGIS/pull/50608) |  |
| Uključivanje naziva tipa u poruku o nepodržanim QField proverama | Neprijavljeno | [PR #50589](https://github.com/qgis/QGIS/pull/50589) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Sandro Santilli (strk)](https://strk.kbt.io/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ispravka regresije proračuna preloma kolona u legendama | [#42672](https://github.com/qgis/QGIS/issues/42672) | [PR #50597](https://github.com/qgis/QGIS/pull/50597) | Nije pogodno — previše rizično |
| Ispravka neuspešnog praćenja kada se CRS sloja razlikuje od CRS-a karte | [#49247](https://github.com/qgis/QGIS/issues/49247) | [PR #50612](https://github.com/qgis/QGIS/pull/50612) | Nije potrebno |
| Prikaz samo dostupnih CRS-ova u vidžetu za izbor WMS sloja | [#45918](https://github.com/qgis/QGIS/issues/45918) | [PR #50572](https://github.com/qgis/QGIS/pull/50572) | Nije potrebno |
| Ispravka algoritama preklapanja koji vraćaju višetačkaste geometrije u jednotačkasti izlazni sloj, što izaziva greške pri unosu | [#49456](https://github.com/qgis/QGIS/issues/49456) | [PR #50567](https://github.com/qgis/QGIS/pull/50567) | [PR #50641](https://github.com/qgis/QGIS/pull/50641) |
| Ispravka nedostajućih informacija u izveštajima o padu na Windows-u | [#50472](https://github.com/qgis/QGIS/issues/50472) | [PR #50595](https://github.com/qgis/QGIS/pull/50595) | Nije potrebno |
| Ispravka regresije zbog koje se dijalozi tabela atributa ne otvaraju kao zasebni prozori sa sopstvenim stavkama na traci zadataka | [#49286](https://github.com/qgis/QGIS/issues/49286) | [PR #50594](https://github.com/qgis/QGIS/pull/50594) | Nije potrebno |
| \[georeferencer\] Ispravka zanemarenih opcija kada je uključeno „napravi samo world datoteku” | [#49331](https://github.com/qgis/QGIS/issues/49331) | [PR #50566](https://github.com/qgis/QGIS/pull/50566) | Nije potrebno |
| Ispravne oznake x/y vrednosti u alatki za identifikaciju kada je redosled koordinatnih osa projekta y/x | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Nije potrebno |
| Trenutno ažuriranje koordinata na statusnoj traci pri promeni povezanih podešavanja i usklađivanje oblačića pomoći sa stvarno prikazanim vrednostima | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Nije potrebno |
| Ispravka iscrtavanja linijskih nizova sa nan vrednostima z | [#50510](https://github.com/qgis/QGIS/issues/50510) | [PR #50549](https://github.com/qgis/QGIS/pull/50549) | Nije potrebno |
| Ispravka logike brisanja istorije Python konzole | Nije prijavljeno | [PR #50504](https://github.com/qgis/QGIS/pull/50504) | [PR #50515](https://github.com/qgis/QGIS/pull/50515) |
| Ispravka QgsFileWidget koji ne aktivira ponovo svoj prozor posle izbora datoteke ili direktorijuma dugmetom za pregled na Mac-u | Nije prijavljeno | [PR #50501](https://github.com/qgis/QGIS/pull/50501) | [PR #50502](https://github.com/qgis/QGIS/pull/50502) |
| Ispravka nedostajućeg sklapanja koda u uređivačima jezika koji nisu Python | Nije prijavljeno | [PR #50492](https://github.com/qgis/QGIS/pull/50492) |  |
| Ispravka curenja memorije pri korišćenju biblioteke geometrija GEOS | Nije prijavljeno | [PR #50379](https://github.com/qgis/QGIS/pull/50379) |  |
| Ispravka iscrtavača izohipsi rastera koji zanemaruje neprozirnost | [#41663](https://github.com/qgis/QGIS/issues/41663) | [PR #50382](https://github.com/qgis/QGIS/pull/50382) | Nije pogodno — previše rizično |
| Ispravka skraćivanja liste skorašnjih projekata koje uklanja previše stavki i izaziva upozorenje | Nije prijavljeno | [PR #50394](https://github.com/qgis/QGIS/pull/50394) | [PR #50397](https://github.com/qgis/QGIS/pull/50397) |
| Ispravka skrivenog efekta vrtoglavice | [#50345](https://github.com/qgis/QGIS/issues/50345) | [PR #50380](https://github.com/qgis/QGIS/pull/50380) | Nije potrebno |
| Ispravka ispune tačkastim obrascem koja ponekad zanemaruje neprozirnost simbola | [#48031](https://github.com/qgis/QGIS/issues/48031) | [PR #50384](https://github.com/qgis/QGIS/pull/50384) | Nije pogodno — previše rizično |
| Ispravka neispravne SVG putanje koja izaziva Qt upozorenja pri iscrtavanju | Nije prijavljeno | [PR #50383](https://github.com/qgis/QGIS/pull/50383) |  |
| Korišćenje ispravnog konteksta izraza pri generisanju ikonica pregleda simbola | [#49106](https://github.com/qgis/QGIS/issues/49106) | [PR #50393](https://github.com/qgis/QGIS/pull/50393) | Nije pogodno — previše rizično |
| \[spatialite\] Ispravka oštećenih podrazumevanih atributa pri učitavanju polja pomoću gaiaVectorLayer | Prijavljeno privatno | [PR #50360](https://github.com/qgis/QGIS/pull/50360) | [PR #50361](https://github.com/qgis/QGIS/pull/50361) |
| Ispravka rada sa vektorskim pločicama kada nivo zumiranja 0 nije dostupan | [#47934](https://github.com/qgis/QGIS/issues/47934) | [PR #50337](https://github.com/qgis/QGIS/pull/50337) | Nije potrebno |
| Ispravka prevlačenja datoteka u prozor georeferencera | [#49175](https://github.com/qgis/QGIS/issues/49175) | [PR #50338](https://github.com/qgis/QGIS/pull/50338) | Nije potrebno |
| Ne obrađivati vrednosti osnovnog tipa parametra kao slojeve karte u metodama QgsProcessingParameterDefinition::valueAs\* | [#48598](https://github.com/qgis/QGIS/issues/48598) | [PR #50327](https://github.com/qgis/QGIS/pull/50327) | Nije potrebno |
| Izbegavanje suvišnog izračunavanja obuhvata vidljivih slojeva u preglednom prikazu | Nije prijavljeno | [PR #50329](https://github.com/qgis/QGIS/pull/50329) | [PR #50336](https://github.com/qgis/QGIS/pull/50336) |
| Prikaz standardne kartice iscrtavanja u svojstvima oblaka tačaka i dodavanje nedostajućeg vidžeta raspona razmera u svojstva mrežnog sloja | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Nije pogodno |
| Prikaz standardne kartice iscrtavanja u svojstvima oblaka tačaka i dodavanje nedostajućeg vidžeta raspona razmera u svojstva mrežnog sloja | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Nije pogodno |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ispravka alatke „Dodaj prsten” koja ne uzima u obzir sve preklopljene objekte | [#23113](https://github.com/qgis/QGIS/issues/23113) | [#50447](https://github.com/qgis/QGIS/pull/50447) | Nije pogodno — dodaje nove metode |
| Ispravka pretvaranja wkbType iz OGR 25D tipa | [#50218](https://github.com/qgis/QGIS/issues/50218) | [#50233](https://github.com/qgis/QGIS/pull/50233) | [#50251](https://github.com/qgis/QGIS/pull/50251) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://oslandia.com/)

{{<content-end >}}
