---
HasBanner: false
draft: false
releaseDate: '2020-10-23'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.16
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.16{#changelog316 }
![image1](images/projects/dbc0cef663f2f652e0961ac2ed168eb45ed2e182.png)

Datum objavljivanja: 2020-10-23

Još jedan sjajan dan za QGIS projekat! Novo izdanje sa dugoročnom podrškom donosi širok raspon mogućnosti za QGIS Desktop i QGIS Server. Ovo izdanje donosi brojne nove opcije za 3D kartiranje, pravljenje mreža iz drugih tipova podataka, dodatne alate za prostorne analize, kao i poboljšanja simbolike i korisničkog interfejsa, da pomenemo samo neke! Mnogi alati uključeni su u okvir za obradu koji se stalno širi, a QGIS pregledač sada podržava napredni rad sa bazama podataka, ranije rezervisan za dodatak za upravljanje bazama podataka. Ovo su samo neka unapređenja uvedena ovim izdanjem, a korisnici prethodnog LTS izdanja otkriće ogroman broj novih mogućnosti uvedenih od verzije 3.10. U nastavku sa zadovoljstvom predstavljamo još neke istaknute novine ovog izdanja.

**Zahvalnice**

Želimo da se od srca zahvalimo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu svoje vreme i trud, ili finansiraju druge da to rade, kako bi ova izdanja bila moguća. QGIS zajednica se nada da ćete uživati u ovom izdanju! Ako želite da poklonite vreme, novac ili se na drugi način uključite u unapređivanje QGIS-a, posetite [QGIS.ORG](https://www.qgis.org/) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora koji su uplatili veće ili manje priloge nalazi se na našoj [listi donatora](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član pokrovitelj, detalje potražite na [stranici o članstvu pokrovitelja](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponzorisanje QGIS-a pomaže nam da finansiramo redovne sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate njegovo korišćenje. Naprotiv, podstičemo ljude širom sveta da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Skriveno iznenađenje za korisničke grupe
Unesite reči „user groups“ u polje trenutnih koordinata i pogledajte šta će se dogoditi.

![image2](images/entries/079434bceb5004b0ee2c4ad5d62edd1290c28575.webp)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Временско
### Izvoz kadrova vremenske animacije
Omogućava izvoz kadrova vremenske animacije u uzastopne slike, koje se kasnije mogu spojiti u spoljnoj aplikaciji. Korisnici precizno kontrolišu veličinu slike i obuhvat karte.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Алати карте
### Lokator za prelazak na lokaciju
Dodali smo novi filter lokatora za prelazak na lokaciju.

Lokator prihvata sledeće tekstualne unose:
- Par x i y koordinata, razdvojenih zarezom ili razmakom.
- URL u formatu OSM, Leaflet ili OpenLayers.
- URL sa Google mapa.

Logika XY tekstualnog unosa je sledeća:
- Ako koordinatni referentni sistem platna nije WGS84:
  - Ako je koordinata unutar granica WGS84, dodaje se WGS84 rezultat, sa većim prioritetom od rezultata u koordinatnom sistemu platna navedenog ispod.
  - Ako je koordinata unutar granica koordinatnog sistema platna, dodaje se rezultat u tom sistemu.
- Ako je koordinatni referentni sistem platna WGS84:
  - Ako je koordinata unutar granica WGS84, dodaje se WGS84 rezultat.

![image3](images/entries/acb9e856ac744d0e40d8de33c025deb075385856.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Korisnički interfejs
### Kontekstni meni na platnu karte
Platno karte sada ima kontekstni meni na desni klik. Podrazumevano sadrži radnju „Kopiraj koordinate“, uvedenu u QGIS-u 3.14. Očekuje se da će se ubuduće proširivati i omogućiti pristup mnogim drugim funkcijama uz prostorni kontekst.

![image4](images/entries/f6e3ce9dca04583c9fa791204fe7e1a3c49c61d0.webp)

Ovu mogućnost razvio je [jakimowb](https://api.github.com/users/jakimowb)
## Симбологија
### Poboljšanja oblikovanja vektorskih pločica
Uvedeno je više unapređenja za uređivanje složenih stilova vektorskih pločica:
- Prikaz oblačića sa savetima u listama, tako da se cela pravila filtriranja i nazivi mogu videti bez promene širine kolona
- Prikaz trenutnog nivoa uvećanja platna u elementima interfejsa
- Filtriranje liste stilova tako da se prikazuju samo trenutno vidljivi stilovi
- Podešavanje odgovarajućeg nivoa uvećanja platna pri uređivanju simbola, kako bi pretpregledi izraza pravilno radili

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Korisnici mogu po želji zadati URL podrazumevanog stila za veze sa vektorskim pločicama
Pri podešavanju veze sa izvorom vektorskih pločica postoji nova opcija za unos URL adrese podešavanja MapBox GL JSON stila. Ako je URL unet, taj stil se primenjuje svaki put kada se slojevi iz veze dodaju u QGIS.

Ovo radi i sa vezama prema ArcGIS servisu vektorskih pločica, koje koriste podrazumevana podešavanja stila navedena na serveru.

![image5](images/entries/f93d5dca726eb94be82cc47479424b8fe42f5920.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Pomeraj određen podacima za slojeve simbola ispune
Svi slojevi simbola ispune koji podržavaju pomeranje poligona, uključujući jednostavne ispune, ispune rasterskom slikom, ispune sa prelivom od ivice i gradijentne ispune, sada omogućavaju pomeraje određene podacima

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Uvoz MapBox GL JSON stilova za slojeve vektorskih pločica
Korisnici sada mogu učitati MapBox GL JSON fajlove sa podešavanjima stila pri uvozu stilova za slojeve vektorskih pločica

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Opcija pomeranja obrasca isprekidane jednostavne linije za zadatu vrednost
Omogućava podešavanje položaja crtica i razmaka u liniji, kako bi bili bolje raspoređeni oko uglova linije. Može se koristiti i za poravnavanje granica susednih isprekidanih obrazaca.

Pomeraj se može zadati u različitim jedinicama, uključujući jedinice karte, i može biti određen podacima.

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Opcije za dinamičko podešavanje isprekidanog obrasca u slojevima simbola jednostavne linije
Dodate su opcije za podešavanje isprekidanih obrazaca koje pružaju veću kontrolu nad kvalitetom iscrtavanja linijskih simbola. Ove opcije obuhvataju:
- Uskladi isprekidani obrazac sa dužinom linije: kada je uključeno, dužine elemenata obrasca blago se prilagođavaju kako bi se iscrtana linija završila celom crticom, a ne razmakom ili delom crtice.
- Prilagodi isprekidani obrazac na oštrim uglovima: kada je uključeno, položaj obrasca dinamički se prilagođava tako da u oštar ugao ulazi i iz njega izlazi puna crtica. Namena je verniji prikaz osnovne geometrije pri iscrtavanju isprekidanih linija, naročito izlomljenih.

Sledeće slike pokazuju kako radi opcija „Uskladi isprekidani obrazac sa dužinom linije“. Žute linije označavaju stvarni početak i kraj simbolizovanih linijskih objekata.

Pre:

![image6](images/entries/87635346-39f11c00-c782-11ea-88bc-369866d7f57a.webp)

Posle:

![image7](images/entries/87635368-44131a80-c782-11ea-95d9-07fb7d00ffcf.webp)

![image8](images/entries/e1a4d82c248cdd0f04f236443897178c12574885.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Upravljanje 3D simbolima kroz upravljač stilovima
Dodata je podrška za upravljanje 3D simbolima kroz upravljač stilovima QGIS-a, uključujući uvoz i izvoz biblioteka 3D simbola. Time se dovršava nedavni rad na potpunom izdvajanju 3D simbola i njihovih obrađivača interfejsa.

Nažalost, sličice 3D simbola u biblioteci još se ne generišu, pa se za sada za sve 3D simbole koristi opšta ikona. Generisanje sličica nije jednostavno, pa je privremeno odloženo.

Ova mogućnost rešava problem prijavljen u [31479](https://github.com/qgis/QGIS/issues/31479).

![image9](images/entries/7e4ee802abba7dfd7ec61cdd8b3db333b7a30fae.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Postavljanje oznaka
### Opcija upravljanja položajem oznaka duž linijskih objekata
Novi odeljak „Sidrenje oznaka“ u podešavanjima postavljanja oznaka na linije omogućava korisnicima da odrede da li oznake treba postaviti na sredinu, početak ili kraj linije. Takođe omogućava pomeranje tih položaja u procentima dužine objekta, zadato statički ili određeno podacima.

![image10](images/entries/f5cc643fc4eafe75053c134b245e91d2e72e33d0.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Kontrola tačke sidrenja linijskih oznaka
Nova opcija omogućava korisnicima da odrede da li je tačka sidrenja oznaka linijskih objekata preporuka ili obavezan uslov. Ponašanje se menja na sledeći način:
- Strogo: oznake se postavljaju isključivo tačno na sidro oznake, bez drugih rezervnih položaja.
- Preporuka: sidro oznake određuje poželjan položaj, ali dozvoljeni su i drugi položaji u blizini tačke sidrenja.

![image11](images/entries/a6c67225ee3b55a021a395ffbf58bd05352ef6fb.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Дијаграми
### Iscrtavanje ose za naslagani stubičasti dijagram
Dodaje podršku za iscrtavanje ose na naslaganim stubičastim dijagramima ako je osa podešena. Implementacija se zasniva na iscrtavanju ose histograma.

Naslagani stubičasti dijagrami ne obrađuju pravilno negativne vrednosti, bez obzira na to da li je osa prikazana.

Rešava [problem 34915](https://github.com/qgis/QGIS/issues/34915)

![image12](images/entries/09739c5bed021a99baec41c98b87f5335a4bf8ec.webp)

Ovu mogućnost razvio je [Dan Minor](https://api.github.com/users/dminor)
## Мрежа
### Memorijski skupovi podataka mreže sa mogućnošću trajnog čuvanja
Ova mogućnost uvodi pravljenje memorijskih grupa skupova podataka za slojeve mreže. Te grupe su privremene i ne čuvaju se nakon zatvaranja projekta.

U kalkulator mreže dodata je nova opcija za pravljenje memorijskih grupa skupova podataka.

Ova mogućnost omogućava i uklanjanje memorijskih grupa skupova podataka ili njihovo čuvanje u fajl pomoću zadatog drajvera.

![image13](images/entries/85622744-4d9edc00-b635-11ea-91db-a02fa28e6bea.gif)

![image14](images/entries/b27519025102be3b07fc8241f0ff8f8f2f9b31c6.webp)

Razvoj ove mogućnosti finansirala je [Artelia Group](https://www.arteliagroup.com/en)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Višestruka identifikacija za sloj mreže
Alat za identifikaciju prilagođen je radu sa slojevima mreže i sada prikazuje vrednost skupa podataka koja odgovara trenutnom vremenu vremenskog kontrolera za sve grupe skupova podataka. Prvo se prikazuju aktivne grupe, skalarna i eventualno vektorska, a zatim ostale grupe. Prikazuju se i druge informacije, uključujući:
- Izvor u kome je skup podataka sačuvan
- Vremenski korak prikazanog skupa podataka, koji se može razlikovati od vremena vremenskog kontrolera. Ništa se ne prikazuje ako grupa nije vremenska
- Centroid odgovarajuće površine mreže
- Koordinata čvora na koji je izvršeno prianjanje, ako takav postoji
- Sredina ivice na koju je izvršeno prianjanje, ako takva postoji

Kada vremenska navigacija nije uključena na platnu karte, rezultati identifikacije sadrže samo informacije o aktivnim grupama za koje su statički skupovi podataka definisani u prozoru svojstava mreže.

![image15](images/entries/c4974747f5bc0dcba02f30a97e68bb5edacc5f48.webp)

Razvoj ove mogućnosti finansirala je [Artelia Group](https://www.arteliagroup.com/en)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Virtuelne grupe skupova podataka za sloj mreže
Uvedena je mogućnost korišćenja virtuelnih grupa skupova podataka za slojeve mreže. Time se zamenjuje memorijska grupa korišćena u [37389](https://github.com/qgis/QGIS/pull/37389).

U kalkulatoru mreže korisnici mogu izabrati pravljenje virtuelnih grupa skupova podataka koje se dodaju sloju. Vrednosti se ne čuvaju u memoriji, već se svaki skup po potrebi izračunava formulom unetom u kalkulator mreže.

Ove virtuelne grupe čuvaju se unutar projekta i mogu se ukloniti ili sačuvati u fajl radi trajnog čuvanja.

Trajne i virtuelne grupe razlikuju se na kartici izvora u svojstvima sloja mreže po boji pozadine svake stavke, i to:

Trajne: žuta

Virtuelne: ljubičasta

![image16](images/entries/86540129-a8a3bf00-bed0-11ea-94b8-bf29b5818cb8.gif)

![image17](images/entries/803983acbaec38e8df0fb4fd12d28beef7399520.webp)

Razvoj ove mogućnosti finansirala je [Artelia Group](https://www.arteliagroup.com/en)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Metod za izvoz u QgsMesh
Dodat je metod za izvoz triangulacije u instancu QgsMesh, uz mogućnost pravljenja sloja mreže triangulacijom postojećih tačaka i linija. To je prvi korak ka dobijanju QgsMesh iz drugih slojeva karte.

Klase Triangulation i DualEdgeTriangulation takođe su preimenovane i preuređene radi veće usklađenosti sa QGIS kodom.
- Dodat metod za izvoz triangulacije u instancu QgsMesh.

Ovu mogućnost razvio je [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Pravljenje TIN mreže
Slojevi TIN mreže mogu se napraviti iz podataka vektorskog sloja, odnosno čvorova i/ili prelomnih linija. Mreža se dobija ograničenom Deloneovom triangulacijom. Sloj se može napraviti pomoću Python API-ja ili algoritma u kutiji alata za obradu.

![image18](images/entries/fc8a9633b87b29bba052dacd166c0735b4449c90.webp)

Ovu mogućnost razvio je [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Приказивање
### Filter gama korekcije za rasterske slojeve
Dodat je filter gama korekcije za rasterske slojeve, pored postojećih filtera osvetljenosti, kontrasta, nijanse i zasićenja. Korisnici mogu podesiti gama vrednost iz prozora svojstava sloja, panela za stilizovanje ili novim dugmadima na traci alata za rastere. Podrazumevana gama vrednost je 1.0, a može se podesiti u opsegu od 0.1 do 10.

Rešava [problem 13512](https://github.com/qgis/QGIS/issues/34915)

Dodaje i test iscrtavanja za filter osvetljenosti i kontrasta, koji ranije nije imao test, i ispravlja neka upozorenja o zastarelim funkcijama u Python testu za `QgsRasterLayer`.

![image19](images/entries/bf6076062db63bc4c789bc18d3b029c14b2ddc8e.gif)

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
## 3D mogućnosti
### Ugrađivanje fajlova tekstura 3D materijala u stil ili projekat
Izvršena su manja sređivanja API-ja i koda, a uvedena je i upotreba QgsImageCache za fajlove 3D tekstura kako bi se mogle ugrađivati u projekte.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Iscrtavanje senki
Senke se sada mogu iscrtavati u 3D prikazima.

![image20](images/entries/ef724bf261c7740d3cc92238d71d5ecb32a190c3.webp)

Ovu mogućnost razvio je [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Izvoz 3D scena
3D scene sada se mogu izvoziti za korišćenje u drugim 3D programima, poput Blender-a. Izvoz podržava i pojednostavljivanje izlaznog modela zadavanjem izlazne rezolucije, opciono zaglađivanje modela i izvoz 3D vektorskih slojeva.

![image21](images/entries/91c112ba42358124faec9c3427542524d6b593f9.webp)

Ovu mogućnost razvio je [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Podrška za usmereno osvetljenje u QGIS 3D
Dodati usmereni izvori svetlosti u QGIS 3D
- Korisnik sada može dodati usmerene izvore svetlosti u 3D prikaze.
- Dodat je element sa karticama ispod odeljka svetla u prozoru 3D podešavanja.
- Korisnik može zadati smer svetlosti, njenu boju i intenzitet.
- Ovo je preslikana postojeća implementacija tačkastih izvora svetlosti, uz određene izmene.
- Kasnije može biti korisno dodati prikaz smera svetlosti pomoću mreže postavljene u tačku gledišta kamere, na primer strelice koja pokazuje kako sunce osvetljava scenu.

![image22](images/entries/4dcd7d7f4bcfb71d765656bfe734ec32ddcaca9c.webp)

Ovu mogućnost razvio je [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Podrška za teksture vektorskog sloja
U QGIS 3D dodata je podrška za teksture sa sledećim novim funkcijama:
- Korisnici sada u svojstvima simbola mogu izabrati sliku koja će se prikazati na površinama zgrada kao difuzna mapa.
- Korisnik u svojstvima simbola može promeniti i razmeru tekstura.

Pri korišćenju tekstura mogu se pojaviti vizuelni problemi povezani sa normalama površina. Možda ih možete rešiti uključivanjem opcije dodavanja zadnjih strana i podešavanjem obrnutih normala i režima odbacivanja strana u svojstvima simbola.

![image23](images/entries/1c4fc6ffc1b7a28aeff9c625fb6238998dd30b67.webp)

Ovu mogućnost razvio je [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Ugrađeni i udaljeni 3D modeli za 3D tačkaste simbole
Korisnici sada mogu koristiti i ugrađivati udaljene 3D modele za 3D tačkaste simbole.

![image24](images/entries/d4deaabbeddcf5f4784f602f19dabfac22b2d100.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Opcija za prikaz položaja izvora svetlosti
Mogućnost koja korisnicima omogućava uključivanje i isključivanje vidljive sfere na položaju izvora svetlosti u 3D sceni.

Ovo olakšava premeštanje i postavljanje izvora svetlosti u odnosu na sadržaj scene.

Rešava [problem #37726](https://github.com/qgis/QGIS/issues/37726).

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Poboljšanja rada sa materijalima
Uvedena su dodatna poboljšanja rada sa materijalima i dodat Gooch model senčenja. Time se unapređuje QgsAbstractMaterialSettings API:
- Dodavanjem podrške za ikone registrovanih tipova materijala, za upotrebu u padajućoj listi izbora materijala.
- Dodaje se podrška za različite tehnike iscrtavanja u QgsAbstractMaterialSettings. Klase materijala sada mogu navesti koje tehnike podržavaju, na primer Triangles, Lines i InstancedPoints, pa se materijal nudi samo kada je kompatibilan sa potrebnom tehnikom.
- Rukovanje tehnikama u elementu za Gooch materijal poboljšano je kako se ne bi prikazivala podešavanja koja nemaju uticaja u datom kontekstu, na primer skrivanjem svega osim ambijentalne boje kod jednostavnih 2D linijskih simbola.
- Dodat je novi materijal Gooch. On daje 3D prikaz u CAD stilu, u kome senčenje ne zavisi od odgovarajućeg osvetljenja scene, a 3D detalji ostaju vidljivi bez obzira na izbor osvetljenja.

![image25](images/entries/b6df518d57147bfdfd207d4499363c9d4653721b.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Rasporedi za štampu
### Kontrola formata i poravnanja teksta za pojedinačne ćelije ručnih tekstualnih tabela
Dodaje kontrolu formata teksta, na primer podebljanja, kurziva, obruba i senke, kao i horizontalnog i vertikalnog poravnanja sadržaja pojedinačnih ćelija ručne tekstualne tabele.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Korišćenje QgsTextRenderer za iscrtavanje teksta atributske tabele
Omogućava sve opcije formatiranja teksta u atributskim tabelama rasporeda, uključujući obrube, senke i razmak između reči.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Korišćenje QgsTextRenderer za iscrtavanje teksta mreže karte u rasporedima
Omogućava anotacije mreže sa obrubima, senkama, pozadinskim oblicima i drugim opcijama.

![image26](images/entries/86863750-26550e00-c10f-11ea-8dd4-1b740017949e.gif)

![image27](images/entries/349efbc988ccbf3499e18ec4453b637abf893c38.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Opcija izbora metode kompresije slika pri izvozu rasporeda u PDF
Dostupne su kompresija sa gubicima, odnosno podrazumevana JPEG kompresija, i kompresija bez gubitaka. Druga obično daje veće fajlove, ali je mnogo pogodnija za profesionalnu štampu ili naknadnu obradu u drugim programima, poput Illustrator-a.

Nažalost, ova opcija dostupna je samo u izdanjima zasnovanim na Qt-u 5.13 ili novijem.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Automatsko odsecanje karata atlasa
Ova mogućnost omogućava korisnicima da uključe odsecanje stavki karte u rasporedu prema granici trenutnog objekta oblasti atlasa.

Postoje opcije za:
- Uključivanje ili isključivanje odsecanja zasebno za svaku kartu
- Zadavanje tipa odsecanja:
  - „Odseci samo tokom iscrtavanja“: primenjuje odsecanje pri crtanju, tako da delovi vektorskih objekata van objekta atlasa postaju nevidljivi
  - „Odseci objekat pre iscrtavanja“: primenjuje odsecanje pre iscrtavanja objekata, pa granice objekata koji delimično izlaze van objekta atlasa ostaju vidljive na njegovoj granici
  - „Iscrtaj objekte koji se presecaju bez izmena“: iscrtava sve objekte koji se presecaju sa trenutnim objektom atlasa, bez odsecanja njihove geometrije
- Određivanje da li oznake obavezno moraju biti unutar objekta atlasa ili mogu biti postavljene van njega
- Ograničavanje odsecanja na podskup slojeva projekta, tako da se odsecaju samo neki slojevi

![image28](images/entries/86433831-191ad680-bd3f-11ea-9289-cc6d2b3e2e11.gif)

![image29](images/entries/1f1343d09c75b0e1d131c25a79b905d7aaadbc35.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### API u QgsMapSettings za zadavanje oblasti odsecanja pri iscrtavanju karata
Ova funkcionalnost trenutno je dostupna samo kroz API, ali je dodata pozadinska podrška za zadavanje oblasti odsecanja koje se koriste pri iscrtavanju karte.

Iako je prvenstveno uveden radi automatskog odsecanja elemenata karte prema geometriji trenutnog objekta atlasa u rasporedima za štampu, API je namerno napravljen veoma fleksibilno kako bi podržao različite potrebe za odsecanjem oblasti tokom iscrtavanja karata.

Za nevektorske slojeve odsecanje se primenjuje putanjom odsecanja QPainter-a. Za vektorske slojeve API pruža više opcija:
1. Samo kao provera presecanja: iscrtavaju se svi vektorski objekti koji se presecaju sa putanjom, bez stvarnog odsecanja njihove geometrije
2. Izmenom geometrije objekta i njenim odsecanjem prema oblasti: svi potezi i obrisi simbola iscrtavaju se duž granice oblasti odsecanja, čak i ako objekat delimično izlazi van nje.

or
1. Putanjom odsecanja pri crtanju: objekti se odsecaju prema oblasti samo tokom crtanja. Granice objekta van oblasti odsecanja neće biti vidljive.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Maksimalna veličina markera u legendi rasporeda
Dodaje mogućnost unosa maksimalne veličine markera u milimetrima u elementu legende rasporeda.

U nekim slučajevima, na primer kada je veličina simbola tačkastog sloja zadata u jedinicama karte, markeri u legendi rasporeda mogu biti veoma veliki. Ova mogućnost dodaje podešavanje koje ograničava maksimalnu veličinu simbola markera dok automatsko ažuriranje legende ostaje uključeno.

Ovu mogućnost razvio je [mhugent](https://api.github.com/users/mhugent)
### Sadržaj ćelija ručnih tekstualnih tabela zasnovan na izrazima
Omogućava da pojedinačne ćelije ručne tekstualne tabele dobijaju sadržaj iz zadatog izraza. Izrazi imaju pristup punom kontekstu izraza stavke rasporeda, pa ćelije mogu izračunavati i prikazivati metapodatke ili zbirne proračune.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Odsecanje karata rasporeda prema obliku
Uvedena je nova funkcionalnost koja omogućava odsecanje stavke karte prema obliku ili poligonskoj stavci iz rasporeda, čime se dobijaju karte koje nisu pravougaone.

![image30](images/entries/88761088-c1428480-d1b1-11ea-90c0-a391d00b084d.gif)

![image31](images/entries/7179282b09e8d196251f543a9c5f059f89c701e2.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Podrška za rotirane podeoke i anotacije
Podeoci i anotacije na okviru karte u rasporedu za štampu sada se mogu rotirati i poravnati sa rotiranim okvirom karte, kako je opisano u [problemu 36904](https://github.com/qgis/QGIS/issues/36904). Radi i za rotirane karte i za reprojektovane mreže.

Dodate su sledeće opcije:
- Podeoci:
  - Rotiraj podeoke: ako nije uključeno, podeoci se crtaju kao ranije, bez uzimanja ugla u obzir
  - Poravnanje rotiranih podeoka: da li podeoci imaju stalnu dužinu ili se poravnavaju upravno
  - Preskoči podeoke pod malim uglom: prag ugla ispod kog se podeoci ne crtaju, što omogućava preskakanje podeoka linija mreže gotovo paralelnih ivici karte
- Anotacije:
  - Paralelno sa podeokom: pored / horizontalno / vertikalno nagore / vertikalno nadole
  - Crtaj pod malim uglom: ako je uključeno, prethodno preskočeni podeoci ipak dobijaju anotaciju

![image32](images/entries/0da542215cefcd2e3ca120dd0381b47611734dce.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost razvio je [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
### Izraz pomeraja stranica za Y položaje
Za rasporede za štampu dodat je izraz `layout_pageoffsets`, koji vraća niz Y koordinata vrha svake stranice rasporeda. To omogućava dinamičko postavljanje stavki na stranicama čija se veličina može menjati.

Na primer, da se stavka postavi 2.5 mm od vrha druge stranice, za Y položaj stavke karte određen podacima koristite: `@layout_pageoffsets[1] + 2.5`

Ovo predstavlja zaobilazno rešenje za [problem 37567](https://github.com/qgis/QGIS/issues/37567).

Razvoj ove mogućnosti finansirao je [BikePlan](https://www.bikeplan.swiss/)

Ovu mogućnost razvio je [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Izrazi
### Funkcija to_decimal() za pretvaranje DMS u DD
Dodata je nova funkcija `QgsCoordinateUtils::dmsToDecimal`, koja pruža funkciju `to_decimal` u izrazima. Ona omogućava pretvaranje teksta u formatu DMS, odnosno stepeni, minuti i sekunde, u format DD, odnosno decimalne stepene.

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funkcija main_angle za procenu glavnog ugla geometrije
Vraća ugao orijentisanog minimalnog graničnog pravougaonika koji obuhvata zadatu geometriju.

Korisno za zamene određene podacima u simbolici i izrazima oznaka, na primer za rotiranje oznaka prema opštem uglu poligona, kao i za ispune linijskim obrascem. ![image33](images/entries/87367553-aae7d680-c5be-11ea-923a-e81200f2b90c.gif)

![image34](images/entries/03463ac0a8303444d94806fb2ff66d6a73c56ccb.webp)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Prenošenje refFunctions u jezgro
Mehanizmu izraza dodate su razne operacije preklapanja. Time je obuhvaćena funkcionalnost dodatka refFunctions.

![image35](images/entries/90797864-7bd92900-e311-11ea-945f-0c2ade14e801.gif)

Implementirane su sledeće nove funkcije izraza:

    * overlay_intersects(layer[,expression][,filter][,limit][,cache])
    * overlay_contains(layer[,expression][,filter][,limit][,cache])
    * overlay_crosses(layer[,expression][,filter][,limit][,cache])
    * overlay_equals(layer[,expression][,filter][,limit][,cache])
    * overlay_touches(layer[,expression][,filter][,limit][,cache])
    * overlay_disjoint(layer[,expression][,filter][,limit][,cache])
    * overlay_within(layer[,expression][,filter][,limit][,cache])
    * overlay_nearest(layer[,expression][,filter][,limit][,max_distance][,cache])
    
U svim slučajevima prostorni operator primenjuje se u odnosu na drugi sloj. Ako je izraz zadat, vraća se niz rezultata. Ako nije, vraća se logička vrednost koja pokazuje da li postoji poklapanje za bar jedan objekat. Objekti se opciono mogu filtrirati izrazom i ograničiti na određeni broj.

Funkcija `overlay_nearest` ima dodatni filter max_distance.

![image36](images/entries/d4bb059729eecfc689e001f731d59fff25225615.webp)

Ovu mogućnost razvio je [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Digitalizacija
### Opcija izračunavanja azimuta na osnovu smera kretanja
Za uređaje koji prijavljuju pogrešna merenja azimuta, ova opcija omogućava izračunavanje GPS azimuta na osnovu prethodne dve zabeležene lokacije.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Digitalizacija i deljenje zakrivljenih objekata
Uvedena je nova funkcionalnost za prebacivanje između pravolinijskih i kružnih nizova tokom digitalizacije ili deljenja objekata vektorskog sloja.

Korisnik može koristiti prečicu **Ctrl+Shift+G** za prebacivanje između pravolinijskog i kružnog režima.

API-ju su dodate nove varijante metoda za deljenje objekata. Pri deljenju se krive čuvaju: kriva se najpre deli na segmente, a nakon deljenja se svi dobijeni objekti ponovo pretvaraju u krive.

Dodato je dugme na traci alata za prebacivanje između pravolinijskog i kružnog režima: ![image37](images/entries/88101713-6505b200-cb6c-11ea-9feb-68a4130d6f52.gif)

![image38](images/entries/86938423-6a93de80-c10e-11ea-8511-489d8b4f006f.gif)

![image39](images/entries/86938444-7089bf80-c10e-11ea-8fd0-0f419f71b52e.gif)

![image40](images/entries/8145ccfa4e659f7d8315830cecfe2b2f391b9aa4.webp)

Ovu mogućnost razvio je [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Upravljanje podacima
### Algoritam promene opsega rasterskih vrednosti u obradi
Dodaje algoritam za promenu opsega vrednosti rastera uz očuvanje oblika njegovog histograma. Korisno kada treba porediti ili zajedno obraditi rastere iz različitih izvora, a vrednosti njihovih piksela treba da budu u istom opsegu. Algoritam podrazumevano čuva NODATA vrednost ulaznog rastera, ali se ona opciono može zameniti.

Sledeća slika prikazuje histogram digitalnog modela visina sa opsegom vrednosti 85–243 ![image41](images/entries/86897604-53ee8700-c110-11ea-99ae-540d38f88154.webp) A naredna slika prikazuje histogram istog modela sa vrednostima preskaliranim na opseg 100–1000 ![image42](images/entries/86897671-67015700-c110-11ea-8183-e0d6bd013dbb.webp)

Rešava [problem 26099](https://github.com/qgis/QGIS/issues/26099).

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
## Obrasci i vidžeti
### Više elemenata interfejsa za jednu relaciju
Za jednu relaciju sada se može napraviti više elemenata interfejsa, svaki sa zasebnim podešavanjima.

Ova mogućnost menja ponašanje elemenata relacije napravljenih prevlačenjem i rešava [problem 37675](https://github.com/qgis/QGIS/issues/37675).

Pri otvaranju projekta podešenog starijom verzijom QGIS-a postojeća podešavanja preuzimaju se i upisuju u nova podešavanja elementa interfejsa. Automatski generisani obrasci više ne omogućavaju podešavanje elemenata uređivača relacija, ali atributski obrazac i dalje čita podešavanja zadata u starijem QGIS-u.

![image44](images/entries/d3a51f9b7ea6ffa3c8c8c457e3d6278d57bcf125.gif)

Ovu mogućnost je razvio [signedav](https://api.github.com/users/signedav)
### Prikaz povezanih objekata u stablu rezultata identifikacije
Korisnici će sada videti povezane podređene objekte u prozoru rezultata alata za identifikaciju. Ispod svakog identifikovanog roditeljskog objekta pojavljuju se nove grupe povezanih podređenih objekata, sa njihovim atributima i radnjama, uz mogućnost neposrednog otvaranja obrasca podređenog objekta.

Ova mogućnost rešava problem [18634](https://github.com/qgis/QGIS/issues/18634).

![image45](images/entries/863b80851b995421b6f2ea455faf6b1c41211cd5.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Izrazi filtriranja u elementu reference relacije
Dodata je opcija statičkog izraza filtriranja u elementu reference relacije.

![image46](images/entries/8048bb8df64e31bb733eea239c527f8be631ce6f.gif)

Ovu mogućnost je razvio [Ivan Ivanov](https://api.github.com/users/suricactus)
## Alatke za analizu
### Vremena učitavanja projekta u panelu alata za otklanjanje grešaka
Izmena klase QgsRuntimeProfiler koja: 1. čini profilisanje bezbednim za više niti, pa je moguće beležiti vremena iz više niti; 2. omogućava različite grupe profilisanja

Novi API za grupe ovde se koristi za prikaz razloženih vremena učitavanja projekta u panelu za otklanjanje grešaka, pored postojećeg profilisanja pokretanja QGIS-a. Sada je moguće videti trajanje pojedinih faza učitavanja projekta i otkriti uzroke sporog učitavanja.

ZA URADITI: u većini slučajeva probleme sa performansama izaziva jedan ili više slojeva, pa bi bilo korisno dodatno razložiti vreme učitavanja svakog sloja. Na primer, za pojedinačni WFS sloj mogli bismo videti vreme početnog upita o mogućnostima servera ili drugih upita. Treba dodati grupu vremena profilisanja iscrtavanja karte kako bi se tačno videlo koji slojevi usporavaju ponovno iscrtavanje.

Trenutno se prikazuje samo ukupno vreme učitavanja svakog pojedinačnog sloja.

![image47](images/entries/85852208-7bca1a80-b7f3-11ea-8882-b3253622b1b6.webp)

![image48](images/entries/943a79db68aee3458cb88cacd7a69b66fda3caea.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Обрада
### Tekst pomoći za parametre
Tekst pomoći sada se može zadati na nivou parametra.

Biće vidljiv u oblačiću sa savetom, komandnoj liniji i Python API-ju za obradu.

![image55](images/entries/2196bcb0123ced5e180ffb2b9469a65a38dcc41b.webp)

Ovu mogućnost razvio je [Étienne Trimaille](https://api.github.com/users/Gustry)
### Novi algoritam „Poravnaj tačke prema objektima“
Ovaj algoritam izračunava rotaciju potrebnu da se tačkasti objekti poravnaju sa najbližim objektom iz drugog, referentnog sloja. Izlaznom sloju dodaje se novo polje popunjeno uglom ka najbližem referentnom objektu, izraženim u stepenima u smeru kazaljke na satu.

Simbolika izlaznog sloja može se opciono podesiti da automatski koristi izračunato polje rotacije za rotiranje simbola markera.

Po želji se može zadati maksimalno rastojanje za poravnavanje tačaka kako se izdvojene tačke ne bi poravnavale prema udaljenim objektima.

Primer primene je poravnavanje tačkastih simbola zgrada prema smeru najbližeg puta pomoću rotacije određene podacima koju izračunava ovaj algoritam.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritam modelara za pravljenje direktorijuma
Ovaj algoritam omogućava modelima da prave nove direktorijume. Koristan je za modele koji rezultate moraju čuvati na dinamički napravljenim putanjama, na primer u folderu sa trenutnim datumom.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritam modelara za zadavanje projektne promenljive izraza
Omogućava modelu da tokom izvršavanja zada projektne promenljive izraza. Naročito je koristan uz nove [algoritme za izvoz rasporeda za štampu](https://github.com/qgis/QGIS/pull/36916), jer modeli mogu dinamički zadati promenljive koje raspored koristi pre izvoza.

Ova funkcionalnost preuzeta je sa <https://gis.stackexchange.com/questions/359386>

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritmi obrade za izvoz rasporeda za štampu u PDF ili sliku
Modeli mogu izvoziti rasporede za štampu iz trenutnog projekta. Na primer, korisnik može napraviti model u projektu koji izvozi određeni skup rasporeda u određene foldere, pa ih kasnije ponovo izvesti jednom radnjom umesto da ručno otvara i izvozi svaki raspored.

Uz nove mogućnosti zadavanja izlaznih fajlova izrazima unutar modela, rasporede možete automatski izvoziti u folder označen trenutnim datumom i uključiti datum u nazive izvezenih fajlova!

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritam za čuvanje objekata u fajl
Sada postoji ugrađeni algoritam obrade za čuvanje vektorskih objekata u skup podataka u fajlu unutar modela. Ima i dve napredne mogućnosti prosleđivanja opcija skupa podataka i sloja GDAL-u.

![image56](images/entries/b238631365830b019300700cf59c3a8dd3d05a4f.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Algoritam za izvoz atlasa rasporeda u PDF
Dodat je novi QGIS algoritam obrade za izvoz atlasa karata u PDF. On je PDF pandan nedavno dodatom algoritmu za izvoz atlasa rasporeda u slike.

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Novi algoritam „Izravnaj relaciju“
Ovaj algoritam izravnava sve relacije vektorskog sloja i izvozi jedan sloj sa po jednim glavnim objektom za svaki povezani objekat. Glavni objekat sadrži sve atribute povezanih objekata.

Osmišljen je kao brz način denormalizacije relacije iz projekta, na primer radi izvoza u CSV.

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritam za izvoz atlasa rasporeda u slike
Dodat je novi ugrađeni algoritam obrade za izvoz atlasa rasporeda u slike.

Ovo je korisno u modelima koji obrađuju udaljene skupove podataka radi korišćenja kao obuhvatnih slojeva atlasa.

![image57](images/entries/e4f315e60743577c9f45ad44643fd5ba9778c040.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Novi algoritam statistike ćelija
Dodali smo algoritam rasterske analize **Statistika ćelija**. On izračunava statistike svake ćelije u steku rasterskih slojeva uz uvažavanje NoData vrednosti. Trenutno su dostupne sledeće funkcije:

|
- Сума
- Среднје
- Средина
- Стандардна девијација
- Варијанса
- Maksimum
- Minimum
- Većina: najčešća vrednost
- Manjina: najređa vrednost
- Opseg: maksimum minus minimum
- Raznovrsnost: broj jedinstvenih vrednosti

![image49](images/entries/fca13f48b118ed13ebe84191a226ca0e20c37bfa.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Novi algoritam učestalosti jednakih vrednosti
Dodali smo nove rasterske algoritme koji rade lokalno, ćeliju po ćeliju, u steku rastera. Algoritam učestalosti jednakih vrednosti za svaku ćeliju izračunava koliko je puta vrednost ulaznih rastera jednaka vrednosti referentnog rastera.

![image50](images/entries/e368e10cfa5e19992176930121e0cb846c3d1ca8.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Novi algoritam učestalosti većih vrednosti
Dodali smo nove rasterske algoritme koji rade lokalno, ćeliju po ćeliju, u steku rastera. Algoritam učestalosti većih vrednosti za svaku ćeliju izračunava koliko je puta vrednost ulaznih rastera veća od vrednosti referentnog rastera.

![image51](images/entries/97228db861367c2875dab0533ab616bb2ac2432c.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Novi algoritam učestalosti manjih vrednosti
Dodali smo nove rasterske algoritme koji rade lokalno, ćeliju po ćeliju, u steku rastera. Algoritam učestalosti manjih vrednosti za svaku ćeliju izračunava koliko je puta vrednost ulaznih rastera manja od vrednosti referentnog rastera.

![image52](images/entries/114853cd3d7c245b56edea0024704c853997275c.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Novi algoritam položaja najniže vrednosti u steku rastera
U ovu verziju QGIS-a dodali smo alate za analizu položaja rasterskih vrednosti. Algoritam *Položaj najniže vrednosti u steku rastera* za svaku ćeliju određuje položaj rastera sa najnižom vrednošću u steku. Položaji se broje od 1 do ukupnog broja ulaznih rastera. Redosled ulaznih rastera je važan.

![image53](images/entries/f3383f5583c9096b1b8d1873679e1a495fac0485.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Novi algoritam položaja najviše vrednosti u steku rastera
U ovu verziju QGIS-a dodali smo alate za analizu položaja rasterskih vrednosti. Algoritam *Položaj najviše vrednosti u steku rastera* za svaku ćeliju određuje položaj rastera sa najvišom vrednošću u steku. Položaji se broje od 1 do ukupnog broja ulaznih rastera. Redosled ulaznih rastera je važan.

![image54](images/entries/a730b8c1566c99bdebff09c783ae320b0c138d76.webp)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
### Učitavanje rezultata obrade u grupu slojeva
Korisnici sada mogu zadati naziv grupe u koju će biti smešteni izlazni slojevi dodati projektu pri korišćenju opcije *Otvori izlazni fajl nakon izvršavanja algoritma*. To omogućava grupisanje izlaza više algoritama radi lakšeg pronalaženja u stablu slojeva, uklanjanja, izvoza ili promene vidljivosti. ![image58](images/entries/414c68839518d5b658d6e6f1565f6c27e1f4336f.gif)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Algoritam zonske statistike koji pravi novi izlaz
Ranije je algoritam zonske statistike uvek menjao izvorne podatke dodavanjem polja. Sada je dodat novi algoritam koji umesto toga pravi novi izlaz. Ova funkcionalnost ostvaruje [zahtev za novu mogućnost 29504](https://github.com/qgis/QGIS/issues/29504).

Ovu mogućnost je razvio [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Parametar obrade za geometriju
Dodat je novi `QgisProcessingParameterGeometry` za prosleđivanje geometrija kao parametra algoritmima obrade.

Time se omogućava prosleđivanje jednostavnih geometrija algoritmima bez ulaznog sloja.

Neposredni primeri primene su:
- Algoritmi kojima je potrebna obrada pojedinačnih geometrija.
- Prosleđivanje iz roditeljskih algoritama.
- Korišćenje QGIS obrade bez grafičkog interfejsa u samostalnim alatima za obradu.

Mogućnosti:
- Parametar je kompatibilan sa tekstualnim parametrima jer kao vrednost može proslediti Well-Known-Text.
- Trenutni interfejs je minimalan i koristi samo tekstualno polje za unos WKT vrednosti.

Ovu mogućnost razvio je [David Marteau](https://api.github.com/users/dmarteau)
### Interfejs za utvrđivanje da li se aplikacija može bezbedno zatvoriti
Dodat je interfejs preko kog dodaci i skripte registruju prilagođenu logiku za sprečavanje zatvaranja QGIS-a. Dodaci tako mogu utvrditi da li se aplikacija može bezbedno zatvoriti, odnosno da li postoje nesačuvane izmene koje treba sačuvati ili odbaciti. Ova mogućnost već je implementirana u uređivaču konzolnih skripti i sprečava gubitak podataka upozoravanjem korisnika na nesačuvane izmene umesto tihog zatvaranja aplikacije.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Opcije aplikacije i projekta
### Lista dostupnih GDAL vektorskih drajvera
U prozoru GDAL podešavanja QGIS-a sada postoji kartica *Vektorski drajveri*, sa listom svih dostupnih GDAL vektorskih drajvera i mogućnošću njihovog uključivanja i isključivanja. Kada više drajvera može otvoriti određeni tip podataka, korisnici mogu podesiti koji se koristi. Na primer, i FileGDB i OpenFileGDB mogu uvoziti .gdb fajlove, ali FileGDB ne može otvoriti verziju 9.x. U tom slučaju korisnik može isključiti FileGDB i obezbediti učitavanje preko OpenFileGDB drajvera.

Ova funkcionalnost neposredno rešava ograničenja opisana u [problemu 18738](https://github.com/qgis/QGIS/issues/18738).

![image59](images/entries/5cc48d8ea8bc276446f8eae4a1c838e0d1f91a40.webp)

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Otkrivanje instalacionog foldera GRASS-a na macOS-u
macOS je ranije imao posebno podešavanje parametra Grass7Utils.GRASS_FOLDER. Ono je izazivalo padove kod mnogih korisnika sa više QGIS instalacija ili neispravnim folderima. Parametar je uklonjen i zamenjen promenljivom okruženja GISBASE, koja se u GRASS skriptama uobičajeno koristi za osnovni instalacioni direktorijum, po uzoru na otkrivanje GRASS-a u Windows okruženju. Ako GISBASE nije prisutan, što je podrazumevano, GRASS folderi traže se u `QgsApplication.prefixPath()` pri pakovanju u aplikacioni paket. Ako nisu pronađeni, traži se samostalna GRASS instalacija. Novo ponašanje usklađeno je sa metodom koja se koristi za GDAL i SAGA alate za obradu.

Ovo rešava [problem 38595](https://github.com/qgis/QGIS/issues/38595).

![image60](images/entries/e59bb83513293830df8ec4dcf825247b14dacc98.webp)

Ovu mogućnost razvio je [Lutra Consulting (Peter Petrik)](https://api.github.com/users/PeterPetrik)
## Претраживач
### Prikaz polja u pregledaču
Prvi deo QEP-a <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/171>

Prikazuje kolone polja u pregledaču za pružaoce podataka koji implementiraju API za veze:
- PG
- GPKG
- Spatialite
- MSSQL

Za polja su podržane sledeće operacije:
- dodavanje novog polja
- brisanje polja

![image61](images/entries/87223743-a4b7e700-c37f-11ea-88a3-4b371bfadf89.gif)

![image62](images/entries/d4e761ad977a712aa1fc1fbc65d61c886e6e79fb.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
## Dobavljači podataka
### Veze sa ArcGIS servisom vektorskih pločica
Dodata je opcija pravljenja veza sa ArcGIS servisima vektorskih pločica, radi jednostavnog učitavanja njihovih slojeva sa ArcGIS Server-a. Dodata je i podrška za autentifikaciju, podešavanja i prilagođenu referer vrednost za veze sa vektorskim pločicama.

Ova izmena dodaje izričite opcije interfejsa za dodavanje i podešavanje veza sa ESRI servisima vektorskih pločica. Iako ovi servisi koriste standardni okvir za preuzimanje vektorskih pločica, mogu se neposredno dodati pravljenjem veze preko VectorTileService API krajnje tačke na ArcGIS serveru.

Kada korisnik doda sloj iz VectorTileService servisa, automatski se učitavaju podrazumevani stil i oznake sloja sa servera.

![image63](images/entries/e31c882fa9552ed6bd247f0092305ae8c153948a.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Prenošenje poverenja u metapodatke sloja
Projektna zastavica poverenja koristi se samo za čitanje obuhvata vektorskog sloja iz XML-a, umesto od pružaoca podataka.

Ova zastavica nije bila dostupna na nivou vektorskog sloja i pružaoca podataka. Dodata je nova zastavica čitanja QgsMapLayer za prenošenje poverenja u metapodatke sloja iz zastavice čitanja projekta, kao i nova zastavica pružaoca za poverenje u podešavanja izvora podataka.

Poverenje u podešavanja izvora podataka omogućava pružaocu da koristi procenjene metapodatke, smatra primarni ključ jedinstvenim i pretpostavi da se prepoznati tip geometrije i SRID poklapaju sa traženim.

Ovu mogućnost razvio je [rldhont](https://api.github.com/users/rldhont)
### Podrška za virtuelne kolone u Oracle-u
Dodata je podrška za virtuelne, odnosno generisane Oracle kolone, koje se definišu ovako:

`sql CREATE TABLE QGIS.GENERATED_COLUMNS ( "pk" INTEGER PRIMARY KEY, "generated_field" GENERATED ALWAYS AS ('test:' || "pk") VIRTUAL);`

**Napomena:** U Oracle-u nije moguće definisati generisanu kolonu nad poljem SDO_GEOMETRY.

Za sada se pri pravljenju novog objekta generisano polje može uređivati, iako ne bi trebalo. Potrebno je dodati novi API metod za dohvatanje polja samo za čitanje od pružaoca podataka, kao što je razmotreno u [problemu 35995](https://github.com/qgis/QGIS/pull/35995#issuecomment-633055700).

Ovu mogućnost razvio je [Julien Cabieces](https://api.github.com/users/troopa81)
### Napredne opcije uvoza podataka
Uvedena je nova funkcionalnost za zadavanje naprednih parametara pri uvozu slojeva pomoću OGR pružaoca podataka, čime se otvaraju brojne mogućnosti, naročito za zaobilaženje očekivanih problema sa skupovima podataka.

![image64](images/entries/e1c7474d19828b39f5872b289a1e8ba994556a10-1.webp)

![image65](images/entries/4a2d99c6ef6ec12e5f63a29ad00d9ebc3cd534e2.webp)

Ovu mogućnost razvio je [Even Rouault](https://api.github.com/users/rouault)
## QGIS Server
### Sortiranje u WFS3 API-ju QGIS Server-a
Dodaje funkcionalnost sortiranja WFS3 API-ju QGIS Server-a

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Dodatak za početnu stranicu QGIS Server-a
Napravljen je dodatak za početnu stranicu QGIS Server-a, kao C++ verzija dodatka <https://github.com/elpaso/qgis-server-landing-page-plugin>

![image66](images/entries/a2254bbef892835317a9f608afd8bd3722ee4b38.gif)

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Promenljiva okruženja za isključivanje GetPrint zahteva i učitavanja rasporeda
QGIS Server-u dodata je nova promenljiva okruženja `QGIS_SERVER_DISABLE_GETPRINT`, koja sprečava učitavanje rasporeda pri čitanju projekata i isključuje WMS GetPrint zahtev, čime se ubrzava čitanje projekata.

Razvoj ove mogućnosti finansirao je [Ifremer](https://wwz.ifremer.fr)

Ovu mogućnost razvio je [3Liz](https://www.3liz.com)
### Promenljiva okruženja za poverenje u metapodatke sloja putem podešavanja servera
Poverenje u metapodatke sloja može se definisati na nivou projekta. Dodata je nova zastavica čitanja projekta kojom se ono može prinudno uključiti.

Na QGIS Server-u opcija poverenja u metapodatke sloja može se zameniti promenljivom okruženja `QGIS_SERVER_TRUST_LAYER_METADATA`.

Razvoj ove mogućnosti finansirao je [Ifremer](https://wwz.ifremer.fr)

Ovu mogućnost razvio je [3Liz](https://www.3liz.com)
## Značajne ispravke
### Ispravke grešaka autora Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Pomeranje kroz atributsku tabelu sloja dodatog preko pružaoca razgraničenog teksta gotovo je nemoguće | [#38068](https://github.com/qgis/QGIS/issues/38068) | [PR #38735](https://github.com/qgis/QGIS/pull/38735) | [PR #38745](https://github.com/qgis/QGIS/pull/38745) |
| podrška za API ključeve u upitu za API koji implementira OGC API - Features | [#38436](https://github.com/qgis/QGIS/issues/38436) | [PR #38738](https://github.com/qgis/QGIS/pull/38738) | Није доступно |
| Prilagođeni koordinatni referentni sistem ne prebacuje uvek pravilno parametre iz WKT u proj tekst | [#38689](https://github.com/qgis/QGIS/issues/38689) | nije moguće reprodukovati |  |
| OGC API Features klijent uvek koristi limit=1000 | [#38666](https://github.com/qgis/QGIS/issues/38666) | nije moguće reprodukovati |  |
| Izvoz u GeoPackage menja tip polja DATE u DATETIME | [#37857](https://github.com/qgis/QGIS/issues/37857) | nije greška |  |
| CSV polje datuma tumači se kao tip vremena | [#38091](https://github.com/qgis/QGIS/issues/38091) | [PR #38741](https://github.com/qgis/QGIS/pull/38741) | Није доступно |
| Razlika u transformaciji koordinata između QGIS-a i Proj-a | [#38190](https://github.com/qgis/QGIS/issues/38190) | problem u načinu korišćenja |  |
| gdal_rasterize ne radi kada naziv fajla sadrži znak \'&\' | [#38674](https://github.com/qgis/QGIS/issues/38674) | [PR #38743](https://github.com/qgis/QGIS/pull/38743) | [PR #38747](https://github.com/qgis/QGIS/pull/38747) |
| Pad sa ispisom memorije pri identifikaciji objekta na vektorskom poligonu | [#36213](https://github.com/qgis/QGIS/issues/36213) | već ispravljeno |  |
| Greška rasterskog histograma u QGIS-u 3.10.8 (LTR) | [#38298](https://github.com/qgis/QGIS/issues/38298) | [PR #38769](https://github.com/qgis/QGIS/pull/38769) | Treba uraditi |
| \[Postgres\] Nije moguće uređivati atribut kada ne postoji primarni ključ | [#37917](https://github.com/qgis/QGIS/issues/37917) | po mom mišljenju nije greška |  |
| Prebacivanje formata WMS informativnog izlaza izaziva poruku: CRITICAL QTableWidget: cannot insert an item that is already owned by another QTableWidget | [#37215](https://github.com/qgis/QGIS/issues/37215) | [PR #38770](https://github.com/qgis/QGIS/pull/38770) | [PR #38783](https://github.com/qgis/QGIS/pull/38783) |
| Čuvanje kao GeoPackage: TEXT polja pretvaraju se u TEXT(255) | [#25405](https://github.com/qgis/QGIS/issues/25405) | već ispravljeno |  |
| Alat „Pridruži atribute prema najbližem objektu“ podrazumevano koristi „Ništa“ kada je maksimalno rastojanje 0 | [#38761](https://github.com/qgis/QGIS/issues/38761) | [PR #38773](https://github.com/qgis/QGIS/pull/38773) | Ne, nije odgovarajuće (videti [PR #38778](https://github.com/qgis/QGIS/pull/38778)) |
| Gubitak izmena u sloju iste transakcione grupe | [#38697](https://github.com/qgis/QGIS/issues/38697) | [PR #38779](https://github.com/qgis/QGIS/pull/38779) + [PR #38780](https://github.com/qgis/QGIS/pull/38780) | [PR #38824](https://github.com/qgis/QGIS/pull/38824) |
| Pretpregled uređivača tekstualnog izraza zamrzava se ako je identifikator objekta veći od dostupnih | [#38646](https://github.com/qgis/QGIS/issues/38646) | [PR #38797](https://github.com/qgis/QGIS/pull/38797) | Није доступно |
| VectorFileWriter/OGR pružalac podataka: zaobilazno rešenje greške u GDAL-u 3.1.x pri pravljenju XLSX i ODS fajlova | nije prijavljeno | [PR #38837](https://github.com/qgis/QGIS/pull/38837) | [PR #38853](https://github.com/qgis/QGIS/pull/38853) |
| Element koordinatne operacije: izbegavanje ponavljanja oblasti primene i napomena | nije prijavljeno | [PR #38847](https://github.com/qgis/QGIS/pull/38847) | Није доступно |
| Zamrzavanje pri prikazu atributske tabele WFS sloja | [#37224](https://github.com/qgis/QGIS/issues/37224) | [PR #38952](https://github.com/qgis/QGIS/pull/38952) | [PR #38956](https://github.com/qgis/QGIS/pull/38956) |
| OGR greška pri uređivanju KML fajla | [#39087](https://github.com/qgis/QGIS/issues/39087) | [GDAL Commit 72e1a4d7c96e0381d2d335857697b5f8e1668450](https://github.com/OSGeo/gdal/commit/72e1a4d7c96e0381d2d335857697b5f8e1668450) | Preneto i u GDAL granu 3.1 |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Ispravke grešaka autora Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Učitavanje PostGIS slojeva bez zadate geometrije učitava sve objekte u atributsku tabelu. | [PR #35367](https://github.com/qgis/QGIS/pull/35367) [#38565](https://github.com/qgis/QGIS/issues/38565) | Samo prenošenje u stariju verziju | [PR #38736](https://github.com/qgis/QGIS/pull/38736) |
| Serverski API: trenutni projekat više se ne može zadati | [#38755](https://github.com/qgis/QGIS/issues/38755) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) |
| PostGIS sloj sačuvan u projektu verzije 3.10 ne učitava se pravilno u verziji 3.14 | [#38567](https://github.com/qgis/QGIS/issues/38567) | [PR #38763](https://github.com/qgis/QGIS/pull/38763) | Није доступно |
| Serverski WFS-T 1.1.0: pogrešna veličina slova za totalUpdated, totalInserted i totalDeleted | [#38558](https://github.com/qgis/QGIS/issues/38558) | [PR #38764](https://github.com/qgis/QGIS/pull/38764) | Treba uraditi |
| Server pada pri GetLegendGraphics zahtevu kada RULE ne postoji. | [#38766](https://github.com/qgis/QGIS/issues/38766) | [PR #38775](https://github.com/qgis/QGIS/pull/38775) | [PR #38794](https://github.com/qgis/QGIS/pull/38794) |
| Pri pregledanju podataka prikaz obrasca za neke atribute ostaje na poslednjoj prikazanoj vrednosti koja nije NULL | [#38552](https://github.com/qgis/QGIS/issues/38552) | [PR #38801](https://github.com/qgis/QGIS/pull/38801) | Treba uraditi |
| Zamena rotacije jednostavnog markera u liniji markera ne poštuje podešavanje praćenja smera linije | [#38716](https://github.com/qgis/QGIS/issues/38716) | [PR #38815](https://github.com/qgis/QGIS/pull/38815) |  |
| Nije moguće usidriti element opcija prianjanja | [#38604](https://github.com/qgis/QGIS/issues/38604) | kod mene radi |  |
| Nije moguće čitati PG izvore podataka sačuvane u verziji 3.10 uz kombinaciju servisa i autentifikacije | [#38809](https://github.com/qgis/QGIS/issues/38809) | [PR #38833](https://github.com/qgis/QGIS/pull/38833) | Није доступно |
| Dugme za otkazivanje upita u upravljaču bazama podataka ne radi | [#38092](https://github.com/qgis/QGIS/issues/38092) | [PR #38870](https://github.com/qgis/QGIS/pull/38870) | Није доступно |
| GDAL unapređenje povezano sa [#38092](https://github.com/qgis/QGIS/issues/38092) | [#38092](https://github.com/qgis/QGIS/issues/38092)2 | <https://github.com/OSGeo/gdal/pull/2953#event-3788638320> | Није доступно |
| Problem pomeranja vrednosti pri pravljenju novog polja u upravljaču bazama podataka | [#38800](https://github.com/qgis/QGIS/issues/38800) | kod mene radi |  |
| Problem sa VUV WMS-om | [#38924](https://github.com/qgis/QGIS/issues/38924) | kod mene radi |  |
| Upravljač izvorima podataka: veličina WMS/WMTS prozora ne može se menjati | [#38903](https://github.com/qgis/QGIS/issues/38903) | kod mene radi, čekaju se povratne informacije |  |
| Opcija kartice obrasca „Prikaži kao grupni okvir“ ne čuva se niti primenjuje | [#38539](https://github.com/qgis/QGIS/issues/38539) | kod mene radi |  |
| Zaključavanje razmere se zanemaruje pri pomeranju karte | [#38953](https://github.com/qgis/QGIS/issues/38953) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | Није доступно |
| Greška: uvećavanje na sloj menja zaključanu razmeru | [#38417](https://github.com/qgis/QGIS/issues/38417) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | Није доступно |
| Ponovljeni nazivi kolona izazivaju probleme sa prikazom u upravljaču bazama podataka | [#38976](https://github.com/qgis/QGIS/issues/38976) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | Није доступно |
| „show search_path“ vraća 0 redova | [#38975](https://github.com/qgis/QGIS/issues/38975) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | Није доступно |
| PG NOTIFY nije dostupan | [#38986](https://github.com/qgis/QGIS/issues/38986) | kod mene radi |  |
| Ispravka preimenovanja šeme u PG upravljaču bazama podataka | [#38998](https://github.com/qgis/QGIS/issues/38998) | [PR #39000](https://github.com/qgis/QGIS/pull/39000) | Није доступно |
| Više problema sa korisničkim iskustvom PG stavki pregledača | [#39001](https://github.com/qgis/QGIS/issues/39001) | [PR #39006](https://github.com/qgis/QGIS/pull/39006) | Није доступно |
| Virtuelni vektorski sloj ne učitava se pravilno na Windows-u | [#35016](https://github.com/qgis/QGIS/issues/35016) | kod mene radi na Windows-u / trenutnoj master grani |  |
| Upravljač bazama podataka: komentari PostgreSQL polja ne prikazuju se pravilno | [#38394](https://github.com/qgis/QGIS/issues/38394) | [PR #39026](https://github.com/qgis/QGIS/pull/39026) |  |
| Samo prvi red PostGIS rasterske tabele prikazuje se u pretpregledu upravljača bazama podataka i pri dodavanju sloja na platno karte | [#39017](https://github.com/qgis/QGIS/issues/39017) | [PR #39039](https://github.com/qgis/QGIS/pull/39039) | Није доступно |
| pogrešan PostGIS upit pri pokušaju otkrivanja relacija | [#39036](https://github.com/qgis/QGIS/issues/39036) |  |  |
| pri učitavanju projekta zbog zavisnosti slojeva učitavaju se mnoge dodatne tabele koje su već učitane u projekat | [#39025](https://github.com/qgis/QGIS/issues/39025) | [PR #39043](https://github.com/qgis/QGIS/pull/39043) | Није доступно |
| Delimična ispravka pogrešnog dodeljivanja rasterskih vrednosti simbolici sa paletom/jedinstvenim vrednostima ili jednokanalnom pseudobojom | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39071](https://github.com/qgis/QGIS/pull/39071) | Није доступно |
| Omogućeno zadavanje preciznosti klasifikacije jednokanalne rasterske pseudoboje | nije prijavljeno | [PR #39079](https://github.com/qgis/QGIS/pull/39079) |  |
| Potpuna ispravka pogrešnog dodeljivanja rasterskih vrednosti simbolici sa paletom/jedinstvenim vrednostima ili jednokanalnom pseudobojom | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39088](https://github.com/qgis/QGIS/pull/39088) | Rizično |
| Greška niza identifikatora pri dodavanju objekta | [#39093](https://github.com/qgis/QGIS/issues/39093) | kod mene radi |  |
| Izvoz izveštaja u PDF izaziva pad QGIS-a ako nijedan raspored nije u režimu uređivanja | [#39086](https://github.com/qgis/QGIS/issues/39086) | [PR #39135](https://github.com/qgis/QGIS/pull/39135) | Treba uraditi |
| PG raster: rasteri sa pokretnim zarezom ne prikazuju pravilno nodata vrednosti u master/3.14 | [#39142](https://github.com/qgis/QGIS/issues/39142) | [#39142](https://github.com/qgis/QGIS/issues/39142) |  |
| Izuzeci Python API poziva QgsAbstractDatabaseProviderConnection::TableProperty ne pretvaraju se u QgsProviderConnectionException | [#39151](https://github.com/qgis/QGIS/issues/39151) | [PR #39152](https://github.com/qgis/QGIS/pull/39152) | Није доступно |
| Upravljač bazama podataka ne može da prikaže PostGIS geography kolonu | [#37666](https://github.com/qgis/QGIS/issues/37666) | [PR #39154](https://github.com/qgis/QGIS/pull/39154) | Није доступно |
| postavljanje polja na NULL pomoću kalkulatora polja zamrzava QGIS | [#39178](https://github.com/qgis/QGIS/issues/39178) | [PR #39257](https://github.com/qgis/QGIS/pull/39257) | Treba uraditi |
| Sloj X: objekat ima previše atributa (očekivano 5, primljeno 7) kada je uključeno automatsko pravljenje transakcione grupe | [#39230](https://github.com/qgis/QGIS/issues/39230) | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | [PR #39278](https://github.com/qgis/QGIS/pull/39278) |
| neprijavljen pad pri pozivu lastError pružaoca podataka kada nema grešaka | nije prijavljeno | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | Није доступно |
| Pad pri digitalizaciji objekta kada je uključena transakciona grupa, nakon čuvanja | [#39265](https://github.com/qgis/QGIS/issues/39265) | [PR #39283](https://github.com/qgis/QGIS/pull/39283) |  |
| Transakcione grupe: slojevi koji nisu trenutni postavljaju se kao neizmenjivi nakon čuvanja | [#39282](https://github.com/qgis/QGIS/issues/39282) | [PR #39286](https://github.com/qgis/QGIS/pull/39286) | nije kritično |
| OGR decodeUri: tolerisanje razlike u veličini slova za layerName | nije prijavljeno, ali utiče na QGIS dokumentaciju | [PR #39328](https://github.com/qgis/QGIS/pull/39328) | Није доступно |
| Pogrešna obrada nastavaka u vezama kada naziv sloja sadrži tačke | nije prijavljeno | [PR #39346](https://github.com/qgis/QGIS/pull/39346) | Није доступно |
| Lozinke se URL-kodiraju pre base64 kodiranja za HTTP Basic autentifikaciju | [#39243](https://github.com/qgis/QGIS/issues/39243) | [PR #39347](https://github.com/qgis/QGIS/pull/39347) | [PR #39382](https://github.com/qgis/QGIS/pull/39382) |
| QGIS pada u meniju Podešavanja ako jezik NIJE engleski | [#39430](https://github.com/qgis/QGIS/issues/39430) | [PR #39434](https://github.com/qgis/QGIS/pull/39434) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.itopen.it/)
### Ispravke grešaka autora Peter Petrik
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem sa prikazom mreže i rotacijom platna | [#35147](https://github.com/qgis/QGIS/issues/35147) | [PR #38795](https://github.com/qgis/QGIS/pull/38795)/files | ne, nije kritično |
| Pad pri pokušaju korišćenja mreže | [#31773](https://github.com/qgis/QGIS/issues/31773) | nije moguće reprodukovati |  |
| Nepravilno ponašanje upravljača prostornim obeleživačima i pad aplikacije | [#35348](https://github.com/qgis/QGIS/issues/35348) | nije moguće reprodukovati |  |
| Greška segmentacije 11 pri zatvaranju QGIS-a na macOS-u | nije prijavljeno | [PR #38806](https://github.com/qgis/QGIS/pull/38806) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| Pad pri pravljenju nove MSSQL veze na macOS-u | [#35026](https://github.com/qgis/QGIS/issues/35026) | [PR #39084](https://github.com/qgis/QGIS/pull/39084) | drugačiji sistem pakovanja... |
| qgis_process se instalira na pogrešno mesto na macOS-u | [#38447](https://github.com/qgis/QGIS/issues/38447) | [Mac Packager Commit 97b0ec974e2309e447ebb69c4117580db27af6f0](https://github.com/qgis/QGIS-Mac-Packager/commit/97b0ec974e2309e447ebb69c4117580db27af6f0) | Није доступно |
| Nije moguće pokrenuti GRASS dodatak na macOS-u | [#32511](https://github.com/qgis/QGIS/issues/32511) | [Mac Packager Commit 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | drugačiji sistem pakovanja... |
| Obrada: GRASS r.drain ne uspeva na macOS-u: „No module named site“, „Raster not found“ | [#36126](https://github.com/qgis/QGIS/issues/36126) | [Mac Packager Commit 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | drugačiji sistem pakovanja... |
| Prozor opcija kutije alata za obradu Grass7 trebalo bi da omogući zadavanje putanje GRASS izvršnog fajla, sa prednošću nad Grass7Utils.command | [#29454](https://github.com/qgis/QGIS/issues/29454) | nije moguće reprodukovati |  |
| Greška putanje GRASS dodatka u QGIS-u 3.14 | [#38595](https://github.com/qgis/QGIS/issues/38595) | [PR #38840](https://github.com/qgis/QGIS/pull/38840) | drugačiji sistem pakovanja... |
| Nema prozora za štampanje ni podešavanje stranice na macOS-u | [#30791](https://github.com/qgis/QGIS/issues/30791) | nije moguće reprodukovati |  |
| Početni ekran ostaje prikazan dok je otvoren prozor za obradu neispravnih slojeva | [#34784](https://github.com/qgis/QGIS/issues/34784) | [PR #38842](https://github.com/qgis/QGIS/pull/38842) | nije odgovarajuće |
| greška iskačućeg prozora uslova licence QGIS-a | [#38588](https://github.com/qgis/QGIS/issues/38588) | nije moguće reprodukovati |  |
| Više nije moguće učitavati slike u prilagođenim obrascima | [#30833](https://github.com/qgis/QGIS/issues/30833) | već ispravljeno kroz [Mac Packager problem #3](https://github.com/qgis/QGIS-Mac-Packager/issues/3) | nije odgovarajuće |
|  | [Mac Packager Issue #83](https://github.com/qgis/QGIS-Mac-Packager/issues/83) | [Mac Packager Commit 36f86759649abc4cb8f6875f6ad934070c13d56e](https://github.com/qgis/QGIS-Mac-Packager/commit/36f86759649abc4cb8f6875f6ad934070c13d56e) | drugačiji sistem pakovanja... |
| Projekcije se ne čitaju u noćnom izdanju za macOS | [#38919](https://github.com/qgis/QGIS/issues/38919) | [PR #38922](https://github.com/qgis/QGIS/pull/38922) | drugačiji sistem pakovanja... |
| slojevi u .osm formatu se ne učitavaju | [Mac Packager Issue #84](https://github.com/qgis/QGIS-Mac-Packager/issues/84) | nije moguće reprodukovati | radi u verziji 3.10 |
| nedostaje Python paket metadata | [Mac Packager Issue #87](https://github.com/qgis/QGIS-Mac-Packager/issues/87) | [Mac Packager Commit 7c94749579acaf059e9b6c5094c7a2cb74d17f7a](https://github.com/qgis/QGIS-Mac-Packager/commit/7c94749579acaf059e9b6c5094c7a2cb74d17f7a) | drugačiji sistem pakovanja... |
| Izvoz u GeoPDF ne uspeva | [Mac Packager Issue #75](https://github.com/qgis/QGIS-Mac-Packager/issues/75) | sada radi sa qgis-deps-0.5.5 | drugačiji sistem pakovanja... |
| GRASS konzola ne radi na Mac-u | [#38961](https://github.com/qgis/QGIS/issues/38961) | [Mac Packager Commit bfc4ca0717de0e496d98f91e7a28e85216763ab1](https://github.com/qgis/QGIS-Mac-Packager/commit/bfc4ca0717de0e496d98f91e7a28e85216763ab1) | drugačiji sistem pakovanja... |
| Dodatak za obradu izaziva pad QGIS-a u noćnom izdanju za macOS | [#38960](https://github.com/qgis/QGIS/issues/38960) | [PR #38973](https://github.com/qgis/QGIS/pull/38973) | drugačiji sistem pakovanja... |
| Program pada pri lepljenju naziva fajla | [#38939](https://github.com/qgis/QGIS/issues/38939) | nije moguće reprodukovati |  |
| Pogrešna podrazumevana Python putanja u QGIS Server-u na macOS-u | [#29843](https://github.com/qgis/QGIS/issues/29843) | [Mac Packager Commit 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | drugačiji sistem pakovanja... |
| qgis_map.fcgi na macOS-u ne pronalazi biblioteke | [#29399](https://github.com/qgis/QGIS/issues/29399) | [Mac Packager Commit 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | drugačiji sistem pakovanja... |
| GRASS pružalac podataka ne može da dobije projekciju | [#31397](https://github.com/qgis/QGIS/issues/31397) | [Mac Packager Commit bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95](https://github.com/qgis/QGIS-Mac-Packager/commit/bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95) | drugačiji sistem pakovanja... |
| QGIS pada pri pokretanju na Mac-u | [#38858](https://github.com/qgis/QGIS/issues/38858) | oštećen korisnički profil | Није доступно |
| Pregledač ne može da otvori Volumes na macOS-u | [#29702](https://github.com/qgis/QGIS/issues/29702) | [PR #39096](https://github.com/qgis/QGIS/pull/39096) | ne, nije kritično |
| MetaSearch: neočekivani imenovani argument auth | [#38074](https://github.com/qgis/QGIS/issues/38074) | nije moguće reprodukovati u master grani | drugačiji sistem pakovanja... |
| Nisu pronađeni QGIS dodaci u /Applications/QGIS3.10.app/Contents/MacOS/../PlugIns/qgis | [#39044](https://github.com/qgis/QGIS/issues/39044) | nije moguće reprodukovati u master grani | drugačiji sistem pakovanja... |
| Panel pregledača: nije moguće pronaći sve povezane diskove | [#24641](https://github.com/qgis/QGIS/issues/24641) | duplikat [#29702](https://github.com/qgis/QGIS/issues/29702) za macOS |  |
| Podešavanja GRASS pružaoca onemogućavaju aktiviranje OTB-a | [#39112](https://github.com/qgis/QGIS/issues/39112) | nije moguće reprodukovati u master grani |  |
| Nije moguće otvoriti GeoJSON vektor putem HTTP protokola na Windows-u i macOS-u | [#37107](https://github.com/qgis/QGIS/issues/37107) | \"[Mac Packager Commit d06bc3ac933c75071f36937aaf8189920dccc503](https://github.com/qgis/QGIS-Mac-Packager/commit/d06bc3ac933c75071f36937aaf8189920dccc503) | drugačiji sistem pakovanja... |
| Pad QGIS-a 3.0.1 — uvećavanje tokom premeštanja čvora izaziva pad | [#26509](https://github.com/qgis/QGIS/issues/26509) | nije moguće reprodukovati |  |
| Pad pri promeni korisničkog profila, možda prerano | [#26993](https://github.com/qgis/QGIS/issues/26993) | nije moguće reprodukovati |  |
| Prekid pri otklanjanju grešaka Python dodatka pomoću pdb-a | [#27201](https://github.com/qgis/QGIS/issues/27201) | nije moguće reprodukovati / nije važeće |  |
| Prilagođavanje: hvatač elemenata interfejsa ne može da izabere ikonu sa trake alata kada je unutar grupe ikona | [#22967](https://github.com/qgis/QGIS/issues/22967) | [PR #39209](https://github.com/qgis/QGIS/pull/39209) | nije kritično |
| QGIS na macOS-u može da sačuva fajl u qgz formatu, ali ne može da ga otvori | [#39204](https://github.com/qgis/QGIS/issues/39204) | nije moguće reprodukovati |  |
| Pokazivač miša neprestano menja tip | [#32947](https://github.com/qgis/QGIS/issues/32947) | verovatno željena mogućnost, a ne greška |  |
| Greška agregatne funkcije u verziji za macOS | \"[#32932](https://github.com/qgis/QGIS/issues/32932) | nije moguće reprodukovati u master grani | drugačiji sistem pakovanja... |
| Brisanje filtera u traci alata za prianjanje \> Uredi napredna podešavanja izaziva pad | [#29750](https://github.com/qgis/QGIS/issues/29750) | nije moguće reprodukovati u master grani |  |
| Prozor podešavanja prianjanja sa temom Night Mapping slabo je čitljiv | [#29751](https://github.com/qgis/QGIS/issues/29751) | već ispravljeno |  |
| Spajanje rastera ne uspeva na macOS-u | [#39213](https://github.com/qgis/QGIS/issues/39213) | nije moguće reprodukovati u master grani | drugačiji sistem pakovanja... |
| Nije moguće dobiti informacije o WFS objektu u noćnom izdanju za macOS | [#39223](https://github.com/qgis/QGIS/issues/39223) | [Mac Packager Commit 54872e06a43ef61bf6dae8242e121bd5cec8be11](https://github.com/qgis/QGIS-Mac-Packager/commit/54872e06a43ef61bf6dae8242e121bd5cec8be11) | drugačiji sistem pakovanja... |
| Pad QGIS-a 3.4.10 — Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | već ispravljeno | već ispravljeno |
| Izvoz GRASS vektora radnjom Sačuvaj kao izaziva pad QGIS-a | [#37508](https://github.com/qgis/QGIS/issues/37508) | [PR #39284](https://github.com/qgis/QGIS/pull/39284) | Treba uraditi |
| Pad pri učitavanju 3D projekta sa DEM terenom i simbolima koji koriste visinu iznad terena | [#35483](https://github.com/qgis/QGIS/issues/35483) | [PR #39287](https://github.com/qgis/QGIS/pull/39287) | Treba uraditi |
| Pravljenje 3D prikaza iz rastera | [#37163](https://github.com/qgis/QGIS/issues/37163) | duplikat [#35483](https://github.com/qgis/QGIS/issues/35483) | Није доступно |
| Pad pri pomeranju kamere u 3D prikazu | \"[#37881](https://github.com/qgis/QGIS/issues/37881) | nije moguće reprodukovati u master grani |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Ispravke grešaka autora Paul Blottiere
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problem preloma reda pri uređivanju izraza dekoracije naslovne oznake | [#37803](https://github.com/qgis/QGIS/issues/37803) | [PR #38817](https://github.com/qgis/QGIS/pull/38817) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| QGIS Server GetPrint: EXTERNAL_WMS sloj iznad QGIS sloja | [#35873](https://github.com/qgis/QGIS/issues/35873) | [PR #38548](https://github.com/qgis/QGIS/pull/38548) | Није доступно |
| Ispravke za sertifikaciju OGC API Features | nije prijavljeno | [PR #37622](https://github.com/qgis/QGIS/pull/37622) | Није доступно |
| Zastarela pomoć za opcije grupe postavljanja oznaka određenog podacima | [#36680](https://github.com/qgis/QGIS/issues/36680) | [PR #37344](https://github.com/qgis/QGIS/pull/37344) |  |
| Serverski GetFeatureInfo vraća 0 umesto NULL | [#37781](https://github.com/qgis/QGIS/issues/37781) | [PR #38807](https://github.com/qgis/QGIS/pull/38807) |  |
| Funkcija z vraća Nan za geometriju dvodimenzionalne tačke | [#37772](https://github.com/qgis/QGIS/issues/37772) | [PR #38831](https://github.com/qgis/QGIS/pull/38831) |  |
| Funkcija m vraća Nan za geometriju dvodimenzionalne tačke | nije prijavljeno | [PR #38831](https://github.com/qgis/QGIS/pull/38831)/commits/829ee25d431b2b3d1ea08fa8a930bb519ab2dd2f |  |
| processing.algorithmHelp iz terminala, van QGIS Desktop-a | [#37524](https://github.com/qgis/QGIS/issues/37524) | nije moguće reprodukovati |  |
| Opcija keširanja pridruženog sloja u memoriji ne menja stanje pri uređivanju svojstava pridruživanja | [#37326](https://github.com/qgis/QGIS/issues/37326) | [PR #38838](https://github.com/qgis/QGIS/pull/38838) |  |
| Saveti na karti ne bi trebalo da se pojavljuju za nevidljive objekte | [#37066](https://github.com/qgis/QGIS/issues/37066) | [PR #38861](https://github.com/qgis/QGIS/pull/38861) |  |
| Spajanje objekata: ručno zadata vrednost se ne poštuje | [#37659](https://github.com/qgis/QGIS/issues/37659) | [PR #39083](https://github.com/qgis/QGIS/pull/39083) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Paul Blottiere](https://hytech-imaging.fr/)
### Ispravke grešaka autora Matthias Kuhn
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Čvorovi legende se preklapaju nakon umetanja | [#38881](https://github.com/qgis/QGIS/issues/38881) | [PR #38882](https://github.com/qgis/QGIS/pull/38882) | nije kritično |
| Slabe performanse složenih legendi | [#38890](https://github.com/qgis/QGIS/issues/38890) | [PR #38891](https://github.com/qgis/QGIS/pull/38891) | nije kritično |
| AMS slojevi ne mogu se dodati kada nije zadat koordinatni referentni sistem projekta | [#38892](https://github.com/qgis/QGIS/issues/38892) | [PR #38893](https://github.com/qgis/QGIS/pull/38893) | nije planirano |
| Problemi sa performansama legende | [#38978](https://github.com/qgis/QGIS/issues/38978) | [PR #39066](https://github.com/qgis/QGIS/pull/39066) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Matthias Kuhn](https://www.opengis.ch/)
### Ispravke grešaka autora Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| QgsProcessingAlgRunnerTask pokrenut unutar funkcije izaziva pad QGIS-a | [#38583](https://github.com/qgis/QGIS/issues/38583) | Neće biti ispravljeno |  |
| Simbol generatora geometrije ne iscrtava se ako sam objekat nije na platnu karte | [#38579](https://github.com/qgis/QGIS/issues/38579) | Povratne informacije |  |
| Element relacije na karticama ulaznog obrasca — NULL vrednost popunjava se podacima iz obrasca | [#38549](https://github.com/qgis/QGIS/issues/38549) | Neće biti preneto u stariju verziju, previše je rizično | (Zatvoreno) [#38549](https://github.com/qgis/QGIS/issues/38549) |
| Poruka upozorenja: nedostaje zavisnost obrasca sloja — sloj layerX zahteva da bude učitan sloj layerY | [PR #38802](https://github.com/qgis/QGIS/pull/38802) | [PR #38802](https://github.com/qgis/QGIS/pull/38802) | Није доступно |
| Pri ugrađivanju sloja ne preuzima se izraz prikaza reference relacije | [#38422](https://github.com/qgis/QGIS/issues/38422) | Zatvoreno (zahtev za novu mogućnost) |  |
| prečica CTRL+C kopira samo prvu ćeliju, a ne ceo red | [#37503](https://github.com/qgis/QGIS/issues/37503) | [PR #38810](https://github.com/qgis/QGIS/pull/38810) |  |
| ako je zadata prečica za kopiranje objekata, Ctrl+C više ne radi | [#37401](https://github.com/qgis/QGIS/issues/37401) | Duplikat #37503 |  |
| Organizovanje kolona ne radi ako je tabela prazna | [#38653](https://github.com/qgis/QGIS/issues/38653) | U izvornom projektu Qt |  |
| Kopiranje i lepljenje stila obrazaca zanemaruje tip elementa za uređivanje | [#37702](https://github.com/qgis/QGIS/issues/37702) | [PR #38836](https://github.com/qgis/QGIS/pull/38836) |  |
| Očuvanje redosleda pri prevlačenju više elemenata interfejsa | [#37038](https://github.com/qgis/QGIS/issues/37038) | [PR #38844](https://github.com/qgis/QGIS/pull/38844) | [PR #39239](https://github.com/qgis/QGIS/pull/39239) |
| QGIS pada pri uklanjanju QgsAnnotation iz Python-a | [#36098](https://github.com/qgis/QGIS/issues/36098) | Povratne informacije |  |
| Greška u SQL naredbi za virtuelne slojeve može zaključati slojeve na platnu karte | [#34378](https://github.com/qgis/QGIS/issues/34378) | [PR #38949](https://github.com/qgis/QGIS/pull/38949) | [PR #39023](https://github.com/qgis/QGIS/pull/39023) |
| Virtuelno polje u virtuelnom sloju nije pronađeno | [#38523](https://github.com/qgis/QGIS/issues/38523) | Povratne informacije |  |
| Zatvoreno: ID kolona privremenog sloja ne prepoznaje se pri pravljenju virtuelnih slojeva pomoću upravljača izvorima podataka | [#34830](https://github.com/qgis/QGIS/issues/34830) | Neće biti ispravljeno |  |
| Logičko virtuelno polje nije upotrebljivo u virtuelnim slojevima | [#31798](https://github.com/qgis/QGIS/issues/31798) | [PR #38957](https://github.com/qgis/QGIS/pull/38957) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| nije moguće generisati virtuelni geometrijski sloj na osnovu virtuelnog WKT polja | [#28265](https://github.com/qgis/QGIS/issues/28265) | Povratne informacije |  |
| Zatvoreno: virtuelna polja se ne mogu filtrirati | [#28072](https://github.com/qgis/QGIS/issues/28072) | Nije reprodukovano |  |
| QGIS je pao nakon uklanjanja izračunatog polja | [#26486](https://github.com/qgis/QGIS/issues/26486) | Nije reprodukovano |  |
| SQL order by ne radi u funkciji za dodavanje ili uređivanje virtuelnog sloja | [#29043](https://github.com/qgis/QGIS/issues/29043) | Neće biti ispravljeno |  |
| Obrazac ne uspeva da inicijalizuje \$geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #39041](https://github.com/qgis/QGIS/pull/39041) |  |
| Oracle — nije moguće napraviti ili izmeniti vezu | [#38979](https://github.com/qgis/QGIS/issues/38979) | [PR #39131](https://github.com/qgis/QGIS/pull/39131) |  |
| Provera veze sa Oracle bazom je uspešna, ali dugme U redu ostaje onemogućeno! | [#39116](https://github.com/qgis/QGIS/issues/39116) | Duplikat #38979 |  |
| Prianjanje zavisno od razmere ne aktivira se dok se razmera prikazuje kao „1:xxxxxx“ | [#39031](https://github.com/qgis/QGIS/issues/39031) | [PR #39133](https://github.com/qgis/QGIS/pull/39133) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://www.oslandia.com/)
### Ispravke grešaka autora Denis Rouzaud
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| pravilno utvrđivanje statičnosti promenljivih u zbirnom izrazu i filteru, uz dostupnost \@parent u opštim agregatnim funkcijama | [#33382](https://github.com/qgis/QGIS/issues/33382) | [PR #39391](https://github.com/qgis/QGIS/pull/39391) | не |
| Zamrzavanje pri korišćenju agregatne funkcije u virtuelnom polju | [#39366](https://github.com/qgis/QGIS/issues/39366) | Neće biti ispravljeno |  |
| Ispravka izračunavanja sidra SVG markera i poboljšanje granica | [PR #39336](https://github.com/qgis/QGIS/pull/39336) |  |  |
| Poboljšanje SVG interfejsa i uklanjanje dupliranog koda | [PR #39421](https://github.com/qgis/QGIS/pull/39421) |  |  |
| Poboljšanje SVG interfejsa i uklanjanje dupliranog koda | [PR #39519](https://github.com/qgis/QGIS/pull/39519) |  |  |
| Poboljšanje SVG interfejsa i uklanjanje dupliranog koda | [PR #39524](https://github.com/qgis/QGIS/pull/39524) |  |  |
| Ispravka umnožavanja objekata | [PR #39548](https://github.com/qgis/QGIS/pull/39548) |  |  |
| ispravka umnožavanja objekta koje se zaustavlja na prvom nivou dubine | [PR #39550](https://github.com/qgis/QGIS/pull/39550) |  |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch/)
### Ispravke grešaka autora Olivier Dalang
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Problemi osnovnog alata za ispravku topologije | nije prijavljeno | [PR #39392](https://github.com/qgis/QGIS/pull/39392) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Olivier Dalang](https://www.opengis.ch/)
### Ispravke grešaka autora Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.10 (GitHub) |
| --- | --- | --- | --- |
| Ispravka pada upravljača bazama podataka | [#38393](https://github.com/qgis/QGIS/issues/38393) | [Commit 8c623b268ed94ef65aa19e2271be10b75e1ef36a](https://github.com/qgis/QGIS/commit/8c623b268ed94ef65aa19e2271be10b75e1ef36a) | Није доступно |
| Ispravka problema veličine GeoPDF stranice pri otvaranju u Acrobat Reader-u | [#33465](https://github.com/qgis/QGIS/issues/33465) | [Commit 460bf8e534eb32ccba665918a615b55a8cbccadd](https://github.com/qgis/QGIS/commit/460bf8e534eb32ccba665918a615b55a8cbccadd) | Odloženo do šireg korisničkog testiranja |
| Poboljšanje podrazumevanog osvetljenja 3D scena | nije prijavljeno | [Commit 350bc602e0ecd0f93dc2cc90ab34ce09993a687b](https://github.com/qgis/QGIS/commit/350bc602e0ecd0f93dc2cc90ab34ce09993a687b) | Није доступно |
| Omogućena konverzija QgsFeatureStoreList rezultata u Python objekte | [#39479](https://github.com/qgis/QGIS/issues/39479) | [Commit 49c508921d7ccb59b1f1abaff4f890456cca1455](https://github.com/qgis/QGIS/commit/49c508921d7ccb59b1f1abaff4f890456cca1455) | Previše rizično |
| Ispravka nepravilnog prikaza pretpregleda pri pomeranju tačkastih simbola | nije prijavljeno | [Commit 62409b92ce20a84dd92188cf42a98d7cdc0b08c3](https://github.com/qgis/QGIS/commit/62409b92ce20a84dd92188cf42a98d7cdc0b08c3) | Није доступно |
| Korišćenje dva uzastopna klika za alate rotacije i pomeranja markera | nije prijavljeno | [Commit 00a3a6b8057f96dfa6c37943427a276cd3a5065d](https://github.com/qgis/QGIS/commit/00a3a6b8057f96dfa6c37943427a276cd3a5065d) | Није доступно |
| Izbegavanje velikih zastoja interfejsa kada sloj ima složene definisane radnje | nije prijavljeno | [Commit 9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668](https://github.com/qgis/QGIS/commit/9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668) | Previše rizično |
| Za alat radnji na karti koristi se izraz prikaza umesto sirovih identifikatora objekata | nije prijavljeno | [Commit e304d4d7e3eae0f48f336c7eb34542be6055df5d](https://github.com/qgis/QGIS/commit/e304d4d7e3eae0f48f336c7eb34542be6055df5d) | Nizak prioritet |
| Poboljšanje podešavanja svetala u 3D sceni i ispravka zbunjujućeg interfejsa | nije prijavljeno | [Commit 3019b82100d4fc405f64cebcddf9aaae253c4293](https://github.com/qgis/QGIS/commit/3019b82100d4fc405f64cebcddf9aaae253c4293) | Није доступно |
| Ispravka nemogućnosti izbora objekata sa neispravnim geometrijama | [#38460](https://github.com/qgis/QGIS/issues/38460) | [Commit 22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d](https://github.com/qgis/QGIS/commit/22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d) | Није доступно |
| Kartica metapodataka za slojeve mreže | nije prijavljeno | [Commit 9482b1be70f36f778f6a409847244c5ff8a6a739](https://github.com/qgis/QGIS/commit/9482b1be70f36f778f6a409847244c5ff8a6a739) | Није доступно |
| Ispravka nedostajućih tekstualnih kodeka u Windows instalacijama | [#36871](https://github.com/qgis/QGIS/issues/36871) | [Commit c3ca85e60bec73056bd87c426fd71c8f578363cb](https://github.com/qgis/QGIS/commit/c3ca85e60bec73056bd87c426fd71c8f578363cb) | Previše rizično |
| Ne rasterizovati celu kartu rasporeda samo zato što jedan vektorski sloj nema neprozirnost od 100% | nije prijavljeno | [Commit 2d15a4cfad6c732cf640fbb0eabd625856b643ca](https://github.com/qgis/QGIS/commit/2d15a4cfad6c732cf640fbb0eabd625856b643ca) | Previše rizično |
| Usklađen izgled svojstava sloja mreže sa ostalim tipovima slojeva | nije prijavljeno | [Commit 3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac](https://github.com/qgis/QGIS/commit/3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac) | Није доступно |
| Ubrzavanje algoritma triangulacije mreže izbegavanjem nepotrebnih razdvajanja QVector-a | nije prijavljeno | [Commit 46ef391a7acf10515a11c19b69fafa4548046448](https://github.com/qgis/QGIS/commit/46ef391a7acf10515a11c19b69fafa4548046448) | Није доступно |
| Ne dozvoljavati zadavanje 3D terena kao mreže ili DEM-a bez izbora visinskog sloja; umesto toga prikazati razumljivo upozorenje | nije prijavljeno | [Commit 0d9f1da846c70764fa6840309b5460f713b30e1f](https://github.com/qgis/QGIS/commit/0d9f1da846c70764fa6840309b5460f713b30e1f) | Није доступно |
| Izbegavanje otvaranja prozora 3D podešavanja sa početno neusklađenim izabranim panelom | nije prijavljeno | [Commit 8b6477208f3c34e228734f7c04d32625965c48ed](https://github.com/qgis/QGIS/commit/8b6477208f3c34e228734f7c04d32625965c48ed) | Није доступно |
| Ispravka neprikazivanja menija pri kliku na stavku dodavanja u upravljaču stilovima kada je aktivna kartica skale boja | nije prijavljeno | [Commit a085ce84b81a46896c9f00ee64eccaea63dad29a](https://github.com/qgis/QGIS/commit/a085ce84b81a46896c9f00ee64eccaea63dad29a) | Није доступно |
| Ispravka neuspešnog pravljenja nove skale boja sa prve stranice upravljača stilovima | nije prijavljeno | [Commit 34fb646f7ab69f20072b4d74ebec0595054089d7](https://github.com/qgis/QGIS/commit/34fb646f7ab69f20072b4d74ebec0595054089d7) | Није доступно |
| \[obrada\] Ispravka generisanih slojeva sačuvanih u GeoPackage-u koji uvek prijavljuju 0 objekata | nije prijavljeno | [Commit 0675d99b34ee209a09857dfcba47cb5a92f55154](https://github.com/qgis/QGIS/commit/0675d99b34ee209a09857dfcba47cb5a92f55154) | Previše rizično |
| Ispravka pogrešnog dodeljivanja elemenata obrasca u algoritmu za uvoz georeferenciranih fotografija pri čuvanju rezultata u GPKG | nije prijavljeno | [Commit ff336ade18f4d6b307e4ed0e98fee77ee11a157c](https://github.com/qgis/QGIS/commit/ff336ade18f4d6b307e4ed0e98fee77ee11a157c) | [PR #39563](https://github.com/qgis/QGIS/pull/39563) |
| \[obrada\] Prosleđivanje driverName u QgsVectorLayerExporter kako bi se primenile optimizacije specifične za GPKG pri čuvanju izlaza u GeoPackage | nije prijavljeno | [Commit 501c63feb3887e18da35188062546186d8a767ac](https://github.com/qgis/QGIS/commit/501c63feb3887e18da35188062546186d8a767ac) | Previše rizično |
| Ažuriranje teksta i interfejsa za zamenu koordinatnog referentnog sistema sloja | [#32101](https://github.com/qgis/QGIS/issues/32101) | [Commit 06cfdd9563b15d8fbb27aee94b83d1b15773df77](https://github.com/qgis/QGIS/commit/06cfdd9563b15d8fbb27aee94b83d1b15773df77) | Није доступно |
| Korišćenje odgovarajućeg uređivača SQL koda za pretpregled filtera u svojstvima vektorskog sloja, bez prikazivanja filtera kao onemogućenog | nije prijavljeno | [Commit 0f4270cfe600e77f09db7727bd3ba965be7acb0e](https://github.com/qgis/QGIS/commit/0f4270cfe600e77f09db7727bd3ba965be7acb0e) | Није доступно |
| Ispravka prikaza logičkih literala u dox/PyQGIS dokumentaciji | nije prijavljeno | [Commit 746ee315bd0a4140f6e84617d547cc89103f79aa](https://github.com/qgis/QGIS/commit/746ee315bd0a4140f6e84617d547cc89103f79aa) | Није доступно |
| Ubrzavanje provere geometrije u QGIS-u | nije prijavljeno | [Commit 2a15c3b0a4a631db1b55ac7e46256fdbd89949f9](https://github.com/qgis/QGIS/commit/2a15c3b0a4a631db1b55ac7e46256fdbd89949f9) | Previše rizično |
| \[obrada\] Pravilno odbacivanje vrednosti polja fid pri izvršavanju algoritama sa zastavicom RegeneratePrimaryKey u režimu izmene na mestu | [#37761](https://github.com/qgis/QGIS/issues/37761), [#33816](https://github.com/qgis/QGIS/issues/33816) | [Commit db7b97705967041d4eaca7e7f69cbf49f5692aef](https://github.com/qgis/QGIS/commit/db7b97705967041d4eaca7e7f69cbf49f5692aef) | Previše rizično |
| \[obrada\] Pri prijavi neispravnog objekta navesti i naziv sloja | [#26664](https://github.com/qgis/QGIS/issues/26664) | [Commit a53bb3d49b59a3f814d862f30202ff156f74d6bc](https://github.com/qgis/QGIS/commit/a53bb3d49b59a3f814d862f30202ff156f74d6bc) | Previše rizično |
| Omogućeno proširivanje xls, ods, gpx i pdf fajlova u pregledaču radi popravljanja izvora slojeva tih tipova | nije prijavljeno | [Commit 252976b739527e213f5d1c8c98a345911dfeab32](https://github.com/qgis/QGIS/commit/252976b739527e213f5d1c8c98a345911dfeab32) | Није доступно |
| \[obrada\] Ispravka algoritma „Podeli linijama“ koji može zapasti u beskonačnu petlju | nije prijavljeno | [Commit 05645b320d8547f50a308843e961e343c383036d](https://github.com/qgis/QGIS/commit/05645b320d8547f50a308843e961e343c383036d) | Previše rizično |
| Ne prikazivati upozorenja ni povratne informacije o kaskadnom brisanju kada obrisani pridruženi objekti potiču iz pomoćnog sloja | nije prijavljeno | [Commit 8c79b94fcc14e41d4442a018554e889f81b8e080](https://github.com/qgis/QGIS/commit/8c79b94fcc14e41d4442a018554e889f81b8e080) | Није доступно |
| Ispravka pada panela za poništavanje pri pražnjenju projekta ili zatvaranju QGIS-a | [#38157](https://github.com/qgis/QGIS/issues/38157) | [Commit d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8](https://github.com/qgis/QGIS/commit/d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8) | [Commit 5c97ff66dd90d450a1ec60583da9626c14c9c08c](https://github.com/qgis/QGIS/commit/5c97ff66dd90d450a1ec60583da9626c14c9c08c) |
| Ispravka prečica za kopiranje, lepljenje i izbor svega koje ne rade kada je izabrano stablo slojeva | [#38849](https://github.com/qgis/QGIS/issues/38849) | [Commit 02d7afae3f8699e83efacc781d3266700397d8b8](https://github.com/qgis/QGIS/commit/02d7afae3f8699e83efacc781d3266700397d8b8) | Није доступно |
| Ispravka nepravilnog obojenja izmenjenih i novih objekata u listi objekata | nije prijavljeno | [Commit a195b056624c2fabe231be7c0e96c3d63e052e5b](https://github.com/qgis/QGIS/commit/a195b056624c2fabe231be7c0e96c3d63e052e5b) | Previše rizično / nizak prioritet |
| UVEK učitati dodatak za obradu u alatu qgis_process | [#37989](https://github.com/qgis/QGIS/issues/37989) | [Commit bc0df6d25e929a575d0821208f7d187737d80709](https://github.com/qgis/QGIS/commit/bc0df6d25e929a575d0821208f7d187737d80709) | Није доступно |
| Opcija \--json za alat qgis_process | <https://github.com/paleolimbot/qgisprocess/issues/21> | [Commit fc8d916b8dd444b3edaee3c18ec308e74a9bb91e](https://github.com/qgis/QGIS/commit/fc8d916b8dd444b3edaee3c18ec308e74a9bb91e) | Није доступно |
| Usklađivanje izgleda i ponašanja svih uređivača koda u QGIS-u | nije prijavljeno | (mnogi) | Није доступно |
| Pri pravljenju koordinatnog referentnog sistema iz WKT-a koji sadrži njegov naziv, pravilno koristiti taj naziv za opis QgsCoordinateReferenceSystem | nije prijavljeno | [Commit 9a35b27630982d63101c57c3e3440dcbf1a7786f](https://github.com/qgis/QGIS/commit/9a35b27630982d63101c57c3e3440dcbf1a7786f) | Moguće nakon dodatnog korisničkog testiranja |
| Veliko ubrzanje skripti koje šalju mnogo pojedinačnih zahteva za objekte memorijskom sloju | nije prijavljeno | [Commit 1d2bb41752c51e6c9b84124a1ce1599d3d42b41c](https://github.com/qgis/QGIS/commit/1d2bb41752c51e6c9b84124a1ce1599d3d42b41c) | Previše rizično |
| \[konzola\] Ispravka izuzetka pri izvršavanju skripti | nije prijavljeno | [Commit 5c8013df6129a2bc06d25a98ff20dbf27621bff5](https://github.com/qgis/QGIS/commit/5c8013df6129a2bc06d25a98ff20dbf27621bff5) | Није доступно |
| \[rasporedi\] Ispravka promene veličine višerednih oznaka prema veličini njihovog teksta | nije prijavljeno | [Commit 6829e6351e1dab18f1fa0c0443107eb7617794c7](https://github.com/qgis/QGIS/commit/6829e6351e1dab18f1fa0c0443107eb7617794c7) | Previše rizično |
| Poboljšanje izgleda PyQGIS dokumentacije funkcija koje vraćaju više vrednosti | nije prijavljeno | [Commit 0001ec27a43cbf4c99d1525c3c5f75183e96f5c3](https://github.com/qgis/QGIS/commit/0001ec27a43cbf4c99d1525c3c5f75183e96f5c3) | Није доступно |
| \[obrada\] Pri pozivu processing.run() koristiti opisni izuzetak umesto opšte poruke da nešto nije u redu | nije prijavljeno | [Commit 2207c30a247e5907a12185165b4bd220e255bbdc](https://github.com/qgis/QGIS/commit/2207c30a247e5907a12185165b4bd220e255bbdc) | Previše rizično |
| \[obrada\] Ispravka izvršavanja algoritma „Ukloni izbor“ kroz Python | [#38808](https://github.com/qgis/QGIS/issues/38808) | [Commit ee7bea2305253fd276a69c25bb5d308942dcb190](https://github.com/qgis/QGIS/commit/ee7bea2305253fd276a69c25bb5d308942dcb190) | Previše rizično |
| \[3d\] Ispravka pada kada se oko linijskog objekta ne može napraviti bafer | nije prijavljeno | [Commit f6eed85729a8cbf913155ae16df7499f688ba0fa](https://github.com/qgis/QGIS/commit/f6eed85729a8cbf913155ae16df7499f688ba0fa) | [Commit d4c963e1c2fdc497dba038896caf2b3f975240ff](https://github.com/qgis/QGIS/commit/d4c963e1c2fdc497dba038896caf2b3f975240ff) |
| Ispravka pogrešnog skaliranja prilagođenih obrazaca poteza kada je širina poteza određena podacima | [#39201](https://github.com/qgis/QGIS/issues/39201) | [Commit 03fdc0cd7992a7883183704cd68506f32afe9ca3](https://github.com/qgis/QGIS/commit/03fdc0cd7992a7883183704cd68506f32afe9ca3) | Previše rizično |
| Omogućena promena širine kolona u tabeli transformacije geodetskog datuma | [#39169](https://github.com/qgis/QGIS/issues/39169) | [Commit 1cd5a3358b235f67b6b4d95331ce561e9f8cb715](https://github.com/qgis/QGIS/commit/1cd5a3358b235f67b6b4d95331ce561e9f8cb715) | Није доступно |
| Ispravka pogrešnog prikazivanja podešavanja za neodgovarajuće tipove slojeva u prozoru označavanja | [#39168](https://github.com/qgis/QGIS/issues/39168) | [Commit 2e948884c029c9f79639201943ec4bc36dba3573](https://github.com/qgis/QGIS/commit/2e948884c029c9f79639201943ec4bc36dba3573) | Није доступно |
| \[obrada\] Ispravka prijavljivanja grešaka iz prozora grupne obrade | [#39197](https://github.com/qgis/QGIS/issues/39197) | [Commit 5243a8594cc39540f2c01201415633801a22ff43](https://github.com/qgis/QGIS/commit/5243a8594cc39540f2c01201415633801a22ff43) | Није доступно |
| \[obrada\] Ispravka pada pri preimenovanju uslovne grane u modelaru | [#39053](https://github.com/qgis/QGIS/issues/39053) | [Commit ddae53b7b789467bf17b21d6f4b884e827fbd3c5](https://github.com/qgis/QGIS/commit/ddae53b7b789467bf17b21d6f4b884e827fbd3c5) | Није доступно |
| \[obrada\] Ispravka pada uređivača modela kada podređeni algoritam sadrži skrivene parametre | nije prijavljeno | [Commit f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0](https://github.com/qgis/QGIS/commit/f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0) | Није доступно |
| True i False tretiraju se kao Python ključne reči u uređivaču Python koda | nije prijavljeno | [Commit 5f661045c078b7938550c2c9d0798664c6f65f5a](https://github.com/qgis/QGIS/commit/5f661045c078b7938550c2c9d0798664c6f65f5a) | Није доступно |
| Ne zatvarati QGIS bez upozorenja kada postoje nesačuvane izmene u uređivačima konzolnih skripti | [#38529](https://github.com/qgis/QGIS/issues/38529) | [Commit 9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9](https://github.com/qgis/QGIS/commit/9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9) | Previše rizično |
| Ispravka prevlačenja .py fajla algoritma obrade u QGIS koje više ne pokreće izvršavanje algoritma | nije prijavljeno | [Commit 64bf347d7e1d664fc674c5ca602ce6c4bedecdf9](https://github.com/qgis/QGIS/commit/64bf347d7e1d664fc674c5ca602ce6c4bedecdf9) | Није доступно |
| Ispravka panela dnevnika poruka koji remeti ostale panele u istoj oblasti | [#31955](https://github.com/qgis/QGIS/issues/31955) | [Commit 384f6a1d9257a05eaa58942921c94f1dd4941cd3](https://github.com/qgis/QGIS/commit/384f6a1d9257a05eaa58942921c94f1dd4941cd3) | Previše rizično |
| Pri vraćanju prilagođenog koordinatnog referentnog sistema iz XML-a sačuvati prethodni naziv čak i kada se sistem ne poklapa ni sa jednim postojećim korisnički definisanim sistemom u QGIS profilu | nije prijavljeno | [Commit e6d316ace7031821e04ca625e35f7c2c4d57f639](https://github.com/qgis/QGIS/commit/e6d316ace7031821e04ca625e35f7c2c4d57f639) | Moguće nakon dodatnog korisničkog testiranja |
| Važeće prilagođene koordinatne referentne sisteme nazivati prilagođenim, a ne nepoznatim | nije prijavljeno | [Commit d3833fd8d6c4b4f0673c4c2337044c224675185f](https://github.com/qgis/QGIS/commit/d3833fd8d6c4b4f0673c4c2337044c224675185f) | Moguće nakon dodatnog korisničkog testiranja |
| Poboljšanje performansi prozora grupne obrade sa velikim brojem fajlova | [#38987](https://github.com/qgis/QGIS/issues/38987) | [Commit 776768eb9f4ee2a8d13909b4ced5c175a0d05b3d](https://github.com/qgis/QGIS/commit/776768eb9f4ee2a8d13909b4ced5c175a0d05b3d) | Previše rizično |
| Poboljšanje ponašanja birača koordinatnog referentnog sistema i elemenata transformacije | nije prijavljeno | mnogi | Није доступно |
| \[rasporedi\] Korišćenje standardnog birača koordinatnog referentnog sistema za mrežu karte | [#26548](https://github.com/qgis/QGIS/issues/26548) | [Commit 4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70](https://github.com/qgis/QGIS/commit/4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70) | Previše rizično |
| \[rasporedi\] Pri izboru koordinatnog referentnog sistema stavke karte ne prikazivati zbunjujuću opciju bez sistema na vrhu prozora | nije prijavljeno | [Commit c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad](https://github.com/qgis/QGIS/commit/c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad) | Previše rizično |
| Ispravka pogrešne poruke da sloj nema koordinatni referentni sistem na vrhu mnogih prozora za izbor projekcije | nije prijavljeno | [Commit c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c](https://github.com/qgis/QGIS/commit/c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c) | Previše rizično |
| Ispravka pada pri uređivanju stila i otvaranju projekta | [#38920](https://github.com/qgis/QGIS/issues/38920) | [Commit 67ec244864ca6f9290e1f35a1a0c60b4888fe686](https://github.com/qgis/QGIS/commit/67ec244864ca6f9290e1f35a1a0c60b4888fe686) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/ecf96231aefa5628539f0b63ca313ea8b20c9548 |
| Izbegavanje Qt upozorenja pri prevlačenju objekta koji nije boja preko dugmadi za boje | nije prijavljeno | [Commit fd771bba68da84b1ce8023898b9662b5dc619693](https://github.com/qgis/QGIS/commit/fd771bba68da84b1ce8023898b9662b5dc619693) | Није доступно |
| Ispravka pomeranja položaja GeoPDF objekata pri korišćenju geografskog koordinatnog referentnog sistema u velikim razmerama | [#37755](https://github.com/qgis/QGIS/issues/37755) | [Commit 0b77f187ec5a14651457fd07f306cba2511fb854](https://github.com/qgis/QGIS/commit/0b77f187ec5a14651457fd07f306cba2511fb854) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/b705d29c73e81fe87e2e301c7028e5e659d80364 |
| Ispravka dupliranja metapodataka ograničenja nakon otvaranja svojstava sloja | [#38916](https://github.com/qgis/QGIS/issues/38916) | [Commit 6a002573c00a8a8e11443eaca28b57a8ad6de4c0](https://github.com/qgis/QGIS/commit/6a002573c00a8a8e11443eaca28b57a8ad6de4c0) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/49260b8f1f4b1ddd9a25c7160f32570221f3989e |
| Ispravka PDF izvoza koji obuhvata vektorske informacije van oblasti interesovanja | [#38878](https://github.com/qgis/QGIS/issues/38878) | [Commit f3f226aa69a19b31dd8a1b83c82319528e061cfe](https://github.com/qgis/QGIS/commit/f3f226aa69a19b31dd8a1b83c82319528e061cfe) | Previše rizično |
| \[rasporedi\] Ispravka simbola legende koji ne poštuju razmeru povezane karte kada je veličina simbola zadata u jedinicama karte | [#38326](https://github.com/qgis/QGIS/issues/38326) | [Commit 426ee2120b33a8613f3e476da3c2eba0a00f65d7](https://github.com/qgis/QGIS/commit/426ee2120b33a8613f3e476da3c2eba0a00f65d7) | Није доступно |
| Ne pokušavati upis praznih iscrtanih prstenova i geometrija u GeoPDF izlaze | nije prijavljeno | [Commit 96753cfd1b9e986841158675bda365e585c48c27](https://github.com/qgis/QGIS/commit/96753cfd1b9e986841158675bda365e585c48c27) | Moguće nakon dodatnog korisničkog testiranja |
| Pravilna primena podešavanja velikih slova pri svakoj upotrebi QgsTextRenderer, a ne samo pri označavanju | [#38898](https://github.com/qgis/QGIS/issues/38898) | [Commit e1ca83b2c24c51e7ff67a53278ffd2601c0459be](https://github.com/qgis/QGIS/commit/e1ca83b2c24c51e7ff67a53278ffd2601c0459be) | Previše rizično |
| Ispravka izuzetka u qgis_process list kada je aktiviran pružalac algoritama obrade | [#38862](https://github.com/qgis/QGIS/issues/38862) | [Commit 772181bc16820d7dd5ee8d967355dbdfde5a8efe](https://github.com/qgis/QGIS/commit/772181bc16820d7dd5ee8d967355dbdfde5a8efe) | Није доступно |
| Veliko ubrzanje poziva nekih često korišćenih metoda iz PyQGIS-a | nije prijavljeno | [Commit d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca](https://github.com/qgis/QGIS/commit/d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca) | Previše rizično |
| \[obrada\] Ispravka prikaza pojedinih znakova kao HTML kodiranih u dnevniku obrade | [#37934](https://github.com/qgis/QGIS/issues/37934) | [Commit 965595d25bd0a69875ba8a405d3b365bedfe2a12](https://github.com/qgis/QGIS/commit/965595d25bd0a69875ba8a405d3b365bedfe2a12) | Није доступно |
| Ispravka pogrešnih velikih slova u naslovu prozora za naziv novog rasporeda | nije prijavljeno | [Commit 92d0ec59a1c26c4ac33d35b9e6c93344845eddca](https://github.com/qgis/QGIS/commit/92d0ec59a1c26c4ac33d35b9e6c93344845eddca) | Није доступно |
| Nova opcija pisanja velikog početnog slova svake reči i preimenovanje zbunjujuće opcije velikog prvog slova u prinudno veliko početno slovo | [#16539](https://github.com/qgis/QGIS/issues/16539) | [Commit 484ba6f979cdcaabffe823c72b35b57d1b1c7aad](https://github.com/qgis/QGIS/commit/484ba6f979cdcaabffe823c72b35b57d1b1c7aad) | Није доступно |
| Kategorija Legenda u biračima stilova i čuvanje i vraćanje podešavanja legende u QML-u | [#37683](https://github.com/qgis/QGIS/issues/37683) | [Commit f018252023275f95c167d7f308d05c8819d6db0b](https://github.com/qgis/QGIS/commit/f018252023275f95c167d7f308d05c8819d6db0b) | Previše rizično |
| Ispravka: \[Stil\] Izvoz \--\> Sačuvaj kao QGIS fajl stila sloja treba da omogući izbor kategorija stila i izlaznog formata | [#29145](https://github.com/qgis/QGIS/issues/29145) | [Commit 1ad2e78735e57cef218a7470d7eec645c2f45263](https://github.com/qgis/QGIS/commit/1ad2e78735e57cef218a7470d7eec645c2f45263) | Previše rizično |
| \[pregledač\] Pravilno čuvanje stanja proširenih čvorova pri zatvaranju QGIS-a | nije prijavljeno | [Commit 2eff061bf3cdcb3f36956e43098adfcb0359b5eb](https://github.com/qgis/QGIS/commit/2eff061bf3cdcb3f36956e43098adfcb0359b5eb) | Previše rizično |
| \[pregledač\] GPKG i drugi kontejneri mogu se prevući na kartu radi dodavanja njihovih slojeva | nije prijavljeno | [Commit 0234d4e9e10f3fbb5732f66e00eebd038f502ab0](https://github.com/qgis/QGIS/commit/0234d4e9e10f3fbb5732f66e00eebd038f502ab0) | Previše rizično |
| Ne tražiti koordinatni referentni sistem za anotacione slojeve | [#38739](https://github.com/qgis/QGIS/issues/38739) | [Commit 15975c1d5191933311d81a494d87806f4e73ce57](https://github.com/qgis/QGIS/commit/15975c1d5191933311d81a494d87806f4e73ce57) | Није доступно |
| Ispravka čitanja sačuvanog fajla mape boja kada oznaka stavke sadrži zarez | [#24112](https://github.com/qgis/QGIS/issues/24112) | [Commit 252149375c750d6a8f1ee281c1cc9d03de272170](https://github.com/qgis/QGIS/commit/252149375c750d6a8f1ee281c1cc9d03de272170) | Previše rizično |
| Ispravka nepravilnog vraćanja podešavanja dijagrama pri učitavanju QML fajla | [#35343](https://github.com/qgis/QGIS/issues/35343) | [Commit 4668927ce432b198b3c572535ff234343c5042f5](https://github.com/qgis/QGIS/commit/4668927ce432b198b3c572535ff234343c5042f5) | Previše rizično |
| Ispravka nemogućnosti lepljenja boja iz tekstualnih unosa | nije prijavljeno | [PR #39561](https://github.com/qgis/QGIS/pull/39561) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
