---
HasBanner: false
draft: false
releaseDate: '2014-02-22'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.2
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.2{#changelog22 }
Datum objavljivanja: 2014-02-22

Dnevnik sledećeg izdanja QGIS-a 2.2.0. Naglasak je na doterivanju i performansama: dodate su brojne mogućnosti i unapređenja za ujednačeniji, profesionalniji i, nadamo se, jednostavniji interfejs. Mnogo je rađeno i na uređivaču rasporeda za štampu radi kvalitetnijih kartografskih rezultata.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

Želimo da zahvalimo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade.

QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

Na kraju zahvaljujemo našim zvaničnim sponzorima na neprocenjivoj finansijskoj podršci projektu:
- ZLATNI sponzor: [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- SREBRNI sponzor: [G.A.I.A. mbH, Nemačka](http://www.gaia-mbh.de/)
- SREBRNI sponzor: [Pokrajina Forarlberg, Austrija](http://www.vorarlberg.at/)
- BRONZANI sponzor: [www.molitec.it, Italija](http://www.molitec.it/)
- BRONZANI sponzor: [www.argusoft.de, Nemačka](http://www.argusoft.de)

Aktuelna [lista donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors) prikazuje sve koji su projektu uplatili veće ili manje novčane priloge.

Za doniranje ili sponzorisanje posetite [stranicu o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). QGIS je slobodan softver i nemate obavezu da plaćate. Podrška finansira polugodišnje sastanke programera, održavanje infrastrukture i ispravke grešaka.

{{<table-of-contents >}}
## Opcije aplikacije i projekta
### Mogućnost: Merenje u nautičkim miljama
Moreplovci sada mogu meriti rastojanja u nautičkim miljama. Uključite ih u panelu `Settings -> Options -> Map Tools`.

![image1](images/entries/e1115ca7d43ec24fceaee93f976848583148724f.webp)
## Dobavljači podataka
### Mogućnost: Podrška za relacije jedan prema više
Relacije 1:n sada se definišu u svojstvima projekta. Kada sloj ima relacije, novi element obrasca, na primer pri identifikaciji objekta i otvaranju obrasca, prikazuje povezane entitete. Time se, recimo, prikazuje istorija inspekcija dela cevovoda ili puta. Više o relacijama pročitajte [ovde](http://blog.vitu.ch/10112013-1201/qgis-relations).

![image2](images/entries/0e5e0d1b9dfafe9d64dd5b79866877980f03d099.webp)
### Mogućnost: Alatka za DXF izvoz
U meni `Project` dodata je nova alatka za DXF izvoz

![image3](images/entries/452e7692b5b8d2704b4d31067265eb71986d969f.webp)
### Mogućnost: Lepljenje kao novi vektorski sloj
Čest GIS zadatak je izbor podskupa i izrada novog sloja iz njega. Pored postojećeg `save selection as`, sada možete napraviti datoteku ili memorijski sloj iz sadržaja ostave. Izaberite objekte, kopirajte ih i u `Edit -> Paste features as` izaberite `New vector layer` ili `New memory layer`. Najbolje je što i WKT objekte iz druge aplikacije sada možete nalepiti u QGIS kao novi sloj.

![image4](images/entries/636db14446809f9e284013113a7b881868591ed3.webp)
### Mogućnost: WMS legenda u sadržaju i rasporedu
Pre QGIS-a 2.2 WMS dobavljač nije mogao prikazati legendu u listi slojeva niti u uređivaču rasporeda. QGIS 2.2 rešava oba problema.

Klikom na legendu sloja otvara se okvir sa legendom pune rezolucije. Prikazuje kontekst prema tekućoj razmeri. WMS legenda prikazuje se samo ako server podržava GetLegendGraphic. Rezolucija se menja opcijama prikaza karte i legende.

![image5](images/entries/6e7cd4849824a802558c0e029f605145d5c885aa.webp)
## Digitalizacija
### Mogućnost: Alatka za digitalizaciju ispunjenog prstena
Ova alatka iseca rupe u poligonima i automatski ih ispunjava novim objektima. Ako pri završavanju objekta držite `Ctrl`, atributi se preuzimaju iz nadređenog objekta.

![image6](images/entries/a8c671765578b660cb5d33cca51efa66ecdb17a4.webp)
## Опште
### Mogućnost: Čuvanje poslednjih izraza
Uređivač izraza sada pamti poslednjih 20 korišćenih izraza.

![image7](images/entries/90a6b4d181fb2dc7699402d17c1f31522c4f3409.webp)
### Mogućnost: Lepljenje WKT-a iz ostave
QGIS sada može nalepiti i napraviti novi objekat iz WKT-a u ostavi. Kopirajte WKT i nalepite ga u sloj koji se uređuje. Novi sloj može se izraditi i preko `Edit -> Paste As -> New Memory Layer`
## Uređivač rasporeda karte
### Mogućnost: Unapređenja zebra okvira karte
Sada možete zadati boje okvira `Zebra` elementa karte u uređivaču rasporeda.

![image8](images/entries/682c36e3ac96b491e2e0a99a7ff9d94b9e0dc4e5.webp)
### Mogućnost: Rotiranje elemenata
Svi tipovi elemenata rasporeda sada se mogu rotirati, uključujući razmernike, tabele i legende. Na primer, oznaku možete zarotirati da bolje odgovara rasporedu stranice. Unapređena je i promena veličine rotiranih elemenata.

![image9](images/entries/700e0999552bc2e2bb2cef86ed14240b05f1da4e.webp)
### Mogućnost: Razmera rasporeda i unapređeni lenjiri
Izgled lenjira unapređen je logikom razmere, sitnijim podelama i rotiranim tekstom vertikalnih lenjira. Nova radnja omogućava njihovo skrivanje i prikazivanje. Alatkom `Zoom to 100%` na traci brzo prelazite na prikaz stranice od 100%. Novo polje razmere na statusnoj traci menja uvećanje stranice, a indikator pokazuje tačan položaj kursora u pikselima. Dugmad `Close` i `Help` uklonjena su sa dna prozora radi većeg radnog prostora.

![image10](images/entries/8b148acf4ef24204b42f14ee7cec43d57c87911a.webp)
### Mogućnost: Generisanje world datoteke
U uređivaču rasporeda sada možete izrađivati georeferencirane karte! Izaberite odgovarajući element karte na `Composition tab` i izvezite kartu u PNG. Prateća world datoteka omogućiće učitavanje izvezenog rasporeda u QGIS kao rasterskog sloja.

![image11](images/entries/d5887511afbe8379f9e240c3763f6b68766cac88.webp)
### Mogućnost: Rad sa više stavki
Dodato je istovremeno pomeranje i menjanje veličine više stavki. Pri promeni veličine držite Shift da sačuvate proporcije ili Control za menjanje od središta stavke. Pri pomeranju Shift ograničava kretanje na horizontalno ili vertikalno, a Control privremeno isključuje prijanjanje. Shift sa strelicom pomera sve izabrane stavke većim korakom.
### Mogućnost: Unapređenja atlasa
Sada možete pregledati pojedinačne stranice atlasa koji će biti generisan. U režimu pregleda možete izvesti samo tekuću stranicu i prilagoditi obuhvat ili razmeru za svaki objekat. Podešavanja karte premeštena su u panel svojstava karte, pa atlas sada može kontrolisati više karata. Nova opcija automatski centrira preglednu kartu. Dostupno je i više konteksta za prilagođavanje simbolike prema tome da li je objekat tekući objekat atlasa. Više pročitajte u [ovom članku](http://nathanw.net/2013/12/02/waiting-for-qgis-22-highlighting-current-atlas-feature/).

![image12](images/entries/fe668e5f257efec81db855a91fc7d6febc221261.webp)
### Mogućnost: Bolji izbor stavki
Više stavki bira se prevlačenjem pravougaonika. Shift pri prevlačenju dodaje izboru, Control oduzima, a Alt prelazi na režim izbora unutar pravougaonika. Shift klik na izabranu stavku uklanja je iz izbora. Dodate su prečice i stavke menija za izbor svih stavki, poništavanje i obrtanje izbora. Stavke ispod drugih mogu se izabrati Control klikom ili opcijom „Izaberi sledeću stavku iznad/ispod” u novom meniju Uređivanje.
### Mogućnost: Lakše kretanje kroz rasporede
QGIS 2.2 donosi brojna unapređenja. Točkićem miša zumirate raspored. Posebna alatka za pomeranje omogućava prevlačenje, a držanje razmaknice ili točkića odmah uključuje taj režim. Nova alatka za zumiranje precizno uvećava zadato područje. Režim zumiranja možete uključiti uvek držanjem Control i razmaknice i crtanjem pravougaonika.
### Mogućnost: Bolje stilizovanje stranica i oblika
Pozadina rasporeda sada podržava sve QGIS opcije simbolike, uključujući izvoz sa providnom ili poluprovidnom pozadinom. Pravougaonici, trouglovi i elipse koriste iste opcije kao poligonski slojevi. Pozadina ili oblici mogu koristiti i podešavanja definisana podacima tekućeg objekta atlasa. Dodata je i opcija zaobljavanja uglova pravougaonika.
## QGIS Server
### Mogućnost: Podrška za WCS u QGIS Server-u
QGIS Server već podržava Web Map Service (WMS 1.3.0 i 1.1.1), Web Feature Service (WFS 1.0.0) i WFS sa transakcijama (WFS-T). Novo izdanje omogućava pružanje rasterskih slojeva standardom Web Coverage Service (WCS 1.0.0).

![image13](images/entries/b93abbe00e7a32ffb06144ac839619ab50521e5c.webp)
## Симбологија
### Mogućnost: Podrška za ispunu prelivom
Nova ispuna prelivom omogućava još bolju kartografiju. Brojne opcije daju veliku prilagodljivost primene preliva:
- Ispune sa dve boje ili prelivom
- Početak preliva u odnosu na prikaz karte ili objekat
- Prelivi sa početkom u centroidu objekta
- Konusni, linearni i radijalni prelivi
- Opcije definisane podacima, izrazom ili kolonom tabele, za sva svojstva preliva.

Više o ispunama prelivom pročitajte [ovde](http://nyalldawson.net/2014/01/waiting-for-qgis-2-2-gradient-fills/).

![image14](images/entries/7c4cb6c7ce981ca88b27cd2ae55bc4e503a1234f.webp)
### Mogućnost: Oznake za rastere sa paletom
Rasteri sa fiksnom paletom, poput karata zemljišnog pokrivača, sada mogu imati oznake kategorija u legendi karte i rasporeda.

![image15](images/entries/232d60f2aa3accb19eb4da3a08b75ad4c15d068a.webp)
### Mogućnost: Obrtanje preliva boja
Dijalozima simbolike dodata je opcija za obrtanje preliva prilikom izrade.

![image16](images/entries/3b1e65705f751bb468cc6495267633d613edbe34.webp)
### Mogućnost: Kopiranje i lepljenje u iscrtavaču zasnovanom na pravilima
Desnim klikom na pravilo sada ga možete kopirati i nalepiti kao novo pravilo.

![image17](images/entries/8e69ef57ed6ae838e813d798312d7d1e39913749.webp)
### Mogućnost: Uopštavanje objekata u hodu
QGIS 2.2 podržava uopštavanje objekata u hodu, koje ubrzava iscrtavanje mnogo složenih objekata u sitnim razmerama. Uključuje se i isključuje u podešavanjima sloja, a globalno podešavanje omogućava podrazumevano uključivanje za nove slojeve. **Napomena:** Ponekad nastaju artefakti, poput pukotina između poligona i netačnog iscrtavanja pomerenih slojeva simbola.

![image18](images/entries/baa801841f58883d93d0ea6ecb5363da963e4ee2.webp)
### Mogućnost: Tačke oslonca slojeva markera
Pri definisanju markera, na primer SVG simbola tačkastog sloja, sada možete zadati deo slike koji odgovara tački oslonca. Tako donji levi ugao slike može se poklapati sa položajem objekta. Svojstvima `data defined properties` ovo se može određivati tokom iscrtavanja prema atributu tabele ili proizvoljnom izrazu.

![image19](images/entries/ecac63dad2e0da0702b2fe5bc361d68f0c0c6a0f.webp)
### Mogućnost: Tematske karte zasnovane na izrazima
Kategorisane i stepenovane tematske karte sada se mogu izrađivati prema rezultatu izraza. Izbor atributa u svojstvima vektorskog sloja proširen je uređivačem izraza. Više nije potrebno upisivati klasifikacioni atribut u novu kolonu kada je kombinacija više polja ili formula.

![image20](images/entries/cc5cad88da77d1868e394a115606f4b1e6ee8c29.webp)
### Mogućnost: Izrazi za veličinu i atribute dijagrama
Izraz sada može definisati veličinu i atribute QGIS dijagrama. Više informacija nalazi se u zahtevu [Pull 1039](https://github.com/qgis/QGIS/pull/1039)

![image21](images/entries/547b5058efeca906c00ee65ee2504f2669ff52f9.webp)
### Mogućnost: Pravilo Else u iscrtavaču zasnovanom na pravilima
Iscrtavač sada podržava pravilo ELSE koje se izvršava ako nijedno drugo pravilo na istom nivou ne odgovara. Može biti ugnježđeno kao i ostala pravila.

Primer:

| `type = 'water' (style grey)` | `ELSE (style red)`

![image22](images/entries/4c38bdd63e64274d22e6a57a6541920ed47bc4be.webp)
### Mogućnost: Unutrašnji potez poligona
Potezi poligona sada se mogu ograničiti na njegovu unutrašnjost, tako da ne prelaze u susedni poligon.

Više informacija nalazi se u [drugom delu ovog članka](http://nyalldawson.net/2014/01/qgis-two-neat-features-in-2-2/).

![image23](images/entries/81597f0bc2b848fe39e078a2684c57d44fbda79d.webp)
## Korisnički interfejs
### Mogućnost: Bolji dijalozi svojstava
Glavni meniji svih dijaloga svojstava ažurirani su bočnom trakom obrnute boje. Promena je estetska, ali olakšava prepoznavanje trenutnog konteksta dijaloga.

![image24](images/entries/9d817847f89a3ea7836f86ddff3317040543a78f.webp)
### Mogućnost: Unapređenja dijaloga izraza
Iskusni korisnici sada mogu sakriti dugmad operatora. Dodate su razdelne trake između liste funkcija i pomoći, kao i između izraza i liste funkcija. Detalji su u [izvornom zahtevu za izmenu](https://github.com/qgis/QGIS/pull/1073).

![image25](images/entries/150ae30a6d905e008131c28e4befe862f1bf8ed6.webp)
### Mogućnost: Nove prečice tastature
Prečice su ažurirane radi efikasnijeg obavljanja ponavljajućih zadataka.
- `ctrl-d` - uklanjanje izabranih slojeva iz sadržaja
- `>` - izbor sledećeg temena u alatki za čvorove
- `<` - izbor prethodnog temena u alatki za čvorove
- `Delete` ili `Backspace` - brisanje izabranih objekata, uz mogućnost poništavanja, ili čvora pri radu alatkom za čvorove.
- `F5` osvežava prikaz karte, umesto ctrl-r

Više detalja nalazi se u [prijavi 9094](http://hub.qgis.org/issues/9094) i [zahtevu za izmenu 1010](https://github.com/qgis/QGIS/pull/1010).

![image26](images/entries/e8766bfccf2da60b09acde28f5d766eb3d76cec9.webp)

{{<content-end >}}
