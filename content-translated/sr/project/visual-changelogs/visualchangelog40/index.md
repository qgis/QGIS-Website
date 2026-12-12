---
HasBanner: false
draft: false
releaseDate: '2026-03-06'
section: project
sidebar: true
title: Pregled izmena za QGIS 4.0
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 4.0{#changelog40 }
<img src="images/projects/388120cc4ef54e6b606481e3c2b08ba3738b5c17.png" class="img-responsive img-rounded center-block" />

Datum izdanja: 2026-03-06

Čekanju je kraj! QGIS 4.0 je stigao!

[QGIS](https://qgis.org) (<https://qgis.org>) je najpopularniji svetski desktop geografski informacioni sistem otvorenog koda (GIS). Ljudi širom sveta koriste ga za pregled, uređivanje, analizu i deljenje prostornih podataka. Omogućava profesionalnu kartografsku produkciju i podržava stotine formata prostornih podataka. QGIS je jedan od projekata fondacije OSGeo, fondacije za geoprostorni softver otvorenog koda koja demokratizuje pristup prostornim platformama (<https://osgeo.org>).

Od skromnih početaka pre više od 20 godina naš projekat neprestano jača, kako ponudom softvera, tako i snažnom, raznovrsnom i živom zajednicom koja podržava i koristi QGIS širom sveta.

Sa velikim zadovoljstvom objavljujemo novo glavno izdanje QGIS 4.0, koje predstavlja uspešan završetak dugo planirane tehničke migracije i prelazak osnove QGIS-a na okvir Qt6.

Na površini, postojeće korisnike očekuje poznat GIS način rada koji su zavoleli u prethodnim izdanjima. Ispod površine, međutim, uvedene su značajne promene održavanja i upotrebljivosti. One omogućavaju QGIS-u 4.0 pristup savremenim bibliotekama, uz neophodna poboljšanja performansi i bezbednosti koda.

Radi lakšeg prelaska našeg živog ekosistema, gde god je moguće zadržali smo zastarele API-je, smanjujući potreban rad autora dodataka. Iako za pojedine stare API-je, poput API-ja obrade iz QGIS-a 2.x, buduća podrška i kompatibilnost kroz seriju 4.x nisu zagarantovane, autori postojećih dodataka mogu lako obezbediti kompatibilnost sa novim izdanjem pomoću [vodiča kompatibilnosti sa Qt6](https://github.com/qgis/QGIS/wiki/Plugin-migration-to-be-compatible-with-Qt5-and-Qt6).

Dok su trajale pripreme za QGIS 4.0, zajednica programera dodala je preko 100 novih mogućnosti širom aplikacije, čineći QGIS moćnijim, prilagodljivijim, bezbednijim i jednostavno boljim. Uz razvoj koda, rastuća zajednica korisnika nastavila je da deli projekte, stilove, skripte i druge resurse, podstičući uzbudljiv rast obnovljenog [QGIS Hub-a](https://hub.qgis.org/) i povezanih sajtova zajednice.

Ako želite da saznate više o izdanju, pogledajte kako [zajednica prenosi objavu](https://youtu.be/SQJZm5Y0EKs)!

[![](https://img.youtube.com/vi/SQJZm5Y0EKs/0.jpg)](https://www.youtube.com/watch?v=SQJZm5Y0EKs)

Za brz obilazak svih novih mogućnosti pogledajte [video sa najvažnijim novinama na YouTube-u](https://youtu.be/wTK1exokBA8), a za detaljan pregled mogućnosti i poboljšanja pogledajte [vizuelni pregled izmena](https://qgis.org/project/visual-changelogs/visualchangelog40/) ovog izdanja.

[![](https://img.youtube.com/vi/wTK1exokBA8/0.jpg)](https://www.youtube.com/watch?v=wTK1exokBA8)

QGIS je rezultat zajedničkog rada i želimo da zahvalimo programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem!

Ako želite da donirate vreme, novac ili na drugi način doprinesete boljem QGIS-u, posetite [QGIS.ORG](https://qgis.org/) i pomozite!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora sa većim ili manjim prilozima projektu dostupna je na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za takve članove](https://qgis.org/en/site/about/sustaining_members.html). Podrškom QGIS-u pomažete finansiranje redovnih sastanaka programera, održavanje infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih sponzora navedena je ispod — veliko hvala svim sponzorima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i niste obavezni ništa da platite za njegovo korišćenje. Naprotiv, želimo da podstaknemo što više ljudi da ga koristi bez obzira na finansijski ili društveni položaj. Verujemo da osnaživanje ljudi alatkama za prostorno odlučivanje vodi boljem društvu za celo čovečanstvo.
## Временско
### Mogućnost: Nova postavka akumuliranja piksela u režimu predstavljanja vremenskih vrednosti
Dodata je opcija akumuliranja piksela, dostupna kada je vremenski režim rastera postavljen na predstavljanje vremenskih vrednosti. Ona odgovara mogućnosti vektorskih slojeva da akumuliraju objekte tokom vremena kada je vremensko stanje objekta predstavljeno jednim poljem datuma i vremena.<br />Naročito je korisna pri animiranoj vremenskoj navigaciji sa kombinovanim vektorskim i rasterskim slojevima.

<img src="images/entries/bcb3022b31756fa9b9bb2a161bdc74633e53c515.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Алати карте
### Mogućnost: Alatka karte za uređivanje praznih segmenata
Dodata je alatka za uređivanje praznih segmenata, opisana u [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345).<br />Omogućava definisanje praznih segmenata po objektu na osnovu šablonske linijske simbolike i sprečava crtanje crtica ili markera u njima.<br />Prazni segmenti čuvaju se u svojstvu definisanom podacima, u polju podataka ili pomoćnog skladišta. Alatka omogućava:
- Klik blizu linije za početak pravljenja segmenta i ponovni klik za završetak uređivanja
- Izbor segmenta i njegovo uklanjanje tasterom Del
- Prevlačenje početka ili kraja postojećeg segmenta duž linije radi skraćivanja ili produžavanja

<img src="images/entries/05d17bd62aaa441e7756a5bf5970d4ddc90760da" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su [Grad Frankfurt – Sekretarijat za urbanizam i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Kopiranje objekata u nizu duž linije
Nova alatka karte omogućava kopiranje objekata u nizu duž linije i dostupna je za poligone, linije i tačke.

<img src="images/entries/60adf287a322741a4f92f851fcfc369b068ed097.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
## Korisnički interfejs
### Mogućnost: Novi dizajn početne stranice
QGIS 4.0 ima novu početnu stranicu sa proširivim dizajnom za bolji rad, u skladu sa [QEP 347](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/351).

<img src="images/entries/26a97dc32083858218bfe1bfd34d00af243b6bef.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Isporuka tema kroz dodatke
Dodavanje novih tema osnovnom QGIS-u, poput Night Mapping i Blend of Gray, zahteva mnogo održavanja i ograničava kreativnost autora jer teme obično moraju biti neutralne, opšte i pristupačne.<br />QGIS sada podržava teme kroz API dodataka, pa zajednica može primenjivati teme i prilagođene stilove aplikacije bez menjanja njenog osnovnog dela, otvarajući novu dimenziju korisničkog iskustva.

Ova mogućnost razvijena je u [slobodno vreme, uz inspiraciju :)](https://github.com/qgis/QGIS/pull/64495)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Pravljenje korisničkih traka alatki i menija
QGIS sada omogućava pravljenje korisničkih menija i traka alatki za snažno prilagođavanje.<br />Time je sproveden [QEP \#343](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-343-customized-toolbars-and-menus.md).

<img src="images/entries/553f1a2b5712a2f02d6a5a038197c1baefe6c012" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su [Grad Frankfurt – Sekretarijat za urbanizam i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Zumiranje dvostrukim klikom u tabeli atributa
Korisnici sada mogu dvostrukim klikom na stavku tabele atributa odmah izabrati objekat i zumirati na njega.

<img src="images/entries/50fa542fa614721b36cac2efce700c9800a33c59.gif" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nass](https://github.com/lanckmann)
## Симбологија
### Mogućnost: Kopiranje i nalepljivanje svih stilova između slojeva
Kada sloj ima više stilova, kontekstni meni stabla slojeva sada sadrži radnju „Kopiraj sve stilove”, koja kopira definicije SVIH stilova sloja u privremenu memoriju.<br />Na drugom sloju korisnici mogu izabrati „Nalepi sve stilove” radi kopiranja SVIH izvornih stilova, bez ručnog prolaska kroz svaki stil i pojedinačnog nalepljivanja.

<img src="images/entries/76ce4e014c2eb3e29ac33b4b5708834c66961430.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Dodatne grupisane kategorije stilova u interfejsu kopiranja i nalepljivanja
U podmeni kopiranja i nalepljivanja stila stabla slojeva dodate su prečice grupisanih kategorija. One omogućavaju brzo kopiranje i nalepljivanje skupa kategorija između slojeva.

<img src="images/entries/86c35bb07f30070746cfeed9bd533c786bba0df4.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Напомене
### Mogućnost: Potpuno nova alatka za izbor anotacija
Kao deo implementacije [QEP \#344](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/344), koji uvodi kopiranje, pomeranje i rotiranje slojeva anotacija, nova alatka izbora pruža interaktivne operacije nad stavkama anotacija, uključujući:
- izbor stavki anotacija, uz Shift za uključivanje ili isključivanje dodatnih stavki iz izbora
- pomeranje izabranih stavki mišem i tastaturom
- brisanje izabranih stavki
- promenu veličine izabranih stavki pomoću ručica miša
- rotiranje izabranih stavki pomoću ručica miša

<img src="images/entries/db55791d9e7c92428f8165d661bc264fd09ae61c.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
### Mogućnost: Tekstualne anotacije u 3D prikazima karte
Kada je sloj anotacija podešen za iscrtavanje kao 3D panoi, i tekstualne anotacije prikazuju se kao panoi.<br />Za linijski i pravougaoni tekst pano se postavlja u sredinu linije ili pravougaonika. Korisnici mogu podesiti format teksta 3D panoa. Izvorni format 2D anotacije se zanemaruje, omogućavajući korisnicima<br />da posebno za 3D tekst naprave čitljiviji i prikladniji format.

<img src="images/entries/ce930ee001993bd8bd7ecf0477aac6e5e9436da1.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Iscrtavanje markera sloja anotacija kao 3D panoa
Dodata je opcija prikaza slojeva anotacija u 3D kartama. U svojstvima sloja anotacija, na kartici 3D, može se zadati iscrtavanje kao 3D panoi. Tada se svi MARKERI sloja prikazuju kao plutajući simboli iznad 3D karte, dok se linije i poligoni zanemaruju.<br />Korisnici kontrolišu vezivanje za teren i pomeraj panoa, kao i prikaz pokaznih linija, odnosno vertikalnih linija između panoa i odgovarajućeg mesta na površini terena.

<img src="images/entries/a74b316080040084674f70ed22492ad06da3c5be.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [North Road](https://north-road.com/)
## Postavljanje oznaka
### Mogućnost: Zanemarivanje praznina pri otkrivanju sudara oznaka
Ova opcija, dostupna SAMO za zakrivljene oznake, kontroliše tretiranje praznina, poput razmaka i tabulatora, pri proveri sudara dve oznake ili oznake sa preprekom. Postojeće podrazumevano ponašanje tretira praznine kao tekstualne znakove i ne dozvoljava preklapanje sa prazninama druge oznake.<br />Kada je uključena opcija „Zanemari praznine oznaka pri otkrivanju sudara”, one se zanemaruju pri proveri preklapanja oznaka i prepreka.<br />To je korisno pri označavanju dugih linija sa velikim razmacima između reči, kada se želi dozvoliti tekst ili druge objekte unutar tih razmaka, na primer pri označavanju reka ili puteva. Postavka može biti definisana podacima radi naprednih izraza, poput uključivanja samo za dovoljno duge objekte.

<img src="images/entries/25ba4e122bd28db3d8cbf57717e1b4576dc790a5.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Prerađeno označavanje višedelnih geometrija
Postojeće polje „Označi svaki deo višedelnih objekata” zamenjeno je padajućom listom opcija obrade višedelnih geometrija.<br />Dostupne opcije su:
- **Označi samo najveći deo**: odgovara postojećem podrazumevanom ponašanju, kada opcija „označi svaki deo” nije uključena.
- **Označi svaki deo istim tekstom**: odgovara postojećem ponašanju kada korisnik uključi opciju „označi svaki deo”.
- **Raspodeli redove teksta oznake po delovima**: potpuno novo ponašanje koje deli tekst oznake između delova višedelne geometrije. Tekst se deli na znakovima novog reda i svaki red postavlja zasebno na odgovarajući deo ulazne geometrije. Deljenje se obavlja NAKON postavke „Prelomi na znaku”, pa se uvažava i prilagođeni znak novog reda koji je korisnik zadao. Ako geometrija nema dovoljno delova za tekst oznake, suvišni redovi se zanemaruju.

<img src="images/entries/69d0f632877a1a7380e957dd0b4d7321906d7005.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Režimi postavljanja zakrivljenih oznaka
Dostupni su novi režimi postavljanja zakrivljenih oznaka koji omogućavaju precizniju kontrolu položaja teksta, u skladu sa [QEP 404](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-404-curved-placement-modes.md).<br />Ovi režimi vidljivi su i uključeni kada je linijski sloj podešen za zakrivljene oznake. Dostupna je zamena definisana podacima radi kombinovanja različitih režima unutar jednog sloja.<br />Novi režimi uključuju:
- **Podrazumevano**: postojeće ponašanje bez promene. Znakovi se postavljaju uz pravilne razmake između znakova i reči duž zakrivljene linije.
- **Postavi znakove na temena**: svaki znak oznake postavlja se tako da mu je leva osnovna tačka na odgovarajućem temenu zakrivljene linije. Prvi znak je na početku, drugi na drugom temenu, treći na trećem i tako dalje. Ako linija nema dovoljno temena za sve znakove, višak znakova se zanemaruje i ne iscrtava. Ako rastojanje oznake nije nula, znak se vertikalno pomera od temena za to rastojanje. Znakovi se rotiraju prema uglu linije na temenu.
- **Prilagodi razmake znakova dužini linije**: povećava ili smanjuje razmake između znakova svake oznake da bi ceo tekst odgovarao stvarnoj dužini zakrivljene linije.
- **Prilagodi razmake reči dužini linije**: povećava ili smanjuje razmake između reči svake oznake da bi ceo tekst odgovarao stvarnoj dužini zakrivljene linije.

<img src="images/entries/1c0ce144f536089eabaaf9066453d60a5ae2ca01.gif" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
## Приказивање
### Mogućnost: Unapred definisani skupovi selektivnog maskiranja
Pri podešavanju maskiranja sloja korisnici sada mogu izabrati unapred definisan skup iz padajuće liste ispod izvora maski, bez složenog upravljanja. To je naročito korisno za velike projekte gde više slojeva upućuje na isti složeni skup izvora maski, na primer više slojeva maskiranih istim skupom označenih slojeva.<br />Podrazumevana vrednost „prilagođeno” odgovara postojećem zasebnom podešavanju slojeva, ali korisnici mogu praviti, preimenovati i uklanjati skupove selektivnog maskiranja. Promene uključenih izvora skupa automatski se primenjuju na SVE povezane slojeve.

<img src="images/entries/a73331ff4395c78b8152d289d1759a55aeafd04d.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
## 3D mogućnosti
### Mogućnost: Isključivanje izvoza terena pri izvozu 3D scene
Dijalog izvoza 3D scene dobio je opciju uključivanja i isključivanja izvoza terena. Opcije terena uvek su aktivne, čak i kada je njegovo iscrtavanje isključeno. Opcija `terrain resolution` važna je samo za DTM ili onlajn teren i mora biti isključena za druge tipove terena.

<img src="images/entries/45d755c8e01bb45c2b728dd1dc59dc6afabe8856.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: Isticanje identifikovanih objekata u 3D prikazima
QGIS sada podržava isticanje vektorskih objekata u 3D prikazima. Identifikovani poligoni ističu se poluprovidnim prekrivačem i debelom linijom siluete, slično 2D prikazu karte, sa odgovarajućom bojom i providnošću. Efekat se uvek iscrtava iznad drugih entiteta. Ako se istaknuti objekti preklapaju iz trenutnog ugla gledanja, iscrtava se objedinjena silueta na prividnom obodu.

<img src="images/entries/49c5a902146f5890162179a952c10a44757a8437.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Mogućnost: Poprečni preseci sa fiksnom tolerancijom (širinom) i pomeranjem levo/desno
Pri definisanju poprečnog preseka korisnik obično bira dve krajnje tačke, a trećim klikom širinu, odnosno toleranciju preseka. Nova verzija omogućava zaključavanje tolerancije, pa se biraju samo dve krajnje tačke bez ponovnog zadavanja širine. Tolerancija aktivnog preseka može se menjati i unosom vrednosti u interfejsu.<br />3D prikazi sada omogućavaju i pomeranje aktivnog preseka levo ili desno kao u vidžetu visinskog profila, dugmadima menija ili prečicama tastature.

<img src="images/entries/d6998552d0292c6f65ef77d8ad881abdd252e88f.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Danska agencija za klimatske podatke](https://www.klimadatastyrelsen.dk/)

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Mogućnost: Dinamička podela vektora na blokove
U prethodnim verzijama vektorski slojevi deljeni su na blokove u 3D prikazima prema fiksnim nivoima zumiranja. Sada se dubina četvorostrukog stabla dinamički prilagođava, a svaki nivo učitava samo najveći broj objekata koji je korisnik zadao kao „Najviše objekata po bloku”. To omogućava iscrtavanje većih slojeva bez učitavanja svih objekata pri udaljavanju.

<img src="images/entries/7d0ed17befd3fb5d351c9d3ea603ae1ea4741fdd.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Mogućnost: Iscrtavanje dna izdignutih poligona
3D simboli poligona sada mogu opciono uključiti dno pri iscrtavanju. Ranije ono nije bilo uključeno, pa je pri prikazu zapreminskih podataka u obliku kutija nedostajala donja strana.

<img src="images/entries/74053b5b39cc9e15d7175643786aa48edb459486.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Mogućnost: Podrška za 2D prekrivač karte
Nova mogućnost 3D prikaza omogućava prekrivanje 2D kartom centriranom oko položaja 3D kamere i opciono prikazivanje njenog vidnog volumena.

<img src="images/entries/0c322a45de5780379e95e0f0d7467482e1d6661a.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: Esri slojevi scena
Dodat je novi dobavljač podataka za ESRI I3S slojeve popločanih scena, poznate kao „scene layers” ili „scene servers”. Iscrtavanje je dostupno u 2D i 3D prikazima karte.<br />Kako učitati I3S podatke:
- sa ArcGIS REST servera, preko upravljača izvorima podataka ili panela pregledača; ranije se slojevi scena nisu prikazivali, a sada se prikazuju
- otvaranjem lokalnog SLPK fajla, prevlačenjem iz pregledača fajlova, panelom pregledača ili upravljačem izvorima podataka na kartici Scene<br />Napomene:
- podržan je I3S \>= 1.7
- podržani su tipovi slojeva 3DObject i IntegratedMesh
- podržani su skupovi podataka u „globalnom” režimu (EPSG:4326) i „lokalnom” režimu (bilo koji projektovani CRS)

<img src="images/entries/b7a22f419d8b99a1cdf1fcbeacf768021b3afe33.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Martin Dobias (Lutra Consulting)](https://github.com/wonder-sk)
### Mogućnost: Osposobljena ortografska kamera
3D prikazi već su imali opciju ortografske kamere umesto perspektivne, ali ona više izdanja nije radila. Sada je upotrebljiva i može biti veoma praktična pri radu sa poprečnim presecima.

<img src="images/entries/9caebdb681257fd8ef96886833d26f278da61ae8.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [David Konarik (Lutra Consulting)](https://github.com/dvdkon)
## Oblaci tačaka
### Mogućnost: Poboljšanja algoritma za izgradnju virtuelnog oblaka tačaka (VPC)
Algoritam za izgradnju VPC-a upozorava kada su ulazi LAS ili LAZ fajlovi, jer se takav VPC ne može potpuno prikazati u QGIS-u bez pretvaranja ulaza u COPC. Dostupna je i opcija **Pretvori ulazne fajlove u COPC format**, koja automatski pretvara sve ulaze, poput LAS/LAZ, u COPC fajlove i čini VPC pogodnim za 2D/3D iscrtavanje u QGIS-u.

Razvoj ove mogućnosti finansirala je [Danska agencija za klimatske podatke](https://www.klimadatastyrelsen.dk/)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Mogućnost: Novi algoritam obrade — poređenje oblaka tačaka (M3C2)
Dostupan je novi algoritam za poređenje dva sloja oblaka tačaka.<br />M3C2 (višerazmerno poređenje oblaka modela) izračunava rastojanja između dva 3D oblaka duž lokalno procenjenih normala površine umesto u fiksnom smeru projekcije. Radi na više razmera radi pouzdane procene orijentacije površine i rastojanja sa predznakom, pa je pogodan za otkrivanje promena na složenim 3D površinama poput stena i obala reka.<br />Napomena: koristi `filters.m3c2` iz PDAL-a i radi samo ako QGIS instalacija uključuje PDAL verziju \>2.10.

<img src="images/entries/d9a6459aac43a28b79857ac0c6a48870abbe1681.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Danska agencija za klimatske podatke](https://www.klimadatastyrelsen.dk/)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting) + PDAL implementacija koju je uradio Hobu Inc.](https://github.com/JanCaha)
### Mogućnost: Izbor nivoa zumiranja za prikaz stvarnih VPC tačaka
U 2D/3D svojstvima stila VPC-a nova padajuća lista kontroliše nivo zumiranja na kome QGIS prelazi sa obuhvata pločica ili preglednog oblaka na tačke povezanih fajlova podataka. Time korisnici preciznije kontrolišu odnos performansi i detalja, uz opcije:
- Kasnije
- Нормално
- Ranije
- Mnogo ranije

<img src="images/entries/a0c145b876b64361435d38986cdf8cef786d7857.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Danska agencija za klimatske podatke](https://www.klimadatastyrelsen.dk/)

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Mogućnost: Podrška za udaljene skupove virtuelnih oblaka tačaka
QGIS sada može učitati virtuelne oblake tačaka sa udaljenog servera. To olakšava distribuciju velikih skupova podataka jer korisnik ne mora unapred preuzeti .vpc fajl — QGIS to radi automatski.

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Mogućnost: Uređivanje virtuelnih oblaka tačaka
Sada je moguće uređivati podatke unutar virtuelnih oblaka tačaka (VPC). VPC i njegovi povezani podaci moraju biti dostupni kao lokalni COPC fajlovi, a ne na udaljenom serveru.

Razvoj ove mogućnosti finansirala je [Danska agencija za klimatske podatke](https://www.klimadatastyrelsen.dk/)

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Mogućnost: Novi algoritam obrade — visina iznad tla
Algoritam „Visina iznad tla” izračunava vertikalno rastojanje svake tačke od procenjene površine tla, što je važno za normalizaciju visinskih podataka na promenljivom terenu. Koristan je za izdvajanje visine zgrada ili procenu visine vegetacije.<br />Izlaz je isti oblak tačaka sa novim atributom "HeightAboveGround", koji sadrži izračunatu visinu. Opciono se Z vrednosti tačaka mogu zameniti izračunatom visinom iznad tla, što je ponekad korisno za 3D prikaz ili dalju obradu.<br />Postoje dve varijante: osnovna procenjuje površinu tla iz nekoliko obližnjih tačaka tla, a druga pravi njihovu triangulaciju i iz nje procenjuje visinu.<br />Ulazni oblak mora imati deo tačaka klasifikovanih kao tlo (classification=2).

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Mogućnost: Novi algoritam obrade — klasifikacija tačaka tla
Ovaj algoritam klasifikuje tačke tla jednostavnim morfološkim filterom (SMRF).<br />SMRF koristi progresivne morfološke operacije za razdvajanje tačaka tla od vegetacije, zgrada i drugih objekata u lidarskim oblacima. Iterativno primenjuje operacije otvaranja sa sve većim prozorima, uz visinski prag, pa je efikasan za generisanje digitalnih modela golog terena.

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Mogućnost: Novi algoritam obrade — filtriranje šuma
Dostupna su dva nova algoritma za filtriranje šuma oblaka tačaka, statističkom metodom ili pomoću poluprečnika.<br />Oni prepoznaju i uklanjaju odstupajuće tačke nastale greškama senzora, višestrukim odrazima ili atmosferskim smetnjama. Analiziraju lokalno susedstvo svake tačke i označavaju one koje znatno odstupaju od okruženja.

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Mogućnost: Novi algoritam obrade — transformacija oblaka tačaka
Algoritam transformacije primenjuje pomeranje, rotaciju i skaliranje radi poravnanja sloja oblaka tačaka bez menjanja njegovog oblika.<br />To se najčešće koristi za ispravljanje sistematskih pomeraja između snimanja pomoću poznatih kontrolnih tačaka ili podudarnosti.

Razvoj ove mogućnosti finansiran je kroz [QGIS 3D za digitalne blizance otvorenog koda (kampanja grupnog finansiranja)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
## Rasporedi za štampu
### Mogućnost: Horizontalno poravnanje anotacija mreže karte rasporeda
Umesto stalnog levog poravnanja anotacija mreže na kartama rasporeda, nova kontrola omogućava izbor poravnanja. To je naročito korisno za višeredne anotacije koje mogu izgledati neprikladno kada su levo poravnate sa leve strane karte.

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Prerada početnog skupa slojeva i sinhronizacije legendi rasporeda
QGIS je uveo režime sinhronizacije slojeva za legende rasporeda za štampu, u skladu sa [QEP 253](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/253).<br />Postojeće polje „Automatski ažuriraj” zamenjeno je razumljivom padajućom listom režima popunjavanja legende, uključujući:
- **Sinhronizuj sa svim slojevima projekta**: odgovara dosadašnjoj automatskoj sinhronizaciji. Novi slojevi odmah se pojavljuju u legendi, a njihove izmene odmah se primenjuju i na legendu.
- **Sinhronizuj sa vidljivim slojevima**: uzima u obzir slojeve vidljive na karti povezanoj sa legendom ili u glavnom stablu projekta ako karta nije povezana. Promene vidljivih slojeva usklađuju sadržaj legende sa tim skupom. Za razliku od opcije „Prikaži samo stavke povezane karte”, ovaj režim uopšte ne razmatra obuhvat karte: uključen i vidljiv sloj pojavljuje se u legendi čak i ako su svi njegovi objekti izvan vidljivog obuhvata. Kao kod sinhronizacije svih slojeva, promene imena i drugih postavki legende u glavnom stablu automatski se prenose u legendu rasporeda.
- **Ručni izbor slojeva**: korisnik ručno kontroliše sav sadržaj legende, bez automatskog usklađivanja uključenih slojeva. Odgovara ranijem ponašanju sa isključenim automatskim ažuriranjem.

Ranija radnja „Ažuriraj sve” zamenjena je funkcijom „Vrati”, koja obnavlja podešavanje legende prema izabranom režimu.<br />Dodata je i globalna postavka na stranici Opcije — Raspored za izbor podrazumevanog režima novih legendi. QGIS podrazumevano koristi sinhronizaciju vidljivih slojeva radi lakšeg rada sa velikim projektima, ali korisnici mogu vratiti ranije ponašanje.

<img src="images/entries/3b47cf11887bdd0717b6cef55fdcb5f7b7ac0c13.gif" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je Danska grupa korisnika QGIS-a

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Vidljivost anotacija mreže definisana podacima i dodatne promenljive izraza mreže
Omogućava kontrolu vidljivosti teksta mreže ZA SVAKU ANOTACIJU, odnosno selektivno skrivanje ili prikaz pojedinačnih anotacija. U izrazu su dostupne promenljive `@grid_axis` i `@grid_number`. Dodate su i nove promenljive koje olakšavaju, na primer, skrivanje prve ili poslednje anotacije mreže:
- @grid_count: ukupan broj vidljivih linija mreže za trenutnu osu.
- @grid_index: indeks linije mreže koja se trenutno crta, počev od 1 za prvu liniju. Indeks se odnosi na trenutnu osu mreže.

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Preoblikovanje okvira stavke karte prema geometriji atlasa
Dodata je funkcija odsecanja okvira koja preoblikuje okvire karata rasporeda prema poligonskoj geometriji trenutnog objekta atlasa. To omogućava prilagodljivo odsecanje i maskiranje, naročito kada je boja pozadine prikaza sastavni deo iscrtavanja, kao kod podloga vektorskih pločica.

<img src="images/entries/6cadd40d1ebfa64b6190c75334df0340c00a4d93.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
### Mogućnost: Potpuno novi tip kružnog dijagrama
Dostupan je novi kružni dijagram među tipovima grafikona u QGIS-u i njegovom dizajneru rasporeda.

<img src="images/entries/ae30dae66281636965dbff50915b96b6ecbabacc.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
### Mogućnost: Grafikoni u rasporedima za štampu
Dodata je nova stavka grafikona rasporeda, koja omogućava iscrtavanje grafikona u rasporedima za štampu i atlasima. Podešava se bogatim skupom svojstava u panelu svojstava i više potpanela.<br />Grafikon pravi vizuelizacije iz serija X i Y vrednosti izvedenih iz izvornog sloja, podešenog u grupi izvora podataka svojstava stavke. Svaka serija definiše se izrazima za X i Y vrednosti i opcionim filterom sloja, uz podešavanje svojstava u potpanelima. Iteriranje kroz sloj može se sortirati, što se uvažava u stubičastim i linijskim grafikonima.

<img src="images/entries/65b7cdfcb7c7595f007a1911e51894e3cfab80dc.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
### Mogućnost: Ograničavanje iscrtavanja pokrivnog sloja atlasa na trenutni objekat
Nova opcija atlasa ograničava iscrtavanje pokrivnog sloja samo na trenutni objekat, dinamički izostavljajući ostale bez složenih izraza sa aktivnim objektom atlasa.

<img src="images/entries/7f1b58c91bf273f63b125dc5fe30327ae18068ed.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
### Mogućnost: Postavljanje obuhvata na sloj iz menija trake alatki stavke karte
Traka alatki karata rasporeda dobila je radnju za brzo usklađivanje obuhvata stavke karte sa obuhvatom prostornog sloja projekta.

<img src="images/entries/e4ba1fa83ed9a5601b434666eb8952eb270b970e" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
### Mogućnost: Nove ručice rotacije stavki rasporeda
Izabrane stavke rasporeda dobile su ručice rotacije radi lakog podešavanja i usavršavanja rasporeda.

<img src="images/entries/eaed49778b763c98749a2d37a9e4654602911616.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Grad Frankfurt – Sekretarijat za urbanizam

Ovu mogućnost je razvio [Mathieu Pellerin](https://opengis.ch)
## Izrazi
### Mogućnost: Geometrijska funkcija „equals”
Dodata je funkcija geometrije `equals(geometry1, geometry2)`, koja proverava jednakost dve geometrije na isti način kao `overlay_equals`.

<img src="images/entries/8bd21615869e1defb47183b43aa131ecb2dbab17.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Mogućnost: Funkcije izraza za rad sa magnetnim modelima
Dostupni su novi izrazi za podatke magnetnih modela, uključujući::
- magnetic_declination: vraća deklinaciju magnetnog polja u tački, u stepenima istočno od severa
- magnetic_inclination: vraća inklinaciju magnetnog polja u tački, u stepenima naniže od horizontale
- magnetic_declination_rate_of_change: vraća godišnju promenu deklinacije magnetnog polja u tački, u stepenima godišnje
- magnetic_inclination_rate_of_change: vraća godišnju promenu inklinacije magnetnog polja u tački, u stepenima godišnje

To je veoma korisno za metapodatke u rasporedima za štampu i

<img src="images/entries/54affd11032e735eee18b4ef94d8f654a8d7acf8.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Funkcije extract_degrees, extract_minutes i extract_seconds
Ove funkcije olakšavaju prilagođavanje prikaza anotacija mreže u stepenima, omogućavajući jednostavno izdvajanje pojedinačnih komponenti decimalne vrednosti stepena radi zasebnog formatiranja, npr. podebljanih stepeni.
- extract_degrees: izdvaja ceo broj stepeni iz decimalne vrednosti. Minuti i sekunde se zanemaruju. Izdvojena vrednost odseca se ka nuli, bez zaokruživanja.
- extract_minutes: izdvaja ceo broj minuta iz decimalne vrednosti stepena. Stepeni i sekunde se zanemaruju. Izdvojena vrednost odseca se ka nuli, bez zaokruživanja, i uvek je pozitivna.
- Издваја децимални број секунди из вредности децималних степени. Компоненте степени и минута се занемарују. Издвојена вредност секунди увек је позитивна.

<img src="images/entries/afca4fe52738eae1b242ae2720e0bbbb97f119fe.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [LINZ](https://www.linz.govt.nz/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Funkcija unaccent zasnovana na PostgreSQL unaccent
Nova metoda unaccent uklanja akcente, odnosno dijakritičke znake iz leksema, npr. `unaccent( "ï" )`.

<img src="images/entries/1d59428a063df21c5d83676b45e83771e56f5aca.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Tudor Barascu](https://github.com/tudorbarascu)
### Mogućnost: Izraz substr_count
Novi izraz `substr_count` omogućava brojanje pojavljivanja podteksta u tekstu.

<img src="images/entries/09cbb9e54d4b4326ced2b4bdcf8c93736960af0a.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Tudor Barascu](https://github.com/tudorbarascu)
### Mogućnost: Funkcije izraza povezane sa vremenskim zonama
Dodate su funkcije za rad sa vremenskim zonama u izrazima:
- `timezone_from_id`: pravi objekat vremenske zone iz tekstualnog identifikatora iz IANA baze vremenskih zona.
- `timezone_id`: vraća tekstualni identifikator objekta vremenske zone prema IANA bazi.
- `get_timezone`: vraća objekat vremenske zone pridružen vrednosti datuma i vremena.
- `convert_timezone`: pretvara objekat datuma i vremena u drugu vremensku zonu.
- `set_timezone`: postavlja vremensku zonu vrednosti datuma i vremena bez menjanja datuma ili vremena. Može se koristiti za zamenu vremenske zone.

<img src="images/entries/67fe7d4aa19caa1698e52c9d27e2dd954b809bb9.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
## Digitalizacija
### Mogućnost: Alatka karte za Bezjeove krive
Dodate su kontrole digitalizacije delova pomoću NURBS krivih kroz režim „poli-Bezje” / „slobodna forma”, koji sidrima i ručicama kontroliše oblik slično grafičkim alatkama.<br />Korisnici mogu kliknuti i prevući da dodaju tačku sa ručicama i vratiti ručice tačke pomoću `alt+click`.

<img src="images/entries/584c6a12ea7a79081fa1fce9f86d9c7d80ecf31c.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su [Grad Frankfurt – Sekretarijat za urbanizam i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
### Mogućnost: Površina i ukupna dužina/obim u plutajućem CAD panelu
Interfejs napredne digitalizacije CAD alatki dobio je nove plutajuće vrednosti površine i ukupne dužine/obima, uz izbor kartezijanskih ili elipsoidnih proračuna. CAD alatke koriste kartezijanske koordinate za digitalizaciju, pa prikazane elipsoidne vrednosti mogu odstupati.

<img src="images/entries/03e5d6b7b5c5ad9449f6abcb73c3dc21706b5ec5.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Danska grupa korisnika QGIS-a](https://qgis.dk/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Alatka za zakošavanje i zaobljavanje poligona
Nova alatka digitalizacije omogućava zakošavanje ili zaobljavanje uglova poligona.

<img src="images/entries/58ace0c2995032999b366d0171a78857e687d3c4.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su [Grad Frankfurt – Sekretarijat za urbanizam i Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Upravljanje podacima
### Mogućnost: Bolja COG podrška za rasterski izvoz
Dijalozi izvoza i čuvanja rastera sada imaju izričite opcije za GeoTIFF optimizovan za oblak i dodatne COG mogućnosti piramida, uz poboljšanja:
- prikaza napretka
- obrade grešaka
- operacija generisanja piramida

Zahteva GDAL \>= 3.13.0

<img src="images/entries/60cec0aa212eb189e7749c242ba1ca49423ca845.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Kopiranje sirovih vrednosti atributa
QGIS sada omogućava prikaz i kopiranje sirovih, odnosno izvornih vrednosti atributa u tabelama i rezultatima identifikacije.<br />Ranije su se vrednosti kopirale samo u prikaznom obliku, određenom lokalnim postavkama, izrazima ili prikaznim vrednostima, poput stranih ključeva.<br />Nova opcija kontekstnog menija „Kopiraj sirovi sadržaj ćelije” kopira doslovne vrednosti iz izvornih podataka u privremenu memoriju.

<img src="images/entries/cbc449f46c49440ac88d7f89a36e490d4d1deb20.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ct. Solothurn

Ovu mogućnost je razvio [signedav](https://github.com/signedav)
### Mogućnost: Komentari u QGIS projektima sačuvanim u PostgreSQL-u
QGIS projekti u PostgreSQL-u sada mogu uključivati komentare sa dodatnim informacijama koje pregledač prikazuje kao objašnjenje.

<img src="images/entries/fa9f5d8b4ba7be7475799d104df2c4e96cc26f71.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Imenovani slojevi kao privremeni izlaz
Korisnik sada može imenovati privremeni izlazni sloj algoritma obrade. Njegova privremenost prepoznaje se po ikoni memorijskog čipa ispred korisnički zadatog imena.

<img src="images/entries/3fec097dc50545f03ab62e3cff5688b719d23916" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je Danska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Promena imena sloja u panelu pri čuvanju privremenog sloja
Pri čuvanju privremenog sloja kao trajnog pod novim imenom fajla, različitim od imena u panelu slojeva, prikazuje se traka poruke. U njoj korisnik može izabrati automatsko menjanje imena u panelu na novo ime sloja.<br />Poruka se prikazuje samo pri čuvanju pod novim imenom i trenutno radi samo za neke tipove fajlova, poput GeoPackage-a, ali ne i shapefile-a.

<img src="images/entries/f4d0c0c524eed26129c8c59c406018085e071220" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je Danska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Predlog imena fajla pri izvozu sloja ili grupe kao definicije sloja
Pri čuvanju sloja ili grupe kao fajla definicije sloja (.qlr) polje imena ranije je ostajalo prazno. QGIS sada predlaže ime sloja ili grupe, radi lakšeg izvoza stilova.

Ovu mogućnost je razvio [pgipper](https://github.com/pgipper)
## Obrasci i vidžeti
### Mogućnost: Pregled obrasca atributa u dijalogu svojstava vektorskog sloja
QGIS sada omogućava pregled obrasca atributa tokom njegovog podešavanja u dijalogu svojstava vektorskog sloja.

<img src="images/entries/c0bb362e1f57600a820c2d185f77993abbd48318.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Bolja ponovna upotreba poslednje vrednosti i kontrola pamćenja
QGIS obrasci atributa sada pružaju bolji rad sa ponovnim korišćenjem poslednjih unetih vrednosti. Ikona pribadače pokazuje da li se vrednost polja pamti i ponovo koristi i omogućava uključivanje te mogućnosti. Dodatna podešavanja obrasca određuju pravila ponovne upotrebe na nivou sesije, podrazumevano uključivanje ili isključivanje i isključivanje pravila za sva polja sloja.

<img src="images/entries/b06e53bc63de8ea4643beb74c69781076b613d07.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je DB Fahrwegdienste GmbH

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Легенда слоја
### Mogućnost: Kontrola automatskog uključivanja slojeva u legende rasporeda
Na kartici legende svojstava vektorskih, rasterskih, mrežnih i slojeva oblaka tačaka dodata je postavka „Automatski uključi u legende rasporeda za štampu”. Podrazumevano je uključena; korisnik je isključuje da izostavi sloj iz legendi.<br />Dodata je i na stranicu legende slojeva mreže i oblaka tačaka, zajedno sa opštom postavkom ugrađenih vidžeta legende.

<img src="images/entries/798344535f33fdaf2047bfbd3070def6d28bb6fb.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Danska grupa korisnika QGIS-a](https://qgis.dk/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Prilagođeni izvori visinskog profila
QGIS sada pruža naprednije interaktivno ponašanje visinskih profila, uključujući menjanje vidljivosti i redosleda slojeva u povezanim prikazima i povezivanje stabla slojeva projekta sa izvorima grafikona profila.<br />To omogućava nova klasa `QgsLayerTreeCustomNode`, za predstavljanje objekata aplikacije koji nisu slojevi i grupe u QGIS stablima slojeva.

<img src="images/entries/8218225f95e403fe8e543f34b0427561371265b6.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://qgis.ch/)

Ovu mogućnost je razvio [Germap](https://github.com/gacarrillor)
## Обрада
### Mogućnost: Izvorni algoritmi orijentacije poligona
Algoritmima obrade dodati su **Usmeri poligone u smeru kazaljke na satu** (`native:forcecw`) i **Usmeri poligone suprotno smeru kazaljke na satu** (`native:forceccw`).<br />Prvi odgovara postojećoj operaciji pravila desne ruke: spoljašnji prsten usmerava u smeru kazaljke, a unutrašnje suprotno.<br />Drugi radi obrnuto: spoljašnji prsten usmerava suprotno smeru kazaljke, a unutrašnje u njenom smeru.

<img src="images/entries/a0c4136c269a5cd474bdc29e15c26831baa8706f.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Mogućnost: Podešavanje komponenti modela u panelu umesto modalnih dijaloga
Sa desne strane dizajnera modela obrade dodat je usidreni panel za uređivanje komponenti bez modalnih dijaloga, po uzoru na panel stilizovanja sloja. To olakšava uređivanje i sprečava da dijalozi blokiraju rad sa drugim delovima QGIS-a. Dijaloge je i dalje moguće otvoriti dvostrukim klikom na stavku.

<img src="images/entries/c6368e5609a680adf719ca6cd1a95739278db0d2.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Canning](https://www.canning.wa.gov.au/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Algoritmi provere mreže
Dodata su dva algoritma korisna za proveru mreža:
- Провери мрежу
- Izdvoji krajnje tačke mreže

**Proveri mrežu**<br />Algoritam analizira vektorski sloj mreže radi pronalaženja grešaka podataka i topologije koje mogu uticati na analizu, poput najkraće putanje. Opcione provere uključuju:
1. Proveru polja smera, koja obezbeđuje da sve vrednosti odgovaraju podešenim vrednostima napred, nazad ili oba smera. Greška se prijavljuje kada vrednost nije null i ne odgovara nijednoj zadatoj vrednosti.
2. Proveru rastojanja između čvorova. Prepoznaje čvorove grafa koji su bliže drugim čvorovima od zadate tolerancije, što često ukazuje na propušteno prijanjanje ili kratke segmente. Ako je uslov prekršen za više čvorova, prijavljuje se samo najbliže kršenje.
3. Proveru rastojanja između čvora i segmenta. Prepoznaje čvorove bliže linijskom segmentu, odnosno grani grafa, od zadate tolerancije, ali bez veze sa njim. Ako uslov narušava više grana, prijavljuje se samo najbliža.

Algoritam daje dva izlazna sloja:
1. Izlaz sa objektima izvornog sloja mreže koji nisu prošli proveru smera.
2. Izlaz sa problematičnim lokacijama čvorova i poljem „error” koje objašnjava grešku. To je linijski sloj čiji objekti povezuju problematični čvor sa čvorom ili segmentom koji nije prošao proveru tolerancije.

**Izdvoji krajnje tačke mreže**<br />Algoritam izdvaja krajnje tačke, odnosno čvorove linijskog sloja mreže. Dostupne su dve definicije krajnjih tačaka:
1. Čvorovi sa samo ulaznim ili samo izlaznim granama: prepoznaju izvorišne ili odredišne čvorove prema smeru toka. Tu tok može početi, samo izlaznim granama, ili prestati, samo ulaznim.
2. Čvorovi povezani sa jednom granom: prepoznaju topološke slepe krajeve ili viseće krajeve bez obzira na smer. Proverava se veza sa samo jednim drugim različitim čvorom.

<img src="images/entries/a26779141bcb3e43adeea67400b4666419f3a17f.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Canning](https://www.canning.wa.gov.au/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Izglađivanje rastera uz očuvanje oblika
Ovo je preneti odgovarajući algoritam Whitebox alatki prema radu Lindsay, John i saradnici (2019): LiDAR DEM Smoothing and the Preservation of Drainage Features.<br />Efikasno uklanja hrapavost površine digitalnog modela visina bez značajne promene oštrih oblika, poput preloma nagiba, obala tokova ili odseka terasa.<br />Zato je bolji od standardnih niskopropusnih filtera, poput proseka, medijane i Gausovog filtera, ili ponovnog uzorkovanja, koji često zamućuju jasne topografske oblike.<br />Algoritam radi u tri koraka:
1. Izračunava 3D normalne vektore površine za svaku ćeliju mreže.
2. Izglađuje polje normala filterom koji daje veću težinu susedima sa sličnim normalama, čuvajući ivice.
3. Iterativno ažurira visine modela da odgovaraju izglađenom polju normala.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Izvorni algoritam Gausovog zamućenja rastera
Omogućava primenu Gausovog zamućenja na rasterski sloj

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Izvorni algoritam ukupne zakrivljenosti iz biblioteke analize terena
Obradi je dodat algoritam ukupne zakrivljenosti. Filter godinama postoji u biblioteci analize terena, ali nije bio dostupan u interfejsu. Sada je dostupan u obradi uz postojeće filtere analize terena.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: NODATA i opcije pravljenja izlaznih rastera u alatkama analize terena
U izvornim rasterskim alatkama analize terena dostupne su opcije izlaznog NODATA i pravljenja rastera: nagib, ekspozicija, senčenje reljefa i indeks neravnosti.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: GDAL algoritam obrade za identifikaciju skupa podataka
Novi algoritam identifikacije podataka omogućava automatsko izdvajanje metapodataka pomoću GDAL-a.<br />Zahteva GDAL \>= 3.13.0 jer koristi nove mogućnosti [gdal dataset identify](https://gdal.org/en/stable/programs/gdal_dataset_identify.html).

<img src="images/entries/76dfc1189b899bedaa208692766fc765ccb76175.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Zadavanje rasterskog formata izlaza algoritma obrade
Omogućava zadavanje izlaznog formata rastera GDAL opcijama, pre svega za nametanje GeoTIFF-a optimizovanog za oblak.<br />Ranije se format određivao ekstenzijom, što ne radi za COG jer i GTiff i COG koriste `.tif/.tiff`. Sada se izričito može zadati `-of COG` za COG izvoz.

Razvoj ove mogućnosti finansirao je [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Prikaz broja objekata koji prolaze kroz model u dizajneru
Dodata je dugo tražena mogućnost prikaza broja objekata koji prolaze kroz model. Broj je pridružen ulaznim i izlaznim vezama algoritama i važi samo za vektorske slojeve. Može se isključiti opcijom „Prikaži broj objekata” u meniju prikaza.<br />Napomena: za prikaz broja objekata model mora biti pokrenut bar jednom.

<img src="images/entries/468164c721e2407abaf86e0629d35377741dc2a6.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je Švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)
### Mogućnost: max-triangle-edge-length u PDAL algoritmu izvoza u raster (TIN)
PDAL algoritam izvoza u raster (TIN) podržava parametar max-triangle-edge-length, za zanemarivanje trouglova čije su ivice duže od zadatog praga.<br />Zahteva PDAL \>= 2.6.0 i wrench \>=1.2.2.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Ažuriran dizajner modela
QGIS dizajner modela značajno je unapređen u prikazu ulaznih i izlaznih vrednosti između čvorova radi smislenijih vizuelnih informacija.<br />Sada su prikazani pojedinačni parametri čvorova, a veze vrednosti alatki i promenljivih povezuju se sa tačnim ulaznim i izlaznim parametrima.<br />Vrednosti su obojene prema tipu podataka, od celih brojeva i teksta do složenih QGIS tipova poput vektorskih i rasterskih slojeva, što olakšava vizuelno praćenje operacija kroz model.

<img src="images/entries/92bf8916e1ddc8d0e44b31f130d2029ac93b438f.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [Géo2France](https://www.geo2france.fr/portal/public/overview)

Ovu mogućnost je razvio [Jonathan Lurie](https://github.com/jonathanlurie)
### Mogućnost: Transformacija Z koordinata u algoritmu reprojekcije sloja
Algoritmu *Reprojektuj sloj* dodat je opcioni logički parametar za transformaciju Z koordinata.

<img src="images/entries/b93161af43e09fc6189680f8f8b323b86555d499.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Algoritam pravljenja GeoTIFF-ova optimizovanih za oblak iz direktorijuma
Novi algoritam za pravljenje GeoTIFF-a optimizovanog za oblak pravi COG fajlove iz ulaznih rastera u zadatoj fascikli, koristeći GDAL za grupno pretvaranje.

<img src="images/entries/7a822b6086fbf156b8f3528499f78a5d83eb7b29.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: SFCGAL algoritam približne medijalne ose
Dodat je algoritam približne medijalne ose zasnovan na novointegrisanom SFCGAL-u.<br />Generiše pojednostavljeni skelet oblika približavanjem njegove medijalne ose. Izlaz su linije koje prate središnju strukturu oblika, dajući tanak i stabilan skup krivih koji zadržava osnovnu topologiju, a zanemaruje šum. Z dimenzija se zanemaruje; za 3D geometriju osa se izračunava iz 2D projekcije.

<img src="images/entries/0804299923000a846f55b0b8fb0b50e19e3893d5.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: Razmera i rezolucija pri izdvajanju WMS-a
Algoritmi izdvajanja rastera sada rade sa WMS-ovima traženim u zadatoj razmeri, čuvajući simboliku i oznake zavisne od razmere u izlaznom rasteru.<br />Poboljšani algoritmi su `Clip raster by extent` i `Clip raster by mask layer`.<br />Novi panel naprednih opcija za WMS slojeve korišćene kao izvori u tim algoritmima nudi:
- **Referentnu razmeru**: razmera u kojoj se WMS raster traži ili iscrtava.
- **Rezoluciju servisa**: rezolucija u DPI-ju kojom server iscrtava WMS raster, podrazumevano 96 dpi.<br />Ovo su omogućile nove klase `QgsProcessingRasterLayerDefinition` i `QgsWmsUtils`.

<img src="images/entries/532bbcaddf65f8d815ecdddd48ed71b067cdb855.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Germap](https://opengis.ch)
### Mogućnost: Izlazni sloj duplikata u algoritmu brisanja dupliranih geometrija
Algoritam „Obriši duplirane geometrije” proširen je tako da prepoznati i obrisani duplikati mogu biti izdvojeni i sačuvani u poseban fajl za dalju analizu.

<img src="images/entries/85ee1e8469a32c107d2bfc08ec468915399689a7.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Mogućnost: Algoritmi filtriranja delova po dužini i površini
Novi algoritmi „Ukloni delove po dužini” i „Ukloni delove po površini” filtriraju delove geometrija vektorskog sloja poređenjem površine ili dužine sa najmanjom veličinom.<br />Kod višedelnih geometrija filtrira se svaki deo posebno. Ako nijedan ne zadovoljava minimum, objekat se izostavlja iz izlaza. Kod jednodelne geometrije objekat se izostavlja ako je geometrija manja od zadate veličine. Atributi se ne menjaju.

<img src="images/entries/a3a539941a16aa0765fd05436e4e7228e3864553.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Opcioni odredišni CRS za algoritam pakovanja slojeva
Omogućava transformaciju slojeva u određeni izlazni CRS ako je zadat.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Pakovanje slojeva — izvoz samo objekata koji presecaju zadati obuhvat
Algoritmu pakovanja slojeva dodat je opcioni parametar `Extent`, za izvoz samo objekata iz svih izabranih slojeva koji presecaju zadati obuhvat. Ako nijedan objekat određenog sloja ne preseca obuhvat, sloj se ipak pravi kao prazan u izlaznom GeoPackage-u.

<img src="images/entries/33644c3a135003c6e8df79e9eda8878004b6ea28" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Germap](https://github.com/gacarrillor)
### Mogućnost: Neograničena veličina radne površine dizajnera modela
Raniji QGIS dizajner modela imao je fiksnu površinu 4000 x 4000, a novi modeli počinjali su u gornjem levom uglu, što je smetalo kada elementi pređu granice. Modelar sada dinamički upravlja oblašću pomeranja radi znatno prijatnijeg rada.

<img src="images/entries/6347778c8c50b9fa330e4985d19b980c2c8b676f.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je region Hauts-de-France

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)
## Opcije aplikacije i projekta
### Mogućnost: Automatsko osvežavanje OAuth2
QGIS sada uključuje mehanizam automatskog osvežavanja OAuth2 veza.<br />Čišćenje keša koje zaustavlja osvežavanje pokreće se periodično i pri uklanjanju sloja iz projekta, radi izbegavanja nepotrebnog beskonačnog osvežavanja nekorišćenih tokena.

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Unapređeno poverenje projektu za ugrađeni kod
QGIS sada uključuje mehanizam poverenja na nivou projekta koji dozvoljava ili zabranjuje izvršavanje ugrađenog Python koda, u skladu sa [QEP-om za pouzdane projekte i fascikle](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-336-trusted-projects-and-folders.md).<br />Obuhvaćeni tipovi koda su:
- makroi;
- funkcije izraza;
- radnje; i
- inicijalizacioni kod obrasca atributa

Korisnici tako mogu precizno dozvoljavati izvršavanje koda po projektu, umesto globalnih postavki ograničenih korisničkim profilom.<br />QGIS pruža dijalog poverenja projektu sa opštim informacijama o dozvoljenim mogućnostima i pregledom koda. Globalne postavke omogućavaju dozvoljavanje ili zabranu izvršavanja na nivou projekta i putanje.

<img src="images/entries/8325ef4b8268626c5af3c9699370dbeb6faedcd4.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Upravljač visinskim profilima
QGIS sada povezuje rad sa visinskim profilima sa novim upravljačem na nivou projekta. Profili sačuvani u projektu mogu se ponovo otvoriti nakon otvaranja projekta, a njihove izmene čuvaju se u projektu.<br />Dostupan je i potpuno funkcionalan dijalog upravljača za prikaz, preimenovanje i uklanjanje visinskih profila projekta.

Razvoj ove mogućnosti finansirao je [Erftverband](https://www.erftverband.eu/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Lokalizacija metapodataka projekta i sloja
QGIS sistemu prevođenja projekata dodata je podrška za prevođenje ključnih vrednosti metapodataka projekta i slojeva. Tako prevod projekta može koristiti odgovarajuće metapodatke u stavkama rasporeda poput oznaka, dekoracijama karte i drugde.<br />*Finansirano kroz tekući napor da QField podrži lokalizovane i prevedene projekte*

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Postavka projekta za HTML GetFeatureInfo režim samo opisnog prozora karte
Nova postavka projekta QGIS Server-a uključuje HTML GetFeatureInfo režim samo opisnog prozora karte.<br />[To omogućava QGIS Server-u korišćenje proširenog WMS parametra](https://docs.qgis.org/3.40/en/docs/server_manual/services/wms.html#with-maptip) `WITH_MAPTIP=HTML_FI_ONLY_MAPTIP` radi vraćanja samo opisnog prozora karte u HTML GetFeatureInfo odgovoru.

<img src="images/entries/5cefab81d09c5bf0e1b757238d74940a2c9d9c55" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Björn Hinkeldey](https://github.com/pathmapper)
## Grafikoni profila
### Mogućnost: Sinhronizacija slojeva visinskog profila sa slojevima projekta
Nova opcija „Sinhronizuj slojeve sa projektom” nalazi se u meniju podešavanja visinskog profila. Podrazumevano je isključena; kada je uključena, slojevi profila uvek tačno odgovaraju strukturi slojeva glavnog prikaza projekta, uključujući grupe i redosled.<br />Grupe se ne mogu praviti u visinskom profilu. Sve promene glavnog stabla projekta odmah se odražavaju na slojeve profila.

Razvoj ove mogućnosti finansirao je [Lutra](https://www.lutraconsulting.co.uk/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
### Mogućnost: Iscrtavanje oblaka tačaka kao neprekidne visinske linije
Grafikoni profila sada omogućavaju prikaz visinskog profila oblaka tačaka kao neprekidne linije umesto pojedinačnih tačaka, slično vektorskim i rasterskim slojevima. Tolerancija se može prilagoditi radi boljih rezultata kada u prikazu ima premalo tačaka, bez triangulacije celog sloja

<img src="images/entries/ab52589956629cc34cb09bef22e63478a65a96bf.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Danska agencija za klimatske podatke](https://www.klimadatastyrelsen.dk/)

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Mogućnost: Odnos razmera rastojanje:visina u meniju profila
Dodat je vidžet za prikaz i zadavanje trenutnog odnosa razmera rastojanja i visine na grafikonima profila. Ako je uključeno zaključavanje, taj odnos se koristi umesto podrazumevanog 1:1 pri zumiranju i navigaciji grafikona.

<img src="images/entries/a4300b20ef89e4ad71f70a114af7438e4eff9cfb" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [Erftverband](https://www.erftverband.eu/)

Ovu mogućnost je razvio [North Road](https://north-road.com/)
## Претраживач
### Mogućnost: Premeštanje više tabela baze u drugu šemu
Omogućava premeštanje više tabela odjednom u zadatu šemu.

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Komentar tabele baze u pregledaču
QGIS pregledač sada omogućava neposredno uređivanje **komentara tabele** za baze koje ga podržavaju.

<img src="images/entries/84b05ee5021e434fc16c6bc60bb1695584de7ecb.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Pravljenje i brisanje prostornog indeksa u meniju Upravljaj pregledača
Dodata je opcija kontekstnog menija za **pravljenje** ili **brisanje** prostornih indeksa kod dobavljača koji to podržavaju.

<img src="images/entries/797d36c2dd01a3e0120c3835d360861033d5b516.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Dobavljači podataka
### Mogućnost: GML kao format objekata za OAPIF
Podešavanje izvora OGC API for Features sada podržava GML izlaze. Korisnik ga može izabrati u padajućoj listi dijaloga „Izmeni WFS vezu” ako ga server nudi kao format objekata.<br />Podržano je više scenarija:
- Izvorima se može pristupati sa dostupnom XML šemom ili bez nje, preko veze rel=describedby. Kao kod WFS-a, šemu može pregledati QGIS jednostavni parser ili GDAL GMLAS, prema izabranom režimu objekata.
- Objekti se mogu preuzimati sa vezom za grupno preuzimanje ili bez nje, preko veze rel=enclosure

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Izbor alternativnog formata umesto GeoJSON-a za OAPIF preuzimanje
Servisi objekata iz OGC API for Features izvora koji uvažavaju parametar `outputFormat` u URI-jima veza treba da podrže dodatne izlazne formate, poput FlatGeoBuf i GeoJSON-a. Korisnici tako biraju druge formate iz podržanih izvora radi boljih performansi, kompatibilnosti ili proširivosti.<br />U dijalogu veze servisa nova padajuća lista bira željeni format. Nova globalna postavka "lastFeatureFormatEncoding" koristi prethodno zadatu vrednost kao podrazumevanu za nove veze.

<img src="images/entries/3f0add13c921416314030ca3f9ff12118dd288b2.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Ažuriranje i brisanje domena polja u GPKG-u
Nove stavke menija omogućavaju ažuriranje i brisanje domena polja GPKG izvora. Zahteva GDAL \>= 3.12

<img src="images/entries/3e5c8b252b192ecd9022ac7a0a638307c46bc52f.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Čuvanje i uvoz QGIS projekata u PostgreSQL preko pregledača
QGIS sada izvorno podržava čuvanje trenutnog projekta u PostgreSQL bazu i uvoz projekata iz fascikle u bazu.<br />Dve nove stavke menija PostgreSQL veza omogućavaju:
- Čuvanje trenutno otvorenog QGIS projekta neposredno u šemu.
- Grupni uvoz projekata u šemu. Imena se proveravaju radi sukoba, a ako ime već postoji, dodaje se automatski rastući sufiks, poput `_1`, `_2` i slično.

<img src="images/entries/b139e1711b8d62c9064db1df0e8bce5b242cea96.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Informacije u svojstvima sloja za PostgreSQL dobavljača
QGIS pruža dodatne informacije u **svojstvima sloja** za PostgreSQL, uključujući:
- Korisnička ovlašćenja za tabelu
- Procenjeni broj redova
- Informacije o prostornim indeksima

<img src="images/entries/37e33067b2665adbfd5202b1825df30a71b1ce37.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Metoda autentifikacije za Planetary Computer
Dostupna je nova metoda za Microsoft Planetary Computer STAC katalog. Planetary Computer zahteva SAS potpisane tokene za pristup većini podataka resursa, što je postojalo u starom STAC dodatku, ali je nedostajalo u osnovnoj implementaciji.<br />Nova metoda ima dva režima:
- Za otvorenu verziju Planetary Computer-a, koja obavlja SAS potpisivanje resursa
- Za Planetary Computer Pro GeoCatalogs, koji pored SAS potpisivanja zahteva i OAuth2 autentifikaciju<br />Metoda se može koristiti sa STAC vezama ili neposredno na pojedinačnim GDAL slojevima ili oblacima tačaka čiji je izvor na Planetary Computer-u. Pri dodavanju sloja iz STAC kataloga ili upravljača izvorima njegovom URI-ju dodaje se `authcfg`, kako bi QGIS koristio to podešavanje za mrežne zahteve. Dodato je i kodiranje i dekodiranje authcfg za slojeve oblaka tačaka.

<img src="images/entries/0ed79ce1c54933c720853f364cdd505ea4292261.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Microsoft

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Mogućnost: Verzionisanje QGIS projekata u PostgreSQL-u
Za QGIS projekte sačuvane u PostgreSQL-u može se uključiti automatsko verzionisanje, radi čuvanja, učitavanja, uređivanja i vraćanja prethodnih kopija. Postupkom uglavnom upravljaju funkcija i okidač u bazi, a nove stavke menija i dijalozi pružaju preciznu kontrolu verzija.

<img src="images/entries/e6362175a8d1662e590efecd2b1e48f62ec79c51.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Čuvanje dostupnih formata veze i podrazumevanog formata slike
Čuva željeni format WMS veze u postavkama.

Omogućava otkrivanje formata koje server zaista nudi i njihovo čuvanje za buduću upotrebu.

<img src="images/entries/9736fdc6bcb34c3bbdf6d85cf3d9eaa567176313.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Mogućnost: Ponovno učitavanje neispravnih slojeva projekta
QGIS Server može zanemarivati neispravne slojeve, ali oni kasnije mogu postati dostupni, na primer kada se oporavi mrežni servis, veb server ili baza.<br />Zato postoji nova opcija `QGIS_SERVER_RETRY_BAD_LAYERS`. Kada je true, server pri svakom zahtevu proverava da li su ti slojevi ponovo dostupni. Dostupan sloj označava se kao ispravan i koristi se.

Razvoj ove mogućnosti finansirao je Stadtwerke München (SWM)

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: GetFeatureInfo za slojeve mreže
QGIS Server sada daje odgovore na zahteve GetFeatureInfo za slojeve mreže.

<img src="images/entries/fd8d94bd934381d9c5670b78bba29159ddcfcf93.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Jorge Gustavo Rocha](https://github.com/jgrocha)
### Mogućnost: Podešavanje korenske URL putanje OAPIF-a
Korenska putanja OAPIF servisa sada je podesiva novom serverskom postavkom<br />QGIS_SERVER_API_WFS3_ROOT_PATH

Podrazumevana vrednost menja se iz „/wfs3” u „/ogcapi”.

Razvoj ove mogućnosti finansirao je [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Mogućnosti programiranja
### Mogućnost: Podrška za area3D u QgsGeometry
Klasa QgsGeometry proširena je sa `area3D`, koja predstavlja trodimenzionalnu površinu geometrije.
- Za Point ili LineString uvek je 0.
- Za Polygon jednaka je 3D površini spoljašnjeg prstena umanjenoj za 3D površine unutrašnjih prstenova.
- Za Polyhedral i TIN jednaka je zbiru 3D površina svih njihovih delova.
- Za GeometryCollection jednaka je zbiru 3D površina svih geometrija.

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: 3D tačke u metodi pointsAreCollinear klase QgsGeometryUtils
Ranija metoda `QgsGeometryUtilsBase::pointsAreCollinear` radila je samo sa 2D tačkama. Sada podržava 2D i 3D tačke i poziva odgovarajuću funkciju `QgsGeometryUtilsBase`. Uvedena je i nova `QgsGeometryUtilsBase::points3DAreCollinear`, koja radi sa 3D tačkama.

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: QgsVectorLayer.as_geopandas()
PyQGIS API sada pruža izvornu metodu pretvaranja QgsVectorLayer objekata u GeoPandas okvire podataka, uključujući atribute. Zahteva biblioteku GeoPandas u QGIS okruženju.

<img src="images/entries/cf6f4588f8da7d899a519e10117847b68fcbe292.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Till Frankenbach](https://github.com/merydian)
### Mogućnost: Pristup 3D alatkama karte iz PyQGIS API-ja
Korisnici sada mogu praviti prilagođene alatke za rad sa 3D prikazom karte pomoću osnovne klase `Qgs3DMapTool`.

Razvoj ove mogućnosti finansirao je [SIGNON Deutschland GmbH](https://signon-group.com/en)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Režim poprečnog preseka 3D prikaza u PyQGIS API-ju
Mogućnost 3D *alatke poprečnog preseka* sada je dostupna u PyQGIS API-ju. Pomoću Python-a i koordinata 3D karte lako se mogu napraviti i primeniti četiri ravni odsecanja 3D prikaza.

Razvoj ove mogućnosti finansirao je [SIGNON Deutschland GmbH](https://signon-group.com/en)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Prerada praćenja zraka i pristup iz PyQGIS API-ja
Duplirana klasa `Ray3D` uklonjena je u korist `QgsRay3D`, kojoj su dodate nedostajuće metode. Dostupnost `Qgs3DMapCanvas::castRay()` u PyQGIS API-ju omogućava Python dodacima praćenje zraka u 3D prikazima karte i upravljanje dobijenim pogocima.

Razvoj ove mogućnosti finansirao je [SIGNON Deutschland GmbH](https://signon-group.com/en)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: TemplatedLineSymbolLayer za rad sa praznim oblastima
QGIS API proširen je radi operacija praznih oblasti u skladu sa [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345).

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Prenošenje algoritma rastojanja do čvorišta u C++
Algoritam obrade rastojanja do čvorišta prenet je iz Python-a u C++.<br />Zamenjuje algoritme rastojanja do najbližeg čvorišta za tačke i linije, jer pruža dva opciona izlaza koja odgovaraju tim algoritmima. Izvorni algoritmi označeni su kao zastareli.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Podrška za biblioteku SFCGAL
QGIS je dobio izvornu podršku za SFCGAL, biblioteku naprednih geometrijskih proračuna, u skladu sa [QEP \#340](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/340).<br />QGIS API dobio je dve osnovne klase:
- QgsSfcgalEngine: pruža QGIS-u SFCGAL C API i dodaje upravljanje memorijom i greškama.
- QgsSfcgalGeometry: čuva referencu na SFCGAL prikaz geometrije radi smanjenja pretvaranja između QGIS-a i SFCGAL-a<br />Razvijeno uz podršku:
- CEA/DAM
- CP4SC/France Relance/European Union
- Stadt Frankfurt am Main
- Oslandia
- OPENGIS.ch

Razvoj ove mogućnosti finansirao je [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Ovu mogućnost je razvio [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server ne iscrtava VRT u WMS zahtevima | [\#64733](https://github.com/qgis/QGIS/issues/64733) | Nije greška: lokalni problem podešavanja okruženja |  |
| QGIS Server zanemaruje zamenu MAP kada je zadat QGIS_PROJECT_FILE | [\#64723](https://github.com/qgis/QGIS/issues/64723) | Neće se ispravljati (nije greška) |  |
| Server: veb aplikacija početne stranice radi samo ako je izgrađena sa podrškom za serverske Python dodatke | [\#64556](https://github.com/qgis/QGIS/issues/64556) | [PR \#64763](https://github.com/qgis/QGIS/pull/64763) | Не |
| Rasterski kalkulator ne uspeva kada je uključeno OpenCL ubrzanje | [\#64574](https://github.com/qgis/QGIS/issues/64574) | [PR \#64779](https://github.com/qgis/QGIS/pull/64779) | Не |
| Iscrtavač sivih tonova jednog kanala treba da pravi 32-bitne vrednosti, ne samo 16-bitne | [\#64560](https://github.com/qgis/QGIS/issues/64560) | Neće se ispravljati (nije greška) |  |
| Curenje memorije dobavljača virtuelnog rastera — memorija se ne oslobađa do zatvaranja QGIS-a | [\#64559](https://github.com/qgis/QGIS/issues/64559) | [PR \#64785](https://github.com/qgis/QGIS/pull/64785) | Treba uraditi |
| \[GDAL\] Tretiranje kanala maske kao običnog alfa kanala | [\#64642](https://github.com/qgis/QGIS/issues/64642) | [PR \#64795](https://github.com/qgis/QGIS/pull/64795) |  |
| Tabela atributa rastera za S-102 ne prikazuje se ispravno | [\#64797](https://github.com/qgis/QGIS/issues/64797) | [PR \#64811](https://github.com/qgis/QGIS/pull/64811) | Treba uraditi |
| Svojstva sloja simbola strelice definisana podacima ne koriste podrazumevane vrednosti za NULL |  | [PR \#64680](https://github.com/qgis/QGIS/pull/64680), [PR \#64828](https://github.com/qgis/QGIS/pull/64828) |  |
| „Ponovo koristi poslednju unetu vrednost” ne primenjuje se pri upotrebi PyQGIS-a | [\#64655](https://github.com/qgis/QGIS/issues/64655) | Neće se ispravljati (nije greška) |  |
| SpatiaLite dobavljač vraća pogrešnu šemu pogleda, keširajući kolone spojenih tabela umesto definicije pogleda | [\#64742](https://github.com/qgis/QGIS/issues/64742) | [PR \#64902](https://github.com/qgis/QGIS/pull/64902) | Treba uraditi |
| Ažurirani prikaz karte daje nedosledne minimalne/maksimalne vrednosti i opsege boja za lokalni raster u odnosu na isti raster u Postgres-u | [\#64917](https://github.com/qgis/QGIS/issues/64917) | [PR \#64953](https://github.com/qgis/QGIS/pull/64953) | [PR \#64998](https://github.com/qgis/QGIS/pull/64998) |
| Kanali se prazne nakon neuspešnog pravljenja tabele atributa, izazivajući probleme iscrtavanja i padove | [\#65040](https://github.com/qgis/QGIS/issues/65040) | [PR \#65052](https://github.com/qgis/QGIS/pull/65052) |  |
| \[OGR\]\[GPKG\] Ispravka pogrešnog broja redova uz atributski filter | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#65097](https://github.com/qgis/QGIS/pull/65097) | Не |
| \[OGR\] Dodavanje OGR_L_GetAttributeFilter | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#14005](https://github.com/OSGeo/gdal/pull/14005) | Није доступно |
| Prikaz GDAL rastera sa skalom i pomerajem kanala uvodi veoma velike histograme u raster | [\#59461](https://github.com/qgis/QGIS/issues/59461) | [PR \#63294](https://github.com/qgis/QGIS/pull/63294) |  |
| Iscrtavanje PostGIS rastera zanemaruje postavku providne vrednosti NoData | [\#63171](https://github.com/qgis/QGIS/issues/63171) | [PR \#63258](https://github.com/qgis/QGIS/pull/63258) | Да |
| Dodavanje dodatnih QStringLiteral unosa u SQLite alatke | [\#50553](https://github.com/qgis/QGIS/issues/50553) | [PR \#63105](https://github.com/qgis/QGIS/pull/63105) |  |
| Iscrtavači sa gradacijom „Fiksni interval” i „Lepi prelomi” ne rade kada polje sadrži samo istu vrednost | [\#63277](https://github.com/qgis/QGIS/issues/63277) | [PR \#63298](https://github.com/qgis/QGIS/pull/63298) |  |
| Alatka identifikacije objekata zanemaruje providnu vrednost NoData u PostGIS rasterima | [\#63133](https://github.com/qgis/QGIS/issues/63133) | [PR \#63321](https://github.com/qgis/QGIS/pull/63321) |  |
| Upozorenje pri pokušaju menjanja sloja samo za čitanje kalkulatorom polja | [\#63111](https://github.com/qgis/QGIS/issues/63111) | [PR \#63337](https://github.com/qgis/QGIS/pull/63337) |  |
| QGIS Server ne navodi jedan sloj u WMS GetCapabilities kada se koristi transformacija geodetskog datuma | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Nije moguće ponoviti problem (ponovo) |  |
| QGIS Server: izuzetak nevažećih slojeva kada više projekata koristi isti WMS sloj | [\#62608](https://github.com/qgis/QGIS/issues/62608) | Nije moguće reprodukovati |  |
| Podešavanje odsecanja minimalnog/maksimalnog kumulativnog broja za rastere u panelu stilizovanja | [\#63075](https://github.com/qgis/QGIS/issues/63075) | Nije moguće ponoviti problem (povratne informacije) |  |
| Osvežavanje sloja u intervalima nema efekta nakon učitavanja projekta | [\#63007](https://github.com/qgis/QGIS/issues/63007) | [PR \#63389](https://github.com/qgis/QGIS/pull/63389) |  |
| Pregledač ne prikazuje CurvePolygon u LTR ni najnovijoj verziji |  | [PR \#63404](https://github.com/qgis/QGIS/pull/63404) |  |
| Kopiranje jedne kategorije stila i grupno nalepljivanje na više slojeva uklanja postavke ostalih kategorija | [\#63167](https://github.com/qgis/QGIS/issues/63167) | [PR \#63408](https://github.com/qgis/QGIS/pull/63408) |  |
| Vidžet veze vrednosti pravi previše poziva ka PostGIS bazi | [\#63410](https://github.com/qgis/QGIS/issues/63410) | [PR \#63418](https://github.com/qgis/QGIS/pull/63418) |  |
| Dodavanje vektorskog sloja iz mrežnog fajla dovodi do mnogo serverskih poziva za iste podatke | [\#63407](https://github.com/qgis/QGIS/issues/63407) | Nije moguće ponoviti problem (povratne informacije) |  |
| Greška SLD izvoza oznaka zasnovanih na izrazima | [\#63402](https://github.com/qgis/QGIS/issues/63402) | [PR \#63419](https://github.com/qgis/QGIS/pull/63419) |  |
| Selektivno nalepljivanje stila ne menja postavku automatskog umetanja u elemente legende rasporeda za rasterske slojeve | [\#63346](https://github.com/qgis/QGIS/issues/63346) | [PR \#63430](https://github.com/qgis/QGIS/pull/63430) |  |
| Veza vrednosti sa current_value() ne ažurira se pri promenama van obrasca atributa | [\#63448](https://github.com/qgis/QGIS/issues/63448) | [PR \#63468](https://github.com/qgis/QGIS/pull/63468) |  |
| @current_feature naspram @feature | [\#63488](https://github.com/qgis/QGIS/issues/63488) | Nije greška koda (možda dokumentacije) |  |
| Qgis Desktop ne uvažava redosled slojeva iz GetCapabilities spoljnog WMS-a | [\#62918](https://github.com/qgis/QGIS/issues/62918) | [PR \#63492](https://github.com/qgis/QGIS/pull/63492) |  |
| „Filter podskupa” iz dijaloga „Izvrši SQL” ne primenjuje se | [\#62542](https://github.com/qgis/QGIS/issues/62542) | [PR \#63605](https://github.com/qgis/QGIS/pull/63605) |  |
| SQL uređivač omogućava opozivanje nakon čišćenja | [dopisna rasprava](https://lists.osgeo.org/pipermail/qgis-developer/2025-October/067839.html) | [PR \#63621](https://github.com/qgis/QGIS/pull/63621) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS/GDAL sakupljanje otpada izaziva segmentacionu grešku | [\#58724](https://github.com/qgis/QGIS/issues/58724) | [PR \#64766](https://github.com/qgis/QGIS/pull/64766) | Не |
| NetCDF sa EPSG:3416 pogrešno je poravnat u najnovijem QGIS LTR-u | [\#64873](https://github.com/qgis/QGIS/issues/64873) | [PR \#13886](https://github.com/OSGeo/gdal/pull/13886) | Није доступно |
| Greška u QgsVectorFileWriter pri zadavanju imena FID polja | [\#63320](https://github.com/qgis/QGIS/issues/63320) | [PR \#64878](https://github.com/qgis/QGIS/pull/64878) | [PR \#64903](https://github.com/qgis/QGIS/pull/64903) |
| QgsVectorFileWriter: ispravka zapisivanja NurbsCurve u OGR pretvaranjem u LineString | Neprijavljeno | [PR \#64906](https://github.com/qgis/QGIS/pull/64906) | Није доступно |
| Problem izgradnje na NixOS-u | [\#64937](https://github.com/qgis/QGIS/issues/64937) | Неважеће |  |
| Float16 rasteri ne iscrtavaju se ispravno | [\#64923](https://github.com/qgis/QGIS/issues/64923) | [PR \#64990](https://github.com/qgis/QGIS/pull/64990) | [PR \#65024](https://github.com/qgis/QGIS/pull/65024) |
| Izgradnja grane master u pkgsrc; uglavnom dobro! | [dopisna rasprava](https://lists.osgeo.org/pipermail/qgis-developer/2026-February/068072.html) | Nije greška |  |
| Rasteri sa GCP tačkama i pregledima ne iscrtavaju se ispravno pri udaljavanju | [\#65011](https://github.com/qgis/QGIS/issues/65011) | [PR \#13968](https://github.com/OSGeo/gdal/pull/13968) | Није доступно |
| Ogromna regresija performansi VRT-ova u verzijama \> 3.40.6 | [\#63293](https://github.com/qgis/QGIS/issues/63293) | [PR \#13116](https://github.com/OSGeo/gdal/pull/13116) | Nije primenljivo (GDAL ispravka) |
| Problem čitanja shapefile-a | [\#63787](https://github.com/qgis/QGIS/issues/63787) | [PR \#4599](https://github.com/OSGeo/PROJ/pull/4599) | Nije primenljivo (PROJ ispravka) |
| Problem povezan sa USE_PRECOMPILED_HEADERS | [dopisna rasprava](https://lists.osgeo.org/pipermail/qgis-developer/2025-November/067871.html) | [PR \#63794](https://github.com/qgis/QGIS/pull/63794) | [PR \#63811](https://github.com/qgis/QGIS/pull/63811) |
| Pad pri pokušaju otvaranja shapefile-a | [\#63826](https://github.com/qgis/QGIS/issues/63826) | [PR \#13350](https://github.com/OSGeo/gdal/pull/13350) | Nije primenljivo (GDAL ispravka) |
| Zamena svih preostalih upotreba connect(,SIGNAL,,SLOT) u src/ | Neprijavljeno | [PR \#63832](https://github.com/qgis/QGIS/pull/63832) | Није доступно |
| Pad sa neispravnim WMS/WMTS izvorom | [\#62372](https://github.com/qgis/QGIS/issues/62372) | [PR \#63833](https://github.com/qgis/QGIS/pull/63833) | [PR \#64016](https://github.com/qgis/QGIS/pull/64016) |
| JSON kolona GeoPackage-a ne čita se ispravno | [\#62377](https://github.com/qgis/QGIS/issues/62377) | Više nije moguće ponoviti problem / verovatno ispravljeno |  |
| Ispravka upozorenja izgradnje na Fedora-i | Neprijavljeno | [PR \#63910](https://github.com/qgis/QGIS/pull/63910) | Није доступно |
| Ispravka cppcheck upozorenja missingOverride i functionConst | Neprijavljeno | [PR \#63913](https://github.com/qgis/QGIS/pull/63913) | Није доступно |
| \[CI\] Prenošenje OGC testova na ubuntu:25.10 Qt6 | Neprijavljeno | [PR \#64135](https://github.com/qgis/QGIS/pull/64135) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| pyqt5_to_pyqt6.py: neke poznate nekompatibilnosti ne dovode do izlaznog koda greške | [\#62559](https://github.com/qgis/QGIS/issues/62559) | [PR \#63526](https://github.com/qgis/QGIS/pull/63526) | Не |
| \[PyQt5_to_PyQt6\] Ispravka svih uvoza iz Qt modula | Neprijavljeno | [PR \#63565](https://github.com/qgis/QGIS/pull/63565) |  |
| QgsLayoutExporter.exportToPdf() nema isti tip povratne vrednosti kada se prosledi iterator i kada se ne prosledi | [\#62501](https://github.com/qgis/QGIS/issues/62501) | Neće se ispravljati? |  |
| Neispravne teme u geoprostornom PDF-u | [\#62014](https://github.com/qgis/QGIS/issues/62014) | [PR \#63580](https://github.com/qgis/QGIS/pull/63580) | Treba uraditi |
| pyqt5_to_pyqt6.py pravi neispravnu sintaksu uvoza | [\#64185](https://github.com/qgis/QGIS/issues/64185) | [PR \#64926](https://github.com/qgis/QGIS/pull/64926) | [PR \#64941](https://github.com/qgis/QGIS/pull/64941) |
| pyqt5_to_pyqt6.py ne prepoznaje "from PyQt5 import QtWidgets" i slično | [\#63711](https://github.com/qgis/QGIS/issues/63711) | [PR \#64930](https://github.com/qgis/QGIS/pull/64930) | [PR \#64939](https://github.com/qgis/QGIS/pull/64939) |
| Funkcija „Uloga sesije” ne primenjuje se na učitane slojeve | [\#62930](https://github.com/qgis/QGIS/issues/62930) | Već ispravljeno |  |
| Postavljanje uloge sesije ne radi pri pravljenju tabela i šeme | [\#63866](https://github.com/qgis/QGIS/issues/63866) | Nije moguće ponoviti |  |
| Izvoz rasporeda u GeoPDF: pogrešan redosled slojeva kada je zadata „PDF grupa” | [\#63475](https://github.com/qgis/QGIS/issues/63475) | [PR \#64983](https://github.com/qgis/QGIS/pull/64983) | Treba uraditi |
| pyqt5_to_pyqt6.py: neki predlozi upućuju na pogrešnu klasu | [\#64462](https://github.com/qgis/QGIS/issues/64462) | [PR \#64989](https://github.com/qgis/QGIS/pull/64989) | Treba uraditi |
| \[GeoPdfExport\] Sprečavanje uticaja teme karte na stavke koje joj ne pripadaju | Prijavljeno neposredno, bez prijave problema | [PR \#65008](https://github.com/qgis/QGIS/pull/65008) | [PR \#65108](https://github.com/qgis/QGIS/pull/65108) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Denis Rouzaud (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Tabela atributa nametnuto je usidriva i nemodalna — više padova | [\#62416](https://github.com/qgis/QGIS/issues/62416) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) |
| \- | \- | [PR \#65055](https://github.com/qgis/QGIS/pull/65055) | ? |
| Kod složenih stranih ključeva svi vidžeti su podrazumevano podešeni | [\#32048](https://github.com/qgis/QGIS/issues/32048) | [PR \#65059](https://github.com/qgis/QGIS/pull/65059) | не |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud (OPENGIS)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Germán Carrillo (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Funkcije projekta u uređivaču: čuvanje zapravo ne čuva...? | [\#62752](https://github.com/qgis/QGIS/issues/62752) | [PR \#63425](https://github.com/qgis/QGIS/pull/63425) |  |
| Svojstva dijagrama povezana sa promenljivama i izrazima ne čuvaju se | [\#62936](https://github.com/qgis/QGIS/issues/62936) | [PR \#63479](https://github.com/qgis/QGIS/pull/63479) |  |
| Pad panela stilizovanja pri zatvaranju projekta ako je otvoren pomoćnik svojstava definisanih podacima | Neprijavljeno | [PR \#63549](https://github.com/qgis/QGIS/pull/63549) |  |
| QGIS se ruši pri otvaranju rasporeda za štampu | [\#64218](https://github.com/qgis/QGIS/issues/64218) | [PR \#64813](https://github.com/qgis/QGIS/pull/64813) | Није доступно |
| Ispravka inicijalizacije prilagođenog čvora za prilagođene visinske profile | [\#65058](https://github.com/qgis/QGIS/issues/65058) | [PR \#64762](https://github.com/qgis/QGIS/pull/64762) | Није доступно |
| Dijagrami: histogrami sa samo negativnim vrednostima ne iscrtavaju se | [\#63980](https://github.com/qgis/QGIS/issues/63980) | [PR \#64992](https://github.com/qgis/QGIS/pull/64992) | [PR \#65211](https://github.com/qgis/QGIS/pull/65211) |
| Obrazac atributa nije isti kada se pozove iz interfejsa i iz PyQGIS-a | [\#65010](https://github.com/qgis/QGIS/issues/65010) | Nije greška |  |
| Slojevi dodati .qlr fajlom ne mogu se dodati otvorenom prikazu visinskog profila | [\#58533](https://github.com/qgis/QGIS/issues/58533) | Već ispravljeno |  |
| Naslov grupe ne ažurira se u .qgs | [\#65085](https://github.com/qgis/QGIS/issues/65085) | Nevažeća prijava greške, problem povezan sa dodatkom |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Till Frankenbach (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Prelazak tabulatorom na početak prilagođeno formatiranog polja datuma/vremena u obrascu atributa ne radi | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |
| Upravljač dodacima prikazuje pregled izmena trenutne verzije čak i za dodatke koji se mogu nadograditi | [\#64792](https://github.com/qgis/QGIS/issues/64792) | biće utvrđeno |  |
| QGIS ne traži podrazumevani stil WMS sloja kada je u grupi/kontejneru | [\#63754](https://github.com/qgis/QGIS/issues/63754) | [PR \#65081](https://github.com/qgis/QGIS/pull/65081) |  |
| Više problema sa vremenskim WMS-om: prikazuje se samo jedna slika vremenskim kontrolerom — I | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64925](https://github.com/qgis/QGIS/pull/64925) |  |
| Više problema sa vremenskim WMS-om: prikazuje se samo jedna slika vremenskim kontrolerom — II | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64863](https://github.com/qgis/QGIS/pull/64863) |  |
| \[mvt\] WMS rasterski izvori ne rade | [\#61040](https://github.com/qgis/QGIS/issues/61040) | [PR \#65087](https://github.com/qgis/QGIS/pull/65087) |  |
| Dodavanje jediničnih testova funkcije unzip u instalater Python dodataka | Zatraženo u [PR \#65051](https://github.com/qgis/QGIS/pull/65051) | [PR \#65119](https://github.com/qgis/QGIS/pull/65119) |  |
| Ispravka izbora resourceURL za vremenske mogućnosti WMTS-T slojeva | [\#54043](https://github.com/qgis/QGIS/issues/54043) | [PR \#65190](https://github.com/qgis/QGIS/pull/65190) |  |
| Postavljanje izabranog odeljka na prvi pri fokusiranju QgsDateTimeEdit | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Till Frankenbach (OPENGIS)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis (LutraConsulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Funkcija „Identify” u izvedenoj klasi QgsMapToolIdentify izaziva pad | [\#61372](https://github.com/qgis/QGIS/issues/61372) |  |  |
| VPC virtuelni oblak tačaka — oblak se ne prikazuje ili se prikazuje veoma kasno u 2D prikazu | [\#59793](https://github.com/qgis/QGIS/issues/59793) |  |  |
| Curl SSL greška | [\#33](https://github.com/PDAL/wrench/issues/33) |  |  |
| VPC virtuelni oblak tačaka — greška pri pravljenju VPC-a iz HTTPS/URI izvora | [\#59802](https://github.com/qgis/QGIS/issues/59802) | [PR \#66](https://github.com/PDAL/wrench/pull/66) |  |
| LAS/LAZ fajl bez CRS-a ne učitava se | [\#50438](https://github.com/qgis/QGIS/issues/50438) |  |  |
| PDAL sprečava otvaranje LAS/LAZ 1.4 ako je global_encoding postavljen na 1 | [\#51862](https://github.com/qgis/QGIS/issues/51862) |  |  |
| Ispravka prečica 3D prikaza | Neprijavljeno | [PR \#63523](https://github.com/qgis/QGIS/pull/63523) |  |
| Ispravka zumiranja desnim dugmetom miša u 3D prikazima | Neprijavljeno | [PR \#63537](https://github.com/qgis/QGIS/pull/63537) |  |
| Ispravka 3D tačkastih svetala | Neprijavljeno | [PR \#63525](https://github.com/qgis/QGIS/pull/63525) |  |
| 3D prikaz karte ne ažurira se pri promeni filtera sloja | [\#62925](https://github.com/qgis/QGIS/issues/62925) | [PR \#63477](https://github.com/qgis/QGIS/pull/63477) | [PR \#63511](https://github.com/qgis/QGIS/pull/63511) |
| Ispravka 2D iscrtavanja udaljenih COPC fajlova u virtuelnim oblacima tačaka | [komentar](https://github.com/qgis/QGIS/issues/59793#issuecomment-3351352812) | [PR \#63471](https://github.com/qgis/QGIS/pull/63471) |  |
| 3D Tiles u 3D prikazu: učitavanje dve pločice | [\#63340](https://github.com/qgis/QGIS/issues/63340) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Verzija 3.44.1 zastaje nakon izvoza 256 slika 3D animacije | [\#62959](https://github.com/qgis/QGIS/issues/62959) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Ažuriranje untwine na 1.5.1 |  | [PR \#63543](https://github.com/qgis/QGIS/pull/63543) |  |
| Ažuriranje pdal_wrench na izvornu verziju 1.2.2 |  | [PR \#63544](https://github.com/qgis/QGIS/pull/63544) |  |
| Ažuriranje MDAL-a na izvornu verziju 1.3.2 |  | [PR \#63546](https://github.com/qgis/QGIS/pull/63546) |  |
| \[3D\] Sprečavanje vezivanja temena za stvarnu vrednost bez podataka | Neprijavljeno | [PR \#64845](https://github.com/qgis/QGIS/pull/64845) |  |
| Oštećenje podataka pri korišćenju „Podeli objekte” nad LineStringZ u GeoJSON-u | [\#63581](https://github.com/qgis/QGIS/issues/63581) | [PR \#64986](https://github.com/qgis/QGIS/pull/64986) | На чекању |
| Promena stilizovanja VPC sloja vraća prethodni stil na početno stanje | [\#59419](https://github.com/qgis/QGIS/issues/59419) | [PR \#64988](https://github.com/qgis/QGIS/pull/64988) | [PR \#65020](https://github.com/qgis/QGIS/pull/65020) |
| Ispravka sip_include.sh nakon uklanjanja PyQt5 | Neprijavljeno | [PR \#64974](https://github.com/qgis/QGIS/pull/64974) | Није доступно |
| Vidžet obuhvata treba da zadrži punu preciznost izabranog obuhvata | Neprijavljeno | [PR \#64919](https://github.com/qgis/QGIS/pull/64919) |  |
| Ispravka beskonačnog generisanja nivoa terena | Neprijavljeno | [PR \#64875](https://github.com/qgis/QGIS/pull/64875) |  |
| Uvek proveravati pokazivač inicijalizovan u inicijalizatoru if uslova | Neprijavljeno | [PR \#64871](https://github.com/qgis/QGIS/pull/64871) |  |
| Nema kartice „Upravljač stilovima” za oblake tačaka u panelu stilizovanja sloja | [\#64789](https://github.com/qgis/QGIS/issues/64789) | [PR \#64868](https://github.com/qgis/QGIS/pull/64868) |  |
| Sređivanje uključivanja u kodu oblaka tačaka i 3D-a | Neprijavljeno | [PR \#64820](https://github.com/qgis/QGIS/pull/64820) |  |
| Uklanjanje koda za Qt verzije \< 6.6 | Neprijavljeno | [PR \#64809](https://github.com/qgis/QGIS/pull/64809) |  |
| Instalater dodataka može ostaviti dodatak neispravnim posle neuspešne nadogradnje | [\#64790](https://github.com/qgis/QGIS/issues/64790) | [PR \#64807](https://github.com/qgis/QGIS/pull/64807) | Treba uraditi |
| Izbegavanje uvoza QtConcurrent za ceo modul | Neprijavljeno | [PR \#64775](https://github.com/qgis/QGIS/pull/64775) |  |
| Sprečavanje pada kada se ukloni sloj za uređivanje na mestu | Neprijavljeno | [PR \#65107](https://github.com/qgis/QGIS/pull/65107) | Topo |
| 3D prikaz karte ruši QGIS kada projekat koristi UTM projekciju | [\#41171](https://github.com/qgis/QGIS/issues/41171) | Više nije moguće ponoviti problem |  |
| Jednostavne linije pogrešno se iscrtavaju u 3D | [\#51286](https://github.com/qgis/QGIS/issues/51286) | Više nije moguće ponoviti problem |  |
| Pojedini objekti ne iscrtavaju se u 3D prikazu pri korišćenju iscrtavača zasnovanog na pravilima | [\#47581](https://github.com/qgis/QGIS/issues/47581) | Već ispravljeno |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxis: ispravka vidljivosti oznaka osa u Qt6 | Neprijavljeno | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| qgs3daxis: ispravka izbora kocke u Qt6 pri kliku na oznaku | Neprijavljeno | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| \[3D\] Ispravka OBJ izvoza terena | Neprijavljeno | [PR \#63173](https://github.com/qgis/QGIS/pull/63173) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| PDAL obrada nije dostupna ako je QGIS izgrađen bez PDAL podrške | [\#63106](https://github.com/qgis/QGIS/issues/63106) | [PR \#63181](https://github.com/qgis/QGIS/pull/63181) |  |
| Georeferencer: prozor postavki transformacije je previsok i nestaje pri pokušaju promene veličine | [\#63157](https://github.com/qgis/QGIS/issues/63157) | [PR \#63192](https://github.com/qgis/QGIS/pull/63192) |  |
| Prozor vektorskog sloja „Svojstva sloja -> Legenda” je previsok i nestaje pri promeni veličine | [\#63159](https://github.com/qgis/QGIS/issues/63159) | [PR \#63204](https://github.com/qgis/QGIS/pull/63204) | [PR \#63290](https://github.com/qgis/QGIS/pull/63290) |
| Nejasna poruka o nekompatibilnim dodacima u upravljaču dodacima | [\#62606](https://github.com/qgis/QGIS/issues/62606) | [PR \#63205](https://github.com/qgis/QGIS/pull/63205) |  |
| Algoritam ExecuteSQL ne dozvoljava ulazne slojeve bez geometrije | [\#63218](https://github.com/qgis/QGIS/issues/63218) | [PR \#63229](https://github.com/qgis/QGIS/pull/63229) | [PR \#63237](https://github.com/qgis/QGIS/pull/63237) |
| Alatka za uvoz geografski označenih fotografija ne čita HEIC EXIF podatke | [\#60853](https://github.com/qgis/QGIS/issues/60853) |  |  |
| Pretvaranje tačkaste geometrije objekta u QgsPointXY ruši Qgis 3.40 | [\#60963](https://github.com/qgis/QGIS/issues/60963) |  |  |
| QGIS iscrtava jednokanalnu sliku sa paletom i maskom važećih podataka kao višekanalnu | [\#61283](https://github.com/qgis/QGIS/issues/61283) | [PR \#63254](https://github.com/qgis/QGIS/pull/63254) | [PR \#63363](https://github.com/qgis/QGIS/pull/63363) |
| Nema obaveštenja pri uključivanju GRASS GIS dobavljača obrade bez instaliranog GRASS-a | [\#61672](https://github.com/qgis/QGIS/issues/61672) | [PR \#63303](https://github.com/qgis/QGIS/pull/63303) |  |
| Ispravka obrade slojeva popločanih scena i vektorskih pločica | Neprijavljeno | [PR \#63323](https://github.com/qgis/QGIS/pull/63323) | [PR \#63343](https://github.com/qgis/QGIS/pull/63343) |
| Parametar „Izlazna fascikla” obrade deluje nepouzdano sa podrazumevanom vrednošću | [\#61965](https://github.com/qgis/QGIS/issues/61965) | [PR \#63328](https://github.com/qgis/QGIS/pull/63328) | [PR \#63396](https://github.com/qgis/QGIS/pull/63396) |
| Nema imena sloja u kontekstnom meniju „nametni prema izabranim geometrijama” pri preklapanju vektorskih objekata | [\#50049](https://github.com/qgis/QGIS/issues/50049) | [PR \#63342](https://github.com/qgis/QGIS/pull/63342) |  |
| Privremeni slojevi nevidljivi su u prikazu karte u QGIS 3.28+ | [\#52149](https://github.com/qgis/QGIS/issues/52149) |  |  |
| QGIS interfejs ne prikazuje IAU kodove prisutne u PROJ.db | [\#54514](https://github.com/qgis/QGIS/issues/54514) |  |  |
| Bolja kontrola opsega radnje „Pokreni sipify” | [\#62313](https://github.com/qgis/QGIS/issues/62313) | [PR \#63403](https://github.com/qgis/QGIS/pull/63403) |  |
| Lista „Skorašnji fontovi” uvek je prazna | [\#52169](https://github.com/qgis/QGIS/issues/52169) | [PR \#63423](https://github.com/qgis/QGIS/pull/63423) | [PR \#63485](https://github.com/qgis/QGIS/pull/63485) |
| Kopiranje i nalepljivanje stavke postavki oznaka pretvara je u stavku tekstualnog formata | [\#40217](https://github.com/qgis/QGIS/issues/40217) | [PR \#63440](https://github.com/qgis/QGIS/pull/63440) | [PR \#63490](https://github.com/qgis/QGIS/pull/63490) |
| Panel postavki projekta — dugmad dijaloga nisu dostupna pri velikim fontovima | [\#58290](https://github.com/qgis/QGIS/issues/58290) |  |  |
| Padajuća lista kodiranja izvora podataka ne prikazuje se u svojstvima sloja razgraničenog teksta | [\#55443](https://github.com/qgis/QGIS/issues/55443) | [PR \#63478](https://github.com/qgis/QGIS/pull/63478) | [PR \#63552](https://github.com/qgis/QGIS/pull/63552) |
| Dodavanje opcije izbora omiljenih alatki u meniju obrade | [\#56806](https://github.com/qgis/QGIS/issues/56806) |  |  |
| Opozivanje i ponavljanje u panelu stilizovanja ne osvežava kartu posle promene oznaka | [\#60250](https://github.com/qgis/QGIS/issues/60250) | [PR \#63493](https://github.com/qgis/QGIS/pull/63493) | [PR \#63506](https://github.com/qgis/QGIS/pull/63506) |
| Provera geometrije (ugla) ne proverava jedinstvenost identifikatora objekta | [\#61398](https://github.com/qgis/QGIS/issues/61398) | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| Izgradnja master-a (63a8d7b) ne uspeva uz "call of overloaded (... QByteArray ...) is ambiguous" | [\#63560](https://github.com/qgis/QGIS/issues/63560) | [PR \#63574](https://github.com/qgis/QGIS/pull/63574) | [PR \#63606](https://github.com/qgis/QGIS/pull/63606) |
| Opcioni izlaz grešaka praznina zapravo nije opcioni | [\#63614](https://github.com/qgis/QGIS/issues/63614) | [PR \#63616](https://github.com/qgis/QGIS/pull/63616) |  |
| Ispravka pada i pogrešnog redosleda koordinata u vidžetu WCS izvora | Neprijavljeno | [PR \#63615](https://github.com/qgis/QGIS/pull/63615) | [PR \#63632](https://github.com/qgis/QGIS/pull/63632) |
| Ispravka više problema algoritama provere geometrije | Neprijavljeno | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| WCS zahtev ne uspeva zbog pogrešnog BBox-a uz obuhvat prikaza karte ili crtanje na karti | [\#62528](https://github.com/qgis/QGIS/issues/62528) | [PR \#63542](https://github.com/qgis/QGIS/pull/63542) | Treba uraditi |
| WCS prostorni obuhvat koristi pogrešnu projekciju | [\#50432](https://github.com/qgis/QGIS/issues/50432) |  |  |
| Tekstualne agregatne funkcije ne razlikuju NULL i prazan tekst | [\#35433](https://github.com/qgis/QGIS/issues/35433) | [PR \#63324](https://github.com/qgis/QGIS/pull/63324) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
## Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Ispravka izostanka zumiranja na veoma mali obuhvat linijskog objekta | Neprijavljeno | [PR \#65215](https://github.com/qgis/QGIS/pull/65215) | [PR \#65274](https://github.com/qgis/QGIS/pull/65274) |
| Ne proveravati podređene algoritme modela odmah | Neprijavljeno | [PR \#65183](https://github.com/qgis/QGIS/pull/65183) | Није доступно |
| \[Pregledač\] Ne dozvoljavati preimenovanje tabela otvorenih u trenutnom projektu | Neprijavljeno | [PR \#65182](https://github.com/qgis/QGIS/pull/65182) | Није доступно |
| Produžavanje vremena čekanja testova izvršnog programa obrade | Neprijavljeno | [PR \#65161](https://github.com/qgis/QGIS/pull/65161) | [PR \#65224](https://github.com/qgis/QGIS/pull/65224) |
| Snižavanje provere bezbednosti niti na grešku koja nije fatalna | Neprijavljeno | [PR \#65148](https://github.com/qgis/QGIS/pull/65148) | Није доступно |
| Ispravka mrežnih zadataka preuzimanja koji se nikada ne završavaju, pokrenutih iscrtavanjem slojeva sa simbolom rasterskog markera | [\#65137](https://github.com/qgis/QGIS/issues/65137) | [PR \#65147](https://github.com/qgis/QGIS/pull/65147) | Previše rizično, moguće prenošenje posle 3.44.10? |
| \[Server\] Ispravka potpuno neispravne obrade postavke URL-a servisa | Neprijavljeno | [PR \#65117](https://github.com/qgis/QGIS/pull/65117) | [PR \#65226](https://github.com/qgis/QGIS/pull/65226) |
| Ispravka pogrešnog opsega vrednosti pri pozivanju zastarele int varijante setComponentValue | Neprijavljeno | [PR \#65115](https://github.com/qgis/QGIS/pull/65115) | [PR \#65135](https://github.com/qgis/QGIS/pull/65135) |
| \[WMS\] Ispravka regresije u encode/decodeUri | Neprijavljeno | [PR \#65114](https://github.com/qgis/QGIS/pull/65114) | Није доступно |
| Ispravka više Python testova koji se zapravo nisu izvršavali u CI-ju | Neprijavljeno | [PR \#65113](https://github.com/qgis/QGIS/pull/65113) |  |
| Ispravka aktivirane provere assert u izdanjima sa Qt6 | Neprijavljeno | [PR \#65079](https://github.com/qgis/QGIS/pull/65079) | Није доступно |
| \[GDAL\] Ispravka kodiranja i dekodiranja putanje openfilegdb rastera | Neprijavljeno | [PR \#65078](https://github.com/qgis/QGIS/pull/65078) | [PR \#65096](https://github.com/qgis/QGIS/pull/65096) |
| Ispravka MDB fajlova koji se ne prikazuju u pregledaču na platformama koje nisu Windows | Neprijavljeno | [PR \#65077](https://github.com/qgis/QGIS/pull/65077) | [PR \#65098](https://github.com/qgis/QGIS/pull/65098) |
| Ispravka neuspešnog testa usidrenog vidžeta na novijim verzijama Qt-a | Neprijavljeno | [PR \#65073](https://github.com/qgis/QGIS/pull/65073) | Није доступно |
| \[Pregledač\] Sprečavanje brisanja i preimenovanja polja kada je tabela otvorena u projektu | Neprijavljeno | [PR \#64958](https://github.com/qgis/QGIS/pull/64958) | Nije pogodno |
| Ispravka strogog sidrenja zakrivljenih oznaka postavljenih na liniju | Neprijavljeno | [PR \#64736](https://github.com/qgis/QGIS/pull/64736) | [PR \#64801](https://github.com/qgis/QGIS/pull/64801) |
| Prelazak na skladište postavki QGIS4 i migracija iz QGIS3 | [\#61636](https://github.com/qgis/QGIS/issues/61636) | [PR \#64752](https://github.com/qgis/QGIS/pull/64752) | Није доступно |
| Obezbeđivanje QString i prostora imena Qt::StringLiterals kada su potrebni | Neprijavljeno | [PR \#64724](https://github.com/qgis/QGIS/pull/64724) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
