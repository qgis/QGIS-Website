---
HasBanner: false
draft: false
releaseDate: '2016-07-08'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.16
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.16{#changelog216 }
![image1](images/projects/b4bbe21d5002a4b73ba27f5abf4e4aaea61d161f.png)

Datum objavljivanja: 2016-07-08

Ovo je dnevnik sledećeg izdanja QGIS-a, verzije 2.16.0 „Nødebo”. Odeljenje za geonauke i upravljanje prirodnim resursima Koledža za šumarstvo i predeo u Nødebu bilo je domaćin Prve međunarodne QGIS konferencije i sastanka programera u maju 2015.

**Ovo nije dugoročno podržano izdanje**

Ovo izdanje nije označeno kao dugoročno podržano (LTR). Korisnicima koji žele verziju QGIS-a koja se ne menja i dobija ispravke najmanje godinu dana preporučujemo aktuelno LTR izdanje 2.14, koje izlaskom QGIS-a 2.16 postaje naše zvanično LTR izdanje.

**Nove mogućnosti u QGIS-u 2.16 „Nødebo”**

Ako prelazite sa QGIS-a 2.14, u ovom izdanju naći ćete mnogo novih mogućnosti. Preporučujemo da pogledate dnevnike izmena [prethodnih izdanja](https://www.qgis.org/en/site/forusers/visualchangelogs.html), jer QGIS 2.16 uključuje i sve njihove mogućnosti.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

[![Predstavljamo Nødebo](images/pronouncingnodebo.png)](http://www.youtube.com/watch?v=GKg2SHmBExs)

Izgovor naziva Nødebo\...

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i sponzori. Aktuelni spisak donatora koji su projektu uplatili veće ili manje novčane priloge nalazi se na [listi donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Ako želite da postanete zvanični sponzor projekta, dodatne informacije potražite na [stranici o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponzorisanje pomaže finansiranje polugodišnjih sastanaka programera, održavanja infrastrukture i ispravljanja grešaka. Potpuna lista sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

QGIS je slobodan softver i nemate obavezu da plaćate korišćenje. Želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo. Ako možete da podržite QGIS, možete [![donirati ovde](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html).

{{<table-of-contents >}}
## Sponzori QGIS verzije 2.16.0
Godišnje dobijamo podršku i od različitih organizacija koje cene naš rad i žele da omoguće trajan razvoj projekta. Navodimo ih u nastavku uz zahvalnost!

{{<fund type="changelog" >}}
## Опште
### Mogućnost: Kopiranje objekata u GeoJSON formatu
Prethodno podešavanje za uključivanje WKT-a pri kopiranju objekata zamenjeno je izborom „Običan tekst, samo atributi”, „Običan tekst, WKT geometrija” i novom opcijom „GeoJSON”. Kada je izabran GeoJSON, kopiranje objekata u QGIS-u stavlja njihovu GeoJSON tekstualnu predstavu u ostavu, radi lakog nalepljivanja u druge aplikacije ili JavaScript kod. Podešavanje je u `Settings -> Options -> Data Sources -> Copy features as`.

![image95](images/entries/826068a22b7e7d472720f2404e293fc81de32850.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Čuvanje prostornih obeleživača u projektnim datotekama
Pri izradi prostornog obeleživača sada možete izabrati čuvanje u aktivnoj projektnoj datoteci. Pomerite prikaz panela obeleživača vodoravno da pronađete polje za uključivanje ove mogućnosti.

![image96](images/entries/fe01b36ab39b8cc21e6ec875c4baadc890cf6519.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Stéphane Brunner](http://www.camptocamp.com/)
### Mogućnost: Podrška za GNSS GNRMC poruke
QGIS sada može obrađivati satelitske podatke GLONASS-a (redove \$GN\*) za preciznije određivanje položaja pomoću spoljnih GPS/GNSS prijemnika.

![image97](images/entries/9d13c0c632da1e70199f035ce5a186c018da2cef.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Ondřej Fibich
### Mogućnost: Direktno lepljenje GeoJSON objekata u QGIS
QGIS obrada ostave sada prepoznaje mnoge dodatne tekstualne formate, uključujući ugrađenu podršku za GeoJSON kolekcije objekata. Možete direktno kopirati i nalepiti GeoJSON tekst u QGIS i automatski ga pretvoriti u QGIS objekte i geometrije.

![image98](images/entries/b649df59dc031b26896e9bba2e20c8380081b741.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Unapređenja oblačića karte
- Vidljivost oblačića karte sada se čuva između sesija
- Oblačići karte sada mogu prikazivati HTML sadržaj, uključujući slike, video-snimke i URL veze

![image99](images/entries/96467c2c86ede6392190f021d266ee0e7ed6cbb5.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [OPENGIS.ch GmbH](http://www.opengis.ch)

Ovu mogućnost razvio je [Marco Bernasocchi (OpenGIS.ch)](http://www.opengis.ch)
### Mogućnost: Desktop MIME ikonice za QGIS tipove datoteka
Sada je lakše prepoznati i razlikovati QGIS tipove datoteka u upravljaču datotekama operativnog sistema. Desktop MIME ikonice dostupne su za sledeće tipove:
- \*.qgs - QGIS projektna datoteka
- \*.qml - datoteka podešavanja sloja
- \*.qlr - datoteka definicije sloja
- \*.qpt - datoteka šablona rasporeda

![image100](images/entries/9161a4c36a0149b32cd18119954ac32ce42788a6.PNG.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Alexandre Neto](https://gisunchained.wordpress.com/)
## Korisnički interfejs
### Mogućnost: Lupa prikaza karte
QGIS-u je dodata lupa koja omogućava uvećavanje karte pri zadatoj razmeri. Možete uvećati prikaz bez promene razmere, radi lakšeg preciznog podešavanja položaja oznaka i simbola. U podešavanjima se može zadati i podrazumevano uvećanje, što je veoma korisno za ekrane visoke rezolucije!

![image41](images/entries/4991ffccebf8da94cd01acc1139f52d389731549.gif)

Razvoj ove mogućnosti finansirao je [projekat QWAT](https://github.com/qwat)

Ovu mogućnost razvio je [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Mogućnost: Unapređenja zumiranja karte
QGIS 2.16 unapređuje način uvećavanja i umanjivanja prikaza karte.
- Držanje tastera `Ctrl` pri zumiranju točkićem miša sada omogućava finije zumiranje. Time se ponašanje prikaza usklađuje sa uređivačem rasporeda.
- Pritisak na `Ctrl++` ili `Ctrl+-` odmah uvećava ili umanjuje prikaz karte
- Kada su određene alatke karte aktivne, možete zumirati kao na veb kartama: držite `Shift` i prevucite pravougaonik da biste uvećali to područje. Dostupno je za alatke koje nisu namenjene izboru, jer one koriste Shift za dodavanje izboru, kao i za alatke uređivanja.

![image42](images/entries/5817785cf3d18db78669c2eb2c2be0cf606c3783.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Preuređen interaktivni uređivač preliva
Uređivač preliva prerađen je sa interaktivnim kontrolama za jednostavnije izmene. Dijalog sada sadrži i interaktivni grafikon za menjanje kontrolnih tačaka preliva preko HSV ili RGB vrednosti. Novi uređivač omogućava:
- prevlačenje kontrolnih tačaka boje
- dodavanje nove tačke dvostrukim klikom
- brisanje izabrane tačke tasterom Delete
- pomeranje izabrane tačke strelicama, uz veći pomeraj kada se drži Shift
- prevlačenje boje na vidžet radi dodavanja nove tačke

![image43](images/entries/dca557436392cf51e05a0c77fa915b5e94013d2c.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Izbor podrazumevanog prikaza dijaloga atributa
U prethodnim verzijama dijalog atributa uvek se otvarao u tabelarnom prikazu. Sada možete izabrati podrazumevani tabelarni prikaz, prikaz obrasca ili pamćenje poslednjeg korišćenog prikaza.

![image44](images/entries/53f72a9cf1bf32d73eb5174c37e54c60002b9707.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Unapređenja iskačućih kalendara
Današnji datum sada je istaknut u iskačućim kalendarima, što olakšava izbor datuma u odnosu na tekući dan.

![image45](images/entries/83b0414698c309c7afacb9da1b01370cff94497d.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Unapređeni birači boja
Padajući meniji dugmadi za boju sada prikazuju kružni birač, koji omogućava veoma brze izmene boja.

![image46](images/entries/1f485fa58f218aa481acf0c118907a1cd60fd682.gif)

Ovu mogućnost razvio je [Nathan Woodrow](http://nathanw.net)
### Mogućnost: Kopiranje sadržaja ćelije tabele atributa
Nova stavka `Copy cell content` dostupna je u meniju koji se otvara desnim klikom na ćeliju tabele atributa. Klikom se sadržaj ćelije kopira u ostavu, bez obzira na tip vidžeta.

![image47](images/entries/968170742ce1d075c6ab1c462e682ea4fd8c5225.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Mogućnost: Unapređena HiDPI podrška
Korisnici HiDPI ekrana primetiće bolji interfejs, jer je nastavljeno prilagođavanje ikonica SVG slikama. Od QGIS-a 2.16 sve trake alatki podržavaju HiDPI.

![image48](images/entries/e60e55de87e8d2558134f9c9552ef41295642217.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Bolje ponašanje alatki za izbor na karti
Ponašanje alatki za izbor na karti dorađeno je sledećim promenama:

Za izbor klikom i prevlačenjem:
- držanje `Shift` = dodavanje izboru
- držanje `Ctrl` = oduzimanje od izbora
- držanje `Ctrl+Shift` = presek sa tekućim izborom
- držanje `Alt`, koji se može kombinovati i sa `Shift`/`Ctrl`, menja režim izbora iz „preseca” u „potpuno sadrži”

Za izbor jednim klikom:
- držanje `Shift` ili `Ctrl` = promena izabranosti objekta, odnosno dodavanje tekućem izboru ili uklanjanje iz njega

Ova promena usklađuje ponašanje prikaza karte sa drugim aplikacijama za dizajn i sa uređivačem rasporeda.

![image49](images/entries/4688ab87c97f9c773a62e3c1d5ceaa615cab8b0e.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Ažuriranja dokumentacije
### Mogućnost: Dokumentacija za QGIS 2.14
Pošto sada postoji automatsko otvaranje prijave u skladištu dokumentacije za svaku novu QGIS mogućnost, sigurni smo da su sve nove mogućnosti obuhvaćene dokumentacijom.

Tim za dokumentaciju intenzivno je radio na tri izdanja QGIS-a: 2.10, 2.12 i 2.14, pa je dokumentacija ažurna za trenutno dugoročno podržano izdanje. Za četiri meseca dokumentovano je oko 180 novih mogućnosti.

Ako smatrate da neke mogućnosti nedostaju u dokumentaciji, slobodno otvorite prijavu, napišite kratak opis ili, još bolje, pošaljite dopunu.

Tim je unapredio i smernice za dokumentaciju kako bi novim autorima olakšao doprinošenje i pomogao prevodiocima.

Tim za dokumentaciju će narednih meseci intenzivno raditi na dokumentovanju trenutnog stabilnog izdanja QGIS-a 2.16.

![image51](images/entries/3d6aea22a76278945fcbaebcb6e959c6f4f8790e.png.400x300_q85_crop.webp)

Pogledajte prekretnice za 2.10, 2.12 i 2.14 da vidite sav urađeni posao na dokumentaciji:
- <https://github.com/qgis/QGIS-Documentation/milestone/5>
- <https://github.com/qgis/QGIS-Documentation/milestone/4>
- <https://github.com/qgis/QGIS-Documentation/milestone/3>

### Mogućnost: Dokumentacija sistema autentifikacije u korisničkom priručniku
Mogućnosti sistema autentifikacije uvedene u ranijim verzijama QGIS-a, 2.12 i 2.14, sada su potpuno opisane u korisničkom priručniku, što znatno doprinosi razumevanju i usvajanju sistema.

![image50](images/entries/2408c7661583ab3114123624225f8f8422c634a3.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Boundless](http://boundlessgeo.com/)

Ovu mogućnost je razvio Larry Shaffer
## Симбологија
### Mogućnost: Sloj simbola strelice
Sloj simbola „strelica” omogućava crtanje pravih ili zakrivljenih strelica iz linijskog sloja.

U zakrivljenom režimu čvorovi linijskog sloja služe kao kontrolne tačke kružnih lukova. Strelice se mogu ispuniti bilo kojim postojećim QGIS stilom ispune. Opcije omogućavaju izbor tipa strelice, sa jednom ili dve glave, pune ili polovične, njene širine, koja može biti promenljiva, i veličine glava.

![image52](images/entries/000cc7827fe96aa72aedb646e6497cc69a050396.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/) i Andreas Neumann

Ovu mogućnost razvio je [Hugo Mercier](http://oslandia.com/)
### Mogućnost: Novi tip sloja simbola „Ispunjeni marker”
Ispunjeni marker je sličan jednostavnom sloju simbola markera, ali za iscrtavanje koristi podsimbol ispune. Time se za markere mogu koristiti svi postojeći stilovi ispune i konture, na primer preliv i ispuna prema udaljenosti od ivice.

![image53](images/entries/6107e2a6192e6d459fce2f0a1d9da99680dc53b0.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi simboli pristupačnosti i slabovidosti
U QGIS zbirci SVG simbola sada su dostupni dodatni simboli pristupačnosti i slabovidosti.

![image54](images/entries/7f6fc338b6f85fb59cd6e5e79b27899724e1c33e.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Novi jednostavni simboli markera
- polukrugovi, trećine i četvrtine kruga
- markeri u obliku polovine trougla
- ispunjeni krst i šestougaoni markeri
- elipsasti marker u obliku romba

![image55](images/entries/e5f7ea942c155a0a8dff05c60aca0f299907ee02.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Iscrtavač „Bez simbola”
Novi iscrtavač „Bez simbola” u QGIS-u 2.16 ne crta simbole objekata, ali i dalje prikazuje oznake, dijagrame i druge elemente koji nisu simboli.

Izbor je i dalje moguć na sloju u prikazu karte, a izabrani objekti prikazuju se podrazumevanim simbolom. Prikazuju se i objekti koji se uređuju.

Ovo je praktična prečica za slojeve na kojima želite samo oznake ili dijagrame, bez potrebe da za to pravite potpuno providne ispune i konture. Naslov možda ne zvuči korisno, ali prečica je veoma praktična!

![image56](images/entries/4e02691b64446f5a36f4faf3cc4906726cf57aad.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Veća kontrola iscrtavanja tačaka centroidne ispune
Dodata je opcija koja određuje da li se marker iscrtava na svim delovima ili samo jednom delu višedelnih objekata.

![image57](images/entries/1a5e1daeefff5beb028c3230fffd86624974acea.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Konture simbola fontovskih markera
Fontovski markeri sada mogu imati konturu, koja dodatnom bojom oko simbola poboljšava vidljivost. Znakovi fontova koji podržavaju emotikone mogu poslužiti kao lepi markeri uz debelu konturu.

![image58](images/entries/be266e3dace9cc7011bfea6bab34ee8e4ade414e.jpeg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Stil spoja kontura jednostavnih, elipsastih i fontovskih markera
Korisnici sada mogu menjati stil spoja kontura jednostavnih, elipsastih i fontovskih markera radi finog podešavanja simbolike.

![image59](images/entries/c6b3a2f051a8c4e3f82c5cb6a995ae150acccb4b.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Nova alatka za interaktivno podešavanje pomeraja simbola tačke
Omogućava podešavanje pomeraja tačke kada je povezan sa poljem preko definisanja podacima. Polje pomeraja treba da bude tekstualno. Alatka je na traci `Advanced digitizing`, u grupi sa alatkom `Rotate Point Symbols`. Primer je u priloženoj animaciji. Pri naknadnim izmenama pomeraja prevlačite od izvornog markera temena tačke, a ne od trenutnog položaja simbola na karti.

![image60](images/entries/56a9953a6923d6b9b481b099a5a9dfec0146ba90.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Panel stilova
Panel stilova je novi, znatno efikasniji način upravljanja stilovima slojeva u QGIS-u. Podržava trenutni pregled izmena, potpuno poništavanje i ponavljanje radnji i manje prekidanja toka rada pri pripremi kartografskog prikaza. Detaljan pregled nalazi se u člancima [panel stilova, prvi deo](https://nathanw.net/2016/06/25/improving-you-styling-with-the-qgis-style-dock-part-1/) i [panel stilova, drugi deo](https://nathanw.net/2016/06/29/qgis-style-dock-part-2-plugin-panels/).

![image61](images/entries/92389e4750d63c3842286fa43fe5ef2214f7c6dd.gif)

Ovu mogućnost razvio je [Nathan Woodrow](https://nathanw.net/)
## Postavljanje oznaka
### Mogućnost: Alatke oznaka na karti sada rade sa oznakama zasnovanim na pravilima
U prethodnim verzijama QGIS-a kod oznaka zasnovanih na pravilima nije bilo moguće interaktivno postavljati i rotirati oznake alatkama karte. Sada je to podržano.

![image62](images/entries/fffc27648a04732d7d051734705ccef544b24fba.gif)

Ovu mogućnost razvio je Martin Dobias
## Дијаграми
### Mogućnost: Stavke legende za veličinu dijagrama
Svojstvima dijagrama dodata je kartica „Legenda”, koja uključuje i isključuje postojeću legendu atributa i novu legendu veličine. Simbol markera u legendi veličine može se podesiti.

![image63](images/entries/eb51ab12f096acf0422786510fc15324060fe9e1.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [ADUGA](http://www.aduga.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Izbor jedinice širine konture
Sada je dostupan izbor jedinice širine konture. Tako dijagram zadat u jedinicama karte može rasti i smanjivati se prema razmeri, a zadržati stalnu širinu konture u milimetrima.

![image64](images/entries/932c792c43a94b8236ea803ae334c1a3d9f447ef.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Dijagrami se ponašaju kao oznake i njima se upravlja sa trake alatki
Prvobitna traka alatki za oznake omogućavala je:
- podešavanje opcija oznaka tekućeg sloja
- isticanje pričvršćenih oznaka zelenom bojom na sloju koji se uređuje, a inače plavom
- pričvršćivanje i oslobađanje oznaka
- pomeranje, prikazivanje i skrivanje oznaka

Sada je na traci oznaka dostupna nova alatka za podešavanje svojstava dijagrama tekućeg sloja. Sve navedene alatke u potpunosti rade i sa dijagramima.

![image65](images/entries/eb337b7d02cd7ecb923134de80a63aa62c3e8bb8.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Приказивање
### Mogućnost: Nove opcije pojednostavljivanja u hodu
Korisnik može izabrati algoritam lokalnog pojednostavljivanja za brže iscrtavanje geometrija. QGIS sada nudi tri algoritma:
- Rastojanje, podrazumevani algoritam i jedini dostupan u prethodnim izdanjima
- SnapToGrid
- Visvalingam

Ovom promenom lokalno pojednostavljivanje u hodu premešteno je iz klasa dobavljača i iteratora u kod za iscrtavanje. Time se izbegavaju situacije u kojima pojednostavljivanje menja geometriju dobijenu od vektorskih dobavljača i utiče na simboliku zasnovanu na pravilima ili izrazima. To je važno za izraze koji koriste geometriju objekta, na primer za izračunavanje površine: proračun mora koristiti izvornu geometriju, a ne pojednostavljenu.

![image66](images/entries/9460e7d5f10a8c89697cef1f80674ca30d1c3aef.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Alvaro Huarte](https://es.linkedin.com/in/alvarohuarte)
### Mogućnost: Klasifikacija rasterskih slojeva prema kvantilima
Opcija se nalazi za jednokanalne pseudokolorne rastere u dijalogu klasifikacionog režima `mode`.

![image67](images/entries/844d12273c1d3d42e5f1b20367e92bc1144b77fe.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Piers Titus van der Torren
### Mogućnost: Dinamički iscrtavač senčenog reljefa
QGIS 2.16 ima novi rasterski iscrtavač koji dinamički izrađuje senčeni reljef iz digitalnog modela visina.

![image68](images/entries/62f9492d1949677e316625b415ec732e63fcd3ec.gif)

Ovu mogućnost razvili su Asger Skovbo Petersen i Nathan Woodrow
## Дигитализација
### Mogućnost: Ponavljano zaključavanje ograničenja
Kada je uključeno, ponavljano zaključavanje ne poništava se automatski dodavanjem nove tačke. Korisno je kada isto ograničenje važi za više tačaka, na primer za temena uvek udaljena 50 metara. Dostupno je u panelu `Advanced Digitizing Panel`.

![image69](images/entries/f7dced55540bf500c4d9ca5a0efa9bef617c86e5.gif)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Produžavanje linijskih geometrija alatkom za preoblikovanje
Alatka za preoblikovanje sada omogućava produžavanje linijskih nizova započinjanjem preoblikovanja od početne ili krajnje tačke linije.

![image70](images/entries/52726f3b8cd8b62d63a32b9628dd8d3cef53172c.gif)

Ovu mogućnost razvio je Martin Dobias
### Mogućnost: Tolerancija segmentacije
Dodata je podrška za zadavanje tolerancije segmentacije, kao najvećeg ugla ili najvećeg odstupanja. Podešavanje kontroliše iscrtavanje kružnih lukova. Što je manji najveći ugao u stepenima ili odstupanje u jedinicama karte, koristiće se više pravih segmenata. Opcija je u `Settings -> Options -> Rendering -> Curve Segmentation`.

![image71](images/entries/c86e3cd9ebab19e1581568eb5804c69ba279787d.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Marco Hugentobler
## Upravljanje podacima
### Mogućnost: Nove opcije podešavanja tabele atributa
- Promena redosleda kolona tabele atributa kroz dijalog „Organizuj kolone”, dostupan desnim klikom na zaglavlje polja; redosled se menja prevlačenjem
- Dodavanje nove kolone sa dugmadima za pokretanje radnje prema izabranom objektu
- Skrivanje kolona tabele atributa desnim klikom na zaglavlje polja
- QGIS sada pamti širinu svih kolona kojima je promenjena veličina

![image72](images/entries/4ac86473163c0b1e322343de1e4013262c2492ce.gif)

Razvoj ove mogućnosti finansirali su [kanton Cug, Švajcarska](http://geo.zg.ch/) i [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvili su [Stéphane Brunner (Camptocamp)](http://www.camptocamp.com/) i [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Mogućnost: Više kolona u obrascima atributa
U uređivaču sa prevlačenjem korisnik može zadati na koliko kolona se raspoređuju polja.

Za uključivanje više kolona na kartici „Polja” u svojstvima sloja:
- Proverite da koristite režim uređivača obrasca sa prevlačenjem
- Dvaput kliknite na kontejnere, poput kartica ili grupa
- Pojaviće se mali dijalog za izbor broja kolona

Redosled je prva kolona, druga kolona, n-ta kolona, sledeći red i tako dalje.

![image73](images/entries/f8297ba9ee600c3d41114db96f56b00bb278ba4e.gif)

Razvoj ove mogućnosti finansirao je [Canton of Zug, Switzerland](http://geo.zg.ch/)

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch/)
### Mogućnost: Kontrola atributa za izvoz pri čuvanju vektorskog sloja
Dodata su polja za potvrdu kojima birate atribute za izvoz, kao i opcija upisa prikazanih umesto sirovih vrednosti. Korisna je kod slojeva sa relacijama kada želite tekstualnu vrednost umesto numeričkog identifikatora.

Zavisno od formata, prikazana vrednost je podrazumevano uključena, na primer za tabelarne formate ODF, XLSX i CSV/Tekst.

![image74](images/entries/1c9b2b234c1ccb7a1b92af1f5856817f65dc70f1.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti delimično je finansirao [kanton Cug, Švajcarska](http://geo.zg.ch/)

Ovu mogućnost razvili su Jürgen Fischer, Even Rouault
### Mogućnost: Prikaz obrasca sa bočnom kolonom koja se može sortirati
U režimu obrasca tabele atributa postoji bočna kolona za direktan prelazak na određeni objekat. Do ovog izdanja nije se mogla sortirati, pa se za to moralo preći u tabelarni prikaz i vratiti. Sada objekte možete direktno sortirati prema pregledu atributa u bočnom panelu, izborom funkcije sortiranja na padajućem dugmetu izraza iznad bočne kolone.

![image75](images/entries/3d6b97523db9d4389e5dbac8f0befb10d9d8f020.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Canton of Zug, Switzerland](http://geo.zg.ch/)

Ovu mogućnost razvio je [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)
### Mogućnost: Prečica za dodavanje vrednosti u vidžetu reference relacije
Vidžet reference relacije unapređen je za brže proširivanje lista povezanih vrednosti. Ako se u njegovim svojstvima, dostupnim na kartici „Polja” svojstava sloja, uključi „Dozvoli dodavanje novih objekata”, desno se pojavljuje zeleno dugme plus. Ono otvara dijalog povezane tabele u režimu novog zapisa, gde se dodaje novi unos.

![image76](images/entries/5788b370bc8535629699d8b69656335974ca6feb.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Canton of Zug, Switzerland](http://geo.zg.ch/)

Ovu mogućnost razvio je [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)
### Mogućnost: Unapređenja DXF izvoza
Dodata je podrška za oznake zasnovane na pravilima, rotirane simbole i izvoz 3D geometrija.

![image77](images/entries/8a21b400f4e417df6e25f32c8b23191f1ff83628.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: Vidžeti najvišeg nivoa u uređivaču sa prevlačenjem
Sada je moguće postaviti vidžete direktno na obrazac u uređivaču sa prevlačenjem. Obrazac zato može postojati i bez kartica.

![image78](images/entries/720df275d40a2d527f2492bde7db4dcdc94fc3da.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch)
### Mogućnost: Izbor i filtriranje pomoću obrasca
U QGIS-u 2.16 dijalogu tabele atributa dodat je režim za pretraživanje i filtriranje objekata. Uključivanjem preko dugmeta na traci alatki ili kombinacijom `CTRL+F`, dijalog prelazi u prikaz obrasca i svi vidžeti zamenjuju se svojim varijantama za pretragu.

Uz svaki vidžet nalazi se dugme sa opcijama za pretragu i filtriranje tog polja, poput „jednako”, „nije jednako”, „je NULL” i „veće od”, prilagođenim tipu polja i vidžeta.

Pri dnu obrasca pojavljuju se nova dugmad za izbor odgovarajućih objekata, uz dodavanje, uklanjanje ili izbor unutar tekućeg izbora, ili za filtriranje tabele, uz dodavanje postojećem filteru ili njegovo dalje sužavanje.

Režim je dostupan i kroz novu opciju „Izaberi po vrednosti”, ili pritiskom na F3 kada je sloj izabran.

![image79](images/entries/481596921dd3e432cb4414b42e17fce6e7d9e84c.gif)

Razvoj ove mogućnosti finansirali su SIGE, grad Uster i grad Morges

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Izrada GeoPackage slojeva
Format [GeoPackage](http://www.geopackage.org) je otvoreni standard za prostorne podatke koji vredi razmotriti kao zamenu za ESRI Shapefile. Rešava mnoge nedostatke shapefile formata, uključujući ograničenja broja i širine polja. U QGIS-u 2.16 novi GeoPackage lako se izrađuje preko trake `Layer` i menija `Layer -> Create Layer`.

![image80](images/entries/34cfb4a4532464ab1983e561228a9a16d16dfd54.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Even Rouault
### Mogućnost: Ograničenja u vidžetima
U prethodnim verzijama nije bilo moguće proveriti ispravnost vrednosti koje korisnik unosi za atribute objekta. Sada se za svaki vidžet obrasca atributa sloja može zadati ograničenje pomoću QGIS izraza, na primer `"min_population" > 50000`. Dostupno je i polje „Nije NULL”, kojim se zahteva unos vrednosti. Može se dodati opis koji korisniku pomaže kada ograničenje nije ispunjeno.

Ograničenja se proveravaju tokom uređivanja objekta. Svako ograničeno polje ima oblačić sa izrazom, rezultatom provere i opisom ograničenja. Na vrhu obrasca prikazuje se i traka poruke sa pregledom polja koja ne zadovoljavaju uslove.

![image81](images/entries/ab562b71015b29b17a6b86e8e3c5f71838e25d50.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su [projekat QWAT](https://github.com/qwat) i [kanton Cug, Švajcarska](http://geo.zg.ch/)

Ovu mogućnost razvili su [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch) i [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Mogućnost: Istovremeno uređivanje atributa više objekata
Ova promena omogućava istovremeno uređivanje atributa više objekata. Uključuje se novim dugmetom za višestruko uređivanje u režimu obrasca tabele atributa. Postoji i prečica `Edit -> Modify Attributes of Selected Features` za uređivanje više izabranih objekata.

U ovom režimu promene vrednosti važe za sve izabrane objekte. Uz svaki vidžet uređivača pojavljuju se novi vidžeti koji prikazuju stanje višestrukog uređivanja i omogućavaju vraćanje izmena po poljima.

Izmene čine jedinstvenu komandu uređivanja, pa poništavanje vraća atribute svih izabranih objekata odjednom.

Višestruko uređivanje dostupno je samo za automatske obrasce i obrasce sa prevlačenjem; prilagođeni UI obrasci nisu podržani.

![image82](images/entries/d0d864bec8d2ec5bd1fa12e48ad7268a30455c82.gif)

Razvoj ove mogućnosti finansirao je [Kanton Basel Stadt](http://www.geo.bs.ch/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Легенда слоја
### Mogućnost: Zumiranje na raspon razmera vidljivosti sloja
Za slojeve sa zadatim rasponom vidljivosti ova opcija automatski bira najbližu razmeru u kojoj je sloj vidljiv. Slojevi skriveni zato što su van tog raspona sada su u stablu prikazani sivo.

![image83](images/entries/e15880a6d0d095c8be69eec510f8563b569e5342.gif)

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
## Uređivač rasporeda karte
### Mogućnost: Nove alatke za crtanje poligona i polilinija
U uređivaču rasporeda sada su dostupna dva nova tipa oblika zasnovana na čvorovima. Njima u samo nekoliko klikova možete nacrtati poligone i polilinije u rasporedu.

Dodate su i alatke za pomeranje i uklanjanje čvorova i dodavanje novih čvorova postojećem obliku. Poligonske i polilinijske stavke rasporeda mogu koristiti sve stilove simbola dostupne linijskim i poligonskim slojevima!

![image84](images/entries/52e5ebd093c119ee882b1c354fefc97f5e823ffc.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Mogućnost: Relativne veze u oznakama rasporeda
Oznake i HTML okviri sada mogu sadržati relativne URL-ove. Ako osnovni URL nije zadat, koristi se projektna datoteka.

![image85](images/entries/5efabc11a312d90df04591a62cbafbb85b0ffc4d.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
### Mogućnost: Ugrađivanje objekata atlasa u HTML izvor rasporeda kao GeoJSON
Tekući objekat atlasa, kao i svi atributi povezanih podređenih objekata, sada su dostupni izvornom kodu HTML stavke rasporeda. Stavka tako dinamički prilagođava HTML prikaz svojstvima objekta. Primer je automatsko popunjavanje HTML tabele svim atributima povezanih podređenih objekata tekućeg objekta atlasa.

HTML izvor mora realizovati JavaScript funkciju „setFeature(feature)”. Ona se poziva pri svakoj promeni objekta atlasa i dobija taj objekat sa svim povezanim atributima kao GeoJSON Feature.

![image86](images/entries/15b7c338bb2fa76444929f3c7ae6fd6614018032.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Canton of Zug, Switzerland](http://geo.zg.ch/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com/)
### Mogućnost: Parametrizovani SVG za SVG slike rasporeda
Pri korišćenju parametrizovanih SVG datoteka, poput onih uključenih u QGIS, sada možete menjati boje ispune i konture i širinu konture. Više o takvim datotekama pročitajte u [ovom članku](http://blog.sourcepole.ch/2011/06/30/svg-symbols-in-qgis-with-modifiable-colors/).

![image87](images/entries/f9766e2ad952c9a3d4a7fe2ddbdfa20d63b2aff4.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Lakše korišćenje HTML-a u oznakama
U QGIS-u 2.16 osnovni stil oznaka rasporeda automatski postavlja font i margine prema podešavanjima oznake. Time se omogućava interaktivan izbor fonta, margina i boja, bez ručnog CSS podešavanja u HTML kodu oznake.

![image88](images/entries/d078efbe63f71e8bdf28d476f9da0396f4b7dc0a.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Georeferenciranje izlaza rasporeda, na primer PDF-a
U QGIS-u 2.16 uređivač rasporeda automatski georeferencira izlaz kada format to dozvoljava, na primer TIF i PDF.

Postojeća opcija izrade world datoteke odvojena je od izbora karte za georeferenciranje. Izlazi se sada uvek georeferenciraju, a zasebna world datoteka izrađuje se samo ako je opcija označena.

![image89](images/entries/e05ee773025d69f028f01ffa15521578be7d3dc3.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Automatsko ažuriranje karata rasporeda prema pripremljenim stilovima
Kada karta rasporeda prati pripremljeni stil, automatski se ažurira pri svakoj njegovoj promeni.

U svojstva karte rasporeda dodata je opcija „Prati pripremljenu vidljivost” sa izborom aktivnog skupa. Ona je alternativa zaključavanju slojeva i njihovih stilova, koje samo kopira podešavanja, dok nova opcija uspostavlja vezu sa pripremljenim skupom.

Razlika je u tome što se promenom pripremljenog skupa karta rasporeda automatski usklađuje ako ga prati, dok pri zaključavanju slojeva i stilova nema ažuriranja.

![image90](images/entries/6ef5520185d80b38adcbba6c54e4fbdb6c2584fc.gif)

Ovu mogućnost razvio je Martin Dobias
## Alatke za analizu
### Mogućnost: Imenovani parametri u izrazima
Mehanizam izraza u QGIS-u 2.16 podržava imenovane parametre. Umesto nejasnog `clamp(1,2,3)` možete koristiti `clamp( min:=1, value:=2, max:=3)`. Argumenti mogu promeniti redosled, na primer `clamp( value:=2, max:=3, min:=1)`.

Imenovani parametri pojašnjavaju značenje argumenata funkcije, što olakšava kasnije tumačenje izraza!

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Više jedinica rastojanja
Izbor jedinica proširen je kilometrima, jardima i miljama. Time se izbegava ručno pretvaranje, na primer stopa u milje.

![image91](images/entries/a550363f123d3bf08bd53fef79dc92559ae8965d.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Izmene izraza
- Podrška za proračune `date + time` koji daju datum sa vremenom
- Podrška za proračune `date - date`, `time - time` i `datetime - datetime` koji vraćaju interval.
- Nova funkcija `char()` vraća znak prema Unicode vrednosti

### Mogućnost: Statistike tekstualnih i datumskih polja
Panel statističkog pregleda sada može izračunavati zbirne statistike tekstualnih i datumskih polja.

![image92](images/entries/819559c98282bcf044fae47ddcc00908be3adf69.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prikaz poluprečnika tačke krive u alatki za informacije
Klik na zakrivljenu liniju alatkom za informacije sada prikazuje njen poluprečnik.

![image93](images/entries/70f085e8494b3f65fd801b79fe6e15fe4ec7f012.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Marco Hugentobler
### Mogućnost: Agregatne funkcije u izrazima
QGIS 2.16 dodaje nekoliko vrsta agregatnih funkcija mehanizmu izraza:
1. Agregati tekućeg sloja, na primer `sum("passengers")`, podržavaju podizraze (`sum("passengers"/2)`), grupisanje (`sum("passengers", group_by:="line_segment")`) i opcione filtere (`sum("passengers", filter:= "station_class" > 3 )`)
2. Relacioni agregati izračunavaju vrednost za sve odgovarajuće podređene objekte relacije, na primer `relation_aggregate( 'my_relation', 'mean', "some_child_field" )`
3. Zbirna agregatna funkcija za druge slojeve, na primer `aggregate('rail_station_layer','sum',"passengers")`. Podržava opcioni filter, pa se izrazom `aggregate('rail_stations','sum',"passengers", intersects(@atlas_geometry, $geometry ) )` može izračunati ukupan broj putnika za stanice unutar tekućeg objekta atlasa

U svim slučajevima rezultati se keširaju u kontekstu izraza, pa se za svaki skup izračunavanja računaju samo jednom.

Razvoj ove mogućnosti finansirao je [Canton of Zug, Switzerland](http://geo.zg.ch/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Dodatak fTools zamenjen algoritmima obrade
fTools je osnovni dodatak koji je godinama pružao alatke menija `Vector`. Pojavom okvira za obradu njegov razvoj počeo je da duplira rad, a mnoge ekvivalentne alatke obrade su unapređene. Zato je fTools uklonjen, a u vektorski meni dodate su odgovarajuće stavke koje pozivaju alatke obrade za iste zadatke.

![image94](images/entries/99f9e994013dd63cdbba44a765ae5b5a0595d533.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alex Bruy
## Обрада
### Mogućnost: Zadavanje položaja tačke klikom na kartu
Parametri obrade koji zahtevaju položaj tačke sada se mogu zadati klikom na prikaz karte, umesto ručnim unosom koordinata.

Ovu mogućnost razvio je Alex Bruy
### Mogućnost: Podrška za izraze i promenljive
Ulazi i izlazi u dijalozima algoritama sada podržavaju QGIS izraze i promenljive.

Ovu mogućnost razvio je Victor Olaya
### Mogućnost: Unapred podešeni algoritmi
Algoritmi sa unapred podešenim parametrima mogu se dodati panelu alatki za obradu kao prečice za određene postupke.

Ovu mogućnost razvio je Victor Olaya
### Mogućnost: Izrada dodatka sa skriptnim algoritmima iz panela alatki
Ranije je dodatak koji proširuje Obradu zahtevao ručni razvoj algoritama i novog dobavljača. Sada algoritme možete pisati kao jednostavne skripte obrade i direktno iz panela alatki izraditi dodatak koji ih sadrži. Distribuira se kao običan dodatak i proširuje Obradu kada je aktivan.

Ovu mogućnost razvio je Victor Olaya
### Mogućnost: Upravljač autentifikacijom u algoritmima za PostGIS
Algoritmi za PostGIS sada koriste QGIS upravljač autentifikacijom za pristupne podatke baze.
- Ako je na PostGIS vezi podešena metoda autentifikacije, korisnik unosi glavnu lozinku.
- Ako metoda nije podešena, pristupni podaci uzimaju se iz keša ili se, ako ih nema, traže od korisnika i čuvaju za kasnije.

Zato za korišćenje ovih algoritama više nije neophodno čuvati nešifrovane lozinke u podešavanjima veze.

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Mogućnost: Upis tabela bez geometrije
Algoritam OutputVector sada podržava upis tabela bez geometrije.

Za sada je primenjen samo u algoritmu za preuređivanje polja, ali se lako može proširiti na ostale algoritme za atribute.

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Mogućnost: Dodatni GRASS algoritmi u obradi
U ovom izdanju Obrada uključuje sve [vektorske](https://grass.osgeo.org/grass70/manuals/vector.html), [rasterske](https://grass.osgeo.org/grass70/manuals/raster.html) i algoritme [obrade snimaka](https://grass.osgeo.org/grass70/manuals/imagery.html) iz GRASS-a 7. Više od 300 algoritama dostupno je direktno iz QGIS interfejsa. Sva snaga GRASS-a 7 ugrađena je u QGIS i algoritmi se mogu kombinovati sa ostalima bez GRASS7 baze.

Za neke algoritme uključeni su jedinični testovi, uglavnom za rastere i snimke, radi lakšeg otkrivanja i obrade grešaka.

Trenutno GRASS7 algoritmi obrade koriste i proizvode samo shapefile vektorske slojeve i GeoTiff rastere. Neki rasterski algoritmi, svi koji menjaju tabele boja, kopiraju rastere u privremene direktorijume. Zavisno od veličine izvornih rastera, biće vam potrebno odgovarajuće slobodno mesto na disku.

Ovu mogućnost je razvio [Médéric Ribreux](https://medspx.fr)
## Dobavljači podataka
### Mogućnost: OGR skupovi podrazumevano se otvaraju samo za čitanje
Omogućava istovremeno uređivanje shapefile i TAB datoteka u QGIS-u i MapInfo-u.

Razvoj ove mogućnosti finansiralo je [MEEM (francusko Ministarstvo održivog razvoja)](http://www.developpement-durable.gouv.fr/)

Ovu mogućnost razvio je Even Rouault
### Mogućnost: Bolji rad sa Postgres DOMAIN poljima
QGIS sada prikazuje ispravan naziv tipa domena i pravilno određuje dužinu i preciznost. Više o DOMAIN tipovima nalazi se u PostgreSQL [dokumentaciji](https://www.postgresql.org/docs/9.1/static/sql-createdomain.html).

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Podesiv režim samo za čitanje vektorskih slojeva u projektu
Ova opcija sprečava nenamerno uređivanje slojeva. U `Project properties -> Identify layers` odredite slojeve koji treba da budu dostupni samo za čitanje.

![image101](images/entries/9fce381bdf92bd039a26282a93579d5d5ef22e92.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch/)
### Mogućnost: Podrška za DB2 baze podataka
Ovu mogućnost razvio je David Adler
### Mogućnost: Osvežavanje Postgres materijalizovanih pogleda u upravljaču bazama
### Mogućnost: Prikaz OGR FID atributa
QGIS sada prikazuje OGR FID kao prvi atribut kada to ima smisla, na primer kod GPKG-a i drugih drajvera zasnovanih na bazama.

Ovu mogućnost razvio je Even Rouault
### Mogućnost: ArcGIS Map i Feature REST servisi
QGIS sada može da se poveže sa ArcGIS REST servisima.

Možete koristiti ArcGIS Feature servise, ekvivalent WFS-u u ESRI okruženju, i ArcGIS Map servise, ekvivalent WMS-u. Dobavljač omogućava čitanje karata i vektorskih slojeva iz njih.

Pogodno je za prelazak sa ESRI skupa GIS rešenja bez gubitka onoga što ste već izgradili na privatnim ili javnim servisima karata. Možete koristiti i javne ESRI servise.

Razvoj ove mogućnosti finansirao je [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Ovu mogućnost razvio je [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Mogućnost: Čuvanje stilova u MS SQL i Oracle bazama
Ovu mogućnost razvili su Jürgen Fischer i Christian Frugard
### Mogućnost: Preimenovanje polja slojeva
U QGIS-u 2.16 polja Postgres, Oracle, OGR i memorijskih slojeva mogu se preimenovati dvostrukim klikom na naziv u prozoru svojstava sloja.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Osnovna podrška za Oracle Workspace Manager
Dodata je podrška za Oracle Workspace Manager pri radu sa Oracle dobavljačem.

Videti <https://github.com/qgis/QGIS/commit/d161612bd216d36dc23ab2307636cf1bc0a36192>

Razvoj ove mogućnosti finansirao je [ENEL](https://www.enel.com)

Ovu mogućnost razvio je [Jürgen Fischer za kompaniju Faunalia](http://faunalia.it)
### Mogućnost: Velika unapređenja WFS dobavljača
QGIS 2.16 temeljno prerađuje WFS dobavljača, uključujući
- Automatsko prepoznavanje verzije
- Keširanje preuzetih objekata na disku
- Preuzimanje u pozadini i postepeno iscrtavanje
- Podršku za WFS 1.1 i 2.0
- Listanje WFS 2.0 GetFeature rezultata po stranicama
- Dodavanje testova dobavljača
- Podršku za WFS 2.0 spajanja
- URI parametar sa SQL-om i klauzulama SELECT / FROM / JOIN / WHERE / ORDER BY
- Rad sa DateTime poljima
- Podrazumevano uključivanje i pamćenje opcije „Traži samo objekte koji preklapaju obuhvat prikaza”
- Podršku za dodatne i mešovite tipove geometrija CurvePolygon i CompoundCurve
- Veću toleranciju prema WFS serverima koji nisu usklađeni sa standardom

![image102](images/entries/d69f2cc2fcc59b26d830bb84c82d5e6c9d89beae.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su [Land Information New Zealand i kanton Cug, Švajcarska](http://www.linz.govt.nz/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Mogućnost: Generisanje podrazumevanih vrednosti Postgres slojeva baš na vreme
Izraz za generisanje podrazumevane vrednosti polja u Postgres bazi trenutno se prikazuje u obrascu objekta.

    nextval('serial')
    
Nova opcija svojstava projekta, na kartici „Izvori podataka”, omogućava izračunavanje izraza pre otvaranja obrasca i direktan prikaz nove vrednosti.

    23
    
Glavna prednost je mogućnost neposredne izrade i povezivanja zapisa srodnih tabela bez prethodnog čuvanja podataka, jer je primarni ključ dostupan pre čuvanja objekta.

![image103](images/entries/6d4b378f46ee1338b7aa80f15adf2ea8e510909e.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Canton of Zug, Switzerland](http://geo.zg.ch/)

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch/)
## QGIS Server
### Mogućnost: Podrška za dodate grafičke oznake u GetMap i GetPrint
Razvoj ove mogućnosti finansirao je Canton of Solothurn

Ovu mogućnost razvio je [Marco Hugentobler, Sourcepole](https://www.sourcepole.com/)
### Mogućnost: Podrazumevana transformacija geodetskog datuma za server
Za detalje treba pregledati <https://github.com/qgis/QGIS/commit/70863ecaf0ccfcb538e3892af4b528304b21a0a2>

Ovu mogućnost razvio je [Marco Hugentobler (Sourcepole)](https://www.sourcepole.com/)
## Додаци
### Mogućnost: Osvežen dodatak globusa
- Ažuriranje na OsgEarth 2.8
- Prerada QGIS drajvera pločica globusa
- Prerada sinhronizacije između 2D i 3D prikaza
- Prelazak na novo jezgro geometrije
- Podrška za više pozadinskih slojeva
- Meniji ugrađeni u prozor globusa
- Nezavisan izbor slojeva za globus
- Prenos rada iz master teze Mathiasa Kuhna sa QGIS-a 2.1/OsgEarth-a 2.4

![image104](images/entries/f709cc02852b833f459f30431f38f868d69ebfad.jpg.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Ovu mogućnost razvio je [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Mogućnost: Globus: izvlačenje objekata
Omogućava izvlačenje objekata u treću dimenziju.

Fiksnom vrednošću ili prema atributu ili izrazu.

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch)
### Mogućnost: API: dodavanje stranica svojstvima vektorskog sloja
Omogućava dodavanje stranica u dijalog svojstava vektorskog sloja.

Time se opcije sloja koje pruža dodatak postavljaju upravo tamo gde pripadaju, radi boljeg korisničkog iskustva.

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch)
### Mogućnost: Globus: vektorska podrška
Očuvanje vektorskih podataka pri prikazu slojeva na globusu.

Razvoj ove mogućnosti finansirao je Master Thesis UZH

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch)
### Mogućnost: Globus: vertikalno uveličavanje DTM-a
Zato što je ponekad lepo preuveličati veličinu.

Ovu mogućnost razvio je [Matthias Kuhn](http://www.opengis.ch)
## Mogućnosti programiranja
### Mogućnost: Ugrađeni vidžeti u stablu slojeva
U svojstvima sloja, na novoj kartici legende, mogu se definisati vidžeti ugrađeni u stablo za pojedinačne slojeve. Time se brzo pristupa često korišćenim radnjama sloja.

Realizacija uključuje vidžet providnosti, a kasnije mogu stići i drugi standardni vidžeti, na primer za filtriranje, izbor i stil. API omogućava dodacima da registruju sopstvene vidžete i dodele ih slojevima kojima upravljaju.

![image105](images/entries/f6cd05f9d927a47543b0c3b1fba740d86a226076.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Martian Dobias
### Mogućnost: Dodaci mogu dodavati stranice svojstvima vektorskog sloja
Ovu mogućnost razvio je [Sandro Mani (Sourcepole)](https://www.sourcepole.com/)
### Mogućnost: Nove PyQGIS klase u verziji 2.16
### Nove osnovne klase
- [QgsComposerNodesItem](https://qgis.org/api/classQgsComposerNodesItem.html) - apstraktna osnovna klasa stavki rasporeda sa opštim metodama za oblike zasnovane na čvorovima, poput poligona i polilinija
- [QgsComposerPolygon](https://qgis.org/api/classQgsComposerPolygon.html) - stavka rasporeda za poligonske oblike
- [QgsComposerPolyline](https://qgis.org/api/classQgsComposerPolyline.html) - stavka rasporeda za polilinijske oblike
- [QgsGroupUngroupItemsCommand](https://qgis.org/api/classQgsGroupUngroupItemsCommand.htmll) - klasa komande poništavanja grupisanja i razgrupisavanja stavki rasporeda
- [QgsConstWkbSimplifierPtr](https://qgis.org/api/classQgsConstWkbSimplifierPtr.html) - WKB čitač koji pojednostavljuje geometrije u hodu
- [QgsAction](https://qgis.org/api/classQgsAction.html) - pomoćna klasa koja objedinjuje radnju zasnovanu na vektorskim atributima
- [QgsActionManager](https://qgis.org/api/classQgsActionManager.html) - čuva i upravlja radnjama povezanim sa slojem
- [QgsAggregateCalculator](https://qgis.org/api/classQgsAggregateCalculator.html) - pomoćna klasa za izračunavanje agregata polja ili izraza nad objektima vektorskog sloja
- [QgsAttributeTableConfig](https://qgis.org/api/classQgsAttributeTableConfig.html) - kontejner podešavanja tabele atributa vektorskog sloja
- [QgsDateTimeStatisticalSummary](https://qgis.org/api/classQgsDateTimeStatisticalSummary.html) - kalkulator zbirnih statistika i agregata za listu datuma sa vremenom
- [QgsInterval](https://qgis.org/api/classQgsInterval.html) - predstava intervala između dva datuma sa vremenom
- [QgsJSONExporter](https://qgis.org/api/classQgsJSONExporter.html) - upravlja izvozom QgsFeature objekata u GeoJSON objekte
- [QgsJSONUtils](https://qgis.org/api/classQgsJSONUtils.html) - pomoćne alatke za JSON i GeoJSON pretvaranja
- [QgsRuntimeProfiler](https://qgis.org/api/classQgsRuntimeProfiler.html) - jednostavan profiler za merenje trajanja putanja koda tokom izvršavanja
- [QgsSQLStatement](https://qgis.org/api/classQgsSQLStatement.html) - pomoćna klasa za raščlanjivanje SQL iskaza
- [QgsStringStatisticalSummary](https://qgis.org/api/classQgsStringStatisticalSummary.html) - kalkulator zbirnih statistika i agregata za listu tekstova
- [QgsHillshadeRenderer](https://qgis.org/api/classQgsHillshadeRenderer.html) - iscrtavač koji dinamički generiše senčeni reljef
- [QgsArrowSymbolLayer](https://qgis.org/api/classQgsArrowSymbolLayer.html) - sloj linijskih simbola za prikaz linija kao strelica
- [QgsNullSymbolRenderer](https://qgis.org/api/classQgsNullSymbolRenderer.html) - iscrtavač koji podrazumevano ne crta simbole objekata, ali dopušta oznake i dijagrame sloja
- [QgsSimpleMarkerSymbolLayerBase](https://qgis.org/api/classQgsSimpleMarkerSymbolLayerBase.html) - apstraktna osnovna klasa slojeva jednostavnih markera; izrađuje oblike simbola, a stvarno iscrtavanje prepušta izvedenim klasama
- [QgsFilledMarkerSymbolLayer](https://qgis.org/api/classQgsFilledMarkerSymbolLayer.html) - sloj simbola ispunjenog markera, sa oblikom koji se iscrtava pomoću QgsFillSymbolV2

### Nove klase grafičkog interfejsa
#### Vidžeti za ponovnu upotrebu:
- [QgsMultiEditToolButton](https://qgis.org/api/classQgsMultiEditToolButton.html) - dugme uz vidžete uređivača obrazaca atributa koje kontroliše njihovo ponašanje i saradnju sa obrascem u režimu višestrukog uređivanja
- [QgsSearchWidgetToolButton](https://qgis.org/api/classQgsSearchWidgetToolButton.html) - dugme uz vidžete pretrage u obrascima koje kontroliše ponašanje vidžeta i filtriranje ili pretraživanje
- [QgsLayerTreeEmbeddedConfigWidget](https://qgis.org/api/classQgsLayerTreeEmbeddedConfigWidget.html) - vidžet za podešavanje ugrađenih vidžeta stabla za određeni sloj karte
- [QgsLayerTreeEmbeddedWidgetProvider](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetProvider.html) - interfejs dobavljača za uvođenje novih tipova vidžeta ugrađenih u stablo slojeva
- [QgsLayerTreeEmbeddedWidgetRegistry](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetRegistry.html) - registar vidžeta koji se mogu ugraditi u prikaz stabla slojeva
- [QgsAttributeFormEditorWidget](https://qgis.org/api/classQgsAttributeFormEditorWidget.html) - vidžet koji objedinjuje uređivač i dodatne vidžete za kontrolu njegovog ponašanja u različitim režimima
- [QgsComposerItemComboBox](https://qgis.org/api/classQgsComposerItemComboBox.html) - kombinovano polje koje prikazuje stavke odgovarajućeg tipa iz rasporeda
- [QgsCompoundColorWidget](https://qgis.org/api/classQgsCompoundColorWidget.html) - prilagođeni QGIS vidžet za izbor boje, uključujući izbor pomoću
- kruga tonova, uzoraka boja i uzorkivača boje
- [QgsDockWidget](https://qgis.org/api/classQgsDockWidget.html) - izvedena klasa QDockWidget sa preciznijom kontrolom otvaranja i zatvaranja
- [QgsFocusWatcher](https://qgis.org/api/classQgsFocusWatcher.html) - filter događaja koji prati događaje fokusa na nadređenom objektu
- [QgsGradientStopEditor](https://qgis.org/api/classQgsGradientStopEditor.html) - interaktivni uređivač za pregled preliva boja i izmenu položaja kontrolnih tačaka duž preliva
- [QgsMapLayerConfigWidget](https://qgis.org/api/classQgsMapLayerConfigWidget.html) - panel vidžet koji se prikazuje u panelu stilova karte
- [QgsMapLayerConfigWidgetFactory](https://qgis.org/api/classQgsMapLayerConfigWidgetFactory.html) - fabrička klasa za izradu prilagođenih stranica svojstava sloja karte
- [QgsPanelWidget](https://qgis.org/api/classQgsPanelWidget.html) - osnovna klasa svakog vidžeta koji može biti prikazan kao ugrađeni panel
- [QgsPanelWidgetWrapper](https://qgis.org/api/classQgsPanelWidgetWrapper.html) - omotač ugrađenog panela za postojeće vidžete kojima se ne može promeniti stablo nasleđivanja, na primer dijaloge
- [QgsPanelWidgetStack](https://qgis.org/api/classQgsPanelWidgetStack.html) - stek vidžet za upravljanje panelima interfejsa
- [QgsShortcutsManager](https://qgis.org/api/classQgsShortcutsManager.html) - klasa sa listom registrovanih QAction i QShortcut objekata koja omogućava promenu njihovih prečica
- [QgsTableWidgetItem](https://qgis.org/api/classQgsTableWidgetItem.html) - koristi se kao običan QTableWidgetItem, uz mogućnost zadavanja posebne uloge za sortiranje
- [QgsHillshadeRendererWidget](https://qgis.org/api/classQgsHillshadeRendererWidget.html) - vidžet za podešavanje iscrtavača senčenog reljefa
- [QgsRasterTransparencyWidget](https://qgis.org/api/classQgsRasterTransparencyWidget.html) - vidžet za kontrolu providnosti rasterskog sloja i povezanih opcija
- [QgsArrowSymbolLayerWidget](https://qgis.org/api/classQgsArrowSymbolLayerWidget.html) - vidžet za podešavanje slojeva simbola strelice

#### Dijalozi za ponovnu upotrebu:
- [QgsOrganizeTableColumnsDialog](https://qgis.org/api/classQgsOrganizeTableColumnsDialog.html) - dijalog za skrivanje i promenu redosleda kolona tabele atributa
- [QgsConfigureShortcutsDialog](https://qgis.org/api/classQgsConfigureShortcutsDialog.html) - dijalog za korisničko podešavanje prečica iz QgsShortcutsManager-a
- [QgsNewGeoPackageLayerDialog](https://qgis.org/api/classQgsNewGeoPackageLayerDialog.html) - dijalog za zadavanje parametara izrade novog GeoPackage sloja
- [QgsSourceSelectDialog](https://qgis.org/api/classQgsSourceSelectDialog.html) - opšta klasa vidžeta za spisak slojeva dostupnih iz udaljenog servisa

## Značajne ispravke
### Mogućnost: QGIS program plaćenog ispravljanja grešaka
Sproveli smo još jedan krug plaćenog ispravljanja grešaka, zahvaljujući sponzorima i donatorima! Slede sažeci rada učesnika:
### Nyall Dawson
Sledi potpun spisak, uređen prema prioritetu:
- Ispravka projektivne transformacije u georeferenceru (#14551 - kritično)
- Ispravka neuspešnog izbora objekata po poluprečniku (#14748 - kritično)
- Ispravka pogrešnog izračunavanja površine poligona (#14675 - kritično, mada veoma retko; dodati jedinični testovi za ovaj granični slučaj)
- Ispravka rasporeda usidrivih vidžeta (#15011 - kritično)
- Ispravka pada u sloju simbola strelice (neprijavljeno)
- Ispravka pada pri izradi neispravnog spoja (neprijavljeno)
- Ispravka neprikazivanja parametrizovanih SVG-ova u strelicama rasporeda (#14997 - visok prioritet)
- Klasifikacija spojenih polja treba da uzima samo vrednosti koje odgovaraju objektima sloja (#9051 - visok prioritet)
- Uvek koristiti tekstualno poređenje u izrazima za tekstualna polja (#13204 - visok prioritet)
- Ispravka dodavanja korisničkog direktorijuma kao podrazumevane SVG putanje i putanje šablona (#14662, #14652, #14883 - visok prioritet)
- Ispravka pada obrnutih poligona sa iscrtavačem toplotne karte (#14968 - visok prioritet)
- Čuvanje rasterske simbolike sa punom preciznošću (#14950 - normalan prioritet)
- Radnje nisu uključene pri učitavanju sloja sa podrazumevanim stilom (#13910 - normalan prioritet)
- Uklanjanje teksta „tabela atributa” iz naslova dijaloga (#14959 - normalan prioritet)
- Ispravka nemogućnosti isključivanja hvatača vidžeta za prilagođavanje (#9732 - normalan prioritet)
- Ispravka zamenjene širine i visine glave strelice (#15002 - normalan prioritet)
- Ispravka neobnavljanja spojeva pri učitavanju projekta sa neispravnim slojevima (#10500 - normalan prioritet)
- Poništavanje keša spojeva kada se sloj promeni (#11140 - normalan prioritet)
- Ispravna podrška za spojeve sa virtuelnim poljima (#14820 - normalan prioritet)
- Ispravka virtuelnih polja koja zavise od drugih virtuelnih polja i ponekad se ne izračunavaju (#14939 - normalan prioritet)
- Ispravka neprikazivanja oznaka zasnovanih na pravilima sa Python funkcijama izraza (#14985 - normalan prioritet)
- Automatsko osvežavanje pri promeni nivoa simbola u panelu stilova (#14861 - normalan prioritet)
- Ispravka neusaglašenosti dugmeta panela stilova sa stanjem panela (#14862 - normalan prioritet)
- Ispravke iscrtavanja SVG-a sa tekstom (#14644, #14794 - normalan prioritet)
- Ažuran prikaz polja dugmeta za definisanje podacima (#14809 - normalan prioritet)
- Ispravka nemogućnosti zadavanja prečice za uvećavanje (#14958 - normalan prioritet)
- Ispravka nedostupnog desnog klika na stavke legende kod obrnutih poligona i iscrtavača sa pomeranjem (#14966 - normalan prioritet)
- Ispravka nedostajućeg kružnog birača boje u meniju legende za obrnute poligone i iscrtavač sa pomeranjem (#14967 - normalan prioritet)
- Dodavanje nedostajućih posrednika ponašanja polja potvrde legende podređenim iscrtavačima obrnutih poligona i pomeranja (neprijavljeno)
- Ispravka nemogućnosti korišćenja spojenih atributa u filterima izraza (#13176 - nizak prioritet)
- Prikaz WKB tipa u metapodacima vektorskog sloja (neprijavljeno)
- Dodavanje nedostajućih tekstova mogućnosti metapodacima sloja (neprijavljeno)
- Ispravka suvišnog izlaza za otklanjanje grešaka pri radu sa 25D geometrijama (neprijavljeno)
- Ispravka nemogućnosti skrivanja nekih vidžeta statusne trake prilagođavanjem (neprijavljeno)
- Pamćenje podešavanja trenutne primene u vidžetu stilizovanja (neprijavljeno)
- Bez poruka ograničenja kada je obrazac u režimu pretrage (neprijavljeno)
- Prikaz klizača obrasca atributa u rezultatima identifikacije (neprijavljeno)
- Dugme Primeni panela stilova uvek je dostupno (neprijavljeno)
- Ispravka nekih nedostajućih automatskih ažuriranja iz panela stilova (neprijavljeno)

Preneo sam i više ispravki iz Sourcepole-ove grane u novu verziju.
### Even Rouault
Slede prijave na kojima je radio tokom vremena izdvojenog za ispravke QGIS-a 2.16.

**Kritično/visok prioritet:**
- <https://issues.qgis.org/issues/15006>: Padovi samostalnog pregledača
- <https://issues.qgis.org/issues/14876>: WFS klijent ne radi u razvojnoj grani QGIS master
- <https://issues.qgis.org/issues/13762>: Greška pristupa spoljnom WMS serveru — WMS dobavljač ne može izračunati obuhvat
- <https://issues.qgis.org/issues/14927>: Problem sortiranja tabele atributa u qgis-rel-dev (regresija 2.14.X)
- <https://issues.qgis.org/issues/15064>: QGIS se ruši na OGR slojevima tipa geometrije wkbUnknown25D, wkbUnknownM/Z/ZM
- <https://issues.qgis.org/issues/14844>: Kosa Merkatorova projekcija zastaje pri iscrtavanju karte
- <https://issues.qgis.org/issues/15047>: Neuspešna ASSERT provera u QVector\[HTML_REMOVED\]::at: „indeks van opsega” u qgis_attributetabletest (TestQgsAttributeTable)
- <https://issues.qgis.org/issues/15087>: Pad pri brisanju poslednjeg segmenta compoundcurve geometrije

**Normalan prioritet**
- <https://issues.qgis.org/issues/14965>: WFS dobavljač kopira objekte pri uvećavanju i umanjivanju
- <https://issues.qgis.org/issues/14928>: WMS zahtev bez BBOX-a
- <https://issues.qgis.org/issues/14999>: Spatialite dobavljač ne podržava alfanumeričke primarne ključeve (prenos u 2.14)
- <http://hub.qgis.org/issues/15061>: Nije moguće dodati WFS sloj
- <https://issues.qgis.org/issues/15065>: Neuspešno prepoznavanje tipa geometrije u nekim uslovima
- <https://issues.qgis.org/issues/15066>: OGR: ponekad se bez razloga prepoznaju podslojevi (Polygon/CurvePolygon)
- <https://issues.qgis.org/issues/15067>: DXF izvoz pravi neispravnu datoteku
- <https://issues.qgis.org/issues/15081>: Nije moguće ukloniti geometriju objekta iz shapefile-a
- neprijavljeno \[Geometrija\] Ispravke različitih problema Wkb/Wkt uvoza

**Ostalo:**
- <https://issues.qgis.org/issues/14981>: Uvoz shapefile-a u GeoPackage bazu upravljačem bazama ne uspeva (analiza)
- <https://issues.qgis.org/issues/15011>: Panel pregledača je neupotrebljiv (bisekcija i analiza)
- <https://issues.qgis.org/issues/14909>: Regresija: QGIS se ruši pri zatvaranju usidrene tabele atributa (analiza)
- <https://issues.qgis.org/issues/13353>: QGIS i gdal 2.0.0 (zatvoreno: dalji rad nije potreban)
- <https://issues.qgis.org/issues/15053>: WMS sa EPSG:31255 je pomeren (datum=hermannskogel) (analiza: verovatno zastarela verzija proj.4)

### Sandro Santilli
- <http://hub.qgis.org/issues/14262>: Prekoračenje primarnog ključa sa negativnim vrednostima; izmene se ne mogu sačuvati
- <http://hub.qgis.org/issues/12228>: Zastoj zbog međusobnog zaključavanja pri paralelnom iscrtavanju
- <http://hub.qgis.org/issues/11371>: Uređivač rasporeda: grupiši + pomeri + razgrupiši + poništi = pad
- <http://hub.qgis.org/issues/14976>: Datoteke skladišta menjaju se komandom „make check”
- <http://hub.qgis.org/issues/13635>: Različit rad sa neispravnim geometrijama između LTR i master verzije
- <http://hub.qgis.org/issues/13952>: QGIS alatka za čvorove izaziva nasumično prijanjanje na drugi objekat

### Martin Dobias
- Digitalizacija: „Pojednostavi objekat” ne treba da otvara dijalog ako nije izabran objekat
- Digitalizacija: nije jasno kako otkazati alatke „Pojednostavi objekat” i „Rotiraj objekat”
- Jedan put nedostaje posle dodavanja vektorskog sloja!
- Automatsko praćenje ne radi sa kružnim lukovima u geometrijama
- WMS ne radi u master a625eeb (2.15.0-80)
- Python greška unapred podešenih algoritama obrade
- GPS ne beleži geometriju tačke, već samo vrednosti atributa\...
- panel stilova: panel providnosti, uključujući opštu providnost i providan piksel, ne radi sa iscrtavačem senčenog reljefa
- panel stilova: nedostaju dugme nazad i putanja navigacije pri uređivanju pravila oznake zasnovane na pravilima
- Ispravka poništavanja i ponavljanja u panelu stilova za iscrtavač i oznake zasnovane na pravilima
- Ispravka ažuriranja vidžeta poništavanja u panelu stilova
- panel stilova: opšta providnost iscrtavača senčenog reljefa poništava se posle promene simbolike
- panel stilova: vrednosti opcija iscrtavanja rasterskog sloja ne vraćaju se ispravno

### Matthias Kuhn
- Unapređenje stabilnosti QgsMapLayerRegistry
- Obrada: algoritam Razlika ne treba podrazumevano da zanemaruje neispravne geometrije
- Ispravke nekih problema kompatibilnosti sa Python-om 3
- Rad na ponovnom uključivanju OSX testova (objedinjeno posle izdanja 2.16)
- API dokumentacija
- startup.py se izvršava dvaput
- Ispravke korisničkog iskustva:
  - Tabela atributa: uvek prikazuj uzastopne brojeve zaglavlja kolona
  - Vidžet reference relacije: dugme obrasca dostupno samo kada je objekat zadat
  - Prikaz identifikatora objekta u oblačiću tabele atributa
  - Početni fokus vidžeta u dijalogu pristupnih podataka
  - Podrazumevano vreme prikaza stavki trake poruka
  - Stanje dugmeta „Dodaj” u dijalogu izbora PostGIS izvora
- Instaliranje nedostajućih datoteka zaglavlja
- Pad pri izlasku
- Direktorijum mrežnog keša
- Obrazac objekta sakriven iza glavnog prozora na Windows-u
- Uređivanje bez interneta: poštovanje relativnih putanja
- Uređivanje bez interneta: izmenjeni atributi završavaju u pogrešnom objektu
- Uređivanje bez interneta: bez pada sa rasterskim slojevima
- Obrazac relacije raste beskonačno
- Ispravka pada pri učitavanju stila u svojstvima sloja
- Ispravka pada pri zatvaranju usidrene tabele atributa
- Ispravka pogrešno podešene podrazumevane putanje gpsbabel-a
- Ispravan broj objekata sa pravilom koje zahteva geometriju
- Ispravka pada 2.5D iscrtavača sa nekompatibilnim slojem

{{<content-end >}}
