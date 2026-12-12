---
HasBanner: false
draft: false
releaseDate: '2020-06-19'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.14
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.14{#changelog314 }
![image1](images/splash.jpeg)

Datum objavljivanja: 2020-06-19

Još jedno odlično izdanje u nizu QGIS izdanja nastalih tokom 18 godina razvoja. Toliko je puno novih mogućnosti i malih i velikih unapređenja da je teško izabrati odakle početi. Izdvajaju se podrška za vektorske pločice, veliki napredak MDAL-a i mrežnih slojeva i ugrađena podrška za vremenske podatke u WMS-T-u, PG Raster-u, vektorskim dobavljačima i mrežnim slojevima. Ni korisnici usmereni na kartografiju i digitalizaciju nisu zaboravljeni — čekaju vas brojne nove opcije!

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [QGIS.ORG](https://www.qgis.org/) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora koji su uplatili veće ili manje priloge nalazi se na našoj [listi donatora](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član pokrovitelj, detalje potražite na [stranici o članstvu pokrovitelja](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponzorisanje QGIS-a pomaže nam da finansiramo redovne sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate njegovo korišćenje. Naprotiv, podstičemo ljude širom sveta da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Mogućnost: Nova podešavanja fonta oznaka mreže karte
Oznake dekoracije mreže u prikazu karte sada se potpuno prilagođavaju, uključujući boju fonta, bafer i druga svojstva.

![image8](images/entries/14b7cf800ef293ac3ea3f00d12a30022876e713c.webp)

Razvoj ove mogućnosti finansirao je iMHere Asia

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Временско
### Mogućnost: Kumulativni vremenski raspon u vremenskom kontroleru
Vremenskom kontroleru dodato je podešavanje kumulativnog raspona animacije. Svi kadrovi imaju isti početni datum i vreme, a različite završne datume i vremena.

Korisno je ako želite da se podaci u vremenskom prikazu akumuliraju umesto prikaza kroz pomični vremenski prozor.

![image2](images/entries/90da13821bfde46aa6d9d951fb9a31bf27d85656.gif)

Razvoj ove mogućnosti finansirala je [Meteorološka služba Kanade](https://weather.gc.ca)

Ovu mogućnost je razvio [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Mogućnost: Režim „Samo ponovo iscrtaj sloj” za vremenske vektorske slojeve
U ovom režimu sloj se automatski ponovo iscrtava pri promeni vremenskog raspona, ali se objekti ne filtriraju prema vremenu.

Koristan je kada se simbolika menja prema vremenskom rasponu, na primer kod vremenski zavisnih izraza iscrtavača zasnovanog na pravilima ili izraza simbolike definisane podacima.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Osnovna vremenska podrška za vektorske slojeve
Dostupne su osnovne ugrađene vremenske mogućnosti vektorskih slojeva:
- Statični vremenski raspon sloja, kao kod rastera: jedan raspon primenjuje se na ceo sloj. Svi objekti prikazuju se kada se vreme prikaza karte preklapa sa rasponom sloja
- „Jedno polje sa datumom i vremenom”: bira se jedno Date ili DateTime polje sloja. Objekti se prikazuju kada njegova vrednost pripada vremenskom rasponu karte
- „Odvojena polja za početni i završni datum i vreme”: biraju se početno i završno Date/DateTime polje. Objekti se prikazuju kada se njihov interval preklapa sa vremenskim rasponom karte

Treba razmotriti proširenje u budućnosti, na primer režime „početno vreme + stalno trajanje”, „početno vreme + trajanje iz polja” i „početno i završno vreme kroz izraze”.

Poznata ograničenja i neefikasnosti:
- Trenutno se mogu koristiti samo Date/DateTime polja. Time se pojednostavljuje rad sa formatima i izbegavaju tekstualna polja sa različitim zapisima datuma i vremena. Ubuduće treba omogućiti izbor tekstualnih polja i unos prilagođenog formata datuma i vremena
- Za razliku od dodatka Time Manager, ovde se filtriranje potpuno oslanja na QGIS izraze i zahteve za objekte. Time Manager koristi filtere sloja i pokušava da zada izvornu SQL sintaksu radi filtriranja u pozadini. Ovaj izbor je nameran jer daje jedinstven pristup bez obzira na dobavljača i njegove različite SQL sintakse. Prevođenje izraza u zahtevima za objekte **trebalo bi** da automatski pretvori QGIS izraze u izvorne upite pozadinskog sistema, ALI\... pošto izrazi ne podržavaju DateTime literale, trenutno koristimo funkciju „to_datetime” i sve posredno pretvaramo kroz tekst. Nijedan prevodilac izraza ne podržava tu funkciju, pa se trenutno sve filtriranje obavlja u QGIS-u. Potrebne su funkcije za optimizovanu izradu DateTime literala i njihovo ispravno preslikavanje u sintaksu dobavljačevih filtera, da bi se sav posao obavljao u bazi\...

Zato su performanse za velike slojeve trenutno mnogo lošije nego u Time Manager-u, a i skup mogućnosti je manji, na primer nema interpolacije. Prednost je korišćenje ugrađenog vremenskog okvira i animiranje vektorskih slojeva zajedno sa mrežnim i rasterskim!

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Vremenski API za Postgres rastere
Dodata je integracija vremenskih mogućnosti za Postgres rastere.

![image3](images/entries/78421839-37e3d100-765b-11ea-83e5-e7e3e519155e.webp)

![image4](images/entries/a8347da9570ae597bc17e23236e4eb4d57efb1d1.gif)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: Vremenska podešavanja QGIS projekta
Dodata je funkcionalnost vremenskih podešavanja projekta.

Vremenski raspon projekta možete zadati ručno ili izračunati iz njegovih vremenskih slojeva dugmetom „Izračunaj iz slojeva”.

Time se postavlja osnova za dodavanje animacije vremenskih slojeva u QGIS-u.

Primer podešavanja vremenskog raspona projekta. ![image5](images/entries/74980472-93f2ed00-5441-11ea-8765-f35d1f69b144.gif)

Ranije rasprave o vremenskoj podršci nalaze se [ovde](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/161) i [ovde](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/128).

Razvoj ove mogućnosti finansirala je [Meteorološka služba Kanade](https://weather.gc.ca)

Ovu mogućnost je razvio [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Mogućnost: Vremenska ograničenja WMS-T slojeva
Dodata je mogućnost ograničavanja vremenskih WMS (WMS-T) slojeva unutar QGIS-a. Možete ograničiti raspon datuma i vremena za bilo koji vremenski sloj WMS-T dobavljača.

Korisnik zadaje potrebni vremenski raspon sloja na kartici izvora u dijalogu svojstava sloja.

Primer toka rada. ![image6](images/entries/74638436-ee0f5c00-517c-11ea-938e-cec23c61ba29.gif)

**Napomena:** *Za zahtev u jednom trenutku, raspon sa jednakim početnim i završnim datumom i vremenom koristi se kao taj trenutak, a ne kao vremenski raspon.*

![image7](images/entries/b86eea9111e33e6aea345b0e0759de48eaceade9.gif)

Razvoj ove mogućnosti finansirala je [Meteorološka služba Kanade](https://weather.gc.ca)

Ovu mogućnost je razvio [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Mogućnost: Vremenski API
Dodata je API realizacija vremenske podrške u QGIS-u.

Python API možete pronaći pretragom reči „Temporal” u Python dokumentaciji ([veza](https://qgis.org/pyqgis/master/search.html?q=Temporal&check_keywords=yes&area=default)).

Razvoj ove mogućnosti finansirala je [Meteorološka služba Kanade](https://weather.gc.ca)

Ovu mogućnost je razvio [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
## Алати карте
### Mogućnost: Alatka za identifikaciju u QGIS slojevima vektorskih pločica
Alatka za identifikaciju sada može da pregleda atribute objekata vektorskih pločica.

![image9](images/entries/79157425-d3501100-7dd4-11ea-8395-5c8ff1dce449.webp)

Razvoj ove mogućnosti finansirali su [brojni donatori](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Ovu mogućnost je razvio [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Meni uz dugmad vidžeta razmere za preuzimanje razmere iz karte rasporeda za štampu
Snimak rada govori više od hiljadu reči:

![image10](images/entries/78198825-34bada80-74cd-11ea-803a-90afea085b38.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Dugme za poništavanje izbora objekata tekućeg aktivnog sloja
![image11](images/entries/76692569-26616780-6661-11ea-9071-fd4c712860db.gif)

Ovu mogućnost je razvio [Ivan Ivanov](https://api.github.com/users/suricactus)
## Korisnički interfejs
### Mogućnost: Prevlačenje sloja između više pokrenutih instanci QGIS-a
![image12](images/entries/77666018-b5834f00-6f80-11ea-971e-c6d7d996d37d.gif)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://www.qgis.ch)

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: Otvaranje tabela atributa kao kartica
Ako je uključeno otvaranje novih tabela atributa kao usidrivih prozora, nove tabele otvaraju se kao kartice preko postojećih.

![image13](images/entries/80049561-d8017d00-84d8-11ea-826e-d7092ac7a5c6.gif)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Симбологија
### Mogućnost: Iscrtavač kontura rasterskog sloja
Novi iscrtavač crta konturne linije koje se u hodu izračunavaju iz izvornog rasterskog kanala. Mogu se podesiti interval i simbol linija.

Podržane su i glavne konture sa većim intervalom, koje se obično iscrtavaju debljom linijom.

Ako se konture generišu na ulaznim rasterskim blokovima iste veličine kao izlazni, imaće previše detalja. Faktor smanjenja to ograničava zahtevom za manjom rezolucijom izvornog rastera.

![image14](images/entries/77861880-17111b00-7218-11ea-95ba-410c97830b93.webp)

Ovu mogućnost je razvio [Martin Dobias](https://api.github.com/users/wonder-sk)
### Mogućnost: Procentualna jedinica veličine u simbolici rasterskih slikovnih markera i rasterskih ispuna
Prema [zahtevu za mogućnost](https://github.com/qgis/QGIS/issues/30057), ova izmena dodaje procentualnu vrednost u odnosu na izvornu veličinu slike za jedinice veličine slojeva **rasterskog slikovnog markera** i **rasterske ispune**, na predlog autora [nirvn](https://github.com/qgis/QGIS/pull/34869#issuecomment-595090465).

Na primer, sloj sadrži rasterske slike različitih veličina i odnosa širine i visine:

![image15](images/entries/77845535-6e3fcd00-71d1-11ea-8760-b477e75f7a3a.webp) ![image16](images/entries/77845539-726bea80-71d1-11ea-9512-0a8e6cde7b3c.webp)

Ako koristimo postojeće **jedinice veličine** rasterskog slikovnog markera, sloj izgleda ovako: krokodil normalne veličine i ogromna žirafa.

![image17](images/entries/77846711-bfec5580-71d9-11ea-9afe-a52af9b2784e.webp)

ili ovako: žirafa normalne veličine i sićušan krokodil.

![image18](images/entries/77846764-1eb1cf00-71da-11ea-9d6d-f468708ea726.webp)

Nova **procentualna** jedinica veličine treba da reši ovaj problem.

Oba jedinična testa, „qgis_rasterfilltest” i „qgis_rastermarkertest”, ponovo su napisana uz nove kontrolne slike za ispitivanje predložene **procentualne** jedinice veličine.

Ovu mogućnost je razvio [beketata](https://api.github.com/users/beketata)
### Mogućnost: Porodica i stil fonta fontovskih markera definisani podacima
Porodici fonta fontovskih markera i novim svojstvima stila fonta dodata su svojstva definisana podacima. Korisna su u različitim situacijama, uključujući višejezički kontekst u kome mogu izbeći dupliranje skupova podataka.

![image19](images/entries/1ded1a8bbec9eeebafad96b7616e963847961e14.webp)

Razvoj ove mogućnosti finansirao je iMHere Asia

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Mogućnost: Novo podešavanje stila fontovskih markera
Novo podešavanje omogućava izbor ranije nedostupnih stilova porodica fontova koji nisu podrazumevani.

![image20](images/entries/e387c3745d49a36116908dffc1126befae7d1b1f.webp)

Razvoj ove mogućnosti finansirao je iMHere Asia

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Postavljanje oznaka
### Mogućnost: Poštovanje HTML boja u oznakama
Kada je uključena, opcija tumači sadržaj oznake kao HTML i pri iscrtavanju poštuje sva HTML podešavanja BOJE TEKSTA.

Napomena: poštuju se SAMO HTML OZNAKE ZA BOJE. To nije greška: mogućnost je osmišljena kao probni korak ka HTML oblikovanju oznaka, pa su razmatrane samo opcije koje ne menjaju oblik fonta.

Prednost je što ispravno radi sa SVIM drugim podešavanjima oznaka, uključujući senke, bafere, zakrivljene oznake i drugo!

Sada nekoliko lepih slika:

![image21](images/entries/81377287-84359b80-9148-11ea-95f4-9d7917d62cf9.webp)

![image22](images/entries/81377294-88fa4f80-9148-11ea-9036-2a597b064bbc.webp)

Razvoj ove mogućnosti finansirao je [geoProRegio AG](http://www.geoproregio.ch)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Automatsko postavljanje oznaka izvan poligona
Dodata je mogućnost automatskog postavljanja oznaka izvan poligonskih objekata.

Dostupna je na više načina:
1. Novi režim koji oznake poligonskog sloja uvek postavlja izvan objekata: ![image23](images/entries/80680381-faf7e680-8b01-11ea-8612-b0f543bfd943.webp) ![image24](images/entries/80680391-00553100-8b02-11ea-8e56-21b57964f765.webp)
2. U drugim režimima postavljanja može se uključiti novo polje „Dozvoli postavljanje oznaka izvan poligona”, pa se oznake postavljaju spolja kada ne mogu stati unutra: ![image25](images/entries/80680478-30043900-8b02-11ea-8bd5-3325fc0a5021.webp) ![image26](images/entries/80680488-37c3dd80-8b02-11ea-98bb-e0882e6ab9ab.webp)

Dozvoljavanje oznaka izvan poligona može biti definisano podacima, pa se za svaki objekat može dozvoliti, zabraniti ili nametnuti spoljni položaj.

Algoritam je izmenjena verzija rada Rylov i Reimer (2016), „*A practical algorithm for the external annotation of area features*”. Autori predlažu horizontalnu pokretnu liniju za izbor mogućih položaja oznaka, ali je u praksi to dalo lošije i sporije rezultate nego obilazak spoljašnjeg prstena poligona uz generisanje tačaka u pravilnim razmacima, naročito za uske i gotovo horizontalne poligone.

Kao što pokazuje snimak ostrva iznad, spoljno postavljanje radi očekivano sa višerednim poravnanjem „Prati položaj oznake”.

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://www.qgis.ch/)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Sloj vektorskih pločica — deo 4, oznake
Nastavak realizacije sloja vektorskih pločica.

Dodata je podrška za oznake vektorskih pločica. Za sada radi samo u qgis_core-u\... Podrška interfejsa sledi. Oznake koriste iste koncepte kao iscrtavanje pločica: listu stilova, od kojih je svaki definisan nazivom podsloja, tipom geometrije, izrazom filtera, rasponom zumiranja i podešavanjima stila oznake (QgsPalLayerSettings).

Kod oznaka postoji problem zavisnosti u krug. Za podsloj vektorskih pločica pravimo QgsFields prema poljima koja traže iscrtavač i oznake, ali nije bilo moguće dobiti polja potrebna oznakama ako već nisu dostupna u kontekstu izraza. Zato su QgsProperty, QgsPropertyCollection i QgsPalLayerSettings malo prošireni, da bi se nazivi potrebnih polja mogli dobiti bez istovremene pripreme unutrašnjih izraza.

![image27](images/entries/78723460-bf676380-792b-11ea-9cab-a6732e20033a.webp)

Primer zadavanja gornjih oznaka u Python konzoli:

    s = QgsVectorTileBasicLabelingStyle()
    s.setLayerName("place")
    s.setGeometryType(QgsWkbTypes.PointGeometry)
    s.setFilterExpression("rank = 1 AND class = 'country'")
    ls=QgsPalLayerSettings()
    ls.drawLabels=True
    ls.fieldName="name"
    ls.placement = QgsPalLayerSettings.OverPoint s.setLabelSettings(ls)
    labeling = QgsVectorTileBasicLabeling()
    labeling.setStyles([s])
    iface.activeLayer().setLabeling(labeling)
    
Razvoj ove mogućnosti finansirali su [brojni donatori](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Ovu mogućnost je razvio [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Kontrola oslonca pokazne linije na oznaci
Korisnik sada određuje gde se pokazna linija spaja sa tekstom oznake. Ranije je mogao kontrolisati samo mesto spajanja sa geometrijom odgovarajućeg objekta.

Opcije su:
- Najbliža tačka, kao ranije
- Centroid oznake
- Fiksni uglovi: gornji levi, gornji desni, donji levi, donji desni i drugi

Oslonac oznake može se kontrolisati i podacima.

Pomaže u otklanjanju neuglednih pokaznih linija!

Prethodni rezultat, režim najbliže tačke:

![image28](images/entries/76173692-5a660400-61ed-11ea-87dd-74a4db5cf0ce.webp)

Sa novim postavljanjem na centroid:

![image29](images/entries/76173706-6d78d400-61ed-11ea-89c1-ce4e2477dfef.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Мрежа
### Mogućnost: Korišćenje samo određenih grupa skupova podataka
Korisnik može izabrati grupe skupova podataka koje se koriste, na kartici izvora u svojstvima mrežnog sloja.

Novo stablo prikazuje sve grupe dostupne kod dobavljača. Mogu se uključivati, isključivati i preimenovati.

Vidžet ima i dugmad za učitavanje dodatnih grupa iz datoteka, širenje i sklapanje stabla, izbor svih ili nijedne stavke i vraćanje podrazumevanih vrednosti dobavljača, za sada samo izvornog naziva.

U vidžetu aktivnog skupa podataka u podešavanjima iscrtavača prikazuju se samo uključene grupe.

![image30](images/entries/81516813-3a46e400-9307-11ea-9621-a27d5a8c86f2.gif)

Razvoj ove mogućnosti finansirao je [Deltares](https://www.deltares.nl/en/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Podešavanja skalarnih boja prema klasifikaciji
MDAL sada čita klasifikovane skalarne vrednosti skupa podataka. Kada su klasifikovane, podrazumevana podešavanja skalarnog prikaza postavljaju senčenje prelivom i oznake prema tim vrednostima.

![image31](images/entries/81480226-42fbc500-91f6-11ea-91fd-3d430693d551.webp)

Razvoj ove mogućnosti finansirao je [Deltares](https://www.deltares.nl/en/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Prijanjanje na elemente mreže
API-ju je dodat metod za prijanjanje na elemente mreže.

Metod vraća položaj tačke prijanjanja na najbližem elementu mreže:
- Za teme, položaj prijanjanja je položaj temena
- Za granu, to je projekcija tačke na granu ili njen kraj ako projekcija pada izvan nje
- Za površinu, položaj prijanjanja je njen centroid

Vraćeni položaj je u koordinatama karte.

![image32](images/entries/f11b278c71fecee8445ff29077bfddef543b564d.gif)

Razvoj ove mogućnosti finansirao je [Deltares](https://www.deltares.nl/en/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Promenljiva širina i boja 1D mreže
Dodat je način iscrtavanja 1D mreže sa širinom grana koja zavisi od vrednosti. Sada i širina i boja mogu zavisiti od vrednosti na granama ili u temenima.

Korisnik podešava najmanju i najveću vrednost i širinu.

Za boju se može zadati senčenje prelivom, kao kod 2D mreže i rastera.

Uvedene su nove opšte klase za ovo iscrtavanje, koje se mogu koristiti i izvan mrežnog okvira.

![image33](images/entries/80013358-bb475400-849c-11ea-95c8-71b04382a927.gif)

Razvoj ove mogućnosti finansirao je [Deltares](https://www.deltares.nl/en/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Podrška za više mreža od MDAL-a 0.5.91
Uz ažuriranje na MDAL 0.5.91 omogućeno je učitavanje više mreža iz jedne datoteke.

Datoteka se analizira i otvara dijalog podslojeva po istoj logici kao za vektorske i rasterske slojeve.

![image34](images/entries/78789841-b1413380-797b-11ea-9c7b-f31cb9756809.gif)

Razvoj ove mogućnosti finansirao je [Deltares](https://www.deltares.nl/en/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Povezivanje mrežnog sloja sa vremenskim okvirom QGIS-a
![image35](images/entries/77872855-31e29000-7216-11ea-80fb-82e351dbb4a2.gif)
#### Rad sa vremenom u mrežnom sloju
Vreme mrežnog sloja određuju:
- Referentno vreme iz podataka, projekta ili korisničkog unosa
- Relativna vremena pridružena svakom skupu podataka
- Vremenski obuhvat od prvog do poslednjeg vremena svih skupova podataka

```
    Reference time :          AT
    Dataset 1 time            o---RT------RT-----RT-----------RT
    Dataset 2 time            o-------RT------RT--------RT
    Dataset 3 time            o--------------------------RT-------RT------RT
    Time extent of layer      o----<---------------------------------------->

    -  AT : absolute time (QDateTime)
    -  RT : relative time (qint64)
```
Klasa **QgsMeshDataprovidertemporalCapabilities** čuva referentno vreme iz podataka i sva relativna vremena skupova. Može vratiti indeks skupa na osnovu indeksa grupe i relativnog vremena od referentne tačke. Referentno vreme, koje se može razlikovati od dobavljačevog, i apsolutni vremenski obuhvat čuvaju se u klasi **QgsMeshTemporalProperties**

Vremenska podešavanja u vidžetu svojstava obuhvataju samo referentno vreme i jedinicu vremena dobavljača: ![image36](images/entries/77871643-bf23e580-7212-11ea-9b92-82c906c19c22.webp)

Podrazumevano referentno vreme sloja određuje se sledećim redosledom prioriteta:
- Iz dobavljača podataka, ako je definisano u podacima
- Iz projekta, ako je definisano
- Iz tekućeg datuma sa vremenom 00:00

Korisnik ga može promeniti.
#### Princip iscrtavanja
2D i 3D iscrtavači pristupaju indeksu aktivnog skupa podataka sloja prema vremenskom rasponu u `QgsContextRenderer` i `Qgs3DMapSettings`. Relativno vreme računa se kao razlika raspona iz `QgsContextRenderer` i referentnog vremena iz `QgsMeshTemporalProperties`. Indeks skupa dobija se iz `QgsMeshDataproviderTemporalCapabilities`, koji povezuje relativno vreme i indeks.

Podaci se zatim preuzimaju od dobavljača prema indeksu skupa.
#### Statični skup podataka
Moguće je zadati i statični skup koji se iscrtava nezavisno od vremenskog kontrolera QGIS-a, uključivanjem polja pri dnu vremenske stranice svojstava: ![image37](images/entries/77871772-20e44f80-7213-11ea-8988-a51ec78c1320.webp) Za sada se, radi jednostavnije realizacije i neposrednog izbora, skalarni i vektorski skup biraju nezavisno iz kombinovanih polja, uz vreme svakog skupa, relativno za podatke bez referentnog vremena. Jedinstveno vreme moglo bi se uvesti po potrebi, ali bi kod neusaglašenih skupova moglo dati nedosledne rezultate. Podešavanja statičnog skupa nalaze se na vremenskoj stranici, a lako se mogu premestiti na stranicu izvora.

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Preuzorkovanje vrednosti iz temena na površine
Preuzorkovanje je dostupno za skupove definisane na površinama, na primer kada se vrednosti u temenima računaju iz vrednosti na površinama.

Ovde je realizovano preuzorkovanje vrednosti iz temena na površine metodom proseka suseda.

Podrazumevani metod je „bez” za preuzorkovanje iz temena na površine i „prosek suseda” za preuzorkovanje sa površina na temena. Zato je podrazumevano iscrtavanje uvek glatko. ![image38](images/entries/77320848-acc41c00-6ce7-11ea-85af-2bff553ecbb5.gif)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Bojenje vektorskog skupa podataka mreže prelivom boja
Korisnik sada može obojiti vektorski skup mrežnog sloja, strelice, strujnice i tragove, prelivom prema intenzitetu vektora.

![image39](images/entries/77156534-ed1c6380-6a75-11ea-8b97-a13d3ea27ede.webp)

![image40](images/entries/77156669-2c4ab480-6a76-11ea-9209-d0144fbfc3f0.webp)

![image41](images/entries/77156736-5bf9bc80-6a76-11ea-827b-bb55ce52b814.webp)

Razvoj ove mogućnosti finansirao je [Deltares](https://www.deltares.nl/en/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Čuvanje stila mrežnog sloja
Dodata je opcija čuvanja stila mrežnog sloja u QML datoteku, kao kod vektorskih i rasterskih slojeva.

Preuređen je i meni stilova svojstava rasterskih i vektorskih slojeva. ![image42](images/entries/76421493-1fdda200-637a-11ea-9e4b-71a596b18dd9.webp)

Razvoj ove mogućnosti finansirala je [Artelia Group](https://www.arteliagroup.com/en)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Iscrtavač 1D mreže
Ažuriranje na [MDAL 0.5.90](https://github.com/lutraconsulting/MDAL/releases/tag/0.5.90)

Početna realizacija [podrške za 1D elemente mrežnih slojeva](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/164)

Jednodimenzionalne mreže sastoje se od čvorova i ivica. Ivica povezuje dva čvora i može imati pridružene podatke (skalare ili vektore). Mreža ovog tipa može se, na primer, koristiti za modelovanje gradskog odvodnog sistema.

Na kartici okvira mreže postoje nove opcije za prikaz jednodimenzionalne mreže (ivica) ![image43](images/entries/75885078-2aea7c80-5e26-11ea-8435-eef74afce7b7.webp)

Za podatke na jednodimenzionalnoj mreži (ivicama ili čvorovima) takođe postoje nove opcije na kartici kontura

![image44](images/entries/75885122-3b9af280-5e26-11ea-96a3-f4a4e48c040e.webp)

Imajte u vidu da nisu dostupne sve mogućnosti koje postoje za dvodimenzionalne mreže, naročito
- Podrška kalkulatora mreže za jednodimenzionalne mreže
- 3D iscrtavanje jednodimenzionalnih mreža
- Identifikacija i grafikoni u dodatku Crayfish (biće dodati kasnije u narednom zahtevu za izmenu)

Neke funkcije nisu potrebne za jednodimenzionalne mreže, posebno
- Izvoz kontura mreže

Ovu mogućnost je razvio [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Mogućnost: pojednostavljivanje mreže
Pošto sloj mreže može imati milione trouglova, iscrtavanje može biti veoma sporo, naročito zato što se u prikazu iscrtavaju svi trouglovi čak i kada su premali da bi bili vidljivi.

Za takve situacije ova mogućnost pruža opciju pojednostavljivanja mreže. Pojednostavljivanjem nastaje jedna ili više pojednostavljenih mreža koje predstavljaju nivoe detalja. Prilikom iscrtavanja bira se odgovarajući nivo detalja kako bi prikaz mreže bio prilagođen trenutnom pogledu.

Nova kartica u prozoru svojstava sloja mreže omogućava korisniku da promeni podešavanja:
- Faktor redukcije služi za pojednostavljivanje mreže; broj trouglova na svakom nivou detalja približno je jednak broju trouglova na prethodnom nivou podeljenom faktorom redukcije
- Maksimalna rezolucija mreže: ovo je prosečna veličina trouglova (u pikselima) koji se mogu prikazati; ako je prosečna veličina mreže manja od ove vrednosti, prikazuje se mreža sa nižim nivoom detalja, odnosno mreža čija je prosečna veličina tek nešto veća od maksimalne rezolucije mreže.

![image45](images/entries/74750757-9e936380-5242-11ea-98cf-a0e3e6694831.webp)

Ova mogućnost ubrzava iscrtavanje, kao što je prikazano u ovim tabelama (rezultati su u milisekundama): ![image46](images/entries/74750903-d69aa680-5242-11ea-9be3-0af7b2beacaf.webp)

Demonstracioni GIF pre izmene: ![image47](images/entries/74751034-0cd82600-5243-11ea-8a02-de78a337f299.gif)

Posle izmene: ![image48](images/entries/74751042-12357080-5243-11ea-80cb-2a3217d03a78.gif)

Razvoj ove mogućnosti finansirao je [BMT](https://www.bmt.org/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## 3D mogućnosti
### Mogućnost: strelice za iscrtavanje skupova podataka sloja mreže u 3D prikazu
Ova mogućnost dodaje opciju prikazivanja strelica na 3D objektu skupa podataka sloja mreže, u zavisnosti od vektorskog skupa podataka.

Za iscrtavanje strelica koristi se skup podataka izabran za iscrtavanje vektora u 2D prikazu.

Na isti način, boja strelica određuje se u podešavanjima 2D iscrtavanja vektorskog skupa podataka.

U 3D podešavanjima korisnik može odrediti razmak strelica i da li je njihova veličina fiksna ili srazmerna intenzitetu.

Ovo podešavanje razmaka određuje i maksimalnu veličinu strelica, jer se strelice ne mogu preklapati. ![image49](images/entries/76225819-6a80e200-61f3-11ea-88da-43e70c358530.webp)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Rasporedi za štampu
### Mogućnost: vremenska podešavanja za stavke karte u rasporedu
Ova mogućnost dodaje odeljak koji se može skupiti u prozor za podešavanje stavke karte u rasporedu, u kome korisnici mogu uključiti i zadati vremenski opseg za iscrtavanje sadržaja karte.

Početni i završni datum i vreme mogu biti određeni podacima, što je korisno u kombinaciji sa objektima atlasa.

![image50](images/entries/265d07738c1cec8a398ce5503330a520f98d4526.gif)

Razvoj ove mogućnosti finansirao je iMHere Asia

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Mogućnost: sortiranje atributske tabele prema polju koje nije prikazano u tabeli
Umesto istog modela podataka za prikazane kolone i kolone za sortiranje, sada se koriste dva modela podataka. Oni koriste isti API i osnovnu klasu jer su veoma slični.

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: podešavanje deljenja legende zasebno za svaki sloj
Ovo omogućava korisnicima da za svaki sloj ručno zamene podrazumevano podešavanje legende za „deljenje slojeva“, dvostrukim klikom na sloj u panelu legende rasporeda i izborom da li taj sloj:
- Prati podrazumevano podešavanje legende za deljenje
- UVEK može biti podeljen u više kolona (bez obzira na podešavanje legende)

or
- NIKADA ne može biti podeljen u više kolona (bez obzira na podešavanje legende)

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: prilagođavanje simbola podeljaka i potpodeljaka nezavisno od horizontalnog simbola crtičastog razmernika
Omogućava drugačije oblikovanje simbola podeljaka i potpodeljaka u odnosu na simbol horizontalne linije u crtičastom razmerniku

Sponzorisao SLYR

Nadovezuje se na veliki trud koji je uložio \@agiudiceandrea!

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: zamena podrazumevanog simbola za čvor legende
Ovo omogućava korisnicima da po želji prilagode izgled simbola za čvor legende, na primer da podese boje ili veličine simbola kako bi uzorak simbola bolje predstavljao izgled odgovarajućih objekata na karti.

Korisno je za naglašavanje širine simbola ili ručno podešavanje boja poluprovidnih simbola, kako bi boje odgovarale stvarnom izgledu simbola iscrtanih preko sadržaja karte. Takođe omogućava podešavanje razmaka i pomeraja markera u linijama sa markerima, kako bi markeri bili lepo raspoređeni u uzorku legende.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: ručno umetanje preloma kolona u legendama
Dodaje opciju da se pri podešavanju stavke legende postavi prelom kolone pre stavke, čime se ona premešta u novu kolonu.

Ovo daje korisniku kontrolu nad sadržajem kolona kada automatsko formiranje kolona ne daje željene rezultate.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: dodavanje potpodeljaka u desne segmente crtičastog razmernika
Dodaje mogućnost pravljenja potpodeljaka za segmente u desnom delu crtičastog razmernika.

Crtičasti razmernik sa crticama nagore ![image51](images/entries/80860629-47116b00-8c69-11ea-83d8-61f27cb77e68.webp)

Crtičasti razmernik sa crticama u sredini ![image52](images/entries/80860663-6c9e7480-8c69-11ea-94a3-8d0e8544867d.webp)

Crtičasti razmernik sa crticama nadole ![image53](images/entries/80860675-7b852700-8c69-11ea-984d-584eff1e3c95.webp)

Svojstva stavke razmernika — grupa Segmenti ![image54](images/entries/81009703-653bbe80-8e55-11ea-9286-4850b32edb23.webp)

Ponašanje segmenata na levoj strani razmernika ostaje nepromenjeno.

Ovu mogućnost razvio je [Andrea Giudiceandrea](https://api.github.com/users/agiudiceandrea)
### Mogućnost: zamena veličine uzorka legende za pojedinačne stavke
Omogućava korisnicima da dvostrukim klikom na čvor zamene veličinu uzorka simbola za pojedinačne čvorove legende

Širina i visina mogu se zasebno zameniti; kada zamena nije podešena, čvor koristi podrazumevanu širinu ili visinu.

Sponzorisao SLYR ![image55](images/entries/80325577-0edce780-8879-11ea-82bd-8f323a4c68ab.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: kontrola horizontalnog razmaka pre grupa, podgrupa i simbola legende
Pruža fleksibilnost za „ugnežđivanje“ grupa, podgrupa i simbola legende i mnogo veću kontrolu nad položajem stavki legende.

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: upravljanje oblicima uzoraka legende kroz upravljač stilovima
Ovo unapređenje dovršava nedavni rad na prilagođavanju oblika uzoraka legende, dodavanjem podrške za prilagođene oblike uzoraka legende u upravljač stilovima!

Sada nam još samo treba zaista lep skup podrazumevanih oblika uzoraka koji ćemo isporučiti!

![image56](images/entries/79927419-0c4a4e80-8483-11ea-9b87-7ed8b393d349.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: podešavanje oblika uzoraka legende dvostrukim klikom na stavke legende
Omogućava korisnicima da zadaju prilagođene oblike uzoraka legende unosom WKT teksta koji predstavlja geometriju uzorka.

Sponzorisao SLYR

![image57](images/entries/79714030-ea31be80-8312-11ea-8b6f-f40e3eea04b1.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: lepljenje slika neposredno u rasporede
Ugrađuje nalepljenu sliku u raspored.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: usklađivanje rotacije stavki markera sa kartama
Ovo omogućava pravljenje strelica severa od simbola markera, uz iste opcije koje postoje za stavke slike koje služe kao strelice severa.

Kada marker služi kao strelica severa, rotacija karte DODAJE SE postojećoj rotaciji simbola markera (na primer, ako trouglasti marker morate rotirati za 90% da bi pokazivao pravo nagore, on će i dalje pravilno raditi kao strelica severa!)

![image58](images/entries/78468312-2c2b0400-775a-11ea-926e-2acf7ec15aa4.webp)

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: novi tip stavke za simbole markera
Omogućava postavljanje simbola markera neposredno u rasporede, na primer za ručno postavljanje markera preko stavke karte ili pravljenje naprednih prilagođenih legendi.

Ranije je za ovo trebalo improvizovati, na primer crtanjem pravougaonika pomoću simbola ispune sa centroidom. Mnogo je bolje imati namenski tip stavke koji omogućava preciznije prilagođavanje (uskoro!)

Sponzorisao SLYR

![image59](images/entries/78419618-c885d580-768a-11ea-959a-8459e19e05df.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: uvoz sadržaja iz ostave za stavke fiksne tabele
U uređivač tabela u QGIS-u dodata je nova mogućnost uvoza sadržaja iz ostave, radi bržeg uređivanja i pravljenja stavki fiksnih tabela u rasporedu.

![image60](images/entries/e7f2b64e48b0726bc03e2d4fa9424feabde1808d.gif)

Razvoj ove mogućnosti finansirao je iMHere Asia

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Mogućnost: stil „razlomak“ za formatiranje brojeva
Ovaj stil predstavlja decimalne brojeve običnim razlomcima, na primer „3/4“ umesto 0.75.

Opcije uključuju korišćenje Unicode znakova za eksponente i indekse radi lepše tipografije, na primer ¹⁷/₂₃ (ovo je podrazumevani režim; kada se opcija isključi koristi se oblik „17/23“). Postoji i opcija korišćenja posebnih Unicode znakova za određene razlomke, kada takav znak postoji, na primer ½ ili ¾.

Ovo konačno omogućava pravljenje razmernika sa razlomcima za prikaz rastojanja, na primer 0 \-\-\-\-- ½ \-\-\-\-- 1 km (umesto 0 \-\-\-\-\-- 0.5 \-\-\-\-\-- 1km)

Sponzorisao SLYR

![image61](images/entries/77267662-0c71f580-6cef-11ea-9956-917e1d6ef496.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: stilovi razmernika „stepenasta linija“ i „šuplji“
Dodaje dva nova stila razmernika (koji postoje u ArcMap-u, ali ih ranije nije bilo moguće napraviti u QGIS-u)

Stil stepenaste linije:

![image62](images/entries/77247015-c1b59680-6c78-11ea-92a9-7bbb2ba8638a.webp)

Šuplji (poznat i kao „južnoafrički“) stil:

![image63](images/entries/77247024-dc880b00-6c78-11ea-827a-344645cec248.webp)

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: podešavanje stila linije razmernika standardnim QGIS linijskim simbolima
Umesto prethodnih podešavanja boje, širine i završetaka linija razmernika, sada nudimo kompletan linijski simbol za naprednije oblikovanje.

Ujedno je urađeno i određeno sređivanje koda.

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: prerada korisničkog interfejsa i ponašanja stavke slike
Dodaje izričit izbor između SVG i rasterskih izvora slika, što omogućava pojednostavljenje panela za podešavanje slika u rasporedu skrivanjem opcija koje se ne odnose na izabrani izvor. Takođe omogućava:
- Ponovno korišćenje standardnog stablastog birača SVG slika, koji učitava slike u pozadinskoj niti
- Korišćenje standardnog polja za izbor SVG i drugih slika, koje podržava prevlačenje slika i pruža opcije ugrađivanja slika i povezivanja sa izvorima na internetu

Krajnji cilj je da se korisnicima omogući ugrađivanje slika u rasporede i šablone rasporeda

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: upravljanje koordinatnim referentnim sistemom pomoću promenljive
Ovo omogućava upravljanje koordinatnim referentnim sistemom karte pomoću promenljive.

![image64](images/entries/74844265-348ac500-52fb-11ea-9198-78f4f9022ac1.webp)

Povezano sa #34547

Ovu mogućnost razvio je [Alex](https://api.github.com/users/roya0045)
## Izrazi
### Mogućnost: Novi izrazi
- `ascii`
- `make_interval` Omogućava neposredno pravljenje intervala od vrednosti godina, meseci, nedelja, dana, sati, minuta i sekundi, bez prethodnog pravljenja tekstualnog prikaza intervala
- `maptip`
- `layer_property('distance_units')`
- `display_expression`
- `eval_template`
- `make_date`
- `make_time`
- `make_datetime`
- `close_line`
- `is_multipart`
- minimum i maksimum Z i M vrednosti geometrije
- `@frame_number`
- `@frame_rate`
- `@frame_duration`
- `@map_start_time` Početak vremenskog opsega karte (kao vrednost datuma i vremena)
- `@map_end_time` Kraj vremenskog opsega karte (kao vrednost datuma i vremena)
- `@map_interval:` Trajanje vremenskog opsega karte (kao vrednost intervala)
- `@animation_start_time`
- `@animation_end_time`

Ovu mogućnost razvili su Etienne Trimaille, Jan Caha, Julien Monticolo i Nyall Dawson
### Mogućnost: pregled objekata za pretpregled u uređivaču izraza
Ovo dodaje pregled objekata u uređivač izraza, tako da se mogu pregledati objekti i videti rezultat izraza ![image65](images/entries/80604352-e6e4b400-8a31-11ea-8f3b-8c864e124c78.webp)

Dodat je novi element korisničkog interfejsa: `QgsFeaturePickerWidget`. Za sada je to jednostavna padajuća lista, ali nasleđuje klasu elementa interfejsa, pa kasnije možemo dodati dugme za izbor na karti. Ponaša se isto kao odgovarajuća komponenta u elementu za referencu relacije (padajuća lista sa mogućnošću uređivanja).

Oslanja se na isti osnovni model (`QgsFeatureFilterModel`). Nova apstraktna klasa `QgsFeaturePickerModelBase` objedinjuje njihovu logiku, a novi model naziva se `QgsFeaturePickerModel`. U osnovi, `QgsFeaturePickerModel` koristi identifikator objekta za prepoznavanje objekata, dok `QgsFeatureFilterModel` koristi listu atributa (strane ključeve relacije). Time se donekle rasterećuje prethodni model, koji je bio prilično pretrpan.

Uzgred, pokušao sam da koristim šablone za `QgsFeaturePickerModelBase`, ali pošto se šabloni ne mogu kombinovati sa Q_OBJECT, činilo se da bi alternative učinile kod manje čitljivim.

Dodati su testovi.

Sponzorisala **švajcarska korisnička grupa QGIS-a**!

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: uklanjanje prilagođenih funkcija
Dodaje dugme za uklanjanje na karticu uređivača funkcija u prozoru za pravljenje izraza, kako bi se korisničke funkcije mogle ukloniti iz QGIS-a bez otvaranja direktorijuma korisničkog profila.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: uređivanje, uvoz i izvoz korisničkih izraza
Dodato je novo dugme koje omogućava uređivanje sačuvanih izraza. Aktivno je samo kada je korisnički izraz izabran u stablu izraza. Kada se pritisne, otvara prozor za uređivanje trenutno izabranog korisničkog izraza. Promena naziva izraza pravi kopiju postojećeg izraza. [Demonstracija](https://imgur.com/w3UEOoR)

**Uvoz/izvoz**

Dodato je novo dugme sa menijem koje omogućava uvoz i izvoz korisničkih izraza iz JSON fajla i u njega. Klik na bilo koju stavku menija otvara prozor za izbor izvornog ili odredišnog JSON fajla sa izrazima. U slučaju sukoba naziva, dodatni prozor pita da li postojeći izraz treba prepisati ili preskočiti. [Demonstracija uvoza i izvoza](https://imgur.com/0eiaFfu)

Ovu mogućnost je razvio [Ivan Ivanov](https://api.github.com/users/suricactus)
## Digitalizacija
### Mogućnost: namenski režim izbegavanja presecanja i preklapanja geometrija
Ova verzija QGIS-a donosi novo namensko podešavanje režima izbegavanja presecanja i preklapanja geometrija pri digitalizaciji objekata.

| Dostupna su sledeća tri režima:

|

Dozvoli presecanja i preklapanja

|

Izbegni presecanja i preklapanja na aktivnom sloju

|

Izbegni presecanja i preklapanja na korisnički definisanoj listi slojeva.

|

Listu slojeva za treći režim korisnik podešava pomoću elemenata za napredno podešavanje prianjanja.

![image66](images/entries/caa646295d6f1cf6297864810637e9f8ceddc102.webp)

Razvoj ove mogućnosti finansirao je [OpenGIS.ch](http://www.opengis.ch/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Mogućnost: novi režimi prianjanja — centroid i sredina segmenta
Ova mogućnost unapređuje [režime prianjanja u QGIS-u](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/107), približavajući ih načinu rada CAD alata.

Dodaje dva nova režima: prianjanje na centar geometrije (centroid) i na sredinu segmenta.

Kako bi se omogućio izbor novih režima, istovremeno se može izabrati više režima prianjanja.

![image67](images/entries/71798125-35201280-3051-11ea-959d-a5897ca3391a.webp)

Redosled prioriteta za prianjanje je sledeći: - Čvor, presek - Sredina - Centroid - Ivica - Površina

![image68](images/entries/71799417-7e726100-3055-11ea-8e07-3792dbc741c2.gif)

Sponzori: grupa Qwat / Ville de Lausanne ( \@ponceta \@dsavary ) / Oslandia i nešto slobodnog vremena

Ovu mogućnost razvio je [lbartoletti](https://api.github.com/users/lbartoletti)
### Mogućnost: prianjanje na objekat koji se trenutno digitalizuje
Prianjanje sada podržava i objekat koji se trenutno digitalizuje. Ova opcija uključuje se ili isključuje novim dugmetom na traci alata za prianjanje.

Ovo omogućava korisne načine uređivanja nalik CAD alatima, kao što su zatvaranje objekata pod uglom od 90° ili precizno poravnavanje segmenata unutar objekta. Veoma je efikasno kada se naviknete na korišćenje prečice alt+a za zaključavanje ugla.

![image69](images/entries/81065380-a37bc100-8edb-11ea-8aed-6fd52d843a26.gif)

Razvoj ove mogućnosti finansirali su Kanton Solothurn i Land Vorarlberg

Ovu mogućnost razvio je [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Mogućnost: praćenje sada podržava zakrivljene geometrije
Alat za praćenje sada pravi zakrivljene geometrije kada se radi na sloju koji podržava takve geometrije.

![image70](images/entries/79769829-e3b04080-832c-11ea-9029-981e3a3ecf1b.gif)

Podrška je još eksperimentalna, pa ovu mogućnost treba uključiti u opcijama digitalizacije.

Razvoj ove mogućnosti finansirali su ecoptima i Planteam

Ovu mogućnost razvio je [Olivier Dalang (OPENGIS.ch)](https://api.github.com/users/olivierdalang)
## Obrasci i vidžeti
### Mogućnost: uređivanje veza u elementu za izbor fajla
Veze u obrascu sada se mogu uređivati u elementu za izbor fajla, kada on nije podešen samo za čitanje.

![image71](images/entries/81038564-bcb64a80-8ea6-11ea-8289-46340dee9a88.gif)

Sponzorisala švajcarska korisnička grupa QGIS-a

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: oznake (alternativni nazivi) određene izrazom
Ova nova mogućnost omogućava izračunavanje oznaka obrasca (alternativnih naziva) u kontekstu obrasca.

![image72](images/entries/78998144-46912300-7b48-11ea-9fbf-232d11fbeff6.webp)

![image73](images/entries/78904645-26486200-7a7d-11ea-84b0-b9e96c0c9797.gif)

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: dodavanje opisa u element za relaciju vrednosti
Dodaje opciju pridruživanja opisa svakoj vrednosti u elementu za relaciju vrednosti. Opis se prikazuje kao oblačić sa savetom

Oprostite zbog različitih jezika u demonstracionom video-snimku.

![image74](images/entries/76538031-f195ba80-647e-11ea-9a41-271576e315bc.gif)

Ovu mogućnost je razvio [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Mogućnost: novi element za naziv tabele baze podataka
U QGIS je dodat novi element korisničkog interfejsa za izbor nove tabele iz postojeće veze sa bazom podataka:

![image75](images/entries/76504669-70233580-6448-11ea-9194-173ae0d344ce.gif)

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: pristup trenutnim vrednostima roditeljskog obrasca iz podređenih obrazaca
Ova mogućnost dodaje opciju korišćenja trenutnih vrednosti iz roditeljskog obrasca u izrazima za filtriranje (za sada samo u elementima za relaciju vrednosti, za višestepene filtere).

Dodat je novi opseg „parentForm“, kao i novi skup funkcija i promenljivih za pristup roditelju iz ugrađenog podređenog obrasca. Nove funkcije i promenljive osmišljene su po uzoru na postojeće „current_value“, „current_feature“ i druge.

Nove funkcije i promenljive dostupne su i kada se roditeljski obrazac otvori za novi objekat koji još nije sačuvan niti smešten u bafer. To olakšava pravljenje višestepenih filtera zasnovanih na roditeljskim vrednostima pri dodavanju podređenih objekata iz nesačuvanog roditeljskog obrasca.
### Primer
![image76](images/entries/75692656-28f9af80-5ca6-11ea-8dd6-9a4bf454f5b7.gif)
### Nove funkcije i promenljive
![image77](images/entries/75693398-2ba8d480-5ca7-11ea-8be0-9643f8841c89.webp) ![image78](images/entries/75693402-2cda0180-5ca7-11ea-9d65-f0c00e26180e.webp) ![image79](images/entries/75693404-2d729800-5ca7-11ea-889d-5aa73bc131ce.webp)

Finansirala: **ARPA Piemonte**

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: element relacije — polje za skrivanje dugmeta za čuvanje izmena podređenih objekata
Ovo je veoma korisno za ugrađene obrasce.

Finansirala: **ARPA Piemonte**

![image80](images/entries/75524592-82e04800-5a0e-11ea-9333-461a0d02a1c0.webp)

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: prinudno sprečavanje iskačućeg prozora elementa relacije
Dodaje opciju u podešavanja elementa relacije koja sprečava otvaranje iskačućeg obrasca kada se novi objekti dodaju u kontekstu ugrađenog obrasca.

Ova opcija ima prednost nad podešavanjem na nivou obrasca, koje i dalje može biti poželjno kada se obrazac koristi samostalno.

![image81](images/entries/75249972-9786cb00-57d7-11ea-8100-3426d32831db.webp)

Napomena: konačan naziv je **Prinudno sakrij obrazac pri dodavanju objekta**

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
## Легенда слоја
### Mogućnost: premeštanje na dno u kontekstnom meniju stabla slojeva
Premeštanje slojeva u velikim projektima olakšano je opcijom *Premesti na vrh*, ali je podloge i dalje trebalo ručno premeštati na dno liste slojeva, što je bilo nepraktično u velikim stablima slojeva. Ova mogućnost dodaje opciju *Premesti na dno* u kontekstni meni stabla slojeva, koja radi na isti način kao opcija za premeštanje na vrh.

Ovu mogućnost razvio je [uclaros](https://api.github.com/users/uclaros)
### Mogućnost: dugme Dodaj grupu grupiše izabrane slojeve kada ih je izabrano \>= 2
Kada je izabrano više slojeva i korisnik pritisne dugme *Dodaj grupu*, pravi se nova grupa u koju se smeštaju i izabrani slojevi! ![image82](images/entries/76710403-f624d200-670f-11ea-9a41-13420c7940e3.gif)

Ovu mogućnost razvio je [uclaros](https://api.github.com/users/uclaros)
### Mogućnost: preimenovanje trenutne teme karte
Ovo dodaje opciju preimenovanja teme karte iz padajućeg menija tema karte.

![image83](images/entries/78195435-e29f9800-747f-11ea-95d2-604be58cf229-1.gif)

Ovu mogućnost razvio je [Harrissou Sant-anna](https://api.github.com/users/DelazJ)
### Mogućnost: uključivanje i isključivanje SVIH izabranih slojeva tasterom za razmak
Menja vidljivost trenutno izabranih slojeva ili grupa pomoću tastera za razmak: ![image84](images/entries/77874799-cff64a80-7256-11ea-974b-c4084d1e01ae.gif)

Ovu mogućnost razvio je [Ivan Ivanov](https://github.com/suricactus)
## Alatke za analizu
### Mogućnost: više funkcija u beležniku mrežnih zahteva
Dodaje još nekoliko korisnih alata u beležnik mrežnih zahteva:
- Копирај URL
- Kopiraj zahtev kao JSON
- Sačuvaj dnevnik u fajl (nakon upadljivog upozorenja da dnevnik može sadržati osetljive podatke i da ga treba smatrati poverljivim)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: ugrađeni alat za beleženje mrežnih zahteva
Ovaj alat, dostupan iz novog panela razvojnih alata koji se otvara tasterom F12, izvorna je implementacija dodatka za beleženje mrežnih zahteva autora \@rduivenvoorde.

Prikazuje listu tekućih i završenih mrežnih zahteva, uz mnoštvo korisnih detalja kao što su status zahteva i odgovora, zaglavlja, greške, greške u SSL podešavanjima, isteci vremena, stanje keša i drugo.

Donosi i brojna poboljšanja i korisne mogućnosti, kao što su filtriranje zahteva prema delu URL adrese i statusu. Desnim klikom na zahtev možete otvoriti URL u pregledaču ili ga kopirati kao cURL komandu.

Zašto ovo želimo kao ugrađeni alat umesto dodatka? Evo razloga:
- Veoma je koristan, pa je dobro da bude odmah dostupan
- Prebacivanjem u c++ možemo pokrenuti beleženje mnogo ranije nego što bi to mogao dodatak. To omogućava da dnevnik sadrži dodatne informacije, kao što su zahtevi drugih dodataka pokrenuti pre učitavanja dodatka za beleženje mrežnih zahteva, kao i drugi ugrađeni zahtevi, na primer za preuzimanje vesti
- Performanse Python dodatka bile su stalni problem. Iako je ovo gotovo neposredno prenošenje iste implementacije, svi problemi sa performansama su nestali. Klase izvršavaju neke veoma zahtevne operacije nad listama, što je verovatno uzrok slabih performansi u Python-u.

![image85](images/entries/77712469-95ef3380-701f-11ea-8fec-3eded258b4e9.gif)

Razvoj ove mogućnosti finansirala je [Meteorološka služba Kanade](https://weather.gc.ca)

Ovu mogućnost razvio je [Nyall Dawson (za Kartoza)](https://api.github.com/users/nyalldawson)
## Обрада
### Mogućnost: zbirka algoritama za generisanje nasumičnih rastera
Ovom mogućnošću dodali smo veliku zbirku algoritama za pravljenje rastera sa nasumičnim brojevima. Algoritmi mogu praviti nasumične rastere sa određenim raspodelama slučajnih brojeva. Dostupne su sledeće raspodele:
1. Направи насумични растерски слој (биномна расподела)
2. Направи насумични растерски слој (експоненцијална расподела)
3. Направи насумични растерски слој (гама расподела)
4. Направи насумични растерски слој (негативна биномна расподела)
5. Направи насумични растерски слој (нормална расподела)
6. Направи насумични растерски слој (Поасонова расподела)
7. Направи насумични растерски слој (равномерна расподела)

![image86](images/entries/6304472935d29f8292cf24c7cb0198e95a4de137.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Mogućnost: sloj vektorskih pločica — deo 8 (upis kroz obradu)
Ova mogućnost dodaje integraciju upisa vektorskih pločica u obradu. To je samo omotač oko postojeće klase QgsVectorTileWriter.

Novi algoritmi u kutiji alata za obradu:

![image87](images/entries/81117303-224a1b80-8f27-11ea-851d-f4271ce66ed3.webp)

Parametri algoritma za XYZ:

![image88](images/entries/81117371-4279da80-8f27-11ea-9d8b-bbe1c78d9bf1.webp)

Parametri algoritma za MBTiles:

![image89](images/entries/81117466-6ccb9800-8f27-11ea-85e7-9c9a1df87920.webp)

Lista ulaznih slojeva:

![image90](images/entries/81117708-d6e43d00-8f27-11ea-866a-0c3bdbd97291.webp)

Detalji ulaznog sloja:

![image91](images/entries/81117621-ae5c4300-8f27-11ea-993b-782d7de4a10e.webp)

Razvoj ove mogućnosti finansirala je [zajednica QGIS-a](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Ovu mogućnost je razvio [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Mogućnost: novi algoritam modelara za pravljenje uslovnih grana
Ovaj algoritam omogućava korisnicima da postave više uslova pomoću QGIS izraza, na osnovu čijih se rezultata odgovarajuća grana modela izvršava ili preskače.

![image92](images/entries/79409609-b6d4f400-7fe1-11ea-8f7a-f42542f3fbfe.gif)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: promena redosleda ulaza modela
Umesto nametanja gotovo nasumičnog redosleda ulaza modela, ova mogućnost dodaje opciju „Promeni redosled ulaza modela“ u uređivač modela, koja omogućava tačno određivanje redosleda ulaza prikazanih korisnicima modela.

Nema više nelogičnog redosleda, poput izbora polja pre izbora sloja kome to polje pripada!

Sponzorisao NaturalGIS

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: odložena provera ispravnosti modela
Umesto zahteva da svi podređeni algoritmi odmah budu ispravni i da svi parametri budu pravilno popunjeni, ova mogućnost odlaže proveru modela do izvršavanja ili pokretanja nove radnje „Proveri model“.

Čest izvor nezadovoljstva uređivačem modela u QGIS-u jeste stalni zahtev da modeli budu ispravni, čak i dok se još izrađuju. Zbog toga nije moguće dodati komponentu modelu i samo delimično popuniti njena podešavanja — sve se mora uneti odmah. Ako usred tog postupka shvatite da treba nešto promeniti u drugom delu modela, to nije moguće bez otkazivanja i gubitka svih već unetih podešavanja.

Ovom izmenom provera modela odlaže se do izvršavanja. Modeli mogu privremeno biti neispravni, na primer imati komponente algoritama koje su samo delimično podešene. Nedostajuće obavezne vrednosti sada se mogu uneti kasnije, bez gubitka postojećih podešavanja. Ako se pokrene neispravan model, korisnik dobija opisno upozorenje o izmenama potrebnim da bi se podešavanje modela dovršilo.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: podrška za različite tipove rasterskih podataka u algoritmu za pravljenje konstantnog rasterskog sloja
Ovom mogućnošću dodali smo novi napredni parametar **OUTPUT_TYPE** za algoritam *Napravi konstantni rasterski sloj*. Pomoću ovog parametra možete zadati izlazni tip podataka konstantnih rasterskih slojeva.
- Bajt
- 16-bitni ceo broj
- 16-bitni ceo broj bez predznaka
- 32-bitni ceo broj
- 32-bitni ceo broj bez predznaka
- 32-bitni broj sa pokretnim zarezom
- 64-bitni broj sa pokretnim zarezom

![image93](images/entries/b7b0b73f7d48104cb49f33ed2d453a70d188cbd6.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Mogućnost: dodat algoritam za zaokruživanje rastera
Ovim novim algoritmom za obradu omogućavamo QGIS-u da **zaokružuje vrednosti rastera**.

Glavna funkcija algoritma je standardno zaokruživanje vrednosti ćelija sa pokretnim zarezom nagore, na najbližu vrednost ili nadole, odnosno zaokruživanje na stepene osnove *n* koju zadaje korisnik. Algoritam se može koristiti sa rasterima svih tipova, čak i bajtovskim i celobrojnim pri zaokruživanju na stepene n, a izlaz ima isti tip podataka kao ulazni raster. Standardno zaokruživanje celobrojnog rastera samo će ga kopirati i prikazati upozorenje.

Primer prikazuje izlazni raster zaokružen na umnoške broja 10

![image94](images/entries/650983141141fc954abc96f79e5255e4634c5051.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Mogućnost: kopiranje, isecanje i lepljenje komponenti modela
Ova mogućnost omogućava korisnicima da kopiraju i nalepe komponente modela, kako unutar istog modela tako i između različitih modela

![image95](images/entries/78641463-a099aa80-78f4-11ea-8c0b-c6b6b72f0e7d.gif)

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: dodavanje rezultata obrade postojećim slojevima
Pri dodavanju rezultata korisnici mogu pomoću panela za preslikavanje polja ručno odrediti kako će se polja povezati sa poljima odredišnog sloja:

![image96](images/entries/78631098-b9976100-78de-11ea-8f18-f7c7473e0945.gif)

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: pravljenje grupnih okvira u modelima
Dodaje sledeće funkcije uređivaču modela:
- Mogućnost prilagođavanja boje pojedinačnih komentara u modelu
- Omogućava pravljenje „grupnih okvira“ u modelima, koji vizuelno označavaju logički povezane komponente modela (na primer korake pripreme podataka, korake izračunavanja NDVI i slično). Korisnici mogu prilagoditi boju i naslov grupnih okvira.
- Omogućava neposredan prelazak na grupne okvire iz menija Prikaz, što olakšava navigaciju složenim modelima.

![image97](images/entries/78090538-bba87e00-740d-11ea-9476-144163d8f1ca.gif)

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: obrada — prikaz ulaznih i izlaznih vrednosti podređenih algoritama posle pokretanja modela u uređivaču
Slika to najbolje objašnjava! Nakon pokretanja algoritma kroz uređivač sada vidite izračunate ulazne i izlazne vrednosti za svaki podređeni algoritam:

![image98](images/entries/77991113-5d749000-7366-11ea-986c-652f6e2229e7.webp)

Ovo je veoma korisno za otklanjanje grešaka u modelima — dobijate mnogo jasniji vizuelni prikaz toka vrednosti kroz model.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: algoritam „Sačuvaj dnevnik u fajl“ za modele
Ovaj algoritam čuva sadržaj dnevnika izvršavanja u fajl, zaključno sa tačkom u modelu na kojoj se izvršava algoritam za čuvanje dnevnika.

Može se koristiti za automatsko čuvanje dnevnika otklanjanja grešaka tokom izvršavanja modela, radi kasnijeg pregleda i transparentnosti.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: pokretanje algoritama neposredno nad izvorima iz baza podataka i drugim izvorima van diska, bez prethodnog učitavanja u projekat
Ova izmena omogućava korisnicima da za sve ulaze objekata u obradi neposredno izaberu izvore slojeva koji nisu na disku. Podaci iz slojeva postgres, sql server, oracle, wfs, afs i drugih sada se mogu koristiti direktno, bez prethodnog učitavanja u projekat!

Za to u potpunosti koristimo mogućnosti QGIS pregledača:

![image99](images/entries/77508685-fca50d80-6eb6-11ea-8190-a447847f55d9.gif)

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: napredne opcije ulaza obrade za svaki izvor objekata
Ova mogućnost pruža napredne opcije za svaki izvor objekata, kao što su:
- Mogućnost ograničavanja broja objekata koji se čitaju iz izvora. Korisno tokom razvoja modela, jer se modeli lako mogu probno izvršiti nad malim podskupom ulaznog sloja
- Mogućnost zamene globalne opcije obrade neispravnih geometrija zasebno za svaki ulaz. Sada možete bezbedno ostaviti konzervativno podrazumevano podešavanje „Zaustavi izvršavanje algoritma kada je geometrija neispravna“, a ipak ga lako privremeno zameniti za jedan određeni ulaz!

![image100](images/entries/77395930-64dbec80-6dee-11ea-9590-b7fadcd242c1.gif)

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: prianjanje modela na mrežu u uređivaču
Ovo unapređenje uvodi dve mogućnosti prianjanja u uređivač modela obrade:
1. Korisnici mogu uključiti novu opciju „Uključi prianjanje“ iz menija Prikaz, čime se pri svakom premeštanju ili promeni veličine komponente automatski primenjuje prianjanje na mrežu
2. Nakon izbora komponenti, korisnici mogu izabrati Uređivanje -\> Prioni izabrane komponente na mrežu da bi ručno poravnali samo izabrane komponente.

Dodata je i korisna radnja „Izaberi sve“ za brzo biranje svih komponenti modela.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: algoritmi za filtriranje prema tipu geometrije i tipu sloja u obradi
Ovo unapređenje dodaje dva nova algoritma u obradu:
- „Filtriraj prema tipu geometrije“: ovaj algoritam filtrira objekte prema tipu njihove geometrije. Ulazni objekti usmeravaju se na različite izlaze u zavisnosti od toga da li imaju tačkastu, linijsku ili poligonsku geometriju. To omogućava pravljenje modela koji primenjuju različitu logiku u zavisnosti od tipa geometrije ulaznog sloja.
- „Filtriraj prema tipu sloja“: ovaj algoritam omogućava uslovno grananje modela na osnovu tipa ulaznog sloja. Na primer, omogućava modelu da se prilagodi stvarnom tipu sloja zadatog opštim parametrom „sloj karte“ i na osnovu toga odluči koju granu modela da izvrši.

Dodaje i potreban API koji omogućava algoritmima da odbacuju grane modela na osnovu izračunatih rezultata. Na primer, algoritam koji vraća novu zastavicu *FlagPruneModelBranchesBasedOnAlgorithmResults* dovodi do potpunog preskakanja preostalih delova modela koji zavise od njegovih izlaza AKO algoritam ne vrati određeni izlaz. Ovo je preduslov za budući opšti algoritam za uslovno grananje prema izrazu, a koristi ga i algoritam za filtriranje prema tipu sloja da bi upravljao tokom modela na osnovu tipa ulaznog sloja.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: algoritam „Ukloni null geometrije“ može uklanjati i PRAZNE geometrije
Prazne geometrije ne sadrže koordinate. Zato, kao i *null* geometrije, u strogom smislu nisu prostorni podaci. Kako bi se korisnicima olakšalo čišćenje vektorskog sloja, algoritam *Ukloni null geometrije* sada ima opciju **Ukloni i prazne geometrije**.

![image101](images/entries/76703713-81b34a00-66a1-11ea-9818-ebf771885206.webp)

Razvoj ove mogućnosti finansirala je [SwissTierras Colombia](https://swisstierrascolombia.com/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: višestruki izbor i interaktivna promena veličine u uređivaču modela
Dodaje:
- Mogućnost istovremenog izbora više stavki u uređivaču modela
- Mogućnost promene veličine jedne ili više stavki
- Mogućnost brisanja više izabranih stavki
- Poboljšan rad sa alatima uređivača modela po uzoru na uređivač rasporeda (na primer, alt + space uključuje režim zumiranja prevlačenjem, a alati za izbor rade kao odgovarajući alati u rasporedima: shift+izbor dodaje izboru, ctrl+izbor uklanja iz izbora i slično)
- Izabrane stavke mogu se premeštati tasterima sa strelicama

Reference: ugovor NRCan #3000707093

Evo kako to izgleda u radu, na naročito neuglednom probnom modelu koji koristim!

![image102](images/entries/76388083-f9d4f380-63b3-11ea-8f06-97249e85ac2e.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: poništavanje i ponavljanje radnji u uređivaču modela
QGIS sada lakše oprašta korisničke greške!

Reference: ugovor NRCan #3000707093

Radi upravo kako biste očekivali:

![image103](images/entries/76176510-c8fe8e00-61fc-11ea-90e1-91cbeadcbd4f.gif)

Imajte u vidu da na steku za poništavanje čuvamo celu definiciju modela, a ne samo izmene pogođenih komponenti.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: pamćenje vrednosti parametara između izvršavanja u uređivaču modela
Tokom izrade modela korisnici obično moraju mnogo puta pokrenuti model dok prilagođavaju njegovu strukturu.

Ovom izmenom parametri korišćeni pri pokretanju modela iz uređivača pamte se i čuvaju u modelu, tako da pri svakom novom pokretanju iz uređivača ne morate ponovo zadavati sve željene probne vrednosti ulaznih parametara.

Iterativna izrada modela sada je MNOGO lakša!

Sponzorisao Alta Ehf

Obuhvata i delimično prenošenje prozora uređivača modela iz Python-a u c++, jer c++ \>\> Python.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: komentari u modelima obrade
Ovo omogućava korisnicima da dodaju komentare komponentama modela: ulazima, algoritmima ili izlazima. Komentari se prikazuju povezani sa odgovarajućom komponentom i mogu se slobodno premeštati po modelu.

![image104](images/entries/75851342-26799000-5e35-11ea-8895-a310f01b3823.gif)

Finansirali Fisel + König

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: novi samostalni konzolni alat za izvršavanje algoritama obrade
Novi alat qgis_process omogućava korisnicima da izvršavaju algoritme obrade, kako ugrađene tako i one iz dodataka, neposredno iz konzole.

Pokretanje:
- `qgis_process list` ispisuje potpunu listu svih dostupnih algoritama, grupisanih prema pružaocu.
- `qgis_process plugins` prikazuje dostupne i aktivirane dodatke koji imaju opciju metapodataka hasProcessingProvider (alat učitava samo takve dodatke)
- `qgis_process help algid` ispisuje pomoć i opise ulaza za zadati algoritam, na primer `qgis_process help native:centroids`

`qgis_process run`: pokreće algoritam. Parametri se zadaju sintaksom `--param=value`. Na primer:

    qgis_process run native:centroids --INPUT="my_shapefile.shp" --OUTPUT="centroids.kml"
    
or

    qgis_process run native:buffer --INPUT=/home/me/my.shp --DISTANCE=20 --OUTPUT=/home/me/buffered.shp
    
Tokom izvršavanja algoritma prikazuje se tekstualni pokazatelj napretka, a postupak se može otkazati prečicom CTRL+C

Sponzorisala švedska korisnička grupa

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: novi tip parametra za vrednosti datuma i vremena, datuma ili vremena
Dodaje novi tip parametra QgsProcessingParameterDateTime za rad sa vrednostima datuma, datuma i vremena ili vremena.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: algoritmi za prijavljivanje upozorenja i izuzetaka iz modela
Ovi algoritmi ili upisuju prilagođeno upozorenje u dnevnik obrade ILI prijavljuju izuzetak koji prekida izvršavanje modela.

Može se zadati opcioni uslovni izraz kojim se određuje da li će se upozorenje ili izuzetak prijaviti. To omogućava logiku poput „ako izlazni sloj drugog algoritma sadrži više od 10 objekata, prekini izvršavanje modela“.

Sponzorisali Fisel + König

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: algoritam za popunjavanje NoData ćelija
U novoj verziji QGIS-a uvodimo novi algoritam obrade za popunjavanje NoData ćelija u rasterskom skupu podataka konstantnom numeričkom vrednošću.

Algoritam pretražuje ulazni rasterski skup podataka i popunjava NoData ćelije vrednošću koju zadaje korisnik. Pri tome poštuje tip podataka ulaznog rastera, tako da se, na primer, brojevi sa pokretnim zarezom odgovarajuće obrađuju u celobrojnom rasteru. Izlazni skup podataka neće sadržati NoData ćelije.

![image105](images/entries/6cbf249116a09b4d342729da1e09060b9f0ec52f.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Mogućnost: razne ispravke u obradi
- Dovršena podrška za parametre opsega u GRASS algoritmima;
- Ispravljen neispravan algoritam r.series
- Manje ispravke za r.rescale i r.rescale.eq
- Ispravka alata rasterize
- Sređivanje testova za GRASS GIS

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: prikaz ograničenja polja šablonskog sloja u interfejsu algoritma „Preoblikuj polja“
Pri migraciji podataka važno je poznavati ograničenja ciljnih, odnosno šablonskih slojeva.

Algoritam „Preoblikuj polja“ sada ističe ograničenja i pruža dodatne informacije o njima putem oblačića sa savetima.

![image106](images/entries/75100644-6079a500-559e-11ea-91b6-f99fa05451de.webp)

Razvoj ove mogućnosti finansirala je [SwissTierras Colombia](https://swisstierrascolombia.com/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: novi algoritam pretvaranja u krive
Dodali smo novi algoritam za pretvaranje geometrija sastavljenih od segmenata u zakrivljene geometrije.

Algoritam smatra da uzastopne tačke predstavljaju krivu ako su ravnomerno raspoređene i unutar zadate tolerancije.

![image107](images/entries/c747d86081f3862d9d4bbb2ab067103daceab724.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Opcije aplikacije i projekta
### Mogućnost: projektne promenljive \@layers i \@layer_ids
Dodaje projektne promenljive \@layers i \@layer_ids koje sadrže liste slojeva karte i njihovih identifikatora za sve slojeve trenutnog projekta

Ovo oponaša postojeće promenljive \@map_layers i \@map_layer_ids, ali za razliku od varijanti \@map vraća SVE slojeve projekta, a ne samo one povezane sa podešavanjima karte u trenutnom kontekstu.

Sponzorisao SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Dobavljači podataka
### Mogućnost: dodavanje atributa u prozoru za novi privremeni sloj
Omogućava korisniku da atribute dodaje neposredno u prozoru za novi privremeni sloj, čime se on usklađuje sa drugim prozorima, poput onih za novi Shapefile ili GeoPackage. ![image108](images/entries/81394331-76711d80-912a-11ea-8b86-4f2789adff08.webp)

I dalje je moguće napraviti privremeni sloj bez atributa tako što se na listu ne doda nijedno polje.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: pravljenje DBF tabela bez geometrije iz prozora za novi Shapefile
Omogućava pravljenje običnih DBF fajlova bez pridruženih geometrija iz prozora za novi Shapefile.

![image109](images/entries/81068877-be553200-8ee9-11ea-9a06-a4d30e773cf6.webp)

Pravljenje DBF tabela može biti korisno u određenim slučajevima, a korišćenje spoljnih alata umesto samog QGIS-a je nepraktično. Ova izmena ujedno usklađuje prozor za novi Shapefile sa prozorom za novi GeoPackage, koji već omogućava pravljenje tabela bez geometrije.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: filtriranje WM(T)S liste u prozoru za izvore
Dodaje mogućnost filtriranja lista WMS ili WMTS u prozoru za izvore

WMS ![image110](images/entries/80964825-d0fc3800-8e11-11ea-9961-34edb623458c.webp)

WMTS ![image111](images/entries/80964191-b4abcb80-8e10-11ea-8b80-395dbb37b45c.webp)

Sponzorisala švajcarska korisnička grupa QGIS-a

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: vektorske pločice u upravljaču izvorima podataka i meniju Slojevi
Dodaje novu karticu u upravljač izvorima podataka za upravljanje i dodavanje veza sa vektorskim pločicama, uključujući uvoz i izvoz. Dodaje i odgovarajuću stavku u meni Slojevi.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: uvoz i izvoz veza za ArcGIS MapServer i FeatureServer
Dodaje nedostajuću mogućnost uvoza i izvoza veza za ArcGIS MapServer i FeatureServer.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: XYZ pločice u upravljaču izvorima podataka i meniju Slojevi
Dodaje novu karticu u upravljač izvorima podataka za upravljanje i dodavanje XYZ veza. Dodaje i odgovarajuću stavku u meni Slojevi.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: transakciona grupa za SpatiaLite
Implementacija transakcija za ugrađenog SpatiaLite dobavljača podataka.

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: neposredno čuvanje izlaza u više formata baza podataka i druge korisne stvari
Ovo unapređenje omogućava korisnicima da vektorske izlaze obrade neposredno čuvaju u više formata baza podataka.

Ranije su se izlazi mogli neposredno upisivati samo u postgres baze podataka. Ovom izmenom ta mogućnost postaje fleksibilnija i sada podržava neposredan upis preko svakog pružaoca podataka baze koji implementira API za veze: trenutno postgres, geopackage, spatialite i sql server.

Ovo konačno omogućava neposredno čuvanje izlaza u SQL Server ili SpatiaLite baze podataka, uz već postojeće opcije GPKG i Postgres.

Čim oracle, db2 i drugi implementiraju API za veze, odmah ćemo dobiti podršku i za neposredan upis u njih!

To ostvarujemo pomoću pregledne ugrađene verzije novog elementa za naziv nove tabele baze podataka.

![image112](images/entries/77608752-dab89300-6f69-11ea-9c48-eefca7a4d199.gif)

Ostala korisna poboljšanja obuhvataju:
- Sada možete prevući fajlove ili foldere iz upravljača fajlovima ili QGIS pregledača u izlazne parametre, kako biste lako prepisali te fajlove ili sačuvali rezultat u folderu, na isti način kao kod ulaza
- Zapravo možete pisati skripte koje izlaz šalju neposredno BILO KOM QGIS pružaocu podataka, uključujući oracle i db2; ove mogućnosti se samo ne prikazuju u korisničkom interfejsu jer ti pružaoci još ne podržavaju API za veze

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: namenski tip parametra za veze sa bazama podataka
Omogućava izbor registrovanih veza sa bazama podataka za određeni tip pružaoca podataka baze, koji mora implementirati API za veze.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: PG — prikaz spoljnih tabela
Prikazuje spoljne tabele u pregledaču i prozoru za izbor izvora podataka.

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: podešavanje filtera PG rastera iz aplikacije
Ovo bi trebalo da bude poslednja izmena PG rasterskog pružaoca podataka i omogućava sledeće opcije podešavanja filtera:
- Filter se može zadati u prozoru izvora podataka, kao kod vektorskih slojeva
- Filter se može zadati iz kontekstnog menija stabla legende, kao kod vektorskih slojeva
- Pri promeni filtera ažuriraju se i način iscrtavanja, obuhvat i statistike minimuma i maksimuma
- Novi testovi za novo ponašanje

![image113](images/entries/75894983-49a43f80-5e35-11ea-95a8-a86276b39bbc.gif)

Razvoj ove mogućnosti finansirala je [ARPA Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: Postgres — čuvanje objekata u tabelama sa generisanim poljima
Omogućava ažuriranje i umetanje objekata u PostgreSQL tabele sa generisanim poljima. GENERATED kolone su mogućnost uvedena u PostgreSQL 12 koja omogućava izračunavanje vrednosti kolone iz drugih kolona iste tabele. Time se zamenjuje pravljenje okidača koji bi, na primer, automatski popunjavali i održavali kolonu centroida ili površina poligona iz glavne kolone geometrije.

Ovu mogućnost razvio je [José de Paula Rodrigues N. Assis](https://api.github.com/users/espinafre)
### Mogućnost: podrška za tipove polja Date i DateTime u pružaocima SpatiaLite i razgraničenog teksta
Pružaoci podataka SpatiaLite i razgraničenog teksta sada podržavaju tipove polja Date i DateTime.

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## QGIS Server
### Mogućnost: opcija podešavanja QGIS_SERVER_IGNORE_BAD_LAYERS
Omogućava zamenu podrazumevanog ponašanja pri neispravnim slojevima, koje ceo projekat označava neispravnim.

Kada je postavljeno na TRUE, neispravni slojevi se preskaču, a ostatak projekta postaje dostupan.

Razvoj ove mogućnosti finansirao je [Geoinformatikbüro Dassau GmbH](https://www.gbd-consult.de/home.html)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: serverska podešavanja projekta — atribut expanded
Pored atributa visible i mutuallyExclusive, ovo unapređenje dodaje atribut expanded odgovoru servera GetProjectSettings. To omogućava veb klijentu da vidi koji su elementi stabla slojeva prošireni ili skupljeni i da ih na isti način prikaže u listi slojeva veb karte.

Ovu mogućnost razvio je [mhugent](https://api.github.com/users/mhugent)
### Mogućnost: Parametri NO_MTEXT i FORCE_2D za serverski DXF izvoz
QGIS Server sada podržava nove parametre `NO_MTEXT` i `FORCE_2D` za upravljanje simbolikom teksta i linija u generisanim DXF fajlovima.

Dodaje nedostajuće parametre zahtevu GetDxf.

Ovu mogućnost je razvio [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Mogućnost: provera ispravnosti WMS projekta
Alat za proveru QGIS Server-a je revidiran. Ovaj alat je koristan kada želite da objavite QGIS projekat putem WMS protokola.

Programeri sada mogu pozivati alat za proveru i iz PyQGIS-a, pa ga mogu koristiti i dodaci.

Razvoj ove mogućnosti finansirao je [3Liz](https://www.3liz.com)

Ovu mogućnost razvio je [Etienne Trimaille](https://github.com/Gustry)
### Mogućnost: WebP
> WebP je savremeni format slike koji pruža visok stepen kompresije sa gubicima i bez gubitaka za slike na vebu. WebP pravi manje, sadržajnije slike koje ubrzavaju veb.
> 
> WebP slike bez gubitaka su 26% manje od PNG slika. WebP slike sa gubicima su 25–34% manje od uporedivih JPEG slika pri istoj vrednosti SSIM pokazatelja kvaliteta.

Izvor: <https://developers.google.com/speed/webp>

Uz WebP, QGIS Server sada podržava format koji pruža manje fajlove uz isti kvalitet, pa čak i providnost.

Razvoj ove mogućnosti finansirao je [OPENGIS.ch](https://www.opengis.ch)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Додаци
### Mogućnost: dodaci mogu registrovati prilagođene obrađivače otvaranja projekata
Oni omogućavaju dodacima da prošire prozor „Otvori projekat“ podrškom za nove filtere fajlova, koji se pojavljuju na padajućoj listi formata pored postojeće stavke „QGS projekti“.

Prilagođeni obrađivači otvaranja projekata zatim dobijaju prvu priliku da učitaju fajlove projekata.

Ovo omogućava dodacima da prošire QGIS integrisanom podrškom za otvaranje projekata u drugim formatima osim QGS i QGZ. Na primer, korisnici mogu otvoriti ArcGIS MXD dokumente ili MapInfo WOR radne prostore neposredno iz prozora za otvaranje projekata.

Ovi projekti u drugim formatima dodaju se i na listu nedavnih projekata i početni ekran, pa su u QGIS-u ravnopravni sa izvornim projektima.

Sponzorisao SLYR

![image114](images/entries/78514331-1833e080-77f4-11ea-9c8d-a5e9ead7dc1a.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: instaliranje stabilnih ili eksperimentalnih dodataka
Ovo unapređenje upravljača dodacima omogućava korisnicima da izaberu instalaciju stabilne ili eksperimentalne verzije dodatka.

To omogućava da repozitorijum sadrži probna izdanja dodataka za iskusne korisnike, uz jednostavan povratak na stabilne verzije bez isključivanja globalne opcije *Omogući eksperimentalne dodatke*.

Ova izmena ne menja ništa za korisnike koji nisu uključili opciju *Omogući eksperimentalne dodatke*.

![image115](images/entries/75906887-b1638600-5e47-11ea-98c6-06fb664ab177.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://www.qgis.ch/)

Ovu mogućnost razvio je [Olivier Dalang](https://api.github.com/users/olivierdalang)
## Mogućnosti programiranja
### Mogućnost: dodavanje usidrenih panela kao kartica — addTabifyDockWidget()
Usidreni paneli odlični su za prikaz složenih interfejsa koji proširuju mogućnosti QGIS-a.

Sada i programeri jezgra i programeri dodataka mogu prikazati svoje usidrene panele kao kartice preko postojećih. Mogu čak izabrati preko kog će se usidrenog panela pojaviti njihov panel.

![image116](images/entries/80051225-4b0cf280-84dd-11ea-9016-84a4303f230f.gif)

Razvoj ove mogućnosti finansirala je [SwissTierras Colombia](https://swisstierrascolombia.com/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: prenošenje omotača izlaznih parametara na novi API
Prenosi omotače izlaznih parametara — odredišta objekata, vektorskih i rasterskih slojeva, fajlova i foldera — na novi c++ API za prozor i modelar.

Ovo otvara niz novih mogućnosti, uključujući:
- Modele sa statičkim izlazima podređenih algoritama, na primer trajno čuvanje izlaza podređenog algoritma u GeoPackage ili postgres sloj
- Modele sa izlaznim vrednostima podređenih algoritama zasnovanim na izrazima, na primer automatsko pravljenje naziva fajla na osnovu današnjeg datuma i čuvanje izlaza u tom fajlu

![image117](images/entries/78028688-bbbf6400-73a2-11ea-9b7f-a7d81133d321.gif)

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: prenošenje poslednjih preostalih ulaznih parametara na novi API
Ovo unapređenje prenosi ulazne parametre rasterskog kanala i više slojeva na novi C++ API.

Prednosti obuhvataju:
- Liste kanala i slojeva zasnovane na izrazima u modelima
- Ugrađene liste koje ne blokiraju rad za parametre višestrukog izbora: polja, kanale, liste slojeva i nabrojive vrednosti
- Promenu redosleda ulaza za parametre više slojeva u modelima, radi zadavanja određenog redosleda slojeva

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: prenošenje parametara izvora objekata, rasterskog, vektorskog i mrežnog sloja na novi API
U modelima obrade sada se mogu koristiti izvori slojeva zasnovani na izrazima.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: sloj vektorskih pločica — deo 1
Ovo je početni rad na podršci za slojeve vektorskih pločica.

![image118](images/entries/77539757-2d2e7c80-6ea2-11ea-9098-c6c0924f9d59.webp) (Crvene linije nisu greške iscrtavanja; namerno su nacrtane da prikažu granice pločica.)
### Преглед
Za sada ovo obuhvata samo izmene biblioteke qgis_core.

Glavne dopune javnog API-ja:
- QgsVectorTileLayer — glavna klasa sloja karte
- QgsVectorTileRenderer — osnovna klasa za implementacije iscrtavanja vektorskih pločica
- QgsVectorTileBasicRenderer — podrazumevana implementacija iscrtavanja

Nove privatne klase koje se po potrebi mogu dodati javnom API-ju:
- QgsVectorTileLoader — upravlja preuzimanjem pločica sa mreže ili iz mbtiles fajlova
- QgsVectorTileMVTDecoder — upravlja dekodiranjem sirovih podataka pločica u objekte
- QgsVectorTileLayerRenderer — upravlja celokupnim iscrtavanjem: preuzimanjem, dekodiranjem i crtanjem
- QgsVectorTileUtils — razne korisne funkcije

Neke nove klase koje mogu koristiti i vektorske i rasterske pločice:
- QgsTileXYZ — položaj pločice u skupu matrica pločica: nivo uvećanja, kolona i red
- QgsTileRange — pravougaoni izbor u matrici pločica: početna i završna kolona i red
- QgsTileMatrix — opis matrice pločica: obuhvat karte, nivo uvećanja, razmera i broj redova i kolona

Kasnije će biti dodat i QgsTileMatrixSet, kada podržimo i druge skupove matrica pločica osim GoogleCRS84Quad
### Testiranje
Sloj vektorskih pločica možete učitati iz Python konzole, na primer:

    ds = QgsDataSourceUri() ds.setParam("type","xyz")
    ds.setParam("url", "https://api.maptiler.com/tiles/v3/{z}/{x}/{y}.pbf?key=YOUR_FREE_API_KEY") 
    uri = bytes(ds.encodedUri()).decode('utf-8')
    vtl = QgsVectorTileLayer(uri, "Vector Tiles Test")
    QgsProject.instance().addMapLayer(vtl)
    
Vektorske pločice mogu se učitati i iz lokalnog MBTiles fajla: za „type“ koristite „mbtiles“, a za „url“ lokalnu putanju, na primer „/home/martin/x.mbtiles“.

Za sada nema podrške za označavanje.
### Zahvalnost
Veliko hvala svim donatorima koji su učestvovali u zajedničkom finansiranju i omogućili ovaj razvoj — <https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors>

Razvoj ove mogućnosti finansirala je [zajednica QGIS-a](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Ovu mogućnost razvio je [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk)
### Mogućnost: prenošenje parametra obuhvata obrade na novi API i mnoga druga poboljšanja
Ovo unapređenje konačno prenosi parametar obuhvata na novi c++ API, ali usput:
- Preuređuje postojeći element interfejsa QgsExtentGroupBox premeštanjem njegove unutrašnje logike u QgsExtentWidget, što omogućava upotrebu tamo gde grupni okvir nije pogodan ili ne izgleda dobro. Dodaje i novi sažeti režim jer podrazumevani izgled zauzima mnogo prostora.
- Novi element parametra koristi zajednički QgsExtentWidget, čime se uklanja sav duplirani kod koji je ranije koristio stari Python omotač
- Omogućava prevlačenje slojeva karte iz stabla slojeva u QgsExtentWidget radi automatskog podešavanja odgovarajućeg obuhvata
- Omogućava da QgsExtentWidget po izboru prihvata null vrednost
- Omogućava zadavanje QgsGeometry vrednosti za parametre obuhvata. To olakšava korišćenje parametara obuhvata u režimu unapred izračunate vrednosti u modelima: sada možete koristiti sve geometrijske funkcije izraza za izračunavanje geometrije, čiji se granični pravougaonik zatim koristi kao vrednost parametra u podređenom algoritmu

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: interfejs i API za objedinjene alate za razvoj i otklanjanje grešaka
Dodaje pristupne tačke interfejsa koje omogućavaju dodacima i c++ kodu da registruju alate za razvoj i otklanjanje grešaka

Ovi alati pojavljuju se u novom panelu alata za razvoj i otklanjanje grešaka, koji pruža zajednički način rada i mesto za njih u korisničkom interfejsu.

Namera je da se specijalizovani alati za razvoj i otklanjanje grešaka premeste u ovaj zajednički interfejs, na primer
- Beležnik mrežnih zahteva
- Pregled lokalnih Python promenljivih po uzoru na First Aid
- Alati za otklanjanje problema sa vremenom pokretanja
- Alati za analizu vremena učitavanja i iscrtavanja slojeva... ?

Evo demonstracije razvojnog alata za lokalne Python promenljive:

![image119](images/entries/77492080-55f74780-6e8b-11ea-9141-1b96c42c29eb.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: podrška za tipove podataka u QgsProcessingParameterMapLayer
Omogućava definisanje prihvaćenih tipova slojeva za `QgsProcessingParameterMapLayer`. Ovo je korisno kada algoritam može raditi sa različitim tipovima slojeva, na primer tačkama i rasterima, i izbegava dupliranje istog algoritma za različite ulaze.

Ovo je unapređenje API-ja koje velika većina korisnika neće primetiti.

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: tipovi parametara obrade za šemu baze podataka i naziv tabele
Zamenjuje prethodne ad hoc Python omotače PostGIS elemenata namenskim c++ parametrima za šeme i tabele, sa omotačima zasnovanim na osnovnom API-ju za veze.

Reference: ugovor NRCan #3000707093

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Getfeatureinfo ne prikazuje stavke referenci relacija za QGIS Server | [#36549](https://github.com/qgis/QGIS/issues/36549) | Ispostavilo se da je u pitanju zahtev za novu mogućnost | Није доступно |
| Metod OGR pružaoca QgsOgrProvider::changeAttributeValues vraća true pri greškama | [#36583](https://github.com/qgis/QGIS/issues/36583) | [PR #36620](https://github.com/qgis/QGIS/pull/36620) | Није доступно |
| GPKG transakcione grupe čuvaju se sa praznim drugim delom ključa | [#36525](https://github.com/qgis/QGIS/issues/36525) | [PR #36660](https://github.com/qgis/QGIS/pull/36660) | [PR #37157](https://github.com/qgis/QGIS/pull/37157) |
| Simbolika zasnovana na relacijama ne prenosi se u QGIS Server | [#36614](https://github.com/qgis/QGIS/issues/36614) | nije moguće reprodukovati | Није доступно |
| Učitavanje PostGIS rastera dovodi do pada QGIS-a 3.12.3 | [#36689](https://github.com/qgis/QGIS/issues/36689) | [PR #36702](https://github.com/qgis/QGIS/pull/36702) | nije relevantno |
| GetFeatureInfo vraća različite Fid vrednosti za application/json i application/vnd.ogc.gml | [#36262](https://github.com/qgis/QGIS/issues/36262) | [PR #36733](https://github.com/qgis/QGIS/pull/36733) | [PR #37158](https://github.com/qgis/QGIS/pull/37158) |
| OGR i spatialite pružaoci ne podržavaju ograničenja jedinstvenosti na nivou GPKG i spatialite baza podataka | [#36468](https://github.com/qgis/QGIS/issues/36468) | [PR #36802](https://github.com/qgis/QGIS/pull/36802) | Није доступно |
| nema vrednosti u atributskom obrascu ako vrednost nedostaje u mapi vrednosti | [#32756](https://github.com/qgis/QGIS/issues/32756) | [PR #36804](https://github.com/qgis/QGIS/pull/36804) | Није доступно |
| Upravljač bazama podataka više ne prikazuje rezultate upita | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36823](https://github.com/qgis/QGIS/pull/36823) | Није доступно |
| Upravljač bazama podataka više ne prikazuje rezultate upita | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36831](https://github.com/qgis/QGIS/pull/36831) | Није доступно |
| Prevlačenje u GPKG pregledaču ne radi | neprijavljeno | [PR #36972](https://github.com/qgis/QGIS/pull/36972) | [PR #37159](https://github.com/qgis/QGIS/pull/37159) |
| nije moguće sačuvati projekat u GeoPackage | [#36832](https://github.com/qgis/QGIS/issues/36832) | [PR #36980](https://github.com/qgis/QGIS/pull/36980) | Није доступно |
| Pomoću elementa za uređivanje datuma i vremena moguće je sačuvati tekst u numeričko polje, iako to ne bi smelo biti dozvoljeno | [#36715](https://github.com/qgis/QGIS/issues/36715) | [#36715](https://github.com/qgis/QGIS/issues/36715) | Није доступно |
| Pravljenje objekata veoma je sporo pri korišćenju pridruživanja | [#36167](https://github.com/qgis/QGIS/issues/36167) | [PR #36866](https://github.com/qgis/QGIS/pull/36866), [PR #36963](https://github.com/qgis/QGIS/pull/36963) | Није доступно |
| QGIS Server: WFS zahtev ne koristi SrsName u geometriji | [#36398](https://github.com/qgis/QGIS/issues/36398) | [PR #36926](https://github.com/qgis/QGIS/pull/36926), [PR #37071](https://github.com/qgis/QGIS/pull/37071) | nije kritično |
| Nije moguće izbrisati sačuvanu GeoPackage vezu iz pregledača | [#36930](https://github.com/qgis/QGIS/issues/36930) | [PR #36937](https://github.com/qgis/QGIS/pull/36937) | [PR #37166](https://github.com/qgis/QGIS/pull/37166) |
| Ograničenja: ograničenje jedinstvenosti ne proverava se pravilno za 0 | [#36962](https://github.com/qgis/QGIS/issues/36962) | [PR #36967](https://github.com/qgis/QGIS/pull/36967) | Није доступно |
| PyQgis: OriginJoin polja nisu prisutna u QgsFields kontejneru klase QgsLayerVector za GeoPackage slojeve | [#36977](https://github.com/qgis/QGIS/issues/36977) | nije moguće reprodukovati | Није доступно |
| Pridružene tabele ne mogu se uređivati čak ni kada je uključena opcija za uređivanje pridruženog sloja | [#36934](https://github.com/qgis/QGIS/issues/36934) | nije moguće reprodukovati / u toku | Није доступно |
| Uklanjanje nekorišćenog allowMethod iz qgisservice/qgisserverapi | [#36163](https://github.com/qgis/QGIS/issues/36163) | [PR #36997](https://github.com/qgis/QGIS/pull/36997) | Није доступно |
| Ujednačavanje naslova prozora | [#35761](https://github.com/qgis/QGIS/issues/35761) | [PR #36998](https://github.com/qgis/QGIS/pull/36998) | Није доступно |
| Označavanje: problem sa aktiviranjem i onemogućavanjem poravnanja određenog podacima | [#37003](https://github.com/qgis/QGIS/issues/37003) | [PR #37006](https://github.com/qgis/QGIS/pull/37006) | [PR #37167](https://github.com/qgis/QGIS/pull/37167) |
| QGIS prijavljuje da GeoPackage nema slojeve kada je direktorijum GeoPackage-a zaštićen od upisa | [#36574](https://github.com/qgis/QGIS/issues/36574) | [PR #37018](https://github.com/qgis/QGIS/pull/37018) | nije kritično (samo korisničko iskustvo) |
| Pridružene tabele ne mogu se uređivati čak ni kada je uključena opcija za uređivanje pridruženog sloja | [#36934](https://github.com/qgis/QGIS/issues/36934) | neće biti ispravljeno | Није доступно |
| PostGIS vremenske oznake iz upita u upravljaču bazama podataka prikazuju se kao \`PyQT5.QTCore.QDateTime(2020, 3, 17 | [#35140](https://github.com/qgis/QGIS/issues/35140) | [PR #37042](https://github.com/qgis/QGIS/pull/37042) | Није доступно |
| Pogrešan pretpregled slike i veličina pretpregleda slike u obrascu | [#33682](https://github.com/qgis/QGIS/issues/33682) | [PR #37093](https://github.com/qgis/QGIS/pull/37093) | [PR #37168](https://github.com/qgis/QGIS/pull/37168) |
| nije moguće promeniti vrednost u uređivaču čvorova ako lokalna podešavanja koriste zarez kao decimalni separator | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #37135](https://github.com/qgis/QGIS/pull/37135) | [PR #37169](https://github.com/qgis/QGIS/pull/37169) |
| Identifikacija WMS sloja sa formatom „feature“ dovodi do pada QGIS-a | [#29443](https://github.com/qgis/QGIS/issues/29443) | [PR #37171](https://github.com/qgis/QGIS/pull/37171) | [PR #37210](https://github.com/qgis/QGIS/pull/37210) |
| Neuspešno pravljenje novog objekta u SpatiaLite-u sa transakcionom grupom i ograničenjem NOT NULL | [#37236](https://github.com/qgis/QGIS/issues/37236) | neće biti ispravljeno | Није доступно |
| Korišćenje radnje „Dodaj objekat“ za pravljenje objekta i podređenog objekta u transakcionoj grupi izaziva grešku stranog ključa | [#37222](https://github.com/qgis/QGIS/issues/37222) | [PR #37249](https://github.com/qgis/QGIS/pull/37249) | nije kritično |
| Vektorskom sloju iz SpatiaLite-a nedostaju objekti i broj objekata nije dosledan | [#29264](https://github.com/qgis/QGIS/issues/29264) | [PR #37277](https://github.com/qgis/QGIS/pull/37277) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.itopen.it/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ispravka greške kada vektorski sloj ima Z vrednosti | [#32016](https://github.com/qgis/QGIS/issues/32016) | [PR #36553](https://github.com/qgis/QGIS/pull/36553) | [PR #36595](https://github.com/qgis/QGIS/pull/36595) |
| Ispravka pravougaonika zadatog sa 3 tačke | [#35043](https://github.com/qgis/QGIS/issues/35043), [#35671](https://github.com/qgis/QGIS/issues/35671) | [PR #36523](https://github.com/qgis/QGIS/pull/36523) | [PR #36560](https://github.com/qgis/QGIS/pull/36560) |
| Omogućeno traženje qmlplugindump na različitim putanjama | Није доступно | [PR #36513](https://github.com/qgis/QGIS/pull/36513) | Није доступно |
| Ispravka nedostajućih reči u elementu naprednih podešavanja | [PR #35643](https://github.com/qgis/QGIS/pull/35643)#issuecomment-610215386 | [PR #36511](https://github.com/qgis/QGIS/pull/36511) | Није доступно |
| Ispravka interpolacije pri deljenju geometrije | [PR #36514](https://github.com/qgis/QGIS/pull/36514) | [#33489](https://github.com/qgis/QGIS/issues/33489) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Pogrešno tumačenje EPSG koda iz PRJ fajla u razvojnoj verziji QGIS-a (proj v7.1.0) | [#36111](https://github.com/qgis/QGIS/issues/36111) | [PROJ PR 2240](https://github.com/OSGeo/PROJ/pull/2240) | Nije primenljivo: problem u PROJ-u |
| QGIS pada pri dodavanju fajla u geopackage -\> sloj -\> polje(BLOB) | [#30210](https://github.com/qgis/QGIS/issues/30210) | [PR #36722](https://github.com/qgis/QGIS/pull/36722) | [PR #36737](https://github.com/qgis/QGIS/pull/36737) |
| Loša poruka o grešci pri neuspešnom povezivanju sa WFS-om | [#29866](https://github.com/qgis/QGIS/issues/29866) | [PR #36717](https://github.com/qgis/QGIS/pull/36717) | [PR #36735](https://github.com/qgis/QGIS/pull/36735) |
| QGIS pada tokom ponovnog iscrtavanja karte nakon promene koordinatnog referentnog sistema | [#29672](https://github.com/qgis/QGIS/issues/29672) | nije moguće reprodukovati | Није доступно |
| QGIS pada kada se iz kontekstnog menija nedavnih projekata izabere „Otvori direktorijum“ | [#31630](https://github.com/qgis/QGIS/issues/31630) | [PR #36738](https://github.com/qgis/QGIS/pull/36738) | [PR #36755](https://github.com/qgis/QGIS/pull/36755) |
| Problem pri reprojekciji rastera u koordinatnim referentnim sistemima 54019 i 54042 | [#35512](https://github.com/qgis/QGIS/issues/35512) | [PROJ PR 2243](https://github.com/OSGeo/PROJ/pull/2243) | Nije primenljivo: problem u PROJ-u |
| UPOZORENJE WFS pružaoca — nije moguće napraviti privremeni SpatiaLite keš pri korišćenju Flatpak instalacije | [#36545](https://github.com/qgis/QGIS/issues/36545) | [PR #36745](https://github.com/qgis/QGIS/pull/36745) | Није доступно |
| WFS transakciona operacija koristi GetCapabilities URI | [#34307](https://github.com/qgis/QGIS/issues/34307) | [PR #36746](https://github.com/qgis/QGIS/pull/36746) | Није доступно |
| QGIS 3.10.2 pada pri prikazu dva PostGIS rasterska sloja | [#34456](https://github.com/qgis/QGIS/issues/34456) | - | Није доступно |
| Pad QGIS-a 3.4.10 — Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | već ispravljeno u grani master | [PR #36751](https://github.com/qgis/QGIS/pull/36751) |
| WMS pružalac očekuje ključnu reč SERVICE=WMTS napisanu velikim slovima radi prepoznavanja WMTS-a | [#36659](https://github.com/qgis/QGIS/issues/36659) | [PR #36752](https://github.com/qgis/QGIS/pull/36752) | [PR #36766](https://github.com/qgis/QGIS/pull/36766) |
| Početna tačka u WCS DescribeCoverage odgovoru uvek je prazna | [#36504](https://github.com/qgis/QGIS/issues/36504) | [PR #36754](https://github.com/qgis/QGIS/pull/36754) | [PR #36781](https://github.com/qgis/QGIS/pull/36781) |
| Pogrešan obuhvat ako sloj sadrži tačku na 0,0 | [#33823](https://github.com/qgis/QGIS/issues/33823) | Nije greška u QGIS-u. Ispravljeno u GDAL-u 3.1 | Није доступно |
| Projekcija se ne prepoznaje nakon konverzije iz MapInfo-a | [#34471](https://github.com/qgis/QGIS/issues/34471) | [PR #36758](https://github.com/qgis/QGIS/pull/36758) | [PR #36783](https://github.com/qgis/QGIS/pull/36783) |
| QGIS pada ili se zamrzava pri dodavanju velikog CSV fajla kao sloja razgraničenog teksta | [#36392](https://github.com/qgis/QGIS/issues/36392) | [PR #36778](https://github.com/qgis/QGIS/pull/36778) | [PR #36810](https://github.com/qgis/QGIS/pull/36810) |
| QGIS 3.12: nepoznat koordinatni referentni sistem ili izbor transformacije | [#36837](https://github.com/qgis/QGIS/issues/36837) | [GDAL Commit 68133b8](https://github.com/OSGeo/gdal/commit/68133b8b6f724a581a5dcb19fbdcd657ddbd6c4c) | [GDAL Commit 6ae7f60](https://github.com/OSGeo/gdal/commit/6ae7f60a5914a2f16b8b1a94758f10e6621e4aca) |
| BIGTIFF greška nije jasno prikazana u dnevniku obrade | [#36867](https://github.com/qgis/QGIS/issues/36867) | [GDAL Commit cfc8e61](https://github.com/OSGeo/gdal/commit/cfc8e613ad86dd4b00604dd64df239916ccda135) | [GDAL Commit fb88e3c](https://github.com/OSGeo/gdal/commit/fb88e3ca5c8905fbcaab79e96a2bfc1c36f72d08) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Paul Blottiere
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ispravka greške segmentacije pri dodavanju sloja | [Dopisna lista](https://lists.osgeo.org/pipermail/qgis-developer/2020-June/061421.html) | [PR #36910](https://github.com/qgis/QGIS/pull/36910) | Није доступно |
| Ispravka povezivanja signala | Neprijavljen problem | [PR #35836](https://github.com/qgis/QGIS/pull/35836) | Није доступно |
| Ažuriranje API-ja za izvoz legende u JSON | Neprijavljen problem sa jezičkim povezivanjem | [PR #36370](https://github.com/qgis/QGIS/pull/36370) | Није доступно |
| Pad sa ispisom memorije ako sloj vektorskih pločica (fajl) postane nedostupan | [#36821](https://github.com/qgis/QGIS/issues/36821) | nije moguće reprodukovati | Није доступно |
| Pad pri otvaranju projekta kada je obuhvat platna karte jednak nan | [#35899](https://github.com/qgis/QGIS/issues/35899) | nije moguće reprodukovati | Није доступно |
| Korišćenje nekih funkcija rasterskog kalkulatora dovodi do pada QGIS-a | [#35583](https://github.com/qgis/QGIS/issues/35583) | [PR #37273](https://github.com/qgis/QGIS/pull/37273) | Није доступно |
| Pomoćno skladište nije upotrebljivo u sloju koji se ne može uređivati | [#30376](https://github.com/qgis/QGIS/issues/30376) | Već ispravljeno. Zatvoreno. | Није доступно |
| Ispravka prevođenja sa GCC 10, Qt/PyQt 5.15.0 i SIP 4.19.23 | [#37072](https://github.com/qgis/QGIS/issues/37072) | [PR #37116](https://github.com/qgis/QGIS/pull/37116) | [PR #37250](https://github.com/qgis/QGIS/pull/37250) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Paul Blottiere](https://hytech-imaging.fr/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ponovljiv pad pri korišćenju QgsMapCanvas.items() sa Oracle slojevima | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #36240](https://github.com/qgis/QGIS/pull/36240) | [PR #36246](https://github.com/qgis/QGIS/pull/36246) |
| Prelomi redova se zanemaruju u panelu pomoći za korisničke izraze | [#36191](https://github.com/qgis/QGIS/issues/36191) | [PR #36249](https://github.com/qgis/QGIS/pull/36249) | [PR #36387](https://github.com/qgis/QGIS/pull/36387) |
| Radnja „Uredi korisnički izraz“ ne omogućava preimenovanje korisničkog izraza | [#36192](https://github.com/qgis/QGIS/issues/36192) | [PR #36349](https://github.com/qgis/QGIS/pull/36349) | Није доступно |
| Nije moguće promeniti oznake klasa rasterske simbolike | [#36172](https://github.com/qgis/QGIS/issues/36172) | [PR #36376](https://github.com/qgis/QGIS/pull/36376) | [PR #36533](https://github.com/qgis/QGIS/pull/36533) |
| Pad kada sloj nije dostupan | [#33300](https://github.com/qgis/QGIS/issues/33300) | Nije moguće reprodukovati | Није доступно |
| Izbor izrazom vraća pogrešne rezultate pri deljenju celobrojnih polja u Shapefile fajlovima | [#35449](https://github.com/qgis/QGIS/issues/35449) | [PR #2531](https://github.com/OSGeo/gdal/pull/2531) | Није доступно |
| Korišćenje concat(field1, field2) dodaje 0 umesto praznog teksta (\'\') ako je neko polje NULL | [#36112](https://github.com/qgis/QGIS/issues/36112) | [PR #36521](https://github.com/qgis/QGIS/pull/36521) | [PR #36529](https://github.com/qgis/QGIS/pull/36529) |
| Zaglavljivanje na prozoru nedavnih projekata pri otvaranju praznog fajla u verziji 3.10.3 | [#34809](https://github.com/qgis/QGIS/issues/34809) | Nije moguće reprodukovati | Није доступно |
| QGIS pada pri dohvatanju stavki scene mapCanvas nakon identifikacije objekata | [#34457](https://github.com/qgis/QGIS/issues/34457) | [PR #36439](https://github.com/qgis/QGIS/pull/36439) | [PR #36450](https://github.com/qgis/QGIS/pull/36450) |
| Sortiranje kolone sa relacijom vrednosti nije dosledno | [#36114](https://github.com/qgis/QGIS/issues/36114) | [PR #36776](https://github.com/qgis/QGIS/pull/36776) | [PR #36887](https://github.com/qgis/QGIS/pull/36887) |
| Nedostajuće tačke u virtuelnom sloju zasnovanom na sqlite fajlu, u zavisnosti od razmere platna | [#36054](https://github.com/qgis/QGIS/issues/36054) | [PR #36792](https://github.com/qgis/QGIS/pull/36792) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Projekat se označava kao izmenjen čim se kursor pomeri po platnu | [#36796](https://github.com/qgis/QGIS/issues/36796) | [PR #36797](https://github.com/qgis/QGIS/pull/36797) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Filter se primenjuje na pogrešnu verziju tabele kada postoji više tipova geometrije | [#34982](https://github.com/qgis/QGIS/issues/34982) | [PR #36801](https://github.com/qgis/QGIS/pull/36801)[PR #36718](https://github.com/qgis/QGIS/pull/36718) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Bertrand Rix
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Alat za čvorove menja globalne parametre prianjanja | [#36229](https://github.com/qgis/QGIS/issues/36229) | [PR #36231](https://github.com/qgis/QGIS/pull/36231) | Није доступно |
| QGIS pada pri pozivu QgsGeometry metoda nad praznom kolekcijom | [#36142](https://github.com/qgis/QGIS/issues/36142) | [PR #36351](https://github.com/qgis/QGIS/pull/36351) | Није доступно |
| Selektivno maskiranje: fantomske linije na tamnoj pozadini | [#34650](https://github.com/qgis/QGIS/issues/34650) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | Није доступно |
| Selektivno maskiranje: problem sa neprozirnošću maske | [#34947](https://github.com/qgis/QGIS/issues/34947) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Bertrand Rix](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Sebastien Peillet
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| \[Oracle\] Greška pri čuvanju geometrija zbog pogrešnih podrazumevanih vrednosti #34482 | [#34482](https://github.com/qgis/QGIS/issues/34482) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | Није доступно |
| Neispravan upit za podrazumevanu vrednost kolone datuma u Oracle sloju | [#32401](https://github.com/qgis/QGIS/issues/32401) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | Није доступно |
| Nedostaju polja u podešavanju vidljivosti grupe izrazom u obrascu napravljenom prevlačenjem | [#35196](https://github.com/qgis/QGIS/issues/35196) | [PR #36824](https://github.com/qgis/QGIS/pull/36824) | Није доступно |
| Prilagođene razmere projekta prikazuju se u naučnoj notaciji | [#36859](https://github.com/qgis/QGIS/issues/36859) | [PR #36860](https://github.com/qgis/QGIS/pull/36860) | Није доступно |
| Oracle: tabele se navode jednom za poligone i jednom za višepoligone, ali oba prikazuju sve geometrije | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) | Није доступно |
| Najmanje i najveće vrednosti rasterske simbolike ne mogu se zadati kao decimalne u Linux verzijama QGIS-a | [#33859](https://github.com/qgis/QGIS/issues/33859) | [PR #37136](https://github.com/qgis/QGIS/pull/37136) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Sebastien Peillet](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Kopiranje skraćene promenljive kopira skraćeni tekst, a ne izvorni | [#30641](https://github.com/qgis/QGIS/issues/30641) | [PR #36554](https://github.com/qgis/QGIS/pull/36554) | [PR #36576](https://github.com/qgis/QGIS/pull/36576) |
| Isključivanje režima višestrukog uređivanja ne vraća tabelarni prikaz | [#25099](https://github.com/qgis/QGIS/issues/25099) | [PR #36541](https://github.com/qgis/QGIS/pull/36541) | [PR #36630](https://github.com/qgis/QGIS/pull/36630) |
| GRASS obrada: nedostaje naziv parametra | [#36520](https://github.com/qgis/QGIS/issues/36520) | [PR #36644](https://github.com/qgis/QGIS/pull/36644) | [PR #36690](https://github.com/qgis/QGIS/pull/36690) |
| Ispravka preusmeravanja rezultata standardnog izlaza u privremene fajlove u GRASS algoritmima obrade | neprijavljeno | [PR #36618](https://github.com/qgis/QGIS/pull/36618) | [PR #36684](https://github.com/qgis/QGIS/pull/36684) |
| Ispravka algoritma GRASS r.tileset | neprijavljeno | [PR #36645](https://github.com/qgis/QGIS/pull/36645) | [PR #36695](https://github.com/qgis/QGIS/pull/36695) |
| QgsRasterTerrainAnalysisPlugin: provera vrednosti koju vraća QgsRelief::processRaster() | [#17452](https://github.com/qgis/QGIS/issues/17452) | [PR #36731](https://github.com/qgis/QGIS/pull/36731) | [PR #36740](https://github.com/qgis/QGIS/pull/36740) |
| Histogram za stepenovani stil u svojstvima sloja nestaje kada je prozor svojstava sloja premali | [#25197](https://github.com/qgis/QGIS/issues/25197) | [PR #36732](https://github.com/qgis/QGIS/pull/36732) | [PR #36749](https://github.com/qgis/QGIS/pull/36749) |
| Izvoz slike sa opcijom atlasa „Sačuvaj world fajl“ daje pogrešan naziv world fajla — nedostaje tekst posle tačke | [#34523](https://github.com/qgis/QGIS/issues/34523) | [PR #36742](https://github.com/qgis/QGIS/pull/36742) | [PR #36748](https://github.com/qgis/QGIS/pull/36748) |
| Ponovno pokretanje QGIS-a iz prozora prijave pada ne otvara ponovo projekat | [#25532](https://github.com/qgis/QGIS/issues/25532) | [PR #36736](https://github.com/qgis/QGIS/pull/36736) | [PR #36750](https://github.com/qgis/QGIS/pull/36750) |
| Izvoz rasterskog stila u SLD radi samo kada izlazni fajl ima nastavak .sld | [#35944](https://github.com/qgis/QGIS/issues/35944) | [PR #36774](https://github.com/qgis/QGIS/pull/36774) | [PR #36795](https://github.com/qgis/QGIS/pull/36795) |
| \[Upravljač stilovima\] Nedostaje kategorija Omiljeno u prozoru za izbor prema grupi pri izvozu simbola | [#27315](https://github.com/qgis/QGIS/issues/27315) | [PR #36793](https://github.com/qgis/QGIS/pull/36793) | nije kritično |
| TIN interpolacija — problemi sa formatom i veličinom izlaznog rastera | [#31970](https://github.com/qgis/QGIS/issues/31970) | [PR #36822](https://github.com/qgis/QGIS/pull/36822) | [PR #36844](https://github.com/qgis/QGIS/pull/36844) |
| Panel slojeva: radnja „Uredi simbol“ ne radi ako za pravilo nije definisan simbol pri iscrtavanju zasnovanom na pravilima | [#23048](https://github.com/qgis/QGIS/issues/23048) | [PR #36954](https://github.com/qgis/QGIS/pull/36954) | nije kritično |
| Pomeranje atributa u rezultatima algoritma za uslužnu zonu | neprijavljeno | [PR #37074](https://github.com/qgis/QGIS/pull/37074), [PR #37097](https://github.com/qgis/QGIS/pull/37097) | Није доступно |
| Okvir za testiranje obrade ne zaokružuje vrednosti pretvorene u brojeve | neprijavljeno | [PR #37234](https://github.com/qgis/QGIS/pull/37234) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ispravka curenja memorije u 3D iscrtavanju mreže | neprijavljeno | [Commit 4b5a63d](https://github.com/qgis/QGIS/commit/4b5a63d11b7ea5baf6931c8abf86e132c706c1be) | Није доступно |
| Ispravka zaglavljivanja pri iscrtavanju pretpregleda simbola čija je veličina zadata u metrima u jedinicama karte | [#28690](https://github.com/qgis/QGIS/issues/28690) | [Commit 7c6286f](https://github.com/qgis/QGIS/commit/7c6286f8dfb7cc24e5b06c9ab950d9dd55fac517) | Ne — previše zadire u postojeći kod |
| Ispravka fonta u uređivaču CSS koda | neprijavljeno | [Commit 63cb42c](https://github.com/qgis/QGIS/commit/63cb42c298ef5ab732274bce205e49171b797ae4) | nije kritično |
| Ispravka iscrtavanja izraza generatora geometrije koji vraćaju kolekcije geometrija | [#35356](https://github.com/qgis/QGIS/issues/35356) | [Commit be281c49](https://github.com/qgis/QGIS/commit/be281c49b7932a1d0d0e3cb4dce7af17f5b201a9) | Ne — previše zadire u postojeći kod |
| \[obrada\] Pravilan prikaz ulaza datuma i vremena i drugih vrednosti kao ulaza za izraze u modelu | [#37219](https://github.com/qgis/QGIS/issues/37219) | [Commit 281356a](https://github.com/qgis/QGIS/commit/281356aa4e951db5cd2782b53a7261c7343c4ca7) | Није доступно |
| Ispravka svih upozorenja o zastarelim funkcijama u Qt-u 5.14 | neprijavljeno | [Commit 3717adc](https://github.com/qgis/QGIS/commit/3717adcef6315f4b9a0089bfc2393cede937b644) | Ne — previše zadire u postojeći kod |
| \[simbolika\] Pri iscrtavanju višedelne geometrije, simbol generatora geometrije treba iscrtati samo jednom, a ne za svaki deo | [#23730](https://github.com/qgis/QGIS/issues/23730) | [Commit d98fe9f](https://github.com/qgis/QGIS/commit/d98fe9f989f3b0677282acdf2ba99f4aa4fa08cc) | Ne — previše zadire u postojeći kod |
| \[raspored\] Primena dugmeta „Prikaži broj objekata“ na sve izabrane stavke | [#37194](https://github.com/qgis/QGIS/issues/37194) | [Commit 671cebc](https://github.com/qgis/QGIS/commit/671cebcf817e2b6fc17ce0307edf7fa377b665d3) | Ne — previše zadire u postojeći kod |
| Ispravka gubitka podešavanja kontejnera „Prikaži kao grupni okvir“ pri zatvaranju prozora svojstava sloja | [#37205](https://github.com/qgis/QGIS/issues/37205) | [Commit 803f507](https://github.com/qgis/QGIS/commit/803f507d45f99534dbc03ab5300e6137da36cd59) | Није доступно |
| Još odlučnije upozorenje kojim se korisnici odvraćaju od pravljenja prilagođenih projekcija pomoću Proj teksta | [#37204](https://github.com/qgis/QGIS/issues/37204) | [Commit 7ec4968](https://github.com/qgis/QGIS/commit/7ec4968aa9dcb2107b00c1caaeb6ae575498bc3c) | Ne — izmena teksta |
| Dosledno korišćenje termina „markeri“ u elementu za ispunu centroidima | [#37106](https://github.com/qgis/QGIS/issues/37106) | [Commit 2596b6b](https://github.com/qgis/QGIS/commit/2596b6be858a17533d1e16fca8ff8afc5d222564) | Ne — izmena teksta |
| Ispravke obrade numerisanih lista u dox/PyQGIS API-ju | neprijavljeno | [Commit 74400c7](https://github.com/qgis/QGIS/commit/74400c7ff88d563dad74dad41860f9b603214973) | Не |
| Ispravka unakrsnih referenci u PyQGIS dokumentaciji | neprijavljeno | [Commit 81a9db9](https://github.com/qgis/QGIS/commit/81a9db9f57706cba9b11e4372dd1bf50fcd7bc6a) | Не |
| \[rasporedi\] Ispravka praznih tabela koje nastaju kombinovanjem redosleda sortiranja atributske tabele i filtera objekata | [#36341](https://github.com/qgis/QGIS/issues/36341) | [Commit 24897ab](https://github.com/qgis/QGIS/commit/24897ab86a7f11be196d8d705fa3307b05e0e53d) | Није доступно |
| Ispravka iscrtavanja pokaznih linija ka rotiranim oznakama | [#36681](https://github.com/qgis/QGIS/issues/36681) | [Commit 2bb4aad](https://github.com/qgis/QGIS/commit/2bb4aad8c9b7238bd6ff6dc9a90a28c8625e859e) | Није доступно |
| Ispravka rukovanja GRASS izlazima u modelima obrade | [#36379](https://github.com/qgis/QGIS/issues/36379) | [Commit ef19911](https://github.com/qgis/QGIS/commit/ef19911f1132dc5720a4068f059a0322d7511e2b) |  |
| Ispravka pogrešnog pojednostavljivanja vektorskih skupova podataka u pravougaonike u nekim koordinatnim referentnim sistemima | [#36898](https://github.com/qgis/QGIS/issues/36898) | [Commit 47fba10](https://github.com/qgis/QGIS/commit/47fba106dd9d057e6691dcca392efacbe31ad9ff) | Ne — previše zadire u postojeći kod |
| Ispravka formatiranja stavki liste u PyQGIS dokumentaciji | neprijavljeno | [Commit 84ec481](https://github.com/qgis/QGIS/commit/84ec481aa8f3d3bb487272122414c765e77a2ea2) | Није доступно |
| \[obrada\] Ispravka ručnog unosa vrednosti obuhvata u element interfejsa | [#36787](https://github.com/qgis/QGIS/issues/36787) | [Commit ccc34c7](https://github.com/qgis/QGIS/commit/ccc34c76e714e5f6f87d2a329ca048896eb4c87f) | Није доступно |
| \[dekoracije\] Pravilno izračunavanje elipsoidne dužine pri određivanju veličine dekoracije razmernika | [#28407](https://github.com/qgis/QGIS/issues/28407) | [Commit af19cea](https://github.com/qgis/QGIS/commit/af19cea5acc90a6cc19d116dd35739059d0c5f83) | [PR 36718 Commit a91309d](https://github.com/qgis/QGIS/pull/36718/commits/a91309ddbc0a430dc3bbcf48070bc565296ac551) |
| Ispravka prikupljanja geometrija tipa Triangle nakon teselacije | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Commit df46fba](https://github.com/qgis/QGIS/commit/df46fba33823415b8310c986795f8c51550a0fa6) | Ne — previše zadire u postojeći kod |
| Ispravka neuspešnog upisa geometrije tipa trougla pomoću QgsVectorFileWriter | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Commit e0c03f9](https://github.com/qgis/QGIS/commit/e0c03f9f0848490f358876ae5be6973961700bc9) | Ne — previše zadire u postojeći kod |
| Ispravka pogoršanja rezultata teselacije | [#37077](https://github.com/qgis/QGIS/issues/37077) | [Commit 61e7a5f](https://github.com/qgis/QGIS/commit/61e7a5fc90154bd4d35fea7d6cbd413ce61fa02e) | Није доступно |
| Ispravka zanemarivanja izraza podskupa sloja kada OGR odbije prevedeni izraz zahteva za objekte | [#37073](https://github.com/qgis/QGIS/issues/37073) | [Commit b5b4221](https://github.com/qgis/QGIS/commit/b5b42218af5cbfca82f3b0a4d5a521e3d330f550) | [PR 36718 Commit f486cf6](https://github.com/qgis/QGIS/pull/36718/commits/f486cf6e6dadb2d0690f167620c90f4efddb3c4a) |
| \[legende\] Ispravka neispravnog iscrtavanja legende određene podacima u uređivaču rasporeda | [#36765](https://github.com/qgis/QGIS/issues/36765) | [Commit 8d00ae8](https://github.com/qgis/QGIS/commit/8d00ae8638a09cb9a4c9ecd5d1fec3b352050cdd) | Ne — previše zadire u postojeći kod |
| Izbegavanje pojedinih upozorenja pri pokretanju QGIS-a | neprijavljeno | [Commit 013f682](https://github.com/qgis/QGIS/commit/013f682bd3c6addd163a78d3776c578ae37377c6) | Није доступно |
| Postavljanje 3D kartice na odgovarajuće mesto u svojstvima vektorskog sloja | [#35010](https://github.com/qgis/QGIS/issues/35010) | [Commit ce9f5194](https://github.com/qgis/QGIS/commit/ce9f519468d46bb6fe6dd0bc68efd7d58129be68) | Није доступно |
| Ispravka neaktivne 3D kartice pri ponovnom otvaranju svojstava vektorskog sloja | [#35011](https://github.com/qgis/QGIS/issues/35011) | [Commit 3c0ecbf](https://github.com/qgis/QGIS/commit/3c0ecbfd79e1924cd01143324cdc26fe4a68f748) | Није доступно |
| \[označavanje\] Ispravka pogrešnog položaja oznake nakon premeštanja prethodno nepostavljene oznake | neprijavljeno | [Commit cbfb7f4](https://github.com/qgis/QGIS/commit/cbfb7f4ce25e10aab5f7b8cee147afb801042704) | [PR 36718 Commit 9189dec](https://github.com/qgis/QGIS/pull/36718/commits/9189dec7633b2eb6a1075bb35c2f90f6b90ba63a) |
| Ne blokirati pravljenje novih GeoPackage fajlova u prozoru za čuvanje vektorskog sloja pod drugim nazivom | neprijavljeno | [Commit 8ccd127](https://github.com/qgis/QGIS/commit/8ccd127f4d8bf66fb04b6484147ed116acf66d91) | Није доступно |
| \[pregledač\] Dorada metoda refreshConnections kako bi se izbeglo potpuno osvežavanje CELOKUPNOG sadržaja pregledača | [#37007](https://github.com/qgis/QGIS/issues/37007) | [Commit a9d6b04](https://github.com/qgis/QGIS/commit/a9d6b04f776b80acd1a97f48c7ed10e3599618b6) | Ne — previše zadire u postojeći kod |
| \[3d\] Pri prikazu ivica nije se uzimala u obzir visina poligona određena podacima | neprijavljeno | [Commit e516231](https://github.com/qgis/QGIS/commit/e516231bb2854405ea78a0cec40ad96295e9f8c6) | Није доступно |
| Ispravke režima označavanja „Prikaži sve“ | neprijavljeno | [Commit 2b91bd0](https://github.com/qgis/QGIS/commit/2b91bd0cafff66f14ceb49b104bf2f2cc6ae714d) | Није доступно |
| \[3d\] Ispravka reprojekcije zbog koje objekti nisu bili prikazani | [#34824](https://github.com/qgis/QGIS/issues/34824) | [Commit 62bd026](https://github.com/qgis/QGIS/commit/62bd0267439a65f94a5cd9cb886bbb4e4780cdf0) | Није доступно |
| \[obrada\] Dodavanje podešavanja metapodataka za parametre odredišta fajlova radi izbegavanja potvrde prepisivanja fajla | [#37011](https://github.com/qgis/QGIS/issues/37011) | [Commit e81af2c](https://github.com/qgis/QGIS/commit/e81af2c9e10dc2a2e220c815cb9e531f7dba838d) | Није доступно |
| Izbegavanje neželjenog pogrešnog umekšavanja ivica pri iscrtavanju određenih objekata, poput oznaka karte | [#36964](https://github.com/qgis/QGIS/issues/36964) | [Commit bab83844](https://github.com/qgis/QGIS/commit/bab838444cb55fc479d2f3dfa3b19d8ce80e73af) | Ne — previše zadire u postojeći kod |
| Obezbeđeno dohvatanje polja potrebnih za pozadine oznaka sa simbolima markera tokom iscrtavanja | [#36944](https://github.com/qgis/QGIS/issues/36944) | [Commit 8fb8e45](https://github.com/qgis/QGIS/commit/8fb8e45d516611f09bf28e3832c3c6214f16c4a2) | Ne — previše zadire u postojeći kod |
| Ispravka dugmadi za zumiranje i treptanje objekata koja ne rade pri otvaranju režima filtriranja u atributskom obrascu | [#34506](https://github.com/qgis/QGIS/issues/34506) | [Commit 6b2795](https://github.com/qgis/QGIS/commit/6b27958948db2c88ae72b0b9ff99fc8aa8522bf2) | Није доступно |
| Izbegavanje oštećenih sličica projekta u određenim okolnostima | neprijavljeno | [Commit f404e6e](https://github.com/qgis/QGIS/commit/f404e6e162df954ffb200d550b6c32375b7270c1) | Није доступно |
| Automatsko postavljanje fokusa na polje pretrage pri otvaranju prozora „Dodaj sloj u legendu“ | [#36905](https://github.com/qgis/QGIS/issues/36905) | [Commit 019e494](https://github.com/qgis/QGIS/commit/019e494f1d61851ea192900a2cc9cce460d1ea73) | nije kritično |
| \[obrada\] Podešavanje odgovarajućeg tipa izlaznog sloja za algoritam Point to Layer | [#36941](https://github.com/qgis/QGIS/issues/36941) | [Commit 7ee85cd](https://github.com/qgis/QGIS/commit/7ee85cd93cb5e0b623feaad2ef1ce9ea8f654bac) | Није доступно |
| Ograničavanje prečice Ctrl+C za kopiranje objekata samo na prikaz karte, a prečice Python konzole samo na vidžet konzole | [#27035](https://github.com/qgis/QGIS/issues/27035) (i mnogi drugi) | [Commit 873716c](https://github.com/qgis/QGIS/commit/873716c6fa17298868060a6517205ad7bea78a72) | Ne — previše zadire u postojeći kod |
| Pamćenje položaja prozora uređivača rasporeda | [#36907](https://github.com/qgis/QGIS/issues/36907) | [Commit 97d31d0](https://github.com/qgis/QGIS/commit/97d31d025fe2264afadcf6afcb3eb6ebcfe9e91d) | nije kritično |
| Ispravka pada pri prevelikom uvećavanju oznaka | [#36346](https://github.com/qgis/QGIS/issues/36346) | [Commit 3aa5e56](https://github.com/qgis/QGIS/commit/3aa5e56d3c3dbb61f2a28c4874593aa401957ed3) | [Commit a22635b](https://github.com/qgis/QGIS/commit/a22635bb64ae6d2a46715bd1208463e22b6080ae) |
| \[obrada\] Zadavanje roditeljskog sloja za ulaze preslikavanja polja u modelima | [#26493](https://github.com/qgis/QGIS/issues/26493) | [Commit b8d4a39](https://github.com/qgis/QGIS/commit/b8d4a39b58465f93f45ed886e77411c194f44132) | Ne — previše zadire u postojeći kod |
| Ispravka položaja strelice menija za brisanje svih poruka na ekranima visoke gustine piksela | neprijavljeno | [Commit 8a9975b](https://github.com/qgis/QGIS/commit/8a9975b4ff6b7a8a79bef05230db28754500fa40) | nije kritično |
| Uvek osvežiti repozitorijume dodataka kada korisnik to ručno pokrene | [#34351](https://github.com/qgis/QGIS/issues/34351) | [Commit 98603b7](https://github.com/qgis/QGIS/commit/98603b78660e05334c7b34ea3722533164f9553b) | [PR 36718 Commit 0fcf6dc](https://github.com/qgis/QGIS/pull/36718/commits/0fcf6dc08289fb549c9bace24a70ed4a50bdd959) |
| \[3d\] Dostupnost pružaoca 3D algoritama iz Python-a | [#36661](https://github.com/qgis/QGIS/issues/36661) | [Commit 1f835df](https://github.com/qgis/QGIS/commit/1f835dfa9af51204ea1182df7bf722d84b223645) | Ne — previše zadire u postojeći kod |
| \[simbolika\] Ne nametati rasterizovan izlaz pri izvozu ispuna sa tačkastim obrascem | [#16100](https://github.com/qgis/QGIS/issues/16100) | [Commit 23396b7c](https://github.com/qgis/QGIS/commit/23396b7c864d00fc164db8c80d704a1ffc430ac1) | Ne — previše zadire u postojeći kod |
| \[rasporedi\] Ne osvežavati platno karte više puta tokom izvoza atlasa | [#30144](https://github.com/qgis/QGIS/issues/30144) | [Commit 57519e9](https://github.com/qgis/QGIS/commit/57519e9faa95fbfe6196134d9128caee48cb4b84) | nije kritično |
| \[obrada\] Ispravka dvostrukog izračunavanja izlaznog parametra algoritma warp | [#30095](https://github.com/qgis/QGIS/issues/30095) | [Commit adeca2f](https://github.com/qgis/QGIS/commit/adeca2f586203913ae3702531b32579ed4c14344) |  |
| Ispravka pogrešne poruke upozorenja pri isključivanju pretpregleda atlasa | neprijavljeno | [Commit 3b0af960](https://github.com/qgis/QGIS/commit/3b0af960dd90af15cbe32e2fd7642408031e70f5) | Није доступно |
| Ubrzavanje rada trake poruka kada je prikazano mnogo poruka | [#29698](https://github.com/qgis/QGIS/issues/29698) | [Commit 5dd29f0](https://github.com/qgis/QGIS/commit/5dd29f065e57fde532a21ae1bc9311aef9378455) | Ne — previše zadire u postojeći kod |
| Ispravka pogrešnog izračunavanja orijentisanog minimalnog graničnog pravougaonika u pojedinim slučajevima | [#36632](https://github.com/qgis/QGIS/issues/36632) | [Commit 97d0988](https://github.com/qgis/QGIS/commit/97d098884a7889346739d61bd9048e9dcf942d11) | [PR 36718 Commit 68c6a0e](https://github.com/qgis/QGIS/pull/36718/commits/68c6a0e31dc58fa23621e872739df9efded6e6b7) |
| Obezbeđeno stalno zanemarivanje neprozirnosti simbola za izabrane objekte | [#27859](https://github.com/qgis/QGIS/issues/27859) | [Commit 4de6a53](https://github.com/qgis/QGIS/commit/4de6a53235a6f7bd657c60d4f4d7160ed371d9df) | [PR 36718 Commit 99eb710](https://github.com/qgis/QGIS/pull/36718/commits/99eb710f89be0c6adc9acfdd888e366e6f2b796f) |
| Ispravka nasumičnog redosleda simbola u prozoru za izvoz simbola | [#20572](https://github.com/qgis/QGIS/issues/20572) | [Commit 987310f](https://github.com/qgis/QGIS/commit/987310fe90de2b21deb5c2564eb051e1d72548b2) | [PR 36718 Commit bfa6058](https://github.com/qgis/QGIS/pull/36718/commits/bfa60586e10735a6b670cd349dd8b9efd2ab2762) |
| Omogućeno uklanjanje izabranog polja za ponderisanje toplotne karte | [#20256](https://github.com/qgis/QGIS/issues/20256) | [Commit 3961fa2](https://github.com/qgis/QGIS/commit/3961fa26f53e411c5c83b50e006df739ebda4c3e) | [PR 36718 Commit d2600d6](https://github.com/qgis/QGIS/pull/36718/commits/d2600d6d2cb765cb0641347ac342a74f663e4ba5) |
| Označavanje SAGA algoritma „Spoji slojeve“ kao algoritma sa poznatim problemima | [#36375](https://github.com/qgis/QGIS/issues/36375) | [Commit f676c821](https://github.com/qgis/QGIS/commit/f676c821d9d9ff2d6e509d881ba2ea1853a34051) | Није доступно |
| Zaobilazno rešenje neobičnog problema u Qt-u: pri izvozu na štampač, iscrtavanje poluprovidnom četkicom bez pune ispune pogrešno primenjuje neprozirnost četkice i na olovku | [#36580](https://github.com/qgis/QGIS/issues/36580) | [Commit 38c8218](https://github.com/qgis/QGIS/commit/38c82187a65d8b4833f2c633a69a4d937a8725eb) | [PR 36718 Commit a562b67](https://github.com/qgis/QGIS/pull/36718/commits/a562b678438d26c1f80486fdfff422d70c8c6329) |
| Poboljšanje poruke i korisničkog iskustva nadzora dodataka | neprijavljeno | [Commit 150b373](https://github.com/qgis/QGIS/commit/150b373c7ae61c0548ab0803f9b30a36b15e7ab4) | Ne — previše zadire u postojeći kod |
| \[rasporedi\] Upozorenje pri pretpregledu atlasa kada se naiđe na objekat bez geometrije, a jedna ili više karata su podešene da prate objekat atlasa | [#36556](https://github.com/qgis/QGIS/issues/36556) | [Commit 6ce84d2](https://github.com/qgis/QGIS/commit/6ce84d2c347f49c9aae0c1953e2b2529228db430) | Ne — previše zadire u postojeći kod |
| Izbegavanje proj upozorenja da objekat nije složena operacija | neprijavljeno | [Commit 6baa209](https://github.com/qgis/QGIS/commit/6baa209285f452e5996537b1b0f1b5d924d5c59b) |  |
| Ispravka gubitka definicije koordinatnog referentnog sistema memorijskih slojeva kada za njega nije naveden nadležni registar | [#36241](https://github.com/qgis/QGIS/issues/36241) | [Commit e23a49a](https://github.com/qgis/QGIS/commit/e23a49a6b858cad9373c3bfb9ad66525622ce9ee) | [PR 36718 Commit c9350eb](https://github.com/qgis/QGIS/pull/36718/commits/c9350eb7439a29ac8ff3734cd7866f2403e3646e) |
| Implementacija otkrivanja prostornog indeksa za OGR dobavljača podataka | [#30530](https://github.com/qgis/QGIS/issues/30530) | [Commit f20801a](https://github.com/qgis/QGIS/commit/f20801a8bb3f23576e5e0d2abc6d3229e5044200) | [PR 36718 Commit 536906e](https://github.com/qgis/QGIS/pull/36718/commits/536906ec6375b70d88767e58a08550369a25d1a0) |
| Ispravka pogrešnog naslova prozora svojstava rasterskog sloja | [#35510](https://github.com/qgis/QGIS/issues/35510) | [Commit 2099261](https://github.com/qgis/QGIS/commit/2099261230f82c5cd4439538e38754947c8f6bd6) | [PR 36718 Commit e809f48](https://github.com/qgis/QGIS/pull/36718/commits/e809f48cb9aaf03dfe8671c2d885f99b4a91922b) |
| Ne pokušavati identifikaciju koordinatnih referentnih sistema napravljenih samo za definicije elipsoida | neprijavljeno | [Commit 15b318b](https://github.com/qgis/QGIS/commit/15b318b50de9131ed1dd6bbf73ae5eb7572579a7) | Ne — previše zadire u postojeći kod |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Denis Rouzaud
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| omogućeno sortiranje atributske tabele prema polju koje nije prikazano u tabeli | [#25671](https://github.com/qgis/QGIS/issues/25671) | [PR #36236](https://github.com/qgis/QGIS/pull/36236) | Није доступно |
| ispravka zavisnosti u stablu slojeva: prikaz simbola i glavnog sloja | neprijavljeno | [PR #37000](https://github.com/qgis/QGIS/pull/37000) | Није доступно |
| ispravka uređivača izraza: provera sintakse ne uspeva ako je tabela prazna | [#37100](https://github.com/qgis/QGIS/issues/37100) | [PR #37137](https://github.com/qgis/QGIS/pull/37137) | Није доступно |
| ispravka zadavanja objekta u elementu pretpregleda izraza | [#37214](https://github.com/qgis/QGIS/issues/37214) | [PR #37221](https://github.com/qgis/QGIS/pull/37221) | Није доступно |
| Zamrzavanje pri prikazu atributske tabele WFS sloja | [#37224](https://github.com/qgis/QGIS/issues/37224) | još nije ispravljeno | Није доступно |
| Pretrage u tabelama sa više od 100 stavki prikazuju pogrešnu vrednost u delovima obrasca za referencu relacije | [#37266](https://github.com/qgis/QGIS/issues/37266) | [PR #37280](https://github.com/qgis/QGIS/pull/37280) | [PR #37286](https://github.com/qgis/QGIS/pull/37286) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch/)
### Mogućnost: ispravke grešaka autora Audun Ellertsen
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| SpatiaLite podrška za uvoz slojeva sa binarnim poljima | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36744](https://github.com/qgis/QGIS/pull/36744) | Није доступно |
| PostGIS podrška za uvoz slojeva sa binarnim poljima | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36708](https://github.com/qgis/QGIS/pull/36708) | [PR #36720](https://github.com/qgis/QGIS/pull/36720) |

Razvoj ove mogućnosti finansirao je [Kongsberg Digital](https://www.kongsberg.com/digital/)

Ovu mogućnost razvio je [Audun Ellertsen](https://github.com/audun/)

{{<content-end >}}
