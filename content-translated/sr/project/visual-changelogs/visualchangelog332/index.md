---
HasBanner: false
draft: false
releaseDate: '2023-06-26'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.32
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.32{#changelog332 }
![image1](images/projects/0316fbcb7ba30bcf1caee80daf0662a1a15d99b0.png)

Datum objavljivanja: 2023-06-26

QGIS 3.32 je glavno izdanje projekta koje svetu otvorenog koda donosi značajan napredak prostornih tehnologija. Zajednica programera uvela je nove mogućnosti i unapređenja za bolje korišćenje prostornih podataka.

Uz brojna poboljšanja postojećih funkcija, izdanje 3.32 donosi dugo očekivanu ugrađenu obradu oblaka tačaka i pretvara QGIS Desktop u moćnu alatku za LiDAR podatke.

Ovo dostignuće velikim delom duguje doprinosima zajednice kroz uspešnu [kampanju grupnog finansiranja](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/), QGIS zajednici i [predlozima unapređenja](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263) koji su usmeravali priloge, saradnji razvojnih agencija i izuzetnom radu pojedinačnih programera koji grade alatke za sve.

Izdanje uključuje i bolji rad za programere, proširenja novih grafikona profila i okvira obrade, kao i novi okvir senzorskih podataka za čvršću integraciju sa uređajima za prikupljanje i razvoj novih inteligentnih rešenja.

Kratak pregled svih novih funkcionalnosti pogledajte na YouTube-u: <https://www.youtube.com/watch?v=ZtE1Az-zpf0>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/ZtE1Az-zpf0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora sa većim i manjim novčanim prilozima nalazi se na [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Za zvanično članstvo pokrovitelja pogledajte [stranicu članstva](https://qgis.org/en/site/about/sustaining_members.html). Sponzorisanje finansira redovne sastanke programera, održavanje infrastrukture i ispravke grešaka. Potpun spisak sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Алати карте
### Mogućnost: Pregled oblačića karte
Dijalozima svojstava rasterskih i vektorskih slojeva dodat je prozor pregleda oblačića radi lakšeg osmišljavanja.

![image3](images/entries/9e24454517900953b1b667e670c553ac29f10d58.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Kopiranje koordinata alatkom za merenje
Dijalog merenja proširen je funkcijama:
- kolone X i Y sa koordinatama
- prvi red tabele sadrži samo koordinate, bez rastojanja
- poruka posle uspešnog kopiranja
- radnja `Copy all` u kontekstnom meniju tabele
- sprečavanje grešaka pri promeni podešavanja tokom merenja

Dodatna podešavanja dugmeta „Kopiraj sve” određuju separator i uključivanje zaglavlja.

![image4](images/entries/4eb0ded16e3b6be3c0696230eb63a7a88fab4197.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Isključivanje oblačića karte određenog sloja
Nova opcija svojstava sloja isključuje njegove oblačiće karte.

QGIS API je dobio Q_PROPERTY `mapTipsEnabled` u klasi `QgsMapLayer` za ovu funkciju.

![image5](images/entries/73c9d66fac45f948e63ead3f94be4ccddb3172b4.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Korisnički interfejs
### Mogućnost: Opis veze vrednosti pri prelasku preko kombinovanog polja
Oblačić opisa sada se prikazuje kada pokazivač pređe preko vrednosti kombinovanog polja uređivača relacija.

Odgovara opisu trenutno izabrane stavke iz kolone opisa u podešavanjima veze vrednosti.

![image6](images/entries/369ecca5320fe09a8f2657463df647c5526a496c.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Radnje usidravanja 2D prikaza karte
Dodate su radnje usidravanja i izdvajanja 2D prikaza radi usklađivanja sa 3D prikazima.

![image7](images/entries/d6aaec94112b3787b59d1d820b0335b9ab9b2385.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dugme za čišćenje nedavno korišćenih CRS-ova
Nedavno korišćeni CRS-ovi sada se mogu ukloniti na više načina:
- tasterom Del dok je lista aktivna uklanja se izabrani CRS
- dugmetom za pojedinačni CRS u koloni tabele
- radnjom čišćenja izabranog u kontekstnom meniju
- radnjom čišćenja svih nedavnih CRS-ova, uz potvrdu korisnika

![image8](images/entries/564478bebbaeda3394d77001b46cb051a795c73f.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Obrnuto zumiranje točkićem
Novo podešavanje obrće smer zumiranja točkića, pa pomeranje napred umanjuje prikaz

Važi za više konteksta, uključujući:
- u prikazu karte (`QgsMapCanvas`)
- u preglednoj karti (`QgsMapOverviewCanvas`)
- u prikazu rasporeda (`QgsLayoutView`)
- u stavkama karte rasporeda kada je aktivno pomeranje sadržaja stavke (`QgsLayoutViewToolMoveItemContent`)
- u prikazu visinskog profila (`QgsElevationProfileCanvas`)
- u grafičkom prikazu uređivača modela (`QgsModelGraphicsView`)

![image9](images/entries/b242e0115f29586846d88d6d0cfb1d5f6f9760f0.webp)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Rotacija prostornih obeleživača
Rotacija karte sada se čuva i primenjuje u prostornim obeleživačima, uz novi kontekstni meni upravljačkog panela.

![image10](images/entries/ea7e07b0c6a753ab205dd31d20454a4006c17bba.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Напомене
### Mogućnost: Unapređenja alatki za napomene
Ponašanje alatki za napomene unapređeno je:
- sprečavanjem promene veličine kada pokazivač nije na okviru
- kontekstnim menijem stavki kada je alatka za napomene aktivna
- uklanjanjem nedokumentovanog `toggleTextItemVisibilities`, koji je menjao vidljivost tekstualnih napomena pomoću Ctrl+T
- boljim izborom i promenom veličine, uključujući preklopljene napomene

![image11](images/entries/fe30ec582f3b10338c05db078429751c06c890af.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Trenutni pregled napomena
Polje za trenutno ažuriranje u uređivačima napomena omogućava pregled iscrtanog sadržaja tokom rada.

![image12](images/entries/a969c1ce6990854c84031bc4b7085b799c03f32f.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## 3D mogućnosti
### Mogućnost: Unapređena 3D alatka za merenje
Merenje u 3D scenama dobilo je:
- merenje na tačkama oblaka
- kružne markere okrenute kameri na temenima privremene 3D linije
- pomeranje poslednjeg temena linije mišem, dok se rezultat ažurira tek klikom
- pomeranje kamere bez brisanja merenja
- Backspace i Del za uklanjanje poslednjeg merenja
- Esc za čišćenje merenja, kao kod 2D alatke
- iscrtavanje privremenih 3D linija preko drugih elemenata da ne budu zaklonjene

Prerađena je i logika izbora objekata radi veće kontrole, a 3D identifikacija unapređena da ne ometa navigaciju kamere. Ispravljeno je vraćanje pogrešnih FID-ova u pojedinim slučajevima.

![image13](images/entries/65d6c0b4ab0c187c6a4b1e9f2f6c6483708cfce4.webp)

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
## Oblaci tačaka
### Mogućnost: Ugrađeni dobavljač obrade oblaka tačaka
Dodat je ugrađeni dobavljač algoritama oblaka tačaka prema [QEP-u 263](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

Koristi komandnu alatku [pdal_wrench](https://github.com/PDAL/wrench) i podržava:
- Informacije: osnovni metapodaci oblaka, broj tačaka, obuhvat, CRS i drugo
- Pretvaranje formata: na primer LAS u LAZ
- Reprojekcija: drugi CRS oblaka tačaka
- Ispravka projekcije: dodeljivanje CRS-a datoteci
- Isecanje: prema jednom ili više poligona
- Spajanje: više oblaka u jednu datoteku
- Pločice: izrada pločica iz ulaza
- Proređivanje: ređa verzija oblaka
- Granica: vektorski sloj granica oblaka
- Gustina: raster čije ćelije sadrže broj tačaka na svojoj površini
- Izvoz u raster: 2D rasterska mreža
- Izvoz u vektor: vektorski sloj 3D tačaka
- Izvoz u raster (TIN): 2D mreža pomoću triangulacije tačaka
- Filter: izdvajanje podskupa pomoću PDAL izraza

Pošto pdal_wrench zahteva PDAL \>= 2.5.0, dobavljač je dostupan samo kada je zahtev verzije ispunjen.

![image14](images/entries/e6c8922d1f55cc29aeceb514da8253f9b5b36edf.webp)

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Uređivač izraza oblaka tačaka za obradu
Novi vidžet za izradu filtera oblaka tačaka dostupan je u interfejsu, usklađen sa postojećim QGIS uređivačima izraza.

Parametar API-ja `QgsProcessingParameterExpression` proširen je tipovima `Qgis` i `PointCloud`. Tip `PointCloud` koristi novi uređivač. Radi kompatibilnosti, podrazumevani tip izraza ostaje `Qgis`.

Klasa `QgsPointCloudExpression` proširena je metodom za pretvaranje u [PDAL izraze](https://pdal.io/en/latest/stages/expression.html).

Postojeći PDAL algoritmi sa filterima izraza sada koriste parametre izraza umesto običnog teksta.

![image15](images/entries/f69a04fbddde3eee72333fab2c1af0c58582aaae.webp)

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Filtriranje pravougaonikom i izrazom u PDAL algoritmima
Opcija filtriranja ulaza obuhvatom i izrazom dodata je algoritmima:
- boundary
- isecanje
- густина
- izvoz u raster, obični i TIN
- izvoz u vektor
- spajanje
- proređivanje

Tako se obrađuje samo podskup ulaznih tačaka, bez posebnog koraka filtriranja i privremenih datoteka.

Zaseban algoritam Filter takođe filtrira obuhvatom, izrazom ili kombinacijom.

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Novi tip parametra za atribut oblaka tačaka
Koristan za algoritme sa atributima, poput izvoza vrednosti u raster ili filtriranja.

API poziv `parameterAsFields` označen je kao zastareo; `parameterAsStrings` treba koristiti i za polja i za atribute oblaka.

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Prikaz virtuelnih oblaka tačaka (VPC) u 3D
Virtuelni oblaci sada se iscrtavaju u 3D. Prag podindeksa upravlja performansama: delovi oblaka iscrtavaju se kada je prikladno, a inače se prikazuje granica podindeksa.

![image16](images/entries/ec9947c41a6b8caedcf2a72bf7b61ff4f2b8b04e.gif)

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Virtuelni oblaci tačaka (VPC)
Novi dobavljač čita *Virtual Point Cloud* (VPC) datoteke napravljene alatkom [pdal_wrench](https://github.com/PDAL/wrench) i algoritmom izrade VPC-a novog [ugrađenog dobavljača obrade oblaka](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

VPC se u QGIS-u obrađuje kao jedan sloj koji može sadržati mnogo datoteka. Njihovi indeksi učitavaju se tek pri dovoljnom uvećanju. Dok obuhvat indeksa staje u širinu prikaza koristi se iscrtavač obuhvata, a pri većem zumu korisnički iscrtavač.

Virtuelni oblak je JSON kontejner sa ekstenzijom `.vpc`, koji upućuje na datoteke ili URL-ove stvarnih podataka. Sličan je GDAL virtuelnom rasteru (VRT). JSON je STAC API ItemCollection. Detalji su u [VPC specifikaciji](https://github.com/PDAL/wrench/blob/main/vpc-spec.md).

![image17](images/entries/ec51218d00c661a9fd68dbda499f13ab56974c6a.gif)

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
## Rasporedi za štampu
### Mogućnost: Hiperveze u izvozu HTML oznaka
QGIS oznake sa HTML sadržajem sada ugrađuju funkcionalne hiperveze u odgovarajuće izvoze rasporeda, poput PDF-a.

Razvoj ove mogućnosti finansirao je kanton Šafhauzen

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Filtriranje legende rasporeda prema više povezanih karata
Umesto jedne, legenda se može filtrirati prema više karata rasporeda. Korisno je kada karte imaju različite razmere i obuhvate, a jedna legenda treba da sadrži sve vidljive simbole.

Postojeći tok rada ostaje isti: legenda je povezana sa glavnom kartom koja određuje razmeru i druga svojstva simbola. Opcija prikaza samo stavki unutar povezanih karata automatski filtrira prema glavnoj karti. Novo dugme „…” pored potvrde omogućava izbor dodatnih karata za određivanje vidljivih stavki:

![image18](images/entries/3246252a68bf9e6ecbd8d54d20b477305ec8f79a.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Izrazi
### Mogućnost: Funkcije ltrim/rtrim
Uklanjanje razmaka ili drugih znakova samo sa početka ili kraja teksta

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Digitalizacija
### Mogućnost: Lista vrednosti polja u dijalogu spajanja objekata
Pri spajanju objekata sada se bira sa liste njihovih dostupnih vrednosti umesto ručnog unosa.

![image19](images/entries/01bce8523b3c79ad48ae040c8a5d446c4aa338ae.webp)

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
### Mogućnost: Proširene opcije uobičajenih uglova napredne digitalizacije
Dodate su mogućnosti:
- novi uglovi 0,1°, 0,5° i 1,0°
- prikaz tekućeg ugla u plutajućem kontekstnom vidžetu
- prečice N i SHIFT+N za kružno biranje uglova

![image20](images/entries/7e402e89c5fb13d41c7e1e99d9fa13b51499c571.webp)

Razvoj ove mogućnosti finansirao je ChartWorld International

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Podešavanja plutajućeg panela i pravca napredne digitalizacije
Novo podešavanje uključuje ili isključuje plutajući kontekstni meni koji prati pokazivač pri digitalizaciji. Dodatne opcije uključuju prikaz pravca i azimuta.

![image21](images/entries/1378170e362cd2b7f8ac14cbd5556b87ee593918.gif)

Razvoj ove mogućnosti finansirao je ChartWorld International

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Табела атрибута
### Mogućnost: Brže učitavanje tabela atributa sa skrivenim poljima
Učitavanje je brže kada postoje skrivena virtuelna polja, a u manjoj meri i obična skrivena polja.

Razvoj ove mogućnosti finansirali su QTIBIA Engineering i QCooperative.

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Upravljanje podacima
### Mogućnost: Kopiranje raspona ćelija iz prozora SQL rezultata
Izabrani raspon ćelija kopira se kao običan tekst i HTML, pa se lako lepi kao tabela u tabelarne aplikacije.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izmenjen dijalog novog polja i podrška za alternativne nazive
Pri izradi polja opcija komentara prikazuje se samo za izvore koji podržavaju njegovo uređivanje, radi sprečavanja neprimetnog odbacivanja podataka.

U dijalogu se može zadati i alternativni naziv, a podrška za komentare i alternativne nazive proširena je na odgovarajuće OGR formate.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Inči kao DistanceUnit vrednost
Inči su sada dozvoljene jedinice karte u QGIS-u.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izbor politike deljenja polja u obrascu
Nova stavka politike deljenja polja u obrascu svojstava sloja omogućava pregled i promenu važeće politike.

Dostupne politike su:
- dupliranje vrednosti
- uklanjanje vrednosti
- korišćenje podrazumevane vrednosti
- korišćenje odnosa geometrija

![image22](images/entries/f53e5c49ba0c25415b7a5bd163cb94a1ab72ebcd.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Obrasci i vidžeti
### Mogućnost: Horizontalno i vertikalno rastezanje vidžeta obrasca atributa
Dve nove opcije veličine određuju horizontalni i vertikalni faktor rastezanja vidžeta za uređivanje pri promeni veličine obrasca.

Na primer, veći horizontalni faktor daje više širine vidžetima sa dužim vrednostima. Vertikalni faktor, dostupan određenim tipovima, određuje rast visine u odnosu na dijalog.

Zajedno pružaju precizniju kontrolu rasporeda i veličine obrasca.

Podrazumevane vrednosti zadržavaju ponašanje prethodnih verzija QGIS-a.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Novi kontejner obrasca atributa „Red”
Podređene vidžete uvek raspoređuje horizontalno, a broj kolona određuje njihov broj.

Koristan je za sažete obrasce bez nepotrebnog horizontalnog prostora uz vidžete sa kratkim vrednostima.

Na primer, tri reda sa 3, 2 i 1 podređenim vidžetom daju raspored:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [...............................]
    
Bez kontejnera redova svi horizontalni redovi imaju isti broj kolona, na primer:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [...] Attr 5: [...] Attr 6: [...]
    
što ostavlja nedovoljnu širinu atributima 4–6, ili

    Attr 1: [..........] Attr 2: [..........]
    Attr 2: [..........] Attr 3: [..........]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [..........]
    
troši horizontalni prostor uz atribut 6 i dodaje red koji zauzima visinu

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Обрада
### Mogućnost: Algoritam preuzimanja vektorskih pločica
Novi algoritam obrade preuzima vektorske pločice sa udaljenog servera. Uključuje podršku za pločice u parametru sloja i novi odredišni parametar vektorskih pločica. Izlazne MBTiles datoteke mogu se automatski dodati prikazu.

Razvoj ove mogućnosti finansirao je [Mergin Maps](https://merginmaps.com/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Podešavanje redosleda izlaza modela
Nova radnja „Promeni redosled izlaznih slojeva” u uređivaču modela određuje redosled njihovog učitavanja. Tako autor obezbeđuje logičan prikaz, na primer vektor preko rastera ili tačke preko poligona.

Opcioni naziv grupe automatski grupiše izlaze u novu ili postojeću grupu stabla slojeva.

![image23](images/entries/a898507ce882d4e757064429471307a3cdd0e0e9.webp)

Razvoj ove mogućnosti finansirala je [nemačka QGIS korisnička grupa](https://qgis.de/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Algoritam izrade COPC datoteka iz oblaka tačaka
Nova PDAL opcija „Napravi COPC” pravi Cloud Optimized Point Cloud datoteku za svaki ulazni oblak. Korisna je za indeksiranje pre rada u QGIS-u ili izrade VPC-a.

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Obrtanje izbora u alatki preuređivanja polja
Novo dugme obrće izbor u upravljanju poljima, radi efikasnijih radnji poput grupnog brisanja.

Mogućnost je dodata tokom [sastanka QGIS saradnika 2023. u s-Hertogenbosch-u](https://github.com/qgis/QGIS/wiki/25th-Contributor-Meeting-in-'s-Hertogenbosch)

![image24](images/entries/ab43192e1204465860a221e323f478d9a1e8d2f6.gif)

Razvoj ove mogućnosti finansirao je [camptocamp](https://camptocamp.com)

Ovu mogućnost je razvio [Ismail Sunni](https://github.com/ismailsunni)
### Mogućnost: Komentari i alternativni nazivi polja u algoritmima obrade
Dodata je podrška u algoritmima dodavanja polja tabeli atributa i preuređivanja polja. Komentari i alternativni nazivi prenose se iz izvornih u odredišne slojeve.

Ako izlaz ne podržava ove podatke, dnevnik obrade prikazuje razumljivo upozorenje o ograničenju.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Algoritam izrade virtuelnog oblaka tačaka (VPC)
Novi algoritam pravi [VPC datoteke](https://github.com/PDAL/wrench/blob/main/vpc-spec.md) koje upućuju na više postojećih oblaka. Tako se mnogo datoteka prikazuje i obrađuje kao jedan QGIS sloj.

Dodatne opcije algoritma izrade VPC-a omogućavaju:
- izračunavanje statistike ulaza
- izračunavanje tačnih granica ulaza
- izradu preglednog oblaka tačaka

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Upravljanje nitima u podešavanjima algoritma
Novo podešavanje okruženja određuje broj niti za algoritme sa više jezgara, poput TauDEM-a i PDAL-a.

Primenjeno je na algoritme PDAL i TileXYZ.

![image25](images/entries/d5a70cd3ed4a01b2e51381907b92b05256e13cc2.webp)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Privremena promena radnog direktorijuma u podešavanjima algoritma
Pojedinačni algoritmi mogu zadati poseban privremeni direktorijum umesto opšteg. Korisno je za alatke koje troše mnogo prostora i zahtevaju namensku lokaciju ili radni disk, ili za operacije kojima drugi disk donosi bolje performanse.

![image26](images/entries/e36dd209990541e93fdf7a3170596fe0f81ec920.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Zamena podrazumevanih podešavanja konteksta iz dijaloga obrade
Nova radnja podešavanja algoritma na dugmetu za napredne opcije otvara panel opštih podešavanja za **konkretno izvršavanje**. Omogućava povremenu zamenu globalnih opcija bez promene uobičajenih podrazumevanih vrednosti.

Uključuje:
- rad sa neispravnim geometrijama; za razliku od zamene po parametru, ovde izabrana metoda važi za SVE ulaze algoritma
- jedinice rastojanja i površine za merenja

![image27](images/entries/2039528616fa5e39d98dd01dc43899db654d3a45.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodatni parametri algoritma gdal2xyz
GDAL algoritam gdal2xyz sada uključuje parametre `skipnodata`, `src` i `dstnodata`.

Ovu mogućnost je razvio [Luke Pinner](https://github.com/lpinner)
### Mogućnost: Opcija zadržavanja razdvojenih rezultata u algoritmu bafera
Kada je uključena, razdvojeni delovi rezultata bafera izlaze kao zasebni jednodelni objekti, slično mogućnosti algoritma rastapanja.

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izrazi filtera za vektorske izvore
Nova opcija filtera objekata dodata je uz ograničenje broja i obradu neispravnih geometrija za sve vektorske ulaze.

Korisnik izrazom dinamički izdvaja podskup pri pokretanju, bez posebnih koraka postavljanja filtera sloja ili izrade podskupa.

![image28](images/entries/032c4a9555a7debad18a2fd8fb4b84a09e94eb3b.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: HEIC slike u algoritmu uvoza fotografija
Uvoz fotografija sada prihvata `*.heic` slike preko GDAL podrške za HEIF.

Ovu mogućnost je razvio [Chris Shucksmith](https://github.com/shuckc)
## Opcije aplikacije i projekta
### Mogućnost: Ažurirani uređivači podešavanja
Interfejs je temeljno preuređen, uz sledeće promene naprednih podešavanja:
- pamćenje izbora starog ili novog vidžeta
- skriveno podešavanje za preskakanje upozorenja pre prikaza stabla
- namenski uređivači: brojčano polje, potvrda, dugme boje i drugo
- izmene se izvršavaju tek pritiskom na Primeni
- tekuće vrednosti su kurzivne, a predložene izmene crvene

API podešavanja takođe je znatno promenjen:
- uklonjena klasa QgsSettingsEntryByValue; koristi se samo pristup po referenci
- stari QgsSettingsTreeWidget preimenovan u QgsSettingsTreeWidgetOld u aplikaciji

nove klase uključuju:
- QgsSettingsTreeWidget i QgsSettingsTreeModel: vidžet stabla i model za prikaz i uređivanje
- QgsSettingsEditorWidgetWrapper, čisto virtuelna osnovna omotačka klasa za izradu i upravljanje uređivačem
- QgsSettingsEditorWidgetWrapperTemplate, čisto virtuelna osnovna klasa omotača podešavanja C++ API-ja sa tipiziranim metodama
- klase uređivača poput QgsSettingsStringEditorWidgetWrapper
- QgsSettingsEditorWidgetRegistry: registar omotača uređivača

![image29](images/entries/36a2db1e6a9448a1bdd4699bbeaa79057e912535.webp)

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
### Mogućnost: Birač korisničkog profila
Ranije se pri zatvaranju QGIS Desktop-a tekući profil čuvao u profiles.ini, pa je poslednji zatvoreni profil postajao podrazumevani.

Nova politika izbora omogućava tri načina određivanja podrazumevanog profila:
- Poslednji profil: prethodno ponašanje, otvaranje poslednjeg zatvorenog profila
- Podrazumevani profil: ručno izabran postojeći profil koji se uvek koristi, osim ako se zada zastavicom komandne linije ili izabere u interfejsu
- Prepusti korisniku izbor pri pokretanju

Ako je izabran korisnički izbor i postoje najmanje dva profila, pre početnog ekrana prikazuje se dijalog izbora ili izrade novog profila, koji se zatim automatski učitava.

Bez obzira na politiku, jedini postojeći profil uvek se koristi; ako nijedan ne postoji, pravi se i koristi podrazumevani.

Ikonice profila olakšavaju vizuelno razlikovanje aktivnih profila.

![image30](images/entries/ac274c8186837f23d80df6142030a416efcdcb1e.webp)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Grafikoni profila
### Mogućnost: Izbor jedinice rastojanja za visinske profile
Interaktivni profili i profili rasporeda sada imaju izbor jedinice rastojanja umesto podrazumevanih jedinica CRS-a prikaza. U interaktivnom profilu dostupan je preko dugmeta podešavanja.

Profili rasporeda imaju i opciju položaja sufiksa jedinice:
- sakriveni sufiksi
- uz sve vrednosti
- uz prvu vrednost
- uz poslednju vrednost
- uz prvu i poslednju vrednost.

Jedinica vertikalne ose još se ne bira jer je osa bezdimenziona; potrebna je podrška vertikalnih CRS-ova prema [QEP-u 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267).

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izvoz visinskih profila
Nova stavka trake profila pruža više opcija izvoza.

Profil se može izvesti kao:
- 3D objekti: linija profila kao 3D preseci sa z vrednostima iz visinskih preseka
- 2D profil: grafikon rastojanja i visine kao u vidžetu
- Tabela rastojanja/visine: uzorkovane vrednosti u tabeli

Rezultati se čuvaju kao DXF, CSV ili standardni upisivi vektorski prostorni formati, poput shapefile-a i GeoPackage-a.

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodavanje slojeva visinskom profilu
1. Dugme „Dodaj slojeve” prikazuje filtriranu listu slojeva koji mogu, ali još nisu uključeni u grafikon, uključujući rastere bez oznake visinskih podataka. Izabrani slojevi automatski dobijaju visinsku oznaku i odmah se dodaju.
2. Slojevi se mogu i prevući iz stabla na profil. Zbog ograničenja biblioteka mora se držati Ctrl radi prinudnog kopiranja.

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Režim ispune iznad visinskog profila
Novi režim donosi i ograničavanje visinskog raspona ispune iznad ili ispod profila sloja.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Zaključavanje horizontalne i vertikalne razmere na iste vrednosti
Kada je uključeno, razmere su uvek jednake: nagib od 45 stepeni tako i izgleda u profilu.

Razvoj ove mogućnosti finansiran je [grupnim finansiranjem obrade oblaka tačaka i unapređenja 3D podataka](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Сензори
### Mogućnost: Osnovni okvir senzora
Okvir pruža registar tipova, upravljač i tri jednostavna senzora zasnovana na QIODevice:
- TCP priključak
- UDP priključak
- Serijski port

Upravljač senzora vezan je za projekat i omogućava njihovo registrovanje u projektnoj datoteci. Za razliku od uređaja za pozicioniranje, senzori su specifični ulazi projekta, pa su tako prenosiviji i lakši za deljenje.

Nova projektna funkcija izraza `sensor_data()` vraća poslednju vrednost senzora prema nazivu. Opcioni rok u milisekundama odbacuje vrednosti starije od njega.

![image31](images/entries/79f13eef3f01b425e4523a9dd9b0922a97712d4f.gif)

Razvoj ove mogućnosti finansirao je [Sevenson Environmental Services](https://sevenson.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Registar senzorskog interfejsa i vidžeti podešavanja
Vidžeti za TCP, UDP i serijske senzore omogućavaju podešavanje, dodavanje i uklanjanje u panelu senzora svojstava projekta.

Registar grafičkog interfejsa olakšava razvoj dodatnih Python senzora kao dodataka.

![image32](images/entries/59e82c99ec67a2bd1778543c7fa649a02e5fcf70.webp)

Razvoj ove mogućnosti finansirao je [Sevenson Environmental Services](https://sevenson.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Panel senzora u svojstvima projekta
Novi panel sadrži tabelu registrovanih senzora projekta i radnje povezivanja i prekida veze.

![image33](images/entries/e797ad206e4fbb63387d98411d8e08c6a6fe0f47.webp)

Razvoj ove mogućnosti finansirao je [Sevenson Environmental Services](https://sevenson.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Претраживач
### Mogućnost: Zadavanje komentara polja u pregledaču
Nova radnja kontekstnog menija polja zadaje ili menja komentar u izvoru, ako dobavljač podržava.

Podržani su PostgreSQL i OGR formati sa komentarima, poput GPKG-a, ESRI File Geodatabase, NetCDF-a i Geoparquet-a.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Zadavanje alternativnih naziva polja u pregledaču
Nova radnja kontekstnog menija polja zadaje ili menja alternativni naziv u izvoru, kada je podržano.

Podržani su OGR formati sa komentarima polja, poput GPKG-a, ESRI File Geodatabase, NetCDF-a i Geoparquet-a.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Dobavljači podataka
### Mogućnost: Paralelno učitavanje slojeva pri otvaranju projekta
Podržani slojevi sada se učitavaju paralelno, znatno ubrzavajući projekte sa mnogo udaljenih slojeva.

Dobavljač mora podržavati paralelno učitavanje, trenutno GDAL i PostgreSQL.

Novo napredno podešavanje isključuje ovo ponašanje po potrebi.

![image34](images/entries/809438ef5d3fd9f3574891be96131f9d113562d9.webp)

Razvoj ove mogućnosti finansirao je [KoBold Metals](https://www.koboldmetals.com/)

Ovu mogućnost je razvio [Vincent Cloarec](https://github.com/vcloarec)
### Mogućnost: Serversko filtriranje prema delu 1 ili 3
WFS/OGC API for Features (OAPIF) dobavljač proširen je naprednijim filterima otvorenih standarda.

Nove funkcije uključuju:
- filtriranje prema svojstvima objekata, OGC API Features deo 1 - /rec/core/fc-filters, uz /api krajnju tačku za listu stavki za upit
- filtriranje prema OGC API Features delu 3 - CQL2-text
- prosleđivanje izabranog CRS-a uređivaču upita
- prevođenje izraza getFeature()

Za CQL2text server mora deklarisati najmanje sledeće kroz `/conformance`:
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/filter>
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/features-filter>
- <http://www.opengis.net/spec/cql2/1.0/conf/cql2-text>
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-cql2>

Krajnja tačka `/collections/{collid}/queryables` traži se radi dobijanja svojstava za upit.

Dodatne klase usaglašenosti za napredno filtriranje su:
- <http://www.opengis.net/spec/cql2/1.0/conf/advanced-comparison-operators>: za IN, BETWEEN, LIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/case-insensitive-comparison>: za ILIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-spatial-operators>: za `intersects(geomcolumn, geomFromWkt('POINT(x y)'))` i `bbox_intersects(geomcolumn, geomFromWkt('WKT LITERAL'))`

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
### Mogućnost: Učitavanje vektorskih pločica iz datoteka u upravljaču izvorima
Kartica vektorskih pločica sada nudi servis, postojeći pristup mrežnim izvorima preko veze, ili datoteku, novu opciju direktnog dodavanja VTPK i MBTiles izvora.

![image35](images/entries/d882e2a88732692f8701f27c17fa60c6f376a29e.gif)

Razvoj ove mogućnosti finansirao je Landesamt für Vermessung und Geoinformation, Feldkirh, Austrija

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodatna korisnička svojstva vektorskih pločica
Izvori vektorskih pločica sada podržavaju neprozirnost i režime mešanja.

Svojstva sloja dobila su standardne kartice izvora i iscrtavanja. Iscrtavanje sadrži vidljivost prema razmeri, a izvor naziv sloja, zamenu CRS-a i specifične kontrole dobavljača.

Vidžeti izvora VTPK i MBTiles dobavljača kontrolišu putanju izvorne datoteke.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška neispravnih VTPK/MBTiles slojeva i prikaz VTPK-a u pregledaču
Vektorske pločice sada imaju potrebne API stavke za otkrivanje i obradu neispravnih slojeva, usklađeno sa ostalim tipovima. Savremeni API metapodataka VTPK dobavljača omogućava prikaz datoteka u pregledaču.

Razvoj ove mogućnosti finansirao je Landesamt für Vermessung und Geoinformation, Feldkirh, Austrija

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Mogućnost: Opcije PDF formata za WMS GetPrint
Parametar `FORMAT_OPTIONS` QGIS Server-a sada prosleđuje i PDF opcije WMS GetPrint-u, pružajući veću kontrolu GeoPDF izvoza, poput georeferenciranja i pojednostavljivanja geometrije.

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Podesiva veličina keša mogućnosti
Veličina keša GetCapabilities zahteva zadaje se celobrojnim parametrom `QGIS_SERVER_CAPABILITIES_CACHE_SIZE`, brojem zahteva za čuvanje. Kada se popuni i dokument ukloni, beleži se obaveštenje o uklanjanju keširanog WMS dokumenta.

Ovu mogućnost je razvio [Jürgen Fischer](https://github.com/jef-n)
### Mogućnost: Naziv za prikaz u GetFeatureInfo odgovoru
Novi parametar `WITH_DISPLAY_NAME` dodaje naziv za prikaz u `GetFeatureInfo` odgovor, slično postojećem `WITH_MAPTIP`.

Razvoj ove mogućnosti finansirao je [3liz.com](https://3liz.com)

Ovu mogućnost je razvio [Étienne Trimaille](https://github.com/Gustry)
### Mogućnost: Potpuno listanje HTML stranice stavki kolekcije OGC API - Features
Radi lakšeg pregleda i više informacija HTML šablonu dodato je:
- listanje koje uvek prikazuje ukupan broj stranica
- podesiva veličina stranice preko padajuće liste
- broj odgovarajućih stavki
- broj vraćenih stavki
- kontrole listanja i veličine i na dnu stranice

![image36](images/entries/2fc23a3a7f310ae6cc53ae4ff676c5a96eb8c34a.webp)

Ovu mogućnost je razvio [Björn Hinkeldey](https://github.com/pathmapper)
## Mogućnosti programiranja
### Mogućnost: Bolja pomoć Python konzole
Nova komanda `?` prikazuje korisnu pomoć, ključne promenljive i pomoćne funkcije za bolji rad programera u QGIS Desktop-u.

Pomoćne funkcije `_pyqgis` i `_api` primaju instancu ili klasu i prikazuju odgovarajuću stranicu QGIS ili Qt dokumentacije.

![image37](images/entries/5eae659a4df942e04095e38fa5256e7c1436ae39.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Komande ljuske iz Python konzole
QGIS Python konzola prati IPython ponašanje za pokretanje sistemskih komandi.
- Komanda komandne linije pokreće se sintaksom `!<cmd>`. Konzola pokreće podproces i prosleđuje njegov izlaz u prikaz izlaza Python konzole.
- Dok podproces radi, unos prelazi u STDIN režim i prosleđuje unete znakove procesu. Tako se mogu poslati potvrde koje program traži.
- To olakšava pristup komandama poput pip-a za instalaciju i uklanjanje zavisnosti direktno u kontekstu QGIS projekta.
- U STDIN režimu Ctrl+C prekida podproces.
- Rezultat komande dodeljuje se promenljivoj sintaksom `var = !cmd`

![image38](images/entries/6f4da5dd9d63b6c8e0914c4ad4e7e79ccdfea109.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Radnja preoblikovanja koda u uređivačima
Python uređivač konzole dobio je automatsko oblikovanje i proveru koda, u skladu sa savremenim uređivačima.

Dodatna podešavanja uključuju:
- oblikovanje neposredno pre čuvanja skripte
- sortiranje uvoza pomoću isort-a
- najveću dužinu reda koja određuje prelom i lenjir uređivača

Bira se autopep8 ili black, uz opcije:
- nivo, samo za autopep8; videti [nivo agresivnosti Autopep8](https://pypi.org/project/autopep8/#more-advanced-usage)
- ujednačavanje navodnika, samo black: zamena jednostrukih dvostrukim gde je moguće

isort sortira uvoze u tri grupe:
- standardna biblioteka: re, os, sys, json i druge
- spoljni moduli: PyQt5, pandas, dateutil i drugi
- sopstveni moduli: qgis, processing i drugi

Ovo olakšava dosledan razvoj prema dobroj praksi, poboljšava kvalitet, čitljivost i efikasnost, naročito uz kontrolu verzija.

![image39](images/entries/4d955fb378b92e625bbfbd84e720d680fecbd063.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Prebacivanje Python konzole u pun glavni prozor
Dodato je isto dugme kao kod 3D prikaza i tabela atributa, za lako prebacivanje konzole između zasebnog glavnog prozora i usidrenog vidžeta.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Preoblikovanje HTML koda u uređivačima
Uređivači klase `QgsCodeEditorHTML` mogu lepo oblikovati HTML u QGIS-u. Potrebne su Python biblioteke BeautifulSoup4 ili lxml za obradu XML/HTML podataka.

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ograničena podrška GeoJSON identifikatora: samo čitanje tekstualnih ID-ova | [#53214](https://github.com/qgis/QGIS/issues/53214) | Samo analiza — ispravka van obuhvata | nije prijavljeno — \[čišćenje\] QgsOgrFeatureIterator(): uklanjanje, nadamo se, suvišnog koda za tekst podskupa |
| Curenje memorije pri „Order by” | [#53198](https://github.com/qgis/QGIS/issues/53198) | [PR #53266](https://github.com/qgis/QGIS/pull/53266) | Није доступно |
| Pregledač veoma sporo otvara direktorijum sa više GDB baza | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53267](https://github.com/qgis/QGIS/pull/53267) | Izgradnja za armv7 ne uspeva na openSUSE Tumbleweed-u |
| Dodavanje .pgwx kao mogućeg world tipa za georeferencirani PNG | [#53125](https://github.com/qgis/QGIS/issues/53125) | [GDAL PR 7864](https://github.com/OSGeo/gdal/pull/7864) | Nije primenljivo — GDAL ispravka |
| Neuspela provera tvrdnje pri filtriranju GeoParquet sloja | [#53301](https://github.com/qgis/QGIS/issues/53301) | [GDAL PR 7882](https://github.com/OSGeo/gdal/pull/7882) | Nije primenljivo — GDAL ispravka |
| Zadati URL parametri ne zadržavaju se u vezi WFS OGC API - Features | [#49154](https://github.com/qgis/QGIS/issues/49154) | Pokušano ponavljanje — previše složeno | Domen polja napravljen neispravno |
| Domen polja napravljen neispravno | [#52318](https://github.com/qgis/QGIS/issues/52318) | [PR #53314](https://github.com/qgis/QGIS/pull/53314) | [PR #53349](https://github.com/qgis/QGIS/pull/53349) |
| Duže otvaranje GPKG datoteke u novijim verzijama | [#53525](https://github.com/qgis/QGIS/issues/53525) | [PR #53566](https://github.com/qgis/QGIS/pull/53566) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli (strk)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Pomerena linija u QGIS-u prikazuje problem sa upravnim oznakama | [#53165](https://github.com/qgis/QGIS/issues/53165) | [PR #53234](https://github.com/qgis/QGIS/pull/53234) | [PR #53308](https://github.com/qgis/QGIS/pull/53308) |
| Neobično ponašanje jednostranog bafera | [#52795](https://github.com/qgis/QGIS/issues/52795) | [geos PR 912](https://github.com/libgeos/geos/pull/912) | Nije primenljivo — GEOS ispravka |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Sandro Santilli (strk)](http://strk.kbt.io/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (itOpen / qcooperative)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Nepotpun kontekst izraza filtera legende | [#53229](https://github.com/qgis/QGIS/issues/53229) | [PR #53296](https://github.com/qgis/QGIS/pull/53296) | Na čekanju |
| LineString je pomeren u CRS-u 3857 pri korišćenju alatke temena i isecanja objekata na obuhvat prikaza | [#45200](https://github.com/qgis/QGIS/issues/45200) | [PR #53384](https://github.com/qgis/QGIS/pull/53384) | Na čekanju |
| QGIS Server WMTS vraća pogrešan WGS84BoundingBox sloja | [#53213](https://github.com/qgis/QGIS/issues/53213) | nije moguće reprodukovati | Obrazac nasumično ne prikazuje vrednosti osim kada se uključi režim uređivanja |
| OGC API Features zanemaruje zaglavlje „X-Qgis-Service-Url” | [#53367](https://github.com/qgis/QGIS/issues/53367) | neće biti ispravljeno | Fiksna veličina legende ne poštuje se pri izvozu rasporeda |
| Prijanjanje na nasumična temena posle deljenja objekata | [#53040](https://github.com/qgis/QGIS/issues/53040) | nije moguće reprodukovati | Kartografsko postavljanje oznaka sa rastojanjem od granica simbola prikazuje pomerene oznake za MultiPoint objekte |
| Grupno iscrtavanje slojeva izgleda zaobilazi zaključavanje slojeva u rasporedu za štampu. | [#53379](https://github.com/qgis/QGIS/issues/53379) | [PR #53428](https://github.com/qgis/QGIS/pull/53428) | na čekanju, ali PR još nije pregledan |
| Izraz stavke legende u rasporedu karte ne prikazuje se ispravno | [#53244](https://github.com/qgis/QGIS/issues/53244) | [PR #53434](https://github.com/qgis/QGIS/pull/53434) | nije vredno, nije kritično |
| parametar opacities ne primenjuje se na oznake GetMap zahteva | [#48020](https://github.com/qgis/QGIS/issues/48020) | [PR #53438](https://github.com/qgis/QGIS/pull/53438) | na čekanju, ali PR još nije pregledan |
| Lista za povezivanje postojećih podređenih objekata ne pomaže izboru pravih | [#53410](https://github.com/qgis/QGIS/issues/53410) | neće biti ispravljeno | Prijanjanje objekata na linije ne radi za lučne elemente |
| Vidžeti obrasca atributa nisu isključeni kada je mogućnost uređivanja definisana podacima, a sloj nije u režimu uređivanja | [#53031](https://github.com/qgis/QGIS/issues/53031) | [PR #53506](https://github.com/qgis/QGIS/pull/53506) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Alex Bruy (LutraConsulting)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| \[Izrazi\]: nedostaje pomoć za operator „//” | [#52094](https://github.com/qgis/QGIS/issues/52094) | [PR #53355](https://github.com/qgis/QGIS/pull/53355) | [PR #53396](https://github.com/qgis/QGIS/pull/53396) |
| Preuzorkovanje ili promena razmere rastera ne mogu se pronaći u meniju ili alatkama obrade | [#49208](https://github.com/qgis/QGIS/issues/49208) | [PR #53356](https://github.com/qgis/QGIS/pull/53356) | Greška pri zatvaranju dijaloga algoritma: RuntimeError: umotani C/C++ objekat tipa QgsMapToolCapture je obrisan |
| Izvoz ili pokretanje modela kao Python koda ne obrađuje novi red komentara algoritma | [#50715](https://github.com/qgis/QGIS/issues/50715) | [PR #53358](https://github.com/qgis/QGIS/pull/53358) | [PR #53397](https://github.com/qgis/QGIS/pull/53397) |
| Dugme za dodavanje XYZ sloja kroz upravljač izvorima ostaje isključeno | [#52622](https://github.com/qgis/QGIS/issues/52622) | [PR #53359](https://github.com/qgis/QGIS/pull/53359) | [PR #53404](https://github.com/qgis/QGIS/pull/53404) |
| Izlaz algoritma skače gore levo pri pomeranju | [#51757](https://github.com/qgis/QGIS/issues/51757) | [PR #53363](https://github.com/qgis/QGIS/pull/53363) | [PR #53402](https://github.com/qgis/QGIS/pull/53402) |
| Kolona naziva u preuređivanju polja uvek prikazuje alternativni naziv umesto pravog | [#53028](https://github.com/qgis/QGIS/issues/53028) | [PR #53365](https://github.com/qgis/QGIS/pull/53365) | [PR #53407](https://github.com/qgis/QGIS/pull/53407) |
| Skup podataka Sentinel 1 ne radi ispravno | [#52694](https://github.com/qgis/QGIS/issues/52694) | Nije greška, pogrešan izbor formata za ogromne složene geometrije | Generisanje XYZ pločica (MBTiles) — greška pri pokretanju |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alex Bruy (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| QgsRasterIterator.readNextRasterPart() ima curenje memorije | [#53412](https://github.com/qgis/QGIS/issues/53412) | [PR #53444](https://github.com/qgis/QGIS/pull/53444) | [PR #53445](https://github.com/qgis/QGIS/pull/53445) |
| Opcije nekih vrednosti obrade ne čuvaju se posle zatvaranja prozora | [#53204](https://github.com/qgis/QGIS/issues/53204) | [PR #53458](https://github.com/qgis/QGIS/pull/53458) | не |
| Sloj se ne može uvesti iz PostGIS pogleda ili materijalizovanog pogleda bez primarnog ključa | [#52943](https://github.com/qgis/QGIS/issues/52943) | Nije greška |  |
| Neželjena temena pri praćenju | [#52935](https://github.com/qgis/QGIS/issues/52935) |  |  |
| Topološka provera ne ističe sve greške preklapanja u prikazu | [#52903](https://github.com/qgis/QGIS/issues/52903) | [PR #53470](https://github.com/qgis/QGIS/pull/53470) |  |
| Ne može se uneti veličina fiksnog intervala stepenovanog iscrtavača | [#52356](https://github.com/qgis/QGIS/issues/52356) | [PR #53479](https://github.com/qgis/QGIS/pull/53479) | [PR #53508](https://github.com/qgis/QGIS/pull/53508) |
| Vektorske pločice ne isecaju se na okvir karte rasporeda kada je uključena maska | [#52347](https://github.com/qgis/QGIS/issues/52347) | Problem u Qt biblioteci |  |
| Funkcija Splitfeatures | [#52145](https://github.com/qgis/QGIS/issues/52145) | [PR #53526](https://github.com/qgis/QGIS/pull/53526) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Obrisani grafikon profila ponovo se crta kada se sloj uključi ili isključi | [#48117](https://github.com/qgis/QGIS/issues/48117) | [PR #53468](https://github.com/qgis/QGIS/pull/53468) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes (Oslandia)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Legenda se ne ažurira dinamički u atlasu | [#53442](https://github.com/qgis/QGIS/issues/53442) | Još u izradi |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijava, GitHub ako je prijavljeno | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Brojne ispravke regresija ekrana visoke gustine posle novog pristupa uvedenog u 3.32 | Više | [PR #53556](https://github.com/qgis/QGIS/pull/53556) , [PR #53533](https://github.com/qgis/QGIS/pull/53533) , [PR #53531](https://github.com/qgis/QGIS/pull/53531) | [PR #53517](https://github.com/qgis/QGIS/pull/53517) |
| Ispravna podrška novih vsi arhivskih formata iz GDAL-a 3.7 | [PR #53515](https://github.com/qgis/QGIS/pull/53515) | Nije primenljivo |  |
| Čuvanje ažuriranih Postgres pristupnih podataka u izvoru sloja | [#37632](https://github.com/qgis/QGIS/issues/37632) | [PR #53465](https://github.com/qgis/QGIS/pull/53465) | Nije primenljivo |
| Čišćenje iface signalnih veza pri uklanjanju dodatka obrade | [#53455](https://github.com/qgis/QGIS/issues/53455) | [PR #53461](https://github.com/qgis/QGIS/pull/53461) | Previše rizično / mala korist |
| Sprečavanje blokiranja interfejsa pri zatvaranju prozora izvršavanja SQL-a | Neprijavljeno | [PR #53448](https://github.com/qgis/QGIS/pull/53448) | Previše rizično |
| Ispravno čišćenje praznih Python faulthandler dnevnika | [#50609](https://github.com/qgis/QGIS/issues/50609) | [PR #53417](https://github.com/qgis/QGIS/pull/53417) | Previše rizično |
| Ispravka pada pri zatvaranju QGIS-a | Neprijavljeno | [PR #53414](https://github.com/qgis/QGIS/pull/53414) | [PR #53418](https://github.com/qgis/QGIS/pull/53418) |
| Ispravno čišćenje arhivskih datoteka projekta pre čišćenja ili zamene arhive | [#53034](https://github.com/qgis/QGIS/issues/53034) | [PR #53400](https://github.com/qgis/QGIS/pull/53400) | Previše rizično |
| Ne otvarati skupove podataka pri popunjavanju direktorijuma pregledača radi provere podrške za prevlačenje slojeva | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53398](https://github.com/qgis/QGIS/pull/53398) | Odloženo |
| Ispravka pada pri upisu stavke istorije obrade | Neprijavljeno | [PR #53394](https://github.com/qgis/QGIS/pull/53394) | Nije primenljivo |
| Ispravka zanemarivanja izabranog CRS-a | [#53309](https://github.com/qgis/QGIS/issues/53309) | [PR #53393](https://github.com/qgis/QGIS/pull/53393) | Ispravka mutnih ikonica stila u svojstvima projekta na ekranima visoke gustine |
| Ispravka GRASS dobavljača koji upućuje na zastarelu pomoć | [#53105](https://github.com/qgis/QGIS/issues/53105) | [PR #53372](https://github.com/qgis/QGIS/pull/53372) | [PR #53375](https://github.com/qgis/QGIS/pull/53375) |
| Ispravka rotacije i poravnanja tačkastih tekstualnih napomena | Neprijavljeno | [PR #53337](https://github.com/qgis/QGIS/pull/53337) | Nije primenljivo |
| Proširenje raspona z-indeksa napomena | Neprijavljeno | [PR #53319](https://github.com/qgis/QGIS/pull/53319) | [PR #53326](https://github.com/qgis/QGIS/pull/53326) |
| Ispravka skaliranja pozadinskih markera teksta napomena | Neprijavljeno | [PR #53318](https://github.com/qgis/QGIS/pull/53318) | Ispravka pada na neispravnim GRASS putanjama |
| Označavanje udaljenih OneDrive direktorijuma kao sporih udaljenih putanja na Windows-u | [#51710](https://github.com/qgis/QGIS/issues/51710) | [PR #53315](https://github.com/qgis/QGIS/pull/53315) | Previše rizično |
| Ispravka pada pri izradi GRASS skupova karata kada se pritisne postavljanje bez izabranog regiona | Neprijavljeno | [PR #53293](https://github.com/qgis/QGIS/pull/53293) | [PR #53311](https://github.com/qgis/QGIS/pull/53311) |
| Ispravka rezultata testa prilagođene transformacije koordinata | [#52184](https://github.com/qgis/QGIS/issues/52184) | [PR #53292](https://github.com/qgis/QGIS/pull/53292) | [PR #53353](https://github.com/qgis/QGIS/pull/53353) |
| Ne praviti alfa kanale za nerotirane rastere sa jugom nagore | [#50879](https://github.com/qgis/QGIS/issues/50879) | [PR #53290](https://github.com/qgis/QGIS/pull/53290) | [PR #53310](https://github.com/qgis/QGIS/pull/53310) |
| Znatno ubrzavanje pregledača kada je vidljivo mnogo datoteka | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53268](https://github.com/qgis/QGIS/pull/53268) | [PR #53299](https://github.com/qgis/QGIS/pull/53299) |
| Prosleđivanje namene iscrtavača iz algoritma preuzimanja vektorskih pločica | [#53183](https://github.com/qgis/QGIS/issues/53183) | [PR #53258](https://github.com/qgis/QGIS/pull/53258) | Nije primenljivo |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
