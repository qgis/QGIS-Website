---
HasBanner: false
draft: false
releaseDate: '2018-10-26'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.4
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.4{#changelog34 }
![image0](images/entries/splash34vs.webp)

Datum izdanja: 2018-10-26

Prvo izdanje sa dugoročnom podrškom (LTR) za QGIS 3. QGIS 3.4 je upravo objavljen. Posle pet stabilizacionih izdanja (3.4.5), u februaru 2019. zameniće prethodni LTR u repozitorijumima paketa (pogledajte [raspored izdanja]({{< ref "resources/roadmap#release-schedule" >}})). Ovo je ogroman korak napred za projekat — naše prvo izdanje sa dugoročnom podrškom zasnovano na platformi 3.x. Za korisnike koji prelaze sa verzije 2.18 LTR, ovo novo LTR izdanje donosi ogroman broj novih mogućnosti i važnih izmena. Imajte u vidu da dodaci za 3.x nisu kompatibilni sa dodacima za 2.x, pa pažljivo proverite koje dodatke koristite i, ako možete, pomozite u prenošenju starih dodataka na novu platformu. Ako još niste, pogledajte preglede izmena za [verziju 3.0](../visualchangelog30) i [verziju 3.2](../visualchangelog32) da biste sagledali pun obim izmena u izdanju 3.4.

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora koji su projektu dali veće ili manje finansijske priloge dostupna je na našoj [listi donatora]({{< ref "/funding/donate/donors.md" >}}). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za članove koji pružaju podršku]({{< ref "/funding/membership.md" >}}). Podrškom QGIS-u pomažete finansiranje naših polugodišnjih sastanaka programera, održavanje projektne infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih podržavalaca navedena je ispod — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

![image1](images/projects/750d7d9b7e9dbd498202c4b1288a0cbceb1cd65b.png)

