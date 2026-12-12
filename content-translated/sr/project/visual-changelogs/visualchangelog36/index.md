---
HasBanner: false
draft: false
releaseDate: '2019-02-22'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.6
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.6{#changelog36 }
![image1](images/projects/f335c2ee37b714ad6eec143246d947f09a5ff2f1.png)

Datum izdanja: 2019-02-22

Najbolje QGIS izdanje do sada! QGIS 3.6 donosi ogroman broj novina, čije ćemo najvažnije delove ovde pokušati da predstavimo. Kao i uvek, podsećamo vas da je QGIS projekat otvorenog koda. Ako ste u mogućnosti, razmislite o podršci našem radu donacijama, sponzorstvom ili doprinosima kodu, dokumentaciji, sajtu i drugim delovima projekta.

Zahvalnost

Hvala programerima, autorima dokumentacije, testerima i svim ljudima koji poklanjaju vreme i trud ili finansiraju druge. QGIS zajednica vam želi prijatan rad sa izdanjem! Za doprinos vremenom, novcem ili drugim radom posetite qgis.org i pridružite nam se!

QGIS podržavaju donatori i sponzori. Aktuelni spisak donatora koji su projektu uplatili veće ili manje priloge nalazi se na našoj listi donatora. Ako želite da postanete zvanični sponzor, detalje potražite na stranici o sponzorstvu. Sponzorisanje nam pomaže da finansiramo polugodišnje sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Алати карте
### Mogućnost: Dekoracija naslovne oznake
Dodata je nova dekoracija za brzo dodavanje naslova u prikaz karte. Sadrži pozadinsku traku sa podesivom bojom i neprozirnošću.

![image2](images/entries/400e617d8059eddcd1228f3ce6861d6087f65794.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Centriranje dekoracija pri vrhu ili dnu
Dekoracije autorskih prava i novododate naslovne dekoracije sada se mogu centrirati pri vrhu ili dnu prikaza karte.

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Ispravke i poboljšanja alatke za temena
Napomena: sve dole navedene izmene prenete su u LTR, pa će se pojaviti i u QGIS 3.4.5.
### Izbor („zaključavanje”) objekta pre uređivanja
U QGIS 2.18 uvek je trebalo prvo izabrati objekat pre uređivanja. U QGIS 3 toga nije bilo — bilo koji objekat mogao se uređivati u svakom trenutku. Sada ponovo omogućavamo izbor, odnosno „zaključavanje” objekta, pomoću **desnog klika**.

U ranijim verzijama QGIS-a 3 desni klik na objekat otvarao je mali iskačući meni sa opcijom uređivača temena. **Sada desni klik na objekat odmah prikazuje uređivač temena i onemogućava uređivanje svih drugih objekata.**

„Zaključani” objekat može se ponovo otključati klikom na njega ili na praznu oblast, čime se vraćamo u podrazumevani režim uređivanja više objekata.

**Kada se na jednom mestu pokazivača nalazi više objekata, ponovljeni desni klikovi kruže kroz njih** — svaki desni klik zaključava drugi objekat. Kada svi objekti budu ponuđeni, nijedan neće biti zaključan, a dalji desni klikovi ponovo započinju krug.

Zaključavanje je moguće klikom na teme, ivicu ili unutrašnjost objekta, u slučaju poligona.
### Dodavanje novog temena bez pomeranja
Sada je moguće koristiti **Shift + dvostruki klik za dodavanje novog temena bez postavljanja na novu lokaciju**. To je korisno kada želite dodatna temena na postojećim segmentima.
### Režim „Trenutni sloj” sada je podrazumevan
Od dva režima alatke za temena, „svi slojevi” je ranije bio podrazumevan. Povratne informacije korisnika pokazale su da je to ređi slučaj i da im više odgovara podrazumevani režim „trenutni sloj”.

Razvoj ove mogućnosti finansirala je [Nemačka grupa korisnika QGIS-a](http://qgis.de/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Skrati/produži
Za razliku od mnogih programa, ova alatka omogućava menjanje i linija i višestrukih linija, kao i poligona i višestrukih poligona. Ne mora se menjati samo kraj linije, već bilo koji segment geometrije. Druga strana je što to može dovesti do neispravnih geometrija, za šta je odgovoran korisnik.

Alatka traži izbor granice, odnosno segmenta do kog će drugi segment biti produžen ili skraćen. Za razliku od alatke za čvorove, proverom se obezbeđuje da se menja samo sloj koji se uređuje.

Kada su oba segmenta u 3D, alatka interpolira granični segment da bi dobila Z vrednost.

Pri skraćivanju klikom morate izabrati deo koji treba skratiti.

Razvoj ove mogućnosti finansirao je [Mairie de Megève](https://www.megeve.fr/)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Mogućnost: Pravougaonik iz tri tačke (projektovano)
Već postoji metoda pravljenja pravougaonika iz tri tačke, pri čemu je jedna stranica određena rastojanjem prve i druge tačke, a druga rastojanjem treće i druge tačke.

Ova nova metoda pravi pravougaonik iz tri tačke tako da je druga stranica određena rastojanjem tačke do njene upravne projekcije na segment ili njegov produžetak.

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Mogućnost: Alatka za identifikaciju za slojeve mreže
Alatka za identifikaciju sada radi na sloju mreže. Prikazuje vrednosti skalarnih i vektorskih komponenti mreže u trenutnom vremenu.

![image3](images/entries/62a172172d717af1b5399af4006db1ee0e82c7f5.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Lutra Consulting

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Izrazi
### Mogućnost: Nove funkcije izraza
- `force_rhr`: nameće poligonima pravilo desne ruke, po kome se površina omeđena poligonom nalazi desno od granice. Konkretno, spoljašnji prsten ima smer kazaljke na satu, a unutrašnji prstenovi suprotni smer.
- `decode_uri`: prima parametar sloja i opcioni parametar dela URI-ja. Vraća detalje izvora podataka sloja, čiji sadržaj zavisi od dobavljača podataka. Ako se pozove samo sa parametrom sloja, vraća mapu svih raspoloživih informacija. Ako je zadat i deo, iz mape se izdvaja samo vrednost traženog dela.
- `path` je dodat kao opcija funkcije izraza `layer_property`
- `array_sort`: sortira niz elemenata
- `nullif`
- sqlite_fetch_and_increment
- `make_rectangle_3points`: pravi pravougaonik iz tri tačke. Postoje opcije na osnovu rastojanja ili projekcije. Opcija rastojanja: druga stranica jednaka je rastojanju druge i treće tačke. Opcija projekcije: druga stranica jednaka je rastojanju treće tačke od njene upravne projekcije na segment ili njegov produžetak.
- `make_square`: pravi kvadrat iz dijagonale.
- from_json
- to_json

### Mogućnost: Uglaste zagrade za lak pristup elementima mapa i nizova
Omogućava izraze poput:
- array(1,2,3)\[0\] -\> 1
- array(1,2,3)\[2\] -\> 3
- array(1,2,3)\[-1\] -\> 3 (kao u Python-u, negativni indeksi broje od kraja niza)
- array(1,2,3)\[-3\] -\> 1
- map(\'a\',1,\'b\',2)\[\'a\'\] -\> 1
- map(\'a\',1,\'b\',2)\[\'b\'\] -\> 2

Ovu mogućnost su razvili Nyall Dawson, Mathieu Pellerin
### Mogućnost: Nove promenljive izraza karte
- \@map_crs_description: ime koordinatnog referentnog sistema karte.
- \@map_crs_acronym: skraćenica koordinatnog referentnog sistema karte.
- \@map_ellipsoid_acr: skraćenica elipsoida koordinatnog referentnog sistema karte.
- \@map_crs_proj4: Proj4 definicija koordinatnog referentnog sistema.
- \@map_crs_wkt: WKT definicija koordinatnog referentnog sistema.

Ovu mogućnost je razvio Alexis Roy-Lizotte
### Mogućnost: Nova funkcija try() za hvatanje grešaka
Nova funkcija try() pokušava da izračuna izraz i vraća njegovu vrednost ako nema greške. Ako izraz daje grešku, vraća se alternativna vrednost ako je zadata, a u suprotnom null.

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
## Korisnički interfejs
### Mogućnost: Nova siva tema „Blend of Gray”
U QGIS je stigla potpuno nova tema interfejsa „Blend of Gray”. Pored toga, na postojeću temu „Night Mapping” primenjene su stotine ispravki, podešavanja i poboljšanja.

![image4](images/entries/32e743ea5bf84c96b86ea31160b1677b6362eacf.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Višeredni izbor i uređivanje u uređivačima koda i izraza
Držanjem tastera Ctrl pri izboru u QGIS uređivačima izraza i Python skripti možete izabrati višeredni blok teksta i uređivati ga odjednom.

Ovu mogućnost je razvio [Nyall Dawson ()](https://north-road.com)
## Симбологија
### Mogućnost: Bolji rad sa .XML bibliotekama stilova
Panel pregledača sada prikazuje QGIS XML biblioteke stilova, a ti fajlovi mogu se prevući i na QGIS prozor. Otvara se dijalog za pregled biblioteke i uvoz stilova iz nje u QGIS instalaciju.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Opciono nametanje pravila desne ruke pri iscrtavanju poligonskih simbola
Ova nova opcija, dostupna pod dugmetom „Napredno” za simbole ispune, nameće iscrtanim poligonima standardno pravilo desne ruke za orijentaciju prstenova: spoljašnji u smeru kazaljke na satu, a svi unutrašnji u suprotnom smeru.

Ispravka orijentacije primenjuje se samo pri iscrtavanju, dok izvorna geometrija objekta ostaje nepromenjena.

To omogućava simbole ispune doslednog izgleda bez obzira na iscrtavani skup podataka i orijentaciju prstenova pojedinačnih objekata.

Razvoj ove mogućnosti finansirala je Nemačka grupa korisnika QGIS-a

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Jednostavne linije i linije od markera samo za spoljašnji ili unutrašnje prstenove
Nova opcija prikazuje se kada se simbol jednostavne linije ili linije od markera koristi kao deo simbola ispune za poligone. Podrazumevano se iscrtavaju unutrašnji i spoljašnji prstenovi, a nova postavka omogućava samo spoljašnji ILI samo unutrašnje prstenove. Tako postaje moguća ranije nedostupna simbolizacija, poput linije od markera na unutrašnjim prstenovima sa markerima okrenutim ka unutrašnjosti poligona.

Razvoj ove mogućnosti finansirala je Nemačka grupa korisnika QGIS-a

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Marker rasterske slike
QGIS-u je dodat novi tip simbolike markera rasterske slike, koji omogućava korišćenje rasterskog, odnosno bitmapskog fajla slike kao markera. Mogu se prilagoditi širina, visina, odnos stranica, rotacija i neprozirnost.

Uz izvor slike definisan podacima, ova simbolika je odličan način prikaza georeferenciranih slika u prikazu karte.

![image5](images/entries/511ac83d3b841be6ae81db5f5d0f319e07e9656e.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Udaljeni URL-ovi ili ugrađene slike za rastersku ispunu
Kao SVG i marker rasterske slike, rasterska ispuna sada može koristiti HTTP(s) URL-ove ili fajlove neposredno ugrađene u sam simbol.

Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Upotreba prikaznih vrednosti u klasifikovanim iscrtavačima
Kada je polje podešeno sa vezom vrednosti, mapom vrednosti ili drugim prikaznim vrednostima i koristi se kao izvor klasifikovanog iscrtavača, za oznake kategorija uzimaju se prikazne vrednosti.

Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: Spajanje kategorija u kategorizovanom iscrtavaču
Ova izmena omogućava izbor više postojećih kategorija i njihovo grupisanje u jednu kategoriju koja važi za sve izabrane vrednosti.

Time se pojednostavljuje stilizovanje slojeva sa mnogo kategorija, kada se brojne različite kategorije mogu grupisati u manji skup kojim je lakše upravljati i koji važi za više vrednosti.

Opcija je dostupna u kontekstnom meniju na desni klik u listi kategorija kada je izabrano više kategorija.

![image6](images/entries/159eb5270ab436adbbddba1c92799d8621a0b8e5.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Boje projekta u dugmadima boja definisanih podacima
Dugmadima definisanim podacima koja su vezana za boju dodaje se novi odeljak „Boje projekta”. Meni boja sadrži sve boje trenutne šeme boja projekta, definisane kroz svojstva projekta.

Kada se dugmetom izabere boja projekta, svojstvo se povezuje sa njom. Automatski prati sve buduće promene te boje u svojstvima projekta.

Korisnici tako jednom definišu zajedničke boje projekta i zatim povezuju boje simbola, oznaka, rasporeda i drugih elemenata sa tim unapred zadatim bojama. Veza je aktivna: jedna promena odražava se SVUDA. To je znatno lakše od menjanja boje stotinu puta kroz simbole, oznake i druge delove projekta!

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Poboljšanja dijaloga upravljača stilovima
Dijalog upravljača stilovima dobio je više poboljšanja:
- Dodat je novi režim „prikaz liste”
- Dodata je kartica „sve”, koja prikazuje sve odgovarajuće simbole bez obzira na tip

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: SLD izvoz rasterskih stilova
QGIS sada može izvoziti stilizovanje rastera u SLD, na primer za upotrebu u GeoServer-u. Pogledajte: <https://docs.geoserver.org/latest/en/user/styling/qgis/index.html#exporting-raster-symbology>

![image7](images/entries/7ab383dfaa0a0dbc9651168a56f44e2275b8c2df.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su OSGeo UK, GeoServer PSC, Brad Hards

Ovu mogućnost su razvili [Luigi Pirelli i GeoSolutions](https://www.geo-solutions.it/)
## Digitalizacija
### Mogućnost: Poboljšanja georeferencera
- dodavanje dX, dY i reziduala za GCP tačke
- dodavanje opcije automatskog čuvanja GCP tačaka u putanji izmenjenog rastera

![image8](images/entries/2d6278e2e65be30ceb12ff30f26d34dae6196e42.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Faneva Andriamiadantsoa](https://github.com/Fanevanjanahary)
### Mogućnost: Sprečavanje minimizovanja georeferencera pri dodavanju tačaka
Korisnici sada mogu isključiti automatsko minimizovanje prozora georeferencera pri dodavanju novih kontrolnih tačaka iz prikaza karte. To ponašanje može smetati kod više monitora, kada je poželjno da oba prozora ostanu vidljiva tokom dodavanja tačaka.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Upravljanje podacima
### Mogućnost: Komentari u upravljaču bazama podataka
Ovu mogućnost je razvio [Corentin Falcone (SIRS)](https://www.sirs-fr.com/sirs/fr/)
## Obrasci i vidžeti
### Mogućnost: Novi vidžet obrasca za binarna (BLOB) polja
Ovaj vidžet dostupan je samo za binarna polja i za njih je podrazumevan. Prikazuje oznaku da li je BLOB polje prazno, a ako nije, prikazuje veličinu sadržaja u bajtovima, kilobajtovima i drugim jedinicama.

Dugme padajućeg menija omogućava čuvanje trenutnog binarnog sadržaja polja u fajl na disku, brisanje sadržaja BLOB polja ili ugrađivanje binarnog sadržaja izborom fajla sa računara.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Uređivač rasporeda karte
### Mogućnost: Poboljšanja okvira mreže
Korisnici sada mogu zadati marginu okvira mreže u stavkama karte rasporeda. Dodati su i stilovi okvira „Zebra (nautički)” i „Linijska ivica (nautički)”, koji prikazuju blokove u nautičkom stilu na uglovima mreže kada joj je zadata margina.

Ovu mogućnost je razvio konst
### Mogućnost: Bolji izvoz teksta i oznaka
Pri izvozu rasporeda za štampu u PDF ili SVG korisnici sada biraju način izvoza teksta i oznaka. Mogu pretvoriti sav tekst u konture/krive, kao ranije podrazumevano, ili ostaviti tekst i oznake kao tekstualne objekte.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Poboljšanja označavanja karte
Poboljšano je više aspekata iscrtavanja oznaka u stavkama karte rasporeda.
- Nova postavka omogućava kontrolu najmanje udaljenosti oznaka od ivica stavke karte za svaku kartu. Veličine se mogu zadati u milimetrima, inčima, pikselima i drugim jedinicama, a podržane su i margine oznaka definisane podacima.
- Nova postavka za svaku kartu kontroliše vidljivost delimičnih oznaka. Podrazumevano je isključena, za razliku od prikaza karte gde je uključena za novi projekat, jer rasporedi treba podrazumevano da koriste postavke za najkvalitetniji kartografski izlaz.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Prerada prečica za obuhvat i razmeru stavke karte
Dugmad za usklađivanje stavki karte rasporeda sa trenutnim prikazom karte i obrnuto premeštena su na novu traku alatki pri vrhu prozora svojstava stavke karte.

Dodate su i radnje za usklađivanje razmere stavke karte sa glavnim prikazom karte i razmere glavnog prikaza sa izabranom kartom rasporeda. One odgovaraju postojećim postavkama za preuzimanje obuhvata iz prikaza karte i slanje obuhvata U prikaz karte.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Stavke rasporeda mogu „blokirati” oznake karte
Ova mogućnost omogućava označavanje drugih stavki rasporeda, poput razmernika, strelica severa i umetnutih karata, kao prepreka oznakama u stavci karte. Time se sprečava postavljanje oznaka ispod njih, pa mehanizam oznaka pokušava alternativni položaj ili potpuno izostavlja oznaku.

To omogućava kartografski privlačnije karte: oznake ispod drugih stavki teško se čitaju, a bez ove postavke nije jednostavno sprečiti QGIS da ih postavi u te zaklonjene oblasti.

Stavke prepreke zadaju se kroz svojstva stavke karte, u panelu postavki oznaka. Postavka važi za svaku stavku karte zasebno, pa razmernik može blokirati oznake jedne karte rasporeda, a drugih ne, ako želite.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Upozorenja pri izvozu
Pri izvozu rasporeda za štampu QGIS sada automatski proverava česte greške i upozorava korisnika kada ih pronađe:
- Razmernici koji nisu povezani sa stavkom karte
- Stavke slike sa neispravnim ili nedostajućim putanjama, odnosno povezane sa nečitljivim fajlovima slika
- Pregledi karte koji više nisu povezani sa važećom stavkom karte

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Kontrola redosleda iscrtavanja obuhvata pregleda karte
QGIS omogućava crtanje obuhvata pregleda ispod oznaka karte, što je novo podrazumevano ponašanje. U verziji 3.6 dodate su opcije crtanja ispod svih slojeva ili iznad odnosno ispod određenog sloja. Time se tačno kontroliše položaj pregleda u redosledu slojeva stavke karte, na primer ispod pojedinih slojeva objekata poput puteva, a iznad pozadinskih slojeva.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Nove promenljive izraza za stavke legende
Dodate su nove promenljive za izraze definisane podacima u stavkama legende rasporeda, uključujući:
- \@legend_title
- \@legend_column_count
- \@legend_split_layers
- \@legend_wrap_string
- \@legend_filter_by_map
- \@legend_filter_out_atlas

Ako je legenda povezana sa kartom, izrazi u njoj imaju pristup i povezanim promenljivama, uključujući \@map_scale, \@map_extent i druge.

Pored toga, simboli iscrtani kao deo legende sada koriste ceo raspoloživi kontekst izraza legende. To znači da imaju pristup promenljivama poput trenutnog objekta atlasa.

Ovu mogućnost je razvio Alexis Roy-Lizotte
### Mogućnost: Izrazi u tekstu stavke legende
Ova mogućnost omogućava neposredno ugrađivanje izraza u tekst stavke legende, poput teksta grupe, podgrupe ili stavke. Izrazi se izračunavaju pri iscrtavanju uz puni kontekst izraza legende, pa mogu koristiti promenljive rasporeda, stavke rasporeda i druge.

Za to još nema posebnog interfejsa, koji stiže u verziji 3.8, ali se izrazi unose standardnim formatom \[% 1 + 2 %\].

Na primer, tekst stavke legende

    My layer (rendered at 1:[% @map_scale %])
    
u izlazu će se prikazati kao

    My layer (rendered at 1:1000)
    
Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Alatke za analizu
### Mogućnost: Hardversko ubrzanje rasterskog kalkulatora
OpenCL ubrzanje sada je podrazumevano dostupno za operacije rasterskog kalkulatora.

Razvoj ove mogućnosti finansirao je Alessandro Pasotti - ItOpen

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: Kalkulator mreže
Slično rasterskom kalkulatoru, kalkulator mreže radi na slojevima mreže. Pored opštih funkcija pruža i funkcije vremenskog agregiranja. Na primer, iz NetCDF-a sa dnevnim temperaturama tokom meseca možete izračunati prosečnu temperaturu celog meseca za svaku ćeliju. Izlaz se može filtrirati vremenskim rasponom ili prostornim obuhvatom.

Razvoj ove mogućnosti finansirao je Lutra Consulting

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Обрада
### Mogućnost: Novi algoritam „Ukloni duplikate po atributu”
Omogućava uklanjanje dupliranih objekata prepoznatih prema vrednostima jednog ili više polja ulaznih objekata. Opciono se svi odbačeni duplikati mogu sačuvati u zaseban izlaz.

![image9](images/entries/ae0544826b7d16479b2e48ba97f1f530c80bbd42.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam za razlaganje HStore-a
Ovaj algoritam pravi kopiju ulaznog sloja i dodaje novo polje za svaki jedinstveni ključ pronađen u polju tipa HStore. Na primer, HStore polje često postoji u OSM skupu podataka kao "other_tags".

![image10](images/entries/304c29f7cc6d26aa823001b67a46744deec3c2dd.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Etienne Trimaille](https://github.com/Gustry)
### Mogućnost: Nametanje pravila desne ruke
Ovaj novi algoritam nameće poligonskim geometrijama pravilo desne ruke, po kome je površina omeđena poligonom desno od granice. Spoljašnji prsten usmeren je u smeru kazaljke na satu, a unutrašnji prstenovi u suprotnom smeru.

![image11](images/entries/16db7b4b5931c9d96eba053701641defc6f52290.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je Nemačka grupa korisnika QGIS-a

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam za izdvajanje binarnog polja
Ovaj novi algoritam omogućava izdvajanje binarnih polja u fajlove.

![image12](images/entries/6715290eac02e216394b3f24045da0b982069c7d.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam za deljenje linija po najvećoj dužini
Ovaj algoritam prima sloj linija, višestrukih linija ili krivih i deli svaki objekat na više delova, tako da nijedan deo ne bude duži od zadate najveće dužine.

Podržava svojstvo najveće dužine definisano podacima i uređivanje na mestu.

![image13](images/entries/13c8c2fedfa76ff8decbc4d7e6d683d01bab1126.png.400x300_q85_crop.webp)

Ovu mogućnost su razvili Nyall Dawson, Nathan Woodrow
### Mogućnost: Novi tip parametra za podešavanje autentifikacije
Dodat je novi tip parametra algoritama obrade QgsProcessingParameterAuthConfig, koji omogućava izbor postojećih podešavanja autentifikacije i pravljenje novih.

Omogućava pravljenje algoritama obrade koji u potpunosti koriste razvijeni QGIS sistem autentifikacije, bez nebezbednih tekstualnih parametara za unos osetljivih pristupnih podataka.

Parametri QgsProcessingParameterAuthConfig izračunavaju se metodom QgsProcessingAlgorithm.parameterAsString(), koja vraća identifikator izabranog podešavanja autentifikacije.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Opcije ponovnog uzorkovanja i formata u algoritmu gdaladdo
Ovu mogućnost razvio je Alex Bruy
### Mogućnost: Algoritam zonalne statistike rastera
Ovaj algoritam izračunava statistiku vrednosti rasterskog sloja, razvrstanu po zonama definisanim drugim rasterskim slojem.

![image14](images/entries/014272dcac2a228f8d8cc7a1587ac9b07865bc1f.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritmi za izdvajanje Z i M vrednosti
Ovi algoritmi omogućavaju pretvaranje z ili m vrednosti geometrija objekata u atribute sloja.

Podrazumevano se izdvaja z/m vrednost prvog temena objekta, a opciono se može izračunati statistika SVIH z/m vrednosti geometrije, poput proseka, minimuma, maksimuma ili zbira z vrednosti.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam geodetskog deljenja linije na antimeridijanu
Ovaj algoritam deli liniju na više geodetskih segmenata kad god pređe antimeridijan, odnosno ±180 stepeni geografske dužine. Takvo deljenje poboljšava vizuelni prikaz linija u nekim projekcijama. Vraćena geometrija uvek je višedelna.

Kad segmenti ulazne geometrije prelaze antimeridijan, dele se na dva segmenta. Geografska širina tačke preloma određuje se pomoću geodetske linije koja spaja tačke sa obe strane segmenta. Pri izračunavanju koristi se trenutni elipsoid projekta.

Ako ulazna geometrija sadrži M ili Z vrednosti, one se linearno interpoliraju za nova temena na antimeridijanu.

Podržava i režim uređivanja na mestu.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Geodetski režim algoritma „Poveži linijama (linije čvorišta)”
Omogućava opciono pravljenje geodetskih linija koje predstavljaju najkraće rastojanje između tačaka na elipsoidu.

U geodetskom režimu napravljene linije mogu se podeliti na antimeridijanu, odnosno ±180 stepeni geografske dužine, radi boljeg iscrtavanja. Može se zadati i rastojanje između temena; manje rastojanje daje gušću i precizniju liniju.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam zapremine rasterske površine
SAGA algoritam zapremine rasterske površine prenet je u izvorni QGIS algoritam. SAGA verzija je ograničeno upotrebljiva u QGIS-u jer se izračunata zapremina nalazi samo u izlazu SAGA terminala, pa se ne može sačuvati u fajl ili ponovo upotrebiti u modelu kao ulaz kasnijeg koraka. Zato je algoritam prenet u izvorni QGIS C++ algoritam. On u potpunosti oponaša SAGA algoritam, ali zapreminu i površinu upisuje u HTML izveštaj ili vektorsku tabelu. Rezultati se takođe daju kao brojčani izlazi algoritma, pogodni za ponovnu upotrebu u modelima.

![image15](images/entries/e0a8089ec0653cf5628636354ec80ef317e68565.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Vraćeno pretvaranje modela u Python skriptu
Mogućnost iz verzija 2.x da se model obrade neposredno pretvori u odgovarajuću Python skriptu vraćena je i prilagođena API-ju obrade 3.x.

![image16](images/entries/42b342e04b54d5e106ba1051b210d83af8712dd8.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Solspec](http://solspec.io)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Opcije aplikacije i projekta
### Mogućnost: Brisanje postavki sa kartice Napredno u opcijama
Ova izmena dodaje novi meni na desni klik za postavke kartice „Napredno” u dijalogu podešavanja, koji omogućava uklanjanje postavke ili grupe postavki.

![image17](images/entries/6b012542ef9ca282ba6f9087758f85d818dd5ec9.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Претраживач
### Mogućnost: Opcije „izvezi u fajl” za rasterske i vektorske slojeve u pregledaču
Omogućava neposredan izvoz ovih fajlova u drugi format, CRS ili slično, bez njihovog prethodnog učitavanja u projekat.

![image18](images/entries/d939594c84d7aa186fe5f18f46ed7ad0c89d8c67.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Nyall Dawson (North Road)](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Sistemska svojstva fajla i fascikle
Sada možete desnim klikom na fajl ili fasciklu u pregledaču izabrati „Svojstva fajla” ili „Svojstva direktorijuma” da otvorite odgovarajući sistemski dijalog. Time se brzo pristupa svojstvima operativnog sistema poput dozvola fajlova i opcija deljenja.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Pregled slojeva i atributa
QGIS 3.6 vraća mogućnost pregleda slojeva i atributa iz stare samostalne aplikacije „pregledač” verzije 2.18. Premeštena je u ugrađeni panel pregledača i dostupna desnim klikom na sloj i izborom „svojstva” ili klikom na dugme „uključi vidžet svojstava” na traci pregledača.

![image19](images/entries/5058aa9a701e417271b0cbf0869669177a7f0fe4.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Istraživanje QGS/QGZ projekata u pregledaču
Prethodne verzije QGIS-a prikazivale su QGS/QGZ projekte u pregledaču i omogućavale njihovo otvaranje kao novog aktivnog projekta. U QGIS 3.6 ova mogućnost je proširena, pa se projekti mogu istraživati neposredno UNUTAR pregledača. Projekti su sada proširive stavke koje prikazuju celu strukturu grupa i slojeva. Svaki sloj zatim se može prevući u trenutni projekat.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Neposredno pravljenje GeoPackage i Shapefile fajlova
Desni klik na direktorijum u panelu pregledača sada prikazuje meni „Novo” sa stavkama za pravljenje novog GeoPackage-a, Shapefile-a ili poddirektorijuma unutar izabranog direktorijuma.

![image20](images/entries/2bc8475b95a8413285b3c88a9a070f02f43cf5b9.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Otvaranje terminala na putanji
Za stavke direktorijuma u panelu pregledača dodata je opcija kontekstnog menija za otvaranje novog terminala u tom direktorijumu.

Na Windows-u novi terminal nasleđuje QGIS okruženje, pa GDAL naredbe i Python skripte koje koriste PyQGIS rade bez dodatnog podešavanja okruženja.

Ljubitelji terminala mogu da se raduju!

![image21](images/entries/623ef55ae3918f72faa7ec796bbac01bf5063464.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Опште
### Mogućnost: Bolja obrada nedostajućih slojeva pri učitavanju projekta
![image22](images/entries/8e3fbce280478d8e88cab7e24b489b783c83fc13.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [A.R.P.A. Piemonte](http://www.arpa.piemonte.it/)

Ovu mogućnost je razvio [Alessandro Pasotti](http://www.itopen.it)
### Mogućnost: Opciona postavka za isključivanje provere verzije
U QGIS INI fajl podešavanja dodata je nova postavka "allowVersionCheck". Ako je true, što je podrazumevano, korisnici mogu uključiti ili isključiti proveru verzije u dijalogu podešavanja QGIS-a. Ako je false, provera verzije se ne izvršava I korisnik NEMA opciju da je uključi u tom dijalogu.

Ova postavka namenjena je poslovnim instalacijama gde se verzijama QGIS-a upravlja centralno.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Radnja prebacivanja za stavke legende vektorskog sloja
![image23](images/entries/f3b822b5591367b7d246fbdd5173763a1633b9ec.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
## Dobavljači podataka
### Mogućnost: Otvaranje informacija o servisu za ArcGIS Feature Server slojeve
ArcGIS Feature Server slojevi imaju novu opciju menija na desni klik u panelu pregledača, koja neposredno otvara veb stranicu informacija o servisu izabranog sloja.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška za binarni BLOB u OGR dobavljačima
Umesto pretvaranja binarnih polja u skraćeni tekst, njihove vrednosti sada se preuzimaju kao izvorni binarni sadržaj. To omogućava dodacima i skriptama rad sa binarnim poljima, poput izdvajanja njihovog sadržaja.

Pored toga, nova binarna polja mogu se praviti za kompatibilne izvore podataka.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška za markere i ispune slikama u ArcGIS Feature Server-u
Pri učitavanju Feature Server sloja sa simbolikom markera ili ispune slikom QGIS automatski pretvara ESRI simbole slike i koristi ih kao podrazumevani stil sloja.

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost su razvili Nyall Dawson, Mathieu Pellerin
### Mogućnost: Podrška za oznake ArcGIS Feature Server-a
Kada Feature Server sloj ima označavanje definisano na serveru, te postavke se automatski koriste pri učitavanju sloja u QGIS.

Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Logička i binarna polja za memorijske slojeve
Memorijski, odnosno privremeni radni slojevi sada mogu koristiti binarna i logička polja (true/false).

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: JSON podrška za GeoPackage
JSON podrška omogućava čuvanje strukturiranih podataka u jednom polju GeoPackage fajla.

Podaci sačuvani kao JSON mogu se prikazivati i uređivati u
- vidžetima ValueRelation sa uključenim višestrukim izborom
- vidžetima KeyValue
- vidžetima liste
- ili [QML vidžetu, koji takođe podržava vizuelizaciju JSON podataka](https://www.opengis.ch/2018/11/13/visualize-postgres-json-data-in-qml-widgets/)

Razvoj ove mogućnosti finansirao je [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Ovu mogućnost je razvio David Signer (OPENGIS.ch)
### Mogućnost: Postgres dobavljač — čuvanje izbora primarnog ključa
Pri učitavanju pogleda sa PostgreSQL kartice upravljača izvorima podataka mogu se izabrati njegove kolone ključa. Podrazumevano se koristi prva kolona, što može biti pogrešno. Ova izmena čuva izbor u postavkama kako ga ne biste ponavljali pri sledećim učitavanjima. Sačuvani izbor koristi se i pri dodavanju iz pregledača.

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: Podrška za jedinstvene vrednosti više polja u ArcGIS Feature Server-u
QGIS sada može prikazati Feature Server sloj sa iscrtavačem jedinstvenih vrednosti više polja.

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
## QGIS Server
### Mogućnost: Zadavanje ATLAS_PK u zahtevu GetPrint radi štampanja listova atlasa
Novi GetPrint parametar prihvata primarne ključeve za koje treba odštampati listove atlasa, razdvojene zarezima,

Takav zahtev izgleda ovako:

    https://yourserver.name/path/to/qgisproject?SERVICE=WMS&REQUEST=GetPrint
    &TEMPLATE=A4&FORMAT=pdf&ATLAS_PK=1,3,7
    
Za ATLAS_PK može se zadati i zvezdica (\*) radi traženja svih objekata atlasa. Da bi se server zaštitio od zahteva za previše objekata, može se ograničiti najveći broj objekata traženih odjednom (pogledajte priloženi snimak ekrana).

Pošto klijenti možda ne znaju koji šablon ima atlas i koji atributi predstavljaju primarni ključ pokrivnog sloja, ova mogućnost dodaje te informacije i odgovoru GetProjectSettings WMS servisa.

![image24](images/entries/6a4648e447531099dfd8d5e113c2a79c8420df06.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Ovu mogućnost razvio je Marco Hugentobler
### Mogućnost: Podešavanje matrica WMTS pločica
U QGIS Server 3.4 dodat je WMTS API u kome se matrice pločica izračunavaju, osim za EPSG:3857 i EPSG:4326.

Ova izmena omogućava izbor matrica pločica za projekat i podešavanje gornjeg levog ugla i poslednjeg nivoa matrice. Za EPSG:3857 i EPSG:4326 korisnik može izabrati samo poslednji nivo matrica pločica.

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio 3liz
### Mogućnost: JSON format za WMS zahtev GetFeatureInfo
Zahvaljujući ovoj mogućnosti parametar FORMAT za GetFeatureInfo WMS servisa može imati vrednosti 'application/json' ili 'application/geo+json'. U tom slučaju dokument koji server vraća izgleda približno ovako:

    {"type": "FeatureCollection",
        "features":[
        {
           "type":"Feature",
           "id":"testlayer",
           "geometry":
           {"type": "Point", "coordinates": [913204.9128, 5606011.4565]},
           "properties":{
               "id":3,
               "name":"three",
               "utf8nameè":"three"
           }
        }]
    }
    
Razvoj ove mogućnosti finansirao je [Veolia](https://www.veolia.com)

Ovu mogućnost razvio je [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Додаци
### Mogućnost: DB Manager — dugmad za učitavanje i čuvanje spoljnog SQL fajla
Nova dugmad omogućavaju učitavanje upita iz spoljnog SQL fajla i njegovo čuvanje u njega.

![image25](images/entries/7d8fbe3054bd3d8b311d26d9343a20041f3fb809.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Mogućnosti programiranja
### Mogućnost: Nova klasa QgsExifTools
Sadrži alatke za preuzimanje i postavljanje geografske oznake slike.

Pre ove klase rad sa geografskim oznakama bio je veoma nepraktičan i oslanjao se na raščlanjivanje izlaza alatki komandne linije ili nestandardne Python biblioteke koje nisu svuda dostupne. Njihovo instaliranje i ispravno podešavanje često je veoma teško korisnicima određenih platformi.

Ova klasa pruža stabilne metode za preuzimanje i postavljanje geografskih oznaka, koje su svuda dostupne i bezbedne za korišćenje u dodacima i skriptama.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Iteriranje kroz delove QgsGeometry
Ovaj novi PyQGIS API olakšava iteriranje kroz sve delove geometrije, bez obzira na njen tip. Na primer:

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
      print(part.asWkt())
    
    geometry = QgsGeometry.fromWkt( 'LineString( 0 0, 10 10 )' )
    for part in geometry.parts():
      print(part.asWkt())
    
Dostupna su dva iteratora. QgsGeometry.parts() daje iterator koji nije konstantan i omogućava menjanje delova na mestu:

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
       part.transform(ct)
    
Pozivanje .const_parts() daje konstantan iterator koji ne može uređivati delove, ali izbegava moguće skupo odvajanje i kloniranje QgsGeometry

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.const_parts():
       print(part.x())
    
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Poboljšan QgsLineString PyQGIS API
QgsLineString API dobio je nekoliko korisnih dodataka:
- len(QgsCurve) vraća broj tačaka krive
- IndexError se podiže pri pozivanju pointN, xAt, yAt, zAt, mAt, setXAt, setYAt, setMAt i setZAt sa nevažećim indeksima temena
- Dodat pristupnik \[\] za preuzimanje određenih temena, npr. ls\[0\] vraća QgsPoint(\...)
- Dodat postavljač \[\] za zadavanje određenih postojećih temena, npr. ls\[1\] = QgsPoint(1,2)
- Dodata podrška za del radi uklanjanja temena, npr. del ls\[1\] uklanja drugo teme

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Poboljšanja PyQGIS API-ja za kolekcije geometrija
PyQGIS API za rad sa kolekcijama geometrija je poboljšan:
- Pozivanje removeGeometry sa nevažećim indeksom sada podiže IndexError
- Pozivanje collection\[0\] vraća prvu geometriju kolekcije, collection\[1\] drugu i tako dalje. Negativni indeksi broje od kraja kolekcije, pa collection\[-1\] vraća poslednju geometriju.
- Geometrije se mogu brisati pozivanjem `del collection[1]`, koje briše drugu geometriju kolekcije. Podržani su i negativni indeksi za brojanje od kraja kolekcije.

Pored toga, sada se lako može iterirati kroz geometrije kolekcije, što omogućava ovakav kod:

    gc = QgsGeometryCollection()
    gc.fromWkt('GeometryCollection( Point(1 2), Point(11 12), LineString(33 34, 44 45))')
    for part in gc:
      print(part.asWkt())
    
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Lakše pravljenje algoritama obrade pomoću dekoratora \@alg
Sledeće omogućava definisanje skripti obrade bez implementacije prilagođene klase:

from qgis.processing import alg

| \@alg(name=\"test2\", label=\"test 2\", group=\"test\", groupid=\"test\") | \@alg.input(type=alg.STRING, name=\"IN1\", label=\"In string\") | \@alg.input(type=str, name=\"IN2\", label=\"In string 1\", optional=True) | \@alg.input(type=str, name=\"IN3\", label=\"In string 2\") | \@alg.input(type=alg.SINK, name=\"SINK\", label=\"Sink it!\") | \@alg.output(type=str, name=\"OUT\", label=\"WAT\") | \@alg.output(type=alg.MAPLAYER, name=\"OUT2\", label=\"WAT\") | \@alg.output(type=alg.VECTOR_LAYER, name=\"VECTOR_LAYER\", label=\"WAT\") | def testalg(instance, parms, context, feedback, inputs): | \"\"\" | This is a test function that does stuff | \"\"\" | feedback.pushInfo(\"We got these inputs!!\") | feedback.pushInfo(inputs\[\'IN1\'\]) | feedback.pushInfo(inputs\[\'IN2\'\]) | feedback.pushInfo(inputs\[\'IN3\'\]) | return { | \"OUT2\": \"wat\" | }

Ovu mogućnost je razvio Nathan Woodrow
### Mogućnost: Blokirajući (neasinhroni) mrežni zahtevi
Dodat je novi PyQGIS API za BEZBEDNE blokirajuće zahteve. Bezbedan je za niti i potpuno podržava QGIS proksi i postavke autentifikacije.

    reply = QgsNetworkAccessManager.blockingGet(...)
    reply = QgsNetworkAccessManager.blockingPut(...)
    
Ovaj API treba koristiti kad god je potreban blokirajući mrežni zahtev. Za razliku od implementacija zasnovanih na QApplication::processEvents() ili pravljenju QEventLoop, ova klasa je potpuno bezbedna za niti i može se koristiti u glavnoj niti ili pozadinskim nitima bez problema.

Klasa automatski obrađuje preusmeravanja.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prilagođene provere ispravnosti pri izvozu rasporeda
Pogledajte <https://north-road.com/2019/01/14/on-custom-layout-checks-in-qgis-3-6-and-how-they-can-do-your-work-for-you/>

Razvoj ove mogućnosti finansirao je [SMEC/SJ](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: API za izračunavanje geodetskih linija
U QgsDistanceArea dodat je novi PyQGIS API za izračunavanje geodetskih linija, odnosno najkraćeg rastojanja na elipsoidu, koji koristi razvijenu biblioteku geographiclib za geodetske proračune.
- QgsDistanceArea.geodesicLine: izračunava geodetsku liniju između dve tačke
- QgsDistanceArea.latitudeGeodesicCrossesAntimeridian izračunava geografsku širinu na kojoj geodetska linija između dve tačke prelazi antimeridijan
- QgsDistanceArea.splitGeometryAtAntimeridian: deli liniju ili višestruku liniju na antimeridijanu, koristeći geodetske linije za izračunavanje tačne tačke deljenja

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Nova klasa QgsQuadrilateral
QgsRectangle ne podržava orijentaciju ili Z, jer je njegova uloga da predstavlja obuhvat. Napravljena je nova klasa QgsQuadrilateral za upravljanje poligonima sa četiri temena. Za sada podržava samo pravougaonike, a kasnije se mogu dodati i drugi oblici.

Ova prerada pojednostavljuje alatke karte i omogućava korišćenje klase QgsQuadrilateral u drugim alatkama.

Pored toga, omogućava bolji rad sa Z vrednostima pravougaonika napravljenih iz tri tačke. Ranije se koristila prva Z vrednost, dok sada tačke imaju sopstvene Z vrednosti, a četvrta se projektuje na ravan.

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## 3D mogućnosti
### Mogućnost: Senčenje terena
Dodate su nove opcije izbora načina iscrtavanja terena: - bez senčenja, boju terena određuje samo tekstura karte - sa senčenjem, boja se određuje Fongovim modelom senčenja, uzimajući u obzir teksturu karte, normalni vektor terena, svetla scene i ambijentalne i spekularne boje i sjaj materijala terena

Opciono se teren može senčiti pomoću unapred zadate teme karte.

Ovu mogućnost je razvio Martin Dobias (Lutra Consulting)
### Mogućnost: Podešavanje svetala u 3D scenama karte
Dodat je odeljak za definisanje tačkastih svetala u 3D scenama. Podržano je najviše 8 svetala, što je ograničenje implementacije materijala. Za svako svetlo mogu se zadati položaj, intenzitet, boja i slabljenje.

Ovu mogućnost je razvio Martin Dobias (Lutra Consulting)
### Mogućnost: 3D iscrtavač zasnovan na pravilima
![image26](images/entries/0825fbe986d774f7f2d5a0bdfdbc2487453ef49c.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je QGIS zajednica

Ovu mogućnost je razvio [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Mogućnost: Podrška za površine sloja mreže u 3D
Ova mogućnost omogućava korišćenje sloja mreže u 3D sceni,

![image27](images/entries/82a388b33e8fb96df43fb32b9bc5ef013be0459c.jpg.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Lutra Consulting

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server: WFS problem pri korišćenju parametra EXP_FILTER | [#20927](https://issues.qgis.org/issues/20927) | [PR #8924](https://github.com/qgis/QGIS/pull/8924) | Готово |
| Prazan odgovor GetFeatureInfo za tabelu podređene relacije u QGIS Server-u 3 | [#20801](https://issues.qgis.org/issues/20801) | Nije moguće ponoviti problem u verziji 3.5 |  |
| QGIS Server WFS DescribeFeatureType ne prati parametar TYPENAME | [#20198](https://issues.qgis.org/issues/20198) | [PR #8948](https://github.com/qgis/QGIS/pull/8948) | Готово |
| QGIS Server 3.4 ne može da poništi brojčano polje pomoću WFS Update | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Готово |
| WFS dobavljač prikazuje brojčana NULL polja kao 0 umesto NULL | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Готово |
| OWS naslov projekta u svojstvima projekta ne može se ostaviti prazan | neprijavljeno | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Готово |
| Veza vrednosti obrasca zasnovana na WFS sloju | [#21077](https://issues.qgis.org/issues/21077) | [PR #8970](https://github.com/qgis/QGIS/pull/8970) | Готово |
| Položaji dugmadi u dijalogu upravljača stilovima baze | [#21068](https://issues.qgis.org/issues/21068) | [PR #8971](https://github.com/qgis/QGIS/pull/8971) | Готово |
| Rasterski kalkulator obrade ne radi sa rasterom ekspozicije | [#21011](https://issues.qgis.org/issues/21011) | Nije moguće ponoviti problem u verziji 3.5 |  |
| Greška otvaranja mrežne KML stranice: server ne podržava preuzimanje opsega! | [#21091](https://issues.qgis.org/issues/21091) | [PR #8985](https://github.com/qgis/QGIS/pull/8985) | Готово |
| Nije moguće dodati virtuelno polje ili ažurirati postojeće polje WFS sloja kalkulatorom polja | [#21086](https://issues.qgis.org/issues/21086) | [PR #8990](https://github.com/qgis/QGIS/pull/8990) | Готово |
| Otvaranje shapefile fajlova u ZIP-u daje neispravan izvor podataka | [#21097](https://issues.qgis.org/issues/21097) | Nije moguće ponoviti problem u verziji 3.5 |  |
| SpatiaLite: uređivanje tabele u DB Manager-u ne radi na grani master. Greška: nema takve tabele: pg_description | [#21151](https://issues.qgis.org/issues/21151) | [PR #9086](https://github.com/qgis/QGIS/pull/9086) | Није доступно |
| Sloj razgraničenog teksta čuva apsolutnu putanju kada projekat koristi relativne putanje | [#21150](https://issues.qgis.org/issues/21150) | [PR #9099](https://github.com/qgis/QGIS/pull/9099) | Готово |
| Kalkulator polja ne učitava vrednosti za GPKG sa razmacima ili crticama u imenima polja | [#21100](https://issues.qgis.org/issues/21100) | [PR #9071](https://github.com/qgis/QGIS/pull/9071) | Готово |
| Nije moguće otvoriti obrazac objekta kada je primarni ključ SpatiaLite sloja tekstualnog tipa | [#21176](https://issues.qgis.org/issues/21176) | [PR \#](https://issues.qgis.org/projects/qgis/repository/revisions/7f61dc495491752fd26c7f3bad56adc1f8950e3f) | Ne (odloženo) |
| Preimenovanje GeoPackage sloja u DB Manager-u ne ažurira f_table_name u tabeli layer_styles ni okidače | [#21227](https://issues.qgis.org/issues/21227) | [PR #9164](https://github.com/qgis/QGIS/pull/9164) | Nije moguće jer zavisi od nove mogućnosti preimenovanja uvedene u pregledaču |
| Svojstva sloja > Učitaj stil > Iz baze > „Drugi stilovi...” > Kolona Opis sadrži tekst imena umesto opisa (GeoPackage sloj) | [#21254](https://issues.qgis.org/issues/21254) | [PR #9170](https://github.com/qgis/QGIS/pull/9170) | Готово |
| Komentari u SQL upitu u DB Manager-u narušavaju upit | [#21271](https://issues.qgis.org/issues/21271) | [PR #9180](https://github.com/qgis/QGIS/pull/9180) | Није доступно |
| Greška sa više stavki Else u stilu zasnovanom na pravilima | [#21281](https://issues.qgis.org/issues/21281) | [PR #9181](https://github.com/qgis/QGIS/pull/9181) | Готово |
| GetFeatureInfo ne šalje geometriju kada je podešena u projektu | [#21172](https://issues.qgis.org/issues/21172) | Nije moguće ponoviti problem u verziji 3.5 | Није доступно |
| Provera geometrije se ruši | [#21259](https://issues.qgis.org/issues/21259) | [PR #9191](https://github.com/qgis/QGIS/pull/9191) | Готово |
| QGIS se ruši kada createInstance() koristi pogrešan konstruktor u potklasi QgsProcessingAlgorithm | [#21270](https://issues.qgis.org/issues/21270) | [PR #9193](https://github.com/qgis/QGIS/pull/9193) | Готово |
| Nalepljivanje objekata je veoma sporo | [#21305](https://issues.qgis.org/issues/21305) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Ne (odloženo) |
| Obrasci atributa više ne prikazuju poruke ograničenja | [#21266](https://issues.qgis.org/issues/21266) | Zatvoreno kao nevažeće posle više testova i razgovora sa Giovanni-jem Manghi-jem | Није доступно |
| OGR dobavljač vraća prazan skup za GPKG uniqueValues(0) | [#21311](https://issues.qgis.org/issues/21311) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Ne (odloženo) |
| „Podrazumevana vrednost” ne primenjuje se pri nalepljivanju objekata | [#21304](https://issues.qgis.org/issues/21304) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Ne (odloženo) |
| PostGIS se primetno usporava pri otvaranju tabele atributa sa mnogo kolona | [#21303](https://issues.qgis.org/issues/21303) | [PR #9219](https://github.com/qgis/QGIS/pull/9219) | Ne (odloženo) |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.itopen.it/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| GDAL buildvrt nema važan parametar | [#20586](https://issues.qgis.org/issues/20586) | [PR #8927](https://github.com/qgis/QGIS/pull/8927) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| gdal:warpreproject nema stari parametar 'extra' | [#20721](https://issues.qgis.org/issues/20721) | [PR #8930](https://github.com/qgis/QGIS/pull/8930) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| Tačke unutar poligona | [#20798](https://issues.qgis.org/issues/20798) | Nije moguće ponoviti problem u verziji 3.5 |  |
| IDW interpolacija na CSV tačkastom sloju ne radi | [#20490](https://issues.qgis.org/issues/20490) | [PR #8942](https://github.com/qgis/QGIS/pull/8942) | [PR #8947](https://github.com/qgis/QGIS/pull/8947) |
| \[Obrada\] Algoritam kalkulatora polja ne koristi izabrani sloj kao podrazumevani ulaz | [#19686](https://issues.qgis.org/issues/19686) | [PR #8945](https://github.com/qgis/QGIS/pull/8945) | [PR #8949](https://github.com/qgis/QGIS/pull/8949) |
| v.surf.rst NE RADI U QGIS 3.2.0 BONN | [#19472](https://issues.qgis.org/issues/19472) | [PR #8959](https://github.com/qgis/QGIS/pull/8959) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/c2465fc4a66425c296ffedb491d220a3db8ba453) |
| SVM klasifikacija, SupportVectorMachineClassification(OpenCV) — vektorsko polje | [#20796](https://issues.qgis.org/issues/20796) | [PR #8960](https://github.com/qgis/QGIS/pull/8960) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/e0a8de477b04a6aa355d934c25ba37257bc63584) |
| GDAL/OGR algoritam objedinjavanja ne radi ispravno sa tačkastim i višetačkastim slojevima | [#20025](https://issues.qgis.org/issues/20025) | [PR #8972](https://github.com/qgis/QGIS/pull/8972) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Alatka za pravljenje virtuelnog vektora: napravljeni fajl ne učitava se ispravno | [#14374](https://issues.qgis.org/issues/14374) | Nije moguće ponoviti problem u verziji 3.5 |  |
| Algoritam „Pretvori kartu u raster” ne izvozi providnu pozadinu uprkos uključenoj opciji | [#19866](https://issues.qgis.org/issues/19866) | [PR #8965](https://github.com/qgis/QGIS/pull/8965) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| \[Interfejs\] Isključivanje alatki uređivanja kada nema izabranog/dostupnog sloja niti je izabrani sloj u režimu uređivanja | [#18141](https://issues.qgis.org/issues/18141) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| „Dodaj pravougaonik iz tri tačke” uključen je u novom projektu | [#20333](https://issues.qgis.org/issues/20333) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| Algoritam obrade v.buffer ne uspeva pri korišćenju opcije „Ime kolone za rastojanja bafera”. | [#19377](https://issues.qgis.org/issues/19377) | [PR #8973](https://github.com/qgis/QGIS/pull/8973) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Problem sa URL adresama koje treba izuzeti iz mrežnih postavki | [#20933](https://issues.qgis.org/issues/20933) | [PR #8995](https://github.com/qgis/QGIS/pull/8995) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Odsečene decimale veličine piksela rasterskog skupa podataka | [#21023](https://issues.qgis.org/issues/21023) | [PR #8996](https://github.com/qgis/QGIS/pull/8996) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Svojstva ugrađenog stila i oznaka sloja mogu se menjati u panelu stilizovanja sloja | [#16339](https://issues.qgis.org/issues/16339) | [PR #9006](https://github.com/qgis/QGIS/pull/9006) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Obrada: pojedine alatke ne uvažavaju podrazumevanu ekstenziju izlaznog vektorskog sloja | [#20557](https://issues.qgis.org/issues/20557) | [PR #8997](https://github.com/qgis/QGIS/pull/8997) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Nije moguće zaustaviti izvršavanje GDAL algoritma | [#20441](https://issues.qgis.org/issues/20441) | [PR #9026](https://github.com/qgis/QGIS/pull/9026) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Dodavanje opcije za izvoz objekata bez kategorija u GRASS algoritmima obrade | neprijavljeno | [PR #9003](https://github.com/qgis/QGIS/pull/9003) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Obrada: alatke v.net (GRASS) vraćaju prazne izlaze | [#19904](https://issues.qgis.org/issues/19904) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| HTML izlaz redosleda v.net.salesman | [#21142](https://issues.qgis.org/issues/21142) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Algoritmi v.net.report i v.net.nreport nisu uspeli | neprijavljeno | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Nije moguće dodati WCS — neispravan WCS zahtev | [#21045](https://issues.qgis.org/issues/21045) | [PR #9005](https://github.com/qgis/QGIS/pull/9005) | [PR #9098](https://github.com/qgis/QGIS/pull/9098) |
| Zahtevi GeoNode API-ja zahtevaju pouzdanije raščlanjivanje sporedne verzije | [#21093](https://issues.qgis.org/issues/21093) | [PR #9117](https://github.com/qgis/QGIS/pull/9117) | [PR #9141](https://github.com/qgis/QGIS/pull/9141) |
| Polja za potvrdu i postavljanje zastavica u Python-u na Ubuntu-u | [#20910](https://issues.qgis.org/issues/20910) | Nije moguće ponoviti problem u verziji 3.5 |  |
| SAGA OpenCV i alatke obrade | [#19540](https://issues.qgis.org/issues/19540) | Nije moguće ponoviti problem u verziji 3.5 |  |
| Greška pri kopiranju zapisa između tabela | [#21154](https://issues.qgis.org/issues/21154) | [PR #9065](https://github.com/qgis/QGIS/pull/9065) | [PR #9185](https://github.com/qgis/QGIS/pull/9185) |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Ispravke grešaka koje je uradio Jürgen Fischer
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Tabela atributa ne dozvoljava unos slova 'N' | [#21019](https://issues.qgis.org/issues/21019) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/99904f1f5e7b86a92f3ff50132fd89750fe858e7) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3d4c6c4e3f3f270d46a419787eb20bd02f8e16d3) |
| Uređivanje Oracle Spatial pogleda u QGIS-u | [#20109](https://issues.qgis.org/issues/20109) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/855b3b4e26377647de5c5f9d38485f9f00bc9257) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/1b6329c3c03a07e46d9b1c53ccd7bc3b42b3b247) |
| Nedostaje CP949 (korejsko) kodiranje u meniju izvoza projekta u DXF | [#20838](https://issues.qgis.org/issues/20838) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/4e74c8b5480ac28aabc3c0b3eba2609d1a762e8a) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/c7a6b773f2a557b4f2082d0ef114edcd043def74) |
| WEBP podrška za GeoPackage raster | [#21083](https://issues.qgis.org/issues/21083) |  |  |
| GRASS algoritmi ne rade iz alatki obrade (problem fascikle grass-7.7.svn) | [#21114](https://issues.qgis.org/issues/21114) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/febbc4f0b9e6f1e1c74c18bcb117148d6587ff87) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3221b1c83fc00d4f292b2b767a27e4bfcef0f88b) |
| Ispravka pomoći funkcije substr | [#21192](https://issues.qgis.org/issues/21192) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/2bed7ab0018696dba76d2c8053d22633a271486e) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/eb8e36c27dad5413936218893393031e7d0a9915) |
| \[OSGeo4W\] Uvođenje sa spatialindex 1.9 | ispravka u spatialindex | [Neposredna izmena](https://github.com/qgis/QGIS/commit/29d44964529defd0aac94c89e747eee095a89f3a) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/af723c4942427fdce5b935560abd242c5c90ef0a) |
| osgeo4w: ispravka b6293f23c8c | [#21210](https://issues.qgis.org/issues/21210) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/eea4eda6a35f1a06f84f198249b51b169144c46f) |  |
| Proširivanje ZipItem u prvom planu | [#21268](https://issues.qgis.org/issues/21268) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/407adc761ebe224a2d72df65551cdcf2addf1735) |  |
| Uvoz DWG-a: hvatanje pogrešnog tumačenja splajna | [#20392](https://issues.qgis.org/issues/20392) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3aa2d9ff9bc673a6c11456524bb7bfb6532556a7) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Uvoz DWG-a: podrška za DXF kodiranje | [#15999](https://issues.qgis.org/issues/15999) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/e1562a7f1339952be186e924bf96241ce2d826bd) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Uvoz DWG-a: obezbeđivanje kontinuiteta polilinije i šrafure/prstena | [#21330](https://issues.qgis.org/issues/21330) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/b8c727f1d293b64d80c6d1cf29107e0477af3d42) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Uvoz DWG/DXF-a: ispravka obrade ugla i poravnanja (m)tekstova | [#21330](https://issues.qgis.org/issues/21330) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/92e7faab665d1853191227c8aeb6c13a04c43537) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Uvoz DWG-a: ispravka izuzetka | [#21177](https://issues.qgis.org/issues/21177) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/355deb5905861f263ae7bb03d2bc6fcea4ce5096) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Uvoz DWG-a: podrška za ugnežđene blokove | [#20392](https://issues.qgis.org/issues/20392) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/d84c34e0b0ca3586543604a600f939c9024ca99a) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Uvoz DWG-a: obrada pogrešnog tumačenja šrafure | [#20392](https://issues.qgis.org/issues/20392) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/fd15c3e5b6253c2898dd23dd561121ac1874396c) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| Izvoz DXF-a: ispravka skaliranja SVG-a | nije na Redmine-u | [Neposredna izmena](https://github.com/qgis/QGIS/commit/4b55dbef0b60349c74e40d9fd0109f33bca19510) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/23c01de492546e119d5c1c98f97694f470dbd817) |
| Izvoz DXF-a: ispravka izlaza zatvorenih 3D polilinija | [#20242](https://issues.qgis.org/issues/20242) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/56ec47328b9e24951b51c00144221c95f88c6c83) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/db823175cf5c89bc066621e34a8d922c2f80eb87) |
| Izvoz DXF-a: ne označavati nevidljive objekte | [#19604](https://issues.qgis.org/issues/19604) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/c389fad1ad0396cf9914dedc8d2e9a9c303cd8f8) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/87c9e18e5677d0d6e2c43d7ecb36afab84ff31fb) |
| Podrška za širinu polilinije i opštu širinu linije | [#21330](https://issues.qgis.org/issues/21330) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/6bf2d9d4500977c65630add31bb2246f063e20e8) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/c10969e562eda37c0cb78d3ec6db4c1cd68b1106) |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Jürgen Fischer](https://www.norbit.de/)
### Mogućnost: Ispravke grešaka koje je uradio Peter Petrik
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Pad pri dodavanju postojećeg polja vektorskom sloju | [#18954](https://issues.qgis.org/issues/18954) | [PR #8982](https://github.com/qgis/QGIS/pull/8982) | [PR #9042](https://github.com/qgis/QGIS/pull/9042) |
| Trake boja u biraču boja iscrtavaju se sa isprepletanim prugama \[MAC\] | [#15984](https://issues.qgis.org/issues/15984) | [PR #9009](https://github.com/qgis/QGIS/pull/9009) | [PR #9020](https://github.com/qgis/QGIS/pull/9020) |
| Nije moguće preimenovati stil sloja iz panela stilizovanja | [#17652](https://issues.qgis.org/issues/17652) | [PR #9021](https://github.com/qgis/QGIS/pull/9021) | [PR #9041](https://github.com/qgis/QGIS/pull/9041) |
| ODS tabele ne učitavaju se ispravno u QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | izvorni projekat: <https://github.com/OSGeo/gdal/issues/1243> |  |
| QGIS 3.4.2 se ruši na QgsApplication.initQgis() na Mac-u | [#20712](https://issues.qgis.org/issues/20712) | Nije moguće ponoviti problem u verziji 3.5 |  |
| QGIS se zamrzava na macOS 10.14 pri pokretanju preko Launch Services, ali radi pri pokretanju iz terminala | [#20381](https://issues.qgis.org/issues/20381) | Izaziva Qt 5.11 korišćen u zvaničnom macOS paketu. Pakete treba ponovo napraviti sa Qt 5.12 |  |
| 32-bitni decimalni GeoTIFF prikazuje se crno. Radio je u 2.18 i 3.0, ali ne radi u 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [PR #9035](https://github.com/qgis/QGIS/pull/9035) | [PR #9056](https://github.com/qgis/QGIS/pull/9056) |
| Python greška pri pokretanju GRASS 7.6 alatki obrade na macOS-u | [#21269](https://issues.qgis.org/issues/21269) | Problem zvaničnog macOS paketa; zaobilazno rešenje/ispravka predložena je u komentaru |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Ponovljiv pad QGis 3.4 u stanju mirovanja | [#20581](https://issues.qgis.org/issues/20581) | [PR #8988](https://github.com/qgis/QGIS/pull/8988) and [PR #9019](https://github.com/qgis/QGIS/pull/9019) | [PR #9027](https://github.com/qgis/QGIS/pull/9027) and [direct commit](https://github.com/qgis/QGIS/commit/9ea7f1efa44c47d4070a1623b18059014e658017) |
| Pad pri processing\....qgis:snapgeometries | [#18497](https://issues.qgis.org/issues/18497) | [PR #8966](https://github.com/qgis/QGIS/pull/8966) | [PR #9010](https://github.com/qgis/QGIS/pull/9010) |
| QgsExternalResourceWidgetWrapper se ruši | [#20140](https://issues.qgis.org/issues/20140) | Дупликат |  |
| Pad pri uređivanju vektora sa CRS-om 4326 koji se reprojektuje u CRS 3857 | [#19579](https://issues.qgis.org/issues/19579) | [predložena libspatialindex izmena](https://github.com/libspatialindex/libspatialindex/pull/126) |  |
| Dodavanje novih objekata u PostGIS ne uspeva uz iskačući prozor atributa | [#20523](https://issues.qgis.org/issues/20523) | Kod mene radi |  |
| Nije moguće ukloniti ograničenje polja nakon čuvanja | [#20516](https://issues.qgis.org/issues/20516) | [PR #9032](https://github.com/qgis/QGIS/pull/9032) | [PR #9229](https://github.com/qgis/QGIS/pull/9229) |
| QGIS 3.5 ne učitava i ne čuva višedimenzionalne nizove iz PostGIS slojeva ispravno | [#20872](https://issues.qgis.org/issues/20872) | [PR #9048](https://github.com/qgis/QGIS/pull/9048) | Treba uraditi |
| Problem osvežavanja tabele atributa pri brisanju objekata iz shapefile-a | [#18421](https://issues.qgis.org/issues/18421) | [PR #9152](https://github.com/qgis/QGIS/pull/9152) | [PR #9214](https://github.com/qgis/QGIS/pull/9214) |
| Problem featureid za QgsVectorLayer iz SpatiaLite-a | [#20633](https://issues.qgis.org/issues/20633) | Radi u granama 3.5 i 3.4, ali ne u 3.4.4 |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Objašnjenje prijanjanja ne radi kada je aktivna alatka napredne digitalizacije | [#18441](https://issues.qgis.org/issues/18441) | Nije moguće ponoviti problem u verziji 3.5 |  |
| Uklanjanje starih postavki markera temena | [#17366](https://issues.qgis.org/issues/17366) | Radi kako je predviđeno |  |
| Opcije prijanjanja u metrima zaokružuju se na cele brojeve | [#20829](https://issues.qgis.org/issues/20829) | [PR #9168](https://github.com/qgis/QGIS/pull/9168) |  |
| Dodavanje mogućnosti vraćanja SHP-a ako OGR nije kompajliran sa GPKG podrškom | neprijavljeno | [PR #9037](https://github.com/qgis/QGIS/pull/9037) |  |
| Ispravka qgsRound za negativne brojeve | [#20861](https://issues.qgis.org/issues/20861) | [PR #9030](https://github.com/qgis/QGIS/pull/9030) and [PR #9025](https://github.com/qgis/QGIS/pull/9025) |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Victor Olaya
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Algoritam pravljenja mreže: problem referentne tačke pri izračunavanju Y koordinata | [#20966](https://issues.qgis.org/issues/20966) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/e3516ab1b46137db36f3b7dbf4e4f2ee2df1eb70) |  |
| Greška u modelaru obrade | [#20609](https://issues.qgis.org/issues/20609) | Više nije problem. Nije moguće ponoviti. Izvorni prijavilac je zatvorio prijavu |  |
| Ne dozvoljavati ulazni fajl za tabele ili vektorske slojeve ako postoje zavisna polja | [#21055](https://issues.qgis.org/issues/21055) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/6eaa511eed775ce36328a3e1465c32dfb82507aa) |  |
| Isključivanje ili uklanjanje dodatka izaziva Python grešku pri pokušaju uređivanja modela obrade | [#19607](https://issues.qgis.org/issues/19607) | [PR #8957](https://github.com/qgis/QGIS/pull/8957) |  |
| Birač PostGIS baze za izlaze ne uspeva da izlista šeme izabrane baze | [#21099](https://issues.qgis.org/issues/21099) | [PR #9004](https://github.com/qgis/QGIS/pull/9004) |  |
| Regresija: izlazima modela obrade ne dodeljuju se zadati stilovi | [#20573](https://issues.qgis.org/issues/20573) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/eb47288fac06692748c7017f6f125a1fc66e9561) |  |
| QGIS3: SagaUtils.py ne uspeva kada naredba sadrži nelatinične znakove | [#18617](https://issues.qgis.org/issues/18617) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[Obrada\] Pogrešno upravljanje lokalnim postavkama u putanji izlaznog rezultata | [#19351](https://issues.qgis.org/issues/19351) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[Obrada\] SAGA algoritmi ne mogu dati izlaz koji nije SHP | [#21089](https://issues.qgis.org/issues/21089) | [PR #9002](https://github.com/qgis/QGIS/pull/9002) |  |
| Birač obuhvata prikazuje slojeve bez prostorne komponente, odnosno tabele bez geometrije | [#21129](https://issues.qgis.org/issues/21129) | [PR #9034](https://github.com/qgis/QGIS/pull/9034) (updated by Nyall in [PR #9038](https://github.com/qgis/QGIS/pull/9038)) |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost razvio je Victor Olaya
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| 32-bitni decimalni GeoTIFF prikazuje se crno. Radio je u 2.18 i 3.0, ali ne radi u 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [Izmena GDAL master-a](https://github.com/OSGeo/gdal/commit/e261b7ff4fa15e762f7f3a73ff3dbc965181d991) i [Izmena GDAL 2.4](https://github.com/OSGeo/gdal/commit/0a3d241f96e83b86073efc86b51376c7cd5f6e4f) | - |
| ODS tabele ne učitavaju se ispravno u QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | [Izmena GDAL master-a](https://github.com/OSGeo/gdal/commit/ee6278f8dd1be7064db87be87fe31fa8943730ec) i [Izmena GDAL 2.4](https://github.com/OSGeo/gdal/commit/4e84cd44868e3b91def41057b7adf28767b4c273) | - |
| Atributi u tabeli atributa ne odgovaraju atributima rezultata identifikacije i oznaka WFS sloja | [#20865](https://issues.qgis.org/issues/20865) | [PR #9105](https://github.com/qgis/QGIS/pull/9105) | [PR #9113](https://github.com/qgis/QGIS/pull/9113) |
| Greška pri učitavanju KML-a | [#20173](https://issues.qgis.org/issues/20173) | [Izmena GDAL master-a](https://github.com/OSGeo/gdal/commit/467b088edd18f90744bccac9ff6d83a6a5d92d93) i [Izmena GDAL 2.4](https://github.com/OSGeo/gdal/commit/ec4bd32cd591b672274383f7c06da1d58a2a3500) | - |
| Zumiranje na sloj ne reaguje za filtrirani WFS | [#20742](https://issues.qgis.org/issues/20742) | [PR #9118](https://github.com/qgis/QGIS/pull/9118) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/8834ec78207c091175cb0f48b518b6d2988f337d) |
| Vreme obrade GeoJSON-a deset puta je duže u verziji 3.4 | [#21085](https://issues.qgis.org/issues/21085) | [Izmena GDAL master-a](https://github.com/OSGeo/gdal/commit/bd668db37eb6f176226ebbe7efe34cfac86a3cf6a) i [Izmena GDAL 2.4](https://github.com/OSGeo/gdal/commit/d6c38adfa28f75da0630f3e3ac26dbb501fc361e) |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Martin Dobias
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[Alatka za temena\] Ispravka mogućnosti uređivanja skrivenih slojeva | [#18434](https://issues.qgis.org/issues/18434) | [PR #8992](https://github.com/qgis/QGIS/pull/8992) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/2ad47198c446a1f541dca195439bb432da0dce6a) |
| \[Alatka za temena\] Ispravka dodavanja temena prvom segmentu poligona | [#20774](https://issues.qgis.org/issues/20774) | [PR #9024](https://github.com/qgis/QGIS/pull/9024) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/4423caff0994de64185fcc7b3acb5058ca047c14) |
| \[Alatka za temena\] Obmanjujuća poruka pri brisanju svih čvorova prstena ili dela | [#17754](https://issues.qgis.org/issues/17754) | nije ispravljeno! potrebna je prilično složena ispravka |  |
| \[Alatka za temena\] Bolje ponašanje desnog klika pri izboru zaključanog objekta | Није доступно | [PR #9052](https://github.com/qgis/QGIS/pull/9052) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[Alatka za temena\] Desni klik za kruženje kroz objekte koji se mogu uređivati | Није доступно | [PR #9087](https://github.com/qgis/QGIS/pull/9087) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[Alatka za temena\] Razna manja poboljšanja upotrebe | Није доступно | [PR #9116](https://github.com/qgis/QGIS/pull/9116) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[Alatka za temena\] Još dve ispravke upotrebe | Није доступно | [PR #9130](https://github.com/qgis/QGIS/pull/9130) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[Alatka za temena\] Još nekoliko poboljšanja upotrebe | [#21283](https://issues.qgis.org/issues/21283) | [PR #9222](https://github.com/qgis/QGIS/pull/9222) | [PR #9227](https://github.com/qgis/QGIS/pull/9227) |

Razvoj ove mogućnosti finansirala je [Nemačka grupa korisnika QGIS-a](https://www.qgis.de/)

Ovu mogućnost je razvio [Martin Dobias](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| \[PostGIS\] Ispravka pravljenja novih slojeva sa Z/M i zakrivljenim tipovima geometrije | Није доступно | [Neposredna izmena](https://github.com/qgis/QGIS/commit/07746dbc0e5b34e31e85e944fc6f53113721a696) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/a61abe5bb3b4c1b633f2f76b69a7f274abeb33d3) |
| \[Kategorizacija\] Ispravka praznih slojeva pri korišćenju kategorizovanog iscrtavača | [#21188](https://issues.qgis.org/issues/21188) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/7714bfbfbe6acec1c193365a173c822cb72c4361) | Није доступно |
| Ispravka poruke o neispravnom izvoru podataka koja se uvek prikazuje posle prevlačenja vektorskih slojeva u QGIS prozor | Није доступно | [Neposredna izmena](https://github.com/qgis/QGIS/commit/a1d8d9ae5d8ff5130e3ccd179617b1e9c0bf4062) | Није доступно |
| \[Obrada\] Algoritam bafera uvek treba da izvozi slojeve višestrukih poligona | [#21191](https://issues.qgis.org/issues/21191) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/f22f182bcfd7b7f5b5d8f782f3df08ee9d705115) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/f4866402f7ecf759598e652d5d640dd1fdc48c50) |
| \[Obrada\]\[GDAL\] Ispravka zanemarenog imena polja pri poligonizaciji | Није доступно | [Neposredna izmena](https://github.com/qgis/QGIS/commit/06d5b996bfc37f2877ecbf708af608952420ed45) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/ae21d07d4b082ede7b56941aaa1ce57fad8cdb9a) |
| \[Obrada\] Omogućavanje ispravnog zadavanja matričnih parametara za podređene algoritme modela | [#20914](https://issues.qgis.org/issues/20914) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/eeff02fc14b96a6d3f95ac2122d1d82654dcf268) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/d5900557bdb25f4e285638bf1de85f43430ba15d) |
| \[Obrada\]\[GDAL\] Obezbeđivanje da GDAL algoritmi vrate ISPRAVNO generisano ime izlaznog fajla | Није доступно | [Neposredna izmena](https://github.com/qgis/QGIS/commit/c93775f6b177ab2f64bd347c9a6f78896cee78dd) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/93c135f97cad06a1ff703ae1839397f14cb82b3d) |
| \[Obrada\]\[GDAL\] Ispravka pogrešne definicije parametra extra_param u gdal_warp | Није доступно | [Neposredna izmena](https://github.com/qgis/QGIS/commit/f54f5a4fe70792f4d7ea376e28edad88c4d35d4a) | Није доступно |
| Omogućavanje tačnog izračunavanja veličina simbola sa mešovitim jedinicama slojeva | [#21143](https://issues.qgis.org/issues/21143) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/867e39947b3f24d0b7714cd44e28126b61769340) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/33987fa5505ebc4cb9d83c195c49e5938f7c1f73) |
| Ispravka zastoja pri traženju WMS pristupnih podataka | [#20826](https://issues.qgis.org/issues/20826) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/c9e761649820f8444a41da5e18850061b207c09c) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/ad6e1566a70d4f1a9d959a4de9f18bcae9dbd566) |
| Ispravka raznih uzajamnih blokiranja i padova mrežnih zahteva, posebno pri SSL greškama ili isteku vremena | Više | Više | Nije primenljivo — previše zahteva promene |
| \[Obrada\]\[SAGA\] Ispravka definicije algoritma višestruke regresije tačaka/mreža | [#21146](https://issues.qgis.org/issues/21146) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/4f8e2317d796881f942bbc6bdcbe60f3470f48fe) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/1916a7fd7ae4a3d5bb767bde76f3042dfd0a7474) |
| \[Obrada\] Ne prikazivati slojeve bez geometrije u biraču obuhvata | [#21129](https://issues.qgis.org/issues/21129) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/5bfec27938ff95cd65c1cf5b88cc13ce26ca1d5d) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/06ee13263d842ea0d7e188107cb9033893b6c75f) |
| \[Rasporedi\] Polje za potvrdu za isključivanje rasterskih pločica pri izvozu u PDF/SVG | [#19500](https://issues.qgis.org/issues/19500) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/60b8d05278cd8133e1c06108ba875960d56e90e5) | Nije primenljivo — previše zahteva promene |
| Ispravka praznih tekstova u listi izuzeća proksija zbog kojih se proksi preskače za SVE računare | [#20213](https://issues.qgis.org/issues/20213) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/cf1cf0fe455a42edf6db4ab9fa07c1ad641b16cb) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/34625110327c5bec4969c2a42cfa8c210bd3b630) |
| Sprečavanje označavanja projekta kao izmenjenog odmah po otvaranju | Није доступно | [Neposredna izmena](https://github.com/qgis/QGIS/commit/394e5d8d76480c1235c49e46d52f5f4a277cf824) | Није доступно |
| Ispravka gubitka projekta pri čuvanju u QGZ format kada putanja sadrži ne-ASCII znakove | [#19567](https://issues.qgis.org/issues/19567) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/7d7462c33334a501167813d720fb2589d3c579ec) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/bfef851b1ca98a2c45117a2b1f911f7f1b7155b1) |
| Ispravka izračunavanja svojstava definisanih podacima za podsimbol podsimbola | [#18384](https://issues.qgis.org/issues/18384) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/9cf2ff31d86e6b7671aaca137a60a7b7a975ef62) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/7e25cea7e939248c8816d2739ccd44a31c606f11) |
| Ispravka algoritma najkraće putanje koji može napraviti „prečicu” pri korišćenju mreže u geografskim koordinatama | [#20997](https://issues.qgis.org/issues/20997) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/e75a88825665e7bb43c6c3cd1b2c22037cd29784) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/a3428e5f92b8b98cc753de0e9366f36e7ecc018e) |
| Ispravka zadatka učitavanja projekta koji se nikada ne završava kada projekat ima ugrađene slojeve | [#21012](https://issues.qgis.org/issues/21012) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/7ad4b05112af0c35bd9a8e0526e8823a6b695335) | [Neposredna izmena](https://github.com/qgis/QGIS/commit/6584fb295aed03c3167d056e1bac59a808a1abb5) |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Hugo Mercier
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Qgis 3.4.1 se ruši pri pristupanju metodama objekta | [#20752](https://issues.qgis.org/issues/20752) | zatvoreno |  |
| Pogrešan zahtev veličine sa georeferenciranim rasterom | [#8272](https://issues.qgis.org/issues/8272) | Više nije moguće ponoviti problem u verziji 3.5 |  |
| PostgreSQL: prazni SAVEPOINTS | http://issues.qgis.org/issues/17535 | više nije primenljivo |  |
| Vidžet opsega ne uvažava podrazumevanu vrednost kolone koja ne dozvoljava null | [#20831](https://issues.qgis.org/issues/20831) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) and [PR #9033](https://github.com/qgis/QGIS/pull/9033) |  |
| Vidžet opsega daje NULL vrednost u obrascu/tabeli atributa | [#21125](https://issues.qgis.org/issues/21125) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Napredno menjanje i prijanjanje u QGIS 3.4.1 blokiraju QGIS | [#20568](https://issues.qgis.org/issues/20568) | zatvoreno |  |
| Markeri temena ne prikazuju se ispravno za MultiPolygon objekte | [#19909](https://issues.qgis.org/issues/19909) | [PR #9036](https://github.com/qgis/QGIS/pull/9036) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Kaskadne kontrole u obrascima | [#11264](https://issues.qgis.org/issues/11264) | razvrstano, zatvoreno |  |
| \$length je pogrešan u izrazima | [#19355](https://issues.qgis.org/issues/19355) | [PR #9063](https://github.com/qgis/QGIS/pull/9063) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Hugo Mercier](https://oslandia.com/)

{{<content-end >}}
