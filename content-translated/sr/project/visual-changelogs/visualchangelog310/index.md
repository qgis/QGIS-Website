---
HasBanner: false
draft: false
releaseDate: '2019-10-25'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.10
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.10{#changelog310 }
![image1](images/projects/ce6ba8fc893e51ec721c9dded4dd98d11806a223.png)

Datum objavljivanja: 2019-10-25

QGIS 3.10 donosi opsežnu listu promena i doterivanje postojećih mogućnosti, čije glavne novine predstavljamo ovde. Podsećamo da je QGIS otvoreni projekat: podržite ga donacijama ili doprinosima kodu, dokumentaciji, sajtu i drugim delovima ako možete.

**Zahvalnice**

Hvala programerima, autorima dokumentacije, testerima i svim ljudima koji poklanjaju vreme i trud ili finansiraju druge. QGIS zajednica vam želi prijatan rad sa izdanjem! Za doprinos vremenom, novcem ili drugim radom posetite qgis.org i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni donatori nalaze se na [listi donatora]({{< ref "/funding/donate.md" >}}). Za zvanično članstvo posetite [stranicu pokrovitelja]({{< ref "/funding/membership.md" >}}). Podrška finansira polugodišnje sastanke programera, infrastrukturu i ispravke grešaka. Potpuna lista sadašnjih pokrovitelja nalazi se u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Алати карте
### Mogućnost: 3D dužina linija u rezultatima identifikacije
Identifikacija 3D linijskog niza sada prikazuje 3D Dekartovu dužinu, uz postojeće 2D Dekartove i elipsoidne dužine.

![image2](images/entries/b1aba6e9334ee1d862bde8f66f9ae4d30d945703.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Симбологија
### Mogućnost: Podrazumevano preuzorkovanje novih rastera
QGIS 3.10 dodaje podrazumevani režim preuzorkovanja za nove rasterske skupove. Podešava se u panelu iscrtavanja dijaloga opcija.

![image3](images/entries/07ae51e244cc5b1d6a971e386ea98f1314a3dfb1.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Bolje kopiranje i lepljenje simbola
Da bi QGIS bio prijatna kartografska alatka, dodali smo prečice širom interfejsa za kopiranje i lepljenje simbola. Simbol kategorije može se nalepiti na drugu kategoriju, oblik rasporeda ili u upravljač stilovima!

![image4](images/entries/79f8365571da7b6c60f001f388d9c02d9e8920b2.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](https://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Sredina segmenta za linije markera i crtica
Novi režim „Sredina segmenta” postavlja markere ili crtice na središte pojedinačnih segmenata. Omogućava nove kartografske efekte i poboljšava prenos slojeva iz ArcMap-a alatkom [SLYR](https://north-road.com/slyr/).

![image5](images/entries/c1f50067d50b909e38b7333ad5d8d415e763801d.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prilagodljiviji izrazi pomeraja definisanih podacima
Ranije su pomeraji simbola i oznaka prihvatali samo tekst oblika x,y, što je zbunjivalo korisnike. QGIS 3.10 sada prihvata i nizove brojeva kao rezultate izraza pomeraja, na primer „array(3,5)”.

![image6](images/entries/1ccab8f4328238f5275e41c3d466bf27a5d097a2.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Postavljanje oznaka
### Mogućnost: Tekstualni formati i podešavanja oznaka u QGIS stilovima
QGIS 3.10 konačno omogućava upravljanje bibliotekama prilagođenih tekstualnih formata i oznaka uz postojeće biblioteke simbola!

Upravljač stilovima sada obrađuje tekstualne formate sa fontom, bojom, baferima, senkama i pozadinama, kao i podešavanja oznaka celog sloja. Tekstualni format sadrži samo font i izgled, a podešavanja oznaka i opcije zavisne od tipa sloja, poput položaja, prioriteta i iscrtavanja.

Tekstualni formati i podešavanja oznaka imaju iste mogućnosti kao simboli i prelivi u stilovima: XML uvoz i izvoz, oznake, pametne grupe, omiljene stavke i drugo\...

![image7](images/entries/bf657c21ba6deaff10ff80611a77b435e12155e5.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [North Road](http://north-road.com)
### Mogućnost: Simboli markera kao pozadine oznaka
Uz ostala unapređenja oznaka u 3.10, simboli markera sada mogu biti njihove pozadine. Time se sve bogate mogućnosti markera koriste uz postojeće oblike i SVG pozadine!

![image8](images/entries/3a9fd11192cdbdaa2f139a28d63cc33e1d10c3bc.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [North Road](http://north-road.com)
### Mogućnost: Pokazne linije oznaka!
Na pretrpanoj karti često se koriste oznake izvan ili pomerene od svog objekta, sa linijom koja ih povezuje. QGIS 3.10 dodaje ugrađenu podršku za brzu i laku izradu lepih pokaznih linija, bez složenih izraza ili ručnog crtanja!

Brojna podešavanja precizno kontrolišu pokazne linije i koriste bogatu podršku QGIS linijskih simbola: sve postojeće stilove, efekte slojeva i podešavanja definisana podacima!

U verziji 3.10 dostupni su jednostavan stil pokazne linije, neposredno spajanje, i stil „Menhetn”, sa pravouglim segmentima. Ako želite da sponzorišete dodatne stilove u budućem izdanju, obratite se QGIS timu i saznajte kako!

![image9](images/entries/7bcc02d06eb7030a289e129b9bed2656d6c6fefb.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](https://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Promena višerednog poravnanja pojedinačnih oznaka
Dodata je opcija za kontrolu višerednog poravnanja svake oznake posebno. Aktivirajte alatku Svojstva oznake i kliknite na oznaku na karti: novo podešavanje poravnanja teksta sada je dostupno.

![image10](images/entries/14b307efef5de1085e4c402d3e06e5dd10a64ae2.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Prikaz nepostavljenih oznaka
Ako vas brine da automatsko postavljanje skriva važne oznake na karti, ovo je za vas! QGIS 3.10 omogućava prikaz nepostavljenih oznaka, pa odmah možete videti šta je ostalo skriveno — videti ono što drugi ne vide!

Novo podešavanje na traci alatki za oznake prikazuje nepostavljene oznake crveno, a boja se može promeniti u dijalogu podešavanja oznaka projekta. Kada prepoznate nedostajuće oznake, koristite postojeće alatke za pomeranje i prikazivanje ili skrivanje oznaka da biste preuredili kartu i učinili ih vidljivim.

![image11](images/entries/4e53a6482dacb6e2d6d1ff2a8c4592d98f82430a.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Dozvoljeno prekoračenje dužine linije za oznake
Izrada kartografskog remek-dela zahtevan je posao, pa smo u QGIS-u 3.10 proširili zakrivljene oznake podešavanjem dozvoljenog prekoračenja. Njime precizno određujete koliko oznaka sme preći krajeve linijskog objekta. Veće rastojanje daje mehanizmu više slobode, pa se više oznaka postavlja na bolja mesta! Radi za zakrivljeni i paralelni režim, podržava milimetre, jedinice karte, piksele i druge jedinice, kao i rastojanja definisana podacima.

![image12](images/entries/0b830e5ea769aacfd9c5bf9d8028ed278590d803.gif)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Kontrola označavanja svih delova višedelnih objekata podacima
Opcija označavanja svakog dela bila je jedno od retkih podešavanja oznaka koje se nije moglo definisati podacima. To je ispravljeno u QGIS-u 3.10, pa sada za svaki objekat možete odrediti da li će svi delovi dobiti oznake!

![image13](images/entries/9db2c54c0d65bc61da8c0c46cfefcbab96c833df.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Kontrola označavanja svih delova alatkom za svojstva oznake
Ne preterujemo kada kažemo da je QGIS 3.10 posveta oznakama karte! Dodata je i interaktivna kontrola označavanja svih delova objekta kroz alatku Svojstva oznake.

![image14](images/entries/737cd2f8bc569ee9ad7df9aee02eec83b4e6facd.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Vertikalna orijentacija teksta
Od verzije 3.10 QGIS u potpunosti podržava vertikalno orijentisane oznake. Korisnici kineskog, japanskog i korejskog jezika, proširite vest! :)

Dostupna su dva vertikalna režima: stalno vertikalno iscrtavanje i dinamički izbor orijentacije prema rotaciji oznake.

![image15](images/entries/e49baccdb83da1b88433e2c7718642ae4a78810d.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Kontrola kerninga fonta
Radi boljeg pretvaranja ArcMap simbolike u QGIS putem [SLYR-a](https://north-road.com/slyr/) dodato je podešavanje koje određuje da li se na font oznake primenjuje kerning.

![image16](images/entries/b2a650a874e263173a56d93b046df7f031eb8d6e.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Приказивање
### Mogućnost: Iscrtavanje rastera izvan prijavljenog obuhvata
Zavisno od serverske tehnologije, rasterski slojevi ponekad prijavljuju manji obuhvat od područja koje stvarno mogu iscrtati, naročito WMS serveri sa simbolima širim od obuhvata podataka. Prethodne verzije QGIS-a isecale su raster na prijavljeni obuhvat i odsecale simbole na ivicama. Nova opcija omogućava promenu tog ponašanja i zanemarivanje prijavljenog obuhvata problematičnih servera.

Ovu mogućnost je razvio Matthias Kuhn (Opengis.ch)
### Mogućnost: Georeferenciranje PDF-a i TIF-a pri čuvanju prikaza karte kao slike ili PDF-a
U QGIS-u 3.10 dodato je ugrađeno georeferenciranje PDF i TIF datoteka pri čuvanju prikaza karte kao slike ili PDF-a.

![image17](images/entries/1030adf0c9c0c46ff5a38a09ae16a735bdff3684.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Nova slikovna dekoracija prikaza karte
Glavnom prikazu QGIS-a dodata je dekoracija koja omogućava postavljanje bitmapske ili SVG slike, poput logotipa ili legende, preko karte.

Kao i drugi delovi QGIS-a, slikovna dekoracija podržava prilagođene boje ispune i konture za SVG datoteke sa parametrima.

![image18](images/entries/41ab256b477b0baf0971b398f882a6633cd12615.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Klasifikacija prema logaritamskoj skali
Pri izradi raspona stepenovanog iscrtavača sada možete koristiti logaritamsku klasifikaciju.

![image19](images/entries/bb6303d9589972781988549283ef150700ba5863.webp)

Ovu mogućnost je razvio [OPENGIS.ch](https://www.opengis.ch)
## 3D mogućnosti
### Mogućnost: Alatka za merenje u 3D prikazu karte
Sada možete meriti rastojanja u 3D prikazu! Nova alatka na njegovoj traci radi kao 2D alatka, sa istim podešavanjima boje privremene linije, jedinica, decimala i drugih svojstava. I ponašanje je isto: levi klik dodaje tačku, srednji briše poslednju, a desni ponovo započinje merenje. Možete meriti 3D rastojanja, na primer između krovova zgrada ili duž reke koja se spušta niz planinu. Pogledajte alatku u radu:

Razvoj ove mogućnosti finansirao je [program Google Summer of Code](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Ovu mogućnost je razvio [Ismail Sunni](http://ismailsunni.id)
### Mogućnost: Iscrtavanje tačaka kao panoa
Dodat je stil iscrtavanja tačkastih slojeva koji prikazuje QGIS simbol, na primer marker ili SVG, uvek okrenut prema korisniku i uvek iste veličine. Primer upotrebe nalazi se u video-snimku.

Razvoj ove mogućnosti finansirao je [program Google Summer of Code](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Ovu mogućnost je razvio [Ismail Sunni](http://ismailsunni.id)
### Mogućnost: Ekranske kontrole 3D navigacije
Ranije verzije već su podržavale kretanje kroz 3D prikaz mišem i tastaturom, ali početnicima to nije bilo jednostavno. Ekranske kontrole sada pomažu: postoje dugmad za uvećanje i umanjenje, nagib gore i dole, pomeranje u četiri smera i rotaciju prikaza. Uključuju se sa trake alatki 3D prikaza. Pogledajte upotrebu u ovom video-snimku:

![image20](images/entries/570ff6f8c365a78d05bb56cfdbd8647f83aac331.webp)

Razvoj ove mogućnosti finansirao je [program Google Summer of Code](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Ovu mogućnost je razvio [Ismail Sunni](http://ismailsunni.id)
## Rasporedi za štampu
### Mogućnost: Raspored legende zdesna nalevo
Zahvaljujući finansiranju korisnika jezika koji se pišu zdesna nalevo, dodat je izbor rasporeda elemenata legende. Simboli mogu biti levo ILI desno od teksta, uz opcije poravnanja grupa, podgrupa i stavki.

Tako se izrađuju legende prilagođene pisanju zdesna nalevo. Radi jednostavnosti, pri izradi nove legende u takvim lokalnim podešavanjima taj raspored je i podrazumevan.

![image21](images/entries/420b784c4fc79a09358201c8814cfe48b82dbbca.webp)

Razvoj ove mogućnosti finansirao je [Kaplan Open Source](https://kaplanopensource.co.il/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Kontrola margine ispod naslova grupa i podgrupa legende
Ako želite izgled legende precizan do piksela, ovo je za vas! QGIS 3.10 omogućava podešavanje razmaka ispod naslova grupa i podgrupa.

![image22](images/entries/78263d3350afd05147928378f81dddba13961acc.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Podešavanja tekstualnih formata definisana podacima
Pošto velik deo kartografske moći QGIS-a dolazi iz prilagodljivih svojstava simbola definisanih podacima, sada se mogu koristiti i u tekstualnim formatima! Dostupna su svuda gde se ti formati koriste, na primer u tekstu razmernika rasporeda.

![image23](images/entries/69961f6faa732b683ccfb1ab539250b21ea5bd26.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Promenljiva \@scale_value
Uz novu podršku za podešavanja tekstualnih formata definisana podacima dodata je promenljiva izraza \@scale_value. Koristi se pri izračunavanju tih svojstava tokom iscrtavanja teksta razmernika i omogućava posebno oblikovanje svake oznake, na primer podebljavanje određenih rastojanja.

![image24](images/entries/ec2940b4222b8172403b20b0f70af0588c38f0cc.gif)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Opcije položaja oznaka razmernika
Razmernici rasporeda dobili su dodatne opcije stilizovanja sa dva podešavanja položaja oznaka. Možete odrediti da budu iznad ili ispod razmernika i da budu centrirane u segmentu ili na njegovom kraju.

![image25](images/entries/e571fc1811ccf58e007a7913600b65377e31ed41.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Pojednostavljivanje PDF i SVG izvoza
Prethodne verzije često su davale OGROMNE PDF i SVG datoteke jer su uključivale suvišna temena čije se razlike pri izlaznoj rezoluciji nisu videle. Sada se geometrije podrazumevano pojednostavljuju pri upisu i uklanjaju takva temena. Na primer, pri izvozu od 300 dpi uklanjaju se temena udaljena manje od 1/600 inča.

Novo podešavanje „Pojednostavi geometrije radi manje izlazne datoteke” dostupno je u dijalozima PDF i SVG izvoza rasporeda, atlasa i izveštaja.

Nema više bespotrebno složenih i velikih izvoznih datoteka QGIS rasporeda! Osim veličine, ranije su izazivale probleme u drugim aplikacijama poput Inkscape-a, koji se gušio u ogromnom broju temena i veoma usporavao\...

![image26](images/entries/7eea84e316a148c6872369d3df5fb63a6bc2f043.webp)

Razvoj ove mogućnosti finansirala je grupa za GeoPDF izvoz: pokrajina Forarlberg; kantoni Cug, Turgau i Nešatel; gradovi Beč i Dornbirn; Služba za informacije o biodiverzitetu za Povis i nacionalni park Brekon Bikons

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Bolji SVG izvoz sa slojevima
Korisnici su ukazali da je rad sa ranijim slojevitim SVG datotekama bio frustrirajući. Zato je u QGIS-u 3.10 izvoz prerađen: nazivi SVG slojeva sada odgovaraju nazivima u QGIS-u, pa dizajneri lakše razumeju sadržaj dokumenta. Više o ovoj i povezanim mogućnostima pročitajte [ovde](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/).

![image27](images/entries/dac35ad47f56dd24456df6d318359a0d70efeb15.webp)

Razvoj ove mogućnosti finansirala je grupa za GeoPDF izvoz

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Indikator ponovnog iscrtavanja karte rasporeda
Ranije nije bilo načina da se utvrdi da li je osvežavanje karte u uređivaču rasporeda završeno. Novi indikator na statusnoj traci pokazuje kada se iscrtavanje odvija u pozadini, pa više nema zabune.

![image28](images/entries/8c6426a723b9fdc1cead1949f3304db4763ecb9c.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: GeoPDF izvoz
Pri izvozu PDF-a iz QGIS-a sada postoji opcija GeoPDF. U kompatibilnom pregledniku možete uključivati i isključivati slojeve, pomerati i zumirati dokument i interaktivno pregledati objekte! GeoPDF se može ponovo uvesti u QGIS kao vektorski sloj, sa objektima na izvornim položajima i sa izvornim atributima.

GeoPDF izvoz dostupan je i za rasporede za štampu i za prikaz karte. Brojne opcije određuju, na primer, koji slojevi će biti interaktivni. Čak i više tema karte može se izvesti u jedan GeoPDF, pa čitaoci mogu interaktivno prelaziti između njih!

Za GeoPDF izvoz potreban je QGIS izgrađen sa GDAL-om 3.0 ili novijim.

Više pročitajte u tekstu [QGIS 3.10 voli GeoPDF](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/)

![image29](images/entries/9f73cce9c3f3ff81c6b66adab654ff4e23524ae1.webp)

Razvoj ove mogućnosti finansirala je grupa za GeoPDF izvoz: pokrajina Forarlberg; kantoni Cug, Turgau i Nešatel; gradovi Beč i Dornbirn; Služba za informacije o biodiverzitetu za Povis i nacionalni park Brekon Bikons

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Svojstva mreže definisana podacima
Dodata je kontrola mreža karte rasporeda podacima, radi veće prilagodljivosti izgleda i ponašanja. Šabloni rasporeda i atlasi sada mogu imati mreže koje dinamički reaguju na promene razmere karte.

Kontrola podacima sada je dostupna za:
- uključenost mreže
- intervale mreže po x i y
- pomeraje mreže po x i y
- veličinu i marginu okvira mreže
- rastojanje oznaka od okvira mreže
- veličinu krstića mreže
- debljinu linije okvira mreže

![image30](images/entries/e219a18e997a6506314c1777c94050bf4a69cf9b.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Dinamičke veličine segmenata mreže
Poput istoimenog podešavanja razmernika, nova opcija omogućava zadavanje opsega intervala mreže prema veličini stranice. Interval se dinamički računa prema obuhvatu i razmeri, izborom najveće praktične zaokružene vrednosti koja daje veličinu mreže u željenom rasponu.

Tako možete praviti rasporede i šablone sa mrežama koje se lepo prilagođavaju širokom rasponu razmera karte!

![image31](images/entries/245ada907ba2e14ad291dae54b93adb327b64225.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prostorni obeleživači za karte rasporeda
Još jedna dugo tražena novina QGIS-a 3.10 je dugme na traci svojstava karte rasporeda, koje direktno postavlja njen obuhvat na prostorni obeleživač!

![image32](images/entries/4b8ed681a38435a2f0bf299fd28f299e2873848c.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Izrazi
### Mogućnost: Nove funkcije izraza
- **attributes()**: vraća mapu svih atributa objekta, sa nazivima polja kao ključevima. Izrazi sada imaju prilagodljivu i pouzdanu podršku za mape, pa se svi atributi mogu brzo pretvoriti u mapu i koristiti sa tim praktičnim funkcijama!
- Funkcijama **to_date**, **to_datetime** i **to_time** dodati su opcioni parametri formata
- | **collect_geometries**: nova funkcija prikuplja skup geometrija u višedelni geometrijski objekat. Delovi se mogu zadati kao zasebni argumenti ili, prilagodljivije, kao niz. Omogućava izradu geometrija iterativnim pristupom, na primer transformisanjem niza dobijenog iz generate_series: | `collect_geometries( array_foreach( generate_series( 0, 330, 30), project($geometry, .2, radians(@element)) ) )` | Kao MultiPoint generator geometrije daje lep radijalni raspored tačaka oko središnje tačke objekta
- Nova varijanta funkcije izraza **make_line** prihvata niz tačaka. Omogućava izradu linija od promenljivog broja tačaka i od nizova dobijenih agregatnim funkcijama ili dinamički.

## Digitalizacija
### Mogućnost: Podrška za GPS vremenske oznake
Postojeće GPS funkcije prerađene su u QGIS-u 3.10 novim opcijama za automatsko preuzimanje i čuvanje vremenskih oznaka uz GPS objekte.

Razvoj ove mogućnosti finansirao je [NIWA](https://niwa.co.nz/)

Ovu mogućnost je razvio [Alessandro Pasotti (North Road)](http://north-road.com)
### Mogućnost: Izuzeci dozvoljenih praznina
U QGIS-u 3.4 uvedene su topološke provere slojeva pri svakom čuvanju. U verziji 3.10 provera praznina ima novu opciju kojom određene praznine označavate kao dozvoljene. Izuzeci se čuvaju u zasebnom podesivom sloju. Kada se otkrije praznina, možete je popraviti ili jednim dugmetom dodati dozvoljenim izuzecima.

![image33](images/entries/4a7b306942755ac96cfa9bc97abbfd7815d17ad4.webp)

Razvoj ove mogućnosti finansirao je [kanton Zoloturn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Upravljanje podacima
### Mogućnost: Složeni strani ključevi
U QGIS-u 3.10 mogu se praviti relacije slojeva sa složenim stranim ključevima. Potpuno je podržano uređivanje nadređenih i podređenih objekata povezanih kroz više atributa. Funkcija je dostupna na kartici Relacije u svojstvima projekta.

![image34](images/entries/6b2177a5781bc2d5cdfb63f121501a734897e4a1.webp)

Razvoj ove mogućnosti finansirala je [Geološka služba Kalifornije](https://www.conservation.ca.gov/cgs)

Ovu mogućnost je razvio [OPENGIS.ch](https://www.opengis.ch)
### Mogućnost: Kružne zavisnosti podataka
Da li ste imali probleme sa prijanjanjem pri uređivanju objekta koji istovremeno menja neko drugi ili okidač baze? Zavisnosti podataka osvežavaju povezane slojeve pri promeni podataka. Podrška je proširena i na osvežavanje samog izmenjenog sloja, odnosno kružne zavisnosti, na primer međuzavisnog tačkastog i linijskog sloja. Nema više prijanjanja na objekte koji više ne postoje!

Više informacija nalazi se u [zahtevu za uključivanje izmene](https://github.com/qgis/QGIS/pull/30947)

![image35](images/entries/3b93e7b25eef3e3f149ba8db022e467258a74116.webp)

Razvoj ove mogućnosti finansirao je [QGIS.org](https://qgis.org)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Obrasci i vidžeti
### Mogućnost: Trenutno ažuriranje zavisnih vidžeta
Vrednosti vidžeta ažuriraju se odmah pri uređivanju povezanih polja. Kada podrazumevana vrednost vidžeta A zavisi od vidžeta B, menja se čim se B uredi.

![image36](images/entries/0f24e8e2746cb4b7890d015c2ae476f1f1bf96ef.webp)

Razvoj ove mogućnosti finansirao je [kanton Šafhauzen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](http://www.opengis.ch)
## Alatke za analizu
### Mogućnost: Sačuvani izrazi filtera tabela atributa
Ranije verzije omogućavale su filtriranje tabele atributa prilagođenim izrazom, ali se izraz gubio pri zatvaranju tabele. Dijalog sada omogućava čuvanje i upravljanje tim filterima. Možete napraviti ličnu zbirku korisnih filtera, uvek dostupnu za ponovnu upotrebu sa nekoliko klikova!

![image37](images/entries/d6791d32d649fdc3b2e86aa257a33796391e13e0.webp)

Razvoj ove mogućnosti finansirao je [kanton Šafhauzen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Novi operatori rasterskog kalkulatora
Vi tražite, mi slušamo: `abs`, `min` i `max` sada su dostupni u interfejsu rasterskog kalkulatora!

![image38](images/entries/8a0081e087a6f9ff9180615f34bb56ea6dccc649.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.qcooperative.net)
## Обрада
### Mogućnost: Novi algoritam „Tačka u sloj”
Algoritam izrađuje novi vektorski sloj sa jednim objektom čija geometrija odgovara parametru tačke. U modelima pretvara tačkasti ulaz u sloj koji mogu koristiti drugi algoritmi sa ulaznim slojem.

![image39](images/entries/9f61759f0b8d6a61ea070a5328c4f641c582778e.webp)

Ovu mogućnost je razvio Olivier Dalang
### Mogućnost: Napredni parametri modela
Pri definisanju ulaza modela Obrade parametri se mogu označiti kao napredne opcije. One su podrazumevano skrivene kada se model pokreće iz panela alatki za obradu.

![image40](images/entries/d9224e26da62b092d56fd091195942d4142e9bd7.webp)

Ovu mogućnost razvio je Alex Bruy
### Mogućnost: Slobodni dodatni parametri u svim GDAL algoritmima
Svim GDAL algoritmima dodat je opcioni parametar „Dodatni parametri komandne linije”, koristan za prosleđivanje posebnih argumenata koji nisu dostupni u interfejsu.

![image41](images/entries/18f42d184246ed167be10dee72f5000671d7ac01.webp)

Ovu mogućnost razvio je Alex Bruy
### Mogućnost: Veličina metapločice za XYZ pločice
Pri generisanju XYZ pločica sada možete zadati prilagođenu veličinu metapločice. Veće vrednosti mogu ubrzati iscrtavanje i dati bolje oznake sa manje praznina, uz veću potrošnju memorije.

![image42](images/entries/471f15d2616ffc1531c8eef95d4d8ed87d161998.webp)

Ovu mogućnost razvio je Martin Dobias
### Mogućnost: Novi tip parametra za boje
QGIS 3.10 donosi novi parametar modela i skripti Obrade kojim korisnik bira boju. Koristan je za sve modele i algoritme koji je zahtevaju kao ulaz!

![image43](images/entries/87cae0401b93aa308c156a615e63a71e98d25980.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi algoritam „Izradi bazu stilova iz projekta”
Algoritam izdvaja sve objekte stila iz QGIS projekta, simbole, prelive boja, tekstualne formate i podešavanja oznaka, i čuva ih u novoj XML bazi stilova. Njome se može upravljati i može se uvesti u upravljaču stilovima.

![image44](images/entries/8d6075eb1c4fc38b76f9761836048e940be408f8.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](https://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Filter datoteka i podrazumevane vrednosti ulaza datoteka i direktorijuma u modelima
Za ulazne datoteke i direktorijume modela Obrade dodato je podešavanje filtera, sa nekim standardnim formatima kao opcionim šablonom, kao i zadavanje podrazumevane vrednosti.

![image45](images/entries/94fe90f54308a81c5f031066c132e1ad5e8e6ac2.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi algoritam „Objedini baze stilova”
Novi algoritam objedinjuje više QGIS baza stilova u jednu izlaznu bazu. Simboli sa istim nazivima u različitim izvornim bazama preimenuju se tako da u objedinjenoj bazi imaju jedinstvene nazive. Korisnicima pruža jednostavan način spajanja zasebnih baza.

Odlično radi sa rezultatima grupnog pokretanja algoritma „Izradi bazu stilova iz projekta”!

![image46](images/entries/479f2a711f8c4b254e72348eda3c79187d4117f2.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](https://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Generisanje XYZ pločica u više niti
Postojeći algoritam generisanja XYZ pločica optimizovan je i sada koristi više niti obrade.

![image47](images/entries/60aac076d447f244dd232a8e8766a109032a9540.webp)

Ovu mogućnost je razvio Isghj5
### Mogućnost: Novi algoritmi uvoza i izvoza obeleživača u slojeve karte
Uz preradu prostornih obeleživača u QGIS-u 3.10 dodati su algoritmi Obrade za izradu obeleživača prema objektima sloja i izvoz obuhvata postojećih obeleživača u novi poligonski sloj.

![image48](images/entries/d0471bc7ea65e476537c8828a7850a64ca9120ef.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi algoritam „Razdvoji objekte prema znaku”
Potpuno novi algoritam deli objekte na više izlaznih objekata razdvajanjem vrednosti polja zadatim znakom.

Na primer, ako jedno polje sadrži više vrednosti razdvojenih zarezima, algoritam ih raspoređuje u zasebne izlazne objekte. Geometrije i ostali atributi ostaju nepromenjeni.

Radi veće prilagodljivosti, razdvajač može biti i regularni izraz.

Algoritam je namenjen modelima sa više spojenih vrednosti u jednom atributu, na primer geokodiranju tabele sa zapisima „address1,address2,address3”.

![image49](images/entries/a0adf902641c8ace142d9749e632e114262342cd.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](https://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi algoritam Uspon duž linije
Ranije dostupan kao dodatak, algoritam „Uspon duž linije” sada je uključen u osnovni QGIS. Izračunava zbirne visinske razlike ulaznih linija prema Z vrednostima njihovih temena. Vraća kopiju sloja sa dodatnim atributima ukupnog uspona i spusta i najmanjom i najvećom Z vrednošću svake linije.

![image50](images/entries/1b68212fa4a991c79f7d352b5ee3798d0e9a10a3.webp)

Ovu mogućnost razvili su [Håvard Tveite (NMBU) i Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Mogućnost: Prenos algoritma izrade mreže u C++
Algoritam izrade mreže prenet je iz Python-a u C++ radi ubrzanja. Sada radi znatno brže i u razumnom vremenu izrađuje pravilne vektorske mreže visoke rezolucije na ogromnim područjima, na primer celim državama, u obliku tačaka, linija, pravougaonika, rombova i šestougaonika.

![image51](images/entries/6ef35bc88e69aaf92f5f223249bf792ffd4d28d5.webp)

Razvoj ove mogućnosti finansirao je [Clemens Raffler](https://twitter.com/root676)

Ovu mogućnost je razvio [Clemens Raffler](https://github.com/root676)
## Претраживач
### Mogućnost: Izdvajanje simbola iz QGIS projekata u pregledaču
Panel QGIS pregledača postaje sve moćniji! U verziji 3.10 desnim klikom na projekat dostupna je nova opcija „Izdvoji simbole”. Otvara upravljač stilovima sa svim simbolima, prelivima, tekstualnim formatima i podešavanjima oznaka iz izabranog projekta, radi lakog pregleda i izvoza.

![image52](images/entries/4c9dd54203cbce44f91e85ed1ff01f1cbb4a40c5.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Опште
### Mogućnost: Novosti na početnoj stranici
Na početnoj stranici sada se prikazuje uređivani tok QGIS vesti. Konačno imamo direktan kanal za projektne novosti prema SVIM korisnicima! Očekujte zanimljive vesti, savete i događaje!

![image53](images/entries/d3822539302bcd15ae05ef697abafaa1aa5c3ae4.webp)

Razvoj ove mogućnosti finansirao je QGIS.org

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Miliradijani po SI definiciji i NATO artiljerijski hiljaditi
QGIS 3.10 omogućava merenje uglova u dve nove jedinice: miliradijanima prema SI definiciji i NATO artiljerijskim hiljaditim.

![image54](images/entries/f208b7c32bfe608a448dc2e9359de20e3e4397dd.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Filtriranje dijaloga prilagođavanja interfejsa
Dijalogu prilagođavanja interfejsa dodato je polje za pretragu koje filtrira vidžete i olakšava pronalaženje onog koji želite da prilagodite\...

![image55](images/entries/57f395b303ba963e67242e0f2cfe7104e61f2ad0.webp)

Ovu mogućnost je razvio DelazJ
### Mogućnost: Bolje automatsko popravljanje neispravnih slojeva
Kada se putanja sloja u projektu ispravi, QGIS 3.10 automatski pregledava ostale neispravne putanje i pokušava da popravi one koje su upućivale na istu izvornu neispravnu putanju datoteke. Svaka promena koja ubrzava ovaj posao je dobrodošla!

![image56](images/entries/0119e6f0b3d950d613d224d7bbd53a38575b3579.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prostorne obeleživače podigli smo na viši nivo!
Potpuno smo preradili prikaz i upravljanje prostornim obeleživačima u QGIS-u 3.10. Sada se prikazuju u panelu pregledača i mogu se grupisati u prilagođene kategorisane direktorijume. Tako je mnogo lakše kretati se kroz njih i upravljati njima.

Dodat je i potpuno nov dijalog uređivača obeleživača sa vidžetom prostornog obuhvata, koji znatno olakšava uređivanje.

Obeleživači se sada mogu prevlačiti na prikaze karte, pa se i dodatni prikazi mogu zumirati na određeni obeleživač. Tako dobro rade u projektima sa više prikaza: samo ih prevucite na željeni prikaz.

![image57](images/entries/8329961bfa04631c5a970888f9a21bad66ddc6fa.webp)

Ovu mogućnost razvili su Mathieu Pellerin i Nyall Dawson
### Mogućnost: Radnja „Ponovo izaberi objekte” u meniju Uređivanje — Izbor
Da li ste nekada deset minuta pažljivo birali objekte, a zatim slučajnim klikom poništili ceo izbor? Ova mogućnost je za vas! Posle poništavanja izbora možete ga vratiti novom opcijom „Ponovo izaberi objekte” u meniju Uređivanje.

![image58](images/entries/e1234a3ca30866b91f64f97b83fdf0fb90838cb6.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Paralelna izgradnja indeksa prijanjanja
Ideja je paralelno izračunavanje keša prijanjanja za svaki sloj umesto uzastopnog, bez blokiranja rada. QGIS zato ostaje upotrebljiv dok se keš gradi. Na primer, korisnik može početi uređivanje čvorova i pre završetka izgradnje.

Ovu mogućnost je razvila Oslandia
### Mogućnost: Šabloni QGIS projekata
QGIS 3.10 omogućava neposredno korišćenje šablona projekata sa početne stranice. Šabloni se sada mogu distribuirati celoj organizaciji smeštanjem u sistemski direktorijum, pored već postojeće mogućnosti smeštanja u direktorijum korisničkog profila.

![image59](images/entries/5adaa5a973e0b232bae3a8dbab8739c8887ac70e.webp)

Razvoj ove mogućnosti finansirao je [projekat QGIS](https://www.qgis.org)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Dobavljači podataka
### Mogućnost: Čitanje i upis .shz i .shp.zip datoteka
U izgradnjama QGIS-a sa GDAL-om 3.1 sada možete otvoriti i uređivati ZIP komprimovane shapefile datoteke sa jednim slojem (.shz) ili više slojeva (.shp.zip). Bez obzira na stav u raspravi shapefile ili GeoPackage, mogućnost čuvanja shapefile-a u jednoj datoteci i urednijih direktorijuma svakako je dobrodošla!

Ovu mogućnost razvio je Even Rouault
### Mogućnost: Autentifikacija Oracle dobavljača
Oracle dobavljač ažuriran je potpunom podrškom za ugrađeni sistem autentifikacije QGIS-a.

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: Bolja podrška za PostGIS rastere
PostGIS rasterski slojevi sada se prikazuju u pregledaču i upravljaču izvorima podataka, radi lakšeg upravljanja i dodavanja u projekte. Pregledač za sada podržava samo čitanje: rasteri se ne mogu prevlačiti u PostGIS bazu.

Ovu mogućnost razvio je Alessandro Pasotti
### Mogućnost: Oracle — transakcije baze podataka
Za verziju 3.10 Oracle dobavljaču dodata je podrška za uređivanje slojeva kroz transakcije.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Z/M dimenzije u slojevima razgraničenog teksta
Dobavljaču razgraničenog teksta dodata je opciona podrška za Z i M polja, što omogućava izradu slojeva sa tim dimenzijama direktno iz CSV datoteka.

![image60](images/entries/bfaa5fc4c03d27e5345475172f5e7bdb20a4f6ff.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Statički dobavljači podataka
Veliki posao u pozadini za QGIS 3.10 bila je prerada infrastrukture dobavljača. Oni sada podržavaju i dinamičko i statičko povezivanje. To je bio preduslov za izgradnju QGIS biblioteka na platformama bez dinamičkog povezivanja, kao što je iOS. Alatke zasnovane na QGIS-u, poput aplikacije Input za prikupljanje podataka, tako se mogu distribuirati i za iOS uređaje!

Razvoj ove mogućnosti finansirao je [Lutra Consulting Ltd.](http://www.lutraconsulting.co.uk)

Ovu mogućnost razvili su [Peter Petrik i Martin Dobias](http://www.lutraconsulting.co.uk/about)
## QGIS Server
### Mogućnost: Korišćenje SVG-a u QGIS Server-u
Ranije verzije QGIS Server-a imale su probleme sa iscrtavanjem udaljenih SVG datoteka u projektu, na primer sa spoljnih HTTP servera. Preuzimanje ovih resursa je unapređeno, pa se udaljene SVG putanje mogu koristiti u slojevima i objaviti kao WMS bez problema sa iscrtavanjem.

![image61](images/entries/71d731c71f864fcb542f2f7ec52c68e4c03068d3.webp)

Razvoj ove mogućnosti finansirao je [Ifremer](https://sextant.ifremer.fr/)

Ovu mogućnost je razvio [René-Luc D'Hont (3Liz)](https://www.3liz.com/)
### Mogućnost: WMS dimenzije
U QGIS-u 3.10 WMS server može podržavati različite dimenzije, poput vremena, visine i drugih. Definišu se na nivou sloja i WMS klijent ih može koristiti za filtriranje traženih informacija. WMS vreme je deo WMS dimenzija.

![image62](images/entries/45744c5a4a4c94e1c71a91bcfa7b672333002e75.webp)

Razvoj ove mogućnosti finansirao je [Ifremer](https://sextant.ifremer.fr/)

Ovu mogućnost je razvio [René-Luc D'Hont (3Liz)](https://www.3liz.com/)
### Mogućnost: Serverska podrška za OAPIF, poznat i kao WFS3
QGIS Server 3.10 jedan je od prvih prostornih servera koji podržavaju novi standard [OGC API - Features - Part 1: Core](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html), poznat i kao WFS3!

Potpuno nova realizacija pruža HTML i JSON servis za razvoj veb karata, uključujući jednostavan WebGIS interfejs dostupan odmah, koji se lako prilagođava sistemom HTML šablona.

Više informacija nalazi se u [dokumentaciji](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html#wfs3-ogc-api-features)

![image63](images/entries/81af9beefcd8522ecc0f953b2a6b9b4895e35675.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.qcooperative.net)
## Mogućnosti programiranja
### Mogućnost: Nova klasa QgsBookmarkManager
Pridružena QgsProject-u i QgsApplication-u, nova klasa pruža stabilan i podržan način upravljanja projektnim i globalnim obeleživačima, za razliku od starog nedokumentovanog i nestabilnog direktnog menjanja ključeva projekta ili SQLite baze. Dodaci i skripte sada mogu čitati i menjati prostorne obeleživače i upravljati njima!

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi API za veze dobavljača sa bazama
Zahvaljujući QGIS grant programu dostupan je [novi API](https://github.com/qgis/QGIS/pull/31190) za ujednačeno upravljanje vezama sa bazama podataka. Pruža korisne metode kojima autori dodataka pristupaju informacijama o tabelama, šemama i drugim elementima, izvršavaju proizvoljne SQL upite i dobijaju rezultate u praktičnom Python nizu.

Razvoj ove mogućnosti finansirao je QGIS

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.qcooperative.net)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| Pad pri brisanju stavki rasporeda za štampu | [#31549](https://github.com/qgis/QGIS/issues/31549) |  |  |
| Python greška upravljača bazama | [#31457](https://github.com/qgis/QGIS/issues/31457) |  |  |
| QGIS 3.4.11: klik na PDF URL u GetFeatureInfo odgovoru izaziva grešku | [#31542](https://github.com/qgis/QGIS/issues/31542) | Već sam ispravio u 3.8 i razvojnoj grani master |  |
| Praćenje datoteke ne dodaje nove kolone | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Gubitak pozadine oznaka iz starijeg projekta ili stila | [#31427](https://github.com/qgis/QGIS/issues/31427) | [PR #3164](https://github.com/qgis/QGIS/pull/31647) |  |
| Dijalog „Tekstualni formati” omogućava promenu svojstava bafera i kada iscrtavanje tekstualnog bafera nije uključeno | [#31428](https://github.com/qgis/QGIS/issues/31428) | [PR #3173](https://github.com/qgis/QGIS/pull/31734) |  |
| Vidžet kartice simbolike ne širi se horizontalno prema širini dijaloga svojstava sloja | [#31449](https://github.com/qgis/QGIS/issues/31449) | [PR #3166](https://github.com/qgis/QGIS/pull/31665) |  |
| Praćenje datoteke ne dodaje nove kolone | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Neprijavljeno, ali povezano sa #31452 | [PR #3168](https://github.com/qgis/QGIS/pull/31688) |  |  |
| Nije moguće dodati WMS servis u QGIS, iako isti URL radi u drugim klijentima | [#31661](https://github.com/qgis/QGIS/issues/31661) |  |  |
| QGIS Server — preuzimanje mogućnosti nije uspelo: neuspešno SSL rukovanje | [#31675](https://github.com/qgis/QGIS/issues/31675) |  |  |
| Prividna regresija u množenju uslovnih izraza rasterskog kalkulatora | [#31193](https://github.com/qgis/QGIS/issues/31193) | [PR #3169](https://github.com/qgis/QGIS/pull/31690) |  |
| Neispravne radnje GPKG-a u pregledaču | [#31730](https://github.com/qgis/QGIS/issues/31730) | [PR #3173](https://github.com/qgis/QGIS/pull/31731) |  |
| Promena veličine upravljača izvorima ne menja veličinu panela van fokusa | [#31732](https://github.com/qgis/QGIS/issues/31732) | [PR #3174](https://github.com/qgis/QGIS/pull/31741) |  |
| Obrada na mestu iz višedelnih u jednodelne objekte ne poštuje ograničenja jedinstvenosti | [#31634](https://github.com/qgis/QGIS/issues/31634) | [PR #3175](https://github.com/qgis/QGIS/pull/31750) | [PR #3181](https://github.com/qgis/QGIS/pull/31810) |
| Pad pri dodavanju legende kroz Python | [#31713](https://github.com/qgis/QGIS/issues/31713) |  |  |
| Interfejs: legenda se ne osvežava posle ažuriranja granica klasifikacije | [#31643](https://github.com/qgis/QGIS/issues/31643) | Nije pogođeno | [PR #3183](https://github.com/qgis/QGIS/pull/31834) |
| Interfejs: poruka o grešci PostGIS sloja nije korisna, nestaje i ne bi trebalo da se pojavljuje | [#31799](https://github.com/qgis/QGIS/issues/31799) | [PR #3184](https://github.com/qgis/QGIS/pull/31841) |  |
| Serverski kontekstni GetLegendGraphics zahtev (BBOX) ne uspeva bez WIDTH i HEIGHT | [#31846](https://github.com/qgis/QGIS/issues/31846) | [PR #3186](https://github.com/qgis/QGIS/pull/31865) | [PR #3188](https://github.com/qgis/QGIS/pull/31882) |
| Pad pri produžavanju ili skraćivanju | [#31864](https://github.com/qgis/QGIS/issues/31864) |  |  |
| Interfejs: svaki klik na kontrolu broja klasa pokreće radnju dvaput | [#31635](https://github.com/qgis/QGIS/issues/31635) | [PR #3187](https://github.com/qgis/QGIS/pull/31871) |  |
| GPKG projekat ne označava se kao izmenjen posle brisanja iz skladišta | [#30550](https://github.com/qgis/QGIS/issues/30550) | [PR #3187](https://github.com/qgis/QGIS/pull/31876) |  |
| Ispravka neprijavljenog problema pretvaranja QVariantList-a u JSON u QgsJsonUtils | neprijavljeno | [PR #3192](https://github.com/qgis/QGIS/pull/31920) |  |
| Pad pri dodavanju WMS-a | [#31927](https://github.com/qgis/QGIS/issues/31927) | [#31927](https://github.com/qgis/QGIS/issues/31927) | [PR #3197](https://github.com/qgis/QGIS/pull/31979) |
| Promena znaka u rasterskom kalkulatoru ne radi kada je uključen OpenCL | [#32023](https://github.com/qgis/QGIS/issues/32023) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Jedinice prijanjanja uvek prikazuju metre i kada projekat koristi druge jedinice | [#31961](https://github.com/qgis/QGIS/issues/31961) | [PR #3201](https://github.com/qgis/QGIS/pull/32018) |  |
| QGIS rasterski kalkulator vraća rastere samo sa vrednostima bez podataka | [#32025](https://github.com/qgis/QGIS/issues/32025) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Problem pri otvaranju projekata iz PostgreSQL-a | [#32050](https://github.com/qgis/QGIS/issues/32050) | [PR #3206](https://github.com/qgis/QGIS/pull/32062) |  |
| GetLegendGraphic prikazuje sve iste simbole za legendu zasnovanu na sadržaju | [#32020](https://github.com/qgis/QGIS/issues/32020) |  |  |
| WFS ne prepoznaje oglašeni GeoJSON outputFormat tekst | [#32065](https://github.com/qgis/QGIS/issues/32065) | [PR #3210](https://github.com/qgis/QGIS/pull/32106) |  |
| Izrada indeksa u GeoPackage-u ne uspeva (QGIS 3.8.3) | [#32094](https://github.com/qgis/QGIS/issues/32094) |  |  |
| Opcija upravljača bazama „Napravi jednodelne umesto višedelnih geometrija” pri uvozu ne radi | [#32089](https://github.com/qgis/QGIS/issues/32089) | [PR #3210](https://github.com/qgis/QGIS/pull/32108) |  |
| GetLegendGraphic prikazuje sve iste simbole za legendu zasnovanu na sadržaju | [#32020](https://github.com/qgis/QGIS/issues/32020) | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| Problem kontekstne WFS legende kada se CRS prikaza razlikuje od CRS-a sloja | neprijavljeno | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| PostGIS/GeoJSON: nije moguć unos negativnih brojeva u celobrojna polja | [#32149](https://github.com/qgis/QGIS/issues/32149) | [PR #3216](https://github.com/qgis/QGIS/pull/32161) |  |
| Kartica Informacije u svojstvima WMS sloja ne reaguje ako servis ima mnogo slojeva | [#32213](https://github.com/qgis/QGIS/issues/32213) | [PR #3226](https://github.com/qgis/QGIS/pull/32269) |  |
| Interfejs izvora podataka: višeredni komentari PostgreSQL tabela otežavaju čitanje tabelarnog pregleda | [#32257](https://github.com/qgis/QGIS/issues/32257) | [PR #3233](https://github.com/qgis/QGIS/pull/32336) |  |
| Još dereferenciranja null pokazivača kada su dodaci isključeni | [#32347](https://github.com/qgis/QGIS/issues/32347) | [PR #3235](https://github.com/qgis/QGIS/pull/32351) |  |
| Dereferenciranje null pokazivača kada su dodaci isključeni | [#32338](https://github.com/qgis/QGIS/issues/32338) | [PR #3234](https://github.com/qgis/QGIS/pull/32345) |  |
| Numeričke funkcije spajanja objekata i spajanja atributa objekata ne rade | [PR #3236](https://github.com/qgis/QGIS/pull/32360) | [PR #3236](https://github.com/qgis/QGIS/pull/32360) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.itopen.it/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| GDAL skripte obrade zahtevaju navođenje naziva atributa pod navodnicima | [#30878](https://github.com/qgis/QGIS/issues/30878) | [PR #3171](https://github.com/qgis/QGIS/pull/31712) | [PR #3171](https://github.com/qgis/QGIS/pull/31717) |
| GDAL algoritmi obrade ne rade ispravno sa ulaznim WFS slojevima | [#29663](https://github.com/qgis/QGIS/issues/29663) | [PR #3173](https://github.com/qgis/QGIS/pull/31735) |  |
| SHP datoteke u ZIP arhivama ne mogu se koristiti u Obradi sa spoljnim dobavljačima poput SAGA-e i GRASS-a | [#29001](https://github.com/qgis/QGIS/issues/29001) | [PR #3174](https://github.com/qgis/QGIS/pull/31744) | [PR #3178](https://github.com/qgis/QGIS/pull/31787) |
| Nije moguće promeniti korišćenje izabranih objekata u kombinovanom polju sloja Obrade | [#30636](https://github.com/qgis/QGIS/issues/30636) | [PR #3173](https://github.com/qgis/QGIS/pull/31739) |  |
| Povezivanje sa PostGIS bazom ne uspeva kroz „Sloj — Dodaj PostGIS sloj” kada baza ima neuobičajene nazive tabela | [#27040](https://github.com/qgis/QGIS/issues/27040) | [PR #3176](https://github.com/qgis/QGIS/pull/31763) |  |
| GRASS v.build.polylines ne radi u QGIS-u 3.4.10 | [#31037](https://github.com/qgis/QGIS/issues/31037) |  |  |
| Algoritmi obrade napisani dekoratorom \@alg ne dobijaju ikonicu zupčanika | [#31252](https://github.com/qgis/QGIS/issues/31252) | [PR #3188](https://github.com/qgis/QGIS/pull/31887) |  |
| v.drape — nema 25D izvoza u SpatiaLite formatu | [#30066](https://github.com/qgis/QGIS/issues/30066) |  |  |
| URL servisa ne može sadržati prilagođene parametre upita | [#26761](https://github.com/qgis/QGIS/issues/26761) |  |  |
| Obrada: Python greška pri pokretanju | [#29535](https://github.com/qgis/QGIS/issues/29535) |  |  |
| Čuvanje izlaza algoritma Pakovanje slojeva u podrazumevani privremeni izlaz ne ostavlja rezultat | [#30535](https://github.com/qgis/QGIS/issues/30535) |  |  |
| \[Georeferencer\] GDAL skripta ne postavlja ciljni prostorni referentni sistem | [#31353](https://github.com/qgis/QGIS/issues/31353) | [PR #3189](https://github.com/qgis/QGIS/pull/31898) |  |
| Algoritam „Izgradi virtuelni vektor” sada ne uspeva u određenim slučajevima | [#29336](https://github.com/qgis/QGIS/issues/29336) | [PR #3190](https://github.com/qgis/QGIS/pull/31901) |  |
| Neprijavljen problem nedostajućeg uvoza u dijalogu algoritama obrade | neprijavljeno | [PR #3190](https://github.com/qgis/QGIS/pull/31902) |  |
| Upravljač bazama: Python greška pri kliku na „Uredi tabelu” ako je tabela PostGIS raster | [#30214](https://github.com/qgis/QGIS/issues/30214) | [PR #3190](https://github.com/qgis/QGIS/pull/31904) |  |
| Upravljač bazama: preimenovanje PostGIS geometrijske kolone dovodi do gubitka tipa geometrije i prostornog referentnog sistema | [#27613](https://github.com/qgis/QGIS/issues/27613) | [PR #3192](https://github.com/qgis/QGIS/pull/31929) |  |
| Georeferencer pri ponovnom otvaranju pogrešno prikazuje poslednju sliku | [#26700](https://github.com/qgis/QGIS/issues/26700) | [PR #3193](https://github.com/qgis/QGIS/pull/31932) |  |
| Upravljač bazama: dijalog izrade sloja treba zatvoriti ili isprazniti kada se novi sloj napravi | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #3195](https://github.com/qgis/QGIS/pull/31956) |  |
| \[Sačuvaj vektor kao…\] Ekstenzija u nazivu datoteke ne menja se pri promeni formata | [#26054](https://github.com/qgis/QGIS/issues/26054) | [PR #3196](https://github.com/qgis/QGIS/pull/31960) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Ispravke grešaka koje je uradio Peter Petrik
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| Ponovljiv pad: dobijanje QgsHighlight instance sačuvane kao svojstvo vidžeta | [#30766](https://github.com/qgis/QGIS/issues/30766) | [PR #3173](https://github.com/qgis/QGIS/pull/31733) | [PR #3197](https://github.com/qgis/QGIS/pull/31977) |
| Stilizovanje mrežnog sloja ne reaguje na prvu promenu preliva boja | [#29188](https://github.com/qgis/QGIS/issues/29188) | [PR #3198](https://github.com/qgis/QGIS/pull/31981) |  |
| QGIS se srušio pri zatvaranju u QSortFilterProxyModel | [#31721](https://github.com/qgis/QGIS/issues/31721) |  |  |
| QGIS se zamrzava | [#29742](https://github.com/qgis/QGIS/issues/29742) |  |  |
| Pad pri pokušaju čuvanja projekta | [#29896](https://github.com/qgis/QGIS/issues/29896) |  |  |
| Pad pri izlasku sa uključenom naprednom digitalizacijom | [#29143](https://github.com/qgis/QGIS/issues/29143) |  |  |
| Preimenovanje macOS aplikacije izaziva grešku autentifikacije | [#32163](https://github.com/qgis/QGIS/issues/32163) |  |  |
| QGIS se ne može otvoriti posle ažuriranja na Mac OS Catalina | [#32167](https://github.com/qgis/QGIS/issues/32167) |  |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| QGIS razvojna verzija pada pri izlasku u QgsCoordinateTransformPrivate::freeProj na Windows-u | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3176](https://github.com/qgis/QGIS/pull/31764) | [Izmena 08bb3fe](https://github.com/qgis/QGIS/commit/08bb3fea3fc3f574755ecc0a7dc8381a9822e4cd) |
| QGIS razvojna verzija pada pri izlasku u QgsCoordinateTransformPrivate::freeProj na Windows-u | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3184](https://github.com/qgis/QGIS/pull/31848) | [PR #3185](https://github.com/qgis/QGIS/pull/31850) |
| QGIS WFS uklanja viewparam KVP iz WFS zahteva za objekte | [#31026](https://github.com/qgis/QGIS/issues/31026) | [PR #3176](https://github.com/qgis/QGIS/pull/31765) | [PR #3188](https://github.com/qgis/QGIS/pull/31883) |
| Pad: desni klik na sliku — izvoz — sačuvaj kao — „Sačuvaj rasterski sloj kao” | [#30937](https://github.com/qgis/QGIS/issues/30937) | [PR #3176](https://github.com/qgis/QGIS/pull/31766) | [PR #3178](https://github.com/qgis/QGIS/pull/31780) |
| Pad pri otkrivanju relacija PostgreSQL slojeva | [#31213](https://github.com/qgis/QGIS/issues/31213) | [PR #3176](https://github.com/qgis/QGIS/pull/31768) | [PR #3177](https://github.com/qgis/QGIS/pull/31779) |
| Izvoz rastera kao sirovih podataka u GeoPackage ne uspeva bez poruke | [#30644](https://github.com/qgis/QGIS/issues/30644) | [PR #3177](https://github.com/qgis/QGIS/pull/31771) | [PR #3178](https://github.com/qgis/QGIS/pull/31781) |
| QGIS se ruši posle isključivanja GDAL drajvera koji projekat koristi | [#29212](https://github.com/qgis/QGIS/issues/29212) | [PR #3177](https://github.com/qgis/QGIS/pull/31772) | [PR #3180](https://github.com/qgis/QGIS/pull/31802) |
| Pad pri izvozu u GS7BG format | [#31775](https://github.com/qgis/QGIS/issues/31775) | [PR #3178](https://github.com/qgis/QGIS/pull/31785) | [PR #3183](https://github.com/qgis/QGIS/pull/31836) |
| pgdump više nije prepoznat format za GDAL/OGR algoritam pretvaranja formata | [#31421](https://github.com/qgis/QGIS/issues/31421) | [PR #3181](https://github.com/qgis/QGIS/pull/31811) | nije vredno |
| PBF datoteke ne učitavaju se ispravno | [#31062](https://github.com/qgis/QGIS/issues/31062) | [PR #3181](https://github.com/qgis/QGIS/pull/31812) | [PR #31835](https://github.com/qgis/QGIS/pull/31835) |
| Greška pri uvozu pokrivača sa GeoServer WFS servisa | [#29844](https://github.com/qgis/QGIS/issues/29844) | [PR #31813](https://github.com/qgis/QGIS/pull/31813) | [PR #31867](https://github.com/qgis/QGIS/pull/31867) |
| Broj objekata mrežnog GeoJSON-a ne ažurira se pri osvežavanju | [#30518](https://github.com/qgis/QGIS/issues/30518) | [PR #31860](https://github.com/qgis/QGIS/pull/31860) | nije vredno |
| Izmene GeoJSON izvora više se ne čuvaju | [#28580](https://github.com/qgis/QGIS/issues/28580) | GDAL <https://github.com/OSGeo/gdal/pull/1846> | Preneto u grane održavanja GDAL-a 3.0 i 2.4 |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| Dodavanje PostGIS rastera iz upravljača bazama traži lozinku za svako dodavanje | [#31162](https://github.com/qgis/QGIS/issues/31162) |  |  |
| \[obrada\] segmentizebymaxdistance uvodi QGIS u beskrajnu procesorsku petlju | [#31832](https://github.com/qgis/QGIS/issues/31832) | [Izmena 6942b4b9](https://github.com/qgis/QGIS/commit/6942b4b93d252bc3a031db08a34f378d8d3c726d) | [Izmena 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) |
| Datoteka INSTALL ne može pronaći doc/api/html | [#31842](https://github.com/qgis/QGIS/issues/31842) | [Izmena 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) | n/a |
| QGIS je prekinut signalom 11 \# pri pokretanju | [#31350](https://github.com/qgis/QGIS/issues/31350) |  |  |
| Datoteke skladišta menja `make check` | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #31980](https://github.com/qgis/QGIS/pull/31980) |  |
| CMake greška u cmake/FindGEOS.cmake:162 | [#32170](https://github.com/qgis/QGIS/issues/32170) | [Izmena bc9bb888](https://github.com/qgis/QGIS/commit/bc9bb8880a3db5a05c697f5d56708757a2ce999d) | [Izmena 27f13936](https://github.com/qgis/QGIS/commit/27f13936afd970d766f398584a1ea509dc15b907) |
| Lažna potvrda uspeha iz committChanges OGR dobavljača | [#32144](https://github.com/qgis/QGIS/issues/32144) | [Izmena f421dc4f](https://github.com/qgis/QGIS/commit/f421dc4f92cfc019eec9823556d3c8f3e9589d95) | [Izmena 136cec24](https://github.com/qgis/QGIS/commit/136cec244111748627c59db151002fddfc5f1708) |
| TestSagaAlgorithms: line 139, in check_algorithm: \'NoneType\' object has no attribute \'checkParameterValues\' | [#32143](https://github.com/qgis/QGIS/issues/32143) | [Izmena 76b39de1](https://github.com/qgis/QGIS/commit/76b39de1b85375f48d7a5d35ebe39a52224d1809) | n/a |
| PostGIS podaci učitavaju se izuzetno sporo | [#26186](https://github.com/qgis/QGIS/issues/26186) | [PR #31858](https://github.com/qgis/QGIS/pull/31858) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Sandro Santilli](http://strk.kbt.io/)
### Mogućnost: Ispravke grešaka koje je uradio Matthias Kuhn
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| Pad pri otvaranju kartice simbolike nevažećeg sloja | [#32041](https://github.com/qgis/QGIS/issues/32041) | [#32041](https://github.com/qgis/QGIS/issues/32041) | n/a |
| Pregledi PR-ova | Mnogo :D |  |  |
| QGZ datoteke označene su kao privremene na Windows-u | [#32118](https://github.com/qgis/QGIS/issues/32118) |  |  |
| Omogućen izbor tipa geometrije u kontekstu | [#32121](https://github.com/qgis/QGIS/issues/32121) | [PR #32125](https://github.com/qgis/QGIS/pull/32125) | n/a |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Matthias Kuhn](https://www.opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Paul Blottiere
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| Ispravka nevažećeg schemaLocation u GetCapabilities dokumentu | [#32085](https://github.com/qgis/QGIS/issues/32085) | [PR #32352](https://github.com/qgis/QGIS/pull/32352) |  |
| Nevažeći WMS GetFeatureInfo odgovor sa JSON info_format | [#32326](https://github.com/qgis/QGIS/issues/32326) | [PR #32386](https://github.com/qgis/QGIS/pull/32386)/files |  |
| QGIS Server SELECTION ne radi sa Postgres identifikatorima tipa bigint ili text | [#29779](https://github.com/qgis/QGIS/issues/29779) |  |  |
| Regresija neprozirnosti za WMS GetPrint zahtev | [#29317](https://github.com/qgis/QGIS/issues/29317) |  |  |
| Neprijavljena regresija: nevažeći tip iscrtavača posle učitavanja QML stila | neprijavljena regresija | [PR #32388](https://github.com/qgis/QGIS/pull/32388) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio Paul Blottiere
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave, ako postoji | URL PR-a ili izmene | PR ili izmena preneta u 3.4 |
| --- | --- | --- | --- |
| Ispravka pada pri brisanju rasporeda iz prozora uređivača | [#32465](https://github.com/qgis/QGIS/issues/32465) | [Izmena e643e7f6](https://github.com/qgis/QGIS/commit/e643e7f6abe63aff123e07a0137afdda3987d4e6) | n/a |
| Ispravka pretvaranja modela u Python kada model nema ulazne parametre | [Izmena 6f1c42e7](https://github.com/qgis/QGIS/commit/6f1c42e7bc9fa6ddfae3bbc1304ebeb53fe6a014) | n/a |  |
| Ispravka zaštićivanja teksta pri pretvaranju modela u Python kod | [#32451](https://github.com/qgis/QGIS/issues/32451) | [Izmena e3eb4f54](https://github.com/qgis/QGIS/commit/e3eb4f54abdd8c6d4f4de443e3517775e9e565e1) | n/a |
| Ispravka curenja memorije | [Izmena 5be31915](https://github.com/qgis/QGIS/commit/5be319157f112a2fdbab7f03d0010d69f1e79157) | n/a |  |
| Ispravka mogućeg prekoračenja u rasterskom iscrtavaču | [Izmena 1ba8db41](https://github.com/qgis/QGIS/commit/1ba8db41b67c7c481affd5271864cc2318ce06e4) | n/a |  |
| Rano obnavljanje promenljivih projekta tokom čitanja projekta | [#32382](https://github.com/qgis/QGIS/issues/32382) | [Izmena d76835fe](https://github.com/qgis/QGIS/commit/d76835fec5a9217a5ea1996374d142f7319f8d08) | n/a |
| Unapređena dokumentacija spajanja prema najbližem i dodato upozorenje u dnevniku | [#32317](https://github.com/qgis/QGIS/issues/32317) | [Izmena 670c81f9](https://github.com/qgis/QGIS/commit/670c81f9212ada60f56c1c70ee9d37280052622c) | n/a |
| Hvatanje nekih izuzetaka reprojekcije tokom iscrtavanja rastera | [#32301](https://github.com/qgis/QGIS/issues/32301) | [Izmena 1dfc0c1e](https://github.com/qgis/QGIS/commit/1dfc0c1e4eb8be26bb7214e3978aa6d80974c221) | n/a |
| \[oznake\] Ispravka neispravnih podešavanja numeričkog formata i dodavanje testova | [#32393](https://github.com/qgis/QGIS/issues/32393) | [Izmena b58dd674](https://github.com/qgis/QGIS/commit/b58dd6745fabf8bccd6dbeb684b37393d5953cb7) | n/a |
| Ispravka neuhvaćenog izuzetka transformacije pri određivanju granica AFS sloja | neprijavljeno | [Izmena 857697dd](https://github.com/qgis/QGIS/commit/857697dd9919e80fc03e0c2059e56ce7311e9b49) | n/a |
| Ispravka Qt upozorenja pri pretvaranju projekta 2.18 | neprijavljeno | [Izmena 12ad9fca](https://github.com/qgis/QGIS/commit/12ad9fca1ed5027129161ee5b5c764b8374d0b51) | n/a |
| Opcija bez radnje, „Ostavi kao nepoznat CRS”, pri učitavanju sloja bez CRS-a | #19762, #27634, #24815 i verovatno druge | [Izmena ffe66bff](https://github.com/qgis/QGIS/commit/ffe66bff82be16dd90cd95f13331e5be7ca2c628) | n/a |
| Ne nametati WGS84 kao rezervni CRS za slojeve sa nepoznatim CRS-om | neprijavljeno | [Izmena 93741566](https://github.com/qgis/QGIS/commit/937415663f609fa7e41056aeb1176a0a145accc1) | n/a |
| Ispravka memorijskih slojeva koji ne mogu da koriste CRS kodove van EPSG-a | neprijavljeno, ali verovatno uzrok mnogih grešaka | [Izmena 2dad68f7](https://github.com/qgis/QGIS/commit/2dad68f76396a419b25fa8dad2b7b16552086740) | n/a |
| Ispravka pada posle brisanja odeljaka izveštaja | [#31302](https://github.com/qgis/QGIS/issues/31302) | [Izmena 3356460c](https://github.com/qgis/QGIS/commit/3356460ce70af15105880d135271595dccfc397c) | [Izmena d3230ac0](https://github.com/qgis/QGIS/commit/d3230ac0c545604a97fa3028ca3e846bff65004c) |
| Obezbeđeno da prstenovi poligona generisani za iscrtavanje uvek budu zatvoreni | neprijavljeno | [Izmena a69e38d9](https://github.com/qgis/QGIS/commit/a69e38d9c358faea5ae4a8628add1e6721cc23e8) | n/a |
| Sprečen pad QgsTessellator-a pri dodavanju praznog poligona | neprijavljeno | [Izmena 761b2e77](https://github.com/qgis/QGIS/commit/761b2e778594f4051a72d02b898354f501e336fe) | n/a |
| Ispravka pada dodatka za proveru topologije posle otkazivanja provere | neprijavljeno | [Izmena 606bcd35](https://github.com/qgis/QGIS/commit/606bcd35143d09cca5b1ec45bdb5b13236e4376b) | n/a |
| Ispravka provere višedelnih objekata u proveri topologije | [#28361](https://github.com/qgis/QGIS/issues/28361) | [Izmena 5101386b](https://github.com/qgis/QGIS/commit/5101386b37fb4d180d32d31663404e3bcc647cec) | n/a |
| Ispravka pada pri izlasku kada je panel provere topologije otvoren sa vidljivim rezultatima | neprijavljeno | [Izmena 64375ad4](https://github.com/qgis/QGIS/commit/64375ad4d28597eb97808f64e1481915df7a676c) | n/a |
| Ne učitavati rasporede za štampu pri otvaranju projektnih stavki pregledača | putem e-pošte | [Izmena 9f1ce084](https://github.com/qgis/QGIS/commit/9f1ce08418db9545ed18d6711c472833f9889e1d) | n/a |
| Dodata je QgsProject zastavica za izbegavanje učitavanja rasporeda pri čitanju projekta, čime se sprečava pad pri pozadinskom učitavanju | putem e-pošte | [Izmena d0ed3746](https://github.com/qgis/QGIS/commit/d0ed3746629ae9c9349fe2e9c75550679120026d) | n/a |
| Ne pokušavati učitavanje HTML sadržaja kada se raspored izrađuje u pozadinskoj niti | putem e-pošte | [Izmena 53252496](https://github.com/qgis/QGIS/commit/532524961c0880b33e1d7ed4a3ce0805d7f0bc71) | [Izmena 5fcab0e7](https://github.com/qgis/QGIS/commit/5fcab0e713a1e9ffde8b049f620d4a5cd6a81ff3) |
| Veliko ubrzanje QgsTessellator-a | [Izmena 577e1e96](https://github.com/qgis/QGIS/commit/577e1e962d4004f9cd11a169860e0b099216c963) | n/a |  |
| \[obrada\] Obezbeđen ispravan uvoz svih objekata koje model koristi | [#32004](https://github.com/qgis/QGIS/issues/32004) | [Izmena e5e3fe47](https://github.com/qgis/QGIS/commit/e5e3fe473e8e6764f528b4a40095a7a047e9c357) | n/a |
| \[obrada\] Izbegnuta zbunjujuća upotreba parametra tipa izraz u algoritmu Nasumične tačke u poligonu | [#27640](https://github.com/qgis/QGIS/issues/27640) | [Izmena 196e15a0](https://github.com/qgis/QGIS/commit/196e15a0ff974622bfa1e7dfdeb9fe8567a7f3b7) | n/a |
| \[rasporedi\] Ažuriranje promenljivih podešavanja karte u interfejsu pri promeni obuhvata ili rotacije | [#24136](https://github.com/qgis/QGIS/issues/24136) | [Izmena 86c83537](https://github.com/qgis/QGIS/commit/86c83537f9b03816ba5b8f90c8cf8a2820077441) | n/a |
| \[rasporedi\] Ispravka promenljivih rasporeda zadatih programski koje se ne prikazuju u interfejsu | [#28837](https://github.com/qgis/QGIS/issues/28837) | [Izmena 1afdd935](https://github.com/qgis/QGIS/commit/1afdd935cf84cbd702093935a676672d1e349da1) | n/a |
| \[rasporedi\] Ažuriranje panela promenljivih pri promeni svojstava rasporeda ili atlasa | [#26402](https://github.com/qgis/QGIS/issues/26402) | [Izmena 2b31e03a](https://github.com/qgis/QGIS/commit/2b31e03ad0659500a733d71c10c54e17e6817c10) | n/a |
| \[rasporedi\] Premeštanje podešavanja pozadine na nivo pojedinačne stranice | [#25695](https://github.com/qgis/QGIS/issues/25695) | [Izmena 45e847ef](https://github.com/qgis/QGIS/commit/45e847ef69b56b4c12774363e20a7a05f49e8618) | n/a |
| Optimizacija QgsContrastEnhancementFunction | [Izmena f5c21a0f](https://github.com/qgis/QGIS/commit/f5c21a0fbd72fe840900e0ad35c4af285fbd8a79) | n/a |  |
| \[rasporedi\] Sprečeno uklanjanje poslednje preostale stranice rasporeda | putem e-pošte | [Izmena e6ecfdd3](https://github.com/qgis/QGIS/commit/e6ecfdd39bc2ae842c437700508899a9e1aa9dcd) | [Izmena b65f23f8](https://github.com/qgis/QGIS/commit/b65f23f86b4630b4b5157400a713c36081bd56b9) |
| \[rasporedi\] Ispravka pada pri izvozu rasporeda bez stranica | putem e-pošte | [Izmena b784d698](https://github.com/qgis/QGIS/commit/b784d6982826039bd9fa35b7ecd1a362e29c0b04) | [Izmena f8355cbb](https://github.com/qgis/QGIS/commit/f8355cbbbe4bdbbae9c3f1b135ed59bbc51226a2) |
| Ispravka problema panela uslovnog oblikovanja na ekranima visoke gustine piksela | [Izmena 1f033fe8](https://github.com/qgis/QGIS/commit/1f033fe83d63a2edb6ddc2b6d90169e3b814764e) | n/a |  |
| Ispravka gubitka podešavanja fonta pri uređivanju uslovnog formata | [Izmena 72efc1ed](https://github.com/qgis/QGIS/commit/72efc1edde693800b6604e8ec3afcc892ea5239e) | n/a |  |
| Izbegavanje prekoračenja u QgsImageOperation | [Izmena aefbf662](https://github.com/qgis/QGIS/commit/aefbf6627256637cf455b2df409b3a4bf8171b33) | [Izmena 9f4d3a87](https://github.com/qgis/QGIS/commit/9f4d3a8745b2d89faeb6a9272369eaa772e3638c) |  |
| \[obrada\] Proširen API za dobijanje sloja u kompatibilnom formatu | preko sistema za praćenje grešaka spoljnog dodatka | [Izmena 651c5071](https://github.com/qgis/QGIS/commit/651c5071806d6f4f4dafc800e6b0d67f043a9ef0) | n/a |
| Ispravka uslovnih stilova u spisku objekata koji se ne ažuriraju posle promene uslovnih stilova sloja | [Izmena bccd5a46](https://github.com/qgis/QGIS/commit/bccd5a46106d7c5a63b3bd8c64ad1491a60205af) | n/a |  |
| Ispravka neispravnog prikaza uslovnih stilova u spisku objekata | [Izmena 5f7264d4](https://github.com/qgis/QGIS/commit/5f7264d4d18d6894c4d33017439dc517a932fd75) | n/a |  |
| Ispravka pogrešnog uslovnog stilizovanja redova u nekim slučajevima | [Izmena c15c7271](https://github.com/qgis/QGIS/commit/c15c72718909f4bce2d172b819c74ec7d8d4d9b3) | n/a |  |
| Za nezadate boje uslovnih formata koriste se nevažeće umesto providnih boja, čime se ispravljaju pogrešne boje uslovno stilizovanih redova | [Izmena bc82cffd](https://github.com/qgis/QGIS/commit/bc82cffd85342d92435600547c220eb1eaf90257) | n/a |  |
| „\[oznake\] Kada se označava izuzetno veliki broj objekata jednog sloja, dodatno se ograničava najveći broj |  |  |  |
| mogućih položaja oznaka za objekte tog sloja” | [Izmena 61bfced6](https://github.com/qgis/QGIS/commit/61bfced6a7ae109bc97a0924eae108c0e51916d5) | n/a |  |
| \[rasporedi\] Ispravka pogrešnog poravnanja i raspoređivanja stavki čija referentna tačka nije gornji levi ugao | [#31900](https://github.com/qgis/QGIS/issues/31900) | [Izmena b4550dc4](https://github.com/qgis/QGIS/commit/b4550dc4c06eec23ace4cbc5c6f1f8b23c8ee14f) | n/a |
| \[obrada\] Poštovanje korisničkog podrazumevanog vektorskog izlaznog formata u algoritmu razdvajanja vektora | [Izmena 90bac82f](https://github.com/qgis/QGIS/commit/90bac82f124ccb53e43bb99f5d483105bea1c967) | n/a |  |
| Ispravka interfejsa koji se ne ažurira kada atlas koristi podrazumevani izraz naziva datoteke | [#20786](https://github.com/qgis/QGIS/issues/20786) | [Izmena a4da849e](https://github.com/qgis/QGIS/commit/a4da849e9d190ece1b748303cc8f68333f1e0e78) | n/a |
| \[izveštaji\] Uklanjanje nepotrebnog dodatnog skupa radnji izvoza | [#26384](https://github.com/qgis/QGIS/issues/26384) | [Izmena d6b41813](https://github.com/qgis/QGIS/commit/d6b4181349a274e8d34196a340f4b806403af06b) | n/a |
| \[izveštaji\] Ispravka pada kada se dugme za štampu klikne pre otvaranja odeljka izveštaja | neprijavljeno | [Izmena c93fd0a4](https://github.com/qgis/QGIS/commit/c93fd0a4350ea14db9728ad17ada06e70eb9ffd6) | n/a |
| \[izveštaji\] Smanjena najmanja širina panela organizatora izveštaja | [#25916](https://github.com/qgis/QGIS/issues/25916) | [Izmena 7c490848](https://github.com/qgis/QGIS/commit/7c4908481269f38e1b96c730542d5299903963fb) | n/a |
| \[rasporedi\] Dodato kombinovano polje izbora broja stranice na vrhu panela upravljača vođicama | [#25700](https://github.com/qgis/QGIS/issues/25700) | [Izmena 2f22aeaf](https://github.com/qgis/QGIS/commit/2f22aeaf276785867ed850f54c691a0a5b7c0aeb) | n/a |
| Prikaz stila dugmeta za boju „Preuzmi boju” i „Izaberi boju” i menija dugmeta simbola | [#25696](https://github.com/qgis/QGIS/issues/25696) | [Izmena 39cfd0f9](https://github.com/qgis/QGIS/commit/39cfd0f935bb8c6669237bc7abe6ca89c6a82a32) | n/a |
| Ispravka neusaglašenih granica rasporeda posle uklanjanja stranice | [#26665](https://github.com/qgis/QGIS/issues/26665) | [Izmena d498eed0](https://github.com/qgis/QGIS/commit/d498eed0a5caf01b914a2c25f0c1d255d955b4a9) | n/a |
| \[rasporedi\] Ispravka neobičnog izbora kada su modifikatorski tasteri pritisnuti pri završetku pravougaonog izbora | [Izmena 37b5af54](https://github.com/qgis/QGIS/commit/37b5af54d9423563d17422f5b90d6a7dbdfe0299) | n/a |  |
| Ispravka rada sa članovima grupe u panelu stavki | [#26674](https://github.com/qgis/QGIS/issues/26674) | [Izmena 5154240f](https://github.com/qgis/QGIS/commit/5154240fa94401952329138300dd2035e5519d5e) | n/a |
| \[raspored\] Ispravka nevažećeg SVG izvoza sa uključenim metapodacima | [#28130](https://github.com/qgis/QGIS/issues/28130) | [Izmena cc94aebc](https://github.com/qgis/QGIS/commit/cc94aebc6fa2e53adc99902b7f7ac4f87e0361db) | n/a |
| \[legende\] Ispravka nedostajućih simbola invertovanih poligonskih slojeva pri filtriranju prema sadržaju karte | [#22718](https://github.com/qgis/QGIS/issues/22718) | [Izmena abc9f47c](https://github.com/qgis/QGIS/commit/abc9f47ca471540c9b0f9dd6159d3ac7f9791a3c) | n/a |
| Nešto veći font detalja CRS-a na Windows-u | [#31297](https://github.com/qgis/QGIS/issues/31297) | [Izmena 757017c2](https://github.com/qgis/QGIS/commit/757017c2c29a0ea4b72527e4cd98e700c720022c) | n/a |
| \[obrada\] Upozorenje pri pakovanju GeoPackage-a bez slojeva | [#31888](https://github.com/qgis/QGIS/issues/31888) | [Izmena f11e6603](https://github.com/qgis/QGIS/commit/f11e6603957f69a34ad7aa9893aa144cc5020ca4) | n/a |
| \[rasporedi\] Ispravka pada pri otvaranju rasporeda sa dinamičkom slikom u HTML oznaci | [#28996](https://github.com/qgis/QGIS/issues/28996) | [Izmena 5db6165f](https://github.com/qgis/QGIS/commit/5db6165fb597c2db278e678953578992789fa38b) | [Izmena e29865cd](https://github.com/qgis/QGIS/commit/e29865cd485c3576db27aab4cad86614f3eff2f3) |
| Prikaz podešavanja objekata izveštaja kada se tabela atributa koristi u atlasu | [#28441](https://github.com/qgis/QGIS/issues/28441) | [Izmena 9fd17c8f](https://github.com/qgis/QGIS/commit/9fd17c8f3cce8fb5864db137da71c3cb61b44510) | n/a |
| \[rasporedi\] Ispravka tabele atributa koja zanemaruje marginu ćelije za tekst poravnat pri vrhu ili dnu | [#31259](https://github.com/qgis/QGIS/issues/31259) | [Izmena 7b356fe4](https://github.com/qgis/QGIS/commit/7b356fe4cde1b030ddfb589a22cb59229311074e) | n/a |
| Ispravka odsečenih ivica simbola legende kada sloj ima podešenu neprozirnost | [Izmena 30e14938](https://github.com/qgis/QGIS/commit/30e149387bcccbd14f057a16cb27729c57c9a210) | n/a |  |
| Ispravka veoma sporog dodavanja i pomeranja legende u velikim projektima | [#29058](https://github.com/qgis/QGIS/issues/29058) | [Izmena 758ac909](https://github.com/qgis/QGIS/commit/758ac9092f9fac3f7533766f329f17832b2dcd35) | n/a |
| \[izveštaji\] Ispravka režima unapred zadatih razmera koji nije kompatibilan sa izlazima izveštaja | [#29196](https://github.com/qgis/QGIS/issues/29196) | [Izmena fcd21e48](https://github.com/qgis/QGIS/commit/fcd21e485068d8082bdef0a5a7393b57fe5bf3c1) | n/a |
| Obezbeđen pristup opsegu obuhvatnog sloja pri izračunavanju izraza atlasa | [#31807](https://github.com/qgis/QGIS/issues/31807) | [Izmena 3de05939](https://github.com/qgis/QGIS/commit/3de059395706a225ca137b3d4a7a34b27d3cc9ae) | n/a |
| Prilagođavanje stranice sadržaju ne treba da napravi praznu veličinu stranice kada nema stavki | [#29034](https://github.com/qgis/QGIS/issues/29034) | [Izmena 421e68cf](https://github.com/qgis/QGIS/commit/421e68cf5ae5637001765842e257caf6becdb876) | n/a |
| Ispravka rotacije karte koja se ne vraća odmah u izveštajima | [#31217](https://github.com/qgis/QGIS/issues/31217) | [Izmena f5afebe5](https://github.com/qgis/QGIS/commit/f5afebe5dd0228ceb612a9823a80c77ccd51a1e6) | n/a |
| Sprečeno vraćanje nan vrednosti kada se pomoćnik koristi sa jednakom najmanjom i najvećom vrednošću | [#31242](https://github.com/qgis/QGIS/issues/31242) | [Izmena 97923751](https://github.com/qgis/QGIS/commit/979237515ce2921b9552a99eda071e9e9a14297a) | n/a |
| \[rasporedi\] Ispravka stavki oznaka koje se ne ažuriraju kada im je neprozirnost \< 100 | [#29079](https://github.com/qgis/QGIS/issues/29079) | [Izmena f9a47738](https://github.com/qgis/QGIS/commit/f9a47738aaaec7504f912b2442195662a216b9e3) | n/a |
| Ispravka indikatora učitavanja projekta koji može ostati „zaglavljen” po završetku učitavanja | neprijavljeno | [Izmena 40d95b69](https://github.com/qgis/QGIS/commit/40d95b69d91ade71473f5ea0182040d8398cc668) | n/a |
| Ispravka oštećenih izraza u oblačićima pomoći indikatora filtera | [Izmena 393e623b](https://github.com/qgis/QGIS/commit/393e623ba7d278eabc4f09aeaabb92f56fa269c9) | [Izmena 8e0e368f](https://github.com/qgis/QGIS/commit/8e0e368f255ba10c530afd445ecd1ab53bf266bb) |  |
| Ispravka nemogućnosti crtanja objekata u višepoligonskim i višelinijskim slojevima pomoću GPS panela | [#29144](https://github.com/qgis/QGIS/issues/29144) | [Izmena dc2b209d](https://github.com/qgis/QGIS/commit/dc2b209da3609a47b1457c0cb12417afbcb36344) | n/a |
| Ispravka gubitka podešavanja pozadine oznaka pri obnavljanju projekata. | [#31427](https://github.com/qgis/QGIS/issues/31427) | [Izmena aa4a8da3](https://github.com/qgis/QGIS/commit/aa4a8da3a713b6961fccce019c5e9b5778f68b23) | n/a |
| Ispravka pada iscrtavača sa pomeranjem tačaka | [Izmena 7043933f](https://github.com/qgis/QGIS/commit/7043933ff2bed42df5ae3439867330e39fe60f53) | n/a |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
