---
HasBanner: false
draft: false
releaseDate: '2024-06-21'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.38
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.38{#changelog338 }
![](images/projects/77e273e90ec2f1953a8c0b5b0097a235c85f2425.png)

Datum izdanja: 2024-06-21

Projekat QGIS sa ponosom objavljuje QGIS 3.38 Grenoble, važno izdanje puno unapređenja koja korisnicima pomažu u istraživanju prostornih podataka. Ovo izdanje donosi poboljšano filtriranje podataka i tesno povezivanje kriterijuma filtera između različitih elemenata projekta, pružajući veću kontrolu nad postupcima istraživanja podataka.

Unapređeno je upravljanje visinama, uključujući novi kontroler visine i mogućnost izričitog zadavanja vertikalnog CRS-a projekta. Ranija izdanja su iz tehničkih razloga uklanjala informacije o vertikalnom CRS-u, kao što je opisano u [predlogu za unapređenje QGIS-a 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267), ali se ovaj važan aspekt upravljanja prostornim podacima sada ponovo uvodi u QGIS.

Pored ovih osnovnih unapređenja, QGIS 3.38 donosi brojna druga poboljšanja i olakšice za svakodnevni rad, uključujući jednostavniju upotrebu, podršku za CMYK boje, poboljšanu pretragu i nove mogućnosti za tipove podataka kao što su DXF, mreže i SensorThings.

Za brz pregled svih novih mogućnosti pogledajte [video sa najvažnijim novinama na YouTube-u](https://www.youtube.com/watch?v=oktjj7xBZ54).

[![](https://img.youtube.com/vi/oktjj7xBZ54/0.jpg)](https://www.youtube.com/watch?v=oktjj7xBZ54)

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni prilozi navedeni su na [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Za zvanično članstvo pogledajte [stranicu pokrovitelja](https://qgis.org/en/site/about/sustaining_members.html). Sponzorstva finansiraju sastanke programera, infrastrukturu i ispravke grešaka. Potpun spisak sponzora nalazi se u nastavku — hvala svima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.
## Временско
### Mogućnost: Novi vremenski režim — vrednost piksela kao datum i vreme
Dostupan je novi vremenski režim za rasterske slojeve koji svaki piksel tumači kao vrednost datuma i vremena.

Pri iscrtavanju rasterskog sloja u tom vremenskom režimu, pikseli se skrivaju kada su izvan vremenskog opsega pridruženog kontekstu iscrtavanja.

Primeri zanimljivih primena vremenskih podataka obuhvataju:
- prikaz promena namene zemljišta, poput gubitka šuma
- prikaz poplava tokom vremena
- prikaz troška kretanja (npr. GRASS-ov `r.walk`)

![](images/entries/e9349bf2255cb4e027d1f91460eb4fea9710c4c1.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Алати карте
### Mogućnost: Kontroler visine za filtriranje vertikalnih podataka u 2D kartama
Novi kontroler visine omogućava korisnicima filtriranje vertikalnih podataka u 2D kartama, pružajući iskustvo slično vremenskom kontroleru za izdvajanje podataka po visinskom z-opsegu u skladu sa [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201).

Ova mogućnost dostupna je kroz novi podmeni „Filtriranje podataka” u meniju Prikaz, zajedno sa novim stavkama menija za vremenski kontroler.

Kontroler se prikazuje kao klizač opsega sa leve strane karte. Radnja za podešavanje omogućava zadavanje visinskog opsega projekta, koji određuje opseg dostupan u vidžetu.

![](images/entries/09e8196d117fbd9dc521e59ed5e206ced16e14ab.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za Z-opseg u prikazu karte i stavkama podešavanja karte
Filtriranje po visini sada je podržano u prikazima karte

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Zadavanje fiksne širine visinskog odsečka u kontroleru visine
U meniju podešavanja kontrolera visine dostupna je nova opcija za zadavanje fiksne širine visinskog odsečka.

Može se koristiti kada je potrebna određena širina visinskog opsega ili kada opseg uvek treba da bude nulte širine.

![](images/entries/89ac87d5ec596dbd04f45be17dac9532d4a120b4.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Korisnički interfejs
### Mogućnost: Opcija pretrage pomoću regularnih izraza
Dostupan je novi opcioni režim regularnih izraza za naprednu pretragu, kao u ažuriranoj pretrazi uređivača koda.

![](images/entries/2ab6a0a0e6837a51cf7e50a7104359fc063ced7e.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Otvaranje uređivača izraza srednjim klikom na zamenu definisanu podacima
## Опис
Srednji klik na ikonu zamene definisane podacima otvara dijalog uređivača izraza, kao praktična prečica umesto desnog klika pa levog klika na stavku Uredi.

![](images/entries/f44815b85558f76d7a6e6791370f683def53d51d.gif)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Симбологија
### Mogućnost: Novi jednobojni iscrtavač rastera
Dodata je nova jednobojna simbolika za rasterske slojeve. Ona omogućava veoma jednostavno i praktično iscrtavanje rastera jednom bojom.

![](images/entries/73049b50b1c9d2e2c0c22fbfdd00db58d4ffc5c0.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Podrška za iscrtavanje strelica vetra za vektorske skupove podataka mreže
Strelice vetra sa perima uobičajen su način prikazivanja jačine i pravca vetra na kartama. Novi tip simbolike olakšava korišćenje ovog moćnog načina vizuelizacije za vektorske skupove podataka mreže.

Strelice vetra kodiraju brzinu vetra u čvorovima (nautičkim miljama na sat), pa korisnici moraju izričito izabrati odgovarajuće jedinice da bi se podaci ispravno prikazali ili koristiti prilagođeni množilac za pretvaranje vrednosti u čvorove.

![](images/entries/1f5b158227f114192f411835adfb8dd40d0a8900.webp)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
## Postavljanje oznaka
### Mogućnost: Postavka najvećeg rastojanja za oznake tačaka
Dodata je nova opciona postavka za režime postavljanja „Oko tačke” i „Kartografski”, kojom se zadaje najveće rastojanje oznaka od objekta. Koristi se zajedno sa postojećom postavkom rastojanja da definiše opseg rastojanja na kojima se oznake mogu postaviti od odgovarajućih tačkastih objekata.

Time postavljanje ovih slojeva postaje prilagodljivije, što omogućava postavljanje većeg broja oznaka na kartama sa mnogo sadržaja.

Kada je za sloj izabran režim „oko tačke”, kandidati za oznake bliži tački uvek imaju prednost nad udaljenijim.

Kada je za sloj izabran „kartografski” režim, podrazumevano se takođe daje prednost bližim oznakama. Nova padajuća lista omogućava korisnicima upravljanje prioritetom, uz opciju davanja prednosti redosledu položaja. Ako je uključena, prednost imaju kandidati na odgovarajućim položajima (npr. gore levo), bez obzira na rastojanje od tačke. Drugi položaji se koriste tek kada se nijedna oznaka ne može postaviti unutar najvećeg rastojanja oznake.

![](images/entries/cf8223309d9bf77cf5634a7166706e3b9841bda9.webp)

Razvoj ove mogućnosti finansirao je Rubicon Concierge Real Estate Services

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opcija postavljanja „preko tačke” u kartografskom režimu oznaka
Dodata je nova opcija za postavljanje oznaka "O" = "over point" (preko tačke), kada je režim postavljanja oznaka podešen na „kartografski”.

Kada prioriteti postavljanja objekta definisani podacima uključuju ovu novu opciju 'O', oznaka se može postaviti neposredno preko odgovarajuće tačke.

![](images/entries/25c00222d0e6f17efda6784e8ce9a577275618a8.webp)

Razvoj ove mogućnosti finansirao je Rubicon Concierge Real Estate Services

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Приказивање
### Mogućnost: Kontrola poluprečnika i najveće vrednosti toplotne karte definisana podacima
To omogućava korisnicima da zadaju poluprečnik i maksimum koji odgovaraju trenutnoj situaciji, kao što su trenutna razmera karte, trenutni objekat atlasa za štampu ili trenutni vremenski opseg.

Uključene su i osnovne izmene potrebne za svojstva definisana podacima na nivou iscrtavača objekata, koje mogu poslužiti za proširivanje drugih klasa vektorskih iscrtavača (npr. grupisanje ili razmeštanje tačaka).

Razvoj ove mogućnosti finansirao je Rubicon Concierge Real Estate Services

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Rasporedi za štampu
### Mogućnost: Podrška za tabulatore u QgsTextFormat i QgsTextRenderer
Zbog [regresije](https://github.com/qgis/QGIS/issues/56981) QGIS je uklanjao tabulatore i ograničavao njihovu upotrebu u određenim kontekstima, poput poravnavanja znakova u legendama.

![](images/entries/b8934ab8ad907adbc628a9e168fcbd9c88af83ee.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Kopiranje mreža u uređivaču rasporeda
U uređivač rasporeda za štampu dodato je dugme za kopiranje (dupliranje) izabrane mreže.

To pojednostavljuje pravljenje novih mreža koje se samo malo razlikuju od postojeće ili korišćenje postojeće mreže kao šablona.

![](images/entries/bad634a873669247fe13d334d080b0b1cb6e1363.webp)

Razvoj ove mogućnosti finansirao je [NaturalGIS](https://naturalgis.pt/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Opcija filtera po z-opsegu za karte u rasporedu
Nova postavka stavki karte u rasporedu omogućava korisnicima zadavanje određenog visinskog/z-opsega za filtriranje 2D karata u rasporedu, slično postojećoj postavci vremenskih filtera.

Kada je postavljena, slojevi karte koji podržavaju filtriranje 2D z-opsega filtriraju se tako da prikazuju samo sadržaj unutar tog opsega.

Pored toga, opseg z-filtriranja može biti definisan podacima, što omogućava različite z-opsege za objekte atlasa ili izveštaja na osnovu njihovih svojstava.

![](images/entries/c7f2cc35cfaf4a101ee2be654688142fb83ac055.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dugmad za proširivanje i skupljanje stabla legende u rasporedu
Dodata su nova dugmad koja olakšavaju proširivanje i skupljanje stabala legende u rasporedima za štampu.

![](images/entries/e3ada0021b7137123133b645093168bd483530a7.webp)

Ovu mogućnost je razvio [Harrissou Sant-anna](https://github.com/DelazJ)
## Izrazi
### Mogućnost: Promenljive @map\_z\_range koje odražavaju vrednosti z-opsega karte
U QGIS izraze dodate su nove promenljive za preuzimanje trenutnih vrednosti `@map_z_range_lower` i `@map_z_range_upper`, koje odražavaju z-opseg prikaza karte.

![](images/entries/ab7a53d114337665cded7fd178658144222d1962.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Upravljanje podacima
### Mogućnost: Pravila dupliranja polja pri dupliranju objekata
Pri dupliranju objekta (i njegovih podređenih objekata) na objektima QgsField biće dostupno novo pravilo dupliranja.

Ovo ponašanje može se podesiti pomoću interfejsa za pravila u definiciji obrasca objekata sloja. Aktivno definisano pravilo primenjivaće se na sve objekte duplirane opštim alatkama karte pri kopiranju objekta (npr. digitalizacija uz „pomeri i kopiraj” ili kopiranje i nalepljivanje iz prikaza karte ili tabele atributa).

Trenutno su dostupna tri pravila:
- **Dupliraj vrednost** (podrazumevani režim): pravi kopiju vrednosti atributa izvornog objekta.
- **Podrazumevana vrednost**: za razliku od podrazumevanog režima, ova postavka vraća vrednost novih objekata na podrazumevanu vrednost obrasca zadatu u dizajneru obrazaca (obično QGIS izraz).
- **Ukloni vrednost**: poništava i uklanja vrednost polja (NULL).

![](images/entries/76e7f27309a07b9bb7e61a074efa81c1340bfbed.webp)

Ovu mogućnost je razvio [signedav](https://github.com/signedav)
### Mogućnost: Režim „Fiksni vremenski opseg po kanalu” za vremensku kontrolu rastera
Ovaj režim može se koristiti kada je svaki kanal rasterskog sloja povezan sa fiksnim vremenskim opsegom, npr. u NetCDF fajlovima.

Korisnik može ručno da popuni tabelu datumima početka i kraja za svaki kanal rastera ili da napravi tabelu pomoću QGIS izraza koji vraćaju vrednosti datuma i vremena

![](images/entries/7075b0b60ec0f0d4e5901e4d94452fa187b9a787.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Fiksni visinski opseg za rasterske slojeve
Uvedena je nova opcija za zadavanje veze visine sa rasterskim slojevima. Ona omogućava zadavanje fiksnog visinskog opsega sloja i može se koristiti kada sloj ima jednu fiksnu visinu ili opseg (odsečak) visinskih vrednosti.

Korisnici mogu zadati donju i gornju granicu visinskog opsega sloja i odrediti da li su te granice uključene ili isključene.

Kada je ova opcija uključena, sloj će biti vidljiv na 2D kartama sa aktivnim filtriranjem po visini samo ako je njegov opseg uključen u z-opseg karte.

![](images/entries/64a2386154517472b58a41f2551b0d8d30951770.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Fiksni visinski opseg za slojeve mreže
Za slojeve mreže dostupan je novi režim fiksnog visinskog opsega, ekvivalentan istom režimu za rasterske slojeve. On uvodi novu opciju za povezivanje visine sa slojevima mreže i omogućava zadavanje fiksnog visinskog opsega sloja. Može se koristiti kada sloj ima jednu fiksnu visinu ili opseg (odsečak) visinskih vrednosti.

Korisnici mogu zadati donju i gornju granicu visinskog opsega sloja i odrediti da li su te granice uključene ili isključene.

Kada je ova opcija uključena, sloj će biti vidljiv na 2D kartama sa aktivnim filtriranjem po visini samo ako je njegov opseg uključen u z-opseg karte.

![](images/entries/88a53a76a505418c2ed776f70fb56cd5bd85031b.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Režim „Fiksni opseg po kanalu” za visine rastera
U ovom novom režimu svakom kanalu rastera može se pridružiti fiksni visinski opseg.

Namenjen je izvorima podataka koji podatke o visini predstavljaju kanalima, npr. NetCDF rasteru sa podacima o temperaturi na različitim dubinama okeana.

Pri iscrtavanju se bira i koristi NAJVIŠI odgovarajući kanal za podatke sloja. Podešavanje iscrtavača ostaje nepromenjeno bez obzira na izabrani kanal, pa korisnici moraju podesiti iscrtavanje sloja pomoću reprezentativnog opsega koji obuhvata podatke iz svih kanala.

Podešavanje sloja predstavljeno je tabelom rasterskih kanala koju korisnik može uređivati, sa donjim i gornjim vrednostima. Korisnici mogu ručno popuniti ove vrednosti ili pomoću QGIS izraza automatski popuniti vrednosti svih kanala.

Definisanje vrednosti izrazima omogućava korisnicima pravljenje izraza koji izdvajaju korisne informacije iz metapodataka fajla kojima bi inače bilo teško rukovati, poput samih naziva kanala, npr. "Band 001: depth=-5500 (meters)".

![](images/entries/9622032fd646ac79cc63e48ed30eca1841c9993b.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Režim „Dinamički visinski opseg po kanalu” za rastere
Dostupan je novi dinamički režim podešavanja visine rastera u kome se visinski opseg rasterskih kanala izračunava pomoću para QGIS izraza za donju i gornju granicu visinskog opsega sloja.

U ovom režimu korisnik može zadati QGIS izraze za donju i gornju vrednost koje odgovaraju rasterskim kanalima, koristeći promenljive kao što su @band, @band\_name i @band\_description uz standardne vrednosti QGIS izraza, globalne promenljive i promenljive projekta.

Na primer:

    @band * 100
    
To se može koristiti kada svaki kanal predstavlja vertikalni odsečak podataka od 100 m.

Izraz se izračunava po potrebi da bi se utvrdio stvarni visinski opseg koji odgovara svakom kanalu.

To se razlikuje od režima „Fiksni visinski opseg po kanalu”, u kome korisnici moraju ručno da unesu visinu za svaki kanal posebno, a te vrednosti se zatim smatraju konstantama. Taj režim je najbolji za rastere sa nepravilnim koracima visinskih vrednosti kanala, dok dinamički režim više odgovara podacima sa pravilnim visinskim koracima između kanala.

![](images/entries/d40450a1bcc9d3d2d3c5565681228b1d52256b69.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Fiksni visinski opseg po grupi skupova podataka za slojeve mreže
Dodatna mogućnost zadavanja fiksnog visinskog opsega po grupi skupova podataka za slojeve mreže slična je novom režimu „fiksni opseg po kanalu” za rasterske slojeve, ali omogućava zadavanje opsega visine po grupi skupova podataka za slojeve mreže.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izvoz svih linija sa najmanjom širinom pri izvozu u DXF
U izvoz u DXF dodata je opciona postavka koja omogućava zapisivanje svih linija sa najmanjom širinom 0 (tanka linija).

Linije nulte širine u DXF fajlovima obično ostaju minimalne u CAD-u bez obzira na nivo zumiranja. Ova mogućnost zato može biti veoma korisna za kompatibilnost izvezenih DXF fajlova koji se uređuju drugim softverom, naročito pri velikoj gustini podataka.

![](images/entries/1c7a18b41d42049e6c6ab7538d74d69406b837bb.webp)

Razvoj ove mogućnosti finansirao je [Stadtwerke München](http://www.swm.de/)

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Zamena imena slojeva koji se izvoze u DXF
Sada je moguće zameniti izlazno ime pojedinačnih izvezenih slojeva. Nove opcije podešavanja dodate su dijalozima izvoza u DXF za izvoz projekata, izvoz slojeva i algoritmu obrade „Izvezi slojeve u DXF”.

![](images/entries/83f65d9f8afbd45ecc0fa6b2804a7981f6192e7e.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://qgis.ch/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: Pravljenje DXF blokova za tačkaste simbole sa svojstvima definisanim podacima
Dodatno je poboljšano korišćenje referenci unutar DXF-a, posebno za složena svojstva definisana podacima, čime se dobijaju znatno manji DXF fajlovi za složene slojeve sa ponovljenim tačkastim simbolima.

Za optimizaciju performansi i obuhvatanje svih mogućih kombinacija atributa koristi se heširanje atributa. Kada su mnoge kombinacije jedinstvene, svaki blok bi se koristio gotovo samo jednom, što daje veliki izlazni fajl. Za upravljanje takvim slučajevima dijalog „Izvezi projekat u DXF” sada sadrži opcije za ograničavanje broja blokova po sloju simbola (-1 znači bez ograničenja). Ako je ograničenje ceo broj, npr. 5, pravi se samo 5 blokova sa najvećim brojem referenci, a ostali simboli zapisuju se neposredno.

![](images/entries/5de078fe33adb052f1177d7359432e69c84d81fa.webp)

Razvoj ove mogućnosti finansirao je [Stadtwerke München](http://www.swm.de)

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Opcija „Koristi samo izabrane objekte” za izvoz u DXF
Dijalozima za izvoz u DXF dodata je nova opcija koja omogućava izvoz samo trenutno izabranih objekata.

Podrazumevano je ova postavka isključena.

![](images/entries/28e6ac14aac9b118efadc23167f795da2bc0c19c.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://www.qgis.ch/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: Uvoz i izvoz postavki dijaloga „Izvoz u DXF”
Korisnici mogu da sačuvaju i vrate postavke grafičkog interfejsa dijaloga za izvoz u DXF, što omogućava izvoz proizvoljnog broja konfiguracija za ponovnu upotrebu ili deljenje sa kolegama radi lakše saradnje.

Postavke se izvoze u XML fajl koji se može učitati u interfejs za podešavanje izvoza u DXF, pri čemu zamenjuje postojeće vrednosti postavki.

![](images/entries/7f343b6a090823e6a090f4a33423cdd52fb655a8.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://qgis.ch/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Obrasci i vidžeti
### Mogućnost: Podrška za CMYK u vidžetu boja
Vidžetu boja dodata je podrška za CMYK u skladu sa [CMYK QEP-om](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283).

![](images/entries/b5572a60bcc06b580b55f42d2b87f6825daa5774.webp)

Razvoj ove mogućnosti finansirao je Métropôle de Bordeaux

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Opseg nadređenog objekta pri dodavanju i uređivanju podređenog objekta kroz vidžet uređivača relacija
Opseg current\_parent\_\* sada je dostupan pri dodavanju i uređivanju podređenih objekata kroz vidžet uređivača relacija u obrascu atributa.

To je veoma korisno kada uneti objekat ili vrednost zavise od nadređenog entiteta koji se unosi istovremeno, ali čiji atributi i geometrija još nisu dostupni jer nadređeni objekat još nije unet.

Razvoj ove mogućnosti finansirao je [Hansestadt Herford](https://www.herford.de/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: „Poklapanje sadržaja” za automatsko dovršavanje u vidžetu veze vrednosti
Ranije je funkcija automatskog dovršavanja pronalazila poklapanja samo od početka teksta, ali nova opcija u polju za potvrdu omogućava pronalaženje sadržanih vrednosti bilo gde u tekstu.

Staro ponašanje ostaje podrazumevano za automatsko dovršavanje, pa se ova postavka mora posebno uključiti.

![](images/entries/3834e0b22600cce776ac149910fd9246bda6bd9c.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Grupisanje u vezi vrednosti
Vidžetu uređivača veze vrednosti dodata je mogućnost grupisanja stavki u grupe vrednosti. Korisnici takođe mogu da prikažu vrednost grupe kao naslov grupe u padajućim listama i tabelarnim vidžetima.

![](images/entries/3ef4fa48ee89cc91babb736dd477a1db6b66bcbc.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Легенда слоја
### Mogućnost: Legenda preliva boja za vektorske slojeve toplotne karte
Umesto izostavljanja legende za ove slojeve, QGIS sada prikazuje preliv boja kao traku preliva.

Korisnici mogu da podese tekst oznaka minimuma i maksimuma, smer trake i font.

Ovo ažuriranje menja i interni API vektorskih iscrtavača, omogućavajući im da prave i druge tipove čvorova legende osim `QgsSymbolLegendNodes`, čime se otvara mogućnost budućeg proširivanja postojećih iscrtavača.

![](images/entries/06b024c9294de21d36cc6efb702c342106a6242d.webp)

Razvoj ove mogućnosti finansirao je Rubicon Concierge Real Estate Services

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Filter stabla slojeva „Prikaži samo neispravne slojeve”
Kada je uključen, u stablu se prikazuju samo slojevi sa neispravnim izvorima.

To omogućava lako pronalaženje neispravnih slojeva u velikim, složenim projektima, gde bi inače mogli ostati neprimećeni!

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Обрада
### Mogućnost: Više detalja u dijalogu istorije
Dostupan je novi prikaz stabla za pregled stavki istorije obrade. Klik na korensku stavku svakog unosa prikazuje ceo dnevnik algoritma, a odgovarajuće Python ili qgis\_process naredbe prikazane su kao podređene stavke.

To pruža korisnije informacije pri pregledu istorije, uz zadržavanje svih ranije dostupnih podataka.

![](images/entries/34df4b46463545d3d9fc20168d386ffc04d9341d.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opcija „Pokreni izabrane korake” u dizajneru modela
Nova radnja omogućava pokretanje samo izabranih koraka modela, odnosno izvršavanje njegovog podskupa.

Početno stanje preuzima se iz prethodnih izvršavanja modela u dizajneru, pa su rezultati ranijih koraka modela dostupni izabranim koracima.

Time korisnik može ispravljati delove velikog modela bez stalnog pokretanja celog modela radi provere. Naročito je<br />korisno kada početni koraci modela dugo traju!

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opcija „Prikaži izlazne slojeve” za podređene algoritme modela
Pri uređivanju modela u dizajneru, kontekstnom meniju na desni klik dodata je opcija „Prikaži izlazne slojeve” za svaki podređeni korak modela<br />koji je izvršen. Izbor ove opcije dodaje izlazne slojeve tog koraka kao nove slojeve u trenutni QGIS projekat.

Ova radnja dostupna je za sve podređene algoritme u modelu, čak i kada njihovi izlazi nisu podešeni kao izlazi modela. Dostupna je i posle izvršavanja modela, čak i ako sam model ne uspe (npr. zbog pogrešno podešenog kasnijeg koraka).

Ovo je zamišljeno kao pomoć pri otklanjanju grešaka. Ako model ne uspe ili daje neočekivane rezultate, korisnik sada može da prati model i pregleda izlaze sumnjivih koraka, bez dodavanja privremenih izlaza i ponovnog izvršavanja radi provere.

Dodata je i radnja „Prikaži dnevnik”, koja omogućava pregled dnevnika svakog podređenog algoritma nakon zatvaranja dijaloga algoritma.

![](images/entries/f4357f5df60617753cb9fc215f4cce96f34139b2.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prag rastojanja krajnjih tačaka za analizu mreže
Alatkama za analizu mreže dodat je opcioni parametar praga rastojanja krajnjih tačaka.

Ranije ponašanje, koje ostaje podrazumevano, jeste da krajnje tačke UVEK prijanjaju uz najbližu tačku u sloju mreže, bez obzira na udaljenost od mreže. To je dovodilo do grešaka kada tačke prijanjaju uz granu na proizvoljno velikom rastojanju.

Ponašanje praga zavisi od algoritma:
- Alatki „Područje dostupnosti (iz sloja)” dodat je novi opcioni izlaz za „objekte bez dostupne putanje”. Ovaj izlaz sadrži objekte za koje je utvrđeno da su predaleko od mreže. Svi ostali objekti unutar zadatog rastojanja tolerancije od mreže čuvaju se u standardnom izlazu alatke.
- Za alatku „Područje dostupnosti (iz tačke)” prijavljuje se greška ako je tačka predaleko od mreže
- Za alatku „Najkraća putanja (od tačke do tačke)” prijavljuje se greška ako je početna ili odredišna tačka predaleko od mreže.
- Za alatke „Najkraća putanja (od sloja do tačke)” i „Najkraća putanja (od tačke do sloja)”: 
- Prijavljuje se greška ako je **tačka** predaleko od mreže.
- Dodat je novi opcioni izlaz za „objekte bez dostupne putanje”. Ovaj izlaz sadrži objekte za koje je utvrđeno da su predaleko od mreže. Svi ostali objekti unutar zadatog rastojanja tolerancije od mreže čuvaju se u standardnom izlazu alatke.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za dekoratore zasebnog datuma i vremena
QGIS obrada je ranije podržavala generisanje i obradu vrednosti datuma i vremena kao jedinstvenog tipa datetime, dok ovo izdanje podržava definisanje objekata datetime, time i date kao zasebnih tipova podataka.

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## Opcije aplikacije i projekta
### Mogućnost: Vertikalni CRS za projekte
U skladu sa [QEP \#267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267), projektima je dodata nova opcija vertikalnog CRS-a.

Ako je CRS projekta složen, vertikalni CRS projekta biće vertikalna komponenta glavnog CRS-a projekta. U suprotnom, koristiće se vrednost koju je korisnik izričito postavio.

Korisnici mogu zadati vertikalni CRS na kartici Visina u svojstvima projekta.

Ako je složeni CRS definisan kao aktivni CRS projekta, definicija vertikalnog CRS-a izvodi se iz njega. Ako je trenutni CRS projekta 2D/horizontalni, korisnici mogu izričito odabrati sopstveni vertikalni CRS.

Ova mogućnost ne utiče na iscrtavanje ni na rad sa objektima i trenutno predstavlja samo svojstvo metapodataka.

API objekata projekta takođe je proširen radi podrške ovoj mogućnosti i sada obuhvata metode:
- crs(): postojeća metoda projekta za definisani CRS projekta
- verticalCrs(): nova metoda projekta za preuzimanje vertikalnog referentnog sistema
- [crs3D()](https://github.com/qgis/QGIS/pull/57107): poseban pristupnik za preuzimanje složenog referentnog sistema (kombinacije crs i verticalCrs)

![](images/entries/83cc370834aa045a61e3021da640753f406f4a23.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Visinski opseg u svojstvima projekta
Ova postavka omogućava zadavanje gornje i donje granice visine projekta u skladu sa [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201), pružajući pri filtriranju visinskog opsega iskustvo slično podešavanju vremenskog opsega projekta.

Može se zadati na kartici Visina (ranije „Teren”) u svojstvima projekta i proširuje API klase QgsProjectElevationProperties.

![](images/entries/c9f0765306562047cdba7a675587d484d5a7ce51.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Сензори
### Mogućnost: Proširivanje objekata
Ova izmena omogućava proširivanje SensorThings entiteta atributima povezanih podređenih objekata, čime se relacioni SensorThings model predstavlja kao tradicionalna „ravna” tabelarna struktura pogodna za GIS.

Na primer, pri izboru entiteta Location korisnici sada mogu da uključe proširivanje na "Things &gt; Datastreams &gt; Observations". To daje više „naslaganih” tačkastih objekata lokacije, po jedan za svako opažanje, a atributi svake tačke sadrže atribute lokacije, stvari, toka podataka i opažanja.

Ovu mogućnost najbolje je koristiti u kombinaciji sa prostornim obuhvatom, ograničenjem broja objekata ili prilagođenim filterom, jer u suprotnom može proizvesti veoma zahtevne upite pozadinskom servisu!

Dostupna je opcija za ograničavanje broja podređenih objekata vraćenih pri proširivanju. Podrazumevano se vraća umeren broj objekata kako bi se smanjilo opterećenje servisa, a preuzimanje velikog broja objekata korisnici moraju izričito uključiti.

![](images/entries/457f84d686c8c91d0fc894920ab462511226c0d2.webp)

Razvoj ove mogućnosti finansirali su [BRGM](https://www.brgm.fr/en) i [Water4All Partnership](https://www.water4all-partnership.eu)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za SensorThings Multidatastreams
Dodata je podrška za tip entiteta Multidatastream, kako je definisan u proširenju "MultiDatastream extension" verzije 1.1 specifikacije SensorThings.

Iako specifikacija predviđa opcionu poligonsku geometriju za MultiDatastreams, mnogi serveri za ovaj entitet izlažu druge tipove geometrije ili vraćaju greške pri čitanju njegove geometrije. QGIS zato sada, pored podrazumevanog učitavanja u obliku poligonskih slojeva, nudi i učitavanje MultiDatastreams kao slojeva bez geometrije, čime podržava širi opseg veza.

Razvoj ove mogućnosti finansirali su [BRGM](https://www.brgm.fr/en) i [Water4All Partnership](https://www.water4all-partnership.eu)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Razdvajač okvira podataka senzora serijskog porta
Podešavanju senzora serijskog porta dodata je nova opcija razdvajača okvira podataka.

Kada se u poslednjem delu podataka pristiglih sa serijskog porta pronađe više okvira, ova implementacija vraća sve okvire podataka. Korisnici zatim mogu izrazom dodatno podeliti poslednju vraćenu vrednost senzora na pojedinačne okvire (npr. pomoću string\_to\_array).

![](images/entries/6cc5c72f2a9ff329f8a507e63e28d3771b26c0d3.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Opciona postavka ograničenja broja objekata
Omogućava zadavanje najvećeg broja objekata koji se traže od servisa, čime se sprečava njegovo preopterećivanje prevelikim brojem zahteva

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za tekst podskupa u SensorThings
Omogućava zadavanje prilagođenih filtera sloja pomoću sintakse filtera SensorThings.

Za filtere SensorThings slojeva dostupan je prilagođeni grafički interfejs, koji olakšava pravljenje ispravnih filtera na jeziku filtera SensorThings.

Razvoj ove mogućnosti finansirali su [BRGM](https://www.brgm.fr/en) i [Water4All Partnership](https://www.water4all-partnership.eu)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Grafikoni profila
### Mogućnost: Tolerancija za linije i poligone
Alatka visinskog profila poboljšana je podrškom za toleranciju linija i poligona (2D/3D), što je ilustrovano prikazima bušotina (iz [dodatka OpenLog](https://plugins.qgis.org/plugins/openlog/)).

Bez podrške za toleranciju svaki linijski ili poligonski objekat prikazuje se u celosti na grafikonu visinskog profila čim preseče krivu profila. Uz toleranciju koju zadaje korisnik, na grafikonu se iscrtavaju samo presečeni odsečci objekta koji se nalaze unutar zadate oblasti.

![](images/entries/25b1f63397246b4195891a08956b38239e78df07.gif)

Razvoj ove mogućnosti finansirao je CEA/DAM François Renard

Ovu mogućnost je razvio [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Dobavljači podataka
### Mogućnost: Filtriranje SensorThings slojeva po obuhvatu
Omogućava korisnicima zadavanje granice obuhvata sloja, tako da se objekti učitavaju samo unutar tog obuhvata.

Obuhvat se može zadati u upravljaču izvorima podataka pre dodavanja sloja ili naknadno promeniti na kartici Izvor u svojstvima sloja.

Razvoj ove mogućnosti finansirali su [BRGM](https://www.brgm.fr/en) i [Water4All Partnership](https://www.water4all-partnership.eu)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za prefiks veb proksija u ArcGIS URL adresama
U dijalozima za podešavanje ArcGIS-a dostupno je novo polje prefiksa, kojim korisnici mogu definisati URL prefiks veb proksija za pristup ArcGIS servisima. Prefiks se dodaje na početak svih zahteva.

![](images/entries/671e0f4b015b4a575c6bb1255317f0af56a6c056.webp)

Ovu mogućnost je razvio [Vytax](https://github.com/Vytax)
### Mogućnost: Podrška za brzu procenu obuhvata na SAP HANA vezama
Sačuvani metapodaci obuhvata mogu se koristiti uz novu opciju veze „koristi procenjene metapodatke”, koja omogućava unapred izračunatu procenu obuhvata i znatno brže povezivanje sa velikim tabelama.

Iako se izbegavaju zahtevne agregatne funkcije pri ponovnom izračunavanju obuhvata, informacije o obuhvatu HANA tabela dostupne su tek posle delta spajanja. Podrazumevano se ova opcija vraća na standardno izračunavanje obuhvata agregatnim funkcijama kada podaci nisu dostupni ili još nisu izračunati.

![](images/entries/cf6ffc5f71ca8d57e9f3f717bf3e960c5afb51e4.webp)

Ovu mogućnost je razvio [Johannes Quast](https://github.com/jatsqi)
## QGIS Server
### Mogućnost: Podrazumevano ograničenje rezultata GetFeatureInfo
Nova postavka omogućava zadavanje podrazumevane vrednosti FEATURE\_COUNT za svaku WMS vezu posebno, uz unapred zadatu vrednost 10.

Ova podrazumevana vrednost važi i pri dodavanju WMS slojeva iz pregledača, a može se zameniti za svaki sloj prilikom dodavanja iz upravljača izvorima podataka.

Podrazumevano ponašanje pri dodavanju slojeva iz upravljača izvorima podataka ostaje nepromenjeno, pa i dalje važi vrednost 10 ako nije izričito promenjena u postavkama veze.

![](images/entries/aa3907488d32cf1e90bb04115dfacffb5cdfee21.webp)

Razvoj ove mogućnosti finansirala je [nemačka korisnička grupa QGIS-a (QGIS Anwendergruppe Deutschland e.V.)](https://qgis.de/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Informacije o CRS-u u WMS izlazu GetFeatureInfo kada se razlikuje od WGS84
GeoJSON izričito zahteva korišćenje OGC:CRS84, ali kada se QGIS Server WMS-u pošalje zahtev GetFeatureInfo koji izričito traži CRS različit od WGS84, izlaz sada uključuje definiciju CRS-a u obliku kompatibilnom sa starijim [formatom GeoJSON specifikacije](http://wiki.geojson.org/GeoJSON_draft_version_6#Specification), koji je podržavao više koordinatnih referentnih sistema.

Razvoj ove mogućnosti finansirao je Eurométropole de Strasbourg

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## Mogućnosti programiranja
### Mogućnost: Zamena i zamena svih poklapanja u QgsCodeEditorWidget
Nova mogućnost zamene omogućava zamenu podudarnog teksta. Ako je uključena pretraga regularnim izrazima, uhvaćene grupe iz obrasca regularnog izraza mogu se koristiti u tekstu zamene preko brojčanog identifikatora grupe (npr. pomoću `\1`).

Pored toga, uređivač skripti za obradu prenet je na klasu `QgsCodeEditorWidget` i njene mogućnosti.

![](images/entries/286b7da77b39735f963327f8c0c373a4530023fc.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Registrovanje prilagođenih izvora visinskog profila
Dodali smo novu klasu `QgsProfileSourceRegistry`, koja autorima osnovnog programa i dodataka omogućava registrovanje izvora profila koji nisu slojevi karte (npr. izvora zasnovanih na veb servisima profila).

Ovi prilagođeni izvori profila mogu generisati visinske profile koji se prikazuju u glavnom usidrenom vidžetu visinskog profila i kao stavke rasporeda.

Za to dodatak treba da napravi potklasu `QgsAbstractPluginSource` i prosledi je registru pomoću `registerProfileSource()`. Isto tako, dodatak treba da odjavi registrovane izvore pomoću `unregisterProfileSource()`, najverovatnije u svojoj metodi `unload()`.

Kao i drugi QGIS registri, registar izvora profila dostupan je iz objekta `QgsApplication`: `QgsApplication.profileSourceRegistry()`.

![Primer prilagođenog izvora profila](images/entries/custom_profile_source.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://www.qgis.ch/)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| QGIS ne može da učita klase objekata iz .gdb baze sa 64-bitnim ObjectID-jem | [#57471](https://github.com/qgis/QGIS/issues/57471) | Verovatno više nije greška sa GDAL 3.9 |  |
| QGIS se ruši pri izvozu podataka WFS servisa u DXF fajl | [#57139](https://github.com/qgis/QGIS/issues/57139) | Nije moguće reprodukovati |  |
| Problemi sa WFS vezom posle ažuriranja QGIS-a sa LTR 3.28.2 na LTR 3.34.4 | [#56931](https://github.com/qgis/QGIS/issues/56931) | Nije greška u QGIS-u |  |
| [GML] asGml3() pravi neispravan GML za CurvePolygon | [#57355](https://github.com/qgis/QGIS/issues/57355) | [PR #57476](https://github.com/qgis/QGIS/pull/57476) | [PR #57485](https://github.com/qgis/QGIS/pull/57485) |
| GDAL dobavljač obrade: upozorenje "FutureWarning: Neither ogr.UseExceptions() nor ogr.DontUseExceptions() has been explicitly called" | [#57344](https://github.com/qgis/QGIS/issues/57344) | [PR #57477](https://github.com/qgis/QGIS/pull/57477) | Nije odgovarajuće |
| QGIS ne može da napravi usaglašene GeoPackage fajlove sa UTC vremenskim oznakama "Z" | [#57262](https://github.com/qgis/QGIS/issues/57262) | [PR #57483](https://github.com/qgis/QGIS/pull/57483) | [PR #57548](https://github.com/qgis/QGIS/pull/57548) |
| QGIS ne može da učita klase objekata iz .gdb baze sa 64-bitnim ObjectID-jem | [#57471](https://github.com/qgis/QGIS/issues/57471) | [GDAL PR 9980](https://github.com/OSGeo/gdal/pull/9980) | Није доступно |
| [OAPIF] Polja definisana serverom ne preuzimaju se pri pravljenju novog objekta | [#57486](https://github.com/qgis/QGIS/issues/57486) | [PR #57547](https://github.com/qgis/QGIS/pull/57547) | [PR #57549](https://github.com/qgis/QGIS/pull/57549) |
| QGIS3.28.15: poligonski objekti iz ArcGIS GDB pretvaraju se u TABELU nakon uređivanja u QGIS-u | [#57536](https://github.com/qgis/QGIS/issues/57536) | [GDAL PR 10008](https://github.com/OSGeo/gdal/pull/10008) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (itOpen / qcooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problem QGIS Server GetFeatureInfo sa WMTS slojem | [#57441](https://github.com/qgis/QGIS/issues/57441) | [PR #57491](https://github.com/qgis/QGIS/pull/57491) | Na čekanju |
| Nije moguće povezivanje sa SQL Server-om u QGis 3.34.3 | [#56136](https://github.com/qgis/QGIS/issues/56136) | Nije moguće reprodukovati |  |
| Anotacije u oblačićima ne preuzimaju formatiranje teksta | [#57423](https://github.com/qgis/QGIS/issues/57423) | Nije moguće reprodukovati |  |
| „Generiši XYZ pločice” ne iscrtava oznake iz slojeva servisa ArcGIS Vector Tile | [#57443](https://github.com/qgis/QGIS/issues/57443) | [PR #57517](https://github.com/qgis/QGIS/pull/57517) | Na čekanju |
| Praznina posle imena računara u SQL serveru izaziva nedoslednu grešku | [#57358](https://github.com/qgis/QGIS/issues/57358) | [PR #57518](https://github.com/qgis/QGIS/pull/57518) | Na čekanju |
| GDAL/OGR algoritmi obrade mogu neprimetno dati pogrešan rezultat ako je ulaz vektorski "memory" sloj sa kolonom "fid" | [#57343](https://github.com/qgis/QGIS/issues/57343) | [PR #57522](https://github.com/qgis/QGIS/pull/57522) | Na čekanju |
| Sortiranje redova tabele atributa ne radi | [#57338](https://github.com/qgis/QGIS/issues/57338) | [PR #57624](https://github.com/qgis/QGIS/pull/57624) | Na čekanju |
| Nije moguće uređivati elemente u rasporedu za štampu nakon zaključavanja elementa | [#57331](https://github.com/qgis/QGIS/issues/57331) | [PR #57543](https://github.com/qgis/QGIS/pull/57543) | Na čekanju |
| QGIS 3.34 LTR ne učitava REST servise sa refererima | [#57288](https://github.com/qgis/QGIS/issues/57288) | Nije moguće ponoviti problem (na grani master) |  |
| Nova Postgis/Postgres veza NE čuva korisničko ime i lozinku kada se to zatraži | [#57284](https://github.com/qgis/QGIS/issues/57284) | [PR #57544](https://github.com/qgis/QGIS/pull/57544) |  |
| Postavljanje veličine fonta oznake ispod 0.3 zamrzava QGIS kada se koriste metri | [#57336](https://github.com/qgis/QGIS/issues/57336) | [PR #57560](https://github.com/qgis/QGIS/pull/57560) |  |
| Server: nepoklapanje identifikatora kolekcije servisa OAPIF/WFS3 | [#57556](https://github.com/qgis/QGIS/issues/57556) | [PR #57561](https://github.com/qgis/QGIS/pull/57561) | Na čekanju |
| [Upravljač rasporedima] Funkcija izraza wordwrap ne radi ako je stavka legende skrivena | [#57589](https://github.com/qgis/QGIS/issues/57589) | Nije moguće ponoviti problem (na grani master) — zatvorio autor prijave |  |
| [ux][layouts] Ispravka međusobnog isključivanja stilova stavke legende | neprijavljeno | [PR #57605](https://github.com/qgis/QGIS/pull/57605) | Није доступно |
| Izlaz izraza se ne prikazuje dok se ne otvori tabela atributa (PostGIS slojevi) | [#57578](https://github.com/qgis/QGIS/issues/57578) | Nije moguće ponoviti problem (na grani master i u verziji 3.36) |  |
| QGIS Server pogrešno postavlja objekte karte u izlazu kada postoji više karata | [#57631](https://github.com/qgis/QGIS/issues/57631) | Nije greška |  |
| Trenutno izabrani objekat ostaje označen kao „izmenjen” posle čuvanja u prikazu obrasca tabele atributa | [#57644](https://github.com/qgis/QGIS/issues/57644) | [PR #57674](https://github.com/qgis/QGIS/pull/57674) |  |
| JSON tekst se ne čita iz GPKG-a | [#57673](https://github.com/qgis/QGIS/issues/57673) | [PR #57707](https://github.com/qgis/QGIS/pull/57707) | Није доступно |
| Mape vrednosti zanemaruju dužinu polja | [#57634](https://github.com/qgis/QGIS/issues/57634) | [PR #57690](https://github.com/qgis/QGIS/pull/57690) |  |
| Rezultati identifikacije vrednosti rasterskih podataka ne koriste odgovarajući decimalni separator | [#57765](https://github.com/qgis/QGIS/issues/57765) | [PR #57769](https://github.com/qgis/QGIS/pull/57769) | Na čekanju |
| Problem padajuće liste veze vrednosti — izbor se vraća na podrazumevanu vrednost pri izboru opcije podtipa | [#57808](https://github.com/qgis/QGIS/issues/57808) | Nije moguće ponoviti problem (čeka se povratna informacija) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio David Signer (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Pogrešno prikazan vidžet radnje | [#33464](https://github.com/qgis/QGIS/issues/33464), [#57398](https://github.com/qgis/QGIS/issues/57398), [#56966](https://github.com/qgis/QGIS/issues/56966) | [PR #57475](https://github.com/qgis/QGIS/pull/57475) | Nije odgovarajuće |
| Prilagođena svojstva variableNames i variableValues brišu se kada postoji više prilagođenih promenljivih sloja | [#57334](https://github.com/qgis/QGIS/issues/57334) | [PR #57490](https://github.com/qgis/QGIS/pull/57490) | Nije odgovarajuće |
| Podrazumevane vrednosti koje zavise od drugih polja ne primenjuju se ispravno kada polje nije deo obrasca napravljenog dizajnerom za prevlačenje | [#57411](https://github.com/qgis/QGIS/issues/57411) | [PR #57527](https://github.com/qgis/QGIS/pull/57527) | Nije odgovarajuće |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [David Signer (OPENGIS)](https://www.opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli (strk)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Poboljšanja dokumentacije u stablu izvornog koda | neprijavljeno | [PR #57594](https://github.com/qgis/QGIS/pull/57594) |  |
| Pretvaranje u mala slova u QGIS upravljaču bazama podataka ne radi | [#52898](https://github.com/qgis/QGIS/issues/52898) | [PR #57645](https://github.com/qgis/QGIS/pull/57645) |  |
| Tip "money" (PostgreSQL) tumači se kao tekst | [#25529](https://github.com/qgis/QGIS/issues/25529) | [PR #57513](https://github.com/qgis/QGIS/pull/57513) |  |
| Ispravka pokretanja testova zasnovanih na kontejnerima pomoću podman-a | [#57724](https://github.com/qgis/QGIS/issues/57724) | [PR #57688](https://github.com/qgis/QGIS/pull/57688) |  |
| QGIS 3.34 ne može da prepozna PostgreSQL relacije napravljene pomoću složenih ključeva | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Ispravka otkrivanja složenih ključeva u PostgreSQL-u | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Obuhvat podataka preuzetih iz PostGIS kolone GEOGRAPHY ne može da se promeni | [#30294](https://github.com/qgis/QGIS/issues/30294) | [PR #57514](https://github.com/qgis/QGIS/pull/57514) |  |
| Test test_core_project ne prolazi ako TMPDIR ima vrednost različitu od /tmp | [#57610](https://github.com/qgis/QGIS/issues/57610) | [PR #57606](https://github.com/qgis/QGIS/pull/57606) |  |
| Testovi prave direktorijume u ~/.local/share | [#50587](https://github.com/qgis/QGIS/issues/50587) |  |  |
| Direktorijum /tmp pun je privremenih QGIS fajlova nakon pokretanja ctest | [#48884](https://github.com/qgis/QGIS/issues/48884) |  |  |
| Test test_provider_postgresprovider TestPyQgsPostgresProvider.testExtent ne proverava obuhvat | [#57818](https://github.com/qgis/QGIS/issues/57818) | [PR #57829](https://github.com/qgis/QGIS/pull/57829) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Sandro Santilli (strk)](https://strk.kbt.io/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Sprečavanje pada u sažetku kada je lista grešaka prazna | neprijavljeno | [PR #57658](https://github.com/qgis/QGIS/pull/57658) | [PR #57661](https://github.com/qgis/QGIS/pull/57661) |
| Simbol maskiranja trenutnog sloja nije naveden u panelu stilova | [#57248](https://github.com/qgis/QGIS/issues/57248) | [PR #57679](https://github.com/qgis/QGIS/pull/57679) | [PR #57783](https://github.com/qgis/QGIS/pull/57783) |
| Maskiranje linije od markera ne radi pri štampanju rasporeda ili izvozu u PDF | [#57564](https://github.com/qgis/QGIS/issues/57564) | [PR #57694](https://github.com/qgis/QGIS/pull/57694) |  |
| Qgis se ruši pri digitalizaciji linija | [#57617](https://github.com/qgis/QGIS/issues/57617) | Nije moguće reprodukovati |  |
| Pad pri pokretanju provere topologije radi potvrde korektivnih izmena. | [#53425](https://github.com/qgis/QGIS/issues/53425) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Provera topologije se ruši | [#57627](https://github.com/qgis/QGIS/issues/57627) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Kompajliranje za Debian sid Qt6 ne uspeva pri izgradnji sip-a, Python veze | [#57760](https://github.com/qgis/QGIS/issues/57760) | problem izvornog projekta, čeka se odgovor na dopisnoj listi PyQt/sip |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Alatka za kopiranje i nalepljivanje objekata postavlja celobrojna i decimalna polja odredišnog objekta na 0 ako su polja izvornog objekta NULL | [#57710](https://github.com/qgis/QGIS/issues/57710) | [PR #57851](https://github.com/qgis/QGIS/pull/57851) | [PR #57855](https://github.com/qgis/QGIS/pull/57855) |
| Izvoz Postgres sloja sa više kolona geometrije ne uspeva | [#57757](https://github.com/qgis/QGIS/issues/57757) | Nije greška |  |
| Alatka za georeferenciranje: podrazumevano ime izvoza sa akcentovanim znakom u francuskom (_modifié) | [#55389](https://github.com/qgis/QGIS/issues/55389) | [Transifex](https://app.transifex.com/qgis/QGIS/translate/#fr/$/412589941?q=text%3A_modified) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| qgsabstractmaterialsettings: obrada izbora u addParametersToEffect | neprijavljeno | [PR #57803](https://github.com/qgis/QGIS/pull/57803) | nije preneto u stariju verziju |
| qgs3daxis: ispravka izbora strane kocke | neprijavljeno | [PR #57848](https://github.com/qgis/QGIS/pull/57848) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ispravka grešaka vektorskog izvoza sa selektivnim maskiranjem | [#50734](https://github.com/qgis/QGIS/issues/50734) | [PR #57843](https://github.com/qgis/QGIS/pull/57843) | Previše nametljivo |
| Ispravka grešaka vektorskog izvoza sa selektivnim maskiranjem | [#54788](https://github.com/qgis/QGIS/issues/54788) | [PR #57703](https://github.com/qgis/QGIS/pull/57703) | Previše nametljivo |
| Ispravka grešaka vektorskog izvoza sa selektivnim maskiranjem | [PR #57623](https://github.com/qgis/QGIS/pull/57623) | Previše nametljivo |  |
| Ispravka grešaka vektorskog izvoza sa selektivnim maskiranjem | [PR #57498](https://github.com/qgis/QGIS/pull/57498) | Previše nametljivo |  |
| Pritiskom na Escape treba obrisati trenutne rezultate identifikacije | [#47984](https://github.com/qgis/QGIS/issues/47984) | [PR #57774](https://github.com/qgis/QGIS/pull/57774) | Није доступно |
| Ispravka pojedinih GRASS vektora koji se pogrešno prikazuju kao skupovi podataka | neprijavljeno | [PR #57780](https://github.com/qgis/QGIS/pull/57780) | [PR #57786](https://github.com/qgis/QGIS/pull/57786) |
| Ne pokušavati učitavanje teksta obuhvata kao sloja | [#57758](https://github.com/qgis/QGIS/issues/57758) | [PR #57772](https://github.com/qgis/QGIS/pull/57772) | [PR #57787](https://github.com/qgis/QGIS/pull/57787) |
| Ograničavanje klasifikacije sa fiksnim intervalom na najviše 999 klasa | [PR #50290](https://github.com/qgis/QGIS/pull/50290) | [PR #57722](https://github.com/qgis/QGIS/pull/57722) | Nije odgovarajuće |
| Ne pokušavati povezivanje vidžeta sa null slojevima vektorskih pločica | neprijavljeno | [PR #57721](https://github.com/qgis/QGIS/pull/57721) | Није доступно |
| Ne prikazivati nevažeće upozorenje „Stil nije pronađen u bazi podataka” pri dodavanju slojeva vektorskih pločica | neprijavljeno | [PR #57714](https://github.com/qgis/QGIS/pull/57714) | Nije odgovarajuće |
| Zamena postavke podrazumevane ekstenzije obrade postavkom zasnovanom na tekstu | [#57676](https://github.com/qgis/QGIS/issues/57676) | [PR #57702](https://github.com/qgis/QGIS/pull/57702) | Nije odgovarajuće |
| Ispravka pogrešnih pokušaja učitavanja izlaza modela u projekte | [#57698](https://github.com/qgis/QGIS/issues/57698) | [PR #57701](https://github.com/qgis/QGIS/pull/57701) | [PR #57715](https://github.com/qgis/QGIS/pull/57715) |
| Ispravka dijaloga za dodavanje objekta koji ne vraća položaj kada se prikazuje modalno | neprijavljeno | [PR #57686](https://github.com/qgis/QGIS/pull/57686) | [PR #57700](https://github.com/qgis/QGIS/pull/57700) |
| Ispravka radnje „otvori u spoljnom uređivaču” u uređivaču Python skripti | neprijavljeno | [PR #57682](https://github.com/qgis/QGIS/pull/57682) | Nije odgovarajuće |
| Ispravka neispravnog unaprednog preuzimanja rasterskih slojeva | neprijavljeno | [PR #57663](https://github.com/qgis/QGIS/pull/57663) | [PR #57667](https://github.com/qgis/QGIS/pull/57667) |
| Ispravka nedostajućih informacija o tipu polja, npr. u objašnjenjima horizontalnih zaglavlja tabele atributa | neprijavljeno | [PR #57621](https://github.com/qgis/QGIS/pull/57621) | Nije odgovarajuće |
| Ne pokušavati crtanje u indeksiranu sliku | neprijavljeno | [PR #57601](https://github.com/qgis/QGIS/pull/57601) |  |
| Ograničavanje vrednosti funkcije set_color_part radi izbegavanja Qt upozorenja kada su zadate vrednosti van opsega | neprijavljeno | [PR #57600](https://github.com/qgis/QGIS/pull/57600) |  |
| Dodavanje testova iscrtavanja teksta sa RTL oznakama | [PR #57586](https://github.com/qgis/QGIS/pull/57586) |  |  |
| Ispravka orijentacije zasnovane na rotaciji kada su uključene HTML oznake | neprijavljeno | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | Previše nametljivo |
| Ispravka zanemarene veličine fonta definisane podacima kada su aktivne HTML oznake | neprijavljeno | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | Previše nametljivo |
| Ne postavljati @value na visinu reda pri izračunavanju višerednog poravnanja | neprijavljeno | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | Previše nametljivo |
| Ne pokušavati učitavanje CRS teksta kao sloja karte | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57508](https://github.com/qgis/QGIS/pull/57508) | [PR #57541](https://github.com/qgis/QGIS/pull/57541) |
| Ne pokušavati učitavanje CRS teksta kao sloja karte | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57576](https://github.com/qgis/QGIS/pull/57576) | [PR #57579](https://github.com/qgis/QGIS/pull/57579) |
| Ispravka alatke za produžavanje linije kada je CRS sloja različit od CRS-a karte | [#49267](https://github.com/qgis/QGIS/issues/49267) | [PR #57575](https://github.com/qgis/QGIS/pull/57575) |  |
| Ispravka pogrešno iscrtanih bafera teksta za stavku HTML oznake | neprijavljeno | [PR #57551](https://github.com/qgis/QGIS/pull/57551) | [PR #57571](https://github.com/qgis/QGIS/pull/57571) |
| Ispravka veličina maski oznaka koje se vraćaju na 0 | neprijavljeno | [PR #57555](https://github.com/qgis/QGIS/pull/57555) | [PR #57569](https://github.com/qgis/QGIS/pull/57569) |
| Ispravka tabulatorskih pozicija u tekstu legende | [#56981](https://github.com/qgis/QGIS/issues/56981) | [PR #57554](https://github.com/qgis/QGIS/pull/57554) | Није доступно |
| Ispravka boja novih kategorija dijagrama koje se ne biraju nasumično | [#56862](https://github.com/qgis/QGIS/issues/56862) | [PR #57532](https://github.com/qgis/QGIS/pull/57532) | [PR #57539](https://github.com/qgis/QGIS/pull/57539) |
| Prikazivanje ikona padajućih lista stilova ispune i poteza u tamnim temama | neprijavljeno | [PR #57506](https://github.com/qgis/QGIS/pull/57506) | [PR #57510](https://github.com/qgis/QGIS/pull/57510) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
