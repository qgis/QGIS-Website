---
HasBanner: false
draft: false
releaseDate: '2020-02-21'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.12
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.12{#changelog312 }
![image1](images/projects/dbf38cfe3b603e7e0b840336d39b399a1a46e52d.png)

Datum objavljivanja: 2020-02-21

Ako želite nove mogućnosti i mnoštvo ispravki grešaka, ovo izdanje će vas oduševiti! QGIS 3.12 donosi bogate novine u gotovo sve delove QGIS-a. Od maski oznaka i ugrađenog dobavljača PG Raster do izuzetnih novih mogućnosti mrežnih slojeva i još mnogo toga, svako će pronaći nešto za sebe. Kao i uvek, podsećamo da je QGIS projekat otvorenog koda: ako možete, podržite naš rad donacijama, sponzorstvom ili doprinosima kodu, dokumentaciji, sajtu i drugim oblastima.

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite qgis.org i pridružite nam se!

QGIS podržavaju donatori i sponzori. Aktuelni spisak donatora koji su projektu uplatili veće ili manje priloge nalazi se na našoj listi donatora. Ako želite da postanete zvanični sponzor, detalje potražite na stranici o sponzorstvu. Sponzorisanje nam pomaže da finansiramo polugodišnje sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate njegovo korišćenje. Naprotiv, podstičemo ljude širom sveta da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Алати карте
### Mogućnost: QgsMapLayerAction — stavka kontekstnog menija legende za radnju nad izborom
U kontekstni meni stabla slojeva dodata je stavka „Radnje nad izborom”. Prikazuje se samo kada je potrebna: kada sloj ima izabrane objekte i na njemu se mogu izvršavati radnje.

![imageQ1](https://user-images.githubusercontent.com/127259/74035907-7f334580-49bb-11ea-8d2d-b99eaa10aa89.png)

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: Prikaz rastojanja od GPS položaja do pokazivača
Kada je GPS uređaj povezan, pomeranje pokazivača preko karte prikazuje na statusnoj traci rastojanje i azimut od pokazivača do GPS položaja.

Prikaz poštuje podešavanja rastojanja i azimuta u projektu.

![Peek 2020-01-14 16-06](https://user-images.githubusercontent.com/1829991/72318360-cd6c6600-36e7-11ea-9f2d-9a47d8772623.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Podešavanje formata azimuta u projektima
Kartica Podešavanja — Opcije — Alatke karte ima novo podešavanje podrazumevanog formata prikaza azimuta za nove projekte. Svaki novi projekat nasleđuje to podešavanje.

Dijalog svojstava projekta takođe ima novo podešavanje formata azimuta za taj projekat.

Cilj je da se svi azimuti u QGIS-u prikazuju prema podešavanjima formata tekućeg projekta.

Dodate su i brojne korisne API mogućnosti koje pružaju stabilno i lako dostupno mesto za zadavanje i preuzimanje podešavanja poput formata azimuta.

![Peek 2020-01-09 11-08](https://user-images.githubusercontent.com/1829991/72029046-5fcbce80-32d0-11ea-8571-0ae8fa8e3bb0.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Korisnički interfejs
### Mogućnost: Poništavanje izbora tabela nakon dodavanja PostgreSQL podataka
Pri dodavanju PostgreSQL podataka u upravljaču izvorima, posle pritiska na dugme za dodavanje QGIS treba da poništi izbor prethodno izabranih tabela.

Razvoj ove mogućnosti finansirala je [Kartoza](http://kartoza.com/)

Ovu mogućnost je razvio [Samweli Mwakisambwe](http://samweli.github.io/)
### Mogućnost: Ukupno rastojanje i azimut pomeranja na statusnoj traci
Tokom pomeranja karte na statusnoj traci prikazuju se ukupno rastojanje i azimut. Tako korisnici tačno znaju koliko daleko i u kom smeru su prevukli kartu.

![image5](images/entries/48c75d20d3805af3dad8c7faae3c3786a8f6fed0.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Podrazumevani format projektne datoteke (qgs/qgz)
Dodata je globalna opcija za izbor željenog formata projektnih datoteka

![imageQ2](https://user-images.githubusercontent.com/127259/72597971-2bc75d80-390f-11ea-84af-7f2c25d5568a.png)

Razvoj ove mogućnosti finansirala je fondacija GEM

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: Dijalog za ispravku nevažećih atributa pri kopiranju u drugi sloj
Objekti se mogu kopirati iz jednog sloja u drugi. Ako odredišni sloj ima ista polja, njihove vrednosti preuzimaju se iz izvornog objekta. Za ostala polja uzima se podrazumevana vrednost, ako postoji, a inače null.

Ako odredišni sloj ima ograničenja polja, ona se sada moraju ispuniti ili svesno zanemariti. Nevažeće vrednosti više se ne kopiraju bez provere kao ranije.

Zato se atributi sada proveravaju prema ograničenjima i za sve nevažeće objekte otvara se dijalog.

![copydialog2](https://user-images.githubusercontent.com/28384354/72243171-7e410b00-35eb-11ea-8903-11bd56cd9da6.gif)

Pri lepljenju samo jednog objekta broj opcija je smanjen:

![copypastesingle](https://user-images.githubusercontent.com/28384354/72243125-5ce01f00-35eb-11ea-897e-0bccdcf083d7.png)

Ovu mogućnost je razvio [signedav](https://api.github.com/users/signedav)
### Mogućnost: Prevlačenje sloja iz stabla na vidžet izbora projekcije
\...da biste postavili projekciju koja odgovara sloju. Mala prečica koja štedi vreme!

![Peek 2019-12-20 11-27](https://user-images.githubusercontent.com/1829991/71222288-b7070080-231b-11ea-89f4-af856dece4c3.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Rasterski kalkulator obrade — nedostajuća dugmad i provera
Dodavanje nedostajućih dugmadi ABS/MIN/MAX i provere izraza.

![image10](https://user-images.githubusercontent.com/142164/68952420-1bd0b780-07c0-11ea-88d1-2ad0a8b5591e.gif)

Ovu mogućnost razvio je Alessandro Pasotti
## Симбологија
### Mogućnost: Animacija vektorskih tragova i strujnice u mrežnom sloju
Vektorski iscrtavač mreže sada može prikazati strujnice i čestice, pored postojećeg režima strelica.

![image11](images/entries/5b772e74d433e766b50023cd107aad9cb1d68de6.webp)

Razvoj ove mogućnosti finansirao je [TUFLOW](http://www.tuflow.com)

Ovu mogućnost je razvio [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: Selektivno maskiranje
Dodata je napredna mogućnost iscrtavanja: selektivno maskiranje. Omogućava definisanje područja maski oko oznaka ili tačkastih markera. Maske uklanjaju iz prikaza samo odabrane slojeve simbola drugih slojeva ispod njih.

![image12](https://user-images.githubusercontent.com/1618556/62111873-d68c8680-b2b1-11e9-8cd4-19077f99a8ff.gif)

Razvoj ove mogućnosti finansirali su [QGIS.CH i drugi kroz kampanju zajedničkog finansiranja](https://oslandia.com/en/offre-qgis/selective-masking/)

Ovu mogućnost je razvio [Hugo Mercier (Oslandia)](https://www.oslandia.com)
### Mogućnost: Povratak na statičnu vrednost kada izračunavanje rotacije u decimalnim stepenima ne uspe
Legenda konačno dobro radi i sa rotacijom definisanom podacima. QGIS je već podržavao takvu rotaciju simbola i njihovih pojedinačnih slojeva, ali je legenda zbog toga bila neispravna. Rotacija simbola i njihovih delova u legendi sada se kontroliše promenom podrazumevanih vrednosti pored svojstava definisanih podacima.

Ranije se pri neuspešnom izračunavanju izraza uvek koristila vrednost 0. To je u nekim slučajevima otežavalo izradu ispravne legende.

na primer, ako dva sloja simbola imaju sledeće izraze za rotaciju

    "orientation"
    
И

    90 + "orientation"
    
to bi bila dva međusobno normalna sloja simbola, na primer za označavanje pravog ugla, rotirana prema polju orijentacije.

U legendi i pregledu simbola oba sloja tada bi imala rotaciju 0, jer ne postoji pridruženi objekat sa poljem orijentacije.

Novo ponašanje koristi statične podešene vrednosti kao rezervu, što podešavanje legende u ovim slučajevima čini veoma intuitivnim.

**Pre**

![Peek 2019-12-08 09-18](https://user-images.githubusercontent.com/588407/70386652-acec1600-199b-11ea-8457-f9dd54c84272.gif)

**Posle**

![Peek 2019-12-08 09-16](https://user-images.githubusercontent.com/588407/70386651-acec1600-199b-11ea-8ce2-27798aec38a7.gif)

Ovu mogućnost je razvio [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Mogućnost: Broj tačaka prema gustini u nasumičnoj ispuni markerima
Novoj nasumičnoj ispuni markerima dodat je metod određivanja broja tačaka prema gustini.

![image15](https://user-images.githubusercontent.com/1728657/67672096-c2881c00-f9a9-11e9-8394-d73505d05309.gif)

Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Tip sloja simbola za nasumičnu ispunu markerima
Dodat je novi tip sloja simbola ispune „Nasumična ispuna markerima”. Omogućava iscrtavanje poligonskih objekata markerima postavljenim na nasumične lokacije unutar granice poligona.

Opcije obuhvataju:
- broj markera za iscrtavanje unutar poligona
- da li markere blizu ivice treba iseći na granicu poligona
- opcionu početnu vrednost generatora slučajnih brojeva za dosledan raspored markera pri osvežavanju karata; to omogućava usklađen rad sa QGIS serverom i iscrtavanjem po pločicama

![image16](https://user-images.githubusercontent.com/1829991/66734145-51267480-eea5-11e9-9e0a-3bfeee15f976.png)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Boja za iscrtavanje rasterskih piksela bez podataka
Rasterski pikseli bez podataka mogu se obojiti određenom neprovidnom bojom. Odgovara opciji prikaza pozadinske vrednosti u ArcMap-u.

![image17](https://user-images.githubusercontent.com/1728657/64846100-f4c9fe00-d635-11e9-8acb-367ad2dd2915.png)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
## Postavljanje oznaka
### Mogućnost: Brisanje prilagođenog položaja oznake
Dodata je mogućnost brisanja prilagođenog položaja oznake pritiskom na DEL tokom njenog pomeranja.

![image18](images/entries/e8064c56705b7a74befa85e8a34e7b7311626f0a.gif)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch)
## Дијаграми
### Mogućnost: Efekti iscrtavanja za iscrtavač dijagrama
Nova mogućnost omogućava efekte na dijagramima, uključujući bačene senke, spoljašnji sjaj i druge\...

![image19](images/entries/37d0a22707eca463e5aba7c0a349b2d8029fb823.gif)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi tip dijagrama — naslagane trake
Korisnici sada mogu napraviti trake različitih boja za svaki atribut, naslagane vertikalno ili horizontalno. Odgovara opciji naslaganih grafikona u ArcGIS-u.

![image20](images/entries/933c25cf0cd8997e177eee809b4fa26462b6d8c2.webp)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Razmak u trakastim dijagramima vektorskih slojeva
Omogućava korisniku da odredi razmak između traka grafikona.

![image21](images/entries/7906ea6467d1d5ea19550ce1711fcc277df709a0.webp)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Kontrola smera kružnog dijagrama
Omogućava određivanje da li se delovi iscrtavaju u smeru kazaljke na satu ili suprotno.

![image22](images/entries/c2484d36648c335d16d1e3a45ac1a132ca2baafe.webp)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
## Приказивање
### Mogućnost: Dugmad za pokretanje i zaustavljanje reprodukcije mrežnog sloja
Vremenski koraci skupova podataka mrežnog sloja mogu se menjati dugmadima za pokretanje i zaustavljanje. Reprodukcija se podešava u dijalogu vremena.

![image23](images/entries/4799685965addef6ca2c788d82eea77e67e2f1f3.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](http://www.lutraconsulting.co.uk)

Ovu mogućnost je razvio [Lutra Consulting](http://www.lutraconsulting.co.uk)
### Mogućnost: Dinamičko preuzorkovanje podataka sa površina na temena mrežnog sloja
Za skupove podataka definisane na površinama mogu se interpolirati vrednosti u temenima metodom proseka suseda. Bez interpolacije svi pikseli iste površine imaju jednu vrednost ili boju. Kada su podaci u temenima, svaki piksel dobija interpoliranu vrednost iz temena, što daje glatkiji prikaz.

Metode interpolacije menjaju se u panelu za stilizovanje kontura mreže.

![image24](images/entries/c9c38ee8c59693b2971ab6269db22681a61002a1.webp)

Razvoj ove mogućnosti finansiralo je [austrijsko Ministarstvo poljoprivrede, šumarstva, životne sredine i vodoprivrede](https://www.bmlfuw.gv.at)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: Podrška za referentno vreme mreže
Za različite skupove podataka, poput GRIB-a i NetCDF-a, referentno vreme u QGIS dijalogu automatski se preuzima iz izvornih podataka i ne mora se zadavati ručno. Ispravljene su i razne greške tumačenja vremena, pa QGIS 3.12 treba pravilno da oblikuje i prikazuje vreme u grafikonima i animacijama:
- Ako grupe skupova podataka sadrže ispravno referentno vreme, ono se koristi za prikaz apsolutnog vremena.
- Ako referentno vreme nije dato, prikazuje se relativno vreme, a korisnik može zadati referentno vreme radi apsolutnog prikaza.
- Kada referentno vreme nedostaje, podrazumevano je tekući datum sa vremenom 00:00:00.

Dodato je dugme za ponovno učitavanje referentnog vremena grupa skupova podataka po potrebi.

Korisnik sada može kombinovanim poljem zadati vremensku jedinicu dobavljača ako se razlikuje od sati.

![imageQ3](https://user-images.githubusercontent.com/7416892/70955568-bb939680-2047-11ea-9857-8aba122e43dd.png)

Razvoj ove mogućnosti finansirao je [TUFLOW](http://www.tuflow.com)

Ovu mogućnost je razvio [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## 3D mogućnosti
### Mogućnost: Iscrtavač terena 3D mrežnog sloja
Mrežni sloj može se iscrtati kao teren u 3D prikazu.

Korisnik može uključiti ili isključiti glatke trouglove i žičani prikaz, izabrati širinu i boju njegovih linija, promeniti vertikalnu razmeru i izabrati stil iscrtavanja: jednu boju ili senčenje prelivom.

Mrežni sloj može se prikazati u 3D na dva načina:
- izborom mreže kao terena u vidžetu podešavanja
- uključivanjem 3D prikaza u svojstvima sloja.

Korisnik može podesiti:
- uključivanje ili isključivanje glatkih trouglova
- uključivanje ili isključivanje žičanog prikaza
- širinu i boju linija žičanog prikaza
- vertikalnu razmeru
- stil iscrtavanja: jednu boju ili senčenje prelivom boja
- senčenje prelivom boja kao kod rasterskog sloja

Mreža se za sada može iscrtati kao TIN, ali iscrtavanje skupova podataka nije podržano. Infrastruktura je, međutim, pripremljena za narednu fazu rada.

![mesh3dsettings](https://user-images.githubusercontent.com/7416892/72482783-41d10300-37d5-11ea-9a21-8f906abcb14a.gif)

![image27](images/entries/f19c25acbd1eb462cdc0365d3af3f706c1b4d2fe.gif)

Razvoj ove mogućnosti finansirao je [TUFLOW](http://www.tuflow.com)

Ovu mogućnost je razvio [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: Pozadinsko učitavanje 3D vektorskih podataka i podela na pločice
Dodata je podrška za pozadinsko učitavanje vektorskih podataka u 3D prikaze karte. Do sada su učitavanje i teselacija potpuno zamrzavali grafički interfejs, ponekad na više sekundi, zavisno od složenosti podataka.

Osnovni vektorski iscrtavač i iscrtavač zasnovan na pravilima prebačeni su na QgsChunkedEntity, koji se već koristi za teren. Pored oslobađanja interfejsa, uvedena su još dva unapređenja:
- učitavanje koristi više niti umesto samo jednog jezgra
- podaci se učitavaju po pločicama, pa se neke 3D pločice mogu videti dok se ostali podaci još učitavaju

Na 3D kartici vektorskih slojeva postoji nova opcija za dubinu kvad-stabla. Na primer, jedan nivo zumiranja znači jednu pločicu za ceo sloj. Tri nivoa daju 16 pločica na nivou listova: svaki dodatni nivo umnožava broj sa 4. Interfejs je zato ograničen na najviše 8 nivoa, što daje približno 16 hiljada pločica, već veoma mnogo.

Popunjavanje kvad-stabla pločica vektorskog sloja: svi unutrašnji čvorovi su prazni, pa ih 3D scena odmah zamenjuje njihovom decom, sve do listova. Za sada samo listovi sadrže podatke. To se može promeniti uvođenjem naprednijih strategija, na primer da unutrašnji čvorovi sadrže mali procenat objekata potomaka. Tako bi se nešto prikazivalo i pri velikom umanjenju bez učitavanja svih podataka.

Za otklanjanje grešaka postoji i opcija „Prikaži granične okvire”. Omogućava pregled okvira svake pločice, naročito koristan kada se pločice ne pojavljuju kada bi trebalo.

Razvoj ove mogućnosti finansiran je grantom QGIS.org-a.

Ovu mogućnost je razvio [Martin Dobias](https://api.github.com/users/wonder-sk)
## Rasporedi za štampu
### Mogućnost: Prevlačenje slika u rasporede karata
Korisnik, na primer, može prevući SVG iz pregledača datoteka u raspored i tako napraviti novu stavku slike sa tim SVG-om.

![image28](images/entries/21b9f2fba7bf1576f794410fd238ef7553154d53.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi tip stavke rasporeda — ručno izrađene fiksne tabele
Ovaj tip omogućava potpuno prilagođene tabele sa sadržajem koji korisnik unosi ručno, kao u tabelarnom dokumentu. Podržani su sadržaj ćelija, boje teksta i pozadine, a uskoro i unapred zadate visine redova i širine kolona. Dodat je potpuno nov dijalog za oblikovanje i prilagođavanje ovih tabela.

![image29](images/entries/95cfa9a8c44fb0141474d80e4b3a5e7f98352e70.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Kontrola numeričkog formata razmernika
Sada možete kontrolisati numerički format razmernika u rasporedu.

Možete upravljati svim svojstvima oblikovanja brojeva razmernika, uključujući razdvajače hiljada, broj decimala i naučni zapis. To je veoma korisno za karte namenjene publici van tekućih lokalnih podešavanja QGIS-a ili kada želite drugačiji stil, na primer razdvajače hiljada koje lokalni podrazumevani format izostavlja.

![image30](images/entries/99c97baaee3e5930bca0cb63db1391b6fd49b34f.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Boje uslovnih stilova za tabele atributa rasporeda
Kada je u podešavanjima tabele atributa rasporeda uključena opcija „Primeni boje uslovnih stilova sloja”, sva pravila uslovnog stilizovanja sloja primenjuju se i u tabeli rasporeda, za sada samo boje teksta i pozadine.

![image31](images/entries/baded0d05539439d58e6df5a8f24157293cf8022.gif)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Polje za pretragu u upravljaču rasporedima
Omogućava filtriranje spiska rasporeda projekta po nazivu, korisno kada ih ima mnogo!

![image32](images/entries/fb510c6c079d55dab2dd22f02c7c5355b317ac47.webp)

Ovu mogućnost razvio je Nyall Dawson
## Izrazi
### Mogućnost: Oznake za pretragu funkcija
Statičnim funkcijama izraza dodate su oznake radi lakšeg pronalaženja. Funkcije poput array_to_string prikazuju se kada korisnik unese „split”, „convert” ili, kao ranije, deo naziva funkcije.

![image33](images/entries/689a669fe84721d7574aba7e595e019a9936f0b9.gif)

Razvoj ove mogućnosti finansirao je [SwissTierras-Colombia](https://www.proadmintierra.info)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Mogućnost: Spisak vrednosti povezanog sloja
Kada je polje tipa RelationReference, ValueRelation ili ValueMap, mogu se prikazati ne samo vrednosti tekućeg sloja već i moguće vrednosti povezanog sloja ili podešenog izbora.

![image34](images/entries/394c762c41e71764d9be397b718252eddb2dbd3e.gif)

Razvoj ove mogućnosti finansirao je [SwissTierras-Colombia](https://www.proadmintierra.info)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Mogućnost: Novi izrazi
- `is_empty(geom)`, proverava da li je geometrija prazna, odnosno bez koordinata
- `is_empty_or_null(geom)`, proverava da li je geometrija prazna ili NULL, odnosno ne postoji
- `hash`, funkcije kriptografskih sažetaka pomoću [QCryptographicHash](https://doc.qt.io/qt-5/qcryptographichash.html). Namena je ista kao kod PgCrypto-a, ali na strani klijenta za sve podržane formate.

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Mogućnost: Novi algoritam „Preimenuj polje tabele”
Prima ulazni sloj, postojeće polje i novi naziv, a vraća novi sloj sa preimenovanim izabranim poljem.

Isti rezultat mogao se dobiti algoritmom za preuređivanje polja, ali on nije naročito pogodan za modele. Oslanja se na stalnu, fiksnu strukturu tabele i ne prilagođava se ulaznim tabelama sa različitim strukturama polja.

Jednostavni algoritam za preimenovanje, nasuprot tome, dobro se uklapa u modele jer radi samo sa jednim poljem, a sva ostala ostavlja netaknuta.

![image35](images/entries/c01edc8ee51dff2b4df8f825e0dcaf27940e4aba.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Sačuvani izrazi
- Čuvanje korisničkih izraza
- Ikonica i radnja za pražnjenje uređivača

![expression-storage-opt](https://user-images.githubusercontent.com/142164/70983414-faae0000-20b8-11ea-9f25-14b338d4c680.gif)

Pogledajte i QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/135>

Razvoj ove mogućnosti finansirao je [Salvatore Fiandaca](https://pigrecoinfinito.com/2019/12/14/field-calc-di-qgis-save-expressions-crowdfunding/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: Spisak vrednosti povezanog sloja u uređivaču izraza
Kada je polje tipa RelationReference, ValueRelation ili ValueMap, mogu se prikazati ne samo vrednosti tekućeg sloja već i moguće vrednosti povezanog sloja ili podešenog izbora.

*age* je ValueMap, *species* je ValueRelation, a *island_id* je RelationReference

![uniquevalues](https://user-images.githubusercontent.com/28384354/70978774-ab63d180-20b0-11ea-901b-d51d44fa8fa4.gif)

U primeru imamo osobe:
- *George (na Kubi, u dvadesetim godinama, čovek) Paul (u Vijetnamu, u tridesetim, čovek) Ringo (u Venecueli, u četrdesetim, mačka) John (takođe u Vijetnamu, u četrdesetim, sto)*
- Zapisi sloja država su *SSSR, Kuba, Vijetnam, Burma, Venecuela i Severna Koreja*

Ovu mogućnost je razvio [signedav](https://api.github.com/users/signedav)
### Mogućnost: Funkcije izraza za pretvaranje u WKB i iz njega
- `geom_from_wkb( geom_to_wkb( make_point(4,5) ) ) → a point geometry object` Vraća geometriju napravljenu iz predstave Well-Known Binary (WKB).
- `geom_to_wkb( $geometry ) → binary blob containing a geometry object` Vraća predstavu geometrije u formatu Well-Known Binary (WKB) kao binarni objekat.

Dodate su geom_from_wkb i geom_to_wkb, koje odgovaraju postojećim geom_from_wkt/geom_to_wkt funkcijama, ali za WKB predstave geometrija.

Od QGIS-a 3.6 postoji dobra podrška za binarne objekte u izrazima i vrednostima polja. Nove funkcije zato omogućavaju rad sa binarnim poljima koja sadrže WKB geometrije, na primer pomoću generatora geometrija koji prikazuje kodirane geometrije.

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Izraz is_valid
`is_valid(geom_from_wkt('LINESTRING(0 0, 1 1, 2 2, 0 0)')) → true` Vraća tačno ako je geometrija ispravna, odnosno pravilno oblikovana u 2D prema pravilima OGC-a.

Izrazima je dodata funkcija is_valid koja koristi GEOS proveru i vraća tačno ako je geometrija ispravna, odnosno pravilno oblikovana u 2D prema OGC pravilima.

Ovu mogućnost je razvio Pete King
### Mogućnost: Funkcija izraza datetime_from_epoch (milisekunde od epohe)
`datetime_from_epoch(1483225200000) → 2017-01-01T00:00:00` Vraća datum i vreme određene brojem milisekundi proteklih od 1970-01-01T00:00:00.000 po koordinisanom univerzalnom vremenu (Qt.UTC), pretvorene u Qt.LocalTime.

Ovu mogućnost je razvio Richard Duivenvoorde
### Mogućnost: Funkcija izraza rotate()
`rotate($geometry, 45, make_point(4, 5)) → geometry rotated 45 degrees clockwise around the (4, 5) point` Vraća rotiranu geometriju. Proračun se izvodi u njenom prostornom referentnom sistemu.

Ovu mogućnost razvili su Raymond Nijssen i Nyall Dawson
### Mogućnost: Početna vrednost generatora slučajnih brojeva
- `rand(10, 80, 1) → 30` Vraća slučajan ceo broj unutar opsega određenog najmanjim i najvećim argumentom, uključujući granice. Ako je zadata početna vrednost generatora, rezultat je uvek isti za tu vrednost.
- `randf(10, 80, 1) → 19.37136508087729` Vraća slučajan realan broj unutar zadatog opsega, uključujući granice. Ako je zadata početna vrednost generatora, rezultat je uvek isti za tu vrednost.

Funkcijama rand() i randf() dodat je opcioni parametar početne vrednosti generatora. Koristan je za determinističke rezultate, na primer nasumične ali stalne boje objekata. Izraz color_hsb(rand(0,360,\$id),50,50) uvek daje istu boju za isti objekat. Unapređena je i funkcija rand(), koja nije radila za vrednosti preko 32000: koristi Qt QRandomGenerator umesto qrand, koji je, izgleda, zastareo od Qt-a 5.11.

Ovu mogućnost je razvio olivierdalang
### Mogućnost: Jezička podrška za format_date() i to\_{date,datetime,time}()
- `format_date('2012-05-15','d MMMM yyyy','fr') → '15 mai 2012'`
- `format_date('2012-05-15','d MMMM yyyy','it') → '15 maggio 2012'`
- `format_date('2012-05-15','d MMMM yyyy','en') → '15 May 2012'` Oblikuje datum ili tekst u prilagođeni tekstualni format. Koristi Qt formate datuma i vremena. Videti QDateTime::toString.

Podrazumevano ovi izrazi koriste lokalna podešavanja aplikacije. Opcioni parametar jezika omogućava rad sa datumima koji im ne odgovaraju, na primer kada QGIS na engleskom sistemu pretvara francuski zapis u datumski objekat.

Ovu mogućnost razvio je Mathieu Pellerin
## Digitalizacija
### Mogućnost: Uređivanje nevažećih atributa pri kopiranju u drugi sloj
Pri kopiranju i lepljenju objekata u drugi sloj, ako se njegova ograničenja, poput zabrane null vrednosti, ne mogu automatski ispuniti podrazumevanim vrednostima, otvara se dijalog za ispravku atributa ili svesno zanemarivanje ograničenja.

![image38](images/entries/5bd43dd39955e37ace130038b968550c6fa260c5.gif)

Razvoj ove mogućnosti finansirala je [Uprava za šume i divljač Cuga](https://www.zg.ch/behoerden/direktion-des-innern/wald-und-wild)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Mogućnost: Paralelna izgradnja keša prijanjanja
U prethodnim verzijama keš indeksa prijanjanja gradio se redom i pre uređivanja trebalo je sačekati indeksiranje svih slojeva. Zahvaljujući QGIS.org grant programu sada se gradi paralelno za svaki sloj, što ubrzava postupak. Prijanjanje je i fleksibilnije: ne morate čekati ceo keš, već možete početi uređivanje, a informacije za prijanjanje pojavljuju se čim budu spremne.

![image39](images/entries/d77958db7175267448d9b94950532dee8b90145c.webp)

Razvoj ove mogućnosti finansirao je [QGIS.org](https://qgis.org)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Upravljanje podacima
### Mogućnost: Unapređenja DXF izvoza
Preradili smo DXF izvoz radi pouzdanijeg rada i novih mogućnosti.
- Izvoze se stilovi geometrija i koriste blokovi
- Z koordinata 3D geometrija je očuvana
- Oznake se izvoze sa osloncima i poštuju se horizontalno i vertikalno poravnanje ili kvadrant

Ceo DXF izvoz pripremljen je za rad u zasebnoj niti. Sada je na korak od pozadinskog izvršavanja, otkazivanja izvoza u toku i dostupnosti kao algoritma obrade.

Razvoj ove mogućnosti finansirao je [kanton Šafhauzen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-1262910-DE.html)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Obrasci i vidžeti
### Mogućnost: Izrada objekta sa geometrijom iz uređivača relacija
Dodata je mogućnost dodavanja novog objekta i direktne digitalizacije njegove geometrije u vidžetu uređivača relacija. Lakše je napraviti geometrijski objekat povezan sa trenutno prikazanim nadređenim objektom.

![image40](images/entries/fe03aefab87464e54b70569e6d05ad09a1b8fae5.gif)

Razvoj ove mogućnosti finansirala je [korisnička grupa QWAT](http://qwat.org/about/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Unapređen dijalog izbora objekata
Iz uređivača relacija trenutno prikazani objekat možete povezati sa postojećim objektima iz dijaloga za izbor. Zahvaljujući grupi QWAT, izbor je sada zajednički sa prikazom karte, pa je lakše pronaći i odabrati objekat za povezivanje. Dodato je i filtriranje prikazanih objekata — izabranih, vidljivih na karti ili onih koji odgovaraju izrazu — pomoću već postojećih vidžeta obrasca atributa.

![image41](images/entries/a65364e6a48857a8720643c41a3cb17461d9e16a.gif)

Razvoj ove mogućnosti finansirala je [korisnička grupa QWAT](http://qwat.org/about/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Bolje korisničko iskustvo u uređivaču obrazaca sa prevlačenjem
Uređivač obrazaca sa prevlačenjem dobio je korisna unapređenja rada
- Liste dostupnih polja i stabla rasporeda sada su usklađene: izbor stavke u jednoj bira odgovarajuću stavku u drugoj.
- Skriveni dijalozi podešavanja, dostupni dvoklikom, premešteni su u desni panel

![image42](images/entries/5f47cb6311a9bffef94128a703719d709deb995a.gif)

Razvoj ove mogućnosti finansiran je kroz QGIS.org program ispravljanja grešaka

Ovu mogućnost je razvio [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
## Легенда слоја
### Mogućnost: WMTS grafika legende u stablu slojeva
Dodata je podrška za prikaz WMTS grafike legende direktno u stablu slojeva, kao što je već moguće za WMS.

Primer:

![imageQ4](https://user-images.githubusercontent.com/1298852/72462785-33351c80-37d2-11ea-98f2-ce0d5221e1f5.png)

Primer upotrebe: <https://wmts10.geo.admin.ch/EPSG/2056/1.0.0/WMTSCapabilities.xml>

Ovu mogućnost je razvio [Sandro Mani](https://api.github.com/users/manisandro)
## Alatke za analizu
### Mogućnost: Izvoz glatkih kontura mrežnog sloja
U API biblioteke analize QGIS-a dodat je algoritam za direktan izvoz konturnih linija i poligona. Ne zasniva se na GDAL algoritmima, već na interpolaciji trougaone mreže. Brz je i daje glatke oblike koji odgovaraju QGIS prikazu. Možete ga isprobati u panelu alatki obrade dodatka Crayfish.

![image44](images/entries/044ad55bfb4287026b4e002c46c8687093488d22.webp)

Razvoj ove mogućnosti finansiralo je [austrijsko Ministarstvo poljoprivrede, šumarstva, životne sredine i vodoprivrede](https://www.bmlfuw.gv.at)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: Skupovi podataka definisani na površinama u QGIS kalkulatoru mreže
Kalkulator mreže može se koristiti za sve tipove podataka, definisane i na površinama i u temenima. Rezultat se može sačuvati pod drugim nazivom ili u drugom formatu. To, na primer, omogućava rad sa FLO-2D i HEC-RAS podacima.

![image45](images/entries/044d52fe937887854583ecfdc551e73eafb94a41.webp)

Razvoj ove mogućnosti finansiralo je [austrijsko Ministarstvo poljoprivrede, šumarstva, životne sredine i vodoprivrede](https://www.bmlfuw.gv.at)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## Обрада
### Mogućnost: Pakovanje novih slojeva u postojeći GeoPackage
Algoritam obrade *Pakovanje slojeva* unapređen je da dodaje nove slojeve postojećim GeoPackage datotekama. Dovoljno je isključiti parametar OVERWRITE i navesti postojeći GeoPackage.

![image46](images/entries/35d87f4826aad132de4a0b99ac7c775f6aa9b029.webp)

Razvoj ove mogućnosti finansirao je [BikePlan](https://www.bikeplan.ch/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Fazi logika — fazifikacija rastera linearnom pripadnošću
Algoritam za fazifikaciju rastera linearnom pripadnošću ugrađena je realizacija fazi logike. Ulazni raster pretvara u raster sa vrednostima između 0 i 1 prema linearnoj funkciji pripadnosti fazi skupu. Vrednost 0 označava nepripadanje definisanom skupu, a 1 potpunu pripadnost. Između tih vrednosti stepen pripadnosti sledi linearnu funkciju.

![image47](images/entries/bfb37d710293c252dae11b67b25bdc1431f13815.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Fazi logika — fazifikacija rastera stepenom funkcijom pripadnosti
Algoritam za fazifikaciju rastera stepenom funkcijom pripadnosti ugrađena je realizacija fazi logike. Ulazni raster pretvara u raster sa vrednostima između 0 i 1 prema stepenoj funkciji pripadnosti fazi skupu. Vrednost 0 označava nepripadanje definisanom skupu, a 1 potpunu pripadnost. Između tih vrednosti stepen pripadnosti sledi stepenu funkciju.

![image48](images/entries/7a81ecd4414ee39b37e575863687615c88e9a856.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Fazi logika — fazifikacija rastera funkcijom pripadnosti „small”
Algoritam za fazifikaciju rastera funkcijom pripadnosti „small” ugrađena je realizacija fazi logike. Ulazni raster pretvara u raster sa vrednostima između 0 i 1 prema funkciji „small”. Vrednost 0 označava nepripadanje definisanom fazi skupu, a 1 potpunu pripadnost. Između njih stepen pripadnosti sledi funkciju „small”. Funkcija se gradi pomoću dve ulazne vrednosti: korisnički definisane srednje tačke, koja daje pripadnost 0,5, i zadatog parametra širine funkcije, koji kontroliše njen tok.

![image49](images/entries/2bef948a7b02bd26208ca98e9ddb243d46d104a6.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Fazi logika — fazifikacija rastera funkcijom pripadnosti „large”
Algoritam za fazifikaciju rastera funkcijom pripadnosti „large” ugrađena je realizacija fazi logike. Ulazni raster pretvara u raster sa vrednostima između 0 i 1 prema funkciji „large”. Vrednost 0 označava nepripadanje definisanom fazi skupu, a 1 potpunu pripadnost. Između njih stepen pripadnosti sledi funkciju „large”. Funkcija se gradi pomoću dve ulazne vrednosti: korisnički definisane srednje tačke, koja daje pripadnost 0,5, i zadatog parametra širine funkcije, koji kontroliše njen tok.

![image50](images/entries/10963d11812664a76d4fc3fac72777c34a08c767.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Fazi logika — fazifikacija rastera Gausovom funkcijom pripadnosti
Algoritam za fazifikaciju rastera Gausovom funkcijom pripadnosti ugrađena je realizacija fazi logike. Ulazni raster pretvara u raster sa vrednostima između 0 i 1 prema Gausovoj funkciji. Vrednost 0 označava nepripadanje definisanom fazi skupu, a 1 potpunu pripadnost. Između njih stepen pripadnosti sledi Gausovu funkciju. Gradi se pomoću dve korisnički definisane ulazne vrednosti: srednje tačke funkcije, koja daje pripadnost 1, i raspona koji kontroliše njenu širinu.

![image51](images/entries/58068dc6518a0df20a39df69ea4175f7b196b049.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Fazi logika — fazifikacija rastera funkcijom pripadnosti „near”
Algoritam za fazifikaciju rastera funkcijom pripadnosti „near” ugrađena je realizacija fazi logike. Ulazni raster pretvara u raster sa vrednostima između 0 i 1 prema funkciji „near”. Vrednost 0 označava nepripadanje definisanom fazi skupu, a 1 potpunu pripadnost. Između njih stepen pripadnosti sledi funkciju „near”. Gradi se pomoću dve korisnički definisane ulazne vrednosti: srednje tačke, koja daje pripadnost 1, i raspona koji kontroliše širinu funkcije.

![image52](images/entries/a4873da4c5e782a14caaa02f279ef92ba5bf5a38.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Prenos algoritma zgušnjavanja prema broju u C++
Algoritam zgušnjavanja prema broju prenet je u C++ radi veće brzine u odnosu na prethodnu Python realizaciju. Parametar broja sada je i dinamičan, pa se može kontrolisati izrazima ili vrednostima polja.

![image53](images/entries/680eb97f65d08de5541f4b1f5ac4425f45988cc2.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Prenos algoritma nasumičnih tačaka u obuhvatu u C++
Algoritam nasumičnih tačaka u obuhvatu prenet je u C++, što ubrzava rad u odnosu na Python realizaciju. Dodat je napredni parametar najvećeg broja ponovnih pokušaja pri traženju nasumičnih tačaka sa zadatim najmanjim međusobnim rastojanjem.

![image54](images/entries/c452431d9a2cd9f9f76869cf98e09e18bf2a81a4.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Algoritam gustine linija
Dodat je ugrađeni algoritam za izračunavanje rasterske gustine linija. Gustina se računa prema poluprečniku pretrage i težinama linija unutar tog poluprečnika. Algoritam je prenet radi proširenja dostupnosti funkcija ArcGIS Spatial Analyst-a u QGIS-u.

![image55](images/entries/b28bbe3d5129ccc5dd61585dc1a9e31383a59c6f.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Mogućnost: Novi algoritam „Popravi shapefile”
Dodat je algoritam koji pomoću GDAL-a popravlja shapefile datoteke čija .SHX datoteka nedostaje ili je oštećena.

![image56](images/entries/c3a6a174187284126ea0af289614505ab8c0c593.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi algoritam „Otkrij promene skupa podataka”
Algoritam poredi dva vektorska sloja i određuje koji su objekti nepromenjeni, dodati ili obrisani. Namenjen je poređenju različitih verzija istog skupa podataka.

Porede se geometrije izvornih i izmenjenih objekata. Podešavanje načina poređenja određuje da li je ono potpuno tačno, uključujući redosled i broj temena, ili samo topološko, pri čemu se geometrije smatraju jednakim ako im se sve grane preklapaju. Na primer, linije sa istim položajima temena i suprotnim smerom topološki su jednake. Pri topološkom poređenju vrednosti z i m se ne porede.

Podrazumevano se porede svi atributi izvornih i izmenjenih objekata. Promenom parametra atributa za podudaranje porede se samo izabrani, pa se, na primer, može zanemariti vremenska oznaka ili ID za koji se očekuje promena između verzija.

Ako neki objekti izvornog ili izmenjenog sloja nemaju geometriju, izabrani skup atributa mora ih jednoznačno razlikovati. U suprotnom se prijavljuju upozorenja, a izlaz može navesti na pogrešan zaključak.

Algoritam vraća tri sloja: nepromenjene objekte, objekte obrisane iz izvornog sloja koji ne postoje u izmenjenom i objekte dodate izmenjenom sloju koji nisu bili u izvornom.

![image57](images/entries/e38dcea12e1198341eb9f0bd45a33ebf7eda390b.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Spajanje atributa po lokaciji samo sa objektom najvećeg preklapanja
Ovo olakšava spajanje poligona sa poligonima kada se očekuje jedan odgovarajući objekat i ne žele se oni koji se samo dodiruju ili preklapaju vrlo uskim delovima.

![image58](images/entries/27b8e5e11deca93ffade31b86edc712ce918d179.webp)

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Ugrađeni algoritam afine transformacije vektorskih podataka
Prednosti u odnosu na GRASS i SAGA verzije:
- Potpuna podrška za z/m vrednosti i zakrivljene geometrije bez gubitka krivih
- Rad sa svim izvornim tipovima podataka, bez pretvaranja formata
- Dinamički parametri pomeranja, promene razmere i rotacije, definisani podacima za svaki objekat
- Transformacija i promena razmere vrednosti Z i M, ako postoje
- Podrška za uređivanje na mestu

![image59](images/entries/1bfee3c2e208ecca6c235d96f83966ec808a0b1c.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Algoritam gdal_viewshed
Nova alatka gdal_viewshed dostupna je kroz panel obrade. Potreban je GDAL \>= 3.1.

Ovu mogućnost razvio je Alexander Bruy
## Претраживач
### Mogućnost: Prilagođavanje prikazanih stavki pregledača
U dijalog prilagođavanja interfejsa dodato je podešavanje stavki pregledača. Korisnik može sakriti neke korenske stavke, na primer Omiljeno, PostGIS, MSSQL, Oracle ili diskove.

![image60](images/entries/5e8e9037420b83cd44d4e1994d4119e4ae92c8aa.webp)

Razvoj ove mogućnosti finansiralo je [Gradsko i okružno veće Limerika](https://www.limerick.ie/council)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: HTML datoteke u panelu pregledača
Datoteke .htm(l) sada se mogu prikazati i otvoriti iz panela pregledača. Često se koriste za dokumentovanje podataka i kartografskih projekata.

![image61](images/entries/0db8930d20ca6f2fbf5b29593afdcf59e1af8d1e.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Radnja „Otvori dokument…” u pregledaču
Desni klik na određene datoteke u pregledaču omogućava otvaranje podrazumevanom spoljnom aplikacijom za njihov tip

Na primer, PDF se otvara u podrazumevanom spoljnom PDF pregledniku.

Radi sa PDF, ODS, XLS(X), CSV, TXT, PNG, JPEG, TIFF i SVG datotekama. Za druge tipove verovatno će biti potrebno još rada jer se trenutno ne prikazuju u pregledaču.

![image62](images/entries/447f201d2342a64912bbef1e1d0aa3ebb8963ae4.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Prilagođavanje stavki prikazanih u pregledaču
Sada možete prilagoditi stavke pregledača. U dijalogu prilagođavanja interfejsa možete sakriti neke korenske stavke, na primer Omiljeno ili POSTGIS dobavljača.

![Screenshot 2020-01-09 at 09 17 05](https://user-images.githubusercontent.com/804608/72050388-466f5600-32c1-11ea-94f5-092cc8471243.png)

Razvoj ove mogućnosti finansiralo je Gradsko i okružno veće Limerika

Ovu mogućnost je razvio [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Mogućnost: Radnja osvežavanja OGC servisa
OGC servisi sada se mogu osvežiti u pregledaču. Snimak ekrana u nastavku prikazuje primer rada sa WMS/WMTS vezama:

![OGCrefreshonaction](https://user-images.githubusercontent.com/2663775/71974919-cfd04b00-3223-11ea-834d-ff016c70a8c6.gif)

Ovu mogućnost je razvio [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
## Dobavljači podataka
### Mogućnost: Promenjena ikonica kolekcije WMTS slojeva
Promenjena je ikonica kolekcije WMTS slojeva: ranije je korišćena šema baze umesto ikonice povezane sa WMTS-om. Sada se koristi opšta WMS ikonica.

Razvoj ove mogućnosti finansirala je [Kartoza](http://kartoza.com/)

Ovu mogućnost je razvio [Samweli Mwakisambwe](http://samweli.github.io/)
### Mogućnost: Svojstvo URL metapodataka na kartici metapodataka za WMS/WMTS i WCS servise
Razvoj ove mogućnosti finansirala je [Kartoza](http://kartoza.com/)

Ovu mogućnost je razvio [Samweli Mwakisambwe](http://samweli.github.io/)
### Mogućnost: Preuzimanje i prikaz metapodataka dimenzija WMS sloja
![image65](images/entries/d058ac6b89a8d06169b06580843967ad26e1ef54.webp)

Razvoj ove mogućnosti finansirala je [Kartoza](http://kartoza.com/)

Ovu mogućnost je razvio [Samweli Mwakisambwe](http://samweli.github.io/)
### Mogućnost: Osvežavanje stavki OGC servisa
![image66](images/entries/7ce331ee78be7f8b0693c653ecc58916d70a1a92.gif)

Razvoj ove mogućnosti finansirala je [Kartoza](http://kartoza.com/)

Ovu mogućnost je razvio [Samweli Mwakisambwe](http://samweli.github.io/)
### Mogućnost: 3D slojevite mreže
MDAL i QGIS sada podržavaju 3D slojevite mreže, naročito format TUFLOW-FV. U ovom izdanju treba izabrati odgovarajući metod usrednjavanja u QGIS interfejsu, posle čega se podaci pregledaju slično drugim 2D skupovima.

![image67](images/entries/dc3d85153d9bcecdf7ebbc6433c7cb40319e00dd.webp)

Razvoj ove mogućnosti finansirao je [TUFLOW](http://www.tuflow.com)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: Brojne ispravke kodiranja shapefile datoteka
Ispravljen je godinama problematičan, možda već u osnovi neispravno osmišljen rad sa kodiranjem shapefile datoteka u QGIS-u.

Pogledajte raspravu na
- [#21264](https://github.com/qgis/QGIS/issues/21264)
- <http://osgeo-org.1560.x6.nabble.com/Shapefile-with-file-cpg-codepage-td5275106.html>
- <http://osgeo-org.1560.x6.nabble.com/QGIS-ignore-the-cpg-files-when-loading-shapefiles-td5348021.html>

i druge!

Ranije su postojale dve odvojene putanje koda: dekodiranje atributa u GDAL-u ili u QGIS-u. Nažalost, međusobno su nekompatibilne i zbog GDAL API-ja ne mogu se objediniti. Više tehničkih detalja nalazi se u poruci izmene koda.

Zato sada:
- dekodiranje uvek radimo u QGIS-u. Korisnici tako mogu ručno zameniti deklarisano kodiranje shapefile-a, koje je često pogrešno!
- koristimo prenetu logiku GDAL-a za prepoznavanje shapefile kodiranja; nije dostupna kroz njegov API, pa je ovde ponovo realizovana. Podrazumevano se tako poštuju ugrađene informacije o kodiranju iz CPG datoteka ili DBF LDID podataka
- potpuno uklanjamo zbunjujuću i neispravnu opciju „Zanemari deklaraciju kodiranja shapefile-a”, jer više nije potrebna: korisnici UVEK mogu ručno promeniti kodiranje pojedinih slojeva
- u svojstvima sloja uvek prikazujemo otkriveno ugrađeno kodiranje, umesto stalnog prikaza „UTF-8” kada se koriste ugrađene informacije

Time se dobija najbolje iz oba pristupa: dobro podrazumevano čitanje sa ispravnim kodiranjem i mogućnost njegove ručne promene za pojedinačne slojeve.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: Uređivanje Oracle tipova krivih
U ranijim verzijama QGIS-a nisu se mogli uređivati neki tipovi geometrija iz Oracle baze. Dodata je podrška za uređivanje sledećih tipova:
- CircularString(Z)
- CompoundCurve(Z)
- MultiCurve(Z)
- CurvePolygon(Z)
- MultiSurface(Z)

Razvoj ove mogućnosti finansirao je Lille Metropole

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: MBTiles rasteri u WMS dobavljaču
WMS dobavljaču dodata je podrška za rasterske MBTiles karte po pločicama, uz iste putanje koda kao kod WMTS i XYZ pločica. Prednosti ovog pristupa su:
- ispravno skaliranje pločica na ekranima visoke gustine piksela
- bolji izgled van izvorne rezolucije pločica; WMS koristi glatko skaliranje, a GDAL podrazumevano najbližeg suseda.
- pločice karte pojavljuju se tokom iscrtavanja; kod GDAL-a karta ostaje prazna dok se sve ne učita
- moguće je koristiti usidrivi vidžet klizača razmere pločica
- brži rad, uglavnom zbog učitavanja manjeg broja pločica na ekranima visoke gustine piksela

Ovu mogućnost je razvio [Martin Dobias](https://api.github.com/users/wonder-sk)
### Mogućnost: Ugrađeni dobavljač PostGIS rasterskih podataka
Dobavljač PostGIS rastera realizovan je u jezgru QGIS-a. Pločice se keširaju u RAM memoriji.

Razvoj ove mogućnosti finansirao je Christmas Holidays Inc.

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: Metapodaci dimenzija u metapodacima WMS sloja
![wms-ttimelayermetadataqgis](https://user-images.githubusercontent.com/2663775/71542497-37f77500-2978-11ea-854b-d9a9ca2d6c77.png)

Ovu mogućnost je razvio [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
### Mogućnost: Dodatne metode usrednjavanja 3D mreže
QGIS sada uključuje brojne metode usrednjavanja mrežnih slojeva. Videti [povezani QEP](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/158), a opise metoda u [TUFLOW dokumentaciji](https://fvwiki.tuflow.com/index.php?title=Depth_Averaging_Results).
- SingleLevelAverageMethod (vrh)
- SingleLevelAverageMethod (dno)
- MultiLevelsFromTopAveragingMethod
- MultiLevelsFromBottomAveragingMethod
- SigmaAveragingMethod
- DepthAveragingMethod
- HeightAveragingMethod
- ElevationAveragingMethod

![Screenshot 2019-12-19 at 13 59 47](https://user-images.githubusercontent.com/804608/71175509-068bf480-2268-11ea-9d60-adad896912e2.png)

Ovu mogućnost je razvio [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Mogućnost: Dobavljač OGC API - Features
Novi dobavljač je klijentska realizacija nedavno usvojene specifikacije [OGC API - Features - Part 1: Core](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html), ranije poznate kao WFS3. Ugrađen je u grafički interfejs WFS dobavljača i koristi njegove osnovne mehanizme: pozadinsko preuzimanje objekata po stranicama i lokalni keš već preuzetih objekata za prijatniji interaktivan rad.

![image70](images/entries/d74a13f520336e0c2e44469ee4e527188e2466de.webp)

Razvoj ove mogućnosti finansirao je [Planet](https://planet.com)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com)
## QGIS Server
### Mogućnost: Aplikacija QGIS razvojnog servera
**QGIS razvojni HTTP server**

Mala samostalna aplikacija komandne linije koja pruža minimalan razvojni HTTP server za QGIS Server.

Korisna je za razvoj i testiranje projekata, modula i dodataka QGIS Server-a bez potpunog veb serverskog i FCGI okruženja.

![qgismapserver](https://user-images.githubusercontent.com/142164/73081781-84c36280-3ec8-11ea-9285-ab4c41e3082c.gif)
``` bash
Usage: qgis\_mapserver [options] [address:port]
QGIS Development Server

Options:
-h, --help Displays this help.
-v, --version Displays version information.
-l Sets log level (default: 0)
0: INFO
1: WARNING
2: CRITICAL
-p Path to a QGIS project file (*.qgs or* .qgz),
if specified it will override the query string MAP argument
and the QGIS\_PROJECT\_FILE environment variable

Arguments:
addressAndPort Listen to address and port (default: "localhost:8000")
address and port can also be specified with the environment
variables QGIS\_SERVER\_ADDRESS and QGIS\_SERVER\_PORT
```
Primer izlaza:

`bash QGIS Development Server listening on http://localhost:8000 CTRL+C to exit 127.0.0.1 [lun gen 20 15:16:41 2020] 5140 103ms "GET /wfs3/?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 3298 2ms "GET /wfs3/static/jsonFormatter.min.js HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1678 3ms "GET /wfs3/static/jsonFormatter.min.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1310 5ms "GET /wfs3/static/style.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:43 2020] 4285 13ms "GET /wfs3/collections?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200`

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: Parametri NO_MTEXT i FORCE_2D za serverski DXF izvoz
QGIS Server sada podržava parametre `NO_MTEXT` i `FORCE_2D` za kontrolu teksta i linijske simbolike u generisanim DXF datotekama. Dodati su nedostajući parametri GetDxf zahteva

Ovu mogućnost je razvio [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Mogućnost: JSON podrška za WMS GetLegendGraphic
Dodata je podrška za JSON kodirane GetLegendGraphic odgovore. Nadovezuje se na raniji rad autora \@pblottiere, koji je u tu svrhu dodao QgsLegendRenderer::exportLegendToJson.

Na primer, GetLegendGraphic zahtev sa FORMAT=image/png koji daje sliku

![image72](https://user-images.githubusercontent.com/76594/64876231-fbb13a80-d64e-11e9-83e5-120fb1bc0ea8.png)

sa FORMAT=application/json daje sledeće

Slika ikonice kodirana je u base64 i može se direktno prikazati na veb stranici.

Ovu mogućnost je razvio Éric Lemoine
## Mogućnosti programiranja
### Mogućnost: Metode digitalizacije oblika u QgisInterface-u
Radnje za pokretanje alatki za crtanje nisu bile dostupne kroz API, pa je za njih bilo potrebno ponovo izrađivati klase. Poziv poput `qgis.utils.iface.actionCircleCenterPoint().trigger()` zato pojednostavljuje programiranje.

Razvoj ove mogućnosti finansirala je grupa QWAT/QGEP

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Stephen Knox
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene |----|----|----|----| | Uređivanje Postgres JSON polja vidžetom tekstualnog unosa | [#29361](https://github.com/qgis/QGIS/issues/29361) | [#30758](https://github.com/qgis/QGIS/pull/30758)

Ovu mogućnost je razvio Stephen Knox
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Grupa „Nedavno” ne pojavljuje se pri otvaranju dijaloga „Izaberi izrazom” | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) |
| QGIS Server ne nalazi shp; pokušava apsolutnu umesto relativne putanje | [#33200](https://github.com/qgis/QGIS/issues/33200) | [PR #33925](https://github.com/qgis/QGIS/pull/33925) | rizično |
| neprijavljeno: pogrešna veza na serverskoj WFS3 stranici stavki, previše kosih crta | neprijavljeno | [PR #33926](https://github.com/qgis/QGIS/pull/33926) | rizično |
| QGIS pretražuje rasterske tabele pri povezivanju sa PostGIS-om | [#33885](https://github.com/qgis/QGIS/issues/33885) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| Svojstva sloja, kartica Informacije — problemi oblikovanja | [#33862](https://github.com/qgis/QGIS/issues/33862) | [PR #33955](https://github.com/qgis/QGIS/pull/33955) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Najmanje i najveće vrednosti rasterske simbolike ne mogu se zadati kao decimalne u Linux verzijama QGIS-a | [#33859](https://github.com/qgis/QGIS/issues/33859) | kod mene radi u trenutnoj razvojnoj grani master |  |
| QgsVectorLayer readStyle ne čita vidljivost prema razmeri | [#33840](https://github.com/qgis/QGIS/issues/33840) | [PR #33987](https://github.com/qgis/QGIS/pull/33987) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Kategorisana simbolika ne radi sa bigint kolonama u QGIS-u | [#33585](https://github.com/qgis/QGIS/issues/33585) | [PR #33992](https://github.com/qgis/QGIS/pull/33992) | [PR #34290](https://github.com/qgis/QGIS/pull/34290) |
| QGIS ne uspeva da primeni datoteku stila na rastere | [#29427](https://github.com/qgis/QGIS/issues/29427) | izmena nije potrebna, ali se i dalje istražuje |  |
| Kopiranje i lepljenje objekta ne radi ispravno za MultilinestringZ | [#33977](https://github.com/qgis/QGIS/issues/33977) | kod mene radi u trenutnoj razvojnoj grani master |  |
| Obrazac za uređivanje prikazuje i čuva sirove podrazumevane vrednosti iz GeoPackage-a, Spatialite-a ili SQLite-a | [#33383](https://github.com/qgis/QGIS/issues/33383) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| Nije moguće isključiti slojeve u panelu redosleda | [#33854](https://github.com/qgis/QGIS/issues/33854) | [PR #34015](https://github.com/qgis/QGIS/pull/34015) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| PostgreSQL kolona identiteta ne prepoznaje se ispravno | [#29560](https://github.com/qgis/QGIS/issues/29560) | [PR #34017](https://github.com/qgis/QGIS/pull/34017) | [PR #34291](https://github.com/qgis/QGIS/pull/34291) |
| Spatialite dobavljač ne prepoznaje automatski rastuće primarne ključeve kada definicija tabele koristi obrnute navodnike | [#34085](https://github.com/qgis/QGIS/issues/34085) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| QGIS se ruši pri kliku na dugme „Upravljaj temama karte” | [#33295](https://github.com/qgis/QGIS/issues/33295) | [PR #34090](https://github.com/qgis/QGIS/pull/34090) | [PR #34098](https://github.com/qgis/QGIS/pull/34098) |
| QGIS Server — WMS GetPrint zahtev ne uspeva sa ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | kod mene radi u trenutnoj razvojnoj grani master |  |
| QGIS 3.10.2 zamenjuje 0 vrednošću NULL | [#34118](https://github.com/qgis/QGIS/issues/34118) | [PR #34152](https://github.com/qgis/QGIS/pull/34152) | [PR #34292](https://github.com/qgis/QGIS/pull/34292) |
| Nedosledna upotreba i prikaz predstave NULL vrednosti | [#28643](https://github.com/qgis/QGIS/issues/28643) | [PR #34157](https://github.com/qgis/QGIS/pull/34157) | [PR #34293](https://github.com/qgis/QGIS/pull/34293) |
| Upravljač bazama u razvojnoj verziji 3.11 ne može da se poveže sa bazom koja podržava PostGIS | [#34132](https://github.com/qgis/QGIS/issues/34132) | [PR #34171](https://github.com/qgis/QGIS/pull/34171) | Није доступно |
| QGIS ne poštuje OGC smernice za KVP parametre | [#34148](https://github.com/qgis/QGIS/issues/34148) | [PR #34175](https://github.com/qgis/QGIS/pull/34175) | [PR #34294](https://github.com/qgis/QGIS/pull/34294) |
| QGIS 3.10 ne može da pronađe primarni ključ Postgres pogleda | [#34167](https://github.com/qgis/QGIS/issues/34167) | [PR #34179](https://github.com/qgis/QGIS/pull/34179) | [PR #34295](https://github.com/qgis/QGIS/pull/34295) |
| Dupliranje privremenog sloja zanemaruje dodata polja | [#34134](https://github.com/qgis/QGIS/issues/34134) | [PR #34199](https://github.com/qgis/QGIS/pull/34199) | [PR #34203](https://github.com/qgis/QGIS/pull/34203) |
| XML projekta QGIS razvojne verzije nije ispravan | [#34218](https://github.com/qgis/QGIS/issues/34218) | [PR #34219](https://github.com/qgis/QGIS/pull/34219) | [PR #34297](https://github.com/qgis/QGIS/pull/34297) |
| Uslovno oblikovanje celog reda zahvata pogrešne redove | [#34122](https://github.com/qgis/QGIS/issues/34122) | [PR #34305](https://github.com/qgis/QGIS/pull/34305) | [PR #34315](https://github.com/qgis/QGIS/pull/34315) |
| Greška izraza filtera vraća tačno | [#34259](https://github.com/qgis/QGIS/issues/34259) | [PR #34309](https://github.com/qgis/QGIS/pull/34309) | [PR #34512](https://github.com/qgis/QGIS/pull/34512) |
| Polja se pomeraju pri uvozu sloja sa FID atributom u GeoPackage | [#32927](https://github.com/qgis/QGIS/issues/32927) | [PR #32934](https://github.com/qgis/QGIS/pull/32934) | Није доступно |
| Razdvajanje objekata PostGIS slojeva usporeno je od verzije 3.6 | [#34326](https://github.com/qgis/QGIS/issues/34326) | zatvoreno: nije moguće ponoviti ni sa jednim od više priloženih skupova podataka |  |
| Nije moguće dodati ili sačuvati više od jednog zapisa ili objekta u Spatialite sloju ili tabeli | [#34379](https://github.com/qgis/QGIS/issues/34379) | [PR #34423](https://github.com/qgis/QGIS/pull/34423) | [PR #34513](https://github.com/qgis/QGIS/pull/34513) |
| QGIS se ruši pri promeni podrazumevane vrednosti u svojstvima privremenog tačkastog sloja posle uređivanja objekta | [#34404](https://github.com/qgis/QGIS/issues/34404) | [PR #34428](https://github.com/qgis/QGIS/pull/34428) | [PR #34514](https://github.com/qgis/QGIS/pull/34514) |
| Rasterski kalkulator postavlja jedan red piksela na vrednost bez podataka (NoData) | [#34435](https://github.com/qgis/QGIS/issues/34435) | [PR #34460](https://github.com/qgis/QGIS/pull/34460) | [PR #34511](https://github.com/qgis/QGIS/pull/34511) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.itopen.it/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| „make check” menja datoteke skladišta | [#25830](https://github.com/qgis/QGIS/issues/25830) |  |  |
| Pokretanje skupa testova ostavlja stotine direktorijuma u \~/.local/share | [#34185](https://github.com/qgis/QGIS/issues/34185) | [Izmena 96a7fb8](https://github.com/qgis/QGIS/commit/96a7fb8f5acf3a278919f88c7c5abc4d20b8b6c2) | Није доступно |
| Uklanjanje upotrebe zastarelog konstruktora QgsCoordinateReferenceSystem | [PR #34186](https://github.com/qgis/QGIS/pull/34186) | [Izmena b4fa419](https://github.com/qgis/QGIS/commit/b4fa419f7654ea7d1bce666b99f0534c415d8634) | Није доступно |
| Traženje pointcloud-a samo u šemi u kojoj je proširenje instalirano | [#33509](https://github.com/qgis/QGIS/issues/33509) | [Izmena 1f44b29](https://github.com/qgis/QGIS/commit/1f44b29933bff3b8806bba75b761dd47b6c349c8) | Није доступно |
| QGIS 3.10 ne može da učita PostGIS tabelu na MacOS Catalina-i | [#32558](https://github.com/qgis/QGIS/issues/32558) | [Izmena d15ce6b](https://github.com/qgis/QGIS/commit/d15ce6b4c30f9faed8b818c575d6b729192fa064) | [Izmena a06b164](https://github.com/qgis/QGIS/commit/a06b164b5465ee7a0f8509e737d7c71ea7c166db) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio Sandro Santilli
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Pad pri primeni pogrešnog filtera na OAFeat sloj | [#33878](https://github.com/qgis/QGIS/issues/33878) | [PR #33927](https://github.com/qgis/QGIS/pull/33927) | [PR #33958](https://github.com/qgis/QGIS/pull/33958) |
| Oracle dobavljač: ispravka upozorenja prevodioca | - | [PR #33930](https://github.com/qgis/QGIS/pull/33930) | - |
| Nije moguć uvoz 3D vektorskih podataka u Spatialite izvor, dok za GPKG radi | [#33883](https://github.com/qgis/QGIS/issues/33883) | [PR #33938](https://github.com/qgis/QGIS/pull/33938) | [PR #33945](https://github.com/qgis/QGIS/pull/33945) |
| \[Oracle\] Ispravka MultiSurface-a sa poligonom ravnih stranica | - | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | nije izvodljivo |
| Geometrije u Oracle tabeli ne prolaze proveru sdo_geom.validate_geometry_with_context(..) | [#29085](https://github.com/qgis/QGIS/issues/29085) | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | nije izvodljivo |
| QGIS WFS / OGC API — Features ne prikazuje ispravno atribute tipa liste | [#33758](https://github.com/qgis/QGIS/issues/33758) | [PR #33983](https://github.com/qgis/QGIS/pull/33983) | Није доступно |
| Legenda izaziva pad | [#32913](https://github.com/qgis/QGIS/issues/32913) | [PR #34004](https://github.com/qgis/QGIS/pull/34004) | [PR #34063](https://github.com/qgis/QGIS/pull/34063) |
| Podešavanje jedinica efekata iscrtavanja ne ostaje sačuvano | [#34089](https://github.com/qgis/QGIS/issues/34089) | [PR #34135](https://github.com/qgis/QGIS/pull/34135) | [PR #34151](https://github.com/qgis/QGIS/pull/34151) |
| Pogrešno georeferenciranje OZI .map datoteke | [#34299](https://github.com/qgis/QGIS/issues/34299) | [GDAL izmena](https://github.com/OSGeo/gdal/commit/7bedf61bbb8d8c331642b44f30c083abb43f4085) | - |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Uklanjanje preopširnih natpisa na dugmadima trake alatki rasporeda | [#30161](https://github.com/qgis/QGIS/issues/30161) | [PR #33912](https://github.com/qgis/QGIS/pull/33912) |  |
| Nije moguće nalepiti sloj u prazan projekat | [#26710](https://github.com/qgis/QGIS/issues/26710) | [PR #33961](https://github.com/qgis/QGIS/pull/33961) | [PR #33965](https://github.com/qgis/QGIS/pull/33965) |
| Upravljač bazama: dijalog izrade sloja treba zatvoriti ili isprazniti kada se novi sloj napravi | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #33910](https://github.com/qgis/QGIS/pull/33910) |  |
| Dve različite podrazumevane prečice panela za stilizovanje sloja: F7 i Ctrl+3 | [#26696](https://github.com/qgis/QGIS/issues/26696) | [PR #33984](https://github.com/qgis/QGIS/pull/33984) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Ispravke grešaka koje je uradio Paul Blottiere
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ispravka prevođenja koda na Arch Linux-u | Neprijavljeno | [PR #34110](https://github.com/qgis/QGIS/pull/34110) | [PR #34146](https://github.com/qgis/QGIS/pull/34146) |

| Pomeranje oznaka ne radi sa GPKG-om u QGIS-u 3.4 | [#30408](https://github.com/qgis/QGIS/issues/30408) | Zatvoreno: radi u razvojnoj grani master i u 3.10 | - |

| Pomoćno skladište ne može se koristiti u sloju koji nije moguće uređivati | [#30376](https://github.com/qgis/QGIS/issues/30376) | Povratne informacije: radi u razvojnoj grani master i u 3.10 | - |

| Opcije bafera oznaka definisane podacima nemaju zadate kolone i ne iscrtavaju se na karti | [#28544](https://github.com/qgis/QGIS/issues/28544) | [PR #34153](https://github.com/qgis/QGIS/pull/34153) | rizično |

| QGIS ne učitava ugrađene slojeve pri otvaranju projekata | [#34060](https://github.com/qgis/QGIS/issues/34060) | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Ugrađeni slojevi dupliraju se posle otvaranja | Neprijavljeno | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Povećanje nivoa evidentiranja serverskog izuzetka | [Razmotreno na dopisnoj listi qgis-developers](https://lists.osgeo.org/pipermail/qgis-developer/2020-February/060108.html) | [PR #34256](https://github.com/qgis/QGIS/pull/34256) | [PR #34539](https://github.com/qgis/QGIS/pull/34539) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Paul Blottiere](https://hytech-imaging.fr/)
### Mogućnost: Ispravke grešaka koje je uradio Denis Rouzaud
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Pad pri radu sa relacijama | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34255](https://github.com/qgis/QGIS/pull/34255) | - |
| Pad pri radu sa relacijama V2 | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34403](https://github.com/qgis/QGIS/pull/34403) | urađeno |
| Ispravka prikaza radnji sloja karte u tabeli atributa | Neprijavljeno | [PR #34266](https://github.com/qgis/QGIS/pull/34266) | urađeno |
| Unapređenja prevlačenja: usklađivanje izbora | [#28570](https://github.com/qgis/QGIS/issues/28570) | [PR #34411](https://github.com/qgis/QGIS/pull/34411) | Treba uraditi? |
| Unapređenja prevlačenja: podešavanje kontejnera | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34433](https://github.com/qgis/QGIS/pull/34433) |  |
| Unapređenja prevlačenja: podešavanja se više ne skrivaju iza dvoklika | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34479](https://github.com/qgis/QGIS/pull/34479) |  |
| Isključivanje automatskog pomeranja i promene razmere pri pregledanju tabele atributa sa prikazom samo vidljivih objekata | [#34486](https://github.com/qgis/QGIS/issues/34486) | [PR #34493](https://github.com/qgis/QGIS/pull/34493) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Prijanjanje i alatka za temena ne rade sa nekim slojevima ako je prijanjanje bilo uključeno pri učitavanju | [#33449](https://github.com/qgis/QGIS/issues/33449) | [PR #33757](https://github.com/qgis/QGIS/pull/33757) | Није доступно |
| Prijanjanje nije moguće u novom projektu sa novim slojem | [#32969](https://github.com/qgis/QGIS/issues/32969) | Дупликат | - |
| Keš alatke za temena ne osvežava se posle promene linijskih objekata | [#33947](https://github.com/qgis/QGIS/issues/33947) | Neće biti ispravljeno | - |
| „Popuni prsten” ne pokreće ispravno izračunavanje površine u izrazu podrazumevane vrednosti | [#32377](https://github.com/qgis/QGIS/issues/32377) | Zatvoreno: ispravljeno u 3.10 i razvojnoj grani master | - |
| „Prikaži obrazac objekta” otvara pogrešan objekat ili zapis | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | Treba uraditi |
| setFilterExpression i QGIS filter daju različite rezultate | [#33454](https://github.com/qgis/QGIS/issues/33454) | Zatvoreno: problem nije u QGIS-u | - |
| Pad pri korišćenju Oracle pogleda sa primarnim ključem tipa number bez zadate preciznosti | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | Treba uraditi |
| WCS klijent prestao je da radi sa određenim servisom pri prelasku sa 2.18 na 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | Treba uraditi |
| Pad u testu reference relacije | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Bertrand Rix
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Prijanjanje i alatka za temena ne rade sa nekim slojevima ako je prijanjanje bilo uključeno pri učitavanju | [#33449](https://github.com/qgis/QGIS/issues/33449) | [PR #33757](https://github.com/qgis/QGIS/pull/33757) | Није доступно |
| Prijanjanje nije moguće u novom projektu sa novim slojem | [#32969](https://github.com/qgis/QGIS/issues/32969) | Дупликат | - |
| Keš alatke za temena ne osvežava se posle promene linijskih objekata | [#33947](https://github.com/qgis/QGIS/issues/33947) | Neće biti ispravljeno | - |
| „Popuni prsten” ne pokreće ispravno izračunavanje površine u izrazu podrazumevane vrednosti | [#32377](https://github.com/qgis/QGIS/issues/32377) | Zatvoreno: ispravljeno u 3.10 i razvojnoj grani master | - |
| „Prikaži obrazac objekta” otvara pogrešan objekat ili zapis | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | Treba uraditi |
| setFilterExpression i QGIS filter daju različite rezultate | [#33454](https://github.com/qgis/QGIS/issues/33454) | Zatvoreno: problem nije u QGIS-u | - |
| Pad pri korišćenju Oracle pogleda sa primarnim ključem tipa number bez zadate preciznosti | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | Treba uraditi |
| WCS klijent prestao je da radi sa određenim servisom pri prelasku sa 2.18 na 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | Treba uraditi |
| Pad u testu reference relacije | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Bertrand Rix](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Zatvaranje temena linije tokom uređivanja | [#32359](https://github.com/qgis/QGIS/issues/32359) | [PR #34217](https://github.com/qgis/QGIS/pull/34217) | [PR #34285](https://github.com/qgis/QGIS/pull/34285) |
| Ispravka povezivanja sa GRASS-om na FreeBSD-u | prijavljeno na FreeBSD dopisnoj listi | [PR #34088](https://github.com/qgis/QGIS/pull/34088) | [PR #34238](https://github.com/qgis/QGIS/pull/34238) |
| \[Pravilni oblik\] Poništavanje klika pri digitalizaciji novih objekata | [#25597](https://github.com/qgis/QGIS/issues/25597) | [PR #34080](https://github.com/qgis/QGIS/pull/34080) | [PR #34302](https://github.com/qgis/QGIS/pull/34302) |
| Uklanjanje dodatog temena alatkom za dodavanje kružnog niza | [#29688](https://github.com/qgis/QGIS/issues/29688) | [PR #34058](https://github.com/qgis/QGIS/pull/34058) | [PR #34301](https://github.com/qgis/QGIS/pull/34301) |
| Privremena linija ne radi ispravno pri digitalizaciji oblika u rotiranom prozoru karte | [#33287](https://github.com/qgis/QGIS/issues/33287) | Дупликат |  |
| Digitalizacija: LineStringZ ne nasleđuje Z koordinate iz tačaka ako linija započne prijanjanjem na tačku bez Z koordinate | [#33201](https://github.com/qgis/QGIS/issues/33201) | [PR #33642](https://github.com/qgis/QGIS/pull/33642) | [PR #33951](https://github.com/qgis/QGIS/pull/33951) |
| Razdvajanje objekta ruši QGIS 3.4.6 | [#33408](https://github.com/qgis/QGIS/issues/33408) | Već ispravljeno |  |
| Ispravka algoritma orijentisanog najmanjeg graničnog pravougaonika | [#33532](https://github.com/qgis/QGIS/issues/33532) | [PR #34334](https://github.com/qgis/QGIS/pull/34334) | [PR #34338](https://github.com/qgis/QGIS/pull/34338) |
| Greška ugla koji vraća orientedMinimumBoundingBox() | [#31371](https://github.com/qgis/QGIS/issues/31371) | Zatvoreno: nedostaju povratne informacije |  |
| Ispravka izgradnje sa txt2tags \>= 3.5 | neposredno prijavio održavalac QGIS-a za FreeBSD | [PR #34377](https://github.com/qgis/QGIS/pull/34377) | [PR #34389](https://github.com/qgis/QGIS/pull/34389) |
| Ispravka menija identifikacije kada se izraz koristi kao naziv za prikaz | neprijavljeno | [PR #34361](https://github.com/qgis/QGIS/pull/34361) | [PR #34402](https://github.com/qgis/QGIS/pull/34402) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Sebastien Peillet
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Produžavanje linije ne radi u compoundCurvedZ sloju | [#32080](https://github.com/qgis/QGIS/issues/32080) | [PR #34055](https://github.com/qgis/QGIS/pull/34055) |  |
| Greška u dizajnu izbora atributa objekta | [#29542](https://github.com/qgis/QGIS/issues/29542) | [PR #34359](https://github.com/qgis/QGIS/pull/34359) |  |
| Nije moguće dodati novi objekat pri spajanju dve PostGIS tabele | [#33148](https://github.com/qgis/QGIS/issues/33148) | [PR #34216](https://github.com/qgis/QGIS/pull/34216) |  |
| Kopiranje i lepljenje između slojeva ne uspeva kada sloj ima NOT NULL ograničenja i uključene grupe transakcija | [#29603](https://github.com/qgis/QGIS/issues/29603) | Već ispravljeno kroz [PR #33688](https://github.com/qgis/QGIS/pull/33688) |  |
| QGIS se zamrzava pri izradi novih shapefile datoteka | [#32069](https://github.com/qgis/QGIS/issues/32069) | Već ispravljeno |  |
| Oracle: tabele se navode jednom za poligone i jednom za višepoligone, ali oba prikazuju sve geometrije | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) |  |
| GREŠKA: ispravka nevažećeg rezultata sloja za Oracle verzije starije od 12 | neprijavljeno | [PR #34546](https://github.com/qgis/QGIS/pull/34546) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Sebastien Peillet](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ispravka izračunavanja IN/NOT IN za veoma duge tekstove nalik brojevima | [#34314](https://github.com/qgis/QGIS/issues/34314) | [Izmena 167e0de](https://github.com/qgis/QGIS/commit/167e0de65b0106a3c19181a2c415c2b0ba0da117) | [Izmena aca059a](https://github.com/qgis/QGIS/commit/aca059a82021cb05b58664d3b0f2db751b8f37df) |
| \[obrada\] Alatka za definisanje projekcije sloja treba da upisuje .prj datoteke u ESRI WKT1 formatu | [#34007](https://github.com/qgis/QGIS/issues/34007) | [Izmena f41dd11e](https://github.com/qgis/QGIS/commit/f41dd11e9214b4d6ca5dcc31c6612a65d134ce83) | Predato |
| Prikaz „nepoznat CRS” na statusnoj traci umesto praznog teksta kada projekat ima nepoznat CRS | [#33458](https://github.com/qgis/QGIS/issues/33458) | [Izmena c6319b2](https://github.com/qgis/QGIS/commit/c6319b263992c9d52646096d851cab6c674125ff) | Predato |
| Korisnici više nisu primorani da izaberu opciju u dijalogu transformacije geodetskog datuma | [#34234](https://github.com/qgis/QGIS/issues/34234) | [Izmena 644a552](https://github.com/qgis/QGIS/commit/644a5525ec08a77b4c703a7066c94802bbfa1036) | Predato |
| Ispravka pada pri promeni rasterskog izvora podataka | [#34231](https://github.com/qgis/QGIS/issues/34231) | [Izmena caf334e6](https://github.com/qgis/QGIS/commit/caf334e65b11f9ee1590f74fe395e97d92bbe699) | [Izmena b4142c3](https://github.com/qgis/QGIS/commit/b4142c3832b9f14de97df08caf20a06dee12c02f) |
| Rad sa jedinicom „m” u prilagođenim WKT zapisima u izgradnjama sa PROJ-om 6 | [#34196](https://github.com/qgis/QGIS/issues/34196) | [Izmena bb20cee](https://github.com/qgis/QGIS/commit/bb20cee00a931da46b830f0d1e9565d9863f9ba3) | [Izmena 97c50f9](https://github.com/qgis/QGIS/commit/97c50f929fbbdd9b3eaef8f8bdf423f9daa3a163) |
| Prikaz potpunog WKT-a prilagođenog CRS-a u svojstvima sloja | [#33862](https://github.com/qgis/QGIS/issues/33862) | [Izmena 19d58bda](https://github.com/qgis/QGIS/commit/19d58bda08c202b29020a3e9c485fac80350fc79) | [Izmena 2908227](https://github.com/qgis/QGIS/commit/2908227f91ccfde245a0a608b50b7758b3eba8dd) |
| \[obrada\] Ispravka modelara koji crta linije do pogrešnog izlaza pri povezivanju zelenih izlaznih polja | Neprijavljeno | [Izmena 5ae9807](https://github.com/qgis/QGIS/commit/5ae9807303e909a504288d97a2efc4cc04a62670) | [Izmena 528a45d](https://github.com/qgis/QGIS/commit/528a45d7453b7cbeb44450d5c81de80c8dd66611) |
| \[obrada\] Ispravka algoritma Tačke duž geometrije za višedelne geometrije | [#34022](https://github.com/qgis/QGIS/issues/34022) | [Izmena 3fb18a2](https://github.com/qgis/QGIS/commit/3fb18a2260cbc432e892a4dacbae0092a775ec9d) | [Izmena ac3b446](https://github.com/qgis/QGIS/commit/ac3b446aead90d5ea5cab101807859e5ce6f1b44) |
| \[obrada\] Ispravka odbijanja QStringList vrednosti kao važećih za parametre sa više polja | Neprijavljeno | [Izmena abcb8d2](https://github.com/qgis/QGIS/commit/abcb8d20c66b3c235802b10e68d6abc34736e2c5) | [Izmena d421313](https://github.com/qgis/QGIS/commit/d421313f05fd0e5a6974568eccd36c4213f41f8f) |
| \[obrada\] Ispravka odbijanja nekih naziva polja u modelaru za parametre sa jednim poljem | Neprijavljeno | [Izmena 9bcd980](https://github.com/qgis/QGIS/commit/9bcd98094c015265e7e94c55f248248e56c24e51) | Nije primenljivo — samo za 3.12 |
| Ispravka pada pri serverskoj identifikaciji objekta | Neprijavljeno | [Izmena b3f37fde](https://github.com/qgis/QGIS/commit/b3f37fde9bc4785aebca29e6553d6c1de715f523) | Predato |
| Ispravka prekoračenja pri dodeli najveće double vrednosti tipu float i nevažećeg minimuma | Neprijavljeno | [Izmena 2b15e255](https://github.com/qgis/QGIS/commit/2b15e255eaf63f1d45b8e963fca7f9f9e4bf8d40) | Nije primenljivo — samo za 3.12 |
| Ispravka pada u QgsGeometryDuplicateCheck zbog korišćenja oslobođene memorije | Neprijavljeno | [Izmena 195576e](https://github.com/qgis/QGIS/commit/195576e57f0aff064e962ce16b37533ab4924dce) | [Izmena dc647bc](https://github.com/qgis/QGIS/commit/dc647bc56fb37207a75d55638926e7a2db75a8be) |
| Ispravka pada pri uništavanju QgsPointLocator-a tokom pozadinskog indeksiranja | Neprijavljeno | [Izmena 08adb23](https://github.com/qgis/QGIS/commit/08adb23a7ec284a2f84ecf7ac469fbe9004ab57e) | Nije primenljivo — samo za 3.12 |
| Ispravka padova pri čitanju određenih preuzorkovanih rasterskih datoteka | [#33711](https://github.com/qgis/QGIS/issues/33711) | [Izmena b2c5a45](https://github.com/qgis/QGIS/commit/b2c5a456fa4e9613ac33b8aaaed774ad3b7293a1) | [Izmena 388277e](https://github.com/qgis/QGIS/commit/388277e642d99b93bd7f25197d6418b5dfb888bd) |
| Ispravka korišćenja oslobođene memorije u simbolu 3D tačke | Neprijavljeno | [Izmena df7979c](https://github.com/qgis/QGIS/commit/df7979cf94c43352cd10db97c16075b8816ec6c4) | [Izmena 7204de2](https://github.com/qgis/QGIS/commit/7204de27f3305146fbd6f8e32355c365030afc31) |
| Ispravka curenja memorije u sloju simbola generatora geometrija | Neprijavljeno | [Izmena 1610fb8](https://github.com/qgis/QGIS/commit/1610fb8766a13351bb303ee3bfd6301dbdc6648b) | [Izmena 3944db4](https://github.com/qgis/QGIS/commit/3944db47dda6b08ea4b22f61c5e72d97597362b1) |
| Ispravka pada pri iscrtavanju u izgradnjama sa PROJ-om 6 | [#33902](https://github.com/qgis/QGIS/issues/33902) | [Izmena 8a71091](https://github.com/qgis/QGIS/commit/8a7109163a9362af2a5e0187cf2b57fc0219fe59) | [Izmena f41076d](https://github.com/qgis/QGIS/commit/f41076d45f5f259c50e3ead2cac4d664be11bbfb) |
| Ne pokušavati postavljanje oznaka na prazne geometrije | [#33931](https://github.com/qgis/QGIS/issues/33931) | [Izmena 1144974](https://github.com/qgis/QGIS/commit/11449743788f3fd346c01c46cff01bcf3f84edf0) | Nije primenljivo — samo za 3.12 |
| Ispravka padova pri izvozu reprojektovanih rasterskih slojeva | [#33801](https://github.com/qgis/QGIS/issues/33801) | [Izmena bbd055c](https://github.com/qgis/QGIS/commit/bbd055ca13a3d6ee150251222d73e3b9e76d94c5) | [Izmena 2fff8e1](https://github.com/qgis/QGIS/commit/2fff8e1205daffafa257b9312cc2c005b5e3017e) |
| Ispravka problema kodiranja shapefile datoteka | [#21264](https://github.com/qgis/QGIS/issues/21264) | Predato | Odloženo za 3.10.4 |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