{{<table-of-contents >}}
## Опште
### Mogućnost: Flatpak
QGIS je sada dostupan kao Flatpak aplikacija na [Flathub-u](https://flathub.org/apps/search/qgis). Flatpak (ranije xdg-app) je alat za distribuciju softvera, upravljanje paketima i virtuelizaciju aplikacija na Linux računarima. Omogućava instaliranje različitih verzija QGIS-a na Linux-u bez ponovnog kompajliranja ili korišćenja Docker-a. Paket je potpun i uključuje sve biblioteke, a koristi sopstvene lokacije korisničkog profila. Zato će vam za rad sa Flatpak-om trebati malo prostora na disku i nove navike, ali je sjajan!

[![image28](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)

Razvoj ove mogućnosti finansirao je [Aleix Pol](https://github.com/aleixpol)

Ovu mogućnost je razvio [Aleix Pol](https://github.com/aleixpol)
### Mogućnost: Ugrađivanje SVG fajlova u projekte i simbole
SVG slike za simboliku, oznake i druge namene mogu se neposredno ugraditi u fajl projekta (ili QML stil, ili QPT šablon za štampu!) kodiranjem SVG-a kao standardnog base64 teksta.

Pored toga, ugrađeni fajlovi mogu se izdvojiti iz projekata i simbola i sačuvati na disku kao SVG fajlovi.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://smec.com)

Ovu mogućnost razvio je [Nyall Dawson](https://north-road.com)
### Mogućnost: Ubrzanje zasnovano na OpenCL-u
Razvoj ove mogućnosti finansirao je [QGIS.org](https://qgis.org)

Ovu mogućnost je razvio [Alessandro Pasotti](https://qgis.org)
## Izrazi
### Mogućnost: Nove funkcije i promenljive izraza
U QGIS 3.4 dodato je mnogo novih funkcija izraza. Među njima su brojne praktične funkcije za rad sa objektima nizova i mapa (rečnika) i njihovu obradu.
- **json_to_map**: pretvara tekstualnu vrednost kodiranu kao JSON u objekat tipa mapa (rečnik)
- **map_to_json**: pretvara objekat tipa mapa (rečnik) u tekstualnu vrednost kodiranu kao JSON
- **hstore_to_map**: pretvara hstore vrednost u objekat tipa mapa (rečnik)
- **map_to_hstore**: pretvara objekat tipa mapa (rečnik) u hstore vrednost
- **array_foreach** : prolazi kroz niz i izvršava izraz za svaku njegovu stavku, vraćajući novi niz koji sadrži sve izračunate vrednosti
- **array_filter** : filtrira niz na osnovu izraza
- **raster_value**: vraća vrednost uzorkovanu iz rasterskog sloja na zadatoj tački
- **to_dms**: pretvara brojčanu vrednost u tekst formatiran kao stepeni, minuti i sekunde
- **to_dm**: pretvara brojčanu vrednost u tekst formatiran kao stepeni i minuti
- **line_substring**: vraća deo geometrije linije (ili krive) koji se nalazi između zadatog početnog i završnog rastojanja, merenog od početka linije. Z i M vrednosti linearno se interpoliraju iz postojećih vrednosti.
- **generate_series(start,stop,step)**: pravi niz koji sadrži sekvencu brojeva.

Pored toga, za upotrebu u QGIS izrazima dostupne su i neke nove promenljive:
- **\@canvas_cursor_point**: sadrži tačkastu vrednost koja predstavlja trenutni položaj pokazivača miša u glavnom prikazu karte
- **\@map_layers**: sadrži niz svih slojeva vidljivih na karti
- **\@map_layer_ids**: sadrži niz identifikatora svih slojeva vidljivih na karti

[![image2](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)

Ovu mogućnost su razvili [Etienne Trimaille, Matteo Ghetta, Matthias Kuhn, Mathieu Pellerin, Nyall Dawson](https://qgis.org)
### Mogućnost: Dovršavanje koda u uređivaču izraza
Automatsko dovršavanje koda u uređivaču izraza.
- Promenljive, imena funkcija i imena polja predlažu se i automatski umeću pri pisanju izraza
- Parametri funkcija prikazuju se tokom njihovog popunjavanja

[![image3](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)

Razvoj ove mogućnosti finansirao je [OPENGIS.ch](https://www.opengis.ch/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch/)
## Алати карте
### Mogućnost: Identifikovanje ili izbor objekata na osnovu postojećeg poligona
Često je korisno izabrati ili identifikovati objekte koje pokriva postojeći poligon. Za to postoje alatke „Izaberi objekte poligonom” i „Identifikuj objekte poligonom”, ali je ranije bilo potrebno ručno pratiti željeni poligon. Ova nova mogućnost omogućava desni klik na kartu i izbor postojećeg poligonskog objekta na tom mestu iz iskačućeg menija. Taj poligon se zatim koristi za izbor ili identifikaciju.

[![image4](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)

Razvoj ove mogućnosti finansirao je Leicestershire County Council

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Korisnički interfejs
### Mogućnost: Automatski izbor izvezenih fajlova u upravljaču fajlovima
Kada stavka trake poruka sadrži vezu ka napravljenom fajlu (npr. posle izvoza rasporeda ili sloja karte), veza sada neposredno otvara fasciklu tog fajla u sistemskom pregledaču fajlova I unapred bira napravljeni fajl. Ovo je veoma praktična prečica koja ubrzava rad sa fajlovima posle izvoza iz QGIS-a!

[![image5](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Nova opcija „Otvori direktorijum” za nedostupne projekte na početnoj stranici
Ova nova opcija kontekstnog menija na desni klik za nedostupne stavke početne stranice omogućava otvaranje najbliže postojeće putanje izvornoj lokaciji projekta u upravljaču fajlovima. Time bi trebalo da olakša pronalaženje nestalih, premeštenih ili preimenovanih projekata.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Lakši rad sa privremenim radnim slojevima
Privremeni radni slojevi u QGIS-u mogu biti veoma korisni kada je potreban sloj za jednokratnu upotrebu, na primer pri pripremi podataka u više koraka. Međutim, mogu predstavljati zamku za neupućene korisnike koji ne znaju da će se sadržaj sloja trajno izgubiti pri zatvaranju trenutnog QGIS projekta. Zato je dodata nova ikona pokazatelja uz svaki privremeni radni sloj u stablu slojeva, tako da je odmah jasno koji su slojevi samo privremeni.

Mnogo je jednostavnije i pretvaranje ovih privremenih slojeva u trajne formate na disku. Možete kliknuti na novu ikonu pokazatelja ili izabrati „Učini trajnim” iz kontekstnog menija sloja. QGIS zatim traži lokaciju za čuvanje privremenog sloja i zamenjuje ga na mestu, zadržavajući isti identifikator sloja, stil, postavke obrazaca i drugo.

[![image6](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Poboljšanja upravljača zadacima
Vidžet QGIS upravljača zadacima, prikazan na statusnoj traci tokom izvršavanja pozadinskog zadatka, sada prikazuje procenjeno preostalo vreme i vreme završetka dugotrajnih pozadinskih zadataka. Procena vremena završetka izračunava se jednostavnom linearnom interpolacijom na osnovu proteklog vremena i trenutnog napretka. Korisnici tako mogu znati da li pre završetka dugotrajne obrade imaju vremena samo za instant kafu u kancelarijskoj kuhinji ili i za šetnju do obližnjeg kafića...

Pored toga, QGIS 3.4 koristi standardne mehanizme operativnog sistema za prikaz napretka na više platformi i u više prilika. Neki dugotrajni zadaci koji se ne izvršavaju u pozadini, poput izvoza atlasa, sada prikazuju napredak pomoću sistemskog mehanizma i daju korisna obaveštenja o završetku.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Hiperveze ka lokalnim vektorskim i rasterskim skupovima podataka u panelu informacija
Za lokalne vektorske i rasterske skupove podataka kartica Informacije u dijalogu svojstava sloja sada sadrži hiperveze ka putanji izvornog fajla. Klikom na hipervezu otvara se sistemski pregledač fajlova i automatski označava skup podataka.

[![image7](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)

Razvoj ove mogućnosti finansirao je [iMhere Asia](https://www.imhere-asia.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.imhere-asia.com/)
### Mogućnost: Poboljšanja upravljača stilovima
Dijalog QGIS upravljača stilovima, koji omogućava podešavanje i upravljanje sopstvenim bibliotekama simbola i preliva boja, sada se otvara nemodalno. Zato se može koristiti zajedno sa glavnim prozorom QGIS-a, kao dijalog upravljača rasporedima i prozori dizajnera rasporeda za štampu.

Poboljšan je i pregled simbola u usidrenom panelu Stilizovanje sloja, dodavanjem prebacivanja između prikaza velikih ikona i detaljne liste simbola. Prelazak pokazivača preko simbola i boja sada prikazuje njihov veliki pregled. Na kraju, liste simbola bolje su prilagođene visokom DPI-ju.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Doteran interfejs i rad panela pregledača
Za ovo izdanje mnogo je urađeno na poboljšanju korisničkog interfejsa i rada panela pregledača, uključujući HiDPI ispravke, poboljšanja komprimovanih vektorskih i rasterskih skupova podataka i osvežen skup ikona.

Dodate su i nove mogućnosti, uključujući pravljenje novog direktorijuma neposredno iz kontekstnog menija pregledača. Pregledač sada prikazuje i potpuniji skup opcija za veze sa SQL Server-om, usklađen sa opcijama koje su već postojale za druge veze sa bazama podataka.

[![image8](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)

Ovu mogućnost su razvili Mathieu Pellerin (iMHere Asia), Nyall Dawson (North Road)
### Mogućnost: QML vidžet za grafikone i crteže
U QGIS 3.4 dodat je novi tip vidžeta obrasca vektorskog sloja za prikaz vizuelno privlačnih i interaktivnih elemenata, poput grafikona ili tehničkih crteža, na obrascu atributa. Vidžet ima prilagodljiva podešavanja, uključujući primere šablona i podršku za izraze.

[![image9](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)

Razvoj ove mogućnosti finansirao je [QGIS Project](https://qgis.org/)

Ovu mogućnost su razvili [David Signer i Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Симбологија
### Mogućnost: Stilizovanje sloja mreže
- Dodavanje skupova podataka sloju mreže iz panela svojstava
- Panel informacija i izvora u panelu svojstava
- Izbor aktivnog skupa podataka (panel svojstava ili stilizovanja)
- Stilizovanje kontura/skalarnih vrednosti (panel svojstava ili stilizovanja)
- Stilizovanje okvira mreže (panel svojstava ili stilizovanja)
- Stilizovanje vektorskih strelica (panel svojstava ili stilizovanja)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)
### Mogućnost: Simetrična klasifikacija u iscrtavaču sa gradacijom
Razvoj ove mogućnosti finansirao je <https://github.com/pierreloicq>

Ovu mogućnost je razvio <https://github.com/pierreloicq>
### Mogućnost: Delimični izvoz i uvoz QML-a
Pri izvozu i uvozu stilova u `.qml` fajlove i iz njih sada se može izabrati podskup odeljaka. To omogućava čuvanje i vraćanje delova podešavanja sloja uz izostavljanje ostalih. Na primer, može se izvesti samo simbolika sloja, pa pri uvozu tog QML stila u sloj postojeća podešavanja obrazaca, vidžeta i drugih svojstava ostaju nepromenjena. Pojedinačnim odeljcima stila može se rukovati i pri kopiranju i nalepljivanju.

[![image10](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)

Razvoj ove mogućnosti finansirao je [qwat group](http://qwat.org/)

Ovu mogućnost je razvio [Denis Rouzaud (OPENGIS.ch GmbH)](https://www.opengis.ch)
## Digitalizacija
### Mogućnost: Poboljšanja GPS praćenja
QGIS 3.4 proširuje ugrađenu podršku za GPS praćenje dodavanjem parametara „interval prijema” i „prag rastojanja”. Ove opcije omogućavaju da pokazivač ostane nepomičan kada prijemnik miruje.

Razvoj ove mogućnosti finansirao je [Andrea Rossi](https://github.com/rossia)

Ovu mogućnost je razvio [Andrea Rossi](https://github.com/rossia)
### Mogućnost: Više izbora uglova u panelu napredne digitalizacije
Dodate su opcije za prijanjanje na 5/10/15/18/22.5 stepeni u konstrukcionom režimu.

[![image11](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)

Razvoj ove mogućnosti finansirao je [lbartoletti](https://github.com/lbartoletti)

Ovu mogućnost je razvio [lbartoletti](https://github.com/lbartoletti)
### Mogućnost: Alatka za temena može raditi samo na trenutnom sloju
Nova alatka za temena sada je mnogo produktivnija. Može istovremeno pomerati temena svih slojeva koji se mogu uređivati, što pomaže očuvanju topologije između slojeva. Međutim, često ne želimo da menjamo sve slojeve odjednom. Upravo zato dodata je varijanta alatke za temena.

[![image12](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)

Razvoj ove mogućnosti finansirao je [Oslandia](https://oslandia.com)

Ovu mogućnost je razvio [Paul Blottiere (Oslandia)](https://oslandia.com/en/home-en/)
### Mogućnost: Alatke karte za obrtanje linije
Dugo očekivana mogućnost! Više nije potreban spoljni dodatak ili algoritam za obrtanje smera linije!

[![image13](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)

Razvoj ove mogućnosti finansirao je [OSLANDIA](https://oslandia.com)

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
### Mogućnost: Preciznost geometrije
Vektorski slojevi imaju opciju podešavanja preciznosti. Preciznost određuje sa kakvom tačnošću se čuva položaj čvorova. Svaki čvor nove ili uređene geometrije prijanja uz mrežu te rezolucije. Tokom digitalizacije mreža se prikazuje kao pomoć korisniku.

[![image14](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Automatsko uklanjanje dupliranih čvorova
Pri dodavanju ili uređivanju geometrija na vektorskom sloju QGIS može automatski uklanjati duplirane čvorove iz geometrija. Ova opcija podešava se na kartici za digitalizaciju vektorskih slojeva.

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Provera ispravnosti geometrije
Ako je ova opcija uključena, svaka nova ili uređena geometrija može se proveriti. To omogućava jasno obaveštavanje korisnika kada u trenutnoj sesiji uređivanja nastanu neispravne geometrije.

[![image15](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Provera topologije tokom uređivanja
Provere topologije mogu se uključiti za sloj i izvršavati na novim i izmenjenim geometrijama. Provere se obavljaju pri čuvanju sloja ili klikom na dugme za proveru topologije u panelu provere geometrije.

Dostupne su sledeće provere:
- Praznine
- Преклапају
- Nedostajuća temena na susednim poligonima

Ovo se nadovezuje na mogućnosti dodatka za proveru geometrije koji je napravio [Sourcepole](https://sourcepole.ch).

[![image16](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Upravljanje podacima
### Mogućnost: Prevođenje QGIS projekata
Kao QGIS i dodaci, i projekti se prevode pomoću Qt postupka prevođenja. To znači da se prevod primenjuje na osnovu kompajliranog Qt fajla prevoda (`.qm` fajla). Kada korisnik otvori projekat, QGIS proverava da li u istoj fascikli kao `.qgs` fajl postoji `.qm` fajl sa istim osnovnim imenom kao `.qgs` fajl i jezičkim kodom korisnikovog jezika kao sufiksom (jezika podešenog u QGIS-u). Za pravljenje prevoda u postavkama projekta postoji opcija generisanja `.ts` fajla, koji se može uređivati programima kao što su Qt Linguist ili Transifex.

Više informacija u [ovom tekstu na blogu](https://new.opengis.ch/2018/09/11/qgis-speaks-a-lot-of-languages/)

Razvoj ove mogućnosti finansirali su [švajcarska korisnička grupa QGIS-a i projekat QGEP](https://www.qgis.ch/en)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](https://www.opengis.ch/)
### Mogućnost: Promena usidrenog režima tabele atributa po potrebi
Traci alatki tabele atributa dodato je dugme za prebacivanje između usidrenog i zasebnog prozora po potrebi. Ranije je za promenu ovog režima trebalo promeniti opciju u dijalogu postavki i otvoriti novu tabelu, što je nepraktično kada tek *posle* otvaranja tabele odlučite da je usidrite ili izdvojite!

[![image17](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Novi filter lokatora za pretragu svih slojeva
Dodat je novi filter lokatora koji omogućava pretragu *svih* slojeva projekta prema izrazu prikaza sloja.

Filter se uključuje prefiksom 'af' ili postavljanjem za podrazumevanu pretragu kroz QGIS opcije -> Lokator -> Objekti u svim slojevima. Izrazi prikaza definišu se u svojstvima vektorskog sloja, na kartici Prikaz. Pojedinačni slojevi mogu se isključiti iz pretrage u svojstvima projekta, na kartici Izvori podataka.

[![image18](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)

Razvoj ove mogućnosti finansirao je [Opengis.ch](https://www.opengis.ch/)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch/)
### Mogućnost: Slojevi koji se ne mogu ukloniti (obavezni slojevi) istaknuti u stablu slojeva
Nova ikona pokazatelja „zaključano” prikazuje se uz svaki sloj označen kao „obavezan” u trenutnom projektu. Ona odmah pokazuje korisniku da se određeni sloj ne može ukloniti iz projekta.

Obavezni slojevi podešavaju se u dijalogu svojstava projekta, na kartici Izvori podataka.

[![image19](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)

Razvoj ove mogućnosti finansirala je [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS](https://www.arpa.piemonte.it/)

Ovu mogućnost razvili su [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Mogućnost: Dodavanje rasterskog sloja postojećem GeoPackage-u
Pri čuvanju rasterskog sloja u GeoPackage bazu podataka sada je moguće dodati sloj postojećem fajlu.

[![image20](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)

Razvoj ove mogućnosti finansirao je [Borys Jurgiel](https://github.com/borysiasty)

Ovu mogućnost je razvio [Borys Jurgiel](https://github.com/borysiasty)
## Obrasci i vidžeti
### Mogućnost: Hijerarhijski (kaskadni) obrasci u QGIS vidžetima veze vrednosti
Nove funkcije i logika u QGIS vidžetima veze vrednosti omogućavaju složene, dinamičke filtere u QGIS obrascima atributa. Mogu se koristiti za hijerarhijske obrasce u kojima raspoložive vrednosti jednog polja zavise od vrednosti drugih polja:

[![image21](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)

Razvoj ove mogućnosti finansirala je [QGIS zajednica putem grupnog finansiranja](https://north-road.com/drill-down-cascading-forms/)

Ovu mogućnost je razvio Alessandro Pasotti (u saradnji sa North Road-om)
## Uređivač rasporeda karte
### Mogućnost: Stavke 3D karte
Ova mogućnost omogućava dodavanje 3D prikaza karte u raspored za štampu.

[![image22](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)

Razvoj ove mogućnosti finansirala je [QGIS zajednica putem grupnog finansiranja](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Ovu mogućnost je razvio [Lutra Consulting](https://www.lutraconsulting.co.uk/)
## Обрада
### Mogućnost: Novi režim „Uredi na mestu”
Zahvaljujući velikom broju [velikodušnih podržavalaca](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/), grupnim finansiranjem je za verziju 3.4 u obradu dodat režim „uredi na mestu”. Kada je vektorski sloj aktivan i može se uređivati, ovaj režim omogućava izvršavanje odgovarajućih algoritama neposredno nad objektima sloja, menjajući njihove atribute i geometriju na mestu. Sve izmene dodaju se u „bafer izmena” sloja, pa ih možete lako opozvati i ponoviti pre čuvanja u izvor podataka.

Za napredne korisnike koji često uređuju podatke ova mogućnost je dostupna i kroz traku lokatora iz QGIS-a 3.0 (traka za pronalaženje unosom teksta u donjem levom uglu). Unošenjem 'ef' („uredi objekte”), a zatim imena odgovarajuće operacije, izmene se mogu obaviti neposredno tastaturom. Na primer:
- Izaberite više linijskih objekata
- Pritisnite Ctrl + K (uključuje traku lokatora)
- Unesite "ef reverse"
- Pritisnite Enter — smer izabranih linijskih objekata biće odmah obrnut!

[![image23](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)

Razvoj ove mogućnosti finansiran je [kampanjom grupnog finansiranja](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/)

Ovu mogućnost je razvio [North Road](https://north-road.com)
### Mogućnost: Čuvanje modela unutar projekta
Neki modeli obrade toliko su povezani sa logikom određenog projekta da izvan njega nemaju smisla ili uopšte ne rade, na primer modeli koji zavise od određenih slojeva karte ili relacija. Zato se od QGIS-a 3.4 modeli obrade mogu čuvati unutar fajlova QGIS projekata. Svi modeli sačuvani u projektu dostupni su čim se projekat otvori. Time se izbegava zatrpavanje „globalnog” dobavljača modela modelima koji izvan projekta nemaju smisla i olakšava distribucija jednog projekta sa svim pripadajućim modelima.

Modeli se čuvaju unutar projekta klikom na novo dugme „Ugradi u projekat” na traci alatki dijaloga modelara. Model se može ukloniti iz projekta iz njegovog kontekstnog menija na desni klik u alatkama.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Uzorkovanje vrednosti rastera
Dodat je novi algoritam za uzorkovanje vrednosti rasterskog sloja na lokacijama tačaka.

[![image24](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)

Razvoj ove mogućnosti finansirao je [Faunalia](https://www.faunalia.eu)

Ovu mogućnost je razvio [Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Mogućnost: Novi algoritam „Pikseli rastera u poligone”
Ovaj algoritam pretvara rasterski sloj u vektorski sloj, sa po jednim poligonskim objektom za svaki piksel rastera i jednim poljem koje sadrži vrednost rasterskog kanala.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://smec.com)

Ovu mogućnost razvio je [Nyall Dawson](https://north-road.com)
### Mogućnost: Algoritam grupisanja k-sredina
QGIS 3.4 donosi izvorni algoritam grupisanja k-sredina. Zasnovan na prenetoj PostGIS funkciji ST_ClusterKMeans, algoritam ulaznom skupu objekata dodaje novo polje identifikatora grupe, određeno pristupom k-sredina. Ako ulaz nisu tačkaste geometrije, grupisanje se zasniva na centroidima ulaznih geometrija.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam prostornog grupisanja DBSCAN
Ovaj novi izvorni algoritam koristi optimizovani DBSCAN pristup grupisanja zasnovan na gustini za grupisanje 2D tačkastih objekata.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Poboljšani algoritmi
Razna poboljšanja postojećih algoritama obrade obuhvataju:
- Algoritam *Obrni smer linije* sada radi i sa ulaznim geometrijama MultiLineString
- *Produži linije*: dodata je podrška za dinamička početna i završna rastojanja definisana podacima
- *Pomeri linije*: dodata je podrška za dinamičko rastojanje pomeranja
- Algoritmi *Spoji po vrednosti polja* i *Spoji po lokaciji* sada mogu opciono izvesti i nepodudarne zapise
- *Spoji po vrednosti polja* takođe prijavljuje broj podudarnih i nepodudarnih objekata

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritmi za filtriranje temena po M i Z vrednostima
Dodata su dva nova algoritma za filtriranje temena linija i poligona prema njihovim M ili Z vrednostima. Mogu se uneti najmanja i najveća M/Z vrednost, a temena izvan tog opsega izostavljaju se iz izlazne geometrije. Obe granične vrednosti filtera mogu biti definisane podacima, pa se mogu razlikovati po objektu.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam „Niz pomerenih objekata”
Ovaj novi algoritam pravi kopije objekata u sloju stvaranjem više pomerenih verzija objekta. Svaka kopija pomera se za unapred zadatu vrednost duž osa x/y/z/m.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam „Niz pomerenih (paralelnih) linija”
Ovaj novi algoritam pravi kopije linijskih objekata u sloju stvaranjem više paralelnih verzija svakog objekta. Svaka kopija pomera se za zadato rastojanje.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Izbor jedinica za rastojanja koja nisu u stepenima ili su nepoznata
Kada algoritam ima parametar rastojanja u metrima, stopama ili sličnim jedinicama (odnosno negeografskim rastojanjima), dostupna je padajuća lista za izbor tipa jedinice.

(QGIS ne nudi ovu opciju za rastojanja u stepenima i **nikada** ne bi trebalo da je nudi — u takvoj situaciji korisnik treba da izabere odgovarajuću lokalnu projekciju i reprojektuje podatke.)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson](https://north-road.com)
### Mogućnost: Algoritmi „Prilagodi objekte po z/m”
Ova dva nova algoritma mogu postaviti z ili m vrednosti temena geometrije na vrednosti uzorkovane iz rasterskog kanala. Vrednosti se opciono mogu skalirati faktorom koji može biti definisan podacima.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam „Pikseli rastera u tačke”
U QGIS 3.4 dodat je novi algoritam „pikseli u tačke”, koji pravi tačkasti objekat u centru svakog piksela. Pikseli bez podataka se preskaču.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam za deo linije
Ovaj novi i mnogo traženi algoritam vraća deo linije ili krive između zadatog početnog i završnog rastojanja, merenog od početka linije. Z i M vrednosti linearno se interpoliraju iz postojećih vrednosti.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam „Interpoliraj tačku na liniji”
Ovaj novi algoritam pravi interpoliranu tačkastu geometriju na zadatom rastojanju duž linije ili granice poligona. Zakrivljene ulazne geometrije potpuno su podržane. Z ili M vrednosti linearno se interpoliraju na osnovu postojećih vrednosti.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Konkavni omotač sa k-suseda
Razvoj ove mogućnosti finansirao je <https://qgis.org>

Ovu mogućnost su razvili [Detlev Neumann, Rudi von Staden](https://qgis.org)
### Mogućnost: Python skripte koje implementiraju algoritme sada izvršavaju algoritam pri prevlačenju i dvostrukom kliku u pregledaču
Kada je primereno, skripte sada otvaraju dijalog algoritma obrade pri:
- Prevlačenju Python skripte na glavni prozor
- Korišćenju radnje za pokretanje skripte iz kontekstnog menija pregledača

[![image25](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)

Razvoj ove mogućnosti finansirao je [iMhere Asia](https://www.imhere-asia.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.imhere-asia.com/)
### Mogućnost: Novi GDAL algoritam za promenu rasporeda kanala
U alatke obrade dodat je novi GDAL algoritam „Promeni raspored kanala”. Omogućava izlazne rastere sa podskupom kanala zadatog ulaznog rastera i promenu njihovog redosleda.

[![image26](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)

Razvoj ove mogućnosti finansirao je [iMHere Asia](https://www.imhere-asia.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.imhere-asia.com/)
### Mogućnost: „Unapred izračunate” vrednosti parametara algoritama modela
Za sve parametre dostupna je nova opcija korišćenja „unapred izračunatog izraza”. Izraz se izračunava jednom, pre izvršavanja podređenog algoritma, i koristi se tokom njegovog izvršavanja.

Razvoj ove mogućnosti finansirao je [QGIS](https://qgis.org)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam „Kategorizuj sloj pomoću XML fajla stila”
Ovaj novi algoritam postavlja kategorizovani iscrtavač vektorskog sloja koristeći odgovarajuće simbole iz baze stilova.

Zadati izraz ili ime polja koristi se za pravljenje kategorija iscrtavača, pri čemu QGIS pravi kategoriju za svaku jedinstvenu vrednost u sloju. Svaka kategorija pojedinačno se upoređuje sa simbolima u zadatoj QGIS XML bazi stilova. Kada se pronađe odgovarajuće ime simbola, taj simbol dodeljuje se kategoriji.

Podrazumevano se pri poređenju ne razlikuju velika i mala slova, ali se ta razlika može uključiti po potrebi. Opciono se pri poređenju mogu zanemariti nealfanumerički znakovi u vrednosti kategorije i imenu simbola. To omogućava veću toleranciju pri povezivanju kategorija sa simbolima.

Po želji se mogu dobiti i izlazne tabele sa listama kategorija bez odgovarajućeg simbola i simbola bez odgovarajuće kategorije.

[![image27](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Novi režim algoritma za prijanjanje geometrija
Novi režim „Prijanjanje uz sidrene čvorove (samo jedan sloj)” obezbeđuje da svaka dva temena vektorskog sloja budu udaljena najmanje za zadatu vrednost praga.

Ovaj algoritam je koristan pri vektorskim operacijama preklapanja, poput preseka, unije ili razlike, radi sprečavanja mogućih topoloških grešaka usled brojčanih grešaka kada su koordinate veoma bliske. Posle izvršavanja neke ranije ispravne geometrije mogu postati neispravne, pa može biti korisno naknadno pokrenuti algoritam za popravku geometrija.

Razvoj ove mogućnosti finansirao je [InaSAFE DFAT](https://www.dfat.gov.au/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Dobavljači podataka
### Mogućnost: Dodatak metode autentifikacije OAuth2
- Podržava tokove odobravanja putem autorizacionog koda, implicitnog odobrenja i vlasnika resursa
- Omogućava unapred podešene veze koje se čitaju sa podrazumevanih lokacija
- Omogućava čuvanje pristupnog tokena u kešu i nakon ponovnog pokretanja QGIS-a
- Čuvanje i učitavanje konfiguracija

Razvoj ove mogućnosti finansirao je [Monsanto Company](https://monsanto.com/)

Ovu mogućnost su razvili [Larry Shaffer, Alessandro Pasotti](https://qgis.org)
### Mogućnost: Sloj mreže — podrška za nove formate slojeva mreže
Slojevi mreže predstavljaju podatke na mreži sa ćelijama promenljive veličine i dodatnim komponentama, poput vremena i vektora. Uvođenjem MDAL-a korisnici mogu neposredno učitati sledeće formate u QGIS i istraživati sve njihove ostale komponente:
- GRIB
- XMDF
- Netcdf

[![image29](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)

Ovu mogućnost je razvio [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Mogućnost: Sloj mreže — funkcija identifikovanja vrednosti na slojevima mreže
Pomoću ovog API-ja programeri mogu pregledati elemente mreže i preuzimati vrednosti u prostoru i vremenu. Na primer, možete napraviti grafikon vremenske serije iz svog sloja mreže.

[![image30](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost je razvio [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Mogućnost: Sloj mreže — izbor različitih vektorskih i skalarnih skupova podataka
Sloj mreže često sadrži više veličina. Na primer, NetCDF/GRIB može sadržati više meteoroloških veličina. Svaka veličina može imati i više komponenti; podaci o vetru mogu sadržati brzinu (skalar) i vrednosti (mreža). Ova opcija omogućava preklapanje skalara i mreža iz različitih veličina. Na slici ispod prikazane su temperatura (mreža) i vetar (skalar).

[![image31](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost je razvio [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Mogućnost: Sloj mreže — iscrtavanje vektora i strelica na korisnički zadatoj mreži
Skalarni podaci obično se generišu u centru ili uglu svakog elementa mreže. Pri njihovom prikazu strelice mogu izgledati retko raspoređene, pa je često teško uočiti opšti trend. Ova opcija omogućava prikaz strelica na korisnički zadatoj mreži. Dodatne skalarne vrednosti interpoliraju se u hodu i postavljaju na zadatu mrežu.

[![image32](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost je razvio [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Mogućnost: Podrška za tipove JSON/JSONB
Podržano je čitanje PostgreSQL JSON tipova. JSON podaci mogu se prikazivati u vidžetima kao „ključ/vrednost” (mape), „lista” (nizovi) ili kao tekst.

[![image33](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Podrška za autentifikaciju ESRI tokenom
QGIS sistemu autentifikacije dodata je podrška za ESRI autentifikaciju privremenim tokenima. To omogućava povezivanje sa ArcGIS Feature i Map serverima pomoću dodeljenog privremenog tokena.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: SQL Server — obrada neispravnih geometrija
Novije verzije QGIS-a prešle su na bezbedniji pristup čitanju slojeva iz SQL Server-a koji automatski proverava ispravnost geometrija i po potrebi ih popravlja. Ovo zaobilazno rešenje neophodno je zbog načina na koji SQL Server obrađuje geometrije: nailazak na red sa neispravnom geometrijom može neprimetno prekinuti zahtev bez vraćanja svih objekata sloja. Nažalost, ovo rešenje značajno utiče na performanse.

U QGIS 3.4 dodata je postavka koja omogućava ručno isključivanje QGIS obrade neispravnih SQL Server geometrija. Uključivanje opcije „Preskoči obradu neispravnih geometrija” u svojstvima SQL Server veze preskače sve zahtevne provere geometrija, ali odgovornost za ispravnost geometrija svih objekata baze u potpunosti vraća korisniku ili administratoru baze. **Ova postavka koristi se na sopstvenu odgovornost. Neprimereno uključivanje može dovesti do nedostajućih objekata i gubitka podataka.**

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## QGIS Server
### Mogućnost: Upravljanje serverskim kešom pomoću dodataka
QGIS Server podrazumevano kešira u memoriji samo WMS dokument GetCapabilities. Sa uvođenjem WMTS-a neophodan je način keširanja pločica. Međutim, upravljač kešom nije razvijen samo za keširanje pločica.

Dodatak upravljača kešom može keširati:
- WMS, WFS, WCS i WMTS dokumente GetCapabilities
- WFS dokumente DescribeFeatureType
- WCS dokumente DescribeCoverage
- WMTS slike GetTile
- WMS slike GetLegendGraphic

Evo Python klase upravljača kešom koja ne proverava da li je QGIS projekat promenjen:

    class PyServerCache(QgsServerCacheFilter):
    
        """ Used to have cache control """
    
        def __init__(self, server_iface):
            super(QgsServerCacheFilter, self).__init__(server_iface)
    
            self._cache_dir = os.path.join(tempfile.gettempdir(), "qgs_server_cache")
            if not os.path.exists(self._cache_dir):
                os.mkdir(self._cache_dir)
    
            self._tile_cache_dir = os.path.join(self._cache_dir, 'tiles')
            if not os.path.exists(self._tile_cache_dir):
                os.mkdir(self._tile_cache_dir)
    
        def getCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                return QByteArray()
    
            doc = QDomDocument(m.hexdigest() + ".xml")
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "r") as f:
                statusOK, errorStr, errorLine, errorColumn = doc.setContent(f.read(), True)
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            return doc.toByteArray()
    
        def setCachedDocument(self, doc, project, request, key):
            if not doc:
                print("Could not cache None document")
                return False
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "w") as f:
                f.write(doc.toString())
            return os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                os.remove(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
            return not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocuments(self, project):
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            for f in filelist:
                os.remove(os.path.join(self._cache_dir, f))
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            return len(filelist) == 0
    
        def getCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                return QByteArray()
    
            img = QImage(m.hexdigest() + ".png")
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "rb") as f:
                statusOK = img.loadFromData(f.read())
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            ba = QByteArray()
            buff = QBuffer(ba)
            buff.open(QIODevice.WriteOnly)
            img.save(buff, 'PNG')
            return ba
    
        def setCachedImage(self, img, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "wb") as f:
                f.write(img)
            return os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                os.remove(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
            return not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImages(self, project):
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            for f in filelist:
                os.remove(os.path.join(self._tile_cache_dir, f))
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            return len(filelist) == 0
    
I načina njenog dodavanja upravljaču kešom QGIS Server-a.

`servercache = PyServerCache(server_iface) server_iface.registerServerCache(servercache, 100)`

Razvoj ove mogućnosti finansirao je [Ifremer](https://wwz.ifremer.fr/)

Ovu mogućnost je razvio [3Liz](https://3liz.com)
### Mogućnost: Podrška za WMTS 1.0.0
QGIS Server 3.4 podržava OGC standard WMTS 1.0.0.

U svojstvima QGIS projekta korisnik može definisati:
- koji deo projekta (ceo projekat, grupe slojeva ili slojevi) treba objaviti preko WMTS standarda
- najmanju razmeru pločica

QGIS Server za WMTS ponovo koristi CRS definisan za WMS.

Za upravljanje kešom pločica mora se instalirati i učitati dodatak za QGIS Server sa klasom QgsServerCacheFilter.

[![image34](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)

Razvoj ove mogućnosti finansirao je [Ifremer](https://wwz.ifremer.fr/)

Ovu mogućnost je razvio [3Liz](https://3liz.com)
### Mogućnost: Definisanje najmanje razmere za WMTS
Razvoj ove mogućnosti finansirao je <https://github.com/rldhont>

Ovu mogućnost je razvio <https://github.com/rldhont>
### Mogućnost: Zapisivanje dnevnika QGIS Server-a na stderr
QGIS Server sada se može podesiti da zapisuje dnevnike na stderr. To se radi postavljanjem promenljive okruženja QGIS_SERVER_LOG_FILE na posebnu vrednost "stderr".

Razvoj ove mogućnosti finansirao je [OSLANDIA](https://oslandia.com)

Ovu mogućnost je razvio [Eric Lemoine](https://github.com/elemoine)
## Додаци
### Mogućnost: Podrška za šifrovane ZIP fajlove u upravljaču dodacima
Upravljač dodacima sada može instalirati dodatke iz lokalnih ZIP fajlova čak i kada su šifrovani.

[![image35](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)

Razvoj ove mogućnosti finansirao je [Borys Jurgiel](https://github.com/borysiasty)

Ovu mogućnost je razvio [Borys Jurgiel](https://github.com/borysiasty)
### Mogućnost: GeoPackage za uređivanje van mreže
Pri korišćenju uređivanja van mreže može se izabrati da li izvoz pravi SpatiaLite ili GeoPackage fajl za rad van mreže.

Razvoj ove mogućnosti finansirao je [Oester Messtechnik](https://messtechnik.ch/)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](https://www.opengis.ch)
## Mogućnosti programiranja
### Mogućnost: QgsSpatialIndexKDBush
Veoma brz statički prostorni indeks za 2D tačke, zasnovan na ravnom KD stablu, koristi <https://github.com/mourner/kdbush.hpp>

U poređenju sa QgsSpatialIndex, ovaj indeks: - podržava samo pojedinačne tačkaste objekte (bez višetačaka) - statičan je (objekti se ne mogu dodavati ili uklanjati nakon izgradnje indeksa) - mnogo je brži! - podržava prave pretrage „po rastojanju”, tj. vraća sve tačke unutar poluprečnika od tačke pretrage

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Metoda QgsRasterDataProvider::sample za efikasno uzorkovanje rastera na zadatoj tački
Ovo je alternativa metodi `QgsRasterDataProvider::identify`, koja je manje efikasna ali pruža više mogućnosti

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Novi API poziv geometrije za vraćanje dela krive
Dodat je novi PyQGIS API koji olakšava preuzimanje dela geometrije LineString/Curve:

`QgsCurve::curveSubstring - Returns a new curve representing a substring of a curve, from a start distance and end distance.`

Ako postoje z ili m vrednosti, izlazne vrednosti interpoliraju se pomoću z ili m vrednosti postojećih temena. Metoda obrađuje i zakrivljene geometrije bez gubitaka ili segmentacije.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Promene API-ja modula sip
Zbog promena u izvornoj biblioteci PyQt/sip, preporučeni način uvoza ovog modula promenjen je u QGIS 3.4. Radi najveće prenosivosti, umesto neposrednog poziva `import sip`, dodaci treba da koriste `from qgis.PyQt import sip`. Ovaj noviji način uvoza obezbeđuje ispravan rad koda na svim platformama i u budućim verzijama QGIS-a.
### Mogućnost: Python dobavljači vektorskih podataka
Razvoj API-ja, primera dobavljača i testova koji omogućavaju pravljenje dobavljača vektorskih podataka u čistom Python-u.

[![image36](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)

Razvoj ove mogućnosti finansirao je Good will

Ovu mogućnost razvio je Alessandro Pasotti
## 3D mogućnosti
### Mogućnost: Poboljšana navigacija
Centar pogleda kamere sada se ažurira tokom pomeranja kamere. Ranije je uvek bio na nultoj visini, pa su na terenu znatno udaljenom od nulte visine naginjanje i rotacija kamere delovali neobično zbog udaljenog centra.

Pomeranje kamere gore/dole pomoću tastera Page Up/Page Down

Pomeranje kamere uz zadržavanje položaja pomoću Ctrl + tastera sa strelicama / miša

[![image37](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)

Razvoj ove mogućnosti finansirala je [QGIS zajednica putem grupnog finansiranja](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Animacija
Možete napraviti animaciju na osnovu skupa ključnih kadrova — položaja kamere u određenim trenucima. QGIS 3D zatim interpolira položaje i rotacije kamere između ključnih kadrova.

Za pravljenje ključnih kadrova prvo podesite scenu karte rotiranjem, zumiranjem ili pomeranjem kamere. Zatim dodelite vreme kadru. Postoji više metoda interpolacije između ključnih kadrova.

[![image38](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)

Razvoj ove mogućnosti finansirala je [QGIS zajednica putem grupnog finansiranja](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Ovu mogućnost je razvio [Martian Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Jednostavno iscrtavanje 3D linija
Ovaj režim 3D iscrtavanja linija koristi OpenGL iscrtavanje linija umesto pretvaranja linija u poligone pomoću bafera i njihovog iscrtavanja kao mreža.

Prednost je što 3D linije ne gube Z koordinatu, što se trenutno događa pri „običnom” 3D iscrtavanju posle pravljenja bafera.

Nedostatak je što linije ne mogu biti široke (to je podržano u Qt3D tek od 5.10, a i tada iscrtavanje nema lepe spojeve i krajeve) i iz materijala se koristi samo ambijentalna boja.

[![image39](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Alatka za identifikaciju u 3D prikazima
U 3D kartu uvedena je nova alatka za identifikaciju. Pomoću nje možete pregledati objekte 3D scene.

[![image40](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)

Razvoj ove mogućnosti finansirao je [Department of Environment, Land and Infrastructure Engineering (DIATI)](https://www.faunalia.eu/en/)

Ovu mogućnost razvili su [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Mogućnost: Eksperimentalni Python API
Neke klase QGIS 3D-a dostupne su Python programerima. Sada je moguće proveravati ili menjati 3D iscrtavače slojeva karte i čitati i upisivati svojstva njihovih 3D simbola, poput boja materijala. Imajte u vidu da se API za sada smatra eksperimentalnim, pa se može promeniti u budućim izdanjima 3.x.

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
